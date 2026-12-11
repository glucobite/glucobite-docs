# Testy časových pásem a hlavičky reportu

**Vlastník oblasti:** vývoj / serverové reporty a jejich testy.  
**Stav ověření:** ručně přečtený zdroj, source-only; všechny níže uvedené kontrakty jsou `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 6. listopadu 2026, nikoli nové vydání, běh testů nebo potvrzení reportové služby. Modul `test_report_generated_stamp_tz_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, velikost a citace řetězců testu s diakritikou po commitu `98361b77b`; polohy definic se nezměnily).

| Zdroj | SHA-256 celého přečteného souboru | Rozsah |
|---|---|---|
| `backend/tests/test_report_generated_stamp_tz_2026_08.py` | `a80efa943be88b2d5e655f0699b66affc645bee5776b1bb139925fc347f58927` | `1–314`, celý modul |

[Reference](../README.md) · [Druhy důkazů a testovací prostředí](../../vyvoj/testovani.md) · [Reportové API](../../api/operace/report_html.md) · [Grafy reportu](../backend/report-grafy.md) · [Platnost zdrojů](../../zmeny/vydani.md)

Modul formuluje očekávání pro datum a čas v české hlavičce reportu, datum vyloučeného dne, zobrazení konce platnosti a označení období. Obsahuje **13 testovacích funkcí, sedm dalších funkcí a jednu vnořenou třídu**. Samostatná module-discovery položka není další funkcí. Slovo `generated` v názvu souboru se vztahuje k pojmenování testované oblasti; z této četby se nevyvozuje, že byl soubor automaticky vygenerovaný.

Jde o čtení skutečných asercí. Importované `routers.export_report` a `routers.report_html`, jejich modely a implementace se zde nečetly ani nespouštěly. Žádný skutečný report, účet, databáze nebo prostředí se neotevřely. Syntetická data a časy uvedené níže jsou přímo z testových vstupů; nejsou to údaje uživatele. Zdroj importuje `ast`, ale tato dokumentační práce žádný AST ani test nevykonala.

<a id="local-pymodule-backend-tests-test-report-generated-stamp-tz-2026-08-py"></a>
## Modul a příprava

**Existující klíč:** `LOCAL:PYMODULE:backend/tests/test_report_generated_stamp_tz_2026_08.py`. Není to nově založené kanonické ID. Modul při případném načtení definuje fixture, vlastní helpery a třináct případů; `routers.export_report` importuje již na úrovni modulu. Přehled testovacího prostředí neznamená, že se tyto importy nebo fixture nyní provedly.

Všechny testovací funkce jsou bez argumentů a mají anotaci návratu `None`. Při jejich případném běhu nevracejí doménový výsledek; vyžadují uvedené aserce, případně mohou skončit přes `pytest.skip` nebo nezachycenou výjimku. Samotný seznam níže není záznamem úspěšného sběru ani vykonání případů.

Lokální `setup_schema` je session fixture s jediným `yield`. Sama nevytváří tabulky a po `yield` nemá úklidový příkaz. Její shodné jméno s případnou vnější fixture není potvrzením izolace celé pytest sestavy: ostatní fixture, `conftest.py` a importované implementace tento omezený přezkum nepřebírá.

## Společná cesta hlavičky a úklid náhrad

`_header_stamps` nejprve získá modul reportu a vytvoří prázdný modelový payload. Teprve potom nastaví kontextové pásmo a nahradí `report_html.datetime` vlastní zmrazenou třídou. Payload tedy vzniká se samostatným čtením skutečných UTC hodin; tato četba není zmrazená náhradou hlavičky.

Uvnitř `try` zavolá `_build_html` s prázdnými seznamy, syntetickými texty `e` a `r` a lokalizací `cs`. V `finally` nejprve vrátí původní `datetime` a poté resetuje token kontextové proměnné. Tento úklid se provádí i při chybě z `_build_html`. Získání původního atributu a jeho nahrazení však nastávají před `try`; neočekávaná chyba v této přípravě nemá stejnou ochranu. Také chyba při samotném vrácení atributu může zabránit následujícímu resetu tokenu. Helper nemá vlastní zámek; dočasně mění atribut sdíleného modulu.

