# Testy backendu: vypínání plánovačů, sdílení ven, životnost senzorů, serverová telemetrie, služby, vydané odkazy, skutečně podáno a jazyk souhlasu

**Vlastník oblasti:** vývoj / serverové testy: vypínání a supervize plánovačů, brána potvrzení sdílení reportu, výpočet a serverová záloha životnosti senzorů, serverová telemetrie chyb a jmenovka se souhlasem, služby kategorií, událostí jídel a auditu, seznam vydaných odkazů, skutečně podaná dávka a katalog a jazyk textů souhlasů.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_skutecne_podano_2026_09_25.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_scheduler_drain_2026_07.py` | `d2da4d549620dce1827bab2a05aa537c40744ba2fb2135adf57381d452575010` | 203 |
| `backend/tests/test_sdileni_ven_je_za_potvrzenim_2026_09_18.py` | `2aee2ffb638cfdd9890600d40b519c7b709197824ad12f7c1f6fecdabd7fef16` | 311 |
| `backend/tests/test_sensor_lifetime.py` | `05376cf5935969c8f4a46a159e15ee3aa639ba81b2d206b0eb597000ac7d21f4` | 281 |
| `backend/tests/test_sensor_sessions_2026_08.py` | `71f1611edd20abe26fd95e211d7c6bedce8deb09dfbf1905b815c263cbfbbbb2` | 471 |
| `backend/tests/test_server_error_telemetry_2026_08.py` | `eda3eec1afa413890fc48bb8f2a53dce4b539e051ad7eed6ea359928506df1c4` | 1114 |
| `backend/tests/test_services.py` | `69af3aca2d998a2ef5687138fa0b570df27de2a710e6d5fc8ad4a9a552c4a2b4` | 232 |
| `backend/tests/test_seznam_vydanych_odkazu_2026_09_19.py` | `ac50e4cfbfdd949159a9fb97f1d5fef32666a253be950c2b75dbc53738b8b362` | 300 |
| `backend/tests/test_skutecne_podano_2026_09_25.py` | `8c11f3b09bb56d4b87f65bd725518e84fdb536e0538044554b2b510491bcdab0` | 259 |
| `backend/tests/test_souhlas_bez_textu_se_nenabizi_2026_09_18.py` | `6779b55f9e4090dbd0f1e0c9d08e9acf0e911a41872eb3d6732c49578f71afbc` | 682 |
| `backend/tests/test_souhlas_nese_jazyk_ktery_clovek_videl_2026_09_22.py` | `2bc01d1b7b568b75fbbc5e79af9fdb61b113dabac35d81e5f11f79d689b536ae` | 322 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md) · [Export a tokeny reportu](../backend/report-export-tokeny-csv.md) · [Senzorové relace a životnost](../backend/senzorove-relace-zivotnost.md) · [Serverový sběr chyb](../backend/serverovy-sber-chyb.md) · [Katalog souhlasů](../backend/souhlasy-katalog.md) · [Služba souhlasů](../backend/souhlasy-sluzba.md)

Deset serverových testových modulů z července až září 2026 hlídá vypínání plánovačů, potvrzení před vydáním veřejného odkazu na report a seznam vydaných odkazů, výpočet a serverovou zálohu životnosti senzoru CGM, serverovou telemetrii chyb bez údajů o pacientovi, starší služby kategorií, událostí jídel a auditu, zápis skutečně podané dávky a katalog a jazyk textů souhlasů. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o těchto částech serveru

Testy nedokládají, že plánovače, sdílení, telemetrie ani souhlasy fungují v provozu. Dokládají jen návratové hodnoty funkcí, odpovědi rout v testovacím prostředí, tvar modelů a texty zdrojů nad syntetickými daty; část modulů (4, 6, 8 a 10) pracuje s testovací PostgreSQL z conftestu. Příklady:

- [Modul 1, případ 1](#symbol-f0d38b11126428e3): rozběhnutý tik plánovače při vypínání doběhne a nezruší se.
- [Modul 2, případ 3](#symbol-c2300e722b212e29): odmítnutí sdílení zastaví vydání odkazu chybou 422 se srozumitelnou hláškou.
- [Modul 2, případ 6](#symbol-ca7fa917d7ea65e4): za potvrzení se bere jen přesně `True`; jiné hodnoty vrátí „nevíme“.
- [Modul 3, případ 5](#symbol-ba31159c512e4a93): zbývající dny senzoru se zaokrouhlují dolů.
- [Modul 4, případ 14](#symbol-c74e63b884e4c718): detekce z LibreLinkUp aktivaci jen nabídne a po založení session ji označí jako sledovanou.
- [Modul 5, případ 1](#symbol-20c4d76effd4f1a3): serverový log s údaji o pacientovi projde do uloženého řádku bez nich, technický obsah zůstane.
- [Modul 5, případ 38](#symbol-0a9924c781787f7e): při selhání dotazu na souhlas se chyba uloží bez jmenovky uživatele.
- [Modul 7, případ 8](#symbol-22bbab1b78e57d81): zneplatnění odkazu má přednost před vypršením (v kopii logiky v testu).
- [Modul 8, případ 1](#symbol-b0899ada05bee83d): pozorovaná dávka se zapíše vedle přijatého plánu a plán se nepřepíše.
- [Modul 9, případ 9](#symbol-8e50b3b005e72492): souhlas s účelem bez textu se odmítne dřív, než se sáhne na databázi.
- [Modul 10, případ 5](#symbol-437c8f0ae8b6373a): doklad o souhlasu nese jazyk skutečně zobrazeného textu vedle vyžádaného jazyka.

Řada případů čte produkční zdroje jen jako text (`inspect.getsource`, `ast` nebo čtení souboru) a hledá v nich řetězce; meze to u každého případu uvádějí. Testovací hesla, e-maily, IP adresy a syntetické identifikátory ze zdroje se na této stránce neopisují.

V souborech je 324 evidovaných identit: 199 terminálních test cases, 103 vlastních pomocných definic (30 definic nejvyšší úrovně včetně fixture a tříd, 46 metod tříd a 27 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 12 vnořených lambd (10 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v sekundách, hodinách a dnech (životnost senzoru jako celé 24h bloky), dávky v jednotkách U jako syntetická vstupní data, počty jako celá čísla. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; modul 8 zapisuje pozorovanou dávku vedle přijatého plánu, výpočet návrhu se v něm nehodnotí.

- [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md), [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md), [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md) a [CALC-SENSOR-NOTIFICATION-INSTANTS](../../technika/senzorove-relace-zivotnost.md) — výchozí délky, odpočet životnosti, rodina a detekce aktivace senzoru a předstih upozornění (moduly 3 a 4).
- [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md) — přijatý plán, opakované přijetí a první pozorovaná dávka (modul 8).
- [CALC-DASHBOARD-RECONSENT](../../technika/dohled-server-souhlasy-studie.md) — počty čekajících a osob po lhůtě v dohledu souhlasů (modul 9).

Moduly 1, 2, 5, 6, 7 a 10 CALC kartu nemají: kontrolují vypínání plánovačů, bránu sdílení, sběr telemetrie, uložení ve službách, stav odkazů a jazyk dokladu, ne výpočet; totéž platí pro případy migrací a souhrnu reportu v modulu 8 a pro katalog souhlasů v modulu 9. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_scheduler_drain_2026_07.py`

**Zdroj:** `backend/tests/test_scheduler_drain_2026_07.py`

