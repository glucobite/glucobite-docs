# Jak feed změn přenáší historii a smazání

[Synchronizace telefonu](synchronizace.md) · [API a chyby](../api/sync.md) · [Datový slovník](data/README.md) · [Reference](../reference/backend/sync.md)

Feed změn řeší otázku „co se od posledního potvrzeného čtení změnilo na serveru“. Jeho pořadí je jiné než chronologický deník. Například jídlo snědené včera, které telefon odešle až dnes, musí přijít i klientovi, jenž už stáhl dnešní ranní měření. Stejně musí přijít oprava nebo smazání staršího řádku.

Současná implementace používá pro každý ze sedmi proudů dvojici **`change_txid` a `change_seq`**. První je ID databázové transakce, druhé pořadí zápisu přidělené sekvencí. Při vložení i změně řádku databázový trigger aktualizuje obě pole. Feed neukládá každou verzi řádku zvlášť; čte jeho současný stav s poslední změnovou pozicí.

## Proč nestačí čas měření ani čas změny

Čas měření vyjadřuje zdravotní událost a může se vracet hluboko do minulosti. Ani dřívější řazení podle `updated_at` neřešilo všechny souběhy: tento databázový čas může odpovídat začátku transakce, nikoli okamžiku jejího pozdějšího dokončení.

Příklad problému, proti kterému je nynější kód navržen:

1. Delší transakce A začne a připraví řádek se starším časem.
2. Kratší transakce B začne později a dokončí se dříve.
3. Klient přečte B a posune časový kurzor.
4. A se teprve potom dokončí. Její starší čas už leží před kurzorem.

Samotné průběžné číslo zápisu problém také neřeší: sekvence přidělí číslo během zápisu, ne až při commitu. Proto se současná implementace neopírá jen o vyšší `change_seq`.

## Transakční hranice xmin

Na začátku jednoho pullu server získá `xmin` z PostgreSQL snapshotu. Společný helper vrací jen řádky s `change_txid < xmin`. Jde o konzervativní hranici: řádky za ní mohou počkat na příští synchronizaci, aby klient nepřeskočil dosud nedokončený starší zápis.

Uvnitř bezpečné části se řadí lexikograficky:

```text
(transakce 10, zápis 1)
(transakce 10, zápis 2)
(transakce 11, zápis 1)
```

Pokračování za `(10,1)` vybere `(10,2)` i novější transakce. Čas zdravotní události na toto pořadí nemá vliv. SQL vždy přidává `user_id`, takže čte jen účet požadujícího klienta. Smazané řádky záměrně neodfiltruje.

Při modelové hranici `xmin=11` se zobrazí oba řádky transakce 10 a transakce 11 počká. Bude-li starší transakce dlouho otevřená, může tím odložit viditelnost novější části feedu. Prázdná stránka s `has_more=false` proto neříká, že už nikdy nemohou přibýt další změny. Říká, že nyní nebyla dostupná další stránka pod použitou hranicí.

Vodoznak se čte jednou a předává všem proudům téhož pullu. To samo není důkaz jednoho společného klinického časového řezu všech sedmi domén. Funkce zde neurčuje celkový izolační režim databázové session.

### Výjimka vlastní transakce a porucha čtení hranice

Brána navíc dovoluje řádky s `change_txid == own_txid`. Zdroj ji vysvětluje zejména testy, kde zápis a request sdílejí jednu transakci. Bez ní by testující čtenář neviděl vlastní čerstvé zápisy. Běžná čtecí produkční cesta je v návrhu považována za čtení bez vlastního zápisu. Záruku pro libovolné smíšené zapisující a čtecí použití nelze odvozovat jen z této výjimky.

Pokud dotaz na watermark vyvolá chybu, helper ji zaloguje a vrátí `None`. Následné SQL potom nemá transakční bránu. Funkce však sama neudělá rollback ani nepoužije savepoint. Její návratová hodnota tedy neprokazuje, že po skutečné databázové chybě lze ve stejné session dále úspěšně číst. Syntetická kontrola ověřila návrat helperu a SQL bez hranice; nevytvářela skutečnou poruchu PostgreSQL.

`supports_change_seq` kontroluje atributy Python modelu. **Neověřuje skutečnou existenci sloupců a triggerů v nasazené databázi.** Přítomnost tohoto helperu nenahrazuje ověření migrací při instalaci nebo obnově.

