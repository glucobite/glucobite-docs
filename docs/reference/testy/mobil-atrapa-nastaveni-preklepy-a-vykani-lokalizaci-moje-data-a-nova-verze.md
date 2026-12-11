# Testy mobilu: atrapa nastavení, překlepy a vykání v lokalizacích, obrazovka Moje data a oznámení nové verze

**Vlastník oblasti:** vývoj / testy mobilu: sdílená atrapa služby uživatelského nastavení, lokalizace (překlepy, tvary počtů, vykání a oslovení bez rodu, texty obrazovky ruční glykémie), jazykové verze obrazovky Moje data se smazáním účtu a proužek a řádek oznámení nové verze aplikace.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `mock_user_settings_service.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `5bc4eda02`). Odebrané registrace posunuly čítače `@…:N`: jméno, které na HEAD patří jiné registraci, popisuje registraci na HEAD a jména, která na HEAD neexistují, mají kartu „Vyřazená jednotka“.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/helpers/mock_user_settings_service.dart` | `93504c894d2a31b3183ae0595a501519a17e0de6719b92ff8c2462183fcfa459` | 258 |
| `mobile/test/l10n/u3_2_preklepy_arb_2026_10_08_test.dart` | `3d5bfc1d568093154186f75812a398291bc2414dc26125cbef672e18420ec991` | 90 |
| `mobile/test/l10n/u3_5_vykani_2026_10_08_test.dart` | `884a3942ddd91eb2e0ee194cf648f204b06bba6d86c99065f9e2700724689c33` | 271 |
| `mobile/test/my_data_l10n_2026_09_23_test.dart` | `b7e24ba3788ad1e67cba36aff2d096d90771c8a924568f3472c6f373c08bb495` | 285 |
| `mobile/test/nova_verze_oznameni_2026_09_24_test.dart` | `ef4c9013db4778599b41fcb9719b92c851059c8e790566ad5aba1f208bd8bf93` | 601 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Místní nastavení](../mobile/mistni-nastaveni.md) · [Ruční měření](../mobile/cgm-hub-a-rucni-mereni.md) · [Moje data: obrazovka](../mobile/moje-data-obrazovka.md) · [Moje data: klient](../mobile/moje-data-klient.md) · [Odvolání před výmazem](../../technika/odvolani-pred-vymazem.md) · [Verze a aktualizace](../mobile/verze-a-aktualizace.md) · [Oznámení nové verze](../mobile/aktualizace-obrazovky.md)

Pět mobilních testových modulů: sdílená atrapa `UserSettingsService` s výchozími odpověďmi, kontroly překlepů a tvarů počtů v lokalizacích, vykání a oslovení bez rodu v české a slovenské lokalizaci včetně obrazovky ruční glykémie, jazykové verze obrazovky Moje data s pojistkou smazání účtu a nabídka nové verze aplikace (brána verzí, odstup po zavření, proužek a řádek v Nastavení). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o osobních údajích a smazání účtu

Žádný z testů nedokládá ochranu soukromí obecně. S osobními údaji a nevratným smazáním účtu souvisí jen několik konkrétních asercí nad lokalizacemi, textem souborů a obrazovkou:

