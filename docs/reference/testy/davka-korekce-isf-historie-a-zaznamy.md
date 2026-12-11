# Testy dávky: kalkulačka korekce, ISF, historie jídla a záznamy

**Vlastník oblasti:** vývoj / testy kalkulačky korekce, korekčního cíle, odhadu ISF z čistých korekcí, historie jídla, reportových textů D8-4 a API dávek, kategorií a událostí jídel.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_isf_ciste_korekce_2026_09_2x.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `2de86dc6b`). Modul `test_d8_4_jidla_inzulin_2026_10_06.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_d8_4_jidla_inzulin_2026_10_06.py` | `4ed9e1acad18ddbf52c59cdae8aed36d9166d5f525258ab1b2423892fb90dae2` | 203 |
| `backend/tests/test_historie_jidla_pravidla_2026_09_2x.py` | `ce6307b6f8c5ad7f3ada4fc7d0922170518dea12a5b597846841e344bb417f23` | 525 |
| `backend/tests/test_insulin.py` | `1bcadd1d5cb0f721721c172201b929726ce1ed26098e5f39762cde07b2417b84` | 164 |
| `backend/tests/test_isf_ciste_korekce_2026_09_2x.py` | `6b259700cd79c2f14757dc76a2c4678dc3bc9d49c783972ae48e2eb740edbd3c` | 522 |
| `backend/tests/test_kalkulacka_korekce_2026_10_02.py` | `7466df6741fcf1879c42ac8c1f9ac6649a33f6919d73325b586226cffd8fc362` | 474 |
| `backend/tests/test_korekcni_cil_b1_2026_10_02.py` | `f65fb4567b50591b53e1cf8aee2fa4454fb46288d1df6dfb013160c33918502b` | 94 |
| `backend/tests/test_meal_categories.py` | `6fb1c5dff25056cdfd6a5fb1da3518a39a516f7cffc40975b9afdd9d18cf9919` | 217 |
| `backend/tests/test_meal_events.py` | `179b908a368c85d55840f31286c06a2350940090013a0b5feb63cfc42696733f` | 278 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: golden sada](davka-bolus-golden.md) · [Dávka](../../medicina/davka.md) · [ISF](../../medicina/isf.md) · [Výběr návrhu k jídlu](../../medicina/vyber-navrhu-jidla.md) · [Hodnocení jídla](../../medicina/hodnoceni-jidla.md) · [Aktivní inzulin](../../medicina/iob.md)

Osm serverových testových modulů navazuje na [golden sadu bolusové kalkulačky](davka-bolus-golden.md). Hlídají kalkulačku korekce bez jídla, přejmenování korekčního cíle, odhad ISF jen z čistých korekcí, pravidla historie jídla a předvýběru záložky, texty reportu k jídlům a inzulinu a API zápisu dávek, kategorií a událostí jídel. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 165 evidovaných identit: 110 terminálních test cases, 44 vlastních pomocných definic, 8 registračních kořenů (osm pytest modulů jako celek) a 3 vnořené callbacky. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Dávky, IOB a TDD jsou v jednotkách inzulinu U (TDD v U/den), glykemie a korekční cíl v mmol/l, ISF v mmol/l/U, ICR v g/U, sacharidy v g a časy v minutách nebo hodinách. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani pojistek tato stránka nemění ani nehodnotí. Případy API bez medicínské hodnoty to uvádějí výslovně.

- [CALC-DAVKA](../../medicina/davka.md) — složky doporučené dávky k jídlu i korekce.
- [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md) — výběr hlavního návrhu „Z historie“ nebo „Z gramů“ a stav nedostatku dat.
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka (glykemie − korekční cíl) ÷ ISF, odečet IOB a trend.
- [CALC-IOB-AUTORITA](../../medicina/davka.md) — který IOB vstupuje do dávky a kdy je nejistý.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — pojistky G2, G3, G4, G5, G10, G_abs a upozornění na 40 % TDD.
- [CALC-NA-PERO](../../medicina/davka.md) — převod hotového návrhu na krok pera.
- [CALC-POTVRZENI](../../medicina/davka.md) — uložený návrh a jeho potvrzení.
- [CALC-ISF-KOREKCE](../../medicina/isf.md) — ISF z jedné čisté korekce: pokles po 3 h dělený zapůsobeným inzulinem.
- [CALC-ISF-MEDIAN](../../medicina/isf.md) — medián a použitelnost bloku a dne.
- [CALC-ISF-VYBER](../../medicina/isf.md) — výběr ISF a korekčního cíle pro návrh.
- [CALC-ICR](../../medicina/isf.md) — dávka ze sacharidů podle ICR.
- [CALC-TDD-FALLBACK](../../medicina/isf.md) — náhradní ISF ze 100/TDD.
- [CALC-IOB](../../medicina/iob.md) — model aktivního inzulinu a zbývající podíl dávky.
- [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — historické dávky jídla a neznámý poměr porce.
- [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md) — výzva k sacharidům místo inzulinu.
- [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md) — úspěch jídelního protokolu a dostatek dat CGM.
- [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md) — kandidáti nezaznamenaných jídel včetně opožděné větve.
- [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md) — sekce Bolus timing v reportu.
- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) — zobrazení stackingu a popisu modelu IOB v reportu.
- [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings) — informační rady N1 až N3 ke korekci.

Komentáře a docstringy testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu.

## Modul 1: `test_d8_4_jidla_inzulin_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_4_jidla_inzulin_2026_10_06.py`

Serverový modul D8-4 (6. 10. 2026) hlídá texty HTML reportu k jídlům a inzulinu, česky i anglicky: obecnou větu boxu opožděné absorpce s citací L3-04 (S5-33), větu sekce Bolus timing s citací L1-19 (S5-35) a popis modelu IOB jako „exponenciální křivka účinku podle OpenAPS oref0“ s citacemi L2-35 a L2-23 (S5-113). Report skládá [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad daty [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a). Případy čtou jen vyrobený HTML text; čísla reportu nepočítají. Modul importuje pomocníky jiných testových modulů: `_adv` z `test_d7_4_jidla_bolusy_2026_10_06.py`, `_cislo` a `_cituje` z `test_d8_2_citace_2026_10_06.py`, `_czech_hits` z `test_report_en_p3b_2026_09_28.py` a modul `test_d2_2_stacking_minimum_2026_10_03.py` jako `d22`. Ty se v tomto balíku nečetly; jejich význam popisuji jen podle jména a použití.

### Dohledatelné test cases

<a id="symbol-9ab3576dacd17db4"></a>
#### 1. Česká verze bez zakázaných frází

**ID:** `SYMBOL-9ab3576dacd17db4` · **Funkce:** `99–100` · **Původní název:** `test_zakazane_fraze_pryc_cz_2026_10_06`

**Příprava:** Fixture `html_cs` (report z `_render("cs")`).

**Požadovaný assert contract:** Žádná z deseti frází konstanty `ZAKAZANE_CS` (např. `45–60 min`, `vytváří stacking`, `Fiasp ~5`, `biexponencial`) se v HTML nevyskytuje; seznam nálezů je `[]`.

**Meze:** Shoda řetězců rozlišuje velikost písmen. Hlídá jen vyjmenované fráze. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-e03d31ce38967ed4"></a>
#### 2. Anglická verze bez zakázaných frází

**ID:** `SYMBOL-e03d31ce38967ed4` · **Funkce:** `103–104` · **Původní název:** `test_zakazane_fraze_pryc_en_2026_10_06`

**Příprava:** Fixture `html_en` (report z `_render("en")`).

**Požadovaný assert contract:** Žádná z osmi frází `ZAKAZANE_EN` (např. `creates stacking`, `NovoRapid ~15`, `biexponential`) se v HTML nevyskytuje; porovnání je bez ohledu na velikost písmen.

**Meze:** Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-e012c383cbfc870b"></a>
#### 3. Box opožděné absorpce: obecná věta s citací L3-04

**ID:** `SYMBOL-e012c383cbfc870b` · **Funkce:** `109–113` · **Původní název:** `test_opozdena_absorpce_obecna_veta_s_l3_04_2026_10_06`

**Příprava:** Fixture `html_cs`; data reportu mají jednoho opožděného kandidáta (`low_delayed_confidence` 1).

**Požadovaný assert contract:** HTML obsahuje větu `TUK` („Tuk a bílkoviny mohou způsobit pozdní vzestup glykemie po jídle“), `_cituje(html_cs, TUK, "L3-04")` je pravdivé a HTML obsahuje literál `nárůst +1,5 za 90–180 min po bolusu`.

**Meze:** Podle komentáře zůstává okno 90–180 min jen jako definice kritéria v boxu nezaznamenaných jídel; jednotku čísla +1,5 literál neuvádí. Význam `_cituje` se zde nečetl. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-d705db70764536e2"></a>
#### 4. Bez opožděných kandidátů box chybí

**ID:** `SYMBOL-d705db70764536e2` · **Funkce:** `116–132` · **Původní název:** `test_opozdena_absorpce_bez_boxu_bez_kandidatu_2026_10_06`

**Příprava:** Vlastní data reportu: `phantom_meals` s jedním kandidátem vysoké jistoty a `low_delayed_confidence` 0; argumenty `bolus_timing` a `avg_iob_hourly` se nepředávají a výchozí hodnoty `_adv` se zde nečetly. Report česky přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0).

**Požadovaný assert contract:** Věta `TUK` v HTML není.

**Meze:** Docstring tvrdí, že se neukáže ani citace L3-04; test kontroluje jen větu. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-c96cdc4e638e1643"></a>
#### 5. Bolus timing s daty: věta o konsenzu s citací L1-19

**ID:** `SYMBOL-c96cdc4e638e1643` · **Funkce:** `137–141` · **Původní název:** `test_bolus_timing_konsenzus_15_min_s_l1_19_2026_10_06`

**Příprava:** Fixture `html_cs`; Bolus timing má 5 dávek, průměr 12 min a 40 % před jídlem.

**Požadovaný assert contract:** HTML obsahuje větu „Prandiální inzulin se podle konsenzu podává asi {N} min před jídlem“, kde N je konstanta `rh.BOLUS_PRED_JIDLEM_MIN_D84`, tato věta má citaci L1-19 a HTML obsahuje literál `Kladné = inzulin po jídle.<br>`.

**Meze:** Název uvádí 15 min, test ale číslo bere z konstanty a jeho hodnotu nekontroluje; hodnota konstanty se zde nečetla. Vazba: [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md).

<a id="symbol-05691b10a5e394eb"></a>
#### 6. Bolus timing při málo datech: stejná věta s citací

**ID:** `SYMBOL-05691b10a5e394eb` · **Funkce:** `144–149` · **Původní název:** `test_bolus_timing_malo_dat_konsenzus_s_l1_19_2026_10_06`

**Příprava:** `_render("cs", bt_count=0)`: počet dávek 0, průměr a procento `None`.

**Požadovaný assert contract:** Věta o konsenzu s konstantou a citací L1-19 je v HTML i bez dat a fráze `ovlivňuje výšku` v něm není.

**Meze:** Text sekce „málo dat“ jinak nekontroluje. Vazba: [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md).

<a id="symbol-40222e0c416ff4e4"></a>
#### 7. Číslo minut ve větě pochází z konstanty

**ID:** `SYMBOL-40222e0c416ff4e4` · **Funkce:** `152–154` · **Původní název:** `test_bolus_timing_cislo_z_konstanty_2026_10_06`

**Příprava:** `monkeypatch` nastaví `rh.BOLUS_PRED_JIDLEM_MIN_D84` na 77 a vyrobí český report `_render("cs")`.

**Požadovaný assert contract:** HTML obsahuje `podává asi 77 min před jídlem` (77 min).

**Meze:** Ověřuje jen, že text přebírá hodnotu konstanty; 77 min je testovací náhrada, ne doporučení. Vazba: [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md).

<a id="symbol-3b13cee2787aabc1"></a>
#### 8. Profil IOB × CGM: popis modelu oref0 s citacemi

**ID:** `SYMBOL-3b13cee2787aabc1` · **Funkce:** `159–162` · **Původní název:** `test_iob_profil_exponencialni_oref0_s_citacemi_2026_10_06`

**Příprava:** Fixture `html_cs`; data mají 24 hodinových bodů s průměrným IOB 1,2 U a CGM 7,5 mmol/l.

**Požadovaný assert contract:** HTML obsahuje `IOB: ` + `OREF` („exponenciální křivka účinku podle OpenAPS oref0“), věta `OREF` má citaci L2-35 a věta `DIA` („; k délce účinku (DIA) viz Walsh 2014“) citaci L2-23.

**Meze:** Hodnoty profilu nekontroluje. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-cc9c7b865ba4d058"></a>
#### 9. Stacking: popis modelu IOB s citacemi a bez „biexponenciální“

**ID:** `SYMBOL-cc9c7b865ba4d058` · **Funkce:** `166–171` · **Dekorátory:** ř. 165 · **Původní název:** `test_stacking_popis_modelu_iob_2026_10_06`

**Příprava:** Parametrizace `zname, stacking, celkem` = (30, 12, 60) a (0, 0, 40); HTML z `d22._render(d22._stats(...))`.

**Požadovaný assert contract:** HTML obsahuje `IOB model: ` + `OREF`, věty `OREF` a `DIA` mají citace L2-35 a L2-23 a řetězec `biexponencial` v HTML není.

**Meze:** Význam tří čísel a obsah `d22._stats` se zde nečetly; počty stackingu případ nekontroluje. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-2958d52e66f0857d"></a>
#### 10. Strážní test: kód IOB odpovídá textu o oref0

**ID:** `SYMBOL-2958d52e66f0857d` · **Funkce:** `174–180` · **Původní název:** `test_model_iob_v_kodu_je_exponenciala_oref0_beze_zmeny_2026_10_06`

**Příprava:** `inspect.getsource` funkce [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb).

**Požadovaný assert contract:** Zdrojový text obsahuje řádky `tau = peak * (1 - peak / dia) / (1 - 2 * peak / dia)` a `a = 2 * tau / dia` a `iob_service.IOB_MODEL == "biexponential"`.

**Meze:** Kontroluje text zdroje a název konfigurace, ne číselný výsledek IOB. Komentář vysvětluje `"biexponential"` jako historický název konfigurace, takže nejde o rozpor s textem reportu. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-af2ae1403eb49928"></a>
#### 11. Oddíl zdrojů obsahuje čtyři citace

**ID:** `SYMBOL-af2ae1403eb49928` · **Funkce:** `183–185` · **Původní název:** `test_zdroje_l2_35_l3_04_l1_19_v_oddilu_2026_10_06`

**Příprava:** Fixture `html_cs`.

**Požadovaný assert contract:** Pro klíče L2-35, L2-23, L3-04 a L1-19 vrací `_cislo(html_cs, klic)` pravdivou hodnotu.