Po úklidu regulární výrazy vyhledají přesný popisek `Vygenerováno: ` s datem a minutami a popisek `Dnes (…)`. Chybějící shoda vyvolá aserci; změna popisku může případ porušit bez změny časového výpočtu. Tyto testy jsou kontraktem konkrétního textového tvaru, nikoli vizuální kontrolou HTML nebo důkazem shody současné importované implementace.

## Dohledatelné testovací případy

V každém následujícím případě znamená „požaduje“ pouze zdrojový assert contract, `NOT_EXECUTED`.

<a id="symbol-eee07771f1722060"></a>
### 1. Letní pražský večer

**ID:** `SYMBOL-eee07771f1722060` · **Funkce:** `test_2230_prague_summer_shows_today` · **Rozsah:** `118–123`.

Pro syntetický okamžik `2026-07-15 20:30 UTC` a `Europe/Prague` požaduje `_header_stamps` výstupy `15.07.2026 22:30` a `15.07.2026`. Ověřuje oba konkrétní řetězce; neověřuje všechny letní dny ani okamžik přechodu letního času.

<a id="symbol-5da113e89862d83c"></a>
### 2. Zimní pražský večer

**ID:** `SYMBOL-5da113e89862d83c` · **Funkce:** `test_2230_prague_winter_shows_today` · **Rozsah:** `126–131`.

Pro `2026-01-15 21:30 UTC` a `Europe/Prague` požaduje `15.01.2026 22:30` a `15.01.2026`. Jde o jeden zimní vstup, nikoli kontrolu všech časových přechodů.

<a id="symbol-2de0774b86498bb5"></a>
### 3. Letní půlnoc už patří následujícímu místnímu dni

**ID:** `SYMBOL-2de0774b86498bb5` · **Funkce:** `test_after_local_midnight_summer_is_not_yesterday_utc` · **Rozsah:** `137–146`.

Pro `2026-07-15 22:30 UTC` a `Europe/Prague` požaduje `16.07.2026 00:30` a `16.07.2026`. Aserce odděluje datum vstupu v UTC od očekávaného místního data.

<a id="symbol-a7c18d299e7867c9"></a>
### 4. Zimní půlnoc už patří následujícímu místnímu dni

**ID:** `SYMBOL-a7c18d299e7867c9` · **Funkce:** `test_after_local_midnight_winter_is_not_yesterday_utc` · **Rozsah:** `149–154`.

Pro `2026-01-15 23:30 UTC` a `Europe/Prague` požaduje `16.01.2026 00:30` a `16.01.2026`. Nezkouší neexistující nebo dvojznačnou místní hodinu při změně času.

<a id="symbol-12ca7b2e37f125cf"></a>
### 5. Oddělení simulovaného pásma serveru

**ID:** `SYMBOL-12ca7b2e37f125cf` · **Funkce:** `test_stamp_ignores_server_timezone` · **Rozsah:** `160–169`.

Předá okamžik `2026-07-15 20:30 UTC`, pásmo reportu `Europe/Prague` a pásmo falešné serverové větve `Pacific/Kiritimati`. Požaduje stále `15.07.2026 22:30` a `15.07.2026`. Nemění systémové pásmo serveru; pouze nastavuje vstup vlastní náhradě `now`.

<a id="symbol-84d214632b78aa3b"></a>
### 6. Jiné pásmo než Praha

**ID:** `SYMBOL-84d214632b78aa3b` · **Funkce:** `test_stamp_follows_non_prague_patient_timezone` · **Rozsah:** `172–180`.

Pro `2026-07-15 23:30 UTC` a `America/New_York` požaduje `15.07.2026 19:30` a `15.07.2026`. Pásmo je syntetický parametr testu, nikoli skutečné nastavení účtu.

