# Testy mobilu: dočasná fotka asistenta, přihlášení ChatGPT, vestavěné písmo, verze sestavení, import katalogu jídel a výživa dne

**Vlastník oblasti:** vývoj / mobilní testy úklidu dočasné fotky asistenta, přihlášení „Sign in with ChatGPT“ (místní posluchač, PKCE a adresa přihlášení, výměna kódu, obnova a odvolání tokenů, redakce tajemství v logu), písma zabaleného v aplikaci, jediného zdroje verze sestavení, lokální validace importu katalogu jídel a promptu pro AI, nutričního snímku, souhrnu výživy za den a pojistky, že makra nečte návrh dávky.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/ai/asistent/u6_f1_docasna_fotka_2026_10_13_test.dart` | `2a43b22104d5331f8ac8570b1308ccc477612ef9330cb018cc0b52515a252d3b` | 178 |
| `mobile/test/core/ai/siwc/siwc_loopback_2026_10_12_test.dart` | `1ea8d8a7543a283df137931fe1e03d081b0f4440ff3d4eb8eb4732947209ea0c` | 182 |
| `mobile/test/core/ai/siwc/siwc_pkce_a_url_2026_10_12_test.dart` | `2cb7bf1c106b72cb6df2176e05c047821ae6a3208a2834402b346d6df2b843c5` | 110 |
| `mobile/test/core/ai/siwc/siwc_prihlaseni_2026_10_12_test.dart` | `b1899af90d99810337e7aa487a65af051ebe1e63389c8dd580a925c0b953b0f5` | 410 |
| `mobile/test/core/ai/siwc/siwc_redakce_2026_10_12_test.dart` | `42f89af5a551c268328a5b0ac212b610ef709ffe7d4f10d21c2649d2af6b3703` | 126 |
| `mobile/test/core/bundled_font_test.dart` | `a7405d23eed08f1c351bd99f626fed8b0e4b79b49fe8dfdf2137a876ac8dabb2` | 80 |
| `mobile/test/core/config/app_build_info_test.dart` | `68cac154b768f2d27ee26d9fbed11acc21747b618c4065357ad7ba8c38cf1038` | 171 |
| `mobile/test/core/nutrition/katalog_import_2026_09_29_test.dart` | `d7366d963f172d6fcfe7aaa8c51d082069fdf7bf61bc9042cc945454d55aec07` | 547 |
| `mobile/test/core/nutrition/katalog_prompt_odhad_2026_10_11_test.dart` | `dc05029b361b97d082daebc7b64523ac748d0d98ed9b8c8014b0e878a7a628ac` | 198 |
| `mobile/test/core/nutrition/vyziva_snimek_den_2026_09_29_test.dart` | `288d1659529ca3379d0cc6ad6848503a45df52cc1065c45488bd8541db702762` | 425 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Formát a limit asistenta](../mobile/asistent-format-limit.md) · [Ověření ChatGPT](../mobile/chatgpt-overeni.md) · [Přihlášení ChatGPT](../mobile/chatgpt-prihlaseni.md) · [Profil a stavy ChatGPT](../mobile/chatgpt-profil-a-stavy.md) · [Testovací pomocník SIWC](siwc-testovaci-pomocnik.md) · [Téma a design tokeny](../mobile/tema-a-design-tokeny.md) · [Identita sestavení](../mobile/identita-sestaveni.md) · [Formát katalogu](../mobile/katalog-format.md) · [Jádro výživy](../mobile/vyziva-jadro.md) · [Karta výživy dne](../mobile/karta-vyzivy-dne.md) · [Karta potraviny](../mobile/karta-potraviny.md) · [Rychlé přidání](../mobile/rychle-pridani.md)

Deset mobilních testových modulů hlídá úklid dočasné fotky asistenta po přečtení, místní posluchač návratu z přihlášení ChatGPT, PKCE a adresu přihlášení, celé přihlášení s falešnou OpenAI (výměna kódu, obnova, odvolání, stavy cubitu), nepřítomnost tajemství v logu, písmo zabalené v aplikaci, shodu verze sestavení s `pubspec.yaml`, lokální validaci, náhled a souhrn importu katalogu jídel, prompt pro AI a vložení odpovědi chatu, nutriční snímek, souhrn výživy za den a pojistku, že vstupy karty dávky nečtou makra. Dávka je zařadila do mobilní domény. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o tajemstvích přihlášení ChatGPT

Žádný z testů nedokládá ochranu tajemství obecně. S tokeny, kódy a e-mailem přihlášení souvisí jen několik konkrétních asercí nad falešnou OpenAI, falešným prohlížečem a trezorem v paměti:

- [Modul 3, případ 3.3](#symbol-2f3d19609a6474f6): text `toString` nového pokusu neobsahuje jeho verifier ani state; nonce se nekontroluje.
- [Modul 3, případ 3.4](#symbol-cf41015a761594b9): adresa přihlášení neobsahuje verifier pokusu a mezery v dotazu nejsou zapsané jako `+`.
- [Modul 4, případ 4.2](#symbol-c19c676200143a61): výměna kódu je formulář bez `client_secret` a bez hlavičky `authorization`.
- [Modul 4, případ 4.19](#symbol-582dc7ba77e1f892): odhlášení odvolá refresh token a v trezoru nezůstane access ani refresh token; případ 4.20 totéž při nepotvrzeném odvolání.
- [Modul 4, případ 4.22](#symbol-3befe8cfa6012823): klíč profilu ChatGPT v trezoru je v seznamu osobních klíčů trezoru úklidu přepnutí účtu (porovnání konstant, ne úklid).
- [Modul 5, případ 5.1](#symbol-4e8483300ac56519): po přihlášení, obnově, chybě obnovy, nepotvrzeném odvolání a zamítnutém callbacku není žádné zachycené tajemství v textu z `debugPrint` (ani začátek JWT a adresa přihlášení).
- [Modul 5, případ 5.2](#symbol-0e8ce667cfaca95e): `toString` profilu neobsahuje tokeny ani e-mail, příliš dlouhý kód chyby se do logu nahradí značkou a text chyby má pevný tvar.

Ostatní moduly (fotka, písmo, verze, katalog, výživa) tajemství přihlášení neověřují. Syntetické tokeny, autorizační kódy, e-mail, ID token, verifier a vydané `client_id` fixture se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je uchovává jen jako otisk SHA-256.

V souborech je 265 evidovaných identit: 118 terminálních test cases, 23 vlastních pomocných definic (helpery, matchery, lokální funkce registrací a případu), 41 registračních kořenů (deset mobilních `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 83 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Výživové hodnoty jsou v gramech (sacharidy, bílkoviny, tuky, vláknina) a v kcal, vždy za snědenou porci nebo za den. Testy neobsahují dávky inzulinu (U) ani glykémie (mmol/l). Skupina pojistky v modulu výživy jen ověřuje, že vstupy karty dávky a vyjmenované soubory výpočtu nečtou makra; výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-SIWC-REFRESH-TIME](../../technika/chatgpt-prihlaseni.md) — rozhodnutí o obnovení access tokenu (token blízko vypršení se obnoví, platný ne) (modul 4, případy 11–13).
- [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md) — nutriční snímek za snědenou porci a jeho uložení při zápisu jídla (modul 10, případy 1–5).
- [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md) — součty známých živin a úplnost za kalendářní den (modul 10, případy 8–13).

Ostatní případy (úklid dočasné fotky, místní posluchač, PKCE a adresa přihlášení, výměna kódu, chyby obnovy, odvolání a cubit, redakce logu, písmo, verze sestavení, import a prompt katalogu, výživa potraviny, posun dne a pojistka vstupů karty dávky) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `u6_f1_docasna_fotka_2026_10_13_test.dart`

**Zdroj:** `mobile/test/core/ai/asistent/u6_f1_docasna_fotka_2026_10_13_test.dart`