**Meze:** Co přesně `_cislo` vrací, se zde nečetlo. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md), [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-d3db2ec127f0ee9f"></a>
#### 12. Anglický report: nové věty a bez češtiny

**ID:** `SYMBOL-d3db2ec127f0ee9f` · **Funkce:** `190–195` · **Původní název:** `test_anglicky_report_d8_4_bez_cestiny_2026_10_06`

**Příprava:** Fixture `html_en`.

**Požadovaný assert contract:** HTML obsahuje `TUK_EN`, `BT_EN` („min before the meal“), `IOB: ` + `OREF_EN` a `DIA_EN`; `_czech_hits(html_en) == []`.

**Meze:** Detektor češtiny `_czech_hits` se zde nečetl. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-461dcffadf7c4e83"></a>
#### 13. Anglický stacking a málo dat bez češtiny

**ID:** `SYMBOL-461dcffadf7c4e83` · **Funkce:** `198–203` · **Původní název:** `test_anglicky_stacking_a_malo_dat_bez_cestiny_2026_10_06`

**Příprava:** `d22._render(d22._stats(30, 12), locale="en")` a `_render("en", bt_count=0)`.

**Požadovaný assert contract:** Stackingový HTML obsahuje `IOB model: ` + `OREF_EN` a `DIA_EN` a `_czech_hits` vrací pro něj `[]`; `_czech_hits` vrací `[]` i pro anglický report bez dat Bolus timing.

**Meze:** `d22._stats` se zde volá jen se dvěma argumenty; význam se nečetl. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-d8-4-jidla-inzulin-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_4_jidla_inzulin_2026_10_06.py` · **Umístění:** `1–203` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje zadání D8-4 a otázky T-16, T-17 a T-19 a říká, že testy kromě strážního testu modelu na kódu před opravou padaly; to je historické tvrzení, ne zde provedený běh. Docstring dále uvádí „Bez DB (`--noconftest`)“ jako projektový pokyn. Na úrovni modulu jsou konstanty `UTC`, `ZAKAZANE_CS` (10 frází), `ZAKAZANE_EN` (8 frází) a věty `TUK`, `TUK_EN`, `BT`, `BT_EN`, `OREF`, `OREF_EN`, `DIA`, `DIA_EN` (ř. 38–58) bez vlastní identity. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-3caf15457b101b74"></a>
#### `_render`

**ID:** `SYMBOL-3caf15457b101b74` · **Umístění:** `61–84` · **Role:** pomocná definice

Sestaví data reportu a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Vstupy: `locale` (výchozí `cs`) a klíčové `bt_count` (výchozí 5). Data: `_adv_d74` s `phantom_meals` (3 kandidáti: vysoká 1, střední 0, nízká 1, opožděná 1), `bolus_timing` (počet `bt_count`, průměr 12 min a 40 % před jídlem, při nule `None`) a `avg_iob_hourly` (24 hodin, IOB 1,2 U, CGM 7,5 mmol/l); [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní s TIR 80 %, TBR1 1 %, TAR1 19 %, 4000 hodnotami, průměrem 7,5 mmol/l a 95 % aktivity senzoru. Období začíná i končí „teď“. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md), [CALC-REPORT-BOLUS-TIMING-HISTOGRAM](../../technika/report-jidla-a-parovani-davek.md), [CALC-IOB](../../medicina/iob.md). Použití: 3 z 13 případů modulu ([`test_bolus_timing_malo_dat_konsenzus_s_l1_19_2026_10_06`](#symbol-05691b10a5e394eb), [`test_bolus_timing_cislo_z_konstanty_2026_10_06`](#symbol-40222e0c416ff4e4), [`test_anglicky_stacking_a_malo_dat_bez_cestiny_2026_10_06`](#symbol-461dcffadf7c4e83)); v definicích [`html_cs`](#symbol-2253caa3cfe16d76), [`html_en`](#symbol-3b569ae101c4739f).

<a id="symbol-2253caa3cfe16d76"></a>
#### `html_cs`

**ID:** `SYMBOL-2253caa3cfe16d76` · **Umístění:** `88–89` · **Dekorátory:** ř. 87 · **Role:** pomocná definice

Fixture s rozsahem `module` (dekorátor na ř. 87): vrátí `_render("cs")`. Použití: 5 z 13 případů modulu ([`test_zakazane_fraze_pryc_cz_2026_10_06`](#symbol-9ab3576dacd17db4), [`test_opozdena_absorpce_obecna_veta_s_l3_04_2026_10_06`](#symbol-e012c383cbfc870b), [`test_bolus_timing_konsenzus_15_min_s_l1_19_2026_10_06`](#symbol-c96cdc4e638e1643), [`test_iob_profil_exponencialni_oref0_s_citacemi_2026_10_06`](#symbol-3b13cee2787aabc1), [`test_zdroje_l2_35_l3_04_l1_19_v_oddilu_2026_10_06`](#symbol-af2ae1403eb49928)).

<a id="symbol-3b569ae101c4739f"></a>
#### `html_en`

**ID:** `SYMBOL-3b569ae101c4739f` · **Umístění:** `93–94` · **Dekorátory:** ř. 92 · **Role:** pomocná definice

Fixture s rozsahem `module` (dekorátor na ř. 92): vrátí `_render("en")`. Použití: 2 z 13 případů modulu ([`test_zakazane_fraze_pryc_en_2026_10_06`](#symbol-e03d31ce38967ed4), [`test_anglicky_report_d8_4_bez_cestiny_2026_10_06`](#symbol-d3db2ec127f0ee9f)).

## Modul 2: `test_historie_jidla_pravidla_2026_09_2x.py`

**Zdroj:** `backend/tests/test_historie_jidla_pravidla_2026_09_2x.py`

Serverový modul V2b-A1 hlídá, co smí do historie jídla, kdy je jídlo „úspěšné“, kterou záložku návrhu aplikace předvybere a jak se doplní IOB skupina. Docstring cituje rozhodnutí majitele K2-2 B (C01), Q3 c A (C03), K5-3 (C02), K4-2 (NEW13) a C22. Návrh jde přes skutečné [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad testovací databází; protokoly staví [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) a hodnotí [`evaluate_pending_outcomes`](../backend/protokoly-jidel.md#symbol-4bdf4c6da1d65399). Docstring říká, že čísla jsou testovací, ne doporučení dávky. Příprava závisí na fixture `db`, `test_user`, `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-4375be1f1816ab7d"></a>
#### 1. Korekce v 10:45 není dávka k obědu

**ID:** `SYMBOL-4375be1f1816ab7d` · **Funkce:** `157–195` · **Dekorátory:** ř. 156 · **Původní název:** `test_c01_korekce_v_10_45_neni_davka_k_obedu`

**Příprava:** Profil `_profil` a bazál `_bazal`. Tři obědy (před 2, 3 a 4 dny ve 12:00 UTC): nepřiřazená korekce 2,0 U v 10:45, jídlo, [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c) a `_uspesny`. Potom ke každému obědu dávka 6,0 U ve 12:10 přiřazená k jídlu, nová stavba protokolu a `_uspesny`.

**Požadovaný assert contract:** Před přiřazením: `_navrh` vrací `suggested_dose is None` a `G7_insufficient_data` je v `guardrails_applied`. Po přiřazení: `primary_source == "midi"`, `suggested_dose == 6.0` U, `breakdown["meal_dose"] == 6.0` U, `midi_avg == 6.0` U a `midi_suggestion["count"] == 3`.

**Meze:** Čas 10:45 a 12:00 je v UTC podle `_den`. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-1e50ea054bae5f25"></a>
#### 2. Dávka k jinému jídlu se do historie nepoužije

**ID:** `SYMBOL-1e50ea054bae5f25` · **Funkce:** `199–210` · **Dekorátory:** ř. 198 · **Původní název:** `test_c01_davka_k_jinemu_jidlu_se_nikdy_nepouzije`

**Příprava:** Profil (ICR 10 g/U). Tři úspěšné protokoly `_historie` jen s bolusem 8,0 U `linked_to: "other_meal"`. Návrh se sacharidy 50 g.

**Požadovaný assert contract:** `primary_source == "icr"`, `suggested_dose == 5.0` U a `midi_suggestion is None`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-d0d2e789904c69dd"></a>
#### 3. Starý protokol bez značky vazby se nepoužije

**ID:** `SYMBOL-d0d2e789904c69dd` · **Funkce:** `214–225` · **Dekorátory:** ř. 213 · **Původní název:** `test_c01_stary_protokol_bez_znacky_se_nepouzije`

**Příprava:** Tři úspěšné protokoly s bolusem 4,0 U bez klíče `linked_to`; návrh bez sacharidů.

**Požadovaný assert contract:** `suggested_dose is None` a `G7_insufficient_data` je v `guardrails_applied`.

**Meze:** Přestavbu V2b-A2 z docstringu neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md).

<a id="symbol-86462cf58cee756c"></a>
#### 4. Pravidlo „co smí do historie“ je jedna funkce

**ID:** `SYMBOL-86462cf58cee756c` · **Funkce:** `228–241` · **Původní název:** `test_c01_pravidlo_davky_k_jidlu_je_jedna_funkce`

**Příprava:** Objekt s akcemi: bolusy 2,0 U `unlinked`, 8,0 U `other_meal`, 6,0 U `this_meal`, 1,0 U bez vazby, jídlo a 2,5 U `this_meal`. Bez DB.

