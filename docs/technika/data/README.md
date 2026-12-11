# Datový model: od události k výsledku

[Původní vytvoření tabulek v revizích 0001–0005](../migrace-zaklad-0001-0005.md) má samostatný katalog; tento dnešní slovník se tím nezkracuje na původní schéma.

[Technická příručka](../README.md) · [Synchronizace](../synchronizace.md) · [API smlouvy](../../api/schema/README.md) · [Bezpečnost](../bezpecnost.md) · [Migrace a start](../start-serveru.md)

Vlastník: správce backendových dat. Platnost: [zdrojový snímek V1](../../zmeny/vydani.md). Slovník popisuje **65 ORM tabulek a všech 900 sloupců**, jejich význam, typ, nullability, deklarované defaulty, indexy, omezení a vazby. Vychází z modelů a konkrétních navazujících zapisujících/čtecích cest; nevznikl čtením skutečných osobních záznamů. Nebyla provedena migrace ani zkouška výmazu nad databází.

## Kde hledat

| Oblast | Co zde najdete |
|---|---|
| [Účty, relace a párování](ucet.md) | Účet, profil, nastavení telefonu, refresh/reset/device tokeny, studijní pozvánky, OAuth state a párovací kódy. |
| [Měření, dávky a upozornění](udalosti.md) | CGM, inzulin, tlak, HbA1c, hmotnost, rescue a notifikace. |
| [Katalog, jídla a návrhy](jidlo.md) | Kategorie, položky, aliasy, externí potraviny, snědená jídla, odezvy, protokoly a návrhy. |
| [Parametry a odvozené výpočty](parametry.md) | Podtypy inzulinu, šablony a historie IOB, odhad nanečisto, IOB řada a ISF korekce/snímky. |
| [Pera, senzory a zásoby](pomucky.md) | Konfigurace pera, materiál, účtenky odpočtů, senzorové relace a rescue katalog. |
| [Zdrojová data a integrace](integrace.md) | Záměr používání zdrojů, připojení Dexcom/Libre/Garmin/Oura a jejich časové řady/souhrny včetně Health Connectu. |
| [Laboratoř, dokumenty a report](dokumenty.md) | Vyšetření, souborové přílohy, reportové přístupy a snímky metrik. |
| [Provozní a diagnostické záznamy](dohled.md) | Heartbeat telefonu, události, chyby a audit. |
| [Souhlasy a výzkumná evidence](souhlasy.md) | Verze znění, rozhodnutí člověka, vyloučení z tréninku, artefakty a model A nanečisto. |

Každá tabulka má stabilní ID `DB-<název>`. Názvy odpovídají implementaci; český nadpis vysvětluje účel novému čtenáři. Souvislosti a konkrétní chování služby mají přednost před domněnkou odvozenou pouze z anglického názvu sloupce.

## Čtyři vrstvy dat

**Vstupní událost** má vlastní čas a původ. Patří sem glykémie, dávka z pera nebo ruční zápis jídla. Čas přijetí serverem může být pozdější; opožděný záznam není totéž jako nově provedená událost.

**Nastavení a záměr** určují, jak se data vybírají nebo zpracují. Profil, podtyp pera, osobní IOB parametry a volba používat zdroj nejsou měřením. Záměr `use` neprokazuje připojení ani čerstvá data. Historie nastavení je zachována jen tam, kde pro ni existuje konkrétní model a výběrová logika.

**Odvozený výsledek** vzniká výpočtem nad vybranými vstupy: IOB, kvalifikovaná ISF korekce, jídelní odezva, protokol či predikce. `calculated_at` označuje výpočet, nikoli okamžik všech použitých měření. Opakovaný přepočet může změnit výsledek, pokud dorazí další vstupy nebo se změní jejich kvalifikace.

**Provozní důkaz** zaznamenává konkrétní úkon: vyvolané upozornění, přijatý heartbeat, použití reportového odkazu nebo chybu. Jeho význam je omezen na to, co zapisující cesta skutečně zjistila. Záznam upozornění není potvrzením, že člověk slyšel zvuk.

## Jídlo, návrh a dávka jsou samostatné entity

```mermaid
flowchart LR
  K["Katalog meals"] --> E["Snědená událost meal_events"]
  E --> P["Kontext meal_protocols"]
  P --> N["Návrh bolus_suggestions"]
  D["Zaznamenaná dávka insulin_doses"] --> E
  D --> N
  E --> O["Odezva meal_responses"]
  D --> I["Kvalifikovaná korekce isf_korekce"]
```

Diagram vyjadřuje významové návaznosti, ne pořadí všech síťových požadavků. Konkrétní FK a jejich volitelnost jsou v jednotlivých tabulkách. Návrh může vzniknout bez následně doložené dávky; samostatná korekce má jiný kontext než jídlo. Přijetí návrhu nezaloží samo důkaz aplikace inzulinu.

V `bolus_suggestions` je `suggested_dose` návrh, `actual_dose` přijatý plán a `observed_dose` oddělené pozdější pozorování. Inzulinová událost je samostatný řádek `insulin_doses`, který se může propojit s návrhem přes `bolus_suggestion_id`. Stav null se liší od číselné nuly.

