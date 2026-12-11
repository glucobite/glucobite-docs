# Testy dohledu: Garmin po metrikách a odmítnuté vzorky, oprávnění HC, kopie na NAS a pravdivý poplach, noční sada, not_started, očekávané zdroje, per-pacientský dohled a stáří chyb

**Vlastník oblasti:** vývoj / testy dohledu (admin-dashboard): čerstvost Garminu po metrikách a odmítnuté vzorky, nálezy oprávnění Health Connect, kopie záloh na NAS a pravdivý poplach o ní, noční běh celé testovací sady, stav not_started, očekávané zdroje pacienta, per-pacientský dohled a stáří chyb v poplachu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_nocni_sada_tri_stavy_2026_09_23.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností. Nové testy veřejného souboru mají karty „Nový symbol mimo zmrazený inventář“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_garmin_kroky_neschovaji_mrtvy_tep_2026_09_23.py` | `f18fc728b4c57f712271fa81edc8e3e8ad42e2d4c240622bf993c40f7efe4cad` | 180 |
| `admin-dashboard/tests/test_garmin_odmitnute_vzorky_jsou_videt_2026_09_24.py` | `d262f0ce92676ae6d299cce818299b5be9f456a1b56c8bba9ff560e7b2e8a1a4` | 193 |
| `admin-dashboard/tests/test_hc_permissions_nalez_ma_popisek_2026_09_21.py` | `3f0e417332f7504e4ac25c53456d9f21ddba2a5dfdbee7aac589dba7c176580f` | 179 |
| `admin-dashboard/tests/test_nas_copy_status_2026_09_02.py` | `88e61cf2962d53b94f0a15fb8ee793b8623955f96b4222af3d94a5e6c109ac71` | 836 |
| `admin-dashboard/tests/test_nas_poplach_rika_pravdu_2026_09_10.py` | `766ce1e690e5e7e255e7990c5b25eb1711a0b9f93c35c2fb3547b063c0414b91` | 483 |
| `admin-dashboard/tests/test_nocni_sada_tri_stavy_2026_09_23.py` | `e1d64dd3cdaa55c039230cb0cd9781c3763d2734a3defa69a1168a40eeb71be8` | 262 |
| `admin-dashboard/tests/test_not_started_nebarvi_platformu_2026_09_18.py` | `05db7513a8e8d0b27557e2d58c8587fbe8f1efb1f2c6101950df96d5abc1f622` | 96 |
| `admin-dashboard/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py` | `787cbcf3301a41db9eb8e147f7241237802cb501dab896748362c74d8f1329c3` | 156 |
| `admin-dashboard/tests/test_patients_ops_2026_08_31.py` | `267558ae90c2ebbe9dfa806aa980a3e9f3ad16de85c59e4e004b5d2415bace05` | 612 |
| `admin-dashboard/tests/test_poplach_rika_stari_chyby_2026_09_19.py` | `4404b6ba6f9db926a9b8524c3506c737ea488a8b3281c5dd082da33cd8f7d2e2` | 251 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla dohledu](../dohled/pravidla.md) · [Hlídač dohledu](../dohled/hlidac.md) · [Provozní potvrzenky](../dohled/provozni-potvrzenky.md) · [API klient dohledu](../dohled/api-klient.md) · [Hlídač v provozu](../../provoz/hlidac-dohledu.md)

Deset testových modulů dohledu (admin-dashboard) z 31. 8. až 24. 9. 2026 hlídá, aby dohled netvrdil víc, než ví: tři stavy (víme v pořádku, víme problém, nevíme) u Garminu, oprávnění Health Connect, potvrzenek záloh, noční testovací sady a očekávaných zdrojů pacienta, fail-closed síto per-pacientského řezu a pravdivé texty poplachů včetně stáří chyb. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o dohledu

Testy nedokládají, že dohled v provozu poplach opravdu doručí ani že stav na obrazovce odpovídá skutečnému serveru. Dokládají jen, co produkční funkce dohledu vrátí nad syntetickými daty: nad potvrzenkami zapsanými do dočasného adresáře, nad náhradními klienty backendu a nad odpověďmi podstrčenými fixture, a v několika případech co obsahují zdrojové texty šablon, skriptů a backendu. Příklady:

- [Modul 1, případ 8](#symbol-2b1418a4045aa888): když kroky tečou a tep je tři dny mrtvý, poplach o toku dat odejde a jmenuje tep a stres.
- [Modul 2, případ 12](#symbol-0d313dc83748ed11): odmítání vzorků serverem se ukáže na `/system`, ale poplach nevyvolá.
- [Modul 3, případ 3](#symbol-81f19aa66c6f6630): neznámé oprávnění Health Connect říká „nevíme“, chybějící ne.
- [Modul 4, případ 11](#symbol-f997432619425441): potvrzenka kopie na NAS je v pořádku do 51 h a chybná od 53 h.
- [Modul 4, případ 17](#symbol-d4491914c0f228e6): poplach o záloze odejde až za poplachem o pacientovi.
- [Modul 5, případ 2](#symbol-0af19ba6934ec580): zestárlá potvrzenka vede na zprávu „nevíme, jestli kopie proběhla“ s cestou k logu, ne na „neproběhla“.
- [Modul 5, případ 8](#symbol-2b97ff2fc40cf848): zestárlá potvrzenka přesto dál budí.
- [Modul 6, případ 3](#symbol-e250c1996f02a321): zelená noční sada s méně než 100 prošlými testy je „nevíme“.
- [Modul 7, případ 1](#symbol-41aab0f1222fb3be): stav `not_started` nebarví platformu.
- [Modul 8, případ 6](#symbol-3c05b1622fd2e12b): bez souhlasu se očekávané zdroje pacienta nekreslí.
- [Modul 9, případ 2](#symbol-631a4a66b1f58b8c): desetinné číslo (glykémie) v řezu pacientů vede k odmítnutí celého řezu.
- [Modul 9, případ 27](#symbol-a0402bcea2f581f5): pacient ve stavu `degraded` nebudí.
- [Modul 10, případ 1](#symbol-7d678d01228deb98): chyba stará šest dní se v poplachu hlásí „naposledy před 6 d“.

Případy volají produkční pravidla, čtečky potvrzenek, hlídač a klienta dohledu přímo; produkční moduly `app/*`, šablony a `dashboard.js` se zde nečetly (kromě řetězců, které čtou samy testy) a odkazy vedou na jejich přijaté reference. Fixture `admin_client` a `fake_api` a helpery `envelope`, `patient`, `patient_ops_data` a `FakeApiClient` jsou z nečteného `admin-dashboard/tests/conftest.py`; helpery z `tests.test_alerting` a `tests.test_dnd_unknown_je_v_nalezech_2026_09_21` patří souběžným dávkám a zde se nečetly.

V souborech je 251 evidovaných identit: 166 terminálních test cases, 65 vlastních pomocných definic (30 definic nejvyšší úrovně včetně tříd, 12 metod tříd, 20 pojmenovaných vnořených funkcí a 3 vnořené třídy; z těchto 23 vnořených definic mimo metody jich 20 leží v případech a 3 v helperech), 10 vnořených lambd (8 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Čas je v sekundách (`age_seconds`, `stale_after_seconds`), minutách, hodinách (`age_hours`, prahy `*_STALE_AFTER_HOURS`) a dnech; velikosti záloh v bajtech (`db_bytes` a podobně); počty testů, vzorků, dávek a výskytů chyb jako počet. Glykémie se na stránce objevuje jen jako syntetická hodnota 3,1 mmol/l v jednom případě síta (modul 9), kterou dohled musí odmítnout. Čísla v testech jsou syntetická vstupní data nebo očekávané texty; dokládají, co program podle testu vypíše, nikoli správnost provozu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md) — stav potvrzenky kopie na NAS a hlavní zálohy, prahy 36 h a 52 h, mechanismus kopie a souhrn pěti dokladů (moduly 4 a 5).
- [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md) — stav dokladu celé backendové sady, práh 26 h, dolní mez 100 prošlých testů a deník selhání (modul 6).

Vazby jsou dohledané podle volaného produkčního kódu v `vypocty-vyznam.json` (`symbol_names` čteček `read_status`, `choose_nas_copy` a `read_test_gate_status`; souhrn `snapshot` je skládá). Pravidla souhrnů Garminu, nálezů pacienta, hlídače poplachů, síta řezu a popisku stáří chyby mezi symboly výpočetních karet nejsou; tyto případy uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_garmin_kroky_neschovaji_mrtvy_tep_2026_09_23.py`

**Zdroj:** `admin-dashboard/tests/test_garmin_kroky_neschovaji_mrtvy_tep_2026_09_23.py`

Modul dohledu podle docstringu (backlog `GB-CIQ-FRESH`, 23. 9. 2026) zamyká čerstvost Garminu po metrikách: backend dřív měřil Garmin nejnovějším řádkem, který byl vždy z kroků, takže řádek svítil zeleně i s tepem mrtvým tři dny (27. 8. 2026). Řádek `garmin` teď nese pole `metrics` a stav řádku je podle docstringu nejhorší ze známých metrik; `unknown_metric` znamená, že metriku zatím nikdo neposlal. Případy kontrolují popisky v `app.policy`, souhrn [`garmin_metric_summary`](../dohled/pravidla.md#symbol-766939136f196406), text stránky `/system` a poplach hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491). Toky skládá [`_flow`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d235c671429e7739) z modulu `test_cgm_jako_skupina_2026_09_07`, metriku helper [`_metric`](#symbol-1b5f157ef66d54b4); modulová konstanta `GARMIN_27_SRPNA` je řádek Garminu ve stavu `stale` se dvěma mrtvými metrikami (tep, stres), dvěma živými a neposlaným SpO₂. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor patří do souběžné dávky W2-46, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Funkce `envelope` je importovaná ze stejného nečteného souboru. Případy jsou synchronní, bez asynchronních funkcí; cyklus hlídače spouští `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-365138030c21e52a"></a>
#### 1. Stav „metriku nikdo neposlal“ má popisek, který říká „nevíme“

**ID:** `SYMBOL-365138030c21e52a` · **Funkce:** `68–74` · **Původní název:** `test_unknown_metric_ma_popisek_a_rika_nevime`

**Příprava:** Trojice `GARMIN_METRIC_STATE_LABELS[GARMIN_METRIC_UNKNOWN]` z `app.policy`.

**Požadovaný assert contract:** Ikona je otazník; krátký text obsahuje `nikdo` i `neposlal` a neobsahuje `v pořádku` ani `porucha`; nápověda obsahuje `NEVÍME` nebo `nevíme`.

**Meze:** Kontroluje jen tuto jednu položku mapy. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-2c63398a3a97df08"></a>
#### 2. Každá metrika backendu má český název

**ID:** `SYMBOL-2c63398a3a97df08` · **Funkce:** `77–85` · **Původní název:** `test_kazda_metrika_backendu_ma_cesky_nazev`

**Příprava:** Množina jedenácti klíčů metrik napsaná v testu (podle docstringu opsaná z `backend/services/garmin_metric_freshness.METRIC_KIND`, bez importu).

**Požadovaný assert contract:** Všech jedenáct klíčů je mezi klíči `GARMIN_METRIC_LABELS`.

**Meze:** Shodu se skutečným seznamem backendu test nekontroluje; obsah popisků nečte. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-21364c323f84a6ea"></a>
#### 3. Souhrn rozřadí mrtvé a neposlané metriky

**ID:** `SYMBOL-21364c323f84a6ea` · **Funkce:** `90–96` · **Původní název:** `test_souhrn_rozradi_stale_a_unknown`

**Příprava:** [`garmin_metric_summary`](../dohled/pravidla.md#symbol-766939136f196406) nad konstantou `GARMIN_27_SRPNA`.

**Požadovaný assert contract:** `present` je `True`; `stale` je `["heart_rate", "stress"]`, `unknown` je `["spo2"]`; `stale_label` je `tep, stres` a `unknown_label` je `SpO₂`.

**Meze:** Jen tento jeden vstup; pořadí v seznamech je dané vstupem. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-10b98c32592d0193"></a>
#### 4. Starší backend bez metrik: o metrikách nic

**ID:** `SYMBOL-10b98c32592d0193` · **Funkce:** `99–102` · **Původní název:** `test_starsi_backend_bez_metrik_netvrdi_nic`

**Příprava:** [`garmin_metric_summary`](../dohled/pravidla.md#symbol-766939136f196406) nad tokem z [`_flow`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d235c671429e7739) (`garmin`, `ok`, 120 s) bez pole `metrics`.

**Požadovaný assert contract:** `present` je `False`; `stale`, `unknown` i `rows` jsou prázdné seznamy.

**Meze:** Jen jeden tvar řádku bez pole. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-5f80e6135873b9ae"></a>
#### 5. Souhrn přežije nesmyslný vstup

**ID:** `SYMBOL-5f80e6135873b9ae` · **Funkce:** `105–108` · **Původní název:** `test_souhrn_prezije_nesmysl`

**Příprava:** Pět vadných vstupů: `None`, `3`, řetězec `garmin`, `metrics` jako řetězec a `metrics` se seznamem s `None` a s číselným klíčem.

**Požadovaný assert contract:** Pro každý vstup volání [`garmin_metric_summary`](../dohled/pravidla.md#symbol-766939136f196406) nespadne a `stale` i `unknown` jsou prázdné.

**Meze:** Ostatní pole výsledku test nečte. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-11c3de2933317500"></a>
#### 6. Stránka `/system` vypíše, která metrika nechodí

**ID:** `SYMBOL-11c3de2933317500` · **Funkce:** `113–122` · **Původní název:** `test_system_vypise_ktera_metrika_nechodi`

**Příprava:** Fixture `fake_api` dostane v odpovědi `/system` seznam `ingest` s tokem Dexcomu (`ok`) a `GARMIN_27_SRPNA`; text stránky přes `admin_client.get("/system")`.

**Požadovaný assert contract:** Text obsahuje `system.ingest[garmin].metrics`, `NECHODÍ: tep, stres`, `nikdo zatím neposlal: SpO₂` a `naposledy před 2 min`.

**Meze:** Hledá řetězce v celé stránce, ne v konkrétním řádku; odznak `stale`, o kterém mluví komentář, test nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-1cd5acb4f0e97b7b"></a>
#### 7. Bez metrik stránka přizná, že kroky umějí schovat tep

**ID:** `SYMBOL-1cd5acb4f0e97b7b` · **Funkce:** `125–129` · **Původní název:** `test_system_bez_metrik_prizna_ze_kroky_umeji_schovat_tep`

**Příprava:** Seznam `ingest` jen s tokem Garminu (`ok`, 120 s) bez `metrics`; text stránky `/system`.

**Požadovaný assert contract:** Text obsahuje `neposlal čerstvost per metrika` a `schovat mrtvý tep`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-2b1418a4045aa888"></a>
#### 8. Poplach jde ven a jmenuje mrtvou metriku

**ID:** `SYMBOL-2b1418a4045aa888` · **Funkce:** `134–147` · **Původní název:** `test_poplach_jde_ven_a_rekne_kterou_metriku`

**Příprava:** Toky Dexcom (`ok`) a `GARMIN_27_SRPNA`. Hlídač z [`_watcher`](alarm-cgm-hlidani-data-a-epizody.md#symbol-94e7233f44162f59) zapisuje zprávy do seznamu `sent`; jeho klient je nahrazen klientem z [`_client_for`](alarm-cgm-hlidani-data-a-epizody.md#symbol-39e98a180b86ce20) nad bloky z [`_sources`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d90f60713d0bf79f); jeden cyklus [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Zpráva komponenty `ingest_pipeline` je právě jedna; obsahuje `Garmin` a `nechodí tep, stres` a neobsahuje `NEPŘITÉKÁ GLYKÉMIE`.

**Meze:** Jen jeden cyklus; připomínky ani zotavení test nezkouší. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-125ec77a647e82a7"></a>
#### 9. Neposlaná metrika sama poplach nevyrobí

**ID:** `SYMBOL-125ec77a647e82a7` · **Funkce:** `150–160` · **Původní název:** `test_unknown_metric_sama_poplach_nevyrobi`

**Příprava:** Řádek Garminu `ok` s metrikami tep a kroky `ok` a SpO₂ `unknown_metric`; tok Dexcomu `ok`. Hlídač z [`_watcher`](alarm-cgm-hlidani-data-a-epizody.md#symbol-94e7233f44162f59) zapisuje zprávy do seznamu `sent`; jeho klient je nahrazen klientem z [`_client_for`](alarm-cgm-hlidani-data-a-epizody.md#symbol-39e98a180b86ce20) nad bloky z [`_sources`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d90f60713d0bf79f); jeden cyklus [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Žádná zpráva komponenty `ingest_pipeline` není.

**Meze:** Jiné komponenty test nefiltruje; že cyklus opravdu hodnotil, zde neověřuje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-8c28290e7e3cb939"></a>
#### 10. Zpráva bez metrik zůstává jako dřív

**ID:** `SYMBOL-8c28290e7e3cb939` · **Funkce:** `163–171` · **Původní název:** `test_zprava_bez_metrik_zustava_jako_driv`

**Příprava:** Toky Dexcom (`ok`) a Garmin `stale` se stářím 4 h bez `metrics`. Hlídač z [`_watcher`](alarm-cgm-hlidani-data-a-epizody.md#symbol-94e7233f44162f59) zapisuje zprávy do seznamu `sent`; jeho klient je nahrazen klientem z [`_client_for`](alarm-cgm-hlidani-data-a-epizody.md#symbol-39e98a180b86ce20) nad bloky z [`_sources`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d90f60713d0bf79f); jeden cyklus [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** Zpráva `ingest_pipeline` je právě jedna, obsahuje `Garmin` a neobsahuje `nechodí`.

**Meze:** Úplné znění zprávy test nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-a0b09c8c785346b0"></a>
#### 11. Importovaná funkce `envelope` vrací stav ok

**ID:** `SYMBOL-a0b09c8c785346b0` · **Funkce:** `174–175` · **Původní název:** `test_envelope_helper_je_pouzity`

**Příprava:** Funkce `envelope` z nečteného `admin-dashboard/tests/conftest.py` bez argumentů.

**Požadovaný assert contract:** Pole `state` výsledku je `ok`.

**Meze:** Podle názvu jen potvrzuje použití importu; jiné chování modulu nekontroluje. Vazba: bez CALC karty (případ jen ověří, že importovaná funkce vrací stav ok).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-garmin-kroky-neschovaji-mrtvy-tep-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_garmin_kroky_neschovaji_mrtvy_tep_2026_09_23.py` · **Umístění:** `1–180` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čerstvost Garminu po metrikách (23. 9. 2026, backlog `GB-CIQ-FRESH`) a pět zamykaných bodů. Importuje `asyncio`, z `app.policy` konstanty `GARMIN_METRIC_LABELS`, `GARMIN_METRIC_STATE_LABELS`, `GARMIN_METRIC_UNKNOWN` a funkci `garmin_metric_summary`, `envelope` z `tests.conftest` a `_client_for`, `_flow`, `_sources` a `_watcher` z `tests.test_cgm_jako_skupina_2026_09_07`. Konstanta `GARMIN_27_SRPNA` (ř. 53–63) nemá vlastní identitu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-1b5f157ef66d54b4"></a>
#### `_metric`

**ID:** `SYMBOL-1b5f157ef66d54b4` · **Umístění:** `45–49` · **Role:** pomocná definice

Vstupy: klíč metriky, stav a stáří v sekundách (nebo `None`). Vrátí slovník metriky: druh `daily` pro `spo2`, jinak `realtime`; čerstvost odvozenou ze stavu (`ok` na `fresh`, `degraded` na `aging`, `stale` na `stale`, jinak `unknown`) a čas posledního příjmu jen při známém stáří. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 9); dále deklarace modulu na ř. 57, 58, 59, 60, 61. Z dalších modulů této stránky ho podle výskytu jména volá modul 2 (přes import modulu).

## Modul 2: `test_garmin_odmitnute_vzorky_jsou_videt_2026_09_24.py`

**Zdroj:** `admin-dashboard/tests/test_garmin_odmitnute_vzorky_jsou_videt_2026_09_24.py`

Modul dohledu podle docstringu (backlog `GB-CIQ-REJECTED`, 24. 9. 2026) hlídá, že co server z hodinek odmítl, je vidět na `/system`. `POST /garmin-ciq/batch` podle docstringu neznámou metriku a vadné vzorky tiše zahodí; backend teď v řádku `garmin` posílá pole `rejected` (počítadlo v paměti procesu od startu backendu). Případy kontrolují popisky v `app.policy`, souhrn [`garmin_reject_summary`](../dohled/pravidla.md#symbol-822f84beab056104), text stránky `/system` a to, že odmítání nevyvolá poplach hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491). Řádek Garminu skládá helper [`_garmin`](#symbol-091425ba694b5d74) z [`_flow`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d235c671429e7739) a metrik z [`_metric`](#symbol-1b5f157ef66d54b4) (modul 1 této stránky); modulové konstanty `ODMITA` (stav `rejecting`, 83 zahozených vzorků ve 41 dávkách, z toho 82 neznámých metrik), `NIC` (stav `ok`, 0) a `NEVIME` (stav `unknown`, 0 dávek) jsou tři bloky `rejected`. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor patří do souběžné dávky W2-46, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Případy jsou synchronní, bez asynchronních funkcí; cyklus hlídače spouští `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-e2d75489ecc5e7cf"></a>
#### 1. Tři stavy mají popisek a „nevíme“ není v pořádku

**ID:** `SYMBOL-e2d75489ecc5e7cf` · **Funkce:** `71–80` · **Původní název:** `test_tri_stavy_maji_popisek_a_nevime_neni_ok`

**Příprava:** Mapa `GARMIN_REJECT_STATE_LABELS` a konstanta `GARMIN_REJECT_UNKNOWN` z `app.policy`.

**Požadovaný assert contract:** Klíče mapy jsou přesně `ok`, `rejecting` a hodnota `GARMIN_REJECT_UNKNOWN`. U neznámého stavu je ikona otazník, krátký text obsahuje `nevíme` a ne `v pořádku`, nápověda malými písmeny obsahuje `nevíme`. Ikona `ok` je `✅`, ikona `rejecting` je `🔴` a nápověda `rejecting` obsahuje `nepípá`.

**Meze:** Úplné znění popisků test nekontroluje. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-fb607ae41696eaca"></a>
#### 2. Každý důvod zahození má český popisek

**ID:** `SYMBOL-fb607ae41696eaca` · **Funkce:** `83–94` · **Původní název:** `test_kazdy_duvod_zahozeni_ma_cesky_popisek`

**Příprava:** Množina dvanácti důvodů napsaná v testu (podle docstringu opsaná z volání `_reject` v `backend/routers/garmin_ciq.py`, bez importu) a mapa `GARMIN_REJECT_REASON_LABELS`.

**Požadovaný assert contract:** Všech dvanáct důvodů je mezi klíči mapy; u každé položky mapy je popisek neprázdný a liší se od klíče.

**Meze:** Shodu se skutečným seznamem backendu test nekontroluje. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-29ce048a67c6b0f1"></a>
#### 3. Souhrn říká kolik a čeho

**ID:** `SYMBOL-29ce048a67c6b0f1` · **Funkce:** `99–106` · **Původní název:** `test_souhrn_rika_kolik_a_ceho`

**Příprava:** [`garmin_reject_summary`](../dohled/pravidla.md#symbol-822f84beab056104) nad řádkem z [`_garmin`](#symbol-091425ba694b5d74) s blokem `ODMITA`.

**Požadovaný assert contract:** `present` je `True` a `state` je `rejecting`; `total` je 83 a `batches` 41; dvojice popisek a počet v `reasons` jsou v pořadí `hodnota mimo rozsah` 1 a `neznámá metrika` 82; `unknown_label` je `hrv (80×), vo2max (2×)`.

**Meze:** Jen tento jeden vstup. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-ee628bac4ef8d36c"></a>
#### 4. Starší backend bez pole `rejected` je „nevíme“

**ID:** `SYMBOL-ee628bac4ef8d36c` · **Funkce:** `109–114` · **Původní název:** `test_starsi_backend_bez_pole_je_nevime`

**Příprava:** Řádek z [`_garmin`](#symbol-091425ba694b5d74) s `None`, z něhož test klíč `rejected` odstraní; souhrn [`garmin_reject_summary`](../dohled/pravidla.md#symbol-822f84beab056104).

**Požadovaný assert contract:** `present` je `False`, `state` se rovná `GARMIN_REJECT_UNKNOWN` a `icon` je ikona otazníku.

**Meze:** Jen jeden tvar řádku. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-abcc1d1869910793"></a>
#### 5. Hodnota `null` (počítadlo selhalo) je „nevíme“

**ID:** `SYMBOL-abcc1d1869910793` · **Funkce:** `117–119` · **Původní název:** `test_null_kdyz_pocitadlo_selhalo_je_nevime`

**Příprava:** Řádek z [`_garmin`](#symbol-091425ba694b5d74) s `rejected` rovným `None`; souhrn [`garmin_reject_summary`](../dohled/pravidla.md#symbol-822f84beab056104).

**Požadovaný assert contract:** `present` je `False` a `state` se rovná `GARMIN_REJECT_UNKNOWN`.

**Meze:** Ikonu ani jiná pole test nečte. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-692b2299705efe16"></a>
#### 6. Souhrn přežije nesmyslný vstup

**ID:** `SYMBOL-692b2299705efe16` · **Funkce:** `122–129` · **Původní název:** `test_souhrn_prezije_nesmysl`

**Příprava:** Čtyři vadné vstupy: `None`, `3`, `rejected` jako řetězec a blok `rejected` se stavem 7, `by_reason` jako seznamem, `unknown_metrics` se smíšenými typy a `total` jako `True`.

**Požadovaný assert contract:** Pro každý vstup je `state` rovno `GARMIN_REJECT_UNKNOWN`, `reasons` i `unknown_metrics` jsou prázdné a `total` je 0.

**Meze:** Ostatní pole test nečte. Vazba: bez CALC karty (souhrn dohledu nad blokem backendu není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-60224d51fe9081e4"></a>
#### 7. Stránka `/system` vypíše kolik a čeho server odmítá

**ID:** `SYMBOL-60224d51fe9081e4` · **Funkce:** `134–143` · **Původní název:** `test_system_vypise_co_server_odmita`

**Příprava:** Fixture `fake_api` dostane v `/system` seznam `ingest` s tokem Dexcomu (`ok`) a řádkem z [`_garmin`](#symbol-091425ba694b5d74) s `ODMITA`; text stránky přes `admin_client`.

**Požadovaný assert contract:** Text obsahuje `system.ingest[garmin].rejected`, `server odmítá`, `zahozeno <strong>83</strong>`, `neznámá metrika 82×` a `metriky, které server nezná: hrv (80×), vo2max (2×)`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-fb361a03370a2545"></a>
#### 8. Stránka řekne „nic se neodmítá“

**ID:** `SYMBOL-fb361a03370a2545` · **Funkce:** `146–150` · **Původní název:** `test_system_rekne_nic_se_neodmita`

**Příprava:** Seznam `ingest` jen s řádkem z [`_garmin`](#symbol-091425ba694b5d74) s blokem `NIC`; text stránky `/system`.

**Požadovaný assert contract:** Text obsahuje `✅ <strong>nic se neodmítá</strong>` a neobsahuje `server odmítá`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-29b80b84e5309db8"></a>
#### 9. U „nevíme“ stránka nesvítí zeleně

**ID:** `SYMBOL-29b80b84e5309db8` · **Funkce:** `153–158` · **Původní název:** `test_system_u_nevime_neni_zelena`

**Příprava:** Seznam `ingest` s řádkem z [`_garmin`](#symbol-091425ba694b5d74) s blokem `NEVIME`; text stránky `/system`.

**Požadovaný assert contract:** Text obsahuje ikonu otazníku a za ní `<strong>nevíme</strong>` a `0 dávek` a neobsahuje `nic se neodmítá`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-42fdce7584f68f2c"></a>
#### 10. Starší backend: stránka netvrdí nic

**ID:** `SYMBOL-42fdce7584f68f2c` · **Funkce:** `161–167` · **Původní název:** `test_system_starsi_backend_netvrdi_nic`

**Příprava:** Řádek z [`_garmin`](#symbol-091425ba694b5d74) bez klíče `rejected`; text stránky `/system`.

**Požadovaný assert contract:** Text obsahuje `system.ingest[garmin].rejected` a `netvrdíme nic`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-6537bca9a484af1c"></a>
#### 11. Odstavec o odmítání není odznak stavu

**ID:** `SYMBOL-6537bca9a484af1c` · **Funkce:** `170–178` · **Původní název:** `test_system_odstavec_neni_status_badge`

**Příprava:** Řádek z [`_garmin`](#symbol-091425ba694b5d74) s `ODMITA`; text stránky `/system`. Test najde první výskyt `data-code="system.ingest[garmin].rejected"` a vezme úsek od posledního `<p` před ním.

**Požadovaný assert contract:** V úseku není `status-badge` ani `data-alert-state`.

**Meze:** Kontroluje jen otevírací značku odstavce před kódem; podle docstringu počítá `dashboard.js` stav platformy z `.status-badge`, to zde neověřuje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-0d313dc83748ed11"></a>
#### 12. Odmítání nepošle žádný poplach

**ID:** `SYMBOL-0d313dc83748ed11` · **Funkce:** `183–193` · **Původní název:** `test_odmitani_neposle_zadny_poplach`

**Příprava:** Toky Dexcom (`ok`) a řádek z [`_garmin`](#symbol-091425ba694b5d74) s `ODMITA`. Hlídač z [`_watcher`](alarm-cgm-hlidani-data-a-epizody.md#symbol-94e7233f44162f59) se seznamem `sent`, klient z [`_client_for`](alarm-cgm-hlidani-data-a-epizody.md#symbol-39e98a180b86ce20) nad [`_sources`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d90f60713d0bf79f); jeden cyklus [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe).

**Požadovaný assert contract:** Žádná zpráva komponenty `ingest_pipeline` není a `watcher._critical["ingest_pipeline"]` je `False` (podle komentáře pojistka, že cyklus opravdu hodnotil).

**Meze:** Jen jeden cyklus; jiné komponenty test nefiltruje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-garmin-odmitnute-vzorky-jsou-videt-2026-09-24"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_garmin_odmitnute_vzorky_jsou_videt_2026_09_24.py` · **Umístění:** `1–193` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: odmítnuté vzorky Garminu na `/system` (24. 9. 2026, backlog `GB-CIQ-REJECTED`) a šest zamykaných bodů. Importuje `asyncio`, z `app.policy` `GARMIN_REJECT_REASON_LABELS`, `GARMIN_REJECT_STATE_LABELS`, `GARMIN_REJECT_UNKNOWN` a `garmin_reject_summary`, helpery `_client_for`, `_flow`, `_sources` a `_watcher` z `tests.test_cgm_jako_skupina_2026_09_07` a `_metric` z modulu 1. Konstanty `ODMITA`, `NIC` a `NEVIME` (ř. 50–66) nemají vlastní identitu.

<a id="symbol-091425ba694b5d74"></a>
#### `_garmin`

**ID:** `SYMBOL-091425ba694b5d74` · **Umístění:** `41–47` · **Role:** pomocná definice

Vstupy: blok `rejected` a stav řádku (výchozí `ok`). Vrátí tok z [`_flow`](alarm-cgm-hlidani-data-a-epizody.md#symbol-d235c671429e7739) (`garmin`, zadaný stav, 120 s) doplněný o `configured` `True`, metriky tep (`ok`, 60 s) a kroky (`ok`, 120 s) z [`_metric`](#symbol-1b5f157ef66d54b4) a zadaný blok `rejected`. Podle výskytu jména ve zdroji ho používá 9 z 12 případů modulu (č. 3, 4, 5, 7, 8, 9, 10, 11, 12).

## Modul 3: `test_hc_permissions_nalez_ma_popisek_2026_09_21.py`

**Zdroj:** `admin-dashboard/tests/test_hc_permissions_nalez_ma_popisek_2026_09_21.py`

Modul dohledu podle docstringu (21. 9. 2026, dávka C4) hlídá, že nálezy `hc_permissions_missing` a `hc_permissions_unknown` o oprávnění k Health Connectu dojdou česky na obrazovku `/patients` i do notifikace. Podle docstringu vznikají z pole tepu `hc_permissions_granted` (bool nebo `None`) přidávaného backendem; `_missing` je výsledek, `_unknown` neznalost, a popisky se nesmí prohodit ani slít. Text nálezu dává [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4), zprávu hlídače [`patient_definitions`](../dohled/hlidac.md#symbol-5be935edfb06d016), stránku přes fixture. Modulové konstanty `MISSING` a `UNKNOWN` jsou oba klíče, `_CARD_OK`, `_CARD_BAD` a `_CARD_UNKNOWN` tři očekávané věty karty „Oprávnění“. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor patří do souběžné dávky W2-46, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Řádky pacienta skládají funkce `envelope`, `patient` a `patient_ops_data` z nečteného `admin-dashboard/tests/conftest.py`; `_template_reason_keys` z `tests.test_dnd_unknown_je_v_nalezech_2026_09_21` (modul souběžné dávky W2-47, zde nečten) dává klíče inline mapy šablony. Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-8d5f7d5fd92c5932"></a>
#### 1. Chybějící oprávnění HC má český popisek pro zprávu

**ID:** `SYMBOL-8d5f7d5fd92c5932` · **Funkce:** `42–48` · **Původní název:** `test_hc_permissions_missing_ma_cesky_popisek_pro_zpravu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) pro klíč `hc_permissions_missing`.

**Požadovaný assert contract:** Text se liší od klíče a obsahuje `Health Connect`, `oprávnění`, `nechodí` a `nebudou`.

**Meze:** Úplné znění test nekontroluje. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-475c899aa9b0ce0d"></a>
#### 2. Neznámé oprávnění HC má český popisek pro zprávu

**ID:** `SYMBOL-475c899aa9b0ce0d` · **Funkce:** `51–55` · **Původní název:** `test_hc_permissions_unknown_ma_cesky_popisek_pro_zpravu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) pro klíč `hc_permissions_unknown`.

**Požadovaný assert contract:** Text se liší od klíče a obsahuje `Health Connect` a `oprávnění`.

**Meze:** Úplné znění test nekontroluje. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-81f19aa66c6f6630"></a>
#### 3. „Nevíme“ jen u neznámého stavu

**ID:** `SYMBOL-81f19aa66c6f6630` · **Funkce:** `60–63` · **Původní název:** `test_unknown_rika_nevime_a_missing_ne`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) pro oba klíče.

**Požadovaný assert contract:** Text `_unknown` obsahuje `nevíme`; text `_missing` ho neobsahuje.

**Meze:** Jen slovo `nevíme` v tomto tvaru. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-dbf5de1befeaa533"></a>
#### 4. Neznámý stav netvrdí, že oprávnění chybí

**ID:** `SYMBOL-dbf5de1befeaa533` · **Funkce:** `66–70` · **Původní název:** `test_unknown_netvrdi_ze_opravneni_chybi`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) pro `hc_permissions_unknown`.

**Požadovaný assert contract:** Text neobsahuje `nemá`, `nechodí` ani `nebudou`.

**Meze:** Jiné formulace chybění test nehledá. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-3f30ac807b7cb0a2"></a>
#### 5. Popisky HC nehádají příčinu

**ID:** `SYMBOL-3f30ac807b7cb0a2` · **Funkce:** `75–83` · **Původní název:** `test_popisky_hc_nehadaji_pricinu`

**Příprava:** [`patient_reason_text`](../dohled/pravidla.md#symbol-bfe63340529171d4) pro oba klíče převedený na malá písmena.

**Požadovaný assert contract:** Žádný z obou textů neobsahuje `?` ani řetězce `odebral`, `odebráno`, `starší`, `apk` a `nová instalace`.

**Meze:** Hádání příčiny jinými slovy test nezachytí. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-ea27c2ddec1d578e"></a>
#### 6. Chybějící oprávnění je na stránce pacienta jako nález

**ID:** `SYMBOL-ea27c2ddec1d578e` · **Funkce:** `88–93` · **Původní název:** `test_hc_permissions_missing_je_na_strance_pacienta_jako_nalez`

**Příprava:** Řádek z `patient` (stav `degraded`, nález `hc_permissions_missing`) zabalený přes `patient_ops_data` a `envelope` do `fake_api.patient_ops`; text `/patients` přes `admin_client`.

**Požadovaný assert contract:** Text obsahuje `appka nemá oprávnění k Health Connectu` a `nechodí a nebudou`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-928c0db7ab18d2fc"></a>
#### 7. Neznámé oprávnění je na stránce pacienta jako nález

**ID:** `SYMBOL-928c0db7ab18d2fc` · **Funkce:** `96–102` · **Původní název:** `test_hc_permissions_unknown_je_na_strance_pacienta_jako_nalez`

**Příprava:** Řádek z `patient` (stav `unknown`, nález `hc_permissions_unknown`) ve `fake_api.patient_ops`; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `telefon neřekl, jestli má appka oprávnění k Health Connectu` a neobsahuje `appka nemá oprávnění k Health Connectu`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-de215b668fb0ad1a"></a>
#### 8. Chybějící oprávnění dojde do notifikace česky

**ID:** `SYMBOL-de215b668fb0ad1a` · **Funkce:** `115–119` · **Původní název:** `test_hc_permissions_missing_dojde_do_notifikace_cesky`

**Příprava:** [`patient_definitions`](../dohled/hlidac.md#symbol-5be935edfb06d016) nad zdroji z [`_sources`](#symbol-adbe4c8b4315ff07) s jedním pacientem `P-hc` (stav `degraded`, nález `_missing`).

**Požadovaný assert contract:** Zpráva definice pod klíčem `PATIENT_ALERT_PREFIX` + `P-hc` obsahuje `appka nemá oprávnění k Health Connectu` a neobsahuje syrový klíč `hc_permissions_missing`.

**Meze:** Zda zpráva opravdu odejde (hlídač, brány), test nezkouší. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-3f9e4d21e8602a92"></a>
#### 9. Neznámé oprávnění dojde do notifikace česky

**ID:** `SYMBOL-3f9e4d21e8602a92` · **Funkce:** `122–126` · **Původní název:** `test_hc_permissions_unknown_dojde_do_notifikace_cesky`

**Příprava:** [`patient_definitions`](../dohled/hlidac.md#symbol-5be935edfb06d016) nad [`_sources`](#symbol-adbe4c8b4315ff07) s pacientem `P-hc` (stav `unknown`, nález `_unknown`).

**Požadovaný assert contract:** Zpráva obsahuje `telefon neřekl, jestli má appka oprávnění k Health Connectu` a neobsahuje syrový klíč `hc_permissions_unknown`.

**Meze:** Zda zpráva opravdu odejde, test nezkouší. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-e46eb558bca32d5e"></a>
#### 10. Klíče HC zná šablona i `policy`

**ID:** `SYMBOL-e46eb558bca32d5e` · **Funkce:** `131–137` · **Původní název:** `test_hc_klice_jsou_v_obou_mapach`

**Příprava:** Klíče inline mapy šablony z `_template_reason_keys` z `tests.test_dnd_unknown_je_v_nalezech_2026_09_21` (modul souběžné dávky W2-47, zde nečten); mapa `PATIENT_REASON_LABELS` z `app.policy`.

**Požadovaný assert contract:** Oba klíče `MISSING` a `UNKNOWN` jsou v `PATIENT_REASON_LABELS` i v klíčích šablony.

**Meze:** Jak se klíče šablony získávají, popisuje cizí modul; obecnou paritu podle docstringu hlídá jiný test. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-0f87c4122aadd637"></a>
#### 11. Karta „Oprávnění“: oprávnění je

**ID:** `SYMBOL-0f87c4122aadd637` · **Funkce:** `157–160` · **Původní název:** `test_karta_opravneni_hc_true`

**Příprava:** Stránka z [`_page_with_hc`](#symbol-79975e8d90ef4671) s hodnotou `True`.

**Požadovaný assert contract:** Text obsahuje `_CARD_OK` a neobsahuje `_CARD_BAD` ani `_CARD_UNKNOWN`.

**Meze:** Hledá věty v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-cacd85001927ccaf"></a>
#### 12. Karta „Oprávnění“: oprávnění není

**ID:** `SYMBOL-cacd85001927ccaf` · **Funkce:** `163–166` · **Původní název:** `test_karta_opravneni_hc_false`

**Příprava:** Stránka z [`_page_with_hc`](#symbol-79975e8d90ef4671) s hodnotou `False`.

**Požadovaný assert contract:** Text obsahuje `_CARD_BAD` a neobsahuje `_CARD_OK` ani `_CARD_UNKNOWN`.

**Meze:** Hledá věty v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-02fef429c674d0a7"></a>
#### 13. Karta „Oprávnění“: `None` je „nevíme“

**ID:** `SYMBOL-02fef429c674d0a7` · **Funkce:** `169–173` · **Původní název:** `test_karta_opravneni_hc_none_je_nevime`

**Příprava:** Stránka z [`_page_with_hc`](#symbol-79975e8d90ef4671) s hodnotou `None`.

**Požadovaný assert contract:** Text obsahuje `_CARD_UNKNOWN` a neobsahuje `_CARD_OK` ani `_CARD_BAD`.

**Meze:** Hledá věty v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-79a49186587b4bea"></a>
#### 14. Karta „Oprávnění“: chybějící klíč je „nevíme“

**ID:** `SYMBOL-79a49186587b4bea` · **Funkce:** `176–179` · **Původní název:** `test_karta_opravneni_hc_chybejici_klic_je_nevime`

**Příprava:** Stránka z [`_page_with_hc`](#symbol-79975e8d90ef4671) s `omit=True` (klíč `hc_permissions_granted` odstraněn).

**Požadovaný assert contract:** Text obsahuje `_CARD_UNKNOWN`.

**Meze:** Nepřítomnost obou zbylých vět zde test nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-hc-permissions-nalez-ma-popisek-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_hc_permissions_nalez_ma_popisek_2026_09_21.py` · **Umístění:** `1–179` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: nálezy `hc_permissions_missing` a `hc_permissions_unknown` (21. 9. 2026, dávka C4), doktrína „naměřená 0 je výsledek, chybějící údaj je neznalost“ a sedm hlídaných bodů. Importuje `patient_definitions` z `app.alerting`, `PATIENT_ALERT_PREFIX`, `PATIENT_REASON_LABELS` a `patient_reason_text` z `app.policy`, `envelope`, `patient` a `patient_ops_data` z `tests.conftest` a `_template_reason_keys` z `tests.test_dnd_unknown_je_v_nalezech_2026_09_21`. Konstanty `MISSING`, `UNKNOWN`, `_CARD_OK`, `_CARD_BAD` a `_CARD_UNKNOWN` nemají vlastní identitu. Soubor nemá komentářový konec.

<a id="symbol-adbe4c8b4315ff07"></a>
#### `_sources`

**ID:** `SYMBOL-adbe4c8b4315ff07` · **Umístění:** `107–112` · **Role:** pomocná definice

Vstup: seznam řádků pacientů. Vrátí slovník zdrojů hlídače se třemi obálkami z funkce `envelope`: `overview` s prázdným `system`, prázdný `system` a `patients` s daty z `patient_ops_data`. Podle výskytu jména ve zdroji ho používají 2 ze 14 případů modulu (č. 8, 9).

<a id="symbol-79975e8d90ef4671"></a>
#### `_page_with_hc`

**ID:** `SYMBOL-79975e8d90ef4671` · **Umístění:** `147–154` · **Role:** pomocná definice

Vstupy: fixture `admin_client` a `fake_api`, hodnota oprávnění a jménem příznak `omit`. Vezme řádek z `patient`; s `omit` z jeho `permissions` odstraní klíč `hc_permissions_granted`, jinak ho nastaví na zadanou hodnotu. Řádek zabalí do `fake_api.patient_ops` a vrátí text `/patients`. Podle výskytu jména ve zdroji ho používají 4 ze 14 případů modulu (č. 11, 12, 13, 14).

## Modul 4: `test_nas_copy_status_2026_09_02.py`

**Zdroj:** `admin-dashboard/tests/test_nas_copy_status_2026_09_02.py`

Od RUN10 B (`b1fae5e01`, 13. 11. 2026, V-7) má soubor 836 řádků (SHA-256 v tabulce nahoře). Případ 26 dostal nové asserty k obecnému popisku `not_mounted` a všechny jednotky za ním leží o 4 řádky níž. Polohy karet níže jsou přepočtené na HEAD `087d726fa`; zmrazené rozsahy zůstávají historií. Ostatní části stránky popisují snímek `55b361347`.

Modul dohledu podle docstringu (2. 9. 2026) zavádí kartu „Kopie záloh na NAS“ na `/system` a poplach do Home Assistantu. Potvrzenku `data/nas_copy_status.json` podle docstringu píše `scripts/backup-to-nas.sh` až po prokázaném úspěchu a do 2. 9. 2026 ji nikdo nečetl; zároveň se ukázalo, že poplach na hlavní zálohu nikdy nespustil, protože backend pole `backup` do projekce pro dohled neposílá. Oboje se proto čte přímo ze souboru. Případy kontrolují tři stavy čtečky [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) (přes helper [`_nas`](#symbol-048adbde93179e6d) a práh `NAS_COPY_STALE_AFTER_HOURS`), práh 52 h, poplachy hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) se čtečkou záloh z [`_reader`](#symbol-2a3a8defecacf429), kartu na `/system` přes vlastní aplikaci z [`_stranka`](#symbol-cad5f2333d242e97), mounty v `deploy/redeploy.sh` a souhrn [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) včetně mechanismu kopie (podle komentáře náhrada smazaného `test_nas_pull_status_2026_09_03.py`). Modulová konstanta `NOW` je 2. 9. 2026 12:00 UTC a `REALNY_STATUS` podle komentáře doslovný obsah potvrzenky ze serveru (dokončeno 10:53:12 UTC, 0 zkopírováno, 3 přeskočeny). Klient `WatchClient` a funkce `envelope` jsou z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten), `FakeApiClient` z nečteného `admin-dashboard/tests/conftest.py`. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Vestavěnou fixture `tmp_path` žádá 22 případů. Případy jsou synchronní, bez asynchronních funkcí; cyklus hlídače spouští `asyncio.run`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-248921c41d762fb1"></a>
#### 1. Reálná potvrzenka ze serveru je v pořádku

**ID:** `SYMBOL-248921c41d762fb1` · **Funkce:** `98–105` · **Původní název:** `test_realny_status_ze_serveru_je_ok`

**Příprava:** Potvrzenka `REALNY_STATUS` přes [`_nas`](#symbol-048adbde93179e6d) (čas `NOW`).

**Požadovaný assert contract:** `state` je `STATE_OK`, `reason` `fresh`, `age_hours` přibližně 1,11 h (tolerance 0,02 h), `dest`, `fstype` a `source_age_hours` (7 h) se přenesou.

**Meze:** Jen jeden čas. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-1423b5e5d8e43448"></a>
#### 2. Nula zkopírovaných souborů není chyba

**ID:** `SYMBOL-1423b5e5d8e43448` · **Funkce:** `108–116` · **Původní název:** `test_zkopirovano_nula_NENI_chyba`

**Příprava:** Potvrzenka `REALNY_STATUS` s `copied` 0 a `skipped` 3 přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_OK` a dvojice `copied`, `skipped` je 0 a 3.

**Meze:** Podle docstringu se hlídá stav, ne akce; jiné kombinace test nezkouší. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-f2a488dc71bf7a9e"></a>
#### 3. Prázdná záloha registru modelů je legitimní

**ID:** `SYMBOL-f2a488dc71bf7a9e` · **Funkce:** `119–122` · **Původní název:** `test_prazdna_model_registry_je_legitimni`

**Příprava:** Potvrzenka s `model_registry_bytes` 0 přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_OK`.

**Meze:** Odkaz docstringu na `backup.sh:87` zde nečten. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-1226b8142a20e15a"></a>
#### 4. Stará potvrzenka čtečky je chyba, údaje zůstávají

**ID:** `SYMBOL-1226b8142a20e15a` · **Funkce:** `125–135` · **Původní název:** `test_stary_status_je_PROBLEM_ne_neznamo`

**Příprava:** Potvrzenka s `finished_at` 30. 8. 2026 10:53:12 UTC (podle komentáře asi 73 h) přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_ERROR`, `reason` `stale`; `finished_at` a `db_bytes` zůstanou čitelné.

**Meze:** Jde o přímý výsledek obecné čtečky; volba mechanismu kopie (modul 5 a případy 32–34) stav `stale` převádí na neznámý. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-4ee303d39652edd9"></a>
#### 5. Prázdná kopie je chyba

**ID:** `SYMBOL-4ee303d39652edd9` · **Funkce:** `138–142` · **Původní název:** `test_prazdna_kopie_je_taky_problem`

**Příprava:** Potvrzenka s `db_bytes` 0 přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_ERROR` a `reason` `empty_artifact`.

**Meze:** Jen nulová velikost databáze. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-907d51405731ede6"></a>
#### 6. Chybějící soubor je „nevíme“ a řekne, kde se hledal

**ID:** `SYMBOL-907d51405731ede6` · **Funkce:** `145–155` · **Původní název:** `test_chybejici_soubor_je_NEVIME_a_rekne_kde_hledal`

**Příprava:** [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) nad neexistující cestou v `tmp_path`, práh `NAS_COPY_STALE_AFTER_HOURS`, čas `NOW`.

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN`, `reason` `not_mounted`, `path` je zadaná cesta, `age_hours` je `None` a `reason_label` obsahuje `nedoletěl mountem`.

**Meze:** Jen chybějící soubor. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e6cc1a255427ffc1"></a>
#### 7. Nečitelný soubor je „nevíme“

**ID:** `SYMBOL-e6cc1a255427ffc1` · **Funkce:** `158–164` · **Původní název:** `test_neprecitelny_soubor_je_NEVIME`

**Příprava:** [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) nad adresářem místo souboru.

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN` a `reason` je `unreadable` nebo `unparseable`.

**Meze:** Který z obou důvodů nastane, test neurčuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b3775061a87eb55d"></a>
#### 8. Nesmyslný obsah je „nevíme“, ne porucha

**ID:** `SYMBOL-b3775061a87eb55d` · **Funkce:** `172–175` · **Dekorátor:** ř. 167–171 · **Původní název:** `test_nesmyslny_obsah_je_NEVIME_ne_porucha`

**Příprava:** Parametr `obsah` (5 hodnot: prázdný řetězec, rozbitý JSON, seznam, objekt jen s `db_bytes` a `finished_at` s textem) přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN` a `reason` `unparseable`.

**Meze:** Jen těchto pět obsahů. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-2ac016927609011b"></a>
#### 9. Razítko z budoucnosti je „nevíme“

**ID:** `SYMBOL-2ac016927609011b` · **Funkce:** `178–182` · **Původní název:** `test_razitko_z_budoucnosti_je_NEVIME`

**Příprava:** Potvrzenka s `finished_at` 5. 9. 2026 (po `NOW`) přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN` a `reason` `clock_skew`.

**Meze:** Mez posunu test neurčuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3f004ee993a3875b"></a>
#### 10. Tři stavy mají tři různé odznaky

**ID:** `SYMBOL-3f004ee993a3875b` · **Funkce:** `185–193` · **Původní název:** `test_tri_stavy_maji_tri_ruzne_odznaky`

**Příprava:** Konstanty `STATE_OK`, `STATE_ERROR`, `STATE_UNKNOWN` a text šablony `app/templates/macros.html` (cesta od souboru testu).

**Požadovaný assert contract:** Tři konstanty jsou různé; šablona obsahuje `'error': ('⛔'` a řetězec `'unknown': ('`, za kterým v šabloně stojí ikona otazníku.

**Meze:** Kontroluje jen výskyt řetězců v makrech, ne vykreslení. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

<a id="symbol-f997432619425441"></a>
#### 11. Práh 52 h přežije jedno vynechání, druhé ne

**ID:** `SYMBOL-f997432619425441` · **Funkce:** `212–215` · **Dekorátor:** ř. 201–211 · **Původní název:** `test_prah_52h_prezije_jedno_vynechani_ne_dve`

**Příprava:** Parametry `stari_h, ocekavany_stav` (6 dvojic): 1, 25, 47 a 51 h `STATE_OK`, 53 a 72 h `STATE_ERROR`; `finished_at` = `NOW` minus stáří, přes [`_nas`](#symbol-048adbde93179e6d).

**Požadovaný assert contract:** `state` se rovná očekávanému stavu.

**Meze:** Přesnou hranici 52 h test nezkouší (nejbližší body 51 a 53 h). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e22df6bc571daa9a"></a>
#### 12. Hlavní záloha má přísnější práh než kopie

**ID:** `SYMBOL-e22df6bc571daa9a` · **Funkce:** `218–227` · **Původní název:** `test_hlavni_zaloha_ma_prisnejsi_prah_nez_kopie`

**Příprava:** Konstanty `BACKUP_STALE_AFTER_HOURS` a `NAS_COPY_STALE_AFTER_HOURS` z `app.policy`.

**Požadovaný assert contract:** Hlavní záloha má 36,0 h, kopie 52,0 h, hlavní je menší a kopie leží mezi 48 a 72 h (ostře).

**Meze:** Kontroluje konstanty, ne jejich použití. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-697137d677923554"></a>
#### 13. Stará kopie pošle poplach, zotavení řekne, že zase běží

**ID:** `SYMBOL-697137d677923554` · **Funkce:** `260–284` · **Původní název:** `test_stara_kopie_posle_poplach_a_zotaveni_rekne_ze_zase_bezi`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`. Slovník `stav` přepíná stav kopie; čtečku dává lambda nad [`_reader`](#symbol-2a3a8defecacf429) podle `stav`; hlídač z [`_watcher`](#symbol-084322c7cb08a121). Dva cykly ve stavu `error`, pak třetí ve stavu `ok`.

**Požadovaný assert contract:** Po dvou cyklech je jediná zpráva komponenty `backup_nas` se závažností `critical`; obsahuje `NEVÍME, jestli kopie záloh na NAS proběhla`, neobsahuje `NEPROBĚHLA` a `url` je adresa dohledu s cestou `/system`. Po třetím cyklu má druhá zpráva závažnost `recovery`, neobsahuje `NEPROBĚHLA` a obsahuje `zase probíhá`.

**Meze:** Podle komentáře byl text přepsán 10. 9. 2026 (modul 5). Připomínky test nezkouší. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-a32840935a088746"></a>
#### 14. Čerstvá kopie mlčí

**ID:** `SYMBOL-a32840935a088746` · **Funkce:** `287–294` · **Původní název:** `test_cerstva_kopie_mlci`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`; hlídač z [`_watcher`](#symbol-084322c7cb08a121) se čtečkou z [`_reader`](#symbol-2a3a8defecacf429) (oba stavy `ok`), jeden cyklus.

**Požadovaný assert contract:** Seznam `sent` je prázdný.

**Meze:** Jen jeden cyklus. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-6b1b7712ba5d1c95"></a>
#### 15. „Nevíme“ nebudí a netvrdí, že je vše v pořádku

**ID:** `SYMBOL-6b1b7712ba5d1c95` · **Funkce:** `297–309` · **Původní název:** `test_NEVIME_nebudi_ale_ani_netvrdi_ze_je_ok`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`; čtečka z [`_reader`](#symbol-2a3a8defecacf429) s oběma stavy `unknown` (důvod `not_mounted`); hlídač z [`_watcher`](#symbol-084322c7cb08a121), jeden cyklus.

**Požadovaný assert contract:** Seznam `sent` je prázdný a v `watcher._critical` není klíč `backup_nas` ani `backup`.

**Meze:** Podle docstringu má „nevíme“ ukázat karta na `/system`; to tento případ nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-97aa60666cdbf715"></a>
#### 16. Rozbitá čtečka nezabije cyklus ani poplach o pacientovi

**ID:** `SYMBOL-97aa60666cdbf715` · **Funkce:** `312–330` · **Původní název:** `test_rozbita_ctecka_nezabije_cyklus_ani_poplach_o_pacientovi`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`; vnořená `vybuchni` vyvolá `OSError`. Klient `WatchClient` s řezem pacientů: jeden pacient `P-aa11bb` ve stavu `critical` s nálezem `cgm_gap_night_now`. Hlídač z [`_watcher`](#symbol-084322c7cb08a121) s klientem a čtečkou `vybuchni`, jeden cyklus.

**Požadovaný assert contract:** Komponenty odeslaných zpráv jsou přesně `patient:P-aa11bb`.

**Meze:** Že se o chybě čtečky někde zaznamená, test nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-d4491914c0f228e6"></a>
#### 17. Poplach o záloze jde až za poplachem o pacientovi

**ID:** `SYMBOL-d4491914c0f228e6` · **Funkce:** `333–351` · **Původní název:** `test_poplach_o_zaloze_jde_AZ_ZA_poplachem_o_pacientovi`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané komponenty do seznamu `sent`. Klient `WatchClient(scheduler="failed")` s kritickým pacientem `P-aa11bb`; čtečka z [`_reader`](#symbol-2a3a8defecacf429) s kopií `error`; hlídač z [`_watcher`](#symbol-084322c7cb08a121), jeden cyklus.

**Požadovaný assert contract:** Seznam obsahuje `patient:P-aa11bb` i `backup_nas` a pacient je před kopií.

**Meze:** Pořadí ostatních komponent (včetně scheduleru) test nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-257254d919ff30c9"></a>
#### 18. Soubor oživil poplach na hlavní zálohu

**ID:** `SYMBOL-257254d919ff30c9` · **Funkce:** `354–370` · **Původní název:** `test_soubor_ozivil_mrtvy_poplach_na_hlavni_zalohu`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`; čtečka z [`_reader`](#symbol-2a3a8defecacf429) s hlavní zálohou `error`; hlídač z [`_watcher`](#symbol-084322c7cb08a121), jeden cyklus.

**Požadovaný assert contract:** Komponenty zpráv jsou přesně `backup`; závažnost `critical`; zpráva obsahuje `NEVÍME, jestli denní ZÁLOHA proběhla` a neobsahuje `NEPROBĚHLA`.

**Meze:** Že backend pole `backup` neposílá (nález z docstringu), test nedokládá; jen používá klienta bez něj. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-f59a3fb009882742"></a>
#### 19. Backend má přednost před souborem

**ID:** `SYMBOL-f59a3fb009882742` · **Funkce:** `373–392` · **Původní název:** `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`. Vnořená třída `SBackupem` (potomek `WatchClient`) doplní do odpovědi `/overview` blok `system.backup` s `ok` `True`; čtečka z [`_reader`](#symbol-2a3a8defecacf429) s hlavní zálohou `error`; hlídač z [`_watcher`](#symbol-084322c7cb08a121), jeden cyklus.

**Požadovaný assert contract:** Žádná zpráva neodejde a `watcher._critical["backup"]` je `False`.

**Meze:** Jen kombinace backend „v pořádku“ a soubor `error`. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-acfa63f937fc4b89"></a>
#### 20. O zálohách se dozvíme i bez backendu

**ID:** `SYMBOL-acfa63f937fc4b89` · **Funkce:** `395–416` · **Původní název:** `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do seznamu `sent`. Vnořená třída `MrtvyBackend` vyvolá při přihlášení `OSError`; čtečka z [`_reader`](#symbol-2a3a8defecacf429) s kopií `error`; `watcher._critical["scheduler"]` předem `True`; hlídač z [`_watcher`](#symbol-084322c7cb08a121), jeden cyklus.

**Požadovaný assert contract:** Komponenty zpráv jsou přesně `backup_nas` a `watcher._critical["scheduler"]` zůstává `True` (žádné falešné zotavení).

**Meze:** Jiné komponenty než scheduler test na zotavení nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-48a0816cad93fc09"></a>
#### 21. Při nedostupném backendu se pojistka mrtvého muže nepinguje

**ID:** `SYMBOL-48a0816cad93fc09` · **Funkce:** `419–446` · **Původní název:** `test_pri_nedostupnem_backendu_se_NEpinguje_deadman`

**Příprava:** Vnořené `sender` (nic nedělá) a `pinger` (zapisuje adresu do `pings`); vnořená třída `MrtvyBackend` s přihlášením končícím `OSError`. [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) sestavený přímo s testovacími přístupy (hodnoty se neopisují), adresou pingu a čtečkou z [`_reader`](#symbol-2a3a8defecacf429); jeden cyklus.

**Požadovaný assert contract:** Seznam `pings` je prázdný.

**Meze:** Kladnou větev (ping po přečtení backendu) tento modul nezkouší; viz modul 9, případ 30. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-6f211391b1bdc258"></a>
#### 22. Texty poplachů rozlišují zálohu od kopie

**ID:** `SYMBOL-6f211391b1bdc258` · **Funkce:** `449–466` · **Původní název:** `test_texty_poplachu_rozlisuji_zalohu_od_kopie`

**Příprava:** Definice `ALERTS["backup_nas"]` a `ALERTS["backup"]` z `app.alerting` (objekty [`AlertDefinition`](../dohled/hlidac.md#symbol-2f3ec51dbb2bd3bb)).

**Požadovaný assert contract:** Zpráva kopie obsahuje `kopie záloh na NAS`, zpráva zálohy `denní ZÁLOHA`; žádná neobsahuje `NEPROBĚHLA` a liší se. Připomínka kopie obsahuje `{hours}` a cesta kopie je `/system`. Obě definice mají neprázdné `recovery` bez `NEPROBĚHLA`.

**Meze:** Kontroluje statické definice, ne odeslané zprávy. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-f55dbc5c46382710"></a>
#### 23. Karta má název a neslibuje obnovitelnost

**ID:** `SYMBOL-f55dbc5c46382710` · **Funkce:** `518–524` · **Zmrazený rozsah (historie):** `516–522` · **Původní název:** `test_karta_ma_nazev_a_nesmi_slibovat_obnovitelnost`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97) s čerstvými potvrzenkami kopie i hlavní zálohy z [`_cerstvy`](#symbol-d151165333762754).

**Požadovaný assert contract:** HTML obsahuje `💾 Kopie záloh na NAS`, `Neznamená to, že z ní jde databázi obnovit` a `30-SERVER-A-DOHLED.md`.

**Meze:** Hledá řetězce v celé stránce. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-9d3ce63787d0d65d"></a>
#### 24. Karta v čerstvém stavu

**ID:** `SYMBOL-9d3ce63787d0d65d` · **Funkce:** `527–541` · **Zmrazený rozsah (historie):** `525–539` · **Původní název:** `test_karta_cerstvy_stav`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97) s čerstvými potvrzenkami z [`_cerstvy`](#symbol-d151165333762754).

**Požadovaný assert contract:** HTML obsahuje `backup_nas.finished_at`, `class="status-badge state-ok"`, `kopie prokazatelně doběhla`, cíl kopie `/mnt/nas/zaloha/glucobite` a `přeskočeno 3` a neobsahuje `class="status-badge state-error"`.

**Meze:** Podle komentáře se kód řádku 3. 9. 2026 přejmenoval na `backup_nas.finished_at`. Hledá v celé stránce. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-5c286980b6aa1ecf"></a>
#### 25. Karta se starou potvrzenkou je „nevíme“, ne červená

**ID:** `SYMBOL-5c286980b6aa1ecf` · **Funkce:** `544–575` · **Zmrazený rozsah (historie):** `542–573` · **Původní název:** `test_karta_stary_stav_je_NEVIME_a_ne_cervene`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97): potvrzenka kopie s `finished_at` 1. 1. 2026, hlavní záloha z [`_cerstvy`](#symbol-d151165333762754). Výřez karty mezi `aria-label="Kopie záloh na NAS"` a `aria-label="Záloha celého serveru"`.

**Požadovaný assert contract:** Výřez obsahuje `class="status-badge state-unknown"`, `NEMÁME ČERSTVÝ DŮKAZ` a `/var/log/glucobite-nas-copy.log`; neobsahuje `kopie přestala chodit`, `NEPROBĚHLA`, `nedoletěl mountem` ani `class="status-badge state-error"`.

**Meze:** Podle docstringu byl případ 10. 9. 2026 přepsán z opačného očekávání. Výřez závisí na pořadí karet v šabloně. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-a5c9e1395227fe02"></a>
#### 26. Chybějící potvrzenka: karta „nevíme“ s radou k mountu

**ID:** `SYMBOL-a5c9e1395227fe02` · **Funkce:** `578–592` · **Zmrazený rozsah (historie):** `576–586` · **Původní název:** `test_karta_chybejici_soubor_je_NEVIME_a_poradi_s_mountem`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97) bez obou souborů.

**Požadovaný assert contract:** HTML obsahuje `class="status-badge state-unknown"`, `status se k dohledu nedostal`, `nedoletěl mountem` a `kterým dohled spouštíte`. Popisek `REASON_LABELS["not_mounted"]` (import uvnitř případu) neobsahuje `redeploy.sh`. HTML neobsahuje `class="status-badge state-error"` ani `Status je čerstvý`.

**Meze:** Hledá v celé stránce, kde chybí i ostatní potvrzenky. Od RUN10 B (`b1fae5e01`, V-7) případ nevyžaduje `redeploy.sh` v HTML; podle komentáře jsou vysvětlivky karty v šabloně samostatná položka RUN10, takže je případ v HTML nezakazuje. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-d2a934f4872b552f"></a>
#### 27. Karta ukazuje i hlavní zálohu

**ID:** `SYMBOL-d2a934f4872b552f` · **Funkce:** `595–603` · **Zmrazený rozsah (historie):** `589–597` · **Původní název:** `test_karta_ukazuje_i_hlavni_zalohu_at_jde_poznat_co_se_rozbilo`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97): stará potvrzenka kopie, čerstvá hlavní záloha z [`_cerstvy`](#symbol-d151165333762754).

**Požadovaný assert contract:** HTML obsahuje `backup_status.finished_at` a `Hlavní záloha (zdroj té kopie)`.

**Meze:** Opačnou kombinaci z docstringu (zestárne obojí) test nezkouší. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0c026fcd0b2406ac"></a>
#### 28. Karta nese jeden odznak na blok

**ID:** `SYMBOL-0c026fcd0b2406ac` · **Funkce:** `606–611` · **Zmrazený rozsah (historie):** `600–605` · **Původní název:** `test_karta_nese_jeden_odznak_na_blok`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97) s čerstvými potvrzenkami; výřez od `💾 Kopie záloh na NAS` po první `</section>`.

**Požadovaný assert contract:** Ve výřezu je řetězec `class="status-badge` právě dvakrát.

**Meze:** Kolik bloků výřez obsahuje, test neurčuje; počítá jen výskyty třídy. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-fe19ace6da4be1f2"></a>
#### 29. Stránka přežije úplně rozbitou potvrzenku

**ID:** `SYMBOL-fe19ace6da4be1f2` · **Funkce:** `614–618` · **Zmrazený rozsah (historie):** `608–612` · **Původní název:** `test_stranka_prezije_i_uplne_rozbity_status`

**Příprava:** Stránka z [`_stranka`](#symbol-cad5f2333d242e97): rozbitý text místo potvrzenky kopie a prázdný soubor hlavní zálohy.

**Požadovaný assert contract:** HTML obsahuje `💾 Kopie záloh na NAS` a `class="status-badge state-unknown"`.

**Meze:** Stavový kód 200 kontroluje helper. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-d2218d3405ab2399"></a>
#### 30. `redeploy.sh` mountuje oba soubory potvrzenek

**ID:** `SYMBOL-d2218d3405ab2399` · **Funkce:** `626–642` · **Zmrazený rozsah (historie):** `620–636` · **Původní název:** `test_redeploy_mountuje_oba_status_soubory`

**Příprava:** Text `deploy/redeploy.sh` (cesta od souboru testu) a výchozí [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866).

**Požadovaný assert contract:** Jména souborů z `backup_status_path` a `nas_copy_status_path` jsou ve skriptu; skript obsahuje `dst=${CONTAINER_DATA_DIR}/${f}`, `CONTAINER_DATA_DIR="/data"` a `readonly` a neobsahuje `-v ${GLUCOBITE_DATA_DIR}`.

**Meze:** Statická kontrola textu; skutečný mount neověřuje. Vazba: bez CALC karty (případ kontroluje výchozí konfiguraci a mount, ne výpočet).

<a id="symbol-a482945b4087f5a5"></a>
#### 31. Souhrn vrací pět komponent s prahy

**ID:** `SYMBOL-a482945b4087f5a5` · **Funkce:** `645–677` · **Zmrazený rozsah (historie):** `639–671` · **Původní název:** `test_snapshot_vraci_vsechny_komponenty`

**Příprava:** [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) nad pěti chybějícími soubory (cesty `backup_path`, `nas_copy_path`, `server_backup_path`, `cert_path` a `cleanup_path` v `tmp_path`) a časem `NOW`.

**Požadovaný assert contract:** Klíče výsledku jsou přesně `backup`, `backup_nas`, `server_backup`, `cert` a `cleanup`. `stale_after_hours` je u `backup` `BACKUP_STALE_AFTER_HOURS`, u `backup_nas` `NAS_COPY_STALE_AFTER_HOURS`, u `server_backup` `SERVER_BACKUP_STALE_AFTER_HOURS` a u `cleanup` `CLEANUP_STALE_AFTER_HOURS`, který je větší než 168,0 h.

**Meze:** Práh `cert` test nekontroluje. Podle docstringu je `server_backup_path` záměrně povinný; to test nedokládá jinak než voláním. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-29766a8f8ce590ef"></a>
#### 32. Známá potvrzenka řekne, že kopii vyrobil push

**ID:** `SYMBOL-29766a8f8ce590ef` · **Funkce:** `692–711` · **Zmrazený rozsah (historie):** `686–705` · **Původní název:** `test_znama_potvrzenka_rekne_ze_kopii_vyrobil_PUSH`

**Příprava:** [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s čerstvou potvrzenkou kopie z [`_cerstvy`](#symbol-d151165333762754) zapsanou přes [`_write`](#symbol-d214bcb9f89fd056); ostatní soubory chybí; bez parametru `now`. Čte se položka `backup_nas`.

**Požadovaný assert contract:** `state` je `STATE_OK`, `mechanism` `push`, `stale_after_hours` je `NAS_COPY_STALE_AFTER_HOURS`, `db_bytes` a `dest` jsou z `REALNY_STATUS` a `push_state` je `STATE_OK`.

**Meze:** Čerstvost závisí na skutečném čase běhu ([`_cerstvy`](#symbol-d151165333762754)). Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-061ad1b2682d60ce"></a>
#### 33. Stará potvrzenka: „nevíme“, mechanismus zůstává

**ID:** `SYMBOL-061ad1b2682d60ce` · **Funkce:** `714–740` · **Zmrazený rozsah (historie):** `708–734` · **Původní název:** `test_stara_potvrzenka_je_NEVIME_ale_mechanismus_znama_dal`

**Příprava:** [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s potvrzenkou kopie z 1. 1. 2026 zapsanou přes [`_write`](#symbol-d214bcb9f89fd056); položka `backup_nas`.

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN`, `reason` `stale`, `mechanism` `push` a `db_bytes` z `REALNY_STATUS`.

**Meze:** Podle docstringu bylo očekávání 10. 9. 2026 otočeno. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-13414e340128b574"></a>
#### 34. Bez potvrzenky je mechanismus neznámý a řekne, kde se hledalo

**ID:** `SYMBOL-13414e340128b574` · **Funkce:** `743–761` · **Zmrazený rozsah (historie):** `737–755` · **Původní název:** `test_bez_potvrzenky_je_mechanismus_NEZNAMY_a_rekne_KDE_hledal`

**Příprava:** [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) bez souboru kopie; položka `backup_nas`.

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN`, `mechanism` je `None` a `push_path` končí `nas_copy_status.json`.

**Meze:** Jen chybějící soubor. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-28fee1fae3e7aea3"></a>
#### 35. Karta ukáže směr kopie, jen když ho zná

**ID:** `SYMBOL-28fee1fae3e7aea3` · **Funkce:** `764–783` · **Zmrazený rozsah (historie):** `758–777` · **Původní název:** `test_karta_ukaze_smer_kdyz_ho_zna_a_pomlcku_kdyz_ne`

**Příprava:** Dva podadresáře `se` a `bez` v `tmp_path`; stránka z [`_stranka`](#symbol-cad5f2333d242e97) s čerstvými potvrzenkami z [`_cerstvy`](#symbol-d151165333762754) a druhá bez souborů.

**Požadovaný assert contract:** První stránka obsahuje `🔁 Jak druhá kopie vzniká` a `server tlačí na NAS`. Druhá obsahuje `🔁 Jak druhá kopie vzniká` a `nas_copy_status.json`, ale ne `server tlačí na NAS (nas_copy_status.json)`.

**Meze:** Pomlčku z názvu test výslovně nehledá; kontroluje jen nepřítomnost tvrzení o směru. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-558651a72943f211"></a>
#### 36. Po smazání varianty „pull“ nezůstal živý kód

**ID:** `SYMBOL-558651a72943f211` · **Funkce:** `786–831` · **Zmrazený rozsah (historie):** `780–825` · **Původní název:** `test_po_smazani_pullu_uz_kod_nikde_nezustal`

**Příprava:** Texty šesti souborů: `app/backup_status.py`, `app/config.py`, `app/policy.py`, `app/main.py`, `app/templates/system.html` a `deploy/redeploy.sh`. Ve skriptu první řádek začínající `for f in ` a obsahující `backup_status.json`.

**Požadovaný assert contract:** Žádný soubor neobsahuje `/data/nas_pull_status.json` ani `nas_pull_path`. Řádek smyčky existuje, neobsahuje `nas_pull_status.json` a obsahuje `backup_status.json`, `nas_copy_status.json` a `server_backup_status.json`.

**Meze:** Statická kontrola textu; zmínky v komentářích s jiným tvarem test nezakazuje. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-nas-copy-status-2026-09-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_nas_copy_status_2026_09_02.py` · **Umístění:** `1–836` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: kopie záloh na NAS, karta na `/system` a poplach do Home Assistantu (2. 9. 2026) a čtyři hlídané body. Importuje `asyncio`, `datetime`, `json`, `Path`, `re`, `pytest`, `TestClient` z FastAPI, `ALERTS` a `HAAlertWatcher` z `app.alerting`, stavy `STATE_*`, `read_status` a `snapshot` z `app.backup_status`, `DashboardSettings`, `create_app`, čtyři prahy z `app.policy`, `FakeApiClient` z `tests.conftest` a `WatchClient` a `envelope` z `tests.test_alerting`. Konstanty `NOW` a `REALNY_STATUS` nemají vlastní identitu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-d214bcb9f89fd056"></a>
#### `_write`

**ID:** `SYMBOL-d214bcb9f89fd056` · **Umístění:** `78–82` · **Role:** pomocná definice

Vstupy: cesta a obsah. Řetězec zapíše beze změny, jiný obsah jako JSON (UTF-8); vrátí cestu. Podle výskytu jména ve zdroji ho používají 2 z 36 případů modulu (č. 32, 33); dále helpery [`_nas`](#symbol-048adbde93179e6d), [`_stranka`](#symbol-cad5f2333d242e97).

<a id="symbol-048adbde93179e6d"></a>
#### `_nas`

**ID:** `SYMBOL-048adbde93179e6d` · **Umístění:** `85–90` · **Role:** pomocná definice

Vstupy: `tmp_path`, obsah potvrzenky a jménem čas (výchozí `NOW`). Zapíše obsah přes [`_write`](#symbol-d214bcb9f89fd056) do `nas_copy_status.json` a vrátí výsledek [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) s prahem `NAS_COPY_STALE_AFTER_HOURS`. Podle výskytu jména ve zdroji ho používá 8 z 36 případů modulu (č. 1, 2, 3, 4, 5, 8, 9, 11).

<a id="symbol-084322c7cb08a121"></a>
#### `_watcher`

**ID:** `SYMBOL-084322c7cb08a121` · **Umístění:** `235–245` · **Role:** pomocná definice

Vstupy: odesílač, čtečka záloh a jménem klient. Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s klientem (výchozí nový `WatchClient`), testovacími přístupy správce, adresou webhooku a dohledu (hodnoty se neopisují), `interval_seconds=1`, zadaným odesílačem a čtečkou. Podle výskytu jména ve zdroji ho používá 8 z 36 případů modulu (č. 13, 14, 15, 16, 17, 18, 19, 20).

<a id="symbol-2a3a8defecacf429"></a>
#### `_reader`

**ID:** `SYMBOL-2a3a8defecacf429` · **Umístění:** `248–257` · **Role:** pomocná definice

Vstupy: stav kopie a stav hlavní zálohy (výchozí `ok`). Ze šablony tří stavů (`ok` s důvodem `fresh`, `error` se `stale`, `unknown` s `not_mounted`) vrátí lambdu, která při volání vydá slovník s kopiemi položek `backup` a `backup_nas`. Podle výskytu jména ve zdroji ho používá 8 z 36 případů modulu (č. 13, 14, 15, 17, 18, 19, 20, 21).

<a id="symbol-cad5f2333d242e97"></a>
#### `_stranka`

**ID:** `SYMBOL-cad5f2333d242e97` · **Umístění:** `474–508` · **Zmrazený rozsah (historie):** `474–506` · **Role:** pomocná definice

Vstupy: `tmp_path` a jménem obsahy `nas` a `hlavni` (nebo `None`). Zapíše zadané obsahy přes [`_write`](#symbol-d214bcb9f89fd056) do `nas_copy_status.json` a `backup_status.json`, sestaví [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (hostitel a origin `testserver`, obě cesty, `nas_copy_card=True` podle komentáře RUN9d jen v konfiguraci produkce majitele) a aplikaci z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s `FakeApiClient`. V `TestClient` načte `/login`, z formuláře vytáhne token CSRF, přihlásí se testovacími údaji (hodnoty se neopisují, očekává 303) a načte `/system`; ověří stav 200 a vrátí HTML. Podle výskytu jména ve zdroji ho používá 8 z 36 případů modulu (č. 23, 24, 25, 26, 27, 28, 29, 35).

<a id="symbol-d151165333762754"></a>
#### `_cerstvy`

**ID:** `SYMBOL-d151165333762754` · **Umístění:** `511–515` · **Zmrazený rozsah (historie):** `509–513` · **Role:** pomocná definice

Bez vstupů. Vrátí `REALNY_STATUS` s `finished_at` rovným skutečnému aktuálnímu času UTC. Podle výskytu jména ve zdroji ho používá 7 z 36 případů modulu (č. 23, 24, 25, 27, 28, 32, 35).

<a id="symbol-52d184e8ffd01c59"></a>
#### `test_stara_kopie_posle_poplach_a_zotaveni_rekne_ze_zase_bezi.sender` (vnořená funkce)

**ID:** `SYMBOL-52d184e8ffd01c59` · **Umístění:** `263–264` · **Role:** pomocná definice · **Vlastník:** [případ 4.13 `test_stara_kopie_posle_poplach_a_zotaveni_rekne_ze_zase_bezi`](#symbol-697137d677923554)

Asynchronní odesílač: adresu ignoruje a slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 267.

<a id="symbol-5bff8f7b4b4e5099"></a>
#### `test_cerstva_kopie_mlci.sender` (vnořená funkce)

**ID:** `SYMBOL-5bff8f7b4b4e5099` · **Umístění:** `290–291` · **Role:** pomocná definice · **Vlastník:** [případ 4.14 `test_cerstva_kopie_mlci`](#symbol-a32840935a088746)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 14) na ř. 293.

<a id="symbol-1b1db7d7ae6a1f8e"></a>
#### `test_NEVIME_nebudi_ale_ani_netvrdi_ze_je_ok.sender` (vnořená funkce)

**ID:** `SYMBOL-1b1db7d7ae6a1f8e` · **Umístění:** `302–303` · **Role:** pomocná definice · **Vlastník:** [případ 4.15 `test_NEVIME_nebudi_ale_ani_netvrdi_ze_je_ok`](#symbol-6b1b7712ba5d1c95)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 15) na ř. 305.

<a id="symbol-a73f5a6cbb48a127"></a>
#### `test_rozbita_ctecka_nezabije_cyklus_ani_poplach_o_pacientovi.sender` (vnořená funkce)

**ID:** `SYMBOL-a73f5a6cbb48a127` · **Umístění:** `316–317` · **Role:** pomocná definice · **Vlastník:** [případ 4.16 `test_rozbita_ctecka_nezabije_cyklus_ani_poplach_o_pacientovi`](#symbol-97aa60666cdbf715)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 329.

<a id="symbol-4e7fc595399358ef"></a>
#### `test_rozbita_ctecka_nezabije_cyklus_ani_poplach_o_pacientovi.vybuchni` (vnořená funkce)

**ID:** `SYMBOL-4e7fc595399358ef` · **Umístění:** `319–320` · **Role:** pomocná definice · **Vlastník:** [případ 4.16 `test_rozbita_ctecka_nezabije_cyklus_ani_poplach_o_pacientovi`](#symbol-97aa60666cdbf715)

Náhradní čtečka záloh: vždy vyvolá `OSError` se zprávou o ztraceném mountu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 16) na ř. 329.

<a id="symbol-91f97c17da53086f"></a>
#### `test_poplach_o_zaloze_jde_AZ_ZA_poplachem_o_pacientovi.sender` (vnořená funkce)

**ID:** `SYMBOL-91f97c17da53086f` · **Umístění:** `339–340` · **Role:** pomocná definice · **Vlastník:** [případ 4.17 `test_poplach_o_zaloze_jde_AZ_ZA_poplachem_o_pacientovi`](#symbol-d4491914c0f228e6)

Asynchronní odesílač: do `sent` připíše jen hodnotu `component` zprávy. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 349.

<a id="symbol-902774e42ec06da2"></a>
#### `test_soubor_ozivil_mrtvy_poplach_na_hlavni_zalohu.sender` (vnořená funkce)

**ID:** `SYMBOL-902774e42ec06da2` · **Umístění:** `360–361` · **Role:** pomocná definice · **Vlastník:** [případ 4.18 `test_soubor_ozivil_mrtvy_poplach_na_hlavni_zalohu`](#symbol-257254d919ff30c9)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 18) na ř. 363.

<a id="symbol-49b55510259cf2c6"></a>
#### `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat.sender` (vnořená funkce)

**ID:** `SYMBOL-49b55510259cf2c6` · **Umístění:** `378–379` · **Role:** pomocná definice · **Vlastník:** [případ 4.19 `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat`](#symbol-f59a3fb009882742)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 19) na ř. 388.

<a id="symbol-bc473584716f4573"></a>
#### `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat.SBackupem` (vnořená třída)

**ID:** `SYMBOL-bc473584716f4573` · **Umístění:** `381–386` · **Role:** pomocná definice · **Vlastník:** [případ 4.19 `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat`](#symbol-f59a3fb009882742)

Potomek `WatchClient` z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten) s přepsanou metodou `get`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 19) na ř. 388.

<a id="symbol-7371498ecf4ad6d4"></a>
#### `test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat.SBackupem.get` (metoda)

**ID:** `SYMBOL-7371498ecf4ad6d4` · **Umístění:** `382–386` · **Role:** pomocná definice · **Vlastník:** [`test_backend_ma_prednost_pred_souborem_a_neposle_se_to_dvakrat.SBackupem`](#symbol-bc473584716f4573)

Vstupy: endpoint, token a jménem `window`. Vezme odpověď rodiče; u `/overview` do `data.system` doplní `backup` s `ok` `True` a stavem `ok`. Vrátí odpověď.

<a id="symbol-828859518f698e5c"></a>
#### `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida.sender` (vnořená funkce)

**ID:** `SYMBOL-828859518f698e5c` · **Umístění:** `404–405` · **Role:** pomocná definice · **Vlastník:** [případ 4.20 `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida`](#symbol-acfa63f937fc4b89)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 20) na ř. 411.

<a id="symbol-4bcbcbf7daffc6b9"></a>
#### `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend` (vnořená třída)

**ID:** `SYMBOL-4bcbcbf7daffc6b9` · **Umístění:** `407–409` · **Role:** pomocná definice · **Vlastník:** [případ 4.20 `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida`](#symbol-acfa63f937fc4b89)

Potomek `WatchClient` z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten), jehož přihlášení selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 20) na ř. 411.

<a id="symbol-40fd2d916f132f0f"></a>
#### `test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend.login` (metoda)

**ID:** `SYMBOL-40fd2d916f132f0f` · **Umístění:** `408–409` · **Role:** pomocná definice · **Vlastník:** [`test_o_zalohach_se_dozvime_i_kdyz_backend_neodpovida.MrtvyBackend`](#symbol-4bcbcbf7daffc6b9)

Vstupy: jméno a heslo. Vždy vyvolá `OSError` se zprávou, že backend neodpovídá.

<a id="symbol-6403925ce719744a"></a>
#### `test_pri_nedostupnem_backendu_se_NEpinguje_deadman.sender` (vnořená funkce)

**ID:** `SYMBOL-6403925ce719744a` · **Umístění:** `424–425` · **Role:** pomocná definice · **Vlastník:** [případ 4.21 `test_pri_nedostupnem_backendu_se_NEpinguje_deadman`](#symbol-48a0816cad93fc09)

Asynchronní odesílač, který nic nedělá. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 440.

<a id="symbol-dc43478c985f92ca"></a>
#### `test_pri_nedostupnem_backendu_se_NEpinguje_deadman.pinger` (vnořená funkce)

**ID:** `SYMBOL-dc43478c985f92ca` · **Umístění:** `427–428` · **Role:** pomocná definice · **Vlastník:** [případ 4.21 `test_pri_nedostupnem_backendu_se_NEpinguje_deadman`](#symbol-48a0816cad93fc09)

Asynchronní náhrada pingu: adresu připíše do `pings`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 441.

<a id="symbol-76f8625f26dc886e"></a>
#### `test_pri_nedostupnem_backendu_se_NEpinguje_deadman.MrtvyBackend` (vnořená třída)

**ID:** `SYMBOL-76f8625f26dc886e` · **Umístění:** `430–432` · **Role:** pomocná definice · **Vlastník:** [případ 4.21 `test_pri_nedostupnem_backendu_se_NEpinguje_deadman`](#symbol-48a0816cad93fc09)

Potomek `WatchClient` z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten), jehož přihlášení selže. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 21) na ř. 435.

<a id="symbol-0dc2ea9fae3e60c6"></a>
#### `test_pri_nedostupnem_backendu_se_NEpinguje_deadman.MrtvyBackend.login` (metoda)

**ID:** `SYMBOL-0dc2ea9fae3e60c6` · **Umístění:** `431–432` · **Role:** pomocná definice · **Vlastník:** [`test_pri_nedostupnem_backendu_se_NEpinguje_deadman.MrtvyBackend`](#symbol-76f8625f26dc886e)

Vstupy: jméno a heslo. Vždy vyvolá `OSError` se zprávou, že backend neodpovídá.

## Modul 5: `test_nas_poplach_rika_pravdu_2026_09_10.py`

**Zdroj:** `admin-dashboard/tests/test_nas_poplach_rika_pravdu_2026_09_10.py`

Modul dohledu podle docstringu reaguje na 10. 9. 2026: majiteli dvakrát dorazila hláška, že kopie záloh na NAS neproběhla, ačkoli log na serveru podle docstringu dokládá kopii každou noc. Příčinou byla potvrzenka, kterou skript nemohl přepsat (zápis potvrzenky je fail-open). Dohled tedy věděl jen, že nemá čerstvý důkaz. Případy kontrolují, že definice poplachu [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb) ani statické texty `ALERTS["backup_nas"]` netvrdí neproběhnutí, že zestárlá potvrzenka dál budí (`WAKE_ON_STALE_UNKNOWN`), ostatní „nevíme“ nebudí, práh 52 h se neposunul a stav `unknown` barví platformu jako varování, ne kriticky. Stav potvrzenky skládá helper [`_stav`](#symbol-27d9d38655aec029) přes [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) a [`choose_nas_copy`](../dohled/provozni-potvrzenky.md#symbol-df2e64d3107d1fbd); hlídač [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) staví [`_watcher`](#symbol-a7287def03065ce0) s připomínkou po 3 h, slovník zálohy [`_snapshot_nas`](#symbol-096933588bdf2f49). Modulová konstanta `POTVRZENKA_8_ZARI` je podle komentáře poslední zapsaná potvrzenka (8. 9. 2026 02:20:11 UTC) a `TEHDY` okamžik první falešné notifikace (10. 9. 2026 10:13 UTC, stáří asi 56 h). Klient `WatchClient` je z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Vestavěnou fixture `tmp_path` žádá 10 případů, z toho tři (7, 12 a 13) ji nepoužijí. Případy jsou synchronní, bez asynchronních funkcí; cyklus hlídače spouští `asyncio.run`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-aa446e70b381b983"></a>
#### 1. Regrese 10. 9.: věta o neproběhnutí se nikde neobjeví

**ID:** `SYMBOL-aa446e70b381b983` · **Funkce:** `119–148` · **Původní název:** `test_REGRESE_10_zari_veta_o_neprobehnuti_uz_nikdy`

**Příprava:** Stav z [`_stav`](#symbol-27d9d38655aec029) nad `POTVRZENKA_8_ZARI` k času `TEHDY`; definice z [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb); texty `message` a `reminder` definice a `message`, `reminder` a `recovery` z `ALERTS["backup_nas"]`.

**Požadovaný assert contract:** `reason` je `stale` a `age_hours` přibližně 55,9 h (tolerance 0,2 h). Žádný z pěti textů neobsahuje `NEPROBĚHLA`, malými písmeny `neproběhl` ani `přestala chodit`. Popisek `reason_label` obsahuje `NEZNAMENÁ, že kopie neproběhla` a neobsahuje `přestala chodit`.

**Meze:** Kartu na `/system` docstring zmiňuje, test ale čte jen popisek ze stavu. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0af19ba6934ec580"></a>
#### 2. Regrese 10. 9.: zpráva říká „nevíme“ a kde hledat

**ID:** `SYMBOL-0af19ba6934ec580` · **Funkce:** `151–166` · **Původní název:** `test_REGRESE_10_zari_zprava_do_telefonu_rika_NEVIME_a_kam_se_podivat`

**Příprava:** Definice z [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb) nad stavem z [`_stav`](#symbol-27d9d38655aec029) (`POTVRZENKA_8_ZARI`).

**Požadovaný assert contract:** Zpráva obsahuje `NEVÍME, jestli kopie záloh na NAS proběhla`, `potvrzenka je stará 56 h`, `Možná běží dál` a cestu `NAS_COPY_LOG_PATH`; připomínka obsahuje `NAS_COPY_LOG_PATH`; zpráva má nejvýš 180 znaků.

**Meze:** Délku připomínky test neomezuje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-4488347c265d71ee"></a>
#### 3. Regrese 10. 9.: celý cyklus hlídače pošle pravdivou zprávu

**ID:** `SYMBOL-4488347c265d71ee` · **Funkce:** `169–220` · **Původní název:** `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do `sent`. Do `tmp_path` zapíše potvrzenku kopie `POTVRZENKA_8_ZARI` a hlavní zálohu s `finished_at` 9 h před `TEHDY`; soubory `server` a `cert` chybí. [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) sestavený přímo (testovací přístupy se neopisují) s hodinami z lambdy (`TEHDY`) a čtečkou z lambdy nad [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) (cesty souborů, chybějící `cleanup`, čas `TEHDY`); jeden cyklus.

**Požadovaný assert contract:** Komponenty zpráv jsou přesně `backup_nas`; závažnost `critical`; zpráva obsahuje `NEVÍME, jestli kopie záloh na NAS proběhla` a `NAS_COPY_LOG_PATH`, neobsahuje `NEPROBĚHLA`; `url` je adresa dohledu s cestou `/system`.

**Meze:** Soubory `server`, `cert` a `cleanup` chybějí; případ jen ukazuje, že jejich stav „nevíme“ zprávu nepřidá. Stav potvrzenky sám nečte. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-92f5938fe557b211"></a>
#### 4. Čtyři různé situace vypadají stejně, proto jen „nevíme“

**ID:** `SYMBOL-92f5938fe557b211` · **Funkce:** `241–248` · **Dekorátor:** ř. 232–240 · **Původní název:** `test_ctyri_ruzne_situace_vypadaji_stejne_takze_se_tvrdi_jen_NEVIME`

**Příprava:** Parametr `situace` (4 popisy situací) jen jako popisek; definice z [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb) nad stavem z [`_stav`](#symbol-27d9d38655aec029) (`POTVRZENKA_8_ZARI`).

**Požadovaný assert contract:** Zpráva obsahuje `NEVÍME` a neobsahuje `SELHALA`.

**Meze:** Vstup je pro všechny čtyři parametry stejný; parametr mění jen hlášku asertace. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-719b242015129f1a"></a>
#### 5. `stale` není mezi prokázanými poruchami

**ID:** `SYMBOL-719b242015129f1a` · **Funkce:** `251–255` · **Původní název:** `test_stale_NENI_v_prokazanych_poruchach`

**Příprava:** Množina `PROVEN_FAILURE_REASONS` z `app.alerting`.

**Požadovaný assert contract:** `stale` v ní není a množina je přesně `empty_artifact` a `not_encrypted`.

**Meze:** Kontroluje konstantu, ne její použití. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-a8693178900b2c13"></a>
#### 6. Prázdná kopie je prokázaná porucha a zpráva smí říct „SELHALA“

**ID:** `SYMBOL-a8693178900b2c13` · **Funkce:** `263–285` · **Původní název:** `test_prazdna_kopie_je_PROKAZANA_porucha_a_text_smi_rict_SELHALA`

**Příprava:** Stav z [`_stav`](#symbol-27d9d38655aec029) nad `POTVRZENKA_8_ZARI` s `finished_at` 2 h před `TEHDY` a `db_bytes` 0; definice z [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb).

**Požadovaný assert contract:** `state` je `STATE_ERROR` a `reason` `empty_artifact`; zpráva obsahuje `kopie záloh na NAS SELHALA`, `PRÁZDNÁ` a `NAS_COPY_LOG_PATH` a neobsahuje `NEVÍME`; připomínka obsahuje `{hours}`.

**Meze:** Druhou prokázanou poruchu `not_encrypted` test nezkouší. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-ee2963b4f5bdee6a"></a>
#### 7. Bez důvodu se tvrdí slabší věta

**ID:** `SYMBOL-ee2963b4f5bdee6a` · **Funkce:** `288–297` · **Původní název:** `test_bez_reason_se_tvrdi_to_SLABSI`

**Příprava:** Definice z [`nas_copy_definition`](../dohled/hlidac.md#symbol-081112d02f8f3dbb) nad slovníkem jen se `state` rovným `STATE_ERROR`.

**Požadovaný assert contract:** Zpráva obsahuje `NEVÍME` a `chybí čerstvá potvrzenka` a neobsahuje `SELHALA`.

**Meze:** Fixture `tmp_path` je v hlavičce, případ ji nepoužije. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-2b97ff2fc40cf848"></a>
#### 8. Zestárlá potvrzenka pořád budí, i když je stav „nevíme“

**ID:** `SYMBOL-2b97ff2fc40cf848` · **Funkce:** `324–341` · **Původní název:** `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do `sent`; hlídač z [`_watcher`](#symbol-a7287def03065ce0) se čtečkou z lambdy nad [`_snapshot_nas`](#symbol-096933588bdf2f49) (`STATE_UNKNOWN`, `stale`); jeden cyklus.

**Požadovaný assert contract:** Komponenty zpráv jsou přesně `backup_nas` a závažnost je `critical`.

**Meze:** Podle docstringu jde o pojistku proti umlčení poplachu. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-45d1b735656e1f89"></a>
#### 9. Ostatní „nevíme“ dál nebudí

**ID:** `SYMBOL-45d1b735656e1f89` · **Funkce:** `347–358` · **Dekorátor:** ř. 344–346 · **Původní název:** `test_ostatni_NEVIME_dal_NEBUDI`

**Příprava:** Parametr `reason` (4 hodnoty: `not_mounted`, `unreadable`, `unparseable`, `clock_skew`). Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do `sent`; hlídač z [`_watcher`](#symbol-a7287def03065ce0) se čtečkou z lambdy nad [`_snapshot_nas`](#symbol-096933588bdf2f49) (`STATE_UNKNOWN`, `reason`); jeden cyklus.

**Požadovaný assert contract:** Seznam `sent` je prázdný a v `watcher._critical` není `backup_nas`.

**Meze:** Že obrazovka „nevíme“ ukáže (docstring), tento případ nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-1f8655d2458e4f55"></a>
#### 10. Práh 52 h se neposunul

**ID:** `SYMBOL-1f8655d2458e4f55` · **Funkce:** `361–363` · **Původní název:** `test_prah_52h_se_neposunul`

**Příprava:** Konstanta `NAS_COPY_STALE_AFTER_HOURS` z `app.policy`.

**Požadovaný assert contract:** Hodnota je 52,0 h.

**Meze:** Kontroluje konstantu, ne její použití. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-b1ad0ee12ac6b057"></a>
#### 11. Budí jen kopie na NAS, ne certifikát

**ID:** `SYMBOL-b1ad0ee12ac6b057` · **Funkce:** `366–369` · **Původní název:** `test_budi_jen_kopie_na_NAS_ne_certifikat`

**Příprava:** Množina `WAKE_ON_STALE_UNKNOWN` z `app.alerting`.

**Požadovaný assert contract:** Množina je přesně `backup_nas`.

**Meze:** Kontroluje konstantu; dopočet `days_left` z docstringu zde neověřuje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-aebeb2a24af75211"></a>
#### 12. Zotavení dál funguje a smí tvrdit, že kopie běží

**ID:** `SYMBOL-aebeb2a24af75211` · **Funkce:** `372–391` · **Původní název:** `test_zotaveni_porad_funguje_a_smi_tvrdit_ze_kopie_bezi`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do `sent`. Slovník `stav` drží slovník zálohy; čtečka je lambda vracející `stav["nas"]`; hlídač z [`_watcher`](#symbol-a7287def03065ce0). První cyklus se stavem z [`_snapshot_nas`](#symbol-096933588bdf2f49) (`STATE_UNKNOWN`, `stale`), druhý se stavem `STATE_OK`, `fresh`.

**Požadovaný assert contract:** První zpráva má závažnost `critical`; po druhém cyklu jsou zprávy dvě, druhá má závažnost `recovery`, obsahuje `zase probíhá` a neobsahuje `NEVÍME` ani `NEPROBĚHLA`.

**Meze:** Fixture `tmp_path` je v hlavičce, případ ji nepoužije. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-c8c26c132c6285c7"></a>
#### 13. Připomínka po třech hodinách také říká „nevíme“

**ID:** `SYMBOL-c8c26c132c6285c7` · **Funkce:** `394–421` · **Původní název:** `test_pripominka_po_trech_hodinach_taky_rika_NEVIME`

**Příprava:** Vnořená asynchronní funkce `sender` připisuje odeslané slovníky do `sent`. Slovník `cas` drží čas; [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) sestavený přímo (testovací přístupy se neopisují, `reminder_hours=3`) s hodinami z lambdy nad `cas` a čtečkou z lambdy nad [`_snapshot_nas`](#symbol-096933588bdf2f49) (`STATE_UNKNOWN`, `stale`). Cyklus k `TEHDY` a druhý cyklus o 4 h později.

**Požadovaný assert contract:** Závažnosti zpráv jsou `critical` a `reminder`; druhá zpráva obsahuje `o kopii záloh na NAS pořád NEVÍME (déle než 3 h)` a neobsahuje `NEPROBĚHLA`.

**Meze:** Fixture `tmp_path` je v hlavičce, případ ji nepoužije. Připomínku přesně po 3 h test nezkouší (jen po 4 h). Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-d1880230327b4ea0"></a>
#### 14. Stará potvrzenka má stav „nevíme“, mechanismus zůstává

**ID:** `SYMBOL-d1880230327b4ea0` · **Funkce:** `429–439` · **Původní název:** `test_stara_potvrzenka_ma_stav_NEVIME_ale_mechanismus_zustava`

**Příprava:** Stav z [`_stav`](#symbol-27d9d38655aec029) nad `POTVRZENKA_8_ZARI`.

**Požadovaný assert contract:** `state` je `STATE_UNKNOWN`, `mechanism` `push`, `db_bytes` a `finished_at` jsou z potvrzenky; `reason_label` obsahuje `NAS_COPY_LOG_PATH` a `NEMÁME ČERSTVÝ DŮKAZ`.

**Meze:** Šablonu karty tento případ nečte. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-2f51fbb8710764e3"></a>
#### 15. „Nevíme“ barví platformu jako varování, ne kriticky

**ID:** `SYMBOL-2f51fbb8710764e3` · **Funkce:** `442–451` · **Původní název:** `test_NEVIME_barvi_platformu_zlute_a_ne_cervene`

**Příprava:** Množiny `WARNING_STATES` a `CRITICAL_STATES` z `app.policy`; konstanty `STATE_UNKNOWN` a `STATE_ERROR`.

**Požadovaný assert contract:** `STATE_UNKNOWN` je ve `WARNING_STATES` a není v `CRITICAL_STATES`; `STATE_ERROR` je v `CRITICAL_STATES`.

**Meze:** Barvu ani `dashboard.js` test nečte; kontroluje množiny. Vazba: bez CALC karty (případ kontroluje množiny stavů a barvení platformy, ne výpočet).

<a id="symbol-92838625d6997595"></a>
#### 16. Čerstvá potvrzenka je dál v pořádku

**ID:** `SYMBOL-92838625d6997595` · **Funkce:** `454–465` · **Původní název:** `test_cerstva_potvrzenka_je_dal_OK`

**Příprava:** Stav z [`_stav`](#symbol-27d9d38655aec029) nad `POTVRZENKA_8_ZARI` s `finished_at` 8 h před `TEHDY`.

**Požadovaný assert contract:** `state` je `STATE_OK`, `reason` `fresh` a `mechanism` `push`.

**Meze:** Jen jedno stáří. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-ccf7855c0b12a182"></a>
#### 17. Šablona karty radí podívat se do logu

**ID:** `SYMBOL-ccf7855c0b12a182` · **Funkce:** `468–478` · **Původní název:** `test_karta_na_system_ukaze_grep_do_logu`

**Příprava:** Text šablony `app/templates/system.html` (cesta od souboru testu).

**Požadovaný assert contract:** Šablona obsahuje `nas.reason == 'stale'`, `status přeskočen`, `NAS_COPY_LOG_PATH` a `nas.state == 'unknown' and nas.reason != 'stale'`.

**Meze:** Statická kontrola textu šablony, ne vykreslení. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-nas-poplach-rika-pravdu-2026-09-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_nas_poplach_rika_pravdu_2026_09_10.py` · **Umístění:** `1–483` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: poplach o kopii na NAS nesmí tvrdit víc, než dohled ví (10. 9. 2026), tři stavy, asymetrie skriptu a co test nehlídá. Importuje `asyncio`, `datetime`, `json`, `Path`, `pytest`, z `app.alerting` `ALERTS`, `PROVEN_FAILURE_REASONS`, `WAKE_ON_STALE_UNKNOWN`, `HAAlertWatcher` a `nas_copy_definition`, z `app.backup_status` stavy, `choose_nas_copy`, `read_status` a `snapshot`, z `app.policy` `CRITICAL_STATES`, `NAS_COPY_LOG_PATH`, `NAS_COPY_STALE_AFTER_HOURS` a `WARNING_STATES` a `WatchClient` z `tests.test_alerting`. Docstring na ř. 40 odkazuje na případ `test_stara_potvrzenka_POŘÁD_budi…` (s diakritikou); případ tohoto jména ve zdroji není, skutečné jméno je `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME` (FIND-D3-2100), platí kód. Konstanty `POTVRZENKA_8_ZARI` a `TEHDY` nemají vlastní identitu. Konec souboru tvoří tři komentářové řádky bez kódu.

<a id="symbol-27d9d38655aec029"></a>
#### `_stav`

**ID:** `SYMBOL-27d9d38655aec029` · **Umístění:** `103–111` · **Role:** pomocná definice

Vstupy: `tmp_path`, obsah potvrzenky a jménem čas (výchozí `TEHDY`). Zapíše obsah (řetězec beze změny, jinak JSON) do `nas_copy_status.json` a vrátí [`choose_nas_copy`](../dohled/provozni-potvrzenky.md#symbol-df2e64d3107d1fbd) nad výsledkem [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) s prahem `NAS_COPY_STALE_AFTER_HOURS`; podle docstringu jde o tentýž slovník, jaký vidí karta i hlídač. Podle výskytu jména ve zdroji ho používá 6 ze 17 případů modulu (č. 1, 2, 4, 6, 14, 16).

<a id="symbol-a7287def03065ce0"></a>
#### `_watcher`

**ID:** `SYMBOL-a7287def03065ce0` · **Umístění:** `305–317` · **Role:** pomocná definice

Vstupy: odesílač, čtečka a jménem čas (výchozí `TEHDY`). Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s novým `WatchClient`, testovacími přístupy (hodnoty se neopisují), `interval_seconds=1`, `reminder_hours=3`, odesílačem, hodinami z lambdy a zadanou čtečkou. Podle výskytu jména ve zdroji ho používají 3 ze 17 případů modulu (č. 8, 9, 12).

<a id="symbol-096933588bdf2f49"></a>
#### `_snapshot_nas`

**ID:** `SYMBOL-096933588bdf2f49` · **Umístění:** `320–321` · **Role:** pomocná definice

Vstupy: stav a důvod. Vrátí slovník zálohy jen s položkou `backup_nas` (stav, důvod a `age_hours` 56,0 h). Podle výskytu jména ve zdroji ho používají 4 ze 17 případů modulu (č. 8, 9, 12, 13).

<a id="symbol-6393d4c93f0f5358"></a>
#### `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu.sender` (vnořená funkce)

**ID:** `SYMBOL-6393d4c93f0f5358` · **Umístění:** `173–174` · **Role:** pomocná definice · **Vlastník:** [případ 5.3 `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu`](#symbol-4488347c265d71ee)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 201.

<a id="symbol-aa88bed437e8a36e"></a>
#### `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME.sender` (vnořená funkce)

**ID:** `SYMBOL-aa88bed437e8a36e` · **Umístění:** `334–335` · **Role:** pomocná definice · **Vlastník:** [případ 5.8 `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME`](#symbol-2b97ff2fc40cf848)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 338.

<a id="symbol-1d2372dba6f2c6b4"></a>
#### `test_ostatni_NEVIME_dal_NEBUDI.sender` (vnořená funkce)

**ID:** `SYMBOL-1d2372dba6f2c6b4` · **Umístění:** `352–353` · **Role:** pomocná definice · **Vlastník:** [případ 5.9 `test_ostatni_NEVIME_dal_NEBUDI`](#symbol-45d1b735656e1f89)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 355.

<a id="symbol-d0837f4586e0bb88"></a>
#### `test_zotaveni_porad_funguje_a_smi_tvrdit_ze_kopie_bezi.sender` (vnořená funkce)

**ID:** `SYMBOL-d0837f4586e0bb88` · **Umístění:** `377–378` · **Role:** pomocná definice · **Vlastník:** [případ 5.12 `test_zotaveni_porad_funguje_a_smi_tvrdit_ze_kopie_bezi`](#symbol-aebeb2a24af75211)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 381.

<a id="symbol-a5e25387f42ac4b3"></a>
#### `test_pripominka_po_trech_hodinach_taky_rika_NEVIME.sender` (vnořená funkce)

**ID:** `SYMBOL-a5e25387f42ac4b3` · **Umístění:** `399–400` · **Role:** pomocná definice · **Vlastník:** [případ 5.13 `test_pripominka_po_trech_hodinach_taky_rika_NEVIME`](#symbol-c8c26c132c6285c7)

Asynchronní odesílač: slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 411.

## Modul 6: `test_nocni_sada_tri_stavy_2026_09_23.py`

**Zdroj:** `admin-dashboard/tests/test_nocni_sada_tri_stavy_2026_09_23.py`

Modul dohledu podle docstringu (23. 9. 2026) hlídá dlaždici „Celá backendová sada“ se třemi stavy, kde zelená je jen prokazatelná. Sada byla podle docstringu 19.–21. 9. červená a potvrzenku `data/test_gate_status.json` nikdo nečetl; 22. 9. brána hlásila zelenou se 0 sesbíranými testy, proto je zelená s počtem prošlých pod dolní mezí „nevíme“. Případy volají čtečku [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) (s deníkem selhání `failures_path` i bez něj) k pevnému času `TED` (23. 9. 2026 06:00 UTC); potvrzenku skládá helper [`_potvrzenka`](#symbol-a60d1bc58e93b446). Poslední tři případy čtou konfiguraci [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), šablonu `system.html` a zdroj `app/alerting.py`. Kontrola mountu v nasazovacím skriptu je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód; veřejná půlka případu 20 je nový test `test_config_ma_obe_cesty` (ř. 238–245) mimo zmrazený inventář. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Vestavěnou fixture `tmp_path` žádá 18 případů. Případy jsou synchronní, bez asynchronních funkcí. Soubor nemá komentářový konec.

### Dohledatelné test cases

<a id="symbol-77f5c892bbf27f77"></a>
#### 1. Čerstvá zelená s počtem je v pořádku

**ID:** `SYMBOL-77f5c892bbf27f77` · **Funkce:** `53–59` · **Původní název:** `test_cerstva_zelena_s_poctem_je_ok`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) (výchozí: 2,5 h stará, režim `plna`, zelená, 2987 prošlých).

**Požadovaný assert contract:** `state` je `ok`, `reason` `fresh`, `proslo` 2987; `reason_label` obsahuje `2987 prošlo` a zkrácený commit `958c0eaf`.

**Meze:** Úplné znění popisku test nekontroluje. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-db0173faa128cb8d"></a>
#### 2. Práh je 26 h a dolní mez 100

**ID:** `SYMBOL-db0173faa128cb8d` · **Funkce:** `62–68` · **Původní název:** `test_prah_je_26_hodin_a_dolni_mez_100`

**Příprava:** Konstanty `TEST_GATE_STALE_AFTER_HOURS` a `TEST_GATE_MIN_PASSED` z `app.policy` a text `docker/run-full-gate.sh` (o dvě úrovně výš od složky testů).

**Požadovaný assert contract:** Práh je 26,0 h, mez 100 a skript obsahuje `"$POCET_SEBRANYCH" -lt 100`.

**Meze:** Shoda meze ve skriptu je jen textová; podle docstringu jde o totéž číslo u sběru. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-e250c1996f02a321"></a>
#### 3. Zelená s nulou nebo hrstkou prošlých je „nevíme“

**ID:** `SYMBOL-e250c1996f02a321` · **Funkce:** `75–80` · **Dekorátor:** ř. 74 · **Původní název:** `test_zelena_s_nulou_nebo_hrstkou_je_NEVIME`

**Příprava:** Parametr `proslo` (0, 1, 99); [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) s tímto počtem.

**Požadovaný assert contract:** `state` je `unknown`, `reason` `too_few`; `reason_label` obsahuje číslo `proslo` a `22. 9. 2026`.

**Meze:** Hranici přesně 100 test nezkouší. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-1046992571cd9683"></a>
#### 4. Zelená bez pole `proslo` je „nevíme“

**ID:** `SYMBOL-1046992571cd9683` · **Funkce:** `83–90` · **Původní název:** `test_zelena_bez_pole_proslo_je_NEVIME`

**Příprava:** Potvrzenka z [`_potvrzenka`](#symbol-a60d1bc58e93b446), z níž test pole `proslo` odstraní a soubor přepíše; čtečka [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40).

**Požadovaný assert contract:** `state` je `unknown` a `reason` `too_few`.

**Meze:** Jen chybějící pole. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-58bbc7a7895cacb4"></a>
#### 5. Hodnota `True` se nepočítá jako jeden test

**ID:** `SYMBOL-58bbc7a7895cacb4` · **Funkce:** `93–96` · **Původní název:** `test_bool_se_nepocita_jako_jeden_test`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) s `proslo` rovným `True`.

**Požadovaný assert contract:** `proslo` ve výsledku je `None` a `state` je `unknown`.

**Meze:** Důvod test nečte. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-f2233376bdbe5df9"></a>
#### 6. Červená sada je chyba a vypíše jména

**ID:** `SYMBOL-f2233376bdbe5df9` · **Funkce:** `102–119` · **Původní název:** `test_cervena_sada_je_error_a_vypise_jmena`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446): `zelena` `False`, návratový kód 1, 2980 prošlých, 6 padlých, 1 chyba a dvě jména v `cervene`.

**Požadovaný assert contract:** `state` je `error`, `reason` `red`; `reason_label` obsahuje `6 padlo` a `Nenasazovat`; `cervene` se rovná oběma jménům.

**Meze:** Počet chyb v popisku test nehledá. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-829f8479013989a7"></a>
#### 7. Červená s nulou prošlých je pořád červená

**ID:** `SYMBOL-829f8479013989a7` · **Funkce:** `122–126` · **Původní název:** `test_cervena_s_nulou_proslych_je_porad_cervena`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446): `zelena` `False`, 0 prošlých, 3 padlé.

**Požadovaný assert contract:** `state` je `error`.

**Meze:** Důvod test nečte. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-f6fcadacb426e988"></a>
#### 8. Chybějící soubor je „nevíme“

**ID:** `SYMBOL-f6fcadacb426e988` · **Funkce:** `132–136` · **Původní název:** `test_chybejici_soubor_je_NEVIME`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad neexistující cestou.

**Požadovaný assert contract:** `state` je `unknown`, `reason` `not_mounted` a `reason_label` obsahuje `redeploy.sh`.

**Meze:** Jen chybějící soubor bez deníku. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-84ac49ee1cd868fa"></a>
#### 9. Prázdný soubor je „nevíme“, ne rozbitý JSON

**ID:** `SYMBOL-84ac49ee1cd868fa` · **Funkce:** `139–146` · **Původní název:** `test_prazdny_soubor_je_NEVIME_ne_rozbity_json`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad prázdným souborem `test_gate_status.json`.

**Požadovaný assert contract:** `state` je `unknown`, `reason` `empty` a `reason_label` obsahuje `cron 3:30`.

**Meze:** Že redeploy zakládá prázdné potvrzenky, uvádí docstring; test to nekontroluje. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-4ac83ae5289ebd67"></a>
#### 10. Rozbitý JSON je „nevíme“

**ID:** `SYMBOL-4ac83ae5289ebd67` · **Funkce:** `149–154` · **Původní název:** `test_rozbity_json_je_NEVIME`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad souborem s neúplným JSON.

**Požadovaný assert contract:** `state` je `unknown` a `reason` `unparseable`.

**Meze:** Jen jeden rozbitý obsah. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0e5961c93cdb286d"></a>
#### 11. Stará zelená je „nevíme“, ne zelená

**ID:** `SYMBOL-0e5961c93cdb286d` · **Funkce:** `158–164` · **Dekorátor:** ř. 157 · **Původní název:** `test_stara_zelena_je_NEVIME_ne_zelena`

**Příprava:** Parametr `hodin` (26,01; 30; 72; 168 h); [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) s tímto stářím.

**Požadovaný assert contract:** `state` je `unknown`, `reason` `stale`, `zelena` zůstává `True` a `reason_label` obsahuje `26 h`.

**Meze:** Hranici přesně 26 h test nezkouší (viz případ 13 s 25,9 h). Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-278426a103b1ed59"></a>
#### 12. Stará červená je také „nevíme“

**ID:** `SYMBOL-278426a103b1ed59` · **Funkce:** `167–171` · **Původní název:** `test_stara_cervena_je_taky_NEVIME`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) 40 h stará se `zelena` `False`.

**Požadovaný assert contract:** `state` je `unknown` a `reason` `stale`.

**Meze:** Jen jedno stáří. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-4b00a4da09d46dc3"></a>
#### 13. Těsně pod prahem je ještě v pořádku

**ID:** `SYMBOL-4b00a4da09d46dc3` · **Funkce:** `174–176` · **Původní název:** `test_tesne_pod_prahem_je_jeste_ok`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) 25,9 h stará.

**Požadovaný assert contract:** `state` je `ok`.

**Meze:** Důvod test nečte. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-460bb681b8a705a9"></a>
#### 14. Jen sběr není plný běh

**ID:** `SYMBOL-460bb681b8a705a9` · **Funkce:** `179–182` · **Původní název:** `test_jen_sber_neni_plny_beh`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) s režimem `sber`.

**Požadovaný assert contract:** `state` je `unknown` a `reason` `not_full`.

**Meze:** Jen tento režim. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-6e76164c95cc2ac8"></a>
#### 15. Razítko z budoucnosti je „nevíme“

**ID:** `SYMBOL-6e76164c95cc2ac8` · **Funkce:** `185–188` · **Původní název:** `test_budoucnost_je_NEVIME`

**Příprava:** [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) s časem 5 h po `TED`.

**Požadovaný assert contract:** `state` je `unknown` a `reason` `clock_skew`.

**Meze:** Mez posunu test neurčuje. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-6078640763c734a0"></a>
#### 16. Stará potvrzenka s deníkem selhání je „selhalo“

**ID:** `SYMBOL-6078640763c734a0` · **Funkce:** `194–206` · **Původní název:** `test_stara_potvrzenka_s_denikem_je_SELHALO_ne_nevime`

**Příprava:** Deník `test_gate_failures.json` (selhání 23. 9. 2026 01:31 UTC, 3× po sobě, poslední chyba `docker není v PATH`); [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) 50 h stará, `failures_path` deník.

**Požadovaný assert contract:** `state` je `error`, `reason` `failing`, `failures_count` 3; `reason_label` obsahuje `3×` a `docker není v PATH`.

**Meze:** Jen jeden deník. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-12d04e5a5813ed73"></a>
#### 17. Chybějící potvrzenka s deníkem je také „selhalo“

**ID:** `SYMBOL-12d04e5a5813ed73` · **Funkce:** `209–214` · **Původní název:** `test_chybejici_potvrzenka_s_denikem_je_taky_SELHALO`

**Příprava:** Deník s jedním selháním (čas `x`); čtečka nad neexistující potvrzenkou.

**Požadovaný assert contract:** `state` je `error` a `reason` `failing`.

**Meze:** Neplatný čas selhání v deníku (`x`) výsledek podle testu neovlivní. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-5e6b31b35e0db2e1"></a>
#### 18. Deník bez důkazu nechá „nevíme“

**ID:** `SYMBOL-5e6b31b35e0db2e1` · **Funkce:** `218–224` · **Dekorátor:** ř. 217 · **Původní název:** `test_denik_bez_dukazu_necha_NEVIME`

**Příprava:** Parametr `obsah` deníku (3 hodnoty: `consecutive` 0, prázdný řetězec, rozbitý JSON); [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) 50 h stará.

**Požadovaný assert contract:** `state` je `unknown` a `reason` `stale`.

**Meze:** Jen tyto tři obsahy deníku a jedno stáří potvrzenky. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-9f2588df4863251b"></a>
#### 19. Čerstvá potvrzenka deník nepotřebuje

**ID:** `SYMBOL-9f2588df4863251b` · **Funkce:** `227–232` · **Původní název:** `test_cerstva_potvrzenka_denik_nepotrebuje`

**Příprava:** Deník s 9 selháními po sobě; [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) nad potvrzenkou z [`_potvrzenka`](#symbol-a60d1bc58e93b446) (čerstvá).

**Požadovaný assert contract:** `state` je `ok`.

**Meze:** Jen čerstvá zelená. Vazba: [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-9694d5b7e3749232"></a>
#### 20. Rozděleno: veřejná půlka a soukromá část testu

**ID:** `SYMBOL-9694d5b7e3749232` · **Stav:** rozděleno, část mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_config_ma_obe_cesty_a_redeploy_je_mountuje`

Commit `700456a50` (19. 11. 2026) tento případ rozdělil. Kontrola mountu v nasazovacím skriptu je v soukromé části testu mimo veřejný kód; veřejná půlka je nový test `test_config_ma_obe_cesty` (ř. 238–245), který kontroluje výchozí cesty potvrzenek v [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866). Jméno původního případu ve veřejném souboru `admin-dashboard/tests/test_nocni_sada_tri_stavy_2026_09_23.py` už není; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-ef87259d4624599f"></a>
#### 21. Šablona kreslí kartu s jedním odznakem

**ID:** `SYMBOL-ef87259d4624599f` · **Funkce:** `248–254` · **Původní název:** `test_sablona_system_kartu_kresli_a_ma_jeden_odznak`

**Příprava:** Text `app/templates/system.html`; výřez karty od `aria-label="Noční běh celé testovací sady"` po první `</section>`.

**Požadovaný assert contract:** Šablona obsahuje `sources.test_gate` a `Celá backendová sada`; ve výřezu je `tg.state or 'unknown'` právě jednou.

**Meze:** Statická kontrola textu šablony, ne vykreslení. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

<a id="symbol-85ecd5d694de034d"></a>
#### 22. Pětice potvrzenek hlídače zůstala netknutá

**ID:** `SYMBOL-85ecd5d694de034d` · **Funkce:** `257–262` · **Původní název:** `test_petice_potvrzenek_zustala_netknuta`

**Příprava:** Text zdroje `app/alerting.py`.

**Požadovaný assert contract:** Zdroj obsahuje `for component in ("backup", "backup_nas", "server_backup", "cert", "cleanup")` a neobsahuje `test_gate`.

**Meze:** Statická kontrola textu; podle docstringu je dlaždice záměrně mimo `snapshot` i webhooky. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

<a id="novy-symbol-test-nocni-sada-tri-stavy-2026-09-23-test-config-ma-obe-cesty"></a>
#### Nový symbol mimo zmrazený inventář: Konfigurace má obě cesty potvrzenek noční sady

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `238–245` · **Původní název:** `test_config_ma_obe_cesty`

**Příprava:** Výchozí [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (import uvnitř případu).

**Požadovaný assert contract:** `test_gate_status_path` je `/data/test_gate_status.json` a `test_gate_failures_path` `/data/test_gate_failures.json`.

**Meze:** Kontroluje jen výchozí hodnoty konfigurace. Podle docstringu je to veřejná půlka původního případu 20 (commit `700456a50`, 19. 11. 2026); kontrola mountu je v soukromé části testu mimo veřejný kód. Nový případ mimo zmrazený inventář, není klíčem C1. Vazba: bez CALC karty (případ kontroluje výchozí konfiguraci, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-nocni-sada-tri-stavy-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_nocni_sada_tri_stavy_2026_09_23.py` · **Umístění:** `1–262` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: dlaždice „Celá backendová sada“ se třemi stavy (23. 9. 2026), past z 22. 9. a doktrína „naměřená 0 je výsledek, chybějící údaj je neznalost“. Importuje `datetime`, `json`, `Path`, `pytest`, `TEST_GATE_MIN_PASSED` a `TEST_GATE_STALE_AFTER_HOURS` z `app.policy` a `read_test_gate_status` z `app.test_gate_status`. Konstanta `TED` nemá vlastní identitu.

<a id="symbol-a60d1bc58e93b446"></a>
#### `_potvrzenka`

**ID:** `SYMBOL-a60d1bc58e93b446` · **Umístění:** `26–47` · **Role:** pomocná definice

Vstupy: `tmp_path`, jménem stáří v hodinách (výchozí 2,5 h) a přepisy polí. Podle docstringu tvar podle `docker/run-full-gate.sh`. Čas `kdy` je `TED` minus stáří v pásmu UTC+2 (ISO na sekundy); dále autor skriptu, commit, režim `plna`, zelená, návratový kód 0, 2987 prošlých, 0 padlých a chyb, 43 přeskočených, 3030 sesbíraných, trvání 731 s a prázdná jména. Přepisy doplní, zapíše `test_gate_status.json` (UTF-8) a vrátí cestu. Podle výskytu jména ve zdroji ho používá 14 z 22 případů modulu (č. 1, 3, 4, 5, 6, 7, 11, 12, 13, 14, 15, 16, 18, 19).

## Modul 7: `test_not_started_nebarvi_platformu_2026_09_18.py`

**Zdroj:** `admin-dashboard/tests/test_not_started_nebarvi_platformu_2026_09_18.py`

Modul dohledu podle docstringu reaguje na 18. 9. 2026: po nasazení dohledu 1.12.0 svítila stránka `/study` natrvalo oranžově, protože prázdný graf náboru se vykresloval jako `not_instrumented`, který je ve `WARNING_STATES`, a `dashboard.js` z odznaku obarvil celou platformu. Studie přitom podle docstringu nikdy nezačala. Docstring rozlišuje `not_instrumented` (my to neměříme, barví) a `not_started` (měříme, ale ještě nezačalo, nebarví). Případy kontrolují množiny stavů v `app.policy`, politiku pro prohlížeč z [`browser_policy`](../dohled/pravidla.md#symbol-f19c62ae517434f6) a texty šablon `macros.html` a `study.html` (modulová cesta `_SABLONY`). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí. Soubor nemá komentářový konec.

### Dohledatelné test cases

<a id="symbol-41aab0f1222fb3be"></a>
#### 1. `not_started` nebarví platformu

**ID:** `SYMBOL-41aab0f1222fb3be` · **Funkce:** `46–57` · **Původní název:** `test_not_started_nebarvi_platformu`

**Příprava:** Množiny `WARNING_STATES` a `CRITICAL_STATES` z `app.policy` a slovník z [`browser_policy`](../dohled/pravidla.md#symbol-f19c62ae517434f6).

**Požadovaný assert contract:** `not_started` není ve `WARNING_STATES` ani v `CRITICAL_STATES` a není ani v `warningStates` a `criticalStates` politiky pro prohlížeč.

**Meze:** Že `dashboard.js` čte právě tuto politiku, uvádí komentář; test to nekontroluje. Vazba: bez CALC karty (případ kontroluje množiny stavů a barvení platformy, ne výpočet).

<a id="symbol-345bbdaf918234a1"></a>
#### 2. `not_instrumented` platformu barví dál

**ID:** `SYMBOL-345bbdaf918234a1` · **Funkce:** `60–63` · **Původní název:** `test_not_instrumented_platformu_barvi_dal`

**Příprava:** Množina `WARNING_STATES`.

**Požadovaný assert contract:** `not_instrumented` v ní je.

**Meze:** Politiku pro prohlížeč tento případ nečte. Vazba: bez CALC karty (případ kontroluje množiny stavů a barvení platformy, ne výpočet).

<a id="symbol-cd65b15d8cea3a5a"></a>
#### 3. Sdílené makro zná `not_started`

**ID:** `SYMBOL-cd65b15d8cea3a5a` · **Funkce:** `66–73` · **Původní název:** `test_sdilene_makro_zna_not_started`

**Příprava:** Text `app/templates/macros.html`.

**Požadovaný assert contract:** Text obsahuje `'not_started':`.

**Meze:** Statická kontrola textu; v kterém makru klíč leží, test neurčuje. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

<a id="symbol-2a4b114844de6797"></a>
#### 4. Stránka studie nehlásí nezačatou studii jako neměření

**ID:** `SYMBOL-2a4b114844de6797` · **Funkce:** `76–96` · **Původní název:** `test_study_nehlasi_nezacatou_studii_jako_nemereni`

**Příprava:** Text `app/templates/study.html`.

**Požadovaný assert contract:** Šablona obsahuje `'not_started','Timeline zatím nemá body'` a `'not_started','Zatím nebyl vydán žádný kód'`; řetězec `empty_state('not_instrumented'` je v ní právě jednou a šablona obsahuje `read-only agregát`.

**Meze:** Docstring říká, že test je psaný na význam, ne na počet výskytů; u `not_instrumented` kód přesto počítá výskyty a požaduje přesně 1, což komentář na ř. 89 výslovně chce (smí zbýt jen výskyt o agregátu). Statická kontrola textu šablony, ne vykreslení; že zbylý výskyt patří právě agregátu, test neověřuje (jen přítomnost `read-only agregát` kdekoli). Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-not-started-nebarvi-platformu-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_not_started_nebarvi_platformu_2026_09_18.py` · **Umístění:** `1–96` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: „ještě nezačalo“ není porucha a nesmí barvit platformu (18. 9. 2026), rozdíl `not_instrumented` a `not_started` a souvislost s `not_configured` u zdrojů. Importuje `Path` a z `app.policy` `CRITICAL_STATES`, `WARNING_STATES` a `browser_policy`. Modulová cesta `_SABLONY` (adresář šablon) nemá vlastní identitu.

## Modul 8: `test_ocekavane_zdroje_pacienta_2026_09_23.py`

**Zdroj:** `admin-dashboard/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py`

Modul dohledu podle docstringu (23. 9. 2026) hlídá per-pacientský blok „očekávané zdroje“ na `/patients`: platformní sonda je maximum přes účty, takže jeden živý účet barví Ouru zeleně, i když u druhého pacienta prsten týden mlčí. Backend podle docstringu posílá `p.sources` se souhlasem, položkami a seznamem nečekaných zdrojů; zdroj má stav `ok`, `stale`, `no_data`, `unknown` nebo `not_expected` a kotvu data dat (`data`, `date`, `inserted`). Případy kontrolují síto [`get_patient_ops`](../dohled/api-klient.md#symbol-f68ff45fa1c34942) přes klienta z [`_client_with`](#symbol-19d9b14e05e6ffb7) (s `_StubClient` a `_ok_envelope` z [`_StubClient`](#symbol-df762fce5f10892a) a [`_ok_envelope`](#symbol-073cc3b35dec5c2c) modulu 9 této stránky), popisky v `app.policy` a text `/patients`. Zdroj skládá [`_src`](#symbol-a99df01b3380289e), blok [`_sources`](#symbol-202422409b22228f), stránku [`_page`](#symbol-6af5fd04e1dc8161); modulová konstanta `PLNY` je blok s pěti zdroji (Oura `stale` s kotvou `inserted`, Garmin a Dexcom `ok`, Libre `not_expected`, Health Connect `unknown`). Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor patří do souběžné dávky W2-46, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Řádky skládají funkce `envelope`, `patient` a `patient_ops_data` z nečteného `admin-dashboard/tests/conftest.py`. Případy jsou synchronní, bez asynchronních funkcí. Konec souboru tvoří tři komentářové řádky bez kódu.

### Dohledatelné test cases

<a id="symbol-e88e532fd33b8c0e"></a>
#### 1. Klient pustí `sources` a odmítne desetinné číslo uvnitř

**ID:** `SYMBOL-e88e532fd33b8c0e` · **Funkce:** `71–78` · **Původní název:** `test_api_client_pusti_sources_a_odmitne_float_uvnitr`

**Příprava:** Klient z [`_client_with`](#symbol-19d9b14e05e6ffb7) nad daty `patient_ops_data` s pacientem s blokem `PLNY`; druhý klient s blokem, kde má Oura stáří 5,4 (desetinné číslo). Volá se [`get_patient_ops`](../dohled/api-klient.md#symbol-f68ff45fa1c34942).

**Požadovaný assert contract:** První výsledek má `state` `ok`, druhý `unknown`; `DashboardApiClient` je třída.

**Meze:** Kód chyby ani data výsledku test nečte. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-3910e18fdc94a027"></a>
#### 2. Každý stav backendu má popisek

**ID:** `SYMBOL-3910e18fdc94a027` · **Funkce:** `83–93` · **Původní název:** `test_kazdy_stav_backendu_ma_popisek`

**Příprava:** Mapy `PATIENT_SOURCE_STATE_LABELS`, `PATIENT_SOURCE_ANCHOR_LABELS` a `PATIENT_SOURCE_LABELS` z `app.policy`.

**Požadovaný assert contract:** Pět stavů, tři kotvy a pět zdrojů je mezi klíči map. Ikony: `ok` `✅`, `stale` a `no_data` `🔴`, `unknown` otazník; krátký text `unknown` obsahuje `nevíme`.

**Meze:** Ikonu a text `not_expected` test nečte. Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-9e643fbe1926c854"></a>
#### 3. Stránka `/patients` kreslí tři stavy

**ID:** `SYMBOL-9e643fbe1926c854` · **Funkce:** `103–114` · **Původní název:** `test_patients_kresli_tri_stavy`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem `PLNY`.

**Požadovaný assert contract:** Text obsahuje `Které zdroje se mají hlásit`, řádky `🔴 <strong>💍 Oura</strong> — NECHODÍ`, `✅ <strong>⌚ Garmin</strong> — teče`, `✅ <strong>🩸 Dexcom</strong> — teče` a `<strong>📱 Health Connect</strong> — nevíme` s ikonou otazníku na začátku řádku, dále `nechodí: heart_rate`, `Nečeká se` a `🩸 Libre`; neobsahuje `<strong>🩸 Libre</strong> —`.

**Meze:** Hledá řetězce v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-3eb1406cf4abea63"></a>
#### 4. Kotva `inserted` se přizná jako náhrada

**ID:** `SYMBOL-3eb1406cf4abea63` · **Funkce:** `117–119` · **Původní název:** `test_kotva_inserted_se_prizna_jako_nahrada`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem `PLNY`.

**Požadovaný assert contract:** Text obsahuje `čas vložení (náhrada`.

**Meze:** U kterého zdroje text stojí, test neurčuje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-445bb5f08e658efa"></a>
#### 5. `no_data` říká „nikdy nedorazilo“

**ID:** `SYMBOL-445bb5f08e658efa` · **Funkce:** `122–124` · **Původní název:** `test_no_data_rika_pripojeno_nikdy_nedorazilo`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem z [`_sources`](#symbol-202422409b22228f) s jedním zdrojem Oura ve stavu `no_data` z [`_src`](#symbol-a99df01b3380289e).

**Požadovaný assert contract:** Text obsahuje `nikdy nedorazilo`.

**Meze:** Slovo „připojeno“ z názvu test nehledá. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-3c05b1622fd2e12b"></a>
#### 6. Bez souhlasu se nekreslí žádný zdroj

**ID:** `SYMBOL-3c05b1622fd2e12b` · **Funkce:** `129–132` · **Původní název:** `test_bez_souhlasu_se_nekresli_zadny_zdroj`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem z [`_sources`](#symbol-202422409b22228f) bez položek a se souhlasem `missing`.

**Požadovaný assert contract:** Text obsahuje `Bez souhlasu` a `third_party_integrations` a neobsahuje `sources[oura]` ani `sources[garmin]`.

**Meze:** Položky jsou `None`; souhlas `missing` s neprázdnými položkami test nezkouší. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-db188558ee0d9aa8"></a>
#### 7. Neznámý souhlas je fail-closed

**ID:** `SYMBOL-db188558ee0d9aa8` · **Funkce:** `135–138` · **Původní název:** `test_neznamy_souhlas_je_fail_closed`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem z [`_sources`](#symbol-202422409b22228f) bez položek a se souhlasem `unknown`.

**Požadovaný assert contract:** Text obsahuje `Souhlas se nepodařilo zjistit` a neobsahuje `sources[`.

**Meze:** Položky jsou `None`. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-7986b09a5fde6b72"></a>
#### 8. Starší backend bez `sources` dá „nevíme“

**ID:** `SYMBOL-7986b09a5fde6b72` · **Funkce:** `143–146` · **Původní název:** `test_starsi_backend_bez_sources_da_nevime`

**Příprava:** Řádek z `patient` bez bloku `sources` ve `fake_api.patient_ops`; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `blok očekávaných zdrojů neposlal`.

**Meze:** Slovo „nevíme“ z názvu test nehledá. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-31c7572b2930d4ff"></a>
#### 9. Souhlas, ale prázdné položky je „nevíme“

**ID:** `SYMBOL-31c7572b2930d4ff` · **Funkce:** `149–151` · **Původní název:** `test_souhlas_ale_prazdne_items_je_nevime`

**Příprava:** Stránka z [`_page`](#symbol-6af5fd04e1dc8161) s blokem z [`_sources`](#symbol-202422409b22228f) s prázdným seznamem a souhlasem `granted`.

**Požadovaný assert contract:** Text obsahuje `sonda selhala`.

**Meze:** Slovo „nevíme“ z názvu test nehledá. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-ocekavane-zdroje-pacienta-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_ocekavane_zdroje_pacienta_2026_09_23.py` · **Umístění:** `1–156` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: per-pacientské očekávané zdroje na `/patients`, tři stavy a souhlas (23. 9. 2026) a šest zamykaných bodů. Importuje `DashboardApiClient` z `app.api_client`, `PATIENT_SOURCE_ANCHOR_LABELS`, `PATIENT_SOURCE_LABELS` a `PATIENT_SOURCE_STATE_LABELS` z `app.policy`, `envelope`, `patient` a `patient_ops_data` z `tests.conftest` a `_StubClient` a `_ok_envelope` z modulu 9. Konstanta `PLNY` nemá vlastní identitu.

<a id="symbol-19d9b14e05e6ffb7"></a>
#### `_client_with`

**ID:** `SYMBOL-19d9b14e05e6ffb7` · **Umístění:** `36–37` · **Role:** pomocná definice

Vstup: data řezu. Vrátí [`_StubClient`](#symbol-df762fce5f10892a) s odpovědí z [`_ok_envelope`](#symbol-073cc3b35dec5c2c) nad těmito daty. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 1).

<a id="symbol-a99df01b3380289e"></a>
#### `_src`

**ID:** `SYMBOL-a99df01b3380289e` · **Umístění:** `40–48` · **Role:** pomocná definice

Vstupy: klíč, stav a jménem stáří, kotva (výchozí `data`), očekávanost, mrtvé metriky, poznámka a způsob detekce (výchozí `token`). Vrátí slovník zdroje; čas posledních dat a kotvu vyplní jen při známém stáří, práh `stale_after_seconds` je 259 200 s (3 dny). Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 1, 5); dále deklarace modulu na ř. 60, 61, 62, 63, 64.

<a id="symbol-202422409b22228f"></a>
#### `_sources`

**ID:** `SYMBOL-202422409b22228f` · **Umístění:** `51–56` · **Role:** pomocná definice

Vstupy: položky (nebo `None`) a souhlas (výchozí `granted`). Vrátí blok se souhlasem, položkami a seznamem klíčů položek ve stavu `not_expected`. Podle výskytu jména ve zdroji ho používá 5 z 9 případů modulu (č. 1, 5, 6, 7, 9); dále deklarace modulu na ř. 59.

<a id="symbol-6af5fd04e1dc8161"></a>
#### `_page`

**ID:** `SYMBOL-6af5fd04e1dc8161` · **Umístění:** `98–100` · **Role:** pomocná definice

Vstupy: fixture `admin_client` a `fake_api` a blok zdrojů. Do `fake_api.patient_ops` vloží obálku s jedním pacientem z `patient` s tímto blokem a vrátí text `/patients`. Podle výskytu jména ve zdroji ho používá 6 z 9 případů modulu (č. 3, 4, 5, 6, 7, 9).

## Modul 9: `test_patients_ops_2026_08_31.py`

**Zdroj:** `admin-dashboard/tests/test_patients_ops_2026_08_31.py`

Modul dohledu podle docstringu (31. 8. 2026) hlídá per-pacientský dohled ve čtyřech bodech: do dohledu se nedostane zdravotní údaj (fail-closed síto řezu v [`get_patient_ops`](../dohled/api-klient.md#symbol-f68ff45fa1c34942)), stavy se mezi pacienty nesplétají, stav `degraded` nebudí a `critical` pošle jednu zprávu a pak připomínky, a poplach má druhou cestu a externí ping mrtvého muže. Síto zkouší [`_StubClient`](#symbol-df762fce5f10892a) (potomek [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) s podstrčenou odpovědí) nad obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c); stránku `/patients` čte fixture; vyhodnocení [`evaluate_patients`](../dohled/hlidac.md#symbol-f72428cfa141a74d) a [`patient_definitions`](../dohled/hlidac.md#symbol-5be935edfb06d016) běží nad zdroji z [`_sources`](#symbol-eb36c4bc65900453); celý hlídač [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) staví [`_watcher`](#symbol-aa6381cf11da2431) s klientem [`_WatchClient`](#symbol-e9e7d6f326a2a09c) a hodinami [`_Clock`](#symbol-bff612e3315eebf5). Oddíl 2b podle komentáře opravuje stav, kdy stránka u účtu bez tepu tvrdila „VYPNUTO uživatelem“; oddíl 2c barvy odznaků. Příprava závisí na fixture `admin_client` a `fake_api` z `admin-dashboard/tests/conftest.py`; ten soubor patří do souběžné dávky W2-46, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Řádky skládají funkce `envelope`, `patient` a `patient_ops_data` z nečteného `admin-dashboard/tests/conftest.py`. Asynchronní případy 26–31 mají značku `@pytest.mark.asyncio` (strojově 6 z 6); `pyproject.toml` dohledu `asyncio_mode` nenastavuje. Konec souboru tvoří tři komentářové řádky bez kódu. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-8eaa1a50008a445d"></a>
#### 1. Čistý provozní řez projde

**ID:** `SYMBOL-8eaa1a50008a445d` · **Funkce:** `56–60` · **Původní název:** `test_clean_operational_slice_passes_through`

**Příprava:** Klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c) nad výchozími daty `patient_ops_data`; [`get_patient_ops`](../dohled/api-klient.md#symbol-f68ff45fa1c34942).

**Požadovaný assert contract:** `state` je `ok` a štítek prvního pacienta je `P-aa11bb`.

**Meze:** Jen výchozí data. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-631a4a66b1f58b8c"></a>
#### 2. Glykémie v řezu se odmítne

**ID:** `SYMBOL-631a4a66b1f58b8c` · **Funkce:** `63–75` · **Původní název:** `test_glucose_value_in_slice_is_refused_not_rendered`

**Příprava:** Výchozí data s polem `cgm.last_value_mmol` 3,1 (mmol/l) u prvního pacienta; klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c).

**Požadovaný assert contract:** `state` je `unknown`, `error_code` je `patient_ops_health_data_leak` nebo `patient_ops_contract_mismatch` a `data` je `None`.

**Meze:** Vykreslení stránky (název, docstring) tento případ nezkouší; kontroluje jen výsledek klienta. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-c8bb96509048f3ef"></a>
#### 3. Desetinné číslo hluboko v řezu se odmítne

**ID:** `SYMBOL-c8bb96509048f3ef` · **Funkce:** `78–83` · **Původní název:** `test_float_hidden_deep_in_the_slice_is_still_refused`

**Příprava:** Výchozí data s polem `heartbeat.some_average` 7,4; klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c).

**Požadovaný assert contract:** `state` je `unknown` a `error_code` `patient_ops_health_data_leak`.

**Meze:** Jen jedno vnoření. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-910fbe6cf65cfcb7"></a>
#### 4. Identifikátor místo pseudonymu se odmítne

**ID:** `SYMBOL-910fbe6cf65cfcb7` · **Funkce:** `86–92` · **Původní název:** `test_identifier_instead_of_pseudonym_is_refused`

**Příprava:** Data s pacientem, jehož štítek je testovací e-mail (hodnota se neopisuje); klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c).

**Požadovaný assert contract:** `state` je `unknown` a `error_code` `patient_ops_identifier_leak`.

**Meze:** Jméno ani interní ID z docstringu test nezkouší. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-15ea742b81389c50"></a>
#### 5. Neznámý klíč se odmítne

**ID:** `SYMBOL-15ea742b81389c50` · **Funkce:** `95–100` · **Původní název:** `test_unknown_key_is_refused`

**Příprava:** Výchozí data s klíčem `diagnosis_note` u prvního pacienta; klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c).

**Požadovaný assert contract:** `state` je `unknown` a `error_code` `patient_ops_contract_mismatch`.

**Meze:** Jen jeden klíč. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-ca0d3356a5c21aee"></a>
#### 6. Stránka ukazuje každého pacienta zvlášť

**ID:** `SYMBOL-ca0d3356a5c21aee` · **Funkce:** `108–124` · **Původní název:** `test_page_shows_each_patient_separately`

**Příprava:** Do `fake_api.patient_ops` vloží obálku `envelope` s daty z `patient_ops_data`: `P-000dea` ve stavu `critical` s nálezy `heartbeat_stale` a `cgm_gap_night_now`, `P-111fit` ve stavu `ok`, nejhorší `critical`. Text `/patients`.

**Požadovaný assert contract:** Stav 200; text obsahuje oba štítky, `Alarmy NEFUNGUJÍ` a `TELEFON MLČÍ`.

**Meze:** Ke kterému pacientovi věty patří, test neurčuje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-326eaa03d8f73b43"></a>
#### 7. Stránka nevykreslí jednotky glykémie

**ID:** `SYMBOL-326eaa03d8f73b43` · **Funkce:** `127–130` · **Původní název:** `test_page_never_renders_glucose_units`

**Příprava:** Do `fake_api.patient_ops` vloží obálku `envelope` s daty z `patient_ops_data` (výchozí). Text `/patients`.

**Požadovaný assert contract:** Text malými písmeny neobsahuje `mmol`.

**Meze:** Jen výchozí data. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-31a0f2745fe8ab48"></a>
#### 8. Odmítnutý řez: stránka je fail-closed

**ID:** `SYMBOL-31a0f2745fe8ab48` · **Funkce:** `133–144` · **Původní název:** `test_page_is_fail_closed_when_slice_is_refused`

**Příprava:** `fake_api.patient_ops` je obálka se stavem `unknown`, `data` `None` a `error_code` `patient_ops_health_data_leak`. Text `/patients`.

**Požadovaný assert contract:** Stav 200; text obsahuje `není dostupný` a neobsahuje `Funguje`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-e30f87203948d79a"></a>
#### 9. Chybějící tep je vidět jako nález

**ID:** `SYMBOL-e30f87203948d79a` · **Funkce:** `147–157` · **Původní název:** `test_missing_heartbeat_is_visible_as_a_finding`

**Příprava:** Řádek `degraded` s nálezem `heartbeat_never` a tepem bez podpory a bez času; do `fake_api.patient_ops` vloží obálku `envelope` s daty z `patient_ops_data`. Text `/patients`.

**Požadovaný assert contract:** Text obsahuje `nikdy se neozval` a `telefon nikdy nehlásil svůj stav` a neobsahuje `nehlásí (starší APK)`.

**Meze:** Podle komentáře šlo dřív o tvrzení o příčině. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-a5fabfff697881fd"></a>
#### 10. Bez tepu stránka netvrdí vypnutý monitoring

**ID:** `SYMBOL-a5fabfff697881fd` · **Funkce:** `181–189` · **Původní název:** `test_no_heartbeat_never_claims_the_monitoring_is_off`

**Příprava:** Řádek z [`_silent_phone_row`](#symbol-bde2f16e2cb38315); do `fake_api.patient_ops` vloží obálku `envelope` s daty z `patient_ops_data`. Text `/patients`.

**Požadovaný assert contract:** Text neobsahuje `VYPNUTO uživatelem` ani `služba neběží` a obsahuje `nevíme, jestli monitoring běží`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-81b44da9b0ba9090"></a>
#### 11. Bez tepu stránka netvrdí chybějící pojistku

**ID:** `SYMBOL-81b44da9b0ba9090` · **Funkce:** `192–200` · **Původní název:** `test_no_heartbeat_does_not_claim_the_watchdog_is_missing`

**Příprava:** Řádek z [`_silent_phone_row`](#symbol-bde2f16e2cb38315); text `/patients`.

**Požadovaný assert contract:** Text neobsahuje `nenasazená` a obsahuje `o pojistce nemáme žádný údaj`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-be067fb44c848d92"></a>
#### 12. Neznámá oprávnění se řeknou, neschovají

**ID:** `SYMBOL-be067fb44c848d92` · **Funkce:** `203–212` · **Původní název:** `test_unknown_permissions_are_stated_not_hidden`

**Příprava:** Řádek z [`_silent_phone_row`](#symbol-bde2f16e2cb38315); text `/patients`.

**Požadovaný assert contract:** Text obsahuje `Zazvoní alarm vůbec?` a `o oprávněních nemáme jediný údaj` a neobsahuje `NOTIFIKACE ZAKÁZANÉ` ani `notifikace povolené`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-6842ea4b4a750487"></a>
#### 13. Telefon, který hlásí vypnutý monitoring, se tak dál jmenuje

**ID:** `SYMBOL-6842ea4b4a750487` · **Funkce:** `215–225` · **Původní název:** `test_phone_that_reports_monitoring_off_is_still_called_off`

**Příprava:** Řádek `critical` s nálezem `monitoring_disabled`, `monitoring_enabled` a `fgs_running` `False`; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `VYPNUTO uživatelem`, `služba neběží` a `má vypnuté sledování na pozadí`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-c5e96f64b80c2ab3"></a>
#### 14. Oprávnění `null` od živého telefonu je „nevíme“, ne zákaz

**ID:** `SYMBOL-c5e96f64b80c2ab3` · **Funkce:** `228–235` · **Původní název:** `test_null_permission_from_a_live_phone_is_unknown_not_denied`

**Příprava:** Řádek `unknown` s nálezem `monitoring_unknown` a `permissions.notifications` `None`; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `nevíme, jestli smí notifikovat` a neobsahuje `NOTIFIKACE ZAKÁZANÉ`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-d2c27fd0b11ef253"></a>
#### 15. Prázdný seznam nálezů u stavu mimo ok není klid

**ID:** `SYMBOL-d2c27fd0b11ef253` · **Funkce:** `238–245` · **Původní název:** `test_empty_reason_list_on_a_non_ok_state_is_not_read_as_calm`

**Příprava:** Pacient `unknown` bez nálezů; text `/patients`.

**Požadovaný assert contract:** Text neobsahuje `Žádný nález. Sběr běží` a obsahuje `není</strong> potvrzeně v pořádku`.

**Meze:** Hledá v celé stránce. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-fe651f07d4294fae"></a>
#### 16. Chybějící noční data jsou „nevíme“, ne pomlčka

**ID:** `SYMBOL-fe651f07d4294fae` · **Funkce:** `248–260` · **Původní název:** `test_missing_night_data_is_unknown_not_a_dash`

**Příprava:** Řádek `not_started` s nálezem `never_reported`, CGM bez času, zdroje a nočních údajů (0 měření), tep bez podpory, prázdná oprávnění a pojistka; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `noc nemáme z čeho spočítat`.

**Meze:** Nepřítomnost pomlčky test nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-67facf7b21beaf5a"></a>
#### 17. Každý stav pacienta má vlastní třídu odznaku

**ID:** `SYMBOL-67facf7b21beaf5a` · **Funkce:** `275–287` · **Původní název:** `test_each_patient_state_has_its_own_badge_class`

**Příprava:** Tři pacienti: `critical` (`heartbeat_stale`), `unknown` (`monitoring_unknown`) a `not_started` (`never_reported`); text `/patients`.

**Požadovaný assert contract:** Text obsahuje `state-critical`, `state-not_started` a `state-unknown`.

**Meze:** Že třída patří k odznaku správného pacienta, test neurčuje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-6b9ec8a5bf640c45"></a>
#### 18. Kritický pacient barví platformu červeně

**ID:** `SYMBOL-6b9ec8a5bf640c45` · **Funkce:** `290–295` · **Původní název:** `test_critical_patient_turns_the_platform_red`

**Příprava:** Množiny `CRITICAL_STATES` a `WARNING_STATES` a text stylu z [`_styles`](#symbol-87bb35b0c54499d0).

**Požadovaný assert contract:** `critical` je v `CRITICAL_STATES` a není ve `WARNING_STATES`; styl obsahuje `.status-badge.state-critical`.

**Meze:** Barvu pravidla ani `dashboard.js` test nečte. Vazba: bez CALC karty (případ kontroluje množiny stavů a barvení platformy, ne výpočet).

<a id="symbol-ca7838c24304e4ff"></a>
#### 19. `not_started` sám platformu nezhorší

**ID:** `SYMBOL-ca7838c24304e4ff` · **Funkce:** `298–304` · **Původní název:** `test_not_started_alone_does_not_degrade_the_platform`

**Příprava:** Množiny `WARNING_STATES` a `CRITICAL_STATES` a text stylu z [`_styles`](#symbol-87bb35b0c54499d0).

**Požadovaný assert contract:** `not_started` není v žádné z obou množin; styl obsahuje `.status-badge.state-not_started`.

**Meze:** Barvu pravidla test nečte. Vazba: bez CALC karty (případ kontroluje množiny stavů a barvení platformy, ne výpočet).

<a id="symbol-414709c131fa01c5"></a>
#### 20. Počet servisních účtů projde sítem

**ID:** `SYMBOL-414709c131fa01c5` · **Funkce:** `320–327` · **Původní název:** `test_service_account_count_survives_the_privacy_filter`

**Příprava:** Výchozí data s `service_accounts_excluded` 1; klient [`_StubClient`](#symbol-df762fce5f10892a) s obálkou z [`_ok_envelope`](#symbol-073cc3b35dec5c2c).

**Požadovaný assert contract:** `state` je `ok` a `data.service_accounts_excluded` je 1.

**Meze:** Jen hodnota 1. Vazba: bez CALC karty (případ kontroluje fail-closed síto řezu dohledu, ne výpočet).

<a id="symbol-9bb1d392a817e49c"></a>
#### 21. Vyloučení servisních účtů je na stránce vidět

**ID:** `SYMBOL-9bb1d392a817e49c` · **Funkce:** `330–339` · **Původní název:** `test_service_account_exclusion_is_visible_on_the_page`

**Příprava:** Výchozí data s `service_accounts_excluded` 1 v obálce `envelope`; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `Servisní účty vyloučené ze sledování` a `PATIENT_OPS_SERVICE_ACCOUNTS`; v 400 znacích po `Servisní účty vyloučené` není znak `@`.

**Meze:** Kontroluje jen úsek 400 znaků. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-06e33ec6bda175bd"></a>
#### 22. Bez pacientů to nevypadá jako zdravá platforma

**ID:** `SYMBOL-06e33ec6bda175bd` · **Funkce:** `342–354` · **Původní název:** `test_no_patients_left_is_not_reported_as_a_healthy_platform`

**Příprava:** Obálka s prázdným seznamem pacientů, nejhorším stavem `ok` a 1 vyloučeným servisním účtem; text `/patients`.

**Požadovaný assert contract:** Text obsahuje `Zatím žádný sledovaný účet` a neobsahuje `Alarmy NEFUNGUJÍ`.

**Meze:** Barvu platformy test nekontroluje. Mez přípravy: fixture z `admin-dashboard/tests/conftest.py` nečteny (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje popisek nebo text stránky či zprávy, ne výpočet).

<a id="symbol-6420cf9efd9d8065"></a>
#### 23. Budí jen kritičtí pacienti

**ID:** `SYMBOL-6420cf9efd9d8065` · **Funkce:** `378–388` · **Původní název:** `test_only_critical_patients_page`

**Příprava:** [`evaluate_patients`](../dohled/hlidac.md#symbol-f72428cfa141a74d) nad zdroji z [`_sources`](#symbol-eb36c4bc65900453) se třemi pacienty: `critical`, `degraded` a `ok`.

**Požadovaný assert contract:** Výsledek je přesně `patient:P-000aaa` `True`, `patient:P-111bbb` `False` a `patient:P-222ccc` `False`.

**Meze:** Jen tyto tři stavy. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-5201ce9d4fd00966"></a>
#### 24. Nečitelný řez nevyrobí poplach o pacientovi

**ID:** `SYMBOL-5201ce9d4fd00966` · **Funkce:** `391–395` · **Původní název:** `test_unreadable_patient_slice_produces_no_patient_alerts`

**Příprava:** [`evaluate_patients`](../dohled/hlidac.md#symbol-f72428cfa141a74d) nad zdroji z [`_sources`](#symbol-eb36c4bc65900453) s `backend_ok=False`.

**Požadovaný assert contract:** Výsledek je prázdný slovník.

**Meze:** Poplach komponenty `backend` (docstring) zde nezkouší. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-da0d7257c91748cc"></a>
#### 25. Zpráva vyjmenuje nálezy a zotavení netvrdí zdraví

**ID:** `SYMBOL-da0d7257c91748cc` · **Funkce:** `398–408` · **Původní název:** `test_alert_message_lists_reasons_and_recovery_does_not_claim_health`

**Příprava:** [`patient_definitions`](../dohled/hlidac.md#symbol-5be935edfb06d016) nad [`_sources`](#symbol-eb36c4bc65900453) s pacientem `P-000aaa` (`critical`, nálezy `notifications_denied` a `heartbeat_stale`).

**Požadovaný assert contract:** Zpráva obsahuje `P-000aaa` a `ZAKÁZANÉ NOTIFIKACE`; text zotavení obsahuje `sledování zase funguje` a neobsahuje `zdravý`.

**Meze:** Text druhého nálezu ve zprávě test nehledá. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-1c18ebb5b6238d04"></a>
#### 26. Kritický pacient pošle jednu zprávu, pak jen připomínky

**ID:** `SYMBOL-1c18ebb5b6238d04` · **Funkce:** `494–523` · **Dekorátor:** ř. 493 · **Původní název:** `test_critical_patient_sends_one_alert_then_only_reminders`

**Příprava:** Hodiny [`_Clock`](#symbol-bff612e3315eebf5), klient [`_WatchClient`](#symbol-e9e7d6f326a2a09c) s kritickým pacientem, hlídač z [`_watcher`](#symbol-aa6381cf11da2431). Cykly: start, +5 min, +3 h, pak pacient `ok` a +5 min.

**Požadovaný assert contract:** Po prvním cyklu je jediná zpráva `patient:P-000aaa` se závažností `critical`; po +5 min zůstává jedna; po +3 h je poslední zpráva `reminder` se štítkem pacienta; po zotavení `recovery` s `sledování zase funguje`.

**Meze:** Interval připomínky 3 h je daný v [`_watcher`](#symbol-aa6381cf11da2431) (`reminder_hours=3`). Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-a0402bcea2f581f5"></a>
#### 27. Pacient `degraded` nikdy nebudí

**ID:** `SYMBOL-a0402bcea2f581f5` · **Funkce:** `527–536` · **Dekorátor:** ř. 526 · **Původní název:** `test_degraded_patient_never_wakes_the_owner`

**Příprava:** Klient [`_WatchClient`](#symbol-e9e7d6f326a2a09c) s pacientem `degraded` (nálezy `cgm_gap_last_night` a `battery_optimized`); hlídač z [`_watcher`](#symbol-aa6381cf11da2431), dva cykly.

**Požadovaný assert contract:** Žádná odeslaná zpráva nemá komponentu začínající `patient:`.

**Meze:** Jiné komponenty test nefiltruje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-508e1ddaf3ddf9f4"></a>
#### 28. Poplach jde oběma cestami

**ID:** `SYMBOL-508e1ddaf3ddf9f4` · **Funkce:** `540–550` · **Dekorátor:** ř. 539 · **Původní název:** `test_alert_goes_out_through_both_paths`

**Příprava:** Klient [`_WatchClient`](#symbol-e9e7d6f326a2a09c) s kritickým pacientem; hlídač z [`_watcher`](#symbol-aa6381cf11da2431) s druhou adresou webhooku (hodnoty se neopisují); jeden cyklus.

**Požadovaný assert contract:** Mezi adresami odeslaných zpráv je hlavní i druhá adresa.

**Meze:** Shodu obsahu obou zpráv test nekontroluje. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-8d486a236bdc2e96"></a>
#### 29. Selhání hlavní cesty neblokuje druhou

**ID:** `SYMBOL-8d486a236bdc2e96` · **Funkce:** `554–576` · **Dekorátor:** ř. 553 · **Původní název:** `test_failing_primary_path_does_not_block_the_second_one`

**Příprava:** Vnořený `flaky_sender` vyvolá `OSError` pro hlavní adresu a jinak adresu zapíše do `delivered`. [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) sestavený přímo s klient [`_WatchClient`](#symbol-e9e7d6f326a2a09c), hodinami [`_Clock`](#symbol-bff612e3315eebf5) a druhou adresou (hodnoty se neopisují); jeden cyklus.

**Požadovaný assert contract:** `delivered` obsahuje přesně druhou adresu.

**Meze:** Jen selhání výjimkou `OSError`. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-3970ea4ca378f7ef"></a>
#### 30. Ping mrtvého muže jen po skutečném přečtení backendu

**ID:** `SYMBOL-3970ea4ca378f7ef` · **Funkce:** `580–594` · **Dekorátor:** ř. 579 · **Původní název:** `test_deadman_ping_only_when_backend_was_really_read`

**Příprava:** Hlídač z [`_watcher`](#symbol-aa6381cf11da2431) s klientem [`_WatchClient`](#symbol-e9e7d6f326a2a09c) (pacient `ok`) a adresou pingu; druhý hlídač s klientem `fail=True` (prázdný seznam); po jednom cyklu.

**Požadovaný assert contract:** První seznam pingů obsahuje přesně adresu pingu, druhý je prázdný.

**Meze:** Jen selhání klienta výjimkou `OSError`. Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

<a id="symbol-0c1432bf6bdf98e2"></a>
#### 31. Neplatná druhá adresa se odmítne při sestavení

**ID:** `SYMBOL-0c1432bf6bdf98e2` · **Funkce:** `598–607` · **Dekorátor:** ř. 597 · **Původní název:** `test_invalid_secondary_url_is_rejected_at_construction`

**Příprava:** [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s klientem [`_WatchClient`](#symbol-e9e7d6f326a2a09c) (prázdný seznam), krátkými zástupnými přístupy a druhou adresou `not-a-url`.

**Požadovaný assert contract:** Sestavení vyvolá `ValueError`.

**Meze:** Případ je označen jako asynchronní, ale nic neočekává (`await` neobsahuje). Vazba: bez CALC karty (hlídač poplachů a jeho brány nemají ve `vypocty-vyznam.json` výpočetní kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-patients-ops-2026-08-31"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_patients_ops_2026_08_31.py` · **Umístění:** `1–612` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: per-pacientský dohled v dashboardu (31. 8. 2026), čtyři hlídané díry. Importuje `datetime`, `pytest`, `HAAlertWatcher`, `evaluate_patients` a `patient_definitions` z `app.alerting`, `BackendCredentials`, `DashboardApiClient` a `SCHEMA_VERSION` z `app.api_client`, `CRITICAL_STATES` a `WARNING_STATES` z `app.policy` a `envelope`, `patient` a `patient_ops_data` z `tests.conftest`. Oddíly 1, 2, 2b, 2c, 2d a 3 odděluje komentářová hlavička.

<a id="symbol-df762fce5f10892a"></a>
#### `_StubClient`

**ID:** `SYMBOL-df762fce5f10892a` · **Umístění:** `31–40` · **Role:** pomocná definice

Potomek [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) s podstrčenou odpovědí; podle docstringu se testuje jen validační vrstva. Podle výskytu jména ve zdroji ho používá 6 z 31 případů modulu (č. 1, 2, 3, 4, 5, 20). Z dalších modulů této stránky ho podle výskytu jména volá modul 8 (přes import modulu).

<a id="symbol-398f2f8ba6f6081c"></a>
#### `_StubClient.__init__` (metoda)

**ID:** `SYMBOL-398f2f8ba6f6081c` · **Umístění:** `34–36` · **Role:** pomocná definice · **Vlastník:** [`_StubClient`](#symbol-df762fce5f10892a)

Vstup: odpověď. Zavolá konstruktor rodiče s testovací adresou backendu a krátkým zástupným klíčem služby (hodnoty se neopisují) a odpověď uloží.

<a id="symbol-bdd43558b5d58b16"></a>
#### `_StubClient.get` (metoda)

**ID:** `SYMBOL-bdd43558b5d58b16` · **Umístění:** `38–40` · **Role:** pomocná definice · **Vlastník:** [`_StubClient`](#symbol-df762fce5f10892a)

Vstupy: endpoint, token a jménem `window`. Ověří, že endpoint je `/patients/ops`, a vrátí uloženou odpověď.

<a id="symbol-073cc3b35dec5c2c"></a>
#### `_ok_envelope`

**ID:** `SYMBOL-073cc3b35dec5c2c` · **Umístění:** `43–53` · **Role:** pomocná definice

Vstup: data. Vrátí obálku se `SCHEMA_VERSION`, časy `generated_at` a `as_of` rovnými aktuálnímu času UTC (přípona `Z`), stavem `ok`, druhem zdroje `runtime`, čerstvostí `fresh` a zadanými daty. Podle výskytu jména ve zdroji ho používá 6 z 31 případů modulu (č. 1, 2, 3, 4, 5, 20). Z dalších modulů této stránky ho podle výskytu jména volá modul 8 (přes import modulu).

<a id="symbol-bde2f16e2cb38315"></a>
#### `_silent_phone_row`

**ID:** `SYMBOL-bde2f16e2cb38315` · **Umístění:** `171–178` · **Role:** pomocná definice

Vstupy: stav (výchozí `degraded`) a nálezy (výchozí `heartbeat_never`). Vrátí řádek z `patient` s tepem bez podpory a bez času a s prázdnými `permissions` a `watchdog`; podle docstringu přesně jak to posílá backend. Podle výskytu jména ve zdroji ho používají 3 z 31 případů modulu (č. 10, 11, 12).

<a id="symbol-87bb35b0c54499d0"></a>
#### `_styles`

**ID:** `SYMBOL-87bb35b0c54499d0` · **Umístění:** `307–312` · **Role:** pomocná definice

Bez vstupů. Vrátí text `app/static/styles.css` (cesta od souboru testu, `Path` importovaný uvnitř helperu). Podle výskytu jména ve zdroji ho používají 2 z 31 případů modulu (č. 18, 19).

<a id="symbol-eb36c4bc65900453"></a>
#### `_sources`

**ID:** `SYMBOL-eb36c4bc65900453` · **Umístění:** `362–375` · **Role:** pomocná definice

Vstupy: pacienti a jménem `backend_ok` (výchozí `True`). Vrátí osm obálek zdrojů hlídače: sedm bez dat (`overview` jen s prázdným `system`) a `patients` s daty z `patient_ops_data`; při `backend_ok=False` má `patients` stav `unknown` a `data` `None`. Podle výskytu jména ve zdroji ho používají 3 z 31 případů modulu (č. 23, 24, 25).

<a id="symbol-e9e7d6f326a2a09c"></a>
#### `_WatchClient`

**ID:** `SYMBOL-e9e7d6f326a2a09c` · **Umístění:** `414–456` · **Role:** pomocná definice

Náhradní klient hlídače se seznamem pacientů, příznakem selhání a počítadlem volání řezu. Podle výskytu jména ve zdroji ho používá 6 z 31 případů modulu (č. 26, 27, 28, 29, 30, 31).

<a id="symbol-c73c3b9dad0d1a08"></a>
#### `_WatchClient.__init__` (metoda)

**ID:** `SYMBOL-c73c3b9dad0d1a08` · **Umístění:** `415–418` · **Role:** pomocná definice · **Vlastník:** [`_WatchClient`](#symbol-e9e7d6f326a2a09c)

Vstupy: pacienti a jménem `fail` (výchozí ne). Uloží je a vynuluje počítadlo `calls`.

<a id="symbol-d47d7c3879bda783"></a>
#### `_WatchClient.login` (metoda)

**ID:** `SYMBOL-d47d7c3879bda783` · **Umístění:** `420–421` · **Role:** pomocná definice · **Vlastník:** [`_WatchClient`](#symbol-e9e7d6f326a2a09c)

Argumenty ignoruje a vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se dvěma testovacími tokenovými řetězci (hodnoty se neopisují).

<a id="symbol-b5dc73a13ed0f58f"></a>
#### `_WatchClient.get` (metoda)

**ID:** `SYMBOL-b5dc73a13ed0f58f` · **Umístění:** `423–450` · **Role:** pomocná definice · **Vlastník:** [`_WatchClient`](#symbol-e9e7d6f326a2a09c)

Vstupy: endpoint, token a jménem `window`. Při `fail` vyvolá `OSError`; jinak vrátí pevnou obálku podle endpointu: zdravé `/overview` a `/system`, prázdné `/models`, ingest s Dexcomem `ok`, aktivní Model A, shadow s 200 pokusy a 160 páry, živý kanál chyb a prázdné `/accounts-consents` (podle komentáře z 22. 9. 2026: bez pole souhlasů se poplach o souhlasech nevyhlásí).

<a id="symbol-e8b5d5f0db86d16c"></a>
#### `_WatchClient.get_patient_ops` (metoda)

**ID:** `SYMBOL-e8b5d5f0db86d16c` · **Umístění:** `452–456` · **Role:** pomocná definice · **Vlastník:** [`_WatchClient`](#symbol-e9e7d6f326a2a09c)

Vstup: token. Zvýší `calls`; při `fail` vyvolá `OSError`, jinak vrátí obálku s daty `patient_ops_data` nad uloženými pacienty.

<a id="symbol-bff612e3315eebf5"></a>
#### `_Clock`

**ID:** `SYMBOL-bff612e3315eebf5` · **Umístění:** `459–467` · **Role:** pomocná definice

Řízené hodiny hlídače. Podle výskytu jména ve zdroji ho používají 2 z 31 případů modulu (č. 26, 29); dále helper [`_watcher`](#symbol-aa6381cf11da2431).

<a id="symbol-9c709ef4db37f900"></a>
#### `_Clock.__init__` (metoda)

**ID:** `SYMBOL-9c709ef4db37f900` · **Umístění:** `460–461` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-bff612e3315eebf5)

Bez vstupů. Nastaví čas na 31. 8. 2026 02:00 UTC.

<a id="symbol-acec1ba188ad1205"></a>
#### `_Clock.__call__` (metoda)

**ID:** `SYMBOL-acec1ba188ad1205` · **Umístění:** `463–464` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-bff612e3315eebf5)

Vrátí aktuální nastavený čas.

<a id="symbol-67acb222cd3e0acb"></a>
#### `_Clock.advance` (metoda)

**ID:** `SYMBOL-67acb222cd3e0acb` · **Umístění:** `466–467` · **Role:** pomocná definice · **Vlastník:** [`_Clock`](#symbol-bff612e3315eebf5)

Vstupy: jménem argumenty `timedelta`. Posune čas o zadanou dobu.

<a id="symbol-aa6381cf11da2431"></a>
#### `_watcher`

**ID:** `SYMBOL-aa6381cf11da2431` · **Umístění:** `470–490` · **Role:** pomocná definice

Vstupy: klient, seznam `sent` a jménem druhá adresa, adresa pingu, seznam pingů a hodiny. Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s testovacími přístupy a adresami (hodnoty se neopisují), `interval_seconds=1`, `reminder_hours=3`, odesílačem `sender`, hodinami (výchozí nové [`_Clock`](#symbol-bff612e3315eebf5)), druhou adresou, adresou pingu a náhradou `pinger` jen při zadaném seznamu pingů. Podle výskytu jména ve zdroji ho používají 4 z 31 případů modulu (č. 26, 27, 28, 30).

<a id="symbol-ffa5a35d557e6236"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-ffa5a35d557e6236` · **Umístění:** `471–472` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-aa6381cf11da2431)

Asynchronní odesílač: dvojici adresa a zpráva připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 485.

<a id="symbol-a597066705e5f276"></a>
#### `_watcher.pinger` (vnořená funkce)

**ID:** `SYMBOL-a597066705e5f276` · **Umístění:** `474–475` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-aa6381cf11da2431)

Asynchronní náhrada pingu: adresu připíše do `pings`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 489.

<a id="symbol-89648fe33e3bd7e9"></a>
#### `test_failing_primary_path_does_not_block_the_second_one.flaky_sender` (vnořená funkce)

**ID:** `SYMBOL-89648fe33e3bd7e9` · **Umístění:** `557–560` · **Role:** pomocná definice · **Vlastník:** [případ 9.29 `test_failing_primary_path_does_not_block_the_second_one`](#symbol-8d486a236bdc2e96)

Asynchronní odesílač: pro adresu s hostitelem hlavního webhooku vyvolá `OSError`, jinak adresu připíše do `delivered`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 29) na ř. 571.

## Modul 10: `test_poplach_rika_stari_chyby_2026_09_19.py`

**Zdroj:** `admin-dashboard/tests/test_poplach_rika_stari_chyby_2026_09_19.py`

Modul dohledu podle docstringu reaguje na 15. 9. 2026: do Home Assistantu přišla zpráva o „nové“ chybě, která v logu chyb za posledních 48 hodin nebyla. Kořen podle docstringu: detektor označoval za novou chybu klíč, který nebyl v základu minulého cyklu, bez časového razítka, a základ vidí jen deset nejčastějších chyb za sedm dní. Oprava nese razítko `last_seen` až do zprávy; bez razítka zpráva říká „stáří neznámé“. Případy procházejí celý cyklus hlídače, popisek stáří [`_error_age_label`](../dohled/hlidac.md#symbol-592b7e810c315d70) a parser řezů [`_error_slices`](../dohled/hlidac.md#symbol-b839a8190dc0e846); poslední případ čte zdroj backendu (`backend/services/admin_dashboard_service.py` a `backend/repositories/app_error_log_repo.py`) od kořene repozitáře (modulová cesta `_REPO_ROOT`). Odesílač vyrábí [`_collect`](#symbol-8d4845e6e4163c98), razítko [`_stamp`](#symbol-727e6c18a6f8b70f), řez s vlastními razítky [`_envelope_with_ages`](#symbol-929750c7a63a50b2) a hlídač [`_watcher`](#symbol-e87ce2dc421660ce). `FakeClock`, `WatchClient`, `errors_envelope` a `make_watcher` jsou z `tests.test_alerting` (modul souběžné dávky W2-46, zde nečten). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` nežádá. Případy jsou synchronní, bez asynchronních funkcí; cyklus hlídače spouští `asyncio.run`. Příkaz spuštění v docstringu je projektový pokyn, ne zde provedený běh; tvrzení docstringu o mutaci (19. 9. 2026) zde není ověřené.

### Dohledatelné test cases

<a id="symbol-7d678d01228deb98"></a>
#### 1. Šest dní stará chyba se nehlásí jako čerstvá

**ID:** `SYMBOL-7d678d01228deb98` · **Funkce:** `79–99` · **Původní název:** `test_sest_dni_stara_chyba_se_nehlasi_jako_cerstva`

**Příprava:** Hodiny `FakeClock`, hlídač a klient z [`_watcher`](#symbol-e87ce2dc421660ce) (výchozí řez chyb z `errors_envelope`); první cyklus jako základ, pak nový řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2), posun hodin a druhý cyklus: `AttributeError` (50 výskytů, razítko před 10 min) a `DioException.connectionTimeout` (3, před 6 d 2 h), posun o 5 min.

**Požadovaný assert contract:** Odešle se právě jedna zpráva; obsahuje `DioException.connectionTimeout (nový, naposledy před 6 d)` a neobsahuje `před 0 min` ani `před 5 min`.

**Meze:** Jen jeden scénář. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-9b93cc55161d7c5d"></a>
#### 2. Čerstvá chyba říká minuty

**ID:** `SYMBOL-9b93cc55161d7c5d` · **Funkce:** `102–115` · **Původní název:** `test_cerstva_chyba_rika_minuty`

**Příprava:** Hodiny `FakeClock`, hlídač a klient z [`_watcher`](#symbol-e87ce2dc421660ce) (výchozí řez chyb z `errors_envelope`); první cyklus jako základ, pak nový řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2), posun hodin a druhý cyklus: `A` (5, před 3 h) a `_TypeError` (1, razítko 2 min před starým časem), posun o 5 min.

**Požadovaný assert contract:** První zpráva obsahuje `_TypeError (nový, naposledy před 7 min)`.

**Meze:** Podle komentáře je razítko 7 min před novým časem. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-952776ad4e039769"></a>
#### 3. Bez razítka zpráva přizná, že stáří nezná

**ID:** `SYMBOL-952776ad4e039769` · **Funkce:** `118–133` · **Původní název:** `test_bez_razitka_se_prizna_nevime`

**Příprava:** Hodiny `FakeClock`, hlídač a klient z [`_watcher`](#symbol-e87ce2dc421660ce) (výchozí řez chyb z `errors_envelope`); první cyklus jako základ, pak nový řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2), posun hodin a druhý cyklus: `A` (5) a `B` (2), oba bez razítka, posun o 5 min.

**Požadovaný assert contract:** První zpráva obsahuje `B (nový, stáří neznámé)` a neobsahuje `naposledy před`.

**Meze:** Jen klíče bez razítka. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-c75d7f13cce45fe3"></a>
#### 4. Nečitelné razítko je totéž co žádné

**ID:** `SYMBOL-c75d7f13cce45fe3` · **Funkce:** `136–147` · **Původní název:** `test_necitelne_razitko_je_totez_co_zadne`

**Příprava:** Hodiny `FakeClock`, hlídač a klient z [`_watcher`](#symbol-e87ce2dc421660ce) (výchozí řez chyb z `errors_envelope`); první cyklus jako základ, pak nový řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2), posun hodin a druhý cyklus: `A` (5, platné razítko 15. 9. 2026 08:41 UTC) a `B` (2, text místo razítka), posun o 5 min.

**Požadovaný assert contract:** První zpráva obsahuje `B (nový, stáří neznámé)`.

**Meze:** Popisek klíče `A` test nečte. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-a38b9b9fe9864d9e"></a>
#### 5. Náraz nese stáří také

**ID:** `SYMBOL-a38b9b9fe9864d9e` · **Funkce:** `150–159` · **Původní název:** `test_naraz_nese_stari_taky`

**Příprava:** Hodiny `FakeClock`, hlídač a klient z [`_watcher`](#symbol-e87ce2dc421660ce) (výchozí řez chyb z `errors_envelope`); první cyklus jako základ, pak nový řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2), posun hodin a druhý cyklus (výchozí řez `A` s 10 výskyty): `A` s 500 výskyty a razítkem před 26 h, posun o 5 min.

**Požadovaný assert contract:** První zpráva obsahuje `A (náraz, naposledy před 26 h)`.

**Meze:** Práh nárazu test neurčuje. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-f4d851b9f04d9f2f"></a>
#### 6. Ve frontě vyhraje novější razítko

**ID:** `SYMBOL-f4d851b9f04d9f2f` · **Funkce:** `162–189` · **Původní název:** `test_ve_fronte_vyhraje_novejsi_razitko`

**Příprava:** Hodiny `FakeClock`, hlídač z [`_watcher`](#symbol-e87ce2dc421660ce); základ `A` (1). Pak řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2) s `B` (před 1 min), +5 min a cyklus; pak `C` (2, před 6 d), +5 min a cyklus; pak `C` (3, před 1 min), +40 min a cyklus.

**Požadovaný assert contract:** Po prvním novém cyklu je jedna zpráva; po posledním jsou zprávy dvě a druhá obsahuje `C (nový, naposledy před 41 min)` a neobsahuje `před 6 d`.

**Meze:** Délku globální brzdy test neurčuje; podle komentářů čeká `C` ve frontě. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-3d8d3615427c1a45"></a>
#### 7. Popisek stáří na hranách jednotek

**ID:** `SYMBOL-3d8d3615427c1a45` · **Funkce:** `196–212` · **Původní název:** `test_popisek_stari_hrany`

**Příprava:** Sedm dvojic stáří a očekávaného popisku (30 s až 7 d) proti času `FakeClock().value`; [`_error_age_label`](../dohled/hlidac.md#symbol-592b7e810c315d70).

**Požadovaný assert contract:** 30 s je `naposledy před 0 min`, 59 min `před 59 min`, 60 min `před 1 h`, 47 h 59 min `před 47 h`, 48 h `před 2 d`, 6 d 23 h `před 6 d` a 7 d `před 7 d` (vše s předponou `naposledy`).

**Meze:** Zaokrouhlení mezi body test nezkouší. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-217bf12877375f34"></a>
#### 8. Razítko z budoucnosti

**ID:** `SYMBOL-217bf12877375f34` · **Funkce:** `215–221` · **Původní název:** `test_razitko_z_budoucnosti`

**Příprava:** [`_error_age_label`](../dohled/hlidac.md#symbol-592b7e810c315d70) s razítkem 30 min a 2 h po aktuálním čase a s `None`.

**Požadovaný assert contract:** 30 min v budoucnu dá `naposledy před 0 min`; 2 h v budoucnu i `None` dají `stáří neznámé`.

**Meze:** Hranici 1 h z docstringu test přesně nezkouší. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-3bbfb649637e7cb7"></a>
#### 9. Parser bere oba tvary razítka

**ID:** `SYMBOL-3bbfb649637e7cb7` · **Funkce:** `224–231` · **Původní název:** `test_parser_bere_oba_tvary_razitka`

**Příprava:** Tři tvary razítka (s `+00:00`, se `Z` a bez pásma); řez z [`_envelope_with_ages`](#symbol-929750c7a63a50b2) s klíčem `A`; [`_error_slices`](../dohled/hlidac.md#symbol-b839a8190dc0e846) a položka `server:A`.

**Požadovaný assert contract:** U každého tvaru je `last_seen` vyplněné, posun od UTC je nula a ISO tvar je `2026-09-15T08:41:00+00:00`.

**Meze:** Jen tyto tři tvary. Vazba: bez CALC karty (popisek stáří chyby v hlídači není mezi symboly výpočetních karet ve `vypocty-vyznam.json`).

<a id="symbol-9a05809adccc5391"></a>
#### 10. Backend posílá `last_seen` v řezu

**ID:** `SYMBOL-9a05809adccc5391` · **Funkce:** `238–251` · **Původní název:** `test_backend_last_seen_v_rezu_posila`

**Příprava:** Texty `backend/services/admin_dashboard_service.py` a `backend/repositories/app_error_log_repo.py` od kořene repozitáře.

**Požadovaný assert contract:** Služba obsahuje `"last_seen": _iso(r[4])` aspoň dvakrát a repozitář obsahuje `func.max(AppErrorLog.occurred_at).label("last_seen")`.

**Meze:** Statická kontrola textu backendu; skutečnou odpověď nečte. Vazba: bez CALC karty (případ čte zdrojový text šablony, skriptu, stylu nebo modulu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-poplach-rika-stari-chyby-2026-09-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_poplach_rika_stari_chyby_2026_09_19.py` · **Umístění:** `1–251` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: poplach o chybách říká, kdy se chyba stala (19. 9. 2026), kořen z 15. 9. a oprava. Importuje `asyncio`, `timedelta`, `Path`, `_error_age_label` a `_error_slices` z `app.alerting` a `FakeClock`, `WatchClient`, `errors_envelope` a `make_watcher` z `tests.test_alerting`. Modulová cesta `_REPO_ROOT` nemá vlastní identitu. Soubor nemá komentářový konec.

<a id="symbol-8d4845e6e4163c98"></a>
#### `_collect`

**ID:** `SYMBOL-8d4845e6e4163c98` · **Umístění:** `45–48` · **Role:** pomocná definice

Vstup: seznam `sent`. Vrátí vnořený asynchronní odesílač, který zprávy připisuje do seznamu. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; používá ho helper [`_watcher`](#symbol-e87ce2dc421660ce).

<a id="symbol-d8aee8cbddba3ef7"></a>
#### `_collect.sender` (vnořená funkce)

**ID:** `SYMBOL-d8aee8cbddba3ef7` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_collect`](#symbol-8d4845e6e4163c98)

Asynchronní odesílač: adresu ignoruje a slovník zprávy připíše do `sent`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_collect`) na ř. 48.

<a id="symbol-727e6c18a6f8b70f"></a>
#### `_stamp`

**ID:** `SYMBOL-727e6c18a6f8b70f` · **Umístění:** `51–54` · **Role:** pomocná definice

Vstupy: hodiny `FakeClock` a jménem argumenty `timedelta`. Vrátí ISO razítko o zadanou dobu před časem hodin (podle docstringu ve tvaru backendu s `+00:00`). Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 1, 2, 5, 6).

<a id="symbol-929750c7a63a50b2"></a>
#### `_envelope_with_ages`

**ID:** `SYMBOL-929750c7a63a50b2` · **Umístění:** `57–67` · **Role:** pomocná definice

Vstup: slovník klíč chyby na dvojici počet výskytů a razítko (nebo `None`). Sestaví řez z `errors_envelope` jen s počty a v řezu `kind` serverového kanálu pro položky bez zadaného razítka `last_seen` odstraní a ostatním ho nastaví na zadané. Podle výskytu jména ve zdroji ho používá 7 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6, 9).

<a id="symbol-e87ce2dc421660ce"></a>
#### `_watcher`

**ID:** `SYMBOL-e87ce2dc421660ce` · **Umístění:** `70–72` · **Role:** pomocná definice

Vstupy: řez chyb, seznam `sent` a hodiny. Vrátí dvojici klient `WatchClient` s tímto řezem a hlídač z `make_watcher` s odesílačem z [`_collect`](#symbol-8d4845e6e4163c98) a hodinami. Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 1, 2, 3, 4, 5, 6).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka. Vlastník je strojově ověřený podle ast: nejbližší obalující případ, helper, metoda, lokální funkce nebo třída (u člena třídy třída), nikdy jiná lambda (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-4014dfcd435a61ef"></a>`SYMBOL-4014dfcd435a61ef` · 254–257 | `_reader.lambda#1`, čtečka záloh vrácená helperem, kterou volá hlídač v cyklu | [helper modulu 4 `_reader`](#symbol-2a3a8defecacf429) | Vrátí slovník s kopiemi šablon pro `backup` a `backup_nas` podle stavů zadaných helperu. |
| <a id="symbol-ca0c9f4a4a2d1544"></a>`SYMBOL-ca0c9f4a4a2d1544` · 267 | `test_stara_kopie_posle_poplach_a_zotaveni_rekne_ze_zase_bezi.lambda#1`, argument `backup_reader` helperu `_watcher` | [případ 4.13 `test_stara_kopie_posle_poplach_a_zotaveni_rekne_ze_zase_bezi`](#symbol-697137d677923554) | Při každém volání sestaví čtečku z `_reader` podle aktuální hodnoty `stav["nas"]` a hned ji zavolá, takže změna stavu mezi cykly se projeví. |
| <a id="symbol-0e4ee26a6fb80855"></a>`SYMBOL-0e4ee26a6fb80855` · 202 | `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu.lambda#1`, argument `now` hlídače | [případ 5.3 `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu`](#symbol-4488347c265d71ee) | Vrátí pevný čas `TEHDY`. |
| <a id="symbol-989bd066658f7cfb"></a>`SYMBOL-989bd066658f7cfb` · 203–211 | `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu.lambda#2`, argument `backup_reader` hlídače | [případ 5.3 `test_REGRESE_10_zari_cely_cyklus_hlidace_posle_pravdivou_zpravu`](#symbol-4488347c265d71ee) | Vrátí souhrn `snapshot` nad pěti cestami (kopie, hlavní záloha, server a cert v `tmp_path`, chybějící úklid) k času `TEHDY`. |
| <a id="symbol-fdfe2386d2ba09fe"></a>`SYMBOL-fdfe2386d2ba09fe` · 315 | `_watcher.lambda#1`, argument `now` hlídače | [helper modulu 5 `_watcher`](#symbol-a7287def03065ce0) | Vrátí čas `now` zadaný helperu. |
| <a id="symbol-f12aaef304d5b5ed"></a>`SYMBOL-f12aaef304d5b5ed` · 338 | `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME.lambda#1`, čtečka záloh předaná helperu `_watcher` | [případ 5.8 `test_stara_potvrzenka_PORAD_budi_i_kdyz_je_stav_NEVIME`](#symbol-2b97ff2fc40cf848) | Vrátí slovník z `_snapshot_nas` se stavem `STATE_UNKNOWN` a důvodem `stale`. |
| <a id="symbol-674b980e0da92f66"></a>`SYMBOL-674b980e0da92f66` · 355 | `test_ostatni_NEVIME_dal_NEBUDI.lambda#1`, čtečka záloh předaná helperu `_watcher` | [případ 5.9 `test_ostatni_NEVIME_dal_NEBUDI`](#symbol-45d1b735656e1f89) | Vrátí slovník z `_snapshot_nas` se stavem `STATE_UNKNOWN` a důvodem z parametru `reason`. |
| <a id="symbol-f196356fe0095481"></a>`SYMBOL-f196356fe0095481` · 381 | `test_zotaveni_porad_funguje_a_smi_tvrdit_ze_kopie_bezi.lambda#1`, čtečka záloh předaná helperu `_watcher` | [případ 5.12 `test_zotaveni_porad_funguje_a_smi_tvrdit_ze_kopie_bezi`](#symbol-aebeb2a24af75211) | Vrátí aktuální hodnotu `stav["nas"]`, kterou případ mezi cykly mění. |
| <a id="symbol-7bc2001ce0745297"></a>`SYMBOL-7bc2001ce0745297` · 412 | `test_pripominka_po_trech_hodinach_taky_rika_NEVIME.lambda#1`, argument `now` hlídače | [případ 5.13 `test_pripominka_po_trech_hodinach_taky_rika_NEVIME`](#symbol-c8c26c132c6285c7) | Vrátí aktuální hodnotu `cas["ted"]`, kterou případ mezi cykly posune o 4 h. |
| <a id="symbol-bf6ad88bf50dc3f1"></a>`SYMBOL-bf6ad88bf50dc3f1` · 413 | `test_pripominka_po_trech_hodinach_taky_rika_NEVIME.lambda#2`, argument `backup_reader` hlídače | [případ 5.13 `test_pripominka_po_trech_hodinach_taky_rika_NEVIME`](#symbol-c8c26c132c6285c7) | Vrátí slovník z `_snapshot_nas` se stavem `STATE_UNKNOWN` a důvodem `stale`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „v žádné podobě“ nebo „pojistka“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Případy nad stránkami hledají řetězce v celém HTML; umístění v kartě ověřují jen tam, kde to výslovně uvádějí (výřez karty). Několik případů čte místo běhu zdrojový text šablon, stylu, skriptů `deploy/redeploy.sh` a `docker/run-full-gate.sh` nebo backendu. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 251 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, síť ani prohlížeč. `admin-dashboard/tests/conftest.py` (souběžná dávka W2-46) se nečetl; fixture a funkce z něj jsou popsané jen podle volání v testech. Produkční `app/policy.py`, `app/alerting.py`, `app/backup_status.py`, `app/test_gate_status.py`, `app/api_client.py`, `app/config.py`, `app/main.py`, šablony, `styles.css`, `dashboard.js`, `deploy/redeploy.sh`, `docker/run-full-gate.sh`, soubory backendu a cizí testové moduly (`test_cgm_jako_skupina_2026_09_07`, `test_alerting`, `test_dnd_unknown_je_v_nalezech_2026_09_21`) se zde nově nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