## Sedm samostatných pokračovacích pozic

Kurzor obsahuje vlastní pozici jídel, glykémie, inzulinu, tlaku, HbA1c, hmotnosti a rescue. Časté CGM měření tak nespotřebuje celou společnou kapacitu na úkor méně častého laboratorního výsledku.

Pro každý vyžádaný proud se načte `limit+1` řádků. Prvních `limit` se vrátí klientovi; nadbytečný řádek jen dokládá další stránku. `has_more` je pravda, pokud má další řádek alespoň jeden proud. Další pozice každého neprázdného proudu odpovídá poslednímu skutečně vrácenému řádku, nikoli tomuto pomocnému řádku navíc.

Nevyžádaná vedlejší doména se nečte a její kurzor zůstává nedotčený. V odpovědi routeru přesto existuje její prázdný seznam. Prázdný seznam proto může znamenat i „tento proud klient nepožadoval“, nikoli „účet nikdy žádný takový záznam neměl“.

API parser vždy přidá tři hlavní proudy. Samotná interní metoda `pull_change_feed`, zavolaná s vlastním neprázdným seznamem, toto doplnění neprovádí. Budoucí interní volající tedy musí použít odpovídající parser nebo poslat správný seznam sám.

## Přechod ze starého časového kurzoru

Dekodér přijímá verze 1 a 2. O typu pozice rozhoduje její obsah: text je čas, celé číslo je transakční ID. Server nově zapisuje verzi 2, ale uvnitř může zachovat dosud nevyžádanou časovou pozici vedlejší domény.

Při prvním skutečném čtení staré časové pozice se provede tento převod:

1. Od starého času se odečte 48 hodin.
2. Mezi řádky vlastního účtu s `updated_at` **striktně větším** než tato mez se najde nejnižší dvojice transakce/pořadí.
3. Pokračovací pozice se nastaví těsně před ni, odečtením jedné od pořadí zápisu. Následné čtení tak vrátí i tento řádek.
4. Pokud v časovém okně nic není, použije se nejvyšší dosavadní pozice účtu. Neprovádí se automaticky celé stahování staré historie.
5. Jestliže účet v dané tabulce nemá žádný řádek, pozice zůstane prázdná. Jinak se podle potřeby ořízne pod `xmin`.

Překryv je záměrný: klient musí bezpečně zpracovat opakované ID. Převod se uloží do dalšího kurzoru i při prázdné stránce, aby se stejná obnova neopakovala každým pullem.

Dvoudenní okno je konkrétní technické opatření. Není to důkaz, že odstraní všechny libovolně staré ztráty původní synchronizace. Stejně tak se ořez na watermark týká převodu času; běžný již číselný kurzor se automaticky neopravuje na rozumné maximum. Ručně pozměněná vysoká pozice může potlačit čtení vlastních budoucích změn.

## Co zajišťuje telefon

Dnešní `_pullChangesV2` zpracovává stránky po 500 řádcích na proud a žádá všechny čtyři vedlejší domény. Kurzor zapisuje až po průchodu položkami stránky. Pokud se běh přeruší před jeho zápisem, další synchronizace může stránku přehrát znovu. Řádky se propojují především serverovým ID a podle domény také idempotentním klíčem.

| Situace | Současné klientské chování |
|---|---|
| HTTP 400 s uloženým kurzorem | Kurzor jednou smaže a zkusí začít od nuly. Další opakovaný 400 již neroztáčí nekonečné resetování. |
| HTTP 404 nebo odpověď 200, která není objekt | Označí změnový feed za nedostupný. Starší čtecí seznamy mohou dodat část dat, ale nepočítá se to za plný úspěch obnovy. |
| Výpadek sítě nebo jiná chyba | Zaznamená selhání domény; zachová poslední uložený pokračovací bod. Část právě zpracovaných řádků již může být místně změněna. |
| `has_more=true`, ale prázdný další kurzor | Zastaví tento průchod a označí jej za neúplný. |
| Dosažení 1000 stránek a stále `has_more=true` | Uložený kurzor umožní pokračovat příště, aktuální průchod se ale neoznačí za dokončený. |
| Poslední stránka má `has_more=false` | Doména se označí jako úspěšná podle pravidel klienta níže. Nejde o samostatnou kontrolu rovnosti celých databází. |

