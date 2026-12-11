# Testy mobilu: kontext zařízení, redakce telemetrie, Health Connect, odstranění Juggluco a životnost senzoru z LibreLinkUp

**Vlastník oblasti:** vývoj / testy mobilních služeb: kontext zařízení a redakce diagnostické telemetrie, Health Connect (souběh volání a pojistka po pádu, nula kroků, selhané čtení, spánek, deduplikace zdrojů, přenos v popředí a oprávnění), odstranění mostu Juggluco a délka životnosti senzoru hlášená LibreLinkUpem.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`. Obrázkové značky z názvů testů, komentářů a řetězců kódu jsou v citacích na této stránce vynechané; kde značka otazníku stála místo slova, je nahrazená slovem „nevíme“ v lomených závorkách ⟨nevíme⟩.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/services/device_context_test.dart` | `da61796f6071823a9f15f0be267612d5202d1200a48b783636a90f05ed955a7c` | 150 |
| `mobile/test/core/services/error_telemetry_redaction_test.dart` | `00f6ed5eccb5c095f23f068919e1df0da685905139e8693a2ecf303f08b94843` | 124 |
| `mobile/test/core/services/health_connect_2026_09_2x_test.dart` | `9c5f9f277f1adbc95ed2fdebe8ced7b5a60d3861c0960ca9fd2bbbcc1f3a96e1` | 440 |
| `mobile/test/core/services/health_connect_cteni_selhalo_pa_p2_test.dart` | `e2cf8f71c6a2fbaa872f264f9f20e45770b38e297c299af683f3147f67bd4264` | 399 |
| `mobile/test/core/services/health_connect_dedup_test.dart` | `fe3a2177b25e0ed0d0d64525f3d7ef76bc28e9598785a7ab67a9c8d60407abb8` | 204 |
| `mobile/test/core/services/health_connect_foreground_sync_test.dart` | `65a4e9621fe43839bc0fe300efaa8c724441a351cd0c08a344598c7aea0b6119` | 531 |
| `mobile/test/core/services/health_connect_nula_kroku_test.dart` | `6e5278669848ca40563bdb54a7d74a34329eedd337172ff81605dfad3e4a2b9d` | 244 |
| `mobile/test/core/services/health_connect_permissions_test.dart` | `e9a15c5e3f3ec8db202e2680be8a47faef0742edefdb2b0247332c35ab87f125` | 439 |
| `mobile/test/core/services/juggluco_odstraneno_2026_09_26_test.dart` | `e87467ec2a0bd611b4b5e264668d5b2fe51246e6d0aea71dd8ef44b120f9dcdf` | 311 |
| `mobile/test/core/services/llu_sensor_info_lifetime_test.dart` | `203b986d96d8d26b6e96ac77932c9c8b57874c764edf80072798fa602bcb3b2e` | 57 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Kontext zařízení](../mobile/kontext-zarizeni.md) · [Redakce logů](../mobile/logy-redakce-a-cteni-pera.md) · [Služba Health Connect](../mobile/health-connect-sluzba.md) · [Health Connect v popředí](../mobile/health-connect-popredi.md) · [Deduplikace Health Connect](../mobile/health-connect-deduplikace.md) · [Priorita CGM](../mobile/priority-cgm.md) · [Registr zdrojů CGM](../mobile/priority-sync-a-identita.md) · [Glykémie v DAO](../mobile/glykemie-dao.md) · [LibreLinkUp](../mobile/librelinkup-sluzba.md) · [Senzorové relace](../mobile/senzorove-relace-sluzba.md)

Deset mobilních testových modulů hlídá skládání kontextu zařízení a redakci technických textů před diagnostickou telemetrií, služby Health Connect (souběžná volání a pojistku po pádu, nulu kroků a neznámou hodnotu, selhané čtení skupin, sjednocení spánku, deduplikaci zdrojů, přenos dneška a doplňování dnů v popředí, stavy oprávnění a hlášky), odstranění mostu Juggluco a délku životnosti senzoru z LibreLinkUpu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o údajích, které opouštějí telefon

Žádný z testů nedokládá ochranu soukromí obecně. S údaji, které telefon odesílá, souvisí jen několik konkrétních asercí nad čistými funkcemi, textem zdrojových souborů nebo lokální databází v paměti:

