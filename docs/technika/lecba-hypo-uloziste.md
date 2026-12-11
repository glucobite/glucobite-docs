# Léčba hypo: místní data, odeslání a smazání

[Technická příručka](README.md) · [Reference 51 definic](../reference/mobile/lecba-hypo-dao.md) · [Přesná pravidla](../medicina/lecba-hypo-ukladani.md) · [Uživatelský postup](../uzivatel/lecba-hypo.md) · [Datový řadič Deníku](denik-cubit.md)

`RescueEventDao` ukládá konkrétní událost léčby hypoglykémie. Databázová vrstva neříká, kolik sacharidů má člověk přijmout, a sama neprovádí síťové volání. Uchovává zadané množství, jednotku, známou či neznámou gramáž, původ údaje a místní pracovní stav. Teprve vyšší synchronizace rozhoduje o POST, PATCH nebo DELETE a o platnosti relace účtu.

Celý současný DAO a tabulka byly přečtené 24. října 2026. **33 definic DAO a 18 definic tabulky** má samostatný významový výklad se zachovanými původními ID. Sedmnáct callbacků nese stálé funkční role. Vybrané původní DAO metody byly také vykonány ve **44 nových případech nad skutečným Driftem a SQLite pouze v paměti**. Tím se neposuzovalo celé telefonní prostředí, transport ani klinická vhodnost.

## Událost, množství a identita

Tabulka má 16 sloupců. Místní primární `localId`, volitelné `serverId` a povinné `userId` jsou různé identity. Nemá samostatný UUID sloupec. Vnější synchronizace skládá idempotentní klíč z vlastníka, místního ID a UTC epochových sekund místního vytvoření; tento klíč není uloženým UUID ani dokladem nezávislé identity instalace.

`amount` je množství v uloženém popisku `unitType`. `carbsGrams` je oddělený gramový údaj; chybějící hodnota znamená neznámé, nikoli nulu. Doplňují jej `carbsSource`, `carbType` a zachycený katalogový `rescueItemKey`. Původ a převod starších pseudojednotek řeší [výživová pravidla](../medicina/zachranne-sacharidy.md), ne samotný getter tabulky. Nullable `hypoEventId` a `paired` slouží návaznosti na epizodu; nejsou potvrzením správnosti uživatelského množství.

`timestamp` je čas události, `createdAtLocal` místní vytvoření a `updatedAtLocal` místní změna. Pro pending pořadí se používá vytvoření, pro seznam léčeb čas události. Porovnání potvrzení se o `updatedAtLocal` neopírá.

## Stavový model se liší od jídel

Zde není samostatný `isDeleted`. Místní záměr odstranění představuje doslovný `syncStatus='deleted'`. Viditelné výběry jej vyřazují, ale identitní lookup a pending výběr jej potřebují stále najít.

| Stav | Význam v této datové vrstvě |
|---|---|
| `pending` | Čekající místní založení; konkrétní odesílání vlastní sync. |
| `pending_update` | Čekající oprava; při chybějícím serverovém ID má vyšší sync vlastní kompatibilní založení. |
| `deleted` | Místní záměr odstranění, stále dohledatelný řádek pro další zpracování. |
| `synced` | Stav řádku; sám nenahrazuje důkaz, že všechna pozdější místní data server přijal. |

**Default deklarace je `synced`.** Nový místní zápis proto musí svůj čekající stav předat výslovně; samotný `insertRescue` ho nedoplňuje. To je rozdíl proti jídelní tabulce s výchozím `pending`. Smazání přes `markDeleted` zapíše stav a místní čas. Fyzické odstranění přes `hardDelete` či `hardDeleteByServerId` řádek opravdu odstraní; DAO tím samo neověřuje předchozí HTTP odpověď.

## Která data se vyberou

Intervalový výběr zahrnuje obě meze, vyřadí `deleted`, řadí čas sestupně a má výchozí limit 500. Poslední léčba od okamžiku `since` má stejnou podmínku nesmazání, dolní mez včetně rovnosti a limit 1. **Nemá horní časovou mez.** Nalezení řádku tedy samo neznamená, že jde o nejnovější platnou minulou událost z hlediska telefonu.

Pending výběr vrací pouze `pending`, `pending_update` a `deleted`, nejstarší místní vytvoření nejdříve, s pevným limitem 100. Neobsahuje parametr účtu ani obecný časový filtr. Limity 100 a 500 jsou technické výřezy, nikoli klinické hranice nebo počty všech serverových událostí.

Lookup podle serverového ID má limit 1 a neřeší pořadí duplicit; sloupec sám nemá unikátní constraint. `updateByServerId` naopak nemá limit a mění všechny shody. Při historických duplicitách je důležitá i nadřazená podmínka: současný `_upsertRescueFromServer` posuzuje `synced` u nalezeného reprezentanta a pak zapisuje podle společného ID. **Podmínka jednoho reprezentanta není samostatnou ochranou každé další kopie.** DAO zkouška doložila zápis do všech shod; souběh celého serverového upsertu nad konkrétní produkční duplicitou se neprováděl. Tento podmíněný případ je vedený v pracovní evidenci, nikoli jako pozorovaná ztráta dat.

