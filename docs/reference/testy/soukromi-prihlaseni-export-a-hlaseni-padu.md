# Testy soukromí: přihlášení, export dat a hlášení pádu

**Vlastník oblasti:** vývoj / testy přihlášení do API a dohledu, tokenů zařízení, exportu dat, vynechání zdrojů v reportu, hlášení pádu a vstupů reportu B24.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_b24_report_vstupy_2026_10_03.py` a `test_export_report_unused_sources_2026_09_09.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `admin-dashboard/tests/test_auth_security.py` | `0d8be45d6597b875c8ee061ed423de49ee73c0b627689c79a34f61672fea56fc` | 175 |
| `backend/tests/test_auth.py` | `5f2020652cadb31bab996e4f4787dd25ef99a43eed36065473b5f8159af64595` | 120 |
| `backend/tests/test_b24_report_vstupy_2026_10_03.py` | `b14d4baca0c4a92299ea922ed1c261bbc6f1fade8e8a48c0de1d9ab00bb01f64` | 505 |
| `backend/tests/test_batch_isolation_2026_09_08.py` | `47bbbf56d158c69f69509de4abb8bc6c6888aea0af19861fab0e93b67b2bb71c` | 173 |
| `backend/tests/test_crash_report_smtp_2026_09_21.py` | `2fb8734d94db23c88174068da40ec122c36e740f6cf2429c757ea0d4e0c74076` | 229 |
| `backend/tests/test_export.py` | `15ba865d694fa2413188b07b34c3e2a0f22d5fbed334fc880118081f29f45c4b` | 190 |
| `backend/tests/test_export_json_streaming_2026_09_21.py` | `3f3171ad0c17cb00034a7fca983bf2e22dacc1417d9dbc62a87b20747e5daeeb` | 187 |
| `backend/tests/test_export_report_unused_sources_2026_09_09.py` | `10dee2fc750e07571ed5fe00d64656aeee8a9c594ea29aebe3319cf49fecf09b` | 551 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Autentizace](../backend/autentizace.md) · [Hlavní web dohledu](../dohled/hlavni-web.md) · [Vlastní data a export](../backend/vlastni-data.md) · [Hlášení pádu](../backend/hlaseni-padu.md) · [Registr wearables](../backend/registr-wearables.md) · [Vynechání zdrojů v reportu](../backend/report-vynechani-sestaveni.md) · [Přenos Garmin CIQ](../backend/garmin-ciq-prenos.md)

Osm testových modulů hlídá přístup k účtu a k datům a to, co z nich odchází ven: přihlášení do API a do webu dohledu, odvolané tokeny zařízení, export dat uživatele a událostí jídel, vynechání zdroje na přání pacienta v reportu pro lékaře a hlášení pádu e-mailem. K tomu modul B24 o vstupech reportu, který dávka zařadila do této domény. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

Žádný z testů nedokládá ochranu soukromí obecně. Každý ověřuje jen konkrétní aserce uvedené u případu, většinou na jednom vstupu a jedné cestě. Kde název nebo komentář slibuje víc, uvádějí to meze. Izolaci dat mezi uživateli žádný z případů výslovně neověřuje.

V souborech je 167 evidovaných identit: 94 terminálních test cases, 48 vlastních pomocných definic, 8 registračních kořenů (každý modul jako celek) a 17 vnořených funkcí. Každá identita má níže vlastní kotvu a vlastní popis. Jedna zmrazená identita na revizi `472c9978d` neexistuje a jeden nový test je mimo zmrazený inventář; oba jsou popsané u modulu 5 a do počtu identit se nezapočítávají.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin a IOB v jednotkách U, ISF v mmol/l na 1 U, čas v minutách, hodinách nebo dnech podle testu, kvalita a kompletnost v %. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — vstup CGM a výběr hodnot, ze kterých report počítá (modul 3).
- [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md) a [CALC-CGM-EPISODES](../../medicina/epizody.md) — vyhodnocení korekcí a epizoda „do hypa“ (modul 3).
- [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md), [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md) a [CALC-REPORT-DAILY-MEAL-AUC](../../technika/report-isf-auc.md) — ISF v reportu, souvislosti u hyp a denní AUC jídel (modul 3).
- [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md) — průzkumný ukazatel inzulinu ve dnech s nižším Wellness skóre (modul 3).
- [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md), [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md) a [CALC-REPORT-COMPLETENESS](../../technika/report-souhrnne-ukazatele.md) — dostupnost zdrojů, kvalita dat wearables a kompletnost v reportu s vynechaným zdrojem (modul 8).

Případy bez glykemických hodnot (přihlášení, tokeny, hlavičky, export, pošta, texty) vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_auth_security.py`

**Zdroj:** `admin-dashboard/tests/test_auth_security.py`

Modul dohledu (správcovského webu) hlídá přihlášení a odhlášení: přesměrování anonymního návštěvníka, kontrolu hlavičky `Origin` a login CSRF tokenu, obecnou hlášku při neúspěchu, zpevněnou CSRF cookie, to, že se vybrané citlivé hodnoty nevykreslí, CSRF u odhlášení, bezpečnostní hlavičky a stav `/ready`. Přijaté reference dotčených rout jsou [`create_app.login_page`](../dohled/hlavni-web.md#symbol-a81aaaecac1b1f0d), [`create_app.login`](../dohled/hlavni-web.md#symbol-38968020a36f8234), [`create_app.logout`](../dohled/hlavni-web.md#symbol-5c942da0fa4f652b) a [`create_app.ready`](../dohled/hlavni-web.md#symbol-65235649babde44d). Případy volají aplikaci přes fixture `client` a `admin_client` z `admin-dashboard/tests/conftest.py`; ta patří mimo tuto dávku a v tomto balíku se nečetla. Podle jména jde o klienta bez přihlášení a o klienta s přihlášeným správcem; co přesně připravují (např. syntetické hodnoty relace), se zde nedokládá. Testovací e-maily, hesla a hodnoty tokenů v modulu jsou syntetické; hodnoty testovacích e-mailů, hesel a tokenů se na této stránce neopisují.

### Dohledatelné test cases

<a id="symbol-6bd85baca96d639f"></a>
#### 1. Anonymní návštěvník je přesměrován na přihlášení

**ID:** `SYMBOL-6bd85baca96d639f` · **Funkce:** `21–24` · **Původní název:** `test_anonymous_dashboard_redirects_to_login`

**Příprava:** Fixture `client`; `GET /` bez sledování přesměrování.

**Požadovaný assert contract:** Stav `303` a hlavička `location == "/login"`.

**Meze:** Ověřuje jen kořenovou stránku `/`, ne další stránky dohledu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ac13dd96e3f12cc0"></a>
#### 2. Přihlášení z cizího Origin je odmítnuto

**ID:** `SYMBOL-ac13dd96e3f12cc0` · **Funkce:** `27–33` · **Původní název:** `test_login_rejects_untrusted_origin`

**Příprava:** `POST /login` s daty z [`login_data`](#symbol-b010ca06b9455e44) (testovací e-mail a heslo správce, platný login CSRF token ze stránky) a hlavičkou `Origin: https://untrusted.invalid`.

**Požadovaný assert contract:** Stav `403`.

**Meze:** Tělo odpovědi ani to, zda nevznikla relace, se nekontroluje. Platnost přihlašovacích údajů se v tomto případě nerozlišuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-45ea0662d51ddb68"></a>
#### 3. Neúspěšné přihlášení vrací obecnou hlášku

**ID:** `SYMBOL-45ea0662d51ddb68` · **Funkce:** `36–43` · **Původní název:** `test_failed_login_is_generic`

**Příprava:** `POST /login` s výchozími (neplatnými) testovacími údaji z `login_data` a `Origin: https://testserver`.

**Požadovaný assert contract:** Stav `200` a text odpovědi obsahuje „Přihlášení se nezdařilo“.

**Meze:** Slovo „generic“ v názvu test dokládá jen přítomností jedné hlášky. Neporovnává odpověď pro neexistující účet a pro špatné heslo, takže nedokládá odolnost proti zjišťování účtů. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7ed67d03693f950e"></a>
#### 4. Přihlášení bez hlavičky Origin se nezablokuje

**ID:** `SYMBOL-7ed67d03693f950e` · **Funkce:** `46–54` · **Původní název:** `test_login_without_origin_is_allowed`

**Příprava:** `POST /login` s výchozími testovacími údaji a platným login CSRF tokenem, bez hlavičky `Origin`.

**Požadovaný assert contract:** Stav `200` a hláška „Přihlášení se nezdařilo“, tedy požadavek prošel kontrolou CSRF a skončil běžným neúspěchem přihlášení.

**Meze:** Komentář uvádí, že request chrání platný login CSRF token a kontrola Host; kontrolu Host tento případ neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-968f27e9b3ac65a7"></a>
#### 5. Přihlášení s Origin null se nezablokuje

**ID:** `SYMBOL-968f27e9b3ac65a7` · **Funkce:** `57–66` · **Původní název:** `test_login_with_null_origin_is_allowed`

**Příprava:** `POST /login` s výchozími testovacími údaji, platným login CSRF tokenem a `Origin: null` (podle komentáře Firefox u same-origin formuláře s `Referrer-Policy: no-referrer`).

**Požadovaný assert contract:** Stav `200` a hláška „Přihlášení se nezdařilo“.

**Meze:** Věta komentáře „cizí Origin je nadále odmítnut“ se dokládá v případě 2, ne zde. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-bd19336eb58cc68d"></a>
#### 6. Bez login CSRF tokenu je přihlášení odmítnuto i s Origin null

**ID:** `SYMBOL-bd19336eb58cc68d` · **Funkce:** `69–77` · **Původní název:** `test_login_rejects_missing_csrf_token_even_with_null_origin`

**Příprava:** `GET /login` (podle jména připraví CSRF cookie), pak `POST /login` jen s testovacím e-mailem a heslem bez pole `login_csrf_token`, `Origin: null`.

**Požadovaný assert contract:** Stav `403` a tělo přesně `csrf_invalid`.

**Meze:** Případ s chybějícím tokenem a cizím Origin se zvlášť netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-25448acecdd17f01"></a>
#### 7. Nesouhlasný login CSRF token je odmítnut

**ID:** `SYMBOL-25448acecdd17f01` · **Funkce:** `80–92` · **Původní název:** `test_login_rejects_mismatched_csrf_token`

**Příprava:** `GET /login`, pak `POST /login` s testovacími údaji a s polem `login_csrf_token` nastaveným na pevnou chybnou testovací hodnotu, `Origin: https://testserver`.

**Požadovaný assert contract:** Stav `403` a tělo přesně `csrf_invalid`.

