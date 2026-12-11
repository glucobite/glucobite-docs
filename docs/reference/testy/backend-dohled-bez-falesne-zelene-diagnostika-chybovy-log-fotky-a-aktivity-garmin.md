# Testy backendu: dohled bez falešné zelené, diagnostické skripty, chybový log, fotky katalogu a aktivity Garminu

**Vlastník oblasti:** vývoj / testy serverového dohledu (žádná zelená bez měření, tři stavy wearables, úlohy a ops pacienta, Nerušit „nevíme“), diagnostických skriptů alarmů a benchmarku, chybového logu jako měřidla, synchronizace fotek katalogu, Garmin Connect a aktivit z Garmin widgetu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_dnd_unknown_2026_09_21b.py` a `test_fotka_katalogu_sync_2026_09_23.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_garmin_activities_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_diagnostika_skripty_2026_09_2x.py` | `e719600533276cd6a2e66ed9c7902958aac0829b1543d82f66997dbbc73d7fd7` | 355 |
| `backend/tests/test_dnd_unknown_2026_09_21b.py` | `716037cd52f0cc9cde3bcbae9ea84f84908873e93fd7e3d1bef08a0418c164c5` | 156 |
| `backend/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py` | `41144c4134b7d97b6c7fb7c42bfa7b473b7bd61c394ff47c5bd5e576570986ae` | 352 |
| `backend/tests/test_dohled_uloh_2026_09_25.py` | `daa50aca31f9eab839a4d95cb218d8c1b39ccdc259534cd362c34183708d3dbe` | 304 |
| `backend/tests/test_dohled_wearables_tri_stavy_2026_09_09.py` | `7ad293ef33507e38a779732b2bc39206492156be7aac930ef0e321d84a42d9b6` | 459 |
| `backend/tests/test_error_log_is_a_measuring_device_2026_09_11.py` | `abcacce1a1e77fba6bfc291638e6f26029bfcd6972e0bcad75b03323bd9bbb4f` | 431 |
| `backend/tests/test_fotka_katalogu_sync_2026_09_23.py` | `642df8bb09bc4054f6a4909d30b08cdb885e75b3f08f54646b0a5c7a1b1ba143` | 364 |
| `backend/tests/test_garmin.py` | `92994bd8f84d124e7b077de031c155f422a32197c0c52e7a077abbd19d2a574d` | 181 |
| `backend/tests/test_garmin_activities_2026_08.py` | `4bfbcb00a2857adb2218379304427672a6ec9e0bd971b0d92a44c00f469eb92f` | 1288 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Jádro dohledu](../dohled/server-jadro.md) · [Systém dohledu](../dohled/server-system.md) · [Příjem dat a chyby](../dohled/server-ingest-chyby.md) · [Dohled pacientů](../backend/dohled-pacientu.md) · [Sběr chyb serveru](../backend/serverovy-sber-chyb.md) · [Aktivita a glykémie](../backend/aktivita-glykemie.md) · [Přenos Garmin CIQ](../backend/garmin-ciq-prenos.md)

Devět serverových testových modulů ze září 2026 a srpna 2026 hlídá, že dohled netvrdí nic, co se neměřilo: k-anonymní karta a platformní sonda rozlišují „nikdo zdroj nemá“, „nevíme“ a skutečnou poruchu, smyčky úloh nehlásí úspěch při chybě pacienta a „nevíme“ o režimu Nerušit má vlastní důvod. Dále hlídají diagnostické simulace alarmů a benchmark reportu, chybový log jako měřidlo, fotky položek katalogu na serveru, starší endpointy Garmin Connect a celý řetězec aktivit z Garmin widgetu od příjmu dávky po sekci reportu. Desátý modul dávky (`test_entitlements.py`) byl v revizi HEAD smazán; jeho identity jsou zastaralé a stránka ho nepopisuje. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu, chybách a aktivitách

Testy nedokládají, že dohled, sběr chyb nebo sekce aktivit v provozu fungují. Dokládají jen konkrétní stavy, čísla a řetězce, které vrátí testovaná funkce nad syntetickými daty, falešnou databází nebo dočasnou SQLite, případně text zdroje. Příklady:

- [Modul 3, případ 1](#symbol-87d39a5de1fc77b2): se zapnutým potlačením a dvěma účty má obálka karty příjmu stav potlačeno, šest řádků zdrojů a žádné číslo.
- [Modul 3, případ 4](#symbol-549e58184f27b25a): Oura se stavem „completed“ a nulou řádků po 49 h vyvolá právě jeden záznam chyby `wearables.oura.ingest_stale`.
- [Modul 4, případ 2](#symbol-5fd260172ddce806): chyba u pacienta 2 nezastaví pacienty 1 a 3, tik je ale chybový.
- [Modul 2, případ 5](#symbol-8ee98dd6f5c1be66): zakázané notifikace spolu s neznámým stavem Nerušit dají stav `critical` a oba důvody.
- [Modul 5, případ 9](#symbol-c6bdb2f4c933f606): Oura se 40 dní starými daty a bez tokenu je v platformní sondě `not_configured`, ne `stale`.
- [Modul 6, případ 8](#symbol-b34e5b8786629df4): 40 provedení téhož payloadu a jeden `_TypeError` dají právě dvě skupiny.
- [Modul 7, případ 4](#symbol-d5be8dce28d6fe9f): cizí uživatel dostane na fotku položky katalogu 404 pro čtení, nahrání i smazání.
- [Modul 9, případ 12](#symbol-a57d0c748fe8c0f7): pozdější odeslání aktivity bez `sub_sport` nepřepíše dříve uložený `sub_sport` na NULL.
- [Modul 9, případ 57](#symbol-6e01e8273fff8648): tři body kolem 3,4 mmol/l osm hodin po startu aktivity se v položce označí jako pozdní hypo.
- [Modul 1, případ 13](#symbol-9eb5b405a6179780): benchmark reportu odmítne sedm připojovacích řetězců, které nevedou přesně na testovací databázi.

Produkční funkce se zde nově nečetly; tvrzení o nich vedou na přijaté reference. Hesla, klíče, připojovací řetězce s heslem a e-maily atrap z testů se na stránku neopisují. Jeden docstring modulu 9 obsahuje výraz, který projekt veřejně nepoužívá; zde se neopisuje.

V souborech je 312 evidovaných identit: 181 terminálních test cases, 115 vlastních pomocných definic (funkce, fixture, třídy, jejich metody a pojmenované vnořené funkce), 9 registračních kořenů (každý modul jako celek) a 7 lambd (2 uvnitř případů a 5 uvnitř helperů). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář. Desátý modul dávky, `backend/tests/test_entitlements.py`, v revizi HEAD ani v pracovním stromu není (smazaný modul, rozhodnutí roota `ROOT-ROZHODNUTI-W2-08-ENTITLEMENTS.json`); jeho 7 zastaralých identit zůstává nepřipojených a stránka ho nepopisuje.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin a IOB v jednotkách U, sacharidy v gramech, vzdálenost v metrech, trvání a stáří v sekundách, minutách, hodinách nebo dnech podle testu, tep v úderech za minutu, podíly v %. Čísla v testech jsou syntetická vstupní data nebo očekávaný výstup; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost prahů. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md) — k-anonymní karta příjmu dat: jmenovatel připojených účtů, čerstvé účty, potlačení pod prahem (moduly 3 a 5).
- [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md) a [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md) — stav čerstvosti zdroje podle stáří, nejhorší stav, platformní sonda, obálka systému a souhrn snapshotu úloh (moduly 4 a 5).
- [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md) — sběr technických chyb serveru: marker varování, normalizace druhu chyby, seskupení, jmenovitý filtr šumu a redakce (moduly 3 a 6).
- [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md) — stáří CGM pacienta jen ze senzorových řádků (modul 4).
- [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md) — sekce aktivit v reportu: rozdělení CGM během a po aktivitě, křivka, pozdní hypo, kontext, souhrn, typ zátěže a vykreslení (modul 9).

Případy úloh, watchdogu Oury, izolace a formátu odpovědí API, diagnostických skriptů, fotek, Garmin Connect, validace a ukládání dávky z hodinek a strážní kontroly textu zdroje vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_diagnostika_skripty_2026_09_2x.py`

**Zdroj:** `backend/tests/test_diagnostika_skripty_2026_09_2x.py`