- [Modul 2, případ 2.6](#symbol-135bf266adf6cc46): soubory složky `lib/l10n` (ARB a vygenerované Dart) nesmějí obsahovat osolený otisk jména ani příjmení majitele; hodnoty jména test ani tato stránka neuvádějí.
- [Modul 2, případ 2.5](#symbol-1ecf5f0dc92377d9): příklad jména v nápovědě účtu je v češtině, angličtině a slovenštině obecný vzor.
- [Modul 4, případ 4.4](#symbol-403b670455593e0b): kontrolní slovo pro smazání účtu je ve všech jazycích stejné a výzva i popisek ho ukazují.
- [Modul 4, případ 4.6](#symbol-c548ebb5a4dd2a01): v angličtině je varování před smazáním účtu přeložené a tlačítko smazání zůstane neaktivní, dokud není opsané slovo a vyplněné heslo.

Ostatní moduly (atrapa nastavení, vykání, oznámení nové verze) soukromí neověřují. Smazání účtu se v testech neodesílá; dvojník serveru odpovídá bez sítě. Syntetické heslo z testu se na stránce, v registru ani v doprovodné evidenci neopisuje; evidence ho drží jen jako otisk SHA-256.

V souborech je 396 evidovaných identit: 53 terminálních test cases, 26 vlastních pomocných definic (atrapa nastavení s funkcemi sdíleného pomocníka, funkce modulu, testovací dvojníci serveru a přihlášení s konstruktorem, metodami a getterem a lokální funkce skupin), 19 registračních kořenů (mobilní `main`, jejich skupiny, `setUp` a `tearDown`) a 298 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, dávka inzulinu a IOB v U. V těchto testech se objevují jen jako text lokalizací (např. 0,6 U v upozornění na korekci, nápověda o přesnosti výpočtu IOB) a jako výchozí hodnoty atrapy nastavení převzaté z produkčních konstant, jejichž číselné hodnoty se zde nečtou. Počet načtených dávek z pera je počet záznamů, ne množství v U. Čas je v minutách, hodinách a dnech podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Žádný případ nemá vazbu na výpočetní kartu CALC; u každého je důvod uvedený. Případy 4.4 a 4.6 se týkají místního pravidla [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) (kontrolní slovo a heslo, které odemknou potvrzení smazání účtu); jeho záznam ve `vypocty-vyznam.json` je zatím kandidát čekající na deduplikaci a karta jeho ID neuvádí, proto jde jen o odkaz, ne o CALC vazbu. Ostatní případy (texty lokalizací, textové kontroly zdroje, brána verzí, odstup po zavření a widgety oznámení nové verze) se výpočtu netýkají. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `mock_user_settings_service.dart`

**Zdroj:** `mobile/test/helpers/mock_user_settings_service.dart`

Sdílený pomocník testové sady bez `main` a bez případů. Definuje atrapu [`UserSettingsService`](../mobile/mistni-nastaveni.md#symbol-9a14c3b6f142674a) přes mocktail a funkce, které registrují fallback hodnoty pro `any()` ([`PenConfig`](../mobile/novopen-nfc-driver.md#symbol-2bb8f2a0b8df6823), [`PenAutoPrimeSettings`](../mobile/nastaveni-prostriku.md#symbol-2f83c1cabb1cb246)) a nastaví výchozí odpovědi metod služby. Žádný jiný modul této stránky ho neimportuje; stránka ho popisuje jako součást dávky. Doc komentář třídy na ř. 7–22 popisuje důvod vzniku a pravidlo, že nová metoda služby má dostat default; poznámky o odstraněných stubech (ř. 141–150, 254) jsou historické poznámky autora testu.

### Pomocné definice

<a id="symbol-dfb0452eb310e99c"></a>
#### `MockUserSettingsService`

**ID:** `SYMBOL-dfb0452eb310e99c` · **Umístění:** `7–23` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 7–22, deklarace na ř. 23: atrapa `Mock` z mocktail, která implementuje `UserSettingsService` a nemá vlastní členy; odpovědi jí nastaví až `stubUserSettingsDefaults` nebo test. Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používají helpery [`createMockUserSettingsService`](#symbol-c35e67b7b9992385), [`stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd). Jiný modul této stránky ho přímo nepoužívá.

<a id="symbol-ce3dea54aea4fac0"></a>
#### `registerUserSettingsFallbacks`

**ID:** `SYMBOL-ce3dea54aea4fac0` · **Umístění:** `25–35` · **Role:** pomocná definice

Doc komentář na ř. 25–27, deklarace na ř. 28: zaregistruje fallback hodnoty pro `any()`: `DateTime.utc(2020)`, konstantní `PenConfig` s `penId` a `name` `fallback` a `insulinType` `rapid`, prázdný seznam `PenConfig` a `PenAutoPrimeSettings.off`. Tvrzení doc komentáře o idempotenci se zde nedokládá. Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používá helper [`createMockUserSettingsService`](#symbol-c35e67b7b9992385). Jiný modul této stránky ho přímo nepoužívá.

<a id="symbol-c35e67b7b9992385"></a>
#### `createMockUserSettingsService`

**ID:** `SYMBOL-c35e67b7b9992385` · **Umístění:** `37–50` · **Role:** pomocná definice

Doc komentář na ř. 37–44 (s ukázkou přepsání jedné odpovědi), deklarace na ř. 45: zavolá [`registerUserSettingsFallbacks`](#symbol-ce3dea54aea4fac0), vytvoří [`MockUserSettingsService`](#symbol-dfb0452eb310e99c), nastaví na něm [`stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) a vrátí ho. Použití mimo moduly této stránky se nečetlo. Modul sám případy nemá. Jiný modul této stránky ho přímo nepoužívá.

<a id="symbol-04524ca367e2d0dd"></a>
#### `stubUserSettingsDefaults`

**ID:** `SYMBOL-04524ca367e2d0dd` · **Umístění:** `52–258` · **Role:** pomocná definice

Doc komentář na ř. 52–53, deklarace na ř. 54: na zadaném mocku [`MockUserSettingsService`](#symbol-dfb0452eb310e99c) nastaví přes `when` a `thenAnswer` výchozí odpovědi metod služby po sekcích (průvodce, základní preference, termín u lékaře, soukromí, alarmy, trendové prahy, graf, kurzory synchronizace, Libre, pera, LibreLinkUp, Dexcom Share a migrace). Část odpovědí vrací produkční konstanty `UserSettingsService.default…` (jazyk, jednotka glykémie, cíle glykémie, typ pera a senzoru, motiv, prahy alarmů, trendové prahy a rozsah grafu; jejich hodnoty v mmol/l, minutách nebo hodinách se zde nečtou); ostatní odpovědi jsou pevné hodnoty (`null`, `false`, `true`, prázdné kolekce, prázdný řetězec, `auto`, `ous`, `1` a `0.0`). Doc komentář třídy a komentář sekce alarmů na ř. 110 tvrdí, že defaulty (u alarmů klinické) jsou z produkčních konstant; vypínače alarmů a upozornění ale vracejí pevné `true` nebo `false`. Platí kód (FIND-D3-1960). Stuby odkladu alarmu (`getAlarmSnoozeMinutes`, `setAlarmSnoozeMinutes`) commit `5bc4eda02` odebral spolu se smazaným nastavením. Výpočet dávky, IOB ani alarmů se tu nespouští. Modul sám případy nemá; v modulu ho podle výskytu jména ve zdroji používá helper [`createMockUserSettingsService`](#symbol-c35e67b7b9992385). Jiný modul této stránky ho přímo nepoužívá.

## Modul 2: `u3_2_preklepy_arb_2026_10_08_test.dart`

**Zdroj:** `mobile/test/l10n/u3_2_preklepy_arb_2026_10_08_test.dart`

Případy čtou hotové lokalizace přes `lookupAppLocalizations` pro `cs`, `en` a `sk` (proměnné `main`) a porovnávají vrácené texty s literály testu; případ 2.6 za běhu čte soubory složky `lib/l10n` a hledá v nich osolené otisky jména a příjmení majitele přes pomocný modul `_otisky_majitele.dart` (nečten). Hlavička na ř. 1–19 vyjmenovává hlídané texty a jejich chybné tvary před opravou; jde o historickou poznámku autora testu.

### Dohledatelné test cases

<a id="symbol-ed75724d907225f6"></a>
#### 2.1 Český text chybějícího typu pera je „⚠ Typ nenastaven“

**ID:** `SYMBOL-ed75724d907225f6` · **Volání `test`:** ř. 34 · **Callback:** `34–36` · **Zmrazený rozsah (historie):** `32–34` · **Původní název:** `typ_nenastaven_bez_preklepu_2026_10_08`

**Příprava:** Česká lokalizace `cs` z `main`.

**Požadovaný assert contract:** `insulinPensSubtypeMissing` se rovná `⚠ Typ nenastaven`.

**Meze:** Kontroluje se jen čeština. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-91b0e19e132b8387"></a>
#### 2.2 Český počet dnů nositelného zdroje pro 0, 1, 2, 4 a 5

**ID:** `SYMBOL-91b0e19e132b8387` · **Volání `test`:** ř. 38 · **Callback:** `38–44` · **Zmrazený rozsah (historie):** `36–42` · **Původní název:** `dny_nositelne_cesky_tvary_0_1_2_5_2026_10_08`

**Příprava:** Česká lokalizace; `wearableBreakdownEntry` se zdrojem `Garmin`.

**Požadovaný assert contract:** Pro 0 vrátí `Garmin: 0 dnů`, pro 1 `Garmin: 1 den`, pro 2 `Garmin: 2 dny`, pro 4 `Garmin: 4 dny` a pro 5 `Garmin: 5 dnů`.

**Meze:** Zkoušejí se jen hodnoty 0, 1, 2, 4 a 5 a jen čeština; 3 ani hodnoty nad 5 se nezkoušejí. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-76d3f2dd89b883d0"></a>
#### 2.3 Počet načtených dávek z pera má správný tvar v češtině a ve slovenštině

**ID:** `SYMBOL-76d3f2dd89b883d0` · **Volání `test`:** ř. 46 · **Callback:** `46–55` · **Zmrazený rozsah (historie):** `44–53` · **Původní název:** `nactene_davky_cesky_tvary_1_2_5_2026_10_08`

**Příprava:** Lokalizace `cs` a `sk`; `penScanLoadedDoses` s počtem záznamů.

**Požadovaný assert contract:** Čeština: 1 dá `✅ Načtena 1 dávka`, 2 `✅ Načteny 2 dávky`, 4 `✅ Načteny 4 dávky` a 5 `✅ Načteno 5 dávek`; slovenština: 1 dá `✅ Načítaná 1 dávka`, 2 `✅ Načítané 2 dávky` a 5 `✅ Načítaných 5 dávok`.

**Meze:** Slovenština se zkouší jen pro 1, 2 a 5. Jde o počet načtených záznamů, ne o množství inzulinu v U. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-11c47f50b07d3435"></a>
#### 2.4 Texty důvěry výživy a nápověda typu pera mají diakritiku

**ID:** `SYMBOL-11c47f50b07d3435` · **Volání `test`:** ř. 57 · **Callback:** `57–62` · **Zmrazený rozsah (historie):** `55–60` · **Původní název:** `diakritika_duvera_vyzivy_a_napoveda_pera_2026_10_08`

**Příprava:** Česká lokalizace.

**Požadovaný assert contract:** `nutritionConfVerified` je `Ověřeno`, `nutritionConfLabel` `Etiketové`, `nutritionConfCommunity` `Komunitní` a `addPenRapidSubtypeHint` `Ovlivňuje přesnost výpočtu IOB.`

**Meze:** Kontroluje se jen čeština a jen text nápovědy; výpočet IOB v U se nespouští. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-1ecf5f0dc92377d9"></a>
#### 2.5 Příklad jména v nápovědě účtu je v češtině, angličtině a slovenštině obecný

**ID:** `SYMBOL-1ecf5f0dc92377d9` · **Volání `test`:** ř. 64 · **Callback:** `64–71` · **Zmrazený rozsah (historie):** `62–69` · **Původní název:** `priklad_jmena_v_napovede_2026_10_08`

**Příprava:** Lokalizace `cs`, `en` a `sk`; pole `accountFirstNameHint` a `accountLastNameHint`.

**Požadovaný assert contract:** Čeština `např. Jan` a `např. Novák`, angličtina `e.g. John` a `e.g. Doe`, slovenština `napr. Ján` a `napr. Novák`.

**Meze:** Test porovnává pevné řetězce; že nejde o skutečné jméno, plyne jen z hlavičky. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-135bf266adf6cc46"></a>
#### 2.6 Soubory lokalizace neobsahují otisk jména ani příjmení majitele

**ID:** `SYMBOL-135bf266adf6cc46` · **Volání `test`:** ř. 73 · **Callback:** `73–89` · **Zmrazený rozsah (historie):** `71–84` · **Původní název:** `prijmeni_majitele_nikde_v_l10n_2026_10_08`

**Příprava:** Za běhu se vyberou soubory složky `lib/l10n` s příponou `.arb` nebo `.dart` a každý se přečte jako text.

**Požadovaný assert contract:** Souborů je aspoň 7 (důvod v testu: 3 ARB a 4 vygenerované soubory Dart) a pro žádný nevrátí `om.najdi` s otisky `om.prijmeni` a `om.jmeno` nález (`isEmpty`).

**Meze:** Funkce `najdi`, otisky a jejich sůl jsou v `_otisky_majitele.dart`, který se nečetl; hodnoty jména test ani tato stránka neuvádějí. Název zmiňuje jen příjmení, kód hledá i jméno. Podsložky `lib/l10n` se neprocházejí (`listSync` bez rekurze). Vazba: případ je textová kontrola zdrojových souborů; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-85232d962137cbdd"></a>
#### `main`

**ID:** `SYMBOL-85232d962137cbdd` · **Umístění:** `29–90` · **Zmrazený rozsah (historie):** `27–85` · **Role:** registrační kořen

Registrační kořen; před registrací vytvoří lokalizace `cs`, `en` a `sk`. Lokální `void main()` registruje 6 případů na nejvyšší úrovni; volajícím je testovací framework.

## Modul 3: `u3_5_vykani_2026_10_08_test.dart`

**Zdroj:** `mobile/test/l10n/u3_5_vykani_2026_10_08_test.dart`

Případy skupin A+B a C volají pomocné funkce modulu [`_nalezTykani`](#symbol-61fe1f95239bb2e8) a [`_nalezRodu`](#symbol-2d1eca8128c3a365); ty za běhu čtou `lib/l10n/app_cs.arb` nebo `app_sk.arb` přes [`_hodnoty`](#symbol-310153e401daa112) a hledají slova ze seznamů `_tykaniCs` a `_tykaniSk` a shody regulárních výrazů `_druhaOsoba`, `_rodVZavorce` a `_jsteMuzsky` (konstanty a proměnné modulu bez vlastní identity). Ostatní případy porovnávají texty z `lookupAppLocalizations`, případ 3.9 čte zdroj obrazovky ruční glykémie jako text a případ 3.10 vykreslí [`ManualGlucoseEntryPage`](../mobile/cgm-hub-a-rucni-mereni.md#symbol-f5beb85246040a2e) v angličtině. Hlavička na ř. 1–24 uvádí rozhodnutí o vykání a stav před opravou („Dnes padá“, počty nálezů na starší revizi); jde o historickou poznámku autora testu.

### Dohledatelné test cases

<a id="symbol-acc92300ccf9d052"></a>
#### 3.1 Český ARB nemá tykání podle seznamu slov a koncovek druhé osoby

**ID:** `SYMBOL-acc92300ccf9d052` · **Volání `test`:** ř. 141 · **Callback:** `141–143` · **Zmrazený rozsah (historie):** `140–142` · **Skupina:** [`main.@group:1`](#symbol-b5c198307e1ac08a) · **Původní název:** `cs_arb_bez_tykani_2026_10_08`

**Příprava:** [`_nalezTykani`](#symbol-61fe1f95239bb2e8) s jazykem `cs`.

**Požadovaný assert contract:** Výsledek je prázdná mapa (`isEmpty`).

**Meze:** Hledají se jen slova seznamu `_tykaniCs` a slova na `-eš`, `-íš`, `-áš` a `-ieš` mimo výjimky `_vyjimky2os`; jiné tvary tykání se nehledají. Klíče začínající `@` a netextové hodnoty se přeskočí. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-c3cd39cc724105e6"></a>
#### 3.2 Český ARB oslovuje bez rodu

**ID:** `SYMBOL-c3cd39cc724105e6` · **Volání `test`:** ř. 145 · **Callback:** `145–147` · **Zmrazený rozsah (historie):** `144–146` · **Skupina:** [`main.@group:1`](#symbol-b5c198307e1ac08a) · **Původní název:** `cs_arb_osloveni_bez_rodu_2026_10_08`

**Příprava:** [`_nalezRodu`](#symbol-2d1eca8128c3a365) s jazykem `cs`.

**Požadovaný assert contract:** Výsledek je prázdná mapa.

**Meze:** Hledá se jen rod v závorce za písmenem (`(a)`, `(la)`) a `jste` nebo `ste` s tvarem na `-l` po vybraných vložených slovech; klíč `rescueItemGramsVerify` z `_prvniOsoba` se přeskočí. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-a617857a21330cf9"></a>
#### 3.3 Vybrané české texty vykají v množném čísle a číslo v upozornění na korekci zůstane

**ID:** `SYMBOL-a617857a21330cf9` · **Volání `test`:** ř. 149 · **Callback:** `149–166` · **Zmrazený rozsah (historie):** `148–163` · **Skupina:** [`main.@group:1`](#symbol-b5c198307e1ac08a) · **Původní název:** `cs_vybrane_texty_vykaji_2026_10_08`

**Příprava:** Česká lokalizace `cs` z `main`.

**Požadovaný assert contract:** `historieJidlaNedostupna` obsahuje `Najdete je v historii`, `vsNovejsiVerzeSpravce` se rovná celé větě o novější verzi a správci serveru, `rescueRecentDisclaimer(15)` obsahuje `jste léčili`, `suppliesRestockQuestion` je `Kolik kusů jste přidali?`, `addPenSeededDosesDesc` obsahuje `jste vybrali`, `wizardV2ProfileIcrNoValue` obsahuje `dávku zadáte sami.`, `menuNotifHistorySub` je `Přečtěte si, co vám appka poslala` a `upozorneniKorekceN3` s argumentem `0.6` se rovná celé větě, že ještě působí 0,6 U inzulinu a korekce se k němu přičte.

**Meze:** Kontrolují se jen vybrané texty; ostatní klíče pokrývají případy 3.1 a 3.2 jen přes seznam slov. Hodnota 0,6 U je jen dosazený text, IOB ani korekce se nepočítají. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-8d1b42fdffd104dc"></a>
#### 3.4 Text zaškrtávátka gramáže je bez první osoby a bez rodu

**ID:** `SYMBOL-8d1b42fdffd104dc` · **Volání `test`:** ř. 168 · **Callback:** `168–173` · **Zmrazený rozsah (historie):** `165–170` · **Skupina:** [`main.@group:1`](#symbol-b5c198307e1ac08a) · **Původní název:** `vyjimka_prvni_osoba_zustava_2026_10_08`

**Příprava:** Česká lokalizace.

**Požadovaný assert contract:** `rescueItemGramsVerify` se rovná `Gramáž ověřena na obalu`.

**Meze:** Název případu i doc komentář konstanty `_prvniOsoba` popisují text v první osobě s rodem; případ vyžaduje bezrodý tvar bez první osoby (komentář na ř. 169–171 uvádí změnu U15). Platí kód (FIND-D3-1961). Výjimka `_prvniOsoba` ve funkci `_nalezRodu` zůstává. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-da102bc8b81de903"></a>
#### 3.5 Slovenský ARB nemá tykání podle seznamu slov a koncovek druhé osoby

**ID:** `SYMBOL-da102bc8b81de903` · **Volání `test`:** ř. 177 · **Callback:** `177–179` · **Zmrazený rozsah (historie):** `174–176` · **Skupina:** [`main.@group:2`](#symbol-5f8283fc7e31ed2a) · **Původní název:** `sk_arb_bez_tykania_2026_10_08`

**Příprava:** [`_nalezTykani`](#symbol-61fe1f95239bb2e8) s jazykem `sk`.

**Požadovaný assert contract:** Výsledek je prázdná mapa.

**Meze:** Hledají se jen slova seznamu `_tykaniSk`, slova na koncovky druhé osoby mimo výjimky `_vyjimky2os` a samostatné `Si offline`. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-b285a55efaa1bdf4"></a>
#### 3.6 Slovenský ARB oslovuje bez rodu

**ID:** `SYMBOL-b285a55efaa1bdf4` · **Volání `test`:** ř. 181 · **Callback:** `181–183` · **Zmrazený rozsah (historie):** `178–180` · **Skupina:** [`main.@group:2`](#symbol-5f8283fc7e31ed2a) · **Původní název:** `sk_arb_oslovenie_bez_rodu_2026_10_08`

**Příprava:** [`_nalezRodu`](#symbol-2d1eca8128c3a365) s jazykem `sk`.

**Požadovaný assert contract:** Výsledek je prázdná mapa.

**Meze:** Stejné výrazy jako u češtiny; klíč `rescueItemGramsVerify` se přeskočí i ve slovenštině. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-55e658d68dc33657"></a>
#### 3.7 Vybrané slovenské texty vykají

**ID:** `SYMBOL-55e658d68dc33657` · **Volání `test`:** ř. 185 · **Callback:** `185–190` · **Zmrazený rozsah (historie):** `182–187` · **Skupina:** [`main.@group:2`](#symbol-5f8283fc7e31ed2a) · **Původní název:** `sk_vybrane_texty_vykaju_2026_10_08`

**Příprava:** Slovenská lokalizace `sk` z `main`.

**Požadovaný assert contract:** `wizardV2WelcomeTitle` je `Vitajte v GlucoBite`, `syncZnovuOffline(1)` začíná `Ste offline.`, `historieJidlaNedostupna` obsahuje `Nájdete ich` a `rescueRecentDisclaimer(15)` obsahuje `ste liečili`.

**Meze:** Kontrolují se jen vybrané klíče. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-8ec3e265356cc02b"></a>
#### 3.8 Otázky obrazovky ruční glykémie jsou v lokalizacích a datum se řídí jazykem

**ID:** `SYMBOL-8ec3e265356cc02b` · **Volání `test`:** ř. 194 · **Callback:** `194–212` · **Zmrazený rozsah (historie):** `191–209` · **Skupina:** [`main.@group:3`](#symbol-1f85e12a0ed50ebd) · **Původní název:** `texty_v_arb_ve_3_jazycich_2026_10_08`

**Příprava:** Lokalizace `cs`, `en` a `sk` z `main`.

**Požadovaný assert contract:** Čeština: `manualGlucoseWhenMeasured` je `Kdy jste měřili?`, `manualGlucoseAtWhatTime` `V kolik hodin?` a `manualGlucoseFutureTime` obsahuje `Vyberte prosím čas`; angličtina: `When did you measure?`, `At what time?` a obsahuje `in the future`; slovenština: `Kedy ste merali?`. `manualGlucoseDate(8, 10, 2026)` dá v češtině a slovenštině `8. 10. 2026` a v angličtině `8/10/2026`. Žádný z anglických textů otázek neobsahuje znak z `[ěščřžýáíéůúňťď]`.

**Meze:** Slovenština se kontroluje jen u otázky `manualGlucoseWhenMeasured` a u data; diakritika se hledá jen v anglických textech. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-46e3dc4d9d93ee0f"></a>
#### 3.9 Zdroj obrazovky ruční glykémie nemá vybrané české řetězce natvrdo a používá klíče lokalizace

**ID:** `SYMBOL-46e3dc4d9d93ee0f` · **Volání `test`:** ř. 214 · **Callback:** `214–229` · **Zmrazený rozsah (historie):** `211–226` · **Skupina:** [`main.@group:3`](#symbol-1f85e12a0ed50ebd) · **Původní název:** `zdrojak_bez_natvrdo_cestiny_2026_10_08`

**Příprava:** Text souboru `lib/presentation/pages/cgm/manual_glucose_entry_page.dart` přečtený za běhu.

**Požadovaný assert contract:** Text neobsahuje `'Kdy jste měřili?'`, `'V kolik hodin?'`, `Tenhle čas je v budoucnosti` ani zápis data s tečkami z `_time`; obsahuje `l10n.manualGlucoseWhenMeasured`, `l10n.manualGlucoseAtWhatTime`, `l10n.manualGlucoseFutureTime` a `l10n.manualGlucoseDate(`.

**Meze:** Textová kontrola zdroje (soubor se zde nečetl). Jiné české řetězce se nehledají, takže hlavička „žádná natvrdo česká slova“ je širší než aserce. Vazba: případ je textová kontrola zdrojových souborů; nejde o výpočet.

<a id="symbol-fba96ca0b91e3f4f"></a>
#### 3.10 Anglická obrazovka ruční glykémie ukáže datum a otázky výběru času anglicky

**ID:** `SYMBOL-fba96ca0b91e3f4f` · **Volání `testWidgets`:** ř. 234 · **Callback:** `235–269` · **Zmrazený rozsah (historie):** `232–266` · **Skupina:** [`main.@group:3`](#symbol-1f85e12a0ed50ebd) · **Původní název:** `en_obrazovka_datum_a_vyber_casu_anglicky_2026_10_08`

**Příprava:** Čas `DateTime.now()`; `MaterialApp` s jazykem `en`, lokalizacemi aplikace a `ManualGlucoseEntryPage`. Ťuknutí na ikonu `edit_calendar`, pak na `OK` a nakonec na `Cancel`.

**Požadovaný assert contract:** Datum ve tvaru den/měsíc/rok z `DateTime.now()` je vidět jednou; po ťuknutí na kalendář je jeden widget `Text`, pro který [`main.@group:3.stejnyText`](#symbol-b5aa110a9236d47d) s `When did you measure?` vrátí `true`, a `Kdy jste měřili?` vidět není; po `OK` je jeden s `At what time?` a `V kolik hodin?` vidět není.

**Meze:** Výběr data a času se jen otevře a zavře, nic se neukládá a glykémie v mmol/l se nezadává. Po `Cancel` se nic nekontroluje. Vazba: případ ověřuje jen texty a prvky obrazovky; nejde o výpočet.

### Vlastní pomocné definice a registrace

<a id="symbol-310153e401daa112"></a>
#### `_hodnoty`

**ID:** `SYMBOL-310153e401daa112` · **Umístění:** `69–77` · **Zmrazený rozsah (historie):** `68–76` · **Role:** pomocná definice

Přečte `lib/l10n/app_$loc.arb` relativně k pracovnímu adresáři testu, dekóduje JSON a vrátí mapu klíč → text jen pro klíče, které nezačínají `@`, a hodnoty typu `String`. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používají ho helpery [`_nalezTykani`](#symbol-61fe1f95239bb2e8), [`_nalezRodu`](#symbol-2d1eca8128c3a365).

<a id="symbol-45e0ef5597b8145c"></a>
#### `_slova`

**ID:** `SYMBOL-45e0ef5597b8145c` · **Umístění:** `81–85` · **Zmrazený rozsah (historie):** `80–84` · **Role:** pomocná definice

Sestaví regulární výraz bez rozlišení velikosti písmen, který najde kterékoli slovo seznamu jako celé slovo (okolo nesmí být písmeno podle `\p{L}`). Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nepoužívá přímo; používá ho helper [`_nalezTykani`](#symbol-61fe1f95239bb2e8).

<a id="symbol-61fe1f95239bb2e8"></a>
#### `_nalezTykani`

**ID:** `SYMBOL-61fe1f95239bb2e8` · **Umístění:** `104–120` · **Zmrazený rozsah (historie):** `103–119` · **Role:** pomocná definice

Pro jazyk `cs` nebo `sk` projde texty z [`_hodnoty`](#symbol-310153e401daa112) a ke každému klíči sebere shody slov z `_tykaniCs` nebo `_tykaniSk` (výraz z [`_slova`](#symbol-45e0ef5597b8145c)), slova na `-eš`, `-íš`, `-áš` a `-ieš` mimo výjimky `_vyjimky2os` a u slovenštiny samostatné `Si offline`; vrátí jen klíče s nálezem. Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 3.1, 3.5).

<a id="symbol-2d1eca8128c3a365"></a>
#### `_nalezRodu`

**ID:** `SYMBOL-2d1eca8128c3a365` · **Umístění:** `122–133` · **Zmrazený rozsah (historie):** `121–132` · **Role:** pomocná definice

Projde texty z [`_hodnoty`](#symbol-310153e401daa112) kromě klíčů z `_prvniOsoba` a sebere shody rodu v závorce (`_rodVZavorce`) a oslovení `jste` nebo `ste` s tvarem na `-l` (`_jsteMuzsky`); vrátí jen klíče s nálezem. Podle výskytu jména ve zdroji ho používají 2 z 10 případů modulu (č. 3.2, 3.6).

<a id="symbol-9295b1533b8b4d44"></a>
#### `main`

**ID:** `SYMBOL-9295b1533b8b4d44` · **Umístění:** `135–271` · **Zmrazený rozsah (historie):** `134–268` · **Role:** registrační kořen

Registrační kořen; před registrací vytvoří lokalizace `cs`, `en` a `sk`. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-b5c198307e1ac08a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b5c198307e1ac08a` · **Volání:** ř. 140 · **Umístění:** `140–174` · **Zmrazený rozsah (historie):** `139–171` · **Role:** registrační kořen

Skupina `A+B. čeština vyká, bez rodu` registruje 4 případy (č. 3.1, 3.2, 3.3, 3.4).

<a id="symbol-5f8283fc7e31ed2a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5f8283fc7e31ed2a` · **Volání:** ř. 176 · **Umístění:** `176–191` · **Zmrazený rozsah (historie):** `173–188` · **Role:** registrační kořen

Skupina `C. slovenština vyká, bez rodu` registruje 3 případy (č. 3.5, 3.6, 3.7).

<a id="symbol-1f85e12a0ed50ebd"></a>
#### `main.@group:3`

**ID:** `SYMBOL-1f85e12a0ed50ebd` · **Volání:** ř. 193 · **Umístění:** `193–270` · **Zmrazený rozsah (historie):** `190–267` · **Role:** registrační kořen

Skupina `D. obrazovka ruční glykémie` registruje 3 případy (č. 3.8, 3.9, 3.10) a definuje lokální funkci [`main.@group:3.stejnyText`](#symbol-b5aa110a9236d47d).

<a id="symbol-b5aa110a9236d47d"></a>
#### `main.@group:3.stejnyText`

**ID:** `SYMBOL-b5aa110a9236d47d` · **Umístění:** `231–232` · **Zmrazený rozsah (historie):** `228–229` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-1f85e12a0ed50ebd)

Lokální funkce skupiny: vrátí `true`, když je widget `Text` a jeho `data` se rovná zadanému textu nebo tomuto textu velkými písmeny. Podle výskytu jména ve zdroji ho používá 1 z 10 případů modulu (č. 3.10).

## Modul 4: `my_data_l10n_2026_09_23_test.dart`

**Zdroj:** `mobile/test/my_data_l10n_2026_09_23_test.dart`

Případy skupin A a B čtou lokalizace přes `lookupAppLocalizations` a lokální funkci [`main.@group:1.texty`](#symbol-19aeb7f0f021cd7c); případy skupiny C vykreslí [`MyDataPage`](../mobile/moje-data-obrazovka.md) přes [`main.@group:3.pumpPage`](#symbol-f029f001164ef583) s routerem `GoRouter` a s testovacími dvojníky [`TichyApi`](#symbol-1cb8db1caf57fb78) a [`TichyAuth`](#symbol-0a83d76edd3c8ccf), které `setUp` registruje v `GetIt` místo [`DataSubjectApiClient`](../mobile/moje-data-klient.md#symbol-8ad5b32e102b3fc2) a [`AuthRepository`](../mobile/prihlaseni.md#symbol-5aec147b4b7bd10a). Konstanta `kDeleteConfirmWord` pochází z produkční obrazovky. Doc komentář na ř. 1–28 popisuje důvod testu a mutace, kterými ho autor ověřoval; jde o tvrzení autora testu. Syntetické heslo z případu 4.6 se neopisuje.

### Dohledatelné test cases

<a id="symbol-fef0d253b23b4ace"></a>
#### 4.1 Žádný vybraný text obrazovky Moje data není prázdný v češtině, angličtině ani slovenštině

**ID:** `SYMBOL-fef0d253b23b4ace` · **Volání `test`:** ř. 142 · **Callback:** `142–147` · **Skupina:** [`main.@group:1`](#symbol-b8b308b590e188e3) · **Původní název:** `$kod — žádný text není prázdný`

**Příprava:** Smyčka přes kódy `cs`, `en` a `sk` registruje tento případ pro každý jazyk zvlášť; pro daný jazyk lokalizace a seznam z [`main.@group:1.texty`](#symbol-19aeb7f0f021cd7c).

**Požadovaný assert contract:** Každý z 47 textů seznamu je po oříznutí mezer neprázdný.

**Meze:** Kontrolují se jen texty seznamu `texty`, ne každý klíč lokalizace, o kterém mluví hlavička modulu. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-43494b0a4940fd79"></a>
#### 4.2 Anglické texty se od českých liší a nemají českou diakritiku

**ID:** `SYMBOL-43494b0a4940fd79` · **Volání `test`:** ř. 150 · **Callback:** `150–159` · **Skupina:** [`main.@group:1`](#symbol-b8b308b590e188e3) · **Původní název:** `en ⛔ nekopíruje češtinu (kromě značky a kontrolního slova)`

**Příprava:** Seznamy z [`main.@group:1.texty`](#symbol-19aeb7f0f021cd7c) pro `cs` a `en`.

**Požadovaný assert contract:** Pro každý index se anglický text nerovná českému a spojený anglický text neobsahuje znak z `[ěščřžýáíéůúňťď]`.

**Meze:** Název zmiňuje výjimku pro značku a kontrolní slovo; kód žádnou výjimku nemá a porovnává každý index seznamu. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-1253b0d1dda527fd"></a>
#### 4.3 Slovenské texty se u vybraných vět liší od českých

**ID:** `SYMBOL-1253b0d1dda527fd` · **Volání `test`:** ř. 161 · **Callback:** `161–177` · **Skupina:** [`main.@group:1`](#symbol-b8b308b590e188e3) · **Původní název:** `sk je opravdu slovenština, ⛔ ne zkopírovaná čeština`

**Příprava:** Lokalizace `cs` a `sk`.

**Požadovaný assert contract:** `myDataTitle`, `myDataExportZipTitle`, `myDataDeleteTileTitle`, `myDataDeleteWarningTitle`, `myDataDeleteWarningIntro`, `myDataDeleteConfirmSubmit` a `myDataDeleteErrorWrongPassword` se ve slovenštině nerovnají češtině.

**Meze:** Jen vybrané věty; komentář na ř. 165–168 zdůvodňuje, proč se rozdíl nepožaduje u každého textu. Vazba: případ porovnává jen lokalizovaný text rozhraní; nejde o výpočet a jiná CALC karta pro něj není.

<a id="symbol-403b670455593e0b"></a>
#### 4.4 Kontrolní slovo je `SMAZAT` a výzva i popisek ho ukážou v každém jazyce

**ID:** `SYMBOL-403b670455593e0b` · **Volání `test`:** ř. 181 · **Callback:** `181–192` · **Skupina:** [`main.@group:2`](#symbol-5844c1de475e86bb) · **Původní název:** `ve všech jazycích se opisuje totéž a text ho ukáže`

**Příprava:** Konstanta `kDeleteConfirmWord`; smyčka přes `cs`, `en` a `sk` uvnitř případu.

**Požadovaný assert contract:** `kDeleteConfirmWord` je `SMAZAT`; pro každý jazyk obsahuje `myDataDeleteConfirmPrompt` i `myDataDeleteConfirmWordLabel` s tímto slovem slovo samo.

**Meze:** Porovnání vstupu se slovem se nespouští; že se slovo nepřekládá, plyne jen z konstanty. Vazba: případ ověřuje jen hodnotu kontrolního slova a jeho zobrazení v lokalizacích; místní pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) má ve `vypocty-vyznam.json` zatím jen kandidátní záznam čekající na deduplikaci a karta jeho ID neuvádí, proto se CALC vazba neuvádí.

<a id="symbol-81c84786ee8c193e"></a>
#### 4.5 Anglická obrazovka Moje data má anglické nadpisy a dlaždice

**ID:** `SYMBOL-81c84786ee8c193e` · **Volání `testWidgets`:** ř. 226 · **Callback:** `227–239` · **Skupina:** [`main.@group:3`](#symbol-91a2bfd81e70970d) · **Původní název:** `nadpisy a dlaždice jsou anglicky, ⛔ ne česky`

**Příprava:** [`main.@group:3.pumpPage`](#symbol-f029f001164ef583) s jazykem `en`.

**Požadovaný assert contract:** Anglické `myDataTitle`, `myDataExportZipTitle` a `myDataDeleteTileTitle` jsou vidět jednou, české `myDataTitle` a `myDataDeleteTileTitle` vidět nejsou a trasa zůstane `/my-data`.

**Meze:** Ostatní texty obrazovky se nekontrolují. Vazba: případ ověřuje jen texty a prvky obrazovky; nejde o výpočet.

<a id="symbol-c548ebb5a4dd2a01"></a>
#### 4.6 Anglické varování před smazáním účtu a tlačítko smazání aktivní až po slovu a heslu

**ID:** `SYMBOL-c548ebb5a4dd2a01` · **Volání `testWidgets`:** ř. 241 · **Callback:** `242–283` · **Skupina:** [`main.@group:3`](#symbol-91a2bfd81e70970d) · **Původní název:** `varování před smazáním je anglicky a pojistka drží dál`

**Příprava:** [`main.@group:3.pumpPage`](#symbol-f029f001164ef583) s jazykem `en`; ťuknutí na `my_data_delete_account`, pak na `delete_warning_continue`; do pole `delete_confirm_word_field` se zapíše `kDeleteConfirmWord` a do pole `delete_confirm_password_field` syntetické heslo (neopisuje se).

**Požadovaný assert contract:** Anglický `myDataDeleteWarningTitle` je vidět jednou a `myDataDeleteWarningAlarmsTitle` aspoň v jednom widgetu; po pokračování je dialog `delete_confirm_dialog` a tlačítko `delete_confirm_submit` má `onPressed` `null`; po vyplnění slova a hesla `onPressed` `null` není.

**Meze:** Na tlačítko smazání se neťuká a správnost hesla se neověřuje. Třístupňová pojistka z hlavičky se dokládá jen těmito kroky. Vazba: případ ověřuje jen místní bránu tlačítka smazání (přesně opsané slovo a neprázdné heslo), ne ořez mezer ani malá písmena; místní pravidlo [Kontrolní slovo a heslo](../../technika/odvolani-pred-vymazem.md#calc-mydata-confirm-word) má ve `vypocty-vyznam.json` zatím jen kandidátní záznam čekající na deduplikaci a karta jeho ID neuvádí, proto se CALC vazba neuvádí.

### Vlastní pomocné definice a registrace

<a id="symbol-1cb8db1caf57fb78"></a>
#### `TichyApi`

**ID:** `SYMBOL-1cb8db1caf57fb78` · **Umístění:** `42–58` · **Role:** atrapa nebo třída na oko

Testovací dvojník `DataSubjectApiClient` s vlastním `Dio`; přepisuje export, deaktivaci a smazání účtu bez sítě. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-56e6ef3129a52efe).

<a id="symbol-ff2174b70a953e61"></a>
#### `TichyApi.new`

**ID:** `SYMBOL-ff2174b70a953e61` · **Umístění:** `43` · **Role:** konstruktor třídy · **Vlastník:** [`TichyApi`](#symbol-1cb8db1caf57fb78)

Konstruktor předá rodiči nové `Dio()`.

<a id="symbol-ee9129231f76de7b"></a>
#### `TichyApi.exportAll`

**ID:** `SYMBOL-ee9129231f76de7b` · **Umístění:** `45–50` · **Role:** člen třídy · **Vlastník:** [`TichyApi`](#symbol-1cb8db1caf57fb78)

Vrátí konstantní `DataExportFile` s jedním bajtem a jménem `export.zip`; formát a průběh ignoruje.

<a id="symbol-196581bf3e789300"></a>
#### `TichyApi.deactivateAccount`

**ID:** `SYMBOL-196581bf3e789300` · **Umístění:** `52–53` · **Role:** člen třídy · **Vlastník:** [`TichyApi`](#symbol-1cb8db1caf57fb78)

Asynchronně skončí bez účinku.

<a id="symbol-4ab45c4561f6c3ca"></a>
#### `TichyApi.deleteAccount`

**ID:** `SYMBOL-4ab45c4561f6c3ca` · **Umístění:** `55–57` · **Role:** člen třídy · **Vlastník:** [`TichyApi`](#symbol-1cb8db1caf57fb78)

Vrátí konstantní `AccountDeleteResult` s `totalRows: 1` a `filesDeleted: 0`; heslo nekontroluje.

<a id="symbol-0a83d76edd3c8ccf"></a>
#### `TichyAuth`

**ID:** `SYMBOL-0a83d76edd3c8ccf` · **Umístění:** `60–73` · **Role:** atrapa nebo třída na oko

Testovací dvojník `AuthRepository`: úklid, odhlášení a přihlášení skončí bez účinku, `tryAutoLogin` vrátí `false` a `isAuthenticated` `true`. Podle výskytu jména ve zdroji ho žádný z 6 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-56e6ef3129a52efe).

<a id="symbol-8afc03629ac7c77b"></a>
#### `TichyAuth.purgeLocalAccountData`

**ID:** `SYMBOL-8afc03629ac7c77b` · **Umístění:** `61–62` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Asynchronně skončí bez účinku.

<a id="symbol-f99e78cdf0318bae"></a>
#### `TichyAuth.forceLogout`

**ID:** `SYMBOL-f99e78cdf0318bae` · **Umístění:** `63–64` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Asynchronně skončí bez účinku.

<a id="symbol-a29511ac06bc904e"></a>
#### `TichyAuth.logout`

**ID:** `SYMBOL-a29511ac06bc904e` · **Umístění:** `65–66` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Asynchronně skončí bez účinku.

<a id="symbol-7d16dcb9ea93ec3a"></a>
#### `TichyAuth.login`

**ID:** `SYMBOL-7d16dcb9ea93ec3a` · **Umístění:** `67–68` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Asynchronně skončí bez účinku; e-mail ani heslo nekontroluje.

<a id="symbol-d74fe8818c68c2d7"></a>
#### `TichyAuth.tryAutoLogin`

**ID:** `SYMBOL-d74fe8818c68c2d7` · **Umístění:** `69–70` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Asynchronně vrátí `false`.

<a id="symbol-2091f0f70f62dc25"></a>
#### `TichyAuth.isAuthenticated`

**ID:** `SYMBOL-2091f0f70f62dc25` · **Umístění:** `71–72` · **Role:** člen třídy · **Vlastník:** [`TichyAuth`](#symbol-0a83d76edd3c8ccf)

Getter asynchronně vrátí `true`.

<a id="symbol-561cb97c9cf7a5f2"></a>
#### `main`

**ID:** `SYMBOL-561cb97c9cf7a5f2` · **Umístění:** `75–285` · **Role:** registrační kořen

Registrační kořen; nejdřív zavolá `TestWidgetsFlutterBinding.ensureInitialized()`. Lokální `void main()` registruje `setUp`, `tearDown` a 3 skupiny; volajícím je testovací framework.

<a id="symbol-56e6ef3129a52efe"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-56e6ef3129a52efe` · **Volání:** ř. 78 · **Umístění:** `78–82` · **Role:** registrační kořen

Před každým případem vyprázdní `GetIt` a zaregistruje [`TichyApi`](#symbol-1cb8db1caf57fb78) jako `DataSubjectApiClient` a [`TichyAuth`](#symbol-0a83d76edd3c8ccf) jako `AuthRepository`.

<a id="symbol-e5960c3006270b59"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-e5960c3006270b59` · **Volání:** ř. 84 · **Umístění:** `84` · **Role:** registrační kořen

Po každém případu vyprázdní `GetIt`.

<a id="symbol-b8b308b590e188e3"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b8b308b590e188e3` · **Volání:** ř. 88 · **Umístění:** `88–178` · **Role:** registrační kořen

Skupina `A — trojice jazyků je úplná` registruje 3 případy (č. 4.1, 4.2, 4.3) a definuje lokální funkci [`main.@group:1.texty`](#symbol-19aeb7f0f021cd7c).

<a id="symbol-19aeb7f0f021cd7c"></a>
#### `main.@group:1.texty`

**ID:** `SYMBOL-19aeb7f0f021cd7c` · **Umístění:** `91–139` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-b8b308b590e188e3)

Lokální funkce skupiny: vrátí seznam 47 lokalizovaných textů obrazovky Moje data (nadpisy, dlaždice, průběh exportu, dialog deaktivace, chyby, varování a potvrzení smazání) s pevnými argumenty u textů s parametrem. Doc komentář na ř. 89–90 uvádí „po jednom z každé skupiny“; seznam má z několika skupin víc textů, např. chyby `myDataDeleteErrorWrongPassword`, `myDataDeleteErrorTooManyAttempts`, `myDataDeleteErrorMissingConfirmation` a `myDataDeleteErrorGeneric`. Platí kód (FIND-D3-1962). Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 4.1, 4.2).

<a id="symbol-5844c1de475e86bb"></a>
#### `main.@group:2`

**ID:** `SYMBOL-5844c1de475e86bb` · **Volání:** ř. 180 · **Umístění:** `180–193` · **Role:** registrační kořen

Skupina `B — 🔒 kontrolní slovo se ⛔ NEPŘEKLÁDÁ` registruje 1 případ (č. 4.4).

<a id="symbol-91a2bfd81e70970d"></a>
#### `main.@group:3`

**ID:** `SYMBOL-91a2bfd81e70970d` · **Volání:** ř. 197 · **Umístění:** `197–284` · **Role:** registrační kořen

Skupina `C — obrazovka v angličtině` registruje 2 případy (č. 4.5, 4.6) a definuje lokální funkci [`main.@group:3.pumpPage`](#symbol-f029f001164ef583).

<a id="symbol-f029f001164ef583"></a>
#### `main.@group:3.pumpPage`

**ID:** `SYMBOL-f029f001164ef583` · **Umístění:** `200–224` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-91a2bfd81e70970d)

Lokální funkce skupiny: nastaví `currentRoute` na `/my-data`, sestaví `GoRouter` s trasou `/my-data` (obrazovka `MyDataPage`) a `/login` (prostý text `LOGIN`), při změně trasy zapíše aktuální URI do `currentRoute`, vykreslí `MaterialApp.router` se zadaným jazykem a lokalizacemi aplikace a počká na ustálení. Podle výskytu jména ve zdroji ho používají 2 z 6 případů modulu (č. 4.5, 4.6).

## Modul 5: `nova_verze_oznameni_2026_09_24_test.dart`

**Zdroj:** `mobile/test/nova_verze_oznameni_2026_09_24_test.dart`

Případy skupiny A volají produkční [`AppVersionGate.applyVersionInfo`](../mobile/verze-a-aktualizace.md#symbol-4ad491a456512065) nad mapou odpovědi serveru a čtou hodnoty `updateOffer`, `newerAvailable` a `updateRequired` sdílené instance [`AppVersionGate`](../mobile/verze-a-aktualizace.md#symbol-0deeba0e40267ab4); nabídka je [`AppUpdateOffer`](../mobile/verze-a-aktualizace.md#symbol-c7042657239e37b7) a případ 5.28 čte [`AppUpdateOffer.hasDownloadUrl`](../mobile/verze-a-aktualizace.md#symbol-add13e7aaebaf9cc). Skupina B volá [`NewerVersionNoticeSnooze.shouldShow`](../mobile/aktualizace-obrazovky.md#symbol-5ed6010498729a3b) přímo, skupiny C a D vykreslují proužek [`NewerVersionNotice`](../mobile/aktualizace-obrazovky.md#symbol-5c6efe34229ae86f) a skupina E řádek [`NewerVersionTile`](../mobile/aktualizace-obrazovky.md#symbol-08a99c5addba9f2b) v `MaterialApp` s češtinou. Odkazy ke stažení jsou atrapy v doméně `example.invalid`; nic se nestahuje a prohlížeč se nespouští. Čísla verzí jsou testovací data, ne verze vydané aplikace. Doc komentář na ř. 1–24 uvádí požadavky a rozhodnutí majitele; jde o tvrzení autora testu.

### Dohledatelné test cases

<a id="symbol-246737be8a52fcfb"></a>
#### 5.1 Novější verze s odkazem dá nabídku s odkazem a nic neblokuje

**ID:** `SYMBOL-246737be8a52fcfb` · **Volání `test`:** ř. 60 · **Callback:** `60–77` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `je novější a server poslal odkaz ⇒ nabídka, ⛔ žádná blokace`

**Příprava:** Vlastní verze `1.12.0` s buildem `20` ze `setUp`; odpověď s minimem `1.0.0`, nejnovější verzí `1.14.0`, odkazem na atrapu a prázdnou zprávou.

**Požadovaný assert contract:** `updateOffer` se rovná `AppUpdateOffer` s verzí `1.14.0` a stejným odkazem, `newerAvailable` je `1.14.0` a `updateRequired` je `null`.

**Meze:** Zpráva serveru se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-934bb3e4779f07f2"></a>
#### 5.2 Stejná verze nedá nabídku ani blokaci

**ID:** `SYMBOL-934bb3e4779f07f2` · **Volání `test`:** ř. 79 · **Callback:** `79–86` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `stejná verze ⇒ ticho`

**Příprava:** Odpověď s nejnovější verzí `1.12.0` a odkazem.

**Požadovaný assert contract:** `updateOffer` i `updateRequired` jsou `null`.

**Meze:** `newerAvailable` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-e6a0933b05351653"></a>
#### 5.3 Jiné číslo buildu u stejné verze nabídku nedá

**ID:** `SYMBOL-e6a0933b05351653` · **Volání `test`:** ř. 88 · **Callback:** `88–94` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `build číslo se nepočítá (1.12.0+20 vs 1.12.0+99) ⇒ ticho`

**Příprava:** Vlastní verze `1.12.0` s buildem `20`; server hlásí `1.12.0+99` s odkazem.

**Požadovaný assert contract:** `updateOffer` je `null`.

**Meze:** `updateRequired` ani `newerAvailable` se nekontrolují. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-2f9a14b0be8dbdd4"></a>
#### 5.4 Prázdný odkaz dá nabídku bez odkazu

**ID:** `SYMBOL-2f9a14b0be8dbdd4` · **Volání `test`:** ř. 96 · **Callback:** `96–108` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `chybí odkaz (APP_UPDATE_URL prázdné) ⇒ nabídka BEZ odkazu`

**Příprava:** Odpověď s verzí `1.14.0` a prázdným `update_url`.

**Požadovaný assert contract:** `updateOffer` se rovná nabídce `1.14.0` s `updateUrl` `null`, `hasDownloadUrl` je `false`, `newerAvailable` je `1.14.0` a `updateRequired` je `null`.

**Meze:** Jen prázdný řetězec; jiné neplatné hodnoty zkouší případ 5.6. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-d4272d2389d7206e"></a>
#### 5.5 Chybějící klíč odkazu dá nabídku bez odkazu

**ID:** `SYMBOL-d4272d2389d7206e` · **Volání `test`:** ř. 110 · **Callback:** `110–114` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `odkaz úplně chybí v odpovědi ⇒ nabídka BEZ odkazu`

**Příprava:** Odpověď jen s verzí `1.14.0`.

**Požadovaný assert contract:** `updateOffer` není `null` a jeho `updateUrl` je `null`.

**Meze:** Verze nabídky ani `updateRequired` se nekontrolují. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-67ec9cff9594c0c0"></a>
#### 5.6 Neplatný odkaz dá nabídku bez odkazu

**ID:** `SYMBOL-67ec9cff9594c0c0` · **Volání `test`:** ř. 125 · **Callback:** `125–133` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `⛔ rozbitý odkaz $spatny ⇒ nabídka BEZ odkazu, nespadne`

**Příprava:** Smyčka registruje případ pro každou z 7 neplatných hodnot `update_url` (číslo 42, mezery, text bez schématu, adresa `ftp`, `javascript:`, `file:` a `https://` bez hostitele); odpověď s verzí `1.14.0`.

**Požadovaný assert contract:** `updateOffer` není `null`, `updateUrl` je `null` a `updateRequired` je `null`.

**Meze:** „Nespadne“ z názvu plyne jen z toho, že aserce proběhnou; výjimka se zvlášť nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-030a4eaf465256bb"></a>
#### 5.7 Neznámá vlastní verze nedá nabídku

**ID:** `SYMBOL-030a4eaf465256bb` · **Volání `test`:** ř. 136 · **Callback:** `136–143` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `vlastní verzi neznáme ⇒ ⛔ netvrdit nic`

**Příprava:** Vlastní verze prázdná; server hlásí smyšlenou verzi X.Y.Z s odkazem.

**Požadovaný assert contract:** `updateOffer` je `null`.

**Meze:** `updateRequired` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-29611f5bb31ba743"></a>
#### 5.8 Opakovaná kontrola nabídku zase sundá

**ID:** `SYMBOL-29611f5bb31ba743` · **Volání `test`:** ř. 145 · **Callback:** `145–156` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `opakovaná kontrola nabídku zase sundá, když už není novější`

**Příprava:** Odpověď s verzí `1.14.0`, pak odpověď s `1.12.0`; každá s odkazem.

**Požadovaný assert contract:** Po první odpovědi `updateOffer` není `null`, po druhé je `null`.

**Meze:** Jen nabídka; `newerAvailable` se nekontroluje. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-407fc876400bfc5e"></a>
#### 5.9 Prázdná odpověď serveru nedá nabídku ani blokaci

**ID:** `SYMBOL-407fc876400bfc5e` · **Volání `test`:** ř. 158 · **Callback:** `158–162` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `prázdná odpověď serveru ⇒ ticho, ⛔ žádná blokace`

**Příprava:** Prázdná mapa odpovědi.

**Požadovaný assert contract:** `updateOffer` i `updateRequired` jsou `null`.

**Meze:** Jen prázdná mapa; odpověď s chybou se nezkouší. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-c96336b6defc9ae7"></a>
#### 5.10 Blokace pod minimem zůstala a nad minimem nevznikne

**ID:** `SYMBOL-c96336b6defc9ae7` · **Volání `test`:** ř. 164 · **Callback:** `164–181` · **Skupina:** [`main.@group:1`](#symbol-6d6962ee4ff2b214) · **Původní název:** `⛔ REGRESE: blokující větev se nabídkou nezměnila`

**Příprava:** Odpověď s minimem `2.0.0` a nejnovější `2.0.0` při vlastní `1.12.0`; pak ruční vynulování `updateRequired` a odpověď s minimem `1.0.0` a nejnovější `5.0.0`.

**Požadovaný assert contract:** Po první odpovědi `updateRequired` není `null`; po druhé je `updateRequired` `null` a `updateOffer` není `null`.

**Meze:** Obsah blokace se nekontroluje; „přesně jako dřív“ z komentáře test nedokládá. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-c85c7df418dfa1d2"></a>
#### 5.11 Nikdy nezavřený proužek se ukáže

**ID:** `SYMBOL-c85c7df418dfa1d2` · **Volání `test`:** ř. 190 · **Callback:** `190–200` · **Skupina:** [`main.@group:2`](#symbol-afd112c8172f135d) · **Původní název:** `nikdy nezavřeno ⇒ ukázat`

**Příprava:** `now` je pevný čas skupiny 24. 9. 2026 8:00; nejnovější `1.14.0`, bez zavřené verze a bez času zavření.

**Požadovaný assert contract:** `shouldShow` vrátí `true`.

**Meze:** Jen tento vstup. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-5c19ed98c644d1f6"></a>
#### 5.12 Proužek zavřený před 5 minutami se neukáže

**ID:** `SYMBOL-5c19ed98c644d1f6` · **Volání `test`:** ř. 202 · **Callback:** `202–213` · **Skupina:** [`main.@group:2`](#symbol-afd112c8172f135d) · **Původní název:** `zavřeno před chvílí ⇒ ⛔ neukázat`

**Příprava:** Zavřená verze `1.14.0` 5 minut před `now`.

**Požadovaný assert contract:** `shouldShow` vrátí `false`.

**Meze:** Jen 5 minut. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-44781de1a01a6e0b"></a>
#### 5.13 Po 23 h se zavřená verze ještě neukáže, po 24 h ano

**ID:** `SYMBOL-44781de1a01a6e0b` · **Volání `test`:** ř. 215 · **Callback:** `215–236` · **Skupina:** [`main.@group:2`](#symbol-afd112c8172f135d) · **Původní název:** `zavřeno před 23 h ⇒ ještě ⛔ ne; před 24 h ⇒ ano`

**Příprava:** Zavřená verze `1.14.0` 23 h, pak 24 h před `now`.

**Požadovaný assert contract:** Pro 23 h vrátí `shouldShow` `false`, pro 24 h `true`.

**Meze:** Čas mezi 23 h a 24 h se nezkouší. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-deb5b1bd4a93d2a4"></a>
#### 5.14 Zavření jiné verze novou verzi neskryje

**ID:** `SYMBOL-deb5b1bd4a93d2a4` · **Volání `test`:** ř. 238 · **Callback:** `238–249` · **Skupina:** [`main.@group:2`](#symbol-afd112c8172f135d) · **Původní název:** `zavřeno u JINÉ verze ⇒ nová verze se ukáže hned`

**Příprava:** Nejnovější `1.15.0`, zavřená `1.14.0` 1 minutu před `now`.

**Požadovaný assert contract:** `shouldShow` vrátí `true`.

**Meze:** Jen novější verze; starší nabízená verze se nezkouší. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-bcbc907fa0f45db8"></a>
#### 5.15 Čas zavření v budoucnosti proužek skryje

**ID:** `SYMBOL-bcbc907fa0f45db8` · **Volání `test`:** ř. 251 · **Callback:** `251–261` · **Skupina:** [`main.@group:2`](#symbol-afd112c8172f135d) · **Původní název:** `razítko z budoucnosti (hodiny skočily) ⇒ radši mlčet`

**Příprava:** Zavřená verze `1.14.0` s časem zavření 3 dny po `now`.

**Požadovaný assert contract:** `shouldShow` vrátí `false`.

**Meze:** Že jde o skok hodin, je jen v názvu. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-5cbc8b8e4d6f7af5"></a>
#### 5.16 Bez nabídky je vidět jen obsah aplikace

**ID:** `SYMBOL-5cbc8b8e4d6f7af5` · **Volání `testWidgets`:** ř. 292 · **Callback:** `292–299` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `bez nabídky = jen obsah, nic navíc`

**Příprava:** Nabídka `null`; [`main.@group:3.wrap`](#symbol-64a7ce8519781b48) bez parametrů.

**Požadovaný assert contract:** Text `OBSAH APPKY` je vidět jednou a proužek `newer_version_notice` není.

**Meze:** Jen první snímky po vykreslení. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-a680cae3cfc955e3"></a>
#### 5.17 Novější verze ukáže proužek s verzí a tlačítkem Stáhnout a obsah zůstane vidět

**ID:** `SYMBOL-a680cae3cfc955e3` · **Volání `testWidgets`:** ř. 301 · **Callback:** `302–317` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `je novější ⇒ proužek s verzí a Stáhnout; obsah je pořád vidět`

**Příprava:** Nabídka skupiny `1.14.0` s odkazem; [`main.@group:3.wrap`](#symbol-64a7ce8519781b48).

**Požadovaný assert contract:** Proužek, text `Je k dispozici verze 1.14.0` a text `Stáhnout` jsou vidět jednou, obsah jednou; `Dialog`, `AlertDialog` ani `MaterialBanner` nejsou a `updateRequired` je `null`.

**Meze:** Interaktivita obsahu z komentáře se neověřuje, jen jeho viditelnost. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-6797cb0672b61ed3"></a>
#### 5.18 Nabídka po startu proužek dodatečně ukáže

**ID:** `SYMBOL-6797cb0672b61ed3` · **Volání `testWidgets`:** ř. 319 · **Callback:** `320–331` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `nabídka přijde až po startu (dotaz na server) ⇒ proužek se objeví`

**Příprava:** Nejdřív nabídka `null` a [`main.@group:3.wrap`](#symbol-64a7ce8519781b48); pak se nastaví nabídka skupiny.

**Požadovaný assert contract:** Bez nabídky proužek není; po nastavení nabídky a překreslení je proužek jednou a obsah jednou.

**Meze:** Dotaz na server se nespouští; odpověď nahrazuje ruční nastavení hodnoty. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-a232785356a95711"></a>
#### 5.19 Zavření proužek skryje, uloží verzi a čas a za 1 h ho neukáže; za 25 h ano

**ID:** `SYMBOL-a232785356a95711` · **Volání `testWidgets`:** ř. 333 · **Callback:** `334–375` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `zavření ⇒ zmizí, zapamatuje se, a hned se ⛔ nevrátí`

**Příprava:** Pevný čas `now` 24. 9. 2026 8:00 a [`main.@group:3.wrap`](#symbol-64a7ce8519781b48); ťuknutí na `newer_version_notice_dismiss`; pak nové vykreslení s časem o 1 h a o 25 h později.

**Požadovaný assert contract:** Po zavření proužek není a obsah je; `SharedPreferences` mají pod `keyDismissedVersion` `1.14.0` a pod `keyDismissedAtMs` čas zavření v milisekundách; s časem o 1 h později proužek není a obsah je, o 25 h později je proužek jednou.

**Meze:** Mezi 1 h a 25 h se nezkouší, kde přesně odstup končí. Vazba: odstup po zavření nemá vlastní CALC kartu; případ ověřuje rozhodnutí o zobrazení proužku.

<a id="symbol-716c31dd8cb51d55"></a>
#### 5.20 Stáhnout otevře odkaz ze serveru a proužek schová

**ID:** `SYMBOL-716c31dd8cb51d55` · **Volání `testWidgets`:** ř. 377 · **Callback:** `378–395` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `Stáhnout ⇒ otevře odkaz ze serveru a proužek schová`

**Příprava:** [`main.@group:3.wrap`](#symbol-64a7ce8519781b48) s `openUrl`, který otevřené adresy přidá do seznamu; ťuknutí na `newer_version_notice_download`.

**Požadovaný assert contract:** Odkaz nabídky není `null`, seznam obsahuje přesně `Uri.parse` tohoto odkazu, proužek není a obsah je.

**Meze:** Skutečný prohlížeč se nespouští. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-16f404ebc5875d53"></a>
#### 5.21 Selhání otevření odkazu aplikaci neshodí

**ID:** `SYMBOL-16f404ebc5875d53` · **Volání `testWidgets`:** ř. 397 · **Callback:** `397–410` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `otevření odkazu selže ⇒ appka jede dál`

**Příprava:** [`main.@group:3.wrap`](#symbol-64a7ce8519781b48) s `openUrl`, který vyhodí `StateError`; ťuknutí na `newer_version_notice_download`.

**Požadovaný assert contract:** Obsah je vidět jednou a `takeException` je `null`.

**Meze:** Stav proužku po chybě se nekontroluje. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-32ce5d01414d7256"></a>
#### 5.22 Rozbité úložiště: proužek se neukáže a obsah zůstane

**ID:** `SYMBOL-32ce5d01414d7256` · **Volání `testWidgets`:** ř. 412 · **Callback:** `413–424` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `⭐ fail-open: rozbité úložiště ⇒ ticho, obsah beze změny`

**Příprava:** [`main.@group:3.wrap`](#symbol-64a7ce8519781b48) s `prefs`, které vyhodí `StateError`; nabídka skupiny.

**Požadovaný assert contract:** Proužek není, obsah je vidět jednou a `takeException` je `null`.

**Meze:** Jen výjimka při získání úložiště. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-ea4b50d8426334fb"></a>
#### 5.23 Když nabídka zmizí, zmizí i proužek

**ID:** `SYMBOL-ea4b50d8426334fb` · **Volání `testWidgets`:** ř. 426 · **Callback:** `427–438` · **Skupina:** [`main.@group:3`](#symbol-9eb633a280f1c584) · **Původní název:** `nabídka zmizí (server už novější nehlásí) ⇒ proužek zmizí`

**Příprava:** Nabídka skupiny a [`main.@group:3.wrap`](#symbol-64a7ce8519781b48); pak nabídka `null`.

**Požadovaný assert contract:** Nejdřív je proužek jednou; po vynulování nabídky a překreslení proužek není a obsah je.

**Meze:** Dotaz na server se nespouští. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-92a79cb41a576eb9"></a>
#### 5.24 Bez odkazu ukáže proužek s verzí a textem o správci serveru, bez tlačítka Stáhnout

**ID:** `SYMBOL-92a79cb41a576eb9` · **Volání `testWidgets`:** ř. 465 · **Callback:** `466–488` · **Skupina:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5) · **Původní název:** `bez odkazu ⇒ proužek s verzí + přesný text, ⛔ žádné Stáhnout`

**Příprava:** Nabídka `1.14.0` bez odkazu; [`main.@group:4.wrap`](#symbol-34305486ccb84f14) s `openUrl`, který adresy přidá do seznamu.

**Požadovaný assert contract:** Proužek a text `Je k dispozici verze 1.14.0` jsou vidět jednou; prvek `newer_version_notice_ask_author` a text `Odkaz k vyžádání u správce serveru` jednou; tlačítko `newer_version_notice_download`, text `Stáhnout` ani ikona `Icons.download` nejsou; seznam otevřených adres je prázdný; obsah jednou, `Dialog` ani `MaterialBanner` nejsou a `updateRequired` je `null`.

**Meze:** Hlavička modulu (bod D) i komentář nad skupinou uvádějí text „Odkaz k vyžádání u autora“ jako přesnou formulaci; případ vyžaduje „u správce serveru“ (značka VV-B7 na ř. 477). Platí kód (FIND-D3-1963). Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-2650a2f05bf420ca"></a>
#### 5.25 Proužek bez odkazu jde zavřít a verze se uloží

**ID:** `SYMBOL-2650a2f05bf420ca` · **Volání `testWidgets`:** ř. 490 · **Callback:** `490–507` · **Skupina:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5) · **Původní název:** `bez odkazu jde proužek zavřít a zapamatuje se`

**Příprava:** Nabídka bez odkazu; [`main.@group:4.wrap`](#symbol-34305486ccb84f14); ťuknutí na `newer_version_notice_dismiss`.

**Požadovaný assert contract:** Před zavřením je proužek jednou; po zavření není, obsah je a `SharedPreferences` mají pod `keyDismissedVersion` `1.14.0`.

**Meze:** Čas zavření se tu nekontroluje. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-2bdbce0d9897f2a9"></a>
#### 5.26 S odkazem je tlačítko Stáhnout a text o vyžádání chybí

**ID:** `SYMBOL-2bdbce0d9897f2a9` · **Volání `testWidgets`:** ř. 509 · **Callback:** `510–521` · **Skupina:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5) · **Původní název:** `⛔ REGRESE: s odkazem je tlačítko Stáhnout a ⛔ žádný text`

**Příprava:** Nabídka `1.14.0` s odkazem; [`main.@group:4.wrap`](#symbol-34305486ccb84f14).

**Požadovaný assert contract:** Proužek, tlačítko `newer_version_notice_download` a text `Stáhnout` jsou vidět jednou; prvek `newer_version_notice_ask_author` a text `Odkaz k vyžádání u správce serveru` nejsou.

**Meze:** Na tlačítko se neťuká. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-b64bbc7d183dee55"></a>
#### 5.27 Doplněný odkaz změní text na tlačítko

**ID:** `SYMBOL-b64bbc7d183dee55` · **Volání `testWidgets`:** ř. 523 · **Callback:** `524–538` · **Skupina:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5) · **Původní název:** `majitel doplní odkaz na serveru ⇒ text se změní na tlačítko`

**Příprava:** Nejdřív nabídka bez odkazu a [`main.@group:4.wrap`](#symbol-34305486ccb84f14); pak nabídka s odkazem.

**Požadovaný assert contract:** Bez odkazu je text o vyžádání jednou a tlačítko není; po změně nabídky a překreslení je tlačítko jednou, text není a obsah je.

**Meze:** Dotaz na server se nespouští. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-ce13eb6645265975"></a>
#### 5.28 `hasDownloadUrl` rozliší nabídku s odkazem a bez odkazu

**ID:** `SYMBOL-ce13eb6645265975` · **Volání `test`:** ř. 540 · **Callback:** `540–544` · **Skupina:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5) · **Původní název:** `AppUpdateOffer.hasDownloadUrl`

**Příprava:** Konstantní nabídky skupiny bez odkazu a s odkazem.

**Požadovaný assert contract:** `hasDownloadUrl` je `false` bez odkazu a `true` s odkazem a nabídky se nerovnají.

**Meze:** Prázdný řetězec jako odkaz se tu nezkouší. Vazba: porovnání verzí nemá vlastní CALC kartu; případ ověřuje nabídku, ticho nebo blokaci brány.

<a id="symbol-4efd96f0f6f8c09f"></a>
#### 5.29 Řádek v Nastavení s odkazem nabídne tlačítko ke stažení

**ID:** `SYMBOL-4efd96f0f6f8c09f` · **Volání `testWidgets`:** ř. 555 · **Callback:** `555–569` · **Skupina:** [`main.@group:5`](#symbol-482adb3d31cd8ebe) · **Původní název:** `s odkazem ze serveru nabídne Stáhnout`

**Příprava:** `newerAvailable` je `1.14.0` a nabídka s odkazem; [`main.@group:5.wrap`](#symbol-16e5fb7c0c0b1440).

**Požadovaný assert contract:** `settings_newer_version_tile` i `settings_newer_version_download` jsou vidět jednou.

**Meze:** Na tlačítko se neťuká. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-d13d06a9e585d93d"></a>
#### 5.30 Bez nabídky má řádek jen text, bez tlačítka

**ID:** `SYMBOL-d13d06a9e585d93d` · **Volání `testWidgets`:** ř. 571 · **Callback:** `572–583` · **Skupina:** [`main.@group:5`](#symbol-482adb3d31cd8ebe) · **Původní název:** `bez odkazu je řádek přesně jako dřív (bez tlačítka)`

**Příprava:** `newerAvailable` je `1.14.0` a nabídka `null`; [`main.@group:5.wrap`](#symbol-16e5fb7c0c0b1440).

**Požadovaný assert contract:** `settings_newer_version_tile` je vidět jednou a `settings_newer_version_download` není.

**Meze:** „Přesně jako dřív“ z názvu se neověřuje; jen přítomnost řádku a nepřítomnost tlačítka. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

<a id="symbol-5f4a135e79334df8"></a>
#### 5.31 Nabídka bez odkazu: řádek bez tlačítka a bez ikony stažení

**ID:** `SYMBOL-5f4a135e79334df8` · **Volání `testWidgets`:** ř. 585 · **Callback:** `586–599` · **Skupina:** [`main.@group:5`](#symbol-482adb3d31cd8ebe) · **Původní název:** `nabídka BEZ odkazu (APP_UPDATE_URL prázdné) ⇒ ⛔ bez tlačítka`

**Příprava:** `newerAvailable` je `1.14.0` a nabídka bez odkazu; [`main.@group:5.wrap`](#symbol-16e5fb7c0c0b1440).

**Požadovaný assert contract:** `settings_newer_version_tile` je vidět jednou; `settings_newer_version_download` ani ikona `Icons.download` nejsou.

**Meze:** Text řádku se nekontroluje. Vazba: proužek a řádek nové verze nemají vlastní CALC kartu; případ ověřuje zobrazení a chování widgetu.

### Vlastní pomocné definice a registrace

<a id="symbol-25ff8ee8da1fb528"></a>
#### `main`

**ID:** `SYMBOL-25ff8ee8da1fb528` · **Umístění:** `36–601` · **Role:** registrační kořen

Registrační kořen; před registrací uloží sdílenou instanci `AppVersionGate.instance` do proměnné `gate`. Lokální `void main()` registruje `setUp`, `tearDown` a 5 skupin; volajícím je testovací framework.

<a id="symbol-32156224674f4bec"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-32156224674f4bec` · **Volání:** ř. 39 · **Umístění:** `39–46` · **Role:** registrační kořen

Před každým případem nastaví vlastní verzi `1.12.0` a build `20`, vynuluje `newerAvailable`, `updateOffer` a `updateRequired` a nastaví prázdné `SharedPreferences`.

<a id="symbol-7966af7a7f8bf9bf"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-7966af7a7f8bf9bf` · **Volání:** ř. 48 · **Umístění:** `48–54` · **Role:** registrační kořen

Po každém případu vrátí vlastní verzi a build na prázdný text a vynuluje `newerAvailable`, `updateOffer` a `updateRequired`.

<a id="symbol-6d6962ee4ff2b214"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6d6962ee4ff2b214` · **Volání:** ř. 59 · **Umístění:** `59–182` · **Role:** registrační kořen

Skupina `AppVersionGate.updateOffer` registruje 10 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10).

<a id="symbol-afd112c8172f135d"></a>
#### `main.@group:2`

**ID:** `SYMBOL-afd112c8172f135d` · **Volání:** ř. 187 · **Umístění:** `187–262` · **Role:** registrační kořen

Skupina `NewerVersionNoticeSnooze.shouldShow` registruje 5 případů (č. 5.11, 5.12, 5.13, 5.14, 5.15). Před registrací uloží pevný čas `ted` 24. 9. 2026 8:00.

<a id="symbol-9eb633a280f1c584"></a>
#### `main.@group:3`

**ID:** `SYMBOL-9eb633a280f1c584` · **Volání:** ř. 267 · **Umístění:** `267–439` · **Role:** registrační kořen

Skupina `NewerVersionNotice (proužek při spuštění)` registruje 8 případů (č. 5.16, 5.17, 5.18, 5.19, 5.20, 5.21, 5.22, 5.23) a definuje lokální funkci [`main.@group:3.wrap`](#symbol-64a7ce8519781b48). Před registrací připraví nabídku `nabidka` (`1.14.0` s odkazem na atrapu) a vyhledávače obsahu a proužku.

<a id="symbol-64a7ce8519781b48"></a>
#### `main.@group:3.wrap`

**ID:** `SYMBOL-64a7ce8519781b48` · **Umístění:** `275–290` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-9eb633a280f1c584)

Lokální funkce skupiny: `MaterialApp` s češtinou a lokalizacemi aplikace, v něm `NewerVersionNotice` s volitelnými `now`, `prefs` a `openUrl` a s obsahem `Scaffold` s textem `OBSAH APPKY`. Podle výskytu jména ve zdroji ho používá 8 z 31 případů modulu (č. 5.16, 5.17, 5.18, 5.19, 5.20, 5.21, 5.22, 5.23).

<a id="symbol-6f87d88ab1bbc8c5"></a>
#### `main.@group:4`

**ID:** `SYMBOL-6f87d88ab1bbc8c5` · **Volání:** ř. 444 · **Umístění:** `444–545` · **Role:** registrační kořen

Skupina `NewerVersionNotice bez odkazu (APP_UPDATE_URL prázdné)` registruje 5 případů (č. 5.24, 5.25, 5.26, 5.27, 5.28) a definuje lokální funkci [`main.@group:4.wrap`](#symbol-34305486ccb84f14). Před registrací připraví nabídky `bezOdkazu` a `sOdkazem` (`1.14.0`) a vyhledávače obsahu, proužku, tlačítka a textu o vyžádání.

<a id="symbol-34305486ccb84f14"></a>
#### `main.@group:4.wrap`

**ID:** `SYMBOL-34305486ccb84f14` · **Umístění:** `455–463` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-6f87d88ab1bbc8c5)

Lokální funkce skupiny: `MaterialApp` s češtinou a lokalizacemi aplikace, v něm `NewerVersionNotice` jen s volitelným `openUrl` a s obsahem `Scaffold` s textem `OBSAH APPKY`. Podle výskytu jména ve zdroji ho používají 4 z 31 případů modulu (č. 5.24, 5.25, 5.26, 5.27).

<a id="symbol-482adb3d31cd8ebe"></a>
#### `main.@group:5`

**ID:** `SYMBOL-482adb3d31cd8ebe` · **Volání:** ř. 547 · **Umístění:** `547–600` · **Role:** registrační kořen

Skupina `řádek v Nastavení` registruje 3 případy (č. 5.29, 5.30, 5.31) a definuje lokální funkci [`main.@group:5.wrap`](#symbol-16e5fb7c0c0b1440).

<a id="symbol-16e5fb7c0c0b1440"></a>
#### `main.@group:5.wrap`

**ID:** `SYMBOL-16e5fb7c0c0b1440` · **Umístění:** `548–553` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-482adb3d31cd8ebe)

Lokální funkce skupiny: konstantní `MaterialApp` s češtinou a lokalizacemi aplikace a `Scaffold` s `NewerVersionTile`. Podle výskytu jména ve zdroji ho používají 3 z 31 případů modulu (č. 5.29, 5.30, 5.31).

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-68387cf248124ade"></a>`SYMBOL-68387cf248124ade` · 56 | `stubUserSettingsDefaults.@when:1`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isWizardCompleted` bez argumentů. |
| <a id="symbol-d1a917bb9eaa4094"></a>`SYMBOL-d1a917bb9eaa4094` · 56 | `stubUserSettingsDefaults.@thenAnswer:1`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isWizardCompleted` asynchronně vrátí `false`. |
| <a id="symbol-cd5d3de632955674"></a>`SYMBOL-cd5d3de632955674` · 57 | `stubUserSettingsDefaults.@when:2`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setWizardCompleted` s libovolným argumentem `any()`. |
| <a id="symbol-5f3fd55ea7e0338f"></a>`SYMBOL-5f3fd55ea7e0338f` · 57 | `stubUserSettingsDefaults.@thenAnswer:2`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setWizardCompleted` asynchronně skončí bez hodnoty. |
| <a id="symbol-1cee3a93d1a68b19"></a>`SYMBOL-1cee3a93d1a68b19` · 59 | `stubUserSettingsDefaults.@when:3`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getWizardProgressStepId` bez argumentů. |
| <a id="symbol-49eae98e08326eaa"></a>`SYMBOL-49eae98e08326eaa` · 59 | `stubUserSettingsDefaults.@thenAnswer:3`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getWizardProgressStepId` asynchronně vrátí `null`. |
| <a id="symbol-ac0d5e59812c56b6"></a>`SYMBOL-ac0d5e59812c56b6` · 60 | `stubUserSettingsDefaults.@when:4`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setWizardProgressStepId` s libovolným argumentem `any()`. |
| <a id="symbol-183aefc19e4a85d7"></a>`SYMBOL-183aefc19e4a85d7` · 60 | `stubUserSettingsDefaults.@thenAnswer:4`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setWizardProgressStepId` asynchronně skončí bez hodnoty. |
| <a id="symbol-3c2f80af8cd05d2e"></a>`SYMBOL-3c2f80af8cd05d2e` · 61 | `stubUserSettingsDefaults.@when:5`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.resetWizard` bez argumentů. |
| <a id="symbol-c77d6604140e4c31"></a>`SYMBOL-c77d6604140e4c31` · 61 | `stubUserSettingsDefaults.@thenAnswer:5`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `resetWizard` asynchronně skončí bez hodnoty. |
| <a id="symbol-0124e3bb9948ac58"></a>`SYMBOL-0124e3bb9948ac58` · 64 | `stubUserSettingsDefaults.@when:6`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLanguage` bez argumentů. |
| <a id="symbol-8ef65dc32aab5280"></a>`SYMBOL-8ef65dc32aab5280` · 65 | `stubUserSettingsDefaults.@thenAnswer:6`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLanguage` asynchronně vrátí produkční konstantu `UserSettingsService.defaultLanguage`. |
| <a id="symbol-6ac3104baad40c93"></a>`SYMBOL-6ac3104baad40c93` · 66 | `stubUserSettingsDefaults.@when:7`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLanguage` s libovolným argumentem `any()`. |
| <a id="symbol-2b127dd6a5b476b9"></a>`SYMBOL-2b127dd6a5b476b9` · 66 | `stubUserSettingsDefaults.@thenAnswer:7`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLanguage` asynchronně skončí bez hodnoty. |
| <a id="symbol-eceeb4953cb3346a"></a>`SYMBOL-eceeb4953cb3346a` · 67 | `stubUserSettingsDefaults.@when:8`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getGlucoseUnit` bez argumentů. |
| <a id="symbol-e8c026ad192ad67b"></a>`SYMBOL-e8c026ad192ad67b` · 68 | `stubUserSettingsDefaults.@thenAnswer:8`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getGlucoseUnit` asynchronně vrátí produkční konstantu `UserSettingsService.defaultGlucoseUnit`. |
| <a id="symbol-bc92a01302db6f3d"></a>`SYMBOL-bc92a01302db6f3d` · 69 | `stubUserSettingsDefaults.@when:9`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setGlucoseUnit` s libovolným argumentem `any()`. |
| <a id="symbol-f778ff5d3e669020"></a>`SYMBOL-f778ff5d3e669020` · 69 | `stubUserSettingsDefaults.@thenAnswer:9`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setGlucoseUnit` asynchronně skončí bez hodnoty. |
| <a id="symbol-462ecbda9b4ad7f3"></a>`SYMBOL-462ecbda9b4ad7f3` · 70 | `stubUserSettingsDefaults.@when:10`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getGlucoseTargetLow` bez argumentů. |
| <a id="symbol-fd77bd2ef17b0831"></a>`SYMBOL-fd77bd2ef17b0831` · 71 | `stubUserSettingsDefaults.@thenAnswer:10`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getGlucoseTargetLow` asynchronně vrátí produkční konstantu `UserSettingsService.defaultGlucoseTargetLow`. |
| <a id="symbol-0764968a7e8ac207"></a>`SYMBOL-0764968a7e8ac207` · 72 | `stubUserSettingsDefaults.@when:11`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setGlucoseTargetLow` s libovolným argumentem `any()`. |
| <a id="symbol-31b3423a40b54e8c"></a>`SYMBOL-31b3423a40b54e8c` · 72 | `stubUserSettingsDefaults.@thenAnswer:11`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setGlucoseTargetLow` asynchronně skončí bez hodnoty. |
| <a id="symbol-52d6107d1d6c2717"></a>`SYMBOL-52d6107d1d6c2717` · 73 | `stubUserSettingsDefaults.@when:12`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getGlucoseTargetHigh` bez argumentů. |
| <a id="symbol-d3e616cd250bfb52"></a>`SYMBOL-d3e616cd250bfb52` · 74 | `stubUserSettingsDefaults.@thenAnswer:12`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getGlucoseTargetHigh` asynchronně vrátí produkční konstantu `UserSettingsService.defaultGlucoseTargetHigh`. |
| <a id="symbol-b1a5fd40c68ac811"></a>`SYMBOL-b1a5fd40c68ac811` · 75 | `stubUserSettingsDefaults.@when:13`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setGlucoseTargetHigh` s libovolným argumentem `any()`. |
| <a id="symbol-167bfe094c600bc5"></a>`SYMBOL-167bfe094c600bc5` · 75 | `stubUserSettingsDefaults.@thenAnswer:13`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setGlucoseTargetHigh` asynchronně skončí bez hodnoty. |
| <a id="symbol-d654b81ddd67ff1c"></a>`SYMBOL-d654b81ddd67ff1c` · 76 | `stubUserSettingsDefaults.@when:14`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenType` bez argumentů. |
| <a id="symbol-400d6e1a9cee16e3"></a>`SYMBOL-400d6e1a9cee16e3` · 77 | `stubUserSettingsDefaults.@thenAnswer:14`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenType` asynchronně vrátí produkční konstantu `UserSettingsService.defaultPenType`. |
| <a id="symbol-8f633227c9231498"></a>`SYMBOL-8f633227c9231498` · 78 | `stubUserSettingsDefaults.@when:15`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenType` s libovolným argumentem `any()`. |
| <a id="symbol-7f638d8f237645b7"></a>`SYMBOL-7f638d8f237645b7` · 78 | `stubUserSettingsDefaults.@thenAnswer:15`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenType` asynchronně skončí bez hodnoty. |
| <a id="symbol-9beb165100b5a546"></a>`SYMBOL-9beb165100b5a546` · 79 | `stubUserSettingsDefaults.@when:16`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getSensorType` bez argumentů. |
| <a id="symbol-1c143700cc157a98"></a>`SYMBOL-1c143700cc157a98` · 80 | `stubUserSettingsDefaults.@thenAnswer:16`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getSensorType` asynchronně vrátí produkční konstantu `UserSettingsService.defaultSensorType`. |
| <a id="symbol-b9bcb0044ad8ad65"></a>`SYMBOL-b9bcb0044ad8ad65` · 81 | `stubUserSettingsDefaults.@when:17`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setSensorType` s libovolným argumentem `any()`. |
| <a id="symbol-c19dfa4cf09592ac"></a>`SYMBOL-c19dfa4cf09592ac` · 81 | `stubUserSettingsDefaults.@thenAnswer:17`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setSensorType` asynchronně skončí bez hodnoty. |
| <a id="symbol-12cc8c8396029a79"></a>`SYMBOL-12cc8c8396029a79` · 85 | `stubUserSettingsDefaults.@when:18`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getSensorTypeRaw` bez argumentů. |
| <a id="symbol-6f96f74fa78095d8"></a>`SYMBOL-6f96f74fa78095d8` · 85 | `stubUserSettingsDefaults.@thenAnswer:18`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getSensorTypeRaw` asynchronně vrátí `null`. |
| <a id="symbol-ae07d3fa879d5035"></a>`SYMBOL-ae07d3fa879d5035` · 86 | `stubUserSettingsDefaults.@when:19`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenTypeRaw` bez argumentů. |
| <a id="symbol-1305b4bf0bfcdfd7"></a>`SYMBOL-1305b4bf0bfcdfd7` · 86 | `stubUserSettingsDefaults.@thenAnswer:19`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenTypeRaw` asynchronně vrátí `null`. |
| <a id="symbol-a622f9e1e618bed2"></a>`SYMBOL-a622f9e1e618bed2` · 87 | `stubUserSettingsDefaults.@when:20`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getGlucoseUnitRaw` bez argumentů. |
| <a id="symbol-e3a8029ce0284828"></a>`SYMBOL-e3a8029ce0284828` · 87 | `stubUserSettingsDefaults.@thenAnswer:20`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getGlucoseUnitRaw` asynchronně vrátí `null`. |
| <a id="symbol-4afae7ea2993b8c3"></a>`SYMBOL-4afae7ea2993b8c3` · 88 | `stubUserSettingsDefaults.@when:21`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getThemeMode` bez argumentů. |
| <a id="symbol-0e38324f43a17243"></a>`SYMBOL-0e38324f43a17243` · 89 | `stubUserSettingsDefaults.@thenAnswer:21`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getThemeMode` asynchronně vrátí produkční konstantu `UserSettingsService.defaultThemeMode`. |
| <a id="symbol-e1e7cd9b4c566e44"></a>`SYMBOL-e1e7cd9b4c566e44` · 90 | `stubUserSettingsDefaults.@when:22`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setThemeMode` s libovolným argumentem `any()`. |
| <a id="symbol-8f9e84455e4d96e6"></a>`SYMBOL-8f9e84455e4d96e6` · 90 | `stubUserSettingsDefaults.@thenAnswer:22`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setThemeMode` asynchronně skončí bez hodnoty. |
| <a id="symbol-5b8e6605477cab9e"></a>`SYMBOL-5b8e6605477cab9e` · 93 | `stubUserSettingsDefaults.@when:23`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getNextAppointmentAt` bez argumentů. |
| <a id="symbol-a09c4d3f8764bc43"></a>`SYMBOL-a09c4d3f8764bc43` · 93 | `stubUserSettingsDefaults.@thenAnswer:23`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getNextAppointmentAt` asynchronně vrátí `null`. |
| <a id="symbol-f2d3dca2abe7330b"></a>`SYMBOL-f2d3dca2abe7330b` · 94 | `stubUserSettingsDefaults.@when:24`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setNextAppointmentAt` s libovolným argumentem `any()`. |
| <a id="symbol-cb5f45be2e60dff7"></a>`SYMBOL-cb5f45be2e60dff7` · 94 | `stubUserSettingsDefaults.@thenAnswer:24`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setNextAppointmentAt` asynchronně skončí bez hodnoty. |
| <a id="symbol-158f8a4be8414b31"></a>`SYMBOL-158f8a4be8414b31` · 97 | `stubUserSettingsDefaults.@when:25`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isCrashReportingEnabled` bez argumentů. |
| <a id="symbol-52bb1ae32935bb60"></a>`SYMBOL-52bb1ae32935bb60` · 97 | `stubUserSettingsDefaults.@thenAnswer:25`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isCrashReportingEnabled` asynchronně vrátí `false`. |
| <a id="symbol-95fd2179a5a07352"></a>`SYMBOL-95fd2179a5a07352` · 98 | `stubUserSettingsDefaults.@when:26`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setCrashReportingEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-190917acdc8aaf34"></a>`SYMBOL-190917acdc8aaf34` · 98 | `stubUserSettingsDefaults.@thenAnswer:26`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setCrashReportingEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-85237a4cdf2777a0"></a>`SYMBOL-85237a4cdf2777a0` · 99 | `stubUserSettingsDefaults.@when:27`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isBiometricAuthEnabled` bez argumentů. |
| <a id="symbol-d41adc4ade2f6bbe"></a>`SYMBOL-d41adc4ade2f6bbe` · 99 | `stubUserSettingsDefaults.@thenAnswer:27`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isBiometricAuthEnabled` asynchronně vrátí `false`. |
| <a id="symbol-04cbc1ba43c014a3"></a>`SYMBOL-04cbc1ba43c014a3` · 100 | `stubUserSettingsDefaults.@when:28`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setBiometricAuthEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-787e0285e4b48f3b"></a>`SYMBOL-787e0285e4b48f3b` · 100 | `stubUserSettingsDefaults.@thenAnswer:28`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setBiometricAuthEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-887986e5e742022e"></a>`SYMBOL-887986e5e742022e` · 102–105 | `stubUserSettingsDefaults.@when:29`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.saveBiometricCredentials` s pojmenovanými argumenty `email` a `password` přes `any(named: …)`. |
| <a id="symbol-421148b875c56720"></a>`SYMBOL-421148b875c56720` · 106 | `stubUserSettingsDefaults.@thenAnswer:29`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `saveBiometricCredentials` asynchronně skončí bez hodnoty. |
| <a id="symbol-371219daf066ac7a"></a>`SYMBOL-371219daf066ac7a` · 107 | `stubUserSettingsDefaults.@when:30`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getBiometricCredentials` bez argumentů. |
| <a id="symbol-eee52b61e350c115"></a>`SYMBOL-eee52b61e350c115` · 107 | `stubUserSettingsDefaults.@thenAnswer:30`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getBiometricCredentials` asynchronně vrátí `null`. |
| <a id="symbol-461db68651843b8e"></a>`SYMBOL-461db68651843b8e` · 108 | `stubUserSettingsDefaults.@when:31`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.clearBiometricCredentials` bez argumentů. |
| <a id="symbol-213a85e3273fcfdc"></a>`SYMBOL-213a85e3273fcfdc` · 108 | `stubUserSettingsDefaults.@thenAnswer:31`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `clearBiometricCredentials` asynchronně skončí bez hodnoty. |
| <a id="symbol-76c13c7e6a52efa8"></a>`SYMBOL-76c13c7e6a52efa8` · 111 | `stubUserSettingsDefaults.@when:32`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isPostMealCheckEnabled` bez argumentů. |
| <a id="symbol-b830909f1f909956"></a>`SYMBOL-b830909f1f909956` · 111 | `stubUserSettingsDefaults.@thenAnswer:32`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isPostMealCheckEnabled` asynchronně vrátí `true`. |
| <a id="symbol-fba93d494782f6fd"></a>`SYMBOL-fba93d494782f6fd` · 112 | `stubUserSettingsDefaults.@when:33`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPostMealCheckEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-0c1f74f0c5426cec"></a>`SYMBOL-0c1f74f0c5426cec` · 112 | `stubUserSettingsDefaults.@thenAnswer:33`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPostMealCheckEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-f99f30a8c7839a49"></a>`SYMBOL-f99f30a8c7839a49` · 114 | `stubUserSettingsDefaults.@when:34`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isUpozorneniKorekceEnabled` bez argumentů. |
| <a id="symbol-2ebaf35d9762ab07"></a>`SYMBOL-2ebaf35d9762ab07` · 114 | `stubUserSettingsDefaults.@thenAnswer:34`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isUpozorneniKorekceEnabled` asynchronně vrátí `true`. |
| <a id="symbol-21d69cdc5c7ada62"></a>`SYMBOL-21d69cdc5c7ada62` · 115 | `stubUserSettingsDefaults.@when:35`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setUpozorneniKorekceEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-3a693c8fdb1da4f0"></a>`SYMBOL-3a693c8fdb1da4f0` · 115 | `stubUserSettingsDefaults.@thenAnswer:35`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setUpozorneniKorekceEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-ad7c8a0ab8740328"></a>`SYMBOL-ad7c8a0ab8740328` · 116 | `stubUserSettingsDefaults.@when:36`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isAlarmHypoEnabled` bez argumentů. |
| <a id="symbol-0e610100531e0239"></a>`SYMBOL-0e610100531e0239` · 116 | `stubUserSettingsDefaults.@thenAnswer:36`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isAlarmHypoEnabled` asynchronně vrátí `true`. |
| <a id="symbol-3bf031304b0366d3"></a>`SYMBOL-3bf031304b0366d3` · 117 | `stubUserSettingsDefaults.@when:37`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmHypoEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-fb05e50709d1b048"></a>`SYMBOL-fb05e50709d1b048` · 117 | `stubUserSettingsDefaults.@thenAnswer:37`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmHypoEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-3d51d63525959b2f"></a>`SYMBOL-3d51d63525959b2f` · 118 | `stubUserSettingsDefaults.@when:38`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getAlarmHypoThreshold` bez argumentů. |
| <a id="symbol-25df2bf727b251a7"></a>`SYMBOL-25df2bf727b251a7` · 119 | `stubUserSettingsDefaults.@thenAnswer:38`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getAlarmHypoThreshold` asynchronně vrátí produkční konstantu `UserSettingsService.defaultAlarmHypoThreshold`. |
| <a id="symbol-70126258c0e8a1bd"></a>`SYMBOL-70126258c0e8a1bd` · 120 | `stubUserSettingsDefaults.@when:39`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmHypoThreshold` s libovolným argumentem `any()`. |
| <a id="symbol-6de418095827ae70"></a>`SYMBOL-6de418095827ae70` · 120 | `stubUserSettingsDefaults.@thenAnswer:39`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmHypoThreshold` asynchronně skončí bez hodnoty. |
| <a id="symbol-842f9c4c42804e88"></a>`SYMBOL-842f9c4c42804e88` · 121 | `stubUserSettingsDefaults.@when:40`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isAlarmHyperEnabled` bez argumentů. |
| <a id="symbol-80cd85991abda3d7"></a>`SYMBOL-80cd85991abda3d7` · 121 | `stubUserSettingsDefaults.@thenAnswer:40`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isAlarmHyperEnabled` asynchronně vrátí `true`. |
| <a id="symbol-a3f4b276c085e93e"></a>`SYMBOL-a3f4b276c085e93e` · 122 | `stubUserSettingsDefaults.@when:41`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmHyperEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-b4f5b7f70553c11b"></a>`SYMBOL-b4f5b7f70553c11b` · 122 | `stubUserSettingsDefaults.@thenAnswer:41`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmHyperEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-cfe56a8e3abb4dcd"></a>`SYMBOL-cfe56a8e3abb4dcd` · 123 | `stubUserSettingsDefaults.@when:42`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getAlarmHyperThreshold` bez argumentů. |
| <a id="symbol-b7a8889007437818"></a>`SYMBOL-b7a8889007437818` · 124 | `stubUserSettingsDefaults.@thenAnswer:42`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getAlarmHyperThreshold` asynchronně vrátí produkční konstantu `UserSettingsService.defaultAlarmHyperThreshold`. |
| <a id="symbol-00111ca811e325ef"></a>`SYMBOL-00111ca811e325ef` · 125 | `stubUserSettingsDefaults.@when:43`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmHyperThreshold` s libovolným argumentem `any()`. |
| <a id="symbol-e99e1f4517f86965"></a>`SYMBOL-e99e1f4517f86965` · 125 | `stubUserSettingsDefaults.@thenAnswer:43`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmHyperThreshold` asynchronně skončí bez hodnoty. |
| <a id="symbol-dced5ff5fa84174e"></a>`SYMBOL-dced5ff5fa84174e` · 126 | `stubUserSettingsDefaults.@when:44`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isAlarmRapidRiseEnabled` bez argumentů. |
| <a id="symbol-0e8fe928d27bf25d"></a>`SYMBOL-0e8fe928d27bf25d` · 126 | `stubUserSettingsDefaults.@thenAnswer:44`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isAlarmRapidRiseEnabled` asynchronně vrátí `true`. |
| <a id="symbol-c9ca3272fe318025"></a>`SYMBOL-c9ca3272fe318025` · 127 | `stubUserSettingsDefaults.@when:45`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmRapidRiseEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-c16a5c95abddfcdf"></a>`SYMBOL-c16a5c95abddfcdf` · 127 | `stubUserSettingsDefaults.@thenAnswer:45`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmRapidRiseEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-36dc36dd36de62a6"></a>`SYMBOL-36dc36dd36de62a6` · 128 | `stubUserSettingsDefaults.@when:46`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isAlarmRapidFallEnabled` bez argumentů. |
| <a id="symbol-8ea404d7c8be6fcc"></a>`SYMBOL-8ea404d7c8be6fcc` · 128 | `stubUserSettingsDefaults.@thenAnswer:46`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isAlarmRapidFallEnabled` asynchronně vrátí `true`. |
| <a id="symbol-1988c8ea06986436"></a>`SYMBOL-1988c8ea06986436` · 129 | `stubUserSettingsDefaults.@when:47`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlarmRapidFallEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-9e7b3d9644cd6176"></a>`SYMBOL-9e7b3d9644cd6176` · 129 | `stubUserSettingsDefaults.@thenAnswer:47`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlarmRapidFallEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-703130eeeae828c5"></a>`SYMBOL-703130eeeae828c5` · 130 | `stubUserSettingsDefaults.@when:48`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isNotificationsEnabled` bez argumentů. |
| <a id="symbol-391e222a1ace61ae"></a>`SYMBOL-391e222a1ace61ae` · 130 | `stubUserSettingsDefaults.@thenAnswer:48`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isNotificationsEnabled` asynchronně vrátí `false`. |
| <a id="symbol-db9e3c8b30566b03"></a>`SYMBOL-db9e3c8b30566b03` · 131 | `stubUserSettingsDefaults.@when:49`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setNotificationsEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-d53aeb6d6521bc56"></a>`SYMBOL-d53aeb6d6521bc56` · 131 | `stubUserSettingsDefaults.@thenAnswer:49`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setNotificationsEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-aaf94ead8cfa1102"></a>`SYMBOL-aaf94ead8cfa1102` · 134 | `stubUserSettingsDefaults.@when:50`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getAlertRisingThreshold` bez argumentů. |
| <a id="symbol-4987f9c09968e631"></a>`SYMBOL-4987f9c09968e631` · 135 | `stubUserSettingsDefaults.@thenAnswer:50`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getAlertRisingThreshold` asynchronně vrátí produkční konstantu `UserSettingsService.defaultAlertRisingThreshold`. |
| <a id="symbol-1de5801159141b12"></a>`SYMBOL-1de5801159141b12` · 136 | `stubUserSettingsDefaults.@when:51`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlertRisingThreshold` s libovolným argumentem `any()`. |
| <a id="symbol-dd011e89b75bdc1f"></a>`SYMBOL-dd011e89b75bdc1f` · 136 | `stubUserSettingsDefaults.@thenAnswer:51`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlertRisingThreshold` asynchronně skončí bez hodnoty. |
| <a id="symbol-592bfda14c8557bf"></a>`SYMBOL-592bfda14c8557bf` · 137 | `stubUserSettingsDefaults.@when:52`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getAlertFallingThreshold` bez argumentů. |
| <a id="symbol-0f58a3ca070e523e"></a>`SYMBOL-0f58a3ca070e523e` · 138 | `stubUserSettingsDefaults.@thenAnswer:52`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getAlertFallingThreshold` asynchronně vrátí produkční konstantu `UserSettingsService.defaultAlertFallingThreshold`. |
| <a id="symbol-8ca285086ce7d3ce"></a>`SYMBOL-8ca285086ce7d3ce` · 140 | `stubUserSettingsDefaults.@when:53`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setAlertFallingThreshold` s libovolným argumentem `any()`. |
| <a id="symbol-f9c260058d99e7a4"></a>`SYMBOL-f9c260058d99e7a4` · 140 | `stubUserSettingsDefaults.@thenAnswer:53`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setAlertFallingThreshold` asynchronně skončí bez hodnoty. |
| <a id="symbol-58e737202ba1da92"></a>`SYMBOL-58e737202ba1da92` · 153 | `stubUserSettingsDefaults.@when:54`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getDefaultChartRangeHours` bez argumentů. |
| <a id="symbol-9dc14e88a95797ee"></a>`SYMBOL-9dc14e88a95797ee` · 154 | `stubUserSettingsDefaults.@thenAnswer:54`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getDefaultChartRangeHours` asynchronně vrátí produkční konstantu `UserSettingsService.defaultChartRangeHours`. |
| <a id="symbol-0576323659fc6c4b"></a>`SYMBOL-0576323659fc6c4b` · 155 | `stubUserSettingsDefaults.@when:55`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setDefaultChartRangeHours` s libovolným argumentem `any()`. |
| <a id="symbol-41b2664d871b99ef"></a>`SYMBOL-41b2664d871b99ef` · 155 | `stubUserSettingsDefaults.@thenAnswer:55`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setDefaultChartRangeHours` asynchronně skončí bez hodnoty. |
| <a id="symbol-8861608532bff8cc"></a>`SYMBOL-8861608532bff8cc` · 156 | `stubUserSettingsDefaults.@when:56`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isCgmSmoothingEnabled` bez argumentů. |
| <a id="symbol-2407688f99545455"></a>`SYMBOL-2407688f99545455` · 156 | `stubUserSettingsDefaults.@thenAnswer:56`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isCgmSmoothingEnabled` asynchronně vrátí `true`. |
| <a id="symbol-c6223e227189b213"></a>`SYMBOL-c6223e227189b213` · 157 | `stubUserSettingsDefaults.@when:57`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setCgmSmoothingEnabled` s libovolným argumentem `any()`. |
| <a id="symbol-472a45bfdca2c71d"></a>`SYMBOL-472a45bfdca2c71d` · 157 | `stubUserSettingsDefaults.@thenAnswer:57`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setCgmSmoothingEnabled` asynchronně skončí bez hodnoty. |
| <a id="symbol-ec1d9d20d8bc9b5e"></a>`SYMBOL-ec1d9d20d8bc9b5e` · 160 | `stubUserSettingsDefaults.@when:58`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastSyncTimestamp` bez argumentů. |
| <a id="symbol-e87b6ee03fbe9912"></a>`SYMBOL-e87b6ee03fbe9912` · 160 | `stubUserSettingsDefaults.@thenAnswer:58`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastSyncTimestamp` asynchronně vrátí `null`. |
| <a id="symbol-c177c9465f2964f8"></a>`SYMBOL-c177c9465f2964f8` · 161 | `stubUserSettingsDefaults.@when:59`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastSyncTimestamp` s libovolným argumentem `any()`. |
| <a id="symbol-86218bbd82bfee62"></a>`SYMBOL-86218bbd82bfee62` · 161 | `stubUserSettingsDefaults.@thenAnswer:59`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastSyncTimestamp` asynchronně skončí bez hodnoty. |
| <a id="symbol-361950056cfefadb"></a>`SYMBOL-361950056cfefadb` · 162 | `stubUserSettingsDefaults.@when:60`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastFullSync` bez argumentů. |
| <a id="symbol-cb0b9825b43298ed"></a>`SYMBOL-cb0b9825b43298ed` · 162 | `stubUserSettingsDefaults.@thenAnswer:60`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastFullSync` asynchronně vrátí `null`. |
| <a id="symbol-7b79ac348524fafa"></a>`SYMBOL-7b79ac348524fafa` · 163 | `stubUserSettingsDefaults.@when:61`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastFullSync` s libovolným argumentem `any()`. |
| <a id="symbol-1b38718dddb7ec46"></a>`SYMBOL-1b38718dddb7ec46` · 163 | `stubUserSettingsDefaults.@thenAnswer:61`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastFullSync` asynchronně skončí bez hodnoty. |
| <a id="symbol-375af6a8ab674859"></a>`SYMBOL-375af6a8ab674859` · 164 | `stubUserSettingsDefaults.@when:62`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastInsulinPull` bez argumentů. |
| <a id="symbol-eaea9a21f1a8c945"></a>`SYMBOL-eaea9a21f1a8c945` · 164 | `stubUserSettingsDefaults.@thenAnswer:62`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastInsulinPull` asynchronně vrátí `null`. |
| <a id="symbol-692c76348e98e842"></a>`SYMBOL-692c76348e98e842` · 165 | `stubUserSettingsDefaults.@when:63`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastInsulinPull` s libovolným argumentem `any()`. |
| <a id="symbol-9cd0d7d757f09c10"></a>`SYMBOL-9cd0d7d757f09c10` · 165 | `stubUserSettingsDefaults.@thenAnswer:63`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastInsulinPull` asynchronně skončí bez hodnoty. |
| <a id="symbol-a44a631998535062"></a>`SYMBOL-a44a631998535062` · 166 | `stubUserSettingsDefaults.@when:64`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastGlucosePull` bez argumentů. |
| <a id="symbol-235ef970d95b4251"></a>`SYMBOL-235ef970d95b4251` · 166 | `stubUserSettingsDefaults.@thenAnswer:64`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastGlucosePull` asynchronně vrátí `null`. |
| <a id="symbol-824520b735bacbdf"></a>`SYMBOL-824520b735bacbdf` · 167 | `stubUserSettingsDefaults.@when:65`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastGlucosePull` s libovolným argumentem `any()`. |
| <a id="symbol-e4dce8099f98e10c"></a>`SYMBOL-e4dce8099f98e10c` · 167 | `stubUserSettingsDefaults.@thenAnswer:65`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastGlucosePull` asynchronně skončí bez hodnoty. |
| <a id="symbol-73cbd7ccc6c476ad"></a>`SYMBOL-73cbd7ccc6c476ad` · 168 | `stubUserSettingsDefaults.@when:66`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastMealEventBackfill` bez argumentů. |
| <a id="symbol-c009a022ea911018"></a>`SYMBOL-c009a022ea911018` · 168 | `stubUserSettingsDefaults.@thenAnswer:66`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastMealEventBackfill` asynchronně vrátí `null`. |
| <a id="symbol-fbfd2a7cf04af829"></a>`SYMBOL-fbfd2a7cf04af829` · 169 | `stubUserSettingsDefaults.@when:67`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastMealEventBackfill` s libovolným argumentem `any()`. |
| <a id="symbol-68869e666ce0fc3f"></a>`SYMBOL-68869e666ce0fc3f` · 169 | `stubUserSettingsDefaults.@thenAnswer:67`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastMealEventBackfill` asynchronně skončí bez hodnoty. |
| <a id="symbol-84db4049a806f10e"></a>`SYMBOL-84db4049a806f10e` · 170 | `stubUserSettingsDefaults.@when:68`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastBpPull` bez argumentů. |
| <a id="symbol-20101ce8e9525872"></a>`SYMBOL-20101ce8e9525872` · 170 | `stubUserSettingsDefaults.@thenAnswer:68`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastBpPull` asynchronně vrátí `null`. |
| <a id="symbol-a3e96b8b1d36ca7e"></a>`SYMBOL-a3e96b8b1d36ca7e` · 171 | `stubUserSettingsDefaults.@when:69`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastBpPull` s libovolným argumentem `any()`. |
| <a id="symbol-797e88d2269c14b1"></a>`SYMBOL-797e88d2269c14b1` · 171 | `stubUserSettingsDefaults.@thenAnswer:69`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastBpPull` asynchronně skončí bez hodnoty. |
| <a id="symbol-433e3add6920c0fb"></a>`SYMBOL-433e3add6920c0fb` · 172 | `stubUserSettingsDefaults.@when:70`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastHba1cPull` bez argumentů. |
| <a id="symbol-26c808864a5985d0"></a>`SYMBOL-26c808864a5985d0` · 172 | `stubUserSettingsDefaults.@thenAnswer:70`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastHba1cPull` asynchronně vrátí `null`. |
| <a id="symbol-191e96263a3145dc"></a>`SYMBOL-191e96263a3145dc` · 173 | `stubUserSettingsDefaults.@when:71`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastHba1cPull` s libovolným argumentem `any()`. |
| <a id="symbol-e478d7e86ed37346"></a>`SYMBOL-e478d7e86ed37346` · 173 | `stubUserSettingsDefaults.@thenAnswer:71`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastHba1cPull` asynchronně skončí bez hodnoty. |
| <a id="symbol-df1246b8879eca49"></a>`SYMBOL-df1246b8879eca49` · 174 | `stubUserSettingsDefaults.@when:72`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastWeightPull` bez argumentů. |
| <a id="symbol-b2c97f589bcadd9b"></a>`SYMBOL-b2c97f589bcadd9b` · 174 | `stubUserSettingsDefaults.@thenAnswer:72`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastWeightPull` asynchronně vrátí `null`. |
| <a id="symbol-b6baaa4490efaf61"></a>`SYMBOL-b6baaa4490efaf61` · 175 | `stubUserSettingsDefaults.@when:73`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastWeightPull` s libovolným argumentem `any()`. |
| <a id="symbol-0619e8330a796fed"></a>`SYMBOL-0619e8330a796fed` · 175 | `stubUserSettingsDefaults.@thenAnswer:73`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastWeightPull` asynchronně skončí bez hodnoty. |
| <a id="symbol-a95b8a44cbba970a"></a>`SYMBOL-a95b8a44cbba970a` · 176 | `stubUserSettingsDefaults.@when:74`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastRescuePull` bez argumentů. |
| <a id="symbol-b178c447f423aa2d"></a>`SYMBOL-b178c447f423aa2d` · 176 | `stubUserSettingsDefaults.@thenAnswer:74`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastRescuePull` asynchronně vrátí `null`. |
| <a id="symbol-6cf04c910e454971"></a>`SYMBOL-6cf04c910e454971` · 177 | `stubUserSettingsDefaults.@when:75`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastRescuePull` s libovolným argumentem `any()`. |
| <a id="symbol-da7191bc3a7dcfa7"></a>`SYMBOL-da7191bc3a7dcfa7` · 177 | `stubUserSettingsDefaults.@thenAnswer:75`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastRescuePull` asynchronně skončí bez hodnoty. |
| <a id="symbol-657de77814baf97f"></a>`SYMBOL-657de77814baf97f` · 178 | `stubUserSettingsDefaults.@when:76`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getSyncPullV2Cursor` bez argumentů. |
| <a id="symbol-cb5822cf246c7efb"></a>`SYMBOL-cb5822cf246c7efb` · 178 | `stubUserSettingsDefaults.@thenAnswer:76`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getSyncPullV2Cursor` asynchronně vrátí `null`. |
| <a id="symbol-5cb1b5286cdafcd1"></a>`SYMBOL-5cb1b5286cdafcd1` · 179 | `stubUserSettingsDefaults.@when:77`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setSyncPullV2Cursor` s libovolným argumentem `any()`. |
| <a id="symbol-b1f573944e365211"></a>`SYMBOL-b1f573944e365211` · 179 | `stubUserSettingsDefaults.@thenAnswer:77`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setSyncPullV2Cursor` asynchronně skončí bez hodnoty. |
| <a id="symbol-951ee841b79e3774"></a>`SYMBOL-951ee841b79e3774` · 180 | `stubUserSettingsDefaults.@when:78`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.clearSyncPullV2Cursor` bez argumentů. |
| <a id="symbol-6700afc36824ecf4"></a>`SYMBOL-6700afc36824ecf4` · 180 | `stubUserSettingsDefaults.@thenAnswer:78`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `clearSyncPullV2Cursor` asynchronně skončí bez hodnoty. |
| <a id="symbol-5b1c7525868af5a1"></a>`SYMBOL-5b1c7525868af5a1` · 181 | `stubUserSettingsDefaults.@when:79`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.clearSyncCursors` bez argumentů. |
| <a id="symbol-4149771c12b03061"></a>`SYMBOL-4149771c12b03061` · 181 | `stubUserSettingsDefaults.@thenAnswer:79`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `clearSyncCursors` asynchronně skončí bez hodnoty. |
| <a id="symbol-15c71ae2569e3483"></a>`SYMBOL-15c71ae2569e3483` · 182 | `stubUserSettingsDefaults.@when:80`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastSyncError` bez argumentů. |
| <a id="symbol-796755b2351b717c"></a>`SYMBOL-796755b2351b717c` · 182 | `stubUserSettingsDefaults.@thenAnswer:80`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastSyncError` asynchronně vrátí prázdný řetězec. |
| <a id="symbol-2d4b6d7e6e9cb1f1"></a>`SYMBOL-2d4b6d7e6e9cb1f1` · 183 | `stubUserSettingsDefaults.@when:81`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastSyncError` s libovolným argumentem `any()`. |
| <a id="symbol-b12a7fe82bc5669f"></a>`SYMBOL-b12a7fe82bc5669f` · 183 | `stubUserSettingsDefaults.@thenAnswer:81`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastSyncError` asynchronně skončí bez hodnoty. |
| <a id="symbol-63dbfb0d4e5debf7"></a>`SYMBOL-63dbfb0d4e5debf7` · 184 | `stubUserSettingsDefaults.@when:82`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastSyncAttempt` bez argumentů. |
| <a id="symbol-135325c865b906d4"></a>`SYMBOL-135325c865b906d4` · 184 | `stubUserSettingsDefaults.@thenAnswer:82`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastSyncAttempt` asynchronně vrátí `null`. |
| <a id="symbol-a7cff1d774144252"></a>`SYMBOL-a7cff1d774144252` · 185 | `stubUserSettingsDefaults.@when:83`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastSyncAttempt` s libovolným argumentem `any()`. |
| <a id="symbol-5916198e36eda5ee"></a>`SYMBOL-5916198e36eda5ee` · 185 | `stubUserSettingsDefaults.@thenAnswer:83`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastSyncAttempt` asynchronně skončí bez hodnoty. |
| <a id="symbol-9b156744a1dbb54a"></a>`SYMBOL-9b156744a1dbb54a` · 186 | `stubUserSettingsDefaults.@when:84`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLastPartialSync` bez argumentů. |
| <a id="symbol-4055366c396895ec"></a>`SYMBOL-4055366c396895ec` · 186 | `stubUserSettingsDefaults.@thenAnswer:84`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLastPartialSync` asynchronně vrátí `null`. |
| <a id="symbol-aa557afcfe0fd876"></a>`SYMBOL-aa557afcfe0fd876` · 187 | `stubUserSettingsDefaults.@when:85`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLastPartialSync` s libovolným argumentem `any()`. |
| <a id="symbol-49209c332bec7ab3"></a>`SYMBOL-49209c332bec7ab3` · 187 | `stubUserSettingsDefaults.@thenAnswer:85`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLastPartialSync` asynchronně skončí bez hodnoty. |
| <a id="symbol-6087894b08ebf2b6"></a>`SYMBOL-6087894b08ebf2b6` · 188 | `stubUserSettingsDefaults.@when:86`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.wasLoggedIn` bez argumentů. |
| <a id="symbol-587413ac56701f62"></a>`SYMBOL-587413ac56701f62` · 188 | `stubUserSettingsDefaults.@thenAnswer:86`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `wasLoggedIn` asynchronně vrátí `false`. |
| <a id="symbol-e394105e0bc66b62"></a>`SYMBOL-e394105e0bc66b62` · 189 | `stubUserSettingsDefaults.@when:87`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setWasLoggedIn` s libovolným argumentem `any()`. |
| <a id="symbol-616b097be53835a0"></a>`SYMBOL-616b097be53835a0` · 189 | `stubUserSettingsDefaults.@thenAnswer:87`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setWasLoggedIn` asynchronně skončí bez hodnoty. |
| <a id="symbol-b75dc9d41343ad35"></a>`SYMBOL-b75dc9d41343ad35` · 192 | `stubUserSettingsDefaults.@when:88`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre3SensorUid` bez argumentů. |
| <a id="symbol-592994b17e8ef3ae"></a>`SYMBOL-592994b17e8ef3ae` · 192 | `stubUserSettingsDefaults.@thenAnswer:88`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre3SensorUid` asynchronně vrátí `null`. |
| <a id="symbol-34acb2262c7af66f"></a>`SYMBOL-34acb2262c7af66f` · 193 | `stubUserSettingsDefaults.@when:89`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre3SensorUid` s libovolným argumentem `any()`. |
| <a id="symbol-64e53fab2415bac5"></a>`SYMBOL-64e53fab2415bac5` · 193 | `stubUserSettingsDefaults.@thenAnswer:89`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre3SensorUid` asynchronně skončí bez hodnoty. |
| <a id="symbol-47e243eae68d7e16"></a>`SYMBOL-47e243eae68d7e16` · 194 | `stubUserSettingsDefaults.@when:90`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre3PatchInfo` bez argumentů. |
| <a id="symbol-e8db4127eaf53384"></a>`SYMBOL-e8db4127eaf53384` · 194 | `stubUserSettingsDefaults.@thenAnswer:90`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre3PatchInfo` asynchronně vrátí `null`. |
| <a id="symbol-5f86a7370477fa35"></a>`SYMBOL-5f86a7370477fa35` · 195 | `stubUserSettingsDefaults.@when:91`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre3PatchInfo` s libovolným argumentem `any()`. |
| <a id="symbol-63952c6c44fe0f9e"></a>`SYMBOL-63952c6c44fe0f9e` · 195 | `stubUserSettingsDefaults.@thenAnswer:91`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre3PatchInfo` asynchronně skončí bez hodnoty. |
| <a id="symbol-66e1dec3fd380ca1"></a>`SYMBOL-66e1dec3fd380ca1` · 196 | `stubUserSettingsDefaults.@when:92`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre3AccountId` bez argumentů. |
| <a id="symbol-a5ec859d140a6616"></a>`SYMBOL-a5ec859d140a6616` · 196 | `stubUserSettingsDefaults.@thenAnswer:92`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre3AccountId` asynchronně vrátí `null`. |
| <a id="symbol-df3b287cec74ea8e"></a>`SYMBOL-df3b287cec74ea8e` · 197 | `stubUserSettingsDefaults.@when:93`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre3AccountId` s libovolným argumentem `any()`. |
| <a id="symbol-207755cafc8d8ef7"></a>`SYMBOL-207755cafc8d8ef7` · 197 | `stubUserSettingsDefaults.@thenAnswer:93`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre3AccountId` asynchronně skončí bez hodnoty. |
| <a id="symbol-99047f66c4da8cb0"></a>`SYMBOL-99047f66c4da8cb0` · 198 | `stubUserSettingsDefaults.@when:94`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getOrCreateLibre3AccountId` bez argumentů. |
| <a id="symbol-1bf223e3382def13"></a>`SYMBOL-1bf223e3382def13` · 198 | `stubUserSettingsDefaults.@thenAnswer:94`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getOrCreateLibre3AccountId` asynchronně vrátí `1`. |
| <a id="symbol-4e798915dcc2ef3a"></a>`SYMBOL-4e798915dcc2ef3a` · 199 | `stubUserSettingsDefaults.@when:95`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre3BlePin` bez argumentů. |
| <a id="symbol-8dc03dd7bcafb425"></a>`SYMBOL-8dc03dd7bcafb425` · 199 | `stubUserSettingsDefaults.@thenAnswer:95`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre3BlePin` asynchronně vrátí `null`. |
| <a id="symbol-e9c6ba55762668a4"></a>`SYMBOL-e9c6ba55762668a4` · 200 | `stubUserSettingsDefaults.@when:96`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre3BlePin` s libovolným argumentem `any()`. |
| <a id="symbol-1988b5941b7874e0"></a>`SYMBOL-1988b5941b7874e0` · 200 | `stubUserSettingsDefaults.@thenAnswer:96`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre3BlePin` asynchronně skončí bez hodnoty. |
| <a id="symbol-1c18c971f0ce1dd0"></a>`SYMBOL-1c18c971f0ce1dd0` · 201 | `stubUserSettingsDefaults.@when:97`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre3BleAddress` bez argumentů. |
| <a id="symbol-a72a87a7528309a3"></a>`SYMBOL-a72a87a7528309a3` · 201 | `stubUserSettingsDefaults.@thenAnswer:97`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre3BleAddress` asynchronně vrátí `null`. |
| <a id="symbol-11e2fb86fff7f46f"></a>`SYMBOL-11e2fb86fff7f46f` · 202 | `stubUserSettingsDefaults.@when:98`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre3BleAddress` s libovolným argumentem `any()`. |
| <a id="symbol-fa1813350766093d"></a>`SYMBOL-fa1813350766093d` · 202 | `stubUserSettingsDefaults.@thenAnswer:98`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre3BleAddress` asynchronně skončí bez hodnoty. |
| <a id="symbol-e88bef1bf47971dc"></a>`SYMBOL-e88bef1bf47971dc` · 203 | `stubUserSettingsDefaults.@when:99`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre2PlusSensorUid` bez argumentů. |
| <a id="symbol-496c8f666aba512a"></a>`SYMBOL-496c8f666aba512a` · 203 | `stubUserSettingsDefaults.@thenAnswer:99`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre2PlusSensorUid` asynchronně vrátí `null`. |
| <a id="symbol-c9e7ae7e1ae1e0da"></a>`SYMBOL-c9e7ae7e1ae1e0da` · 204 | `stubUserSettingsDefaults.@when:100`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre2PlusSensorUid` s libovolným argumentem `any()`. |
| <a id="symbol-295c268f8aa42642"></a>`SYMBOL-295c268f8aa42642` · 204 | `stubUserSettingsDefaults.@thenAnswer:100`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre2PlusSensorUid` asynchronně skončí bez hodnoty. |
| <a id="symbol-b3888616a542a018"></a>`SYMBOL-b3888616a542a018` · 205 | `stubUserSettingsDefaults.@when:101`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre2PlusPatchInfo` bez argumentů. |
| <a id="symbol-461680265c6db3da"></a>`SYMBOL-461680265c6db3da` · 205 | `stubUserSettingsDefaults.@thenAnswer:101`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre2PlusPatchInfo` asynchronně vrátí `null`. |
| <a id="symbol-3ddb09bebdd57ce9"></a>`SYMBOL-3ddb09bebdd57ce9` · 206 | `stubUserSettingsDefaults.@when:102`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre2PlusPatchInfo` s libovolným argumentem `any()`. |
| <a id="symbol-d7d63b7162a73870"></a>`SYMBOL-d7d63b7162a73870` · 206 | `stubUserSettingsDefaults.@thenAnswer:102`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre2PlusPatchInfo` asynchronně skončí bez hodnoty. |
| <a id="symbol-58b19c532ce6afe8"></a>`SYMBOL-58b19c532ce6afe8` · 207 | `stubUserSettingsDefaults.@when:103`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLibre2PlusBleAddress` bez argumentů. |
| <a id="symbol-674969b134a9c8ce"></a>`SYMBOL-674969b134a9c8ce` · 207 | `stubUserSettingsDefaults.@thenAnswer:103`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLibre2PlusBleAddress` asynchronně vrátí `null`. |
| <a id="symbol-9af3f1adf033175e"></a>`SYMBOL-9af3f1adf033175e` · 208 | `stubUserSettingsDefaults.@when:104`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLibre2PlusBleAddress` s libovolným argumentem `any()`. |
| <a id="symbol-dd7a63d12734aa48"></a>`SYMBOL-dd7a63d12734aa48` · 208 | `stubUserSettingsDefaults.@thenAnswer:104`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLibre2PlusBleAddress` asynchronně skončí bez hodnoty. |
| <a id="symbol-4868157c8d80d179"></a>`SYMBOL-4868157c8d80d179` · 211 | `stubUserSettingsDefaults.@when:105`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenConfigs` bez argumentů. |
| <a id="symbol-d9423283aa71265d"></a>`SYMBOL-d9423283aa71265d` · 211 | `stubUserSettingsDefaults.@thenAnswer:105`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenConfigs` asynchronně vrátí prázdný seznam `<PenConfig>[]`. |
| <a id="symbol-c9b82c4f47d9b3e9"></a>`SYMBOL-c9b82c4f47d9b3e9` · 212 | `stubUserSettingsDefaults.@when:106`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenConfigs` s libovolným argumentem `any()`. |
| <a id="symbol-4ae90e3fe547f310"></a>`SYMBOL-4ae90e3fe547f310` · 212 | `stubUserSettingsDefaults.@thenAnswer:106`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenConfigs` asynchronně skončí bez hodnoty. |
| <a id="symbol-f706ca6e6c732e7c"></a>`SYMBOL-f706ca6e6c732e7c` · 213 | `stubUserSettingsDefaults.@when:107`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.addPenConfig` s libovolným argumentem `any()`. |
| <a id="symbol-49d19321c31648b5"></a>`SYMBOL-49d19321c31648b5` · 213 | `stubUserSettingsDefaults.@thenAnswer:107`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `addPenConfig` asynchronně skončí bez hodnoty. |
| <a id="symbol-bb435d1df89c266f"></a>`SYMBOL-bb435d1df89c266f` · 214 | `stubUserSettingsDefaults.@when:108`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.removePenConfig` s libovolným argumentem `any()`. |
| <a id="symbol-0d6079357dda9233"></a>`SYMBOL-0d6079357dda9233` · 214 | `stubUserSettingsDefaults.@thenAnswer:108`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `removePenConfig` asynchronně skončí bez hodnoty. |
| <a id="symbol-6f2f75cd2675876f"></a>`SYMBOL-6f2f75cd2675876f` · 215 | `stubUserSettingsDefaults.@when:109`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenDoseWatermarks` bez argumentů. |
| <a id="symbol-91a52c3a61ddede0"></a>`SYMBOL-91a52c3a61ddede0` · 215 | `stubUserSettingsDefaults.@thenAnswer:109`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenDoseWatermarks` asynchronně vrátí prázdnou mapu `<String, int>{}`. |
| <a id="symbol-d067e2a98d5dc1d4"></a>`SYMBOL-d067e2a98d5dc1d4` · 216 | `stubUserSettingsDefaults.@when:110`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenDoseWatermark` s libovolnými argumenty `any()`. |
| <a id="symbol-28638cbae9cea2db"></a>`SYMBOL-28638cbae9cea2db` · 216 | `stubUserSettingsDefaults.@thenAnswer:110`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenDoseWatermark` asynchronně skončí bez hodnoty. |
| <a id="symbol-9fceb61a4c81dd77"></a>`SYMBOL-9fceb61a4c81dd77` · 217 | `stubUserSettingsDefaults.@when:111`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenPendingDeducts` bez argumentů. |
| <a id="symbol-07c2746804f8ecf4"></a>`SYMBOL-07c2746804f8ecf4` · 218 | `stubUserSettingsDefaults.@thenAnswer:111`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenPendingDeducts` asynchronně vrátí prázdnou mapu `<String, double>{}`. |
| <a id="symbol-23a1c10180ac8dfd"></a>`SYMBOL-23a1c10180ac8dfd` · 219 | `stubUserSettingsDefaults.@when:112`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenPendingDeduct` s libovolným argumentem `any()`. |
| <a id="symbol-009f2972c1824807"></a>`SYMBOL-009f2972c1824807` · 219 | `stubUserSettingsDefaults.@thenAnswer:112`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenPendingDeduct` asynchronně vrátí `0.0`. |
| <a id="symbol-5545ce31bc24c2d0"></a>`SYMBOL-5545ce31bc24c2d0` · 220 | `stubUserSettingsDefaults.@when:113`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenPendingDeduct` s libovolnými argumenty `any()`. |
| <a id="symbol-dd390915634be6f6"></a>`SYMBOL-dd390915634be6f6` · 220 | `stubUserSettingsDefaults.@thenAnswer:113`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenPendingDeduct` asynchronně skončí bez hodnoty. |
| <a id="symbol-e5c87518d355eeda"></a>`SYMBOL-e5c87518d355eeda` · 221 | `stubUserSettingsDefaults.@when:114`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.addPenPendingDeduct` s libovolnými argumenty `any()`. |
| <a id="symbol-545973254445076b"></a>`SYMBOL-545973254445076b` · 221 | `stubUserSettingsDefaults.@thenAnswer:114`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `addPenPendingDeduct` asynchronně skončí bez hodnoty. |
| <a id="symbol-fbddd4a617fa2aa5"></a>`SYMBOL-fbddd4a617fa2aa5` · 223 | `stubUserSettingsDefaults.@when:115`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getAllPenAutoPrimeSettings` bez argumentů. |
| <a id="symbol-26b9a6d497a9bba3"></a>`SYMBOL-26b9a6d497a9bba3` · 224 | `stubUserSettingsDefaults.@thenAnswer:115`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getAllPenAutoPrimeSettings` asynchronně vrátí prázdnou mapu `<String, PenAutoPrimeSettings>{}`. |
| <a id="symbol-d9884b92f6384e5c"></a>`SYMBOL-d9884b92f6384e5c` · 225 | `stubUserSettingsDefaults.@when:116`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenAutoPrimeSettings` s libovolným argumentem `any()`. |
| <a id="symbol-be0f9dc73ed6d083"></a>`SYMBOL-be0f9dc73ed6d083` · 226 | `stubUserSettingsDefaults.@thenAnswer:116`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenAutoPrimeSettings` asynchronně vrátí `PenAutoPrimeSettings.off`. |
| <a id="symbol-6c2f75b5dc77f6a9"></a>`SYMBOL-6c2f75b5dc77f6a9` · 227 | `stubUserSettingsDefaults.@when:117`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenAutoPrimeSettings` s libovolnými argumenty `any()`. |
| <a id="symbol-d36237ae8d3c1b0a"></a>`SYMBOL-d36237ae8d3c1b0a` · 228 | `stubUserSettingsDefaults.@thenAnswer:117`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenAutoPrimeSettings` asynchronně skončí bez hodnoty. |
| <a id="symbol-10abb13e94abf066"></a>`SYMBOL-10abb13e94abf066` · 229 | `stubUserSettingsDefaults.@when:118`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.removePenAutoPrimeSettings` s libovolným argumentem `any()`. |
| <a id="symbol-8f5747d1ca5f0ab0"></a>`SYMBOL-8f5747d1ca5f0ab0` · 229 | `stubUserSettingsDefaults.@thenAnswer:118`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `removePenAutoPrimeSettings` asynchronně skončí bez hodnoty. |
| <a id="symbol-1bb87900c5804498"></a>`SYMBOL-1bb87900c5804498` · 230 | `stubUserSettingsDefaults.@when:119`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getPenAutoPrimeMarks` bez argumentů. |
| <a id="symbol-890ee24881b155b0"></a>`SYMBOL-890ee24881b155b0` · 231 | `stubUserSettingsDefaults.@thenAnswer:119`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getPenAutoPrimeMarks` asynchronně vrátí prázdnou mapu `<String, String>{}`. |
| <a id="symbol-4b67305f715315bb"></a>`SYMBOL-4b67305f715315bb` · 232 | `stubUserSettingsDefaults.@when:120`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setPenAutoPrimeMark` s libovolnými argumenty `any()`. |
| <a id="symbol-2f52df6c168f9205"></a>`SYMBOL-2f52df6c168f9205` · 232 | `stubUserSettingsDefaults.@thenAnswer:120`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setPenAutoPrimeMark` asynchronně skončí bez hodnoty. |
| <a id="symbol-5fcdc0020829af43"></a>`SYMBOL-5fcdc0020829af43` · 235 | `stubUserSettingsDefaults.@when:121`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLluEmail` bez argumentů. |
| <a id="symbol-efffe00500d53110"></a>`SYMBOL-efffe00500d53110` · 235 | `stubUserSettingsDefaults.@thenAnswer:121`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLluEmail` asynchronně vrátí `null`. |
| <a id="symbol-9dc7afb65013ba68"></a>`SYMBOL-9dc7afb65013ba68` · 236 | `stubUserSettingsDefaults.@when:122`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLluEmail` s libovolným argumentem `any()`. |
| <a id="symbol-c66d4de6d212e6e5"></a>`SYMBOL-c66d4de6d212e6e5` · 236 | `stubUserSettingsDefaults.@thenAnswer:122`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLluEmail` asynchronně skončí bez hodnoty. |
| <a id="symbol-549b232823743dcb"></a>`SYMBOL-549b232823743dcb` · 237 | `stubUserSettingsDefaults.@when:123`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getLluPassword` bez argumentů. |
| <a id="symbol-23f0f248768b79c3"></a>`SYMBOL-23f0f248768b79c3` · 237 | `stubUserSettingsDefaults.@thenAnswer:123`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getLluPassword` asynchronně vrátí `null`. |
| <a id="symbol-51448421fb1ecfb6"></a>`SYMBOL-51448421fb1ecfb6` · 238 | `stubUserSettingsDefaults.@when:124`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setLluPassword` s libovolným argumentem `any()`. |
| <a id="symbol-934b19a72fce85d9"></a>`SYMBOL-934b19a72fce85d9` · 238 | `stubUserSettingsDefaults.@thenAnswer:124`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setLluPassword` asynchronně skončí bez hodnoty. |
| <a id="symbol-4c366a665567e64d"></a>`SYMBOL-4c366a665567e64d` · 239 | `stubUserSettingsDefaults.@when:125`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.clearLluCredentials` bez argumentů. |
| <a id="symbol-5f1403c63e12d0bf"></a>`SYMBOL-5f1403c63e12d0bf` · 239 | `stubUserSettingsDefaults.@thenAnswer:125`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `clearLluCredentials` asynchronně skončí bez hodnoty. |
| <a id="symbol-3d211f68e1a95e78"></a>`SYMBOL-3d211f68e1a95e78` · 240 | `stubUserSettingsDefaults.@when:126`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getConnectionMode` bez argumentů. |
| <a id="symbol-8aab3a19277009f7"></a>`SYMBOL-8aab3a19277009f7` · 240 | `stubUserSettingsDefaults.@thenAnswer:126`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getConnectionMode` asynchronně vrátí řetězec `auto`. |
| <a id="symbol-f78ec9cb094bd145"></a>`SYMBOL-f78ec9cb094bd145` · 241 | `stubUserSettingsDefaults.@when:127`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setConnectionMode` s libovolným argumentem `any()`. |
| <a id="symbol-6b3061a36aefebd4"></a>`SYMBOL-6b3061a36aefebd4` · 241 | `stubUserSettingsDefaults.@thenAnswer:127`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setConnectionMode` asynchronně skončí bez hodnoty. |
| <a id="symbol-ee24c3a4aa17bcd8"></a>`SYMBOL-ee24c3a4aa17bcd8` · 244 | `stubUserSettingsDefaults.@when:128`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getDexcomUsername` bez argumentů. |
| <a id="symbol-6bba9847b43413d9"></a>`SYMBOL-6bba9847b43413d9` · 244 | `stubUserSettingsDefaults.@thenAnswer:128`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getDexcomUsername` asynchronně vrátí `null`. |
| <a id="symbol-88ae6921a7f0dc28"></a>`SYMBOL-88ae6921a7f0dc28` · 245 | `stubUserSettingsDefaults.@when:129`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setDexcomUsername` s libovolným argumentem `any()`. |
| <a id="symbol-0c6b466e292a60ea"></a>`SYMBOL-0c6b466e292a60ea` · 245 | `stubUserSettingsDefaults.@thenAnswer:129`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setDexcomUsername` asynchronně skončí bez hodnoty. |
| <a id="symbol-27c7f10164d8d128"></a>`SYMBOL-27c7f10164d8d128` · 246 | `stubUserSettingsDefaults.@when:130`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getDexcomPassword` bez argumentů. |
| <a id="symbol-943afd2f074a7918"></a>`SYMBOL-943afd2f074a7918` · 246 | `stubUserSettingsDefaults.@thenAnswer:130`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getDexcomPassword` asynchronně vrátí `null`. |
| <a id="symbol-84bd63484fae47b5"></a>`SYMBOL-84bd63484fae47b5` · 247 | `stubUserSettingsDefaults.@when:131`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setDexcomPassword` s libovolným argumentem `any()`. |
| <a id="symbol-1cee2f1fe65c2f24"></a>`SYMBOL-1cee2f1fe65c2f24` · 247 | `stubUserSettingsDefaults.@thenAnswer:131`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setDexcomPassword` asynchronně skončí bez hodnoty. |
| <a id="symbol-947408067e577524"></a>`SYMBOL-947408067e577524` · 248 | `stubUserSettingsDefaults.@when:132`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.getDexcomRegion` bez argumentů. |
| <a id="symbol-0bdc63d1597cb3aa"></a>`SYMBOL-0bdc63d1597cb3aa` · 248 | `stubUserSettingsDefaults.@thenAnswer:132`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `getDexcomRegion` asynchronně vrátí řetězec `ous`. |
| <a id="symbol-9320526fe5c59489"></a>`SYMBOL-9320526fe5c59489` · 249 | `stubUserSettingsDefaults.@when:133`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setDexcomRegion` s libovolným argumentem `any()`. |
| <a id="symbol-51a5deaf2c3ccfca"></a>`SYMBOL-51a5deaf2c3ccfca` · 249 | `stubUserSettingsDefaults.@thenAnswer:133`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setDexcomRegion` asynchronně skončí bez hodnoty. |
| <a id="symbol-f9ad3386ad34133f"></a>`SYMBOL-f9ad3386ad34133f` · 250 | `stubUserSettingsDefaults.@when:134`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.isDexcomConnected` bez argumentů. |
| <a id="symbol-08a0cf81b87a6439"></a>`SYMBOL-08a0cf81b87a6439` · 250 | `stubUserSettingsDefaults.@thenAnswer:134`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `isDexcomConnected` asynchronně vrátí `false`. |
| <a id="symbol-ebbcd91a9b873f95"></a>`SYMBOL-ebbcd91a9b873f95` · 251 | `stubUserSettingsDefaults.@when:135`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.setDexcomConnected` s libovolným argumentem `any()`. |
| <a id="symbol-f069652add72f39d"></a>`SYMBOL-f069652add72f39d` · 251 | `stubUserSettingsDefaults.@thenAnswer:135`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `setDexcomConnected` asynchronně skončí bez hodnoty. |
| <a id="symbol-82cba93306ea046f"></a>`SYMBOL-82cba93306ea046f` · 252 | `stubUserSettingsDefaults.@when:136`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.clearDexcomCredentials` bez argumentů. |
| <a id="symbol-6fd812a1d5abf079"></a>`SYMBOL-6fd812a1d5abf079` · 252 | `stubUserSettingsDefaults.@thenAnswer:136`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `clearDexcomCredentials` asynchronně skončí bez hodnoty. |
| <a id="symbol-40f85be980d5864d"></a>`SYMBOL-40f85be980d5864d` · 257 | `stubUserSettingsDefaults.@when:137`, stub `when` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Zachytí volání `m.migrateLegacyThresholdKeys` bez argumentů. |
| <a id="symbol-023561c02890ff4c"></a>`SYMBOL-023561c02890ff4c` · 257 | `stubUserSettingsDefaults.@thenAnswer:137`, odpověď `thenAnswer` | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Pro stub `migrateLegacyThresholdKeys` asynchronně skončí bez hodnoty. |
| <a id="symbol-57c89fc8a30d0b85"></a>`SYMBOL-57c89fc8a30d0b85` · 255 | `stubUserSettingsDefaults.@when:138`, vyřazená jednotka | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-ea71cf5618a036fb"></a>`SYMBOL-ea71cf5618a036fb` · 255 | `stubUserSettingsDefaults.@thenAnswer:138`, vyřazená jednotka | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-c8ba7eb63a2120bf"></a>`SYMBOL-c8ba7eb63a2120bf` · 260 | `stubUserSettingsDefaults.@when:139`, vyřazená jednotka | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-a391d796c654d97f"></a>`SYMBOL-a391d796c654d97f` · 260 | `stubUserSettingsDefaults.@thenAnswer:139`, vyřazená jednotka | [helper `stubUserSettingsDefaults`](#symbol-04524ca367e2d0dd) | Jméno na HEAD `aae0f183f` neexistuje: commit `5bc4eda02` odebral registraci téhož druhu a čítač má na HEAD méně položek. Poloha platí pro revizi `b5333f1a1`. |
| <a id="symbol-718fa9151a338a24"></a>`SYMBOL-718fa9151a338a24` · 77 | `main.@test:6.@where:1`, filtr `where` | [případ 2.6 `main.@test:6`](#symbol-135bf266adf6cc46) | Ponechá soubory, jejichž cesta končí `.arb` nebo `.dart`. |
| <a id="symbol-01ac6636b2fdc337"></a>`SYMBOL-01ac6636b2fdc337` · 107–118 | `_nalezTykani.@forEach:1`, callback `forEach` | [helper `_nalezTykani`](#symbol-61fe1f95239bb2e8) | Pro každý klíč a text sebere nálezy do seznamu a neprázdný seznam uloží pod klíčem. |
| <a id="symbol-d6e20f598a8f8836"></a>`SYMBOL-d6e20f598a8f8836` · 109 | `_nalezTykani.@forEach:1.@map:1`, převod `map` | [helper `_nalezTykani`](#symbol-61fe1f95239bb2e8) | Ze shody seznamu slov vezme celý shodný text. |
| <a id="symbol-421e674496d2fb8b"></a>`SYMBOL-421e674496d2fb8b` · 112 | `_nalezTykani.@forEach:1.@map:2`, převod `map` | [helper `_nalezTykani`](#symbol-61fe1f95239bb2e8) | Ze shody koncovky druhé osoby vezme celý shodný text. |
| <a id="symbol-d283056a0354ea70"></a>`SYMBOL-d283056a0354ea70` · 113 | `_nalezTykani.@forEach:1.@where:1`, filtr `where` | [helper `_nalezTykani`](#symbol-61fe1f95239bb2e8) | Vyřadí slova, která malými písmeny patří mezi výjimky `_vyjimky2os` daného jazyka. |
| <a id="symbol-7ffb6ee13e4ebe6e"></a>`SYMBOL-7ffb6ee13e4ebe6e` · 124–131 | `_nalezRodu.@forEach:1`, callback `forEach` | [helper `_nalezRodu`](#symbol-2d1eca8128c3a365) | Klíče z `_prvniOsoba` přeskočí; jinak sebere shody výrazů `_rodVZavorce` a `_jsteMuzsky` a neprázdný seznam uloží pod klíčem. |
| <a id="symbol-8c1ac5f3550ead1e"></a>`SYMBOL-8c1ac5f3550ead1e` · 127 | `_nalezRodu.@forEach:1.@map:1`, převod `map` | [helper `_nalezRodu`](#symbol-2d1eca8128c3a365) | Ze shody rodu v závorce vezme celý shodný text. |
| <a id="symbol-7fed422d7bede40b"></a>`SYMBOL-7fed422d7bede40b` · 128 | `_nalezRodu.@forEach:1.@map:2`, převod `map` | [helper `_nalezRodu`](#symbol-2d1eca8128c3a365) | Ze shody `_jsteMuzsky` vezme celý shodný text. |
| <a id="symbol-de954e95676a3ddf"></a>`SYMBOL-de954e95676a3ddf` · 253 | `main.@group:3.@testWidgets:1.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [případ 3.10 `main.@group:3.@testWidgets:1`](#symbol-fba96ca0b91e3f4f) | Vybere widget, pro který [`main.@group:3.stejnyText`](#symbol-b5aa110a9236d47d) s `When did you measure?` vrátí `true`. |
| <a id="symbol-51f4065245fedb2b"></a>`SYMBOL-51f4065245fedb2b` · 262 | `main.@group:3.@testWidgets:1.@byWidgetPredicate:2`, predikát `byWidgetPredicate` | [případ 3.10 `main.@group:3.@testWidgets:1`](#symbol-fba96ca0b91e3f4f) | Vybere widget, pro který [`main.@group:3.stejnyText`](#symbol-b5aa110a9236d47d) s `At what time?` vrátí `true`. |
| <a id="symbol-3cc72b73405e3c89"></a>`SYMBOL-3cc72b73405e3c89` · 205 | `main.@group:3.pumpPage.@builder:1`, builder trasy | [helper `main.@group:3.pumpPage`](#symbol-f029f001164ef583) | Vrátí `const MyDataPage()`. |
| <a id="symbol-19e15621e76b9d64"></a>`SYMBOL-19e15621e76b9d64` · 208 | `main.@group:3.pumpPage.@builder:2`, builder trasy | [helper `main.@group:3.pumpPage`](#symbol-f029f001164ef583) | Vrátí `Scaffold` s textem `LOGIN`. |
| <a id="symbol-14dff0e9154058a5"></a>`SYMBOL-14dff0e9154058a5` · 212–214 | `main.@group:3.pumpPage.@addListener:1`, posluchač `addListener` | [helper `main.@group:3.pumpPage`](#symbol-f029f001164ef583) | Zapíše aktuální URI routeru do `currentRoute`. |
| <a id="symbol-3347b751581e3a82"></a>`SYMBOL-3347b751581e3a82` · 337 | `main.@group:3.@testWidgets:4.@now:1`, parametr `now` | [případ 5.19 `main.@group:3.@testWidgets:4`](#symbol-a232785356a95711) | Vrátí pevný čas `ted`. |
| <a id="symbol-385e0968d0ed3828"></a>`SYMBOL-385e0968d0ed3828` · 360 | `main.@group:3.@testWidgets:4.@now:2`, parametr `now` | [případ 5.19 `main.@group:3.@testWidgets:4`](#symbol-a232785356a95711) | Vrátí `ted` posunutý o 1 h. |
| <a id="symbol-c363cd7886273428"></a>`SYMBOL-c363cd7886273428` · 370 | `main.@group:3.@testWidgets:4.@now:3`, parametr `now` | [případ 5.19 `main.@group:3.@testWidgets:4`](#symbol-a232785356a95711) | Vrátí `ted` posunutý o 25 h. |
| <a id="symbol-ee9bb9fd29bd31a6"></a>`SYMBOL-ee9bb9fd29bd31a6` · 381 | `main.@group:3.@testWidgets:5.@openUrl:1`, parametr `openUrl` | [případ 5.20 `main.@group:3.@testWidgets:5`](#symbol-716c31dd8cb51d55) | Přidá otevřenou adresu do seznamu `otevreno`. |
| <a id="symbol-7cac4813a02e8779"></a>`SYMBOL-7cac4813a02e8779` · 400 | `main.@group:3.@testWidgets:6.@openUrl:1`, parametr `openUrl` | [případ 5.21 `main.@group:3.@testWidgets:6`](#symbol-16f404ebc5875d53) | Vyhodí `StateError` místo otevření prohlížeče. |
| <a id="symbol-6c59980ba0aaae9a"></a>`SYMBOL-6c59980ba0aaae9a` · 416 | `main.@group:3.@testWidgets:7.@prefs:1`, parametr `prefs` | [případ 5.22 `main.@group:3.@testWidgets:7`](#symbol-32ce5d01414d7256) | Vyhodí `StateError` místo úložiště. |
| <a id="symbol-3f8ef8b4a8719925"></a>`SYMBOL-3f8ef8b4a8719925` · 469 | `main.@group:4.@testWidgets:1.@openUrl:1`, parametr `openUrl` | [případ 5.24 `main.@group:4.@testWidgets:1`](#symbol-92a79cb41a576eb9) | Přidá otevřenou adresu do seznamu `otevreno`. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „žádné“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje lokalizace a zdroj obrazovky jen textovou přítomností nebo nepřítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky o stavu před opravou („Dnes padá“, „dřív“) a o rozhodnutích majitele jsou historické poznámky, ne výsledek této reference.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 2, 3 a 5 se liší od zmrazeného pinu; posunuté rozsahy mají jen moduly 2 a 3 (zmrazený rozsah je u dotčených identit uveden jako historie). Přiřazení všech 396 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: lokalizace `lib/l10n/app_*.arb` a vygenerované soubory `lib/l10n`, `lib/presentation/pages/cgm/manual_glucose_entry_page.dart` a pomocný modul `test/_otisky_majitele.dart`. Produkční moduly (`UserSettingsService`, obrazovka Moje data, brána verzí a widgety oznámení) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Nečetly se ani jiné testové soubory, které sdílenou atrapu používají. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
