# Připojení, hlídání a dostupnost wearables

[Technická příručka](README.md) · [Výběr hodnot](priorita-wearables.md) · [Kvalita dat](../medicina/kvalita-dat-wearables.md) · [Reference všech funkcí](../reference/backend/registr-wearables.md) · [Návod zdrojů](../uzivatel/zdravi-a-zdroje.md)

Centrální wearable_source_registry popisuje, které zdroje aplikace zná, jak doložit jejich připojení a jak vysvětlit přítomná nebo chybějící data. Současnými zdroji jsou Oura Ring, Garmin a Health Connect. Registr odděluje fakt připojení, volbu hlídání, data v konkrétním období a jednorázové vynechání ze zprávy.

Vlastník: serverové integrace a reportová vrstva. Celý modul má 57 významových karet. Původní služba s metrickým resolverem a 12 původními ORM modely prošla 77 izolovanými kontrolami. Dotazy na vlastníka, denní rozsah, tokeny a kotvy běžely ve SQLite v paměti; PostgreSQL časové agregace a upsert byly jen zkompilovány s výslovně dodanými odpověďmi. Úplné vykreslení reportu a fyzické přenosy tím ověřeny nejsou. [Platnost dokumentace](../zmeny/vydani.md).

## Čtyři různé otázky

| Otázka | Uložený nebo odvozený údaj | Co skutečně znamená |
|---|---|---|
| Je zdroj připojený? | connected: True/False/None | Server našel příslušnou evidenci; None znamená, že takový fakt neumí určit. |
| Chce uživatel zdroj hlídat? | intent a watch | Samostatná volba use, dont_use, pause. Bez volby se watch=True. |
| Jsou pro zprávu data? | data_days a reportový state | Počet datových dnů v daném období a stav used/connected_no_data/not_used. |
| Vynechal uživatel zdroj právě z této zprávy? | excluded_by_patient | Jednorázové vynechání s výslovným vysvětlením pro čtenáře zprávy. |

Volba hlídání nenahrazuje preference pořadí zdrojů a neodpojuje integraci. Při pauze mohou nová měření nadále přicházet. Záměr také sám nemaže historická data; report může zahrnout dřívější měření i od právě nehlídaného zdroje. Pravidla CGM a dávkování mají vlastní moduly. Návaznost registru na pokrytí a proaktivní zprávy popisují [proaktivní signály](proaktivni-signaly.md).

## Evidence připojení a času

| Zdroj | Připojení | Od kdy | Kotva posledních dat | Specifikace čerstvosti |
|---|---|---|---|---|
| Oura | Existuje vlastní OuraToken. | Nejstarší created_at tohoto tokenu. | Maximum OuraHeartrate.timestamp a OuraDailySleep.bedtime_end; teprve bez obou maximum created_at spánku. | Denní, interval 1 440 min, násobek 2: hranice 2 880 min. |
| Garmin | Vlastní DeviceToken typu garmin_ciq s revoked_at=None. | Nejstarší created_at mezi takovými neodvolanými tokeny. | Jen maximum GarminRealtimeReading.timestamp. | Realtime, interval 30 min, násobek 3: hranice 90 min. |
| Health Connect | None: pozitivní fakt server nezná. | Není. | Registr ji nedefinuje. | Čerstvost tímto registrem neměří. |

Oura detekce nezkoumá is_active ani expiraci. Garmin detekce nezkoumá expires_at ani poslední kontakt. **Connected tedy není potvrzení platného přihlášení nebo úspěšného sběru.** Tyto podmínky byly ověřeny na neaktivním/prošlém syntetickém tokenu. Platnost tokenu pro skutečný požadavek kontrolují jiné služby.

Kotva používá čas měření, kde je dostupný. Oura vrací také druh data nebo inserted, aby fallback na vložení nebyl zaměněn za čas měření. Samotná readiness bez spánku a tepu nezaloží Oura kotvu; samotný denní Garmin řádek nezaloží Garmin realtime kotvu. Budoucí čas se v kotvě nefiltruje. Helper _as_utc pouze přidá UTC naivnímu času; již zónové datum zachová bez převodu.