<a id="symbol-25ff1d31ef8b7d42"></a>
### 7. Shodná vykreslená data obou popisků

**ID:** `SYMBOL-25ff1d31ef8b7d42` · **Funkce:** `test_generated_and_today_come_from_the_same_instant` · **Rozsah:** `186–190`.

Pro pevný okamžik `2026-07-15 21:59:59 UTC` a `Europe/Prague` rozdělí text vygenerování na první mezeře a požaduje shodu jeho datové části s textem `today`. Přes širší název **nepočítá volání hodin a nedokazuje jediné čtení času**. Náhrada pro libovolný počet volání vrací tentýž pevný okamžik.

<a id="symbol-dd752f907158238d"></a>
### 8. Přesná syntaktická forma naivního volání hodin

**ID:** `SYMBOL-dd752f907158238d` · **Funkce:** `test_report_html_has_no_naive_now` · **Rozsah:** `196–219`.

Při případném vykonání by načetl text souboru importovaného `report_html`, vytvořil Python AST a sbíral řádky volání tvaru `datetime.now()` bez pozičních i pojmenovaných argumentů. Aserce požaduje prázdný seznam. Tato dokumentace uvedený parser ani test nespustila.

Filtr vyžaduje přesný název objektu `datetime` a atribut `now`. Nezachytí alias, nepřímé volání nebo například volání s explicitním argumentem `None`; přítomnost argumentu sama nezaručuje timezone-aware hodnotu. Není to úplný důkaz absence všech naivních dat a časů.

<a id="symbol-4bef29bf5bc3beac"></a>
### 9. Výsledek lokálního časového helperu má časový posun

**ID:** `SYMBOL-4bef29bf5bc3beac` · **Funkce:** `test_report_now_local_is_timezone_aware` · **Rozsah:** `222–227`.

Vyvolá `_report_now_local()` a požaduje současně `tzinfo is not None` a `utcoffset() is not None`. Neověřuje konkrétní čas, pojmenované pásmo ani všechny vstupní cesty tohoto importovaného helperu.

<a id="symbol-713852afc38e53d3"></a>
### 10. Text konce platnosti

**ID:** `SYMBOL-713852afc38e53d3` · **Funkce:** `test_expiry_banner_is_in_patient_timezone_not_utc` · **Rozsah:** `233–249`.

Vytvoří pouze `SimpleNamespace` s `expires_at = 2026-07-15 20:30 UTC`. Po zavolání `_expiry_strings` s `cs` a explicitním `Europe/Prague` požaduje prefix `15.07.2026 22:30`, nepřítomnost textu `UTC` a přítomnost `CEST`. Druhé volání bez explicitního `tz` požaduje stejný datumový a časový prefix.

Druhý vrácený text zbývajícího času se v obou větvích ignoruje. Případ nemá skutečný reportový token, neověřuje expiraci služby, přístupová oprávnění ani aktuální konfiguraci výchozího pásma.

<a id="symbol-df166e98bdbbdff0"></a>
### 11. Popisek období má čtrnáct zahrnutých dní

**ID:** `SYMBOL-df166e98bdbbdff0` · **Funkce:** `test_period_range_matches_the_days_actually_included` · **Rozsah:** `286–298`.

Z helperu `_period_range` pro `Europe/Prague` požaduje přesnou dvojici `02.07.2026`, `15.07.2026`. Poté oba řetězce parsuje formátem `%d.%m.%Y` a vyžaduje rozdíl dní plus jedna rovný `14`. To je zdrojový kontrakt; zde se datumový výpočet ani renderer nevykonaly.

<a id="symbol-8ce09d3db668f47b"></a>
### 12. Vyloučený dnešní den se nemá vydávat za konec období

**ID:** `SYMBOL-8ce09d3db668f47b` · **Funkce:** `test_period_range_never_advertises_today` · **Rozsah:** `301–307`.