## Podmíněné potvrzení POST nebo PATCH

`potvrditOdeslaniPokudNezmeneno` dostává **snímek skutečně odeslaného pending/pending_update záznamu**. Jedna místní transakce:

1. Případné serverové ID doplní pouze stejnému místnímu řádku, jehož `serverId` je dosud NULL. Už známé ID nepřepíše.
2. Pokud není vynucené dorovnání, zkusí nastavit `synced` pouze při shodě místního ID, stavu, času a sedmi nullable obsahových polí se snímkem. Úspěšný update vrátí `true`.
3. Jinak převede pouze způsobilé řádky s nenull serverovým ID ze stavu `pending` či `pending_update` na `pending_update` a vrátí `false`.

Sedm nullable polí je jednotka, množství, poznámka, gramáž, její původ, typ sacharidu a katalogový klíč. Null se porovnává přes SQL `IS NULL`, nenull přes rovnost. `userId`, `serverId`, párovací metadata a oba místní časy nejsou součástí `_stejnyObsah`. To je obsahová kontrola se stanoveným účelem, nikoli obecná účetní či celková řádková identita.

Při změně obsahu po odeslání zůstane novější místní údaj pro další PATCH. Pokud uživatel z původního pending snímku mezitím vytvořil `deleted`, jeho stav se s původním neshoduje a fallback ho nevybere; zůstane čekat na odstranění. **DELETE potvrzení však touto metodou vůbec neprochází.** Normální sync má samostatnou DELETE větev a následné fyzické odstranění.

Přímé použití mimo tuto smlouvu má jiné výsledky: původně `deleted` snímek se může při shodě přepnout na `synced`; volání bez známého serverového ID může při shodě vrátit `true` a ponechat ID null. Vynucené dorovnání nad již `synced` řádkem vrátí `false`, přestože stav zůstane `synced`. Tyto okrajové přímé vstupy byly ve skutečné izolované DB zkoušce vykonané právě proto, aby návratové hodnoty nebyly popsané příliš široce. Není tím prokázáno, že je běžný transport takto volá.

SQL chyba se neodchytává uvnitř ACK. Případ s dočasným RAM triggerem vyvolal chybu zápisu `synced` a ověřil rollback předchozího doplnění serverového ID v téže transakci. Nezkoušel se skutečný server, jeho opakování ani relace účtu.

## Informační stáří léčby u návrhu

Již samostatně popsaný `BolusCalculatorCubit._recentRescueMinutesAgo` volá DAO s dolní mezí `now − 2 hodiny`. Bez registrace DAO nebo při chybě vrací null; jinak používá rozdíl v celých minutách a odmítá záporný počet. Budoucí řádek do necelé minuty může vyjít jako 0. Podrobná [karta zobrazovacího okna](../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice) rozlišuje vlastní pravidlo aplikace a klinickou interpretaci. Dvě hodiny nejsou tímto zdrojem ověřenou univerzální hranicí vstřebávání.

## Rozsah skutečného ověření

Nová sada 44 případů používá **původní těla DAO**, tři přesně vyříznuté generované třídy tabulky/řádku/companionu, Drift 2.31.0, balíček sqlite3 2.9.4 a SQLite 3.50.4. Každá DB je nová `:memory:` s výslovnou malou fixture `AppDatabase`, pouze touto tabulkou a vlastním schematem 1. Neimportuje skutečné aplikační otevírání, šifrovací klíče, konfiguraci, preference nebo účty. `temp_store` je paměťový; všechny souborové výstupy patří do dokumentační složky.

Případy ověřily null a známé hodnoty, oba směry změn poznámky, editace po snímku, smazání, podmíněné doplnění ID, vynucení, fallback, fyzické mazání, duplicity, inkluzivní intervaly, limity a rollback. Test 101 nebo 501 syntetických řádků je vždy **jeden případ**, nikoli stejný počet vykonaných testů. Technický bootstrap prázdné DB se jako aplikační případ nepočítá.

Generovaná tabulka při běhu přepisuje původní sloupcové gettery: ty mají statický významový přezkum, nikoli nově připsané samostatné runtime pokrytí. Tři vynucené případy přeskočily porovnávací helpery; jejich vazby jsou výslovně zúžené bez přehrání nebo změny prvního výsledku. Žádný případ nepředstavuje skutečnou migraci produkčního schematu 14, telefon, UI, HTTP, klinickou zkoušku nebo všeobecné schválení chování. Některé úspěšně zkontrolované výsledky charakterizují právě meze přímého volání.