Zápis kurzoru po smyčkách není totéž jako jedna transakce zahrnující všechny změny všech lokálních tabulek i nastavení. Bezpečnost opakování stojí na chování jednotlivých upsertů a mazání. Opakování může znovu počítat zpracovanou položku; součet `pulled` není počet unikátních zdravotních událostí.

### Mazání, vlastní čekající opravy a současné výjimky

Jídlo převádí `deleted_at` na společný lokální příznak smazání. Glykémie a inzulin při tombstonu nejprve hledají serverové ID; pokud jej lokální řádek ještě nemá, zkusí idempotentní klíč. U běžných serverových oprav se klinická pole přepisují až u již synchronizovaného lokálního řádku. Tato ochrana se nemá zaměnit za ignorování serverového smazání.

Tlak, HbA1c a hmotnost při tombstonu fyzicky odstraní místní řádek, s fallbackem na klíč. Při pouhém doplnění serverového ID zachovávají čekající stav lokální opravy. Rescue tombstone má v přečtené aktuální větvi pouze smazání podle serverového ID. Běžný nesmazaný rescue upsert umí použít nově přidaný klíč, ale **tato mazací větev nemá stejný fallback**. Pokud už server zápis zná a klient dosud nedostal jeho ID, samotný tombstone nemusí dohledat tuto nenavázanou lokální kopii. Jde o statický nález z konkrétní větve; taková situace nebyla vyvolána na skutečném telefonu.

Klient rovněž nemá jednotný přístup k chybné položce. Výjimka hlavního jídla/glykémie/inzulinu může zastavit průchod před uložením nového kurzoru. U čtyř vedlejších domén je výjimka položky zachycena do diagnostického logu a smyčka pokračuje. Položka, která není objekt, se přeskočí v kterémkoli proudu. Po dokončení těchto smyček se kurzor může přesto posunout a doména může být označena jako úspěšná.

Proto současné `has_more=false` a klientské OK nemají význam „každá položka byla bez výjimky převzata“. Vadný přeskočený řádek se nemusí vrátit, dokud se znovu nezmění nebo se kurzor neobnoví. Tento rozdíl je důležitý pro diagnostiku neúplné historie; není důvodem běžně mazat data uživateli.

## Databázové a časové souvislosti

Migrace 0070 přidala sekvenční sloupce a triggery šesti hlavním a zdravotním tabulkám. Rescue následovalo v 0071. Existující řádky se při převodu naplnily transakcí 0 a pořadím uvnitř každé tabulky podle dosavadního času a ID; mezi proudy mohou mít stejné dvojice, což samostatné kurzory dovolují.

Při běžném PostgreSQL zápisu trigger přidělí novou dvojici. Modelové výchozí hodnoty pro jiné databáze nejsou plnohodnotnou náhradou PostgreSQL triggeru. Test s ručně přidělenými čísly v SQLite proto ověřuje filtrování a stránkování, nikoli to, že jiná databáze sama vytváří správné transakční pozice.

Současný stav zahrnuje sedm sekvenčních proudů, nullable rescue klíč a snímek výživy u kompatibilního pushe. Podrobná historie platnosti a vyřazené popisky jsou vedeny v pracovní evidenci; toto je výklad aktuální implementace podle [snímku V1](../zmeny/vydani.md).

## Co bylo skutečně ověřeno

Dokumentační sada má 128 prošlých kontrol původních backendových těl. Zahrnuje SQL s účetním filtrem, tombstones, dvě části pozice, limit, vodoznak jako zadané číslo, převod časového okna, chyby kurzoru, zachování nevyžádaného proudu a hlavní podmínky pushe. Sedm mobilních aplikačních helperů a celý čtecí cyklus byly přečteny, při tvorbě dokumentace se však Dart ani telefon nespouštěly.

Repozitář má také samostatné testy skutečných PostgreSQL transakcí a V2 API. Jejich existence a názvy jsou podkladem pro další integrační ověření; nejsou přičteny k dokumentačním výsledkům jako provedené testy. Pro úplné provozní převzetí zůstává důležitý scénář dvou zařízení, ztracené odpovědi, pozdě dokončeného zápisu, smazání nenavázaného řádku a přechodu ze starého kurzoru.

[Mobilní průchod celou synchronizací](synchronizacni-sluzba.md) rozlišuje pořadí uložení cursoru od společné transakce stránky. Vedlejší proudy mohou položkovou chybu přeskočit; source-only popis se nepovyšuje na úplnost obnovy.