Pro dvě konkrétní pásma `UTC` a `America/New_York` vyvolá `_period_range` a v obou případech požaduje konec `15.07.2026` a začátek `02.07.2026`. Neprověřuje všechna pásma ani libovolný den; helper staví pevnou místní půlnoc 16. července.

<a id="symbol-00913a9dd6021460"></a>
### 13. Dva konkrétní netypické vstupy převodu dne

**ID:** `SYMBOL-00913a9dd6021460` · **Funkce:** `test_local_day_iso_is_fail_safe` · **Rozsah:** `310–314`.

Požaduje `_local_day_iso("") == ""` a pro syntetický text `nesmysl-není-datum` výsledek `nesmysl-ne`. Druhý případ tedy **nepožaduje prázdný fallback**. Název „fail safe“ není obecnou zárukou pro `None`, jiné typy nebo všechny neplatné datumové řetězce.

## Vlastní helpery, fixture a vnořená třída

Tyto jednotky mají vlastní rozhraní a účinky; nejsou dalšími test cases. Vstupní typy odrážejí jen deklaraci nebo přímo pozorované použití v tomto souboru. Konkrétní chybové kontrakty nečtených závislostí se nepřidávají.

<a id="symbol-1d0f61da6edc870a"></a>
### `_import_report_html`

**ID:** `SYMBOL-1d0f61da6edc870a` · **Rozsah:** `41–48` · **Rozhraní:** bez parametrů, vrací importovaný modul `report_html`, pokud import uspěje.

Používají jej ostatní vlastní helpery a přímé testy. Zachytí pouze `SyntaxError` z importu a předá `pytest.skip` text s vysvětlením požadavku Pythonu 3.12. Text není nezávislou diagnózou každého `SyntaxError`. Jiné importní, konfigurační nebo runtime chyby místně nezachytí. Import může mít účinky nečteného modulu; zde se neprovedl. Vrcholový import `export_report` před touto funkcí její skip ochranou neprochází.

<a id="symbol-0d07adb7c8b5d5bc"></a>
### `setup_schema`

**ID:** `SYMBOL-0d07adb7c8b5d5bc` · **Rozsah:** `53–55`, dekorátor na `52` · **Rozhraní:** session fixture bez parametrů, generátor s jediným `yield` bez hodnoty.

Vlastní tělo nemá přípravu DB, zápis ani příkaz po návratu z `yield`. Životní cyklus řídí pytest. Vnější fixture a celé testovací prostředí nejsou touto prázdnou lokální přípravou ověřené; nejde o důkaz, že libovolné spuštění modulu nemá přístup k DB.

<a id="symbol-c26301164eaa67ca"></a>
### `_empty_report_data`

**ID:** `SYMBOL-c26301164eaa67ca` · **Rozsah:** `58–70` · **Rozhraní:** bez parametrů, vrací objekt vytvořený přes `er.ReportDataResponse`.

Jednou přečte `datetime.now(timezone.utc)` a jeho ISO text předá současně do `period_from`, `period_to` a `generated_at`. Předá `period_days=14`, nově vytvořené `ReportCGMData`, `ReportInsulinData`, `ReportDataQuality` a prázdné `advanced`. Používají jej `_header_stamps` a `_period_range`.

Nevkládá reálná měření a sám nečte DB. Importované konstruktory a jejich validace však nejsou přezkoumané; případné chyby propagují. Vytváří čerstvý payload při každém volání a nemá vlastní cache nebo úklid.

<a id="symbol-31d8127d2e5f7e07"></a>
### `_fake_datetime_class`

**ID:** `SYMBOL-31d8127d2e5f7e07` · **Rozsah:** `73–88` · **Rozhraní:** `instant_utc: datetime` a `server_tz`; výsledkem je nová vnořená třída odvozená z `datetime`.

Uzavírá oba vstupy pro její `now`. Sám hodiny nečte ani nemění systémové pásmo. Typ a timezone-awareness předaného okamžiku nekontroluje; chyby převodu času se místně nezachytí. Volá jej `_header_stamps`; každý takový call vytváří novou třídu.