Klíč akce open_oura_app ze specifikace čerstvosti se liší od klíče textové rady oura_open_app pro rozcestník. Textové klíče dalších zdrojů jsou garmin_check_widget a health_connect_pull_refresh. Prázdný klíč se odvodí jako \<zdroj>_reconnect; starší nebo neznámý překlad může použít českou větu registru.

## Záměr uživatele a chybové větve

UserDataSource je jeden řádek na vlastníka a zdroj, se záměrem, původem set_by a časovými razítky. Bez řádku se žádný default nezapisuje. Watch_from_intent vrací False jen pro dont_use a pause; use, None i neznámá hodnota vracejí True. Is_watched vypne pouze přesné own.watch is False, nikoli libovolnou nepravdivou hodnotu.

Čtení záměrů má lazy import a při dostupnosti begin_nested vlastní SAVEPOINT. Chyba se loguje a vrátí prázdnou mapu, takže se přechodně uplatní chování „uživatel se nevyjádřil“. Jde o toleranci čtecí chyby, nikoli potvrzení, že uložené preference byly úspěšně načteny.

Set_source_intent validuje klíč, záměr a původ user/wizard/system. Provede PostgreSQL UPSERT na dvojici user_id/source_key. Při konfliktu přepíše záměr, původ a updated_at=now(), ale ponechá created_at. **Neprovádí commit** a chybu zápisu nepolyká. Povolení konkrétního klientského původu a potvrzení transakce řeší router.

User_wearable_sources načte záměry jednou, potom detekuje každý zdroj. Selhání detekce změní jen jeho connected na None; selhání since ponechá connected a vrátí since=None. Každou z těchto detekcí sám neobaluje SAVEPOINTem. Zachycení Python výjimky proto nelze samo považovat za důkaz obnovené PostgreSQL transakce.

Platform_connected_users dostane seznam ID a vrací per zdroj množinu vlastníků nebo None. Oura a Garmin mají hromadný dotaz; ostatní mohou postupně použít individuální detekci. První neznámý verdikt v této záloze dává None pro celý zdroj. Pro prázdná ID rychlé větve vracejí prázdnou množinu, záložní větev None. Volitelný isolate umožňuje volajícímu izolovat každý dotaz a obnovit neúspěšný savepoint. Tato platformní cesta sama nečte watch.

## Jak report odvozuje dostupnost

Přehled iteruje všechny registrované zdroje, zachovává fakt connected i záměr a pro klasifikaci používá následující pořadí:

| Situace | Stav reportu | Rada k obnovení |
|---|---|---|
| Zdroj je jednorázově vynechaný | not_used + excluded_by_patient=True, původní počet dnů zůstává uveden | Ne |
| Data v období existují, i při odpojení nebo pauze | used | Ne |
| Bez dat, connected=True a watch=True | connected_no_data | Ano |
| Bez dat a hlídání vypnuté, nepřipojeno nebo připojení neznámé | not_used | Ne |

Connected_no_data vyjadřuje připojení bez nalezených dat. Není důkaz konkrétní příčiny poruchy. Build_report_overview navíc převádí chybu počítání dnů na 0, takže tento stav může vzniknout i kvůli neúspěšnému dotazu.

Z výsledku se odvodí used, connected_no_data, not_used, any_wearable, seznam chybějících druhů dat a český souhrn. Any_wearable je pravda pro alespoň used nebo connected_no_data. Text summary při prázdném used začíná tvrzením, že pacient žádnou nositelnou elektroniku nepoužívá, a může teprve další větou uvést připojení bez dat nebo vynechání. **Při nejasnosti rozhodují konkrétní stavy a vysvětlení vynechání, nikoli tato úvodní věta samotná.**

Metric_has_source používá možnosti [metrického registru](priorita-wearables.md): True pro alespoň jeden used/connected_no_data zdroj, False bez něj a None bez přehledu. Nepotvrzuje měření konkrétní veličiny. Row_availability dává True při kladném počtu dnů; bez dat vrací False pro relevantní přítomný zdroj a None pro nepoužívaný. Proto musí volající předat skutečně zahrnutý počet i po vynechání.

