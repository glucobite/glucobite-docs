# Testy dávky: párování korekce s perem, kalkulačka korekce, vstupy kalkulačky a karta rozpisu

**Vlastník oblasti:** vývoj / testy mobilní kalkulačky korekce a jejích upozornění, párování korekce s dávkou z pera, vstupů kalkulačky k jídlu (glukometr proti CGM, porce, čísla), karty návrhu dávky a jejího rozpisu, popisku TIR trendu a historie jídla na kartě.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/presentation/historie_jidla_text_arb_f1_5_2026_10_07_test.dart` | `9f4b35e2fd7995d56e5d5711a612945af8cb169ece7c226e0694917a7755b59c` | 79 |
| `mobile/test/presentation/historie_jidla_vyskyty_u2_3_2026_10_07_test.dart` | `d1cc4f6b5f403c02ed011888f3d1a64847b73f59588da29ffef4319434e44f93` | 313 |
| `mobile/test/presentation/insulin_statistics_tir_popisek_test.dart` | `45bfead2a57cfcdd313676b683f036304147b51fc15e9de659641aa02a596cd8` | 264 |
| `mobile/test/presentation/kalkulacka_korekce_b10_2026_10_02_test.dart` | `b07f42ed16feb475cc283e63166c76d835ed1ccea59ffd51471762a323fb172d` | 476 |
| `mobile/test/presentation/kalkulacka_vstupy_2026_09_25_test.dart` | `617fd0ab3e628908203822c0a9441735889cc77d7c3e7eb58f882553a6ae689b` | 845 |
| `mobile/test/presentation/karta_davky_tlacitko_rozpisu_u6_f2_2026_10_13_test.dart` | `31fe7e36251929fa4ba8deb837d2fb7eadd9b7eb7da02537d09f7259202454e0` | 378 |
| `mobile/test/presentation/korekce_opr1_2026_10_02_test.dart` | `266e48a6b991d71d0ded1185b23eba724d06de33ce588bda52d5a4cff8adf26d` | 422 |
| `mobile/test/presentation/korekce_parovani_pero_u2_4_2026_10_07_test.dart` | `98bb0a2ea73eacce2fffd8360a185cfd5ab3aa0c64b4288f6697731641a280f6` | 552 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla dávky](../../medicina/davka.md) · [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) · [Mobilní kontrakt kalkulačky](../../technika/kalkulacka-mobilni-kontrakt.md) · [Karta návrhu](../../technika/karta-navrhu.md) · [Korekce a pero](../../technika/korekce-a-pero.md) · [Testy dávky: na pero a opravy](davka-na-pero-nabeh-opravy-a-jidla.md) · [Testy dávky: korekce, ISF a historie](davka-korekce-isf-historie-a-zaznamy.md) · [Testy dávky: záchrana, rozpad a strop](davka-zachrana-rozpad-strop-a-druha-davka.md)

Osm mobilních testových modulů Flutteru. Pokrývají text o nedostupné historii jídla v ARB, pravidlo, které záznamy patří do historie jídla na kartě návrhu dávky, popisek TIR trendu na obrazovce statistik, kalkulačku korekce bez jídla (B10) a její upozornění a rozpad se stropem (OPR-1), vstupy kalkulačky k jídlu (glukometr proti CGM, desetinná čárka, malé porce, zavření karty při potvrzování), čitelnost tlačítka rozpisu na kartě dávky a znaménko nuly v řádku rozpisu a párování korekce s dávkou z pera po skenu (U2-4). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 262 evidovaných identit: 86 terminálních test cases, 65 vlastních pomocných definic (třídy na oko s členy, helpery a lokální funkce), 50 registračních kořenů (osm `main`, jejich skupiny, `setUp` a `tearDown`) a 61 vnořených closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Dávky a jejich složky jsou v jednotkách inzulinu U, glykémie z CGM i glukometru v mmol/l, sacharidy v gramech (g), poměr ICR v g na 1 U a ISF v mmol/l na 1 U. Porce jsou v jednotce jídla (`porce`, `ks`). Stáří glykémie a okna jsou v minutách, kontrast barev je poměr podle WCAG 2.1. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Odpovědi serveru jsou v testech pevné atrapy; výpočet dávky, korekce, stropů ani IOB tato stránka nemění ani nehodnotí a čísla v atrapách jen přiřazuje k výpočetním kartám.

- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — která glykémie (CGM nebo glukometr), čerstvost a trend vstupují do požadavku kalkulačky (moduly 4, 5 a 7).
- [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) — texty rozpadu korekce, stropů a párování korekce s řádkem pera (moduly 4, 7 a 8).
- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — text rozpisu na kartě návrhu a hodnoty jeho řádků (modul 6).
- [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) — sacharidy na zadané množství a otevření dávkové karty (modul 5).
- [CALC-POTVRZENI](../../medicina/davka.md) — potvrzení návrhu a „skutečně podáno“ (moduly 5 a 8).
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md) a [CALC-NA-PERO](../../medicina/davka.md) — složky korekce, pojistky a stropy, autorita IOB a zaokrouhlení na pero v atrapách odpovědí serveru (moduly 4 a 7).
- [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md) a [CALC-BANDS](../../medicina/statistiky.md) — stav sekce statistik a pásmo TIR, ze kterého vzniká popisek TIR trendu (modul 3).

Případy modulů 1 a 2 (text o nedostupné historii, výběr záznamů do historie jídla) a případy čistě o vzhledu nebo navigaci vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře v testech uvádějí, z jakých situací a rozhodnutí majitele očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference.

## Modul 1: `historie_jidla_text_arb_f1_5_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/historie_jidla_text_arb_f1_5_2026_10_07_test.dart`

Mobilní modul F1-5 (K-U2-3, 7. 10. 2026; U3-5, 8. 10. 2026) hlídá větu „historie tohoto jídla se tady neukazuje“: má být v ARB pod klíčem `historieJidlaNedostupna` ve 3 jazycích, česká verze má vykat a zdrojové soubory nemají obsahovat natvrdo český text. Pomocník `_text` čte text přes `lookupAppLocalizations`. Případy skupiny A a C čtou soubory `lib/l10n/app_<jazyk>.arb`, `lib/core/utils/vyskyty_jidla.dart` a `lib/presentation/widgets/meal_insight_card.dart` jako text, ne chování za běhu. Konstanta `_jazyky` (ř. 19) má 3 jazyky. Hlavička (ř. 10) uvádí, že historie, výpočet ani návrh dávky se tím nemění.

### Dohledatelné test cases

<a id="symbol-a918465af40b8926"></a>
#### 1. ARB obsahuje text pro každý jazyk ze seznamu `_jazyky` a sedí s generovaným Dartem

**ID:** `SYMBOL-a918465af40b8926` · **Volání:** ř. 27 · **Callback:** `27–37` · **Skupina:** [`main.@group:1`](#symbol-68205b3910bb507a) · **Původní název:** `$kod: ARB = generovaný Dart, neprázdné_2026_10_07`

**Příprava:** Případ je registrovaný ve smyčce přes `_jazyky`, tedy jednou pro každý z 3 jazyků. Čte soubor `lib/l10n/app_<jazyk>.arb` a dekóduje JSON.

**Požadovaný assert contract:** Soubor existuje; klíč `historieJidlaNedostupna` je řetězec a po oříznutí není prázdný; `_text(jazyk)` se mu rovná.

**Meze:** Kontroluje text souboru ARB a generovaný překlad, ne zobrazení. Vazba: bez CALC karty (text v ARB a ve zdroji, ne výpočet).

<a id="symbol-a1ae0ceaee646791"></a>
#### 2. Česká verze vyká

**ID:** `SYMBOL-a1ae0ceaee646791` · **Volání:** ř. 46 · **Callback:** `46–55` · **Skupina:** [`main.@group:2`](#symbol-d427e26f46671ddb) · **Původní název:** `cs vyká (žádné „Najdeš" ani jiné tykání)_2026_10_08`

**Příprava:** Český text z `_text('cs')`.

**Požadovaný assert contract:** Obsahuje „Najdete“; neodpovídá regulárnímu výrazu „Najdeš“ ani výrazu pro tykavá slova (tě, ti, tvůj, tvoje, tvé, tvá, jsi, máš jako samostatná slova).

**Meze:** Seznam tykavých slov je výběr autora testu, ne úplný jazykový test. Vazba: bez CALC karty (text v ARB a ve zdroji, ne výpočet).

<a id="symbol-445f3c69fc83745e"></a>
#### 3. Angličtina a slovenština nejsou zkopírovaná čeština

**ID:** `SYMBOL-445f3c69fc83745e` · **Volání:** ř. 57 · **Callback:** `57–63` · **Skupina:** [`main.@group:2`](#symbol-d427e26f46671ddb) · **Původní název:** `en a sk nejsou zkopírovaná čeština_2026_10_07`

**Příprava:** Texty `cs`, `en` a `sk` z `_text`.

**Požadovaný assert contract:** Anglický i slovenský text se liší od českého; anglický neobsahuje znaky s českou nebo slovenskou diakritikou z výčtu testu; slovenský neobsahuje „Najdete“.

**Meze:** Správnost překladu se nekontroluje. Vazba: bez CALC karty (text v ARB a ve zdroji, ne výpočet).

<a id="symbol-171f1809d6d0fc70"></a>
#### 4. Zdroj historie ani karty neobsahuje natvrdo český text

**ID:** `SYMBOL-171f1809d6d0fc70` · **Volání:** ř. 67 · **Callback:** `67–77` · **Skupina:** [`main.@group:3`](#symbol-8ec49cb3ac2ed6d7) · **Původní název:** `vyskyty_jidla.dart ani karta nemají „Najdete je"_2026_10_07`

**Příprava:** Smyčka přes 2 cesty: `lib/core/utils/vyskyty_jidla.dart` a `lib/presentation/widgets/meal_insight_card.dart`; každý soubor se čte jako text.

**Požadovaný assert contract:** Žádný z nich neobsahuje „Najdete je“ ani jméno konstanty `kHistorieJidlaNedostupnaText`.

**Meze:** Kontroluje text zdrojových souborů, ne chování za běhu. Vazba: bez CALC karty (text v ARB a ve zdroji, ne výpočet).

### Vlastní pomocné definice a lifecycle

<a id="symbol-d57b294ded751cee"></a>
#### `_text`

**ID:** `SYMBOL-d57b294ded751cee` · **Umístění:** `21–22` · **Role:** pomocná definice

Vrátí `historieJidlaNedostupna` z `lookupAppLocalizations(Locale(kod))`. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 1, 2, 3).

<a id="symbol-a99fc87884f65bf5"></a>
#### `main`

**ID:** `SYMBOL-a99fc87884f65bf5` · **Umístění:** `24–79` · **Role:** registrační kořen

Lokální `void main()`. Na nejvyšší úrovni registruje 3 skupiny. Volajícím je testovací framework.

<a id="symbol-68205b3910bb507a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-68205b3910bb507a` · **Volání:** ř. 25 · **Umístění:** `25–39` · **Role:** registrační kořen

Skupina `F1-5 A — text je v ARB ve 3 jazycích a sedí s Dartem` obsahuje 1 případ (č. 1). Případ registruje ve smyčce přes `_jazyky`.

<a id="symbol-d427e26f46671ddb"></a>
#### `main.@group:2`

**ID:** `SYMBOL-d427e26f46671ddb` · **Volání:** ř. 45 · **Umístění:** `45–64` · **Role:** registrační kořen

Skupina `F1-5 B — CZ vyká (U3-5), EN bez češtiny` obsahuje 2 případy (č. 2–3). Komentář ř. 41–44 uvádí, že skupina dřív hlídala tykání a po rozhodnutí 8. 10. 2026 hlídá vykání.

<a id="symbol-8ec49cb3ac2ed6d7"></a>
#### `main.@group:3`

**ID:** `SYMBOL-8ec49cb3ac2ed6d7` · **Volání:** ř. 66 · **Umístění:** `66–78` · **Role:** registrační kořen

Skupina `F1-5 C — žádný natvrdo český text ve zdrojáku` obsahuje 1 případ (č. 4).

## Modul 2: `historie_jidla_vyskyty_u2_3_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/historie_jidla_vyskyty_u2_3_2026_10_07_test.dart`

Mobilní modul U2-3 (7. 10. 2026) hlídá, které záznamy jídel ukáže „Historie tohoto jídla“ na kartě návrhu dávky. Podle hlavičky dostávala karta serverové ID jídla, zatímco `meal_events.meal_id` je lokální klíč katalogu, a brala každý záznam se stejným názvem. Skupina 1 volá čisté pravidlo [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) a pro srovnání přepis starého pravidla `_staryFiltr`. Skupina 2 vykreslí kartu [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) nad databází Drift v paměti s atrapou [`BolusCalculatorApiClient.suggest`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4ab8fa8320a3cd4). Porce jsou v jednotce `ks`; hodnota CGM v přípravě je 8,4 mmol/l a sacharidy 60 g, obojí jen jako vstup karty. Hlavička (ř. 21) uvádí, že test s výpočtem dávky nesouvisí.

### Dohledatelné test cases

<a id="symbol-c533ecefb07e6a65"></a>
#### 1. Pizza (lokálně 7) není výskytem rýže (na serveru 7)

**ID:** `SYMBOL-c533ecefb07e6a65` · **Volání:** ř. 55 · **Callback:** `56–60` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `rýže × pizza: pizza (lokálně 7) ⛔ není výskytem rýže (server 7)_2026_10_07`

**Příprava:** Lokální helper `ryze` volá [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) pro rýži s lokálním ID 3, serverovým ID 7 a názvem „Rýže“.

**Požadovaný assert contract:** `ryze(7, 'Pizza')` je `false`; starý filtr `_staryFiltr(7, 'Pizza', 7, 'Rýže')` je `true` (doklad, že staré pravidlo pizzu bralo).

**Meze:** Druhá aserce jen popisuje přepsané staré pravidlo v testu, ne produkční kód před opravou. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-59f05363d752fec9"></a>
#### 2. Nový řádek s lokálním ID a stejným názvem je výskyt

**ID:** `SYMBOL-59f05363d752fec9` · **Volání:** ř. 62 · **Callback:** `63–66` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `rýže: nový řádek s lokálním PK a stejným názvem je výskyt_2026_10_07`

**Příprava:** Helper `ryze`.

**Požadovaný assert contract:** `ryze(3, 'Rýže')` i `ryze(3, '  rýže ')` jsou `true` (velikost písmen a okrajové mezery se ignorují).

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-e8bc401f8e6c4f8d"></a>
#### 3. Lokální ID sedí, název ne: záznam se nebere

**ID:** `SYMBOL-e8bc401f8e6c4f8d` · **Volání:** ř. 68 · **Callback:** `68–70` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `rýže: lokální PK sedí, ale název ne ⇒ ⛔ nebrat_2026_10_07`

**Příprava:** Helper `ryze`.

**Požadovaný assert contract:** `ryze(3, 'Pizza')` je `false`.

**Meze:** Nad rámec uvedené aserce nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-6f70db983027b88a"></a>
#### 4. Starý řádek se serverovým ID jen se shodou názvu

**ID:** `SYMBOL-6f70db983027b88a` · **Volání:** ř. 72 · **Callback:** `72–76` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `starý řádek se serverovým id: jen se shodou názvu_2026_10_07`

**Příprava:** Helper `ryze`.

**Požadovaný assert contract:** `ryze(7, 'Rýže')` je `true` (starý řádek rýže) a `ryze(7, 'Pizza')` je `false` (stejné číslo, jiné jídlo).

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-e2059684fb6d5a2b"></a>
#### 5. Záporná značka ze synchronizace znamená serverové ID

**ID:** `SYMBOL-e2059684fb6d5a2b` · **Volání:** ř. 78 · **Callback:** `78–83` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `záporná značka ze syncu = serverové id_2026_10_07`

**Příprava:** Helper `ryze`.

**Požadovaný assert contract:** `ryze(-7, 'Rýže')` a `ryze(-7, 'jiný název')` jsou `true` (u značky se název nekontroluje); `ryze(-1, 'Rýže')` je `false` (serverové 1 je pizza).

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-20d3eea049d48585"></a>
#### 6. ID 0 nikdy není výskyt, ani se stejným názvem

**ID:** `SYMBOL-20d3eea049d48585` · **Volání:** ř. 85 · **Callback:** `85–99` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `id 0: ⛔ nikdy výskyt, ani se stejným názvem_2026_10_07`

**Příprava:** Helper `ryze` a přímé volání [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) pro záznam „Banán“ s ID 0 a jídlo „Rohlík“ bez lokálního i serverového ID.

**Požadovaný assert contract:** `ryze(0, 'Rýže')` je `false`; přímé volání vrátí `false`; starý filtr `_staryFiltr(0, 'Banán', 0, 'Rohlík')` je `true`.

**Meze:** Poslední aserce jen popisuje přepsané staré pravidlo. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-9edce29c87ce2261"></a>
#### 7. Bez lokálního jídla se nebere nic

**ID:** `SYMBOL-9edce29c87ce2261` · **Volání:** ř. 101 · **Callback:** `101–115` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `bez lokálního jídla (null / 0) ⇒ nic_2026_10_07`

**Příprava:** Smyčka přes 3 hodnoty lokálního ID (`null`, 0, −3) pro záznam 7 „Rýže“ a jídlo se serverovým ID 7.

**Požadovaný assert contract:** Pro každou hodnotu vrátí [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) `false`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-4e00301462501d7c"></a>
#### 8. Dva různé „Guláše“: jiné jídlo stejného jména není výskyt

**ID:** `SYMBOL-4e00301462501d7c` · **Volání:** ř. 117 · **Callback:** `118–135` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `dva „Guláše": jiné jídlo stejného jména ⛔ není výskyt_2026_10_07`

**Příprava:** Lokální helper `gulas` pro náš guláš s lokálním ID 5 a serverovým ID 50.

**Požadovaný assert contract:** `gulas` je `true` pro 5, −50 a 50 a `false` pro 6, −60 a 60; starý filtr `_staryFiltr(6, 'Guláš', 5, 'Guláš')` je `true`.

**Meze:** Poslední aserce jen popisuje přepsané staré pravidlo. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-e0163b73436dcded"></a>
#### 9. Jídlo bez serverového ID: jen lokální ID a název

**ID:** `SYMBOL-e0163b73436dcded` · **Volání:** ř. 137 · **Callback:** `137–148` · **Skupina:** [`main.@group:1`](#symbol-7e9a55951606bba5) · **Původní název:** `jídlo bez serverového id: jen lokální PK + název_2026_10_07`

**Příprava:** Lokální helper `bezServeru` pro „Knedlík“ s lokálním ID 9 a bez serverového ID.

**Požadovaný assert contract:** `bezServeru(9, 'Knedlík')` je `true`; pro −9 a 0 je `false`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-0d7adc1e1d36e788"></a>
#### 10. Karta rýže neukáže pizzu

**ID:** `SYMBOL-0d7adc1e1d36e788` · **Volání:** ř. 274 · **Callback:** `275–291` · **Skupina:** [`main.@group:2`](#symbol-9de547470f05b6aa) · **Původní název:** `rýže (server 7, lokálně 3) ⛔ neukáže pizzu (lokálně 7)_2026_10_07`

**Příprava:** `pumpCard` s `mealId` 7, `localMealId` 3 a názvem „Rýže“ nad čtyřmi záznamy z `setUp` (pizza 7 s porcí 99 ks, rýže 3 s porcí 11 ks, starý řádek rýže 7 s porcí 12 ks, banán 0 s porcí 55 ks).

**Požadovaný assert contract:** Text „99.0 ks“ ani „55.0 ks“ není vidět; „11.0 ks“ a „12.0 ks“ jsou vidět každý jednou; text „(2×)“ je vidět jednou.

**Meze:** Odpověď kalkulačky je atrapa bez dávky; aserce se týkají jen historie na kartě. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

<a id="symbol-5c3eb15d75664aba"></a>
#### 11. ID 0 bez lokálního jídla: místo cizích jídel věta proč

**ID:** `SYMBOL-5c3eb15d75664aba` · **Volání:** ř. 293 · **Callback:** `295–311` · **Skupina:** [`main.@group:2`](#symbol-9de547470f05b6aa) · **Původní název:** `id 0 / bez lokálního jídla: ⛔ cizí jídla, místo nich věta proč_2026_10_07`

**Příprava:** `pumpCard` s `mealId` 0 a názvem „Rohlík“ bez `localMealId`.

**Požadovaný assert contract:** „55.0 ks“ ani „99.0 ks“ není vidět; widget s klíčem `historie_jidla_nedostupna` je jednou; český text `historieJidlaNedostupna` z `lookupAppLocalizations` je vidět jednou; věta „Zatím žádné výskyty tohoto jídla.“ není vidět.

**Meze:** Karta je bez delegátů lokalizace; komentář (ř. 301–302) uvádí, že pak mluví česky. Vazba: bez CALC karty (výběr záznamů do historie jídla na kartě; podle hlavičky modulu s výpočtem dávky nesouvisí).

### Vlastní pomocné definice a lifecycle

<a id="symbol-0d727ddffe50c02c"></a>
#### `_MockBolusApi`

**ID:** `SYMBOL-0d727ddffe50c02c` · **Umístění:** `36` · **Role:** třída na oko

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu přímo nepoužívá; používají ho registrace [`main.@group:2`](#symbol-9de547470f05b6aa), [`main.@group:2.@setUp:1`](#symbol-a07fd0bbf123df9d).

<a id="symbol-f9892d9ad56195d1"></a>
#### `_staryFiltr`

**ID:** `SYMBOL-f9892d9ad56195d1` · **Umístění:** `38–42` · **Role:** pomocná definice

Přepis starého pravidla (dokumentační komentář ř. 38–39): záznam patří k jídlu, když se ID záznamu rovná ID karty, nebo když se oříznuté názvy shodují bez ohledu na velikost písmen. Podle výskytu jména ve zdroji ho používají 3 z 11 případů modulu (č. 1, 6, 8).

<a id="symbol-0cbb2a2ae180b5a1"></a>
#### `main`

**ID:** `SYMBOL-0cbb2a2ae180b5a1` · **Umístění:** `44–313` · **Role:** registrační kořen

Lokální `void main()`. Na nejvyšší úrovni registruje 2 skupiny. Volajícím je testovací framework.

<a id="symbol-7e9a55951606bba5"></a>
#### `main.@group:1`

**ID:** `SYMBOL-7e9a55951606bba5` · **Volání:** ř. 45 · **Umístění:** `45–149` · **Role:** registrační kořen

Skupina `U2-3 pravidlo jeVyskytemJidla` obsahuje 9 případů (č. 1–9). Deklaruje lokální helper `ryze`.

<a id="symbol-bfbf4b1104196ad3"></a>
#### `main.@group:1.ryze`

**ID:** `SYMBOL-bfbf4b1104196ad3` · **Umístění:** `47–53` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-7e9a55951606bba5)

Lokální helper skupiny: [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) pro rýži (lokální ID 3, serverové ID 7, název „Rýže“) s ID a názvem záznamu z argumentů. Podle výskytu jména ve zdroji ho používá 6 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6).

<a id="symbol-74a3efe38494356d"></a>
#### `main.@group:1.@test:8.gulas`

**ID:** `SYMBOL-74a3efe38494356d` · **Umístění:** `120–126` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1.@test:8`](#symbol-4e00301462501d7c)

Lokální funkce případu: [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) pro „Guláš“ s lokálním ID 5 a serverovým ID 50 a ID záznamu z argumentu. Volá ji jen vlastní případ č. 8 na ř. 127, 128, 129, 130, 131, 132.

<a id="symbol-822bfb41b3f8f153"></a>
#### `main.@group:1.@test:9.bezServeru`

**ID:** `SYMBOL-822bfb41b3f8f153` · **Umístění:** `138–144` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1.@test:9`](#symbol-e0163b73436dcded)

Lokální funkce případu: [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889) pro „Knedlík“ s lokálním ID 9 bez serverového ID. Volá ji jen vlastní případ č. 9 na ř. 145, 146, 147.

<a id="symbol-9de547470f05b6aa"></a>
#### `main.@group:2`

**ID:** `SYMBOL-9de547470f05b6aa` · **Volání:** ř. 151 · **Umístění:** `151–312` · **Role:** registrační kořen

Skupina `U2-3 karta návrhu dávky — inline historie` obsahuje 2 případy (č. 10–11). Inicializuje binding a deklaruje `late` databázi a atrapu API.

<a id="symbol-a07fd0bbf123df9d"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-a07fd0bbf123df9d` · **Volání:** ř. 157 · **Umístění:** `157–227` · **Role:** registrační kořen

Lifecycle skupiny 2: databáze Drift v paměti, nová atrapa API, reset a registrace databáze v `GetIt`, glykémie 8,4 mmol/l před 2 min a čtyři záznamy jídel přes lokální `zaznam` (pizza 7 s 99 ks, rýže 3 s 11 ks, rýže 7 s 12 ks, banán 0 s 55 ks); předpis `suggest` vrací odpověď bez dávky.

<a id="symbol-4084b77d309c7b32"></a>
#### `main.@group:2.@setUp:1.zaznam`

**ID:** `SYMBOL-4084b77d309c7b32` · **Umístění:** `178–193` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2.@setUp:1`](#symbol-a07fd0bbf123df9d)

Lokální asynchronní funkce `setUp`: zvýší počítadlo `i` a vloží záznam jídla s ID, názvem a porcí v `ks`, časem `now` minus `i` hodin. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu přímo nepoužívá; používá ho registrace [`main.@group:2.@setUp:1`](#symbol-a07fd0bbf123df9d).

<a id="symbol-609be2b2fcf35dbc"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-609be2b2fcf35dbc` · **Volání:** ř. 229 · **Umístění:** `229–232` · **Role:** registrační kořen

Lifecycle skupiny 2: reset `GetIt` a zavření databáze.

<a id="symbol-f16f1b841d40e084"></a>
#### `main.@group:2.pumpCard`

**ID:** `SYMBOL-f16f1b841d40e084` · **Umístění:** `234–272` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-9de547470f05b6aa)

Lokální asynchronní helper skupiny: vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b), v `runAsync` načte návrh (porce 1, 60 g), vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) s `mealId`, `localMealId` a názvem, počká 50 ms v `runAsync` a dvakrát `pump`. Vrátí cubit. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 10, 11).

## Modul 3: `insulin_statistics_tir_popisek_test.dart`

**Zdroj:** `mobile/test/presentation/insulin_statistics_tir_popisek_test.dart`

Mobilní modul (18. 9. 2026) hlídá popisek „TIR trend po dnech“ na stránce [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6): se staženými statistikami má ukázat meze cíle pacienta z polí `tir_low` a `tir_high`, bez nich nesmí dosadit 3,9–10,0 mmol/L. Server nahrazuje interceptor `Dio` v `_statsApi`; databáze je Drift v paměti s `closeStreamsSynchronously`. Popisek se čte z widgetu [`InfoButton`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c3009c42ae5882c9) (`description`). Hlavička uvádí, že test kontroluje jen zobrazený text, ne výpočet dávky ani alarmy. Vazba na TIR: [CALC-BANDS](../../medicina/statistiky.md).

### Dohledatelné test cases

<a id="symbol-601d454eb93aec6c"></a>
#### 1. Se staženými statistikami popisek ukazuje meze pacienta

**ID:** `SYMBOL-601d454eb93aec6c` · **Volání:** ř. 210 · **Callback:** `211–221` · **Původní název:** `⭐ se staženými statistikami popisek ukazuje MEZE PACIENTA`

**Příprava:** `pripravDi` se statistikami `_cgmStatsJson(tirLow: 4.0, tirHigh: 9.0)` (meze v mmol/l), `_pumpStranku` a `_popisekTirTrendu`.

**Požadovaný assert contract:** Popisek obsahuje „4,0–9,0 mmol/L“ a neobsahuje „3,9“ ani „10,0“.

**Meze:** Kontroluje jen text popisku, ne graf ani výpočet TIR. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-56b39f8edd8da608"></a>
#### 2. Bez načtených statistik popisek nedosadí 3,9–10,0

**ID:** `SYMBOL-56b39f8edd8da608` · **Volání:** ř. 223 · **Callback:** `225–241` · **Původní název:** `⛔ bez načtených statistik popisek NEDOSAZUJE 3,9–10,0 — ⭐ přizná, že rozmezí neznáme`

**Příprava:** `pripravDi()` bez statistik: interceptor odmítne `/statistics/cgm-stats`, ale `/statistics/daily-tir` vrátí dva dny, takže se graf i popisek vykreslí.

**Požadovaný assert contract:** Popisek neobsahuje „3,9“, „10,0“ ani „mmol/L“ a obsahuje „nenačetlo“.

**Meze:** Celé znění popisku se nekontroluje. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-16f33500e1cc97b4"></a>
#### 3. Přísnější cíl 3,5–7,8 se propíše do popisku

**ID:** `SYMBOL-16f33500e1cc97b4` · **Volání:** ř. 243 · **Callback:** `244–252` · **Původní název:** `⭐ přísnější cíl (3,5–7,8) se propíše až do popisku`

**Příprava:** `pripravDi` s `_cgmStatsJson(tirLow: 3.5, tirHigh: 7.8)` (mmol/l).

**Požadovaný assert contract:** Popisek obsahuje „3,5–7,8 mmol/L“.

**Meze:** Komentář uvádí, že jde o pojistku proti shodě s jinou konstantou. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-c56c3b2288e1479d"></a>
#### 4. Starší server bez mezí: klinických 3,9–10,0

**ID:** `SYMBOL-c56c3b2288e1479d` · **Volání:** ř. 254 · **Callback:** `255–263` · **Původní název:** `⚠️ starší server bez tir_low/tir_high → klinických 3,9–10,0`

**Příprava:** `pripravDi` s `_cgmStatsJson()` bez polí `tir_low` a `tir_high`.

**Požadovaný assert contract:** Popisek obsahuje „3,9–10,0 mmol/L“.

**Meze:** Komentář uvádí, že náhradní rozmezí je oprávněné jen při načtených statistikách bez mezí. Vazba: [CALC-STATISTICS-SECTION-STATE](../../technika/inzulinove-statistiky-ui.md), [CALC-BANDS](../../medicina/statistiky.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-7b8dbca9a9fc1053"></a>
#### `MockApiClient`

**ID:** `SYMBOL-7b8dbca9a9fc1053` · **Umístění:** `43` · **Role:** pomocná třída

Atrapa `ApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu přímo nepoužívá; používá ho helper [`_statsApi`](#symbol-fbb0405bdab79f3b).

<a id="symbol-fbb0405bdab79f3b"></a>
#### `_statsApi`

**ID:** `SYMBOL-fbb0405bdab79f3b` · **Umístění:** `45–117` · **Role:** pomocná definice

Vrátí atrapu `ApiClient`, jejíž `dio` má interceptor odpovídající přímo bez spojení. `cgm-stats`: bez `cgmStats` odmítnutí, jinak 200 s mapou. `daily-tir`: 200 se dvěma dny (TIR 71,0 % a 66,5 %). `meal-dose-stats`: odmítnutí. Ostatní cesty 200 s prázdným seznamem. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu přímo nepoužívá; používá ho helper [`main.pripravDi`](#symbol-c852ad7ccde7defa).

<a id="symbol-d6f7301b51c122a1"></a>
#### `_cgmStatsJson`

**ID:** `SYMBOL-d6f7301b51c122a1` · **Umístění:** `119–135` · **Role:** pomocná definice

Mapa CGM statistik za 7 dní (např. průměr 7,2 mmol/l, TIR 72,0 %); pole `tir_low` a `tir_high` přidá jen při zadání. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 1, 3, 4).

<a id="symbol-5fde0d68b555cfe5"></a>
#### `_testDb`

**ID:** `SYMBOL-5fde0d68b555cfe5` · **Umístění:** `137–145` · **Role:** pomocná definice

Databáze Drift v paměti s `closeStreamsSynchronously: true` (komentář ř. 137–139: bez toho nulový časovač po posledním posluchači). Podle výskytu jména ve zdroji ho žádný z 4 případů modulu přímo nepoužívá; používá ho helper [`main.pripravDi`](#symbol-c852ad7ccde7defa).

<a id="symbol-a9c29292d6056eea"></a>
#### `_wrap`

**ID:** `SYMBOL-a9c29292d6056eea` · **Umístění:** `147–152` · **Role:** pomocná definice

`MaterialApp` v češtině s delegáty lokalizace kolem `home`. Podle výskytu jména ve zdroji ho žádný z 4 případů modulu přímo nepoužívá; používá ho helper [`_pumpStranku`](#symbol-717d941f1103d5be).

<a id="symbol-717d941f1103d5be"></a>
#### `_pumpStranku`

**ID:** `SYMBOL-717d941f1103d5be` · **Umístění:** `154–172` · **Role:** pomocná definice

Zvětší testovací plátno na 1200 × 6000 px s poměrem 1,0 (vrácení v `addTearDown`), vykreslí [`InsulinStatisticsPage`](../mobile/inzulinove-statistiky-ui.md#symbol-4ae0552895dc3fc6) a šestkrát `pump` po 50 ms. Komentář vysvětluje, že `ListView` staví jen viditelné potomky. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-ebf048787f3973fb"></a>
#### `_popisekTirTrendu`

**ID:** `SYMBOL-ebf048787f3973fb` · **Umístění:** `174–184` · **Role:** pomocná definice

Najde [`InfoButton`](../mobile/napoveda-a-statisticke-dlazdice.md#symbol-c3009c42ae5882c9) s titulkem „TIR trend po dnech“, sám požaduje právě jeden takový widget (`expect`) a vrátí jeho `description`. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-1cb77b5c5d02d037"></a>
#### `main`

**ID:** `SYMBOL-1cb77b5c5d02d037` · **Umístění:** `186–264` · **Role:** registrační kořen

Lokální `void main()`: binding (u automatizovaného bindingu časový limit 30 s), vypnuté varování Drift o více databázích, `late` databáze, lokální `pripravDi` a `tearDown`. Na nejvyšší úrovni registruje 4 případy. Volajícím je testovací framework.

<a id="symbol-c852ad7ccde7defa"></a>
#### `main.pripravDi`

**ID:** `SYMBOL-c852ad7ccde7defa` · **Umístění:** `195–203` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1cb77b5c5d02d037)

Lokální asynchronní helper: prázdné prefs, nová `_testDb`, reset `GetIt` a registrace databáze, DAO dávek a glykémie a atrapy `_statsApi(cgmStats:)`. Podle výskytu jména ve zdroji ho používají všechny 4 případy modulu.

<a id="symbol-58d84913d3b7597e"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-58d84913d3b7597e` · **Volání:** ř. 205 · **Umístění:** `205–208` · **Role:** registrační kořen

Lifecycle modulu: reset `GetIt` a zavření databáze.

## Modul 4: `kalkulacka_korekce_b10_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/kalkulacka_korekce_b10_2026_10_02_test.dart`

Mobilní modul B10 (medicínský audit 2026-10) hlídá kalkulačku korekce bez jídla: odpověď [`KorekceOdpoved`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-1c54cc4a0e7a1106), text rozpadu [`korekceRozpadText`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-e457366e487eda8d), načtení [`BolusCalculatorCubit.loadKorekce`](../mobile/kalkulacka-rizeni.md#symbol-95be5204a080d24d), obsah stránky [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215) a tlačítko [`KorekceTlacitko`](../mobile/korekce.md#symbol-2c20d619f146f3b1). Modelová situace hlavičky (ř. 11–12): cíl 5,8 mmol/l, ISF 1,0 mmol/l na 1 U, IOB 1,5 U, CGM 8,0 mmol/l ⇒ 0,7 U ⇒ na pero „méně než 1 U“. Odpověď serveru je pevná atrapa `_json` ([CALC-KOREKCE-SLOZKA](../../medicina/davka.md)); test ji nepočítá. Glykémii vkládá `_vlozGlykemii` do databáze Drift v paměti se zdrojem `dexcom_share`.

### Dohledatelné test cases

<a id="symbol-937ffc3b43467abf"></a>
#### 1. Modelová situace 0,7 U: stav, rozpad a na pero

**ID:** `SYMBOL-937ffc3b43467abf` · **Volání:** ř. 141 · **Callback:** `141–153` · **Skupina:** [`main.@group:1`](#symbol-d29ed4156345e985) · **Původní název:** `modelová situace 0,7 U — stav, rozpad, na pero_2026_10_02`

**Příprava:** `KorekceOdpoved.fromJson(_json())` s výchozí atrapou: dávka 0,7 U, korekce 2,2 U, odečet IOB −1,5 U, výpočet 0,7 U, návrh na pero ve stavu `mene_nez_krok`.

**Požadovaný assert contract:** Stav je `KorekceStav.davka` ([`KorekceStav`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4a826bf1bb2fdc9)), `maCislo` je `true`; `suggestedDose` a `vypocet` jsou 0,7 U; `korekceBezG9` a `breakdown.correction` jsou 2,2 U; `iobAdjustment` je −1,5 U; `hasSuggestion` je `true`; návrh na pero má stav `mene_nez_krok` a `davkaU` je `null`.

**Meze:** Kontroluje převod JSON, ne výpočet korekce. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-ae41de25a8ef3bb4"></a>
#### 2. Neznámý stav znamená bez čísla

**ID:** `SYMBOL-ae41de25a8ef3bb4` · **Volání:** ř. 155 · **Callback:** `155–160` · **Skupina:** [`main.@group:1`](#symbol-d29ed4156345e985) · **Původní název:** `neznámý stav = bez čísla (DK11)_2026_10_02`

**Příprava:** Atrapa `_json()` bez klíče `stav`.

**Požadovaný assert contract:** Stav je `KorekceStav.nevimIsf` a `maCislo` je `false`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-331c6476f47f0697"></a>
#### 3. Rozpad: korekce − aktivní ± trend = celkem

**ID:** `SYMBOL-331c6476f47f0697` · **Volání:** ř. 162 · **Callback:** `162–194` · **Skupina:** [`main.@group:1`](#symbol-d29ed4156345e985) · **Původní název:** `rozpad korekce − aktivní ± trend = celkem_2026_10_02`

**Příprava:** Tři volání [`korekceRozpadText`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-e457366e487eda8d) se slovy „korekce“, „aktivní“, „trend“ (hodnoty v U).

**Požadovaný assert contract:** Výsledky jsou `korekce 2.2 − aktivní 1.5 = 0.7 U`, `korekce 4.4 − aktivní 0.0 − trend 0.5 = 3.9 U` a `korekce 3.2 − aktivní 0.0 + trend 0.5 = 3.7 U`.

**Meze:** Text rozpadu se zde porovnává s desetinnou tečkou; formát na stránce kontroluje případ 9 tohoto modulu. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-62d8c0652f092402"></a>
#### 4. Čerstvá CGM: návrh s korekcí a trend z jednoho bodu

**ID:** `SYMBOL-62d8c0652f092402` · **Volání:** ř. 237 · **Callback:** `238–272` · **Skupina:** [`main.@group:2`](#symbol-69bcae34e902661e) · **Původní název:** `čerstvá CGM ⇒ návrh s korekcí, trend z _computeTrend_2026_10_02`

**Příprava:** Glykémie 8,0 mmol/l před 2 min; `novyCubit` a [`BolusCalculatorCubit.loadKorekce`](../mobile/kalkulacka-rizeni.md#symbol-95be5204a080d24d).

**Požadovaný assert contract:** Stav je [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396) s korekcí ve stavu `davka`; `editedDose` je 0,7 U (přesná dávka ze serveru, ne na pero); `currentCgm` je 8,0 mmol/l; volání [`BolusCalculatorApiClient.korekce`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9b06a5e48781ee18) proběhlo právě jednou a zachycené argumenty jsou 8,0, `stable`, 0,0 a `true`.

**Meze:** Komentář uvádí, že z jednoho bodu vychází trend `stable` a rychlost 0,0. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-c3cdf441dd52f6c7"></a>
#### 5. Stará CGM: „nevím“ a server se nevolá

**ID:** `SYMBOL-c3cdf441dd52f6c7` · **Volání:** ř. 274 · **Callback:** `274–286` · **Skupina:** [`main.@group:2`](#symbol-69bcae34e902661e) · **Původní název:** `stará CGM ⇒ „nevím", server se nevolá_2026_10_02`

**Příprava:** Glykémie 9,0 mmol/l před 30 min; `loadKorekce`.

**Požadovaný assert contract:** Stav je [`BolusCalcStaleCgm`](../mobile/kalkulacka-rizeni.md#symbol-53f4bd9c0096e640); `korekceVolani` se nezavolá (`verifyNever`).

**Meze:** Hranice stáří se nekontroluje, jen 30 min. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-3c40a1005feb4016"></a>
#### 6. Server hlásí nejistý aktivní inzulin: bez čísla

**ID:** `SYMBOL-3c40a1005feb4016` · **Volání:** ř. 288 · **Callback:** `288–305` · **Skupina:** [`main.@group:2`](#symbol-69bcae34e902661e) · **Původní název:** `server: nejistý aktivní inzulin ⇒ bez čísla_2026_10_02`

**Příprava:** Glykémie 10,0 mmol/l před 2 min; atrapa se stavem `nevim_iob`, bez dávky, `confidence` `insufficient` a `iobUncertain`.

**Požadovaný assert contract:** Stav je [`BolusCalcIobUnsynced`](../mobile/kalkulacka-rizeni.md#symbol-ead281b35f6dc916).

**Meze:** Text upozornění se nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-f164777e38d07137"></a>
#### 7. Server hlásí hypo: ošetřit hypo, žádný inzulin

**ID:** `SYMBOL-f164777e38d07137` · **Volání:** ř. 307 · **Callback:** `307–321` · **Skupina:** [`main.@group:2`](#symbol-69bcae34e902661e) · **Původní název:** `server: hypo ⇒ ošetři hypo, žádný inzulin_2026_10_02`

**Příprava:** Glykémie 3,6 mmol/l před 2 min; atrapa se stavem `hypo`, dávkou 0,0 U a `eatCarbs` (doporučení 15 g).

**Požadovaný assert contract:** Stav je [`BolusCalcEatCarbs`](../mobile/kalkulacka-rizeni.md#symbol-e468341eea6ccac7) a `recommendedCarbsG` je 15 g.

**Meze:** Množství sacharidů je hodnota atrapy, nehodnotí se. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-c812cecc3f20b7fc"></a>
#### 8. Chybí ISF: důvod ze serveru

**ID:** `SYMBOL-c812cecc3f20b7fc` · **Volání:** ř. 323 · **Callback:** `323–342` · **Skupina:** [`main.@group:2`](#symbol-69bcae34e902661e) · **Původní název:** `server: chybí ISF ⇒ důvod ze serveru_2026_10_02`

**Příprava:** Glykémie 10,0 mmol/l; atrapa se stavem `nevim_isf`, bez dávky a se zprávou začínající ikonou otazníku a slovem „Nevím“.

**Požadovaný assert contract:** Stav je [`BolusCalcNoData`](../mobile/kalkulacka-rizeni.md#symbol-ddcae33b643ce93c) a jeho zpráva začíná ikonou otazníku a slovem „Nevím“.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-12f4cf1456b16aeb"></a>
#### 9. Stránka v modelové situaci: 0,7 U, méně než 1 U, rozpad a upozornění

**ID:** `SYMBOL-12f4cf1456b16aeb` · **Volání:** ř. 407 · **Callback:** `408–433` · **Skupina:** [`main.@group:3`](#symbol-c97268a4170efd31) · **Původní název:** `modelová situace: 0.7 U, méně než 1 U, rozpad, B9_2026_10_02`

**Příprava:** Atrapa s dvěma upozorněními (`N1` s jídlem před 2 h, `N3` s IOB 1,5 U); `pumpObsah` vykreslí [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215) v češtině.

**Požadovaný assert contract:** Text `0,7 U` je jednou; „Méně než 1 U“ je vidět; text `korekce 2,2 − aktivní 1,5 = 0,7 U` je jednou; „korekční cíl 5,8“ je vidět; box s klíčem `upozorneni_korekce_box` je jednou; tlačítko „Dám si 0,7 U“ je jednou.

**Meze:** Název testu uvádí „0.7 U“ s tečkou, kód požaduje `0,7 U` s čárkou (komentář „Z5: čárka“); platí kód (FIND-D3-1452). Obsah upozornění se nekontroluje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-ae9ba5a74cb74de9"></a>
#### 10. 0 U pod cílem: důvod a bez tlačítka „Dám si“

**ID:** `SYMBOL-ae9ba5a74cb74de9` · **Volání:** ř. 435 · **Callback:** `436–460` · **Skupina:** [`main.@group:3`](#symbol-c97268a4170efd31) · **Původní název:** `0 U pod cílem: důvod, bez tlačítka „Dám si"_2026_10_02`

**Příprava:** Atrapa se stavem `nula`, dávkou 0,0 U, korekcí −0,1 U, trendem 0,5 U, výpočtem 0,4 U, `noMore`, důvodem „0 U — další inzulin není potřeba.“ a vysvětlením o glykémii 5,7 mmol/l pod cílem 5,8 mmol/l.

**Požadovaný assert contract:** Widget `korekce_davka` je jednou; texty `0 U` a „0 U — další inzulin není potřeba.“ jsou jednou; `korekce_vysvetleni` je jednou; `korekce_prijmout` není; `korekce_hypo` není (B14: bez výzvy k sacharidům).

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-d91905b4a3fb011c"></a>
#### 11. Tlačítko „Korekce“

**ID:** `SYMBOL-d91905b4a3fb011c` · **Volání:** ř. 462 · **Callback:** `463–474` · **Skupina:** [`main.@group:3`](#symbol-c97268a4170efd31) · **Původní název:** `tlačítko „Korekce" na hlavní obrazovce_2026_10_02`

**Příprava:** Samostatně vykreslený [`KorekceTlacitko`](../mobile/korekce.md#symbol-2c20d619f146f3b1) v `Scaffold` v češtině.

**Požadovaný assert contract:** Widget `korekce_tlacitko` je jednou a text „Korekce“ je jednou.

**Meze:** Název uvádí hlavní obrazovku, test ale vykreslí tlačítko samostatně; umístění na hlavní obrazovce nekontroluje. Vazba: bez CALC karty (vzhled nebo navigace stránky, ne výpočet).

### Vlastní pomocné definice a lifecycle

<a id="symbol-9e35aa09cae59c24"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-9e35aa09cae59c24` · **Umístění:** `33` · **Role:** pomocná třída

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 11 případů modulu přímo nepoužívá; používají ho registrace [`main.@group:2`](#symbol-69bcae34e902661e), [`main.@group:2.@setUp:1`](#symbol-e96c99a26caa6f79), [`main.@group:3`](#symbol-c97268a4170efd31), [`main.@group:3.@setUp:1`](#symbol-edc96be6b23984a6).

<a id="symbol-12a591d73ed863e2"></a>
#### `_json`

**ID:** `SYMBOL-12a591d73ed863e2` · **Umístění:** `35–114` · **Role:** pomocná definice

Odpověď `/korekce` v tvaru backendu s volitelnými poli: stav, dávka (výchozí 0,7 U), korekce 2,2 U, odečet IOB −1,5 U, trend 0,0 U, výpočet 0,7 U, cíl 5,8 mmol/l, ISF 1,0 mmol/l na 1 U, IOB 1,5 U, `confidence`, upozornění, příznak sacharidů (15 g) a návrh na pero (krok 1 U, stav `mene_nez_krok`). Čas platnosti 5 min od `now`. Podle výskytu jména ve zdroji ho používá 7 z 11 případů modulu (č. 1, 2, 6, 7, 8, 9, 10); dále registrace [`main.@group:2.@setUp:1`](#symbol-e96c99a26caa6f79).

<a id="symbol-935aa16af80b2acc"></a>
#### `_vlozGlykemii`

**ID:** `SYMBOL-935aa16af80b2acc` · **Umístění:** `116–135` · **Role:** pomocná definice

Vloží glykémii (mmol/l) se zdrojem `dexcom_share`, bez kalibrace, s časem `now` minus `pred`. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 4, 5, 6, 7, 8); dále registrace [`main.@group:3.@setUp:1`](#symbol-edc96be6b23984a6).

<a id="symbol-552d679e0bdce5d6"></a>
#### `main`

**ID:** `SYMBOL-552d679e0bdce5d6` · **Umístění:** `137–476` · **Role:** registrační kořen

Lokální `void main()`: inicializace bindingu. Na nejvyšší úrovni registruje 3 skupiny. Volajícím je testovací framework.

<a id="symbol-d29ed4156345e985"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d29ed4156345e985` · **Volání:** ř. 140 · **Umístění:** `140–195` · **Role:** registrační kořen

Skupina `KorekceOdpoved + rozpad (B10)` obsahuje 3 případy (č. 1–3).

<a id="symbol-69bcae34e902661e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-69bcae34e902661e` · **Volání:** ř. 197 · **Umístění:** `197–343` · **Role:** registrační kořen

Skupina `BolusCalculatorCubit.loadKorekce (B10)` obsahuje 5 případů (č. 4–8). Deklaruje `late` databázi, atrapu a odpověď a lokální `korekceVolani` a `novyCubit`.

<a id="symbol-ea23983d59b3fa50"></a>
#### `main.@group:2.korekceVolani`

**ID:** `SYMBOL-ea23983d59b3fa50` · **Umístění:** `202–213` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-69bcae34e902661e)

Lokální funkce skupiny: volání [`BolusCalculatorApiClient.korekce`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9b06a5e48781ee18) s `any` pro všechny pojmenované argumenty; slouží jako předpis pro `when` a `verifyNever`. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 5); dále registrace [`main.@group:2.@setUp:1`](#symbol-e96c99a26caa6f79).

<a id="symbol-e96c99a26caa6f79"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-e96c99a26caa6f79` · **Volání:** ř. 215 · **Umístění:** `215–224` · **Role:** registrační kořen

Lifecycle skupiny 2: prázdné prefs, databáze v paměti, nová atrapa, odpověď `_json()`, předpis `when(korekceVolani)` s odpovědí z aktuální mapy `odpoved`, reset a registrace databáze v `GetIt`.

<a id="symbol-de22ffe905eb3c1e"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-de22ffe905eb3c1e` · **Volání:** ř. 226 · **Umístění:** `226–229` · **Role:** registrační kořen

Lifecycle skupiny 2: reset `GetIt` a zavření databáze.

<a id="symbol-0aab9d8b64f62ad8"></a>
#### `main.@group:2.novyCubit`

**ID:** `SYMBOL-0aab9d8b64f62ad8` · **Umístění:** `231–235` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-69bcae34e902661e)

Lokální funkce skupiny: nový [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s atrapou a DAO glykémie a dávek. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 4, 5, 6, 7, 8).

<a id="symbol-c97268a4170efd31"></a>
#### `main.@group:3`

**ID:** `SYMBOL-c97268a4170efd31` · **Volání:** ř. 345 · **Umístění:** `345–475` · **Role:** registrační kořen

Skupina `Stránka kalkulačky korekce (B10)` obsahuje 3 případy (č. 9–11). Deklaruje `late` databázi, atrapu a odpověď a lokální `pumpObsah`.

<a id="symbol-edc96be6b23984a6"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-edc96be6b23984a6` · **Volání:** ř. 350 · **Umístění:** `350–376` · **Role:** registrační kořen

Lifecycle skupiny 3: prázdné prefs, databáze, atrapa s předpisem `korekce` vracejícím aktuální `odpoved`, registrace databáze a glykémie 8,0 mmol/l před 2 min.

<a id="symbol-08ef0756c395e2c3"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-08ef0756c395e2c3` · **Volání:** ř. 378 · **Umístění:** `378–381` · **Role:** registrační kořen

Lifecycle skupiny 3: reset `GetIt` a zavření databáze.

<a id="symbol-af1075f398cda01d"></a>
#### `main.@group:3.pumpObsah`

**ID:** `SYMBOL-af1075f398cda01d` · **Umístění:** `383–405` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-c97268a4170efd31)

Lokální asynchronní helper skupiny: cubit, `loadKorekce` v `runAsync`, vykreslení [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215) v češtině a jeden `pump`. Vrátí cubit. Podle výskytu jména ve zdroji ho používají 2 z 11 případů modulu (č. 9, 10).

## Modul 5: `kalkulacka_vstupy_2026_09_25_test.dart`

**Zdroj:** `mobile/test/presentation/kalkulacka_vstupy_2026_09_25_test.dart`

Mobilní modul V2a-M3 (audit 2026-09-25) hlídá, které číslo vstoupí do výpočtu dávky: glukometr proti CGM (M25 / Q8 C), sdílený parser čísel s čárkou i tečkou (FOOD01), přesné malé porce (MU02) a zavření karty během potvrzování (M27). Hlavička (ř. 12): vzorec dávky se nemění. Testuje [`parseLocalizedPositive`](../mobile/cisla-vyzivovy-formular.md#symbol-1e92dd77b7fb0804), [`chybaLokalizovanehoCisla`](../mobile/cisla-vyzivovy-formular.md#symbol-cdedd9aea6bdc50c), [`vstupyKartyDavky`](../mobile/rychle-pridani.md#symbol-926a7fb1acd27549), [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf), [`BolusGlykemieRozhodnuti.rozhodni`](../mobile/kalkulacka-rizeni.md#symbol-51b255320293a840), [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s kartou [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) a [`QuickAddCubit`](../mobile/rychle-pridani.md#symbol-47ac1a6356231df8) se snímkem [`QuickAddSnimek.zeStavu`](../mobile/rychle-pridani.md#symbol-6044b12b3fdbb4ab). Platný návrh serveru `_navrh` je 4,5 U (komentář: oběd 30 g, ICR 10 g na 1 U, ISF 2 mmol/l na 1 U, cíl 6 mmol/l, CGM 9,0 mmol/l ⇒ 3 + 1,5 = 4,5 U); test ho nepočítá. Skupina 6 používá `createMockSyncService()` z `test/helpers/mock_sync_service.dart`; ten soubor je mimo dávku a nečetl se.

### Dohledatelné test cases

<a id="symbol-fb162f3e248c580e"></a>
#### 1. Parser přijme čárku i tečku

**ID:** `SYMBOL-fb162f3e248c580e` · **Volání:** ř. 87 · **Callback:** `87–93` · **Skupina:** [`main.@group:1`](#symbol-69e99ca8161f596c) · **Původní název:** `čárka i tečka`

**Příprava:** Volání [`parseLocalizedPositive`](../mobile/cisla-vyzivovy-formular.md#symbol-1e92dd77b7fb0804).

**Požadovaný assert contract:** „12,5“ i „12.5“ dají 12,5; „ 0,5 “ a „,5“ dají 0,5; „80“ dá 80.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (parser čísel z textového pole; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-44475c79a9de7089"></a>
#### 2. Prázdné, nulové, záporné a nesmyslné vstupy jsou neplatné

**ID:** `SYMBOL-44475c79a9de7089` · **Volání:** ř. 95 · **Callback:** `95–101` · **Skupina:** [`main.@group:1`](#symbol-69e99ca8161f596c) · **Původní název:** `prázdné / nula / záporné / nesmysl ⇒ neplatné (null)`

**Příprava:** Smyčka přes 8 řetězců (prázdný, mezery, „0“, „0,0“, „-1“, „1,2.3“, „abc“, „12,“).

**Požadovaný assert contract:** Pro každý vrátí [`parseLocalizedPositive`](../mobile/cisla-vyzivovy-formular.md#symbol-1e92dd77b7fb0804) `null` a [`chybaLokalizovanehoCisla`](../mobile/cisla-vyzivovy-formular.md#symbol-cdedd9aea6bdc50c) chybu; `parseLocalizedPositive(null)` je `null`.

**Meze:** Text chyby se nekontroluje. Vazba: bez CALC karty (parser čísel z textového pole; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d2f0428e5a16f7c5"></a>
#### 3. Nepovinné pole: prázdné a 0 g projdou, nesmysl ne

**ID:** `SYMBOL-d2f0428e5a16f7c5` · **Volání:** ř. 103 · **Callback:** `103–117` · **Skupina:** [`main.@group:1`](#symbol-69e99ca8161f596c) · **Původní název:** `nepovinné pole: prázdné a 0 g sacharidů jsou OK, nesmysl ne`

**Příprava:** Volání [`chybaLokalizovanehoCisla`](../mobile/cisla-vyzivovy-formular.md#symbol-cdedd9aea6bdc50c) s `prazdnePovoleno` a `nulaPovolena`.

**Požadovaný assert contract:** Prázdný řetězec s `prazdnePovoleno` a „0“ s oběma příznaky nemají chybu; „1,2.3“ s `prazdnePovoleno` chybu má.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (parser čísel z textového pole; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-31055f97d1526447"></a>
#### 4. Porce „0,5“ pizzy dá 40 g a 4 U

**ID:** `SYMBOL-31055f97d1526447` · **Volání:** ř. 142 · **Callback:** `142–148` · **Skupina:** [`main.@group:2`](#symbol-e41ca6d503328375) · **Původní název:** `⭐ Q2i: porce „0,5" pizzy (80 g/porce), ICR 10 ⇒ 4 U (dnes 8 U)`

**Příprava:** Pizza s 80 g sacharidů na porci; konstanta testu ICR 10 g na 1 U; [`vstupyKartyDavky`](../mobile/rychle-pridani.md#symbol-926a7fb1acd27549) s textem „0,5“.

**Požadovaný assert contract:** Výsledek existuje, porce je 0,5, sacharidy 40 g (tolerance 1e-9) a podíl sacharidů a ICR je 4,0 U (tolerance 1e-9).

**Meze:** Dělení ICR provádí sám test; výpočet dávky aplikace se zde nevolá. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-1de24c7bcba107ee"></a>
#### 5. Prázdné nebo nesmyslné pole porce: žádná karta

**ID:** `SYMBOL-1de24c7bcba107ee` · **Volání:** ř. 150 · **Callback:** `150–154` · **Skupina:** [`main.@group:2`](#symbol-e41ca6d503328375) · **Původní název:** `Q2i: prázdné pole ⇒ neplatné (žádná karta, tlačítko zašedlé)`

**Příprava:** `vstupyKartyDavky` pro pizzu s texty „“, „1,2.3“ a „0“.

**Požadovaný assert contract:** Všechny tři vrátí `null`.

**Meze:** Zašedlé tlačítko z názvu se zde nekontroluje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-14653d439213969f"></a>
#### 6. Porce 0,1 ks × 50 g dá 5 g a 0,5 U

**ID:** `SYMBOL-14653d439213969f` · **Volání:** ř. 156 · **Callback:** `156–161` · **Skupina:** [`main.@group:2`](#symbol-e41ca6d503328375) · **Původní název:** `⭐ Q2j: 0,1 ks × 50 g ⇒ 5 g ⇒ 0,5 U (dnes 1 ks ⇒ 5 U)`

**Příprava:** Rohlík s 50 g sacharidů na kus; `vstupyKartyDavky` s „0,1“.

**Požadovaný assert contract:** Porce je 0,1, sacharidy 5 g a podíl s ICR 10 g na 1 U je 0,5 U (tolerance 1e-9).

**Meze:** Dělení ICR provádí sám test. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-8d97c4e8bd97516f"></a>
#### 7. Jídlo s 0 g sacharidů jde uložit bez nabídky dávky

**ID:** `SYMBOL-8d97c4e8bd97516f` · **Volání:** ř. 163 · **Callback:** `165–191` · **Skupina:** [`main.@group:2`](#symbol-e41ca6d503328375) · **Původní název:** `⭐ V2a-OPRAVY (nález 7): jídlo s 0 g sacharidů jde uložit — bez nabídky dávky (dnes výjimka ⇒ neuloží se ani jídlo)`

**Příprava:** Čaj s 0 g sacharidů; `vstupyKartyDavky` s „1“; český text `quickAddMealNoCarbsSaved`.

**Požadovaný assert contract:** Výsledek existuje, `bezSacharidu` je `true`, porce 1,0 a sacharidy 0 g; český text obsahuje „0 g“; pro pizzu s porcí 1 je `bezSacharidu` `false`.

**Meze:** Samotné uložení jídla se nekontroluje, jen vstupy karty a text. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-377d0611c3457174"></a>
#### 8. Malé porce se použijí přesně

**ID:** `SYMBOL-377d0611c3457174` · **Volání:** ř. 193 · **Callback:** `193–202` · **Skupina:** [`main.@group:2`](#symbol-e41ca6d503328375) · **Původní název:** `Q2j: 0,05 ⇒ 2,5 g; 0,1001 ⇒ 5,005 g`

**Příprava:** Rohlík (50 g na kus); texty „0,05“ a „0.1001“.

**Požadovaný assert contract:** Sacharidy jsou 2,5 g a 5,005 g (tolerance 1e-9).

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-8c510452a416ea7a"></a>
#### 9. Karta potraviny: „12,5“ g dá 7,5 g sacharidů

**ID:** `SYMBOL-8c510452a416ea7a` · **Volání:** ř. 227 · **Callback:** `228–237` · **Skupina:** [`main.@group:3`](#symbol-6cee1ee9a0fc137b) · **Původní název:** `⭐ „12,5" g ⇒ 7,5 g sacharidů (dnes zůstane 100 g ⇒ 60 g)`

**Příprava:** `pumpKartu` s chlebem (60 g sacharidů na 100 g, porce 100 g); do pole `nutrition_card_portion` zadá „12,5“.

**Požadovaný assert contract:** Text „7,5g sach.“ je jednou a „60,0g sach.“ není.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-358890f91421996a"></a>
#### 10. Karta potraviny: prázdné pole zašedí tlačítka a ukáže hlášku

**ID:** `SYMBOL-358890f91421996a` · **Volání:** ř. 239 · **Callback:** `239–258` · **Skupina:** [`main.@group:3`](#symbol-6cee1ee9a0fc137b) · **Původní název:** `⭐ prázdné pole ⇒ zašedlá tlačítka + hláška`

**Příprava:** `pumpKartu`; pole porce vymaže.

**Požadovaný assert contract:** Tlačítka `nutrition_card_record` a `nutrition_card_catalog` mají `onPressed` `null`; widget `nutrition_card_portion_error` je jednou.

**Meze:** Text hlášky se nekontroluje. Vazba: bez CALC karty (vzhled nebo navigace stránky, ne výpočet).

<a id="symbol-33b932ce25a99dbe"></a>
#### 11. Dexcom 20 min a glukometr 2 min: glukometr

**ID:** `SYMBOL-33b932ce25a99dbe` · **Volání:** ř. 282 · **Callback:** `282–284` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `(a) Dexcom 20 min + glukometr 2 min ⇒ glukometr`

**Příprava:** Helper `r` volá [`BolusGlykemieRozhodnuti.rozhodni`](../mobile/kalkulacka-rizeni.md#symbol-51b255320293a840) vůči pevnému `ted` 25. 9. 2026 12:00; CGM 9,0 mmol/l před 20 min, glukometr 7,2 mmol/l před 2 min.

**Požadovaný assert contract:** Verdikt je `glukometr` ([`BolusGlykemieVerdikt`](../mobile/kalkulacka-rizeni.md#symbol-e04e35c053a5ae4f)).

**Meze:** Prahy 15 min, 2,0 mmol/l a 3,9 mmol/l stránka nehodnotí. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-7ab4df7ac42f75ab"></a>
#### 12. Dexcom 9,0 a glukometr 3,0: konflikt

**ID:** `SYMBOL-7ab4df7ac42f75ab` · **Volání:** ř. 286 · **Callback:** `286–288` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `(b) Dexcom 9,0 (5 min) + glukometr 3,0 (1 min) ⇒ konflikt`

**Příprava:** CGM 9,0 mmol/l před 5 min, glukometr 3,0 mmol/l před 1 min.

**Požadovaný assert contract:** Verdikt je `konflikt`.

**Meze:** Nad rámec uvedené aserce nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-7e74da10f77fdcdc"></a>
#### 13. Rozdíl 1,9: bez konfliktu, z CGM

**ID:** `SYMBOL-7e74da10f77fdcdc` · **Volání:** ř. 290 · **Callback:** `290–292` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `(c) rozdíl 1,9 ⇒ bez konfliktu, počítá se z CGM`

**Příprava:** CGM 9,0 mmol/l před 5 min, glukometr 7,1 mmol/l před 1 min.

**Požadovaný assert contract:** Verdikt je `cgm`.

**Meze:** Nad rámec uvedené aserce nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-b22fdcb33c5679ad"></a>
#### 14. Rozdíl přesně 2,0: konflikt

**ID:** `SYMBOL-b22fdcb33c5679ad` · **Volání:** ř. 294 · **Callback:** `294–298` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `hranice: rozdíl přesně 2,0 ⇒ konflikt (i 8,1 vs 6,1 v double)`

**Příprava:** Dvojice 9,0 a 7,0, 8,1 a 6,1 a 6,1 a 8,1 mmol/l (CGM 5 min, glukometr 1 min).

**Požadovaný assert contract:** Všechny tři dají `konflikt`.

**Meze:** Druhá a třetí dvojice hlídají přesnost čísel s plovoucí čárkou. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-fc29e61b3c8fff19"></a>
#### 15. Glukometr pod 3,9: konflikt i při malém rozdílu

**ID:** `SYMBOL-fc29e61b3c8fff19` · **Volání:** ř. 300 · **Callback:** `300–303` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `glukometr < 3,9 ⇒ konflikt i při malém rozdílu; 3,9 už ne`

**Příprava:** CGM 4,5 mmol/l; glukometr 3,8 a 3,9 mmol/l.

**Požadovaný assert contract:** Pro 3,8 je verdikt `konflikt`, pro 3,9 `cgm`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-06290bfbe69f540d"></a>
#### 16. Glukometr starší než 15 min se nepoužije

**ID:** `SYMBOL-06290bfbe69f540d` · **Volání:** ř. 305 · **Callback:** `305–310` · **Skupina:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6) · **Původní název:** `glukometr starší než 15 min se nepoužije`

**Příprava:** Čtyři kombinace stáří a hodnot.

**Požadovaný assert contract:** CGM 9,0 (5 min) a glukometr 3,0 (16 min) dají `cgm`; CGM 9,0 (20 min) a glukometr 7,2 (16 min) dají `zadna`; jen glukometr 7,2 mmol/l před 15 min dá `glukometr`; bez obou hodnot `zadna`.

**Meze:** Hranice 15 min je podle aserce ještě použitelná. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-42ff6278f24731a1"></a>
#### 17. Stará CGM a čerstvý glukometr: výpočet ze 7,2 bez trendu

**ID:** `SYMBOL-42ff6278f24731a1` · **Volání:** ř. 409 · **Callback:** `410–442` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `⭐ Q8 (a): Dexcom 9,0 před 20 min + glukometr 7,2 před 2 min ⇒ výpočet s 7,2, „z glukometru", trend chybí`

**Příprava:** Dexcom 9,0 mmol/l před 20 min a glukometr 7,2 mmol/l před 2 min; `createCubit` a [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) (jídlo 1, porce 1, 30 g).

**Požadovaný assert contract:** Stav je [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396) se `zGlukometru` `true` a `currentCgm` 7,2 mmol/l; server byl volán jednou s `currentCgm` 7,2, `currentTrend` `stable`, `currentTrendRate` 0,0 a `cgmFresh` `true`.

**Meze:** Odpověď serveru je atrapa 4,5 U; dávka se nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-6358a728177b48cc"></a>
#### 18. Karta: „Počítáno z glukometru — trend chybí“

**ID:** `SYMBOL-6358a728177b48cc` · **Volání:** ř. 444 · **Callback:** `445–470` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `⭐ Q8 (a) karta: „Počítáno z glukometru (hh:mm) — trend chybí"`

**Příprava:** Stejná glykémie jako případ 17; načtení v `runAsync` a `pumpCard`.

**Požadovaný assert contract:** Widget `bolus_z_glukometru` je jednou, text „Počítáno z glukometru“ je vidět jednou a „trend chybí“ aspoň jednou.

**Meze:** Čas v závorce z názvu se nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-2860787abfc8f568"></a>
#### 19. Konflikt Dexcom 9,0 a glukometr 3,0: žádný návrh bez volby

**ID:** `SYMBOL-2860787abfc8f568` · **Volání:** ř. 473 · **Callback:** `474–508` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `⭐ Q8 (b): Dexcom 9,0 (5 min) + glukometr 3,0 (1 min), oběd 30 g ⇒ konflikt, žádný návrh (dnes 4,5 U bez varování)`

**Příprava:** Dexcom 9,0 mmol/l před 5 min, glukometr 3,0 mmol/l před 1 min; `loadSuggestion` (30 g), potom [`BolusCalculatorCubit.vybratGlykemii`](../mobile/kalkulacka-rizeni.md#symbol-fefdc583063d54fa) s `BolusGlykemieZdroj.glukometr` ([`BolusGlykemieZdroj`](../mobile/kalkulacka-rizeni.md#symbol-436510aad979258e)).

**Požadovaný assert contract:** Nejdřív stav [`BolusCalcGlukometrKonflikt`](../mobile/kalkulacka-rizeni.md#symbol-d7e3249a2cb6a3ca) s CGM 9,0 a glukometrem 3,0 mmol/l a server nevolán; po volbě server volán jednou s `currentCgm` 3,0 a trendem `stable` a stav `BolusCalcReady` se `zGlukometru` `true`.

**Meze:** Komentář uvádí, že odpověď serveru pak řeší hypo; atrapa ale vrací 4,5 U a test dávku nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-ab583ce148fbffb9"></a>
#### 20. Volba CGM platí jen pro tutéž dvojici

**ID:** `SYMBOL-ab583ce148fbffb9` · **Volání:** ř. 510 · **Callback:** `511–543` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `Q8 (b): volba CGM ⇒ výpočet z 9,0 (volba platí jen pro tu dvojici)`

**Příprava:** Konflikt jako v případu 19; volba CGM; pak nový glukometr 3,1 mmol/l (stáří 0) a nové načtení.

**Požadovaný assert contract:** Po volbě je `currentCgm` v požadavku 9,0 a `zGlukometru` `false`; po novém měření je stav znovu `BolusCalcGlukometrKonflikt`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-d2c6fdace179f1d0"></a>
#### 21. Nový bod CGM volbu nezruší, návrat pod práh ano

**ID:** `SYMBOL-d2c6fdace179f1d0` · **Volání:** ř. 545 · **Callback:** `547–608` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `⭐ V2a-OPRAVY (nález 6): nový CGM bod volbu NEZRUŠÍ; návrat rozdílu pod práh ji zruší ⇒ další konflikt se ptá znovu`

**Příprava:** Dexcom 9,0 (5 min) a glukometr 6,0 mmol/l (1 min); volba CGM; další body Dexcomu 9,2 (4 min), 7,0 (3 min) a 8,5 mmol/l (2 min), po každém nové načtení.

**Požadovaný assert contract:** Po prvním načtení stav `BolusCalcGlukometrKonflikt`; po volbě požadavek 9,0; po 9,2 stav `BolusCalcReady` z CGM s požadavkem 9,2; po 7,0 `BolusCalcReady` s požadavkem 7,0; po 8,5 znovu konflikt a počet volání serveru se nezměnil.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-ba2b9db3a1cfc2a5"></a>
#### 22. Karta při konfliktu ukáže obě hodnoty a dvě volby

**ID:** `SYMBOL-ba2b9db3a1cfc2a5` · **Volání:** ř. 610 · **Callback:** `610–639` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `Q8 (b) karta ukáže OBĚ hodnoty a dvě volby`

**Příprava:** Konflikt 9,0 a 3,0 mmol/l; `pumpCard`.

**Požadovaný assert contract:** Widget `bolus_glukometr_konflikt` je jednou; texty „CGM: 9.0“ a „Glukometr: 3.0“ jsou vidět jednou; tlačítka `bolus_konflikt_glukometr` a `bolus_konflikt_cgm` jsou jednou; „Doporučená dávka“ není vidět.

**Meze:** Karta je bez delegátů lokalizace. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-e2702f3b64eb1db4"></a>
#### 23. Rozdíl 1,9: bez konfliktu, výpočet z CGM 9,0

**ID:** `SYMBOL-e2702f3b64eb1db4` · **Volání:** ř. 642 · **Callback:** `642–664` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `Q8 (c): rozdíl 1,9 ⇒ bez konfliktu, výpočet z CGM 9,0`

**Příprava:** Dexcom 9,0 (5 min) a glukometr 7,1 mmol/l (1 min).

**Požadovaný assert contract:** Stav `BolusCalcReady` se `zGlukometru` `false` a `currentCgm` 9,0; požadavek má `currentCgm` 9,0.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-ca4544839266d6fa"></a>
#### 24. Karta zavřená během potvrzování: nic se nezapíše

**ID:** `SYMBOL-ca4544839266d6fa` · **Volání:** ř. 667 · **Callback:** `667–701` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `⭐ M27: karta zavřená během potvrzování ⇒ nic se nezapíše`

**Příprava:** CGM 8,0 mmol/l; `stubConfirm` s nedokončeným `Completer`; [`MealInsightCard.potvrditNavrh`](../mobile/karta-navrhu.md#symbol-ebb4c29e8e9b711f) s `kartaPlati` čtoucím lokální příznak; po zahájení potvrzení příznak `false`, zavření cubitu a dokončení potvrzení.

**Požadovaný assert contract:** Po načtení je stav `BolusCalcReady`; během potvrzování je `potvrzuji` `true`; výsledek potvrzení je `null`; v prefs chybí `pending_bolus_suggestion_id` i `pending_bolus_suggestion_ts`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-ef9bf3ad8bada3b6"></a>
#### 25. Karta otevřená: potvrzení se zapíše

**ID:** `SYMBOL-ef9bf3ad8bada3b6` · **Volání:** ř. 703 · **Callback:** `703–723` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `M27 kontrola: karta otevřená ⇒ potvrzení se zapíše`

**Příprava:** CGM 8,0 mmol/l; okamžitě dokončené potvrzení; `kartaPlati` vrací `true`.

**Požadovaný assert contract:** Výsledek existuje a v prefs je `pending_bolus_suggestion_id` 77.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-e91d35eb98b82ae8"></a>
#### 26. Selže zápis prefs po potvrzení: výsledek se přesto vrátí

**ID:** `SYMBOL-e91d35eb98b82ae8` · **Volání:** ř. 725 · **Callback:** `727–749` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `V2a-OPRAVY (nález 12): selže zápis SharedPreferences po potvrzení ⇒ výsledek přesto vrátí (karta nezůstane zamčená)`

**Příprava:** Jako případ 25, navíc `nactiPrefs` vyhodí výjimku.

**Požadovaný assert contract:** Výsledek existuje a jeho `suggestionId` je 77.

**Meze:** Odemčení karty z názvu se nekontroluje přímo, jen návrat výsledku. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-215306d8189472ca"></a>
#### 27. Během potvrzování nejde zrušit ani zavřít kartu

**ID:** `SYMBOL-215306d8189472ca` · **Volání:** ř. 751 · **Callback:** `752–789` · **Skupina:** [`main.@group:5`](#symbol-b3bea07d7fc79433) · **Původní název:** `M27: během potvrzování nejde Zrušit ani zavřít kartu`

**Příprava:** CGM 8,0 mmol/l; nedokončené potvrzení; v `runAsync` [`BolusCalculatorCubit.confirmDose`](../mobile/kalkulacka-rizeni.md#symbol-0947fff6b5d97d62) bez čekání a `cekejNaConfirm`; `pumpCard`.

**Požadovaný assert contract:** Tlačítka `bolus_ready_zrusit` a `bolus_ready_prijmout` mají `onPressed` `null`; `PopScope` s `canPop` `false` je jednou.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-dabce8724209f66b"></a>
#### 28. Rychlé přidání uloží snímek jídla A, i když je mezitím vybrané B

**ID:** `SYMBOL-dabce8724209f66b` · **Volání:** ř. 814 · **Callback:** `815–843` · **Skupina:** [`main.@group:6`](#symbol-207fc19d65bbb4dc) · **Původní název:** `⭐ karta otevřená u jídla A, mezitím vybrané B ⇒ uloží se A`

**Příprava:** [`QuickAddCubit`](../mobile/rychle-pridani.md#symbol-47ac1a6356231df8) nad výchozím katalogem (`seedIfEmpty`); výběr jídla A, čas 25. 9. 2026 12:00, snímek [`QuickAddSnimek.zeStavu`](../mobile/rychle-pridani.md#symbol-6044b12b3fdbb4ab) s porcí 0,5; potom výběr B a porce 3; [`QuickAddCubit.save`](../mobile/rychle-pridani.md#symbol-af3a9072ab65d05c) se snímkem.

**Požadovaný assert contract:** Katalog má aspoň 2 jídla; uložený je právě 1 záznam s názvem jídla A a porcí 0,5; ve formuláři zůstává vybrané B.

**Meze:** Synchronizaci nahrazuje `createMockSyncService()` z nečteného helperu. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-9779904abd38e9c3"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-9779904abd38e9c3` · **Umístění:** `42` · **Role:** pomocná třída

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu přímo nepoužívá; používají ho registrace [`main.@group:5`](#symbol-b3bea07d7fc79433), [`main.@group:5.@setUp:1`](#symbol-39c66021ed73b2cc).

<a id="symbol-db0f628c2e159e1d"></a>
#### `_navrh`

**ID:** `SYMBOL-db0f628c2e159e1d` · **Umístění:** `44–57` · **Role:** pomocná definice

Platný [`BolusSuggestionResponse`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9e8a3bb13197139b) s ID 77, dávkou 4,5 U, `confidence` `high`, `midiCount` 5 a platností 15 min. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu přímo nepoužívá; používá ho registrace [`main.@group:5.@setUp:1`](#symbol-39c66021ed73b2cc).

<a id="symbol-5d23d751561fa33e"></a>
#### `_vlozGlykemii`

**ID:** `SYMBOL-5d23d751561fa33e` · **Umístění:** `59–78` · **Role:** pomocná definice

Vloží glykémii (mmol/l) se zadaným zdrojem (`dexcom_share` nebo `manual`) a časem `now` minus `pred`. Podle výskytu jména ve zdroji ho používá 11 z 28 případů modulu (č. 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27).

<a id="symbol-18db075544b58776"></a>
#### `main`

**ID:** `SYMBOL-18db075544b58776` · **Umístění:** `80–845` · **Role:** registrační kořen

Lokální `void main()`: inicializace bindingu. Na nejvyšší úrovni registruje 6 skupin. Volajícím je testovací framework.

<a id="symbol-69e99ca8161f596c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-69e99ca8161f596c` · **Volání:** ř. 86 · **Umístění:** `86–118` · **Role:** registrační kořen

Skupina `FOOD01 parseLocalizedPositive` obsahuje 3 případy (č. 1–3).

<a id="symbol-e41ca6d503328375"></a>
#### `main.@group:2`

**ID:** `SYMBOL-e41ca6d503328375` · **Volání:** ř. 123 · **Umístění:** `123–203` · **Role:** registrační kořen

Skupina `Rychlé přidání: porce do karty s dávkou` obsahuje 5 případů (č. 4–8). Deklaruje konstanty jídel pizza (80 g na porci) a rohlík (50 g na kus) a `icr` 10 g na 1 U.

<a id="symbol-6cee1ee9a0fc137b"></a>
#### `main.@group:3`

**ID:** `SYMBOL-6cee1ee9a0fc137b` · **Volání:** ř. 208 · **Umístění:** `208–259` · **Role:** registrační kořen

Skupina `FOOD01 NutritionCard` obsahuje 2 případy (č. 9–10). Deklaruje potravinu chléb (60 g sacharidů na 100 g, porce 100 g).

<a id="symbol-84b4b27818a1dcbf"></a>
#### `main.@group:3.pumpKartu`

**ID:** `SYMBOL-84b4b27818a1dcbf` · **Umístění:** `215–225` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-6cee1ee9a0fc137b)

Lokální asynchronní helper skupiny: vykreslí [`NutritionCard`](../mobile/karta-potraviny.md#symbol-7e1e66218b738ebf) s chlebem v češtině a jeden `pump`. Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 9, 10).

<a id="symbol-f6e20d58c0bce1a6"></a>
#### `main.@group:4`

**ID:** `SYMBOL-f6e20d58c0bce1a6` · **Volání:** ř. 264 · **Umístění:** `264–311` · **Role:** registrační kořen

Skupina `M25 BolusGlykemieRozhodnuti.rozhodni` obsahuje 6 případů (č. 11–16). Deklaruje pevný `ted` 25. 9. 2026 12:00 a lokální `pred` a `r`.

<a id="symbol-123f1bba67b47db9"></a>
#### `main.@group:4.pred`

**ID:** `SYMBOL-123f1bba67b47db9` · **Umístění:** `266` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6)

Lokální funkce skupiny: `ted` minus zadaný počet minut. Podle výskytu jména ve zdroji ho žádný z 28 případů modulu přímo nepoužívá; používá ho helper [`main.@group:4.r`](#symbol-f6a93aa857629821).

<a id="symbol-f6a93aa857629821"></a>
#### `main.@group:4.r`

**ID:** `SYMBOL-f6a93aa857629821` · **Umístění:** `268–280` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-f6e20d58c0bce1a6)

Lokální funkce skupiny: [`BolusGlykemieRozhodnuti.rozhodni`](../mobile/kalkulacka-rizeni.md#symbol-51b255320293a840) s hodnotou a stářím CGM a glukometru (mmol/l, minuty; `null` = chybí) vůči `ted`. Podle výskytu jména ve zdroji ho používá 6 z 28 případů modulu (č. 11, 12, 13, 14, 15, 16).

<a id="symbol-b3bea07d7fc79433"></a>
#### `main.@group:5`

**ID:** `SYMBOL-b3bea07d7fc79433` · **Volání:** ř. 316 · **Umístění:** `316–790` · **Role:** registrační kořen

Skupina `M25 + M27 kalkulačka` obsahuje 11 případů (č. 17–27). Deklaruje `late` databázi a atrapu, počítadlo `volaniSuggest`, poslední pojmenované argumenty `posledniPozadavek` a lokální `createCubit`, `stubConfirm`, `cekejNaConfirm` a `pumpCard`.

<a id="symbol-39c66021ed73b2cc"></a>
#### `main.@group:5.@setUp:1`

**ID:** `SYMBOL-39c66021ed73b2cc` · **Volání:** ř. 322 · **Umístění:** `322–351` · **Role:** registrační kořen

Lifecycle skupiny 5: prázdné prefs, databáze, atrapa, vynulování počítadla a argumentů, předpis `suggest`, který zvýší počítadlo, uloží argumenty a vrátí `_navrh()`, registrace databáze.

<a id="symbol-630e6c7d3cf92498"></a>
#### `main.@group:5.@tearDown:1`

**ID:** `SYMBOL-630e6c7d3cf92498` · **Volání:** ř. 353 · **Umístění:** `353–356` · **Role:** registrační kořen

Lifecycle skupiny 5: reset `GetIt` a zavření databáze.

<a id="symbol-ad0c99bcfc0ee464"></a>
#### `main.@group:5.createCubit`

**ID:** `SYMBOL-ad0c99bcfc0ee464` · **Umístění:** `358–362` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-b3bea07d7fc79433)

Lokální funkce skupiny: nový [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b). Podle výskytu jména ve zdroji ho používá 11 z 28 případů modulu (č. 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27).

<a id="symbol-c3ceb6935f7329cd"></a>
#### `main.@group:5.stubConfirm`

**ID:** `SYMBOL-c3ceb6935f7329cd` · **Umístění:** `364–373` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-b3bea07d7fc79433)

Lokální funkce skupiny: předpis [`BolusCalculatorApiClient.confirmSuggestion`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-e81ceabef9078d59) vracející zadaný `Future`. Podle výskytu jména ve zdroji ho používají 4 z 28 případů modulu (č. 24, 25, 26, 27).

<a id="symbol-b88d9e01f1cebd7c"></a>
#### `main.@group:5.cekejNaConfirm`

**ID:** `SYMBOL-b88d9e01f1cebd7c` · **Umístění:** `375–382` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-b3bea07d7fc79433)

Lokální funkce skupiny: `untilCalled` na `confirmSuggestion`. Podle výskytu jména ve zdroji ho používají 2 z 28 případů modulu (č. 24, 27).

<a id="symbol-7b9cad5f5a65c3fb"></a>
#### `main.@group:5.pumpCard`

**ID:** `SYMBOL-7b9cad5f5a65c3fb` · **Umístění:** `384–406` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-b3bea07d7fc79433)

Lokální asynchronní helper skupiny: vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) pro jídlo 1 „Oběd“ s porcí 1 a prázdnými akcemi, `pump` a `pump` po 50 ms. Podle výskytu jména ve zdroji ho používají 3 z 28 případů modulu (č. 18, 22, 27).

<a id="symbol-207fc19d65bbb4dc"></a>
#### `main.@group:6`

**ID:** `SYMBOL-207fc19d65bbb4dc` · **Volání:** ř. 795 · **Umístění:** `795–844` · **Role:** registrační kořen

Skupina `M27 QuickAddCubit.save se snímkem` obsahuje 1 případ (č. 28). Deklaruje `late` databázi a repozitáře jídel.

<a id="symbol-75f58fc9a02fba7e"></a>
#### `main.@group:6.@setUp:1`

**ID:** `SYMBOL-75f58fc9a02fba7e` · **Volání:** ř. 800 · **Umístění:** `800–807` · **Role:** registrační kořen

Lifecycle skupiny 6: databáze v paměti, repozitáře, výchozí katalog `seedIfEmpty`, reset `GetIt` a registrace `createMockSyncService()` (nečtený helper).

<a id="symbol-63c0bb6bad2c34bd"></a>
#### `main.@group:6.@tearDown:1`

**ID:** `SYMBOL-63c0bb6bad2c34bd` · **Volání:** ř. 809 · **Umístění:** `809–812` · **Role:** registrační kořen

Lifecycle skupiny 6: reset `GetIt` a zavření databáze.

## Modul 6: `karta_davky_tlacitko_rozpisu_u6_f2_2026_10_13_test.dart`

**Zdroj:** `mobile/test/presentation/karta_davky_tlacitko_rozpisu_u6_f2_2026_10_13_test.dart`

Mobilní modul U6-F2 (13. 10. 2026) hlídá jen zobrazení karty „Doporučená dávka“ [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804): kontrast textu a šipky tlačítka „Zobrazit / Skrýt výpočet“ vůči skutečné barvě karty (aspoň 4,5 : 1 podle WCAG AA) a řádek aktivního inzulinu bez „+-“ u nuly. Odpověď serveru `_json` je pevná: 70 g / ICR 10 g na 1 U = 7,0 U, klesající trend −0,8 U, aktivní inzulin `iobAdj` (výchozí záporná nula) a dávka 6,2 U ([CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md)). Konstanta `_rovnice` (ř. 46) je `= 7,0 -0,8 = 6,2 U`; komentář ř. 45 (Z5, 28. 10. 2026) uvádí desetinnou čárku v češtině. Kontrast počítají `_jas` a `_kontrast` podle WCAG 2.1. Motivy jsou [`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4) a [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6) s akcenty [`AccentPreset`](../mobile/palety-pro-svetly-vzhled.md#symbol-8811a56b9a432bc0); přepínač rozpisu je [`RozpisVypoctuStore`](../mobile/rozpis-davky.md#symbol-8d93bfabc47b9a9d). Hodnota CGM v přípravě je 7,4 mmol/l.

### Dohledatelné test cases

<a id="symbol-d13317ea574dd443"></a>
#### 1. Tlačítko rozpisu je čitelné na kartě (kontrast aspoň 4,5)

**ID:** `SYMBOL-d13317ea574dd443` · **Volání:** ř. 249 · **Callback:** `252–281` · **Zmrazený rozsah (historie):** `251–280` · **Skupina:** [`main.@group:1`](#symbol-4a339f7d8610c68a) · **Původní název:** `⭐ tlačítko „Zobrazit / Skrýt výpočet" čitelné na kartě: kontrast ≥ 4,5 (AppTheme.$nazev, akcent ${preset.id}) _2026_10_13`

**Příprava:** Případ je registrovaný ve dvou vnořených smyčkách: pro každý akcent [`AccentPreset`](../mobile/palety-pro-svetly-vzhled.md#symbol-8811a56b9a432bc0) a pro motivy `dark` a `light` ([`AppTheme.dark`](../mobile/tema-a-design-tokeny.md#symbol-43c852572d7c88c4), [`AppTheme.light`](../mobile/tema-a-design-tokeny.md#symbol-6e2e50cc99217fa6)); počet akcentů určuje produkční výčet (nečten). `pumpCard` s motivem.

**Požadovaný assert contract:** `primaryContainer` se nerovná `primary`; barva karty se rovná `primaryContainer`; `kontrastTlacitka` pro „Zobrazit výpočet“ a po klepnutí pro „Skrýt výpočet“ (text i šipka aspoň 4,5 : 1).

**Meze:** Hlavička (ř. 5–6) popisuje stav před opravou, kdy `primaryContainer` byl akcent; komentář případu (ř. 255–257) uvádí vědomou změnu U14 / E7 C a kód požaduje nerovnost; platí kód. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-28ca5aea3528b9d5"></a>
#### 2. Aktivní inzulin −0,0: řádek „0,0 U“ a bez „+-“

**ID:** `SYMBOL-28ca5aea3528b9d5` · **Volání:** ř. 285 · **Callback:** `287–313` · **Zmrazený rozsah (historie):** `286–312` · **Skupina:** [`main.@group:1`](#symbol-4a339f7d8610c68a) · **Původní název:** `⭐ aktivní inzulín −0.0 ⇒ řádek „0.0 U", nikde „+-"; rovnice „= 7.0 -0.8 = 6.2 U" beze změny _2026_10_13`

**Příprava:** Automatické zobrazení rozpisu; výchozí atrapa se zápornou nulou; motiv `AppTheme.dark()`.

**Požadovaný assert contract:** V řádku „Aktivní inzulín“ je text `0,0 U` jednou; „+-“ není nikde (ani v RichText); v řádku „Klesající trend“ je `-0,8 U` jednou; rovnice `_rovnice` je jednou; `editedDose` je 6,2 U.

**Meze:** Název uvádí „0.0 U“ a rovnici s tečkou; kód požaduje čárku (`0,0 U`, `_rovnice`); platí kód (FIND-D3-1450). Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-c62ac868c0bd0f89"></a>
#### 3. Aktivní inzulin +0,0: také „0,0 U“

**ID:** `SYMBOL-c62ac868c0bd0f89` · **Volání:** ř. 315 · **Callback:** `317–333` · **Zmrazený rozsah (historie):** `316–331` · **Skupina:** [`main.@group:1`](#symbol-4a339f7d8610c68a) · **Původní název:** `aktivní inzulín +0.0 (kladná nula) ⇒ také „0.0 U"; rovnice beze změny _2026_10_13`

**Příprava:** Atrapa s `iobAdj` 0,0; automatický rozpis; motiv `AppTheme.dark()`.

**Požadovaný assert contract:** V řádku „Aktivní inzulín“ je `0,0 U` jednou; „+0.0 U“ ani „+0,0 U“ není; rovnice `_rovnice` je jednou.

**Meze:** Název uvádí „0.0 U“ s tečkou; kód požaduje `0,0 U`; platí kód (FIND-D3-1450). Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-54cf8b2535b1cc93"></a>
#### 4. Nula a zaokrouhlená nula bez znaménka

**ID:** `SYMBOL-54cf8b2535b1cc93` · **Volání:** ř. 337 · **Callback:** `337–347` · **Zmrazený rozsah (historie):** `335–345` · **Skupina:** [`main.@group:2`](#symbol-f56f3a565133800c) · **Původní název:** `⭐ nula a zaokrouhlená nula ⇒ „0.0" bez znaménka _2026_10_13`

**Příprava:** Smyčka přes 6 hodnot (−0,0, 0,0, −0,03, 0,04, −0,049, 0,049).

**Požadovaný assert contract:** Pro každou vrátí [`MealInsightCard.textHodnotyRadkuRozpisu`](../mobile/karta-navrhu.md#symbol-143f5912e0a0bbfe) `0.0`.

**Meze:** Funkce vrací text s tečkou; čárku přidává až karta. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-e1faea46041f6013"></a>
#### 5. Nenulové hodnoty beze změny proti starému formátu

**ID:** `SYMBOL-e1faea46041f6013` · **Volání:** ř. 349 · **Callback:** `350–376` · **Zmrazený rozsah (historie):** `348–374` · **Skupina:** [`main.@group:2`](#symbol-f56f3a565133800c) · **Původní název:** `` nenulové hodnoty BEZE ZMĚNY (jako dřív `_formatDelta`) _2026_10_13 ``

**Příprava:** Lokální helper `stary` (staré `_formatDelta`); smyčka přes 13 hodnot od −12,35 do 12,35.

**Požadovaný assert contract:** Pro každou se `textHodnotyRadkuRozpisu` rovná `stary`; navíc 1,2 dá `+1.2` a −0,8 dá `-0.8`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-a548e21a3f755718"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-a548e21a3f755718` · **Umístění:** `43` · **Role:** pomocná třída

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu přímo nepoužívá; používají ho registrace [`main.@group:1`](#symbol-4a339f7d8610c68a), [`main.@group:1.@setUp:1`](#symbol-55bf730b541ee095).

<a id="symbol-ad95df85b12b1ea9"></a>
#### `_json`

**ID:** `SYMBOL-ad95df85b12b1ea9` · **Umístění:** `48–79` · **Zmrazený rozsah (historie):** `47–78` · **Role:** pomocná definice

Odpověď `suggest` (dokumentační komentář): ID 914, dávka 6,2 U, ICR 10 g na 1 U a 70 g, dávka na jídlo 7,0 U, korekce 0,0 U, aktivní inzulin `iobAdj` (výchozí −0,0), trend −0,8 U, cíl 6,0 mmol/l, ISF 1,7 mmol/l na 1 U. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 3); dále registrace [`main.@group:1`](#symbol-4a339f7d8610c68a), [`main.@group:1.@setUp:1`](#symbol-55bf730b541ee095).

<a id="symbol-0584a1d2f1f56bdf"></a>
#### `_jas`

**ID:** `SYMBOL-0584a1d2f1f56bdf` · **Umístění:** `81–87` · **Zmrazený rozsah (historie):** `80–86` · **Role:** pomocná definice

Relativní jas barvy podle WCAG 2.1: lokální `kanal` pro každou složku a vážený součet 0,2126 / 0,7152 / 0,0722. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu přímo nepoužívá; používá ho helper [`_kontrast`](#symbol-9fc5ffb97461655c).

<a id="symbol-1159b020e0b1cc45"></a>
#### `_jas.kanal`

**ID:** `SYMBOL-1159b020e0b1cc45` · **Umístění:** `83–85` · **Zmrazený rozsah (historie):** `82–84` · **Role:** pomocná definice · **Vlastník:** [`_jas`](#symbol-0584a1d2f1f56bdf)

Lokální funkce: linearizace složky (pod 0,03928 děleno 12,92, jinak mocnina 2,4). Volá ji jen vlastník [`_jas`](#symbol-0584a1d2f1f56bdf) na ř. 86.

<a id="symbol-9fc5ffb97461655c"></a>
#### `_kontrast`

**ID:** `SYMBOL-9fc5ffb97461655c` · **Umístění:** `89–101` · **Zmrazený rozsah (historie):** `88–100` · **Role:** pomocná definice

Složí případně poloprůhledné popředí s pozadím a vrátí poměr kontrastu (světlejší + 0,05) / (tmavší + 0,05). Podle výskytu jména ve zdroji ho žádný z 5 případů modulu přímo nepoužívá; používá ho helper [`main.@group:1.kontrastTlacitka`](#symbol-56dde49dfd83a12c).

<a id="symbol-0f0be048b9322df6"></a>
#### `main`

**ID:** `SYMBOL-0f0be048b9322df6` · **Umístění:** `103–378` · **Zmrazený rozsah (historie):** `102–376` · **Role:** registrační kořen

Lokální `void main()` s `tearDown`. Na nejvyšší úrovni registruje 2 skupiny. Volajícím je testovací framework.

<a id="symbol-13f97011bf2ab884"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-13f97011bf2ab884` · **Volání:** ř. 104 · **Umístění:** `104` · **Zmrazený rozsah (historie):** `103` · **Role:** registrační kořen

Lifecycle modulu: vypne automatické zobrazení rozpisu (`RozpisVypoctuStore.zobrazitAutomaticky`).

<a id="symbol-4a339f7d8610c68a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-4a339f7d8610c68a` · **Volání:** ř. 106 · **Umístění:** `106–334` · **Zmrazený rozsah (historie):** `105–332` · **Role:** registrační kořen

Skupina `U6-F2 karta dávky — tlačítko rozpisu a nula v řádku` obsahuje 3 případy (č. 1–3). Deklaruje `late` databázi a atrapu, odpověď a lokální helpery; případ kontrastu registruje ve dvou smyčkách.

<a id="symbol-55bf730b541ee095"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-55bf730b541ee095` · **Volání:** ř. 111 · **Umístění:** `111–148` · **Zmrazený rozsah (historie):** `110–147` · **Role:** registrační kořen

Lifecycle skupiny 1: prázdné prefs, rozpis skrytý, odpověď `_json()`, databáze, atrapa s předpisem `suggest`, registrace databáze a DAO záchran a glykémie 7,4 mmol/l před 2 min.

<a id="symbol-7a51e89ffec4afc7"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-7a51e89ffec4afc7` · **Volání:** ř. 150 · **Umístění:** `150–153` · **Zmrazený rozsah (historie):** `149–152` · **Role:** registrační kořen

Lifecycle skupiny 1: reset `GetIt` a zavření databáze.

<a id="symbol-1d2e1999cd6b8c7e"></a>
#### `main.@group:1.dokresli`

**ID:** `SYMBOL-1d2e1999cd6b8c7e` · **Umístění:** `155–160` · **Zmrazený rozsah (historie):** `154–159` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-4a339f7d8610c68a)

Lokální helper: čtyři `pump` (0, 50 ms, 0, 300 ms). Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 1); dále helper [`main.@group:1.pumpCard`](#symbol-44d71a917436af2a).

<a id="symbol-44d71a917436af2a"></a>
#### `main.@group:1.pumpCard`

**ID:** `SYMBOL-44d71a917436af2a` · **Umístění:** `162–196` · **Zmrazený rozsah (historie):** `161–195` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-4a339f7d8610c68a)

Lokální helper: cubit, načtení návrhu (porce 1, 70 g) v `runAsync`, vykreslení [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) s motivem v češtině a `dokresli`. Vrátí cubit. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 1, 2, 3).

<a id="symbol-4c390c2dfe8ee13c"></a>
#### `main.@group:1.barvaKarty`

**ID:** `SYMBOL-4c390c2dfe8ee13c` · **Umístění:** `199–210` · **Dokumentační komentář:** ř. 198 · **Zmrazený rozsah (historie):** `198–209` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-4a339f7d8610c68a)

Lokální helper: barva první `BoxDecoration` s barvou mezi předky tlačítka rozpisu typu `Container`. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 1); dále helper [`main.@group:1.kontrastTlacitka`](#symbol-56dde49dfd83a12c).

<a id="symbol-7d683a55ed414d8a"></a>
#### `main.@group:1.barvaPopredi`

**ID:** `SYMBOL-7d683a55ed414d8a` · **Umístění:** `213–218` · **Dokumentační komentář:** ř. 212 · **Zmrazený rozsah (historie):** `212–217` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-4a339f7d8610c68a)

Lokální helper: barva stylu `RenderParagraph` prvního `RichText` uvnitř hledaného prvku. Podle výskytu jména ve zdroji ho žádný z 5 případů modulu přímo nepoužívá; používá ho helper [`main.@group:1.kontrastTlacitka`](#symbol-56dde49dfd83a12c).

<a id="symbol-56dde49dfd83a12c"></a>
#### `main.@group:1.kontrastTlacitka`

**ID:** `SYMBOL-56dde49dfd83a12c` · **Umístění:** `220–242` · **Zmrazený rozsah (historie):** `219–241` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-4a339f7d8610c68a)

Lokální helper s asercemi: tlačítko rozpisu je jednou; kontrast textu s popiskem i ikony šipky vůči `barvaKarty` je aspoň 4,5. Podle výskytu jména ve zdroji ho používá 1 z 5 případů modulu (č. 1).

<a id="symbol-f56f3a565133800c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-f56f3a565133800c` · **Volání:** ř. 336 · **Umístění:** `336–377` · **Zmrazený rozsah (historie):** `334–375` · **Role:** registrační kořen

Skupina `U6-F2 textHodnotyRadkuRozpisu — jen znaménko nuly` obsahuje 2 případy (č. 4–5).

<a id="symbol-254fe06fdda598e9"></a>
#### `main.@group:2.@test:2.stary`

**ID:** `SYMBOL-254fe06fdda598e9` · **Umístění:** `351–352` · **Zmrazený rozsah (historie):** `349–350` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2.@test:2`](#symbol-e1faea46041f6013)

Lokální funkce případu: starý formát `_formatDelta` (kladné a nulové hodnoty se znaménkem „+“, jedno desetinné místo). Volá ji jen vlastní případ č. 5 na ř. 370.

## Modul 7: `korekce_opr1_2026_10_02_test.dart`

**Zdroj:** `mobile/test/presentation/korekce_opr1_2026_10_02_test.dart`

Mobilní modul OPR-1 body 1 a 6 (2. 10. 2026) hlídá stránku korekce [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215): upozornění [`PenUnknownIobWarning`](../mobile/pen-neznama-davka-varovani.md#symbol-20563d0efbcef390) při otevřeném záznamu dávky neznámé velikosti, upozornění na nedávnou léčbu hypa a rozpad, který končí výslednou dávkou včetně kroku stropu ([`KorekceStropyRozpadu.zOdpovedi`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-0f7e6983877394f1)). Odpověď serveru je pevná atrapa `_json` (výchozí 6,2 U při cíli 5,8 mmol/l a ISF 1,0 mmol/l na 1 U) a `_jsonStropG2`. CGM v databázi je 12,0 mmol/l. Komentář `_jsonStropG2` (ř. 98–99) uvádí modelovou situaci TDD 20 U, strop 8 U, IOB 7 U, CGM 15 mmol/l ⇒ korekce 9,2 − 7,0 = 2,2 U ⇒ strop 1,0 U; CGM 15 mmol/l je jen v komentáři, odpověď je pevná. Úložiště dávek neznámé velikosti [`PenUnknownDoseStore`](../mobile/pero-nezname-davky.md#symbol-8bdb5b4b99b8a6aa) nahrazuje atrapa nad mapou `trezor`. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md) a [CALC-IOB-AUTORITA](../../medicina/davka.md).

### Dohledatelné test cases

<a id="symbol-9a3e375d13769d33"></a>
#### 1. Otevřený záznam dávky neznámé velikosti: varování vidět, dávka beze změny

**ID:** `SYMBOL-9a3e375d13769d33` · **Volání:** ř. 236 · **Callback:** `238–257` · **Skupina:** [`main.@group:1`](#symbol-28e3cda3df11b949) · **Původní název:** `otevřený záznam „dávka neznámé velikosti" z pera ⇒ PenUnknownIobWarning vidět, dávka beze změny_2026_10_02`

**Příprava:** V `trezor` je jeden [`PenUnknownDose`](../mobile/pero-nezname-davky.md#symbol-0e01b124ae2d2db9) z pera `ECHO-1` před 30 min; `pumpObsah`.

**Požadovaný assert contract:** Widget `pen_unknown_iob_warning` je jednou; text `6,2 U` je jednou; `editedDose` je 6,2 U.

**Meze:** Text varování se nekontroluje. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-ad368fb77e727a3f"></a>
#### 2. Bez otevřeného záznamu varování není

**ID:** `SYMBOL-ad368fb77e727a3f` · **Volání:** ř. 259 · **Callback:** `260–267` · **Skupina:** [`main.@group:1`](#symbol-28e3cda3df11b949) · **Původní název:** `bez otevřeného záznamu ⇒ varování není (dnešní chování)_2026_10_02`

**Příprava:** `pumpObsah` s prázdným `trezor`.

**Požadovaný assert contract:** Widget `pen_unknown_iob_warning` není.

**Meze:** Nad rámec uvedené aserce nic dalšího neověřuje. Vazba: bez CALC karty (vzhled nebo navigace stránky, ne výpočet).

<a id="symbol-241307a18573669d"></a>
#### 3. Léčba hypa před 40 min: upozornění, dávka beze změny

**ID:** `SYMBOL-241307a18573669d` · **Volání:** ř. 269 · **Callback:** `271–316` · **Skupina:** [`main.@group:1`](#symbol-28e3cda3df11b949) · **Původní název:** `záchrana 15 g ve 14:00, stránka ve 14:40 ⇒ „Před 40 min jste léčili hypoglykémii…", dávka beze změny_2026_10_02`

**Příprava:** V `runAsync` vloží záchranu (4 tablety, 15 g glukózy) se skutečným časem před 40 min; `pumpObsah`.

**Požadovaný assert contract:** `recentRescueMinutesAgo` je 40; `editedDose` je 6,2 U; box `korekce_lecba_hypa` je jednou; text „Před 40 min jste léčili hypoglykémii“ je vidět jednou; [`BolusCalculatorApiClient.korekce`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9b06a5e48781ee18) byl volán jednou s `currentCgm` 12,0 a `currentIob` 0,0.

**Meze:** Časy 14:00 a 14:40 z názvu jsou jen příklad; test používá skutečný čas. Gramy záchrany do požadavku nevstupují. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-a6a4b3c598173663"></a>
#### 4. Bez léčby hypa box není

**ID:** `SYMBOL-a6a4b3c598173663` · **Volání:** ř. 318 · **Callback:** `318–323` · **Skupina:** [`main.@group:1`](#symbol-28e3cda3df11b949) · **Původní název:** `bez léčby hypa ⇒ box není_2026_10_02`

**Příprava:** `pumpObsah` bez záchrany.

**Požadovaný assert contract:** `recentRescueMinutesAgo` je `null` a box `korekce_lecba_hypa` není.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (vzhled nebo navigace stránky, ne výpočet).

<a id="symbol-4e3a7c453b3f6c6f"></a>
#### 5. Rozpad bez stropu beze změny

**ID:** `SYMBOL-4e3a7c453b3f6c6f` · **Volání:** ř. 327 · **Callback:** `327–346` · **Skupina:** [`main.@group:2`](#symbol-cac8a135fc9efa80) · **Původní název:** `rozpad bez stropu beze změny_2026_10_02`

**Příprava:** [`korekceRozpadText`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-e457366e487eda8d) s hodnotami 2,2 / −1,5 / 0,0 / 0,7 U; [`KorekceStropyRozpadu.zOdpovedi`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-0f7e6983877394f1) nad výchozí atrapou.

**Požadovaný assert contract:** Text je `korekce 2.2 − aktivní 1.5 = 0.7 U`; stropy rozpadu jsou `null`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-7cc83b8026d7c05b"></a>
#### 6. Absolutní strop: „→ strop 30 U“ a číslo před stropem hned

**ID:** `SYMBOL-7cc83b8026d7c05b` · **Volání:** ř. 348 · **Callback:** `349–387` · **Skupina:** [`main.@group:2`](#symbol-cac8a135fc9efa80) · **Původní název:** `G_abs: „→ strop 30 U", číslo před stropem vidět hned_2026_10_02`

**Příprava:** Atrapa s dávkou 30 U, korekcí a výpočtem 35 U a událostí `G_abs_cap` 35 → 30 U.

**Požadovaný assert contract:** Text rozpadu je `korekce 35.0 − aktivní 0.0 = 35.0 U → strop 30 U = 30.0 U`.

**Meze:** Strop 30 U je hodnota atrapy; stránka ho nehodnotí. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-d2dd9d8dbebd3b8d"></a>
#### 7. Strop aktivního inzulinu: rozpad končí krokem stropu, 2,2 U až po klepnutí

**ID:** `SYMBOL-d2dd9d8dbebd3b8d` · **Volání:** ř. 389 · **Callback:** `390–420` · **Zmrazený rozsah (historie):** `390–419` · **Skupina:** [`main.@group:2`](#symbol-cac8a135fc9efa80) · **Původní název:** `TDD 20, IOB 7, CGM 15 ⇒ rozpad končí krokem stropu „= 1.0 U", 2.2 až po klepnutí_2026_10_02`

**Příprava:** `_jsonStropG2`: dávka 1,0 U, korekce 9,2 U, odečet IOB −7,0 U, výpočet 2,2 U, strop aktivního inzulinu 8 U; `pumpObsah`, potom klepnutí na `korekce_iob_strop_ukazat`.

**Požadovaný assert contract:** Před klepnutím: `1,0 U` jednou, `korekce 9,2 − aktivní 7,0 → strop aktivního inzulinu = 1,0 U` jednou, „2.2“ ani „2,2“ nikde. Po klepnutí: `korekce 9,2 − aktivní 7,0 = 2,2 U → strop aktivního inzulinu = 1,0 U` jednou a „Bez stropu appka spočítala 2,2“ jednou; `editedDose` je 1,0 U.

**Meze:** Název uvádí „= 1.0 U“ a „2.2“ s tečkou; kód požaduje čárku; platí kód (FIND-D3-1451). Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-8e36f1113b21b512"></a>
#### `_MockBolusApi`

**ID:** `SYMBOL-8e36f1113b21b512` · **Umístění:** `37` · **Role:** třída na oko

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu přímo nepoužívá; používají ho registrace [`main`](#symbol-f960cc12002626bc), [`main.@setUp:1`](#symbol-dee7787662cb6a79).

<a id="symbol-241e174fa540f21a"></a>
#### `_MockStorage`

**ID:** `SYMBOL-241e174fa540f21a` · **Umístění:** `39` · **Role:** třída na oko

Atrapa `FlutterSecureStorage` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu přímo nepoužívá; používá ho registrace [`main.@setUp:1`](#symbol-dee7787662cb6a79).

<a id="symbol-bb1d717150f9a500"></a>
#### `_json`

**ID:** `SYMBOL-bb1d717150f9a500` · **Umístění:** `41–96` · **Role:** pomocná definice

Odpověď `/korekce`: ID 4242, stav, dávka a korekce 6,2 U, odečet IOB, výpočet, cíl 5,8 mmol/l, ISF 1,0 mmol/l na 1 U, IOB celkem, volitelný strop aktivního inzulinu a omezení dávky (výchozí bez omezení), návrh na pero bez návrhu. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 5, 6); dále helper [`_jsonStropG2`](#symbol-10f79738dbf74238), registrace [`main.@setUp:1`](#symbol-dee7787662cb6a79).

<a id="symbol-10f79738dbf74238"></a>
#### `_jsonStropG2`

**ID:** `SYMBOL-10f79738dbf74238` · **Umístění:** `98–136` · **Role:** pomocná definice

Atrapa se stropem aktivního inzulinu: dávka 1,0 U, korekce 9,2 U, odečet −7,0 U, výpočet 2,2 U, IOB 7,0 U, strop 8,0 U, událost `G2_kombiob_limit` 2,2 → 1,0 U a zpráva o stropu 40 % denní dávky. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 7).

<a id="symbol-f960cc12002626bc"></a>
#### `main`

**ID:** `SYMBOL-f960cc12002626bc` · **Umístění:** `140–422` · **Zmrazený rozsah (historie):** `140–421` · **Role:** registrační kořen

Lokální `void main()`: binding, `late` databáze, atrapa, odpověď a `trezor`, `setUp`, `tearDown` a lokální `pumpObsah`. Na nejvyšší úrovni registruje 2 skupiny. Volajícím je testovací framework.

<a id="symbol-dee7787662cb6a79"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-dee7787662cb6a79` · **Volání:** ř. 148 · **Umístění:** `148–199` · **Role:** registrační kořen

Lifecycle modulu: prázdné prefs, databáze, atrapa API s předpisy `korekce` (vrací aktuální `odpoved`) a `stropOdkryt` ([`BolusCalculatorApiClient.stropOdkryt`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-b5aa75eb38159dd1)), registrace databáze a DAO záchran, atrapa úložiště nad mapou `trezor` jako `PenUnknownDoseStore.storageOverride` a glykémie 12,0 mmol/l před 2 min.

<a id="symbol-76342e36619b11d8"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-76342e36619b11d8` · **Volání:** ř. 201 · **Umístění:** `201–205` · **Role:** registrační kořen

Lifecycle modulu: zruší `storageOverride`, reset `GetIt` a zavření databáze.

<a id="symbol-5fa41cccef894fcd"></a>
#### `main.pumpObsah`

**ID:** `SYMBOL-5fa41cccef894fcd` · **Umístění:** `207–233` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-f960cc12002626bc)

Lokální asynchronní helper: cubit, `loadKorekce` v `runAsync`, vykreslení [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215) v češtině, 50 ms v `runAsync` (varování čte úložiště asynchronně) a `pump`. Vrátí cubit. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1, 2, 3, 4, 7).

<a id="symbol-28e3cda3df11b949"></a>
#### `main.@group:1`

**ID:** `SYMBOL-28e3cda3df11b949` · **Volání:** ř. 235 · **Umístění:** `235–324` · **Role:** registrační kořen

Skupina `OPR-1 bod 1 (NOC-B10-01) — upozornění na stránce Korekce` obsahuje 4 případy (č. 1–4).

<a id="symbol-cac8a135fc9efa80"></a>
#### `main.@group:2`

**ID:** `SYMBOL-cac8a135fc9efa80` · **Volání:** ř. 326 · **Umístění:** `326–421` · **Zmrazený rozsah (historie):** `326–420` · **Role:** registrační kořen

Skupina `OPR-1 bod 6 (NOC-B10-02) — rozpad končí výslednou dávkou` obsahuje 3 případy (č. 5–7).

## Modul 8: `korekce_parovani_pero_u2_4_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/korekce_parovani_pero_u2_4_2026_10_07_test.dart`

Mobilní modul U2-4 (7. 10. 2026; rozhodnutí majitele 4. 10. 2026) hlídá, že „Dám si korekci X U“ neotevírá ruční zápis a že se korekce spáruje s dávkou z pera podle času dávky v peru v okně od 2 min před do 10 min po ťuknutí. Testuje [`KorekceToken`](../mobile/korekce.md#symbol-0f41ca26613f34d6), [`priraditKorekciPoSkenu`](../mobile/korekce.md#symbol-585732a15c089c37) po importu [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d), klíče [`PendingNavrhKlice`](../mobile/korekce.md#symbol-774a99f6bedb4645), úklid [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/mobilni-ochrany-r1-md.md#symbol-05312519c4234d7e) a stránku [`KorekceObsah`](../mobile/korekce.md#symbol-4aadeab46ee5f215). Čas ťuknutí `_t` je 7. 10. 2026 14:00 (místní čas). Dávky z pera vyrábí `_davka` (inzulin Fiasp, typ `rapid`, sériové číslo `PEN-1`). Atrapa odpovědi `_korekceJson` je 0,7 U s ID návrhu 999 ([CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md)).

### Dohledatelné test cases

<a id="symbol-4f9b5f302ab6ee38"></a>
#### 1. Dávka z pera 5 min po ťuknutí se přiřadí

**ID:** `SYMBOL-4f9b5f302ab6ee38` · **Volání:** ř. 216 · **Callback:** `216–226` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `dávka z pera za 5 min ⇒ přiřazena_2026_10_07`

**Příprava:** `sken` s jednou dávkou 2 U pět minut po ťuknutí; čas skenu +6 min.

**Požadovaný assert contract:** Stav [`KorekcePrirazeniStav`](../mobile/korekce.md#symbol-07e950557127d584) je `prirazeno`; dávka `k5` má ID návrhu 999; odesláno je [(999, 2,0 U)]; token je spotřebován; `PendingNavrhKlice.id` v prefs chybí.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-47c1dfa956cadeb5"></a>
#### 2. Dávka 12 min po ťuknutí se nepřiřadí

**ID:** `SYMBOL-47c1dfa956cadeb5` · **Volání:** ř. 228 · **Callback:** `229–238` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `dávka za 12 min ⇒ ne (okno skončilo, token smazán)_2026_10_07`

**Příprava:** `sken` s dávkou 2 U za 12 min; sken +13 min.

**Požadovaný assert contract:** Stav je `oknoProslo`; dávka nemá ID návrhu; nic se neodeslalo; `PendingNavrhKlice.id` chybí.

**Meze:** Smazání tokenu z názvu se kontroluje jen přes chybějící ID v prefs. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-c540c10e828bafd8"></a>
#### 3. Dávka 1 min před ťuknutím se přiřadí

**ID:** `SYMBOL-c540c10e828bafd8` · **Volání:** ř. 240 · **Callback:** `240–248` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `dávka −1 min (hodiny pera) ⇒ přiřazena_2026_10_07`

**Příprava:** `sken` s dávkou 3 U za −1 min; sken +1 min.

**Požadovaný assert contract:** Stav `prirazeno`; `km1` má ID 999; odesláno [(999, 3,0 U)].

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-a612014c640f5ed5"></a>
#### 4. Dávka 3 min před ťuknutím se nepřiřadí a token zůstává

**ID:** `SYMBOL-a612014c640f5ed5` · **Volání:** ř. 250 · **Callback:** `250–258` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `−3 min ⇒ ne, okno ještě běží ⇒ token zůstává_2026_10_07`

**Příprava:** `sken` s dávkou 3 U za −3 min; sken +1 min.

**Požadovaný assert contract:** Stav `cekame`; `km3` nemá ID návrhu; token má dál ID návrhu 999.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-dbe64b00763b547f"></a>
#### 5. Dvě dávky v okně: jen první a bez součtu

**ID:** `SYMBOL-dbe64b00763b547f` · **Volání:** ř. 260 · **Callback:** `262–271` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `dvě dávky v okně ⇒ jen PRVNÍ; „skutečně podáno" = jen ona, ⛔ ne součet_2026_10_07`

**Příprava:** `sken` s dávkami 2 U (+3 min) a 3 U (+7 min); sken +8 min.

**Požadovaný assert contract:** Přiřazená dávka je `k3` s ID 999; `k7` ID nemá; odesláno [(999, 2,0 U)], ne 5 U.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-ae545a2f9afb9d67"></a>
#### 6. Pozdní sken 20 min po ťuknutí: dávka v okně se přiřadí

**ID:** `SYMBOL-ae545a2f9afb9d67` · **Volání:** ř. 273 · **Callback:** `275–282` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `pozdní sken (20 min po ťuknutí), dávka v okně ⇒ přiřazena_2026_10_07`

**Příprava:** `sken` s dávkou 2 U (+4 min); sken +20 min.

**Požadovaný assert contract:** Stav `prirazeno`; `k4` má ID 999.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-eb0fbcc2cfea6764"></a>
#### 7. Starší dávka ze stejného skenu se nepřiřadí, korekce ano

**ID:** `SYMBOL-eb0fbcc2cfea6764` · **Volání:** ř. 284 · **Callback:** `286–294` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `starší dávka (oběd) ze stejného skenu ⇒ ⛔ nepřiřadí se, korekce ano_2026_10_07`

**Příprava:** `sken` s obědem 6 U (−90 min) a korekcí 2 U (+4 min); sken +5 min.

**Požadovaný assert contract:** Oběd nemá ID návrhu; `k4` má 999; odesláno [(999, 2,0 U)].

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-7f6f4e226ee6f716"></a>
#### 8. Sken jen s obědem: nic se nepřiřadí a token čeká

**ID:** `SYMBOL-7f6f4e226ee6f716` · **Volání:** ř. 296 · **Callback:** `298–307` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `sken jen s obědem (korekce ještě nepíchnutá) ⇒ ⛔ oběd nic, token čeká_2026_10_07`

**Příprava:** `sken` s obědem 6 U (−90 min); sken +2 min.

**Požadovaný assert contract:** Stav `cekame`; oběd bez ID; nic se neodeslalo; token má ID 999.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-74dfaee8be665c4e"></a>
#### 9. Prostřik v okně se nepočítá jako píchnutí

**ID:** `SYMBOL-74dfaee8be665c4e` · **Volání:** ř. 309 · **Callback:** `309–318` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `prostřik v okně se nepočítá jako píchnutí_2026_10_07`

**Příprava:** `sken` s prostřikem 2 U (+1 min, klíč v `prostriky`) a dávkou 4 U (+2 min); sken +3 min.

**Požadovaný assert contract:** Prostřik nemá ID; `k2` má 999; odesláno [(999, 4,0 U)].

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-fc1008e9c51df1cd"></a>
#### 10. „Zrušit“: token pryč a sken nic nepřiřadí

**ID:** `SYMBOL-fc1008e9c51df1cd` · **Volání:** ř. 320 · **Callback:** `320–334` · **Skupina:** [`main.@group:1`](#symbol-f86040c839786219) · **Původní název:** `„Zrušit" ⇒ token pryč ⇒ sken nic nepřiřadí_2026_10_07`

**Příprava:** [`KorekceToken.zrusit`](../mobile/korekce.md#symbol-74025d1f34f35a4c) pro ID 999; potom import [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d) s dávkou 2 U bez ID návrhu.

**Požadovaný assert contract:** Zrušení vrátí `true`; token chybí; žádný klíč z `PendingNavrhKlice.vsechny` v prefs není; dávka `k3` nemá ID návrhu.

**Meze:** Párování se zde nevolá, jen import. Vazba: bez CALC karty (uložení a smazání tokenu v prefs, ne výpočet).

<a id="symbol-8700c31da296f5f4"></a>
#### 11. Token jídla s ID a časem není korekce

**ID:** `SYMBOL-8700c31da296f5f4` · **Volání:** ř. 341 · **Callback:** `341–348` · **Skupina:** [`main.@group:2`](#symbol-79b2dfe45539da4c) · **Původní název:** `token jídla (jen id + ts) není korekce_2026_10_07`

**Příprava:** Prefs s `pending_bolus_suggestion_id` 77 a `pending_bolus_suggestion_ts`.

**Požadovaný assert contract:** [`KorekceToken.nacti`](../mobile/korekce.md#symbol-f7c3b1b2b73a67f0) vrátí `null`.

**Meze:** Nad rámec uvedené aserce nic dalšího neověřuje. Vazba: bez CALC karty (uložení a smazání tokenu v prefs, ne výpočet).

<a id="symbol-4271de360c437bca"></a>
#### 12. Karta jídla přepíše ID po korekci a „Zrušit“ korekce ho nesmaže

**ID:** `SYMBOL-4271de360c437bca` · **Volání:** ř. 350 · **Callback:** `352–365` · **Skupina:** [`main.@group:2`](#symbol-79b2dfe45539da4c) · **Původní název:** `karta k jídlu přepíše id po korekci ⇒ token jídla; „Zrušit" korekce ho ⛔ nesmaže_2026_10_07`

**Příprava:** [`KorekceToken.ulozit`](../mobile/korekce.md#symbol-ddf181196e49a10d) pro 999; potom zápis ID 77 a času jako `MealInsightCard.potvrditNavrh`.

**Požadovaný assert contract:** Token korekce je `null`; zrušení pro 999 vrátí `false`; ID 77 a čas v prefs zůstávají.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (uložení a smazání tokenu v prefs, ne výpočet).

<a id="symbol-5bc2f31ed6a1e64a"></a>
#### 13. Import s ID jídla dál dá ID nejnovější nové rychlé dávce

**ID:** `SYMBOL-5bc2f31ed6a1e64a` · **Volání:** ř. 367 · **Callback:** `369–382` · **Skupina:** [`main.@group:2`](#symbol-79b2dfe45539da4c) · **Původní název:** `F1 import s id jídla: dál NEJNOVĚJŠÍ nová rychlá dávka skenu_2026_10_07`

**Příprava:** Vlastní databáze v paměti; import dávek 2 U (−20 min) a 6 U (+5 min) s `pendingSuggestionId` 77.

**Požadovaný assert contract:** Dávka `novejsi` má ID návrhu 77, dávka `starsi` žádné.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-08d8b5c93434613e"></a>
#### 14. Přepnutí účtu smaže klíče návrhu korekce

**ID:** `SYMBOL-08d8b5c93434613e` · **Volání:** ř. 386 · **Callback:** `386–402` · **Původní název:** `přepnutí účtu ⇒ pending_* (korekce) smazán_2026_10_07`

**Příprava:** Uložený token 999; brána `_Brana` jako `PizzaEffectReminderService.gatewayOverride` (vrácena v `addTearDown`); [`AccountSwitchCleanup.smazOsobniNastaveni`](../mobile/mobilni-ochrany-r1-md.md#symbol-05312519c4234d7e) s `_TrezorVPameti`.

**Požadovaný assert contract:** Před úklidem token existuje; po úklidu v prefs není žádný klíč z `PendingNavrhKlice.vsechny`.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: bez CALC karty (uložení a smazání tokenu v prefs, ne výpočet).

<a id="symbol-9d0150227327845c"></a>
#### 15. Okno: hranice −2 min a +10 min včetně

**ID:** `SYMBOL-9d0150227327845c` · **Volání:** ř. 404 · **Callback:** `404–413` · **Původní název:** `okno: hranice −2 min a +10 min včetně_2026_10_07`

**Příprava:** `_token` a [`KorekceToken.vOkne`](../mobile/korekce.md#symbol-c840ce27d201016b).

**Požadovaný assert contract:** Přesně −2 min a +10 min jsou v okně; −2 min 1 s a +10 min 1 s nejsou.

**Meze:** Nad rámec uvedených asercí nic dalšího neověřuje. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

<a id="symbol-81786f0b0c8db161"></a>
#### 16. Ťuknutí zavře stránku, ukáže „Zapamatováno“ a neotevře ruční zápis

**ID:** `SYMBOL-81786f0b0c8db161` · **Volání:** ř. 479 · **Callback:** `481–550` · **Skupina:** [`main.@group:3`](#symbol-99ad11ac2f4a31e8) · **Původní název:** `ťuknutí ⇒ stránka se zavře, hláška „Zapamatováno", ⛔ ruční zápis; „Zrušit" ⇒ token pryč_2026_10_07`

**Příprava:** Cubit s korekcí 0,7 U; `GoRouter` s kořenem „domov“, podstránkou korekce a trasou `insulin-entry`; otevření korekce, klepnutí na `korekce_prijmout`, `dobeh`; potom klepnutí na `korekce_zapamatovano_zrusit`.

**Požadovaný assert contract:** Po klepnutí: text „rucni zapis“ není, „domov“ je, widget `korekce_zapamatovano` a text „Zapamatováno“ jsou jednou; token má ID 999 a `PendingNavrhKlice.druh` je `kDruhKorekce`. Po zrušení token chybí a `PendingNavrhKlice.id` také.

**Meze:** Vlastní potvrzení serveru je atrapa bez výsledku; jeho volání se nekontroluje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-2acef3a0e6284ead"></a>
#### `_MockBolusApi`

**ID:** `SYMBOL-2acef3a0e6284ead` · **Umístění:** `45` · **Role:** třída na oko

Atrapa `BolusCalculatorApiClient` z mocktail bez vlastních členů. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu přímo nepoužívá; používají ho registrace [`main.@group:3`](#symbol-99ad11ac2f4a31e8), [`main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3).

<a id="symbol-4e573b0c890a9f0a"></a>
#### `_TrezorVPameti`

**ID:** `SYMBOL-4e573b0c890a9f0a` · **Umístění:** `47–77` · **Role:** třída na oko

Úložiště `FlutterSecureStorage` nad mapou `data`; implementuje jen `read` a `delete`, ostatní volání padají přes `noSuchMethod`. Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 14).

<a id="symbol-df0e419b6ed810ce"></a>
#### `_TrezorVPameti.read`

**ID:** `SYMBOL-df0e419b6ed810ce` · **Umístění:** `50–60` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-4e573b0c890a9f0a)

Vrátí hodnotu z `data` pro klíč.

<a id="symbol-88e055ea6cf5fa32"></a>
#### `_TrezorVPameti.delete`

**ID:** `SYMBOL-88e055ea6cf5fa32` · **Umístění:** `62–73` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-4e573b0c890a9f0a)

Odstraní klíč z `data`.

<a id="symbol-89ddf848a04083fe"></a>
#### `_TrezorVPameti.noSuchMethod`

**ID:** `SYMBOL-89ddf848a04083fe` · **Umístění:** `75–76` · **Role:** člen třídy · **Vlastník:** [`_TrezorVPameti`](#symbol-4e573b0c890a9f0a)

Předá volání `super.noSuchMethod` (neimplementované metody vyhodí chybu).

<a id="symbol-4cc75512c498cfce"></a>
#### `_Brana`

**ID:** `SYMBOL-4cc75512c498cfce` · **Umístění:** `79–99` · **Role:** třída na oko

Brána oznámení na oko (`NotificationGateway`) bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 14).

<a id="symbol-3d333833df165234"></a>
#### `_Brana.cancel`

**ID:** `SYMBOL-3d333833df165234` · **Umístění:** `80–81` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-4cc75512c498cfce)

Nedělá nic.

<a id="symbol-ee4e312d46196709"></a>
#### `_Brana.show`

**ID:** `SYMBOL-ee4e312d46196709` · **Umístění:** `83–84` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-4cc75512c498cfce)

Nedělá nic.

<a id="symbol-24f96566a9da9534"></a>
#### `_Brana.scheduleExact`

**ID:** `SYMBOL-24f96566a9da9534` · **Umístění:** `86–92` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-4cc75512c498cfce)

Vrátí `false` (nic nenaplánuje).

<a id="symbol-3e856293d0ff76d3"></a>
#### `_Brana.pendingAlarmIds`

**ID:** `SYMBOL-3e856293d0ff76d3` · **Umístění:** `94–95` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-4cc75512c498cfce)

Vrátí prázdnou množinu.

<a id="symbol-4ce4ead820de1089"></a>
#### `_Brana.noSuchMethod`

**ID:** `SYMBOL-4ce4ead820de1089` · **Umístění:** `97–98` · **Role:** člen třídy · **Vlastník:** [`_Brana`](#symbol-4cc75512c498cfce)

Předá volání `super.noSuchMethod`.

<a id="symbol-718c9bf27e9a5eba"></a>
#### `_korekceJson`

**ID:** `SYMBOL-718c9bf27e9a5eba` · **Umístění:** `101–146` · **Role:** pomocná definice

Odpověď `/korekce` jako v modulu B10: ID 999, dávka 0,7 U, korekce 2,2 U, odečet IOB −1,5 U, výpočet 0,7 U, cíl 5,8 mmol/l, ISF 1,0 mmol/l na 1 U, IOB 1,5 U, krok pera 1 U bez návrhu. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu přímo nepoužívá; používá ho registrace [`main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3).

<a id="symbol-27ac73102e8b266a"></a>
#### `_token`

**ID:** `SYMBOL-27ac73102e8b266a` · **Umístění:** `151` · **Role:** pomocná definice

Getter na úrovni souboru (registr ho vede jako funkci): nový [`KorekceToken`](../mobile/korekce.md#symbol-0f41ca26613f34d6) s ID 999 a ťuknutím `_t`. Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 15).

<a id="symbol-3256cb5fe6a30072"></a>
#### `_davka`

**ID:** `SYMBOL-3256cb5fe6a30072` · **Umístění:** `153–163` · **Role:** pomocná definice

Dávka z pera `min` minut po `_t` (zaokrouhleno na sekundy) s množstvím v U, klíčem idempotence a typem (výchozí `rapid`), inzulin Fiasp, zdroj `novopen6`, pero `PEN-1`. Podle výskytu jména ve zdroji ho používá 11 z 16 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 13).

<a id="symbol-f38656f3a6106f22"></a>
#### `main`

**ID:** `SYMBOL-f38656f3a6106f22` · **Umístění:** `165–552` · **Role:** registrační kořen

Lokální `void main()`: binding. Na nejvyšší úrovni registruje 3 skupiny a 2 případy. Volajícím je testovací framework.

<a id="symbol-f86040c839786219"></a>
#### `main.@group:1`

**ID:** `SYMBOL-f86040c839786219` · **Volání:** ř. 169 · **Umístění:** `169–335` · **Role:** registrační kořen

Skupina `U2-4: korekce ↔ dávka z pera (okno −2/+10 min)` obsahuje 10 případů (č. 1–10). Deklaruje `late` databázi, DAO, prefs a seznam odeslaných dvojic a lokální `sken` a `odkaz`.

<a id="symbol-a4b21dabc8fefc74"></a>
#### `main.@group:1.@setUp:1`

**ID:** `SYMBOL-a4b21dabc8fefc74` · **Volání:** ř. 175 · **Umístění:** `175–182` · **Role:** registrační kořen

Lifecycle skupiny 1: prázdné prefs, uložení tokenu korekce 999 s ťuknutím `_t`, databáze v paměti, DAO dávek a prázdný seznam odeslaných.

<a id="symbol-70c9ead952c4dcf1"></a>
#### `main.@group:1.@tearDown:1`

**ID:** `SYMBOL-70c9ead952c4dcf1` · **Volání:** ř. 184 · **Umístění:** `184` · **Role:** registrační kořen

Lifecycle skupiny 1: zavře databázi.

<a id="symbol-733318614b5d9f79"></a>
#### `main.@group:1.sken`

**ID:** `SYMBOL-733318614b5d9f79` · **Umístění:** `188–211` · **Dokumentační komentář:** ř. 186–187 · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-f86040c839786219)

Lokální asynchronní helper skupiny (dokumentační komentář ř. 186–187: sken jako v `pen_scan_helper.dart`, import bez tokenu a pak přiřazení). Načte token a sám požaduje, aby existoval (`expect`); importuje dávky přes [`importPenScanDoses`](../mobile/pen-sken-import.md#symbol-4e61bf57c167845d); zavolá [`priraditKorekciPoSkenu`](../mobile/korekce.md#symbol-585732a15c089c37) s novými dávkami, klíči prostřiků, časem `ted` a potvrzením, které přidá dvojici do `odeslano`; počká jeden mikrotik a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 9 z 16 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-4dd87276bf8227b4"></a>
#### `main.@group:1.odkaz`

**ID:** `SYMBOL-4dd87276bf8227b4` · **Umístění:** `213–214` · **Role:** pomocná definice · **Vlastník:** [`main.@group:1`](#symbol-f86040c839786219)

Lokální helper skupiny: ID návrhu dávky s daným klíčem idempotence (`findByIdempotencyKey`). Podle výskytu jména ve zdroji ho používá 10 z 16 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10).

<a id="symbol-79b2dfe45539da4c"></a>
#### `main.@group:2`

**ID:** `SYMBOL-79b2dfe45539da4c` · **Volání:** ř. 338 · **Umístění:** `338–383` · **Role:** registrační kořen

Skupina `U2-4 pojistka: token jídla beze změny` obsahuje 3 případy (č. 11–13).

<a id="symbol-4a6a79915616ff96"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-4a6a79915616ff96` · **Volání:** ř. 339 · **Umístění:** `339` · **Role:** registrační kořen

Lifecycle skupiny 2: prázdné počáteční hodnoty prefs.

<a id="symbol-99ad11ac2f4a31e8"></a>
#### `main.@group:3`

**ID:** `SYMBOL-99ad11ac2f4a31e8` · **Volání:** ř. 416 · **Umístění:** `416–551` · **Role:** registrační kořen

Skupina `U2-4: „Dám si" ⇒ zavřít + „Zapamatováno … Zrušit"` obsahuje 1 případ (č. 16). Deklaruje `late` databázi a atrapu a lokální `dobeh`.

<a id="symbol-c8331eafa00544e3"></a>
#### `main.@group:3.@setUp:1`

**ID:** `SYMBOL-c8331eafa00544e3` · **Volání:** ř. 420 · **Umístění:** `420–463` · **Role:** registrační kořen

Lifecycle skupiny 3: prázdné prefs, databáze, atrapa s předpisy `korekce` (`_korekceJson`) a `confirmSuggestion` (bez výsledku), registrace databáze a glykémie 8,0 mmol/l před 2 min.

<a id="symbol-10569809d58a4f95"></a>
#### `main.@group:3.@tearDown:1`

**ID:** `SYMBOL-10569809d58a4f95` · **Volání:** ř. 465 · **Umístění:** `465–468` · **Role:** registrační kořen

Lifecycle skupiny 3: reset `GetIt` a zavření databáze.

<a id="symbol-798a566448bbf487"></a>
#### `main.@group:3.dobeh`

**ID:** `SYMBOL-798a566448bbf487` · **Umístění:** `470–477` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-99ad11ac2f4a31e8)

Lokální helper skupiny: 6× za sebou 30 ms v `runAsync` a `pump` po 100 ms. Podle výskytu jména ve zdroji ho používá 1 z 16 případů modulu (č. 16).

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-8c06580c07a043b4"></a>`SYMBOL-8c06580c07a043b4` · 200–213 | `main.@group:2.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:2.@setUp:1`](#symbol-a07fd0bbf123df9d) | Bez vstupů; zachytí volání `api.suggest` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-747fb17437dfd97d"></a>`SYMBOL-747fb17437dfd97d` · 213–226 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-a07fd0bbf123df9d) | Asynchronně vrátí `BolusSuggestionResponse` bez dávky, s `confidence` `low`, chybějícím vstupem `meal_history` a platností 5 min. |
| <a id="symbol-49e62a63cd679306"></a>`SYMBOL-49e62a63cd679306` · 246 | `main.@group:2.pumpCard.@runAsync:1`, `runAsync` | [helper `main.@group:2.pumpCard`](#symbol-f16f1b841d40e084) | Načte návrh cubitu pro `mealId` (porce 1, 60 g). |
| <a id="symbol-6d0ad6c78bde12da"></a>`SYMBOL-6d0ad6c78bde12da` · 258 | `main.@group:2.pumpCard.@onConfirm:1`, pojmenovaný argument `onConfirm:` | [helper `main.@group:2.pumpCard`](#symbol-f16f1b841d40e084) | Prázdná akce. |
| <a id="symbol-a0101f9d2ac7d728"></a>`SYMBOL-a0101f9d2ac7d728` · 259 | `main.@group:2.pumpCard.@onCancel:1`, pojmenovaný argument `onCancel:` | [helper `main.@group:2.pumpCard`](#symbol-f16f1b841d40e084) | Prázdná akce. |
| <a id="symbol-3f36a7644b4e59fc"></a>`SYMBOL-3f36a7644b4e59fc` · 267 | `main.@group:2.pumpCard.@runAsync:2`, `runAsync` | [helper `main.@group:2.pumpCard`](#symbol-f16f1b841d40e084) | Počká 50 ms. |
| <a id="symbol-5e7fc51e50eceb1c"></a>`SYMBOL-5e7fc51e50eceb1c` · 55–111 | `_statsApi.@onRequest:1`, pojmenovaný argument `onRequest:` | [helper `_statsApi`](#symbol-fbb0405bdab79f3b) | Callback s logikou: podle konce cesty odmítne nebo vrátí odpověď (popis u helperu `_statsApi`). |
| <a id="symbol-0ecf54f851c10b82"></a>`SYMBOL-0ecf54f851c10b82` · 115 | `_statsApi.@when:1`, předpis `when` | [helper `_statsApi`](#symbol-fbb0405bdab79f3b) | Bez vstupů; zachytí čtení `api.dio`; odpověď `thenReturn` bez closure. |
| <a id="symbol-39d8447c7758dfd7"></a>`SYMBOL-39d8447c7758dfd7` · 178 | `_popisekTirTrendu.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [helper `_popisekTirTrendu`](#symbol-ebf048787f3973fb) | Widget je `InfoButton` s titulkem „TIR trend po dnech“. |
| <a id="symbol-f298f70552c1fdcd"></a>`SYMBOL-f298f70552c1fdcd` · 221 | `main.@group:2.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:2.@setUp:1`](#symbol-e96c99a26caa6f79) | Ignoruje vstup a asynchronně vrátí `KorekceOdpoved.fromJson(odpoved)`. |
| <a id="symbol-ea9ea8e9d01f5fe7"></a>`SYMBOL-ea9ea8e9d01f5fe7` · 257–268 | `main.@group:2.@test:1.@verify:1`, ověření `verify` | [případ 4.4 `main.@group:2.@test:1`](#symbol-62d8c0652f092402) | Zachytí `currentCgm`, `currentTrend`, `currentTrendRate` a `cgmFresh` volání `api.korekce`; ostatní argumenty `any`. |
| <a id="symbol-aa975a4146c457fd"></a>`SYMBOL-aa975a4146c457fd` · 355–366 | `main.@group:3.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:3.@setUp:1`](#symbol-edc96be6b23984a6) | Bez vstupů; zachytí volání `api.korekce` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-8772fc80005853e5"></a>`SYMBOL-8772fc80005853e5` · 367 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-edc96be6b23984a6) | Ignoruje vstup a asynchronně vrátí `KorekceOdpoved.fromJson(odpoved)`. |
| <a id="symbol-2421bb1777468dc5"></a>`SYMBOL-2421bb1777468dc5` · 329–342 | `main.@group:5.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:5.@setUp:1`](#symbol-39c66021ed73b2cc) | Bez vstupů; zachytí volání `api.suggest` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-ed4b45e86f46663b"></a>`SYMBOL-ed4b45e86f46663b` · 342–347 | `main.@group:5.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:5.@setUp:1`](#symbol-39c66021ed73b2cc) | Callback s logikou: zvýší `volaniSuggest`, uloží pojmenované argumenty do `posledniPozadavek` a vrátí `_navrh()`. |
| <a id="symbol-123c0d78506ae459"></a>`SYMBOL-123c0d78506ae459` · 365–372 | `main.@group:5.stubConfirm.@when:1`, předpis `when` | [helper `main.@group:5.stubConfirm`](#symbol-c3ceb6935f7329cd) | Bez vstupů; zachytí volání `api.confirmSuggestion` s `any` pro všechny pojmenované argumenty. |
| <a id="symbol-0070f192a79feb17"></a>`SYMBOL-0070f192a79feb17` · 372 | `main.@group:5.stubConfirm.@thenAnswer:1`, odpověď `thenAnswer` | [helper `main.@group:5.stubConfirm`](#symbol-c3ceb6935f7329cd) | Ignoruje vstup a vrátí zadaný `Future`. |
| <a id="symbol-e6770f5cfb3b33fa"></a>`SYMBOL-e6770f5cfb3b33fa` · 375–382 | `main.@group:5.cekejNaConfirm.@untilCalled:1`, čekání `untilCalled` | [helper `main.@group:5.cekejNaConfirm`](#symbol-b88d9e01f1cebd7c) | Bez vstupů; zachytí volání `api.confirmSuggestion` s `any` pro všechny pojmenované argumenty. |
| <a id="symbol-8342b4e4d5dd0d1d"></a>`SYMBOL-8342b4e4d5dd0d1d` · 397 | `main.@group:5.pumpCard.@onConfirm:1`, pojmenovaný argument `onConfirm:` | [helper `main.@group:5.pumpCard`](#symbol-7b9cad5f5a65c3fb) | Prázdná akce. |
| <a id="symbol-253aba32aa545eee"></a>`SYMBOL-253aba32aa545eee` · 398 | `main.@group:5.pumpCard.@onCancel:1`, pojmenovaný argument `onCancel:` | [helper `main.@group:5.pumpCard`](#symbol-7b9cad5f5a65c3fb) | Prázdná akce. |
| <a id="symbol-022f42e5d964843c"></a>`SYMBOL-022f42e5d964843c` · 462 | `main.@group:5.@testWidgets:1.@runAsync:1`, `runAsync` | [případ 5.18 `main.@group:5.@testWidgets:1`](#symbol-6358a728177b48cc) | Načte návrh (jídlo 1, porce 1, 30 g). |
| <a id="symbol-1b82ed8f3275e1cc"></a>`SYMBOL-1b82ed8f3275e1cc` · 627 | `main.@group:5.@testWidgets:2.@runAsync:1`, `runAsync` | [případ 5.22 `main.@group:5.@testWidgets:2`](#symbol-ba2b9db3a1cfc2a5) | Načte návrh (jídlo 1, porce 1, 30 g). |
| <a id="symbol-3d4bc050de19f422"></a>`SYMBOL-3d4bc050de19f422` · 685 | `main.@group:5.@test:6.@kartaPlati:1`, pojmenovaný argument `kartaPlati:` | [případ 5.24 `main.@group:5.@test:6`](#symbol-ca4544839266d6fa) | Vrátí lokální příznak `kartaOtevrena`. |
| <a id="symbol-9075b00c6ed1911b"></a>`SYMBOL-9075b00c6ed1911b` · 717 | `main.@group:5.@test:7.@kartaPlati:1`, pojmenovaný argument `kartaPlati:` | [případ 5.25 `main.@group:5.@test:7`](#symbol-ef9bf3ad8bada3b6) | Vrátí `true`. |
| <a id="symbol-5ca2fd30ba2f778f"></a>`SYMBOL-5ca2fd30ba2f778f` · 743 | `main.@group:5.@test:8.@kartaPlati:1`, pojmenovaný argument `kartaPlati:` | [případ 5.26 `main.@group:5.@test:8`](#symbol-e91d35eb98b82ae8) | Vrátí `true`. |
| <a id="symbol-762e4a4cea2d16cf"></a>`SYMBOL-762e4a4cea2d16cf` · 744 | `main.@group:5.@test:8.@nactiPrefs:1`, pojmenovaný argument `nactiPrefs:` | [případ 5.26 `main.@group:5.@test:8`](#symbol-e91d35eb98b82ae8) | Asynchronně vyhodí výjimku „prefs nedostupné“. |
| <a id="symbol-362badd8e4cce809"></a>`SYMBOL-362badd8e4cce809` · 764 | `main.@group:5.@testWidgets:3.@runAsync:1`, `runAsync` | [případ 5.27 `main.@group:5.@testWidgets:3`](#symbol-215306d8189472ca) | Načte návrh (jídlo 1, porce 1, 30 g). |
| <a id="symbol-5d98e7c0b2e5101e"></a>`SYMBOL-5d98e7c0b2e5101e` · 766–769 | `main.@group:5.@testWidgets:3.@runAsync:2`, `runAsync` | [případ 5.27 `main.@group:5.@testWidgets:3`](#symbol-215306d8189472ca) | Spustí `confirmDose` bez čekání a počká na volání `confirmSuggestion`. |
| <a id="symbol-69cd267779e27642"></a>`SYMBOL-69cd267779e27642` · 781 | `main.@group:5.@testWidgets:3.@byWidgetPredicate:1`, predikát `byWidgetPredicate` | [případ 5.27 `main.@group:5.@testWidgets:3`](#symbol-215306d8189472ca) | Widget je `PopScope` s `canPop` `false`. |
| <a id="symbol-65d5aa80cb3e1d93"></a>`SYMBOL-65d5aa80cb3e1d93` · 785–788 | `main.@group:5.@testWidgets:3.@runAsync:3`, `runAsync` | [případ 5.27 `main.@group:5.@testWidgets:3`](#symbol-215306d8189472ca) | Dokončí potvrzení a zavře cubit. |
| <a id="symbol-20a28d75d3855a30"></a>`SYMBOL-20a28d75d3855a30` · 117–130 | `main.@group:1.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:1.@setUp:1`](#symbol-55bf730b541ee095) | Bez vstupů; zachytí volání `api.suggest` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-e895f91724d1948b"></a>`SYMBOL-e895f91724d1948b` · 130 | `main.@group:1.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:1.@setUp:1`](#symbol-55bf730b541ee095) | Ignoruje vstup a asynchronně vrátí `BolusSuggestionResponse.fromJson(odpoved)`. |
| <a id="symbol-2e8ff55f89bc75cd"></a>`SYMBOL-2e8ff55f89bc75cd` · 172 | `main.@group:1.pumpCard.@runAsync:1`, `runAsync` | [helper `main.@group:1.pumpCard`](#symbol-44d71a917436af2a) | Načte návrh (jídlo 1, porce 1, 70 g). |
| <a id="symbol-5e93077e4970ee96"></a>`SYMBOL-5e93077e4970ee96` · 187 | `main.@group:1.pumpCard.@onConfirm:1`, pojmenovaný argument `onConfirm:` | [helper `main.@group:1.pumpCard`](#symbol-44d71a917436af2a) | Prázdná akce. |
| <a id="symbol-e9759295611a13c8"></a>`SYMBOL-e9759295611a13c8` · 188 | `main.@group:1.pumpCard.@onCancel:1`, pojmenovaný argument `onCancel:` | [helper `main.@group:1.pumpCard`](#symbol-44d71a917436af2a) | Prázdná akce. |
| <a id="symbol-35d89a26f956e5d7"></a>`SYMBOL-35d89a26f956e5d7` · 206 | `main.@group:1.barvaKarty.@map:1`, projekce `map` | [helper `main.@group:1.barvaKarty`](#symbol-4c390c2dfe8ee13c) | Vrátí `decoration` kontejneru. |
| <a id="symbol-973aa506c07127bb"></a>`SYMBOL-973aa506c07127bb` · 208 | `main.@group:1.barvaKarty.@firstWhere:1`, predikát `firstWhere` | [helper `main.@group:1.barvaKarty`](#symbol-4c390c2dfe8ee13c) | Dekorace má barvu. |
| <a id="symbol-2d21b53351292a8f"></a>`SYMBOL-2d21b53351292a8f` · 154–165 | `main.@setUp:1.@when:1`, předpis `when` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Bez vstupů; zachytí volání `api.korekce` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-0c14a011782bbc80"></a>`SYMBOL-0c14a011782bbc80` · 166 | `main.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Ignoruje vstup a asynchronně vrátí `KorekceOdpoved.fromJson(odpoved)`. |
| <a id="symbol-2b01013288930928"></a>`SYMBOL-2b01013288930928` · 167 | `main.@setUp:1.@when:2`, předpis `when` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Bez vstupů; zachytí `api.stropOdkryt` s `any` pro `suggestionId`. |
| <a id="symbol-ede3cdde2fee502e"></a>`SYMBOL-ede3cdde2fee502e` · 168 | `main.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Asynchronně nic nevrátí. |
| <a id="symbol-a49c896e5cc5aff3"></a>`SYMBOL-a49c896e5cc5aff3` · 176 | `main.@setUp:1.@when:3`, předpis `when` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Bez vstupů; zachytí `storage.read` s `any` pro klíč. |
| <a id="symbol-416ccec2da15f07f"></a>`SYMBOL-416ccec2da15f07f` · 177 | `main.@setUp:1.@thenAnswer:3`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Vrátí hodnotu z `trezor` pro pojmenovaný argument `key`. |
| <a id="symbol-20709fb450488cbc"></a>`SYMBOL-20709fb450488cbc` · 179 | `main.@setUp:1.@when:4`, předpis `when` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Bez vstupů; zachytí `storage.write` s `any` pro klíč a hodnotu. |
| <a id="symbol-4b8c040c545d330e"></a>`SYMBOL-4b8c040c545d330e` · 180–183 | `main.@setUp:1.@thenAnswer:4`, odpověď `thenAnswer` | [registrace `main.@setUp:1`](#symbol-dee7787662cb6a79) | Zapíše hodnotu z argumentů do `trezor`. |
| <a id="symbol-1d2e442706a1603a"></a>`SYMBOL-1d2e442706a1603a` · 228–230 | `main.pumpObsah.@runAsync:1`, `runAsync` | [helper `main.pumpObsah`](#symbol-5fa41cccef894fcd) | Počká 50 ms. |
| <a id="symbol-9324e9c52065eb67"></a>`SYMBOL-9324e9c52065eb67` · 275–288 | `main.@group:1.@testWidgets:3.@runAsync:1`, `runAsync` | [případ 7.3 `main.@group:1.@testWidgets:3`](#symbol-241307a18573669d) | Vloží záznam záchrany (tableta, 4 kusy, 15 g glukózy) s časem před 40 min. |
| <a id="symbol-a28dabda7fa98d61"></a>`SYMBOL-a28dabda7fa98d61` · 302–313 | `main.@group:1.@testWidgets:3.@verify:1`, ověření `verify` | [případ 7.3 `main.@group:1.@testWidgets:3`](#symbol-241307a18573669d) | Volání `api.korekce` s `currentCgm` 12,0 a `currentIob` 0,0; ostatní argumenty `any`. |
| <a id="symbol-7d5d842bf8dcd270"></a>`SYMBOL-7d5d842bf8dcd270` · 342 | `main.@group:2.@test:1.@slovoStropAbs:1`, pojmenovaný argument `slovoStropAbs:` | [případ 7.5 `main.@group:2.@test:1`](#symbol-4e3a7c453b3f6c6f) | Vrátí text „strop … U“ s hodnotou argumentu `cap`. |
| <a id="symbol-32f884864fab7359"></a>`SYMBOL-32f884864fab7359` · 382 | `main.@group:2.@test:2.@slovoStropAbs:1`, pojmenovaný argument `slovoStropAbs:` | [případ 7.6 `main.@group:2.@test:2`](#symbol-7cc83b8026d7c05b) | Vrátí text „strop … U“ s hodnotou argumentu `cap`. |
| <a id="symbol-afcde4eb5ce9303e"></a>`SYMBOL-afcde4eb5ce9303e` · 404–406 | `main.@group:2.@testWidgets:1.@runAsync:1`, `runAsync` | [případ 7.7 `main.@group:2.@testWidgets:1`](#symbol-d2dd9d8dbebd3b8d) | Počká 20 ms. |
| <a id="symbol-5f71aa126acaf707"></a>`SYMBOL-5f71aa126acaf707` · 206 | `main.@group:1.sken.@potvrdit:1`, pojmenovaný argument `potvrdit:` | [helper `main.@group:1.sken`](#symbol-733318614b5d9f79) | Asynchronně přidá dvojici (ID návrhu, U) do `odeslano`. |
| <a id="symbol-64104e11561b2883"></a>`SYMBOL-64104e11561b2883` · 393 | `main.@test:1.@addTearDown:1`, úklid `addTearDown` | [případ 8.14 `main.@test:1`](#symbol-08d8b5c93434613e) | Vrátí `PizzaEffectReminderService.gatewayOverride` na `null`. |
| <a id="symbol-a4bd64c94e8ce047"></a>`SYMBOL-a4bd64c94e8ce047` · 425–436 | `main.@group:3.@setUp:1.@when:1`, předpis `when` | [registrace `main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3) | Bez vstupů; zachytí volání `api.korekce` s `any` pro všechny pojmenované argumenty pro předpis mocku. |
| <a id="symbol-a2cf2cc061fb1d9e"></a>`SYMBOL-a2cf2cc061fb1d9e` · 437 | `main.@group:3.@setUp:1.@thenAnswer:1`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3) | Ignoruje vstup a asynchronně vrátí `KorekceOdpoved.fromJson(_korekceJson())`. |
| <a id="symbol-b6865646512506fc"></a>`SYMBOL-b6865646512506fc` · 439–446 | `main.@group:3.@setUp:1.@when:2`, předpis `when` | [registrace `main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3) | Bez vstupů; zachytí volání `api.confirmSuggestion` s `any` pro všechny pojmenované argumenty. |
| <a id="symbol-c876a4d4890a5d4a"></a>`SYMBOL-c876a4d4890a5d4a` · 447 | `main.@group:3.@setUp:1.@thenAnswer:2`, odpověď `thenAnswer` | [registrace `main.@group:3.@setUp:1`](#symbol-c8331eafa00544e3) | Asynchronně nic nevrátí. |
| <a id="symbol-2fe6d6968624597b"></a>`SYMBOL-2fe6d6968624597b` · 473 | `main.@group:3.dobeh.@runAsync:1`, `runAsync` | [helper `main.@group:3.dobeh`](#symbol-798a566448bbf487) | Počká 30 ms. |
| <a id="symbol-33202bba152ef46c"></a>`SYMBOL-33202bba152ef46c` · 492 | `main.@group:3.@testWidgets:1.@builder:1`, pojmenovaný argument `builder:` | [případ 8.16 `main.@group:3.@testWidgets:1`](#symbol-81786f0b0c8db161) | Kořenová trasa: `Scaffold` s textem „domov“. |
| <a id="symbol-465e73463ff14370"></a>`SYMBOL-465e73463ff14370` · 497–502 | `main.@group:3.@testWidgets:1.@builder:2`, pojmenovaný argument `builder:` | [případ 8.16 `main.@group:3.@testWidgets:1`](#symbol-81786f0b0c8db161) | Trasa korekce: `KorekceObsah` s cubitem testu. |
| <a id="symbol-5c1f4968b5590b11"></a>`SYMBOL-5c1f4968b5590b11` · 509 | `main.@group:3.@testWidgets:1.@builder:3`, pojmenovaný argument `builder:` | [případ 8.16 `main.@group:3.@testWidgets:1`](#symbol-81786f0b0c8db161) | Trasa `insulin-entry`: `Scaffold` s textem „rucni zapis“. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Slova z názvů jako „nikdy“ (modul 2), „nikde“ (modul 6) nebo „hlavní obrazovce“ (modul 4) popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Soubory `karta_davky_tlacitko_rozpisu_u6_f2_2026_10_13_test.dart` a `korekce_opr1_2026_10_02_test.dart` mají jiný SHA než zmrazený pin 23. 10. a část jejich identit má posunutý rozsah; zmrazený rozsah je u nich uveden jako historie. Soubory `insulin_statistics_tir_popisek_test.dart`, `kalkulacka_korekce_b10_2026_10_02_test.dart` a `kalkulacka_vstupy_2026_09_25_test.dart` mají také jiný SHA, rozsahy všech jejich identit se ale shodují. U lokálních funkcí s dokumentačním komentářem uvnitř skupiny (`main.@group:1.sken` v `korekce_parovani_pero_u2_4_2026_10_07_test.dart`, `main.@group:1.barvaKarty` a `main.@group:1.barvaPopredi` v `karta_davky_tlacitko_rozpisu_u6_f2_2026_10_13_test.dart`) začíná rozsah řádkem definice jako v registru; dokumentační komentář nad nimi je uveden zvlášť. Přiřazení všech 262 existujících identit k případům, pomocným definicím, registraci a vnořeným closure zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh flutter test, import aplikace do nástroje, databázi mimo test, HTTP klienta ani zařízení. Dart soubory jsem rozebral vlastním statickým výčtem tokenů, ne Dart SDK. Produkční soubory (kalkulačka a její cubit, karta návrhu, stránka korekce, token korekce, import skenu pera, rychlé přidání, karta potraviny, stránka statistik, motiv a palety, úklid při přepnutí účtu), soubory ARB a testový helper `test/helpers/mock_sync_service.dart` se zde nečetly; odkazy vedou na přijaté reference produkčního kódu. Hodnoty produkčních konstant (počet akcentů, klíče prefs, texty ARB) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
