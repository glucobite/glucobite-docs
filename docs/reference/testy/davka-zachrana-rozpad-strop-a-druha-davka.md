# Testy dávky: záchranné sacharidy, rozpad, stropy a druhá dávka

**Vlastník oblasti:** vývoj / testy záznamu záchranných sacharidů v gramech, rozpadu historické dávky, škálování a stropu druhé dávky, stropů 30 U, 40 % TDD a aktivního inzulinu, zápisu jídla se smazanou položkou, textů karty dávky, upozornění při korekci a historie jídla O50 až O54.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_rescue_carbs_2026_08.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_rescue_carbs_2026_08.py` | `d46ba2f1b366d50d2a4cb31c9fec9830ae32b92f16620c271124636af21c80b3` | 530 |
| `backend/tests/test_rozpad_davky_2026_10_02.py` | `6f53319398c88d8e6c4751575fb81c9f056fce1e5c4a9a4eefa9f0b4affe9790` | 319 |
| `backend/tests/test_second_dose_portion_2026_09.py` | `50b300262656c46e5b0356f303c21820ecd00e75db1be73da672b4bb3517dbdd` | 361 |
| `backend/tests/test_strop_davky_30u_2026_10_02.py` | `8ae0839829e6ea9c295ef7ed2be0126f5e57e65bf21c3d97fa94d3d0b12500de` | 455 |
| `backend/tests/test_u2_f1_2_smazane_jidlo_2026_10_07.py` | `bbc6c9c11ff86bf385a483e4866a6f79c36dfacc4cd14bbe715eb8d2a39a8986` | 351 |
| `backend/tests/test_u6_6_texty_karty_davky_2026_10_13.py` | `40f8a5b4f9077396f96e118932586a4217702df167089e509b100e1855e401b0` | 203 |
| `backend/tests/test_upozorneni_korekce_2026_10_02.py` | `e902c9444c402bde2349ac3c45f62f1a27735f1221baf60ebebabf7e06831616` | 195 |
| `backend/tests/test_v2c_z_historie_jidla_o50_o54_2026_09_25.py` | `dfec302d9b23f2e2ea0c90656383a2752f6b4a711193b6c07c6f2dc7931104c1` | 478 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: golden sada](davka-bolus-golden.md) · [Dávka](../../medicina/davka.md) · [Druhá dávka](../../medicina/druha-davka.md) · [Rozpad historické dávky](../../medicina/rozpad-historicke-davky.md) · [Hodnocení jídla](../../medicina/hodnoceni-jidla.md) · [Záchranné sacharidy](../../medicina/zachranne-sacharidy.md)

Osm serverových testových modulů navazuje na [golden sadu bolusové kalkulačky](davka-bolus-golden.md). Hlídají záznam léčby hypoglykemie v gramech a jeho cestu do reportu, datasetu a synchronizace, rozpad první dávky v historii jídel a nový základ „Z historie“ nanečisto, škálování druhé (pizza) dávky s porcí, tvrdý strop dávky 30 U, upozornění nad 40 % TDD a strop aktivního inzulinu G2, přijetí záznamu jídla se smazanou vlastní položkou katalogu, vykání a diakritiku textů karty dávky, informační upozornění N1 až N3 při korekci a pravidla historie jídla O50, O51, O53 a O54. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 253 evidovaných identit: 122 terminálních test cases, 111 vlastních pomocných definic, 8 registračních kořenů (osm pytest modulů jako celek) a 12 vnořených callbacků (8 v případech, 4 v pomocných definicích). Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Dávky, části dávky, IOB a TDD jsou v jednotkách inzulinu U (TDD v U/den), glykemie, nadir a korekční cíl v mmol/l, ISF v mmol/l/U, ICR v g/U, sacharidy a porce v g, TIR v % a časy v minutách nebo hodinách. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani pojistek tato stránka nemění ani nehodnotí. Případy bez medicínské hodnoty (schémata, texty, zápis záznamu) to uvádějí větou „Bez vazby na CALC“.

- [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md) — přednost údajů a gramáž záznamu léčby hypo.
- [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne) — množství, původ gramáže a části dne v reportu.
- [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md#calc-report-rescue-rebound--vysoký-bod-po-rescue) — vysoký bod po rescue.
- [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md#calc-report-rescue-scatter--množství-a-doba-od-rescue-do-zotavení) — osa množství a doba od rescue do zotavení.
- [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md) — rozpad skutečné první dávky na jídlo, korekci, IOB a trend.
- [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md) — nový základ historie nanečisto.
- [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md) — detekce druhého vzestupu a údaj o druhé dávce včetně přepočtu na porci.
- [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — převod porce a normalizace historických prvních dávek.
- [CALC-DAVKA](../../medicina/davka.md) — složky doporučené dávky k jídlu.
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka a trend.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — ochrany G2 a G_abs a upozornění na 40 % TDD.
- [CALC-ICR](../../medicina/isf.md) — dávka ze sacharidů podle ICR.
- [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings) — informační rady N1 až N3 ke korekci.
- [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) — úspěch jídelního protokolu, TIR a stav „nelze posoudit“.
- [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — preferovaný zdroj a příznaky kvality CGM.
- [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md) — pokrytí okna daty CGM.
- [CALC-IOB](../../medicina/iob.md) — model aktivního inzulinu a IOB v čase.

Komentáře a docstringy testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu.

## Modul 1: `test_rescue_carbs_2026_08.py`

**Zdroj:** `backend/tests/test_rescue_carbs_2026_08.py`

Serverový modul ze srpna 2026 hlídá záznam léčby hypoglykemie v gramech po migraci 0071: doménu gramáže ([`legacy_grams`](../backend/rescue-carbs-kontrakty.md#symbol-4fab1e0429bb4ae9), [`legacy_carb_type`](../backend/rescue-carbs-kontrakty.md#symbol-ffe81d5744286f57), [`is_estimate`](../backend/rescue-carbs-kontrakty.md#symbol-9c99c38abf3ff86f), [`normalize_carb_type`](../backend/rescue-carbs-kontrakty.md#symbol-dac87ad965472d9b) a výchozí návrhy `DEFAULT_RESCUE_ITEMS` ze `services.rescue_carbs`), pořadí důvěry při dopočtu v routeru ([`_resolve_carbs`](../backend/lecba-hypo.md#symbol-e24dc207fa64ebc3), [`_clean_unit_type`](../backend/lecba-hypo.md#symbol-a19b990b68b46c46)), sekci reportu ([`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91), [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d) a konstantu `RESCUE_GRAMS_PER_UNIT`), řádky de-identifikovaného datasetu (`_rescue_rows` ze `services.deid_dataset`, bez přijaté kotvy) a sekvenční kurzor synchronizace. Gramy sacharidů jsou v g, glykemie v mmol/l a časy v minutách od `BASE` (5. 8. 2026 00:00 UTC, podle komentáře 02:00 v Praze). Konstanta `BASE` (ř. 63) nemá vlastní identitu. Žádný případ nežádá fixture z `conftest.py`. Modul přepisuje `setup_schema` vlastní náhradou a docstring doporučuje běh s `--noconftest`. Nemá asynchronní testy; korutiny spouští helper `_run` přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-0f8402186b82fcb2"></a>
#### 1. Konverzní faktor je na jednom místě

**ID:** `SYMBOL-0f8402186b82fcb2` · **Funkce:** `126–140` · **Původní název:** `test_konverzni_faktor_je_na_jednom_miste`

**Příprava:** Bez vstupních dat; test čte konstanty a jako text soubor migrace `migrations/versions/0071_rescue_carbs_grams.py`.

**Požadovaný assert contract:** `LEGACY_GRAMS_PER_UNIT["kostky"]` a `LEGACY_GRAMS_PER_UNIT["lzicky"]` se rovnají `RESCUE_GRAMS_PER_UNIT` a text migrace obsahuje řetězec `LEGACY_GRAMS_PER_UNIT = ` s tímtéž číslem.

**Meze:** Hodnotu faktoru test neuvádí; z dalších případů vyplývá 5 g na jednotku (2 kostky = 10,0 g). Shodu v migraci ověřuje jen výskytem řetězce, migraci nespouští. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-a9891f97a66f81c6"></a>
#### 2. Dopočet gramů ze staré jednotky

**ID:** `SYMBOL-a9891f97a66f81c6` · **Funkce:** `148–149` · **Dekorátory:** ř. 143–147 · **Původní název:** `test_legacy_grams_dopocet`

**Příprava:** Parametrizace `unit, amount, expected` (ř. 143–147): kostky 2,0 → 10,0 g, lžičky 1,5 → 7,5 g, kostky 0,5 → 2,5 g.

