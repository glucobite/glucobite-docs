# Testy backendu: Garmin widget, oprávnění Health Connect, meze vstupů, integrace, výběr ISF, katalog potravin a lhůta souhlasu

**Vlastník oblasti:** vývoj / serverové testy párování a dávkového příjmu Garmin widgetu, oprávnění Health Connect v tepu a dohledu, deduplikace tepu, tvrdých mezí vstupů, integrací Oura, Garmin a Health Connect, výběru ISF v návrhu dávky, katalogu potravin, dokladu potvrzení sdílení a lhůty souhlasu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_katalog_potravin_2026_09_2x.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_input_hardening_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_garmin_widget_v2_2026_08.py` | `af8a4c0e4ccd4d381453d6e5f517d317c33ddf3cca26fdee69d468029fd72660` | 1205 |
| `backend/tests/test_hc_opravneni_nevime_2026_09_22.py` | `bc8585fb74150ee4a4dc178b4cd60ee396700173c38cb21f28f07c372764b377` | 145 |
| `backend/tests/test_health_connect_dedup_aud8_042.py` | `d892b9cb7225eb86bc483a9286aaeecfd7d0abf64eca269e5705abca389eca8e` | 367 |
| `backend/tests/test_heartbeat_hc_permissions_2026_09_21b.py` | `74dd4e9701c8aa2f1f4cd35596168cf74040b72e94c3ac07eeeb2f7e2b39875d` | 310 |
| `backend/tests/test_input_hardening_2026_08.py` | `682490591184be8dac73258f1f7d26b3ba855c3582296d531896a847ee016df7` | 400 |
| `backend/tests/test_integrace_v4_2026_09_2x.py` | `62da2dee2ef7c48f875e355864006937d5215d091274495b323f1dc061d5f124` | 712 |
| `backend/tests/test_isf_vyber_blok_2026_09_2x.py` | `70cc8ecfadae3ef1347cc724c1fdf95c164e470aa2f74f9587c8095c03dd8e5e` | 493 |
| `backend/tests/test_katalog_potravin_2026_09_2x.py` | `7b2ab2156f4fa332604c3cee1d0607d43d09f7cf7e8f1c38f7422392f560421d` | 536 |
| `backend/tests/test_kdo_potvrdil_sdileni_2026_09_23.py` | `4adf3cd098b6f2537d90074dae34abb2b6640ea9ea9b639d529730dbdd970612` | 197 |
| `backend/tests/test_lhuta_se_neda_zamlcet_2026_09_19.py` | `68930f27c70dd5e6a6b74ffe7b197c505eef306ff9f0260b05b072c3263fcea7` | 392 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Párování Garmin](../backend/garmin-parovani.md) · [Přenos Garmin CIQ](../backend/garmin-ciq-prenos.md) · [Dohled pacientů](../backend/dohled-pacientu.md) · [ISF](../backend/isf.md) · [Hledání potravin](../backend/potraviny-hledani.md) · [Lhůta souhlasu](../backend/souhlasy-lhuta.md) · [Conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md)

Deset serverových testových modulů z let 2026 (srpen až září) hlídá deset nesouvisejících oblastí backendu: párovací kód, revokaci tokenů a dávkový příjem Garmin widgetu, třístavové oprávnění Health Connect v tepu telefonu a v dohledu, deduplikaci tepové křivky Health Connect, tvrdé meze vstupů, integrace Oura, Garmin a Health Connect, výběr ISF a strop aktivního inzulinu v návrhu dávky, katalog potravin, doklad o verzi klienta u potvrzení sdílení a lhůtu na potvrzení souhlasu. Část případů volá produkční funkce nad atrapami nebo nad SQLite v paměti, část jde přes skutečnou databázi fixture z `conftest.py` a část čte jen text zdroje (`inspect.getsource`, `ast`, čtení souboru). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o chování serveru

Testy nedokládají, že je celý server bezpečný, že návrh dávky je klinicky vhodný ani že integrace s poskytovateli fungují v provozu. Dokládají jen konkrétní výsledky funkcí nad jejich syntetickými daty, případně text zdroje. Příklady:

- [Modul 1, případ 9](#symbol-2a58d2f60d30dfd2): neexistující, použitý a prošlý párovací kód vrátí z endpointu stejnou chybu `400 invalid_code`.
- [Modul 1, případ 36](#symbol-d5f0f81df3a666d6): opakovaně odeslaná dávka z hodinek se započítá jako 4 duplicity a v tabulce zůstanou 4 řádky.
- [Modul 2, případ 2](#symbol-2807ccacf432b376): verze 1.9.0 a další starší než 1.12.0 nejsou brané jako appka, která umí poslat pole oprávnění (číselné, ne textové porovnání).
- [Modul 3, případ 1](#symbol-41cbb73263d97b63): čtyři tepové body s různým časem zůstanou čtyři; deduplikace slučuje jen shodný okamžik.
- [Modul 4, případ 10](#symbol-b6d77045e54beeb2): chybějící oprávnění Health Connect v tepu (`None`) nedá nález a stav zůstane `ok`.
- [Modul 5, případ 11](#symbol-8e7a45766488e3f2): těla požadavků aplikace (víc než 20) nepřijmou NaN ani nekonečno, kromě dvou polí kalkulačky s vlastním validátorem.
- [Modul 6, případ 8](#symbol-cc70748802b97925): hlídač Oury ohlásí `wearables.oura.ingest_stale` na 8. tiku po 6 h, i když se pokaždé zapsalo 7 řádků.
- [Modul 7, případ 5](#symbol-b15f6c91ac7b7808): noční ISF 1,23 by dal korekci 4,9 U, návrh ale vezme celodenní 1,5 a korekce je 4,0 U.
- [Modul 8, případ 1](#symbol-e78332508038dda4): sken jogurtu B se stejným názvem nepřepíše sacharidy jogurtu A.
- [Modul 9, případ 5](#symbol-397bd0ea8588e103): verze klienta bez potvrzení sdílení se nezapíše.
- [Modul 10, případ 1](#symbol-2f5e8f0a42ab5b51): při vypnuté variantě C je přehled lhůty prázdný a na databázi se nesáhne.

Část případů je čtení zdroje: hledá v textu produkční funkce nebo souboru konkrétní řetězec, nikoli chování za běhu; meze to u nich uvádějí. Citlivé hodnoty (syntetická hesla, klíče, připojovací řetězce a e-maily atrap) a dokumentační adresy IP se na stránce neopisují.

V souborech je 392 evidovaných identit: 228 terminálních test cases, 144 vlastních pomocných definic (64 funkcí, fixture a tříd nejvyšší úrovně, 51 metod tříd a 29 pojmenovaných vnořených funkcí a tříd), 10 lambd vedených jako vnořené callbacky (8 v pomocných definicích a 2 v případech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (u hodinek také mg/dl), inzulin, korekce a strop v jednotkách U, ISF v mmol/l na U, sacharidy v gramech, tep v bpm, čas v sekundách, minutách, hodinách nebo dnech podle testu, HbA1c v % a hmotnost v kg. Čísla v testech jsou syntetická vstupní data nebo očekávané výsledky; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí; případy modulu 7 jen přesně popisuje.

- [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md), [CALC-HC-HR-SAVED-COUNTS](../../technika/health-connect-ingest-cas.md) a [CALC-HC-DAILY-MERGE](../../technika/health-connect-ingest-cas.md) — deduplikace tepové dávky Health Connect, počty uložených bodů a denní souhrn (modul 3).
- [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md) a [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md) — skóre spánku Oura a ranní zátěž z čerstvé noci (modul 6).
- [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md) a [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md) — kotva Health Connect a čerstvost metrik Garmin v dohledu (modul 6).
- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — příznaky konce životnosti a zahřívání senzoru u vstupu CGM (modul 6).
- [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-NOC](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md), [CALC-ISF-MEDIAN](../../medicina/isf.md) a [CALC-ISF-NESOUHLAS](../../medicina/isf.md) — pořadí výběru ISF, noční blok, náhrada 100/TDD, medián a nesouhlas s ruční hodnotou (modul 7).
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md) a [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — korekční složka, strop aktivního inzulinu, výzva k jídlu a historie podání (modul 7).
- [CALC-CATALOG-SUCCESS](../../medicina/statistiky-katalogu.md) — úspěšnost jídla ve statistice katalogu (modul 8).

Případy, které kontrolují párování, tokeny, schéma, migrace, meze vstupů, text zdroje, katalog nebo souhlasy, vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_garmin_widget_v2_2026_08.py`

**Zdroj:** `backend/tests/test_garmin_widget_v2_2026_08.py`