**Požadovaný assert contract:** [`davky_k_jidlu`](../backend/protokoly-jidel.md#symbol-5f532eb242abb2d8) vrací `[6.0, 2.5]` (U); pro jedinou akci 2,0 U `unlinked` vrací `[]`.

**Meze:** Synchronní případ bez fixture. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-716fece552f0b6fc"></a>
#### 5. Pizza a výpadek senzoru: nelze posoudit

**ID:** `SYMBOL-716fece552f0b6fc` · **Funkce:** `257–278` · **Dekorátory:** ř. 256 · **Původní název:** `test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`

**Příprava:** Profil, bazál a `_pizza` (před 2 dny v 19:00, dávka 5,0 U). CGM jen v minutách 0 až 20 po 5 min (6,00 až 6,20 mmol/l). Potom [`evaluate_pending_outcomes`](../backend/protokoly-jidel.md#symbol-4bdf4c6da1d65399).

**Požadovaný assert contract:** Protokol má `outcome_evaluated is True` a `success is None`. Návrh se sacharidy 80 g: `primary_source == "icr"`, `suggested_dose == 8.0` U a `midi_suggestion is None`.

**Meze:** Podíl pokrytí sám nečte. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-cc03da5a30a69954"></a>
#### 6. Mladý protokol s málo daty se ještě nehodnotí

**ID:** `SYMBOL-cc03da5a30a69954` · **Funkce:** `282–296` · **Dekorátory:** ř. 281 · **Původní název:** `test_c03_mlady_protokol_s_malo_daty_ceka`

**Příprava:** Jídlo před 5 h, dávka 5,0 U přiřazená k jídlu, stavba protokolu, CGM 6,0 mmol/l v minutách 0 až 20; potom [`evaluate_pending_outcomes`](../backend/protokoly-jidel.md#symbol-4bdf4c6da1d65399).

**Požadovaný assert contract:** `outcome_evaluated is False` a `success is None`.

**Meze:** Bez profilu a bazálu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-bf2bf990e6726f13"></a>
#### 7. Plná křivka je úspěch při každé kadenci

**ID:** `SYMBOL-bf2bf990e6726f13` · **Funkce:** `301–312` · **Dekorátory:** ř. 299–300 · **Původní název:** `test_c03_plna_krivka_je_uspech_pri_kazde_kadenci`

**Příprava:** Parametrizace `kadence` 1, 5 a 15 min. `_pizza` a CGM 6,5 mmol/l od 0 do 240 min s danou kadencí; potom [`evaluate_pending_outcomes`](../backend/protokoly-jidel.md#symbol-4bdf4c6da1d65399).

**Požadovaný assert contract:** `outcome_evaluated is True` a `success is True` pro všechny tři kadence.

**Meze:** Docstring říká, že se pokrytí měří časem; test to dokládá jen shodným výsledkem tří kadencí. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-739412b542796e32"></a>
#### 8. Díra v datech nad 30 min: nelze posoudit

**ID:** `SYMBOL-739412b542796e32` · **Funkce:** `317–330` · **Dekorátory:** ř. 315–316 · **Původní název:** `test_c03_dira_nad_30_min_nelze_posoudit`

**Příprava:** Parametrizace `(dira_min, ocekavano)` = (25, `True`) a (35, `None`). CGM 6,5 mmol/l po 5 min od 0 do 240 min bez bodů v intervalu 100 až 100 + `dira_min` min (krajní body zůstávají).

**Požadovaný assert contract:** `outcome_evaluated is True` a `success is ocekavano`: úspěch pro 25 min, `None` pro 35 min.

**Meze:** Docstring uvádí pokrytí asi 85 %; test pokrytí nečte. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-d09c3334f9863b95"></a>
#### 9. Smazané, kalibrační a ruční hodnoty se do pokrytí nepočítají

**ID:** `SYMBOL-d09c3334f9863b95` · **Funkce:** `335–352` · **Dekorátory:** ř. 333–334 · **Původní název:** `test_c03_smazana_kalibracni_a_rucni_hodnota_se_nepocita`

**Příprava:** Parametrizace `druh`: `smazane`, `kalibrace`, `rucni`. CGM 6,5 mmol/l po 5 min od 0 do 240 min; body nad 60 min mají `is_deleted`, `is_calibration` nebo zdroj `manual`.

**Požadovaný assert contract:** `outcome_evaluated is True` a `success is None`.

**Meze:** Docstring uvádí reálné pokrytí asi 27 %; test pokrytí nečte. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-77a8b2b1b54da39c"></a>
#### 10. Pravidlo dostatku dat je jedna čistá funkce

**ID:** `SYMBOL-77a8b2b1b54da39c` · **Funkce:** `355–364` · **Původní název:** `test_c03_pokryti_a_dira_cista_funkce`

**Příprava:** Začátek 1. 9. 2026 19:00 UTC. Plná řada 0 až 240 min po 5 min, krátká řada 0 až 20 min a prázdný seznam. Volání [`dostatek_dat_cgm`](../backend/protokoly-jidel.md#symbol-89a6bccdcc475ed7).

**Požadovaný assert contract:** Plná řada: `ok` pravdivé, pokrytí ≈ 1,0 a největší díra ≈ 5,0 min. Krátká řada: `ok` nepravdivé, pokrytí pod 0,7 a díra nad 30 min. Prázdný seznam: první prvek je `False`.

**Meze:** Synchronní případ bez DB. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md).

<a id="symbol-bd5b66c0294d8a5f"></a>
#### 11. Pod 3 podáními je předvybráno „Z gramů“

**ID:** `SYMBOL-bd5b66c0294d8a5f` · **Funkce:** `373–390` · **Dekorátory:** ř. 371–372 · **Původní název:** `test_k5_3_pod_3_podani_je_predvybrano_z_gramu`

**Příprava:** Parametrizace `podani` 0, 1 a 2. Profil (ICR 10 g/U) a daný počet úspěšných protokolů s vlastní dávkou 9,0 U (`_vlastni`). Návrh se sacharidy 60 g.

**Požadovaný assert contract:** `primary_source == "icr"`, `suggested_dose == 6.0` U a `icr_suggestion["dose"] == 6.0` U. Pro 0 podání `midi_suggestion is None`; jinak `midi_suggestion` má `dose == 9.0` U, `informativni is True`, `count == podani` a `min_podani == 3`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-238e5ac04ba4d210"></a>
#### 12. Od 3 podání je předvybrána historie

**ID:** `SYMBOL-238e5ac04ba4d210` · **Funkce:** `394–403` · **Dekorátory:** ř. 393 · **Původní název:** `test_k5_3_od_3_podani_je_predvybrana_historie`

**Příprava:** Profil a tři úspěšné protokoly s vlastní dávkou 9,0 U; sacharidy 60 g.

**Požadovaný assert contract:** `primary_source == "midi"`, `suggested_dose == 9.0` U, `midi_suggestion["informativni"] is False` a `icr_suggestion["dose"] == 6.0` U.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-0eaf8a7b25bdff71"></a>
#### 13. Počítají se podání, ne protokoly

**ID:** `SYMBOL-0eaf8a7b25bdff71` · **Funkce:** `407–424` · **Dekorátory:** ř. 406 · **Původní název:** `test_k5_3_pocitaji_se_podani_ne_protokoly`

**Příprava:** Tři úspěšné protokoly: dva s vlastní dávkou 9,0 U, třetí jen s nepřiřazenou korekcí 2,0 U. Návrh se sacharidy 60 g a znovu bez sacharidů.

**Požadovaný assert contract:** Se sacharidy: `primary_source == "icr"`, `midi_suggestion["count"] == 2` a `confidence == "low"`. Bez sacharidů: `suggested_dose is None` a `G7_insufficient_data` v `guardrails_applied`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-d3dbc4470bfe75c2"></a>
#### 14. Záporná dávka „Z gramů“ pod 3 podáními vede k výzvě k jídlu

**ID:** `SYMBOL-d3dbc4470bfe75c2` · **Funkce:** `428–445` · **Dekorátory:** ř. 427 · **Původní název:** `test_k5_3_icr_zaporne_pod_3_podani_je_vyzva_k_jidlu`

**Příprava:** Profil (ICR 10 g/U, ISF 2 mmol/l/U, cíl 6,0 mmol/l) a jeden úspěšný protokol s 9,0 U. Přímé volání [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 4,2 mmol/l, IOB 0 U a sacharidy 5 g.

**Požadovaný assert contract:** `r.get("eat_carbs_instead") is True`.

**Meze:** Komentář odvozuje 0,5 U + (4,2 − 6) ÷ 2 = −0,4 U a informativní historii 8,1 U; test tato čísla neasertuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-82c28484a833b406"></a>
#### 15. Staré jídlo bez časové osy IOB dostane IOB skupinu

**ID:** `SYMBOL-82c28484a833b406` · **Funkce:** `453–470` · **Dekorátory:** ř. 452 · **Původní název:** `test_new13_stare_jidlo_bez_timeline_dostane_iob_skupinu`

**Příprava:** Jídlo před 200 dny ve 12:00, korekce 3,0 U o 1 h dřív, vlastní dávka jídla 4,0 U o 10 min dřív a prostřik 2,0 U o 5 min dřív; stavba protokolu. Očekávaná hodnota z [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) jen pro korekci.

**Požadovaný assert contract:** `iob_before` není `None`, rovná se zaokrouhlené očekávané hodnotě s tolerancí 0,01 U, je kladné a `iob_cluster_bucket` je `medium` nebo `high`.

**Meze:** Vyloučení vlastní dávky a prostřiku dokládá jen shoda s IOB samotné korekce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-27216b5a7bae49e4"></a>
#### 16. Bez dávek je IOB 0 a skupina „low“

**ID:** `SYMBOL-27216b5a7bae49e4` · **Funkce:** `474–482` · **Dekorátory:** ř. 473 · **Původní název:** `test_new13_bez_davek_je_skupina_low`

**Příprava:** Jídlo před 200 dny bez dávek; stavba protokolu.

**Požadovaný assert contract:** `iob_before == 0.0` U a `iob_cluster_bucket == "low"`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-eaeddda39d164ecc"></a>
#### 17. Existující časová osa IOB má přednost

**ID:** `SYMBOL-eaeddda39d164ecc` · **Funkce:** `486–498` · **Dekorátory:** ř. 485 · **Původní název:** `test_new13_timeline_ma_prednost`

**Příprava:** Jídlo před 3 dny ve 12:00, dávka 3,0 U o 1 h dřív a záznam `IOBTimeline` v čase jídla s hodnotou 0,3 U (`pen_scan`).

**Požadovaný assert contract:** `iob_before == 0.3` U a `iob_cluster_bucket == "low"`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-4f1e933af019b23d"></a>
#### 18. Neznámý poměr porce se sacharidy neříká „Nedoporučuji“

**ID:** `SYMBOL-4f1e933af019b23d` · **Funkce:** `506–525` · **Dekorátory:** ř. 505 · **Původní název:** `test_c22_neznamy_pomer_porce_se_sacharidy_nerika_nedoporucuji`

**Příprava:** Profil (ICR 10 g/U). Přímé volání [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s `meal_id=0`, 100 g (`portion_unit="g"`) bez katalogových údajů, CGM 6,0 mmol/l, IOB 0 U a sacharidy 30 g.

**Požadovaný assert contract:** `suggested_dose == 3.0` U a `primary_source == "icr"`; spojená varování neobsahují `Nedoporučuji` a obsahují `Historii tohoto jídla nelze použít`; `G_portion_unresolved` je v `guardrails_applied`.

**Meze:** Případ nežádá fixture `test_meal`. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-ICR](../../medicina/isf.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-historie-jidla-pravidla-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_historie_jidla_pravidla_2026_09_2x.py` · **Umístění:** `1–525` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Importuje `services.meal_protocol_service` jako `mps`, `bolus_calculator_service` jako `bcs`, modely dávek, jídel, protokolů, CGM, profilu a časové osy IOB a funkci `calculate_iob_at_time`. Docstring cituje rozhodnutí majitele a záznam `V2b-A1.md` (nečteno) o tom, které testy s hvězdičkou na starém kódu spadly. Nemá konstanty modulu ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-b0bf762cd806cb96"></a>
#### `_ted`

**ID:** `SYMBOL-b0bf762cd806cb96` · **Umístění:** `48–49` · **Role:** pomocná definice

Vrátí aktuální čas v UTC. Použití: 3 z 18 případů modulu ([`test_c03_mlady_protokol_s_malo_daty_ceka`](#symbol-cc03da5a30a69954), [`test_k5_3_icr_zaporne_pod_3_podani_je_vyzva_k_jidlu`](#symbol-d3dbc4470bfe75c2), [`test_c22_neznamy_pomer_porce_se_sacharidy_nerika_nedoporucuji`](#symbol-4f1e933af019b23d)); v definicích [`_den`](#symbol-82b0a7aa30c19603), [`_historie`](#symbol-dc94dd077b325776), [`_navrh`](#symbol-434075a9d6b3867a).

<a id="symbol-82b0a7aa30c19603"></a>
#### `_den`

**ID:** `SYMBOL-82b0a7aa30c19603` · **Umístění:** `52–54` · **Role:** pomocná definice

Vrátí čas `dni_zpet` dní před teď s nastavenou hodinou a minutou a nulovými sekundami, v UTC. Použití: 4 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_new13_stare_jidlo_bez_timeline_dostane_iob_skupinu`](#symbol-82c28484a833b406), [`test_new13_bez_davek_je_skupina_low`](#symbol-27216b5a7bae49e4), [`test_new13_timeline_ma_prednost`](#symbol-eaeddda39d164ecc)); v definicích [`_bazal`](#symbol-aca51165ad92091d), [`_pizza`](#symbol-53521832cdd23740).

<a id="symbol-84bc8dc6e72aca53"></a>
#### `_profil`

**ID:** `SYMBOL-84bc8dc6e72aca53` · **Umístění:** `57–60` · **Role:** pomocná definice

Přidá `UserProfile` s ICR 10 g/U (parametr `icr`), ručním ISF 2,0 mmol/l/U a korekčním cílem 6,0 mmol/l a provede `flush`. Docstring: při CGM 6,0 mmol/l je korekce 0. Vazba: [CALC-ICR](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md). Použití: 9 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c01_davka_k_jinemu_jidlu_se_nikdy_nepouzije`](#symbol-1e50ea054bae5f25), [`test_c01_stary_protokol_bez_znacky_se_nepouzije`](#symbol-d0d2e789904c69dd), [`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc), [`test_k5_3_pod_3_podani_je_predvybrano_z_gramu`](#symbol-bd5b66c0294d8a5f), [`test_k5_3_od_3_podani_je_predvybrana_historie`](#symbol-238e5ac04ba4d210), [`test_k5_3_pocitaji_se_podani_ne_protokoly`](#symbol-0eaf8a7b25bdff71), [`test_k5_3_icr_zaporne_pod_3_podani_je_vyzva_k_jidlu`](#symbol-d3dbc4470bfe75c2), [`test_c22_neznamy_pomer_porce_se_sacharidy_nerika_nedoporucuji`](#symbol-4f1e933af019b23d)).

<a id="symbol-04802e4008c63637"></a>
#### `_jidlo`

**ID:** `SYMBOL-04802e4008c63637` · **Umístění:** `63–71` · **Role:** pomocná definice

Přidá `MealEvent` daného jídla v čase `ts` s 1,0 porce, zdrojem `mobile` a náhodným klíčem idempotence; po `flush` ho vrátí. Použití: 5 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c03_mlady_protokol_s_malo_daty_ceka`](#symbol-cc03da5a30a69954), [`test_new13_stare_jidlo_bez_timeline_dostane_iob_skupinu`](#symbol-82c28484a833b406), [`test_new13_bez_davek_je_skupina_low`](#symbol-27216b5a7bae49e4), [`test_new13_timeline_ma_prednost`](#symbol-eaeddda39d164ecc)); v definici [`_pizza`](#symbol-53521832cdd23740).

<a id="symbol-104a15037d8f7540"></a>
#### `_davka`

**ID:** `SYMBOL-104a15037d8f7540` · **Umístění:** `74–82` · **Role:** pomocná definice

Přidá rychlou dávku NovoRapid v U se zdrojem `novopen6`, volitelně přiřazenou k události jídla (`meal_event_id`) nebo označenou jako prostřik (`is_prime`); po `flush` ji vrátí. Použití: 4 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c03_mlady_protokol_s_malo_daty_ceka`](#symbol-cc03da5a30a69954), [`test_new13_stare_jidlo_bez_timeline_dostane_iob_skupinu`](#symbol-82c28484a833b406), [`test_new13_timeline_ma_prednost`](#symbol-eaeddda39d164ecc)); v definici [`_pizza`](#symbol-53521832cdd23740).

<a id="symbol-aca51165ad92091d"></a>
#### `_bazal`

**ID:** `SYMBOL-aca51165ad92091d` · **Umístění:** `85–93` · **Role:** pomocná definice

Přidá `dni` dávek bazálu Tresiba po `jednotek` U (výchozí 30 U po 10 dní) v 7:00 předchozích dní a provede `flush`. Docstring: realistické TDD, aby strop G2 netvořily jen testovací bolusy. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md). Použití: 2 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc)).

<a id="symbol-31c70e68223e55ea"></a>
#### `_protokol`

**ID:** `SYMBOL-31c70e68223e55ea` · **Umístění:** `96–100` · **Role:** pomocná definice

Načte `MealProtocol` podle události jídla s `populate_existing` a vrátí právě jeden řádek. Použití: 9 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc), [`test_c03_mlady_protokol_s_malo_daty_ceka`](#symbol-cc03da5a30a69954), [`test_c03_plna_krivka_je_uspech_pri_kazde_kadenci`](#symbol-bf2bf990e6726f13), [`test_c03_dira_nad_30_min_nelze_posoudit`](#symbol-739412b542796e32), [`test_c03_smazana_kalibracni_a_rucni_hodnota_se_nepocita`](#symbol-d09c3334f9863b95), [`test_new13_stare_jidlo_bez_timeline_dostane_iob_skupinu`](#symbol-82c28484a833b406), [`test_new13_bez_davek_je_skupina_low`](#symbol-27216b5a7bae49e4), [`test_new13_timeline_ma_prednost`](#symbol-eaeddda39d164ecc)).

<a id="symbol-dfc9480115a5489c"></a>
#### `_uspesny`

**ID:** `SYMBOL-dfc9480115a5489c` · **Umístění:** `103–108` · **Role:** pomocná definice

Nastaví protokolu `success`, `outcome_evaluated` na `True` a `shared_bolus` na `False` a provede `flush`. Docstring: úspěch se zde netestuje, jen nastavuje. Použití: 1 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d)).

<a id="symbol-dc94dd077b325776"></a>
#### `_historie`

**ID:** `SYMBOL-dc94dd077b325776` · **Umístění:** `111–122` · **Role:** pomocná definice

Zapíše přímo úspěšné protokoly bez události jídla: pro každý seznam bolusů akce bolusů + akci jídla „Burrito“ (1,0 porce), `iob_cluster_bucket` (výchozí `low`) a čas vytvoření 1, 2, … dní zpět. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md). Použití: 6 z 18 případů modulu ([`test_c01_davka_k_jinemu_jidlu_se_nikdy_nepouzije`](#symbol-1e50ea054bae5f25), [`test_c01_stary_protokol_bez_znacky_se_nepouzije`](#symbol-d0d2e789904c69dd), [`test_k5_3_pod_3_podani_je_predvybrano_z_gramu`](#symbol-bd5b66c0294d8a5f), [`test_k5_3_od_3_podani_je_predvybrana_historie`](#symbol-238e5ac04ba4d210), [`test_k5_3_pocitaji_se_podani_ne_protokoly`](#symbol-0eaf8a7b25bdff71), [`test_k5_3_icr_zaporne_pod_3_podani_je_vyzva_k_jidlu`](#symbol-d3dbc4470bfe75c2)).

<a id="symbol-dd401d0a46c38caf"></a>
#### `_vlastni`

**ID:** `SYMBOL-dd401d0a46c38caf` · **Umístění:** `125–126` · **Role:** pomocná definice

Vrátí akci bolusu `u` U s `linked_to: "this_meal"` a posunem 5 min. Použití: 4 z 18 případů modulu ([`test_k5_3_pod_3_podani_je_predvybrano_z_gramu`](#symbol-bd5b66c0294d8a5f), [`test_k5_3_od_3_podani_je_predvybrana_historie`](#symbol-238e5ac04ba4d210), [`test_k5_3_pocitaji_se_podani_ne_protokoly`](#symbol-0eaf8a7b25bdff71), [`test_k5_3_icr_zaporne_pod_3_podani_je_vyzva_k_jidlu`](#symbol-d3dbc4470bfe75c2)).

<a id="symbol-434075a9d6b3867a"></a>
#### `_navrh`

**ID:** `SYMBOL-434075a9d6b3867a` · **Umístění:** `129–141` · **Role:** pomocná definice

Zavolá skutečné [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s CGM 6,0 mmol/l (rovno cíli), IOB 0 U, trendem `stable`, CGM starou 2 min a čerstvou, 1,0 porce a katalogem 1,0 „porce“; sacharidy a další klíčová slova předá. Vazba: [CALC-DAVKA](../../medicina/vyber-navrhu-jidla.md). Použití: 7 z 18 případů modulu ([`test_c01_korekce_v_10_45_neni_davka_k_obedu`](#symbol-4375be1f1816ab7d), [`test_c01_davka_k_jinemu_jidlu_se_nikdy_nepouzije`](#symbol-1e50ea054bae5f25), [`test_c01_stary_protokol_bez_znacky_se_nepouzije`](#symbol-d0d2e789904c69dd), [`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc), [`test_k5_3_pod_3_podani_je_predvybrano_z_gramu`](#symbol-bd5b66c0294d8a5f), [`test_k5_3_od_3_podani_je_predvybrana_historie`](#symbol-238e5ac04ba4d210), [`test_k5_3_pocitaji_se_podani_ne_protokoly`](#symbol-0eaf8a7b25bdff71)).

<a id="symbol-97a475afc6a44a97"></a>
#### `_cgm`

**ID:** `SYMBOL-97a475afc6a44a97` · **Umístění:** `144–149` · **Role:** pomocná definice

Synchronně přidá `GlucoseReading` (výchozí 6,0 mmol/l, zdroj `dexcom_g7`, náhodný klíč) s dalšími poli jako `is_deleted` nebo `is_calibration`; `flush` nedělá. Použití: 5 z 18 případů modulu ([`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc), [`test_c03_mlady_protokol_s_malo_daty_ceka`](#symbol-cc03da5a30a69954), [`test_c03_plna_krivka_je_uspech_pri_kazde_kadenci`](#symbol-bf2bf990e6726f13), [`test_c03_dira_nad_30_min_nelze_posoudit`](#symbol-739412b542796e32), [`test_c03_smazana_kalibracni_a_rucni_hodnota_se_nepocita`](#symbol-d09c3334f9863b95)).

<a id="symbol-53521832cdd23740"></a>
#### `_pizza`

**ID:** `SYMBOL-53521832cdd23740` · **Umístění:** `248–253` · **Role:** pomocná definice

Jídlo `dni` dní zpět v 19:00 UTC, dávka 5,0 U přiřazená k němu ve stejném čase a [`build_protocol`](../backend/protokoly-jidel.md#symbol-3023e89a4d39889c); vrátí událost a čas. Vazba: [CALC-MEAL-OUTCOME](../../medicina/hodnoceni-jidla.md). Použití: 4 z 18 případů modulu ([`test_c03_pizza_a_vypadek_senzoru_nelze_posoudit`](#symbol-716fece552f0b6fc), [`test_c03_plna_krivka_je_uspech_pri_kazde_kadenci`](#symbol-bf2bf990e6726f13), [`test_c03_dira_nad_30_min_nelze_posoudit`](#symbol-739412b542796e32), [`test_c03_smazana_kalibracni_a_rucni_hodnota_se_nepocita`](#symbol-d09c3334f9863b95)).

## Modul 3: `test_insulin.py`

**Zdroj:** `backend/tests/test_insulin.py`

Serverový modul M11 pokrývá endpoint `/api/v1/insulin/doses/`: dávkový zápis přes [`create_doses_batch`](../backend/insulin.md#symbol-511df6a33776dc40) a čtení přes [`list_doses`](../backend/insulin.md#symbol-62184151cb181b21). Hlídá idempotenci, odmítání po položkách podle rozhodnutí O48 (mimo rozsah, budoucí čas), prázdnou dávku, malou odchylku hodin a přihlášení. Množství inzulinu jsou vstupy API v U, ne výsledek výpočtu dávky. Příprava závisí na fixture `client`, `auth_headers` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-85ff3672d8b685a5"></a>
#### 1. Dávkový zápis dvou dávek

**ID:** `SYMBOL-85ff3672d8b685a5` · **Funkce:** `26–35` · **Dekorátory:** ř. 25 · **Původní název:** `test_create_insulin_doses_batch`

**Příprava:** `POST` se dvěma dávkami z `_dose`: 3,0 U a 5,5 U.

**Požadovaný assert contract:** Stav 201, `accepted_count == 2` a `duplicate_count == 0`.

**Meze:** Uložené hodnoty nečte. Bez vazby na CALC: množství je vstup API, ne výsledek výpočtu. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-45862a396e010c57"></a>
#### 2. Stejný klíč idempotence podruhé neuloží

**ID:** `SYMBOL-45862a396e010c57` · **Funkce:** `39–56` · **Dekorátory:** ř. 38 · **Původní název:** `test_insulin_idempotency`

**Příprava:** Dvakrát stejná dávka 4,0 U se stejným `idempotency_key`.

**Požadovaný assert contract:** První odpověď `accepted_count == 1`; druhá `accepted_count == 0` a `duplicate_count == 1`.

**Meze:** Stavové kódy nekontroluje. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-25429a056cd1b06d"></a>
#### 3. Dávka mimo rozsah se odmítne po položce a neuloží

**ID:** `SYMBOL-25429a056cd1b06d` · **Funkce:** `60–76` · **Dekorátory:** ř. 59 · **Původní název:** `test_insulin_validation_out_of_range`

**Příprava:** `POST` s dávkou 500,0 U.

**Požadovaný assert contract:** Stav 201, `accepted_count == 0`, `rejected_items` jako `(index, code, permanent)` je `[(0, "out_of_range", True)]` a následné `GET` vrací `items == []`.

**Meze:** Docstring uvádí mez 0,1–300 U a rozhodnutí O48; test zkouší jen 500 U, ne hranice. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-1d86aa0783e5ef10"></a>
#### 4. Prázdná dávka je chyba požadavku

**ID:** `SYMBOL-1d86aa0783e5ef10` · **Funkce:** `80–86` · **Dekorátory:** ř. 79 · **Původní název:** `test_insulin_empty_batch`

**Příprava:** `POST` s `doses: []`.

**Požadovaný assert contract:** Stav 422.

**Meze:** Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-d18c9f262d0b2a1e"></a>
#### 5. Odchylka hodin o 1 min projde

**ID:** `SYMBOL-d18c9f262d0b2a1e` · **Funkce:** `90–99` · **Dekorátory:** ř. 89 · **Původní název:** `test_insulin_accepts_one_minute_clock_skew`

**Příprava:** Dávka 4,0 U s časem o 1 min v budoucnosti.

**Požadovaný assert contract:** Stav 201 a `accepted_count == 1`.

**Meze:** Přesnou mez tolerance nezkouší. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-44420a34480dba0d"></a>
#### 6. Dávka z budoucnosti se odmítne po položce a neuloží

**ID:** `SYMBOL-44420a34480dba0d` · **Funkce:** `104–125` · **Dekorátory:** ř. 102–103 · **Původní název:** `test_insulin_rejects_unsafe_future_timestamp`

**Příprava:** Parametrizace `future_delta`: 1 h a 1 den. Dávka 4,0 U s časem posunutým o tuto hodnotu.

**Požadovaný assert contract:** Stav 201, `accepted_count == 0`, `rejected_items` jako `(index, code)` je `[(0, "future_timestamp")]` a `GET` vrací `items == []`.

**Meze:** Docstring zdůvodňuje odmítnutí tím, že by dávka vypadla z IOB (GB-002); test vliv na IOB neověřuje. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-14a1bc8a710d85a7"></a>
#### 7. Zápis bez přihlášení se odmítne

**ID:** `SYMBOL-14a1bc8a710d85a7` · **Funkce:** `129–134` · **Dekorátory:** ř. 128 · **Původní název:** `test_insulin_requires_auth`

**Příprava:** `POST` bez hlaviček přihlášení.

**Požadovaný assert contract:** Stav 401 nebo 403.

**Meze:** Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-d71c485e3f34fd05"></a>
#### 8. Výpis dávek má položky a čas serveru

**ID:** `SYMBOL-d71c485e3f34fd05` · **Funkce:** `140–153` · **Dekorátory:** ř. 139 · **Původní název:** `test_list_insulin_doses`

**Příprava:** Zápis dávky 2,0 U (odpověď se nekontroluje) a `GET`.

**Požadovaný assert contract:** Stav 200 a odpověď má klíče `items` a `server_time`.

**Meze:** Obsah položek nekontroluje. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-b3c2755e1460c29a"></a>
#### 9. Výpis od data v budoucnosti je prázdný

**ID:** `SYMBOL-b3c2755e1460c29a` · **Funkce:** `157–164` · **Dekorátory:** ř. 156 · **Původní název:** `test_list_insulin_doses_since`

**Příprava:** `GET` s parametrem `since=2099-01-01T00:00:00Z`.

**Požadovaný assert contract:** Stav 200 a `items` má délku 0.

**Meze:** Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-insulin"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_insulin.py` · **Umístění:** `1–164` · **Role:** registrační kořen

Pytest modul jako kořen sběru s docstringem „Tests for insulin doses endpoints — M11“. Importuje `uuid`, časové typy, `pytest` a `httpx.AsyncClient` jen pro typy. Nemá konstanty modulu ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-12866cb7a557b103"></a>
#### `_dose`

**ID:** `SYMBOL-12866cb7a557b103` · **Umístění:** `10–20` · **Role:** pomocná definice

Vrátí slovník jedné dávky pro API: množství v U (výchozí 4,0), typ `rapid`, název `NovoRapid`, čas teď v UTC, zdroj `mock`, náhodný klíč idempotence a volitelné `pen_serial` a `note`; klíčová slova přepíší výchozí hodnoty. Bez vazby na CALC: vstup API. Použití: 7 z 9 případů modulu ([`test_create_insulin_doses_batch`](#symbol-85ff3672d8b685a5), [`test_insulin_idempotency`](#symbol-45862a396e010c57), [`test_insulin_validation_out_of_range`](#symbol-25429a056cd1b06d), [`test_insulin_accepts_one_minute_clock_skew`](#symbol-d18c9f262d0b2a1e), [`test_insulin_rejects_unsafe_future_timestamp`](#symbol-44420a34480dba0d), [`test_insulin_requires_auth`](#symbol-14a1bc8a710d85a7), [`test_list_insulin_doses`](#symbol-d71c485e3f34fd05)).

## Modul 4: `test_isf_ciste_korekce_2026_09_2x.py`

**Zdroj:** `backend/tests/test_isf_ciste_korekce_2026_09_2x.py`

Serverový modul V2c-A hlídá odhad ISF jen z čistých korekcí (K5-1, K3-3, K2-5, C08, C09, C10, NEW07): okno 3 h, jmenovatel = zapůsobený inzulin z křivky IOB, vyřazení korekcí s jídlem, pizza efektem nebo záchrannými sacharidy, pokrytí CGM, započtení každé korekce jednou, bloky dne v místním čase, medián a použitelnost. Odhad počítá [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65) a čte [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87). Čas se zmrazí náhradou `isf_service.datetime` (helper `_zmraz`). ISF je v mmol/l/U, glykemie v mmol/l, inzulin v U. Konstanta `PRAHA = ZoneInfo("Europe/Prague")` (ř. 49) nemá vlastní identitu. Očekávané ISF případy počítají z funkce [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f), ne z literálu. Příprava závisí na fixture `db`, `test_user`, `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Fixture `monkeypatch` je vestavěná v pytestu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-b4871690c56de04f"></a>
#### 1. Večeře 18:00, korekce 22:30: započte se a dělí zapůsobeným inzulinem

**ID:** `SYMBOL-b4871690c56de04f` · **Funkce:** `161–189` · **Dekorátory:** ř. 160 · **Původní název:** `test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`

**Příprava:** Místní čas Praha 10. 3. 2026: večeře v 18:00 s dávkou 5,0 U, korekce 2,0 U ve 22:30; zmrazení o 5 dní později. CGM od 22:00 do 2:30 podle `_pokles_3h(11.0, 7.0)` (11,0 → 7,0 mmol/l). Potom [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65).

**Požadovaný assert contract:** Zapůsobený inzulin = IOB obou dávek v 22:30 minus IOB za 3 h ([`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f)) a je menší než 2,0 U. Snímek bloku `vecer` existuje, má `sample_count == 1` a `isf_value` se rovná `_ocekavany_pokles(...)` děleno zapůsobeným inzulinem s tolerancí 0,02 mmol/l/U.

**Meze:** Očekávané ISF test počítá z funkce IOB, ne z literálu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-93cfc7a325c5828b"></a>
#### 2. Krátké okno: dělí se jen zapůsobivší částí dávky

**ID:** `SYMBOL-93cfc7a325c5828b` · **Funkce:** `195–213` · **Dekorátory:** ř. 194 · **Původní název:** `test_kratke_okno_deli_jen_zapusobivsi_casti_davky`

**Příprava:** Korekce 2,0 U 11. 3. 2026 v 15:30 místního času, zmrazení +3 dny, CGM podle `_pokles_3h(12.0, 8.0)`.

**Požadovaný assert contract:** Snímek bloku `odpoledne` existuje a `isf_value` se rovná poklesu ÷ (2,0 U − IOB za 3 h) s tolerancí 0,02 mmol/l/U; zároveň je větší než pokles ÷ 2,0 U.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-080288539292a64f"></a>
#### 3. Oběd 12:00, korekce 14:00, večeře 17:00: nezapočte se

**ID:** `SYMBOL-080288539292a64f` · **Funkce:** `219–230` · **Dekorátory:** ř. 218 · **Původní název:** `test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`

**Příprava:** 12. 3. 2026 místního času: jídla ve 12:00 a 17:00, korekce 2,0 U ve 14:00, CGM 12 → 8 mmol/l, zmrazení +3 dny.

**Požadovaný assert contract:** `_snimky` vrací `[]`.

**Meze:** Komentář nad případem ho označuje jako kontrolu přesné situace majitele. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-1195c7c868061202"></a>
#### 4. Jídlo 2,5 h před a 2,5 h po korekci: nezapočte se

**ID:** `SYMBOL-1195c7c868061202` · **Funkce:** `236–249` · **Dekorátory:** ř. 235 · **Původní název:** `test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`

**Příprava:** 13. 3. 2026: jídla v 11:30 a 16:30, korekce 2,0 U ve 14:00, CGM 12 → 8 mmol/l.

**Požadovaný assert contract:** `_snimky` vrací `[]`.

**Meze:** Který z obou důvodů vyřazení rozhodl, test neodlišuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-ffa1c2f23658d832"></a>
#### 5. Záchranné sacharidy v okně: nezapočte se

**ID:** `SYMBOL-ffa1c2f23658d832` · **Funkce:** `255–267` · **Dekorátory:** ř. 254 · **Původní název:** `test_zachranne_sacharidy_v_okne_nezapocte_se`

**Příprava:** Korekce 2,0 U 14. 3. 2026 ve 22:00 a `RescueEvent` s 15 g deklarovaných sacharidů o 100 min později; CGM 12 → 8 mmol/l.

**Požadovaný assert contract:** `_snimky` vrací `[]`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-096227121a88c5ce"></a>
#### 6. Jídlo s pizza efektem 4 h před se nezapočte, běžné ano

**ID:** `SYMBOL-096227121a88c5ce` · **Funkce:** `273–297` · **Dekorátory:** ř. 272 · **Původní název:** `test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`

**Příprava:** Jídlo `test_meal` dostane ručně deklarovaný druhý vzestup (90 min). Situace A 15. 3. 2026 ve 22:00: toto jídlo 4 h před korekcí 2,0 U. Situace B 17. 3. 2026 ve 22:00: běžné jídlo 4 h před korekcí 2,0 U. CGM 12 → 8 mmol/l u obou; zmrazení +3 dny po B.

**Požadovaný assert contract:** Bloku `vecer` je aspoň jeden snímek a první má `sample_count == 1`.

**Meze:** Test nekontroluje, která korekce se započetla; výklad „pizza vyřadit, běžné jídlo započítat“ je ze zprávy aserce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-c000197ec0645753"></a>
#### 7. 45 min minutových dat nestačí

**ID:** `SYMBOL-c000197ec0645753` · **Funkce:** `303–316` · **Dekorátory:** ř. 302 · **Původní název:** `test_c09_45_minut_dat_nestaci`

**Příprava:** Korekce 2,0 U 16. 3. 2026 ve 22:00. CGM ze zdroje `libre3` po 1 min od 15 min před do 45 min po korekci; hodnoty dává vnořený callback (11,0 mmol/l, potom pokles 0,05 mmol/l za min).

**Požadovaný assert contract:** `_snimky` vrací `[]`.

**Meze:** Zpráva aserce uvádí 46 bodů = 45 min ze 180 (25 %); test podíl sám nepočítá. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-5ea4871fed8844d6"></a>
#### 8. Jedna korekce přes 5 přepočtů se počítá jednou

**ID:** `SYMBOL-5ea4871fed8844d6` · **Funkce:** `322–334` · **Dekorátory:** ř. 321 · **Původní název:** `test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`

**Příprava:** Korekce 2,0 U 18. 3. 2026 ve 22:30, CGM 11 → 7 mmol/l. Pětkrát zmrazení na 1 až 5 dní + 3 h po korekci a přepočet.

**Požadovaný assert contract:** `_korekci_pro_navrh(db, uid) == 1` a `_korekci_pro_navrh(db, uid, "vecer") == 1`.

**Meze:** Na HEAD existuje `odhad_isf`, helper tedy čte počet z odhadu; větev s počtem řádků `isf_estimates` je jen pro starší kód. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-MEDIAN](../../medicina/isf.md).

<a id="symbol-6a3f290f9ba1ff08"></a>
#### 9. Letní čas: 7:30 místního času je ráno

**ID:** `SYMBOL-6a3f290f9ba1ff08` · **Funkce:** `340–350` · **Dekorátory:** ř. 339 · **Původní název:** `test_new07_letni_cas_730_je_rano`

**Příprava:** Korekce 2,0 U 15. 7. 2026 v 5:30 UTC (7:30 SELČ), zmrazení +5 dní, CGM 12 → 8 mmol/l.

**Požadovaný assert contract:** Množina bloků snímků je `{"rano"}`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-10d086ffc14a3f03"></a>
#### 10. Zimní čas: 7:30 místního času je ráno

**ID:** `SYMBOL-10d086ffc14a3f03` · **Funkce:** `354–364` · **Dekorátory:** ř. 353 · **Původní název:** `test_new07_zimni_cas_730_je_rano`

**Příprava:** Korekce 2,0 U 15. 1. 2026 v 6:30 UTC (7:30 SEČ), jinak jako letní případ.

**Požadovaný assert contract:** Množina bloků snímků je `{"rano"}`.

**Meze:** Docstring ho označuje jako kontrolu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-cd0ee59bf53ddd79"></a>
#### 11. Kontrakt odhadu ISF: medián, počty a použitelnost

**ID:** `SYMBOL-cd0ee59bf53ddd79` · **Funkce:** `370–397` · **Dekorátory:** ř. 369 · **Původní název:** `test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`

**Příprava:** Šest večerních korekcí 2,0 U (21:00 místního času, 1.–6. 4. 2026) a čtyři ranní (9:00, 10.–13. 4.); CGM z 11 mmol/l na konce 7,0; 7,5; 8,0; 6,5; 7,0; 8,5 a čtyřikrát 8,0 mmol/l. Zmrazení 20. 4. 12:00 a přepočet.

**Požadovaný assert contract:** [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87) vrací [`IsfOdhad`](../backend/isf.md#symbol-50c94d1ef487014b): blok `vecer` 6 korekcí a použitelný, `rano` 4 a nepoužitelný, `noc` 0 s `isf is None`, den 10 a použitelný; ISF bloku `vecer` = průměr 3. a 4. seřazené hodnoty večerních korekcí (tolerance 0,01 mmol/l/U). [`blok_dne`](../backend/isf.md#symbol-3ec284ae3f32b276) pro 1. 7. 2026 20:30 UTC v Praze vrací `vecer`. Odhad `k_okamziku` 9. 4. 2026 12:00 má den 6 korekcí.

**Meze:** Prahy 5 a 10 korekcí jsou z komentáře; test je dokládá jen těmito počty. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-MEDIAN](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-d1df7b7eb24984c8"></a>
#### 12. Zapůsobený inzulin je rozdíl křivky IOB

**ID:** `SYMBOL-d1df7b7eb24984c8` · **Funkce:** `402–424` · **Původní název:** `test_zapusobeny_inzulin_je_rozdil_krivky_iob`

**Příprava:** Bez DB. 1. 3. 2026 21:00 UTC: korekce 2,0 U; večeře 5,0 U o 2 h dřív; dávka 1,0 U o 1 h později; prostřik 2,0 U o 10 min později. Okno 3 h. Volání [`insulin_acted_in_window`](../backend/iob-timeline.md#symbol-a2cc94d81dfda845).

**Požadovaný assert contract:** Jen korekce: výsledek = 2,0 U − IOB korekce na konci okna (tolerance 0,001 U) a leží mezi 1,0 a 2,0 U. Všechny dávky: výsledek = IOB(korekce, večeře) na začátku + 1,0 U − IOB(korekce, večeře, dávka v okně) na konci (tolerance 0,001 U) a je větší než u samotné korekce.

**Meze:** Prostřik ve výrazu očekávané hodnoty chybí; jeho vyloučení dokládá jen tato shoda. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-ISF-KOREKCE](../../medicina/isf.md).

<a id="symbol-ca3e8f9c99d3fbf3"></a>
#### 13. Prostřik nevstupuje do jmenovatele ani jako korekce

**ID:** `SYMBOL-ca3e8f9c99d3fbf3` · **Funkce:** `430–445` · **Dekorátory:** ř. 429 · **Původní název:** `test_prostrik_nevstupuje_do_jmenovatele`

**Příprava:** Korekce 2,0 U 20. 3. 2026 ve 22:00 a prostřik 2,0 U o 20 min později; CGM 12 → 8 mmol/l; přepočet.

**Požadovaný assert contract:** `odhad.den.pocet_korekci == 1` a `odhad.korekce[0].zapusobilo_u` = 2,0 U − IOB korekce za 3 h s tolerancí 0,001 U.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-e248a01378fe9fdc"></a>
#### 14. Smazaná korekce z odhadu zmizí

**ID:** `SYMBOL-e248a01378fe9fdc` · **Funkce:** `451–468` · **Dekorátory:** ř. 450 · **Původní název:** `test_smazana_korekce_z_odhadu_zmizi`

**Příprava:** Korekce 2,0 U 21. 3. 2026 ve 22:00, CGM 12 → 8 mmol/l, přepočet; potom `is_deleted = True` a nový přepočet.

**Požadovaný assert contract:** Před smazáním má den 1 korekci; po smazání 0 ještě před přepočtem; po přepočtu je počet řádků `ISFKorekce` uživatele 0 a `_snimky` vrací `[]`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-ISF-MEDIAN](../../medicina/isf.md).

<a id="symbol-95a2d87c9e95aedd"></a>
#### 15. Migrace 0090 navazuje na 0089

**ID:** `SYMBOL-95a2d87c9e95aedd` · **Funkce:** `484–486` · **Původní název:** `test_migrace_0090_navazuje_na_0089`

**Příprava:** `_migrace_0090()` načte a vykoná modul migrace.

**Požadovaný assert contract:** `(revision, down_revision) == ("0090", "0089")`.

**Meze:** Synchronní případ bez DB. Bez vazby na CALC: jde o schéma.

<a id="symbol-70d82b47c4c4cb23"></a>
#### 16. Migrace 0090: downgrade a upgrade dvakrát, výsledek odpovídá modelu

**ID:** `SYMBOL-70d82b47c4c4cb23` · **Funkce:** `490–522` · **Dekorátory:** ř. 489 · **Původní název:** `test_migrace_0090_upgrade_downgrade_idempotentni`

**Příprava:** Spojení z fixture `db`; seznam tabulek před během (vnořený callback). Lokální helpery `_beh` a `_stav`.

**Požadovaný assert contract:** Po dvou `downgrade` tabulka `isf_korekce` neexistuje (`None`). Po dvou `upgrade` se sloupce rovnají modelu `ISFKorekce`, existuje `uq_isf_korekce_dose` a `ix_isf_korekce_user_ts` a množina tabulek je stejná jako před během.

**Meze:** Docstring tvrdí, že se DDL na konci transakce testu vrátí; test to neověřuje. Fixture `test_user` se v těle nepoužívá. Bez vazby na CALC. Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-isf-ciste-korekce-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_isf_ciste_korekce_2026_09_2x.py` · **Umístění:** `1–522` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí K5-1, K2-5, K3-3, K3-2/NEW07 a PRUBEH bod 3, popisuje měření „dnes × po opravě“ a zmrazení času; tvrzení, že testy mimo označené kontroly na kódu před V2c-A spadnou, je historické. Konstanta `PRAHA` (ř. 49). Nemá `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-a8dfa51eb1e22f9d"></a>
#### `_zmraz`

**ID:** `SYMBOL-a8dfa51eb1e22f9d` · **Umístění:** `54–62` · **Role:** pomocná definice

Nahradí `isf_service.datetime` třídou `_Pevny`, takže „teď“ v `isf_service` je `okamzik`. Použití: 13 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-5d057f4572f42a2a"></a>
#### `_zmraz._Pevny`

**ID:** `SYMBOL-5d057f4572f42a2a` · **Umístění:** `57–60` · **Role:** pomocná definice · **Vlastník:** [`_zmraz`](#symbol-a8dfa51eb1e22f9d)

Lokální podtřída `datetime`, která mění jen `now`. Použití: uvnitř vlastníka na ř. 62.

<a id="symbol-28bb827588d8d1e4"></a>
#### `_zmraz._Pevny.now`

**ID:** `SYMBOL-28bb827588d8d1e4` · **Umístění:** `59–60` · **Dekorátory:** ř. 58 · **Role:** pomocná definice · **Vlastník:** [`_zmraz._Pevny`](#symbol-5d057f4572f42a2a)

Metoda třídy (dekorátor `@classmethod` na ř. 58): bez časového pásma vrátí `okamzik`, jinak `okamzik.astimezone(tz)`. Test ji sám nevolá; podle docstringu modulu ji volá `isf_service` přes `datetime.now`.

<a id="symbol-0f5e07571c9c101f"></a>
#### `_mistni`

**ID:** `SYMBOL-0f5e07571c9c101f` · **Umístění:** `65–66` · **Role:** pomocná definice

Převede místní čas Praha (rok, měsíc, den, hodina, minuta) na UTC. Použití: 11 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-bd4d7101a043336e"></a>
#### `_profil`

**ID:** `SYMBOL-bd4d7101a043336e` · **Umístění:** `69–71` · **Role:** pomocná definice

Přidá `UserProfile` jen s časovým pásmem (výchozí `Europe/Prague`) a provede `flush`. Použití: 13 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-370b564bbd19ecf1"></a>
#### `_davka`

**ID:** `SYMBOL-370b564bbd19ecf1` · **Umístění:** `74–82` · **Role:** pomocná definice

Přidá rychlou dávku NovoRapid `jednotek` U v čase `kdy` (zdroj `novopen6`, náhodný klíč, další pole jako `is_prime`) a vrátí ji po `flush`. Použití: 13 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-097360d29bbb2efc"></a>
#### `_jidlo`

**ID:** `SYMBOL-097360d29bbb2efc` · **Umístění:** `85–93` · **Role:** pomocná definice

Přidá `MealEvent` „Jídlo“ v čase `kdy` (1,0 porce, zdroj `mobile`, volitelné `meal_id`) a vrátí ho po `flush`. Použití: 4 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce)).

<a id="symbol-c232b3842fbce670"></a>
#### `_cgm`

**ID:** `SYMBOL-c232b3842fbce670` · **Umístění:** `96–105` · **Role:** pomocná definice

Přidá řadu CGM od `od` do `do` včetně po `krok_min` min (výchozí 5, zdroj `dexcom_g7`); hodnota je `hodnota(minuty od od)` zaokrouhlená na 3 místa v mmol/l. Potom `flush`. Použití: 13 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-9cd4edfad1a1c36c"></a>
#### `_pokles_3h`

**ID:** `SYMBOL-9cd4edfad1a1c36c` · **Umístění:** `108–118` · **Role:** pomocná definice

Vrátí funkci průběhu glykemie `f` (výchozí 11,0 → 7,0 mmol/l). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md). Použití: 12 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_kontrakt_odhad_isf_median_pocty_a_pouzitelnost`](#symbol-cd0ee59bf53ddd79), [`test_prostrik_nevstupuje_do_jmenovatele`](#symbol-ca3e8f9c99d3fbf3), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-099e250cb3627676"></a>
#### `_pokles_3h.f`

**ID:** `SYMBOL-099e250cb3627676` · **Umístění:** `111–117` · **Role:** pomocná definice · **Vlastník:** [`_pokles_3h`](#symbol-9cd4edfad1a1c36c)

Pro minutu `m` od začátku řady: prvních 30 min `start`, potom lineárně na `konec` za 180 min, potom `konec` (mmol/l). Vrací ji `_pokles_3h` na ř. 118; volající ji předávají do `_cgm` a `_ocekavany_pokles`.

<a id="symbol-d949a533594cab97"></a>
#### `_ocekavany_pokles`

**ID:** `SYMBOL-d949a533594cab97` · **Umístění:** `121–133` · **Role:** pomocná definice

Očekávaný pokles po 3 h podle K5-1: průměr hodnot `f` v 5min mřížce od `od` v okně ±15 min kolem korekce minus průměr v posledních 15 min tříhodinového okna (mmol/l). Vazba: [CALC-ISF-KOREKCE](../../medicina/isf.md). Použití: 2 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b)).

<a id="symbol-6f7e897a27ceaeea"></a>
#### `_ocekavany_pokles.body`

**ID:** `SYMBOL-6f7e897a27ceaeea` · **Umístění:** `124–130` · **Role:** pomocná definice · **Vlastník:** [`_ocekavany_pokles`](#symbol-d949a533594cab97)

Projde 5min mřížku od `od` do `b` + 30 min a vrátí hodnoty `f` pro časy v intervalu `a` až `b` včetně. Použití: uvnitř vlastníka na ř. 131, 132.

<a id="symbol-9c943e9ca6c782ac"></a>
#### `_snimky`

**ID:** `SYMBOL-9c943e9ca6c782ac` · **Umístění:** `136–140` · **Role:** pomocná definice

Vrátí snímky `ISFEstimate` uživatele seřazené od nejnovějšího data. Použití: 10 z 16 případů modulu ([`test_c08_vecere_1800_korekce_2230_zapocte_se_a_deli_zapusobenym_inzulinem`](#symbol-b4871690c56de04f), [`test_kratke_okno_deli_jen_zapusobivsi_casti_davky`](#symbol-93cfc7a325c5828b), [`test_k33_obed_1200_korekce_1400_vecere_1700_nezapocte_se`](#symbol-080288539292a64f), [`test_jidlo_2_5h_pred_a_2_5h_po_nezapocte_se`](#symbol-1195c7c868061202), [`test_zachranne_sacharidy_v_okne_nezapocte_se`](#symbol-ffa1c2f23658d832), [`test_pizza_efekt_4h_pred_nezapocte_se_bezne_jidlo_ano`](#symbol-096227121a88c5ce), [`test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753), [`test_new07_letni_cas_730_je_rano`](#symbol-6a3f290f9ba1ff08), [`test_new07_zimni_cas_730_je_rano`](#symbol-10d086ffc14a3f03), [`test_smazana_korekce_z_odhadu_zmizi`](#symbol-e248a01378fe9fdc)).

<a id="symbol-e5d77803f60a685a"></a>
#### `_korekci_pro_navrh`

**ID:** `SYMBOL-e5d77803f60a685a` · **Umístění:** `143–155` · **Role:** pomocná definice

Vrátí počet korekcí pro návrh: bez `isf_service.odhad_isf` jako počet řádků `ISFEstimate` (volitelně jen blok), jinak `pocet_korekci` bloku nebo dne z [`odhad_isf`](../backend/isf.md#symbol-8451f94727b6eb87). Docstring uvádí obě větve (po a před V2c-A); starší větev odpovídá [`_get_correction_params`](../backend/isf.md#symbol-fcc80e9e2d09751f). Vazba: [CALC-ISF-MEDIAN](../../medicina/isf.md). Použití: 1 z 16 případů modulu ([`test_c10_jedna_korekce_pres_5_prepoctu_se_pocita_jednou`](#symbol-5ea4871fed8844d6)).

<a id="symbol-fdea7cec492a3c7f"></a>
#### `_migrace_0090`

**ID:** `SYMBOL-fdea7cec492a3c7f` · **Umístění:** `473–481` · **Role:** pomocná definice

Načte soubor `migrations/versions/0090_isf_korekce.py` přes `importlib`, vykoná ho a vrátí modul. Bez vazby na CALC. Použití: 2 z 16 případů modulu ([`test_migrace_0090_navazuje_na_0089`](#symbol-95a2d87c9e95aedd), [`test_migrace_0090_upgrade_downgrade_idempotentni`](#symbol-70d82b47c4c4cb23)).

<a id="symbol-2cade6313e9ab784"></a>
#### `test_migrace_0090_upgrade_downgrade_idempotentni._beh`

**ID:** `SYMBOL-2cade6313e9ab784` · **Umístění:** `500–504` · **Role:** pomocná definice · **Vlastník:** [`test_migrace_0090_upgrade_downgrade_idempotentni`](#symbol-70d82b47c4c4cb23)

V `MigrationContext` a `Operations.context` postupně zavolá funkce migrace podle seznamu `kroky`. Použití: uvnitř vlastníka na ř. 515, 517.

<a id="symbol-8e36daa9adea218e"></a>
#### `test_migrace_0090_upgrade_downgrade_idempotentni._stav`

**ID:** `SYMBOL-8e36daa9adea218e` · **Umístění:** `506–512` · **Role:** pomocná definice · **Vlastník:** [`test_migrace_0090_upgrade_downgrade_idempotentni`](#symbol-70d82b47c4c4cb23)

Bez tabulky `isf_korekce` vrátí `None`, jinak trojici množin: názvy sloupců, unikátních omezení a indexů. Použití: uvnitř vlastníka na ř. 516, 518.

## Modul 5: `test_kalkulacka_korekce_2026_10_02.py`

**Zdroj:** `backend/tests/test_kalkulacka_korekce_2026_10_02.py`

Serverový modul B10 pokrývá kalkulačku korekce bez jídla (`POST /bolus-calculator/korekce`): služba [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece), sdílená čistá funkce [`korekcni_cast`](../backend/bolus-pomocne.md#symbol-dd342dc87a6d42e7), router [`korekce`](../backend/bolus-router.md#symbol-5fd175886c324df7) s požadavkem [`KorekceRequest`](../backend/bolus-router.md#symbol-277280973d241c51), převod na pero [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1), sloupec `druh`, migrace 0100 a texty. Serverový IOB nahrazuje náhrada [`_server_iob`](davka-bolus-golden.md#symbol-9c5e8018af0aee60) místo [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8). Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) a [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) a autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (podle komentáře importu drží vypočtený ISF mimo atrapu DB). Jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); zdroj golden modulu se v tomto balíku znovu nečetl. Modul importuje navíc [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a), [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6), [`_proto`](davka-bolus-golden.md#symbol-161448da39195723) a [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e). Konstanty `_TR = translator("cs")` (ř. 49) a `_SCENARE` s osmi scénáři (ř. 129–139) nemají vlastní identitu. Glykemie a korekční cíl jsou v mmol/l, ISF v mmol/l/U, IOB a dávky v U. Proti zmrazenému snímku z 23. 10. 2026 přibyl řádek komentáře N10 (ř. 472); rozsahy jsou čerstvé ze zdroje. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-0ff0bbdeb1b71963"></a>
#### 1. Modelová situace runbooku: 0,7 U

**ID:** `SYMBOL-0ff0bbdeb1b71963` · **Funkce:** `88–122` · **Původní název:** `test_modelova_situace_runbooku_07u_2026_10_02`

**Příprava:** Serverový IOB 1,5 U, `_korekce_db(tdd_den=40.0)` (korekční cíl 5,8 mmol/l, ISF 1,0 mmol/l/U, TDD 40 U/den) a `_korekce` s CGM 8,0 mmol/l a IOB 1,5 U.

**Požadovaný assert contract:** `druh == "korekce"`, `stav == "davka"`, `suggested_dose == 0.7` U; v rozpadu `correction == 2.2` U, `iob_adjustment == -1.5` U, `trend_adjustment == 0.0`, `vypocet == 0.7` U, `target_cgm == 5.8`, `isf == 1.0`, `iob_total == 1.5` a `iob_source == "server"`. `eat_carbs_instead` a `no_more_insulin_needed` jsou `False`, `dose_limited["changed"] is False`, `iob_strop is None` a varování obsahují text `bolus.disclaimer.v1`. Uložený záznam má `druh == "korekce"`, `meal_id is None`, dávku 0,7 U, korekci 2,2 U, odečet −1,5 U, IOB 1,5 U, ISF 1,0 a cíl 5,8; `suggestion_id == 999` a `db.remaining == 0`. [`na_pero_pro_navrh`](../backend/na-pero-kontrakty.md#symbol-c701df37057a7fb1) s krokem 1 U vrací stav `mene_nez_krok`, `davka_u is None`, text s `Méně než 1 U` a `z_historie` i `z_gramu` `None`.

**Meze:** `suggestion_id == 999` je hodnota atrapy `FakeDb.refresh` podle [golden sady bolusové kalkulačky](davka-bolus-golden.md). Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-POTVRZENI](../../medicina/davka.md), [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-0a15a63c3d3570f0"></a>
#### 2. Korekční část návrhu k jídlu se shoduje s kalkulačkou korekce

**ID:** `SYMBOL-0a15a63c3d3570f0` · **Funkce:** `143–191` · **Dekorátory:** ř. 142 · **Původní název:** `test_shoda_korekcni_casti_suggest_a_kalkulacky_2026_10_02`

**Příprava:** Parametrizace osmi scénářů `_SCENARE` (CGM v mmol/l, IOB v U, trend a rychlost; např. 8,0 / 1,5 / stable / 0,0 a 12,0 / 0,0 / falling / −0,06). [`detect_delayed_absorption`](../backend/protokoly-jidel.md#symbol-301a9c7a758a182d) nahrazuje [`_no_pizza`](davka-bolus-golden.md#symbol-a325859e3de5dfb6) a serverový IOB `_server_iob(iob)`. [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) nad atrapou se sedmi výsledky (5 protokolů po 6,0 U, profil, prázdné TDD) a kalkulačka nad `_korekce_db()`.

**Požadovaný assert contract:** V obou rozpadech jsou shodné `correction`, `iob_adjustment`, `trend_adjustment`, `target_cgm` a `isf`; kódy G9 jsou stejné a ve stejném pořadí jako z přímého volání [`korekcni_cast`](../backend/bolus-pomocne.md#symbol-dd342dc87a6d42e7); jeho varování jsou v obou odpovědích ve stejném pořadí. `midi_suggestion["dose"]` se rovná `round(meal_dose + vypocet, 1)` (U). Obě atrapy mají `remaining == 0`.

**Meze:** Neověřuje konkrétní čísla scénářů, jen shodu obou cest. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-658fe9df2f8d08ff"></a>
#### 3. Sdílená korekční funkce je čistá

**ID:** `SYMBOL-658fe9df2f8d08ff` · **Funkce:** `194–222` · **Původní název:** `test_korekcni_cast_je_cista_funkce_2026_10_02`

**Příprava:** Přímá volání [`korekcni_cast`](../backend/bolus-pomocne.md#symbol-dd342dc87a6d42e7) bez DB s cílem 5,8 mmol/l a ISF 1,0 mmol/l/U.

**Požadovaný assert contract:** CGM 8,0 a IOB 1,5 U: výsledek je přesně `{"correction": 2.2, "correction_bez_g9": 2.2, "iob_adj": -1.5, "trend_adj": 0.0, "predicted_cgm_30": None}` a žádné kódy ani varování. CGM 12,0 a pokles −0,06: `correction_bez_g9 == 6.2`, `correction == 4.4`, `trend_adj == -0.5` a kódy `["G9_falling_correction_scaled", "G9_falling_trend"]`. CGM 9,0 se starou CGM nebo nejistým IOB: `correction == 0.0`.

**Meze:** Komentář odvozuje 12,0 − 0,06 · 30 = 10,2 mmol/l; test asertuje jen výsledky. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-cc6d278a3ce705c9"></a>
#### 4. IOB pokryje korekci: 0 U bez výzvy k jídlu

**ID:** `SYMBOL-cc6d278a3ce705c9` · **Funkce:** `229–244` · **Původní název:** `test_iob_pokryje_korekci_0u_bez_vyzvy_k_jidlu_2026_10_02`

**Příprava:** Serverový IOB 2,0 U, TDD 40 U/den, CGM 7,0 mmol/l.

**Požadovaný assert contract:** `stav == "nula"`, `suggested_dose == 0.0`, `no_more_insulin_needed is True`, `eat_carbs_instead is False`, bez klíče `recommended_carbs_g`, `reason` a `vysvetleni` jsou texty `bolus.zero_dose_reason` a `korekce.nula.iob_pokryva` (IOB 2,0), `vypocet == -0.8` U, kód `M279_eat_carbs` chybí, uložená dávka 0,0 U a `remaining == 0`.

**Meze:** Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-3d196d371edda0c8"></a>
#### 5. CGM pod cílem: 0 U i při růstu

**ID:** `SYMBOL-3d196d371edda0c8` · **Funkce:** `247–258` · **Původní název:** `test_cgm_pod_cilem_0u_i_kdyz_roste_2026_10_02`

**Příprava:** Serverový IOB 0 U, CGM 5,7 mmol/l, trend `rising` 0,08.

**Požadovaný assert contract:** `vypocet == 0.4` U (komentář: −0,1 + 0,5), `stav == "nula"`, `suggested_dose == 0.0`, `vysvetleni` je text `korekce.nula.pod_cilem` (5,7 a 5,8), `eat_carbs_instead is False` a na pero stav `nula`.

**Meze:** Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-f59a5879f89cdf3e"></a>
#### 6. Hypo blok G3: 0 U a ošetřit hypo

**ID:** `SYMBOL-f59a5879f89cdf3e` · **Funkce:** `261–271` · **Původní název:** `test_hypo_blok_0u_a_osetrit_hypo_2026_10_02`

**Příprava:** Prázdná atrapa `FakeDb([])`, CGM 3,6 mmol/l, IOB 0 U; serverový IOB se nenahrazuje.

**Požadovaný assert contract:** `stav == "hypo"`, `suggested_dose == 0`, `eat_carbs_instead is True`, `recommended_carbs_g == 15` g, kódy přesně `["G3_hypo_block"]`, uložený záznam má `druh == "korekce"` a `meal_id is None`, na pero vrací `None`.

**Meze:** Že hypo blok nic nečte, dokládá prázdná atrapa. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md).

<a id="symbol-8bb3e8e124c066fa"></a>
#### 7. Stará CGM: „nevím“ bez čísla

**ID:** `SYMBOL-8bb3e8e124c066fa` · **Funkce:** `278–287` · **Původní název:** `test_stara_cgm_nevim_bez_cisla_2026_10_02`

**Příprava:** Atrapa jen s výsledkem smíšeného inzulinu, CGM stará 25 min, `cgm_fresh=None`.

**Požadovaný assert contract:** `stav == "nevim_cgm"`, `suggested_dose is None`, `cgm_stale is True`, `message` je text `korekce.nevim_cgm`, `G_cgm_stale` v kódech, nic se neuloží a `remaining == 0`.

**Meze:** Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-d9d7deaa337fbb17"></a>
#### 8. Nejistý aktivní inzulin: „nevím“

**ID:** `SYMBOL-d9d7deaa337fbb17` · **Funkce:** `290–301` · **Původní název:** `test_nejisty_aktivni_inzulin_nevim_2026_10_02`

**Příprava:** Serverový IOB 0,5 U, CGM 10,0 mmol/l, nesynchronizovaný klientský IOB 2,0 U.

**Požadovaný assert contract:** `stav == "nevim_iob"`, `suggested_dose is None`, `iob_authority_uncertain is True`, `G_iob_unsynced` v kódech, `message` je text `korekce.nevim_iob`, nic se neuloží, `remaining == 0` a na pero vrací `None`.

**Meze:** Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-75f1e469e03cf0f8"></a>
#### 9. Směsný inzulin: bez návrhu

**ID:** `SYMBOL-75f1e469e03cf0f8` · **Funkce:** `304–310` · **Původní název:** `test_smesny_inzulin_bez_navrhu_2026_10_02`

**Příprava:** Atrapa vrací pro smíšený inzulin 1.

**Požadovaný assert contract:** `stav == "smesny_inzulin"`, `suggested_dose is None`, `G_mixed_insulin_unsupported` v kódech a nic se neuloží.

**Meze:** `remaining` nekontroluje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-348340963ea315d0"></a>
#### 10. Chybí ISF: „nevím“

**ID:** `SYMBOL-348340963ea315d0` · **Funkce:** `313–325` · **Původní název:** `test_chybi_isf_nevim_2026_10_02`

**Příprava:** Serverový IOB 0 U; atrapa: smíšený inzulin 0, profil bez ručního ISF s cílem 5,8 mmol/l, prázdné TDD. CGM 10,0 mmol/l.

**Požadovaný assert contract:** `stav == "nevim_isf"`, `suggested_dose is None`, `missing_inputs == ["isf"]`, nic se neuloží a `remaining == 0`.

**Meze:** Komentář uvádí, že prázdné TDD slouží pro náhradu 100/TDD. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-803da86388f7a544"></a>
#### 11. G2: strop aktivního inzulinu

**ID:** `SYMBOL-803da86388f7a544` · **Funkce:** `332–343` · **Původní název:** `test_g2_strop_aktivniho_inzulinu_2026_10_02`

**Příprava:** Serverový IOB 6,0 U, TDD 40 U/den, CGM 25,0 mmol/l.

**Požadovaný assert contract:** `stav == "davka"`, `suggested_dose == 10.0` U, `G2_kombiob_limit` v kódech, `iob_strop["davka_bez_stropu"] == 13.2` U, `na_strope is False`, první varování je text stropu a `dose_limited["limited"] is True`.

**Meze:** Docstring odvozuje strop 16 U ze 40 % TDD; test strop sám neasertuje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-b9fbffcc148ba02b"></a>
#### 12. G2 na stropu: 0 U

**ID:** `SYMBOL-b9fbffcc148ba02b` · **Funkce:** `346–356` · **Původní název:** `test_g2_na_strope_0u_2026_10_02`

**Příprava:** Serverový IOB 16,5 U, TDD 40 U/den, CGM 30,0 mmol/l.

**Požadovaný assert contract:** `stav == "na_strope"`, `suggested_dose == 0.0`, `no_more_insulin_needed` a `eat_carbs_instead` jsou `False`, `iob_strop["na_strope"] is True` a `G5_high_iob_warning` v kódech.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-9f3dc39a0d07c707"></a>
#### 13. Tvrdý strop 30 U

**ID:** `SYMBOL-9f3dc39a0d07c707` · **Funkce:** `359–366` · **Původní název:** `test_tvrdy_strop_30u_2026_10_02`

**Příprava:** Serverový IOB 0 U, ISF 0,5 mmol/l/U, bez TDD, CGM 25,0 mmol/l.

**Požadovaný assert contract:** `vypocet == 38.4` U, `suggested_dose == 30.0` U, `G_abs_cap` v kódech a varování obsahují text `bolus.tdd40_unknown`.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-b627c0ba6e4123d1"></a>
#### 14. Upozornění na 40 % TDD bez změny dávky

**ID:** `SYMBOL-b627c0ba6e4123d1` · **Funkce:** `369–377` · **Původní název:** `test_upozorneni_40_procent_tdd_2026_10_02`

**Příprava:** Serverový IOB 0 U, TDD 20 U/den, CGM 15,0 mmol/l.

**Požadovaný assert contract:** `suggested_dose == 9.2` U, `dose_limited["warned"] is True`, `G_tdd40_warning` v kódech a první varování je text `bolus.tdd40_warning` s dávkou 9,2 U a mezí 8,0 U.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-d1781fd006a53c62"></a>
#### 15. G4: nízká glykemie, dávka × 0,8

**ID:** `SYMBOL-d1781fd006a53c62` · **Funkce:** `380–388` · **Původní název:** `test_g4_nizka_glykemie_x08_2026_10_02`

**Příprava:** Serverový IOB 0 U, korekční cíl 4,0 mmol/l, ISF 0,2 mmol/l/U, CGM 4,4 mmol/l.

**Požadovaný assert contract:** `vypocet == 2.0` U, `suggested_dose == 1.6` U, `dose_limited["adjusted"] is True` a `G4_low_glucose_warning` v kódech.

**Meze:** Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-f2d12d176001890d"></a>
#### 16. G10: varování před stackingem

**ID:** `SYMBOL-f2d12d176001890d` · **Funkce:** `391–396` · **Původní název:** `test_g10_stacking_2026_10_02`

**Příprava:** Serverový IOB 0 U, atrapa vrací 2 nedávné dávky, CGM 9,0 mmol/l.

**Požadovaný assert contract:** `G10_stacking_alert` v kódech a varování obsahují text `bolus.stacking`.

**Meze:** Dávku nekontroluje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-7f5d645bb09f8e12"></a>
#### 17. Router: upozornění B9 a převod na pero

**ID:** `SYMBOL-7f5d645bb09f8e12` · **Funkce:** `403–427` · **Původní název:** `test_router_korekce_upozorneni_b9_a_na_pero_2026_10_02`

**Příprava:** Serverový IOB 1,5 U, poslední jídlo před 2 h. Atrapa se šesti výsledky: profil pro jazyk (`None`), smíšený inzulin 0, profil, TDD 40 U/den, G10 0, čas posledního jídla. [`KorekceRequest`](../backend/bolus-router.md#symbol-277280973d241c51) s CGM 8,0 mmol/l, IOB 1,5 U a krokem pera 1 U; [`korekce`](../backend/bolus-router.md#symbol-5fd175886c324df7) přes `asyncio.run`.

**Požadovaný assert contract:** `suggested_dose == 0.7` U, kódy `upozorneni_korekce` jsou `["N1", "N3"]`, `na_pero["navrh"]["stav"] == "mene_nez_krok"`, odpověď má `generated_at` a `expires_at` a `remaining == 0`.

**Meze:** Komentář vysvětluje `remaining == 0` tím, že se neukládá krok pera. Synchronní případ. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings), [CALC-NA-PERO](../../medicina/davka.md).

<a id="symbol-216d1091d20d8337"></a>
#### 18. Validace požadavku korekce

**ID:** `SYMBOL-216d1091d20d8337` · **Funkce:** `430–442` · **Původní název:** `test_korekce_request_validace_2026_10_02`

**Příprava:** [`KorekceRequest`](../backend/bolus-router.md#symbol-277280973d241c51) jen s CGM 8,0 mmol/l a čtyři chybné vstupy.

**Požadovaný assert contract:** Výchozí hodnoty: `current_iob == 0.0`, `current_trend == "stable"`, `pen_step_u is None`. `ValidationError` pro CGM `nan`, CGM 0,5 mmol/l, IOB −1 U a krok pera 0.

**Meze:** Horní meze nezkouší. Bez vazby na CALC: validace vstupu.

<a id="symbol-094419a6f64359f0"></a>
#### 19. Sloupec `druh` a migrace 0100

**ID:** `SYMBOL-094419a6f64359f0` · **Funkce:** `449–464` · **Původní název:** `test_sloupec_druh_a_migrace_0100_2026_10_02`

**Příprava:** Model `BolusSuggestion`, konstanty služby a soubor migrace `0100_druh_navrhu_korekce.py` (načte se a vykoná, pak se čte jako text).

**Požadovaný assert contract:** Sloupec `druh` je nullable a výchozí hodnota serveru obsahuje `jidlo`; `DRUH_JIDLO == "jidlo"` a `DRUH_KOREKCE == "korekce"`; `(revision, down_revision) == ("0100", "0099")`; `drop_column` je jen za `def downgrade`.

**Meze:** Bez vazby na CALC: jde o schéma.

<a id="symbol-c1a0c99e2fdcdea3"></a>
#### 20. Texty B10 česky a anglicky

**ID:** `SYMBOL-c1a0c99e2fdcdea3` · **Funkce:** `467–474` · **Původní název:** `test_texty_b10_cs_en_2026_10_02`

**Příprava:** Překladače `cs` a `en`.

**Požadovaný assert contract:** Klíče `korekce.nevim_cgm`, `korekce.nevim_iob` a `korekce.nevim_isf` začínají česky ikonou otazníku a slovem `Nevím`, anglicky ikonou otazníku a slovy `I don't know`. Český text `korekce.nula.pod_cilem` (5,7 a 5,8) obsahuje `5,7` s desetinnou čárkou, anglický `korekce.nula.iob_pokryva` (IOB 2,0) obsahuje `2.0 U`.

**Meze:** Komentář ř. 472 (N10, 31. 10. 2026) přibyl po zmrazeném snímku. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-kalkulacka-korekce-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_kalkulacka_korekce_2026_10_02.py` · **Umístění:** `1–474` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring cituje rozhodnutí A3, A4, B14 a B15 a modelovou situaci runbooku (cíl 5,8 mmol/l, ISF 1,0 mmol/l/U, IOB 1,5 U, CGM 8,0 mmol/l, výsledek 0,7 U); věta „golden testy prošly bit po bitu“ a „DNES SPADNE → PO OPRAVĚ PROJDE“ jsou projektová tvrzení, ne zde provedený běh. Příkaz `cd backend && python -m pytest …` v docstringu je pokyn. Importuje `asyncio`, `importlib.util`, `Path`, `SimpleNamespace`, `mps`, `bcs`, `na_pero` jako `np_` a `translator`. Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-3f48342e6f303b10"></a>
#### `setup_schema`

**ID:** `SYMBOL-3f48342e6f303b10` · **Umístění:** `53–55` · **Dekorátory:** ř. 52 · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 52), která jen předá řízení (`yield`). Podle docstringu nahrazuje stejnojmennou fixture, protože testy nepotřebují reálnou DB; přepisovaná fixture z `conftest.py` se nečetla. Obdobnou náhradu má [`setup_schema`](davka-bolus-golden.md#symbol-dc7b604a93a9ce55). Žádný případ ji nežádá jménem.

<a id="symbol-311c22fb9dfe98d7"></a>
#### `_profil`

**ID:** `SYMBOL-311c22fb9dfe98d7` · **Umístění:** `58–59` · **Role:** pomocná definice

Vrátí řádek profilu z [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) s ručním ISF `isf` (výchozí 1,0 mmol/l/U) a korekčním cílem `cil` (výchozí 5,8 mmol/l). Vazba: [CALC-ISF-VYBER](../../medicina/isf.md). Použití: 2 z 20 případů modulu ([`test_shoda_korekcni_casti_suggest_a_kalkulacky_2026_10_02`](#symbol-0a15a63c3d3570f0), [`test_router_korekce_upozorneni_b9_a_na_pero_2026_10_02`](#symbol-7f5d645bb09f8e12)); v definici [`_korekce_db`](#symbol-4199c4d8338da624).

<a id="symbol-4199c4d8338da624"></a>
#### `_korekce_db`

**ID:** `SYMBOL-4199c4d8338da624` · **Umístění:** `62–70` · **Role:** pomocná definice

[`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6) se čtyřmi výsledky v pořadí, které uvádí docstring pro `korekce_dose`: smíšený inzulin 0, profil z `_profil`, TDD (dávky [`_tdd_doses`](davka-bolus-golden.md#symbol-d655d7d52dd1086e) za 14 dní při zadaném `tdd_den` v U/den, jinak prázdné) a počet nedávných dávek pro G10 (`recent`). Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md). Použití: 10 z 20 případů modulu ([`test_modelova_situace_runbooku_07u_2026_10_02`](#symbol-0ff0bbdeb1b71963), [`test_shoda_korekcni_casti_suggest_a_kalkulacky_2026_10_02`](#symbol-0a15a63c3d3570f0), [`test_iob_pokryje_korekci_0u_bez_vyzvy_k_jidlu_2026_10_02`](#symbol-cc6d278a3ce705c9), [`test_cgm_pod_cilem_0u_i_kdyz_roste_2026_10_02`](#symbol-3d196d371edda0c8), [`test_g2_strop_aktivniho_inzulinu_2026_10_02`](#symbol-803da86388f7a544), [`test_g2_na_strope_0u_2026_10_02`](#symbol-b9fbffcc148ba02b), [`test_tvrdy_strop_30u_2026_10_02`](#symbol-9f3dc39a0d07c707), [`test_upozorneni_40_procent_tdd_2026_10_02`](#symbol-b627c0ba6e4123d1), [`test_g4_nizka_glykemie_x08_2026_10_02`](#symbol-d1781fd006a53c62), [`test_g10_stacking_2026_10_02`](#symbol-f2d12d176001890d)).

<a id="symbol-854e11fb11ef775c"></a>
#### `_korekce`

**ID:** `SYMBOL-854e11fb11ef775c` · **Umístění:** `73–81` · **Role:** pomocná definice

Zavolá [`korekce_dose`](../backend/bolus-potvrzeni-korekce.md#symbol-0c0e4afaed85eece) pro uživatele 1 s CGM (výchozí 8,0 mmol/l), IOB (1,5 U), trendem, rychlostí, časem CGM (výchozí čerstvý z [`_fresh_cgm_ts`](davka-bolus-golden.md#symbol-6f910c43cbc0bb2a)), `cgm_fresh` a nesynchronizovaným klientským IOB. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md). Použití: 15 z 20 případů modulu ([`test_modelova_situace_runbooku_07u_2026_10_02`](#symbol-0ff0bbdeb1b71963), [`test_shoda_korekcni_casti_suggest_a_kalkulacky_2026_10_02`](#symbol-0a15a63c3d3570f0), [`test_iob_pokryje_korekci_0u_bez_vyzvy_k_jidlu_2026_10_02`](#symbol-cc6d278a3ce705c9), [`test_cgm_pod_cilem_0u_i_kdyz_roste_2026_10_02`](#symbol-3d196d371edda0c8), [`test_hypo_blok_0u_a_osetrit_hypo_2026_10_02`](#symbol-f59a5879f89cdf3e), [`test_stara_cgm_nevim_bez_cisla_2026_10_02`](#symbol-8bb3e8e124c066fa), [`test_nejisty_aktivni_inzulin_nevim_2026_10_02`](#symbol-d9d7deaa337fbb17), [`test_smesny_inzulin_bez_navrhu_2026_10_02`](#symbol-75f1e469e03cf0f8), [`test_chybi_isf_nevim_2026_10_02`](#symbol-348340963ea315d0), [`test_g2_strop_aktivniho_inzulinu_2026_10_02`](#symbol-803da86388f7a544), [`test_g2_na_strope_0u_2026_10_02`](#symbol-b9fbffcc148ba02b), [`test_tvrdy_strop_30u_2026_10_02`](#symbol-9f3dc39a0d07c707), [`test_upozorneni_40_procent_tdd_2026_10_02`](#symbol-b627c0ba6e4123d1), [`test_g4_nizka_glykemie_x08_2026_10_02`](#symbol-d1781fd006a53c62), [`test_g10_stacking_2026_10_02`](#symbol-f2d12d176001890d)).

## Modul 6: `test_korekcni_cil_b1_2026_10_02.py`

**Zdroj:** `backend/tests/test_korekcni_cil_b1_2026_10_02.py`

Serverový modul B1 (M-013) hlídá přejmenování „cíl po jídle“ na korekční cíl jen v textech: sloupec `target_postmeal` zůstává, hodnota ani výpočet se podle docstringu nemění. Čtyři textové případy čtou šablony překladů, docstring [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428) a zdroj `backend/models/user_profile.py` jako text; dva případy volají [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428) nad atrapou. Modul importuje z `tests/test_bolus_golden.py` atrapy [`FakeDb`](davka-bolus-golden.md#symbol-c3069aea97ea71d6), [`FakeResult`](davka-bolus-golden.md#symbol-76d065807d094116) a [`_profile_row`](davka-bolus-golden.md#symbol-49859818c7a0cf18) a autouse fixture [`bez_vypocteneho_isf`](davka-bolus-golden.md#symbol-060fa0740fe19791) (podle komentáře importu drží vypočtený ISF mimo atrapu DB). Jejich popis je na přijaté stránce [golden sady bolusové kalkulačky](davka-bolus-golden.md); zdroj golden modulu se v tomto balíku znovu nečetl. Konstanta `_BACKEND` (ř. 38) míří na adresář `backend`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-54ff02c494148031"></a>
#### 1. Česká rada k ručnímu výpočtu říká „korekční cíl“

**ID:** `SYMBOL-54ff02c494148031` · **Funkce:** `49–53` · **Původní název:** `test_text_rucniho_vypoctu_cs_rika_korekcni_cil_2026_10_02`

**Příprava:** Šablona `bolus.history_block.v1` v češtině s parametry `history=5.0`, `computed=50.0`, `limit=10.0`.

**Požadovaný assert contract:** Text obsahuje `(glykémie − korekční cíl) ÷ ISF`.

**Meze:** Čísla parametrů v textu nekontroluje. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-8390d64b4ebb9f34"></a>
#### 2. Anglická rada říká „correction target“

**ID:** `SYMBOL-8390d64b4ebb9f34` · **Funkce:** `56–59` · **Původní název:** `test_text_rucniho_vypoctu_en_rika_correction_target_2026_10_02`

**Příprava:** Stejná šablona v angličtině.

**Požadovaný assert contract:** Text obsahuje `(glucose − correction target) ÷ ISF`.

**Meze:** Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-07fe0f49bf51daf0"></a>
#### 3. Docstring výběru korekce říká „Korekční cíl“

**ID:** `SYMBOL-07fe0f49bf51daf0` · **Funkce:** `62–65` · **Původní název:** `test_docstring_vyber_korekce_rika_korekcni_cil_2026_10_02`

**Příprava:** `__doc__` funkce [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428).

**Požadovaný assert contract:** Obsahuje `Korekční cíl` a `target_postmeal`.

**Meze:** Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-334ec94ec63972f6"></a>
#### 4. Komentář modelu profilu říká „KOREKČNÍ CÍL“

**ID:** `SYMBOL-334ec94ec63972f6` · **Funkce:** `68–73` · **Původní název:** `test_komentar_modelu_rika_korekcni_cil_2026_10_02`

**Příprava:** Zdroj `backend/models/user_profile.py` čtený jako text.

**Požadovaný assert contract:** Obsahuje `KOREKČNÍ CÍL`, neobsahuje `Post-meal target CGM (2-3h after meal)` a obsahuje `target_postmeal: Mapped[Optional[float]]`.

**Meze:** Soubor modelu se v tomto balíku nečetl. Textový případ bez medicínské hodnoty; vazba na CALC je jen tematická. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-8663456e0d5daf27"></a>
#### 5. Nastavený korekční cíl se použije beze změny

**ID:** `SYMBOL-8663456e0d5daf27` · **Funkce:** `78–85` · **Původní název:** `test_nastaveny_korekcni_cil_se_pouzije_beze_zmeny_2026_10_02`

**Příprava:** Atrapa s jedním profilem: ruční ISF 1,0 mmol/l/U, korekční cíl 5,8 mmol/l, rozmezí 3,8–7,8 mmol/l. Volání [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428).

**Požadovaný assert contract:** Cíl `== 5.8` mmol/l, ISF `== 1.0` mmol/l/U a `remaining == 0`.

**Meze:** Ostatní tři prvky výsledku nekontroluje. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-26affa9277005c70"></a>
#### 6. Bez korekčního cíle: střed rozmezí

**ID:** `SYMBOL-26affa9277005c70` · **Funkce:** `88–94` · **Původní název:** `test_bez_korekcniho_cile_stred_rozmezi_2026_10_02`

**Příprava:** Atrapa s profilem: ruční ISF 2,0 mmol/l/U, bez korekčního cíle, rozmezí 3,9–10,0 mmol/l.

**Požadovaný assert contract:** Cíl se rovná `round((3.9 + 10.0) / 2, 1)` (mmol/l) a `remaining == 0`.

**Meze:** Docstring uvádí 6,95 → 7,0; test porovnává s výrazem, ne s literálem 7,0. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-korekcni-cil-b1-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_korekcni_cil_b1_2026_10_02.py` · **Umístění:** `1–94` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, proč B1 existuje, a dělí případy na čtyři, které na kódu před změnou padaly, a dva, které procházejí před i po; to jsou projektová tvrzení. Importuje `Path`, `pytest`, `bcs` a `translator`. Nemá `pytestmark`. Asynchronní testy nemají dekorátor; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-ffed7b747ad54d4d"></a>
#### `setup_schema`

**ID:** `SYMBOL-ffed7b747ad54d4d` · **Umístění:** `42–44` · **Dekorátory:** ř. 41 · **Role:** pomocná definice

Fixture s rozsahem `session` (dekorátor na ř. 41), která jen předá řízení (`yield`); podle docstringu test nepotřebuje reálnou DB. Přepisovaná fixture z `conftest.py` se nečetla. Žádný případ ji nežádá jménem.

## Modul 7: `test_meal_categories.py`

**Zdroj:** `backend/tests/test_meal_categories.py`

Serverový modul pokrývá CRUD endpointu `/api/v1/meal-categories/` přes [`list_categories`](../backend/katalog-routery.md#symbol-bcea6962beff96fd), [`create_category`](../backend/katalog-routery.md#symbol-eb3e680747b5786f), [`update_category`](../backend/katalog-routery.md#symbol-074d3cf16db586f3) a [`delete_category`](../backend/katalog-routery.md#symbol-14a86f0d579f4ece): doplnění výchozích kategorií, vytvoření, duplicitní název, odstranění HTML značek z názvu, úpravu, mazání a přihlášení. Nemá medicínské hodnoty. Příprava závisí na fixture `client`, `auth_headers`, `test_category`, `test_user` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-30185f749b27fd63"></a>
#### 1. Účet bez kategorií dostane výchozí

**ID:** `SYMBOL-30185f749b27fd63` · **Funkce:** `14–28` · **Dekorátory:** ř. 13 · **Původní název:** `test_list_categories_provisions_defaults`

**Příprava:** `GET` seznamu kategorií pro nového uživatele.

**Požadovaný assert contract:** Stav 200, šest kategorií a mezi názvy je `Snídaně`.

**Meze:** Docstring odkazuje na `tests/test_user_bootstrap_day1.py` (nečteno) a na idempotenci doplnění; test volá seznam jednou. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-6aa87dce130924d6"></a>
#### 2. Seznam obsahuje existující kategorii

**ID:** `SYMBOL-6aa87dce130924d6` · **Funkce:** `32–40` · **Dekorátory:** ř. 31 · **Původní název:** `test_list_categories_with_data`

**Příprava:** Fixture `test_category`.

**Požadovaný assert contract:** Stav 200, aspoň jedna položka a `test_category.id` je mezi ID.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-dcc7c84623667e9e"></a>
#### 3. Seznam bez přihlášení

**ID:** `SYMBOL-dcc7c84623667e9e` · **Funkce:** `44–46` · **Dekorátory:** ř. 43 · **Původní název:** `test_list_categories_unauthenticated`

**Příprava:** `GET` bez hlaviček.

**Požadovaný assert contract:** Stav 401.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-fb101edb2b0fce0b"></a>
#### 4. Vytvoření kategorie se všemi poli

**ID:** `SYMBOL-fb101edb2b0fce0b` · **Funkce:** `52–63` · **Dekorátory:** ř. 51 · **Původní název:** `test_create_category`

**Příprava:** `POST` s názvem `Nová Kategorie`, barvou `#10b981`, ikonou `🥗` a pořadím 5.

**Požadovaný assert contract:** Stav 201; název, barva a ikona se vrátí beze změny a odpověď má `id`.

**Meze:** Pořadí `sort_order` nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-03aba5a39e4fb659"></a>
#### 5. Vytvoření jen s názvem

**ID:** `SYMBOL-03aba5a39e4fb659` · **Funkce:** `67–75` · **Dekorátory:** ř. 66 · **Původní název:** `test_create_category_minimal`

**Příprava:** `POST` jen s názvem `Minimální`.

**Požadovaný assert contract:** Stav 201 a stejný název.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-5e75f57d690b4bed"></a>
#### 6. Duplicitní název je konflikt

**ID:** `SYMBOL-5e75f57d690b4bed` · **Funkce:** `79–88` · **Dekorátory:** ř. 78 · **Původní název:** `test_create_category_duplicate_name`

**Příprava:** `POST` se stejným názvem jako `test_category`.

**Požadovaný assert contract:** Stav 409.

**Meze:** Docstring slibuje porovnání bez velikosti písmen a diakritiky; test zkouší jen přesně stejný název. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-330a636bad77ce89"></a>
#### 7. Značky HTML se z názvu odstraní

**ID:** `SYMBOL-330a636bad77ce89` · **Funkce:** `92–103` · **Dekorátory:** ř. 91 · **Původní název:** `test_create_category_xss_name_sanitized`

**Příprava:** `POST` s názvem `<b>Snídaně</b>`.

**Požadovaný assert contract:** Stav 201, název neobsahuje `<b>` a obsahuje `Snídaně`.

**Meze:** Použitou knihovnu z docstringu test nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-4fa62f5b80dc5b45"></a>
#### 8. Vytvoření bez přihlášení

**ID:** `SYMBOL-4fa62f5b80dc5b45` · **Funkce:** `107–112` · **Dekorátory:** ř. 106 · **Původní název:** `test_create_category_unauthenticated`

**Příprava:** `POST` bez hlaviček.

**Požadovaný assert contract:** Stav 401.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-c397bf9730fd2f7e"></a>
#### 9. Přejmenování kategorie

**ID:** `SYMBOL-c397bf9730fd2f7e` · **Funkce:** `118–127` · **Dekorátory:** ř. 117 · **Původní název:** `test_update_category_name`

**Příprava:** `PUT` na `test_category` s názvem `Přejmenovaná`.

**Požadovaný assert contract:** Stav 200 a nový název.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-800a12952dca46b2"></a>
#### 10. Změna barvy kategorie

**ID:** `SYMBOL-800a12952dca46b2` · **Funkce:** `131–140` · **Dekorátory:** ř. 130 · **Původní název:** `test_update_category_color`

**Příprava:** `PUT` na `test_category` s barvou `#6d28d9`.

**Požadovaný assert contract:** Stav 200 a nová barva.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-2c8bd7f023d0e2fd"></a>
#### 11. Úprava neexistující kategorie

**ID:** `SYMBOL-2c8bd7f023d0e2fd` · **Funkce:** `144–150` · **Dekorátory:** ř. 143 · **Původní název:** `test_update_category_not_found`

**Příprava:** `PUT` na ID 999999.

**Požadovaný assert contract:** Stav 404.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-2b191fc2fd29cfe5"></a>
#### 12. Přejmenování na existující název je konflikt

**ID:** `SYMBOL-2b191fc2fd29cfe5` · **Funkce:** `154–177` · **Dekorátory:** ř. 153 · **Původní název:** `test_update_category_duplicate_name`

**Příprava:** Vytvoření kategorií `Snídaně Test` a `Oběd Test` (obě 201), potom přejmenování druhé na název první.

**Požadovaný assert contract:** Stav 409.

**Meze:** Fixture `test_user` se v těle nepoužívá. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-43fb53f814b74f75"></a>
#### 13. Smazaná kategorie zmizí ze seznamu

**ID:** `SYMBOL-43fb53f814b74f75` · **Funkce:** `183–203` · **Dekorátory:** ř. 182 · **Původní název:** `test_delete_category`

**Příprava:** Vytvoření `Dočasná Kategorie` (201) a `DELETE`.

**Požadovaný assert contract:** Stav mazání 204 a ID v seznamu už není.

**Meze:** Docstring mluví o měkkém mazání; test rozdíl proti fyzickému smazání neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-acb5db30f3049955"></a>
#### 14. Smazání neexistující kategorie

**ID:** `SYMBOL-acb5db30f3049955` · **Funkce:** `207–209` · **Dekorátory:** ř. 206 · **Původní název:** `test_delete_category_not_found`

**Příprava:** `DELETE` na ID 999999.

**Požadovaný assert contract:** Stav 404.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-233217031e5236fb"></a>
#### 15. Smazání bez přihlášení

**ID:** `SYMBOL-233217031e5236fb` · **Funkce:** `213–217` · **Dekorátory:** ř. 212 · **Původní název:** `test_delete_category_unauthenticated`

**Příprava:** `DELETE` na `test_category` bez hlaviček.

**Požadovaný assert contract:** Stav 401.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-meal-categories"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_meal_categories.py` · **Umístění:** `1–217` · **Role:** registrační kořen

Pytest modul jako kořen sběru s docstringem o CRUD kategorií jídel. Importuje `MealCategory` a `User` jen pro typy. Nemá vlastní helpery, konstanty ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

## Modul 8: `test_meal_events.py`

**Zdroj:** `backend/tests/test_meal_events.py`

Serverový modul pokrývá události jídel na `/api/v1/meal-events/`: vytvoření přes [`create_meal_event`](../backend/udalosti-jidel-api.md#symbol-e73f8a0c5d6f8376) podle schématu [`MealEventCreate`](../backend/udalosti-jidel-format.md#symbol-2c1460f97c50da48), idempotenci, meze času, výpis [`list_meal_events`](../backend/udalosti-jidel-api.md#symbol-87d4f367b4947f55), měkké mazání [`delete_meal_event`](../backend/udalosti-jidel-api.md#symbol-edfbc5815a80142a) s kontrolou přes [`get_meal_event`](../backend/udalosti-jidel-api.md#symbol-ed29ce2431d827e0) a duplikaci [`duplicate_meal_event`](../backend/udalosti-jidel-api.md#symbol-a5adb04b9f3c57e3). Nemá medicínské hodnoty; porce je vstup 1,0 „porce“. Příprava závisí na fixture `client`, `auth_headers`, `test_meal` z `backend/tests/conftest.py`; ta patří do odloženého modulu a v tomto balíku se nečetla. Popis přípravy vychází jen z volání v testu a z docstringu. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

### Dohledatelné test cases

<a id="symbol-90d4a7a81618cf2c"></a>
#### 1. Vytvoření události jídla

**ID:** `SYMBOL-90d4a7a81618cf2c` · **Funkce:** `44–57` · **Dekorátory:** ř. 43 · **Původní název:** `test_create_event`

**Příprava:** `POST` s `_payload(test_meal.id)` (1,0 porce, čas před 10 min).

**Požadovaný assert contract:** Stav 201, `meal_id` jídla, `portion_value == 1.0` a odpověď má `id` a `idempotency_key`.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-25a29eb54b920c42"></a>
#### 2. Vlastní název místo ID jídla

**ID:** `SYMBOL-25a29eb54b920c42` · **Funkce:** `61–76` · **Dekorátory:** ř. 60 · **Původní název:** `test_create_event_with_name_override`

**Příprava:** `POST` bez `meal_id` s `meal_name_override` `Improvizované jídlo`, 1,0 porce, čas před 5 min.

**Požadovaný assert contract:** Stav 201.

**Meze:** Obsah odpovědi nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-c39e43a989c89f08"></a>
#### 3. Stejný klíč idempotence vrátí původní událost

**ID:** `SYMBOL-c39e43a989c89f08` · **Funkce:** `82–104` · **Dekorátory:** ř. 81 · **Původní název:** `test_idempotency_same_key_returns_existing`

**Příprava:** Dvakrát stejný payload se stejným klíčem.

**Požadovaný assert contract:** První odpověď 201; druhá 200 nebo 201 a se stejným `id`.

**Meze:** Počet řádků v DB nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-e870cae63a3dd90b"></a>
#### 4. Čas o víc než 5 min v budoucnosti se odmítne

**ID:** `SYMBOL-e870cae63a3dd90b` · **Funkce:** `110–119` · **Dekorátory:** ř. 109 · **Původní název:** `test_create_event_future_more_than_5min`

**Příprava:** Čas o 10 min v budoucnosti.

**Požadovaný assert contract:** Stav 422.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-8d70f9190cd8efca"></a>
#### 5. Zpětné datování projde, nesmyslná minulost ne

**ID:** `SYMBOL-8d70f9190cd8efca` · **Funkce:** `123–148` · **Dekorátory:** ř. 122 · **Původní název:** `test_create_event_backdating_is_allowed_but_absurd_past_is_not`

**Příprava:** Import `_MAX_PAST_DAYS` ze `schemas.meal_event`. Událost před 8 dny a událost před `_MAX_PAST_DAYS` + 10 dny.

**Požadovaný assert contract:** První stav 201, druhý 422.

**Meze:** Docstring uvádí asi 10 let (3660 dní) a změnu ze 7 dní; hodnota konstanty se zde nečetla a test ji nečte číslem. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-64f3b411746381c3"></a>
#### 6. Čas 4 min v budoucnosti projde

**ID:** `SYMBOL-64f3b411746381c3` · **Funkce:** `152–163` · **Dekorátory:** ř. 151 · **Původní název:** `test_create_event_boundary_5min_future_ok`

**Příprava:** Čas o 4 min v budoucnosti (lokální import `timedelta` je nadbytečný).

**Požadovaný assert contract:** Stav 201.

**Meze:** Název slibuje hranici 5 min, kód zkouší 4 min a hranici nezkouší; platí kód (FIND-D3-1260). Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-be58c4e0d102ab98"></a>
#### 7. Neexistující ID jídla

**ID:** `SYMBOL-be58c4e0d102ab98` · **Funkce:** `169–178` · **Dekorátory:** ř. 168 · **Původní název:** `test_create_event_invalid_meal_id`

**Příprava:** `_payload(999999)`.

**Požadovaný assert contract:** Stav 404.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-2be0f42e6c32ed6d"></a>
#### 8. Bez ID jídla i bez vlastního názvu

**ID:** `SYMBOL-2be0f42e6c32ed6d` · **Funkce:** `182–196` · **Dekorátory:** ř. 181 · **Původní název:** `test_create_event_neither_meal_nor_override`

**Příprava:** `POST` jen s porcí, časem a klíčem.

**Požadovaný assert contract:** Stav 422.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-508279696ad3ea31"></a>
#### 9. Vytvoření bez přihlášení

**ID:** `SYMBOL-508279696ad3ea31` · **Funkce:** `200–207` · **Dekorátory:** ř. 199 · **Původní název:** `test_create_event_unauthenticated`

**Příprava:** `POST` bez hlaviček.

**Požadovaný assert contract:** Stav 401.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-7bbebde141441188"></a>
#### 10. Výpis událostí je stránkovaný

**ID:** `SYMBOL-7bbebde141441188` · **Funkce:** `213–219` · **Dekorátory:** ř. 212 · **Původní název:** `test_list_events_paginated`

**Příprava:** `GET` seznamu.

**Požadovaný assert contract:** Stav 200 a klíče `items`, `total` a `pages`.

**Meze:** Hodnoty stránkování nekontroluje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-5848ac523c7f9c2c"></a>
#### 11. Smazaná událost se už nenačte

**ID:** `SYMBOL-5848ac523c7f9c2c` · **Funkce:** `225–244` · **Dekorátory:** ř. 224 · **Původní název:** `test_soft_delete_event`

**Příprava:** Vytvoření (201), `DELETE` a `GET` stejného ID.

**Požadovaný assert contract:** Mazání 204 a načtení 404.

**Meze:** Název mluví o měkkém mazání; test stav řádku v DB neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-10a32a0b2eb211e1"></a>
#### 12. Smazání neexistující události

**ID:** `SYMBOL-10a32a0b2eb211e1` · **Funkce:** `248–250` · **Dekorátory:** ř. 247 · **Původní název:** `test_delete_event_not_found`

**Příprava:** `DELETE` na ID 999999.

**Požadovaný assert contract:** Stav 404.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

<a id="symbol-628a42a0cfd3b5a3"></a>
#### 13. Duplikace vytvoří novou událost stejného jídla

**ID:** `SYMBOL-628a42a0cfd3b5a3` · **Funkce:** `256–278` · **Dekorátory:** ř. 255 · **Původní název:** `test_duplicate_event`

**Příprava:** Vytvoření (201) a `POST` na `/{id}/duplicate`.

**Požadovaný assert contract:** Stav 201; nové `id` a nový `idempotency_key` se liší od originálu a `meal_id` je stejné.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu).

### Vlastní pomocné definice a modul

<a id="pymodule-backend-tests-test-meal-events"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_meal_events.py` · **Umístění:** `1–278` · **Role:** registrační kořen

Pytest modul jako kořen sběru s docstringem o vytvoření, idempotenci, validaci času, měkkém mazání a duplikaci událostí jídel. Importuje `Meal` jen pro typy. Nemá konstanty ani `pytestmark`. Každý asynchronní test má dekorátor `@pytest.mark.asyncio`; `asyncio_mode = auto` v `backend/pytest.ini` platí také.

<a id="symbol-15b2fc77053e09db"></a>
#### `_now_iso`

**ID:** `SYMBOL-15b2fc77053e09db` · **Umístění:** `13–14` · **Role:** pomocná definice

Vrátí aktuální čas v UTC jako text ISO. Použití: strojové hledání jména v modulu mimo definici nenašlo žádné volání; helper je nevyužitý.

<a id="symbol-90d28cf5bc479783"></a>
#### `_past_iso`

**ID:** `SYMBOL-90d28cf5bc479783` · **Umístění:** `17–18` · **Role:** pomocná definice

Vrátí čas `minutes` min před teď (výchozí 15) jako text ISO v UTC. Použití: 2 z 13 případů modulu ([`test_create_event_with_name_override`](#symbol-25a29eb54b920c42), [`test_create_event_neither_meal_nor_override`](#symbol-2be0f42e6c32ed6d)); v definici [`_payload`](#symbol-61fdbed3ea121320).

<a id="symbol-132c975784da3a32"></a>
#### `_future_iso`

**ID:** `SYMBOL-132c975784da3a32` · **Umístění:** `21–22` · **Role:** pomocná definice

Vrátí čas `minutes` min po teď (výchozí 10) jako text ISO v UTC. Použití: 1 z 13 případů modulu ([`test_create_event_future_more_than_5min`](#symbol-e870cae63a3dd90b)).

<a id="symbol-16bd91a728d8c27d"></a>
#### `_old_iso`

**ID:** `SYMBOL-16bd91a728d8c27d` · **Umístění:** `25–26` · **Role:** pomocná definice

Vrátí čas `days` dní před teď (výchozí 8) jako text ISO v UTC. Použití: 1 z 13 případů modulu ([`test_create_event_backdating_is_allowed_but_absurd_past_is_not`](#symbol-8d70f9190cd8efca)).

<a id="symbol-61fdbed3ea121320"></a>
#### `_payload`

**ID:** `SYMBOL-61fdbed3ea121320` · **Umístění:** `29–38` · **Role:** pomocná definice

Vrátí tělo události: `meal_id`, 1,0 „porce“, čas před 10 min (`_past_iso(10)`) a náhodný klíč idempotence; klíčová slova hodnoty přepíší. Použití: 9 z 13 případů modulu ([`test_create_event`](#symbol-90d4a7a81618cf2c), [`test_idempotency_same_key_returns_existing`](#symbol-c39e43a989c89f08), [`test_create_event_future_more_than_5min`](#symbol-e870cae63a3dd90b), [`test_create_event_backdating_is_allowed_but_absurd_past_is_not`](#symbol-8d70f9190cd8efca), [`test_create_event_boundary_5min_future_ok`](#symbol-64f3b411746381c3), [`test_create_event_invalid_meal_id`](#symbol-be58c4e0d102ab98), [`test_create_event_unauthenticated`](#symbol-508279696ad3ea31), [`test_soft_delete_event`](#symbol-5848ac523c7f9c2c), [`test_duplicate_event`](#symbol-628a42a0cfd3b5a3)).

## Dohledatelnost vnořených callbacků

Vnořené callbacky nejsou samostatné test cases. Každý má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-2d4ae7b4d4cddb83"></a>`SYMBOL-2d4ae7b4d4cddb83` · `311` | `test_c09_45_minut_dat_nestaci.lambda#1`, argument `hodnota` pro `_cgm` | [případ `test_c09_45_minut_dat_nestaci`](#symbol-c000197ec0645753) | Pro minutu `m` od začátku řady vrátí 11,0 mmol/l do 15. minuty, potom 11,0 − (m − 15) · 0,05 mmol/l. |
| <a id="symbol-49d50e55aa330e19"></a>`SYMBOL-49d50e55aa330e19` · `515` | `test_migrace_0090_upgrade_downgrade_idempotentni.lambda#1`, `conn.run_sync` před během | [případ `test_migrace_0090_upgrade_downgrade_idempotentni`](#symbol-70d82b47c4c4cb23) | Vrátí množinu názvů tabulek přes `sa.inspect(c).get_table_names()`; uloží se jako `tabulky_pred`. |
| <a id="symbol-c51073fd0aeffcc3"></a>`SYMBOL-c51073fd0aeffcc3` · `523` | `test_migrace_0090_upgrade_downgrade_idempotentni.lambda#2`, `conn.run_sync` po běhu | [případ `test_migrace_0090_upgrade_downgrade_idempotentni`](#symbol-70d82b47c4c4cb23) | Vrátí stejnou množinu názvů tabulek; aserce ji porovná s `tabulky_pred`. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a docstringy jako „nikdy“, „bit po bitu“ nebo „dnes spadne → po opravě projde“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Kde test počítá očekávanou hodnotu z produkční funkce (ISF z křivky IOB, IOB před jídlem), dokládá shodu dvou cest, ne číselnou správnost.

Přiřazení všech 165 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají.

Četba neobsahovala běh pytest testů, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py`, migrace 0090 a 0100, model `user_profile.py`, golden modul `test_bolus_golden.py` ani pomocné testové moduly D2-2, D7-4, D8-2 a P3b. Produkční implementace, překlady a hodnoty importovaných konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