<a id="symbol-973e77a6c4c2a696"></a>
### `_fake_datetime_class._FrozenDatetime`

**ID:** `SYMBOL-973e77a6c4c2a696` · **Rozsah:** `81–86` · **Rozhraní:** vnořená podtřída `datetime`, vlastní definicí je pouze classmethod `now`.

Přes uzávěr přistupuje k pevnému okamžiku a serverovému pásmu. Nedefinuje vlastní konstruktor ani samostatné úložiště či čítač volání; zděděné rozhraní `datetime` se tímto zdrojovým řezem znovu neposuzuje. Třídu vrací `_fake_datetime_class` a helper hlavičky ji dočasně dosadí do importovaného modulu.

<a id="symbol-2afbe93599588a46"></a>
### `_fake_datetime_class._FrozenDatetime.now`

**ID:** `SYMBOL-2afbe93599588a46` · **Rozsah:** `83–86` · **Rozhraní:** classmethod s `cls` a volitelným `tz=None`; vrací `datetime` odvozený z uzavřeného pevného okamžiku.

Bez `tz` převede okamžik do `server_tz` a odstraní `tzinfo`; s explicitním `tz` jej převede do předaného pásma. `cls` k vlastnímu rozhodování nepoužívá. Nevytváří postupující čas a nepočítá volání. Neplatné vstupy či chyby `astimezone` propagují; metoda sama nemá vedlejší zápisy nebo úklid.

<a id="symbol-f0f4b9a019d85c08"></a>
### `_header_stamps`

**ID:** `SYMBOL-f0f4b9a019d85c08` · **Rozsah:** `91–112` · **Rozhraní:** `instant_utc: datetime`, `user_tz: str`, volitelné `server_tz=timezone.utc`; výstup `tuple[str, str]` pro text vygenerování a dne.

Prvních sedm testů poskytuje syntetický okamžik a pásmo. Helper vytváří payload, nastavuje token `er._report_tz_var`, dočasně mění `rh.datetime`, volá renderer a po úklidu extrahuje oba popisky. Úklid a jeho hranice jsou popsány výše. Neplatné jméno pásma, import, konstruktory a renderer mohou selhat; při nenalezených popiscích selžou výslovné aserce. Není to obecný HTML parser, HTTP klient ani izolovaný souběžný mockovací rámec.

<a id="symbol-6208d616248d596a"></a>
### `_period_range`

**ID:** `SYMBOL-6208d616248d596a` · **Rozsah:** `255–283` · **Rozhraní:** `user_tz: str`; výstup `tuple[str, str]` se zachyceným začátkem a koncem období.

Vytvoří `ZoneInfo(user_tz)` a pevnou místní půlnoc `2026-07-16 00:00`. Konec převede do UTC, začátek získá voláním nečteného `er.prague_period_start(today_local, 14)`. Do nového payloadu zapíše oba ISO texty jako `quality.data_from` a `quality.data_to`. Nastaví kontextové pásmo, zavolá `_build_html` a v `finally` resetuje token. **Nenahrazuje zde `rh.datetime` ani skutečné hodiny rendereru.**

Regex požaduje konkrétní text hlavičky `print-hdr`, název `GlucoBite Report`, dvě data a oddělovač `&#8211;`. Při neshodě selže aserce; jinak vrací dvě zachycené skupiny. První periodový test volá helper pro Prahu, druhý pro `UTC` a New York. Chyby pásma, importu, modelů, volaného helperu či rendereru se neobalují fallbackem. Kontrakty jejich implementací zůstávají mimo tento modul.

## Meze zdrojového důkazu

Očekávání zůstávají ručními zdrojovými kontrakty. Neproběhl pytest, import aplikace, AST kontrola, běh rendereru, změna časové zóny systému ani datumový přepočet. Karty neprokazují, že dnešní report požadované regexy a výsledky splní, ani že starší vykázané testy použily tento přesný zdroj. Nejde o schválení klinických výpočtů, doručování, skutečné expirace nebo celé reportové datové vrstvy.