- [Modul 1, případ 1.5](#symbol-647d504642b4b825): mapa kontextu zařízení se všemi vstupy má přesně pevnou množinu klíčů (platforma, verze aplikace, verze a SDK systému, výrobce a model).
- [Modul 1, případ 1.6](#symbol-68efaf02ce1fea9f): mapa nemá klíče `device_name`, `serial` ani `android_id` a text služby kontextu po vynechání řádků komentářů neobsahuje `localHostname` ani `DEVICE_NAME` (textová kontrola zdroje).
- [Modul 1, případ 1.7](#symbol-1ee3c965977c928f): syntetické sériové číslo vložené do modelu se v `device_model` neobjeví doslovně.
- [Modul 2, případ 2.1](#symbol-8fbf6f9bf7a3c037): glykémie v mmol/l z technického textu zmizí a důvod chyby zůstane; případy 2.2–2.4 totéž pro dávku inzulinu v U, sacharidy, glykémii v mg/dl, klinické zápisy klíč=hodnota a krátký kód `bg_`.
- [Modul 2, případ 2.5](#symbol-26cfb0ae05cc97a4): syntetický e-mail, začátek tokenu JWT a heslo z textu zmizí; případy 2.6–2.8 totéž pro sériové číslo pera (nahradí ho otisk `sn#`), klíč SQLCipher, rodné číslo a telefon.
- [Modul 2, případ 2.13](#symbol-0659d82ae1fec9ad): `sanitizeForTelemetry` text kromě ořezu i rediguje.
- [Modul 9, případ 9.11](#symbol-87df367c8bd02466): historické řádky glykémie ze zdroje Juggluco zůstanou v lokální databázi jako neodeslané a výběr k odeslání s filtrem historických zdrojů je vynechá.

Ostatní moduly (Health Connect, deduplikace, oprávnění, životnost senzoru) soukromí neověřují; patří sem jako testy mobilních služeb téže dávky. Testy redakce zkoušejí jen vybrané tvary hodnot; jiné tvary nedokládají. Syntetické e-maily, hesla, tokeny, klíč databáze, sériová čísla, rodné číslo a telefon z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je drží jen jako otisk SHA-256.

V souborech je 289 evidovaných identit: 141 terminálních test cases, 33 vlastních pomocných definic (testovací dvojník Health Connectu a serveru s konstruktorem a metodami, funkce modulu a lokální funkce `main` a skupin), 54 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 61 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Mimo zmrazený inventář je 1 současný symbol: filtr `where` v případu 1.6 (oprava K7-28); má vlastní kotvu a popis v tabulce vnořených closure, ale není klíčem C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v modulu redakce i v mg/dl, jak ji zapisuje testovací text), dávka inzulinu a IOB v U, sacharidy v g, kalorie v kcal, tep v tepech za minutu, spánek v sekundách, čas v sekundách, minutách, hodinách nebo dnech podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline) — redakce technického textu před diagnostickou telemetrií (modul 2, případy 1–11 a 13).
- [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero) — nula kroků, neznámá hodnota, chyba čtení kroků a preference zdroje kroků (modul 3, případy 5–6; modul 4, případy 1–3; modul 7, případy 1–10).
- [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union) — sjednocení spánkových intervalů a fáze spánku (modul 3, případy 9–13).
- [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress) — kadence přenosu dneška, doplňování dnů, marker, neúplná čtení a řada tepu v popředí (modul 3, případy 7–8; modul 4, případy 8–9; modul 6, případy 1–9, 11–24 a 27).
- [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight) — priorita zdrojů, poměrné intervalové součty a pokrytí intervalů (modul 5, případy 1–9 a 14–17).
- [CALC-HC-MOBILE-INSTANT-SELECTION](../../technika/health-connect-deduplikace.md#calc-hc-mobile-instant-selection) — výběr okamžitého vzorku podle metriky a času (modul 5, případy 10–13).
- [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions) — nativní skupiny oprávnění Health Connect a jejich smlouva s Dartem a manifestem (modul 8, případy 1 a 6).
- [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults) — výchozí délka nošení senzoru podle typu (modul 10, případy 1–5).

Ostatní případy (kontext zařízení, ořez telemetrie, pojistka po pádu Health Connectu, stavy oprávnění a hlášky, životní cyklus časovače, odstranění Juggluco a textové kontroly zdroje) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `device_context_test.dart`

**Zdroj:** `mobile/test/core/services/device_context_test.dart`

Případy volají čistou skládací funkci [`DeviceContext.compose`](../mobile/kontext-zarizeni.md#symbol-8cecec2375722d23) s pojmenovanými argumenty a kontrolují vrácenou mapu kontextu zařízení pro diagnostickou telemetrii; nepotřebují pluginy ani zařízení. Případ 1.6 navíc čte zdrojový soubor služby `lib/core/services/device_context.dart` jako text, relativně k pracovnímu adresáři `mobile`. Doc komentář na ř. 6–15 je formálně připojený k `main`; popisuje sadu jako zrcadlo serverové sekce J (`backend/tests/test_app_error_telemetry_2026_08.py`, nečteno). Hodnoty verzí aplikace a modelů v testu jsou syntetické; syntetické sériové číslo se neopisuje.

### Dohledatelné test cases

<a id="symbol-95fd7d6b9ccafffb"></a>
#### 1.1 Složený kontext nese platformu, verzi aplikace, výrobce, model s výrobcem, verzi systému a SDK

**ID:** `SYMBOL-95fd7d6b9ccafffb` · **Volání `test`:** ř. 18 · **Callback:** `18–33` · **Zmrazený rozsah (historie):** `16–31` · **Skupina:** [`main.@group:1`](#symbol-0d439d652d1b06e5) · **Původní název:** `model + výrobce + verze systému + verze APK`

**Příprava:** `compose` s platformou `android`, syntetickou verzí aplikace, výrobcem `samsung`, modelem `SM-S911B`, verzí systému `Android 15 (SDK 35)` a SDK 35.

**Požadovaný assert contract:** Mapa má `platform` = `android`, `app_version` rovnou předané verzi, `device_manufacturer` = `samsung`, `device_model` = `samsung SM-S911B` (výrobce před modelem), `os_version` = `Android 15 (SDK 35)` a `os_sdk` = 35.

**Meze:** Zkouší se jediná kombinace hodnot; jiné tvary modelu nebo výrobce případ nepokrývá. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-77702657bae09946"></a>
#### 1.2 Výrobce obsažený v modelu se do modelu znovu nepřidá; výrobce v mapě je malými písmeny

**ID:** `SYMBOL-77702657bae09946` · **Volání `test`:** ř. 35 · **Callback:** `35–43` · **Zmrazený rozsah (historie):** `33–41` · **Skupina:** [`main.@group:1`](#symbol-0d439d652d1b06e5) · **Původní název:** `výrobce se v modelu neopakuje dvakrát`

**Příprava:** `compose` s platformou `android`, výrobcem `Xiaomi` a modelem `Xiaomi 13`.

**Požadovaný assert contract:** `device_model` = `Xiaomi 13` a `device_manufacturer` = `xiaomi`.

**Meze:** Zkouší se jen model, který výrobcem začíná, se stejnou velikostí písmen. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-9b0ba78cfba92f41"></a>
#### 1.3 Chybějící hodnoty v mapě chybí i jako klíče

**ID:** `SYMBOL-9b0ba78cfba92f41` · **Volání `test`:** ř. 45 · **Callback:** `46–51` · **Zmrazený rozsah (historie):** `44–49` · **Skupina:** [`main.@group:1`](#symbol-0d439d652d1b06e5) · **Původní název:** `klíč chybí, když hodnota není (nullable sloupce zůstanou prázdné)`

**Příprava:** `compose` jen s platformou `android`.

**Požadovaný assert contract:** Mapa nemá klíče `device_model` ani `os_sdk` a `platform` = `android`.

**Meze:** Ostatní volitelné klíče (`app_version`, `os_version`, `device_manufacturer`) se nekontrolují. Že sloupce na serveru zůstanou prázdné, je jen v názvu; server se nevolá. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-f66887c737a4acbe"></a>
#### 1.4 SDK 0 a 100000 se do mapy nedostane

**ID:** `SYMBOL-f66887c737a4acbe` · **Volání `test`:** ř. 53 · **Callback:** `53–64` · **Zmrazený rozsah (historie):** `51–62` · **Skupina:** [`main.@group:1`](#symbol-0d439d652d1b06e5) · **Původní název:** `nesmyslný SDK level se zahodí`

**Příprava:** `compose` s platformou `android` jednou se SDK 0 a jednou se SDK 100000.

**Požadovaný assert contract:** V každé z map chybí klíč `os_sdk`.

**Meze:** Hranice platného rozsahu SDK se nezkouší; jen tyto krajní hodnoty. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-647d504642b4b825"></a>
#### 1.5 Mapa se všemi vstupy má přesně pevný seznam klíčů

**ID:** `SYMBOL-647d504642b4b825` · **Volání `test`:** ř. 68 · **Callback:** `68–88` · **Zmrazený rozsah (historie):** `66–86` · **Skupina:** [`main.@group:2`](#symbol-e54cc951a14b4f94) · **Původní název:** `payload má PEVNÝ seznam klíčů (nejde do něj nic přimotat)`

**Příprava:** `compose` se všemi vstupy jako v případu 1.1.

**Požadovaný assert contract:** Množina klíčů mapy se rovná přesně množině `platform`, `app_version`, `os_version`, `os_sdk`, `device_manufacturer` a `device_model`.

**Meze:** Hodnoty klíčů se nekontrolují. „Nejde do něj nic přimotat“ dokládá jen tato množina pro tento vstup; skládací funkce jiné argumenty nemá. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-68efaf02ce1fea9f"></a>
#### 1.6 Mapa nemá identifikátory zařízení a text služby kontextu nečte jméno telefonu

**ID:** `SYMBOL-68efaf02ce1fea9f` · **Volání `test`:** ř. 90 · **Callback:** `90–128` · **Zmrazený rozsah (historie):** `88–99` · **Skupina:** [`main.@group:2`](#symbol-e54cc951a14b4f94) · **Původní název:** `jméno telefonu od uživatele se do payloadu nedostane`

**Příprava:** `compose` se všemi vstupy (výrobce `Vyrobce`, model `Model X`, verze systému `15`, SDK 35). Zdroj `lib/core/services/device_context.dart` se načte po řádcích a filtr `where` ponechá řádky, které po odsazení nezačínají `//`.

**Požadovaný assert contract:** Rozdíl množiny klíčů mapy proti množině povolených klíčů z případu 1.5 je prázdný; spojený text neobsahuje `localHostname` ani `DEVICE_NAME`; mapa nemá klíče `device_name`, `serial` ani `android_id`.

**Meze:** Komentář ř. 118 slibuje prohledání „jen kódu, ne komentářů“, kód ale vynechá jen celé řádky začínající `//`; blokové komentáře a komentáře za kódem na témže řádku zůstanou v prohledávaném textu. Platí kód (FIND-D3-1921). Jde o textovou kontrolu zdroje služby, ne o běh; jméno zařízení se do `compose` nikde nepředává (komentář ř. 95–98 to sám uvádí jako opravu K7-28). Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-1ee3c965977c928f"></a>
#### 1.7 Syntetické sériové číslo v modelu se v mapě neobjeví doslovně

**ID:** `SYMBOL-1ee3c965977c928f` · **Volání `test`:** ř. 130 · **Callback:** `130–137` · **Zmrazený rozsah (historie):** `101–108` · **Skupina:** [`main.@group:2`](#symbol-e54cc951a14b4f94) · **Původní název:** `sériové číslo v modelu projde redakcí (nezůstane doslovně)`

**Příprava:** `compose` s platformou `android`, výrobcem `google` a modelem `Pixel 8` se syntetickým sériovým číslem za `serial=` (hodnota se neopisuje).

**Požadovaný assert contract:** `device_model` toto sériové číslo neobsahuje.

**Meze:** Čím se číslo nahradí, se nekontroluje. Že model prochází redakcí, je podle názvu; volání redakce test nepozoruje (podle přijaté reference [`sanitizeForTelemetry`](../mobile/logy-redakce-a-cteni-pera.md#symbol-cce785ab29bdb003) volá `DeviceContext` sanitizaci nad textovými poli). Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

<a id="symbol-0eba78fcec4505c2"></a>
#### 1.8 Dlouhá verze systému se zkrátí nejvýš na strop `DeviceContext.maxOsVersion`

**ID:** `SYMBOL-0eba78fcec4505c2` · **Volání `test`:** ř. 139 · **Callback:** `139–148` · **Zmrazený rozsah (historie):** `110–119` · **Skupina:** [`main.@group:2`](#symbol-e54cc951a14b4f94) · **Původní název:** `dlouhé hodnoty se ořežou na strop sloupce`

**Příprava:** `compose` s platformou `android` a verzí systému `Android 15` + 300 znaků `x`.

**Požadovaný assert contract:** Délka `os_version` je nejvýš `DeviceContext.maxOsVersion`.

**Meze:** Hodnotu stropu test nečte a ořez ostatních polí nezkouší. Vazba: kontext zařízení nemá vlastní CALC kartu; případ ověřuje jen klíče a hodnoty mapy z čisté skládací funkce.

### Vlastní pomocné definice a registrace

<a id="symbol-8656f694c1ecfa92"></a>
#### `main`

**ID:** `SYMBOL-8656f694c1ecfa92` · **Umístění:** `6–150` · **Zmrazený rozsah (historie):** `4–121` · **Role:** registrační kořen

Doc komentář na ř. 6–15, deklarace na ř. 16: registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 2 skupiny; volajícím je testovací framework.

<a id="symbol-0d439d652d1b06e5"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0d439d652d1b06e5` · **Volání:** ř. 17 · **Umístění:** `17–65` · **Zmrazený rozsah (historie):** `15–63` · **Role:** registrační kořen

Skupina `compose — co se posílá` registruje 4 případy (č. 1.1, 1.2, 1.3, 1.4).

<a id="symbol-e54cc951a14b4f94"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e54cc951a14b4f94` · **Volání:** ř. 67 · **Umístění:** `67–149` · **Zmrazený rozsah (historie):** `65–120` · **Role:** registrační kořen

Skupina `compose — ⛔ žádný identifikátor` registruje 4 případy (č. 1.5, 1.6, 1.7, 1.8).

## Modul 2: `error_telemetry_redaction_test.dart`

**Zdroj:** `mobile/test/core/services/error_telemetry_redaction_test.dart`

Případy volají produkční funkce [`redactTechnical`](../mobile/logy-redakce-a-cteni-pera.md#symbol-64da55c19fbc2069) a [`sanitizeForTelemetry`](../mobile/logy-redakce-a-cteni-pera.md#symbol-cce785ab29bdb003) nad syntetickými texty a kontrolují jen přítomnost nebo nepřítomnost podřetězců ve výsledku. Doc komentář na ř. 4–13 je formálně připojený k `main`; uvádí, že server rediguje znovu a že sada zrcadlí serverovou sekci A (`backend/tests/test_app_error_telemetry_2026_08.py`, nečteno). Syntetický e-mail, token, heslo, sériová čísla pera, klíč databáze, rodné číslo a telefon jsou literály testu a neopisují se.

### Dohledatelné test cases

<a id="symbol-8fbf6f9bf7a3c037"></a>
#### 2.1 Glykémie s jednotkou i bez ní z textu zmizí, důvod chyby zůstane

**ID:** `SYMBOL-8fbf6f9bf7a3c037` · **Volání `test`:** ř. 16 · **Callback:** `16–25` · **Skupina:** [`main.@group:1`](#symbol-16611300ca36fc57) · **Původní název:** `glykémie s jednotkou i bez ní zmizí, důvod chyby zůstane`

**Příprava:** Text `HTTP 422` s glykémií 3,2 mmol/l (literál `3.2 mmol/L`) a důvodem „mimo povolený rozsah“; druhý text s glykémií 3,2 bez jednotky.

**Požadovaný assert contract:** První výsledek neobsahuje `3.2` a obsahuje `mimo povolený rozsah`; druhý výsledek neobsahuje `3.2`.

**Meze:** Kontroluje se jen zmizení čísla, ne náhradní značka. Jiné tvary hodnoty (s čárkou, jiná slova) se nezkoušejí. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-e836c9816d0a619d"></a>
#### 2.2 Dávka inzulinu, sacharidy a glykémie v mg/dl z textu zmizí

**ID:** `SYMBOL-e836c9816d0a619d` · **Volání `test`:** ř. 27 · **Callback:** `27–35` · **Skupina:** [`main.@group:1`](#symbol-16611300ca36fc57) · **Původní název:** `dávka inzulínu, sacharidy a mg/dl zmizí`

**Příprava:** Text s dávkou inzulinu 4,5 U (literál `4,5 j.`), 45 g sacharidů, glykémií 97 mg/dl a `bolus=2.5` (2,5 U).

**Požadovaný assert contract:** Výsledek neobsahuje `4,5`, `45 g`, `97` ani `2.5`.

**Meze:** Kontroluje se jen nepřítomnost těchto podřetězců; jednotky a oddělovače se nekontrolují. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-3627c534d080c601"></a>
#### 2.3 Klinické zápisy klíč=hodnota včetně českých z textu zmizí

**ID:** `SYMBOL-3627c534d080c601` · **Volání `test`:** ř. 37 · **Callback:** `37–45` · **Skupina:** [`main.@group:1`](#symbol-16611300ca36fc57) · **Původní název:** `klinické klíč=hodnota (i české) zmizí`

**Příprava:** Text `glucose=3.2 iob=1.2 carbs=45`, poznámka s nadávkou a `meal=` s názvem jídla (glykémie 3,2 mmol/l, IOB 1,2 U, sacharidy 45 g).

**Požadovaný assert contract:** Výsledek neobsahuje `3.2`, `1.2`, `45` ani slovo poznámky `blbě`.

**Meze:** Název jídla za `meal=` se nekontroluje. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-c2e37de873f12a7d"></a>
#### 2.4 Číslo v krátkém kódu `bg_` z textu zmizí

**ID:** `SYMBOL-c2e37de873f12a7d` · **Volání `test`:** ř. 47 · **Callback:** `47–49` · **Skupina:** [`main.@group:1`](#symbol-16611300ca36fc57) · **Původní název:** `bg_3.2 (krátký kód chyby) taky zmizí`

**Příprava:** Text `code=bg_3.2`.

**Požadovaný assert contract:** Výsledek neobsahuje `3.2`.

**Meze:** Zkouší se jediný tvar kódu. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-26cfb0ae05cc97a4"></a>
#### 2.5 Syntetický e-mail, začátek tokenu JWT za `Bearer` a heslo z textu zmizí

**ID:** `SYMBOL-26cfb0ae05cc97a4` · **Volání `test`:** ř. 53 · **Callback:** `53–61` · **Skupina:** [`main.@group:2`](#symbol-58448e6f14d006e2) · **Původní název:** `e-mail, JWT, Bearer token a heslo zmizí`

**Příprava:** Text se syntetickým e-mailem, slovem `Bearer` s tokenem tvaru JWT a `password=` se syntetickým heslem (hodnoty se neopisují).

**Požadovaný assert contract:** Výsledek neobsahuje e-mail, první část tokenu JWT ani heslo.

**Meze:** Zbytek tokenu za první tečkou a slovo `Bearer` se nekontrolují. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-5ac07f51563f6935"></a>
#### 2.6 Sériové číslo pera se nahradí stabilním otiskem `sn#`

**ID:** `SYMBOL-5ac07f51563f6935` · **Volání `test`:** ř. 63 · **Callback:** `63–71` · **Skupina:** [`main.@group:2`](#symbol-58448e6f14d006e2) · **Původní název:** `sériové číslo pera se nahradí stabilním otiskem`

**Příprava:** Text `pen serial=` se syntetickým sériovým číslem: v `a` i `b` stejným, v `c` jiným.

**Požadovaný assert contract:** `a` neobsahuje sériové číslo, obsahuje `sn#`, `a` se rovná `b` a liší se od `c`.

**Meze:** Stabilita otisku se zkouší jen v rámci jednoho běhu; tvar otisku za `sn#` se nekontroluje. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-0a1a64132f52af07"></a>
#### 2.7 Klíč databáze SQLCipher v příkazu `PRAGMA key` z textu zmizí

**ID:** `SYMBOL-0a1a64132f52af07` · **Volání `test`:** ř. 73 · **Callback:** `73–76` · **Skupina:** [`main.@group:2`](#symbol-58448e6f14d006e2) · **Původní název:** `SQLCipher klíč DB se nikdy neobjeví`

**Příprava:** Text `PRAGMA key =` se syntetickým klíčem v apostrofech (hodnota se neopisuje).

**Požadovaný assert contract:** Výsledek neobsahuje střední část syntetického klíče.

**Meze:** „Nikdy“ je jen v názvu; zkouší se jediný zápis `PRAGMA key` s mezerami kolem `=`. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-fa2976f37d17167a"></a>
#### 2.8 Rodné číslo a telefonní číslo z textu zmizí

**ID:** `SYMBOL-fa2976f37d17167a` · **Volání `test`:** ř. 78 · **Callback:** `78–82` · **Skupina:** [`main.@group:2`](#symbol-58448e6f14d006e2) · **Původní název:** `rodné číslo a telefon zmizí`

**Příprava:** Text se syntetickým rodným číslem za `rc` a telefonním číslem za `tel` (hodnoty se neopisují).

**Požadovaný assert contract:** Výsledek neobsahuje ani jedno z čísel.

**Meze:** Zkouší se jen tvar rodného čísla s lomítkem a devítimístný telefon bez předvolby. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-ad858adc360303dd"></a>
#### 2.9 Stack trace přežije redakci i u souborů s klinickým názvem

**ID:** `SYMBOL-ad858adc360303dd` · **Volání `test`:** ř. 86 · **Callback:** `86–93` · **Skupina:** [`main.@group:3`](#symbol-98bd1e8598d640d2) · **Původní název:** `stack trace přežije (i u souborů s klinickým názvem)`

**Příprava:** Konstantní stack trace se soubory `insulin_dose_repository.dart:120:5` a `glucose_bloc.dart:42:11`.

**Požadovaný assert contract:** Výsledek obsahuje `insulin_dose_repository.dart:120:5` i `glucose_bloc.dart:42:11`.

**Meze:** Ostatní části stack trace (jména tříd a metod) se nekontrolují. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-4ed42612f7744e22"></a>
#### 2.10 Technická čísla (HTTP kód, errno, milisekundy) redakci přežijí

**ID:** `SYMBOL-4ed42612f7744e22` · **Volání `test`:** ř. 95 · **Callback:** `95–103` · **Skupina:** [`main.@group:3`](#symbol-98bd1e8598d640d2) · **Původní název:** `technická čísla (HTTP kód, errno, ms) zůstávají`

**Příprava:** Text `HTTP 500` s cestou API, počtem opakování, `1200 ms` a `errno = 104`.

**Požadovaný assert contract:** Výsledek obsahuje `500`, `1200 ms` a `104`.

**Meze:** Počet opakování ani cesta API se nekontrolují. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-dc774c9378977ad8"></a>
#### 2.11 Provozní klíče smyčky na pozadí zůstanou čitelné

**ID:** `SYMBOL-dc774c9378977ad8` · **Volání `test`:** ř. 105 · **Callback:** `105–109` · **Skupina:** [`main.@group:3`](#symbol-98bd1e8598d640d2) · **Původní název:** `provozní klíče background smyčky zůstanou čitelné`

**Příprava:** Text `bg_consecutive_failures 3, bg_last_error_at`.

**Požadovaný assert contract:** Výsledek obsahuje `bg_consecutive_failures` i `bg_last_error_at`.

**Meze:** Číslo za klíčem se nekontroluje. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

<a id="symbol-5faf1b15fad628d9"></a>
#### 2.12 `sanitizeForTelemetry` ořízne text na limit a prázdný vstup vrátí jako `null`

**ID:** `SYMBOL-5faf1b15fad628d9` · **Volání `test`:** ř. 113 · **Callback:** `113–117` · **Skupina:** [`main.@group:4`](#symbol-eee974ecce4c4336) · **Původní název:** `ořízne na limit a prázdné vrátí null`

**Příprava:** Text z 5000 znaků `x` s limitem 100; text jen z mezer s limitem 100; `null` s limitem 100.

**Požadovaný assert contract:** Délka prvního výsledku je 100; druhý a třetí výsledek je `null`.

**Meze:** Zkouší se jen jeden limit; ořez textu, který redakce mění, se nezkouší. Vazba: případ ověřuje ořez a prázdný vstup `sanitizeForTelemetry`; karta redakce ořez nepopisuje a jiná CALC karta pro něj není.

<a id="symbol-0659d82ae1fec9ad"></a>
#### 2.13 `sanitizeForTelemetry` text kromě ořezu i rediguje

**ID:** `SYMBOL-0659d82ae1fec9ad` · **Volání `test`:** ř. 119 · **Callback:** `119–122` · **Skupina:** [`main.@group:4`](#symbol-eee974ecce4c4336) · **Původní název:** `redakce se aplikuje i tady (ne jen ořez)`

**Příprava:** Text `glucose=3.2 selhalo` (glykémie 3,2 mmol/l) s limitem 100.

**Požadovaný assert contract:** Výsledek není `null` a neobsahuje `3.2`.

**Meze:** Zkouší se jediný klinický klíč. Vazba: [CALC-LOG-REDACTION-PIPELINE](../../technika/logy-redakce-a-cteni-pera.md#calc-log-redaction-pipeline).

### Vlastní pomocné definice a registrace

<a id="symbol-8b533443f2fd805b"></a>
#### `main`

**ID:** `SYMBOL-8b533443f2fd805b` · **Umístění:** `4–124` · **Role:** registrační kořen

Doc komentář na ř. 4–13, deklarace na ř. 14: registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-16611300ca36fc57"></a>
#### `main.@group:1`

**ID:** `SYMBOL-16611300ca36fc57` · **Volání:** ř. 15 · **Umístění:** `15–50` · **Role:** registrační kořen

Skupina `redactTechnical — PHI` registruje 4 případy (č. 2.1, 2.2, 2.3, 2.4).

<a id="symbol-58448e6f14d006e2"></a>
#### `main.@group:2`

**ID:** `SYMBOL-58448e6f14d006e2` · **Volání:** ř. 52 · **Umístění:** `52–83` · **Role:** registrační kořen

Skupina `redactTechnical — tajemství a identifikátory` registruje 4 případy (č. 2.5, 2.6, 2.7, 2.8).

<a id="symbol-98bd1e8598d640d2"></a>
#### `main.@group:3`

**ID:** `SYMBOL-98bd1e8598d640d2` · **Volání:** ř. 85 · **Umístění:** `85–110` · **Role:** registrační kořen

Skupina `redactTechnical — co se NESMÍ zredigovat` registruje 3 případy (č. 2.9, 2.10, 2.11).

<a id="symbol-eee974ecce4c4336"></a>
#### `main.@group:4`

**ID:** `SYMBOL-eee974ecce4c4336` · **Volání:** ř. 112 · **Umístění:** `112–123` · **Role:** registrační kořen

Skupina `sanitizeForTelemetry` registruje 2 případy (č. 2.12, 2.13).

## Modul 3: `health_connect_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_2026_09_2x_test.dart`

Případy volají skutečný [`HealthConnectService`](../mobile/health-connect-sluzba.md#symbol-8a82c750e63b6577) s mockem nativního kanálu `com.glucobite.mobile/health_connect` (lokální funkce [`main.mockNative`](#symbol-15865cf0d3c476bb)) a s mockovanými předvolbami, parser [`HealthConnectService.parseData`](../mobile/health-connect-sluzba.md#symbol-4b65a08ea78df7d3) nad syntetickými body Health Connectu z [`main.bod`](#symbol-50215160462f1add) a [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651) s callbacky místo Health Connectu a serveru. Konstanta `_all` (ř. 29–36) drží 6 oprávnění `READ_*`, která mock vrací. Hlavička souboru (ř. 1–15) jmenuje balík V4-E s body M08, M13, M14 a INT14 a tvrdí, že na kódu před V4-E každá skupina spadne; je to historická poznámka a tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-8100d62c1c382324"></a>
#### 3.1 Souběžná zdravá volání `checkPermissions` nezvýší počítadlo pádů a nezavřou pojistku

**ID:** `SYMBOL-8100d62c1c382324` · **Volání `test`:** ř. 74 · **Callback:** `75–114` · **Skupina:** [`main.@group:1`](#symbol-88103c400c716995) · **Původní název:** `⭐ tři souběžná zdravá volání ⇒ žádný strike, žádná pojistka`

**Příprava:** Mock přes [`main.mockNative`](#symbol-15865cf0d3c476bb): `isAvailable` vrátí `true`, `getGrantedPermissions` zvýší počítadlo vstupů, počká na `Completer` `gate` a vrátí `_all`. Spustí se 3 volání [`HealthConnectService.checkPermissions`](../mobile/health-connect-sluzba.md#symbol-b38115896d71234f) a [`main.settle`](#symbol-c3e1dca3a71867ae) počká, až vstoupí 3.

**Požadovaný assert contract:** Před otevřením brány je počet vstupů 3. Po `gate.complete()` mají všechny výsledky `isGranted`; v předvolbách chybí `hc_guard_breaker_until`, `hc_guard_strikes` je 0 nebo chybí a chybí `hc_guard_inflight_since` i `hc_guard_inflight_token`.

**Meze:** Vstupy se pozorují jen na mocku kanálu. Důvod aserce o „opakovaném pádu“ popisuje stav před opravou. Vazba: pojistka po pádu Health Connectu a souběh volání nemají vlastní CALC kartu; případ ověřuje značky a počítadla v předvolbách.

<a id="symbol-1817d92adcdea8b2"></a>
#### 3.2 Značka „jsem uvnitř Health Connectu“ zmizí až po posledním souběžném volání

**ID:** `SYMBOL-1817d92adcdea8b2` · **Volání `test`:** ř. 116 · **Callback:** `116–159` · **Skupina:** [`main.@group:1`](#symbol-88103c400c716995) · **Původní název:** `⭐ značka „jsem uvnitř HC" zmizí až po POSLEDNÍM volání`

**Příprava:** Seznam 2 bran `gates`; mock přes [`main.mockNative`](#symbol-15865cf0d3c476bb) vezme bránu podle počtu dosavadních vstupů. Spustí se 2 volání `checkPermissions` a [`main.settle`](#symbol-c3e1dca3a71867ae) počká na 2 vstupy.

**Požadovaný assert contract:** Počet vstupů je 2. Po otevření `gates[0]` a doběhnutí kteréhokoli volání (`Future.any`) jsou `hc_guard_inflight_since` i `hc_guard_inflight_token` stále nastavené; po otevření `gates[1]` a `Future.wait` značka i token chybějí.

**Meze:** Komentář ř. 132–138 vysvětluje, že pořadí vstupu se může lišit od pořadí volání, a proto test čeká na kterékoli doběhnuvší volání. Hodnoty značek se nekontrolují. Vazba: pojistka po pádu Health Connectu a souběh volání nemají vlastní CALC kartu; případ ověřuje značky a počítadla v předvolbách.

<a id="symbol-7416eeb7fb66f796"></a>
#### 3.3 Značka z jiného běhu aplikace se dál počítá jako pád

**ID:** `SYMBOL-7416eeb7fb66f796` · **Volání `test`:** ř. 161 · **Callback:** `162–182` · **Skupina:** [`main.@group:1`](#symbol-88103c400c716995) · **Původní název:** `⛔ skutečný pád (značka z JINÉHO běhu appky) se pořád počítá`

**Příprava:** Předvolby se značkou `hc_guard_inflight_since` 1000, tokenem jiného běhu a `hc_guard_strikes` 1. Mock přes [`main.mockNative`](#symbol-15865cf0d3c476bb) počítá volání kromě `isAvailable` a vrací `_all`.

**Požadovaný assert contract:** `checkPermissions` vrátí stav `isUnknown`, nativní volání mimo `isAvailable` je 0 a `hc_guard_breaker_until` je nastavené.

**Meze:** Hodnota času brzdy ani nový počet strike se nekontrolují. Vazba: pojistka po pádu Health Connectu a souběh volání nemají vlastní CALC kartu; případ ověřuje značky a počítadla v předvolbách.

<a id="symbol-44d8400a85435d6d"></a>
#### 3.4 Značka nalezená po „novém procesu“ znamená strike, ne souběh, a první strike Health Connect nevypne

**ID:** `SYMBOL-44d8400a85435d6d` · **Volání `test`:** ř. 184 · **Callback:** `185–214` · **Skupina:** [`main.@group:1`](#symbol-88103c400c716995) · **Původní název:** `značka po restartu appky (nový běh) = strike, ⛔ ne souběh`

**Příprava:** Mock přes [`main.mockNative`](#symbol-15865cf0d3c476bb): první `getGrantedPermissions` čeká na bránu. První volání (`zombie`) se spustí a [`main.settle`](#symbol-c3e1dca3a71867ae) počká na vstup; pak [`HealthConnectService.debugResetGuardProcess`](../mobile/health-connect-sluzba.md#symbol-71a38980b6b00396) napodobí nový proces a proběhne druhé volání.

**Požadovaný assert contract:** Počet vstupů je 1; druhé volání vrátí `isGranted` a `hc_guard_breaker_until` chybí. Na konci se brána otevře a `zombie` doběhne.

**Meze:** Že jde právě o strike 1, test nečte: `hc_guard_strikes` se nekontroluje. Vazba: pojistka po pádu Health Connectu a souběh volání nemají vlastní CALC kartu; případ ověřuje značky a počítadla v předvolbách.

<a id="symbol-7272def5f6a668b1"></a>
#### 3.5 Bez oprávnění ke krokům a s tepem jsou kroky neznámé (`null`), tep zůstane

**ID:** `SYMBOL-7272def5f6a668b1` · **Volání `test`:** ř. 268 · **Callback:** `268–275` · **Skupina:** [`main.@group:2`](#symbol-4dfdef9b962b3a2d) · **Původní název:** `⭐ READ_STEPS chybí, tep je ⇒ kroky null (dřív 0)`

**Příprava:** Lokální funkce skupiny [`main.@group:2.parse`](#symbol-53ea6c3b52327815) s `stepsReadGranted: false`; skupina předává tepový bod 72 tepů/min.

**Požadovaný assert contract:** `steps` je `null` a `avgHeartRate` je 72.

**Meze:** Ostatní pole dne se nekontrolují. „Dřív 0“ z názvu je historie. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-16180fa2e0f2a58c"></a>
#### 3.6 S oprávněním ke krokům, s tepem a bez krokových záznamů je výsledek naměřená nula

**ID:** `SYMBOL-16180fa2e0f2a58c` · **Volání `test`:** ř. 277 · **Callback:** `278–281` · **Skupina:** [`main.@group:2`](#symbol-4dfdef9b962b3a2d) · **Původní název:** `READ_STEPS udělené, tep je, kroky žádné ⇒ 0 (naměřená nula zůstává)`

**Příprava:** [`main.@group:2.parse`](#symbol-53ea6c3b52327815) s `stepsReadGranted: true`.

**Požadovaný assert contract:** `steps` je 0.

**Meze:** Tep se zde nekontroluje. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-bc2f4c0bd5de730d"></a>
#### 3.7 `hcDayHasAnyMeasurement`: 0 kroků je údaj, den jen s datem údaj nemá

**ID:** `SYMBOL-bc2f4c0bd5de730d` · **Volání `test`:** ř. 287 · **Callback:** `287–303` · **Skupina:** [`main.@group:3`](#symbol-46a654cdf22c95ca) · **Původní název:** `hcDayHasAnyMeasurement: 0 kroků JE údaj, všude null NENÍ`

**Příprava:** Den 4. 9. 2026; [`hcDayHasAnyMeasurement`](../mobile/health-connect-popredi.md#symbol-0fc8a906b2c33366) nad `HealthConnectData` jen s datem, s `steps: 0` a s řadou tepu s jedním bodem (tep 60).

**Požadovaný assert contract:** Den jen s datem dá `false`, den s 0 kroky `true` a den s řadou tepu `true`.

**Meze:** Ostatní metriky dne (spánek, kalorie, saturace) se jednotlivě nezkoušejí. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-340de9d6eefaef1c"></a>
#### 3.8 Prázdně přečtený den neposune marker doplnění; po obnově se den doplní

**ID:** `SYMBOL-340de9d6eefaef1c` · **Volání `test`:** ř. 305 · **Callback:** `306–346` · **Skupina:** [`main.@group:3`](#symbol-46a654cdf22c95ca) · **Původní název:** `⭐ D-3 přečten prázdně (selhání HC), D-2 a D-1 OK ⇒ marker stojí na D-4; po obnově HC se D-3 doplní`

**Příprava:** Čas 7. 9. 2026 10:00, marker `hc_backfilled_through_day` 2026-09-03 a prázdný den 2026-09-04. [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651) s callbacky: `fetchDay` vrátí pro prázdný den jen datum (den porovná přes [`_iso`](#symbol-790de8c959bedd46)), jinak 1000 kroků; `uploadDaily` zapíše den přes [`_iso`](#symbol-790de8c959bedd46); `uploadHr` vrátí `true`; hodiny vracejí `now`.

**Požadovaný assert contract:** První [`HealthConnectForegroundSync.maybeSync`](../mobile/health-connect-popredi.md#symbol-7297624603d524f6) vrátí `HcSyncOutcome.synced`, nahrané dny jsou v pořadí 2026-09-07, 2026-09-03, 2026-09-05, 2026-09-06 a marker zůstane 2026-09-03. Po vyprázdnění prázdných dnů, posunu o 6 h 1 min a dalším `maybeSync` nahrané dny obsahují 2026-09-04 a marker je 2026-09-06.

**Meze:** Výsledek druhého `maybeSync` se nekontroluje. Komentář o brzdě 6 h odpovídá posunu v kódu. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-5dd918163fa15373"></a>
#### 3.9 Obecný spánek s navazujícími fázemi dá celou noc 8 h, fáze se sečtou zvlášť

**ID:** `SYMBOL-5dd918163fa15373` · **Volání `test`:** ř. 385 · **Callback:** `386–398` · **Skupina:** [`main.@group:4`](#symbol-fb5db4fd64a75264) · **Původní název:** `⭐ 23:00–23:30 obecný spánek, pak LIGHT/DEEP/REM/LIGHT do 07:00 ⇒ 8 h (dřív 30 min)`

**Příprava:** [`main.@group:4.parse`](#symbol-d69daaa1da26b3de) s 5 úseky z [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b) a časy z [`main.@group:4.t`](#symbol-72a20f7f1ed8bde9): obecný spánek 23:00–23:30, lehký 23:30–1:00, hluboký 1:00–3:00, REM 3:00–5:00 a lehký 5:00–7:00.

**Požadovaný assert contract:** `sleepDurationSeconds` je 28800, `deepSleepSeconds` 7200, `remSleepSeconds` 7200 a `lightSleepSeconds` 12600.

**Meze:** Obecný spánek se do lehkého spánku nepočítá; jiné pořadí úseků se nezkouší. „Dřív 30 min“ z názvu je historie. Vazba: [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union).

<a id="symbol-e2d35d76d70611bd"></a>
#### 3.10 Tytéž intervaly s prvním úsekem lehkým dají také 8 h

**ID:** `SYMBOL-e2d35d76d70611bd` · **Volání `test`:** ř. 400 · **Callback:** `400–410` · **Skupina:** [`main.@group:4`](#symbol-fb5db4fd64a75264) · **Původní název:** `kontrola: tytéž intervaly, první úsek LIGHT ⇒ 8 h`

**Příprava:** [`main.@group:4.parse`](#symbol-d69daaa1da26b3de) s úseky z [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b) a časy z [`main.@group:4.t`](#symbol-72a20f7f1ed8bde9): lehký 23:00–23:30, lehký 23:30–1:00, hluboký 1:00–3:00, REM 3:00–5:00 a lehký 5:00–7:00.

**Požadovaný assert contract:** `sleepDurationSeconds` je 28800 a `lightSleepSeconds` 14400.

**Meze:** Hluboký a REM spánek se zde nekontrolují. Vazba: [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union).

<a id="symbol-1a604eca3e3086ec"></a>
#### 3.11 Jediný obecný spánek 23:00–7:00 dá 8 h a fáze `null`

**ID:** `SYMBOL-1a604eca3e3086ec` · **Volání `test`:** ř. 412 · **Callback:** `413–421` · **Skupina:** [`main.@group:4`](#symbol-fb5db4fd64a75264) · **Původní název:** `kontrola: jediný obecný spánek 23:00–07:00 ⇒ 8 h, fáze null`

**Příprava:** [`main.@group:4.parse`](#symbol-d69daaa1da26b3de) s jediným obecným spánkem z [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b) od 23:00 do 7:00 ([`main.@group:4.t`](#symbol-72a20f7f1ed8bde9)).

**Požadovaný assert contract:** `sleepDurationSeconds` je 28800; hluboký, REM i lehký spánek jsou `null`.

**Meze:** Jiné délky noci se nezkoušejí. Vazba: [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union).

<a id="symbol-b2695649c9e53279"></a>
#### 3.12 Překryv obecného spánku Samsungu a fází Garminu se o téže noci započítá jednou

**ID:** `SYMBOL-b2695649c9e53279` · **Volání `test`:** ř. 423 · **Callback:** `424–433` · **Skupina:** [`main.@group:4`](#symbol-fb5db4fd64a75264) · **Původní název:** `⛔ dva zdroje o téže noci se ⛔ nesčítají (překryv jednou)`

**Příprava:** [`main.@group:4.parse`](#symbol-d69daaa1da26b3de) s obecným spánkem 23:00–7:00 ze zdroje `com.sec.android.app.shealth` a s fázemi výchozího zdroje Garmin: lehký 23:00–1:00, hluboký 1:00–3:00, REM 3:00–7:00 (úseky z [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b), časy z [`main.@group:4.t`](#symbol-72a20f7f1ed8bde9)).

**Požadovaný assert contract:** `sleepDurationSeconds` je 28800.

**Meze:** Fáze se nekontrolují. Vazba: [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union).

<a id="symbol-11bc4d168eb3e82b"></a>
#### 3.13 Bez spánkových záznamů je spánek neznámý (`null`), ne 0

**ID:** `SYMBOL-11bc4d168eb3e82b` · **Volání `test`:** ř. 435 · **Callback:** `435–438` · **Skupina:** [`main.@group:4`](#symbol-fb5db4fd64a75264) · **Původní název:** `žádný spánek ⇒ null („nevíme"), ⛔ ne 0`

**Příprava:** [`main.@group:4.parse`](#symbol-d69daaa1da26b3de) s prázdným seznamem.

**Požadovaný assert contract:** `sleepDurationSeconds` je `null`.

**Meze:** Fáze se nekontrolují. Vazba: [CALC-HC-MOBILE-SLEEP-UNION](../../technika/health-connect-sluzba.md#calc-hc-mobile-sleep-union).

### Vlastní pomocné definice a registrace

<a id="symbol-790de8c959bedd46"></a>
#### `_iso`

**ID:** `SYMBOL-790de8c959bedd46` · **Umístění:** `38–40` · **Role:** pomocná definice

Vrátí datum ve tvaru `yyyy-MM-dd` (rok, měsíc a den doplněné nulami). Podle výskytu jména ve zdroji ho používá 1 z 13 případů modulu (č. 3.8).

<a id="symbol-41aec08ce27250c6"></a>
#### `main`

**ID:** `SYMBOL-41aec08ce27250c6` · **Umístění:** `42–440` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru, vezme výchozí `BinaryMessenger` testovací vazby a deklaruje počítadlo `poradi` pro identifikátory bodů. Lokální `void main()` registruje `setUp`, `tearDown` a 4 skupiny a definuje lokální funkce [`main.mockNative`](#symbol-15865cf0d3c476bb), [`main.settle`](#symbol-c3e1dca3a71867ae), [`main.bod`](#symbol-50215160462f1add); volajícím je testovací framework.

<a id="symbol-15865cf0d3c476bb"></a>
#### `main.mockNative`

**ID:** `SYMBOL-15865cf0d3c476bb` · **Umístění:** `48–50` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-41aec08ce27250c6)

Lokální funkce `main`: nastaví předanou obsluhu kanálu `com.glucobite.mobile/health_connect` na výchozím `BinaryMessenger`, hodnotou `null` ji zruší. Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 3.1, 3.2, 3.3, 3.4); dále registrace [`main.@tearDown:1`](#symbol-5a3603e1b8d9d3be).

<a id="symbol-3e9b236a21113a4f"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-3e9b236a21113a4f` · **Volání:** ř. 52 · **Umístění:** `52–56` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby, hodiny `HealthConnectService.clock` na `DateTime.now` a zavolá `HealthConnectService.debugResetGuardProcess()`.

<a id="symbol-5a3603e1b8d9d3be"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-5a3603e1b8d9d3be` · **Volání:** ř. 58 · **Umístění:** `58–62` · **Role:** registrační kořen

Po každém případu zruší mock kanálu přes [`main.mockNative`](#symbol-15865cf0d3c476bb), vrátí hodiny na `DateTime.now` a znovu zavolá `debugResetGuardProcess()`.

<a id="symbol-c3e1dca3a71867ae"></a>
#### `main.settle`

**ID:** `SYMBOL-c3e1dca3a71867ae` · **Umístění:** `65–69` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-41aec08ce27250c6)

Lokální funkce `main`: asynchronně opakuje `Future.delayed(Duration.zero)` nejvýš 200krát, dokud předaná podmínka neplatí. Vypršení nehlásí a nic nevrací. Podle výskytu jména ve zdroji ho používají 3 z 13 případů modulu (č. 3.1, 3.2, 3.4).

<a id="symbol-88103c400c716995"></a>
#### `main.@group:1`

**ID:** `SYMBOL-88103c400c716995` · **Volání:** ř. 73 · **Umístění:** `73–215` · **Role:** registrační kořen

Skupina `M08 — souběžná volání nejsou pád Health Connectu` registruje 4 případy (č. 3.1, 3.2, 3.3, 3.4).

<a id="symbol-50215160462f1add"></a>
#### `main.bod`

**ID:** `SYMBOL-50215160462f1add` · **Umístění:** `221–240` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-41aec08ce27250c6)

Lokální funkce `main`: sestaví `HealthDataPoint` s číselnou hodnotou, typem, jednotkou a časy od–do; `uuid` je `v4e-` a rostoucí `poradi`, platforma Health Connect, zařízení `hodinky`, zdroj `zdroj` a jméno zdroje výchozí `com.garmin.android.apps.connectmobile` (lze přepsat). Podle výskytu jména ve zdroji ho žádný z 13 případů modulu nepoužívá přímo; používají ho helper [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b), registrace [`main.@group:2`](#symbol-4dfdef9b962b3a2d).

<a id="symbol-4dfdef9b962b3a2d"></a>
#### `main.@group:2`

**ID:** `SYMBOL-4dfdef9b962b3a2d` · **Volání:** ř. 244 · **Umístění:** `244–282` · **Role:** registrační kořen

Skupina `M13 — kroky bez oprávnění jsou „nevíme", ⛔ ne 0` registruje 2 případy (č. 3.5, 3.6) a definuje lokální funkci [`main.@group:2.parse`](#symbol-53ea6c3b52327815). Deklaruje den 17. 9. 2026 a tepový bod 72 tepů/min v 8:00 z [`main.bod`](#symbol-50215160462f1add).

<a id="symbol-53ea6c3b52327815"></a>
#### `main.@group:2.parse`

**ID:** `SYMBOL-53ea6c3b52327815` · **Umístění:** `254–266` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-4dfdef9b962b3a2d)

Lokální funkce skupiny: z mockovaných předvoleb zavolá `parseData` s prázdnými kroky, spánkem, saturací a kaloriemi, s tepovým bodem skupiny, dnem skupiny a předaným `stepsReadGranted`. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 3.5, 3.6).

<a id="symbol-46a654cdf22c95ca"></a>
#### `main.@group:3`

**ID:** `SYMBOL-46a654cdf22c95ca` · **Volání:** ř. 286 · **Umístění:** `286–347` · **Role:** registrační kořen

Skupina `M14 — prázdné čtení dne ⛔ neoznačí den za doplněný` registruje 2 případy (č. 3.7, 3.8).

<a id="symbol-fb5db4fd64a75264"></a>
#### `main.@group:4`

**ID:** `SYMBOL-fb5db4fd64a75264` · **Volání:** ř. 351 · **Umístění:** `351–439` · **Role:** registrační kořen

Skupina `INT14 — obecný spánek + fáze = celá noc` registruje 5 případů (č. 3.9, 3.10, 3.11, 3.12, 3.13) a definuje lokální funkce [`main.@group:4.t`](#symbol-72a20f7f1ed8bde9), [`main.@group:4.spanek`](#symbol-4c5497781ab0eb8b), [`main.@group:4.parse`](#symbol-d69daaa1da26b3de). Deklaruje den 23. 9. 2026.

<a id="symbol-72a20f7f1ed8bde9"></a>
#### `main.@group:4.t`

**ID:** `SYMBOL-72a20f7f1ed8bde9` · **Umístění:** `353–355` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-fb5db4fd64a75264)

Lokální funkce skupiny: vrátí čas; hodina od 18 výš patří k 22. 9. 2026, nižší k 23. 9. 2026, minuta je volitelná (výchozí 0). Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 3.9, 3.10, 3.11, 3.12).

<a id="symbol-4c5497781ab0eb8b"></a>
#### `main.@group:4.spanek`

**ID:** `SYMBOL-4c5497781ab0eb8b` · **Umístění:** `357–370` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-fb5db4fd64a75264)

Lokální funkce skupiny: sestaví spánkový bod přes [`main.bod`](#symbol-50215160462f1add) s jednotkou minut, hodnotou 0 a výchozím zdrojem Garmin Connect (lze přepsat). Podle výskytu jména ve zdroji ho používají 4 z 13 případů modulu (č. 3.9, 3.10, 3.11, 3.12).

<a id="symbol-d69daaa1da26b3de"></a>
#### `main.@group:4.parse`

**ID:** `SYMBOL-d69daaa1da26b3de` · **Umístění:** `372–383` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-fb5db4fd64a75264)

Lokální funkce skupiny: z mockovaných předvoleb zavolá `parseData` s předaným spánkem, ostatními seznamy prázdnými a dnem skupiny; `stepsReadGranted` nepředává. Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 3.9, 3.10, 3.11, 3.12, 3.13).

## Modul 4: `health_connect_cteni_selhalo_pa_p2_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_cteni_selhalo_pa_p2_test.dart`

Případy volají skutečný [`HealthConnectService.fetchDayData`](../mobile/health-connect-sluzba.md#symbol-ee692f14ef1a4cdb) a [`HealthConnectService.parseData`](../mobile/health-connect-sluzba.md#symbol-4b65a08ea78df7d3); čtení typů Health Connectu nahrazuje `HealthConnectService.debugTypesReader` nastavený na čtečku z [`_ctecka`](#symbol-709355db3d2011ed), která pro vybrané typy vyhodí `PlatformException` s kódem `HEALTH_CONNECT_NATIVE`. Nativní kanál aplikace mockuje `setUp`. Doplňování dnů zkouší [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651) s callbacky a [`hcWithReadFailures`](../mobile/health-connect-popredi.md#symbol-bb20a32f375c8dfb). Poslední případ čte zdroj forku `HealthDataReader.kt` jako text. Hlavička souboru (ř. 1–17) popisuje balík PA-P2: selhání čtení se má lišit od prázdných dat; věty o dřívějším chování forku jsou historické. Konstanta `_vsechnyTypy` (ř. 47–58) je podle doc komentáře množina typů, které služba čte; službu test v tomto bodě nečte.

### Dohledatelné test cases

<a id="symbol-cb9f8bddd2eccec0"></a>
#### 4.1 Při selhání čtení kroků a přečteném tepu jsou kroky neznámé a den nese selhání `steps`

**ID:** `SYMBOL-cb9f8bddd2eccec0` · **Volání `test`:** ř. 157 · **Callback:** `158–177` · **Skupina:** [`main.@group:1`](#symbol-c5788d47a7af843a) · **Původní název:** `⭐ READ_STEPS uděleno, kroky hodí výjimku, tep je ⇒ steps null (dřív 0)`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) s tepem dne a se selháním typu `STEPS`; `fetchDayData` pro včerejšek (26. 9. 2026).

**Požadovaný assert contract:** Den není `null`; `steps` je `null`, `avgHeartRate` je 72, řada tepu má 1 bod a [`hcReadFailures`](../mobile/health-connect-popredi.md#symbol-856b4049a7b439c7) vrátí `{HcReadGroup.steps}`.

**Meze:** Ostatní skupiny dne se nekontrolují. Komentář o 9 000 krocích v Garminu je modelová situace; Garmin se nevolá. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-0920e0d2f8c3f442"></a>
#### 4.2 Prázdně, ale úspěšně přečtené kroky s tepem zůstanou naměřenou nulou

**ID:** `SYMBOL-0920e0d2f8c3f442` · **Volání `test`:** ř. 179 · **Callback:** `180–193` · **Skupina:** [`main.@group:1`](#symbol-c5788d47a7af843a) · **Původní název:** `kontrola: kroky se přečetly prázdné, tep je ⇒ 0 zůstává měření`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) s tepem dne, bez selhání.

**Požadovaný assert contract:** `steps` je 0 a `hcReadFailures` je prázdné.

**Meze:** Tep se zde nekontroluje. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-5850da579e4cc05f"></a>
#### 4.3 `parseData` se selháním skupiny kroků a s tepem vrátí kroky `null`

**ID:** `SYMBOL-5850da579e4cc05f` · **Volání `test`:** ř. 195 · **Callback:** `195–209` · **Skupina:** [`main.@group:1`](#symbol-c5788d47a7af843a) · **Původní název:** `parseData: readFailed {steps} + tep + READ_STEPS ⇒ null`

**Příprava:** `parseData` z mockovaných předvoleb s tepem dne, ostatními seznamy prázdnými a `readFailed: {HcReadGroup.steps}`.

**Požadovaný assert contract:** `steps` je `null` a `hcReadFailures` vrátí `{HcReadGroup.steps}`.

**Meze:** `stepsReadGranted` se nepředává; název předpokládá udělené `READ_STEPS`, platí výchozí hodnota parametru, kterou test nečte. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-0e914fcc47b1d919"></a>
#### 4.4 Při selhání spánku platí přečtené kroky, spánek je neznámý a den nese selhání `sleep`

**ID:** `SYMBOL-0e914fcc47b1d919` · **Volání `test`:** ř. 215 · **Callback:** `216–231` · **Skupina:** [`main.@group:2`](#symbol-ceea49e4c8f86ca6) · **Původní název:** `⭐ selže spánek ⇒ kroky/tep platí, spánek null, den nese readFailed {sleep}`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) s kroky (1234) a tepem a se selháním typu `SLEEP_ASLEEP`.

**Požadovaný assert contract:** Den není `null`, `steps` je 1234, `sleepDurationSeconds` je `null` a `hcReadFailures` vrátí `{HcReadGroup.sleep}`.

**Meze:** Selhává jen typ `SLEEP_ASLEEP`; tep z názvu („kroky/tep platí“) se nekontroluje. Vazba: případ ověřuje převod selhaného čtení skupiny na neznámou hodnotu a značku selhání; vlastní CALC karta pro jiné skupiny než kroky není.

<a id="symbol-c01e5b749d48c12f"></a>
#### 4.5 Při selhání klidového tepu zůstanou řada tepu a průměr

**ID:** `SYMBOL-c01e5b749d48c12f` · **Volání `test`:** ř. 233 · **Callback:** `233–248` · **Skupina:** [`main.@group:2`](#symbol-ceea49e4c8f86ca6) · **Původní název:** `selže klidový tep ⇒ řada tepu a průměr zůstávají`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) s tepem a klidovým tepem a se selháním typu `RESTING_HEART_RATE`.

**Požadovaný assert contract:** `restingHeartRate` je `null`, `avgHeartRate` 72, řada tepu má 1 bod a `hcReadFailures` vrátí `{HcReadGroup.restingHeartRate}`.

**Meze:** Ostatní skupiny dne se nekontrolují. Vazba: případ ověřuje převod selhaného čtení skupiny na neznámou hodnotu a značku selhání; vlastní CALC karta pro jiné skupiny než kroky není.

<a id="symbol-8361b8698b4e6ecf"></a>
#### 4.6 Při selhání čtení všech typů je den `null`

**ID:** `SYMBOL-8361b8698b4e6ecf` · **Volání `test`:** ř. 250 · **Callback:** `251–260` · **Skupina:** [`main.@group:2`](#symbol-ceea49e4c8f86ca6) · **Původní název:** `selže VŠECHNO ⇒ den null (doplňování se zastaví jako dřív)`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) bez dat a se selháním typů z konstanty `_vsechnyTypy`.

**Požadovaný assert contract:** `fetchDayData` vrátí `null`.

**Meze:** Že se doplňování zastaví „jako dřív“, je jen v názvu; doplňování se zde nespouští. Vazba: případ ověřuje převod selhaného čtení skupiny na neznámou hodnotu a značku selhání; vlastní CALC karta pro jiné skupiny než kroky není.

<a id="symbol-7b72e9ebe78e0722"></a>
#### 4.7 Bez selhání je seznam selhání prázdný

**ID:** `SYMBOL-7b72e9ebe78e0722` · **Volání `test`:** ř. 262 · **Callback:** `262–276` · **Skupina:** [`main.@group:2`](#symbol-ceea49e4c8f86ca6) · **Původní název:** `kontrola: nic neselže ⇒ readFailed prázdné`

**Příprava:** `debugTypesReader` z [`_ctecka`](#symbol-709355db3d2011ed) s kroky, tepem a klidovým tepem, bez selhání.

**Požadovaný assert contract:** `steps` je 1234, `restingHeartRate` 55 a `hcReadFailures` je prázdné.

**Meze:** Spánek a saturace se nekontrolují. Vazba: případ ověřuje převod selhaného čtení skupiny na neznámou hodnotu a značku selhání; vlastní CALC karta pro jiné skupiny než kroky není.

<a id="symbol-6d811804f2ab5282"></a>
#### 4.8 Den se selhaným spánkem se odešle bez nuly, marker na něm stojí a po obnově se den dočte

**ID:** `SYMBOL-6d811804f2ab5282` · **Volání `test`:** ř. 282 · **Callback:** `283–339` · **Skupina:** [`main.@group:3`](#symbol-3e42e5289ed51d64) · **Původní název:** `⭐ D-3 se spánkem, který selhal: pošle se (bez nuly), marker stojí na D-4; po obnově HC jde dál`

**Příprava:** Čas 7. 9. 2026 10:00, marker `PrefKeys.hcBackfilledThroughDay` 2026-09-03. `HealthConnectForegroundSync` s callbacky: `fetchDay` vrací pro 2026-09-04, dokud `spanekSelhava`, přes `hcWithReadFailures` den s 800 kroky a selháním spánku, jinak den s 1000 kroky a 28800 s spánku (dny porovnává přes [`_iso`](#symbol-aa8d742f7d1078b2)); `uploadDaily` ukládá do mapy `nahrano`.

**Požadovaný assert contract:** První `maybeSync` vrátí `HcSyncOutcome.synced`; nahraný 2026-09-04 má 800 kroků a spánek `null`; klíče obsahují 2026-09-05 a 2026-09-06; marker zůstane 2026-09-03. Po `spanekSelhava = false`, posunu o 6 h 1 min a dalším `maybeSync` má 2026-09-04 spánek 28800 s, marker je 2026-09-06 a `PrefKeys.hcEmptyDayAttempts` chybí.

**Meze:** Výsledek druhého `maybeSync` se nekontroluje. Že server slučuje přes COALESCE, je jen důvod aserce; server se nevolá. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-891d342c28663b65"></a>
#### 4.9 Den, jehož čtení selhává pokaždé, po 3 neúplných pokusech marker pustí dál

**ID:** `SYMBOL-891d342c28663b65` · **Volání `test`:** ř. 341 · **Callback:** `342–376` · **Skupina:** [`main.@group:3`](#symbol-3e42e5289ed51d64) · **Původní název:** `⭐ selhává POKAŽDÉ ⇒ po 3 pokusech (O-V4O-1) marker jde dál — žádný nekonečný cyklus`

**Příprava:** Marker 2026-09-03; `fetchDay` vrací pro 2026-09-04 vždy den s 800 kroky a selháním spánku (porovnání přes [`_iso`](#symbol-aa8d742f7d1078b2)), jinak 1000 kroků. Proběhnou 3 `maybeSync` s posunem o 6 h 1 min.

**Požadovaný assert contract:** Po prvním i druhém běhu je marker 2026-09-03; po třetím je `HealthConnectForegroundSync.prazdnyDenPokusu` 3 a marker 2026-09-06.

**Meze:** Návratové hodnoty `maybeSync` se nekontrolují; „žádný nekonečný cyklus“ dokládá jen posun markeru po třetím běhu. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-027c677958041d5e"></a>
#### 4.10 Text forku: `getData` při výjimce odpovídá chybou `safeReplyError`, ne prázdným seznamem

**ID:** `SYMBOL-027c677958041d5e` · **Volání `test`:** ř. 381 · **Callback:** `382–398` · **Původní název:** `⭐ fork: HealthDataReader.getData při výjimce odpovídá CHYBOU (safeReplyError), ⛔ ne prázdným seznamem`

**Příprava:** Soubor `third_party/health/android/src/main/kotlin/cachet/plugins/health/HealthDataReader.kt` se čte relativně k pracovnímu adresáři `mobile`; úsek od `fun getData(call: MethodCall, result: Result)` po `fun getDataByUUID(`.

**Požadovaný assert contract:** Začátek úseku existuje a konec leží za ním; úsek obsahuje `safeReplyError(result, "getData(` a neobsahuje `result.success(emptyList`.

**Meze:** Textová kontrola zdroje forku: Kotlin se nespouští a nekontroluje se, že `safeReplyError` je právě ve větvi výjimky. Vazba: případ čte zdrojový soubor forku jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-aa8d742f7d1078b2"></a>
#### `_iso`

**ID:** `SYMBOL-aa8d742f7d1078b2` · **Umístění:** `41–43` · **Role:** pomocná definice

Vrátí datum ve tvaru `yyyy-MM-dd` (rok, měsíc a den doplněné nulami). Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 4.8, 4.9).

<a id="symbol-6e15aaf4d071bf33"></a>
#### `_bod`

**ID:** `SYMBOL-6e15aaf4d071bf33` · **Umístění:** `60–78` · **Role:** pomocná definice

Sestaví `HealthDataPoint` s číselnou hodnotou, typem, jednotkou a časy od–do; `uuid` je `pa-p2-` a rostoucí proměnná modulu `_poradi`, platforma Health Connect, zařízení `hodinky`, zdroj `zdroj` a jméno zdroje `com.garmin.android.apps.connectmobile`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používá ho registrace [`main`](#symbol-1a663093d0260a2d).

<a id="symbol-709355db3d2011ed"></a>
#### `_ctecka`

**ID:** `SYMBOL-709355db3d2011ed` · **Umístění:** `80–103` · **Role:** pomocná definice

Doc komentář na ř. 80–81, deklarace na ř. 82: vrátí čtečku typů `HcTypesReader` nad mapou `data` (typ → body) a množinou typů `selze` (výchozí prázdná); chování vrácené closure je níže v tabulce vnořených funkcí. Podle výskytu jména ve zdroji ho používá 6 z 10 případů modulu (č. 4.1, 4.2, 4.4, 4.5, 4.6, 4.7).

<a id="symbol-1a663093d0260a2d"></a>
#### `main`

**ID:** `SYMBOL-1a663093d0260a2d` · **Umístění:** `105–399` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vezme `BinaryMessenger`, deklaruje „dnes“ 27. 9. 2026 10:00 a „včera“ 26. 9. 2026 a body z [`_bod`](#symbol-6e15aaf4d071bf33) za včerejšek: tep 72 tepů/min v 8:00, kroky 1234 mezi 9:00 a 10:00 a klidový tep 55 tepů/min v 7:00. Lokální `void main()` registruje `setUp`, `tearDown`, 3 skupiny a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-ae91b374e152ce9e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-ae91b374e152ce9e` · **Volání:** ř. 136 · **Umístění:** `136–145` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby, hodiny služby na „dnes“, zavolá `debugResetGuardProcess()` a nastaví mock kanálu `com.glucobite.mobile/health_connect`.

<a id="symbol-1a4d947379f6b170"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-1a4d947379f6b170` · **Volání:** ř. 147 · **Umístění:** `147–152` · **Role:** registrační kořen

Po každém případu zruší mock kanálu, vynuluje `HealthConnectService.debugTypesReader`, vrátí hodiny na `DateTime.now` a zavolá `debugResetGuardProcess()`.

<a id="symbol-c5788d47a7af843a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-c5788d47a7af843a` · **Volání:** ř. 156 · **Umístění:** `156–210` · **Role:** registrační kořen

Skupina `PA-P2 (a) — čtení kroků selže, tep projde ⇒ kroky null` registruje 3 případy (č. 4.1, 4.2, 4.3).

<a id="symbol-ceea49e4c8f86ca6"></a>
#### `main.@group:2`

**ID:** `SYMBOL-ceea49e4c8f86ca6` · **Volání:** ř. 214 · **Umístění:** `214–277` · **Role:** registrační kořen

Skupina `PA-P2 (b) — selže jen část typů ⇒ den je neúplný` registruje 4 případy (č. 4.4, 4.5, 4.6, 4.7).

<a id="symbol-3e42e5289ed51d64"></a>
#### `main.@group:3`

**ID:** `SYMBOL-3e42e5289ed51d64` · **Volání:** ř. 281 · **Umístění:** `281–377` · **Role:** registrační kořen

Skupina `PA-P2 (b) — doplňování: neúplný den drží marker` registruje 2 případy (č. 4.8, 4.9).

## Modul 5: `health_connect_dedup_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_dedup_test.dart`

Případy volají čisté produkční funkce deduplikace [`sumWithoutOverlap`](../mobile/health-connect-deduplikace.md#symbol-4ce71a3371b3c49c), [`orderBySourcePriority`](../mobile/health-connect-deduplikace.md#symbol-8b289633e79a8a9f), [`dedupInstant`](../mobile/health-connect-deduplikace.md#symbol-e2273fd577bf840d) a třídu [`IntervalCoverage`](../mobile/health-connect-deduplikace.md#symbol-aa29da56bb2fe1e2) nad syntetickými vzorky [`SourceSample`](../mobile/health-connect-deduplikace.md#symbol-b392d8dee58d1b1c) z [`main.sample`](#symbol-22c5fcc1e188f02d) a [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f); čas `t0` je 4. 8. 2026 12:00 UTC. Doc komentář na ř. 4–12 je formálně připojený k `main` (AUD8-042) a popisuje cíl: překryv zdrojů se nesčítá opakovaně a mezera pokrytá jen jiným zdrojem se neztratí.

### Dohledatelné test cases

<a id="symbol-fae73d59dbd73d56"></a>
#### 5.1 Vzorky jediného zdroje se sečtou beze změny

**ID:** `SYMBOL-fae73d59dbd73d56` · **Volání `test`:** ř. 32 · **Callback:** `32–38` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `jeden zdroj se sečte beze změny`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Watch` 0–10 min s hodnotou 500 a 10–20 min s hodnotou 300.

**Požadovaný assert contract:** `sumWithoutOverlap` vrátí 800.

**Meze:** Navazující okna bez mezery; mezera uvnitř jediného zdroje se nezkouší. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-7eee1d1afa10bf08"></a>
#### 5.2 Tatáž aktivita z různých zdrojů se nezapočítá opakovaně

**ID:** `SYMBOL-7eee1d1afa10bf08` · **Volání `test`:** ř. 40 · **Callback:** `40–47` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `tatáž aktivita ze dvou zdrojů se NEzdvojí`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Watch` 0–10 min (500) a 10–30 min (900), `Phone` 0–10 min (480).

**Požadovaný assert contract:** Výsledek je 1400; důvod aserce uvádí, že prostý součet by byl 1880.

**Meze:** Že má souvisle měřící zdroj vyšší prioritu, uvádí jen komentář ř. 43; pořadí zdrojů se zde přímo nekontroluje. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-5f78e78c4fd20afb"></a>
#### 5.3 Mezera pokrytá jen jiným zdrojem se neztratí

**ID:** `SYMBOL-5f78e78c4fd20afb` · **Volání `test`:** ř. 49 · **Callback:** `49–57` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `mezera, kterou pokryl jen druhý zdroj, se NEZTRATÍ`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Watch` 0–20 min (1000) a 40–60 min (1000), `Phone` 20–40 min (400).

**Požadovaný assert contract:** Výsledek je 2400.

**Meze:** Komentář o hodinkách odložených přes oběd je modelová situace. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-b9471bf26b6b84e6"></a>
#### 5.4 Částečný překryv se započítá poměrnou částí nepokrytého okna

**ID:** `SYMBOL-b9471bf26b6b84e6` · **Volání `test`:** ř. 59 · **Callback:** `59–68` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `částečný překryv se započítá poměrnou částí`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Watch` 0–10 min (600) a 20–30 min (600), `Phone` 5–15 min (200).

**Požadovaný assert contract:** Výsledek je 1300.

**Meze:** Komentář ř. 60–61 (polovina okna telefonu je nová, tedy polovina kroků) odpovídá hodnotám v kódu; jiný podíl překryvu se nezkouší. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-5688b2074ed414d9"></a>
#### 5.5 Při úplné shodě pokrytí i počtu záznamů rozhodne abeceda, nezávisle na pořadí vstupu

**ID:** `SYMBOL-5688b2074ed414d9` · **Volání `test`:** ř. 70 · **Callback:** `70–79` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `při naprosté shodě rozhoduje abeceda — ale VŽDY stejně`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Zeta` 0–10 min (900) a `Alfa` 0–10 min (100); seznam se zkouší i obrácený.

**Požadovaný assert contract:** V původním i obráceném pořadí je výsledek 100 (vyhraje `Alfa`).

**Meze:** Zkoušejí se jen tyto zdroje. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-a435ff19c8489727"></a>
#### 5.6 Výsledek nezávisí na pořadí vstupu

**ID:** `SYMBOL-a435ff19c8489727` · **Volání `test`:** ř. 81 · **Callback:** `81–91` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `výsledek nezávisí na pořadí vstupu`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Phone` 0–10 min (480), `Watch` 0–10 min (500) a 10–30 min (900), `Phone` 25–35 min (200); seznam se zkouší i obrácený.

**Požadovaný assert contract:** Výsledek pro původní a obrácené pořadí je stejný.

**Meze:** Hodnota výsledku se nekontroluje; zkoušejí se jen tato pořadí. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-a5638c3bfacc9bfc"></a>
#### 5.7 Prázdný vstup dá 0

**ID:** `SYMBOL-a5638c3bfacc9bfc` · **Volání `test`:** ř. 93 · **Callback:** `93–95` · **Skupina:** [`main.@group:1`](#symbol-a6e1fce99b78fb7a) · **Původní název:** `prázdný vstup = 0`

**Příprava:** Prázdný konstantní seznam.

**Požadovaný assert contract:** `sumWithoutOverlap` vrátí 0.

**Meze:** Jen prázdný seznam. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-a4cbfaaf60be7dfc"></a>
#### 5.8 Zdroj s nejdelším pokrytím je první

**ID:** `SYMBOL-a4cbfaaf60be7dfc` · **Volání `test`:** ř. 99 · **Callback:** `99–105` · **Skupina:** [`main.@group:2`](#symbol-55bb28c8a3362717) · **Původní název:** `nejdéle měřící zdroj jde první (hlavní zařízení)`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Phone` 0–1 min (10) a `Watch` 0–30 min (100).

**Požadovaný assert contract:** První prvek z [`orderBySourcePriority`](../mobile/health-connect-deduplikace.md#symbol-8b289633e79a8a9f) má zdroj `Watch`.

**Meze:** Pořadí dalších prvků se nekontroluje. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-7d04e621f657c5f8"></a>
#### 5.9 Při shodném pokrytí rozhodne počet záznamů

**ID:** `SYMBOL-7d04e621f657c5f8` · **Volání `test`:** ř. 107 · **Callback:** `107–115` · **Skupina:** [`main.@group:2`](#symbol-55bb28c8a3362717) · **Původní název:** `při shodě rozhoduje počet záznamů, pak abeceda`

**Příprava:** [`main.sample`](#symbol-22c5fcc1e188f02d) `Bravo` 0–10 min a `Alfa` 0–5 min a 5–10 min (hodnoty 1).

**Požadovaný assert contract:** První prvek má zdroj `Alfa`.

**Meze:** Abeceda z názvu se zde neuplatní: `Alfa` vyhraje počtem záznamů i abecedou zároveň, takže případ tato pravidla neodliší. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-254b7c87b4e07b37"></a>
#### 5.10 Tentýž okamžik a metrika z různých zdrojů dá jediný vzorek

**ID:** `SYMBOL-254b7c87b4e07b37` · **Volání `test`:** ř. 130 · **Callback:** `130–136` · **Skupina:** [`main.@group:3`](#symbol-e36909d74915d042) · **Původní název:** `tentýž okamžik a metrika = jeden vzorek`

**Příprava:** [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f) `Watch` a `Phone` v sekundě 0 s metrikou `hr`.

**Požadovaný assert contract:** [`dedupInstant`](../mobile/health-connect-deduplikace.md#symbol-e2273fd577bf840d) vrátí 1 vzorek.

**Meze:** Který zdroj zůstane, se nekontroluje. Vazba: [CALC-HC-MOBILE-INSTANT-SELECTION](../../technika/health-connect-deduplikace.md#calc-hc-mobile-instant-selection).

<a id="symbol-892110a032d6289b"></a>
#### 5.11 Různé metriky ve stejné sekundě zůstanou zachované

**ID:** `SYMBOL-892110a032d6289b` · **Volání `test`:** ř. 138 · **Callback:** `138–144` · **Skupina:** [`main.@group:3`](#symbol-e36909d74915d042) · **Původní název:** `různé metriky ve stejnou vteřinu zůstanou obě`

**Příprava:** [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f) `Watch` v sekundě 0 s metrikami `hr` a `resting_hr`.

**Požadovaný assert contract:** Výstup má 2 vzorky.

**Meze:** Jen tyto metriky. Vazba: [CALC-HC-MOBILE-INSTANT-SELECTION](../../technika/health-connect-deduplikace.md#calc-hc-mobile-instant-selection).

<a id="symbol-07379e6997c6c173"></a>
#### 5.12 Vzorky o sekundu vedle se nesloučí

**ID:** `SYMBOL-07379e6997c6c173` · **Volání `test`:** ř. 146 · **Callback:** `146–153` · **Skupina:** [`main.@group:3`](#symbol-e36909d74915d042) · **Původní název:** `vzorek o vteřinu vedle se NIKDY nesloučí`

**Příprava:** [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f) `Watch` `hr` v sekundách 0, 1 a 2.

**Požadovaný assert contract:** Výstup má 3 vzorky.

**Meze:** „Nikdy“ je jen v názvu; zkoušejí se jen tyto sekundy. Vazba: [CALC-HC-MOBILE-INSTANT-SELECTION](../../technika/health-connect-deduplikace.md#calc-hc-mobile-instant-selection).

<a id="symbol-30ab287e020de1ad"></a>
#### 5.13 Výstup je seřazený podle času

**ID:** `SYMBOL-30ab287e020de1ad` · **Volání `test`:** ř. 155 · **Callback:** `155–165` · **Skupina:** [`main.@group:3`](#symbol-e36909d74915d042) · **Původní název:** `výstup je seřazený v čase`

**Příprava:** [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f) `Watch` `hr` v sekundách 20, 0 a 10.

**Požadovaný assert contract:** Časy `from` výstupu jsou `t0`, `t0` + 10 s a `t0` + 20 s.

**Meze:** Kontroluje se jen pořadí časů. Vazba: [CALC-HC-MOBILE-INSTANT-SELECTION](../../technika/health-connect-deduplikace.md#calc-hc-mobile-instant-selection).

<a id="symbol-467848fcde50726e"></a>
#### 5.14 Druhé zabrání téhož intervalu vrátí 0

**ID:** `SYMBOL-467848fcde50726e` · **Volání `test`:** ř. 169 · **Callback:** `169–175` · **Skupina:** [`main.@group:4`](#symbol-9980cdb797db5176) · **Původní název:** `druhé zabrání téhož intervalu vrátí 0`

**Příprava:** Nové [`IntervalCoverage`](../mobile/health-connect-deduplikace.md#symbol-aa29da56bb2fe1e2); [`IntervalCoverage.claimSeconds`](../mobile/health-connect-deduplikace.md#symbol-204a5cd1a809ccba) pro `t0` až `t0` + 30 min opakovaně.

**Požadovaný assert contract:** První volání vrátí 1800, druhé 0.

**Meze:** Zkouší se jediný interval. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-1febce206bfc19a8"></a>
#### 5.15 Částečně pokrytý interval vrátí jen nepokrytou část

**ID:** `SYMBOL-1febce206bfc19a8` · **Volání `test`:** ř. 177 · **Callback:** `177–185` · **Skupina:** [`main.@group:4`](#symbol-9980cdb797db5176) · **Původní název:** `vrátí jen nepokrytou část`

**Příprava:** Zabrání `t0` až `t0` + 10 min, pak `t0` + 5 min až `t0` + 15 min.

**Požadovaný assert contract:** Druhé volání vrátí 300.

**Meze:** Výsledek prvního volání se nekontroluje. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-c907ad03857ac1b4"></a>
#### 5.16 Fáze spánku z různých zdrojů přes tutéž půlhodinu se započítají jednou

**ID:** `SYMBOL-c907ad03857ac1b4` · **Volání `test`:** ř. 187 · **Callback:** `188–196` · **Skupina:** [`main.@group:4`](#symbol-9980cdb797db5176) · **Původní název:** `fáze spánku ze dvou zdrojů přes tutéž půlhodinu = jedna půlhodina`

**Příprava:** Jedno pokrytí; zabrání `t0` až `t0` + 30 min pro hluboký spánek a znovu pro lehký.

**Požadovaný assert contract:** Součet výsledků je 1800.

**Meze:** Fáze jsou jen jména proměnných; typ spánku se službě nepředává. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

<a id="symbol-19e854d420231a5a"></a>
#### 5.17 Nulový a obrácený interval vrátí 0

**ID:** `SYMBOL-19e854d420231a5a` · **Volání `test`:** ř. 198 · **Callback:** `198–202` · **Skupina:** [`main.@group:4`](#symbol-9980cdb797db5176) · **Původní název:** `nulový a obrácený interval vrátí 0`

**Příprava:** Zabrání `t0` až `t0` a `t0` + 5 min až `t0`.

**Požadovaný assert contract:** Každé z volání vrátí 0.

**Meze:** Stav pokrytí po těchto voláních se nekontroluje. Vazba: [CALC-HC-MOBILE-INTERVAL-WEIGHT](../../technika/health-connect-deduplikace.md#calc-hc-mobile-interval-weight).

### Vlastní pomocné definice a registrace

<a id="symbol-2a93e53eb31348c3"></a>
#### `main`

**ID:** `SYMBOL-2a93e53eb31348c3` · **Umístění:** `4–204` · **Role:** registrační kořen

Doc komentář na ř. 4–12, deklarace na ř. 13: registrační kořen; deklaruje čas `t0` 4. 8. 2026 12:00 UTC. Lokální `void main()` registruje 4 skupiny a definuje lokální funkci [`main.sample`](#symbol-22c5fcc1e188f02d); volajícím je testovací framework.

<a id="symbol-22c5fcc1e188f02d"></a>
#### `main.sample`

**ID:** `SYMBOL-22c5fcc1e188f02d` · **Umístění:** `16–29` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-2a93e53eb31348c3)

Lokální funkce `main`: sestaví `SourceSample` se zdrojem, časy `t0` + zadané minuty od a do, hodnotou a metrikou (výchozí `steps`). Podle výskytu jména ve zdroji ho používá 8 z 17 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.8, 5.9).

<a id="symbol-a6e1fce99b78fb7a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-a6e1fce99b78fb7a` · **Volání:** ř. 31 · **Umístění:** `31–96` · **Role:** registrační kořen

Skupina `sumWithoutOverlap` registruje 7 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7).

<a id="symbol-55bb28c8a3362717"></a>
#### `main.@group:2`

**ID:** `SYMBOL-55bb28c8a3362717` · **Volání:** ř. 98 · **Umístění:** `98–116` · **Role:** registrační kořen

Skupina `orderBySourcePriority` registruje 2 případy (č. 5.8, 5.9).

<a id="symbol-e36909d74915d042"></a>
#### `main.@group:3`

**ID:** `SYMBOL-e36909d74915d042` · **Volání:** ř. 118 · **Umístění:** `118–166` · **Role:** registrační kořen

Skupina `dedupInstant` registruje 4 případy (č. 5.10, 5.11, 5.12, 5.13) a definuje lokální funkci [`main.@group:3.instant`](#symbol-f4fa05ceaae2b92f).

<a id="symbol-f4fa05ceaae2b92f"></a>
#### `main.@group:3.instant`

**ID:** `SYMBOL-f4fa05ceaae2b92f` · **Umístění:** `119–128` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-e36909d74915d042)

Lokální funkce skupiny: vrátí okamžitý `SourceSample` (od i do = `t0` + zadané sekundy) se zdrojem, hodnotou 60 a metrikou. Podle výskytu jména ve zdroji ho používají 4 z 17 případů modulu (č. 5.10, 5.11, 5.12, 5.13).

<a id="symbol-9980cdb797db5176"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9980cdb797db5176` · **Volání:** ř. 168 · **Umístění:** `168–203` · **Role:** registrační kořen

Skupina `IntervalCoverage` registruje 4 případy (č. 5.14, 5.15, 5.16, 5.17).

## Modul 6: `health_connect_foreground_sync_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_foreground_sync_test.dart`

Případy ověřují skutečný [`HealthConnectForegroundSync`](../mobile/health-connect-popredi.md#symbol-a22421fce8337651) s dvojníkem Health Connectu a serveru [`_Fake`](#symbol-f9f9a8ccb7e650d9) (bez pluginu a sítě) a s mockovanými předvolbami; službu sestavuje lokální funkce [`main.build`](#symbol-35bf256b920dd28e) nebo případ sám. Čas `now` je ve `setUp` 7. 9. 2026 10:00 a případy ho posouvají. Hlavička souboru (ř. 1–14) uvádí, proč se přenos dělá jen v popředí: chyba nativní vrstvy balíčku `health` by podle ní shodila proces s monitorováním a alarmem; je to tvrzení autora testu, test nativní vrstvu nespouští. Komentáře o stavu do 23. 9. jsou historické.

### Dohledatelné test cases

<a id="symbol-59fd5cc2abc0d828"></a>
#### 6.1 Probuzení do popředí přečte a odešle dnešek

**ID:** `SYMBOL-59fd5cc2abc0d828` · **Volání `test`:** ř. 125 · **Callback:** `125–133` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `⭐ probuzení do popředí pošle dnešek na server`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) bez selhání a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** [`HealthConnectForegroundSync.maybeSync`](../mobile/health-connect-popredi.md#symbol-7297624603d524f6) vrátí `HcSyncOutcome.synced`; čtené i nahrané dny obsahují 2026-09-07.

**Meze:** Doplňování minulých dnů se zde nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-70123bf3db9d3e9b"></a>
#### 6.2 Druhé probuzení do 20 minut se do Health Connectu nepodívá

**ID:** `SYMBOL-70123bf3db9d3e9b` · **Volání `test`:** ř. 135 · **Callback:** `136–150` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `⛔ druhé probuzení do 20 minut se do Health Connectu vůbec nepodívá`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9), služba z [`main.build`](#symbol-35bf256b920dd28e); první `maybeSync`, pak posun o 19 minut.

**Požadovaný assert contract:** Druhý `maybeSync` vrátí `HcSyncOutcome.throttled` a počet čtených dnů se nezmění.

**Meze:** Zkouší se jen 19 minut; komentář o přepínání oken je záměr autora. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-da648f98cbdcba94"></a>
#### 6.3 Po 20 minutách se dnešek odešle znovu

**ID:** `SYMBOL-da648f98cbdcba94` · **Volání `test`:** ř. 152 · **Callback:** `152–161` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `po 20 minutách se pošle znovu`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9), služba z [`main.build`](#symbol-35bf256b920dd28e); první `maybeSync`, posun o 20 minut a druhý `maybeSync`.

**Požadovaný assert contract:** Druhý běh vrátí `HcSyncOutcome.synced` a mezi nahranými dny je 2026-09-07 právě 2×.

**Meze:** Hranice se zkouší jen přesně na 20 minutách. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-dbaa78feddfbd4ac"></a>
#### 6.4 Parametr `force` brzdu obejde

**ID:** `SYMBOL-dbaa78feddfbd4ac` · **Volání `test`:** ř. 163 · **Callback:** `163–169` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `` ⭐ `force` brzdu obejde (ruční stažení prstem) ``

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9), služba z [`main.build`](#symbol-35bf256b920dd28e); první `maybeSync` a hned `maybeSync(force: true)`.

**Požadovaný assert contract:** Druhý běh vrátí `HcSyncOutcome.synced`.

**Meze:** Počet čtení a nahrání se nekontroluje; ruční stažení prstem je jen v názvu. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-b0bb7a8da26bc9da"></a>
#### 6.5 Odmítnutí serverem brzdu neposune a další probuzení to zkusí znovu

**ID:** `SYMBOL-b0bb7a8da26bc9da` · **Volání `test`:** ř. 171 · **Callback:** `172–182` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `⛔ server odmítl → brzda se NEPOSUNE a příště se to zkusí znovu`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) s odmítnutím dne 2026-09-07 serverem; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** První i druhý běh bez posunu času vrátí `HcSyncOutcome.uploadFailed` a čtené dny jsou 2.

**Meze:** Hodnoty markeru a razítka brzdy se nečtou. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-87665a9ae9cf0ec6"></a>
#### 6.6 Bez dat z Health Connectu se brzda neposune

**ID:** `SYMBOL-87665a9ae9cf0ec6` · **Volání `test`:** ř. 184 · **Callback:** `184–191` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `⛔ Health Connect nedal data → brzda se NEPOSUNE`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) bez dat pro 2026-09-07; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** První i druhý `maybeSync` vrátí `HcSyncOutcome.noData` a nic se nenahraje.

**Meze:** Počet čtení se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-cd7d790ad7ed674f"></a>
#### 6.7 Razítko posledního přenosu z budoucnosti brzdu nezamkne

**ID:** `SYMBOL-cd7d790ad7ed674f` · **Volání `test`:** ř. 193 · **Callback:** `194–202` · **Skupina:** [`main.@group:1`](#symbol-3a76c1053eaa5d38) · **Původní název:** `razítko z BUDOUCNOSTI (přenastavené hodiny) brzdu nezamkne napořád`

**Příprava:** Předvolba `hc_fg_last_sync_at` s časem 1. 1. 2027 v milisekundách; [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** `maybeSync` vrátí `HcSyncOutcome.synced`.

**Meze:** „Napořád“ je jen v názvu; zkouší se jediný běh. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-46e2423bc457876d"></a>
#### 6.8 Prázdná řada tepu se neposílá

**ID:** `SYMBOL-46e2423bc457876d` · **Volání `test`:** ř. 208 · **Callback:** `208–212` · **Skupina:** [`main.@group:2`](#symbol-49b5a1e7bfbe2e9f) · **Původní název:** `prázdná řada se ⛔ neposílá`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) bez řady tepu a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Po `maybeSync` je seznam velikostí přijatých dávek tepu prázdný.

**Meze:** Výsledek `maybeSync` se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-50e38f730555bfbe"></a>
#### 6.9 Výjimka při odeslání řady tepu neshodí denní souhrn

**ID:** `SYMBOL-50e38f730555bfbe` · **Volání `test`:** ř. 214 · **Callback:** `214–238` · **Skupina:** [`main.@group:2`](#symbol-49b5a1e7bfbe2e9f) · **Původní název:** `⭐ selhání řady tepu NESMÍ shodit denní souhrn`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) s výjimkou při odeslání tepu a bez brány; služba s vlastním `fetchDay` (den s 1000 kroky a jedním bodem tepu 60 v 8:00), s [`_Fake.uploadDaily`](#symbol-46f66c3b2d27a760) a [`_Fake.uploadHr`](#symbol-93b57288be8ffa78) dvojníka.

**Požadovaný assert contract:** `maybeSync` vrátí `HcSyncOutcome.synced` a nahrané dny obsahují 2026-09-07.

**Meze:** Že je tep „bonus“, je jen důvod aserce. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-d1769d38a883223f"></a>
#### 6.10 Výchozí strop dávky tepu je 2000 bodů

**ID:** `SYMBOL-d1769d38a883223f` · **Volání `test`:** ř. 247 · **Callback:** `247–251` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `strop dávky = strop serverového schématu (HRBatchCreate.points)`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** `HealthConnectForegroundSync.defaultHrBatchSize` je 2000.

**Meze:** Komentář ř. 248–249 odvozuje strop ze serverového schématu (`max_length=2000`); serverový soubor se v tomto balíku nečetl. Vazba: případ čte jen konstantu velikosti dávky; serverové schéma se nečetlo.

<a id="symbol-1419bfbd0531bc76"></a>
#### 6.11 Řada tepu se pošle i za každý doplněný den

**ID:** `SYMBOL-1419bfbd0531bc76` · **Volání `test`:** ř. 253 · **Callback:** `253–265` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⭐ řada tepu se pošle i za každý doplněný den`

**Příprava:** Marker `hc_backfilled_through_day` 2026-09-04; [`_Fake`](#symbol-f9f9a8ccb7e650d9) s generátorem 100 bodů z [`_hr`](#symbol-628175b41513c49a) na den; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Nahrané dny i dny přijatých dávek tepu jsou v pořadí 2026-09-07, 2026-09-04, 2026-09-05, 2026-09-06.

**Meze:** Výsledek `maybeSync` se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-ce3142fd7ab9313b"></a>
#### 6.12 Den s víc než 2000 body jde po dávkách beze ztráty

**ID:** `SYMBOL-ce3142fd7ab9313b` · **Volání `test`:** ř. 267 · **Callback:** `267–275` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⭐ den s víc než 2000 body jde po dávkách, nic se neztratí`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) s 4500 body z [`_hr`](#symbol-628175b41513c49a) jen pro 2026-09-07 (den porovnává přes [`_iso`](#symbol-7db48e5c7aa8e93c)); služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Velikosti přijatých dávek jsou 2000, 2000 a 500 a den každé z nich je 2026-09-07.

**Meze:** Časy bodů z [`_hr`](#symbol-628175b41513c49a) se nekontrolují. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-2e6c4e5f141522cb"></a>
#### 6.13 Menší velikost dávky z parametru stránkuje stejně

**ID:** `SYMBOL-2e6c4e5f141522cb` · **Volání `test`:** ř. 277 · **Callback:** `277–291` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `menší dávka (parametr) stránkuje stejně`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) s 250 body z [`_hr`](#symbol-628175b41513c49a) pro 2026-09-07; služba sestavená v případu s [`_Fake.fetchDay`](#symbol-48985c6f32f3381a), [`_Fake.uploadDaily`](#symbol-46f66c3b2d27a760), [`_Fake.uploadHr`](#symbol-93b57288be8ffa78) a `hrBatchSize: 100`.

**Požadovaný assert contract:** Velikosti přijatých dávek jsou 100, 100 a 50.

**Meze:** Dny dávek se nekontrolují. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-5c31b1e276b11934"></a>
#### 6.14 Po odmítnuté dávce se zbytek řady tepu neposílá

**ID:** `SYMBOL-5c31b1e276b11934` · **Volání `test`:** ř. 293 · **Callback:** `294–308` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⛔ po odmítnuté dávce se zbytek řady NEPOSÍLÁ (server zrovna nebere)`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) přijme 1 dávku; 4500 bodů z [`_hr`](#symbol-628175b41513c49a) pro 2026-09-07; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** `maybeSync` vrátí `HcSyncOutcome.synced` a přijatá je jen dávka 2000 bodů.

**Meze:** Komentář ř. 297–300 je poznámka k zápisu kaskády v Dartu, ne k chování služby. Že se třetí dávka nezkouší, dokládá jen seznam přijatých dávek. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-6784706a7d43395a"></a>
#### 6.15 Odmítnutá řada tepu za doplněný den nezastaví doplňování ani souhrn

**ID:** `SYMBOL-6784706a7d43395a` · **Volání `test`:** ř. 310 · **Callback:** `311–329` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⭐ selhání řady tepu za doplněný den NESMÍ zastavit doplňování ani shodit souhrn`

**Příprava:** Marker 2026-09-04; [`_Fake`](#symbol-f9f9a8ccb7e650d9) odmítne řadu tepu dne 2026-09-05; 100 bodů z [`_hr`](#symbol-628175b41513c49a) na den; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** `maybeSync` vrátí `HcSyncOutcome.synced`; nahrané dny jsou 2026-09-07, 2026-09-04, 2026-09-05, 2026-09-06; dny přijatých dávek tepu 2026-09-07, 2026-09-04, 2026-09-06; marker je 2026-09-06.

**Meze:** Zkouší se jediný odmítnutý den. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-9314c021782b58b6"></a>
#### 6.16 Výjimka z řady tepu při doplňování nezastaví souhrny ani marker

**ID:** `SYMBOL-9314c021782b58b6` · **Volání `test`:** ř. 331 · **Callback:** `332–344` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⭐ výjimka z řady tepu při doplňování — souhrny a marker jedou dál`

**Příprava:** Marker 2026-09-05; [`_Fake`](#symbol-f9f9a8ccb7e650d9) s výjimkou při odeslání tepu a se 100 body z [`_hr`](#symbol-628175b41513c49a) na den; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** `maybeSync` vrátí `HcSyncOutcome.synced`; nahrané dny jsou 2026-09-07, 2026-09-05, 2026-09-06 a marker je 2026-09-06.

**Meze:** Dny přijatých dávek tepu se nekontrolují. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-6a6f355b326eb978"></a>
#### 6.17 Doplnění se zastaví na dni bez dat; řada tepu za pozdější dny se neposílá a marker stojí

**ID:** `SYMBOL-6a6f355b326eb978` · **Volání `test`:** ř. 346 · **Callback:** `347–360` · **Skupina:** [`main.@group:3`](#symbol-bf2ed685f4ec782e) · **Původní název:** `⛔ doplnění se dál zastaví na dni, který Health Connect nedal — řada tepu za pozdější dny se ⛔ neposílá a marker stojí`

**Příprava:** Marker 2026-09-04; [`_Fake`](#symbol-f9f9a8ccb7e650d9) bez dat pro 2026-09-05 a se 100 body z [`_hr`](#symbol-628175b41513c49a) na den; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Dny přijatých dávek tepu jsou 2026-09-07 a 2026-09-04; marker zůstane 2026-09-04.

**Meze:** Výsledek `maybeSync` a nahrané souhrny se nekontrolují. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-4d163fbd408f2e45"></a>
#### 6.18 Čerstvá instalace doplní 7 uzavřených dnů a dnešek

**ID:** `SYMBOL-4d163fbd408f2e45` · **Volání `test`:** ř. 366 · **Callback:** `366–381` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `⭐ čerstvá instalace doplní 7 uzavřených dnů + dnešek`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e), bez markeru.

**Požadovaný assert contract:** Nahrané dny jsou v pořadí 2026-09-07 (dnešek první), 2026-08-31 a 2026-09-01 až 2026-09-06.

**Meze:** Výsledek `maybeSync` se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-b93057203726d27d"></a>
#### 6.19 Starý marker nevede k doplnění dál než 7 dní

**ID:** `SYMBOL-b93057203726d27d` · **Volání `test`:** ř. 383 · **Callback:** `384–395` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `⛔ dál než 7 dní se nechodí, i když je marker prehistorický`

**Příprava:** Marker 2026-01-01; [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Nahrané dny kromě 2026-09-07 jsou 7 a první z nich je 2026-08-31.

**Meze:** Prostřední dny se jednotlivě nekontrolují. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-fc24c6c64dfb2a7f"></a>
#### 6.20 Poslední doplněný den se pošle znovu

**ID:** `SYMBOL-fc24c6c64dfb2a7f` · **Volání `test`:** ř. 397 · **Callback:** `398–408` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `⭐ poslední doplněný den se pošle ZNOVU (Garmin dopisuje spánek ráno)`

**Příprava:** Marker 2026-09-06; [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Nahrané dny jsou 2026-09-07 a 2026-09-06.

**Meze:** Že Garmin dopisuje spánek ráno, je jen důvod v názvu. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-7dcb03154a7f9e3e"></a>
#### 6.21 Dny bez otevření aplikace se doplní

**ID:** `SYMBOL-7dcb03154a7f9e3e` · **Volání `test`:** ř. 410 · **Callback:** `410–420` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `dva dny bez otevření appky se doplní`

**Příprava:** Marker 2026-09-04; [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Nahrané dny jsou 2026-09-07, 2026-09-04, 2026-09-05 a 2026-09-06.

**Meze:** Marker po běhu se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-3643ca739945540b"></a>
#### 6.22 Doplnění se zastaví na dni bez dat a marker se přes něj neposune

**ID:** `SYMBOL-3643ca739945540b` · **Volání `test`:** ř. 422 · **Callback:** `423–434` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `⛔ doplnění se zastaví na dni, který Health Connect nedal — a marker se neposune přes něj`

**Příprava:** Marker 2026-09-04; [`_Fake`](#symbol-f9f9a8ccb7e650d9) bez dat pro 2026-09-05; služba z [`main.build`](#symbol-35bf256b920dd28e).

**Požadovaný assert contract:** Nahrané dny jsou 2026-09-07 a 2026-09-04; marker zůstane 2026-09-04.

**Meze:** Výsledek `maybeSync` se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-6c7d5ef93027bc25"></a>
#### 6.23 Doplnění má vlastní brzdu 6 h, dnešek se posílá dál

**ID:** `SYMBOL-6c7d5ef93027bc25` · **Volání `test`:** ř. 436 · **Callback:** `437–455` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `doplnění má VLASTNÍ, pomalejší brzdu (6 h) — dnešek jede dál`

**Příprava:** Marker 2026-09-06; [`_Fake`](#symbol-f9f9a8ccb7e650d9), služba z [`main.build`](#symbol-35bf256b920dd28e); `maybeSync`, posun o 30 minut, `maybeSync`, posun o 6 h a `maybeSync`.

**Požadovaný assert contract:** Po druhém běhu je 2026-09-07 mezi nahranými 2× a 2026-09-06 1×; po třetím běhu je 2026-09-06 2×.

**Meze:** Dnešek po třetím běhu se nekontroluje. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-b10f2c2008e3b94a"></a>
#### 6.24 Dnešek se do markeru doplněných dnů nezapisuje

**ID:** `SYMBOL-b10f2c2008e3b94a` · **Volání `test`:** ř. 457 · **Callback:** `458–464` · **Skupina:** [`main.@group:4`](#symbol-1a5bcb7659e96a42) · **Původní název:** `⛔ dnešek se do markeru doplněných dnů NEZAPISUJE (ještě neskončil)`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) a služba z [`main.build`](#symbol-35bf256b920dd28e), bez markeru.

**Požadovaný assert contract:** Po `maybeSync` je marker 2026-09-06.

**Meze:** Jen čerstvá instalace. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

<a id="symbol-2644c5a2df610a6c"></a>
#### 6.25 `onBackground` zruší časovač

**ID:** `SYMBOL-2644c5a2df610a6c` · **Volání `test`:** ř. 480 · **Callback:** `480–491` · **Skupina:** [`main.@group:5`](#symbol-60ac1a8c904d2724) · **Původní název:** `⭐ onBackground zruší časovač — ⛔ z pozadí se HC nevolá`

**Příprava:** [`main.@group:5.seedThrottled`](#symbol-4dd5400a9993e7c7); služba z [`main.build`](#symbol-35bf256b920dd28e) s novým [`_Fake`](#symbol-f9f9a8ccb7e650d9); [`HealthConnectForegroundSync.onForeground`](../mobile/health-connect-popredi.md#symbol-094a1fb1ac900a4d).

**Požadovaný assert contract:** Po `onForeground` je `isPolling` `true`, po [`HealthConnectForegroundSync.onBackground`](../mobile/health-connect-popredi.md#symbol-20df929d324136dd) `false`; nakonec `dispose`.

**Meze:** Že se z pozadí Health Connect nevolá, je jen v názvu; volání se nepozorují. Vazba: případ ověřuje jen časovač životního cyklu; nejde o výpočet.

<a id="symbol-6b48ac260b59d610"></a>
#### 6.26 Opakované `onForeground` nenasadí druhý časovač

**ID:** `SYMBOL-6b48ac260b59d610` · **Volání `test`:** ř. 493 · **Callback:** `493–500` · **Skupina:** [`main.@group:5`](#symbol-60ac1a8c904d2724) · **Původní název:** `opakované onForeground nenasadí druhý časovač`

**Příprava:** [`main.@group:5.seedThrottled`](#symbol-4dd5400a9993e7c7); služba z [`main.build`](#symbol-35bf256b920dd28e) s novým [`_Fake`](#symbol-f9f9a8ccb7e650d9); `onForeground` opakovaně.

**Požadovaný assert contract:** `isPolling` je `true`; nakonec `dispose`.

**Meze:** Počet časovačů se přímo nepozoruje; aserce je jen `isPolling`, který by platil i při druhém časovači. Vazba: případ ověřuje jen časovač životního cyklu; nejde o výpočet.

<a id="symbol-bec2ff5f277c95dc"></a>
#### 6.27 Souběžné volání `maybeSync` se nespustí podruhé

**ID:** `SYMBOL-bec2ff5f277c95dc` · **Volání `test`:** ř. 502 · **Callback:** `502–515` · **Skupina:** [`main.@group:5`](#symbol-60ac1a8c904d2724) · **Původní název:** `⛔ souběžné volání se nespustí dvakrát`

**Příprava:** [`_Fake`](#symbol-f9f9a8ccb7e650d9) s bránou `Completer`; služba z [`main.build`](#symbol-35bf256b920dd28e); první `maybeSync` se spustí a [`_until`](#symbol-8969d3c8317d5031) počká, až dvojník zapíše čtený den.

**Požadovaný assert contract:** Druhý `maybeSync` vrátí `HcSyncOutcome.alreadyRunning`; po otevření brány vrátí první běh `HcSyncOutcome.synced`.

**Meze:** Čeká se na podmínku s časovým stropem helperu, ne na pevný čas. Vazba: [CALC-HC-FOREGROUND-PROGRESS](../../technika/health-connect-popredi.md#calc-hc-foreground-progress).

### Vlastní pomocné definice a registrace

<a id="symbol-f9f9a8ccb7e650d9"></a>
#### `_Fake`

**ID:** `SYMBOL-f9f9a8ccb7e650d9` · **Umístění:** `23–88` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 23, deklarace na ř. 24: testovací dvojník Health Connectu a serveru bez pluginu a sítě. Drží dny, pro které „Health Connect nedá data“ (`dayFails`) a které „server odmítne“ (`uploadFails`), seznamy čtených a nahraných dnů, velikostí a dnů přijatých dávek tepu, přepínač výjimky `hrThrows`, dny odmítnuté řady tepu `hrRejectDays`, strop přijatých dávek `hrAcceptBatches`, generátor řady tepu `hrPoints` a volitelnou bránu `gate`. Podle výskytu jména ve zdroji ho používá 26 z 27 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 6.11, 6.12, 6.13, 6.14, 6.15, 6.16, 6.17, 6.18, 6.19, 6.20, 6.21, 6.22, 6.23, 6.24, 6.25, 6.26, 6.27); dále helper [`main.build`](#symbol-35bf256b920dd28e).

<a id="symbol-79e3718b212dda34"></a>
#### `_Fake.new`

**ID:** `SYMBOL-79e3718b212dda34` · **Umístění:** `25` · **Role:** konstruktor třídy · **Vlastník:** [`_Fake`](#symbol-f9f9a8ccb7e650d9)

Konstruktor s volitelnými množinami `dayFails` a `uploadFails` (výchozí prázdné).

<a id="symbol-2c6b0f62f709f4ed"></a>
#### `_Fake.hrFor`

**ID:** `SYMBOL-2c6b0f62f709f4ed` · **Umístění:** `51–52` · **Role:** člen třídy · **Vlastník:** [`_Fake`](#symbol-f9f9a8ccb7e650d9)

Vrátí řadu tepu z generátoru `hrPoints` pro den, nebo prázdný seznam, když generátor není nastaven.

<a id="symbol-48985c6f32f3381a"></a>
#### `_Fake.fetchDay`

**ID:** `SYMBOL-48985c6f32f3381a` · **Umístění:** `58–68` · **Role:** člen třídy · **Vlastník:** [`_Fake`](#symbol-f9f9a8ccb7e650d9)

Zapíše den (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) do seznamu čtených; je-li nastavena `gate`, počká na ni; pro den z `dayFails` vrátí `null`, jinak `HealthConnectData` s datem dne, 1000 kroky a řadou tepu z `hrFor`.

<a id="symbol-46f66c3b2d27a760"></a>
#### `_Fake.uploadDaily`

**ID:** `SYMBOL-46f66c3b2d27a760` · **Umístění:** `70–75` · **Role:** člen třídy · **Vlastník:** [`_Fake`](#symbol-f9f9a8ccb7e650d9)

Pro den z `uploadFails` (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) vrátí `false`; jinak den přidá do nahraných a vrátí `true`.

<a id="symbol-93b57288be8ffa78"></a>
#### `_Fake.uploadHr`

**ID:** `SYMBOL-93b57288be8ffa78` · **Umístění:** `77–87` · **Role:** člen třídy · **Vlastník:** [`_Fake`](#symbol-f9f9a8ccb7e650d9)

Při `hrThrows` vyhodí `StateError`; pro den prvního bodu (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) z `hrRejectDays` vrátí `false`; po dosažení `hrAcceptBatches` vrátí `false`; jinak zapíše velikost dávky a den a vrátí `true`.

<a id="symbol-7db48e5c7aa8e93c"></a>
#### `_iso`

**ID:** `SYMBOL-7db48e5c7aa8e93c` · **Umístění:** `90–92` · **Role:** pomocná definice

Vrátí datum ve tvaru `yyyy-MM-dd` (rok, měsíc a den doplněné nulami). Podle výskytu jména ve zdroji ho používají 4 z 27 případů modulu (č. 6.9, 6.12, 6.13, 6.14); dále helper [`_Fake`](#symbol-f9f9a8ccb7e650d9).

<a id="symbol-628175b41513c49a"></a>
#### `_hr`

**ID:** `SYMBOL-628175b41513c49a` · **Umístění:** `94–103` · **Role:** pomocná definice

Doc komentář na ř. 94–95, deklarace na ř. 96: vrátí zadaný počet bodů tepu v daném dni od půlnoci; do 1440 bodů po 60 s, nad 1440 bodů po 10 s; tep je 60 + index modulo 40. Doc komentář slibuje body po minutě a delší řady „po sekundách“, kód ale delší řady skládá po 10 s; platí kód (FIND-D3-1920). Podle výskytu jména ve zdroji ho používá 7 z 27 případů modulu (č. 6.11, 6.12, 6.13, 6.14, 6.15, 6.16, 6.17).

<a id="symbol-763070d73f1366f5"></a>
#### `main`

**ID:** `SYMBOL-763070d73f1366f5` · **Umístění:** `105–517` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a deklaruje pozdě nastavovaný čas `now`. Lokální `void main()` registruje `setUp` a 5 skupin a definuje lokální funkci [`main.build`](#symbol-35bf256b920dd28e); volajícím je testovací framework.

<a id="symbol-35bf256b920dd28e"></a>
#### `main.build`

**ID:** `SYMBOL-35bf256b920dd28e` · **Umístění:** `110–115` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-763070d73f1366f5)

Lokální funkce `main`: sestaví `HealthConnectForegroundSync` s metodami dvojníka [`_Fake.fetchDay`](#symbol-48985c6f32f3381a), [`_Fake.uploadDaily`](#symbol-46f66c3b2d27a760) a [`_Fake.uploadHr`](#symbol-93b57288be8ffa78) a s hodinami vracejícími `now`; ostatní parametry zůstanou výchozí. Podle výskytu jména ve zdroji ho používá 24 z 27 případů modulu (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.11, 6.12, 6.14, 6.15, 6.16, 6.17, 6.18, 6.19, 6.20, 6.21, 6.22, 6.23, 6.24, 6.25, 6.26, 6.27).

<a id="symbol-cd60a7c3c08bb79e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-cd60a7c3c08bb79e` · **Volání:** ř. 117 · **Umístění:** `117–120` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a `now` na 7. 9. 2026 10:00.

<a id="symbol-3a76c1053eaa5d38"></a>
#### `main.@group:1`

**ID:** `SYMBOL-3a76c1053eaa5d38` · **Volání:** ř. 124 · **Umístění:** `124–203` · **Role:** registrační kořen

Skupina `dnešek` registruje 7 případů (č. 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7).

<a id="symbol-49b5a1e7bfbe2e9f"></a>
#### `main.@group:2`

**ID:** `SYMBOL-49b5a1e7bfbe2e9f` · **Volání:** ř. 207 · **Umístění:** `207–239` · **Role:** registrační kořen

Skupina `řada tepu` registruje 2 případy (č. 6.8, 6.9).

<a id="symbol-bf2ed685f4ec782e"></a>
#### `main.@group:3`

**ID:** `SYMBOL-bf2ed685f4ec782e` · **Volání:** ř. 246 · **Umístění:** `246–361` · **Role:** registrační kořen

Skupina `řada tepu — minulé dny a stránkování` registruje 8 případů (č. 6.10, 6.11, 6.12, 6.13, 6.14, 6.15, 6.16, 6.17).

<a id="symbol-1a5bcb7659e96a42"></a>
#### `main.@group:4`

**ID:** `SYMBOL-1a5bcb7659e96a42` · **Volání:** ř. 365 · **Umístění:** `365–465` · **Role:** registrační kořen

Skupina `doplnění mezer` registruje 7 případů (č. 6.18, 6.19, 6.20, 6.21, 6.22, 6.23, 6.24).

<a id="symbol-60ac1a8c904d2724"></a>
#### `main.@group:5`

**ID:** `SYMBOL-60ac1a8c904d2724` · **Volání:** ř. 469 · **Umístění:** `469–516` · **Role:** registrační kořen

Skupina `životní cyklus` registruje 3 případy (č. 6.25, 6.26, 6.27) a definuje lokální funkci [`main.@group:5.seedThrottled`](#symbol-4dd5400a9993e7c7). Komentář ř. 470–472 mluví o případech s [`main.@group:5.seedThrottled`](#symbol-4dd5400a9993e7c7): brzdy jsou předvyplněné, takže `onForeground()` skončí na `throttled`.

<a id="symbol-4dd5400a9993e7c7"></a>
#### `main.@group:5.seedThrottled`

**ID:** `SYMBOL-4dd5400a9993e7c7` · **Umístění:** `473–478` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-60ac1a8c904d2724)

Lokální funkce skupiny: nastaví mockované předvolby s časem posledního přenosu dneška `hc_fg_last_sync_at` a posledního doplnění `hc_last_backfill_at` rovným `now`. Podle výskytu jména ve zdroji ho používají 2 z 27 případů modulu (č. 6.25, 6.26).

<a id="symbol-8969d3c8317d5031"></a>
#### `_until`

**ID:** `SYMBOL-8969d3c8317d5031` · **Umístění:** `519–531` · **Role:** pomocná definice

Doc komentář na ř. 519, deklarace na ř. 520: asynchronně opakuje `Future.delayed(Duration.zero)`, dokud podmínka neplatí; po překročení stropu (výchozí 5 s) vyhodí `StateError`. Podle výskytu jména ve zdroji ho používá 1 z 27 případů modulu (č. 6.27).

## Modul 7: `health_connect_nula_kroku_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_nula_kroku_test.dart`

Případy volají skutečný [`HealthConnectService.parseData`](../mobile/health-connect-sluzba.md#symbol-4b65a08ea78df7d3) přes lokální funkci [`main.parse`](#symbol-5e1add1bf78c41f5) nad syntetickými body Health Connectu z [`main.kroky`](#symbol-e34564a349ef19ff), [`main.tep`](#symbol-e9e6bb40058a8127), [`main.kalorie`](#symbol-f19c9973797ecbb1) a [`main.bod`](#symbol-0e3485f97023962a) pro den 17. 9. 2026; zdroj kroků se nastavuje mockovanými předvolbami. Hlavička souboru (ř. 1–26) popisuje opravu z doby, kdy nula kroků telefon neopouštěla, a jmenuje 3 důvody nuly: naměřenou nulu, den bez dat a preferovaný Garmin CIQ; čísla verzí a počty testů v ní jsou historické. Tvrzení o serverovém upsertu (COALESCE, `_ZERO_WITNESS`, `_ZERO_IS_REAL` ve `wearable_source_priority.py`) jsou tvrzení autora testu; serverový soubor se nečetl.

### Dohledatelné test cases

<a id="symbol-3d79705ff0348cec"></a>
#### 7.1 Den s krokovým záznamem a 0 kroky dá naměřenou nulu, ne `null`

**ID:** `SYMBOL-3d79705ff0348cec` · **Volání `test`:** ř. 114 · **Callback:** `115–123` · **Skupina:** [`main.@group:1`](#symbol-1b765b2b5b71cd4a) · **Původní název:** `HC ten den záznamy MĚL a kroků je 0 → ven jde 0, ⛔ ne null`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s krokovým bodem 0 z [`main.kroky`](#symbol-e34564a349ef19ff).

**Požadovaný assert contract:** `steps` je 0 a není `null`.

**Meze:** Zdroj kroků v předvolbách není nastaven; platí výchozí volba, kterou test nečte. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-c9962d26d168cc64"></a>
#### 7.2 Tepový záznam bez krokových záznamů doloží nulu kroků

**ID:** `SYMBOL-c9962d26d168cc64` · **Volání `test`:** ř. 125 · **Callback:** `125–132` · **Skupina:** [`main.@group:1`](#symbol-1b765b2b5b71cd4a) · **Původní název:** `⭐ svědkem nuly může být i TEP — zařízení bylo nasazené`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) jen s tepovým bodem 58 z [`main.tep`](#symbol-e9e6bb40058a8127).

**Požadovaný assert contract:** `steps` je 0.

**Meze:** Jiná metrika než tep jako svědek se zde nezkouší (viz případ 7.6). Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-fc502aa399938d51"></a>
#### 7.3 Nenulové kroky projdou beze změny

**ID:** `SYMBOL-fc502aa399938d51` · **Volání `test`:** ř. 134 · **Callback:** `135–138` · **Skupina:** [`main.@group:1`](#symbol-1b765b2b5b71cd4a) · **Původní název:** `nenulové kroky projdou beze změny (⛔ oprava nesmí nic ukousnout)`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s krokovým bodem 4200 z [`main.kroky`](#symbol-e34564a349ef19ff).

**Požadovaný assert contract:** `steps` je 4200.

**Meze:** Zkouší se jediný bod. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-77e47c256a19f94d"></a>
#### 7.4 Po deduplikaci překryvu zůstane 0 a je to pořád měření

**ID:** `SYMBOL-77e47c256a19f94d` · **Volání `test`:** ř. 140 · **Callback:** `140–156` · **Skupina:** [`main.@group:1`](#symbol-1b765b2b5b71cd4a) · **Původní název:** `⭐ dedup překryvu smí dát 0 — a ta 0 je pořád měření`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s nulovým krokovým bodem 600–630 minut z [`main.kroky`](#symbol-e34564a349ef19ff) a se stejným nulovým bodem ze zdroje `com.samsung.health` přímo z [`main.bod`](#symbol-0e3485f97023962a).

**Požadovaný assert contract:** `steps` je 0.

**Meze:** Hodnoty jsou nulové, takže prostý součet by dal stejný výsledek; případ deduplikaci nedokládá. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-fc0f120d29d32893"></a>
#### 7.5 Den bez jakýchkoli dat dá kroky `null`

**ID:** `SYMBOL-fc0f120d29d32893` · **Volání `test`:** ř. 162 · **Callback:** `162–168` · **Skupina:** [`main.@group:2`](#symbol-5997f419e4e8adc6) · **Původní název:** `HC ten den nemá VŮBEC NIC → ven jde null („nevíme")`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) bez argumentů.

**Požadovaný assert contract:** `steps` je `null`.

**Meze:** Důvod aserce („pacient se nehýbal“) je výklad autora testu. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-56ee4f60a5aa2c4d"></a>
#### 7.6 Samotné kalorie nulu kroků nedoloží

**ID:** `SYMBOL-56ee4f60a5aa2c4d` · **Volání `test`:** ř. 170 · **Callback:** `171–177` · **Skupina:** [`main.@group:2`](#symbol-5997f419e4e8adc6) · **Původní název:** `⛔ svědek musí být ze STEJNÉHO zdroje — spánek ani kalorie nestačí`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) jen s kalorickým bodem 2100 z [`main.kalorie`](#symbol-f19c9973797ecbb1).

**Požadovaný assert contract:** `steps` je `null`.

**Meze:** Název zmiňuje i spánek, případ ale předává jen kalorie; spánek jako svědek se nezkouší. „Ze stejného zdroje“ v názvu znamená krokový nebo tepový záznam (případ 7.2), ne stejnou aplikaci. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-f5e61b5744c77eec"></a>
#### 7.7 Při preferovaném Garmin CIQ se kroky z Health Connectu nečtou a jsou `null`

**ID:** `SYMBOL-f5e61b5744c77eec` · **Volání `test`:** ř. 183 · **Callback:** `184–197` · **Skupina:** [`main.@group:3`](#symbol-b7db3d2ddc4a45e6) · **Původní název:** `⭐ Garmin je preferovaný ⇒ HC se nečetl ⇒ null (⛔ 0 by na serveru PŘEMAZALA Garminovu hodnotu)`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s krokovým bodem 9000 z [`main.kroky`](#symbol-e34564a349ef19ff), tepovým bodem 60 z [`main.tep`](#symbol-e9e6bb40058a8127) a zdrojem kroků `HealthDataSource.garminCiq`.

**Požadovaný assert contract:** `steps` je `null` (ani 0, ani 9000).

**Meze:** Že by 0 na serveru přepsala hodnotu Garminu, je výklad komentáře; server se nevolá. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-ed4e733f54138996"></a>
#### 7.8 Volba „Health Connect“ nulu kroků doloží

**ID:** `SYMBOL-ed4e733f54138996` · **Volání `test`:** ř. 199 · **Callback:** `199–206` · **Skupina:** [`main.@group:3`](#symbol-b7db3d2ddc4a45e6) · **Původní název:** `volba „Health Connect" naopak nulu doložit SMÍ`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s krokovým bodem 0 z [`main.kroky`](#symbol-e34564a349ef19ff) a zdrojem `HealthDataSource.healthConnect`.

**Požadovaný assert contract:** `steps` je 0.

**Meze:** Jen nulová hodnota. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-b4afdc204ebe2801"></a>
#### 7.9 Volba „automaticky“ se u nuly kroků chová jako Health Connect

**ID:** `SYMBOL-b4afdc204ebe2801` · **Volání `test`:** ř. 208 · **Callback:** `208–211` · **Skupina:** [`main.@group:3`](#symbol-b7db3d2ddc4a45e6) · **Původní název:** `volba „automaticky" se chová jako Health Connect`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s krokovým bodem 0 z [`main.kroky`](#symbol-e34564a349ef19ff) a zdrojem `HealthDataSource.auto`.

**Požadovaný assert contract:** `steps` je 0.

**Meze:** Shoda s volbou Health Connect se dokládá jen touto hodnotou. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-01d9575eb16ed674"></a>
#### 7.10 Nula kalorií zůstane `null`, i když 0 kroků ve stejném dni projde jako 0

**ID:** `SYMBOL-01d9575eb16ed674` · **Volání `test`:** ř. 217 · **Callback:** `218–237` · **Skupina:** [`main.@group:4`](#symbol-9e7b8bc54c245899) · **Původní název:** `⭐ POJISTKA PROTI BUDOUCÍMU „SJEDNOCENÍ": 0 kcal zůstává null, i když 0 kroků ve stejném dni projde jako 0`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s nulovým krokovým bodem z [`main.kroky`](#symbol-e34564a349ef19ff) a nulovým kalorickým bodem z [`main.kalorie`](#symbol-f19c9973797ecbb1).

**Požadovaný assert contract:** `steps` je 0 a `calories` je `null`.

**Meze:** Komentář ř. 219–228 je pokyn budoucím úpravám testu a fyziologický výklad autora; aserce dokládá jen tento vstup. Vazba: [CALC-HC-MOBILE-STEP-ZERO](../../technika/health-connect-sluzba.md#calc-hc-mobile-step-zero).

<a id="symbol-5ddc391cd37f7b7c"></a>
#### 7.11 Nenulové kalorie projdou

**ID:** `SYMBOL-5ddc391cd37f7b7c` · **Volání `test`:** ř. 239 · **Callback:** `239–242` · **Skupina:** [`main.@group:4`](#symbol-9e7b8bc54c245899) · **Původní název:** `nenulové kalorie projdou normálně`

**Příprava:** [`main.parse`](#symbol-5e1add1bf78c41f5) s nulovým krokovým bodem z [`main.kroky`](#symbol-e34564a349ef19ff) a kalorickým bodem 2100 z [`main.kalorie`](#symbol-f19c9973797ecbb1).

**Požadovaný assert contract:** `calories` je 2100.

**Meze:** Kroky se zde nekontrolují. Vazba: případ ověřuje jen pole kalorií; vlastní CALC karta pro kalorie Health Connectu není.

### Vlastní pomocné definice a registrace

<a id="symbol-a3fc94c247b7e755"></a>
#### `main`

**ID:** `SYMBOL-a3fc94c247b7e755` · **Umístění:** `35–244` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, deklaruje den 17. 9. 2026 a počítadlo `poradi`. Lokální `void main()` registruje 4 skupiny a definuje lokální funkce [`main.bod`](#symbol-0e3485f97023962a), [`main.kroky`](#symbol-e34564a349ef19ff), [`main.tep`](#symbol-e9e6bb40058a8127), [`main.kalorie`](#symbol-f19c9973797ecbb1), [`main.parse`](#symbol-5e1add1bf78c41f5); volajícím je testovací framework.

<a id="symbol-0e3485f97023962a"></a>
#### `main.bod`

**ID:** `SYMBOL-0e3485f97023962a` · **Umístění:** `44–63` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-a3fc94c247b7e755)

Lokální funkce `main`: sestaví `HealthDataPoint` s typem, jednotkou, hodnotou a časy v minutách od začátku dne (`odMinut`, `doMinut`); `uuid` je `p` a rostoucí `poradi`, zařízení `pixel`, zdroj `fit` a jméno zdroje výchozí `com.google.android.apps.fitness` (lze přepsat). Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 7.4); dále helpery [`main.kroky`](#symbol-e34564a349ef19ff), [`main.tep`](#symbol-e9e6bb40058a8127), [`main.kalorie`](#symbol-f19c9973797ecbb1).

<a id="symbol-e34564a349ef19ff"></a>
#### `main.kroky`

**ID:** `SYMBOL-e34564a349ef19ff` · **Umístění:** `65–71` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-a3fc94c247b7e755)

Lokální funkce `main`: krokový bod přes [`main.bod`](#symbol-0e3485f97023962a) (jednotka `COUNT`) s výchozím oknem 600–660 minut. Podle výskytu jména ve zdroji ho používá 8 z 11 případů modulu (č. 7.1, 7.3, 7.4, 7.7, 7.8, 7.9, 7.10, 7.11).

<a id="symbol-e9e6bb40058a8127"></a>
#### `main.tep`

**ID:** `SYMBOL-e9e6bb40058a8127` · **Umístění:** `73–79` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-a3fc94c247b7e755)

Lokální funkce `main`: tepový bod přes [`main.bod`](#symbol-0e3485f97023962a) (tepy za minutu) v zadané minutě, výchozí 480. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 7.2, 7.7).

<a id="symbol-f19c9973797ecbb1"></a>
#### `main.kalorie`

**ID:** `SYMBOL-f19c9973797ecbb1` · **Umístění:** `81–87` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-a3fc94c247b7e755)

Lokální funkce `main`: kalorický bod přes [`main.bod`](#symbol-0e3485f97023962a) (kcal) s výchozím oknem 0–1439 minut. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 7.6, 7.10, 7.11).

<a id="symbol-5e1add1bf78c41f5"></a>
#### `main.parse`

**ID:** `SYMBOL-5e1add1bf78c41f5` · **Umístění:** `90–109` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-a3fc94c247b7e755)

Lokální funkce `main`: nastaví mockované předvolby, se zadaným zdrojem kroků i jeho klíč pod `HealthDataSourceKeys.steps`, a zavolá `parseData` s předanými kroky, tepem a kaloriemi, prázdným spánkem a saturací a dnem modulu; `stepsReadGranted` nepředává. Doc komentář ř. 89 uvádí, že jde o skutečný produkční `parseData`. Podle výskytu jména ve zdroji ho používá všech 11 případů modulu.

<a id="symbol-1b765b2b5b71cd4a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1b765b2b5b71cd4a` · **Volání:** ř. 113 · **Umístění:** `113–157` · **Role:** registrační kořen

Skupina `⭐ naměřená nula` registruje 4 případy (č. 7.1, 7.2, 7.3, 7.4).

<a id="symbol-5997f419e4e8adc6"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5997f419e4e8adc6` · **Volání:** ř. 161 · **Umístění:** `161–178` · **Role:** registrační kořen

Skupina `⛔ žádná data = null, ⛔ ne 0` registruje 2 případy (č. 7.5, 7.6).

<a id="symbol-b7db3d2ddc4a45e6"></a>
#### `main.@group:3`

**ID:** `SYMBOL-b7db3d2ddc4a45e6` · **Volání:** ř. 182 · **Umístění:** `182–212` · **Role:** registrační kořen

Skupina `⛔ preferovaný Garmin CIQ` registruje 3 případy (č. 7.7, 7.8, 7.9).

<a id="symbol-9e7b8bc54c245899"></a>
#### `main.@group:4`

**ID:** `SYMBOL-9e7b8bc54c245899` · **Volání:** ř. 216 · **Umístění:** `216–243` · **Role:** registrační kořen

Skupina `⛔⛔ kalorie NEDĚDÍ pravidlo kroků` registruje 2 případy (č. 7.10, 7.11).

## Modul 8: `health_connect_permissions_test.dart`

**Zdroj:** `mobile/test/core/services/health_connect_permissions_test.dart`

Případy ověřují stav oprávnění [`HealthConnectPermissionStatus`](../mobile/health-connect-sluzba.md#symbol-7d0e7563ce7f08e1) a výčet [`HealthPermissionGroup`](../mobile/health-connect-sluzba.md#symbol-e21dd6d802598c63), volbu hlášky [`healthConnectNotice`](../mobile/health-connect-sluzba.md#symbol-b216121b506aa06b) a metody [`HealthConnectService`](../mobile/health-connect-sluzba.md#symbol-8a82c750e63b6577) nad mockem nativního kanálu z lokální funkce [`main.mockNative`](#symbol-7dc0ff3f956fadbb). Konstanty `_steps` až `_calories` (ř. 25–30) jsou názvy 6 oprávnění `READ_*` a `_all` (ř. 32) jejich seznam. Případ 8.6 čte zdroj `MainActivity.kt` a `AndroidManifest.xml` jako text. Hlavička souboru (ř. 1–14) popisuje dřívější záměnu selhané kontroly s odebraným oprávněním a pojistku proti pádu procesu s monitorovací službou; je to historie a tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-760cbe45d274b5b6"></a>
#### 8.1 Výčet skupin oprávnění má 6 položek a jejich oprávnění Androidu se rovnají seznamu `_all`

**ID:** `SYMBOL-760cbe45d274b5b6` · **Volání `test`:** ř. 59 · **Callback:** `60–68` · **Skupina:** [`main.@group:1`](#symbol-d93862a1d0039bf6) · **Původní název:** `šest rodin = šest skutečných oprávnění (⛔ ne devět datových typů)`

**Příprava:** Bez přípravy; projekce `map` přes `HealthPermissionGroup.values`.

**Požadovaný assert contract:** `HealthPermissionGroup.values` má délku 6 a množina jejich `androidPermission` se rovná množině `_all`.

**Meze:** Kotlin strana se zde nečte (komentář ř. 61–62 to jen připomíná); viz případ 8.6. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-99fcc85012b9b702"></a>
#### 8.2 Při udělení všech 6 oprávnění je stav udělený a nic nechybí

**ID:** `SYMBOL-99fcc85012b9b702` · **Volání `test`:** ř. 70 · **Callback:** `70–76` · **Skupina:** [`main.@group:1`](#symbol-d93862a1d0039bf6) · **Původní název:** `všech šest → ✅ granted, nic nechybí`

**Příprava:** [`HealthConnectPermissionStatus.fromAndroidPermissions`](../mobile/health-connect-sluzba.md#symbol-83211568cdaf7506) s množinou `_all`.

**Požadovaný assert contract:** `isGranted` je `true`, `missing` prázdné, `canAttemptRead` `true` a `shouldAskForPermissions` `false`.

**Meze:** Jen úplná množina. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-0f5f1230e7d14320"></a>
#### 8.3 Částečné udělení řekne konkrétně, co chybí, a čtení nezakáže

**ID:** `SYMBOL-0f5f1230e7d14320` · **Volání `test`:** ř. 78 · **Callback:** `78–94` · **Skupina:** [`main.@group:1`](#symbol-d93862a1d0039bf6) · **Původní název:** `⭐ částečné udělení řekne KONKRÉTNĚ, co chybí`

**Příprava:** `fromAndroidPermissions` s kroky, spánkem, tepem a klidovým tepem.

**Požadovaný assert contract:** `isDenied` a `isPartial` jsou `true`; `missing` je přesně saturace a kalorie; `missingLabels` obsahuje „Saturace kyslíkem“ a „Spálené kalorie“; `canAttemptRead` `true` a `shouldAskForPermissions` `false`.

**Meze:** Zkouší se jediná částečná kombinace (4 ze 6). Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-9722fe2285b58b20"></a>
#### 8.4 Jen při 0 ze 6 oprávnění se vyzývá k udělení

**ID:** `SYMBOL-9722fe2285b58b20` · **Volání `test`:** ř. 96 · **Callback:** `96–102` · **Skupina:** [`main.@group:1`](#symbol-d93862a1d0039bf6) · **Původní název:** `0/6 = jediný stav, kde se vyzývá k udělení`

**Příprava:** `fromAndroidPermissions` s prázdnou množinou.

**Požadovaný assert contract:** `isDenied` `true`, `shouldAskForPermissions` `true`, `canAttemptRead` `false` a `missing` má 6 položek.

**Meze:** „Jediný stav“ z názvu dokládají jen tento a předchozí případy skupiny. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-a36a75fc7921fcde"></a>
#### 8.5 Neznámý stav se netváří jako odebrané ani udělené oprávnění

**ID:** `SYMBOL-a36a75fc7921fcde` · **Volání `test`:** ř. 104 · **Callback:** `104–113` · **Skupina:** [`main.@group:1`](#symbol-d93862a1d0039bf6) · **Původní název:** `⛔ „nevíme" se NESMÍ tvářit jako „nemáme" ani jako „máme"`

**Příprava:** [`HealthConnectPermissionStatus.unknown`](../mobile/health-connect-sluzba.md#symbol-2dde23b060eac2d8) s důvodem `kanál mlčel`.

**Požadovaný assert contract:** `isUnknown` `true`, `isDenied` a `isGranted` `false`, `canAttemptRead` `true` a `shouldAskForPermissions` `false`.

**Meze:** Komentáře „dotaz zadarmo neublíží“ a „žádná výzva“ jsou záměr autora. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-6dbda5435ff37221"></a>
#### 8.6 Seznam oprávnění se nerozejde mezi Dartem, Kotlinem a manifestem

**ID:** `SYMBOL-6dbda5435ff37221` · **Volání `test`:** ř. 118 · **Callback:** `118–157` · **Původní název:** `⭐ seznam oprávnění se nesmí tiše rozejít mezi Dartem a Kotlinem`

**Příprava:** Mapa `recordFor` přiřazuje 6 skupinám jméno záznamu Health Connectu. Čte se `android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt` a `android/app/src/main/AndroidManifest.xml` relativně k pracovnímu adresáři `mobile`; z Kotlinu se vezme okno 650 znaků od `private fun hcReadPermissions()`.

**Požadovaný assert contract:** Začátek funkce existuje. Pro každou skupinu je záznam v `recordFor`, okno obsahuje `getReadPermission(` se jménem záznamu a `::class` a manifest obsahuje `android:name=` s oprávněním skupiny. Počet `getReadPermission(` v okně se rovná počtu skupin.

**Meze:** Textová kontrola zdroje v okně pevné délky (komentář ř. 140–141 to zdůvodňuje konci řádků); funkčnost dotazu se nespouští. Žádost o oprávnění (podle karty níže přidává i `ExerciseSession`) se nekontroluje. Vazba: [CALC-ANDROID-HC-PERMISSIONS](../../medicina/libre-laboratorni-pravidla.md#calc-android-hc-permissions).

<a id="symbol-d182fbb345c9bccc"></a>
#### 8.7 Neznámý stav dá tichou hlášku `unknown`, ne kartu s výzvou

**ID:** `SYMBOL-d182fbb345c9bccc` · **Volání `test`:** ř. 162 · **Callback:** `162–170` · **Skupina:** [`main.@group:2`](#symbol-5742553d4ac6ea5b) · **Původní název:** `nevíme → tichá věta, ⛔ NIKDY karta „udělte oprávnění"`

**Příprava:** [`healthConnectNotice`](../mobile/health-connect-sluzba.md#symbol-b216121b506aa06b) s dostupným Health Connectem a stavem `unknown`.

**Požadovaný assert contract:** Výsledek je `HealthConnectNotice.unknown`.

**Meze:** Text hlášky se nekontroluje. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-37d7502027bd2add"></a>
#### 8.8 Při udělení všeho se nic neukáže

**ID:** `SYMBOL-37d7502027bd2add` · **Volání `test`:** ř. 172 · **Callback:** `172–181` · **Skupina:** [`main.@group:2`](#symbol-5742553d4ac6ea5b) · **Původní název:** `✅ vše uděleno → ⛔ nic neříkat`

**Příprava:** `healthConnectNotice` s dostupným Health Connectem a stavem ze všech oprávnění.

**Požadovaný assert contract:** Výsledek je `HealthConnectNotice.none`.

**Meze:** Jen tato kombinace. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-436d660d6ef766d5"></a>
#### 8.9 Při částečném udělení se ukáže hláška `partial`

**ID:** `SYMBOL-436d660d6ef766d5` · **Volání `test`:** ř. 183 · **Callback:** `183–192` · **Skupina:** [`main.@group:2`](#symbol-5742553d4ac6ea5b) · **Původní název:** `⚠️ částečně → „chybí …", ⛔ ne velká karta`

**Příprava:** `healthConnectNotice` s dostupným Health Connectem a stavem jen s kroky.

**Požadovaný assert contract:** Výsledek je `HealthConnectNotice.partial`.

**Meze:** Text „chybí …“ se nekontroluje. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-0c812aae98a868d2"></a>
#### 8.10 Při 0 ze 6 oprávnění se ukáže karta s výzvou

**ID:** `SYMBOL-0c812aae98a868d2` · **Volání `test`:** ř. 194 · **Callback:** `194–202` · **Skupina:** [`main.@group:2`](#symbol-5742553d4ac6ea5b) · **Původní název:** `⛔ 0/6 → karta s výzvou`

**Příprava:** `healthConnectNotice` s dostupným Health Connectem a stavem z prázdné množiny.

**Požadovaný assert contract:** Výsledek je `HealthConnectNotice.noPermission`.

**Meze:** Vzhled karty se nekontroluje. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-d14505cbcb9b3979"></a>
#### 8.11 Chybějící Health Connect dá jinou hlášku než chybějící oprávnění

**ID:** `SYMBOL-d14505cbcb9b3979` · **Volání `test`:** ř. 204 · **Callback:** `204–212` · **Skupina:** [`main.@group:2`](#symbol-5742553d4ac6ea5b) · **Původní název:** `Health Connect chybí → jiná hláška než „nemá oprávnění"`

**Příprava:** `healthConnectNotice` s nedostupným Health Connectem a stavem `unknown`.

**Požadovaný assert contract:** Výsledek je `HealthConnectNotice.notInstalled`.

**Meze:** Kombinace nedostupnosti s jiným stavem se nezkouší. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-1945c9696dd15037"></a>
#### 8.12 Odpověď systému určí přesně udělené skupiny

**ID:** `SYMBOL-1945c9696dd15037` · **Volání `test`:** ř. 218 · **Callback:** `218–233` · **Skupina:** [`main.@group:3`](#symbol-bd1e3aa9abb41da3) · **Původní název:** `systém odpověděl → přesně ví, co je udělené`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `isAvailable` `true`, `getGrantedPermissions` vrátí kroky a spánek.

**Požadovaný assert contract:** [`HealthConnectService.checkPermissions`](../mobile/health-connect-sluzba.md#symbol-b38115896d71234f) vrátí `isDenied`, `granted` je přesně kroky a spánek a `missing` má 4 položky.

**Meze:** Jiné kombinace se nezkoušejí. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-b17f3f62d6116ee9"></a>
#### 8.13 Chyba dotazu dá neznámý stav, ne odebrané oprávnění

**ID:** `SYMBOL-b17f3f62d6116ee9` · **Volání `test`:** ř. 235 · **Callback:** `235–249` · **Skupina:** [`main.@group:3`](#symbol-bd1e3aa9abb41da3) · **Původní název:** `⭐ CHYBA DOTAZU = nevíme, ⛔ NIKDY „oprávnění odebráno"`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `isAvailable` `true`, jinak vyhodí `PlatformException` s kódem `HC_ERROR`.

**Požadovaný assert contract:** `isUnknown` `true`, `isDenied` `false`, `canAttemptRead` `true` a `shouldAskForPermissions` `false`.

**Meze:** Komentář o častých výzvách k oprávnění popisuje stav před opravou. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-c698ea4cb6c05b84"></a>
#### 8.14 Bez kanálu v isolate je stav neznámý

**ID:** `SYMBOL-c698ea4cb6c05b84` · **Volání `test`:** ř. 251 · **Callback:** `252–261` · **Skupina:** [`main.@group:3`](#symbol-bd1e3aa9abb41da3) · **Původní název:** `⭐ kanál v tomhle isolate není → nevíme (a do pluginu se nesahá)`

**Příprava:** [`main.mockNative`](#symbol-7dc0ff3f956fadbb) s `null` (kanál neexistuje).

**Požadovaný assert contract:** `isUnknown` `true` a `isDenied` `false`.

**Meze:** Že se do pluginu nesahá, je jen v názvu; volání se nepočítají. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-3459d9e783fae780"></a>
#### 8.15 `hasPermissions` při neznámém stavu vrátí `true` („zkus číst“)

**ID:** `SYMBOL-3459d9e783fae780` · **Volání `test`:** ř. 263 · **Callback:** `263–271` · **Skupina:** [`main.@group:3`](#symbol-bd1e3aa9abb41da3) · **Původní název:** `hasPermissions() při ⟨nevíme⟩ vrací true = „zkus číst"`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `isAvailable` `true`, jinak `PlatformException` s kódem `HC_ERROR`.

**Požadovaný assert contract:** [`HealthConnectService.hasPermissions`](../mobile/health-connect-sluzba.md#symbol-a18338037ff6187c) vrátí `true`.

**Meze:** Komentář výslovně uvádí, že nejde o udělené oprávnění. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-bfc742402243be85"></a>
#### 8.16 `hasPermissions` při prokazatelných 0 ze 6 vrátí `false`

**ID:** `SYMBOL-bfc742402243be85` · **Volání `test`:** ř. 273 · **Callback:** `273–281` · **Skupina:** [`main.@group:3`](#symbol-bd1e3aa9abb41da3) · **Původní název:** `hasPermissions() při prokazatelném 0/6 vrací false`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `getGrantedPermissions` vrátí prázdný seznam.

**Požadovaný assert contract:** `hasPermissions` vrátí `false`.

**Meze:** Jen prázdný seznam. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-b4ba4dcfa550b621"></a>
#### 8.17 Dialog, který nic nezměnil, hlásí skutečný stav a příznak, že se systém už nezeptá

**ID:** `SYMBOL-b4ba4dcfa550b621` · **Volání `test`:** ř. 287 · **Callback:** `288–310` · **Skupina:** [`main.@group:4`](#symbol-2628cbf4995a06f3) · **Původní název:** `⭐ dialog nic nezměnil → hlásí se SKUTEČNÝ stav, ⛔ ne úspěch`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `getGrantedPermissions` i `requestPermissions` vrátí jen kroky.

**Požadovaný assert contract:** [`HealthConnectService.requestPermissions`](../mobile/health-connect-sluzba.md#symbol-a6de6005eb0f9895) vrátí `status.isGranted` `false`, `changed` `false` a `systemWontAskAgain` `true`.

**Meze:** Komentář o `USER_FIXED` a dřívější hlášce „Oprávnění uděleno“ je historie. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-73f0bee71064fc92"></a>
#### 8.18 Když oprávnění opravdu přibyla, výsledek nese `changed`

**ID:** `SYMBOL-73f0bee71064fc92` · **Volání `test`:** ř. 312 · **Callback:** `312–332` · **Skupina:** [`main.@group:4`](#symbol-2628cbf4995a06f3) · **Původní název:** `oprávnění opravdu přibylo → changed`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `getGrantedPermissions` vrací před dialogem jen kroky a po něm `_all`; `requestPermissions` přepne příznak a vrátí `_all`.

**Požadovaný assert contract:** `status.isGranted` `true`, `changed` `true` a `systemWontAskAgain` `false`.

**Meze:** Jen přechod z kroků na úplnou množinu. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-7a4f50a0e8a00b2e"></a>
#### 8.19 Nevyvolaný dialog se nevydává za zamítnutí

**ID:** `SYMBOL-7a4f50a0e8a00b2e` · **Volání `test`:** ř. 334 · **Callback:** `334–352` · **Skupina:** [`main.@group:4`](#symbol-2628cbf4995a06f3) · **Původní název:** `⛔ dialog se nepodařilo vyvolat ≠ „zamítnuto"`

**Příprava:** Mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb): `getGrantedPermissions` vrátí prázdný seznam, `requestPermissions` vyhodí `PlatformException` s kódem `HC_NO_LAUNCHER`.

**Požadovaný assert contract:** `dialogUnavailable` `true` a `systemWontAskAgain` `false`.

**Meze:** Stav `status` se nekontroluje. Vazba: případ ověřuje rozlišení stavů oprávnění v Dartu; vlastní CALC karta pro tento stav není, nativní seznam skupin má kartu CALC-ANDROID-HC-PERMISSIONS (případ 8.6).

<a id="symbol-7de852409487d0ee"></a>
#### 8.20 Jedna nedokončená značka je jen varování a Health Connect se dál volá

**ID:** `SYMBOL-7de852409487d0ee` · **Volání `test`:** ř. 358 · **Callback:** `358–373` · **Skupina:** [`main.@group:5`](#symbol-3c90dae7c9fd6078) · **Původní název:** `jedno nedokončené volání = varování, ⛔ ne vypnutí`

**Příprava:** Předvolba `hc_guard_inflight_since` 1000; mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb) vrací `_all`.

**Požadovaný assert contract:** `checkPermissions` vrátí `isGranted`.

**Meze:** Hodnota strike po volání se nekontroluje. Vazba: pojistka po pádu Health Connectu nemá vlastní CALC kartu; případ ověřuje značky v předvolbách a počet nativních volání.

<a id="symbol-6675d7aa78f286b4"></a>
#### 8.21 Nedokončená značka s předchozím strike Health Connect zablokuje

**ID:** `SYMBOL-6675d7aa78f286b4` · **Volání `test`:** ř. 375 · **Callback:** `375–393` · **Skupina:** [`main.@group:5`](#symbol-3c90dae7c9fd6078) · **Původní název:** `⭐ dvě nedokončená volání po sobě → HC se přestane volat`

**Příprava:** Předvolby `hc_guard_inflight_since` 1000 a `hc_guard_strikes` 1; mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb) počítá volání kromě `isAvailable`.

**Požadovaný assert contract:** `checkPermissions` vrátí `isUnknown` a nativní volání mimo `isAvailable` je 0.

**Meze:** Čas otevření pojistky se nekontroluje (viz případ 8.22). Vazba: pojistka po pádu Health Connectu nemá vlastní CALC kartu; případ ověřuje značky v předvolbách a počet nativních volání.

<a id="symbol-fdf59f6087f4e32e"></a>
#### 8.22 Otevřená pojistka drží hodinu a po 6 h se Health Connect zase ptá

**ID:** `SYMBOL-fdf59f6087f4e32e` · **Volání `test`:** ř. 395 · **Callback:** `395–419` · **Skupina:** [`main.@group:5`](#symbol-3c90dae7c9fd6078) · **Původní název:** `⭐ po otevření pojistky se to nezkouší dokola`

**Příprava:** Hodiny služby 4. 9. 2026 12:00; předvolby se značkou 1000 a strike 1; mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb) vrací `_all`. První `checkPermissions` pojistku otevře.

**Požadovaný assert contract:** S hodinami posunutými o 1 h vrátí `checkPermissions` `isUnknown`; po 6 h 1 min `isGranted`.

**Meze:** Přesná délka pojistky mezi 1 h a 6 h 1 min se nezkouší. Vazba: pojistka po pádu Health Connectu nemá vlastní CALC kartu; případ ověřuje značky v předvolbách a počet nativních volání.

<a id="symbol-c0df04220db15d8b"></a>
#### 8.23 Úspěšné volání smaže značku i strike

**ID:** `SYMBOL-c0df04220db15d8b` · **Volání `test`:** ř. 421 · **Callback:** `421–437` · **Skupina:** [`main.@group:5`](#symbol-3c90dae7c9fd6078) · **Původní název:** `úspěšné volání smaže značku i strike`

**Příprava:** Předvolba `hc_guard_strikes` 1; mock přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb) vrací `_all`.

**Požadovaný assert contract:** Po `checkPermissions` chybí `hc_guard_inflight_since` a `hc_guard_strikes` je 0.

**Meze:** Značka nebyla předem nastavená; dokládá se jen, že po volání chybí. Vazba: pojistka po pádu Health Connectu nemá vlastní CALC kartu; případ ověřuje značky v předvolbách a počet nativních volání.

### Vlastní pomocné definice a registrace

<a id="symbol-d864a7af47de1729"></a>
#### `main`

**ID:** `SYMBOL-d864a7af47de1729` · **Umístění:** `34–439` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu a vezme výchozí `BinaryMessenger`. Lokální `void main()` registruje `setUp`, `tearDown`, 5 skupin a 1 případ na nejvyšší úrovni a definuje lokální funkci [`main.mockNative`](#symbol-7dc0ff3f956fadbb); volajícím je testovací framework.

<a id="symbol-7dc0ff3f956fadbb"></a>
#### `main.mockNative`

**ID:** `SYMBOL-7dc0ff3f956fadbb` · **Umístění:** `42–44` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-d864a7af47de1729)

Lokální funkce `main`: nastaví předanou obsluhu kanálu `com.glucobite.mobile/health_connect`, hodnotou `null` ji zruší; komentář ř. 40–41 uvádí, že `null` napodobuje isolate bez kanálu. Podle výskytu jména ve zdroji ho používá 12 z 23 případů modulu (č. 8.12, 8.13, 8.14, 8.15, 8.16, 8.17, 8.18, 8.19, 8.20, 8.21, 8.22, 8.23); dále registrace [`main.@tearDown:1`](#symbol-fd18ea9023153448).

<a id="symbol-c156e5752fa33b09"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c156e5752fa33b09` · **Volání:** ř. 46 · **Umístění:** `46–49` · **Role:** registrační kořen

Před každým případem nastaví prázdné mockované předvolby a hodiny `HealthConnectService.clock` na `DateTime.now`.

<a id="symbol-fd18ea9023153448"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-fd18ea9023153448` · **Volání:** ř. 51 · **Umístění:** `51–54` · **Role:** registrační kořen

Po každém případu zruší mock kanálu přes [`main.mockNative`](#symbol-7dc0ff3f956fadbb) a vrátí hodiny na `DateTime.now`.

<a id="symbol-d93862a1d0039bf6"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d93862a1d0039bf6` · **Volání:** ř. 58 · **Umístění:** `58–114` · **Role:** registrační kořen

Skupina `které oprávnění chybí` registruje 5 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5).

<a id="symbol-5742553d4ac6ea5b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5742553d4ac6ea5b` · **Volání:** ř. 161 · **Umístění:** `161–213` · **Role:** registrační kořen

Skupina `healthConnectNotice` registruje 5 případů (č. 8.7, 8.8, 8.9, 8.10, 8.11).

<a id="symbol-bd1e3aa9abb41da3"></a>
#### `main.@group:3`

**ID:** `SYMBOL-bd1e3aa9abb41da3` · **Volání:** ř. 217 · **Umístění:** `217–282` · **Role:** registrační kořen

Skupina `checkPermissions()` registruje 5 případů (č. 8.12, 8.13, 8.14, 8.15, 8.16).

<a id="symbol-2628cbf4995a06f3"></a>
#### `main.@group:4`

**ID:** `SYMBOL-2628cbf4995a06f3` · **Volání:** ř. 286 · **Umístění:** `286–353` · **Role:** registrační kořen

Skupina `requestPermissions()` registruje 3 případy (č. 8.17, 8.18, 8.19).

<a id="symbol-3c90dae7c9fd6078"></a>
#### `main.@group:5`

**ID:** `SYMBOL-3c90dae7c9fd6078` · **Volání:** ř. 357 · **Umístění:** `357–438` · **Role:** registrační kořen

Skupina `pojistka po pádu Health Connectu` registruje 4 případy (č. 8.20, 8.21, 8.22, 8.23).

## Modul 9: `juggluco_odstraneno_2026_09_26_test.dart`

**Zdroj:** `mobile/test/core/services/juggluco_odstraneno_2026_09_26_test.dart`

Hlavička souboru je doc komentář knihovny (ř. 1–36 před `library;`): popisuje rozhodnutí majitele odstranit most Juggluco (V5-Z1 / NEW22, 26. 9. 2026) a 4 hlídané body; věty o kódu před 26. 9. jsou historické. Skupiny Android a Dart čtou soubory repozitáře jako text relativně k pracovnímu adresáři `mobile`, výčty souborů přes [`_soubory`](#symbol-ff0b043b8c35d66d). Skupina priority volá [`CgmSourceRegistry`](../mobile/priority-sync-a-identita.md#symbol-492c6f769fb0dff9), [`CgmSourcePreference.load`](../mobile/priority-cgm.md#symbol-971c0c8d92c98de5), [`CgmSourcePreference.fromJson`](../mobile/priority-cgm.md#symbol-1a496187a05fa358) a [`CgmPriorityPrompt.decide`](../mobile/priority-cgm.md#symbol-138ae63eed964b56) s mockovanými předvolbami. Skupina historických dat zapisuje přes [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601) do databáze Drift v paměti.

### Dohledatelné test cases

<a id="symbol-51e57868a381b615"></a>
#### 9.1 Manifest aplikace nemá přijímač Juggluco, akci `glucodata.Minute` ani balík `tk.glucodata`

**ID:** `SYMBOL-51e57868a381b615` · **Volání `test`:** ř. 67 · **Callback:** `68–76` · **Skupina:** [`main.@group:1`](#symbol-578d57e7e85974e1) · **Původní název:** `AndroidManifest: bez receiveru, akce glucodata.Minute i tk.glucodata`

**Příprava:** Čte se `android/app/src/main/AndroidManifest.xml`.

**Požadovaný assert contract:** Text obsahuje `<application` (pozitivní kontrola) a neobsahuje `JugglucoBackgroundReceiver`, `glucodata.Minute` ani `tk.glucodata`.

**Meze:** Textová kontrola zdroje; sestavený manifest se nečte. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-70a3adb4a951f710"></a>
#### 9.2 Soubory mostu v Kotlinu jsou smazané a nikdo na ně neodkazuje

**ID:** `SYMBOL-70a3adb4a951f710` · **Volání `test`:** ř. 78 · **Callback:** `78–94` · **Skupina:** [`main.@group:1`](#symbol-578d57e7e85974e1) · **Původní název:** `Kotlin: soubory mostu smazané a nikdo na ně neodkazuje`

**Příprava:** Cesta `android/app/src/main/kotlin/com/glucobite/mobile`; [`_soubory`](#symbol-ff0b043b8c35d66d) s příponami `.kt` a `.java` pod `android/app/src/main`.

**Požadovaný assert contract:** `MainActivity.kt` existuje, `JugglucoBroadcastPlugin.kt` a `JugglucoBackgroundReceiver.kt` ne. Seznam souborů není prázdný a žádný z nich neobsahuje `JugglucoBroadcastPlugin`, `JugglucoBackgroundReceiver`, `com.glucobite/juggluco` ani `glucodata.Minute`.

**Meze:** Dotaz na balík `tk.glucodata` z hlavičky se v Kotlinu nehledá; ten hlídá jen případ 9.1 v manifestu. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-d1911ced0ae8c7a7"></a>
#### 9.3 `MainActivity.kt` maže soukromou cache po starší verzi

**ID:** `SYMBOL-d1911ced0ae8c7a7` · **Volání `test`:** ř. 96 · **Callback:** `96–101` · **Skupina:** [`main.@group:1`](#symbol-578d57e7e85974e1) · **Původní název:** `úklid po starší verzi: app-private cache se smaže`

**Příprava:** Čte se `MainActivity.kt`.

**Požadovaný assert contract:** Text obsahuje `deleteSharedPreferences("juggluco_cache")`.

**Meze:** Jen přítomnost volání v textu; kdy se spouští, se nekontroluje. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-91a875615a4e9d8e"></a>
#### 9.4 Služba mostu neexistuje a `lib/` na most nikde neodkazuje

**ID:** `SYMBOL-91a875615a4e9d8e` · **Volání `test`:** ř. 106 · **Callback:** `106–130` · **Skupina:** [`main.@group:2`](#symbol-e8746893591eacb0) · **Původní název:** `služba mostu neexistuje a lib/ na most nikde neodkazuje`

**Příprava:** `lib/core/services/juggluco_bridge_service.dart`; [`_soubory`](#symbol-ff0b043b8c35d66d) s příponou `.dart` pod `lib`; seznam 9 zakázaných řetězců.

**Požadovaný assert contract:** Soubor služby neexistuje, seznam souborů není prázdný a žádný soubor neobsahuje žádný ze zakázaných řetězců (služba, kanál, přepínač, dlaždice nastavení, varování a klíče textů mostu).

**Meze:** Textová kontrola; testy v `test/` se neprohledávají. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-5389a6d651640967"></a>
#### 9.5 Nastavení nemá sekci „Zdroj CGM — Juggluco bridge“

**ID:** `SYMBOL-5389a6d651640967` · **Volání `test`:** ř. 132 · **Callback:** `132–137` · **Skupina:** [`main.@group:2`](#symbol-e8746893591eacb0) · **Původní název:** `Nastavení: sekce „Zdroj CGM — Juggluco bridge" zmizela`

**Příprava:** Čte se `lib/presentation/pages/settings/settings_page.dart`.

**Požadovaný assert contract:** Text obsahuje `class SettingsPage` (pozitivní kontrola) a neobsahuje `title:` s tímto nadpisem.

**Meze:** Hledá se jen přesný zápis nadpisu v apostrofech. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-48a7bab7f864881a"></a>
#### 9.6 Klíče textů mostu nejsou v žádném souboru lokalizace

**ID:** `SYMBOL-48a7bab7f864881a` · **Volání `test`:** ř. 139 · **Callback:** `139–149` · **Skupina:** [`main.@group:2`](#symbol-e8746893591eacb0) · **Původní název:** `l10n: klíče mostu nejsou v žádném ARB (cs/en/sk shodně)`

**Příprava:** Pro `cs`, `en` a `sk` se dekódují `lib/l10n/app_cs.arb`, `app_en.arb` a `app_sk.arb` jako JSON.

**Požadovaný assert contract:** Každý soubor obsahuje klíč `cgmSupplementNote` (pozitivní kontrola) a nemá klíče `jugglucoSenderNote`, `jugglucoRejectedCount` ani `@jugglucoRejectedCount`.

**Meze:** Jiné jazyky se nezkoušejí. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-8977b2e8712bf07a"></a>
#### 9.7 Kód, který uklízí klíč přepínače mostu v trezoru, zůstává

**ID:** `SYMBOL-8977b2e8712bf07a` · **Volání `test`:** ř. 151 · **Callback:** `151–155` · **Skupina:** [`main.@group:2`](#symbol-e8746893591eacb0) · **Původní název:** `úklid klíče přepínače v trezoru přežívá (kód, který uklízí)`

**Příprava:** Čte se `lib/core/services/account_switch_cleanup.dart`.

**Požadovaný assert contract:** Text obsahuje klíč `juggluco_bridge_enabled` v apostrofech.

**Meze:** Že se klíč skutečně maže, se nekontroluje. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

<a id="symbol-7803bb2f1f491346"></a>
#### 9.8 Registr zdrojů CGM nemá ID ani štítek Juggluco

**ID:** `SYMBOL-7803bb2f1f491346` · **Volání `test`:** ř. 160 · **Callback:** `160–171` · **Skupina:** [`main.@group:3`](#symbol-be8f5bbc5caafd7f) · **Původní název:** `registr (= volby priority i alarmový výběr) nemá ID Juggluco`

**Příprava:** Katalog `CgmSourceRegistry.catalog` a projekce na `id`.

**Požadovaný assert contract:** ID obsahují `libre_linkup` a `dexcom_share`; žádné ID ani štítek po převodu na malá písmena neobsahuje `juggluco`; [`CgmSourceRegistry.byId`](../mobile/priority-sync-a-identita.md#symbol-cad3271f7d1ce667) pro `juggluco_bridge` i `juggluco` vrátí `null`.

**Meze:** Že registr je zároveň nabídkou priority i alarmovým výběrem, je jen v názvu; obrazovky se nespouštějí. Vazba: případ ověřuje registr zdrojů CGM a volbu priority; výběr hodnoty pro alarm se zde nevyhodnocuje a vlastní CALC karta pro odstraněný zdroj není.

<a id="symbol-50082bdbc1f91f42"></a>
#### 9.9 Uložená priorita Juggluco dá „nevybráno“ bez pádu a vede k výzvě k volbě

**ID:** `SYMBOL-50082bdbc1f91f42` · **Volání `test`:** ř. 173 · **Callback:** `174–204` · **Skupina:** [`main.@group:3`](#symbol-be8f5bbc5caafd7f) · **Původní název:** `uložená priorita „juggluco" ⇒ „nevybráno" (ne pád) ⇒ výzva k volbě`

**Příprava:** Pro hodnoty `juggluco_bridge` a `juggluco`: reset statického stavu předvoleb, mockované předvolby s režimem `prefer` a touto preferovanou hodnotou.

**Požadovaný assert contract:** `CgmSourcePreference.load` dá `isLatest` `true` a `preferredLabel` `null`; `fromJson` se stejnými hodnotami dá `isLatest` `true`; `CgmPriorityPrompt.decide` s čerstvými zdroji `libre_linkup` a `dexcom_share` a časem 26. 9. 2026 3:00 vrátí `CgmPriorityPromptMode.ask`.

**Meze:** Že nedojde k pádu, dokládá jen doběhnutí případu; jiné uložené hodnoty se nezkoušejí. Vazba: případ ověřuje registr zdrojů CGM a volbu priority; výběr hodnoty pro alarm se zde nevyhodnocuje a vlastní CALC karta pro odstraněný zdroj není.

<a id="symbol-6a62b66223b18872"></a>
#### 9.10 Historický zdroj `juggluco_bridge` se dál řadí k Libre a jen on je vyřazený z odesílání

**ID:** `SYMBOL-6a62b66223b18872` · **Volání `test`:** ř. 206 · **Callback:** `207–227` · **Skupina:** [`main.@group:3`](#symbol-be8f5bbc5caafd7f) · **Původní název:** `historický řádek juggluco_bridge se dál řadí k Libre (graf/statistiky)`

**Příprava:** Bez přípravy; katalog registru a seznam `historickeZdrojeBezOdesilani`.

**Požadovaný assert contract:** [`CgmSourceRegistry.forSourceValue`](../mobile/priority-sync-a-identita.md#symbol-b6e1fbae49bce9aa) pro `juggluco_bridge` vrátí ID `libre_linkup`; `historickeZdrojeBezOdesilani` obsahuje `juggluco_bridge` a žádnou jinou hodnotu `sourceValues` z katalogu.

**Meze:** Štítek „Juggluco“ z hlavičky se nekontroluje; graf ani statistiky se nespouštějí. Vazba: případ ověřuje registr zdrojů CGM a volbu priority; výběr hodnoty pro alarm se zde nevyhodnocuje a vlastní CALC karta pro odstraněný zdroj není.

<a id="symbol-87df367c8bd02466"></a>
#### 9.11 Výběr k odeslání vezme jen řádek Libre; řádek Juggluco zůstane v databázi neodeslaný

**ID:** `SYMBOL-87df367c8bd02466` · **Volání `test`:** ř. 265 · **Callback:** `266–284` · **Skupina:** [`main.@group:4`](#symbol-6f1fdaf9c53bdeea) · **Původní název:** `push vybere jen Libre; řádek Juggluco zůstane v DB jako pending`

**Příprava:** [`main.@group:4.vloz`](#symbol-a423f3563b030daa) řádek `j1` se zdrojem `juggluco_bridge` (0 min) a `l1` se zdrojem `libre_api` (5 min).

**Požadovaný assert contract:** [`GlucoseReadingDao.getPending`](../mobile/glykemie-dao.md#symbol-ee40d7c1d59bffea) s `bezZdroju` = `historickeZdrojeBezOdesilani` vrátí jen `l1`; řádek `j1` existuje se zdrojem `juggluco_bridge`, stavem `pending` a `isDeleted` `false`; `getPending()` bez filtru vrátí 2 řádky.

**Meze:** Že se na server nic neposílá, dokládá jen výběr DAO; synchronizace se nespouští. Vazba: případ ověřuje výběr řádků k odeslání v lokální databázi; nejde o výpočet nad glykémií.

<a id="symbol-3b96f0450d2343b4"></a>
#### 9.12 Staré řádky Juggluco nezaberou limit výběru a nevytlačí nové glykémie

**ID:** `SYMBOL-3b96f0450d2343b4` · **Volání `test`:** ř. 286 · **Callback:** `287–298` · **Skupina:** [`main.@group:4`](#symbol-6f1fdaf9c53bdeea) · **Původní název:** `staré řádky Juggluco nezaberou limit a nevytlačí nové glykémie`

**Příprava:** [`main.@group:4.vloz`](#symbol-a423f3563b030daa) řádky `j1`–`j3` se zdrojem `juggluco_bridge` (0, 1 a 2 min) a `d1` se zdrojem `dexcom_share` (10 min).

**Požadovaný assert contract:** `getPending` s limitem 2 a filtrem historických zdrojů vrátí jen `d1`.

**Meze:** Pořadí při víc odeslatelných řádcích se nezkouší. Vazba: případ ověřuje výběr řádků k odeslání v lokální databázi; nejde o výpočet nad glykémií.

<a id="symbol-974292c7b8e0c90b"></a>
#### 9.13 Text `SyncService` posílá glykémie přes filtr historických zdrojů

**ID:** `SYMBOL-974292c7b8e0c90b` · **Volání `test`:** ř. 300 · **Callback:** `300–309` · **Skupina:** [`main.@group:4`](#symbol-6f1fdaf9c53bdeea) · **Původní název:** `SyncService posílá glykémie přes filtr historických zdrojů`

**Příprava:** Čte se `lib/data/remote/sync_service.dart`; najde se `Future<int> _pushGlucoseReadings(`.

**Požadovaný assert contract:** Pozice je větší než 0 a následujících 900 znaků obsahuje `bezZdroju: CgmSourceRegistry.historickeZdrojeBezOdesilani`.

**Meze:** Textová kontrola v okně pevné délky; nespouští se synchronizace. Vazba: případ čte zdrojové soubory jako text; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-ff0b043b8c35d66d"></a>
#### `_soubory`

**ID:** `SYMBOL-ff0b043b8c35d66d` · **Umístění:** `53–62` · **Role:** pomocná definice

Doc komentář na ř. 53, deklarace na ř. 54: vrátí soubory pod adresářem (rekurzivně), jejichž cesta končí některou z přípon; neexistující adresář dá prázdný seznam. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.2, 9.4).

<a id="symbol-ba8121d4ddfbebf2"></a>
#### `main`

**ID:** `SYMBOL-ba8121d4ddfbebf2` · **Umístění:** `64–311` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 4 skupiny; volajícím je testovací framework.

<a id="symbol-578d57e7e85974e1"></a>
#### `main.@group:1`

**ID:** `SYMBOL-578d57e7e85974e1` · **Volání:** ř. 66 · **Umístění:** `66–102` · **Role:** registrační kořen

Skupina `Android — žádný přijímač Juggluco` registruje 3 případy (č. 9.1, 9.2, 9.3).

<a id="symbol-e8746893591eacb0"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e8746893591eacb0` · **Volání:** ř. 105 · **Umístění:** `105–156` · **Role:** registrační kořen

Skupina `Dart — žádný kód mostu` registruje 4 případy (č. 9.4, 9.5, 9.6, 9.7).

<a id="symbol-be8f5bbc5caafd7f"></a>
#### `main.@group:3`

**ID:** `SYMBOL-be8f5bbc5caafd7f` · **Volání:** ř. 159 · **Umístění:** `159–228` · **Role:** registrační kořen

Skupina `⭐ Priorita senzoru a alarmy — Juggluco se nenabízí, fallback` registruje 3 případy (č. 9.8, 9.9, 9.10).

<a id="symbol-6f1fdaf9c53bdeea"></a>
#### `main.@group:4`

**ID:** `SYMBOL-6f1fdaf9c53bdeea` · **Volání:** ř. 231 · **Umístění:** `231–310` · **Role:** registrační kořen

Skupina `⭐ Historická data: zůstanou v telefonu, na server nejdou` registruje `setUp`, `tearDown` a 3 případy (č. 9.11, 9.12, 9.13) a definuje lokální funkci [`main.@group:4.vloz`](#symbol-a423f3563b030daa). Deklaruje pozdě nastavovanou databázi a DAO.

<a id="symbol-fdc484aa3917a709"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-fdc484aa3917a709` · **Volání:** ř. 235 · **Umístění:** `235–243` · **Role:** registrační kořen

Před každým případem skupiny založí `AppDatabase.forTesting` nad SQLite v paměti (`NativeDatabase.memory()`) a nad ní `GlucoseReadingDao`.

<a id="symbol-61eff6d3f6d8ee43"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-61eff6d3f6d8ee43` · **Volání:** ř. 245 · **Umístění:** `245–247` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

<a id="symbol-a423f3563b030daa"></a>
#### `main.@group:4.vloz`

**ID:** `SYMBOL-a423f3563b030daa` · **Umístění:** `249–263` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-6f1fdaf9c53bdeea)

Lokální funkce skupiny: vloží přes `insertReading` řádek s místním UUID, uživatelem 1, zdrojem, glykémií 5,5 mmol/l (hodnota `value` je podle reference [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601) v mmol/l), časem 26. 9. 2026 2:00 + zadané minuty a stavem `pending`. Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 9.11, 9.12).

## Modul 10: `llu_sensor_info_lifetime_test.dart`

**Zdroj:** `mobile/test/core/services/llu_sensor_info_lifetime_test.dart`

Případy sestaví [`LluSensorInfo`](../mobile/librelinkup-sluzba.md#symbol-4f96e173eaf45d14) přes lokální funkci [`main.info`](#symbol-8c2a4224e10e1707) a čtou jeho vlastnosti [`LluSensorInfo.sensorTypeKey`](../mobile/librelinkup-sluzba.md#symbol-7fcd9c7198df9a6d), [`LluSensorInfo.modelLifetimeDays`](../mobile/librelinkup-sluzba.md#symbol-908aa0e87b3e3138) a [`LluSensorInfo.expiresAt`](../mobile/librelinkup-sluzba.md#symbol-52a8f6fef91a5e46); případ 10.5 je porovná s [`SensorSessionService.defaultDurationFor`](../mobile/senzorove-relace-sluzba.md#symbol-bb4c29c9e4936175). Doc komentář na ř. 5–11 je formálně připojený k `main`: popisuje dřívější pevných 14 dní pro všechny Libre senzory a tvrdí, že se délka bere z `SensorSessionService.defaultDurationDays`; tuto konstantu test nečte, porovnává jen s `defaultDurationFor`. Syntetické sériové číslo senzoru se neopisuje.

### Dohledatelné test cases

<a id="symbol-652335beed1f0aef"></a>
#### 10.1 Libre 2 Plus (`productType` 3) má 15 dní, ne 14

**ID:** `SYMBOL-652335beed1f0aef` · **Volání `test`:** ř. 20 · **Callback:** `20–24` · **Původní název:** `Libre 2 Plus (pt=3) = 15 dní, ne 14`

**Příprava:** [`main.info`](#symbol-8c2a4224e10e1707) s `productType` 3.

**Požadovaný assert contract:** `sensorTypeKey` je `libre2plus`, `modelLifetimeDays` 15 a `expiresAt` 16. 8. 2026 9:15.

**Meze:** Časové pásmo se nenastavuje; data jsou místní `DateTime`. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults).

<a id="symbol-6fbd530dc4999bf3"></a>
#### 10.2 Libre 3 (`productType` 4) má 14 dní

**ID:** `SYMBOL-6fbd530dc4999bf3` · **Volání `test`:** ř. 26 · **Callback:** `26–29` · **Původní název:** `Libre 3 (pt=4) = 14 dní`

**Příprava:** [`main.info`](#symbol-8c2a4224e10e1707) s `productType` 4.

**Požadovaný assert contract:** `modelLifetimeDays` je 14 a `expiresAt` 15. 8. 2026 9:15.

**Meze:** `sensorTypeKey` se nekontroluje. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults).

<a id="symbol-6cae8c2f8ccb906e"></a>
#### 10.3 Neznámý `productType` dá kratší životnost 14 dní

**ID:** `SYMBOL-6cae8c2f8ccb906e` · **Volání `test`:** ř. 31 · **Callback:** `31–35` · **Původní název:** `neznámý productType padá na KRATŠÍ životnost (14), ne na delší`

**Příprava:** [`main.info`](#symbol-8c2a4224e10e1707) s `productType` 99.

**Požadovaný assert contract:** `modelLifetimeDays` je 14.

**Meze:** Komentář o bezpečnějším podstřeleném odhadu je zdůvodnění autora testu. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults).

<a id="symbol-fe62b00d188aaeb1"></a>
#### 10.4 Surová hodnota `w` z API se do životnosti nepromítne

**ID:** `SYMBOL-fe62b00d188aaeb1` · **Volání `test`:** ř. 37 · **Callback:** `38–41` · **Původní název:** `` surové pole `w` se do životnosti NEPROMÍTNE (je to warm-up v minutách) ``

**Příprava:** [`main.info`](#symbol-8c2a4224e10e1707) s `productType` 3 a surovou životností 60.

**Požadovaný assert contract:** `lifetimeDays` zůstane 60 a `modelLifetimeDays` není 60.

**Meze:** Že `w` je zahřívání v minutách, je jen v názvu. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults).

<a id="symbol-d0c65331ac89bcf8"></a>
#### 10.5 Délka životnosti se shoduje s katalogem, ze kterého počítá karta životnosti

**ID:** `SYMBOL-d0c65331ac89bcf8` · **Volání `test`:** ř. 43 · **Callback:** `43–50` · **Původní název:** `shoda s katalogem, ze kterého počítá karta životnosti`

**Příprava:** Pro `productType` 3, 4 a 99 [`main.info`](#symbol-8c2a4224e10e1707).

**Požadovaný assert contract:** `modelLifetimeDays` se rovná `SensorSessionService.defaultDurationFor` pro `sensorTypeKey` téhož senzoru.

**Meze:** Karta životnosti na přehledu se nespouští; porovnává se jen s touto funkcí. Vazba: [CALC-SENSOR-DURATION-DEFAULTS](../../technika/senzorove-relace-zivotnost.md#calc-sensor-duration-defaults).

<a id="symbol-6b8c6a140f914a7c"></a>
#### 10.6 Bez času aktivace se expirace ani zbývající čas nevrací

**ID:** `SYMBOL-6b8c6a140f914a7c` · **Volání `test`:** ř. 52 · **Callback:** `52–56` · **Původní název:** `bez času aktivace nevrací expiraci (žádné falešné datum)`

**Příprava:** Konstantní `LluSensorInfo` se syntetickým sériovým číslem a `productType` 3, bez aktivace.

**Požadovaný assert contract:** `expiresAt` i `remaining` jsou `null`.

**Meze:** Jen chybějící aktivace. Vazba: případ ověřuje jen chybějící čas aktivace; nejde o výpočet délky.

### Vlastní pomocné definice a registrace

<a id="symbol-cb0b58107fec3060"></a>
#### `main`

**ID:** `SYMBOL-cb0b58107fec3060` · **Umístění:** `5–57` · **Role:** registrační kořen

Doc komentář na ř. 5–11, deklarace na ř. 12: registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 6 případů na nejvyšší úrovni a definuje lokální funkci [`main.info`](#symbol-8c2a4224e10e1707); volajícím je testovací framework.

<a id="symbol-8c2a4224e10e1707"></a>
#### `main.info`

**ID:** `SYMBOL-8c2a4224e10e1707` · **Umístění:** `13–18` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-cb0b58107fec3060)

Lokální funkce `main`: sestaví `LluSensorInfo` se syntetickým sériovým číslem, aktivací 1. 8. 2026 9:15, surovou životností 60 (komentář: schválně nesmysl) a zadaným `productType`. Podle výskytu jména ve zdroji ho používá 5 z 6 případů modulu (č. 10.1, 10.2, 10.3, 10.4, 10.5).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a71d82d7ef65db39"></a>`SYMBOL-a71d82d7ef65db39` · 80–88 | `main.@group:1.@test:1.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 3.1 `main.@group:1.@test:1`](#symbol-8100d62c1c382324) | `isAvailable` vrátí `true`; `getGrantedPermissions` zvýší počítadlo vstupů, počká na `gate` a vrátí `_all`; jinak `null`. |
| <a id="symbol-700200a7d2c48728"></a>`SYMBOL-700200a7d2c48728` · 95 | `main.@group:1.@test:1.@settle:1`, podmínka předaná `settle` | [případ 3.1 `main.@group:1.@test:1`](#symbol-8100d62c1c382324) | Podmínka pro [`main.settle`](#symbol-c3e1dca3a71867ae): počet vstupů je aspoň 3. |
| <a id="symbol-7ca05307033caffe"></a>`SYMBOL-7ca05307033caffe` · 121–130 | `main.@group:1.@test:2.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 3.2 `main.@group:1.@test:2`](#symbol-1817d92adcdea8b2) | `isAvailable` vrátí `true`; `getGrantedPermissions` vezme bránu podle počtu vstupů, zvýší jej, na bránu počká a vrátí `_all`; jinak `null`. |
| <a id="symbol-58b9ee48786c691c"></a>`SYMBOL-58b9ee48786c691c` · 143 | `main.@group:1.@test:2.@settle:1`, podmínka předaná `settle` | [případ 3.2 `main.@group:1.@test:2`](#symbol-1817d92adcdea8b2) | Podmínka pro [`main.settle`](#symbol-c3e1dca3a71867ae): počet vstupů je aspoň 2. |
| <a id="symbol-021f0aba0243705c"></a>`SYMBOL-021f0aba0243705c` · 170–174 | `main.@group:1.@test:3.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 3.3 `main.@group:1.@test:3`](#symbol-7416eeb7fb66f796) | `isAvailable` vrátí `true`; jinak zvýší počítadlo nativních volání a vrátí `_all`. |
| <a id="symbol-36b6936f53f97ec3"></a>`SYMBOL-36b6936f53f97ec3` · 190–198 | `main.@group:1.@test:4.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 3.4 `main.@group:1.@test:4`](#symbol-44d8400a85435d6d) | `isAvailable` vrátí `true`; `getGrantedPermissions` zvýší počítadlo vstupů, při prvním vstupu počká na bránu a vrátí `_all`; jinak `null`. |
| <a id="symbol-e2e267cf13b1eb0a"></a>`SYMBOL-e2e267cf13b1eb0a` · 201 | `main.@group:1.@test:4.@settle:1`, podmínka předaná `settle` | [případ 3.4 `main.@group:1.@test:4`](#symbol-44d8400a85435d6d) | Podmínka pro [`main.settle`](#symbol-c3e1dca3a71867ae): počet vstupů je aspoň 1. |
| <a id="symbol-a350a9e2439e1218"></a>`SYMBOL-a350a9e2439e1218` · 317–321 | `main.@group:3.@test:2.@fetchDay:1`, callback `fetchDay` | [případ 3.8 `main.@group:3.@test:2`](#symbol-340de9d6eefaef1c) | Den zkrátí na datum; je-li mezi prázdnými dny (porovnáno přes [`_iso`](#symbol-790de8c959bedd46)), vrátí `HealthConnectData` jen s datem, jinak s 1000 kroky. |
| <a id="symbol-934ab2f7ce04a092"></a>`SYMBOL-934ab2f7ce04a092` · 322–325 | `main.@group:3.@test:2.@uploadDaily:1`, callback `uploadDaily` | [případ 3.8 `main.@group:3.@test:2`](#symbol-340de9d6eefaef1c) | Přidá den dat (přes [`_iso`](#symbol-790de8c959bedd46)) do seznamu `uploaded` a vrátí `true`. |
| <a id="symbol-464c91c315f3d099"></a>`SYMBOL-464c91c315f3d099` · 326 | `main.@group:3.@test:2.@uploadHr:1`, callback `uploadHr` | [případ 3.8 `main.@group:3.@test:2`](#symbol-340de9d6eefaef1c) | Vrátí `true` bez záznamu. |
| <a id="symbol-fb7cfea7ec5b0b36"></a>`SYMBOL-fb7cfea7ec5b0b36` · 327 | `main.@group:3.@test:2.@clock:1`, hodiny `clock` | [případ 3.8 `main.@group:3.@test:2`](#symbol-340de9d6eefaef1c) | Vrátí proměnnou `now` případu. |
| <a id="symbol-e29d23c0463caff6"></a>`SYMBOL-e29d23c0463caff6` · 86–102 | `_ctecka.@callback:1`, vrácená čtečka typů | [helper `_ctecka`](#symbol-709355db3d2011ed) | Pro každý požadovaný typ: je-li v `selze`, vyhodí `PlatformException` s kódem `HEALTH_CONNECT_NATIVE` a zprávou se jménem typu; jinak přidá body typu z `data`. Vrátí nasbírané body; `startTime` a `endTime` nepoužije. |
| <a id="symbol-4b21d98a0a61c601"></a>`SYMBOL-4b21d98a0a61c601` · 138 | `main.@setUp:1.@callback:1`, hodiny `HealthConnectService.clock` | [registrace `main.@setUp:1`](#symbol-ae91b374e152ce9e) | Vrátí `dnes` z registrace `main`. |
| <a id="symbol-3347c320c16a3a4e"></a>`SYMBOL-3347c320c16a3a4e` · 140–144 | `main.@setUp:1.@setMockMethodCallHandler:1`, obsluha kanálu `setMockMethodCallHandler` | [registrace `main.@setUp:1`](#symbol-ae91b374e152ce9e) | `isAvailable` vrátí `true`, `getGrantedPermissions` vrátí `_all`, jinak `null`. |
| <a id="symbol-cc93a3d54ff0ce43"></a>`SYMBOL-cc93a3d54ff0ce43` · 295–308 | `main.@group:3.@test:1.@fetchDay:1`, callback `fetchDay` | [případ 4.8 `main.@group:3.@test:1`](#symbol-6d811804f2ab5282) | Den zkrátí na datum; dokud `spanekSelhava` platí a den je 2026-09-04 (přes [`_iso`](#symbol-aa8d742f7d1078b2)), vrátí přes `hcWithReadFailures` den s 800 kroky a selháním spánku; jinak den s 1000 kroky a 28800 s spánku. |
| <a id="symbol-fa413d2f885fc7dc"></a>`SYMBOL-fa413d2f885fc7dc` · 309–312 | `main.@group:3.@test:1.@uploadDaily:1`, callback `uploadDaily` | [případ 4.8 `main.@group:3.@test:1`](#symbol-6d811804f2ab5282) | Uloží data pod den (přes [`_iso`](#symbol-aa8d742f7d1078b2)) do mapy `nahrano` a vrátí `true`. |
| <a id="symbol-abbb28040501fc1f"></a>`SYMBOL-abbb28040501fc1f` · 313 | `main.@group:3.@test:1.@uploadHr:1`, callback `uploadHr` | [případ 4.8 `main.@group:3.@test:1`](#symbol-6d811804f2ab5282) | Vrátí `true`. |
| <a id="symbol-61af820d2adfdf16"></a>`SYMBOL-61af820d2adfdf16` · 314 | `main.@group:3.@test:1.@clock:1`, hodiny `clock` | [případ 4.8 `main.@group:3.@test:1`](#symbol-6d811804f2ab5282) | Vrátí proměnnou `now` případu. |
| <a id="symbol-d94aa265b9a030c8"></a>`SYMBOL-d94aa265b9a030c8` · 348–357 | `main.@group:3.@test:2.@fetchDay:1`, callback `fetchDay` | [případ 4.9 `main.@group:3.@test:2`](#symbol-891d342c28663b65) | Den zkrátí na datum; pro 2026-09-04 (přes [`_iso`](#symbol-aa8d742f7d1078b2)) vrátí přes `hcWithReadFailures` den s 800 kroky a selháním spánku, jinak den s 1000 kroky. |
| <a id="symbol-5959a3a13e0e428a"></a>`SYMBOL-5959a3a13e0e428a` · 358 | `main.@group:3.@test:2.@uploadDaily:1`, callback `uploadDaily` | [případ 4.9 `main.@group:3.@test:2`](#symbol-891d342c28663b65) | Vrátí `true` bez záznamu. |
| <a id="symbol-48b5aac3a80d5d24"></a>`SYMBOL-48b5aac3a80d5d24` · 359 | `main.@group:3.@test:2.@uploadHr:1`, callback `uploadHr` | [případ 4.9 `main.@group:3.@test:2`](#symbol-891d342c28663b65) | Vrátí `true`. |
| <a id="symbol-a192ed2003954f1e"></a>`SYMBOL-a192ed2003954f1e` · 360 | `main.@group:3.@test:2.@clock:1`, hodiny `clock` | [případ 4.9 `main.@group:3.@test:2`](#symbol-891d342c28663b65) | Vrátí proměnnou `now` případu. |
| <a id="symbol-8702b3382b07ffc4"></a>`SYMBOL-8702b3382b07ffc4` · 162 | `main.@group:3.@test:4.@map:1`, projekce `map` | [případ 5.13 `main.@group:3.@test:4`](#symbol-30ab287e020de1ad) | Z výstupního vzorku vezme čas `from`. |
| <a id="symbol-f78cfe9b05bd76b5"></a>`SYMBOL-f78cfe9b05bd76b5` · 98–102 | `_hr.@callback:1`, generátor prvku `List.generate` | [helper `_hr`](#symbol-628175b41513c49a) | Pro index vytvoří `HRDataPoint` v daném dni: čas od půlnoci po 60 s (do 1440 bodů) nebo po 10 s, tep 60 + index modulo 40. |
| <a id="symbol-71c7d1e5b4858b69"></a>`SYMBOL-71c7d1e5b4858b69` · 114 | `main.build.@clock:1`, hodiny `clock` | [helper `main.build`](#symbol-35bf256b920dd28e) | Vrátí `now` z registrace `main`. |
| <a id="symbol-ca3263d3bc855752"></a>`SYMBOL-ca3263d3bc855752` · 160 | `main.@group:1.@test:3.@where:1`, filtr `where` | [případ 6.3 `main.@group:1.@test:3`](#symbol-da648f98cbdcba94) | Ponechá nahrané dny rovné 2026-09-07. |
| <a id="symbol-c8f8fb9807a50418"></a>`SYMBOL-c8f8fb9807a50418` · 219–229 | `main.@group:2.@test:2.@fetchDay:1`, callback `fetchDay` | [případ 6.9 `main.@group:2.@test:2`](#symbol-50e38f730555bfbe) | Zapíše den (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) do čtených dnů dvojníka a vrátí den s 1000 kroky a jedním bodem tepu 60 v 8:00. |
| <a id="symbol-5b57f24c75dfa6fc"></a>`SYMBOL-5b57f24c75dfa6fc` · 232 | `main.@group:2.@test:2.@clock:1`, hodiny `clock` | [případ 6.9 `main.@group:2.@test:2`](#symbol-50e38f730555bfbe) | Vrátí `now`. |
| <a id="symbol-f298eba61a6d62d2"></a>`SYMBOL-f298eba61a6d62d2` · 257 | `main.@group:3.@test:2.@callback:1`, generátor `hrPoints` | [případ 6.11 `main.@group:3.@test:2`](#symbol-1419bfbd0531bc76) | Pro den vrátí 100 bodů z [`_hr`](#symbol-628175b41513c49a). |
| <a id="symbol-75d2e8f412404ded"></a>`SYMBOL-75d2e8f412404ded` · 269 | `main.@group:3.@test:3.@callback:1`, generátor `hrPoints` | [případ 6.12 `main.@group:3.@test:3`](#symbol-ce3142fd7ab9313b) | Pro 2026-09-07 (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) vrátí 4500 bodů z [`_hr`](#symbol-628175b41513c49a), jinak prázdný seznam. |
| <a id="symbol-c5a58d6db01ca30f"></a>`SYMBOL-c5a58d6db01ca30f` · 279 | `main.@group:3.@test:4.@callback:1`, generátor `hrPoints` | [případ 6.13 `main.@group:3.@test:4`](#symbol-2e6c4e5f141522cb) | Pro 2026-09-07 (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) vrátí 250 bodů z [`_hr`](#symbol-628175b41513c49a), jinak prázdný seznam. |
| <a id="symbol-a6c5c91655b88925"></a>`SYMBOL-a6c5c91655b88925` · 284 | `main.@group:3.@test:4.@clock:1`, hodiny `clock` | [případ 6.13 `main.@group:3.@test:4`](#symbol-2e6c4e5f141522cb) | Vrátí `now`. |
| <a id="symbol-4542cd7bbf63265e"></a>`SYMBOL-4542cd7bbf63265e` · 301–302 | `main.@group:3.@test:5.@callback:1`, generátor `hrPoints` | [případ 6.14 `main.@group:3.@test:5`](#symbol-5c31b1e276b11934) | Pro 2026-09-07 (přes [`_iso`](#symbol-7db48e5c7aa8e93c)) vrátí 4500 bodů z [`_hr`](#symbol-628175b41513c49a), jinak prázdný seznam. |
| <a id="symbol-0781b7ff1c966ac4"></a>`SYMBOL-0781b7ff1c966ac4` · 317 | `main.@group:3.@test:6.@callback:1`, generátor `hrPoints` | [případ 6.15 `main.@group:3.@test:6`](#symbol-6784706a7d43395a) | Pro den vrátí 100 bodů z [`_hr`](#symbol-628175b41513c49a). |
| <a id="symbol-784e953b93dead87"></a>`SYMBOL-784e953b93dead87` · 338 | `main.@group:3.@test:7.@callback:1`, generátor `hrPoints` | [případ 6.16 `main.@group:3.@test:7`](#symbol-9314c021782b58b6) | Pro den vrátí 100 bodů z [`_hr`](#symbol-628175b41513c49a). |
| <a id="symbol-871f57bf7c2f900f"></a>`SYMBOL-871f57bf7c2f900f` · 352 | `main.@group:3.@test:8.@callback:1`, generátor `hrPoints` | [případ 6.17 `main.@group:3.@test:8`](#symbol-6a6f355b326eb978) | Pro den vrátí 100 bodů z [`_hr`](#symbol-628175b41513c49a). |
| <a id="symbol-26eb00c699c9b6b6"></a>`SYMBOL-26eb00c699c9b6b6` · 392 | `main.@group:4.@test:2.@where:1`, filtr `where` | [případ 6.19 `main.@group:4.@test:2`](#symbol-b93057203726d27d) | Ponechá nahrané dny kromě 2026-09-07. |
| <a id="symbol-7056abec8876d6dc"></a>`SYMBOL-7056abec8876d6dc` · 448 | `main.@group:4.@test:6.@where:1`, filtr `where` | [případ 6.23 `main.@group:4.@test:6`](#symbol-6c7d5ef93027bc25) | Ponechá výskyty 2026-09-07 mezi nahranými dny. |
| <a id="symbol-da6dcffc6a12c8e8"></a>`SYMBOL-da6dcffc6a12c8e8` · 449 | `main.@group:4.@test:6.@where:2`, filtr `where` | [případ 6.23 `main.@group:4.@test:6`](#symbol-6c7d5ef93027bc25) | Ponechá výskyty 2026-09-06 mezi nahranými dny. |
| <a id="symbol-709ea089a500462d"></a>`SYMBOL-709ea089a500462d` · 454 | `main.@group:4.@test:6.@where:3`, filtr `where` | [případ 6.23 `main.@group:4.@test:6`](#symbol-6c7d5ef93027bc25) | Ponechá výskyty 2026-09-06 mezi nahranými dny (po posunu o 6 h). |
| <a id="symbol-415f40c43e889002"></a>`SYMBOL-415f40c43e889002` · 509 | `main.@group:5.@test:3.@_until:1`, podmínka předaná `_until` | [případ 6.27 `main.@group:5.@test:3`](#symbol-bec2ff5f277c95dc) | Podmínka pro [`_until`](#symbol-8969d3c8317d5031): seznam čtených dnů dvojníka není prázdný. |
| <a id="symbol-aaf7a96b7237e583"></a>`SYMBOL-aaf7a96b7237e583` · 65 | `main.@group:1.@test:1.@map:1`, projekce `map` | [případ 8.1 `main.@group:1.@test:1`](#symbol-760cbe45d274b5b6) | Ze skupiny oprávnění vezme `androidPermission`. |
| <a id="symbol-6b3d3d714ad9b660"></a>`SYMBOL-6b3d3d714ad9b660` · 219–223 | `main.@group:3.@test:1.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.12 `main.@group:3.@test:1`](#symbol-1945c9696dd15037) | `isAvailable` vrátí `true`, `getGrantedPermissions` kroky a spánek, jinak `null`. |
| <a id="symbol-55e82bd4d7889ea8"></a>`SYMBOL-55e82bd4d7889ea8` · 238–241 | `main.@group:3.@test:2.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.13 `main.@group:3.@test:2`](#symbol-b17f3f62d6116ee9) | `isAvailable` vrátí `true`, jinak vyhodí `PlatformException` s kódem `HC_ERROR` a zprávou. |
| <a id="symbol-b82be64c39294eef"></a>`SYMBOL-b82be64c39294eef` · 264–267 | `main.@group:3.@test:4.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.15 `main.@group:3.@test:4`](#symbol-3459d9e783fae780) | `isAvailable` vrátí `true`, jinak vyhodí `PlatformException` s kódem `HC_ERROR`. |
| <a id="symbol-8918952bb6193204"></a>`SYMBOL-8918952bb6193204` · 274–278 | `main.@group:3.@test:5.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.16 `main.@group:3.@test:5`](#symbol-bfc742402243be85) | `isAvailable` vrátí `true`, `getGrantedPermissions` prázdný seznam, jinak `null`. |
| <a id="symbol-7f560140764d217f"></a>`SYMBOL-7f560140764d217f` · 292–302 | `main.@group:4.@test:1.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.17 `main.@group:4.@test:1`](#symbol-b4ba4dcfa550b621) | Podle metody: `isAvailable` vrátí `true`, `getGrantedPermissions` i `requestPermissions` jen kroky, jinak `null`. |
| <a id="symbol-d4d7cdd199e6304f"></a>`SYMBOL-d4d7cdd199e6304f` · 314–325 | `main.@group:4.@test:2.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.18 `main.@group:4.@test:2`](#symbol-73f0bee71064fc92) | Podle metody: `getGrantedPermissions` vrátí před dialogem jen kroky a po něm `_all`; `requestPermissions` nastaví `afterDialog` a vrátí `_all`. |
| <a id="symbol-505145effa5d2a50"></a>`SYMBOL-505145effa5d2a50` · 335–345 | `main.@group:4.@test:3.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.19 `main.@group:4.@test:3`](#symbol-7a4f50a0e8a00b2e) | Podle metody: `getGrantedPermissions` vrátí prázdný seznam, `requestPermissions` vyhodí `PlatformException` s kódem `HC_NO_LAUNCHER`. |
| <a id="symbol-01f60608145c3129"></a>`SYMBOL-01f60608145c3129` · 364–368 | `main.@group:5.@test:1.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.20 `main.@group:5.@test:1`](#symbol-7de852409487d0ee) | `isAvailable` vrátí `true`, `getGrantedPermissions` vrátí `_all`, jinak `null`. |
| <a id="symbol-bbddbc03abbe1adb"></a>`SYMBOL-bbddbc03abbe1adb` · 381–386 | `main.@group:5.@test:2.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.21 `main.@group:5.@test:2`](#symbol-6675d7aa78f286b4) | Kromě `isAvailable` zvýší počítadlo nativních volání; `getGrantedPermissions` vrátí `_all`, jinak `null`. |
| <a id="symbol-a6c524ffa8cc4674"></a>`SYMBOL-a6c524ffa8cc4674` · 397 | `main.@group:5.@test:3.@callback:1`, hodiny `HealthConnectService.clock` | [případ 8.22 `main.@group:5.@test:3`](#symbol-fdf59f6087f4e32e) | Vrátí `now` případu (4. 9. 2026 12:00). |
| <a id="symbol-6ba36c018d804305"></a>`SYMBOL-6ba36c018d804305` · 402–406 | `main.@group:5.@test:3.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.22 `main.@group:5.@test:3`](#symbol-fdf59f6087f4e32e) | `isAvailable` vrátí `true`, `getGrantedPermissions` vrátí `_all`, jinak `null`. |
| <a id="symbol-9595d6729b6f6056"></a>`SYMBOL-9595d6729b6f6056` · 412 | `main.@group:5.@test:3.@callback:2`, hodiny `HealthConnectService.clock` | [případ 8.22 `main.@group:5.@test:3`](#symbol-fdf59f6087f4e32e) | Vrátí `now` + 1 h. |
| <a id="symbol-3bee4e347a64ed8b"></a>`SYMBOL-3bee4e347a64ed8b` · 417 | `main.@group:5.@test:3.@callback:3`, hodiny `HealthConnectService.clock` | [případ 8.22 `main.@group:5.@test:3`](#symbol-fdf59f6087f4e32e) | Vrátí `now` + 6 h 1 min. |
| <a id="symbol-788d41c9a4731e24"></a>`SYMBOL-788d41c9a4731e24` · 425–429 | `main.@group:5.@test:4.@mockNative:1`, obsluha kanálu předaná `mockNative` | [případ 8.23 `main.@group:5.@test:4`](#symbol-c0df04220db15d8b) | `isAvailable` vrátí `true`, `getGrantedPermissions` vrátí `_all`, jinak `null`. |
| <a id="symbol-e35129334810e2ed"></a>`SYMBOL-e35129334810e2ed` · 60 | `_soubory.@where:1`, filtr `where` | [helper `_soubory`](#symbol-ff0b043b8c35d66d) | Ponechá soubory, jejichž cesta končí některou z přípon. |
| <a id="symbol-448860ad3459e6e8"></a>`SYMBOL-448860ad3459e6e8` · 60 | `_soubory.@where:1.@any:1`, test `any` uvnitř filtru | [helper `_soubory`](#symbol-ff0b043b8c35d66d) | Zjistí, zda cesta souboru končí danou příponou. |
| <a id="symbol-545aff00d89885bb"></a>`SYMBOL-545aff00d89885bb` · 161 | `main.@group:3.@test:1.@map:1`, projekce `map` | [případ 9.8 `main.@group:3.@test:1`](#symbol-7803bb2f1f491346) | Z popisu zdroje vezme `id`. |
| <a id="symbol-ca05803e2bec7a29"></a>`SYMBOL-ca05803e2bec7a29` · 273 | `main.@group:4.@test:1.@map:1`, projekce `map` | [případ 9.11 `main.@group:4.@test:1`](#symbol-87df367c8bd02466) | Z řádku vezme `localUuid`. |
| <a id="symbol-f5692fcc23b31d6d"></a>`SYMBOL-f5692fcc23b31d6d` · 297 | `main.@group:4.@test:2.@map:1`, projekce `map` | [případ 9.12 `main.@group:4.@test:2`](#symbol-3b96f0450d2343b4) | Z řádku vezme `localUuid`. |
| <a id="novy-symbol-device-context-test-main-group-2-test-2-where-1"></a>žádné ID (nový symbol, není klíčem C1) · 121 | `main.@group:2.@test:2.@where:1` v modulu 1, filtr `where` | [případ 1.6 `main.@group:2.@test:2`](#symbol-68efaf02ce1fea9f) | Ponechá řádky zdroje služby, které po odsazení nezačínají `//` (filtr přidaný opravou K7-28). Symbol není ve zmrazeném inventáři a na této stránce má jen popis. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „napořád“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje Kotlin, manifest, lokalizace a zdroj aplikace jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o auditech, rozhodnutích a stavu před opravou („dřív“, „na kódu před … spadne“) jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 1 a 2 se liší od zmrazeného pinu; posunuté rozsahy má jen modul 1 (zmrazený rozsah je u dotčených identit uveden jako historie) a modul 1 má navíc nový symbol mimo zmrazený inventář. Přiřazení všech 289 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/core/services/device_context.dart`, `third_party/health/…/HealthDataReader.kt`, `android/app/src/main/kotlin/com/glucobite/mobile/MainActivity.kt`, `android/app/src/main/AndroidManifest.xml`, soubory pod `lib/` a `android/app/src/main`, `settings_page.dart`, lokalizace `lib/l10n/app_*.arb`, `account_switch_cleanup.dart` a `sync_service.dart`. Nečetly se ani serverové soubory zmíněné v komentářích (`backend/schemas/health_connect.py`, `wearable_source_priority.py`, `test_app_error_telemetry_2026_08.py`). Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