Absence_for vrací důvod prázdné sekce. Kterýkoli used zdroj znamená, že sekce si obsah posoudí sama. Jinak má přednost „data chybí“ před „na přání vynecháno“ a potom „pacient nesbírá“. Při více zdrojích tedy mohou být současně různé okolnosti; výsledná věta respektuje toto pořadí.

## Počty dnů a časové hranice

Timestampové dotazy berou interval from včetně, to výlučně a seskupují podle lokálního dne v PostgreSQL. Denní tabulky mají uložené date; helper _local_dates převádí oba konce na lokální data bez odečtu koncového dne a _distinct_dates používá <=. Při konci období o půlnoci tak tato denní větev může zahrnout i následující den. Test s dvěma denními řádky na začátku a na nominálně vyloučeném konci je skutečně započetl.

Celkový počet zdroje je maximum dvou dílčích počtů, ne sjednocení jejich dat: Oura spánek/readiness, Garmin realtime/denní tabulka, HC tep/denní tabulka. Pokud jsou dny disjunktní, počet může být menší než jejich sjednocení. Počet řádkových dnů také nepotvrzuje naplněnost každé metriky.

Health Connect má v současném kódu repozitáře (N19, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) jednu výjimku: denní řádek se počítá, jen když má aspoň jednu z devíti měřených hodnot ([`hc_den_ma_hodnotu`](../reference/backend/health-connect-ingest-cas.md#SYMBOL-afbd34e7ca0ca993)). Řádek se samými null, který dřív ukládal telefon bez oprávnění, tak není den s daty v počtech, v záložním objemu kvality ani v pokrytí. Nula, například 0 kroků, je hodnota. Oura a Garmin dál počítají každý řádek a výše popsané zahrnutí koncového dne platí beze změny.

Výpočet kvality má vlastní krok: od koncového data odečte den. Tím se jeho období liší od uvedených denních počtů. [Výpočtová karta](../medicina/kvalita-dat-wearables.md) uvádí přesnou aritmetiku a omezení porovnání.

## Jednorázové vynechání ze zprávy

Data_models_for pouze vrací modely, nad nimiž může export omezit konkrétní build. Oura obsahuje spánek, readiness a tep; Garmin realtime, denní souhrny, aktivity a surové CIQ vzorky; HC denní souhrny a tep. Registry v tomto seznamu nevrací tokeny, párování ani agregační bookkeeping. Samotné volání helperu nic nemaže.

Excluded je mapa zdroj→původní počet dnů dodaná volajícím před skrytím. V přehledu pak takový zdroj nevstupuje do kvality a dostává explicitní větu s názvem a počtem dnů. Tato kapitola ověřuje rozhodovací vrstvu; úplné omezení všech reportových dotazů a render zprávy potřebují vlastní důkaz exportního modulu.

## Rozšíření a ověřitelnost

Nový záznam registru potřebuje jednoznačný klíč, lidské názvy, detekci, počty dnů, texty a volitelné adaptéry objemu/čerstvosti. Seznam metrik se odvozuje inverzí samostatného registru priorit. Je nutné zkontrolovat také spotřebitele a překlady: samotný nový záznam není důkaz úplné podpory zařízení ve všech obrazovkách a importech.

Reference obsahuje všech 57 symbolů včetně callbacku výběru nejlepšího dne. Ověření zahrnuje současně původní registry, avšak ne skutečnou PostgreSQL agregaci, externí účty, migrace, hodinky nebo klinické převzetí. Všechny pomocné soubory zůstaly v dokumentační složce.

Aktuální mobilní stav má [vlastní rozhodovací strom a API](stavy-zdroju-api.md),55 kontrol a11 karet. Rozlišuje osm stavů,7denní čekání a receiving_anyway. Tyto stavy se nesmějí zaměňovat s třemi reportovými stavy za období.

## Předání do HTML reportu

[Samostatná vrstva rendereru](report-dostupnost.md) přebírá zde správně rozlišené důvody. Současný náhradní box má jen větev no_data a společnou ostatní větev; u excluded_by_patient proto může správný text vynechání doplnit nepřesným tvrzením o nepoužívání zařízení. FIND611 byl ověřen původním producentem a přesným fragmentem Oury. Jde o jinou funkci než dříve popsaná nepřesnost summary_sentence (FIND346).
