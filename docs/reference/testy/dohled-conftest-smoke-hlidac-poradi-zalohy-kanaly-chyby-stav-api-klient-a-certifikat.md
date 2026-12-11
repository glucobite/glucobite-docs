# Testy dohledu: sdílený conftest, živý smoke, hlídač poplachů – pořadí, zálohy, kanály, chyby a stav –, kontrakt API klienta a TLS certifikát

**Vlastník oblasti:** vývoj / testy dohledu (správcovský web): sdílený conftest a atrapa backendu, ruční smoke produkce, hlídač poplachů (pořadí, zálohy, viditelnost kanálů, poplachy z telemetrie chyb, stav hlídače), kontrakt klienta API a potvrzenka TLS certifikátu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_cert_status_2026_09_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/conftest.py` | `81157d6729b60a398e29b64a3ac22249afbad8f947eb63934bc508ab144524e6` | 525 |
| `admin-dashboard/tests/live_smoke.py` | `f13e63793ce5c65e8662ac555e3fe53b929807bb33aa1df96e04404f96acda4d` | 62 |
| `admin-dashboard/tests/test_alert_order_2026_09_02.py` | `4a1f85a6a8fbbac1b9898af161d8ed0418f56ed4c067f178988f0ca51cc21fc3` | 223 |
| `admin-dashboard/tests/test_alerting.py` | `d1b29d1f7a60b360ae1caccb8a1aacd1b0d03f11e7b7469322f0292b0cf11f39` | 443 |
| `admin-dashboard/tests/test_alerting_backup_2026_08_26.py` | `2dbfabf204b64e47bebe2097564a3b22e35e95ace8c4f16f163f88f29e601d05` | 112 |
| `admin-dashboard/tests/test_alerting_channels_2026_09_01.py` | `447e93f8a4505c751b51c79799424fcf9171cd40c284b89968f152151327c4d9` | 144 |
| `admin-dashboard/tests/test_alerting_errors_2026_08.py` | `a50accb26ed62f98639e36e9c8887fd1ac0f7864b7b7bdfa55f8ea8b100e0b0a` | 340 |
| `admin-dashboard/tests/test_alerting_status_2026_08_25.py` | `5323fa32c73dd7401f6d6ddb75fd0e094f5a9ae9b7252f430defe4804aef7812` | 78 |
| `admin-dashboard/tests/test_api_contract.py` | `878941be0f20bf572ef234150c69675b1dac2cdb979089b2a4da34a63a44f7ab` | 304 |
| `admin-dashboard/tests/test_cert_status_2026_09_08.py` | `7b8a6b650a21720a183ffe55b52c772bd0e2b7b11365447d64d2978510f420a0` | 452 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Hlídač dohledu](../dohled/hlidac.md) · [API klient dohledu](../dohled/api-klient.md) · [Provozní potvrzenky](../dohled/provozni-potvrzenky.md) · [Hlavní web dohledu](../dohled/hlavni-web.md) · [Pravidla dohledu](../dohled/pravidla.md)

Deset modulů z adresáře `admin-dashboard/tests`: sdílený `conftest.py`, skript ručního smoke produkce a osm testových modulů (šest z nich má v názvu datum od srpna do 8. září 2026). Hlídají hlídač poplachů dohledu, který posílá zprávy do Home Assistantu, klienta, kterým dohled čte serverové API, a čtení potvrzenky TLS certifikátu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o hlídači a klientovi dohledu

Testy nedokládají, že poplachy v provozu skutečně dorazí ani že backend posílá právě tvar z atrap. Dokládají jen, co hlídač, klient a čtení potvrzenek vrátí nad syntetickými vstupy: ručními zdroji hlídače, atrapami klienta a transportu, řízenými hodinami a dočasnými soubory. Několik případů čte místo kódu text skriptů nebo statického souboru. Příklady:

- [Modul 3, případ 4](#symbol-13fe0bff3c847f86): zpráva o pacientovi odchází v cyklu hlídače před všemi infra poplachy.
- [Modul 3, případ 5](#symbol-4ef48aa9eea49527): zálohy odcházejí až po infra poplachech.
- [Modul 4, případ 5](#symbol-a66f534ac4aafd41): poměr párování shadow mezi 0,425 a 0,525 ze zdravého stavu nevyvolá poplach.
- [Modul 4, případ 8](#symbol-3b189701385103f9): trvající kritický stav připomene jednou za 3 h a zotavení odpočet vynuluje.
- [Modul 5, případ 5](#symbol-292d913f24e034c3): neznámý stav zálohy poplach nevyvolá.
- [Modul 6, případ 3](#symbol-33d30e9f114b0b52): bez hlídače stránka `/system` ukáže `misconfigured` a „NEFUNGUJE“.
- [Modul 7, případ 8](#symbol-025fd028bd4d2cfc): první cyklus po startu chyby jen zapamatuje a nic neodešle.
- [Modul 7, případ 11](#symbol-3a2c217bf61d3bc5): dvacet nových typů chyb odejde jako jedna souhrnná zpráva.
- [Modul 8, případ 4](#symbol-5fc184c6d2b8aa36): chybějící hlídač nesmí shodit `/ready` na 503.
- [Modul 9, případ 21](#symbol-f0cd4024ec08d6b4): souhrn studie s daty jednotlivců klient odmítne a vrátí `unknown` bez dat.
- [Modul 10, případ 4](#symbol-0228360a31c1d82f): self-signed certifikát s 3 650 dny je chyba `wrong_issuer`.
- [Modul 10, případ 8](#symbol-fcaf0beb5ad70846): ze zestárlé potvrzenky se dopočte rezerva 15 dní a hlásí se chyba.

Případy volají produkční hlídač, klienta, čtení potvrzenek a aplikaci dohledu přímo; tato stránka popisuje jen testy a pro produkční kód odkazuje na jejich přijaté reference. Pro vazby na výpočetní karty a pro tvrzení o volání se z produkčního kódu četla jen uvedená místa (seznam v rozsahu důkazu).

V souborech je 194 evidovaných identit: 100 terminálních test cases, 83 vlastních pomocných definic (40 definic nejvyšší úrovně včetně fixture a tříd, 27 metod tříd a 16 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 1 vnořená lambda (0 v případech, 1 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Časy jsou v sekundách (s), minutách (min), hodinách (h) a dnech; data a časy v testech jsou v UTC, není-li řečeno jinak. Poměr párování shadow je bezrozměrný podíl párů ze způsobilých pokusů. Velikosti jsou v bajtech (B), latence v milisekundách (ms), chyba modelu v atrapě v mmol/l, podíly v %, chyby v počtu událostí. Čísla v testech jsou syntetická vstupní data nebo očekávané hodnoty; dokládají, co program podle testu vrátí, nikoli provozní ani klinickou správnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md) — klasifikace potvrzenky TLS certifikátu a dopočet zbývajících dní, přímo, přes `snapshot` nebo přes stránku `/system` (moduly 6 a 10).
- [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md) — `read_status`, které čtení certifikátu vždy volá a které stránka `/system` volá i pro ostatní potvrzenky (moduly 6 a 10).
- [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md) a [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md) — stránka `/system` volá i čtení testovací brány a souhrn úspěšnosti upozornění; případy jejich výsledek nekontrolují (moduly 6 a 10).

Případy nad hlídačem poplachů, klientem API, nastavením, stavem aplikace a textem skriptů kartu nemají a uvádějí důvod bez karty; hlídač ani klient dohledu nemají v registru výpočetních karet kartu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `conftest.py`

**Zdroj:** `admin-dashboard/tests/conftest.py`

Sdílený `conftest.py` testů dohledu. Pytest ho načte pro adresář `admin-dashboard/tests`, takže jeho háčky platí pro celý sběr a jeho fixture jsou dostupné testovým modulům adresáře; třídu a funkce si moduly mohou i importovat. Obsahuje dva háčky pytest (záloha pro asynchronní testy bez pluginu `pytest-asyncio`), tvůrce obálky [`envelope`](#symbol-be80d5c272bbd6a4) a dat pacientů [`patient`](#symbol-2b20236e6cfac100) a [`patient_ops_data`](#symbol-8e22c806d4f5edcc), odpovědi se zapnutou k-suppression [`suppressed_k_responses`](#symbol-f4c36bef6221acc8), atrapu klienta backendu [`FakeApiClient`](#symbol-dc57131b715162fe) s výchozími odpověďmi a tři fixture: [`fake_api`](#symbol-4dddbf793842d90d), [`client`](#symbol-41a57d51a5df9897) a [`admin_client`](#symbol-293c18f8723d503c). Vlastní případy modul nemá, a jménem tedy žádnou fixture nežádá. V této dávce žádají fixture `fake_api` jménem dva případy modulu 4; třídu `FakeApiClient` importuje modul 6 přímo a modul 10 ji dostane přes cizí testový modul `tests.test_server_backup_status_2026_09_02`, který ji importuje odsud. Komentáře u výchozích odpovědí zdůvodňují, proč atrapa modeluje tvar, který backend posílá dnes; jde o tvrzení autora testu, backend se zde nečetl. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

Modul nemá žádné test cases; níže jsou jen jeho vlastní definice.

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-conftest"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/conftest.py` · **Umístění:** `1–525` · **Role:** registrační kořen

Lokální plugin pytest pro adresář testů dohledu (registrační kořen háčků a fixture). Bez docstringu. Importuje `datetime` a `timezone`, `re`, `pytest`, `TestClient` z `fastapi.testclient`, z `app.api_client` [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa), [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) a `SCHEMA_VERSION`, [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) a [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5). Konstanty `_ANON_ONE` (anonymizace s kohortou 1, `single_subject` ano) a `_ANON_NONE` (kohorta 0, `single_subject` ne; komentář: kohorta 0 není „jeden člověk“) na ř. 150–159 nemají vlastní identitu. Řádky 523–525 jsou komentář „EOF buffer“.

<a id="symbol-31432b85f5d04b5c"></a>
#### `pytest_configure`

**ID:** `SYMBOL-31432b85f5d04b5c` · **Umístění:** `21–25` · **Role:** pomocná definice

Háček pytest při startu sběru; vstup objekt konfigurace. Když není načtený plugin `asyncio`, přidá do konfigurace značku `asyncio` s popisem, že asynchronní test bez `pytest-asyncio` pustí conftest. Komentář na ř. 12–20 (TEST01, audit 25. 9. 2026) uvádí, že asynchronní testy se nesmějí tiše přeskočit. Volá ho pytest, ne případy ani jiné definice.

<a id="symbol-9ec73c4b0507d5a4"></a>
#### `pytest_pyfunc_call`

**ID:** `SYMBOL-9ec73c4b0507d5a4` · **Umístění:** `29–40` · **Role:** pomocná definice

Háček pytest pro volání testovací funkce s dekorátorem `@pytest.hookimpl(tryfirst=True)`; vstup položka testu. Uvnitř importuje `asyncio` a `inspect`. Pro funkci, která není korutinová, vrátí `None` (pytest pokračuje běžně); stejně tak, když je plugin `asyncio` k dispozici (komentář: ať to udělá on). Jinak sestaví argumenty podle `argnames` z `funcargs` položky, korutinu spustí přes `asyncio.run` a vrátí `True`. Volá ho pytest.

<a id="symbol-be80d5c272bbd6a4"></a>
#### `envelope`

**ID:** `SYMBOL-be80d5c272bbd6a4` · **Umístění:** `43–53` · **Role:** pomocná definice