Případy volají [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) a [`smazatDocasnouFotku`](../mobile/asistent-format-limit.md#symbol-aa60584b6c85b6d4). Skupina [`main.@group:1`](#symbol-c4ec2363de80dded) jim podvrhuje čtení, mezipaměť (`docasnaSlozka`) i mazání (`smazat`) a cesty jsou jen řetězce; skupina [`main.@group:2`](#symbol-40a18b6a67fcfdf7) pracuje se skutečnými soubory v dočasném adresáři a mazání nepodvrhuje. Bajty `bajty` a cesta mezipaměti `cache` jsou proměnné `main` bez vlastní identity. Doc komentář souboru (ř. 1–13) popisuje modelovou situaci s fotkou obalu z `image_picker` a stav před opravou („DNES … PADÁ“); je to historická poznámka a tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-817ee69977bd2e06"></a>
#### 1.1 Soubor v mezipaměti appky se po přečtení bajtů smaže

**ID:** `SYMBOL-817ee69977bd2e06` · **Volání `test`:** ř. 29 · **Callback:** `29–40` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `⭐ cesta v mezipaměti appky ⇒ smazáno _2026_10_13`

**Příprava:** Cesta `image_picker123.jpg` uvnitř podvržené mezipaměti `cache`; čtecí funkce vrátí `bajty`, `docasnaSlozka` vrátí `cache` a `smazat` jen přidá cestu do seznamu `smazane`.

**Požadovaný assert contract:** [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) vrátí `bajty` a seznam `smazane` obsahuje přesně tuto cestu.

**Meze:** Soubor na disku neexistuje; mazání je podvržená funkce. Skutečné mazání ověřuje případ 1.8. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-dba2580de7d5c0fd"></a>
#### 1.2 Soubor v podsložce mezipaměti se označí ke smazání

**ID:** `SYMBOL-dba2580de7d5c0fd` · **Volání `test`:** ř. 42 · **Callback:** `43–53` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `⭐ podsložka mezipaměti (image_picker/…) ⇒ smazáno _2026_10_13`

**Příprava:** Cesta `image_picker/scaled_1.jpg` uvnitř `cache`; `docasnaSlozka` vrátí `cache`, `smazat` nic nedělá.

**Požadovaný assert contract:** [`smazatDocasnouFotku`](../mobile/asistent-format-limit.md#symbol-aa60584b6c85b6d4) vrátí `true`.

**Meze:** Kontroluje se jen návratová hodnota; zda se `smazat` zavolal, případ nesleduje. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-8c3205c483939086"></a>
#### 1.3 Fotka mimo mezipaměť (originál v galerii) se nesmaže

**ID:** `SYMBOL-8c3205c483939086` · **Volání `test`:** ř. 55 · **Callback:** `56–67` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `⛔ cesta mimo mezipaměť (originál v galerii) ⇒ NEsmazáno _2026_10_13`

**Příprava:** Cesta `DCIM/IMG_1.jpg` v systémovém dočasném adresáři, tedy mimo `cache`; čtení vrátí `bajty`, `smazat` přidává do `smazane`.

**Požadovaný assert contract:** [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) vrátí `bajty` a `smazane` je prázdný.

**Meze:** Skutečná galerie Androidu se nezkouší; „originál“ je jen cesta mimo podvrženou mezipaměť. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-cdf0bc783cff6ea1"></a>
#### 1.4 Cesta s `..`, podobný název, sama mezipaměť ani prázdná cesta se nesmažou

**ID:** `SYMBOL-cdf0bc783cff6ea1` · **Volání `test`:** ř. 69 · **Callback:** `70–89` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `⛔ „..“ ven z mezipaměti, podobný název, sama složka ⇒ NEsmazáno`

**Příprava:** Seznam 4 cest: únik přes `..` z `cache` do `DCIM`, sourozenecký adresář se jménem `cache` a příponou `_jina`, samotná `cache` a prázdný řetězec; `docasnaSlozka` vrátí `cache`.

**Požadovaný assert contract:** Pro každou cestu ze seznamu vrátí [`smazatDocasnouFotku`](../mobile/asistent-format-limit.md#symbol-aa60584b6c85b6d4) `false` (důvod selhání je cesta) a `smazane` je na konci prázdný.

**Meze:** Jak se cesty porovnávají, popisuje přijatá reference funkce `smazatDocasnouFotku`; test zkouší jen tyto vstupy. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-815812b18084e1bf"></a>
#### 1.5 Chyba mazání nezastaví vrácení bajtů

**ID:** `SYMBOL-815812b18084e1bf` · **Volání `test`:** ř. 91 · **Callback:** `92–100` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `⭐ chyba mazání ⇒ bajty se vrátí normálně, bez výjimky _2026_10_13`

**Příprava:** Cesta `image_picker123.jpg` v `cache`; `smazat` vyhodí `FileSystemException`.

**Požadovaný assert contract:** [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) bez výjimky vrátí `bajty`.

**Meze:** Zda se chyba mazání někde zaznamená, případ nezkoumá. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-b0f86ebd916b4d14"></a>
#### 1.6 Chyba zjištění mezipaměti nebo chybějící mezipaměť nic nesmaže

**ID:** `SYMBOL-b0f86ebd916b4d14` · **Volání `test`:** ř. 102 · **Callback:** `103–123` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `chyba zjištění mezipaměti / žádná mezipaměť ⇒ nic se nemaže`

**Příprava:** Nejdřív `docasnaSlozka` vyhodí `StateError`, pak vrátí `null`; `smazat` přidává do `smazane`.

**Požadovaný assert contract:** [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) při chybě zjištění mezipaměti vrátí `bajty`; [`smazatDocasnouFotku`](../mobile/asistent-format-limit.md#symbol-aa60584b6c85b6d4) při `null` vrátí `false`; `smazane` je prázdný.

**Meze:** Opačné kombinace (chybějící mezipaměť pro čtení, chyba pro mazání) se nezkoušejí. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-e3fe12ed2bd99cbc"></a>
#### 1.7 Chyba čtení se předá volajícímu a nic se nesmaže

**ID:** `SYMBOL-e3fe12ed2bd99cbc` · **Volání `test`:** ř. 125 · **Callback:** `125–137` · **Skupina:** [`main.@group:1`](#symbol-c4ec2363de80dded) · **Původní název:** `chyba ČTENÍ jde dál (DK11) a nic se nemaže`

**Příprava:** Čtecí funkce vyhodí `FileSystemException`; `docasnaSlozka` vrátí `cache`.

**Požadovaný assert contract:** Volání [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) skončí výjimkou typu `FileSystemException` a `smazane` je prázdný.

**Meze:** „Jde dál“ v názvu znamená, že výjimka čtení pokračuje k volajícímu; text výjimky se nekontroluje. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

<a id="symbol-3ca7857549c9e2c4"></a>
#### 1.8 Skutečný soubor v mezipaměti zmizí, soubor mimo ni zůstane

**ID:** `SYMBOL-3ca7857549c9e2c4` · **Volání `test`:** ř. 148 · **Callback:** `149–176` · **Skupina:** [`main.@group:2`](#symbol-40a18b6a67fcfdf7) · **Původní název:** `⭐ soubor v mezipaměti zmizí, soubor mimo zůstane _2026_10_13`

**Příprava:** Ve skutečném dočasném adresáři `koren` z `setUp` vzniknou podadresáře `cache` a `DCIM` a v nich soubory `image_picker1.jpg` a `IMG_1.jpg` s obsahem `bajty`. Čtení je `readAsBytes` souboru a `docasnaSlozka` vrátí cestu `cache`; `smazat` se nepředává, použije se výchozí mazání funkce.

**Požadovaný assert contract:** Pro soubor v mezipaměti vrátí [`precistAUkliditFotku`](../mobile/asistent-format-limit.md#symbol-173fb3957c5e563e) `bajty` a soubor pak neexistuje; pro soubor v `DCIM` vrátí `bajty` a soubor dál existuje.

**Meze:** Soubory jsou ve stromu dočasného adresáře testu, ne ve skutečné mezipaměti appky ani v galerii; `path_provider` se nevolá. Vazba: případ ověřuje úklid dočasné fotky asistenta po přečtení; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-42a60342fd8267ac"></a>
#### `main`

**ID:** `SYMBOL-42a60342fd8267ac` · **Umístění:** `24–178` · **Role:** registrační kořen

Registrační kořen: deklaruje bajty `bajty` (začátek hlavičky JPEG a 3 další bajty) a cestu podvržené mezipaměti `cache` v systémovém dočasném adresáři. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-c4ec2363de80dded"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c4ec2363de80dded` · **Volání:** ř. 28 · **Umístění:** `28–138` · **Role:** registrační kořen

Skupina `U6-F1 úklid dočasné fotky (podvržené funkce)` registruje 7 případů (č. 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7).

<a id="symbol-40a18b6a67fcfdf7"></a>
#### `main.@group:2`

**ID:** `SYMBOL-40a18b6a67fcfdf7` · **Volání:** ř. 140 · **Umístění:** `140–177` · **Role:** registrační kořen

Skupina `U6-F1 úklid dočasné fotky (skutečné soubory)` registruje `setUp`, `tearDown` a 1 případ (č. 1.8). Deklaruje pozdě inicializovaný adresář `koren`.

<a id="symbol-997635eec2e35777"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-997635eec2e35777` · **Volání:** ř. 143 · **Umístění:** `143` · **Role:** registrační kořen

Před každým případem skupiny založí dočasný adresář s předponou `gb_u6f1_` a uloží ho do `koren`.

<a id="symbol-904e46ca50e2b294"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-904e46ca50e2b294` · **Volání:** ř. 144 · **Umístění:** `144–146` · **Role:** registrační kořen

Po každém případu skupiny adresář `koren` rekurzivně smaže, pokud existuje.

## Modul 2: `siwc_loopback_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/siwc/siwc_loopback_2026_10_12_test.dart`

Případy spouštějí skutečný [`SiwcLoopback`](../mobile/chatgpt-overeni.md#symbol-ba3b76496f2dcaaa) na zpětné smyčce přes lokální funkci [`main.spust`](#symbol-bf19f59eee4b77f7) a posílají na něj skutečné HTTP požadavky funkcí [`zavolat`](siwc-testovaci-pomocnik.md#symbol-99540b4f5b9c13da) ze sdíleného pomocníka (přijatá reference). Adresu callbacku skládá [`main.cb`](#symbol-2bd398d211a484bd), očekávanou chybu přihlášení popisuje matcher [`_chyba`](#symbol-415979e455045bd6). Nic neodchází mimo stroj. Hlavička souboru (ř. 1–4) uvádí, že dříve modul neexistoval; je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-16e9e704b061d2d5"></a>
#### 2.1 Platný callback vrátí kód, `client_id` a scope a posluchač se pak zavře

**ID:** `SYMBOL-16e9e704b061d2d5` · **Volání `test`:** ř. 40 · **Callback:** `41–62` · **Původní název:** `platny_callback_vrati_kod_a_client_id_a_server_se_zavre_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) s povinným `client_id`; požadavek přes [`zavolat`](siwc-testovaci-pomocnik.md#symbol-99540b4f5b9c13da) na adresu z [`main.cb`](#symbol-2bd398d211a484bd) s kódem, správným state, `client_id` a scope `openid`.

**Požadovaný assert contract:** `redirectUri` je `http://127.0.0.1:<port>/auth/callback`, odpověď má stav 200 a `vysledek` nese kód, `client_id` i scope z callbacku. Další požadavek na stejnou adresu skončí výjimkou.

**Meze:** Že se server zavřel, dokládá jen libovolná výjimka druhého požadavku (`throwsA(anything)`), ne její druh. Pracuje se skutečným serverem na zpětné smyčce. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-5b2178ef216af2ee"></a>
#### 2.2 Posluchač neodpoví na jiné než zpětné IPv4 adrese stroje

**ID:** `SYMBOL-5b2178ef216af2ee` · **Volání `test`:** ř. 64 · **Callback:** `64–78` · **Původní název:** `posluchac_je_jen_na_127_0_0_1_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) se zrušením v `addTearDown`; seznam IPv4 rozhraní stroje z `NetworkInterface.list`.

**Požadovaný assert contract:** Pro každou adresu rozhraní, která není zpětná smyčka, skončí požadavek [`zavolat`](siwc-testovaci-pomocnik.md#symbol-99540b4f5b9c13da) na port posluchače výjimkou.

**Meze:** Když stroj nemá jinou IPv4 adresu než zpětnou smyčku, cyklus neproběhne a případ nic netvrdí. IPv6 se nezkouší. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-c1f705b547fbc445"></a>
#### 2.3 Špatný state se odmítne a posluchač čeká dál

**ID:** `SYMBOL-c1f705b547fbc445` · **Volání `test`:** ř. 80 · **Callback:** `80–88` · **Původní název:** `spatny_state_se_odmitne_a_posluchac_ceka_dal_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); nejdřív callback s cizím kódem a cizím state, pak se správným state.

**Požadovaný assert contract:** První odpověď má stav 400 a `skonceno` je `false`; druhá má stav 200 a `vysledek` nese kód z druhého callbacku.

**Meze:** Text odpovědi se nekontroluje. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-971120afd49f0dc6"></a>
#### 2.4 Callback bez kódu skončí chybou `chybiKod`

**ID:** `SYMBOL-971120afd49f0dc6` · **Volání `test`:** ř. 90 · **Callback:** `90–94` · **Původní název:** `chybejici_kod_skonci_chybou_chybi_kod_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); callback jen se správným state.

**Požadovaný assert contract:** `vysledek` skončí chybou `SiwcChyba` s důvodem `chybiKod` (matcher [`_chyba`](#symbol-415979e455045bd6)).

**Meze:** Stavový kód odpovědi na tento požadavek se nekontroluje. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-44614cd9139c4cea"></a>
#### 2.5 Odpověď `access_denied` znamená zrušení v ChatGPT

**ID:** `SYMBOL-44614cd9139c4cea` · **Volání `test`:** ř. 96 · **Callback:** `96–103` · **Původní název:** `access_denied_znamena_zruseno_v_chatgpt_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); callback s `error=access_denied` a správným state.

**Požadovaný assert contract:** `vysledek` skončí chybou s důvodem `zrusenoVChatGpt` (matcher [`_chyba`](#symbol-415979e455045bd6)).

**Meze:** Stavový kód odpovědi se nekontroluje. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-cb10c59b2136e4b5"></a>
#### 2.6 Jiná chyba od OpenAI nese bezpečný kód

**ID:** `SYMBOL-cb10c59b2136e4b5` · **Volání `test`:** ř. 105 · **Callback:** `105–116` · **Původní název:** `jina_chyba_od_openai_nese_bezpecny_kod_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); callback s `error=server_error` a správným state.

**Požadovaný assert contract:** `vysledek` skončí `SiwcChyba` s důvodem `chybaOpenAi` a kódem `server_error`.

**Meze:** Že je kód „bezpečný“, uvádí jen název; zkouší se jen tento krátký známý kód. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-ad13702215f6d974"></a>
#### 2.7 Chyba s cizím state se ignoruje

**ID:** `SYMBOL-ad13702215f6d974` · **Volání `test`:** ř. 118 · **Callback:** `118–127` · **Původní název:** `chyba_s_cizim_state_se_ignoruje_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); callback s `error=access_denied` a cizím state, pak zrušení posluchače.

**Požadovaný assert contract:** Po callbacku je `skonceno` `false`; po [`SiwcLoopback.zrusit`](../mobile/chatgpt-overeni.md#symbol-bdb9968bfcefe911) skončí `vysledek` chybou s důvodem `zrusenoVAplikaci`.

**Meze:** Stav odpovědi na callback s cizím state se nekontroluje. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-3fdee91fd3202bea"></a>
#### 2.8 Jiný `client_id`, než je uložený, se odmítne

**ID:** `SYMBOL-3fdee91fd3202bea` · **Volání `test`:** ř. 129 · **Callback:** `129–135` · **Původní název:** `jiny_client_id_nez_ulozeny_se_odmitne_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) s očekávaným `client_id`; callback s kódem, správným state a jiným `client_id`.

**Požadovaný assert contract:** `vysledek` skončí chybou s důvodem `jinyClientId` (matcher [`_chyba`](#symbol-415979e455045bd6)).

**Meze:** Hodnoty `client_id` jsou syntetické a neopisují se. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-634f4fbc3d72b404"></a>
#### 2.9 Opakované přihlášení bez `client_id` v callbacku projde

**ID:** `SYMBOL-634f4fbc3d72b404` · **Volání `test`:** ř. 137 · **Callback:** `138–143` · **Původní název:** `stejny_nebo_chybejici_client_id_u_opakovaneho_projde_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) s očekávaným `client_id`; callback s kódem a správným state bez `client_id`.

**Požadovaný assert contract:** `vysledek` má `clientId` rovné `null`.

**Meze:** Název zmiňuje i stejný `client_id`; případ zkouší jen chybějící. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-04cc383227eb45a7"></a>
#### 2.10 První registrace bez `client_id` skončí chybou

**ID:** `SYMBOL-04cc383227eb45a7` · **Volání `test`:** ř. 145 · **Callback:** `145–149` · **Původní název:** `prvni_registrace_bez_client_id_skonci_chybou_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) s povinným `client_id`; callback s kódem a správným state bez `client_id`.

**Požadovaný assert contract:** `vysledek` skončí chybou s důvodem `chybiClientId` (matcher [`_chyba`](#symbol-415979e455045bd6)).

**Meze:** Stavový kód odpovědi se nekontroluje. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-fab03919ce4bc05e"></a>
#### 2.11 Jiná cesta nebo metoda dostane 404 a čekání neukončí

**ID:** `SYMBOL-fab03919ce4bc05e` · **Volání `test`:** ř. 151 · **Callback:** `152–164` · **Původní název:** `jina_cesta_nebo_metoda_dostane_404_a_nic_neukonci_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7); `GET` na cestu `/favicon.ico` bez dotazu a `POST` na adresu callbacku s kódem a správným state (obojí přes [`zavolat`](siwc-testovaci-pomocnik.md#symbol-99540b4f5b9c13da)).

**Požadovaný assert contract:** Odpověď na `GET` i na `POST` má stav 404, `skonceno` je pak `false`; nakonec se posluchač zruší.

**Meze:** Jiné metody než `GET` a `POST` se nezkoušejí. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-9edce8ae55a61911"></a>
#### 2.12 Časový limit ukončí čekání

**ID:** `SYMBOL-9edce8ae55a61911` · **Volání `test`:** ř. 166 · **Callback:** `166–169` · **Původní název:** `casovy_limit_ukonci_cekani_2026_10_12`

**Příprava:** Posluchač z [`main.spust`](#symbol-bf19f59eee4b77f7) s limitem 100 ms; žádný callback.

**Požadovaný assert contract:** `vysledek` skončí chybou s důvodem `casovyLimit` (matcher [`_chyba`](#symbol-415979e455045bd6)).

**Meze:** Délka čekání se neměří. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

<a id="symbol-53bcbd2a95c29707"></a>
#### 2.13 Obsazený preferovaný port nahradí jiný volný port

**ID:** `SYMBOL-53bcbd2a95c29707` · **Volání `test`:** ř. 171 · **Callback:** `171–181` · **Původní název:** `obsazeny_port_vezme_jiny_volny_2026_10_12`

**Příprava:** Socket `ServerSocket` obsadí volný port zpětné smyčky; [`SiwcLoopback.spustit`](../mobile/chatgpt-overeni.md#symbol-36e261e3c794c5ed) dostane tento port jako preferovaný. Socket i posluchač se uklidí v `addTearDown`.

**Požadovaný assert contract:** Port posluchače se liší od obsazeného a je větší než 0.

**Meze:** Případ nepoužívá lokální funkci `spust`; očekávaný `client_id` ani limit nezadává. Vazba: případ ověřuje místní posluchač návratu z přihlášení; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-415979e455045bd6"></a>
#### `_chyba`

**ID:** `SYMBOL-415979e455045bd6` · **Umístění:** `15–16` · **Role:** pomocná definice

Matcher na `SiwcChyba` se zadaným důvodem (`duvod`). Podle výskytu jména ve zdroji ho používá 6 z 13 případů modulu (č. 2.4, 2.5, 2.7, 2.8, 2.10, 2.12).

<a id="symbol-c7fdadabf63c091e"></a>
#### `main`

**ID:** `SYMBOL-c7fdadabf63c091e` · **Umístění:** `18–182` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 13 případů na nejvyšší úrovni a definuje lokální funkce [`main.spust`](#symbol-bf19f59eee4b77f7), [`main.cb`](#symbol-2bd398d211a484bd); volajícím je testovací framework.

<a id="symbol-bf19f59eee4b77f7"></a>
#### `main.spust`

**ID:** `SYMBOL-bf19f59eee4b77f7` · **Umístění:** `19–30` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c7fdadabf63c091e)

Lokální funkce: spustí [`SiwcLoopback.spustit`](../mobile/chatgpt-overeni.md#symbol-36e261e3c794c5ed) s pevným očekávaným state, volitelným očekávaným `client_id`, příznakem `vyzadovatClientId` (výchozí `false`), preferovaným portem 0 (komentář: testy nesmí bojovat o port 1455) a časovým limitem (výchozí 20 s). Podle výskytu jména ve zdroji ho používá 12 z 13 případů modulu (č. 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10, 2.11, 2.12).

<a id="symbol-2bd398d211a484bd"></a>
#### `main.cb`

**ID:** `SYMBOL-2bd398d211a484bd` · **Umístění:** `32–38` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-c7fdadabf63c091e)

Lokální funkce: sestaví adresu `http://127.0.0.1:<port>` posluchače s cestou (výchozí `/auth/callback`) a dotazem z mapy; prázdná mapa dá adresu bez dotazu. Podle výskytu jména ve zdroji ho používá 10 z 13 případů modulu (č. 2.1, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10, 2.11).

## Modul 3: `siwc_pkce_a_url_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/siwc/siwc_pkce_a_url_2026_10_12_test.dart`

Případy volají čisté funkce bez sítě: [`SiwcPkce.challengeZ`](../mobile/chatgpt-overeni.md#symbol-08bc667b74a654cd), [`SiwcPokus.novy`](../mobile/chatgpt-overeni.md#symbol-33a7fde9617a59b9), [`SiwcPokus.toString`](../mobile/chatgpt-overeni.md#symbol-e03ba14d115096fb) a [`SiwcSluzba.sestavitAuthorizeUrl`](../mobile/chatgpt-prihlaseni.md#symbol-3755a1885d84b265). Skupina [`main.@group:2`](#symbol-3f4f1d57369ab78c) sdílí pevný pokus a konstanty adresy návratu a `ext_agent_host_id` (hodnoty fixture se neopisují kromě adresy návratu). Hlavička souboru (ř. 1–4) popisuje stav před zavedením modulu; je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-7eadbe52676db36a"></a>
#### 3.1 Testovací vektor RFC 7636 dá správný challenge

**ID:** `SYMBOL-7eadbe52676db36a` · **Volání `test`:** ř. 15 · **Callback:** `15–21` · **Skupina:** [`main.@group:1`](#symbol-66706f3e55c75b01) · **Původní název:** `testovaci_vektor_rfc7636_dava_spravny_challenge_2026_10_12`

**Příprava:** Verifier z přílohy B RFC 7636 (veřejný vektor, neopisuje se).

**Požadovaný assert contract:** [`SiwcPkce.challengeZ`](../mobile/chatgpt-overeni.md#symbol-08bc667b74a654cd) vrátí challenge uvedený v téže příloze.

**Meze:** Zkouší se jediný vektor. Vazba: případ ověřuje PKCE nebo skladbu adresy přihlášení; nejde o výpočet nad zdravotními daty.

<a id="symbol-b34c6eb61bc9fd71"></a>
#### 3.2 Nový pokus má verifier 43 znaků bez výplně a nové hodnoty

**ID:** `SYMBOL-b34c6eb61bc9fd71` · **Volání `test`:** ř. 23 · **Callback:** `24–36` · **Skupina:** [`main.@group:1`](#symbol-66706f3e55c75b01) · **Původní název:** `novy_pokus_ma_verifier_43_znaku_bez_vyplne_a_nove_hodnoty_2026_10_12`

**Příprava:** Pokusy `a` a `b` z [`SiwcPokus.novy`](../mobile/chatgpt-overeni.md#symbol-33a7fde9617a59b9).

**Požadovaný assert contract:** Verifier `a` má 43 znaků jen z písmen, číslic, `_` a `-`; challenge `a` je [`SiwcPkce.challengeZ`](../mobile/chatgpt-overeni.md#symbol-08bc667b74a654cd) jeho verifieru a neobsahuje `=`. State, nonce i verifier `a` se liší od `b` a state `a` se liší od jeho nonce.

**Meze:** Náhodnost se dokládá jen rozdílem mezi pokusy `a` a `b`; kvalita zdroje náhody se nezkouší. Vazba: případ ověřuje PKCE nebo skladbu adresy přihlášení; nejde o výpočet nad zdravotními daty.

<a id="symbol-2f3d19609a6474f6"></a>
#### 3.3 Pokus neprozradí tajemství přes `toString`

**ID:** `SYMBOL-2f3d19609a6474f6` · **Volání `test`:** ř. 38 · **Callback:** `38–42` · **Skupina:** [`main.@group:1`](#symbol-66706f3e55c75b01) · **Původní název:** `pokus_neprozradi_tajemstvi_pres_tostring_2026_10_12`

**Příprava:** Pokus `a` z [`SiwcPokus.novy`](../mobile/chatgpt-overeni.md#symbol-33a7fde9617a59b9).

**Požadovaný assert contract:** Text [`SiwcPokus.toString`](../mobile/chatgpt-overeni.md#symbol-e03ba14d115096fb) neobsahuje verifier ani state pokusu.

**Meze:** Nonce se v `toString` nekontroluje. Vazba: případ ověřuje PKCE nebo skladbu adresy přihlášení; nejde o výpočet nad zdravotními daty.

<a id="symbol-cf41015a761594b9"></a>
#### 3.4 První registrace posílá `dynamic_agent_client` a `agent_name_hint`

**ID:** `SYMBOL-cf41015a761594b9` · **Volání `test`:** ř. 54 · **Callback:** `55–87` · **Skupina:** [`main.@group:2`](#symbol-3f4f1d57369ab78c) · **Původní název:** `prvni_registrace_posila_dynamic_client_a_agent_name_hint_2026_10_12`

**Příprava:** Profil jen s `ext_agent_host_id` skupiny, pevný pokus skupiny a adresa návratu `http://127.0.0.1:1455/auth/callback`.

**Požadovaný assert contract:** Adresa z [`SiwcSluzba.sestavitAuthorizeUrl`](../mobile/chatgpt-prihlaseni.md#symbol-3755a1885d84b265) má schéma, hostitele a cestu rovné `SiwcKonstanty.authorizeUrl`. Dotaz má `client_id` `dynamic_agent_client`, `agent_name_hint` `GlucoBite`, `ext_agent_host_id` skupiny, `response_type` `code`, adresu návratu, scope `openid profile email offline_access resource.invoke chatgpt.tokens.use.direct`, `resource` `https://api.openai.com/v1`, state a nonce pokusu, challenge testovacího vektoru RFC z případu 3.1 a `code_challenge_method` `S256`; `id_token_hint` ani `login_hint` v něm nejsou. Celá adresa neobsahuje verifier a dotaz neobsahuje `+`.

**Meze:** Hodnotu `SiwcKonstanty.authorizeUrl` test nečte, jen ji porovnává. Kódování mezer jako `%20` dokládá jen nepřítomnost `+`. Vazba: případ ověřuje PKCE nebo skladbu adresy přihlášení; nejde o výpočet nad zdravotními daty.

<a id="symbol-4b851e0174a130c0"></a>
#### 3.5 Opakované přihlášení posílá vydaný `client_id`, `id_token_hint` a `login_hint`

**ID:** `SYMBOL-4b851e0174a130c0` · **Volání `test`:** ř. 89 · **Callback:** `90–108` · **Skupina:** [`main.@group:2`](#symbol-3f4f1d57369ab78c) · **Původní název:** `opakovane_prihlaseni_posila_vydany_client_id_a_id_token_hint_2026_10_12`

**Příprava:** Profil s `ext_agent_host_id` skupiny, vydaným `client_id`, ID tokenem a e-mailem (syntetické, neopisují se); pevný pokus a adresa návratu skupiny.

**Požadovaný assert contract:** Dotaz z [`SiwcSluzba.sestavitAuthorizeUrl`](../mobile/chatgpt-prihlaseni.md#symbol-3755a1885d84b265) má vydaný `client_id`, `id_token_hint` rovný ID tokenu profilu, `login_hint` rovný jeho e-mailu, `ext_agent_host_id` skupiny a nemá `agent_name_hint`.

**Meze:** Ostatní parametry dotazu se v tomto případě nekontrolují. Vazba: případ ověřuje PKCE nebo skladbu adresy přihlášení; nejde o výpočet nad zdravotními daty.

### Vlastní pomocné definice a registrace

<a id="symbol-430f1c24f6f94f39"></a>
#### `main`

**ID:** `SYMBOL-430f1c24f6f94f39` · **Umístění:** `13–110` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-66706f3e55c75b01"></a>
#### `main.@group:1`

**ID:** `SYMBOL-66706f3e55c75b01` · **Volání:** ř. 14 · **Umístění:** `14–43` · **Role:** registrační kořen

Skupina `PKCE S256 (RFC 7636)` registruje 3 případy (č. 3.1, 3.2, 3.3).

<a id="symbol-3f4f1d57369ab78c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-3f4f1d57369ab78c` · **Volání:** ř. 45 · **Umístění:** `45–109` · **Role:** registrační kořen

Skupina `authorize URL` registruje 2 případy (č. 3.4, 3.5). Na úrovni skupiny založí pevný [`SiwcPokus`](../mobile/chatgpt-overeni.md#symbol-05cfb24692e67a3d) s verifierem z přílohy B RFC 7636, state a nonce a konstanty adresy návratu `http://127.0.0.1:1455/auth/callback` a syntetického `ext_agent_host_id`.

## Modul 4: `siwc_prihlaseni_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/siwc/siwc_prihlaseni_2026_10_12_test.dart`

Případy ověřují [`SiwcSluzba`](../mobile/chatgpt-prihlaseni.md#symbol-c4d363f18047604e) a [`SiwcCubit`](../mobile/chatgpt-prihlaseni.md#symbol-f59095ee756955b0) nad falešnou OpenAI ([`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638)), falešným prohlížečem ([`FalesnyProhlizec`](siwc-testovaci-pomocnik.md#symbol-a52df55a108dc6b6)) a trezorem v paměti ([`TrezorVPameti`](siwc-testovaci-pomocnik.md#symbol-5af7626d827af5ed)) ze sdíleného pomocníka (přijatá reference). Služba se skládá v lokální funkci [`main.sluzba`](#symbol-5c228f9d4825f820), uložený profil čte [`main.ulozeny`](#symbol-c11ec088964c8e6a) a přihlášený profil do trezoru zapisuje [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453). Očekávané chyby popisuje [`_chyba`](#symbol-3155b8501185cf5c). Místní posluchač běží skutečně na zpětné smyčce, HTTP k OpenAI obsluhuje atrapa klienta. Syntetické tokeny, autorizační kód, e-mail, ID token, vydané `client_id` a `sub` fixture se neopisují. Hlavička souboru (ř. 1–6) popisuje rozsah a stav před zavedením modulu; je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-30b6c2d1b9804f45"></a>
#### 4.1 První přihlášení uloží vydaný `client_id`, tokeny a `ext_agent_host_id`

**ID:** `SYMBOL-30b6c2d1b9804f45` · **Volání `test`:** ř. 80 · **Callback:** `81–106` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `prvni_prihlaseni_ulozi_vydany_client_id_tokeny_a_host_id_2026_10_12`

**Příprava:** Služba z [`main.sluzba`](#symbol-5c228f9d4825f820) nad falešnou OpenAI a falešným prohlížečem ze `setUp`; [`SiwcSluzba.prihlasit`](../mobile/chatgpt-prihlaseni.md#symbol-97a1b8b9d95372f4) projde celým tokem.

**Požadovaný assert contract:** Vrácený profil nese vydaný `client_id`, `sub` a e-mail falešné OpenAI, plán `plus` a syntetický nový access i refresh token, které test očekává (neopisují se). Stav odpovědi prohlížeči je 200 (případně po čekání z [`_status`](#symbol-d64d4542d77beca2)). V trezoru je podle [`main.ulozeny`](#symbol-c11ec088964c8e6a) pevné `ext_agent_host_id` z [`main.sluzba`](#symbol-5c228f9d4825f820), stejný `client_id` a tokeny a seznam scope obsahuje `chatgpt.tokens.use.direct`. [`SiwcSluzba.stavZProfilu`](../mobile/chatgpt-prihlaseni.md#symbol-f72d7f100183abc3) dá `SiwcPrihlaseno` s povoleným asistentem a e-mailem profilu.

**Meze:** Ověření ID tokenu a podpis běží uvnitř služby nad klíčem falešné OpenAI; případ ho samostatně nekontroluje. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-c19c676200143a61"></a>
#### 4.2 Výměna kódu je formulář s `resource` a bez tajemství klienta

**ID:** `SYMBOL-c19c676200143a61` · **Volání `test`:** ř. 108 · **Callback:** `109–132` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `vymena_kodu_je_form_encoded_s_resource_a_bez_secretu_2026_10_12`

**Příprava:** Přihlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820); jediný tokenový požadavek z [`FalesnaOpenAi.tokenPozadavky`](siwc-testovaci-pomocnik.md#symbol-30586349df84bd18) a dotaz adresy přihlášení z falešného prohlížeče.

**Požadovaný assert contract:** Požadavek má metodu `POST` a `content-type` začínající `application/x-www-form-urlencoded`. Pole: `grant_type` `authorization_code`, vydaný `client_id` (ne dynamický), syntetický kód (neopisuje se), `redirect_uri` shodný s adresou přihlášení, `resource` `https://api.openai.com/v1` a verifier o 43 znacích, jehož [`SiwcPkce.challengeZ`](../mobile/chatgpt-overeni.md#symbol-08bc667b74a654cd) se rovná `code_challenge` adresy přihlášení. Pole `client_secret` ani hlavička `authorization` nejsou.

**Meze:** Jiné hlavičky požadavku se nekontrolují. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-9b2cda1e32fff1a5"></a>
#### 4.3 Opakované přihlášení použije vydaný `client_id` a hint

**ID:** `SYMBOL-9b2cda1e32fff1a5` · **Volání `test`:** ř. 134 · **Callback:** `135–148` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `opakovane_prihlaseni_pouzije_vydany_client_id_a_hint_2026_10_12`

**Příprava:** Jedna služba z [`main.sluzba`](#symbol-5c228f9d4825f820): přihlášení, [`SiwcSluzba.odhlasit`](../mobile/chatgpt-prihlaseni.md#symbol-52c2429d17f4ad1e) a nové přihlášení.

**Požadovaný assert contract:** Poslední adresa přihlášení má vydaný `client_id`, nemá `agent_name_hint`, má nenulový `id_token_hint` a `ext_agent_host_id` shodný s první adresou.

**Meze:** Hodnota `id_token_hint` se neporovnává s konkrétním tokenem. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-b5af9add4ca46d1e"></a>
#### 4.4 Jiný `client_id` v callbacku opakovaného přihlášení se odmítne

**ID:** `SYMBOL-b5af9add4ca46d1e` · **Volání `test`:** ř. 150 · **Callback:** `151–159` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `jiny_client_id_v_callbacku_opakovaneho_se_odmitne_2026_10_12`

**Příprava:** Po přihlášení a odhlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820) změní falešná OpenAI vydaný `client_id`.

**Požadovaný assert contract:** Nové přihlášení skončí chybou s důvodem `jinyClientId` (matcher [`_chyba`](#symbol-3155b8501185cf5c)); v trezoru podle [`main.ulozeny`](#symbol-c11ec088964c8e6a) zůstane původní `client_id` a access token je `null`.

**Meze:** Že se odmítnutí stane už v callbacku, uvádí jen název; test sleduje výsledek přihlášení. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-1bc0adbed1e46545"></a>
#### 4.5 Jiný účet ChatGPT nepřepíše uložený

**ID:** `SYMBOL-1bc0adbed1e46545` · **Volání `test`:** ř. 161 · **Callback:** `161–169` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `jiny_ucet_chatgpt_neprepise_ulozeny_2026_10_12`

**Příprava:** Po přihlášení a odhlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820) změní falešná OpenAI `sub` na jiný syntetický účet.

**Požadovaný assert contract:** Nové přihlášení skončí chybou s důvodem `jinyUcet`; v trezoru zůstane původní `sub` a access token je `null`.

**Meze:** Jiné rozdíly identity (e-mail) se nezkoušejí. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-df44bdb0dc3e8ee1"></a>
#### 4.6 Bez oprávnění `direct` zůstane přihlášení, ale asistent ne

**ID:** `SYMBOL-df44bdb0dc3e8ee1` · **Volání `test`:** ř. 171 · **Callback:** `172–182` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `bez_opravneni_direct_zustane_prihlaseno_ale_asistent_ne_2026_10_12`

**Příprava:** Falešná OpenAI vydá scope `openid profile email offline_access`; přihlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820).

**Požadovaný assert contract:** [`SiwcSluzba.stavZProfilu`](../mobile/chatgpt-prihlaseni.md#symbol-f72d7f100183abc3) dá `SiwcPrihlaseno` s `asistentPovolen` `false` a [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) skončí chybou s důvodem `chybiOpravneni`.

**Meze:** Jiné neúplné sady scope se nezkoušejí. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-df6f84d8064dc188"></a>
#### 4.7 Zamítnutí v ChatGPT vrátí důvod a nic neuloží

**ID:** `SYMBOL-df6f84d8064dc188` · **Volání `test`:** ř. 184 · **Callback:** `184–195` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `zamitnuti_v_chatgpt_vrati_duvod_a_nic_neulozi_2026_10_12`

**Příprava:** Falešný prohlížeč odpoví `error=access_denied` se state převzatým z adresy přihlášení.

**Požadovaný assert contract:** Přihlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820) skončí chybou s důvodem `zrusenoVChatGpt`, falešná OpenAI nepřijala žádný tokenový požadavek a uložený access token je podle [`main.ulozeny`](#symbol-c11ec088964c8e6a) `null`.

**Meze:** „Nic neuloží“ dokládá jen chybějící access token; jiná pole uloženého profilu se nekontrolují. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-7784ce325861a38a"></a>
#### 4.8 Když prohlížeč nejde otevřít, přihlášení řekne proč

**ID:** `SYMBOL-7784ce325861a38a` · **Volání `test`:** ř. 197 · **Callback:** `197–205` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `prohlizec_nejde_otevrit_rekne_proc_2026_10_12`

**Příprava:** Vlastní [`SiwcSluzba`](../mobile/chatgpt-prihlaseni.md#symbol-c4d363f18047604e) (bez lokální funkce `sluzba`) s klientem falešné OpenAI, úložištěm ze `setUp`, portem 0 a otevřením prohlížeče, které vrátí `false`.

**Požadovaný assert contract:** Přihlášení skončí chybou s důvodem `prohlizecNejde`.

**Meze:** Text pro uživatele se nekontroluje. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-c70c86533c06ab05"></a>
#### 4.9 Odmítnutá výměna kódu (`invalid_grant`) je chybou přihlášení

**ID:** `SYMBOL-c70c86533c06ab05` · **Volání `test`:** ř. 207 · **Callback:** `207–215` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `vymena_kodu_invalid_grant_je_odmitnuti_2026_10_12`

**Příprava:** Falešná OpenAI odpoví na výměnu kódu stavem 400 s `error` `invalid_grant`.

**Požadovaný assert contract:** Přihlášení přes [`main.sluzba`](#symbol-5c228f9d4825f820) skončí chybou s důvodem `vymenaKoduOdmitnuta` a v trezoru je podle [`main.ulozeny`](#symbol-c11ec088964c8e6a) vydaný `client_id`.

**Meze:** Komentář ř. 213 uvádí, že další pokus tak nebude novou registrací; to případ nezkouší. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-126cbd470d0a8b91"></a>
#### 4.10 Nečitelný trezor se smaže a stav řekne proč

**ID:** `SYMBOL-126cbd470d0a8b91` · **Volání `test`:** ř. 217 · **Callback:** `217–226` · **Skupina:** [`main.@group:1`](#symbol-4fa1eed27195a1b3) · **Původní název:** `necitelny_trezor_se_smaze_a_stav_rekne_proc_2026_10_12`

**Příprava:** V trezoru je pod klíčem profilu neplatný JSON.

**Požadovaný assert contract:** [`SiwcSluzba.stav`](../mobile/chatgpt-prihlaseni.md#symbol-c6383c8840d1c1e0) služby z [`main.sluzba`](#symbol-5c228f9d4825f820) je `SiwcNeprihlaseno` s důvodem `ulozisteNecitelne` a klíč profilu v trezoru už není.

**Meze:** Jiné druhy poškození se nezkoušejí. Vazba: případ ověřuje tok přihlášení, výměnu kódu nebo uložení profilu; nejde o výpočet.

<a id="symbol-2ff1065f77cfcb01"></a>
#### 4.11 Souběžné obnovy tokenu pošlou jediný požadavek

**ID:** `SYMBOL-2ff1065f77cfcb01` · **Volání `test`:** ř. 230 · **Callback:** `230–241` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `dve_soubezne_obnovy_udelaji_jediny_pozadavek_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453) vyprší za 1 min (komentář: to vyvolá obnovu); falešná OpenAI drží obnovu na `Completer`. Služba z [`main.sluzba`](#symbol-5c228f9d4825f820) zavolá [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) jako `a` a hned jako `b` bez čekání, po 50 ms se obnova uvolní.

**Požadovaný assert contract:** Výsledky `a` i `b` jsou tentýž syntetický nový access token (neopisuje se) a falešná OpenAI přijala právě 1 tokenový požadavek.

**Meze:** Hranici, od které se token obnovuje, test nezadává; spoléhá na 1 min do vypršení. Vazba: [CALC-SIWC-REFRESH-TIME](../../technika/chatgpt-prihlaseni.md).

<a id="symbol-ee260b17d84dd614"></a>
#### 4.12 Obnova neposílá scope a uloží rotovaný refresh token

**ID:** `SYMBOL-ee260b17d84dd614` · **Volání `test`:** ř. 243 · **Callback:** `244–256` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `obnova_neposila_scope_a_ulozi_rotovany_refresh_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453) se starými syntetickými tokeny a vypršením za 1 min.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) vrátí syntetický nový access token. Jediný tokenový požadavek má `grant_type` `refresh_token`, starý refresh token, vydaný `client_id` a `resource` `https://api.openai.com/v1`, ale ne `scope`. V trezoru jsou pak nový refresh i access token.

**Meze:** Hodnoty tokenů jsou syntetické a neopisují se. Vazba: [CALC-SIWC-REFRESH-TIME](../../technika/chatgpt-prihlaseni.md).

<a id="symbol-c861564c954470e5"></a>
#### 4.13 Platný token se zbytečně neobnovuje

**ID:** `SYMBOL-c861564c954470e5` · **Volání `test`:** ř. 258 · **Callback:** `258–264` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `platny_token_se_neobnovuje_zbytecne_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453) s vypršením za 30 min.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) vrátí starý access token a falešná OpenAI nepřijala žádný tokenový požadavek.

**Meze:** Zkouší se jen tato vzdálenost vypršení. Vazba: [CALC-SIWC-REFRESH-TIME](../../technika/chatgpt-prihlaseni.md).

<a id="symbol-c09fbd5ccd6eb239"></a>
#### 4.14 Znovu použitý refresh token odhlásí s důvodem a ponechá `client_id`

**ID:** `SYMBOL-c09fbd5ccd6eb239` · **Volání `test`:** ř. 266 · **Callback:** `267–290` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `refresh_token_reused_odhlasi_s_duvodem_a_necha_client_id_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); falešná OpenAI odpoví na obnovu stavem 401 s kódem chyby `refresh_token_reused`.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) skončí chybou s důvodem `relaceVyprsela`. V trezoru je access i refresh token `null`, `client_id` a `ext_agent_host_id` fixture zůstanou. [`SiwcSluzba.stav`](../mobile/chatgpt-prihlaseni.md#symbol-c6383c8840d1c1e0) je `SiwcNeprihlaseno` s důvodem `relaceVyprsela`, kódem `refresh_token_reused` a `znamyUcet` `true`.

**Meze:** Text zprávy chyby v odpovědi se nekontroluje. Vazba: případ ověřuje zpracování odpovědi obnovy tokenu; rozhodnutí o obnově tu jen spouští požadavek.

<a id="symbol-a5f36be020f1e53c"></a>
#### 4.15 Odpověď `invalid_grant` je také terminální

**ID:** `SYMBOL-a5f36be020f1e53c` · **Volání `test`:** ř. 292 · **Callback:** `292–300` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `invalid_grant_jako_text_je_take_terminalni_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); obnova dostane stav 400 s `error` `invalid_grant`.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) skončí chybou s důvodem `relaceVyprsela` a uložený refresh token je `null`.

**Meze:** Access token a stav po chybě se nekontrolují. Vazba: případ ověřuje zpracování odpovědi obnovy tokenu; rozhodnutí o obnově tu jen spouští požadavek.

<a id="symbol-d77bde5a71840d70"></a>
#### 4.16 Dočasná chyba 5xx tokeny ponechá

**ID:** `SYMBOL-d77bde5a71840d70` · **Volání `test`:** ř. 302 · **Callback:** `302–310` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `docasna_chyba_5xx_tokeny_necha_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); obnova dostane stav 503 s textem `nedostupne`.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) skončí chybou s důvodem `serverOpenAi` a v trezoru zůstane starý refresh token.

**Meze:** Zkouší se jen stav 503; jiné kódy řady 5xx ne. Vazba: případ ověřuje zpracování odpovědi obnovy tokenu; rozhodnutí o obnově tu jen spouští požadavek.

<a id="symbol-76ec27df1d5a6f44"></a>
#### 4.17 Odpověď `invalid_client` je chyba konfigurace a tokeny ponechá

**ID:** `SYMBOL-76ec27df1d5a6f44` · **Volání `test`:** ř. 312 · **Callback:** `313–321` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `invalid_client_je_chyba_konfigurace_a_tokeny_necha_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); obnova dostane stav 401 s `error` `invalid_client`.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) skončí chybou s důvodem `chybaKonfigurace` a v trezoru zůstane starý refresh token.

**Meze:** Access token se po chybě nekontroluje. Vazba: případ ověřuje zpracování odpovědi obnovy tokenu; rozhodnutí o obnově tu jen spouští požadavek.

<a id="symbol-a709097008c5fa5b"></a>
#### 4.18 Nepřihlášený nedostane token

**ID:** `SYMBOL-a709097008c5fa5b` · **Volání `test`:** ř. 323 · **Callback:** `323–328` · **Skupina:** [`main.@group:2`](#symbol-9cf97db516b6244c) · **Původní název:** `neprihlaseny_nedostane_token_2026_10_12`

**Příprava:** Prázdný trezor ze `setUp`.

**Požadovaný assert contract:** [`SiwcSluzba.platnyAccessToken`](../mobile/chatgpt-prihlaseni.md#symbol-14ef5f4344feddd3) služby z [`main.sluzba`](#symbol-5c228f9d4825f820) skončí chybou s důvodem `neprihlaseno`.

**Meze:** Že se nepošle žádný požadavek, případ nekontroluje. Vazba: případ ověřuje zpracování odpovědi obnovy tokenu; rozhodnutí o obnově tu jen spouští požadavek.

<a id="symbol-582dc7ba77e1f892"></a>
#### 4.19 Odhlášení odvolá refresh token a smaže tokeny

**ID:** `SYMBOL-582dc7ba77e1f892` · **Volání `test`:** ř. 332 · **Callback:** `332–347` · **Skupina:** [`main.@group:3`](#symbol-5ac7add39cb6d742) · **Původní název:** `odhlaseni_odvola_refresh_token_a_smaze_tokeny_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); [`SiwcSluzba.odhlasit`](../mobile/chatgpt-prihlaseni.md#symbol-52c2429d17f4ad1e) služby z [`main.sluzba`](#symbol-5c228f9d4825f820).

**Požadovaný assert contract:** Výsledek má `odvolaniPotvrzeno` `true`. Jediný požadavek z [`FalesnaOpenAi.revokePozadavky`](siwc-testovaci-pomocnik.md#symbol-f17d443535620e35) má tělo přesně `token` (starý refresh token), `token_type_hint` `refresh_token` a vydaný `client_id`. V trezoru je access i refresh token `null`, `client_id` zůstane a `odhlaseno_duvod` je `null` (komentář: odhlásil se sám).

**Meze:** Metoda a adresa požadavku odvolání se nekontrolují. Vazba: případ ověřuje odhlášení, odvolání tokenu nebo úklid profilu; nejde o výpočet.

<a id="symbol-ff2e42f076df53ee"></a>
#### 4.20 Odvolání při chybě 5xx zkusí 3 pokusy a tokeny smaže stejně

**ID:** `SYMBOL-ff2e42f076df53ee` · **Volání `test`:** ř. 349 · **Callback:** `349–358` · **Skupina:** [`main.@group:3`](#symbol-5ac7add39cb6d742) · **Původní název:** `odvolani_5xx_zkusi_3x_a_tokeny_smaze_stejne_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); falešná OpenAI odpovídá na odvolání stavem 503; čekání služby se jen zapisuje do `cekani`.

**Požadovaný assert contract:** Výsledek má `odvolaniPotvrzeno` `false`, falešná OpenAI přijala 3 požadavky odvolání, seznam `cekani` má 2 položky a v trezoru je refresh i access token `null`.

**Meze:** Délky čekání se nekontrolují. Vazba: případ ověřuje odhlášení, odvolání tokenu nebo úklid profilu; nejde o výpočet.

<a id="symbol-e34720c1985b6db5"></a>
#### 4.21 „Zapomenout vše“ smaže celý profil

**ID:** `SYMBOL-e34720c1985b6db5` · **Volání `test`:** ř. 360 · **Callback:** `360–365` · **Skupina:** [`main.@group:3`](#symbol-5ac7add39cb6d742) · **Původní název:** `zapomenout_vse_smaze_cely_profil_2026_10_12`

**Příprava:** Profil z [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); [`SiwcSluzba.zapomenoutVse`](../mobile/chatgpt-prihlaseni.md#symbol-29c258325e23b0a2) služby z [`main.sluzba`](#symbol-5c228f9d4825f820).

**Požadovaný assert contract:** Klíč profilu v trezoru už není a falešná OpenAI přijala 1 požadavek odvolání.

**Meze:** Obsah požadavku odvolání se nekontroluje. Vazba: případ ověřuje odhlášení, odvolání tokenu nebo úklid profilu; nejde o výpočet.

<a id="symbol-3befe8cfa6012823"></a>
#### 4.22 Klíč profilu ChatGPT patří do úklidu při přepnutí účtu GlucoBite

**ID:** `SYMBOL-3befe8cfa6012823` · **Volání `test`:** ř. 367 · **Callback:** `367–371` · **Skupina:** [`main.@group:3`](#symbol-5ac7add39cb6d742) · **Původní název:** `prepnuti_uctu_glucobite_maze_profil_chatgpt_2026_10_12`

**Příprava:** Žádná příprava; jen konstanty.

**Požadovaný assert contract:** Seznam `trezorOsobni` třídy [`AccountSwitchCleanup`](../mobile/uklid-uctu.md#symbol-327889e982dbf565) obsahuje `siwc_profil_v1` a klíč úložiště profilu je `siwc_profil_v1`.

**Meze:** Neprovádí přepnutí účtu ani úklid; porovnává jen konstanty. Komentář „Účet B nesmí čerpat z plánu ChatGPT účtu A“ je záměr autora testu. Vazba: případ ověřuje odhlášení, odvolání tokenu nebo úklid profilu; nejde o výpočet.

<a id="symbol-1949c17066682b2f"></a>
#### 4.23 Cubit při přihlášení projde stavy „přihlašuje“ a „přihlášeno“

**ID:** `SYMBOL-1949c17066682b2f` · **Volání `test`:** ř. 375 · **Callback:** `376–390` · **Skupina:** [`main.@group:4`](#symbol-bd8122e70156c357) · **Původní název:** `cubit_prihlaseni_projde_stavy_prihlasuje_a_prihlaseno_2026_10_12`

**Příprava:** [`SiwcCubit`](../mobile/chatgpt-prihlaseni.md#symbol-f59095ee756955b0) nad službou z [`main.sluzba`](#symbol-5c228f9d4825f820); vysílané stavy se sbírají do seznamu; cubit i odběr se uklidí v `addTearDown`.

**Požadovaný assert contract:** Po [`SiwcCubit.prihlasit`](../mobile/chatgpt-prihlaseni.md#symbol-fc422b85505c3f00) a odložení na další krok smyčky je první zachycený stav `SiwcPrihlasuje`, aktuální i poslední `SiwcPrihlaseno`. Po [`SiwcCubit.odhlasit`](../mobile/chatgpt-prihlaseni.md#symbol-2dfa8420f27ae591) je stav `SiwcNeprihlaseno` a `posledniOdhlaseni` má potvrzené odvolání.

**Meze:** Mezilehlé stavy mezi prvním a posledním se nekontrolují. Vazba: případ ověřuje stavy cubitu přihlášení; nejde o výpočet.

<a id="symbol-cc3a4e48852170ed"></a>
#### 4.24 Chyba přihlášení v cubitu nese důvod

**ID:** `SYMBOL-cc3a4e48852170ed` · **Volání `test`:** ř. 392 · **Callback:** `392–402` · **Skupina:** [`main.@group:4`](#symbol-bd8122e70156c357) · **Původní název:** `cubit_chyba_prihlaseni_nese_duvod_2026_10_12`

**Příprava:** Falešný prohlížeč odpoví `error=access_denied` se state z adresy přihlášení; [`SiwcCubit`](../mobile/chatgpt-prihlaseni.md#symbol-f59095ee756955b0) nad službou z [`main.sluzba`](#symbol-5c228f9d4825f820).

**Požadovaný assert contract:** Po přihlášení je stav cubitu `SiwcChybaStav` s důvodem `zrusenoVChatGpt`.

**Meze:** Text chyby pro uživatele se nekontroluje. Vazba: případ ověřuje stavy cubitu přihlášení; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-3155b8501185cf5c"></a>
#### `_chyba`

**ID:** `SYMBOL-3155b8501185cf5c` · **Umístění:** `24–25` · **Role:** pomocná definice

Matcher `throwsA` na `SiwcChyba` se zadaným důvodem (`duvod`). Podle výskytu jména ve zdroji ho používá 11 z 24 případů modulu (č. 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.14, 4.15, 4.16, 4.17, 4.18).

<a id="symbol-3a109bca481b4bfe"></a>
#### `main`

**ID:** `SYMBOL-3a109bca481b4bfe` · **Umístění:** `27–404` · **Role:** registrační kořen

Registrační kořen: deklaruje pozdě inicializované proměnné `klic`, `openAi`, `prohlizec`, `trezor`, `uloziste` a `cekani`. Lokální `void main()` registruje `setUpAll`, `setUp` a 4 skupiny a definuje lokální funkce [`main.sluzba`](#symbol-5c228f9d4825f820), [`main.ulozeny`](#symbol-c11ec088964c8e6a), [`main.ulozPrihlaseny`](#symbol-20d9834b9f678453); volajícím je testovací framework.

<a id="symbol-52133e64cff57f67"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-52133e64cff57f67` · **Volání:** ř. 35 · **Umístění:** `35` · **Role:** registrační kořen

Jednou před případy vytvoří klíč [`RsaKlic.novy`](siwc-testovaci-pomocnik.md#symbol-921156d7ef9b3f5d) s `kid` `kid-1` a druhým argumentem 1.

<a id="symbol-c6b7fdd564cae2dc"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c6b7fdd564cae2dc` · **Volání:** ř. 37 · **Umístění:** `37–43` · **Role:** registrační kořen

Před každým případem založí novou [`FalesnaOpenAi`](siwc-testovaci-pomocnik.md#symbol-feaece275c3ab638) nad klíčem, [`FalesnyProhlizec`](siwc-testovaci-pomocnik.md#symbol-a52df55a108dc6b6) nad ní, [`TrezorVPameti`](siwc-testovaci-pomocnik.md#symbol-5af7626d827af5ed), [`SiwcUloziste`](../mobile/chatgpt-profil-a-stavy.md#symbol-fb5de48f7278b2f3) nad tímto trezorem a prázdný seznam `cekani`.

<a id="symbol-5c228f9d4825f820"></a>
#### `main.sluzba`

**ID:** `SYMBOL-5c228f9d4825f820` · **Umístění:** `45–54` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-3a109bca481b4bfe)

Lokální funkce: sestaví [`SiwcSluzba`](../mobile/chatgpt-prihlaseni.md#symbol-c4d363f18047604e) s klientem [`FalesnaOpenAi.klient`](siwc-testovaci-pomocnik.md#symbol-273bb212d14ee77d), úložištěm ze `setUp`, otevřením prohlížeče [`FalesnyProhlizec.otevrit`](siwc-testovaci-pomocnik.md#symbol-6ea06dd2463c57c8), volitelnými hodinami, čekáním, které jen zapíše délku do `cekani`, pevným syntetickým `ext_agent_host_id`, portem 0 a limitem přihlášení 20 s. Podle výskytu jména ve zdroji ho používá 22 z 24 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19, 4.20, 4.21, 4.23, 4.24).

<a id="symbol-c11ec088964c8e6a"></a>
#### `main.ulozeny`

**ID:** `SYMBOL-c11ec088964c8e6a` · **Umístění:** `56–57` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-3a109bca481b4bfe)

Lokální funkce: dekóduje JSON uložený v trezoru pod klíčem `SiwcUloziste.klic` a vrátí mapu; když klíč chybí, selže na `!`. Podle výskytu jména ve zdroji ho používá 12 z 24 případů modulu (č. 4.1, 4.4, 4.5, 4.7, 4.9, 4.12, 4.14, 4.15, 4.16, 4.17, 4.19, 4.20).

<a id="symbol-20d9834b9f678453"></a>
#### `main.ulozPrihlaseny`

**ID:** `SYMBOL-20d9834b9f678453` · **Umístění:** `60–77` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-3a109bca481b4bfe)

Lokální funkce s doc komentářem na ř. 59: přes [`SiwcUloziste.ulozit`](../mobile/chatgpt-profil-a-stavy.md#symbol-0c9ce4570856c16c) zapíše přihlášený profil se syntetickým `ext_agent_host_id`, vydaným `client_id`, `sub`, e-mailem, ID tokenem a starým access a refresh tokenem (neopisují se), vypršením (výchozí za 1 min) a seznamem scope (výchozí `SiwcKonstanty.scopes`). Podle výskytu jména ve zdroji ho používá 10 z 24 případů modulu (č. 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.19, 4.20, 4.21).

<a id="symbol-4fa1eed27195a1b3"></a>
#### `main.@group:1`

**ID:** `SYMBOL-4fa1eed27195a1b3` · **Volání:** ř. 79 · **Umístění:** `79–227` · **Role:** registrační kořen

Skupina `přihlášení` registruje 10 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8, 4.9, 4.10).

<a id="symbol-9cf97db516b6244c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9cf97db516b6244c` · **Volání:** ř. 229 · **Umístění:** `229–329` · **Role:** registrační kořen

Skupina `obnova` registruje 8 případů (č. 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18).

<a id="symbol-5ac7add39cb6d742"></a>
#### `main.@group:3`

**ID:** `SYMBOL-5ac7add39cb6d742` · **Volání:** ř. 331 · **Umístění:** `331–372` · **Role:** registrační kořen

Skupina `odhlášení` registruje 4 případy (č. 4.19, 4.20, 4.21, 4.22).

<a id="symbol-bd8122e70156c357"></a>
#### `main.@group:4`

**ID:** `SYMBOL-bd8122e70156c357` · **Volání:** ř. 374 · **Umístění:** `374–403` · **Role:** registrační kořen

Skupina `cubit` registruje 2 případy (č. 4.23, 4.24).

<a id="symbol-d64d4542d77beca2"></a>
#### `_status`

**ID:** `SYMBOL-d64d4542d77beca2` · **Umístění:** `406–409` · **Role:** pomocná definice

Počká na `posledniVolani` falešného prohlížeče a vrátí jeho `posledniStatus`. Podle výskytu jména ve zdroji ho používá 1 z 24 případů modulu (č. 4.1).

## Modul 5: `siwc_redakce_2026_10_12_test.dart`

**Zdroj:** `mobile/test/core/ai/siwc/siwc_redakce_2026_10_12_test.dart`

Případ 5.1 nahradí globální `debugPrint` sběrem zpráv, projde s falešnou OpenAI několik toků přihlášení a nakonec hledá tajemství v zachyceném textu; případ 5.2 kontroluje texty `toString` a [`SiwcLog.bezpecnyKod`](../mobile/chatgpt-profil-a-stavy.md#symbol-edf7c3eec1f91a29). Hlavička souboru (ř. 1–7) slibuje, že se tokeny, kód, verifier, state, nonce ani e-mail nikdy neobjeví v logu; co skutečně požadují aserce, uvádějí případy.

### Dohledatelné test cases

<a id="symbol-4e8483300ac56519"></a>
#### 5.1 Žádné tajemství se nedostane do logu

**ID:** `SYMBOL-4e8483300ac56519` · **Volání `test`:** ř. 24 · **Callback:** `24–105` · **Původní název:** `zadne_tajemstvi_se_nedostane_do_logu_2026_10_12`

**Příprava:** `debugPrint` se nahradí sběrem zpráv a v `addTearDown` vrátí. Služba nad falešnou OpenAI s nulovým čekáním projde: přihlášení, vynucenou obnovu, terminální chybu obnovy (401, `refresh_token_reused`, v detailu syntetický refresh token), nové přihlášení s odvoláním při stavu 503 a pokus o přihlášení s limitem 300 ms, kdy prohlížeč vrací cizí kód a cizí state. Množina tajemství: tokeny `accessToken(n)` a `refreshToken(n)` falešné OpenAI pro n od 1 do `citacTokenu`, poslední ID token, syntetické kódy a e-mail (neopisují se), state a nonce každé adresy přihlášení a verifier každé výměny kódu.

**Požadovaný assert contract:** Log není prázdný a spojený text logu neobsahuje žádný prvek množiny tajemství, `eyJ` ani `auth.openai.com/api/accounts/authorize?`.

**Meze:** Zachytává se jen výstup přes `debugPrint`; `print` a nativní logy se nesledují. Zda je syntetický refresh token z detailu chyby (ř. 50) v množině tajemství, závisí na tokenech falešné OpenAI; výslovně v množině není. Kódy chyb a jiné hodnoty mimo množinu se nekontrolují. Vazba: případ ověřuje redakci tajemství v logu a v textech chyb; nejde o výpočet.

<a id="symbol-0e8ce667cfaca95e"></a>
#### 5.2 `toString` profilu a chyby je bez tajemství

**ID:** `SYMBOL-0e8ce667cfaca95e` · **Volání `test`:** ř. 107 · **Callback:** `107–125` · **Původní název:** `tostring_profilu_a_chyby_je_bez_tajemstvi_2026_10_12`

**Příprava:** Konstantní `SiwcProfil` se syntetickým e-mailem, access, refresh a ID tokenem (neopisují se); chyba `SiwcChyba(sit, kod: obnova, httpStatus: 503)`.

**Požadovaný assert contract:** [`SiwcProfil.toString`](../mobile/chatgpt-profil-a-stavy.md#symbol-5c2b4ca18e79362e) neobsahuje společnou část syntetických tokenů ani místní část e-mailu. [`SiwcLog.bezpecnyKod`](../mobile/chatgpt-profil-a-stavy.md#symbol-edf7c3eec1f91a29) vrátí pro začátek JWT s 80 znaky `A` `kod_prilis_dlouhy` a pro `invalid_grant` totéž `invalid_grant`. [`SiwcChyba.toString`](../mobile/chatgpt-profil-a-stavy.md#symbol-12b011ee647c2a47) je přesně `SiwcChyba(sit, kod=obnova, http=503)`.

**Meze:** Zkrácení se zkouší jen tímto dlouhým vstupem; přesná mez délky kódu se nezkouší. Vazba: případ ověřuje redakci tajemství v logu a v textech chyb; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-54820653d3c5b548"></a>
#### `main`

**ID:** `SYMBOL-54820653d3c5b548` · **Umístění:** `20–126` · **Role:** registrační kořen

Registrační kořen: deklaruje pozdě inicializovaný klíč `klic`. Lokální `void main()` registruje `setUpAll` a 2 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-73fe67ee4df111d2"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-73fe67ee4df111d2` · **Volání:** ř. 22 · **Umístění:** `22` · **Role:** registrační kořen

Jednou před případy vytvoří klíč [`RsaKlic.novy`](siwc-testovaci-pomocnik.md#symbol-921156d7ef9b3f5d) s `kid` `kid-1` a druhým argumentem 1.

## Modul 6: `bundled_font_test.dart`

**Zdroj:** `mobile/test/core/bundled_font_test.dart`

Případy volají [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) a [`DT.font`](../mobile/tema-a-design-tokeny.md#symbol-45b8b75b0f59f3e6) a čtou soubory balíčku relativně k pracovnímu adresáři `mobile`: písma v `assets/fonts` a `pubspec.yaml`. Hlavička souboru (ř. 1–12) popisuje nález, že se písmo stahovalo za běhu, a jmenuje hlídané body; je to tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-749dbbbb1a6c9318"></a>
#### 6.1 Téma sází lokální rodinu `HankenGrotesk`

**ID:** `SYMBOL-749dbbbb1a6c9318` · **Volání `test`:** ř. 30 · **Callback:** `30–38` · **Původní název:** `téma sází lokální rodinu HankenGrotesk`

**Příprava:** Tmavé téma z [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4).

**Požadovaný assert contract:** `DT.fontFamily` je `HankenGrotesk` a stejnou rodinu mají styly `bodyMedium`, `titleLarge`, titulek lišty aplikace, popisek čipu a text snackbaru.

**Meze:** Světlé téma a ostatní styly se nekontrolují. Že je písmo zabalené v balíčku, tento případ nedokládá. Vazba: případ ověřuje písmo tématu a soubory balíčku; nejde o výpočet.

<a id="symbol-c7a2694712cac637"></a>
#### 6.2 `DT.font()` nesází přes síťový `google_fonts`

**ID:** `SYMBOL-c7a2694712cac637` · **Volání `test`:** ř. 40 · **Callback:** `40–45` · **Původní název:** `DT.font() nesází přes síťový google_fonts`

**Příprava:** Styl z [`DT.font`](../mobile/tema-a-design-tokeny.md#symbol-45b8b75b0f59f3e6) s váhou `w700`.

**Požadovaný assert contract:** Rodina stylu je `DT.fontFamily` a neobsahuje `_`.

**Meze:** Že `google_fonts` dává rodiny s podtržítkem, uvádí jen komentář ř. 43; případ to nezkouší. Vazba: případ ověřuje písmo tématu a soubory balíčku; nejde o výpočet.

<a id="symbol-5dc6553967cb6f91"></a>
#### 6.3 Soubory písma i licence OFL jsou v repozitáři

**ID:** `SYMBOL-5dc6553967cb6f91` · **Volání `test`:** ř. 47 · **Callback:** `47–56` · **Původní název:** `soubory fontu i licence OFL jsou v repu`

**Příprava:** Seznam řezů `weights` z `main`; relativní cesty `assets/fonts/…` od pracovního adresáře `mobile`.

**Požadovaný assert contract:** Pro každý řez existuje `assets/fonts/HankenGrotesk-<řez>.ttf` větší než 10000 bajtů; `assets/fonts/OFL.txt` existuje a obsahuje `SIL Open Font License`.

**Meze:** Platnost souborů písma se nekontroluje, jen existence a velikost. Vazba: případ ověřuje písmo tématu a soubory balíčku; nejde o výpočet.

<a id="symbol-21c3dcd7d9e5cd7a"></a>
#### 6.4 `pubspec.yaml` písmo deklaruje

**ID:** `SYMBOL-21c3dcd7d9e5cd7a` · **Volání `test`:** ř. 58 · **Callback:** `58–79` · **Původní název:** `pubspec deklaruje font (jinak se do APK nezabalí)`

**Příprava:** Text `pubspec.yaml` z pracovního adresáře `mobile`.

**Požadovaný assert contract:** Text obsahuje `family: HankenGrotesk`, cestu ke každému řezu a `assets/fonts/OFL.txt`; žádný řádek neodpovídá `^\s*google_fonts:`.

**Meze:** Textová kontrola: odsazení sekce `fonts:` ani skutečný obsah sestaveného balíčku se neověřuje. Zakomentovaná závislost `google_fonts` vzoru neodpovídá. Vazba: případ ověřuje písmo tématu a soubory balíčku; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-6733267b8cc341ea"></a>
#### `main`

**ID:** `SYMBOL-6733267b8cc341ea` · **Umístění:** `21–80` · **Role:** registrační kořen

Registrační kořen: deklaruje konstantní seznam `weights` s 5 názvy řezů písma. Lokální `void main()` registruje 4 případy na nejvyšší úrovni; volajícím je testovací framework.

## Modul 7: `app_build_info_test.dart`

**Zdroj:** `mobile/test/core/config/app_build_info_test.dart`

Případy 7.1–7.4 porovnávají [`AppBuildInfo`](../mobile/identita-sestaveni.md#symbol-93aad1782a9fa5cc) s klíčem `version:` v `pubspec.yaml`, který najde [`_findPubspec`](#symbol-aebf7190cc8c4328); případy 7.5 a 7.6 navíc čtou zdrojové soubory v `lib/` nalezené přes [`_findLibDir`](#symbol-e75fe3890dd1710d). Doc komentář funkce `main` (ř. 6–16) popisuje dřívější rozjezd verze na více místech; je to historická poznámka a tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-07cb574d70be7edb"></a>
#### 7.1 Verze `AppBuildInfo` sedí s `version:` v `pubspec.yaml`

**ID:** `SYMBOL-07cb574d70be7edb` · **Volání `test`:** ř. 41 · **Callback:** `41–48` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `` semver jádro sedí s `version:` v pubspec.yaml ``

**Příprava:** Hodnota `pubspecVersion` ze `setUpAll` skupiny.

**Požadovaný assert contract:** `AppBuildInfo.version` se rovná části `pubspecVersion` před `+`.

**Meze:** Platí jen pro soubor `pubspec.yaml` nalezený v `setUpAll`; jeho obsah tato reference nečetla. Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

<a id="symbol-ac855feeb2379e64"></a>
#### 7.2 Číslo sestavení `+N` sedí s `pubspec.yaml`

**ID:** `SYMBOL-ac855feeb2379e64` · **Volání `test`:** ř. 50 · **Callback:** `50–63` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `` build číslo (+N) sedí s `version:` v pubspec.yaml ``

**Příprava:** Hodnota `pubspecVersion` rozdělená podle `+`.

**Požadovaný assert contract:** Vzniknou právě 2 části a `AppBuildInfo.build` se rovná druhé.

**Meze:** Že Android číslo sestavení potřebuje, uvádí jen důvod aserce. Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

<a id="symbol-298013978f6d2d0d"></a>
#### 7.3 `fullVersion` je přesně hodnota z `pubspec.yaml`

**ID:** `SYMBOL-298013978f6d2d0d` · **Volání `test`:** ř. 65 · **Callback:** `65–67` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `fullVersion je přesně to, co je v pubspec.yaml`

**Příprava:** Hodnota `pubspecVersion`.

**Požadovaný assert contract:** `AppBuildInfo.fullVersion` se rovná `pubspecVersion`.

**Meze:** Mezery uvnitř hodnoty by aserce brala doslova. Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

<a id="symbol-bdb96f568cfca497"></a>
#### 7.4 `display` je `fullVersion` nebo `fullVersion-dev`

**ID:** `SYMBOL-bdb96f568cfca497` · **Volání `test`:** ř. 69 · **Callback:** `69–81` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `display je fullVersion (release) nebo fullVersion+"-dev" (debug)`

**Příprava:** Žádná vlastní příprava.

**Požadovaný assert contract:** `AppBuildInfo.display` je `fullVersion`, nebo `fullVersion` s příponou `-dev`, a začíná `fullVersion`.

**Meze:** Případ nerozliší ladicí a vydaný režim; přijme kteroukoli z podob (komentář ř. 70–72). Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

<a id="symbol-ae62ca282fd1c74e"></a>
#### 7.5 Patička menu bere verzi z `AppBuildInfo`, ne označení designu

**ID:** `SYMBOL-ae62ca282fd1c74e` · **Volání `test`:** ř. 83 · **Callback:** `83–118` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `patička menu ukazuje SKUTEČNOU verzi, ⛔ ne označení designu`

**Příprava:** Adresář `lib` z [`_findLibDir`](#symbol-e75fe3890dd1710d) a soubor `presentation/pages/menu/menu_page.dart` v něm.

**Požadovaný assert contract:** Text souboru menu obsahuje `AppBuildInfo.display` a neobsahuje literál `'GlucoBite · V3'`.

**Meze:** Bez nalezeného `lib` nebo bez souboru menu skončí případ bez aserce. Textová kontrola: výskyt `AppBuildInfo.display` kdekoli v souboru nedokládá, že ho používá právě patička. Komentář ř. 91 uvádí, že test „zrcadla verze“ je výš; ve zdroji je ale registrován až za tímto případem (ř. 120, případ 7.6). Platí kód (FIND-D3-1900). Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

<a id="symbol-bd7fe31df5ccb215"></a>
#### 7.6 Verze se v `lib/` nezrcadlí mimo `AppBuildInfo`

**ID:** `SYMBOL-bd7fe31df5ccb215` · **Volání `test`:** ř. 120 · **Callback:** `120–147` · **Skupina:** [`main.@group:1`](#symbol-712cfb7655ece041) · **Původní název:** `zrcadla verze v lib/ zmizela — číslo je JEN v AppBuildInfo`

**Příprava:** Adresář `lib` z [`_findLibDir`](#symbol-e75fe3890dd1710d); rekurzivně soubory `.dart` kromě `app_build_info.dart` a souborů v adresáři `l10n`. Vzor hledá literály ve tvaru `'X.Y.Z'` s volitelným `+N` a `-dev`.

**Požadovaný assert contract:** Žádný soubor nemá literál rovný verzi, plné verzi ani zobrazení z `AppBuildInfo` v jednoduchých uvozovkách; seznam `offenders` je prázdný.

**Meze:** Jiná čísla verzí, literály v uvozovkách `"` ani složené řetězce nezachytí. Bez nalezeného `lib` skončí bez aserce. Vazba: případ ověřuje shodu verze sestavení se souborem balíčku; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-3529198bf0717d65"></a>
#### `main`

**ID:** `SYMBOL-3529198bf0717d65` · **Umístění:** `6–149` · **Role:** registrační kořen

Registrační kořen s doc komentářem na ř. 6–16, deklarace na ř. 17. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-712cfb7655ece041"></a>
#### `main.@group:1`

**ID:** `SYMBOL-712cfb7655ece041` · **Volání:** ř. 18 · **Umístění:** `18–148` · **Role:** registrační kořen

Skupina `AppBuildInfo × pubspec.yaml` registruje `setUpAll` a 6 případů (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6). Deklaruje pozdě inicializovanou proměnnou `pubspecVersion`.

<a id="symbol-be2c681067c2cdb2"></a>
#### `main.@group:1.@setUpAll:1`

**ID:** `SYMBOL-be2c681067c2cdb2` · **Volání:** ř. 21 · **Umístění:** `21–39` · **Role:** registrační kořen

Jednou před případy skupiny najde `pubspec.yaml` přes [`_findPubspec`](#symbol-aebf7190cc8c4328) (aserce: soubor existuje), projde řádky s oříznutým koncem a vezme první, který odpovídá `^version:\s*\S`, jinak prázdný text (aserce: řádek není prázdný). Do `pubspecVersion` uloží oříznutou část za první dvojtečkou.

<a id="symbol-aebf7190cc8c4328"></a>
#### `_findPubspec`

**ID:** `SYMBOL-aebf7190cc8c4328` · **Umístění:** `151` · **Role:** pomocná definice

Vrátí výsledek [`_findUp`](#symbol-ba663f90bd617a36) pro `pubspec.yaml`. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:1.@setUpAll:1`](#symbol-be2c681067c2cdb2).

<a id="symbol-e75fe3890dd1710d"></a>
#### `_findLibDir`

**ID:** `SYMBOL-e75fe3890dd1710d` · **Umístění:** `152–157` · **Role:** pomocná definice

Najde `pubspec.yaml` přes [`_findUp`](#symbol-ba663f90bd617a36); když chybí, vrátí `null`. Jinak vrátí adresář `lib` vedle něj, pokud existuje, jinak `null`. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 7.5, 7.6).

<a id="symbol-ba663f90bd617a36"></a>
#### `_findUp`

**ID:** `SYMBOL-ba663f90bd617a36` · **Umístění:** `159–171` · **Role:** pomocná definice

Doc komentář na ř. 159–160, deklarace na ř. 161: od aktuálního adresáře hledá soubor zadaného jména, nejvýš 5 průchodů cyklu (`i < 5`) směrem k nadřazeným adresářům; na kořeni skončí dřív. Vrátí nalezený soubor, jinak `null`. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používají ho helpery [`_findPubspec`](#symbol-aebf7190cc8c4328), [`_findLibDir`](#symbol-e75fe3890dd1710d).

## Modul 8: `katalog_import_2026_09_29_test.dart`

**Zdroj:** `mobile/test/core/nutrition/katalog_import_2026_09_29_test.dart`

Případy volají funkce formátu katalogu jídel ([`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769), [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf), [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2), [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14), [`pozadavekImportu`](../mobile/katalog-format.md#symbol-3ff8fb1768500b64), [`souhrnImportu`](../mobile/katalog-format.md#symbol-198388d7b275dcce) a další) nad mapami z [`obalka`](#symbol-773696961dd75a3b) a [`polozka`](#symbol-16f92ed5e0a7c5b7); chybu položky zkracuje [`chyba`](#symbol-bea12984edd57073). Nic se neposílá na server; odpovědi serveru jsou ručně sestavené objekty. Případ 8.18 čte soubor balíčku `assets/katalog/katalog-vzor.json`. Hlavička souboru (ř. 1–11) uvádí, že pravidla zrcadlí serverové schéma; to je tvrzení autora testu, serverový soubor se nečetl.

### Dohledatelné test cases

<a id="symbol-08945011a8453fd6"></a>
#### 8.1 Zlý JSON skončí `json_invalid`

**ID:** `SYMBOL-08945011a8453fd6` · **Volání `test`:** ř. 44 · **Callback:** `44–62` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `⭐ zlý JSON ⇒ json_invalid (nic se nespouští, jen jsonDecode)`

**Příprava:** Useknutý JSON obálky, bajty textu se značkou `<script>` a JSON s `NaN`.

**Požadovaný assert contract:** [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) u useknutého JSON a [`nacistJson`](../mobile/katalog-format.md#symbol-ef0a40756ef34345) u bajtů se značkou vyhodí `ChybaSouboruKatalogu` s kódem `json_invalid`; JSON s `NaN` vyhodí `ChybaSouboruKatalogu`.

**Meze:** U JSON s `NaN` se kód chyby nekontroluje. Že se nic nespouští, uvádí jen název. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-f172a30d9d70e260"></a>
#### 8.2 Neplatné UTF-8 skončí `json_invalid`

**ID:** `SYMBOL-f172a30d9d70e260` · **Volání `test`:** ř. 64 · **Callback:** `64–71` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `neplatné UTF-8 ⇒ json_invalid`

**Příprava:** Bajty `0xFF, 0xFE, 0x00`.

**Požadovaný assert contract:** [`nacistJson`](../mobile/katalog-format.md#symbol-ef0a40756ef34345) vyhodí `ChybaSouboruKatalogu` s kódem `json_invalid`.

**Meze:** Zkouší se jediná neplatná posloupnost. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-d7e096cb521615a6"></a>
#### 8.3 Soubor nad limit velikosti skončí `payload_too_large`

**ID:** `SYMBOL-d7e096cb521615a6` · **Volání `test`:** ř. 73 · **Callback:** `73–82` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `⭐ příliš velký soubor (> 1 MiB) ⇒ payload_too_large`

**Příprava:** Seznam mezer o délce `kMaxBajtu + 1`.

**Požadovaný assert contract:** [`nacistJson`](../mobile/katalog-format.md#symbol-ef0a40756ef34345) vyhodí `ChybaSouboruKatalogu` s kódem `payload_too_large`.

**Meze:** Že `kMaxBajtu` odpovídá 1 MiB, uvádí jen název; hodnotu konstanty test nečte. Přesně `kMaxBajtu` bajtů se nezkouší. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-94e9332773588bcc"></a>
#### 8.4 Odpověď chatu v bloku kódu `json` se přečte

**ID:** `SYMBOL-94e9332773588bcc` · **Volání `test`:** ř. 84 · **Callback:** `84–89` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** ```` odpověď chatu v bloku ```json … ``` se přečte ````

**Příprava:** JSON obálky z [`obalka`](#symbol-773696961dd75a3b) s jednou výchozí položkou z [`polozka`](#symbol-16f92ed5e0a7c5b7), obalený blokem kódu označeným `json`.

**Požadovaný assert contract:** [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) výsledku [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) vrátí 1 položku.

**Meze:** Text mimo blok se tu nezkouší. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-d84d3de2c5f4dfc4"></a>
#### 8.5 Neznámý klíč v obálce skončí `unknown_field`

**ID:** `SYMBOL-d84d3de2c5f4dfc4` · **Volání `test`:** ř. 91 · **Callback:** `91–100` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `⭐ neznámý klíč v obálce ⇒ unknown_field`

**Příprava:** Obálka z [`obalka`](#symbol-773696961dd75a3b) bez položek s navíc klíčem `script`.

**Požadovaný assert contract:** [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) vyhodí `ChybaSouboruKatalogu` s kódem `unknown_field` a detailem `script`.

**Meze:** Zkouší se jediný neznámý klíč. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-16287a36123549a7"></a>
#### 8.6 Špatný formát, verze nebo položky obálky

**ID:** `SYMBOL-16287a36123549a7` · **Volání `test`:** ř. 102 · **Callback:** `102–126` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `špatný format / verze / items`

**Příprava:** Obálky z [`obalka`](#symbol-773696961dd75a3b) s formátem `jiny`, s verzí `'1'`, `true`, 2 a `null`, s položkami `'x'` a místo obálky prázdný seznam.

**Požadovaný assert contract:** Formát `jiny` a položky `'x'` dají `format_invalid`, každá ze zkoušených verzí dá `version_unsupported` (důvod selhání uvádí verzi) a seznam místo obálky vyhodí `ChybaSouboruKatalogu`.

**Meze:** U seznamu místo obálky se kód chyby nekontroluje. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-59ada6a0607a4ee1"></a>
#### 8.7 501 položek skončí `too_many_items`, 500 projde

**ID:** `SYMBOL-59ada6a0607a4ee1` · **Volání `test`:** ř. 128 · **Callback:** `128–139` · **Skupina:** [`main.@group:1`](#symbol-64c67c6631b58807) · **Původní název:** `⭐ 501 položek ⇒ too_many_items; 500 projde`

**Příprava:** Výchozí položka z [`polozka`](#symbol-16f92ed5e0a7c5b7) zopakovaná 500krát a 501krát v obálce z [`obalka`](#symbol-773696961dd75a3b).

**Požadovaný assert contract:** Pro 500 vrátí [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) 500 položek; pro 501 vyhodí `ChybaSouboruKatalogu` s kódem `too_many_items` a detailem `501`.

**Meze:** Zkouší se jen hranice 500/501. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-98bd7070375c04f7"></a>
#### 8.8 Platná položka: hodnoty na porci, neznámé jsou `null`, ne 0

**ID:** `SYMBOL-98bd7070375c04f7` · **Volání `test`:** ř. 143 · **Callback:** `143–161` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `platná položka ⇒ hodnoty na porci, neznámé = null (⛔ ne 0)`

**Příprava:** Položka z [`polozka`](#symbol-16f92ed5e0a7c5b7) s názvem s okrajovými a zdvojenými mezerami, jednotkou `KS`, gramy porce 43, sacharidy 24,5 a tuky 0.

**Požadovaný assert contract:** [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) nevrátí chybu; název je `Rohlík bílý`, jednotka `ks`, sacharidy 24,5, tuky 0,0, kcal i bílkoviny `null`; `doJson()` má klíč `kcal` s hodnotou `null`.

**Meze:** Zkouší se jedna položka; jiné jednotky a vláknina se tu nekontrolují. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-a7dab7256462b487"></a>
#### 8.9 Neznámý klíč v položce skončí `unknown_field`

**ID:** `SYMBOL-a7dab7256462b487` · **Volání `test`:** ř. 163 · **Callback:** `163–168` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `⭐ neznámý klíč v položce ⇒ unknown_field`

**Příprava:** Položka z [`polozka`](#symbol-16f92ed5e0a7c5b7) s navíc klíčem `sugar_g`; chyba přes [`chyba`](#symbol-bea12984edd57073).

**Požadovaný assert contract:** Chyba je `ChybaPolozky('unknown_field', pole: 'sugar_g')`.

**Meze:** Zkouší se jediný neznámý klíč. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-5fe36f67c45d2ec3"></a>
#### 8.10 Chybí povinné pole

**ID:** `SYMBOL-5fe36f67c45d2ec3` · **Volání `test`:** ř. 170 · **Callback:** `170–176` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `chybí povinné pole`

**Příprava:** Položka z [`polozka`](#symbol-16f92ed5e0a7c5b7) s jednotkou `null`, mapa jen s názvem a jednotkou bez porce a text `'text'` místo mapy.

**Požadovaný assert contract:** Přes [`chyba`](#symbol-bea12984edd57073) vyjde `missing_field` s polem `unit`, pak `missing_field` s polem `portion`; [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) pro text dá `item_invalid`.

**Meze:** Chybějící název se nezkouší. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-5e388f09d3adec41"></a>
#### 8.11 Text, bool nebo text čísla místo čísla skončí `number_invalid`

**ID:** `SYMBOL-5e388f09d3adec41` · **Volání `test`:** ř. 178 · **Callback:** `178–185` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `⭐ text místo čísla, bool, jinak ⇒ number_invalid`

**Příprava:** Položky z [`polozka`](#symbol-16f92ed5e0a7c5b7) se sacharidy `'24'`, kcal `true` a porcí `'1'`.

**Požadovaný assert contract:** Chyby přes [`chyba`](#symbol-bea12984edd57073) jsou `number_invalid` s poli `carbs_g`, `kcal` a `portion`.

**Meze:** Ostatní číselná pole se nezkoušejí. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-fac7bea051b03542"></a>
#### 8.12 HTML, odkaz nebo řídicí znaky v názvu skončí `name_forbidden_chars`

**ID:** `SYMBOL-fac7bea051b03542` · **Volání `test`:** ř. 187 · **Callback:** `187–214` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `⭐ HTML / odkaz / řídicí znaky v názvu ⇒ name_forbidden_chars`

**Příprava:** Seznam 14 zakázaných názvů: značka HTML, entita a číselná entita, adresa `https://…`, `www.`, `javascript:`, `data:`, doména, znak nulové šířky (komentář ř. 197), přepis směru `\u202E` (ř. 198), tabulátor, nový řádek, znak `\u0000` a znak BOM; navíc název s osamělým náhradním znakem z JSON `\ud800`.

**Požadovaný assert contract:** Pro každý název vrátí [`chyba`](#symbol-bea12984edd57073) položky z [`polozka`](#symbol-16f92ed5e0a7c5b7) kód `name_forbidden_chars` (důvod selhání je název v JSON).

**Meze:** Výčet je pevný; jiné řídicí znaky nebo jiné zápisy adres se nezkoušejí. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-be4d65be84880733"></a>
#### 8.13 Běžné české názvy projdou

**ID:** `SYMBOL-be4d65be84880733` · **Volání `test`:** ř. 216 · **Callback:** `216–226` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `běžné české názvy projdou (diakritika, čísla, závorky, emoji)`

**Příprava:** Seznam 5 názvů s diakritikou, číslem, závorkami, pomlčkou a emoji.

**Požadovaný assert contract:** Pro každý název je chyba přes [`chyba`](#symbol-bea12984edd57073) položky z [`polozka`](#symbol-16f92ed5e0a7c5b7) `null`.

**Meze:** Zkouší se jen tyto názvy. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-f1d42bb89c08c13a"></a>
#### 8.14 Délka názvu 2–120 znaků se počítá ve znacích, ne v UTF-16

**ID:** `SYMBOL-f1d42bb89c08c13a` · **Volání `test`:** ř. 228 · **Callback:** `228–236` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `délka názvu 2–120 (počítá znaky, ne UTF-16)`

**Příprava:** Názvy `A`, samé mezery, 120 a 121 znaků `Č`, 60 emoji a číslo 5 místo textu; chyba přes [`chyba`](#symbol-bea12984edd57073) položky z [`polozka`](#symbol-16f92ed5e0a7c5b7).

**Požadovaný assert contract:** `A` dá `name_length`, samé mezery nějakou chybu, 120 znaků projde, 121 dá `name_length`, 60 emoji projde (120 jednotek UTF-16) a číslo dá `name_invalid`.

**Meze:** Dolní mez se zkouší jen jednoznakovým názvem `A`; název ze 2 znaků se nezkouší. U samých mezer se kód chyby nekontroluje. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-6b89047e8a3d8039"></a>
#### 8.15 Jednotka jen `g`, `ml`, `ks` nebo `porce`

**ID:** `SYMBOL-6b89047e8a3d8039` · **Volání `test`:** ř. 238 · **Callback:** `238–242` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `jednotka jen g/ml/ks/porce`

**Příprava:** Položky z [`polozka`](#symbol-16f92ed5e0a7c5b7) s jednotkou `kg`, číslem 3 a textem `Porce` s mezerou před i za.

**Požadovaný assert contract:** `kg` a 3 dají `unit_invalid`; `Porce` s mezerami projde (chyba `null`).

**Meze:** `g` a `ml` se tu výslovně nezkoušejí. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-dda97987cfa64b90"></a>
#### 8.16 Meze hodnot položky

**ID:** `SYMBOL-dda97987cfa64b90` · **Volání `test`:** ř. 244 · **Callback:** `244–251` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `meze (zrcadlo serveru)`

**Příprava:** Položky z [`polozka`](#symbol-16f92ed5e0a7c5b7) s porcí 0 a 2001, kcal 5001, sacharidy -1 a gramy porce 0 a 5001.

**Požadovaný assert contract:** Porce 0 a 2001 i gramy porce 5001 dají `out_of_range`; u kcal 5001, sacharidů -1 a gramů porce 0 je pole chyby `kcal`, `carbs_g` a `portion_grams`.

**Meze:** U kcal, sacharidů a nulových gramů se kód chyby nekontroluje, jen pole. Že meze zrcadlí server, uvádí jen název. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-c9385d605ad095b0"></a>
#### 8.17 Sacharidy nebo makra nad gramy porce se odmítnou

**ID:** `SYMBOL-c9385d605ad095b0` · **Volání `test`:** ř. 253 · **Callback:** `253–281` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `⭐ sacharidy / makra > gramy porce ⇒ odmítnuto`

**Příprava:** Položky z [`polozka`](#symbol-16f92ed5e0a7c5b7): 100 g se sacharidy 101; kus s gramy porce 43, sacharidy 30 a tuky 20; 100 ml se sacharidy 82; kus bez gramů se sacharidy 300; 100 g s gramy porce 120 a 104.

**Požadovaný assert contract:** Postupně `exceeds_portion_grams` s polem `carbs_g`, `macros_exceed_portion`, bez chyby, bez chyby, `portion_grams_mismatch` a bez chyby.

**Meze:** Hustotu 1,5 g/ml a toleranci ±5 % uvádějí jen komentáře (ř. 266, ř. 271); případ je nepočítá a hranice přesně nezkouší. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-c3f6db312ad7ac86"></a>
#### 8.18 Vzorový soubor z balíčku projde celý

**ID:** `SYMBOL-c3f6db312ad7ac86` · **Volání `test`:** ř. 283 · **Callback:** `284–294` · **Skupina:** [`main.@group:2`](#symbol-03d531bd027fa2e7) · **Původní název:** `vzorový soubor (asset = docs/tester1/katalog-vzor.json) projde celý`

**Příprava:** Text `assets/katalog/katalog-vzor.json` z pracovního adresáře `mobile`; [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) bez existujících názvů.

**Požadovaný assert contract:** Náhled má 5 řádků, všechny ve stavu `nova`, a poslední položka má bílkoviny `null`.

**Meze:** Soubor se čte za běhu a tato reference ho nečetla; shodu s `docs/tester1/katalog-vzor.json` uvádí jen název. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-b1fa8ce2ee552d7b"></a>
#### 8.19 Kcal nesedící s makry o víc než 25 % dá varování `kcal_nesedi`

**ID:** `SYMBOL-b1fa8ce2ee552d7b` · **Volání `test`:** ř. 302 · **Callback:** `302–321` · **Skupina:** [`main.@group:3`](#symbol-37dd9e40337fb6e1) · **Původní název:** `⭐ kcal nesedí s makry o víc než 25 % ⇒ kcal_nesedi`

**Příprava:** Položky z lokální funkce [`main.@group:3.p`](#symbol-b13997a0bc45db3d) s gramy porce 43, sacharidy 24,5, bílkovinami 4, tuky 1,3, vlákninou 1,2 a kcal 125, a bez vlákniny s kcal 400.

**Požadovaný assert contract:** U kcal 125 [`varovaniPolozky`](../mobile/katalog-format.md#symbol-354cac35ac5fc037) neobsahuje `kcal_nesedi`, u kcal 400 ho obsahuje.

**Meze:** Mez 25 % se nezkouší přímo; zkoušejí se jen tyto hodnoty. Výpočet 128,1 kcal z maker je jen komentář (ř. 303), případ ho nepočítá. Vazba: žlutá varování katalogu nemají vlastní CALC kartu; případ ověřuje jen přítomnost kódu varování.

<a id="symbol-a307d90f204ae803"></a>
#### 8.20 Kusy bez gramů a chybějící sacharidy dají varování

**ID:** `SYMBOL-a307d90f204ae803` · **Volání `test`:** ř. 323 · **Callback:** `323–330` · **Skupina:** [`main.@group:3`](#symbol-37dd9e40337fb6e1) · **Původní název:** `ks bez gramů ⇒ ks_bez_gramu; chybí sacharidy ⇒ chybi_sacharidy`

**Příprava:** Položka z [`main.@group:3.p`](#symbol-b13997a0bc45db3d) bez doplňkových klíčů a položka s gramy porce 50 a sacharidy 10.

**Požadovaný assert contract:** První má varování `ks_bez_gramu` i `chybi_sacharidy`; druhá žádné varování.

**Meze:** Jiná varování první položky se nevylučují. Vazba: žlutá varování katalogu nemají vlastní CALC kartu; případ ověřuje jen přítomnost kódu varování.

<a id="symbol-9c01cb175443c6fa"></a>
#### 8.21 Makra nad gramy porce a sacharidy skoro celé porce dají varování

**ID:** `SYMBOL-9c01cb175443c6fa` · **Volání `test`:** ř. 332 · **Callback:** `333–342` · **Skupina:** [`main.@group:3`](#symbol-37dd9e40337fb6e1) · **Původní název:** `makra (s vlákninou) nad gramy porce / sacharidy skoro celá porce`

**Příprava:** Položky v gramech z [`main.@group:3.p`](#symbol-b13997a0bc45db3d) (porce 100 g) se sacharidy 95 a vlákninou 10 a jen se sacharidy 95.

**Požadovaný assert contract:** První má varování `makra_nad_gramy`, druhá `sacharidy_skoro_cela_porce`.

**Meze:** Hranice varování se nezkoušejí. Vazba: žlutá varování katalogu nemají vlastní CALC kartu; případ ověřuje jen přítomnost kódu varování.

<a id="symbol-a80c4182b56ebbeb"></a>
#### 8.22 Náhled: nové zaškrtnuté, duplicity nezaškrtnuté, odmítnuté nejdou vybrat

**ID:** `SYMBOL-a80c4182b56ebbeb` · **Volání `test`:** ř. 355 · **Callback:** `355–386` · **Skupina:** [`main.@group:4`](#symbol-f12078d3e1035b3f) · **Původní název:** `⭐ nové zaškrtnuté, duplicity ne, odmítnuté nejdou vybrat`

**Příprava:** Obálka skupiny `doc` (6 položek) a [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) s existujícími názvy `Knedlík`, `Ryze`, `Chléb` a nesynchronizovaným názvem `Chléb`.

**Požadovaný assert contract:** Náhled má 6 řádků. Řádek 0 je `nova` a předvybraný; řádek 1 (`KNEDLÍK`) je `duplicita`, nepředvybraný, ale vybratelný, s existujícím názvem `Knedlík`; řádek 2 je `odmitnuta` s `name_forbidden_chars` a nejde vybrat; řádek 3 (`rohlík`) je `odmitnuta` s `ChybaPolozky('duplicate_in_file', pole: '1')`; řádek 4 (`Rýže` proti `Ryze`) je `nova`; řádek 5 je `odmitnuta` s `duplicate_unsynced`.

**Meze:** Hodnotu `1` v poli duplicity komentář ř. 376 vztahuje k „řádku 1“ s Rohlíkem (index 0); jinak její význam případ neověřuje. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-deac78c4763c272a"></a>
#### 8.23 Požadavek na server: jen vybrané, doplnění podle indexů v novém souboru

**ID:** `SYMBOL-deac78c4763c272a` · **Volání `test`:** ř. 388 · **Callback:** `389–409` · **Skupina:** [`main.@group:4`](#symbol-f12078d3e1035b3f) · **Původní název:** `⭐ požadavek na server: jen vybrané, doplnění = indexy v NOVÉM souboru, mapa na původní indexy`

**Příprava:** Náhled `doc` s existujícím názvem `Knedlík`; uživatel vybere indexy 0, 1, 2 a 5 (řádek 2 je odmítnutý).

**Požadovaný assert contract:** [`pozadavekImportu`](../mobile/katalog-format.md#symbol-3ff8fb1768500b64) má původní indexy `[0, 1, 5]`, doplnění `[1]`, položky s názvy `Rohlík`, `KNEDLÍK`, `Chléb`, formát `kFormatKatalogu` a verzi 1. Odeslaný soubor po zpětném JSON projde [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) a [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) bez chyby u každé položky.

**Meze:** Odmítnutý řádek se do požadavku nedostane; jiné kombinace výběru se nezkoušejí. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-553c3d8def01567f"></a>
#### 8.24 Souhrn po položkách přes celý soubor

**ID:** `SYMBOL-553c3d8def01567f` · **Volání `test`:** ř. 411 · **Callback:** `411–445` · **Skupina:** [`main.@group:4`](#symbol-f12078d3e1035b3f) · **Původní název:** `⭐ souhrn PO POLOŽKÁCH přes celý soubor (DK11 — nic nezmizí)`

**Příprava:** Náhled `doc` s existujícím `Knedlík`, požadavek s výběrem 0, 1 a 5; odpověď serveru: index 0 `created` a index 1 `filled` s doplněným `kcal` (komentář: pro Chléb server nic nevrátil).

**Požadovaný assert contract:** [`souhrnImportu`](../mobile/katalog-format.md#symbol-198388d7b275dcce) má indexy 0 až 5 se stavy `created`, `filled`, `rejected_local`, `rejected_local`, `not_selected` a `unknown`; řádek 1 má doplněné `kcal` a řádek 2 kód `name_forbidden_chars`. [`poctySouhrnu`](../mobile/katalog-format.md#symbol-22cfaf961f4d70bf): vytvořeno 1, doplněno 1, přeskočeno 1, odmítnuto 2 a nevíme 1.

**Meze:** Odpověď serveru je ručně sestavená; skutečný server se nevolá. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-8c07c1286e526eb1"></a>
#### 8.25 Nevybraná duplicita je „přeskočeno (duplicita)“

**ID:** `SYMBOL-8c07c1286e526eb1` · **Volání `test`:** ř. 447 · **Callback:** `447–456` · **Skupina:** [`main.@group:4`](#symbol-f12078d3e1035b3f) · **Původní název:** `nevybraná duplicita ⇒ „přeskočeno (duplicita)"`

**Příprava:** Náhled `doc` s existujícím `Knedlík`, prázdný výběr a prázdná odpověď serveru.

**Požadovaný assert contract:** Řádek 1 souhrnu z [`souhrnImportu`](../mobile/katalog-format.md#symbol-198388d7b275dcce) má stav `skipped_duplicate` a kód `duplicate_existing`.

**Meze:** Ostatní řádky souhrnu se nekontrolují. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-68e4d5d7729fdf40"></a>
#### 8.26 Odpověď serveru se přečte

**ID:** `SYMBOL-68e4d5d7729fdf40` · **Volání `test`:** ř. 458 · **Callback:** `458–472` · **Skupina:** [`main.@group:4`](#symbol-f12078d3e1035b3f) · **Původní název:** `odpověď serveru se přečte (index, stav, důvod)`

**Příprava:** Mapa odpovědi s indexem 2, stavem `rejected`, kódem `carbs_over_user_limit`, důvodem, polem `carbs_g` a prázdným seznamem doplněných polí.

**Požadovaný assert contract:** [`VysledekPolozky.zeServeru`](../mobile/katalog-format.md#symbol-3ab38fd869c76582) vrátí index 2, stav `rejected`, kód `carbs_over_user_limit` a pole `carbs_g`.

**Meze:** Název, důvod a doplněná pole se nekontrolují. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-c3d8412f2cff1432"></a>
#### 8.27 Název souboru exportu má tvar `glucobite-katalog-YYYY-MM-DD.json`

**ID:** `SYMBOL-c3d8412f2cff1432` · **Volání `test`:** ř. 476 · **Callback:** `476–484` · **Skupina:** [`main.@group:5`](#symbol-c09a90ba35127fd7) · **Původní název:** `⭐ název souboru exportu glucobite-katalog-YYYY-MM-DD.json`

**Příprava:** Čas 3. 9. 2026 23:59 a jména souborů `Katalog.JSON`, `katalog.txt` a `null`.

**Požadovaný assert contract:** [`nazevSouboruExportu`](../mobile/katalog-format.md#symbol-324fafdb73c261d0) vrátí `glucobite-katalog-2026-09-03.json`; [`jeJsonSoubor`](../mobile/katalog-format.md#symbol-6bef42e99c39ffba) je `true` jen pro `Katalog.JSON`.

**Meze:** Půlnoc a časová zóna se nezkoušejí. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-1725fd64d2eb6182"></a>
#### 8.28 Export ve formátu v1 jde znovu naimportovat

**ID:** `SYMBOL-1725fd64d2eb6182` · **Volání `test`:** ř. 486 · **Callback:** `486–510` · **Skupina:** [`main.@group:5`](#symbol-c09a90ba35127fd7) · **Původní název:** `export (formát v1) jde zpátky naimportovat`

**Příprava:** Mapa exportu s formátem, verzí 1, `exported_at` a jednou položkou `Rohlík` s neznámými hodnotami `null`; [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) s existujícím názvem `Rohlík`.

**Požadovaný assert contract:** Náhled má jediný řádek ve stavu `duplicita`.

**Meze:** Mapa je ručně sestavená; skutečný export aplikace se tu nevytváří. Vazba: import katalogu jídel nemá vlastní CALC kartu; případ ověřuje lokální validaci, náhled nebo souhrn importu.

<a id="symbol-ae1d27d0ddc0fdb6"></a>
#### 8.29 Prompt pro AI: formát v1, hodnoty na porci, nevymýšlet, neznámé `null`

**ID:** `SYMBOL-ae1d27d0ddc0fdb6` · **Volání `test`:** ř. 512 · **Callback:** `513–545` · **Skupina:** [`main.@group:5`](#symbol-c09a90ba35127fd7) · **Původní název:** `⭐ prompt: formát v1, hodnoty na porci, nevymýšlet, neznámé = null`

**Příprava:** Konstanta `kPromptProAi`; ukázka z ní vyříznutá mezi `UKÁZKA:` a `MOJE JÍDLA`.

**Požadovaný assert contract:** Prompt obsahuje `"format":"glucobite-meal-catalog"`, `"version":1`, `NA JEDNU PORCI`, `NIC NEVYMÝŠLEJ`, `napiš null — NIKDY 0`, `ověř` a v uvozovkách každý z 9 klíčů položky. Náhled ukázky z [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) má 3 řádky, všechny `nova`.

**Meze:** Textová kontrola konstanty; zda AI pokyny dodrží, se neověřuje. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-773696961dd75a3b"></a>
#### `obalka`

**ID:** `SYMBOL-773696961dd75a3b` · **Umístění:** `21–25` · **Role:** pomocná definice

Vrátí mapu obálky katalogu s formátem `glucobite-meal-catalog`, verzí 1 a předanými položkami. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 8.4, 8.5, 8.6, 8.7); dále registrace [`main.@group:4`](#symbol-f12078d3e1035b3f).

<a id="symbol-16f92ed5e0a7c5b7"></a>
#### `polozka`

**ID:** `SYMBOL-16f92ed5e0a7c5b7` · **Umístění:** `27–38` · **Role:** pomocná definice

Vrátí mapu položky s názvem (výchozí `Rohlík`), porcí (výchozí 1) a jednotkou (výchozí `ks`) a doplní předané navíc klíče. Podle výskytu jména ve zdroji ho používá 12 z 29 případů modulu (č. 8.4, 8.7, 8.8, 8.9, 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17); dále helper [`main.@group:3.p`](#symbol-b13997a0bc45db3d), registrace [`main.@group:4`](#symbol-f12078d3e1035b3f).

<a id="symbol-bea12984edd57073"></a>
#### `chyba`

**ID:** `SYMBOL-bea12984edd57073` · **Umístění:** `40` · **Role:** pomocná definice

Vrátí chybu z [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) pro předanou mapu (nebo `null`). Podle výskytu jména ve zdroji ho používá 9 z 29 případů modulu (č. 8.9, 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17).

<a id="symbol-81d2f77f08aa87b5"></a>
#### `main`

**ID:** `SYMBOL-81d2f77f08aa87b5` · **Umístění:** `42–547` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 5 skupin; volajícím je testovací framework.

<a id="symbol-64c67c6631b58807"></a>
#### `main.@group:1`

**ID:** `SYMBOL-64c67c6631b58807` · **Volání:** ř. 43 · **Umístění:** `43–140` · **Role:** registrační kořen

Skupina `obálka souboru (chyba = nic se neimportuje)` registruje 7 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7).

<a id="symbol-03d531bd027fa2e7"></a>
#### `main.@group:2`

**ID:** `SYMBOL-03d531bd027fa2e7` · **Volání:** ř. 142 · **Umístění:** `142–295` · **Role:** registrační kořen

Skupina `položka (odmítnutá jen ona, ostatní jedou dál)` registruje 11 případů (č. 8.8, 8.9, 8.10, 8.11, 8.12, 8.13, 8.14, 8.15, 8.16, 8.17, 8.18).

<a id="symbol-37dd9e40337fb6e1"></a>
#### `main.@group:3`

**ID:** `SYMBOL-37dd9e40337fb6e1` · **Volání:** ř. 297 · **Umístění:** `297–343` · **Role:** registrační kořen

Skupina `žlutá varování (neblokují)` registruje 3 případy (č. 8.19, 8.20, 8.21) a definuje lokální funkci [`main.@group:3.p`](#symbol-b13997a0bc45db3d).

<a id="symbol-b13997a0bc45db3d"></a>
#### `main.@group:3.p`

**ID:** `SYMBOL-b13997a0bc45db3d` · **Umístění:** `298–300` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-37dd9e40337fb6e1)

Lokální funkce skupiny: přes [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) vytvoří položku z [`polozka`](#symbol-16f92ed5e0a7c5b7) s danou jednotkou (výchozí `ks`), porcí 100 pro `g`, jinak 1, a s doplňkovými klíči a vrátí ji bez kontroly chyby (`!`). Podle výskytu jména ve zdroji ho používají 3 z 29 případů modulu (č. 8.19, 8.20, 8.21).

<a id="symbol-f12078d3e1035b3f"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f12078d3e1035b3f` · **Volání:** ř. 345 · **Umístění:** `345–473` · **Role:** registrační kořen

Skupina `náhled + duplicity` registruje 5 případů (č. 8.22, 8.23, 8.24, 8.25, 8.26). Na úrovni skupiny sestaví obálku `doc` z [`obalka`](#symbol-773696961dd75a3b) s 6 položkami z [`polozka`](#symbol-16f92ed5e0a7c5b7): `Rohlík`, `KNEDLÍK`, název se značkou HTML, `rohlík`, `Rýže` v gramech a `Chléb`.

<a id="symbol-c09a90ba35127fd7"></a>
#### `main.@group:5`

**ID:** `SYMBOL-c09a90ba35127fd7` · **Volání:** ř. 475 · **Umístění:** `475–546` · **Role:** registrační kořen

Skupina `export + prompt` registruje 3 případy (č. 8.27, 8.28, 8.29).

## Modul 9: `katalog_prompt_odhad_2026_10_11_test.dart`

**Zdroj:** `mobile/test/core/nutrition/katalog_prompt_odhad_2026_10_11_test.dart`

Případy volají stejné funkce formátu katalogu jako předchozí modul nad mapami z [`_obalka`](#symbol-5f60733731fa4242) a [`_polozka`](#symbol-dc258f6507500e65); očekávanou chybu souboru popisuje [`_chybaKod`](#symbol-6d8062d104e4da0c). Proměnná `_json` (ř. 43) je JSON obálky s jednou položkou a nemá vlastní identitu. Hlavička souboru (ř. 1–15) jmenuje body úpravy promptu a stav před ní („Dnes spadne“); je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-e6eaa9fd4beaa558"></a>
#### 9.1 Prompt chce odpověď jedním blokem kódu `json`

**ID:** `SYMBOL-e6eaa9fd4beaa558` · **Volání `test`:** ř. 51 · **Callback:** `51–54` · **Skupina:** [`main.@group:1`](#symbol-e93e48709f182b55) · **Původní název:** `⭐ prompt_chce_blok_kodu_json_2026_10_11`

**Příprava:** Konstanta `kPromptProAi`.

**Požadovaný assert contract:** Prompt obsahuje větu o odpovědi jedním blokem kódu označeným `json` a text `mimo blok nic nepiš`.

**Meze:** Textová kontrola; tlačítko kopírování v chatu z hlavičky se nezkouší. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-de2755c73354e0a2"></a>
#### 9.2 Prompt chce odhad označit v názvu

**ID:** `SYMBOL-de2755c73354e0a2` · **Volání `test`:** ř. 56 · **Callback:** `56–64` · **Skupina:** [`main.@group:1`](#symbol-e93e48709f182b55) · **Původní název:** `⭐ prompt_odhad_oznacit_v_nazvu_2026_10_11`

**Příprava:** Konstanta `kPromptProAi`.

**Požadovaný assert contract:** Prompt obsahuje `ODHADNI`, `připiš " (odhad)"`, `přednostně ověř`, `napiš null — NIKDY 0` a `Žádné další klíče`.

**Meze:** Textová kontrola konstanty. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-546134dff7cf9f24"></a>
#### 9.3 Ukázka v promptu projde a odhad má varování

**ID:** `SYMBOL-546134dff7cf9f24` · **Volání `test`:** ř. 66 · **Callback:** `66–82` · **Skupina:** [`main.@group:1`](#symbol-e93e48709f182b55) · **Původní název:** `⭐ ukazka_v_promptu_projde_a_odhad_ma_varovani_2026_10_11`

**Příprava:** Ukázka vyříznutá z `kPromptProAi` mezi `UKÁZKA:` a `MOJE JÍDLA`.

**Požadovaný assert contract:** Ukázka po odříznutí úvodních mezer začíná blokem kódu `json`; náhled z [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) má 3 řádky `nova`, poslední má název ze souboru `Jablko (odhad)` a varování `odhad_ai`, první ho nemá.

**Meze:** Prostřední řádek se nekontroluje. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-8c3562eebcfc5fd4"></a>
#### 9.4 Blok `json` s textem před a za se přečte

**ID:** `SYMBOL-8c3562eebcfc5fd4` · **Volání `test`:** ř. 86 · **Callback:** `86–90` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ blok_json_s_textem_pred_a_za_se_precte_2026_10_11`

**Příprava:** Věta, blok kódu `json` s `_json` a věta za blokem.

**Požadovaný assert contract:** [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) výsledku [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) vrátí 1 položku.

**Meze:** Zkouší se jedna podoba okolního textu. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-2da3950af3ce1fd7"></a>
#### 9.5 Blok bez označení jazyka se přečte

**ID:** `SYMBOL-2da3950af3ce1fd7` · **Volání `test`:** ř. 92 · **Callback:** `92–98` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ blok_bez_jazyka_se_precte_2026_10_11`

**Příprava:** Blok kódu bez jazyka s `_json`, samostatně a s úvodním `Výsledek:`.

**Požadovaný assert contract:** Pro každou z těchto podob vrátí [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) výsledku [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) 1 položku.

**Meze:** Blok s jiným označením jazyka se nezkouší. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-251289c9ce96fbf2"></a>
#### 9.6 Více bloků se odmítne, pokud nejsou výslovně povolené

**ID:** `SYMBOL-251289c9ce96fbf2` · **Volání `test`:** ř. 100 · **Callback:** `100–117` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ vice_bloku_bere_se_prvni_2026_10_11`

**Příprava:** Text s bloky `json` za sebou: první s `_json`, druhý s položkami `A1` a `A2`.

**Požadovaný assert contract:** [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) bez parametru vyhodí `ChybaSouboruKatalogu` s kódem `multiple_code_blocks`; s `povolitViceBloku: true` vrátí [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) 1 položku.

**Meze:** Název „bere se první“ popisuje dřívější chování; komentář ř. 103–105 uvádí vědomou změnu z 19. 10. 2026. Že se při povolení vezme právě první blok, dokládá jen počet 1 položky (první blok má 1 položku, druhý 2). Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-1a986a546f044948"></a>
#### 9.7 JSON bez bloku uprostřed věty a neuzavřený blok se přečtou

**ID:** `SYMBOL-1a986a546f044948` · **Volání `test`:** ř. 119 · **Callback:** `119–126` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ json_bez_bloku_s_vetou_okolo_se_precte_2026_10_11`

**Příprava:** Text `Zde: … Hotovo.` s `_json` uprostřed a blok `json` bez koncových značek.

**Požadovaný assert contract:** Pro každou z těchto podob vrátí [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) výsledku [`nacistJsonText`](../mobile/katalog-format.md#symbol-957a7d2214177769) 1 položku.

**Meze:** Jiné rozbité podoby bloku se nezkoušejí. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-61d861fe5a7bcca8"></a>
#### 9.8 Zlý JSON v bloku dál skončí `json_invalid`

**ID:** `SYMBOL-61d861fe5a7bcca8` · **Volání `test`:** ř. 128 · **Callback:** `128–145` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ zly_json_v_bloku_dal_json_invalid_2026_10_11`

**Příprava:** Blok s useknutým JSON, blok s `NaN`, věta bez JSON a platný blok následovaný `kMaxBajtu` mezerami.

**Požadovaný assert contract:** Useknutý JSON, `NaN` i věta bez JSON dají přes [`_chybaKod`](#symbol-6d8062d104e4da0c) `json_invalid`, platný blok s mezerami `payload_too_large` (komentář: velikost se hlídá na celém vloženém textu).

**Meze:** Hodnota `kMaxBajtu` se nečte. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-6f79e41164923ce5"></a>
#### 9.9 Validace beze změny: neznámý klíč v bloku se odmítne

**ID:** `SYMBOL-6f79e41164923ce5` · **Volání `test`:** ř. 147 · **Callback:** `147–167` · **Skupina:** [`main.@group:2`](#symbol-7a774110d54e24fb) · **Původní název:** `⭐ validace_beze_zmeny_neznamy_klic_v_bloku_odmitnut_2026_10_11`

**Příprava:** Soubor v bloku `json` s položkou s navíc klíčem `poznamka` a položkou `Chléb (odhad)`; zvlášť obálka s navíc klíčem `note`.

**Požadovaný assert contract:** Náhled z [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14): první řádek `odmitnuta` s `unknown_field`, poslední `nova`. [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) obálky s `note` vyhodí přes [`_chybaKod`](#symbol-6d8062d104e4da0c) `unknown_field`.

**Meze:** Varování odhadu u druhé položky se tu nekontroluje. Vazba: případ ověřuje text promptu pro AI nebo čtení vložené odpovědi chatu; nejde o výpočet.

<a id="symbol-227576e6683cf00f"></a>
#### 9.10 Název s „(odhad)“ na konci dá žluté varování

**ID:** `SYMBOL-227576e6683cf00f` · **Volání `test`:** ř. 174 · **Callback:** `174–183` · **Skupina:** [`main.@group:3`](#symbol-ec9600f25513e268) · **Původní název:** `⭐ nazev_s_odhad_ma_zlute_varovani_2026_10_11`

**Příprava:** Položky z lokální funkce [`main.@group:3.p`](#symbol-f12607c5464b63e2) s různými názvy.

**Požadovaný assert contract:** [`varovaniPolozky`](../mobile/katalog-format.md#symbol-354cac35ac5fc037) obsahuje `odhad_ai` pro `Guláš domácí (odhad)`, `Guláš (ODHAD)` a `Guláš ( odhad )`; je prázdné pro `Guláš domácí` a pro `Odhad (odhad) chléb`. [`jeOdhadAi`](../mobile/katalog-format.md#symbol-427d3df52450576a) je `true` pro `Rohlík (odhad)` a `false` pro `Rohlík`.

**Meze:** Zkouší se jen tyto názvy. Vazba: žlutá varování katalogu nemají vlastní CALC kartu; případ ověřuje jen přítomnost kódu varování.

<a id="symbol-28c964e32f9f70b5"></a>
#### 9.11 Odhad neblokuje a řádek zůstane předvybraný

**ID:** `SYMBOL-28c964e32f9f70b5` · **Volání `test`:** ř. 185 · **Callback:** `185–196` · **Skupina:** [`main.@group:3`](#symbol-ec9600f25513e268) · **Původní název:** `⭐ odhad_neblokuje_vychozi_zaskrtnuto_2026_10_11`

**Příprava:** Obálka z [`_obalka`](#symbol-5f60733731fa4242) s položkou `Guláš (odhad)` z [`_polozka`](#symbol-dc258f6507500e65); [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) bez existujících názvů.

**Požadovaný assert contract:** Jediný řádek je `nova`, předvybraný, s varováním přesně `['odhad_ai']`, sacharidy 10 a nezměněným názvem.

**Meze:** Ostatní hodnoty položky se nekontrolují. Vazba: žlutá varování katalogu nemají vlastní CALC kartu; případ ověřuje jen přítomnost kódu varování.

### Vlastní pomocné definice a registrace

<a id="symbol-5f60733731fa4242"></a>
#### `_obalka`

**ID:** `SYMBOL-5f60733731fa4242` · **Umístění:** `24–28` · **Role:** pomocná definice

Vrátí mapu obálky katalogu s formátem `glucobite-meal-catalog`, verzí 1 a předanými položkami. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 9.6, 9.9, 9.11); dále deklarace modulu na ř. 43.

<a id="symbol-dc258f6507500e65"></a>
#### `_polozka`

**ID:** `SYMBOL-dc258f6507500e65` · **Umístění:** `30–41` · **Role:** pomocná definice

Vrátí mapu položky se zadaným názvem, porcí 1 ks, gramy porce 50, sacharidy 10 a předanými navíc klíči. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 9.6, 9.9, 9.11); dále helper [`main.@group:3.p`](#symbol-f12607c5464b63e2), deklarace modulu na ř. 43.

<a id="symbol-6d8062d104e4da0c"></a>
#### `_chybaKod`

**ID:** `SYMBOL-6d8062d104e4da0c` · **Umístění:** `45–47` · **Role:** pomocná definice

Matcher `throwsA` na `ChybaSouboruKatalogu` se zadaným kódem. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 9.8, 9.9).

<a id="symbol-abe65f57895fd1a8"></a>
#### `main`

**ID:** `SYMBOL-abe65f57895fd1a8` · **Umístění:** `49–198` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-e93e48709f182b55"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e93e48709f182b55` · **Volání:** ř. 50 · **Umístění:** `50–83` · **Role:** registrační kořen

Skupina `prompt pro AI` registruje 3 případy (č. 9.1, 9.2, 9.3).

<a id="symbol-7a774110d54e24fb"></a>
#### `main.@group:2`

**ID:** `SYMBOL-7a774110d54e24fb` · **Volání:** ř. 85 · **Umístění:** `85–168` · **Role:** registrační kořen

Skupina `vložení odpovědi chatu` registruje 6 případů (č. 9.4, 9.5, 9.6, 9.7, 9.8, 9.9).

<a id="symbol-ec9600f25513e268"></a>
#### `main.@group:3`

**ID:** `SYMBOL-ec9600f25513e268` · **Volání:** ř. 170 · **Umístění:** `170–197` · **Role:** registrační kořen

Skupina `varování odhad_ai` registruje 2 případy (č. 9.10, 9.11) a definuje lokální funkci [`main.@group:3.p`](#symbol-f12607c5464b63e2).

<a id="symbol-f12607c5464b63e2"></a>
#### `main.@group:3.p`

**ID:** `SYMBOL-f12607c5464b63e2` · **Umístění:** `171–172` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-ec9600f25513e268)

Lokální funkce skupiny: vrátí položku z [`overitPolozku`](../mobile/katalog-format.md#symbol-97c1ec0ba6ac30c2) nad mapou z [`_polozka`](#symbol-dc258f6507500e65) se zadaným názvem, bez kontroly chyby (`!`). Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 9.10).

## Modul 10: `vyziva_snimek_den_2026_09_29_test.dart`

**Zdroj:** `mobile/test/core/nutrition/vyziva_snimek_den_2026_09_29_test.dart`

Případy volají funkce nutričního jádra a karty výživy dne nad daty z [`jidlo`](#symbol-ce10800126ada801) a [`zaznam`](#symbol-d2810e2a63069d55); skupina [`main.@group:2`](#symbol-f64f4a5f905d0fb9) používá skutečný `MealEventRepositoryImpl` nad databází v paměti. Konstanta `_t` (ř. 31) je čas 29. 9. 2026 12:00 bez vlastní identity. Hlavička souboru (ř. 1–9) shrnuje body úpravy a stav před ní („Dnes spadne“); je to historická poznámka.

### Dohledatelné test cases

<a id="symbol-8964b7da9ba6644f"></a>
#### 10.1 Snímek za 2 ks: hodnoty dvojnásobné, neznámé `null`, nula zůstane nulou

**ID:** `SYMBOL-8964b7da9ba6644f` · **Volání `test`:** ř. 94 · **Callback:** `94–105` · **Skupina:** [`main.@group:1`](#symbol-fb93de407d6caf85) · **Původní název:** `⭐ 2 ks ⇒ hodnoty ×2; neznámé zůstanou null, 0 zůstane 0`

**Příprava:** Jídlo z [`jidlo`](#symbol-ce10800126ada801) s výchozími hodnotami katalogu za kus (vláknina neznámá, tuky nulové); snědeno 2 ks.

**Požadovaný assert contract:** [`snimekZKatalogu`](../mobile/vyziva-jadro.md#symbol-cea6b8d83afb048f) dá sacharidy 49 g, 250 kcal, bílkoviny 8 g, tuky 0,0 g a vlákninu `null`.

**Meze:** Zaokrouhlení se tu nezkouší; hodnoty vycházejí celé. Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-a7c36df76387434c"></a>
#### 10.2 Jiná jednotka než v katalogu dá „nevím“

**ID:** `SYMBOL-a7c36df76387434c` · **Volání `test`:** ř. 107 · **Callback:** `107–119` · **Skupina:** [`main.@group:1`](#symbol-fb93de407d6caf85) · **Původní název:** `⭐ jiná jednotka (ks × g) ⇒ nevím (⛔ nehádá se)`

**Příprava:** Jídlo z [`jidlo`](#symbol-ce10800126ada801) v kusech; snědeno 80 g, pak 2 jednotky `KS` s mezerou před i za (velká písmena).

**Požadovaný assert contract:** Pro gramy je snímek prázdný ([`NutritionValues.jePrazdne`](../mobile/vyziva-jadro.md#symbol-fffb4f140df78424)); pro `KS` s mezerami je 250 kcal.

**Meze:** Že porovnání jednotek odpovídá serveru, uvádí jen důvod aserce. Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-e0da6b21e8370bea"></a>
#### 10.3 Bez katalogu nebo s nulovou porcí katalogu dá „nevím“

**ID:** `SYMBOL-e0da6b21e8370bea` · **Volání `test`:** ř. 121 · **Callback:** `121–131` · **Skupina:** [`main.@group:1`](#symbol-fb93de407d6caf85) · **Původní název:** `bez katalogu / porce ≤ 0 ⇒ nevím`

**Příprava:** Jídlo `null` a jídlo z [`jidlo`](#symbol-ce10800126ada801) s výchozí porcí 0; snědeno 1 ks.

**Požadovaný assert contract:** Snímek z [`snimekZKatalogu`](../mobile/vyziva-jadro.md#symbol-cea6b8d83afb048f) je v každém z těchto vstupů prázdný.

**Meze:** Záporná porce z názvu se nezkouší, jen nula. Nulová snědená porce také ne. Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-4b3dd4d4679eaed2"></a>
#### 10.4 Payload pro server má 5 klíčů výživy a neznámé jsou `null`

**ID:** `SYMBOL-4b3dd4d4679eaed2` · **Volání `test`:** ř. 133 · **Callback:** `133–144` · **Skupina:** [`main.@group:1`](#symbol-fb93de407d6caf85) · **Původní název:** `payload pro server: všech 5 najednou, null = nevím`

**Příprava:** Snímek za 1 ks jídla z [`jidlo`](#symbol-ce10800126ada801).

**Požadovaný assert contract:** Klíče [`NutritionValues.doPayloadu`](../mobile/vyziva-jadro.md#symbol-531a21c465812da2) jsou v pořadí `nutrition_carbs_g`, `nutrition_kcal`, `nutrition_protein_g`, `nutrition_fat_g` a `nutrition_fiber_g` a vláknina je `null`.

**Meze:** Hodnoty ostatních klíčů se nekontrolují. Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-d502c4a50559a20f"></a>
#### 10.5 Zápis jídla uloží snímek za snědené množství a pozdější oprava katalogu ho nezmění

**ID:** `SYMBOL-d502c4a50559a20f` · **Volání `test`:** ř. 159 · **Callback:** `160–196` · **Skupina:** [`main.@group:2`](#symbol-f64f4a5f905d0fb9) · **Původní název:** `2 ks rohlíku ⇒ snímek za 2 ks; pozdější oprava katalogu historii nepřepíše`

**Příprava:** Databáze v paměti ze `setUp`; v katalogu `Rohlík` (1 ks: sacharidy 24,5 g, 125 kcal, tuky 1,3 g). `MealEventRepositoryImpl.addMealEvent` zapíše 2 ks; pak se v katalogu změní kcal na 999.

**Požadovaný assert contract:** Uložená událost má sacharidy 49 g, 250 kcal, tuky 2,6 g a bílkoviny i vlákninu `null`. Ve frontě synchronizace je jediný záznam s `localUuid` události.

**Meze:** Že zápis jde přes QuickAdd, uvádí jen název skupiny; případ volá repozitář přímo. Databáze je v paměti. Vazba: [CALC-NUTRITION-SNAPSHOT](../../medicina/vyziva-snimky.md).

<a id="symbol-e0485b9ca41d1901"></a>
#### 10.6 Výživa potraviny na porci 50 g včetně vlákniny

**ID:** `SYMBOL-e0485b9ca41d1901` · **Volání `test`:** ř. 210 · **Callback:** `210–221` · **Skupina:** [`main.@group:3`](#symbol-e3c4b1b9b96be934) · **Původní název:** `⭐ výživa na porci 50 g včetně vlákniny; neznámé = null`

**Příprava:** Potravina skupiny `potravina` (na 100 g: sacharidy 57 g, tuky 3 g, bílkoviny 9 g, 290 kcal, vláknina 3 g) a potravina bez čárového kódu jen se sacharidy 10 g na 100 g.

**Požadovaný assert contract:** [`vyzivaPotravinyNaPorci`](../mobile/karta-potraviny.md#symbol-7a783f8326b04702) pro 50 g dá sacharidy 28,5 g, 145 kcal, bílkoviny 4,5 g, tuky 1,5 g a vlákninu 1,5 g; pro potravinu bez kcal na 100 g jsou kcal `null`. [`zdrojPolozkyZDb`](../mobile/karta-potraviny.md#symbol-e91621ae938df4b0) je `barcode`, respektive `food_db`.

**Meze:** Důvod u vlákniny („dnes se vláknina zahodí“, ř. 216) popisuje stav před opravou; aserce požaduje 1,5 g. Vazba: výživa potraviny z databáze potravin patří ke kartě potraviny, ne ke kartě nutričního snímku; případ ověřuje přepočet na porci nebo cache.

<a id="symbol-76f3f849af91b688"></a>
#### 10.7 Cache potravin v telefonu vlákninu uloží a vrátí

**ID:** `SYMBOL-76f3f849af91b688` · **Volání `test`:** ř. 223 · **Callback:** `223–235` · **Skupina:** [`main.@group:3`](#symbol-e3c4b1b9b96be934) · **Původní název:** `⭐ cache telefonu vlákninu uloží a vrátí (offline karta)`

**Příprava:** Databáze v paměti uklizená v `addTearDown`; do tabulky cache se vloží `potravinaDoCache(potravina)`.

**Požadovaný assert contract:** Načtený řádek má vlákninu 3 g na 100 g a `potravinaZCache` z něj také.

**Meze:** Ostatní pole řádku cache se nekontrolují. Vazba: výživa potraviny z databáze potravin patří ke kartě potraviny, ne ke kartě nutričního snímku; případ ověřuje přepočet na porci nebo cache.

<a id="symbol-d338b908b35f05c6"></a>
#### 10.8 Den s neúplnými údaji: „nejméně“ a počet bez údaje, ne přesný součet

**ID:** `SYMBOL-d338b908b35f05c6` · **Volání `test`:** ř. 239 · **Callback:** `240–261` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `⭐ 2 jídla, jedno bez kcal ⇒ „nejméně" + 1 bez údaje, ne přesný součet`

**Příprava:** Záznamy z [`zaznam`](#symbol-d2810e2a63069d55): první úplný (300 kcal, sacharidy 40 g, bílkoviny 10 g, tuky 5 g, vláknina 2 g), druhý jen se sacharidy 20 g, třetí smazaný s 500 kcal; den 29. 9. 2026.

**Požadovaný assert contract:** [`vyzivaDneZeZaznamu`](../mobile/vyziva-jadro.md#symbol-ddc0df06918e9f17): 2 jídla, 1 úplné, den neúplný; kcal součet 300, známých 1, neznámých 1; sacharidy 60 g a úplné; zdroj `telefon`. [`radekZiviny`](../mobile/karta-vyzivy-dne.md#symbol-647cb73e8c7655e9) pro kcal: stav `nejmene`, hodnota 300, bez údaje 1; pro sacharidy `presne`.

**Meze:** Bílkoviny, tuky a vláknina dne se nekontrolují. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-9088f9cda4382864"></a>
#### 10.9 Nic známého je „nevím“, ne 0; prázdný den nemá jídlo

**ID:** `SYMBOL-9088f9cda4382864` · **Volání `test`:** ř. 263 · **Callback:** `263–269` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `⭐ nic známého ⇒ „nevím", ⛔ ne 0; prázdný den ⇒ žádné jídlo`

**Příprava:** Záznam z [`zaznam`](#symbol-d2810e2a63069d55) bez hodnot a prázdný seznam záznamů.

**Požadovaný assert contract:** U prvního je kcal součet `null` a řádek `nevime`; u prázdného dne je řádek kcal `zadneJidlo`.

**Meze:** Zkouší se jen kcal. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-d41c4de465cfbf0b"></a>
#### 10.10 Text řádku živiny: „nejméně 300 kcal · 1 bez údaje“

**ID:** `SYMBOL-d41c4de465cfbf0b` · **Volání `test`:** ř. 271 · **Callback:** `271–282` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `texty řádku: „nejméně 300 kcal · 1 bez údaje"`

**Příprava:** Česká lokalizace; součty `SoucetZiviny` 300/1/1, 1234,4/2/0 a `null`/0/2.

**Požadovaný assert contract:** [`textRadkuZiviny`](../mobile/karta-vyzivy-dne.md#symbol-485478cd0c507bae) pro částečný součet obsahuje `nejméně 300 kcal` a `1 bez údaje`; přesný součet dá `1234 kcal`; neznámý v gramech začíná `nevím` a neobsahuje `0 g`.

**Meze:** Zaokrouhlení se zkouší jen hodnotou 1234,4. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-1924c37de13c94f7"></a>
#### 10.11 Odpověď serveru se přečte, nečitelná vyhodí výjimku

**ID:** `SYMBOL-1924c37de13c94f7` · **Volání `test`:** ř. 284 · **Callback:** `284–307` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `odpověď serveru se přečte; nečitelná ⇒ výjimka (⛔ ne nuly)`

**Příprava:** Mapa odpovědi dne 29. 9. 2026 s počty a součty živin (bílkoviny neznámé) a prázdná mapa.

**Požadovaný assert contract:** [`VyzivaDne.zeServeru`](../mobile/vyziva-jadro.md#symbol-bfa2cdcc548fe6cd) dá zdroj `server`, kcal 300 a bílkoviny `null` s řádkem `nevime`; prázdná mapa vyhodí `FormatException`.

**Meze:** Ostatní pole odpovědi se nekontrolují. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-13af35d47e735d65"></a>
#### 10.12 Zdroj dne je server, jinak dopočet z telefonu

**ID:** `SYMBOL-13af35d47e735d65` · **Volání `test`:** ř. 309 · **Callback:** `310–348` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `⭐ zdroj: server; neodeslané jídlo v telefonu nebo chyba serveru ⇒ dopočet z telefonu`

**Příprava:** Připravený den ze serveru s nulovým počtem jídel; lokální funkce [`main.@group:4.@test:5.server`](#symbol-4b2ce8c6fb45998c) ho vrací a počítá volání. [`nacistVyzivuDne`](../mobile/karta-vyzivy-dne.md#symbol-7560ade6dca44dd0) se volá ve variantách `a`, `b` a `c`.

**Požadovaný assert contract:** Varianta `a` (záznam s `serverId`) má zdroj `server`; varianta `b` (záznam bez `serverId`, 100 kcal) má zdroj `telefon` a kcal 100 a počítadlo serveru je pak 1; varianta `c` (server vyhodí výjimku, záznam s 50 kcal) má zdroj `telefon` a kcal 50.

**Meze:** Z počítadla plyne jen, že ve variantě `b` se server nevolal. Které podmínky přesně rozhodují o zdroji, test dál nepopisuje. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-02a12c0485543ec4"></a>
#### 10.13 Hranice dne podle kalendářního data

**ID:** `SYMBOL-02a12c0485543ec4` · **Volání `test`:** ř. 350 · **Callback:** `350–355` · **Skupina:** [`main.@group:4`](#symbol-ea54e12e3369b149) · **Původní název:** `hranice dne přes kalendářní datum (i přes změnu času)`

**Příprava:** Čas 25. 10. 2026 15:00 a čas 5. 3. 2026 23:00.

**Požadovaný assert contract:** [`hraniceDne`](../mobile/vyziva-jadro.md#symbol-c16c6d4a9bcf6f4e) dá začátek 25. 10. a konec 26. 10. 2026 o půlnoci; [`datumProServer`](../mobile/vyziva-jadro.md#symbol-2a6ed8f900ff304e) dá `2026-03-05`.

**Meze:** Změna času je jen v názvu; případ porovnává místní `DateTime` v časové zóně prostředí běhu, kterou nenastavuje. Vazba: [CALC-NUTRITION-DAY](../../medicina/vyziva-snimky.md).

<a id="symbol-0be24c7eaf1320f9"></a>
#### 10.14 Šipka zpět posune den, do budoucna nejde

**ID:** `SYMBOL-0be24c7eaf1320f9` · **Volání `test`:** ř. 359 · **Callback:** `359–371` · **Skupina:** [`main.@group:5`](#symbol-b36e920ceee29196) · **Původní název:** `⭐ ← o den zpět, → do budoucna nejde`

**Příprava:** „Dnes“ je 29. 9. 2026 10:00; česká lokalizace.

**Požadovaný assert contract:** `posunDne` o -1 z 29. 9. dá 28. 9. a z 1. 9. dá 31. 8.; o +1 z 29. 9. zůstane 29. 9. `popisDne` dá `Dnes`, `Včera` a `1. 9. 2026`.

**Meze:** Posun o více dní se nezkouší. Vazba: posun zobrazeného dne je ovládání obrazovky; nejde o výpočet výživy.

<a id="symbol-28254c173ffe4cba"></a>
#### 10.15 Vstupy karty dávky jsou stejné s makry i bez nich

**ID:** `SYMBOL-28254c173ffe4cba` · **Volání `test`:** ř. 388 · **Callback:** `388–399` · **Skupina:** [`main.@group:6`](#symbol-3303fef88885777b) · **Původní název:** `⭐ vstupy karty dávky jsou stejné s makry i bez nich`

**Příprava:** Pro 3 texty porce `1`, `0,5` a `2` jídlo z lokální funkce [`main.@group:6.m`](#symbol-0295271b6538bae5) (pizza, sacharidy 80 g) bez maker a s kcal 5000 a bílkovinami, tuky a vlákninou po 2000.

**Požadovaný assert contract:** Výsledky [`vstupyKartyDavky`](../mobile/rychle-pridani.md#symbol-926a7fb1acd27549) se shodují v porci, gramech sacharidů a příznaku bez sacharidů.

**Meze:** Porovnávají se jen vstupy karty dávky; výpočet dávky se nevolá a tato reference ho nehodnotí. Vazba: případ jen ověřuje, že vstupy karty dávky a vyjmenované soubory nečtou makra; výpočet dávky se nevolá ani nehodnotí.

<a id="symbol-e1337383e4a0aed2"></a>
#### 10.16 Statická pojistka: výpočet dávky a karta návrhu nečtou makra ani snímek výživy

**ID:** `SYMBOL-e1337383e4a0aed2` · **Volání `test`:** ř. 401 · **Callback:** `402–423` · **Skupina:** [`main.@group:6`](#symbol-3303fef88885777b) · **Původní název:** `⭐ statická pojistka: výpočet dávky a karta návrhu nečtou makra ani snímek výživy`

**Příprava:** Vzor zakázaných jmen (kcal, bílkoviny, tuky, vláknina, gramy porce, pole snímku, `NutritionValues`, `snimekZKatalogu`) a 5 souborů v `lib/` relativně k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** Každý soubor existuje a jeho text vzoru neodpovídá.

**Meze:** Textová kontrola vyjmenovaných souborů včetně komentářů; jiné soubory výpočtu dávky ani nepřímé čtení přes jiné moduly nezachytí. Vazba: případ jen ověřuje, že vstupy karty dávky a vyjmenované soubory nečtou makra; výpočet dávky se nevolá ani nehodnotí.

### Vlastní pomocné definice a registrace

<a id="symbol-ce10800126ada801"></a>
#### `jidlo`

**ID:** `SYMBOL-ce10800126ada801` · **Umístění:** `33–56` · **Role:** pomocná definice

Vrátí řádek katalogu `MealsTableData` `Rohlík` s id 1, výchozí porcí 1 a jednotkou `ks`, sacharidy 24,5, kcal 125, bílkovinami 4, tuky 0 a neznámou vlákninou (vše lze přepsat); časy jsou `_t`. Podle výskytu jména ve zdroji ho používají 4 z 16 případů modulu (č. 10.1, 10.2, 10.3, 10.4).

<a id="symbol-d2810e2a63069d55"></a>
#### `zaznam`

**ID:** `SYMBOL-d2810e2a63069d55` · **Umístění:** `58–87` · **Role:** pomocná definice

Vrátí řádek události jídla `MealEventRow` se zadaným lokálním id, `localUuid` z id, `serverId` (výchozí 1), porcí 1 ks, časem `_t`, příznakem smazání, stavem `synced` a zadanými nutričními hodnotami. Podle výskytu jména ve zdroji ho používají 3 z 16 případů modulu (č. 10.8, 10.9, 10.12).

<a id="symbol-4b6fa398ef7d4225"></a>
#### `main`

**ID:** `SYMBOL-4b6fa398ef7d4225` · **Umístění:** `89–425` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací binding Flutteru a vypne varování drift o více databázích. Lokální `void main()` registruje 6 skupin; volajícím je testovací framework.

<a id="symbol-fb93de407d6caf85"></a>
#### `main.@group:1`

**ID:** `SYMBOL-fb93de407d6caf85` · **Volání:** ř. 93 · **Umístění:** `93–145` · **Role:** registrační kořen

Skupina `snímek z katalogu (zrcadlo serveru snapshot_from_catalog)` registruje 4 případy (č. 10.1, 10.2, 10.3, 10.4).

<a id="symbol-f64f4a5f905d0fb9"></a>
#### `main.@group:2`

**ID:** `SYMBOL-f64f4a5f905d0fb9` · **Volání:** ř. 147 · **Umístění:** `147–197` · **Role:** registrační kořen

Skupina `⭐ zápis jídla (QuickAdd → repozitář) uloží snímek` registruje `setUp`, `tearDown` a 1 případ (č. 10.5). Deklaruje pozdě inicializovanou databázi `db`.

<a id="symbol-c9419f377b7db7d4"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-c9419f377b7db7d4` · **Volání:** ř. 149 · **Umístění:** `149–156` · **Role:** registrační kořen

Před každým případem skupiny založí `AppDatabase.forTesting` nad databází v paměti se synchronním zavíráním proudů.

<a id="symbol-bec187e6dbd04e4c"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-bec187e6dbd04e4c` · **Volání:** ř. 157 · **Umístění:** `157` · **Role:** registrační kořen

Po každém případu skupiny databázi zavře.

<a id="symbol-e3c4b1b9b96be934"></a>
#### `main.@group:3`

**ID:** `SYMBOL-e3c4b1b9b96be934` · **Volání:** ř. 199 · **Umístění:** `199–236` · **Role:** registrační kořen

Skupina `T1-11: Open Food Facts / USDA ⇒ makra se ⛔ nezahodí` registruje 2 případy (č. 10.6, 10.7). Na úrovni skupiny deklaruje konstantní potravinu `potravina` s čárovým kódem a hodnotami na 100 g (sacharidy 57, tuky 3, bílkoviny 9, 290 kcal, vláknina 3).

<a id="symbol-ea54e12e3369b149"></a>
#### `main.@group:4`

**ID:** `SYMBOL-ea54e12e3369b149` · **Volání:** ř. 238 · **Umístění:** `238–356` · **Role:** registrační kořen

Skupina `denní souhrn — neúplná data (DK11)` registruje 6 případů (č. 10.8, 10.9, 10.10, 10.11, 10.12, 10.13).

<a id="symbol-4b2ce8c6fb45998c"></a>
#### `main.@group:4.@test:5.server`

**ID:** `SYMBOL-4b2ce8c6fb45998c` · **Umístění:** `317–320` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:4.@test:5`](#symbol-13af35d47e735d65)

Lokální funkce případu 10.12: zvýší počítadlo `serverVolan` a vrátí připravený den `ze`. Případ ji předává jako `zeServeru` na ř. 325 a ř. 333.

<a id="symbol-b36e920ceee29196"></a>
#### `main.@group:5`

**ID:** `SYMBOL-b36e920ceee29196` · **Volání:** ř. 358 · **Umístění:** `358–372` · **Role:** registrační kořen

Skupina `rozsah „Den" — posun šipkami` registruje 1 případ (č. 10.14).

<a id="symbol-3303fef88885777b"></a>
#### `main.@group:6`

**ID:** `SYMBOL-3303fef88885777b` · **Volání:** ř. 374 · **Umístění:** `374–424` · **Role:** registrační kořen

Skupina `⛔ makra NEOVLIVNÍ návrh dávky` registruje 2 případy (č. 10.15, 10.16) a definuje lokální funkci [`main.@group:6.m`](#symbol-0295271b6538bae5).

<a id="symbol-0295271b6538bae5"></a>
#### `main.@group:6.m`

**ID:** `SYMBOL-0295271b6538bae5` · **Umístění:** `375–386` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:6`](#symbol-3303fef88885777b)

Lokální funkce skupiny: vrátí `MealEntity` `Pizza` s porcí 1 ks, sacharidy 80 a volitelnými kcal, bílkovinami, tuky a vlákninou. Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 10.15).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující identita. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-5a3830d17c777b76"></a>`SYMBOL-5a3830d17c777b76` · 34 | `main.@group:1.@test:1.@precistAUkliditFotku:1`, čtecí funkce předaná `precistAUkliditFotku` | [případ 1.1 `main.@group:1.@test:1`](#symbol-817ee69977bd2e06) | Asynchronně vrátí `bajty`. |
| <a id="symbol-1799c877c3dcd0c2"></a>`SYMBOL-1799c877c3dcd0c2` · 35 | `main.@group:1.@test:1.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.1 `main.@group:1.@test:1`](#symbol-817ee69977bd2e06) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-65b76e985236a593"></a>`SYMBOL-65b76e985236a593` · 36 | `main.@group:1.@test:1.@smazat:1`, parametr `smazat` | [případ 1.1 `main.@group:1.@test:1`](#symbol-817ee69977bd2e06) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-769c209608fb9c09"></a>`SYMBOL-769c209608fb9c09` · 48 | `main.@group:1.@test:2.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.2 `main.@group:1.@test:2`](#symbol-dba2580de7d5c0fd) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-663adae6aa08773e"></a>`SYMBOL-663adae6aa08773e` · 49 | `main.@group:1.@test:2.@smazat:1`, parametr `smazat` | [případ 1.2 `main.@group:1.@test:2`](#symbol-dba2580de7d5c0fd) | Nedělá nic. |
| <a id="symbol-f920ebc03d351bc7"></a>`SYMBOL-f920ebc03d351bc7` · 61 | `main.@group:1.@test:3.@precistAUkliditFotku:1`, čtecí funkce předaná `precistAUkliditFotku` | [případ 1.3 `main.@group:1.@test:3`](#symbol-8c3205c483939086) | Asynchronně vrátí `bajty`. |
| <a id="symbol-14b5b530193d0f8b"></a>`SYMBOL-14b5b530193d0f8b` · 62 | `main.@group:1.@test:3.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.3 `main.@group:1.@test:3`](#symbol-8c3205c483939086) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-09ef778d2cd8e8fc"></a>`SYMBOL-09ef778d2cd8e8fc` · 63 | `main.@group:1.@test:3.@smazat:1`, parametr `smazat` | [případ 1.3 `main.@group:1.@test:3`](#symbol-8c3205c483939086) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-f9055cce8b9a5a61"></a>`SYMBOL-f9055cce8b9a5a61` · 81 | `main.@group:1.@test:4.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.4 `main.@group:1.@test:4`](#symbol-cdf0bc783cff6ea1) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-ed9e0dd0e7f15c91"></a>`SYMBOL-ed9e0dd0e7f15c91` · 82 | `main.@group:1.@test:4.@smazat:1`, parametr `smazat` | [případ 1.4 `main.@group:1.@test:4`](#symbol-cdf0bc783cff6ea1) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-f319362ec02fed3d"></a>`SYMBOL-f319362ec02fed3d` · 95 | `main.@group:1.@test:5.@precistAUkliditFotku:1`, čtecí funkce předaná `precistAUkliditFotku` | [případ 1.5 `main.@group:1.@test:5`](#symbol-815812b18084e1bf) | Asynchronně vrátí `bajty`. |
| <a id="symbol-aa81bf9f9404ce18"></a>`SYMBOL-aa81bf9f9404ce18` · 96 | `main.@group:1.@test:5.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.5 `main.@group:1.@test:5`](#symbol-815812b18084e1bf) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-da7861090cfa3f53"></a>`SYMBOL-da7861090cfa3f53` · 97 | `main.@group:1.@test:5.@smazat:1`, parametr `smazat` | [případ 1.5 `main.@group:1.@test:5`](#symbol-815812b18084e1bf) | Vyhodí `FileSystemException`. |
| <a id="symbol-1457fd7c558e4569"></a>`SYMBOL-1457fd7c558e4569` · 108 | `main.@group:1.@test:6.@precistAUkliditFotku:1`, čtecí funkce předaná `precistAUkliditFotku` | [případ 1.6 `main.@group:1.@test:6`](#symbol-b0f86ebd916b4d14) | Asynchronně vrátí `bajty`. |
| <a id="symbol-2d18756c1ef1b324"></a>`SYMBOL-2d18756c1ef1b324` · 109 | `main.@group:1.@test:6.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.6 `main.@group:1.@test:6`](#symbol-b0f86ebd916b4d14) | Vyhodí `StateError`. |
| <a id="symbol-f9438b30ce23b1ee"></a>`SYMBOL-f9438b30ce23b1ee` · 110 | `main.@group:1.@test:6.@smazat:1`, parametr `smazat` | [případ 1.6 `main.@group:1.@test:6`](#symbol-b0f86ebd916b4d14) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-137953fefd208aba"></a>`SYMBOL-137953fefd208aba` · 117 | `main.@group:1.@test:6.@docasnaSlozka:2`, parametr `docasnaSlozka` | [případ 1.6 `main.@group:1.@test:6`](#symbol-b0f86ebd916b4d14) | Asynchronně vrátí `null`. |
| <a id="symbol-7235eedef84721a5"></a>`SYMBOL-7235eedef84721a5` · 118 | `main.@group:1.@test:6.@smazat:2`, parametr `smazat` | [případ 1.6 `main.@group:1.@test:6`](#symbol-b0f86ebd916b4d14) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-67b2fbb30fe99766"></a>`SYMBOL-67b2fbb30fe99766` · 130 | `main.@group:1.@test:7.@precistAUkliditFotku:1`, čtecí funkce předaná `precistAUkliditFotku` | [případ 1.7 `main.@group:1.@test:7`](#symbol-e3fe12ed2bd99cbc) | Vyhodí `FileSystemException`. |
| <a id="symbol-fec24e09d0190e96"></a>`SYMBOL-fec24e09d0190e96` · 131 | `main.@group:1.@test:7.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.7 `main.@group:1.@test:7`](#symbol-e3fe12ed2bd99cbc) | Asynchronně vrátí cestu `cache`. |
| <a id="symbol-afa18669764a6fd0"></a>`SYMBOL-afa18669764a6fd0` · 132 | `main.@group:1.@test:7.@smazat:1`, parametr `smazat` | [případ 1.7 `main.@group:1.@test:7`](#symbol-e3fe12ed2bd99cbc) | Přidá předanou cestu do `smazane`. |
| <a id="symbol-5359ce0a02b3b4bf"></a>`SYMBOL-5359ce0a02b3b4bf` · 161 | `main.@group:2.@test:1.@docasnaSlozka:1`, parametr `docasnaSlozka` | [případ 1.8 `main.@group:2.@test:1`](#symbol-3ca7857549c9e2c4) | Asynchronně vrátí cestu adresáře `cache` ve stromu `koren`. |
| <a id="symbol-d841865b4f4f33f8"></a>`SYMBOL-d841865b4f4f33f8` · 171 | `main.@group:2.@test:1.@docasnaSlozka:2`, parametr `docasnaSlozka` | [případ 1.8 `main.@group:2.@test:1`](#symbol-3ca7857549c9e2c4) | Asynchronně vrátí cestu adresáře `cache` ve stromu `koren`. |
| <a id="symbol-9cbde5655a5a8d2a"></a>`SYMBOL-9cbde5655a5a8d2a` · 16 | `_chyba.@having:1`, výběr `having` | [helper `_chyba`](#symbol-415979e455045bd6) | Z chyby vezme `duvod`. |
| <a id="symbol-20cf07749520053b"></a>`SYMBOL-20cf07749520053b` · 112 | `main.@test:6.@having:1`, výběr `having` | [případ 2.6 `main.@test:6`](#symbol-cb10c59b2136e4b5) | Z chyby vezme `duvod`. |
| <a id="symbol-5873df44f1949eeb"></a>`SYMBOL-5873df44f1949eeb` · 113 | `main.@test:6.@having:2`, výběr `having` | [případ 2.6 `main.@test:6`](#symbol-cb10c59b2136e4b5) | Z chyby vezme `kod`. |
| <a id="symbol-a0701d9835f87cd3"></a>`SYMBOL-a0701d9835f87cd3` · 25 | `_chyba.@having:1`, výběr `having` | [helper `_chyba`](#symbol-3155b8501185cf5c) | Z chyby vezme `duvod`. |
| <a id="symbol-48226a300d6e1acf"></a>`SYMBOL-48226a300d6e1acf` · 50 | `main.sluzba.@cekej:1`, parametr `cekej` | [helper `main.sluzba`](#symbol-5c228f9d4825f820) | Přidá požadovanou délku čekání do `cekani` místo skutečného čekání. |
| <a id="symbol-c939394fe3acbd65"></a>`SYMBOL-c939394fe3acbd65` · 51 | `main.sluzba.@noveHostId:1`, parametr `noveHostId` | [helper `main.sluzba`](#symbol-5c228f9d4825f820) | Vrátí pevné syntetické `ext_agent_host_id`. |
| <a id="symbol-2a36268c60f983dd"></a>`SYMBOL-2a36268c60f983dd` · 185–188 | `main.@group:1.@test:7.@callback:1`, přiřazení `prohlizec.dotaz` | [případ 4.7 `main.@group:1.@test:7`](#symbol-df6f84d8064dc188) | Pro adresu přihlášení vrátí dotaz s `error` `access_denied` a state převzatým z adresy. |
| <a id="symbol-344df351ce29866e"></a>`SYMBOL-344df351ce29866e` · 201 | `main.@group:1.@test:8.@otevritProhlizec:1`, parametr `otevritProhlizec` | [případ 4.8 `main.@group:1.@test:8`](#symbol-7784ce325861a38a) | Asynchronně vrátí `false`. |
| <a id="symbol-47e9b008747b1fae"></a>`SYMBOL-47e9b008747b1fae` · 393–396 | `main.@group:4.@test:2.@callback:1`, přiřazení `prohlizec.dotaz` | [případ 4.24 `main.@group:4.@test:2`](#symbol-cc3a4e48852170ed) | Pro adresu přihlášení vrátí dotaz s `error` `access_denied` a state převzatým z adresy. |
| <a id="symbol-12bdba653273b9cb"></a>`SYMBOL-12bdba653273b9cb` · 27 | `main.@test:1.@callback:1`, náhrada `debugPrint` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Přidá zprávu (nebo prázdný text) do seznamu `log`. |
| <a id="symbol-213d01e7a08be60a"></a>`SYMBOL-213d01e7a08be60a` · 28 | `main.@test:1.@addTearDown:1`, úklid `addTearDown` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Vrátí původní `debugPrint`. |
| <a id="symbol-bb9e089db25dde05"></a>`SYMBOL-bb9e089db25dde05` · 37 | `main.@test:1.@cekej:1`, parametr `cekej` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Nedělá nic. |
| <a id="symbol-befcedca8d837fb2"></a>`SYMBOL-befcedca8d837fb2` · 63–66 | `main.@test:1.@callback:2`, přiřazení `prohlizec.dotaz` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Vrátí dotaz s cizím syntetickým kódem a cizím state. |
| <a id="symbol-04ba8b00b4f998e5"></a>`SYMBOL-04ba8b00b4f998e5` · 77 | `main.@test:1.@map:1`, projekce `map` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Z adresy přihlášení vezme parametry dotazu. |
| <a id="symbol-832fb11e78ad0600"></a>`SYMBOL-832fb11e78ad0600` · 78 | `main.@test:1.@map:2`, projekce `map` | [případ 5.1 `main.@test:1`](#symbol-4e8483300ac56519) | Z tokenového požadavku vezme pole těla formuláře. |
| <a id="symbol-4f844f1e4f9dc7cd"></a>`SYMBOL-4f844f1e4f9dc7cd` · 30 | `main.@group:1.@setUpAll:1.@map:1`, projekce `map` | [registrace `main.@group:1.@setUpAll:1`](#symbol-be2c681067c2cdb2) | Ořízne konec řádku. |
| <a id="symbol-b11ebb10bf3feb49"></a>`SYMBOL-b11ebb10bf3feb49` · 34 | `main.@group:1.@setUpAll:1.@firstWhere:1`, podmínka `firstWhere` | [registrace `main.@group:1.@setUpAll:1`](#symbol-be2c681067c2cdb2) | Platí pro řádek, který odpovídá `^version:\s*\S` (klíč bez odsazení). |
| <a id="symbol-12c0f97accf24f81"></a>`SYMBOL-12c0f97accf24f81` · 35 | `main.@group:1.@setUpAll:1.@orElse:1`, náhrada `orElse` | [registrace `main.@group:1.@setUpAll:1`](#symbol-be2c681067c2cdb2) | Když se řádek nenajde, vrátí prázdný text. |
| <a id="symbol-89a35ebda83188e4"></a>`SYMBOL-89a35ebda83188e4` · 46 | `main.@group:1.@test:1.@expect:1`, closure předaná `expect` | [případ 8.1 `main.@group:1.@test:1`](#symbol-08945011a8453fd6) | Zavolá `nacistJsonText` s useknutým JSON obálky. |
| <a id="symbol-6e3f6437498ad240"></a>`SYMBOL-6e3f6437498ad240` · 48 | `main.@group:1.@test:1.@having:1`, výběr `having` | [případ 8.1 `main.@group:1.@test:1`](#symbol-08945011a8453fd6) | Z chyby vezme `kod`. |
| <a id="symbol-e9603d73ae6cc008"></a>`SYMBOL-e9603d73ae6cc008` · 52 | `main.@group:1.@test:1.@expect:2`, closure předaná `expect` | [případ 8.1 `main.@group:1.@test:1`](#symbol-08945011a8453fd6) | Zavolá `nacistJson` s bajty textu se značkou `script`. |
| <a id="symbol-d3284039575df50c"></a>`SYMBOL-d3284039575df50c` · 54 | `main.@group:1.@test:1.@having:2`, výběr `having` | [případ 8.1 `main.@group:1.@test:1`](#symbol-08945011a8453fd6) | Z chyby vezme `kod`. |
| <a id="symbol-5d08fdea184cab8e"></a>`SYMBOL-5d08fdea184cab8e` · 59 | `main.@group:1.@test:1.@expect:3`, closure předaná `expect` | [případ 8.1 `main.@group:1.@test:1`](#symbol-08945011a8453fd6) | Zavolá `nacistJsonText` s JSON obsahujícím `NaN`. |
| <a id="symbol-0f40272f01933cf3"></a>`SYMBOL-0f40272f01933cf3` · 66 | `main.@group:1.@test:2.@expect:1`, closure předaná `expect` | [případ 8.2 `main.@group:1.@test:2`](#symbol-f172a30d9d70e260) | Zavolá `nacistJson` s neplatnými bajty UTF-8. |
| <a id="symbol-63c91c346b822429"></a>`SYMBOL-63c91c346b822429` · 68 | `main.@group:1.@test:2.@having:1`, výběr `having` | [případ 8.2 `main.@group:1.@test:2`](#symbol-f172a30d9d70e260) | Z chyby vezme `kod`. |
| <a id="symbol-737480bd24697f10"></a>`SYMBOL-737480bd24697f10` · 76 | `main.@group:1.@test:3.@expect:1`, closure předaná `expect` | [případ 8.3 `main.@group:1.@test:3`](#symbol-d7e096cb521615a6) | Zavolá `nacistJson` s příliš velkým seznamem bajtů. |
| <a id="symbol-f6629e64522ae535"></a>`SYMBOL-f6629e64522ae535` · 79 | `main.@group:1.@test:3.@having:1`, výběr `having` | [případ 8.3 `main.@group:1.@test:3`](#symbol-d7e096cb521615a6) | Z chyby vezme `kod`. |
| <a id="symbol-7727ad4d7bc76d53"></a>`SYMBOL-7727ad4d7bc76d53` · 93 | `main.@group:1.@test:5.@expect:1`, closure předaná `expect` | [případ 8.5 `main.@group:1.@test:5`](#symbol-d84d3de2c5f4dfc4) | Zavolá `overitObalku` s obálkou s neznámým klíčem. |
| <a id="symbol-ed092a94d8c4adcf"></a>`SYMBOL-ed092a94d8c4adcf` · 96 | `main.@group:1.@test:5.@having:1`, výběr `having` | [případ 8.5 `main.@group:1.@test:5`](#symbol-d84d3de2c5f4dfc4) | Z chyby vezme `kod`. |
| <a id="symbol-9604f04f1d4a0796"></a>`SYMBOL-9604f04f1d4a0796` · 97 | `main.@group:1.@test:5.@having:2`, výběr `having` | [případ 8.5 `main.@group:1.@test:5`](#symbol-d84d3de2c5f4dfc4) | Z chyby vezme `detail`. |
| <a id="symbol-d5878208686a1a91"></a>`SYMBOL-d5878208686a1a91` · 104 | `main.@group:1.@test:6.@expect:1`, closure předaná `expect` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Zavolá `overitObalku` s formátem `jiny`. |
| <a id="symbol-563cd72bde94ff70"></a>`SYMBOL-563cd72bde94ff70` · 106 | `main.@group:1.@test:6.@having:1`, výběr `having` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Z chyby vezme `kod`. |
| <a id="symbol-2c4dd3f4b015b132"></a>`SYMBOL-2c4dd3f4b015b132` · 111 | `main.@group:1.@test:6.@expect:2`, closure předaná `expect` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | V cyklu zavolá `overitObalku` se zkoušenou verzí. |
| <a id="symbol-47659312942ecf4d"></a>`SYMBOL-47659312942ecf4d` · 114 | `main.@group:1.@test:6.@having:2`, výběr `having` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Z chyby vezme `kod`. |
| <a id="symbol-d1fec139e967b486"></a>`SYMBOL-d1fec139e967b486` · 120 | `main.@group:1.@test:6.@expect:3`, closure předaná `expect` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Zavolá `overitObalku` s položkami jako textem. |
| <a id="symbol-0485cfa27d80acdf"></a>`SYMBOL-0485cfa27d80acdf` · 122 | `main.@group:1.@test:6.@having:3`, výběr `having` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Z chyby vezme `kod`. |
| <a id="symbol-389b378475c1ffad"></a>`SYMBOL-389b378475c1ffad` · 125 | `main.@group:1.@test:6.@expect:4`, closure předaná `expect` | [případ 8.6 `main.@group:1.@test:6`](#symbol-16287a36123549a7) | Zavolá `overitObalku` s prázdným seznamem místo obálky. |
| <a id="symbol-478dc0b1a6389a1e"></a>`SYMBOL-478dc0b1a6389a1e` · 132 | `main.@group:1.@test:7.@expect:1`, closure předaná `expect` | [případ 8.7 `main.@group:1.@test:7`](#symbol-59ada6a0607a4ee1) | Zavolá `overitObalku` s obálkou nad limit položek. |
| <a id="symbol-cf20c83c8acc0f2a"></a>`SYMBOL-cf20c83c8acc0f2a` · 135 | `main.@group:1.@test:7.@having:1`, výběr `having` | [případ 8.7 `main.@group:1.@test:7`](#symbol-59ada6a0607a4ee1) | Z chyby vezme `kod`. |
| <a id="symbol-731d79b7c5996d84"></a>`SYMBOL-731d79b7c5996d84` · 136 | `main.@group:1.@test:7.@having:2`, výběr `having` | [případ 8.7 `main.@group:1.@test:7`](#symbol-59ada6a0607a4ee1) | Z chyby vezme `detail`. |
| <a id="symbol-d271435faa18e358"></a>`SYMBOL-d271435faa18e358` · 291 | `main.@group:2.@test:11.@every:1`, podmínka `every` | [případ 8.18 `main.@group:2.@test:11`](#symbol-c3f6db312ad7ac86) | Platí, když je stav řádku `nova`. |
| <a id="symbol-f9221dfbd71ae63f"></a>`SYMBOL-f9221dfbd71ae63f` · 400 | `main.@group:4.@test:2.@map:1`, projekce `map` | [případ 8.23 `main.@group:4.@test:2`](#symbol-deac78c4763c272a) | Z položky odeslaného souboru vezme `name`. |
| <a id="symbol-d1d4274c33bb860c"></a>`SYMBOL-d1d4274c33bb860c` · 406 | `main.@group:4.@test:2.@map:2`, projekce `map` | [případ 8.23 `main.@group:4.@test:2`](#symbol-deac78c4763c272a) | Pro položku vrátí chybu z `overitPolozku`. |
| <a id="symbol-b50e0b9a9733dea2"></a>`SYMBOL-b50e0b9a9733dea2` · 428 | `main.@group:4.@test:3.@map:1`, projekce `map` | [případ 8.24 `main.@group:4.@test:3`](#symbol-553c3d8def01567f) | Z řádku souhrnu vezme index. |
| <a id="symbol-49d5807e71972f43"></a>`SYMBOL-49d5807e71972f43` · 429 | `main.@group:4.@test:3.@map:2`, projekce `map` | [případ 8.24 `main.@group:4.@test:3`](#symbol-553c3d8def01567f) | Z řádku souhrnu vezme stav. |
| <a id="symbol-bc15763c819cc231"></a>`SYMBOL-bc15763c819cc231` · 544 | `main.@group:5.@test:3.@every:1`, podmínka `every` | [případ 8.29 `main.@group:5.@test:3`](#symbol-ae1d27d0ddc0fdb6) | Platí, když je stav řádku `nova`. |
| <a id="symbol-51fc7ed5d23fea85"></a>`SYMBOL-51fc7ed5d23fea85` · 46 | `_chybaKod.@having:1`, výběr `having` | [helper `_chybaKod`](#symbol-6d8062d104e4da0c) | Z chyby vezme `kod`. |
| <a id="symbol-8cc6ad05d9a4628c"></a>`SYMBOL-8cc6ad05d9a4628c` · 78 | `main.@group:1.@test:3.@every:1`, podmínka `every` | [případ 9.3 `main.@group:1.@test:3`](#symbol-546134dff7cf9f24) | Platí, když je stav řádku `nova`. |
| <a id="symbol-26f87cccb3edba04"></a>`SYMBOL-26f87cccb3edba04` · 107 | `main.@group:2.@test:3.@expect:1`, closure předaná `expect` | [případ 9.6 `main.@group:2.@test:3`](#symbol-251289c9ce96fbf2) | Zavolá `nacistJsonText` s textem s více bloky bez povolení. |
| <a id="symbol-7df69d3067f7aa05"></a>`SYMBOL-7df69d3067f7aa05` · 110 | `main.@group:2.@test:3.@having:1`, výběr `having` | [případ 9.6 `main.@group:2.@test:3`](#symbol-251289c9ce96fbf2) | Z chyby vezme `kod`. |
| <a id="symbol-760da1f0db60a358"></a>`SYMBOL-760da1f0db60a358` · 131 | `main.@group:2.@test:5.@expect:1`, closure předaná `expect` | [případ 9.8 `main.@group:2.@test:5`](#symbol-61d861fe5a7bcca8) | Zavolá `nacistJsonText` s blokem s useknutým JSON. |
| <a id="symbol-c8d6b9ac10dbd3cf"></a>`SYMBOL-c8d6b9ac10dbd3cf` · 133 | `main.@group:2.@test:5.@expect:2`, closure předaná `expect` | [případ 9.8 `main.@group:2.@test:5`](#symbol-61d861fe5a7bcca8) | Zavolá `nacistJsonText` s blokem s `NaN`. |
| <a id="symbol-ebbf6d6a7eb70dc7"></a>`SYMBOL-ebbf6d6a7eb70dc7` · 137 | `main.@group:2.@test:5.@expect:3`, closure předaná `expect` | [případ 9.8 `main.@group:2.@test:5`](#symbol-61d861fe5a7bcca8) | Zavolá `nacistJsonText` s větou bez JSON. |
| <a id="symbol-7f80ef857d3b5a34"></a>`SYMBOL-7f80ef857d3b5a34` · 142 | `main.@group:2.@test:5.@expect:4`, closure předaná `expect` | [případ 9.8 `main.@group:2.@test:5`](#symbol-61d861fe5a7bcca8) | Zavolá `nacistJsonText` s blokem a mezerami nad limit. |
| <a id="symbol-e21d6f9099c89f82"></a>`SYMBOL-e21d6f9099c89f82` · 164 | `main.@group:2.@test:6.@expect:1`, closure předaná `expect` | [případ 9.9 `main.@group:2.@test:6`](#symbol-6f79e41164923ce5) | Zavolá `overitObalku` nad obálkou s klíčem `note` načtenou z bloku. |
| <a id="symbol-be3595ed1183d10b"></a>`SYMBOL-be3595ed1183d10b` · 304 | `main.@group:4.@test:4.@expect:1`, closure předaná `expect` | [případ 10.11 `main.@group:4.@test:4`](#symbol-1924c37de13c94f7) | Zavolá `VyzivaDne.zeServeru` s prázdnou mapou. |
| <a id="symbol-b6f0b238e50c91e6"></a>`SYMBOL-b6f0b238e50c91e6` · 326 | `main.@group:4.@test:5.@zTelefonu:1`, parametr `zTelefonu` | [případ 10.12 `main.@group:4.@test:5`](#symbol-13af35d47e735d65) | Asynchronně vrátí záznam z `zaznam` se 100 kcal a výchozím `serverId`. |
| <a id="symbol-bb5160d607af99d9"></a>`SYMBOL-bb5160d607af99d9` · 334 | `main.@group:4.@test:5.@zTelefonu:2`, parametr `zTelefonu` | [případ 10.12 `main.@group:4.@test:5`](#symbol-13af35d47e735d65) | Asynchronně vrátí záznam se 100 kcal bez `serverId`. |
| <a id="symbol-24b73e486dbe1631"></a>`SYMBOL-24b73e486dbe1631` · 343 | `main.@group:4.@test:5.@zeServeru:1`, parametr `zeServeru` | [případ 10.12 `main.@group:4.@test:5`](#symbol-13af35d47e735d65) | Vyhodí výjimku `offline`. |
| <a id="symbol-bf804f4fe3f67cc2"></a>`SYMBOL-bf804f4fe3f67cc2` · 344 | `main.@group:4.@test:5.@zTelefonu:3`, parametr `zTelefonu` | [případ 10.12 `main.@group:4.@test:5`](#symbol-13af35d47e735d65) | Asynchronně vrátí záznam s 50 kcal. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“, „vždy“, „hned“ nebo „navždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností zápisu ve zdrojovém souboru, ne jeho během; meze to uvádějí. Hlavičky a komentáře o incidentech, auditech, rozhodnutích a stavu před opravou („Dnes: …“, „dnes spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347` (testy shodné s `472c9978d`) a u všech deseti souborů se shodují se zmrazeným pinem. Přiřazení všech 265 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `pubspec.yaml`, `assets/fonts/*`, `assets/katalog/katalog-vzor.json`, soubory v `lib/` (menu, výpočet dávky a karta návrhu) a skutečnou databázi. Sdílený testový pomocník `siwc_pomocnik.dart` se znovu nečetl; odkazy vedou na jeho přijatou referenci. Produkční moduly a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