Serverový modul V5-F (audit 23. 9. 2026, doplněno 27. 9.) hlídá diagnostické skripty: simulace alarmů simulace rychlosti Libre a simulace trendových alarmů v `scripts/diagnostika/` a benchmark reportu ([`timed`](../provoz/benchmark-reportu-90-dni.md#symbol-df26033d9333f7b5), [`_setup_env`](../provoz/benchmark-reportu-90-dni.md#symbol-9efaddc4f9e9d8d3)). Skripty načítá helper [`_nacti_modul`](#symbol-8e4a3616c9970a39) jako modul přes `importlib` a po načtení vrátí `sys.path`; fixture [`libre`](#symbol-7a06625201ac991c), [`trend`](#symbol-71f10faa353398be) a [`bench`](#symbol-774558c36c2cd2df) je předávají případům. Řady glykémie skládají [`_rada`](#symbol-d5020311695d659c) a [`_husta`](#symbol-3aeaba78107bc7a3) od pevného času `T0` (26. 9. 2026 12:00 UTC). Docstring uvádí nálezy DIA01 až DIA03 a OPS07 a tvrzení, že označené testy na kódu před 26. 9. 2026 padaly; je to tvrzení autora testu. Konstanty `KOREN`, `DIAG`, `BENCH`, `T0`, `PRIPADY_DIA01`, `_MEZERA` a `ODMITNOUT` nemají vlastní identitu. Příprava závisí na fixture [`fresh_engine_pool`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-c57f71c0f4905cd1) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Jediný asynchronní případ má `@pytest.mark.asyncio`; ostatní případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-1a6ca1b988372c6f"></a>
#### 1. Simulace Libre: neúplné okno po alarmu je „nevíme“

**ID:** `SYMBOL-1a6ca1b988372c6f` · **Funkce:** `127–128` · **Dekorátor:** ř. 126 · **Původní název:** `test_dia01_libre_spadlo_pod_neuplne_okno_je_nevime`

**Příprava:** Parametrizace `popis, body, cekam` ze `PRIPADY_DIA01`, 7 instancí (jeden bod a díra, hustá řada nad prahem, bod pod prahem, Dexcom po 5 min s posunem 1 s, díra 15 min, data končící ve 20. minutě, pod prahem i po díře). Skript dodá fixture [`libre`](#symbol-7a06625201ac991c).

**Požadovaný assert contract:** Funkce `_spadlo_pod` s okrajem 0 a oknem 30 min vrátí přesně očekávanou hodnotu (`None`, `False` nebo `True`; porovnání `is`).

**Meze:** Práh poklesu je ve skriptu, test ho nenastavuje ani nečte. Komentář u první trojice uvádí, že dřív vycházelo `False`; to je historie. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-7cf5a1aea3eef18c"></a>
#### 2. Simulace trendových alarmů: neúplné okno je „nevíme“

**ID:** `SYMBOL-7cf5a1aea3eef18c` · **Funkce:** `132–133` · **Dekorátor:** ř. 131 · **Původní název:** `test_dia01_trend_spadlo_pod_neuplne_okno_je_nevime`

**Příprava:** Stejných 7 instancí ze `PRIPADY_DIA01`; skript dodá fixture [`trend`](#symbol-71f10faa353398be).

**Požadovaný assert contract:** Funkce `spadlo_pod` s počátkem 0 a časem prvního bodu vrátí přesně očekávanou hodnotu.

**Meze:** Jiná signatura než u Libre (druhý a třetí argument), stejná očekávání. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-718e55c0d3ef3eef"></a>
#### 3. Výpadek senzoru po padovém alarmu není planý alarm

**ID:** `SYMBOL-718e55c0d3ef3eef` · **Funkce:** `136–153` · **Původní název:** `test_dia01_noc_vypadek_senzoru_po_varovani_neni_plany_alarm`

**Příprava:** Řada po minutách: 60 min klid 6,0 mmol/l, 16 bodů pádu od 4,95 do 4,2 mmol/l, pak díra a 6,0 od 200. do 300. minuty (helper [`_husta`](#symbol-3aeaba78107bc7a3)). `simuluj` se spustí s variantou `rate_novy_s_pojistkou` a bez cooldownu.

**Požadovaný assert contract:** Počet padových alarmů je aspoň 1, planých 0, „nevíme“ aspoň 1 a trefných 0.

**Meze:** Kolik alarmů a kdy přesně vzniknou, test nekontroluje; jde o simulační skript, ne o alarm v aplikaci. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-8ce594bbb5c3e1b3"></a>
#### 4. Varianta B rychlosti přes hodinovou díru vrátí „nevíme“

**ID:** `SYMBOL-8ce594bbb5c3e1b3` · **Funkce:** `159–161` · **Původní název:** `test_dia02_rate_b_pres_hodinovou_diru_je_nevime`

**Příprava:** Dva body: 9,0 mmol/l v čase 0 a 5,0 o 60 min později.

**Požadovaný assert contract:** Funkce `_rate_b` pro index 1 vrátí `None`.

**Meze:** Komentář uvádí dřívější hodnotu −0,0667; to je historie. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-4fdeadae0625e703"></a>
#### 5. Varianta C rychlosti přes hodinovou díru vrátí „nevíme“

**ID:** `SYMBOL-4fdeadae0625e703` · **Funkce:** `164–166` · **Původní název:** `test_dia02_rate_c_pres_hodinovou_diru_je_nevime`

**Příprava:** Šest bodů: 9,0 mmol/l v minutách 0–2 a 5,0 v minutách 60–62.

**Požadovaný assert contract:** Funkce `_rate_c` skriptu simulace rychlosti Libre pro index 5 vrátí `None`.

**Meze:** Komentář uvádí dřívější hodnotu; to je historie. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-d8b3d23f3df80330"></a>
#### 6. Varianty B a C nad souvislými daty dál počítají

**ID:** `SYMBOL-d8b3d23f3df80330` · **Funkce:** `169–173` · **Původní název:** `test_dia02_rate_b_c_normalni_data_dal_pocitaji`

**Příprava:** 12 bodů po minutách klesajících o 0,1 mmol/l z 8,0.

**Požadovaný assert contract:** Obě funkce pro index 11 vrátí přibližně −0,1 (`pytest.approx`).

**Meze:** Jednotku rychlosti (mmol/l za minutu) určuje skript; test porovnává jen číslo. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-1194ed5a718d9a6d"></a>
#### 7. Okno bodů simulace odpovídá mobilu

**ID:** `SYMBOL-1194ed5a718d9a6d` · **Funkce:** `179–185` · **Původní název:** `test_trend_okno_bodu_odpovida_mobilu_40`

**Příprava:** Čte text `mobile/lib/core/services/background_cgm_service.dart` a hledá `const maxBodu = N;`. Skript dodá fixture [`trend`](#symbol-71f10faa353398be).

**Požadovaný assert contract:** Konstanta se v mobilním zdroji najde a `OKNO_BODU` skriptu se jí rovná.

**Meze:** Hodnota 40 je jen v názvu a docstringu; test porovnává se zdrojem, ať je tam cokoli. Mobilní zdroj se zde nečetl. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-6ebc3a9c76b1bbbc"></a>
#### 8. Volba `--dnesni-appka` nastaví cooldown jako mobil

**ID:** `SYMBOL-6ebc3a9c76b1bbbc` · **Funkce:** `188–198` · **Původní název:** `test_trend_dnesni_appka_cooldown_jako_mobil`

**Příprava:** Z mobilního zdroje vyčte `_trendAlarmCooldown = Duration(minutes: N)`. Nastaví `sys.argv` s volbou `--dnesni-appka`, odstraní `SIM_COOLDOWN_MIN` a načte skript přes [`_nacti_modul`](#symbol-8e4a3616c9970a39) pod vlastním jménem.

**Požadovaný assert contract:** `COOLDOWN_MIN` skriptu je N a `COOLDOWN_KINDS` je jen `("rising",)`.

**Meze:** Mobilní zdroj se zde nečetl. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-68ba2ecc0955d039"></a>
#### 9. Bez volby simulace počítá jako dřív

**ID:** `SYMBOL-68ba2ecc0955d039` · **Funkce:** `201–204` · **Původní název:** `test_trend_bez_volby_pocita_jako_driv`

**Příprava:** Fixture [`trend`](#symbol-71f10faa353398be) (argumenty bez volby).

**Požadovaný assert contract:** `COOLDOWN_MIN` je 0 a `COOLDOWN_KINDS` je množina `rising` a `falling`.

**Meze:** Docstring odkazuje na měření z 22. 9. 2026; test kontroluje jen konstanty. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-36cdf515f7c1ed8a"></a>
#### 10. Simulace čtou živou DB jen v transakci READ ONLY

**ID:** `SYMBOL-36cdf515f7c1ed8a` · **Funkce:** `243–249` · **Dekorátor:** ř. 241–242 · **Původní název:** `test_simulace_cte_db_jen_read_only`

**Příprava:** Parametrizace dvou skriptů (2 instance). Skript se načte přes [`_nacti_modul`](#symbol-8e4a3616c9970a39), jako továrna session poslouží [`_SpySession`](#symbol-1526b3cd1518f6ed) nad skutečnou session z `database.AsyncSessionLocal`; zdroj je neexistující jméno.

**Požadovaný assert contract:** `_nacti_db` (např. `_nacti_db`) vrátí prázdný seznam a seznam stavů `SHOW transaction_read_only` u dotazu na `glucose_readings` je přesně `["on"]`.

**Meze:** Potřebuje skutečnou PostgreSQL. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-0332021de32af0b7"></a>
#### 11. Sonda event loopu zachytí blokující korutinu

**ID:** `SYMBOL-0332021de32af0b7` · **Funkce:** `268–271` · **Původní název:** `test_dia03_blokujici_korutina_je_videt`

**Příprava:** Benchmark z fixture [`bench`](#symbol-774558c36c2cd2df); [`timed`](../provoz/benchmark-reportu-90-dni.md#symbol-df26033d9333f7b5) běží nad [`_blokuje_bez_yieldu`](#symbol-fe5939a1a46d36bc) v `asyncio.run`; výstup zachytí `capsys`.

**Požadovaný assert contract:** Výsledek je 42 a `max_mezera_loopu` ve výstupu je aspoň 400 ms.

**Meze:** Závisí na skutečném čase (0,5 s spánku); test měří, nespouští aplikaci. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-5cc11e08d660ffe5"></a>
#### 12. Neblokující korutina nehlásí zaseknutí

**ID:** `SYMBOL-5cc11e08d660ffe5` · **Funkce:** `274–277` · **Původní název:** `test_dia03_neblokujici_korutina_nehlasi_zaseknuti`

**Příprava:** Totéž nad [`_ceka_slusne`](#symbol-8bb435a013d118ea) (0,3 s `asyncio.sleep`).

**Požadovaný assert contract:** Výsledek je 7 a mezera je pod 200 ms.

**Meze:** Závisí na zatížení stroje. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-9eb5b405a6179780"></a>
#### 13. Benchmark odmítne netestovací databázi

**ID:** `SYMBOL-9eb5b405a6179780` · **Funkce:** `295–297` · **Dekorátor:** ř. 294 · **Původní název:** `test_ops07_setup_env_odmitne_netestovaci_db`

**Příprava:** Parametrizace `url` ze `ODMITNOUT`, 7 instancí: jiné jméno DB, slovo „test“ jen v uživateli, hostiteli nebo parametru, parametr `database`, jméno s příponou, prázdná DB a SQLite (hodnoty se neopisují).

**Požadovaný assert contract:** [`_setup_env`](../provoz/benchmark-reportu-90-dni.md#symbol-9efaddc4f9e9d8d3) u každé vyhodí `SystemExit`.

**Meze:** Kód ukončení se nekontroluje. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-ba302726e028aea6"></a>
#### 14. Databáze `glucobite_test` projde

**ID:** `SYMBOL-ba302726e028aea6` · **Funkce:** `300–315` · **Původní název:** `test_ops07_glucobite_test_prijato`

**Příprava:** URL bez hesla na `localhost` s DB `glucobite_test`. Devět proměnných prostředí se přes `monkeypatch` nastaví na náhradní hodnotu a `sys.path` se kopíruje, aby se po testu vrátily.

**Požadovaný assert contract:** [`_proc_neni_testovaci_db`](../provoz/benchmark-reportu-90-dni.md#symbol-49c4d6625ec78afc) vrátí `None`; [`_setup_env`](../provoz/benchmark-reportu-90-dni.md#symbol-9efaddc4f9e9d8d3) nastaví `DATABASE_URL` na tuto URL. Vrácený adresář uploadu se ve `finally` smaže.

**Meze:** Ostatní nastavené proměnné test nekontroluje. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-e32839bca094e190"></a>
#### 15. Heslo v `--db` na příkazové řádce se odmítne

**ID:** `SYMBOL-e32839bca094e190` · **Funkce:** `318–320` · **Původní název:** `test_ops07_heslo_na_prikazove_radce_odmitnuto`

**Příprava:** Argument `--db` s připojovacím řetězcem obsahujícím heslo (hodnota se neopisuje).

**Požadovaný assert contract:** [`_parse`](../provoz/benchmark-reportu-90-dni.md#symbol-ef2a788d540e0266) vyhodí `SystemExit`.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-1dedfa5fe62c6094"></a>
#### 16. DB bez hesla projde a výchozí hodnota se bere z prostředí

**ID:** `SYMBOL-1dedfa5fe62c6094` · **Funkce:** `323–327` · **Původní název:** `test_ops07_db_bez_hesla_a_vychozi_z_prostredi`

**Příprava:** Argument `--db` s URL bez hesla; pak bez argumentů s `TEST_DATABASE_URL` nastaveným na řetězec s heslem (hodnota se neopisuje).

**Požadovaný assert contract:** První výsledek končí `/glucobite_test`; bez argumentu je `db` přesně hodnota proměnné `TEST_DATABASE_URL`.

**Meze:** Test nekontroluje, zda heslo z proměnné prostředí projde jinou kontrolou. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-2ab48e88466de515"></a>
#### 17. Načtení simulace nenechá `/app` v `sys.path`

**ID:** `SYMBOL-2ab48e88466de515` · **Funkce:** `336–347` · **Dekorátor:** ř. 335 · **Původní název:** `test_nacteni_simulace_nenecha_app_v_sys_path`

**Příprava:** Parametrizace dvou skriptů (2 instance). Ověří, že zdroj skriptu stále obsahuje `sys.path.insert(0, "/app")`, uloží kopii `sys.path` a načte skript přes [`_nacti_modul`](#symbol-8e4a3616c9970a39).

**Požadovaný assert contract:** `sys.path` je po načtení shodný s předchozím a `/app` v něm není, pokud tam nebyl už předtím.

**Meze:** Docstring uvádí, že na kódu před 27. 9. 2026 test padal; to je historie. Vazba: bez CALC karty (případ kontroluje diagnostický skript nebo benchmark, ne produkční výpočet alarmu).

<a id="symbol-d4de3e35091e4b30"></a>
#### 18. Balík `services` se bere z testované kopie backendu

**ID:** `SYMBOL-d4de3e35091e4b30` · **Funkce:** `350–355` · **Původní název:** `test_services_se_bere_z_testovane_kopie`

**Příprava:** Import `services` a cesta `backend/` odvozená od polohy testu.

**Požadovaný assert contract:** První položka `services.__path__` je `backend/services`.

**Meze:** Kontroluje jen pořadí cest namespace balíku v daném procesu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-diagnostika-skripty-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_diagnostika_skripty_2026_09_2x.py` · **Umístění:** `1–355` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje nálezy DIA01, DIA02, DIA03 a OPS07 a požadavek, aby diagnostické simulace četly živou DB jen v transakci READ ONLY. Importuje `asyncio`, `importlib.util`, `re`, `sys`, `time`, `Path`, `pytest` a `text` ze SQLAlchemy. Konstanty `KOREN`, `DIAG`, `BENCH` (cesty odvozené od polohy testu), `T0`, `PRIPADY_DIA01` (7 trojic), `_MEZERA` (regulární výraz) a `ODMITNOUT` (7 řetězců) nemají vlastní identitu. Nemá `pytestmark`; jediný asynchronní případ má značku `asyncio`. Pět případů je parametrizovaných (7, 7, 2, 7 a 2 instance).

<a id="symbol-8e4a3616c9970a39"></a>
#### `_nacti_modul`

**ID:** `SYMBOL-8e4a3616c9970a39` · **Umístění:** `44–67` · **Role:** pomocná definice

Vstupy: cesta ke skriptu a jméno modulu. Uloží kopii `sys.path`, načte skript přes `importlib.util.spec_from_file_location` a `exec_module` a ve `finally` vrátí `sys.path` na původní obsah; vrátí modul. Docstring popisuje incident z 27. 9. 2026 s cestou `/app`. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 8, 10, 17); dále helpery [`bench`](#symbol-774558c36c2cd2df), [`libre`](#symbol-7a06625201ac991c), [`trend`](#symbol-71f10faa353398be).

<a id="symbol-7a06625201ac991c"></a>
#### `libre`

**ID:** `SYMBOL-7a06625201ac991c` · **Umístění:** `71–75` · **Role:** pomocná definice

Fixture: nastaví `sys.argv`, odstraní dvě proměnné `SIM_…` a vrátí skript simulace rychlosti Libre načtený [`_nacti_modul`](#symbol-8e4a3616c9970a39). Jménem ji žádají případy 1, 4, 5 a 6.

<a id="symbol-71f10faa353398be"></a>
#### `trend`

**ID:** `SYMBOL-71f10faa353398be` · **Umístění:** `79–84` · **Role:** pomocná definice

Fixture: totéž pro simulaci trendových alarmů (odstraní i `SIM_WINDOW`). Jménem ji žádají případy 2, 3, 7 a 9.

<a id="symbol-774558c36c2cd2df"></a>
#### `bench`

**ID:** `SYMBOL-774558c36c2cd2df` · **Umístění:** `88–89` · **Role:** pomocná definice

Fixture: vrátí benchmark `bench_report_90d.py` načtený [`_nacti_modul`](#symbol-8e4a3616c9970a39). Jménem ji žádají případy 11 až 16.

<a id="symbol-d5020311695d659c"></a>
#### `_rada`

**ID:** `SYMBOL-d5020311695d659c` · **Umístění:** `92–94` · **Role:** pomocná definice

Vstup: dvojice (minuty od `T0`, hodnota). Vrátí seznam dvojic (čas, hodnota). Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 3, 4, 5, 6); dále deklarace modulu na ř. 113, 114, 115, 120, 121, 122.

<a id="symbol-3aeaba78107bc7a3"></a>
#### `_husta`

**ID:** `SYMBOL-3aeaba78107bc7a3` · **Umístění:** `97–103` · **Role:** pomocná definice

Vstupy: od, do, krok v minutách a hodnota. Vrátí dvojice (minuta, hodnota) s krokem včetně horní meze. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 3); dále deklarace modulu na ř. 114, 120, 121.

<a id="symbol-1526b3cd1518f6ed"></a>
#### `_SpySession`

**ID:** `SYMBOL-1526b3cd1518f6ed` · **Umístění:** `210–238` · **Role:** pomocná definice

Třída obalující skutečnou session: u dotazu, jehož text obsahuje `glucose_readings`, zjistí `SHOW transaction_read_only` a hodnotu uloží do `stavy`. Volání instance vrátí ji samu, takže poslouží jako továrna session. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 10).

<a id="symbol-65e0b83334da2712"></a>
#### `_SpySession.__init__` (vnořená funkce)

**ID:** `SYMBOL-65e0b83334da2712` · **Umístění:** `214–218` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

Importuje `database`, uloží `AsyncSessionLocal` jako továrnu a založí prázdný seznam `stavy`.

<a id="symbol-31b9990b633fd4f3"></a>
#### `_SpySession.__call__` (vnořená funkce)

**ID:** `SYMBOL-31b9990b633fd4f3` · **Umístění:** `220–221` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

Vrátí instanci samu.

<a id="symbol-103a054e6c512ea9"></a>
#### `_SpySession.__aenter__` (vnořená funkce)

**ID:** `SYMBOL-103a054e6c512ea9` · **Umístění:** `223–226` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

Vytvoří skutečnou session, vstoupí do ní a vrátí obal.

<a id="symbol-e41a834e94afa504"></a>
#### `_SpySession.__aexit__` (vnořená funkce)

**ID:** `SYMBOL-e41a834e94afa504` · **Umístění:** `228–229` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

Předá ukončení skutečné session.

<a id="symbol-8ab743a15f53f276"></a>
#### `_SpySession.execute` (vnořená funkce)

**ID:** `SYMBOL-8ab743a15f53f276` · **Umístění:** `231–235` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

U dotazu na `glucose_readings` nejdřív zapíše stav READ ONLY transakce, pak dotaz předá skutečné session.

<a id="symbol-282554600eee6d8c"></a>
#### `_SpySession.rollback` (vnořená funkce)

**ID:** `SYMBOL-282554600eee6d8c` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [`_SpySession`](#symbol-1526b3cd1518f6ed)

Předá rollback skutečné session.

<a id="symbol-fe5939a1a46d36bc"></a>
#### `_blokuje_bez_yieldu`

**ID:** `SYMBOL-fe5939a1a46d36bc` · **Umístění:** `258–260` · **Role:** pomocná definice

Korutina, která synchronně spí 0,5 s (`time.sleep`) bez `await` a vrátí 42. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 11).

<a id="symbol-8bb435a013d118ea"></a>
#### `_ceka_slusne`

**ID:** `SYMBOL-8bb435a013d118ea` · **Umístění:** `263–265` · **Role:** pomocná definice

Korutina s `await asyncio.sleep(0.3)`, vrátí 7. Podle výskytu jména ve zdroji ho používá 1 z 18 případů modulu (č. 12).

## Modul 2: `test_dnd_unknown_2026_09_21b.py`

**Zdroj:** `backend/tests/test_dnd_unknown_2026_09_21b.py`

Serverový modul C2 (21. 9. 2026) hlídá důvod `dnd_unknown` ve funkci [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099): když telefon neřekne, zda hypo alarm přebíjí režim Nerušit (`dnd_bypass_active` je `None` nebo chybí), přibude důvod `dnd_unknown` a stav `unknown`, který nesmí být horší než `degraded`. Na úrovni modulu nastaví `setdefault` čtyř proměnných prostředí (hodnoty se neopisují) a importuje `STATE_ORDER`, [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6) a [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099). Tep skládá [`_healthy_hb`](#symbol-6576eb7d1f8818d5), vyhodnocení [`_evaluate`](#symbol-193c455808ea9b11). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture conftestu se podle [přijaté reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md) uplatní i zde. Případy jsou synchronní, bez `pytestmark`.

### Dohledatelné test cases

<a id="symbol-140c806857cd28e4"></a>
#### 1. `None` u Nerušit dá důvod `dnd_unknown` a stav `unknown`

**ID:** `SYMBOL-140c806857cd28e4` · **Funkce:** `80–88` · **Původní název:** `test_none_dava_dnd_unknown_a_stav_unknown`

**Příprava:** Zdravý tep z [`_healthy_hb`](#symbol-6576eb7d1f8818d5) v 1:00 UTC 21. 9. 2026 s `dnd_bypass_active=None`; vyhodnocení [`_evaluate`](#symbol-193c455808ea9b11).

**Požadovaný assert contract:** Důvody obsahují `dnd_unknown`, stav je `unknown` a `permissions.dnd_bypass_active` zůstane `None`.

**Meze:** Ostatní důvody se nekontrolují. Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

<a id="symbol-87f68958c0c0a015"></a>
#### 2. Chybějící klíč se chová jako `None`

**ID:** `SYMBOL-87f68958c0c0a015` · **Funkce:** `91–98` · **Původní název:** `test_chybejici_klic_se_chova_jako_none`

**Příprava:** Zdravý tep bez klíče `dnd_bypass_active`.

**Požadovaný assert contract:** Důvody obsahují `dnd_unknown` a stav je `unknown`.

**Meze:** Jen jedna kombinace dat. Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

<a id="symbol-76cccd889a768745"></a>
#### 3. `dnd_unknown` není kritický ani degradovaný stav

**ID:** `SYMBOL-76cccd889a768745` · **Funkce:** `101–108` · **Původní název:** `test_dnd_unknown_neni_kriticky_ani_degraded`

**Příprava:** Zdravý tep s `dnd_bypass_active=None`.

**Požadovaný assert contract:** Stav není `degraded` ani `critical` a v `STATE_ORDER` je `unknown` před `degraded`.

**Meze:** Docstring zdůvodňuje, proč „nevíme“ nesmí budit; test kontroluje jen pořadí a stav. Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

<a id="symbol-d976aec0f400fbe0"></a>
#### 4. `False`, `None` a `True` dají tři různé výsledky

**ID:** `SYMBOL-d976aec0f400fbe0` · **Funkce:** `111–125` · **Původní název:** `test_false_a_none_se_nepletou`

**Příprava:** Tři tepy s `dnd_bypass_active` `False`, `None` a `True`.

**Požadovaný assert contract:** `False`: důvod `dnd_may_silence` bez `dnd_unknown` a stav `degraded`. `None`: `dnd_unknown` bez `dnd_may_silence`. `True`: žádný z obou důvodů a stav `ok`.

**Meze:** Stav u `None` se zde nekontroluje (viz případ 1). Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

<a id="symbol-8ee98dd6f5c1be66"></a>
#### 5. Skutečný nález vyhraje nad „nevíme“

**ID:** `SYMBOL-8ee98dd6f5c1be66` · **Funkce:** `128–137` · **Původní název:** `test_skutecny_nalez_vyhraje_nad_unknown`

**Příprava:** Tep s `dnd_bypass_active=None` a `perm_notifications=False`.

**Požadovaný assert contract:** Stav je `critical` a důvody obsahují `notifications_denied` i `dnd_unknown`.

**Meze:** Jen jedna kombinace nálezů. Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

<a id="symbol-804e69a7d6f064e2"></a>
#### 6. Tep bez údajů dá stav `unknown`

**ID:** `SYMBOL-804e69a7d6f064e2` · **Funkce:** `140–151` · **Původní název:** `test_vsechny_unknown_duvody_maji_stejny_vzor`

**Příprava:** Tep jen s časem příjmu před 5 min, bez dalších klíčů.

**Požadovaný assert contract:** Mezi důvody končícími `_unknown` jsou aspoň `monitoring_unknown` a `dnd_unknown` a stav je přesně `unknown`.

**Meze:** Docstring mluví o každém důvodu `*_unknown`; test kontroluje jen přítomnost dvou jmenovaných a výsledný stav. Vazba: bez CALC karty (přijatá karta pro stav Nerušit v dohledu pacienta není; případ kontroluje důvody a stav, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-dnd-unknown-2026-09-21b"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dnd_unknown_2026_09_21b.py` · **Umístění:** `1–156` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje chybějící důvod pro `None` u Nerušit a vzor `monitoring_unknown`. Na úrovni modulu nastaví `setdefault` pro `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (hodnoty se neopisují), importuje ze `services.patient_ops_service` `STATE_ORDER`, `Thresholds` a `evaluate_patient`. Konstanta `TH` (výchozí prahy) nemá vlastní identitu. Nemá `pytestmark` ani asynchronní či parametrizované případy.

<a id="symbol-149e671c5349cb66"></a>
#### `_utc`

**ID:** `SYMBOL-149e671c5349cb66` · **Umístění:** `39–40` · **Role:** pomocná definice

Vstup: složky data a času. Vrátí čas v UTC. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

<a id="symbol-6576eb7d1f8818d5"></a>
#### `_healthy_hb`

**ID:** `SYMBOL-6576eb7d1f8818d5` · **Umístění:** `43–62` · **Role:** pomocná definice

Vstupy: čas a přepisy. Vrátí zdravý tep (příjem před 5 min, monitoring a služba v popředí běží, zdroj Dexcom, žádná selhání, pojistka ozbrojená na 40 min, všechna oprávnění včetně Nerušit `True`, hypo alarm zapnutý) doplněný o přepisy. Podle výskytu jména ve zdroji ho používá 5 ze 6 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-b301738d81e071a9"></a>
#### `_series`

**ID:** `SYMBOL-b301738d81e071a9` · **Umístění:** `65–66` · **Role:** pomocná definice

Vstupy: konec, minuty zpět a krok (5 min). Vrátí časy od konce zpět. Podle výskytu jména ve zdroji ho žádný ze 6 případů modulu nevolá přímo; používá ho helper [`_evaluate`](#symbol-193c455808ea9b11).

<a id="symbol-193c455808ea9b11"></a>
#### `_evaluate`

**ID:** `SYMBOL-193c455808ea9b11` · **Umístění:** `69–77` · **Role:** pomocná definice

Vstupy: čas a tep. Zavolá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) se štítkem „P-x“, CGM před 4 min, nočními časy za 180 min z [`_series`](#symbol-b301738d81e071a9) a prahy `TH`. Podle výskytu jména ve zdroji ho používá všech 6 případů modulu.

## Modul 3: `test_dohled_nelze_lhat_zelene_2026_09_07.py`

**Zdroj:** `backend/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py`

Serverový modul (7. 9. 2026) hlídá tři díry popsané v docstringu: obálku karty [`get_ingest_health`](../dohled/server-ingest-chyby.md#symbol-c6ea47be12b0419d) bez falešného stavu `ok`, watchdog toku dat Oury [`_check_oura_ingest_health`](../backend/oura-sber.md#symbol-b36a9fbb8af24e3f) a marker `errors` v [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320). Falešnou databázi s frontou odpovědí tvoří [`_FakeDb`](#symbol-54af8fbbe0ca77e3) a [`_Result`](#symbol-8a8bb8bb4e95b5ce); watchdog volá [`_tick`](#symbol-e9ec7913bc58ca0b), zachycené chyby loggeru sbírá fixture [`log`](#symbol-8879c40a9b5ecb40) přes třídu [`_Log`](#symbol-160846d7644c20eb) a stav watchdogu čistí automatická fixture [`_clean_watchdog_state`](#symbol-87a24a85fe068558). Na úrovni modulu nastaví `setdefault` dvou proměnných prostředí (hodnoty se neopisují). Docstring uvádí, že nic z toho nesahá na dávku, IOB ani alarmy. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture conftestu se podle [přijaté reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md) uplatní i zde. Tři asynchronní případy mají `@pytest.mark.asyncio`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-87d39a5de1fc77b2"></a>
#### 1. Pod prahem u všech zdrojů je obálka „potlačeno“, ne `ok`

**ID:** `SYMBOL-87d39a5de1fc77b2` · **Funkce:** `99–125` · **Dekorátor:** ř. 98 · **Zmrazený rozsah (historie):** `99–123` · **Původní název:** `test_obalka_je_suppressed_kdyz_jsou_pod_prahem_vsechny_zdroje`

**Příprava:** `AGGREGATE_K_SUPPRESSION` se zapne přes `monkeypatch`. [`_FakeDb`](#symbol-54af8fbbe0ca77e3) má 2 aktivní účty, prázdný registr a 6 odpovědí zdrojů po dvou řádcích ([`_rows`](#symbol-f836cd937ec18d8e)).

**Požadovaný assert contract:** Stav obálky [`get_ingest_health`](../dohled/server-ingest-chyby.md#symbol-c6ea47be12b0419d) je `STATE_SUPPRESSED` s důvodem `cohort_below_k`; zdrojů je 6, každý má stav potlačeno, `connected_users` je `None` a klíč `fresh_pct` chybí.

**Meze:** Docstring mluví o pěti zdrojích, kód podle komentáře z 27. 10. 2026 počítá šest (přibyl `syai`); platí kód. Hodnota prahu se nečte. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-5e010295ccc178d8"></a>
#### 2. Jeden zdroj nad prahem nechá obálku `ok`

**ID:** `SYMBOL-5e010295ccc178d8` · **Funkce:** `129–144` · **Dekorátor:** ř. 128 · **Zmrazený rozsah (historie):** `127–142` · **Původní název:** `test_obalka_zustava_ok_kdyz_je_aspon_jeden_zdroj_nad_prahem`

**Příprava:** Potlačení zapnuto; 6 aktivních účtů, prázdný registr, odpovědi zdrojů: první 6 řádků a další čtyři po 2 řádcích (5 odpovědí).

**Požadovaný assert contract:** Obálka je `STATE_OK` bez klíče `reason`; `dexcom` je `ok` s 6 připojenými a `oura` je potlačený.

**Meze:** Docstring píše „zbytek 2“, fronta ale obsahuje odpovědi jen pro pět zdrojů, zatímco karta má podle případu 1 šest řádků; jak dopadne šestý zdroj, test nekontroluje (platí kód). Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-c8d4536c41248e5e"></a>
#### 3. Bez aktivních účtů karta nevrací falešnou nulu

**ID:** `SYMBOL-c8d4536c41248e5e` · **Funkce:** `148–174` · **Dekorátor:** ř. 147 · **Zmrazený rozsah (historie):** `146–172` · **Původní název:** `test_bez_aktivnich_uctu_se_nevraci_falesna_nula`

**Příprava:** [`_FakeDb`](#symbol-54af8fbbe0ca77e3) bez účtů a bez odpovědí zdrojů.

**Požadovaný assert contract:** Žádný řádek nemá stav `ok`. Řádek `unknown` má `connected_users` `None`, jiný řádek musí být `not_configured` s nulou připojených; žádný řádek nemá `fresh_pct` ani `median_staleness_seconds`.

**Meze:** Který zdroj skončí v které větvi, test neurčuje. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-549e58184f27b25a"></a>
#### 4. „Completed“ s nulou řádků je pro watchdog ticho

**ID:** `SYMBOL-549e58184f27b25a` · **Funkce:** `212–228` · **Zmrazený rozsah (historie):** `210–226` · **Původní název:** `test_completed_s_nulou_radku_je_pro_watchdog_ticho`

**Příprava:** Výsledek Oury se stavem `completed` a nulou u čtyř druhů dat; [`_tick`](#symbol-e9ec7913bc58ca0b) v čase `_T0`, za 24 h a za 49 h.

**Požadovaný assert contract:** Po 24 h není žádná chyba; po 49 h je právě jedna s událostí `wearables.oura.ingest_stale`, `user_id` 1, `stale_sec` aspoň 48 h a `last_status` `completed`.

**Meze:** Přesný práh mezi 24 a 49 h se nekontroluje. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-385017dfb7cf686a"></a>
#### 5. Zapsané řádky vynulují hodiny watchdogu

**ID:** `SYMBOL-385017dfb7cf686a` · **Funkce:** `231–238` · **Zmrazený rozsah (historie):** `229–236` · **Původní název:** `test_zapsane_radky_hodiny_resetuji`

**Příprava:** Prázdný výsledek v `_T0`, výsledek s řádky po 40 h, prázdný po 60 h.

**Požadovaný assert contract:** Žádná chyba se nezaloguje.

**Meze:** Komentář: od posledního zápisu uběhlo jen 20 h. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-81a1356053696700"></a>
#### 6. Kdo Ouru nemá, watchdog nebudí

**ID:** `SYMBOL-81a1356053696700` · **Funkce:** `241–247` · **Zmrazený rozsah (historie):** `239–245` · **Původní název:** `test_kdo_ouru_nema_nebudi_nikdy`

**Příprava:** Výsledek `error` s důvodem `not_connected` v pěti tikách 0–96 h.

**Požadovaný assert contract:** Žádná chyba.

**Meze:** Jen tento důvod. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-01059fbd49febce9"></a>
#### 7. Výjimka se počítá jako „nic nepřiteklo“

**ID:** `SYMBOL-01059fbd49febce9` · **Funkce:** `250–257` · **Zmrazený rozsah (historie):** `248–255` · **Původní název:** `test_vyjimka_se_pocita_jako_neteklo`

**Příprava:** Výsledek `exception` v `_T0` a po 49 h.

**Požadovaný assert contract:** Právě jedna chyba s `last_status` `exception`.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-bf5d7902b7b08efb"></a>
#### 8. Brzda nezaloguje řádek při každém tiku

**ID:** `SYMBOL-bf5d7902b7b08efb` · **Funkce:** `260–268` · **Zmrazený rozsah (historie):** `258–266` · **Původní název:** `test_throttle_nedela_radek_pri_kazdem_tiku`

**Příprava:** Prázdný výsledek v `_T0`, pak v 49, 55 a 59 h a nakonec v 62 h.

**Požadovaný assert contract:** Po 59 h je právě jedna chyba, po 62 h dvě.

**Meze:** Komentář uvádí 12h brzdu; délku test dokládá jen těmito body. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-7573ed639dc88254"></a>
#### 9. První tik po restartu nevystřelí

**ID:** `SYMBOL-7573ed639dc88254` · **Funkce:** `271–276` · **Zmrazený rozsah (historie):** `269–274` · **Původní název:** `test_prvni_tik_po_restartu_nevystreli`

**Příprava:** Jeden tik s nulou řádků.

**Požadovaný assert contract:** Žádná chyba a uživatel 1 je v `_last_oura_rows`.

**Meze:** Jen první tik. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-8a21f51ecb784425"></a>
#### 10. Vynechání kvůli cooldownu nemění referenci

**ID:** `SYMBOL-8a21f51ecb784425` · **Funkce:** `279–287` · **Zmrazený rozsah (historie):** `277–285` · **Původní název:** `test_cooldown_se_nepocita_ani_tak_ani_tak`

**Příprava:** Tik se 3 řádky, pak za 6 h výsledek `skipped` s důvodem cooldownu.

**Požadovaný assert contract:** Reference uživatele 1 v `_last_oura_rows` se nezmění a chyba není.

**Meze:** Jen jeden výsledek `skipped`. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-e119414d006120c8"></a>
#### 11. Počítání řádků ignoruje nesmyslné hodnoty

**ID:** `SYMBOL-e119414d006120c8` · **Funkce:** `290–295` · **Zmrazený rozsah (historie):** `288–293` · **Původní název:** `test_pocitani_radku_ignoruje_nesmyslne_hodnoty`

**Příprava:** Pět slovníků výsledku.

**Požadovaný assert contract:** [`_oura_rows_written`](../backend/oura-sber.md#symbol-f874c3a65ce713ef) vrátí 5 pro 3 + 2 řádky a 0 pro chybějící počty, `True`, `None` a řetězec „7“.

**Meze:** Jen tyto vstupy. Vazba: bez CALC karty (případ kontroluje watchdog toku dat Oury, ne glykemický výpočet).

<a id="symbol-dd11f2901b2366cb"></a>
#### 12. Marker `errors` je v seznamu varování

**ID:** `SYMBOL-dd11f2901b2366cb` · **Funkce:** `302–304` · **Zmrazený rozsah (historie):** `300–302` · **Původní název:** `test_marker_errors_je_v_seznamu`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `_WARNING_ERROR_MARKERS` obsahuje `errors` i `error`.

**Meze:** Kontrola konstanty. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-82dff18e0d4bc4f3"></a>
#### 13. Selhání Oury ze scheduleru doteče do sběru chyb

**ID:** `SYMBOL-82dff18e0d4bc4f3` · **Funkce:** `317–324` · **Zmrazený rozsah (historie):** `315–322` · **Původní název:** `test_selhani_oury_ze_scheduleru_doteče_do_errors`

**Příprava:** Varování `wearables.oura.done` z loggeru `tasks.wearables_sync` s klíčem `errors`; [`_captured`](#symbol-c03b6bd89ab4ce82).

**Požadovaný assert contract:** Zachytí se právě jedna událost.

**Meze:** Obsah zachycené události se nekontroluje. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-c90c6e89a58da9f9"></a>
#### 14. Částečná synchronizace Oury doteče do sběru chyb

**ID:** `SYMBOL-c90c6e89a58da9f9` · **Funkce:** `327–334` · **Zmrazený rozsah (historie):** `325–332` · **Původní název:** `test_partial_sync_oury_doteče_do_errors`

**Příprava:** Varování `oura.sync_partial` z `services.oura_sync_service` s klíčem `errors`.

**Požadovaný assert contract:** Zachytí se právě jedna událost.

**Meze:** Tvar podle docstringu odpovídá produkčnímu logu; to se zde nečetlo. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-c5f57ea4ea17282e"></a>
#### 15. Běžné provozní varování se dál nesbírá

**ID:** `SYMBOL-c5f57ea4ea17282e` · **Funkce:** `337–343` · **Zmrazený rozsah (historie):** `335–341` · **Původní název:** `test_bezne_provozni_varovani_se_dal_nesbira`

**Příprava:** Varování `libre_sync.skip_locked` bez klíče `errors`.

**Požadovaný assert contract:** Nic se nezachytí.

**Meze:** Jen tento tvar. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-daadf526b658e12c"></a>
#### 16. `telemetry=False` přebije nový marker

**ID:** `SYMBOL-daadf526b658e12c` · **Funkce:** `346–352` · **Zmrazený rozsah (historie):** `344–350` · **Původní název:** `test_odhlaseni_z_telemetrie_dal_funguje`

**Příprava:** Varování s klíčem `errors` a `telemetry` `False`.

**Požadovaný assert contract:** Nic se nezachytí.

**Meze:** Jen tento tvar. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-dohled-nelze-lhat-zelene-2026-09-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dohled_nelze_lhat_zelene_2026_09_07.py` · **Umístění:** `1–352` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje tři díry z 1.–4. 9. 2026 (obálka `ok`, chybějící detekce toku dat Oury, marker `errors`) a uvádí běh přes `pytest`. Na úrovni modulu nastaví `setdefault` pro `DATABASE_URL` a `JWT_SECRET_KEY` (hodnoty se neopisují) a importuje `admin_dashboard_service` jako `ads`, `tasks.wearables_sync` jako `ws` a `utils.logging_telemetry` jako `tel`. Konstanta `_T0` (1. 9. 2026 6:00 UTC) nemá vlastní identitu. Nemá `pytestmark` ani parametrizované případy; tři asynchronní případy mají značku `asyncio`.

<a id="symbol-8a8bb8bb4e95b5ce"></a>
#### `_Result`

**ID:** `SYMBOL-8a8bb8bb4e95b5ce` · **Umístění:** `50–58` · **Role:** pomocná definice

Výsledek falešné DB: drží řádky, `scalars()` vrátí sebe a `all()` řádky. Podle výskytu jména ve zdroji ho žádný ze 16 případů modulu nevolá přímo; používá ho helper [`_FakeDb`](#symbol-54af8fbbe0ca77e3).

<a id="symbol-0faed843e0ae190d"></a>
#### `_Result.__init__` (vnořená funkce)

**ID:** `SYMBOL-0faed843e0ae190d` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-8a8bb8bb4e95b5ce)

Uloží řádky.

<a id="symbol-8de57fcf79181caa"></a>
#### `_Result.scalars` (vnořená funkce)

**ID:** `SYMBOL-8de57fcf79181caa` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-8a8bb8bb4e95b5ce)

Vrátí sebe.

<a id="symbol-b5ca41bed8f8fcb0"></a>
#### `_Result.all` (vnořená funkce)

**ID:** `SYMBOL-b5ca41bed8f8fcb0` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-8a8bb8bb4e95b5ce)

Vrátí uložené řádky.

<a id="symbol-54af8fbbe0ca77e3"></a>
#### `_FakeDb`

**ID:** `SYMBOL-54af8fbbe0ca77e3` · **Umístění:** `61–90` · **Role:** pomocná definice

Falešná `AsyncSession` s frontou odpovědí: aktivní účty, registr vlastníků pro Ouru a Garmin a pak odpovědi zdrojů. Docstring: hlídá tvar odpovědi, ne SQL. Podle výskytu jména ve zdroji ho používají 3 ze 16 případů modulu (č. 1, 2, 3).

<a id="symbol-22af82a3ba689e03"></a>
#### `_FakeDb.__init__` (vnořená funkce)

**ID:** `SYMBOL-22af82a3ba689e03` · **Umístění:** `68–80` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-54af8fbbe0ca77e3)

Vstupy: aktivní účty, řádky po zdrojích a volitelně vlastníci. Sestaví frontu [`_Result`](#symbol-8a8bb8bb4e95b5ce): účty, vlastníci Oury, vlastníci Garminu, řádky zdrojů. Komentář popisuje pořadí dotazů registru z 9. 9. 2026.

<a id="symbol-dc4a36f958044c0a"></a>
#### `_FakeDb.execute` (vnořená funkce)

**ID:** `SYMBOL-dc4a36f958044c0a` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-54af8fbbe0ca77e3)

Odebere a vrátí první odpověď fronty (při prázdné frontě vyhodí `IndexError` seznamu).

<a id="symbol-f7075fbceed90293"></a>
#### `_FakeDb.begin_nested` (vnořená funkce)

**ID:** `SYMBOL-f7075fbceed90293` · **Umístění:** `85–90` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-54af8fbbe0ca77e3)

Vrátí prázdný asynchronní kontext z vnořené [`_FakeDb.begin_nested._cm`](#symbol-45951c4a529b0d01) místo savepointu.

<a id="symbol-45951c4a529b0d01"></a>
#### `_FakeDb.begin_nested._cm` (vnořená funkce)

**ID:** `SYMBOL-45951c4a529b0d01` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb.begin_nested`](#symbol-f7075fbceed90293)

Asynchronní kontextový manažer (`asynccontextmanager`), který jen jednou předá řízení.

<a id="symbol-f836cd937ec18d8e"></a>
#### `_rows`

**ID:** `SYMBOL-f836cd937ec18d8e` · **Umístění:** `93–95` · **Role:** pomocná definice

Vstupy: počet a stáří (300 s). Vrátí dvojice (id účtu, čas posledního příjmu). Podle výskytu jména ve zdroji ho používají 2 ze 16 případů modulu (č. 1, 2).

<a id="symbol-87a24a85fe068558"></a>
#### `_clean_watchdog_state`

**ID:** `SYMBOL-87a24a85fe068558` · **Umístění:** `182–187` · **Zmrazený rozsah (historie):** `180–185` · **Role:** pomocná definice

Automatická fixture: před a po případu vyprázdní `_last_oura_rows` a `_last_oura_stale_log` modulu `wearables_sync`. Platí pro případy modulu bez vyžádání jménem.

<a id="symbol-160846d7644c20eb"></a>
#### `_Log`

**ID:** `SYMBOL-160846d7644c20eb` · **Umístění:** `190–195` · **Zmrazený rozsah (historie):** `188–193` · **Role:** pomocná definice

Náhrada loggeru: metoda `error` ukládá dvojice (událost, klíčové argumenty). Podle výskytu jména ve zdroji ho žádný ze 16 případů modulu nevolá přímo; používá ho helper [`log`](#symbol-8879c40a9b5ecb40).

<a id="symbol-7102e39658e0cb44"></a>
#### `_Log.__init__` (vnořená funkce)

**ID:** `SYMBOL-7102e39658e0cb44` · **Umístění:** `191–192` · **Zmrazený rozsah (historie):** `189–190` · **Role:** pomocná definice · **Vlastník:** [`_Log`](#symbol-160846d7644c20eb)

Založí prázdný seznam `errors`.

<a id="symbol-3b1a9f7f55fd853f"></a>
#### `_Log.error` (vnořená funkce)

**ID:** `SYMBOL-3b1a9f7f55fd853f` · **Umístění:** `194–195` · **Zmrazený rozsah (historie):** `192–193` · **Role:** pomocná definice · **Vlastník:** [`_Log`](#symbol-160846d7644c20eb)

Připojí událost a argumenty do `errors`.

<a id="symbol-8879c40a9b5ecb40"></a>
#### `log`

**ID:** `SYMBOL-8879c40a9b5ecb40` · **Umístění:** `199–202` · **Zmrazený rozsah (historie):** `197–200` · **Role:** pomocná definice

Fixture: nahradí `ws.logger.error` metodou instance [`_Log`](#symbol-160846d7644c20eb) a instanci vrátí. Jménem ji žádají případy 4 až 10.

<a id="symbol-e9ec7913bc58ca0b"></a>
#### `_tick`

**ID:** `SYMBOL-e9ec7913bc58ca0b` · **Umístění:** `208–209` · **Zmrazený rozsah (historie):** `206–207` · **Role:** pomocná definice

Vstupy: výsledek synchronizace a čas. Zavolá [`_check_oura_ingest_health`](../backend/oura-sber.md#symbol-b36a9fbb8af24e3f) pro uživatele 1. Podle výskytu jména ve zdroji ho používá 7 ze 16 případů modulu (č. 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-c03b6bd89ab4ce82"></a>
#### `_captured`

**ID:** `SYMBOL-c03b6bd89ab4ce82` · **Umístění:** `307–314` · **Zmrazený rozsah (historie):** `305–312` · **Role:** pomocná definice

Vstupy: `monkeypatch`, úroveň a slovník události. Třemi lambdami nahradí zachycení události, zapnutí telemetrie a sběr varování, zavolá [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) nad kopií slovníku a vrátí seznam zachycených dvojic. Podle výskytu jména ve zdroji ho používají 4 ze 16 případů modulu (č. 13, 14, 15, 16).

## Modul 4: `test_dohled_uloh_2026_09_25.py`

**Zdroj:** `backend/tests/test_dohled_uloh_2026_09_25.py`

Serverový modul V1-G2 (25. 9. 2026) hlídá SECOPS15: smyčky [`schedule_proactive_alerts_monitor`](../backend/alerty-server.md#symbol-d08963109620433a) a [`schedule_recalc_monitor`](../backend/prepocty-monitory.md#symbol-f9dc965e6729fa6c) nesmějí po chybě pacienta hlásit úspěch a [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) nad prázdným snapshotem vrací `unknown`; a SECOPS09: [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) počítá stáří CGM jen ze senzorových řádků. Jeden tik smyčky bez databáze připraví [`_jeden_tik`](#symbol-0056cd42be1930a4) (falešná session [`_Ctx`](#symbol-ec7d38a20682f3aa) a [`_FalesnaDb`](#symbol-94b0a0a9d3988586) s uživateli 1, 2 a 3, zámek [`_zamek`](#symbol-35a8413277c3c096)); registr úloh čistí automatická fixture [`_registr`](#symbol-0d3d2610a28488cb) přes [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-b9b582b350a4daf3). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případy nemají značku `asyncio`; spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-988fab121e03883c"></a>
#### 1. Selhání všech pacientů v proaktivní smyčce je vidět

**ID:** `SYMBOL-988fab121e03883c` · **Funkce:** `98–111` · **Původní název:** `test_secops15_proactive_selhani_vsech_je_videt`

**Příprava:** Jeden tik [`_jeden_tik`](#symbol-0056cd42be1930a4); `_evaluate_user` nahradí vnořená [`test_secops15_proactive_selhani_vsech_je_videt._vybuch`](#symbol-a3802324095611ec), která vždy vyhodí výjimku.

**Požadovaný assert contract:** Po [`schedule_proactive_alerts_monitor`](../backend/alerty-server.md#symbol-d08963109620433a) má úloha `TASK_PROACTIVE` aspoň jedno po sobě jdoucí selhání, nula úspěchů a položka souhrnu [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) nemá stav `ok`.

**Meze:** Přesný stav položky se nekontroluje. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-5fd260172ddce806"></a>
#### 2. Chyba jednoho pacienta neukradne běh ostatním

**ID:** `SYMBOL-5fd260172ddce806` · **Funkce:** `114–130` · **Původní název:** `test_secops15_proactive_jeden_vadny_neukradne_beh_ostatnim`

**Příprava:** Vnořená [`test_secops15_proactive_jeden_vadny_neukradne_beh_ostatnim._hodnoceni`](#symbol-286f28dd9c391062) zapisuje pořadí a u pacienta 2 vyhodí výjimku.

**Požadovaný assert contract:** Proběhnou pacienti 1, 2 a 3 v tomto pořadí a úloha má právě 1 po sobě jdoucí selhání.

**Meze:** Počet úspěchů se nekontroluje. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-10aceba48e1a1b45"></a>
#### 3. Tik bez chyby je úspěch

**ID:** `SYMBOL-10aceba48e1a1b45` · **Funkce:** `133–145` · **Původní název:** `test_secops15_proactive_bez_chyby_je_uspech`

**Příprava:** Vnořená [`test_secops15_proactive_bez_chyby_je_uspech._ok`](#symbol-50f800396d608a07) vrací 1.

**Požadovaný assert contract:** Selhání 0, úspěch 1 a zpracováno 3.

**Meze:** Jen jeden tik. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-d403489830d2a731"></a>
#### 4. Polknutá chyba přepočtu je vidět

**ID:** `SYMBOL-d403489830d2a731` · **Funkce:** `183–193` · **Původní název:** `test_secops15_recalc_polknuta_chyba_je_videt`

**Příprava:** Tik smyčky přepočtu; [`_recalc_sluzby`](#symbol-5a611777353933bf) s chybou přepočtu jídel.

**Požadovaný assert contract:** Po [`schedule_recalc_monitor`](../backend/prepocty-monitory.md#symbol-f9dc965e6729fa6c) má `TASK_RECALC` aspoň jedno selhání, položka souhrnu nemá stav `ok` a `_last_run` zůstane prázdný.

**Meze:** Přepočet je podvržený; skutečný [`_recalc_user`](../backend/prepocty-monitory.md#symbol-c79902a9f7f68f16) s výpočty se nespouští. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-696cdf5cc5d1378a"></a>
#### 5. Chyba ISF udělá z tiku selhání

**ID:** `SYMBOL-696cdf5cc5d1378a` · **Funkce:** `196–203` · **Původní název:** `test_secops15_recalc_isf_selze_meal_i_tak_probehne`

**Příprava:** Přepočet jídel projde, ISF selže.

**Požadovaný assert contract:** `TASK_RECALC` má právě 1 po sobě jdoucí selhání.

**Meze:** Docstring tvrdí, že přepočet jídel i tak proběhne; test to přímo nekontroluje. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-e90f3716b317182a"></a>
#### 6. Přepočet bez chyby je úspěch

**ID:** `SYMBOL-e90f3716b317182a` · **Funkce:** `206–214` · **Původní název:** `test_secops15_recalc_bez_chyby_je_uspech`

**Příprava:** Jídla, ISF i kontrola IOB projdou.

**Požadovaný assert contract:** Selhání 0, úspěch 1 a `_last_run` má klíče 1, 2 a 3.

**Meze:** Jen jeden tik. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-83409cd7672e419a"></a>
#### 7. Chyba kontroly IOB není úspěch

**ID:** `SYMBOL-83409cd7672e419a` · **Funkce:** `217–225` · **Původní název:** `test_secops15_recalc_chyba_iob_kontroly_je_videt`

**Příprava:** Jídla a ISF projdou, podvržená kontrola IOB vrátí `error`.

**Požadovaný assert contract:** Aspoň jedno selhání a `_last_run` zůstane prázdný.

**Meze:** Kontrola IOB je podvržená; výpočet IOB se nespouští ani nehodnotí. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-f66319355b7d6b02"></a>
#### 8. Prázdný snapshot úloh je „nevíme“

**ID:** `SYMBOL-f66319355b7d6b02` · **Funkce:** `232–235` · **Původní název:** `test_secops15_prazdny_snapshot_je_nevime`

**Příprava:** Prázdný slovník.

**Požadovaný assert contract:** [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) vrátí stav `STATE_UNKNOWN` a prázdný seznam položek.

**Meze:** Počty se nekontrolují. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-2d3dfaf5967dd64b"></a>
#### 9. Snapshot bez klíče `all_ok` je „nevíme“

**ID:** `SYMBOL-2d3dfaf5967dd64b` · **Funkce:** `238–240` · **Původní název:** `test_secops15_snapshot_bez_all_ok_je_nevime`

**Příprava:** Snapshot jen s prázdným `tasks`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN`.

**Meze:** Jen stav. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-4db5e9c454c92aa8"></a>
#### 10. Zdravý snapshot zůstává `ok`

**ID:** `SYMBOL-4db5e9c454c92aa8` · **Funkce:** `243–248` · **Původní název:** `test_secops15_zdravy_snapshot_zustava_ok`

**Příprava:** Pro jednotlivé očekávané úlohy `EXPECTED_TASKS` [`record_tick`](../backend/zivotni-cyklus.md#symbol-ff94c2145c52d34d) s intervalem 600 s a [`record_success`](../backend/zivotni-cyklus.md#symbol-8da23aa701358d95) s nulou zpracovaných.

**Požadovaný assert contract:** Souhrn [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) má stav `STATE_OK`.

**Meze:** Seznam očekávaných úloh se nečte. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-ee4754f2188e0f47"></a>
#### 11. Ruční měření neschová mrtvý senzor

**ID:** `SYMBOL-ee4754f2188e0f47` · **Funkce:** `266–304` · **Původní název:** `test_secops09_rucni_mereni_neschova_mrtvy_senzor`

**Příprava:** V DB přes fixture `db` dva uživatelé (e-maily atrap se neopisují). A: senzor před 4 h, pak ruční měření, kalibrace, smazaný řádek a čtení z budoucnosti; B: senzor po 5 min celou noc. Čtení skládá [`_cteni`](#symbol-b2c8e5c35c56e865); čas `NOC` je 25. 9. 2026 1:00 UTC.

**Požadovaný assert contract:** Výsledek [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) pro A (štítek z [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b) se solí z konfigurace): stáří CGM 4 h ± 60 s, stav `critical`, důvod `cgm_gap_night_now` a největší noční mezera aspoň 3,9 h. B nemá žádný důvod `cgm_gap…` a stáří pod 10 min.

**Meze:** Potřebuje skutečnou PostgreSQL. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-dohled-uloh-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dohled_uloh_2026_09_25.py` · **Umístění:** `1–304` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje SECOPS15 (smyčky hlásily úspěch po chybě pacienta) a SECOPS09 (poslední CGM ze všech řádků). Importuje `uuid`, `asynccontextmanager`, `pytest`, `database`, `admin_dashboard_service` jako `ads`, `proactive_alerts_monitor` jako `pam`, `recalc_monitor` jako `rcm` a `task_registry` jako `reg`. Konstanta `NOC` (25. 9. 2026 1:00 UTC) nemá vlastní identitu. Nemá `pytestmark` ani parametrizace; osm asynchronních případů bez značky běží díky `asyncio_mode = auto`.

<a id="symbol-7648dfbb18c27e20"></a>
#### `_Vysledek`

**ID:** `SYMBOL-7648dfbb18c27e20` · **Umístění:** `33–38` · **Role:** pomocná definice

Výsledek falešné DB s `fetchall()`. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`_FalesnaDb`](#symbol-94b0a0a9d3988586).

<a id="symbol-6a4517960caf085e"></a>
#### `_Vysledek.__init__` (vnořená funkce)

**ID:** `SYMBOL-6a4517960caf085e` · **Umístění:** `34–35` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-7648dfbb18c27e20)

Uloží řádky.

<a id="symbol-e4ed52aef1d36a6a"></a>
#### `_Vysledek.fetchall` (vnořená funkce)

**ID:** `SYMBOL-e4ed52aef1d36a6a` · **Umístění:** `37–38` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-7648dfbb18c27e20)

Vrátí řádky.

<a id="symbol-94b0a0a9d3988586"></a>
#### `_FalesnaDb`

**ID:** `SYMBOL-94b0a0a9d3988586` · **Umístění:** `41–45` · **Role:** pomocná definice

Falešná DB, jejíž `execute` vrátí aktivní uživatele 1, 2 a 3. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`_Ctx`](#symbol-ec7d38a20682f3aa).

<a id="symbol-06d586dd3a843d72"></a>
#### `_FalesnaDb.execute` (vnořená funkce)

**ID:** `SYMBOL-06d586dd3a843d72` · **Umístění:** `44–45` · **Role:** pomocná definice · **Vlastník:** [`_FalesnaDb`](#symbol-94b0a0a9d3988586)

Vrátí [`_Vysledek`](#symbol-7648dfbb18c27e20) s řádky (1,), (2,) a (3,).

<a id="symbol-ec7d38a20682f3aa"></a>
#### `_Ctx`

**ID:** `SYMBOL-ec7d38a20682f3aa` · **Umístění:** `48–53` · **Role:** pomocná definice

Asynchronní kontext session, který vrátí [`_FalesnaDb`](#symbol-94b0a0a9d3988586). Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používá ho helper [`_jeden_tik`](#symbol-0056cd42be1930a4).

<a id="symbol-c0cfb51c79a9322c"></a>
#### `_Ctx.__aenter__` (vnořená funkce)

**ID:** `SYMBOL-c0cfb51c79a9322c` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-ec7d38a20682f3aa)

Vrátí novou [`_FalesnaDb`](#symbol-94b0a0a9d3988586).

<a id="symbol-3584a06bb89c39f3"></a>
#### `_Ctx.__aexit__` (vnořená funkce)

**ID:** `SYMBOL-3584a06bb89c39f3` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-ec7d38a20682f3aa)

Vrátí `False` (výjimky nepolyká).

<a id="symbol-35a8413277c3c096"></a>
#### `_zamek`

**ID:** `SYMBOL-35a8413277c3c096` · **Umístění:** `57–58` · **Role:** pomocná definice

Asynchronní kontextový manažer (`asynccontextmanager`), který vždy předá `True`; náhrada zámku plánovače i zámku přepočtu. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu nevolá přímo; používají ho helpery [`_jeden_tik`](#symbol-0056cd42be1930a4), [`_recalc_sluzby`](#symbol-5a611777353933bf).

<a id="symbol-0056cd42be1930a4"></a>
#### `_jeden_tik`

**ID:** `SYMBOL-0056cd42be1930a4` · **Umístění:** `61–75` · **Role:** pomocná definice

Vstupy: `monkeypatch` a modul smyčky. Nahradí `scheduler_stopping` vnořenou [`_jeden_tik._stop`](#symbol-135ab29a3781a0a3) (první dotaz `False`, další `True`), `scheduler_sleep` vnořenou [`_jeden_tik._spanek`](#symbol-27f5c8e5e82f95bd), `scheduler_lock` helperem [`_zamek`](#symbol-35a8413277c3c096) a `database.AsyncSessionLocal` lambdou vracející [`_Ctx`](#symbol-ec7d38a20682f3aa). Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-135ab29a3781a0a3"></a>
#### `_jeden_tik._stop` (vnořená funkce)

**ID:** `SYMBOL-135ab29a3781a0a3` · **Umístění:** `65–67` · **Role:** pomocná definice · **Vlastník:** [`_jeden_tik`](#symbol-0056cd42be1930a4)

Zvýší počítadlo a vrátí, zda je větší než 1.

<a id="symbol-27f5c8e5e82f95bd"></a>
#### `_jeden_tik._spanek` (vnořená funkce)

**ID:** `SYMBOL-27f5c8e5e82f95bd` · **Umístění:** `69–70` · **Role:** pomocná definice · **Vlastník:** [`_jeden_tik`](#symbol-0056cd42be1930a4)

Nečeká a vrátí `None`.

<a id="symbol-0d3d2610a28488cb"></a>
#### `_registr`

**ID:** `SYMBOL-0d3d2610a28488cb` · **Umístění:** `79–82` · **Role:** pomocná definice

Automatická fixture: před a po případu zavolá [`reset_for_tests`](../backend/zivotni-cyklus.md#symbol-b9b582b350a4daf3). Platí pro případy modulu bez vyžádání jménem.

<a id="symbol-eb170fef2dbb5724"></a>
#### `_uloha`

**ID:** `SYMBOL-eb170fef2dbb5724` · **Umístění:** `85–86` · **Role:** pomocná definice

Vstup: název úlohy. Vrátí její záznam ze [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc). Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-c01045567954b797"></a>
#### `_polozka`

**ID:** `SYMBOL-c01045567954b797` · **Umístění:** `89–91` · **Role:** pomocná definice

Vstup: název úlohy. Vrátí její položku ze seznamu [`_scheduler_summary`](../dohled/server-jadro.md#symbol-7fccc6ca1dadb678) nad aktuálním snapshotem. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 1, 4).

<a id="symbol-a3802324095611ec"></a>
#### `test_secops15_proactive_selhani_vsech_je_videt._vybuch` (vnořená funkce)

**ID:** `SYMBOL-a3802324095611ec` · **Umístění:** `101–102` · **Role:** pomocná definice · **Vlastník:** [případ 4.1 `test_secops15_proactive_selhani_vsech_je_videt`](#symbol-988fab121e03883c)

Náhrada `_evaluate_user`: vždy vyhodí `RuntimeError`.

<a id="symbol-286f28dd9c391062"></a>
#### `test_secops15_proactive_jeden_vadny_neukradne_beh_ostatnim._hodnoceni` (vnořená funkce)

**ID:** `SYMBOL-286f28dd9c391062` · **Umístění:** `119–123` · **Role:** pomocná definice · **Vlastník:** [případ 4.2 `test_secops15_proactive_jeden_vadny_neukradne_beh_ostatnim`](#symbol-5fd260172ddce806)

Náhrada `_evaluate_user`: zapíše id pacienta, u pacienta 2 vyhodí `RuntimeError`, jinak vrátí 1.

<a id="symbol-50f800396d608a07"></a>
#### `test_secops15_proactive_bez_chyby_je_uspech._ok` (vnořená funkce)

**ID:** `SYMBOL-50f800396d608a07` · **Umístění:** `136–137` · **Role:** pomocná definice · **Vlastník:** [případ 4.3 `test_secops15_proactive_bez_chyby_je_uspech`](#symbol-10aceba48e1a1b45)

Náhrada `_evaluate_user`: vrátí 1.

<a id="symbol-5a611777353933bf"></a>
#### `_recalc_sluzby`

**ID:** `SYMBOL-5a611777353933bf` · **Umístění:** `152–180` · **Role:** pomocná definice

Vstupy: `monkeypatch` a přepínače `meal_ok`, `isf_ok`, `iob_ok` (výchozí `True`). Nahradí `run_full_historical`, `calculate_isf_from_corrections`, `user_recalc_lock` (helperem [`_zamek`](#symbol-35a8413277c3c096)) a `reconcile_iob_recent` vnořenými funkcemi a vynuluje `_last_run`. Komentář vysvětluje, proč se podvrhuje i kontrola IOB (Q13 A). Podle výskytu jména ve zdroji ho používají 4 z 11 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-d387fd28fb1b0201"></a>
#### `_recalc_sluzby._meal` (vnořená funkce)

**ID:** `SYMBOL-d387fd28fb1b0201` · **Umístění:** `158–161` · **Role:** pomocná definice · **Vlastník:** [`_recalc_sluzby`](#symbol-5a611777353933bf)

Podle `meal_ok` vyhodí `RuntimeError`, jinak vrátí (1, 0).

<a id="symbol-f04f947a252ff596"></a>
#### `_recalc_sluzby._isf` (vnořená funkce)

**ID:** `SYMBOL-f04f947a252ff596` · **Umístění:** `163–166` · **Role:** pomocná definice · **Vlastník:** [`_recalc_sluzby`](#symbol-5a611777353933bf)

Podle `isf_ok` vyhodí `RuntimeError`, jinak vrátí 1.

<a id="symbol-ce3579294a59fbe8"></a>
#### `_recalc_sluzby._iob` (vnořená funkce)

**ID:** `SYMBOL-ce3579294a59fbe8` · **Umístění:** `177–178` · **Role:** pomocná definice · **Vlastník:** [`_recalc_sluzby`](#symbol-5a611777353933bf)

Vrátí `done` nebo `error` podle `iob_ok`.

<a id="symbol-b2c8e5c35c56e865"></a>
#### `_cteni`

**ID:** `SYMBOL-b2c8e5c35c56e865` · **Umístění:** `259–263` · **Role:** pomocná definice

Vstupy: uživatel, čas, hodnota (6,0), zdroj (`dexcom_share`) a další pole. Vrátí model `GlucoseReading` s náhodným klíčem idempotence. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 11).

## Modul 5: `test_dohled_wearables_tri_stavy_2026_09_09.py`

**Zdroj:** `backend/tests/test_dohled_wearables_tri_stavy_2026_09_09.py`

Serverový modul (9. 9. 2026, rozbor D-01 až D-12) hlídá tři stavy zdroje v dohledu: `not_configured` (nikdo zdroj nemá), `None`/`unknown` (nevíme) a skutečnou poruchu. Vlastnictví zdrojů dává [`platform_connected_users`](../backend/registr-wearables.md#symbol-7fd330d6ae8a217a), stav podle stáří [`_freshness_from_age`](../dohled/server-jadro.md#symbol-65c72e30b05e31d0), platformní sondu [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913) a k-anonymní kartu [`get_ingest_health`](../dohled/server-ingest-chyby.md#symbol-c6ea47be12b0419d). Falešná databáze [`_QueueDb`](#symbol-fdfb0d301738b316) vrací odpovědi v pořadí dotazů a při vyčerpání fronty vyhodí chybu; [`_BoomDb`](#symbol-0bc1348d8e2e06a6) selže u každého dotazu. Automatická fixture [`_garmin_per_metrika_bere_jeden_dotaz`](#symbol-1e20189693cf1782) nahradí per-metriku sondu Garminu jedním dotazem z fronty. Na úrovni modulu nastaví `setdefault` dvou proměnných prostředí (hodnoty se neopisují). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture conftestu se podle [přijaté reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md) uplatní i zde. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-7e0940162900f282"></a>
#### 1. `configured=False` dá `not_configured` bez ohledu na stáří

**ID:** `SYMBOL-7e0940162900f282` · **Funkce:** `111–118` · **Původní název:** `test_nikdo_nema_je_not_configured_bez_ohledu_na_stari_dat`

**Příprava:** Stáří 40 dní, prahy 36 a 72 h, `configured=False`; podruhé stáří 60 s.

**Požadovaný assert contract:** [`_freshness_from_age`](../dohled/server-jadro.md#symbol-65c72e30b05e31d0) vrátí stav `not_configured` a čerstvost `FRESH_UNKNOWN`; i čerstvá data dají `not_configured`.

**Meze:** Jen tyto dvě hodnoty stáří. Vazba: [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md).

<a id="symbol-8a0eb2fe6a270301"></a>
#### 2. `True` a `None` rozhodují podle stáří jako dřív

**ID:** `SYMBOL-8a0eb2fe6a270301` · **Funkce:** `121–129` · **Původní název:** `test_ma_nebo_nevime_rozhoduje_vek_jako_driv`

**Příprava:** Prahy 900 a 1800 s; stáří 60, 1000, 5000 s a `None` pro `configured` `True` i `None`; jednou bez argumentu.

**Požadovaný assert contract:** Stavy `ok`, `degraded`, `stale` a `not_instrumented`; bez argumentu u `None` také `not_instrumented`.

**Meze:** Hranice přesně na prahu se nekontrolují. Vazba: [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md).

<a id="symbol-dc867b557157537d"></a>
#### 3. `not_configured` nezhorší celkový stav

**ID:** `SYMBOL-dc867b557157537d` · **Funkce:** `132–139` · **Původní název:** `test_not_configured_nikdy_nezhorsi_celkovy_stav`

**Příprava:** Seznamy stavů.

**Požadovaný assert contract:** [`_worst_state`](../dohled/server-jadro.md#symbol-f78ee6f9af2f60b9) vrátí `ok` pro `ok` + `not_configured` i pro samotné `not_configured` a `stale` pro `not_configured` + `stale`; závažnost `not_configured` je 0.

**Meze:** Jen tyto kombinace. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-76609ed5ac8f2a24"></a>
#### 4. Platformní vlastnictví Oura, Garmin a Health Connect

**ID:** `SYMBOL-76609ed5ac8f2a24` · **Funkce:** `147–158` · **Dekorátor:** ř. 146 · **Původní název:** `test_platformni_vlastnictvi_oura_garmin_hc`

**Příprava:** [`_QueueDb`](#symbol-fdfb0d301738b316) s odpověďmi pro Ouru (uživatelé 1 a 3) a Garmin (2).

**Požadovaný assert contract:** [`platform_connected_users`](../backend/registr-wearables.md#symbol-7fd330d6ae8a217a) vrátí pro Ouru {1, 3}, pro Garmin {2}, pro Health Connect `None` a databáze dostane přesně 2 dotazy.

**Meze:** SQL se nekontroluje. Vazba: bez CALC karty (případ kontroluje registr vlastnictví zdrojů, ne výpočet).

<a id="symbol-419d96c37b708b32"></a>
#### 5. Spadlá DB dá „nevíme“ pro všechny zdroje

**ID:** `SYMBOL-419d96c37b708b32` · **Funkce:** `162–166` · **Dekorátor:** ř. 161 · **Původní název:** `test_platformni_vlastnictvi_je_fail_safe`

**Příprava:** [`_BoomDb`](#symbol-0bc1348d8e2e06a6).

**Požadovaný assert contract:** Klíče výsledku jsou přesně [`source_keys`](../backend/registr-wearables.md#symbol-c58fac8fb1f26933) a hodnoty jsou `None`; výjimka neprojde ven.

**Meze:** Typ chyby jen jeden. Vazba: bez CALC karty (případ kontroluje registr vlastnictví zdrojů, ne výpočet).

<a id="symbol-f2bd87b55e655323"></a>
#### 6. Spadlý dotaz jednoho zdroje neshodí ostatní

**ID:** `SYMBOL-f2bd87b55e655323` · **Funkce:** `170–193` · **Dekorátor:** ř. 169 · **Původní název:** `test_spadly_dotaz_jednoho_zdroje_neshodi_ostatni_a_vrati_savepoint`

**Příprava:** Fronta: chyba pro Ouru, pak řádek uživatele 7 pro Garmin; izolace přes vnořenou [`test_spadly_dotaz_jednoho_zdroje_neshodi_ostatni_a_vrati_savepoint._isolate`](#symbol-fc6f6eece70e7cb7).

**Požadovaný assert contract:** Oura je `None`, Garmin {7} a záznam izolace je přesně: vstup, návrat s rollbackem, vstup, čisté opuštění, vstup, čisté opuštění.

**Meze:** Skutečný savepoint PostgreSQL se nespouští. Vazba: bez CALC karty (případ kontroluje registr vlastnictví zdrojů, ne výpočet).

<a id="symbol-0ba1e59b95b87c1f"></a>
#### 7. Bez uživatelů registr neříká „nikdo nemá“ u Health Connect

**ID:** `SYMBOL-0ba1e59b95b87c1f` · **Funkce:** `197–202` · **Dekorátor:** ř. 196 · **Původní název:** `test_bez_uzivatelu_nerika_nikdo_nema`

**Příprava:** Prázdný seznam uživatelů a prázdná fronta.

**Požadovaný assert contract:** Oura i Garmin jsou prázdné množiny a Health Connect `None`.

**Meze:** Bez dotazu. Vazba: bez CALC karty (případ kontroluje registr vlastnictví zdrojů, ne výpočet).

<a id="symbol-4320c8a8d2798d69"></a>
#### 8. Zdroje s detekcí mají platformní variantu

**ID:** `SYMBOL-4320c8a8d2798d69` · **Funkce:** `205–212` · **Původní název:** `test_kazdy_zdroj_s_detekci_ma_i_rychlou_platformni_variantu`

**Příprava:** Průchod [`all_sources`](../backend/registr-wearables.md#symbol-1b9138af5c4ff500).

**Požadovaný assert contract:** Health Connect má `connected_users` `None`, ostatní zdroje ne.

**Meze:** Kontroluje jen přítomnost atributu. Vazba: bez CALC karty (případ kontroluje registr vlastnictví zdrojů, ne výpočet).

<a id="symbol-c6bdb2f4c933f606"></a>
#### 9. Odpojená Oura je v sondě `not_configured`, ne `stale`

**ID:** `SYMBOL-c6bdb2f4c933f606` · **Funkce:** `233–254` · **Dekorátor:** ř. 232 · **Původní název:** `test_odpojena_oura_je_v_sonde_bila_ne_zlutá`

**Příprava:** [`_flow_db`](#symbol-7d6d55dcbc09875d): Oura bez vlastníků, Garmin s uživatelem 2; Dexcom před 3 min, Garmin před 2 min, Oura před 40 dny.

**Požadovaný assert contract:** V [`_ingest_freshness`](../dohled/server-system.md#symbol-d0bbc1f0b4137913): Oura `not_configured`, `configured` `False`, stáří i čas posledního příjmu vyplněné; Garmin `ok` a `configured` `True`; Dexcom `ok` a `configured` `None`; Libre i Health Connect `not_instrumented`, Health Connect s `configured` `None`.

**Meze:** Per-metriková sonda Garminu je nahrazená fixture modulu. Vazba: [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md).

<a id="symbol-c1c71d0965b213f1"></a>
#### 10. Zdroj s vlastníkem a bez dat zůstává `stale`

**ID:** `SYMBOL-c1c71d0965b213f1` · **Funkce:** `258–267` · **Dekorátor:** ř. 257 · **Původní název:** `test_ma_a_netece_zustava_stale`

**Příprava:** Oura i Garmin s vlastníkem 1; Garmin 5 h, Oura 10 h stará data.

**Požadovaný assert contract:** Garmin `stale` a Oura `ok`, obě s `configured` `True`.

**Meze:** Prahy obou zdrojů se nečtou. Vazba: [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md).

<a id="symbol-6a269b47371cd1dd"></a>
#### 11. Selhaný registr nechá sondu chovat se jako dřív

**ID:** `SYMBOL-6a269b47371cd1dd` · **Funkce:** `271–282` · **Dekorátor:** ř. 270 · **Původní název:** `test_selhany_registr_neshodi_sondu_a_chova_se_jako_driv`

**Příprava:** Registr nahradí vnořená [`test_selhany_registr_neshodi_sondu_a_chova_se_jako_driv._boom`](#symbol-e9e7e7b1a091a690) s výjimkou; Garmin data 9 dní stará.

**Požadovaný assert contract:** Garmin je `stale` a všechny řádky mají `configured` `None`.

**Meze:** Ostatní stavy se nekontrolují. Vazba: [CALC-DASHBOARD-SERVER-FRESHNESS](../../technika/dohled-server-jadro.md).

<a id="symbol-85d7bcb522683844"></a>
#### 12. Obálka `/system` ignoruje `not_configured`

**ID:** `SYMBOL-85d7bcb522683844` · **Funkce:** `286–321` · **Dekorátor:** ř. 285 · **Původní název:** `test_obalka_system_ignoruje_not_configured`

**Příprava:** Stav DB, migrací, úložiště a souhrn úloh jsou podvržené vnořenými funkcemi a lambdou; sondu nahradí nejdřív [`test_obalka_system_ignoruje_not_configured._ingest_all_white`](#symbol-8a66ac9bf5f267e1), pak [`test_obalka_system_ignoruje_not_configured._ingest_with_stale`](#symbol-4758498b06e3cab1).

**Požadovaný assert contract:** [`get_system`](../dohled/server-system.md#symbol-810cfb6939e5e94b) vrátí stav `ok` a po výměně sondy `stale`.

**Meze:** Docstring zmiňuje allowlist stavů obálky v dohledu; ten se zde nečetl. Vazba: [CALC-DASHBOARD-SERVER-STATES](../../technika/dohled-server-jadro.md).

<a id="symbol-e125b77156e9675d"></a>
#### 13. Porucha delší než okno už sama nezmizí

**ID:** `SYMBOL-e125b77156e9675d` · **Funkce:** `342–354` · **Dekorátor:** ř. 341 · **Původní název:** `test_porucha_delsi_nez_lookback_uz_sama_nezmizi`

**Příprava:** [`_health_db`](#symbol-bae734d61738b0fc): 6 účtů, všichni mají Ouru, žádná data.

**Požadovaný assert contract:** Řádek Oury v [`get_ingest_health`](../dohled/server-ingest-chyby.md#symbol-c6ea47be12b0419d): stav `ok`, 6 připojených, 0 čerstvých a `pipeline_state` `stale`.

**Meze:** Prahy se nečtou. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-a2b5dda7dad941e9"></a>
#### 14. Data bez vlastníka se do čerstvosti nepočítají

**ID:** `SYMBOL-a2b5dda7dad941e9` · **Funkce:** `358–367` · **Dekorátor:** ř. 357 · **Původní název:** `test_data_bez_vlastnika_se_do_cerstvosti_nepocitaji`

**Příprava:** 6 účtů, token Oury má 5; Oura poslala data od 6 ([`_sent`](#symbol-f444c9162a4a0a85)).

**Požadovaný assert contract:** Oura: 5 připojených, 5 čerstvých a `fresh_pct` 100,0.

**Meze:** Pořadí zdrojů ve frontě (Oura čtvrtá) určuje test. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-249e9a81c0e39572"></a>
#### 15. Karta sama řekne „nikdo Ouru nemá“

**ID:** `SYMBOL-249e9a81c0e39572` · **Funkce:** `371–392` · **Dekorátor:** ř. 370 · **Původní název:** `test_nikdo_nema_rekne_kanon_karta_sama`

**Příprava:** Registr odpoví prázdně; Oura poslala data od 6 účtů.

**Požadovaný assert contract:** Oura: stav a `pipeline_state` `not_configured`, 0 připojených a bez `fresh_pct`.

**Meze:** Argument `monkeypatch` se v případu nepoužívá. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-2ced489f9a17bbc1"></a>
#### 16. S vráceným prahem se řádek zase schová

**ID:** `SYMBOL-2ced489f9a17bbc1` · **Funkce:** `396–408` · **Dekorátor:** ř. 395 · **Původní název:** `test_nikdo_nema_se_s_vracenym_prahem_zase_schova`

**Příprava:** Totéž s `AGGREGATE_K_SUPPRESSION` zapnutým.

**Požadovaný assert contract:** Oura je potlačená a `connected_users` `None`.

**Meze:** Jen Oura. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-d92f78ebcc367e6c"></a>
#### 17. CGM a Health Connect mají jmenovatel z dat

**ID:** `SYMBOL-d92f78ebcc367e6c` · **Funkce:** `412–420` · **Dekorátor:** ř. 411 · **Původní název:** `test_cgm_a_hc_maji_jmenovatel_z_dat_jako_driv`

**Příprava:** Data od 6 účtů pro první a pátý zdroj fronty.

**Požadovaný assert contract:** Dexcom i Health Connect mají 6 připojených.

**Meze:** Ostatní pole se nekontrolují. Vazba: [CALC-DASHBOARD-INGEST-USERS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-cfc8d0d1737f55a8"></a>
#### 18. `has_garmin` je v bloku `app` a nemění provozní stav

**ID:** `SYMBOL-cfc8d0d1737f55a8` · **Funkce:** `432–447` · **Původní název:** `test_has_garmin_je_v_app_bloku_a_neni_provozni_stav`

**Příprava:** Tři volání [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s tepem [`_hb`](#symbol-ca816a6208e7bdd9): `has_garmin` `False`, `True` a bez argumentu.

**Požadovaný assert contract:** `app.has_garmin` je `False`, `True` a `None`; stav je ve všech třech stejný, důvody bez a s hodinkami stejné a hodnota není `float`.

**Meze:** Jen tento tep. Vazba: bez CALC karty (případ kontroluje inventář v kartě pacienta, ne výpočet).

<a id="symbol-40e3e5a2862a08b7"></a>
#### 19. `has_garmin` je i ve větvi „nikdy nezačal“

**ID:** `SYMBOL-40e3e5a2862a08b7` · **Funkce:** `450–459` · **Původní název:** `test_has_garmin_je_i_ve_vetvi_nikdy_nezacal`

**Příprava:** Volání bez CGM a bez tepu s `has_garmin=False`; pro srovnání plné volání.

**Požadovaný assert contract:** Stav `not_started`, `app.has_garmin` `False` a klíče bloku `app` jsou v obou větvích stejné.

**Meze:** Hodnoty ostatních klíčů se nekontrolují. Vazba: bez CALC karty (případ kontroluje inventář v kartě pacienta, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-dohled-wearables-tri-stavy-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dohled_wearables_tri_stavy_2026_09_09.py` · **Umístění:** `1–459` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozbor D-01 až D-12 (zdroj, který nikdo nemá, byl navždy `stale`; jmenovatel karty z dat) a nový vstup z registru wearables. Na úrovni modulu nastaví `setdefault` pro `DATABASE_URL` a `JWT_SECRET_KEY` (hodnoty se neopisují) a importuje `admin_dashboard_service` jako `ads`, `patient_ops_service` jako `pos` a `wearable_source_registry` jako `wsr`. Nemá `pytestmark` ani parametrizace; 13 asynchronních případů má značku `asyncio`.

<a id="symbol-546f9002765bfc82"></a>
#### `_Result`

**ID:** `SYMBOL-546f9002765bfc82` · **Umístění:** `40–52` · **Role:** pomocná definice

Výsledek falešné DB s řádky i skalární hodnotou. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 4, 6, 11); dále helpery [`_flow_db`](#symbol-7d6d55dcbc09875d), [`_health_db`](#symbol-bae734d61738b0fc).

<a id="symbol-fadf2f1b7c0ef8b4"></a>
#### `_Result.__init__` (vnořená funkce)

**ID:** `SYMBOL-fadf2f1b7c0ef8b4` · **Umístění:** `41–43` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-546f9002765bfc82)

Uloží řádky (výchozí prázdné) a skalár.

<a id="symbol-5a76580cae4ced1d"></a>
#### `_Result.scalars` (vnořená funkce)

**ID:** `SYMBOL-5a76580cae4ced1d` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-546f9002765bfc82)

Vrátí sebe.

<a id="symbol-12166f447d0be9b6"></a>
#### `_Result.all` (vnořená funkce)

**ID:** `SYMBOL-12166f447d0be9b6` · **Umístění:** `48–49` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-546f9002765bfc82)

Vrátí řádky.

<a id="symbol-bc0564305d1ad90e"></a>
#### `_Result.scalar` (vnořená funkce)

**ID:** `SYMBOL-bc0564305d1ad90e` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`_Result`](#symbol-546f9002765bfc82)

Vrátí skalár.

<a id="symbol-fdfb0d301738b316"></a>
#### `_QueueDb`

**ID:** `SYMBOL-fdfb0d301738b316` · **Umístění:** `55–74` · **Role:** pomocná definice

Falešná DB s frontou odpovědí a počítadlem dotazů. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 4, 6, 7, 11); dále helpery [`_flow_db`](#symbol-7d6d55dcbc09875d), [`_health_db`](#symbol-bae734d61738b0fc).

<a id="symbol-a41104fa2723a312"></a>
#### `_QueueDb.__init__` (vnořená funkce)

**ID:** `SYMBOL-a41104fa2723a312` · **Umístění:** `56–58` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-fdfb0d301738b316)

Uloží kopii odpovědí a vynuluje počítadlo `calls`.

<a id="symbol-ded51f40edf15676"></a>
#### `_QueueDb.execute` (vnořená funkce)

**ID:** `SYMBOL-ded51f40edf15676` · **Umístění:** `60–67` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-fdfb0d301738b316)

Zvýší počítadlo; při prázdné frontě vyhodí `RuntimeError`; odebranou výjimku vyhodí, jinak odpověď vrátí.

<a id="symbol-2ceb0e5beeea351d"></a>
#### `_QueueDb.begin_nested` (vnořená funkce)

**ID:** `SYMBOL-2ceb0e5beeea351d` · **Umístění:** `69–74` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb`](#symbol-fdfb0d301738b316)

Vrátí prázdný asynchronní kontext z vnořené [`_QueueDb.begin_nested._cm`](#symbol-23e76b3a945f7a97).

<a id="symbol-23e76b3a945f7a97"></a>
#### `_QueueDb.begin_nested._cm` (vnořená funkce)

**ID:** `SYMBOL-23e76b3a945f7a97` · **Umístění:** `71–72` · **Role:** pomocná definice · **Vlastník:** [`_QueueDb.begin_nested`](#symbol-2ceb0e5beeea351d)

Asynchronní kontextový manažer, který jen předá řízení.

<a id="symbol-0bc1348d8e2e06a6"></a>
#### `_BoomDb`

**ID:** `SYMBOL-0bc1348d8e2e06a6` · **Umístění:** `77–81` · **Role:** pomocná definice

Podtřída [`_QueueDb`](#symbol-fdfb0d301738b316), jejíž dotaz vždy selže. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 5).

<a id="symbol-6028167539ae1970"></a>
#### `_BoomDb.execute` (vnořená funkce)

**ID:** `SYMBOL-6028167539ae1970` · **Umístění:** `80–81` · **Role:** pomocná definice · **Vlastník:** [`_BoomDb`](#symbol-0bc1348d8e2e06a6)

Vyhodí `RuntimeError` „db down“.

<a id="symbol-0d3f5ea46c10bc2c"></a>
#### `_ago`

**ID:** `SYMBOL-0d3f5ea46c10bc2c` · **Umístění:** `84–85` · **Role:** pomocná definice

Vstup: argumenty `timedelta`. Vrátí aktuální UTC čas mínus tuto dobu. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 9, 10, 11); dále helper [`_sent`](#symbol-f444c9162a4a0a85).

<a id="symbol-1e20189693cf1782"></a>
#### `_garmin_per_metrika_bere_jeden_dotaz`

**ID:** `SYMBOL-1e20189693cf1782` · **Umístění:** `89–104` · **Role:** pomocná definice

Automatická fixture: nahradí [`last_by_metric`](../backend/garmin-dohledove-metriky.md#symbol-cf420433851ab307) vnořenou [`_garmin_per_metrika_bere_jeden_dotaz._jeden_dotaz`](#symbol-fce6c0b3892d38d0). Docstring vysvětluje, že per-metriku logiku hlídá jiný testový modul (nečteno; přijatá reference toho modulu zatím není). Platí pro případy modulu bez vyžádání jménem.

<a id="symbol-fce6c0b3892d38d0"></a>
#### `_garmin_per_metrika_bere_jeden_dotaz._jeden_dotaz` (vnořená funkce)

**ID:** `SYMBOL-fce6c0b3892d38d0` · **Umístění:** `100–102` · **Role:** pomocná definice · **Vlastník:** [`_garmin_per_metrika_bere_jeden_dotaz`](#symbol-1e20189693cf1782)

Vezme jednu odpověď z fronty a vrátí její skalár jako čas pro metriku `heart_rate`; ostatní metriky `METRIC_KIND` mají `None`.

<a id="symbol-fc6f6eece70e7cb7"></a>
#### `test_spadly_dotaz_jednoho_zdroje_neshodi_ostatni_a_vrati_savepoint._isolate` (vnořená funkce)

**ID:** `SYMBOL-fc6f6eece70e7cb7` · **Umístění:** `177–184` · **Role:** pomocná definice · **Vlastník:** [případ 5.6 `test_spadly_dotaz_jednoho_zdroje_neshodi_ostatni_a_vrati_savepoint`](#symbol-f2bd87b55e655323)

Asynchronní kontextový manažer: zapíše vstup, po čistém průchodu `exit_ok`, při výjimce `exit_rollback` a výjimku pošle dál.

<a id="symbol-7d6d55dcbc09875d"></a>
#### `_flow_db`

**ID:** `SYMBOL-7d6d55dcbc09875d` · **Umístění:** `219–229` · **Role:** pomocná definice

Vstupy: vlastníci Oury a Garminu a poslední časy podle klíče. Vrátí [`_QueueDb`](#symbol-fdfb0d301738b316) s frontou: aktivní účty, vlastníci Oury, vlastníci Garminu a skalární poslední čas pro Dexcom, Libre, Garmin, Ouru a Health Connect. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 9, 10).

<a id="symbol-e9e7e7b1a091a690"></a>
#### `test_selhany_registr_neshodi_sondu_a_chova_se_jako_driv._boom` (vnořená funkce)

**ID:** `SYMBOL-e9e7e7b1a091a690` · **Umístění:** `273–274` · **Role:** pomocná definice · **Vlastník:** [případ 5.11 `test_selhany_registr_neshodi_sondu_a_chova_se_jako_driv`](#symbol-6a269b47371cd1dd)

Náhrada registru: vyhodí `RuntimeError`.

<a id="symbol-d22d5e6fc54536db"></a>
#### `test_obalka_system_ignoruje_not_configured._db_state` (vnořená funkce)

**ID:** `SYMBOL-d22d5e6fc54536db` · **Umístění:** `290–291` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vrátí stav DB `ok` a 1.

<a id="symbol-f5230a32605b05ac"></a>
#### `test_obalka_system_ignoruje_not_configured._mig_state` (vnořená funkce)

**ID:** `SYMBOL-f5230a32605b05ac` · **Umístění:** `293–294` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vrátí stav migrací `ok` se shodnou revizí 0080.

<a id="symbol-97b5143f6d6610ef"></a>
#### `test_obalka_system_ignoruje_not_configured._storage` (vnořená funkce)

**ID:** `SYMBOL-97b5143f6d6610ef` · **Umístění:** `296–297` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vrátí stav úložiště `ok`.

<a id="symbol-f08cf94583c52bd9"></a>
#### `test_obalka_system_ignoruje_not_configured._row` (vnořená funkce)

**ID:** `SYMBOL-f08cf94583c52bd9` · **Umístění:** `299–301` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vstupy: klíč a stav. Vrátí řádek sondy s denním druhem, neznámou čerstvostí a `configured` `None`.

<a id="symbol-8a66ac9bf5f267e1"></a>
#### `test_obalka_system_ignoruje_not_configured._ingest_all_white` (vnořená funkce)

**ID:** `SYMBOL-8a66ac9bf5f267e1` · **Umístění:** `303–305` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vrátí řádky Dexcom `ok`, Oura a Garmin `not_configured`.

<a id="symbol-4758498b06e3cab1"></a>
#### `test_obalka_system_ignoruje_not_configured._ingest_with_stale` (vnořená funkce)

**ID:** `SYMBOL-4758498b06e3cab1` · **Umístění:** `307–309` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844)

Vrátí Dexcom `ok`, Ouru `not_configured` a Garmin `stale`.

<a id="symbol-bae734d61738b0fc"></a>
#### `_health_db`

**ID:** `SYMBOL-bae734d61738b0fc` · **Umístění:** `328–333` · **Role:** pomocná definice

Vstupy: aktivní účty, vlastníci Oury a Garminu a řádky po zdrojích. Vrátí [`_QueueDb`](#symbol-fdfb0d301738b316) s frontou v tomto pořadí. Podle výskytu jména ve zdroji ho používá 5 z 19 případů modulu (č. 13, 14, 15, 16, 17).

<a id="symbol-f444c9162a4a0a85"></a>
#### `_sent`

**ID:** `SYMBOL-f444c9162a4a0a85` · **Umístění:** `336–338` · **Role:** pomocná definice

Vstupy: počet a stáří (300 s). Vrátí dvojice (id účtu, čas) z [`_ago`](#symbol-0d3f5ea46c10bc2c). Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 14, 15, 16, 17).

<a id="symbol-ca816a6208e7bdd9"></a>
#### `_hb`

**ID:** `SYMBOL-ca816a6208e7bdd9` · **Umístění:** `427–429` · **Role:** pomocná definice

Bez vstupu. Vrátí minimální tep: příjem teď, monitoring zapnutý, notifikace povolené, hypo alarm zapnutý. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 18, 19).

## Modul 6: `test_error_log_is_a_measuring_device_2026_09_11.py`

**Zdroj:** `backend/tests/test_error_log_is_a_measuring_device_2026_09_11.py`

Serverový modul (11. 9. 2026) hlídá chybový log jako měřidlo: payload v druhu chyby se zkrátí na identifikátor [`normalize_error_kind`](../backend/logovani-a-redakce.md#symbol-755cfa0040a06e02), dva payloady téhož druhu se v [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) seskupí, běžné druhy zůstanou beze změny, jmenovitý filtr šumu `passlib` × `bcrypt` spolkne jen přesně jeden druh řádku a redakce osobních údajů dál platí. Řádky ze serveru vytváří [`_capture_log`](#symbol-c2b3b4795234127e) přes [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) a [`_rows`](#symbol-a726727a65906436); mobilní řádky [`AppErrorService.build_row`](../backend/diagnostika-prijem.md#symbol-5507bafe14a22bea) nad položkou [`_item`](#symbol-d3a17df3dd5beb63) a falešnou DB [`_FakeDb`](#symbol-a6a1e232fc7ac391). Konstanty `PAYLOAD_A`, `PAYLOAD_B`, `BCRYPT_MESSAGE`, `BCRYPT_TRACE` a `PHI_NEEDLES` nemají vlastní identitu. Fixture [`setup_schema`](#symbol-47075169a7bb1089) přepisuje session fixture conftestu prázdnou verzí, [`clean_collector`](#symbol-61a8706143f10319) vynuluje sběrač. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture conftestu se podle [přijaté reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md) uplatní i zde. Případy jsou synchronní. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-14ef7b67b58b37b0"></a>
#### 1. Payload Dexcomu v druhu chyby se zkrátí na identifikátor

**ID:** `SYMBOL-14ef7b67b58b37b0` · **Funkce:** `124–140` · **Původní název:** `test_a_dexcom_payload_becomes_a_short_kind_not_a_dictionary`

**Příprava:** Chyba s textem `PAYLOAD_A` z loggeru `pydexcom` přes [`_capture_log`](#symbol-c2b3b4795234127e).

**Požadovaný assert contract:** Řádek z [`_rows`](#symbol-a726727a65906436) má `error_kind` `unstructured_log.pydexcom`, `error_code` `None`, zpráva v `detail` začíná `{'timestamp': <redacted-num>` a obsahuje `ReadPublisherLatestGlucoseValues`; `screen` je `pydexcom`.

**Meze:** Jen jeden tvar payloadu. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-6a330959dd64d077"></a>
#### 2. Kbelík nerozpoznaného tvaru je po modulech

**ID:** `SYMBOL-6a330959dd64d077` · **Funkce:** `143–153` · **Původní název:** `test_a_bucket_is_per_module_so_one_library_does_not_hide_another`

**Příprava:** Payload z `pydexcom` a výpis seznamu z `sqlalchemy.engine`.

**Požadovaný assert contract:** Druhy jsou přesně `unstructured_log.pydexcom` a `unstructured_log.sqlalchemy.engine`.

**Meze:** Dva loggery. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-aa5d684fc675eb96"></a>
#### 3. Věta dá slovní kód bez čísla

**ID:** `SYMBOL-aa5d684fc675eb96` · **Funkce:** `156–171` · **Původní název:** `test_a_sentence_message_keeps_its_identity_as_a_word_slug`

**Příprava:** Zpráva `JSON decode error: error code: 504` s třídou `json.decoder.JSONDecodeError`.

**Požadovaný assert contract:** Druh je třída, `error_code` je `json_decode_error` a zpráva v `detail` je celá.

**Meze:** Jedna věta. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-5d411f1b3be78ff3"></a>
#### 4. Odříznutá část druhu zůstane v detailu

**ID:** `SYMBOL-5d411f1b3be78ff3` · **Funkce:** `174–185` · **Původní název:** `test_a_nothing_is_lost_when_the_kind_is_trimmed`

**Příprava:** `PAYLOAD_A` s třídou „Exception: …“.

**Požadovaný assert contract:** Druh je `Exception`; zpráva obsahuje text třídy i `ReadPublisherLatestGlucoseValues`.

**Meze:** Jen tento tvar. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-821db26ba77f7499"></a>
#### 5. Mobilní příjem normalizuje stejně

**ID:** `SYMBOL-821db26ba77f7499` · **Funkce:** `188–201` · **Původní název:** `test_a_mobile_ingest_normalizes_the_same_way`

**Příprava:** [`AppErrorService.build_row`](../backend/diagnostika-prijem.md#symbol-5507bafe14a22bea) nad [`_item`](#symbol-d3a17df3dd5beb63) s druhem `PAYLOAD_A`, kódem „500 Internal Server Error“ a [`_FakeDb`](#symbol-a6a1e232fc7ac391).

**Požadovaný assert contract:** Druh `unstructured_log.quick-add`, kód `None` a zpráva v `detail` obsahuje `ReadPublisherLatestGlucoseValues` i „500 Internal Server Error“.

**Meze:** Uživatel 1. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-62c3cefb7789bde2"></a>
#### 6. Prázdný druh se odmítne, nepadá do kbelíku

**ID:** `SYMBOL-62c3cefb7789bde2` · **Funkce:** `204–210` · **Původní název:** `test_a_empty_kind_is_still_rejected_not_bucketed`

**Příprava:** Prázdné a `None` vstupy.

**Požadovaný assert contract:** [`normalize_error_kind`](../backend/logovani-a-redakce.md#symbol-755cfa0040a06e02) vrátí `None` pro „“ i `None`; `build_row` s druhem z mezer vrátí `None`; `collector.capture` s prázdným druhem vrátí `False`.

**Meze:** Jen tyto vstupy. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-9267a93da830582a"></a>
#### 7. Dva payloady téhož druhu dají jednu skupinu

**ID:** `SYMBOL-9267a93da830582a` · **Funkce:** `217–231` · **Původní název:** `test_b_two_different_payloads_aggregate_into_one_group`

**Příprava:** `PAYLOAD_A` a `PAYLOAD_B` z `pydexcom`.

**Požadovaný assert contract:** Jeden řádek s druhem `unstructured_log.pydexcom`, počtem výskytů 2 a jedním otiskem.

**Meze:** Dva payloady. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-b34e5b8786629df4"></a>
#### 8. Jehla zůstane vedle kupky sena

**ID:** `SYMBOL-b34e5b8786629df4` · **Funkce:** `234–250` · **Původní název:** `test_b_the_needle_stays_findable_next_to_the_haystack`

**Příprava:** 40 variant `PAYLOAD_A` s jiným časem a jedna chyba `quickadd.failed` s typem `_TypeError` z `routers.meal_events`.

**Požadovaný assert contract:** Právě 2 řádky: `unstructured_log.pydexcom` s počtem 40 a `_TypeError` s počtem 1.

**Meze:** Docstring: 2 skupiny místo 41. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-6f5090596bdfd154"></a>
#### 9. Běžné druhy chyb projdou beze změny

**ID:** `SYMBOL-6f5090596bdfd154` · **Funkce:** `266–268` · **Dekorátor:** ř. 257–265 · **Původní název:** `test_c_ordinary_kinds_pass_through_untouched`

**Příprava:** Parametrizace `kind`, 7 instancí (`_TypeError`, `json.decoder.JSONDecodeError`, `AttributeError`, `DioException.badResponse.409`, `dexcom.fetch_failed`, `llu_relogin_failed`, `504`).

**Požadovaný assert contract:** [`normalize_error_kind`](../backend/logovani-a-redakce.md#symbol-755cfa0040a06e02) s náhradou `unstructured_log.x` vrátí vstup beze změny.

**Meze:** Otisk se zde nekontroluje, jen hodnota. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-7e6144de5890e090"></a>
#### 10. Serverové i mobilní řádky si druh ponechají

**ID:** `SYMBOL-7e6144de5890e090` · **Funkce:** `271–282` · **Původní název:** `test_c_server_and_mobile_rows_keep_their_kind`

**Příprava:** Chyba `dexcom.fetch_failed` s třídou JSON a mobilní položka `_TypeError` s kódem `type_error`.

**Požadovaný assert contract:** Server: druh je třída a kód je událost. Mobil: druh `_TypeError`, kód `type_error`.

**Meze:** Jeden případ od každého. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-d19ca6028a9e2bc5"></a>
#### 11. Formátovaná výjimka se zkrátí na třídu

**ID:** `SYMBOL-d19ca6028a9e2bc5` · **Funkce:** `285–287` · **Původní název:** `test_c_formatted_exception_still_collapses_to_the_class`

**Příprava:** Dva texty „Třída: zpráva“.

**Požadovaný assert contract:** Výsledek je `AttributeError` a `Exception`.

**Meze:** Dva vstupy. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-21a2919e4db6459c"></a>
#### 12. Šum `bcrypt` se nesbírá

**ID:** `SYMBOL-21a2919e4db6459c` · **Funkce:** `294–301` · **Původní název:** `test_d_the_bcrypt_noise_is_not_collected`

**Příprava:** Varování `BCRYPT_MESSAGE` se stopou z loggeru `passlib.handlers.bcrypt`.

**Požadovaný assert contract:** Sběrač nemá nic čekajícího.

**Meze:** Jeden tvar. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-99f5627d3dd006d4"></a>
#### 13. Filtr šumu se sám počítá

**ID:** `SYMBOL-99f5627d3dd006d4` · **Funkce:** `304–315` · **Původní název:** `test_d_the_filter_counts_itself`

**Příprava:** Třikrát totéž varování.

**Požadovaný assert contract:** `noise_filtered` je 3, `noise_filter_rules` je `{"passlib_bcrypt_version": 3}` a [`pipeline_status`](../backend/serverovy-sber-chyb.md#symbol-863f7ec5a06421be) hlásí 3.

**Meze:** Jedno pravidlo. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-761ed18170666159"></a>
#### 14. Filtr nespolkne jinou `AttributeError`

**ID:** `SYMBOL-761ed18170666159` · **Funkce:** `318–335` · **Původní název:** `test_d_filter_never_swallows_another_attributeerror`

**Příprava:** Chyba `report.section_degraded` s třídou `AttributeError` z `routers.export_report`.

**Požadovaný assert contract:** Jeden řádek s druhem `AttributeError`, kódem `report.section_degraded` a nulou filtrovaných.

**Meze:** Jeden soused. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-fbb3f1d3ca98eade"></a>
#### 15. Filtr je vázaný na logger a text

**ID:** `SYMBOL-fbb3f1d3ca98eade` · **Funkce:** `338–355` · **Původní název:** `test_d_filter_is_bound_to_the_logger_and_to_the_message`

**Příprava:** Čtyři sousedé: táž zpráva z `services.auth`, jiná zpráva téhož loggeru, hláška o `pybcrypt` a podřízený logger.

**Požadovaný assert contract:** U každého je po resetu jeden čekající záznam a nula filtrovaných.

**Meze:** Jen tito čtyři sousedé. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-d7a82bc7e7c0e8c4"></a>
#### 16. Pravidla filtru mají id, přesný logger a dost dlouhý text

**ID:** `SYMBOL-d7a82bc7e7c0e8c4` · **Funkce:** `358–371` · **Původní název:** `test_d_every_rule_is_named_and_specific`

**Příprava:** Průchod `_NOISE_FILTER_RULES`.

**Požadovaný assert contract:** Každé pravidlo má neprázdné jedinečné id, logger bez mezery a úsek zprávy aspoň 10 znaků.

**Meze:** Zdůvodnění v komentáři test podle docstringu neumí ověřit. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-2016fadb504d608b"></a>
#### 17. Payload s osobními údaji nic neprozradí

**ID:** `SYMBOL-2016fadb504d608b` · **Funkce:** `387–406` · **Původní název:** `test_e_payload_with_phi_still_leaks_nothing`

**Příprava:** Chyba z `pydexcom` s glykémií, dávkou, názvem jídla, e-mailem a sériovým číslem pera v payloadu (hodnoty jsou syntetické; e-mail se neopisuje).

**Požadovaný assert contract:** Druh je `unstructured_log.pydexcom` a v JSON řádku bez času, otisku a klíče idempotence (hashe `sn#…` nahrazené) není žádná z pěti hodnot `PHI_NEEDLES`.

**Meze:** Jen těchto pět hodnot. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-9dae5047c3383730"></a>
#### 18. Klinická slova se nestanou klíčem skupiny

**ID:** `SYMBOL-9dae5047c3383730` · **Funkce:** `409–413` · **Původní název:** `test_e_clinical_words_never_become_the_group_key`

**Příprava:** Texty „glykemie 3.2 mimo rozsah“ a „bolus nelze uložit“.

**Požadovaný assert contract:** Oba dají náhradu `unstructured_log.x`.

**Meze:** Dva texty. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

<a id="symbol-6eca5b2b7a4b14de"></a>
#### 19. Klíče se vejdou do sloupců

**ID:** `SYMBOL-6eca5b2b7a4b14de` · **Funkce:** `416–431` · **Původní název:** `test_e_keys_fit_into_their_columns`

**Příprava:** Text 1 001 znaků jako zpráva i třída a jméno loggeru 200 znaků; mobilní položka s druhem 200 znaků a kódem 60 znaků.

**Požadovaný assert contract:** Server: druh nejvýš 80, kód `None` nebo nejvýš 60 a `screen` nejvýš 60 znaků. Mobil: druh nejvýš 80 a kód nejvýš 60 znaků.

**Meze:** Délky sloupců uvádí docstring. Vazba: [CALC-DASHBOARD-ERROR-CHANNELS](../../technika/dohled-server-ingest-chyby.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-error-log-is-a-measuring-device-2026-09-11"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_error_log_is_a_measuring_device_2026_09_11.py` · **Umístění:** `1–431` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje poplach z 10. 9. 2026, dvě příčiny hluku (payload v `error_kind`, šum `passlib` × `bcrypt`) a oblasti A až E; uvádí, že testy PostgreSQL nevyžadují. Importuje `json`, `re`, `pytest`, `AppErrorItem`, `AppErrorService`, `normalize_error_kind` a `utils.logging_telemetry` jako `tel`. Konstanty `PAYLOAD_A`, `PAYLOAD_B`, `BCRYPT_MESSAGE`, `BCRYPT_TRACE` a `PHI_NEEDLES` (5 syntetických hodnot) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný (7 instancí).

<a id="symbol-47075169a7bb1089"></a>
#### `setup_schema`

**ID:** `SYMBOL-47075169a7bb1089` · **Umístění:** `75–77` · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen předá řízení; přepisuje [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu, aby modul nepotřeboval DB. Případy ji nežádají jménem.

<a id="symbol-61a8706143f10319"></a>
#### `clean_collector`

**ID:** `SYMBOL-61a8706143f10319` · **Umístění:** `81–84` · **Role:** pomocná definice

Automatická fixture: před a po případu zavolá `tel.collector.reset()`. Platí pro případy modulu bez vyžádání jménem.

<a id="symbol-c2b3b4795234127e"></a>
#### `_capture_log`

**ID:** `SYMBOL-c2b3b4795234127e` · **Umístění:** `87–89` · **Role:** pomocná definice

Vstupy: úroveň, slovník události a jméno loggeru (`pydexcom`). Zavolá [`telemetry_processor`](../backend/serverovy-sber-chyb.md#symbol-8240a7507b75d320) se slovníkem doplněným o logger. Podle výskytu jména ve zdroji ho používá 13 z 19 případů modulu (č. 1, 2, 3, 4, 7, 8, 10, 12, 13, 14, 15, 17, 19).

<a id="symbol-a726727a65906436"></a>
#### `_rows`

**ID:** `SYMBOL-a726727a65906436` · **Umístění:** `92–93` · **Role:** pomocná definice

Bez vstupu. Vrátí [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) nad vyprázdněným sběračem. Podle výskytu jména ve zdroji ho používá 10 z 19 případů modulu (č. 1, 2, 3, 4, 7, 8, 10, 14, 17, 19).

<a id="symbol-a6a1e232fc7ac391"></a>
#### `_FakeDb`

**ID:** `SYMBOL-a6a1e232fc7ac391` · **Umístění:** `96–100` · **Role:** pomocná definice

Falešná DB pro [`AppErrorService`](../backend/diagnostika-prijem.md#symbol-e905dc4b2e7ceaef); dotaz by byl chybou. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 5, 6, 10, 19).

<a id="symbol-ba9e554bfab45d38"></a>
#### `_FakeDb.execute` (vnořená funkce)

**ID:** `SYMBOL-ba9e554bfab45d38` · **Umístění:** `99–100` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-a6a1e232fc7ac391)

Vyhodí `AssertionError` (komentář `pragma: no cover`).

<a id="symbol-d3a17df3dd5beb63"></a>
#### `_item`

**ID:** `SYMBOL-d3a17df3dd5beb63` · **Umístění:** `103–117` · **Role:** pomocná definice

Vstup: přepisy. Vrátí `AppErrorItem` (zdroj `background`, závažnost `error`, druh `_TypeError`, obrazovka `quick-add`, verze 1.3.1+6, Android, 1 výskyt) doplněný o přepisy. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 5, 6, 10, 19).

## Modul 7: `test_fotka_katalogu_sync_2026_09_23.py`

**Zdroj:** `backend/tests/test_fotka_katalogu_sync_2026_09_23.py`

Serverový modul (23. 9. 2026, migrace 0087) hlídá synchronizaci fotky položky katalogu (`meals`) přes endpointy [`upload_catalog_photo`](../backend/katalog-routery.md#symbol-a72302479d02daf0), [`get_catalog_photo`](../backend/katalog-routery.md#symbol-cd327f19343f99f1) a [`delete_catalog_photo`](../backend/katalog-routery.md#symbol-abca1a1261dbd74c): šifrovaný soubor na disku, dešifrovaný WebP při stažení, izolaci uživatelů (404, ne 403), odmítnutí špatného typu (415) a velkého souboru (413), smazání fotky bez smazání jídla a vypnutý přepínač (503). Fixture [`user_a`](#symbol-ab6b6a1eb60cac88), [`user_b`](#symbol-5b587edc698d78ee) a [`meal_a`](#symbol-984fcff2dd349355) zakládají uživatele a jídlo v DB přes fixture `db` z conftestu; [`_upload_dir`](#symbol-270b8f254cd8f0aa) přesměruje úložiště do dočasného adresáře. Přihlášení dělá [`_login`](#symbol-57ca756b293547f4) s testovacím heslem modulu (hodnota se neopisuje). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případy mají `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-12383fc0661860a1"></a>
#### 1. Nahrání nastaví `photo_path` a soubor je šifrovaný

**ID:** `SYMBOL-12383fc0661860a1` · **Funkce:** `117–150` · **Dekorátor:** ř. 116 · **Původní název:** `test_upload_nastavi_photo_path_a_soubor_je_sifrovany`

**Příprava:** Přihlášený uživatel A ([`_login`](#symbol-57ca756b293547f4)) nahraje PNG z [`_png_bytes`](#symbol-7475bc2853d42a7e) k jídlu [`meal_a`](#symbol-984fcff2dd349355); úložiště z [`_upload_dir`](#symbol-270b8f254cd8f0aa).

**Požadovaný assert contract:** Odpověď 200 s `id` jídla a `photo_path` ve tvaru `{user}/meals/{meal}.webp`; soubor z [`get_catalog_photo_path`](../backend/uloziste-souboru.md#symbol-bce4d78f0a92ac8e) existuje a není otevřený WebP ([`_is_webp`](#symbol-6b2dfaf9ef9ada02)); seznam jídel má tvar s `items` a položka i detail hlásí stejnou cestu.

**Meze:** Šifrování se dokládá jen tím, že bajty nejsou otevřený WebP. Soubor na disku test čte přes `Path.read_bytes()` (commit `2de86dc6b`, úklid lintu: bez `open()` v asynchronním testu); kontrakt se tím nemění. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-cafe803ff7bb788f"></a>
#### 2. Stažení vrátí dešifrovaný WebP

**ID:** `SYMBOL-cafe803ff7bb788f` · **Funkce:** `154–166` · **Dekorátor:** ř. 153 · **Původní název:** `test_download_vrati_desifrovany_webp`

**Příprava:** Nahrání a pak GET fotky.

**Požadovaný assert contract:** Status 200, `content-type` začíná `image/webp` a obsah je platný WebP.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-3653caa2ebc0c54a"></a>
#### 3. Stažení bez fotky je 404

**ID:** `SYMBOL-3653caa2ebc0c54a` · **Funkce:** `170–173` · **Dekorátor:** ř. 169 · **Původní název:** `test_download_bez_fotky_je_404`

**Příprava:** Jídlo bez fotky.

**Požadovaný assert contract:** GET vrátí 404.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-d5be8dce28d6fe9f"></a>
#### 4. Uživatel B nedosáhne na fotku uživatele A

**ID:** `SYMBOL-d5be8dce28d6fe9f` · **Funkce:** `180–249` · **Dekorátor:** ř. 179 · **Původní název:** `test_uzivatel_b_nedosahne_na_fotku_uzivatele_a`

**Příprava:** A nahraje fotku; přihlásí se i [`user_b`](#symbol-5b587edc698d78ee).

**Požadovaný assert contract:** B: GET 404 bez WebP, POST 404 a bajty A z [`read_catalog_photo_bytes`](../backend/uloziste-souboru.md#symbol-d8e70cfa67e28559) se nezmění, DELETE 404 a soubor A existuje, seznam má tvar s `items` a jídlo A v něm není. A fotku dál stáhne (200, WebP).

**Meze:** Komentář popisuje opravu čtení tvaru seznamu z 23. 9. 2026. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-c75990ac21b0706a"></a>
#### 5. Bez přihlášení 401

**ID:** `SYMBOL-c75990ac21b0706a` · **Funkce:** `253–260` · **Dekorátor:** ř. 252 · **Původní název:** `test_bez_prihlaseni_401`

**Příprava:** GET a POST bez hlavičky.

**Požadovaný assert contract:** Oba vrátí 401.

**Meze:** DELETE se nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-d117bad411bcd510"></a>
#### 6. Špatný typ souboru se odmítne (415)

**ID:** `SYMBOL-d117bad411bcd510` · **Funkce:** `278–292` · **Dekorátor:** ř. 266–277 · **Původní název:** `test_spatny_typ_souboru_se_odmitne_415`

**Příprava:** Parametrizace `name, data, ctype`, 4 instance: text s příponou `.jpg`, PDF, PHP jako PNG a PNG hlavička se zbytkem nul.

**Požadovaný assert contract:** Status 415, soubor fotky neexistuje a detail jídla (200) má `photo_path` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-bf3712449ddce170"></a>
#### 7. Prázdný soubor 415

**ID:** `SYMBOL-bf3712449ddce170` · **Funkce:** `296–303` · **Dekorátor:** ř. 295 · **Původní název:** `test_prazdny_soubor_415`

**Příprava:** Prázdné bajty jako PNG.

**Požadovaný assert contract:** Status 415.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-70ffcaa0010f37cc"></a>
#### 8. Příliš velký soubor 413

**ID:** `SYMBOL-70ffcaa0010f37cc` · **Funkce:** `307–316` · **Dekorátor:** ř. 306 · **Původní název:** `test_prilis_velky_soubor_413`

**Příprava:** PNG hlavička a 10 MiB nul.

**Požadovaný assert contract:** Status 413.

**Meze:** Strop se nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-7d7edd206368ba97"></a>
#### 9. Smazání fotky nechá jídlo a je idempotentní

**ID:** `SYMBOL-7d7edd206368ba97` · **Funkce:** `323–345` · **Dekorátor:** ř. 322 · **Původní název:** `test_delete_fotky_necha_jidlo_a_je_idempotentni`

**Příprava:** Nahrání, DELETE a druhé DELETE.

**Požadovaný assert contract:** První DELETE 204 a soubor zmizí; detail 200 s `photo_path` `None` a jménem „Svíčková“; druhé DELETE 204.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-bf05d31522379ef5"></a>
#### 10. Vypnutý přepínač vrátí 503

**ID:** `SYMBOL-bf05d31522379ef5` · **Funkce:** `352–364` · **Dekorátor:** ř. 351 · **Původní název:** `test_vypnuty_flag_503`

**Příprava:** `enable_photo_upload` se přes `monkeypatch` vypne.

**Požadovaný assert contract:** POST, GET i DELETE fotky vrátí 503 (podle reference [`_require_photo_upload_enabled`](../backend/katalog-routery.md#symbol-394e0a1721a9dc4d)).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-fotka-katalogu-sync-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_fotka_katalogu_sync_2026_09_23.py` · **Umístění:** `1–364` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje přání majitele synchronizovat celý katalog včetně fotek a vypisuje oblasti A až F. Importuje `io`, `os`, `Path` z `pathlib`, `pytest`, `pytest_asyncio`, `settings`, modely `Meal` a `User`, `storage_service` a `hash_password`. Konstanta `_PW` (testovací heslo, hodnota se neopisuje) nemá vlastní identitu. Nemá `pytestmark`; všech deset asynchronních případů má značku `asyncio`, jeden je parametrizovaný (4 instance).

<a id="symbol-7475bc2853d42a7e"></a>
#### `_png_bytes`

**ID:** `SYMBOL-7475bc2853d42a7e` · **Umístění:** `46–53` · **Role:** pomocná definice

Vstup: velikost (64). Vrátí bajty malého platného PNG vytvořeného knihovnou Pillow. Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 1, 2, 4, 5, 9, 10).

<a id="symbol-6b2dfaf9ef9ada02"></a>
#### `_is_webp`

**ID:** `SYMBOL-6b2dfaf9ef9ada02` · **Umístění:** `56–57` · **Role:** pomocná definice

Vstup: bajty. Vrátí, zda začínají hlavičkou RIFF a na bajtech 8–11 je WEBP. Podle výskytu jména ve zdroji ho používají 3 z 10 případů modulu (č. 1, 2, 4).

<a id="symbol-57ca756b293547f4"></a>
#### `_login`

**ID:** `SYMBOL-57ca756b293547f4` · **Umístění:** `60–63` · **Role:** pomocná definice

Vstupy: klient a e-mail. Přihlásí se heslem `_PW`, ověří status 200 a vrátí hlavičku `Authorization` s tokenem. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 3, 4, 6, 7, 8, 9, 10).

<a id="symbol-738b6431011e13e7"></a>
#### `_files`

**ID:** `SYMBOL-738b6431011e13e7` · **Umístění:** `66–67` · **Role:** pomocná definice

Vstupy: jméno, data a typ. Vrátí slovník `file` pro multipart. Podle výskytu jména ve zdroji ho používá 9 z 10 případů modulu (č. 1, 2, 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-270b8f254cd8f0aa"></a>
#### `_upload_dir`

**ID:** `SYMBOL-270b8f254cd8f0aa` · **Umístění:** `72–76` · **Role:** pomocná definice

Automatická fixture: nastaví `upload_dir` na dočasný adresář a zapne `enable_photo_upload`; vrátí cestu. Jménem ji navíc žádá případ 1.

<a id="symbol-ab6b6a1eb60cac88"></a>
#### `user_a`

**ID:** `SYMBOL-ab6b6a1eb60cac88` · **Umístění:** `80–87` · **Role:** pomocná definice

Fixture (`pytest_asyncio`): založí aktivního neadministrátora A s hashovaným testovacím heslem přes fixture `db` z conftestu (e-mail se neopisuje). Jménem ji žádají případy 1 až 10, tedy celý modul.

<a id="symbol-5b587edc698d78ee"></a>
#### `user_b`

**ID:** `SYMBOL-5b587edc698d78ee` · **Umístění:** `91–98` · **Role:** pomocná definice

Fixture: totéž pro uživatele B. Jménem ji žádá případ 4.

<a id="symbol-984fcff2dd349355"></a>
#### `meal_a`

**ID:** `SYMBOL-984fcff2dd349355` · **Umístění:** `102–110` · **Role:** pomocná definice

Fixture: založí jídlo „Svíčková“ uživatele A (porce 1). Jménem ji žádají případy 1 až 10, tedy celý modul.

## Modul 8: `test_garmin.py`

**Zdroj:** `backend/tests/test_garmin.py`

Starší serverový modul hlídá endpointy Garmin Connect: [`get_status`](../backend/garmin-denni-souhrny.md#symbol-5603122e1314d3ae), [`connect`](../backend/garmin-denni-souhrny.md#symbol-3d6cd9c37a17e571), [`disconnect`](../backend/garmin-denni-souhrny.md#symbol-17f35e838f768efc), [`get_today`](../backend/garmin-denni-souhrny.md#symbol-b625985fc5aad2b9) a [`sync`](../backend/garmin-denni-souhrny.md#symbol-b0abf25466987dbb). Přihlášení ke Garminu nahrazuje `patch` metody [`GarminService._create_api_client`](../backend/garmin-denni-souhrny.md#symbol-9c462aa6aa21935b) a `MagicMock`. Na úrovni modulu vznikne náhodný klíč Fernet a uloží se `setdefault` do `GARMIN_ENCRYPTION_KEY`; zda ho aplikace použije, záleží na tom, zda proměnná už byla nastavena (nečteno). Vlastní pomocné definice modul nemá. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference); conftest se v tomto balíku znovu nečetl a popis přípravy vychází z volání v testu, docstringů a té reference. Asynchronní případy mají `@pytest.mark.asyncio`. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

### Dohledatelné test cases

<a id="symbol-f38d1cafd9fb29dd"></a>
#### 1. Stav bez připojení Garminu

**ID:** `SYMBOL-f38d1cafd9fb29dd` · **Funkce:** `24–33` · **Dekorátor:** ř. 23 · **Původní název:** `test_garmin_status_not_connected`

**Příprava:** Přihlášený testovací uživatel bez připojení.

**Požadovaný assert contract:** [`get_status`](../backend/garmin-denni-souhrny.md#symbol-5603122e1314d3ae) vrátí 200 s `connected` `False`, `last_sync` a `garmin_email` `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-ca527a48e5212070"></a>
#### 2. Připojení s podvrženým přihlášením projde

**ID:** `SYMBOL-ca527a48e5212070` · **Funkce:** `37–61` · **Dekorátor:** ř. 36 · **Původní název:** `test_garmin_connect_success`

**Příprava:** `patch` [`GarminService._create_api_client`](../backend/garmin-denni-souhrny.md#symbol-9c462aa6aa21935b) vrátí `MagicMock` s úspěšným `login` a `garth.dumps`. POST s přihlašovacími údaji atrapy (hodnoty se neopisují).

**Požadovaný assert contract:** Status 200, `connected` `True` a zpráva obsahuje „successfully“ (bez ohledu na velikost písmen).

**Meze:** Uložení tokenu se nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-035ad6a06dd44a6b"></a>
#### 3. Špatné heslo vrátí 401 `BAD_CREDENTIALS`

**ID:** `SYMBOL-035ad6a06dd44a6b` · **Funkce:** `65–94` · **Dekorátor:** ř. 64 · **Původní název:** `test_garmin_connect_bad_credentials`

**Příprava:** `login` vyhodí `GarminConnectAuthenticationError`.

**Požadovaný assert contract:** Status 401 a pole `error` je `BAD_CREDENTIALS`.

**Meze:** Docstring popisuje změnu kontraktu z 28. 8. 2026 a obal chyb v `main.py` (nečteno). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-c8c5fe54096485cd"></a>
#### 4. Neznámá chyba při přihlášení vrátí 502

**ID:** `SYMBOL-c8c5fe54096485cd` · **Funkce:** `98–121` · **Dekorátor:** ř. 97 · **Původní název:** `test_garmin_connect_unknown_error_is_502`

**Příprava:** `login` vyhodí obecnou `Exception`.

**Požadovaný assert contract:** Status 502 a `error` je `GARMIN_UNAVAILABLE`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-d0d3d600e83eae9e"></a>
#### 5. Odpojení Garminu vrátí 204

**ID:** `SYMBOL-d0d3d600e83eae9e` · **Funkce:** `125–141` · **Dekorátor:** ř. 124 · **Původní název:** `test_garmin_disconnect`

**Příprava:** V DB aktivní připojení s tokenem zašifrovaným klíčem modulu.

**Požadovaný assert contract:** [`disconnect`](../backend/garmin-denni-souhrny.md#symbol-17f35e838f768efc) vrátí 204.

**Meze:** Docstring mluví o deaktivaci; stav řádku po odpojení test nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-ba100919d1f292e7"></a>
#### 6. Stav s připojením

**ID:** `SYMBOL-ba100919d1f292e7` · **Funkce:** `145–163` · **Dekorátor:** ř. 144 · **Původní název:** `test_garmin_status_connected`

**Příprava:** Totéž připojení v DB.

**Požadovaný assert contract:** Status 200, `connected` `True` a `garmin_email` je e-mail z připojení (hodnota se neopisuje).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-e4add4a8ef79ff1e"></a>
#### 7. Dnešní data bez připojení 404

**ID:** `SYMBOL-e4add4a8ef79ff1e` · **Funkce:** `167–172` · **Dekorátor:** ř. 166 · **Původní název:** `test_garmin_today_not_connected`

**Příprava:** Bez připojení.

**Požadovaný assert contract:** [`get_today`](../backend/garmin-denni-souhrny.md#symbol-b625985fc5aad2b9) vrátí 404.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

<a id="symbol-e755f83a360a7d28"></a>
#### 8. Synchronizace bez připojení 404

**ID:** `SYMBOL-e755f83a360a7d28` · **Funkce:** `176–181` · **Dekorátor:** ř. 175 · **Původní název:** `test_garmin_sync_not_connected`

**Příprava:** Bez připojení.

**Požadovaný assert contract:** [`sync`](../backend/garmin-denni-souhrny.md#symbol-b0abf25466987dbb) vrátí 404.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje endpoint, oprávnění a soubory, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin.py` · **Umístění:** `1–181` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: testy endpointů Garmin Connect s podvrženým API bez skutečných přihlašovacích údajů. Importuje `MagicMock`, `patch`, `pytest`, `Fernet`, `GarminConnectAuthenticationError`, `AsyncClient`, `AsyncSession` a modely `GarminConnection` a `User`. Konstanta `_TEST_FERNET_KEY` (náhodný klíč při načtení) nemá vlastní identitu; uloží se `setdefault` do `GARMIN_ENCRYPTION_KEY`. Nemá `pytestmark`, parametrizace ani vlastní helpery; osm asynchronních případů má značku `asyncio`.

## Modul 9: `test_garmin_activities_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_activities_2026_08.py`

Serverový modul (srpen 2026) hlídá aktivity z Garmin widgetu: validaci dávky [`parse_batch_activities`](../backend/garmin-ciq-prenos.md#symbol-d7fe6b1db867c600), idempotenci a slučování v [`_store_activities`](../backend/garmin-ciq-prenos.md#symbol-3a1a660f30af3833) přes [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e), kurzor aktivit, ochranu vzorků při chybě aktivit, schéma [`GarminActivity`](../backend/modely.md#symbol-fc3bb5804e821c05), sekci reportu z [`build_activity_glucose_section`](../backend/aktivita-glykemie.md#symbol-c84224dd6c9b3a74) a [`_build_item`](../backend/aktivita-glykemie.md#symbol-595f13ba9f3e2aed), číselník sportů a typ zátěže ([sportovní taxonomie](../backend/sportovni-taxonomie.md)) a vykreslení sekce v šabloně reportu. Databázi tvoří vlastní fixture [`db`](#symbol-b14ea3abaecdfd7e) (SQLite v paměti se čtyřmi tabulkami), [`_sqlite_dialect`](#symbol-0f39e1b51677c84b) podstrčí SQLite `insert` a [`setup_schema`](#symbol-5f8b7268013d4286) přepisuje session fixture conftestu prázdnou verzí. Referenční čas `NOW` je relativní ke skutečnému času (30 min zpět). Na úrovni modulu nastaví `setdefault` tří proměnných prostředí (hodnoty se neopisují). Docstring uvádí běh s `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; automatické fixture conftestu se podle [přijaté reference conftestu](backend-conftest-telemetrie-audity-auc-a-report-b20.md) uplatní i zde. Asynchronní případy nemají značku `asyncio`; spoléhají na `asyncio_mode = auto` v `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-7468a349760d973d"></a>
#### 1. Dobrá aktivita projde validací

**ID:** `SYMBOL-7468a349760d973d` · **Funkce:** `155–167` · **Původní název:** `test_a_good_activity_parses`

**Příprava:** Aktivita z [`_act`](#symbol-6487f9aec0eb68a7) se `sub_sport` 3 a vzdáleností 6 120 m; meze z [`_bounds`](#symbol-2c588346d7a8ba55).

**Požadovaný assert contract:** [`parse_batch_activities`](../backend/garmin-ciq-prenos.md#symbol-d7fe6b1db867c600) vrátí jednu aktivitu bez odmítnutí: sport 1, `sub_sport` 3, trvání 2 700 s, vzdálenost 6 120 a konec je přesně 2 700 s po začátku.

**Meze:** Konec se podle komentáře dopočítá z trvání. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-b027818425ca5229"></a>
#### 2. Pokažená aktivita se započítá, dávku neshodí

**ID:** `SYMBOL-b027818425ca5229` · **Funkce:** `180–188` · **Dekorátor:** ř. 170–179 · **Původní název:** `test_malformed_activity_is_counted_not_fatal`

**Příprava:** Parametrizace `bad`, 5 instancí (řetězec, `None`, prázdný slovník, nečitelný čas, bez sportu), vždy s jednou dobrou aktivitou.

**Požadovaný assert contract:** Projde jedna aktivita a `activity_malformed` je 1.

**Meze:** Jen těchto pět tvarů. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-a64a8f158f7cf1f1"></a>
#### 3. Meze trvání aktivity

**ID:** `SYMBOL-a64a8f158f7cf1f1` · **Funkce:** `195–202` · **Dekorátor:** ř. 191–194 · **Původní název:** `test_duration_limits_match_the_contract`

**Příprava:** Parametrizace `duration, ok`, 5 instancí: 59, 60, 2 700, 86 400 a 86 401 s.

**Požadovaný assert contract:** Pod 60 s a nad 86 400 s se aktivita odmítne s `activity_bad_duration`, jinak projde.

**Meze:** Hranice jsou dané těmito hodnotami. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-3e366caf916c97ef"></a>
#### 4. Aktivita z budoucnosti se odmítne

**ID:** `SYMBOL-3e366caf916c97ef` · **Funkce:** `205–212` · **Původní název:** `test_activity_from_the_future_is_rejected`

**Příprava:** Start 5 h po `NOW`.

**Požadovaný assert contract:** Odmítnutí je přesně `{"activity_future": 1}`.

**Meze:** Tolerance posunu hodin se nečte. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-f5d31bc4d3c81259"></a>
#### 5. Stará aktivita se odmítne, okno je ale 30 dní

**ID:** `SYMBOL-f5d31bc4d3c81259` · **Funkce:** `215–228` · **Původní název:** `test_very_old_activity_is_rejected_but_the_window_is_generous`

**Příprava:** Aktivity 7 a 40 dní staré.

**Požadovaný assert contract:** `MAX_ACTIVITY_AGE` je 30 dní; týden stará projde bez odmítnutí, 40 dní stará dá `{"activity_stale": 1}`.

**Meze:** Dvě hodnoty stáří. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-3d343d7929ed89c5"></a>
#### 6. Nesmyslná vzdálenost se zahodí, aktivita zůstane

**ID:** `SYMBOL-3d343d7929ed89c5` · **Funkce:** `231–245` · **Původní název:** `test_implausible_distance_is_dropped_but_the_activity_survives`

**Příprava:** 45 min a 612 000 m.

**Požadovaný assert contract:** Aktivita projde s `distance_m` `None` a odmítnutím `{"activity_distance_dropped": 1}`.

**Meze:** Mez věrohodnosti se nečte. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-ff144e874f5ea96d"></a>
#### 7. Věrohodná vzdálenost projde

**ID:** `SYMBOL-ff144e874f5ea96d` · **Funkce:** `248–252` · **Původní název:** `test_plausible_distance_passes`

**Příprava:** 45 min a 6 120 m.

**Požadovaný assert contract:** Vzdálenost zůstane 6 120.

**Meze:** Jedna hodnota. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-479afc4bcdb72d95"></a>
#### 8. Neplatný `sub_sport` se zahodí

**ID:** `SYMBOL-479afc4bcdb72d95` · **Funkce:** `256–262` · **Dekorátor:** ř. 255 · **Původní název:** `test_enum_values_outside_the_byte_range_never_reach_the_column`

**Příprava:** Parametrizace `value`, 6 instancí: −1, 256, 1000, „beh“, `None` a `True`.

**Požadovaný assert contract:** `sub_sport` výsledku je `None`.

**Meze:** Že aktivita projde, předpokládá indexování `[0]`. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-9e497bf2e75cc4c7"></a>
#### 9. Duplicitní start v dávce nechá pozdější záznam

**ID:** `SYMBOL-9e497bf2e75cc4c7` · **Funkce:** `265–274` · **Původní název:** `test_duplicate_start_inside_one_batch_keeps_the_richer_record`

**Příprava:** Dvě aktivity se stejným startem, druhá se `sub_sport` 20.

**Požadovaný assert contract:** Jedna aktivita se `sub_sport` 20 a odmítnutí `{"activity_dup_in_batch": 1}`.

**Meze:** Jen dvojice. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-334fdaa7b486c578"></a>
#### 10. Chybějící blok aktivit nic nehlásí

**ID:** `SYMBOL-334fdaa7b486c578` · **Funkce:** `277–280` · **Původní název:** `test_activities_block_can_be_missing_entirely`

**Příprava:** `None` místo seznamu.

**Požadovaný assert contract:** Prázdný seznam a prázdné odmítnutí.

**Meze:** Jen `None`. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-ca4e1f3c1b2cd557"></a>
#### 11. Opakované odeslání nevytvoří duplicitu

**ID:** `SYMBOL-ca4e1f3c1b2cd557` · **Funkce:** `288–299` · **Dekorátor:** ř. 287 · **Původní název:** `test_resending_the_same_activity_creates_no_duplicate_row`

**Příprava:** SQLite z fixture [`db`](#symbol-b14ea3abaecdfd7e) a [`_sqlite_dialect`](#symbol-0f39e1b51677c84b); dvakrát [`_post`](#symbol-8388deae342feb40) s toutéž aktivitou.

**Požadovaný assert contract:** První odpověď 1 přijatá a 0 duplicit, druhá 0 a 1; v tabulce je 1 řádek.

**Meze:** SQLite místo PostgreSQL. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-a57d0c748fe8c0f7"></a>
#### 12. `sub_sport` z události nepřepíše historie

**ID:** `SYMBOL-a57d0c748fe8c0f7` · **Funkce:** `303–319` · **Dekorátor:** ř. 302 · **Původní název:** `test_sub_sport_from_the_event_is_never_erased_by_history`

**Příprava:** Aktivita se sportem 10 a `sub_sport` 20, pak tatáž bez `sub_sport`.

**Požadovaný assert contract:** Uložený řádek má `sub_sport` 20.

**Meze:** Docstring ji označuje za nejdůležitější test souboru. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-bce0a6f17602e9fa"></a>
#### 13. Pozdější `sub_sport` doplní NULL

**ID:** `SYMBOL-bce0a6f17602e9fa` · **Funkce:** `323–331` · **Dekorátor:** ř. 322 · **Původní název:** `test_sub_sport_arriving_later_fills_a_null`

**Příprava:** Nejdřív bez, pak se `sub_sport` 3.

**Požadovaný assert contract:** `sub_sport` 3 a jeden řádek.

**Meze:** Jedno pořadí. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-fcb830a05c118654"></a>
#### 14. Známou vzdálenost nepřepíše pozdější NULL

**ID:** `SYMBOL-fcb830a05c118654` · **Funkce:** `335–341` · **Dekorátor:** ř. 334 · **Původní název:** `test_known_distance_is_not_erased_by_a_later_null`

**Příprava:** Nejdřív 6 120 m, pak bez vzdálenosti.

**Požadovaný assert contract:** Vzdálenost 6 120.

**Meze:** Jedno pole. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-53ddf971db07c86b"></a>
#### 15. Dvoje hodinky si řádky nepřepisují

**ID:** `SYMBOL-53ddf971db07c86b` · **Funkce:** `345–351` · **Dekorátor:** ř. 344 · **Původní název:** `test_two_watches_do_not_overwrite_each_other`

**Příprava:** Tatáž aktivita z `watch-A` a `watch-B`.

**Požadovaný assert contract:** V tabulce jsou 2 řádky.

**Meze:** Jen počet. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-e9b05c62502e8bb0"></a>
#### 16. Kurzor hlásí nejnovější aktivitu

**ID:** `SYMBOL-e9b05c62502e8bb0` · **Funkce:** `359–371` · **Dekorátor:** ř. 358 · **Původní název:** `test_cursor_reports_the_newest_activity_the_server_has`

**Příprava:** Tři aktivity, nejnovější 1 h před `NOW`.

**Požadovaný assert contract:** Přijaty 3 a kurzor `ACTIVITY_CURSOR_KEY` je start nejnovější.

**Meze:** Jedno pořadí. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-857b18b4d25a3484"></a>
#### 17. Kurzor aktivit je po zařízeních

**ID:** `SYMBOL-857b18b4d25a3484` · **Funkce:** `375–383` · **Dekorátor:** ř. 374 · **Původní název:** `test_activity_cursor_is_scoped_per_device`

**Příprava:** `watch-A` pošle aktivitu před 1 h, `watch-B` aktivitu před 10 h.

**Požadovaný assert contract:** Kurzor odpovědi pro `watch-B` je start jeho starší aktivity.

**Meze:** Dvě zařízení. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-4fd897e7b06c9344"></a>
#### 18. Bez aktivit kurzor nemá klíč aktivit

**ID:** `SYMBOL-4fd897e7b06c9344` · **Funkce:** `387–391` · **Dekorátor:** ř. 386 · **Původní název:** `test_cursor_has_no_activity_key_when_nothing_was_sent`

**Příprava:** Dávka jen se vzorkem tepu.

**Požadovaný assert contract:** Klíč `ACTIVITY_CURSOR_KEY` v kurzoru chybí.

**Meze:** Jen tep. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-a78eef6a0278396b"></a>
#### 19. Odmítnutá aktivita neposune kurzor

**ID:** `SYMBOL-a78eef6a0278396b` · **Funkce:** `395–407` · **Dekorátor:** ř. 394 · **Původní název:** `test_rejected_activity_does_not_move_the_cursor`

**Příprava:** Aktivita den po skutečném aktuálním čase.

**Požadovaný assert contract:** 0 přijatých, odmítnutí `{"activity_future": 1}` a klíč kurzoru chybí.

**Meze:** Komentář vysvětluje volbu skutečného času. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-54cf0d2864cf57ac"></a>
#### 20. Příliš velký blok aktivit se odmítne

**ID:** `SYMBOL-54cf0d2864cf57ac` · **Funkce:** `414–421` · **Původní název:** `test_oversized_activity_block_is_refused`

**Příprava:** 21 aktivit, bez podstrčeného dialektu.

**Požadovaný assert contract:** [`_post`](#symbol-8388deae342feb40) vyhodí `HTTPException` 400 s detailem `too_many_activities`.

**Meze:** Strop 20 je podle docstringu kontrakt; nečte se. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-fc2c286e9d88e15d"></a>
#### 21. Chyba ukládání aktivit neztratí vzorky

**ID:** `SYMBOL-fc2c286e9d88e15d` · **Funkce:** `425–449` · **Dekorátor:** ř. 424 · **Původní název:** `test_a_failure_in_activity_storage_never_loses_the_samples`

**Příprava:** `_store_activities` nahradí vnořená [`test_a_failure_in_activity_storage_never_loses_the_samples._boom`](#symbol-fcf5a444434be902) s výjimkou; dávka má 2 vzorky tepu a aktivitu.

**Požadovaný assert contract:** Přijaty 2 vzorky, kurzor tepu je čas druhého vzorku, aktivit 0 a `activity_write_failed` 1.

**Meze:** Jen tato výjimka. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-59955ae925abeeac"></a>
#### 22. Dávka jen s aktivitou projde

**ID:** `SYMBOL-59955ae925abeeac` · **Funkce:** `453–457` · **Dekorátor:** ř. 452 · **Původní název:** `test_activity_only_batch_is_accepted`

**Příprava:** Aktivita bez vzorků.

**Požadovaný assert contract:** 1 přijatá aktivita, 0 vzorků a 0 duplicit.

**Meze:** Jedna aktivita. Vazba: bez CALC karty (případ kontroluje validaci, ukládání nebo kurzor dávky z hodinek, ne glykemický výpočet).

<a id="symbol-5ddbda3e9a3b67bf"></a>
#### 23. Aktivita není metrika

**ID:** `SYMBOL-5ddbda3e9a3b67bf` · **Funkce:** `460–465` · **Původní název:** `test_activity_is_not_smuggled_in_as_a_metric`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `activity` ani klíč kurzoru aktivit nejsou v `BATCH_METRICS`.

**Meze:** Kontrola konstanty. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-326385692fb64a86"></a>
#### 24. Zápis aktivit používá klíč kontraktu a `coalesce`

**ID:** `SYMBOL-326385692fb64a86` · **Funkce:** `468–476` · **Původní název:** `test_activity_write_uses_the_contract_key_and_coalesce`

**Příprava:** Zdroj [`_store_activities`](../backend/garmin-ciq-prenos.md#symbol-3a1a660f30af3833) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje trojici `"user_id", "device_id", "started_at"` a `coalesce` a neobsahuje `db.add(`.

**Meze:** Kontrola textu zdroje, ne běhu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-c63fc998cb490a3c"></a>
#### 25. Klíč idempotence je ve schématu unikátní

**ID:** `SYMBOL-c63fc998cb490a3c` · **Funkce:** `479–487` · **Původní název:** `test_idempotency_key_is_unique_in_the_schema`

**Příprava:** Indexy tabulky [`GarminActivity`](../backend/modely.md#symbol-fc3bb5804e821c05).

**Požadovaný assert contract:** Index `ux_garmin_activities_key` je unikátní nad `user_id`, `device_id`, `started_at`; `device_id` a `started_at` nejsou nullable.

**Meze:** Model, ne migrace. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-73a03ea6ef520d73"></a>
#### 26. Časy v tabulce aktivit mají časové pásmo

**ID:** `SYMBOL-73a03ea6ef520d73` · **Funkce:** `490–494` · **Původní název:** `test_timestamps_are_timezone_aware`

**Příprava:** Čtyři sloupce času.

**Požadovaný assert contract:** Typ každého má `timezone` `True`.

**Meze:** Model, ne migrace. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-7daf4ab7f36054e6"></a>
#### 27. Skrytí sekce bez aktivit (jen lokální slovník)

**ID:** `SYMBOL-7daf4ab7f36054e6` · **Funkce:** `522–525` · **Původní název:** `test_section_is_hidden_when_there_are_no_activities`

**Příprava:** Lokální slovník `{"available": False, "count": 0}`.

**Požadovaný assert contract:** Hodnota `available` tohoto slovníku je `False`.

**Meze:** Název a docstring slibují skrytou sekci, kód ale nevolá žádnou produkční funkci a kontroluje jen vlastní literál; platí kód. Skutečné chování sekce bez aktivit dokládají případy 28 a 72. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-a358d962ef47cd44"></a>
#### 28. Bez aktivit sekce vrátí „nedostupné“

**ID:** `SYMBOL-a358d962ef47cd44` · **Funkce:** `528–538` · **Původní název:** `test_section_returns_unavailable_without_activities`

**Příprava:** Prázdná SQLite, období 14 dní.

**Požadovaný assert contract:** [`build_activity_glucose_section`](../backend/aktivita-glykemie.md#symbol-c84224dd6c9b3a74) vrátí přesně `{"available": False, "count": 0, "watch_active": False}`.

**Meze:** Že se nesáhne na CGM, test přímo nekontroluje. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-b870144833d09eed"></a>
#### 29. Hodinky posílaly, aktivita nedorazila

**ID:** `SYMBOL-b870144833d09eed` · **Funkce:** `541–561` · **Původní název:** `test_no_activities_but_the_watch_was_sending`

**Příprava:** Jeden vzorek tepu před dnem.

**Požadovaný assert contract:** `available` `False` a `watch_active` `True`.

**Meze:** Jeden vzorek. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-57caefde36f23f82"></a>
#### 30. Berou se jen aktivity začínající v období

**ID:** `SYMBOL-57caefde36f23f82` · **Funkce:** `564–580` · **Původní název:** `test_only_activities_starting_inside_the_period_are_taken`

**Příprava:** Tři aktivity: den před začátkem, 1 a 3 dny po něm.

**Požadovaný assert contract:** [`_load_activities`](../backend/aktivita-glykemie.md#symbol-ca5516f4a1ef11ef) vrátí id 2 a 3.

**Meze:** Kritérium překryvu se testuje jen touto trojicí. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-481d6660e0ff1852"></a>
#### 31. CGM se dělí na „během“ a „po“ koncem aktivity

**ID:** `SYMBOL-481d6660e0ff1852` · **Funkce:** `583–598` · **Původní název:** `test_glucose_during_and_after_is_split_at_the_end_of_the_activity`

**Příprava:** Aktivita 30 min z [`_fake_activity`](#symbol-2978809ef0c369a4); CGM z [`_cgm_series`](#symbol-c95adf97f819fb7d): 2 body před, 4 během (7,4 až 5,6), 2 po (4,9 a 4,2).

**Požadovaný assert contract:** [`_build_item`](../backend/aktivita-glykemie.md#symbol-595f13ba9f3e2aed): začátek 7,4, konec 5,6, změna −1,8, minimum během 5,6, po 4,2, bodů během 4 a po 2.

**Meze:** Okna se nečtou. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-7709515d88310758"></a>
#### 32. Počet bodů CGM se vždy hlásí

**ID:** `SYMBOL-7709515d88310758` · **Funkce:** `601–609` · **Původní název:** `test_cgm_point_count_is_always_reported`

**Příprava:** Dva body po 20 min.

**Požadovaný assert contract:** 2 body během a `low_confidence` `True`.

**Meze:** Mez nízké spolehlivosti se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-d1ed3dc88a1c3d68"></a>
#### 33. Dobře pokrytá aktivita nemá nízkou spolehlivost

**ID:** `SYMBOL-d1ed3dc88a1c3d68` · **Funkce:** `612–616` · **Původní název:** `test_a_well_covered_activity_is_not_flagged_as_low_confidence`

**Příprava:** Šest bodů po 5 min.

**Požadovaný assert contract:** `low_confidence` `False`.

**Meze:** Jedna hustota. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-d4a377e8c836522b"></a>
#### 34. Změna potřebuje dva body

**ID:** `SYMBOL-d4a377e8c836522b` · **Funkce:** `619–627` · **Původní název:** `test_delta_needs_two_points_not_one`

**Příprava:** Jeden bod během.

**Požadovaný assert contract:** 1 bod během a změna `None`.

**Meze:** Jeden bod. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-aff113451dbdf126"></a>
#### 35. Aktivita bez CGM nespadne

**ID:** `SYMBOL-aff113451dbdf126` · **Funkce:** `630–636` · **Původní název:** `test_activity_without_any_cgm_data_does_not_crash`

**Příprava:** Prázdné CGM.

**Požadovaný assert contract:** 0 bodů, začátek i změna `None`, prázdná křivka a nízká spolehlivost.

**Meze:** Bez CGM. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-8be41726ea604b54"></a>
#### 36. Prořeďování křivky nezahladí hypo

**ID:** `SYMBOL-8be41726ea604b54` · **Funkce:** `639–655` · **Původní název:** `test_curve_thinning_never_averages_away_a_hypo`

**Příprava:** 200 bodů po minutě se 7,0 a jedním 3,2.

**Požadovaný assert contract:** Řada je delší než `MAX_CURVE_POINTS`, křivka z [`_curve`](../backend/aktivita-glykemie.md#symbol-097dd20f09abad4d) nejvýš tak dlouhá a obsahuje 3,2.

**Meze:** Jeden zářez. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-17936c4042aa849c"></a>
#### 37. Prořeďování zachová i špičku

**ID:** `SYMBOL-17936c4042aa849c` · **Funkce:** `658–665` · **Původní název:** `test_curve_thinning_keeps_the_peak_too`

**Příprava:** 200 bodů s jednou hodnotou 14,8.

**Požadovaný assert contract:** Křivka obsahuje 14,8.

**Meze:** Jedna špička. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-42e5a02c1593d3ae"></a>
#### 38. Krátká křivka se neprořeďuje

**ID:** `SYMBOL-42e5a02c1593d3ae` · **Funkce:** `668–671` · **Původní název:** `test_short_curves_are_not_thinned_at_all`

**Příprava:** Tři body.

**Požadovaný assert contract:** Křivka má 3 body.

**Meze:** Jedna délka. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-0b705ecf44a0cbdc"></a>
#### 39. Křivka je relativní ke startu a drží okno před

**ID:** `SYMBOL-0b705ecf44a0cbdc` · **Funkce:** `674–679` · **Původní název:** `test_curve_is_relative_to_the_start_and_keeps_the_pre_window`

**Příprava:** Bod 30 min před a 10 min po startu.

**Požadovaný assert contract:** První bod má −30,0 a poslední 10,0 minuty.

**Meze:** Dva body. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-120b992aef7c0666"></a>
#### 40. Průměrný tep jde vždy s počtem vzorků

**ID:** `SYMBOL-120b992aef7c0666` · **Funkce:** `682–690` · **Původní název:** `test_hr_average_always_travels_with_its_sample_count`

**Příprava:** Statistika tepu se 2 vzorky a průměrem 110,0; podruhé bez ní.

**Požadovaný assert contract:** Položka má 2 vzorky a průměr 110,0; bez statistiky 0 vzorků a průměr `None`.

**Meze:** Maximum se nekontroluje. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-372783aca166e956"></a>
#### 41. Názvy sportů

**ID:** `SYMBOL-372783aca166e956` · **Funkce:** `707–708` · **Dekorátor:** ř. 693–706 · **Původní název:** `test_sport_labels`

**Příprava:** Parametrizace `sport, sub, expected`, 9 instancí (běh, běžecký pás, silový trénink, kolo, paddleboard, neznámý, obecný a neplatný subsport, chybějící sport).

**Požadovaný assert contract:** `ags.sport_label` vrátí přesně očekávaný český název.

**Meze:** Mapy jsou ve [sportovní taxonomii](../backend/sportovni-taxonomie.md). Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-81aabad7a76bd2d2"></a>
#### 42. Okna sekce

**ID:** `SYMBOL-81aabad7a76bd2d2` · **Funkce:** `711–716` · **Původní název:** `test_window_matches_the_clinical_reason_for_the_section`

**Příprava:** Konstanty služby.

**Požadovaný assert contract:** `POST_MIN` 360, `PRE_MIN` 60 a pozdní okno 240–720 min.

**Meze:** Klinické zdůvodnění je tvrzení docstringu, ne výsledek testu. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-e98d2733f539884f"></a>
#### 43. Služba sekce nejmenuje funkce dávky

**ID:** `SYMBOL-e98d2733f539884f` · **Funkce:** `723–733` · **Původní název:** `test_the_section_never_recommends_a_dose`

**Příprava:** Zdroj služby aktivit přes `inspect.getsource`.

**Požadovaný assert contract:** Neobsahuje šest jmenovaných řetězců (např. `suggest_bolus`, `recommended_dose`).

**Meze:** Kontrola textu, ne chování. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-cab241e36740b272"></a>
#### 44. Položka nesrovnává sporty ani nepředpovídá

**ID:** `SYMBOL-cab241e36740b272` · **Funkce:** `736–743` · **Původní název:** `test_the_section_does_not_compare_sports_or_predict_late_hypos`

**Příprava:** Položka bez CGM.

**Požadovaný assert contract:** Nemá klíče `by_sport`, `late_hypo_risk` ani `recommendation`.

**Meze:** Jen tři klíče. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-f6404d56e74c3227"></a>
#### 45. Příjem aktivit nesahá na alarmy ani na kalkulačku

**ID:** `SYMBOL-f6404d56e74c3227` · **Funkce:** `746–755` · **Původní název:** `test_activity_ingest_never_touches_alarms_or_the_bolus_calculator`

**Příprava:** Zdroj routeru Garmin CIQ přes `inspect.getsource`.

**Požadovaný assert contract:** Neobsahuje pět jmenovaných řetězců (např. `worst_case_per_source`, `send_notification`).

**Meze:** Kontrola textu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-35677bf3346cb9a2"></a>
#### 46. Výpočet dávky a moduly aktivit se neznají

**ID:** `SYMBOL-35677bf3346cb9a2` · **Funkce:** `758–784` · **Původní název:** `test_dose_calculation_is_isolated_from_the_activity_modules`

**Příprava:** Text `services/bolus_calculator_service.py`, `activity_glucose_service.py` a `sport_taxonomy.py` odvozený od polohy testu.

**Požadovaný assert contract:** Kalkulačka neobsahuje pět řetězců aktivit a moduly aktivit neobsahují tři řetězce kalkulačky.

**Meze:** Kontrola textu zdroje; výpočet dávky se nemění ani nehodnotí. Docstring obsahuje výraz, který se zde neopisuje. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-952a5ffe0a46bdf0"></a>
#### 47. Mapa sportů má u 25 až 27 golf, závěsné létání a jízdu na koni

**ID:** `SYMBOL-952a5ffe0a46bdf0` · **Funkce:** `791–801` · **Původní název:** `test_the_map_no_longer_lies_about_golf`

**Příprava:** Mapa `SPORT_LABELS`.

**Požadovaný assert contract:** Kódy 25, 26 a 27 mají přesně tyto tři názvy.

**Meze:** Tři kódy. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-6bd9ec67aab1cc1f"></a>
#### 48. Mapa sportů je úplná

**ID:** `SYMBOL-6bd9ec67aab1cc1f` · **Funkce:** `804–813` · **Původní název:** `test_the_sport_map_is_complete_against_the_garmin_enum`

**Příprava:** Očekávaná množina 0–51, 56–77 a 255.

**Požadovaný assert contract:** Klíče mapy jsou přesně tato množina a žádný název není prázdný.

**Meze:** Úplnost vůči API Garminu je tvrzení docstringu. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-4f22c9b7709dd61f"></a>
#### 49. Mapa subsportů je úplná

**ID:** `SYMBOL-4f22c9b7709dd61f` · **Funkce:** `816–819` · **Původní název:** `test_the_sub_sport_map_is_complete_against_the_garmin_enum`

**Příprava:** Množina 0–97 a 255.

**Požadovaný assert contract:** Klíče jsou přesně tato množina a názvy neprázdné.

**Meze:** Totéž. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-e6d78b34d440d472"></a>
#### 50. Neznámý kód sportu se ukáže

**ID:** `SYMBOL-e6d78b34d440d472` · **Funkce:** `823–831` · **Dekorátor:** ř. 822 · **Původní název:** `test_an_unknown_sport_code_is_shown_not_swallowed`

**Příprava:** Parametrizace `code`, 4 instance: 78, 100, 199 a 254.

**Požadovaný assert contract:** Název je „Aktivita (kód N)“ a obsahuje číslo; typ zátěže je `LOAD_UNKNOWN` s popiskem „neurčeno“.

**Meze:** Čtyři kódy. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-d78aaa519d67f18c"></a>
#### 51. Názvy nespadnou na nesmyslech

**ID:** `SYMBOL-d78aaa519d67f18c` · **Funkce:** `834–839` · **Původní název:** `test_labels_never_return_empty_or_raise_on_junk`

**Příprava:** `None`, „x“, `object()` a NaN.

**Požadovaný assert contract:** Název sportu i subsportu je neprázdný a typ zátěže je v `LOAD_LABELS`.

**Meze:** Čtyři vstupy. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-45d969704385ff99"></a>
#### 52. Mapy typů zátěže a názvů se kryjí

**ID:** `SYMBOL-45d969704385ff99` · **Funkce:** `842–847` · **Původní název:** `test_every_classified_sport_has_a_name_and_vice_versa`

**Příprava:** Mapy taxonomie.

**Požadovaný assert contract:** Klíče `SPORT_LOAD` = klíče `SPORT_LABELS`, klíče `SUB_SPORT_LOAD` ⊆ `SUB_SPORT_LABELS` a hodnoty v `LOAD_LABELS`.

**Meze:** Množinová kontrola. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-04e205c717fb36a7"></a>
#### 53. Číselník je jen v taxonomii

**ID:** `SYMBOL-04e205c717fb36a7` · **Funkce:** `850–862` · **Původní název:** `test_the_sport_map_lives_in_exactly_one_place`

**Příprava:** Text `services/activity_glucose_service.py`.

**Požadovaný assert contract:** Neobsahuje `SPORT_LABELS: Dict` ani `SUB_SPORT_LABELS: Dict` a obsahuje `from services.sport_taxonomy import`.

**Meze:** Kontrola textu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-9f775b4f31266192"></a>
#### 54. Typ zátěže běžných sportů

**ID:** `SYMBOL-9f775b4f31266192` · **Funkce:** `887–888` · **Dekorátor:** ř. 869–886 · **Původní název:** `test_load_type_of_the_common_sports`

**Příprava:** Parametrizace `sport, sub, expected`, 13 instancí (běh, kolo, plavání, chůze aerobní; HIIT, box, lezení anaerobní; fotbal, tenis smíšené; meditace, řízení odpočinek; obecný a neplatný neurčeno).

**Požadovaný assert contract:** `tax.load_type` vrátí očekávanou konstantu.

**Meze:** Zařazení je zjednodušení taxonomie, ne klinický výrok. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-86cf580388f7c2b3"></a>
#### 55. `sub_sport` přebije sport

**ID:** `SYMBOL-86cf580388f7c2b3` · **Funkce:** `908–911` · **Dekorátor:** ř. 891–907 · **Původní název:** `test_sub_sport_overrides_the_sport`

**Příprava:** Parametrizace `sport, sub, expected, why`, 6 instancí (silový trénink, intervaly na kole a běhu, jóga, kardio a činky na strojích).

**Požadovaný assert contract:** Typ zátěže odpovídá subsportu; text `why` je zpráva aserce.

**Meze:** Šest dvojic. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-6009553fa8a9cfd6"></a>
#### 56. Taxonomie je popsaná jako zjednodušení

**ID:** `SYMBOL-6009553fa8a9cfd6` · **Funkce:** `914–923` · **Původní název:** `test_the_classification_is_documented_as_a_rough_simplification`

**Příprava:** Docstring modulu, `load_type` a zdroj taxonomie.

**Požadovaný assert contract:** Zdroj obsahuje „zjednodušení“ a „intenzita“ a text docstringů a zdroje obsahuje „dávk“.

**Meze:** Kontrola textu. Vazba: bez CALC karty (případ kontroluje text zdroje nebo schéma, ne výpočet).

<a id="symbol-6e01e8273fff8648"></a>
#### 57. Pozdní hypo osm hodin po startu se rozpozná

**ID:** `SYMBOL-6e01e8273fff8648` · **Funkce:** `930–949` · **Původní název:** `test_a_delayed_hypo_eight_hours_after_the_activity_is_detected`

**Příprava:** Aktivita 30 min; CGM během, 60 min po startu a tři body 3,6, 3,4 a 3,5 od 480. minuty po startu.

**Požadovaný assert contract:** `hypo_late` `True`, minimum 3,4, `late_evaluable` `True` a `hypo_after` `False`.

**Meze:** Komentář u třetí řady píše „8 h po konci“, `_cgm_series` ale počítá minuty od startu, takže body jsou 7,5 h po konci; platí kód. Práh hypa se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-d06d87f44e1065c5"></a>
#### 58. Jeden nízký bod není hypo

**ID:** `SYMBOL-d06d87f44e1065c5` · **Funkce:** `952–962` · **Původní název:** `test_a_single_low_reading_is_not_called_a_hypo`

**Příprava:** Body 6,0, 3,5 a 6,1 od 480. minuty.

**Požadovaný assert contract:** `hypo_late` `False`, minimum 3,5 a 1 bod pod hranicí.

**Meze:** Počet bodů pro hypo se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-7140f81b19005ae5"></a>
#### 59. Díra v senzoru není „bez hypa“

**ID:** `SYMBOL-7140f81b19005ae5` · **Funkce:** `965–975` · **Původní název:** `test_a_gap_in_the_sensor_is_not_the_same_as_no_hypo`

**Příprava:** CGM jen během aktivity.

**Požadovaný assert contract:** `hypo_late` `False`, `late_evaluable` `False` a 0 pozdních bodů.

**Meze:** Jedna situace. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-dccd02fb44349779"></a>
#### 60. Noční pozdní hypo podle místního času

**ID:** `SYMBOL-dccd02fb44349779` · **Funkce:** `978–995` · **Původní název:** `test_a_nocturnal_delayed_hypo_is_flagged_in_local_time`

**Příprava:** Start 26. 8. 2026 16:00 UTC; body 3,5 a 3,3 od 480. minuty; vnořená [`test_a_nocturnal_delayed_hypo_is_flagged_in_local_time.to_local`](#symbol-83a55ca4aa3e5604) přičte 2 h.

**Požadovaný assert contract:** `hypo_late` a `hypo_late_nocturnal` `True` a čas nadiru končí `02:05`.

**Meze:** Pevný posun 2 h místo časového pásma. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-85af988c7d767110"></a>
#### 61. Denní pozdní hypo není noční

**ID:** `SYMBOL-85af988c7d767110` · **Funkce:** `998–1007` · **Původní název:** `test_an_evening_delayed_hypo_is_not_flagged_as_nocturnal`

**Příprava:** Start 8:00 UTC; body od 300. minuty; posun 2 h lambdou.

**Požadovaný assert contract:** `hypo_late` `True` a `hypo_late_nocturnal` `False`.

**Meze:** Komentář uvádí „~15:30 lokálně“, body jsou ale v 15:00 a 15:05 místního času; platí kód. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-f0659218867adf9b"></a>
#### 62. Hypo během aktivity se hlásí zvlášť

**ID:** `SYMBOL-f0659218867adf9b` · **Funkce:** `1010–1016` · **Původní název:** `test_hypo_during_the_activity_is_reported_separately`

**Příprava:** Čtyři body během do 3,4.

**Požadovaný assert contract:** `hypo_during` `True`, minimum 3,4 a `hypo_after` `False`.

**Meze:** Jedna řada. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-fad116911c4cfe7e"></a>
#### 63. Práh hypa se řídí cílem uživatele

**ID:** `SYMBOL-fad116911c4cfe7e` · **Funkce:** `1019–1029` · **Původní název:** `test_the_hypo_threshold_follows_the_users_target_not_a_hardcoded_value`

**Příprava:** Body 3,95 a 3,92; prahy 3,9 a 4,2.

**Požadovaný assert contract:** S prahem 3,9 `hypo_during` `False`, se 4,2 `True`.

**Meze:** Prahy jsou data testu; jejich klinická vhodnost se nehodnotí. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-8b11d3ef43499466"></a>
#### 64. Směr změny má mrtvé pásmo

**ID:** `SYMBOL-8b11d3ef43499466` · **Funkce:** `1046–1054` · **Dekorátor:** ř. 1036–1045 · **Původní název:** `test_direction_has_a_dead_band`

**Příprava:** Parametrizace `delta_values, expected`, 5 instancí: 8,0→5,0, 5,0→8,0, 7,0→7,2, 7,0→7,4 a jeden bod.

**Požadovaný assert contract:** Směr `down`, `up`, `flat`, `flat` a `None`; popisek směru je neprázdný.

**Meze:** Šířka pásma se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-be8d12ec66fbc7d0"></a>
#### 65. IOB na startu se čte z časové řady

**ID:** `SYMBOL-be8d12ec66fbc7d0` · **Funkce:** `1057–1073` · **Původní název:** `test_iob_at_start_is_read_from_the_timeline_not_recomputed`

**Příprava:** Dva záznamy IOB 3 a 40 min před startem (2,4 a 9,9 U).

**Požadovaný assert contract:** [`_load_iob_at_start`](../backend/aktivita-glykemie.md#symbol-1682da49747d5931) vrátí pro aktivitu 2,4.

**Meze:** IOB se nepočítá; výpočet IOB se nehodnotí. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-17cb97058eea3918"></a>
#### 66. Vzdálené IOB se nepoužije

**ID:** `SYMBOL-17cb97058eea3918` · **Funkce:** `1076–1086` · **Původní název:** `test_iob_far_from_the_start_is_not_used`

**Příprava:** Záznam 60 min před startem.

**Požadovaný assert contract:** Výsledek je prázdný slovník.

**Meze:** Mez blízkosti se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-14ce2d6b98d497b0"></a>
#### 67. Sacharidy kolem aktivity: nula není „nevíme“

**ID:** `SYMBOL-14ce2d6b98d497b0` · **Funkce:** `1089–1100` · **Původní název:** `test_carbs_around_the_activity_distinguish_zero_from_unknown`

**Příprava:** Jídla 30 min před (40 g) a 20 min po (15 g); jídlo bez gramů; prázdný seznam.

**Požadovaný assert contract:** [`_carbs_around`](../backend/aktivita-glykemie.md#symbol-18b283e1d6651e90) vrátí (55,0; 2; 0), (`None`; 1; 1) a (`None`; 0; 0).

**Meze:** Okno se nečte. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-bb73c925bec3d6c6"></a>
#### 68. Vzdálené jídlo se nepočítá

**ID:** `SYMBOL-bb73c925bec3d6c6` · **Funkce:** `1103–1107` · **Původní název:** `test_food_far_from_the_activity_is_not_counted`

**Příprava:** Jídla 3 h před a po.

**Požadovaný assert contract:** (`None`; 0; 0).

**Meze:** Dvě jídla. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-a0cac2ae2eed6801"></a>
#### 69. Záchranné sacharidy se nesčítají s jídlem

**ID:** `SYMBOL-a0cac2ae2eed6801` · **Funkce:** `1110–1122` · **Původní název:** `test_rescue_is_never_merged_into_the_food_carbs`

**Příprava:** Jídlo 30 g 20 min před, záchrana 16 g 7 h po startu.

**Požadovaný assert contract:** Sacharidy kolem 30,0 v 1 jídle a záchrana 16,0 v 1 záznamu.

**Meze:** Jedna kombinace. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-b8f58865415e70b8"></a>
#### 70. Aktivita bez subsportu a vzdálenosti je běžná

**ID:** `SYMBOL-b8f58865415e70b8` · **Funkce:** `1129–1140` · **Původní název:** `test_an_activity_without_sub_sport_and_without_distance_is_normal`

**Příprava:** Sport 10 bez subsportu a vzdálenosti.

**Požadovaný assert contract:** `sub_sport` a `distance_m` `None`, název „Trénink“, zátěž `LOAD_MIXED` s popiskem „smíšená“.

**Meze:** Jeden sport. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-1993b651243ee0a8"></a>
#### 71. Souhrn počítá, nepočítá průměry

**ID:** `SYMBOL-1993b651243ee0a8` · **Funkce:** `1143–1166` · **Původní název:** `test_the_summary_counts_but_never_averages`

**Příprava:** Běh s pozdním hypem a posilovna bez CGM.

**Požadovaný assert contract:** [`_summarize`](../backend/aktivita-glykemie.md#symbol-72d0158a2bc80516): pozdní hypo 1, hodnotitelné 1, aerobní 1 s 1 pozdním hypem, anaerobní 1 s popiskem „anaerobní“, pořadí aerobní před anaerobní a žádný klíč s `avg` ani `mean`.

**Meze:** Kontrola klíčů nejvyšší úrovně. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-856efbee9305448e"></a>
#### 72. Sekce reportu bez aktivit je prázdná

**ID:** `SYMBOL-856efbee9305448e` · **Funkce:** `1229–1235` · **Zmrazený rozsah (historie):** `1225–1231` · **Původní název:** `test_the_report_section_survives_a_period_without_a_single_activity`

**Příprava:** Vykreslení [`_render_activity_section`](#symbol-c86596c28f402830) s `None` a se slovníkem nedostupné sekce bez hodinek.

**Požadovaný assert contract:** Oba výsledky jsou prázdný řetězec.

**Meze:** Vykresluje se jen vyříznutý blok šablony. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-63573f12d7852c22"></a>
#### 73. Tichý příjem aktivit dostane jednu větu

**ID:** `SYMBOL-63573f12d7852c22` · **Funkce:** `1238–1245` · **Zmrazený rozsah (historie):** `1234–1241` · **Původní název:** `test_a_silent_activity_feed_gets_one_honest_sentence`

**Příprava:** Sekce nedostupná, hodinky aktivní.

**Požadovaný assert contract:** HTML nemá tabulku a obsahuje „nedorazila žádná dokončená aktivita“.

**Meze:** Celé znění věty se nekontroluje. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-a745ca92fc80aede"></a>
#### 74. Sekce se vykreslí a souhrn je před tabulkou

**ID:** `SYMBOL-a745ca92fc80aede` · **Funkce:** `1248–1288` · **Zmrazený rozsah (historie):** `1244–1284` · **Původní název:** `test_the_section_renders_and_puts_the_pattern_first`

**Příprava:** Dostupná sekce se dvěma aktivitami z [`_rendered_activity`](#symbol-3ce7aeac7e019459) (druhá bez subsportu, vzdálenosti a CGM).

**Požadovaný assert contract:** Karta „Pozdní hypo (4–12 h po)“ je před tabulkou, řádků tabulky jsou 3, HTML obsahuje „27.08. 02:05“, symbol měsíce, „bez dat“, „rescue“, „aerobní“ a „anaerobní“ a neobsahuje čtyři vyjmenované fráze doporučení.

**Meze:** Jiné formulace doporučení test nehledá. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-activities-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_activities_2026_08.py` · **Umístění:** `1–1288` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje, co se hlídá (aktivita jako osa, `sub_sport` nesmí přejít na NULL, pokažená aktivita nesmí shodit dávku ani vzorky, žádná doporučení k dávkování) a uvádí in-memory SQLite a běh s `--noconftest`. Na úrovni modulu nastaví `setdefault` pro `DATABASE_URL`, `JWT_SECRET_KEY` a `ADMIN_PASSWORD` (hodnoty se neopisují) a importuje `HTTPException`, `func`, `select`, SQLite `insert`, `async_sessionmaker`, `create_async_engine`, `Base`, čtyři modely, `routers.garmin_ciq`, `activity_glucose_service` jako `ags` a `sport_taxonomy` jako `tax`. Konstanta `NOW` (aktuální čas minus 30 min, komentář vysvětluje proč) nemá vlastní identitu. Nemá `pytestmark`; 17 asynchronních případů bez značky běží díky `asyncio_mode = auto`; 11 případů má `@pytest.mark.usefixtures("_sqlite_dialect")` a 8 je parametrizovaných.

<a id="symbol-5f8b7268013d4286"></a>
#### `setup_schema`

**ID:** `SYMBOL-5f8b7268013d4286` · **Umístění:** `71–73` · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen předá řízení; přepisuje [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z conftestu. Případy ji nežádají jménem.

<a id="symbol-b14ea3abaecdfd7e"></a>
#### `db`

**ID:** `SYMBOL-b14ea3abaecdfd7e` · **Umístění:** `77–97` · **Role:** pomocná definice

Fixture (`pytest_asyncio`), která přepisuje `db` z conftestu: SQLite `aiosqlite` v paměti s tabulkami aktivit, vzorků CIQ, realtime čtení a `IOBTimeline`, session bez expirace; po případu ji zavře a engine uvolní. Jménem ji žádají případy 11 až 22, 28 až 30, 65 a 66.

<a id="symbol-0f39e1b51677c84b"></a>
#### `_sqlite_dialect`

**ID:** `SYMBOL-0f39e1b51677c84b` · **Umístění:** `101–108` · **Role:** pomocná definice

Fixture: nahradí `garmin_ciq.pg_insert` SQLite variantou `insert`. Jménem ji žádný případ nežádá; používá ji 11 případů přes `usefixtures` (11 až 19, 21 a 22).

<a id="symbol-f87aa27956c54384"></a>
#### `_Ctx`

**ID:** `SYMBOL-f87aa27956c54384` · **Umístění:** `111–117` · **Role:** pomocná definice

Náhrada ověřených hodinek bez JWT: uživatel, prázdné `jti` a id zařízení. Podle výskytu jména ve zdroji ho žádný ze 74 případů modulu nevolá přímo; používá ho helper [`_post`](#symbol-8388deae342feb40).

<a id="symbol-e022cf36e109442e"></a>
#### `_Ctx.__init__` (vnořená funkce)

**ID:** `SYMBOL-e022cf36e109442e` · **Umístění:** `114–117` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-f87aa27956c54384)

Vstupy: uživatel (1) a zařízení (`venusq2-a1b2`). Založí objekt uživatele s `id`, `jti` `None` (komentář: přeskočí se `touch_last_seen`) a `token_device_id`.

<a id="symbol-6487f9aec0eb68a7"></a>
#### `_act`

**ID:** `SYMBOL-6487f9aec0eb68a7` · **Umístění:** `120–131` · **Role:** pomocná definice

Vstupy: minuty před `NOW` (90), trvání (2 700 s) a přepisy. Vrátí aktivitu ve tvaru z hodinek: začátek, konec, trvání, sport 1 a zdroj `history`. Podle výskytu jména ve zdroji ho používá 20 ze 74 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 11, 12, 13, 14, 15, 16, 17, 19, 20, 21, 22).

<a id="symbol-2c588346d7a8ba55"></a>
#### `_bounds`

**ID:** `SYMBOL-2c588346d7a8ba55` · **Umístění:** `134–138` · **Role:** pomocná definice

Bez vstupu. Vrátí meze `oldest_allowed` (`NOW` minus `MAX_ACTIVITY_AGE`) a `newest_allowed` (`NOW` plus `MAX_CLOCK_SKEW`). Podle výskytu jména ve zdroji ho používá 10 ze 74 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-8388deae342feb40"></a>
#### `_post`

**ID:** `SYMBOL-8388deae342feb40` · **Umístění:** `141–148` · **Role:** pomocná definice

Vstupy: DB, aktivity, metriky a zařízení. Zavolá [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) s [`BatchRequest`](../backend/garmin-ciq-prenos.md#symbol-13fc5be34573a942), kontextem [`_Ctx`](#symbol-f87aa27956c54384) a DB. Podle výskytu jména ve zdroji ho používá 12 ze 74 případů modulu (č. 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22).

<a id="symbol-fcf5a444434be902"></a>
#### `test_a_failure_in_activity_storage_never_loses_the_samples._boom` (vnořená funkce)

**ID:** `SYMBOL-fcf5a444434be902` · **Umístění:** `435–436` · **Role:** pomocná definice · **Vlastník:** [případ 9.21 `test_a_failure_in_activity_storage_never_loses_the_samples`](#symbol-fc2c286e9d88e15d)

Náhrada `_store_activities`: vyhodí `RuntimeError` o chybějící tabulce.

<a id="symbol-2978809ef0c369a4"></a>
#### `_fake_activity`

**ID:** `SYMBOL-2978809ef0c369a4` · **Umístění:** `501–512` · **Role:** pomocná definice

Vstupy: start (`NOW`), trvání (1 800 s), sport, subsport, vzdálenost a id. Vrátí `SimpleNamespace` aktivity. Podle výskytu jména ve zdroji ho používá 20 ze 74 případů modulu (č. 31, 32, 33, 34, 35, 40, 44, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 69, 70, 71).

<a id="symbol-c95adf97f819fb7d"></a>
#### `_cgm_series`

**ID:** `SYMBOL-c95adf97f819fb7d` · **Umístění:** `515–519` · **Role:** pomocná definice

Vstupy: start, posun v minutách, hodnoty a krok (5 min). Vrátí dvojice (čas, hodnota) od startu plus posun. Podle výskytu jména ve zdroji ho používá 17 ze 74 případů modulu (č. 31, 32, 33, 34, 36, 37, 38, 39, 57, 58, 59, 60, 61, 62, 63, 64, 71).

<a id="symbol-83a55ca4aa3e5604"></a>
#### `test_a_nocturnal_delayed_hypo_is_flagged_in_local_time.to_local` (vnořená funkce)

**ID:** `SYMBOL-83a55ca4aa3e5604` · **Umístění:** `985–986` · **Role:** pomocná definice · **Vlastník:** [případ 9.60 `test_a_nocturnal_delayed_hypo_is_flagged_in_local_time`](#symbol-dccd02fb44349779)

Vrátí čas plus 2 h jako náhradu převodu na místní čas.

<a id="symbol-c86596c28f402830"></a>
#### `_render_activity_section`

**ID:** `SYMBOL-c86596c28f402830` · **Umístění:** `1181–1207` · **Zmrazený rozsah (historie):** `1181–1203` · **Role:** pomocná definice

Vstup: data sekce aktivit. Přečte text `routers/report_html.py`, vyřízne blok od řádku `_ag = adv.get("activity_glucose") or {}` po komentář `# M208: ISF always visible`, odsadí ho a spustí `exec` v jmenném prostoru s escapovací lambdou, `EB`, [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f), obdobím 14 dní, `adv` a pěti funkcemi formátu čísel ze šablony. Vrátí `_sport_glucose_html`. Komentář nad helperem vysvětluje, proč se nevykresluje celý report. Podle výskytu jména ve zdroji ho používají 3 ze 74 případů modulu (č. 72, 73, 74).

<a id="symbol-3ce7aeac7e019459"></a>
#### `_rendered_activity`

**ID:** `SYMBOL-3ce7aeac7e019459` · **Umístění:** `1210–1226` · **Zmrazený rozsah (historie):** `1206–1222` · **Role:** pomocná definice

Vstup: přepisy. Vrátí položku sekce (běh v terénu 26. 8. 17:00–17:45, aerobní, 6 120 m, CGM 7,4 → 4,9, pozdní noční hypo 3,2 ve 2:05, IOB 1,8 U, 30 g jídla, 16 g záchrany, počty bodů a tep). Podle výskytu jména ve zdroji ho používá 1 ze 74 případů modulu (č. 74).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce (metody falešných tříd, falešné služby uvnitř případů a helperů) jsou podle `ROOT-UPRESNENI-VNORENE-FUNKCE.json` vedené jako pomocné definice s lexikálním vlastníkem a mají vlastní kotvu v oddílu svého modulu. Sedm lambd zmrazeného inventáře je v tabulce níže; vlastníkem je nejbližší obalující případ nebo helper.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-49815b9263b39fdb"></a>`SYMBOL-49815b9263b39fdb` · 310 (zmrazeno 308) | `_captured.lambda#1`, náhrada `tel._capture_event_dict` | [modul 3, helper `_captured`](#symbol-c03b6bd89ab4ce82) | Připojí úroveň a slovník události do seznamu zachycených. |
| <a id="symbol-471cfbbb0a5c693f"></a>`SYMBOL-471cfbbb0a5c693f` · 311 (zmrazeno 309) | `_captured.lambda#2`, náhrada `tel._enabled` | [modul 3, helper `_captured`](#symbol-c03b6bd89ab4ce82) | Vrátí `True` (telemetrie zapnutá). |
| <a id="symbol-647ea0472e290d04"></a>`SYMBOL-647ea0472e290d04` · 312 (zmrazeno 310) | `_captured.lambda#3`, náhrada `tel._capture_warnings` | [modul 3, helper `_captured`](#symbol-c03b6bd89ab4ce82) | Vrátí `True` (sběr varování zapnutý). |
| <a id="symbol-5ddba2a2296c59d4"></a>`SYMBOL-5ddba2a2296c59d4` · 75 | `_jeden_tik.lambda#1`, náhrada `database.AsyncSessionLocal` | [modul 4, helper `_jeden_tik`](#symbol-0056cd42be1930a4) | Vrátí nový kontext session `_Ctx`. |
| <a id="symbol-b57c3fa535e36d14"></a>`SYMBOL-b57c3fa535e36d14` · 314 | `test_obalka_system_ignoruje_not_configured.lambda#1`, náhrada `_scheduler_summary` | [případ 5.12 `test_obalka_system_ignoruje_not_configured`](#symbol-85d7bcb522683844) | Vrátí stav `ok` s prázdnými počty a položkami. |
| <a id="symbol-4866dde44f595f81"></a>`SYMBOL-4866dde44f595f81` · 1004 | `test_an_evening_delayed_hypo_is_not_flagged_as_nocturnal.lambda#1`, převod na místní čas pro `_build_item` | [případ 9.61 `test_an_evening_delayed_hypo_is_not_flagged_as_nocturnal`](#symbol-85af988c7d767110) | Vrátí čas plus 2 h. |
| <a id="symbol-5244ff0ffad60834"></a>`SYMBOL-5244ff0ffad60834` · 1194 | `_render_activity_section.lambda#1`, hodnota `_esc` v jmenném prostoru bloku | [modul 9, helper `_render_activity_section`](#symbol-c86596c28f402830) | Převede hodnotu na řetězec bez escapování. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název a docstring. Formulace jako „nikdy“, „žádná zelená“, „nic nezmizí“ nebo „železné pravidlo“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů pracuje s falešnou databází, která vrací předpřipravené odpovědi v pořadí dotazů: test tak hlídá tvar odpovědi a pořadí dotazů, ne SQL. Modul 9 používá vlastní SQLite v paměti a podstrčený SQLite dialekt pro `INSERT … ON CONFLICT`; produkce podle docstringu jede PostgreSQL. Několik případů kontroluje jen text zdroje (`inspect.getsource`, čtení souboru), ne běh. Tvrzení o produkčním chování se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 312 existujících identit k případům, pomocným definicím, registraci a vnořeným lambdám zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, hodinky ani telefon. `backend/tests/conftest.py` se znovu nečetl; jeho fixture vedou na přijatou referenci. Produkční moduly (služby dohledu, registr wearables, úlohy, telemetrie, normalizace chyb, úložiště souborů, routery jídel, Garmin a Garmin CIQ, služba aktivit a taxonomie sportů, šablona reportu), diagnostické skripty v `scripts/diagnostika/`, benchmark `backend/scripts/bench_report_90d.py` a mobilní `background_cgm_service.dart` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Testové moduly zmíněné v komentářích (např. per-metrika čerstvost Garminu, izolace uživatelů, jídla, widget v2) se nečetly. Soubor `backend/tests/test_entitlements.py` v revizi HEAD ani v pracovním stromu není (smazaný modul); jeho zastaralé identity se nepopisují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
