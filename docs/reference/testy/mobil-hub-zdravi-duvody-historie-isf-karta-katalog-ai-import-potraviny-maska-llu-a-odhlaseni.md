# Testy mobilu: zdravotní hub, důvody nenabídnutí historie, ISF na kartě návrhu, katalog s AI a import, karta potraviny, maska e-mailu LibreLinkUp a odhlášení

**Vlastník oblasti:** vývoj / testy mobilních obrazovek: rozcestník Zdraví a wearables, čitelnost a texty důvodů, proč se dávka z historie nenabízí, ISF, strop aktivního inzulinu a trend na kartě návrhu, potvrzení hodnot od AI a import katalogu, vyhledání potraviny a karta potraviny, podtitulek účtu LibreLinkUp a potvrzení odhlášení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `llu_email_maskovani_2026_09_26_test.dart` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/health/health_hub_page_test.dart` | `064917792cc479b55d9b6fcc86cb949615222039d1ac8a1d9a7bfb609490f505` | 106 |
| `mobile/test/presentation/historie_duvod_citelnost_f1_1_2026_10_07_test.dart` | `92e584596d9fdd439459051d4472671181b9b3152a215201b353c0396808397f` | 220 |
| `mobile/test/presentation/historie_nenabidnuti_u2_1_2026_10_07_test.dart` | `38eaf56deb55542d27b6996a89ecb0b1bf45b0dc1c639fec651cc65fce4e7b46` | 363 |
| `mobile/test/presentation/isf_karta_2026_09_2x_test.dart` | `eefd6b2b7d404bd26d235125e9f45285693184047f3f388bdaf06ac76abb3941` | 1160 |
| `mobile/test/presentation/katalog_ai_zdroj_2026_10_12_test.dart` | `8521cbefa5f7376624c26194f3d8e81baa70f54040eed4b9a36eb5894b0d7497` | 672 |
| `mobile/test/presentation/katalog_import_odhad_2026_10_11_test.dart` | `8feaf72793f8b3774c1e7260ec19803b61ef40e7376bbfdb36fd6a2f47561574` | 123 |
| `mobile/test/presentation/katalog_import_stranka_2026_09_29_test.dart` | `a8629823adae72249cdf91d290a4321045c63389ebc3ea43aa2e83b60354200a` | 381 |
| `mobile/test/presentation/katalog_karta_2026_09_2x_test.dart` | `e6dda5e9e3d01c3c609b1ffbdc39a1b768bfffb8bc6fb51f2c606bdbbcdfe437` | 908 |
| `mobile/test/presentation/llu_email_maskovani_2026_09_26_test.dart` | `b0146b0ceb2dbc8e85af410950a345586cd327d89c49e036a837e4791c478f30` | 65 |
| `mobile/test/presentation/logout_confirm_dialog_test.dart` | `a20389233da192d40f32990de59cb02dc91fd825f2dc657a71d6e3a5f4b84a05` | 157 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Karta návrhu](../mobile/karta-navrhu.md) · [Řízení kalkulačky](../mobile/kalkulacka-rizeni.md) · [Kontrakt kalkulačky](../mobile/kalkulacka-mobilni-kontrakt.md) · [Historie jídla](../mobile/historie-jidla.md) · [Dialog nesouhlasu ISF](../mobile/isf-nesouhlas-dialog.md) · [Původ AI](../mobile/puvod-ai-jidla.md) · [Import](../mobile/import-obrazovka.md) · [Formát katalogu](../mobile/katalog-format.md) · [Skener potravin](../mobile/skener-potravin.md) · [Karta potraviny](../mobile/karta-potraviny.md) · [Zdraví](../mobile/zdravi-hub.md) · [Stránka Libre](../mobile/libre-senzor-stranka.md) · [Menu](../mobile/menu-rozcestnik.md)

Deset mobilních testových modulů hlídá rozcestník Zdraví a wearables po úklidu starého napojení Garmin, čitelnost a obsah boxu s důvodem, proč se dávka „Z historie“ nenabízí, kontrakt a zobrazení ISF, nesouhlasu ručního a vypočteného ISF, týdenní změny, stropu aktivního inzulinu a úspěšnosti na kartě návrhu, vstupní trend a aktuální glykémii pro kalkulačku, potvrzení a úpravy položek katalogu od AI, import katalogu z AI a jeho náhled, vyhledání potraviny podle kódu s mezipamětí, upozornění na sacharidy včetně vlákniny, předvýběr záložky, masku e-mailu účtu LibreLinkUp v podtitulku a potvrzení odhlášení. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o e-mailu účtu LibreLinkUp

Žádný z testů nedokládá ochranu soukromí obecně. S osobním údajem souvisí jen modul 9: podtitulek přihlášeného účtu LibreLinkUp nad čistou funkcí a textová kontrola zdroje stránky:

- [Modul 9, případ 9.1](#symbol-6d88838cab7bd007): podtitulek se syntetickým e-mailem je přesně maska a neobsahuje celý e-mail, jméno před `@` ani název domény.
- [Modul 9, případ 9.2](#symbol-b69cb284302cbb7c): krátký e-mail i text bez `@` dají jen masku s hvězdičkami.
- [Modul 9, případ 9.3](#symbol-a52fdba4f7bd2787): podtitulek používá výstup `maskLluEmail` pro tentýž e-mail.
- [Modul 9, případ 9.4](#symbol-d4e31aada9bf1629): zdroj stránky po vynechání celých řádků komentářů volá `lluPripojenoPodtitulek(` a neobsahuje `${state.lluEmail}` (textová kontrola zdroje, s mezí uvedenou u helperu).

Ostatní moduly soukromí neověřují; patří sem jako testy mobilních obrazovek téže dávky. Testy masky zkoušejí jen vybrané tvary e-mailu; jiné tvary nedokládají. Syntetické e-maily a jméno z testů se na stránce, v registru ani v doprovodné evidenci neopisují; evidence je drží jen jako otisk SHA-256.

V souborech je 345 evidovaných identit: 132 terminálních test cases, 65 vlastních pomocných definic (atrapy a dvojníci API, výběru souboru a autentizace s konstruktory a metodami, funkce modulů, getter nejvyšší úrovně a lokální funkce `main`, skupin a případů), 51 registračních kořenů (mobilní `main`, jejich skupiny, `setUp`, `setUpAll` a `tearDown`) a 97 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Dávky inzulinu, IOB a strop aktivního inzulinu jsou v U, glykémie v mmol/l, sacharidy, vláknina a porce v g (u potravin na 100 g), energie v kcal, úspěšnost v procentech nebo jako podíl, čas v minutách nebo milisekundách podle testu. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí. Vazby na výpočetní karty:

- [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) — převod odpovědi kalkulačky a texty ISF, stropu a historie (modul 3, případy 12–14; modul 4, případy 1–19).
- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — aktuální glykémie a trend, které Cubit posílá serverové kalkulačce (modul 4, případy 24–28).
- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — zobrazení karty návrhu: box s důvodem, řádky ISF a stropu, upozornění na vlákninu a předvýběr záložky (modul 2, případy 2–4; modul 3, případy 15–18; modul 4, případy 9–19; modul 8, případy 14–24).
- [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md) — náhled importu katalogu: přijetí položky, duplicity a upozornění (modul 5, případy 14–16; modul 6, případ 1; modul 7, případy 1 a 5).
- [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md) — zda potvrzení nebo změna výživy ruší původ AI (modul 5, případy 1–11 a 17–19).
- [CALC-MOBILE-NUTRITION-SNAPSHOT-DAY](../../technika/vyziva-mobilni-jadro.md) — sacharidy porce na kartě potraviny přes `PublicFood.macrosForPortion` (modul 8, případy 10 a 34).

Ostatní případy (rozcestník zdraví, kontrast barev, texty důvodů jako čistá funkce, hlídač dialogu nesouhlasu, nápověda, parametry importu, štítek AI v rychlém přidání, vyhledání potraviny, mezipaměť, další případy karty potraviny, úspěšnost v katalogu, příznaky potraviny, maska e-mailu a odhlášení) vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a hlavičky testů uvádějí záměr a historii změn; jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `health_hub_page_test.dart`

**Zdroj:** `mobile/test/presentation/health/health_hub_page_test.dart`

Případy vykreslí obrazovku [`HealthHubPage`](../mobile/zdravi-hub.md#symbol-7bff325416e5fad5) s českými překlady přes lokální funkci [`main.pumpHub`](#symbol-774b15c99500284f) a hledají na ní texty a ikony. Doc komentář na ř. 7–20 je formálně připojený k `main`: popisuje úklid starého napojení Garmin přes token (řádek, který podle komentáře hlásil platnost tokenu, ačkoli ho widget nepoužíval) a záměr, aby párování hodinek a zbytek rozcestníku zůstaly. Komentář v [`main.pumpHub`](#symbol-774b15c99500284f) (ř. 35–47) vysvětluje, proč test od září staví `MaterialApp` s překlady; jde o historii a zdůvodnění autora testu. Případy nic neukládají ani nevolají síť; obrazovka se jen vykreslí.

### Dohledatelné test cases

<a id="symbol-d61d29842e923f7a"></a>
#### 1.1 Rozcestník už nenabízí řádek starého widgetu Garmin s tokenem

**ID:** `SYMBOL-d61d29842e923f7a` · **Volání `testWidgets`:** ř. 61 · **Callback:** `62–67` · **Původní název:** `⛔ hub UŽ NENABÍZÍ „Garmin — starý widget (token)"`

**Příprava:** Obrazovka vykreslená přes [`main.pumpHub`](#symbol-774b15c99500284f).

**Požadovaný assert contract:** Text `Garmin — starý widget (token)` ani podtitulek `Jen pro hodinky s widgetem před v2` se na obrazovce nenajde.

**Meze:** Kontroluje se jen nepřítomnost těchto přesných textů; jinou cestu k tokenu (například jiný popisek) případ nepokrývá. Vazba: rozcestník Zdraví a wearables nemá vlastní CALC kartu; případ ověřuje jen přítomnost nebo nepřítomnost textů a ikon na obrazovce.

<a id="symbol-ccf9ff4aefcee77d"></a>
#### 1.2 Na rozcestníku není ikona klíče, která na starý řádek vedla

**ID:** `SYMBOL-ccf9ff4aefcee77d` · **Volání `testWidgets`:** ř. 69 · **Callback:** `70–74` · **Původní název:** `⛔ v hubu není ani ikona klíče, která na past vedla`

**Příprava:** Obrazovka vykreslená přes [`main.pumpHub`](#symbol-774b15c99500284f).

**Požadovaný assert contract:** Ikona `Icons.vpn_key_outlined` se nenajde.

**Meze:** Jen tato jedna ikona; jiné ikony nebo texty se v tomto případu nekontrolují. Vazba: rozcestník Zdraví a wearables nemá vlastní CALC kartu; případ ověřuje jen přítomnost nebo nepřítomnost textů a ikon na obrazovce.

<a id="symbol-9930edefd07197bc"></a>
#### 1.3 Párování hodinek Garmin přes kód na rozcestníku zůstalo

**ID:** `SYMBOL-9930edefd07197bc` · **Volání `testWidgets`:** ř. 78 · **Callback:** `79–85` · **Původní název:** `⭐ správná cesta k hodinkám (párovací kód) v hubu zůstala`

**Příprava:** Obrazovka vykreslená přes [`main.pumpHub`](#symbol-774b15c99500284f).

**Požadovaný assert contract:** Text `Připojit hodinky Garmin` a popisek `Opište kód z displeje hodinek` se najdou každý právě jednou.

**Meze:** Klepnutí ani samotné párování se nezkouší; komentář ř. 83 (kód vydávají hodinky) je zdůvodnění autora testu. Vazba: rozcestník Zdraví a wearables nemá vlastní CALC kartu; případ ověřuje jen přítomnost nebo nepřítomnost textů a ikon na obrazovce.

<a id="symbol-793a712079fd3ceb"></a>
#### 1.4 Zbytek rozcestníku se úklidem nerozbil

**ID:** `SYMBOL-793a712079fd3ceb` · **Volání `testWidgets`:** ř. 87 · **Callback:** `87–96` · **Původní název:** `⭐ zbytek hubu se úklidem nerozbil`

**Příprava:** Obrazovka vykreslená přes [`main.pumpHub`](#symbol-774b15c99500284f).

**Požadovaný assert contract:** Každý z textů `Přehled dat (kroky, spánek, tep…)`, `Zdroje dat – priorita`, `Oura Ring`, `Health Connect` a `Další zařízení (brzy)` se najde právě jednou.

**Meze:** Komentář ř. 94 uvádí, že na zašedlou položku nejde klepnout; případ to nekontroluje, ověřuje jen přítomnost textu. Vazba: rozcestník Zdraví a wearables nemá vlastní CALC kartu; případ ověřuje jen přítomnost nebo nepřítomnost textů a ikon na obrazovce.

<a id="symbol-5ad6854ac655690c"></a>
#### 1.5 Na rozcestníku zbyla jediná ikona hodinek a jediná ikona Health Connect

**ID:** `SYMBOL-5ad6854ac655690c` · **Volání `testWidgets`:** ř. 98 · **Callback:** `99–105` · **Původní název:** `v sekci „Připojená zařízení" zbyly PRÁVĚ DVĚ Garmin/HC položky`

**Příprava:** Obrazovka vykreslená přes [`main.pumpHub`](#symbol-774b15c99500284f).

**Požadovaný assert contract:** Ikona `Icons.watch_outlined` i ikona `Icons.health_and_safety_outlined` se najdou každá právě jednou.

**Meze:** Název mluví o sekci „Připojená zařízení“; případ hledá ikony na celé obrazovce, ne jen v sekci, a texty položek nekontroluje. Vazba: rozcestník Zdraví a wearables nemá vlastní CALC kartu; případ ověřuje jen přítomnost nebo nepřítomnost textů a ikon na obrazovce.

### Vlastní pomocné definice a registrace

<a id="symbol-5eba82612528c14e"></a>
#### `main`

**ID:** `SYMBOL-5eba82612528c14e` · **Umístění:** `7–106` · **Role:** registrační kořen

Doc komentář na ř. 7–20, deklarace na ř. 21: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 5 případů na nejvyšší úrovni a definuje lokální funkci [`main.pumpHub`](#symbol-774b15c99500284f); volajícím je testovací framework.

<a id="symbol-774b15c99500284f"></a>
#### `main.pumpHub`

**ID:** `SYMBOL-774b15c99500284f` · **Umístění:** `27–57` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-5eba82612528c14e)

Lokální funkce `main`: nastaví fyzickou plochu 1200 × 2600 při poměru pixelů 2.0 a v `addTearDown` ji vrátí; vykreslí `MaterialApp` s českým locale, delegáty překladů a obrazovkou `HealthHubPage` a jednou zavolá `pump`. Komentář před deklarací (ř. 24–26) zdůvodňuje větší plochu, komentář ř. 35–47 nutnost překladů. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

## Modul 2: `historie_duvod_citelnost_f1_1_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/historie_duvod_citelnost_f1_1_2026_10_07_test.dart`

Případy ověřují čitelnost boxu s důvodem, proč se dávka „Z historie“ nenabízí (klíč `bolus_historie_duvod`), na kartě [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804). Karta dostane stav z [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) nad databází v paměti s jedním čerstvým měřením 6.0 mmol/l a nad atrapou API, která vždy vrátí návrh z [`_navrh`](#symbol-30799104cae0b729) (6.0 U z gramů, historie informativní). Kontrast se počítá vlastní funkcí [`_kontrast`](#symbol-49100630ffd0eb4b) podle relativní svítivosti. Hlavička ř. 1–13 popisuje příčinu nečitelnosti v tmavém režimu a stav před opravou F1-1; to je historie, ne výsledek této reference. Výpočet dávky test nemění: hlídá jen, že karta dál ukazuje `6.0 U`.

### Dohledatelné test cases

<a id="symbol-57c58368cd668974"></a>
#### 2.1 Záporná kontrola: dřívější šedá #212121 je na tmavé kartě nečitelná

**ID:** `SYMBOL-57c58368cd668974` · **Volání `test`:** ř. 192 · **Callback:** `193–201` · **Původní název:** `záporná kontrola: dřívější šedá #212121 na tmavé kartě je nečitelná (_2026_10_07)`

**Příprava:** Tmavé téma [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4); pozadí boxu = `Colors.blueGrey` s alfou 0.10 smíchaná přes `colorScheme.surface` tohoto tématu.

**Požadovaný assert contract:** Kontrast [`_kontrast`](#symbol-49100630ffd0eb4b) mezi `Colors.grey.shade900` a tímto pozadím je menší než 1.5.

**Meze:** Karta se nevykresluje; případ dokládá jen, že dřívější barva by na tomto pozadí neprošla. Komentář ř. 194 je historická poznámka. Vazba: kontrast barev nemá CALC kartu; případ počítá jen poměr svítivosti zadaných barev, ne dávku.

<a id="symbol-fbc4c8f519412e47"></a>
#### 2.2 Tmavé téma aplikace: text důvodu je čitelný (kontrast ≥ 4,5)

**ID:** `SYMBOL-fbc4c8f519412e47` · **Volání `testWidgets`:** ř. 203 · **Callback:** `204–206` · **Původní název:** `tmavé téma appky ⇒ text důvodu je čitelný, kontrast ≥ 4,5 (_2026_10_07)`

**Příprava:** Ověření [`main.overCitelnost`](#symbol-b786cbb7b9505b61) s tématem [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4).

**Požadovaný assert contract:** Platí kontrakt helperu: stav `BolusCalcReady`, box s klíčem `bolus_historie_duvod` je právě jeden, má aspoň jeden text, spojený text obsahuje `jen 2 z 3`, každý text má barvu a její kontrast proti pozadí boxu přes povrch tématu i přes pozadí `Scaffold` je aspoň 4.5; text `6.0 U` je právě jednou.

**Meze:** Pozadí karty se bere z `colorScheme.surface` tématu, ne z vykresleného rodiče; skutečný telefon ani jiné velikosti písma se nezkouší. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-128ed19f95f43205"></a>
#### 2.3 Světlé téma Material 3: text důvodu je čitelný (kontrast ≥ 4,5)

**ID:** `SYMBOL-128ed19f95f43205` · **Volání `testWidgets`:** ř. 208 · **Callback:** `209–214` · **Původní název:** `světlé téma ⇒ text důvodu je čitelný, kontrast ≥ 4,5 (_2026_10_07)`

**Příprava:** Ověření [`main.overCitelnost`](#symbol-b786cbb7b9505b61) s `ThemeData` se světlým jasem a `useMaterial3: true`.

**Požadovaný assert contract:** Platí stejný kontrakt helperu jako v případu 2.2, jen pro toto světlé téma.

**Meze:** Jde o obecné světlé téma Flutteru, ne o téma aplikace. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-073861423cdca7fa"></a>
#### 2.4 Světlý režim aplikace je čitelný

**ID:** `SYMBOL-073861423cdca7fa` · **Volání `testWidgets`:** ř. 216 · **Callback:** `217–219` · **Původní název:** `„Světlý" režim appky (dnes vrací tmavé téma) ⇒ čitelný (_2026_10_07)`

**Příprava:** Ověření [`main.overCitelnost`](#symbol-b786cbb7b9505b61) s tématem [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6).

**Požadovaný assert contract:** Platí stejný kontrakt helperu jako v případu 2.2, pro téma `AppTheme.light()`.

**Meze:** Že světlý režim aplikace „dnes“ vrací tmavé téma, uvádí jen název ze 7. 10. 2026; je to historie. Současné `AppTheme.light()` staví světlé barvy `GbColors.light` (`mobile/lib/core/theme/app_theme.dart` ř. 42–43, `gb_colors.dart` ř. 147–148); platí kód. Případ téma nekontroluje, jen kontrast. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

### Vlastní pomocné definice a registrace

<a id="symbol-8a0665961d022038"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-8a0665961d022038` · **Umístění:** `28` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používají ho registrace [`main`](#symbol-93c42573f232d442), [`main.@setUp:1`](#symbol-e6fdf73d3ce77525).

<a id="symbol-49100630ffd0eb4b"></a>
#### `_kontrast`

**ID:** `SYMBOL-49100630ffd0eb4b` · **Umístění:** `30–36` · **Role:** pomocná definice

Vrátí kontrastní poměr zadaných barev podle relativní svítivosti: (světlejší + 0.05) / (tmavší + 0.05). Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 2.1); dále helper [`main.overCitelnost`](#symbol-b786cbb7b9505b61).

<a id="symbol-30799104cae0b729"></a>
#### `_navrh`

**ID:** `SYMBOL-30799104cae0b729` · **Umístění:** `38–72` · **Role:** pomocná definice

Vrátí odpověď serveru jako mapu: návrh 7 s dávkou 6.0 U, nízkou jistotou a hlavním zdrojem `icr` (návrh z gramů 6.0 U), historii 9.0 U ze 2 podání jako informativní s prahem 3 a pole `historie_nabidka` s 3 podáními celkem, 1 nelze posoudit, 2 započtenými a `nabizi_se` ne; vznik teď, platnost 15 minut. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-e6fdf73d3ce77525).

<a id="symbol-93c42573f232d442"></a>
#### `main`

**ID:** `SYMBOL-93c42573f232d442` · **Umístění:** `74–220` · **Role:** registrační kořen

Registrační kořen: deklaruje pozdě nastavovanou databázi `db` a atrapu `api`. Lokální `void main()` registruje `setUp`, `tearDown` a 4 případy na nejvyšší úrovni a definuje lokální funkce [`main.pumpCard`](#symbol-43cfad204bca1d60), [`main.overCitelnost`](#symbol-b786cbb7b9505b61); volajícím je testovací framework.

<a id="symbol-e6fdf73d3ce77525"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-e6fdf73d3ce77525` · **Volání:** ř. 78 · **Umístění:** `78–110` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, databáze Drift v paměti, nová [`MockBolusApi`](#symbol-8a0665961d022038) s předpisem, že `suggest` s libovolnými pojmenovanými argumenty vrátí `BolusSuggestionResponse.fromJson` z [`_navrh`](#symbol-30799104cae0b729); reset `GetIt`, registrace databáze a vložení měření 6.0 mmol/l ze zdroje `dexcom_share` před 2 minutami.

<a id="symbol-20d9c13af28d3cb6"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-20d9c13af28d3cb6` · **Volání:** ř. 112 · **Umístění:** `112–115` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-43cfad204bca1d60"></a>
#### `main.pumpCard`

**ID:** `SYMBOL-43cfad204bca1d60` · **Umístění:** `117–150` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-93c42573f232d442)

Lokální funkce `main`: vytvoří `BolusCalculatorCubit` s atrapou API a DAO databáze, mimo falešný čas načte návrh pro jídlo 1, porci 100 a 60 g sacharidů, vykreslí `MaterialApp` se zadaným tématem a kartou `MealInsightCard` (jídlo `Burrito`, porce 100 g, prázdné akce potvrzení a zrušení), zavolá `pump` a ještě `pump` o 50 ms a vrátí Cubit. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používá ho helper [`main.overCitelnost`](#symbol-b786cbb7b9505b61).

<a id="symbol-b786cbb7b9505b61"></a>
#### `main.overCitelnost`

**ID:** `SYMBOL-b786cbb7b9505b61` · **Umístění:** `155–190` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-93c42573f232d442)

Lokální funkce `main` (doc komentář na ř. 152–154 před deklarací): přes [`main.pumpCard`](#symbol-43cfad204bca1d60) vykreslí kartu, ověří stav `BolusCalcReady` a právě jeden box `bolus_historie_duvod`, z dekorace boxu vezme barvu a smíchá ji přes `colorScheme.surface` i `scaffoldBackgroundColor` tématu; texty boxu nesmí být prázdné, spojené musí obsahovat `jen 2 z 3` a u textů boxu nesmí chybět barva ani kontrast [`_kontrast`](#symbol-49100630ffd0eb4b) pod 4.5 proti pozadí přes povrch i přes `Scaffold`. Nakonec ověří právě jeden text `6.0 U` a zavře Cubit. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 2.2, 2.3, 2.4).

## Modul 3: `historie_nenabidnuti_u2_1_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/historie_nenabidnuti_u2_1_2026_10_07_test.dart`

Případy ověřují, že aplikace řekne, proč se dávka „Z historie“ nenabízí: čistou funkci [`duvodyNenabidnutiHistorie`](../mobile/historie-jidla.md#symbol-635706f96584a8c5) (přes helper [`_duvody`](#symbol-ab1e09971a2e39a8) s českými, anglickými a slovenskými texty), čtení pole `historie_nabidka` v [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) a box s důvodem na kartě [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804). Pole serveru skládá helper [`_pole`](#symbol-a45d898dc7a989df). Hlavička ř. 1–11 popisuje záměr U2-1 C a stav před opravou; to je historie, ne výsledek této reference. Podle hlavičky se výpočet dávky ani práh 3 podání nemění; případy karty to hlídají jen tím, že karta ukazuje dávku ze serveru `6.0 U`.

### Dohledatelné test cases

<a id="symbol-60a8143607be08c4"></a>
#### 3.1 Čeká na vyhodnocení: seznam má řádek „Čeká na vyhodnocení: 1“

**ID:** `SYMBOL-60a8143607be08c4` · **Volání `test`:** ř. 78 · **Callback:** `79–85` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `čeká na vyhodnocení ⇒ řádek „Čeká na vyhodnocení: 1" (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 2 započtenými, 3 celkem a 1 čekajícím.

**Požadovaný assert contract:** První řádek obsahuje `jen 2 z 3`; seznam obsahuje text `historieDuvodCeka(1)`; spojený text obsahuje `Čeká na vyhodnocení: 1`; poslední řádek je `historieDuvodPribude(3)`.

**Meze:** Jen čeština; přesné znění hlavičky se nekontroluje, jen podřetězec. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-fe93ac7091bfeae2"></a>
#### 3.2 Nelze posoudit (mezera v CGM): řádek s důvodem

**ID:** `SYMBOL-fe93ac7091bfeae2` · **Volání `test`:** ř. 87 · **Callback:** `87–91` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `nelze posoudit (mezera CGM) ⇒ řádek s důvodem (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 1 započteným, 3 celkem a 2 nelze posoudit.

**Požadovaný assert contract:** Spojený text obsahuje `Nelze posoudit: 2` a `mezera v CGM`.

**Meze:** Pořadí řádků se nekontroluje. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-911e53ff9fde8af5"></a>
#### 3.3 Jen 2 z 3 bez dalších důvodů: hlavička a věta, že se historie nabídne sama

**ID:** `SYMBOL-911e53ff9fde8af5` · **Volání `test`:** ř. 93 · **Callback:** `94–97` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `jen 2 z 3 bez dalších důvodů ⇒ hlavička + „nabídne se samo" (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 2 započtenými a 2 celkem.

**Požadovaný assert contract:** Seznam je přesně `historieNenabiziSe(2, 3)` a `historieDuvodPribude(3)`.

**Meze:** Jen tento počet podání. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-727159421de25ce8"></a>
#### 3.4 Chybí vlastní dávka, sdílený bolus, neúspěch a jiná skupina IOB

**ID:** `SYMBOL-727159421de25ce8` · **Volání `test`:** ř. 99 · **Callback:** `100–115` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `chybí vlastní dávka + sdílený bolus + neúspěch + jiná skupina IOB (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 0 započtenými, 6 celkem, 1 neúspěchem, 1 sdíleným bolusem, 2 bez vlastní dávky a 2 s jiným množstvím aktivního inzulinu.

**Požadovaný assert contract:** Spojený text obsahuje `Bez vlastní dávky: 2`, `Sdílený bolus: 1`, `Neúspěšné: 1` a `Jiné množství aktivního inzulinu: 2`; první řádek obsahuje `jen 0 z 3`.

**Meze:** Počty v polích jsou dané helperem; pravidla, podle kterých server podání zařazuje, případ nezkouší. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-0b0f65a79bc0c6a7"></a>
#### 3.5 Žádný záznam: seznam to řekne, není prázdný

**ID:** `SYMBOL-0b0f65a79bc0c6a7` · **Volání `test`:** ř. 117 · **Callback:** `117–120` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `žádný záznam ⇒ řekne to (ne prázdno) (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 0 započtenými a 0 celkem.

**Požadovaný assert contract:** Seznam obsahuje text `historieDuvodZadnyZaznam`.

**Meze:** Ostatní řádky seznamu se nekontrolují. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-11134fdd9c5a1d8c"></a>
#### 3.6 Starší server bez pole: „nevíme, server důvod neposílá“

**ID:** `SYMBOL-11134fdd9c5a1d8c` · **Volání `test`:** ř. 122 · **Callback:** `123–127` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `starší server bez pole ⇒ „nevíme — server důvod neposílá" (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) bez pole, `poslano` ne, 2 započtená.

**Požadovaný assert contract:** Seznam je přesně `historieDuvodServerNeposila(2, 3)` a jeho jediný řádek obsahuje `server důvod neposílá`.

**Meze:** Jen čeština. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-13efe4f8141892b6"></a>
#### 3.7 Server pole poslal jako null: „teď nevíme“

**ID:** `SYMBOL-13efe4f8141892b6` · **Volání `test`:** ř. 129 · **Callback:** `129–132` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `server pole poslal jako null ⇒ „teď nevíme" (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) bez pole, `poslano` ano, 1 započtené.

**Požadovaný assert contract:** Seznam je přesně `historieDuvodNespocitano(1, 3)`.

**Meze:** Znění textu se nekontroluje, jen shoda s překladem. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-0e6b2f5a9bd55c5d"></a>
#### 3.8 Jídlo bez serverového id: vědomě nenabízíme

**ID:** `SYMBOL-0e6b2f5a9bd55c5d` · **Volání `test`:** ř. 134 · **Callback:** `134–138` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `jídlo bez serverového id ⇒ vědomě nenabízíme proč (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) jednou bez pole s `mealId` 0 a `poslano` ne, podruhé nad [`_pole`](#symbol-a45d898dc7a989df) s příznakem chybějícího id jídla.

**Požadovaný assert contract:** V každém z volání je seznam přesně `historieDuvodBezMealId`.

**Meze:** Jen tyto vstupy. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-f7a2be518027d96e"></a>
#### 3.9 Historie se nabízí (aspoň 3 podání): žádný box

**ID:** `SYMBOL-f7a2be518027d96e` · **Volání `test`:** ř. 140 · **Callback:** `140–143` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `historie se nabízí (≥ 3) ⇒ žádný box (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) nad [`_pole`](#symbol-a45d898dc7a989df) s 3 započtenými a 3 celkem; [`_duvody`](#symbol-ab1e09971a2e39a8) bez pole, `poslano` ne, 4 započtená.

**Požadovaný assert contract:** Každý z výsledků je `null`.

**Meze:** Hranice přesně 3 se zkouší jen s polem; bez pole se zkouší 4. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-1c48ddeaf7d7f0ee"></a>
#### 3.10 Návrh skončil z jiného důvodu (započteno null): žádný box

**ID:** `SYMBOL-1c48ddeaf7d7f0ee` · **Volání `test`:** ř. 145 · **Callback:** `146–149` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `návrh skončil z jiného důvodu (zapocteno null) ⇒ žádný box — vysvětluje zpráva návrhu (_2026_10_07)`

**Příprava:** [`_pole`](#symbol-a45d898dc7a989df) s výchozími hodnotami, v němž se `zapocteno` přepíše na `null`; [`_duvody`](#symbol-ab1e09971a2e39a8) nad ním.

**Požadovaný assert contract:** Výsledek je `null`.

**Meze:** Že důvod vysvětluje zpráva návrhu, je jen v názvu; případ zprávu nekontroluje. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-2b1846c7eb0e2dfa"></a>
#### 3.11 Texty jsou i v angličtině a slovenštině

**ID:** `SYMBOL-2b1846c7eb0e2dfa` · **Volání `test`:** ř. 151 · **Callback:** `151–159` · **Skupina:** [`main.@group:1`](#symbol-1d218e4e6d8da4cc) · **Původní název:** `texty jsou i v EN a SK (_2026_10_07)`

**Příprava:** [`_duvody`](#symbol-ab1e09971a2e39a8) s anglickými texty nad [`_pole`](#symbol-a45d898dc7a989df) (2 započtená, 3 celkem, 1 čekající); se slovenskými nad [`_pole`](#symbol-a45d898dc7a989df) (2 započtená, 3 celkem, 1 nelze posoudit); s anglickými bez pole a `poslano` ne.

**Požadovaný assert contract:** Anglický první řádek obsahuje `only 2 of the 3` a spojený text `Waiting for evaluation: 1`; slovenský spojený text obsahuje `Nedá sa posúdiť: 1`; anglický jediný řádek bez pole obsahuje `does not send the reason`.

**Meze:** Jen vybrané podřetězce; úplnost překladů se nekontroluje. Vazba: texty důvodů nenabídnutí historie nemají CALC kartu; případ porovnává jen seznam textů čisté funkce, ne dávku.

<a id="symbol-d71b37a98ef07408"></a>
#### 3.12 Odpověď bez klíče: pole nepřišlo (starší server)

**ID:** `SYMBOL-d71b37a98ef07408` · **Volání `test`:** ř. 170 · **Callback:** `170–174` · **Skupina:** [`main.@group:2`](#symbol-b087e38edaf760e2) · **Původní název:** `bez klíče ⇒ nepřišlo (starší server) (_2026_10_07)`

**Příprava:** `BolusSuggestionResponse.fromJson` nad [`main.@group:2.zaklad`](#symbol-f197481daaed92c5).

**Požadovaný assert contract:** `historieNabidkaPoslana` je ne a `historieNabidka` je `null`.

**Meze:** Jen minimální odpověď. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-45731bbb9397e04b"></a>
#### 3.13 Klíč s null: server poslal, ale nespočítal

**ID:** `SYMBOL-45731bbb9397e04b` · **Volání `test`:** ř. 176 · **Callback:** `176–182` · **Skupina:** [`main.@group:2`](#symbol-b087e38edaf760e2) · **Původní název:** `klíč s null ⇒ poslal, ale nespočítal (_2026_10_07)`

**Příprava:** `BolusSuggestionResponse.fromJson` nad [`main.@group:2.zaklad`](#symbol-f197481daaed92c5) s `historie_nabidka` = `null`.

**Požadovaný assert contract:** `historieNabidkaPoslana` je ano a `historieNabidka` je `null`.

**Meze:** Jen hodnota `null`; jiné typy pole se nezkouší. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-c23a8b98749c3a4c"></a>
#### 3.14 Počty podle stavu se načtou

**ID:** `SYMBOL-c23a8b98749c3a4c` · **Volání `test`:** ř. 184 · **Callback:** `184–194` · **Skupina:** [`main.@group:2`](#symbol-b087e38edaf760e2) · **Původní název:** `počty podle stavu se načtou (_2026_10_07)`

**Příprava:** `BolusSuggestionResponse.fromJson` nad [`main.@group:2.zaklad`](#symbol-f197481daaed92c5) s polem z [`_pole`](#symbol-a45d898dc7a989df) (1 čekající, 2 nelze posoudit, 5 celkem, výchozí 2 započtená).

**Požadovaný assert contract:** `cekaNaVyhodnoceni` 1, `nelzePosoudit` 2, `zapocteno` 2, `minPodani` 3 a `suggestedDose` 4.0 U beze změny.

**Meze:** Ostatní počty pole (`celkem`, `neuspech` a další) se nečtou. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-49a39aad76679170"></a>
#### 3.15 Karta: jen 2 z 3 a nelze posoudit, box s důvodem a dávka beze změny

**ID:** `SYMBOL-49a39aad76679170` · **Volání `testWidgets`:** ř. 302 · **Callback:** `303–314` · **Skupina:** [`main.@group:3`](#symbol-7cdf43256fc0178f) · **Původní název:** `jen 2 z 3 + nelze posoudit ⇒ box s důvodem, dávka beze změny (_2026_10_07)`

**Příprava:** Odpověď `fromJson` z [`main.@group:3.navrh`](#symbol-be54bdfabe4b0214) s polem z [`_pole`](#symbol-a45d898dc7a989df) (2 započtená, 3 celkem, 1 nelze posoudit); karta přes [`main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252).

**Požadovaný assert contract:** Stav `BolusCalcReady`; box `bolus_historie_duvod` je právě jeden; v boxu přes [`main.@group:3.vBoxu`](#symbol-2fc785fc69367f69) je právě jednou `jen 2 z 3` a `Nelze posoudit: 1`; text `6.0 U` je právě jednou.

**Meze:** Dávka je pevná hodnota atrapy; případ dokládá jen, že ji box nezmění. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-2ed1f4d14be0a76c"></a>
#### 3.16 Karta se starším serverem bez pole: důvod nevíme a karta funguje dál

**ID:** `SYMBOL-2ed1f4d14be0a76c` · **Volání `testWidgets`:** ř. 316 · **Callback:** `317–324` · **Skupina:** [`main.@group:3`](#symbol-7cdf43256fc0178f) · **Původní název:** `starší server bez pole ⇒ „důvod nevíme (server ho neposílá)", karta funguje dál (_2026_10_07)`

**Příprava:** Odpověď z [`main.@group:3.navrh`](#symbol-be54bdfabe4b0214) bez klíče `historie_nabidka`; karta přes [`main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252).

**Požadovaný assert contract:** Stav `BolusCalcReady`; v boxu přes [`main.@group:3.vBoxu`](#symbol-2fc785fc69367f69) je právě jednou `server důvod neposílá`; text `6.0 U` je právě jednou.

**Meze:** Ostatní části karty se nekontrolují. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-225f28bb2c18d3b5"></a>
#### 3.17 Karta bez dávky (bez sacharidů, málo historie) ukáže box s důvodem

**ID:** `SYMBOL-225f28bb2c18d3b5` · **Volání `testWidgets`:** ř. 326 · **Callback:** `327–347` · **Skupina:** [`main.@group:3`](#symbol-7cdf43256fc0178f) · **Původní název:** `bez dávky (bez sacharidů, málo historie) ⇒ i na kartě „Dávku zatím nespočítám" box s důvodem (_2026_10_07)`

**Příprava:** Ručně složená odpověď bez dávky s jistotou `insufficient`, 1 podáním, zprávou o málo historii, chybějícími vstupy `carbs` a `meal_history`, pojistkou `G7_insufficient_data` a polem z [`_pole`](#symbol-a45d898dc7a989df) (1 započtené, 3 celkem, 1 čekající, 1 bez vlastní dávky); karta přes [`main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252) bez sacharidů.

**Požadovaný assert contract:** Stav `BolusCalcNoData`; v boxu přes [`main.@group:3.vBoxu`](#symbol-2fc785fc69367f69) je právě jednou `jen 1 z 3`, `Čeká na vyhodnocení: 1` a `Bez vlastní dávky: 1`.

**Meze:** Text „Dávku zatím nespočítám“ z názvu případ nehledá; ověřuje jen stav a box. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-d99a3dc161411662"></a>
#### 3.18 Historie se nabízí (3 podání): žádný box

**ID:** `SYMBOL-d99a3dc161411662` · **Volání `testWidgets`:** ř. 349 · **Callback:** `350–361` · **Skupina:** [`main.@group:3`](#symbol-7cdf43256fc0178f) · **Původní název:** `historie se nabízí (3 podání) ⇒ žádný box (_2026_10_07)`

**Příprava:** Odpověď z [`main.@group:3.navrh`](#symbol-be54bdfabe4b0214) s polem z [`_pole`](#symbol-a45d898dc7a989df) (3 započtená, 3 celkem), hlavním zdrojem `midi`, 3 podáními a historií, která není informativní; karta přes [`main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252).

**Požadovaný assert contract:** Box `bolus_historie_duvod` se nenajde.

**Meze:** Stav Cubitu ani zobrazená dávka se nekontrolují. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

### Vlastní pomocné definice a registrace

<a id="symbol-5aff2e7cd97728ba"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-5aff2e7cd97728ba` · **Umístění:** `28` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:3`](#symbol-7cdf43256fc0178f), [`main.@group:3.@setUp:1`](#symbol-ae2f8d812488d691).

<a id="symbol-a45d898dc7a989df"></a>
#### `_pole`

**ID:** `SYMBOL-a45d898dc7a989df` · **Umístění:** `34–59` · **Role:** pomocná definice

Vrátí pole `historie_nabidka` jako mapu z pojmenovaných počtů (výchozí 2 započtená a 2 celkem, ostatní 0, jiná skupina IOB může být `null`): práh 3, příznak chybějícího id jídla, počty podle stavu, úspěchy jako součet započtených, sdílených, bez vlastní dávky a jiné skupiny, použitelná jako započtená plus jiná skupina a `nabizi_se` při aspoň 3 započtených. Podle výskytu jména ve zdroji ho používá 13 z 18 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.8, 3.9, 3.10, 3.11, 3.14, 3.15, 3.17, 3.18).

<a id="symbol-ab1e09971a2e39a8"></a>
#### `_duvody`

**ID:** `SYMBOL-ab1e09971a2e39a8` · **Umístění:** `61–74` · **Role:** pomocná definice

Zavolá `duvodyNenabidnutiHistorie` s texty (výchozí čeština), id jídla (výchozí 23), počtem započtených (výchozí 2), příznakem, zda server pole poslal (výchozí ano), a polem převedeným přes `HistorieNabidka.fromJson`, nebo `null`, když pole chybí. Podle výskytu jména ve zdroji ho používá 11 z 18 případů modulu (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11).

<a id="symbol-7574d67d0b6168cf"></a>
#### `main`

**ID:** `SYMBOL-7574d67d0b6168cf` · **Umístění:** `76–363` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 3 skupiny; volajícím je testovací framework.

<a id="symbol-1d218e4e6d8da4cc"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1d218e4e6d8da4cc` · **Volání:** ř. 77 · **Umístění:** `77–160` · **Role:** registrační kořen

Skupina `U2-1 C — důvody (čistá funkce)` registruje 11 případů (č. 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 3.9, 3.10, 3.11).

<a id="symbol-b087e38edaf760e2"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b087e38edaf760e2` · **Volání:** ř. 162 · **Umístění:** `162–195` · **Role:** registrační kořen

Skupina `U2-1 C — čtení odpovědi` registruje 3 případy (č. 3.12, 3.13, 3.14) a definuje lokální funkci [`main.@group:2.zaklad`](#symbol-f197481daaed92c5).

<a id="symbol-f197481daaed92c5"></a>
#### `main.@group:2.zaklad`

**ID:** `SYMBOL-f197481daaed92c5` · **Umístění:** `163–168` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-b087e38edaf760e2)

Lokální funkce skupiny: vrátí minimální odpověď serveru s dávkou 4.0 U, nízkou jistotou, 2 podáními historie a prázdnými varováními. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 3.12, 3.13, 3.14).

<a id="symbol-7cdf43256fc0178f"></a>
#### `main.@group:3`

**ID:** `SYMBOL-7cdf43256fc0178f` · **Volání:** ř. 197 · **Umístění:** `197–362` · **Role:** registrační kořen

Skupina `U2-1 C — karta návrhu` registruje `setUp`, `tearDown` a 4 případy (č. 3.15, 3.16, 3.17, 3.18) a definuje lokální funkce [`main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252), [`main.@group:3.navrh`](#symbol-be54bdfabe4b0214), [`main.@group:3.vBoxu`](#symbol-2fc785fc69367f69). Proměnné skupiny: pozdě nastavovaná databáze, atrapa API a odpověď `odpoved`, kterou atrapa vrací.

<a id="symbol-ae2f8d812488d691"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-ae2f8d812488d691` · **Volání:** ř. 202 · **Umístění:** `202–234` · **Role:** registrační kořen

Před každým případem skupiny: prázdné mockované předvolby, databáze Drift v paměti, nová [`MockBolusApi`](#symbol-5aff2e7cd97728ba) s předpisem, že `suggest` s libovolnými pojmenovanými argumenty vrátí `odpoved`; reset `GetIt`, registrace databáze a vložení měření 6.0 mmol/l ze zdroje `dexcom_share` před 2 minutami.

<a id="symbol-b7c6ba0e174deda8"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-b7c6ba0e174deda8` · **Volání:** ř. 236 · **Umístění:** `236–239` · **Role:** registrační kořen

Po každém případu skupiny reset `GetIt` a zavření databáze.

<a id="symbol-cbfaf2f6f249b252"></a>
#### `main.@group:3.pumpCard`

**ID:** `SYMBOL-cbfaf2f6f249b252` · **Umístění:** `241–273` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-7cdf43256fc0178f)

Lokální funkce skupiny: vytvoří `BolusCalculatorCubit` s atrapou API a DAO databáze, mimo falešný čas načte návrh pro jídlo 1, porci 100 a zadané sacharidy (výchozí 60 g), vykreslí `MaterialApp` s kartou `MealInsightCard` (jídlo `Burrito`, porce 100 g, prázdné akce), zavolá `pump` a ještě `pump` o 50 ms a vrátí Cubit. Podle výskytu jména ve zdroji ho používají 4 z 18 případů modulu (č. 3.15, 3.16, 3.17, 3.18).

<a id="symbol-be54bdfabe4b0214"></a>
#### `main.@group:3.navrh`

**ID:** `SYMBOL-be54bdfabe4b0214` · **Umístění:** `275–295` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-7cdf43256fc0178f)

Lokální funkce skupiny: vrátí odpověď s návrhem 7, dávkou 6.0 U z gramů (`icr` 6.0 U), nízkou jistotou, historií 9.0 U ze 2 podání jako informativní s prahem 3, vznikem teď a platností 15 minut; klíč `historie_nabidka` se zadaným polem přidá jen při `klic` ano. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 3.15, 3.16, 3.18).

<a id="symbol-2fc785fc69367f69"></a>
#### `main.@group:3.vBoxu`

**ID:** `SYMBOL-2fc785fc69367f69` · **Umístění:** `297–300` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-7cdf43256fc0178f)

Lokální funkce skupiny: najde text obsahující zadaný řetězec uvnitř boxu s klíčem `bolus_historie_duvod`. Podle výskytu jména ve zdroji ho používají 3 z 18 případů modulu (č. 3.15, 3.16, 3.17).

## Modul 4: `isf_karta_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/isf_karta_2026_09_2x_test.dart`

Případy ověřují kontrakt odpovědi kalkulačky (pole `isf_evidence`, ruční × vypočtený ISF, týdenní změna, `iob_strop`, záporná potřeba z historie a úspěšnost) v [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e), [`IsfEvidence.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-40fead53161ba46a), [`IsfManualNesouhlas.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-f48b0de69df5d159) a statických funkcích [`MealInsightCard.textHistorie`](../mobile/karta-navrhu.md#symbol-cfc5369e17ceb84f), [`MealInsightCard.textIsfNaKarte`](../mobile/karta-navrhu.md#symbol-29b03ddec3b7860e) a [`MealInsightCard.varovaniKZobrazeni`](../mobile/karta-navrhu.md#symbol-28a60e3b924667b5); dále kartu [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) nad [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s databází v paměti a atrapou API, hlídač nesouhlasu [`IsfNesouhlasHlidac`](../mobile/isf-nesouhlas-dialog.md#symbol-850144dba47f6320), nápovědu „Priorita ISF“ jako text zdrojů a lokalizace a vstupní trend a aktuální glykémii, které Cubit posílá serveru. Texty serveru jsou konstanty modulu (komentář ř. 54: podle `backend/locales/cs.py`, nečteno). Hlavička ř. 1–27 shrnuje rozhodnutí majitele a uvádí, že vzorec dávky se v telefonu nemění; věty „Dnes: …“ v komentářích popisují stav před opravou a nejsou výsledkem této reference. Dávky jsou v U, glykémie v mmol/l, ISF jako číslo ze serveru.

### Dohledatelné test cases

<a id="symbol-2e4ee3dcf0cb4aaf"></a>
#### 4.1 Plná odpověď nese evidenci ISF, nesouhlas, týdenní změnu a strop aktivního inzulinu

**ID:** `SYMBOL-2e4ee3dcf0cb4aaf` · **Volání `test`:** ř. 209 · **Callback:** `210–268` · **Zmrazený rozsah (historie):** `209–267` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `⭐ plná odpověď ⇒ isf_evidence, nesouhlas, týdenní změna, iob_strop`

**Příprava:** `BolusSuggestionResponse.fromJson` nad [`_json`](#symbol-77d2976077fa586c) s evidencí z [`_evidence`](#symbol-229df58423c37a41) (nesouhlas z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347), týdenní změna ráno z 1.5 na 1.1), stropem (IOB 12.0 U, bez stropu 6.0 U, se stropem 4.0 U, strop 16.0 U), návrhem z historie s 1 podáním a zápornou potřebou −1.0 U a historií výskytů 15 podání (8 úspěšných, 10 vyhodnocených, 5 nelze posoudit, úspěšnost 80.0).

**Požadovaný assert contract:** Evidence: hodnota 1.7, zdroj `blok`, blok `vecer`, 22 korekcí a popis rovný textu konstanty `_textBlok`; nesouhlas: ruční 3.0, vypočtený 2.1, dialog ano a klíč `isf_nesouhlas_nechat`; popis týdenní změny rovný `_textZmena`; strop: IOB 12.0 U, bez stropu 6.0 U, strop 16.0 U, na stropu ne; záporná potřeba −1.0 U; historie: úspěšnost 80.0, vyhodnoceno 10, nelze posoudit 5.

**Meze:** Jen převod polí; hodnota se stropem a ostatní pole odpovědi se nekontrolují. Čísla jsou pevná data testu, ne výpočet. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-520c4b596d8fc0d9"></a>
#### 4.2 Starší server bez nových polí: nic navíc a nic nespadne

**ID:** `SYMBOL-520c4b596d8fc0d9` · **Volání `test`:** ř. 270 · **Callback:** `270–286` · **Zmrazený rozsah (historie):** `269–285` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `starší server (bez nových polí) ⇒ nic navíc, nic nespadne`

**Příprava:** `fromJson` nad [`_json`](#symbol-77d2976077fa586c) jen s historií 4 podání, 3 úspěšných a úspěšností 75.0.

**Požadovaný assert contract:** Evidence ISF, strop i záporná potřeba jsou `null`; úspěšnost 75.0, `nevyhodnoceno` ne a `nelzePosoudit` `null`.

**Meze:** Jen tento tvar historie. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-35eeeee0a04d6911"></a>
#### 4.3 Poškozené typy polí se berou, jako by nepřišla

**ID:** `SYMBOL-35eeeee0a04d6911` · **Volání `test`:** ř. 288 · **Callback:** `288–300` · **Zmrazený rozsah (historie):** `287–299` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `poškozené typy ⇒ jako by pole nepřišla (bez pádu)`

**Příprava:** Odpověď z [`_json`](#symbol-77d2976077fa586c), v níž je `isf_evidence` řetězec a `iob_strop` číslo 12; `IsfEvidence.fromJson` nad [`_evidence`](#symbol-229df58423c37a41) s nesouhlasem jen s příznakem dialogu.

**Požadovaný assert contract:** Evidence ISF a strop odpovědi jsou `null`; nesouhlas evidence bez čísel je `null` (komentář: žádný dialog).

**Meze:** Zkoušejí se jen tyto typy; že se dialog neukáže, se tu nevykresluje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-b72e9c69cc5e2db8"></a>
#### 4.4 Úspěšnost null se zobrazí jako „nevyhodnoceno“, ne 0 %

**ID:** `SYMBOL-b72e9c69cc5e2db8` · **Volání `test`:** ř. 302 · **Callback:** `302–322` · **Zmrazený rozsah (historie):** `301–321` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `⭐ O52: success_rate_pct null ⇒ „nevyhodnoceno" (dnes 0 %)`

**Příprava:** `fromJson` nad [`_json`](#symbol-77d2976077fa586c) s historií 5 podání, 0 úspěšných, úspěšností `null`, 0 vyhodnocených a 5 nelze posoudit.

**Požadovaný assert contract:** Úspěšnost je `null` a `nevyhodnoceno` ano; text `MealInsightCard.textHistorie` obsahuje `nevyhodnoceno` a `(5× nelze posoudit)` a neobsahuje `0 %` ani `0%`.

**Meze:** Komentář ř. 314 popisuje stav před opravou. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-960af41773ec15cc"></a>
#### 4.5 Úspěšnost z vyhodnocených: 8 úspěšných z 10 vyhodnocených a 5 nelze posoudit dá 80 %

**ID:** `SYMBOL-960af41773ec15cc` · **Volání `test`:** ř. 324 · **Callback:** `324–336` · **Zmrazený rozsah (historie):** `323–335` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `⭐ O52: tvaroh 8 úspěch / 2 neúspěch / 5 nelze posoudit ⇒ 80 %`

**Příprava:** `HistoryInfo` s 15 podáními, 8 úspěšnými, úspěšností 80.0, 10 vyhodnocenými a 5 nelze posoudit.

**Požadovaný assert contract:** `MealInsightCard.textHistorie` je přesně `Historie: 15×, úspěšnost 80 % (5× nelze posoudit)`.

**Meze:** Úspěšnost 80.0 je vstup, ne výpočet; případ ověřuje jen text. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-0af26f02ac11a711"></a>
#### 4.6 Text ISF na kartě pro 4 zdroje, ze serveru i složený z polí

**ID:** `SYMBOL-0af26f02ac11a711` · **Volání `test`:** ř. 338 · **Callback:** `338–390` · **Zmrazený rozsah (historie):** `337–389` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `⭐ NEW10: 4 zdroje ⇒ 4 texty (ze serveru i náhradní z polí)`

**Příprava:** Mapa 4 textů serveru na evidence z [`_evidence`](#symbol-229df58423c37a41) (blok, celodenní, 100 ÷ denní dávka a ruční); lokální funkce [`main.@group:1.@test:6.slozeny`](#symbol-0f85a01db8adb09b) pro odebraný text.

**Požadovaný assert contract:** Pro každý zdroj je `MealInsightCard.textIsfNaKarte` rovno `📐 Počítáno s ` a textu serveru. Bez textu ze serveru se složí `ISF 1,7 (večer, z 22 korekcí)`, `ISF 1,5 (celodenní, z 22 korekcí)`, `ISF 2,5 (100 ÷ denní dávka — vlastní zatím není)`, `ISF 3,0 (ruční)` a `ISF 1,68 (večer, z 7 korekcí)`.

**Meze:** Složený celodenní text nemá dovětek o málo korekcích v bloku, který má text serveru; případ dokládá jen tyto tvary. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-cb0ed57a2ba17633"></a>
#### 4.7 Tělo voleb dialogu nesouhlasu přesně podle kontraktu

**ID:** `SYMBOL-cb0ed57a2ba17633` · **Volání `test`:** ř. 392 · **Callback:** `392–415` · **Zmrazený rozsah (historie):** `391–414` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `NEW11: payload voleb přesně podle kontraktu V2c-B`

**Příprava:** Nesouhlas `IsfManualNesouhlas.fromJson` nad [`_nesouhlas`](#symbol-0b13a4fdfe8b2347); [`isfNesouhlasPayload`](../mobile/isf-nesouhlas-dialog.md#symbol-2c63c529b61ac681) s volbami [`IsfNesouhlasVolba`](../mobile/isf-nesouhlas-dialog.md#symbol-159ceb937f0891d0).

**Požadovaný assert contract:** Volba `smazat` dá `isf_manual: null`; `nechat` dá `data_source_preferences` s klíčem `isf_nesouhlas_nechat` a párem ruční 3.0 a vypočtený 2.1; `upravit` dá `null`; bez textu serveru je popis nesouhlasu rovný konstantě `_textNesouhlas`.

**Meze:** Odeslání na server se nezkouší; jen hodnoty těla. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-7efe99f99c25428f"></a>
#### 4.8 Text stropu se v seznamu varování neopakuje

**ID:** `SYMBOL-7efe99f99c25428f` · **Volání `test`:** ř. 417 · **Callback:** `417–439` · **Zmrazený rozsah (historie):** `416–438` · **Skupina:** [`main.@group:1`](#symbol-cd4ea98aade9d957) · **Původní název:** `` ⭐ O30: iob_strop je v `warnings` jen jednou vidět (box u čísla) ``

**Příprava:** `fromJson` nad [`_json`](#symbol-77d2976077fa586c) s dávkou 4.0 U, stropem (IOB 12.0 U, strop 16.0 U) a varováními: text stropu, hláška kombinovaného IOB a vysoký IOB; druhá odpověď bez stropu jen s hláškou kombinovaného IOB.

**Požadovaný assert contract:** `MealInsightCard.varovaniKZobrazeni` vrátí u první odpovědi jen varování o vysokém IOB, u druhé hlášku kombinovaného IOB.

**Meze:** Že se text stropu ukáže v boxu u čísla, je jen v názvu; box se tu nevykresluje (dokládá ho případ 4.16). Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-5eef96d1d9b4c9bb"></a>
#### 4.9 Korekce 0 U: na kartě je „Počítáno s ISF 1,7 (večer, z 22 korekcí)“

**ID:** `SYMBOL-5eef96d1d9b4c9bb` · **Volání `testWidgets`:** ř. 553 · **Callback:** `556–567` · **Zmrazený rozsah (historie):** `555–566` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ NEW10: korekce 0 U ⇒ „Počítáno s ISF 1,7 (večer, z 22 korekcí)" je vidět (dnes jen „ISF 1.7, computed" a jen při korekci ≠ 0)`

**Příprava:** Odpověď z [`_json`](#symbol-77d2976077fa586c) s evidencí z [`_evidence`](#symbol-229df58423c37a41); karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Stav `BolusCalcReady`; prvek `bolus_isf_evidence` je právě jeden; text `📐 Počítáno s` a text bloku je právě jednou; žádný text neobsahuje `computed`.

**Meze:** Že dřív se řádek ukazoval jen při korekci různé od 0, je historie z názvu. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-ade9c6322533e456"></a>
#### 4.10 Karta ukáže text ISF pro 4 zdroje

**ID:** `SYMBOL-ade9c6322533e456` · **Volání `testWidgets`:** ř. 569 · **Callback:** `569–594` · **Zmrazený rozsah (historie):** `568–593` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ NEW10: 4 zdroje ⇒ 4 texty přímo na kartě`

**Příprava:** Karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05); pak pro celodenní, 100 ÷ denní dávka, ruční a blokový zdroj nová odpověď z [`_json`](#symbol-77d2976077fa586c) a [`_evidence`](#symbol-229df58423c37a41) a přepočet přes [`main.@group:2.prepocitat`](#symbol-8d0df2a796fcee68).

**Požadovaný assert contract:** Po každém přepočtu je text `📐 Počítáno s` a text zdroje právě jednou.

**Meze:** Pořadí zdrojů je dané mapou; jiné prvky karty se nekontrolují. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-39a5e734129d83b1"></a>
#### 4.11 Starší server bez evidence ISF: řádek ISF ani dialog nejsou

**ID:** `SYMBOL-39a5e734129d83b1` · **Volání `testWidgets`:** ř. 596 · **Callback:** `597–605` · **Zmrazený rozsah (historie):** `596–604` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `starší server bez isf_evidence ⇒ řádek ISF ani dialog nejsou`

**Příprava:** Odpověď z [`_json`](#symbol-77d2976077fa586c) bez evidence; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Prvky `bolus_isf_evidence`, `isf_nesouhlas_dialog` ani `bolus_iob_strop` nejsou; text `3,0 U` se najde (komentář: čárka).

**Meze:** Počet výskytů `3,0 U` se neomezuje. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-2dbad0ee73fd8a90"></a>
#### 4.12 Ruční 3,0 × vypočtený 2,1: dialog jednou, „nechat“ uloží pár hodnot a znovu se zeptá jen při nové změně

**ID:** `SYMBOL-2dbad0ee73fd8a90` · **Volání `testWidgets`:** ř. 608 · **Callback:** `610–661` · **Zmrazený rozsah (historie):** `609–660` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ NEW11 (K5-2): ruční 3,0 × vypočtený 2,1 ⇒ dialog 1×; „nechat" uloží dvojici; znovu jen při nové změně`

**Příprava:** Odpověď s nesouhlasem z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347); karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05); klepnutí na `isf_nesouhlas_nechat`, pak přepočty přes [`main.@group:2.prepocitat`](#symbol-8d0df2a796fcee68) se starou odpovědí, s dialogem vypnutým serverem a s vypočteným 1.8 bez textu serveru.

**Požadovaný assert contract:** Dialog, text `_textNesouhlas` a tlačítka smazat a upravit jsou právě jednou; po „nechat“ dialog zmizí a jediné uložení profilu je `data_source_preferences` s párem ruční 3.0 a vypočtený 2.1; po přepočtu se starou odpovědí ani se `zobrazit_dialog` ne se dialog neukáže; s vypočteným 1.8 se dialog ukáže právě jednou s textem obsahujícím `vychází 1,8`.

**Meze:** Paměť „nechat“ je tu registr v telefonu; serverové uložení páru je jen atrapa `updateProfile`. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-6ac7dbc64056d86c"></a>
#### 4.13 „Smazat ruční“ pošle profil s `isf_manual` null

**ID:** `SYMBOL-6ac7dbc64056d86c` · **Volání `testWidgets`:** ř. 663 · **Callback:** `664–677` · **Zmrazený rozsah (historie):** `663–676` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `NEW11: „smazat ruční" ⇒ PUT /profile {"isf_manual": null}`

**Příprava:** Odpověď s nesouhlasem z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347); karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05); klepnutí na `isf_nesouhlas_smazat`.

**Požadovaný assert contract:** Jediné uložení profilu je `isf_manual: null`; upravená dávka ve stavu `BolusCalcReady` zůstane 3.0 U.

**Meze:** Že jde o `PUT /profile`, je jen v názvu; volá se atrapa `updateProfile`. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-f6cc48721c898d64"></a>
#### 4.14 Server vypnul dialog: dialog se neukáže

**ID:** `SYMBOL-f6cc48721c898d64` · **Volání `testWidgets`:** ř. 679 · **Callback:** `680–688` · **Zmrazený rozsah (historie):** `679–687` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `NEW11: zobrazit_dialog false ⇒ dialog se neukáže`

**Příprava:** Odpověď s nesouhlasem z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347) s dialogem vypnutým; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Dialog nesouhlasu není a `updateProfile` se nezavolá.

**Meze:** Jen tento příznak. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-61a14fd74488e4fd"></a>
#### 4.15 Týdenní změna ISF 1,5 na 1,1: informativní řádek

**ID:** `SYMBOL-61a14fd74488e4fd` · **Volání `testWidgets`:** ř. 691 · **Callback:** `692–712` · **Zmrazený rozsah (historie):** `691–711` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ NEW12: ISF za týden 1,5 → 1,1 ⇒ informativní řádek`

**Příprava:** Odpověď z [`_json`](#symbol-77d2976077fa586c) s evidencí z [`_evidence`](#symbol-229df58423c37a41) a týdenní změnou ráno z 1.5 na 1.1; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Prvek `bolus_isf_zmena_tydne` je právě jeden, text `ℹ️` a `_textZmena` je právě jednou; upravená dávka zůstane 3.0 U.

**Meze:** Že nejde o oznámení (push), uvádí jen hlavička; případ oznámení nezkouší. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-2cd27a11401e72c0"></a>
#### 4.16 Strop aktivního inzulinu (denní dávka 40 U, IOB 12 U, potřeba 6 U): předvyplněno 4,0 U a výrazné varování u čísla jen jednou

**ID:** `SYMBOL-2cd27a11401e72c0` · **Volání `testWidgets`:** ř. 715 · **Callback:** `717–756` · **Zmrazený rozsah (historie):** `716–755` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ O30 A: TDD 40, IOB 12, potřeba 6 ⇒ předvyplněno 4,0 U + VÝRAZNÉ varování u čísla, jen jednou`

**Příprava:** Odpověď s dávkou 4.0 U, evidencí z [`_evidence`](#symbol-229df58423c37a41), stropem (IOB 12.0 U, bez stropu 6.0 U, se stropem 4.0 U, strop 16.0 U, text `_textStrop`) a varováními stropu, kombinovaného IOB a vysokého IOB; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Upravená dávka 4.0 U a text `4,0 U` se najde; box `bolus_iob_strop` je právě jeden a obsahuje text stropu převedený [`desetinnaCarkaVTextu`](../mobile/jednotky-a-desetinna-carka.md#symbol-f5802e1fdb61c85d) na desetinnou čárku; tento text je na kartě právě jednou; hláška kombinovaného IOB není; varování o vysokém IOB je právě jednou; text obsahující `16,0 U = 40 % denní dávky` je právě jednou; prvek `bolus_iob_na_strope` ani text obsahující `Sněz` není.

**Meze:** Čísla stropu jsou data atrapy; strop se v telefonu nepočítá. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-e0c38890d49b4752"></a>
#### 4.17 IOB 17 U: „0 U — aktivní inzulin je na stropu“ a varování, bez výzvy k jídlu

**ID:** `SYMBOL-e0c38890d49b4752` · **Volání `testWidgets`:** ř. 758 · **Callback:** `761–792` · **Zmrazený rozsah (historie):** `760–791` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ O30 A: IOB 17 ⇒ „0 U — aktivní inzulin je na stropu" + varování, ⛔ bez výzvy k jídlu a bez „další inzulin není potřeba"`

**Příprava:** Odpověď s dávkou 0.0 U, důvodem `_textNaStrope`, stropem (IOB 17.0 U, bez stropu 3.0 U, se stropem 0.0 U, strop 16.0 U, na stropu ano, text `_textStrop17`) a tímto varováním; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Stav `BolusCalcReady`; text `0,0 U` se najde; prvek `bolus_iob_na_strope` a text `_textNaStrope` jsou právě jednou; box stropu je právě jeden a text stropu s desetinnou čárkou je právě jednou; prvek `bolus_zero_dose_reason`, text `kBolusZeroDoseFallback` ani text obsahující `Snězte` nejsou.

**Meze:** Hodnota konstanty `kBolusZeroDoseFallback` se tu nečetla. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-a6a9d53eb69de3c8"></a>
#### 4.18 Jedno podání s historií −1 U: poznámka u záložky „Z historie“, bez výzvy k jídlu, dávka 3,0 U z gramů

**ID:** `SYMBOL-a6a9d53eb69de3c8` · **Volání `testWidgets`:** ř. 795 · **Callback:** `797–819` · **Zmrazený rozsah (historie):** `796–818` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ O49: burrito 1 podání, historie −1 U ⇒ poznámka u „Z historie", ⛔ bez výzvy k jídlu, dávka 3,0 U z gramů`

**Příprava:** Odpověď s evidencí z [`_evidence`](#symbol-229df58423c37a41) a návrhem z historie (dávka 0.0 U, 1 podání, informativní, práh 3, záporná potřeba −1.0 U); karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Záložka `bolus_zalozka_historie` a prvek `bolus_historie_zaporna` jsou právě jednou; text obsahující `Z historie by vyšlo -1,0 U` je právě jednou; upravená dávka 3.0 U; text obsahující `Snězte` není.

**Meze:** Jen tato záporná hodnota. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-5f5493216ce32897"></a>
#### 4.19 Jen „nelze posoudit“: karta napíše „nevyhodnoceno“, ne 0 %

**ID:** `SYMBOL-5f5493216ce32897` · **Volání `testWidgets`:** ř. 822 · **Callback:** `823–843` · **Zmrazený rozsah (historie):** `822–842` · **Skupina:** [`main.@group:2`](#symbol-35a01e5cd930f515) · **Původní název:** `⭐ O52: jen „nelze posoudit" ⇒ karta „nevyhodnoceno", ne 0 %`

**Příprava:** Odpověď s historií 5 podání, 0 úspěšných, úspěšností `null`, 0 vyhodnocených a 5 nelze posoudit; karta přes [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05).

**Požadovaný assert contract:** Text `Historie: 5×, nevyhodnoceno (5× nelze posoudit)` je právě jednou a žádný text neobsahuje `úspěšnost 0`.

**Meze:** Komentář ř. 836 popisuje stav před opravou. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md), [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-9b46591ebf92788f"></a>
#### 4.20 Hlídač nesouhlasu: „upravit“ otevře profil a přepočítá, nic neuloží

**ID:** `SYMBOL-9b46591ebf92788f` · **Volání `testWidgets`:** ř. 853 · **Callback:** `854–892` · **Zmrazený rozsah (historie):** `853–891` · **Skupina:** [`main.@group:3`](#symbol-f9f73ac6de6d9438) · **Původní název:** `„upravit" ⇒ profil + přepočet, nic se neukládá`

**Příprava:** Nesouhlas z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347); `MaterialApp` s českým locale a [`IsfNesouhlasHlidac`](../mobile/isf-nesouhlas-dialog.md#symbol-850144dba47f6320) s akcemi uložení (sbírá pole), otevření profilu a přepočtu (počítají volání) a textem `karta`; `pump` a `pump` o 300 ms.

**Požadovaný assert contract:** Dialog `isf_nesouhlas_dialog` je právě jeden; po klepnutí na `isf_nesouhlas_upravit` je otevření profilu 1, přepočet 1, uložení žádné a dialog zmizí.

**Meze:** Skutečný profil ani přepočet Cubitu se nespouštějí; jen předané akce. Vazba: hlídač dialogu nesouhlasu nemá vlastní CALC kartu; případ ověřuje jen volání předaných akcí a stav registru.

<a id="symbol-ce8fbdcfca84e604"></a>
#### 4.21 Uložení selže: hláška a příště se zeptá znovu

**ID:** `SYMBOL-ce8fbdcfca84e604` · **Volání `testWidgets`:** ř. 894 · **Callback:** `895–918` · **Zmrazený rozsah (historie):** `894–917` · **Skupina:** [`main.@group:3`](#symbol-f9f73ac6de6d9438) · **Původní název:** `uložení selže ⇒ hláška a příště se zeptá znovu`

**Příprava:** Nesouhlas z [`_nesouhlas`](#symbol-0b13a4fdfe8b2347); hlídač s uložením, které vyhodí výjimku `offline`; klepnutí na `isf_nesouhlas_nechat`.

**Požadovaný assert contract:** Text obsahující `nepodařilo uložit` je právě jednou a [`IsfNesouhlasRegistr.smiUkazat`](../mobile/isf-nesouhlas-dialog.md#symbol-08144af3b6901616) pro tento nesouhlas vrátí ano.

**Meze:** Že se zeptá „příště“, dokládá jen stav registru, ne nové vykreslení. Vazba: hlídač dialogu nesouhlasu nemá vlastní CALC kartu; případ ověřuje jen volání předaných akcí a stav registru.

<a id="symbol-8d17b58c0f5130dd"></a>
#### 4.22 Nápověda v Nastavení má nové pořadí zdrojů ISF; ruční už není první

**ID:** `SYMBOL-8d17b58c0f5130dd` · **Volání `test`:** ř. 932 · **Callback:** `932–952` · **Zmrazený rozsah (historie):** `931–951` · **Skupina:** [`main.@group:4`](#symbol-20209d6fa2d6504d) · **Původní název:** `⭐ Nastavení: nové pořadí K5-2, „1. Ruční" už není první`

**Příprava:** Text `lib/presentation/pages/settings/settings_page.dart` dekódovaný přes [`_dekoduj`](#symbol-8d7ed71854672d6f); klíč `settingsBolusMethodIsfPriority` z `lib/l10n/app_cs.arb` přes [`main.@group:4.arbCs`](#symbol-cae7a45a7c646f7f).

**Požadovaný assert contract:** Zdroj obsahuje `l10n.settingsBolusMethodIsfPriority` a neobsahuje natvrdo psaný začátek nápovědy; text nápovědy začíná `Priorita ISF:` a novým řádkem, neobsahuje řádek začínající `1. Ruční` a obsahuje postupně `1. Vypočtený z vašich korekcí`, `2. Vypočtený celodenní`, `3. Ruční (od lékaře) — jen když je zadaný` a `4. 100 ÷ denní dávka`; dále obsahuje `jen zmenšit`.

**Meze:** Textová kontrola zdroje a lokalizace s cestou relativní k pracovnímu adresáři `mobile`; obrazovka se nevykresluje a soubory se zde nečetly. Vazba: nápověda je text lokalizace a zdroje; případ kontroluje jen pořadí a přítomnost textů, ne výpočet.

<a id="symbol-93eea1290c80b781"></a>
#### 4.23 Nápověda ISF v profilu už neříká `Ruční > Z historie`

**ID:** `SYMBOL-93eea1290c80b781` · **Volání `test`:** ř. 954 · **Callback:** `954–964` · **Zmrazený rozsah (historie):** `953–963` · **Skupina:** [`main.@group:4`](#symbol-20209d6fa2d6504d) · **Původní název:** `profil: nápověda ISF už neříká „Ruční > Z historie"`

**Příprava:** Text `lib/presentation/pages/profile/profile_page.dart` přes [`_dekoduj`](#symbol-8d7ed71854672d6f); klíč `profileIsfHelpBody` přes [`main.@group:4.arbCs`](#symbol-cae7a45a7c646f7f).

**Požadovaný assert contract:** Zdroj obsahuje `l10n.profileIsfHelpBody` a neobsahuje natvrdo `Priorita: Ruční > Z historie`; text nápovědy tento řetězec neobsahuje a obsahuje `ruční (jen když je zadaný)`.

**Meze:** Pořadí zdrojů se tu nekontroluje, ačkoli to komentář skupiny ř. 925–927 uvádí obecně; jen přítomnost a nepřítomnost textů. Vazba: nápověda je text lokalizace a zdroje; případ kontroluje jen pořadí a přítomnost textů, ne výpočet.

<a id="symbol-1a1129e1cfd59db2"></a>
#### 4.24 Trend jen z CGM: 2 body 8,0 z neregistrovaného zdroje a 1 ruční 9,5 dají stabilní trend 0,0

**ID:** `SYMBOL-1a1129e1cfd59db2` · **Volání `test`:** ř. 1017 · **Callback:** `1019–1048` · **Zmrazený rozsah (historie):** `1018–1047` · **Skupina:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d) · **Původní název:** `⭐ 2 CGM body (neregistrovaný zdroj, 8,0 → 8,0) + 1 ruční 9,5 ⇒ trend jen z CGM = stable, 0,0 (dnes rising ~0,17)`

**Příprava:** Přes [`_vlozGlykemii`](#symbol-95f5854602b2478b) 8.0 mmol/l ze zdroje `nightscout` před 10 a 5 minutami a ruční 9.5 mmol/l před 1 minutou; výpočet přes [`main.@group:5.spocitej`](#symbol-d297295e63de5b30).

**Požadovaný assert contract:** Požadavek na server má aktuální glykémii 8.0 mmol/l, trend `stable` a rychlost trendu 0.0.

**Meze:** Komentář ř. 1043 (rozdíl 1,5 pod 2,0 bez konfliktu) je zdůvodnění autora testu; mez konfliktu se nezkouší. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-cf6774833610bf09"></a>
#### 4.25 Kalibrace neregistrovaného zdroje do trendu nepatří

**ID:** `SYMBOL-cf6774833610bf09` · **Volání `test`:** ř. 1050 · **Callback:** `1050–1078` · **Zmrazený rozsah (historie):** `1049–1077` · **Skupina:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d) · **Původní název:** `⭐ kalibrace neregistrovaného zdroje do trendu nepatří`

**Příprava:** Přes [`_vlozGlykemii`](#symbol-95f5854602b2478b) kalibrace 5.0 mmol/l ze zdroje `nightscout` před 20 minutami a 8.0 mmol/l před 10 a 5 minutami; výpočet přes [`main.@group:5.spocitej`](#symbol-d297295e63de5b30).

**Požadovaný assert contract:** Trend `stable` a rychlost 0.0.

**Meze:** Aktuální glykémie se v tomto případu nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-510b692818fedb89"></a>
#### 4.26 Kontrola: skutečně stoupající CGM z neregistrovaného zdroje dá stoupající trend

**ID:** `SYMBOL-510b692818fedb89` · **Volání `test`:** ř. 1080 · **Callback:** `1081–1099` · **Zmrazený rozsah (historie):** `1080–1098` · **Skupina:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d) · **Původní název:** `kontrola: skutečně stoupající CGM (neregistrovaný) ⇒ rising`

**Příprava:** Přes [`_vlozGlykemii`](#symbol-95f5854602b2478b) 7.0 mmol/l před 10 minutami a 8.0 mmol/l před 2 minutami ze zdroje `nightscout`; výpočet přes [`main.@group:5.spocitej`](#symbol-d297295e63de5b30).

**Požadovaný assert contract:** Trend `rising` a rychlost větší než 0.03.

**Meze:** Přesná rychlost se nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-5320218a3fa3282f"></a>
#### 4.27 Kalibrace z prstu 6,5 (před 2 min) není aktuální CGM; počítá se se senzorem 9,0 (před 12 min)

**ID:** `SYMBOL-5320218a3fa3282f` · **Volání `test`:** ř. 1101 · **Callback:** `1103–1124` · **Zmrazený rozsah (historie):** `1102–1123` · **Skupina:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d) · **Původní název:** `⭐ O82 b: kalibrace z prstu 6,5 (před 2 min) není aktuální CGM ⇒ počítá se se senzorem 9,0 (před 12 min)`

**Příprava:** Přes [`_vlozGlykemii`](#symbol-95f5854602b2478b) 9.0 mmol/l před 12 minutami a kalibrace 6.5 mmol/l před 2 minutami ze zdroje `nightscout`; výpočet přes [`main.@group:5.spocitej`](#symbol-d297295e63de5b30).

**Požadovaný assert contract:** Aktuální glykémie v požadavku je 9.0 mmol/l.

**Meze:** Trend se tu nekontroluje; komentář ř. 1121–1122 popisuje stav před opravou. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-f64840965ab8d6de"></a>
#### 4.28 Výběr řádků pro trend: ruční ne, kalibrace ne, CGM ano

**ID:** `SYMBOL-f64840965ab8d6de` · **Volání `test`:** ř. 1126 · **Callback:** `1126–1158` · **Zmrazený rozsah (historie):** `1125–1157` · **Skupina:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d) · **Původní název:** `jeRadekCgmProTrend: manual ne, kalibrace ne, CGM ano`

**Příprava:** Přes [`_vlozGlykemii`](#symbol-95f5854602b2478b) řádek `a` (8.0 mmol/l, `nightscout`, před 3 minutami), `b` (ruční, před 2 minutami) a `c` (kalibrace `nightscout`, před 1 minutou); řádky za posledních 10 minut přes [`GlucoseReadingDao.getByTimeRange`](../mobile/glykemie-dao.md#symbol-687161d2eb9c02ca).

**Požadovaný assert contract:** Mapa id řádku na [`BolusCalculatorCubit.jeRadekCgmProTrend`](../mobile/kalkulacka-rizeni.md#symbol-43ee89e497a2da40) je přesně `a` ano, `b` ne, `c` ne.

**Meze:** Jen tyto 3 druhy řádků; registrované zdroje se nezkouší. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

### Vlastní pomocné definice a registrace

<a id="symbol-e34575bc02c7f887"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-e34575bc02c7f887` · **Umístění:** `50` · **Zmrazený rozsah (historie):** `49` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-35a01e5cd930f515), [`main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3), [`main.@group:5`](#symbol-0e19ec734a9dcf0d), [`main.@group:5.@setUp:1`](#symbol-4edd79a5904bb6d1).

<a id="symbol-f5552367d30363ec"></a>
#### `MockProfileRepository`

**ID:** `SYMBOL-f5552367d30363ec` · **Umístění:** `52` · **Zmrazený rozsah (historie):** `51` · **Role:** atrapa nebo třída na oko

Atrapa `ProfileRepository` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:2`](#symbol-35a01e5cd930f515), [`main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3).

<a id="symbol-229df58423c37a41"></a>
#### `_evidence`

**ID:** `SYMBOL-229df58423c37a41` · **Umístění:** `87–107` · **Zmrazený rozsah (historie):** `86–106` · **Role:** pomocná definice

Vrátí pole `isf_evidence` z pojmenovaných hodnot (výchozí hodnota 1.7 ze zdroje `blok`, blok `vecer`, 22 korekcí, důvod `blok`, text bloku; nesouhlas a týdenní změna podle zadání) a pevného minima 5 korekcí; text se přidá jen, když není `null`. Podle výskytu jména ve zdroji ho používá 12 z 28 případů modulu (č. 4.1, 4.3, 4.6, 4.9, 4.10, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18).

<a id="symbol-0b13a4fdfe8b2347"></a>
#### `_nesouhlas`

**ID:** `SYMBOL-0b13a4fdfe8b2347` · **Umístění:** `109–122` · **Zmrazený rozsah (historie):** `108–121` · **Role:** pomocná definice

Vrátí pole nesouhlasu ručního a vypočteného ISF: ruční 3.0, vypočtený (výchozí 2.1), rozdíl −30.0 %, 22 korekcí, příznak dialogu (výchozí ano), klíč `isf_nesouhlas_nechat` a text (výchozí konstanta `_textNesouhlas`), který se přidá jen, když není `null`. Podle výskytu jména ve zdroji ho používá 7 z 28 případů modulu (č. 4.1, 4.7, 4.12, 4.13, 4.14, 4.20, 4.21).

<a id="symbol-77d2976077fa586c"></a>
#### `_json`

**ID:** `SYMBOL-77d2976077fa586c` · **Umístění:** `124–167` · **Zmrazený rozsah (historie):** `123–166` · **Role:** pomocná definice

Doc komentář na ř. 124, deklarace na ř. 125: vrátí odpověď `suggest` s návrhem 77, dávkou (výchozí 3.0 U), hlavním zdrojem `icr`, vysokou jistotou, 1 podáním historie, zadanými varováními, vznikem teď a platností 15 minut, návrhem z gramů (ICR 10.0, 30.0 g) a rozpisem (dávka na jídlo 3.0 U, korekce 0.0, cíl 6.0, ISF 1.7 `computed`); důvod, návrh z historie, historii výskytů, evidenci ISF a strop přidá jen, když jsou zadané. Podle výskytu jména ve zdroji ho používá 16 z 28 případů modulu (č. 4.1, 4.2, 4.3, 4.4, 4.8, 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19); dále registrace [`main.@group:5.@setUp:1`](#symbol-4edd79a5904bb6d1).

<a id="symbol-8d7ed71854672d6f"></a>
#### `_dekoduj`

**ID:** `SYMBOL-8d7ed71854672d6f` · **Umístění:** `169–173` · **Zmrazený rozsah (historie):** `168–172` · **Role:** pomocná definice

Doc komentář na ř. 169, deklarace na ř. 170: nahradí v textu zdroje únikové sekvence `\uXXXX` odpovídajícími znaky. Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 4.22, 4.23).

<a id="symbol-95f5854602b2478b"></a>
#### `_vlozGlykemii`

**ID:** `SYMBOL-95f5854602b2478b` · **Umístění:** `175–196` · **Zmrazený rozsah (historie):** `174–195` · **Role:** pomocná definice

Vloží do databáze měření glykémie v mmol/l s daným id, zdrojem, stářím a příznakem kalibrace (výchozí ne), uživatel 1. Podle výskytu jména ve zdroji ho používá 5 z 28 případů modulu (č. 4.24, 4.25, 4.26, 4.27, 4.28); dále registrace [`main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3).

<a id="symbol-86dbd12c644f1cd5"></a>
#### `main`

**ID:** `SYMBOL-86dbd12c644f1cd5` · **Umístění:** `198–1160` · **Zmrazený rozsah (historie):** `197–1159` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje `setUpAll` a 5 skupin; volajícím je testovací framework.

<a id="symbol-da64dfa23cb59a17"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-da64dfa23cb59a17` · **Volání:** ř. 201 · **Umístění:** `201–203` · **Zmrazený rozsah (historie):** `200–202` · **Role:** registrační kořen

Jednou před všemi případy registruje záložní hodnotu prázdné mapy pro `any()` knihovny mocktail.

<a id="symbol-cd4ea98aade9d957"></a>
#### `main.@group:1`

**ID:** `SYMBOL-cd4ea98aade9d957` · **Volání:** ř. 208 · **Umístění:** `208–440` · **Zmrazený rozsah (historie):** `207–439` · **Role:** registrační kořen

Skupina `Kontrakt V2c-B — DTO` registruje 8 případů (č. 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 4.8).

<a id="symbol-0f85a01db8adb09b"></a>
#### `main.@group:1.@test:6.slozeny`

**ID:** `SYMBOL-0f85a01db8adb09b` · **Umístění:** `371–372` · **Zmrazený rozsah (historie):** `370–371` · **Role:** lokální funkce případu · **Vlastník:** [`main.@group:1.@test:6`](#symbol-0af26f02ac11a711)

Lokální funkce případu 4.6: odebere z mapy evidence text a vrátí popis `IsfEvidence.fromJson`; případ ji volá na ř. 373–387.

<a id="symbol-35a01e5cd930f515"></a>
#### `main.@group:2`

**ID:** `SYMBOL-35a01e5cd930f515` · **Volání:** ř. 445 · **Umístění:** `445–844` · **Zmrazený rozsah (historie):** `444–843` · **Role:** registrační kořen

Skupina `Karta návrhu V2c-M` registruje `setUp`, `tearDown` a 11 případů (č. 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19) a definuje lokální funkce [`main.@group:2.dokresli`](#symbol-b205933c4c5bc2f5), [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05), [`main.@group:2.prepocitat`](#symbol-8d0df2a796fcee68). Proměnné skupiny: databáze, atrapy API a profilu a odpověď `odpoved`, kterou atrapa vrací.

<a id="symbol-1db3793ca45d12d3"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-1db3793ca45d12d3` · **Volání:** ř. 451 · **Umístění:** `451–495` · **Zmrazený rozsah (historie):** `450–494` · **Role:** registrační kořen

Před každým případem skupiny: prázdné mockované předvolby, vymazání registru nesouhlasu [`IsfNesouhlasRegistr.vymazat`](../mobile/isf-nesouhlas-dialog.md#symbol-c6fe99a346b1eb64), sbalený rozpis [`RozpisVypoctuStore`](../mobile/rozpis-davky.md#symbol-8d93bfabc47b9a9d) (komentář ř. 454–460: výchozí sbalený stav), databáze v paměti, atrapy [`MockBolusApi`](#symbol-e34575bc02c7f887) a [`MockProfileRepository`](#symbol-f5552367d30363ec) (uložení profilu vrátí prázdnou mapu, `suggest` vrátí `odpoved`), reset `GetIt` s registrací databáze a profilu a čerstvé měření 6.0 mmol/l ze zdroje `dexcom_share` před 2 minutami přes [`_vlozGlykemii`](#symbol-95f5854602b2478b).

<a id="symbol-64847e082d11d41b"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-64847e082d11d41b` · **Volání:** ř. 497 · **Umístění:** `497–502` · **Zmrazený rozsah (historie):** `496–501` · **Role:** registrační kořen

Po každém případu skupiny vymaže registr nesouhlasu, vrátí rozpis na výchozí hodnotu, resetuje `GetIt` a zavře databázi.

<a id="symbol-b205933c4c5bc2f5"></a>
#### `main.@group:2.dokresli`

**ID:** `SYMBOL-b205933c4c5bc2f5` · **Umístění:** `504–510` · **Zmrazený rozsah (historie):** `503–509` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-35a01e5cd930f515)

Lokální funkce skupiny: zavolá `pump`, `pump` o 50 ms, `pump` a `pump` o 300 ms (komentář: dialog po snímku a jeho animace). Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 4.12, 4.13); dále helpery [`main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05), [`main.@group:2.prepocitat`](#symbol-8d0df2a796fcee68).

<a id="symbol-e75e044c4ae33e05"></a>
#### `main.@group:2.pumpCard`

**ID:** `SYMBOL-e75e044c4ae33e05` · **Umístění:** `512–542` · **Zmrazený rozsah (historie):** `511–541` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-35a01e5cd930f515)

Lokální funkce skupiny: vytvoří `BolusCalculatorCubit` s atrapou API a DAO databáze, mimo falešný čas načte návrh pro jídlo 1, porci 1 a 30 g sacharidů, vykreslí `MaterialApp` s českým locale a kartou `MealInsightCard` (jídlo `Oběd`, porce 1, prázdné akce), dokreslí přes [`main.@group:2.dokresli`](#symbol-b205933c4c5bc2f5) a vrátí Cubit. Podle výskytu jména ve zdroji ho používá 11 z 28 případů modulu (č. 4.9, 4.10, 4.11, 4.12, 4.13, 4.14, 4.15, 4.16, 4.17, 4.18, 4.19).

<a id="symbol-8d0df2a796fcee68"></a>
#### `main.@group:2.prepocitat`

**ID:** `SYMBOL-8d0df2a796fcee68` · **Umístění:** `544–550` · **Zmrazený rozsah (historie):** `543–549` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:2`](#symbol-35a01e5cd930f515)

Lokální funkce skupiny: mimo falešný čas zavolá přepočet Cubitu a dokreslí přes [`main.@group:2.dokresli`](#symbol-b205933c4c5bc2f5). Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 4.10, 4.12).

<a id="symbol-f9f73ac6de6d9438"></a>
#### `main.@group:3`

**ID:** `SYMBOL-f9f73ac6de6d9438` · **Volání:** ř. 849 · **Umístění:** `849–919` · **Zmrazený rozsah (historie):** `848–918` · **Role:** registrační kořen

Skupina `NEW11 IsfNesouhlasHlidac` registruje 2 případy (č. 4.20, 4.21). Před a po každém případu registruje vymazání registru nesouhlasu odkazem na metodu (`setUp` a `tearDown` bez vlastní closure, proto bez vlastního ID).

<a id="symbol-20209d6fa2d6504d"></a>
#### `main.@group:4`

**ID:** `SYMBOL-20209d6fa2d6504d` · **Volání:** ř. 924 · **Umístění:** `924–965` · **Zmrazený rozsah (historie):** `923–964` · **Role:** registrační kořen

Skupina `NEW08 nápověda Priorita ISF` registruje 2 případy (č. 4.22, 4.23) a definuje lokální funkci [`main.@group:4.arbCs`](#symbol-cae7a45a7c646f7f). Komentář ř. 925–927 uvádí přesun textů nápovědy do lokalizace.

<a id="symbol-cae7a45a7c646f7f"></a>
#### `main.@group:4.arbCs`

**ID:** `SYMBOL-cae7a45a7c646f7f` · **Umístění:** `928–930` · **Zmrazený rozsah (historie):** `927–929` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-20209d6fa2d6504d)

Lokální funkce skupiny: načte `lib/l10n/app_cs.arb` jako JSON mapu. Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 4.22, 4.23).

<a id="symbol-0e19ec734a9dcf0d"></a>
#### `main.@group:5`

**ID:** `SYMBOL-0e19ec734a9dcf0d` · **Volání:** ř. 970 · **Umístění:** `970–1159` · **Zmrazený rozsah (historie):** `969–1158` · **Role:** registrační kořen

Skupina `V2a-5 trend bez ručních měření a kalibrací` registruje `setUp`, `tearDown` a 5 případů (č. 4.24, 4.25, 4.26, 4.27, 4.28) a definuje lokální funkci [`main.@group:5.spocitej`](#symbol-d297295e63de5b30). Proměnné skupiny: databáze, atrapa API a mapa pojmenovaných argumentů posledního požadavku `pozadavek`.

<a id="symbol-4edd79a5904bb6d1"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-4edd79a5904bb6d1` · **Volání:** ř. 975 · **Umístění:** `975–999` · **Zmrazený rozsah (historie):** `974–998` · **Role:** registrační kořen

Před každým případem skupiny: prázdné mockované předvolby, databáze v paměti, nová [`MockBolusApi`](#symbol-e34575bc02c7f887), prázdný `pozadavek` a předpis, že `suggest` uloží pojmenované argumenty do `pozadavek` a vrátí odpověď z [`_json`](#symbol-77d2976077fa586c); reset `GetIt` s registrací databáze.

<a id="symbol-f10dd5f4a7eac7b7"></a>
#### `main.@group:5.@tearDown:1`

**ID:** `SYMBOL-f10dd5f4a7eac7b7` · **Volání:** ř. 1001 · **Umístění:** `1001–1004` · **Zmrazený rozsah (historie):** `1000–1003` · **Role:** registrační kořen

Po každém případu skupiny reset `GetIt` a zavření databáze.

<a id="symbol-d297295e63de5b30"></a>
#### `main.@group:5.spocitej`

**ID:** `SYMBOL-d297295e63de5b30` · **Umístění:** `1006–1015` · **Zmrazený rozsah (historie):** `1005–1014` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-0e19ec734a9dcf0d)

Lokální funkce skupiny: vytvoří `BolusCalculatorCubit` s atrapou API a DAO databáze, načte návrh pro jídlo 1, porci 1 a 30 g sacharidů, ověří stav `BolusCalcReady` a Cubit zavře. Podle výskytu jména ve zdroji ho používají 4 z 28 případů modulu (č. 4.24, 4.25, 4.26, 4.27).

## Modul 5: `katalog_ai_zdroj_2026_10_12_test.dart`

**Zdroj:** `mobile/test/presentation/katalog_ai_zdroj_2026_10_12_test.dart`

Případy ověřují položky katalogu navržené AI (`source` = `ai`): potvrzení hodnot [`potvrditHodnotyAi`](../mobile/puvod-ai-jidla.md#symbol-6193932acc2b5a31) a úpravy [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) a [`ulozitUpravuZKatalogu`](../mobile/katalog-obrazovka.md#symbol-9be7bd3baec25cbc) nad databází Drift v paměti a frontou synchronizace, tělo požadavku [`SyncService.upravaJidlaKataloguPayload`](../mobile/katalog-potvrzeni-sync.md#symbol-73445ddfb4e3cc11) a jeho odeslání [`SyncService.pushUpravyJidelKataloguForTest`](../mobile/synchronizacni-sluzba.md#symbol-bd988db0c9ed7b24), parametr `source` v [`MealCatalogApiClient.importovat`](../mobile/jidlo-klient-a-stitky.md#symbol-03dfe98522dd2605), náhled [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) a obrazovku [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) a štítek „AI odhad“ na obrazovkách [`MealsCatalogPage`](../mobile/katalog-obrazovka.md#symbol-0a9a38bf27313489), [`FoodDetailPage`](../mobile/detail-jidla.md#symbol-37b7071485d0f3fb) a [`QuickAddPage`](../mobile/rychle-pridani.md#symbol-ed0d51f282fab99b). Server zastupují atrapy Dio s interceptorem, které odpovídají v paměti, a dvojník [`_FakeImportApi`](#symbol-59a59cd93fc36a85). Doc komentář na ř. 1–27 je připojený k direktivě `library`: shrnuje rozhodnutí majitele z 11. 10. 2026 a modelovou situaci (štítek zmizí po potvrzení, sacharidy zůstanou 30 g); věty o stavu před U5-2 jsou historie. Hodnoty výživy ani dávka se nemění: případy kontrolují, že sacharidy po potvrzení zůstanou.

### Dohledatelné test cases

<a id="symbol-9b055850664a3ded"></a>
#### 5.1 Potvrzení AI položky: lokálně `manual` a záznam ve frontě

**ID:** `SYMBOL-9b055850664a3ded` · **Volání `test`:** ř. 206 · **Callback:** `206–218` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `potvrzeni_ai_polozky_lokalne_manual_a_fronta_2026_10_12`

**Příprava:** Přes [`_vlozJidlo`](#symbol-a657e14189c32f1d) položka `Snickers` se zdrojem `ai` (30 g sacharidů, 250 kcal); [`potvrditHodnotyAi`](../mobile/puvod-ai-jidla.md#symbol-6193932acc2b5a31).

**Požadovaný assert contract:** Potvrzení vrátí ano; položka má zdroj `manual`, sacharidy 30 a 250 kcal; fronta z [`_fronta`](#symbol-464f944433e5d24a) má právě 1 záznam s operací `SyncService.operacePotvrzeniAi`.

**Meze:** Jen lokální zápis a fronta; odeslání na server zkouší skupina B. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-21c54f1dd242a22d"></a>
#### 5.2 Potvrzení položky, která není z AI, nic nezapíše

**ID:** `SYMBOL-21c54f1dd242a22d` · **Volání `test`:** ř. 220 · **Callback:** `220–225` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `potvrzeni_ne_ai_polozky_nic_nezapise_2026_10_12`

**Příprava:** Přes [`_vlozJidlo`](#symbol-a657e14189c32f1d) položka `Rohlík` se zdrojem `import`; potvrzení.

**Požadovaný assert contract:** Potvrzení vrátí ne, zdroj zůstane `import` a fronta z [`_fronta`](#symbol-464f944433e5d24a) je prázdná.

**Meze:** Jen zdroj `import`. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-45cf8b1858538306"></a>
#### 5.3 Úprava výživy AI položky ji přepne na `manual`

**ID:** `SYMBOL-45cf8b1858538306` · **Volání `test`:** ř. 227 · **Callback:** `227–244` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `uprava_vyzivy_ai_polozky_preklopi_na_manual_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) se jménem `Snickers` a sacharidy 31.5 g.

**Požadovaný assert contract:** Zdroj je `manual`, sacharidy 31.5 a jediný záznam fronty z [`_fronta`](#symbol-464f944433e5d24a) má operaci `operacePotvrzeniAi`.

**Meze:** Komentář důvodu (dřív zůstávalo `ai`) je historie. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-1f119fd19766f08e"></a>
#### 5.4 Úprava z dialogu katalogu přepne AI položku

**ID:** `SYMBOL-1f119fd19766f08e` · **Volání `test`:** ř. 246 · **Callback:** `246–254` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `uprava_z_dialogu_katalogu_ai_polozky_preklopi_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`ulozitUpravuZKatalogu`](../mobile/katalog-obrazovka.md#symbol-9be7bd3baec25cbc) s energií 260 kcal.

**Požadovaný assert contract:** Zdroj je `manual`.

**Meze:** Fronta se v tomto případu nekontroluje. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-27dce2c17c1ad6d1"></a>
#### 5.5 Jen přejmenování AI položky štítek nechá

**ID:** `SYMBOL-27dce2c17c1ad6d1` · **Volání `test`:** ř. 256 · **Callback:** `256–277` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `jen_prejmenovani_ai_polozky_stitek_nechava_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) s novým jménem a stejnými hodnotami výživy a porce jako v databázi (30 g, 250 kcal, 50 g, porce 1 `ks`).

**Požadovaný assert contract:** Zdroj zůstane `ai` a jediný záznam fronty z [`_fronta`](#symbol-464f944433e5d24a) má operaci `SyncService.operaceUprava`.

**Meze:** Komentář ř. 261–262 zdůvodňuje, proč to není potvrzení (DK11). Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-ea91de2fee194bed"></a>
#### 5.6 Úprava položky, která není z AI, `source` neposílá

**ID:** `SYMBOL-ea91de2fee194bed` · **Volání `test`:** ř. 279 · **Callback:** `279–294` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `uprava_ne_ai_polozky_source_neposila_2026_10_12`

**Příprava:** Položka `Knedlík` se zdrojem `manual` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) se sacharidy 20 g.

**Požadovaný assert contract:** Jediný záznam fronty z [`_fronta`](#symbol-464f944433e5d24a) má operaci `operaceUprava`; [`SyncService.upravaJidlaKataloguPayload`](../mobile/katalog-potvrzeni-sync.md#symbol-73445ddfb4e3cc11) pro uloženou položku nemá klíč `source`.

**Meze:** Tělo se jen sestaví; neodesílá se. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-5ed5210d12ce1d76"></a>
#### 5.7 Další úprava před odesláním potvrzení neztratí

**ID:** `SYMBOL-5ed5210d12ce1d76` · **Volání `test`:** ř. 296 · **Callback:** `297–309` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `dalsi_uprava_pred_odeslanim_potvrzeni_neztrati_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); potvrzení a pak [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) s novým jménem (komentář: offline před synchronizací).

**Požadovaný assert contract:** Fronta z [`_fronta`](#symbol-464f944433e5d24a) má právě 1 záznam a jeho operace zůstane `operacePotvrzeniAi`.

**Meze:** Offline stav se nesimuluje; jde jen o pořadí lokálních zápisů. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-032cd81735c3dd8c"></a>
#### 5.8 Tělo potvrzení obsahuje `source` `manual`

**ID:** `SYMBOL-032cd81735c3dd8c` · **Volání `test`:** ř. 311 · **Callback:** `311–317` · **Skupina:** [`main.@group:1`](#symbol-8a8657c8e911e0bf) · **Původní název:** `payload_potvrzeni_obsahuje_source_manual_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `manual` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); tělo [`SyncService.upravaJidlaKataloguPayload`](../mobile/katalog-potvrzeni-sync.md#symbol-73445ddfb4e3cc11) s příznakem potvrzení AI.

**Požadovaný assert contract:** Tělo má `source` = `manual` a `carbs_grams` = 30.

**Meze:** Jen sestavení těla. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-3f3c373385396a84"></a>
#### 5.9 Potvrzení odejde jako PUT se `source` `manual`

**ID:** `SYMBOL-3f3c373385396a84` · **Volání `test`:** ř. 375 · **Callback:** `375–387` · **Skupina:** [`main.@group:2`](#symbol-9b0d1d980830e79d) · **Původní název:** `potvrzeni_odejde_put_se_source_manual_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` a serverovým id 77 z [`_vlozJidlo`](#symbol-a657e14189c32f1d); potvrzení a jedno odeslání fronty.

**Požadovaný assert contract:** Atrapa Dio zachytí právě 1 PUT, jeho tělo má `source` `manual` a `carbs_grams` 30 a fronta z [`_fronta`](#symbol-464f944433e5d24a) je prázdná.

**Meze:** Cesta PUT se nekontroluje; odpověď je atrapa. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-214420199840f539"></a>
#### 5.10 Běžná úprava odejde bez `source`

**ID:** `SYMBOL-214420199840f539` · **Volání `test`:** ř. 389 · **Callback:** `389–403` · **Skupina:** [`main.@group:2`](#symbol-9b0d1d980830e79d) · **Původní název:** `bezna_uprava_put_bez_source_2026_10_12`

**Příprava:** Položka `Knedlík` se zdrojem `manual` a id 77 z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`ulozitJidloKatalogu`](../mobile/detail-jidla.md#symbol-64c197570bc6edf6) se sacharidy 20 g a odeslání fronty.

**Požadovaný assert contract:** Tělo jediného PUT nemá klíč `source`.

**Meze:** Ostatní pole těla se nekontrolují. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-65d696f54e3cef24"></a>
#### 5.11 Starší server vrátí `ai`: žádná smyčka

**ID:** `SYMBOL-65d696f54e3cef24` · **Volání `test`:** ř. 405 · **Callback:** `405–416` · **Skupina:** [`main.@group:2`](#symbol-9b0d1d980830e79d) · **Původní název:** `stary_server_vrati_ai_zadna_smycka_2026_10_12`

**Příprava:** Atrapa odpovídá se zdrojem `ai` (komentář: server bez U5-1 `source` ignoruje); položka `Snickers` se zdrojem `ai` a id 77; potvrzení, odeslání fronty a jeho opakování.

**Požadovaný assert contract:** Atrapa zachytí právě 1 PUT a fronta z [`_fronta`](#symbol-464f944433e5d24a) je prázdná.

**Meze:** Chování skutečného serveru se nezkouší; jen odpověď atrapy. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-ea377d665c16527f"></a>
#### 5.12 Import bez zdroje `source` neposílá

**ID:** `SYMBOL-ea377d665c16527f` · **Volání `test`:** ř. 447 · **Callback:** `447–450` · **Skupina:** [`main.@group:3`](#symbol-f9497815328fde81) · **Původní název:** `import_bez_zdroje_source_neposila_2026_10_12`

**Příprava:** [`MealCatalogApiClient.importovat`](../mobile/jidlo-klient-a-stitky.md#symbol-03dfe98522dd2605) nad obálkou z [`_obalka`](#symbol-5e35a399b97977b9) s položkou `Rohlík`, náhled (`dryRun` ano).

**Požadovaný assert contract:** Jediný zachycený dotaz nemá klíč `source`.

**Meze:** Jen parametry dotazu. Vazba: parametr dotazu importu nemá vlastní CALC kartu; případ ověřuje jen dotaz zachycený atrapou Dio.

<a id="symbol-fd3b724f790d0d17"></a>
#### 5.13 Import ze zdroje AI pošle `source` `ai`

**ID:** `SYMBOL-fd3b724f790d0d17` · **Volání `test`:** ř. 452 · **Callback:** `452–459` · **Skupina:** [`main.@group:3`](#symbol-f9497815328fde81) · **Původní název:** `import_ze_zdroje_ai_posle_source_ai_2026_10_12`

**Příprava:** [`MealCatalogApiClient.importovat`](../mobile/jidlo-klient-a-stitky.md#symbol-03dfe98522dd2605) nad obálkou z [`_obalka`](#symbol-5e35a399b97977b9) s položkou `Snickers`, náhled a zdroj `kZdrojImportuAi`.

**Požadovaný assert contract:** Jediný zachycený dotaz má `source` = `ai`.

**Meze:** Jen parametry dotazu. Vazba: parametr dotazu importu nemá vlastní CALC kartu; případ ověřuje jen dotaz zachycený atrapou Dio.

<a id="symbol-106bf56911a78b77"></a>
#### 5.14 Náhled ze zdroje AI: varování a duplicitu jen přeskočit

**ID:** `SYMBOL-106bf56911a78b77` · **Volání `test`:** ř. 464 · **Callback:** `465–483` · **Skupina:** [`main.@group:4`](#symbol-259bfed52d0ebbf8) · **Původní název:** `sestavit_nahled_ai_varovani_a_duplicita_jen_preskocit_2026_10_12`

**Příprava:** [`sestavitNahled`](../mobile/katalog-format.md#symbol-de59ee9d8d9e6b14) nad obálkou z [`_obalka`](#symbol-5e35a399b97977b9) (`Snickers`, `Rohlík`) s existující položkou `Rohlík`, jednou se zdrojem AI a jednou bez něj.

**Požadovaný assert contract:** Se zdrojem AI má řádek 0 varování `zdroj_ai`, řádek 1 nejde vybrat a má chybu `duplicate_existing`; bez zdroje AI řádek 0 varování `zdroj_ai` nemá a řádek 1 má stav `StavRadku.duplicita`.

**Meze:** Důvod (u AI se nedoplňují prázdná pole existující položky) je jen v textu důvodu aserce. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

<a id="symbol-bac8672f49d80e38"></a>
#### 5.15 Náhled ze zdroje AI má pruh varování a import pošle `source` `ai`

**ID:** `SYMBOL-bac8672f49d80e38` · **Volání `testWidgets`:** ř. 485 · **Callback:** `486–516` · **Skupina:** [`main.@group:4`](#symbol-259bfed52d0ebbf8) · **Původní název:** `nahled_ai_pruh_varovani_a_import_se_source_ai_2026_10_12`

**Příprava:** [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) přes [`_wrap`](#symbol-d13e2f1ef2298056) s dvojníkem [`_FakeImportApi`](#symbol-59a59cd93fc36a85), online, telefonem s `Rohlík`, počátečním dokumentem z [`_obalka`](#symbol-5e35a399b97977b9) (`Snickers`, `Rohlík`) a zdrojem `ZdrojImportu.ai`; snímky přes [`_pumpPar`](#symbol-37b867346a47e66e).

**Požadovaný assert contract:** Prvky `t2c_import_nahled`, `u5_nahled_ai_pruh`, `t2c_varovani_0_zdroj_ai` a `t2c_odmitnuto_1` jsou každý právě jednou; po klepnutí na `t2c_importovat` dvojník zaznamenal zdroje `ai` a `ai` (náhled i ostrý import).

**Meze:** Výsledek importu je pevný ze dvojníka. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

<a id="symbol-bdbd53edbd4fbf6e"></a>
#### 5.16 Náhled ze souboru je bez pruhu AI

**ID:** `SYMBOL-bdbd53edbd4fbf6e` · **Volání `testWidgets`:** ř. 518 · **Callback:** `518–538` · **Skupina:** [`main.@group:4`](#symbol-259bfed52d0ebbf8) · **Původní název:** `nahled_ze_souboru_bez_ai_pruhu_2026_10_12`

**Příprava:** Stejná obrazovka bez zdroje, s prázdným telefonem a dokumentem z [`_obalka`](#symbol-5e35a399b97977b9) jen se `Snickers`; dvojník [`_FakeImportApi`](#symbol-59a59cd93fc36a85).

**Požadovaný assert contract:** Pruh `u5_nahled_ai_pruh` ani varování `t2c_varovani_0_zdroj_ai` nejsou; po importu dvojník zaznamenal zdroje `import` a `import`.

**Meze:** Jen tento dokument. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

<a id="symbol-fdfc6edf9e674b8f"></a>
#### 5.17 Katalog: štítek jen u AI položky

**ID:** `SYMBOL-fdfc6edf9e674b8f` · **Volání `testWidgets`:** ř. 543 · **Callback:** `543–558` · **Skupina:** [`main.@group:5`](#symbol-5257a276758f7543) · **Původní název:** `katalog_stitek_jen_u_ai_polozky_2026_10_12`

**Příprava:** Registrace `ApiClient` z [`_prazdneApi`](#symbol-00535a9f23092752); přes [`_vlozJidlo`](#symbol-a657e14189c32f1d) položky `Snickers` (`ai`), `Knedlík` (`manual`) a `Rohlík` (`import`); obrazovka [`MealsCatalogPage`](../mobile/katalog-obrazovka.md#symbol-0a9a38bf27313489) přes [`_wrap`](#symbol-d13e2f1ef2298056) a [`_pumpPar`](#symbol-37b867346a47e66e) (6 snímků).

**Požadovaný assert contract:** Text `Snickers` je právě jednou, štítek `u5_znacka_ai` je právě jeden a text `AI odhad` je právě jednou.

**Meze:** Že štítek patří právě ke `Snickers`, se zjišťuje jen počtem. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-d17c3a419169f14e"></a>
#### 5.18 Detail AI položky: pruh, potvrzení hodnot a štítek zmizí

**ID:** `SYMBOL-d17c3a419169f14e` · **Volání `testWidgets`:** ř. 560 · **Callback:** `561–601` · **Skupina:** [`main.@group:5`](#symbol-5257a276758f7543) · **Původní název:** `detail_ai_pruh_potvrdit_hodnoty_stitek_zmizi_2026_10_12`

**Příprava:** Položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`FoodDetailPage`](../mobile/detail-jidla.md#symbol-37b7071485d0f3fb) přes [`_wrap`](#symbol-d13e2f1ef2298056); čekání [`_pockat`](#symbol-ebcfb416d5882e99) a [`_pumpPar`](#symbol-37b867346a47e66e); klepnutí na `u5_potvrdit_hodnoty` a v dialogu na `u5_potvrdit_ano`.

**Požadovaný assert contract:** Před potvrzením jsou pruh `u5_ai_pruh_detail`, štítek `u5_znacka_ai` a text `Makroživiny odhadnuté nebo nalezené pomocí AI` každý právě jednou; dialog `u5_potvrdit_dialog` s textem obsahujícím `Zkontrolovali jste makroživiny podle obalu?` je právě jednou; po potvrzení má položka zdroj `manual`, jediný záznam fronty z [`_fronta`](#symbol-464f944433e5d24a) operaci `operacePotvrzeniAi` a pruh ani štítek už nejsou.

**Meze:** Hodnoty výživy po potvrzení se tu nekontrolují (dokládá je případ 5.1). Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-a5467555d10b8e23"></a>
#### 5.19 Detail ruční položky je bez pruhu AI

**ID:** `SYMBOL-a5467555d10b8e23` · **Volání `testWidgets`:** ř. 603 · **Callback:** `604–615` · **Skupina:** [`main.@group:5`](#symbol-5257a276758f7543) · **Původní název:** `detail_bez_ai_pruhu_u_rucni_polozky_2026_10_12`

**Příprava:** Položka `Knedlík` se zdrojem `manual` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`FoodDetailPage`](../mobile/detail-jidla.md#symbol-37b7071485d0f3fb) přes [`_wrap`](#symbol-d13e2f1ef2298056), [`_pockat`](#symbol-ebcfb416d5882e99) a [`_pumpPar`](#symbol-37b867346a47e66e).

**Požadovaný assert contract:** Text `Knedlík` se najde a pruh ani štítek AI nejsou.

**Meze:** Jen zdroj `manual`. Vazba: [CALC-MOBILE-AI-ORIGIN-CHANGE](../../technika/potvrzeni-ai-hodnot.md).

<a id="symbol-420713aab7c62353"></a>
#### 5.20 Rychlé přidání: AI jídlo je bez štítku

**ID:** `SYMBOL-420713aab7c62353` · **Volání `testWidgets`:** ř. 617 · **Callback:** `618–640` · **Skupina:** [`main.@group:5`](#symbol-5257a276758f7543) · **Původní název:** `rychle_pridani_ai_jidlo_bez_stitku_2026_10_12`

**Příprava:** Registrace atrapy synchronizace, repozitářů jídel a událostí nad databází a `AccountScope`; položka `Snickers` se zdrojem `ai` z [`_vlozJidlo`](#symbol-a657e14189c32f1d); [`QuickAddPage`](../mobile/rychle-pridani.md#symbol-ed0d51f282fab99b) přes [`_wrap`](#symbol-d13e2f1ef2298056), [`_pockat`](#symbol-ebcfb416d5882e99) a [`_pumpPar`](#symbol-37b867346a47e66e) (6 snímků).

**Požadovaný assert contract:** Text obsahující `Snickers` se najde; štítek `u5_znacka_ai` ani text `AI odhad` nejsou.

**Meze:** Kalkulačka ani nabídka dávky se nevykreslují; jen výběr jídla. Vazba: zobrazení štítku původu AI nemá vlastní CALC kartu; případ ověřuje jen přítomnost prvků na obrazovce nebo textu ve zdroji.

<a id="symbol-4b2226d81a493e4b"></a>
#### 5.21 Výběr jídla pro dávku nemá štítek AI ani ve zdroji

**ID:** `SYMBOL-4b2226d81a493e4b` · **Volání `test`:** ř. 642 · **Callback:** `642–670` · **Skupina:** [`main.@group:5`](#symbol-5257a276758f7543) · **Původní název:** `vyber_pro_davku_nema_stitek_ai_staticky_2026_10_12`

**Příprava:** Seznam souborů: všechny soubory `.dart` v `lib/presentation/pages/quick_add` a dále `meal_insight_card.dart`, `meal_detail_page.dart` a `food_search_page.dart`.

**Požadovaný assert contract:** Seznam má víc než 3 soubory a žádný soubor neobsahuje `ZAiZnacka`, `u5AiBadge`, `u5_znacka_ai`, `jeZdrojAi` ani `puvod_ai_jidla`.

**Meze:** Textová kontrola zdroje s cestou relativní k pracovnímu adresáři `mobile`; soubory se zde nečetly a jiná jména štítku by kontrola nezachytila. Vazba: zobrazení štítku původu AI nemá vlastní CALC kartu; případ ověřuje jen přítomnost prvků na obrazovce nebo textu ve zdroji.

### Vlastní pomocné definice a registrace

<a id="symbol-3830e670f65dbd4b"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-3830e670f65dbd4b` · **Umístění:** `65` · **Role:** atrapa nebo třída na oko

Atrapa `ApiClient` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nepoužívá přímo; používá ho helper [`_prazdneApi`](#symbol-00535a9f23092752).

<a id="symbol-da96f5d135217d95"></a>
#### `_MockConnectivity`

**ID:** `SYMBOL-da96f5d135217d95` · **Umístění:** `67` · **Role:** atrapa nebo třída na oko

Atrapa `ConnectivityService` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nepoužívá přímo; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-693c20e1e0b0ae6f).

<a id="symbol-f59563e483e106a6"></a>
#### `_testDb`

**ID:** `SYMBOL-f59563e483e106a6` · **Umístění:** `69–74` · **Role:** pomocná definice

Vytvoří testovací `AppDatabase` nad databází Drift v paměti se synchronním zavíráním proudů. Podle výskytu jména ve zdroji ho žádný z 21 případů modulu nepoužívá přímo; používá ho registrace [`main.@setUp:1`](#symbol-a0ff57f7649edbcb).

<a id="symbol-d13e2f1ef2298056"></a>
#### `_wrap`

**ID:** `SYMBOL-d13e2f1ef2298056` · **Umístění:** `76–81` · **Role:** pomocná definice

Obalí zadanou obrazovku do `MaterialApp` s českým locale a delegáty překladů. Podle výskytu jména ve zdroji ho používá 6 z 21 případů modulu (č. 5.15, 5.16, 5.17, 5.18, 5.19, 5.20).

<a id="symbol-37b867346a47e66e"></a>
#### `_pumpPar`

**ID:** `SYMBOL-37b867346a47e66e` · **Umístění:** `83–88` · **Role:** pomocná definice

Doc komentář na ř. 83, deklarace na ř. 84: zavolá `pump` po 60 ms zadaný počet krát (výchozí 4) místo `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 21 případů modulu (č. 5.15, 5.16, 5.17, 5.18, 5.19, 5.20).

<a id="symbol-ebcfb416d5882e99"></a>
#### `_pockat`

**ID:** `SYMBOL-ebcfb416d5882e99` · **Umístění:** `90–93` · **Role:** pomocná definice

Doc komentář na ř. 90, deklarace na ř. 91: mimo falešný čas počká 100 ms, aby doběhlo skutečné I/O. Podle výskytu jména ve zdroji ho používají 3 z 21 případů modulu (č. 5.18, 5.19, 5.20).

<a id="symbol-00535a9f23092752"></a>
#### `_prazdneApi`

**ID:** `SYMBOL-00535a9f23092752` · **Umístění:** `95–112` · **Role:** pomocná definice

Doc komentář na ř. 95, deklarace na ř. 96: vytvoří `Dio` s interceptorem, který kterýkoli požadavek vyřídí v paměti odpovědí 200 s prázdným seznamem, a atrapu [`_MockApiClient`](#symbol-3830e670f65dbd4b), jejíž `dio` vrací tento `Dio`. Podle výskytu jména ve zdroji ho používá 1 z 21 případů modulu (č. 5.17).

<a id="symbol-a657e14189c32f1d"></a>
#### `_vlozJidlo`

**ID:** `SYMBOL-a657e14189c32f1d` · **Umístění:** `114–136` · **Role:** pomocná definice

Vloží do databáze položku katalogu se jménem, zdrojem, volitelným serverovým id a sacharidy (výchozí 30 g), porcí 1 `ks`, 250 kcal a hmotností porce 50 g; vrátí lokální id. Podle výskytu jména ve zdroji ho používá 15 z 21 případů modulu (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8, 5.9, 5.10, 5.11, 5.17, 5.18, 5.19, 5.20).

<a id="symbol-464f944433e5d24a"></a>
#### `_fronta`

**ID:** `SYMBOL-464f944433e5d24a` · **Umístění:** `138–141` · **Role:** pomocná definice

Vrátí řádky fronty synchronizace s typem entity `SyncService.frontaJidloKatalogu`. Podle výskytu jména ve zdroji ho používá 9 z 21 případů modulu (č. 5.1, 5.2, 5.3, 5.5, 5.6, 5.7, 5.9, 5.11, 5.18).

<a id="symbol-59a59cd93fc36a85"></a>
#### `_FakeImportApi`

**ID:** `SYMBOL-59a59cd93fc36a85` · **Umístění:** `143–169` · **Role:** atrapa nebo třída na oko

Dvojník `MealCatalogApiClient` bez sítě v metodě importu: zaznamenává zdroj každého volání do seznamu `zdroje`. Podle výskytu jména ve zdroji ho používají 2 z 21 případů modulu (č. 5.15, 5.16).

<a id="symbol-e563cd73b010b8ba"></a>
#### `_FakeImportApi.new`

**ID:** `SYMBOL-e563cd73b010b8ba` · **Umístění:** `144` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeImportApi`](#symbol-59a59cd93fc36a85)

Konstruktor předá rodiči nový `Dio()`.

<a id="symbol-a50fb6d31f23a4ac"></a>
#### `_FakeImportApi.importovat`

**ID:** `SYMBOL-a50fb6d31f23a4ac` · **Umístění:** `148–168` · **Role:** člen třídy · **Vlastník:** [`_FakeImportApi`](#symbol-59a59cd93fc36a85)

Přidá zdroj do `zdroje` a vrátí výsledek s příznakem náhledu a položkou `created` pro každou položku souboru (index a jméno).

<a id="symbol-5e35a399b97977b9"></a>
#### `_obalka`

**ID:** `SYMBOL-5e35a399b97977b9` · **Umístění:** `171–184` · **Role:** pomocná definice

Vrátí obálku katalogu (`kFormatKatalogu`, `kVerzeKatalogu`) s položkou pro každé jméno: porce 1 `ks`, 50 g, 30 g sacharidů. Podle výskytu jména ve zdroji ho používá 5 z 21 případů modulu (č. 5.12, 5.13, 5.14, 5.15, 5.16).

<a id="symbol-6972eef6e3158ad6"></a>
#### `main`

**ID:** `SYMBOL-6972eef6e3158ad6` · **Umístění:** `186–672` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu, vypne varování Drift o více databázích a deklaruje pozdě nastavovanou databázi. Lokální `void main()` registruje `setUp`, `tearDown` a 5 skupin; volajícím je testovací framework.

<a id="symbol-a0ff57f7649edbcb"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-a0ff57f7649edbcb` · **Volání:** ř. 192 · **Umístění:** `192–197` · **Role:** registrační kořen

Před každým případem: prázdné mockované předvolby, databáze z [`_testDb`](#symbol-f59563e483e106a6), reset `GetIt` a registrace databáze.

<a id="symbol-ea624eb41dd48396"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-ea624eb41dd48396` · **Volání:** ř. 199 · **Umístění:** `199–202` · **Role:** registrační kořen

Po každém případu reset `GetIt` a zavření databáze.

<a id="symbol-8a8657c8e911e0bf"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8a8657c8e911e0bf` · **Volání:** ř. 205 · **Umístění:** `205–318` · **Role:** registrační kořen

Skupina `A. potvrzení / úprava AI položky (lokálně + fronta)` registruje 8 případů (č. 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7, 5.8).

<a id="symbol-9b0d1d980830e79d"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9b0d1d980830e79d` · **Volání:** ř. 321 · **Umístění:** `321–417` · **Role:** registrační kořen

Skupina `B. odeslání na server (PUT /meals/{id})` registruje `setUp`, `tearDown` a 3 případy (č. 5.9, 5.10, 5.11). Proměnné skupiny: seznam zachycených PUT, služba synchronizace a zdroj, který atrapa vrací.

<a id="symbol-693c20e1e0b0ae6f"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-693c20e1e0b0ae6f` · **Volání:** ř. 326 · **Umístění:** `326–371` · **Role:** registrační kořen

Před každým případem skupiny: prázdný seznam PUT, vracený zdroj `manual`, `Dio` s interceptorem (PUT zaznamená a odpoví 200 s tělem, id 77 a vraceným zdrojem; jiné požadavky odpoví prázdným seznamem), atrapa [`_MockConnectivity`](#symbol-da96f5d135217d95) online s prázdným proudem změn a `SyncService` s tímto `Dio`, databází, atrapou nastavení a DAO glykémie a inzulinu.

<a id="symbol-1b2ccde3da67032f"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-1b2ccde3da67032f` · **Volání:** ř. 373 · **Umístění:** `373` · **Role:** registrační kořen

Po každém případu skupiny ukončí službu synchronizace.

<a id="symbol-f9497815328fde81"></a>
#### `main.@group:3`

**ID:** `SYMBOL-f9497815328fde81` · **Volání:** ř. 420 · **Umístění:** `420–460` · **Role:** registrační kořen

Skupina `C. API klient importu (?source=ai)` registruje `setUp` a 2 případy (č. 5.12, 5.13). Proměnné skupiny: seznam zachycených parametrů dotazu a klient importu.

<a id="symbol-ba5739795338d3fd"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-ba5739795338d3fd` · **Volání:** ř. 424 · **Umístění:** `424–445` · **Role:** registrační kořen

Před každým případem skupiny: prázdný seznam dotazů a `MealCatalogApiClient` s `Dio`, jehož interceptor zaznamená parametry dotazu a odpoví 200 s náhledem bez položek.

<a id="symbol-259bfed52d0ebbf8"></a>
#### `main.@group:4`

**ID:** `SYMBOL-259bfed52d0ebbf8` · **Volání:** ř. 463 · **Umístění:** `463–539` · **Role:** registrační kořen

Skupina `D. náhled importu ze zdroje AI` registruje 3 případy (č. 5.14, 5.15, 5.16).

<a id="symbol-5257a276758f7543"></a>
#### `main.@group:5`

**ID:** `SYMBOL-5257a276758f7543` · **Volání:** ř. 542 · **Umístění:** `542–671` · **Role:** registrační kořen

Skupina `E. kde štítek JE a kde ⛔ NENÍ` registruje 5 případů (č. 5.17, 5.18, 5.19, 5.20, 5.21).

## Modul 6: `katalog_import_odhad_2026_10_11_test.dart`

**Zdroj:** `mobile/test/presentation/katalog_import_odhad_2026_10_11_test.dart`

Jediný případ vloží do obrazovky [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) odpověď chatu ze schránky: text okolo bloku kódu označeného `json` s katalogem o položce `Rohlík` a položce `Guláš domácí (odhad)`. Schránka je podvržená obsluhou platformního kanálu, server zastupuje dvojník [`_FakeApi`](#symbol-496e875d024bc5a4), který jen počítá volání. Doc komentář na ř. 1–12 je připojený k direktivě `library`: popisuje záměr U4-K (náhled i s textem okolo bloku, žluté varování u odhadu, které neblokuje) a stav před opravou; ten je historie.

### Dohledatelné test cases

<a id="symbol-50842be8f593df6d"></a>
#### 6.1 Vložená odpověď chatu s blokem JSON dá náhled a položka s odhadem má žluté varování

**ID:** `SYMBOL-50842be8f593df6d` · **Volání `testWidgets`:** ř. 68 · **Callback:** `70–122` · **Původní název:** `⭐ vlozena_odpoved_chatu_s_blokem_a_odhad_ma_zlute_varovani_2026_10_11`

**Příprava:** Plocha 1200 × 3000 při poměru pixelů 1.0 (vrácení v úklidu); obsluha kanálu `SystemChannels.platform` vrátí pro `Clipboard.getData` text odpovědi chatu, jinak `null` (zrušení v úklidu); obrazovka s českým locale, dvojníkem [`_FakeApi`](#symbol-496e875d024bc5a4), prázdným telefonem a stavem online; klepnutí na `t2c_vlozit_schranka`.

**Požadovaný assert contract:** Chyba souboru `t2c_chyba_souboru` není a náhled `t2c_import_nahled` je právě jeden; varování `t2c_varovani_1_odhad_ai` je právě jedno a `t2c_varovani_0_odhad_ai` není; text `t2cWarnAiEstimate` z českých překladů je právě jednou a obsahuje `ověřte`; řádek `t2c_radek_1` je zaškrtnutý a jde měnit; dvojník nebyl volán (komentář: náhled je jen v telefonu).

**Meze:** Barva varování se nekontroluje (žlutá je jen v komentáři a názvu); importní tlačítko se nestiskne. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

### Vlastní pomocné definice a registrace

<a id="symbol-496e875d024bc5a4"></a>
#### `_FakeApi`

**ID:** `SYMBOL-496e875d024bc5a4` · **Umístění:** `26–41` · **Role:** atrapa nebo třída na oko

Dvojník `MealCatalogApiClient`: metoda importu jen počítá volání v `volani` a vrátí prázdný výsledek. Podle výskytu jména ve zdroji ho používá jediný případ modulu.

<a id="symbol-064d9cd6c374376e"></a>
#### `_FakeApi.new`

**ID:** `SYMBOL-064d9cd6c374376e` · **Umístění:** `27` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeApi`](#symbol-496e875d024bc5a4)

Konstruktor předá rodiči nový `Dio()`.

<a id="symbol-d857dac15d0e9d33"></a>
#### `_FakeApi.importovat`

**ID:** `SYMBOL-d857dac15d0e9d33` · **Umístění:** `31–40` · **Role:** člen třídy · **Vlastník:** [`_FakeApi`](#symbol-496e875d024bc5a4)

Zvýší `volani` a vrátí `VysledekImportu` s příznakem náhledu a bez položek; volitelný zdroj (komentář: nový parametr U5-2) nečte.

<a id="symbol-1980b9fa99d4fb7f"></a>
#### `main`

**ID:** `SYMBOL-1980b9fa99d4fb7f` · **Umístění:** `65–123` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 1 případ na nejvyšší úrovni; volajícím je testovací framework.

## Modul 7: `katalog_import_stranka_2026_09_29_test.dart`

**Zdroj:** `mobile/test/presentation/katalog_import_stranka_2026_09_29_test.dart`

Případy ověřují obrazovku [`MealCatalogImportPage`](../mobile/import-obrazovka.md#symbol-63a7de8ff7103959) pro import katalogu z AI: výběr souboru přes dvojník [`_FakePicker`](#symbol-87fc717ad541c748), náhled se zaškrtávátky, duplicitami, odmítnutými položkami a varováními, náhled a ostrý import přes dvojník serveru [`_FakeApi`](#symbol-a6bdff0782860c9f), stav offline a chyby souboru; dále klienta [`MealCatalogApiClient.exportovat`](../mobile/jidlo-klient-a-stitky.md#symbol-5b5cf75e6339170b) a [`MealCatalogApiClient.importovat`](../mobile/jidlo-klient-a-stitky.md#symbol-03dfe98522dd2605) nad `Dio` s interceptorem, který odpovídá v paměti. Soubor katalogu je proměnná modulu `kSoubor` se 4 položkami (`Rohlík`, `Knedlík`, položka se jménem `<script>x</script>` bez sacharidů a `Rýže` s energií 400 kcal na porci 100 g). Doc komentář na ř. 1–9 je připojený k direktivě `library`; věta „Dnes spadne“ popisuje stav před T2-C.

### Dohledatelné test cases

<a id="symbol-2b555caa3d1c0c2a"></a>
#### 7.1 Náhled: nové zaškrtnuté, duplicita ne, odmítnutá s důvodem, žluté varování

**ID:** `SYMBOL-2b555caa3d1c0c2a` · **Volání `testWidgets`:** ř. 146 · **Callback:** `147–169` · **Původní název:** `⭐ náhled: nové zaškrtnuté, duplicita ne, odmítnuté s důvodem, žluté varování`

**Příprava:** Dvojník [`_FakeApi`](#symbol-a6bdff0782860c9f) s [`vseVytvoreno`](#symbol-2e22e5248974497a); obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7) s výběrem [`_FakePicker`](#symbol-87fc717ad541c748) souboru z [`souborZ`](#symbol-defd4329730bb29d) nad `kSoubor` (v telefonu je `Knedlík`); výběr přes [`main.vybrat`](#symbol-45b3a5c782644c1e); řádky čte lokální funkce [`main.@testWidgets:1.radek`](#symbol-b11f6ccdc9c6cf07).

**Požadovaný assert contract:** Náhled `t2c_import_nahled` je právě jeden; řádek 0 je zaškrtnutý, řádek 1 (duplicita) nezaškrtnutý, ale jde měnit, řádek 2 nezaškrtnutý a nejde měnit, řádek 3 zaškrtnutý; prvky `t2c_duplicita_1` a `t2c_odmitnuto_2` jsou každý právě jednou; text `<script>x</script>` je právě jednou jako prostý text; varování `t2c_varovani_0_ks_bez_gramu` a `t2c_varovani_3_kcal_nesedi` jsou každé právě jednou; dvojník serveru nebyl volán.

**Meze:** Že se HTML nikdy nevykreslí, dokládá jen nalezení textu; jiné značky se nezkouší. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

<a id="symbol-f34e6f51aeeefb65"></a>
#### 7.2 Import: nejdřív náhled na serveru, pak ostře; zaškrtnutá duplicita se doplní; souhrn po položkách a synchronizace

**ID:** `SYMBOL-f34e6f51aeeefb65` · **Volání `testWidgets`:** ř. 171 · **Callback:** `172–196` · **Původní název:** `⭐ import: nejdřív dry_run, pak ostře; zaškrtnutá duplicita = doplnit; souhrn po položkách; pak sync`

**Příprava:** Dvojník [`_FakeApi`](#symbol-a6bdff0782860c9f) s [`vseVytvoreno`](#symbol-2e22e5248974497a); obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7) s akcí po importu, která počítá volání; [`main.vybrat`](#symbol-45b3a5c782644c1e); klepnutí na řádek 1 a na `t2c_importovat`.

**Požadovaný assert contract:** Dvojník zaznamenal náhled a pak ostrý import; náhled nesl 3 položky (komentář: `Rohlík`, `Knedlík`, `Rýže`); ostrý import doplňuje index 1; souhrn `t2c_import_souhrn` je právě jeden a řádky `t2c_souhrn_0` až `t2c_souhrn_3` jsou každý právě jednou; akce po importu proběhla právě jednou.

**Meze:** Výsledky položek jsou pevné z [`vseVytvoreno`](#symbol-2e22e5248974497a). Vazba: průběh importní obrazovky nemá vlastní CALC kartu; případ ověřuje jen volání dvojníka serveru a prvky obrazovky.

<a id="symbol-737477fd56e03c12"></a>
#### 7.3 Server by položky odmítl: obrazovka se zeptá a „Zpět“ nic nezapíše

**ID:** `SYMBOL-737477fd56e03c12` · **Volání `testWidgets`:** ř. 198 · **Callback:** `199–223` · **Původní název:** `⭐ server by položku odmítl ⇒ zeptá se; „Zpět" ⇒ nic se nezapíše`

**Příprava:** Dvojník [`_FakeApi`](#symbol-a6bdff0782860c9f), jehož odpověď nechá první položku z [`vseVytvoreno`](#symbol-2e22e5248974497a) a ostatní odmítne s kódem `carbs_over_user_limit`; obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7), [`main.vybrat`](#symbol-45b3a5c782644c1e) a klepnutí na `t2c_importovat`.

**Požadovaný assert contract:** Prvek `t2c_kontrola_serverem` je právě jeden; po klepnutí na poslední `Zpět` dvojník zaznamenal jen náhled a náhled `t2c_import_nahled` je zase právě jeden.

**Meze:** Volba pokračovat přes odmítnutí se nezkouší. Vazba: průběh importní obrazovky nemá vlastní CALC kartu; případ ověřuje jen volání dvojníka serveru a prvky obrazovky.

<a id="symbol-94a59335ce578e7a"></a>
#### 7.4 Offline: import nejde a žádný požadavek neodejde

**ID:** `SYMBOL-94a59335ce578e7a` · **Volání `testWidgets`:** ř. 225 · **Callback:** `225–239` · **Původní název:** `⭐ offline ⇒ import nejde, ⛔ žádný požadavek`

**Příprava:** Dvojník [`_FakeApi`](#symbol-a6bdff0782860c9f) s [`vseVytvoreno`](#symbol-2e22e5248974497a); obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7) se stavem offline; [`main.vybrat`](#symbol-45b3a5c782644c1e) a klepnutí na `t2c_importovat`.

**Požadovaný assert contract:** Dvojník nebyl volán; náhled je právě jeden a text obsahující `Bez připojení` je právě jednou.

**Meze:** Offline je jen hodnota předaná obrazovce. Vazba: průběh importní obrazovky nemá vlastní CALC kartu; případ ověřuje jen volání dvojníka serveru a prvky obrazovky.

<a id="symbol-dfc921a314d3aa5c"></a>
#### 7.5 Soubor bez přípony .json, poškozený JSON a 501 položek: hláška a náhled se neukáže

**ID:** `SYMBOL-dfc921a314d3aa5c` · **Volání `testWidgets`:** ř. 241 · **Callback:** `242–282` · **Původní název:** `soubor bez .json / zlý JSON / 501 položek ⇒ hláška, ⛔ náhled se neukáže`

**Příprava:** Postupně obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7) a [`main.vybrat`](#symbol-45b3a5c782644c1e) se souborem z [`souborZ`](#symbol-defd4329730bb29d) se jménem `katalog.txt`, se souborem `a.json` s neplatným JSON a se souborem z [`souborZ`](#symbol-defd4329730bb29d) s 501 položkami.

**Požadovaný assert contract:** U přípony je chyba `t2c_chyba_souboru` právě jednou a náhled není; u poškozeného JSON je chyba právě jednou; u 501 položek je text obsahující `501` právě jednou; dvojník nebyl volán.

**Meze:** Nepřítomnost náhledu se kontroluje jen u přípony; jiné počty položek se nezkouší. Vazba: [CALC-MOBILE-CATALOG-VALIDATION-WARNINGS](../../technika/mobilni-katalog-format.md).

<a id="symbol-df91fb829ea77cb5"></a>
#### 7.6 Výběr souboru v sestavení chybí: obrazovka nabídne schránku a nepadá

**ID:** `SYMBOL-df91fb829ea77cb5` · **Volání `testWidgets`:** ř. 284 · **Callback:** `285–297` · **Původní název:** `výběr souboru v buildu chybí ⇒ nabídne schránku, ⛔ nepadá`

**Příprava:** Výběr [`_FakePicker`](#symbol-87fc717ad541c748) bez souboru s chybou `ChybaVyberuSouboru` `unavailable`; obrazovka přes [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7) a [`main.vybrat`](#symbol-45b3a5c782644c1e).

**Požadovaný assert contract:** Text obsahující `Vložit ze schránky` se najde a úvod `t2c_import_uvod` je právě jeden.

**Meze:** Vložení ze schránky se nezkouší. Vazba: průběh importní obrazovky nemá vlastní CALC kartu; případ ověřuje jen volání dvojníka serveru a prvky obrazovky.

<a id="symbol-ed0282034fe2277b"></a>
#### 7.7 Export: klient vrátí formát v1 jako text JSON

**ID:** `SYMBOL-ed0282034fe2277b` · **Volání `test`:** ř. 299 · **Callback:** `299–321` · **Původní název:** `⭐ export: klient vrátí formát v1 jako JSON text`

**Příprava:** `Dio` s interceptorem, který odpoví 200 s formátem `glucobite-meal-catalog`, verzí 1, časem exportu a prázdnými položkami; [`MealCatalogApiClient.exportovat`](../mobile/jidlo-klient-a-stitky.md#symbol-5b5cf75e6339170b).

**Požadovaný assert contract:** Dekódovaný text má `format` rovný `kFormatKatalogu` a [`overitObalku`](../mobile/katalog-format.md#symbol-5231fa1751b09ecf) nad ním nevrátí žádnou chybu.

**Meze:** Cesta požadavku se nekontroluje. Vazba: klient importu a exportu nemá vlastní CALC kartu; případ ověřuje jen požadavek a odpověď atrapy Dio.

<a id="symbol-a7f711e47ef809ea"></a>
#### 7.8 Import klienta: náhled a doplnění v dotazu, chyba 422 vrátí kód serveru

**ID:** `SYMBOL-a7f711e47ef809ea` · **Volání `test`:** ř. 323 · **Callback:** `324–380` · **Původní název:** `⭐ import klient: dry_run + fill_empty v query, chyba 422 ⇒ kód serveru`

**Příprava:** `Dio` s interceptorem: požadavek s `dry_run` `false` odmítne chybou 422 s kódem `too_many_items`, jinak odpoví náhledem s položkou `Rohlík` `created`; [`MealCatalogApiClient.importovat`](../mobile/jidlo-klient-a-stitky.md#symbol-03dfe98522dd2605) s prázdným souborem, jednou jako náhled s doplněním indexů 0 a 3 a jednou ostře.

**Požadovaný assert contract:** Náhled vrátí jedinou položku se stavem `created`; jediný zachycený požadavek má cestu `MealCatalogApiClient.importPath` a `fill_empty` 0 a 3; ostrý import vyhodí `ChybaSouboruKatalogu` s kódem `too_many_items`.

**Meze:** Zachycený je jen první požadavek; parametry ostrého požadavku se nekontrolují. Vazba: klient importu a exportu nemá vlastní CALC kartu; případ ověřuje jen požadavek a odpověď atrapy Dio.

### Vlastní pomocné definice a registrace

<a id="symbol-87fc717ad541c748"></a>
#### `_FakePicker`

**ID:** `SYMBOL-87fc717ad541c748` · **Umístění:** `25–36` · **Role:** atrapa nebo třída na oko

Dvojník výběru souboru `VyberSouboruJson` s pevným souborem a volitelnou chybou. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-5026300785b731b4"></a>
#### `_FakePicker.new`

**ID:** `SYMBOL-5026300785b731b4` · **Umístění:** `26` · **Role:** konstruktor třídy · **Vlastník:** [`_FakePicker`](#symbol-87fc717ad541c748)

Konstruktor uloží soubor a volitelnou chybu.

<a id="symbol-0d825f7c93074b37"></a>
#### `_FakePicker.vybrat`

**ID:** `SYMBOL-0d825f7c93074b37` · **Umístění:** `31–35` · **Role:** člen třídy · **Vlastník:** [`_FakePicker`](#symbol-87fc717ad541c748)

Při nastavené chybě ji vyhodí, jinak vrátí soubor.

<a id="symbol-a6bdff0782860c9f"></a>
#### `_FakeApi`

**ID:** `SYMBOL-a6bdff0782860c9f` · **Umístění:** `38–64` · **Role:** atrapa nebo třída na oko

Doc komentář na ř. 38, deklarace na ř. 39: dvojník `MealCatalogApiClient`, který zaznamenává volání importu (příznak náhledu, počet položek, doplňované indexy) a odpovídá funkcí `odpovez`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-4bd8cfcb04d19412"></a>
#### `_FakeApi.new`

**ID:** `SYMBOL-4bd8cfcb04d19412` · **Umístění:** `40` · **Role:** konstruktor třídy · **Vlastník:** [`_FakeApi`](#symbol-a6bdff0782860c9f)

Konstruktor uloží funkci odpovědi a předá rodiči nový `Dio()`.

<a id="symbol-5e65e3b25da686d4"></a>
#### `_FakeApi.importovat`

**ID:** `SYMBOL-5e65e3b25da686d4` · **Umístění:** `50–63` · **Role:** člen třídy · **Vlastník:** [`_FakeApi`](#symbol-a6bdff0782860c9f)

Zaznamená volání do `volani` a vrátí `VysledekImportu` s položkami z funkce `odpovez`; volitelný zdroj (komentář: nový parametr U5-2) nečte.

<a id="symbol-2e22e5248974497a"></a>
#### `vseVytvoreno`

**ID:** `SYMBOL-2e22e5248974497a` · **Umístění:** `66–80` · **Role:** pomocná definice

Vrátí pro každou položku souboru výsledek s jejím indexem a jménem; stav `filled`, když je index mezi doplňovanými, jinak `created`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-defd4329730bb29d"></a>
#### `souborZ`

**ID:** `SYMBOL-defd4329730bb29d` · **Umístění:** `82–86` · **Role:** pomocná definice

Vytvoří `VybranySoubor` se jménem (výchozí `katalog.json`) a bajty JSON zadaného dokumentu v UTF-8. Podle výskytu jména ve zdroji ho používá 5 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5).

<a id="symbol-73ba9bdcb141f91d"></a>
#### `main`

**ID:** `SYMBOL-73ba9bdcb141f91d` · **Umístění:** `107–381` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 8 případů na nejvyšší úrovni a definuje lokální funkce [`main.pumpStranku`](#symbol-86ca4e8cf487c6b7), [`main.vybrat`](#symbol-45b3a5c782644c1e); volajícím je testovací framework.

<a id="symbol-86ca4e8cf487c6b7"></a>
#### `main.pumpStranku`

**ID:** `SYMBOL-86ca4e8cf487c6b7` · **Umístění:** `110–139` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-73ba9bdcb141f91d)

Lokální funkce `main`: nastaví plochu 1200 × 3000 při poměru pixelů 1.0 s vrácením v úklidu a vykreslí `MaterialApp` s českým locale a obrazovkou `MealCatalogImportPage` s novým klíčem (komentář: nový stav pro každé vykreslení), zadaným klientem a výběrem souboru, jídly v telefonu (výchozí `Knedlík`), stavem online (výchozí ano) a volitelnou akcí po importu; pak `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-45b3a5c782644c1e"></a>
#### `main.vybrat`

**ID:** `SYMBOL-45b3a5c782644c1e` · **Umístění:** `141–144` · **Role:** lokální funkce registrace · **Vlastník:** [`main`](#symbol-73ba9bdcb141f91d)

Lokální funkce `main`: klepne na `t2c_vybrat_soubor` a zavolá `pumpAndSettle`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 7.1, 7.2, 7.3, 7.4, 7.5, 7.6).

<a id="symbol-b11f6ccdc9c6cf07"></a>
#### `main.@testWidgets:1.radek`

**ID:** `SYMBOL-b11f6ccdc9c6cf07` · **Umístění:** `153–154` · **Role:** lokální funkce případu · **Vlastník:** [`main.@testWidgets:1`](#symbol-2b555caa3d1c0c2a)

Lokální funkce případu 7.1: vrátí `CheckboxListTile` s klíčem `t2c_radek_` a indexem; případ ji volá na ř. 155–160.

## Modul 8: `katalog_karta_2026_09_2x_test.dart`

**Zdroj:** `mobile/test/presentation/katalog_karta_2026_09_2x_test.dart`

Případy ověřují vyhledání potraviny podle čárového kódu [`najdiPotravinuPodleKodu`](../mobile/skener-potravin.md#symbol-9e492cdc492f9c08) nad mezipamětí v databázi Drift v paměti (funkce serveru je předaná closure), slučování výsledků hledání [`slucVysledkyHledani`](../mobile/hledani-potravin.md#symbol-c156b848ee487487), [`klicPotraviny`](../mobile/hledani-potravin.md#symbol-02ca3a810f6b22ca) a [`smiDoCacheZHledani`](../mobile/hledani-potravin.md#symbol-ceec40142687747c), kartu potraviny [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) s upozorněním na sacharidy včetně vlákniny ([`sacharidyVcetneVlakniny`](../mobile/karta-potraviny.md#symbol-13fda66116539d7a), [`UsdaVlakninaBox`](../mobile/karta-navrhu.md#symbol-a61ecb3aa90980a3)), upozornění na kartě návrhu [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) přes [`UsdaVlakninaRegistr`](../mobile/karta-navrhu.md#symbol-44eec7a447559b3f), předvýběr záložky [`MealInsightCard.aktivniZalozka`](../mobile/karta-navrhu.md#symbol-6c9b0f2336632ef3), list karty [`MealInsightCard.otevritList`](../mobile/karta-navrhu.md#symbol-d0e79dcd31f88fd7), úspěšnost v katalogu ([`uspesnostZeStatistik`](../mobile/katalog-obrazovka.md#symbol-f507550c174b7f78), [`textOdznakuStatistiky`](../mobile/katalog-obrazovka.md#symbol-ccc942f2d08fb6a3)) a příznaky [`PublicFood.fromJson`](../mobile/potraviny-klient.md#symbol-f8f0708b648497ac). Čárový kód je syntetická konstanta modulu `_kod`. Hlavička ř. 1–22 shrnuje rozhodnutí majitele a uvádí, že vzorec dávky se nemění; věty „Dnes: …“ popisují stav před opravou. Dávky jsou v U, sacharidy v g na 100 g, glykémie v mmol/l.

### Dohledatelné test cases

<a id="symbol-f432f98744377171"></a>
#### 8.1 Se signálem se ptá serveru: cache 30 g, server 60 g, vezme 60 a cache přepíše

**ID:** `SYMBOL-f432f98744377171` · **Volání `test`:** ř. 125 · **Callback:** `127–148` · **Skupina:** [`main.@group:1`](#symbol-b23b4a753544b22c) · **Původní název:** `⭐ cache 30 g, server 60 g ⇒ online vezme 60 a přepíše cache (100 g při ICR 10: 6 U, ne 3 U)`

**Příprava:** [`main.@group:1.najdi`](#symbol-dcf372998fc21e4e) online se serverem, který počítá volání a vrátí [`_jogurt`](#symbol-c2a71b43c9737240) s 60 g sacharidů na 100 g.

**Požadovaný assert contract:** Server byl volán právě jednou; potravina má 60 g, datum uložení `null` (čerstvá odpověď); sacharidy porce 100 g děleno 10 jsou 6.0 (komentář: jen aritmetika modelové situace, dávku počítá server); řádek mezipaměti má 60 g a čas uložení po 1. 9. 2026 12:00.

**Meze:** Výpočet 6 U z názvu se nedělá; aserce je jen podíl sacharidů a 10. Vazba: vyhledání potraviny a mezipaměť nemají vlastní CALC kartu; případ ověřuje jen vybranou hodnotu sacharidů a příznaky výsledku.

<a id="symbol-84e603437413baa9"></a>
#### 8.2 Offline: uložená hodnota 30 g s datem uložení a server se nevolá

**ID:** `SYMBOL-84e603437413baa9` · **Volání `test`:** ř. 150 · **Callback:** `151–172` · **Skupina:** [`main.@group:1`](#symbol-b23b4a753544b22c) · **Původní název:** `⭐ offline ⇒ uložená hodnota 30 g s datem uložení, server se nevolá`

**Příprava:** [`main.@group:1.najdi`](#symbol-dcf372998fc21e4e) offline se serverem, který by vrátil 60 g.

**Požadovaný assert contract:** Server nebyl volán; potravina má 30 g, datum uložení 1. 9. 2026 12:00 a příznak offline; [`NutritionCard.textUlozeno`](../mobile/karta-potraviny.md#symbol-826091a2592241d9) pro toto datum v češtině obsahuje `1. 9. 2026`.

**Meze:** Jen český formát data. Vazba: vyhledání potraviny a mezipaměť nemají vlastní CALC kartu; případ ověřuje jen vybranou hodnotu sacharidů a příznaky výsledku.

<a id="symbol-968b7a500c3e378f"></a>
#### 8.3 Online, ale síť selže: jako offline

**ID:** `SYMBOL-968b7a500c3e378f` · **Volání `test`:** ř. 174 · **Callback:** `175–187` · **Skupina:** [`main.@group:1`](#symbol-b23b4a753544b22c) · **Původní název:** `online, ale síť selže ⇒ jako offline (uložená hodnota s datem)`

**Příprava:** [`main.@group:1.najdi`](#symbol-dcf372998fc21e4e) online se serverem, který vyhodí `DioException` typu `connectionError`.

**Požadovaný assert contract:** Potravina má 30 g, datum uložení 1. 9. 2026 12:00 a příznak offline.

**Meze:** Jen tento typ chyby; síť se nevolá, výjimku vyhodí closure. Vazba: vyhledání potraviny a mezipaměť nemají vlastní CALC kartu; případ ověřuje jen vybranou hodnotu sacharidů a příznaky výsledku.

<a id="symbol-aa34dec8a46435fc"></a>
#### 8.4 Online, server výrobek nezná: hodnota z telefonu s datem a vysvětlením

**ID:** `SYMBOL-aa34dec8a46435fc` · **Volání `test`:** ř. 189 · **Callback:** `190–205` · **Skupina:** [`main.@group:1`](#symbol-b23b4a753544b22c) · **Původní název:** `online, server výrobek nezná (404) ⇒ hodnota z telefonu s datem a vysvětlením`

**Příprava:** [`main.@group:1.najdi`](#symbol-dcf372998fc21e4e) online se serverem, který vrátí `null`.

**Požadovaný assert contract:** Potravina má 30 g, datum uložení 1. 9. 2026 12:00, příznak „server nenašel“ ano a offline ne; text uložení s tímto příznakem obsahuje `Server výrobek teď nenašel`.

**Meze:** Že jde o odpověď 404, je jen v názvu; closure vrací `null`. Vazba: vyhledání potraviny a mezipaměť nemají vlastní CALC kartu; případ ověřuje jen vybranou hodnotu sacharidů a příznaky výsledku.

<a id="symbol-41a5a70c31c2430d"></a>
#### 8.5 Online, server nezná a v telefonu nic: nenalezeno

**ID:** `SYMBOL-41a5a70c31c2430d` · **Volání `test`:** ř. 207 · **Callback:** `207–217` · **Skupina:** [`main.@group:1`](#symbol-b23b4a753544b22c) · **Původní název:** `online, server 404 a v telefonu nic ⇒ nenalezeno`

**Příprava:** [`najdiPotravinuPodleKodu`](../mobile/skener-potravin.md#symbol-9e492cdc492f9c08) přímo s jiným kódem, serverem vracejícím `null` a mezipamětí skupiny.

**Požadovaný assert contract:** Potravina je `null` a příznak „server nenašel“ ne.

**Meze:** Jen tento kód bez záznamu. Vazba: vyhledání potraviny a mezipaměť nemají vlastní CALC kartu; případ ověřuje jen vybranou hodnotu sacharidů a příznaky výsledku.

<a id="symbol-86b09cd1d72ad2a7"></a>
#### 8.6 Stejné jméno, jiný kód: jogurt z telefonu (5 g) i ze serveru (14 g) zůstanou

**ID:** `SYMBOL-86b09cd1d72ad2a7` · **Volání `test`:** ř. 221 · **Callback:** `223–233` · **Skupina:** [`main.@group:2`](#symbol-b781bfcbb3706125) · **Původní název:** `⭐ jogurt A (5 g) v telefonu a jogurt B (14 g) ze serveru se stejným jménem ⇒ oba zůstanou`

**Příprava:** [`slucVysledkyHledani`](../mobile/hledani-potravin.md#symbol-c156b848ee487487) s položkou z telefonu [`_jogurt`](#symbol-c2a71b43c9737240) (5 g, kód `111`, uloženo 1. 9. 2026) a položkou serveru [`_jogurt`](#symbol-c2a71b43c9737240) (14 g, kód `222`).

**Požadovaný assert contract:** Výsledek má sacharidy 5 a 14 v tomto pořadí.

**Meze:** Komentář ř. 231 popisuje stav před opravou. Vazba: slučování výsledků hledání nemá vlastní CALC kartu; případ ověřuje jen výsledný seznam a pravidlo mezipaměti.

<a id="symbol-efa09e726d1dfd00"></a>
#### 8.7 Stejný kód v telefonu (30 g) i ze serveru (60 g): platí server

**ID:** `SYMBOL-efa09e726d1dfd00` · **Volání `test`:** ř. 235 · **Callback:** `236–245` · **Skupina:** [`main.@group:2`](#symbol-b781bfcbb3706125) · **Původní název:** `⭐ stejný kód v telefonu (30 g) i ze serveru (60 g) ⇒ platí server`

**Příprava:** [`slucVysledkyHledani`](../mobile/hledani-potravin.md#symbol-c156b848ee487487) s položkou z telefonu [`_jogurt`](#symbol-c2a71b43c9737240) 30 g a položkou serveru [`_jogurt`](#symbol-c2a71b43c9737240) 60 g se stejným kódem.

**Požadovaný assert contract:** Výsledek má právě 1 položku s 60 g a bez data uložení.

**Meze:** Jen shodný kód. Vazba: slučování výsledků hledání nemá vlastní CALC kartu; případ ověřuje jen výsledný seznam a pravidlo mezipaměti.

<a id="symbol-c081cc37636fd058"></a>
#### 8.8 Bez kódu: stejné jméno a zdroj se sloučí, jiný zdroj ne

**ID:** `SYMBOL-c081cc37636fd058` · **Volání `test`:** ř. 247 · **Callback:** `247–257` · **Skupina:** [`main.@group:2`](#symbol-b781bfcbb3706125) · **Původní název:** `bez kódu: stejné jméno a zdroj se sloučí, jiný zdroj ne`

**Příprava:** [`_jogurt`](#symbol-c2a71b43c9737240) bez kódu se zdrojem `usda` (4.7 g) a se zdrojem `manual` (4.0 g); [`klicPotraviny`](../mobile/hledani-potravin.md#symbol-02ca3a810f6b22ca) a [`slucVysledkyHledani`](../mobile/hledani-potravin.md#symbol-c156b848ee487487) s položkou `usda` z telefonu a obojím ze serveru.

**Požadovaný assert contract:** Klíče potravin se liší a výsledek má 2 položky.

**Meze:** Která z položek `usda` zůstane, se nekontroluje. Vazba: slučování výsledků hledání nemá vlastní CALC kartu; případ ověřuje jen výsledný seznam a pravidlo mezipaměti.

<a id="symbol-e9ad4d0ab0757a5e"></a>
#### 8.9 Výsledek hledání s kódem se do cache neukládá

**ID:** `SYMBOL-e9ad4d0ab0757a5e` · **Volání `test`:** ř. 259 · **Callback:** `260–267` · **Skupina:** [`main.@group:2`](#symbol-b781bfcbb3706125) · **Původní název:** `` ⭐ C17: výsledek hledání s kódem se do cache neukládá (může být slitý — `needs_refresh`) ``

**Příprava:** [`smiDoCacheZHledani`](../mobile/hledani-potravin.md#symbol-ceec40142687747c) pro [`_jogurt`](#symbol-c2a71b43c9737240) s kódem a pro [`_jogurt`](#symbol-c2a71b43c9737240) bez kódu se zdrojem `usda`.

**Požadovaný assert contract:** S kódem vrátí ne, bez kódu ano.

**Meze:** Že výsledek může být slitý (`needs_refresh`), je zdůvodnění v názvu; příznak se tu nezadává. Vazba: slučování výsledků hledání nemá vlastní CALC kartu; případ ověřuje jen výsledný seznam a pravidlo mezipaměti.

<a id="symbol-166a75e8178fd054"></a>
#### 8.10 USDA: žluté upozornění a číslo sacharidů beze změny

**ID:** `SYMBOL-166a75e8178fd054` · **Volání `testWidgets`:** ř. 284 · **Callback:** `285–306` · **Skupina:** [`main.@group:3`](#symbol-43734b32ca73b31c) · **Původní název:** `⭐ USDA ⇒ žluté upozornění, číslo sacharidů beze změny`

**Příprava:** Karta přes [`main.@group:3.pumpKarta`](#symbol-8896dbd700b53f1d) s potravinou `Apple, raw` ze zdroje `usda` (13.8 g sacharidů a 2.4 g vlákniny na 100 g, porce 100 g).

**Požadovaný assert contract:** Upozornění `nutrition_card_usda_vlaknina` je právě jedno, text `kUsdaVlakninaText` je právě jednou a text `13,8 g` je právě jednou.

**Meze:** Barva upozornění se nekontroluje. Text `13,8 g` jsou sacharidy porce 100 g, které karta spočte přes `PublicFood.macrosForPortion` (`NutritionCard._macros`, `mobile/lib/presentation/widgets/nutrition_card.dart` ř. 238 a 407); komentář ř. 304 (vláknina se neodečítá) dokládá jen tento text. Vazba: [CALC-MOBILE-NUTRITION-SNAPSHOT-DAY](../../technika/vyziva-mobilni-jadro.md).

<a id="symbol-cd02ebe380749f85"></a>
#### 8.11 Zdroj OFF: bez upozornění

**ID:** `SYMBOL-cd02ebe380749f85` · **Volání `testWidgets`:** ř. 308 · **Callback:** `309–315` · **Skupina:** [`main.@group:3`](#symbol-43734b32ca73b31c) · **Původní název:** `OFF ⇒ bez upozornění (null = nevíme, ne „bez vlákniny")`

**Příprava:** Karta přes [`main.@group:3.pumpKarta`](#symbol-8896dbd700b53f1d) s [`_jogurt`](#symbol-c2a71b43c9737240) 5 g ze zdroje `off`.

**Požadovaný assert contract:** Upozornění `nutrition_card_usda_vlaknina` není.

**Meze:** Jen zdroj `off` bez příznaku. Vazba: karta potraviny nemá vlastní CALC kartu; případ ověřuje jen zobrazené texty a příznak vlákniny, číslo sacharidů se nepočítá.

<a id="symbol-9ddf236e742c36ff"></a>
#### 8.12 Příznak „včetně vlákniny“ rozhoduje zdroj

**ID:** `SYMBOL-9ddf236e742c36ff` · **Volání `test`:** ř. 317 · **Callback:** `317–323` · **Skupina:** [`main.@group:3`](#symbol-43734b32ca73b31c) · **Původní název:** `příznak „včetně vlákniny" rozhoduje zdroj (kontrakt V2b-B)`

**Příprava:** [`sacharidyVcetneVlakniny`](../mobile/karta-potraviny.md#symbol-13fda66116539d7a) pro [`_jogurt`](#symbol-c2a71b43c9737240) ze zdroje `usda` a ze zdroje `off`.

**Požadovaný assert contract:** Pro `usda` ano, pro `off` ne.

**Meze:** Příznak ze serveru se tu nezadává (dokládá ho případ 8.33). Vazba: karta potraviny nemá vlastní CALC kartu; případ ověřuje jen zobrazené texty a příznak vlákniny, číslo sacharidů se nepočítá.

<a id="symbol-cefbd78d42b1d5d8"></a>
#### 8.13 Hodnota z telefonu: na kartě „uloženo dne …“

**ID:** `SYMBOL-cefbd78d42b1d5d8` · **Volání `testWidgets`:** ř. 325 · **Callback:** `326–347` · **Skupina:** [`main.@group:3`](#symbol-43734b32ca73b31c) · **Původní název:** `⭐ FOOD06: hodnota z telefonu ⇒ na kartě „uloženo dne …"`

**Příprava:** `MaterialApp` s českým locale a kartou [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) pro [`_jogurt`](#symbol-c2a71b43c9737240) 30 g s datem uložení 1. 9. 2026 12:00.

**Požadovaný assert contract:** Prvek `nutrition_card_ulozeno_dne` je právě jeden a text obsahující `1. 9. 2026` je právě jednou.

**Meze:** Jen český formát. Vazba: karta potraviny nemá vlastní CALC kartu; případ ověřuje jen zobrazené texty a příznak vlákniny, číslo sacharidů se nepočítá.

<a id="symbol-76d01e09025bca1d"></a>
#### 8.14 Jídlo zapsané z USDA potraviny: upozornění i u návrhu a dávka beze změny

**ID:** `SYMBOL-76d01e09025bca1d` · **Volání `testWidgets`:** ř. 438 · **Callback:** `440–454` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `⭐ NUT01: jídlo zapsané z USDA potraviny ⇒ upozornění i u návrhu, dávka beze změny`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 4.5 U z gramů; [`UsdaVlakninaRegistr.oznacit`](../mobile/karta-navrhu.md#symbol-385838f1d276c4cf) s id události `jidlo-usda`; karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e) s tímto id.

**Požadovaný assert contract:** Stav `BolusCalcReady`; upozornění `bolus_usda_vlaknina` je právě jedno, text `kUsdaVlakninaText` je právě jednou a text `4.5 U` je právě jednou.

**Meze:** Komentář ř. 444 tvrdí, že totéž dělá `NutritionCard._recordMeal`; to se tu nespouští. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-de748e3452081226"></a>
#### 8.15 Příznak předaný parametrem funguje taky

**ID:** `SYMBOL-de748e3452081226` · **Volání `testWidgets`:** ř. 456 · **Callback:** `457–465` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `NUT01: příznak předaný parametrem funguje taky`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 4.5 U; karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e) s příznakem sacharidů včetně vlákniny.

**Požadovaný assert contract:** Upozornění `bolus_usda_vlaknina` je právě jedno.

**Meze:** Dávka se tu nekontroluje. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-6921a23c28d3e137"></a>
#### 8.16 Kontrola: jiné jídlo je bez upozornění

**ID:** `SYMBOL-6921a23c28d3e137` · **Volání `testWidgets`:** ř. 467 · **Callback:** `467–476` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `NUT01 kontrola: jiné jídlo ⇒ bez upozornění`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 4.5 U; registr označí `jine-jidlo`; karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e) s id `jidlo-off`.

**Požadovaný assert contract:** Upozornění `bolus_usda_vlaknina` není.

**Meze:** Jen nesouhlasné id. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-477d68a741c954d1"></a>
#### 8.17 Hlavní zdroj z gramů a informativní historie (2 podání): záložky „Z gramů“ i „Z historie“, předvybraná „Z gramů“, popisek a historie jde zvolit

**ID:** `SYMBOL-477d68a741c954d1` · **Volání `testWidgets`:** ř. 478 · **Callback:** `480–520` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `⭐ C02: primary=icr + historie informativní (2 podání) ⇒ obě záložky, předvybraná „Z gramů", popisek, historie jde zvolit`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 6.0 U, hlavním zdrojem `icr` (6.0 U) a historií 9.0 U ze 2 podání jako informativní s prahem 3 (komentář: burrito 60 g, ICR 10); karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e).

**Požadovaný assert contract:** Záložky `bolus_zalozka_historie` a `bolus_zalozka_gramy` jsou každá právě jedna; podle [`_vahaZalozky`](#symbol-a08f8e5741bcd48b) má „Z gramů“ váhu písma w700 a „Z historie“ w500; text `6.0 U` je právě jednou; popisek `bolus_historie_informativni` a text obsahující `jen 2 podání — zatím informativně` jsou právě jednou; po klepnutí na historii je text `9.0 U` právě jednou a historie má w700.

**Meze:** Volba záložky se pozná jen podle váhy písma. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-eaee55ce18e72a3d"></a>
#### 8.18 Stejné číslo v záložce „Z gramů“ i „Z historie“ (6 U) a hlavní zdroj z gramů: předvybraná „Z gramů“

**ID:** `SYMBOL-eaee55ce18e72a3d` · **Volání `testWidgets`:** ř. 522 · **Callback:** `524–544` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `⭐ C02: shoda čísel obou záložek (6 U) a primary=icr ⇒ předvybraná „Z gramů"`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 6.0 U, `icr` 6.0 U a informativní historií 6.0 U z 1 podání; karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e).

**Požadovaný assert contract:** Podle [`_vahaZalozky`](#symbol-a08f8e5741bcd48b) má „Z gramů“ w700 a „Z historie“ w500.

**Meze:** Komentář ř. 540 popisuje stav před opravou. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-0d2467668e04c2c3"></a>
#### 8.19 3 podání a hlavní zdroj z historie: předvybraná „Z historie“, bez popisku „informativně“

**ID:** `SYMBOL-0d2467668e04c2c3` · **Volání `testWidgets`:** ř. 546 · **Callback:** `547–570` · **Skupina:** [`main.@group:4`](#symbol-b4a0bbbe34797e32) · **Původní název:** `C02: 3 podání, primary=midi ⇒ předvybraná „Z historie", bez popisku „informativně"`

**Příprava:** Odpověď z [`_navrh`](#symbol-bf5003516d51fed8) s dávkou 9.0 U, hlavním zdrojem `midi`, `icr` 6.0 U a historií 9.0 U ze 3 podání, která není informativní; karta přes [`main.@group:4.pumpCard`](#symbol-317508d0307d469e).

**Požadovaný assert contract:** Podle [`_vahaZalozky`](#symbol-a08f8e5741bcd48b) má historie w700; text `9.0 U` je právě jednou; popisek `bolus_historie_informativni` není.

**Meze:** Váha záložky z gramů se nekontroluje. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-0b85a3d88df71a68"></a>
#### 8.20 Výběr záložky: shoda čísel a hlavní zdroj `icr` dá `icr`

**ID:** `SYMBOL-0b85a3d88df71a68` · **Volání `test`:** ř. 591 · **Callback:** `591–593` · **Skupina:** [`main.@group:5`](#symbol-e12693be1beb005c) · **Původní název:** `⭐ shoda čísel + primary icr ⇒ icr`

**Příprava:** [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8) s hlavním zdrojem `icr` a výchozími dávkami 6.0 U.

**Požadovaný assert contract:** Výsledek `icr`.

**Meze:** Jen tato kombinace. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-e418f4d94e09d1bf"></a>
#### 8.21 Výběr záložky: hlavní zdroj `midi` dá `midi`

**ID:** `SYMBOL-e418f4d94e09d1bf` · **Volání `test`:** ř. 594 · **Callback:** `594–596` · **Skupina:** [`main.@group:5`](#symbol-e12693be1beb005c) · **Původní název:** `primary midi ⇒ midi`

**Příprava:** [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8) s hlavním zdrojem `midi`, upravenou dávkou 9 U a historií 9 U.

**Požadovaný assert contract:** Výsledek `midi`.

**Meze:** Jen tato kombinace. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-c1e4cf6418f9bee7"></a>
#### 8.22 Volba uživatele má přednost před hlavním zdrojem

**ID:** `SYMBOL-c1e4cf6418f9bee7` · **Volání `test`:** ř. 597 · **Callback:** `597–599` · **Skupina:** [`main.@group:5`](#symbol-e12693be1beb005c) · **Původní název:** `ťuknutí uživatele má přednost před primary`

**Příprava:** [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8) s hlavním zdrojem `icr` a zvolenou záložkou `midi`.

**Požadovaný assert contract:** Výsledek `midi`.

**Meze:** Opačná volba se nezkouší. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-c011e78914546098"></a>
#### 8.23 Jediná dostupná záložka vyhraje vždy

**ID:** `SYMBOL-c011e78914546098` · **Volání `test`:** ř. 600 · **Callback:** `600–604` · **Skupina:** [`main.@group:5`](#symbol-e12693be1beb005c) · **Původní název:** `jediná záložka vyhraje vždy`

**Příprava:** [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8) bez historie (hlavní `midi`), bez gramů (hlavní `icr`) a bez historie i gramů.

**Požadovaný assert contract:** Výsledky `icr`, `midi` a `null`.

**Meze:** Volba uživatele se tu nezadává. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-231ad4fae44e0f4d"></a>
#### 8.24 Starší server bez hlavního zdroje: podle čísla dávky jako dřív

**ID:** `SYMBOL-231ad4fae44e0f4d` · **Volání `test`:** ř. 605 · **Callback:** `605–608` · **Skupina:** [`main.@group:5`](#symbol-e12693be1beb005c) · **Původní název:** `starší server bez primary_source ⇒ podle čísla dávky jako dřív`

**Příprava:** [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8) bez hlavního zdroje s upravenou dávkou 6 U (historie 9 U, gramy 6 U) a 9 U.

**Požadovaný assert contract:** Výsledky `icr` a `midi`.

**Meze:** Shoda upravené dávky s historií i gramy současně se tu nezkouší. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-3c703fd6f991cd35"></a>
#### 8.25 List karty návrhu nejde stáhnout dolů; klepnutí mimo ho dál zavře

**ID:** `SYMBOL-3c703fd6f991cd35` · **Volání `testWidgets`:** ř. 612 · **Callback:** `613–648` · **Původní název:** `⭐ V2a-4: list karty návrhu nejde stáhnout dolů, klepnutí mimo ho dál zavře`

**Příprava:** `MaterialApp` s tlačítkem `otevřít`, které otevře [`MealInsightCard.otevritList`](../mobile/karta-navrhu.md#symbol-d0e79dcd31f88fd7) s obsahem `obsah karty` (výška 300); klepnutí, pak tah dolů o 500 rychlostí 3000 a klepnutí na bod 20, 20 mimo list.

**Požadovaný assert contract:** Po otevření i po tahu je text `obsah karty` právě jednou; po klepnutí mimo list není.

**Meze:** Komentář ř. 638–639 o obcházení `PopScope` je zdůvodnění autora testu; potvrzování dávky se tu nespouští. Vazba: chování listu karty nemá CALC kartu; případ ověřuje jen zavírání listu.

<a id="symbol-4376bdbbe3b18e72"></a>
#### 8.26 5 vyhodnocených úspěšných a 3 nevyhodnocené: 100 %, ne 63 %

**ID:** `SYMBOL-4376bdbbe3b18e72` · **Volání `test`:** ř. 652 · **Callback:** `653–675` · **Skupina:** [`main.@group:6`](#symbol-124e2946e2a67db7) · **Původní název:** `⭐ 5 vyhodnocených úspěšných + 3 nevyhodnocené ⇒ 100 %, ne 63 %`

**Příprava:** Statistika jídla s 8 výskyty, 5 úspěšnými, 5 vyhodnocenými a úspěšností 1.0; [`uspesnostZeStatistik`](../mobile/katalog-obrazovka.md#symbol-f507550c174b7f78) a [`textOdznakuStatistiky`](../mobile/katalog-obrazovka.md#symbol-ccc942f2d08fb6a3) se štítkem `Spolehlivé`, průměrem první dávky 3.0 U a 5 vyhodnocenými.

**Požadovaný assert contract:** Úspěšnost je 1.0; text obsahuje `100 %` a neobsahuje `63`.

**Meze:** Komentář ř. 672 popisuje stav před opravou. Vazba: úspěšnost v katalogu nemá vlastní CALC kartu; případ ověřuje jen převzetí hodnoty ze serveru a text odznaku.

<a id="symbol-8db33c8735cd582d"></a>
#### 8.27 Nic vyhodnoceno (`success_rate` null): „nevyhodnoceno“, ne 0 %

**ID:** `SYMBOL-8db33c8735cd582d` · **Volání `test`:** ř. 677 · **Callback:** `678–698` · **Skupina:** [`main.@group:6`](#symbol-124e2946e2a67db7) · **Původní název:** `` ⭐ nic vyhodnoceno (`success_rate: null`) ⇒ „nevyhodnoceno", ne 0 % ``

**Příprava:** Statistika s 3 výskyty, 0 úspěšnými, 0 vyhodnocenými a úspěšností `null`; text odznaku se štítkem `Nové jídlo` bez průměru dávky.

**Požadovaný assert contract:** Úspěšnost je `null`; text obsahuje `nevyhodnoceno` a neobsahuje `0 %`.

**Meze:** Jen čeština. Vazba: úspěšnost v katalogu nemá vlastní CALC kartu; případ ověřuje jen převzetí hodnoty ze serveru a text odznaku.

<a id="symbol-5163e3af08dd6419"></a>
#### 8.28 Starší server bez `success_rate`: nevíme, nedopočítává se z výskytů

**ID:** `SYMBOL-5163e3af08dd6419` · **Volání `test`:** ř. 700 · **Callback:** `701–711` · **Skupina:** [`main.@group:6`](#symbol-124e2946e2a67db7) · **Původní název:** `` starší server bez `success_rate` ⇒ nevíme (ne dopočet z výskytů) ``

**Příprava:** [`uspesnostZeStatistik`](../mobile/katalog-obrazovka.md#symbol-f507550c174b7f78) pro statistiku jen s výskyty a úspěšnými a pro statistiku s úspěšností 1.7.

**Požadovaný assert contract:** Výsledek je pokaždé `null`.

**Meze:** Že 1.7 je mimo rozsah, test nepojmenovává; dokládá jen výsledek. Vazba: úspěšnost v katalogu nemá vlastní CALC kartu; případ ověřuje jen převzetí hodnoty ze serveru a text odznaku.

<a id="symbol-0d4f0d2a145e1463"></a>
#### 8.29 Odznak už netvrdí „MIDI“ (je to průměr první dávky)

**ID:** `SYMBOL-0d4f0d2a145e1463` · **Volání `test`:** ř. 713 · **Callback:** `713–726` · **Skupina:** [`main.@group:6`](#symbol-124e2946e2a67db7) · **Původní název:** `⭐ odznak už netvrdí „MIDI" (je to průměr první dávky)`

**Příprava:** [`textOdznakuStatistiky`](../mobile/katalog-obrazovka.md#symbol-ccc942f2d08fb6a3) se štítkem `Spolehlivé`, 5 výskyty, průměrem první dávky 3.2 U, úspěšností 0.8 a 5 vyhodnocenými.

**Požadovaný assert contract:** Text neobsahuje `MIDI` a obsahuje `3,2 U` (komentář: desetinná čárka) a `80 %`.

**Meze:** Jen čeština. Vazba: úspěšnost v katalogu nemá vlastní CALC kartu; případ ověřuje jen převzetí hodnoty ze serveru a text odznaku.

<a id="symbol-12ff3a4bc9569333"></a>
#### 8.30 Převod čte příznaky USDA (včetně vlákniny a text)

**ID:** `SYMBOL-12ff3a4bc9569333` · **Volání `test`:** ř. 732 · **Callback:** `732–746` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `⭐ fromJson čte příznaky V2b-B (USDA: včetně vlákniny + text)`

**Příprava:** [`PublicFood.fromJson`](../mobile/potraviny-klient.md#symbol-f8f0708b648497ac) pro `Apple, raw` ze zdroje `usda` s 13.8 g, příznakem vlákniny ano, poznámkou a `needs_refresh` ne.

**Požadovaný assert contract:** Příznak vlákniny ano, poznámka obsahuje `včetně vlákniny`, `needsRefresh` ne a sacharidy 13.8.

**Meze:** Komentář ř. 741 popisuje stav před opravou. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-79c6d283d5166384"></a>
#### 8.31 Převod: slitý řádek z hledání (`needs_refresh` ano)

**ID:** `SYMBOL-79c6d283d5166384` · **Volání `test`:** ř. 748 · **Callback:** `748–759` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ fromJson: slitý řádek z hledání (`needs_refresh: true`) ``

**Příprava:** [`PublicFood.fromJson`](../mobile/potraviny-klient.md#symbol-f8f0708b648497ac) pro `Jogurt bílý` s kódem `_kod`, 14.0 g, zdrojem `off`, příznakem vlákniny `null` a `needs_refresh` ano.

**Požadovaný assert contract:** `needsRefresh` ano a příznak vlákniny `null`.

**Meze:** Jen tento tvar. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-8ee016c5d2620234"></a>
#### 8.32 Starší server bez příznaků a poškozené typy: nevíme, bez pádu

**ID:** `SYMBOL-8ee016c5d2620234` · **Volání `test`:** ř. 761 · **Callback:** `761–776` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `starší server bez příznaků / poškozené typy ⇒ nevíme, bez pádu`

**Příprava:** [`PublicFood.fromJson`](../mobile/potraviny-klient.md#symbol-f8f0708b648497ac) pro položku jen se jménem a pro položku s příznakem vlákniny jako textem, poznámkou jako číslem 42 a `needs_refresh` jako textem.

**Požadovaný assert contract:** Pokaždé je příznak vlákniny `null`, poznámka `null` a `needsRefresh` ne.

**Meze:** Jen tyto typy. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-b9a583d0cca53954"></a>
#### 8.33 „Včetně vlákniny“ rozhoduje příznak ze serveru; bez příznaku záloha zdroj `usda`

**ID:** `SYMBOL-b9a583d0cca53954` · **Volání `test`:** ř. 778 · **Callback:** `780–798` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ „včetně vlákniny" rozhoduje příznak ze serveru; bez příznaku záloha `source == usda` ``

**Příprava:** [`sacharidyVcetneVlakniny`](../mobile/karta-potraviny.md#symbol-13fda66116539d7a) pro `PublicFood` se zdrojem `off` a příznakem ano, se zdrojem `usda` bez příznaku a bez zdroje i příznaku.

**Požadovaný assert contract:** Výsledky ano, ano a ne.

**Meze:** Třetí položka nemá zadaný zdroj; použije se výchozí `source = 'off'` konstruktoru `PublicFood` (`mobile/lib/data/remote/food_api_client.dart` ř. 123), takže jde o OFF bez příznaku; platí kód. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-82535efb720e442b"></a>
#### 8.34 Karta potraviny ukáže text upozornění ze serveru a číslo beze změny

**ID:** `SYMBOL-82535efb720e442b` · **Volání `testWidgets`:** ř. 800 · **Callback:** `801–833` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ karta potraviny ukáže text upozornění ze serveru (`carbs_note`), číslo beze změny ``

**Příprava:** `MaterialApp` s českým locale a kartou [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) pro `Oats` ze zdroje `usda` (66.3 g na 100 g, porce 100 g, příznak vlákniny ano, poznámka ze serveru).

**Požadovaný assert contract:** Upozornění `nutrition_card_usda_vlaknina` je právě jedno, text poznámky ze serveru je právě jednou a text `66,3 g` je právě jednou.

**Meze:** Komentář ř. 827 popisuje stav před opravou. Text `66,3 g` jsou sacharidy porce 100 g spočtené přes `PublicFood.macrosForPortion`. Vazba: [CALC-MOBILE-NUTRITION-SNAPSHOT-DAY](../../technika/vyziva-mobilni-jadro.md).

<a id="symbol-7d6acd6fd4b3e53e"></a>
#### 8.35 Bez poznámky serveru: výchozí text upozornění

**ID:** `SYMBOL-7d6acd6fd4b3e53e` · **Volání `testWidgets`:** ř. 835 · **Callback:** `835–840` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` bez `carbs_note` ⇒ výchozí text upozornění ``

**Příprava:** `MaterialApp` s boxem [`UsdaVlakninaBox`](../mobile/karta-navrhu.md#symbol-a61ecb3aa90980a3) bez parametrů.

**Požadovaný assert contract:** Text `kUsdaVlakninaText` je právě jednou.

**Meze:** Hodnota konstanty se tu nečetla. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-2f03d11ca6fbec11"></a>
#### 8.36 `needs_refresh` z hledání se do cache nepřebírá nikdy

**ID:** `SYMBOL-2f03d11ca6fbec11` · **Volání `test`:** ř. 842 · **Callback:** `842–854` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ C17: `needs_refresh` z hledání se do cache nepřebírá nikdy ``

**Příprava:** [`smiDoCacheZHledani`](../mobile/hledani-potravin.md#symbol-ceec40142687747c) pro `Tvaroh` ze zdroje `off` bez kódu s `needs_refresh` ano a pro `Tvaroh` ze zdroje `usda`.

**Požadovaný assert contract:** První vrátí ne, druhé ano.

**Meze:** „Nikdy“ dokládají jen tyto vstupy; komentář ř. 843 popisuje stav před opravou. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-166ab83d25f7586f"></a>
#### 8.37 Pojistka: sken vrátí `needs_refresh` ano, do cache se nezapíše a platí hodnota z telefonu s vysvětlením

**ID:** `SYMBOL-166ab83d25f7586f` · **Volání `test`:** ř. 856 · **Callback:** `858–885` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ C17 pojistka: sken vrátí `needs_refresh: true` ⇒ do cache se nezapíše, platí hodnota z telefonu s vysvětlením ``

**Příprava:** Vlastní databáze v paměti (zavření v úklidu), v mezipaměti [`_jogurt`](#symbol-c2a71b43c9737240) 5 g uložený 1. 9. 2026 12:00; [`najdiPotravinuPodleKodu`](../mobile/skener-potravin.md#symbol-9e492cdc492f9c08) online se serverem vracejícím `Jogurt bílý` 14 g s `needs_refresh` ano.

**Požadovaný assert contract:** Potravina má 5 g, příznak „server nenašel“ ano a datum uložení 1. 9. 2026 12:00; řádek mezipaměti má dál 5 g.

**Meze:** Komentář ř. 879 popisuje stav před opravou. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-2ed4d399b739e679"></a>
#### 8.38 Hledání: neověřitelný výrobek s `needs_refresh` se neotevře (statická kontrola zdroje)

**ID:** `SYMBOL-2ed4d399b739e679` · **Volání `test`:** ř. 887 · **Callback:** `888–892` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `` ⭐ hledání: neověřitelný `needs_refresh` výrobek se neotevře (statická kontrola zdrojáku) ``

**Příprava:** Text `lib/presentation/pages/food/food_search_page.dart` s cestou relativní k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** Text obsahuje `overena == null && food.needsRefresh`.

**Meze:** Jen přítomnost zápisu ve zdroji; obrazovka se nevykresluje a soubor se zde nečetl. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

<a id="symbol-355cc575660ae2bd"></a>
#### 8.39 Karta návrhu dostane příznak z výsledku karty potraviny (statická kontrola zdroje)

**ID:** `SYMBOL-355cc575660ae2bd` · **Volání `test`:** ř. 894 · **Callback:** `896–906` · **Skupina:** [`main.@group:7`](#symbol-464cf3b9baeeee26) · **Původní název:** `⭐ D005: karta návrhu dostane příznak z výsledku karty potraviny (statická kontrola zdrojáku)`

**Příprava:** Text `lib/presentation/pages/quick_add/bolus_offer_after_meal.dart`.

**Požadovaný assert contract:** Text odpovídá regulárnímu výrazu `sacharidyVcetneVlakniny:\s*result\.carbsIncludeFiber`.

**Meze:** Jen přítomnost zápisu ve zdroji; soubor se zde nečetl. Komentář ř. 900 popisuje stav před opravou. Vazba: příznaky potraviny ze serveru nemají vlastní CALC kartu; případ ověřuje jen převod polí, text nebo zápis ve zdroji.

### Vlastní pomocné definice a registrace

<a id="symbol-a56adff4fac8ef29"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-a56adff4fac8ef29` · **Umístění:** `45` · **Role:** atrapa nebo třída na oko

Atrapa `BolusCalculatorApiClient` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 39 případů modulu nepoužívá přímo; používají ho registrace [`main.@group:4`](#symbol-b4a0bbbe34797e32), [`main.@group:4.@setUp:1`](#symbol-c6dc1e561ca00788).

<a id="symbol-c2a71b43c9737240"></a>
#### `_jogurt`

**ID:** `SYMBOL-c2a71b43c9737240` · **Umístění:** `49–60` · **Role:** pomocná definice

Vrátí `PublicFood` `Jogurt bílý` s id 1, zadanými sacharidy na 100 g, kódem (výchozí `_kod`) a zdrojem (výchozí `off`). Podle výskytu jména ve zdroji ho používá 10 z 39 případů modulu (č. 8.1, 8.2, 8.6, 8.7, 8.8, 8.9, 8.11, 8.12, 8.13, 8.37); dále registrace [`main.@group:1.@setUp:1`](#symbol-d8007238c722c12d).

<a id="symbol-bf5003516d51fed8"></a>
#### `_navrh`

**ID:** `SYMBOL-bf5003516d51fed8` · **Umístění:** `62–81` · **Role:** pomocná definice

Vrátí odpověď serveru s návrhem 7, zadanou dávkou, střední jistotou, počtem podání z historie (jinak 0), prázdnými varováními, vznikem teď a platností 15 minut; hlavní zdroj, historii a návrh z gramů přidá jen, když jsou zadané. Podle výskytu jména ve zdroji ho používá 6 z 39 případů modulu (č. 8.14, 8.15, 8.16, 8.17, 8.18, 8.19).

<a id="symbol-a08f8e5741bcd48b"></a>
#### `_vahaZalozky`

**ID:** `SYMBOL-a08f8e5741bcd48b` · **Umístění:** `83–91` · **Role:** pomocná definice

Doc komentář na ř. 83, deklarace na ř. 84: vrátí váhu písma prvního textu uvnitř prvku s daným klíčem (podle komentáře má vybraná záložka w700). Podle výskytu jména ve zdroji ho používají 3 z 39 případů modulu (č. 8.17, 8.18, 8.19).

<a id="symbol-f322db67a2abf1e5"></a>
#### `main`

**ID:** `SYMBOL-f322db67a2abf1e5` · **Umístění:** `93–908` · **Role:** registrační kořen

Registrační kořen: inicializuje testovací vazbu Flutteru. Lokální `void main()` registruje 7 skupin a 1 případ na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-b23b4a753544b22c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-b23b4a753544b22c` · **Volání:** ř. 97 · **Umístění:** `97–218` · **Role:** registrační kořen

Skupina `FOOD06 / Q10 A — sken: server vždy, když je signál` registruje `setUp`, `tearDown` a 5 případů (č. 8.1, 8.2, 8.3, 8.4, 8.5) a definuje lokální funkci [`main.@group:1.najdi`](#symbol-dcf372998fc21e4e). Proměnné skupiny: databáze a čas uložení 1. 9. 2026 12:00.

<a id="symbol-d8007238c722c12d"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-d8007238c722c12d` · **Volání:** ř. 101 · **Umístění:** `101–107` · **Role:** registrační kořen

Před každým případem skupiny: databáze v paměti a do mezipaměti potravin [`_jogurt`](#symbol-c2a71b43c9737240) 30 g s časem uložení skupiny (komentář: stará slitá hodnota).

<a id="symbol-5f0bac8fb15c0db3"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-5f0bac8fb15c0db3` · **Volání:** ř. 109 · **Umístění:** `109–111` · **Role:** registrační kořen

Po každém případu skupiny zavře databázi.

<a id="symbol-dcf372998fc21e4e"></a>
#### `main.@group:1.najdi`

**ID:** `SYMBOL-dcf372998fc21e4e` · **Umístění:** `113–123` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:1`](#symbol-b23b4a753544b22c)

Lokální funkce skupiny: zavolá `najdiPotravinuPodleKodu` pro `_kod` se zadaným stavem online a funkcí serveru, čtením z mezipaměti skupiny a zápisem přes `potravinaDoCache`. Podle výskytu jména ve zdroji ho používají 4 z 39 případů modulu (č. 8.1, 8.2, 8.3, 8.4).

<a id="symbol-b781bfcbb3706125"></a>
#### `main.@group:2`

**ID:** `SYMBOL-b781bfcbb3706125` · **Volání:** ř. 220 · **Umístění:** `220–268` · **Role:** registrační kořen

Skupina `FOOD06 / C17 — hledání: dedup a cache` registruje 4 případy (č. 8.6, 8.7, 8.8, 8.9).

<a id="symbol-43734b32ca73b31c"></a>
#### `main.@group:3`

**ID:** `SYMBOL-43734b32ca73b31c` · **Volání:** ř. 271 · **Umístění:** `271–348` · **Role:** registrační kořen

Skupina `NUT01 / D005 — karta potraviny` registruje 4 případy (č. 8.10, 8.11, 8.12, 8.13) a definuje lokální funkci [`main.@group:3.pumpKarta`](#symbol-8896dbd700b53f1d).

<a id="symbol-8896dbd700b53f1d"></a>
#### `main.@group:3.pumpKarta`

**ID:** `SYMBOL-8896dbd700b53f1d` · **Umístění:** `272–282` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:3`](#symbol-43734b32ca73b31c)

Lokální funkce skupiny: vykreslí `MaterialApp` s českým locale a kartou `NutritionCard` pro zadanou potravinu a zavolá `pump`. Podle výskytu jména ve zdroji ho používají 2 z 39 případů modulu (č. 8.10, 8.11).

<a id="symbol-b4a0bbbe34797e32"></a>
#### `main.@group:4`

**ID:** `SYMBOL-b4a0bbbe34797e32` · **Volání:** ř. 351 · **Umístění:** `351–571` · **Role:** registrační kořen

Skupina `karta návrhu dávky — NUT01 + C02 / K5-3` registruje `setUp`, `tearDown` a 6 případů (č. 8.14, 8.15, 8.16, 8.17, 8.18, 8.19) a definuje lokální funkci [`main.@group:4.pumpCard`](#symbol-317508d0307d469e). Proměnné skupiny: databáze, atrapa API a odpověď `odpoved`.

<a id="symbol-c6dc1e561ca00788"></a>
#### `main.@group:4.@setUp:1`

**ID:** `SYMBOL-c6dc1e561ca00788` · **Volání:** ř. 356 · **Umístění:** `356–393` · **Role:** registrační kořen

Před každým případem skupiny: prázdné mockované předvolby, vymazání registru `UsdaVlakninaRegistr`, databáze v paměti, nová [`MockBolusApi`](#symbol-a56adff4fac8ef29) s předpisem, že `suggest` s libovolnými pojmenovanými argumenty vrátí `odpoved`; reset `GetIt` s registrací databáze a čerstvé měření 6.0 mmol/l ze zdroje `dexcom_share` před 2 minutami.

<a id="symbol-4be12ec8c51610cf"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-4be12ec8c51610cf` · **Volání:** ř. 395 · **Umístění:** `395–399` · **Role:** registrační kořen

Po každém případu skupiny vymaže registr, resetuje `GetIt` a zavře databázi.

<a id="symbol-317508d0307d469e"></a>
#### `main.@group:4.pumpCard`

**ID:** `SYMBOL-317508d0307d469e` · **Umístění:** `401–436` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:4`](#symbol-b4a0bbbe34797e32)

Lokální funkce skupiny: vytvoří `BolusCalculatorCubit` s atrapou API a DAO databáze, mimo falešný čas načte návrh pro jídlo 1, porci 100 a 60 g sacharidů, vykreslí kartu `MealInsightCard` (jídlo `Burrito`, porce 100 g, prázdné akce, zadané id události jídla a příznak sacharidů včetně vlákniny, výchozí ne), zavolá `pump` a ještě `pump` o 50 ms a vrátí Cubit. Podle výskytu jména ve zdroji ho používá 6 z 39 případů modulu (č. 8.14, 8.15, 8.16, 8.17, 8.18, 8.19).

<a id="symbol-e12693be1beb005c"></a>
#### `main.@group:5`

**ID:** `SYMBOL-e12693be1beb005c` · **Volání:** ř. 573 · **Umístění:** `573–609` · **Role:** registrační kořen

Skupina `C02 / K5-3 — výběr aktivní záložky (čistá funkce)` registruje 5 případů (č. 8.20, 8.21, 8.22, 8.23, 8.24) a definuje lokální funkci [`main.@group:5.vyber`](#symbol-621fa1c4d8a3f0b8).

<a id="symbol-621fa1c4d8a3f0b8"></a>
#### `main.@group:5.vyber`

**ID:** `SYMBOL-621fa1c4d8a3f0b8` · **Umístění:** `574–589` · **Role:** lokální funkce registrace · **Vlastník:** [`main.@group:5`](#symbol-e12693be1beb005c)

Lokální funkce skupiny: zavolá `MealInsightCard.aktivniZalozka` se zadaným hlavním zdrojem, volbou uživatele a dávkami (upravená, historie a gramy, výchozí 6.0 U); dostupnost historie a gramů odvodí z toho, zda je jejich dávka zadaná. Podle výskytu jména ve zdroji ho používá 5 z 39 případů modulu (č. 8.20, 8.21, 8.22, 8.23, 8.24).

<a id="symbol-124e2946e2a67db7"></a>
#### `main.@group:6`

**ID:** `SYMBOL-124e2946e2a67db7` · **Volání:** ř. 651 · **Umístění:** `651–727` · **Role:** registrační kořen

Skupina `MU03 — úspěšnost v katalogu` registruje 4 případy (č. 8.26, 8.27, 8.28, 8.29).

<a id="symbol-464cf3b9baeeee26"></a>
#### `main.@group:7`

**ID:** `SYMBOL-464cf3b9baeeee26` · **Volání:** ř. 730 · **Umístění:** `731–907` · **Role:** registrační kořen

Skupina `V2b-Z2 — PublicFood nese carbs_include_fiber / carbs_note / needs_refresh` registruje 10 případů (č. 8.30, 8.31, 8.32, 8.33, 8.34, 8.35, 8.36, 8.37, 8.38, 8.39).

## Modul 9: `llu_email_maskovani_2026_09_26_test.dart`

**Zdroj:** `mobile/test/presentation/llu_email_maskovani_2026_09_26_test.dart`

Případy ověřují podtitulek přihlášeného účtu LibreLinkUp [`lluPripojenoPodtitulek`](../mobile/libre-senzor-stranka.md#symbol-d288ce98bb47eb6e): e-mail se v něm nesmí objevit celý a má jít přes masku [`maskLluEmail`](../mobile/librelinkup-sluzba.md#symbol-dba32f079860fb66). Případ 9.4 navíc čte zdroj stránky `lib/presentation/pages/cgm/sensor_libre_page.dart` jako text přes helper [`_bezKomentaru`](#symbol-a2ed2a527f94ef05). Hlavička ř. 1–9 popisuje kontrakt V4-C a stav před opravou V4-Z; věta, že se Flutter v balíku nespouštěl, je poznámka autora testu. E-maily v testu jsou syntetické a na této stránce se neopisují.

### Dohledatelné test cases

<a id="symbol-6d88838cab7bd007"></a>
#### 9.1 Celý e-mail se v podtitulku neobjeví

**ID:** `SYMBOL-6d88838cab7bd007` · **Volání `test`:** ř. 25 · **Callback:** `25–32` · **Skupina:** [`main.@group:1`](#symbol-e632569874f54ba0) · **Původní název:** `⭐ celý e-mail se v podtitulku NEOBJEVÍ`

**Příprava:** [`lluPripojenoPodtitulek`](../mobile/libre-senzor-stranka.md#symbol-d288ce98bb47eb6e) s textem `Připojeno` a syntetickým e-mailem s tečkou ve jméně a běžnou doménou.

**Požadovaný assert contract:** Podtitulek je přesně `Připojeno — ja***@e***.com` (od commitu `700456a50`, 19. 11. 2026; dřív smyšlená adresa na jiné doméně); neobsahuje celý e-mail, jméno před `@` ani název domény.

**Meze:** Zkouší se jediný tvar e-mailu. Vazba: maska e-mailu účtu LibreLinkUp nemá vlastní CALC kartu; případ porovnává jen text podtitulku nebo text zdroje obrazovky.

<a id="symbol-b69cb284302cbb7c"></a>
#### 9.2 Krátký e-mail i překlep bez „@“: nic z nich neprosákne

**ID:** `SYMBOL-b69cb284302cbb7c` · **Volání `test`:** ř. 34 · **Callback:** `34–43` · **Skupina:** [`main.@group:1`](#symbol-e632569874f54ba0) · **Původní název:** `krátký e-mail i překlep bez „@" — nic z něj neprosákne`

**Příprava:** [`lluPripojenoPodtitulek`](../mobile/libre-senzor-stranka.md#symbol-d288ce98bb47eb6e) s textem `Připojeno` jednou pro krátký syntetický e-mail a jednou pro text bez `@`.

**Požadovaný assert contract:** Krátký e-mail dá přesně `Připojeno — ***@e***.com` (od commitu `700456a50`, 19. 11. 2026); text bez `@` dá přesně `Připojeno — ***`.

**Meze:** Jen tyto tvary. Vazba: maska e-mailu účtu LibreLinkUp nemá vlastní CALC kartu; případ porovnává jen text podtitulku nebo text zdroje obrazovky.

<a id="symbol-a52fdba4f7bd2787"></a>
#### 9.3 Podtitulek používá tutéž masku jako log

**ID:** `SYMBOL-a52fdba4f7bd2787` · **Volání `test`:** ř. 45 · **Callback:** `45–51` · **Skupina:** [`main.@group:1`](#symbol-e632569874f54ba0) · **Původní název:** `podtitulek používá tutéž masku jako log (jeden kontrakt)`

**Příprava:** [`lluPripojenoPodtitulek`](../mobile/libre-senzor-stranka.md#symbol-d288ce98bb47eb6e) s textem `X` a jiným syntetickým e-mailem.

**Požadovaný assert contract:** Výsledek je `X — ` a výstup [`maskLluEmail`](../mobile/librelinkup-sluzba.md#symbol-dba32f079860fb66) pro tentýž e-mail.

**Meze:** Že log používá tutéž masku, je jen v názvu; log se nečte. Vazba: maska e-mailu účtu LibreLinkUp nemá vlastní CALC kartu; případ porovnává jen text podtitulku nebo text zdroje obrazovky.

<a id="symbol-d4e31aada9bf1629"></a>
#### 9.4 Stránka neskládá podtitulek ze syrového `state.lluEmail`

**ID:** `SYMBOL-d4e31aada9bf1629` · **Volání `test`:** ř. 53 · **Callback:** `53–63` · **Skupina:** [`main.@group:1`](#symbol-e632569874f54ba0) · **Původní název:** `` ⭐ stránka neskládá podtitulek ze syrového `state.lluEmail` ``

**Příprava:** Zdroj `lib/presentation/pages/cgm/sensor_libre_page.dart` přes [`_bezKomentaru`](#symbol-a2ed2a527f94ef05) s cestou relativní k pracovnímu adresáři `mobile`.

**Požadovaný assert contract:** Text obsahuje `lluPripojenoPodtitulek(` (komentář: kontrola, že test neběží naprázdno) a neobsahuje `${state.lluEmail}`.

**Meze:** Textová kontrola zdroje, ne běh obrazovky; soubor se zde nečetl. Helper vynechá jen celé řádky začínající `//`, zápis v komentáři za kódem by případ zachytil (FIND-D3-2000 u helperu). Vazba: maska e-mailu účtu LibreLinkUp nemá vlastní CALC kartu; případ porovnává jen text podtitulku nebo text zdroje obrazovky.

### Vlastní pomocné definice a registrace

<a id="symbol-a2ed2a527f94ef05"></a>
#### `_bezKomentaru`

**ID:** `SYMBOL-a2ed2a527f94ef05` · **Umístění:** `17–21` · **Role:** pomocná definice

Doc komentář na ř. 17, deklarace na ř. 18: přečte soubor po řádcích, ponechá řádky, které po odsazení nezačínají `//`, a spojí je novým řádkem. Doc komentář slibuje zdroj „bez řádkových komentářů“, aby test nechytal zmínku v komentáři; kód ale vynechá jen celé řádky začínající `//`, takže komentář za kódem na témže řádku i blokový komentář v textu zůstanou a zmínka v nich by se v případu 9.4 počítala. Platí kód (FIND-D3-2000). Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 9.4).

<a id="symbol-ccc4ba5baa01e37c"></a>
#### `main`

**ID:** `SYMBOL-ccc4ba5baa01e37c` · **Umístění:** `23–65` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje 1 skupinu; volajícím je testovací framework.

<a id="symbol-e632569874f54ba0"></a>
#### `main.@group:1`

**ID:** `SYMBOL-e632569874f54ba0` · **Volání:** ř. 24 · **Umístění:** `24–64` · **Role:** registrační kořen

Skupina `MCG03 — podtitulek přihlášeného LLU účtu` registruje 4 případy (č. 9.1, 9.2, 9.3, 9.4).

## Modul 10: `logout_confirm_dialog_test.dart`

**Zdroj:** `mobile/test/presentation/logout_confirm_dialog_test.dart`

Případy vykreslí menu [`MenuPage`](../mobile/menu-rozcestnik.md#symbol-4bf82b6d5d24540d) v aplikaci s routerem přes [`_app`](#symbol-58cd676e1b0c2336) (trasa `/menu` a náhradní přihlašovací obrazovka s textem `LOGIN`), klepnou na „Odhlásit se“ a ověřují potvrzovací dialog a volání `logout` na atrapě [`MockAuthRepository`](#symbol-667653660e1ceadd). Plocha má velikost 900 × 2400 z konstanty modulu `_surface` (doc komentář ř. 34–36: řádek odhlášení by jinak ležel mimo viewport). Hlavička ř. 1–16 popisuje rozhodnutí z 26. 8. 2026 a dopad bez varování (zastavené alarmy); to je zdůvodnění autora testu, ne výsledek této reference. Případy alarmy nespouštějí.

### Dohledatelné test cases

<a id="symbol-5a0b6061bb642ba4"></a>
#### 10.1 Klepnutí na „Odhlásit se“ nejdřív ukáže varování a neodhlásí

**ID:** `SYMBOL-5a0b6061bb642ba4` · **Volání `testWidgets`:** ř. 78 · **Callback:** `79–93` · **Původní název:** `klepnutí na Odhlásit se nejdřív ukáže varování, neodhlásí`

**Příprava:** Plocha `_surface` (vrácení v úklidu); aplikace z [`_app`](#symbol-58cd676e1b0c2336); klepnutí na text `Odhlásit se` v menu.

**Požadovaný assert contract:** Dialog `AlertDialog` je právě jeden, text `Opravdu se odhlásit?` je právě jednou a `logout` se nezavolal.

**Meze:** Text varování se tu dál nekontroluje (dokládá ho případ 10.2). Vazba: odhlášení a jeho potvrzovací dialog nemají CALC kartu; případ ověřuje jen dialog, jeho texty, navigaci a volání atrapy odhlášení.

<a id="symbol-2f725e60d814cc50"></a>
#### 10.2 Varování mluví o alarmech

**ID:** `SYMBOL-2f725e60d814cc50` · **Volání `testWidgets`:** ř. 95 · **Callback:** `96–122` · **Původní název:** `varování mluví o alarmech (nejdůležitější dopad)`

**Příprava:** Plocha `_surface`; aplikace z [`_app`](#symbol-58cd676e1b0c2336); klepnutí na `Odhlásit se`; texty všech prvků `Text` uvnitř dialogu převedené na malá písmena.

**Požadovaný assert contract:** Některý text obsahuje `alarmy` a některý text obsahuje `glykémii`.

**Meze:** Že jde o nejdůležitější dopad, je hodnocení autora testu; přesné znění se nekontroluje. Vazba: odhlášení a jeho potvrzovací dialog nemají CALC kartu; případ ověřuje jen dialog, jeho texty, navigaci a volání atrapy odhlášení.

<a id="symbol-40fcd4015fe5cd9f"></a>
#### 10.3 „Zrušit“ neodhlásí a nechá uživatele v aplikaci

**ID:** `SYMBOL-40fcd4015fe5cd9f` · **Volání `testWidgets`:** ř. 124 · **Callback:** `124–140` · **Původní název:** `Zrušit NEodhlásí a nechá uživatele v aplikaci`

**Příprava:** Plocha `_surface`; aplikace z [`_app`](#symbol-58cd676e1b0c2336); klepnutí na `Odhlásit se` a pak na `Zrušit`.

**Požadovaný assert contract:** Dialog není, `logout` se nezavolal, text `LOGIN` není a `MenuPage` je právě jedna.

**Meze:** Jen tlačítko „Zrušit“; zavření dialogu mimo tlačítko se nezkouší. Vazba: odhlášení a jeho potvrzovací dialog nemají CALC kartu; případ ověřuje jen dialog, jeho texty, navigaci a volání atrapy odhlášení.

<a id="symbol-772c20c8a2b629e2"></a>
#### 10.4 „Odhlásit se“ v dialogu odhlášení dokončí

**ID:** `SYMBOL-772c20c8a2b629e2` · **Volání `testWidgets`:** ř. 142 · **Callback:** `142–156` · **Původní název:** `Odhlásit se v dialogu odhlášení dokončí`

**Příprava:** Plocha `_surface`; aplikace z [`_app`](#symbol-58cd676e1b0c2336); klepnutí na `Odhlásit se` v menu a pak na tlačítko v dialogu přes [`_confirmInDialog`](#symbol-7ff73473fa52ad5a).

**Požadovaný assert contract:** `logout` se zavolal právě jednou a text `LOGIN` je právě jednou.

**Meze:** Zastavení pollerů a úklid po odhlášení se tu nekontrolují; `logout` je atrapa. Vazba: odhlášení a jeho potvrzovací dialog nemají CALC kartu; případ ověřuje jen dialog, jeho texty, navigaci a volání atrapy odhlášení.

### Vlastní pomocné definice a registrace

<a id="symbol-667653660e1ceadd"></a>
#### `MockAuthRepository`

**ID:** `SYMBOL-667653660e1ceadd` · **Umístění:** `30` · **Role:** atrapa nebo třída na oko

Atrapa `AuthRepository` z knihovny mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu nepoužívá přímo; používají ho registrace [`main.@setUp:1`](#symbol-c3c60e3c03d75f72), deklarace modulu na ř. 32.

<a id="symbol-58cd676e1b0c2336"></a>
#### `_app`

**ID:** `SYMBOL-58cd676e1b0c2336` · **Umístění:** `39–56` · **Role:** pomocná definice

Vrátí `MaterialApp.router` s českým locale, delegáty překladů a `GoRouter` se startem na `/menu`: trasa `/menu` staví `MenuPage`, trasa `/login` obrazovku s textem `LOGIN`. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-7ff73473fa52ad5a"></a>
#### `_confirmInDialog`

**ID:** `SYMBOL-7ff73473fa52ad5a` · **Umístění:** `58–62` · **Role:** pomocná definice

Doc komentář na ř. 58, deklarace na ř. 59: getter nejvyšší úrovně, který najde text `Odhlásit se` uvnitř `AlertDialog` (komentář: tentýž text je i v menu). Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 10.4).

<a id="symbol-4f24bc26b697f6fb"></a>
#### `main`

**ID:** `SYMBOL-4f24bc26b697f6fb` · **Umístění:** `64–157` · **Role:** registrační kořen

Registrační kořen bez vlastní přípravy. Lokální `void main()` registruje `setUp`, `tearDown` a 4 případy na nejvyšší úrovni; volajícím je testovací framework.

<a id="symbol-c3c60e3c03d75f72"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-c3c60e3c03d75f72` · **Volání:** ř. 65 · **Umístění:** `65–72` · **Role:** registrační kořen

Před každým případem: nová [`MockAuthRepository`](#symbol-667653660e1ceadd) do proměnné modulu `_auth` s předpisem, že `logout` asynchronně skončí, atrapa uživatelských nastavení ze sdíleného helperu, reset `GetIt` a registrace atrapy autentizace a nastavení.

<a id="symbol-5a75c2da5213b77d"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-5a75c2da5213b77d` · **Volání:** ř. 74 · **Umístění:** `74–76` · **Role:** registrační kořen

Po každém případu reset `GetIt`.

## Dohledatelnost vnořených funkcí

Vnořené closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce; vlastníkem je nejbližší obalující případ, helper nebo metoda, a není-li žádný, registrace. Ordinál `@štítek:N` (štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka. Pojmenované lokální funkce jsou výše mezi pomocnými definicemi s vlastníkem.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-89019f6ff364018c"></a>`SYMBOL-89019f6ff364018c` · 30–33 | `main.pumpHub.@addTearDown:1`, úklid `addTearDown` | [helper `main.pumpHub`](#symbol-774b15c99500284f) | Po případu vrátí fyzickou velikost plochy a poměr pixelů na výchozí hodnoty. |
| <a id="symbol-73cede9dfa26d9d1"></a>`SYMBOL-73cede9dfa26d9d1` · 82–95 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-e6fdf73d3ce77525) | Volání `api.suggest` s `any` pro každý pojmenovaný argument. |
| <a id="symbol-6e34760399285941"></a>`SYMBOL-6e34760399285941` · 95 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-e6fdf73d3ce77525) | Ignoruje vstup a asynchronně vrátí `BolusSuggestionResponse.fromJson` z [`_navrh`](#symbol-30799104cae0b729). |
| <a id="symbol-cb70800b79bab279"></a>`SYMBOL-cb70800b79bab279` · 127 | `main.pumpCard.@runAsync:1`, akce `runAsync` | [helper `main.pumpCard`](#symbol-43cfad204bca1d60) | Zavolá `loadSuggestion` Cubitu pro jídlo 1, porci 100 a 60 g sacharidů. |
| <a id="symbol-38ee810c67e08dca"></a>`SYMBOL-38ee810c67e08dca` · 140 | `main.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.pumpCard`](#symbol-43cfad204bca1d60) | Prázdná akce potvrzení. |
| <a id="symbol-4322c792822fd016"></a>`SYMBOL-4322c792822fd016` · 141 | `main.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.pumpCard`](#symbol-43cfad204bca1d60) | Prázdná akce zrušení. |
| <a id="symbol-b74197e43b56cc0b"></a>`SYMBOL-b74197e43b56cc0b` · 174 | `main.overCitelnost.@map:1`, převod `map` | [helper `main.overCitelnost`](#symbol-b786cbb7b9505b61) | Převede text na jeho řetězec, chybějící na prázdný. |
| <a id="symbol-e736a2ab359319e0"></a>`SYMBOL-e736a2ab359319e0` · 206–219 | `main.@group:3.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:3.@setUp:1`](#symbol-ae2f8d812488d691) | Volání `api.suggest` s `any` pro každý pojmenovaný argument. |
| <a id="symbol-70485ac3fa69c99c"></a>`SYMBOL-70485ac3fa69c99c` · 219 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-ae2f8d812488d691) | Ignoruje vstup a asynchronně vrátí aktuální `odpoved` skupiny. |
| <a id="symbol-559384b525749a00"></a>`SYMBOL-559384b525749a00` · 251 | `main.@group:3.pumpCard.@runAsync:1`, akce `runAsync` | [helper `main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252) | Zavolá `loadSuggestion` Cubitu pro jídlo 1, porci 100 a zadané sacharidy. |
| <a id="symbol-a5be60a036480dd4"></a>`SYMBOL-a5be60a036480dd4` · 263 | `main.@group:3.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252) | Prázdná akce potvrzení. |
| <a id="symbol-6735075c8f60bc29"></a>`SYMBOL-6735075c8f60bc29` · 264 | `main.@group:3.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.@group:3.pumpCard`](#symbol-cbfaf2f6f249b252) | Prázdná akce zrušení. |
| <a id="symbol-6037ee385186bc1a"></a>`SYMBOL-6037ee385186bc1a` · 172 | `_dekoduj.@replaceAllMapped:1`, náhrada `replaceAllMapped` | [helper `_dekoduj`](#symbol-8d7ed71854672d6f) | Převede šestnáctkový kód ze skupiny shody na znak. |
| <a id="symbol-9839443039a2856f"></a>`SYMBOL-9839443039a2856f` · 465 | `main.@group:2.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3) | Volání `profil.updateProfile` s libovolným argumentem. |
| <a id="symbol-123dae8ec8ab5ba7"></a>`SYMBOL-123dae8ec8ab5ba7` · 466 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3) | Asynchronně vrátí prázdnou mapu. |
| <a id="symbol-07d8667943159d5c"></a>`SYMBOL-07d8667943159d5c` · 468–481 | `main.@group:2.@setUp:1.@when:2`, předpis `when` | [registrace `main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3) | Volání `api.suggest` s `any` pro každý pojmenovaný argument. |
| <a id="symbol-6eca137d688998c6"></a>`SYMBOL-6eca137d688998c6` · 481 | `main.@group:2.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-1db3793ca45d12d3) | Asynchronně vrátí aktuální `odpoved` skupiny. |
| <a id="symbol-7bd00fed920f0993"></a>`SYMBOL-7bd00fed920f0993` · 519 | `main.@group:2.pumpCard.@runAsync:1`, akce `runAsync` | [helper `main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05) | Zavolá `loadSuggestion` pro jídlo 1, porci 1 a 30 g sacharidů. |
| <a id="symbol-2a8f18631f7a56c7"></a>`SYMBOL-2a8f18631f7a56c7` · 533 | `main.@group:2.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05) | Prázdná akce potvrzení. |
| <a id="symbol-41b065189fd23d76"></a>`SYMBOL-41b065189fd23d76` · 534 | `main.@group:2.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.@group:2.pumpCard`](#symbol-e75e044c4ae33e05) | Prázdná akce zrušení. |
| <a id="symbol-157bb5db4d2b4a49"></a>`SYMBOL-157bb5db4d2b4a49` · 626 | `main.@group:2.@testWidgets:4.@verify:1`, ověření `verify` | [případ 4.12 `main.@group:2.@testWidgets:4`](#symbol-2dbad0ee73fd8a90) | Volání `updateProfile` se zachyceným argumentem. |
| <a id="symbol-0cde916915c2b836"></a>`SYMBOL-0cde916915c2b836` · 672 | `main.@group:2.@testWidgets:5.@verify:1`, ověření `verify` | [případ 4.13 `main.@group:2.@testWidgets:5`](#symbol-6ac7dbc64056d86c) | Volání `updateProfile` se zachyceným argumentem. |
| <a id="symbol-aebf13657069b37a"></a>`SYMBOL-aebf13657069b37a` · 686 | `main.@group:2.@testWidgets:6.@verifyNever:1`, ověření `verifyNever` | [případ 4.14 `main.@group:2.@testWidgets:6`](#symbol-f6cc48721c898d64) | Volání `updateProfile` s libovolným argumentem, které nesmí nastat. |
| <a id="symbol-c002d337de3ad9e1"></a>`SYMBOL-c002d337de3ad9e1` · 867–869 | `main.@group:3.@testWidgets:1.@ulozProfil:1`, callback `ulozProfil` | [případ 4.20 `main.@group:3.@testWidgets:1`](#symbol-9b46591ebf92788f) | Asynchronně přidá předané pole do seznamu uložených. |
| <a id="symbol-d22fdbee908feb6c"></a>`SYMBOL-d22fdbee908feb6c` · 870–872 | `main.@group:3.@testWidgets:1.@otevritProfil:1`, callback `otevritProfil` | [případ 4.20 `main.@group:3.@testWidgets:1`](#symbol-9b46591ebf92788f) | Asynchronně zvýší počítadlo otevření profilu. |
| <a id="symbol-91a3d1c3fa2284ec"></a>`SYMBOL-91a3d1c3fa2284ec` · 873–875 | `main.@group:3.@testWidgets:1.@poUprave:1`, callback `poUprave` | [případ 4.20 `main.@group:3.@testWidgets:1`](#symbol-9b46591ebf92788f) | Zvýší počítadlo přepočtů. |
| <a id="symbol-59532e9564916c73"></a>`SYMBOL-59532e9564916c73` · 905 | `main.@group:3.@testWidgets:2.@ulozProfil:1`, callback `ulozProfil` | [případ 4.21 `main.@group:3.@testWidgets:2`](#symbol-ce8fbdcfca84e604) | Asynchronně vyhodí výjimku s textem `offline`. |
| <a id="symbol-62a7da794aa9ded2"></a>`SYMBOL-62a7da794aa9ded2` · 980–993 | `main.@group:5.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:5.@setUp:1`](#symbol-4edd79a5904bb6d1) | Volání `api.suggest` s `any` pro každý pojmenovaný argument. |
| <a id="symbol-1a012dbeda433cb4"></a>`SYMBOL-1a012dbeda433cb4` · 993–996 | `main.@group:5.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-4edd79a5904bb6d1) | Uloží pojmenované argumenty volání do `pozadavek` skupiny a vrátí odpověď z [`_json`](#symbol-77d2976077fa586c). |
| <a id="symbol-6dc75d2bf1aed187"></a>`SYMBOL-6dc75d2bf1aed187` · 92 | `_pockat.@runAsync:1`, akce `runAsync` | [helper `_pockat`](#symbol-ebcfb416d5882e99) | Vrátí `Future.delayed` o 100 ms. |
| <a id="symbol-aaf418b521ce6314"></a>`SYMBOL-aaf418b521ce6314` · 100–106 | `_prazdneApi.@onRequest:1`, callback `onRequest` | [helper `_prazdneApi`](#symbol-00535a9f23092752) | Vyřídí požadavek odpovědí 200 s prázdným seznamem. |
| <a id="symbol-0c8fbbe95d679f0b"></a>`SYMBOL-0c8fbbe95d679f0b` · 110 | `_prazdneApi.@when:1`, předpis `when` | [helper `_prazdneApi`](#symbol-00535a9f23092752) | Čtení `api.dio`. |
| <a id="symbol-fd3c05b2ad0d4ef4"></a>`SYMBOL-fd3c05b2ad0d4ef4` · 140 | `_fronta.@where:1`, filtr `where` | [helper `_fronta`](#symbol-464f944433e5d24a) | Typ entity řádku fronty se rovná `SyncService.frontaJidloKatalogu`. |
| <a id="symbol-90acca63d022e93b"></a>`SYMBOL-90acca63d022e93b` · 332–356 | `main.@group:2.@setUp:1.@onRequest:1`, callback `onRequest` | [registrace `main.@group:2.@setUp:1`](#symbol-693c20e1e0b0ae6f) | PUT zaznamená (cesta, tělo) a odpoví 200 s tělem doplněným o id 77 a vracený zdroj; jiný požadavek odpoví 200 s prázdným seznamem. |
| <a id="symbol-6c65857f856c6d6a"></a>`SYMBOL-6c65857f856c6d6a` · 360 | `main.@group:2.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:2.@setUp:1`](#symbol-693c20e1e0b0ae6f) | Čtení `conn.isOnline`. |
| <a id="symbol-779055636f96377e"></a>`SYMBOL-779055636f96377e` · 361 | `main.@group:2.@setUp:1.@when:2`, předpis `when` | [registrace `main.@group:2.@setUp:1`](#symbol-693c20e1e0b0ae6f) | Čtení `conn.onConnectivityChanged`. |
| <a id="symbol-55ddf2110b931c5c"></a>`SYMBOL-55ddf2110b931c5c` · 362 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-693c20e1e0b0ae6f) | Vrátí prázdný proud `bool`. |
| <a id="symbol-734bab91567a9d9f"></a>`SYMBOL-734bab91567a9d9f` · 429–441 | `main.@group:3.@setUp:1.@onRequest:1`, callback `onRequest` | [registrace `main.@group:3.@setUp:1`](#symbol-ba5739795338d3fd) | Zaznamená parametry dotazu a odpoví 200 s `dry_run` ano a prázdnými položkami. |
| <a id="symbol-38bfe83ad6c96177"></a>`SYMBOL-38bfe83ad6c96177` · 492 | `main.@group:4.@testWidgets:1.@jeOnline:1`, callback `jeOnline` | [případ 5.15 `main.@group:4.@testWidgets:1`](#symbol-bac8672f49d80e38) | Vrátí ano. |
| <a id="symbol-aaa494a54fa33aa0"></a>`SYMBOL-aaa494a54fa33aa0` · 493–494 | `main.@group:4.@testWidgets:1.@jidlaVTelefonu:1`, callback `jidlaVTelefonu` | [případ 5.15 `main.@group:4.@testWidgets:1`](#symbol-bac8672f49d80e38) | Asynchronně vrátí jídla v telefonu `Rohlík` a prázdný seznam jídel bez serveru. |
| <a id="symbol-9249fbfa0be79487"></a>`SYMBOL-9249fbfa0be79487` · 495 | `main.@group:4.@testWidgets:1.@poImportu:1`, callback `poImportu` | [případ 5.15 `main.@group:4.@testWidgets:1`](#symbol-bac8672f49d80e38) | Prázdná asynchronní akce. |
| <a id="symbol-f69361408acf0c26"></a>`SYMBOL-f69361408acf0c26` · 524 | `main.@group:4.@testWidgets:2.@jeOnline:1`, callback `jeOnline` | [případ 5.16 `main.@group:4.@testWidgets:2`](#symbol-bdbd53edbd4fbf6e) | Vrátí ano. |
| <a id="symbol-c032b5d64d09d4ea"></a>`SYMBOL-c032b5d64d09d4ea` · 525–526 | `main.@group:4.@testWidgets:2.@jidlaVTelefonu:1`, callback `jidlaVTelefonu` | [případ 5.16 `main.@group:4.@testWidgets:2`](#symbol-bdbd53edbd4fbf6e) | Asynchronně vrátí prázdné seznamy jídel. |
| <a id="symbol-c4101a8ff8d32949"></a>`SYMBOL-c4101a8ff8d32949` · 527 | `main.@group:4.@testWidgets:2.@poImportu:1`, callback `poImportu` | [případ 5.16 `main.@group:4.@testWidgets:2`](#symbol-bdbd53edbd4fbf6e) | Prázdná asynchronní akce. |
| <a id="symbol-a9b32509f85dc774"></a>`SYMBOL-a9b32509f85dc774` · 545–549 | `main.@group:5.@testWidgets:1.@runAsync:1`, akce `runAsync` | [případ 5.17 `main.@group:5.@testWidgets:1`](#symbol-fdfc6edf9e674b8f) | Vloží položky `Snickers`, `Knedlík` a `Rohlík` přes [`_vlozJidlo`](#symbol-a657e14189c32f1d). |
| <a id="symbol-d64a20f7f725ec92"></a>`SYMBOL-d64a20f7f725ec92` · 563–565 | `main.@group:5.@testWidgets:2.@runAsync:1`, akce `runAsync` | [případ 5.18 `main.@group:5.@testWidgets:2`](#symbol-d17c3a419169f14e) | Vloží položku `Snickers` se zdrojem `ai` přes [`_vlozJidlo`](#symbol-a657e14189c32f1d) a uloží její id. |
| <a id="symbol-579e8a83393d038f"></a>`SYMBOL-579e8a83393d038f` · 591–594 | `main.@group:5.@testWidgets:2.@runAsync:2`, akce `runAsync` | [případ 5.18 `main.@group:5.@testWidgets:2`](#symbol-d17c3a419169f14e) | Načte položku podle id a frontu přes [`_fronta`](#symbol-464f944433e5d24a). |
| <a id="symbol-6f5042fe5ed00ccc"></a>`SYMBOL-6f5042fe5ed00ccc` · 606–608 | `main.@group:5.@testWidgets:3.@runAsync:1`, akce `runAsync` | [případ 5.19 `main.@group:5.@testWidgets:3`](#symbol-a5467555d10b8e23) | Vloží položku `Knedlík` se zdrojem `manual` přes [`_vlozJidlo`](#symbol-a657e14189c32f1d) a uloží její id. |
| <a id="symbol-42020620ba0bd2a3"></a>`SYMBOL-42020620ba0bd2a3` · 626–628 | `main.@group:5.@testWidgets:4.@runAsync:1`, akce `runAsync` | [případ 5.20 `main.@group:5.@testWidgets:4`](#symbol-420713aab7c62353) | Vloží položku `Snickers` se zdrojem `ai` přes [`_vlozJidlo`](#symbol-a657e14189c32f1d). |
| <a id="symbol-818d6a79e087bbcb"></a>`SYMBOL-818d6a79e087bbcb` · 76–81 | `main.@testWidgets:1.@setMockMethodCallHandler:1`, obsluha `setMockMethodCallHandler` | [případ 6.1 `main.@testWidgets:1`](#symbol-50842be8f593df6d) | Pro metodu `Clipboard.getData` vrátí mapu s textem odpovědi chatu, jinak `null`. |
| <a id="symbol-0813b0b5d98b3301"></a>`SYMBOL-0813b0b5d98b3301` · 84–85 | `main.@testWidgets:1.@addTearDown:1`, úklid `addTearDown` | [případ 6.1 `main.@testWidgets:1`](#symbol-50842be8f593df6d) | Zruší obsluhu kanálu `SystemChannels.platform`. |
| <a id="symbol-4d12148586c3747d"></a>`SYMBOL-4d12148586c3747d` · 95–96 | `main.@testWidgets:1.@jidlaVTelefonu:1`, callback `jidlaVTelefonu` | [případ 6.1 `main.@testWidgets:1`](#symbol-50842be8f593df6d) | Asynchronně vrátí prázdné seznamy jídel. |
| <a id="symbol-f8992c7c0acf6cc5"></a>`SYMBOL-f8992c7c0acf6cc5` · 97 | `main.@testWidgets:1.@jeOnline:1`, callback `jeOnline` | [případ 6.1 `main.@testWidgets:1`](#symbol-50842be8f593df6d) | Vrátí ano. |
| <a id="symbol-c7cded6ee9a0c30a"></a>`SYMBOL-c7cded6ee9a0c30a` · 98 | `main.@testWidgets:1.@poImportu:1`, callback `poImportu` | [případ 6.1 `main.@testWidgets:1`](#symbol-50842be8f593df6d) | Prázdná asynchronní akce. |
| <a id="symbol-a87b5be8a25ef94d"></a>`SYMBOL-a87b5be8a25ef94d` · 131–132 | `main.pumpStranku.@jidlaVTelefonu:1`, callback `jidlaVTelefonu` | [helper `main.pumpStranku`](#symbol-86ca4e8cf487c6b7) | Asynchronně vrátí zadaná jídla v telefonu a prázdný seznam jídel bez serveru. |
| <a id="symbol-10c708baddde3479"></a>`SYMBOL-10c708baddde3479` · 133 | `main.pumpStranku.@jeOnline:1`, callback `jeOnline` | [helper `main.pumpStranku`](#symbol-86ca4e8cf487c6b7) | Vrátí zadaný stav online. |
| <a id="symbol-d74dd08f5bf2efcc"></a>`SYMBOL-d74dd08f5bf2efcc` · 134 | `main.pumpStranku.@poImportu:1`, callback `poImportu` | [helper `main.pumpStranku`](#symbol-86ca4e8cf487c6b7) | Asynchronně zavolá zadanou akci po importu, je-li nastavena. |
| <a id="symbol-c40c2d42062e477d"></a>`SYMBOL-c40c2d42062e477d` · 179 | `main.@testWidgets:2.@poImportu:1`, akce `poImportu` | [případ 7.2 `main.@testWidgets:2`](#symbol-f34e6f51aeeefb65) | Zvýší počítadlo synchronizace. |
| <a id="symbol-01b129ed9412d771"></a>`SYMBOL-01b129ed9412d771` · 187 | `main.@testWidgets:2.@map:1`, převod `map` | [případ 7.2 `main.@testWidgets:2`](#symbol-f34e6f51aeeefb65) | Z volání dvojníka vezme příznak náhledu. |
| <a id="symbol-4dfadd339996ec5f"></a>`SYMBOL-4dfadd339996ec5f` · 200–212 | `main.@testWidgets:3.@_FakeApi:1`, odpověď předaná `_FakeApi` | [případ 7.3 `main.@testWidgets:3`](#symbol-737477fd56e03c12) | Vezme výsledky z [`vseVytvoreno`](#symbol-2e22e5248974497a), první nechá a ostatní vrátí jako `rejected` s kódem `carbs_over_user_limit`. |
| <a id="symbol-c5df3785debdb31c"></a>`SYMBOL-c5df3785debdb31c` · 221 | `main.@testWidgets:3.@map:1`, převod `map` | [případ 7.3 `main.@testWidgets:3`](#symbol-737477fd56e03c12) | Z volání dvojníka vezme příznak náhledu. |
| <a id="symbol-b42297498e587f54"></a>`SYMBOL-b42297498e587f54` · 303–314 | `main.@test:1.@onRequest:1`, callback `onRequest` | [případ 7.7 `main.@test:1`](#symbol-ed0282034fe2277b) | Odpoví 200 s formátem katalogu, verzí 1, časem exportu a prázdnými položkami. |
| <a id="symbol-c42c959ab251ddcf"></a>`SYMBOL-c42c959ab251ddcf` · 329–361 | `main.@test:2.@onRequest:1`, callback `onRequest` | [případ 7.8 `main.@test:2`](#symbol-a7f711e47ef809ea) | Zaznamená požadavek; při `dry_run` `false` ho odmítne chybou 422 s kódem `too_many_items`, jinak odpoví 200 s náhledem o položce `Rohlík` `created`. |
| <a id="symbol-f05640cd70f96b89"></a>`SYMBOL-f05640cd70f96b89` · 377 | `main.@test:2.@having:1`, vlastnost `having` | [případ 7.8 `main.@test:2`](#symbol-a7f711e47ef809ea) | Vrátí kód chyby `ChybaSouboruKatalogu`. |
| <a id="symbol-e0d1468778814cc2"></a>`SYMBOL-e0d1468778814cc2` · 122 | `main.@group:1.najdi.@ulozDoTelefonu:1`, callback `ulozDoTelefonu` | [helper `main.@group:1.najdi`](#symbol-dcf372998fc21e4e) | Uloží potravinu do mezipaměti přes `potravinaDoCache`. |
| <a id="symbol-213f12a08c37690c"></a>`SYMBOL-213f12a08c37690c` · 131–134 | `main.@group:1.@test:1.@server:1`, funkce serveru `server` | [případ 8.1 `main.@group:1.@test:1`](#symbol-f432f98744377171) | Zvýší počítadlo volání a vrátí [`_jogurt`](#symbol-c2a71b43c9737240) s 60 g. |
| <a id="symbol-90881f4d2593362a"></a>`SYMBOL-90881f4d2593362a` · 155–158 | `main.@group:1.@test:2.@server:1`, funkce serveru `server` | [případ 8.2 `main.@group:1.@test:2`](#symbol-84e603437413baa9) | Zvýší počítadlo volání a vrátí [`_jogurt`](#symbol-c2a71b43c9737240) s 60 g. |
| <a id="symbol-037f164e4bdbb98b"></a>`SYMBOL-037f164e4bdbb98b` · 178–181 | `main.@group:1.@test:3.@server:1`, funkce serveru `server` | [případ 8.3 `main.@group:1.@test:3`](#symbol-968b7a500c3e378f) | Vyhodí `DioException` typu `connectionError` pro cestu hledání podle kódu. |
| <a id="symbol-101560cff512f781"></a>`SYMBOL-101560cff512f781` · 191 | `main.@group:1.@test:4.@server:1`, funkce serveru `server` | [případ 8.4 `main.@group:1.@test:4`](#symbol-aa34dec8a46435fc) | Asynchronně vrátí `null`. |
| <a id="symbol-0d93527f8f6caf9f"></a>`SYMBOL-0d93527f8f6caf9f` · 211 | `main.@group:1.@test:5.@zeServeru:1`, funkce serveru `zeServeru` | [případ 8.5 `main.@group:1.@test:5`](#symbol-41a5a70c31c2430d) | Asynchronně vrátí `null`. |
| <a id="symbol-5ecf6d9fbaf4ffb2"></a>`SYMBOL-5ecf6d9fbaf4ffb2` · 213 | `main.@group:1.@test:5.@ulozDoTelefonu:1`, callback `ulozDoTelefonu` | [případ 8.5 `main.@group:1.@test:5`](#symbol-41a5a70c31c2430d) | Uloží potravinu do mezipaměti přes `potravinaDoCache`. |
| <a id="symbol-2504b3d05f901586"></a>`SYMBOL-2504b3d05f901586` · 232 | `main.@group:2.@test:1.@map:1`, převod `map` | [případ 8.6 `main.@group:2.@test:1`](#symbol-86b09cd1d72ad2a7) | Z položky výsledku vezme sacharidy na 100 g. |
| <a id="symbol-b26759c0da16a582"></a>`SYMBOL-b26759c0da16a582` · 362–375 | `main.@group:4.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:4.@setUp:1`](#symbol-c6dc1e561ca00788) | Volání `api.suggest` s `any` pro každý pojmenovaný argument. |
| <a id="symbol-9f42f5f790092a94"></a>`SYMBOL-9f42f5f790092a94` · 375 | `main.@group:4.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:4.@setUp:1`](#symbol-c6dc1e561ca00788) | Asynchronně vrátí aktuální `odpoved` skupiny. |
| <a id="symbol-0d0f4021b8121575"></a>`SYMBOL-0d0f4021b8121575` · 412 | `main.@group:4.pumpCard.@runAsync:1`, akce `runAsync` | [helper `main.@group:4.pumpCard`](#symbol-317508d0307d469e) | Zavolá `loadSuggestion` pro jídlo 1, porci 100 a 60 g sacharidů. |
| <a id="symbol-f96520ca8e0fc19c"></a>`SYMBOL-f96520ca8e0fc19c` · 424 | `main.@group:4.pumpCard.@onConfirm:1`, callback `onConfirm` | [helper `main.@group:4.pumpCard`](#symbol-317508d0307d469e) | Prázdná akce potvrzení. |
| <a id="symbol-85db2e2472026005"></a>`SYMBOL-85db2e2472026005` · 425 | `main.@group:4.pumpCard.@onCancel:1`, callback `onCancel` | [helper `main.@group:4.pumpCard`](#symbol-317508d0307d469e) | Prázdná akce zrušení. |
| <a id="symbol-3701f750d014304e"></a>`SYMBOL-3701f750d014304e` · 618–629 | `main.@testWidgets:1.@builder:1`, stavitel `builder` | [případ 8.25 `main.@testWidgets:1`](#symbol-3c703fd6f991cd35) | Postaví na střed tlačítko `otevřít`. |
| <a id="symbol-c5ae9e5a83cb8519"></a>`SYMBOL-c5ae9e5a83cb8519` · 620–626 | `main.@testWidgets:1.@builder:1.@onPressed:1`, callback `onPressed` | [případ 8.25 `main.@testWidgets:1`](#symbol-3c703fd6f991cd35) | Otevře list karty přes `MealInsightCard.otevritList` s kontextem stavitele. |
| <a id="symbol-a94648a4e0d0e726"></a>`SYMBOL-a94648a4e0d0e726` · 622–625 | `main.@testWidgets:1.@builder:1.@onPressed:1.@otevritList:1`, obsah předaný `otevritList` | [případ 8.25 `main.@testWidgets:1`](#symbol-3c703fd6f991cd35) | Vrátí `SizedBox` výšky 300 s textem `obsah karty` na středu. |
| <a id="symbol-25871dc2fc99d089"></a>`SYMBOL-25871dc2fc99d089` · 869–874 | `main.@group:7.@test:6.@zeServeru:1`, funkce serveru `zeServeru` | [případ 8.37 `main.@group:7.@test:6`](#symbol-166ab83d25f7586f) | Asynchronně vrátí `Jogurt bílý` s kódem `_kod`, 14 g a `needs_refresh` ano. |
| <a id="symbol-df1cf946cdf4baae"></a>`SYMBOL-df1cf946cdf4baae` · 876 | `main.@group:7.@test:6.@ulozDoTelefonu:1`, callback `ulozDoTelefonu` | [případ 8.37 `main.@group:7.@test:6`](#symbol-166ab83d25f7586f) | Uloží potravinu do mezipaměti přes `potravinaDoCache`. |
| <a id="symbol-0297cab7a4b82f8a"></a>`SYMBOL-0297cab7a4b82f8a` · 20 | `_bezKomentaru.@where:1`, filtr `where` | [helper `_bezKomentaru`](#symbol-a2ed2a527f94ef05) | Ponechá řádky, které po odsazení nezačínají `//`. |
| <a id="symbol-7bf581535ee567ba"></a>`SYMBOL-7bf581535ee567ba` · 43 | `_app.@builder:1`, stavitel `builder` | [helper `_app`](#symbol-58cd676e1b0c2336) | Postaví `MenuPage`. |
| <a id="symbol-92e133082cb2afee"></a>`SYMBOL-92e133082cb2afee` · 46 | `_app.@builder:2`, stavitel `builder` | [helper `_app`](#symbol-58cd676e1b0c2336) | Postaví `Scaffold` s textem `LOGIN`. |
| <a id="symbol-1a9c8aa05be61940"></a>`SYMBOL-1a9c8aa05be61940` · 67 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-c3c60e3c03d75f72) | Volání `_auth.logout()`. |
| <a id="symbol-2b284f97f6942be8"></a>`SYMBOL-2b284f97f6942be8` · 67 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-c3c60e3c03d75f72) | Asynchronně skončí bez hodnoty. |
| <a id="symbol-6b8825573d4a8b52"></a>`SYMBOL-6b8825573d4a8b52` · 81 | `main.@testWidgets:1.@addTearDown:1`, úklid `addTearDown` | [případ 10.1 `main.@testWidgets:1`](#symbol-5a0b6061bb642ba4) | Vrátí velikost plochy na výchozí. |
| <a id="symbol-7f403917df6c72c0"></a>`SYMBOL-7f403917df6c72c0` · 92 | `main.@testWidgets:1.@verifyNever:1`, ověření `verifyNever` | [případ 10.1 `main.@testWidgets:1`](#symbol-5a0b6061bb642ba4) | Volání `_auth.logout()`, které nesmí nastat. |
| <a id="symbol-9b225ac20015c826"></a>`SYMBOL-9b225ac20015c826` · 98 | `main.@testWidgets:2.@addTearDown:1`, úklid `addTearDown` | [případ 10.2 `main.@testWidgets:2`](#symbol-2f725e60d814cc50) | Vrátí velikost plochy na výchozí. |
| <a id="symbol-f4feb708ceacd550"></a>`SYMBOL-f4feb708ceacd550` · 109 | `main.@testWidgets:2.@map:1`, převod `map` | [případ 10.2 `main.@testWidgets:2`](#symbol-2f725e60d814cc50) | Vezme text prvku (chybějící jako prázdný) malými písmeny. |
| <a id="symbol-74a30a4e3b20fcc1"></a>`SYMBOL-74a30a4e3b20fcc1` · 113 | `main.@testWidgets:2.@any:1`, podmínka `any` | [případ 10.2 `main.@testWidgets:2`](#symbol-2f725e60d814cc50) | Text obsahuje `alarmy`. |
| <a id="symbol-4df2c2cb8286fa67"></a>`SYMBOL-4df2c2cb8286fa67` · 118 | `main.@testWidgets:2.@any:2`, podmínka `any` | [případ 10.2 `main.@testWidgets:2`](#symbol-2f725e60d814cc50) | Text obsahuje `glykémii`. |
| <a id="symbol-fc666b683e56bf0a"></a>`SYMBOL-fc666b683e56bf0a` · 126 | `main.@testWidgets:3.@addTearDown:1`, úklid `addTearDown` | [případ 10.3 `main.@testWidgets:3`](#symbol-40fcd4015fe5cd9f) | Vrátí velikost plochy na výchozí. |
| <a id="symbol-c8fd4f3ab111fc35"></a>`SYMBOL-c8fd4f3ab111fc35` · 137 | `main.@testWidgets:3.@verifyNever:1`, ověření `verifyNever` | [případ 10.3 `main.@testWidgets:3`](#symbol-40fcd4015fe5cd9f) | Volání `_auth.logout()`, které nesmí nastat. |
| <a id="symbol-bed0fd89bec7c080"></a>`SYMBOL-bed0fd89bec7c080` · 144 | `main.@testWidgets:4.@addTearDown:1`, úklid `addTearDown` | [případ 10.4 `main.@testWidgets:4`](#symbol-772c20c8a2b629e2) | Vrátí velikost plochy na výchozí. |
| <a id="symbol-de641d00d8eaa172"></a>`SYMBOL-de641d00d8eaa172` · 154 | `main.@testWidgets:4.@verify:1`, ověření `verify` | [případ 10.4 `main.@testWidgets:4`](#symbol-772c20c8a2b629e2) | Volání `_auth.logout()`, které proběhlo právě jednou. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy a komentáře jako „nikdy“, „nesmí“ nebo „vždy“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje zdroj aplikace a lokalizaci jen textovou přítomností zápisu v souboru, ne během; meze to uvádějí. Hlavičky a komentáře o auditech, rozhodnutích a stavu před opravou („Dnes: …“, „dnes spadne“) jsou historické poznámky, ne výsledek této reference. Dávky v případech jsou pevná data atrap; žádný případ dávku nepočítá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Obsah modulů 4, 8 a 9 se liší od zmrazeného pinu; posunuté rozsahy (o 1 řádek) má jen modul 4 a zmrazený rozsah je u jeho identit uveden jako historie. Přiřazení všech 345 existujících identit k případům, pomocným definicím, registracím a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, zařízení, síť, server ani soubory, které případy čtou za běhu: `lib/l10n/app_cs.arb`, `lib/presentation/pages/settings/settings_page.dart`, `lib/presentation/pages/profile/profile_page.dart`, soubory v `lib/presentation/pages/quick_add`, `meal_insight_card.dart`, `meal_detail_page.dart`, `food_search_page.dart`, `bolus_offer_after_meal.dart` a `sensor_libre_page.dart`. Nečetly se ani sdílené testovací helpery `test/helpers/mock_sync_service.dart` a `test/helpers/mock_user_settings_service.dart` ani serverové texty zmíněné v komentářích (`backend/locales/cs.py`). Produkční moduly se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