Vstupy `state` (výchozí `ok`), `data` a `freshness` (výchozí `fresh`). Vrátí obálku kontraktu: `schema_version` = `SCHEMA_VERSION`, `generated_at` a `as_of` = týž aktuální čas UTC ve tvaru ISO s koncovkou `Z`, zadaný stav, `source_kind` `runtime`, čerstvost a data (bez dat prázdný slovník). Modul nemá žádné případy; podle výskytu jména ve zdroji ho používají helpery [`FakeApiClient`](#symbol-dc57131b715162fe), [`suppressed_k_responses`](#symbol-f4c36bef6221acc8). Jiný modul této stránky ho nepoužívá.

<a id="symbol-2b20236e6cfac100"></a>
#### `patient`

**ID:** `SYMBOL-2b20236e6cfac100` · **Umístění:** `56–122` · **Zmrazený rozsah (historie):** `56–119` · **Role:** pomocná definice

Vstupy `label` (výchozí syntetický štítek pacienta), `state` (výchozí `ok`), `reasons` a pojmenované přepisy. Vrátí jeden řádek pacienta v tvaru kontraktu `patient-ops-v1`: štítek, stav, důvody (bez nich prázdný seznam), blok `cgm` (poslední hodnota 31. 8. 2026 05:00 UTC, stáří 240 s, zdroj `dexcom_g7`, největší noční mezera 600 s, noční pokrytí 97 %, 116 nočních hodnot), noční okno 30. 8. 20:00 až 31. 8. 06:00 UTC, blok `heartbeat` (podporovaný, stáří 120 s, monitorování a služba v popředí zapnuté, 0 selhání po sobě, zdroj CGM `dexcom` připojený), blok `permissions` se sedmi oprávněními s hodnotou `True`, `watchdog` (nastavený na 31. 8. 05:45 UTC, 0 spuštění) a blok `app` s verzí `9.42.0+142`, Androidem, SDK 36 a prázdnými údaji widgetu. Přepisy nahradí celé klíče nejvyšší úrovně (`row.update`). Docstring: řádek schválně nemá desetinné číslo; komentáře: `None` u widgetu je pravdivý výchozí stav a verze 9.42.0 je od 31. 10. 2026 záměrně matici neznámá. Modul nemá žádné případy; podle výskytu jména ve zdroji ho používá helper [`patient_ops_data`](#symbol-8e22c806d4f5edcc). Jiný modul této stránky ho nepoužívá.

<a id="symbol-8e22c806d4f5edcc"></a>
#### `patient_ops_data`

**ID:** `SYMBOL-8e22c806d4f5edcc` · **Umístění:** `125–143` · **Zmrazený rozsah (historie):** `122–140` · **Role:** pomocná definice

Vstupy `patients` (bez nich jeden řádek z [`patient`](#symbol-2b20236e6cfac100)) a `worst` (výchozí `ok`). Vrátí data kontraktu `patient-ops-v1`: řádky, nejhorší stav, počty řádků podle stavu (spočtené ze vstupu) a prahy: varování mezery CGM 1 800 s, kritická mezera v noci 10 800 s a ve dne 21 600 s, varování heartbeatu 5 400 s, kritický heartbeat 10 800 s a noc 22–8 h místního času. Modul nemá žádné případy; podle výskytu jména ve zdroji ho používá helper [`FakeApiClient`](#symbol-dc57131b715162fe). Jiný modul této stránky ho nepoužívá.

<a id="symbol-f4c36bef6221acc8"></a>
#### `suppressed_k_responses`

**ID:** `SYMBOL-f4c36bef6221acc8` · **Umístění:** `162–201` · **Zmrazený rozsah (historie):** `159–198` · **Role:** pomocná definice

Bez vstupů. Vrátí odpovědi backendu se zapnutou k-suppression pro `/accounts-consents`, `/history/accounts`, `/model-a/shadow-aggregate` a `/system/ingest-health`, každou přes [`envelope`](#symbol-be80d5c272bbd6a4) se stavem `suppressed` a důvodem `cohort_below_k`; ingest má práh 5 a pět zdrojů (`dexcom`, `libre`, `garmin`, `oura`, `health_connect`) ve stavu `suppressed` s počtem připojených `None`. Docstring: práh k ≥ 5 se 18. 9. 2026 sundal, fail-closed vykreslení je ale dál živý kód, a testy, které ho hlídají, si tento tvar dosadí výslovně; výchozí odpovědi atrapy ho nemají. Modul nemá žádné případy; podle výskytu jména ve zdroji ho nevolá ani jiná definice modulu. Jiný modul této stránky ho nepoužívá. Použití mimo dávku se zde neověřovalo.

<a id="symbol-dc57131b715162fe"></a>
#### `FakeApiClient`

**ID:** `SYMBOL-dc57131b715162fe` · **Umístění:** `204–476` · **Zmrazený rozsah (historie):** `201–473` · **Role:** pomocná definice

Atrapa klienta backendu pro [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5): drží výchozí odpovědi a zaznamenává volání. Metody pokrývají přihlášení, obnovu tokenu, čtení endpointu, audit, studii, potraviny a provoz pacientů; metody kromě přihlášení a obnovy ověřují assertem, že token je mezi platnými. Modul nemá žádné případy; podle výskytu jména ve zdroji ho používá helper [`fake_api`](#symbol-4dddbf793842d90d). Z dalších modulů této stránky ho podle výskytu jména po importu používají moduly 6 a 10 (modul 10 přes re-export v cizím modulu).

<a id="symbol-f3b2635d14dfc96d"></a>
#### `FakeApiClient.__init__` (metoda)

**ID:** `SYMBOL-f3b2635d14dfc96d` · **Umístění:** `205–429` · **Zmrazený rozsah (historie):** `202–426` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Bez vstupů. Založí prázdný záznam auditních payloadů, výsledek auditu `True`, chybu přihlášení `None`, prázdný záznam volání obnovy, chybu obnovy `None`, obnovený token a množinu dvou platných syntetických access tokenů, prázdný záznam volání `get` a slovník `responses` s 15 endpointy přes [`envelope`](#symbol-be80d5c272bbd6a4): `/overview` (blok `privacy`: práh 5, klinické karty dostupné, anonymizace s kohortou 1 a `single_subject`, 1 skutečný pacient, revize `not_required`, limit revize 2 potvrzený pro 2 pacienty 29. 9. 2026), `/system` (stav a čerstvost `stale`; API `ok`, databáze `ok` s odezvou 1,2 ms, migrace `0080` proti `0080` se shodou, plánovač a úložiště `ok`; tři řádky `ingest`: Dexcom čerstvý 300 s, Oura `stale` 259 200 s, Health Connect `not_instrumented`; bez bloku `backend`), `/models` bez modelů, `/model-a/status` aktivní a neschválený, `/model-a/shadow` s 1 pokusem, `/model-a/shadow-aggregate` (okno 7 dní, 1 uživatel, 100 pokusů, 80 párů, medián MAE 0,9 mmol/l, pokrytí intervalu 80 %, p95 latence 15 ms, rychlá změna `not_instrumented`), `/system/ingest-health` (práh 5; Dexcom a Garmin `ok` s 1 uživatelem a 100 % čerstvých, Oura `ok` s potrubím `stale` a 0 % čerstvých, Libre a Health Connect `not_configured`), tři prázdné historie (`model-a-shadow`, `model-a-shadow-aggregate`, `ingest`), `/history/accounts` s jedním dnem 17. 9. 2026, `/accounts-consents` (1 účet, souhlas `essential` 1, vynucení `enabled`), `/errors/top` `not_instrumented` s nulami, `/study/summary` s nulovými účty a prázdnou řadou a `/foods/not-found` s nulami a stropem 2 000 položek. Dále `patient_ops` přes [`patient_ops_data`](#symbol-8e22c806d4f5edcc) (jeden zdravý pacient) a `study_invites` s jednou nepoužitou pozvánkou `P01` (platnost do 23. 8. 2026 12:00 UTC). Komentáře na ř. 227–228 a 329–330 uvádějí, že suppressed varianta žije v `suppressed_k_responses()` „níž“; ve zdroji je ale tato funkce definovaná výš (ř. 162–201), před třídou na ř. 204. Platí kód.

<a id="symbol-cb90467dad39ce9e"></a>
#### `FakeApiClient.login` (metoda)

**ID:** `SYMBOL-cb90467dad39ce9e` · **Umístění:** `431–436` · **Zmrazený rozsah (historie):** `428–433` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Vstupy e-mail a heslo. S nastavenou `login_error` vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa) s tímto kódem; jiná dvojice než syntetický testový správce vyvolá `ApiError` `unauthenticated` s HTTP 401; jinak vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se syntetickým access a refresh tokenem.

<a id="symbol-c10bef453fb93903"></a>
#### `FakeApiClient.refresh` (metoda)

**ID:** `SYMBOL-c10bef453fb93903` · **Umístění:** `438–443` · **Zmrazený rozsah (historie):** `435–440` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Vstup refresh cookie. Připíše ji do `refresh_calls`; s nastavenou `refresh_error` vyvolá `ApiError`, jinak vrátí `refreshed_token`. Komentář (AUD8-016): dohled si po zhruba 45 min vymění access token přes refresh cookie.

<a id="symbol-5b2ea5c34ae22301"></a>
#### `FakeApiClient.get` (metoda)

**ID:** `SYMBOL-5b2ea5c34ae22301` · **Umístění:** `445–450` · **Zmrazený rozsah (historie):** `442–447` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Vstupy endpoint, access token a jménem `window`. Token musí být mezi platnými (assert). U endpointů začínajících `/history/` a u `/model-a/shadow` a `/errors/top` musí být okno jedno z `7d`, `30d`, `60d`, `90d` (assert). Připíše dvojici endpoint a okno do `get_calls` a vrátí odpověď ze slovníku `responses`; neznámý endpoint skončí `KeyError`.

<a id="symbol-357dd48a50c16b75"></a>
#### `FakeApiClient.audit` (metoda)

**ID:** `SYMBOL-357dd48a50c16b75` · **Umístění:** `452–455` · **Zmrazený rozsah (historie):** `449–452` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Vstupy token a jménem `action`, `section` a `occurred_at`. Ověří token, připíše slovník se třemi poli do `audit_payloads` a vrátí `audit_result`.

<a id="symbol-85269bbbf210ca7f"></a>
#### `FakeApiClient.get_study_invites` (metoda)

**ID:** `SYMBOL-85269bbbf210ca7f` · **Umístění:** `457–460` · **Zmrazený rozsah (historie):** `454–457` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Ověří token, připíše volání `/api/v1/auth/study/invites` bez okna a vrátí `study_invites`.

<a id="symbol-bf1297d1ce9316a7"></a>
#### `FakeApiClient.get_study_summary` (metoda)

**ID:** `SYMBOL-bf1297d1ce9316a7` · **Umístění:** `462–465` · **Zmrazený rozsah (historie):** `459–462` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Ověří token, připíše volání `/study/summary` bez okna a vrátí odpověď `/study/summary` ze slovníku `responses`.

<a id="symbol-cc6d00e3c330f459"></a>
#### `FakeApiClient.get_foods_not_found` (metoda)

**ID:** `SYMBOL-cc6d00e3c330f459` · **Umístění:** `467–471` · **Zmrazený rozsah (historie):** `464–468` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Vstupy token a `top` (výchozí 20). Ověří token, připíše `/foods/not-found` s hodnotou `top` a vrátí odpověď ze slovníku. Docstring: stránka „Potraviny: co lidé nenajdou“ (U7-7).

<a id="symbol-d1439b53dbb8ab8f"></a>
#### `FakeApiClient.get_patient_ops` (metoda)

**ID:** `SYMBOL-d1439b53dbb8ab8f` · **Umístění:** `473–476` · **Zmrazený rozsah (historie):** `470–473` · **Role:** pomocná definice · **Vlastník:** [`FakeApiClient`](#symbol-dc57131b715162fe)

Ověří token, připíše volání `/patients/ops` bez okna a vrátí `patient_ops`.

<a id="symbol-4dddbf793842d90d"></a>
#### `fake_api`

**ID:** `SYMBOL-4dddbf793842d90d` · **Umístění:** `480–481` · **Zmrazený rozsah (historie):** `477–478` · **Role:** pomocná definice

Fixture s výchozím rozsahem (jeden test) bez vstupů; vrátí novou instanci [`FakeApiClient`](#symbol-dc57131b715162fe). V conftestu ji žádá fixture `client`. V této dávce ji jménem žádají případy 4.12 a 4.13.

<a id="symbol-41a57d51a5df9897"></a>
#### `client`

**ID:** `SYMBOL-41a57d51a5df9897` · **Umístění:** `485–501` · **Zmrazený rozsah (historie):** `482–496` · **Role:** pomocná definice

Fixture s výchozím rozsahem; žádá [`fake_api`](#symbol-4dddbf793842d90d). Sestaví [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (povolený host `testserver`, povolený původ `https://testserver`, potvrzená revize soukromí, IP allowlist `lan_vpn`, karta kopie záloh na NAS zapnutá) a v kontextu `TestClient` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s atrapou z `fake_api` a základní URL `https://testserver` vydá klienta (`yield`); po testu kontext zavře. Komentář (U14/F9, 18. 10. 2026): sdílený klient odpovídá produkci majitele včetně konfigurace z `deploy/redeploy.sh`. V conftestu ji žádá fixture `admin_client`. Žádný případ této dávky ji jménem nežádá.

<a id="symbol-293c18f8723d503c"></a>
#### `admin_client`

**ID:** `SYMBOL-293c18f8723d503c` · **Umístění:** `505–520` · **Zmrazený rozsah (historie):** `500–515` · **Role:** pomocná definice

Fixture s výchozím rozsahem; žádá [`client`](#symbol-41a57d51a5df9897). Načte `/login`, z HTML vytáhne hodnotu skrytého pole `login_csrf_token` (assert, že existuje), odešle formulář přihlášení syntetického správce s tímto tokenem, hlavičkou `Origin` `https://testserver` a bez následování přesměrování, ověří stav 303 a vrátí téhož, nyní přihlášeného klienta. Žádný případ této dávky ji jménem nežádá.

## Modul 2: `live_smoke.py`

**Zdroj:** `admin-dashboard/tests/live_smoke.py`

Skript ručního ověření produkce na vyžádání, ne testový modul: jméno neodpovídá výchozím vzorům sběru pytest (`test_*.py`, `*_test.py`) a `admin-dashboard/pyproject.toml` je nemění, takže ho pytest při běhu nad `tests` nesbírá. Docstring: jen čtecí produkční smoke s výstupem omezeným na status, stav a schéma. Skript se přihlásí k produkčnímu backendu runtime secrety a čte osm odpovědí; tato reference ho nespouštěla a adresa produkčního serveru ve zdroji se zde neopisuje. Případy ani fixture nemá; jménem žádnou fixture z `conftest.py` nežádá.

### Dohledatelné test cases

Modul nemá žádné test cases; níže jsou jen jeho vlastní definice.

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-live-smoke"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/live_smoke.py` · **Umístění:** `1–62` · **Role:** registrační kořen

Modul jako celek (registrační kořen identit souboru; spouští se jako skript). Importuje [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa), [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6), [`SecretUnavailable`](../dohled/konfigurace.md#symbol-a781b6816a3cdd8e) a [`read_runtime_secret`](../dohled/konfigurace.md#symbol-5b6c379d1c88e198). Konstanta `GETS` (šest trojic štítek, endpoint a okno: přehled, systém, modely, stav a shadow Modelu A s oknem `7d` a souhlasy) nemá vlastní identitu. Na ř. 56–57 při přímém spuštění zavolá [`main`](#symbol-303e67ee710287b7) a jeho návratový kód předá `SystemExit`. Řádky 60–62 jsou komentář „EOF buffer“.

<a id="symbol-f6e5dd87b4996ead"></a>
#### `report`

**ID:** `SYMBOL-f6e5dd87b4996ead` · **Umístění:** `19–20` · **Role:** pomocná definice

Vstupy štítek, status, stav (výchozí `-`) a schéma (výchozí `-`). Vytiskne jeden řádek ve tvaru štítek, `http=`, `state=` a `schema=` oddělené svislítkem; nic nevrací. Modul nemá žádné případy; podle výskytu jména ve zdroji ho používá helper [`main`](#symbol-303e67ee710287b7).

<a id="symbol-303e67ee710287b7"></a>
#### `main`

**ID:** `SYMBOL-303e67ee710287b7` · **Umístění:** `23–53` · **Role:** pomocná definice

Bez vstupů; vrací celé číslo. Přes [`read_runtime_secret`](../dohled/konfigurace.md#symbol-5b6c379d1c88e198) načte tři runtime secrety (servisní klíč, jméno a heslo správce); při [`SecretUnavailable`](../dohled/konfigurace.md#symbol-a781b6816a3cdd8e) vytiskne přes [`report`](#symbol-f6e5dd87b4996ead) řádek `secrets` se statusem `unavailable` a textem výjimky na místě stavu a vrátí 2. Sestaví [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) proti produkční adrese (zde neopsané) a přihlásí se přes [`login`](../dohled/api-klient.md#symbol-35d248c9eba5a4f7); při `ApiError` vytiskne řádek `login` s HTTP stavem (nebo `error`), kódem chyby a schématem `auth-login-v1` a vrátí 3. Po přihlášení vytiskne `login` se stavem `contract_ok`, projde šest čtení `GETS` přes [`get`](../dohled/api-klient.md#symbol-79cb7aff4bba0a98) a dvě čtení studie ([`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9), [`get_study_invites`](../dohled/api-klient.md#symbol-e5a8e5a659d2deb6)); pro jednotlivé obálky vytiskne status `200`, nebo `error` při `error_code`, stav a verzi schématu. Vrátí 0, když žádná obálka nemá `error_code`, jinak 4. `POST /audit-events` podle komentáře záměrně nevolá, aby smoke produkci neměnil. Modul nemá žádné případy; podle výskytu jména ve zdroji ho používá deklarace modulu na ř. 57.

## Modul 3: `test_alert_order_2026_09_02.py`

**Zdroj:** `admin-dashboard/tests/test_alert_order_2026_09_02.py`

Modul hlídá pořadí poplachů hlídače dohledu: nejdřív pacient, potom infrastruktura, nakonec zálohy. Tři případy čtou pořadí klíčů ve výsledku [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862), dva pořadí skutečně odeslaných zpráv v jednom cyklu [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) hlídače [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491). Zdroje skládá [`_sources`](#symbol-8ebfb1f28e94d413) tak, že je rozbitý pacient i několik infra komponent najednou. Množina `_INFRA` se bere z tabulky `ALERTS` bez tří záloh, ne z ručního seznamu. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní; cyklus hlídače spouštějí přes `asyncio.run`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-da40fd65e695918e"></a>
#### 1. Pacient stojí před všemi infra komponentami

**ID:** `SYMBOL-da40fd65e695918e` · **Funkce:** `94–110` · **Původní název:** `test_pacient_je_pred_vsemi_infra_komponentami`

**Příprava:** Zdroje z [`_sources`](#symbol-8ebfb1f28e94d413) s jedním kritickým pacientem (důvod `heartbeat_stale`) z [`_patient`](#symbol-6a1ad01742817204); ostatní zdroje mají rozbitý plánovač (`failed`), databázi, migrace a úložiště (`degraded`), Model A (`failed`, aktivní rollback), potrubí Dexcomu (`unknown`), serverový sběrač chyb (`dead`) a 0 párů z 200 pokusů; [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862); pořadí klíčů přes [`_positions`](#symbol-dadfce415f05027e).

**Požadovaný assert contract:** Ve výsledku je aspoň pět infra klíčů (z `_INFRA`) a klíč pacienta (`PATIENT_ALERT_PREFIX` a štítek) má menší pořadí než každý z nich.

**Meze:** Pořadí měří jen v návratové hodnotě `evaluate_sources`, ne na odeslaných zprávách (to dělají případy 4 a 5). Zálohy ve vstupu nejsou. Komentář: aspoň pět infra klíčů je pojistka proti testu, který by platil triviálně. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-d19d5b584110d33c"></a>
#### 2. Před infra stojí i pacient v pořádku

**ID:** `SYMBOL-d19d5b584110d33c` · **Funkce:** `113–129` · **Původní název:** `test_vsichni_pacienti_jsou_pred_infra_i_kdyz_jsou_v_poradku`

**Příprava:** Zdroje z [`_sources`](#symbol-8ebfb1f28e94d413) se třemi pacienty z [`_patient`](#symbol-6a1ad01742817204): kritický (`heartbeat_stale`), `ok` bez důvodů a `degraded` (`cgm_gap_last_night`); [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862); pořadí přes [`_positions`](#symbol-dadfce415f05027e).

**Požadovaný assert contract:** Klíčů s prefixem pacienta jsou přesně tři a největší pořadí pacienta je menší než nejmenší pořadí infra klíče.

**Meze:** Že pacient v pořádku je ve výsledku s hodnotou `False`, uvádí docstring; test hodnoty nečte. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-6a3b8e1110ec221d"></a>
#### 3. Bez pacientů se pořadí infra nemění

**ID:** `SYMBOL-6a3b8e1110ec221d` · **Funkce:** `132–137` · **Původní název:** `test_bez_pacientu_se_poradi_infra_nemeni`

**Příprava:** Zdroje z [`_sources`](#symbol-8ebfb1f28e94d413) s prázdným seznamem pacientů; [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862).

**Požadovaný assert contract:** První infra klíč výsledku je `backend` a žádný klíč nezačíná prefixem pacienta.

**Meze:** Další pořadí infra klíčů nekontroluje; komentář: `backend` je první infra komponenta jako dřív. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-13fe0bff3c847f86"></a>
#### 4. Zpráva o pacientovi odchází jako první

**ID:** `SYMBOL-13fe0bff3c847f86` · **Funkce:** `186–193` · **Původní název:** `test_webhook_o_pacientovi_odchazi_jako_prvni`

**Příprava:** Seznam `sent`; atrapa [`_Client`](#symbol-7ca8a0f8648fe48d) s jedním kritickým pacientem z [`_patient`](#symbol-6a1ad01742817204); hlídač z [`_watcher`](#symbol-2b5196623a3a747c) a jeden cyklus [`run_cycle`](../dohled/hlidac.md#symbol-795cc1e3fc4fbfbe) přes `asyncio.run`.

**Požadovaný assert contract:** První odeslaná komponenta je klíč pacienta a odeslaných infra komponent je aspoň pět.

**Meze:** Odesílač jen zapisuje komponentu do seznamu; skutečné HTTP volání ani časový limit kanálu (podle docstringu 4 s) se nezkouší. Čtečka záloh není zadaná. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-4ef48aa9eea49527"></a>
#### 5. Zálohy zůstávají úplně poslední

**ID:** `SYMBOL-4ef48aa9eea49527` · **Funkce:** `196–218` · **Původní název:** `test_zalohy_zustavaji_uplne_posledni`

**Příprava:** Jako případ 4, navíc vnořená čtečka záloh [`test_zalohy_zustavaji_uplne_posledni.backup_reader`](#symbol-c2b26cd67df0b139) (tři potvrzenky ve stavu `error`) předaná do [`_watcher`](#symbol-2b5196623a3a747c); pořadí odeslaných přes [`_positions`](#symbol-dadfce415f05027e).

**Požadovaný assert contract:** Odeslané jsou tři zálohy (`backup`, `backup_nas`, `server_backup`); pořadí pacienta je menší než nejmenší pořadí infra a největší pořadí infra je menší než nejmenší pořadí zálohy.

**Meze:** Pořadí uvnitř skupin nekontroluje. Čtečka vrací ruční slovník; skutečné potvrzenky ani [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) se nečtou. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alert-order-2026-09-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alert_order_2026_09_02.py` · **Umístění:** `1–223` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: do 2. 9. 2026 vkládala `evaluate_sources` pacientské poplachy jako poslední a `run_cycle` posílá webhooky v pořadí klíčů s časovým limitem 4 s na webhook a kanál při dvou kanálech, takže osm infra poplachů mohlo zprávu „tomuhle člověku nefungují alarmy“ odsunout o desítky sekund; zálohy jsou poslední už od 2. 9. a modul to zamyká také; nový mechanismus se nezakládá, testuje se jen pořadí klíčů. Importuje `asyncio`, `datetime` a `timezone`, z `app.alerting` `ALERTS`, [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862), [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) a `PATIENT_ALERT_PREFIX`. Množiny `_INFRA` (klíče `ALERTS` bez `backup`, `backup_nas` a `server_backup`) a `_BACKUPS` (tyto tři zálohy) na ř. 84–85 nemají vlastní identitu. Řádky 221–223 jsou komentář „EOF buffer“.

<a id="symbol-e36509a81aabd094"></a>
#### `_envelope`

**ID:** `SYMBOL-e36509a81aabd094` · **Umístění:** `35–36` · **Role:** pomocná definice

Vstupy `data` a `state` (výchozí `ok`). Vrátí slovník se stavem a daty (bez dat prázdný slovník). Podle výskytu jména ve zdroji ho žádný z 5 případů modulu nevolá přímo; používají ho helpery [`_Client`](#symbol-7ca8a0f8648fe48d), [`_sources`](#symbol-8ebfb1f28e94d413).

<a id="symbol-6a1ad01742817204"></a>
#### `_patient`

**ID:** `SYMBOL-6a1ad01742817204` · **Umístění:** `39–40` · **Role:** pomocná definice

Vstupy štítek, stav a důvody. Vrátí řádek pacienta se štítkem, stavem a důvody jako seznamem. Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 1, 2, 4, 5).

<a id="symbol-8ebfb1f28e94d413"></a>
#### `_sources`

**ID:** `SYMBOL-8ebfb1f28e94d413` · **Umístění:** `43–77` · **Role:** pomocná definice

Jménem vstupy `patients`, `scheduler` (výchozí `failed`) a `database` (výchozí `degraded`). Vrátí osm zdrojů hlídače přes [`_envelope`](#symbol-e36509a81aabd094): přehled s prázdným systémem; systém s databází a plánovačem podle vstupu a migracemi a úložištěm `degraded`; prázdné modely; ingest s Dexcomem v potrubí `unknown`; Model A `failed` s aktivním rollbackem; shadow s 200 pokusy, 200 způsobilými a 0 páry; chyby s mrtvým serverovým potrubím; pacienty `patient-ops-v1` se zadanými řádky a nejhorším stavem `critical`. Docstring: rozbité je najednou pacient i několik infra komponent, jinak by fronta nevznikla a test by nic neměřil. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 1, 2, 3); dále helper [`_Client`](#symbol-7ca8a0f8648fe48d).

<a id="symbol-dadfce415f05027e"></a>
#### `_positions`

**ID:** `SYMBOL-dadfce415f05027e` · **Umístění:** `88–89` · **Role:** pomocná definice

Vstup posloupnost klíčů. Vrátí slovník klíč → pořadí od 0 (při opakovaném klíči platí poslední výskyt). Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 1, 2, 5).

<a id="symbol-7ca8a0f8648fe48d"></a>
#### `_Client`

**ID:** `SYMBOL-7ca8a0f8648fe48d` · **Umístění:** `142–165` · **Role:** pomocná definice

Atrapa klienta backendu pro hlídač nad zdroji z [`_sources`](#symbol-8ebfb1f28e94d413). Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 4, 5).

<a id="symbol-f45c451efc64a309"></a>
#### `_Client.__init__` (metoda)

**ID:** `SYMBOL-f45c451efc64a309` · **Umístění:** `143–144` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-7ca8a0f8648fe48d)

Vstup seznam pacientů; uloží zdroje z [`_sources`](#symbol-8ebfb1f28e94d413) s těmito pacienty.

<a id="symbol-cab27a6a4ccdc397"></a>
#### `_Client.login` (metoda)

**ID:** `SYMBOL-cab27a6a4ccdc397` · **Umístění:** `146–147` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-7ca8a0f8648fe48d)

Vstupy jméno a heslo ignoruje a vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) s krátkými syntetickými tokeny.

<a id="symbol-b3ab9a8f06a04fab"></a>
#### `_Client.get` (metoda)

**ID:** `SYMBOL-b3ab9a8f06a04fab` · **Umístění:** `149–162` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-7ca8a0f8648fe48d)

Vstupy endpoint, token a jménem okno. Vrátí zdroj podle osmi endpointů: `/overview`, `/system`, `/models`, `/system/ingest-health`, `/model-a/status`, `/model-a/shadow`, `/errors/top` a `/accounts-consents` (prázdná obálka z [`_envelope`](#symbol-e36509a81aabd094); komentář: bez pole `sber_bez_souhlasu` poplach o souhlasech nevznikne a pořadí fronty se nemění). Neznámý endpoint skončí `KeyError`.

<a id="symbol-1a7ccb2c0a0711ac"></a>
#### `_Client.get_patient_ops` (metoda)

**ID:** `SYMBOL-1a7ccb2c0a0711ac` · **Umístění:** `164–165` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-7ca8a0f8648fe48d)

Vstup token ignoruje a vrátí zdroj pacientů.

<a id="symbol-2b5196623a3a747c"></a>
#### `_watcher`

**ID:** `SYMBOL-2b5196623a3a747c` · **Umístění:** `168–183` · **Role:** pomocná definice

Vstupy klient, seznam `sent` a jménem `backup_reader` (výchozí `None`). Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) s klientem, syntetickým jménem a heslem správce a adresou webhooku, adresou dohledu, intervalem 1 s, připomínkou po 3 h, vnořeným odesílačem [`_watcher.sender`](#symbol-e22775f734a93cc6), pevným časem z lambdy (2. 9. 2026 03:00 UTC) a zadanou čtečkou záloh. Podle výskytu jména ve zdroji ho používají 2 z 5 případů modulu (č. 4, 5).

<a id="symbol-e22775f734a93cc6"></a>
#### `_watcher.sender` (vnořená funkce)

**ID:** `SYMBOL-e22775f734a93cc6` · **Umístění:** `169–170` · **Role:** pomocná definice · **Vlastník:** [`_watcher`](#symbol-2b5196623a3a747c)

Asynchronní odesílač; vstupy URL a payload. Připíše komponentu z payloadu do seznamu `sent` vlastníka. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_watcher`) na ř. 180.

<a id="symbol-c2b26cd67df0b139"></a>
#### `test_zalohy_zustavaji_uplne_posledni.backup_reader` (vnořená funkce)

**ID:** `SYMBOL-c2b26cd67df0b139` · **Umístění:** `201–206` · **Role:** pomocná definice · **Vlastník:** [případ 3.5 `test_zalohy_zustavaji_uplne_posledni`](#symbol-4ef48aa9eea49527)

Bez vstupů; vrátí tři potvrzenky (`backup`, `backup_nas`, `server_backup`) ve stavu `error`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 208.

## Modul 4: `test_alerting.py`

**Zdroj:** `admin-dashboard/tests/test_alerting.py`

Základní modul hlídače poplachů dohledu [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491). Hlídá jednu politiku pro Python i prohlížeč, první kritický poplach jen jednou a zotavení, přesný tvar payloadu bez přihlašovacích údajů a metrik, poměrový detektor párování shadow s hysterezí, připomínky po 3 h, spolknutý výpadek Home Assistantu, chování aplikace bez webhooku a výchozí hodnotu připomínky z prostředí. Atrapu klienta [`WatchClient`](#symbol-10bd341e174d1f17), hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) používá i modul 7 (import). Příprava závisí na fixture [`fake_api`](#symbol-4dddbf793842d90d) z `admin-dashboard/tests/conftest.py`; ten soubor je modul 1 této stránky a fixture tam mají vlastní popis. Případy jsou synchronní; cyklus hlídače spouštějí přes `asyncio.run`, odesílače jsou vnořené asynchronní funkce. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-0fc5460eed1fd570"></a>
#### 1. Politika je jeden zdroj pro Python i prohlížeč

**ID:** `SYMBOL-0fc5460eed1fd570` · **Funkce:** `132–139` · **Původní název:** `test_policy_is_one_python_source_serialized_for_browser`

**Příprava:** Veřejná politika z [`browser_policy`](../dohled/pravidla.md#symbol-f19c62ae517434f6) a text souboru `app/static/dashboard.js` (cesta odvozená od umístění testu).

**Požadovaný assert contract:** Množina `criticalStates` z veřejné politiky se rovná `CRITICAL_STATES`; skript obsahuje `document.getElementById("dashboard-policy")` a neobsahuje ručně psanou množinu začínající `new Set(["error"`.

**Meze:** Skript čte jako text a nespouští ho. Jinak zapsanou ruční kopii politiky nehledá. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-a5bc609728b87cb3"></a>
#### 2. První kritický stav odejde jednou, trvající mlčí, zotavení odejde

**ID:** `SYMBOL-a5bc609728b87cb3` · **Funkce:** `142–159` · **Původní název:** `test_first_critical_sends_once_persistent_critical_is_silent_and_recovery_sends`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_first_critical_sends_once_persistent_critical_is_silent_and_recovery_sends.sender`](#symbol-5e4f4caf9989c193) zapisuje dvojici URL a payload; hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) (připomínka 3 h, bez vlastních hodin).

**Požadovaný assert contract:** Po dvou cyklech je odeslaná jediná zpráva s komponentou `scheduler` a závažností `critical`. Po přepnutí plánovače na `ok` a dalším cyklu jsou zprávy dvě a druhá má závažnost `recovery`.

**Meze:** Čas se neposouvá, takže připomínka nastat nemůže. URL zprávy test nečte. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-93cf1d7f4b8b7b6f"></a>
#### 3. Payload má jen povolená pole a žádné údaje ani metriky

**ID:** `SYMBOL-93cf1d7f4b8b7b6f` · **Funkce:** `162–179` · **Původní název:** `test_payload_is_strictly_allowlisted_and_contains_no_credentials_or_metrics`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_payload_is_strictly_allowlisted_and_contains_no_credentials_or_metrics.sender`](#symbol-afeb86050a3581cf); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3); jeden cyklus.

**Požadovaný assert contract:** Payload první zprávy má přesně pole `severity`, `component`, `message`, `url` a `at`; `url` je adresa dohledu z [`make_watcher`](#symbol-230d4dd109e452f3) doplněná o `/system`; `at` obsahuje posun `+02:00` nebo `+01:00`; serializovaný payload neobsahuje devět zakázaných řetězců: syntetický e-mail a heslo správce, oba tokeny, tajnou část adresy webhooku a názvy `attempt_count`, `paired_count`, `active_users` a `mae_mmol`.

**Meze:** Časové pásmo pozná jen podle posunu; které pásmo to je, test neříká. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-02284fcd0dfdcbe0"></a>
#### 4. Zastavené párování shadow: poměr, dva cykly a zotavení

**ID:** `SYMBOL-02284fcd0dfdcbe0` · **Funkce:** `182–210` · **Původní název:** `test_shadow_stall_je_pomer_a_chce_dva_cykly_a_zotavi_se`

**Příprava:** Výchozí [`WatchClient`](#symbol-10bd341e174d1f17) (200 pokusů, 200 způsobilých, 160 párů, poměr 0,80); vnořený odesílač [`test_shadow_stall_je_pomer_a_chce_dva_cykly_a_zotavi_se.sender`](#symbol-4db145a27254f009); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3).

**Požadovaný assert contract:** Při 0,80 nic. Po snížení párů na 20 (0,10) první cyklus mlčí a druhý pošle jedinou zprávu `shadow_pairing` se závažností `critical`. Po návratu na 160 párů je poslední zpráva `recovery`.

**Meze:** Prahy MIN a CLEAR čte hlídač z politiky; test je nejmenuje. Docstring popisuje dřívější detektor derivace kumulativních čítačů (do 26. 8. 2026), který podle něj blikal. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-a66f534ac4aafd41"></a>
#### 5. Hystereze shadow nebliká kolem prahu

**ID:** `SYMBOL-a66f534ac4aafd41` · **Funkce:** `213–229` · **Původní název:** `test_shadow_hystereze_nebliká_kolem_prahu`

**Příprava:** Výchozí [`WatchClient`](#symbol-10bd341e174d1f17) (200 pokusů, 200 způsobilých, 160 párů, poměr 0,80); vnořený odesílač [`test_shadow_hystereze_nebliká_kolem_prahu.sender`](#symbol-3f0e2897d1cfd8a7); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3).

**Požadovaný assert contract:** Šest cyklů s páry 90, 100, 85, 105, 92 a 88 z 200 (poměr 0,425 až 0,525) ze zdravého výchozího stavu nepošle nic.

**Meze:** Hodnoty MIN 0,35 a CLEAR 0,55 uvádí docstring; test je z politiky nečte. Komentář uvádí rozsah zaokrouhleně 0,42–0,53. Opačný směr hystereze zkouší případ 6. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-4f10c3e52a90a9de"></a>
#### 6. Šedou zónou se poplach neuhasí

**ID:** `SYMBOL-4f10c3e52a90a9de` · **Funkce:** `232–252` · **Původní název:** `test_shadow_sedou_zonou_se_poplach_neuhasi`

**Příprava:** Výchozí [`WatchClient`](#symbol-10bd341e174d1f17) (200 pokusů, 200 způsobilých, 160 párů, poměr 0,80); vnořený odesílač [`test_shadow_sedou_zonou_se_poplach_neuhasi.sender`](#symbol-a934da7cae49e0ff); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3).

**Požadovaný assert contract:** Páry 10 (0,05) a dva cykly: poslední zpráva `critical`. Páry 90 (0,45) a další cyklus: poslední zpráva dál `critical`. Páry 160 (0,80): poslední zpráva `recovery`.

**Meze:** V šedé zóně čte jen poslední zprávu; zda tam přibyla další zpráva, nekontroluje. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-8dbe93ee5240eed5"></a>
#### 7. Při malém vzorku shadow nerozhoduje

**ID:** `SYMBOL-8dbe93ee5240eed5` · **Funkce:** `255–271` · **Původní název:** `test_shadow_malo_dat_nerozhoduje`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s 5 způsobilými pokusy a 1 párem (poměr 0,20); vnořený odesílač [`test_shadow_malo_dat_nerozhoduje.sender`](#symbol-75fd1aa832d86403); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3); čtyři cykly.

**Požadovaný assert contract:** Neodešla žádná zpráva.

**Meze:** Komentář: nula párů by spustila samostatnou pojistku `PAIRED_WINDOW_CRITICAL_MAX` (aspoň jeden pár za 7 dní), proto 1 pár. Jaká velikost vzorku stačí, test neříká. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-3b189701385103f9"></a>
#### 8. Připomínka jednou za 3 h, zotavení vynuluje odpočet

**ID:** `SYMBOL-3b189701385103f9` · **Funkce:** `274–309` · **Původní název:** `test_reminder_fires_once_per_three_hour_window_and_recovery_resets_timer`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_reminder_fires_once_per_three_hour_window_and_recovery_resets_timer.sender`](#symbol-9c282af1d8cb2b97); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) s připomínkou 3 h a hodinami [`FakeClock`](#symbol-1bb07dc96ce99a5d) (start 23. 7. 2026 12:00 UTC).

**Požadovaný assert contract:** První cyklus: `critical`. Po 2 h 59 min nic nového. Po další 1 min dva cykly dají jedinou připomínku (`critical`, `reminder`) se zprávou obsahující `déle než 3 h`. Po dalších 3 h druhá připomínka. Po zotavení plánovače poslední zpráva `recovery`, po novém selhání `critical` a po dalších 2 h 59 min žádná připomínka; celé pořadí je `critical`, `reminder`, `reminder`, `recovery`, `critical`.

**Meze:** Hranici 3 h zkouší zdola (2 h 59 min) a přesně na ní (3 h 00 min). Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-f452bf902e270db8"></a>
#### 9. Nula hodin připomínky zachová původní ticho

**ID:** `SYMBOL-f452bf902e270db8` · **Funkce:** `312–324` · **Původní název:** `test_zero_reminder_hours_preserves_original_silent_behavior`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_zero_reminder_hours_preserves_original_silent_behavior.sender`](#symbol-fad77eb0049f4091); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) s připomínkou 0 h a hodinami [`FakeClock`](#symbol-1bb07dc96ce99a5d).

**Požadovaný assert contract:** Po cyklu, posunu o 7 dní a dalším cyklu je odeslaná jen jedna zpráva `critical`.

**Meze:** Zkouší jen tento posun. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-72432eec19e4b566"></a>
#### 10. Payload připomínky má stejná povolená pole

**ID:** `SYMBOL-72432eec19e4b566` · **Funkce:** `327–347` · **Původní název:** `test_reminder_payload_keeps_same_safe_allowlist`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_reminder_payload_keeps_same_safe_allowlist.sender`](#symbol-0b7812504279e783); hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) s připomínkou 3 h a hodinami [`FakeClock`](#symbol-1bb07dc96ce99a5d); cyklus, posun o 3 h a další cyklus.

**Požadovaný assert contract:** Poslední zpráva má závažnost `reminder` a přesně pole `severity`, `component`, `message`, `url` a `at`; serializovaná neobsahuje sedm zakázaných řetězců: syntetické údaje správce, oba tokeny, tajnou část adresy webhooku, `paired_count` a `attempt_count`.

**Meze:** Hodnoty polí kromě závažnosti nekontroluje. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-6cc1255d4170bfb6"></a>
#### 11. Nedostupný Home Assistant se spolkne a další cykly běží

**ID:** `SYMBOL-6cc1255d4170bfb6` · **Funkce:** `350–366` · **Původní název:** `test_unavailable_ha_is_swallowed_and_does_not_break_future_cycles`

**Příprava:** Fixture `caplog` (zachytává záznamy od úrovně WARNING z loggeru `glucobite.admin_dashboard.alerting`); [`WatchClient`](#symbol-10bd341e174d1f17) s plánovačem `failed`; vnořený odesílač [`test_unavailable_ha_is_swallowed_and_does_not_break_future_cycles.unavailable`](#symbol-fa1ce3b61f57b43a) vyvolá `OSError`; hlídač z [`make_watcher`](#symbol-230d4dd109e452f3); dva cykly.

**Požadovaný assert contract:** Zprávy zachycených záznamů jsou přesně dvakrát `alert_watcher.webhook_failed component=scheduler`.

**Meze:** Komentář (úprava 25. 9. 2026 podle SECOPS04): nedoručený poplach se nepočítá jako odeslaný, další cyklus ho zkusí znovu a pokus je nejvýš jeden za cyklus. Že výjimka nevyletí, plyne z doběhnutí `asyncio.run`. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-42b8091a58fdd291"></a>
#### 12. Vypnutý alerting nespustí úlohu na pozadí

**ID:** `SYMBOL-42b8091a58fdd291` · **Funkce:** `369–380` · **Původní název:** `test_disabled_alerting_starts_no_background_task`

**Příprava:** Fixture [`fake_api`](#symbol-4dddbf793842d90d); [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (host `testserver`, původ `https://testserver`, alerting vypnutý); [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s atrapou v `TestClient` (import uvnitř případu).

**Požadovaný assert contract:** Stav aplikace `alert_watcher_started` je `False`.

**Meze:** Žádný požadavek se neposílá; kontroluje jen příznak po startu. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-55ccf57573952bf7"></a>
#### 13. Zapnutý alerting bez secretu webhooku selže bezpečně

**ID:** `SYMBOL-55ccf57573952bf7` · **Funkce:** `383–400` · **Původní název:** `test_enabled_alerting_without_webhook_secret_fails_safe`

**Příprava:** Fixture [`fake_api`](#symbol-4dddbf793842d90d) a `monkeypatch`; `app.main.read_runtime_secret` nahrazený vnořenou funkcí [`test_enabled_alerting_without_webhook_secret_fails_safe.missing_secret`](#symbol-63aeaaa50a6fa6e1), která vyvolá [`SecretUnavailable`](../dohled/konfigurace.md#symbol-a781b6816a3cdd8e); nastavení s hostem `testserver` a zapnutým alertingem; [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) v `TestClient`.

**Požadovaný assert contract:** Příznak `alert_watcher_started` je `False` a `GET /health` vrátí 200.

**Meze:** Obsah odpovědi `/health` test nečte. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-2d0b1bb9f8769739"></a>
#### 14. Proměnná připomínky: výchozí 3 h, prázdná nebo 0 vypne

**ID:** `SYMBOL-2d0b1bb9f8769739` · **Funkce:** `403–414` · **Původní název:** `test_reminder_env_defaults_to_three_and_empty_or_zero_disables`

**Příprava:** Fixture `monkeypatch`; proměnná prostředí `ALERTING_REMINDER_HOURS` odebraná, potom prázdná a potom `0`; [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) bez argumentů; text skriptu `deploy/redeploy.sh`.

**Požadovaný assert contract:** Bez proměnné je `alerting_reminder_hours` 3, s prázdnou hodnotou i s `0` je 0. Skript obsahuje výchozí přiřazení `ALERTING_REMINDER_HOURS="${ALERTING_REMINDER_HOURS-3}"` a předání `--env "ALERTING_REMINDER_HOURS=${ALERTING_REMINDER_HOURS}"`.

**Meze:** Skript čte jako text a nespouští ho. Jiné než tři zkoušené hodnoty nezkouší. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-f2540cd87000af9f"></a>
#### 15. Vyhodnocení rozliší kritické komponenty bez hodnot

**ID:** `SYMBOL-f2540cd87000af9f` · **Funkce:** `417–438` · **Původní název:** `test_evaluator_distinguishes_critical_components_without_exposing_values`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad ručními zdroji z [`envelope`](#symbol-a3bbf4b829cbaeef): přehled s databází `down`, systém s migracemi `failed` a plánovačem `running`, prázdné modely, Model A `rolled_back` s rollbackem `rollback`, shadow se 4 pokusy, 4 způsobilými a 0 páry a ingest s potrubím `unknown`.

**Požadovaný assert contract:** Výsledek je přesně osm klíčů: `backend` `False`, `database` `True`, `migrations` `True`, `scheduler` `False`, `model_a_runtime` `True`, `model_a_rollback` `True`, `shadow_pairing` `True` a `ingest_pipeline` `True`; klíče jsou podmnožinou `ALERTS`.

**Meze:** Výsledek nese jen pravdivostní hodnoty, zdrojová čísla v něm nejsou. Zdroj chyb a pacientů ve vstupu chybí. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alerting"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alerting.py` · **Umístění:** `1–443` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Bez docstringu. Importuje `asyncio`, `datetime`, `timedelta` a `timezone`, `json`, `logging`, z `app.alerting` `ALERTS`, [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) a [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862), [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346), [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5), `CRITICAL_STATES` a [`browser_policy`](../dohled/pravidla.md#symbol-f19c62ae517434f6). Řádky 441–443 jsou komentář „EOF buffer“.

<a id="symbol-a3bbf4b829cbaeef"></a>
#### `envelope`

**ID:** `SYMBOL-a3bbf4b829cbaeef` · **Umístění:** `13–17` · **Role:** pomocná definice

Vstupy `data`, `state` (výchozí `ok`) a `error_code`. Vrátí stav a data (bez dat prázdný slovník); se zadaným kódem chyby přidá i pole `error_code`. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 15); dále helpery [`WatchClient`](#symbol-10bd341e174d1f17), [`errors_envelope`](#symbol-61784aa6669d3700). Z dalších modulů této stránky ho podle výskytu jména po importu používá modul 7.

<a id="symbol-61784aa6669d3700"></a>
#### `errors_envelope`

**ID:** `SYMBOL-61784aa6669d3700` · **Umístění:** `20–44` · **Role:** pomocná definice

Vstup slovník typ chyby → počet událostí a jménem `pipeline_state` (výchozí `alive`) a `state` (výchozí `ok`). Vrátí přes [`envelope`](#symbol-a3bbf4b829cbaeef) odpověď `/errors/top` ve tvaru po migraci 0068 (docstring: dva kanály): okno 7 dní, součet událostí, počet řezů, prázdný horní řez `kind`, mobilní kanál `not_instrumented` s nulami a serverový kanál `ok` se zadaným stavem potrubí a řezy (na typ jeden řádek se zadaným počtem událostí, naposledy 23. 7. 2026 10:00 UTC). Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používá ho helper [`WatchClient`](#symbol-10bd341e174d1f17). Z dalších modulů této stránky ho podle výskytu jména po importu používá modul 7.

<a id="symbol-10bd341e174d1f17"></a>
#### `WatchClient`

**ID:** `SYMBOL-10bd341e174d1f17` · **Umístění:** `47–104` · **Role:** pomocná definice

Atrapa klienta backendu pro hlídač s měnitelnými poli (plánovač, počty shadow, chyby, pacienti). Podle výskytu jména ve zdroji ho používá 10 z 15 případů modulu (č. 2, 3, 4, 5, 6, 7, 8, 9, 10, 11). Z dalších modulů této stránky ho podle výskytu jména po importu používá modul 7.

<a id="symbol-d7b8c95ce02d5542"></a>
#### `WatchClient.__init__` (metoda)

**ID:** `SYMBOL-d7b8c95ce02d5542` · **Umístění:** `48–64` · **Role:** pomocná definice · **Vlastník:** [`WatchClient`](#symbol-10bd341e174d1f17)

Jménem vstupy `scheduler` (výchozí `ok`) a `errors`. Uloží stav plánovače, 200 pokusů, 200 způsobilých a 160 párů (komentář: od 26. 8. 2026 detektor měří poměr párů ze způsobilých pokusů), prázdný záznam volání, chyby (bez vstupu z [`errors_envelope`](#symbol-61784aa6669d3700): živé potrubí bez chyb) a prázdný seznam pacientů `patient-ops-v1` přes [`envelope`](#symbol-a3bbf4b829cbaeef).

<a id="symbol-afde4fdb2dd6b7df"></a>
#### `WatchClient.login` (metoda)

**ID:** `SYMBOL-afde4fdb2dd6b7df` · **Umístění:** `66–69` · **Role:** pomocná definice · **Vlastník:** [`WatchClient`](#symbol-10bd341e174d1f17)

Ověří assertem syntetické jméno a heslo správce a vrátí [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) se syntetickými tokeny.

<a id="symbol-814b67a06d85a16d"></a>
#### `WatchClient.get` (metoda)

**ID:** `SYMBOL-814b67a06d85a16d` · **Umístění:** `71–99` · **Role:** pomocná definice · **Vlastník:** [`WatchClient`](#symbol-10bd341e174d1f17)

Vstupy endpoint, token a jménem okno. Ověří syntetický token, připíše dvojici endpoint a okno do `calls` a vrátí odpověď z osmi endpointů přes [`envelope`](#symbol-a3bbf4b829cbaeef): přehled s databází `ok`; systém s databází a migracemi `ok` a plánovačem z pole; prázdné modely; ingest s Dexcomem v potrubí `ok`; Model A aktivní bez rollbacku; shadow s aktuálními počty pokusů, způsobilých a párů; chyby z pole `errors`; prázdné souhlasy (komentář: bez pole `sber_bez_souhlasu` poplach o souhlasech nevznikne). Neznámý endpoint skončí `KeyError`.

<a id="symbol-543436a537a74dce"></a>
#### `WatchClient.get_patient_ops` (metoda)

**ID:** `SYMBOL-543436a537a74dce` · **Umístění:** `101–104` · **Role:** pomocná definice · **Vlastník:** [`WatchClient`](#symbol-10bd341e174d1f17)

Ověří syntetický token, připíše `/patients/ops` a vrátí pole `patients`.

<a id="symbol-1bb07dc96ce99a5d"></a>
#### `FakeClock`

**ID:** `SYMBOL-1bb07dc96ce99a5d` · **Umístění:** `107–115` · **Role:** pomocná definice

Řízené hodiny pro hlídač. Podle výskytu jména ve zdroji ho používají 3 z 15 případů modulu (č. 8, 9, 10). Z dalších modulů této stránky ho podle výskytu jména po importu používá modul 7.

<a id="symbol-644f6c550b9964b4"></a>
#### `FakeClock.__init__` (metoda)

**ID:** `SYMBOL-644f6c550b9964b4` · **Umístění:** `108–109` · **Role:** pomocná definice · **Vlastník:** [`FakeClock`](#symbol-1bb07dc96ce99a5d)

Nastaví čas 23. 7. 2026 12:00 UTC.

<a id="symbol-0cc3757420d3374a"></a>
#### `FakeClock.__call__` (metoda)

**ID:** `SYMBOL-0cc3757420d3374a` · **Umístění:** `111–112` · **Role:** pomocná definice · **Vlastník:** [`FakeClock`](#symbol-1bb07dc96ce99a5d)

Vrátí nastavený čas.

<a id="symbol-f282cd3f85f84c1f"></a>
#### `FakeClock.advance` (metoda)

**ID:** `SYMBOL-f282cd3f85f84c1f` · **Umístění:** `114–115` · **Role:** pomocná definice · **Vlastník:** [`FakeClock`](#symbol-1bb07dc96ce99a5d)

Jménem argumenty `timedelta` (dny, hodiny, minuty); posune čas dopředu.

<a id="symbol-230d4dd109e452f3"></a>
#### `make_watcher`

**ID:** `SYMBOL-230d4dd109e452f3` · **Umístění:** `118–129` · **Role:** pomocná definice

Vstupy klient a odesílač, jménem `reminder_hours` (výchozí 3 h) a `now` (výchozí `None`). Vrátí [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) se syntetickým jménem a heslem správce, adresou webhooku s tajnou částí, adresou dohledu, intervalem 1 s, zadanou připomínkou a hodinami. Podle výskytu jména ve zdroji ho používá 10 z 15 případů modulu (č. 2, 3, 4, 5, 6, 7, 8, 9, 10, 11). Z dalších modulů této stránky ho podle výskytu jména po importu používá modul 7.

<a id="symbol-5e4f4caf9989c193"></a>
#### `test_first_critical_sends_once_persistent_critical_is_silent_and_recovery_sends.sender` (vnořená funkce)

**ID:** `SYMBOL-5e4f4caf9989c193` · **Umístění:** `146–147` · **Role:** pomocná definice · **Vlastník:** [případ 4.2 `test_first_critical_sends_once_persistent_critical_is_silent_and_recovery_sends`](#symbol-a5bc609728b87cb3)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše dvojici URL a payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 149.

<a id="symbol-afeb86050a3581cf"></a>
#### `test_payload_is_strictly_allowlisted_and_contains_no_credentials_or_metrics.sender` (vnořená funkce)

**ID:** `SYMBOL-afeb86050a3581cf` · **Umístění:** `166–167` · **Role:** pomocná definice · **Vlastník:** [případ 4.3 `test_payload_is_strictly_allowlisted_and_contains_no_credentials_or_metrics`](#symbol-93cf1d7f4b8b7b6f)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 169.

<a id="symbol-4db145a27254f009"></a>
#### `test_shadow_stall_je_pomer_a_chce_dva_cykly_a_zotavi_se.sender` (vnořená funkce)

**ID:** `SYMBOL-4db145a27254f009` · **Umístění:** `193–194` · **Role:** pomocná definice · **Vlastník:** [případ 4.4 `test_shadow_stall_je_pomer_a_chce_dva_cykly_a_zotavi_se`](#symbol-02284fcd0dfdcbe0)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 196.

<a id="symbol-3f0e2897d1cfd8a7"></a>
#### `test_shadow_hystereze_nebliká_kolem_prahu.sender` (vnořená funkce)

**ID:** `SYMBOL-3f0e2897d1cfd8a7` · **Umístění:** `221–222` · **Role:** pomocná definice · **Vlastník:** [případ 4.5 `test_shadow_hystereze_nebliká_kolem_prahu`](#symbol-a66f534ac4aafd41)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 224.

<a id="symbol-a934da7cae49e0ff"></a>
#### `test_shadow_sedou_zonou_se_poplach_neuhasi.sender` (vnořená funkce)

**ID:** `SYMBOL-a934da7cae49e0ff` · **Umístění:** `237–238` · **Role:** pomocná definice · **Vlastník:** [případ 4.6 `test_shadow_sedou_zonou_se_poplach_neuhasi`](#symbol-4f10c3e52a90a9de)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 240.

<a id="symbol-75fd1aa832d86403"></a>
#### `test_shadow_malo_dat_nerozhoduje.sender` (vnořená funkce)

**ID:** `SYMBOL-75fd1aa832d86403` · **Umístění:** `265–266` · **Role:** pomocná definice · **Vlastník:** [případ 4.7 `test_shadow_malo_dat_nerozhoduje`](#symbol-8dbe93ee5240eed5)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 268.

<a id="symbol-9c282af1d8cb2b97"></a>
#### `test_reminder_fires_once_per_three_hour_window_and_recovery_resets_timer.sender` (vnořená funkce)

**ID:** `SYMBOL-9c282af1d8cb2b97` · **Umístění:** `279–280` · **Role:** pomocná definice · **Vlastník:** [případ 4.8 `test_reminder_fires_once_per_three_hour_window_and_recovery_resets_timer`](#symbol-3b189701385103f9)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 8) na ř. 282.

<a id="symbol-fad77eb0049f4091"></a>
#### `test_zero_reminder_hours_preserves_original_silent_behavior.sender` (vnořená funkce)

**ID:** `SYMBOL-fad77eb0049f4091` · **Umístění:** `317–318` · **Role:** pomocná definice · **Vlastník:** [případ 4.9 `test_zero_reminder_hours_preserves_original_silent_behavior`](#symbol-f452bf902e270db8)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 320.

<a id="symbol-0b7812504279e783"></a>
#### `test_reminder_payload_keeps_same_safe_allowlist.sender` (vnořená funkce)

**ID:** `SYMBOL-0b7812504279e783` · **Umístění:** `332–333` · **Role:** pomocná definice · **Vlastník:** [případ 4.10 `test_reminder_payload_keeps_same_safe_allowlist`](#symbol-72432eec19e4b566)

Asynchronní odesílač; vstupy URL a payload. Do seznamu `sent` případu připíše payload. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 335.

<a id="symbol-fa1ce3b61f57b43a"></a>
#### `test_unavailable_ha_is_swallowed_and_does_not_break_future_cycles.unavailable` (vnořená funkce)

**ID:** `SYMBOL-fa1ce3b61f57b43a` · **Umístění:** `353–354` · **Role:** pomocná definice · **Vlastník:** [případ 4.11 `test_unavailable_ha_is_swallowed_and_does_not_break_future_cycles`](#symbol-6cc1255d4170bfb6)

Asynchronní odesílač; vstupy ignoruje a vždy vyvolá `OSError` se syntetickým výpadkem Home Assistantu. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 11) na ř. 356.

<a id="symbol-63aeaaa50a6fa6e1"></a>
#### `test_enabled_alerting_without_webhook_secret_fails_safe.missing_secret` (vnořená funkce)

**ID:** `SYMBOL-63aeaaa50a6fa6e1` · **Umístění:** `387–388` · **Role:** pomocná definice · **Vlastník:** [případ 4.13 `test_enabled_alerting_without_webhook_secret_fails_safe`](#symbol-55ccf57573952bf7)

Vstup jméno secretu; vždy vyvolá [`SecretUnavailable`](../dohled/konfigurace.md#symbol-a781b6816a3cdd8e) s kódem `secret_unavailable`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 13) na ř. 390.

## Modul 5: `test_alerting_backup_2026_08_26.py`

**Zdroj:** `admin-dashboard/tests/test_alerting_backup_2026_08_26.py`

Modul hlídá poplach o denní záloze v [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862): vstupem je blok `backup` v systému přehledu (podle docstringu ho backend čte z `backup_status.json` v `/api/health/ops` a spočítá stáří) a poplach vzniká ze stáří poslední úspěšné zálohy, ne z příznaku selhání. Neznámý nebo chybějící stav nebudí. Poslední případ čte text definice poplachu v tabulce `ALERTS`. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-43917f6c6fc08b15"></a>
#### 1. Čerstvá záloha nebudí

**ID:** `SYMBOL-43917f6c6fc08b15` · **Funkce:** `35–37` · **Původní název:** `test_cerstva_zaloha_nebudi`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `ok` `True`, stáří 8,0 h a status `ok`.

**Požadovaný assert contract:** Hodnota `backup` ve výsledku je `False`.

**Meze:** Klíč čte přes `get`; kdyby ve výsledku chyběl, případ by selhal (`None` není `False`). Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-bbf8b3e77f597e43"></a>
#### 2. Stará záloha je poplach

**ID:** `SYMBOL-bbf8b3e77f597e43` · **Funkce:** `40–44` · **Původní název:** `test_stara_zaloha_poplach`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `ok` `False`, stáří 40,0 h a status `stale`.

**Požadovaný assert contract:** `backup` je `True`.

**Meze:** Mez stáří (v hodinách) test nezná; zkouší jen tento vstup. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-efee2ea867d3928f"></a>
#### 3. Záloha, která nikdy neběžela, je poplach

**ID:** `SYMBOL-efee2ea867d3928f` · **Funkce:** `47–56` · **Původní název:** `test_nikdy_nebezela_poplach`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `ok` `False`, stáří `None` a status `never_ran`.

**Požadovaný assert contract:** `backup` je `True`.

**Meze:** Docstring: přesně stav z 6. 8. 2026, kdy skript nikdy nestartoval. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-ac346d32dd754c92"></a>
#### 4. Prázdná záloha je také poplach

**ID:** `SYMBOL-ac346d32dd754c92` · **Funkce:** `59–72` · **Původní název:** `test_prazdna_zaloha_je_taky_poplach`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `ok` `False`, stáří 1,0 h, status `empty_artifact` a 0 B databáze i nahraných souborů.

**Požadovaný assert contract:** `backup` je `True`.

**Meze:** Vstup má zároveň `ok` `False`; zda by poplach vznikl z nulové velikosti i při `ok` `True`, test nezkouší. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-292d913f24e034c3"></a>
#### 5. Neznámý stav nebudí

**ID:** `SYMBOL-292d913f24e034c3` · **Funkce:** `75–82` · **Původní název:** `test_neznamy_stav_NEbudi`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `ok` `None` a status `check_failed`.

**Požadovaný assert contract:** Klíč `backup` ve výsledku není.

**Meze:** Docstring: `ok: None` znamená starý backend nebo nezjistitelný stav a budit kvůli němu by učilo poplachy ignorovat. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-b023944a77de9afe"></a>
#### 6. Úplně chybějící pole nebudí

**ID:** `SYMBOL-b023944a77de9afe` · **Funkce:** `85–87` · **Původní název:** `test_uplne_chybejici_pole_NEbudi`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-2a23c0c567995ccd) s blokem `None`.

**Požadovaný assert contract:** Klíč `backup` ve výsledku není.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-e3ff9e4caa898427"></a>
#### 7. Zpráva hlídá chybějící důkaz, ne selhání

**ID:** `SYMBOL-e3ff9e4caa898427` · **Funkce:** `90–112` · **Původní název:** `test_hlaska_nehlida_selhani_ale_NEPRITOMNOST_DUKAZU`

**Příprava:** Definice `ALERTS["backup"]` ([`AlertDefinition`](../dohled/hlidac.md#symbol-2f3ec51dbb2bd3bb)) a konstanta `BACKUP_LOG_PATH`.

**Požadovaný assert contract:** Zpráva neobsahuje `NEPROBĚHLA` a obsahuje `NEVÍME`, `ZÁLOHA`, `HNED` a cestu `BACKUP_LOG_PATH`; text připomínky obsahuje zástupce `{hours}`; cesta definice je `/system`.

**Meze:** Kontroluje přítomnost slov, ne celé znění. Docstring: test byl 10. 9. 2026 přejmenován a přepsán, protože skript zálohy píše potvrzenku fail-open, takže dohled ví jen, že nemá důkaz. Vazba: bez CALC karty (případ kontroluje text definice poplachu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alerting-backup-2026-08-26"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alerting_backup_2026_08_26.py` · **Umístění:** `1–112` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: poplach o denní záloze (poslední dluh OPS vlny 0). 6. 8. 2026 se zjistilo, že zálohy 22 dní (15. 7. až 6. 8.) tiše neběžely, protože `scripts/backup.sh` neměl v gitu právo spuštění; hlídá se proto stáří poslední úspěšné zálohy. Řetěz podle docstringu: skript zapíše `backup_status.json`, backend ho čte v `/api/health/ops` a spočítá stáří, detektor z toho udělá poplach do Home Assistantu. Od 10. 9. 2026 zpráva podle docstringu nezní „ZÁLOHA NEPROBĚHLA“, ale „NEVÍME, jestli denní ZÁLOHA proběhla“. Importuje `ALERTS`, [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) a `BACKUP_LOG_PATH`.

<a id="symbol-2a23c0c567995ccd"></a>
#### `_sources`

**ID:** `SYMBOL-2a23c0c567995ccd` · **Umístění:** `28–32` · **Role:** pomocná definice

Vstup blok zálohy (libovolná hodnota). Vrátí dva zdroje hlídače: přehled ve stavu `ok` se systémem obsahujícím jen tento blok `backup` a prázdný systém ve stavu `ok`. Podle výskytu jména ve zdroji ho používá 6 ze 7 případů modulu (č. 1, 2, 3, 4, 5, 6).

## Modul 6: `test_alerting_channels_2026_09_01.py`

**Zdroj:** `admin-dashboard/tests/test_alerting_channels_2026_09_01.py`

Modul hlídá, že stránka `/system` ukazuje, zda běžící kontejner vidí volitelné kanály hlídače (sekundární webhook a deadman ping), a že bez hlídače hlásí `misconfigured`. Poslední případ kontroluje vlastnosti kanálů na skutečném [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491). Aplikaci sestavuje [`_client_with_watcher`](#symbol-754fee30cfcb9340) s atrapou [`FakeApiClient`](#symbol-dc57131b715162fe) importovanou z `tests.conftest` (modul 1) a přihlašuje vlastní [`_login`](#symbol-9db1570a9476018d); fixture `admin_client` se nepoužívá. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-e3c11c2d6d1d3cb0"></a>
#### 1. Bez adres kanálů stránka řekne, že je kontejner nevidí

**ID:** `SYMBOL-e3c11c2d6d1d3cb0` · **Funkce:** `78–86` · **Původní název:** `test_system_page_shows_channels_not_visible_to_container_when_absent`

**Příprava:** Klient z [`_client_with_watcher`](#symbol-754fee30cfcb9340) s hlídačem [`_StubWatcher`](#symbol-338f21c30806a521) bez adres, přihlášení přes [`_login`](#symbol-9db1570a9476018d) a `GET /system`.

**Požadovaný assert contract:** Stav 200; stránka obsahuje větu `nevidí to tenhle kontejner` a třídu `state-not_configured` přesně čtyřikrát (komentář: na jeden řádek se třída vykreslí dvakrát, v obálce a v odznaku).

**Meze:** Výskyty počítá v celé stránce; že jde o dva řádky kanálů, z komentáře plyne jen nepřímo. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-e4ebad0767bcf27f"></a>
#### 2. S adresami kanálů stránka řekne, že je kontejner vidí

**ID:** `SYMBOL-e4ebad0767bcf27f` · **Funkce:** `89–99` · **Původní název:** `test_system_page_shows_channels_visible_when_watcher_has_them`

**Příprava:** Klient z [`_client_with_watcher`](#symbol-754fee30cfcb9340) s hlídačem [`_StubWatcher`](#symbol-338f21c30806a521) se syntetickou sekundární adresou a adresou deadman pingu, přihlášení přes [`_login`](#symbol-9db1570a9476018d) a `GET /system`.

**Požadovaný assert contract:** Stav 200; stránka obsahuje `vidí to tenhle kontejner`, třídu `state-configured` přesně čtyřikrát a `state-not_configured` ani jednou.

**Meze:** Hledaný text `vidí to tenhle kontejner` je i částí věty `nevidí to tenhle kontejner`, kterou podle komentáře obsahuje nápověda; sám tedy stav neprokazuje, rozhoduje počet tříd. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-33d30e9f114b0b52"></a>
#### 3. Bez hlídače stránka ukáže, že notifikace nefungují

**ID:** `SYMBOL-33d30e9f114b0b52` · **Funkce:** `102–109` · **Původní název:** `test_system_page_shows_main_alerting_status_when_watcher_missing`

**Příprava:** Klient z [`_client_with_watcher`](#symbol-754fee30cfcb9340) s hlídačem `None`, přihlášení přes [`_login`](#symbol-9db1570a9476018d) a `GET /system`.

**Požadovaný assert contract:** Stav 200; stránka obsahuje třídu `state-misconfigured` a slovo `NEFUNGUJE`.

**Meze:** Kde na stránce text je, nekontroluje. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-6f747c87545a8b52"></a>
#### 4. Vlastnosti kanálů odpovídají argumentům konstruktoru

**ID:** `SYMBOL-6f747c87545a8b52` · **Funkce:** `112–139` · **Původní název:** `test_alerting_channel_properties_reflect_constructor_args`

**Příprava:** Vnořená prázdná třída [`test_alerting_channel_properties_reflect_constructor_args._FakeApiClient`](#symbol-2c1b3274f2ef8381) jako klient; dva skutečné [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) (import uvnitř případu) s jednopísmenným syntetickým jménem a heslem, syntetickou adresou webhooku a adresou dohledu; druhý navíc se syntetickou sekundární adresou a adresou deadman pingu.

**Požadovaný assert contract:** U prvního jsou [`has_secondary_channel`](../dohled/hlidac.md#symbol-5c2bbdfee0b2bb9d) i [`has_deadman_ping`](../dohled/hlidac.md#symbol-3944c149ac05529f) `False`, u druhého obě `True`.

**Meze:** Hlídač se nespouští; kontroluje jen vlastnosti po konstrukci. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alerting-channels-2026-09-01"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alerting_channels_2026_09_01.py` · **Umístění:** `1–144` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (nález 1. 9. 2026): `deploy/redeploy.sh` mountoval jen `ha-webhook-url` a trojici přihlašovacích secretů; `alert-webhook-secondary-url` a `alert-deadman-ping-url` se do kontejneru nedostaly a `_optional_secret` chybějící soubor tiše polkne. Oprava má dvě části: podmíněný mount ve skriptu (statickou kontrolu má podle docstringu `test_redeploy_mounts_all_secrets_2026_09_01.py`) a viditelnost kanálů na `/system`; tento modul pokrývá druhou. Importuje `asyncio`, `re`, [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5), `TestClient` a z `tests.conftest` třídu [`FakeApiClient`](#symbol-dc57131b715162fe). Řádky 142–144 jsou komentář „EOF buffer“.

<a id="symbol-338f21c30806a521"></a>
#### `_StubWatcher`

**ID:** `SYMBOL-338f21c30806a521` · **Umístění:** `31–47` · **Role:** pomocná definice

Minimální náhrada `HAAlertWatcher` jen pro viditelnost kanálů (docstring). Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 1, 2).

<a id="symbol-404b2fc60d6956c8"></a>
#### `_StubWatcher.__init__` (metoda)

**ID:** `SYMBOL-404b2fc60d6956c8` · **Umístění:** `34–36` · **Role:** pomocná definice · **Vlastník:** [`_StubWatcher`](#symbol-338f21c30806a521)

Jménem vstupy `secondary` a `deadman` (výchozí `None`); uloží je do polí `_secondary_webhook_url` a `_deadman_ping_url`.

<a id="symbol-855a948add824e3d"></a>
#### `_StubWatcher.has_secondary_channel` (metoda)

**ID:** `SYMBOL-855a948add824e3d` · **Umístění:** `39–40` · **Role:** pomocná definice · **Vlastník:** [`_StubWatcher`](#symbol-338f21c30806a521)

Vlastnost (`@property`): `True`, když sekundární adresa není `None`.

<a id="symbol-134ad8d7ab77e138"></a>
#### `_StubWatcher.has_deadman_ping` (metoda)

**ID:** `SYMBOL-134ad8d7ab77e138` · **Umístění:** `43–44` · **Role:** pomocná definice · **Vlastník:** [`_StubWatcher`](#symbol-338f21c30806a521)

Vlastnost (`@property`): `True`, když adresa deadman pingu není `None`.

<a id="symbol-dfa1b2e45181b090"></a>
#### `_StubWatcher.run` (metoda)

**ID:** `SYMBOL-dfa1b2e45181b090` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_StubWatcher`](#symbol-338f21c30806a521)

Asynchronní; čeká na nově vytvořený `asyncio.Event`, který nikdo nenastaví, takže běží do zrušení (komentář: jen drží task naživu; vyřazeno z měření pokrytí).

<a id="symbol-754fee30cfcb9340"></a>
#### `_client_with_watcher`

**ID:** `SYMBOL-754fee30cfcb9340` · **Umístění:** `50–57` · **Role:** pomocná definice

Vstup hlídač nebo `None`. Vrátí `TestClient` se základní URL `https://testserver` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s novou atrapou [`FakeApiClient`](#symbol-dc57131b715162fe), nastavením s hostem `testserver` a původem `https://testserver` a zadaným hlídačem. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 3).

<a id="symbol-9db1570a9476018d"></a>
#### `_login`

**ID:** `SYMBOL-9db1570a9476018d` · **Umístění:** `60–75` · **Role:** pomocná definice

Vstup `TestClient`. Načte `/login`, vytáhne hodnotu skrytého pole `login_csrf_token` (assert, že existuje), odešle přihlášení syntetického správce s tokenem, hlavičkou `Origin` `https://testserver` a bez následování přesměrování, ověří stav 303 a vrátí téhož klienta. Postup odpovídá fixture `admin_client` modulu 1, ta se ale nevolá. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 3).

<a id="symbol-2c1b3274f2ef8381"></a>
#### `test_alerting_channel_properties_reflect_constructor_args._FakeApiClient` (vnořená třída)

**ID:** `SYMBOL-2c1b3274f2ef8381` · **Umístění:** `116–117` · **Role:** pomocná definice · **Vlastník:** [případ 6.4 `test_alerting_channel_properties_reflect_constructor_args`](#symbol-6f747c87545a8b52)

Prázdná vnořená třída (`pass`) jako klient hlídače. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 120, 130.

## Modul 7: `test_alerting_errors_2026_08.py`

**Zdroj:** `admin-dashboard/tests/test_alerting_errors_2026_08.py`

Modul má dvě části podle docstringu. První (AUD8-M6-001) krmí [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) stavy databáze a migrací, které backend podle docstringu opravdu posílá (`unknown`, `degraded`), a hlídá, že z nich vznikne poplach, ze zdravých stavů ne a z chybějícího pole také ne. Druhá hlídá notifikace z telemetrie chyb: mrtvý sběrač, učící první cyklus, nový typ, opakování, souhrn, globální cooldown, náraz, nečitelný zdroj, tvar payloadu, výpadek Home Assistantu a oddělení serverových a mobilních chyb. Atrapu klienta, hodiny, obálky a hlídač bere z modulu 4 (import jmen [`WatchClient`](#symbol-10bd341e174d1f17), [`FakeClock`](#symbol-1bb07dc96ce99a5d), [`envelope`](#symbol-a3bbf4b829cbaeef), [`errors_envelope`](#symbol-61784aa6669d3700) a [`make_watcher`](#symbol-230d4dd109e452f3)). Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní; cykly spouštějí přes `asyncio.run`. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-dc219e94dcb486ff"></a>
#### 1. Databáze `unknown` teď vyvolá poplach

**ID:** `SYMBOL-dc219e94dcb486ff` · **Funkce:** `51–60` · **Původní název:** `test_m6_001_database_unknown_now_alerts`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-b481f5ba2a5771f0) s databází `unknown` a migracemi a plánovačem `ok`.

**Požadovaný assert contract:** `database` je `True` a `migrations` `False`.

**Meze:** HTTP 200 z docstringu se zde nemodeluje; vstupem je jen stav. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-9fc5bb5717350275"></a>
#### 2. Migrace `degraded` teď vyvolají poplach

**ID:** `SYMBOL-9fc5bb5717350275` · **Funkce:** `63–70` · **Původní název:** `test_m6_001_migrations_degraded_now_alerts`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-b481f5ba2a5771f0) s databází `ok`, migracemi `degraded` a plánovačem `ok`.

**Požadovaný assert contract:** `migrations` je `True`.

**Meze:** Ostatní klíče nečte. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-a6cc0e4c4a8ea15e"></a>
#### 3. Mrtvá cesta je prokazatelně pryč

**ID:** `SYMBOL-a6cc0e4c4a8ea15e` · **Funkce:** `73–79` · **Původní název:** `test_m6_001_the_dead_path_is_provably_gone`

**Příprava:** Množina stavů `unknown` a `degraded`, množina `CRITICAL_STATES` a [`is_unhealthy`](../dohled/pravidla.md#symbol-e96c4f5308884b02).

**Požadovaný assert contract:** Průnik s `CRITICAL_STATES` je prázdný a [`is_unhealthy`](../dohled/pravidla.md#symbol-e96c4f5308884b02) vrací pro oba stavy pravdu.

**Meze:** `evaluate_sources` nevolá; dokládá jen vlastnosti množiny a funkce politiky. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-7fa1d315aea96c62"></a>
#### 4. Zdravé stavy mlčí

**ID:** `SYMBOL-7fa1d315aea96c62` · **Funkce:** `82–92` · **Původní název:** `test_healthy_stays_silent`

**Příprava:** Pro každý stav z `HEALTHY_STATES` (seřazeně) [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-b481f5ba2a5771f0) s databází, migracemi i plánovačem v tomto stavu.

**Požadovaný assert contract:** `database`, `migrations` i `scheduler` jsou `False`.

**Meze:** Kolik stavů `HEALTHY_STATES` obsahuje, test neříká; prázdná množina by případ nechala projít bez kontroly. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-9f6df8853f1e4958"></a>
#### 5. Chybějící komponenta není porucha

**ID:** `SYMBOL-9f6df8853f1e4958` · **Funkce:** `95–100` · **Původní název:** `test_missing_component_is_not_reported_as_broken`

**Příprava:** [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862) nad [`_sources`](#symbol-b481f5ba2a5771f0) bez systémových komponent.

**Požadovaný assert contract:** Klíče `database` a `migrations` ve výsledku nejsou.

**Meze:** Plánovač nekontroluje. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-850e5c2df096afcb"></a>
#### 6. Mrtvý sběrač chyb vyvolá poplach

**ID:** `SYMBOL-850e5c2df096afcb` · **Funkce:** `107–111` · **Původní název:** `test_dead_error_pipeline_raises_an_alert`

**Příprava:** Zdroje z [`_sources`](#symbol-b481f5ba2a5771f0) s databází `ok` a chybami z [`errors_envelope`](#symbol-61784aa6669d3700) s potrubím `stalled`; [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862).

**Požadovaný assert contract:** `error_telemetry` je `True`.

**Meze:** Jen stav `stalled`. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-8162dd1fbc317bb4"></a>
#### 7. Živý nebo vědomě vypnutý sběrač mlčí

**ID:** `SYMBOL-8162dd1fbc317bb4` · **Funkce:** `114–118` · **Původní název:** `test_alive_or_deliberately_disabled_pipeline_is_silent`

**Příprava:** Tři průchody se zdroji z [`_sources`](#symbol-b481f5ba2a5771f0) a chybami z [`errors_envelope`](#symbol-61784aa6669d3700) s potrubím `alive`, `disabled` a `unknown`; [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862).

**Požadovaný assert contract:** `error_telemetry` je postupně `False`, `False` a `True`.

**Meze:** Název mluví jen o tichu pro živé a vědomě vypnuté potrubí; případ navíc požaduje poplach pro `unknown`. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-025fd028bd4d2cfc"></a>
#### 8. První cyklus se jen učí základ

**ID:** `SYMBOL-025fd028bd4d2cfc` · **Funkce:** `137–146` · **Původní název:** `test_first_cycle_only_learns_baseline_no_storm_on_restart`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `AttributeError` 50 a `TimeoutError` 12 událostí; jeden cyklus.

**Požadovaný assert contract:** Neodešla žádná zpráva.

**Meze:** Jen jeden cyklus; že se základ zapamatoval, dokládají jiné případy nepřímo. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-2d62185cf85676aa"></a>
#### 9. Nový typ chyby pošle právě jednu zprávu

**ID:** `SYMBOL-2d62185cf85676aa` · **Funkce:** `149–159` · **Původní název:** `test_new_error_type_sends_exactly_one_notification`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `AttributeError` 5; po cyklu, posunu o 5 min a přidání `TimeoutError` 1 další cyklus.

**Požadovaný assert contract:** Odešla jedna zpráva s komponentou `ERROR_ALERT_COMPONENT` a zprávou obsahující `TimeoutError`.

**Meze:** Text zprávy kontroluje jen podřetězcem. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-157a3f8ff659c6da"></a>
#### 10. Trvající chyba se neopakuje každý cyklus

**ID:** `SYMBOL-157a3f8ff659c6da` · **Funkce:** `162–174` · **Původní název:** `test_same_error_is_not_repeated_every_cycle`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 1; po 5 min přibude `B` 1; potom 20 cyklů po 35 min (celkem 700 min).

**Požadovaný assert contract:** Celkem odešla jedna zpráva.

**Meze:** Komentář: 35 min je i po globálním cooldownu; délku cooldownu test sám nenastavuje ani nečte. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-3a2c217bf61d3bc5"></a>
#### 11. Dvacet nových typů přijde jako jeden souhrn

**ID:** `SYMBOL-3a2c217bf61d3bc5` · **Funkce:** `177–188` · **Původní název:** `test_twenty_new_types_arrive_as_one_summary_not_twenty_pushes`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 1; po 5 min obálka s 20 typy `Error0` až `Error19` po 3 událostech (bez `A`).

**Požadovaný assert contract:** Odešla jedna zpráva obsahující `20` a `další`.

**Meze:** `20` hledá jako podřetězec zprávy. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-d15fd6b50affcb2e"></a>
#### 12. Globální cooldown odkládá, ale nezahazuje

**ID:** `SYMBOL-d15fd6b50affcb2e` · **Funkce:** `191–209` · **Původní název:** `test_global_cooldown_defers_but_never_drops`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 1; po 5 min přibude `B` (odejde), po dalších 5 min `C` (podle komentáře spadne do cooldownu), po dalších 40 min další cyklus.

**Požadovaný assert contract:** Po třetím cyklu je odeslaná jedna zpráva, po čtvrtém dvě a druhá obsahuje `C`.

**Meze:** `C` hledá jako podřetězec; jednopísmenný název může ve zprávě stát i jinde. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-0463c8d06e0f0996"></a>
#### 13. Malé kolísání známé chyby není náraz

**ID:** `SYMBOL-0463c8d06e0f0996` · **Funkce:** `212–220` · **Původní název:** `test_small_fluctuation_of_a_known_error_is_not_a_spike`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 100; po 5 min `A` = 100 + `ERROR_SPIKE_MIN_DELTA` − 1.

**Požadovaný assert contract:** Neodešla žádná zpráva.

**Meze:** Násobkový práh test nepojmenovává; zkouší jen absolutní přírůstek o jednu pod mezí. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-1fc6e6c1820430b1"></a>
#### 14. Skutečný náraz se ohlásí

**ID:** `SYMBOL-1fc6e6c1820430b1` · **Funkce:** `223–233` · **Původní název:** `test_real_spike_is_reported`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 10; po 5 min `A` 500.

**Požadovaný assert contract:** Odešla jedna zpráva obsahující `náraz`.

**Meze:** Docstring: náraz musí projít absolutním prahem i násobkem; test zkouší jen jeden vstup (z 10 na 500 událostí), prahy jednotlivě nezkouší. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-457900648b7f8339"></a>
#### 15. Nečitelný zdroj chyb nevynuluje základ

**ID:** `SYMBOL-457900648b7f8339` · **Funkce:** `236–249` · **Původní název:** `test_unreadable_errors_source_does_not_reset_the_baseline`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 5 a `B` 5; po 5 min nečitelná obálka (stav `unknown`, bez typů), po dalších 5 min znovu `A` 5 a `B` 5.

**Požadovaný assert contract:** Neodešla žádná zpráva.

**Meze:** Jen jeden výpadek. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-c26a7e66168f4655"></a>
#### 16. Zpráva o chybách nenese údaje ani volný text

**ID:** `SYMBOL-c26a7e66168f4655` · **Funkce:** `252–272` · **Původní název:** `test_error_notification_payload_carries_no_secrets_or_free_text`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem `A` 1; po 5 min navíc nepřátelský klíč s glykémií (3.2 mmol/L) a syntetickým e-mailem (zde neopsaným) se 3 událostmi.

**Požadovaný assert contract:** Payload má přesně pole `severity`, `component`, `message`, `url` a `at`; `url` je adresa dohledu doplněná o `/errors`; serializovaný payload neobsahuje šest zakázaných řetězců: syntetické údaje správce, oba tokeny, tajnou část adresy webhooku a e-mail z klíče.

**Meze:** Že se nepřátelský klíč zkrátí, test neověřuje; glykémii z klíče v payloadu nehledá. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-dd222484c082986a"></a>
#### 17. Výpadek Home Assistantu nezastaví další zprávy o chybách

**ID:** `SYMBOL-dd222484c082986a` · **Funkce:** `275–302` · **Původní název:** `test_ha_outage_does_not_break_future_error_notices`

**Příprava:** [`WatchClient`](#symbol-10bd341e174d1f17) s chybami `A` 1; vnořený odesílač [`test_ha_outage_does_not_break_future_error_notices.exploding`](#symbol-1b34cec276f780e2) vyvolá `OSError`; [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491) sestavený přímo (syntetické údaje, interval 1 s, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d)). Po základním cyklu a 5 min přibude `B` (odeslání selže); po dalších 40 min přibude `C` a odesílač se přímým zápisem do `watcher._sender` nahradí odesílačem z [`_collect`](#symbol-69fffd6c21e52542).

**Požadovaný assert contract:** Žádný cyklus nevyhodí výjimku a po výměně odesílače odešla jedna zpráva.

**Meze:** Obsah zprávy (zda nese `B`, `C` nebo obojí) test nečte. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-5df802d3c57e472a"></a>
#### 18. Serverové a mobilní chyby se nesčítají

**ID:** `SYMBOL-5df802d3c57e472a` · **Funkce:** `305–322` · **Původní název:** `test_server_and_mobile_errors_are_kept_apart`

**Příprava:** Seznam `sent`, hodiny [`FakeClock`](#symbol-1bb07dc96ce99a5d) a klient s hlídačem z [`_watcher_with`](#symbol-1a3698befbf551e0) se základem serverový `AttributeError` 5; po 5 min obálka se serverovým `AttributeError` 5 a v horním řezu `data.slices.kind` (komentář ho nazývá mobilním) jeden řádek s klíčem `DioException.badResponse` a 9 událostmi.

**Požadovaný assert contract:** Odešla jedna zpráva obsahující `DioException.badResponse`.

**Meze:** Platí kód: docstring (ř. 306–307) a komentář (ř. 312) mluví o témže názvu `AttributeError` v mobilním řezu, kód ale do horního řezu vloží jiný název, `DioException.badResponse`. Že stejný název v obou kanálech dá dva různé klíče, případ nezkouší. Vazba: bez CALC karty (pravidla hlídače `evaluate_sources` a `HAAlertWatcher` ani politika dohledu, kterou případ volá, nemají v registru výpočetních karet kartu).

<a id="symbol-0acda4c84fb7df8b"></a>
#### 19. Alerting je teď ve výchozím stavu zapnutý

**ID:** `SYMBOL-0acda4c84fb7df8b` · **Funkce:** `325–340` · **Původní název:** `test_alerting_is_enabled_by_default_now`

**Příprava:** Proměnná prostředí `ALERTING_ENABLED` odebraná přímo přes `os.environ` (bez `monkeypatch`); [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (import uvnitř případu).

**Požadovaný assert contract:** Bez proměnné je `alerting_enabled` `True`; s hodnotou `false` je `False`. Blok `finally` proměnnou odebere a případnou původní hodnotu vrátí.

**Meze:** Jiné zápisy hodnoty nezkouší. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alerting-errors-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alerting_errors_2026_08.py` · **Umístění:** `1–340` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: dvě věci z auditu č. 8 a z přání majitele. (1) AUD8-M6-001: databáze a migrace se vyhodnocovaly výčtem `CRITICAL_STATES`, ale backend pro ně podle docstringu posílá jen `ok`/`unknown` a `ok`/`degraded`/`unknown`, takže výpadek nešel vyvolat. (2) Notifikace o chybách bez spamu: učící cyklus, práh, cooldown klíče a globální cooldown se souhrnem. Uvádí i příkaz ke spuštění modulu. Importuje `asyncio`, `json`, `ERROR_ALERT_COMPONENT`, [`HAAlertWatcher`](../dohled/hlidac.md#symbol-bc2f94e73a6ff491), [`evaluate_sources`](../dohled/hlidac.md#symbol-bf7d40504aa13862), `CRITICAL_STATES`, `ERROR_SPIKE_MIN_DELTA`, `HEALTHY_STATES`, [`is_unhealthy`](../dohled/pravidla.md#symbol-e96c4f5308884b02) a z modulu 4 jména [`FakeClock`](#symbol-1bb07dc96ce99a5d), [`WatchClient`](#symbol-10bd341e174d1f17), [`errors_envelope`](#symbol-61784aa6669d3700), [`envelope`](#symbol-a3bbf4b829cbaeef) a [`make_watcher`](#symbol-230d4dd109e452f3).

<a id="symbol-b481f5ba2a5771f0"></a>
#### `_sources`

**ID:** `SYMBOL-b481f5ba2a5771f0` · **Umístění:** `39–48` · **Role:** pomocná definice

Jménem vstupy stavů systémových komponent. Vrátí sedm zdrojů přes [`envelope`](#symbol-a3bbf4b829cbaeef): přehled s prázdným systémem, systém ze vstupů, prázdné modely, Model A aktivní bez rollbacku, shadow se 4 pokusy a 4 páry, ingest s potrubím `ok` a chyby z [`errors_envelope`](#symbol-61784aa6669d3700) (živé potrubí bez chyb). Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 1, 2, 4, 5, 6, 7).

<a id="symbol-1a3698befbf551e0"></a>
#### `_watcher_with`

**ID:** `SYMBOL-1a3698befbf551e0` · **Umístění:** `125–128` · **Role:** pomocná definice

Vstupy obálka chyb, seznam `sent` a hodiny. Sestaví [`WatchClient`](#symbol-10bd341e174d1f17) se zadanými chybami a hlídač z [`make_watcher`](#symbol-230d4dd109e452f3) s odesílačem z [`_collect`](#symbol-69fffd6c21e52542) a hodinami; vrátí klienta a hlídač. Podle výskytu jména ve zdroji ho používá 10 z 19 případů modulu (č. 8, 9, 10, 11, 12, 13, 14, 15, 16, 18).

<a id="symbol-69fffd6c21e52542"></a>
#### `_collect`

**ID:** `SYMBOL-69fffd6c21e52542` · **Umístění:** `131–134` · **Role:** pomocná definice

Vstup seznam `sent`; vrátí vnořený asynchronní odesílač [`_collect.sender`](#symbol-3bd20fa9ff528d20). Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 17); dále helper [`_watcher_with`](#symbol-1a3698befbf551e0).

<a id="symbol-3bd20fa9ff528d20"></a>
#### `_collect.sender` (vnořená funkce)

**ID:** `SYMBOL-3bd20fa9ff528d20` · **Umístění:** `132–133` · **Role:** pomocná definice · **Vlastník:** [`_collect`](#symbol-69fffd6c21e52542)

Asynchronní odesílač; vstupy URL a payload. Payload připíše do seznamu `sent` vlastníka. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_collect`) na ř. 134.

<a id="symbol-1b34cec276f780e2"></a>
#### `test_ha_outage_does_not_break_future_error_notices.exploding` (vnořená funkce)

**ID:** `SYMBOL-1b34cec276f780e2` · **Umístění:** `281–282` · **Role:** pomocná definice · **Vlastník:** [případ 7.17 `test_ha_outage_does_not_break_future_error_notices`](#symbol-dd222484c082986a)

Asynchronní odesílač; vstupy ignoruje a vždy vyvolá `OSError`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 17) na ř. 291.

## Modul 8: `test_alerting_status_2026_08_25.py`

**Zdroj:** `admin-dashboard/tests/test_alerting_status_2026_08_25.py`

Modul hlídá stavové pole `alerting` v odpovědích `/ready` a `/health` aplikace z [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5): `armed`, když hlídač běží, `off` při vědomě vypnutém alertingu a `misconfigured`, když je alerting zapnutý, ale hlídač chybí; `misconfigured` přitom nesmí shodit `/ready` na 503. Aplikaci sestavuje [`_client`](#symbol-807a707645a20cd4) s prázdnou atrapou backendu [`_FakeBackend`](#symbol-b004d4b915df2b6c) a hlídačem [`_StubWatcher`](#symbol-a1d1a4f4b19ca7c0) nebo bez něj. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-cf1badbf0b714f7d"></a>
#### 1. Stav `armed`, když hlídač běží

**ID:** `SYMBOL-cf1badbf0b714f7d` · **Funkce:** `47–50` · **Původní název:** `test_armed_kdyz_hlidac_bezi`

**Příprava:** Klient z [`_client`](#symbol-807a707645a20cd4) se zapnutým alertingem a hlídačem [`_StubWatcher`](#symbol-a1d1a4f4b19ca7c0).

**Požadovaný assert contract:** JSON z `GET /ready` i `GET /health` má `alerting` = `armed`.

**Meze:** Stavový kód odpovědí nekontroluje. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-c650e6bacc349fee"></a>
#### 2. Stav `off` při vědomě vypnutém alertingu

**ID:** `SYMBOL-c650e6bacc349fee` · **Funkce:** `53–55` · **Původní název:** `test_off_kdyz_je_alerting_vedome_vypnuty`

**Příprava:** Klient z [`_client`](#symbol-807a707645a20cd4) s vypnutým alertingem a bez hlídače.

**Požadovaný assert contract:** JSON z `GET /ready` má `alerting` = `off`.

**Meze:** `/health` nekontroluje. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-3c48d488cc8ac38a"></a>
#### 3. Stav `misconfigured`, když hlídač chybí

**ID:** `SYMBOL-3c48d488cc8ac38a` · **Funkce:** `58–66` · **Původní název:** `test_misconfigured_kdyz_je_zapnuty_ale_hlidac_chybi`

**Příprava:** Klient z [`_client`](#symbol-807a707645a20cd4) se zapnutým alertingem a bez hlídače.

**Požadovaný assert contract:** JSON z `GET /ready` i `GET /health` má `alerting` = `misconfigured`.

**Meze:** Docstring: tento stav je celý smysl změny; dřív byl k nerozeznání od `armed`. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

<a id="symbol-5fc184c6d2b8aa36"></a>
#### 4. Alerting nikdy neshodí `/ready` na 503

**ID:** `SYMBOL-5fc184c6d2b8aa36` · **Funkce:** `69–78` · **Původní název:** `test_alerting_nikdy_neshodi_ready_na_503`

**Příprava:** Klient z [`_client`](#symbol-807a707645a20cd4) se zapnutým alertingem a bez hlídače.

**Požadovaný assert contract:** `GET /ready` vrátí stav 200 a JSON se `status` = `ready`.

**Meze:** Docstring: `redeploy.sh` čeká na `/ready`, takže 503 by shodilo nasazení; skript se zde nečte. Vazba: bez CALC karty (případ kontroluje nastavení nebo stav spuštění aplikace; kód s výpočetní kartou nevolá).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-alerting-status-2026-08-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_alerting_status_2026_08_25.py` · **Umístění:** `1–78` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (OPS vlna 0, krok 6): do 25. 8. 2026 vracelo `/ready` totéž s hlídačem i bez něj a jedinou stopou chybějícího secretu `ha-webhook-url` byl jeden řádek logu při startu. Rozlišuje tři stavy: `armed` (běží), `off` (vědomě vypnuto, `ALERTING_ENABLED=false`) a `misconfigured` (zapnuto, ale hlídač se nepostavil). Importuje [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) a `TestClient`.

<a id="symbol-b004d4b915df2b6c"></a>
#### `_FakeBackend`

**ID:** `SYMBOL-b004d4b915df2b6c` · **Umístění:** `26–27` · **Role:** pomocná definice

Prázdná třída jen s docstringem: minimální náhrada `DashboardApiClient`, testuje se jen stavové pole. Podle výskytu jména ve zdroji ho žádný ze 4 případů modulu nevolá přímo; používá ho helper [`_client`](#symbol-807a707645a20cd4).

<a id="symbol-807a707645a20cd4"></a>
#### `_client`

**ID:** `SYMBOL-807a707645a20cd4` · **Umístění:** `30–37` · **Role:** pomocná definice

Jménem vstupy `alerting_enabled` a `watcher`. Vrátí `TestClient` s výchozí základní URL nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s nastavením [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) jen s volbou alertingu, atrapou [`_FakeBackend`](#symbol-b004d4b915df2b6c) a zadaným hlídačem. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-a1d1a4f4b19ca7c0"></a>
#### `_StubWatcher`

**ID:** `SYMBOL-a1d1a4f4b19ca7c0` · **Umístění:** `40–44` · **Role:** pomocná definice

Atrapa hlídače s jedinou asynchronní metodou `run`. Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 1).

<a id="symbol-7ca49a0179043c3d"></a>
#### `_StubWatcher.run` (metoda)

**ID:** `SYMBOL-7ca49a0179043c3d` · **Umístění:** `41–44` · **Role:** pomocná definice · **Vlastník:** [`_StubWatcher`](#symbol-a1d1a4f4b19ca7c0)

Asynchronní; uvnitř importuje `asyncio` a čeká na nově vytvořený `asyncio.Event`, který nikdo nenastaví (komentář: jen drží task naživu; vyřazeno z měření pokrytí).

## Modul 9: `test_api_contract.py`

**Zdroj:** `admin-dashboard/tests/test_api_contract.py`

Modul hlídá kontrakt klienta dohledu [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) proti backendu bez sítě: transport [`QueueTransport`](#symbol-ff60cfc6a403e904) vrací předem zadané odpovědi z [`response`](#symbol-29f4902ba5450ed9) a zaznamenává požadavky. Kontroluje přihlášení a refresh cookie, převod chyb transportu a nesouhlasu schématu na stav `unknown`, stáří dat, povolená okna historie a vynucený denní bucket, pozvánky a souhrn studie bez dat jednotlivců a tvar auditního záznamu. Jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Případy jsou synchronní; čtyři jsou parametrizované. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují.

### Dohledatelné test cases

<a id="symbol-9c25686dfca9e21c"></a>
#### 1. Přihlášení: kontrakt a refresh cookie zůstávají ve výsledku serveru

**ID:** `SYMBOL-9c25686dfca9e21c` · **Funkce:** `49–54` · **Původní název:** `test_login_contract_and_refresh_cookie_stay_in_server_result`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 (syntetický access token, typ `bearer`, cookie `refresh_token` s `HttpOnly` a `Secure`); klient z [`client_with`](#symbol-725128f2f83cc547); [`login`](../dohled/api-klient.md#symbol-35d248c9eba5a4f7) se syntetickými údaji správce.

**Požadovaný assert contract:** Vrácený access token a refresh cookie odpovídají syntetickým hodnotám z odpovědi; tělo požadavku má přesně pole `email` a `password`.

**Meze:** Kontroluje vrácené [`BackendCredentials`](../dohled/api-klient.md#symbol-8f4e75f4b2648346) a klíče těla, ne hodnoty v těle ani hlavičky. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-61864f85036990d9"></a>
#### 2. Přihlášení bez refresh cookie je nesoulad kontraktu

**ID:** `SYMBOL-61864f85036990d9` · **Funkce:** `57–60` · **Původní název:** `test_login_missing_refresh_cookie_is_contract_mismatch`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 bez cookie; klient z [`client_with`](#symbol-725128f2f83cc547); [`login`](../dohled/api-klient.md#symbol-35d248c9eba5a4f7).

**Požadovaný assert contract:** Volání vyvolá [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa) se zprávou odpovídající `login_contract_mismatch`.

**Meze:** Jen chybějící cookie; jiné vady odpovědi nezkouší. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-dc4c7d37ff940141"></a>
#### 3. Chyby transportu skončí bezpečně bez detailu

**ID:** `SYMBOL-dc4c7d37ff940141` · **Funkce:** `64–66` · **Dekorátor:** ř. 63 · **Původní název:** `test_transport_errors_fail_closed_without_detail`

**Příprava:** Parametr `code` (`timeout`, `source_unavailable`, `rate_limited`); fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s výjimkou `ApiError` s tímto kódem; [`get`](../dohled/api-klient.md#symbol-79cb7aff4bba0a98) na `/overview` přes [`client_with`](#symbol-725128f2f83cc547).

**Požadovaný assert contract:** Výsledek má stav `unknown`, data `None` a `error_code` rovný kódu.

**Meze:** Název mluví o odpovědi bez detailu; test kontroluje jen tato tři pole, nepřítomnost dalších ne. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-7ffc2497150a5794"></a>
#### 4. Nesoulad schématu skončí bezpečně

**ID:** `SYMBOL-7ffc2497150a5794` · **Funkce:** `69–72` · **Původní název:** `test_schema_mismatch_fails_closed`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa) a verzí schématu `unexpected`; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /overview`.

**Požadovaný assert contract:** Stav `unknown` a `error_code` `schema_mismatch`.

**Meze:** Data výsledku nečte. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-789c5762413ce83d"></a>
#### 5. Stará data jsou `stale`, ne `ok`

**ID:** `SYMBOL-789c5762413ce83d` · **Funkce:** `75–78` · **Původní název:** `test_old_data_is_stale_not_ok`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa) s `as_of` před 2 h; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /overview`.

**Požadovaný assert contract:** Stav `stale` a čerstvost `stale`.

**Meze:** Mez stáří test nezná; zkouší jen 2 h. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-312fe7c9c56763ab"></a>
#### 6. Stav `suppressed` přežije zestárnutí

**ID:** `SYMBOL-312fe7c9c56763ab` · **Funkce:** `81–84` · **Původní název:** `test_suppressed_state_survives_staleness_and_has_no_data_inference`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa) ve stavu `suppressed` bez dat a s `as_of` před 2 h; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /accounts-consents`.

**Požadovaný assert contract:** Stav zůstane `suppressed` a čerstvost je `stale`.

**Meze:** Název mluví i o tom, že se z chybějících dat nic neodvozuje; data výsledku test nečte. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-be5c04d9f91d8264"></a>
#### 7. Okno shadow je z povoleného seznamu

**ID:** `SYMBOL-be5c04d9f91d8264` · **Funkce:** `87–89` · **Původní název:** `test_shadow_window_is_allowlisted`

**Příprava:** Prázdná fronta [`QueueTransport`](#symbol-ff60cfc6a403e904); klient z [`client_with`](#symbol-725128f2f83cc547); `GET /model-a/shadow` s oknem `1h`.

**Požadovaný assert contract:** Volání vyvolá `ApiError` odpovídající `invalid_window`.

**Meze:** Že se transport nevolal, zde nekontroluje (dělá to případ 11). Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-bc399aafebf2ce32"></a>
#### 8. Historie modelu: povolené okno a vynucený denní bucket

**ID:** `SYMBOL-bc399aafebf2ce32` · **Funkce:** `92–96` · **Původní název:** `test_history_query_is_allowlisted_and_model_history_forces_day_bucket`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s prázdnou řadou; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /history/model-a-shadow` s oknem `30d`.

**Požadovaný assert contract:** Stav `ok`; URL požadavku končí `/history/model-a-shadow?window=30d&bucket=day`.

**Meze:** Jen toto okno. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-7f5b7005fc6d6742"></a>
#### 9. Agregovaná historie vynutí denní bucket

**ID:** `SYMBOL-7f5b7005fc6d6742` · **Funkce:** `99–107` · **Původní název:** `test_aggregate_history_forces_day_bucket`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s prázdnou řadou; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /history/model-a-shadow-aggregate` s oknem `7d`.

**Požadovaný assert contract:** Stav `ok`; URL končí `/history/model-a-shadow-aggregate?window=7d&bucket=day`.

**Meze:** Jen toto okno. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-1360907c51990661"></a>
#### 10. Dlouhá okna historie jsou povolená

**ID:** `SYMBOL-1360907c51990661` · **Funkce:** `111–115` · **Dekorátor:** ř. 110 · **Původní název:** `test_deployed_long_history_windows_are_allowlisted`

**Příprava:** Parametr `window` (`60d`, `90d`); fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s prázdnou řadou; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /history/ingest` s tímto oknem.

**Požadovaný assert contract:** Stav `ok`; URL končí `/history/ingest?window=` s oknem z parametru.

**Meze:** U `/history/ingest` denní bucket nepožaduje. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-d3e90b9cb51a7304"></a>
#### 11. Dlouhá okna zůstávají na snímcích zakázaná

**ID:** `SYMBOL-d3e90b9cb51a7304` · **Funkce:** `118–122` · **Původní název:** `test_long_windows_remain_forbidden_on_snapshot_endpoints`

**Příprava:** Prázdná fronta [`QueueTransport`](#symbol-ff60cfc6a403e904); klient z [`client_with`](#symbol-725128f2f83cc547); `GET /model-a/shadow` s oknem `90d`.

**Požadovaný assert contract:** Volání vyvolá `ApiError` odpovídající `invalid_window` a transport nebyl volán.

**Meze:** Jen toto okno a endpoint. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-45c709f54adf29ad"></a>
#### 12. Historie odmítne neznámé okno bez požadavku

**ID:** `SYMBOL-45c709f54adf29ad` · **Funkce:** `125–129` · **Původní název:** `test_history_rejects_unknown_window_without_request`

**Příprava:** Prázdná fronta [`QueueTransport`](#symbol-ff60cfc6a403e904); klient z [`client_with`](#symbol-725128f2f83cc547); `GET /history/ingest` s oknem `365d`.

**Požadovaný assert contract:** Volání vyvolá `ApiError` odpovídající `invalid_window` a transport nebyl volán.

**Meze:** Jen toto okno. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-fc14ed998ed9a894"></a>
#### 13. Agregát shadow používá povolené okno

**ID:** `SYMBOL-fc14ed998ed9a894` · **Funkce:** `132–136` · **Původní název:** `test_shadow_aggregate_uses_allowlisted_window`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou ve stavu `suppressed` a důvodem `cohort_below_k`; klient z [`client_with`](#symbol-725128f2f83cc547); `GET /model-a/shadow-aggregate` s oknem `7d`.

**Požadovaný assert contract:** Stav `suppressed`; URL končí `/model-a/shadow-aggregate?window=7d`.

**Meze:** Jen toto okno. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-4f805fd595a35ccb"></a>
#### 14. Pozvánky: správcovský GET bez servisního klíče a bez interních ID

**ID:** `SYMBOL-4f805fd595a35ccb` · **Funkce:** `139–169` · **Původní název:** `test_study_invites_use_admin_get_without_service_key_and_drop_internal_ids`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 se dvěma pozvánkami (interní ID 12 a 13; `P01` nepoužitá s platností do 23. 8. 2099, `P00` použitá s platností do 1. 1. 2020); klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_invites`](../dohled/api-klient.md#symbol-e5a8e5a659d2deb6).

**Požadovaný assert contract:** Stav `ok`; počty `issued` 2, `used` 1, `unused` 1, `expired` 0; první pozvánka má status `unused`, druhá `used`; první nemá klíč `id`. Požadavek: metoda `GET`, URL končí `/api/v1/auth/study/invites`, hlavička `Authorization` je `Bearer` se syntetickým tokenem, hlavička `X-Dashboard-Service-Key` chybí a tělo je `None`.

**Meze:** Klíč `id` u druhé pozvánky nekontroluje. Podle počtů se použitá pozvánka s prošlou platností nepočítá jako `expired`. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-e6043df98ea67162"></a>
#### 15. Pozvánky: prošlá platnost bez kódu

**ID:** `SYMBOL-e6043df98ea67162` · **Funkce:** `172–184` · **Původní název:** `test_study_invites_compute_expired_without_exposing_code_material`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s jednou nepoužitou pozvánkou s platností do 1. 1. 2020; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_invites`](../dohled/api-klient.md#symbol-e5a8e5a659d2deb6).

**Požadovaný assert contract:** Pozvánka má status `expired`, počet `expired` je 1 a pozvánka nemá klíč `code`.

**Meze:** Vstup klíč `code` nemá, nepřítomnost tedy plyne už ze vstupu; přítomný klíč zkouší případ 16. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-c319b376079eba56"></a>
#### 16. Pozvánky s citlivým polem skončí bezpečně

**ID:** `SYMBOL-c319b376079eba56` · **Funkce:** `188–200` · **Dekorátor:** ř. 187 · **Původní název:** `test_study_invites_fail_closed_if_backend_ever_returns_sensitive_field`

**Příprava:** Parametr `sensitive` (`code`, `code_hash`); pozvánka s tímto polem a syntetickou hodnotou, která se nesmí dostat do prohlížeče (zde neopsanou); fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_invites`](../dohled/api-klient.md#symbol-e5a8e5a659d2deb6).

**Požadovaný assert contract:** Stav `unknown`, data `None`, `error_code` `study_invites_sensitive_field` a hodnota se v serializovaném výsledku nevyskytuje.

**Meze:** Jen tato dvě jména pole. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-35f88204d7732dff"></a>
#### 17. Souhrn studie přijme agregované počty a denní řadu

**ID:** `SYMBOL-35f88204d7732dff` · **Funkce:** `203–217` · **Původní název:** `test_study_summary_accepts_only_aggregate_account_counts_and_daily_series`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa): účty 8 celkem, 7 aktivních, 1 neaktivní, 6 aktivních za 7 dní; řada dvou dnů 23. a 24. 7. 2026 s 5 a 3 registracemi, kumulativně 5 a 8; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9).

**Požadovaný assert contract:** Stav `ok` a `total` 8; URL končí `/api/internal/admin-dashboard/v1/study/summary`.

**Meze:** Ostatní pole výsledku nečte. Vazba: bez CALC karty (karta [CALC-DASHBOARD-STUDY-REGISTRATIONS](../../technika/dohled-server-souhlasy-studie.md) patří stejnojmenné serverové funkci `get_study_summary` v `backend/services/admin_dashboard_service.py`; případ volá jen klienta dohledu, který podle zdroje `admin-dashboard/app/api_client.py` ř. 389–457 odpověď kontroluje proti kontraktu a předá dál).

<a id="symbol-7a67b22a82a8868f"></a>
#### 18. Souhrn studie přijme prázdný stav a neznámou aktivitu

**ID:** `SYMBOL-7a67b22a82a8868f` · **Funkce:** `220–230` · **Původní název:** `test_study_summary_accepts_real_empty_state_and_null_recent_activity`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa): nulové účty, `active_last_7d` `None`, prázdná řada; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9).

**Požadovaný assert contract:** Stav `ok`, `active_last_7d` je `None` a řada registrací je prázdná.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (karta [CALC-DASHBOARD-STUDY-REGISTRATIONS](../../technika/dohled-server-souhlasy-studie.md) patří stejnojmenné serverové funkci `get_study_summary` v `backend/services/admin_dashboard_service.py`; případ volá jen klienta dohledu, který podle zdroje `admin-dashboard/app/api_client.py` ř. 389–457 odpověď kontroluje proti kontraktu a předá dál).

<a id="symbol-17b7dbfacd5f4fa7"></a>
#### 19. Souhrn studie odmítne nenulový počet bez řady

**ID:** `SYMBOL-17b7dbfacd5f4fa7` · **Funkce:** `233–243` · **Původní název:** `test_study_summary_rejects_nonzero_total_without_registration_series`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa): 1 účet (aktivní), `active_last_7d` `None`, prázdná řada; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9).

**Požadovaný assert contract:** Stav `unknown`, data `None` a `error_code` `study_summary_contract_mismatch`.

**Meze:** Jiné nesoulady kontraktu nezkouší. Vazba: bez CALC karty (karta [CALC-DASHBOARD-STUDY-REGISTRATIONS](../../technika/dohled-server-souhlasy-studie.md) patří stejnojmenné serverové funkci `get_study_summary` v `backend/services/admin_dashboard_service.py`; případ volá jen klienta dohledu, který podle zdroje `admin-dashboard/app/api_client.py` ř. 389–457 odpověď kontroluje proti kontraktu a předá dál).

<a id="symbol-8ea3ffd52feb39cb"></a>
#### 20. Souhrn studie zachová `unknown` bez dat

**ID:** `SYMBOL-8ea3ffd52feb39cb` · **Funkce:** `246–253` · **Původní název:** `test_study_summary_preserves_unknown_null_data_without_renderable_values`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200 s obálkou z [`envelope`](#symbol-17b0b71d687824aa) ve stavu `unknown` s daty `None`; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9).

**Požadovaný assert contract:** Stav `unknown` a data `None`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (karta [CALC-DASHBOARD-STUDY-REGISTRATIONS](../../technika/dohled-server-souhlasy-studie.md) patří stejnojmenné serverové funkci `get_study_summary` v `backend/services/admin_dashboard_service.py`; případ volá jen klienta dohledu, který podle zdroje `admin-dashboard/app/api_client.py` ř. 389–457 odpověď kontroluje proti kontraktu a předá dál).

<a id="symbol-f0cd4024ec08d6b4"></a>
#### 21. Souhrn studie odmítne data jednotlivců a neznámá pole

**ID:** `SYMBOL-f0cd4024ec08d6b4` · **Funkce:** `260–276` · **Dekorátor:** ř. 256–259 · **Původní název:** `test_study_summary_fail_closed_rejects_per_user_or_unknown_fields`

**Příprava:** Parametr `extra`: seznam `users` se syntetickým e-mailem pacienta (zde neopsaným), nebo blok `accounts` s polem `user_ids`; data s 1 účtem a řadou jednoho dne doplněná o tento parametr; fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 200; klient z [`client_with`](#symbol-725128f2f83cc547); [`get_study_summary`](../dohled/api-klient.md#symbol-933ae14c129542d9).

**Požadovaný assert contract:** Stav `unknown`, data `None` a syntetický e-mail se v serializovaném výsledku nevyskytuje.

**Meze:** Kód chyby test nekontroluje. Vazba: bez CALC karty (karta [CALC-DASHBOARD-STUDY-REGISTRATIONS](../../technika/dohled-server-souhlasy-studie.md) patří stejnojmenné serverové funkci `get_study_summary` v `backend/services/admin_dashboard_service.py`; případ volá jen klienta dohledu, který podle zdroje `admin-dashboard/app/api_client.py` ř. 389–457 odpověď kontroluje proti kontraktu a předá dál).

<a id="symbol-784deb5e39affa62"></a>
#### 22. Auditní záznam má přesný povolený tvar

**ID:** `SYMBOL-784deb5e39affa62` · **Funkce:** `279–283` · **Původní název:** `test_audit_payload_has_exact_allowlisted_shape`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 204; klient z [`client_with`](#symbol-725128f2f83cc547); [`audit`](../dohled/api-klient.md#symbol-0e3e400c7f592016) s akcí `admin_dashboard.view`, sekcí `models` a časem 21. 7. 2026 07:00 UTC.

**Požadovaný assert contract:** Vrátí `True` a tělo požadavku má přesně pole `action`, `section` a `occurred_at`.

**Meze:** Hodnoty v těle nekontroluje. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-8c34e5e8ea583d02"></a>
#### 23. Sekce `study` je povolená v auditu

**ID:** `SYMBOL-8c34e5e8ea583d02` · **Funkce:** `286–293` · **Původní název:** `test_study_view_is_an_allowlisted_audit_section`

**Příprava:** Fronta [`QueueTransport`](#symbol-ff60cfc6a403e904) s odpovědí z [`response`](#symbol-29f4902ba5450ed9) 204; klient z [`client_with`](#symbol-725128f2f83cc547); [`audit`](../dohled/api-klient.md#symbol-0e3e400c7f592016) s akcí `admin_dashboard.view`, sekcí `study` a časem 24. 7. 2026 12:00 UTC.

**Požadovaný assert contract:** Vrátí pravdivou hodnotu.

**Meze:** Tělo požadavku nekontroluje. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

<a id="symbol-05b18bdaada24baa"></a>
#### 24. Audit odmítne nepovolené hodnoty bez požadavku

**ID:** `SYMBOL-05b18bdaada24baa` · **Funkce:** `296–299` · **Původní název:** `test_audit_rejects_non_allowlisted_values_without_request`

**Příprava:** Prázdná fronta [`QueueTransport`](#symbol-ff60cfc6a403e904); klient z [`client_with`](#symbol-725128f2f83cc547); [`audit`](../dohled/api-klient.md#symbol-0e3e400c7f592016) s akcí `other`, sekcí `models` a časem `now`.

**Požadovaný assert contract:** Vrátí `False` a transport nebyl volán.

**Meze:** Zkouší jen nepovolenou akci; nepovolenou sekci samostatně nezkouší. Vazba: bez CALC karty (klient dohledu `DashboardApiClient` nemá v registru výpočetních karet kartu; případ kontroluje kontrakt odpovědi).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-api-contract"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_api_contract.py` · **Umístění:** `1–304` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Bez docstringu. Importuje `datetime`, `timedelta` a `timezone`, `Message` z `email.message`, `json`, `pytest` a z `app.api_client` [`ApiError`](../dohled/api-klient.md#symbol-0faae466082f33fa), [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6), `SCHEMA_VERSION` a [`TransportResponse`](../dohled/api-klient.md#symbol-5a8bc8f5f86a3655). Řádky 302–304 jsou komentář „EOF buffer“.

<a id="symbol-17b0b71d687824aa"></a>
#### `envelope`

**ID:** `SYMBOL-17b0b71d687824aa` · **Umístění:** `10–21` · **Role:** pomocná definice

Jménem vstupy `state` (výchozí `ok`), `freshness` (výchozí `fresh`), `data` a `as_of`. Vrátí obálku se `SCHEMA_VERSION`, razítky `generated_at` a `as_of` (zadané `as_of`, jinak aktuální čas UTC; ISO s koncovkou `Z`), stavem, `source_kind` `runtime`, čerstvostí a daty (bez dat prázdný slovník). Podle výskytu jména ve zdroji ho používá 12 z 24 případů modulu (č. 4, 5, 6, 8, 9, 10, 13, 17, 18, 19, 20, 21).

<a id="symbol-ff60cfc6a403e904"></a>
#### `QueueTransport`

**ID:** `SYMBOL-ff60cfc6a403e904` · **Umístění:** `24–34` · **Role:** pomocná definice

Atrapa transportu: vrací předem zadané odpovědi v pořadí a zaznamenává požadavky. Podle výskytu jména ve zdroji ho používá všech 24 případů modulu.

<a id="symbol-a114cc72e9515a9b"></a>
#### `QueueTransport.__init__` (metoda)

**ID:** `SYMBOL-a114cc72e9515a9b` · **Umístění:** `25–27` · **Role:** pomocná definice · **Vlastník:** [`QueueTransport`](#symbol-ff60cfc6a403e904)

Vstup posloupnost odpovědí nebo výjimek; uloží ji jako seznam a založí prázdný záznam `calls`.

<a id="symbol-1b554c47d63eaf9f"></a>
#### `QueueTransport.request` (metoda)

**ID:** `SYMBOL-1b554c47d63eaf9f` · **Umístění:** `29–34` · **Role:** pomocná definice · **Vlastník:** [`QueueTransport`](#symbol-ff60cfc6a403e904)

Vstupy metoda, URL a jménem hlavičky, tělo a časový limit. Zapíše je do `calls` a odebere první položku fronty; výjimku vyvolá, jinak odpověď vrátí. Prázdná fronta skončí `IndexError`.

<a id="symbol-29f4902ba5450ed9"></a>
#### `response`

**ID:** `SYMBOL-29f4902ba5450ed9` · **Umístění:** `37–42` · **Role:** pomocná definice

Vstupy HTTP stav, tělo a cookies. Vrátí [`TransportResponse`](../dohled/api-klient.md#symbol-5a8bc8f5f86a3655) se stavem, hlavičkami `Message` s jednou hlavičkou `Set-Cookie` na cookie a tělem jako JSON v bajtech (bez těla prázdné bajty). Podle výskytu jména ve zdroji ho používá 19 z 24 případů modulu (č. 1, 2, 4, 5, 6, 8, 9, 10, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23).

<a id="symbol-725128f2f83cc547"></a>
#### `client_with`

**ID:** `SYMBOL-725128f2f83cc547` · **Umístění:** `45–46` · **Role:** pomocná definice

Vstup transport. Vrátí [`DashboardApiClient`](../dohled/api-klient.md#symbol-91a7fceaf1f1edc6) se syntetickou adresou backendu, syntetickým servisním klíčem a zadaným transportem. Podle výskytu jména ve zdroji ho používá všech 24 případů modulu.

## Modul 10: `test_cert_status_2026_09_08.py`

**Zdroj:** `admin-dashboard/tests/test_cert_status_2026_09_08.py`

Modul hlídá potvrzenku o TLS certifikátu. Případy 1–13 volají [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) (jeden přímo [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae)) nad dočasnými soubory potvrzenky z [`_zapis`](#symbol-21ff09fe83566731) nebo ručně zapsanými: rezerva nad prahem a pod ním, vypršení, špatný a chybějící vydavatel, chybějící, zestárlá a nesmyslná potvrzenka a dopočet zbývajících dní ze staré potvrzenky. Případ 14 volá [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), případ 15 čte definici poplachu `ALERTS["cert"]`, případy 16–18 (kontroly skriptů nasazení a kontroly certifikátu) jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód a případy 19–22 vykreslí stránku `/system` přes [`_vykresli_system`](#symbol-b300c4767b5cfd30). Pevný čas je `NOW` = 8. 9. 2026 12:00 UTC; potvrzenky pro stránku z [`_cerstva_potvrzenka`](#symbol-9d17db00003ee9d9) mají razítko od skutečného času. Případy žádají jen vestavěnou fixture `tmp_path`; jménem žádnou fixture z `admin-dashboard/tests/conftest.py` (modul 1) nežádá. Atrapu klienta pro stránku importuje přes `tests.test_server_backup_status_2026_09_02`, který ji importuje z modulu 1. Případy jsou synchronní. Syntetické přihlašovací údaje, tokeny a tajné části adres ze zdroje se na této stránce neopisují. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-2e27afd261ef7162"></a>
#### 1. Čerstvý certifikát s rezervou je v pořádku

**ID:** `SYMBOL-2e27afd261ef7162` · **Funkce:** `65–69` · **Původní název:** `test_cerstvy_certifikat_s_rezervou_je_OK`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) (42 dní, stáří 1 h); [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_OK`, `days_left` 42 a host `glucobite.example`.

**Meze:** Jen tento vstup. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-771a9e9598756850"></a>
#### 2. Práh se ptá, zda selhala automatika

**ID:** `SYMBOL-771a9e9598756850` · **Funkce:** `72–89` · **Původní název:** `test_prah_se_pta_JESTLI_SELHALA_AUTOMATIKA`

**Příprava:** Fixture `tmp_path`; dvě potvrzenky z [`_zapis`](#symbol-21ff09fe83566731) s `days_left` = `CERT_EXPIRY_WARN_DAYS` a o 1 den méně; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Na prahu stav `STATE_OK`; o den méně `STATE_ERROR` s důvodem `expiring_soon`.

**Meze:** Hodnotu prahu (podle docstringu 21 dní) test nečte; obnova certbotu při 30 dnech je tvrzení docstringu. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-eb2a8681612658a3"></a>
#### 3. Vypršelý certifikát je problém

**ID:** `SYMBOL-eb2a8681612658a3` · **Funkce:** `92–96` · **Původní název:** `test_vyprsely_certifikat_je_PROBLEM`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) s 0 dny; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_ERROR`.

**Meze:** Důvod nekontroluje; že skript zápornou hodnotu ořízne na nulu, je tvrzení docstringu. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-0228360a31c1d82f"></a>
#### 4. Self-signed certifikát s desetiletou platností je problém

**ID:** `SYMBOL-0228360a31c1d82f` · **Funkce:** `103–117` · **Původní název:** `test_self_signed_s_desetiletou_platnosti_je_PROBLEM`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) s 3 650 dny a vydavatelem `CN = glucobite-local`; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_ERROR` s důvodem `wrong_issuer`.

**Meze:** Jen tento vydavatel. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3d90621267fd8a5c"></a>
#### 5. Chybějící vydavatel verdikt neshodí ani nepotvrdí

**ID:** `SYMBOL-3d90621267fd8a5c` · **Funkce:** `120–138` · **Původní název:** `test_chybejici_vydavatel_verdikt_NESHODI`

**Příprava:** Fixture `tmp_path`; ručně zapsaná potvrzenka jen s `finished_at` (před 1 h) a 42 dny; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` s důvodem `no_issuer`.

**Meze:** Docstring: do 26. 9. 2026 (V5-D) test požadoval `STATE_OK`, a tím zakotvil chybu. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-f3f439239a65f87c"></a>
#### 6. Chybějící potvrzenka znamená „nevíme“, ne poruchu

**ID:** `SYMBOL-f3f439239a65f87c` · **Funkce:** `145–151` · **Původní název:** `test_chybejici_potvrzenka_je_NEVIME_ne_porucha`

**Příprava:** Fixture `tmp_path`; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s neexistujícím souborem a `NOW`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` a neprázdné pole `path`.

**Meze:** Hodnotu cesty nekontroluje. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-003f7d9efd58667c"></a>
#### 7. Stará potvrzenka znamená „nevíme“

**ID:** `SYMBOL-003f7d9efd58667c` · **Funkce:** `154–177` · **Původní název:** `test_stara_potvrzenka_je_NEVIME`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) (42 dní) se stářím `CERT_STATUS_STALE_AFTER_HOURS` + 1 h; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` s důvodem `stale`; popisek důvodu neobsahuje `NAS` a obsahuje `cron`.

**Meze:** Docstring: první verze testu měla `!=` a pustila chybu, kdy zestárlá potvrzenka budila poplach. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-fcaf0beb5ad70846"></a>
#### 8. Stará potvrzenka neumlčí docházející certifikát

**ID:** `SYMBOL-fcaf0beb5ad70846` · **Funkce:** `180–199` · **Původní název:** `test_stara_potvrzenka_NEUMLCI_dochazejici_certifikat`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) s 25 dny a stářím 240 h (10 dní); [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_ERROR` s důvodem `expiring_soon_stale`, `days_left_extrapolated` 15 a popisek důvodu malými písmeny obsahuje `dopoč`.

**Meze:** Předpokládá, že 240 h je nad mezí stáří potvrzenky; mez z politiky test nečte. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-74b37fcf38dd8757"></a>
#### 9. Dopočet umí jen podstřelit

**ID:** `SYMBOL-74b37fcf38dd8757` · **Funkce:** `202–213` · **Původní název:** `test_dopocet_umi_jen_PODSTRELIT`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) se 42 dny a stářím 120 h (5 dní); [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** `days_left_extrapolated` je 37 (a menší než 42) a stav `STATE_UNKNOWN`.

**Meze:** Že dopočet nikdy nejde nahoru, dokládá jen tento jeden vstup. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-3492d6f4d55f2385"></a>
#### 10. Zestárlý vydavatel se neposuzuje

**ID:** `SYMBOL-3492d6f4d55f2385` · **Funkce:** `216–232` · **Původní název:** `test_zestarly_vydavatel_se_NEPOSUZUJE`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) s 90 dny, stářím 120 h a vydavatelem `CN = glucobite-local`; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Stav `STATE_UNKNOWN` a důvod není `wrong_issuer`.

**Meze:** Konkrétní důvod nekontroluje. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-db8ebc29b3764a1a"></a>
#### 11. `read_status` neztratí předmět ani u zdravého stavu

**ID:** `SYMBOL-db8ebc29b3764a1a` · **Funkce:** `235–263` · **Původní název:** `test_read_status_neztrati_subject_ani_u_zdraveho_stavu`

**Příprava:** Fixture `tmp_path`; ručně zapsaná potvrzenka záloh (razítko před 1 h, 1 B databáze i nahraných souborů); [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae) (import uvnitř případu) s mezí stáří 48 h, `NOW` a předmětem `kontrola certifikátu`.

**Požadovaný assert contract:** Stav `STATE_OK`; popisek důvodu obsahuje `kontrola certifikátu` a neobsahuje `kopie`.

**Meze:** Docstring: `read_status` má šest míst návratu a předmět zapomínala jen větev čerstvého stavu; test zkouší jen ji. Vazba: [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-4ce349d482dd9563"></a>
#### 12. Popisek mluví o certifikátu, ne o záloze

**ID:** `SYMBOL-4ce349d482dd9563` · **Funkce:** `266–278` · **Původní název:** `test_popisek_mluvi_o_CERTIFIKATU_ne_o_zaloze`

**Příprava:** Fixture `tmp_path`; potvrzenka z [`_zapis`](#symbol-21ff09fe83566731) s výchozími hodnotami (42 dní, stáří 1 h); [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** Popisek důvodu malými písmeny neobsahuje `kopie` a obsahuje `certifikát`.

**Meze:** Stav nekontroluje. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-9e674977f6703481"></a>
#### 13. Nesmyslný obsah znamená „nevíme“

**ID:** `SYMBOL-9e674977f6703481` · **Funkce:** `281–285` · **Původní název:** `test_nesmyslny_obsah_je_NEVIME`

**Příprava:** Fixture `tmp_path`; týž soubor postupně se čtyřmi obsahy: prázdný text, `{rozbité`, `[]` a objekt jen s hostem; [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) s `NOW`.

**Požadovaný assert contract:** U každého obsahu stav `STATE_UNKNOWN`.

**Meze:** Důvod nekontroluje. Funkce [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) podle zdroje `admin-dashboard/app/backup_status.py` (ř. 709) vždy nejdřív volá [`read_status`](../dohled/provozni-potvrzenky.md#symbol-2ed86ab0c96547ae); proto i vazba na potvrzenky. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-aa8068d64580429d"></a>
#### 14. Snímek nese certifikát vedle záloh

**ID:** `SYMBOL-aa8068d64580429d` · **Funkce:** `292–315` · **Původní název:** `test_snapshot_nese_cert_vedle_zaloh`

**Příprava:** Fixture `tmp_path`; [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) s neexistujícími potvrzenkami zálohy, kopie na NAS a zálohy serveru, potvrzenkou certifikátu z [`_zapis`](#symbol-21ff09fe83566731), neexistujícím souborem úklidu a `NOW`.

**Požadovaný assert contract:** Klíče výsledku jsou přesně `backup`, `backup_nas`, `server_backup`, `cert` a `cleanup`; `cert` má stav `STATE_OK`.

**Meze:** Stavy chybějících potvrzenek nekontroluje. Komentář: od 17. 9. 2026 je klíčů pět a assert přírůstek chytil. `snapshot` podle zdroje (ř. 1049) volá [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e). Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md).

<a id="symbol-50e4d82c401c1c37"></a>
#### 15. Poplach na certifikát existuje a mluví o důsledku

**ID:** `SYMBOL-50e4d82c401c1c37` · **Funkce:** `318–326` · **Původní název:** `test_poplach_na_cert_existuje_a_mluvi_o_DUSLEDKU`

**Příprava:** Tabulka `ALERTS` (import uvnitř případu).

**Požadovaný assert contract:** Klíč `cert` existuje; zpráva malými písmeny obsahuje `certifik` a k tomu `hodinky` nebo `data`.

**Meze:** Podmínka „nebo“ vyhoví i zprávě, která jen obsahuje slovo `data`. Vazba: bez CALC karty (případ kontroluje text definice poplachu).

<a id="symbol-7a6c6ac2e41c9a2b"></a>
#### 16. Přesunuto do soukromé části testu

**ID:** `SYMBOL-7a6c6ac2e41c9a2b` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_redeploy_mountuje_potvrzenku_certifikatu`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_cert_status_2026_09_08.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-3fed368b14054319"></a>
#### 17. Přesunuto do soukromé části testu

**ID:** `SYMBOL-3fed368b14054319` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_potvrzenka_ma_razitko_finished_at`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_cert_status_2026_09_08.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-2c954dd3a1333a65"></a>
#### 18. Přesunuto do soukromé části testu

**ID:** `SYMBOL-2c954dd3a1333a65` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_skript_nesaha_na_klice_ani_env`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `admin-dashboard/tests/test_cert_status_2026_09_08.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-577c207b12d762b7"></a>
#### 19. Stránka `/system` se vykreslí, když potvrzenka existuje

**ID:** `SYMBOL-577c207b12d762b7` · **Funkce:** `407–414` · **Původní název:** `test_system_se_vykresli_kdyz_potvrzenka_EXISTUJE`

**Příprava:** Fixture `tmp_path`; HTML z [`_vykresli_system`](#symbol-b300c4767b5cfd30) s potvrzenkou z [`_cerstva_potvrzenka`](#symbol-9d17db00003ee9d9) (42 dní).

**Požadovaný assert contract:** HTML obsahuje `TLS certifikát` a celý text hodnoty `42 dnů (práh N)`, kde N je `CERT_EXPIRY_WARN_DAYS`.

**Meze:** Komentář: hledá se celá hodnota, protože samotné číslo prahu je i v nápovědě. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-d238ac34d04016af"></a>
#### 20. Stránka `/system` se vykreslí i bez potvrzenky

**ID:** `SYMBOL-d238ac34d04016af` · **Funkce:** `417–420` · **Původní název:** `test_system_se_vykresli_i_bez_potvrzenky`

**Příprava:** Fixture `tmp_path`; HTML z [`_vykresli_system`](#symbol-b300c4767b5cfd30) bez souboru potvrzenky certifikátu.

**Požadovaný assert contract:** HTML obsahuje `TLS certifikát`.

**Meze:** Stav karty nekontroluje. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Případ jejich výsledek nekontroluje. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-ad48c2b87387da3d"></a>
#### 21. Zdravý certifikát se nevydává za dopočet

**ID:** `SYMBOL-ad48c2b87387da3d` · **Funkce:** `423–432` · **Původní název:** `test_zdravy_certifikat_se_NEVYDAVA_za_dopocet`

**Příprava:** Fixture `tmp_path`; HTML z [`_vykresli_system`](#symbol-b300c4767b5cfd30) s čerstvou potvrzenkou z [`_cerstva_potvrzenka`](#symbol-9d17db00003ee9d9).

**Požadovaný assert contract:** HTML neobsahuje text hodnoty `DOPOČET ze zestárlé kontroly` (konstanta `_DOPOCET_MARKER`).

**Meze:** Komentář: samotné slovo „DOPOČET“ je i v nápovědě, proto se hledá celý text hodnoty. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

<a id="symbol-880eeb5423e0d317"></a>
#### 22. Zestárlá potvrzenka se na stránce přizná

**ID:** `SYMBOL-880eeb5423e0d317` · **Funkce:** `435–447` · **Původní název:** `test_zestarla_potvrzenka_se_na_strance_PRIZNA`

**Příprava:** Fixture `tmp_path`; HTML z [`_vykresli_system`](#symbol-b300c4767b5cfd30) s potvrzenkou z [`_cerstva_potvrzenka`](#symbol-9d17db00003ee9d9) s razítkem před 144 h (6 dní) a 30 dny.

**Požadovaný assert contract:** HTML obsahuje `DOPOČET ze zestárlé kontroly` a `24 dnů` (podle komentáře 30 naměřených minus 6 dní stáří).

**Meze:** `24 dnů` hledá jako podřetězec celé stránky. Obsluha `/system` podle zdroje `admin-dashboard/app/main.py` (ř. 718 a 724) volá [`_backup_files`](../dohled/hlavni-web.md#symbol-bebf8cb741cdd5b4) (přes [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9) čtení potvrzenek včetně certifikátu) a [`read_test_gate_status`](../dohled/provozni-potvrzenky.md#symbol-ed819cb464a7bc40) a šablona `system.html` (ř. 28) volá [`outcome_summary`](../dohled/pravidla.md#symbol-71d1a08b98d6a6f3); proto vazby na čtyři karty. Vazba: [CALC-DASHBOARD-CERTIFICATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-RECEIPTS](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-TEST-GATE](../../technika/dohled-provozni-potvrzenky.md), [CALC-DASHBOARD-OUTCOME-DISPLAY](../../technika/dohled-pravidla.md).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-cert-status-2026-09-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_cert_status_2026_09_08.py` · **Umístění:** `1–452` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (8. 9. 2026): potvrzenka o TLS certifikátu; Garmin Connect Mobile odmítne server bez platného veřejného certifikátu a po expiraci by data tiše přestala chodit. `scripts/check-cert-expiry.sh` se podle docstringu ptá zvenku přes `openssl s_client`, protože soubor na disku by po obnově mohl lhát. Dvě pasti: počet dní nestačí (self-signed certifikát s platností 10 let) a stará potvrzenka neznamená propadlý certifikát. Docstring končí větou, že modul nepoužívá databázi ani síť, jen dočasné soubory. Platí kód: případy 19–22 spouštějí aplikaci v `TestClient`, nejde tedy jen o dočasné soubory; případy 16–18 jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Importuje `datetime`, `timedelta` a `timezone`, `Path`, `json`, z `app.backup_status` `STATE_ERROR`, `STATE_OK`, `STATE_UNKNOWN`, [`read_cert_status`](../dohled/provozni-potvrzenky.md#symbol-081d2607d987196e) a [`snapshot`](../dohled/provozni-potvrzenky.md#symbol-79c6ae04ef9192d9), `CERT_EXPIRY_WARN_DAYS` a `CERT_STATUS_STALE_AFTER_HOURS`; od ř. 347 dále `re`, `TestClient`, [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866), [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) a `FakeApiClient` z `tests.test_server_backup_status_2026_09_02` (ten ji importuje z `tests.conftest`, modul 1). Konstanty `NOW` (8. 9. 2026 12:00 UTC), `_KOREN` (adresář `admin-dashboard`) a `_DOPOCET_MARKER` (text `DOPOČET ze zestárlé kontroly`) nemají vlastní identitu. Řádky 491–493 jsou komentář „EOF buffer“.

<a id="symbol-21ff09fe83566731"></a>
#### `_zapis`

**ID:** `SYMBOL-21ff09fe83566731` · **Umístění:** `41–58` · **Role:** pomocná definice

Vstup cesta a jménem `days_left` (výchozí 42), `hodin_stare` (výchozí 1,0 h) a `issuer` (výchozí Let's Encrypt R11). Zapíše JSON potvrzenky: `finished_at` = `NOW` minus stáří (ISO s koncovkou `Z`; komentář: `finished_at`, ne `checked_at`), host `glucobite.example`, `not_after` 21. 10. 2026 03:54:39 GMT, zadané `days_left` a vydavatele a `verify_ok` `True`; vrátí cestu. Podle výskytu jména ve zdroji ho používá 10 z 22 případů modulu (č. 1, 2, 3, 4, 7, 8, 9, 10, 12, 14).

<a id="symbol-b300c4767b5cfd30"></a>
#### `_vykresli_system`

**ID:** `SYMBOL-b300c4767b5cfd30` · **Umístění:** `360–388` · **Role:** pomocná definice

Vstupy `tmp_path` a volitelně soubor potvrzenky certifikátu. Sestaví [`DashboardSettings`](../dohled/konfigurace.md#symbol-331d1dff45768866) (host `testserver`, původ `https://testserver`, cesty potvrzenky zálohy, kopie na NAS a zálohy serveru v `tmp_path`, cesta certifikátu podle vstupu, jinak neexistující `chybi.json`), v kontextu `TestClient` nad [`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5) s novou atrapou [`FakeApiClient`](#symbol-dc57131b715162fe) načte `/login`, vytáhne CSRF token (assert), přihlásí syntetického správce s hlavičkou `Origin` (assert 303) a stáhne `/system`. Ověří stav 200 a vrátí HTML. Podle výskytu jména ve zdroji ho používají 4 z 22 případů modulu (č. 19, 20, 21, 22).

<a id="symbol-9d17db00003ee9d9"></a>
#### `_cerstva_potvrzenka`

**ID:** `SYMBOL-9d17db00003ee9d9` · **Umístění:** `391–404` · **Role:** pomocná definice

Vstup cesta a pojmenované přepisy. Zapíše potvrzenku s razítkem od skutečného aktuálního času UTC (docstring: stránka si čas z testu nebere; bez zlomků sekund), hostem `glucobite.example`, `not_after` 21. 10. 2026, 42 dny, vydavatelem Let's Encrypt R11 a `verify_ok` `True`; přepisy nahradí pole. Vrátí cestu. Podle výskytu jména ve zdroji ho používají 3 z 22 případů modulu (č. 19, 21, 22).

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič, u metod třída (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Jediná vnořená lambda není test case; má původní ID a vlastníka s vlastní kotvou na této stránce. Tear-off registrace (`setUp`, `tearDown` a podobné s tečkovaným argumentem) moduly nemají.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-834b1a427845f8f4"></a>`SYMBOL-834b1a427845f8f4` · 181 | `_watcher.lambda#1`, argument `now` při sestavení `HAAlertWatcher` | [helper modulu 3 `_watcher`](#symbol-2b5196623a3a747c) | Bez vstupů; vrátí pevný čas 2. 9. 2026 03:00 UTC. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „vždy“ nebo „provably gone“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů hledá řetězce v HTML nebo ve zprávě jako podřetězce; přesné umístění na stránce neověřují. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle opravdu volá, u fixture conftestu jen na fixture, kterou žádá jménem.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 194 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť, Home Assistant ani produkční server; skript `live_smoke.py` se nespouštěl. Z produkčního kódu dohledu se kvůli vazbám na výpočetní karty a kvůli tvrzením o volání četla jen tato místa: `admin-dashboard/app/main.py` (`_backup_files` a obsluha `/system`), šablona `system.html` (volání `outcome_summary`), `admin-dashboard/app/backup_status.py` (začátek `read_cert_status` a část `snapshot`), `admin-dashboard/app/alerting.py` (konec čtení záloh bez čtečky a importy) a `admin-dashboard/app/api_client.py` (`get_study_summary`); z cizího testového modulu `test_server_backup_status_2026_09_02.py` jen řádek importu. Ostatní produkční kód, skripty `deploy/redeploy.sh`, `scripts/backup.sh` a `scripts/check-cert-expiry.sh`, soubor `app/static/dashboard.js` a dokumenty zmíněné v docstringech se zde nečetly; odkazy vedou na přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