Serverový modul z 26.–28. 8. 2026 hlídá Garmin widget v2: osmiznakový párovací kód (abeceda, náhodnost, normalizace, jen hash v databázi, jednorázovost, jedna chyba pro všechny špatné kódy, maskovaný e-mail), rate limit endpointu `/pair`, evidenci a odvolání device tokenů, dávkový příjem vzorků (validace, idempotence, kurzor, zrcadlení do starší tabulky), endpoint `/latest` po regresi „zůstaly jen kroky“, jednotku, trend a čerstvost pro `/current` a starší endpoint `/data`. Databázi nahrazuje vlastní fixture [`db`](#symbol-f33630b02d5781e1) (SQLite v paměti), která přebíjí stejnojmennou fixture z `conftest.py`; no-op fixture [`setup_schema`](#symbol-7725a6f0fb8e3c58) přebíjí [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367). Docstring uvádí běh s volbou `--noconftest` a syntetické proměnné prostředí; jejich hodnoty se neopisují. Modulová konstanta `NOW` je odvozená od skutečného času minus 30 minut, konstanty `LIBRE` a `DEXCOM` jsou ID zdrojů. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-c213d1961611740d"></a>
#### 1. Abeceda párovacího kódu nemá matoucí znaky

**ID:** `SYMBOL-c213d1961611740d` · **Funkce:** `134–142` · **Původní název:** `test_code_alphabet_has_no_confusable_characters`

**Příprava:** Čte konstanty `gps.CODE_ALPHABET` a `gps.CODE_LENGTH` modulu `services.garmin_pair_service`.

**Požadovaný assert contract:** Žádný ze znaků `0`, `O`, `1`, `I`, `L` není v abecedě; abeceda má 31 znaků, všechny různé, a `CODE_LENGTH` je 8.

**Meze:** Komentář o velikosti prostoru (31 na osmou, asi 8,5·10¹¹) je výklad autora; test kontroluje jen délky a znaky. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-be7b2576bc32604f"></a>
#### 2. Vygenerované kódy se neopakují a jsou z povolené abecedy

**ID:** `SYMBOL-be7b2576bc32604f` · **Funkce:** `145–151` · **Původní název:** `test_generated_codes_are_unpredictable`

**Příprava:** 50 volání [`generate_code`](../backend/garmin-parovani.md#symbol-fbae799d141cbae6).

**Požadovaný assert contract:** Množina kódů má víc než 45 prvků; každý kód má délku `CODE_LENGTH` a jen znaky z `CODE_ALPHABET`.

**Meze:** Jde o statistickou kontrolu na 50 vzorcích, ne o důkaz kryptografické náhodnosti. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-9b0661985f63b93a"></a>
#### 3. Normalizace kódu odpustí malá písmena, mezery a oddělovače

**ID:** `SYMBOL-9b0661985f63b93a` · **Funkce:** `155–158` · **Dekorátor:** ř. 154 · **Původní název:** `test_code_normalization_forgives_how_the_user_typed_it`

**Příprava:** Parametrizace `typed`: čtyři zápisy téhož kódu (malá písmena s pomlčkou, mezera uprostřed, mezery na okrajích, podtržítko), tedy 4 instance.

**Požadovaný assert contract:** [`normalize_code`](../backend/garmin-parovani.md#symbol-6e52ad3f2e5454d2) vrátí `K7M4P2XQ` a [`hash_code`](../backend/garmin-parovani.md#symbol-c4338c3246a5bf03) zápisu se rovná hashi `K7M4P2XQ`.

**Meze:** Jen čtyři vyjmenované tvary; jiné oddělovače test nezkouší. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-98d1fd46e1a10f05"></a>
#### 4. V databázi je jen SHA-256 hash kódu

**ID:** `SYMBOL-98d1fd46e1a10f05` · **Funkce:** `161–168` · **Původní název:** `test_plaintext_code_is_never_stored`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); [`create_code`](../backend/garmin-parovani.md#symbol-32d454e92bea25c2) pro uživatele 7.

**Požadovaný assert contract:** Uložený `code_hash` se liší od kódu, rovná se `gps.hash_code(code)`, má 64 znaků a vrácené TTL je 600 s.

**Meze:** Kontroluje jen sloupec `code_hash` jednoho řádku. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-019a0139ea9101a9"></a>
#### 5. Párovací kód lze uplatnit jen jednou

**ID:** `SYMBOL-019a0139ea9101a9` · **Funkce:** `171–175` · **Původní název:** `test_code_is_single_use`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); kód pro uživatele 42.

**Požadovaný assert contract:** První [`consume_code`](../backend/garmin-parovani.md#symbol-3b742a38569bf592) vrátí 42, druhé `None`.

**Meze:** Souběžné uplatnění test nezkouší. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-b444ac7ae16f5e60"></a>
#### 6. Prošlý kód je odmítnut a řádek zmizí

**ID:** `SYMBOL-b444ac7ae16f5e60` · **Funkce:** `178–186` · **Původní název:** `test_expired_code_is_rejected_and_removed`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); kód pro uživatele 5, `expires_at` se nastaví o 1 s do minulosti.

**Požadovaný assert contract:** `consume_code` vrátí `None` a v tabulce `GarminPairCode` nezůstane žádný řádek.

**Meze:** Platnost se posouvá přímo v řádku, ne čekáním na TTL. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-a48221206cc15986"></a>
#### 7. Podvržený nebo pokažený kód neprojde

**ID:** `SYMBOL-a48221206cc15986` · **Funkce:** `190–193` · **Dekorátor:** ř. 189 · **Původní název:** `test_unknown_or_malformed_codes_are_rejected`

**Příprava:** Parametrizace `bogus`: prázdný řetězec, mezery, krátký, dlouhý a otazníky, tedy 5 instancí. Předem se vydá platný kód pro uživatele 1.

**Požadovaný assert contract:** `consume_code(db, bogus)` vrátí `None`.

**Meze:** Platný kód se po případu neuplatňuje; test nekontroluje, zda zůstal platný. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-115f61c1f002d25e"></a>
#### 8. Nový kód zneplatní předchozí

**ID:** `SYMBOL-115f61c1f002d25e` · **Funkce:** `196–202` · **Původní název:** `test_issuing_a_new_code_invalidates_the_previous_one`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); dva kódy za sebou pro uživatele 9.

**Požadovaný assert contract:** První kód vrátí `None`, druhý 9.

**Meze:** Kontroluje jen dvojici kódů jednoho uživatele. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-2a58d2f60d30dfd2"></a>
#### 9. Neexistující, použitý a prošlý kód mají stejnou chybu

**ID:** `SYMBOL-2a58d2f60d30dfd2` · **Funkce:** `205–239` · **Původní název:** `test_one_error_message_for_every_bad_code_reason`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); tři kódy: nikdy nevydaný, už uplatněný a prošlý (posunutý `expires_at`). Volá se [`pair_device`](../backend/garmin-parovani.md#symbol-b9ae1ae276870619) s `PairRequest` a zařízením testu.

**Požadovaný assert contract:** Pro všechny tři kódy endpoint vyhodí `HTTPException` a seznam dvojic (status, detail) je třikrát `(400, "invalid_code")`.

**Meze:** Rate limit se zde neuplatní (volá se funkce endpointu přímo). Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-40fa90231c085ae7"></a>
#### 10. Nápověda uživatele neprozradí celý e-mail

**ID:** `SYMBOL-40fa90231c085ae7` · **Funkce:** `253–260` · **Dekorátor:** ř. 242–252 · **Původní název:** `test_user_hint_never_leaks_the_whole_email`

**Příprava:** Parametrizace `(email, expected)`: dva e-maily atrap (hodnoty se neopisují), prázdný řetězec, `None`, text bez zavináče a `@nic`, tedy 6 instancí.

**Požadovaný assert contract:** [`mask_email`](../backend/garmin-parovani.md#symbol-9b0fc9e0f51d02fd) vrátí očekávaný tvar (u e-mailu první znak, `***` a doména, jinak `***`); je-li lokální část delší než 1 znak, v nápovědě není.

**Meze:** Domény atrap a přesné očekávané hodnoty se zde neopisují. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-33099ffe213a5153"></a>
#### 11. Párovací endpoint má limit pokusů na IP

**ID:** `SYMBOL-33099ffe213a5153` · **Funkce:** `288–300` · **Původní název:** `test_pair_endpoint_is_rate_limited`

**Příprava:** Fixture [`_limiter_on`](#symbol-3f9f72410f32ecc7); požadavek [`_FakeRequest`](#symbol-411ab52d8abaf396) s výchozí dokumentační adresou IP.

**Požadovaný assert contract:** Pět volání [`garmin_pair_rate_limit`](../backend/bezpecnost-zaklad.md#symbol-388d1de30697129d) projde, šesté vyhodí `HTTPException` se statusem 429.

**Meze:** Docstring uvádí okno 15 minut; délku okna test neověřuje, jen počet pokusů. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-4ed0b29678a35ca8"></a>
#### 12. Vyčerpaný limit jedné IP neblokuje jinou

**ID:** `SYMBOL-4ed0b29678a35ca8` · **Funkce:** `303–311` · **Původní název:** `test_rate_limit_is_per_ip_not_global`

**Příprava:** Fixture [`_limiter_on`](#symbol-3f9f72410f32ecc7); dva požadavky [`_FakeRequest`](#symbol-411ab52d8abaf396) s různými dokumentačními adresami IP.

**Požadovaný assert contract:** Po pěti voláních první adresy šesté vyhodí `HTTPException`; volání z druhé adresy projde bez výjimky.

**Meze:** Status chyby první adresy se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje párovací kód, jeho uložení a odezvu endpointu, ne glykemický výpočet).

<a id="symbol-bf3ded4ac5c2bafb"></a>
#### 13. Limit je zadrátovaný v závislostech endpointu `/pair`

**ID:** `SYMBOL-bf3ded4ac5c2bafb` · **Funkce:** `314–329` · **Původní název:** `test_pair_endpoint_declares_the_rate_limit_dependency`

**Příprava:** Čte zdroj modulu `routers.garmin_ciq` (`inspect.getsource`) a routu s cestou `/garmin-ciq/pair`.

**Požadovaný assert contract:** Zdroj obsahuje `garmin_pair_rate_limit` a jména funkcí v `route.dependant.dependencies` ho obsahují.

**Meze:** Funkčnost limitu zde neověřuje; to dělají případy 11 a 12. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-e40ad5e2d3a0f55c"></a>
#### 14. Odvolaný device token přestane platit

**ID:** `SYMBOL-e40ad5e2d3a0f55c` · **Funkce:** `336–349` · **Původní název:** `test_revoked_token_is_rejected`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); [`register_issued_token`](../backend/autentizace.md#symbol-99873581de0c8283) s novým `jti` pro uživatele 1, payload s `device_type` `garmin_ciq` a tímto `jti`.

**Požadovaný assert contract:** [`assert_not_revoked`](../backend/autentizace.md#symbol-c295d4fc7ef709ca) nejdřív projde; [`revoke`](../backend/autentizace.md#symbol-c141b725df7d2738) tokenu 1 vrátí `True` a další kontrola vyhodí `DeviceTokenRevoked`.

**Meze:** ID tokenu 1 je předpoklad prázdné SQLite tabulky. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-b121b539a5789f58"></a>
#### 15. Neznámé `jti` se odmítne

**ID:** `SYMBOL-b121b539a5789f58` · **Funkce:** `352–360` · **Původní název:** `test_unknown_jti_is_rejected`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1) bez evidence; payload s `jti`, které nebylo vydáno.

**Požadovaný assert contract:** `assert_not_revoked` vyhodí `DeviceTokenRevoked`.

**Meze:** Kontroluje jen jeden neznámý identifikátor. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-ce1d8f01d17a47f4"></a>
#### 16. Starší token bez `jti` dál funguje

**ID:** `SYMBOL-ce1d8f01d17a47f4` · **Funkce:** `363–366` · **Původní název:** `test_legacy_token_without_jti_still_works`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); payload bez `jti`.

**Požadovaný assert contract:** `assert_not_revoked` nevyhodí výjimku.

**Meze:** Jiný výsledek než nepřítomnost výjimky se nekontroluje. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-3bb9fb0fcf4380ea"></a>
#### 17. Chybějící tabulka tokenů nezastaví příjem

**ID:** `SYMBOL-3bb9fb0fcf4380ea` · **Funkce:** `369–378` · **Původní název:** `test_missing_table_fails_open`

**Příprava:** Vnořená atrapa [`test_missing_table_fails_open._BrokenDb`](#symbol-89ca563f9141e815) vyhazuje při `execute` chybu chybějící relace `device_tokens`.

**Požadovaný assert contract:** `assert_not_revoked` s touto atrapou a payloadem s `jti` nevyhodí výjimku.

**Meze:** Fixture [`db`](#symbol-f33630b02d5781e1) je v argumentech, případ ji ale nepoužívá. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-2911ff36287166cb"></a>
#### 18. Cizí token nejde odvolat

**ID:** `SYMBOL-2911ff36287166cb` · **Funkce:** `381–388` · **Původní název:** `test_cannot_revoke_someone_elses_device`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); token uživatele 1.

**Požadovaný assert contract:** `revoke` za uživatele 999 a token 1 vrátí `False` a `revoked_at` tokenu zůstane `None`.

**Meze:** Kontroluje jen jeden řádek. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-97c274bc26ec69a9"></a>
#### 19. Řádek tokenu nenese tajemství

**ID:** `SYMBOL-97c274bc26ec69a9` · **Funkce:** `391–402` · **Původní název:** `test_device_token_row_stores_no_secret`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); registrace tokenu s `device_id` a modelem hodinek.

**Požadovaný assert contract:** Sloupce tabulky nezahrnují `token`, `token_hash`, `secret` ani `jwt`; řádek má uložené `jti` a `revoked_at` je `None`.

**Meze:** Kontroluje jen jména čtyř sloupců. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-fb9e525d1ab457b8"></a>
#### 20. Hromadné odvolání tokenů uživatele

**ID:** `SYMBOL-fb9e525d1ab457b8` · **Funkce:** `405–418` · **Původní název:** `test_revoke_all_for_user`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); tři tokeny uživatele 4 a jeden uživatele 5.

**Požadovaný assert contract:** [`revoke_all_for_user`](../backend/autentizace.md#symbol-faa60a2cc3ce27f5) pro uživatele 4 vrátí 3 a tokeny uživatele 5 mají `revoked_at` `None`.

**Meze:** Že jsou tokeny uživatele 4 opravdu odvolané, kontroluje jen návratová hodnota. Vazba: bez CALC karty (případ kontroluje evidenci a odvolání tokenů zařízení).

<a id="symbol-2775500b8ae99e54"></a>
#### 21. Ověření tokenu volá kontrolu odvolání

**ID:** `SYMBOL-2775500b8ae99e54` · **Funkce:** `421–429` · **Původní název:** `test_auth_service_checks_revocation_for_device_tokens`

**Příprava:** Čte zdroj `AuthService.get_current_user_from_token` (`inspect.getsource`).

**Požadovaný assert contract:** Zdroj obsahuje `assert_not_revoked` i `DeviceTokenRevoked`.

**Meze:** Textová kontrola, ne běh ověření. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-2dc269faf813b1c6"></a>
#### 22. Vydaný device token nese `jti`

**ID:** `SYMBOL-2dc269faf813b1c6` · **Funkce:** `432–440` · **Původní název:** `test_issued_device_token_carries_a_jti`

**Příprava:** Čte zdroj `routers.auth.create_device_token`.

**Požadovaný assert contract:** Zdroj obsahuje `"jti": jti` a `register_issued_token`.

**Meze:** Textová kontrola, ne vydání tokenu. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-974add7e35032244"></a>
#### 23. Klidový tep se přijímá, ale nezrcadlí

**ID:** `SYMBOL-974add7e35032244` · **Funkce:** `454–467` · **Původní název:** `test_resting_heart_rate_is_accepted_but_never_mirrored`

**Příprava:** Čte konstanty `garmin_ciq.BATCH_METRICS` a `_MIRROR_COLUMNS`.

**Požadovaný assert contract:** `resting_heart_rate` je v `BATCH_METRICS` a není v `_MIRROR_COLUMNS`.

**Meze:** Docstring popisuje nález B2 a dřívější chybný trend; ten test neověřuje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-f2e9856567f4ebb2"></a>
#### 24. Seznam přijímaných metrik odpovídá kontraktu

**ID:** `SYMBOL-f2e9856567f4ebb2` · **Funkce:** `470–483` · **Původní název:** `test_accepted_metrics_match_the_contract`

**Příprava:** Čte `garmin_ciq.BATCH_METRICS`.

**Požadovaný assert contract:** Množina je přesně 11 metrik (`heart_rate`, `stress`, `body_battery`, `steps`, `calories`, `distance`, `floors`, `active_minutes`, `respiration`, `spo2`, `resting_heart_rate`) a neobsahuje `sleep`, `skin_temp` ani `hrv`.

**Meze:** Pořadí seznamu se nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-58d7dead2694c160"></a>
#### 25. Server přijímá metriky, které posílá zdroj widgetu

**ID:** `SYMBOL-58d7dead2694c160` · **Funkce:** `486–511` · **Původní název:** `test_server_accepts_every_metric_the_watch_can_send`

**Příprava:** Čte soubor `garmin-widget/GlucoBiteWidget/source/GlucoBiteCursors.mc` (cesta odvozená od umístění testu), vyřízne blok `const METRICS = [` až `]` a vytáhne řetězce regulárním výrazem. Když soubor chybí, případ se přeskočí (`pytest.skip`).

**Požadovaný assert contract:** Seznam metrik hodinek není prázdný a žádná z nich nechybí v `garmin_ciq.BATCH_METRICS`.

**Meze:** Opačný směr (metrika serveru, kterou hodinky neposílají) se nekontroluje; obsah souboru widgetu se zde nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-5a826fce8d61f345"></a>
#### 26. Zrcadlené sloupce existují ve starší tabulce

**ID:** `SYMBOL-5a826fce8d61f345` · **Funkce:** `514–522` · **Původní název:** `test_mirrored_columns_exist_on_the_legacy_table`

**Příprava:** Čte `_MIRROR_COLUMNS`, `REALTIME_COLUMNS` a sloupce modelu `GarminRealtimeReading`.

**Požadovaný assert contract:** Hodnoty `_MIRROR_COLUMNS` jsou podmnožinou `REALTIME_COLUMNS` a ty podmnožinou sloupců tabulky.

**Meze:** Kontrola konstant a modelu, ne zápisu. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-0701723f822316b3"></a>
#### 27. Meze dávky odpovídají kontraktu

**ID:** `SYMBOL-0701723f822316b3` · **Funkce:** `525–527` · **Původní název:** `test_batch_limits_match_the_contract`

**Příprava:** Čte konstanty `garmin_ciq`.

**Požadovaný assert contract:** `MAX_SAMPLES_PER_BATCH` je 200 a `MAX_SAMPLE_AGE` 48 h.

**Meze:** Bez docstringu; `MAX_CLOCK_SKEW` se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-d82b5fff5d720fa9"></a>
#### 28. Vzorek starší než 48 h se odmítne jako starý

**ID:** `SYMBOL-d82b5fff5d720fa9` · **Funkce:** `530–548` · **Původní název:** `test_samples_older_than_48h_are_rejected_as_stale`

**Příprava:** Dva vzorky tepu: `NOW` minus 49 h (70 bpm) a minus 47 h (71 bpm); meze z [`_bounds`](#symbol-3969afe4f634f95f).

**Požadovaný assert contract:** [`parse_batch_metrics`](../backend/garmin-ciq-prenos.md#symbol-577b16d40838a9cf) vrátí `rejected == {"stale_sample": 1}` a jeden přijatý vzorek.

**Meze:** Okno se počítá od modulového `NOW`, ne od pevného data. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-3f31b000fab40581"></a>
#### 29. Vzorek z budoucnosti se odmítne

**ID:** `SYMBOL-3f31b000fab40581` · **Funkce:** `551–561` · **Původní název:** `test_samples_from_the_future_are_rejected`

**Příprava:** Jeden vzorek tepu `NOW` plus 2 h; meze z [`_bounds`](#symbol-3969afe4f634f95f).

**Požadovaný assert contract:** `parse_batch_metrics` vrátí `rejected == {"future_sample": 1}`.

**Meze:** Mez `MAX_CLOCK_SKEW` sama se nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-36a29010997dc8af"></a>
#### 30. Neznámá metrika neshodí celou dávku

**ID:** `SYMBOL-36a29010997dc8af` · **Funkce:** `564–577` · **Původní název:** `test_unknown_metric_does_not_break_the_whole_batch`

**Příprava:** Dávka s tepem a neznámou metrikou `teleportation`.

**Požadovaný assert contract:** Výsledek má přijaté vzorky a `rejected == {"unknown_metric": 1}`.

**Meze:** Opakování odeslání dávky, o kterém mluví docstring, se zde nezkouší. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-75dbbae0075cf8e1"></a>
#### 31. Nesmyslné hodnoty se zahodí

**ID:** `SYMBOL-75dbbae0075cf8e1` · **Funkce:** `588–593` · **Dekorátor:** ř. 580–587 · **Původní název:** `test_implausible_values_are_dropped`

**Příprava:** Parametrizace `(metric, value, ok)`: tep 70 a 400, SpO2 97 a 5, stres 40 a 900, tedy 6 instancí.

**Požadovaný assert contract:** Přijato je, právě když `ok`; `out_of_range` je v `rejected`, právě když není `ok`.

**Meze:** Přesné meze rozsahu se nekontrolují, jen šest vyjmenovaných hodnot. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-e9e2b97de2489a72"></a>
#### 32. Pokažený vzorek se počítá, dávka nespadne

**ID:** `SYMBOL-e9e2b97de2489a72` · **Funkce:** `599–603` · **Dekorátor:** ř. 596–598 · **Původní název:** `test_malformed_samples_are_counted_not_fatal`

**Příprava:** Parametrizace `sample`: jednoprvkový seznam, trojprvkový seznam, řetězec, dvojice řetězců a `None`, tedy 5 instancí.

**Požadovaný assert contract:** `rejected == {"malformed": 1}`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-f2635f9aff305c8c"></a>
#### 33. Metrika, která není seznam, dávku neshodí

**ID:** `SYMBOL-f2635f9aff305c8c` · **Funkce:** `606–611` · **Původní název:** `test_metric_that_is_not_a_list_is_survivable`

**Příprava:** `{"heart_rate": 72}` místo seznamu.

**Požadovaný assert contract:** `rejected == {"malformed": 1}`.

**Meze:** Jen jedna metrika. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-1e86ffaea3698934"></a>
#### 34. Jeden pokažený vzorek neshodí dávku ani při validaci modelu

**ID:** `SYMBOL-1e86ffaea3698934` · **Funkce:** `615–640` · **Dekorátor:** ř. 614 · **Původní název:** `test_one_bad_sample_never_kills_the_whole_batch`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Dávka jde přes `BatchRequest(**payload)` do [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) s [`_Ctx`](#symbol-b00534697a2a2f2b): tep dva dobré a jeden pokažený vzorek, stres jako řetězec místo seznamu, SpO2 jeden dobrý.

**Požadovaný assert contract:** `accepted` je 3, `rejected == {"malformed": 2}` a kurzor tepu je čas posledního dobrého vzorku (`base + 60`).

**Meze:** Chybu 422 Pydantic, o které mluví docstring, test nevyvolává; dokládá jen, že model tuto dávku přijme. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-c24aaf301fa8ccf7"></a>
#### 35. Duplicita uvnitř jedné dávky se sloučí

**ID:** `SYMBOL-c24aaf301fa8ccf7` · **Funkce:** `643–651` · **Původní název:** `test_duplicates_inside_one_batch_are_collapsed`

**Příprava:** Tři vzorky tepu, z toho dva se stejným časem.

**Požadovaný assert contract:** `parse_batch_metrics` vrátí 2 vzorky a počet duplicit v dávce 1.

**Meze:** Který ze dvou vzorků se stejným časem zůstane, test nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-d5f0f81df3a666d6"></a>
#### 36. Opakovaná dávka nevytvoří duplicitní řádky

**ID:** `SYMBOL-d5f0f81df3a666d6` · **Funkce:** `674–693` · **Dekorátor:** ř. 673 · **Původní název:** `test_resending_the_same_batch_creates_no_duplicate_rows`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Dávka se třemi vzorky tepu a jedním stresu odeslaná dvakrát přes [`_post_batch`](#symbol-651b0ded5f16b32e).

**Požadovaný assert contract:** První odeslání: `(accepted, duplicates) == (4, 0)`, druhé `(0, 4)`; v `GarminCiqSample` jsou 4 řádky.

**Meze:** HTTP status 200, o kterém mluví docstring, se nekontroluje (volá se funkce). Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-3549478389372fc3"></a>
#### 37. Kurzor vrací nejnovější čas metriky

**ID:** `SYMBOL-3549478389372fc3` · **Funkce:** `697–712` · **Dekorátor:** ř. 696 · **Původní název:** `test_cursor_reports_what_the_server_actually_has`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Tep tři vzorky v neseřazeném pořadí, stres a Body Battery po jednom.

**Požadovaný assert contract:** Kurzor je přesně `{heart_rate: base + 120, stress: base, body_battery: base}`.

**Meze:** Jen jedno odeslání. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-b023817b3426e728"></a>
#### 38. Starší dávka nestáhne kurzor zpět

**ID:** `SYMBOL-b023817b3426e728` · **Funkce:** `716–723` · **Dekorátor:** ř. 715 · **Původní název:** `test_cursor_does_not_move_backwards_on_an_older_batch`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Nejdřív vzorek v čase `base`, pak dávka o 600 s starší.

**Požadovaný assert contract:** Pozdní dávka má `accepted` 1 a kurzor tepu zůstane `base`.

**Meze:** Jen tep. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-6ee0ecc2efb0f046"></a>
#### 39. Kurzor vynechá metriku bez dat

**ID:** `SYMBOL-6ee0ecc2efb0f046` · **Funkce:** `727–738` · **Dekorátor:** ř. 726 · **Původní název:** `test_cursor_omits_metrics_the_server_has_nothing_for`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Jediný vzorek tepu starý 72 h.

**Požadovaný assert contract:** `accepted` 0, `rejected == {"stale_sample": 1}` a klíč `heart_rate` v kurzoru není.

**Meze:** Jen jedna metrika. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-cd94f96d5f7f6ef3"></a>
#### 40. Kurzor se počítá zvlášť pro zařízení

**ID:** `SYMBOL-cd94f96d5f7f6ef3` · **Funkce:** `742–751` · **Dekorátor:** ř. 741 · **Původní název:** `test_cursor_is_scoped_per_device`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Vzorek z hodinek A v čase `base`, pak vzorek z hodinek B o hodinu starší.

**Požadovaný assert contract:** Kurzor tepu pro hodinky B je `base - 3600`.

**Meze:** Jména zařízení jsou data testu. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-33dcfb26387af878"></a>
#### 41. Dávka se zrcadlí do starší tabulky

**ID:** `SYMBOL-33dcfb26387af878` · **Funkce:** `755–770` · **Dekorátor:** ř. 754 · **Původní název:** `test_batch_mirrors_legacy_metrics_to_realtime_readings`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Dávka s tepem 72, stresem 25 a SpO2 97.

**Požadovaný assert contract:** V `GarminRealtimeReading` je řádek s tepem 72 a stresem 25; `body_battery` a `steps` jsou `None`.

**Meze:** Že se SpO2 nezrcadlí, test výslovně nekontroluje (tabulka podle komentáře sloupec nemá). Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-1f6478dc445aba45"></a>
#### 42. Zrcadlení je idempotentní

**ID:** `SYMBOL-1f6478dc445aba45` · **Funkce:** `774–782` · **Dekorátor:** ř. 773 · **Původní název:** `test_mirroring_is_idempotent_too`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Tatáž dávka s jedním vzorkem tepu třikrát.

**Požadovaný assert contract:** V `GarminRealtimeReading` je 1 řádek.

**Meze:** Jen počet řádků. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-f6e340f4336d66b7"></a>
#### 43. Příliš velká dávka se odmítne celá

**ID:** `SYMBOL-f6e340f4336d66b7` · **Funkce:** `785–794` · **Původní název:** `test_oversized_batch_is_refused`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1) bez [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9); 201 vzorků tepu přes [`_post_batch`](#symbol-651b0ded5f16b32e).

**Požadovaný assert contract:** Vyhodí `HTTPException` s `(400, "batch_too_large")`.

**Meze:** Že se nic neuložilo, test nekontroluje. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-af8eb1a15949ed30"></a>
#### 44. Prázdná dávka neskončí chybou

**ID:** `SYMBOL-af8eb1a15949ed30` · **Funkce:** `798–801` · **Dekorátor:** ř. 797 · **Původní název:** `test_empty_batch_is_harmless`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Prázdný slovník metrik.

**Požadovaný assert contract:** `(accepted, duplicates, cursor) == (0, 0, {})`.

**Meze:** Jen jedno odeslání. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-95eb4e6955462f95"></a>
#### 45. Zápis dávky používá `DO NOTHING` nad klíčem kontraktu

**ID:** `SYMBOL-95eb4e6955462f95` · **Funkce:** `804–812` · **Původní název:** `test_batch_write_uses_do_nothing_on_the_contract_key`

**Příprava:** Čte zdroj `garmin_ciq.receive_batch`.

**Požadovaný assert contract:** Zdroj obsahuje `on_conflict_do_nothing` a `"user_id", "device_id", "metric", "timestamp"` a neobsahuje `db.add(`.

**Meze:** Textová kontrola zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-c44580487680f3a2"></a>
#### 46. Klíč idempotence je unikátní index

**ID:** `SYMBOL-c44580487680f3a2` · **Funkce:** `815–825` · **Původní název:** `test_idempotency_key_is_unique_in_the_schema`

**Příprava:** Čte indexy modelu `GarminCiqSample`.

**Požadovaný assert contract:** Index `ux_garmin_ciq_samples_key` je unikátní nad sloupci `user_id`, `device_id`, `metric`, `timestamp` v tomto pořadí a `device_id` není nullable.

**Meze:** Model, ne databáze; migrace se nekontroluje. Vazba: bez CALC karty (případ kontroluje unikátní klíče schématu).

<a id="symbol-eba520c8129543cf"></a>
#### 47. Identita zařízení se bere z tokenu

**ID:** `SYMBOL-eba520c8129543cf` · **Funkce:** `828–831` · **Původní název:** `test_device_id_comes_from_the_token_when_available`

**Příprava:** [`_Ctx`](#symbol-b00534697a2a2f2b) s `device_id` z tokenu.

**Požadovaný assert contract:** [`_resolve_device_id`](../backend/garmin-ciq-prenos.md#symbol-679ae77ff8b20ff2) s jinou hodnotou z těla vrátí hodnotu z tokenu.

**Meze:** Případ bez tokenu kontroluje případ 54. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-836122021ff319ad"></a>
#### 48. `/latest` složí čtyři metriky, i když jsou nejnovější kroky

**ID:** `SYMBOL-836122021ff319ad` · **Funkce:** `876–891` · **Původní název:** `test_latest_assembles_every_metric_even_when_steps_are_newest`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); čtyři řádky [`_rt`](#symbol-5fc2ed3a7f0c9fb3) po jedné metrice (tep před 9, Body Battery před 7, stres před 5 a kroky před 1 minutou).

**Požadovaný assert contract:** [`get_latest_ciq`](../backend/garmin-ciq-prenos.md#symbol-57219d489f4a3b51) přes [`_latest`](#symbol-6d04423847edbf54) vrátí kroky 8123, tep 72, Body Battery 55 a stres 25.

**Meze:** Časy jsou relativní ke skutečnému času ([`_ago`](#symbol-3358355fd6ed8057)). Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-6fd776f22a94b91e"></a>
#### 49. `/latest` vrací čas zvlášť pro metriku

**ID:** `SYMBOL-6fd776f22a94b91e` · **Funkce:** `894–908` · **Původní název:** `test_latest_reports_the_age_of_each_metric_separately`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); tep před 20 minutami, kroky před minutou.

**Požadovaný assert contract:** Blok `metrics` má přesně klíče `heart_rate` a `steps`, tep má hodnotu 64 a jeho čas je menší než čas kroků.

**Meze:** Tvar časových razítek se nekontroluje. Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-54f31853fe48b1cc"></a>
#### 50. Starý tep se v plochých klíčích netváří jako aktuální

**ID:** `SYMBOL-54f31853fe48b1cc` · **Funkce:** `911–928` · **Původní název:** `test_latest_never_presents_a_much_older_value_as_current`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); tep před 20 h, kroky před minutou.

**Požadovaný assert contract:** Ploché `steps` je 8123, ploché `heart_rate` je `None` a v `metrics` má tep hodnotu 64.

**Meze:** Šířka okna plochých klíčů se nekontroluje. Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-aa5559cad4ccc2ba"></a>
#### 51. `/latest` zvládne řádek starého widgetu

**ID:** `SYMBOL-aa5559cad4ccc2ba` · **Funkce:** `931–940` · **Původní název:** `test_latest_still_works_for_data_from_the_old_widget`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); jeden řádek se čtyřmi metrikami před 2 minutami.

**Požadovaný assert contract:** `(heart_rate, body_battery, stress, steps) == (70, 60, 30, 5000)`.

**Meze:** Jen jeden řádek. Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-e016c8f65dca345e"></a>
#### 52. Neaktivní uživatel dostane poslední známý stav

**ID:** `SYMBOL-e016c8f65dca345e` · **Funkce:** `943–952` · **Původní název:** `test_latest_falls_back_to_the_last_known_row_for_a_dormant_user`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1); jediný řádek starý 6 dní s tepem a kroky.

**Požadovaný assert contract:** Tep 70 a kroky 4000; `timestamp` začíná datem toho řádku.

**Meze:** Kontroluje jen datum, ne čas. Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-3ea9ef6502979329"></a>
#### 53. Bez dat vrátí `/latest` 404

**ID:** `SYMBOL-3ea9ef6502979329` · **Funkce:** `955–958` · **Původní název:** `test_latest_still_404s_when_there_is_nothing_at_all`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1) bez řádků.

**Požadovaný assert contract:** `HTTPException` se statusem 404.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje skládání posledních hodnot pro hodinky a dashboard).

<a id="symbol-aa7232e43bb6af1e"></a>
#### 54. `/latest` hledá metriku po sloupcích

**ID:** `SYMBOL-aa7232e43bb6af1e` · **Funkce:** `961–976` · **Původní název:** `test_latest_does_not_read_a_single_row_anymore`

**Příprava:** Čte zdroj [`_latest_per_metric`](../backend/garmin-ciq-prenos.md#symbol-5c8ff8db5614e1a1); [`_Ctx`](#symbol-b00534697a2a2f2b) s `token_device_id = None`.

**Požadovaný assert contract:** Zdroj obsahuje `isnot(None)`, `REALTIME_COLUMNS` a `since`; `_resolve_device_id` bez tokenu vrátí hodnotu z těla a při `None` vrátí `legacy`.

**Meze:** Všechny tři kontroly zdroje (sloupce i okno) jsou textové; volba zařízení bez tokenu je běh funkce. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-f1621c2aafab160c"></a>
#### 55. Bez uloženého nastavení je jednotka mmol/L

**ID:** `SYMBOL-f1621c2aafab160c` · **Funkce:** `983–985` · **Původní název:** `test_unit_defaults_to_mmol_when_nothing_is_stored`

**Příprava:** Fixture [`db`](#symbol-f33630b02d5781e1) bez řádku `user_app_settings`.

**Požadovaný assert contract:** [`_resolve_glucose_unit`](../backend/garmin-ciq-prenos.md#symbol-e7425df7676ebded) pro uživatele 1 vrátí `mmol/L`.

**Meze:** Jen chybějící řádek. Vazba: bez CALC karty (případ kontroluje volbu jednotky a převodní konstantu displeje hodinek; přijatá CALC karta pro serverový displej není).

<a id="symbol-ed4875d3623fe3c6"></a>
#### 56. Jednotka hodinek se řídí profilem

**ID:** `SYMBOL-ed4875d3623fe3c6` · **Funkce:** `1000–1014` · **Dekorátor:** ř. 988–999 · **Původní název:** `test_unit_follows_the_user_profile`

**Příprava:** Parametrizace `(stored, expected)`: `mg/dL`, `mgdl`, `MG/DL`, `mmol/L`, nesmysl, `None` a prázdný slovník, tedy 7 instancí. Nastavení se vloží ručním SQL do tabulky `user_app_settings` založené fixture [`db`](#symbol-f33630b02d5781e1).

**Požadovaný assert contract:** `_resolve_glucose_unit` vrátí `mg/dL` pro první tři a `mmol/L` pro ostatní.

**Meze:** Hodnota se ukládá jako text JSON v SQLite, ne jako JSONB. Vazba: bez CALC karty (případ kontroluje volbu jednotky a převodní konstantu displeje hodinek; přijatá CALC karta pro serverový displej není).

<a id="symbol-3be4a41b8bd9dc92"></a>
#### 57. Převod na mg/dL používá faktor 18

**ID:** `SYMBOL-3be4a41b8bd9dc92` · **Funkce:** `1017–1020` · **Původní název:** `test_mgdl_conversion_uses_the_canonical_factor`

**Příprava:** Čte `garmin_ciq._MGDL_PER_MMOL`.

**Požadovaný assert contract:** Faktor je 18,0 a `round(6.4 × faktor)` je 115.

**Meze:** Jen konstanta a jeden příklad. Vazba: bez CALC karty (případ kontroluje volbu jednotky a převodní konstantu displeje hodinek; přijatá CALC karta pro serverový displej není).

<a id="symbol-47361cb49b92f2da"></a>
#### 58. Prahy trendu odpovídají telefonu

**ID:** `SYMBOL-47361cb49b92f2da` · **Funkce:** `1053–1060` · **Dekorátor:** ř. 1039–1052 · **Původní název:** `test_trend_thresholds_match_the_phone`

**Příprava:** Parametrizace `(values, expected)`: osm trojic hodnot z 10, 5 a 0 minut zpět ([`_R`](#symbol-9acc59539e63b545), zdroj `libre3`), tedy 8 instancí; komentáře uvádějí rychlost od −0,25 do +0,25 mmol/l za minutu (včetně 0,00) včetně dvou hodnot přesně na prahu 0,06 a 0,17.

**Požadovaný assert contract:** [`_trend_from_series`](../backend/garmin-ciq-prenos.md#symbol-4e4d1a12cf08af7f) s ID zdroje `LIBRE` vrátí očekávanou kategorii (`flat`, `rising`, `rising_fast`, `falling`, `falling_fast`); hodnota přesně na prahu spadá do mírnější kategorie.

**Meze:** Shodu s telefonem test neověřuje porovnáním s mobilním kódem, jen pevnými očekáváními. Vazba: bez CALC karty (serverový trend pro hodinky přijatou CALC kartu nemá; mobilní karta trendu přehledu se na něj nevztahuje).

<a id="symbol-6240c6770d97e311"></a>
#### 59. Bez dost čtení je trend `unknown`

**ID:** `SYMBOL-6240c6770d97e311` · **Funkce:** `1063–1072` · **Původní název:** `test_trend_is_unknown_without_enough_readings`

**Příprava:** Dvě čtení, prázdný seznam, jedno čtení bez ID zdroje a tři ruční čtení (`manual`).

**Požadovaný assert contract:** Ve všech čtyřech situacích `_trend_from_series` vrátí `unknown`.

**Meze:** Tři ruční čtení se počítají jako nesenzorová podle komentáře; test to dokládá jen výsledkem. Vazba: bez CALC karty (serverový trend pro hodinky přijatou CALC kartu nemá; mobilní karta trendu přehledu se na něj nevztahuje).

<a id="symbol-b9971564f6d584d5"></a>
#### 60. Trend nemíchá dva senzory

**ID:** `SYMBOL-b9971564f6d584d5` · **Funkce:** `1075–1081` · **Původní název:** `test_trend_ignores_readings_from_the_other_sensor`

**Příprava:** Tři čtení `libre3` (6,0 až 6,2) a dvě `dexcom_g7` (12,0 a 3,0).

**Požadovaný assert contract:** Trend pro `LIBRE` je `flat`.

**Meze:** Jen jedna kombinace. Vazba: bez CALC karty (serverový trend pro hodinky přijatou CALC kartu nemá; mobilní karta trendu přehledu se na něj nevztahuje).

<a id="symbol-c988a6dce98a4cd9"></a>
#### 61. Každá hodnota trendu má šipku

**ID:** `SYMBOL-c988a6dce98a4cd9` · **Funkce:** `1084–1088` · **Původní název:** `test_every_trend_value_has_an_arrow`

**Příprava:** Čte `garmin_ciq._TREND_ARROWS`.

**Požadovaný assert contract:** Klíče jsou přesně `rising_fast`, `rising`, `flat`, `falling`, `falling_fast` a `unknown`.

**Meze:** Podoba šipek se nekontroluje. Vazba: bez CALC karty (serverový trend pro hodinky přijatou CALC kartu nemá; mobilní karta trendu přehledu se na něj nevztahuje).

<a id="symbol-097585f3bd42c7e3"></a>
#### 62. Práh čerstvosti hodinek je stejný jako v aplikaci

**ID:** `SYMBOL-097585f3bd42c7e3` · **Funkce:** `1091–1098` · **Původní název:** `test_freshness_threshold_is_the_one_the_rest_of_the_app_uses`

**Příprava:** Čte `garmin_ciq.CURRENT_STALE_AFTER` a `cgm_source_priority.PREFERRED_STALE_AFTER`.

**Požadovaný assert contract:** Obě hodnoty jsou shodné a rovnají se 15 minutám.

**Meze:** Dokládá shodu konstant, ne použití v endpointu. Vazba: bez CALC karty (případ kontroluje práh čerstvosti displeje hodinek; přijatá CALC karta pro serverový displej není).

<a id="symbol-73b1467d401e2913"></a>
#### 63. `/current` skládá hodnotu sdílenou cestou

**ID:** `SYMBOL-73b1467d401e2913` · **Funkce:** `1101–1118` · **Původní název:** `test_current_uses_the_same_cgm_path_as_the_dashboard`

**Příprava:** Čte zdroj [`build_current_payload`](../backend/garmin-ciq-prenos.md#symbol-cc559095df9293ff).

**Požadovaný assert contract:** Zdroj obsahuje `list_recent_for_arbitration`, `cgm_source_priority.select_current`, `parse_preference` a `_compute_server_iob`.

**Meze:** Že endpoint tuto funkci volá, podle docstringu hlídá jiný testový modul; zde se to neověřuje. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-32929c7f35a98599"></a>
#### 64. `/current` bez dat vrací 204

**ID:** `SYMBOL-32929c7f35a98599` · **Funkce:** `1121–1129` · **Původní název:** `test_current_returns_204_when_there_is_nothing_to_show`

**Příprava:** Čte zdroj [`get_current`](../backend/garmin-ciq-prenos.md#symbol-0bbc9c3f3044fbfe).

**Požadovaný assert contract:** Zdroj obsahuje `HTTP_204_NO_CONTENT` a `payload is None`.

**Meze:** Textová kontrola, ne odpověď endpointu. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-6673cd0fd325f1c7"></a>
#### 65. Modul hodinek neobsahuje alarmovou ani dávkovou cestu

**ID:** `SYMBOL-6673cd0fd325f1c7` · **Funkce:** `1132–1149` · **Původní název:** `test_watch_endpoints_never_trigger_alarms_or_doses`

**Příprava:** Čte zdroj celého modulu `routers.garmin_ciq`.

**Požadovaný assert contract:** Zdroj neobsahuje `worst_case_per_source`, `notification_service`, `send_notification`, `suggest_bolus` ani `calculate_bolus`.

**Meze:** Jen pět vyjmenovaných řetězců; nepřímé volání jinými jmény test nevidí. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-b388c423331989f0"></a>
#### 66. Starší endpoint `/data` a nové cesty existují

**ID:** `SYMBOL-b388c423331989f0` · **Funkce:** `1156–1168` · **Původní název:** `test_legacy_data_endpoint_still_exists`

**Příprava:** Čte cesty rout `garmin_ciq.router`.

**Požadovaný assert contract:** Mezi cestami je `/garmin-ciq/data`, `/garmin-ciq/pair-code`, `/garmin-ciq/pair`, `/garmin-ciq/batch` a `/garmin-ciq/current`.

**Meze:** Docstring odkazuje na záznam widgetu v `docs/tester1/zaznamy/` (neotevírán). Vazba: bez CALC karty (případ kontroluje registraci cest routeru, ne výpočet).

<a id="symbol-30232b1da22f612f"></a>
#### 67. Starší `/data` je idempotentní

**ID:** `SYMBOL-30232b1da22f612f` · **Funkce:** `1172–1187` · **Dekorátor:** ř. 1171 · **Původní název:** `test_legacy_data_endpoint_is_still_idempotent`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). [`receive_ciq_data`](../backend/garmin-ciq-prenos.md#symbol-690c016d2622c21f) třikrát se stejným tepem, stresem a časem.

**Požadovaný assert contract:** V `GarminRealtimeReading` je 1 řádek s tepem 72 a stresem 25.

**Meze:** Uživatel je anonymní objekt s id 1. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

<a id="symbol-2096d081d4bafc4f"></a>
#### 68. Částečný push nepřepíše uloženou hodnotu prázdnou

**ID:** `SYMBOL-2096d081d4bafc4f` · **Funkce:** `1191–1205` · **Dekorátor:** ř. 1190 · **Původní název:** `test_partial_legacy_push_never_overwrites_with_null`

**Příprava:** Fixture [`_sqlite_dialect`](#symbol-4d04a28ca9a544d9) (přes `pytest.mark.usefixtures`) podstrčí SQLite variantu `INSERT … ON CONFLICT`; databáze je SQLite v paměti z [`db`](#symbol-f33630b02d5781e1). Nejdřív tep 72 a kroky 4210, pak se stejným časem jen stres 25.

**Požadovaný assert contract:** Řádek má `(heart_rate, steps, stress) == (72, 4210, 25)`.

**Meze:** Jen jedna dvojice pushů. Vazba: bez CALC karty (případ kontroluje validaci a idempotenci dávkového příjmu z hodinek; přijatá CALC karta pro serverový příjem není).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-garmin-widget-v2-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_garmin_widget_v2_2026_08.py` · **Umístění:** `1–1205` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje hlídané oblasti (M146 párovací kód, B1 revokace, B2 idempotence, kurzor, jednotka), běh bez PostgreSQL a s volbou `--noconftest`. Na úrovni modulu nastaví tři proměnné prostředí syntetickými hodnotami (neopisují se), importuje modely, `routers.garmin_ciq`, `services.device_token_service` a `services.garmin_pair_service` a definuje `NOW`, `LIBRE` a `DEXCOM`.

<a id="symbol-7725a6f0fb8e3c58"></a>
#### `setup_schema`

**ID:** `SYMBOL-7725a6f0fb8e3c58` · **Umístění:** `73–75` · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen předá řízení (`yield`). Přebíjí stejnojmennou fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) z `conftest.py`, aby modul nepotřeboval PostgreSQL. Jménem ji žádný případ nežádá.

<a id="symbol-f33630b02d5781e1"></a>
#### `db`

**ID:** `SYMBOL-f33630b02d5781e1` · **Umístění:** `79–111` · **Role:** pomocná definice

Asynchronní fixture (`pytest_asyncio.fixture`): SQLite v paměti s tabulkami `GarminPairCode`, `DeviceToken`, `GarminCiqSample` a `GarminRealtimeReading` a ručně založenou tabulkou `user_app_settings` (sloupec `settings` jako TEXT). Vrací session a po případu ji zavře a uvolní engine. Přebíjí fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) z `conftest.py`. Jménem ji žádá 33 ze 68 případů modulu.

<a id="symbol-4d04a28ca9a544d9"></a>
#### `_sqlite_dialect`

**ID:** `SYMBOL-4d04a28ca9a544d9` · **Umístění:** `115–127` · **Role:** pomocná definice

Fixture: přes `monkeypatch` nahradí `garmin_ciq.pg_insert` za SQLite `insert`, aby se `ON CONFLICT … RETURNING` zkompilovalo na SQLite. Žádá ji 11 ze 68 případů přes `pytest.mark.usefixtures` (č. 34, 36 až 42, 44, 67 a 68). Docstring modulu (ř. 16–17) uvádí, že si dialekt podstrkují dva testy; platí kód, tedy jedenáct případů (FIND-D3-1690).

<a id="symbol-411ab52d8abaf396"></a>
#### `_FakeRequest`

**ID:** `SYMBOL-411ab52d8abaf396` · **Umístění:** `267–272` · **Role:** pomocná definice

Třída: minimální požadavek pro `middleware.rate_limit` s hlavičkou `x-real-ip` a `client = None`. Podle výskytu jména ve zdroji ho používají 2 ze 68 případů modulu (č. 11, 12).

<a id="symbol-0101ae623cb31c98"></a>
#### `_FakeRequest.__init__` (metoda třídy)

**ID:** `SYMBOL-0101ae623cb31c98` · **Umístění:** `270–272` · **Role:** pomocná definice · **Vlastník:** [`_FakeRequest`](#symbol-411ab52d8abaf396)

Konstruktor: uloží adresu IP do hlavičky `x-real-ip` (výchozí je dokumentační adresa, neopisuje se) a nastaví `client` na `None`.

<a id="symbol-3f9f72410f32ecc7"></a>
#### `_limiter_on`

**ID:** `SYMBOL-3f9f72410f32ecc7` · **Umístění:** `276–285` · **Role:** pomocná definice

Fixture: přes `monkeypatch` zapne limiter (`rate_limit._ENABLED = True`) a vyprázdní `_buckets`; docstring uvádí, že v `ENVIRONMENT=test` je jinak vypnutý. Jménem ji žádají 2 ze 68 případů modulu (č. 11 a 12).

<a id="symbol-89ca563f9141e815"></a>
#### `test_missing_table_fails_open._BrokenDb` (vnořená třída)

**ID:** `SYMBOL-89ca563f9141e815` · **Umístění:** `372–374` · **Role:** pomocná definice · **Vlastník:** [případ 1.17 `test_missing_table_fails_open`](#symbol-3bb9fb0fcf4380ea)

Vnořená atrapa databáze, jejíž `execute` vyhazuje `RuntimeError` o chybějící relaci `device_tokens`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 17 na ř. 377.

<a id="symbol-c5e5a58bcfbf87e8"></a>
#### `test_missing_table_fails_open._BrokenDb.execute` (metoda třídy)

**ID:** `SYMBOL-c5e5a58bcfbf87e8` · **Umístění:** `373–374` · **Role:** pomocná definice · **Vlastník:** [`test_missing_table_fails_open._BrokenDb`](#symbol-89ca563f9141e815)

Asynchronní metoda: s libovolnými argumenty vyhodí `RuntimeError` s textem chybějící relace `device_tokens`.

<a id="symbol-3969afe4f634f95f"></a>
#### `_bounds`

**ID:** `SYMBOL-3969afe4f634f95f` · **Umístění:** `447–451` · **Role:** pomocná definice

Vrátí slovník mezí pro `parse_batch_metrics`: `oldest_allowed = NOW - MAX_SAMPLE_AGE` a `newest_allowed = NOW + MAX_CLOCK_SKEW`. Podle výskytu jména ve zdroji ho používá 7 ze 68 případů modulu (č. 28, 29, 30, 31, 32, 33, 35).

<a id="symbol-b00534697a2a2f2b"></a>
#### `_Ctx`

**ID:** `SYMBOL-b00534697a2a2f2b` · **Umístění:** `656–662` · **Role:** pomocná definice

Třída: ověřené hodinky bez JWT (uživatel jako anonymní objekt s `id`, `jti = None`, `token_device_id`). Podle výskytu jména ve zdroji ho používají 3 ze 68 případů modulu (č. 34, 47, 54); dále helper [`_post_batch`](#symbol-651b0ded5f16b32e).

<a id="symbol-0e91a9660186441e"></a>
#### `_Ctx.__init__` (metoda třídy)

**ID:** `SYMBOL-0e91a9660186441e` · **Umístění:** `659–662` · **Role:** pomocná definice · **Vlastník:** [`_Ctx`](#symbol-b00534697a2a2f2b)

Konstruktor: uživatel s `id` (výchozí 1), `jti` `None` (komentář: `touch_last_seen` se přeskočí) a `token_device_id` (výchozí zařízení testu).

<a id="symbol-651b0ded5f16b32e"></a>
#### `_post_batch`

**ID:** `SYMBOL-651b0ded5f16b32e` · **Umístění:** `665–670` · **Role:** pomocná definice

Vstupy: session, metriky a `device_id`. Zavolá [`receive_batch`](../backend/garmin-ciq-prenos.md#symbol-2a63998ca4b24d7e) s `BatchRequest` a kontextem [`_Ctx`](#symbol-b00534697a2a2f2b) pro stejné zařízení a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 9 ze 68 případů modulu (č. 36, 37, 38, 39, 40, 41, 42, 43, 44).

<a id="symbol-a1b4d98469c993be"></a>
#### `_LatestUser`

**ID:** `SYMBOL-a1b4d98469c993be` · **Umístění:** `852–854` · **Role:** pomocná definice

Třída: uživatel s `id` pro `get_latest_ciq`. Podle výskytu jména ve zdroji ho žádný ze 68 případů modulu nevolá přímo; používá ho helper [`_latest`](#symbol-6d04423847edbf54).

<a id="symbol-bbebf6a3669e253a"></a>
#### `_LatestUser.__init__` (metoda třídy)

**ID:** `SYMBOL-bbebf6a3669e253a` · **Umístění:** `853–854` · **Role:** pomocná definice · **Vlastník:** [`_LatestUser`](#symbol-a1b4d98469c993be)

Konstruktor: uloží `id` (výchozí 1).

<a id="symbol-3358355fd6ed8057"></a>
#### `_ago`

**ID:** `SYMBOL-3358355fd6ed8057` · **Umístění:** `860–861` · **Role:** pomocná definice

Vrátí skutečný čas UTC minus zadaný `timedelta`; komentář vysvětluje, proč ne modulové `NOW`. Podle výskytu jména ve zdroji ho používá 5 ze 68 případů modulu (č. 48, 49, 50, 51, 52).

<a id="symbol-5fc2ed3a7f0c9fb3"></a>
#### `_rt`

**ID:** `SYMBOL-5fc2ed3a7f0c9fb3` · **Umístění:** `864–867` · **Role:** pomocná definice

Vrátí nový řádek `GarminRealtimeReading` uživatele 1 se zdrojem `garmin_ciq`, zadaným časem a hodnotami. Podle výskytu jména ve zdroji ho používá 5 ze 68 případů modulu (č. 48, 49, 50, 51, 52).

<a id="symbol-6d04423847edbf54"></a>
#### `_latest`

**ID:** `SYMBOL-6d04423847edbf54` · **Umístění:** `870–873` · **Role:** pomocná definice

Zavolá [`get_latest_ciq`](../backend/garmin-ciq-prenos.md#symbol-57219d489f4a3b51) s [`_LatestUser`](#symbol-a1b4d98469c993be) a session a vrátí slovník odpovědi. Podle výskytu jména ve zdroji ho používá 6 ze 68 případů modulu (č. 48, 49, 50, 51, 52, 53).

<a id="symbol-9acc59539e63b545"></a>
#### `_R`

**ID:** `SYMBOL-9acc59539e63b545` · **Umístění:** `1030–1036` · **Role:** pomocná definice

Třída: čtení pro arbitráž a trend (čas `NOW` minus minuty, hodnota, zdroj, výchozí `libre3`). Podle výskytu jména ve zdroji ho používají 3 ze 68 případů modulu (č. 58, 59, 60).

<a id="symbol-69361529dba060f3"></a>
#### `_R.__init__` (metoda třídy)

**ID:** `SYMBOL-69361529dba060f3` · **Umístění:** `1033–1036` · **Role:** pomocná definice · **Vlastník:** [`_R`](#symbol-9acc59539e63b545)

Konstruktor: `timestamp = NOW - timedelta(minutes=minutes_ago)`, `value` a `source`.

## Modul 2: `test_hc_opravneni_nevime_2026_09_22.py`

**Zdroj:** `backend/tests/test_hc_opravneni_nevime_2026_09_22.py`

Serverový modul z 22. 9. 2026 hlídá bránu [`_appka_umi_hc_pole`](../backend/dohled-pacientu.md#symbol-5263ee61a763cd3d) v dohledu: nález „nevíme“ (`hc_permissions_unknown`) se smí hlásit jen u appky, která pole oprávnění Health Connect umí poslat (verze 1.12.0 a novější); starší a nečitelná verze se bere jako appka, která pole poslat neumí. Dva případy čtou text zdroje `services.patient_ops_service` (pořadí a okolí větví nálezů), jeden čte soubor dohledu `admin-dashboard/app/policy.py`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-31f969126299f9ad"></a>
#### 1. Appka 1.12.0 a novější pole oprávnění umí poslat

**ID:** `SYMBOL-31f969126299f9ad` · **Funkce:** `50–52` · **Dekorátor:** ř. 49 · **Původní název:** `test_nova_appka_ktera_pole_neposlala_je_NEVIME`

**Příprava:** Parametrizace `verze`: `1.12.0`, `1.12.1`, `1.12.1+20`, `1.13.0` a `2.0.0`, tedy 5 instancí.

**Požadovaný assert contract:** [`_appka_umi_hc_pole`](../backend/dohled-pacientu.md#symbol-5263ee61a763cd3d) vrátí `True`.

**Meze:** Kontroluje jen bránu verze, ne vznik nálezu `hc_permissions_unknown` v [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099). Vazba: bez CALC karty (případ kontroluje bránu verze appky a zdroj dohledu, ne výpočet).

<a id="symbol-2807ccacf432b376"></a>
#### 2. Starší appka pole poslat neumí (číselné porovnání verzí)

**ID:** `SYMBOL-2807ccacf432b376` · **Funkce:** `56–66` · **Dekorátor:** ř. 55 · **Původní název:** `test_stara_appka_MLCI_a_je_to_v_poradku`

**Příprava:** Parametrizace `verze`: `1.11.0`, `1.9.0`, `1.9.0+15`, `1.7.0` a `0.9.9`, tedy 5 instancí; `1.9.0` je past textového porovnání.

**Požadovaný assert contract:** `_appka_umi_hc_pole` vrátí `False`.

**Meze:** Docstring modulu (ř. 29–32) uvádí, že past textového porovnání měří „Oddíl 2“; platí kód, tedy tento případ v oddílu 1 (ř. 45 a 55–56), zatímco oddíl 2 (ř. 70) je nečitelná verze (FIND-D3-1691). Vazba: bez CALC karty (případ kontroluje bránu verze appky a zdroj dohledu, ne výpočet).

<a id="symbol-9ffd98fc659d5b62"></a>
#### 3. Nečitelná verze se bere jako appka bez pole

**ID:** `SYMBOL-9ffd98fc659d5b62` · **Funkce:** `75–82` · **Dekorátor:** ř. 74 · **Původní název:** `test_neprecitelna_verze_radsi_MLCI`

**Příprava:** Parametrizace `verze`: `None`, prázdný řetězec, mezery, `nesmysl`, `v1.12`, `1.12.0-beta` a `...`, tedy 7 instancí.

**Požadovaný assert contract:** `_appka_umi_hc_pole` vrátí `False`.

**Meze:** Že `1.12.0-beta` je nečitelná verze, je volba kódu potvrzená jen tímto očekáváním. Vazba: bez CALC karty (případ kontroluje bránu verze appky a zdroj dohledu, ne výpočet).

<a id="symbol-88941365e7797666"></a>
#### 4. Větev `False` je první a dá `degraded`, větev `None` dá `unknown`

**ID:** `SYMBOL-88941365e7797666` · **Funkce:** `90–106` · **Původní název:** `test_false_zustava_degraded_a_unknown_zustava_unknown`

**Příprava:** Čte zdroj modulu `services.patient_ops_service` (`inspect.getsource`) a najde pozice `reasons.append("hc_permissions_missing")` a `reasons.append("hc_permissions_unknown")`.

**Požadovaný assert contract:** Větev chybějícího oprávnění je ve zdroji dřív; do 120 znaků za ní je `"degraded"` a do 160 znaků za větví „nevíme“ je `"unknown"`.

**Meze:** Textová kontrola pozic a okolí, ne běh vyhodnocení; jiná podoba kódu se stejným chováním by případ shodila. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-c25d75f3c6bb51f1"></a>
#### 5. Nález „nevíme“ nezvedá stav na `critical`

**ID:** `SYMBOL-c25d75f3c6bb51f1` · **Funkce:** `109–121` · **Původní název:** `test_hc_NIKDY_nezvedne_stav_na_critical`

**Příprava:** Čte zdroj `services.patient_ops_service` a 200 znaků od `reasons.append("hc_permissions_unknown")`.

**Požadovaný assert contract:** V tomto úseku není `"critical"`.

**Meze:** Okno 200 znaků je pevné; `critical` jinde ve zdroji test nevidí. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-96bef9621478c59f"></a>
#### 6. Dohled má popisek pro nález „nevíme“

**ID:** `SYMBOL-96bef9621478c59f` · **Funkce:** `124–145` · **Původní název:** `test_popisek_existuje_i_v_dohledu`

**Příprava:** Čte soubor `admin-dashboard/app/policy.py` (cesta odvozená od umístění testu); když chybí, případ se přeskočí.

**Požadovaný assert contract:** Text souboru obsahuje `hc_permissions_unknown`.

**Meze:** Jen přítomnost řetězce; podoba popisku se nekontroluje a soubor dohledu se zde nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-hc-opravneni-nevime-2026-09-22"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_hc_opravneni_nevime_2026_09_22.py` · **Umístění:** `1–145` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč se nález `hc_permissions_unknown` hlásí jen u appky 1.12.0 a novější a proč je textové porovnání verzí past. Importuje `inspect`, `pytest` a `services.patient_ops_service` jako `ops`. Vlastní pomocné definice nemá.

## Modul 3: `test_health_connect_dedup_aud8_042.py`

**Zdroj:** `backend/tests/test_health_connect_dedup_aud8_042.py`

Serverový modul AUD8-042 (srpen 2026) hlídá deduplikaci a idempotenci příjmu Health Connect: tepová křivka se slučuje jen při shodném okamžiku, výsledek nezávisí na pořadí, kolize se počítá, unikátní klíče modelu odpovídají databázi a denní souhrn je upsert bez přepisu prázdnou hodnotou. Databázi nahrazuje atrapa [`FakeDB`](#symbol-720e738b3d07a216), SQL se jen kompiluje dialektem PostgreSQL ([`_compiled`](#symbol-7e08d4006e75f0a9)) a korutiny endpointů spouští [`_call`](#symbol-a61a1f13ff07462f) přes `asyncio.run`. Konstanty modulu: `T0` (4. 8. 2026 10:00 UTC) a uživatel `USER` s id 7. Syntetické proměnné prostředí se neopisují. Přijatá reference: [ingest Health Connect](../backend/health-connect-ingest-cas.md). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-41cbb73263d97b63"></a>
#### 1. Body s různým časem se nikdy neslučují

**ID:** `SYMBOL-41cbb73263d97b63` · **Funkce:** `112–122` · **Původní název:** `test_ruzne_casy_se_NIKDY_neslucuji`

**Příprava:** Čtyři body tepu 70 bez zdroje: `T0`, `T0` plus 1 s, plus 2 s a plus 1 minuta ([`_p`](#symbol-fc751c134589c2af)).

**Požadovaný assert contract:** `dedup_hr_points` ponechá 4 body, 0 přesných duplicit a 0 kolizí a výstup je seřazený podle času.

**Meze:** Jen jedna sada; stejná hodnota i zdroj jsou záměrně. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-c43adb05e35893ec"></a>
#### 2. Úplná duplicita se zahodí a započítá

**ID:** `SYMBOL-c43adb05e35893ec` · **Funkce:** `125–131` · **Původní název:** `test_uplna_duplicita_se_zahodi_a_spocita`

**Příprava:** Dva shodné body (čas, 70, `Watch`) a jeden další.

**Požadovaný assert contract:** `total` 3, `kept` 2, `exact_duplicates` 1 a `conflicts` 0.

**Meze:** Bez docstringu. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-2a392076ec49ca36"></a>
#### 3. Při kolizi vyhrává zdroj s víc body

**ID:** `SYMBOL-2a392076ec49ca36` · **Funkce:** `134–149` · **Původní název:** `test_kolize_dvou_zdroju_vyhrava_hlavni_zarizeni`

**Příprava:** Bod `Phone` (99) první v poli a tři body `Watch` (60, 61, 62), z toho jeden ve stejné minutě.

**Požadovaný assert contract:** `conflicts` 1, `kept` 3; první řádek má tep 60 a zdroj `Watch`.

**Meze:** Docstring mluví o hlavním zařízení; test dokládá jen výhru zdroje se třemi body nad zdrojem s jedním. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-5a02046f077d4532"></a>
#### 4. Výsledek nezávisí na pořadí bodů

**ID:** `SYMBOL-5a02046f077d4532` · **Funkce:** `152–168` · **Původní název:** `test_vysledek_nezavisi_na_poradi_bodu_v_davce`

**Příprava:** Pět bodů (`Phone` a `Watch`) a čtyři rotace pole.

**Požadovaný assert contract:** Pro každou rotaci jsou řádky (čas, tep, zdroj) i statistiky shodné s výchozím pořadím.

**Meze:** Jen rotace, ne všechny permutace. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-116f7b55013fa2e2"></a>
#### 5. Tentýž okamžik v jiném posunu je duplicita

**ID:** `SYMBOL-116f7b55013fa2e2` · **Funkce:** `171–185` · **Původní název:** `test_tentyz_okamzik_v_jinem_offsetu_je_duplicita`

**Příprava:** Bod `T0` v UTC a týž okamžik s posunem plus 2 h od jiného zdroje.

**Požadovaný assert contract:** `kept` 1, `exact_duplicates` 1 a výstupní čas má posun 0.

**Meze:** Jen posun plus 2 h. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-964a0a8a4c7b15c6"></a>
#### 6. Čas bez časové zóny neprojde

**ID:** `SYMBOL-964a0a8a4c7b15c6` · **Funkce:** `188–194` · **Původní název:** `test_naivni_cas_neprojde`

**Příprava:** Objekt s naivním časem 4. 8. 2026 10:00.

**Požadovaný assert contract:** `dedup_hr_points` vyhodí `ValueError`.

**Meze:** Text chyby se nekontroluje. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-a7941a60a2eaa25b"></a>
#### 7. Prázdný zdroj se ukládá jako `None`

**ID:** `SYMBOL-a7941a60a2eaa25b` · **Funkce:** `197–199` · **Původní název:** `test_prazdny_zdroj_se_uklada_jako_none`

**Příprava:** Dva body se zdrojem prázdným a z mezer.

**Požadovaný assert contract:** Oba výstupní řádky mají zdroj `None`.

**Meze:** Bez docstringu. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-6de56c849abb2284"></a>
#### 8. Body bez zdroje se deduplikují také

**ID:** `SYMBOL-6de56c849abb2284` · **Funkce:** `202–206` · **Původní název:** `test_body_bez_zdroje_se_dedupuji_taky`

**Příprava:** Tři body ve stejném okamžiku bez zdroje: 70, 70 a 88.

**Požadovaný assert contract:** `kept` 1, `exact_duplicates` 1 a `conflicts` 1.

**Meze:** Která hodnota zůstane, test nekontroluje. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-9741b587154d2277"></a>
#### 9. Prázdná dávka

**ID:** `SYMBOL-9741b587154d2277` · **Funkce:** `209–217` · **Původní název:** `test_prazdna_davka`

**Příprava:** Prázdný seznam.

**Požadovaný assert contract:** Výstup je prázdný a `stats.as_dict()` je slovník čtyř nul (`total`, `kept`, `exact_duplicates`, `conflicts`).

**Meze:** Bez docstringu. Vazba: [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-8b82ef51f293be91"></a>
#### 10. Endpoint dávky tepu vloží jen deduplikované řádky

**ID:** `SYMBOL-8b82ef51f293be91` · **Funkce:** `225–240` · **Původní název:** `test_hr_batch_vlozi_jen_dedupovane_radky`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); `hc.save_hr_batch` s `HRBatchCreate` (bod `Phone` 99 a dva body `Watch`) přes [`_call`](#symbol-a61a1f13ff07462f).

**Požadovaný assert contract:** Odpověď: `saved` 2, `skipped` 1, `in_batch_conflicts` 1 a `in_batch_duplicates` 0; parametry posledního příkazu mají tepy 60 a 61 a proběhl jeden commit.

**Meze:** Počet uložených řádků určuje atrapa ([`_inserted_row_count`](#symbol-ee638fc5dc294051)), ne databáze. Vazba: [CALC-HC-HR-SAVED-COUNTS](../../technika/health-connect-ingest-cas.md), [CALC-HC-HR-BATCH-PRIORITY](../../technika/health-connect-ingest-cas.md).

<a id="symbol-c29695f2ac86a9ed"></a>
#### 11. Zápis dávky tepu má `ON CONFLICT DO NOTHING` a `RETURNING`

**ID:** `SYMBOL-c29695f2ac86a9ed` · **Funkce:** `243–255` · **Původní název:** `test_hr_batch_ma_on_conflict_do_nothing_tj_je_idempotentni_i_proti_DB`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); jeden bod; SQL zkompilované dialektem PostgreSQL ([`_compiled`](#symbol-7e08d4006e75f0a9)).

**Požadovaný assert contract:** SQL malými písmeny obsahuje `on conflict (user_id, timestamp) do nothing` a `returning`.

**Meze:** Kompilace, ne provedení proti databázi. Vazba: [CALC-HC-HR-SAVED-COUNTS](../../technika/health-connect-ingest-cas.md).

<a id="symbol-ad96b49bfbdbf59d"></a>
#### 12. Prázdná dávka tepu nesáhne na databázi

**ID:** `SYMBOL-ad96b49bfbdbf59d` · **Funkce:** `258–267` · **Původní název:** `test_hr_batch_prazdny_nesaha_na_db`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); prázdný seznam bodů.

**Požadovaný assert contract:** `saved` 0, žádný příkaz a žádný commit.

**Meze:** Bez docstringu. Vazba: [CALC-HC-HR-SAVED-COUNTS](../../technika/health-connect-ingest-cas.md).

<a id="symbol-d17898f9259ea0ad"></a>
#### 13. Denní souhrn má unikátní dvojici uživatel a datum

**ID:** `SYMBOL-d17898f9259ea0ad` · **Funkce:** `283–289` · **Původní název:** `test_denni_souhrn_ma_unique_user_date`

**Příprava:** Unikátní constrainty modelu `HealthConnectDaily` přes [`_unique_keys`](#symbol-c41b2060cb3298a0).

**Požadovaný assert contract:** Mezi nimi je `("date", "user_id")`.

**Meze:** Model, ne migrace 0007 zmíněná v docstringu. Vazba: bez CALC karty (případ kontroluje unikátní klíče schématu).

<a id="symbol-09d647e4d94d702e"></a>
#### 14. Unikátní klíč tepu je uživatel a čas bez zdroje

**ID:** `SYMBOL-09d647e4d94d702e` · **Funkce:** `292–303` · **Původní název:** `test_hr_unique_klic_je_user_timestamp_a_NEobsahuje_source`

**Příprava:** Unikátní constrainty modelu `HealthConnectHRReading`.

**Požadovaný assert contract:** Obsahují `("timestamp", "user_id")` a žádný klíč neobsahuje `source`.

**Meze:** Dopad na report popisuje jen docstring. Vazba: bez CALC karty (případ kontroluje unikátní klíče schématu).

<a id="symbol-3d71ecfa05cb1d13"></a>
#### 15. Denní souhrn je jeden atomický upsert

**ID:** `SYMBOL-3d71ecfa05cb1d13` · **Funkce:** `311–321` · **Původní název:** `test_denni_souhrn_je_upsert_ne_select_pak_insert`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); `hc.save_daily` s kroky 8000.

**Požadovaný assert contract:** Proběhl jediný příkaz; SQL obsahuje `insert into health_connect_daily` a `on conflict (user_id, date) do update`.

**Meze:** Souběh dvou izolátů z docstringu se nezkouší. Vazba: [CALC-HC-DAILY-MERGE](../../technika/health-connect-ingest-cas.md).

<a id="symbol-37360dd067fba7de"></a>
#### 16. Prázdná metrika nepřepíše uloženou hodnotu

**ID:** `SYMBOL-37360dd067fba7de` · **Funkce:** `324–332` · **Původní název:** `test_denni_souhrn_neprepise_starou_hodnotu_prazdnou`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); kroky `None`, kalorie 500.

**Požadovaný assert contract:** SQL obsahuje `steps = coalesce(excluded.steps, health_connect_daily.steps)` a totéž pro `calories`.

**Meze:** Jen dvě metriky. Vazba: [CALC-HC-DAILY-MERGE](../../technika/health-connect-ingest-cas.md).

<a id="symbol-0dc47bc20eca1f57"></a>
#### 17. Opakovaný import denního souhrnu dá stejný příkaz

**ID:** `SYMBOL-0dc47bc20eca1f57` · **Funkce:** `335–354` · **Původní název:** `test_denni_souhrn_opakovany_import_je_bitove_stejny`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); tentýž payload (kroky, průměrný tep, zdroje dat) uložený dvakrát.

**Požadovaný assert contract:** Text obou zkompilovaných příkazů je shodný, parametry bez hodnot typu `datetime` ([`test_denni_souhrn_opakovany_import_je_bitove_stejny._stable`](#symbol-042945e939c51492)) jsou shodné a parametr `date` je shodný.

**Meze:** Časové razítko zápisu se ze srovnání vyjímá. Vazba: [CALC-HC-DAILY-MERGE](../../technika/health-connect-ingest-cas.md).

<a id="symbol-d2c5d760954e0e79"></a>
#### 18. Denní souhrn se zapíše pod přihlášeného uživatele

**ID:** `SYMBOL-d2c5d760954e0e79` · **Funkce:** `357–367` · **Původní název:** `test_denni_souhrn_pise_vzdy_pod_id_prihlaseneho_uzivatele`

**Příprava:** Atrapa [`FakeDB`](#symbol-720e738b3d07a216); uživatel s id 42.

**Požadovaný assert contract:** Parametr `user_id` posledního příkazu je 42.

**Meze:** Jen parametr příkazu. Vazba: [CALC-HC-DAILY-MERGE](../../technika/health-connect-ingest-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-health-connect-dedup-aud8-042"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_health_connect_dedup_aud8_042.py` · **Umístění:** `1–367` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje pět vlastností (A dedup, B determinismus, C viditelná ztráta, D schéma, E idempotence) a běh bez PostgreSQL. Na úrovni modulu nastaví čtyři proměnné prostředí (syntetické hodnoty se neopisují), importuje `routers.health_connect` jako `hc`, modely, schémata a `utils.health_connect_dedup.dedup_hr_points` a definuje `T0` a `USER`.

<a id="symbol-fc751c134589c2af"></a>
#### `_p`

**ID:** `SYMBOL-fc751c134589c2af` · **Umístění:** `54–59` · **Role:** pomocná definice

Vstupy: posun v minutách, tep, zdroj (výchozí prázdný) a sekundy. Vrátí `HRPoint` v čase `T0` plus posun. Podle výskytu jména ve zdroji ho používá 8 z 18 případů modulu (č. 1, 2, 3, 4, 7, 8, 10, 11).

<a id="symbol-586278706b991d13"></a>
#### `_FakeResult`

**ID:** `SYMBOL-586278706b991d13` · **Umístění:** `65–72` · **Role:** pomocná definice

Třída: výsledek atrapy s metodou `fetchall`, která vrátí tolik řádků, kolik určil počet. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nevolá přímo; používá ho helper [`FakeDB`](#symbol-720e738b3d07a216).

<a id="symbol-d75895c2c98ec150"></a>
#### `_FakeResult.__init__` (metoda třídy)

**ID:** `SYMBOL-d75895c2c98ec150` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-586278706b991d13)

Konstruktor: uloží počet řádků.

<a id="symbol-6ae268dfb2e03281"></a>
#### `_FakeResult.fetchall` (metoda třídy)

**ID:** `SYMBOL-6ae268dfb2e03281` · **Umístění:** `69–72` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-586278706b991d13)

Vrátí seznam n jednoprvkových n-tic; komentář: atrapa předstírá, že řádky byly nové.

<a id="symbol-720e738b3d07a216"></a>
#### `FakeDB`

**ID:** `SYMBOL-720e738b3d07a216` · **Umístění:** `75–85` · **Role:** pomocná definice

Třída: atrapa databáze, která si ukládá příkazy a počítá commity. Podle výskytu jména ve zdroji ho používá 7 z 18 případů modulu (č. 10, 11, 12, 15, 16, 17, 18).

<a id="symbol-f95d7a2e8d6cdfda"></a>
#### `FakeDB.__init__` (metoda třídy)

**ID:** `SYMBOL-f95d7a2e8d6cdfda` · **Umístění:** `76–78` · **Role:** pomocná definice · **Vlastník:** [`FakeDB`](#symbol-720e738b3d07a216)

Konstruktor: prázdný seznam `statements` a `commits = 0`.

<a id="symbol-b1b05be45cda03e2"></a>
#### `FakeDB.execute` (metoda třídy)

**ID:** `SYMBOL-b1b05be45cda03e2` · **Umístění:** `80–82` · **Role:** pomocná definice · **Vlastník:** [`FakeDB`](#symbol-720e738b3d07a216)

Asynchronní metoda: uloží příkaz a vrátí [`_FakeResult`](#symbol-586278706b991d13) s počtem z [`_inserted_row_count`](#symbol-ee638fc5dc294051).

<a id="symbol-7cb791c7851d7f82"></a>
#### `FakeDB.commit` (metoda třídy)

**ID:** `SYMBOL-7cb791c7851d7f82` · **Umístění:** `84–85` · **Role:** pomocná definice · **Vlastník:** [`FakeDB`](#symbol-720e738b3d07a216)

Asynchronní metoda: zvýší `commits` o 1.

<a id="symbol-7e08d4006e75f0a9"></a>
#### `_compiled`

**ID:** `SYMBOL-7e08d4006e75f0a9` · **Umístění:** `88–89` · **Role:** pomocná definice

Zkompiluje příkaz dialektem PostgreSQL. Podle výskytu jména ve zdroji ho používá 6 z 18 případů modulu (č. 10, 11, 15, 16, 17, 18); dále helper [`_inserted_row_count`](#symbol-ee638fc5dc294051).

<a id="symbol-ee638fc5dc294051"></a>
#### `_inserted_row_count`

**ID:** `SYMBOL-ee638fc5dc294051` · **Umístění:** `92–97` · **Role:** pomocná definice

Spočítá parametry `heart_rate_m<číslo>` zkompilovaného příkazu; bez nich vrátí 1, je-li parametr `heart_rate`, jinak 0. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nevolá přímo; používá ho helper [`FakeDB`](#symbol-720e738b3d07a216).

<a id="symbol-a61a1f13ff07462f"></a>
#### `_call`

**ID:** `SYMBOL-a61a1f13ff07462f` · **Umístění:** `100–101` · **Role:** pomocná definice

Spustí korutinu přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá 7 z 18 případů modulu (č. 10, 11, 12, 15, 16, 17, 18).

<a id="symbol-c41b2060cb3298a0"></a>
#### `_unique_keys`

**ID:** `SYMBOL-c41b2060cb3298a0` · **Umístění:** `275–280` · **Role:** pomocná definice

Vrátí množinu seřazených n-tic jmen sloupců unikátních constraintů modelu. Podle výskytu jména ve zdroji ho používají 2 z 18 případů modulu (č. 13, 14).

<a id="symbol-042945e939c51492"></a>
#### `test_denni_souhrn_opakovany_import_je_bitove_stejny._stable` (vnořená funkce)

**ID:** `SYMBOL-042945e939c51492` · **Umístění:** `346–351` · **Role:** pomocná definice · **Vlastník:** [případ 3.17 `test_denni_souhrn_opakovany_import_je_bitove_stejny`](#symbol-0dc47bc20eca1f57)

Vnořená funkce: z parametrů zkompilovaného příkazu vrátí slovník bez hodnot typu `datetime` (komentář: čas zápisu se smí lišit). Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 17 na ř. 353.

## Modul 4: `test_heartbeat_hc_permissions_2026_09_21b.py`

**Zdroj:** `backend/tests/test_heartbeat_hc_permissions_2026_09_21b.py`

Serverový modul z 21. 9. 2026 hlídá pole `hc_permissions_granted` v tepu telefonu na každé vrstvě: schéma přijme tři stavy, model a migrace 0085 mají nullable sloupec bez výchozí hodnoty, služba pole propisuje a dohled vyhodnotí `False` jako nález `degraded`, `None` bez nálezu a `True` jako `ok`. Vyhodnocení volá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) přes helper [`_evaluate`](#symbol-02a1afeb16b3ed9f). Definuje konstanty `FIELD` a `TH` (výchozí `Thresholds()`) a cestu k migraci odvozenou od umístění testu. Syntetické proměnné prostředí se neopisují. Přijatá reference: [příjem provozního tepu](../backend/provozni-tep-prijem.md). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py`; jejich popis je v přijaté referenci [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) a v tomto balíku se `conftest.py` znovu nečetl. Popis přípravy vychází z volání v testu, z docstringu a z této reference. Oba asynchronní případy mají značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-9f48061ce5be746b"></a>
#### 1. Schéma tepu přijme tři stavy pole

**ID:** `SYMBOL-9f48061ce5be746b` · **Funkce:** `110–113` · **Dekorátor:** ř. 109 · **Původní název:** `test_schema_prijme_vsechny_tri_stavy`

**Příprava:** Parametrizace `value`: `True`, `False` a `None`, tedy 3 instance; `MonitorHeartbeatIn` se syntetickým `device_id`.

**Požadovaný assert contract:** Pole `hc_permissions_granted` má přesně zadanou hodnotu (`is`).

**Meze:** Přísnost `extra="forbid"` se zde nekontroluje. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-cbd9edfb984d5a0a"></a>
#### 2. Bez pole je výchozí `None`

**ID:** `SYMBOL-cbd9edfb984d5a0a` · **Funkce:** `116–120` · **Původní název:** `test_schema_default_je_none_ne_false`

**Příprava:** `MonitorHeartbeatIn` jen s `device_id`.

**Požadovaný assert contract:** Pole je `None`.

**Meze:** Bez dalších polí. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-4c3ef3cff6fd7bc4"></a>
#### 3. Nesmysl v poli schéma odmítne

**ID:** `SYMBOL-4c3ef3cff6fd7bc4` · **Funkce:** `123–127` · **Původní název:** `test_schema_odmitne_nebool`

**Příprava:** Hodnota `"maybe"`.

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Docstring zmiňuje i číslo a řetězec „ano“; test zkouší jen `"maybe"`. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-ce40d877b4dc6f89"></a>
#### 4. Schéma tepu stále nemá desetinné pole

**ID:** `SYMBOL-ce40d877b4dc6f89` · **Funkce:** `130–137` · **Původní název:** `test_schema_stale_nema_float`

**Příprava:** Pole `MonitorHeartbeatIn.model_fields`.

**Požadovaný assert contract:** Žádná anotace nemá v textu `float`.

**Meze:** Kontrola textu anotací. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-d7f4bee84c70d618"></a>
#### 5. Sloupec modelu je nullable Boolean bez výchozí hodnoty

**ID:** `SYMBOL-d7f4bee84c70d618` · **Funkce:** `145–151` · **Původní název:** `test_model_ma_sloupec_nullable_boolean_bez_defaultu`

**Příprava:** Sloupec `hc_permissions_granted` modelu `DeviceMonitorHeartbeat`.

**Požadovaný assert contract:** Typ je `Boolean`, `nullable` je `True` a `default` i `server_default` jsou `None`.

**Meze:** Model, ne databáze. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-ec7f95519ec129af"></a>
#### 6. Migrace 0085 přidává právě tento sloupec

**ID:** `SYMBOL-ec7f95519ec129af` · **Funkce:** `154–171` · **Původní název:** `test_migrace_0085_pridava_presne_tenhle_sloupec`

**Příprava:** Soubor migrace `0085_device_monitor_heartbeat_hc_permissions.py` se čte a parsuje modulem `ast`; vezmou se přiřazení konstant nejvyšší úrovně.

**Požadovaný assert contract:** Soubor existuje; `revision` je `0085`, `down_revision` `0084`, `TABLE` se rovná jménu tabulky modelu a `COLUMN` jménu pole.

**Meze:** Tělo `upgrade` se nekontroluje; soubor migrace se zde nečetl. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-e5a57ad7e33a9928"></a>
#### 7. Revize 0085 má jediný soubor

**ID:** `SYMBOL-e5a57ad7e33a9928` · **Funkce:** `174–178` · **Původní název:** `test_migrace_0085_je_jedina_s_touhle_revizi`

**Příprava:** Seznam `migrations/versions/0085_*.py`.

**Požadovaný assert contract:** Seznam je právě jméno očekávané migrace.

**Meze:** Jiné duplicitní revize se nekontrolují. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-17ac6051112a20e1"></a>
#### 8. Služba tepu pole propisuje

**ID:** `SYMBOL-17ac6051112a20e1` · **Funkce:** `181–185` · **Původní název:** `test_service_pole_propisuje_do_radku`

**Příprava:** Čte `monitor_heartbeat_service._MAPPED_FIELDS`.

**Požadovaný assert contract:** `hc_permissions_granted` je v seznamu.

**Meze:** Zápis do databáze ověřují případy 14 a 15. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-b290a063099a77f7"></a>
#### 9. `False` dá nález `degraded`

**ID:** `SYMBOL-b290a063099a77f7` · **Funkce:** `193–200` · **Původní název:** `test_false_je_nalez_degraded_ne_critical`

**Příprava:** Čas 21. 9. 2026 1:00 UTC; tep z [`_healthy_hb`](#symbol-e8f38ed7edc80982) s `False`; vyhodnocení [`_evaluate`](#symbol-02a1afeb16b3ed9f).

**Požadovaný assert contract:** V `reasons` je `hc_permissions_missing`, `state` je `degraded` a `permissions` má pole `False`.

**Meze:** Jedna situace se zdravým tepem a čerstvým CGM. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-b6d77045e54beeb2"></a>
#### 10. `None` nedá nález a stav zůstane `ok`

**ID:** `SYMBOL-b6d77045e54beeb2` · **Funkce:** `203–218` · **Původní název:** `test_none_neni_false_a_nedava_nalez`

**Příprava:** Tep bez pole a tep s explicitním `None`.

**Požadovaný assert contract:** Bez pole: v `reasons` není `hc_permissions_missing` ani `hc_permissions_unknown`, `state` je `ok` a `permissions` obsahuje pole s `None`. S explicitním `None`: stejné `reasons` a pole `None`.

**Meze:** Vliv brány verze appky (modul 2) případ nezkoumá; tep nemá `app_version`. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-644e0ecc23447457"></a>
#### 11. `True` je bez nálezu

**ID:** `SYMBOL-644e0ecc23447457` · **Funkce:** `221–226` · **Původní název:** `test_true_je_zelena`

**Příprava:** Tep s `True`.

**Požadovaný assert contract:** V `reasons` není `hc_permissions_missing`, `state` je `ok` a pole je `True`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-1e3245a6d2337f5c"></a>
#### 12. Pole je vnořené, ne nový klíč pacienta

**ID:** `SYMBOL-1e3245a6d2337f5c` · **Funkce:** `229–238` · **Původní název:** `test_hc_pole_je_vnorene_ne_novy_klic_pacienta`

**Příprava:** Tep s `False`.

**Požadovaný assert contract:** Klíče výsledku jsou přesně `label`, `state`, `reasons`, `cgm`, `night_window`, `heartbeat`, `permissions`, `watchdog` a `app`.

**Meze:** Allow-list dohledu z docstringu se zde nečte. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-dc3be562ebe2b793"></a>
#### 13. Výsledek vyhodnocení nemá desetinná čísla

**ID:** `SYMBOL-dc3be562ebe2b793` · **Funkce:** `252–255` · **Původní název:** `test_vystup_stale_bez_floatu`

**Příprava:** Tep s `False`; hodnoty projde [`_walk`](#symbol-bbdd6fb361bec11d).

**Požadovaný assert contract:** Žádná hodnota není typu `float`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-f5aea6feae73f80a"></a>
#### 14. Endpoint tepu přijme a uloží tři stavy

**ID:** `SYMBOL-f5aea6feae73f80a` · **Funkce:** `265–283` · **Dekorátor:** ř. 263–264 · **Původní název:** `test_endpoint_prijme_a_ulozi_tri_stavy`

**Příprava:** Parametrizace `value` (`True`, `False`, `None`), tedy 3 instance; `POST /api/v1/monitor-heartbeat` s `device_id` podle hodnoty. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Status 200 a uložený řádek uživatele a zařízení má pole přesně `value`.

**Meze:** Jde přes skutečnou databázi a HTTP klienta fixture. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

<a id="symbol-5d3e895460f2b9cf"></a>
#### 15. Další tep bez pole přepíše hodnotu na NULL

**ID:** `SYMBOL-5d3e895460f2b9cf` · **Funkce:** `287–305` · **Dekorátor:** ř. 286 · **Původní název:** `test_endpoint_dalsi_tep_bez_pole_prepise_na_null`

**Příprava:** Dva tepy téhož zařízení: s `False` a bez pole. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Oba vrátí 200 a řádek má pole `None`.

**Meze:** Jen jedno zařízení. Vazba: bez CALC karty (případ kontroluje schéma, model, migraci nebo vyhodnocení oprávnění v dohledu, ne glykemický výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-heartbeat-hc-permissions-2026-09-21b"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_heartbeat_hc_permissions_2026_09_21b.py` · **Umístění:** `1–310` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje pořadí nasazení (backend první), tři stavy pole a proč `None` nedává nález. Na úrovni modulu nastaví pět proměnných prostředí (syntetické hodnoty se neopisují), importuje model, schéma, `monitor_heartbeat_service` a `Thresholds`/`evaluate_patient` a definuje `FIELD`, `TH`, `_BACKEND` a `_MIGRATION`. Na konci souboru jsou řádky komentářů „EOF buffer“.

<a id="symbol-cd08296994ac71b9"></a>
#### `_utc`

**ID:** `SYMBOL-cd08296994ac71b9` · **Umístění:** `57–58` · **Role:** pomocná definice

Vrátí `datetime` z argumentů v UTC. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 9, 10, 11, 12, 13).

<a id="symbol-e8f38ed7edc80982"></a>
#### `_healthy_hb`

**ID:** `SYMBOL-e8f38ed7edc80982` · **Umístění:** `61–81` · **Role:** pomocná definice

Vstupy: čas a přepsání. Vrátí slovník zdravého tepu (přijat před 5 min, monitorování, služba, zdroj `dexcom_g7`, hlídač za 40 min, oprávnění a DND `True`, CGM připojené) bez pole Health Connect, doplněný o přepsání. Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 9, 10, 11, 12, 13).

<a id="symbol-7aa824e7e87b71a1"></a>
#### `_series`

**ID:** `SYMBOL-7aa824e7e87b71a1` · **Umístění:** `84–85` · **Role:** pomocná definice

Vrátí seznam časů od konce zpět po krocích (výchozí 5 min) až do zadaného počtu minut. Podle výskytu jména ve zdroji ho žádný z 15 případů modulu nevolá přímo; používá ho helper [`_evaluate`](#symbol-02a1afeb16b3ed9f).

<a id="symbol-02a1afeb16b3ed9f"></a>
#### `_evaluate`

**ID:** `SYMBOL-02a1afeb16b3ed9f` · **Umístění:** `88–101` · **Role:** pomocná definice

Zavolá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s pacientem `P-x`, CGM před 4 minutami, nocí 180 minut z [`_series`](#symbol-7aa824e7e87b71a1), tepem, `TH` a `hc_expected=True` (komentář B7: Health Connect se očekává). Podle výskytu jména ve zdroji ho používá 5 z 15 případů modulu (č. 9, 10, 11, 12, 13).

<a id="symbol-bbdd6fb361bec11d"></a>
#### `_walk`

**ID:** `SYMBOL-bbdd6fb361bec11d` · **Umístění:** `241–249` · **Role:** pomocná definice

Rekurzivní generátor: projde slovníky a seznamy a vrátí listové hodnoty. Podle výskytu jména ve zdroji ho používá 1 z 15 případů modulu (č. 13).

## Modul 5: `test_input_hardening_2026_08.py`

**Zdroj:** `backend/tests/test_input_hardening_2026_08.py`

Serverový modul z 28. 8. 2026 (doplněný blokem K2 3. 9. 2026) hlídá tvrdé meze vstupů: strop délky seznamů v `POST /sync/push`, povolené hostitele regionu LibreLinkUp, dolní mez času přepočtu IOB, odmítnutí NaN a nekonečna v číselných polích, glykémii z budoucnosti a shodu mezí HbA1c a hmotnosti s check constraintem databáze. Případy importují schémata a routery uvnitř funkce a volají hlavně validaci Pydantic, případně čtou konstanty, funkci polleru `_safe_host` nebo constrainty modelů; žádný endpoint nevolají. Konstanta `POISON` je trojice nekonečno, minus nekonečno a NaN. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-5c0e7213b7270b49"></a>
#### 1. Push s příliš mnoha glykémiemi se odmítne

**ID:** `SYMBOL-5c0e7213b7270b49` · **Funkce:** `45–54` · **Původní název:** `test_sync_push_rejects_oversized_glucose_list`

**Příprava:** Tři položky z [`_glucose_item`](#symbol-49c2083bd1d7cc6c) a `MAX_PUSH_GLUCOSE_READINGS + 1` položek; `SyncPushRequest`.

**Požadovaný assert contract:** Malý push projde; velký vyhodí `ValidationError` s `too_long`.

**Meze:** Hodnota stropu se nečte, jen strop plus jedna. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-a754741960c3caaa"></a>
#### 2. Push s příliš mnoha jídly nebo dávkami se odmítne

**ID:** `SYMBOL-a754741960c3caaa` · **Funkce:** `57–82` · **Původní název:** `test_sync_push_rejects_oversized_meal_and_insulin_lists`

**Příprava:** Jedno jídlo a jedna dávka zopakované `MAX_PUSH_MEAL_EVENTS + 1` a `MAX_PUSH_INSULIN_DOSES + 1` krát.

**Požadovaný assert contract:** Oba `SyncPushRequest` vyhodí `ValidationError`.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-69726b7b9b8dcd23"></a>
#### 3. Region LibreLinkUp přijme hostitele Abbott

**ID:** `SYMBOL-69726b7b9b8dcd23` · **Funkce:** `96–100` · **Dekorátor:** ř. 87–95 · **Původní název:** `test_libre_region_allows_abbott_hosts`

**Příprava:** Parametrizace `region`: `api-eu.libreview.io`, `api-eu2.libreview.io`, `api-us.libreview.io` a `api.libreview.io`, tedy 4 instance; `LibreConnectRequest` s e-mailem a heslem atrap (neopisují se).

**Požadovaný assert contract:** `region` zůstane beze změny.

**Meze:** Jen čtyři hostitelé. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-b1fbac12dd7a882b"></a>
#### 4. Jiný region se odmítne

**ID:** `SYMBOL-b1fbac12dd7a882b` · **Funkce:** `116–120` · **Dekorátor:** ř. 103–115 · **Původní název:** `test_libre_region_rejects_everything_else`

**Příprava:** Parametrizace `region`: lokální adresa, `localhost`, adresa metadat cloudu, cizí doména, útok příponou, schéma `http://`, port a prázdný řetězec, tedy 8 instancí.

**Požadovaný assert contract:** `LibreConnectRequest` vyhodí `ValidationError`.

**Meze:** Vzor regulárního výrazu se nečte. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-8841c7eb87823cc5"></a>
#### 5. Poller s neplatným uloženým regionem použije výchozího hostitele

**ID:** `SYMBOL-8841c7eb87823cc5` · **Funkce:** `123–132` · **Původní název:** `test_libre_poller_falls_back_to_default_host_for_bad_stored_region`

**Příprava:** [`_safe_host`](../backend/libre-server.md#symbol-fa841900f9e06991) a `_DEFAULT_HOST`.

**Požadovaný assert contract:** Platný hostitel se vrátí malými písmeny; adresa metadat, `None` a prázdný řetězec vrátí `_DEFAULT_HOST`.

**Meze:** Jen pět hodnot. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-1c9181ec33b30913"></a>
#### 6. Přepočet IOB ořízne prastarý počáteční čas

**ID:** `SYMBOL-1c9181ec33b30913` · **Funkce:** `137–143` · **Původní název:** `test_iob_recalculate_clamps_ancient_from_timestamp`

**Příprava:** `RecalculateRequest` s časem 1. 1. 1900.

**Požadovaný assert contract:** `from_timestamp` není `None` a je nejvýše o minutu dřív než teď minus `MAX_RECALC_WINDOW_DAYS`.

**Meze:** Výpočet IOB se nespouští; jen validace modelu. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-ba7844713bb00128"></a>
#### 7. Plný přepočet IOB ořízne starý čas a čerstvý ponechá

**ID:** `SYMBOL-ba7844713bb00128` · **Funkce:** `146–154` · **Původní název:** `test_iob_full_recalculate_clamps_and_keeps_recent_value`

**Příprava:** `FullRecalculateRequest` s časem 1900 a s časem před 3 dny.

**Požadovaný assert contract:** Starý čas se ořízne na okno `MAX_FULL_RECALC_WINDOW_DAYS` (tolerance minuta); čas před 3 dny zůstane beze změny.

**Meze:** Jen validace modelu. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-f9686c92c30c4c17"></a>
#### 8. Počet časů nových dávek je omezený

**ID:** `SYMBOL-f9686c92c30c4c17` · **Funkce:** `157–162` · **Původní název:** `test_iob_recalculate_limits_new_dose_timestamps`

**Příprava:** `new_dose_timestamps` s `MAX_NEW_DOSE_TIMESTAMPS + 1` položkami.

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Jen strop plus jedna. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-a5d80d2160cc54a1"></a>
#### 9. Hmotnost nepřijme NaN ani nekonečno

**ID:** `SYMBOL-a5d80d2160cc54a1` · **Funkce:** `171–181` · **Dekorátor:** ř. 170 · **Původní název:** `test_weight_reading_rejects_non_finite_value`

**Příprava:** Parametrizace `bad` z `POISON`, tedy 3 instance; `ReadingCreate` z `routers.health_readings`.

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Rozbití synchronizace popisuje jen docstring. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-e2d0d5563e80a34b"></a>
#### 10. Glykémie nepřijme NaN ani nekonečno

**ID:** `SYMBOL-e2d0d5563e80a34b` · **Funkce:** `185–189` · **Dekorátor:** ř. 184 · **Původní název:** `test_glucose_item_rejects_non_finite_value`

**Příprava:** Parametrizace `bad` z `POISON`, tedy 3 instance; `GlucoseReadingItem` z [`_glucose_item`](#symbol-49c2083bd1d7cc6c).

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-8e7a45766488e3f2"></a>
#### 11. Těla požadavků nepřijmou NaN ani nekonečno

**ID:** `SYMBOL-8e7a45766488e3f2` · **Funkce:** `192–261` · **Původní název:** `test_every_request_body_model_rejects_non_finite_floats`

**Příprava:** Importuje `main.app` a projde těla požadavků rout; schéma `__pydantic_core_schema__` prochází vnořená funkce [`test_every_request_body_model_rejects_non_finite_floats.walk_schema`](#symbol-f7f4145677db00ab). Výjimky: `portions` a `carbs_grams` modelu `SuggestRequest` kalkulačky.

**Požadovaný assert contract:** Zkontroluje se víc než 20 těl a mimo dvě výjimky žádné desetinné pole nemá účinné `allow_inf_nan` jiné než `False`.

**Meze:** Výjimky jsou výčtem v testu; jejich vlastní validátory hlídají případy 12 a 13. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-5a71ca1b51e9f3c4"></a>
#### 12. Porce kalkulačky si drží vlastní kód chyby

**ID:** `SYMBOL-5a71ca1b51e9f3c4` · **Funkce:** `264–271` · **Původní název:** `test_bolus_portions_keeps_its_own_machine_readable_error_code`

**Příprava:** `SuggestRequest` s `portions` NaN.

**Požadovaný assert contract:** Typ první chyby je `portions_not_finite`.

**Meze:** Česká hláška se nekontroluje. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-b90cf13495c3f425"></a>
#### 13. Číselná pole kalkulačky nepřijmou NaN ani nekonečno

**ID:** `SYMBOL-b90cf13495c3f425` · **Funkce:** `275–289` · **Dekorátor:** ř. 274 · **Původní název:** `test_bolus_request_rejects_non_finite_in_every_numeric_field`

**Příprava:** Parametrizace `bad` z `POISON`, tedy 3 instance; šest polí `SuggestRequest` a tři pole `ConfirmRequest`.

**Požadovaný assert contract:** Pro každé z polí vyhodí `ValidationError`.

**Meze:** Výpočet dávky se nespouští. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-e3cd99d1f51462ca"></a>
#### 14. Glykémie z budoucnosti se odmítne

**ID:** `SYMBOL-e3cd99d1f51462ca` · **Funkce:** `294–299` · **Původní název:** `test_glucose_reading_from_the_future_is_rejected`

**Příprava:** `GlucoseReadingItem` s časem 1. 1. 2099.

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Jen jedno datum. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-bec19761a63f9bdb"></a>
#### 15. Malý posun hodin se toleruje

**ID:** `SYMBOL-bec19761a63f9bdb` · **Funkce:** `302–308` · **Původní název:** `test_glucose_reading_tolerates_small_clock_skew`

**Příprava:** Čas teď plus 5 minut.

**Požadovaný assert contract:** Položka projde a má čas.

**Meze:** Jen 5 minut. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-6e73dfa8ba4b520f"></a>
#### 16. Mez budoucnosti glykémie navazuje na mez dávky

**ID:** `SYMBOL-6e73dfa8ba4b520f` · **Funkce:** `311–316` · **Původní název:** `test_glucose_future_guard_mirrors_the_insulin_one`

**Příprava:** `MAX_FUTURE_GLUCOSE_SKEW` a `MAX_FUTURE_DOSE_SKEW`.

**Požadovaný assert contract:** Mez dávky ≤ mez glykémie ≤ 1 h.

**Meze:** Konkrétní hodnoty se nečtou. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-f0684ee690e0332b"></a>
#### 17. HbA1c mimo meze databáze je chyba validace

**ID:** `SYMBOL-f0684ee690e0332b` · **Funkce:** `338–343` · **Dekorátor:** ř. 337 · **Původní název:** `test_hba1c_value_outside_db_constraint_is_a_validation_error`

**Příprava:** Parametrizace `bad`: 2,9, 20,1 a 51,0, tedy 3 instance; `Hba1cCreate` přes [`_reading`](#symbol-415f682d2be4eb2e).

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Komentář bloku uvádí HTTP 500 jako původní chybu; endpoint se nevolá. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-a88eba2c9e1f8458"></a>
#### 18. HbA1c v mezích projde

**ID:** `SYMBOL-a88eba2c9e1f8458` · **Funkce:** `347–351` · **Dekorátor:** ř. 346 · **Původní název:** `test_hba1c_accepts_the_whole_legitimate_range`

**Příprava:** Parametrizace `ok`: 3,0, 5,1 a 20,0, tedy 3 instance.

**Požadovaný assert contract:** Hodnota zůstane beze změny.

**Meze:** Jen tři hodnoty. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-d0fdffda3fe28d71"></a>
#### 19. Hmotnost mimo meze databáze je chyba validace

**ID:** `SYMBOL-d0fdffda3fe28d71` · **Funkce:** `355–359` · **Dekorátor:** ř. 354 · **Původní název:** `test_weight_value_outside_db_constraint_is_a_validation_error`

**Příprava:** Parametrizace `bad`: 19,9 a 300,1, tedy 2 instance; `WeightCreate`.

**Požadovaný assert contract:** Vyhodí `ValidationError`.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

<a id="symbol-d56f0c5c344f3879"></a>
#### 20. Meze vstupu odpovídají check constraintu modelu

**ID:** `SYMBOL-d56f0c5c344f3879` · **Funkce:** `366–400` · **Dekorátor:** ř. 362–365 · **Původní název:** `test_input_bounds_match_the_db_check_constraint`

**Příprava:** Parametrizace `(model_name, schema_name)`: HbA1c a hmotnost, tedy 2 instance. Z `CheckConstraint` modelu na `value` se regulárním výrazem vezmou dvě čísla; ze schématu metadata `ge` a `le`.

**Požadovaný assert contract:** Model má právě jeden check na `value` a `{ge, le}` schématu se rovná dvojici z constraintu.

**Meze:** Constraint modelu, ne databáze; předpokládá právě dvě čísla v textu constraintu. Vazba: bez CALC karty (případ kontroluje meze a validaci vstupu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-input-hardening-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_input_hardening_2026_08.py` · **Umístění:** `1–400` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje čtyři třídy vstupů bez meze a pojistku glykémie z budoucnosti; uvádí, že backend běží na jednom workeru. Importuje `math`, `uuid`, `pytest` a `ValidationError`; schémata a routery importují případy samy. Definuje `POISON`.

<a id="symbol-49c2083bd1d7cc6c"></a>
#### `_glucose_item`

**ID:** `SYMBOL-49c2083bd1d7cc6c` · **Umístění:** `34–42` · **Role:** pomocná definice

Vrátí slovník položky glykémie (5,5 mmol/l, čas před minutou, zdroj `manual`, nový klíč idempotence) doplněný o argumenty. Podle výskytu jména ve zdroji ho používají 4 z 20 případů modulu (č. 1, 10, 14, 15).

<a id="symbol-f7f4145677db00ab"></a>
#### `test_every_request_body_model_rejects_non_finite_floats.walk_schema` (vnořená funkce)

**ID:** `SYMBOL-f7f4145677db00ab` · **Umístění:** `207–226` · **Role:** pomocná definice · **Vlastník:** [případ 5.11 `test_every_request_body_model_rejects_non_finite_floats`](#symbol-8e7a45766488e3f2)

Vnořená rekurzivní funkce: projde schéma, u typu `model` převezme `allow_inf_nan` z konfigurace, u typu `float` přidá cestu do `offenders`, pokud účinná hodnota není `False`; hlídá cykly množinou `seen`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 11 na ř. 238.

<a id="symbol-415f682d2be4eb2e"></a>
#### `_reading`

**ID:** `SYMBOL-415f682d2be4eb2e` · **Umístění:** `329–334` · **Role:** pomocná definice

Vstupy: model a hodnota. Vytvoří model s časem teď, hodnotou a novým klíčem idempotence. Podle výskytu jména ve zdroji ho používají 3 z 20 případů modulu (č. 17, 18, 19).

## Modul 6: `test_integrace_v4_2026_09_2x.py`

**Zdroj:** `backend/tests/test_integrace_v4_2026_09_2x.py`

Serverový modul V4-H (26. 9. 2026) hlídá integrace: skóre spánku Oura z `/daily_sleep` (INT02), stránkování denních endpointů Oura (INT03), hlídač Oury podle času měření (INT13), chování denního stahování Garmin při chybě 429 a prázdných dnech (INT09), ranní zátěž jen z čerstvé noci (INT10), kotvu Health Connect (GAP01), prahy čerstvosti metrik Garmin v dohledu (GAP02), opětovné vytvoření smazané kategorie jídla (GAP03) a příznaky CGM guardu kolem konce senzoru (GAP04). Atrapy klienta Oura, databáze a klienta Garmin jsou vlastní pomocné třídy a funkce modulu; služby se volají přes `asyncio.run`. Docstring tvrdí, že každý test na kódu před V4-H padal; je to tvrzení autora testu, ne zde provedený běh. Konstanty `UTC` a `_NOW` (26. 9. 2026 12:00 UTC). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py`; jejich popis je v přijaté referenci [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) a v tomto balíku se `conftest.py` znovu nečetl. Popis přípravy vychází z volání v testu, z docstringu a z této reference. Jediný asynchronní případ (25) má značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-b8774485f2f247e6"></a>
#### 1. Skóre spánku se bere z `/daily_sleep`, ne z připravenosti

**ID:** `SYMBOL-b8774485f2f247e6` · **Funkce:** `137–150` · **Původní název:** `test_int02_skore_spanku_je_z_daily_sleep_ne_z_readiness`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). Endpoint `sleep` vrátí den 25. 9. s připraveností 83, `daily_sleep` skóre 71.

**Požadovaný assert contract:** Přidá se jeden řádek `OuraDailySleep` se `score` 71 a stav je `completed`.

**Meze:** Jedna noc. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-c6a503e645ce5e38"></a>
#### 2. Bez `/daily_sleep` je skóre neznámé

**ID:** `SYMBOL-c6a503e645ce5e38` · **Funkce:** `153–161` · **Původní název:** `test_int02_bez_daily_sleep_je_skore_nezname_ne_pripravenost`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). Jen endpoint `sleep` s připraveností 83.

**Požadovaný assert contract:** První přidaný `OuraDailySleep` má `score` `None`.

**Meze:** Stav synchronizace se nekontroluje. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-9047095c6a2b1b15"></a>
#### 3. Historický řádek s připraveností se nepřepíše

**ID:** `SYMBOL-9047095c6a2b1b15` · **Funkce:** `164–176` · **Původní název:** `test_int02_historicky_radek_s_pripravenosti_se_neprepisuje`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). Atrapa databáze vrátí pro 20. 9. existující řádek se `score` 83 (dřívější kód tam uložil připravenost); `daily_sleep` vrátí 71.

**Požadovaný assert contract:** Existující řádek má dál `score` 83.

**Meze:** Jak se pozná „historický“ řádek, test nekontroluje; dokládá jen výsledek pro shodu skóre s připraveností. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-a881a1a0d8f60a60"></a>
#### 4. Řádek nového kódu se aktualizuje

**ID:** `SYMBOL-a881a1a0d8f60a60` · **Funkce:** `179–190` · **Původní název:** `test_int02_novy_radek_se_skore_spanku_se_aktualizuje`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). Existující řádek 25. 9. se `score` 70 (různým od připravenosti 83); `daily_sleep` vrátí 74.

**Požadovaný assert contract:** `score` řádku je 74.

**Meze:** Jedna noc. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-a4c94d55fb59d131"></a>
#### 5. Denní endpointy Oura stáhnou obě stránky

**ID:** `SYMBOL-a4c94d55fb59d131` · **Funkce:** `197–215` · **Původní název:** `test_int03_denni_endpointy_stahnou_vsechny_stranky`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). `sleep` a `daily_readiness` mají po dvou stránkách s tokenem `t1`; `days_back` 90.

**Požadovaný assert contract:** Výsledek má `sleep` 2, `readiness` 2 a stav `completed`; volání `daily_readiness` měla tokeny `None` a `t1`.

**Meze:** Jen dvě stránky. Vazba: bez CALC karty (případ kontroluje stránkování nebo stav synchronizace, ne výpočet hodnoty).

<a id="symbol-6be0e10ac9a17f71"></a>
#### 6. Smyčka tokenu skončí stavem `partial`

**ID:** `SYMBOL-6be0e10ac9a17f71` · **Funkce:** `218–225` · **Původní název:** `test_int03_smycka_tokenu_je_partial_ne_completed`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). `daily_readiness` vrací pořád tentýž `next_token`.

**Požadovaný assert contract:** Stav je `partial`, `readiness` je v `errors` a volání `daily_readiness` jsou nejvýše 3.

**Meze:** Komentář mluví o zastavení na druhém stejném tokenu; kód připouští až 3 volání. Vazba: bez CALC karty (případ kontroluje stránkování nebo stav synchronizace, ne výpočet hodnoty).

<a id="symbol-3ebf9fb620bc6432"></a>
#### 7. Výsledek synchronizace nese čas posledního měření

**ID:** `SYMBOL-3ebf9fb620bc6432` · **Funkce:** `228–232` · **Původní název:** `test_int03_sync_vraci_cas_posledniho_mereni`

**Příprava:** Synchronizace Oura [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) přes [`_run_oura_sync`](#symbol-b6785d575fbeb92b) s atrapou [`_FakeOuraClient`](#symbol-caf4720773d9d99d) a databází [`_FakeDb`](#symbol-6f7c6b899ac39f6c). Bez dat.

**Požadovaný assert contract:** Klíč `latest_measurement_at` ve výsledku je.

**Meze:** Hodnota se nekontroluje (smí být `None`). Vazba: bez CALC karty (případ kontroluje stránkování nebo stav synchronizace, ne výpočet hodnoty).

<a id="symbol-cc70748802b97925"></a>
#### 8. Přepisování starého dne neodsune poplach hlídače Oury

**ID:** `SYMBOL-cc70748802b97925` · **Funkce:** `254–269` · **Původní název:** `test_int13_prepisovani_stareho_dne_neodsouva_ingest_stale`

**Příprava:** Fixture [`ws_log`](#symbol-e4e6cb5fdbc4e0e8); 13 volání [`_check_oura_ingest_health`](../backend/oura-sber.md#symbol-b36a9fbb8af24e3f) po 6 h od 1. 9. 2026 6:00 UTC, pokaždé `completed` se 7 řádky spánku, připravenosti a SpO2 a stále stejným `latest_measurement_at`.

**Požadovaný assert contract:** První chyba přijde na tiku 8 (po 48 h) a jediný druh zalogované události je `wearables.oura.ingest_stale`.

**Meze:** Logger je nahrazen lambdou fixture; skutečné logování se neověřuje. Vazba: bez CALC karty (případ kontroluje stránkování nebo stav synchronizace, ne výpočet hodnoty).

<a id="symbol-18099081bf4aeea3"></a>
#### 9. Nové měření hodiny hlídače resetuje

**ID:** `SYMBOL-18099081bf4aeea3` · **Funkce:** `272–280` · **Původní název:** `test_int13_nove_mereni_hodiny_resetuje`

**Příprava:** Fixture [`ws_log`](#symbol-e4e6cb5fdbc4e0e8); 13 tiků po 6 h, `latest_measurement_at` vždy hodinu před tikem.

**Požadovaný assert contract:** Žádná chyba se nezaloguje.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje stránkování nebo stav synchronizace, ne výpočet hodnoty).

<a id="symbol-b7deaed5e9504da9"></a>
#### 10. Chyba 429 zastaví zpětné stahování a nic se neuloží

**ID:** `SYMBOL-b7deaed5e9504da9` · **Funkce:** `353–364` · **Původní název:** `test_int09_429_u_vsech_volani_zastavi_backfill_a_nic_neulozi`

**Příprava:** Služba Garmin z [`_garmin_service`](#symbol-88cebaa0572563b3) s klientem [`_Api`](#symbol-31a9a9f9d1b29128), jehož metody `get_*` řídí vnořená funkce `_b` případu. Vyhazuje `GarminConnectTooManyRequestsError`; [`GarminService.backfill`](../backend/garmin-denni-souhrny.md#symbol-613c8fde4bcce0eb) na 5 dní.

**Požadovaný assert contract:** `rate_limited` je `True`, `fetched` 0, žádný upsert a odklad je jednou 24 h.

**Meze:** Garmin klient je atrapa; síť se nevolá. Vazba: bez CALC karty (případ kontroluje chování denního stahování Garmin při chybách).

<a id="symbol-3bdc80f3b5378231"></a>
#### 11. Den se selháním všech metrik se neuloží

**ID:** `SYMBOL-3bdc80f3b5378231` · **Funkce:** `367–375` · **Původní název:** `test_int09_vsechny_metriky_selhaly_den_se_neulozi`

**Příprava:** Služba Garmin z [`_garmin_service`](#symbol-88cebaa0572563b3) s klientem [`_Api`](#symbol-31a9a9f9d1b29128), jehož metody `get_*` řídí vnořená funkce `_b` případu. Vyhazuje `RuntimeError`; backfill na 3 dny.

**Požadovaný assert contract:** Žádný upsert, `fetched` 0 a `failed_days` 3.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje chování denního stahování Garmin při chybách).

<a id="symbol-a0fe3a5464fcf617"></a>
#### 12. Den s částí metrik se uloží

**ID:** `SYMBOL-a0fe3a5464fcf617` · **Funkce:** `378–387` · **Původní název:** `test_int09_cast_metrik_prosla_den_se_ulozi`

**Příprava:** Služba Garmin z [`_garmin_service`](#symbol-88cebaa0572563b3) s klientem [`_Api`](#symbol-31a9a9f9d1b29128), jehož metody `get_*` řídí vnořená funkce `_b` případu. Kroky vrátí 4000, ostatní vyhazují; backfill na 2 dny.

**Požadovaný assert contract:** Dva upserty a oba souhrny mají kroky 4000.

**Meze:** Jen kroky. Vazba: bez CALC karty (případ kontroluje chování denního stahování Garmin při chybách).

<a id="symbol-93792b988908c72e"></a>
#### 13. Prázdný existující den se dožene, den s daty ne

**ID:** `SYMBOL-93792b988908c72e` · **Funkce:** `390–412` · **Původní název:** `test_int09_prazdny_existujici_radek_se_dozene`

**Příprava:** Služba Garmin z [`_garmin_service`](#symbol-88cebaa0572563b3) s klientem [`_Api`](#symbol-31a9a9f9d1b29128), jehož metody `get_*` řídí vnořená funkce `_b` případu. Kroky 4000, ostatní `None`; atrapa vrací řádky: včerejšek prázdný a předevčírem s kroky 5000.

**Požadovaný assert contract:** Upsert je jen pro prázdný včerejšek a `skipped` je 1.

**Meze:** Atrapa vrací tytéž řádky na jakýkoli dotaz (komentář). Vazba: bez CALC karty (případ kontroluje chování denního stahování Garmin při chybách).

<a id="symbol-9549cf322ae98716"></a>
#### 14. Chyba 429 u dnešního stažení nepřepíše snímek

**ID:** `SYMBOL-9549cf322ae98716` · **Funkce:** `415–425` · **Původní název:** `test_int09_fetch_today_pri_429_neprepise_snapshot`

**Příprava:** Služba Garmin z [`_garmin_service`](#symbol-88cebaa0572563b3) s klientem [`_Api`](#symbol-31a9a9f9d1b29128), jehož metody `get_*` řídí vnořená funkce `_b` případu. Vyhazuje chybu 429; [`GarminService.fetch_today`](../backend/garmin-denni-souhrny.md#symbol-de11f4712e9a422c).

**Požadovaný assert contract:** Vyhodí `ValueError` s `RATE_LIMITED`, kroky spojení zůstanou 1234 a odklad je 24 h.

**Meze:** Bez docstringu. Vazba: bez CALC karty (případ kontroluje chování denního stahování Garmin při chybách).

<a id="symbol-21c176416f726480"></a>
#### 15. Bez dnešní a včerejší noci není ranní zátěž dostupná

**ID:** `SYMBOL-21c176416f726480` · **Funkce:** `482–487` · **Původní název:** `test_int10_data_jen_z_predevcirka_a_starsi_nejsou_dostupna`

**Příprava:** Noci z [`_night`](#symbol-e478f13540d88e3b) před 2, 6, 7 a 8 dny v [`_StrainDb`](#symbol-815b0bd2aa791b56); [`calculate_morning_strain`](../backend/ranni-zatez.md#symbol-bf6161a94bae889f) přes [`_strain`](#symbol-12b4364f47fa9972).

**Požadovaný assert contract:** Výsledek není `None`, `available` je `False` a `reason` `no_recent_night`.

**Meze:** Den je podle [`_today`](#symbol-14b9a134e60bcad6) v Praze. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-ad783a0722b40922"></a>
#### 16. Včerejší noc stačí

**ID:** `SYMBOL-ad783a0722b40922` · **Funkce:** `490–495` · **Původní název:** `test_int10_vcerejsi_noc_je_dostupna`

**Příprava:** Noci před 1 až 4 dny.

**Požadovaný assert contract:** `available` je `True` a `date` je včerejšek.

**Meze:** Bez docstringu. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-be26b106e64247bc"></a>
#### 17. Chybějící teplota je neznámá, ne nula

**ID:** `SYMBOL-be26b106e64247bc` · **Funkce:** `498–508` · **Původní název:** `test_int10_chybejici_teplota_je_neznamo_ne_nula`

**Příprava:** Dnešní noc bez teploty, noci před 1 až 3 dny a dnešní připravenost 85.

**Požadovaný assert contract:** Složka `temperature` má `value` `None` a je v `unknown_components`.

**Meze:** Komentář uvádí úpravu V4-20 (rozhodnutí O110 → C); případ se dvěma chybějícími složkami hlídá jiný modul. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-79695d5dc1e4a3f2"></a>
#### 18. Připravenost se bere jen z téže noci

**ID:** `SYMBOL-79695d5dc1e4a3f2` · **Funkce:** `511–518` · **Původní název:** `test_int10_pripravenost_jen_z_teze_noci`

**Příprava:** Noci 0 až 3 dny zpět a připravenost se skóre 20 před 5 dny.

**Požadovaný assert contract:** Složka `readiness` má `value` `None` a je v `unknown_components`.

**Meze:** Jen jedna stará připravenost. Vazba: [CALC-MORNING-STRAIN-INTERNAL](../../technika/ranni-zatez.md).

<a id="symbol-46760b34122f6c59"></a>
#### 19. Starý tep neschová čerstvá denní data

**ID:** `SYMBOL-46760b34122f6c59` · **Funkce:** `536–546` · **Původní název:** `test_gap01_stary_tep_neschova_cerstva_denni_data`

**Příprava:** [`_HcDb`](#symbol-0410bbaf181d2d73): tep před 3 dny, denní data za včerejšek; [`_hc_anchor`](../backend/pacientske-zdroje.md#symbol-53249ea4fbacd7b6).

**Požadovaný assert contract:** Kotva je `date` a čas je dnešní půlnoc UTC (konec včerejška).

**Meze:** Čas se odvozuje od skutečného „teď“. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-b99414fe1d53aef7"></a>
#### 20. Čerstvý tep vyhraje nad starým dnem

**ID:** `SYMBOL-b99414fe1d53aef7` · **Funkce:** `549–555` · **Původní název:** `test_gap01_cerstvy_tep_vyhraje_nad_starym_dnem`

**Příprava:** Tep před 5 minutami, den před 6 dny.

**Požadovaný assert contract:** Kotva je `data` a čas je čas tepu.

**Meze:** Bez docstringu. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-6916d8b5c232bc39"></a>
#### 21. Dnešní den nevytvoří čas v budoucnu

**ID:** `SYMBOL-6916d8b5c232bc39` · **Funkce:** `558–563` · **Původní název:** `test_gap01_dnesni_den_neni_v_budoucnu`

**Příprava:** Pevné „teď“ 26. 9. 2026 12:00 UTC, bez tepu, denní data za tentýž den.

**Požadovaný assert contract:** Vrácený čas je nejvýše „teď“.

**Meze:** Bez docstringu. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-4d119fdf5923edbb"></a>
#### 22. Noční SpO2 a čerstvý tep jsou v pořádku

**ID:** `SYMBOL-4d119fdf5923edbb` · **Funkce:** `588–595` · **Původní název:** `test_gap02_nocni_spo2_a_cerstvy_tep_je_ok`

**Příprava:** [`_garmin_probe`](#symbol-2c3cc9a319333b9c): SpO2 před 12 h, tep před 3 minutami; [`_probe_source`](../backend/pacientske-zdroje.md#symbol-abb2074e88268c4a).

**Požadovaný assert contract:** Stav `ok` a `stale_metrics` prázdný.

**Meze:** Prahy metrik se nečtou, jen výsledek. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-173c75b00caa9d66"></a>
#### 23. Tep starý 4 h a čerstvé kroky dají `stale`

**ID:** `SYMBOL-173c75b00caa9d66` · **Funkce:** `598–607` · **Původní název:** `test_gap02_tep_4h_a_cerstve_kroky_je_stale`

**Příprava:** Tep před 4 h, kroky před minutou.

**Požadovaný assert contract:** Stav `stale`, `stale_metrics` je `heart_rate` a `age_seconds` 14 400.

**Meze:** Jen tep a kroky. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-6aa2a37e6a43fcbd"></a>
#### 24. SpO2 starší než 72 h je `stale`

**ID:** `SYMBOL-6aa2a37e6a43fcbd` · **Funkce:** `610–617` · **Původní název:** `test_gap02_spo2_starsi_nez_72h_je_stale`

**Příprava:** SpO2 před 80 h, tep před 3 minutami.

**Požadovaný assert contract:** Stav `stale` a `stale_metrics` je `spo2`.

**Meze:** Přesná hranice 72 h se netestuje. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md), [CALC-GARMIN-METRIC-FRESHNESS](../../technika/garmin-dohledove-metriky.md).

<a id="symbol-a6f360f3252f8b04"></a>
#### 25. Opětovné vytvoření smazané kategorie vrátí 409 s návodem

**ID:** `SYMBOL-a6f360f3252f8b04` · **Funkce:** `625–647` · **Dekorátor:** ř. 624 · **Původní název:** `test_gap03_znovu_vytvoreni_smazane_kategorie_je_409_s_navodem`

**Příprava:** Přes API: vytvoří kategorii jídla, smaže ji a vytvoří znovu s jinou velikostí písmen; pak ji obnoví `PUT` s `is_active`. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Vytvoření 201, smazání 204, druhé vytvoření 409 s `error` `category_inactive_restore_required`, `category_id` původní kategorie a `restore_fields` `{is_active: true}`; obnovení 200 s `is_active` `True` a název je v seznamu kategorií.

**Meze:** Jde přes skutečnou databázi a HTTP klienta fixture. Vazba: bez CALC karty (případ kontroluje kategorie jídla přes API).

<a id="symbol-fcd479e6afeea550"></a>
#### 26. Měření před koncem senzoru se neoznačí

**ID:** `SYMBOL-fcd479e6afeea550` · **Funkce:** `662–678` · **Původní název:** `test_gap04_mereni_pred_expiraci_se_neoznaci`

**Příprava:** Guard `libre_linkup`; senzor skončil před hodinou (`expired` `True`, známý konec); čtyři čtení [`_R`](#symbol-55ffde702903a89c): tři před koncem a jedno 10 minut po něm; [`evaluate`](../backend/cgm-zdroje.md#symbol-610ae5e1c8990489) s pevným `_NOW`.

**Požadovaný assert contract:** Příznaky jsou `[None, None, None, FLAG_SENSOR_EXPIRED]` a jejich počet se rovná počtu čtení.

**Meze:** Jen jeden průběh. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-11f85110dc15d8e1"></a>
#### 27. Měření před aktivací nového senzoru není zahřívání

**ID:** `SYMBOL-11f85110dc15d8e1` · **Funkce:** `681–692` · **Původní název:** `test_gap04_mereni_pred_aktivaci_noveho_senzoru_neni_warmup`

**Příprava:** Nový senzor aktivovaný před 30 minutami; čtení 2 h před aktivací a 10 minut po ní.

**Požadovaný assert contract:** Příznaky jsou `[None, FLAG_WARMUP]`.

**Meze:** Délka zahřívání se nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-067fff73b1379014"></a>
#### 28. Prošlý senzor bez známého konce zůstává plošný

**ID:** `SYMBOL-067fff73b1379014` · **Funkce:** `695–701` · **Původní název:** `test_gap04_prosly_bez_znameho_konce_zustava_plosny`

**Příprava:** Senzor `expired` bez `expires_at`; tři čtení 3, 2 a 1 h zpět.

**Požadovaný assert contract:** Příznaky jsou třikrát `FLAG_SENSOR_EXPIRED`.

**Meze:** Bez dalších stavů. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-32c5e3881872ba87"></a>
#### 29. Hypo hodnota se neoznačí

**ID:** `SYMBOL-32c5e3881872ba87` · **Funkce:** `704–712` · **Původní název:** `test_gap04_hypo_se_neoznaci_nikdy`

**Příprava:** Prošlý senzor se známým koncem; čtení 3,2 mmol/l 5 minut po konci.

**Požadovaný assert contract:** Příznaky jsou `[None]`.

**Meze:** Jen jedna hodnota; mez „hypo“ se nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-integrace-v4-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_integrace_v4_2026_09_2x.py` · **Umístění:** `1–712` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje devět oblastí (INT02, INT03, INT09, INT13, INT10, GAP01 až GAP04), uvádí, že většina testů je čistá a GAP03 jde přes API a PostgreSQL. Importuje `OuraDailySleep`, `services.cgm_ingest_guard` jako `guard` a `services.oura_sync_service` jako `oss` a definuje `UTC` a `_NOW`.

<a id="symbol-4cd02efdea973714"></a>
#### `_Resp`

**ID:** `SYMBOL-4cd02efdea973714` · **Umístění:** `39–45` · **Role:** pomocná definice

Třída: odpověď HTTP atrapy se `status_code` a tělem vraceným z `json()`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používá ho helper [`_FakeOuraClient`](#symbol-caf4720773d9d99d).

<a id="symbol-ce6b65bf23c8e438"></a>
#### `_Resp.__init__` (metoda třídy)

**ID:** `SYMBOL-ce6b65bf23c8e438` · **Umístění:** `40–42` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-4cd02efdea973714)

Konstruktor: uloží status a tělo.

<a id="symbol-a76ad361d80b7d64"></a>
#### `_Resp.json` (metoda třídy)

**ID:** `SYMBOL-a76ad361d80b7d64` · **Umístění:** `44–45` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-4cd02efdea973714)

Vrátí uložené tělo.

<a id="symbol-caf4720773d9d99d"></a>
#### `_FakeOuraClient`

**ID:** `SYMBOL-caf4720773d9d99d` · **Umístění:** `48–75` · **Role:** pomocná definice

Třída: atrapa klienta Oura se stránkami podle endpointu (`pages[endpoint]`) a volitelným endpointem, který vrací pořád tentýž token. Zaznamenává volání. Podle výskytu jména ve zdroji ho používá 7 z 29 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-cf5ac907a6f6e5c4"></a>
#### `_FakeOuraClient.__init__` (metoda třídy)

**ID:** `SYMBOL-cf5ac907a6f6e5c4` · **Umístění:** `54–57` · **Role:** pomocná definice · **Vlastník:** [`_FakeOuraClient`](#symbol-caf4720773d9d99d)

Konstruktor: stránky, `loop_endpoint` a prázdný seznam `calls`.

<a id="symbol-e85ac82b65cc4634"></a>
#### `_FakeOuraClient.get` (metoda třídy)

**ID:** `SYMBOL-e85ac82b65cc4634` · **Umístění:** `59–69` · **Role:** pomocná definice · **Vlastník:** [`_FakeOuraClient`](#symbol-caf4720773d9d99d)

Asynchronní metoda: endpoint je poslední část URL; zaznamená volání. Pro `loop_endpoint` vrátí prázdná data s tokenem `stejny`, jinak stránku podle `next_token` (`tN` znamená index N, bez tokenu první stránka; chybějící endpoint dá prázdná data).

<a id="symbol-1b1a0a6254b970ce"></a>
#### `_FakeOuraClient.__aenter__` (metoda třídy)

**ID:** `SYMBOL-1b1a0a6254b970ce` · **Umístění:** `71–72` · **Role:** pomocná definice · **Vlastník:** [`_FakeOuraClient`](#symbol-caf4720773d9d99d)

Vrátí sám sebe.

<a id="symbol-cce0aa0eabb8cd62"></a>
#### `_FakeOuraClient.__aexit__` (metoda třídy)

**ID:** `SYMBOL-cce0aa0eabb8cd62` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`_FakeOuraClient`](#symbol-caf4720773d9d99d)

Vrátí `False` (výjimky nepotlačuje).

<a id="symbol-4c1b1496225ab540"></a>
#### `_Scalar`

**ID:** `SYMBOL-4c1b1496225ab540` · **Umístění:** `78–83` · **Role:** pomocná definice

Třída: výsledek dotazu s metodou `scalar`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používají ho helpery [`_FakeDb`](#symbol-6f7c6b899ac39f6c), [`_HcDb`](#symbol-0410bbaf181d2d73).

<a id="symbol-c671a4048526a456"></a>
#### `_Scalar.__init__` (metoda třídy)

**ID:** `SYMBOL-c671a4048526a456` · **Umístění:** `79–80` · **Role:** pomocná definice · **Vlastník:** [`_Scalar`](#symbol-4c1b1496225ab540)

Konstruktor: uloží hodnotu.

<a id="symbol-cfc606c9ac690180"></a>
#### `_Scalar.scalar` (metoda třídy)

**ID:** `SYMBOL-cfc606c9ac690180` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [`_Scalar`](#symbol-4c1b1496225ab540)

Vrátí uloženou hodnotu.

<a id="symbol-6f7c6b899ac39f6c"></a>
#### `_FakeDb`

**ID:** `SYMBOL-6f7c6b899ac39f6c` · **Umístění:** `86–105` · **Role:** pomocná definice

Třída: atrapa databáze pro synchronizaci Oura; dotaz na `oura_daily_sleep` vrátí řádek podle data, jinak `None`; přidané objekty ukládá. Podle výskytu jména ve zdroji ho používá 7 z 29 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-d7ded0559179fcfd"></a>
#### `_FakeDb.__init__` (metoda třídy)

**ID:** `SYMBOL-d7ded0559179fcfd` · **Umístění:** `89–91` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6f7c6b899ac39f6c)

Konstruktor: slovník `sleep_rows` (výchozí prázdný) a seznam `added`.

<a id="symbol-45ebb66b4b4445cc"></a>
#### `_FakeDb.execute` (metoda třídy)

**ID:** `SYMBOL-45ebb66b4b4445cc` · **Umístění:** `93–99` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6f7c6b899ac39f6c)

Asynchronní metoda: pro SQL s `FROM oura_daily_sleep` bez `max(` vezme první parametr typu `date` a vrátí [`_Scalar`](#symbol-4c1b1496225ab540) s řádkem toho dne; jinak [`_Scalar`](#symbol-4c1b1496225ab540) s `None`.

<a id="symbol-bf418bdb2cc8bf81"></a>
#### `_FakeDb.add` (metoda třídy)

**ID:** `SYMBOL-bf418bdb2cc8bf81` · **Umístění:** `101–102` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6f7c6b899ac39f6c)

Přidá objekt do `added`.

<a id="symbol-931cfec62f476ea8"></a>
#### `_FakeDb.commit` (metoda třídy)

**ID:** `SYMBOL-931cfec62f476ea8` · **Umístění:** `104–105` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-6f7c6b899ac39f6c)

Nic nedělá.

<a id="symbol-b6785d575fbeb92b"></a>
#### `_run_oura_sync`

**ID:** `SYMBOL-b6785d575fbeb92b` · **Umístění:** `108–119` · **Role:** pomocná definice

Vstupy: `monkeypatch`, klient, databáze a `days_back` (výchozí 3). Nahradí `get_valid_token` a `resolve_user_timezone` vnořenými funkcemi, `httpx.AsyncClient` lambdou vracející klienta, vyprázdní `_last_sync_ts` a spustí [`sync_oura_data`](../backend/oura-sber.md#symbol-7f89c7055a5a2351) s `force=True` přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá 7 z 29 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-3c432d62ca02ad59"></a>
#### `_run_oura_sync._token` (vnořená funkce)

**ID:** `SYMBOL-3c432d62ca02ad59` · **Umístění:** `109–110` · **Role:** pomocná definice · **Vlastník:** [`_run_oura_sync`](#symbol-b6785d575fbeb92b)

Vnořená korutina: vrátí syntetický token `tok`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_run_oura_sync`](#symbol-b6785d575fbeb92b) na ř. 115.

<a id="symbol-8e9ce6edad30645d"></a>
#### `_run_oura_sync._tz` (vnořená funkce)

**ID:** `SYMBOL-8e9ce6edad30645d` · **Umístění:** `112–113` · **Role:** pomocná definice · **Vlastník:** [`_run_oura_sync`](#symbol-b6785d575fbeb92b)

Vnořená korutina: vrátí zónu `Europe/Prague`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_run_oura_sync`](#symbol-b6785d575fbeb92b) na ř. 116.

<a id="symbol-3dbf44f58fdc1d0e"></a>
#### `_sleep_item`

**ID:** `SYMBOL-3dbf44f58fdc1d0e` · **Umístění:** `122–130` · **Role:** pomocná definice

Vstupy: den, připravenost (výchozí 83), celkový spánek (výchozí 25 000 s) a další pole. Vrátí položku `long_sleep` s připraveností, teplotní odchylkou 0,1 a HRV 40. Podle výskytu jména ve zdroji ho používá 5 z 29 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-e4e6cb5fdbc4e0e8"></a>
#### `ws_log`

**ID:** `SYMBOL-e4e6cb5fdbc4e0e8` · **Umístění:** `240–251` · **Role:** pomocná definice

Fixture: vyprázdní stavové slovníky `tasks.wearables_sync` (pokud existují), nahradí `logger.error` lambdou ukládající události do seznamu, předá dvojici (modul, seznam) a po případu slovníky znovu vyprázdní. Jménem ji žádají 2 z 29 případů modulu (č. 8 a 9).

<a id="symbol-31a9a9f9d1b29128"></a>
#### `_Api`

**ID:** `SYMBOL-31a9a9f9d1b29128` · **Umístění:** `287–298` · **Role:** pomocná definice

Třída: atrapa klienta garminconnect; atribut začínající `get_` vrátí funkci, která volá zadané chování se jménem metody, jiný atribut vyhodí `AttributeError`. Podle výskytu jména ve zdroji ho používá 5 z 29 případů modulu (č. 10, 11, 12, 13, 14).

<a id="symbol-9a82a75e3832b19a"></a>
#### `_Api.__init__` (metoda třídy)

**ID:** `SYMBOL-9a82a75e3832b19a` · **Umístění:** `290–291` · **Role:** pomocná definice · **Vlastník:** [`_Api`](#symbol-31a9a9f9d1b29128)

Konstruktor: uloží funkci chování.

<a id="symbol-ec9e4cad67d5e3f3"></a>
#### `_Api.__getattr__` (metoda třídy)

**ID:** `SYMBOL-ec9e4cad67d5e3f3` · **Umístění:** `293–298` · **Role:** pomocná definice · **Vlastník:** [`_Api`](#symbol-31a9a9f9d1b29128)

Pro jméno začínající `get_` vrátí vnořenou funkci `_call`, jinak vyhodí `AttributeError`.

<a id="symbol-7d5e9b0ca1fa25a9"></a>
#### `_Api.__getattr__._call` (vnořená funkce)

**ID:** `SYMBOL-7d5e9b0ca1fa25a9` · **Umístění:** `295–296` · **Role:** pomocná definice · **Vlastník:** [`_Api.__getattr__`](#symbol-ec9e4cad67d5e3f3)

Vnořená funkce: s libovolnými argumenty zavolá chování se jménem metody a vrátí jeho výsledek. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_Api.__getattr__`](#symbol-ec9e4cad67d5e3f3) na ř. 297.

<a id="symbol-5b845d91606b57af"></a>
#### `_ExistingRows`

**ID:** `SYMBOL-5b845d91606b57af` · **Umístění:** `301–306` · **Role:** pomocná definice

Třída: výsledek dotazu s metodou `all`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používá ho helper [`_garmin_service`](#symbol-88cebaa0572563b3).

<a id="symbol-69fb9c8724a83c42"></a>
#### `_ExistingRows.__init__` (metoda třídy)

**ID:** `SYMBOL-69fb9c8724a83c42` · **Umístění:** `302–303` · **Role:** pomocná definice · **Vlastník:** [`_ExistingRows`](#symbol-5b845d91606b57af)

Konstruktor: uloží řádky.

<a id="symbol-41e5e446d7cb6ec9"></a>
#### `_ExistingRows.all` (metoda třídy)

**ID:** `SYMBOL-41e5e446d7cb6ec9` · **Umístění:** `305–306` · **Role:** pomocná definice · **Vlastník:** [`_ExistingRows`](#symbol-5b845d91606b57af)

Vrátí řádky.

<a id="symbol-88cebaa0572563b3"></a>
#### `_garmin_service`

**ID:** `SYMBOL-88cebaa0572563b3` · **Umístění:** `309–350` · **Role:** pomocná definice

Vstupy: `monkeypatch`, atrapa klienta a existující řádky. Vytvoří `GarminService` s vnořenou atrapou databáze a novým klíčem Fernet, spojení s `steps` 1234 a nahradí čtení spojení, dešifrování, tvorbu klienta, obnovu relace, upsert, odklad, zónu a `asyncio.sleep` vnořenými funkcemi a lambdami. Vrátí službu, spojení, seznam upsertů a seznam odkladů. Podle výskytu jména ve zdroji ho používá 5 z 29 případů modulu (č. 10, 11, 12, 13, 14).

<a id="symbol-eb8cc2be5afe8954"></a>
#### `_garmin_service._Db` (vnořená třída)

**ID:** `SYMBOL-eb8cc2be5afe8954` · **Umístění:** `314–319` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená atrapa databáze: `execute` vrátí [`_ExistingRows`](#symbol-5b845d91606b57af) se zadanými řádky, `commit` nic. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 321.

<a id="symbol-bc51e9658796b4bb"></a>
#### `_garmin_service._Db.execute` (metoda třídy)

**ID:** `SYMBOL-bc51e9658796b4bb` · **Umístění:** `315–316` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service._Db`](#symbol-eb8cc2be5afe8954)

Asynchronní metoda: vrátí [`_ExistingRows`](#symbol-5b845d91606b57af) s kopií existujících řádků.

<a id="symbol-2c38b5367b4ce1f3"></a>
#### `_garmin_service._Db.commit` (metoda třídy)

**ID:** `SYMBOL-2c38b5367b4ce1f3` · **Umístění:** `318–319` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service._Db`](#symbol-eb8cc2be5afe8954)

Nic nedělá.

<a id="symbol-202d1f38fa893ea1"></a>
#### `_garmin_service._get_conn` (vnořená funkce)

**ID:** `SYMBOL-202d1f38fa893ea1` · **Umístění:** `327–328` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená korutina: vrátí atrapu spojení. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 342.

<a id="symbol-f5eb6984d29ee91d"></a>
#### `_garmin_service._upsert` (vnořená funkce)

**ID:** `SYMBOL-f5eb6984d29ee91d` · **Umístění:** `330–331` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená korutina: přidá dvojici (den, souhrn) do seznamu upsertů. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 346.

<a id="symbol-a7cd186d719f0340"></a>
#### `_garmin_service._set_rl` (vnořená funkce)

**ID:** `SYMBOL-a7cd186d719f0340` · **Umístění:** `333–334` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená korutina: přidá počet hodin odkladu (výchozí 24) do seznamu. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 347.

<a id="symbol-c915c88645ac1d48"></a>
#### `_garmin_service._tz` (vnořená funkce)

**ID:** `SYMBOL-c915c88645ac1d48` · **Umístění:** `336–337` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená korutina: vrátí zónu `Europe/Prague`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 348.

<a id="symbol-9b7023382d88035d"></a>
#### `_garmin_service._nosleep` (vnořená funkce)

**ID:** `SYMBOL-9b7023382d88035d` · **Umístění:** `339–340` · **Role:** pomocná definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

Vnořená korutina: náhrada `asyncio.sleep`, nic nečeká. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_service`](#symbol-88cebaa0572563b3) na ř. 349.

<a id="symbol-ff0b782eca23e96f"></a>
#### `test_int09_429_u_vsech_volani_zastavi_backfill_a_nic_neulozi._b` (vnořená funkce)

**ID:** `SYMBOL-ff0b782eca23e96f` · **Umístění:** `356–357` · **Role:** pomocná definice · **Vlastník:** [případ 6.10 `test_int09_429_u_vsech_volani_zastavi_backfill_a_nic_neulozi`](#symbol-b7deaed5e9504da9)

Vnořené chování klienta: vyhodí `GarminConnectTooManyRequestsError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 10 na ř. 359.

<a id="symbol-f6a8708bb1e8e798"></a>
#### `test_int09_vsechny_metriky_selhaly_den_se_neulozi._b` (vnořená funkce)

**ID:** `SYMBOL-f6a8708bb1e8e798` · **Umístění:** `368–369` · **Role:** pomocná definice · **Vlastník:** [případ 6.11 `test_int09_vsechny_metriky_selhaly_den_se_neulozi`](#symbol-3bdc80f3b5378231)

Vnořené chování klienta: vyhodí `RuntimeError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 11 na ř. 371.

<a id="symbol-eaf6186f8339cb2b"></a>
#### `test_int09_cast_metrik_prosla_den_se_ulozi._b` (vnořená funkce)

**ID:** `SYMBOL-eaf6186f8339cb2b` · **Umístění:** `379–382` · **Role:** pomocná definice · **Vlastník:** [případ 6.12 `test_int09_cast_metrik_prosla_den_se_ulozi`](#symbol-a0fe3a5464fcf617)

Vnořené chování klienta: pro `get_steps_data` vrátí kroky 4000 a cíl 8000, jinak vyhodí `RuntimeError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 12 na ř. 384.

<a id="symbol-2d1243a659641475"></a>
#### `test_int09_prazdny_existujici_radek_se_dozene._b` (vnořená funkce)

**ID:** `SYMBOL-2d1243a659641475` · **Umístění:** `404–407` · **Role:** pomocná definice · **Vlastník:** [případ 6.13 `test_int09_prazdny_existujici_radek_se_dozene`](#symbol-93792b988908c72e)

Vnořené chování klienta: pro `get_steps_data` vrátí kroky 4000, jinak `None`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 13 na ř. 409.

<a id="symbol-6026d43cf3e2ae5d"></a>
#### `test_int09_fetch_today_pri_429_neprepise_snapshot._b` (vnořená funkce)

**ID:** `SYMBOL-6026d43cf3e2ae5d` · **Umístění:** `418–419` · **Role:** pomocná definice · **Vlastník:** [případ 6.14 `test_int09_fetch_today_pri_429_neprepise_snapshot`](#symbol-9549cf322ae98716)

Vnořené chování klienta: vyhodí `GarminConnectTooManyRequestsError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 14 na ř. 421.

<a id="symbol-38d602f0ce9178fe"></a>
#### `_Rows`

**ID:** `SYMBOL-38d602f0ce9178fe` · **Umístění:** `432–443` · **Role:** pomocná definice

Třída: výsledek dotazu s metodami `scalars`, `all` a `scalar`. Podle výskytu jména ve zdroji ho žádný z 29 případů modulu nevolá přímo; používá ho helper [`_StrainDb`](#symbol-815b0bd2aa791b56).

<a id="symbol-201fd10cda040a4e"></a>
#### `_Rows.__init__` (metoda třídy)

**ID:** `SYMBOL-201fd10cda040a4e` · **Umístění:** `433–434` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-38d602f0ce9178fe)

Konstruktor: uloží řádky.

<a id="symbol-1dc86d5915f1a719"></a>
#### `_Rows.scalars` (metoda třídy)

**ID:** `SYMBOL-1dc86d5915f1a719` · **Umístění:** `436–437` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-38d602f0ce9178fe)

Vrátí sám sebe.

<a id="symbol-5504dc324a311c84"></a>
#### `_Rows.all` (metoda třídy)

**ID:** `SYMBOL-5504dc324a311c84` · **Umístění:** `439–440` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-38d602f0ce9178fe)

Vrátí řádky.

<a id="symbol-3501df2ec8f2812d"></a>
#### `_Rows.scalar` (metoda třídy)

**ID:** `SYMBOL-3501df2ec8f2812d` · **Umístění:** `442–443` · **Role:** pomocná definice · **Vlastník:** [`_Rows`](#symbol-38d602f0ce9178fe)

Vrátí první řádek, nebo `None`, je-li seznam prázdný.

<a id="symbol-815b0bd2aa791b56"></a>
#### `_StrainDb`

**ID:** `SYMBOL-815b0bd2aa791b56` · **Umístění:** `446–459` · **Role:** pomocná definice

Třída: atrapa databáze ranní zátěže s nocemi a připravenostmi. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-bd9a46500d82616d"></a>
#### `_StrainDb.__init__` (metoda třídy)

**ID:** `SYMBOL-bd9a46500d82616d` · **Umístění:** `447–449` · **Role:** pomocná definice · **Vlastník:** [`_StrainDb`](#symbol-815b0bd2aa791b56)

Konstruktor: noci a seznam připraveností (výchozí prázdný).

<a id="symbol-65828e455993fecd"></a>
#### `_StrainDb.execute` (metoda třídy)

**ID:** `SYMBOL-65828e455993fecd` · **Umístění:** `451–459` · **Role:** pomocná definice · **Vlastník:** [`_StrainDb`](#symbol-815b0bd2aa791b56)

Asynchronní metoda: pro dotaz na `oura_daily_readiness` vrátí připravenosti dne z parametru dotazu typu `date` (bez takového parametru všechny), sestupně podle data; jinak noci sestupně podle data, obojí jako [`_Rows`](#symbol-38d602f0ce9178fe).

<a id="symbol-e478f13540d88e3b"></a>
#### `_night`

**ID:** `SYMBOL-e478f13540d88e3b` · **Umístění:** `462–464` · **Role:** pomocná definice

Vrátí noc s datem, HRV (výchozí 45), tepem (55), teplotní odchylkou (0) a skóre (80). Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-12b4364f47fa9972"></a>
#### `_strain`

**ID:** `SYMBOL-12b4364f47fa9972` · **Umístění:** `467–474` · **Role:** pomocná definice

Nahradí `resolve_user_timezone` vnořenou korutinou a spustí [`calculate_morning_strain`](../backend/ranni-zatez.md#symbol-bf6161a94bae889f) přes `asyncio.run`. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-2472a1cb7249a0eb"></a>
#### `_strain._tz` (vnořená funkce)

**ID:** `SYMBOL-2472a1cb7249a0eb` · **Umístění:** `470–471` · **Role:** pomocná definice · **Vlastník:** [`_strain`](#symbol-12b4364f47fa9972)

Vnořená korutina: vrátí zónu `Europe/Prague`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_strain`](#symbol-12b4364f47fa9972) na ř. 473.

<a id="symbol-14b9a134e60bcad6"></a>
#### `_today`

**ID:** `SYMBOL-14b9a134e60bcad6` · **Umístění:** `477–479` · **Role:** pomocná definice

Vrátí dnešní datum v Praze přes `utils.time_utils.today_prague`. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 15, 16, 17, 18).

<a id="symbol-0410bbaf181d2d73"></a>
#### `_HcDb`

**ID:** `SYMBOL-0410bbaf181d2d73` · **Umístění:** `525–533` · **Role:** pomocná definice

Třída: atrapa databáze kotvy Health Connect: dotaz na `health_connect_hr_readings` vrátí čas tepu, jinak den denních dat. Podle výskytu jména ve zdroji ho používají 3 z 29 případů modulu (č. 19, 20, 21).

<a id="symbol-33202f58472c2b6e"></a>
#### `_HcDb.__init__` (metoda třídy)

**ID:** `SYMBOL-33202f58472c2b6e` · **Umístění:** `526–527` · **Role:** pomocná definice · **Vlastník:** [`_HcDb`](#symbol-0410bbaf181d2d73)

Konstruktor: čas tepu a den.

<a id="symbol-1f649c080bd96ba6"></a>
#### `_HcDb.execute` (metoda třídy)

**ID:** `SYMBOL-1f649c080bd96ba6` · **Umístění:** `529–533` · **Role:** pomocná definice · **Vlastník:** [`_HcDb`](#symbol-0410bbaf181d2d73)

Asynchronní metoda: podle textu SQL vrátí [`_Scalar`](#symbol-4c1b1496225ab540) s časem tepu, nebo se dnem.

<a id="symbol-2c3cc9a319333b9c"></a>
#### `_garmin_probe`

**ID:** `SYMBOL-2c3cc9a319333b9c` · **Umístění:** `570–585` · **Role:** pomocná definice

Vstupy: `monkeypatch`, slovník časů metrik a „teď“. Nahradí `spec_for` registru lambdou se specifikací (detekce připojení a kotva `None`) a `last_by_metric` vnořenou korutinou a spustí [`_probe_source`](../backend/pacientske-zdroje.md#symbol-abb2074e88268c4a) pro `garmin` přes `asyncio.run`. Podle výskytu jména ve zdroji ho používají 3 z 29 případů modulu (č. 22, 23, 24).

<a id="symbol-c3068b834bbbb046"></a>
#### `_garmin_probe.detect` (vnořená funkce)

**ID:** `SYMBOL-c3068b834bbbb046` · **Umístění:** `575–576` · **Role:** pomocná definice · **Vlastník:** [`_garmin_probe`](#symbol-2c3cc9a319333b9c)

Vnořená korutina: vrátí `True` (zdroj připojen). Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_probe`](#symbol-2c3cc9a319333b9c) na ř. 581.

<a id="symbol-afbf3504dfc85113"></a>
#### `_garmin_probe.last_by_metric` (vnořená funkce)

**ID:** `SYMBOL-afbf3504dfc85113` · **Umístění:** `578–579` · **Role:** pomocná definice · **Vlastník:** [`_garmin_probe`](#symbol-2c3cc9a319333b9c)

Vnořená korutina: vrátí slovník přes všechna jména z `METRIC_KIND` se zadaným časem, u nezadané metriky `None`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_garmin_probe`](#symbol-2c3cc9a319333b9c) na ř. 584.

<a id="symbol-55ffde702903a89c"></a>
#### `_R`

**ID:** `SYMBOL-55ffde702903a89c` · **Umístění:** `654–656` · **Role:** pomocná definice

Třída: čtení CGM s hodnotou, časem a surovou hodnotou. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 26, 27, 28, 29).

<a id="symbol-bc5a58623ec72391"></a>
#### `_R.__init__` (metoda třídy)

**ID:** `SYMBOL-bc5a58623ec72391` · **Umístění:** `655–656` · **Role:** pomocná definice · **Vlastník:** [`_R`](#symbol-55ffde702903a89c)

Konstruktor: `value`, `timestamp` a `raw_value` (výchozí `None`).

### Vnořené callbacky (lambdy)

<a id="symbol-c97e1adbce8f7bf4"></a>
#### `_run_oura_sync.lambda#1`

**ID:** `SYMBOL-c97e1adbce8f7bf4` · **Umístění:** ř. 117 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_run_oura_sync`](#symbol-b6785d575fbeb92b)

**Kdy se volá:** Když synchronizace vytváří `httpx.AsyncClient`. **Co dělá:** S libovolnými pojmenovanými argumenty vrátí atrapu klienta Oura.

<a id="symbol-7f6c10677b07c198"></a>
#### `ws_log.lambda#1`

**ID:** `SYMBOL-7f6c10677b07c198` · **Umístění:** ř. 247 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`ws_log`](#symbol-e4e6cb5fdbc4e0e8)

**Kdy se volá:** Když hlídač volá `logger.error`. **Co dělá:** Přidá dvojici (událost, pojmenované argumenty) do seznamu chyb fixture.

<a id="symbol-6c1b2c13009cc887"></a>
#### `_garmin_service.lambda#1`

**ID:** `SYMBOL-6c1b2c13009cc887` · **Umístění:** ř. 343 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

**Kdy se volá:** Když služba dešifruje token (`_decrypt_token`). **Co dělá:** Vrátí prázdný slovník.

<a id="symbol-7dbd77a0838e2294"></a>
#### `_garmin_service.lambda#2`

**ID:** `SYMBOL-7dbd77a0838e2294` · **Umístění:** ř. 344 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

**Kdy se volá:** Když služba vytváří klienta (`_create_api_client`). **Co dělá:** Vrátí atrapu klienta [`_Api`](#symbol-31a9a9f9d1b29128) zadanou helperu.

<a id="symbol-f81cba06de70bb53"></a>
#### `_garmin_service.lambda#3`

**ID:** `SYMBOL-f81cba06de70bb53` · **Umístění:** ř. 345 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_garmin_service`](#symbol-88cebaa0572563b3)

**Kdy se volá:** Když služba obnovuje relaci (`_restore_session`). **Co dělá:** Vrátí `None`.

<a id="symbol-44986c9e69cefa44"></a>
#### `_StrainDb.execute.lambda#1`

**ID:** `SYMBOL-44986c9e69cefa44` · **Umístění:** ř. 457 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_StrainDb.execute`](#symbol-65828e455993fecd)

**Kdy se volá:** Klíč řazení připraveností. **Co dělá:** Vrátí datum řádku.

<a id="symbol-d5bec1e9202d76cf"></a>
#### `_StrainDb.execute.lambda#2`

**ID:** `SYMBOL-d5bec1e9202d76cf` · **Umístění:** ř. 459 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_StrainDb.execute`](#symbol-65828e455993fecd)

**Kdy se volá:** Klíč řazení nocí. **Co dělá:** Vrátí datum řádku.

<a id="symbol-a5cc076adea00abe"></a>
#### `_garmin_probe.lambda#1`

**ID:** `SYMBOL-a5cc076adea00abe` · **Umístění:** ř. 583 · **Role:** vnořený callback pomocné definice · **Vlastník:** [`_garmin_probe`](#symbol-2c3cc9a319333b9c)

**Kdy se volá:** Když sonda volá `wearable_source_registry.spec_for`. **Co dělá:** Pro libovolný druh vrátí připravenou specifikaci.

## Modul 7: `test_isf_vyber_blok_2026_09_2x.py`

**Zdroj:** `backend/tests/test_isf_vyber_blok_2026_09_2x.py`

Serverový modul V2c-B (září 2026) hlídá výběr ISF v návrhu dávky [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb): pořadí blok → den → ruční (jen zadaný) → 100/TDD (NEW08), noční blok smí korekci jen snížit (NEW09), původ ISF v odpovědi (NEW10), nesouhlas ruční × vypočtený nad 25 % a volbu „nechat“ (NEW11), týdenní změnu vypočteného ISF (NEW12), strop aktivního inzulinu G2 (O30), výzvu k jídlu pod třemi podáními (O49) a úspěšnost jen z vyhodnocených (O52). Docstring cituje rozhodnutí majitele z dokumentů KOLO-4 a PRUBEH (neotevírány) a uvádí, že se mockuje jen serverový IOB a u některých případů TDD; korekce, profil, protokoly jídla a uložení návrhu jdou přes skutečnou databázi. Blok dne „teď“ nastavuje zóna profilu z [`_tz_pro_blok`](#symbol-e30766434a43e034). Konstanty `_CIL_HODINA` (noc 2, ráno 9, odpoledne 15, večer 20 h) a `VECER_7` (sedm hodnot, medián 1,68). Výpočet dávky se zde nemění ani nehodnotí. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f), [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py`; jejich popis je v přijaté referenci [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) a v tomto balíku se `conftest.py` znovu nečetl. Popis přípravy vychází z volání v testu, z docstringu a z této reference. Asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-e615bbf3f0df4f0e"></a>
#### 1. Večerní blok se 7 korekcemi má přednost

**ID:** `SYMBOL-e615bbf3f0df4f0e` · **Funkce:** `114–127` · **Původní název:** `test_new08_vecer_blok_7_korekci_ma_prednost`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Večer, sedm večerních korekcí `VECER_7` a 15 odpoledních po 1,5; ruční ISF nezadaný. Návrh [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) přes [`_navrh`](#symbol-21b20936acf8cd6f) (porce 1, trend stabilní, CGM čerstvé, česky); serverový IOB nahrazuje [`_iob`](#symbol-9f392291cbe7fe89). CGM 12,0.

**Požadovaný assert contract:** Korekce 3,6 U; `isf_evidence` má hodnotu 1,68, zdroj `blok`, blok `vecer`, 7 korekcí a text „ISF 1,68 (večer, z 7 korekcí)“; `breakdown.isf` je 1,68.

**Meze:** Docstring popisuje i dřívější stav (průměr `isf_estimates`); ten se neověřuje. Výpočet korekce se zde nehodnotí. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-MEDIAN](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-d63ac922c1c74de6"></a>
#### 2. Ráno se 2 korekcemi bere celodenní ISF i přes zadaný ruční

**ID:** `SYMBOL-d63ac922c1c74de6` · **Funkce:** `130–143` · **Původní název:** `test_new08_rano_2_korekce_bere_celodenni`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Ráno, ruční ISF 3,0, dvě ranní korekce a 20 odpoledních po 1,5.

**Požadovaný assert contract:** Korekce 4,0 U; evidence: hodnota 1,5, zdroj `den`, 22 korekcí, důvod `blok_malo_korekci`, `blok_pocet_korekci` 2; `isf_source` v rozpisu je `computed`.

**Meze:** Komentář `starý klient` u `isf_source` je výklad autora. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-3978eb77445c022c"></a>
#### 3. Den s 8 korekcemi bez ručního ISF bere 100/TDD

**ID:** `SYMBOL-3978eb77445c022c` · **Funkce:** `146–157` · **Původní název:** `test_new08_den_8_rucni_nezadany_bere_100_tdd`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Odpoledne, TDD 40 přes [`_tdd_stats`](#symbol-cc6ae615f1644f40), čtyři odpolední a čtyři večerní korekce po 1,2. CGM 11,0.

**Požadovaný assert contract:** Korekce 2,0 U; evidence: hodnota 2,5 a zdroj `rule_100`, `den_pocet_korekci` 8.

**Meze:** Práh 10 korekcí pro den uvádí jen docstring. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-3a7befd358e7e36d"></a>
#### 4. Zadaný ruční ISF má přednost před nepoužitelným dnem

**ID:** `SYMBOL-3a7befd358e7e36d` · **Funkce:** `160–169` · **Původní název:** `test_new08_rucni_3_den_8_bere_rucni`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Odpoledne, ruční ISF 3,0, osm večerních korekcí po 1,2.

**Požadovaný assert contract:** Korekce 2,0 U; evidence: hodnota 3,0, zdroj `rucni` a text „ISF 3,0 (ruční)“.

**Meze:** Bez TDD. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-b15f6c91ac7b7808"></a>
#### 5. Noční ISF nesmí korekci zvýšit

**ID:** `SYMBOL-b15f6c91ac7b7808` · **Funkce:** `176–186` · **Původní název:** `test_new09_noc_1_23_den_1_5_korekce_4_0_ne_4_9`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Noc, pět nočních korekcí po 1,23 a deset večerních po 1,5. CGM 12,0.

**Požadovaný assert contract:** Korekce 4,0 U; evidence: hodnota 1,5, zdroj `den`, důvod `noc_jen_snizit` a `noc_isf_nepouzit` 1,23.

**Meze:** Číslo 4,9 U je jen v docstringu a hlášce. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-NOC](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-5de81be9d2225ec7"></a>
#### 6. Noční ISF, který korekci sníží, se použije

**ID:** `SYMBOL-5de81be9d2225ec7` · **Funkce:** `189–197` · **Původní název:** `test_new09_noc_1_8_den_1_5_snizeni_povoleno`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Noc, pět nočních korekcí po 1,8 a deset večerních po 1,5.

**Požadovaný assert contract:** Korekce 3,3 U a zdroj evidence `blok`.

**Meze:** Jen jedna dvojice hodnot. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-NOC](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-d00e4dc8931d5910"></a>
#### 7. Noc bez celodenního ISF se porovná se 100/TDD

**ID:** `SYMBOL-d00e4dc8931d5910` · **Funkce:** `200–210` · **Původní název:** `test_new09_noc_bez_celodenniho_porovna_s_100_tdd`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Noc, TDD 40, pět nočních korekcí po 1,23, žádný ruční ISF.

**Požadovaný assert contract:** Korekce 2,4 U; evidence: hodnota 2,5, zdroj `rule_100` a důvod `noc_jen_snizit`.

**Meze:** Jen TDD 40. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-NOC](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-f9f92eb01b9b92c0"></a>
#### 8. Noc bez celodenního ISF se porovná s ručním

**ID:** `SYMBOL-f9f92eb01b9b92c0` · **Funkce:** `213–220` · **Původní název:** `test_new09_noc_bez_celodenniho_porovna_s_rucnim`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Noc, ruční ISF 1,5, pět nočních korekcí po 1,23.

**Požadovaný assert contract:** Korekce 4,0 U a zdroj evidence `rucni`.

**Meze:** Bez TDD. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-ISF-NOC](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-f052789f5799d60a"></a>
#### 9. Čistá výběrová funkce drží pořadí

**ID:** `SYMBOL-f052789f5799d60a` · **Funkce:** `223–233` · **Původní název:** `test_vyber_isf_je_cista_funkce_poradi_k5_2`

**Příprava:** Bez databáze; odhady z [`_odhad_isf`](davka-bolus-golden.md#symbol-8b6b2294a686ce31) (testový modul `test_bolus_golden.py`, zde nečten); [`vyber_isf`](../backend/isf.md#symbol-e286c5b8c50ea9a8).

**Požadovaný assert contract:** Večer s blokem (1,68, 7 korekcí) vrátí 1,68; ráno vrátí celodenní 1,5; při dni s 8 korekcemi bez ručního zdroj `rule_100`, s ručním zdroj `rucni`; bez ručního i bez 100/TDD hodnotu `None`.

**Meze:** Tvar odhadu určuje importovaný helper. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-aefad543cb3279ed"></a>
#### 10. Při korekci 0 U se původ ISF přesto vrací

**ID:** `SYMBOL-aefad543cb3279ed` · **Funkce:** `240–249` · **Původní název:** `test_new10_korekce_0_u_isf_evidence_pritomne`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Večer, 22 večerních korekcí po 1,7; CGM 6,0 (na cíli).

**Požadovaný assert contract:** Korekce 0,0 U; evidence: hodnota 1,7, zdroj `blok`, 22 korekcí a text „ISF 1,7 (večer, z 22 korekcí)“.

**Meze:** Bez docstringové výhrady. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-0b9f3752e75feddd"></a>
#### 11. Výzva k jídlu nese původ ISF

**ID:** `SYMBOL-0b9f3752e75feddd` · **Funkce:** `252–258` · **Původní název:** `test_new10_vyzva_k_jidlu_nese_isf_evidence`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Ruční ISF 2,0, IOB 4,0, sacharidy 30 g, CGM 6,0.

**Požadovaný assert contract:** `eat_carbs_instead` je `True` a zdroj evidence je `rucni`.

**Meze:** Gramáž výzvy se nekontroluje. Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-47645bf435b3c612"></a>
#### 12. Ruční 3,0 proti vypočtenému 2,1 vyvolá dialog

**ID:** `SYMBOL-47645bf435b3c612` · **Funkce:** `265–274` · **Původní název:** `test_new11_rucni_3_vypocteny_2_1_prizak`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Odpoledne, ruční 3,0, deset večerních korekcí po 2,1; CGM 6,0.

**Požadovaný assert contract:** `isf_manual_nesouhlas` není `None`: ruční 3,0, vypočtený 2,1, rozdíl −30,0 %, `zobrazit_dialog` `True` a text obsahuje „Smazat“.

**Meze:** Bez docstringu. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md).

<a id="symbol-5ea1c61ce073000d"></a>
#### 13. Rozdíl pod 25 % dialog nevyvolá

**ID:** `SYMBOL-5ea1c61ce073000d` · **Funkce:** `277–282` · **Původní název:** `test_new11_rucni_3_vypocteny_2_4_nic`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Ruční 3,0 a deset korekcí po 2,4.

**Požadovaný assert contract:** `isf_manual_nesouhlas` je `None`.

**Meze:** Bez docstringu. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md).

<a id="symbol-4c7251149bd2bff1"></a>
#### 14. Po volbě „nechat“ se dialog neopakuje

**ID:** `SYMBOL-4c7251149bd2bff1` · **Funkce:** `285–293` · **Původní název:** `test_new11_po_nechat_se_dialog_neopakuje`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Preference `ISF_NECHAT_PREF_KEY` uloží dvojici 3,0 / 2,1; korekce po 2,1.

**Požadovaný assert contract:** `zobrazit_dialog` je `False`.

**Meze:** Jen shodná dvojice. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md).

<a id="symbol-9c320ed5934d51ed"></a>
#### 15. Další změna nad 25 % dialog znovu ukáže

**ID:** `SYMBOL-9c320ed5934d51ed` · **Funkce:** `296–302` · **Původní název:** `test_new11_po_nechat_dalsi_zmena_nad_25_ukaze_znovu`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Uložená dvojice 3,0 / 2,1; korekce po 1,5.

**Požadovaný assert contract:** `zobrazit_dialog` je `True`.

**Meze:** Bez docstringu. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md).

<a id="symbol-cf6020d2464075da"></a>
#### 16. Týdenní změna vypočteného ISF o víc než 25 % se ohlásí

**ID:** `SYMBOL-cf6020d2464075da` · **Funkce:** `309–320` · **Původní název:** `test_new12_1_5_na_1_1_je_zmena`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Ráno, deset odpoledních korekcí po 1,5 před 20 dny a dvanáct po 1,1 před 2 dny; volá [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428) přímo.

**Požadovaný assert contract:** Vybraný ISF je 1,1 a `isf_zmena_tydne` má `predtim` 1,5, `ted` 1,1, `zmena_pct` −26,7 a blok `rano`.

**Meze:** Docstring zaokrouhluje na −27 %; kód vyžaduje −26,7. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md), [CALC-ISF-MEDIAN](../../medicina/isf.md).

<a id="symbol-7cad185dcc871867"></a>
#### 17. Menší týdenní změna se neohlásí

**ID:** `SYMBOL-7cad185dcc871867` · **Funkce:** `323–329` · **Původní název:** `test_new12_1_5_na_1_3_nic`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389), korekce z [`_korekce`](#symbol-263b21683a6dec7f). Stejně jako případ 16, nové korekce po 1,3; IOB se nenahrazuje.

**Požadovaný assert contract:** Vybraný ISF je 1,3 a `isf_zmena_tydne` je `None`.

**Meze:** Bez docstringu. Vazba: [CALC-ISF-NESOUHLAS](../../medicina/isf.md).

<a id="symbol-d2926d098b65b31f"></a>
#### 18. Strop aktivního inzulinu předvyplní 4 U s varováním

**ID:** `SYMBOL-d2926d098b65b31f` · **Funkce:** `336–358` · **Původní název:** `test_o30_tdd_40_iob_12_potreba_6_predvyplni_4_s_varovanim`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Ruční ISF 2,0, TDD 40 přes [`_tdd`](#symbol-947f3a28322d6db7), IOB 12, sacharidy 180 g, CGM 6,0.

**Požadovaný assert contract:** Navržená dávka 4,0 U; `iob_strop`: IOB 12,0, bez stropu 6,0, se stropem 4,0, `na_strope` `False`; první varování je text stropu. Text obsahuje „Strop aktivního inzulinu: 4,0 U“, „12,0 U“ a „(16,0 U)“, číslo 6,0 U v něm jako samostatné není (regulární výraz) a `text_odkryti` obsahuje „Bez stropu appka spočítala 6,0 U“; `no_more_insulin_needed` je `False`.

**Meze:** Komentář na ř. 353–355 uvádí, že text obsahuje „(16.0 U)“ s desetinnou tečkou; kód na ř. 352 vyžaduje „(16,0 U)“ s čárkou a regulární výraz na ř. 356 připouští obojí; platí kód (FIND-D3-1692). Výpočet stropu se zde nehodnotí. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-cbb3e0045f0d97eb"></a>
#### 19. Na stropu je 0 U bez výzvy k jídlu

**ID:** `SYMBOL-cbb3e0045f0d97eb` · **Funkce:** `361–375` · **Původní název:** `test_o30_iob_17_jidlo_je_0u_na_strope_bez_vyzvy`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Ruční ISF 2,0, TDD 40, IOB 17, sacharidy 200 g.

**Požadovaný assert contract:** Bez výzvy k jídlu a bez doporučených gramů; dávka 0, `na_strope` `True`, bez stropu 3,0, důvod „0 U — aktivní inzulin je na stropu.“, `no_more_insulin_needed` `False` a první varování je text stropu.

**Meze:** Docstring popisuje i dřívější výzvu; ta se neověřuje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-682c67b14bdb25ab"></a>
#### 20. Záporná potřeba bez stropu dál vyzve k jídlu

**ID:** `SYMBOL-682c67b14bdb25ab` · **Funkce:** `378–384` · **Původní název:** `test_o30_zaporne_bez_stropu_vyzva_k_jidlu_zustava`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Ruční ISF 2,0, TDD 40, IOB 4, sacharidy 30 g.

**Požadovaný assert contract:** `eat_carbs_instead` je `True`.

**Meze:** Gramáž se nekontroluje. Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-d81add8fff7fdeeb"></a>
#### 21. Bez zásahu stropu není blok stropu

**ID:** `SYMBOL-d81add8fff7fdeeb` · **Funkce:** `387–393` · **Původní název:** `test_o30_bez_zasahu_stropu_zadne_iob_strop`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Ruční ISF 2,0, TDD 40, IOB 2, sacharidy 50 g.

**Požadovaný assert contract:** Dávka 3,0 U a `iob_strop` je `None`.

**Meze:** Bez docstringu. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-707c92efca0aae0e"></a>
#### 22. Pod 3 podáními rozhodne ICR a záporná historie nevyzve k jídlu

**ID:** `SYMBOL-707c92efca0aae0e` · **Funkce:** `411–424` · **Původní název:** `test_o49_burrito_1_podani_zaporna_historie_nevyzve_k_jidlu`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Fixture [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab); ruční ISF 2,0, jedno podání 2 U z [`_podani`](#symbol-d35e3f12d051a137), IOB 3, sacharidy 60 g.

**Požadovaný assert contract:** Bez výzvy; `primary_source` `icr`, dávka 3,0 U; `midi_suggestion` je informativní se zápornou potřebou −1,0 U a dávkou 0,0.

**Meze:** ICR 10 je výchozí hodnota helperu [`_profil`](#symbol-c3b2cc21993f7389). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-ee41691d693d4aff"></a>
#### 23. Od 3 podání je historie hlavní a výzva zůstává

**ID:** `SYMBOL-ee41691d693d4aff` · **Funkce:** `427–433` · **Původní název:** `test_o49_hranice_3_podani_vyzva_zustava`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Tři podání po 2 U, IOB 3, sacharidy 60 g.

**Požadovaný assert contract:** `eat_carbs_instead` je `True`.

**Meze:** Jen hranice 3. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-741be60697548761"></a>
#### 24. Bez ICR zůstává historie jediným zdrojem

**ID:** `SYMBOL-741be60697548761` · **Funkce:** `436–443` · **Původní název:** `test_o49_bez_icr_zustava_historie_jediny_zdroj`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). Profil bez ICR, jedno podání, IOB 3.

**Požadovaný assert contract:** `eat_carbs_instead` je `True`.

**Meze:** Že chybí i TDD, uvádí jen docstring. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-cecd7ef072f9d46d"></a>
#### 25. Úspěšnost se počítá jen z vyhodnocených

**ID:** `SYMBOL-cecd7ef072f9d46d` · **Funkce:** `450–469` · **Původní název:** `test_o52_tvaroh_8_uspech_2_neuspech_5_nelze_posoudit_je_80`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); profil z [`_profil`](#symbol-c3b2cc21993f7389). 15 protokolů jídla: 8 úspěšných, 2 neúspěšné a 5 s `success` `None`.

**Požadovaný assert contract:** Historie návrhu: 15 výskytů, 8 úspěšných, `success_rate_pct` 80,0, 10 vyhodnocených a 5 „nelze posoudit“; [`get_meal_history`](../backend/bolus-potvrzeni-korekce.md#symbol-3d8995675b0f0fff) vrátí také 80,0.

**Meze:** Hláška „dnes 53,3 %“ popisuje dřívější stav. Vazba: bez CALC karty (případ kontroluje poměr úspěšných k vyhodnoceným v historii návrhu; karta úspěšnosti katalogu popisuje jiné rozhraní).

<a id="symbol-0460dc51512b96e5"></a>
#### 26. Volba „nechat“ se uloží přes profil

**ID:** `SYMBOL-0460dc51512b96e5` · **Funkce:** `476–493` · **Původní název:** `test_new11_nechat_se_ulozi_pres_profil`

**Příprava:** Přes API `PUT /api/v1/profile`. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Klíč preference je v routeru i službě stejný; uložení dvojice vrátí 200 a uložené hodnoty 3,0 a 2,1; nesmyslná hodnota předchozí volbu nezmění; `None` klíč odstraní a jiná preference (`steps`) zůstane.

**Meze:** Jde přes skutečnou databázi a HTTP klienta fixture. Vazba: bez CALC karty (případ kontroluje uložení preference přes API).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-isf-vyber-blok-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_isf_vyber_blok_2026_09_2x.py` · **Umístění:** `1–493` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí majitele (K5-2, DK4, K4-1 B, O30, O49, O52) a postup běhu proti sandboxové PostgreSQL. Importuje modely dávky, korekce ISF, protokolu jídla a profilu a `services.bolus_calculator_service` jako `bcs` a definuje `_CIL_HODINA` a `VECER_7`.

<a id="symbol-e30766434a43e034"></a>
#### `_tz_pro_blok`

**ID:** `SYMBOL-e30766434a43e034` · **Umístění:** `45–50` · **Role:** pomocná definice

Vrátí zónu `Etc/GMT±N`, ve které je teď místní hodina uprostřed bloku podle `_CIL_HODINA` (posun −12 až +11; znaménko Etc/GMT je obrácené). Podle výskytu jména ve zdroji ho žádný z 26 případů modulu nevolá přímo; používá ho helper [`_profil`](#symbol-c3b2cc21993f7389).

<a id="symbol-c3b2cc21993f7389"></a>
#### `_profil`

**ID:** `SYMBOL-c3b2cc21993f7389` · **Umístění:** `53–59` · **Role:** pomocná definice

Přidá `UserProfile` (cíle 4,0–8,0, cíl po jídle, ruční ISF, ICR výchozí 10,0, zóna z [`_tz_pro_blok`](#symbol-e30766434a43e034), preference) a provede `flush`. Podle výskytu jména ve zdroji ho používá 24 z 26 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25).

<a id="symbol-263b21683a6dec7f"></a>
#### `_korekce`

**ID:** `SYMBOL-263b21683a6dec7f` · **Umístění:** `62–78` · **Role:** pomocná definice

Pro hodnoty ISF přidá dávku 2 U a záznam `ISFKorekce` daného bloku (pokles CGM = ISF × 2, pokrytí 1,0, zdroj `dexcom_g7`) s časem `dni_zpet` dní (výchozí 20) a hodinou podle pořadí. Docstring uvádí dávky starší 14 dní; případy 16 a 17 předávají 2 dny. Podle výskytu jména ve zdroji ho používá 15 z 26 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 10, 12, 13, 14, 15, 16, 17).

<a id="symbol-9f392291cbe7fe89"></a>
#### `_iob`

**ID:** `SYMBOL-9f392291cbe7fe89` · **Umístění:** `81–84` · **Role:** pomocná definice

Vrátí vnořenou korutinu, která vrací zadaný IOB. Podle výskytu jména ve zdroji ho používá 23 z 26 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25).

<a id="symbol-38b0ad866eeb0c4c"></a>
#### `_iob._f` (vnořená funkce)

**ID:** `SYMBOL-38b0ad866eeb0c4c` · **Umístění:** `82–83` · **Role:** pomocná definice · **Vlastník:** [`_iob`](#symbol-9f392291cbe7fe89)

Vnořená korutina: vrátí hodnotu IOB z uzávěru. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_iob`](#symbol-9f392291cbe7fe89) na ř. 84.

<a id="symbol-cc6ae615f1644f40"></a>
#### `_tdd_stats`

**ID:** `SYMBOL-cc6ae615f1644f40` · **Umístění:** `87–90` · **Role:** pomocná definice

Vrátí vnořenou korutinu, která vrací dvojici (TDD, počet dní; výchozí 14). Podle výskytu jména ve zdroji ho používají 2 z 26 případů modulu (č. 3, 7).

<a id="symbol-ea25c84892ad05a5"></a>
#### `_tdd_stats._f` (vnořená funkce)

**ID:** `SYMBOL-ea25c84892ad05a5` · **Umístění:** `88–89` · **Role:** pomocná definice · **Vlastník:** [`_tdd_stats`](#symbol-cc6ae615f1644f40)

Vnořená korutina: vrátí dvojici TDD a počtu dní. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_tdd_stats`](#symbol-cc6ae615f1644f40) na ř. 90.

<a id="symbol-947f3a28322d6db7"></a>
#### `_tdd`

**ID:** `SYMBOL-947f3a28322d6db7` · **Umístění:** `93–96` · **Role:** pomocná definice

Vrátí vnořenou korutinu, která vrací zadané průměrné TDD. Podle výskytu jména ve zdroji ho používají 4 z 26 případů modulu (č. 18, 19, 20, 21).

<a id="symbol-c7f883c194790b3b"></a>
#### `_tdd._f` (vnořená funkce)

**ID:** `SYMBOL-c7f883c194790b3b` · **Umístění:** `94–95` · **Role:** pomocná definice · **Vlastník:** [`_tdd`](#symbol-947f3a28322d6db7)

Vnořená korutina: vrátí hodnotu TDD z uzávěru. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_tdd`](#symbol-947f3a28322d6db7) na ř. 96.

<a id="symbol-21b20936acf8cd6f"></a>
#### `_navrh`

**ID:** `SYMBOL-21b20936acf8cd6f` · **Umístění:** `99–104` · **Role:** pomocná definice

Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s porcí 1, zadaným CGM, sacharidy (výchozí 10 g), IOB, stabilním trendem, čerstvým CGM a češtinou a vrátí odpověď. Podle výskytu jména ve zdroji ho používá 22 z 26 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 10, 11, 12, 13, 14, 15, 18, 19, 20, 21, 22, 23, 24, 25).

<a id="symbol-d35e3f12d051a137"></a>
#### `_podani`

**ID:** `SYMBOL-d35e3f12d051a137` · **Umístění:** `400–408` · **Role:** pomocná definice

Přidá zadaný počet protokolů jídla s bolusem dané velikosti (vyhodnoceno, úspěch, bez sdíleného bolusu, shluk IOB `high`) a provede `flush`. Podle výskytu jména ve zdroji ho používají 3 z 26 případů modulu (č. 22, 23, 24).

## Modul 8: `test_katalog_potravin_2026_09_2x.py`

**Zdroj:** `backend/tests/test_katalog_potravin_2026_09_2x.py`

Serverový modul V2b-B (25. 9. 2026) hlídá katalog potravin: slévání výrobků stejného názvu (C17) včetně datového skriptu `katalog_slite_stale`, příznak „sacharidy včetně vlákniny“ u USDA (NUT01), ukládání čistého textu bez HTML entit a escapování až při výstupu (NEW15, skript `oprava_amp_nazvu`), sloučení dvou položek tvarohu datovým skriptem `sloucit_tvaroh_34_do_11` (NEW14) a úspěšnost jídla jen z vyhodnocených (MU03). Síť nahrazuje atrapa klienta z [`_fake_client_factory`](#symbol-51ea1f5331d47726). Docstring tvrdí, že každý případ označený hvězdičkou proti kódu před V2b-B padal; je to tvrzení autora testu. Konstanta `TVAROH` je název slučované položky. Syntetický klíč USDA, e-mail a heslo druhého uživatele se neopisují. Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab) z `backend/tests/conftest.py`; jejich popis je v přijaté referenci [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md) a v tomto balíku se `conftest.py` znovu nečetl. Popis přípravy vychází z volání v testu, z docstringu a z této reference. Asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-e78332508038dda4"></a>
#### 1. Sken jogurtu B nepřepíše jogurt A

**ID:** `SYMBOL-e78332508038dda4` · **Funkce:** `98–128` · **Původní název:** `test_c17_sken_b_neprepise_jogurt_a`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Síť nahrazuje atrapa z [`_fake_client_factory`](#symbol-51ea1f5331d47726) (přes `monkeypatch` na `fls.httpx.AsyncClient`). Dva výrobky z [`_jogurt`](#symbol-74c97c9d53d38fca) se stejným názvem: A 5 g a B 14 g na 100 g; skeny A, B a znovu A přes [`lookup_barcode`](../backend/potraviny-hledani.md#symbol-867b41a53e8d0507).

**Požadovaný assert contract:** A má 5,0, B 14,0 a druhý sken A 5,0 s vlastním čárovým kódem a `source_id`; výpočet 150 g při ICR 10 dá 0,8; v katalogu jsou dva řádky s čárovými kódy A a B a `barcode` se rovná `source_id`.

**Meze:** Výpočet dávky je aritmetika v testu, ne volání kalkulačky. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-3343c03494fbe439"></a>
#### 2. USDA se stejným názvem a jiným ID dá dva řádky

**ID:** `SYMBOL-3343c03494fbe439` · **Funkce:** `131–140` · **Původní název:** `test_c17_usda_stejny_nazev_jine_fdcid_dva_radky`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). [`_upsert_food`](../backend/potraviny-hledani.md#symbol-87da9ef77dc6dcfa) dvakrát s `source_id` 111 a 222.

**Požadovaný assert contract:** Řádky mají sacharidy 4,7 a 12,0.

**Meze:** Bez sítě. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-d3702dfb24bbea6d"></a>
#### 3. Záznam bez čárového kódu se stejným ID se aktualizuje

**ID:** `SYMBOL-d3702dfb24bbea6d` · **Funkce:** `143–154` · **Původní název:** `test_c17_bez_barcode_stejne_source_id_se_aktualizuje`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Dvakrát `_upsert_food` se `source_id` 333 a sacharidy 28,0 a 28,2.

**Požadovaný assert contract:** Je jeden řádek se sacharidy 28,2.

**Meze:** Bez sítě. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-32f52d5e5acf7550"></a>
#### 4. Řádek s čárovým kódem se podle jména nepřepíše

**ID:** `SYMBOL-32f52d5e5acf7550` · **Funkce:** `157–168` · **Původní název:** `test_c17_radek_s_barcode_se_podle_jmena_nenajde`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Řádek „Tvaroh“ s čárovým kódem a 3,5 g; pak `_upsert_food` stejného jména bez kódu a ID se 40,0 g.

**Požadovaný assert contract:** Původní řádek je jeden a má 3,5 g.

**Meze:** Kolik řádků vznikne celkem, test nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-9a26a2fa5c107002"></a>
#### 5. Skript slitých řádků: nanečisto, záloha, ostře a idempotence

**ID:** `SYMBOL-9a26a2fa5c107002` · **Funkce:** `186–212` · **Původní název:** `test_c17_skript_nanecisto_zaloha_ostre_idempotentni`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Slitý a čistý řádek z [`_slity_radek`](#symbol-113b97d65aeb2960); skript [`proved`](../provoz/udrzba-sliteho-katalogu.md#symbol-3fa331139c0a045a) s adresářem `tmp_path`.

**Požadovaný assert contract:** Nanečisto: slitý je v `id`, čistý ne, nic nezměněno, bez zálohy. Záloha: nic nezměněno, soubor zálohy (test ho čte přes `Path(...).read_text`) obsahuje slitý řádek. Ostře: aspoň jedna změna, slitý má `last_fetched_at` `None`, čistý ne. Druhý ostrý běh: slitý v `id` není a nic se nezmění.

**Meze:** Skript se zde nečetl. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-b0dbc5cba834e922"></a>
#### 6. Slitý řádek se při skenu stáhne znovu

**ID:** `SYMBOL-b0dbc5cba834e922` · **Funkce:** `215–236` · **Původní název:** `test_c17_slity_radek_se_pri_skenu_stahne_znovu`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Slitý řádek, ostrý běh skriptu; hledání [`search_foods`](../backend/potraviny-hledani.md#symbol-d868887fa9ff544f) bez OFF (lambda `_can_search_off`); pak síť nahrazuje atrapa z [`_fake_client_factory`](#symbol-51ea1f5331d47726) (přes `monkeypatch` na `fls.httpx.AsyncClient`) se správnými daty.

**Požadovaný assert contract:** V hledání má slitý řádek `needs_refresh` `True`; sken jeho čárového kódu zavolá atrapu, vrátí 5,0 g, `source_id` rovné čárovému kódu a `needs_refresh` `False`.

**Meze:** Bez docstringové výhrady. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-fbd31b74e9238bc5"></a>
#### 7. USDA nese příznak vlákniny a číslo se nemění

**ID:** `SYMBOL-fbd31b74e9238bc5` · **Funkce:** `243–266` · **Původní název:** `test_nut01_usda_nese_priznak_vlakniny_cislo_beze_zmeny`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Syntetický klíč USDA v prostředí (neopisuje se); síť nahrazuje atrapa z [`_fake_client_factory`](#symbol-51ea1f5331d47726) (přes `monkeypatch` na `fls.httpx.AsyncClient`). Položka ovsa se sacharidy 66,3 a vlákninou 10,6; [`lookup_usda`](../backend/potraviny-hledani.md#symbol-f2e93dee7d5b51bc).

**Požadovaný assert contract:** Jedna položka: sacharidy 66,3, vláknina 10,6, `carbs_include_fiber` `True` a neprázdná poznámka; v hledání z cache (bez OFF) má stejná položka příznak `True` a sacharidy 66,3.

**Meze:** Text poznámky se nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-b04c26bb08c8c909"></a>
#### 8. Položka OFF má příznak vlákniny neznámý

**ID:** `SYMBOL-b04c26bb08c8c909` · **Funkce:** `269–275` · **Původní název:** `test_nut01_off_polozka_priznak_nevime`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Síť nahrazuje atrapa z [`_fake_client_factory`](#symbol-51ea1f5331d47726) (přes `monkeypatch` na `fls.httpx.AsyncClient`). Jogurt 5 g.

**Požadovaný assert contract:** `carbs_include_fiber` je `None` a sacharidy 5,0.

**Meze:** Jen jedna položka. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-4461f3b457491d3f"></a>
#### 9. Ampersand zůstane čistý

**ID:** `SYMBOL-4461f3b457491d3f` · **Funkce:** `282–289` · **Původní název:** `test_new15_sanitize_ampersand_zustava_cisty`

**Příprava:** `sanitize_text` z `utils.text` ([textové čištění](../backend/textove-cisteni.md)).

**Požadovaný assert contract:** „A & B“ zůstane, název s `&` zůstane, dvojí sanitizace nic nepřidá a poškozený `&amp;amp;` se vyčistí na `&`.

**Meze:** Jen vyjmenované vstupy. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-3e2ce941f1056d81"></a>
#### 10. Sanitizace je idempotentní

**ID:** `SYMBOL-3e2ce941f1056d81` · **Funkce:** `292–296` · **Původní název:** `test_new15_sanitize_idempotentni`

**Příprava:** Sedm vstupů s `&`, tagy, porovnáním, entitami a uvozovkami.

**Požadovaný assert contract:** Druhé volání vrátí totéž co první.

**Meze:** Jen idempotence, ne podoba výstupu. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-ddf26e4a38b5c096"></a>
#### 11. Ochrana proti XSS zůstává

**ID:** `SYMBOL-ddf26e4a38b5c096` · **Funkce:** `299–320` · **Původní název:** `test_new15_xss_ochrana_zustava`

**Příprava:** Tagy, zakódované entity, řídicí znak uvnitř tagu, neukončený tag a nevinné `<`.

**Požadovaný assert contract:** `<b>x</b>` dá `x`; obrázek s handlerem dá jen text; u šesti útoků výstup neobsahuje `<script`, `<img` ani `<!--` a obsahuje „Oběd“; neukončený tag nezůstane jako `<img` a výstup je stabilní; `3 < 5` a `<3` zůstanou; řídicí znaky zmizí a tabulátor i nový řádek zůstanou.

**Meze:** Úplnost ochrany proti XSS se nedokládá, jen vyjmenované vstupy. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-2e6e979fab0bdba0"></a>
#### 12. Report escapuje až při výstupu

**ID:** `SYMBOL-2e6e979fab0bdba0` · **Funkce:** `323–327` · **Původní název:** `test_new15_report_escapuje_ampersand`

**Příprava:** [`_esc`](../backend/report-vstupy.md#symbol-57dac1454d37803a) nad sanitizovaným textem.

**Požadovaný assert contract:** „Rice & Chicken“ dá `Rice &amp; Chicken` a uvozovky s handlerem se escapují na `&quot;`.

**Meze:** Jen dva vstupy. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-f49726431c3b8e51"></a>
#### 13. API uloží název bez entity

**ID:** `SYMBOL-f49726431c3b8e51` · **Funkce:** `330–339` · **Původní název:** `test_new15_api_ulozi_nazev_bez_entity`

**Příprava:** Přes API `POST /api/v1/meals/` s názvem obsahujícím `&`. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Status 200 nebo 201, odpověď má název beze změny a v databázi název neobsahuje `&amp;`.

**Meze:** Jde přes skutečnou databázi a HTTP klienta fixture. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-06e7b209f06b4e9b"></a>
#### 14. Skript opraví existující názvy

**ID:** `SYMBOL-06e7b209f06b4e9b` · **Funkce:** `342–378` · **Původní název:** `test_new15_skript_opravi_existujici_nazvy`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Fixture [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); jídlo s poškozeným názvem, normalizací a poznámkou, čisté jídlo, alias a událost se snímkem názvu; skript [`proved`](../provoz/oprava-amp-nazvu.md#symbol-496e51fb2155b6c5).

**Požadovaný assert contract:** Nanečisto aspoň 4 kandidáti a nic nezměněno; ostře aspoň 4 změny a záloha; název, normalizace, poznámka, alias, normalizovaný alias a snímek jsou opravené a čisté jídlo beze změny; druhý ostrý běh: 0 kandidátů a 0 změn.

**Meze:** Skript se zde nečetl. Vazba: bez CALC karty (případ kontroluje čištění textu a escapování).

<a id="symbol-d2094c8ffcc0fd01"></a>
#### 15. Sloučení nanečisto nic nezapíše

**ID:** `SYMBOL-d2094c8ffcc0fd01` · **Funkce:** `423–438` · **Původní název:** `test_new14_nanecisto_nic_nezapise`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Fixture [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); dvě položky z [`_dva_tvarohy`](#symbol-64cadab25ba69328); skript [`proved`](../provoz/slouceni-katalogove-polozky.md#symbol-00e1535a197fa9e2) nanečisto.

**Požadovaný assert contract:** Odkazy: 3 události, 3 protokoly, 1 návrh, 2 aliasy; nic nezměněno, bez zálohy; počty odkazů ([`_pocty_odkazu`](#symbol-7f6d8c4dac77da04)) beze změny, zdroj aktivní a `tmp_path` prázdný.

**Meze:** Skript se zde nečetl. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-b5b3db62c2216b11"></a>
#### 16. Ostré sloučení přesune odkazy a druhý běh nic nezmění

**ID:** `SYMBOL-b5b3db62c2216b11` · **Funkce:** `441–481` · **Původní název:** `test_new14_ostre_presune_vse_a_druhy_beh_nic`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Fixture [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); dvě položky tvarohu; skript zálohu a pak ostře.

**Požadovaný assert contract:** Záloha bez změn obsahuje 3 události a obě jídla (soubor zálohy test čte přes `Path(...).read_text`); ostře změny a záloha. U zdroje zůstane jediný alias a jinak nula odkazů; cíl má 3 události, 3 protokoly, 1 návrh a aliasy „snidane tvaroh“ a „tvaroh“. Zdroj je neaktivní s poznámkou „Sloučeno do“ a stále existuje, cíl aktivní. Druhý běh: 0 změn a jediný zbylý odkaz je přeskočený duplicitní alias.

**Meze:** Docstring (ř. 442) uvádí přesun všeho; kód na ř. 458 požaduje, aby u zdroje zůstal jeden duplicitní alias (komentář ř. 456–457); platí kód (FIND-D3-1693). Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-4c53d02ad6bef1ec"></a>
#### 17. Sloučení položek různých uživatelů se odmítne

**ID:** `SYMBOL-4c53d02ad6bef1ec` · **Funkce:** `484–502` · **Původní název:** `test_new14_odmitne_cizi_uzivatele`

**Příprava:** Fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9). Fixture [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f); druhý uživatel (e-mail a heslo atrap se neopisují) s vlastní položkou.

**Požadovaný assert contract:** Skript vyhodí `SystemExit` a cizí položka zůstane aktivní.

**Meze:** Že se nic nezapsalo, dokládá jen aktivní cizí položka. Vazba: bez CALC karty (případ kontroluje katalog potravin, jeho slévání a skripty).

<a id="symbol-c19fe642215f5fc9"></a>
#### 18. Úspěšnost se počítá z vyhodnocených

**ID:** `SYMBOL-c19fe642215f5fc9` · **Funkce:** `509–525` · **Původní název:** `test_mu03_uspesnost_z_vyhodnocenych`

**Příprava:** Přes API `GET /api/v1/meals/stats`; fixture [`test_meal`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-5e348a790e236eab); pět vyhodnocených úspěšných a tři nevyhodnocené protokoly. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** Řádek jídla: 8 výskytů, 5 vyhodnocených, 5 úspěšných a úspěšnost 1,0.

**Meze:** Jde přes skutečnou databázi a HTTP klienta fixture. Vazba: [CALC-CATALOG-SUCCESS](../../medicina/statistiky-katalogu.md).

<a id="symbol-3e91178170f45df0"></a>
#### 19. Bez vyhodnocení je úspěšnost neznámá

**ID:** `SYMBOL-3e91178170f45df0` · **Funkce:** `528–536` · **Původní název:** `test_mu03_bez_vyhodnoceni_uspesnost_nevime`

**Příprava:** Jeden nevyhodnocený protokol. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu).

**Požadovaný assert contract:** 0 vyhodnocených a úspěšnost `None`.

**Meze:** Status odpovědi se nekontroluje. Vazba: [CALC-CATALOG-SUCCESS](../../medicina/statistiky-katalogu.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-katalog-potravin-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_katalog_potravin_2026_09_2x.py` · **Umístění:** `1–536` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vypisuje rozhodnutí C17, NUT01, NEW15, NEW14 a MU03 z dokumentu rozhodnutí (neotevírán) a tvrdí, že případy s hvězdičkou proti dřívějšímu kódu padaly. Importuje modely jídla, aliasu, události, protokolu, návrhu a veřejné potraviny, `services.food_lookup_service` jako `fls` a `sanitize_text` a definuje `TVAROH`.

<a id="symbol-395032b74d9304c1"></a>
#### `_FakeResp`

**ID:** `SYMBOL-395032b74d9304c1` · **Umístění:** `41–47` · **Role:** pomocná definice

Třída: odpověď atrapy se statusem a tělem. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_fake_client_factory`](#symbol-51ea1f5331d47726).

<a id="symbol-c3266fdfa197f787"></a>
#### `_FakeResp.__init__` (metoda třídy)

**ID:** `SYMBOL-c3266fdfa197f787` · **Umístění:** `42–44` · **Role:** pomocná definice · **Vlastník:** [`_FakeResp`](#symbol-395032b74d9304c1)

Konstruktor: uloží status a tělo.

<a id="symbol-9d5f15f4953f998f"></a>
#### `_FakeResp.json` (metoda třídy)

**ID:** `SYMBOL-9d5f15f4953f998f` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_FakeResp`](#symbol-395032b74d9304c1)

Vrátí tělo.

<a id="symbol-51ea1f5331d47726"></a>
#### `_fake_client_factory`

**ID:** `SYMBOL-51ea1f5331d47726` · **Umístění:** `50–81` · **Role:** pomocná definice

Vstupy: výrobky OFF podle čárového kódu, potraviny USDA a volitelný seznam volání. Vrátí vnořenou třídu klienta, která odpovídá na produkt OFF, hledání USDA a hledání OFF. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 1, 6, 7, 8).

<a id="symbol-f3d56a932a6852db"></a>
#### `_fake_client_factory._FakeClient` (vnořená třída)

**ID:** `SYMBOL-f3d56a932a6852db` · **Umístění:** `56–79` · **Role:** pomocná definice · **Vlastník:** [`_fake_client_factory`](#symbol-51ea1f5331d47726)

Vnořená třída klienta: kontextový manažer s metodou `get`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující definice [`_fake_client_factory`](#symbol-51ea1f5331d47726) na ř. 81.

<a id="symbol-174a7a2e83a4f240"></a>
#### `_fake_client_factory._FakeClient.__init__` (metoda třídy)

**ID:** `SYMBOL-174a7a2e83a4f240` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_fake_client_factory._FakeClient`](#symbol-f3d56a932a6852db)

Konstruktor: argumenty ignoruje.

<a id="symbol-192589efeb359443"></a>
#### `_fake_client_factory._FakeClient.__aenter__` (metoda třídy)

**ID:** `SYMBOL-192589efeb359443` · **Umístění:** `60–61` · **Role:** pomocná definice · **Vlastník:** [`_fake_client_factory._FakeClient`](#symbol-f3d56a932a6852db)

Vrátí sám sebe.

<a id="symbol-0e16ff6b08ad39b1"></a>
#### `_fake_client_factory._FakeClient.__aexit__` (metoda třídy)

**ID:** `SYMBOL-0e16ff6b08ad39b1` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_fake_client_factory._FakeClient`](#symbol-f3d56a932a6852db)

Vrátí `False`.

<a id="symbol-8fd4fbc69a396abb"></a>
#### `_fake_client_factory._FakeClient.get` (metoda třídy)

**ID:** `SYMBOL-8fd4fbc69a396abb` · **Umístění:** `66–79` · **Role:** pomocná definice · **Vlastník:** [`_fake_client_factory._FakeClient`](#symbol-f3d56a932a6852db)

Zaznamená URL (je-li seznam volání). Produkt OFF: podle kódu vrátí `status` 1 s výrobkem, nebo `status` 0; hledání USDA vrátí potraviny; hledání OFF prázdný seznam; jinak 404.

<a id="symbol-74c97c9d53d38fca"></a>
#### `_jogurt`

**ID:** `SYMBOL-74c97c9d53d38fca` · **Umístění:** `84–91` · **Role:** pomocná definice

Vrátí výrobek OFF „Jogurt bílý“ se zadaným kódem a sacharidy na 100 g a úplností 0,9. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 1, 6, 8).

<a id="symbol-113b97d65aeb2960"></a>
#### `_slity_radek`

**ID:** `SYMBOL-113b97d65aeb2960` · **Umístění:** `173–183` · **Role:** pomocná definice

Přidá slitý řádek (čárový kód se liší od `source_id`, 14 g) a čistý řádek (5 g) a vrátí oba. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 5, 6).

<a id="symbol-64cadab25ba69328"></a>
#### `_dva_tvarohy`

**ID:** `SYMBOL-64cadab25ba69328` · **Umístění:** `388–410` · **Role:** pomocná definice

Přidá cílovou a zdrojovou položku `TVAROH`, ke zdroji tři události s protokolem, jeden návrh dávky a aliasy „tvaroh“ a „snídaně tvaroh“, k cíli alias „tvaroh“. Vrátí cíl a zdroj. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 15, 16, 17).

<a id="symbol-7f6d8c4dac77da04"></a>
#### `_pocty_odkazu`

**ID:** `SYMBOL-7f6d8c4dac77da04` · **Umístění:** `413–420` · **Role:** pomocná definice

Pro jídlo vrátí počty řádků událostí, protokolů, návrhů a aliasů podle jména tabulky. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 15, 16).

### Vnořené callbacky (lambdy)

<a id="symbol-c0c57cfcb9b6e600"></a>
#### `test_c17_slity_radek_se_pri_skenu_stahne_znovu.lambda#1`

**ID:** `SYMBOL-c0c57cfcb9b6e600` · **Umístění:** ř. 223 · **Role:** vnořený callback případu · **Vlastník:** [případ 8.6 `test_c17_slity_radek_se_pri_skenu_stahne_znovu`](#symbol-b0dbc5cba834e922)

**Kdy se volá:** Když hledání zjišťuje, zda smí volat OFF (`_can_search_off`). **Co dělá:** Vrátí `False`, takže hledání použije jen cache.

<a id="symbol-fde8cb9bfd537400"></a>
#### `test_nut01_usda_nese_priznak_vlakniny_cislo_beze_zmeny.lambda#1`

**ID:** `SYMBOL-fde8cb9bfd537400` · **Umístění:** ř. 262 · **Role:** vnořený callback případu · **Vlastník:** [případ 8.7 `test_nut01_usda_nese_priznak_vlakniny_cislo_beze_zmeny`](#symbol-fbd31b74e9238bc5)

**Kdy se volá:** Když hledání zjišťuje, zda smí volat OFF (`_can_search_off`). **Co dělá:** Vrátí `False`, takže hledání použije jen cache.

## Modul 9: `test_kdo_potvrdil_sdileni_2026_09_23.py`

**Zdroj:** `backend/tests/test_kdo_potvrdil_sdileni_2026_09_23.py`

Serverový modul z 23. 9. 2026 hlídá doklad, která verze klienta potvrdila vydání veřejného odkazu: bránu [`_kdo_potvrdil`](../backend/report-export-tokeny-csv.md#symbol-e30976610966021d) (verze jen spolu s potvrzením, jinak `None`), pole `sharing_ack_client` ve schématu `ExportGenerateBody` se stropem 32 znaků jako `app_version` tepu, sloupec modelu `ReportToken`, migraci 0088 bez backfillu a volání brány v `generate_report` (statická analýza `ast` souboru `routers/export_report.py`). Docstring uvádí běh bez databáze s volbou `--noconftest`; syntetický připojovací řetězec v docstringu se neopisuje. Konstanta `_NYNI` (23. 9. 2026 12:00 UTC). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-06e8a57145c97dfb"></a>
#### 1. Potvrzení s verzí zanechá doklad

**ID:** `SYMBOL-06e8a57145c97dfb` · **Funkce:** `66–68` · **Původní název:** `test_potvrzeni_s_verzi_zanecha_doklad_kdo`

**Příprava:** [`_Telo`](#symbol-c9d9975f1f353dbc) s potvrzením a verzí; brána z [`_kdo`](#symbol-9a470be9a39815c4) s časem `_NYNI`.

**Požadovaný assert contract:** Vrátí verzi beze změny.

**Meze:** Jen jedna verze. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-3f277c51f5943a51"></a>
#### 2. Verze se ořízne o okrajové mezery

**ID:** `SYMBOL-3f277c51f5943a51` · **Funkce:** `71–73` · **Původní název:** `test_verze_se_orizne_o_bile_znaky_ale_neprepisuje`

**Příprava:** Verze s mezerami na okrajích.

**Požadovaný assert contract:** Vrátí verzi bez okrajových mezer.

**Meze:** Jiné bílé znaky se nezkouší. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-57444eda5f11fd96"></a>
#### 3. Chybějící verze je neznámá

**ID:** `SYMBOL-57444eda5f11fd96` · **Funkce:** `81–87` · **Dekorátor:** ř. 80 · **Původní název:** `test_chybejici_verze_je_nevime`

**Příprava:** Parametrizace `klient`: `None`, prázdný řetězec a mezery, tedy 3 instance.

**Požadovaný assert contract:** Vrátí `None`.

**Meze:** Bez dalších tvarů. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-4e2ff2004c331462"></a>
#### 4. Bez těla je výsledek neznámý a nespadne

**ID:** `SYMBOL-4e2ff2004c331462` · **Funkce:** `90–92` · **Původní název:** `test_bez_tela_je_nevime_a_nespadne`

**Příprava:** Tělo `None` a čas `None`.

**Požadovaný assert contract:** Vrátí `None`.

**Meze:** Bez výjimky. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-397bd0ea8588e103"></a>
#### 5. Verze bez potvrzení se nezapíše

**ID:** `SYMBOL-397bd0ea8588e103` · **Funkce:** `95–102` · **Původní název:** `test_verze_bez_potvrzeni_se_nezapise`

**Příprava:** Potvrzení `None` a verze; čas `None`.

**Požadovaný assert contract:** Vrátí `None`.

**Meze:** Bez docstringové výhrady. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-035c46b31c2c0588"></a>
#### 6. Verze, která není řetězec, je neznámá

**ID:** `SYMBOL-035c46b31c2c0588` · **Funkce:** `105–107` · **Původní název:** `test_neretezec_je_nevime`

**Příprava:** Verze jako číslo 17.

**Požadovaný assert contract:** Vrátí `None`.

**Meze:** Jen celé číslo. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-b43b806bfac9508a"></a>
#### 7. Schéma má pole a výchozí je neznámé

**ID:** `SYMBOL-b43b806bfac9508a` · **Funkce:** `114–122` · **Původní název:** `test_schema_ma_pole_a_vychozi_je_nevime`

**Příprava:** `ExportGenerateBody` bez argumentů a s potvrzením a verzí.

**Požadovaný assert contract:** Výchozí `sharing_ack_client` je `None`; zadaná verze se uloží.

**Meze:** Bez dalších polí. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-88a70b2316500caa"></a>
#### 8. Strop délky verze je stejný jako u tepu

**ID:** `SYMBOL-88a70b2316500caa` · **Funkce:** `125–138` · **Původní název:** `test_schema_ma_stejny_strop_jako_heartbeat`

**Příprava:** Metadata `max_length` polí `app_version` tepu a `sharing_ack_client`.

**Požadovaný assert contract:** Obě hodnoty jsou 32 a řetězec 33 znaků vyhodí `ValidationError`.

**Meze:** Bez dalších omezení. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-003208ea84594931"></a>
#### 9. Sloupec modelu je nullable bez výchozí hodnoty

**ID:** `SYMBOL-003208ea84594931` · **Funkce:** `141–152` · **Původní název:** `test_model_ma_sloupec_bez_defaultu`

**Příprava:** Sloupec `sharing_ack_client` modelu `ReportToken`.

**Požadovaný assert contract:** `nullable` je `True`, `default` a `server_default` jsou `None` a délka typu je 32.

**Meze:** Model, ne databáze. Vazba: bez CALC karty (případ kontroluje doklad verze klienta u potvrzení sdílení).

<a id="symbol-e85e89e8d71b450e"></a>
#### 10. Migrace 0088 je aditivní, nullable a bez backfillu

**ID:** `SYMBOL-e85e89e8d71b450e` · **Funkce:** `155–171` · **Původní název:** `test_migrace_je_additivni_nullable_bez_backfillu`

**Příprava:** Čte soubor migrace `0088_report_token_sharing_ack_client.py`; z kódu bez komentářových řádků vezme část za posledními trojitými uvozovkami.

**Požadovaný assert contract:** Text obsahuje revizi 0088, předchozí 0087 a `nullable=True`, neobsahuje `server_default`; v těle kódu není `UPDATE` (kromě slova `UPGRADE`); není `op.drop_table` a je `op.drop_column(TABLE, COLUMN)`.

**Meze:** Textová kontrola; soubor migrace se zde nečetl. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-d06ad504c1dc6004"></a>
#### 11. Endpoint bránu volá a výsledek zapisuje na token

**ID:** `SYMBOL-d06ad504c1dc6004` · **Funkce:** `174–197` · **Původní název:** `test_endpoint_branu_vola_a_zapisuje_na_token`

**Příprava:** Parsuje `routers/export_report.py` modulem `ast` a najde funkci `generate_report`.

**Požadovaný assert contract:** Funkce existuje, mezi volanými jmény je `_kdo_potvrdil` a mezi pojmenovanými argumenty volání `ReportToken` je `sharing_ack_client`.

**Meze:** Že se zapisuje právě výsledek brány, test neověřuje. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-kdo-potvrdil-sdileni-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_kdo_potvrdil_sdileni_2026_09_23.py` · **Umístění:** `1–197` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje sloupec a pole verze klienta (migrace 0088), zásadu „chybějící údaj je neznalost“ a běh bez databáze s volbou `--noconftest` (syntetický připojovací řetězec se neopisuje). Importuje `ast` a `pytest` a definuje `_BACKEND`, `_EXPORT`, `_MIGRACE` a `_NYNI`.

<a id="symbol-c9d9975f1f353dbc"></a>
#### `_Telo`

**ID:** `SYMBOL-c9d9975f1f353dbc` · **Umístění:** `47–53` · **Role:** pomocná definice

Třída: minimální náhrada `ExportGenerateBody` s potvrzením, verzí klienta a prázdným `exclude_sources`. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 1, 2, 3, 5, 6).

<a id="symbol-dbb6870135f0d846"></a>
#### `_Telo.__init__` (metoda třídy)

**ID:** `SYMBOL-dbb6870135f0d846` · **Umístění:** `50–53` · **Role:** pomocná definice · **Vlastník:** [`_Telo`](#symbol-c9d9975f1f353dbc)

Konstruktor: uloží potvrzení, verzi (výchozí `None`) a prázdný seznam vyloučených zdrojů.

<a id="symbol-9a470be9a39815c4"></a>
#### `_kdo`

**ID:** `SYMBOL-9a470be9a39815c4` · **Umístění:** `56–59` · **Role:** pomocná definice

Importuje a vrátí [`_kdo_potvrdil`](../backend/report-export-tokeny-csv.md#symbol-e30976610966021d) z `routers.export_report`. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6).

## Modul 10: `test_lhuta_se_neda_zamlcet_2026_09_19.py`

**Zdroj:** `backend/tests/test_lhuta_se_neda_zamlcet_2026_09_19.py`

Serverový modul z 19. 9. 2026 hlídá lhůtu na potvrzení nového znění souhlasu: při vypnutém přepínači `reconsent_zastavit_po_lhute` je blok lhůty prázdný a na databázi se nesáhne, odpočet [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798) nejde pod nulu a počítá od nejvyšší aktivní verze, odpočet a zastavení [`_zastavene_bez_kontroly_prepinace`](../backend/souhlasy-lhuta.md#symbol-380855d52c4fddcd) počítají dny stejným výrazem, odpočet se týká jen zastavitelných účelů a odpověď API nese blok `lhuta` s výchozím tichem. Nastavení mění `monkeypatch` na objektu `config.settings`; databázi nahrazují vnořené a modulové atrapy. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, popisuje přijatá reference [testy backendu: conftest](backend-conftest-telemetrie-audity-auc-a-report-b20.md). Deset asynchronních případů má značku `pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-2f5e8f0a42ab5b51"></a>
#### 1. Při vypnuté variantě je přehled prázdný a databáze se nedotkne

**ID:** `SYMBOL-2f5e8f0a42ab5b51` · **Funkce:** `45–75` · **Dekorátor:** ř. 44 · **Původní název:** `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny`

**Příprava:** Přepínač vypnut; atrapa [`test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._FalesnaDb`](#symbol-3ec07ec0457577f0) vyhodí při dotazu výjimku [`test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._SahloSeNaDatabazi`](#symbol-208f28fdfd406b13) odvozenou z `BaseException`; [`lhuta_prehled`](../backend/souhlasy-lhuta.md#symbol-67d2e390a61baf3b).

**Požadovaný assert contract:** `zapnuto` je `False`, `lhuta_dnu` `None`, `zastavitelne` prázdná n-tice a `zbyva_dnu` `None`.

**Meze:** Podle docstringu by dotaz na databázi případ shodil, protože výjimku z `BaseException` nezachytí `except Exception` produkčního kódu. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-bca6baf4090ee494"></a>
#### 2. Bez stanovené lhůty je přehled vypnutý

**ID:** `SYMBOL-bca6baf4090ee494` · **Funkce:** `79–91` · **Dekorátor:** ř. 78 · **Původní název:** `test_bez_stanovene_lhuty_taky_mlcime`

**Příprava:** Přepínač zapnut, lhůta `None`; atrapa [`test_bez_stanovene_lhuty_taky_mlcime._Db`](#symbol-818d59f7f5b39cc0) vyhazuje `AssertionError`.

**Požadovaný assert contract:** `zapnuto` je `False`.

**Meze:** Atrapa vyhazuje `AssertionError` (odvozenou z `Exception`), takže to, že se dotaz neprovedl, případ sám nedokládá. Ostatní pole přehledu se nekontrolují. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-fcd79b648058982f"></a>
#### 3. Rozbitý dotaz nevyrobí hrozbu

**ID:** `SYMBOL-fcd79b648058982f` · **Funkce:** `95–109` · **Dekorátor:** ř. 94 · **Původní název:** `test_rozbity_dotaz_neznamena_hrozbu`

**Příprava:** Přepínač zapnut, lhůta 10; atrapa [`test_rozbity_dotaz_neznamena_hrozbu._Db`](#symbol-c7e529dfbaedb27d) vyhazuje `RuntimeError`.

**Požadovaný assert contract:** `zapnuto` je `False`.

**Meze:** Ostatní pole se nekontrolují. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-8d49409b22ef3a2f"></a>
#### 4. Odpočet nejde pod nulu

**ID:** `SYMBOL-8d49409b22ef3a2f` · **Funkce:** `148–169` · **Dekorátor:** ř. 136–147 · **Původní název:** `test_odpocet_nikdy_nejde_pod_nulu`

**Příprava:** Parametrizace `(uplynulo, ocekavano)`: (0, 10), (5, 5), (9, 1), (10, 0), (11, 0) a (300, 0), tedy 6 instancí; verze 4 vznikla před `uplynulo` dny a hodinou, souhlas `granted` na verzi 3. Atrapa [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd) vrátí aktivní verze a souhlasy; lhůta 10 dní; volá se [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Výsledek je `{"model_training": ocekavano}`.

**Meze:** Docstring popisuje, že dřívější verze testu měřila kopii vzorce; nyní volá skutečnou funkci. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-e27f68db06a8d6ed"></a>
#### 5. Potvrzený souhlas se neodpočítává

**ID:** `SYMBOL-e27f68db06a8d6ed` · **Funkce:** `173–183` · **Dekorátor:** ř. 172 · **Původní název:** `test_potvrzeny_souhlas_se_neodpocitava`

**Příprava:** Verze 4 před 5 dny, souhlas `granted` na verzi 4. Atrapa [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd) vrátí aktivní verze a souhlasy; lhůta 10 dní; volá se [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Výsledek je prázdný slovník.

**Meze:** Jen jeden účel. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-cfd1c617fd42f8ea"></a>
#### 6. Odvolaný souhlas se neodpočítává

**ID:** `SYMBOL-cfd1c617fd42f8ea` · **Funkce:** `187–197` · **Dekorátor:** ř. 186 · **Původní název:** `test_odvolany_souhlas_se_neodpocitava`

**Příprava:** Souhlas `revoked` na verzi 3. Atrapa [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd) vrátí aktivní verze a souhlasy; lhůta 10 dní; volá se [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Výsledek je prázdný slovník.

**Meze:** Jen jeden účel. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-994c9e1418d8e009"></a>
#### 7. Bez souhlasu se neodpočítává

**ID:** `SYMBOL-994c9e1418d8e009` · **Funkce:** `201–211` · **Dekorátor:** ř. 200 · **Původní název:** `test_kdo_souhlas_nikdy_nedal_se_neodpocitava`

**Příprava:** Bez souhlasů. Atrapa [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd) vrátí aktivní verze a souhlasy; lhůta 10 dní; volá se [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Výsledek je prázdný slovník.

**Meze:** Jen jeden účel. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-d08e02b85146ef11"></a>
#### 8. Lhůta běží od nejvyšší aktivní verze

**ID:** `SYMBOL-d08e02b85146ef11` · **Funkce:** `215–234` · **Dekorátor:** ř. 214 · **Původní název:** `test_bere_se_NEJVYSSI_aktivni_verze`

**Příprava:** Verze 3 před 300 dny a verze 4 před 2 dny, souhlas `granted` na verzi 3. Atrapa [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd) vrátí aktivní verze a souhlasy; lhůta 10 dní; volá se [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Výsledek je `{"model_training": 8}`.

**Meze:** Jen dvě verze. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-e300a56a45af97db"></a>
#### 9. Odpočet a zastavení počítají dny stejným výrazem

**ID:** `SYMBOL-e300a56a45af97db` · **Funkce:** `237–264` · **Původní název:** `test_odpocet_a_zastaveni_meri_STEJNYM_prahem`

**Příprava:** Čte zdroj [`_zastavene_bez_kontroly_prepinace`](../backend/souhlasy-lhuta.md#symbol-380855d52c4fddcd) a [`_zbyva_dnu`](../backend/souhlasy-lhuta.md#symbol-7c9c218ee252e798).

**Požadovaný assert contract:** Oba zdroje obsahují `int((ted - vznikla_utc).total_seconds() // 86400)` a zdroj zastavení obsahuje `dnu <= lhuta`.

**Meze:** Docstring uvádí i kontrolu stejného operátoru; operátor se kontroluje jen ve zdroji zastavení. Textová kontrola, ne běh. Vazba: bez CALC karty (případ kontroluje text zdroje, ne výpočet).

<a id="symbol-e1bf6db54545e210"></a>
#### 10. Odpočet se týká jen zastavitelných účelů

**ID:** `SYMBOL-e1bf6db54545e210` · **Funkce:** `272–291` · **Původní název:** `test_odpocet_se_tyka_JEN_zastavitelnych_ucelu`

**Příprava:** Čte zdroj `_zbyva_dnu` a seznamy `reconsent_policy`.

**Požadovaný assert contract:** Zdroj obsahuje `reconsent_policy.ZASTAVITELNE_PO_LHUTE` a žádný účel z `NIKDY_NEZASTAVOVAT` není v `ZASTAVITELNE_PO_LHUTE`.

**Meze:** Obsah seznamů se zde nečetl. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-6cb1ef6ecafecca1"></a>
#### 11. Odpověď API nese blok lhůty s výchozím tichem

**ID:** `SYMBOL-6cb1ef6ecafecca1` · **Funkce:** `299–312` · **Původní název:** `test_odpoved_nese_blok_lhuta_s_vychozim_tichem`

**Příprava:** `LhutaInfo()` a `ConsentStatusResponse(consents=[])` z `routers.consents`.

**Požadovaný assert contract:** Prázdný blok: `zapnuto` `False`, `lhuta_dnu` `None`, `zastavitelne` prázdný seznam a `zbyva_dnu` prázdný slovník; odpověď má `lhuta.zapnuto` `False`.

**Meze:** Jen výchozí hodnoty. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-b009dc34df4a251f"></a>
#### 12. Blok lhůty má pole s tím, co se nikdy nezastaví

**ID:** `SYMBOL-b009dc34df4a251f` · **Funkce:** `315–327` · **Původní název:** `test_lhuta_rika_i_CO_SE_NIKDY_NEZASTAVI`

**Příprava:** Pole modelu `LhutaInfo`.

**Požadovaný assert contract:** `nikdy_nezastavime` je mezi poli.

**Meze:** Obsah pole se nekontroluje. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-ace7e77813f7274e"></a>
#### 13. Zapnutá varianta vrací oba seznamy

**ID:** `SYMBOL-ace7e77813f7274e` · **Funkce:** `331–346` · **Dekorátor:** ř. 330 · **Původní název:** `test_zapnuta_varianta_vraci_oba_seznamy`

**Příprava:** Přepínač zapnut, lhůta 10; `_zbyva_dnu` nahrazený modulovou [`_fake_zbyva`](#symbol-937df62ea788944b); databáze je obecný objekt.

**Požadovaný assert contract:** `zapnuto` `True`, `lhuta_dnu` 10, `zastavitelne` a `nikdy` jako množiny odpovídají seznamům `reconsent_policy` a `zbyva_dnu` je `{"model_training": 4}`.

**Meze:** Odpočet se nepočítá, je dosazený. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-b121d2ebdb5479c0"></a>
#### 14. Nejkratší zbývající lhůta je 2 dny

**ID:** `SYMBOL-b121d2ebdb5479c0` · **Funkce:** `354–370` · **Dekorátor:** ř. 353 · **Původní název:** `test_nejmene_dnu_bere_nejkratsi_lhutu`

**Příprava:** Odpočet nahrazený vnořenou [`test_nejmene_dnu_bere_nejkratsi_lhutu._vic`](#symbol-f41a746749d39901) (8, 2 a 5 dní).

**Požadovaný assert contract:** Minimum hodnot `zbyva_dnu` z přehledu je 2.

**Meze:** Minimum počítá test sám z vráceného slovníku; zda přehled sám vybírá nejbližší lhůtu (docstring ř. 355), test neověřuje. Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-194eb778818075de"></a>
#### 15. Výpočet dnů s naivním datem

**ID:** `SYMBOL-194eb778818075de` · **Funkce:** `373–379` · **Původní název:** `test_datum_bez_tzinfo_nespadne`

**Příprava:** Naivní datum 10. 9. 2026 8:00 a „teď“ 19. 9. 2026 8:00 UTC.

**Požadovaný assert contract:** Test sám doplní UTC a vlastním výrazem spočte 9 dní.

**Meze:** Docstring (ř. 374–375) popisuje riziko, že datum z databáze bez časové zóny shodí endpoint; kód (ř. 376–379) produkční funkci ani endpoint nevolá a doplnění zóny i výpočet dnů provádí ve vlastní kopii, takže odolnost produkčního kódu nedokládá. Jde o mez testu, ne o rozpor docstringu s kódem (FIND-D3-1694). Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

<a id="symbol-c93542fc1f04ebe4"></a>
#### 16. Desátý den ještě není po lhůtě, jedenáctý ano

**ID:** `SYMBOL-c93542fc1f04ebe4` · **Funkce:** `382–392` · **Původní název:** `test_zastavene_a_odpocet_se_nepotkaji`

**Příprava:** Lhůta 10 jako místní proměnná.

**Požadovaný assert contract:** `10 > lhuta` neplatí a `11 > lhuta` platí.

**Meze:** Docstring (ř. 383–386) popisuje požadovaný stav, kdy je účel buď v odpočtu, nebo mezi zastavenými; kód (ř. 388–392) porovnává jen literály 10 a 11 s místní lhůtou 10, produkční kód nevolá a vzájemné vyloučení obou seznamů nedokládá. Jde o mez testu, ne o rozpor docstringu s kódem (FIND-D3-1695). Vazba: bez CALC karty (případ kontroluje lhůtu na potvrzení souhlasu, ne glykemický výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-lhuta-se-neda-zamlcet-2026-09-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_lhuta_se_neda_zamlcet_2026_09_19.py` · **Umístění:** `1–392` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje vznik souboru (19. 9. 2026), zásadu „řekni lhůtu, ale nehroz naprázdno“ a prázdný blok `lhuta` při vypnutém přepínači. Importuje `pytest` a `config.settings`.

<a id="symbol-208f28fdfd406b13"></a>
#### `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._SahloSeNaDatabazi` (vnořená třída)

**ID:** `SYMBOL-208f28fdfd406b13` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [případ 10.1 `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny`](#symbol-2f5e8f0a42ab5b51)

Vnořená výjimka odvozená z `BaseException` (ne z `Exception`), aby ji nezachytil fail-open kód. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 1 na ř. 62.

<a id="symbol-3ec07ec0457577f0"></a>
#### `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._FalesnaDb` (vnořená třída)

**ID:** `SYMBOL-3ec07ec0457577f0` · **Umístění:** `60–66` · **Role:** pomocná definice · **Vlastník:** [případ 10.1 `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny`](#symbol-2f5e8f0a42ab5b51)

Vnořená atrapa databáze, jejíž `execute` vyhodí `_SahloSeNaDatabazi`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 1 na ř. 68.

<a id="symbol-84b684a2b5c25330"></a>
#### `test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._FalesnaDb.execute` (metoda třídy)

**ID:** `SYMBOL-84b684a2b5c25330` · **Umístění:** `61–66` · **Role:** pomocná definice · **Vlastník:** [`test_pri_vypnute_variante_c_je_prehled_uplne_prazdny._FalesnaDb`](#symbol-3ec07ec0457577f0)

Asynchronní metoda: vyhodí `_SahloSeNaDatabazi` s vysvětlující hláškou.

<a id="symbol-818d59f7f5b39cc0"></a>
#### `test_bez_stanovene_lhuty_taky_mlcime._Db` (vnořená třída)

**ID:** `SYMBOL-818d59f7f5b39cc0` · **Umístění:** `86–88` · **Role:** pomocná definice · **Vlastník:** [případ 10.2 `test_bez_stanovene_lhuty_taky_mlcime`](#symbol-bca6baf4090ee494)

Vnořená atrapa databáze, jejíž `execute` vyhodí `AssertionError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 2 na ř. 90.

<a id="symbol-983be1586219008c"></a>
#### `test_bez_stanovene_lhuty_taky_mlcime._Db.execute` (metoda třídy)

**ID:** `SYMBOL-983be1586219008c` · **Umístění:** `87–88` · **Role:** pomocná definice · **Vlastník:** [`test_bez_stanovene_lhuty_taky_mlcime._Db`](#symbol-818d59f7f5b39cc0)

Asynchronní metoda: vyhodí `AssertionError` (označeno `pragma: no cover`).

<a id="symbol-c7e529dfbaedb27d"></a>
#### `test_rozbity_dotaz_neznamena_hrozbu._Db` (vnořená třída)

**ID:** `SYMBOL-c7e529dfbaedb27d` · **Umístění:** `102–104` · **Role:** pomocná definice · **Vlastník:** [případ 10.3 `test_rozbity_dotaz_neznamena_hrozbu`](#symbol-fcd79b648058982f)

Vnořená atrapa databáze, jejíž `execute` vyhodí `RuntimeError`. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 3 na ř. 106.

<a id="symbol-baebd135aa746408"></a>
#### `test_rozbity_dotaz_neznamena_hrozbu._Db.execute` (metoda třídy)

**ID:** `SYMBOL-baebd135aa746408` · **Umístění:** `103–104` · **Role:** pomocná definice · **Vlastník:** [`test_rozbity_dotaz_neznamena_hrozbu._Db`](#symbol-c7e529dfbaedb27d)

Asynchronní metoda: vyhodí `RuntimeError` „DB mimo“.

<a id="symbol-d61b79ea6f9e0685"></a>
#### `_Vysledek`

**ID:** `SYMBOL-d61b79ea6f9e0685` · **Umístění:** `117–122` · **Role:** pomocná definice

Třída: výsledek dotazu s metodou `all`. Podle výskytu jména ve zdroji ho žádný ze 16 případů modulu nevolá přímo; používá ho helper [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd).

<a id="symbol-608620446934f83c"></a>
#### `_Vysledek.__init__` (metoda třídy)

**ID:** `SYMBOL-608620446934f83c` · **Umístění:** `118–119` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-d61b79ea6f9e0685)

Konstruktor: uloží řádky.

<a id="symbol-d5b59ecb767b749c"></a>
#### `_Vysledek.all` (metoda třídy)

**ID:** `SYMBOL-d5b59ecb767b749c` · **Umístění:** `121–122` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-d61b79ea6f9e0685)

Vrátí řádky.

<a id="symbol-9127bf8ef73a65dd"></a>
#### `_DbSOdpovedmi`

**ID:** `SYMBOL-9127bf8ef73a65dd` · **Umístění:** `125–133` · **Role:** pomocná definice

Třída: atrapa databáze, která na první dotaz vrátí aktivní verze a na druhý souhlasy uživatele. Podle výskytu jména ve zdroji ho používá 5 ze 16 případů modulu (č. 4, 5, 6, 7, 8).

<a id="symbol-c97cf5488c2f724c"></a>
#### `_DbSOdpovedmi.__init__` (metoda třídy)

**ID:** `SYMBOL-c97cf5488c2f724c` · **Umístění:** `129–130` · **Role:** pomocná definice · **Vlastník:** [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd)

Konstruktor: fronta dvou odpovědí (verze, souhlasy).

<a id="symbol-3e132adc694e5344"></a>
#### `_DbSOdpovedmi.execute` (metoda třídy)

**ID:** `SYMBOL-3e132adc694e5344` · **Umístění:** `132–133` · **Role:** pomocná definice · **Vlastník:** [`_DbSOdpovedmi`](#symbol-9127bf8ef73a65dd)

Asynchronní metoda: vyjme první odpověď z fronty a vrátí ji jako [`_Vysledek`](#symbol-d61b79ea6f9e0685).

<a id="symbol-937df62ea788944b"></a>
#### `_fake_zbyva`

**ID:** `SYMBOL-937df62ea788944b` · **Umístění:** `349–350` · **Role:** pomocná definice

Modulová korutina: vrátí `{"model_training": 4}`. Podle výskytu jména ve zdroji ho používá 1 ze 16 případů modulu (č. 13).

<a id="symbol-f41a746749d39901"></a>
#### `test_nejmene_dnu_bere_nejkratsi_lhutu._vic` (vnořená funkce)

**ID:** `SYMBOL-f41a746749d39901` · **Umístění:** `365–366` · **Role:** pomocná definice · **Vlastník:** [případ 10.14 `test_nejmene_dnu_bere_nejkratsi_lhutu`](#symbol-b121d2ebdb5479c0)

Vnořená korutina: vrátí tři účely s 8, 2 a 5 dny. Podle výskytu jména ve zdroji se používá jen v rámci vlastníka: obalující případ 14 na ř. 368.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy (atrapy databáze a klientů, náhrady služeb v `monkeypatch`, vnořené korutiny) nejsou samostatné test cases. Podle `ROOT-UPRESNENI-VNORENE-FUNKCE.json` mají roli pomocné definice s lexikálním vlastníkem; metody tříd patří své třídě. Deset lambd ze zmrazeného inventáře je vedeno jako vnořené callbacky: osm v pomocných definicích modulu 6 a dvě v případech modulu 8. Každá identita má výše vlastní kotvu, vlastní popis a odkaz na vlastníka; vlastníkem je přímý lexikální rodič, který je zároveň nejbližší obalující identitou.

## Rozsah důkazu

Assert contract případu může být užší než jeho název nebo docstring. Názvy a komentáře jako „NIKDY“, „VŠECHNA těla“, „jen tam, kde to něco znamená“ nebo „nespadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Řada případů čte jen text zdroje (`inspect.getsource`, `ast`, čtení souboru migrace nebo widgetu) a hledá v něm řetězec; dokládá tím přítomnost textu, ne chování. Případy s atrapou databáze dokládají jen to, co atrapa vrací; skutečné SQL se u nich jen kompiluje nebo vůbec neprovádí. Případy modulů 4, 6, 7 a 8 s fixture z `conftest.py` by šly přes skutečnou PostgreSQL. Tvrzení o produkčním chování mimo assert contract se zde nově nečetla a vedou na přijaté reference.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 392 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, hodinky, telefon ani zařízení. Soubor `backend/tests/conftest.py` se znovu nečetl; fixture vedou na přijatou referenci. Produkční moduly (`routers/garmin_ciq.py`, `services/garmin_pair_service.py`, `services/device_token_service.py`, `services/patient_ops_service.py`, `utils/health_connect_dedup.py`, `routers/health_connect.py`, `services/oura_sync_service.py`, `services/garmin_service.py`, `services/bolus_calculator_service.py`, `services/food_lookup_service.py`, `routers/export_report.py`, `services/reconsent_stav.py` a další), migrace, datové skripty, `admin-dashboard/app/policy.py`, zdroj widgetu `GlucoBiteCursors.mc` a testový modul `test_bolus_golden.py` se zde nově nečetly; odkazy vedou na jejich přijaté reference. Záznamy a zadání zmíněné v docstringech (`docs/audit-realizace-2026-09-25/`, `docs/tester1/zaznamy/`, KOLO-4, PRUBEH) se neotevíraly. Pro skutečné provedení by byl potřeba samostatný běh s vlastní evidencí; tato reference ho nenahrazuje.