Výživový snímek `meal_events.nutrition_*` je za snědenou porci. Naproti tomu `insulin_doses.meal_carbs_snapshot` zmrazuje katalogové sacharidy přepočtené při navázání dávky. Má vlastní čas a slouží doložení tehdy dostupného kontextu. Pozdější změna katalogu, události a vazby dávky jsou tři různé operace; historický výsledek se nemá odvozovat slepým spojením se současným katalogem.

## Čas, defaulty a synchronizace

Časové okamžiky jsou v modelech zpravidla `DateTime(timezone=True)`, denní klíče jsou `Date`. Den bez časové zóny nelze automaticky prohlásit za UTC den; přiřazení místního dne řeší konkrétní zdroj a služba. Naivní vstupy, změna časového pásma a hranice dne mají pravidla v [synchronizaci](../synchronizace.md) a [časové kartě CGM](../../medicina/cgm-a-cas.md).

SQL `server_default` vzniká při INSERT na serveru. Python `default` se použije při zápisu přes danou ORM cestu. `onupdate` je deklarovaný mechanismus ORM aktualizace, nikoli obecný databázový trigger všech ručních SQL operací. Některá `updated_at` nemají `onupdate`; musí je nastavovat jejich služba. `created_at` a `updated_at` také samy nezaručují bezpečné řazení souběžných commitů.

Sedm synchronizovaných tabulek — glykémie, dávky, jídla, tlak, HbA1c, hmotnost a rescue — dědí `ChangeSeqMixin`. PostgreSQL trigger přidělí dvojici `change_txid` a `change_seq` při INSERT i UPDATE včetně tombstonu. Feed používá dokončenost transakcí a kurzor; samotná sekvence přidělená před commitem by nestačila. Pro jiné dialekty mají pomocné SQLAlchemy kompilátory default 0, což není ekvivalent produkčního PostgreSQL feedu. Přehled proto uvádí skutečný PostgreSQL default zvlášť, nikoli jen obecný text metadat.

Modely se registrují importem do `Base.metadata`. `models/__init__.py` je součást této registrace, nikoli pouze stylistický seznam exportů. Existující databázi spravují migrace; `create_all` v testech neověřuje průchod celou migrační historií. Indexy a triggery pro testovací PostgreSQL schéma mají vlastní instalační callbacky.

## Unikátnost, vlastnictví a opakování

Primární ID řádku se liší od klientského klíče idempotence. U většiny událostí platí unikátnost `(user_id, idempotency_key)`, u CIQ vzorku se přidává zařízení, metrika a čas, u zásobní účtenky rozhoduje zásoba a klíč. Nullable klíč nemusí zabránit více řádkům bez klíče. Přesný index, včetně částečné podmínky, je uveden ve slovníku.

FK zajišťuje existenci cíle, ale sám nezajišťuje, že cíl patří stejnému člověku. API musí kontrolovat vlastnictví, například u dávky navázané na jídlo. Tabulky bez přímého `user_id` mohou být osobními daty: aliasy se vlastní přes jídlo a účtenky přes zásobu. Naopak veřejný katalog a šablony parametrů jsou sdílené záznamy, které se nemažou s jedním účtem.

## Logické odstranění a výmaz účtu

Oprava deníku běžně zachovává řádek s tombstonem `is_deleted` nebo s `deleted_at` u jídla. Klient tak může dostat změnu a odstranit lokální zobrazení. FK kaskáda nastává při fyzickém DELETE, nikoli automaticky po nastavení tombstonu. Výpočty musí smazané vstupy samy vyřadit a případně přepočítat odvozené výsledky.

Úplný výmaz řídí `DataSubjectService.hard_delete` a registr `OWNED_TABLES` v pořadí dětí před rodiči. Zaznamená audit, potlačí subjekt v tréninku, řeší související artefakty a pokusí se odsunout soubory do koše. Potom odstraní příslušné DB řádky a účet a potvrdí transakci. Při selhání se pokouší soubory vrátit a databázi vrátit zpět; úklid souborů po úspěšném commitu může zůstat čekající. Odpověď rozlišuje počet smazaných souborů, čekající úklid a způsob jeho naplánování. Jde o koordinaci více úložišť, nikoli jednu atomickou SQL operaci pro vše.

Resetovací tokeny bez kaskádového FK se musí odstranit před účtem. Audit je z explicitního hard-delete vyňat a FK se nastaví na null. **To samo není plná anonymizace:** JSON starých/nových hodnot, číselná identita entity nebo síťový kontext mohou stále zůstat. Také studijní pozvánka má identity tvůrce a příjemce bez FK. Pseudonymní tréninkové vyloučení může záměrně přežít účet, aby jej starší záloha nevrátila do tréninku.

## SQL tabulky nejsou celé úložiště

Fotografie, zdravotní dokumenty, reportová cache, modelové/datasetové artefakty, souhlasové texty a provozní potvrzenky mohou být v souborech. Některé fronty, limity a cache mají procesový stav. Databázový dump proto není úplnou obnovou aplikace. [Zálohy](../../provoz/zalohy.md) a [obnova](../../provoz/obnova.md) vymezují soubory, klíče a pořadí navazujících kroků.

Export dat má jiný rozsah než záloha a výmaz. Čistě bezpečnostní tabulky některých tokenů vynechává; citlivé sloupce rediguje podle pravidel. Přítomnost hodnoty v DB nedává právo zveřejnit ji v dokumentaci, vyhledávacím indexu ani snímku obrazovky. Tato příručka obsahuje jen struktury a významy, žádné skutečné osobní řádky.