**Požadovaný assert contract:** [`legacy_grams`](../backend/rescue-carbs-kontrakty.md#symbol-4fab1e0429bb4ae9)`(unit, amount)` se rovná `expected` přesnou rovností.

**Meze:** Tři parametrizované běhy jedné funkce. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-a40f2bec27fba9ac"></a>
#### 3. Bez jednotky, bez množství nebo s neznámou jednotkou se gramy nedomýšlejí

**ID:** `SYMBOL-a40f2bec27fba9ac` · **Funkce:** `157–159` · **Dekorátory:** ř. 152–156 · **Původní název:** `test_legacy_grams_nedomysli`

**Příprava:** Parametrizace `unit, amount` (ř. 152–156): bez jednotky (`None`, 2,0), bez množství (`"kostky"`, `None`) a jednotka `"tableta"`, kterou starší tabulka nezná.

**Požadovaný assert contract:** [`legacy_grams`](../backend/rescue-carbs-kontrakty.md#symbol-4fab1e0429bb4ae9) vrací `None`.

**Meze:** Tři parametrizované běhy. Docstring „prázdno je lepší než vymyšlené číslo“ je záměr autora testu. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-3f297839b47a22ed"></a>
#### 4. Typ cukru staré jednotky se nevydává za glukózu

**ID:** `SYMBOL-3f297839b47a22ed` · **Funkce:** `162–167` · **Původní název:** `test_legacy_carb_type_nepredstira_glukozu`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** [`legacy_carb_type`](../backend/rescue-carbs-kontrakty.md#symbol-ffe81d5744286f57)`("kostky")` je `CARB_TYPE_SUCROSE`, `legacy_carb_type("lzicky")` je `CARB_TYPE_MIXED` a `legacy_carb_type("tableta")` je `None`.

**Meze:** Docstring zdůvodňuje rozdíl rychlosti nástupu glukózy a sacharózy; to je tvrzení autora testu, test ho nehodnotí. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-02f37518ce283454"></a>
#### 5. Neznámý původ gramáže je odhad

**ID:** `SYMBOL-02f37518ce283454` · **Funkce:** `170–175` · **Původní název:** `test_is_estimate_neznamy_puvod_je_odhad`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** [`is_estimate`](../backend/rescue-carbs-kontrakty.md#symbol-9c99c38abf3ff86f) vrací `False` jen pro `CARBS_SOURCE_DECLARED`; pro `CARBS_SOURCE_CATALOG`, `CARBS_SOURCE_ESTIMATED` i `None` vrací `True`.

**Meze:** Jen čtyři vyjmenované hodnoty původu. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-8876cc09d537f0c0"></a>
#### 6. Neznámý typ cukru se převede na „other“, ne na výjimku

**ID:** `SYMBOL-8876cc09d537f0c0` · **Funkce:** `178–184` · **Původní název:** `test_normalize_carb_type_je_fail_open`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** [`normalize_carb_type`](../backend/rescue-carbs-kontrakty.md#symbol-dac87ad965472d9b)`("GLUCOSE")` je `CARB_TYPE_GLUCOSE`, `normalize_carb_type("neco_noveho")` je `"other"`, řetězec dvou mezer i `None` dávají `None`.

**Meze:** Výjimku test výslovně nechytá; projevila by se pádem testu. Docstring uvádí důvod: novější APK nesmí přijít o záznam. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-ddd05dbca6573704"></a>
#### 7. Předvyplněné návrhy mají doloženou gramáž, nebo žádnou

**ID:** `SYMBOL-ddd05dbca6573704` · **Funkce:** `187–209` · **Původní název:** `test_predvyplnene_navrhy_jsou_bud_dolozene_nebo_povinny_vstup`

**Příprava:** Čte seznam `DEFAULT_RESCUE_ITEMS`.

**Požadovaný assert contract:** Klíče `key` návrhů jsou jedinečné. U každé položky je `grams_verified` `False`, `carb_type` patří do množiny `glucose`, `sucrose`, `mixed`, `other` a `note` je neprázdná; je-li `grams_per_unit` vyplněné, rovná se `RESCUE_GRAMS_PER_UNIT`. Položky s typem `CARB_TYPE_GLUCOSE` mají `grams_per_unit` `None`.

**Meze:** Docstring odvozuje faktor z pravidla ADA 15-15; počet ani obsah položek test nevyjmenovává. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-1e4a03a72cc0fe87"></a>
#### 8. Stará pseudojednotka se uloží a gramáž je odhad

**ID:** `SYMBOL-1e4a03a72cc0fe87` · **Funkce:** `216–230` · **Původní název:** `test_stara_pseudojednotka_se_ulozi_a_dostane_ODHAD`

**Příprava:** [`_resolve_carbs`](../backend/lecba-hypo.md#symbol-e24dc207fa64ebc3) bez katalogové položky: 2,0 „kostky“, bez explicitních gramů a typu.

**Požadovaný assert contract:** Vrátí 10,0 g, původ `CARBS_SOURCE_ESTIMATED` (`is_estimate` je `True`), typ `CARB_TYPE_SUCROSE` a popisek `"kostky"` beze změny.

**Meze:** Volá přímo funkci routeru, ne endpoint ani DB. Docstring mluví o zpětné kompatibilitě se starým APK. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-c572cf86b2c7fe0b"></a>
#### 9. Neověřená gramáž katalogové položky je odhad

**ID:** `SYMBOL-c572cf86b2c7fe0b` · **Funkce:** `233–243` · **Původní název:** `test_katalogova_polozka_neoverena_gramaz_je_odhad`

**Příprava:** Položka z `_item` se 4,0 g na jednotku a `grams_verified=False`, množství 3,0, bez `unit_type` a bez explicitních hodnot.

**Požadovaný assert contract:** Vrátí 12,0 g, původ `CARBS_SOURCE_CATALOG` (odhad), typ `CARB_TYPE_SUCROSE` (výchozí z `_item`) a popisek `"kostka"` ze snímku položky.

**Meze:** Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-23847cb3dc350710"></a>
#### 10. Ověřená gramáž katalogové položky je deklarovaná

**ID:** `SYMBOL-23847cb3dc350710` · **Funkce:** `246–256` · **Původní název:** `test_katalogova_polozka_overena_gramaz_je_declared`

**Příprava:** Položka `glucose_tablet` („tableta“) se 3,0 g na jednotku, `grams_verified=True` a typem glukóza; množství 4,0.

**Požadovaný assert contract:** Vrátí 12,0 g a původ `CARBS_SOURCE_DECLARED`; `is_estimate` je `False`.

**Meze:** Typ a popisek se v tomto případu nekontrolují. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-9a1fcbf47f05c46e"></a>
#### 11. Gramy zadané uživatelem mají přednost před katalogem

**ID:** `SYMBOL-9a1fcbf47f05c46e` · **Funkce:** `259–267` · **Původní název:** `test_gramy_primo_od_uzivatele_prebijou_i_katalog`

**Příprava:** Položka s 5,0 g na jednotku (neověřená), množství 2,0, explicitně 17,0 g a typ `"glucose"`.

**Požadovaný assert contract:** Vrátí 17,0 g (komentář: ne 2 × 5 = 10) a původ `CARBS_SOURCE_DECLARED`.

**Meze:** Výsledný typ a popisek se nekontrolují. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-55dc6b0e6bbde153"></a>
#### 12. Položka bez gramáže nevede k vymyšleným gramům

**ID:** `SYMBOL-55dc6b0e6bbde153` · **Funkce:** `270–282` · **Původní název:** `test_polozka_bez_gramaze_nedomysli_gramy`

**Příprava:** Položka `glucose_tablet` („tableta“) s `grams_per_unit=None` a typem glukóza, množství 3,0.

**Požadovaný assert contract:** Gramy i původ jsou `None`, typ je `CARB_TYPE_GLUCOSE` a popisek `"tableta"`.

**Meze:** Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-0c9bd643cf447c20"></a>
#### 13. Záznam bez jakéhokoli údaje projde

**ID:** `SYMBOL-0c9bd643cf447c20` · **Funkce:** `285–291` · **Původní název:** `test_zaznam_jen_tak_projde_bez_ceho_koli`

**Příprava:** Položka, množství, jednotka, gramy i typ jsou `None`.

**Požadovaný assert contract:** Vrátí čtveřici `(None, None, None, None)` bez výjimky.

**Meze:** Testuje jen funkci routeru, ne validaci schématu požadavku. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-80b8b67a3692595e"></a>
#### 14. Popisek jednotky se očistí a zkrátí

**ID:** `SYMBOL-80b8b67a3692595e` · **Funkce:** `294–300` · **Původní název:** `test_popisek_jednotky_se_sanitizuje_a_orizne`

**Příprava:** Čtyři volání [`_clean_unit_type`](../backend/lecba-hypo.md#symbol-a19b990b68b46c46).

**Požadovaný assert contract:** `<b>kostka</b>` dá `"kostka"`, 50 znaků `x` se zkrátí na 20 (komentář: `String(20)`), řetězec mezer i `None` dají `None`.

**Meze:** Bez vazby na CALC: sanitizace popisku pro HTML report bez medicínské hodnoty.

<a id="symbol-76daafbd63a8ce06"></a>
#### 15. Historie bez gramů dostane v reportu odhad

**ID:** `SYMBOL-76daafbd63a8ce06` · **Funkce:** `307–316` · **Původní název:** `test_report_historie_dostane_gramy_oznacene_jako_odhad`

**Příprava:** Jedna událost `_ev(60)` s 2,0 „kostky“ bez `carbs_grams`; [`_build_rescue_section`](../backend/report-rescue.md#symbol-f1643edb906c6a91) nad `FakeDb` se dvěma výsledky (řádky a prázdný seznam), uživatel 1, okno 0 až 1440 min, bez CGM.

**Požadovaný assert contract:** První událost má `grams_est` 10,0 g a `grams_is_estimate` `True`; `n_estimated` je 1 a `all_estimated` `True`.

**Meze:** Význam druhého, prázdného výsledku DB test nepopisuje. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-001c97082bab8e02"></a>
#### 16. Nová položka projde reportem jako neodhad i s typem cukru

**ID:** `SYMBOL-001c97082bab8e02` · **Funkce:** `319–343` · **Původní název:** `test_report_nova_polozka_end_to_end`

**Příprava:** Dvě události: v 60. min 4,0 „tableta“ s 12,0 g, deklarovaný původ, glukóza; v 300. min 2,0 „kostky“ s 10,0 g, odhad, sacharóza.

**Požadovaný assert contract:** `count` 2, `n_with_grams` 2, `total_g_est` 22,0 g, `avg_g_est` 11,0 g, `n_estimated` 1, `all_estimated` `False` a `carb_type_counts` `{"glucose": 1, "sucrose": 1}`. První událost má 12,0 g, `grams_is_estimate` `False`, popisek typu `"glukóza"` a deklarovaný původ; druhá 10,0 g, odhad a `"sacharóza"`.

**Meze:** Název mluví o cestě „end to end“, test ale volá jen sestavení sekce reportu nad atrapou DB, ne zápis přes router ani dataset. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne), [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-e5206855714adf68"></a>
#### 17. Gramy v reportu mají přednost před počtem kusů

**ID:** `SYMBOL-e5206855714adf68` · **Funkce:** `346–357` · **Původní název:** `test_report_gramy_prebijou_pocet_kusu`

**Příprava:** Dvě události po 1,0 kusu: „bonbon“ s 1,0 g (deklarováno, glukóza) a „kostky“ s 5,0 g (odhad, sacharóza).

**Požadovaný assert contract:** `total_units` je 2,0 (počet kusů) a `total_g_est` 6,0 g.

**Meze:** Docstring porovnává s 10 g, které by vyšly z kusů; test hlídá jen oba součty. Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne).

<a id="symbol-0b3334772cda0df3"></a>
#### 18. Událost bez gramáže nezkreslí součet

**ID:** `SYMBOL-0b3334772cda0df3` · **Funkce:** `360–371` · **Původní název:** `test_report_udalost_bez_gramaze_nekazi_soucet`

**Příprava:** Událost v 60. min bez množství a jednotky a událost ve 120. min s 2,0 „kostky“ a 10,0 g (odhad).

**Požadovaný assert contract:** `count` 2, `n_with_grams` 1, `total_g_est` 10,0 g, `avg_g_est` 10,0 g (komentář: dělí se počtem událostí s gramáží) a první událost má `grams_est` `None`.

**Meze:** Vazba: [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne).

<a id="symbol-98fb9c2ceed8d50d"></a>
#### 19. Rebound a CGM před podáním se gramovou změnou nemění

**ID:** `SYMBOL-98fb9c2ceed8d50d` · **Funkce:** `374–384` · **Původní název:** `test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`

**Příprava:** Událost v 60. min (2,0 „kostky“, 10,0 g) a CGM 3,4 mmol/l v 55. min a 12,0 mmol/l v 90. min.

**Požadovaný assert contract:** Událost má `cgm_before` 3,4 mmol/l a `rebound` `True`; `rebound_rate_pct` je 100,0 % a `time_of_day` je `{"noc": 1, "rano": 0, "odpoledne": 0, "vecer": 0}`.

**Meze:** Regresní pojistka podle docstringu; prahy reboundu a hranice částí dne test neuvádí. Vazba: [CALC-REPORT-RESCUE-REBOUND](../../technika/report-rescue.md#calc-report-rescue-rebound--vysoký-bod-po-rescue), [CALC-REPORT-RESCUE-SUMMARY](../../technika/report-rescue.md#calc-report-rescue-summary--množství-původ-a-části-dne).

<a id="symbol-d0cd53bdc6effeef"></a>
#### 20. Osa efektivity je v gramech, když gramáž zná u všech bodů

**ID:** `SYMBOL-d0cd53bdc6effeef` · **Funkce:** `408–418` · **Původní název:** `test_efficacy_osa_v_gramech_kdyz_je_zna_kazdy_bod`

**Příprava:** Tři epizody z `_hypo` (zpoždění rescue 5 min, zotavení 35, 25 a 30 min): 1,0 „bonbon“ s 1,0 g glukózy, 3,0 „kostky“ s 15,0 g a 2,0 „kostky“ s 10,0 g sacharózy.

**Požadovaný assert contract:** [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d) vrátí `x_unit` `"g"`, hodnoty `x` bodů `[1.0, 15.0, 10.0]`, `x_max` 15,0 g a klíče `bucket_avgs` jsou podmnožinou `<5 g`, `5-10 g`, `10-20 g` a `>20 g`.

**Meze:** Průměry v kbelících se nekontrolují. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md#calc-report-rescue-scatter--množství-a-doba-od-rescue-do-zotavení).

<a id="symbol-780acf2447f5a75a"></a>
#### 21. Osa zůstane v kusech, když gramáž chybí aspoň jednomu bodu

**ID:** `SYMBOL-780acf2447f5a75a` · **Funkce:** `421–429` · **Původní název:** `test_efficacy_zustane_v_kusech_kdyz_gramaz_chybi_aspon_jednomu`

**Příprava:** Tři epizody s kostkami: 1,0 s 5,0 g, 3,0 s 15,0 g a 2,0 bez gramáže.

**Požadovaný assert contract:** `x_unit` je `"j"` a hodnoty `x` jsou počty kusů `[1.0, 3.0, 2.0]`.

**Meze:** Docstring: gramy a kusy na jedné ose míchat nelze. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md#calc-report-rescue-scatter--množství-a-doba-od-rescue-do-zotavení).

<a id="symbol-6700c8b035c22067"></a>
#### 22. De-identifikovaný řádek nese gramy, typ a původ, ne volný text

**ID:** `SYMBOL-6700c8b035c22067` · **Funkce:** `452–473` · **Původní název:** `test_deid_rescue_nese_gramy_typ_i_puvod_a_zadny_volny_text`

**Příprava:** Tři řádky n-tic (čas, gramy, původ, typ, počet) pro `TupleDb`: 60. min 12,0 g, deklarováno, glukóza, 4,0; 300. min 10,0 g, odhad, sacharóza, 2,0; 600. min bez hodnot. Volá `_rescue_rows(TupleDb(rows), 1)`.

**Požadovaný assert contract:** Výstup má 3 řádky. První se rovná slovníku s `t` (čas ISO), `g` 12,0 g, `src` deklarováno, `ctype` glukóza a `count` 4,0 (počet kusů); druhý má `src` odhad, třetí `g` `None`. Žádný řádek nemá jiné klíče než `t`, `g`, `src`, `ctype` a `count`, tedy ani `note`, ani `unit_type`.

**Meze:** Funkce `_rescue_rows` nemá přijatou referenční kotvu; popis vychází jen z testu. Docstring zdůvodňuje vynechání `note` rizikem přímého identifikátoru. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-a5fe16b34ebcc483"></a>
#### 23. Tabulka rescue_events je v sekvenčním kurzoru

**ID:** `SYMBOL-a5fe16b34ebcc483` · **Funkce:** `480–492` · **Původní název:** `test_rescue_events_jedou_na_sekvencnim_kurzoru`

**Příprava:** Čte metadata modelu [`RescueEvent`](../backend/modely.md#symbol-c128d19142ad66f0) a seznam `CHANGE_SEQ_TABLES`.

**Požadovaný assert contract:** `"rescue_events"` je v `CHANGE_SEQ_TABLES`; tabulka má sloupce `change_txid` a `change_seq`; index se jménem z [`change_seq_index_name`](../backend/modely.md#symbol-5696965804e05bbc) má sloupce `user_id`, `change_txid`, `change_seq` v tomto pořadí a index `ix_rescue_events_user_updated` má sloupce `user_id`, `updated_at`, `id`.

**Meze:** Bez vazby na CALC: schéma synchronizace. Plán dotazu test neověřuje; komentář o sekvenčním skenu a starých kurzorech v1 je zdůvodnění autora testu.

<a id="symbol-34488d40dcc88b41"></a>
#### 24. Repozitář změn rescue dědí sekvenční základ

**ID:** `SYMBOL-34488d40dcc88b41` · **Funkce:** `495–500` · **Původní název:** `test_rescue_feed_repo_jede_sekvencne`

**Příprava:** Import ze `repositories.sync_change_repo` uvnitř testu.

**Požadovaný assert contract:** [`RescueEventChangeRepository`](../backend/sync.md#symbol-7266ab96e9890112) je podtřídou [`_ChangeSeqRepository`](../backend/sync.md#symbol-151c3768a81c4af5).

**Meze:** Bez vazby na CALC: jen dědičnost třídy, ne chování feedu.

<a id="symbol-fb4d3e567380b031"></a>
#### 25. Model záznamu nese gramovou doménu

**ID:** `SYMBOL-fb4d3e567380b031` · **Funkce:** `503–511` · **Původní název:** `test_rescue_event_nese_gramovou_domenu`

**Příprava:** Čte `RescueEvent.__table__.columns`.

**Požadovaný assert contract:** Sloupce `carbs_grams`, `carbs_source`, `carb_type` a `rescue_item_key` modelu [`RescueEvent`](../backend/modely.md#symbol-c128d19142ad66f0) existují a jsou nullable; starší sloupce `unit_type` a `amount` zůstávají.

**Meze:** Jen metadata modelu, ne migrace. Nullable u starších sloupců se nekontroluje. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-24ac33f5bf84cce9"></a>
#### 26. Katalogová položka smí být bez gramáže

**ID:** `SYMBOL-24ac33f5bf84cce9` · **Funkce:** `514–519` · **Původní název:** `test_katalog_polozka_smi_byt_bez_gramaze`

**Příprava:** Čte `UserRescueItem.__table__.columns`.

**Požadovaný assert contract:** U [`UserRescueItem`](../backend/modely.md#symbol-0f3043065b4dfc00) je `grams_per_unit` nullable, `carb_type` a `item_key` nullable nejsou.

**Meze:** Jen metadata modelu. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md).

<a id="symbol-ce3c23486884b9dd"></a>
#### 27. Synchronizační schéma nese gramy

**ID:** `SYMBOL-ce3c23486884b9dd` · **Funkce:** `522–530` · **Původní název:** `test_sync_schema_nese_gramy`

**Příprava:** Import [`SyncRescueEventChange`](../backend/sync.md#symbol-72c1d97f096e6947) uvnitř testu a čtení `model_fields`.

**Požadovaný assert contract:** Pole `carbs_grams`, `carbs_source`, `carb_type` a `rescue_item_key` existují a žádné z nich není povinné (`is_required()` je nepravdivé).

**Meze:** Bez vazby na CALC: tvar synchronizačního schématu; kompatibilitu se starším APK test neověřuje během.

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-rescue-carbs-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_rescue_carbs_2026_08.py` · **Umístění:** `1–530` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává pět hlídaných bodů (nepřepisování historie, nedomýšlení gramáže, nová položka až do reportu a datasetu, jeden konverzní faktor, dojezd `rescue_events` do sekvenčního kurzoru) a pokyn ke spuštění bez PostgreSQL; jde o projektový pokyn, ne o zde provedený běh. Importuje `CHANGE_SEQ_TABLES` a `change_seq_index_name`, modely `RescueEvent` a `UserRescueItem`, funkce routerů `export_report` a `rescue`, `_rescue_rows` a konstanty a funkce `services.rescue_carbs`. Konstanta `BASE` (ř. 63). Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-37885b3a795d2fbb"></a>
#### `setup_schema`

**ID:** `SYMBOL-37885b3a795d2fbb` · **Umístění:** `54–56` · **Dekorátory:** ř. 53 · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 53), která jen předá řízení (`yield`). Podle komentáře a docstringu vypíná pro tento modul nastavení PostgreSQL z `conftest.py`. Přepisovaná fixture z `conftest.py` se nečetla. Žádný případ ji nežádá jménem.

<a id="symbol-2f6a9ade908cc14a"></a>
#### `_run`

**ID:** `SYMBOL-2f6a9ade908cc14a` · **Umístění:** `59–60` · **Role:** pomocná definice

Spustí předanou korutinu přes `asyncio.run` a vrátí její výsledek. Použití: 6 z 27 případů modulu ([`test_report_historie_dostane_gramy_oznacene_jako_odhad`](#symbol-76daafbd63a8ce06), [`test_report_nova_polozka_end_to_end`](#symbol-001c97082bab8e02), [`test_report_gramy_prebijou_pocet_kusu`](#symbol-e5206855714adf68), [`test_report_udalost_bez_gramaze_nekazi_soucet`](#symbol-0b3334772cda0df3), [`test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`](#symbol-98fb9c2ceed8d50d), [`test_deid_rescue_nese_gramy_typ_i_puvod_a_zadny_volny_text`](#symbol-6700c8b035c22067)).

<a id="symbol-827eca25d6566ecf"></a>
#### `_t`

**ID:** `SYMBOL-827eca25d6566ecf` · **Umístění:** `66–67` · **Role:** pomocná definice

Vrátí `BASE` posunutý o `minutes` minut. Použití: 6 z 27 případů modulu ([`test_report_historie_dostane_gramy_oznacene_jako_odhad`](#symbol-76daafbd63a8ce06), [`test_report_nova_polozka_end_to_end`](#symbol-001c97082bab8e02), [`test_report_gramy_prebijou_pocet_kusu`](#symbol-e5206855714adf68), [`test_report_udalost_bez_gramaze_nekazi_soucet`](#symbol-0b3334772cda0df3), [`test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`](#symbol-98fb9c2ceed8d50d), [`test_deid_rescue_nese_gramy_typ_i_puvod_a_zadny_volny_text`](#symbol-6700c8b035c22067)); v definicích [`_cgm`](#symbol-56fc415ddd097956), [`_ev`](#symbol-fde18f94b6910b07).

<a id="symbol-56fc415ddd097956"></a>
#### `_cgm`

**ID:** `SYMBOL-56fc415ddd097956` · **Umístění:** `70–71` · **Role:** pomocná definice

Vrátí `SimpleNamespace` s časem `_t(minutes)` a hodnotou CGM `value` (mmol/l). Použití: 1 z 27 případů modulu ([`test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`](#symbol-98fb9c2ceed8d50d)).

<a id="symbol-1a1161a44899dce4"></a>
#### `_item`

**ID:** `SYMBOL-1a1161a44899dce4` · **Umístění:** `74–84` · **Role:** pomocná definice

Vrátí katalogovou položku jako `SimpleNamespace` s výchozími atributy `item_key` `"sugar_cube"`, `unit_label` `"kostka"`, 5,0 g na jednotku, typ sacharóza a `grams_verified=False`; klíčová slova je přepíší. Docstring: jen atributy, které čte doména. Vazba: [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md). Použití: 4 z 27 případů modulu ([`test_katalogova_polozka_neoverena_gramaz_je_odhad`](#symbol-c572cf86b2c7fe0b), [`test_katalogova_polozka_overena_gramaz_je_declared`](#symbol-23847cb3dc350710), [`test_gramy_primo_od_uzivatele_prebijou_i_katalog`](#symbol-9a1fcbf47f05c46e), [`test_polozka_bez_gramaze_nedomysli_gramy`](#symbol-55dc6b0e6bbde153)).

<a id="symbol-fde18f94b6910b07"></a>
#### `_ev`

**ID:** `SYMBOL-fde18f94b6910b07` · **Umístění:** `87–94` · **Role:** pomocná definice

Vrátí řádek `rescue_events` tak, jak ho vidí report: čas `_t(minutes)` a volitelné `amount`, `unit_type`, `carbs_grams`, `carbs_source`, `carb_type` a `note`. Použití: 5 z 27 případů modulu ([`test_report_historie_dostane_gramy_oznacene_jako_odhad`](#symbol-76daafbd63a8ce06), [`test_report_nova_polozka_end_to_end`](#symbol-001c97082bab8e02), [`test_report_gramy_prebijou_pocet_kusu`](#symbol-e5206855714adf68), [`test_report_udalost_bez_gramaze_nekazi_soucet`](#symbol-0b3334772cda0df3), [`test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`](#symbol-98fb9c2ceed8d50d)).

<a id="symbol-b32cb632a2599940"></a>
#### `ScalarsResult`

**ID:** `SYMBOL-b32cb632a2599940` · **Umístění:** `97–108` · **Role:** pomocná definice

Atrapa výsledku dotazu: drží seznam položek a vrací jeho kopii přes `scalars().all()` i `fetchall()`. Použití: v definici [`FakeDb`](#symbol-a9bd0682ff2b8c4a).

<a id="symbol-bb1e6235a9d42cab"></a>
#### `ScalarsResult.__init__`

**ID:** `SYMBOL-bb1e6235a9d42cab` · **Umístění:** `98–99` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-b32cb632a2599940)

Uloží seznam položek.

<a id="symbol-5d099199183fd902"></a>
#### `ScalarsResult.scalars`

**ID:** `SYMBOL-5d099199183fd902` · **Umístění:** `101–102` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-b32cb632a2599940)

Vrátí sám sebe, aby šlo volat `.all()`.

<a id="symbol-6040d5a04d9a44c6"></a>
#### `ScalarsResult.all`

**ID:** `SYMBOL-6040d5a04d9a44c6` · **Umístění:** `104–105` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-b32cb632a2599940)

Vrátí kopii seznamu položek.

<a id="symbol-244a454eaf52c50a"></a>
#### `ScalarsResult.fetchall`

**ID:** `SYMBOL-244a454eaf52c50a` · **Umístění:** `107–108` · **Role:** pomocná definice · **Vlastník:** [`ScalarsResult`](#symbol-b32cb632a2599940)

Vrátí kopii seznamu položek.

<a id="symbol-a9bd0682ff2b8c4a"></a>
#### `FakeDb`

**ID:** `SYMBOL-a9bd0682ff2b8c4a` · **Umístění:** `111–119` · **Role:** pomocná definice

Atrapa asynchronní DB pro report: vrací připravené výsledky v pořadí volání a počítá volání v `calls`. Použití: 5 z 27 případů modulu ([`test_report_historie_dostane_gramy_oznacene_jako_odhad`](#symbol-76daafbd63a8ce06), [`test_report_nova_polozka_end_to_end`](#symbol-001c97082bab8e02), [`test_report_gramy_prebijou_pocet_kusu`](#symbol-e5206855714adf68), [`test_report_udalost_bez_gramaze_nekazi_soucet`](#symbol-0b3334772cda0df3), [`test_report_rebound_a_cgm_pred_zustavaji_beze_zmeny`](#symbol-98fb9c2ceed8d50d)).

<a id="symbol-236785606ceca39f"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-236785606ceca39f` · **Umístění:** `112–114` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-a9bd0682ff2b8c4a)

Uloží kopii seznamu výsledků a nastaví `calls` na 0.

<a id="symbol-e207d62a7bd47072"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-e207d62a7bd47072` · **Umístění:** `116–119` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-a9bd0682ff2b8c4a)

Ověří, že zbývá připravený výsledek (jinak aserce selže se zprávou, že test nepřipravil dost výsledků), zvýší `calls` a vrátí další výsledek zabalený do `ScalarsResult`.

<a id="symbol-79be8670c1ed0829"></a>
#### `_hypo`

**ID:** `SYMBOL-79be8670c1ed0829` · **Umístění:** `391–405` · **Role:** pomocná definice

Vrátí slovník hypo epizody s rescue pro [`_compute_rescue_efficacy`](../backend/report-rescue.md#symbol-0de77c3f746c175d): `has_rescue` `True`, zpoždění rescue a dobu zotavení v minutách (dobu i pod klíčem `zotaveni_min`, podle komentáře D1-1 z 3. 10. 2026 kvůli scatteru R05), surové množství, jednotku, gramy, typ cukru a nadir 3,1 mmol/l. Vazba: [CALC-REPORT-RESCUE-SCATTER](../../technika/report-rescue.md#calc-report-rescue-scatter--množství-a-doba-od-rescue-do-zotavení). Použití: 2 z 27 případů modulu ([`test_efficacy_osa_v_gramech_kdyz_je_zna_kazdy_bod`](#symbol-d0cd53bdc6effeef), [`test_efficacy_zustane_v_kusech_kdyz_gramaz_chybi_aspon_jednomu`](#symbol-780acf2447f5a75a)).

<a id="symbol-b2ff2d61e1f901d7"></a>
#### `TupleResult`

**ID:** `SYMBOL-b2ff2d61e1f901d7` · **Umístění:** `436–441` · **Role:** pomocná definice

Atrapa výsledku s řádky n-tic; `all()` vrátí jejich kopii. Použití: v definici [`TupleDb`](#symbol-db875480df210cb5).

<a id="symbol-ccc5b8701eff14dd"></a>
#### `TupleResult.__init__`

**ID:** `SYMBOL-ccc5b8701eff14dd` · **Umístění:** `437–438` · **Role:** pomocná definice · **Vlastník:** [`TupleResult`](#symbol-b2ff2d61e1f901d7)

Uloží řádky.

<a id="symbol-4a3a9850df9eaf17"></a>
#### `TupleResult.all`

**ID:** `SYMBOL-4a3a9850df9eaf17` · **Umístění:** `440–441` · **Role:** pomocná definice · **Vlastník:** [`TupleResult`](#symbol-b2ff2d61e1f901d7)

Vrátí kopii řádků.

<a id="symbol-db875480df210cb5"></a>
#### `TupleDb`

**ID:** `SYMBOL-db875480df210cb5` · **Umístění:** `444–449` · **Role:** pomocná definice

Atrapa asynchronní DB, která na `execute` vrátí `TupleResult` se stejnými řádky. Použití: 1 z 27 případů modulu ([`test_deid_rescue_nese_gramy_typ_i_puvod_a_zadny_volny_text`](#symbol-6700c8b035c22067)).

<a id="symbol-f5b61a97ed199477"></a>
#### `TupleDb.__init__`

**ID:** `SYMBOL-f5b61a97ed199477` · **Umístění:** `445–446` · **Role:** pomocná definice · **Vlastník:** [`TupleDb`](#symbol-db875480df210cb5)

Uloží řádky.

<a id="symbol-2426a03a1a4c3098"></a>
#### `TupleDb.execute`

**ID:** `SYMBOL-2426a03a1a4c3098` · **Umístění:** `448–449` · **Role:** pomocná definice · **Vlastník:** [`TupleDb`](#symbol-db875480df210cb5)

Bez ohledu na dotaz vrátí `TupleResult` s uloženými řádky.

## Modul 2: `test_rozpad_davky_2026_10_02.py`

**Zdroj:** `backend/tests/test_rozpad_davky_2026_10_02.py`

Serverový modul B3 (medicínský audit 2026-10, M-003 a M-004) hlídá rozpad první dávky v historii jídel na části jídlo, korekce, IOB a trend a nový základ „Z historie“ nanečisto: [`rozpad_davky`](../backend/rozpad-historie.md#symbol-c90fe109da5cef5d), [`trend_jako_kalkulacka`](../backend/rozpad-historie.md#symbol-2e4c65ebbc17718e) a [`novy_zaklad_nanecisto`](../backend/rozpad-historie.md#symbol-34abe7bf06df9555) ze `services.historie_rozpad`, [`rozpad_pro_protokol`](../backend/protokoly-jidel.md#symbol-f3df58f7b5eaf7d1) a [`nastav_rozpad`](../backend/protokoly-jidel.md#symbol-355df072f21226cc) z protokolů jídel, informační pole `historie_novy_zaklad` v odpovědi [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb), migraci 0098, modely a skript ([`main`](../backend/skript-rozpadu.md#symbol-3d18950238589f93), [`souhrn_jidla`](../backend/skript-rozpadu.md#symbol-54cfc787527f22ef)). Docstring zdůrazňuje, že návrh dávky se nemění (B4 až po souhlasu), a čísla označuje za modelová. Dávky a části jsou v U, glykemie a cíl v mmol/l, ISF v mmol/l/U. Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60), autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) a náhradu [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55) (komentář importu: fixtures a `FakeDb`). Jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); zdroj golden modulu se v tomto balíku znovu nečetl. Žádný případ nežádá fixture z `conftest.py`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-b9e6bea4146a9dd6"></a>
#### 1. Případ M-004: rozpad s IOB

**ID:** `SYMBOL-b9e6bea4146a9dd6` · **Funkce:** `42–50` · **Původní název:** `test_rozpad_iob_pripad_m004_2026_10_02`

**Příprava:** [`rozpad_davky`](../backend/rozpad-historie.md#symbol-c90fe109da5cef5d) s dávkou 2,5 U, CGM 5,0 mmol/l, IOB 1,0 U, ISF 1,0 mmol/l/U a cílem 5,5 mmol/l (docstring: den 2).

**Požadovaný assert contract:** `meal_part_u` 4,0 U, `correction_part_u` −0,5 U, `iob_part_u` 1,0 U, `split_source` `"dopocet"` a dvojice `(split_isf, split_target)` je `(1.0, 5.5)`.

**Meze:** Přesná rovnost čísel s plovoucí čárkou; vzorec rozpadu test nevypisuje. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-995648a23af6f1d7"></a>
#### 2. Zaokrouhlení pera jde do části jídlo

**ID:** `SYMBOL-995648a23af6f1d7` · **Funkce:** `53–63` · **Původní název:** `test_rozpad_zaokrouhleni_pera_jde_do_jidla_2026_10_02`

**Příprava:** Snímek návrhu (`SimpleNamespace`) s korekcí 1,2 U, trendem 0 U, úpravou IOB 0 U, ISF 1,0 mmol/l/U a cílem 5,8 mmol/l; skutečná dávka 5,0 U (docstring: návrh 5,2 U).

**Požadovaný assert contract:** `meal_part_u` je 3,8 U a `split_source` `"navrh"`. Po změně `iob_adjustment` na −1,0 vrací `iob_part_u` 1,0 U (kladně) a `meal_part_u` 4,8 U.

**Meze:** Druhá část volá funkci dvakrát se stejným snímkem. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-61c180fa43acbbca"></a>
#### 3. Chybějící CGM nebo ISF

**ID:** `SYMBOL-61c180fa43acbbca` · **Funkce:** `66–75` · **Původní název:** `test_rozpad_chybejici_cgm_a_isf_2026_10_02`

**Příprava:** Dávka 4,0 U bez CGM a IOB (ISF 1,0 mmol/l/U, cíl 5,8 mmol/l); potom 4,0 U s CGM 9,0 mmol/l bez ISF.

**Požadovaný assert contract:** Bez CGM: `split_source` `"dopocet_bez_cgm"` a části jídlo, korekce a IOB `(4.0, 0.0, 0.0)`. Bez ISF: `split_source` `"dopocet_bez_isf"` a jídlo 4,0 U. Oba kódy mají nejvýš 16 znaků.

**Meze:** Délka se kontroluje na literálech v testu, ne na výstupu funkce; odpovídá délce 16 sloupce `split_source` z případu modelu. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-9dd440b534708827"></a>
#### 4. Trend jako v kalkulačce

**ID:** `SYMBOL-9dd440b534708827` · **Funkce:** `78–86` · **Původní název:** `test_rozpad_trend_jako_kalkulacka_2026_10_02`

**Příprava:** Pět volání [`trend_jako_kalkulacka`](../backend/rozpad-historie.md#symbol-2e4c65ebbc17718e) a jeden rozpad 5,0 U při CGM 5,8 mmol/l, trendu `"rising"` s rychlostí 0,08 mmol/l/min, ISF 1,0 mmol/l/U a cíli 5,8 mmol/l.

**Požadovaný assert contract:** `falling` s −0,06 mmol/l/min dá −0,5 U, `falling` s −0,04 mmol/l/min dá 0,0 U, `rising` s 0,06 mmol/l/min dá 0,5 U, `stable` s 0,2 mmol/l/min dá 0,0 U a `rising` bez rychlosti 0,0 U. Rozpad má `trend_part_u` 0,5 U a `meal_part_u` 4,5 U.

**Meze:** Jednotku rychlosti trendu test neuvádí; přijatá karta CALC-MEAL-SPLIT ji vede v mmol/l/min. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-994948c8570f7b0b"></a>
#### 5. Modelová posloupnost osmi dní

**ID:** `SYMBOL-994948c8570f7b0b` · **Funkce:** `115–126` · **Původní název:** `test_rozpad_modelova_posloupnost_8_dni_2026_10_02`

**Příprava:** Helper `_posloupnost` nejdřív s návrhy podle průměru celých dávek, potom podle nového základu.

**Požadovaný assert contract:** Průměr celých dávek zaokrouhlený na 2 místa je 4,89 U; nový základ nanečisto z protokolů je 4,4 U s `vyrazeno` 0. Při návrzích z nového základu je nový základ 4,0 U.

**Meze:** Docstring vysvětluje zbytek nad 4,0 U jako „sněhovou kouli“ a variantu B4 označuje „po souhlasu“; test hlídá jen tři čísla. Vazba: [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md), [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-94ec5ccccc25bf9b"></a>
#### 6. Nový základ: vyřazení odlehlých částí a přepočet porce

**ID:** `SYMBOL-94ec5ccccc25bf9b` · **Funkce:** `138–151` · **Původní název:** `test_novy_zaklad_vyrazeni_a_porce_2026_10_02`

**Příprava:** Protokoly z `_p` s částí jídlo a volitelnou porcí.

**Požadovaný assert contract:** Části −1, 4, 4, 5 a 40 U dají základ 4,0 U ze 3 protokolů a 2 vyřazené (komentář: medián 4, vyřadí se −1 jako nekladná a 40 nad 12). Části 6 U při porci 300 a 3 U při porci 150 s katalogem 150 dají 3,0 U. Dva protokoly bez části dají `None`; jeden bez části a jeden s 2,0 U dají základ 2,0 U a `bez_rozpadu` 1. Protokol bez pole `meal_part_u` (jako ve zlaté sadě) dá `None` bez chyby.

**Meze:** Hranici vyřazení 12 U uvádí jen komentář; test ji hraniční hodnotou neprověřuje. Jednotku porce (podle komentáře g) test neuvádí. Vazba: [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-f5aeb79474e8219b"></a>
#### 7. Výpočet nanečisto nemění návrh

**ID:** `SYMBOL-f5aeb79474e8219b` · **Funkce:** `183–203` · **Původní název:** `test_b3_nanecisto_nemeni_navrh_2026_10_02`

**Příprava:** `monkeypatch` nahradí detekci pizzy atrapou [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) a serverový IOB atrapou [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60)`(1.5)`. Dvě atrapy `_midi_db`: pět protokolů s dávkou 6,0 U bez rozpadu a pět protokolů s částmi jídlo 5,0, 5,0, 5,5, 4,5 a 5,0 U. Obě projdou `_suggest`.

**Požadovaný assert contract:** Bez rozpadu je `historie_novy_zaklad` `None`. Po odebrání tohoto klíče se obě odpovědi rovnají; návrh je 5,5 U a `midi_avg` 6,0 U. Nový základ je `{"zaklad_u": 5.0, "pocet": 5, "vyrazeno": 0, "bez_rozpadu": 0, "davka_jidlo_u": 5.0, "nanecisto": True}`. Uložené návrhy mají 5,5 U, `midi_avg_new` je `None`, respektive 5,0 U, `midi_avg` se shoduje a obě atrapy jsou spotřebované (`remaining` 0).

**Meze:** Docstring odkazuje na golden #1 (5,5 U) z [golden sady bolusové kalkulačky](davka-bolus-golden.md). Shoda odpovědí nedokládá správnost dávky. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-3d8808adbb830d62"></a>
#### 8. Chyba nového základu neshodí návrh

**ID:** `SYMBOL-3d8808adbb830d62` · **Funkce:** `206–217` · **Původní název:** `test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02`

**Příprava:** Stejné náhrady detekce a IOB; [`novy_zaklad_nanecisto`](../backend/rozpad-historie.md#symbol-34abe7bf06df9555) nahradí lokální `_boom`, která vyhodí `RuntimeError`. Atrapa s pěti protokoly 6,0 U s částí 5,0 U.

**Požadovaný assert contract:** Návrh je 5,5 U, `historie_novy_zaklad` je `None` a uložený návrh má `midi_avg_new` `None`.

**Meze:** Zápis do logu test neověřuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-b1b8644ebd31a630"></a>
#### 9. Rozpad pro protokol: navázaný návrh, dopočet a chybějící dávka

**ID:** `SYMBOL-b1b8644ebd31a630` · **Funkce:** `240–265` · **Původní název:** `test_rozpad_pro_protokol_navrh_a_dopocet_2026_10_02`

**Příprava:** Atrapa `_DbSnimek` vrací snímek návrhu (korekce 1,2 U, ISF 1,0 mmol/l/U, cíl 5,8 mmol/l) nebo `None`. Dávka 5,0 U s `bolus_suggestion_id` 11 v 1. 10. 2026 7:00 UTC; ruční dávka 2,5 U bez návrhu; [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428) nahradí lokální `_korekce`, která uloží `now` a vrátí `(5.5, 1.0, None, "manual", {})`.

**Požadovaný assert contract:** S návrhem: `split_source` `"navrh"` a jídlo 3,8 U. Ruční dávka při CGM 5,0 mmol/l a IOB 1,0 U: `"dopocet"` a jídlo 4,0 U, přičemž `_korekce` dostala `now` rovný času dávky (komentář: ISF k času dávky). Bez první dávky vrátí [`rozpad_pro_protokol`](../backend/protokoly-jidel.md#symbol-f3df58f7b5eaf7d1) `None`.

**Meze:** Význam pěti návratových hodnot náhrady se zde z produkční signatury nečetl; výsledek 4,0 U odpovídá cíli 5,5 mmol/l a ISF 1,0 mmol/l/U jako v prvním případu. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-74c7fa03827760ef"></a>
#### 10. Rozpad None vyčistí pole

**ID:** `SYMBOL-74c7fa03827760ef` · **Funkce:** `268–271` · **Původní název:** `test_nastav_rozpad_none_vycisti_pole_2026_10_02`

**Příprava:** Objekt s hodnotou 1,0 v polích podle `mps.ROZPAD_SLOUPCE`.

**Požadovaný assert contract:** Po [`nastav_rozpad`](../backend/protokoly-jidel.md#symbol-355df072f21226cc)`(p, None)` jsou tato pole `None`.

**Meze:** Seznam sloupců test nevypisuje. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-e4e8964de2a913a3"></a>
#### 11. Migrace 0098 navazuje na 0097 a je aditivní

**ID:** `SYMBOL-e4e8964de2a913a3` · **Funkce:** `276–292` · **Původní název:** `test_b3_migrace_0098_navazuje_na_0097_a_je_aditivni_2026_10_02`

**Příprava:** Načte a vykoná soubor `0098_rozpad_davky_jidla.py` přes `importlib` a přečte jeho text.

**Požadovaný assert contract:** Revize je `("0098", "0097")`. Množina dvojic tabulka a sloupec z `m._SLOUPCE` obsahuje v `bolus_suggestions` sloupce `isf_used`, `target_used`, `midi_avg_new`, `davka_bplus`, `iob_jidlo_pouzity`, `iob_korekce_pouzity`, `kdy_pichnout_kod`, `kdy_pichnout_min` a `kontext_aktivity` a v `meal_protocols` sloupce `mps.ROZPAD_SLOUPCE`, `prvni_davka_offset_min` a `kontext_aktivity`. Text obsahuje `nullable=True`, právě jednou `drop_column` a neobsahuje `server_default`.

**Meze:** Bez vazby na CALC: schéma migrace. Test vykoná kód migrace v procesu pytestu, ne proti DB.

<a id="symbol-74dcc5ea51d58bdc"></a>
#### 12. Modely mají nové sloupce

**ID:** `SYMBOL-74dcc5ea51d58bdc` · **Funkce:** `295–303` · **Původní název:** `test_b3_model_ma_sloupce_2026_10_02`

**Příprava:** Import modelů `BolusSuggestion` a `MealProtocol` uvnitř testu.

**Požadovaný assert contract:** V `BolusSuggestion` jsou `isf_used`, `target_used` a `midi_avg_new` nullable, v `MealProtocol` jsou nullable sloupce `mps.ROZPAD_SLOUPCE` a `split_source` má délku 16.

**Meze:** Bez vazby na CALC: metadata modelu.

<a id="symbol-2e7e6e387a2e723a"></a>
#### 13. Skript rozpadu: výlučné přepínače a souhrn

**ID:** `SYMBOL-2e7e6e387a2e723a` · **Funkce:** `306–313` · **Původní název:** `test_b3_skript_vychozi_nanecisto_a_souhrn_2026_10_02`

**Příprava:** Import `scripts.prestavba_rozpadu_historie` jako `sk`.

**Požadovaný assert contract:** [`main`](../backend/skript-rozpadu.md#symbol-3d18950238589f93)`(["--apply", "--dry-run"])` vrátí 2 (komentář: přepínače se vylučují, bez DB). [`souhrn_jidla`](../backend/skript-rozpadu.md#symbol-54cfc787527f22ef) nad protokoly 6,0/5,0, 5,0/4,0 a 7,0/6,0 U (dávka/část) bez katalogu vrátí `{"pocet": 3, "prumer_dnes": 6.0, "novy_median": 5.0, "vyrazeno": 0, "bez_rozpadu": 0}`.

**Meze:** Název mluví o výchozím režimu nanečisto; běh skriptu bez přepínačů test nespouští. Vazba: [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md).

<a id="symbol-ef60f4938b65409f"></a>
#### 14. Chybějící nebo nečíselná dávka vyhodí ValueError

**ID:** `SYMBOL-ef60f4938b65409f` · **Funkce:** `317–319` · **Dekorátory:** ř. 316 · **Původní název:** `test_rozpad_davka_chybi_vyhodi_2026_10_02`

**Příprava:** Parametrizace `bez` (ř. 316): `None` a `"x"`.

**Požadovaný assert contract:** [`rozpad_davky`](../backend/rozpad-historie.md#symbol-c90fe109da5cef5d)`(davka=bez)` vyhodí `ValueError`.

**Meze:** Dva parametrizované běhy. Vazba: [CALC-MEAL-SPLIT](../../medicina/rozpad-historicke-davky.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-rozpad-davky-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_rozpad_davky_2026_10_02.py` · **Umístění:** `1–319` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje problém dvojí korekce a dvojího odečtu IOB a historické tvrzení „Dnes spadne → po opravě projde“ (modul `services.historie_rozpad`, sloupce a migrace 0098 před B3 neexistovaly); nejde o zde provedený běh. Importuje `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs` a `historie_rozpad` jako `hr`. Nemá konstanty modulu ani `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-1b918a9367dbb6e1"></a>
#### `_posloupnost`

**ID:** `SYMBOL-1b918a9367dbb6e1` · **Umístění:** `89–112` · **Role:** pomocná definice

Modelová posloupnost podle docstringu z `podklady/vypocty/diskuse_m003_sekvence.py` (nečteno): jídlo potřebuje 4,0 U, ISF 1,0 mmol/l/U, cíl 5,8 mmol/l a uživatel píchne přesně návrh. Začíná třemi dávkami 4,0 U a třemi protokoly s částí 4,0 U. Pro osm startovních glykemií 7,3; 5,8; 7,8; 5,0; 6,8; 5,8; 7,5 a 5,8 mmol/l spočte základ (nový základ nanečisto, nebo průměr posledních 30 dávek), korekci `round((start - cil) / isf, 1)`, návrh, správnou dávku a koncovou glykemii; je-li start nejvýš 7,8 a konec aspoň 4,5 mmol/l, přidá návrh do historie a protokol s jeho rozpadem. Vrací dvojici celé dávky a protokoly. Vazba: [CALC-HISTORY-SHADOW](../../medicina/rozpad-historicke-davky.md). Použití: 1 z 14 případů modulu ([`test_rozpad_modelova_posloupnost_8_dni_2026_10_02`](#symbol-994948c8570f7b0b)).

<a id="symbol-8734ad95410db623"></a>
#### `_p`

**ID:** `SYMBOL-8734ad95410db623` · **Umístění:** `131–135` · **Role:** pomocná definice

Vrátí protokol s jednou dávkou 9,9 U k tomuto jídlu, volitelnou akcí jídla s `portions` a částí `meal_part_u` rovnou `cast`. Použití: 1 z 14 případů modulu ([`test_novy_zaklad_vyrazeni_a_porce_2026_10_02`](#symbol-94ec5ccccc25bf9b)).

<a id="symbol-fb8c820387f870ea"></a>
#### `_midi_db`

**ID:** `SYMBOL-fb8c820387f870ea` · **Umístění:** `156–165` · **Role:** pomocná definice

Atrapa [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi výsledky v pořadí podle komentářů: smíšený inzulin 0, zadané protokoly, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) (komentář: ISF 2,0 mmol/l/U, cíl 6,0 mmol/l), sonda přiřazeného IOB 0, prázdné TDD, G10 0 a prázdná historie. Použití: 2 z 14 případů modulu ([`test_b3_nanecisto_nemeni_navrh_2026_10_02`](#symbol-f5aeb79474e8219b), [`test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02`](#symbol-3d8808adbb830d62)).

<a id="symbol-85da9226a50fc92d"></a>
#### `_proto_s_rozpadem`

**ID:** `SYMBOL-85da9226a50fc92d` · **Umístění:** `168–171` · **Role:** pomocná definice

Vrátí protokol s jednou dávkou `amount` k tomuto jídlu a částí `meal_part_u` rovnou `cast`. Použití: 3 z 14 případů modulu ([`test_b3_nanecisto_nemeni_navrh_2026_10_02`](#symbol-f5aeb79474e8219b), [`test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02`](#symbol-3d8808adbb830d62), [`test_b3_skript_vychozi_nanecisto_a_souhrn_2026_10_02`](#symbol-2e7e6e387a2e723a)).

<a id="symbol-db98bf105cb7064c"></a>
#### `_suggest`

**ID:** `SYMBOL-db98bf105cb7064c` · **Umístění:** `174–180` · **Role:** pomocná definice

Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro uživatele 1, jídlo 10, zadanou porci (výchozí 1,0), CGM 8,0 mmol/l, IOB 1,5 U, stabilní trend s rychlostí 0 a čerstvý čas CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a). Vazba: [CALC-DAVKA](../../medicina/davka.md). Použití: 2 z 14 případů modulu ([`test_b3_nanecisto_nemeni_navrh_2026_10_02`](#symbol-f5aeb79474e8219b), [`test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02`](#symbol-3d8808adbb830d62)).

<a id="symbol-8ad162e1c0d1cb0b"></a>
#### `test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02._boom`

**ID:** `SYMBOL-8ad162e1c0d1cb0b` · **Umístění:** `210–211` · **Role:** pomocná definice · **Vlastník:** [`test_b3_chyba_noveho_zakladu_nesmi_shodit_navrh_2026_10_02`](#symbol-3d8808adbb830d62)

Pro jakékoli argumenty vyhodí `RuntimeError("rozpad selhal")`; nahrazuje [`novy_zaklad_nanecisto`](../backend/rozpad-historie.md#symbol-34abe7bf06df9555). Použití: uvnitř vlastníka na ř. 212.

<a id="symbol-26cb5e886e062a43"></a>
#### `_Res`

**ID:** `SYMBOL-26cb5e886e062a43` · **Umístění:** `222–227` · **Role:** pomocná definice

Atrapa výsledku: `scalars()` vrátí objekt, jehož `first()` vrací uložený objekt. Použití: v definici [`_DbSnimek`](#symbol-b666a170924feee8).

<a id="symbol-1f724187f57a86ea"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-1f724187f57a86ea` · **Umístění:** `223–224` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-26cb5e886e062a43)

Uloží objekt.

<a id="symbol-72ce6bdb6012c5ed"></a>
#### `_Res.scalars`

**ID:** `SYMBOL-72ce6bdb6012c5ed` · **Umístění:** `226–227` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-26cb5e886e062a43)

Vrátí `SimpleNamespace` s atributem `first`, kterým je callback `_Res.scalars.lambda#1`.

<a id="symbol-b666a170924feee8"></a>
#### `_DbSnimek`

**ID:** `SYMBOL-b666a170924feee8` · **Umístění:** `230–237` · **Role:** pomocná definice

Atrapa asynchronní DB pro rozpad: na `execute` zvýší počítadlo `dotazu` a vrátí `_Res` s uloženým snímkem návrhu nebo `None`. Použití: 1 z 14 případů modulu ([`test_rozpad_pro_protokol_navrh_a_dopocet_2026_10_02`](#symbol-b1b8644ebd31a630)).

<a id="symbol-57fac492d15ec3dc"></a>
#### `_DbSnimek.__init__`

**ID:** `SYMBOL-57fac492d15ec3dc` · **Umístění:** `231–233` · **Role:** pomocná definice · **Vlastník:** [`_DbSnimek`](#symbol-b666a170924feee8)

Uloží snímek a nastaví `dotazu` na 0.

<a id="symbol-0032d6378ff9450b"></a>
#### `_DbSnimek.execute`

**ID:** `SYMBOL-0032d6378ff9450b` · **Umístění:** `235–237` · **Role:** pomocná definice · **Vlastník:** [`_DbSnimek`](#symbol-b666a170924feee8)

Zvýší `dotazu` a vrátí `_Res(self._snimek)`.

<a id="symbol-7ea7a12cc1e40c66"></a>
#### `test_rozpad_pro_protokol_navrh_a_dopocet_2026_10_02._korekce`

**ID:** `SYMBOL-7ea7a12cc1e40c66` · **Umístění:** `252–254` · **Role:** pomocná definice · **Vlastník:** [`test_rozpad_pro_protokol_navrh_a_dopocet_2026_10_02`](#symbol-b1b8644ebd31a630)

Náhrada [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428): uloží argument `now` do slovníku `volano` a vrátí `(5.5, 1.0, None, "manual", {})`. Použití: uvnitř vlastníka na ř. 255.

## Modul 3: `test_second_dose_portion_2026_09.py`

**Zdroj:** `backend/tests/test_second_dose_portion_2026_09.py`

Serverový modul z 2. 9. 2026 hlídá, že druhá (pizza) dávka se škáluje s porcí stejně jako první dávka. Docstring uvádí, že změnu výpočtu druhé dávky povolilo výslovné projektové rozhodnutí a že pravidlo neměnit matematiku bolusu dál platí pro první dávku, IOB, prahy i alarmy. Sekce A až C volají přímo [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) přes helper `_norm` s katalogovou porcí `CAT` = 300,0 (komentář: 300 g = jedna porce v katalogu); sekce D porovnává [`_normalize_first_doses`](../backend/bolus-pomocne.md#symbol-06ac69e2bc68c3e2), [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e) a [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s golden sadou. Dávky jsou v U, porce v g. Konstanta `CAT` (ř. 58) nemá vlastní identitu. Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (komentář importu: vypočtený ISF mimo `FakeDb`). Jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); zdroj golden modulu se v tomto balíku znovu nečetl. Žádný případ nežádá fixture z `conftest.py`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-3bd0e4302d5f3799"></a>
#### 1. Dvojnásobná porce zdvojnásobí druhou dávku

**ID:** `SYMBOL-3bd0e4302d5f3799` · **Funkce:** `74–88` · **Původní název:** `test_double_portion_doubles_second_dose`

**Příprava:** Tři protokoly po 2,0 U při katalogové porci 300 g.

**Požadovaný assert contract:** Při násobiteli 0,5, 1,0 a 2,0 je `avg_second_dose` 1,0, 2,0 a 4,0 U. Při 2,0 je `second_dose_basis` `"scaled_above_usual_max"` (komentář R4: nad největší skutečně podanou druhou dávkou 2,0 U), `second_dose_portion_multiplier` 2,0 a `second_dose_sample_count` 3.

**Meze:** Komentář R4 (OPR-2, 3. 10. 2026) označuje změnu testu jako „k potvrzení“. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-e1377e6c8ee5fd09"></a>
#### 2. Historie se nejdřív srovná na katalogovou porci

**ID:** `SYMBOL-e1377e6c8ee5fd09` · **Funkce:** `91–101` · **Původní název:** `test_history_is_normalized_to_catalog_portion`

**Příprava:** Dávky 2,0 U při 150 g a 4,0 U při 300 g, násobitel 1,0.

**Požadovaný assert contract:** `avg_second_dose_per_portion` i `avg_second_dose` jsou 4,0 U, `second_dose_measured_portion_range` je `[0.5, 1.0]` a kontrolní prostý průměr vstupů je 3,0 U.

**Meze:** Kontrolní průměr počítá jen `statistics.mean` v testu (docstring: dřívější chyba). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-57757221770e4e39"></a>
#### 3. Druhá dávka se škáluje jako první

**ID:** `SYMBOL-57757221770e4e39` · **Funkce:** `105–117` · **Dekorátory:** ř. 104 · **Původní název:** `test_second_dose_scales_exactly_like_first_dose`

**Příprava:** Parametrizace `multiplier` (ř. 104): 0,5; 1,0; 1,5; 2,0. Dávky 2,0, 4,0 a 3,0 U při porcích 150, 300 a 300 g.

**Požadovaný assert contract:** Druhá dávka se s tolerancí ±0,051 U rovná první dávce `round(pystats.mean(bcs._normalize_first_doses(doses, portions, CAT)) * multiplier, 1)`.

**Meze:** Čtyři parametrizované běhy. Shoda dvou cest s tolerancí; docstring „ověřeno výsledkem“ je záměr autora testu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-a35526ec7bdbc58c"></a>
#### 4. Brána mimo naměřený rozsah porcí

**ID:** `SYMBOL-a35526ec7bdbc58c` · **Funkce:** `131–143` · **Dekorátory:** ř. 124–130 · **Původní název:** `test_extrapolation_gate`

**Příprava:** Parametrizace `multiplier, shown` (ř. 124–130): 0,49 skryto, 0,5 a 2,0 ukázáno, 2,01 a 3,0 skryto. Historie dvou dávek 2,0 U při 300 g.

**Požadovaný assert contract:** Ukázané: `avg_second_dose` není `None` a `second_dose_basis` je `"scaled_above_usual_max"`, je-li dávka nad 2,0 U, jinak `"scaled_to_portion"`. Skryté: `avg_second_dose` je `None` a základ `"hidden_out_of_measured_range"`.

**Meze:** Pět parametrizovaných běhů. Docstring: historie jen na jedné porci dává pás 0,5 až 2,0; komentář R4 označuje změnu „k potvrzení“. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-160c29d07f5a524d"></a>
#### 5. Širší naměřený rozsah rozšíří bránu

**ID:** `SYMBOL-160c29d07f5a524d` · **Funkce:** `146–150` · **Původní název:** `test_wider_measured_range_widens_the_gate`

**Příprava:** Dávky 1,0 U při 150 g a 4,0 U při 600 g.

**Požadovaný assert contract:** Při násobiteli 4,0 je `avg_second_dose` vyplněná, při 4,1 je `None`.

**Meze:** Hodnotu ukázané dávky test nekontroluje. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-a75d67d08b812062"></a>
#### 6. Absolutní strop číslo skryje

**ID:** `SYMBOL-a75d67d08b812062` · **Funkce:** `153–160` · **Původní název:** `test_absolute_backstop_hides_the_number`

**Příprava:** Dvě dávky 16,0 U při 300 g, násobitel 2,0 (komentář: 32 U nad 30 U).

**Požadovaný assert contract:** `avg_second_dose` je `None` a `second_dose_basis` `"hidden_above_absolute_max"`.

**Meze:** Docstring uvádí změnu stropu druhé dávky z 10 U na 30 U v B2 (2. 10. 2026); samotnou hodnotu stropu ověřuje modul 4. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-1e5ca29a2380cc5f"></a>
#### 7. Drobná dávka se neukáže jako nula

**ID:** `SYMBOL-1e5ca29a2380cc5f` · **Funkce:** `163–167` · **Původní název:** `test_tiny_dose_is_not_shown_as_zero`

**Příprava:** Jedna dávka 0,02 U při 300 g, násobitel 1,0.

**Požadovaný assert contract:** `avg_second_dose` je `None` a základ `"hidden_below_minimum"`.

**Meze:** Hodnotu minima test neuvádí. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-90a445f69486b738"></a>
#### 8. Chybějící porce protokolu normalizaci zablokuje

**ID:** `SYMBOL-90a445f69486b738` · **Funkce:** `174–184` · **Původní název:** `test_missing_protocol_portion_blocks_normalization`

**Příprava:** Dávky 2,0, 3,0 a 4,0 U při porcích 300, `None` a 300 g, násobitel 2,0.

**Požadovaný assert contract:** `avg_second_dose` je 3,0 U (dosavadní prostý průměr), základ `"unscaled_missing_protocol_portions"` a `avg_second_dose_per_portion` `None`.

**Meze:** Docstring popisuje vědomou odchylku od první dávky, která protokol bez porce bere jako jednu katalogovou porci; tu tento případ neověřuje. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-553837e250a830c9"></a>
#### 9. Chybějící katalogová porce normalizaci zablokuje

**ID:** `SYMBOL-553837e250a830c9` · **Funkce:** `187–190` · **Původní název:** `test_missing_catalog_portion_blocks_normalization`

**Příprava:** Dávky 2,0 a 4,0 U při 300 g, katalog `None`, násobitel 2,0.

**Požadovaný assert contract:** `avg_second_dose` je 3,0 U a základ `"unscaled_no_catalog_portion"`.

**Meze:** Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-e8b2f55dc665eae9"></a>
#### 10. Bez kontextu porce se nic nemění

**ID:** `SYMBOL-e8b2f55dc665eae9` · **Funkce:** `194–201` · **Dekorátory:** ř. 193 · **Původní název:** `test_without_portion_context_behaviour_is_unchanged`

**Příprava:** Parametrizace `doses` (ř. 193): `[]`, `[2.0]`, `[2.0, 3.0]`, `[1.5, 2.5, 4.0]` a `[0.0, 2.0]`; porce, katalog i násobitel `None`.

**Požadovaný assert contract:** `avg_second_dose` je prostý průměr zaokrouhlený na 0,1 U (pro prázdný seznam `None`); u neprázdného seznamu je základ `"unscaled_no_portion_context"`.

**Meze:** Pět parametrizovaných běhů. Docstring mluví o chování do 2. 9. 2026; test ho porovnává s průměrem spočteným v testu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-2285c82ccd8b064e"></a>
#### 11. Nepoužitelný násobitel neškáluje

**ID:** `SYMBOL-2285c82ccd8b064e` · **Funkce:** `205–209` · **Dekorátory:** ř. 204 · **Původní název:** `test_unusable_multiplier_never_scales`

**Příprava:** Parametrizace `multiplier` (ř. 204): `None`, 0,0, −1,0, nekonečno a NaN; jedna dávka 2,0 U při 300 g.

**Požadovaný assert contract:** `avg_second_dose` je 2,0 U a základ `"unscaled_no_portion_context"`.

**Meze:** Docstring zmiňuje jen hodnotu `None` z brány kalkulačky; parametrizace pokrývá i nulu, záporné číslo, nekonečno a NaN. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-87077d2a65577ca1"></a>
#### 12. Nesmyslný vstup nevyhodí výjimku

**ID:** `SYMBOL-87077d2a65577ca1` · **Funkce:** `212–216` · **Původní název:** `test_garbage_input_does_not_raise`

**Příprava:** Dávky `"x"` a `None` při 300 g, násobitel 2,0.

**Požadovaný assert contract:** `avg_second_dose` je `None` a základ `"unscaled_error"`.

**Meze:** Výjimku test nechytá; projevila by se pádem testu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-b24a01b6dcc8010e"></a>
#### 13. Tvar prázdného výsledku je stálý

**ID:** `SYMBOL-b24a01b6dcc8010e` · **Funkce:** `219–223` · **Původní název:** `test_empty_result_shape_is_stable`

**Příprava:** Prázdné dávky i porce, násobitel 2,0.

**Požadovaný assert contract:** Množina klíčů výsledku se rovná klíčům `mps._SECOND_DOSE_EMPTY` a `avg_second_dose` je `None`.

**Meze:** Docstring tvrdí shodu klíčů ve všech větvích; test kontroluje jen prázdnou větev. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-7cb46ff1013a938b"></a>
#### 14. Větev s málem dat nese stejné klíče

**ID:** `SYMBOL-7cb46ff1013a938b` · **Funkce:** `226–236` · **Původní název:** `test_insufficient_data_branch_carries_the_same_keys`

**Příprava:** Bez volání funkce; čte konstantu `mps._SECOND_DOSE_EMPTY`.

**Požadovaný assert contract:** Klíče `_SECOND_DOSE_EMPTY` jsou podmnožinou osmi jmen `avg_second_dose`, `avg_second_dose_per_portion`, `second_dose_basis`, `second_dose_portion_multiplier`, `second_dose_measured_portion_range`, `second_dose_sample_count`, `second_dose_usual_max` a `second_dose_above_usual_max`.

**Meze:** Název a docstring mluví o větvi „málo dat“, test ale žádnou větev nespouští a požaduje jen podmnožinu. Komentář B8.4 (2. 10. 2026) přidává dva informační klíče „k potvrzení majitelem“. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-b9e2dd202ca9f33c"></a>
#### 15. Normalizace první dávky se nezměnila

**ID:** `SYMBOL-b9e2dd202ca9f33c` · **Funkce:** `243–252` · **Původní název:** `test_first_dose_normalization_is_byte_identical`

**Příprava:** Čtyři volání [`_normalize_first_doses`](../backend/bolus-pomocne.md#symbol-06ac69e2bc68c3e2).

**Požadovaný assert contract:** `[8.0, 4.0]` U při porcích 600 a 300 g s katalogem 300 g dá `[4.0, 4.0]`; `[6.0]` U bez porce s katalogem 300 g dá `[6.0]`; `[8.0]` při porci 2,0 bez katalogu dá `[4.0]`; `[None, "x"]` bez porcí a katalogu dá `[0.0, 0.0]`.

**Meze:** Docstring uvádí, že hodnoty jsou opsané z golden sekce H2b; zdroj golden modulu se zde nečetl. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-dd265cd1fef237dc"></a>
#### 16. Určení násobitele porce se nezměnilo

**ID:** `SYMBOL-dd265cd1fef237dc` · **Funkce:** `255–263` · **Původní název:** `test_portion_multiplier_resolution_is_unchanged`

**Příprava:** Dvě volání [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e).

**Požadovaný assert contract:** Porce 300 g při katalogu 300 g vrátí `(1.0, "catalog")`; porce 2,0 bez jednotek a katalogu vrátí `(2.0, "legacy_no_catalog")`.

**Meze:** Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-241bd3270cd20e7a"></a>
#### 17. Pizza číslo do navržené dávky nevstupuje

**ID:** `SYMBOL-241bd3270cd20e7a` · **Funkce:** `304–336` · **Původní název:** `test_pizza_still_does_not_enter_suggested_dose`

**Příprava:** Helper `_suggest` dvakrát: s „tichou“ detekcí (`detected` `False`) a s „hlasitou“ (detekováno, druhá dávka 9,9 U na porci i celkem, základ `scaled_to_portion`, odklad připomínky 60 min, zdroj `da.SOURCE_DETECTED`).

**Požadovaný assert contract:** Obě atrapy jsou spotřebované (`remaining` 0); `suggested_dose` je v obou bězích 5,5 U a shodují se `breakdown`, `midi_suggestion`, `icr_suggestion`, `dose_limited`, `warnings` a `midi_avg`. Uložené návrhy mají 5,5 U a hlasitý běh má `suggested_second_dose` 9,9 U.

**Meze:** Docstring: 5,5 U je hodnota golden #1 z [golden sady bolusové kalkulačky](davka-bolus-golden.md). Shoda dokládá nezávislost dávky na pizza čísle, ne její správnost. `suggested_second_dose` tichého běhu test nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-d2fad4c260670bec"></a>
#### 18. Kalkulačka předá detekci stejnou referenci porce

**ID:** `SYMBOL-d2fad4c260670bec` · **Funkce:** `339–354` · **Původní název:** `test_calculator_passes_the_same_reference_as_first_dose`

**Příprava:** `_suggest` s porcí 600, jednotkou `"g"` a katalogem 300 g; detekce vrací jen `detected` `False`.

**Požadovaný assert contract:** Zachycené argumenty detekce mají `catalog_portion_value` 300,0 a `portion_multiplier` přibližně 2,0; odpověď má `portion_multiplier` přibližně 2,0 a `portion_basis` `"catalog"`.

**Meze:** Přibližná rovnost `pytest.approx` s výchozí tolerancí. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-a4bfd7572659092e"></a>
#### 19. Bez katalogu se kontext předá dál

**ID:** `SYMBOL-a4bfd7572659092e` · **Funkce:** `357–361` · **Původní název:** `test_no_catalog_still_passes_context`

**Příprava:** `_suggest` s výchozí porcí 1,0 bez katalogu.

**Požadovaný assert contract:** Detekce dostane `catalog_portion_value` `None` a `portion_multiplier` 1,0.

**Meze:** Komentář: násobitel odpovídá větvi `legacy_no_catalog`; základ odpovědi test nekontroluje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-second-dose-portion-2026-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_second_dose_portion_2026_09.py` · **Umístění:** `1–361` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje původní chybu (prostý průměr druhých bolusů bez normalizace na porci), čtyři hlídané oblasti A až D a příkaz ke spuštění; jde o projektový pokyn, ne o zde provedený běh. Importuje `statistics` jako `pystats`, `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs` a `delayed_absorption` jako `da`. Konstanta `CAT` (ř. 58). Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-71afcdf4a2ca36fe"></a>
#### `setup_schema`

**ID:** `SYMBOL-71afcdf4a2ca36fe` · **Umístění:** `52–54` · **Dekorátory:** ř. 51 · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 51), která jen předá řízení (`yield`). Podle docstringu modul reálnou DB nepotřebuje. Přepisovaná fixture z `conftest.py` se nečetla. Žádný případ ji nežádá jménem.

<a id="symbol-144621ad670b7228"></a>
#### `_norm`

**ID:** `SYMBOL-144621ad670b7228` · **Umístění:** `61–67` · **Role:** pomocná definice

Zavolá [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) se seznamem druhých dávek, porcemi protokolů, katalogovou porcí (výchozí `CAT`, 300,0 g) a násobitelem porce (výchozí `None`). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md). Použití: 13 z 19 případů modulu ([`test_double_portion_doubles_second_dose`](#symbol-3bd0e4302d5f3799), [`test_history_is_normalized_to_catalog_portion`](#symbol-e1377e6c8ee5fd09), [`test_second_dose_scales_exactly_like_first_dose`](#symbol-57757221770e4e39), [`test_extrapolation_gate`](#symbol-a35526ec7bdbc58c), [`test_wider_measured_range_widens_the_gate`](#symbol-160c29d07f5a524d), [`test_absolute_backstop_hides_the_number`](#symbol-a75d67d08b812062), [`test_tiny_dose_is_not_shown_as_zero`](#symbol-1e5ca29a2380cc5f), [`test_missing_protocol_portion_blocks_normalization`](#symbol-90a445f69486b738), [`test_missing_catalog_portion_blocks_normalization`](#symbol-553837e250a830c9), [`test_without_portion_context_behaviour_is_unchanged`](#symbol-e8b2f55dc665eae9), [`test_unusable_multiplier_never_scales`](#symbol-2285c82ccd8b064e), [`test_garbage_input_does_not_raise`](#symbol-87077d2a65577ca1), [`test_empty_result_shape_is_stable`](#symbol-b24a01b6dcc8010e)).

<a id="symbol-ff1e5fb50c87b99f"></a>
#### `_golden_db`

**ID:** `SYMBOL-ff1e5fb50c87b99f` · **Umístění:** `266–276` · **Role:** pomocná definice

Atrapa [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se sedmi výsledky, podle docstringu stejně jako golden #1: smíšený inzulin 0, pět úspěšných protokolů [`_proto`](davka-bolus-golden.md#symbol-161448da39195723)`(6.0)`, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) (komentář: ISF 2,0 mmol/l/U, cíl 6,0 mmol/l), sonda přiřazeného IOB 0, prázdné TDD, G10 0 a prázdná historie protokolů. Použití: v definici [`_suggest`](#symbol-a1398eaaf676c494).

<a id="symbol-a1398eaaf676c494"></a>
#### `_suggest`

**ID:** `SYMBOL-a1398eaaf676c494` · **Umístění:** `279–301` · **Role:** pomocná definice

Nahradí `detect_delayed_absorption` lokální funkcí `_fake_detect` a serverový IOB atrapou [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60)`(1.5)` a zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad `_golden_db()` pro uživatele 1, jídlo 10, zadanou porci, CGM 8,0 mmol/l, IOB 1,5 U, stabilní trend a čerstvý čas CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a) s dalšími klíčovými argumenty. Vrátí trojici odpověď, atrapa DB a zachycené argumenty detekce. Vazba: [CALC-DAVKA](../../medicina/davka.md). Použití: 3 z 19 případů modulu ([`test_pizza_still_does_not_enter_suggested_dose`](#symbol-241bd3270cd20e7a), [`test_calculator_passes_the_same_reference_as_first_dose`](#symbol-d2fad4c260670bec), [`test_no_catalog_still_passes_context`](#symbol-a4bfd7572659092e)).

<a id="symbol-ba21f122c464c9b6"></a>
#### `_suggest._fake_detect`

**ID:** `SYMBOL-ba21f122c464c9b6` · **Umístění:** `286–288` · **Role:** pomocná definice · **Vlastník:** [`_suggest`](#symbol-a1398eaaf676c494)

Náhrada [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d): uloží klíčové argumenty do `captured` a vrátí kopii zadaného výsledku `pizza`. Použití: uvnitř vlastníka na ř. 290.

## Modul 4: `test_strop_davky_30u_2026_10_02.py`

**Zdroj:** `backend/tests/test_strop_davky_30u_2026_10_02.py`

Serverový modul B2 a B2.1 (medicínský audit 2026-10) hlídá stropy dávky: tvrdých 30 U (`G_abs_cap`), upozornění nad 40 % TDD (`G_tdd40_warning`) bez snížení dávky, strop aktivního inzulinu G2 jen při IOB nad 0 s vysvětlením bez čísla dávky bez stropu, strop druhé dávky 30 U a záznam „odkryl strop“ jen při prvním klepnutí. Docstring cituje rozhodnutí majitele K13, O1, O7 a NOC-OTAZKY A1 (B5 až B9) a modelové situace z runbooku (TDD asi 40 U, 40 % = 16 U). Testy volají [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb), [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02), [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6), [`_uplatni_strop_iob`](../backend/bolus-omezeni-iob.md#symbol-65df8b0a4366e374), [`zaznamenat_odkryti_stropu`](../backend/bolus-potvrzeni-korekce.md#symbol-08e0c5a198964e1f) a [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656); texty čte `_TR = translator("cs")`. Dávky, IOB a TDD jsou v U (TDD v U/den), glykemie v mmol/l, sacharidy v g. Konstanta `_TR` (ř. 64) nemá vlastní identitu. Obsah souboru se od zmrazeného snímku z 23. 10. 2026 liší při stejném počtu řádků a stejných rozsazích identit; rozsahy jsou čerstvé ze zdroje. Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116), [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723), [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e), [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) a [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) a autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791). Jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); zdroj golden modulu se v tomto balíku znovu nečetl. Žádný případ nežádá fixture z `conftest.py`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-b29e023e618f1917"></a>
#### 1. 18 U bez aktivního inzulinu zůstane 18 U s upozorněním

**ID:** `SYMBOL-b29e023e618f1917` · **Funkce:** `109–137` · **Původní název:** `test_18u_bez_aktivniho_inzulinu_zustane_18u_s_upozornenim_2026_10_02`

**Příprava:** Fixture `bez_pizzy`, serverový IOB [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60)`(0.0)`, `_midi_db(18.0, tdd_den=40.0)` a `_navrh` s IOB 0 a CGM 6,0 mmol/l.

**Požadovaný assert contract:** Návrh je 18,0 U. `dose_limited`: `warned` `True`, `limited` i `changed` `False`, `severity` `"warning"` a jediná událost `{"guardrail": "G_tdd40_warning", "kind": "warning", "from_u": 18.0, "to_u": 18.0, "limit_u": 16.0}`. Zpráva se rovná textu `bolus.tdd40_warning` pro 18,0 a 16,0 U, obsahuje `18,0 U`, `16,0 U` a `Appka dávku nesnížila` a je první položkou `warnings`. `guardrails_applied` obsahuje `G_tdd40_warning`, ne `G2_kombiob_limit`; `iob_strop` je `None`; uložený návrh má 18,0 U a v `guardrails_triggered` `G_tdd40_warning`; atrapa je spotřebovaná.

**Meze:** Docstring popisuje stav před B2 (16 U a varování o stropu) jako historii. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-4053ed14d47eb83f"></a>
#### 2. První dávka 12 U k pizze beze změny

**ID:** `SYMBOL-4053ed14d47eb83f` · **Funkce:** `140–151` · **Původní název:** `test_pizza_prvni_davka_12u_beze_zmeny_2026_10_02`

**Příprava:** Fixture `bez_pizzy`, IOB 0, historie 12,0 U a TDD 40 U/den.

**Požadovaný assert contract:** Návrh je 12,0 U, `severity` `"none"`, `warned` `False`, `events` prázdné, `G_tdd40_warning` není v `guardrails_applied` a text `bolus.tdd40_unknown` není ve `warnings`; atrapa je spotřebovaná.

**Meze:** Slovo „pizza“ v názvu označuje jídlo; detekci druhé dávky fixture `bez_pizzy` vypíná. Docstring řadí případ ke kontrolám, které projdou i před B2. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-eb809622b4f43b9e"></a>
#### 3. 35 U se srazí na 30 U i při TDD 100

**ID:** `SYMBOL-eb809622b4f43b9e` · **Funkce:** `154–168` · **Původní název:** `test_35u_srazi_na_30u_i_pri_tdd_100_2026_10_02`

**Příprava:** Historie 35,0 U, TDD 100 U/den, IOB 0.

**Požadovaný assert contract:** Návrh je 30,0 U; `limited` `True`, `severity` `"critical"`, jediná událost `G_abs_cap` a `warned` `False` (komentář: 30 U pod 40 U, tedy 40 % z TDD 100 U/den); zpráva obsahuje `35,0 U` i `30,0 U` a `G_abs_cap` je v `guardrails_applied`.

**Meze:** Docstring popisuje stav před B2 (20 U) jako historii. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-bccd976d3e8de4d2"></a>
#### 4. 35 U při TDD 40: strop 30 U a upozornění

**ID:** `SYMBOL-bccd976d3e8de4d2` · **Funkce:** `171–182` · **Původní název:** `test_35u_pri_tdd_40_strop_30u_a_upozorneni_2026_10_02`

**Příprava:** Historie 35,0 U, TDD 40 U/den, IOB 0.

**Požadovaný assert contract:** Návrh 30,0 U, `severity` `"critical"` (komentář: strop má přednost), `limited` i `warned` `True` a zpráva obsahuje text `bolus.tdd40_warning` pro 30,0 a 16,0 U.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-251fdf5af6e09b3e"></a>
#### 5. Bez TDD zůstane 25 U a řekne proč

**ID:** `SYMBOL-251fdf5af6e09b3e` · **Funkce:** `185–198` · **Původní název:** `test_bez_tdd_25u_zustane_25u_a_rekne_proc_2026_10_02`

**Příprava:** Historie 25,0 U bez dávek pro TDD (`tdd_den=None`), IOB 0.

**Požadovaný assert contract:** Návrh je 25,0 U a `severity` `"none"`; ve `warnings` je právě jednou text `bolus.tdd40_unknown`, který zní `Denní dávku zatím neznám — kontrola 40 % neběží.`.

**Meze:** Docstring popisuje stav před B2 (20 U bez věty) jako historii. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-fc9094d552fdfdbd"></a>
#### 6. Jídlo bez historie se 400 g: 30 U s upozorněním

**ID:** `SYMBOL-fc9094d552fdfdbd` · **Funkce:** `201–225` · **Původní název:** `test_jidlo_bez_historie_400g_je_30u_s_upozornenim_2026_10_02`

**Příprava:** Vlastní atrapa [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s osmi výsledky: smíšený inzulin 0, žádná historie, profil, sonda IOB 0, TDD 40 U/den z [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e)`(40.0, 14)`, G10 0, prázdná historie protokolů a ruční ICR 10,0 g/U; `_navrh` se 400 g sacharidů.

**Požadovaný assert contract:** `primary_source` je `"icr"`, návrh 30,0 U, události `["G_abs_cap", "G_tdd40_warning"]`, `severity` `"critical"`, `warned` `True` a zpráva obsahuje slovo `porci`; atrapa je spotřebovaná.

**Meze:** Komentář: 40 U z ICR, G1 (dvojnásobek dávky z ICR, 80 U) nezasáhne, G_abs srazí na 30 U; mezikroky test neověřuje. Vazba: [CALC-ICR](../../medicina/isf.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-68bc39e20834c3f3"></a>
#### 7. G2 zasahuje jen při aktivním inzulinu

**ID:** `SYMBOL-68bc39e20834c3f3` · **Funkce:** `232–249` · **Původní název:** `test_g2_jen_pri_aktivnim_inzulinu_2026_10_02`

**Příprava:** Dvě volání [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s dávkou 18,0 U, CGM 6,0 mmol/l, TDD 40 U/den, bez relativního stropu, s IOB 0,0 a 0,1 U.

**Požadovaný assert contract:** Při IOB 0 vrátí 18,0 U, `G2_kombiob_limit` není mezi ochranami a limity obsahují jen `G_tdd40_warning`. Při IOB 0,1 U vrátí 15,9 U, `G2_kombiob_limit` je mezi ochranami a limity obsahují jen `G2_kombiob_limit` (komentář: po G2 je dávka pod 40 %).

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-17fcf800b869a377"></a>
#### 8. Hranice 40 % je ostrá

**ID:** `SYMBOL-17fcf800b869a377` · **Funkce:** `252–260` · **Původní název:** `test_upozorneni_40_procent_hranice_ostra_2026_10_02`

**Příprava:** Smyčka přes dávky 16,0 a 16,1 U při TDD 40 U/den a IOB 0.

**Požadovaný assert contract:** Při 16,0 U jsou limity prázdné, při 16,1 U obsahují `G_tdd40_warning`.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-f266f55260f1c404"></a>
#### 9. Obsah záznamu upozornění 40 %

**ID:** `SYMBOL-f266f55260f1c404` · **Funkce:** `263–286` · **Původní název:** `test_upozorneni_40_procent_payload_2026_10_02`

**Příprava:** Ručně sestavené limity pro [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6): nejdřív jen `G_tdd40_warning` (18,0 U, limit 16,0 U), potom `G4_low_glucose_warning` (25,0 → 20,0 U) a `G_tdd40_warning` (20,0 U).

**Požadovaný assert contract:** Jen upozornění: `warned` `True`, `severity` `"warning"`, `limited`, `adjusted` i `changed` `False` a zpráva je text `bolus.tdd40_warning` pro 18,0 a 16,0 U. S G4: `severity` `"warning"`, `adjusted` i `warned` `True` a zpráva obsahuje `20,0 U je víc než 40 %` i `25,0 U → 20,0 U`.

**Meze:** Komentář: upozornění má přednost před „notice“. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-ce97540138ef5c7c"></a>
#### 10. Box G2 bez čísla dávky bez stropu

**ID:** `SYMBOL-ce97540138ef5c7c` · **Funkce:** `293–318` · **Původní název:** `test_g2_box_bez_cisla_bez_stropu_2026_10_02`

**Příprava:** Serverový IOB 6,0 U, historie 18,0 U, TDD 40 U/den a `_navrh` s IOB 6,0 U (docstring: výpočet 12 U, strop na 10 U).

**Požadovaný assert contract:** Návrh 10,0 U. `iob_strop` má `davka_bez_stropu` 12,0 U, `davka_se_stropem` 10,0 U, `strop_u` 16,0 U a `na_strope` `False`; `text` se rovná `bolus.iob_strop_varovani` (cap 10,0 U, IOB 6,0 U, strop 16,0 U), začíná `🛑 Strop aktivního inzulinu: 10,0 U.`, obsahuje `6,0 U` a `(16,0 U)` a neobsahuje `12,0`. `text_odkryti` se rovná `bolus.iob_strop_odkryti` (12,0 a 10,0 U) a obsahuje `Bez stropu appka spočítala 12,0 U` a `zůstává 10,0 U`. Žádná položka `warnings` neobsahuje `12,0` a první z nich je `text` boxu; `dose_limited` má `original_dose` 12,0 U a `warned` `False`; atrapa je spotřebovaná.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-71afc10f10967449"></a>
#### 11. Na stropu začíná text nulou

**ID:** `SYMBOL-71afc10f10967449` · **Funkce:** `321–334` · **Původní název:** `test_g2_na_strope_text_zacina_nulou_2026_10_02`

**Příprava:** [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s dávkou 3,0 U, IOB 17,0 U a TDD 40 U/den, potom [`_uplatni_strop_iob`](../backend/bolus-omezeni-iob.md#symbol-65df8b0a4366e374) se stejnými limity.

**Požadovaný assert contract:** Dávka je 0,0 U a `na_strope` `True`; `text` začíná `🛑 0 U — aktivní inzulin je na stropu.` a neobsahuje `3,0`; `text_odkryti` obsahuje `Bez stropu appka spočítala 3,0 U` a `davka_bez_stropu` je 3,0 U.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-63f909e84b2a37d0"></a>
#### 12. Zpráva G2 bez čísla „z“

**ID:** `SYMBOL-63f909e84b2a37d0` · **Funkce:** `337–358` · **Původní název:** `test_dose_limited_g2_bez_cisla_z_2026_10_02`

**Příprava:** [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s 12,0 U, IOB 6,0 U a TDD 40 U/den; [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6) česky; druhé volání ochran se seznamem `warnings` a `locale="cs"`.

**Požadovaný assert contract:** Ochrany vrátí 10,0 U. Zpráva je přesně `⚠️ Dávku omezil strop aktivního inzulinu (40 % denní dávky) na 10,0 U.`, `original_dose` je 12,0 U a `severity` `"critical"`. První drobná hláška začíná `IOB + dávka by překročily 16,0 U` a neobsahuje `12,0`.

**Meze:** Docstring cituje očekávanou zprávu s desetinnou tečkou („na 10.0 U“), aserce vyžaduje čárku (`10,0 U`); platí kód. Rozpor eviduje FIND-D3-1340. Komentář U6-6 (13. 10. 2026) uvádí změnu diakritiky drobné hlášky. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-b8e650372bc7e4ba"></a>
#### 13. Strop druhé dávky 30 U

**ID:** `SYMBOL-b8e650372bc7e4ba` · **Funkce:** `372–383` · **Původní název:** `test_druha_davka_strop_30u_2026_10_02`

**Příprava:** Helper `_druha` s porcí 300 g a násobitelem 1,0.

**Požadovaný assert contract:** `mps.SECOND_DOSE_ABSOLUTE_MAX_U` je 30,0 U. Dávka 10,5 U se ukáže se základem `"scaled_to_portion"`, 17,0 U se ukáže a 31,0 U je skrytá (`None`, `"hidden_above_absolute_max"`).

**Meze:** Komentáře: dřív skryto nad 10 U; upozornění 40 % TDD u druhé dávky až v B8.4. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-8f6fe4e611202e69"></a>
#### 14. Odkrytí stropu se zapíše jen při prvním klepnutí

**ID:** `SYMBOL-8f6fe4e611202e69` · **Funkce:** `390–409` · **Původní název:** `test_odkryti_stropu_zapise_jen_prvni_klepnuti_2026_10_02`

**Příprava:** Návrh `SimpleNamespace` s ID 5, uživatelem 1 a `strop_odkryt_at` `None`; atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) s jedním výsledkem; časy 2. 10. 2026 8:00 a 9:00 UTC.

**Požadovaný assert contract:** První volání [`zaznamenat_odkryti_stropu`](../backend/bolus-potvrzeni-korekce.md#symbol-08e0c5a198964e1f) vrátí `status` `"ok"` a `first` `True`, nastaví `strop_odkryt_at` na 8:00 a atrapa zaznamená commit. Druhé volání vrátí `first` `False`, čas se nepřepíše a commit neproběhne. Pro uživatele 2 a výsledek `None` je `status` `"not_found"`.

**Meze:** Bez vazby na CALC: auditní záznam klepnutí bez medicínské hodnoty. Atribut `committed` patří atrapě golden sady.

<a id="symbol-01ec74d06120f400"></a>
#### 15. Endpoint a sloupec pro odkrytí stropu existují

**ID:** `SYMBOL-01ec74d06120f400` · **Funkce:** `412–418` · **Původní název:** `test_odkryti_stropu_endpoint_a_sloupec_existuji_2026_10_02`

**Příprava:** Import modelu `BolusSuggestion` a routeru `routers.bolus_calculator` uvnitř testu.

**Požadovaný assert contract:** Model má nullable sloupec `strop_odkryt_at` a některá cesta routeru končí na `/strop-odkryt`.

**Meze:** Bez vazby na CALC: existence sloupce a cesty, ne jejich chování.

<a id="symbol-7ad63b44c6e79a80"></a>
#### 16. Migrace 0096 navazuje na 0095 a je aditivní

**ID:** `SYMBOL-7ad63b44c6e79a80` · **Funkce:** `421–432` · **Původní název:** `test_migrace_0096_navazuje_na_0095_a_je_aditivni_2026_10_02`

**Příprava:** Načte a vykoná `migrations/versions/0096_strop_odkryt.py` přes `importlib` a přečte jeho text.

**Požadovaný assert contract:** Revize je `("0096", "0095")`, text obsahuje `nullable=True` a neobsahuje `server_default`.

**Meze:** Bez vazby na CALC: schéma migrace; vykonání modulu není běh proti DB.

<a id="symbol-db1644f62a021787"></a>
#### 17. Texty B2 česky i anglicky

**ID:** `SYMBOL-db1644f62a021787` · **Funkce:** `439–455` · **Původní název:** `test_texty_b2_cs_en_2026_10_02`

**Příprava:** [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) pro `cs` (`_TR`) a `en`; sedm klíčů s argumenty: `bolus.tdd40_warning`, `bolus.tdd40_unknown`, `bolus.iob_strop_varovani`, `bolus.iob_strop_varovani_nula`, `bolus.iob_strop_odkryti`, `bolus.dose_limited.iob_strop` a `bolus.limit.G_tdd40_warning`.

**Požadovaný assert contract:** Oba překladače vrátí pro sedm klíčů neprázdný text. Český `bolus.iob_strop_varovani` (cap 10,0 U, IOB 6,0 U, strop 16,0 U) obsahuje `Strop aktivního inzulinu: 10,0 U` a `dávkou na dávku`.

**Meze:** Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-strop-davky-30u-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_strop_davky_30u_2026_10_02.py` · **Umístění:** `1–455` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vyjmenovává rozhodnutí majitele, seznam testů, které „dnes spadnou → po opravě projdou“ na kódu před B2, a dvě kontroly, které projdou i dnes; jde o historické tvrzení a projektový pokyn ke spuštění, ne o zde provedený běh. Importuje `meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs` a [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65). Konstanta `_TR` (ř. 64). Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-424ff2a8ba80c048"></a>
#### `setup_schema`

**ID:** `SYMBOL-424ff2a8ba80c048` · **Umístění:** `68–70` · **Dekorátory:** ř. 67 · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 67), která jen předá řízení (`yield`). Podle docstringu testy reálnou DB nepotřebují, jako golden sada; obdobnou náhradu má [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55). Přepisovaná fixture z `conftest.py` se nečetla. Žádný případ ji nežádá jménem.

<a id="symbol-2ade33f14c7ec3ab"></a>
#### `_midi_db`

**ID:** `SYMBOL-2ade33f14c7ec3ab` · **Umístění:** `73–87` · **Role:** pomocná definice

Atrapa [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) pro větev MIDI bez sacharidů se sedmi výsledky v pořadí golden E podle docstringu: smíšený inzulin 0, pět protokolů [`_proto`](davka-bolus-golden.md#symbol-161448da39195723)`(historie_u)`, profil [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) (komentář: ISF 2,0 mmol/l/U, cíl 6,0 mmol/l), sonda přiřazeného IOB 0, TDD z [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e)`(tdd_den, 14)` (docstring: průměrná denní dávka v U/den za 14 dní; `None` znamená neznámé TDD), G10 0 a prázdná historie protokolů. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md). Použití: 6 z 17 případů modulu ([`test_18u_bez_aktivniho_inzulinu_zustane_18u_s_upozornenim_2026_10_02`](#symbol-b29e023e618f1917), [`test_pizza_prvni_davka_12u_beze_zmeny_2026_10_02`](#symbol-4053ed14d47eb83f), [`test_35u_srazi_na_30u_i_pri_tdd_100_2026_10_02`](#symbol-eb809622b4f43b9e), [`test_35u_pri_tdd_40_strop_30u_a_upozorneni_2026_10_02`](#symbol-bccd976d3e8de4d2), [`test_bez_tdd_25u_zustane_25u_a_rekne_proc_2026_10_02`](#symbol-251fdf5af6e09b3e), [`test_g2_box_bez_cisla_bez_stropu_2026_10_02`](#symbol-ce97540138ef5c7c)).

<a id="symbol-6c65a5c8854dff96"></a>
#### `_navrh`

**ID:** `SYMBOL-6c65a5c8854dff96` · **Umístění:** `90–97` · **Role:** pomocná definice

Zavolá [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) pro uživatele 1, jídlo 10, porci 1,0, CGM (výchozí 6,0 mmol/l), IOB (výchozí 0,0 U), stabilní trend, volitelné sacharidy v g a čerstvý čas CGM z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a). Použití: 7 z 17 případů modulu ([`test_18u_bez_aktivniho_inzulinu_zustane_18u_s_upozornenim_2026_10_02`](#symbol-b29e023e618f1917), [`test_pizza_prvni_davka_12u_beze_zmeny_2026_10_02`](#symbol-4053ed14d47eb83f), [`test_35u_srazi_na_30u_i_pri_tdd_100_2026_10_02`](#symbol-eb809622b4f43b9e), [`test_35u_pri_tdd_40_strop_30u_a_upozorneni_2026_10_02`](#symbol-bccd976d3e8de4d2), [`test_bez_tdd_25u_zustane_25u_a_rekne_proc_2026_10_02`](#symbol-251fdf5af6e09b3e), [`test_jidlo_bez_historie_400g_je_30u_s_upozornenim_2026_10_02`](#symbol-fc9094d552fdfdbd), [`test_g2_box_bez_cisla_bez_stropu_2026_10_02`](#symbol-ce97540138ef5c7c)).

<a id="symbol-c8c808634b8e4dd0"></a>
#### `bez_pizzy`

**ID:** `SYMBOL-c8c808634b8e4dd0` · **Umístění:** `101–102` · **Dekorátory:** ř. 100 · **Role:** pomocná definice

Fixture (dekorátor na ř. 100), která přes `monkeypatch` nahradí `detect_delayed_absorption` atrapou [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6). Použití: 7 z 17 případů modulu ([`test_18u_bez_aktivniho_inzulinu_zustane_18u_s_upozornenim_2026_10_02`](#symbol-b29e023e618f1917), [`test_pizza_prvni_davka_12u_beze_zmeny_2026_10_02`](#symbol-4053ed14d47eb83f), [`test_35u_srazi_na_30u_i_pri_tdd_100_2026_10_02`](#symbol-eb809622b4f43b9e), [`test_35u_pri_tdd_40_strop_30u_a_upozorneni_2026_10_02`](#symbol-bccd976d3e8de4d2), [`test_bez_tdd_25u_zustane_25u_a_rekne_proc_2026_10_02`](#symbol-251fdf5af6e09b3e), [`test_jidlo_bez_historie_400g_je_30u_s_upozornenim_2026_10_02`](#symbol-fc9094d552fdfdbd), [`test_g2_box_bez_cisla_bez_stropu_2026_10_02`](#symbol-ce97540138ef5c7c)).

<a id="symbol-51792916cab4a50d"></a>
#### `_druha`

**ID:** `SYMBOL-51792916cab4a50d` · **Umístění:** `365–369` · **Role:** pomocná definice

Zavolá [`_normalize_second_dose`](../backend/protokoly-jidel.md#symbol-0a33e5d7475e1656) se zadanými dávkami, porcí 300 g u každé z nich, katalogem 300 g a násobitelem (výchozí 1,0). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md). Použití: 1 z 17 případů modulu ([`test_druha_davka_strop_30u_2026_10_02`](#symbol-b8e650372bc7e4ba)).

## Modul 5: `test_u2_f1_2_smazane_jidlo_2026_10_07.py`

**Zdroj:** `backend/tests/test_u2_f1_2_smazane_jidlo_2026_10_07.py`

Serverový modul U2-F1-2 (7. 10. 2026, „Zmrzlina 404“) hlídá, že záznam jídla s odkazem na měkce smazanou vlastní položku katalogu server přijme: [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) i [`SyncService.push_meal_events`](../backend/sync.md#symbol-27362d58ecd723e9) hledají položku přes [`MealRepository.get_by_id_any_state`](../backend/katalog-uloziste.md#symbol-e875075fedbd1428), zatímco [`MealRepository.get_by_id`](../backend/katalog-uloziste.md#symbol-06a67d0eefdccc0a) a výpisy katalogu dál vracejí jen aktivní položky. Pojistky: cizí nebo neexistující `meal_id` dává při vytvoření 404 `MEAL_NOT_FOUND` a při synchronizaci se neuloží; úprava záznamu ([`MealEventService.update`](../backend/udalosti-jidel-sluzba.md#symbol-65c1e71c7f02f8cf)) nepadá. Služby se staví přes `object.__new__` s falešnými repozitáři, které podle docstringu mají stejnou sémantiku filtrů jako skutečné dotazy; skutečné dotazy `MealRepository` se kompilují do textu SQL atrapou `_ZachytDb`. Konstanty `MAJITEL` = 1 a `CIZI` = 2 (ř. 40–41) nemají vlastní identitu. Nemá medicínské hodnoty. Žádný případ nežádá fixture z `conftest.py`. Docstring uvádí běh bez DB s `--noconftest`. Nemá asynchronní testy; korutiny spouští `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-9cd7e6a19d3bd2a6"></a>
#### 1. Vytvoření přijme vlastní smazanou položku

**ID:** `SYMBOL-9cd7e6a19d3bd2a6` · **Funkce:** `162–170` · **Původní název:** `test_create_prijme_vlastni_smazanou_polozku_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; služba `_sluzba(_katalog())`; `_create(110)` pro majitele (110 je smazaná vlastní „Zmrzlina“ v kategorii 7).

**Požadovaný assert contract:** Záznam z [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) má `meal_name_snapshot` „Zmrzlina“, `category_snapshot` „Dezerty“ a `meal_id` 110 a falešný repozitář založil právě jeden záznam.

**Meze:** Bez vazby na CALC: zápis historie jídla bez medicínské hodnoty. Docstring popisuje 404 na HEAD v době vzniku jako historii.

<a id="symbol-141a07820ce5b577"></a>
#### 2. Vytvoření přijme i druhou smazanou Zmrzlinu

**ID:** `SYMBOL-141a07820ce5b577` · **Funkce:** `173–176` · **Původní název:** `test_create_prijme_i_druhou_smazanou_zmrzlinu_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; `_create(132)` (smazaná vlastní bez kategorie).

**Požadovaný assert contract:** Dvojice `(meal_id, meal_name_snapshot)` je `(132, "Zmrzlina")`.

**Meze:** Bez vazby na CALC: zápis historie jídla.

<a id="symbol-299289a8241fb9e2"></a>
#### 3. Cizí nebo neexistující položka dál dává 404

**ID:** `SYMBOL-299289a8241fb9e2` · **Funkce:** `180–188` · **Dekorátory:** ř. 179 · **Původní název:** `test_create_cizi_nebo_neexistujici_dal_404_2026_10_07`

**Příprava:** Fixture `bez_pozadi`. Parametrizace `meal_id` (ř. 179): 300 (cizí aktivní), 301 (cizí smazaná) a 999999 (neexistující).

**Požadovaný assert contract:** Vytvoření vyhodí `HTTPException` se `status_code` 404 a `detail` `AppError.MEAL_NOT_FOUND`; nic se nezaloží.

**Meze:** Bez vazby na CALC: pojistka vlastnictví záznamu. Tři parametrizované běhy; docstring: oprava neotevírá odkaz mezi účty.

<a id="symbol-32fceb0ccbc7502a"></a>
#### 4. Aktivní položka beze změny

**ID:** `SYMBOL-32fceb0ccbc7502a` · **Funkce:** `191–194` · **Původní název:** `test_create_aktivni_polozka_beze_zmeny_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; `_create(200)`.

**Požadovaný assert contract:** Dvojice `(meal_id, meal_name_snapshot)` je `(200, "Rohlík")`.

**Meze:** Bez vazby na CALC: zápis historie jídla.

<a id="symbol-0b1be55f60e18c0e"></a>
#### 5. Bez meal_id s vlastním názvem beze změny

**ID:** `SYMBOL-0b1be55f60e18c0e` · **Funkce:** `197–205` · **Původní název:** `test_create_bez_meal_id_s_override_beze_zmeny_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; [`MealEventCreate`](../backend/udalosti-jidel-format.md#symbol-2c1460f97c50da48) bez `meal_id` s `meal_name_override` „Improvizace“, porcí 1,0 „porce“, časem `_ts()` a novým klíčem idempotence.

**Požadovaný assert contract:** `meal_id` je `None` a `meal_name_snapshot` „Improvizace“.

**Meze:** Bez vazby na CALC: zápis historie jídla.

<a id="symbol-1eabcd34411fa8d3"></a>
#### 6. Synchronizace přijme vlastní smazanou položku

**ID:** `SYMBOL-1eabcd34411fa8d3` · **Funkce:** `225–233` · **Původní název:** `test_sync_prijme_vlastni_smazanou_polozku_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; `_sync(_katalog())` a [`SyncService.push_meal_events`](../backend/sync.md#symbol-27362d58ecd723e9) s `_push(110)` pro majitele.

**Požadovaný assert contract:** `accepted` je 1 a `conflicts` prázdné; založený záznam má `meal_id` 110 a `meal_name_snapshot` „Zmrzlina“.

**Meze:** Bez vazby na CALC: synchronizace záznamu. Docstring popisuje dřívější zahození vazby a název „Unknown“ (DK11) jako historii.

<a id="symbol-1eaa31ecd275a0d8"></a>
#### 7. Synchronizace dál neuloží cizí nebo neexistující položku

**ID:** `SYMBOL-1eaa31ecd275a0d8` · **Funkce:** `237–243` · **Dekorátory:** ř. 236 · **Původní název:** `test_sync_cizi_nebo_neexistujici_dal_none_2026_10_07`

**Příprava:** Fixture `bez_pozadi`. Parametrizace `meal_id` (ř. 236): 300, 301 a 999999; jeden `_push`.

**Požadovaný assert contract:** Založený záznam má `meal_id` `None` a `meal_name_snapshot` `"Unknown"`.

**Meze:** Bez vazby na CALC: pojistka B6. Počet přijatých záznamů test nekontroluje; tři parametrizované běhy.

<a id="symbol-8c079bbbff96ab4f"></a>
#### 8. Synchronizace aktivní položky beze změny

**ID:** `SYMBOL-8c079bbbff96ab4f` · **Funkce:** `246–250` · **Původní název:** `test_sync_aktivni_polozka_beze_zmeny_2026_10_07`

**Příprava:** Fixture `bez_pozadi`; `_push(200)`.

**Požadovaný assert contract:** Založený záznam má dvojici `(meal_id, meal_name_snapshot)` `(200, "Rohlík")`.

**Meze:** Bez vazby na CALC: synchronizace záznamu.

<a id="symbol-5d82c912e8b4c711"></a>
#### 9. Úprava záznamu se smazanou položkou nepadá

**ID:** `SYMBOL-5d82c912e8b4c711` · **Funkce:** `255–277` · **Původní název:** `test_update_se_smazanou_polozkou_nepada_2026_10_07`

**Příprava:** Fixture `bez_pozadi` a `monkeypatch`; repozitář záznamů má nahrazené `get_by_id` lokální `_get` (starý záznam 5 s `meal_id` 110) a `update` lokální `_upd`; `prestav_po_zmene_jidla` nahrazuje `_nic`. Volá [`MealEventService.update`](../backend/udalosti-jidel-sluzba.md#symbol-65c1e71c7f02f8cf) s porcí 2,0.

**Požadovaný assert contract:** Výsledný záznam má `portion_value` 2,0 a `meal_id` 110.

**Meze:** Bez vazby na CALC: úprava záznamu. Docstring: úprava nikdy 404 nedávala a tento bod ji neměnil; test je pojistka.

<a id="symbol-9134435bccd4b3a4"></a>
#### 10. Dotaz any_state hlídá vlastníka bez is_active

**ID:** `SYMBOL-9134435bccd4b3a4` · **Funkce:** `314–318` · **Původní název:** `test_any_state_hlida_vlastnika_bez_is_active_2026_10_07`

**Příprava:** Helper `_sql` s metodou `get_by_id_any_state`, ID 110 a majitelem.

**Požadovaný assert contract:** Podmínka WHERE obsahuje `meals.user_id = 1` a `meals.id = 110` a neobsahuje `is_active`.

**Meze:** Bez vazby na CALC: kompilovaný text SQL [`MealRepository.get_by_id_any_state`](../backend/katalog-uloziste.md#symbol-e875075fedbd1428), ne běh proti DB.

<a id="symbol-ffc83bb357d15d60"></a>
#### 11. Dotaz get_by_id dál jen pro aktivní

**ID:** `SYMBOL-ffc83bb357d15d60` · **Funkce:** `321–322` · **Původní název:** `test_get_by_id_dal_jen_aktivni_2026_10_07`

**Příprava:** `_sql("get_by_id", 110, MAJITEL)`.

**Požadovaný assert contract:** Podmínka WHERE dotazu [`MealRepository.get_by_id`](../backend/katalog-uloziste.md#symbol-06a67d0eefdccc0a) obsahuje `is_active`.

**Meze:** Bez vazby na CALC: kompilovaný text SQL; hodnotu podmínky test nekontroluje.

<a id="symbol-d37774b93373ffb9"></a>
#### 12. Katalog smazanou položku nenabízí

**ID:** `SYMBOL-d37774b93373ffb9` · **Funkce:** `331–334` · **Dekorátory:** ř. 325–330 · **Původní název:** `test_katalog_smazanou_polozku_nenabizi_2026_10_07`

**Příprava:** Parametrizace `metoda, args` (ř. 325–330): `list_active`, `search` s „zmrz“, `get_favorites` a `list_all_active`, vždy pro majitele.

**Požadovaný assert contract:** Podmínka WHERE prvního dotazu obsahuje `is_active`.

**Meze:** Bez vazby na CALC: kompilovaný text SQL. Čtyři parametrizované běhy; docstring řadí `list_all_active` k exportu.

<a id="symbol-1d206107ec917f60"></a>
#### 13. Nedávná jídla a statistiky jen pro aktivní

**ID:** `SYMBOL-1d206107ec917f60` · **Funkce:** `337–342` · **Původní název:** `test_nedavna_a_statistiky_jen_aktivni_2026_10_07`

**Příprava:** Čte zdroj [`MealRepository.get_recent`](../backend/katalog-uloziste.md#symbol-284238cc8438dfce) a [`meal_stats`](../backend/katalog-routery.md#symbol-f9a549b04ec313c8) přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj `get_recent` obsahuje `Meal.is_active.is_(True)` a zdroj `meal_stats` obsahuje `Meal.is_active == True`.

**Meze:** Bez vazby na CALC: textová kontrola zdroje, ne chování dotazu.

<a id="symbol-5d89a38c72903dc0"></a>
#### 14. Dotaz any_state jen v zápisu záznamu

**ID:** `SYMBOL-5d89a38c72903dc0` · **Funkce:** `345–351` · **Původní název:** `test_any_state_jen_v_zapisu_zaznamu_2026_10_07`

**Příprava:** Čte zdroje metod služby přes `inspect.getsource`.

**Požadovaný assert contract:** Zdroj [`MealEventService.create`](../backend/udalosti-jidel-sluzba.md#symbol-f1aea1e89a2235a3) obsahuje `get_by_id_any_state` a zdroj [`MealEventService._nutrition_after_update`](../backend/udalosti-jidel-sluzba.md#symbol-2f41fbaf5e1a4e52) ho neobsahuje.

**Meze:** Bez vazby na CALC: textová kontrola zdroje. Docstring tvrdí, že `get_by_id_any_state` je v celé službě jen v `create`; test kontroluje jen `_nutrition_after_update`.

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-u2-f1-2-smazane-jidlo-2026-10-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u2_f1_2_smazane_jidlo_2026_10_07.py` · **Umístění:** `1–351` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje skutečný případ ze 4. 10. 2026, chování na HEAD v době vzniku (404 při vytvoření, zahozené `meal_id` a název „Unknown“ při synchronizaci) a pojistky; tvrzení „dnes padají, po opravě projdou“ je historické, ne zde provedený běh. Importuje `routers.meals`, `meal_event_service` jako `mes`, `sync_service` jako `ss`, `MealRepository`, schémata `MealEventCreate`, `MealEventUpdate`, `SyncPushMealEvent` a `AppError`. Konstanty `MAJITEL` a `CIZI`. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-e373c6ea3bfdc446"></a>
#### `_jidlo`

**ID:** `SYMBOL-e373c6ea3bfdc446` · **Umístění:** `46–54` · **Role:** pomocná definice

Vrátí položku katalogu jako `SimpleNamespace`: ID, vlastník (výchozí `MAJITEL`), `is_active` (výchozí `True`), název (výchozí „Zmrzlina“), kategorie, prázdné výživové hodnoty a výchozí porce 1,0 „porce“. Použití: v definici [`_katalog`](#symbol-c0dbcaf9e4ebd68f).

<a id="symbol-bfaced24631a5ca0"></a>
#### `FakeMealRepo`

**ID:** `SYMBOL-bfaced24631a5ca0` · **Umístění:** `57–70` · **Role:** pomocná definice

Falešný repozitář jídel nad slovníkem podle ID. Docstring: stejné filtry jako `MealRepository` (vlastní a aktivní, respektive vlastní v jakémkoli stavu). Použití: v definicích [`_sluzba`](#symbol-e38a78d32cb76ca9), [`_sync`](#symbol-81732860a45b679f).

<a id="symbol-044946ddeddbe0ba"></a>
#### `FakeMealRepo.__init__`

**ID:** `SYMBOL-044946ddeddbe0ba` · **Umístění:** `61–62` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-bfaced24631a5ca0)

Uloží položky do slovníku podle `id`.

<a id="symbol-1784f7f9d454d5b5"></a>
#### `FakeMealRepo.get_by_id`

**ID:** `SYMBOL-1784f7f9d454d5b5` · **Umístění:** `64–66` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-bfaced24631a5ca0)

Vrátí položku, jen pokud patří uživateli a je aktivní, jinak `None`.

<a id="symbol-6ad1667431a93bda"></a>
#### `FakeMealRepo.get_by_id_any_state`

**ID:** `SYMBOL-6ad1667431a93bda` · **Umístění:** `68–70` · **Role:** pomocná definice · **Vlastník:** [`FakeMealRepo`](#symbol-bfaced24631a5ca0)

Vrátí položku uživatele v jakémkoli stavu, jinak `None`.

<a id="symbol-37baa4130ec37092"></a>
#### `FakeEventRepo`

**ID:** `SYMBOL-37baa4130ec37092` · **Umístění:** `73–82` · **Role:** pomocná definice

Falešný repozitář záznamů jídel: zakládá do seznamu `zalozene`, hledání podle ID vrací `None`. Použití: v definicích [`_sluzba`](#symbol-e38a78d32cb76ca9), [`_sync`](#symbol-81732860a45b679f).

<a id="symbol-303f3d839e305e6d"></a>
#### `FakeEventRepo.__init__`

**ID:** `SYMBOL-303f3d839e305e6d` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`FakeEventRepo`](#symbol-37baa4130ec37092)

Založí prázdný seznam `zalozene`.

<a id="symbol-a61960e8889fc6ee"></a>
#### `FakeEventRepo.create`

**ID:** `SYMBOL-a61960e8889fc6ee` · **Umístění:** `77–79` · **Role:** pomocná definice · **Vlastník:** [`FakeEventRepo`](#symbol-37baa4130ec37092)

Uloží klíčová slova do `zalozene` a vrátí `SimpleNamespace` s pořadovým `id` a těmito hodnotami.

<a id="symbol-19c971f262aab6f7"></a>
#### `FakeEventRepo.get_by_id`

**ID:** `SYMBOL-19c971f262aab6f7` · **Umístění:** `81–82` · **Role:** pomocná definice · **Vlastník:** [`FakeEventRepo`](#symbol-37baa4130ec37092)

Vrátí vždy `None`.

<a id="symbol-2d4d5c62dfb33785"></a>
#### `FakeCatRepo`

**ID:** `SYMBOL-2d4d5c62dfb33785` · **Umístění:** `85–87` · **Role:** pomocná definice

Falešný repozitář kategorií. Použití: v definici [`_sluzba`](#symbol-e38a78d32cb76ca9).

<a id="symbol-550f9841e7b177ec"></a>
#### `FakeCatRepo.get_by_id`

**ID:** `SYMBOL-550f9841e7b177ec` · **Umístění:** `86–87` · **Role:** pomocná definice · **Vlastník:** [`FakeCatRepo`](#symbol-2d4d5c62dfb33785)

Pro nenulové ID vrátí kategorii s názvem „Dezerty“, jinak `None`.

<a id="symbol-4eef9c3211d36eb2"></a>
#### `_Nested`

**ID:** `SYMBOL-4eef9c3211d36eb2` · **Umístění:** `90–95` · **Role:** pomocná definice

Asynchronní správce kontextu bez účinku pro `begin_nested`. Použití: v definici [`FakeDb`](#symbol-115a29dee6601a91).

<a id="symbol-98cbc477298ef9bc"></a>
#### `_Nested.__aenter__`

**ID:** `SYMBOL-98cbc477298ef9bc` · **Umístění:** `91–92` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-4eef9c3211d36eb2)

Vrátí sám sebe.

<a id="symbol-6d9f9b8216cc4350"></a>
#### `_Nested.__aexit__`

**ID:** `SYMBOL-6d9f9b8216cc4350` · **Umístění:** `94–95` · **Role:** pomocná definice · **Vlastník:** [`_Nested`](#symbol-4eef9c3211d36eb2)

Vrátí `False`, výjimky tedy nepotlačí.

<a id="symbol-115a29dee6601a91"></a>
#### `FakeDb`

**ID:** `SYMBOL-115a29dee6601a91` · **Umístění:** `98–106` · **Role:** pomocná definice

Atrapa session: `begin_nested` vrací `_Nested`, `commit` a `refresh` nic nedělají. Použití: v definicích [`_sluzba`](#symbol-e38a78d32cb76ca9), [`_sync`](#symbol-81732860a45b679f).

<a id="symbol-5a27e10fef7c40b0"></a>
#### `FakeDb.begin_nested`

**ID:** `SYMBOL-5a27e10fef7c40b0` · **Umístění:** `99–100` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-115a29dee6601a91)

Vrátí novou instanci `_Nested`.

<a id="symbol-21dfaeb118db0b8c"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-21dfaeb118db0b8c` · **Umístění:** `102–103` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-115a29dee6601a91)

Nic nedělá.

<a id="symbol-2cf49474264c10b0"></a>
#### `FakeDb.refresh`

**ID:** `SYMBOL-2cf49474264c10b0` · **Umístění:** `105–106` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-115a29dee6601a91)

Nic nedělá.

<a id="symbol-647ea317fdfd7d3e"></a>
#### `FakeAudit`

**ID:** `SYMBOL-647ea317fdfd7d3e` · **Umístění:** `109–111` · **Role:** pomocná definice

Atrapa auditu. Použití: v definici [`_sluzba`](#symbol-e38a78d32cb76ca9).

<a id="symbol-7d652f27b8f30c8c"></a>
#### `FakeAudit.log`

**ID:** `SYMBOL-7d652f27b8f30c8c` · **Umístění:** `110–111` · **Role:** pomocná definice · **Vlastník:** [`FakeAudit`](#symbol-647ea317fdfd7d3e)

Přijme klíčová slova a nic nedělá.

<a id="symbol-8524230eb3c10f62"></a>
#### `_nic`

**ID:** `SYMBOL-8524230eb3c10f62` · **Umístění:** `114–115` · **Role:** pomocná definice

Asynchronní funkce bez účinku, která vrátí `None`; nahrazuje vedlejší kroky. Použití: 1 z 14 případů modulu ([`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)); v definici [`bez_pozadi`](#symbol-1c1db84da6bd003f).

<a id="symbol-1c1db84da6bd003f"></a>
#### `bez_pozadi`

**ID:** `SYMBOL-1c1db84da6bd003f` · **Umístění:** `119–126` · **Dekorátory:** ř. 118 · **Role:** pomocná definice

Fixture (dekorátor na ř. 118), která přes `monkeypatch` nahradí v `meal_event_service` funkce `auto_link_meal_to_dose`, `po_zalozeni_jidel` a `fire_and_forget` helperem `_nic`, `invalidate_after_meal_change` callbackem bez účinku a v `sync_service` funkci `auto_link_meal_to_dose` helperem `_nic`. Docstring: vedlejší kroky vytvoření jsou mimo téma. Použití: 9 z 14 případů modulu ([`test_create_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-9cd7e6a19d3bd2a6), [`test_create_prijme_i_druhou_smazanou_zmrzlinu_2026_10_07`](#symbol-141a07820ce5b577), [`test_create_cizi_nebo_neexistujici_dal_404_2026_10_07`](#symbol-299289a8241fb9e2), [`test_create_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-32fceb0ccbc7502a), [`test_create_bez_meal_id_s_override_beze_zmeny_2026_10_07`](#symbol-0b1be55f60e18c0e), [`test_sync_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-1eabcd34411fa8d3), [`test_sync_cizi_nebo_neexistujici_dal_none_2026_10_07`](#symbol-1eaa31ecd275a0d8), [`test_sync_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-8c079bbbff96ab4f), [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)).

<a id="symbol-e38a78d32cb76ca9"></a>
#### `_sluzba`

**ID:** `SYMBOL-e38a78d32cb76ca9` · **Umístění:** `129–136` · **Role:** pomocná definice

Vytvoří `MealEventService` přes `object.__new__` bez konstruktoru a dosadí `FakeDb`, `FakeEventRepo`, `FakeMealRepo(jidla)`, `FakeCatRepo` a `FakeAudit`. Použití: 6 z 14 případů modulu ([`test_create_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-9cd7e6a19d3bd2a6), [`test_create_prijme_i_druhou_smazanou_zmrzlinu_2026_10_07`](#symbol-141a07820ce5b577), [`test_create_cizi_nebo_neexistujici_dal_404_2026_10_07`](#symbol-299289a8241fb9e2), [`test_create_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-32fceb0ccbc7502a), [`test_create_bez_meal_id_s_override_beze_zmeny_2026_10_07`](#symbol-0b1be55f60e18c0e), [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)).

<a id="symbol-d58c99326a0193fe"></a>
#### `_ts`

**ID:** `SYMBOL-d58c99326a0193fe` · **Umístění:** `139–140` · **Role:** pomocná definice

Vrátí čas 10 min před teď v UTC. Použití: 2 z 14 případů modulu ([`test_create_bez_meal_id_s_override_beze_zmeny_2026_10_07`](#symbol-0b1be55f60e18c0e), [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)); v definicích [`_create`](#symbol-96f93f1670ea30e8), [`_push`](#symbol-db46b56a0bd6fa22).

<a id="symbol-96f93f1670ea30e8"></a>
#### `_create`

**ID:** `SYMBOL-96f93f1670ea30e8` · **Umístění:** `143–147` · **Role:** pomocná definice

Vrátí [`MealEventCreate`](../backend/udalosti-jidel-format.md#symbol-2c1460f97c50da48) se zadaným `meal_id`, porcí 1,0 „porce“, časem `_ts()`, novým klíčem idempotence a dalšími klíčovými slovy. Použití: 4 z 14 případů modulu ([`test_create_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-9cd7e6a19d3bd2a6), [`test_create_prijme_i_druhou_smazanou_zmrzlinu_2026_10_07`](#symbol-141a07820ce5b577), [`test_create_cizi_nebo_neexistujici_dal_404_2026_10_07`](#symbol-299289a8241fb9e2), [`test_create_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-32fceb0ccbc7502a)).

<a id="symbol-c0dbcaf9e4ebd68f"></a>
#### `_katalog`

**ID:** `SYMBOL-c0dbcaf9e4ebd68f` · **Umístění:** `150–157` · **Role:** pomocná definice

Vrátí pět položek: 110 a 132 smazané vlastní (110 v kategorii 7), 200 aktivní vlastní „Rohlík“, 300 cizí aktivní „Cizí dort“ a 301 cizí smazanou „Cizí smazané“. Použití: 9 z 14 případů modulu ([`test_create_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-9cd7e6a19d3bd2a6), [`test_create_prijme_i_druhou_smazanou_zmrzlinu_2026_10_07`](#symbol-141a07820ce5b577), [`test_create_cizi_nebo_neexistujici_dal_404_2026_10_07`](#symbol-299289a8241fb9e2), [`test_create_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-32fceb0ccbc7502a), [`test_create_bez_meal_id_s_override_beze_zmeny_2026_10_07`](#symbol-0b1be55f60e18c0e), [`test_sync_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-1eabcd34411fa8d3), [`test_sync_cizi_nebo_neexistujici_dal_none_2026_10_07`](#symbol-1eaa31ecd275a0d8), [`test_sync_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-8c079bbbff96ab4f), [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)).

<a id="symbol-81732860a45b679f"></a>
#### `_sync`

**ID:** `SYMBOL-81732860a45b679f` · **Umístění:** `210–215` · **Role:** pomocná definice

Vytvoří `SyncService` přes `object.__new__` s `FakeDb`, `FakeMealRepo(jidla)` a `FakeEventRepo` jako `meal_event_repo`. Použití: 3 z 14 případů modulu ([`test_sync_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-1eabcd34411fa8d3), [`test_sync_cizi_nebo_neexistujici_dal_none_2026_10_07`](#symbol-1eaa31ecd275a0d8), [`test_sync_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-8c079bbbff96ab4f)).

<a id="symbol-db46b56a0bd6fa22"></a>
#### `_push`

**ID:** `SYMBOL-db46b56a0bd6fa22` · **Umístění:** `218–222` · **Role:** pomocná definice

Vrátí `SyncPushMealEvent` se zadaným `meal_id`, novým klíčem idempotence, časem `_ts()` a porcí 1,0 „porce“. Použití: 3 z 14 případů modulu ([`test_sync_prijme_vlastni_smazanou_polozku_2026_10_07`](#symbol-1eabcd34411fa8d3), [`test_sync_cizi_nebo_neexistujici_dal_none_2026_10_07`](#symbol-1eaa31ecd275a0d8), [`test_sync_aktivni_polozka_beze_zmeny_2026_10_07`](#symbol-8c079bbbff96ab4f)).

<a id="symbol-73cc8e868ec3e5ea"></a>
#### `test_update_se_smazanou_polozkou_nepada_2026_10_07._get`

**ID:** `SYMBOL-73cc8e868ec3e5ea` · **Umístění:** `265–266` · **Role:** pomocná definice · **Vlastník:** [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)

Náhrada `repo.get_by_id`: vrátí vždy starý záznam `stary`. Použití: uvnitř vlastníka na ř. 273.

<a id="symbol-486a44f25e952ee2"></a>
#### `test_update_se_smazanou_polozkou_nepada_2026_10_07._upd`

**ID:** `SYMBOL-486a44f25e952ee2` · **Umístění:** `268–271` · **Role:** pomocná definice · **Vlastník:** [`test_update_se_smazanou_polozkou_nepada_2026_10_07`](#symbol-5d82c912e8b4c711)

Náhrada `repo.update`: nastaví předaná pole na objekt a vrátí ho. Použití: uvnitř vlastníka na ř. 274.

<a id="symbol-5cf5ab1c339230b9"></a>
#### `_ZachytDb`

**ID:** `SYMBOL-5cf5ab1c339230b9` · **Umístění:** `282–299` · **Role:** pomocná definice

Atrapa session pro skutečné dotazy `MealRepository`: zkompiluje příkaz s literály do textu SQL a uloží ho do `sql`. Použití: v definici [`_sql`](#symbol-746e4bb32a1119ef).

<a id="symbol-0979cb90f5e4b426"></a>
#### `_ZachytDb.__init__`

**ID:** `SYMBOL-0979cb90f5e4b426` · **Umístění:** `283–284` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb`](#symbol-5cf5ab1c339230b9)

Založí prázdný seznam `sql`.

<a id="symbol-e8b61fed022859c7"></a>
#### `_ZachytDb.execute`

**ID:** `SYMBOL-e8b61fed022859c7` · **Umístění:** `286–299` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb`](#symbol-5cf5ab1c339230b9)

Zkompiluje `stmt` s `literal_binds`, uloží text a vrátí instanci lokální třídy `_R`.

<a id="symbol-1564ab45517eec21"></a>
#### `_ZachytDb.execute._R`

**ID:** `SYMBOL-1564ab45517eec21` · **Umístění:** `289–297` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb.execute`](#symbol-e8b61fed022859c7)

Lokální třída výsledku s prázdnými odpověďmi. Použití: uvnitř vlastníka na ř. 299.

<a id="symbol-f78003d6bf6ab9f8"></a>
#### `_ZachytDb.execute._R.scalar_one_or_none`

**ID:** `SYMBOL-f78003d6bf6ab9f8` · **Umístění:** `290–291` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb.execute._R`](#symbol-1564ab45517eec21)

Vrátí `None`.

<a id="symbol-08e6403d4436ed8b"></a>
#### `_ZachytDb.execute._R.scalars`

**ID:** `SYMBOL-08e6403d4436ed8b` · **Umístění:** `293–294` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb.execute._R`](#symbol-1564ab45517eec21)

Vrátí `SimpleNamespace` s atributy `all` a `__iter__`, kterými jsou callbacky `lambda#1` a `lambda#2`.

<a id="symbol-2c012d20945466eb"></a>
#### `_ZachytDb.execute._R.scalar_one`

**ID:** `SYMBOL-2c012d20945466eb` · **Umístění:** `296–297` · **Role:** pomocná definice · **Vlastník:** [`_ZachytDb.execute._R`](#symbol-1564ab45517eec21)

Vrátí 0.

<a id="symbol-746e4bb32a1119ef"></a>
#### `_sql`

**ID:** `SYMBOL-746e4bb32a1119ef` · **Umístění:** `302–311` · **Role:** pomocná definice

Zavolá metodu `metoda` skutečného `MealRepository` nad `_ZachytDb` přes `asyncio.run` a výjimky spolkne (komentář: zajímá jen první dotaz). Ověří, že vznikl aspoň jeden dotaz a že obsahuje `WHERE`, a vrátí text za prvním `WHERE` (komentář: `is_active` je i v seznamu sloupců). Použití: 3 z 14 případů modulu ([`test_any_state_hlida_vlastnika_bez_is_active_2026_10_07`](#symbol-9134435bccd4b3a4), [`test_get_by_id_dal_jen_aktivni_2026_10_07`](#symbol-ffc83bb357d15d60), [`test_katalog_smazanou_polozku_nenabizi_2026_10_07`](#symbol-d37774b93373ffb9)).

## Modul 6: `test_u6_6_texty_karty_davky_2026_10_13.py`

**Zdroj:** `backend/tests/test_u6_6_texty_karty_davky_2026_10_13.py`

Serverový modul U6-6 (13. 10. 2026) hlídá texty karty dávky v `locales/cs.py`: klíče `bolus.*` a `korekce.*` vykají bez rodu a mají diakritiku, placeholdery 44 vyjmenovaných klíčů se nezměnily, text `bolus.combined_iob_cap` začíná prefixem, který hledá mobil v `meal_insight_card.dart` (`_jeHlaskaKombIob`), a popis endpointu `/suggest` má diakritiku. Docstring říká, že se mění jen text, ne klíče, placeholdery, čísla ani podmínky výpočtu. Modul čte jako text soubor karty mobilu a router `routers/bolus_calculator.py`. Konstanty `_KOREN`, `_KARTA`, `_ROUTER` (ř. 47–49), `_P` (ř. 51), `_TYKANI` se 40 slovy (ř. 53–59), regulární výrazy `_TYKANI_RE`, `_DRUHA_OSOBA_RE` a `_JSEM_RE` (ř. 60–67), `_NE_DRUHA_OSOBA` (ř. 64), prázdné `_VYJIMKY` (ř. 71), `_BEZ_DIAKRITIKY` (ř. 74–84), `_BEZ_DIAKRITIKY_RE` (ř. 85–86) a `_PLACEHOLDERY_PRED_U6_6` (ř. 89–134) nemají vlastní identitu. Nemá medicínské hodnoty. Žádný případ nežádá fixture z `conftest.py`. Nemá asynchronní testy.

### Dohledatelné test cases

<a id="symbol-1fb08b201604ae9a"></a>
#### 1. Texty karty dávky vykají bez rodu

**ID:** `SYMBOL-1fb08b201604ae9a` · **Funkce:** `156–158` · **Původní název:** `test_texty_karty_davky_vykaji_bez_rodu_2026_10_13`

**Příprava:** `_karta_klice()` (české zprávy `bolus.*` a `korekce.*`) a `_tykani` pro jednotlivé klíče.

**Požadovaný assert contract:** Slovník nálezů tykání, druhé osoby a mužského rodu je prázdný.

**Meze:** Bez vazby na CALC: jazyková kontrola textů. Hledání je heuristické (seznam slov a koncovky `eš`, `íš`, `áš` s výjimkami `váš`, `náš`, `příliš`, `nejspíš`); jiné tvary nezachytí.

<a id="symbol-63010971a7b1185c"></a>
#### 2. Texty karty dávky mají diakritiku

**ID:** `SYMBOL-63010971a7b1185c` · **Funkce:** `161–165` · **Původní název:** `test_texty_karty_davky_maji_diakritiku_2026_10_13`

**Příprava:** `_karta_klice()` a regulární výraz `_BEZ_DIAKRITIKY_RE`.

**Požadovaný assert contract:** Žádný text klíčů karty neobsahuje celé slovo ze seznamu `_BEZ_DIAKRITIKY` (bez ohledu na velikost písmen); slovník nálezů je prázdný.

**Meze:** Bez vazby na CALC: hlídá jen vyjmenovaná slova.

<a id="symbol-dc2eb5098db1335b"></a>
#### 3. Placeholdery se nezměnily

**ID:** `SYMBOL-dc2eb5098db1335b` · **Funkce:** `169–173` · **Dekorátory:** ř. 168 · **Původní název:** `test_placeholdery_beze_zmeny_2026_10_13`

**Příprava:** Parametrizace `klic` (ř. 168) přes 44 seřazených klíčů `_PLACEHOLDERY_PRED_U6_6`.

**Požadovaný assert contract:** Množina placeholderů českého textu (z `_placeholdery`) se rovná očekávané množině; má-li klíč anglický text, platí totéž pro něj.

**Meze:** Bez vazby na CALC: tvar textů; docstring zdůvodňuje kontrolu tím, že `str.format` by jinak spadl nebo vypustil číslo. Chybějící anglický klíč případ přeskočí bez chyby.

<a id="symbol-235c2ae5a22791a9"></a>
#### 4. Hláška kombinovaného stropu sedí s prefixem v mobilu

**ID:** `SYMBOL-235c2ae5a22791a9` · **Funkce:** `187–190` · **Dekorátory:** ř. 186 · **Původní název:** `test_kombinovany_strop_sedi_s_prefixem_v_mobilu_2026_10_13`

**Příprava:** Parametrizace `locale` (ř. 186): `cs` a `en`; text `bolus.combined_iob_cap` s `cap=16.0` a `new=4.0`; prefixy z `_prefixy_mobilu()`.

**Požadovaný assert contract:** Text začíná některým z prefixů, které mobil hledá přes `startsWith`.

**Meze:** Bez vazby na CALC: shoda textu se zdrojem mobilu čteným jako text; docstring zdůvodňuje zabránění dvojí hlášce na kartě.

<a id="symbol-98713fb0e558c5d4"></a>
#### 5. Mobil zná starý i nový prefix

**ID:** `SYMBOL-98713fb0e558c5d4` · **Funkce:** `193–197` · **Původní název:** `test_mobil_zna_stary_i_novy_prefix_2026_10_13`

**Příprava:** Prefixy z `_prefixy_mobilu()`.

**Požadovaný assert contract:** Prefixy obsahují `IOB + davka by prekrocily` i `IOB + dávka by překročily`.

**Meze:** Bez vazby na CALC: docstring: starý server posílá text bez diakritiky.

<a id="symbol-51fb9ea8983d266a"></a>
#### 6. Popis endpointu /suggest má diakritiku

**ID:** `SYMBOL-51fb9ea8983d266a` · **Funkce:** `200–203` · **Původní název:** `test_popis_suggest_ma_diakritiku_2026_10_13`

**Příprava:** Čte text `routers/bolus_calculator.py`.

**Požadovaný assert contract:** Text neobsahuje `Orientacni — konzultujte s lekarem.` a obsahuje `Orientační — konzultujte s lékařem.`.

**Meze:** Bez vazby na CALC: jen výskyt řetězce v souboru, ne obsah OpenAPI za běhu.

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-u6-6-texty-karty-davky-2026-10-13"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_u6_6_texty_karty_davky_2026_10_13.py` · **Umístění:** `1–203` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozhodnutí majitele z 13. 10. 2026 (vykání v množném čísle bez rodu, diakritika), pět hlídaných bodů A až E, výjimku zrušenou v U6-9 a historický stav „dnes padá“ na revizi `8e4b64bb` (tykání nebo rod ve 24 klíčích, chybějící diakritika ve 20); nejde o zde provedený běh. Importuje `locales.cs`, `locales.en` a [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65). Konstanty a regulární výrazy uvádí úvod modulu. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-cae2e068d07e885c"></a>
#### `_karta_klice`

**ID:** `SYMBOL-cae2e068d07e885c` · **Umístění:** `137–139` · **Role:** pomocná definice

Vrátí z `cs.MESSAGES` jen klíče začínající `bolus.` nebo `korekce.`. Použití: 2 z 6 případů modulu ([`test_texty_karty_davky_vykaji_bez_rodu_2026_10_13`](#symbol-1fb08b201604ae9a), [`test_texty_karty_davky_maji_diakritiku_2026_10_13`](#symbol-63010971a7b1185c)).

<a id="symbol-ad4c39ba83aebf80"></a>
#### `_placeholdery`

**ID:** `SYMBOL-ad4c39ba83aebf80` · **Umístění:** `142–144` · **Role:** pomocná definice

Vrátí množinu jmen polí `{…}` z textu přes `string.Formatter().parse`. Použití: 1 z 6 případů modulu ([`test_placeholdery_beze_zmeny_2026_10_13`](#symbol-dc2eb5098db1335b)).

<a id="symbol-a5867800f49ece63"></a>
#### `_tykani`

**ID:** `SYMBOL-a5867800f49ece63` · **Umístění:** `147–153` · **Role:** pomocná definice

Pro klíč a text vrátí seznam nálezů: slova z `_TYKANI`, slova s koncovkou druhé osoby z `_DRUHA_OSOBA_RE` mimo `_NE_DRUHA_OSOBA` a tvary 1. osoby mužského rodu z `_JSEM_RE`; vynechá slova povolená pro klíč v `_VYJIMKY` (prázdné). Použití: 1 z 6 případů modulu ([`test_texty_karty_davky_vykaji_bez_rodu_2026_10_13`](#symbol-1fb08b201604ae9a)).

<a id="symbol-af7702f81948a1f7"></a>
#### `_prefixy_mobilu`

**ID:** `SYMBOL-af7702f81948a1f7` · **Umístění:** `176–183` · **Role:** pomocná definice

Přečte `meal_insight_card.dart` jako text, regulárním výrazem najde tělo `static bool _jeHlaskaKombIob(String w)` (při nenalezení aserce selže), vybere řetězce z volání `startsWith` a ověří, že jsou aspoň 3; vrátí jejich seznam. Použití: 2 z 6 případů modulu ([`test_kombinovany_strop_sedi_s_prefixem_v_mobilu_2026_10_13`](#symbol-235c2ae5a22791a9), [`test_mobil_zna_stary_i_novy_prefix_2026_10_13`](#symbol-98713fb0e558c5d4)).

## Modul 7: `test_upozorneni_korekce_2026_10_02.py`

**Zdroj:** `backend/tests/test_upozorneni_korekce_2026_10_02.py`

Serverový modul B9 (medicínský audit 2026-10) hlídá informační upozornění při korekci N1, N2 a N3: [`upozorneni_korekce`](../backend/korekcni-upozorneni.md#symbol-12a4dab24b14830f) nad společným fixture `tests/fixtures/upozorneni_korekce_2026_10_02.json` (podle docstringu ho čte i Dart test mobilu), texty [`s_texty`](../backend/korekcni-upozorneni.md#symbol-15a11abfd721d24b) v zóně pacienta, zaokrouhlení [`zaokrouhli_iob`](../backend/korekcni-upozorneni.md#symbol-0fe56a9a45d38079), pole pro hotový návrh [`upozorneni_pro_navrh`](../backend/korekcni-upozorneni.md#symbol-c049e16ff8106a5d) a jeho napojení v routeru [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) s požadavkem [`SuggestRequest`](../backend/bolus-router.md#symbol-ffabf1dc182090cb). Docstring zdůrazňuje, že dávka se nemění a upozornění se počítá až z hotového návrhu. Glykemie a korekční cíl jsou v mmol/l, IOB v U; jednotku rychlosti změny glykemie test neuvádí, přijatá karta [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings) ji vede v mmol/l/min. Konstanta `FIXTURE` (ř. 25) nemá vlastní identitu; obsah JSON fixture se v tomto balíku nečetl. Žádný případ nežádá fixture z `conftest.py`. Nemá asynchronní testy; korutinu spouští `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-6bb02b58daae70a5"></a>
#### 1. Podmínky N1 až N3 podle společného fixture

**ID:** `SYMBOL-6bb02b58daae70a5` · **Funkce:** `43–58` · **Dekorátory:** ř. 41–42 · **Původní název:** `test_podminky_podle_spolecneho_fixture_2026_10_02`

**Příprava:** Parametrizace `now, pripad` (ř. 41–42) z `_pripady()`; ID běhů jsou názvy případů z fixture. Počet a obsah případů je jen v JSON fixture, který se nečetl.

**Požadovaný assert contract:** Výsledek [`upozorneni_korekce`](../backend/korekcni-upozorneni.md#symbol-12a4dab24b14830f) pro CGM, korekční cíl, rychlost, čas posledního jídla, IOB a `now` z případu se rovná seznamu `ocekavano`, v němž se `jidlo_v` převede na čas přes `_dt`.

**Meze:** Bez obsahu fixture nelze uvést golden hodnoty; test dokládá shodu s fixture, ne správnost podmínek. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-b3d9deaec864b369"></a>
#### 2. Fixture pokrývá situace z runbooku

**ID:** `SYMBOL-b3d9deaec864b369` · **Funkce:** `61–65` · **Původní název:** `test_fixture_pokryva_vsechny_pripady_z_runbooku_2026_10_02`

**Příprava:** Načte fixture přes `_nacti()`.

**Požadovaný assert contract:** Spojené názvy případů obsahují devět řetězců: `pred 20 min`, `pred 1 h`, `3 h 10 min`, `-0,04`, `-0,02`, `pod korekcnim cilem`, `N1 + N2`, `0,4 U` a `0,6 U`.

**Meze:** Kontroluje jen názvy, ne obsah případů. Název mluví o úplném pokrytí runbooku; runbook se zde nečetl. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-bea97f7c5d4dfed8"></a>
#### 3. České texty s časem v zóně pacienta

**ID:** `SYMBOL-bea97f7c5d4dfed8` · **Funkce:** `68–86` · **Původní název:** `test_texty_cesky_s_casem_v_zone_pacienta_2026_10_02`

**Příprava:** `now` 2. 10. 2026 12:00 UTC; CGM 10,4 mmol/l, korekční cíl 5,8 mmol/l, rychlost −0,06 mmol/l/min, poslední jídlo před 105 min a IOB 2,34 U; [`s_texty`](../backend/korekcni-upozorneni.md#symbol-15a11abfd721d24b) česky v zóně `Europe/Prague`.

**Požadovaný assert contract:** Pořadí kódů je N2, N1, N3. N2 má text `📉 Glykémie klesá. S korekcí počkejte, až se pokles zastaví.`. N1 má text `🍽️ Inzulin k jídlu ještě působí (jídlo v 12:15). Korekce teď častěji končí hypem — zvažte, jestli počkat.` (komentář: 10:15 UTC je 12:15 v Praze v letním čase) a `jidlo_v` `2026-10-02T10:15:00+00:00`. N3 má text `💉 Ještě vám působí 2.3 U inzulinu. Korekce se k němu přičte — započítejte ho.` a `iob_u` 2,3 U.

**Meze:** Komentář U6-6 (13. 10. 2026): texty nově vykají. Číslo IOB je v textu s desetinnou tečkou, jak test požaduje. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-2e2cd00d138168da"></a>
#### 4. Anglické texty

**ID:** `SYMBOL-2e2cd00d138168da` · **Funkce:** `89–97` · **Původní název:** `test_texty_anglicky_2026_10_02`

**Příprava:** Stejný `now`; CGM 9,0 mmol/l, cíl 5,8 mmol/l, rychlost −0,05 mmol/l/min, jídlo před 1 h a IOB 0,6 U; anglicky v zóně `Europe/Prague`.

**Požadovaný assert contract:** První text začíná `📉 Glucose is falling.`, druhý obsahuje `meal at 13:00` a třetí `0.6 U of insulin`.

**Meze:** Kódy položek test nekontroluje; opírá se o pořadí. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-2bfbc32465374cd5"></a>
#### 5. IOB se zaokrouhluje od poloviny nahoru

**ID:** `SYMBOL-2bfbc32465374cd5` · **Funkce:** `100–104` · **Původní název:** `test_zaokrouhleni_iob_pul_nahoru_2026_10_02`

**Příprava:** Bez přípravy.

**Požadovaný assert contract:** [`zaokrouhli_iob`](../backend/korekcni-upozorneni.md#symbol-0fe56a9a45d38079) dá z 0,25 hodnotu 0,3, z 1,25 hodnotu 1,3, z 2,34 hodnotu 2,3 a z 0,5 hodnotu 0,5 U (komentář: vestavěné `round(0.25, 1)` dá 0,2).

**Meze:** Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-4a15eb29d5e99329"></a>
#### 6. Neplatná čísla nic neukáží

**ID:** `SYMBOL-4a15eb29d5e99329` · **Funkce:** `107–115` · **Původní název:** `test_nan_a_nekonecno_nic_neukazi_2026_10_02`

**Příprava:** `now` 2. 10. 2026 12:00 UTC; NaN jako CGM (cíl 5,8 mmol/l, rychlost −0,1 mmol/l/min, IOB 2,0 U, bez jídla) a potom jako rychlost i IOB (CGM 9,0 mmol/l).

**Požadovaný assert contract:** V obou voláních vrátí [`upozorneni_korekce`](../backend/korekcni-upozorneni.md#symbol-12a4dab24b14830f) prázdný seznam.

**Meze:** Název uvádí i nekonečno, test ale používá jen NaN; nekonečnou hodnotu neověřuje. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-77e264f47ec83dff"></a>
#### 7. Pole pro návrh čte cíl a IOB z hotového návrhu

**ID:** `SYMBOL-77e264f47ec83dff` · **Funkce:** `145–162` · **Původní název:** `test_pole_pro_navrh_cte_cil_a_iob_z_hotoveho_navrhu_2026_10_02`

**Příprava:** Atrapa `_FakeDb` s časem jídla 1 h před `now`; návrh z `_navrh` s `target_cgm` 5,8 mmol/l, `iob_total` 1,04 U a `correction` 2,0 U; [`upozorneni_pro_navrh`](../backend/korekcni-upozorneni.md#symbol-c049e16ff8106a5d) pro uživatele 7, CGM 9,0 mmol/l, rychlost −0,05 mmol/l/min, česky, `Europe/Prague` a `vyloucit_klic` `"abc-uuid"`.

**Požadovaný assert contract:** Kódy jsou N2, N1, N3; třetí položka má `iob_u` 1,0 U. Návrh serializovaný do JSON se nezměnil. První zachycený dotaz obsahuje `idempotency_key !=` a `deleted_at IS NULL` a mezi parametry je `"abc-uuid"`.

**Meze:** Komentář B13: právě počítané jídlo se vylučuje podle klíče idempotence, nemaže se. Text SQL je kompilace bez DB. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-ba294872917a5c61"></a>
#### 8. Bez korekčního cíle je pole prázdné

**ID:** `SYMBOL-ba294872917a5c61` · **Funkce:** `165–173` · **Původní název:** `test_pole_pro_navrh_bez_korekcniho_cile_je_prazdne_2026_10_02`

**Příprava:** Návrh jen s `guardrails_applied` `["G3"]`, bez `target_cgm`; CGM 9,0 mmol/l, `timezone_name` `None`.

**Požadovaný assert contract:** Výsledek je prázdný seznam a atrapa nedostala žádný dotaz.

**Meze:** Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

<a id="symbol-12fa4f1a2eb7994e"></a>
#### 9. Požadavek /suggest přijme místní UUID jídla

**ID:** `SYMBOL-12fa4f1a2eb7994e` · **Funkce:** `176–182` · **Původní název:** `test_suggest_request_prijme_local_uuid_jidla_2026_10_02`

**Příprava:** Import [`SuggestRequest`](../backend/bolus-router.md#symbol-ffabf1dc182090cb) uvnitř testu.

**Požadovaný assert contract:** Požadavek s `meal_id` 1, `current_cgm` 8,0 mmol/l a `meal_event_local_uuid` `"0f8c2c1e-uuid"` hodnotu zachová; bez pole je `None`.

**Meze:** Bez vazby na CALC: tvar požadavku; CGM je jen povinný vstup schématu.

<a id="symbol-68fc640da80c95c4"></a>
#### 10. Router přidá pole až po návrhu

**ID:** `SYMBOL-68fc640da80c95c4` · **Funkce:** `185–195` · **Původní název:** `test_router_pridava_pole_az_po_navrhu_2026_10_02`

**Příprava:** Čte zdroj [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) přes `inspect.getsource`.

**Požadovaný assert contract:** Ve zdroji je volání `bolus_calculator_service.suggest_dose(` dřív než `upozorneni_korekce.upozorneni_pro_navrh(` a zdroj obsahuje řetězec `result["upozorneni_korekce"] = []`.

**Meze:** Textová kontrola pořadí ve zdroji; to, že router chybu spolkne, test dokládá jen přítomností náhradní prázdné hodnoty. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-upozorneni-korekce-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_upozorneni_korekce_2026_10_02.py` · **Umístění:** `1–195` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí historické „dnes spadne“ (modul `services.upozorneni_korekce` ani pole odpovědi před B9 neexistovaly), pravidlo 0.8 o společném fixture s Dart testem a to, že golden testy dávky běží beze změny čísel; nejde o zde provedený běh. Importuje `services.upozorneni_korekce` jako `uk`. Konstanta `FIXTURE` (ř. 25). Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-ea25ad453ada0a9f"></a>
#### `_dt`

**ID:** `SYMBOL-ea25ad453ada0a9f` · **Umístění:** `28–29` · **Role:** pomocná definice

Převede text ISO času na `datetime` (koncové `Z` nahradí `+00:00`); pro `None` vrátí `None`. Použití: 1 z 10 případů modulu ([`test_podminky_podle_spolecneho_fixture_2026_10_02`](#symbol-6bb02b58daae70a5)).

<a id="symbol-c5cb4b2df01fcdd3"></a>
#### `_nacti`

**ID:** `SYMBOL-c5cb4b2df01fcdd3` · **Umístění:** `32–33` · **Role:** pomocná definice

Načte JSON fixture `FIXTURE` jako UTF-8. Použití: 1 z 10 případů modulu ([`test_fixture_pokryva_vsechny_pripady_z_runbooku_2026_10_02`](#symbol-b3d9deaec864b369)); v definici [`_pripady`](#symbol-b3f12cb607b6560e).

<a id="symbol-b3f12cb607b6560e"></a>
#### `_pripady`

**ID:** `SYMBOL-b3f12cb607b6560e` · **Umístění:** `36–38` · **Role:** pomocná definice

Z fixture vrátí seznam dvojic `now` a případ pro prvky seznamu `pripady`. Použití: 1 z 10 případů modulu ([`test_podminky_podle_spolecneho_fixture_2026_10_02`](#symbol-6bb02b58daae70a5)).

<a id="symbol-aa851c54a378a9a2"></a>
#### `_Vysledek`

**ID:** `SYMBOL-aa851c54a378a9a2` · **Umístění:** `120–125` · **Role:** pomocná definice

Atrapa výsledku dotazu s jednou hodnotou. Použití: v definici [`_FakeDb`](#symbol-7de506cb29968d65).

<a id="symbol-a5ad42827081d9bc"></a>
#### `_Vysledek.__init__`

**ID:** `SYMBOL-a5ad42827081d9bc` · **Umístění:** `121–122` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-aa851c54a378a9a2)

Uloží hodnotu.

<a id="symbol-96c79c685f02266b"></a>
#### `_Vysledek.scalar_one_or_none`

**ID:** `SYMBOL-96c79c685f02266b` · **Umístění:** `124–125` · **Role:** pomocná definice · **Vlastník:** [`_Vysledek`](#symbol-aa851c54a378a9a2)

Vrátí uloženou hodnotu.

<a id="symbol-7de506cb29968d65"></a>
#### `_FakeDb`

**ID:** `SYMBOL-7de506cb29968d65` · **Umístění:** `128–138` · **Role:** pomocná definice

Atrapa asynchronní session: vrací čas posledního jídla a pamatuje si text a parametry SQL (docstring: kvůli vyloučení). Použití: 2 z 10 případů modulu ([`test_pole_pro_navrh_cte_cil_a_iob_z_hotoveho_navrhu_2026_10_02`](#symbol-77e264f47ec83dff), [`test_pole_pro_navrh_bez_korekcniho_cile_je_prazdne_2026_10_02`](#symbol-ba294872917a5c61)).

<a id="symbol-07f05cd5f28b1978"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-07f05cd5f28b1978` · **Umístění:** `131–133` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-7de506cb29968d65)

Uloží čas jídla a založí prázdný seznam `dotazy`.

<a id="symbol-fbeebb87b81a427b"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-fbeebb87b81a427b` · **Umístění:** `135–138` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-7de506cb29968d65)

Zkompiluje dotaz, uloží dvojici text a parametry a vrátí `_Vysledek` s časem jídla.

<a id="symbol-d1dacd2677882ab6"></a>
#### `_navrh`

**ID:** `SYMBOL-d1dacd2677882ab6` · **Umístění:** `141–142` · **Role:** pomocná definice

Vrátí návrh s `suggested_dose` 3,0 U a zadaným `breakdown`. Použití: 1 z 10 případů modulu ([`test_pole_pro_navrh_cte_cil_a_iob_z_hotoveho_navrhu_2026_10_02`](#symbol-77e264f47ec83dff)).

## Modul 8: `test_v2c_z_historie_jidla_o50_o54_2026_09_25.py`

**Zdroj:** `backend/tests/test_v2c_z_historie_jidla_o50_o54_2026_09_25.py`

Serverový modul V2c-Z hlídá historii jídla podle rozhodnutí majitele O50, O51, O53 a O54 z 25. 9. 2026: druhá dávka pizza efektu nebere dávky k jinému jídlu ani prostřik ([`je_druha_davka_pizzy`](../backend/protokoly-jidel.md#symbol-a313ec418b1e5623), [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b)), body CGM s příznakem kvality se nepočítají do pokrytí ani metrik, úspěch jídla se bere jen z prioritního senzoru ([`vyber_zdroj_cgm`](../backend/protokoly-jidel.md#symbol-7dd652c2547b1602), [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09)) a vlastní dávka jídla se nepočítá do IOB před jídlem. Protokoly staví [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) nad testovací databází; očekávané IOB počítá [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f). Docstring říká, že čísla jsou testovací, ne doporučení dávky, a hvězdička označuje testy, které na kódu před opravou spadly (záznam `V2c-Z.md` se nečetl). Glykemie a nadir jsou v mmol/l, dávky a IOB v U, TIR v %, časy v minutách od jídla. Konstanty `DEXCOM` = `"dexcom_g7"` a `LIBRE` = `"libre3"` (ř. 282–283) nemají vlastní identitu. Příprava závisí na fixture `db`, `test_user`, `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-14e94511208e121d"></a>
#### 1. O50: dezert zapsaný jako jiné jídlo není pizza efekt

**ID:** `SYMBOL-14e94511208e121d` · **Funkce:** `148–172` · **Dekorátory:** ř. 147 · **Původní název:** `test_o50_dezert_jako_jine_jidlo_neni_pizza`

**Příprava:** Jídlo „Dezert“ z `_jine_jidlo`; tři večery (2, 3 a 4 dny zpět) z `_vecere` s křivkou `_krivka_dva_vzestupy` a dávkou 5 U v 18:00; v 19:15 záznam dezertu a k němu 2,0 U; protokol z `_postav_a_oznac`.

**Požadovaný assert contract:** Protokol večeře pokaždé obsahuje akci s `linked_to` `"other_meal"`. [`_detect_from_protocols`](../backend/protokoly-jidel.md#symbol-47658e1229553d0b) pro večeři vrátí `protocol_count` 3 a `detected` `False`.

**Meze:** Docstring popisuje stav před opravou (pizza efekt 3/3) jako historii. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-728f364dd803497e"></a>
#### 2. O50: dávka k jinému jídlu není druhá dávka

**ID:** `SYMBOL-728f364dd803497e` · **Funkce:** `176–193` · **Dekorátory:** ř. 175 · **Původní název:** `test_o50_davka_k_jinemu_jidlu_neni_druha_davka`

**Příprava:** Svačina z `_jine_jidlo` zapsaná 30 min před večeří (17:30); tři večery s rovnou glykemií 6,5 mmol/l (callback `lambda#1`) a dávka 2,0 U v 19:15 přiřazená ke svačině.

**Požadovaný assert contract:** `protocols_with_second_dose` je 0, `detected` `False` a `avg_second_dose` `None`.

**Meze:** Docstring: svačina je mimo kontrolu „jiné jídlo v okně druhé dávky“. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-2327b764634c1b88"></a>
#### 3. O50: nepřiřazená druhá dávka se bere dál

**ID:** `SYMBOL-2327b764634c1b88` · **Funkce:** `197–210` · **Dekorátory:** ř. 196 · **Původní název:** `test_o50_nepriazena_druha_davka_se_dal_bere`

**Příprava:** Tři večery s rovnou glykemií 6,5 mmol/l (callback `lambda#1`) a nepřiřazenou dávkou 2,0 U v 19:15.

**Požadovaný assert contract:** `protocols_with_second_dose` je 3, `detected` `True` a `avg_second_dose` 2,0 U.

**Meze:** Případ ověřuje jen počet a průměr druhých dávek a příznak detekce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-c195f8a8184b87b6"></a>
#### 4. O50: pravidlo druhé dávky je jedna funkce

**ID:** `SYMBOL-c195f8a8184b87b6` · **Funkce:** `213–228` · **Původní název:** `test_o50_pravidlo_druhe_davky_je_jedna_funkce`

**Příprava:** Sedm slovníků akcí pro [`je_druha_davka_pizzy`](../backend/protokoly-jidel.md#symbol-a313ec418b1e5623).

**Požadovaný assert contract:** Pravdivé pro bolus v 75. min s `linked_to` `"unlinked"`, `"this_meal"` i bez značky (komentář: starý protokol před Sprint 10). Nepravdivé pro `"other_meal"`, pro bolus ve 20. min, pro prostřik (`is_prime` `True`) a pro akci typu `"meal"`.

**Meze:** Hranici času druhé dávky test neuvádí; 20. min je mimo a 75. min uvnitř. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md).

<a id="symbol-501c083d925a744d"></a>
#### 5. O51: zamrzlý senzor znamená „nelze posoudit“

**ID:** `SYMBOL-501c083d925a744d` · **Funkce:** `253–263` · **Dekorátory:** ř. 251–252 · **Původní název:** `test_o51_zamrzly_senzor_nelze_posoudit`

**Příprava:** Parametrizace `flag` (ř. 252): `frozen`, `warmup`, `sensor_expired` a `sensor_inactive`. Oběd z `_obed_zamrzly`: 6 U ve 12:00, v 40. až 175. min hodnota 6,2 mmol/l s příznakem.

**Požadovaný assert contract:** [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09) vrátí `mps.NELZE_POSOUDIT`; `success` je `None`, `outcome_evaluated` `True` a `time_in_range_pct` `None`.

**Meze:** Čtyři parametrizované běhy. Docstring: díra 140 min; stav před opravou (pokrytí 100 %, úspěch) je historie. Prahy pokrytí test neuvádí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-b74ba20ea23fac6a"></a>
#### 6. O51: příznak trend_unreliable se do pokrytí počítá

**ID:** `SYMBOL-b74ba20ea23fac6a` · **Funkce:** `267–275` · **Dekorátory:** ř. 266 · **Původní název:** `test_o51_trend_unreliable_se_pocita`

**Příprava:** Stejný oběd s příznakem `trend_unreliable`.

**Požadovaný assert contract:** Stav je `mps.USPECH` a `success` `True`.

**Meze:** Docstring odkazuje na `cgm_ingest_guard.STATS_EXCLUDED_FLAGS` (nečteno). Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-a85abed86c688010"></a>
#### 7. O53: rozhoduje prioritní Dexcom

**ID:** `SYMBOL-a85abed86c688010` · **Funkce:** `312–321` · **Dekorátory:** ř. 311 · **Původní název:** `test_o53_prioritni_dexcom_rozhoduje`

**Příprava:** Priorita `dexcom_share` z `_priorita`; oběd z `_obed_dva_senzory` s `_dexcom_85` (Dexcom po 5 min) a `_libre_62` (Libre po 1 min).

**Požadovaný assert contract:** `time_in_range_pct` je 85,4 % ± 0,1 a stav `mps.USPECH` se `success` `True`.

**Meze:** Docstring: dřívější směs obou senzorů dávala asi 66 % a neúspěch. Rozmezí TIR test neuvádí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-ccfa771f6d4e69c1"></a>
#### 8. O53: nadir druhého senzoru nerozhoduje

**ID:** `SYMBOL-ccfa771f6d4e69c1` · **Funkce:** `325–336` · **Dekorátory:** ř. 324 · **Původní název:** `test_o53_nadir_druheho_senzoru_nerozhoduje`

**Příprava:** Priorita Dexcom; Dexcom celou dobu 6,5 mmol/l (callback `lambda#1`), Libre 6,8 mmol/l s propadem na 3,5 mmol/l ve 100. až 104. min (callback `lambda#2`).

**Požadovaný assert contract:** `nadir_cgm` je 6,5 mmol/l a stav `mps.USPECH`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-8cbf64798e75d06e"></a>
#### 9. O53: když prioritní senzor nepokryje okno, bere se druhý celý

**ID:** `SYMBOL-8cbf64798e75d06e` · **Funkce:** `340–354` · **Dekorátory:** ř. 339 · **Původní název:** `test_o53_prioritni_nepokryje_bere_se_druhy_cely`

**Příprava:** Priorita Dexcom; Dexcom 9,0 mmol/l jen do 100. min (`dexcom_do=100`, callback `lambda#1`), Libre 9,0 mmol/l ve 40. až 104. min, jinak 7,0 mmol/l (callback `lambda#2`).

**Požadovaný assert contract:** `time_in_range_pct` je 72,9 % ± 0,1 a stav `mps.USPECH`.

**Meze:** Docstring: Libre 175/240 bodů v rozmezí, pokrytí Dexcomu pod 70 %. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md).

<a id="symbol-6b2924339302b791"></a>
#### 10. O53: bez priority rozhoduje hustší senzor

**ID:** `SYMBOL-6b2924339302b791` · **Funkce:** `358–371` · **Dekorátory:** ř. 357 · **Původní název:** `test_o53_bez_priority_nejhustsi_senzor`

**Příprava:** Profil bez priority (`mode` `latest`); Dexcom 6,5 mmol/l (callback `lambda#1`), Libre 9,0 mmol/l ve 40. až 119. min, jinak 7,0 mmol/l (callback `lambda#2`).

**Požadovaný assert contract:** `time_in_range_pct` je 66,7 % ± 0,1 a stav `mps.NEUSPECH`.

**Meze:** Docstring: rozhoduje hustší zdroj celý (160/240 bodů). Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-4f8c95203774dc9f"></a>
#### 11. O53: jediný senzor bez ohledu na prioritu

**ID:** `SYMBOL-4f8c95203774dc9f` · **Funkce:** `375–388` · **Dekorátory:** ř. 374 · **Původní název:** `test_o53_jeden_senzor_bez_ohledu_na_prioritu`

**Příprava:** Priorita Dexcom, ale data jen z Libre: 240 bodů po 1 min s hodnotou 7,0 mmol/l; oběd 6 U ve 12:00 sestavený přímo v testu.

**Požadovaný assert contract:** [`vyhodnot_protokol`](../backend/protokoly-jidel.md#symbol-62272870c6267a09) vrátí `mps.USPECH`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-e9f5428aed137eef"></a>
#### 12. O53: výběr senzoru je čistá funkce

**ID:** `SYMBOL-e9f5428aed137eef` · **Funkce:** `391–407` · **Původní název:** `test_o53_vyber_senzoru_cista_funkce`

**Příprava:** Seznamy dvojic čas a zdroj od 20. 9. 2026 12:00 UTC: Dexcom 48 bodů po 5 min, Libre 240 bodů po 1 min; poloviční řady Dexcom 0. až 120. min a Libre 120. až 235. min po 5 min.

**Požadovaný assert contract:** První prvek výsledku [`vyber_zdroj_cgm`](../backend/protokoly-jidel.md#symbol-7dd652c2547b1602): s prioritou Dexcom a oběma řadami `"dexcom_share"`; bez priority `"libre_linkup"`; s prvními 20 body Dexcomu `"libre_linkup"`; se dvěma polovičními řadami `None`; jen s Libre `"libre_linkup"`.

**Meze:** Práh pokrytí test neuvádí; další prvky výsledku nekontroluje. Vazba: [CALC-CGM-COVERAGE](../../medicina/cgm-a-cas.md), [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-2a30975684206ecc"></a>
#### 13. O54: předstřik z časové osy se do IOB před jídlem nepočítá

**ID:** `SYMBOL-2a30975684206ecc` · **Funkce:** `415–433` · **Dekorátory:** ř. 414 · **Původní název:** `test_o54_predstrik_z_casove_osy_se_nepocita`

**Příprava:** Oběd 3 dny zpět ve 12:00, vlastní dávka 6,0 U v 11:45; IOB z [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) (aserce: nad 5,0 U) uložený do `IOBTimeline` ve 12:00.

**Požadovaný assert contract:** Protokol má `iob_before` 0,0 U a `iob_cluster_bucket` `"low"`.

**Meze:** Docstring: osa ve 12:00 asi 5,8 U, dřív skupina high. Hranici skupin test neuvádí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-7c4c4640674c4aa2"></a>
#### 14. O54: obě cesty dávají stejné IOB

**ID:** `SYMBOL-7c4c4640674c4aa2` · **Funkce:** `437–460` · **Dekorátory:** ř. 436 · **Původní název:** `test_o54_obe_cesty_davaji_stejne_iob`

**Příprava:** Dvě jídla (3 a 4 dny zpět ve 12:00), u obou korekce 3,0 U v 10:45 a vlastní dávka 6,0 U v 11:45; jen první jídlo má časovou osu s IOB obou dávek. Očekávané IOB z [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) jen pro korekci.

**Požadovaný assert contract:** `iob_before` prvního jídla se rovná očekávanému IOB zaokrouhlenému na 2 místa ± 0,02 U, `iob_before` obou protokolů se shoduje ± 0,02 U a skupina `iob_cluster_bucket` je stejná.

**Meze:** Očekávaná hodnota se počítá v cyklu a zůstane z druhého jídla; obě jídla mají stejné časy dávek vůči jídlu. Docstring: dřív osa asi 7,6 U a z dávek asi 1,8 U. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-b86c7420b4392ef6"></a>
#### 15. O54: cizí IOB z časové osy zůstává

**ID:** `SYMBOL-b86c7420b4392ef6` · **Funkce:** `464–478` · **Dekorátory:** ř. 463 · **Původní název:** `test_o54_cizi_iob_z_osy_zustava`

**Příprava:** Oběd 3 dny zpět ve 12:00; cizí dávka 3,0 U hodinu před jídlem, vlastní 6,0 U 10 min po jídle (komentář: po ose) a časová osa ve 12:00 s IOB 2,5 U.

**Požadovaný assert contract:** Protokol má `iob_before` 2,5 U a `iob_cluster_bucket` `"high"`.

**Meze:** Docstring odkazuje na `test_new13_timeline_ma_prednost` z jiného modulu. Hranici skupin test neuvádí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-v2c-z-historie-jidla-o50-o54-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_v2c_z_historie_jidla_o50_o54_2026_09_25.py` · **Umístění:** `1–478` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí O50 (c), O51 (b), O53 (b) a O54 (b) z `docs/audit-realizace-2026-09-25/PRUBEH.md` (nečteno) a modelové situace „V2b — otázky“. Importuje `select`, `meal_protocol_service` jako `mps`, modely CGM, dávek, časové osy IOB, jídel, záznamů jídel, protokolů a profilu a `calculate_iob_at_time`. Konstanty `DEXCOM` a `LIBRE`. Nemá `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-f608528094c90139"></a>
#### `_ted`

**ID:** `SYMBOL-f608528094c90139` · **Umístění:** `45–46` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Použití: v definici [`_den`](#symbol-b01300c1ee8ba8dd).

<a id="symbol-b01300c1ee8ba8dd"></a>
#### `_den`

**ID:** `SYMBOL-b01300c1ee8ba8dd` · **Umístění:** `49–51` · **Role:** pomocná definice

Vrátí čas `dni_zpet` dní zpět v hodinu `hodina` a minutu `minuta` se sekundami a mikrosekundami 0, v UTC. Použití: 4 z 15 případů modulu ([`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f), [`test_o54_predstrik_z_casove_osy_se_nepocita`](#symbol-2a30975684206ecc), [`test_o54_obe_cesty_davaji_stejne_iob`](#symbol-7c4c4640674c4aa2), [`test_o54_cizi_iob_z_osy_zustava`](#symbol-b86c7420b4392ef6)); v definicích [`_vecere`](#symbol-b51672abc6077200), [`_obed_zamrzly`](#symbol-66141d8579894c82), [`_obed_dva_senzory`](#symbol-5b3ad599168685ec).

<a id="symbol-26aa6cf5ddead5ca"></a>
#### `_jidlo`

**ID:** `SYMBOL-26aa6cf5ddead5ca` · **Umístění:** `54–62` · **Role:** pomocná definice

Založí v DB `MealEvent` pro uživatele a jídlo s časem `ts`, porcí 1,0 „porce“ a zdrojem `mobile`, provede `flush` a vrátí ho. Použití: 6 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d), [`test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e), [`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f), [`test_o54_predstrik_z_casove_osy_se_nepocita`](#symbol-2a30975684206ecc), [`test_o54_obe_cesty_davaji_stejne_iob`](#symbol-7c4c4640674c4aa2), [`test_o54_cizi_iob_z_osy_zustava`](#symbol-b86c7420b4392ef6)); v definicích [`_vecere`](#symbol-b51672abc6077200), [`_obed_zamrzly`](#symbol-66141d8579894c82), [`_obed_dva_senzory`](#symbol-5b3ad599168685ec).

<a id="symbol-0d81380ed7d7cccb"></a>
#### `_jine_jidlo`

**ID:** `SYMBOL-0d81380ed7d7cccb` · **Umístění:** `65–74` · **Role:** pomocná definice

Založí další aktivní `Meal` uživatele (výchozí klíč `dezert`, název „Dezert“) ve stejné kategorii jako `test_meal` a vrátí ho. Použití: 2 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d), [`test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e)).

<a id="symbol-827914314454c0bc"></a>
#### `_davka`

**ID:** `SYMBOL-827914314454c0bc` · **Umístění:** `77–85` · **Role:** pomocná definice

Založí `InsulinDose` rychlého inzulinu NovoRapid ze zdroje `novopen6` s množstvím v U, časem, volitelnou vazbou na záznam jídla a příznakem prostřiku, provede `flush` a vrátí ji. Použití: 7 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d), [`test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e), [`test_o50_nepriazena_druha_davka_se_dal_bere`](#symbol-2327b764634c1b88), [`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f), [`test_o54_predstrik_z_casove_osy_se_nepocita`](#symbol-2a30975684206ecc), [`test_o54_obe_cesty_davaji_stejne_iob`](#symbol-7c4c4640674c4aa2), [`test_o54_cizi_iob_z_osy_zustava`](#symbol-b86c7420b4392ef6)); v definicích [`_vecere`](#symbol-b51672abc6077200), [`_obed_zamrzly`](#symbol-66141d8579894c82), [`_obed_dva_senzory`](#symbol-5b3ad599168685ec).

<a id="symbol-156db9c2c30591ca"></a>
#### `_cgm`

**ID:** `SYMBOL-156db9c2c30591ca` · **Umístění:** `88–92` · **Role:** pomocná definice

Přidá `GlucoseReading` s hodnotou zaokrouhlenou na 2 místa (mmol/l), časem, zdrojem (výchozí `dexcom_g7`) a dalšími poli, například `quality_flag`; `flush` nevolá. Použití: 1 z 15 případů modulu ([`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f)); v definicích [`_vecere`](#symbol-b51672abc6077200), [`_obed_zamrzly`](#symbol-66141d8579894c82), [`_obed_dva_senzory`](#symbol-5b3ad599168685ec).

<a id="symbol-2c01920381eacd9e"></a>
#### `_protokol`

**ID:** `SYMBOL-2c01920381eacd9e` · **Umístění:** `95–99` · **Role:** pomocná definice

Načte `MealProtocol` podle `meal_event_id` s `populate_existing=True` a vrátí právě jeden. Použití: 4 z 15 případů modulu ([`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f), [`test_o54_predstrik_z_casove_osy_se_nepocita`](#symbol-2a30975684206ecc), [`test_o54_obe_cesty_davaji_stejne_iob`](#symbol-7c4c4640674c4aa2), [`test_o54_cizi_iob_z_osy_zustava`](#symbol-b86c7420b4392ef6)); v definicích [`_postav_a_oznac`](#symbol-e9693a1ffb4cc6cd), [`_obed_zamrzly`](#symbol-66141d8579894c82), [`_obed_dva_senzory`](#symbol-5b3ad599168685ec).

<a id="symbol-b43f0b1b285a1f63"></a>
#### `_priorita`

**ID:** `SYMBOL-b43f0b1b285a1f63` · **Umístění:** `102–110` · **Role:** pomocná definice

Založí `UserProfile` s ICR 10,0 g/U, ručním ISF 2,0 mmol/l/U, `target_postmeal` 6,0 mmol/l a prioritou CGM: `mode` `prefer` se zadaným zdrojem, jinak `mode` `latest`. Použití: 5 z 15 případů modulu ([`test_o53_prioritni_dexcom_rozhoduje`](#symbol-a85abed86c688010), [`test_o53_nadir_druheho_senzoru_nerozhoduje`](#symbol-ccfa771f6d4e69c1), [`test_o53_prioritni_nepokryje_bere_se_druhy_cely`](#symbol-8cbf64798e75d06e), [`test_o53_bez_priority_nejhustsi_senzor`](#symbol-6b2924339302b791), [`test_o53_jeden_senzor_bez_ohledu_na_prioritu`](#symbol-4f8c95203774dc9f)).

<a id="symbol-bc9c9ef797f05964"></a>
#### `_krivka_dva_vzestupy`

**ID:** `SYMBOL-bc9c9ef797f05964` · **Umístění:** `117–125` · **Role:** pomocná definice

Křivka glykemie v mmol/l podle minuty od jídla: z 6 na 9 do 40. min, pokles na 6,3 do 100. min, vzestup na 9 do 180. min, potom pokles o 1 za hodinu. Vazba: [CALC-MEAL-SECOND-DOSE](../../medicina/druha-davka.md). Použití: 1 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d)).

<a id="symbol-b51672abc6077200"></a>
#### `_vecere`

**ID:** `SYMBOL-b51672abc6077200` · **Umístění:** `128–135` · **Role:** pomocná definice

Založí večeři `den` dní zpět v 18:00, k ní dávku 5,0 U a CGM po 10 min od 0. do 240. min podle `krivka`; vrátí záznam a čas. Použití: 3 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d), [`test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e), [`test_o50_nepriazena_druha_davka_se_dal_bere`](#symbol-2327b764634c1b88)).

<a id="symbol-e9693a1ffb4cc6cd"></a>
#### `_postav_a_oznac`

**ID:** `SYMBOL-e9693a1ffb4cc6cd` · **Umístění:** `138–144` · **Role:** pomocná definice

Postaví protokol přes [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c), načte ho, nastaví `outcome_evaluated` `True` a `cgm_before` 6,0 mmol/l a vrátí ho. Použití: 3 z 15 případů modulu ([`test_o50_dezert_jako_jine_jidlo_neni_pizza`](#symbol-14e94511208e121d), [`test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e), [`test_o50_nepriazena_druha_davka_se_dal_bere`](#symbol-2327b764634c1b88)).

<a id="symbol-66141d8579894c82"></a>
#### `_obed_zamrzly`

**ID:** `SYMBOL-66141d8579894c82` · **Umístění:** `235–248` · **Role:** pomocná definice

Oběd 2 dny zpět ve 12:00 s dávkou 6,0 U; CGM po 5 min od 0. do 240. min, ve 40. až 175. min 6,2 mmol/l s příznakem `flag`, jinak `6.5 + m / 200`; postaví protokol a vrátí ho. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md). Použití: 2 z 15 případů modulu ([`test_o51_zamrzly_senzor_nelze_posoudit`](#symbol-501c083d925a744d), [`test_o51_trend_unreliable_se_pocita`](#symbol-b74ba20ea23fac6a)).

<a id="symbol-5b3ad599168685ec"></a>
#### `_obed_dva_senzory`

**ID:** `SYMBOL-5b3ad599168685ec` · **Umístění:** `286–298` · **Role:** pomocná definice

Oběd 2 dny zpět ve 12:00 s dávkou 6,0 U; Dexcom po 5 min do `dexcom_do` (nejvýš do 240. min) podle `dexcom(m)`, a je-li `libre` zadán, Libre po 1 min od 0. do 239. min podle `libre(m)`; postaví protokol a vrátí ho. Použití: 4 z 15 případů modulu ([`test_o53_prioritni_dexcom_rozhoduje`](#symbol-a85abed86c688010), [`test_o53_nadir_druheho_senzoru_nerozhoduje`](#symbol-ccfa771f6d4e69c1), [`test_o53_prioritni_nepokryje_bere_se_druhy_cely`](#symbol-8cbf64798e75d06e), [`test_o53_bez_priority_nejhustsi_senzor`](#symbol-6b2924339302b791)).

<a id="symbol-0e443eac1d8ed3a0"></a>
#### `_dexcom_85`

**ID:** `SYMBOL-0e443eac1d8ed3a0` · **Umístění:** `301–303` · **Role:** pomocná definice

8,5 mmol/l v 50. až 84. min, jinak 6,5 mmol/l. Docstring: 48 bodů, 7 nad rozmezím, TIR 41/48 = 85,4 %. Použití: 1 z 15 případů modulu ([`test_o53_prioritni_dexcom_rozhoduje`](#symbol-a85abed86c688010)).

<a id="symbol-69b1705517b44721"></a>
#### `_libre_62`

**ID:** `SYMBOL-69b1705517b44721` · **Umístění:** `306–308` · **Role:** pomocná definice

9,0 mmol/l ve 40. až 129. min, jinak 7,0 mmol/l. Docstring: 240 bodů, 90 min nad rozmezím, TIR 150/240 = 62,5 %. Použití: 1 z 15 případů modulu ([`test_o53_prioritni_dexcom_rozhoduje`](#symbol-a85abed86c688010)).

## Dohledatelnost vnořených callbacků

Vnořené callbacky nejsou samostatné test cases. Každý má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-88f3042dfe1e8fcb"></a>`SYMBOL-88f3042dfe1e8fcb` · `227` | `_Res.scalars.lambda#1`, atribut `first` objektu ze `scalars()` | [helper `_Res.scalars`](#symbol-72ce6bdb6012c5ed) | Bez argumentů vrátí uložený objekt `self._obj`. |
| <a id="symbol-71ddc23ab5e4071b"></a>`SYMBOL-71ddc23ab5e4071b` · `124` | `bez_pozadi.lambda#1`, náhrada `invalidate_after_meal_change` | [helper `bez_pozadi`](#symbol-1c1db84da6bd003f) | Přijme libovolné argumenty a vrátí `None`. |
| <a id="symbol-6d9bd79451ee99ac"></a>`SYMBOL-6d9bd79451ee99ac` · `294` | `_ZachytDb.execute._R.scalars.lambda#1`, atribut `all` | [helper `_ZachytDb.execute._R.scalars`](#symbol-08e6403d4436ed8b) | Vrátí prázdný seznam. |
| <a id="symbol-ff1e1b49a11aefac"></a>`SYMBOL-ff1e1b49a11aefac` · `294` | `_ZachytDb.execute._R.scalars.lambda#2`, atribut `__iter__` | [helper `_ZachytDb.execute._R.scalars`](#symbol-08e6403d4436ed8b) | Pro argument `s` vrátí iterátor prázdného seznamu. |
| <a id="symbol-44584d161e02a28d"></a>`SYMBOL-44584d161e02a28d` · `185` | `test_o50_davka_k_jinemu_jidlu_neni_druha_davka.lambda#1`, argument `krivka` pro `_vecere` | [případ `test_o50_davka_k_jinemu_jidlu_neni_druha_davka`](#symbol-728f364dd803497e) | Pro jakoukoli minutu vrátí 6,5 mmol/l. |
| <a id="symbol-629be10bc2868736"></a>`SYMBOL-629be10bc2868736` · `203` | `test_o50_nepriazena_druha_davka_se_dal_bere.lambda#1`, argument `krivka` pro `_vecere` | [případ `test_o50_nepriazena_druha_davka_se_dal_bere`](#symbol-2327b764634c1b88) | Pro jakoukoli minutu vrátí 6,5 mmol/l. |
| <a id="symbol-9ec2a1bc2334c74a"></a>`SYMBOL-9ec2a1bc2334c74a` · `331` | `test_o53_nadir_druheho_senzoru_nerozhoduje.lambda#1`, argument `dexcom` pro `_obed_dva_senzory` | [případ `test_o53_nadir_druheho_senzoru_nerozhoduje`](#symbol-ccfa771f6d4e69c1) | Vrátí 6,5 mmol/l. |
| <a id="symbol-5f30c70b2434443c"></a>`SYMBOL-5f30c70b2434443c` · `332` | `test_o53_nadir_druheho_senzoru_nerozhoduje.lambda#2`, argument `libre` pro `_obed_dva_senzory` | [případ `test_o53_nadir_druheho_senzoru_nerozhoduje`](#symbol-ccfa771f6d4e69c1) | Ve 100. až 104. min vrátí 3,5 mmol/l, jinak 6,8 mmol/l. |
| <a id="symbol-bf100e02fcf29c27"></a>`SYMBOL-bf100e02fcf29c27` · `348` | `test_o53_prioritni_nepokryje_bere_se_druhy_cely.lambda#1`, argument `dexcom` pro `_obed_dva_senzory` | [případ `test_o53_prioritni_nepokryje_bere_se_druhy_cely`](#symbol-8cbf64798e75d06e) | Vrátí 9,0 mmol/l. |
| <a id="symbol-096e61e0d249f5bf"></a>`SYMBOL-096e61e0d249f5bf` · `349` | `test_o53_prioritni_nepokryje_bere_se_druhy_cely.lambda#2`, argument `libre` pro `_obed_dva_senzory` | [případ `test_o53_prioritni_nepokryje_bere_se_druhy_cely`](#symbol-8cbf64798e75d06e) | Ve 40. až 104. min vrátí 9,0 mmol/l, jinak 7,0 mmol/l. |
| <a id="symbol-d25d977336b0f1f4"></a>`SYMBOL-d25d977336b0f1f4` · `366` | `test_o53_bez_priority_nejhustsi_senzor.lambda#1`, argument `dexcom` pro `_obed_dva_senzory` | [případ `test_o53_bez_priority_nejhustsi_senzor`](#symbol-6b2924339302b791) | Vrátí 6,5 mmol/l. |
| <a id="symbol-17cf77cc6b265a1e"></a>`SYMBOL-17cf77cc6b265a1e` · `367` | `test_o53_bez_priority_nejhustsi_senzor.lambda#2`, argument `libre` pro `_obed_dva_senzory` | [případ `test_o53_bez_priority_nejhustsi_senzor`](#symbol-6b2924339302b791) | Ve 40. až 119. min vrátí 9,0 mmol/l, jinak 7,0 mmol/l. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a docstringy jako „nikdy“, „železné“, „bit po bitu“ nebo „dnes spadne → po opravě projde“ popisují záměr nebo historii autora testu; u jednotlivých případů je uvedeno, co aserce skutečně porovnávají. Kde test počítá očekávanou hodnotu z produkční funkce (první dávka z `_normalize_first_doses`, IOB z `calculate_iob_at_time`) nebo porovnává dva běhy kalkulačky, dokládá shodu dvou cest, ne číselnou správnost.

Přiřazení všech 253 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh pytest testů, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py`, golden modul `test_bolus_golden.py`, JSON fixture upozornění při korekci, migrace 0071, 0096 a 0098, skript rozpadu, překlady `locales`, kartu mobilu `meal_insight_card.dart` ani záznamy auditu, na které docstringy odkazují. Produkční implementace a hodnoty importovaných konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