Modul podle docstringu hlídá nález AUD8-035 (31. 7. 2026): nekonečné smyčky plánovačů vznikaly holým `asyncio.create_task`, nikdo je nedohlížel a při vypnutí se nezastavovaly. Případy volají [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), [`shutdown_scheduler_tasks`](../backend/zivotni-cyklus.md#symbol-8ac41519329e6440), [`scheduler_sleep`](../backend/zivotni-cyklus.md#symbol-144624b9140bbb5c) a [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) z `utils.tasks` (importovaného jako `ut`) nad krátkými vnořenými smyčkami; případy s takovou smyčkou ji spouštějí v nové smyčce událostí přes [`_run`](#symbol-346da5000210a132) (`asyncio.run`). Automatická fixture [`_clean_registry`](#symbol-a94db27e64b06d89) před případem i po něm volá [`reset_scheduler_stop`](../backend/zivotni-cyklus.md#symbol-f88a904e1544cf64) a vyprázdní registr `ut._scheduler_tasks`; [`setup_schema`](#symbol-d5073c38a487e177) přepisuje databázovou fixture conftestu. Docstring uvádí spuštění s `--noconftest` bez PostgreSQL. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Časové meze jsou v sekundách a závisí na skutečném čase běhu.

### Dohledatelné test cases

<a id="symbol-f0d38b11126428e3"></a>
#### 1. Rozběhnutý tik doběhne dřív, než vypnutí skončí

**ID:** `SYMBOL-f0d38b11126428e3` · **Funkce:** `39–62` · **Původní název:** `test_running_tick_finishes_before_shutdown_returns`

**Příprava:** Vnořená smyčka [`test_running_tick_finishes_before_shutdown_returns.loop_`](#symbol-16799a960df2c9b1) dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu: nastaví `started`, spí 0,2 s („DB práce“), nastaví `finished` a čeká přes [`scheduler_sleep`](../backend/zivotni-cyklus.md#symbol-144624b9140bbb5c) 600 s. Vnořený scénář [`test_running_tick_finishes_before_shutdown_returns.scenario`](#symbol-6f006673fa5ccd06) ji spustí pod jménem `fake`, po 0,05 s zavolá [`shutdown_scheduler_tasks`](../backend/zivotni-cyklus.md#symbol-8ac41519329e6440) s `grace=1.0` a `cancel_timeout=0.5`.

**Požadovaný assert contract:** Příznaky `started` i `finished` jsou pravdivé (tik nebyl useknutý) a vypnutí vrátí 0 zrušených úloh.

**Meze:** Smyčka je testová atrapa se strukturou podle komentáře shodnou s reálnými monitory; skutečné monitory v `tasks/*.py` ani databáze se nespouštějí. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-6194eddb2b5c38b2"></a>
#### 2. Smyčka spící mezi tiky skončí hned a bez zrušení

**ID:** `SYMBOL-6194eddb2b5c38b2` · **Funkce:** `65–84` · **Původní název:** `test_idle_loop_exits_immediately_without_cancel`

**Příprava:** Vnořená smyčka [`test_idle_loop_exits_immediately_without_cancel.loop_`](#symbol-bee4cc307d065c0b) jen čeká přes [`scheduler_sleep`](../backend/zivotni-cyklus.md#symbol-144624b9140bbb5c) 3600 s; scénář [`test_idle_loop_exits_immediately_without_cancel.scenario`](#symbol-7e70d924e3547144) ji spustí jako `idler`, po 0,05 s změří dobu [`shutdown_scheduler_tasks`](../backend/zivotni-cyklus.md#symbol-8ac41519329e6440) (`grace=1.0`, `cancel_timeout=0.3`).

**Požadovaný assert contract:** Počet zrušených úloh je 0 a vypnutí trvá méně než 0,5 s (`elapsed < 0.5`).

**Meze:** Docstring uvádí intervaly reálných plánovačů 5 min až 12 h; test používá jen 3600 s. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-b3c0a3dfbf185292"></a>
#### 3. Smyčka v obyčejném spánku se zruší v časovém stropu

**ID:** `SYMBOL-b3c0a3dfbf185292` · **Funkce:** `87–102` · **Původní název:** `test_uninterruptible_sleep_is_cancelled_within_bound`

**Příprava:** Vnořená smyčka [`test_uninterruptible_sleep_is_cancelled_within_bound.loop_`](#symbol-9c973c8b8198575e) spí obyčejným `asyncio.sleep(3600)`; scénář [`test_uninterruptible_sleep_is_cancelled_within_bound.scenario`](#symbol-2cd1ef12a1644170) ji spustí jako `sleeper` a změří [`shutdown_scheduler_tasks`](../backend/zivotni-cyklus.md#symbol-8ac41519329e6440) s `grace=0.3` a `cancel_timeout=0.3`.

**Požadovaný assert contract:** Vypnutí vrátí 1 zrušenou úlohu a trvá méně než 1,5 s.

**Meze:** Ověřuje jednu smyčku; strop 1,5 s je volnější než součet obou limitů. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-458cc24c322aad29"></a>
#### 4. Vypnutí má strop i u smyčky, která signál ignoruje

**ID:** `SYMBOL-458cc24c322aad29` · **Funkce:** `105–120` · **Původní název:** `test_shutdown_is_bounded_even_if_loop_ignores_signal`

**Příprava:** Vnořená smyčka [`test_shutdown_is_bounded_even_if_loop_ignores_signal.stubborn`](#symbol-0532f60f472b1455) běží `while True` se spánkem 0,01 s a signál zastavení nečte; scénář [`test_shutdown_is_bounded_even_if_loop_ignores_signal.scenario`](#symbol-589d2db8dfac0e6f) ji spustí jako `stubborn` a změří vypnutí s `grace=0.3` a `cancel_timeout=0.3`.

**Požadovaný assert contract:** Vypnutí vrátí 1 zrušenou úlohu a trvá méně než 1,5 s.

**Meze:** Smyčka zrušení přes `CancelledError` nepotlačuje; případ smyčku, která by zrušení spolkla, nezkouší. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-8cf496cdc7c25086"></a>
#### 5. Pád smyčky se objeví v logu

**ID:** `SYMBOL-8cf496cdc7c25086` · **Funkce:** `123–138` · **Původní název:** `test_crashed_loop_is_reported`

**Příprava:** `monkeypatch` nahradí `ut.logger.error` lambdou, která ukládá dvojice událost a klíčové argumenty. Vnořená korutina [`test_crashed_loop_is_reported.boom`](#symbol-f842e097dca69513) vyhodí `RuntimeError` s textem „prasklo“; scénář [`test_crashed_loop_is_reported.scenario`](#symbol-c5fb9ba3a9424db5) ji spustí přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524) jako `boomer` a počká 0,05 s.

**Požadovaný assert contract:** Mezi zachycenými chybami je událost `scheduler.crashed` a žádná zachycená hodnota `task_name` neobsahuje text výjimky „prasklo“.

**Meze:** Kontroluje jen volání `logger.error`, ne skutečný výstup logu; vypnutí plánovače se v případu nevolá (registr vyčistí automatická fixture). Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-da744b4e9f308ae4"></a>
#### 6. Tiché ukončení smyčky mimo vypnutí se hlásí

**ID:** `SYMBOL-da744b4e9f308ae4` · **Funkce:** `141–155` · **Původní název:** `test_silent_exit_is_reported`

**Příprava:** Stejná náhrada `ut.logger.error` jako v případu 5; vnořená korutina [`test_silent_exit_is_reported.quitter`](#symbol-5da77044edd79568) hned vrátí; scénář [`test_silent_exit_is_reported.scenario`](#symbol-7dfc44d5bc02e324) ji spustí jako `quitter` a počká 0,05 s.

**Požadovaný assert contract:** Mezi zachycenými chybami je událost `scheduler.exited_unexpectedly`.

**Meze:** Úroveň a další pole záznamu případ nekontroluje. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-7ffa16b5abfc8cd7"></a>
#### 7. Všechny moduly plánovačů používají přerušitelný vzor

**ID:** `SYMBOL-7ffa16b5abfc8cd7` · **Funkce:** `158–173` · **Původní název:** `test_all_scheduler_modules_use_the_pattern`

**Příprava:** Projde soubory `backend/tasks/*.py`; vynechá ty, které neobsahují text `async def schedule`.

**Požadovaný assert contract:** Žádný zbylý soubor nesmí postrádat text `while not scheduler_stopping():` a žádný nesmí obsahovat `await asyncio.sleep(CHECK_INTERVAL_SEC)`; seznam provinilců je prázdný.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Jiné jméno intervalové konstanty nebo jiný zápis spánku kontrola nezachytí; moduly mimo `tasks/` se nečtou. Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-27bfa635c9c0d0ef"></a>
#### 8. `main.py` spouští plánovače pod supervizí

**ID:** `SYMBOL-27bfa635c9c0d0ef` · **Funkce:** `176–185` · **Původní název:** `test_main_starts_schedulers_supervised`

**Příprava:** Přečte text `backend/main.py`.

**Požadovaný assert contract:** Regulární výraz `asyncio\.create_task\(\s*schedule_\w+` nenajde žádný výskyt a text `start_scheduler(` se v souboru vyskytuje aspoň 11krát.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Počet 11 odpovídá větě docstringu o jedenácti smyčkách; že každý výskyt spouští jinou smyčku, test nerozlišuje. Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

<a id="symbol-8f1dcfef569cbe8c"></a>
#### 9. Registr drží silnou referenci na úlohu

**ID:** `SYMBOL-8f1dcfef569cbe8c` · **Funkce:** `188–203` · **Původní název:** `test_registry_holds_strong_reference`

**Příprava:** Vnořená smyčka [`test_registry_holds_strong_reference.loop_`](#symbol-d886b7b64c7aad97) spí po 0,01 s, dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu; scénář [`test_registry_holds_strong_reference.scenario`](#symbol-68bd7ec0f45fd121) ji spustí jako `ref`, po 0,02 s přečte velikost `ut._scheduler_tasks`, zavolá vypnutí (`grace=0.2`, `cancel_timeout=0.2`) a přečte velikost znovu.

**Požadovaný assert contract:** Před vypnutím je v registru 1 úloha, po vypnutí 0.

**Meze:** Ochranu před úklidem paměti (GC) případ přímo nezkouší; dokládá jen obsah registru. Výsledek závisí na skutečném čase a plánování smyčky událostí (krátká čekání 0,05 s). Vazba: bez CALC karty (případ kontroluje zastavení a supervizi plánovačů nebo text zdroje, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-scheduler-drain-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_scheduler_drain_2026_07.py` · **Umístění:** `1–203` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález AUD8-035 (holé `asyncio.create_task`, chybějící supervize a vypnutí, které dřív uvolnilo engine pod běžícím tikem). Importuje `asyncio`, `time`, `pytest` a `utils.tasks` jako `ut`. Bez `pytestmark`.

<a id="symbol-d5073c38a487e177"></a>
#### `setup_schema`

**ID:** `SYMBOL-d5073c38a487e177` · **Umístění:** `21–23` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-a94db27e64b06d89"></a>
#### `_clean_registry`

**ID:** `SYMBOL-a94db27e64b06d89` · **Umístění:** `27–32` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) bez vstupu: před případem i po něm zavolá [`reset_scheduler_stop`](../backend/zivotni-cyklus.md#symbol-f88a904e1544cf64) a vyprázdní `ut._scheduler_tasks`. Jménem ji žádný případ nežádá.

<a id="symbol-346da5000210a132"></a>
#### `_run`

**ID:** `SYMBOL-346da5000210a132` · **Umístění:** `35–36` · **Role:** pomocná definice

Vstup: korutina. Spustí ji v nové smyčce událostí přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 7 z 9 případů modulu (č. 1, 2, 3, 4, 5, 6, 9).

<a id="symbol-16799a960df2c9b1"></a>
#### `test_running_tick_finishes_before_shutdown_returns.loop_` (vnořená funkce)

**ID:** `SYMBOL-16799a960df2c9b1` · **Umístění:** `47–53` · **Role:** pomocná definice · **Vlastník:** [případ 1.1 `test_running_tick_finishes_before_shutdown_returns`](#symbol-f0d38b11126428e3)

Vnořená asynchronní smyčka bez vstupu: dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu, nastaví `started`, spí 0,2 s, nastaví `finished` a čeká přes [`scheduler_sleep`](../backend/zivotni-cyklus.md#symbol-144624b9140bbb5c) 600 s. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 56.

<a id="symbol-6f006673fa5ccd06"></a>
#### `test_running_tick_finishes_before_shutdown_returns.scenario` (vnořená funkce)

**ID:** `SYMBOL-6f006673fa5ccd06` · **Umístění:** `55–58` · **Role:** pomocná definice · **Vlastník:** [případ 1.1 `test_running_tick_finishes_before_shutdown_returns`](#symbol-f0d38b11126428e3)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s a vrátí výsledek [`shutdown_scheduler_tasks`](../backend/zivotni-cyklus.md#symbol-8ac41519329e6440) (`grace=1.0`, `cancel_timeout=0.5`). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 60.

<a id="symbol-bee4cc307d065c0b"></a>
#### `test_idle_loop_exits_immediately_without_cancel.loop_` (vnořená funkce)

**ID:** `SYMBOL-bee4cc307d065c0b` · **Umístění:** `71–73` · **Role:** pomocná definice · **Vlastník:** [případ 1.2 `test_idle_loop_exits_immediately_without_cancel`](#symbol-6194eddb2b5c38b2)

Vnořená asynchronní smyčka bez vstupu: dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu, čeká přes [`scheduler_sleep`](../backend/zivotni-cyklus.md#symbol-144624b9140bbb5c) 3600 s. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 76.

<a id="symbol-7e70d924e3547144"></a>
#### `test_idle_loop_exits_immediately_without_cancel.scenario` (vnořená funkce)

**ID:** `SYMBOL-7e70d924e3547144` · **Umístění:** `75–80` · **Role:** pomocná definice · **Vlastník:** [případ 1.2 `test_idle_loop_exits_immediately_without_cancel`](#symbol-6194eddb2b5c38b2)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s, změří dobu vypnutí (`grace=1.0`, `cancel_timeout=0.3`) přes `time.monotonic` a vrátí počet zrušených úloh a dobu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 82.

<a id="symbol-9c973c8b8198575e"></a>
#### `test_uninterruptible_sleep_is_cancelled_within_bound.loop_` (vnořená funkce)

**ID:** `SYMBOL-9c973c8b8198575e` · **Umístění:** `89–91` · **Role:** pomocná definice · **Vlastník:** [případ 1.3 `test_uninterruptible_sleep_is_cancelled_within_bound`](#symbol-b3c0a3dfbf185292)

Vnořená asynchronní smyčka bez vstupu: dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu, spí obyčejným `asyncio.sleep(3600)`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 94.

<a id="symbol-2cd1ef12a1644170"></a>
#### `test_uninterruptible_sleep_is_cancelled_within_bound.scenario` (vnořená funkce)

**ID:** `SYMBOL-2cd1ef12a1644170` · **Umístění:** `93–98` · **Role:** pomocná definice · **Vlastník:** [případ 1.3 `test_uninterruptible_sleep_is_cancelled_within_bound`](#symbol-b3c0a3dfbf185292)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s, změří dobu vypnutí (`grace=0.3`, `cancel_timeout=0.3`) a vrátí počet zrušených úloh a dobu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 100.

<a id="symbol-0532f60f472b1455"></a>
#### `test_shutdown_is_bounded_even_if_loop_ignores_signal.stubborn` (vnořená funkce)

**ID:** `SYMBOL-0532f60f472b1455` · **Umístění:** `107–109` · **Role:** pomocná definice · **Vlastník:** [případ 1.4 `test_shutdown_is_bounded_even_if_loop_ignores_signal`](#symbol-458cc24c322aad29)

Vnořená asynchronní smyčka bez vstupu: `while True` se spánkem 0,01 s; signál zastavení nečte. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 112.

<a id="symbol-589d2db8dfac0e6f"></a>
#### `test_shutdown_is_bounded_even_if_loop_ignores_signal.scenario` (vnořená funkce)

**ID:** `SYMBOL-589d2db8dfac0e6f` · **Umístění:** `111–116` · **Role:** pomocná definice · **Vlastník:** [případ 1.4 `test_shutdown_is_bounded_even_if_loop_ignores_signal`](#symbol-458cc24c322aad29)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s, změří dobu vypnutí (`grace=0.3`, `cancel_timeout=0.3`) a vrátí počet zrušených úloh a dobu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 118.

<a id="symbol-f842e097dca69513"></a>
#### `test_crashed_loop_is_reported.boom` (vnořená funkce)

**ID:** `SYMBOL-f842e097dca69513` · **Umístění:** `129–130` · **Role:** pomocná definice · **Vlastník:** [případ 1.5 `test_crashed_loop_is_reported`](#symbol-8cf496cdc7c25086)

Vnořená asynchronní funkce bez vstupu: vyhodí `RuntimeError` s textem „prasklo“. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 133.

<a id="symbol-c5fb9ba3a9424db5"></a>
#### `test_crashed_loop_is_reported.scenario` (vnořená funkce)

**ID:** `SYMBOL-c5fb9ba3a9424db5` · **Umístění:** `132–134` · **Role:** pomocná definice · **Vlastník:** [případ 1.5 `test_crashed_loop_is_reported`](#symbol-8cf496cdc7c25086)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s; nic nevrací a vypnutí nevolá. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 136.

<a id="symbol-5da77044edd79568"></a>
#### `test_silent_exit_is_reported.quitter` (vnořená funkce)

**ID:** `SYMBOL-5da77044edd79568` · **Umístění:** `147–148` · **Role:** pomocná definice · **Vlastník:** [případ 1.6 `test_silent_exit_is_reported`](#symbol-da744b4e9f308ae4)

Vnořená asynchronní funkce bez vstupu: hned vrátí `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 151.

<a id="symbol-7dfc44d5bc02e324"></a>
#### `test_silent_exit_is_reported.scenario` (vnořená funkce)

**ID:** `SYMBOL-7dfc44d5bc02e324` · **Umístění:** `150–152` · **Role:** pomocná definice · **Vlastník:** [případ 1.6 `test_silent_exit_is_reported`](#symbol-da744b4e9f308ae4)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,05 s; nic nevrací a vypnutí nevolá. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 154.

<a id="symbol-d886b7b64c7aad97"></a>
#### `test_registry_holds_strong_reference.loop_` (vnořená funkce)

**ID:** `SYMBOL-d886b7b64c7aad97` · **Umístění:** `190–192` · **Role:** pomocná definice · **Vlastník:** [případ 1.9 `test_registry_holds_strong_reference`](#symbol-8f1dcfef569cbe8c)

Vnořená asynchronní smyčka bez vstupu: dokud [`scheduler_stopping`](../backend/zivotni-cyklus.md#symbol-5760f4ce03b4968b) nevrátí pravdu, spí po 0,01 s. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 195.

<a id="symbol-68bd7ec0f45fd121"></a>
#### `test_registry_holds_strong_reference.scenario` (vnořená funkce)

**ID:** `SYMBOL-68bd7ec0f45fd121` · **Umístění:** `194–199` · **Role:** pomocná definice · **Vlastník:** [případ 1.9 `test_registry_holds_strong_reference`](#symbol-8f1dcfef569cbe8c)

Vnořená asynchronní funkce případu bez vstupu: spustí smyčku případu přes [`start_scheduler`](../backend/zivotni-cyklus.md#symbol-a6cf7e31268d9524), krátce počká 0,02 s, přečte velikost registru `ut._scheduler_tasks`, zavolá vypnutí (`grace=0.2`, `cancel_timeout=0.2`) a vrátí velikost registru před vypnutím a po něm. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 201.

## Modul 2: `test_sdileni_ven_je_za_potvrzenim_2026_09_18.py`

**Zdroj:** `backend/tests/test_sdileni_ven_je_za_potvrzenim_2026_09_18.py`

Modul podle docstringu hlídá `POST /export/generate`, tedy vydání veřejného odkazu na report s platností 48 h. Od 18. 9. 2026 je branou potvrzení jednorázového úkonu [`_potvrzeni_sdileni`](../backend/report-export-tokeny-csv.md#symbol-6fa136bf79071cd8) místo dřívějšího souhlasu `REPORT_SHARING`. Docstring popisuje tři stavy pole `sharing_acknowledged`: `False` zastaví úkon chybou 422, `True` vrátí čas potvrzení jako doklad a `None` (starší APK pole neposílá) úkon nezastaví a doklad zůstane prázdný. Bránu získává [`_potvrzeni`](#symbol-692241524ee7b1b8) importem z `routers.export_report`; tělo požadavku nahrazuje třída [`_Telo`](#symbol-019a8b485c18e49a); pevný čas `_NYNI` (18. 9. 2026 12:00 UTC) nemá vlastní identitu. Bloky B až D čtou schéma, model, migraci 0084 a zdroje routerů jako text nebo přes `ast` a `inspect`. Docstring výslovně netvrdí, že potvrzení nejde obejít vlastním HTTP klientem. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-31ba336c32b5c5f0"></a>
#### 1. Brána existuje a endpoint ji opravdu volá

**ID:** `SYMBOL-31ba336c32b5c5f0` · **Funkce:** `70–92` · **Původní název:** `test_brana_existuje_a_endpoint_ji_vola`

**Příprava:** Rozparsuje `routers/export_report.py` modulem `ast` a najde funkci `generate_report`.

**Požadovaný assert contract:** Funkce [`generate_report`](../backend/report-export-tokeny-csv.md#symbol-cb100ebd8738962c) existuje a mezi jmény přímo volanými v jejím těle (volání `ast.Call` s `ast.Name`) je `_potvrzeni_sdileni`.

**Meze:** Statická analýza textu; nespouští endpoint a nezjišťuje, ve které větvi a s jakými argumenty se brána volá. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-1c1e66d3f32589d2"></a>
#### 2. Potvrzení se řeší dřív, než se sáhne na databázi

**ID:** `SYMBOL-1c1e66d3f32589d2` · **Funkce:** `95–115` · **Původní název:** `test_potvrzeni_se_pta_drive_nez_se_sahne_na_databazi`

**Příprava:** Importuje `routers.export_report` a přes `inspect.getsource` přečte zdroj [`generate_report`](../backend/report-export-tokeny-csv.md#symbol-cb100ebd8738962c).

**Požadovaný assert contract:** Pozice textu `_potvrzeni_sdileni(` je nalezena, nejmenší pozice z `db.add` a `db.execute` je nalezena a pozice brány je menší.

**Meze:** Měří pořadí v textu funkce, ne pořadí za běhu; jiné přístupy k databázi než tyto dva řetězce nezohledňuje. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-c2300e722b212e29"></a>
#### 3. Odmítnutí zastaví úkon a řekne proč

**ID:** `SYMBOL-c2300e722b212e29` · **Funkce:** `133–168` · **Původní název:** `test_odmitnuti_zastavi_ukon_a_rekne_proc`

**Příprava:** Zavolá bránu z [`_potvrzeni`](#symbol-692241524ee7b1b8) s tělem [`_Telo`](#symbol-019a8b485c18e49a) s hodnotou `False` a časem `_NYNI`.

**Požadovaný assert contract:** Vyhodí `HTTPException` se stavem 422; text `detail` obsahuje „veřejný odkaz“, „vyprší“ a „zneplatnit“.

**Meze:** Komentář v těle popisuje historii aserce na slovo „zneplatnit“ (19. 9. zakázané, po vzniku seznamu vydaných odkazů zase vyžadované). Celé znění hlášky test nekontroluje. Endpoint se nevolá, jen funkce brány. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-5efa06c446a449e1"></a>
#### 4. Potvrzení zanechá doklad

**ID:** `SYMBOL-5efa06c446a449e1` · **Funkce:** `171–173` · **Původní název:** `test_potvrzeni_zanecha_doklad`

**Příprava:** Brána s tělem [`_Telo`](#symbol-019a8b485c18e49a) s hodnotou `True` a časem `_NYNI`.

**Požadovaný assert contract:** Vrátí přesně `_NYNI`.

**Meze:** Že se vrácený čas uloží do `sharing_acknowledged_at` tokenu, případ nekontroluje; dokládá jen návratovou hodnotu brány. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-6bc04da73f82e12e"></a>
#### 5. Chybějící pole je „nevíme“ a nezastaví zprávu pro lékaře

**ID:** `SYMBOL-6bc04da73f82e12e` · **Funkce:** `176–191` · **Původní název:** `test_chybejici_pole_je_nevime_a_nezastavi_zpravu_pro_lekare`

**Příprava:** Brána nejprve s tělem [`_Telo`](#symbol-019a8b485c18e49a) s hodnotou `None`, pak s tělem `None` (požadavek úplně bez těla), vždy s časem `_NYNI`.

**Požadovaný assert contract:** V obou případech vrátí `None` a nevyhodí výjimku.

**Meze:** Docstring zdůvodňuje větev kompatibilitou se starším APK, které pole neposílá; to případ neověřuje. Varování v logu, o kterém mluví docstring modulu, se nekontroluje. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-ca7fa917d7ea65e4"></a>
#### 6. „Nevíme“ se nezapíše jako potvrzeno

**ID:** `SYMBOL-ca7fa917d7ea65e4` · **Funkce:** `194–214` · **Původní název:** `test_nevime_se_nezapise_jako_potvrzeno`

**Příprava:** Brána s tělem [`_Telo`](#symbol-019a8b485c18e49a) s hodnotami `None`, řetězcem „ano“ a číslem 1.

**Požadovaný assert contract:** Pro všechny tři hodnoty vrátí `None`; za potvrzení se bere jen přesně `True`.

**Meze:** Docstring uvádí, že Pydantic by řetězec ani číslo na vstupu nepustil; případ volá bránu přímo a schéma obchází. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-41c192c4740920c5"></a>
#### 7. Schéma umí všechny tři stavy

**ID:** `SYMBOL-41c192c4740920c5` · **Funkce:** `221–230` · **Původní název:** `test_schema_umi_vsechny_tri_stavy`

**Příprava:** Importuje `ExportGenerateBody` ze `schemas.export` (přijatá reference schématu zatím není).

**Požadovaný assert contract:** Výchozí hodnota `sharing_acknowledged` je `None`; s `True` je `True` a s `False` je `False`.

**Meze:** Konstruuje jen model; HTTP vrstvu a převod z JSON nezkouší. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-4e4ba3aeba5860e1"></a>
#### 8. Tělo snese neznámá pole

**ID:** `SYMBOL-4e4ba3aeba5860e1` · **Funkce:** `233–243` · **Původní název:** `test_telo_snese_neznama_pole_i_nadale`

**Příprava:** `ExportGenerateBody` s `sharing_acknowledged=True` a navíc neznámým polem `nezname_pole`.

**Požadovaný assert contract:** Konstrukce nevyhodí výjimku a `sharing_acknowledged` je `True`.

**Meze:** Docstring jmenuje nastavení `extra="ignore"`; případ ho nečte, dokládá jen, že neznámé pole konstrukci neshodí. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-3958ad8d412338fb"></a>
#### 9. Model má sloupec pro doklad

**ID:** `SYMBOL-3958ad8d412338fb` · **Funkce:** `246–257` · **Původní název:** `test_model_ma_sloupec_pro_doklad`

**Příprava:** Přečte sloupec `sharing_acknowledged_at` z `__table__` modelu [`ReportToken`](../backend/modely.md#symbol-33a288f23ecf0a69).

**Požadovaný assert contract:** Sloupec je `nullable` a nemá `default` ani `server_default`.

**Meze:** Kontroluje metadata modelu, ne skutečné schéma databáze. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-8a1bd06504eafc7d"></a>
#### 10. Migrace je přidávající a připouští NULL

**ID:** `SYMBOL-8a1bd06504eafc7d` · **Funkce:** `260–274` · **Původní název:** `test_migrace_je_additivni_a_nullable`

**Příprava:** Přečte text `migrations/versions/0084_report_token_sharing_ack.py`.

**Požadovaný assert contract:** Text obsahuje `nullable=True`, neobsahuje `server_default` ani `op.drop_table` a obsahuje `op.drop_column(TABLE, COLUMN)`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Migrace se nespouští. Vazba: bez CALC karty (případ kontroluje migraci, ne výpočet).

<a id="symbol-1b798c79ace8deb8"></a>
#### 11. Prohlížení reportu zůstává bez zámku

**ID:** `SYMBOL-1b798c79ace8deb8` · **Funkce:** `281–296` · **Původní název:** `test_prohlizeni_reportu_zustava_bez_zamku`

**Příprava:** Přečte text `routers/report_html.py`.

**Požadovaný assert contract:** Text neobsahuje `require_consent` ani `sharing_acknowledged`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Zrušení odkazu přes [`revoke_report_token`](../backend/report-export-tokeny-csv.md#symbol-0b2831fcf83ad6b2), které zmiňuje docstring, případ nevolá. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

<a id="symbol-5d2e1013c5d034ad"></a>
#### 12. Účel `report_sharing` se nevrátil oklikou

**ID:** `SYMBOL-5d2e1013c5d034ad` · **Funkce:** `299–311` · **Původní název:** `test_ucel_report_sharing_se_nevratil_pokoutne`

**Příprava:** Importuje `CONSENT_PURPOSE_SET` z `models.consent_purpose`.

**Požadovaný assert contract:** Řetězec `report_sharing` v množině účelů není.

**Meze:** Kontroluje jen množinu účelů; souběžnou existenci souhlasu jiného jména nezkouší. Vazba: bez CALC karty (případ kontroluje bránu potvrzení sdílení, schéma, model nebo text zdroje, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sdileni-ven-je-za-potvrzenim-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sdileni_ven_je_za_potvrzenim_2026_09_18.py` · **Umístění:** `1–311` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Dlouhý docstring s pravidlem „souhlas se zpracováním není souhlas se sdílením“, popisem tří stavů a odkazem na rozhodnutí majitele z 18. 9. 2026. Importuje `ast`, `inspect`, `datetime`, `timezone`, `Path` a `pytest`; konstanty `_BACKEND`, `_EXPORT` a `_NYNI` jsou mimo inventář identit. Bez `pytestmark`.

<a id="symbol-692241524ee7b1b8"></a>
#### `_potvrzeni`

**ID:** `SYMBOL-692241524ee7b1b8` · **Umístění:** `64–67` · **Role:** pomocná definice

Bez vstupu. Importuje a vrátí [`_potvrzeni_sdileni`](../backend/report-export-tokeny-csv.md#symbol-6fa136bf79071cd8) z `routers.export_report`. Podle výskytu jména ve zdroji ho používají 4 z 12 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-019a8b485c18e49a"></a>
#### `_Telo`

**ID:** `SYMBOL-019a8b485c18e49a` · **Umístění:** `122–127` · **Role:** pomocná definice

Minimální náhrada těla `ExportGenerateBody` podle docstringu: jen to, co brána čte. Podle výskytu jména ve zdroji ho používají 4 z 12 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-72d596a5ed5b2a5a"></a>
#### `_Telo.__init__` (metoda)

**ID:** `SYMBOL-72d596a5ed5b2a5a` · **Umístění:** `125–127` · **Role:** pomocná definice · **Vlastník:** [`_Telo`](#symbol-019a8b485c18e49a)

Vstup: hodnota. Uloží ji do `sharing_acknowledged` a nastaví `exclude_sources` na prázdný seznam.

## Modul 3: `test_sensor_lifetime.py`

**Zdroj:** `backend/tests/test_sensor_lifetime.py`

Modul podle docstringu kryje čistý výpočet „kolik dní zbývá“ do výměny senzoru CGM bez databáze a bez FastAPI (běží i s `--noconftest`): výchozí délky podle typu, zaokrouhlení zbývajících dní dolů, stav `overdue` po překročení a předstih upozornění 2 dny a 1 den. Případy volají z `services.sensor_lifetime` funkce [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f), [`clamp_duration_days`](../backend/senzorove-relace-zivotnost.md#SYMBOL-8b2fda03c16fe3f7), [`default_duration_days`](../backend/senzorove-relace-zivotnost.md#SYMBOL-d5f921d8a7fc7989), [`family_of`](../backend/senzorove-relace-zivotnost.md#SYMBOL-a05be9545cc4ea04) a [`notification_times`](../backend/senzorove-relace-zivotnost.md#SYMBOL-db96a64aa918a8be) a čtou konstanty [`DEFAULT_DURATION_DAYS`](../backend/senzorove-relace-zivotnost.md#symbol-b989ec4af15c3b27), `DEXCOM_GRACE_HOURS`, `FALLBACK_DURATION_DAYS`, `MIN_DURATION_DAYS`, `MAX_DURATION_DAYS` a `WARN_DAYS`. Pevný čas `NOW` (1. 8. 2026 12:00 UTC) nemá vlastní identitu; výsledek [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) je objekt [`SensorLifetime`](../backend/senzorove-relace-zivotnost.md#SYMBOL-121a95308e7ec972). Docstring odkazuje na návrh `docs/DESIGN-sledovani-zivotnosti-senzoru-2026-07-30.md` (nečteno). Hodnoty konstant (např. `WARN_DAYS`, `MIN_DURATION_DAYS`) se zde nově nečetly; vedou na přijatou referenci. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-7c96182da7c2ee9d"></a>
#### 1. Výchozí délky odpovídají návrhu

**ID:** `SYMBOL-7c96182da7c2ee9d` · **Funkce:** `35–38` · **Původní název:** `test_default_durations_match_design`

**Příprava:** Čte konstantu [`DEFAULT_DURATION_DAYS`](../backend/senzorove-relace-zivotnost.md#symbol-b989ec4af15c3b27).

**Požadovaný assert contract:** Klíč `libre2plus` má 15 dní, `libre3` 14 dní a `dexcom_one_plus` 10 dní.

**Meze:** Kontroluje tři klíče mapy; ostatní položky ani shodu se specifikací výrobce neověřuje. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-695f1dee2dec0a27"></a>
#### 2. Neznámý typ dostane záložní délku

**ID:** `SYMBOL-695f1dee2dec0a27` · **Funkce:** `41–44` · **Původní název:** `test_default_duration_unknown_type_falls_back`

**Příprava:** Volá [`default_duration_days`](../backend/senzorove-relace-zivotnost.md#SYMBOL-d5f921d8a7fc7989) s řetězcem „nesmysl“, s `None` a s „  LIBRE3  “ (mezery a velká písmena).

**Požadovaný assert contract:** Pro „nesmysl“ i `None` vrátí `FALLBACK_DURATION_DAYS`; pro „  LIBRE3  “ vrátí 14.

**Meze:** Hodnotu `FALLBACK_DURATION_DAYS` případ nečte jako číslo, porovnává ji s konstantou modulu. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-7cefbce4b550e53c"></a>
#### 3. Omezení uživatelské délky

**ID:** `SYMBOL-7cefbce4b550e53c` · **Funkce:** `61–62` · **Dekorátor:** ř. 48–60 · **Původní název:** `test_clamp_duration_days`

**Příprava:** Parametrizace `raw,expected` s osmi dvojicemi: 15, 0, −5, 999, 14,4, řetězec „14“, `None` a řetězec „blbost“.

**Požadovaný assert contract:** Pro každou dvojici vrátí [`clamp_duration_days`](../backend/senzorove-relace-zivotnost.md#SYMBOL-8b2fda03c16fe3f7) hodnotu `expected`: 15 pro 15; `MIN_DURATION_DAYS` pro 0 a −5; `MAX_DURATION_DAYS` pro 999; 14 pro 14,4 a „14“; `FALLBACK_DURATION_DAYS` pro `None` a „blbost“.

**Meze:** Půlky (např. 14,5) ani nekonečno parametrizace nezkouší. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-3db9a06bc910e690"></a>
#### 4. Běžný odpočet zbývajících dní

**ID:** `SYMBOL-3db9a06bc910e690` · **Funkce:** `66–74` · **Původní název:** `test_remaining_days_counts_down`

**Příprava:** Senzor nasazený 3 dny před `NOW`, délka 15 dní.

**Požadovaný assert contract:** Délka je 15, konec je start plus 15 dní, zbývá 12 dní, přetečení 0, stav `ok` a `is_overdue` je nepravdivé.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-ba31159c512e4a93"></a>
#### 5. Zbývající dny se zaokrouhlují dolů

**ID:** `SYMBOL-ba31159c512e4a93` · **Funkce:** `77–82` · **Původní název:** `test_remaining_days_rounds_down_conservatively`

**Příprava:** Start 3 dny a 2 h před `NOW`, délka 15 dní (zbývá 11,9 dne).

**Požadovaný assert contract:** Zbývá 11 dní a stav je `ok`.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Docstring zdůvodňuje zaokrouhlení balením náhradního senzoru; to se neověřuje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-f99a30f73711e0a8"></a>
#### 6. Stav „končí“ na prahu varování

**ID:** `SYMBOL-f99a30f73711e0a8` · **Funkce:** `85–89` · **Původní název:** `test_state_ending_at_warn_threshold`

**Příprava:** Start 13 dní před `NOW`, délka 15 dní (zbývají přesně 2 dny).

**Požadovaný assert contract:** Počet zbývajících dní se rovná `WARN_DAYS` a stav je `ending`.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Komentář předpokládá, že `WARN_DAYS` jsou 2 dny; případ hodnotu konstanty sám nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-a969772a4409126c"></a>
#### 7. Stav „končí“ v posledních hodinách

**ID:** `SYMBOL-a969772a4409126c` · **Funkce:** `92–97` · **Původní název:** `test_state_ending_last_hours`

**Příprava:** Start 14 dní a 20 h před `NOW`, délka 15 dní (zbývají 4 h).

**Požadovaný assert contract:** Zbývá 0 dní, stav je `ending` a `remaining_seconds` je přibližně 4 × 3600 (`pytest.approx`).

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-e0ec905b625d90d0"></a>
#### 8. Přetečení hlásí `overdue`, ne prázdný stav

**ID:** `SYMBOL-e0ec905b625d90d0` · **Funkce:** `101–109` · **Původní název:** `test_overflow_reports_overdue_not_zero_state`

**Příprava:** Start 18 dní před `NOW`, délka 15 dní.

**Požadovaný assert contract:** Stav je `overdue`, `is_overdue` je pravdivé, zbývá 0 dní, přetečení 3 dny a `remaining_seconds` je záporné.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-4df8504030da8960"></a>
#### 9. Hodinu po konci už jde o přetečení

**ID:** `SYMBOL-4df8504030da8960` · **Funkce:** `112–117` · **Původní název:** `test_overflow_first_hour_already_overdue`

**Příprava:** Start 15 dní a 1 h před `NOW`, délka 15 dní.

**Požadovaný assert contract:** Stav je `overdue` a přetečení je 1 den (podle komentáře zaokrouhleno nahoru).

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-ea8f8f6acf7bde07"></a>
#### 10. Přesně v okamžiku konce je stav `overdue`

**ID:** `SYMBOL-ea8f8f6acf7bde07` · **Funkce:** `120–124` · **Původní název:** `test_exact_expiry_moment_is_overdue`

**Příprava:** Start přesně 15 dní před `NOW`, délka 15 dní.

**Požadovaný assert contract:** Stav je `overdue` a přetečení 0 dní.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-86c0ae698efc03e0"></a>
#### 11. Nesmyslná délka se ošetří omezením

**ID:** `SYMBOL-86c0ae698efc03e0` · **Funkce:** `127–131` · **Původní název:** `test_overflow_survives_absurd_duration_input`

**Příprava:** Start 40 dní před `NOW`, délka 0.

**Požadovaný assert contract:** Výsledná délka je `MIN_DURATION_DAYS` a stav je `overdue`; výpočet nevyhodí výjimku.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Jiné nesmyslné vstupy (záporné, text) tu nejsou. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md), [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-90ad5bc4b05b9e98"></a>
#### 12. Zpětně zadaný start

**ID:** `SYMBOL-90ad5bc4b05b9e98` · **Funkce:** `135–140` · **Původní název:** `test_backdated_start_is_supported`

**Příprava:** Start 1 den před `NOW`, délka 10 dní.

**Požadovaný assert contract:** Zbývá 9 dní a stav je `ok`.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-77737d904b2bfc38"></a>
#### 13. Čas bez zóny se bere jako UTC

**ID:** `SYMBOL-77737d904b2bfc38` · **Funkce:** `143–147` · **Původní název:** `test_naive_datetime_treated_as_utc`

**Příprava:** Start 1 den před `NOW` bez `tzinfo`, délka 10 dní.

**Požadovaný assert contract:** `started_at` výsledku má zónu a zbývá 9 dní.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Že doplněná zóna je právě UTC, případ kontroluje jen nepřímo přes počet dní. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-9c31f9ca595af246"></a>
#### 14. Start v budoucnosti nedá záporné dny

**ID:** `SYMBOL-9c31f9ca595af246` · **Funkce:** `150–159` · **Původní název:** `test_future_start_never_negative_days`

**Příprava:** Start 1 den po `NOW`, délka 10 dní.

**Požadovaný assert contract:** Zbývá 11 dní, přetečení 0 a stav je `ok`.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Docstring výslovně připouští odpočet o den delší, než je délka senzoru. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-9c28e369be361d4b"></a>
#### 15. Hodiny doplňují dny na hraně dne

**ID:** `SYMBOL-9c28e369be361d4b` · **Funkce:** `168–178` · **Původní název:** `test_remaining_hours_complements_days_at_the_break_point`

**Příprava:** Start 8 dní a 2 h před `NOW`, délka 10 dní (zbývá 1 den a 22 h).

**Požadovaný assert contract:** Zbývá 1 den, `remaining_hours` je 46, rozdíl hodin a dní × 24 je 22 a stav je `ending`.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Blokový komentář popisuje hlášený rozdíl „o den“ mezi odpočtem a kalendářem; případ dokládá jen pole výsledku. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-60b59af0c030c6f1"></a>
#### 16. Půl dne zbývá: 0 dní, ale stav „končí“

**ID:** `SYMBOL-60b59af0c030c6f1` · **Funkce:** `181–187` · **Původní název:** `test_half_day_left_is_zero_days_but_still_ending`

**Příprava:** Start 9 dní a 12 h před `NOW`, délka 10 dní.

**Požadovaný assert contract:** Zbývá 0 dní a 12 h, stav je `ending` a `is_overdue` je nepravdivé.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-bdff3446463d61da"></a>
#### 17. Den a půl se nezaokrouhlí nahoru

**ID:** `SYMBOL-bdff3446463d61da` · **Funkce:** `190–194` · **Původní název:** `test_one_and_half_day_left_never_rounds_up`

**Příprava:** Start 8 dní a 12 h před `NOW`, délka 10 dní.

**Požadovaný assert contract:** Zbývá 1 den a 36 h.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-b48568f77a083b32"></a>
#### 18. Senzor nasazený před půlnocí končí ve stejný čas

**ID:** `SYMBOL-b48568f77a083b32` · **Funkce:** `197–208` · **Původní název:** `test_sensor_applied_just_before_midnight_keeps_wall_time`

**Příprava:** Start 6. 8. 2026 23:40 UTC, délka 10 dní, `now` 16. 8. 2026 20:00 UTC.

**Požadovaný assert contract:** Konec je 16. 8. 2026 23:40 UTC, zbývá 0 dní a 3 h a stav je `ending`.

**Meze:** Pracuje jen v UTC; zobrazení konce v místním čase aplikace, o kterém mluví docstring, se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-0f1aa6e648f00f68"></a>
#### 19. Délka je absolutní, ne kalendářní

**ID:** `SYMBOL-0f1aa6e648f00f68` · **Funkce:** `211–220` · **Původní název:** `test_elapsed_time_is_absolute_not_calendar`

**Příprava:** Start 20. 10. 2026 00:30 UTC, délka 10 dní, `now` rovno startu.

**Požadovaný assert contract:** Rozdíl konce a startu je přesně 240 h.

**Meze:** Docstring zmiňuje podzimní přechod letního času; protože případ počítá v UTC, přechod se v něm neprojeví a místní čas se nezkouší. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-6a933e500ab61158"></a>
#### 20. Dexcom nikdy nedostane délku Libre

**ID:** `SYMBOL-6a933e500ab61158` · **Funkce:** `224–231` · **Původní název:** `test_dexcom_never_gets_libre_lifetime`

**Příprava:** Volá [`default_duration_days`](../backend/senzorove-relace-zivotnost.md#SYMBOL-d5f921d8a7fc7989) pro `dexcom`, `dexcom_one_plus`, `dexcom_g6`, `dexcom_g7`, `libre2`, `libre3`, `libre2plus` a `libre3plus`.

**Požadovaný assert contract:** Klíče Dexcom vrátí 10, `libre2` a `libre3` 14 a `libre2plus` a `libre3plus` 15.

**Meze:** Jen vyjmenované klíče; ostatní typy (např. Syai) nezkouší. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-5f2456743ded450d"></a>
#### 21. Tolerance Dexcomu se do odpočtu nepočítá

**ID:** `SYMBOL-5f2456743ded450d` · **Funkce:** `234–240` · **Původní název:** `test_dexcom_grace_is_documented_but_not_counted`

**Příprava:** Start 10 dní před `NOW`, délka 10 dní.

**Požadovaný assert contract:** Stav je `overdue`, konec je start plus 10 dní a `DEXCOM_GRACE_HOURS` je 12.

**Meze:** Volá jen [`evaluate`](../backend/senzorove-relace-zivotnost.md#SYMBOL-bcf47ad4cde2eb7f) s pevným `now`; zobrazení v aplikaci se nekontroluje. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-600e1c44f3cd460f"></a>
#### 22. Upozornění 2 dny a 1 den předem

**ID:** `SYMBOL-600e1c44f3cd460f` · **Funkce:** `244–250` · **Původní název:** `test_notification_times_two_and_one_day_before`

**Příprava:** Funkce [`notification_times`](../backend/senzorove-relace-zivotnost.md#SYMBOL-db96a64aa918a8be) se startem `NOW` a délkou 15 dní.

**Požadovaný assert contract:** Předstihy jsou v pořadí 2 a 1 den a časy jsou konec minus 2 dny a konec minus 1 den.

**Meze:** Helper jen počítá časy; naplánování ani doručení upozornění se neověřuje. Vazba: [CALC-SENSOR-NOTIFICATION-INSTANTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-1be7dbd2033a498d"></a>
#### 23. Předstih delší než životnost se vynechá

**ID:** `SYMBOL-1be7dbd2033a498d` · **Funkce:** `253–256` · **Původní název:** `test_notification_times_skip_threshold_longer_than_lifetime`

**Příprava:** Funkce [`notification_times`](../backend/senzorove-relace-zivotnost.md#SYMBOL-db96a64aa918a8be) se startem `NOW` a délkou 1 den.

**Požadovaný assert contract:** Vrátí prázdný seznam.

**Meze:** Délku 2 dny (jen jednodenní upozornění) případ nezkouší. Vazba: [CALC-SENSOR-NOTIFICATION-INSTANTS](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-138fb4637615cfad"></a>
#### 24. Rodina senzoru rozliší Libre a Dexcom

**ID:** `SYMBOL-138fb4637615cfad` · **Funkce:** `263–267` · **Původní název:** `test_family_of_splits_libre_and_dexcom`

**Příprava:** Funkce [`family_of`](../backend/senzorove-relace-zivotnost.md#SYMBOL-a05be9545cc4ea04) pro pět klíčů Libre (včetně velkých písmen) a pět klíčů Dexcom (včetně mezer a velkého písmene).

**Požadovaný assert contract:** Klíče Libre vrátí `libre`, klíče Dexcom `dexcom`.

**Meze:** Komentář bloku zmiňuje mobilní dvojník `SensorSessionService.familyOf`; shodu s ním případ neověřuje. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-bc333a91ab2ac25f"></a>
#### 25. Neznámý typ nemá rodinu

**ID:** `SYMBOL-bc333a91ab2ac25f` · **Funkce:** `270–273` · **Původní název:** `test_family_of_unknown_is_none`

**Příprava:** Funkce [`family_of`](../backend/senzorove-relace-zivotnost.md#SYMBOL-a05be9545cc4ea04) pro `None`, prázdný řetězec, mezery, „none“ a „nesmysl“.

**Požadovaný assert contract:** Pro všechny vrátí `None`.

**Meze:** Jen vyjmenované hodnoty. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-eb7a02de3574800d"></a>
#### 26. Každý typ z katalogu délek má rodinu

**ID:** `SYMBOL-eb7a02de3574800d` · **Funkce:** `276–281` · **Zmrazený rozsah (historie):** `276–280` · **Původní název:** `test_every_catalog_type_has_a_family`

**Příprava:** Projde klíče [`DEFAULT_DURATION_DAYS`](../backend/senzorove-relace-zivotnost.md#symbol-b989ec4af15c3b27) a pro každý volá [`family_of`](../backend/senzorove-relace-zivotnost.md#SYMBOL-a05be9545cc4ea04).

**Požadovaný assert contract:** Rodina každého klíče je `libre`, `dexcom` nebo `syai`.

**Meze:** Komentář z 27. 10. 2026 (SYAI-1) doplňuje třetí rodinu `syai`; konkrétní rodinu jednotlivých klíčů případ nepřiřazuje. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md), [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sensor-lifetime"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sensor_lifetime.py` · **Umístění:** `1–281` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává krytá pravidla (výchozí délky, zaokrouhlení dolů, trvalý stav `overdue`, prahy upozornění). Importuje `datetime`, `timedelta`, `timezone`, `pytest` a jedenáct jmen ze `services.sensor_lifetime`; konstanta `NOW` je mimo inventář identit. Vlastní pomocné definice nemá. Bez `pytestmark`.

## Modul 4: `test_sensor_sessions_2026_08.py`

**Zdroj:** `backend/tests/test_sensor_sessions_2026_08.py`

Modul podle docstringu kryje serverovou zálohu sessions senzoru na `/api/v1/sensors/sessions`: idempotentní upsert podle `client_session_id`, nemazání chybějících sessions a tombstone jen explicitním `DELETE`, izolaci mezi uživateli a návrh aktivace z LibreLinkUp na `/sessions/detected`, který nic nezakládá. Případy volají endpointy přes HTTP klienta testu; routy [`list_sensor_sessions`](../backend/senzorove-relace-zivotnost.md#SYMBOL-be4bf80a3e44857c), [`upsert_sensor_sessions`](../backend/senzorove-relace-zivotnost.md#SYMBOL-24cd088eeb43300b), [`delete_sensor_session`](../backend/senzorove-relace-zivotnost.md#SYMBOL-34a8c00e7ca8e889) a [`detected_sensor`](../backend/senzorove-relace-zivotnost.md#SYMBOL-01d0c3af77592702) popisuje přijatá reference. Uživatele zakládají vlastní fixture [`sensor_user_a`](#symbol-3acda0781eca1055) a [`sensor_user_b`](#symbol-5b94034ab9bf86d1), přihlášení dělá [`_login`](#symbol-411ec3d4bbfc6d1c) a tělo jedné session skládá [`_payload`](#symbol-6a6b03319726210c). Testovací heslo `_PW` a e-maily uživatelů se neopisují; konstanta `_PATH` nemá vlastní identitu. Docstring uvádí, že modul vyžaduje PostgreSQL z conftestu. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nesou dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-7991eb34a6ec5494"></a>
#### 1. Založení session a odpočet v `GET`

**ID:** `SYMBOL-7991eb34a6ec5494` · **Funkce:** `76–109` · **Dekorátor:** ř. 75 · **Původní název:** `test_put_creates_and_get_returns_countdown`

**Příprava:** Přihlášení uživatele A; `PUT` jedné session se startem 3 dny minus 1 h před aktuálním časem a délkou 15 dní.

**Požadovaný assert contract:** `PUT` vrátí 200 a seznam s jednou položkou se stejným `client_session_id`, `remaining_days` 12 a stavem `ok`; `GET` vrátí 200 a jeden řádek s `expected_duration_days` 15 a `overdue_days` 0.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Docstring vysvětluje hodinovou rezervu: bez ní by zaokrouhlení dolů na hraně dalo 11. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-c6bd20475c2cbbc2"></a>
#### 2. Přetečená session se dál vrací

**ID:** `SYMBOL-c6bd20475c2cbbc2` · **Funkce:** `113–135` · **Dekorátor:** ř. 112 · **Původní název:** `test_overdue_session_is_still_returned`

**Příprava:** Přihlášení uživatele A; `PUT` session se startem 18 dní minus 1 h před aktuálním časem a délkou 15 dní.

**Požadovaný assert contract:** `PUT` vrátí 200, stav `overdue` a `overdue_days` 3; `GET` vrátí právě tuto session.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Hodinová rezerva podle docstringu drží zaokrouhlení nahoru na 3. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-110c57589976b21e"></a>
#### 3. Opakovaný `PUT` nevytvoří duplicitu

**ID:** `SYMBOL-110c57589976b21e` · **Funkce:** `139–148` · **Dekorátor:** ř. 138 · **Původní název:** `test_put_is_idempotent`

**Příprava:** Přihlášení uživatele A; stejné tělo s jednou session (výchozí start 3 dny zpět) odeslané třikrát.

**Požadovaný assert contract:** Každý `PUT` vrátí 200 a `GET` vrátí jediný řádek.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Obsah řádku po opakování se nekontroluje. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-d7b87a52bac1e887"></a>
#### 4. Session chybějící v těle se nemaže

**ID:** `SYMBOL-d7b87a52bac1e887` · **Funkce:** `152–160` · **Dekorátor:** ř. 151 · **Původní název:** `test_put_does_not_delete_missing_sessions`

**Příprava:** Přihlášení uživatele A; dva `PUT`, každý s jinou jedinou session.

**Požadovaný assert contract:** `GET` vrátí obě `client_session_id`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Stavové kódy obou `PUT` se nekontrolují. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-9a5ef8163b0bce0a"></a>
#### 5. Smazání je tombstone a `GET` ho nevrací

**ID:** `SYMBOL-9a5ef8163b0bce0a` · **Funkce:** `164–173` · **Dekorátor:** ř. 163 · **Původní název:** `test_delete_is_tombstone_and_hidden_from_get`

**Příprava:** Přihlášení uživatele A; `PUT` session a `DELETE` na `/{client_session_id}`.

**Požadovaný assert contract:** `DELETE` vrátí 204, `GET` vrátí prázdný seznam a opakovaný `DELETE` vrátí znovu 204.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Že řádek v databázi zůstal se značkou smazání, tento případ nečte. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-0fc1471e45ceb3eb"></a>
#### 6. Nesmyslná délka skončí 422, ne 500

**ID:** `SYMBOL-0fc1471e45ceb3eb` · **Funkce:** `177–183` · **Dekorátor:** ř. 176 · **Původní název:** `test_absurd_duration_is_clamped_not_500`

**Příprava:** Přihlášení uživatele A; `PUT` session s délkou 0 dní.

**Požadovaný assert contract:** Odpověď má stav 422.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Název mluví o omezení délky; docstring i kód ale ověřují odmítnutí validací (422), ne omezení. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-aeaa4232bceecf43"></a>
#### 7. Neznámý zdroj se převede na `manual`

**ID:** `SYMBOL-aeaa4232bceecf43` · **Funkce:** `187–197` · **Dekorátor:** ř. 186 · **Původní název:** `test_unknown_source_normalized_instead_of_422`

**Příprava:** Přihlášení uživatele A; `PUT` session se zdrojem `z_budoucnosti`.

**Požadovaný assert contract:** Odpověď má stav 200 a zdroj vrácené session je `manual`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Normalizaci popisuje přijatá reference validátoru [`SensorSessionIn._norm_source`](../backend/senzorove-relace-zivotnost.md#SYMBOL-db1ada699a415aa9). Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-4bc882752123ddf6"></a>
#### 8. Ukončená session má stav `ended`

**ID:** `SYMBOL-4bc882752123ddf6` · **Funkce:** `201–216` · **Dekorátor:** ř. 200 · **Původní název:** `test_ended_session_is_archived_not_counted`

**Příprava:** Přihlášení uživatele A; `PUT` session se startem 20 dní zpět, délkou 15 dní a `ended_at` start plus 15 dní.

**Požadovaný assert contract:** Odpověď má stav 200 a stav vrácené session je `ended`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Počty dní u ukončené session se nekontrolují. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-88b1f444b51f3b3e"></a>
#### 9. Sessions jsou oddělené mezi uživateli

**ID:** `SYMBOL-88b1f444b51f3b3e` · **Funkce:** `221–233` · **Dekorátor:** ř. 220 · **Původní název:** `test_sessions_are_isolated_between_users`

**Příprava:** Přihlášení uživatelů A a B; A pošle `PUT` jedné session.

**Požadovaný assert contract:** `GET` uživatele B vrátí 200 a prázdný seznam a text odpovědi neobsahuje `client_session_id` uživatele A.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-1c042da05227dd44"></a>
#### 10. Uživatel nesmaže cizí session

**ID:** `SYMBOL-1c042da05227dd44` · **Funkce:** `237–260` · **Dekorátor:** ř. 236 · **Původní název:** `test_user_cannot_delete_foreign_session`

**Příprava:** A pošle `PUT` session; B pošle `DELETE` na její `client_session_id`.

**Požadovaný assert contract:** `DELETE` uživatele B vrátí 204 (bez prozrazení existence), `GET` uživatele A dál vrátí jeho session a řádek [`SensorSession`](../backend/modely.md#symbol-db35ed847b0245a9) uživatele A v databázi má `is_deleted` nepravdivé.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-d0fbc0edf49176bf"></a>
#### 11. Stejné ID klienta u dvou uživatelů nekoliduje

**ID:** `SYMBOL-d0fbc0edf49176bf` · **Funkce:** `264–283` · **Dekorátor:** ř. 263 · **Původní název:** `test_same_client_id_for_two_users_does_not_collide`

**Příprava:** A a B pošlou session se stejným UUID, A s délkou 15 dní, B s délkou 10 dní.

**Požadovaný assert contract:** Oba `PUT` vrátí 200; `GET` uživatele A má `expected_duration_days` 15 a `GET` uživatele B 10.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-37c4f678fa1d3b8a"></a>
#### 12. Endpointy vyžadují přihlášení

**ID:** `SYMBOL-37c4f678fa1d3b8a` · **Funkce:** `287–290` · **Dekorátor:** ř. 286 · **Původní název:** `test_endpoints_require_auth`

**Příprava:** Bez hlavičky `Authorization`: `GET` seznamu, `PUT` s prázdným seznamem a `GET` na `/detected`.

**Požadovaný assert contract:** Každá odpověď má stav 401 nebo 403.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. `DELETE` bez přihlášení se nezkouší. Vazba: bez CALC karty (případ kontroluje ukládání, mazání, validaci nebo izolaci sessions, ne výpočet životnosti).

<a id="symbol-a1b297d3da19d63c"></a>
#### 13. Detekce bez propojení LibreLinkUp

**ID:** `SYMBOL-a1b297d3da19d63c` · **Funkce:** `295–300` · **Dekorátor:** ř. 294 · **Původní název:** `test_detected_without_libre_connection`

**Příprava:** Přihlášení uživatele A bez řádku [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80); `GET` na `/detected`.

**Požadovaný assert contract:** Stav 200, `available` je `False` a `reason` je `no_libre_connection`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-c74e63b884e4c718"></a>
#### 14. Detekce nabídne aktivaci a po založení ji označí

**ID:** `SYMBOL-c74e63b884e4c718` · **Funkce:** `304–349` · **Dekorátor:** ř. 303 · **Původní název:** `test_detected_offers_activation_and_marks_tracked`

**Příprava:** Řádek [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80) uživatele A se sériovým číslem a časem aktivace 2 dny zpět (zašifrované přihlašovací údaje jsou zástupný text); `GET` na `/detected`, pak `PUT` session se stejným startem, délkou 15, zdrojem `auto_llu` a stejným sériovým číslem a znovu `GET` na `/detected`.

**Požadovaný assert contract:** První detekce: stav 200, `available` `True`, stejné sériové číslo, `already_tracked` `False` a `suggested_duration_days` 15; `GET` seznamu je potom prázdný; druhá detekce má `already_tracked` `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Stav `PUT` se nekontroluje; skutečné volání Abbottu neprobíhá. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-d26b92b9105f365d"></a>
#### 15. Souběžný Dexcom neumlčí detekci Libre

**ID:** `SYMBOL-d26b92b9105f365d` · **Funkce:** `353–392` · **Dekorátor:** ř. 352 · **Původní název:** `test_detected_not_muted_by_concurrent_dexcom`

**Příprava:** Řádek [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80) uživatele A s aktivací 2 dny zpět; `PUT` session typu `dexcom_one_plus` s jiným sériovým číslem a startem 3 h před aktivací Libre; `GET` na `/detected`.

**Požadovaný assert contract:** Stav 200 a `already_tracked` je `False`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Docstring zmiňuje časové okno 12 h; jeho hranici případ nezkouší. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-33eca1533201ed05"></a>
#### 16. Dvě souběžné sessions mají každá svůj odpočet

**ID:** `SYMBOL-33eca1533201ed05` · **Funkce:** `396–436` · **Dekorátor:** ř. 395 · **Původní název:** `test_two_sessions_run_concurrently_each_with_own_countdown`

**Příprava:** Jeden `PUT` se dvěma sessions se stejným startem (3 dny minus 1 h zpět): `libre2plus` s 15 dny a `dexcom_one_plus` s 10 dny.

**Požadovaný assert contract:** `PUT` vrátí 200; `GET` vrátí dva řádky bez `ended_at`, `libre2plus` má `remaining_days` 12, `dexcom_one_plus` 7 a jejich `ends_at` se liší.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: [CALC-SENSOR-EXPECTED-LIFETIME](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-0570c18c5e215fb4"></a>
#### 17. Detekce bez času aktivace

**ID:** `SYMBOL-0570c18c5e215fb4` · **Funkce:** `440–453` · **Dekorátor:** ř. 439 · **Původní název:** `test_detected_without_activation_timestamp`

**Příprava:** Řádek [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80) uživatele A se sériovým číslem, ale bez `sensor_activated_at`; `GET` na `/detected`.

**Požadovaný assert contract:** `available` je `False` a `reason` je `no_activation_timestamp`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Stavový kód se nekontroluje. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

<a id="symbol-bd7606f3cb5acfdd"></a>
#### 18. Detekce patří jen svému uživateli

**ID:** `SYMBOL-bd7606f3cb5acfdd` · **Funkce:** `457–471` · **Dekorátor:** ř. 456 · **Původní název:** `test_detected_is_user_scoped`

**Příprava:** Řádek [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80) uživatele A s aktivací 1 den zpět; detekci volá uživatel B.

**Požadovaný assert contract:** `available` je `False` a text odpovědi neobsahuje sériové číslo uživatele A.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá skutečné routy přes HTTP klienta testu nad testovací databází (rollback po testu); čas `now` si server bere sám. Vazba: [CALC-SENSOR-DETECTED-MATCH](../../technika/senzorove-relace-zivotnost.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-sensor-sessions-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_sensor_sessions_2026_08.py` · **Umístění:** `1–471` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává tři kryté oblasti (synchronizace, izolace, detekce z LibreLinkUp) a upozorňuje, že bez conftestu se modul nesbírá. Importuje `uuid`, `datetime`, `pytest`, `pytest_asyncio`, `select`, modely [`LibreConnection`](../backend/modely.md#symbol-1a40ceb710190c80), [`SensorSession`](../backend/modely.md#symbol-db35ed847b0245a9) a `User` a `hash_password`. Bez `pytestmark`.

<a id="symbol-3acda0781eca1055"></a>
#### `sensor_user_a`

**ID:** `SYMBOL-3acda0781eca1055` · **Umístění:** `34–41` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), žádá `db` z conftestu. Založí aktivního neadministrátorského uživatele `sensor_user_a` s testovacím e-mailem a otiskem testovacího hesla (hodnoty se neopisují), provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 17 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15, 16, 17, 18).

<a id="symbol-5b94034ab9bf86d1"></a>
#### `sensor_user_b`

**ID:** `SYMBOL-5b94034ab9bf86d1` · **Umístění:** `45–52` · **Role:** pomocná definice

Asynchronní fixture jako [`sensor_user_a`](#symbol-3acda0781eca1055), jen pro druhého uživatele `sensor_user_b`. Jménem nebo přes `usefixtures` ji žádají 4 z 18 případů modulu (č. 9, 10, 11, 18).

<a id="symbol-411ec3d4bbfc6d1c"></a>
#### `_login`

**ID:** `SYMBOL-411ec3d4bbfc6d1c` · **Umístění:** `55–58` · **Role:** pomocná definice

Asynchronní; vstupy klient a e-mail. Přihlásí se `POST /api/v1/auth/login` s testovacím heslem, aserce vyžaduje stav 200 a vrátí hlavičku `Authorization` s `Bearer` tokenem. Podle výskytu jména ve zdroji ho používá 17 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 13, 14, 15, 16, 17, 18).

<a id="symbol-6a6b03319726210c"></a>
#### `_payload`

**ID:** `SYMBOL-6a6b03319726210c` · **Umístění:** `61–71` · **Role:** pomocná definice

Vstupy: `client_session_id`, volitelný start (výchozí 3 dny před aktuálním časem), délka (výchozí 15) a další pole. Vrátí slovník session s typem `libre2plus`, zdrojem `manual` a startem v ISO tvaru; další pole přepíší výchozí. Podle výskytu jména ve zdroji ho používá 14 z 18 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 14, 15, 16).

## Modul 5: `test_server_error_telemetry_2026_08.py`

**Zdroj:** `backend/tests/test_server_error_telemetry_2026_08.py`

Modul podle docstringu je regresní brána serverové telemetrie chyb (tabulka `app_error_log` plněná i ze serveru, migrace 0068). Bloky A až I: žádné údaje o pacientovi v uloženém řádku, vazba na osobu jen se souhlasem, co se zachytí, slučování a idempotence, odolnost proti selhání, nezfalšovatelný zdroj, pozitivní detekce živosti sběru, podmíněné `user_id` a výslovné odhlášení `telemetry=False`. Případy volají [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320), [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27), [`ServerErrorCollector`](../backend/serverovy-sber-chyb.md#symbol-d4680c9e5906080c), [`flush_once`](../backend/serverovy-sber-chyb.md#symbol-cef5dd7282be6a49), [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be) a další funkce `utils.logging_telemetry` (importovaného jako `tel`), [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e), [`compute_fingerprint`](../backend/diagnostika-prijem.md#symbol-d264e4cc7ad0d946) a metody [`AppErrorLogRepository`](../backend/diagnostika-vymaz.md#symbol-b1340e0b1f81fda8). Záznam logu prochází procesorem přes [`_capture_log`](#symbol-6eed80e319243056), řádky z bufferu skládá [`_rows`](#symbol-b06a6c621b21b75e); zápis a dotaz na souhlas obsluhuje [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) s [`_FakeResult`](#symbol-356ba08affb0e47c), statementy repozitáře zachytává [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9) a na text SQL převádí [`_sql`](#symbol-42b20ea1d4f1234c). Automatická fixture [`clean_collector`](#symbol-a6b201cabde9f73a) před případem i po něm vynuluje sběrač; [`setup_schema`](#symbol-e059587f27a9514a) přepisuje databázovou fixture conftestu. Docstring uvádí, že testy nevyžadují PostgreSQL (databázová vrstva je nahrazená). Syntetické „jehly“ v seznamu `PHI_NEEDLES` (e-mail, sériové číslo, rodné číslo, telefon, tvar JWT) se na této stránce neopisují. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Asynchronní případy nesou dekorátor `pytest.mark.asyncio`. Ostatní případy jsou synchronní a asynchronní kód spouštějí přes `asyncio.run`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-20c4d76effd4f1a3"></a>
#### 1. Nepřátelský serverový log nepropustí údaje o pacientovi

**ID:** `SYMBOL-20c4d76effd4f1a3` · **Funkce:** `88–141` · **Zmrazený rozsah (historie):** `86–139` · **Původní název:** `test_a_hostile_server_log_leaks_no_phi`

**Příprava:** Přes [`_capture_log`](#symbol-6eed80e319243056) jeden záznam úrovně `error` s událostí `dose.save_failed`, klinickými klíči (`user_id`, `bg`, `carbs`, `dose`, `meal_name`, `note`, `email`, `pen_serial`), technickými klíči (`path` s tokenem v dotazu, `method`, `status_code`, `attempt`) a textem chyby a tracebacku se syntetickými údaji; řádky z [`_rows`](#symbol-b06a6c621b21b75e).

**Požadovaný assert contract:** Vznikne jeden řádek. V jeho serializaci bez polí `occurred_at`, `fingerprint` a `idempotency_key` (hashe tvaru `sn#…` nahrazeny značkou) není žádná jehla z `PHI_NEEDLES`; text obsahuje `insulin_service.py`, `endpoint` je `/api/v1/insulin/doses/{id}`, `error_kind` je `ValueError` a `http_status` 500.

**Meze:** Kontroluje jen vyjmenované jehly; jiné tvary údajů se nezkoušejí. Tři vynechaná pole podle komentáře obsahují strojová čísla, ve kterých by se krátká jehla potkala náhodou. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-18e54f8b9c32ede5"></a>
#### 2. Allowlist kontextu zahodí klinické klíče a nechá technické

**ID:** `SYMBOL-18e54f8b9c32ede5` · **Funkce:** `144–163` · **Zmrazený rozsah (historie):** `142–161` · **Původní název:** `test_a_context_allowlist_drops_clinical_keys_but_keeps_technical`

**Příprava:** Funkce [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) se slovníkem `section`, `attempt`, `glucose_trend`, `meal_portions` a `poznamka`.

**Požadovaný assert contract:** Kontext obsahuje `section=nutrition` a `attempt=3`, neobsahuje „falling“ ani „bolelo“ a počet zahozených klíčů je 3.

**Meze:** Funkce se volá přímo, bez procesoru a bez sběrače. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-5afae4740d9e2df7"></a>
#### 3. Zahozené klíče se počítají, ne jmenují

**ID:** `SYMBOL-5afae4740d9e2df7` · **Funkce:** `166–176` · **Zmrazený rozsah (historie):** `164–174` · **Původní název:** `test_a_dropped_keys_are_counted_not_named`

**Příprava:** Funkce [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) se slovníkem `glucose` a `meal_name`; potom záznam `error` se stejnými klíči přes [`_capture_log`](#symbol-6eed80e319243056) a řádek z [`_rows`](#symbol-b06a6c621b21b75e).

**Požadovaný assert contract:** Funkce vrátí 2 zahozené klíče a kontext `None`; serializovaný řádek neobsahuje `glucose` ani `meal_name` a obsahuje `dropped_keys=2`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-fd51e3a497b626cf"></a>
#### 4. Vnořené struktury se do kontextu nedostanou

**ID:** `SYMBOL-fd51e3a497b626cf` · **Funkce:** `179–186` · **Zmrazený rozsah (historie):** `177–184` · **Původní název:** `test_a_nested_structures_never_reach_the_row`

**Příprava:** Funkce [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) se slovníkem s vnořeným `detail` a s `count`.

**Požadovaný assert contract:** Kontext neobsahuje „3.2“, obsahuje `count=1` a zahozený je 1 klíč.

**Meze:** Kontroluje jen funkci redakce, ne celý řádek. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-94b4d791539ab075"></a>
#### 5. `user_id` nikdy není na allowlistu

**ID:** `SYMBOL-94b4d791539ab075` · **Funkce:** `189–198` · **Zmrazený rozsah (historie):** `187–196` · **Původní název:** `test_a_user_id_is_never_on_the_allowlist`

**Příprava:** Čte množinu `LOG_CONTEXT_ALLOWLIST` z `utils.log_redaction`.

**Požadovaný assert contract:** Klíče `user_id`, `email`, `username`, `patient_id` a `subject_id` v ní nejsou.

**Meze:** Jen vyjmenované klíče. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-4a93ed977284a2b8"></a>
#### 6. Serverový řádek bez souhlasu nemá uživatele

**ID:** `SYMBOL-4a93ed977284a2b8` · **Funkce:** `205–222` · **Zmrazený rozsah (historie):** `203–220` · **Původní název:** `test_b_server_row_has_no_user`

**Příprava:** Záznam `error` s `user_id` 42 přes [`_capture_log`](#symbol-6eed80e319243056); řádek z [`_rows`](#symbol-b06a6c621b21b75e) (bez množiny souhlasů).

**Požadovaný assert contract:** `user_id` řádku je `None`, `idempotency_key` neobsahuje `:u` a serializace bez tří strojových polí neobsahuje „42“.

**Meze:** Výchozí sestavení řádků bez souhlasů; podmíněné přiřazení je v bloku H. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-8346008c27e5ff81"></a>
#### 7. Uživatel nečte serverové řádky

**ID:** `SYMBOL-8346008c27e5ff81` · **Funkce:** `225–245` · **Zmrazený rozsah (historie):** `223–243` · **Původní název:** `test_b_user_scoped_reads_cannot_see_system_rows`

**Příprava:** Přečte texty `repositories/app_error_log_repo.py`, `services/app_error_service.py` a `routers/app_errors.py`; z repozitáře vyřízne tělo [`list_recent`](../backend/diagnostika-vymaz.md#symbol-789e09dbc63b00a3).

**Požadovaný assert contract:** Repozitář obsahuje `AppErrorLog.user_id == user_id`; tělo `list_recent` obsahuje `AppErrorLog.source.notin_(sorted(SERVER_SOURCES))`; služba obsahuje `exclude = set(SERVER_SOURCES) if user_id is not None else None`; router obsahuje `current_user.id`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-2a03b8dc4d546e3d"></a>
#### 8. Varování degradovaného reportu se zachytí

**ID:** `SYMBOL-2a03b8dc4d546e3d` · **Funkce:** `252–266` · **Zmrazený rozsah (historie):** `250–264` · **Původní název:** `test_c_the_production_report_warning_is_captured`

**Příprava:** Záznam úrovně `warning` s událostí `report.section_degraded`, sekcí `nutrition` a `error_class` `AttributeError` z loggeru `routers.export_report`.

**Požadovaný assert contract:** Řádek má `error_kind` `AttributeError`, `error_code` `report.section_degraded`, `screen` `routers.export_report`, závažnost `warning` a kontext v `detail` obsahuje `section=nutrition`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-faa2c3c357c1b08e"></a>
#### 9. Prosté varování bez příznaku chyby se ignoruje

**ID:** `SYMBOL-faa2c3c357c1b08e` · **Funkce:** `269–273` · **Zmrazený rozsah (historie):** `267–271` · **Původní název:** `test_c_plain_warning_without_error_marker_is_ignored`

**Příprava:** Záznam `warning` s událostí `cache.miss` a počtem 3.

**Požadovaný assert contract:** Ve sběrači nic nečeká (`pending()` je 0).

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-1360438cf2fdaba2"></a>
#### 10. Úroveň `info` se nezachytí

**ID:** `SYMBOL-1360438cf2fdaba2` · **Funkce:** `276–278` · **Zmrazený rozsah (historie):** `274–276` · **Původní název:** `test_c_info_is_never_captured`

**Příprava:** Záznam `info` s `error_type`.

**Požadovaný assert contract:** `pending()` je 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-7d42d32d4c6d9f3d"></a>
#### 11. Chyba plánovače dostane zdroj úlohy

**ID:** `SYMBOL-7d42d32d4c6d9f3d` · **Funkce:** `281–287` · **Zmrazený rozsah (historie):** `279–285` · **Původní název:** `test_c_scheduler_failures_land_as_task_source`

**Příprava:** Záznam `error` s událostí `dexcom.tick.error` z loggeru `tasks.dexcom_sync`.

**Požadovaný assert contract:** Zdroj řádku je `tel.SOURCE_SERVER_TASK` a `screen` je `tasks.dexcom_sync`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-c5714cd4fe77f845"></a>
#### 12. Neošetřená výjimka má vlastní zdroj

**ID:** `SYMBOL-c5714cd4fe77f845` · **Funkce:** `290–296` · **Zmrazený rozsah (historie):** `288–294` · **Původní název:** `test_c_unhandled_exception_is_its_own_source`

**Příprava:** Záznam `error` s událostí `unhandled_exception`, cestou, metodou `GET`, stavem 500 a `error_type` `KeyError`.

**Požadovaný assert contract:** Zdroj řádku je `tel.SOURCE_SERVER_EXCEPTION` a `http_method` je `GET`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-23fa10a6e63fdb19"></a>
#### 13. Třída výjimky se vyčte z tracebacku

**ID:** `SYMBOL-23fa10a6e63fdb19` · **Funkce:** `299–304` · **Zmrazený rozsah (historie):** `297–302` · **Původní název:** `test_c_exception_class_is_parsed_from_traceback_when_not_given`

**Příprava:** Záznam `error` bez typu chyby, jen s tracebackem končícím `AttributeError: nope`.

**Požadovaný assert contract:** `error_kind` řádku je `AttributeError`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-24ff55f57417582c"></a>
#### 14. Vlastní selhání telemetrie se do ní nevrací

**ID:** `SYMBOL-24ff55f57417582c` · **Funkce:** `307–311` · **Zmrazený rozsah (historie):** `305–309` · **Původní název:** `test_c_telemetrys_own_failures_do_not_feed_themselves`

**Příprava:** Záznam `error` s událostí `server_error_telemetry.flush_failed` z loggeru `utils.logging_telemetry`.

**Požadovaný assert contract:** `pending()` je 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-3a639110a7054e99"></a>
#### 15. Opakovaná chyba je jeden řádek s počtem

**ID:** `SYMBOL-3a639110a7054e99` · **Funkce:** `318–325` · **Zmrazený rozsah (historie):** `316–323` · **Původní název:** `test_d_looping_error_is_one_row_with_a_count`

**Příprava:** Tisíckrát týž záznam `error` (`x.failed`, `ValueError`).

**Požadovaný assert contract:** Vznikne jeden řádek s `occurrence_count` 1000.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-96a6a51387d1d9d7"></a>
#### 16. Buffer má strop a počítá zahozené

**ID:** `SYMBOL-96a6a51387d1d9d7` · **Funkce:** `328–336` · **Zmrazený rozsah (historie):** `326–334` · **Původní název:** `test_d_buffer_is_bounded_and_counts_what_it_dropped`

**Příprava:** Nový [`ServerErrorCollector`](../backend/serverovy-sber-chyb.md#symbol-d4680c9e5906080c) s `max_keys=5`; padesát zachycení s různým `error_kind`.

**Požadovaný assert contract:** `pending()` je 5 a `status()["dropped"]` je 45.

**Meze:** Používá samostatnou instanci sběrače, ne globální. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-e0e604112eba6fd4"></a>
#### 17. Idempotenční klíč je stálý v časovém kbelíku

**ID:** `SYMBOL-e0e604112eba6fd4` · **Funkce:** `339–350` · **Zmrazený rozsah (historie):** `337–348` · **Původní název:** `test_d_idempotency_key_is_stable_within_a_time_bucket`

**Příprava:** Pevný čas 4. 8. 2026 12:03:30 UTC; tři dvojice zachycení a [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) s časem `now`, `now` plus 1 min a `now` plus 10 min.

**Požadovaný assert contract:** Klíče prvních dvou řádků se rovnají a třetí se od prvního liší.

**Meze:** Délku kbelíku případ nečte; dokládá jen, že 1 min je uvnitř a 10 min mimo. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-cda43099dc9bc111"></a>
#### 18. Jeden flush nemá duplicitní klíče

**ID:** `SYMBOL-cda43099dc9bc111` · **Funkce:** `353–360` · **Zmrazený rozsah (historie):** `351–358` · **Původní název:** `test_d_one_flush_never_produces_duplicate_keys`

**Příprava:** Táž událost jednou jako `warning` a jednou jako `error` s `error_class` `ValueError`.

**Požadovaný assert contract:** Idempotenční klíče vzniklých řádků jsou navzájem různé.

**Meze:** Počet řádků případ nekontroluje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-9e8fb743ac3b9bf5"></a>
#### 19. Serverový otisk nekoliduje s mobilním

**ID:** `SYMBOL-9e8fb743ac3b9bf5` · **Funkce:** `363–372` · **Zmrazený rozsah (historie):** `361–370` · **Původní název:** `test_d_server_fingerprint_never_collides_with_mobile`

**Příprava:** Funkce [`compute_fingerprint`](../backend/diagnostika-prijem.md#symbol-d264e4cc7ad0d946) pro `AttributeError` bez rozsahu, s rozsahem `server_log:error` a s prázdným rozsahem.

**Požadovaný assert contract:** Otisk s rozsahem se liší od mobilního a otisk s prázdným rozsahem se rovná mobilnímu.

**Meze:** Jen jedna dvojice vstupů. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-7651b16aac14426e"></a>
#### 20. Procesor vrátí slovník události beze změny

**ID:** `SYMBOL-7651b16aac14426e` · **Funkce:** `379–386` · **Zmrazený rozsah (historie):** `377–384` · **Původní název:** `test_e_processor_returns_event_dict_unchanged`

**Příprava:** Funkce [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) se slovníkem s událostí, typem chyby a `user_id`.

**Požadovaný assert contract:** Vrátí tentýž objekt a jeho obsah se nezměnil.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-514f2c855d8950a5"></a>
#### 21. Procesor nevyhodí výjimku na nesmyslný vstup

**ID:** `SYMBOL-514f2c855d8950a5` · **Funkce:** `389–399` · **Zmrazený rozsah (historie):** `387–397` · **Původní název:** `test_e_processor_never_raises_on_garbage`

**Příprava:** Tři slovníky: s událostí typu [`test_e_processor_never_raises_on_garbage.Exploding`](#symbol-be7eab381781fe0b), s takovými hodnotami v typu chyby a cestě a prázdný; každý do [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) s úrovní `error`.

**Požadovaný assert contract:** Každé volání vrátí tentýž slovník a nevyhodí výjimku.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-0107e595f9e90664"></a>
#### 22. Zachycení s prázdnými hodnotami nevyhodí výjimku

**ID:** `SYMBOL-0107e595f9e90664` · **Funkce:** `402–404` · **Zmrazený rozsah (historie):** `400–402` · **Původní název:** `test_e_capture_never_raises`

**Příprava:** Globální sběrač: `capture` s prázdným `error_kind` a `capture` se samými `None`.

**Požadovaný assert contract:** Obě volání vrátí `False`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-a3c27489c268367a"></a>
#### 23. Selhání zápisu se nešíří ven

**ID:** `SYMBOL-a3c27489c268367a` · **Funkce:** `407–431` · **Zmrazený rozsah (historie):** `405–429` · **Původní název:** `test_e_flush_failure_does_not_propagate`

**Příprava:** Jeden záznam `error`; vnořená třída [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390) jako session, jejíž `execute` vyhodí `RuntimeError`; `monkeypatch` nahradí `database.AsyncSessionLocal` lambdou, která ji vrací; [`flush_once`](../backend/serverovy-sber-chyb.md#symbol-cef5dd7282be6a49) přes `asyncio.run`.

**Požadovaný assert contract:** Flush vrátí 0 zapsaných a `status()["last_flush_error"]` je `RuntimeError`.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-dbc694c70040ba63"></a>
#### 24. Po neúspěšném zápisu se položky nevracejí do bufferu

**ID:** `SYMBOL-dbc694c70040ba63` · **Funkce:** `434–459` · **Zmrazený rozsah (historie):** `432–457` · **Původní název:** `test_e_flush_does_not_requeue_forever`

**Příprava:** Jeden záznam `error`; vnořená třída [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119) se selhávajícím `execute` a stejná náhrada `AsyncSessionLocal`; flush.

**Požadovaný assert contract:** `pending()` je potom 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-bf84036eca31cf3f"></a>
#### 25. Úspěšný flush zapíše řádky a započte je

**ID:** `SYMBOL-bf84036eca31cf3f` · **Funkce:** `462–504` · **Zmrazený rozsah (historie):** `460–502` · **Původní název:** `test_e_successful_flush_writes_rows_and_counts_them`

**Příprava:** Dva záznamy `error` (`ValueError`, `KeyError`); vnořené třídy [`test_e_successful_flush_writes_rows_and_counts_them.Session`](#symbol-cd70d799e7cdca89) (zaznamená commit a rollback) a [`test_e_successful_flush_writes_rows_and_counts_them.Repo`](#symbol-e2b5389ddbe8cecc) (zaznamená řádky); `monkeypatch` nahradí `AsyncSessionLocal` a `AppErrorLogRepository`; flush.

**Požadovaný assert contract:** Flush vrátí 2, commit proběhl, rollback ne, druhy chyb jsou `ValueError` a `KeyError`, všechny řádky mají `user_id` `None`, `status()` má `written` 2 a `last_flush_error` `None` a [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be) vrátí stav `alive`.

**Meze:** Repozitář je nahrazený; skutečný upsert [`upsert_system_rows`](../backend/diagnostika-vymaz.md#symbol-5848511053a16320) se nevolá. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-fc82e8387a74f59f"></a>
#### 26. Zachycení nesahá na databázi

**ID:** `SYMBOL-fc82e8387a74f59f` · **Funkce:** `507–513` · **Zmrazený rozsah (historie):** `505–511` · **Původní název:** `test_e_capture_touches_no_database`

**Příprava:** Přečte text `utils/logging_telemetry.py` a vyřízne tělo od `def capture(` po komentář `# ── čtení`.

**Požadovaný assert contract:** Tělo neobsahuje `await `, `AsyncSessionLocal`, `execute(`, `requests.` ani `httpx`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Hranice výřezu závisí na textu komentáře. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-9cb8b7d1141afce8"></a>
#### 27. Smyčka flushe je registrovaná pro dohled

**ID:** `SYMBOL-9cb8b7d1141afce8` · **Funkce:** `516–525` · **Zmrazený rozsah (historie):** `514–523` · **Původní název:** `test_e_scheduler_loop_is_registered_for_supervision`

**Příprava:** Importuje `EXPECTED_TASKS` a `TASK_SERVER_ERROR_FLUSH` z `tasks.task_registry`; přečte text `main.py`.

**Požadovaný assert contract:** `TASK_SERVER_ERROR_FLUSH` je v `EXPECTED_TASKS`; `main.py` obsahuje `schedule_server_error_flush` a `final_flush`.

**Meze:** Text `main.py` se jen prohledá; spuštění smyčky ani posledního flushe se neověřuje. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-8923d706850adfa5"></a>
#### 28. Klient se nemůže vydávat za server

**ID:** `SYMBOL-8923d706850adfa5` · **Funkce:** `532–548` · **Zmrazený rozsah (historie):** `530–546` · **Původní název:** `test_f_client_cannot_claim_a_server_source`

**Příprava:** Pro každý zdroj z `tel.SERVER_SOURCES` sestaví `AppErrorItem` se serverovým zdrojem a zavolá `build_row` služby [`AppErrorService`](../backend/diagnostika-prijem.md#symbol-e905dc4b2e7ceaef) (bez session) s `user_id` 1.

**Požadovaný assert contract:** Žádný serverový zdroj není v klientském `SOURCES` a zdroj sestaveného řádku je vždy `manual`.

**Meze:** Volá jen sestavení řádku, ne HTTP příjem. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-00992c10dff08e60"></a>
#### 29. Serverové řádky jdou v dohledu odlišit

**ID:** `SYMBOL-00992c10dff08e60` · **Funkce:** `551–560` · **Zmrazený rozsah (historie):** `549–558` · **Původní název:** `test_f_server_rows_are_taggable_in_the_dashboard`

**Příprava:** Čte `GROUP_COLUMNS` z repozitáře; jeden záznam `error` a řádek z [`_rows`](#symbol-b06a6c621b21b75e).

**Požadovaný assert contract:** `GROUP_COLUMNS` obsahuje `source` i `platform`; zdroj řádku je ze `SERVER_SOURCES`, platforma je `tel.SERVER_PLATFORM` a verze `tel.SERVER_APP_VERSION`.

**Meze:** Dohled se nespouští. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-a0a4eecf2cf94afa"></a>
#### 30. Stav sběru odliší klid od mrtvého sběrače

**ID:** `SYMBOL-a0a4eecf2cf94afa` · **Funkce:** `567–582` · **Zmrazený rozsah (historie):** `565–580` · **Původní název:** `test_g_pipeline_state_distinguishes_quiet_from_dead`

**Příprava:** Postupně nastavuje `started_at`, `last_flush_at` (teď, před 2 h, teď) a `last_flush_error` globálního sběrače a pokaždé volá [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be).

**Požadovaný assert contract:** Stavy jdou v pořadí `not_started`, `starting`, `alive`, `stalled` a `degraded`.

**Meze:** Prahovou dobu pro `stalled` případ nečte; dokládá jen, že 2 h jsou za ní. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-3c0a5e78983d3b9e"></a>
#### 31. Stav sběru nevyhodí výjimku ani na nesmyslný typ

**ID:** `SYMBOL-3c0a5e78983d3b9e` · **Funkce:** `585–587` · **Zmrazený rozsah (historie):** `583–585` · **Původní název:** `test_g_pipeline_status_never_raises`

**Příprava:** `last_flush_at` nastaví na řetězec „rozbité“.

**Požadovaný assert contract:** Funkce [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be) vrátí slovník, jehož `state` je řetězec.

**Meze:** Konkrétní hodnotu stavu nekontroluje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-ebcb7925b0cb09a2"></a>
#### 32. Stav nese čítač přiřazených řádků

**ID:** `SYMBOL-ebcb7925b0cb09a2` · **Funkce:** `590–593` · **Zmrazený rozsah (historie):** `588–591` · **Původní název:** `test_g_status_exposes_attribution_counter`

**Příprava:** Vynulovaný globální sběrač.

**Požadovaný assert contract:** `status()["attributed"]` je 0.

**Meze:** Kontroluje jen přítomnost a výchozí hodnotu čítače. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-fb60abfb58569049"></a>
#### 33. Dohled čte stav sběru, ne počet řádků

**ID:** `SYMBOL-fb60abfb58569049` · **Funkce:** `596–603` · **Zmrazený rozsah (historie):** `594–601` · **Původní název:** `test_g_dashboard_reads_pipeline_state_not_row_count`

**Příprava:** Přečte text `services/admin_dashboard_service.py`.

**Požadovaný assert contract:** Text obsahuje `pipeline_status` a `pipeline_state == "alive"`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-1c42f82ee2d44c43"></a>
#### 34. Se souhlasem nese řádek `user_id`

**ID:** `SYMBOL-1c42f82ee2d44c43` · **Funkce:** `710–718` · **Zmrazený rozsah (historie):** `708–716` · **Původní název:** `test_h_consent_granted_puts_user_id_on_the_row`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; záznam `error` s `user_id` 7; flush harnessem.

**Požadovaný assert contract:** Zapíše se 1 řádek, `user_ids()` je [7], commit proběhl a `status()["attributed"]` je 1.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-024d085f36fe0502"></a>
#### 35. Bez souhlasu je řádek anonymní

**ID:** `SYMBOL-024d085f36fe0502` · **Funkce:** `721–729` · **Zmrazený rozsah (historie):** `719–727` · **Původní název:** `test_h_without_consent_the_row_is_anonymous`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` s odvolaným souhlasem uživatele 7; záznam `error` s `user_id` 7; flush.

**Požadovaný assert contract:** Zapíše se 1 řádek, `user_ids()` je [`None`] a `attributed` je 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-cd94593dc1ee44f2"></a>
#### 36. Bez záznamu souhlasu je řádek anonymní

**ID:** `SYMBOL-cd94593dc1ee44f2` · **Funkce:** `732–739` · **Zmrazený rozsah (historie):** `730–737` · **Původní název:** `test_h_user_with_no_consent_record_at_all_is_anonymous`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` bez souhlasů; záznam `error` s `user_id` 7; flush.

**Požadovaný assert contract:** `user_ids()` je [`None`].

**Meze:** Počet zapsaných řádků případ nekontroluje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-d18fab4824015ebe"></a>
#### 37. Systémová chyba bez uživatele zůstane anonymní

**ID:** `SYMBOL-d18fab4824015ebe` · **Funkce:** `742–750` · **Zmrazený rozsah (historie):** `740–748` · **Původní název:** `test_h_system_error_without_user_stays_anonymous`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; záznam `error` bez `user_id` z loggeru `tasks.dexcom_sync`; flush.

**Požadovaný assert contract:** `user_ids()` je [`None`] a dotazů na souhlas je 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-0a9924c781787f7e"></a>
#### 38. Selhání dotazu na souhlas: bez jmenovky, ale chyba se uloží

**ID:** `SYMBOL-0a9924c781787f7e` · **Funkce:** `753–767` · **Zmrazený rozsah (historie):** `751–765` · **Původní název:** `test_h_consent_lookup_failure_is_fail_closed_but_keeps_the_error`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7, jehož `execute` vyhodí `RuntimeError`; záznam `error` s `user_id` 7; flush.

**Požadovaný assert contract:** Zapíše se 1 řádek, `user_ids()` je [`None`] a `last_flush_error` je `None`.

**Meze:** Harness obsluhuje jednou session dotaz na souhlas i zápis; zápis jde přes nahrazený repozitář, takže výjimka zasáhne jen dotaz na souhlas. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-d46d7b3874b0f0c5"></a>
#### 39. Dva uživatelé v jednom kbelíku mají vlastní řádky

**ID:** `SYMBOL-d46d7b3874b0f0c5` · **Funkce:** `770–782` · **Zmrazený rozsah (historie):** `768–780` · **Původní název:** `test_h_two_users_in_one_bucket_get_their_own_rows`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatelů 7 a 9; dvě různé chyby, každá s jiným `user_id`; flush.

**Požadovaný assert contract:** `user_ids()` je [7, 9], idempotenční klíče jsou dva různé a každý má nejvýš 64 znaků.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-33e63189927f4ae6"></a>
#### 40. Táž chyba od dvou uživatelů ztratí jmenovku

**ID:** `SYMBOL-33e63189927f4ae6` · **Funkce:** `785–797` · **Zmrazený rozsah (historie):** `783–795` · **Původní název:** `test_h_same_error_from_two_users_loses_the_label`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatelů 7 a 9; táž chyba jednou s `user_id` 7 a jednou s 9; flush.

**Požadovaný assert contract:** Vznikne jeden řádek s `user_id` `None` a `occurrence_count` 2.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-f954de37d7f2194a"></a>
#### 41. Anonymní výskyt zruší jmenovku

**ID:** `SYMBOL-f954de37d7f2194a` · **Funkce:** `800–808` · **Zmrazený rozsah (historie):** `798–806` · **Původní název:** `test_h_anonymous_occurrence_taints_the_label`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; táž chyba jednou s `user_id` 7 a jednou bez něj; flush.

**Požadovaný assert contract:** `user_id` prvního zapsaného řádku je `None`.

**Meze:** Počet řádků případ nekontroluje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-600e9e02c3ab01b0"></a>
#### 42. Sestavení řádků je ve výchozím stavu anonymní

**ID:** `SYMBOL-600e9e02c3ab01b0` · **Funkce:** `811–819` · **Zmrazený rozsah (historie):** `809–817` · **Původní název:** `test_h_build_rows_defaults_to_anonymous`

**Příprava:** Záznam `error` s `user_id` 7; položky z `drain()`; [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) bez souhlasů, se souhlasem `{9}` a se souhlasem `{7}`.

**Požadovaný assert contract:** `user_id` prvního řádku je `None`, `None` a 7.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-b8dd709584e2b581"></a>
#### 43. Zachycení ani po změně nesahá na databázi

**ID:** `SYMBOL-b8dd709584e2b581` · **Funkce:** `822–833` · **Zmrazený rozsah (historie):** `820–831` · **Původní název:** `test_h_capture_still_touches_no_database_after_the_change`

**Příprava:** Stejný výřez těla `capture` jako v případu 26.

**Požadovaný assert contract:** Tělo neobsahuje `await `, `has_consent`, `AsyncSessionLocal` ani `_resolve_consented`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-7d93b4fde80e7cf2"></a>
#### 44. Souhlas je v cache, flush se neptá za každou chybu

**ID:** `SYMBOL-7d93b4fde80e7cf2` · **Funkce:** `836–851` · **Zmrazený rozsah (historie):** `834–849` · **Původní název:** `test_h_consent_is_cached_so_flush_does_not_query_per_error`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; tři různé chyby s `user_id` 7 a flush; potom čtvrtá chyba a druhý flush.

**Požadovaný assert contract:** Po prvním flushi je 1 dotaz na souhlas a `user_ids()` je [7, 7, 7]; po druhém flushi je dotazů stále 1 a `user_ids()` je [7].

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-6f51836830e298a5"></a>
#### 45. Vypršená cache se ptá znovu

**ID:** `SYMBOL-6f51836830e298a5` · **Funkce:** `854–863` · **Zmrazený rozsah (historie):** `852–861` · **Původní název:** `test_h_expired_cache_asks_again`

**Příprava:** `monkeypatch` nastaví `tel.CONSENT_CACHE_TTL_SEC` na 0; harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; dvakrát chyba a flush.

**Požadovaný assert contract:** Dotazy na souhlas jsou 2.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-01e104a6e89e8519"></a>
#### 46. Odvolání smaže kandidáty už v bufferu

**ID:** `SYMBOL-01e104a6e89e8519` · **Funkce:** `866–875` · **Zmrazený rozsah (historie):** `864–873` · **Původní název:** `test_h_revocation_scrubs_candidates_already_in_the_buffer`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; chyba s `user_id` 7, potom [`on_consent_revoked`](../backend/serverovy-sber-chyb.md#symbol-b23ad62b89db9340) pro uživatele 7 a flush.

**Požadovaný assert contract:** Zapíše se 1 řádek, `user_ids()` je [`None`] a dotazů na souhlas je 0.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-7b7e82f7fc4376ce"></a>
#### 47. Odvolání zahodí cache souhlasu

**ID:** `SYMBOL-7b7e82f7fc4376ce` · **Funkce:** `878–896` · **Zmrazený rozsah (historie):** `876–894` · **Původní název:** `test_h_revocation_drops_the_consent_cache`

**Příprava:** Harness [`_FlushHarness`](#symbol-6f40c1717d6d2dc7) nainstalovaný přes `monkeypatch` se souhlasem uživatele 7; chyba a flush; potom [`on_consent_revoked`](../backend/serverovy-sber-chyb.md#symbol-b23ad62b89db9340), harness přepnutý na odvolaný souhlas, další chyba a flush.

**Požadovaný assert contract:** Po prvním flushi `user_ids()` [7] a 1 dotaz; po druhém 2 dotazy a `user_ids()` [`None`].

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-3a6f2467d39ce491"></a>
#### 48. Odvolání odpojí serverové řádky, nesmaže je

**ID:** `SYMBOL-3a6f2467d39ce491` · **Funkce:** `900–917` · **Dekorátor:** ř. 899 · **Zmrazený rozsah (historie):** `898–915` · **Původní název:** `test_h_revocation_unlinks_server_rows_without_deleting_them`

**Příprava:** Funkce [`unlink_server_rows_for_user`](../backend/diagnostika-vymaz.md#symbol-bc56102721dd39ee) nad [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9) s `rowcount` 3 pro uživatele 42; poslední statement převede [`_sql`](#symbol-42b20ea1d4f1234c).

**Požadovaný assert contract:** Vrátí 3; SQL začíná `UPDATE app_error_log`, po odstranění mezer kolem `=` obsahuje `user_id=NULL`, neobsahuje `DELETE` a obsahuje každý serverový zdroj.

**Meze:** Ověřuje text sestaveného SQL pro dialekt PostgreSQL, ne jeho provedení. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-fb3549d842cf2bf0"></a>
#### 49. Mazání uživatele se nedotkne serverových řádků

**ID:** `SYMBOL-fb3549d842cf2bf0` · **Funkce:** `921–933` · **Dekorátor:** ř. 920 · **Zmrazený rozsah (historie):** `919–931` · **Původní název:** `test_h_user_delete_never_removes_server_rows`

**Příprava:** Funkce [`delete_for_user`](../backend/diagnostika-vymaz.md#symbol-3fcd9122b56de6b9) nad [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9) s `rowcount` 5 pro uživatele 42; poslední statement převede [`_sql`](#symbol-42b20ea1d4f1234c).

**Požadovaný assert contract:** Vrátí 5; SQL začíná `DELETE FROM app_error_log`, obsahuje `NOT IN` a každý serverový zdroj.

**Meze:** Ověřuje text SQL, ne jeho provedení. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-96fe68bed0e3f32b"></a>
#### 50. Cesta odvolání udělá oba kroky

**ID:** `SYMBOL-96fe68bed0e3f32b` · **Funkce:** `937–970` · **Dekorátor:** ř. 936 · **Zmrazený rozsah (historie):** `935–968` · **Původní název:** `test_h_revoke_path_does_both_steps`

**Příprava:** Vnořené třídy [`test_h_revoke_path_does_both_steps.Repo`](#symbol-0db6a828ce90a63a) (mazání vrací 2, odpojení 3) a [`test_h_revoke_path_does_both_steps.Audit`](#symbol-52ba0c33331f81c3) zaznamenávají volání; `monkeypatch` je dosadí do `services.diagnostics_purge`; [`purge_diagnostics_for_user`](../backend/diagnostika-vymaz.md#symbol-b410c965204f72e4) nad [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9) pro uživatele 42.

**Požadovaný assert contract:** Vrátí 2 smazané; volání obsahují mazání i odpojení pro uživatele 42 a auditní záznam nese `server_rows_unlinked` 3.

**Meze:** Napojení na `ConsentService.revoke`, o kterém mluví docstring, se tu nevolá. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-cf138f5574bc3034"></a>
#### 51. Klíč účelu se shoduje s branou souhlasu

**ID:** `SYMBOL-cf138f5574bc3034` · **Funkce:** `973–979` · **Zmrazený rozsah (historie):** `971–977` · **Původní název:** `test_h_purpose_key_matches_the_consent_gate`

**Příprava:** Volá [`_diagnostics_purpose`](../backend/serverovy-sber-chyb.md#symbol-31cf1fb60ae3ea39) a čte `ConsentPurpose.ANALYTICS_DIAGNOSTICS`.

**Požadovaný assert contract:** Výsledek se rovná hodnotě výčtu i řetězci `analytics_diagnostics`.

**Meze:** Jen klíč účelu. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-b521fa34cf425f05"></a>
#### 52. Uživatel požadavku v kontextové proměnné

**ID:** `SYMBOL-b521fa34cf425f05` · **Funkce:** `982–992` · **Zmrazený rozsah (historie):** `980–990` · **Původní název:** `test_h_request_user_contextvar_is_isolated_and_optional`

**Příprava:** Funkce [`current_request_user`](../backend/serverovy-sber-chyb.md#symbol-06960dd141e3a214), [`bind_request_user`](../backend/serverovy-sber-chyb.md#symbol-3a113714785a5653) s 11, zachycení přímo sběračem a potom vazba na `None`.

**Požadovaný assert contract:** Na začátku vrátí `None`; po vazbě 11; vyprázdněná položka nese `user_id` 11; po vazbě na `None` vrátí `None`.

**Meze:** Izolaci mezi souběžnými požadavky případ nezkouší. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-e6ac539e464b9a64"></a>
#### 53. Nesmyslné `user_id` se nestane jmenovkou

**ID:** `SYMBOL-e6ac539e464b9a64` · **Funkce:** `995–1003` · **Zmrazený rozsah (historie):** `993–1001` · **Původní název:** `test_h_garbage_user_id_never_becomes_a_label`

**Příprava:** Pro hodnoty „admin“, 0, −5, `True`, `False`, `None`, 3,9 a `[1]` vynuluje sběrač, zachytí chybu s tímto `user_id` a přečte položku z `drain()`.

**Požadovaný assert contract:** Pro každou hodnotu je výsledné `user_id` `None` nebo 3.

**Meze:** Aserce připouští 3 u všech vstupů, nejen u 3,9; které vstupy dají `None`, jednotlivě nerozlišuje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-482f8280fedc2d9c"></a>
#### 54. Autentizace váže uživatele požadavku

**ID:** `SYMBOL-482f8280fedc2d9c` · **Funkce:** `1006–1010` · **Zmrazený rozsah (historie):** `1004–1008` · **Původní název:** `test_h_auth_binds_the_request_user`

**Příprava:** Přečte text `services/auth_service.py`.

**Požadovaný assert contract:** Text obsahuje `bind_request_user(user.id)`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-d611e175a8512d74"></a>
#### 55. Výslovné odhlášení drží řádek mimo telemetrii

**ID:** `SYMBOL-d611e175a8512d74` · **Funkce:** `1066–1074` · **Zmrazený rozsah (historie):** `1064–1072` · **Původní název:** `test_i_explicit_opt_out_keeps_row_out_of_telemetry`

**Příprava:** Záznam `warning` s událostí `libre.fetch_failed`, `transient` pravdivé a `telemetry=False` z loggeru `services.libre_link_up_poller`.

**Požadovaný assert contract:** [`_rows`](#symbol-b06a6c621b21b75e) vrátí prázdný seznam.

**Meze:** Blokový komentář vyžaduje odhlášení jen tam, kde totéž riziko hlídá pozitivní detekce (`libre.ingest_stale`); to případ neověřuje. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-e91791740c13cc9c"></a>
#### 56. Odhlášení platí i pro úroveň `error`

**ID:** `SYMBOL-e91791740c13cc9c` · **Funkce:** `1077–1083` · **Zmrazený rozsah (historie):** `1075–1081` · **Původní název:** `test_i_opt_out_does_not_leak_to_other_levels`

**Příprava:** Záznam `error` s `telemetry=False`.

**Požadovaný assert contract:** [`_rows`](#symbol-b06a6c621b21b75e) vrátí prázdný seznam.

**Meze:** Název mluví o tom, že odhlášení „neprosakuje“ do jiných úrovní; docstring i kód ale ověřují, že odhlášení platí i pro `error`. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-8a5f82b8dbf84e6f"></a>
#### 57. Stejná událost bez odhlášení se dál sbírá

**ID:** `SYMBOL-8a5f82b8dbf84e6f` · **Funkce:** `1086–1099` · **Zmrazený rozsah (historie):** `1084–1097` · **Původní název:** `test_i_same_event_WITHOUT_opt_out_is_still_captured`

**Příprava:** Záznam `error` s událostí `libre.fetch_failed`, chybou `_LluAuthError` a `transient` nepravdivé, bez klíče `telemetry`.

**Požadovaný assert contract:** Vznikne jeden řádek.

**Meze:** Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

<a id="symbol-7fe2f660ed678444"></a>
#### 58. Odhlášení musí být přesně `False`

**ID:** `SYMBOL-7fe2f660ed678444` · **Funkce:** `1102–1114` · **Zmrazený rozsah (historie):** `1100–1112` · **Původní název:** `test_i_opt_out_must_be_exactly_false_not_falsy`

**Příprava:** Pro hodnoty `telemetry` 0, `None`, prázdný řetězec a „false“ vynuluje sběrač a zachytí záznam `error`.

**Požadovaný assert contract:** Pro každou hodnotu vznikne jeden řádek.

**Meze:** Docstring zmiňuje i chybějící klíč; ten zkouší až případ 57. Volá produkční funkce v paměti; databáze, skutečný structlog ani dohled se nespouštějí. Vazba: bez CALC karty (případ kontroluje sběr, redakci, slučování nebo zápis serverové telemetrie chyb, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-server-error-telemetry-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_server_error_telemetry_2026_08.py` · **Umístění:** `1–1114` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč sběr serverových chyb otevřel nový kanál úniku údajů, a vyjmenovává bloky A až H; blok I uvádí blokový komentář z 16. 8. 2026. Importuje `asyncio`, `json`, `re`, `datetime`, `Path`, `SimpleNamespace`, `pytest`, `SOURCES` a [`compute_fingerprint`](../backend/diagnostika-prijem.md#symbol-d264e4cc7ad0d946), `LOG_CONTEXT_ALLOWLIST` a [`redact_log_context`](../backend/logovani-a-redakce.md#symbol-00506a2d4f98c61e) a `utils.logging_telemetry` jako `tel`. Konstanty `_BACKEND`, `_JWT_JEHLA` a `PHI_NEEDLES` jsou mimo inventář identit. Bez `pytestmark`.

<a id="symbol-e059587f27a9514a"></a>
#### `setup_schema`

**ID:** `SYMBOL-e059587f27a9514a` · **Umístění:** `46–48` · **Role:** pomocná definice

Fixture s rozsahem `session` bez těla (jen `yield`); přepisuje stejnojmennou automatickou session fixture z conftestu ([`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367)), aby modul nesahal na PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-a6b201cabde9f73a"></a>
#### `clean_collector`

**ID:** `SYMBOL-a6b201cabde9f73a` · **Umístění:** `52–55` · **Role:** pomocná definice

Automatická fixture (`autouse=True`) bez vstupu: před případem i po něm zavolá `tel.collector.reset()`. Jménem ji žádný případ nežádá.

<a id="symbol-6eed80e319243056"></a>
#### `_capture_log`

**ID:** `SYMBOL-6eed80e319243056` · **Umístění:** `58–61` · **Role:** pomocná definice

Vstupy: úroveň, slovník události a jméno loggeru (výchozí `routers.demo`). Doplní `logger` do kopie slovníku a pošle ji do [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) (podle docstringu stejnou cestou jako processor structlogu v provozu). Podle výskytu jména ve zdroji ho používá 34 z 58 případů modulu (č. 1, 3, 6, 8, 9, 10, 11, 12, 13, 14, 15, 17, 18, 23, 24, 25, 29, 34, 35, 36, 37, 38, 39, 40, 41, 42, 44, 45, 46, 47, 55, 56, 57, 58).

<a id="symbol-b06a6c621b21b75e"></a>
#### `_rows`

**ID:** `SYMBOL-b06a6c621b21b75e` · **Umístění:** `64–65` · **Role:** pomocná definice

Bez vstupu. Vyprázdní globální sběrač (`drain()`) a vrátí řádky z [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) bez množiny souhlasů. Podle výskytu jména ve zdroji ho používá 14 z 58 případů modulu (č. 1, 3, 6, 8, 11, 12, 13, 15, 18, 29, 55, 56, 57, 58).

<a id="symbol-be7eab381781fe0b"></a>
#### `test_e_processor_never_raises_on_garbage.Exploding` (vnořená třída)

**ID:** `SYMBOL-be7eab381781fe0b` · **Umístění:** `390–392` · **Zmrazený rozsah (historie):** `388–390` · **Role:** pomocná definice · **Vlastník:** [případ 5.21 `test_e_processor_never_raises_on_garbage`](#symbol-514f2c855d8950a5)

Vnořená třída případu, jejíž převod na řetězec vyhodí výjimku. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 395, 396.

<a id="symbol-d5a35796210fd310"></a>
#### `test_e_processor_never_raises_on_garbage.Exploding.__str__` (metoda)

**ID:** `SYMBOL-d5a35796210fd310` · **Umístění:** `391–392` · **Zmrazený rozsah (historie):** `389–390` · **Role:** pomocná definice · **Vlastník:** [`test_e_processor_never_raises_on_garbage.Exploding`](#symbol-be7eab381781fe0b)

Vyhodí `RuntimeError` s textem „boom“.

<a id="symbol-e70066e95c093390"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession` (vnořená třída)

**ID:** `SYMBOL-e70066e95c093390` · **Umístění:** `411–425` · **Zmrazený rozsah (historie):** `409–423` · **Role:** pomocná definice · **Vlastník:** [případ 5.23 `test_e_flush_failure_does_not_propagate`](#symbol-a3c27489c268367a)

Vnořená třída případu: asynchronní session, jejíž `execute` selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 23) na ř. 428.

<a id="symbol-2f0c743aabdaddac"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession.__aenter__` (metoda)

**ID:** `SYMBOL-2f0c743aabdaddac` · **Umístění:** `412–413` · **Zmrazený rozsah (historie):** `410–411` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390)

Asynchronní; vrátí samu sebe (instanci session).

<a id="symbol-2b6181135a9bf308"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession.__aexit__` (metoda)

**ID:** `SYMBOL-2b6181135a9bf308` · **Umístění:** `415–416` · **Zmrazený rozsah (historie):** `413–414` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390)

Asynchronní; vrátí `False`.

<a id="symbol-3df8a65e5584bb9c"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession.execute` (metoda)

**ID:** `SYMBOL-3df8a65e5584bb9c` · **Umístění:** `418–419` · **Zmrazený rozsah (historie):** `416–417` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390)

Asynchronní; vyhodí `RuntimeError` s textem „db is down“.

<a id="symbol-3af20aae595eecc9"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession.commit` (metoda)

**ID:** `SYMBOL-3af20aae595eecc9` · **Umístění:** `421–422` · **Zmrazený rozsah (historie):** `419–420` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390)

Asynchronní; nic nedělá.

<a id="symbol-66c29b8d906aa902"></a>
#### `test_e_flush_failure_does_not_propagate.ExplodingSession.rollback` (metoda)

**ID:** `SYMBOL-66c29b8d906aa902` · **Umístění:** `424–425` · **Zmrazený rozsah (historie):** `422–423` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_failure_does_not_propagate.ExplodingSession`](#symbol-e70066e95c093390)

Asynchronní; nic nedělá.

<a id="symbol-749c2bdc3533f119"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding` (vnořená třída)

**ID:** `SYMBOL-749c2bdc3533f119` · **Umístění:** `441–455` · **Zmrazený rozsah (historie):** `439–453` · **Role:** pomocná definice · **Vlastník:** [případ 5.24 `test_e_flush_does_not_requeue_forever`](#symbol-dbc694c70040ba63)

Vnořená třída případu: asynchronní session se selhávajícím `execute`, stejná jako v případu 23. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 24) na ř. 457.

<a id="symbol-d9f2b7d16ee0b7d5"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding.__aenter__` (metoda)

**ID:** `SYMBOL-d9f2b7d16ee0b7d5` · **Umístění:** `442–443` · **Zmrazený rozsah (historie):** `440–441` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119)

Asynchronní; vrátí samu sebe (instanci session).

<a id="symbol-f91aba9dcf271525"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding.__aexit__` (metoda)

**ID:** `SYMBOL-f91aba9dcf271525` · **Umístění:** `445–446` · **Zmrazený rozsah (historie):** `443–444` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119)

Asynchronní; vrátí `False`.

<a id="symbol-de030273fc9b17ed"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding.execute` (metoda)

**ID:** `SYMBOL-de030273fc9b17ed` · **Umístění:** `448–449` · **Zmrazený rozsah (historie):** `446–447` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119)

Asynchronní; vyhodí `RuntimeError` s textem „nope“.

<a id="symbol-eb50d5e84d58cf4c"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding.commit` (metoda)

**ID:** `SYMBOL-eb50d5e84d58cf4c` · **Umístění:** `451–452` · **Zmrazený rozsah (historie):** `449–450` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119)

Asynchronní; nic nedělá.

<a id="symbol-d680cb993b987513"></a>
#### `test_e_flush_does_not_requeue_forever.Exploding.rollback` (metoda)

**ID:** `SYMBOL-d680cb993b987513` · **Umístění:** `454–455` · **Zmrazený rozsah (historie):** `452–453` · **Role:** pomocná definice · **Vlastník:** [`test_e_flush_does_not_requeue_forever.Exploding`](#symbol-749c2bdc3533f119)

Asynchronní; nic nedělá.

<a id="symbol-cd70d799e7cdca89"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Session` (vnořená třída)

**ID:** `SYMBOL-cd70d799e7cdca89` · **Umístění:** `469–480` · **Zmrazený rozsah (historie):** `467–478` · **Role:** pomocná definice · **Vlastník:** [případ 5.25 `test_e_successful_flush_writes_rows_and_counts_them`](#symbol-bf84036eca31cf3f)

Vnořená třída případu: asynchronní session bez `execute`, zaznamenává commit a rollback do slovníku `seen`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 25) na ř. 492.

<a id="symbol-b322274ac131ee9c"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Session.__aenter__` (metoda)

**ID:** `SYMBOL-b322274ac131ee9c` · **Umístění:** `470–471` · **Zmrazený rozsah (historie):** `468–469` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Session`](#symbol-cd70d799e7cdca89)

Asynchronní; vrátí samu sebe (instanci session).

<a id="symbol-f09167e22fd89304"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Session.__aexit__` (metoda)

**ID:** `SYMBOL-f09167e22fd89304` · **Umístění:** `473–474` · **Zmrazený rozsah (historie):** `471–472` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Session`](#symbol-cd70d799e7cdca89)

Asynchronní; vrátí `False`.

<a id="symbol-a2f5922dbbf8106f"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Session.commit` (metoda)

**ID:** `SYMBOL-a2f5922dbbf8106f` · **Umístění:** `476–477` · **Zmrazený rozsah (historie):** `474–475` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Session`](#symbol-cd70d799e7cdca89)

Asynchronní; zapíše `committed` do `seen`.

<a id="symbol-94c884676ea7d494"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Session.rollback` (metoda)

**ID:** `SYMBOL-94c884676ea7d494` · **Umístění:** `479–480` · **Zmrazený rozsah (historie):** `477–478` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Session`](#symbol-cd70d799e7cdca89)

Asynchronní; zapíše `rolled_back` do `seen`.

<a id="symbol-e2b5389ddbe8cecc"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Repo` (vnořená třída)

**ID:** `SYMBOL-e2b5389ddbe8cecc` · **Umístění:** `482–488` · **Zmrazený rozsah (historie):** `480–486` · **Role:** pomocná definice · **Vlastník:** [případ 5.25 `test_e_successful_flush_writes_rows_and_counts_them`](#symbol-bf84036eca31cf3f)

Vnořená třída případu místo `AppErrorLogRepository`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 25) na ř. 493.

<a id="symbol-9e92b6642964e20b"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Repo.__init__` (metoda)

**ID:** `SYMBOL-9e92b6642964e20b` · **Umístění:** `483–484` · **Zmrazený rozsah (historie):** `481–482` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Repo`](#symbol-e2b5389ddbe8cecc)

Vstup: session; nic neukládá.

<a id="symbol-9808650947984a92"></a>
#### `test_e_successful_flush_writes_rows_and_counts_them.Repo.upsert_system_rows` (metoda)

**ID:** `SYMBOL-9808650947984a92` · **Umístění:** `486–488` · **Zmrazený rozsah (historie):** `484–486` · **Role:** pomocná definice · **Vlastník:** [`test_e_successful_flush_writes_rows_and_counts_them.Repo`](#symbol-e2b5389ddbe8cecc)

Asynchronní; vstup řádky. Uloží je do `seen["rows"]` a vrátí jejich počet.

<a id="symbol-3a68818e7cf514ce"></a>
#### `_ConsentRow`

**ID:** `SYMBOL-3a68818e7cf514ce` · **Umístění:** `620–621` · **Zmrazený rozsah (historie):** `618–619` · **Role:** pomocná definice

Podtřída `tuple` bez těla kromě docstringu: řádek (uživatel, stav, id) tak, jak ho vrací dotaz na souhlas. Podle výskytu jména ve zdroji ho žádný z 58 případů modulu ani jiná definice nevolá.

<a id="symbol-356ba08affb0e47c"></a>
#### `_FakeResult`

**ID:** `SYMBOL-356ba08affb0e47c` · **Umístění:** `624–632` · **Zmrazený rozsah (historie):** `622–630` · **Role:** pomocná definice

Náhrada výsledku dotazu nad seznamem řádků. Podle výskytu jména ve zdroji ho žádný z 58 případů modulu nevolá přímo; používá ho helper [`_FlushHarness`](#symbol-6f40c1717d6d2dc7).

<a id="symbol-8e809ed35d466bac"></a>
#### `_FakeResult.__init__` (metoda)

**ID:** `SYMBOL-8e809ed35d466bac` · **Umístění:** `625–626` · **Zmrazený rozsah (historie):** `623–624` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-356ba08affb0e47c)

Vstup: řádky; uloží jejich kopii jako seznam.

<a id="symbol-ee7320402a1b3118"></a>
#### `_FakeResult.all` (metoda)

**ID:** `SYMBOL-ee7320402a1b3118` · **Umístění:** `628–629` · **Zmrazený rozsah (historie):** `626–627` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-356ba08affb0e47c)

Vrátí kopii seznamu řádků.

<a id="symbol-a87e3fef3351229b"></a>
#### `_FakeResult.fetchall` (metoda)

**ID:** `SYMBOL-a87e3fef3351229b` · **Umístění:** `631–632` · **Zmrazený rozsah (historie):** `629–630` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-356ba08affb0e47c)

Vrátí kopii seznamu řádků.

<a id="symbol-6f40c1717d6d2dc7"></a>
#### `_FlushHarness`

**ID:** `SYMBOL-6f40c1717d6d2dc7` · **Umístění:** `635–707` · **Zmrazený rozsah (historie):** `633–705` · **Role:** pomocná definice

Harness flushe: podle docstringu obslouží jednou falešnou session dotaz na souhlas i zápis, zápis jde přes podvržený repozitář. Drží seznamy udělených a odvolaných souhlasů, volitelnou výjimku, počet dotazů na souhlas, zapsané řádky a příznak commitu. Podle výskytu jména ve zdroji ho používá 12 z 58 případů modulu (č. 34, 35, 36, 37, 38, 39, 40, 41, 44, 45, 46, 47).

<a id="symbol-77b56623827a44f0"></a>
#### `_FlushHarness.__init__` (metoda)

**ID:** `SYMBOL-77b56623827a44f0` · **Umístění:** `644–650` · **Zmrazený rozsah (historie):** `642–648` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Vstupy: udělené a odvolané souhlasy (výchozí prázdné) a volitelná výjimka. Nastaví počet dotazů 0, řádky `None` a commit nepravdivý.

<a id="symbol-a4bb7d59f5c7edf7"></a>
#### `_FlushHarness.session` (metoda)

**ID:** `SYMBOL-a4bb7d59f5c7edf7` · **Umístění:** `653–677` · **Zmrazený rozsah (historie):** `651–675` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Vrátí novou instanci vnořené třídy [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57) svázanou s harnessem.

<a id="symbol-bf6d0926b4afce57"></a>
#### `_FlushHarness.session.Session` (vnořená třída)

**ID:** `SYMBOL-bf6d0926b4afce57` · **Umístění:** `656–675` · **Zmrazený rozsah (historie):** `654–673` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session`](#symbol-a4bb7d59f5c7edf7)

Vnořená třída metody: asynchronní session harnessu. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_FlushHarness.session`) na ř. 677.

<a id="symbol-5e85cd4d9b4f0884"></a>
#### `_FlushHarness.session.Session.__aenter__` (metoda)

**ID:** `SYMBOL-5e85cd4d9b4f0884` · **Umístění:** `657–658` · **Zmrazený rozsah (historie):** `655–656` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57)

Asynchronní; vrátí samu sebe (instanci session).

<a id="symbol-c1a5a64987be8687"></a>
#### `_FlushHarness.session.Session.__aexit__` (metoda)

**ID:** `SYMBOL-c1a5a64987be8687` · **Umístění:** `660–661` · **Zmrazený rozsah (historie):** `658–659` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57)

Asynchronní; vrátí `False`.

<a id="symbol-67d8f2297bcf30ad"></a>
#### `_FlushHarness.session.Session.execute` (metoda)

**ID:** `SYMBOL-67d8f2297bcf30ad` · **Umístění:** `663–669` · **Zmrazený rozsah (historie):** `661–667` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57)

Asynchronní; zvýší počet dotazů na souhlas, případně vyhodí nastavenou výjimku, jinak vrátí [`_FakeResult`](#symbol-356ba08affb0e47c) s trojicemi (uživatel, `granted`, uživatel) a (uživatel, `revoked`, uživatel).

<a id="symbol-62028bb5a32eede7"></a>
#### `_FlushHarness.session.Session.commit` (metoda)

**ID:** `SYMBOL-62028bb5a32eede7` · **Umístění:** `671–672` · **Zmrazený rozsah (historie):** `669–670` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57)

Asynchronní; nastaví v harnessu příznak commitu.

<a id="symbol-21e604450767e51e"></a>
#### `_FlushHarness.session.Session.rollback` (metoda)

**ID:** `SYMBOL-21e604450767e51e` · **Umístění:** `674–675` · **Zmrazený rozsah (historie):** `672–673` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.session.Session`](#symbol-bf6d0926b4afce57)

Asynchronní; nic nedělá.

<a id="symbol-852ca1f3275b6af4"></a>
#### `_FlushHarness.repo` (metoda)

**ID:** `SYMBOL-852ca1f3275b6af4` · **Umístění:** `680–691` · **Zmrazený rozsah (historie):** `678–689` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Vrátí vnořenou třídu [`_FlushHarness.repo.Repo`](#symbol-2b745cbaccd3cfd9) (ne instanci) svázanou s harnessem.

<a id="symbol-2b745cbaccd3cfd9"></a>
#### `_FlushHarness.repo.Repo` (vnořená třída)

**ID:** `SYMBOL-2b745cbaccd3cfd9` · **Umístění:** `683–689` · **Zmrazený rozsah (historie):** `681–687` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.repo`](#symbol-852ca1f3275b6af4)

Vnořená třída metody místo `AppErrorLogRepository`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_FlushHarness.repo`) na ř. 691.

<a id="symbol-9dd978ddfc471e4d"></a>
#### `_FlushHarness.repo.Repo.__init__` (metoda)

**ID:** `SYMBOL-9dd978ddfc471e4d` · **Umístění:** `684–685` · **Zmrazený rozsah (historie):** `682–683` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.repo.Repo`](#symbol-2b745cbaccd3cfd9)

Vstup: session; nic neukládá.

<a id="symbol-a09b07483ae5030c"></a>
#### `_FlushHarness.repo.Repo.upsert_system_rows` (metoda)

**ID:** `SYMBOL-a09b07483ae5030c` · **Umístění:** `687–689` · **Zmrazený rozsah (historie):** `685–687` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness.repo.Repo`](#symbol-2b745cbaccd3cfd9)

Asynchronní; uloží řádky do harnessu a vrátí jejich počet.

<a id="symbol-762f1001d4e0ede7"></a>
#### `_FlushHarness.install` (metoda)

**ID:** `SYMBOL-762f1001d4e0ede7` · **Umístění:** `693–699` · **Zmrazený rozsah (historie):** `691–697` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Vstup: `monkeypatch`. Nahradí `database.AsyncSessionLocal` lambdou vracející novou session harnessu a `AppErrorLogRepository` v `repositories.app_error_log_repo` třídou z `repo()`; vrátí harness.

<a id="symbol-38241c945f8901ba"></a>
#### `_FlushHarness.flush` (metoda)

**ID:** `SYMBOL-38241c945f8901ba` · **Umístění:** `701–702` · **Zmrazený rozsah (historie):** `699–700` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Spustí [`flush_once`](../backend/serverovy-sber-chyb.md#symbol-cef5dd7282be6a49) přes `asyncio.run` a vrátí jeho výsledek.

<a id="symbol-3e2985507b76851b"></a>
#### `_FlushHarness.user_ids` (metoda)

**ID:** `SYMBOL-3e2985507b76851b` · **Umístění:** `704–707` · **Zmrazený rozsah (historie):** `702–705` · **Role:** pomocná definice · **Vlastník:** [`_FlushHarness`](#symbol-6f40c1717d6d2dc7)

Vrátí seřazená `user_id` zapsaných řádků (prázdný seznam, když se nic nezapsalo); `None` řadí na konec.

<a id="symbol-0db6a828ce90a63a"></a>
#### `test_h_revoke_path_does_both_steps.Repo` (vnořená třída)

**ID:** `SYMBOL-0db6a828ce90a63a` · **Umístění:** `944–954` · **Zmrazený rozsah (historie):** `942–952` · **Role:** pomocná definice · **Vlastník:** [případ 5.50 `test_h_revoke_path_does_both_steps`](#symbol-96fe68bed0e3f32b)

Vnořená třída případu místo `AppErrorLogRepository` v `services.diagnostics_purge`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 50) na ř. 963.

<a id="symbol-1ebd8745bc85f562"></a>
#### `test_h_revoke_path_does_both_steps.Repo.__init__` (metoda)

**ID:** `SYMBOL-1ebd8745bc85f562` · **Umístění:** `945–946` · **Zmrazený rozsah (historie):** `943–944` · **Role:** pomocná definice · **Vlastník:** [`test_h_revoke_path_does_both_steps.Repo`](#symbol-0db6a828ce90a63a)

Vstup: session; nic neukládá.

<a id="symbol-b794f0909b9609db"></a>
#### `test_h_revoke_path_does_both_steps.Repo.delete_for_user` (metoda)

**ID:** `SYMBOL-b794f0909b9609db` · **Umístění:** `948–950` · **Zmrazený rozsah (historie):** `946–948` · **Role:** pomocná definice · **Vlastník:** [`test_h_revoke_path_does_both_steps.Repo`](#symbol-0db6a828ce90a63a)

Asynchronní; zaznamená mazání pro uživatele a vrátí 2.

<a id="symbol-45b90ae6ee34eb1d"></a>
#### `test_h_revoke_path_does_both_steps.Repo.unlink_server_rows_for_user` (metoda)

**ID:** `SYMBOL-45b90ae6ee34eb1d` · **Umístění:** `952–954` · **Zmrazený rozsah (historie):** `950–952` · **Role:** pomocná definice · **Vlastník:** [`test_h_revoke_path_does_both_steps.Repo`](#symbol-0db6a828ce90a63a)

Asynchronní; zaznamená odpojení pro uživatele a vrátí 3.

<a id="symbol-52ba0c33331f81c3"></a>
#### `test_h_revoke_path_does_both_steps.Audit` (vnořená třída)

**ID:** `SYMBOL-52ba0c33331f81c3` · **Umístění:** `956–961` · **Zmrazený rozsah (historie):** `954–959` · **Role:** pomocná definice · **Vlastník:** [případ 5.50 `test_h_revoke_path_does_both_steps`](#symbol-96fe68bed0e3f32b)

Vnořená třída případu místo `AuditService`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 50) na ř. 964.

<a id="symbol-2bbd17e3649e7412"></a>
#### `test_h_revoke_path_does_both_steps.Audit.__init__` (metoda)

**ID:** `SYMBOL-2bbd17e3649e7412` · **Umístění:** `957–958` · **Zmrazený rozsah (historie):** `955–956` · **Role:** pomocná definice · **Vlastník:** [`test_h_revoke_path_does_both_steps.Audit`](#symbol-52ba0c33331f81c3)

Vstup: session; nic neukládá.

<a id="symbol-62d615111d089425"></a>
#### `test_h_revoke_path_does_both_steps.Audit.log` (metoda)

**ID:** `SYMBOL-62d615111d089425` · **Umístění:** `960–961` · **Zmrazený rozsah (historie):** `958–959` · **Role:** pomocná definice · **Vlastník:** [`test_h_revoke_path_does_both_steps.Audit`](#symbol-52ba0c33331f81c3)

Asynchronní; zaznamená hodnotu klíčového argumentu `new_value`.

<a id="symbol-3aaaa3bb3773b7e9"></a>
#### `_RecordingDb`

**ID:** `SYMBOL-3aaaa3bb3773b7e9` · **Umístění:** `1013–1036` · **Zmrazený rozsah (historie):** `1011–1034` · **Role:** pomocná definice

Podle docstringu minimální session, která si pamatuje vykonané statementy. Podle výskytu jména ve zdroji ho používají 3 z 58 případů modulu (č. 48, 49, 50).

<a id="symbol-aafd7ebcc4432d32"></a>
#### `_RecordingDb.__init__` (metoda)

**ID:** `SYMBOL-aafd7ebcc4432d32` · **Umístění:** `1016–1019` · **Zmrazený rozsah (historie):** `1014–1017` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9)

Vstup: `rowcount` (výchozí 0). Založí prázdný seznam statementů a počítadlo vnořených transakcí 0.

<a id="symbol-6b4dc0d6d9dace7b"></a>
#### `_RecordingDb.begin_nested` (metoda)

**ID:** `SYMBOL-6b4dc0d6d9dace7b` · **Umístění:** `1021–1032` · **Zmrazený rozsah (historie):** `1019–1030` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9)

Vrátí instanci vnořené třídy [`_RecordingDb.begin_nested.Nested`](#symbol-799a822b7cfc76e5).

<a id="symbol-799a822b7cfc76e5"></a>
#### `_RecordingDb.begin_nested.Nested` (vnořená třída)

**ID:** `SYMBOL-799a822b7cfc76e5` · **Umístění:** `1024–1030` · **Zmrazený rozsah (historie):** `1022–1028` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb.begin_nested`](#symbol-6b4dc0d6d9dace7b)

Vnořená třída metody: asynchronní kontextový správce vnořené transakce. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_RecordingDb.begin_nested`) na ř. 1032.

<a id="symbol-ddde6e0b0ebaf5f2"></a>
#### `_RecordingDb.begin_nested.Nested.__aenter__` (metoda)

**ID:** `SYMBOL-ddde6e0b0ebaf5f2` · **Umístění:** `1025–1027` · **Zmrazený rozsah (historie):** `1023–1025` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb.begin_nested.Nested`](#symbol-799a822b7cfc76e5)

Asynchronní; zvýší počítadlo vnořených transakcí a vrátí sám sebe.

<a id="symbol-a3f7d9cbadbaaca8"></a>
#### `_RecordingDb.begin_nested.Nested.__aexit__` (metoda)

**ID:** `SYMBOL-a3f7d9cbadbaaca8` · **Umístění:** `1029–1030` · **Zmrazený rozsah (historie):** `1027–1028` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb.begin_nested.Nested`](#symbol-799a822b7cfc76e5)

Asynchronní; vrátí `False`.

<a id="symbol-00c6186aaef9ffff"></a>
#### `_RecordingDb.execute` (metoda)

**ID:** `SYMBOL-00c6186aaef9ffff` · **Umístění:** `1034–1036` · **Zmrazený rozsah (historie):** `1032–1034` · **Role:** pomocná definice · **Vlastník:** [`_RecordingDb`](#symbol-3aaaa3bb3773b7e9)

Asynchronní; uloží statement a vrátí `SimpleNamespace` s nastaveným `rowcount`.

<a id="symbol-42b20ea1d4f1234c"></a>
#### `_sql`

**ID:** `SYMBOL-42b20ea1d4f1234c` · **Umístění:** `1039–1050` · **Zmrazený rozsah (historie):** `1037–1048` · **Role:** pomocná definice

Vstup: statement SQLAlchemy. Přeloží ho pro dialekt PostgreSQL s doslovnými hodnotami (`literal_binds`) a sloučí bílé znaky do jedné mezery. Podle výskytu jména ve zdroji ho používají 2 z 58 případů modulu (č. 48, 49).

## Modul 6: `test_services.py`

**Zdroj:** `backend/tests/test_services.py`

Starší modul jednotkových testů vrstvy služeb: [`MealCategoryService`](../backend/katalog-sluzby.md#symbol-232626ac9991167a), [`MealEventService`](../backend/udalosti-jidel-sluzba.md#symbol-e1c09dec62f1be41) a `AuditService` (přijatá reference auditní služby zatím není). Docstring uvádí, že všechny případy používají fixture `db` s izolací přes savepoint. Případy volají metody služeb přímo nad testovací databází, bez HTTP. Vlastní pomocné definice modul nemá. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`test_category`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-11a619401b8e5a01) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nesou dekorátor `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-3fbeaa2363b9d703"></a>
#### 1. Založení kategorie s čistým jménem

**ID:** `SYMBOL-3fbeaa2363b9d703` · **Funkce:** `25–33` · **Dekorátor:** ř. 24 · **Původní název:** `test_category_service_create_success`

**Příprava:** Metoda [`MealCategoryService.create`](../backend/katalog-sluzby.md#symbol-15cfee5658062af0) s `MealCategoryCreate` (jméno „Snídaně“, barva, pořadí 1) pro uživatele z fixture `test_user`.

**Požadovaný assert contract:** Vrácená kategorie má `id`, jméno „Snídaně“ a `user_id` uživatele.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-7829f210f7a9348f"></a>
#### 2. Značky XSS se ze jména odstraní

**ID:** `SYMBOL-7829f210f7a9348f` · **Funkce:** `37–44` · **Dekorátor:** ř. 36 · **Původní název:** `test_category_service_create_xss_stripped`

**Příprava:** Metoda [`MealCategoryService.create`](../backend/katalog-sluzby.md#symbol-15cfee5658062af0) se jménem obsahujícím značku `script` a slovo „Oběd“.

**Požadovaný assert contract:** Jméno uložené kategorie neobsahuje otevírací značku `script` a obsahuje „Oběd“.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Docstring jmenuje `sanitize_text` (bleach); případ ověřuje jen výsledek, ne použitou funkci, a zbytek textu značky nekontroluje. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-86a3391e5df819e6"></a>
#### 3. Duplicitní jméno kategorie skončí 409

**ID:** `SYMBOL-86a3391e5df819e6` · **Funkce:** `48–58` · **Dekorátor:** ř. 47 · **Původní název:** `test_category_service_create_duplicate_raises_409`

**Příprava:** Metoda [`MealCategoryService.create`](../backend/katalog-sluzby.md#symbol-15cfee5658062af0) se stejným jménem, jaké má kategorie z fixture `test_category`.

**Požadovaný assert contract:** Vyhodí `HTTPException` se stavem 409.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Docstring mluví o normalizovaném jménu; případ zkouší jen shodné jméno. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-1261a6cbc581168f"></a>
#### 4. Smazaná kategorie zmizí ze seznamu aktivních

**ID:** `SYMBOL-1261a6cbc581168f` · **Funkce:** `62–73` · **Dekorátor:** ř. 61 · **Původní název:** `test_category_service_soft_delete`

**Příprava:** Založí kategorii „Mazaná Kategorie“, smaže ji `delete` a přečte [`MealCategoryService.list_active`](../backend/katalog-sluzby.md#symbol-168c25a89affc2a6).

**Požadovaný assert contract:** ID smazané kategorie v seznamu aktivních není.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Docstring uvádí nastavení `is_active=False`; hodnotu příznaku případ nečte. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-abf6c3c30ae74a05"></a>
#### 5. Přejmenování kategorie

**ID:** `SYMBOL-abf6c3c30ae74a05` · **Funkce:** `77–83` · **Dekorátor:** ř. 76 · **Původní název:** `test_category_service_update_name`

**Příprava:** `update` kategorie z fixture `test_category` s novým jménem „Přejmenovaná Kategorie“.

**Požadovaný assert contract:** Vrácená kategorie má nové jméno.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Opětovné načtení z databáze se nedělá. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-b464e595955d5cdc"></a>
#### 6. Neexistující kategorie vrátí 404

**ID:** `SYMBOL-b464e595955d5cdc` · **Funkce:** `87–94` · **Dekorátor:** ř. 86 · **Původní název:** `test_category_service_get_or_404_missing`

**Příprava:** Metoda [`MealCategoryService.get_or_404`](../backend/katalog-sluzby.md#symbol-a493643ad70b78d4) s ID 999999.

**Požadovaný assert contract:** Vyhodí `HTTPException` se stavem 404.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-b55f2a55ed4b0910"></a>
#### 7. Událost jídla převezme jméno z jídla

**ID:** `SYMBOL-b55f2a55ed4b0910` · **Funkce:** `100–117` · **Dekorátor:** ř. 99 · **Původní název:** `test_meal_event_service_create_resolves_name_snapshot`

**Příprava:** Metoda [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) s jídlem z fixture `test_meal`, porcí 1,5 `porce`, časem 5 min zpět a náhodným idempotenčním klíčem.

**Požadovaný assert contract:** `meal_name_snapshot` události se rovná jménu jídla a `user_id` uživateli.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-e6d448ca2ac09c87"></a>
#### 8. Událost bez jídla použije zadané jméno

**ID:** `SYMBOL-e6d448ca2ac09c87` · **Funkce:** `121–136` · **Dekorátor:** ř. 120 · **Původní název:** `test_meal_event_service_create_with_name_override`

**Příprava:** Metoda [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) bez `meal_id` s `meal_name_override` „Domácí Polévka“, porcí 2,0 `šálek`.

**Požadovaný assert contract:** `meal_name_snapshot` obsahuje „Domácí Polévka“.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Kontroluje obsažení textu, ne přesnou shodu. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-191fe06d618661f3"></a>
#### 9. Stejný idempotenční klíč nevytvoří duplicitu

**ID:** `SYMBOL-191fe06d618661f3` · **Funkce:** `140–157` · **Dekorátor:** ř. 139 · **Původní název:** `test_meal_event_service_idempotency`

**Příprava:** Dvakrát [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) se stejnými daty a stejným klíčem.

**Požadovaný assert contract:** Obě volání vrátí událost se stejným `id`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Počet řádků v databázi se nečte. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-0fc8155aad83d1ae"></a>
#### 10. Smazaná událost se přes `get_or_404` nenajde

**ID:** `SYMBOL-0fc8155aad83d1ae` · **Funkce:** `161–181` · **Dekorátor:** ř. 160 · **Původní název:** `test_meal_event_service_soft_delete`

**Příprava:** Založí událost, smaže ji `delete` a zavolá [`MealEventService.get_or_404`](../backend/udalosti-jidel-sluzba.md#symbol-82f742a3d39c298e).

**Požadovaný assert contract:** Vyhodí `HTTPException` se stavem 404.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Docstring uvádí nastavení `deleted_at`; hodnotu případ nečte. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-98bbe1dc26a7a8ba"></a>
#### 11. Auditní záznam se uloží

**ID:** `SYMBOL-98bbe1dc26a7a8ba` · **Funkce:** `187–210` · **Dekorátor:** ř. 186 · **Původní název:** `test_audit_service_log_creates_record`

**Příprava:** `AuditService.log` s akcí `meal_event.created`, uživatelem, typem `meal_event`, ID 42 a novou hodnotou se jménem jídla; `flush` a dotaz na `AuditLog`.

**Požadovaný assert contract:** Záznam existuje, `entity_type` je `meal_event` a `new_value["meal_name"]` je „Pizza“.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

<a id="symbol-ac3a015484e6aced"></a>
#### 12. Auditní záznam bez uživatele

**ID:** `SYMBOL-ac3a015484e6aced` · **Funkce:** `214–232` · **Dekorátor:** ř. 213 · **Původní název:** `test_audit_service_log_no_user`

**Příprava:** `AuditService.log` s akcí `auth.login_failed`, `user_id` `None` a syntetickou IP adresou (neopisuje se); `flush` a dotaz podle akce a IP.

**Požadovaný assert contract:** Záznam existuje a `user_id` je `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); HTTP vrstva se nezkouší. Vazba: bez CALC karty (případ kontroluje uložení, vyhledání nebo mazání v službě, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-services"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_services.py` · **Umístění:** `1–232` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Anglický docstring jmenuje tři testované služby a fixture `db`. Importuje `uuid`, `datetime`, `pytest`, `HTTPException`, `select`, `AsyncSession`, modely `AuditLog` a `MealCategory`, schémata kategorií a událostí jídel a tři služby. Bez `pytestmark`.

## Modul 7: `test_seznam_vydanych_odkazu_2026_09_19.py`

**Zdroj:** `backend/tests/test_seznam_vydanych_odkazu_2026_09_19.py`

Modul podle docstringu hlídá seznam vydaných odkazů `GET /api/v1/export/tokens` (19. 9. 2026): `id` v odpovědi na vytvoření odkazu, stav počítaný serverem, přednost zneplatnění před vypršením, žádný token ani URL v seznamu a vracení i mrtvých odkazů. Docstring výslovně uvádí, že se testuje čistá logika a tvar modelu, ne HTTP; endpoint [`list_report_tokens`](../backend/report-export-tokeny-csv.md#symbol-e683ede5c856e01c) se čte jen jako text přes `inspect.getsource`. Rozhodování o stavu je zkopírované do helperu [`_stav`](#symbol-d7725862976ba632) nad napodobeninou tokenu [`_Token`](#symbol-a2d67176a7f5b7ee); shodu kopie s produkcí hlídá jen textová kontrola pořadí v případu 10. Pevný čas `_NYNI` (19. 9. 2026 12:00 UTC) nemá vlastní identitu. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-4e434fc86289bbb7"></a>
#### 1. Odpověď na vytvoření odkazu nese `id`

**ID:** `SYMBOL-4e434fc86289bbb7` · **Funkce:** `78–86` · **Původní název:** `test_generate_vraci_id_jinak_nejde_zneplatnit`

**Příprava:** Čte `model_fields` modelu [`GenerateReportResponse`](../backend/report-export-tokeny-csv.md#symbol-fd0983b74d2b65e4).

**Požadovaný assert contract:** Mezi poli je `id`.

**Meze:** Kontroluje deklaraci modelu, ne hodnotu v odpovědi. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-dc796bdedacb4286"></a>
#### 2. Endpointy seznamu a zneplatnění jsou v routeru

**ID:** `SYMBOL-dc796bdedacb4286` · **Funkce:** `89–105` · **Původní název:** `test_endpoint_je_zaregistrovany`

**Příprava:** Projde `router.routes` z `routers.export_report` a sestaví dvojice cesta a seřazené metody.

**Požadovaný assert contract:** Je mezi nimi (`/export/tokens`, (`GET`,)) a některá cesta `/export/tokens/{token_id}/revoke` má metodu `POST`.

**Meze:** Komentář upozorňuje, že cesty už nesou prefix `/export`. Volání endpointů ani závislost `get_current_user` se nezkouší. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-c3dbf08fdd6a032f"></a>
#### 3. Seznam nenese token ani URL

**ID:** `SYMBOL-c3dbf08fdd6a032f` · **Funkce:** `112–128` · **Původní název:** `test_odpoved_neobsahuje_token_ani_url`

**Příprava:** Čte `model_fields` modelu [`VydanyOdkaz`](../backend/report-export-tokeny-csv.md#symbol-c69b93dbafc4b357).

**Požadovaný assert contract:** Pole `token`, `token_hash`, `url`, `report_url` ani `pdf_url` mezi nimi nejsou.

**Meze:** Docstring odkazuje na záměr migrace 0053 (v DB jen otisk SHA-256); to případ neověřuje. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-d60e6ceeaa6f0820"></a>
#### 4. Seznam nese jen povolená pole

**ID:** `SYMBOL-d60e6ceeaa6f0820` · **Funkce:** `131–143` · **Původní název:** `test_seznam_nenese_zdravotni_data`

**Příprava:** Čte `model_fields` modelu [`VydanyOdkaz`](../backend/report-export-tokeny-csv.md#symbol-c69b93dbafc4b357) a porovná je s povolenou množinou.

**Požadovaný assert contract:** Žádné pole mimo `id`, `period_days`, `created_at`, `expires_at`, `revoked_at`, `access_count`, `last_accessed_at`, `excluded_sources` a `stav` neexistuje.

**Meze:** Kontroluje jen jména polí, ne obsah odpovědi. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-0af5c0d0c6c44524"></a>
#### 5. Živý odkaz je aktivní

**ID:** `SYMBOL-0af5c0d0c6c44524` · **Funkce:** `150–151` · **Původní název:** `test_zivy_odkaz_je_aktivni`

**Příprava:** [`_Token`](#symbol-a2d67176a7f5b7ee) s výchozími hodnotami (vyprší za 24 h, nezneplatněný).

**Požadovaný assert contract:** Helper [`_stav`](#symbol-d7725862976ba632) vrátí `aktivni`.

**Meze:** Měří kopii logiky v testu, ne funkci endpointu; shodu s produkcí dokládá jen případ 10 textově. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-3d08653f2fd71da5"></a>
#### 6. Prošlý odkaz vypršel

**ID:** `SYMBOL-3d08653f2fd71da5` · **Funkce:** `154–155` · **Původní název:** `test_prosly_odkaz_je_vyprsel`

**Příprava:** [`_Token`](#symbol-a2d67176a7f5b7ee) s vypršením 1 h před `_NYNI`.

**Požadovaný assert contract:** Helper [`_stav`](#symbol-d7725862976ba632) vrátí `vyprsel`.

**Meze:** Měří kopii logiky v testu, ne funkci endpointu; shodu s produkcí dokládá jen případ 10 textově. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-198b4763153afc7c"></a>
#### 7. Přesně v okamžiku vypršení už odkaz vypršel

**ID:** `SYMBOL-198b4763153afc7c` · **Funkce:** `158–163` · **Původní název:** `test_hranice_vyprseni_je_uzavrena`

**Příprava:** [`_Token`](#symbol-a2d67176a7f5b7ee) s vypršením přesně v `_NYNI`.

**Požadovaný assert contract:** Helper [`_stav`](#symbol-d7725862976ba632) vrátí `vyprsel`.

**Meze:** Měří kopii logiky v testu, ne funkci endpointu; shodu s produkcí dokládá jen případ 10 textově. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-22bbab1b78e57d81"></a>
#### 8. Zneplatněný a zároveň prošlý odkaz je zneplatněný

**ID:** `SYMBOL-22bbab1b78e57d81` · **Funkce:** `166–181` · **Původní název:** `test_zneplatneny_a_zaroven_prosly_je_ZNEPLATNEN`

**Příprava:** [`_Token`](#symbol-a2d67176a7f5b7ee) s vypršením 5 h a zneplatněním 6 h před `_NYNI`.

**Požadovaný assert contract:** Helper [`_stav`](#symbol-d7725862976ba632) vrátí `zneplatnen`.

**Meze:** Měří kopii logiky v testu, ne funkci endpointu; shodu s produkcí dokládá jen případ 10 textově. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-3bfa390ac14fb68e"></a>
#### 9. Datum bez zóny se bere jako UTC

**ID:** `SYMBOL-3bfa390ac14fb68e` · **Funkce:** `184–188` · **Původní název:** `test_naivni_datum_se_bere_jako_UTC_a_nespadne`

**Příprava:** [`_Token`](#symbol-a2d67176a7f5b7ee) s vypršením 2 h po `_NYNI` bez `tzinfo`.

**Požadovaný assert contract:** Helper [`_stav`](#symbol-d7725862976ba632) vrátí `aktivni` a nevyhodí `TypeError`.

**Meze:** Měří kopii logiky v testu, ne funkci endpointu; shodu s produkcí dokládá jen případ 10 textově. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-693e7caaf4762a09"></a>
#### 10. Kód endpointu má stejné pořadí podmínek

**ID:** `SYMBOL-693e7caaf4762a09` · **Funkce:** `191–212` · **Původní název:** `test_kod_endpointu_ma_stejne_poradi`

**Příprava:** Přečte zdroj [`list_report_tokens`](../backend/report-export-tokeny-csv.md#symbol-e683ede5c856e01c) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `revoked_at is not None` i `vyprsi <= now` a první se vyskytuje dřív.

**Meze:** Měří pořadí řetězců v textu, ne větvení za běhu; jiný zápis týchž podmínek by kontrolu obešel. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-3ab5b8b10b6956a7"></a>
#### 11. Nula otevření je výsledek

**ID:** `SYMBOL-3ab5b8b10b6956a7` · **Funkce:** `219–231` · **Původní název:** `test_nula_otevreni_je_vysledek_ne_neznalost`

**Příprava:** Čte pole `access_count` modelu [`VydanyOdkaz`](../backend/report-export-tokeny-csv.md#symbol-c69b93dbafc4b357).

**Požadovaný assert contract:** Anotace pole je přesně `int`.

**Meze:** Převod `None` z databáze na 0, o kterém mluví docstring, případ nezkouší. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-947144b0a3eb81ed"></a>
#### 12. `revoked_at` smí být `None`

**ID:** `SYMBOL-947144b0a3eb81ed` · **Funkce:** `234–238` · **Původní název:** `test_revoked_at_smi_byt_None_protoze_to_je_ODPOVED`

**Příprava:** Čte pole `revoked_at` modelu [`VydanyOdkaz`](../backend/report-export-tokeny-csv.md#symbol-c69b93dbafc4b357).

**Požadovaný assert contract:** Výchozí hodnota pole je `None`.

**Meze:** Jen deklarace modelu. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-e8fe362b1bb72e78"></a>
#### 13. Endpoint nefiltruje mrtvé odkazy

**ID:** `SYMBOL-e8fe362b1bb72e78` · **Funkce:** `245–261` · **Původní název:** `test_endpoint_nefiltruje_mrtve_odkazy`

**Příprava:** Přečte zdroj [`list_report_tokens`](../backend/report-export-tokeny-csv.md#symbol-e683ede5c856e01c).

**Požadovaný assert contract:** Text neobsahuje `revoked_at.is_(None)`, `expires_at > now` ani `expires_at >= now`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Jiný zápis filtru by kontrola nezachytila. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-bc95ef5015320258"></a>
#### 14. Seznam má omezený počet řádků

**ID:** `SYMBOL-bc95ef5015320258` · **Funkce:** `264–272` · **Původní název:** `test_seznam_je_omezeny_aby_neshodil_telefon`

**Příprava:** Přečte zdroj [`list_report_tokens`](../backend/report-export-tokeny-csv.md#symbol-e683ede5c856e01c).

**Požadovaný assert contract:** Text obsahuje `.limit(`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Hodnotu limitu případ nečte. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-c977caaf91742d5b"></a>
#### 15. Seznam obsahuje jen vlastní odkazy

**ID:** `SYMBOL-c977caaf91742d5b` · **Funkce:** `275–285` · **Původní název:** `test_seznam_je_jen_muj`

**Příprava:** Přečte zdroj [`list_report_tokens`](../backend/report-export-tokeny-csv.md#symbol-e683ede5c856e01c).

**Požadovaný assert contract:** Text obsahuje `ReportToken.user_id == current_user.id`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

<a id="symbol-914dad03f9326825"></a>
#### 16. Tři stavy jsou platné hodnoty modelu

**ID:** `SYMBOL-914dad03f9326825` · **Funkce:** `289–300` · **Dekorátor:** ř. 288 · **Původní název:** `test_vsechny_tri_stavy_jsou_platne_hodnoty`

**Příprava:** Parametrizace `stav` s hodnotami `aktivni`, `vyprsel` a `zneplatnen`; sestaví [`VydanyOdkaz`](../backend/report-export-tokeny-csv.md#symbol-c69b93dbafc4b357) s `id`, `period_days`, časem vytvoření a vypršení a daným stavem.

**Požadovaný assert contract:** `stav` instance se rovná zadanému a `excluded_sources` je ve výchozím stavu prázdný seznam.

**Meze:** Že model jiné hodnoty stavu odmítne, případ nezkouší. Vazba: bez CALC karty (případ kontroluje stav, tvar nebo dotaz seznamu vydaných odkazů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-seznam-vydanych-odkazu-2026-09-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_seznam_vydanych_odkazu_2026_09_19.py` · **Umístění:** `1–300` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje vznik souboru (slib zneplatnění bez seznamu a bez volání `revoke` v aplikaci) a vyjmenovává pět hlídaných pravidel. Importuje `datetime`, `timedelta`, `timezone` a `pytest`; konstanta `_NYNI` je mimo inventář identit. Bez `pytestmark`.

<a id="symbol-a2d67176a7f5b7ee"></a>
#### `_Token`

**ID:** `SYMBOL-a2d67176a7f5b7ee` · **Umístění:** `42–55` · **Role:** pomocná definice

Podle docstringu minimální napodobenina [`ReportToken`](../backend/modely.md#symbol-33a288f23ecf0a69). Podle výskytu jména ve zdroji ho používá 5 ze 16 případů modulu (č. 5, 6, 7, 8, 9).

<a id="symbol-1b6d0e08781322b3"></a>
#### `_Token.__init__` (metoda)

**ID:** `SYMBOL-1b6d0e08781322b3` · **Umístění:** `45–55` · **Role:** pomocná definice · **Vlastník:** [`_Token`](#symbol-a2d67176a7f5b7ee)

Jen klíčové vstupy: `id` (výchozí 1), `period_days` (14), vypršení (výchozí `_NYNI` plus 24 h), zneplatnění, počet otevření (0), poslední otevření, vyloučené zdroje a čas vytvoření (výchozí `_NYNI` minus 1 h); uloží je do stejnojmenných atributů.

<a id="symbol-d7725862976ba632"></a>
#### `_stav`

**ID:** `SYMBOL-d7725862976ba632` · **Umístění:** `58–71` · **Role:** pomocná definice

Vstupy: token a `now` (výchozí `_NYNI`). Doplní vypršení bez zóny na UTC; když je `revoked_at` vyplněné, vrátí `zneplatnen`, když vypršení není po `now`, vrátí `vyprsel`, jinak `aktivni`. Docstring ji označuje za kopii rozhodovací logiky endpointu hlídanou případem 10. Podle výskytu jména ve zdroji ho používá 5 ze 16 případů modulu (č. 5, 6, 7, 8, 9).

## Modul 8: `test_skutecne_podano_2026_09_25.py`

**Zdroj:** `backend/tests/test_skutecne_podano_2026_09_25.py`

Modul podle docstringu hlídá rozhodnutí M18 „skutečně podáno“ (sloupec `bolus_suggestions.observed_dose`, migrace 0089): druhé a další potvrzení už přijatého návrhu bez revalidačních polí (`current_cgm`, `current_cgm_timestamp`, `current_iob`) je pozorování skutečné dávky, které se zapíše do `observed_dose`, pokud je prázdné; platí první zápis; přijatý plán `actual_dose` ani `override_amount` se nemění. Případy volají [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) nad testovací databází, endpoint `POST /api/v1/bolus-calculator/confirm` přes HTTP klienta a reportový souhrn [`_bolus_observed_summary`](../backend/report-cas-a-podane-davky.md#symbol-b2652f035351dad6). Přijatý návrh zakládá [`_prijaty_navrh`](#symbol-abf83b30f21bebc7), řádek znovu načítá [`_radek`](#symbol-a5aae99dad09f549), vstup souhrnu skládá [`_bs`](#symbol-443e7ba48fa5ecfc) a modul migrace načítá [`_migrace`](#symbol-5f821f00696b2672). Výpočet návrhu dávky tato stránka nehodnotí; čísla 6, 8 a 9 U jsou syntetická vstupní data. Docstring uvádí spuštění nad skutečnou PostgreSQL přes `scripts/dev-sandbox-postgres.sh` (nečteno). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Případy souhrnu reportu a první případ migrace jsou synchronní.

### Dohledatelné test cases

<a id="symbol-b0899ada05bee83d"></a>
#### 1. Přijato 6, podáno 8: obě čísla zůstanou

**ID:** `SYMBOL-b0899ada05bee83d` · **Funkce:** `70–83` · **Původní název:** `test_prijato_6_podano_8_obe_cisla_zustanou`

**Příprava:** Návrh přijatý přes [`_prijaty_navrh`](#symbol-abf83b30f21bebc7) (návrh i přijetí 6 U); druhé [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) se 8 U bez revalidačních polí; řádek přes [`_radek`](#symbol-a5aae99dad09f549).

**Požadovaný assert contract:** Odpověď má stav `confirmed` a `idempotent_replay` `True`; řádek má `actual_dose` 6,0 U, `override_amount` 0,0 U a `observed_dose` 8,0 U; odpověď nese `observed_dose` 8,0 U a `observed_recorded` `True`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-71656bab4e6f4786"></a>
#### 2. Opakované pozorování 8 U je jeden zápis

**ID:** `SYMBOL-71656bab4e6f4786` · **Funkce:** `86–94` · **Původní název:** `test_opakovane_pozorovani_8_je_jeden_zapis`

**Příprava:** Přijatý návrh; dvakrát pozorování 8 U.

**Požadovaný assert contract:** Druhá odpověď má `observed_recorded` `False` a `observed_dose` 8,0 U; řádek má (`actual_dose`, `observed_dose`) = (6,0 U, 8,0 U).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-579f12cedd7dc9fa"></a>
#### 3. Jiné pozdější pozorování nepřepíše první

**ID:** `SYMBOL-579f12cedd7dc9fa` · **Funkce:** `97–104` · **Původní název:** `test_jine_pozdejsi_pozorovani_neprepise_prvni`

**Příprava:** Přijatý návrh; pozorování 8 U a potom 9 U.

**Požadovaný assert contract:** Druhá odpověď má `observed_recorded` `False`; řádek zůstane (6,0 U, 8,0 U).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Zalogování konfliktu, o kterém mluví docstring modulu, se nekontroluje. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-76de87edc418cbeb"></a>
#### 4. Podáno přesně podle plánu se také zapíše

**ID:** `SYMBOL-76de87edc418cbeb` · **Funkce:** `107–112` · **Původní název:** `test_podano_presne_podle_planu_se_taky_zapise`

**Příprava:** Přijatý návrh; pozorování 6 U.

**Požadovaný assert contract:** Řádek má (`actual_dose`, `observed_dose`) = (6,0 U, 6,0 U).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Odpověď služby se nekontroluje. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-b6fbbb7d22b80f43"></a>
#### 5. Opakované přijetí s revalidací nic nezapíše

**ID:** `SYMBOL-b6fbbb7d22b80f43` · **Funkce:** `115–125` · **Původní název:** `test_opakovane_prijeti_s_revalidaci_zustava_ciste_no_op`

**Příprava:** Přijatý návrh; další [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) se 7 U a se všemi třemi revalidačními poli.

**Požadovaný assert contract:** Odpověď má `idempotent_replay` `True`; řádek má (6,0 U, `None`).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-e6c9059d2ebfc76c"></a>
#### 6. Pozorování bez přijetí se nezapíše

**ID:** `SYMBOL-e6c9059d2ebfc76c` · **Funkce:** `128–140` · **Původní název:** `test_pozorovani_bez_prijeti_se_nezapise`

**Příprava:** Nový řádek [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) bez `actual_dose`; [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) s 8 U bez revalidačních polí.

**Požadovaný assert contract:** Odpověď má stav `revalidation_required`; řádek má (`None`, `None`).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Docstring mluví o stavu 409; případ kontroluje jen stav v odpovědi služby, ne HTTP kód. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-d0b57d0a078f7883"></a>
#### 7. Cizí návrh nejde pozorovat

**ID:** `SYMBOL-d0b57d0a078f7883` · **Funkce:** `143–147` · **Původní název:** `test_cizi_navrh_nejde_pozorovat`

**Příprava:** Přijatý návrh uživatele z fixture; pozorování 8 U s ID uživatele zvýšeným o 999.

**Požadovaný assert contract:** Odpověď má stav `not_found` a `observed_dose` řádku zůstane `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu); mobil se nespouští. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-a2987dc602094a95"></a>
#### 8. Endpoint přijme pozorování v podobě, jakou posílá mobil

**ID:** `SYMBOL-a2987dc602094a95` · **Funkce:** `150–162` · **Původní název:** `test_endpoint_prijme_pozorovani_jak_ho_dnes_posila_mobil`

**Příprava:** Přijatý návrh; `POST /api/v1/bolus-calculator/confirm` s tělem jen `suggestion_id` a `actual_dose` 8,0 a s hlavičkami z fixture `auth_headers`.

**Požadovaný assert contract:** Stav 200, odpověď nese `observed_dose` 8,0 U a řádek má (6,0 U, 8,0 U).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá routu přes HTTP klienta testu; že tělo odpovídá mobilnímu `pen_scan_helper.dart`, tvrdí jen docstring. Vazba: [CALC-POTVRZENI](../../technika/bolus-potvrzeni-korekce.md).

<a id="symbol-9f9173a2c9db98c4"></a>
#### 9. Report: přijato 6, podáno 8 (+2 U)

**ID:** `SYMBOL-9f9173a2c9db98c4` · **Funkce:** `175–182` · **Původní název:** `test_report_prijato_6_podano_8_plus_2`

**Příprava:** Funkce [`_bolus_observed_summary`](../backend/report-cas-a-podane-davky.md#symbol-b2652f035351dad6) s jedním návrhem [`_bs`](#symbol-443e7ba48fa5ecfc) (navrženo 6, přijato 6, podáno 8) a jazykem `cs`.

**Požadovaný assert contract:** `observed_count` 1, `observed_differs_count` 1, `avg_observed_delta` 2,0 U, text první položky „přijato 6 U, podáno 8 U (+2 U)“ a `delta` 2,0 U.

**Meze:** Volá jen funkci souhrnu; celé sestavení reportu se nespouští. Vazba: bez CALC karty (případ kontroluje text a počty souhrnu pozorovaných dávek v reportu; přijatá reference ho popisuje bez CALC ID).

<a id="symbol-271256394565a71f"></a>
#### 10. Report: chybějící pozorování není nula

**ID:** `SYMBOL-271256394565a71f` · **Funkce:** `185–195` · **Původní název:** `test_report_nevime_neni_nula`

**Příprava:** Funkce [`_bolus_observed_summary`](../backend/report-cas-a-podane-davky.md#symbol-b2652f035351dad6) se třemi návrhy: (6, 6, chybí), (4, 4,5, 4) a (3, chybí, chybí), jazyk `cs`.

**Požadovaný assert contract:** `observed_count` 1, `observed_missing_count` 1, `avg_observed_delta` −0,5 U a text položky „přijato 4,5 U, podáno 4 U (−0,5 U)“.

**Meze:** Že se nepřijatý návrh (3, chybí, chybí) nepočítá mezi chybějící pozorování, případ ověřuje jen nepřímo přes počet 1. Vazba: bez CALC karty (případ kontroluje text a počty souhrnu pozorovaných dávek v reportu; přijatá reference ho popisuje bez CALC ID).

<a id="symbol-56b0a146618e3934"></a>
#### 11. Report v angličtině

**ID:** `SYMBOL-56b0a146618e3934` · **Funkce:** `198–202` · **Původní název:** `test_report_en`

**Příprava:** Funkce [`_bolus_observed_summary`](../backend/report-cas-a-podane-davky.md#symbol-b2652f035351dad6) s návrhem (6, 6, 6) a jazykem `en`.

**Požadovaný assert contract:** Text položky je „accepted 6 U, given 6 U (±0 U)“ a `observed_differs_count` je 0.

**Meze:** Jen jeden anglický text. Vazba: bez CALC karty (případ kontroluje text a počty souhrnu pozorovaných dávek v reportu; přijatá reference ho popisuje bez CALC ID).

<a id="symbol-71d1fb777f80eb58"></a>
#### 12. Migrace 0089 navazuje na 0088

**ID:** `SYMBOL-71d1fb777f80eb58` · **Funkce:** `218–220` · **Původní název:** `test_migrace_navazuje_na_0088`

**Příprava:** Modul migrace načtený přes [`_migrace`](#symbol-5f821f00696b2672).

**Požadovaný assert contract:** `revision` je „0089“ a `down_revision` „0088“.

**Meze:** Načte a provede kód modulu migrace (definice), funkce `upgrade` ani `downgrade` nevolá. Vazba: bez CALC karty (případ kontroluje migraci, ne výpočet).

<a id="symbol-1a4d9ef69fbe121f"></a>
#### 13. Migrace je přidávající a opakovatelná

**ID:** `SYMBOL-1a4d9ef69fbe121f` · **Funkce:** `223–259` · **Původní název:** `test_migrace_upgrade_downgrade_additivni_idempotentni`

**Příprava:** Přijatý návrh a pozorování 8 U; spojení session; vnořené funkce [`test_migrace_upgrade_downgrade_additivni_idempotentni._beh`](#symbol-e49c1a6391dabbf6) (spustí kroky migrace v kontextu `Operations`) a [`test_migrace_upgrade_downgrade_additivni_idempotentni._sloupce`](#symbol-71c65979256b9420) (sloupce `bolus_suggestions`) přes `run_sync`. Kroky jdou v pořadí `downgrade`, kontrola, `downgrade`, `upgrade`, `upgrade`, kontrola.

**Požadovaný assert contract:** Po prvním `downgrade` sloupec `observed_dose` chybí a řádek má (`actual_dose`, `suggested_dose`) = (6,0 U, 6,0 U). Po dvou `upgrade` je sloupec `nullable`, bez výchozí hodnoty, typu `Float` nebo `Numeric` a řádek má (`actual_dose`, `observed_dose`) = (6,0 U, `None`).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Běží uvnitř transakce testu nad testovací databází (DDL se na konci vrátí). Docstring uvádí jiné pořadí kroků, než jaké kód provádí; platí kód (viz FIND-D3-1810). Vazba: bez CALC karty (případ kontroluje migraci, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-skutecne-podano-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_skutecne_podano_2026_09_25.py` · **Umístění:** `1–259` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele (Q9 B), popisuje chybu před opravou (druhé potvrzení s číslem z pera server zahodil) a kontrakt V2a-A2. Importuje `datetime`, `sqlalchemy` jako `sa`, `Operations`, `MigrationContext`, `select`, [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) a `services.bolus_calculator_service` jako `bcs`. Bez `pytestmark`.

<a id="symbol-abf83b30f21bebc7"></a>
#### `_prijaty_navrh`

**ID:** `SYMBOL-abf83b30f21bebc7` · **Umístění:** `44–60` · **Role:** pomocná definice

Asynchronní; vstupy session, uživatel, návrh (výchozí 6,0) a přijetí (výchozí 6,0). Založí [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) (CGM 6,0, IOB 0,0, trend `stable`, nulové úpravy, důvěra `medium`), provede `flush` a potvrdí ho přes [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) se všemi třemi revalidačními poli; aserce vyžaduje stav `confirmed` bez `idempotent_replay`. Vrátí řádek návrhu. Podle výskytu jména ve zdroji ho používá 8 z 13 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 13).

<a id="symbol-a5aae99dad09f549"></a>
#### `_radek`

**ID:** `SYMBOL-a5aae99dad09f549` · **Umístění:** `63–67` · **Role:** pomocná definice

Asynchronní; vstupy session a ID návrhu. Znovu načte [`BolusSuggestion`](../backend/modely.md#symbol-8de3c4af04387ad0) s `populate_existing=True` a vrátí ho. Podle výskytu jména ve zdroji ho používá 8 z 13 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8).

<a id="symbol-443e7ba48fa5ecfc"></a>
#### `_bs`

**ID:** `SYMBOL-443e7ba48fa5ecfc` · **Umístění:** `167–172` · **Role:** pomocná definice

Vstupy: navrženo, přijato, pozorováno a volitelný čas vytvoření (výchozí 25. 9. 2026 12:00 UTC). Vrátí `SimpleNamespace` se stejnojmennými poli návrhu. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 9, 10, 11).

<a id="symbol-5f821f00696b2672"></a>
#### `_migrace`

**ID:** `SYMBOL-5f821f00696b2672` · **Umístění:** `207–215` · **Role:** pomocná definice

Bez vstupu. Načte soubor `migrations/versions/0089_bolus_suggestion_observed_dose.py` přes `importlib.util` jako modul `mig0089`, provede ho a vrátí. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 12, 13).

<a id="symbol-71c65979256b9420"></a>
#### `test_migrace_upgrade_downgrade_additivni_idempotentni._sloupce` (vnořená funkce)

**ID:** `SYMBOL-71c65979256b9420` · **Umístění:** `232–233` · **Role:** pomocná definice · **Vlastník:** [případ 8.13 `test_migrace_upgrade_downgrade_additivni_idempotentni`](#symbol-1a4d9ef69fbe121f)

Vnořená funkce případu; vstup synchronní spojení. Vrátí slovník sloupců tabulky `bolus_suggestions` podle jména (`sa.inspect`). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 242, 252.

<a id="symbol-e49c1a6391dabbf6"></a>
#### `test_migrace_upgrade_downgrade_additivni_idempotentni._beh` (vnořená funkce)

**ID:** `SYMBOL-e49c1a6391dabbf6` · **Umístění:** `235–239` · **Role:** pomocná definice · **Vlastník:** [případ 8.13 `test_migrace_upgrade_downgrade_additivni_idempotentni`](#symbol-1a4d9ef69fbe121f)

Vnořená funkce případu; vstupy synchronní spojení a seznam kroků. V kontextu `Operations` nad `MigrationContext` zavolá postupně funkce modulu migrace podle jmen kroků. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 241, 249, 250, 251.

## Modul 9: `test_souhlas_bez_textu_se_nenabizi_2026_09_18.py`

**Zdroj:** `backend/tests/test_souhlas_bez_textu_se_nenabizi_2026_09_18.py`

Modul podle docstringu hlídá pravidlo, že účel souhlasu bez skutečného textu se nenabízí a nejde na něj udělit souhlas: souhlas se zástupným textem je podle autora horší než žádný. Výchozí nález z 17. 9. 2026: účel `report_sharing` neměl v `backend/consent_texts.json` text a `grant()` přesto uložil udělení. Případy volají katalog `services.consent_katalog` ([`stav_textu`](../backend/souhlasy-katalog.md#symbol-aeb869b5f258371a), [`ucely_s_textem`](../backend/souhlasy-katalog.md#symbol-926b8aeb38c1c480), [`ucely_bez_textu`](../backend/souhlasy-katalog.md#symbol-656a001dea578179), [`prehled`](../backend/souhlasy-katalog.md#symbol-accd8738a610ece7)), [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) a [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69), endpoint [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) a funkce dohledu [`_consent_texty_stav`](../dohled/server-souhlasy-studie.md#symbol-3d8fb60647346568) a [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec); čtou také `consent_texts.json`, skript seedu a mobilní stránku souhlasů jako text. Katalog načítá [`_data`](#symbol-c0719ecc3ec9b318), endpoint volá [`_texts`](#symbol-1d0ec7c01690a71c), mobilní zdroj čte [`_consents_page`](#symbol-3738543a2452664a) a dotyk databáze hlídá [`_DbKteraSeNesmiDotknout`](#symbol-e6663ea72875ae74). Konstanty `UCEL_Z_NALEZU` (`report_sharing`, od 18. 9. mimo výčet účelů), `UCEL_PRO_ZKOUSKU` (`model_training`, skutečný účel, kterému test text jen v podvrženém katalogu bere) a `VERZE_PRED_NALEZEM` (4) nemají vlastní identitu. Docstring výslovně uvádí, že soubor neposuzuje právní správnost textů ani nevymýšlí znění. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Asynchronní funkce produkce spouštějí případy přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-a047572fe118f39c"></a>
#### 1. Každý dnešní text projde pozitivní detekcí

**ID:** `SYMBOL-a047572fe118f39c` · **Funkce:** `97–118` · **Původní název:** `test_kazdy_dnesni_text_projde_pozitivni_detekci`

**Příprava:** Funkce [`ucely_s_textem`](../backend/souhlasy-katalog.md#symbol-926b8aeb38c1c480) pro `cs`; očekávaná množina jsou všechny klíče `locales.cs` z [`_data`](#symbol-c0719ecc3ec9b318).

**Požadovaný assert contract:** Žádný klíč z katalogu nechybí mezi účely, které detektor uznal za text.

**Meze:** Docstring mluví o „pěti (šesti)“ účelech; kód počet neověřuje, porovnává jen množiny. Komentář z 18. 9. zakazuje vracet výjimku pro `UCEL_Z_NALEZU`. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-95f465aef7290b71"></a>
#### 2. Práh délky neodmítne žádný dnešní text

**ID:** `SYMBOL-95f465aef7290b71` · **Funkce:** `121–137` · **Původní název:** `test_prah_neodmita_zadny_dnesni_text`

**Příprava:** Délky těl (`body` po `strip`) všech českých položek katalogu z [`_data`](#symbol-c0719ecc3ec9b318).

**Požadovaný assert contract:** Seznam délek není prázdný a `MIN_DELKA_TELA` je menší než nejkratší tělo.

**Meze:** Docstring chce, aby práh nebyl „blízko“ nejkratšímu textu; kód vyžaduje jen ostrou nerovnost. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-fd277d8afe4b1a53"></a>
#### 3. Co není text, se za text nepočítá

**ID:** `SYMBOL-fd277d8afe4b1a53` · **Funkce:** `159–170` · **Dekorátor:** ř. 144–158 · **Původní název:** `test_co_neni_text_se_nepocita_jako_text`

**Příprava:** Parametrizace `polozka,ocekavany_duvod` s deseti variantami: chybějící položka, prázdný slovník, nadpis jen z mezer, prázdné tělo, krátká věta a zástupná znění „TBD“, „TODO:“, „lorem ipsum“ a „doplní právnička,“ v těle (s 500 znaky výplně) i „TBD“ v nadpisu. `monkeypatch` nahradí `nacti_katalog` lambdou vracející falešný katalog s účelem `ucel`; volá [`stav_textu`](../backend/souhlasy-katalog.md#symbol-aeb869b5f258371a).

**Požadovaný assert contract:** `ma_text` je `False` a `duvod` je očekávaná konstanta (`CHYBI_UPLNE`, `CHYBI_NADPIS`, `TELO_PRAZDNE`, `TELO_PRILIS_KRATKE` nebo `ZASTUPNY_TEXT`).

**Meze:** Jen vyjmenovaná zástupná znění; podvržený katalog obchází skutečný soubor. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-675c7c3847376a30"></a>
#### 4. Rozbitý katalog je „nevíme“, ne zelená

**ID:** `SYMBOL-675c7c3847376a30` · **Funkce:** `173–184` · **Původní název:** `test_rozbity_katalog_je_nevime_a_nevime_neni_zelena`

**Příprava:** `monkeypatch` nahradí `nacti_katalog` lambdou vracející `None`; [`stav_textu`](../backend/souhlasy-katalog.md#symbol-aeb869b5f258371a) pro `care_analytics`.

**Požadovaný assert contract:** `ma_text` je `False` a `duvod` je `KATALOG_NECITELNY`.

**Meze:** Nečitelný soubor simuluje návratová hodnota `None`; skutečně poškozený soubor se nečte. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-b3ffb7d7e23e6373"></a>
#### 5. Nový účel se v přehledu objeví sám

**ID:** `SYMBOL-b3ffb7d7e23e6373` · **Funkce:** `187–194` · **Původní název:** `test_novy_ucel_propadne_do_prehledu_sam`

**Příprava:** Funkce [`prehled`](../backend/souhlasy-katalog.md#symbol-accd8738a610ece7) pro `cs`.

**Požadovaný assert contract:** Množina klíčů přehledu se rovná `CONSENT_PURPOSES`.

**Meze:** Nový účel se nezakládá; dokládá se jen shoda klíčů s dnešním výčtem. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-aaed3243a0dd8789"></a>
#### 6. Nález 107 je uzavřen: katalog je úplný

**ID:** `SYMBOL-aaed3243a0dd8789` · **Funkce:** `215–228` · **Původní název:** `test_nalez_107_je_uzavren_katalog_je_uplny`

**Příprava:** Funkce [`ucely_bez_textu`](../backend/souhlasy-katalog.md#symbol-656a001dea578179) pro `cs`.

**Požadovaný assert contract:** Vrátí prázdný seznam.

**Meze:** Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-70c60ba3ef06c54d"></a>
#### 7. Účel z nálezu už ve výčtu není

**ID:** `SYMBOL-70c60ba3ef06c54d` · **Funkce:** `231–244` · **Původní název:** `test_ucel_z_nalezu_uz_ve_vyctu_neni`

**Příprava:** Čte `ConsentPurpose` a `CONSENT_PURPOSES`.

**Požadovaný assert contract:** `ConsentPurpose` nemá atribut `REPORT_SHARING` a `report_sharing` není v `CONSENT_PURPOSES`.

**Meze:** Jen výčet účelů. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-be8bf0b1c6673a3a"></a>
#### 8. Cesta ven zůstala za branou i bez souhlasu

**ID:** `SYMBOL-be8bf0b1c6673a3a` · **Funkce:** `247–265` · **Původní název:** `test_cesta_ven_zustala_za_branou_i_bez_souhlasu`

**Příprava:** Přečte text `routers/export_report.py`.

**Požadovaný assert contract:** Text obsahuje `_potvrzeni_sdileni`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Výskyt jména v souboru nedokládá, že ho endpoint volá; to hlídá modul 2. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-8e50b3b005e72492"></a>
#### 9. Udělení účelu bez textu se odmítne ještě před databází

**ID:** `SYMBOL-8e50b3b005e72492` · **Funkce:** `288–315` · **Původní název:** `test_grant_ucelu_bez_textu_je_odmitnut_jeste_pred_databazi`

**Příprava:** `monkeypatch` nahradí `nacti_katalog` lambdou s prázdným českým katalogem; [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) nad [`_DbKteraSeNesmiDotknout`](#symbol-e6663ea72875ae74); [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) pro uživatele 1, účel `UCEL_PRO_ZKOUSKU` a jazyk `cs` přes `asyncio.run`.

**Požadovaný assert contract:** Vyhodí [`SouhlasBezTextu`](../backend/souhlasy-sluzba.md#symbol-09fb12ea8cd0b03b) s `purpose` rovným `UCEL_PRO_ZKOUSKU` a `duvod` `CHYBI_UPLNE`.

**Meze:** Že se nesáhlo na databázi, dokládá jen to, že náhradní session nevyhodila `AssertionError`. Docstring popisuje omyl z 18. 9. s neznámým účelem a proč se zkouší skutečný účel. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-13e60c3c60f4b77d"></a>
#### 10. Neznámý účel skončí už na validaci účelu

**ID:** `SYMBOL-13e60c3c60f4b77d` · **Funkce:** `318–333` · **Původní název:** `test_neznamy_ucel_skonci_uz_na_validaci_ucelu`

**Příprava:** Funkce [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) nad [`_DbKteraSeNesmiDotknout`](#symbol-e6663ea72875ae74) s účelem `UCEL_Z_NALEZU`.

**Požadovaný assert contract:** Vyhodí `ValueError` se zprávou odpovídající „neznámý účel“.

**Meze:** Rozdílné odpovědi routeru pro obě výjimky, o kterých mluví docstring, se nezkoušejí. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-3eb66dac9bc80643"></a>
#### 11. Zámek neblokuje účel, který text má

**ID:** `SYMBOL-3eb66dac9bc80643` · **Funkce:** `336–349` · **Původní název:** `test_zamek_neblokuje_ucel_ktery_text_ma`

**Příprava:** Funkce [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) nad [`_DbKteraSeNesmiDotknout`](#symbol-e6663ea72875ae74) s účelem `care_analytics`.

**Požadovaný assert contract:** Vyhodí `AssertionError`, `AttributeError` nebo `TypeError` (dotyk databáze), ale ne [`SouhlasBezTextu`](../backend/souhlasy-sluzba.md#symbol-09fb12ea8cd0b03b).

**Meze:** Spoléhá na skutečný katalog, ve kterém `care_analytics` text má; k úspěšnému udělení nedojde. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-c2a4648eda8b28b0"></a>
#### 12. Odvolání zámek nemá

**ID:** `SYMBOL-c2a4648eda8b28b0` · **Funkce:** `352–369` · **Původní název:** `test_odvolani_zamek_nema_protoze_cestu_ven_nezamykame`

**Příprava:** Přečte zdroje [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69) a [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj `revoke` neobsahuje `stav_textu` ani `SouhlasBezTextu`; zdroj `grant` obsahuje `stav_textu`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-5f93d505a7885534"></a>
#### 13. Endpoint nevydá účel bez textu

**ID:** `SYMBOL-5f93d505a7885534` · **Funkce:** `382–385` · **Původní název:** `test_endpoint_nevydava_ucel_bez_textu`

**Příprava:** Výsledek endpointu přes [`_texts`](#symbol-1d0ec7c01690a71c) (`cs`).

**Požadovaný assert contract:** `UCEL_Z_NALEZU` není mezi `purposes`.

**Meze:** Účel z nálezu už není ve výčtu, takže se do odpovědi nedostane z více důvodů; případ je nerozlišuje. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-0c1e52ff631cdcc7"></a>
#### 14. Endpoint nahlas řekne, že je katalog úplný

**ID:** `SYMBOL-0c1e52ff631cdcc7` · **Funkce:** `388–411` · **Původní název:** `test_endpoint_rekne_nahlas_ze_je_katalog_uplny`

**Příprava:** Výsledek endpointu přes [`_texts`](#symbol-1d0ec7c01690a71c).

**Požadovaný assert contract:** `uplny` je `True`, `ucely_bez_textu` je prázdné, `available` je `True` a `care_analytics` je mezi `purposes`.

**Meze:** Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-7382ac519d8bcd0c"></a>
#### 15. Endpoint vydá přesně účely s textem

**ID:** `SYMBOL-7382ac519d8bcd0c` · **Funkce:** `414–417` · **Původní název:** `test_endpoint_vydava_presne_zelenou_mnozinu`

**Příprava:** Výsledek endpointu přes [`_texts`](#symbol-1d0ec7c01690a71c) a [`ucely_s_textem`](../backend/souhlasy-katalog.md#symbol-926b8aeb38c1c480) pro `cs`.

**Požadovaný assert contract:** Množina `purposes` se rovná množině účelů s textem.

**Meze:** Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-b7792a400654b1f6"></a>
#### 16. Endpoint nevydá ani zástupný text

**ID:** `SYMBOL-b7792a400654b1f6` · **Funkce:** `420–474` · **Původní název:** `test_endpoint_nevyda_ani_zastupny_text`

**Příprava:** Falešný katalog verze 4 s `care_analytics` (skutečně vypadající text) a `UCEL_PRO_ZKOUSKU` s tělem „TBD — doplní právnička.“ opakovaným dvacetkrát. `monkeypatch` nahradí `nacti_katalog` lambdou v modulu katalogu i v `routers.consents` (podle komentáře si ho router importuje do vlastního jmenného prostoru); [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) přes `asyncio.run`.

**Požadovaný assert contract:** `UCEL_PRO_ZKOUSKU` není mezi `purposes`, `uplny` je `False`, `UCEL_PRO_ZKOUSKU` je mezi účely v `ucely_bez_textu` a `care_analytics` je mezi `purposes`.

**Meze:** Docstring popisuje, že test vznikl z mutace filtru v endpointu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-829ba018bac9cbdb"></a>
#### 17. Verze souhlasů se nesmí zvýšit, dokud účel nemá text

**ID:** `SYMBOL-829ba018bac9cbdb` · **Funkce:** `481–507` · **Původní název:** `test_verze_souhlasu_se_nesmi_bumpnout_dokud_ucel_nema_text`

**Příprava:** Funkce [`ucely_bez_textu`](../backend/souhlasy-katalog.md#symbol-656a001dea578179) pro `cs` a `version` z [`_data`](#symbol-c0719ecc3ec9b318).

**Požadovaný assert contract:** Když žádný účel bez textu není, případ skončí bez aserce; jinak musí být verze nejvýš `VERZE_PRED_NALEZEM` (4).

**Meze:** Při dnešním úplném katalogu (případ 6) se aserce verze nevykoná, takže zámek dnes nic netvrdí; docstring to předjímá („zezelená sám“). Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-8eabe32c9e32c8cd"></a>
#### 18. Skript seedu účel bez textu přeskočí

**ID:** `SYMBOL-8eabe32c9e32c8cd` · **Funkce:** `510–526` · **Původní název:** `test_seed_skript_ucel_bez_textu_preskoci_a_rekne_to`

**Příprava:** Přečte text `scripts/seed_consent_versions.py`.

**Požadovaný assert contract:** Text obsahuje `if not entry:` a `continue`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Obě části se hledají nezávisle; že spolu sousedí a že skript varování vypíše (jak říká název), se nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-dd9c71bfaed54a92"></a>
#### 19. Mobil nenabízí účel bez textu

**ID:** `SYMBOL-dd9c71bfaed54a92` · **Funkce:** `543–561` · **Původní název:** `test_mobil_nenabizi_ucel_bez_textu`

**Příprava:** Mobilní zdroj `consents_page.dart` přes [`_consents_page`](#symbol-3738543a2452664a); [`ucely_bez_textu`](../backend/souhlasy-katalog.md#symbol-656a001dea578179) pro `cs`.

**Požadovaný assert contract:** Pro každý účel bez textu zdroj neobsahuje `key: '<účel>'`.

**Meze:** Docstring přiznává, že při dnešním úplném katalogu cyklus neproběhne ani jednou. Bez mobilního stromu se případ přeskočí (`pytest.skip`). Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-ff57da71014fcfe1"></a>
#### 20. Mobil nabízí každý účel s textem

**ID:** `SYMBOL-ff57da71014fcfe1` · **Funkce:** `564–575` · **Původní název:** `test_mobil_nabizi_kazdy_ucel_ktery_text_ma`

**Příprava:** Mobilní zdroj přes [`_consents_page`](#symbol-3738543a2452664a); [`ucely_s_textem`](../backend/souhlasy-katalog.md#symbol-926b8aeb38c1c480) pro `cs`.

**Požadovaný assert contract:** Pro každý účel s textem zdroj obsahuje `key: '<účel>'`.

**Meze:** Textová kontrola zdroje Dartu; aplikace se nespouští. Bez mobilního stromu se případ přeskočí. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-b536bd673e572bd8"></a>
#### 21. Dohled dostane stav katalogu

**ID:** `SYMBOL-b536bd673e572bd8` · **Funkce:** `582–599` · **Původní název:** `test_dohled_dostane_stav_katalogu`

**Příprava:** Funkce [`_consent_texty_stav`](../dohled/server-souhlasy-studie.md#symbol-3d8fb60647346568) pro `cs`.

**Požadovaný assert contract:** `uplny` je `True`, `bez_textu` je prázdný seznam, `care_analytics` je v `s_textem` a `UCEL_Z_NALEZU` tam není.

**Meze:** Volá jen funkci služby dohledu, ne stránku dohledu. Čte skutečný soubor `consent_texts.json` z pracovního stromu; výsledek závisí na jeho dnešním obsahu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-6f05d8cd1e154781"></a>
#### 22. Dohled při poruše katalogu nehlásí zelenou

**ID:** `SYMBOL-6f05d8cd1e154781` · **Funkce:** `602–614` · **Původní název:** `test_dohled_pri_poruse_katalogu_nezelena`

**Příprava:** `monkeypatch` nahradí [`ucely_bez_textu`](../backend/souhlasy-katalog.md#symbol-656a001dea578179) vnořenou funkcí [`test_dohled_pri_poruse_katalogu_nezelena._vybuchni`](#symbol-a7557869ecf8d884), která vyhodí `RuntimeError`; [`_consent_texty_stav`](../dohled/server-souhlasy-studie.md#symbol-3d8fb60647346568) pro `cs`.

**Požadovaný assert contract:** `uplny` je `None`.

**Meze:** Ostatní pole stavu se nekontrolují. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-561f532764542fe2"></a>
#### 23. Bez stanovené lhůty dohled nehlásí počet po lhůtě

**ID:** `SYMBOL-561f532764542fe2` · **Funkce:** `617–648` · **Původní název:** `test_dohled_bez_stanovene_lhuty_nehlasi_po_lhute`

**Příprava:** `monkeypatch` nastaví `settings.reconsent_lhuta_dnu` na `None`; [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec) s `None` místo session a prázdnou kohortou přes `asyncio.run`.

**Požadovaný assert contract:** `lhuta_dnu` je `None`, `ceka` je 0 a `po_lhute` je `None`.

**Meze:** Docstring popisuje změnu testu z 18. 9. (majitel zvolil lhůtu 10 dní) a odkazuje na jiný test výchozí hodnoty. Databáze se nečte (prázdná kohorta). Vazba: [CALC-DASHBOARD-RECONSENT](../../technika/dohled-server-souhlasy-studie.md).

<a id="symbol-2802fe6dd96ec49b"></a>
#### 24. Se stanovenou lhůtou dohled počet po lhůtě řekne

**ID:** `SYMBOL-2802fe6dd96ec49b` · **Funkce:** `651–669` · **Původní název:** `test_dohled_se_stanovenou_lhutou_uz_po_lhute_rici_umi`

**Příprava:** `monkeypatch` nastaví lhůtu na 10 dní; [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec) s `None` a prázdnou kohortou.

**Požadovaný assert contract:** `lhuta_dnu` je 10, `ceka` je 0 a `po_lhute` je 0.

**Meze:** Jen prázdná kohorta; databáze se nečte. Vazba: [CALC-DASHBOARD-RECONSENT](../../technika/dohled-server-souhlasy-studie.md).

<a id="symbol-6ccfd598ad4911bd"></a>
#### 25. Když dohled nezná účty, neříká nulu

**ID:** `SYMBOL-6ccfd598ad4911bd` · **Funkce:** `672–682` · **Původní název:** `test_dohled_kdyz_neznam_ucty_nerika_nulu`

**Příprava:** Funkce [`_reconsent_stav`](../dohled/server-souhlasy-studie.md#symbol-8fe8fb72f0ba50ec) s `None` místo session i místo seznamu účtů.

**Požadovaný assert contract:** `ceka` je `None` a `po_lhute` je `None`.

**Meze:** Lhůta se nenastavuje, platí tedy aktuální hodnota nastavení; aserce s ní nepracují. Vazba: [CALC-DASHBOARD-RECONSENT](../../technika/dohled-server-souhlasy-studie.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-souhlas-bez-textu-se-nenabizi-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_souhlas_bez_textu_se_nenabizi_2026_09_18.py` · **Umístění:** `1–682` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Dlouhý docstring s nálezem 17. 9. 2026 (backlog 107), pravidlem o zástupném textu, popisem, proč `grant()` ověření přeskočil, a s tím, co soubor nedělá. Importuje `annotations`, `asyncio`, `inspect`, `json`, `Path`, `pytest`, `CONSENT_PURPOSES` a `ConsentPurpose` a `services.consent_katalog` jako `katalog`. Konstanty `_BACKEND`, `_JSON`, `UCEL_Z_NALEZU`, `UCEL_PRO_ZKOUSKU` a `VERZE_PRED_NALEZEM` jsou mimo inventář identit. Bez `pytestmark`.

<a id="symbol-c0719ecc3ec9b318"></a>
#### `_data`

**ID:** `SYMBOL-c0719ecc3ec9b318` · **Umístění:** `89–90` · **Role:** pomocná definice

Bez vstupu. Načte a vrátí JSON ze souboru `backend/consent_texts.json`. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 1, 2, 17).

<a id="symbol-e6663ea72875ae74"></a>
#### `_DbKteraSeNesmiDotknout`

**ID:** `SYMBOL-e6663ea72875ae74` · **Umístění:** `272–285` · **Role:** pomocná definice

Náhrada session: podle docstringu jakýkoli dotyk databáze znamená, že se zámek neaktivoval včas. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 9, 10, 11).

<a id="symbol-c3ebf0ab03a7858c"></a>
#### `_DbKteraSeNesmiDotknout.__getattr__` (metoda)

**ID:** `SYMBOL-c3ebf0ab03a7858c` · **Umístění:** `281–285` · **Role:** pomocná definice · **Vlastník:** [`_DbKteraSeNesmiDotknout`](#symbol-e6663ea72875ae74)

Vstup: jméno atributu. Vyhodí `AssertionError` se zprávou, že `grant()` sáhl na databázi dřív, než odmítl účel bez textu.

<a id="symbol-1d0ec7c01690a71c"></a>
#### `_texts`

**ID:** `SYMBOL-1d0ec7c01690a71c` · **Umístění:** `376–379` · **Role:** pomocná definice

Vstup: jazyk (výchozí `cs`). Importuje [`get_consent_texts`](../backend/souhlasy-router.md#symbol-9dbb0be0ac891bb5) a vrátí jeho výsledek spuštěný přes `asyncio.run`. Podle výskytu jména ve zdroji ho používají 3 z 25 případů modulu (č. 13, 14, 15).

<a id="symbol-3738543a2452664a"></a>
#### `_consents_page`

**ID:** `SYMBOL-3738543a2452664a` · **Umístění:** `533–540` · **Role:** pomocná definice

Bez vstupu. Vrátí text `mobile/lib/presentation/pages/consents/consents_page.dart`; když soubor neexistuje, přeskočí test (`pytest.skip`). Podle výskytu jména ve zdroji ho používají 2 z 25 případů modulu (č. 19, 20).

<a id="symbol-a7557869ecf8d884"></a>
#### `test_dohled_pri_poruse_katalogu_nezelena._vybuchni` (vnořená funkce)

**ID:** `SYMBOL-a7557869ecf8d884` · **Umístění:** `606–607` · **Role:** pomocná definice · **Vlastník:** [případ 9.22 `test_dohled_pri_poruse_katalogu_nezelena`](#symbol-6f05d8cd1e154781)

Vnořená funkce případu s libovolnými vstupy; vyhodí `RuntimeError` s textem „katalog mimo“. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 22) na ř. 609.

## Modul 10: `test_souhlas_nese_jazyk_ktery_clovek_videl_2026_09_22.py`

**Zdroj:** `backend/tests/test_souhlas_nese_jazyk_ktery_clovek_videl_2026_09_22.py`

Modul podle docstringu hlídá nález z 22. 9. 2026: [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) ukládal do `user_consents.locale` jazyk vyžádaný klientem, i když katalog textů má jen češtinu. Od 22. 9. se ukládá obojí: `locale` (vyžádaný jazyk) a `shown_locale` (jazyk skutečně zobrazeného textu, migrace 0086); staré řádky mají `shown_locale` prázdné a tak mají zůstat. Čistá část volá [`pouzity_locale`](../backend/souhlasy-katalog.md#symbol-cabda07bc2798b1e) a [`_polozka`](../backend/souhlasy-katalog.md#symbol-f83a6dd344011575) nad slovníky v testu a čte text migrace 0086; databázová část volá [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3), [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69) a endpointy `/api/v1/consents`. Uživatele zakládá vlastní fixture [`uzivatel`](#symbol-f0270ae34c67ce4d), řádek [`UserConsent`](../backend/modely.md#symbol-1d8cc630abb662c0) čte [`_radek`](#symbol-a8986323510d6021). Testovací heslo `_PW` a e-mail uživatele se neopisují; konstanty `_BACKEND`, `_MIGRACE` a `UCEL` (`care_analytics`, účel s textem) nemají vlastní identitu. Docstring výslovně neposuzuje kvalitu překladu. Konec souboru tvoří tři řádky komentáře „EOF buffer“ bez vlivu na testy. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Asynchronní případy nemají dekorátor `asyncio` a spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Čtyři případy čisté části jsou synchronní.

### Dohledatelné test cases

<a id="symbol-cee4b28956d2f063"></a>
#### 1. Použitý jazyk je ten, který katalog opravdu má

**ID:** `SYMBOL-cee4b28956d2f063` · **Funkce:** `63–72` · **Původní název:** `test_pouzity_locale_vraci_jazyk_ktery_v_katalogu_OPRAVDU_je`

**Příprava:** Katalog se dvěma jazyky `cs` a `sk` (prázdné obsahy); [`pouzity_locale`](../backend/souhlasy-katalog.md#symbol-cabda07bc2798b1e) pro `sk` a pro `cs`.

**Požadovaný assert contract:** Vrátí `sk`, resp. `cs`.

**Meze:** Slovník je zadaný v testu; skutečný katalog se nečte. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-61bbbacce06020e9"></a>
#### 2. Použitý jazyk přizná náhradu češtinou

**ID:** `SYMBOL-61bbbacce06020e9` · **Funkce:** `75–85` · **Původní název:** `test_pouzity_locale_prizna_fallback_na_cestinu`

**Příprava:** Katalog jen s `cs`; [`pouzity_locale`](../backend/souhlasy-katalog.md#symbol-cabda07bc2798b1e) pro `sk`, `en` a `None`.

**Požadovaný assert contract:** Pro všechny tři vstupy vrátí `cs`.

**Meze:** Slovník je zadaný v testu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-4c39eb8f049356f5"></a>
#### 3. Jméno jazyka se shoduje s výběrem textu

**ID:** `SYMBOL-4c39eb8f049356f5` · **Funkce:** `88–111` · **Původní název:** `test_pouzity_locale_se_shoduje_s_tim_co_dela_vyber_textu`

**Příprava:** Katalog s účelem `UCEL` v `cs` i `sk`; pro vstupy `cs`, `sk`, `en` a `None` volá [`pouzity_locale`](../backend/souhlasy-katalog.md#symbol-cabda07bc2798b1e) a [`_polozka`](../backend/souhlasy-katalog.md#symbol-f83a6dd344011575) (s `cs` místo `None`).

**Požadovaný assert contract:** Položka vrácená `_polozka` je tentýž objekt jako položka účelu v jazyce, který vrátil `pouzity_locale`.

**Meze:** Pro vstup `None` dosazuje případ do `_polozka` sám `cs`, takže tuto větev neporovnává se skutečným chováním volajícího kódu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-89feb072a1ba2c59"></a>
#### 4. Migrace 0086 je přidávající, připouští NULL a nic nedoplňuje

**ID:** `SYMBOL-89feb072a1ba2c59` · **Funkce:** `114–138` · **Původní název:** `test_migrace_0086_je_aditivni_nullable_a_bez_backfillu`

**Příprava:** Přečte text `migrations/versions/0086_user_consent_shown_locale.py` a vezme jen část za `from alembic import op`.

**Požadovaný assert contract:** Část není prázdná, obsahuje `nullable=True` a `op.add_column`, neobsahuje `op.execute`, `UPDATE ` ani `server_default` a obsahuje shodu s regulárním výrazem `down_revision\s*=\s*"0085"`.

**Meze:** Produkční kód se tu nespouští; případ jen čte text zdroje a hledá v něm řetězce, takže nedokládá chování za běhu. Komentář vysvětluje, proč se hlavička se slovem „UPDATE“ vynechává. Migrace se nespouští. Vazba: bez CALC karty (případ kontroluje migraci, ne výpočet).

<a id="symbol-437c8f0ae8b6373a"></a>
#### 5. Udělení uloží jazyk, který se opravdu zobrazil

**ID:** `SYMBOL-437c8f0ae8b6373a` · **Funkce:** `172–193` · **Původní název:** `test_grant_ulozi_jazyk_ktery_se_OPRAVDU_zobrazil`

**Příprava:** Metoda [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) pro uživatele z [`uzivatel`](#symbol-f0270ae34c67ce4d), účel `UCEL`, jazyk `sk` a zdroj `test`; řádek přes [`_radek`](#symbol-a8986323510d6021).

**Požadovaný assert contract:** `shown_locale` je `cs` a `locale` je `sk`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu). Spoléhá na skutečný katalog, který dnes má jen češtinu. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-068029711bc737bc"></a>
#### 6. Udělení v češtině uloží češtinu do obou sloupců

**ID:** `SYMBOL-068029711bc737bc` · **Funkce:** `196–206` · **Původní název:** `test_grant_v_cestine_ulozi_cestinu_do_obou`

**Příprava:** Metoda [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) s jazykem `cs`; řádek přes [`_radek`](#symbol-a8986323510d6021).

**Požadovaný assert contract:** (`locale`, `shown_locale`) = (`cs`, `cs`).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu). Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-96959c153e340f14"></a>
#### 7. Starý řádek zůstane „nevíme“

**ID:** `SYMBOL-96959c153e340f14` · **Funkce:** `209–235` · **Původní název:** `test_stary_radek_zustane_NEVIME`

**Příprava:** Ručně vložený řádek [`UserConsent`](../backend/modely.md#symbol-1d8cc630abb662c0) (`granted`, verze 4, `locale` `sk`, `shown_locale` `None`); potom [`ConsentService.revoke`](../backend/souhlasy-sluzba.md#symbol-996662485671ff69) se zdrojem `test`; řádek přes [`_radek`](#symbol-a8986323510d6021).

**Požadovaný assert contract:** Stav je `revoked` a `shown_locale` zůstane `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu). Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-1d3db048693b63a7"></a>
#### 8. Odpověď serveru nese oba jazyky

**ID:** `SYMBOL-1d3db048693b63a7` · **Funkce:** `238–267` · **Původní název:** `test_odpoved_serveru_nese_oba_jazyky`

**Příprava:** Přihlášení `POST /api/v1/auth/login` uživatelem z [`uzivatel`](#symbol-f0270ae34c67ce4d); `POST /api/v1/consents` s účelem `UCEL` a jazykem `sk`; `GET /api/v1/consents`.

**Požadovaný assert contract:** Přihlášení i oba požadavky vrátí 200; odpověď na udělení má `shown_locale` `cs` a `locale` `sk`; položka účelu v seznamu má `shown_locale` `cs`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá routy přes HTTP klienta testu nad testovací databází. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-9a5c037d39745dc1"></a>
#### 9. Auditní stopa nese oba jazyky

**ID:** `SYMBOL-9a5c037d39745dc1` · **Funkce:** `270–293` · **Původní název:** `test_auditni_stopa_nese_oba_jazyky`

**Příprava:** Metoda [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) s jazykem `sk`; dotaz na poslední `AuditLog` s akcí `consent.granted`.

**Požadovaný assert contract:** Záznam existuje a `new_value` má `shown_locale` `cs` a `locale` `sk`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu). Bere nejnovější auditní záznam té akce bez filtru na uživatele. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

<a id="symbol-f08fae2661183a56"></a>
#### 10. Zobrazený jazyk je vždy jazyk, který katalog má

**ID:** `SYMBOL-f08fae2661183a56` · **Funkce:** `297–317` · **Dekorátor:** ř. 296 · **Původní název:** `test_shown_locale_je_VZDY_jazyk_ktery_katalog_ma`

**Příprava:** Parametrizace `zadany` s hodnotami `sk`, `en`, `cs` a `None`; jazyky skutečného katalogu z [`nacti_katalog`](../backend/souhlasy-katalog.md#symbol-85734451829f9571); [`ConsentService.grant`](../backend/souhlasy-sluzba.md#symbol-6dfb5cf9fdeeb3f3) se zadaným jazykem; řádek přes [`_radek`](#symbol-a8986323510d6021).

**Požadovaný assert contract:** Katalog jde přečíst (množina jazyků není prázdná) a `shown_locale` řádku je jeden z jeho jazyků.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Volá službu nad testovací databází (rollback po testu). Pro každý parametr běží zvlášť; konkrétní jazyk nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog textů souhlasů, zámek udělení, endpoint nebo jazyk dokladu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-souhlas-nese-jazyk-ktery-clovek-videl-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_souhlas_nese_jazyk_ktery_clovek_videl_2026_09_22.py` · **Umístění:** `1–322` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nález 22. 9. 2026, oddělení sloupců `locale` a `shown_locale` a co soubor nedělá. Importuje `annotations`, `re`, `Path`, `pytest`, `pytest_asyncio`, `User`, [`UserConsent`](../backend/modely.md#symbol-1d8cc630abb662c0), `services.consent_katalog` jako `katalog`, [`ConsentService`](../backend/souhlasy-sluzba.md#symbol-4940d242b7ec2259) a `hash_password`. Bez `pytestmark`.

<a id="symbol-f0270ae34c67ce4d"></a>
#### `uzivatel`

**ID:** `SYMBOL-f0270ae34c67ce4d` · **Umístění:** `147–157` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`), žádá `db` z conftestu. Založí aktivního neadministrátorského uživatele `consent_locale` s testovacím e-mailem a otiskem testovacího hesla (hodnoty se neopisují), provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 6 z 10 případů modulu (č. 5, 6, 7, 8, 9, 10).

<a id="symbol-a8986323510d6021"></a>
#### `_radek`

**ID:** `SYMBOL-a8986323510d6021` · **Umístění:** `160–169` · **Role:** pomocná definice

Asynchronní; vstupy session, ID uživatele a účel (výchozí `UCEL`). Vrátí jediný řádek [`UserConsent`](../backend/modely.md#symbol-1d8cc630abb662c0) uživatele pro daný účel (`scalar_one`). Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 5, 6, 7, 10).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (včetně metod tříd) mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-3f6fad434749ffba"></a>`SYMBOL-3f6fad434749ffba` · 127 | `test_crashed_loop_is_reported.lambda#1`, náhrada `ut.logger.error` přes `monkeypatch.setattr` | [případ 1.5 `test_crashed_loop_is_reported`](#symbol-8cf496cdc7c25086) | Vstup: událost a klíčové argumenty. Připojí dvojici (událost, slovník argumentů) do seznamu `errors` případu. |
| <a id="symbol-00c9a1d6ff739eaf"></a>`SYMBOL-00c9a1d6ff739eaf` · 145 | `test_silent_exit_is_reported.lambda#1`, náhrada `ut.logger.error` přes `monkeypatch.setattr` | [případ 1.6 `test_silent_exit_is_reported`](#symbol-da744b4e9f308ae4) | Vstup: událost a klíčové argumenty. Připojí dvojici (událost, slovník argumentů) do seznamu `errors` případu. |
| <a id="symbol-9856583b4cf48ac4"></a>`SYMBOL-9856583b4cf48ac4` · 428 (zmrazeno 426) | `test_e_flush_failure_does_not_propagate.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 5.23 `test_e_flush_failure_does_not_propagate`](#symbol-a3c27489c268367a) | Bez vstupu vrátí novou instanci vnořené třídy `ExplodingSession`. |
| <a id="symbol-c33a52a688de8e7c"></a>`SYMBOL-c33a52a688de8e7c` · 457 (zmrazeno 455) | `test_e_flush_does_not_requeue_forever.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 5.24 `test_e_flush_does_not_requeue_forever`](#symbol-dbc694c70040ba63) | Bez vstupu vrátí novou instanci vnořené třídy `Exploding`. |
| <a id="symbol-681e331b1093c27e"></a>`SYMBOL-681e331b1093c27e` · 492 (zmrazeno 490) | `test_e_successful_flush_writes_rows_and_counts_them.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` | [případ 5.25 `test_e_successful_flush_writes_rows_and_counts_them`](#symbol-bf84036eca31cf3f) | Bez vstupu vrátí novou instanci vnořené třídy `Session`. |
| <a id="symbol-34195550ca167c2f"></a>`SYMBOL-34195550ca167c2f` · 697 (zmrazeno 695) | `_FlushHarness.install.lambda#1`, náhrada `database.AsyncSessionLocal` přes `monkeypatch.setattr` v metodě harnessu | [helper modulu 5 `_FlushHarness.install`](#symbol-762f1001d4e0ede7) | Bez vstupu vrátí novou session z `session()` harnessu. |
| <a id="symbol-03622114bfdd7c67"></a>`SYMBOL-03622114bfdd7c67` · 706 (zmrazeno 704) | `_FlushHarness.user_ids.lambda#1`, klíč řazení v `sorted` | [helper modulu 5 `_FlushHarness.user_ids`](#symbol-3e2985507b76851b) | Vstup: hodnota `user_id`; vrátí dvojici (je `None`, hodnota), takže `None` jde na konec. |
| <a id="symbol-770b1740dd2c2f6c"></a>`SYMBOL-770b1740dd2c2f6c` · 167 | `test_co_neni_text_se_nepocita_jako_text.lambda#1`, náhrada `nacti_katalog` přes `monkeypatch.setattr` v modulu katalogu | [případ 9.3 `test_co_neni_text_se_nepocita_jako_text`](#symbol-fd277d8afe4b1a53) | Bez vstupu vrátí falešný katalog případu (`falesny`). |
| <a id="symbol-4acdfafe318abb16"></a>`SYMBOL-4acdfafe318abb16` · 181 | `test_rozbity_katalog_je_nevime_a_nevime_neni_zelena.lambda#1`, náhrada `nacti_katalog` přes `monkeypatch.setattr` v modulu katalogu | [případ 9.4 `test_rozbity_katalog_je_nevime_a_nevime_neni_zelena`](#symbol-675c7c3847376a30) | Bez vstupu vrátí `None` (nečitelný katalog). |
| <a id="symbol-288bcee2c8c546c0"></a>`SYMBOL-288bcee2c8c546c0` · 310 | `test_grant_ucelu_bez_textu_je_odmitnut_jeste_pred_databazi.lambda#1`, náhrada `nacti_katalog` přes `monkeypatch.setattr` v modulu katalogu | [případ 9.9 `test_grant_ucelu_bez_textu_je_odmitnut_jeste_pred_databazi`](#symbol-8e50b3b005e72492) | Bez vstupu vrátí katalog s prázdným českým jazykem. |
| <a id="symbol-9cd00ed30ac87663"></a>`SYMBOL-9cd00ed30ac87663` · 462 | `test_endpoint_nevyda_ani_zastupny_text.lambda#1`, náhrada `nacti_katalog` přes `monkeypatch.setattr` v modulu katalogu | [případ 9.16 `test_endpoint_nevyda_ani_zastupny_text`](#symbol-b7792a400654b1f6) | Bez vstupu vrátí falešný katalog případu se zástupným textem. |
| <a id="symbol-ab55168acdfad4e0"></a>`SYMBOL-ab55168acdfad4e0` · 463 | `test_endpoint_nevyda_ani_zastupny_text.lambda#2`, náhrada `nacti_katalog` přes `monkeypatch.setattr` v `routers.consents` | [případ 9.16 `test_endpoint_nevyda_ani_zastupny_text`](#symbol-b7792a400654b1f6) | Bez vstupu vrátí tentýž falešný katalog. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „vždy“, „nejdůležitější test“ nebo „zámek“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů ověřuje produkční kód jen textovou přítomností řetězce ve zdroji (`inspect.getsource`, `ast`, čtení souboru migrace, routeru nebo mobilní stránky), ne jeho během; meze to uvádějí. Session a repozitáře jsou v modulu 5 nahrazené atrapami; skutečný zápis do databáze se tam neověřuje. Tvrzení o produkčním chování (konstanty, prahy, seznamy účelů, texty) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 324 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč ani zařízení. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční moduly `utils/tasks.py`, `routers/export_report.py`, `routers/report_html.py`, `schemas/export.py`, `services/sensor_lifetime.py`, `routers/sensor_sessions.py`, `utils/logging_telemetry.py`, `utils/log_redaction.py`, `services/app_error_service.py`, `repositories/app_error_log_repo.py`, `services/diagnostics_purge.py`, služby kategorií, událostí jídel a auditu, `services/bolus_calculator_service.py`, `services/consent_katalog.py`, `services/consent_service.py`, `routers/consents.py` a `services/admin_dashboard_service.py`, migrace 0084, 0086 a 0089, `consent_texts.json` ani mobilní `consents_page.dart` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