**Meze:** Jak router token s cookie porovnává, se zde nečetlo ([`create_app.login`](../dohled/hlavni-web.md#symbol-38968020a36f8234)). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c82cd201b293cfc2"></a>
#### 8. Login CSRF cookie má zpevněné atributy

**ID:** `SYMBOL-c82cd201b293cfc2` · **Funkce:** `95–102` · **Původní název:** `test_login_csrf_cookie_is_hardened`

**Příprava:** `GET /login` a hlavička `set-cookie` převedená na malá písmena.

**Požadovaný assert contract:** Hlavička obsahuje `glucobite_login_csrf=`, `secure`, `httponly`, `samesite=strict` a `path=/login`.

**Meze:** Kontrola hledá podřetězce v celé hlavičce `set-cookie`; nerozlišuje, ke které cookie atribut patří, a nekontroluje dobu platnosti. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-215adeb1b79e14d1"></a>
#### 9. Cookie ani stránky nenesou tři vybrané citlivé hodnoty

**ID:** `SYMBOL-215adeb1b79e14d1` · **Funkce:** `105–116` · **Původní název:** `test_browser_cookie_is_opaque_and_sensitive_values_never_render`

**Příprava:** `POST /login` s testovacím e-mailem a heslem správce, `Origin: https://testserver`, bez sledování přesměrování.

**Požadovaný assert contract:** `set-cookie` (malými písmeny) obsahuje `secure`, `httponly` a `samesite=strict`. Spojený text cookie, těla odpovědi a stránky `GET /` neobsahuje tři pevné testovací hodnoty: dvě syntetické hodnoty relace (podle jména přístupovou a obnovovací) a testovací heslo.

**Meze:** Neprůhlednost cookie se dokládá jen nepřítomností těchto tří hodnot, ne jejím tvarem. Stav odpovědi ani úspěch přihlášení se přímo nekontroluje. Odkud se syntetické hodnoty relace berou, určuje nečtený `conftest.py`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-790c5f3ab064b8e8"></a>
#### 10. Odhlášení bez platného CSRF je odmítnuto a relace trvá

**ID:** `SYMBOL-790c5f3ab064b8e8` · **Funkce:** `119–124` · **Původní název:** `test_csrf_is_required_for_logout`

**Příprava:** Fixture `admin_client`; `POST /logout` s polem `csrf_token` nastaveným na pevnou chybnou testovací hodnotu a `Origin: https://testserver`.

**Požadovaný assert contract:** Stav `403`; následné `GET /` vrací `200`, tedy přihlášení trvá.

**Meze:** Chybějící pole `csrf_token` se zvlášť netestuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e9645b35f8c5d3b0"></a>
#### 11. Platný CSRF token odhlásí správce

**ID:** `SYMBOL-e9645b35f8c5d3b0` · **Funkce:** `127–138` · **Původní název:** `test_valid_csrf_logs_out`

**Příprava:** `admin_client`: `GET /`, z formuláře se regulárním výrazem vytáhne skrytá hodnota `csrf_token` a pošle se v `POST /logout` s `Origin: https://testserver`, bez sledování přesměrování.

**Požadovaný assert contract:** Token ve stránce existuje; odhlášení vrací `303` a následné `GET /` bez sledování přesměrování vrací `303`.

**Meze:** Cíl přesměrování ani smazání cookie se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-204537e3879615d7"></a>
#### 12. Bezpečnostní hlavičky a zákaz ukládání

**ID:** `SYMBOL-204537e3879615d7` · **Funkce:** `141–150` · **Původní název:** `test_security_headers_and_no_store`

**Příprava:** `admin_client`; `GET /`.

**Požadovaný assert contract:** `content-security-policy` se rovná konstantě `CSP` z `app.main`, neobsahuje `'unsafe-inline'` a obsahuje `script-src 'self' https://cdn.jsdelivr.net`. Tělo obsahuje `https://cdn.jsdelivr.net` a pevný integritní otisk `sha384` skriptu (hodnota se zde neopisuje). `cache-control == "no-store"`, `x-frame-options == "DENY"`, `x-content-type-options == "nosniff"`.

**Meze:** Ověřuje jen stránku `/` přihlášeného správce. Obsah konstanty `CSP` se zde nečetl ([`create_app`](../dohled/hlavni-web.md#symbol-886c7ab944b3e9b5)). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d1f471012a144d18"></a>
#### 13. Stav připravenosti a uzavření při chybějícím klientovi

**ID:** `SYMBOL-d1f471012a144d18` · **Funkce:** `153–170` · **Původní název:** `test_ready_reports_ready_and_fail_closed`

**Příprava:** `client`; `GET /ready`. Poté `monkeypatch` nahradí `app.main._build_default_client` lambdou, která vrací `None`, a nový `TestClient(create_app(), base_url="https://testserver")` znovu volá `GET /ready`.

**Požadovaný assert contract:** První odpověď `200` se `status == "ready"`, `mode == "api-adapter"` a `alerting` z množiny `armed`, `off`, `misconfigured`. Druhá odpověď `503` a JSON přesně `{"status": "not_ready", "mode": "api-adapter"}`.

**Meze:** Komentář vysvětluje kontrolu podmnožiny polí přidáním `alerting` 25. 8. 2026. Fail-closed se dokládá jen pro chybějícího klienta API ([`_build_default_client`](../dohled/hlavni-web.md#symbol-c9b162cb5349f7f4)), ne pro jiné poruchy. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-admin-dashboard-tests-test-auth-security"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:admin-dashboard/tests/test_auth_security.py` · **Umístění:** `1–175` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `re` a konstantu `CSP` z `app.main`. Nemá `pytestmark` ani docstring; případy jsou synchronní. Fixture `client` a `admin_client` pochází z nečteného `admin-dashboard/tests/conftest.py`. Řádky 173–175 jsou komentář „EOF buffer“ bez významu pro testy.

<a id="symbol-81ba42509cb05baf"></a>
#### `login_csrf_token`

**ID:** `SYMBOL-81ba42509cb05baf` · **Umístění:** `6–10` · **Role:** pomocná definice

Vstup: klient. Zavolá `GET /login`, regulárním výrazem najde skryté pole `login_csrf_token` a jeho hodnotu vrátí. Uvnitř sám asertuje, že pole existuje. Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nevolá přímo; používají ho helpery [`login_data`](#symbol-b010ca06b9455e44).

<a id="symbol-b010ca06b9455e44"></a>
#### `login_data`

**ID:** `SYMBOL-b010ca06b9455e44` · **Umístění:** `13–18` · **Role:** pomocná definice

Vstupy: klient a volitelný e-mail a heslo s výchozími syntetickými hodnotami (neopisují se). Vrátí slovník `email`, `password` a `login_csrf_token`; token získá voláním [`login_csrf_token`](#symbol-81ba42509cb05baf), tedy dalším `GET /login`. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 2, 3, 4, 5, 9).

## Modul 2: `test_auth.py`

**Zdroj:** `backend/tests/test_auth.py`

Serverový modul pokrývá přihlášení do API: `POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `POST /api/v1/auth/logout` a `POST /api/v1/auth/refresh` (přijaté reference [`login`](../backend/autentizace.md#symbol-ec13ff3dc5a35d5e), [`me`](../backend/autentizace.md#symbol-146fb5c7f887769a), [`logout`](../backend/autentizace.md#symbol-9715d08639789cc2) a [`refresh`](../backend/autentizace.md#symbol-31fe1808688b20a7); kontrakt v [API přihlášení](../../api/operace/auth.md)). Příprava závisí na fixture `client`, `auth_headers` a `test_user` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 11 z 11). Testovací e-mail a heslo uživatele jsou syntetické; hodnoty testovacích e-mailů, hesel a tokenů se na této stránce neopisují.

### Dohledatelné test cases

<a id="symbol-796f177929e8b1f2"></a>
#### 1. Úspěšné přihlášení vrací přístupový token a obnovovací cookie

**ID:** `SYMBOL-796f177929e8b1f2` · **Funkce:** `11–21` · **Původní název:** `test_login_success`

**Příprava:** Fixture `client` a `test_user`; `POST /api/v1/auth/login` s testovacím e-mailem a heslem uživatele.

**Požadovaný assert contract:** Stav `200`; JSON obsahuje klíč `access_token`, `token_type == "bearer"` a v cookies odpovědi je `refresh_token`.

**Meze:** Komentář mluví o HttpOnly cookie; test kontroluje jen přítomnost cookie, ne příznaky HttpOnly, Secure ani SameSite. Hodnota tokenu se neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-8883599ab5d0a1fc"></a>
#### 2. Špatné heslo vrací 401

**ID:** `SYMBOL-8883599ab5d0a1fc` · **Funkce:** `25–30` · **Původní název:** `test_login_wrong_password`

**Příprava:** `client`, `test_user`; přihlášení se správným testovacím e-mailem a jiným heslem.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Text chyby a omezení počtu pokusů se nekontrolují. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-1cabf1623a7b11d0"></a>
#### 3. Neznámý e-mail vrací 401

**ID:** `SYMBOL-1cabf1623a7b11d0` · **Funkce:** `34–39` · **Původní název:** `test_login_unknown_email`

**Příprava:** `client`; přihlášení s neexistujícím testovacím e-mailem a heslem.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Neporovnává odpověď s případem 2; shoda kódu `401` sama nedokládá nerozlišitelnost obou odpovědí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b51e2301b341de3b"></a>
#### 4. Neplatný tvar e-mailu vrací 422

**ID:** `SYMBOL-b51e2301b341de3b` · **Funkce:** `43–48` · **Původní název:** `test_login_invalid_email_format`

**Příprava:** `client`; přihlášení s řetězcem bez tvaru e-mailu.

**Požadovaný assert contract:** Stav `422`.

**Meze:** Obsah chyby validace se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-05b27879956116a4"></a>
#### 5. Profil přihlášeného uživatele bez hashe hesla

**ID:** `SYMBOL-05b27879956116a4` · **Funkce:** `52–58` · **Původní název:** `test_me_authenticated`

**Příprava:** `client`, `auth_headers`, `test_user`; `GET /api/v1/auth/me` s hlavičkami přihlášení.

**Požadovaný assert contract:** Stav `200`; `email` a `username` se rovnají údajům `test_user`; klíč `hashed_password` v odpovědi není.

**Meze:** Vyloučen je jen klíč `hashed_password`; ostatní pole odpovědi se nevyjmenovávají. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b12fdc2ac384b878"></a>
#### 6. Profil bez tokenu vrací 401

**ID:** `SYMBOL-b12fdc2ac384b878` · **Funkce:** `62–64` · **Původní název:** `test_me_no_token`

**Příprava:** `client`; `GET /api/v1/auth/me` bez hlavičky `Authorization`.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Jen jedna cesta API. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2e53dbbe9fa12325"></a>
#### 7. Neplatný token vrací 401

**ID:** `SYMBOL-2e53dbbe9fa12325` · **Funkce:** `68–73` · **Původní název:** `test_me_invalid_token`

**Příprava:** `client`; `GET /api/v1/auth/me` s hlavičkou `Authorization` se schématem Bearer a pevným neplatným testovacím řetězcem.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Prošlý ani odvolaný token se netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4c79f7440a5b1394"></a>
#### 8. Hlavička bez schématu Bearer vrací 401

**ID:** `SYMBOL-4c79f7440a5b1394` · **Funkce:** `77–82` · **Původní název:** `test_me_malformed_bearer`

**Příprava:** `client`; `GET /api/v1/auth/me` s hlavičkou `Authorization` s jiným schématem než Bearer.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Jen jedna podoba chybné hlavičky. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-89fb94a53c0c5bfb"></a>
#### 9. Odhlášení s platným tokenem vrací 200

**ID:** `SYMBOL-89fb94a53c0c5bfb` · **Funkce:** `86–99` · **Původní název:** `test_logout`

**Příprava:** `client`, `test_user`; přihlášení testovacími údaji (`200`), z odpovědi `access_token` a s ním `POST /api/v1/auth/logout` s hlavičkou Bearer.

**Požadovaný assert contract:** Přihlášení vrací `200`, odhlášení `200`.

**Meze:** Neověřuje, že po odhlášení token přestal platit ani že se smazala obnovovací cookie. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-bcc515f60ba0b944"></a>
#### 10. Obnovení bez cookie vrací 401

**ID:** `SYMBOL-bcc515f60ba0b944` · **Funkce:** `103–105` · **Původní název:** `test_refresh_no_cookie`

**Příprava:** `client`; `POST /api/v1/auth/refresh` bez předchozího přihlášení.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Jen chybějící cookie, ne neplatná. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7d00713cc940eed2"></a>
#### 11. Obnovení s platnou cookie vrací nový přístupový token

**ID:** `SYMBOL-7d00713cc940eed2` · **Funkce:** `109–120` · **Původní název:** `test_refresh_with_valid_cookie`

**Příprava:** `client`, `test_user`; přihlášení (`200`), pak `POST /api/v1/auth/refresh`; cookie podle komentáře nese `AsyncClient` sám.

**Požadovaný assert contract:** Obnovení vrací `200` a JSON s klíčem `access_token`.

**Meze:** Neověřuje rotaci obnovovací cookie ani to, že se nový token liší od původního. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-auth"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_auth.py` · **Umístění:** `1–120` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje testy přihlášení, odhlášení, obnovení tokenu, `/me` a okrajových případů. Importuje `pytest`, `AsyncClient` z `httpx` a model `User`. Nemá `pytestmark`; dekorátor `@pytest.mark.asyncio` má 11 z 11 případů (strojově ověřeno). Vlastní pomocné definice nemá; přípravu dodávají fixture z `conftest.py`.

## Modul 3: `test_b24_report_vstupy_2026_10_03.py`

**Zdroj:** `backend/tests/test_b24_report_vstupy_2026_10_03.py`

Serverový modul B24 (3. 10. 2026) hlídá, co vstupuje do čísel reportu pro lékaře: jeden výběr hodnot glykémie, vyhodnocení korekcí, ISF jen z `isf_service`, souvislosti u hyp místo příčin a průzkumný ukazatel inzulinu ve dnech s nižším Wellness skóre. Dávka ho zařadila do domény soukromí, ale sám ochranu soukromí ani přístup k datům neověřuje. Běží bez databáze: přepisuje fixture `setup_schema` a podle docstringu se má spouštět s `--noconftest`. Tři případy čtou produkční soubory `backend/routers/*.py` a `backend/services/*.py` jako text nebo strom `ast` (bez jejich spuštění); ostatní volají funkce routerů `export_report` a `report_html` s ručně připravenými daty. Produkční implementace se zde nečetla, odkazy vedou na přijaté reference.

### Dohledatelné test cases

<a id="symbol-ff14663428fac803"></a>
#### 1. Strážní test: dotazy na glykémii mají filtr výběru senzoru

**ID:** `SYMBOL-ff14663428fac803` · **Funkce:** `153–165` · **Původní název:** `test_report_vsechny_dotazy_na_glykemii_maji_filtr_2026_10_03`

**Příprava:** Pro osm souborů z `_HLIDANE` projde [`_dotazy_na_glykemii`](#symbol-1e527d937647d395) všechna volání `select(` s `GlucoseReading` v argumentech.

**Požadovaný assert contract:** Seznam dotazů, jejichž úsek kódu neobsahuje `CGM_SENSOR_ONLY`, není ve výjimkách `_VYJIMKY` (9 dvojic soubor a funkce) a neobsahuje značku `CGM_SENSOR_WITH_SUSPECT`, je prázdný.

**Meze:** Statická kontrola textu produkčního kódu přes `ast`; pozná jen `select` volaný holým jménem a filtr jen jako podřetězec úseku. Význam filtru neověřuje. Věta docstringu „dnes spadne“ popisuje stav před opravou. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-9c94097d6aa77d10"></a>
#### 2. Výjimky strážního testu stále odpovídají dotazům

**ID:** `SYMBOL-9c94097d6aa77d10` · **Funkce:** `168–171` · **Původní název:** `test_vyjimky_strazniho_testu_stale_existuji_2026_10_03`

**Příprava:** Množina dvojic (soubor, funkce) ze všech nalezených dotazů v `_HLIDANE`.

**Požadovaný assert contract:** `set(_VYJIMKY)` je podmnožinou nalezených dvojic.

**Meze:** Neověřuje, že výjimka je oprávněná; zdůvodnění v `_VYJIMKY` je text autora testu. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-a968f7b9da59dff6"></a>
#### 3. Výjimka glukometru je v kódu jen na jednom místě

**ID:** `SYMBOL-a968f7b9da59dff6` · **Funkce:** `174–184` · **Původní název:** `test_glukometr_vyjimka_jen_na_jednom_miste_2026_10_03`

**Příprava:** Text `backend/routers/export_report.py`, `report_html.py` a `statistics.py`; volání [`glukometr_pro_korekce_clause`](../backend/report-korekce-jidla-bloky.md#symbol-6fed01021b87f79d).

**Požadovaný assert contract:** V `export_report.py` se řetězec `glukometr_pro_korekce_clause()` vyskytuje přesně 2× a `def glukometr_pro_korekce_clause()` 1×; žádný ze tří souborů neobsahuje `GlucoseReading.source == "manual"`; text SQL podmínky obsahuje `source` a `is_deleted`.

**Meze:** Počty výskytů jsou textové; komentář je vykládá jako definici a jediné volání. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md).

<a id="symbol-23e5903d26be4e74"></a>
#### 4. Akceptační model: v každém úseku jen jeden senzor

**ID:** `SYMBOL-23e5903d26be4e74` · **Funkce:** `207–225` · **Původní název:** `test_akceptacni_model_jeden_senzor_na_usek_2026_10_03`

**Příprava:** Řady z [`_akceptacni_rady`](#symbol-d3c0f4d6024ff831) (31 dní, hodnota 6,0 mmol/l), [`_resolve_cgm_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-4f8a98b9b1501a73) s pásmem Praha a 31 dny a [`_cgm_rows_for_sources`](../backend/report-cgm-vyber-a-pokryti.md#symbol-3d2cd3adfac8580d).

**Požadovaný assert contract:** Vybrané řady obsahují zdroje `librelinkup`, `dexcom_share` a `senzor_x`; po seřazení podle času jsou přesně 2 přepnutí zdroje. Ve dnech souběhu 18–20 je vybraných řádků méně než 2 × 1440 + 1 a nejvýš 2 zdroje. Součet vah `er.gs.vahy_casem` leží mezi 30,5 × 1440 a 31,1 × 1440 (podle srovnání s 1440 za den v minutách).

**Meze:** Podmínka souběhu vylučuje jen součet obou senzorů (samotný Libre dává za 2 dny 2 880 řádků). Hodnota glykémie je konstantní, takže kvalitu výběru podle hodnot test nepokrývá. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-9d1ec1d4bb3a2abe"></a>
#### 5. Korekce s hlavním senzorem Dexcom je úspěšná

**ID:** `SYMBOL-9d1ec1d4bb3a2abe` · **Funkce:** `232–239` · **Původní název:** `test_korekce_dexcom_6_5_libre_3_7_je_uspesna_2026_10_03`

**Příprava:** Korekce 15. 9. 2026 ve 22:00 UTC; řada od 22:30 po 5 min: 12× 8,0 a 7× 6,5 mmol/l. Volání [`vyhodnot_korekce_b241`](../backend/report-korekce-jidla-bloky.md#symbol-15112efb1f0edab3) s časem korekce, prázdnými jídly, touto řadou a prázdným glukometrem.

**Požadovaný assert contract:** Výsledek je přesně `{"vyhodnocene": 1, "uspesne": 1, "vyrazene_jidlo": 0, "do_hypa": 0}`.

**Meze:** Řada Libre 3,7 z docstringu se do volání nepředává; případ ověřuje jen vyhodnocení nad již vybranou řadou Dexcom, ne výběr senzoru. Dávka 2 U z docstringu se nepředává. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md).

<a id="symbol-f8706dfdb42bbda6"></a>
#### 6. „Do hypa“ jen při epizodě, ne při jednom čtení

**ID:** `SYMBOL-f8706dfdb42bbda6` · **Funkce:** `242–250` · **Původní název:** `test_korekce_do_hypa_jen_epizoda_ne_jedno_cteni_2026_10_03`

**Příprava:** Korekce v 10:00; řady od 10:30 po 5 min. První: 10× 7,0, 1× 3,7 a 15× 6,0 mmol/l. Druhá: 10× 7,0, 5× 3,5 a 15× 6,0 mmol/l.

**Požadovaný assert contract:** U první řady `do_hypa == 0` a `uspesne == 1`; u druhé `do_hypa == 1` a `uspesne == 0`.

**Meze:** Hranice délky epizody se netestuje; docstring mluví o 20 minutách pod 3,9 mmol/l. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md), [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-12195f48fad7cb3f"></a>
#### 7. Glukometr je platné měření korekce bez CGM

**ID:** `SYMBOL-12195f48fad7cb3f` · **Funkce:** `253–262` · **Původní název:** `test_korekce_glukometr_je_platne_mereni_2026_10_03`

**Příprava:** Korekce v 10:00, bez CGM, jedno měření glukometrem ve 12:30 s 6,2 mmol/l. Druhé volání přidá jídlo v 11:00.

**Požadovaný assert contract:** Bez jídla `vyhodnocene == 1` a `uspesne == 1`; s jídlem do 3 h po korekci `vyrazene_jidlo == 1` a `vyhodnocene == 0`.

**Meze:** Pravidlo „jídlo do 3 h“ je komentář testu (M179); hranice 3 h se netestuje. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md).

<a id="symbol-8fd6cfa000784d53"></a>
#### 8. Smazaná hodnota se do korekcí nedostane

**ID:** `SYMBOL-8fd6cfa000784d53` · **Funkce:** `265–272` · **Původní název:** `test_smazana_hodnota_se_do_korekci_nedostane_2026_10_03`

**Příprava:** Text SQL podmínek [`glukometr_pro_korekce_clause`](../backend/report-korekce-jidla-bloky.md#symbol-6fed01021b87f79d) a `er.CGM_SENSOR_ONLY` a text `export_report.py`.

**Požadovaný assert contract:** Podmínka glukometru obsahuje `is_deleted`, aspoň jedna podmínka `CGM_SENSOR_ONLY` obsahuje `is_deleted` a zdroj obsahuje řetězec `or_(and_(*CGM_SENSOR_ONLY), glukometr_pro_korekce_clause())`.

**Meze:** Žádná data se smazanou hodnotou se nevyhodnocují; model 2,1 mmol/l z docstringu je jen poznámka. Kontrola je textová. Vazba: [CALC-REPORT-CORRECTION-EVALUATION](../../technika/report-korekce-a-jidla.md).

<a id="symbol-fe0eb22dacbf6101"></a>
#### 9. Bez odhadu ISF report nezobrazí záložní číslo

**ID:** `SYMBOL-fe0eb22dacbf6101` · **Funkce:** `293–301` · **Původní název:** `test_isf_report_bez_zalohy_ze_snimku_2026_10_03`

**Příprava:** [`isf_z_odhadu_b243`](../backend/report-phantom-isf-auc.md#symbol-138e4eab4fb94e88)`(None)` a render přes [`_render`](#symbol-bcd476360e73545a) s výslednou časovou osou ISF.

**Požadovaný assert contract:** `est == []`, `tl["stav"] == "nepodarilo_se"`, `overall_avg is None`, `by_block == []`; HTML obsahuje „ISF se nepodařilo vypočítat“ a neobsahuje „Průměrný ISF“.

**Meze:** Docstring mluví o výjimce `isf_service`; test předává přímo `None`, výjimku nevyvolává. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-cf73be224f8ec8e4"></a>
#### 10. Spolehlivost ISF podle počtu korekcí

**ID:** `SYMBOL-cf73be224f8ec8e4` · **Funkce:** `304–314` · **Původní název:** `test_isf_spolehlivost_podle_poctu_korekci_2026_10_03`

**Příprava:** [`_odhad`](#symbol-baabf833cafcd870) s blokem `rano` (ISF 1,5, 3 korekce), `vecer` (2,0, 6 korekcí) a dnem (1,8, 9 korekcí); ISF v mmol/l na 1 U.

**Požadovaný assert contract:** `rano` má `confidence == "low"` a `samples == 3`, `vecer` má `confidence == "high"`; `stav == "ok"`, `overall_avg == 1.8`, `pocet_korekci == 9`. HTML obsahuje „málo korekcí &#8212; orientační“ i „dostatek korekcí“.

**Meze:** Hodnota `MIN_KOREKCI_BLOK` se zde nečetla; docstring uvádí použitelnost bloku od 5 korekcí. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-961508f18aff4d64"></a>
#### 11. Report nevyzývá k dávce (CZ i EN)

**ID:** `SYMBOL-961508f18aff4d64` · **Funkce:** `318–331` · **Původní název:** `test_report_bez_vyzvy_k_davce_2026_10_03`

**Příprava:** Parametrizace `locale` `cs` a `en` (dvě instance jednoho ID). Tři stavy ISF: `None`, prázdný odhad a blok `rano` (1,5, 6) s dnem (1,5, 6).

**Požadovaný assert contract:** V HTML žádného stavu ani jazyka není žádný z pěti řetězců („Podávejte korekční“, „Give correction boluses“, „bývá ISF nižší“, „vyšší rezistence“, „za 4h“). Render prázdného stavu bez odhadů obsahuje „ISF zatím nelze odhadnout“ (cs) nebo „ISF cannot be estimated yet“ (en).

**Meze:** Hlídá jen vyjmenované řetězce, ne obecně jakoukoli výzvu. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-812acc6c152a53a4"></a>
#### 12. Vysvětlení ISF odpovídá katalogu překladů

**ID:** `SYMBOL-812acc6c152a53a4` · **Funkce:** `334–338` · **Původní název:** `test_isf_text_podle_kodu_isf_service_2026_10_03`

**Příprava:** [`isf_vysvetleni_b243`](../backend/report-klinicke-popisky.md#symbol-0b9ec9ff6e3a4b01) a katalog `cs.REPORT_TEXTS`.

**Požadovaný assert contract:** Výsledek se rovná `cs.REPORT_TEXTS["report.b24.isf_vysvetleni"]` a obsahuje „za 3 h po korekci“.

**Meze:** Docstring říká, že text odpovídá konstantám `isf_service`; test je s konstantami neporovnává, kontroluje jen katalog a jeden úsek textu. Vazba: [CALC-REPORT-ISF-BRIDGES](../../technika/report-isf-auc.md).

<a id="symbol-3f706366b5817bbd"></a>
#### 13. Souvislosti u hyp bez kauzálních štítků

**ID:** `SYMBOL-3f706366b5817bbd` · **Funkce:** `374–394` · **Původní název:** `test_hypo_souvislosti_bez_kauzalnich_stitku_2026_10_03`

**Příprava:** Událost 15. 9. 2026 v 03:00 UTC, noční, IOB 2 h před 0,3 U a při začátku 0,2 U. [`_add_hypo_root_cause`](../backend/report-hypo-souvislosti.md#symbol-d5acc0d821c89fff) přes `asyncio.run` s prázdnou atrapou [`_hypo_db`](#symbol-f982f8f9b138b896) a dvěma pozičními argumenty `1` a `2.0` (význam se zde nečetl).

**Požadovaný assert contract:** `root_cause == "Bazalni preucinek"`, `souvislost["iob_pri_zacatku"] == 0.2`, `souvislost["noc"] is True`. České HTML obsahuje „Noc, nízký rychlý aktivní inzulin &#8212; příčina neurčena (bazál, pohyb, alkohol&#8230;)“, „Souvislosti u hyp (ne příčiny):“ a „Souvislost (ne příčina)“ a neobsahuje sedm zakázaných řetězců (mimo jiné „Příčiny:“, „Overcorrection“, `>Bazál<`). Anglické HTML obsahuje „Night, low rapid active insulin“ a „Context of hypos (not causes):“.

**Meze:** Interní štítek `root_cause` zůstává „Bazalni preucinek“; mění se jen zobrazený text. Odpolední sport z docstringu v datech není. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-e3de3c02aa899482"></a>
#### 14. Bez ISF se pravidlo překorigování nepoužije

**ID:** `SYMBOL-e3de3c02aa899482` · **Funkce:** `397–408` · **Původní název:** `test_bez_isf_pravidlo_se_nepouzije_2026_10_03`

**Příprava:** Denní událost ve 12:00, IOB 2 h před 2,5 U; atrapa s jídlem 5 h před hypem a CGM 4,5 mmol/l 2 h před. `isf_pro_udalost` je lambda vracející `None`, ve druhém volání lambda vracející 0,85.

**Požadovaný assert contract:** Bez ISF `root_cause != "Overcorrection"` a `isf_pouzit is None`. S ISF 0,85 `root_cause == "Overcorrection"` a `isf_pouzit == 0.85`.

**Meze:** Jediná dvojice hodnot; docstring skládá podmínku 2,5 × 0,85 větší než 4,5 − 3,9. Hranice pravidla se netestuje. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-d984fa99f3ca834b"></a>
#### 15. Rozhoduje IOB při začátku hypa, ne 2 h před

**ID:** `SYMBOL-d984fa99f3ca834b` · **Funkce:** `411–422` · **Původní název:** `test_iob_pri_zacatku_hypa_je_hlavni_2026_10_03`

**Příprava:** Noční událost v 03:00 s IOB 2 h před 0,2 U a při začátku 1,2 U; druhá událost s IOB při začátku `None`.

**Požadovaný assert contract:** U první `root_cause != "Bazalni preucinek"`; u druhé `root_cause == "Nezjistena"`.

**Meze:** První aserce je jen nerovnost; mez „nízkého“ IOB se netestuje. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-85585099c2f2b363"></a>
#### 16. Popis korekce před hypem z dat

**ID:** `SYMBOL-85585099c2f2b363` · **Funkce:** `425–437` · **Původní název:** `test_korekce_pred_hypem_popis_z_dat_2026_10_03`

**Příprava:** Hypo ve 12:00, IOB 2 h před 0,5 U a při začátku 0,8 U. Rychlé dávky 2,0 U 90 min před bez jídla a 1,0 U 60 min před s `meal_event_id` 77; CGM 9,5 mmol/l 90 min před.

**Požadovaný assert contract:** `korekce_2h_u == 2.0`, `davky_2h_u == 3.0`, `glykemie_pri_korekci == 9.5`. [`hypo_souvislost_detail`](../backend/report-popisky.md#symbol-f9b0229eb7f7c111) s `m241_cgm_rise=None` vrací text obsahující „korekce bez jídla v 2 h před hypem: 2 U, glykemie při korekci 9,5 mmol/L“.

**Meze:** Docstring cituje šablonu runbooku v jiném znění; platí kód (přesný řetězec v aserci). Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md).

<a id="symbol-339436d4586c7a1d"></a>
#### 17. AUC pozdní večeře patří ke dni v pásmu pacienta

**ID:** `SYMBOL-339436d4586c7a1d` · **Funkce:** `444–449` · **Původní název:** `test_ir_datum_v_zone_pacienta_2026_10_03`

**Příprava:** Večeře 16. 7. 2026 v 0:30 času Praha (15. 7. 22:30 UTC); [`denni_auc_jidel_b245`](../backend/report-phantom-isf-auc.md#symbol-8b05c04cf68a4537) s dvojicemi (120,0, večeře) a (`None`, večeře).

**Požadovaný assert contract:** Výsledek je přesně `{"2026-07-16": 120.0}`.

**Meze:** Jednotka AUC se v testu neuvádí. Dvojice s `None` se do výsledku nedostane. Vazba: [CALC-REPORT-DAILY-MEAL-AUC](../../technika/report-isf-auc.md).

<a id="symbol-839f041d60cdee46"></a>
#### 18. Průzkumný ukazatel inzulinu bez kauzálního textu

**ID:** `SYMBOL-839f041d60cdee46` · **Funkce:** `460–474` · **Původní název:** `test_ir_text_bez_kauzality_2026_10_03`

**Příprava:** [`_render`](#symbol-bcd476360e73545a) s `ir_modifier_data` z [`_ir`](#symbol-28e8819c2ba8d1d9) (18 %, 9 dobrých a 6 horších dnů), česky a anglicky.

**Požadovaný assert contract:** České HTML obsahuje nadpis „Inzulin ve dnech s nižším Wellness skóre“, větu o denní dávce na jednotku AUC jídel o 18 % vyšší ve dnech s Wellness pod 60 (dny 6 × 9), štítek `<b>Souvislost, ne příčina:</b>`, „průzkumné &#8212; souvislost, ne příčina“ a „interní ukazatel GlucoBite“; neobsahuje „potreboval“, „Insulin Resistance Modifier“ ani „Možná příčina“. Anglické obsahuje „Insulin on lower-Wellness days“ a „18 % higher than on days“.

**Meze:** Ověřuje jen text; výpočet ukazatele se nespouští, číslo 18 je vstup. Vazba: [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-d1267fb5ea099178"></a>
#### 19. Méně než 5 dnů ve skupině: jen „málo dat“

**ID:** `SYMBOL-d1267fb5ea099178` · **Funkce:** `477–482` · **Původní název:** `test_ir_malo_dat_pod_5_dni_2026_10_03`

**Příprava:** `_ir` se 4 horšími dny (`bad_days_used` i `bad_days_count`).

**Požadovaný assert contract:** HTML neobsahuje „18 %“, obsahuje „Málo dat &#8212; potřeba aspoň 5 dní v každé skupině“ a `er.IR_MIN_DNI_B245 == 5`.

**Meze:** Hranice 5 dnů se testuje jen hodnotou 4. Vazba: [CALC-REPORT-IR-EXPLORATORY](../../technika/report-zaznamy-a-porovnani-inzulinu.md).

<a id="symbol-dbfe28966f86fabe"></a>
#### 20. Anglický report bez českých textů B24

**ID:** `SYMBOL-dbfe28966f86fabe` · **Funkce:** `489–505` · **Původní název:** `test_en_nove_texty_b24_bez_cestiny_2026_10_03`

**Příprava:** Odhad ISF (`rano` 1,5 a 6 korekcí), jedna událost hypa pro každý klíč `rh.HYPO_SOUVISLOST_KRATCE` (IOB 0,4 a 0,6 U, korekce 2,0 U, glykémie 9,5 mmol/l, jídlo 3 h před) a ukazatel `_ir()`; render `locale="en"`.

**Požadovaný assert contract:** České texty klíčů `report.b24.isf_vysvetleni`, `report.b24.hypo_noc`, `report.b24.det_korekce` a `report.b24.ir_auc` v anglickém HTML nejsou a žádný český text klíče `report.b24.*` delší než 12 znaků v něm není (seznam nálezů `== []`).

**Meze:** Porovnává jen přesné texty katalogu; modulové `_CZ_MARKERS` ani [`_bez_tagu`](#symbol-6aa3f55e8449f102) nepoužívá. Počet klíčů `HYPO_SOUVISLOST_KRATCE` se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b24-report-vstupy-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b24_report_vstupy_2026_10_03.py` · **Umístění:** `1–505` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na runbook B24 a vyjmenovává body B24.0, B24.1, B24.3, B24.4 a B24.5; B24.2 se podle něj nedělal. Doporučuje běh bez DB s `--noconftest`; je to projektový pokyn, ne zde provedený běh. Importuje `locales.cs`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty modulu bez vlastní identity: `UTC`, `PRAHA` (Europe/Prague), `_BACKEND` (adresář `backend`), `BASE` (15. 9. 2026 00:00 UTC), `_CZ_MARKERS` (ř. 76–79, v modulu nepoužitá), `_HLIDANE` (ř. 92–97, osm souborů), `_VYJIMKY` (ř. 101–120, devět výjimek se zdůvodněním) a `_ZNACKY_VYJIMEK` (ř. 123). Nemá `pytestmark`; případy jsou synchronní, asynchronní funkce routeru spouštějí přes `asyncio.run`.

<a id="symbol-cb97b69cbe02cd6f"></a>
#### `setup_schema`

**ID:** `SYMBOL-cb97b69cbe02cd6f` · **Umístění:** `41–43` · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 40), která jen předá řízení (`yield`). Přepisuje stejnojmennou fixture z nečteného `conftest.py`, aby modul nepotřeboval PostgreSQL. Žádný případ ji nežádá jménem.

<a id="symbol-9c793e39e7de212b"></a>
#### `_ts`

**ID:** `SYMBOL-9c793e39e7de212b` · **Umístění:** `46–47` · **Role:** pomocná definice

Vstup: minuty. Vrátí `BASE` posunuté o tyto minuty (UTC). Podle výskytu jména ve zdroji ho používá 7 z 20 případů modulu (č. 5, 6, 7, 13, 14, 15, 16); dále helpery [`_hypo_radek`](#symbol-a25b2a8c48b91f86), [`_rada`](#symbol-b44a5cb633e92e99).

<a id="symbol-b44a5cb633e92e99"></a>
#### `_rada`

**ID:** `SYMBOL-b44a5cb633e92e99` · **Umístění:** `50–52` · **Role:** pomocná definice

Vstupy: začátek v minutách, seznam hodnot glykémie (mmol/l) a krok (výchozí 5 min). Vrátí seznam objektů `SimpleNamespace` s `timestamp` podle [`_ts`](#symbol-9c793e39e7de212b) a `value`. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 20 případů modulu (č. 5, 6).

<a id="symbol-bcd476360e73545a"></a>
#### `_render`

**ID:** `SYMBOL-bcd476360e73545a` · **Umístění:** `55–73` · **Role:** pomocná definice

Vstupy: slovník `advanced`, jazyk (výchozí `cs`) a odhady ISF. Sestaví `er.ReportDataResponse` za 14 dní s časy rovnými aktuálnímu okamžiku, pevným blokem CGM (TIR 80 %, TBR1 1 %, TAR1 19 %, pod cílem 1 %, 4 000 čtení, průměr 6,5 mmol/l, senzor aktivní 95 %), inzulinem jen s odhady ISF, prázdnou kvalitou a `advanced` = cílové pásmo 3,9–10,0 mmol/l a `tir_std_pct` 80,0 doplněné o vstup. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s prázdnými snímky. Bez databáze. Podle výskytu jména ve zdroji ho používá 7 z 20 případů modulu (č. 9, 10, 11, 13, 18, 19, 20).

<a id="symbol-6aa3f55e8449f102"></a>
#### `_bez_tagu`

**ID:** `SYMBOL-6aa3f55e8449f102` · **Umístění:** `82–84` · **Role:** pomocná definice

Vstup: HTML. Odstraní bloky `script` a `style` i ostatní značky a dekóduje entity. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu ani jiná definice nevolá.

<a id="symbol-1e527d937647d395"></a>
#### `_dotazy_na_glykemii`

**ID:** `SYMBOL-1e527d937647d395` · **Umístění:** `126–150` · **Role:** pomocná definice

Generátor. Vstup: cesta relativní k `backend`. Přečte soubor jako text a rozebere ho modulem `ast` (bez importu a spuštění), sestaví mapu rodičů a pro volání `select` s `GlucoseReading` v argumentech vystoupá přes řetězená volání a atributy na vrchol výrazu. Vrací trojice: řádek, jméno obalující funkce z vnořené `funkce` a text úseku kódu. Podle výskytu jména ve zdroji ho používá 2 z 20 případů modulu (č. 1, 2).

<a id="symbol-d3c0f4d6024ff831"></a>
#### `_akceptacni_rady`

**ID:** `SYMBOL-d3c0f4d6024ff831` · **Umístění:** `187–204` · **Role:** pomocná definice

Bez vstupu. Od 1. 8. 2026 00:00 času Praha (převedeno na UTC) vytvoří přes vnořenou `pridej` řádky: `librelinkup` dny 0–20 po 1 min, `dexcom_share` dny 18–30 po 5 min a `senzor_x` den 30–31 po 15 min, vše s hodnotou 6,0 mmol/l a bez příznaku kvality. Odpovídá docstringu (18 dní Libre, 2 dny souběhu, 10 dní Dexcom, 1 den senzoru X). Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 4).

<a id="symbol-baabf833cafcd870"></a>
#### `_odhad`

**ID:** `SYMBOL-baabf833cafcd870` · **Umístění:** `279–290` · **Role:** pomocná definice

Vstupy: slovník bloků `{blok: (ISF, počet korekcí)}` a den `(ISF, počet)` (výchozí `(None, 0)`). Importuje `services.isf_service` a vrátí [`IsfOdhad`](../backend/isf.md#symbol-50c94d1ef487014b) s bloky `isv.BLOKY` (nezadané bez ISF a s 0 korekcemi), dnem, okamžikem `BASE` a oknem 90 dní; úrovně staví vnořená `u`. Hodnoty `BLOKY`, `MIN_KOREKCI_BLOK` a `MIN_KOREKCI_DEN` se zde nečetly. Podle výskytu jména ve zdroji ho používá 3 z 20 případů modulu (č. 10, 11, 20).

<a id="symbol-e20be082f9d6f65f"></a>
#### `_Res`

**ID:** `SYMBOL-e20be082f9d6f65f` · **Umístění:** `345–350` · **Role:** pomocná definice

Atrapa výsledku dotazu s jedinou metodou `fetchall`. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používají ho helpery [`_Db`](#symbol-969d7c993ac074f2).

<a id="symbol-259efad6660f42a0"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-259efad6660f42a0` · **Umístění:** `346–347` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-e20be082f9d6f65f)

Uloží předané řádky.

<a id="symbol-704dff3b3db27277"></a>
#### `_Res.fetchall`

**ID:** `SYMBOL-704dff3b3db27277` · **Umístění:** `349–350` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-e20be082f9d6f65f)

Vrátí kopii uložených řádků jako seznam.

<a id="symbol-969d7c993ac074f2"></a>
#### `_Db`

**ID:** `SYMBOL-969d7c993ac074f2` · **Umístění:** `353–358` · **Role:** pomocná definice

Atrapa asynchronní DB session, která vrací připravené výsledky v pořadí volání a obsah dotazu nečte. Podle výskytu jména ve zdroji ho žádný z 20 případů modulu nevolá přímo; používají ho helpery [`_hypo_db`](#symbol-f982f8f9b138b896).

<a id="symbol-2ce7ce5c3da90342"></a>
#### `_Db.__init__`

**ID:** `SYMBOL-2ce7ce5c3da90342` · **Umístění:** `354–355` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-969d7c993ac074f2)

Uloží kopii seznamu připravených výsledků.

<a id="symbol-35bb7f163e79be0c"></a>
#### `_Db.execute`

**ID:** `SYMBOL-35bb7f163e79be0c` · **Umístění:** `357–358` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-969d7c993ac074f2)

Asynchronní metoda s libovolnými argumenty, které ignoruje. Odebere první připravený výsledek a vrátí ho zabalený v [`_Res`](#symbol-e20be082f9d6f65f); při prázdné frontě skončí chybou `IndexError` z `pop`.

<a id="symbol-f982f8f9b138b896"></a>
#### `_hypo_db`

**ID:** `SYMBOL-f982f8f9b138b896` · **Umístění:** `361–363` · **Role:** pomocná definice

Vstupy: jídla, rychlé dávky (čas, U, `meal_event_id`), CGM 2 h před a tep, vše výchozí prázdné. Vrátí [`_Db`](#symbol-969d7c993ac074f2) se čtyřmi výsledky v pořadí jídla (jako jednoprvkové n-tice), dávky, CGM a tep. Pořadí odpovídá komentáři o pořadí dotazů funkce [`_add_hypo_root_cause`](../backend/report-hypo-souvislosti.md#symbol-d5acc0d821c89fff); produkční pořadí se zde nečetlo. Podle výskytu jména ve zdroji ho používá 4 z 20 případů modulu (č. 13, 14, 15, 16).

<a id="symbol-a25b2a8c48b91f86"></a>
#### `_hypo_radek`

**ID:** `SYMBOL-a25b2a8c48b91f86` · **Umístění:** `366–371` · **Role:** pomocná definice

Vstup: klíčová slova. Vrátí slovník události hypa: začátek 15. 9. 2026 03:00 UTC, místní čas `03:00`, datum `15.09.`, trvání 25 min, minimum 3,3 mmol/l, úroveň 1, noční, hodina 3, doba zotavení `None`; vstup přepíše výchozí klíče. Podle výskytu jména ve zdroji ho používá 2 z 20 případů modulu (č. 13, 20).

<a id="symbol-28e8819c2ba8d1d9"></a>
#### `_ir`

**ID:** `SYMBOL-28e8819c2ba8d1d9` · **Umístění:** `452–457` · **Role:** pomocná definice

Vstup: klíčová slova. Vrátí data průzkumného ukazatele: `ir_modifier` 18,0 (%), metoda `tdd_per_meal_auc`, 9 dobrých a 6 horších dnů (použitých i celkem), `min_dni` 5 a `pruzkumne` pravda; vstup přepíše výchozí klíče. Podle výskytu jména ve zdroji ho používá 3 z 20 případů modulu (č. 18, 19, 20).

## Modul 4: `test_batch_isolation_2026_09_08.py`

**Zdroj:** `backend/tests/test_batch_isolation_2026_09_08.py`

Serverový modul hlídá dvě ochrany opravené 8. 9. 2026. První je [`assert_not_revoked`](../backend/autentizace.md#symbol-c295d4fc7ef709ca): výpadek tabulky smí token zařízení pustit dál (záměrný fail-open), ale vlastní verdikt [`DeviceTokenRevoked`](../backend/autentizace.md#symbol-658202f4bc5ef000) ani `asyncio.CancelledError` se spolknout nesmí. Druhá je ukládání aktivit v `/garmin-ciq/batch` uvnitř `async with db.begin_nested()` (SAVEPOINT) kolem [`_store_activities`](../backend/garmin-ciq-prenos.md#symbol-3a1a660f30af3833). Čtyři případy volají `assert_not_revoked` s atrapami DB, dva čtou `backend/routers/garmin_ciq.py` jako strom `ast`. Žádný případ nežádá fixture jménem ani nevolá skutečnou databázi či síť; zda se při běhu uplatní automatické fixture z nečteného `backend/tests/conftest.py`, se zde neposuzuje. Asynchronní případy mají dekorátor `@pytest.mark.asyncio`.

### Dohledatelné test cases

<a id="symbol-eacfe0825622474f"></a>
#### 1. Nedostupná tabulka tokenů hodinky neodstřihne

**ID:** `SYMBOL-eacfe0825622474f` · **Funkce:** `69–71` · **Původní název:** `test_nedostupna_tabulka_hodinky_neodstrihne`

**Příprava:** [`assert_not_revoked`](../backend/autentizace.md#symbol-c295d4fc7ef709ca) s atrapou [`_RozbitaDb`](#symbol-18fbbcefa6358fcd) a nárokem s testovacím `jti`.

**Požadovaný assert contract:** Volání nevyhodí výjimku. Aserce není; test selže jen výjimkou.

**Meze:** Návratová hodnota se nekontroluje. Fail-open je podle docstringu záměr pro kód nasazený před migrací 0075. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-10629894a41a2a49"></a>
#### 2. Odvolaný token se nespolkne

**ID:** `SYMBOL-10629894a41a2a49` · **Funkce:** `75–84` · **Původní název:** `test_odvolany_token_se_NEPOLYKA`

**Příprava:** `assert_not_revoked` s atrapou [`_OdvolavaDb`](#symbol-7ed34980f728f1da), jejíž dotaz sám vyhodí `DeviceTokenRevoked`.

**Požadovaný assert contract:** Volání vyhodí [`DeviceTokenRevoked`](../backend/autentizace.md#symbol-658202f4bc5ef000) (`pytest.raises`).

**Meze:** Docstring ho označuje za nejdůležitější test souboru. Atrapa vyhazuje verdikt z dotazu, což podle docstringu dnes reálně nenastane; test hlídá budoucí rozšíření bloku `try`. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-4061dac7d71bb798"></a>
#### 3. Zrušení úlohy se propustí dál

**ID:** `SYMBOL-4061dac7d71bb798` · **Funkce:** `88–98` · **Původní název:** `test_zruseni_ulohy_neni_chyba_dotazu`

**Příprava:** `assert_not_revoked` s atrapou [`_ZrusenaDb`](#symbol-130e6e668f049f49), jejíž dotaz vyhodí `asyncio.CancelledError`.

**Požadovaný assert contract:** Volání vyhodí `asyncio.CancelledError`.

**Meze:** Vypínání serveru, o kterém docstring mluví, se neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5542c1fc0865550a"></a>
#### 4. Token bez jti projde

**ID:** `SYMBOL-5542c1fc0865550a` · **Funkce:** `102–104` · **Původní název:** `test_token_bez_jti_projde_beze_zmeny`

**Příprava:** `assert_not_revoked` s `_RozbitaDb` a prázdným nárokem `{}`.

**Požadovaný assert contract:** Volání nevyhodí výjimku.

**Meze:** „Beze změny“ se neporovnává s dřívějším chováním; atrapa je rozbitá, takže případ nedokládá, zda se pro token bez `jti` dotaz vůbec provádí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-1d00db38e56efc08"></a>
#### 5. Ukládání aktivit běží v savepointu

**ID:** `SYMBOL-1d00db38e56efc08` · **Funkce:** `111–149` · **Původní název:** `test_ukladani_aktivit_je_v_savepointu`

**Příprava:** Strom `ast` souboru `backend/routers/garmin_ciq.py` (konstanta `_ROUTER`).

**Požadovaný assert contract:** Aspoň jedno volání `_store_activities(...)` leží uvnitř bloku `async with`, jehož položka je volání atributu `begin_nested`.

**Meze:** Nekontroluje, že objekt je `db`, ani ošetření výjimky kolem bloku. Docstring vysvětluje, proč se nehledá podřetězec. Přijatá reference: [`_store_activities`](../backend/garmin-ciq-prenos.md#symbol-3a1a660f30af3833). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-5fccb8a01d65ad79"></a>
#### 6. V routeru je právě jedno volání uložení aktivit

**ID:** `SYMBOL-5fccb8a01d65ad79` · **Funkce:** `152–168` · **Původní název:** `test_v_routeru_je_prave_jedno_volani_ulozeni_aktivit`

**Příprava:** Strom `ast` téhož souboru.

**Požadovaný assert contract:** Počet volání `_store_activities` holým jménem je přesně 1.

**Meze:** Volání přes atribut nebo alias by se nezapočítalo. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-batch-isolation-2026-09-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_batch_isolation_2026_09_08.py` · **Umístění:** `1–173` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dvě „ochrany, které nechránily“ opravené 8. 9. 2026 a uvádí, že soubor nesahá na DB ani síť a že jde o „čtení zdrojáku (ast) a jeden běh s atrapou“. Platí kód: modul má čtyři asynchronní běhy `assert_not_revoked` se třemi různými atrapami a dva případy nad stromem `ast`. Importuje [`DeviceTokenRevoked`](../backend/autentizace.md#symbol-658202f4bc5ef000) a [`assert_not_revoked`](../backend/autentizace.md#symbol-c295d4fc7ef709ca). Konstanty `_REPO_ROOT` (ř. 34) a `_ROUTER` (ř. 35, `backend/routers/garmin_ciq.py`) nemají vlastní identitu. Asynchronní případy mají `@pytest.mark.asyncio`. Řádky 171–173 jsou komentář „EOF buffer“.

<a id="symbol-18fbbcefa6358fcd"></a>
#### `_RozbitaDb`

**ID:** `SYMBOL-18fbbcefa6358fcd` · **Umístění:** `42–46` · **Role:** pomocná definice

Atrapa DB nedostupné tabulky tokenů (podle docstringu kód před migrací 0075). Podle výskytu jména ve zdroji ho používá 2 z 6 případů modulu (č. 1, 4).

<a id="symbol-f41d202926d722c8"></a>
#### `_RozbitaDb.execute`

**ID:** `SYMBOL-f41d202926d722c8` · **Umístění:** `45–46` · **Role:** pomocná definice · **Vlastník:** [`_RozbitaDb`](#symbol-18fbbcefa6358fcd)

Ignoruje dotaz a vyhodí `RuntimeError` se zprávou, že relace `device_tokens` neexistuje.

<a id="symbol-7ed34980f728f1da"></a>
#### `_OdvolavaDb`

**ID:** `SYMBOL-7ed34980f728f1da` · **Umístění:** `49–58` · **Role:** pomocná definice

Atrapa DB, jejíž dotaz sám vyhodí verdikt `DeviceTokenRevoked`. Docstring uvádí, že to dnes reálně nenastane a test tím hlídá široký blok `try`. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 2).

<a id="symbol-3ab2cce4cdd49f84"></a>
#### `_OdvolavaDb.execute`

**ID:** `SYMBOL-3ab2cce4cdd49f84` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_OdvolavaDb`](#symbol-7ed34980f728f1da)

Ignoruje dotaz a vyhodí `DeviceTokenRevoked` se zprávou „odvolaný token“.

<a id="symbol-130e6e668f049f49"></a>
#### `_ZrusenaDb`

**ID:** `SYMBOL-130e6e668f049f49` · **Umístění:** `61–65` · **Role:** pomocná definice

Atrapa DB, jejíž dotaz napodobí zrušení asynchronní úlohy. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 3).

<a id="symbol-95b5ec5b084c4c8a"></a>
#### `_ZrusenaDb.execute`

**ID:** `SYMBOL-95b5ec5b084c4c8a` · **Umístění:** `62–65` · **Role:** pomocná definice · **Vlastník:** [`_ZrusenaDb`](#symbol-130e6e668f049f49)

Importuje `asyncio` a vyhodí `asyncio.CancelledError`.

## Modul 5: `test_crash_report_smtp_2026_09_21.py`

**Zdroj:** `backend/tests/test_crash_report_smtp_2026_09_21.py`

Serverový modul hlídá odesílání hlášení pádu e-mailem: router má posílat přes `aiosmtplib` s konfigurací `SMTP_*` stejně jako reset hesla, bez konfigurace nic neposlat a zalogovat to a selhání pošty nesmí shodit endpoint. Přijaté reference: [`_send_crash_email`](../backend/hlaseni-padu.md#symbol-42b9ffded7f51cf3), [`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793) a [`CrashReportRequest`](../backend/hlaseni-padu.md#symbol-47954da53de8006d). Konstanta `_ROUTER_SRC` (ř. 33) je text souboru routeru; textové kontroly na ní dělá případ 1 a nový test mimo zmrazený inventář (níže). Tři případy vypínají pojistku `bezi_testy` (podle komentáře brání odeslání pošty z testů) a zároveň nahrazují `aiosmtplib.send` atrapou, takže podle kódu testu nic po síti neodchází. Dva případy jdou přes endpoint s fixture `client` z `backend/tests/conftest.py` (odložený modul, nečetl se). Testovací adresy, jméno a heslo SMTP jsou syntetické; hodnoty testovacích e-mailů, hesel a tokenů se na této stránce neopisují. Zmrazená identita `SYMBOL-e75c2c445d62b4f0` (`test_adresat_jde_z_prostredi_s_fallbackem_na_dosavadni_adresu`, zmrazený rozsah 156–161) na revizi `472c9978d` neexistuje; zůstává nevyřešená a nemá zde kotvu. Současný test na jejím místě je popsán níže jako nový symbol mimo zmrazený inventář. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-188b1ca7dd131262"></a>
#### 1. Router už nepoužívá blokující smtplib na localhost

**ID:** `SYMBOL-188b1ca7dd131262` · **Funkce:** `69–76` · **Původní název:** `test_router_uz_nepouziva_blokujici_smtplib_na_localhost`

**Příprava:** Text routeru `_ROUTER_SRC`.

**Požadovaný assert contract:** Text neobsahuje `import smtplib` ani `SMTP("localhost"`, obsahuje `aiosmtplib.send(` a pro `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` a `SMTP_FROM` obsahuje `os.getenv("<jméno>"`.

**Meze:** Textová kontrola; neověřuje, že se proměnné opravdu použijí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a03611b56c921e48"></a>
#### 2. Výchozí SMTP hodnoty jsou stejné jako u resetu hesla

**ID:** `SYMBOL-a03611b56c921e48` · **Funkce:** `79–86` · **Původní název:** `test_smtp_vychozi_hodnoty_jsou_stejne_jako_u_resetu_hesla`

**Příprava:** Import `routers.password_reset`.

**Požadovaný assert contract:** `cr.SMTP_HOST == pr.SMTP_HOST`, `cr.SMTP_PORT == pr.SMTP_PORT`, `cr.SMTP_FROM == pr.SMTP_FROM`.

**Meze:** Porovnává hodnoty načtené při importu v aktuálním prostředí, ne pevné výchozí hodnoty; prostředí se zde nečetlo. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-aa90b3885261a805"></a>
#### 3. Bez SMTP konfigurace se nic nepošle a zaloguje se to

**ID:** `SYMBOL-aa90b3885261a805` · **Funkce:** `92–108` · **Původní název:** `test_bez_smtp_konfigurace_se_neposila_a_loguje_se`

**Příprava:** `monkeypatch`: logger je [`_Recorder`](#symbol-46853701b0ca9567), `SMTP_USER` a `SMTP_PASSWORD` prázdné, `aiosmtplib.send` nahrazuje vnořená `_forbidden_send`, která vyhodí [`_SendCalled`](#symbol-189877497bfea059). Volání [`_send_crash_email`](../backend/hlaseni-padu.md#symbol-42b9ffded7f51cf3) s [`_report`](#symbol-30e5ea384e938d99)`()`.

**Požadovaný assert contract:** Záznam událostí není prázdný, obsahuje `crash_report.smtp_not_configured` a neobsahuje `crash_report.email_sent`; odeslání by test shodilo výjimkou `_SendCalled`.

**Meze:** Pojistka `bezi_testy` se zde na rozdíl od případů 4–6 nevypíná; v jakém pořadí ji router vyhodnocuje vůči konfiguraci, se zde nečetlo ([`bezi_testy`](../backend/hlaseni-padu.md#symbol-0ff1a26216943793)). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-ce1c6364d59ad671"></a>
#### 4. S konfigurací jde zpráva přes aiosmtplib se SMTP parametry

**ID:** `SYMBOL-ce1c6364d59ad671` · **Funkce:** `114–153` · **Původní název:** `test_s_konfiguraci_jde_zprava_pres_aiosmtplib_se_smtp_parametry`

**Příprava:** `bezi_testy` nahrazuje lambda vracející `False`; logger `_Recorder`; testovací SMTP host, port 4650, jméno, heslo, odesílatel a adresát; `aiosmtplib.send` nahrazuje vnořená `_fake_send`, která uloží zprávu a pojmenované argumenty. Volání `_send_crash_email` s chybou `Boom <b>x</b>` a stack trace `trace-42`.

**Požadovaný assert contract:** Atrapa byla zavolána; `hostname`, `port`, `username` a `password` se rovnají nastaveným testovacím hodnotám a `use_tls is True`. Zpráva má `To` = adresát a `From` = odesílatel, předmět obsahuje `1.2.3` a tělo obsahuje `Boom <b>x</b>` i `trace-42`. Záznam obsahuje `crash_report.email_sent`.

**Meze:** Docstring modulu (bod 3) slibuje sanitizovaný obsah, ale tento případ požaduje, aby tělo obsahovalo značku `<b>` beze změny; platí kód. Sanitizaci dokládá jen případ 6 přes endpoint. Komentář `use_tls` zmiňuje port 465, test používá 4650. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e8a7b4cfdf29e0f7"></a>
#### 5. Endpoint vrátí 200, i když SMTP selže, a zaloguje to

**ID:** `SYMBOL-e8a7b4cfdf29e0f7` · **Funkce:** `171–196` · **Zmrazený rozsah (historie):** `167–189` · **Původní název:** `test_endpoint_vrati_200_i_kdyz_smtp_selze_a_zaloguje_to`

**Příprava:** `client`, `monkeypatch`: `bezi_testy` lambda vracející `False`, logger `_Recorder`, testovací host, adresát, jméno a heslo; `aiosmtplib.send` nahrazuje `_broken_send`, která vyhodí `ConnectionRefusedError`. `POST /api/v1/crash-report` se smyšlenou verzí X.Y.Z a chybou `boom`.

**Požadovaný assert contract:** Stav `200`; záznam není prázdný, obsahuje `crash_report.email_failed` a neobsahuje `crash_report.email_sent`.

**Meze:** Jen jeden typ chyby pošty. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cf69307aa3cd276c"></a>
#### 6. Endpoint pošle sanitizovaný report

**ID:** `SYMBOL-cf69307aa3cd276c` · **Funkce:** `200–229` · **Zmrazený rozsah (historie):** `193–219` · **Původní název:** `test_endpoint_posle_sanitizovany_report`

**Příprava:** `client`, `monkeypatch`: `bezi_testy` lambda vracející `False`, testovací host, adresát, jméno a heslo; `aiosmtplib.send` nahrazuje `_fake_send`, která uloží zprávu. `POST /api/v1/crash-report` s verzí `7.7.7` a chybou `<script>alert(1)</script>chyba`.

**Požadovaný assert contract:** Stav `200`; zpráva byla zachycena; tělo neobsahuje `<script>`, obsahuje `chyba`; předmět obsahuje `7.7.7`.

**Meze:** Sanitizace se dokládá jen na značce `<script>`; knihovna „bleach“ z komentáře se zde nečetla. Logger se nenahrazuje, záznam se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="novy-symbol-test-adresat-jde-z-prostredi-bez-vychozi-adresy-majitele"></a>
#### Nový symbol mimo zmrazený inventář: Adresát hlášení pádu jde z prostředí bez výchozí adresy majitele

**ID:** žádné (nový symbol, není klíčem C1) · **Funkce:** `156–165` · **Původní název:** `test_adresat_jde_z_prostredi_bez_vychozi_adresy_majitele`

**Příprava:** Text routeru `_ROUTER_SRC`.

**Požadovaný assert contract:** Text obsahuje `os.getenv("CRASH_REPORT_EMAIL_TO"` a neobsahuje doménu dřívějšího výchozího poskytovatele, kterou test skládá za běhu ze dvou částí (doména se zde neuvádí).

**Meze:** Docstring popisuje vědomou změnu VV-S1 z 28. 10. 2026: dřívější výchozí osobní adresa majitele byla odstraněna a prázdná hodnota má podle něj e-mail s pády vypnout. Test to ověřuje jen textem routeru; chování při prázdné hodnotě nespouští. Nahrazuje zmrazenou identitu `SYMBOL-e75c2c445d62b4f0` (`test_adresat_jde_z_prostredi_s_fallbackem_na_dosavadni_adresu`), která na HEAD neexistuje; alias se nezakládá. Vazba: bez CALC karty.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-crash-report-smtp-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_crash_report_smtp_2026_09_21.py` · **Umístění:** `1–229` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje stav do 21. 9. 2026 (pošta přes `smtplib` na localhost:25 se tiše ztrácela) a čtyři hlídané body; bod 3 mluví o sanitizovaném obsahu, který případ 4 nepožaduje (viz tam). Kontrolní výjimky dědí z `BaseException`, aby je fail-open `except Exception` v routeru nespolkl. Importuje `routers.crash_report` jako `cr`; konstanta `_ROUTER_SRC` (ř. 33) je text souboru routeru. Asynchronní případy mají `@pytest.mark.asyncio`.

<a id="symbol-46853701b0ca9567"></a>
#### `_Recorder`

**ID:** `SYMBOL-46853701b0ca9567` · **Umístění:** `36–53` · **Role:** pomocná definice

Náhrada loggeru structlog: zapisuje trojice (úroveň, událost, pojmenované argumenty) do seznamu `events`. Podle výskytu jména ve zdroji ho používá 3 z 6 případů modulu (č. 3, 4, 5).

<a id="symbol-0b861e0ba7d37f12"></a>
#### `_Recorder.__init__`

**ID:** `SYMBOL-0b861e0ba7d37f12` · **Umístění:** `39–40` · **Role:** pomocná definice · **Vlastník:** [`_Recorder`](#symbol-46853701b0ca9567)

Založí prázdný seznam `events`.

<a id="symbol-680d7f1874acfdc2"></a>
#### `_Recorder._rec`

**ID:** `SYMBOL-680d7f1874acfdc2` · **Umístění:** `42–45` · **Role:** pomocná definice · **Vlastník:** [`_Recorder`](#symbol-46853701b0ca9567)

Vstup: úroveň. Vrátí vnořenou funkci `_log` pro tuto úroveň.

<a id="symbol-650008c884488256"></a>
#### `_Recorder.__getattr__`

**ID:** `SYMBOL-650008c884488256` · **Umístění:** `47–50` · **Role:** pomocná definice · **Vlastník:** [`_Recorder`](#symbol-46853701b0ca9567)

Pro jména `info`, `warning`, `error`, `exception` a `debug` vrátí záznamník dané úrovně, jinak vyhodí `AttributeError`.

<a id="symbol-d532601918a61c6a"></a>
#### `_Recorder.names`

**ID:** `SYMBOL-d532601918a61c6a` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_Recorder`](#symbol-46853701b0ca9567)

Vrátí seznam jmen zaznamenaných událostí v pořadí zápisu.

<a id="symbol-189877497bfea059"></a>
#### `_SendCalled`

**ID:** `SYMBOL-189877497bfea059` · **Umístění:** `56–57` · **Role:** pomocná definice

Výjimka odvozená od `BaseException`; docstring vysvětluje, že by ji fail-open `except Exception` routeru nespolkl. Podle výskytu jména ve zdroji ho používá 1 z 6 případů modulu (č. 3).

<a id="symbol-30e5ea384e938d99"></a>
#### `_report`

**ID:** `SYMBOL-30e5ea384e938d99` · **Umístění:** `60–64` · **Role:** pomocná definice

Vstup: klíčová slova. Vrátí [`CrashReportRequest`](../backend/hlaseni-padu.md#symbol-47954da53de8006d) s verzí `1.2.3`, platformou `android`, zařízením `Pixel`, chybou `NullPointer`, stack trace `at foo.dart:1` a prázdným `extra`; vstup přepíše výchozí hodnoty. Podle výskytu jména ve zdroji ho používá 2 z 6 případů modulu (č. 3, 4).

## Modul 6: `test_export.py`

**Zdroj:** `backend/tests/test_export.py`

Serverový modul pokrývá export událostí jídel `GET /api/v1/export/meal-events` ve formátech JSON a CSV: přihlášení, přepínač funkce, kontrolu období a hlavičku přílohy (výklad exportu v [reference exportu jídel](../backend/export-audit-kontrakty.md)). Příprava závisí na fixture `client`, `auth_headers` a `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 9 z 9).

### Dohledatelné test cases

<a id="symbol-6e1f7c79d0772a8d"></a>
#### 1. Export bez přihlášení vrací 401

**ID:** `SYMBOL-6e1f7c79d0772a8d` · **Funkce:** `47–50` · **Původní název:** `test_export_unauthenticated`

**Příprava:** `client` bez hlaviček; parametry z [`_export_params`](#symbol-102e8adc3db497dd) za posledních 7 dní.

**Požadovaný assert contract:** `GET /api/v1/export/meal-events` vrací `401`.

**Meze:** Jen formát JSON (výchozí). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0bc9855ad5c3f29e"></a>
#### 2. Vypnutý export vrací 403

**ID:** `SYMBOL-0bc9855ad5c3f29e` · **Funkce:** `56–68` · **Původní název:** `test_export_disabled_returns_403`

**Příprava:** `client`, `auth_headers`; `patch("routers.export.settings")` s `enable_export = False`.

**Požadovaný assert contract:** Stav `403`.

**Meze:** Atrapa nahrazuje celý objekt nastavení; nastaven je jen přepínač exportu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e17e400549875cfd"></a>
#### 3. Začátek po konci vrací 400

**ID:** `SYMBOL-e17e400549875cfd` · **Funkce:** `74–85` · **Původní název:** `test_export_from_after_to_returns_400`

**Příprava:** `from` = teď, `to` = před 7 dny.

**Požadovaný assert contract:** Stav `400`.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-642f1a0d93b90b7c"></a>
#### 4. Období delší než 90 dní vrací 400

**ID:** `SYMBOL-642f1a0d93b90b7c` · **Funkce:** `89–96` · **Původní název:** `test_export_range_over_90_days_returns_400`

**Příprava:** `from` = před 91 dny, `to` = teď.

**Požadovaný assert contract:** Stav `400`.

**Meze:** Hranice přesně 90 dní se netestuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-84c3fc1773ea95b6"></a>
#### 5. JSON export bez událostí vrací seznam

**ID:** `SYMBOL-84c3fc1773ea95b6` · **Funkce:** `102–111` · **Původní název:** `test_export_json_empty`

**Příprava:** Období 1 den bez vytvořených událostí v tomto případě.

**Požadovaný assert contract:** Stav `200`, `content-type` začíná `application/json` a tělo je seznam.

**Meze:** Docstring mluví o prázdném poli; test kontroluje jen typ seznamu, ne jeho délku. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cf487502430b4715"></a>
#### 6. JSON export obsahuje vytvořenou událost s poli

**ID:** `SYMBOL-cf487502430b4715` · **Funkce:** `115–134` · **Původní název:** `test_export_json_with_events`

**Příprava:** `test_meal`; [`_create_event`](#symbol-47861f336794983b) před 15 min (`201`), pak export za 1 den.

**Požadovaný assert contract:** Stav `200`, aspoň 1 řádek a první řádek má klíče `id`, `timestamp`, `meal_name`, `portion_value` a `portion_unit`.

**Meze:** Neověřuje, že první řádek je právě vytvořená událost, hodnoty polí ani to, že export neobsahuje data jiného uživatele. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b39413c75ba0ee48"></a>
#### 7. JSON export má hlavičku přílohy

**ID:** `SYMBOL-b39413c75ba0ee48` · **Funkce:** `138–148` · **Původní název:** `test_export_json_content_disposition`

**Příprava:** Export JSON za 1 den.

**Požadovaný assert contract:** Stav `200`; `content-disposition` obsahuje `attachment` a `.json`.

**Meze:** Celé jméno souboru se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2d020a6ed9bd9566"></a>
#### 8. CSV export obsahuje hlavičku a řádek

**ID:** `SYMBOL-2d020a6ed9bd9566` · **Funkce:** `154–176` · **Původní název:** `test_export_csv_with_events`

**Příprava:** `test_meal`; `_create_event` před 20 min (`201`), export CSV za 1 den.

**Požadovaný assert contract:** Stav `200`, `content-type` začíná `text/csv`; `csv.DictReader` dá aspoň 1 řádek se sloupci `id`, `timestamp` a `meal_name`.

**Meze:** Hodnoty ani pořadí sloupců se nekontrolují. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-d19b6c97d42ebec7"></a>
#### 9. CSV export má příponu .csv v hlavičce

**ID:** `SYMBOL-d19b6c97d42ebec7` · **Funkce:** `180–190` · **Původní název:** `test_export_csv_content_disposition`

**Příprava:** Export CSV za 1 den.

**Požadovaný assert contract:** Stav `200`; `content-disposition` obsahuje `.csv`.

**Meze:** Slovo `attachment` se zde na rozdíl od případu 7 nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-export"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_export.py` · **Umístění:** `1–190` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje JSON, CSV, přepínač funkce a kontrolu období. Importuje `csv`, `io`, `uuid`, `patch` a model `Meal`. Nemá `pytestmark`; dekorátor `@pytest.mark.asyncio` má 9 z 9 případů (strojově ověřeno).

<a id="symbol-00a49ed3dc91a44a"></a>
#### `_past_iso`

**ID:** `SYMBOL-00a49ed3dc91a44a` · **Umístění:** `16–17` · **Role:** pomocná definice

Vstup: minuty (výchozí 30). Vrátí ISO řetězec času o tolik minut před aktuálním okamžikem v UTC. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nevolá přímo; používají ho helpery [`_create_event`](#symbol-47861f336794983b).

<a id="symbol-8c428f9bf1c1fb1c"></a>
#### `_iso_days_ago`

**ID:** `SYMBOL-8c428f9bf1c1fb1c` · **Umístění:** `20–21` · **Role:** pomocná definice

Vstup: dny. Vrátí ISO řetězec času o tolik dní před aktuálním okamžikem v UTC. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-102e8adc3db497dd"></a>
#### `_export_params`

**ID:** `SYMBOL-102e8adc3db497dd` · **Umístění:** `24–26` · **Role:** pomocná definice

Vstupy: začátek, konec a formát (výchozí `json`). Vrátí slovník parametrů dotazu `format`, `from` a `to`; podle docstringu se tím obchází kódování znaku plus v URL. Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-47861f336794983b"></a>
#### `_create_event`

**ID:** `SYMBOL-47861f336794983b` · **Umístění:** `29–41` · **Role:** pomocná definice

Vstupy: klient, hlavičky přihlášení, id jídla a stáří v minutách (výchozí 30). Pošle `POST /api/v1/meal-events/` s porcí 1,0 `porce`, časem z [`_past_iso`](#symbol-00a49ed3dc91a44a) a náhodným klíčem idempotence a vrátí odpověď. Zapíše tak událost do testovací DB. Podle výskytu jména ve zdroji ho používá 2 z 9 případů modulu (č. 6, 8).

## Modul 7: `test_export_json_streaming_2026_09_21.py`

**Zdroj:** `backend/tests/test_export_json_streaming_2026_09_21.py`

Serverový modul hlídá JSON export všech dat uživatele (GDPR) přes [`DataSubjectService.export_all_json`](../backend/vlastni-data.md#symbol-34c1316fcd46aca8): tvar dokumentu a počty, průběžný zápis řádků na disk, paměťovou špičku a endpoint `GET /api/v1/data/export`, který dočasný soubor po odeslání smaže. `pytestmark = pytest.mark.db` označuje celý modul jako test se skutečnou PostgreSQL databází. Asynchronní testy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Fixture `db` a `client` pocházejí z `backend/tests/conftest.py` (odložený modul, nečetl se). Konstanta `_PW` (ř. 47) je testovací heslo; hodnoty testovacích e-mailů, hesel a tokenů se na této stránce neopisují.

### Dohledatelné test cases

<a id="symbol-708281e4765a62d0"></a>
#### 1. Dokument má manifest, účet a tabulky a počty sedí

**ID:** `SYMBOL-708281e4765a62d0` · **Funkce:** `76–98` · **Původní název:** `test_dokument_ma_manifest_account_tables_a_pocty_sedi`

**Příprava:** Fixture `db` a [`exporter`](#symbol-977c645b08b74518); [`_seed_cgm`](#symbol-dba0e16d9296ff89) se 37 měřeními; [`DataSubjectService.export_all_json`](../backend/vlastni-data.md#symbol-34c1316fcd46aca8) vrátí cestu, jméno souboru a souhrn; soubor se načte jako JSON a ve `finally` smaže.

**Požadovaný assert contract:** Jméno začíná `glucobite_data_<id>_` a končí `.json`; klíče dokumentu jsou přesně `manifest`, `account`, `tables`; `account.email` = e-mail uživatele a klíč `hashed_password` v účtu není; `manifest.user_id` = id a `format == "json"`; tabulka `glucose_readings` má 37 řádků, stejně jako počet v manifestu i v souhrnu. Každá tabulka z `dss.OWNED_TABLES` s `include_in_export` je v `tables` jako seznam.

**Meze:** Naplněna je jen tabulka glykémie; u ostatních se ověřuje jen přítomnost. Neověřuje se, že export neobsahuje data jiného uživatele. Seznam `OWNED_TABLES` se zde nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0ae2fd96c9b45181"></a>
#### 2. Řádky se zapisují na disk průběžně

**ID:** `SYMBOL-0ae2fd96c9b45181` · **Funkce:** `107–137` · **Původní název:** `test_radky_se_zapisuji_na_disk_prubezne_ne_az_na_konci`

**Příprava:** 200 měření; [`DataSubjectService._stream_rows`](../backend/vlastni-data.md#symbol-a543dcef277b2428) nahrazuje vnořený špion `_spy`, který u 150. řádku `glucose_readings` najde dočasný soubor přes [`_tmp_exports`](#symbol-2927c7c0971c0271) a uloží jeho bajty (bez souboru vyhodí [`_NotStreaming`](#symbol-d9a590e785bd699f)). Po exportu se soubor smaže.

**Požadovaný assert contract:** Špion se ke 150. řádku dostal; zachycený text obsahuje `"glucose_readings": [` a aspoň 2 výskyty `"idempotency_key"`.

**Meze:** Velikost bufferu 8 KB z docstringu se neověřuje. Při více souborech se čte první z výpisu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a5f7fea216ec3bf2"></a>
#### 3. Paměťová špička exportu neroste s počtem řádků

**ID:** `SYMBOL-a5f7fea216ec3bf2` · **Funkce:** `142–165` · **Původní název:** `test_pametova_spicka_exportu_neroste_s_poctem_radku`

**Příprava:** Vnořená `_peak` nejdřív přidá 600 měření a změří špičku `tracemalloc` během exportu, pak přidá dalších 6 000; druhý export má tedy 6 600 řádků.

**Požadovaný assert contract:** Špička druhého exportu je menší než 4násobek prvního.

**Meze:** Docstring mluví o exportu 6 000 řádků a o špičce „o řád vyšší“; kód exportuje 6 600 řádků a požaduje méně než 4×. Platí kód. `tracemalloc` měří jen alokace Pythonu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-8b4646deeb5ab712"></a>
#### 4. Endpoint pošle soubor a po odeslání ho smaže

**ID:** `SYMBOL-8b4646deeb5ab712` · **Funkce:** `170–187` · **Původní název:** `test_endpoint_streamuje_soubor_a_po_odeslani_ho_smaze`

**Příprava:** `client`, `db`, `exporter`; 12 měření; přihlášení e-mailem uživatele a testovacím heslem `_PW` (`200`), hlavička Bearer; výpis dočasných souborů před voláním. `GET /api/v1/data/export?format=json`.

**Požadovaný assert contract:** Stav `200`, `content-type` začíná `application/json`, `content-disposition` obsahuje `attachment`, `glucobite_data_<id>_` a `.json`; JSON má `manifest.user_id` = id a 12 řádků glykémie; po odpovědi nezůstal žádný nový dočasný soubor tohoto uživatele.

**Meze:** Úklid se ověřuje jen pro soubory podle vzoru `_tmp_exports` a v okamžiku po přečtení odpovědi testovým klientem. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-export-json-streaming-2026-09-21"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_export_json_streaming_2026_09_21.py` · **Umístění:** `1–187` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje přechod JSON exportu na zápis po dávkách do dočasného souboru, který `FileResponse` odešle a `BackgroundTask` smaže, a čtyři hlídané body. Kontrolní výjimky dědí z `BaseException`. Importuje `DataSubjectService`, `hash_password` a modely `GlucoseReading` a `User`. `pytestmark = pytest.mark.db` (ř. 45); konstanta `_PW` (ř. 47) je testovací heslo. Asynchronní testy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-977c645b08b74518"></a>
#### `exporter`

**ID:** `SYMBOL-977c645b08b74518` · **Umístění:** `51–56` · **Role:** pomocná definice

Asynchronní fixture `pytest_asyncio`. Vstup: `db`. Založí aktivního uživatele bez práv správce s testovacím e-mailem, jménem a hashem hesla `_PW`, provede `flush` a vrátí ho. Podle argumentů ve zdroji ho jako fixture žádá 4 z 4 případů modulu.

<a id="symbol-dba0e16d9296ff89"></a>
#### `_seed_cgm`

**ID:** `SYMBOL-dba0e16d9296ff89` · **Umístění:** `59–67` · **Role:** pomocná definice

Vstupy: `db`, id uživatele a počet. Přidá tolik měření `GlucoseReading` po 5 min, první 5 × počet minut před aktuálním okamžikem, hodnota 5,0 + (i mod 40) / 10 mmol/l, zdroj `dexcom`, náhodný klíč idempotence, bez kalibrace a nesmazaná; provede `flush`. Podle výskytu jména ve zdroji ho používá všech 4 případů modulu.

<a id="symbol-2927c7c0971c0271"></a>
#### `_tmp_exports`

**ID:** `SYMBOL-2927c7c0971c0271` · **Umístění:** `70–71` · **Role:** pomocná definice

Vstup: id uživatele. Vrátí seznam souborů `glucobite_export_<id>_*.json` v dočasném adresáři systému. Podle výskytu jména ve zdroji ho používá 2 z 4 případů modulu (č. 2, 4).

<a id="symbol-d9a590e785bd699f"></a>
#### `_NotStreaming`

**ID:** `SYMBOL-d9a590e785bd699f` · **Umístění:** `103–104` · **Role:** pomocná definice

Výjimka odvozená od `BaseException`, aby prošla i případným fail-open `except`. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 2).

## Modul 8: `test_export_report_unused_sources_2026_09_09.py`

**Zdroj:** `backend/tests/test_export_report_unused_sources_2026_09_09.py`

Serverový modul hlídá volbu „zahrnout / vynechat“ zdroje wearables, které pacient nepoužívá, v exportu pro lékaře: přípravný dotaz `GET /api/v1/export/unused-sources-with-data`, tělo `POST /api/v1/export/generate` s `exclude_sources`, uložení klíčů jen na token reportu a větu o vynechání ve zprávě. Docstring uvádí, že vynechání skrývá jen tabulky wearables z registru a nesahá na IOB, bolus, COB ani alarmy; to je tvrzení autora testu. Skupina 1 (10 případů) pracuje bez databáze nad funkcemi [`device_label`](../backend/registr-wearables.md#symbol-4445479374b31cee), [`excluded_note`](../backend/registr-wearables.md#symbol-b9ddc7c643b891da), [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) a dalšími. Skupina 2 (15 případů) má značku `@pytest.mark.db` a jde přes endpointy, jádro [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5) a HTML render. Asynchronní testy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Fixture `client`, `auth_headers`, `db` a `test_user` pocházejí z `backend/tests/conftest.py` (odložený modul, nečetl se). Modul při importu nastaví přes `os.environ.setdefault` testovací `DATABASE_URL` a `JWT_SECRET_KEY` (jen pokud v prostředí chybí); hodnoty se neopisují.

### Dohledatelné test cases

<a id="symbol-cfd0bbe8cb2f1d7d"></a>
#### 1. Jméno zařízení s velkým písmenem

**ID:** `SYMBOL-cfd0bbe8cb2f1d7d` · **Funkce:** `85–90` · **Původní název:** `test_device_label_je_lidske_jmeno_s_velkym_pismenem`

**Příprava:** [`device_label`](../backend/registr-wearables.md#symbol-4445479374b31cee) pro `garmin`, `oura`, `health_connect` a neznámý klíč.

**Požadovaný assert contract:** Vrací „Hodinky Garmin“, „Prsten Oura“, „Health Connect (telefon)“ a pro neznámý klíč ten klíč beze změny.

**Meze:** Shodu s dialogem mobilu z docstringu test neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-199003c3cc9bc64e"></a>
#### 2. Vynechat lze jen měření, ne tokeny

**ID:** `SYMBOL-199003c3cc9bc64e` · **Funkce:** `93–106` · **Původní název:** `test_data_models_for_vraci_jen_mereni_ne_tokeny`

**Příprava:** [`data_models_for`](../backend/registr-wearables.md#symbol-612e5ede97de5735) pro `garmin`, `oura`, `health_connect` a neznámý klíč.

**Požadovaný assert contract:** Výsledek obsahuje `GarminRealtimeReading` a `GarminDailyData`, neobsahuje `DeviceToken` ani `OuraToken`; pro `[]` i pro samý neznámý klíč vrací `()`. Pro každý klíč `wsr.source_keys()` má `spec_for(key).data_models` aspoň jeden model.

**Meze:** Úplný výčet modelů se nekontroluje, jen vyjmenované. Docstring vykládá, že fakt „připojeno“ musí zůstat vidět. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3498204134857787"></a>
#### 3. Věta o vynechání v jednotném a množném čísle

**ID:** `SYMBOL-3498204134857787` · **Funkce:** `109–121` · **Původní název:** `test_excluded_note_presne_zneni_jednotne_a_mnozne_cislo`

**Příprava:** [`excluded_note`](../backend/registr-wearables.md#symbol-b9ddc7c643b891da) s jedním a se dvěma vynechanými zdroji, se zdrojem bez příznaku vynechání a s prázdným seznamem.

**Požadovaný assert contract:** Přesné věty „Na přání pacienta byl z této zprávy vynechán zdroj: Hodinky Garmin (12 dní s daty v období).“ a „Na přání pacienta byly z této zprávy vynechány zdroje: Hodinky Garmin (1 den s daty v období), Prsten Oura (3 dny s daty v období).“; bez příznaku i bez položek prázdný řetězec.

**Meze:** Tvar pro 2–4 a 5+ dní se ověřuje jen hodnotami 3 a 12. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0ac254f6e1968033"></a>
#### 4. Přehled bez vynechání je beze změny

**ID:** `SYMBOL-0ac254f6e1968033` · **Funkce:** `124–135` · **Původní název:** `test_overview_bez_excluded_je_presne_totez_co_pred_zmenou`

**Příprava:** [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) s Garminem `dont_use` a 5 dny dat, jednou bez `excluded` a jednou s `excluded={}`.

**Požadovaný assert contract:** Oba přehledy se rovnají; Garmin má `state == "used"` a `excluded_by_patient is False`; přehled má `excluded_by_patient == []`, `excluded_note == ""` a `summary` přesně „Pacient používá: hodinky Garmin (5 dní s daty).“.

**Meze:** Docstring jmenuje i `excluded=None`; test ho předává jen jako výchozí hodnotu. Komentář vykládá „dont_use + data = used“ jako záměr majitele. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-02d47cc01eb51252"></a>
#### 5. Vynechaný zdroj je nepoužitý, nese dny a větu

**ID:** `SYMBOL-02d47cc01eb51252` · **Funkce:** `138–154` · **Původní název:** `test_overview_excluded_da_not_used_s_dny_a_vetou_v_summary`

**Příprava:** `build_overview` s Garminem `dont_use`, připojeným, s 0 dny dat a `excluded={"garmin": 3}`.

**Požadovaný assert contract:** Garmin: `state == "not_used"`, `excluded_by_patient is True`, `days == 3`, `reconnect_hint is None`, `connected is True`. Přehled: `used == []`, `not_used == ["oura", "garmin", "health_connect"]`, `any_wearable is False`, `excluded_by_patient == ["garmin"]`, `excluded_note` je věta `_NOTE_3_DAYS` a `summary` jí končí za mezerou.

**Meze:** Jen jeden vynechaný zdroj. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-a0bb76668f1d8812"></a>
#### 6. Vynechaný zdroj nevstupuje do kvality dat

**ID:** `SYMBOL-a0bb76668f1d8812` · **Funkce:** `157–162` · **Původní název:** `test_overview_excluded_nevstupuje_do_kvality_dat`

**Příprava:** Přehled s vynechaným Garminem a [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) s kvalitou Garmin 80,0 %.

**Požadovaný assert contract:** `overall_pct is None` a `sources == []`.

**Meze:** Jen jeden zdroj s kvalitou. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-87988a24c24d2f9e"></a>
#### 7. Absence vynechaného zdroje je vlastní druh

**ID:** `SYMBOL-87988a24c24d2f9e` · **Funkce:** `165–176` · **Původní název:** `test_absence_for_vynechany_zdroj_je_ctvrty_druh_ne_nesbira`

**Příprava:** [`absence_for`](../backend/registr-wearables.md#symbol-4efe16ab1d5e1565) pro `("garmin",)` s vynechaným Garminem a bez vynechání.

**Požadovaný assert contract:** S vynecháním `kind == wsr.ABSENCE_EXCLUDED_BY_PATIENT`, `text` přesně „Na přání pacienta vynecháno z této zprávy“, `devices == ["hodinky Garmin"]`, `hint == ""`. Bez vynechání `kind == wsr.ABSENCE_NOT_COLLECTED`.

**Meze:** Hodnoty konstant druhů absence se zde nečetly. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-eb2617ee9c86711a"></a>
#### 8. Normalizace vynechaných zdrojů

**ID:** `SYMBOL-eb2617ee9c86711a` · **Funkce:** `179–184` · **Původní název:** `test_normalize_excluded_sources_poradi_registru_bez_duplicit_a_bez_smeti`

**Příprava:** [`_normalize_excluded_sources`](../backend/report-vynechani-sestaveni.md#symbol-5df2f51d28bbf308) s různými vstupy.

**Požadovaný assert contract:** `None` a `[]` dávají `()`; duplicitní `garmin` dává `("garmin",)`; `["health_connect", "oura"]` dává `("oura", "health_connect")`; seznam s neznámým klíčem, `None`, číslem a `GARMIN` velkými písmeny dává `()`.

**Meze:** Případ, kdy je platný klíč smíchaný s neznámým, se zde netestuje (u endpointu viz případ 19). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-92a38d6f0fdc07bf"></a>
#### 9. Vynechání je součástí klíče cache reportu

**ID:** `SYMBOL-92a38d6f0fdc07bf` · **Funkce:** `187–198` · **Původní název:** `test_cache_key_vynechani_je_soucasti_identity_a_bez_nej_je_klic_beze_zmeny`

**Příprava:** [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781) se základem (uživatel 1, 14 dní, `cs`, revize a okno) a různým `excluded`.

**Požadovaný assert contract:** `None` i `[]` dávají stejný klíč jako bez parametru; `["garmin"]` dává jiný klíč, opakovaně stejný; pořadí `oura` a `garmin` nehraje roli; `["oura"]` dává jiný klíč než `["garmin"]`.

**Meze:** Tvar klíče se nekontroluje, jen rovnost a nerovnost. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0d09b7187bc16d00"></a>
#### 10. Schéma těla: prázdné a neznámé pole

**ID:** `SYMBOL-0d09b7187bc16d00` · **Funkce:** `201–207` · **Původní název:** `test_schema_tela_prazdne_a_nezname_pole_neshodi_generovani`

**Příprava:** `ExportGenerateBody` a `UnusedSourceWithData` ze `schemas.export`.

**Požadovaný assert contract:** Bez argumentů `exclude_sources == []`; s `["garmin"]` se vrátí totéž; neznámé pole `budouci_pole` se ignoruje. Pole položky odpovědi jsou přesně `key`, `label`, `intent` a `days_with_data`.

**Meze:** Neplatný tvar `exclude_sources` se zde nekontroluje (u endpointu viz případ 20). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-40f4c05052940fe5"></a>
#### 11. Zdroj „nepoužívám“ s daty je v seznamu

**ID:** `SYMBOL-40f4c05052940fe5` · **Funkce:** `275–283` · **Původní název:** `test_get_dont_use_s_daty_je_v_seznamu_presne_dle_kontraktu`

**Příprava:** Fixture `client`, `auth_headers` a [`seeded`](#symbol-20e65379cd3f89e5); `GET …?days=14`.

**Požadovaný assert contract:** Stav `200` a JSON přesně `{"sources": [{"key": "garmin", "label": "Hodinky Garmin", "intent": "dont_use", "days_with_data": 3}]}`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-2e758eb5ded8fa40"></a>
#### 12. Záměr „pauza“ se chová jako „nepoužívám“

**ID:** `SYMBOL-2e758eb5ded8fa40` · **Funkce:** `287–293` · **Původní název:** `test_get_pause_se_chova_jako_dont_use_a_nese_svuj_intent`

**Příprava:** `seeded`; [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd) nastaví Garmin na `pause`.

**Požadovaný assert contract:** Seznam dvojic (klíč, záměr, dny) je přesně `[("garmin", "pause", 3)]`.

**Meze:** Jen Garmin. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-d8cca4da10d52dc8"></a>
#### 13. Zdroj „používám“ nebo bez záměru v seznamu není

**ID:** `SYMBOL-d8cca4da10d52dc8` · **Funkce:** `297–308` · **Původní název:** `test_get_zdroj_s_use_nebo_bez_zameru_neni_nikdy_v_seznamu`

**Příprava:** `seeded`; záměr `use`, pak smazání všech řádků `UserDataSource` uživatele.

**Požadovaný assert contract:** V obou stavech stav `200` a JSON přesně `{"sources": []}`.

**Meze:** Slovo „nikdy“ v názvu se dokládá dvěma stavy. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-538a65db1ff60f53"></a>
#### 14. Bez dat v období zdroj v seznamu není

**ID:** `SYMBOL-538a65db1ff60f53` · **Funkce:** `312–325` · **Původní název:** `test_get_dont_use_bez_dat_v_obdobi_neni_v_seznamu_a_days_je_presne_okno`

**Příprava:** `test_user`; [`_seed_cgm`](#symbol-8aa563473660c012), Garmin jen 20 dní zpět, záměr `dont_use`.

**Požadovaný assert contract:** Pro `days=14` přesně `{"sources": []}`; pro `days=30` přesně jeden záznam Garmin s `days_with_data == 1`.

**Meze:** Hranice okna se testuje jen dny 14 a 30. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-07bf959c233f08b7"></a>
#### 15. Přípravný dotaz bez přihlášení vrací 401

**ID:** `SYMBOL-07bf959c233f08b7` · **Funkce:** `329–331` · **Původní název:** `test_get_bez_prihlaseni_je_401`

**Příprava:** `client` bez hlaviček.

**Požadovaný assert contract:** Stav `401`.

**Meze:** Jen tato cesta. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-daa02ef71f0959c6"></a>
#### 16. Přípravný dotaz počítá stejné okno jako report

**ID:** `SYMBOL-daa02ef71f0959c6` · **Funkce:** `335–341` · **Původní název:** `test_pripravny_dotaz_pocita_stejne_okno_jako_report`

**Příprava:** [`_export_period_bounds`](../backend/report-vynechani-sestaveni.md#symbol-1a29b51e0ba3a6a9)`(db, id, 14)` a [`build_report_data`](../backend/report-vynechani-sestaveni.md#symbol-1843cc77ce9aa0d5)`(seeded, 14, db)`.

**Požadovaný assert contract:** `p_from.isoformat() == data.period_from` a `p_to.isoformat() == data.period_to`.

**Meze:** Jen 14 dní. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-66cd8f65ff4750e6"></a>
#### 17. Generování bez těla a s prázdným seznamem

**ID:** `SYMBOL-66cd8f65ff4750e6` · **Funkce:** `347–362` · **Původní název:** `test_generate_bez_tela_a_s_prazdnym_seznamem_zalozi_token_bez_vynechani`

**Příprava:** `POST /api/v1/export/generate?days=30` bez těla a s `{"exclude_sources": []}`.

**Požadovaný assert contract:** Obě `200`; klíče odpovědi přesně `report_url`, `pdf_url`, `expires_at`, `token`, `id`; `report_url` končí `/report/<token>`. Vznikly 2 tokeny reportu s `excluded_sources` `[None, None]` a `period_days` `[30, 30]`.

**Meze:** Komentář uvádí, že pole `id` přibylo 19. 9. 2026. Platnost odkazu se nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-6fe16bf354320143"></a>
#### 18. Vynechání se uloží jen na token

**ID:** `SYMBOL-6fe16bf354320143` · **Funkce:** `366–379` · **Původní název:** `test_generate_s_exclude_sources_ulozi_klice_jen_na_token`

**Příprava:** `exclude_sources` s duplicitním `garmin`, `days=14`.

**Požadovaný assert contract:** Stav `200`; 1 token s `excluded_sources == ["garmin"]` a `period_days == 14`; řádek `UserDataSource` pro Garmin má dál `intent == "dont_use"` a `set_by == "user"`.

**Meze:** Jen Garmin. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-455516081f28f02a"></a>
#### 19. Neznámý klíč vrací 422 a token nevznikne

**ID:** `SYMBOL-455516081f28f02a` · **Funkce:** `383–388` · **Původní název:** `test_generate_neznamy_klic_je_422_a_token_se_nezalozi`

**Příprava:** `exclude_sources` s `garmin` a neznámým `fitbit`.

**Požadovaný assert contract:** Stav `422`, text obsahuje `fitbit` a uživatel nemá žádný token.

**Meze:** Jen jeden neznámý klíč. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-9e496a458a6c75d9"></a>
#### 20. Špatný tvar těla vrací 422

**ID:** `SYMBOL-9e496a458a6c75d9` · **Funkce:** `392–396` · **Původní název:** `test_generate_spatny_tvar_tela_je_422`

**Příprava:** `exclude_sources` jako řetězec místo seznamu.

**Požadovaný assert contract:** Stav `422` a žádný token.

**Meze:** Jen jeden špatný tvar. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-73a62b3be48a1893"></a>
#### 21. Bez vynechání je report strukturně totožný

**ID:** `SYMBOL-73a62b3be48a1893` · **Funkce:** `402–415` · **Původní název:** `test_bez_tela_i_s_prazdnym_seznamem_je_report_strukturne_totozny`

**Příprava:** `build_report_data(seeded, 14, db)` bez parametru a s `excluded_sources` `None`, `[]` a `["nope"]`; [`_strip_volatile`](#symbol-d8c15a131905e02a) odstraní okamžik sestavení.

**Požadovaný assert contract:** Všechny tři varianty se rovnají reportu bez parametru; v něm má Garmin `state == "used"` a `days == 3`, `excluded_note == ""` a `summary` neobsahuje `_NOTE_3_DAYS`.

**Meze:** Porovnává JSON po odstranění `generated_at`; jiné časově proměnné pole by test shodilo. Vazba: [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-407eea0f5e7818b0"></a>
#### 22. Vynechaný zdroj není v datech, skóre ani kvalitě a je napsaný

**ID:** `SYMBOL-407eea0f5e7818b0` · **Funkce:** `419–479` · **Původní název:** `test_vynechany_zdroj_neni_v_datech_ani_ve_skore_ani_v_kvalite_a_je_napsany`

**Příprava:** Report bez vynechání a s `excluded_sources=["garmin"]` nad `seeded`.

**Požadovaný assert contract:** Bez vynechání: `has_garmin_data is True`, stres, Body Battery a kroky dostupné, kvalita wearables jen Garmin, `bb_timeline` 36 bodů, `stress_cgm.n == 2` (komentář B25.2: dny se stresem i aspoň 70 % CGM, dřív 24), Wellness dny s wearable `[True, True]`, `exercise_tar` dostupný. S vynecháním: `excluded_note` = `_NOTE_3_DAYS`, věta v `summary`, `excluded_by_patient == ["garmin"]`, Garmin `not_used` s `days == 3` a bez `reconnect_hint`; prázdné `bb_timeline`, páry stresu a aktivity, `stress_cgm.n == 0`, `exercise_tar` nedostupný, dostupnost stresu, Body Battery a kroků `None`, `used == []`; Wellness dny `[False, False]`, stejné složení i skóre `gbite_wellness`; kvalita wearables prázdná s `overall_pct is None`, `has_garmin_data is False`, kompletnost 20,0 % proti 0,0 %; bloky `cgm` a `insulin` beze změny a `degraded_sections == []`.

**Meze:** Komentář uvádí, že Garmin do skóre GBite Wellness nevstupuje ani bez vynechání; test tedy dokládá jen beze změny skóre. Dávka, IOB ani alarmy se zde nepočítají. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md), [CALC-REPORT-COMPLETENESS](../../technika/report-souhrnne-ukazatele.md), [CALC-REPORT-DOSTUPNOST](../../technika/report-dostupnost.md).

<a id="symbol-4897f9e8982772b3"></a>
#### 23. Vynechání nesmaže data a nepřežije sestavení

**ID:** `SYMBOL-4897f9e8982772b3` · **Funkce:** `483–492` · **Původní název:** `test_vynechani_nesmaze_data_a_neprezije_build`

**Příprava:** Report s vynecháním Garminu, pak počet řádků `GarminRealtimeReading` uživatele a nový report bez vynechání.

**Požadovaný assert contract:** Počet řádků je 36; nový report má Garmin `used`; `er._excluded_wearables_var.get() == {}`.

**Meze:** Neověřuje souběh dvou sestavení v jedné době. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-c032ef32d61db070"></a>
#### 24. Volba se neuloží: druhý export zdroj zase zahrne

**ID:** `SYMBOL-c032ef32d61db070` · **Funkce:** `496–517` · **Původní název:** `test_volba_se_neulozi_druhy_export_bez_tela_zdroj_zase_zahrne`

**Příprava:** Dva `POST …/generate?days=14`: s vynecháním Garminu a bez těla; [`get_report_data_internal`](../backend/report-cache-snapshot.md#symbol-e0b59d847441e317) s `excluded_sources` obou tokenů.

**Požadovaný assert contract:** Obě `200`; první token `["garmin"]`, druhý `None`; první report má větu `_NOTE_3_DAYS`, druhý prázdnou poznámku a Garmin `used`; přípravný dotaz dál vrací `days_with_data == 3`.

**Meze:** Stav odpovědi přípravného dotazu se nekontroluje, jen jeho první záznam. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-46cb822dc31185a0"></a>
#### 25. HTML reportu z tokenu nese větu o vynechání jen s vynecháním

**ID:** `SYMBOL-46cb822dc31185a0` · **Funkce:** `523–546` · **Původní název:** `test_html_report_z_tokenu_s_vynechanim_obsahuje_vetu_a_bez_nej_ne`

**Příprava:** Dva tokeny (s vynecháním a bez), [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) pro oba s `cs`; revize dat a klíč okna pro [`_report_cache_key`](../backend/report-cache.md#symbol-60ee24e11ed2b781).

**Požadovaný assert contract:** HTML s vynecháním obsahuje `_NOTE_3_DAYS` a „na přání pacienta vynecháno z této zprávy“ a neobsahuje „používá &#8212; 3 dní s daty“; HTML bez vynechání naopak. Klíče cache obou dokumentů se liší.

**Meze:** Jen český jazyk. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-export-report-unused-sources-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_export_report_unused_sources_2026_09_09.py` · **Umístění:** `1–551` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje kontrakt s dialogem mobilu (APK 1.2.0+4), nejdůležitější hlídané body, pravidla psaní asercí a rozdělení na skupinu bez DB a skupinu `@pytest.mark.db`. Před importy nastaví `os.environ.setdefault` pro `DATABASE_URL` a `JWT_SECRET_KEY` s testovacími hodnotami (neopisují se). Importuje modely, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, schémata exportu a `services.wearable_source_registry` jako `wsr`. Konstanty `UNUSED_URL`, `GENERATE_URL` a `_NOTE_3_DAYS` (ř. 64–65, věta „Na přání pacienta byl z této zprávy vynechán zdroj: Hodinky Garmin (3 dny s daty v období).“) nemají vlastní identitu. Nemá `pytestmark`. Asynchronní testy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Řádky 549–551 jsou komentář „EOF buffer“.

<a id="symbol-b51c67f694b3b52f"></a>
#### `_own`

**ID:** `SYMBOL-b51c67f694b3b52f` · **Umístění:** `72–74` · **Role:** pomocná definice

Vstupy: klíč, záměr a příznak připojení. Vrátí `wsr.SourceOwnership` s popiskem `wsr.label_for(key)` a příznakem `watch` odvozeným `wsr.watch_from_intent(intent)`. Podle výskytu jména ve zdroji ho žádný z 25 případů modulu nevolá přímo; používají ho helpery [`_ownership`](#symbol-e65ac1f830ed3a6c).

<a id="symbol-e65ac1f830ed3a6c"></a>
#### `_ownership`

**ID:** `SYMBOL-e65ac1f830ed3a6c` · **Umístění:** `77–82` · **Role:** pomocná definice

Vstupy: záměr a připojení Garminu. Vrátí slovník tří zdrojů: `oura` nepřipojený, `garmin` se zadanými hodnotami a `health_connect` bez záměru i údaje o připojení. Podle výskytu jména ve zdroji ho používá 4 z 25 případů modulu (č. 4, 5, 6, 7).

<a id="symbol-22779d0093b03121"></a>
#### `_local_midnight_utc`

**ID:** `SYMBOL-22779d0093b03121` · **Umístění:** `216–220` · **Role:** pomocná definice

Vstup: počet dní zpět. Vrátí okamžik místní půlnoci v pásmu `er.REPORT_TZ` před tolika dny převedený na UTC; docstring uvádí Prahu. Podle výskytu jména ve zdroji ho žádný z 25 případů modulu nevolá přímo; používají ho helpery [`_seed_cgm`](#symbol-8aa563473660c012), [`_seed_garmin`](#symbol-615937a194b61e3e).

<a id="symbol-8aa563473660c012"></a>
#### `_seed_cgm`

**ID:** `SYMBOL-8aa563473660c012` · **Umístění:** `223–232` · **Role:** pomocná definice

Vstupy: `db` a id uživatele. Pro dny 2 a 3 zpět přidá 288 měření po 5 min od místní půlnoci, hodnota 6,5 mmol/l a každé sedmé 7,3 mmol/l, zdroj `libre_api`, pevné klíče idempotence. Sám `flush` nedělá. Docstring uvádí, že víc než 10 čtení stačí na celý blok `advanced`. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 14); dále helpery [`seeded`](#symbol-20e65379cd3f89e5).

<a id="symbol-615937a194b61e3e"></a>
#### `_seed_garmin`

**ID:** `SYMBOL-615937a194b61e3e` · **Umístění:** `235–245` · **Role:** pomocná definice

Vstupy: `db`, id uživatele a dny zpět (výchozí 2, 3 a 4). Pro zadané dny přidá po 12 řádcích `GarminRealtimeReading` v hodinovém kroku 8:00–19:00 místního času (stres 30 + h, kroky 100 × h, tep 70, Body Battery 80 − h) a po jednom řádku `GarminDailyData`. Docstring mluví o „12 minutových vzorcích/den“; jde o řádky tabulky minutových dat, krok v kódu je hodina. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 14); dále helpery [`seeded`](#symbol-20e65379cd3f89e5).

<a id="symbol-20e65379cd3f89e5"></a>
#### `seeded`

**ID:** `SYMBOL-20e65379cd3f89e5` · **Umístění:** `249–255` · **Role:** pomocná definice

Asynchronní fixture `pytest_asyncio`. Vstupy `db` a `test_user`. Naplní CGM a Garmin (3 dny v 14denním okně), nastaví [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd) Garmin na `dont_use` od uživatele, provede `flush` a vrátí `test_user`. Podle argumentů ve zdroji ho jako fixture žádá 13 z 25 případů modulu (č. 11, 12, 13, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25).

<a id="symbol-d8c15a131905e02a"></a>
#### `_strip_volatile`

**ID:** `SYMBOL-d8c15a131905e02a` · **Umístění:** `258–263` · **Role:** pomocná definice

Vstup: slovník reportu. Převede ho přes JSON (`default=str`) a odstraní `generated_at` na nejvyšší úrovni a v `quality`. Docstring je vykládá jako jediné dokumentované rozdíly dvou sestavení. Podle výskytu jména ve zdroji ho používá 1 z 25 případů modulu (č. 21).

<a id="symbol-4b0399d439d7c707"></a>
#### `_tokens_of`

**ID:** `SYMBOL-4b0399d439d7c707` · **Umístění:** `266–269` · **Role:** pomocná definice

Vstupy: `db` a id uživatele. Vrátí seznam řádků `ReportToken` uživatele seřazený podle `id`. Podle výskytu jména ve zdroji ho používá 6 z 25 případů modulu (č. 17, 18, 19, 20, 24, 25).

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-106ea762eadde55e"></a>`SYMBOL-106ea762eadde55e` · 166 | `test_ready_reports_ready_and_fail_closed.lambda#1`, náhrada `_build_default_client` přes `monkeypatch` | [případ 1.13 `test_ready_reports_ready_and_fail_closed`](#symbol-d1f471012a144d18) | Přijme nastavení a vrátí `None`; aplikace tak nemá klienta API. |
| <a id="symbol-db92cc941b11d805"></a>`SYMBOL-db92cc941b11d805` · 134–139 | `_dotazy_na_glykemii.funkce`, lokální funkce | [helper `_dotazy_na_glykemii`](#symbol-1e527d937647d395) | Vystoupá v mapě rodičů k nejbližší definici funkce a vrátí její jméno, jinak `<modul>`. |
| <a id="symbol-6e8758f2f4b8774d"></a>`SYMBOL-6e8758f2f4b8774d` · 193–199 | `_akceptacni_rady.pridej`, lokální funkce | [helper `_akceptacni_rady`](#symbol-d3c0f4d6024ff831) | Přidá do seznamu z obalující funkce řádky zdroje od zadaného dne do dne (bez koncového) po zadaném kroku v minutách, hodnota 6,0 mmol/l. |
| <a id="symbol-d544e03c45193840"></a>`SYMBOL-d544e03c45193840` · 214 | `test_akceptacni_model_jeden_senzor_na_usek_2026_10_03.lambda#1`, klíč `sorted` | [případ 3.4 `test_akceptacni_model_jeden_senzor_na_usek_2026_10_03`](#symbol-23e5903d26be4e74) | Vrátí čas řádku. |
| <a id="symbol-dcc98dee51d001a4"></a>`SYMBOL-dcc98dee51d001a4` · 282–285 | `_odhad.u`, lokální funkce | [helper `_odhad`](#symbol-baabf833cafcd870) | Vytvoří `IsfUroven`: ISF, počet a minimum korekcí, `pouzitelny` jen při známém ISF a počtu aspoň minimum, rozsah `(isf, isf)` nebo `None`. |
| <a id="symbol-a082e95462253bf8"></a>`SYMBOL-a082e95462253bf8` · 402 | `test_bez_isf_pravidlo_se_nepouzije_2026_10_03.lambda#1`, argument `isf_pro_udalost` | [případ 3.14 `test_bez_isf_pravidlo_se_nepouzije_2026_10_03`](#symbol-e3de3c02aa899482) | Vrátí `None`: ISF pro událost neznámý. |
| <a id="symbol-c6afd8f094f47e5e"></a>`SYMBOL-c6afd8f094f47e5e` · 407 | `test_bez_isf_pravidlo_se_nepouzije_2026_10_03.lambda#2`, argument `isf_pro_udalost` | [případ 3.14 `test_bez_isf_pravidlo_se_nepouzije_2026_10_03`](#symbol-e3de3c02aa899482) | Vrátí ISF 0,85 mmol/l na 1 U. |
| <a id="symbol-1148c3bd99924721"></a>`SYMBOL-1148c3bd99924721` · 43–44 | `_Recorder._rec._log`, záznamník úrovně | [helper `_Recorder._rec`](#symbol-680d7f1874acfdc2) | Přidá do `events` trojici (úroveň, událost, pojmenované argumenty); poziční argumenty zahodí. |
| <a id="symbol-621d3f3d2dcfad53"></a>`SYMBOL-621d3f3d2dcfad53` · 98–99 | `test_bez_smtp_konfigurace_se_neposila_a_loguje_se._forbidden_send`, náhrada `aiosmtplib.send` | [případ 5.3 `test_bez_smtp_konfigurace_se_neposila_a_loguje_se`](#symbol-aa90b3885261a805) | Asynchronně vyhodí `_SendCalled`: odeslání bez konfigurace je zakázané. |
| <a id="symbol-0bc7df138ca2ae85"></a>`SYMBOL-0bc7df138ca2ae85` · 120 | `test_s_konfiguraci_jde_zprava_pres_aiosmtplib_se_smtp_parametry.lambda#1`, náhrada `bezi_testy` | [případ 5.4 `test_s_konfiguraci_jde_zprava_pres_aiosmtplib_se_smtp_parametry`](#symbol-ce1c6364d59ad671) | Vrátí `False`; vypne pojistku proti odeslání pošty z testů. |
| <a id="symbol-bbde8f1d0a4ca105"></a>`SYMBOL-bbde8f1d0a4ca105` · 132–134 | `test_s_konfiguraci_jde_zprava_pres_aiosmtplib_se_smtp_parametry._fake_send`, náhrada `aiosmtplib.send` | [případ 5.4 `test_s_konfiguraci_jde_zprava_pres_aiosmtplib_se_smtp_parametry`](#symbol-ce1c6364d59ad671) | Uloží zprávu a pojmenované argumenty do slovníku `captured`; nic neodesílá. |
| <a id="symbol-4a1923154e29e904"></a>`SYMBOL-4a1923154e29e904` · 177 (zmrazeno 173) | `test_endpoint_vrati_200_i_kdyz_smtp_selze_a_zaloguje_to.lambda#1`, náhrada `bezi_testy` | [případ 5.5 `test_endpoint_vrati_200_i_kdyz_smtp_selze_a_zaloguje_to`](#symbol-e8a7b4cfdf29e0f7) | Vrátí `False`; vypne pojistku proti odeslání pošty z testů. |
| <a id="symbol-18fbedb11563a747"></a>`SYMBOL-18fbedb11563a747` · 186–187 (zmrazeno 179–180) | `test_endpoint_vrati_200_i_kdyz_smtp_selze_a_zaloguje_to._broken_send`, náhrada `aiosmtplib.send` | [případ 5.5 `test_endpoint_vrati_200_i_kdyz_smtp_selze_a_zaloguje_to`](#symbol-e8a7b4cfdf29e0f7) | Asynchronně vyhodí `ConnectionRefusedError` se zprávou „SMTP down“. |
| <a id="symbol-d2546545b44c75c4"></a>`SYMBOL-d2546545b44c75c4` · 208 (zmrazeno 201) | `test_endpoint_posle_sanitizovany_report.lambda#1`, náhrada `bezi_testy` | [případ 5.6 `test_endpoint_posle_sanitizovany_report`](#symbol-cf69307aa3cd276c) | Vrátí `False`; vypne pojistku proti odeslání pošty z testů. |
| <a id="symbol-4b8affad83dcc124"></a>`SYMBOL-4b8affad83dcc124` · 216–217 (zmrazeno 206–207) | `test_endpoint_posle_sanitizovany_report._fake_send`, náhrada `aiosmtplib.send` | [případ 5.6 `test_endpoint_posle_sanitizovany_report`](#symbol-cf69307aa3cd276c) | Uloží jen zprávu do slovníku `captured`; nic neodesílá. |
| <a id="symbol-184faaae65d895ed"></a>`SYMBOL-184faaae65d895ed` · 119–128 | `test_radky_se_zapisuji_na_disk_prubezne_ne_az_na_konci._spy`, náhrada `DataSubjectService._stream_rows` | [případ 7.2 `test_radky_se_zapisuji_na_disk_prubezne_ne_az_na_konci`](#symbol-0ae2fd96c9b45181) | Asynchronní generátor: předává řádky původní metody a u 150. řádku `glucose_readings` najde dočasný soubor uživatele a uloží jeho bajty do `seen_on_disk`; bez souboru vyhodí `_NotStreaming`. |
| <a id="symbol-19a8e4ed2f6f3d42"></a>`SYMBOL-19a8e4ed2f6f3d42` · 148–157 | `test_pametova_spicka_exportu_neroste_s_poctem_radku._peak`, lokální měřicí funkce | [případ 7.3 `test_pametova_spicka_exportu_neroste_s_poctem_radku`](#symbol-a5f7fea216ec3bf2) | Přidá zadaný počet měření, spustí `tracemalloc`, provede export, přečte špičku v bajtech, `tracemalloc` zastaví, smaže soubor a špičku vrátí. |

## Rozsah důkazu

Testový název se zde nebere jako širší, než dovolují jeho aserce. Názvy a docstringy jako „generic“, „opaque“, „nikdy“ nebo „sanitizovaný“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Tvrzení o produkčním chování (pořadí kontrol, sanitizace, obsah konstant, fixture) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 167 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Zmrazená identita `SYMBOL-e75c2c445d62b4f0` zůstává nevyřešená. Nový test `test_adresat_jde_z_prostredi_bez_vychozi_adresy_majitele` má vlastní kotvu, ale není klíčem C1. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Testovací e-maily, hesla, tokeny, adresy SMTP a připojovací řetězce v modulech se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, SMTP, fixture `conftest.py` (serverový ani dohledový) ani zařízení. Produkční moduly routerů a služeb a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
