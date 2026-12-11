# Testy backendu: report pro lékaře R-1 – „z toho“, šipka TIR, věty při nálezu, korelace, názvy, žargon, rady, tisíce, počítadla a sanity renderu

**Vlastník oblasti:** vývoj / serverové testy textů reportu pro lékaře, body R-1.1 až R-1.9 a sanity test R-1.T: „z toho“ pod 3,9, šipka TIR a základ srovnání, věty při nálezu, korelace s 95% intervalem, názvy a hranice, interní žargon, rady pacientovi, oddělovač tisíců a počítadla uzavřených dní.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_r1_2_sipka_tir_2026_10_06.py`, `test_r1_4_korelace_2026_10_06.py`, `test_r1_5_nazvy_hranice_2026_10_06.py`, `test_r1_6_zargon_2026_10_06.py`, `test_r1_7_rady_drobnosti_2026_10_06.py`, `test_r1_8_tisice_2026_10_06.py` a `test_r1_9_pocitadla_2026_10_06.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_r1_1_z_toho_2026_10_06.py` | `77726d6b7945fac092225834f4b319d01ddc921ecd1df36420f12b66cfc57175` | 94 |
| `backend/tests/test_r1_2_sipka_tir_2026_10_06.py` | `743cc786636772d8531bbd8ae59521c75b94b7dbe90a5d7334b413812c220b87` | 193 |
| `backend/tests/test_r1_3_vety_pri_nalezu_2026_10_06.py` | `0ad12c2f3c641362f4b6784dcb74d5437a79cecd3724f319ef74756290a51f83` | 157 |
| `backend/tests/test_r1_4_korelace_2026_10_06.py` | `b1fd5c4aae2d8a78ce1bcf72c3177061fae8641d68026ac43bf51643e01d756a` | 178 |
| `backend/tests/test_r1_5_nazvy_hranice_2026_10_06.py` | `ca22e68eceb766438208cc84acefb089478efa28551ffae5e6d15e64a5633471` | 332 |
| `backend/tests/test_r1_6_zargon_2026_10_06.py` | `c98afc6aeab98febf3ee613d83e853b8cf559bf1d3edcefd86c70d9583bb9870` | 272 |
| `backend/tests/test_r1_7_rady_drobnosti_2026_10_06.py` | `a155e0122909eec3655f04ba68ea5bc51cb5788382698407f8f2b8d17513e6ee` | 465 |
| `backend/tests/test_r1_8_tisice_2026_10_06.py` | `93cf2a2bec74546925e740debf59ccfbe6809af2e9778b92c35c94477031bf92` | 82 |
| `backend/tests/test_r1_9_pocitadla_2026_10_06.py` | `585431ec9cdc5d7d1a8ba038b477b999f5d8dc62d7d958df7311d10f20d40509` | 177 |
| `backend/tests/test_r1_sanity_renderu_2026_10_06.py` | `c724d286d7f8c9a66c1c68e29751c0e287dbe34f8d5661c1d23b9f022e048c05` | 872 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Skládání reportu](../backend/report-skladani.md) · [Popisky reportu](../backend/report-popisky.md) · [Souvislosti v reportu](../backend/report-souvislosti.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Zdroje a metadata reportu](../backend/report-zdroje-metadata.md)

Deset serverových testových modulů z 6. a 7. října 2026 hlídá texty serverového reportu pro lékaře podle zadání R-1 (body R-1.1 až R-1.9) a sanity test R-1.T, na jehož modelových datech stojí většina ostatních modulů. Podle docstringů testy kontrolují tištěné texty, popisky, formát čísel a vztahy mezi čísly; výpočty, prahy, barvy a `export_report` se podle nich nemění. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o textech reportu

Testy nedokládají, že report je klinicky správný ani že čísla odpovídají skutečným datům pacienta. Dokládají jen, co render vrátí nad syntetickými daty: modelem modulu 10 (CGM řada za 14 dní a ručně doplněné sekce), malými cílenými slovníky `advanced` a ve třech případech nad daty vloženými do testovací databáze. Několik případů čte místo renderu zdrojový text šablony nebo katalogů. Příklady:

- [Modul 1, případ 1](#symbol-4afe37e870fb5ba0): při dolní mezi 3,6 karty nepíšou „z toho pod 3,9“, ale samostatný údaj „pod 3,9 (mezinarodne)“, a to přesně třikrát.
- [Modul 2, případ 2](#symbol-f9253cee24b6d3a2): při vlastním cíli srovnává šipka TIR mezinárodní TIR s předchozím kalendářním měsícem v procentních bodech.
- [Modul 2, případ 4](#symbol-1675f8e5108f6259): bez mezinárodního TIR období šipka TIR chybí.
- [Modul 3, případ 4](#symbol-afc98d8bb930e992): malý rozdíl víkendu proti pracovním dnům se tiskne „beze změny“ a bez hypotézy.
- [Modul 4, případ 3](#symbol-a8c062631a1ec761): korelace spánku s intervalem přes nulu je „zatím nejisté“ a nemá větu o směru.
- [Modul 5, případ 4](#symbol-85fe51c8d4a2cc38): při horní mezi jiné než 10,0 se místo „hyperglykémie“ píše „nad cílem pacienta“.
- [Modul 6, případ 1](#symbol-f2a87443c55710c2): modelový render nemá interní žargon ani zmínky o LibreView a Dexcom Clarity.
- [Modul 7, případ 1](#symbol-86356b6dccddae28): modelový render nemá rozkazovací pokyny pacientovi.
- [Modul 7, případ 27](#symbol-8199ad674f72e689): noční TBR karty bazálu se tiskne s jedním desetinným místem (4,5 %).
- [Modul 8, případ 3](#symbol-2f8182414a02b83f): český report odděluje tisíce kroků mezerou, ne čárkou.
- [Modul 9, případ 4](#symbol-3e988c446a65d834): počítadla dní zdrojů ukazují 14 uzavřených dní místo 15 dní včetně dneška.
- [Modul 10, případ 8](#symbol-0ec48c03b4148344): počet hypoglykémií je stejný v nálezu, tabulce i součtu bloků dne.

Případy volají renderer reportu a funkce exportu přímo; produkční šablona, katalogy textů a export se zde nečetly a odkazy vedou na jejich přijaté reference. Tvrzení docstringů o tom, co „dnes spadne“, popisují stav před opravou; test ho nedokládá.

V souborech je 192 evidovaných identit: 119 terminálních test cases, 61 vlastních pomocných definic (53 definic nejvyšší úrovně včetně fixture a tříd, 3 metody tříd a 5 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 2 vnořené lambdy (0 v případech, 2 v helperech) a 10 registračních kořenů (každý modul jako celek). Místa čtení konfigurace ve zmrazeném inventáři těchto souborů nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Mimo zmrazený inventář jsou 2 současné symboly (vnořené lambdy); mají vlastní kotvu a popis, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l (v textech reportu `mmol/L`); TIR, TBR, TAR, CV a podíly jsou v %, rozdíly TIR v procentních bodech (`p. b.`, anglicky `pp`), inzulin v jednotkách U, čas v minutách, hodinách a dnech, kroky jako počet. Čísla v testech jsou syntetická vstupní data nebo očekávané texty; dokládají, co program podle testu vypíše, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) — osobní a mezinárodní měřítko podílu pod 3,9 a pod cílem (moduly 1 a 10).
- [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md) — šipka TIR a základ srovnání s předchozím kalendářním měsícem (moduly 2 a 10).
- [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md) — stravovací okno a poslední jídlo do cíle (moduly 3, 7 a 10).
- [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md) — pracovní dny proti víkendu (moduly 3 a 10).
- [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md) — korelace s 95% intervalem a silou (moduly 3, 4 a 10).
- [CALC-REPORT-TAR-CLUSTERS](../../technika/report-heatmap-aktivita.md) a [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md) a [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md) — nadcílové clustery, denní skóre a fáze spánku (modul 5).
- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) — definice stackingu (modul 6).
- [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md) a [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md) — GMI proti laboratornímu HbA1c a trend tlaku (modul 7).
- [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md) — počítadla dnů zdrojů a jídel (moduly 9 a 10).
- [CALC-REPORT-BLOKY](../../medicina/report-semafory.md) a [CALC-REPORT-TDD-SUMMARY](../../technika/report-souhrnne-ukazatele.md) — bloky dne a součet denní dávky (modul 10).

Případy nad popisky, jazykem, formátem čísel, katalogy a zdrojovým textem šablony karty nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_r1_1_z_toho_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_1_z_toho_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.1 (nález DO-1): karty Pozdní večer, Noc a Den a pruh „Čas v rozmezích“ psaly „z toho pod 3,9“, i když při dolní mezi pacienta pod 3,9 není podíl pod 3,9 podmnožinou podílu pod cílem. Po opravě má být při dolní mezi pod 3,9 samostatný údaj „pod 3,9 (mezinarodne)“, jinak beze změny. Render bez databáze bere modelová data modulu 10: nastavení cíle `vlastni_3_6`, `vlastni_4_4` a `standard` a texty přes [`_render`](#symbol-0155b1f8e14a7202), [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7) z modulu 10, který tento modul importuje jako `san`. Text bez diakritiky skládá helper [`_text`](#symbol-075e6719888315c6). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-4afe37e870fb5ba0"></a>
#### 1. Při dolní mezi pod 3,9 není „z toho … 3,9“

**ID:** `SYMBOL-4afe37e870fb5ba0` · **Funkce:** `42–52` · **Dekorátor:** ř. 41 · **Původní název:** `test_r1_1_dolni_mez_pod_3_9_bez_z_toho_2026_10_06`

**Příprava:** Parametr `locale` (`cs`, `en`) z `san.LOCALES`. Text nastavení `vlastni_3_6` z [`_text`](#symbol-075e6719888315c6); dvojice z [`_dvojice_z_toho`](#symbol-b70b1659d0e6e63a) nad [`_render`](#symbol-0155b1f8e14a7202) téhož nastavení.

**Požadovaný assert contract:** Dvojice „z toho … 3,9“ nejsou žádné; text nemá `z toho pod 3,9:` (EN `of which below 3.9:`) ani `z toho klinicka hypo` (EN `of which clinical hypo`). Údaj `pod 3,9 (mezinarodne):` (EN `below 3.9 (international):`) je v textu přesně třikrát (podle komentáře pozdní večer, noc a den). Počet `samostatne klinicka hypo` (EN `separately, clinical hypo`) se rovná počtu `z toho klinicka hypo` v textu nastavení `vlastni_4_4` a je aspoň 1.

**Meze:** Které tři karty údaj nesou, test neurčuje; počítá jen výskyty v celém textu. Čísla za popisky tento případ nečte. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f9271bf30865777f"></a>
#### 2. Za novým popiskem stojí stejná čísla jako v datech

**ID:** `SYMBOL-f9271bf30865777f` · **Funkce:** `56–71` · **Dekorátor:** ř. 55 · **Zmrazený rozsah (historie):** `56–69` · **Původní název:** `test_r1_1_cisla_beze_zmeny_2026_10_06`

**Příprava:** Parametr `locale`. Text nastavení `vlastni_3_6` z [`_text`](#symbol-075e6719888315c6) a data z [`_model`](#symbol-2777eb56c97d1ba1) téhož nastavení.

**Požadovaný assert contract:** Čísla za `pod 3,9 (mezinarodne):` (EN `below 3.9 (international):`), převedená z desetinné čárky na tečku, se po seřazení rovnají `tbr1_percent` bloků `late_evening_stats`, `night_stats` a `day_stats` zaokrouhleným na jedno desetinné místo. Popisek `Pod cilem (<3,6)` (EN `Below target (<3.6)`) je v textu aspoň třikrát. Za `samostatne klinicka hypo` následuje bez dalšího znaku `%` hodnota `cgm.tbr1_percent` s jedním desetinným místem a znakem `%` (česky s desetinnou čárkou, anglicky s tečkou).

**Meze:** Čísla se porovnávají s daty modelu, ne s nezávislým výpočtem; výpočet podílů se zde nehodnotí. Podle komentáře rozlišuje formát čísla bod BE-4 (29. 10. 2026). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-39a395c9190267c2"></a>
#### 3. Při dolní mezi od 3,9 zůstává „z toho“

**ID:** `SYMBOL-39a395c9190267c2` · **Funkce:** `76–83` · **Dekorátor:** ř. 74–75 · **Zmrazený rozsah (historie):** `74–81` · **Původní název:** `test_r1_1_dolni_mez_od_3_9_beze_zmeny_2026_10_06`

**Příprava:** Parametry `nastaveni` (`vlastni_4_4`, `standard`) a `locale`; text z [`_text`](#symbol-075e6719888315c6).

**Požadovaný assert contract:** `z toho pod 3,9:` (EN `of which below 3.9:`) je v textu přesně třikrát; `pod 3,9 (mezinarodne):` ani `samostatne klinicka hypo` (EN obdoby) v textu nejsou. `z toho klinicka hypo` (EN `of which clinical hypo`) je v textu právě u nastavení `vlastni_4_4`.

**Meze:** Čísla za popisky test nečte. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-fa5ffb826503114c"></a>
#### 4. Klíče R-1.1 jsou v českém i anglickém katalogu

**ID:** `SYMBOL-fa5ffb826503114c` · **Funkce:** `86–90` · **Zmrazený rozsah (historie):** `84–88` · **Původní název:** `test_r1_1_katalog_cs_en_2026_10_06`

**Příprava:** Konstanta `KLICE_R11` se dvěma klíči `report.r1.pod_3_9_mezinarodne` a `report.r1.samostatne_klinicka_hypo`; katalogy `locales.cs.REPORT_TEXTS` a `locales.en.REPORT_TEXTS`.

**Požadovaný assert contract:** Oba klíče jsou v obou katalozích, český a anglický text se liší a anglický text po odebrání `separately,` neobsahuje čárku.

**Meze:** Znění textů test nekontroluje; katalogy se zde nečetly. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-5e2390a7e11b9af0"></a>
#### 5. Anglický report nastavení 3,6–9,0 je bez češtiny

**ID:** `SYMBOL-5e2390a7e11b9af0` · **Funkce:** `93–94` · **Zmrazený rozsah (historie):** `91–92` · **Původní název:** `test_r1_1_en_bez_cestiny_2026_10_06`

**Příprava:** Anglický render nastavení `vlastni_3_6` z [`_render`](#symbol-0155b1f8e14a7202); kontrola [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z `tests.test_report_en_p3b_2026_09_28`.

**Požadovaný assert contract:** Seznam nálezů češtiny je prázdný.

**Meze:** Co helper `_czech_hits` za češtinu považuje, popisuje jeho přijatá reference. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-1-z-toho-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_1_z_toho_2026_10_06.py` · **Umístění:** `1–94` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.1 (6. 10. 2026), nález DO-1, zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` (nečteno). Importuje `re`, `pytest`, katalogy `locales.cs` a `locales.en`, modul 10 jako `san` a `_czech_hits` z jiného testového modulu. Konstanty `KLICE_R11`, `_SAMOSTATNE`, `_Z_TOHO`, `_PRUH_SAMOSTATNE` a `_PRUH_Z_TOHO` (české a anglické popisky) nemají vlastní identitu.

<a id="symbol-075e6719888315c6"></a>
#### `_text`

**ID:** `SYMBOL-075e6719888315c6` · **Umístění:** `31–32` · **Role:** pomocná definice

Vstupy: název nastavení a jazyk. Vrátí [`_fold`](#symbol-9ee2d0fb5539ddc7)([`_txt`](#symbol-897b31ab0f5be7a4)([`_render`](#symbol-0155b1f8e14a7202)(…))), tedy viditelný text renderu bez diakritiky. Podle výskytu jména ve zdroji ho používají 3 z 5 případů modulu (č. 1, 2, 3).

## Modul 2: `test_r1_2_sipka_tir_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_2_sipka_tir_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.2: šipku TIR „vs předchozí měsíc“ (nález N-1) a pojmenovaný základ srovnání u GMI, CV a TDD (DO-15). Podle docstringu se `prev_tir` z měsíčního trendu počítá vždy mezinárodně 3,9–10,0, takže při vlastním cíli má šipka srovnávat mezinárodní TIR období (`tir_std_pct`) s předchozím kalendářním měsícem v procentních bodech; bez `tir_std_pct` šipka není. Vlastní data skládá helper [`_render`](#symbol-38f5f66ad38ee046) (bloky z [`_blok`](#symbol-9df7a016d929ff54), měsíce z [`_mesic`](#symbol-f640829f55c78d7e)) a renderuje je bez databáze přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0); řádek šipky v kartě TIR vyřízne [`_sipka_tir`](#symbol-40d9cf83f3c37d8a). Modelová data modulu 10 tento modul nepoužívá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-d41a0b8005116160"></a>
#### 1. Vlastní cíl a stejný mezinárodní TIR: šipka bez změny

**ID:** `SYMBOL-d41a0b8005116160` · **Funkce:** `103–112` · **Dekorátor:** ř. 102 · **Původní název:** `test_r1_2_vlastni_cil_stejny_mezinarodni_tir_bez_poklesu_2026_10_06`

**Příprava:** Parametr `locale` (`cs`, `en`). Vlastní cíl 3,6–9,0 mmol/l s TIR za cílem 60 % (konstanta `VLASTNI`), `tir_std` 75 a `prev_tir` 75; řádek šipky z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a) nad [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek šipky existuje, začíná `→` a neobsahuje `↓`, `↑` ani `15`. Česky je přesně `→ vs předchozí kalendářní měsíc (mezinárodní)`, anglicky `→ vs previous calendar month (international)`.

**Meze:** Podle docstringu by dřívější verze ukázala pokles o 15 %; test to nedokládá, kontroluje jen současný text. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-f9253cee24b6d3a2"></a>
#### 2. Vlastní cíl: rozdíl mezinárodního TIR v p. b. (česky)

**ID:** `SYMBOL-f9253cee24b6d3a2` · **Funkce:** `115–120` · **Původní název:** `test_r1_2_vlastni_cil_rozdil_mezinarodniho_tir_v_pb_cs_2026_10_06`

**Příprava:** Vlastní cíl 3,6–9,0 mmol/l s TIR za cílem 60 % (konstanta `VLASTNI`), `tir_std` 72 a `prev_tir` 75, česky; řádek z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a) nad [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek celý odpovídá vzoru `↓ -3,0` + mezery + `p. b. vs předchozí kalendářní měsíc (mezinárodní)` a neobsahuje `%` ani `-15`.

**Meze:** Jen tento jeden rozdíl. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-271f8bca23359c3d"></a>
#### 3. Vlastní cíl: rozdíl mezinárodního TIR v pp (anglicky)

**ID:** `SYMBOL-271f8bca23359c3d` · **Funkce:** `123–130` · **Původní název:** `test_r1_2_vlastni_cil_rozdil_mezinarodniho_tir_v_pp_en_2026_10_06`

**Příprava:** Totéž anglicky; karta TIR z [`_karta_tir`](#symbol-06b3775881581d73), řádek z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a), render z [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek celý odpovídá vzoru `↓ -3.0` + mezery + `pp vs previous calendar month (international)`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad kartou TIR je prázdný a řádek bez značek neobsahuje čárku.

**Meze:** Jen tento jeden rozdíl. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-1675f8e5108f6259"></a>
#### 4. Vlastní cíl bez mezinárodního TIR: šipka chybí

**ID:** `SYMBOL-1675f8e5108f6259` · **Funkce:** `134–139` · **Dekorátor:** ř. 133 · **Původní název:** `test_r1_2_vlastni_cil_bez_mezinarodniho_tir_bez_sipky_2026_10_06`

**Příprava:** Parametr `locale`. Vlastní cíl 3,6–9,0 mmol/l s TIR za cílem 60 % (konstanta `VLASTNI`), bez `tir_std_pct` a s `prev_tir` 75; karta z [`_karta_tir`](#symbol-06b3775881581d73) nad [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Karta TIR nemá žádný řádek šipky a neobsahuje `vs předchozí` ani `vs previous`.

**Meze:** Podle docstringu jde o pravidlo DK11 (neznámé není „beze změny“, proto ani `→`). Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-af876c544b1897a6"></a>
#### 5. Standardní cíl: šipka zůstává, v p. b. a se základem (česky)

**ID:** `SYMBOL-af876c544b1897a6` · **Funkce:** `144–149` · **Původní název:** `test_r1_2_standard_sipka_dal_v_pb_cs_2026_10_06`

**Příprava:** Standardní cíl 3,9–10,0 mmol/l (konstanta `STANDARD`) s TIR 80 %, `tir_std` 80 a `prev_tir` 75, česky; řádek z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a) nad [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek celý odpovídá vzoru `↑ +5,0` + mezery + `p. b. vs předchozí kalendářní měsíc` a neobsahuje `mezinarodni`.

**Meze:** Jen tento jeden rozdíl. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-b5ef7436c78e97cf"></a>
#### 6. Standardní cíl: šipka v pp a se základem (anglicky)

**ID:** `SYMBOL-b5ef7436c78e97cf` · **Funkce:** `152–159` · **Původní název:** `test_r1_2_standard_sipka_dal_v_pp_en_2026_10_06`

**Příprava:** Totéž anglicky; karta z [`_karta_tir`](#symbol-06b3775881581d73), řádek z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a), render z [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek celý odpovídá vzoru `↑ +5.0` + mezery + `pp vs previous calendar month`, neobsahuje `international` a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad kartou TIR je prázdný.

**Meze:** Jen tento jeden rozdíl. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-185e7de2638603ac"></a>
#### 7. Standardní cíl bez `tir_std_pct`: šipka zůstává

**ID:** `SYMBOL-185e7de2638603ac` · **Funkce:** `162–167` · **Původní název:** `test_r1_2_standard_bez_tir_std_pct_sipka_zustava_2026_10_06`

**Příprava:** Standardní cíl 3,9–10,0 mmol/l (konstanta `STANDARD`) s TIR 80 %, bez `tir_std_pct` a s `prev_tir` 75, česky; řádek z [`_sipka_tir`](#symbol-40d9cf83f3c37d8a) nad [`_render`](#symbol-38f5f66ad38ee046).

**Požadovaný assert contract:** Řádek šipky existuje a začíná `↑ +5`.

**Meze:** Docstring případu ho označuje jako pojistku, která na starší verzi neselhává; docstring modulu přitom o každém testu píše „dnes spadne“. Jde o rozpor dvou komentářů, kód testu se tím nemění. Jednotku ani základ srovnání tento případ nekontroluje. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-7a3e2334d381654f"></a>
#### 8. GMI, CV a TDD mají základ „předchozí kalendářní měsíc“

**ID:** `SYMBOL-7a3e2334d381654f` · **Funkce:** `174–193` · **Dekorátor:** ř. 172–173 · **Původní název:** `test_r1_2_gmi_cv_tdd_zaklad_kalendarni_mesic_2026_10_06`

**Příprava:** Parametry `nastaveni` (`vlastni` s `tir_std` 72, `standard` s TIR a `tir_std` 80) a `locale`; `prev_tir` 75; HTML z [`_render`](#symbol-38f5f66ad38ee046). Karty se hledají podle popisků `GMI (`, `Variabilita (CV)` nebo `(CV)` a `Celková denní dávka` nebo `daily`.

**Požadovaný assert contract:** U každé ze tří karet je právě jeden řádek šipky; končí mezerou a textem `vs předchozí kalendářní měsíc` (EN `vs previous calendar month`) a neobsahuje `mezinarodni` ani `international`. Celé HTML neobsahuje `vs předchozí měsíc`, anglické ani `vs previous month`.

**Meze:** Hodnoty šipek GMI, CV a TDD ani jejich směr test nekontroluje; kartu vymezuje podle začátku další karty, jinak 4 000 znaků. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-2-sipka-tir-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_2_sipka_tir_2026_10_06.py` · **Umístění:** `1–193` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.2 (6. 10. 2026), nálezy N-1 a DO-15, zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` (nečteno); čísla, prahy, barvy a `export_report` beze změny. Importuje `re`, `datetime`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `_czech_hits`. Konstanty `UTC`, `_KARTA_TIR`, `_RADEK_SIPKY` (regulární výrazy karty TIR a řádku šipky), `VLASTNI` a `STANDARD` nemají vlastní identitu.

<a id="symbol-f640829f55c78d7e"></a>
#### `_mesic`

**ID:** `SYMBOL-f640829f55c78d7e` · **Umístění:** `35–38` · **Role:** pomocná definice

Vstupy: popisek měsíce a TIR. Vrátí slovník měsíce trendu s daty, TIR, GMI 7,4, CV 30,0, průměrnou glykémií 8,0, TDD 60,0, jednou hypoglykémií a pokrytím 95,0 %. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-38f5f66ad38ee046).

<a id="symbol-9df7a016d929ff54"></a>
#### `_blok`

**ID:** `SYMBOL-9df7a016d929ff54` · **Umístění:** `41–44` · **Role:** pomocná definice

Vstup: TIR. Vrátí statistiku bloku dne s TIR, TBR1 1,0 %, TBR2 0,0 %, TAR1 doplňkem do 99 %, průměrem 8,0, 500 čteními, podílem pod cílem 1,0 % a minimem 4,2. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používá ho helper [`_render`](#symbol-38f5f66ad38ee046).

<a id="symbol-38f5f66ad38ee046"></a>
#### `_render`

**ID:** `SYMBOL-38f5f66ad38ee046` · **Umístění:** `47–75` · **Role:** pomocná definice

Vstupy jen jménem: meze cíle, TIR za cílem, mezinárodní TIR období (nebo `None`), mezinárodní TIR předchozího měsíce a jazyk (výchozí `cs`). Sestaví `advanced` s profilem, třemi bloky dne z [`_blok`](#symbol-9df7a016d929ff54) a trendem tří měsíců 2026-08 až 2026-10 z [`_mesic`](#symbol-f640829f55c78d7e) (měřítko 3,9–10,0); `tir_std_pct` doplní jen pro hodnotu jinou než `None`. Odpověď [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) má 14 dní, časy z aktuálního času a CGM s TIR a TBR1 1,0 %; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá všech 8 případů modulu.

<a id="symbol-06b3775881581d73"></a>
#### `_karta_tir`

**ID:** `SYMBOL-06b3775881581d73` · **Umístění:** `83–87` · **Role:** pomocná definice

Vstup: HTML. Najde kartu TIR podle `_KARTA_TIR` (jinak selže assert „karta TIR nenalezena“) a vrátí úsek HTML do začátku další karty. Když další karta není, `find` vrátí −1 a úsek skončí před posledním znakem HTML. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 3, 4, 6); dále helper [`_sipka_tir`](#symbol-40d9cf83f3c37d8a).

<a id="symbol-40d9cf83f3c37d8a"></a>
#### `_sipka_tir`

**ID:** `SYMBOL-40d9cf83f3c37d8a` · **Umístění:** `90–93` · **Role:** pomocná definice

Vstup: HTML. V kartě z [`_karta_tir`](#symbol-06b3775881581d73) najde řádky šipky podle `_RADEK_SIPKY`; požaduje nejvýš jeden a vrátí jeho text, nebo `None`. Podle výskytu jména ve zdroji ho používá 6 z 8 případů modulu (č. 1, 2, 3, 5, 6, 7).

## Modul 3: `test_r1_3_vety_pri_nalezu_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_3_vety_pri_nalezu_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.3: věty „probrat s lékařem“ a hypotézy jen při skutečném nálezu (DO-6 stravovací okno, DO-7 pracovní dny proti víkendu, pevné věty v popisech). Věty u skutečných nálezů mají zůstat. Render bez databáze nad modelová data modulu 10 (modul importovaný jako `s`): helper [`_render`](#symbol-bbeb98c3f5da8912) vezme kopii [`_model`](#symbol-2777eb56c97d1ba1), volitelně ji upraví vnořenou funkcí `_u` případu a renderuje ji přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Úseky vyřízne [`_ew`](#symbol-11ea5493cc93c921) (stravovací okno) a [`_ww`](#symbol-d35e02d5b8774f78) (pracovní dny a víkend). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-4bb317eddcfa73c4"></a>
#### 1. Stravovací okno bez nálezu nemá „probrat s lékařem“

**ID:** `SYMBOL-4bb317eddcfa73c4` · **Funkce:** `45–46` · **Dekorátor:** ř. 44 · **Původní název:** `test_r1_3_stravovaci_okno_bez_nalezu_bez_probrat_2026_10_06`

**Příprava:** Parametr `locale` (`cs`, `en`); úsek z [`_ew`](#symbol-11ea5493cc93c921) nad [`_render`](#symbol-bbeb98c3f5da8912) modelu `standard` (korelace pozdního jídla 0,05, bez nocí s hyperglykémií po pozdním jídle).

**Požadovaný assert contract:** Regulární výraz `_PROBRAT` (bez ohledu na velikost písmen): `probrat s lekarem`, `s lekarem probrat` nebo `discuss` a do 80 znaků bez tečky `clinician`. V úseku stravovacího okna se nenajde.

**Meze:** Kontroluje jen tento úsek. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-7a706232e4d691d4"></a>
#### 2. Box D8-6 ve stravovacím okně větu „probrat“ má

**ID:** `SYMBOL-7a706232e4d691d4` · **Funkce:** `50–56` · **Dekorátor:** ř. 49 · **Původní název:** `test_r1_3_stravovaci_okno_box_d86_ma_probrat_2026_10_06`

**Příprava:** Parametr `locale`; vnořená [`test_r1_3_stravovaci_okno_box_d86_ma_probrat_2026_10_06._u`](#symbol-de007ca8ef02e911) nastaví čtyři dny s pozdním jídlem a podíl nocí s hyperglykémií 75,0 %; úsek z [`_ew`](#symbol-11ea5493cc93c921) nad [`_render`](#symbol-bbeb98c3f5da8912).

**Požadovaný assert contract:** Úsek obsahuje `Pozdni jidlo a nocni hyperglykemii probrat s lekarem` (EN `Discuss late meals and overnight hyperglycaemia with the clinician`).

**Meze:** Práh pro zobrazení boxu D8-6 test nečte; dokládá jen tento vstup. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-a535173023ef9405"></a>
#### 3. Souvislost pozdního jídla s nocí větu „probrat“ má

**ID:** `SYMBOL-a535173023ef9405` · **Funkce:** `60–65` · **Dekorátor:** ř. 59 · **Zmrazený rozsah (historie):** `60–63` · **Původní název:** `test_r1_3_stravovaci_okno_souvislost_ma_probrat_2026_10_06`

**Příprava:** Parametr `locale`; vnořená [`test_r1_3_stravovaci_okno_souvislost_ma_probrat_2026_10_06._u`](#symbol-34406b93415884f9) nastaví korelaci noční glykémie s pozdním jídlem r 0,85; úsek z [`_ew`](#symbol-11ea5493cc93c921) nad [`_render`](#symbol-bbeb98c3f5da8912).

**Požadovaný assert contract:** Regulární výraz `_PROBRAT` (bez ohledu na velikost písmen): `probrat s lekarem`, `s lekarem probrat` nebo `discuss` a do 80 znaků bez tečky `clinician`. V úseku se najde.

**Meze:** Podle komentáře (RUN8 B4, 5. 11. 2026) je souvislost 95% interval mimo nulu a r 0,55 při 14 dnech by byla „zatím nejisté“; interval ani sílu test nepočítá. Počet dní zůstává z modelu (14). Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md), [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-afc98d8bb930e992"></a>
#### 4. Malý rozdíl víkendu: „beze změny“ a bez hypotézy

**ID:** `SYMBOL-afc98d8bb930e992` · **Funkce:** `71–83` · **Dekorátor:** ř. 70 · **Zmrazený rozsah (historie):** `69–81` · **Původní název:** `test_r1_3_vikend_rozdil_pod_prahem_beze_zmeny_2026_10_06`

**Příprava:** Parametr `locale`; vnořená [`test_r1_3_vikend_rozdil_pod_prahem_beze_zmeny_2026_10_06._u`](#symbol-cce72f0e9776b31a) nastaví rozdíl TIR 0,04 a glykémie −0,03; úsek z [`_ww`](#symbol-d35e02d5b8774f78) nad [`_render`](#symbol-bbeb98c3f5da8912).

**Požadovaný assert contract:** Česky úsek obsahuje `Vikendovy TIR je beze zmeny oproti pracovnim dnum.` a `Prumerna glykemie o vikendu beze zmeny.` a nemá `o 0,0` ani `o 0.0`; anglicky `Weekend TIR is unchanged compared with weekdays.` a `Mean weekend glucose unchanged.` a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný. Výraz `naznac`, `indicat`, `Velky rozdil` ani `large difference` (bez ohledu na velikost písmen) v úseku není.

**Meze:** Práh „beze změny“ test nečte; dokládá jen tento vstup. Vazba: [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md).

<a id="symbol-14aa0a5ade4baf53"></a>
#### 5. Rozdíl víkendu nad prahem v p. b. a bez hypotézy

**ID:** `SYMBOL-14aa0a5ade4baf53` · **Funkce:** `87–99` · **Dekorátor:** ř. 86 · **Zmrazený rozsah (historie):** `85–97` · **Původní název:** `test_r1_3_vikend_rozdil_nad_prahem_v_pb_2026_10_06`

**Příprava:** Parametr `locale`; vnořená [`test_r1_3_vikend_rozdil_nad_prahem_v_pb_2026_10_06._u`](#symbol-1abd962c6571f806) nastaví rozdíl TIR −3,2 a glykémie 0,6; úsek z [`_ww`](#symbol-d35e02d5b8774f78) nad [`_render`](#symbol-bbeb98c3f5da8912).

**Požadovaný assert contract:** Česky úsek obsahuje `Vikendovy TIR je nizsi o 3,2 p. b. oproti pracovnim dnum.` a `Prumerna glykemie o vikendu vyssi o 0,6 mmol/L.`; anglicky `Weekend TIR is lower by 3.2 pp compared with weekdays.` a `Mean weekend glucose higher by 0.6 mmol/L.` a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný. Výraz `naznac`, `indicat`, `Velky rozdil` ani `large difference` (bez ohledu na velikost písmen) v úseku není. `3.2%` ani `3,2%` v úseku není.

**Meze:** Jen tento jeden rozdíl. Vazba: [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md).

<a id="symbol-e32459a41568c299"></a>
#### 6. Pevné věty „probrat s lékařem“ z popisů zmizely

**ID:** `SYMBOL-e32459a41568c299` · **Funkce:** `119–132` · **Dekorátor:** ř. 118 · **Zmrazený rozsah (historie):** `117–130` · **Původní název:** `test_r1_3_pevne_vety_z_popisu_pryc_2026_10_06`

**Příprava:** Parametr `locale`; HTML z [`_render`](#symbol-bbeb98c3f5da8912), text přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7). Seznamy `_PEVNE_CZ` a `_PEVNE_EN` mají po čtyřech větách (načasování k jídlu, rozdíly u pera, léčba hypa bez dat, „velký rozdíl může naznačovat“).

**Požadovaný assert contract:** Žádná věta seznamu v textu není. Text obsahuje `min pred jidlem` (EN `min before the meal`), tedy sekci D8-4, a za ní nenásleduje `[] .` s větou o načasování k jídlu. Popis `Bolusovy inzulin podavany k jidlu nebo jako korekce hyperglykemie.` (EN `Bolus insulin given with meals or as a correction of hyperglycaemia.`) zůstal.

**Meze:** Kontroluje jen model `standard`. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-1104cef5a275677b"></a>
#### 7. Věty u skutečných nálezů zůstávají

**ID:** `SYMBOL-1104cef5a275677b` · **Funkce:** `136–141` · **Dekorátor:** ř. 135 · **Zmrazený rozsah (historie):** `134–139` · **Původní název:** `test_r1_3_vety_u_nalezu_zustavaji_2026_10_06`

**Příprava:** Parametr `locale`; text modelu `standard` z [`_render`](#symbol-bbeb98c3f5da8912) přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Text obsahuje `Tuto cast dne probrat s lekarem` (EN `Discuss this part of the day with the clinician`).

**Meze:** Podle docstringu jde o bloky dne nad cílem v modelu; ke kterému bloku věta patří, test neověřuje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-fbd0400700ef2c8b"></a>
#### 8. Počet vět „probrat“ v modelovém renderu klesl

**ID:** `SYMBOL-fbd0400700ef2c8b` · **Funkce:** `146–149` · **Dekorátor:** ř. 144–145 · **Zmrazený rozsah (historie):** `144–147` · **Původní název:** `test_r1_3_pocet_probrat_klesl_2026_10_06`

**Příprava:** Parametry `nastaveni` (tři nastavení z `s.NASTAVENI`) a `locale`; text z [`_render`](#symbol-bbeb98c3f5da8912) přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Počet shod `_PROBRAT` je nejvýš 12 česky a nejvýš 16 anglicky.

**Meze:** Docstring uvádí dřívější stav 17 a 21; test kontroluje jen horní mez. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-3ec8f11e54bb6cd1"></a>
#### 9. Anglické úseky s nálezy jsou bez češtiny

**ID:** `SYMBOL-3ec8f11e54bb6cd1` · **Funkce:** `152–157` · **Zmrazený rozsah (historie):** `150–155` · **Původní název:** `test_r1_3_en_bez_cestiny_2026_10_06`

**Příprava:** Vnořená [`test_r1_3_en_bez_cestiny_2026_10_06._u`](#symbol-9ed15de38f82ea72) nastaví box D8-6 (čtyři dny, 75,0 %) a rozdíl víkendu (TIR 3,2, glykémie −0,6); anglické úseky z [`_ww`](#symbol-d35e02d5b8774f78) a [`_ew`](#symbol-11ea5493cc93c921) nad [`_render`](#symbol-bbeb98c3f5da8912).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad spojenými úseky je prázdný.

**Meze:** Jen anglicky. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-3-vety-pri-nalezu-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_3_vety_pri_nalezu_2026_10_06.py` · **Umístění:** `1–157` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.3 (6. 10. 2026), nálezy DO-6 a DO-7, zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` (nečteno). Importuje `re`, `pytest`, `routers.report_html` jako `rh`, modul 10 jako `s` a `_czech_hits`. Konstanty `LOCALES`, `_PROBRAT`, `_PEVNE_CZ` a `_PEVNE_EN` nemají vlastní identitu.

<a id="symbol-bbeb98c3f5da8912"></a>
#### `_render`

**ID:** `SYMBOL-bbeb98c3f5da8912` · **Umístění:** `26–31` · **Role:** pomocná definice

Vstupy: jazyk, volitelná funkce úprav a název nastavení (výchozí `standard`). Vezme hlubokou kopii [`_model`](#symbol-2777eb56c97d1ba1), na její `advanced` zavolá funkci úprav a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá všech 9 případů modulu.

<a id="symbol-11ea5493cc93c921"></a>
#### `_ew`

**ID:** `SYMBOL-11ea5493cc93c921` · **Umístění:** `34–35` · **Role:** pomocná definice

Vstup: HTML. Vrátí [`_fold`](#symbol-9ee2d0fb5539ddc7)([`_txt`](#symbol-897b31ab0f5be7a4)([`_podsekce`](#symbol-19ce32b05b376dba)(…))) pro podsekci s kotvou grafu `ewChart` (stravovací okno). Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 1, 2, 3, 9).

<a id="symbol-d35e02d5b8774f78"></a>
#### `_ww`

**ID:** `SYMBOL-d35e02d5b8774f78` · **Umístění:** `38–39` · **Role:** pomocná definice

Vstup: HTML. Totéž pro podsekci s entitou `&#128188;` (pracovní dny a víkend) přes [`_podsekce`](#symbol-19ce32b05b376dba), [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7). Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 4, 5, 9).

<a id="symbol-de007ca8ef02e911"></a>
#### `test_r1_3_stravovaci_okno_box_d86_ma_probrat_2026_10_06._u` (vnořená funkce)

**ID:** `SYMBOL-de007ca8ef02e911` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [případ 3.2 `test_r1_3_stravovaci_okno_box_d86_ma_probrat_2026_10_06`](#symbol-7a706232e4d691d4)

Úprava `advanced`: v `eating_window` nastaví `late_eating_days` 4 a `late_meal_night_hyper_pct_d86` 75,0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 2) na ř. 53.

<a id="symbol-34406b93415884f9"></a>
#### `test_r1_3_stravovaci_okno_souvislost_ma_probrat_2026_10_06._u` (vnořená funkce)

**ID:** `SYMBOL-34406b93415884f9` · **Umístění:** `63–64` · **Zmrazený rozsah (historie):** `61–62` · **Role:** pomocná definice · **Vlastník:** [případ 3.3 `test_r1_3_stravovaci_okno_souvislost_ma_probrat_2026_10_06`](#symbol-a535173023ef9405)

Úprava `advanced`: v `eating_window` nastaví `night_cgm_correlation_r` 0,85. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 65.

<a id="symbol-cce72f0e9776b31a"></a>
#### `test_r1_3_vikend_rozdil_pod_prahem_beze_zmeny_2026_10_06._u` (vnořená funkce)

**ID:** `SYMBOL-cce72f0e9776b31a` · **Umístění:** `72–73` · **Zmrazený rozsah (historie):** `70–71` · **Role:** pomocná definice · **Vlastník:** [případ 3.4 `test_r1_3_vikend_rozdil_pod_prahem_beze_zmeny_2026_10_06`](#symbol-afc98d8bb930e992)

Úprava `advanced`: `weekday_weekend_diff` nahradí rozdílem TIR 0,04 a glykémie −0,03. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 74.

<a id="symbol-1abd962c6571f806"></a>
#### `test_r1_3_vikend_rozdil_nad_prahem_v_pb_2026_10_06._u` (vnořená funkce)

**ID:** `SYMBOL-1abd962c6571f806` · **Umístění:** `88–89` · **Zmrazený rozsah (historie):** `86–87` · **Role:** pomocná definice · **Vlastník:** [případ 3.5 `test_r1_3_vikend_rozdil_nad_prahem_v_pb_2026_10_06`](#symbol-14aa0a5ade4baf53)

Úprava `advanced`: `weekday_weekend_diff` nahradí rozdílem TIR −3,2 a glykémie 0,6. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 90.

<a id="symbol-9ed15de38f82ea72"></a>
#### `test_r1_3_en_bez_cestiny_2026_10_06._u` (vnořená funkce)

**ID:** `SYMBOL-9ed15de38f82ea72` · **Umístění:** `153–155` · **Zmrazený rozsah (historie):** `151–153` · **Role:** pomocná definice · **Vlastník:** [případ 3.9 `test_r1_3_en_bez_cestiny_2026_10_06`](#symbol-3ec8f11e54bb6cd1)

Úprava `advanced`: v `eating_window` čtyři dny s pozdním jídlem a podíl 75,0 %, `weekday_weekend_diff` s rozdílem TIR 3,2 a glykémie −0,6. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 9) na ř. 156.

## Modul 4: `test_r1_4_korelace_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_4_korelace_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.4: korelace spánek × ranní glykémie (DO-4) a kroky × glykémie (DO-5) se popisují jedním pravidlem 95% intervalu. Věta o směru má být jen tehdy, když interval neprochází nulou; popisek „souvislost (r)“ nahrazuje „Pearsonův r“. Interval a síla mají podle docstringu pocházet z [`interval_korelace`](../backend/report-souvislosti.md#symbol-1512ecf72eb48a74) a [`sila_korelace`](../backend/report-souvislosti.md#symbol-78f387d8560de5f7) (výpočet r ani prahy se nemění). Render bez databáze nad modelová data modulu 10 (modul importovaný jako `s`): [`_render`](#symbol-5961a4fec4bf1975) vezme kopii [`_model`](#symbol-2777eb56c97d1ba1) `standard` (spánek r −0,45 a n 15, kroky r 0,12 a n 14) a volitelně přepíše r a n. Sekce vyřízne [`_spanek`](#symbol-1fef1e8dfc52f815) a [`_kroky`](#symbol-abaab5c5dabeaea3), čísla formátuje [`_cislo`](#symbol-e7de981d380f381f). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-272abed01b85a83b"></a>
#### 1. Interval a síla v rendereru = funkce exportu

**ID:** `SYMBOL-272abed01b85a83b` · **Funkce:** `70–74` · **Dekorátor:** ř. 69 · **Původní název:** `test_interval_a_sila_z_export_report_2026_10_06`

**Příprava:** Parametry `r,n`: (−0,45; 15), (0,12; 14), (−0,9; 15), (0,8; 30) a (0,0; 10). Volá [`korelace_z_r_n_r14`](../backend/report-souvislosti.md#symbol-c7933c72052f5a08), [`interval_korelace`](../backend/report-souvislosti.md#symbol-1512ecf72eb48a74) a [`sila_korelace`](../backend/report-souvislosti.md#symbol-78f387d8560de5f7).

**Požadovaný assert contract:** `ci_low` a `ci_high` z rendereru se rovnají mezím z `interval_korelace` a `sila` se rovná výsledku `sila_korelace` pro tytéž meze.

**Meze:** Hodnoty mezí ani síly test nevypisuje; dokládá jen shodu obou cest. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-6cb55f79eeac0e48"></a>
#### 2. Bez r není výsledek, při n 3 není interval

**ID:** `SYMBOL-6cb55f79eeac0e48` · **Funkce:** `77–80` · **Původní název:** `test_bez_r_vraci_none_a_n_do_3_bez_intervalu_2026_10_06`

**Příprava:** [`korelace_z_r_n_r14`](../backend/report-souvislosti.md#symbol-c7933c72052f5a08) s `r` `None` a n 15 a s r −0,9 a n 3.

**Požadovaný assert contract:** Bez r vrátí `None`; při n 3 je `ci_low` `None` a `sila` je `zatim_nejiste`.

**Meze:** Mez n, od které interval vzniká, test neurčuje; dokládá jen n 3. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-a8c062631a1ec761"></a>
#### 3. Spánek: interval přes nulu, bez věty o směru

**ID:** `SYMBOL-a8c062631a1ec761` · **Funkce:** `86–95` · **Dekorátor:** ř. 85 · **Původní název:** `test_spanek_nejiste_bez_vety_o_smeru_2026_10_06`

**Příprava:** Parametr `locale`; sekce spánku z [`_spanek`](#symbol-1fef1e8dfc52f815) nad [`_render`](#symbol-5961a4fec4bf1975) bez úprav (r −0,45, n 15); meze z [`interval_korelace`](../backend/report-souvislosti.md#symbol-1512ecf72eb48a74), formát z [`_cislo`](#symbol-e7de981d380f381f).

**Požadovaný assert contract:** Věty o směru `_SMER_SPANEK` (česky „Ve dnech s delším spánkem bývá ranní glykemie ve vašich datech nižší / vyšší“, anglicky obdobně) v sekci nejsou. Sekce obsahuje `souvislost (r) -0,45 (95% interval` + dolní mez `; ` horní mez `), n = 15` (anglicky `association (r)` s tečkou) a `zatím nejisté` (EN `still uncertain`).

**Meze:** Docstring uvádí interval −0,78 až +0,08; test meze přebírá z exportu a nevypisuje je. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-4cc7dd75e6742de1"></a>
#### 4. Spánek: jistá souvislost má směr a sílu

**ID:** `SYMBOL-4cc7dd75e6742de1` · **Funkce:** `100–107` · **Dekorátor:** ř. 98–99 · **Původní název:** `test_spanek_jiste_sila_a_smer_2026_10_06`

**Příprava:** Parametry `locale` a `r,i`: (−0,9; 0) a (0,9; 1), n 15; síla z [`korelace_z_r_n_r14`](../backend/report-souvislosti.md#symbol-c7933c72052f5a08); sekce z [`_spanek`](#symbol-1fef1e8dfc52f815) nad [`_render`](#symbol-5961a4fec4bf1975) s upraveným spánkem.

**Požadovaný assert contract:** Síla není `zatim_nejiste`; věta o směru s indexem `i` (0 nižší, 1 vyšší) v sekci je a opačná ne; sekce obsahuje `— ` a název síly (`slaba`, `stredni`, `silna`, anglicky `weak`, `moderate`, `strong`) a neobsahuje `zatím nejisté`.

**Meze:** Kterou sílu tyto vstupy dají, test neurčuje. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-7ac08cbf9b95c88b"></a>
#### 5. Spánek: popisek „souvislost (r)“ a anglicky bez „noci“

**ID:** `SYMBOL-7ac08cbf9b95c88b` · **Funkce:** `111–120` · **Dekorátor:** ř. 110 · **Původní název:** `test_spanek_popisek_souvislost_r_a_en_bez_noci_2026_10_06`

**Příprava:** Parametr `locale`; HTML z [`_render`](#symbol-5961a4fec4bf1975), sekce z [`_spanek`](#symbol-1fef1e8dfc52f815).

**Požadovaný assert contract:** Sekce obsahuje `souvislost (r), 15 ` (EN `association (r), 15 `) a neobsahuje `Pearson`. Anglicky navíc nemá `noci`, má `15 nights with data` a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad celým HTML je prázdný.

**Meze:** Jen model `standard`. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-a473ba240f79dca9"></a>
#### 6. Kroky: „zatím nejisté“ místo „bez významné korelace“

**ID:** `SYMBOL-a473ba240f79dca9` · **Funkce:** `126–137` · **Dekorátor:** ř. 125 · **Původní název:** `test_kroky_nejiste_misto_bez_vyznamne_korelace_2026_10_06`

**Příprava:** Parametr `locale`; sekce kroků z [`_kroky`](#symbol-abaab5c5dabeaea3) nad [`_render`](#symbol-5961a4fec4bf1975) bez úprav (r 0,12, n 14); meze z [`interval_korelace`](../backend/report-souvislosti.md#symbol-1512ecf72eb48a74), formát z [`_cislo`](#symbol-e7de981d380f381f).

**Požadovaný assert contract:** Sekce nemá `Bez významné korelace` ani `No meaningful correlation`; obsahuje `souvislost (r) +0,12 (95% interval` + meze `), n = 14` (EN s tečkou), `zatím nejisté` a `souvislost (r), 14 `; Věty o směru `_SMER_KROKY` („Ve dnech s více kroky bývá glykemie ve vašich datech nižší / vyšší“, anglicky obdobně) ani `Pearson` v ní nejsou.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-58bf11856e6fa1ec"></a>
#### 7. Kroky: směr jen při intervalu mimo nulu

**ID:** `SYMBOL-58bf11856e6fa1ec` · **Funkce:** `142–154` · **Dekorátor:** ř. 140–141 · **Původní název:** `test_kroky_smer_jen_mimo_nulu_2026_10_06`

**Příprava:** Parametry `locale` a `r,n,i`: (−0,5; 10; bez indexu), (−0,8; 30; 0) a (0,8; 30; 1); síla z [`korelace_z_r_n_r14`](../backend/report-souvislosti.md#symbol-c7933c72052f5a08); sekce z [`_kroky`](#symbol-abaab5c5dabeaea3) nad [`_render`](#symbol-5961a4fec4bf1975) s upravenými kroky.

**Požadovaný assert contract:** Bez indexu: síla je `zatim_nejiste`, žádná věta o směru kroků v sekci není a `zatím nejisté` ano. S indexem: síla není `zatim_nejiste`, věta o směru s indexem `i` je, opačná ne, a sekce obsahuje `— ` a název síly.

**Meze:** Docstring uvádí dřívější pravidlo |r| nad 0,3; test ho nekontroluje. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-d60a97962866db60"></a>
#### 8. Anglický render korelací je bez češtiny a desetinných čárek

**ID:** `SYMBOL-d60a97962866db60` · **Funkce:** `158–164` · **Dekorátor:** ř. 157 · **Původní název:** `test_en_bez_cestiny_a_carek_ve_vsech_variantach_2026_10_06`

**Příprava:** Parametr `locale`; `_carky` se importuje z `tests.test_d8_9_en_tecka_cache_2026_10_06` ([`_carky`](backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md#symbol-7e60c29e3e864631)). Dvě varianty (spánek −0,45/15 s kroky 0,12/14 a spánek −0,9/15 s kroky 0,8/30) přes [`_render`](#symbol-5961a4fec4bf1975).

**Požadovaný assert contract:** Anglicky jsou [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) i `_carky` u obou variant prázdné.

**Meze:** Pro `locale` `cs` případ jen renderuje a nic nekontroluje; dokládá nanejvýš, že render neskončí výjimkou. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-5a232b1444de2877"></a>
#### 9. Klíče R-1.4 v obou katalozích

**ID:** `SYMBOL-5a232b1444de2877` · **Funkce:** `169–178` · **Původní název:** `test_klice_r1_4_cs_en_2026_10_06`

**Příprava:** Katalogy `locales.cs` a `locales.en` importované uvnitř případu.

**Požadovaný assert contract:** Klíč `report.r1.souvislost_r` má česky přesně `souvislost (r)` a anglicky `association (r)`. Sedm klíčů vět o směru, jednotkách a síle (`report.d6.spanek_nizsi`, `report.d6.spanek_vyssi`, dva klíče `report.p3b.more_steps_…`, `report.p3b.nights_data`, `report.p3b.days_data` a `report.b25.zatim_nejiste`) je v obou katalozích.

**Meze:** Znění těchto sedmi klíčů test nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-4-korelace-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_4_korelace_2026_10_06.py` · **Umístění:** `1–178` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.4 (6. 10. 2026), nálezy DO-4 a DO-5, zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` (nečteno). Importuje `pytest`, `routers.report_html` jako `rh`, `routers.export_report` jako `er`, modul 10 jako `s` a `_czech_hits`. Konstanty `LOCALES`, `_SMER_SPANEK`, `_SMER_KROKY`, `_NEJISTE`, `_SOUVISLOST` a `_SILA` nemají vlastní identitu; podle komentáře report vyká („ve vasich datech“, R2-d).

<a id="symbol-5961a4fec4bf1975"></a>
#### `_render`

**ID:** `SYMBOL-5961a4fec4bf1975` · **Umístění:** `44–51` · **Role:** pomocná definice

Vstupy: jazyk a jménem volitelné dvojice (r, n) pro spánek a kroky. Vezme hlubokou kopii [`_model`](#symbol-2777eb56c97d1ba1) `standard`; spánku přepíše `r`, `n` a `nights_with_data`, krokům `r` a `n`; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 6 z 9 případů modulu (č. 3, 4, 5, 6, 7, 8).

<a id="symbol-1fef1e8dfc52f815"></a>
#### `_spanek`

**ID:** `SYMBOL-1fef1e8dfc52f815` · **Umístění:** `54–55` · **Role:** pomocná definice

Vstup: HTML. Vrátí [`_txt`](#symbol-897b31ab0f5be7a4)([`_sekce`](#symbol-74ac48c3607fb768)(…)) pro sekci s kotvou grafu `sleepChart` (bez odstranění diakritiky). Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 3, 4, 5).

<a id="symbol-abaab5c5dabeaea3"></a>
#### `_kroky`

**ID:** `SYMBOL-abaab5c5dabeaea3` · **Umístění:** `58–59` · **Role:** pomocná definice

Vstup: HTML. Totéž pro sekci s kotvou grafu `activityChart` přes [`_sekce`](#symbol-74ac48c3607fb768) a [`_txt`](#symbol-897b31ab0f5be7a4). Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 6, 7).

<a id="symbol-e7de981d380f381f"></a>
#### `_cislo`

**ID:** `SYMBOL-e7de981d380f381f` · **Umístění:** `62–64` · **Role:** pomocná definice

Vstupy: číslo a jazyk. Vrátí číslo se znaménkem a dvěma desetinnými místy, česky s desetinnou čárkou. Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 3, 6).

## Modul 5: `test_r1_5_nazvy_hranice_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_5_nazvy_hranice_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.5: jen texty názvů a hranic (DO-8 legenda denních profilů, DO-9 „nad cílem pacienta“ při horní mezi jiné než 10,0, DO-10 smazaný box o anaerobní zátěži, DO-13 „Návrhy kalkulačky“ a „Body k diskusi s lékařem“, DO-14 „Denní skóre zátěže (Garmin)“, N-11 fáze spánku); barvy čar, pásem a rámečků se nemají měnit. Render bez databáze nad modelová data modulu 10 (modul importovaný jako `san`): [`_render`](#symbol-f17cdfc79ede3303) přidá jeden denní profil, denní skóre a fáze spánku a výsledek ukládá do mezipaměti `_CACHE`. Text pro porovnání skládá [`_t`](#symbol-85fd7b126313cbc1), legendu vyřízne [`_legenda_dp`](#symbol-f06eae75522b4577), čísla formátuje [`_cislo`](#symbol-ebe69c7c5713639c). Štítek interního ukazatele se importuje jako `INTERNI_STITEK` ze `services.report_zdroje` (nečteno). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-ae2212d971b189cb"></a>
#### 1. Legenda denních profilů při vlastním cíli bez názvů barev

**ID:** `SYMBOL-ae2212d971b189cb` · **Funkce:** `93–106` · **Dekorátor:** ř. 91–92 · **Původní název:** `test_r1_5_do8_vlastni_cil_legenda_bez_barev_2026_10_06`

**Příprava:** Parametry `nastaveni` (`vlastni_3_6`, `vlastni_4_4`; konstanta `VLASTNI`) a `locale` (`san.LOCALES`); legenda z [`_legenda_dp`](#symbol-f06eae75522b4577) nad [`_render`](#symbol-f17cdfc79ede3303), text přes [`_t`](#symbol-85fd7b126313cbc1), meze z `san.NASTAVENI`, formát z [`_cislo`](#symbol-ebe69c7c5713639c).

**Požadovaný assert contract:** Česky legenda obsahuje `hranice ciloveho rozmezi pacienta (dolni / horni):` a `Cilove rozmezi pacienta` s mezemi a `mmol/L` a nemá `VASEHO`, `(cervena)`, `(oranzova)` ani `Zelena zona`; anglicky obdobně `limits of the patient target range (lower / upper):`, `Patient target range` a bez `YOUR`, `(red)`, `(orange)` a `Green zone`. V obou jazycích obsahuje obě meze tučně, oddělené lomítkem s mezerami.

**Meze:** Barvy čar grafu tento případ nekontroluje (viz případ 3). Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-648e27e8ae20268f"></a>
#### 2. Legenda při standardním cíli s barvami

**ID:** `SYMBOL-648e27e8ae20268f` · **Funkce:** `110–119` · **Dekorátor:** ř. 109 · **Původní název:** `test_r1_5_do8_standard_pacienta_barvy_zustavaji_2026_10_06`

**Příprava:** Parametr `locale`; legenda modelu `standard` z [`_legenda_dp`](#symbol-f06eae75522b4577) nad [`_render`](#symbol-f17cdfc79ede3303), text přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** Česky legenda obsahuje větu o dolní mezi 3,9 (červená) a horní 10,0 mmol/L (oranžová) a `Zelena zona = cilove rozmezi 3,9-10,0 mmol/L` a nemá `VASEHO`; anglicky obsahuje `limits of the patient target range: lower` a `(red) and upper` a nemá `YOUR`.

**Meze:** Jen standardní cíl. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-f5e47ec4b26c32d2"></a>
#### 3. Barvy čar mřížky grafu beze změny

**ID:** `SYMBOL-f5e47ec4b26c32d2` · **Funkce:** `123–126` · **Dekorátor:** ř. 122 · **Původní název:** `test_r1_5_do8_barvy_car_grafu_beze_zmeny_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`; konstanta `VSECHNA`), česky; HTML z [`_render`](#symbol-f17cdfc79ede3303).

**Požadovaný assert contract:** HTML obsahuje dvojici barev `rgba(239,83,80,0.3)` a `rgba(251,140,0,0.2)` v zápisu podmíněného výrazu skriptu.

**Meze:** Jen textová přítomnost řetězce; vykreslení grafu se nekontroluje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-85fe51c8d4a2cc38"></a>
#### 4. Horní mez jiná než 10,0: „nad cílem pacienta“

**ID:** `SYMBOL-85fe51c8d4a2cc38` · **Funkce:** `133–148` · **Dekorátor:** ř. 131–132 · **Původní název:** `test_r1_5_do9_prah_mimo_10_nad_cilem_pacienta_2026_10_06`

**Příprava:** Parametry `nastaveni` (`vlastni_3_6`, `vlastni_4_4`; konstanta `VLASTNI`) a `locale` (`san.LOCALES`); text z [`_render`](#symbol-f17cdfc79ede3303) přes [`_t`](#symbol-85fd7b126313cbc1), horní mez z `san.NASTAVENI` přes [`_cislo`](#symbol-ebe69c7c5713639c).

**Požadovaný assert contract:** Česky text obsahuje `Vzorce nad cilem pacienta (> X; TAR clustering)` a `nad cilem pacienta (> X)` s horní mezí X a nemá `Hyperglykemicke vzorce`, `Post-cviceni hyperglykemie`, `Zadna post-cviceni hyperglykemie` ani `Opakovana hyperglykemie`; anglicky obdobně `Patterns above the patient target (> X; TAR clustering)` a bez čtyř anglických obdob.

**Meze:** Ke které sekci věty patří, test neurčuje; hledá v celém textu. Vazba: [CALC-REPORT-TAR-CLUSTERS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-7655b331b9e5a28c"></a>
#### 5. Vzorec opakovaného nadcílového úseku s pevným prahem 9,0

**ID:** `SYMBOL-7655b331b9e5a28c` · **Funkce:** `152–167` · **Dekorátor:** ř. 151 · **Původní název:** `test_r1_5_do9_hyper_repeat_pevny_prah_9_2026_10_06`

**Příprava:** Parametr `locale`; texty modelů `vlastni_3_6`, `vlastni_4_4` a `standard` z [`_render`](#symbol-f17cdfc79ede3303) přes [`_t`](#symbol-85fd7b126313cbc1), číslo 9,0 přes [`_cislo`](#symbol-ebe69c7c5713639c).

**Požadovaný assert contract:** Česky: u 3,6–9,0 je `Opakovane nad cilem pacienta (> 9,0)`, u 4,4–8,0 i u standardu `Opakovane prumer nad 9,0 mmol/L` a standard nemá `Opakovana hyperglykemie`. Anglicky: u 3,6–9,0 `Recurring above the patient target (> 9.0)`, u 4,4–8,0 `Recurring mean above 9.0 mmol/L` a standard nemá `Recurring hyperglycaemia`.

**Meze:** Podle docstringu má vzorec v exportu pevný práh 9,0 (export se zde nečetl). Anglicky test u standardu větu „mean above“ nekontroluje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-8872adf491aba332"></a>
#### 6. Horní mez 10,0: původní názvy

**ID:** `SYMBOL-8872adf491aba332` · **Funkce:** `171–179` · **Dekorátor:** ř. 170 · **Původní název:** `test_r1_5_do9_prah_10_beze_zmeny_2026_10_06`

**Příprava:** Parametr `locale`; text modelu `standard` z [`_render`](#symbol-f17cdfc79ede3303) přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** Česky text obsahuje `Hyperglykemicke vzorce (TAR clustering)` a `Post-cviceni hyperglykemie`, anglicky `Hyperglycaemic patterns (TAR clustering)` a `Post-exercise hyperglycaemia`; `nad cilem pacienta` ani `above the patient target` v něm nejsou.

**Meze:** Jen standardní cíl. Vazba: [CALC-REPORT-TAR-CLUSTERS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-edc4c90be9587533"></a>
#### 7. Prázdný stav po aktivitě jmenuje mez pacienta

**ID:** `SYMBOL-edc4c90be9587533` · **Funkce:** `182–194` · **Původní název:** `test_r1_5_do9_prazdny_stav_po_aktivite_2026_10_06`

**Příprava:** Importuje `_o13_ex` a `_o13_render` z `backend/tests/test_o1_barvy_2026_10_06.py` (modul bez přijaté reference těchto helperů, zde nečten). Data z `_o13_ex(0, 4)` s horní mezí `exercise_tar.tir_high` přepsanou na 9,0, render česky i anglicky; pro srovnání česky tatáž data bez přepsání meze.

**Požadovaný assert contract:** Při mezi 9,0 obsahuje HTML `&#10003; Po aktivitě žádné hodnoty nad cílem pacienta (&gt;&#160;9,0) detekovány (4 aktivních` (anglicky obdobně s `9.0` a `(4 `) a nemá `post-cviceni hyperglykemie` ani `post-exercise hyperglycaemia`. Při výchozí mezi obsahuje české HTML `&#10003; Žádná post-cvičení hyperglykemie detekována (4 aktivních dní hodnoceno).`.

**Meze:** Výchozí mez dat z `_o13_ex` se zde nečetla; podle docstringu je 10,0 (kotva O-1.3). Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-65381dc4d632f43f"></a>
#### 8. Box o anaerobní zátěži zmizel, citace zůstala

**ID:** `SYMBOL-65381dc4d632f43f` · **Funkce:** `201–210` · **Dekorátor:** ř. 199–200 · **Původní název:** `test_r1_5_do10_box_anaerobni_zatez_smazan_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`; konstanta `VSECHNA`) a `locale`; HTML z [`_render`](#symbol-f17cdfc79ede3303), text přes [`_t`](#symbol-85fd7b126313cbc1) malými písmeny.

**Požadovaný assert contract:** Text nemá žádnou z pěti frází (`ne kazde cviceni glykemii snizuje`, `bezna fyziologicka reakce`, `not every exercise lowers glucose`, `normal physiological response`, `adrenalin`). V HTML za nadpisem `&#127939; Post-cvičení TAR` (EN `&#127939; Post-exercise TAR`) následuje horní index s číslem citace.

**Meze:** Číslo citace ani její cíl (podle komentáře L4-27) test neověřuje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-91f24267917f75c4"></a>
#### 9. „Návrhy kalkulačky“ a „Body k diskusi s lékařem“

**ID:** `SYMBOL-91f24267917f75c4` · **Funkce:** `217–232` · **Dekorátor:** ř. 215–216 · **Původní název:** `test_r1_5_do13_navrhy_a_body_k_diskusi_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`; konstanta `VSECHNA`) a `locale`; HTML z [`_render`](#symbol-f17cdfc79ede3303), text přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** Česky HTML obsahuje dlaždici s popiskem `Návrhy kalkulačky`, nemá popisek `Doporuceni` ani `Doporučení pro diskusi` a text `Body k diskusi s lékařem` následovaný koncem bloku je v něm přesně dvakrát (podle komentáře sekce a kompaktní přehled). Anglicky obdobně `Calculator suggestions`, bez `Recommendation` a `Items to discuss with the` a dvakrát `Points to raise with the clinician`. Text malými písmeny nemá `doporuceno`; HTML obsahuje rámeček se stylem `background:#FFEBEE;border:2px solid #C62828;border-radius:8px;padding:12px 16px;margin-bottom:16px`.

**Meze:** Barvu rámečku test hlídá jen jako přesný řetězec stylu. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-895f714175518e5a"></a>
#### 10. Druhé skóre se jmenuje „Denní skóre zátěže (Garmin)“

**ID:** `SYMBOL-895f714175518e5a` · **Funkce:** `238–256` · **Dekorátor:** ř. 237 · **Původní název:** `test_r1_5_do14_denni_skore_zateze_2026_10_06`

**Příprava:** Parametr `locale`; HTML modelu `standard` z [`_render`](#symbol-f17cdfc79ede3303) (s denním skóre ze sedmi dnů), text přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** HTML obsahuje `&#127919; Denní skóre zátěže (Garmin)` (EN `Daily load score (Garmin)`) a hned za ním začátek značky `span`; do 200 znaků za nadpisem není `unique-badge` a do 600 znaků je štítek interního ukazatele (česky `INTERNI_STITEK`, anglicky řetězec stylu končící `internal`). `&#127919; Wellness Score` se značkou `span` v HTML není. Text obsahuje česky větu pro lékaře, že denní skóre zátěže je experimentální (anglicky `The daily load score (Garmin) is an experimental`), a HTML dál obsahuje `GlucoBite Wellness Score`.

**Meze:** Hodnota `INTERNI_STITEK` se zde nečetla. Podle komentáře štítek „UNIKATNI“ odstranil bod R-1.6. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-db451e99124a2779"></a>
#### 11. Legenda stavu bez dat jmenuje totéž skóre

**ID:** `SYMBOL-db451e99124a2779` · **Funkce:** `259–270` · **Původní název:** `test_r1_5_do14_bez_dat_legenda_2026_10_06`

**Příprava:** Čte text zdrojového souboru `routers.report_html` (`rh.__file__`) a volá [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) s jazykem `en`.

**Požadovaný assert contract:** Zdroj obsahuje řetězec legendy `&#127919; <b>Denní skóre zátěže (Garmin)</b> — kompozitní denní skóre 0-100 (TIR + hypo absence + Body Battery + stres), interní ukazatel<br>` v jednoduchých uvozovkách a neobsahuje starou legendu s `Wellness Score`. Anglický překlad téže legendy obsahuje `<b>Daily load score (Garmin)</b> — composite daily score 0-100 (TIR + hypo absence + Body Battery + stress), internal indicator`.

**Meze:** Kontroluje text zdroje, ne vykreslený stav bez dat. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-8c6cf69c5a38a79f"></a>
#### 12. Fáze spánku česky a „bdění / ostatní“ místo otazníku

**ID:** `SYMBOL-8c6cf69c5a38a79f` · **Funkce:** `276–289` · **Dekorátor:** ř. 275 · **Původní název:** `test_r1_5_n11_faze_spanku_2026_10_06`

**Příprava:** Parametr `locale`; HTML modelu `standard` z [`_render`](#symbol-f17cdfc79ede3303) s fázemi (hluboký 20 %, REM 22 %, lehký 50 %), text přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** Česky text obsahuje `hluboky 20.0%`, `lehky 50.0%`, `bdeni / ostatni 8.0%` a samostatné popisky `hluboky` a `lehky` (vždy jako obsah bloku) a nemá blok začínající `Deep` ani `Light`; anglicky obdobně `Deep 20.0%`, `Light 50.0%`, `awake / other 8.0%`, `Deep` a `Light`. V obou jazycích je `REM 22.0%` a není blok `? 8.0%`.

**Meze:** Podíl 8,0 % je doplněk do 100 %; jak ho šablona počítá, test nečte. Česky je číslo s desetinnou tečkou. Vazba: [CALC-REPORT-SLEEP-PHASES](../../technika/report-spanek-bb.md).

<a id="symbol-b42f68f2d0a53d92"></a>
#### 13. Fáze spánku bez dat: české názvy

**ID:** `SYMBOL-b42f68f2d0a53d92` · **Funkce:** `293–297` · **Dekorátor:** ř. 292 · **Původní název:** `test_r1_5_n11_faze_bez_dat_2026_10_06`

**Příprava:** Parametr `locale`; text modelu `standard` z [`_render`](#symbol-f17cdfc79ede3303) bez fází (`faze=False`) přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** Česky text obsahuje `(hluboky / REM / lehky):`, anglicky `Sleep composition (deep / REM / light):`; `(Deep / REM / Light)` v něm není.

**Meze:** Jen tento stav. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-d828efacedb94427"></a>
#### 14. Klíče R-1.5 v obou katalozích

**ID:** `SYMBOL-d828efacedb94427` · **Funkce:** `317–321` · **Původní název:** `test_r1_5_klice_cs_en_2026_10_06`

**Příprava:** Konstanta `KLICE_R15`: klíče českého katalogu s předponou `report.r1.`, které jsou ve výčtu 24 jmen.

**Požadovaný assert contract:** Klíčů je přesně 24, každý je i v anglickém katalogu a český text žádného z nich neobsahuje `Doporuceno`.

**Meze:** Znění textů test nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-7c90b3000e5d7e2b"></a>
#### 15. Anglický render bez češtiny

**ID:** `SYMBOL-7c90b3000e5d7e2b` · **Funkce:** `325–332` · **Dekorátor:** ř. 324 · **Původní název:** `test_r1_5_en_bez_cestiny_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`; konstanta `VSECHNA`); anglické HTML z [`_render`](#symbol-f17cdfc79ede3303) s fázemi i bez nich, text přes [`_t`](#symbol-85fd7b126313cbc1).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný a text nemá žádné z deseti českých slov (`pacienta`, `Navrhy`, `Body k diskusi`, `zateze`, `hluboky`, `lehky`, `bdeni`, `Opakovane`, `Vzorce nad`, `Po aktivite`).

**Meze:** Jen anglicky. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-5-nazvy-hranice-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_5_nazvy_hranice_2026_10_06.py` · **Umístění:** `1–332` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.5 (6. 10. 2026), nálezy DO-8, DO-9, DO-10, DO-13, DO-14 a N-11; u DO-10 odkazuje na `ZDROJE.md` a rozhodnutí 8 (nečteno). Importuje `html`, `re`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.report_html` jako `rh`, `INTERNI_STITEK`, modul 10 jako `san` a `_czech_hits`. Konstanty `VLASTNI`, `VSECHNA`, `_FAZE`, `_DEN`, `_CACHE` a `KLICE_R15` nemají vlastní identitu.

<a id="symbol-f17cdfc79ede3303"></a>
#### `_render`

**ID:** `SYMBOL-f17cdfc79ede3303` · **Umístění:** `55–68` · **Role:** pomocná definice

Vstupy: název nastavení, jazyk a jménem příznak fází (výchozí ano). Výsledek ukládá do `_CACHE` podle trojice vstupů. Vezme hlubokou kopii [`_model`](#symbol-2777eb56c97d1ba1), nastaví `daily_profiles` na jeden den 1. 10. 2026 (TIR 70, 288 čtení), přes `setdefault` doplní `wellness_scores` za 1.–7. 9. 2026 (skóre 61–67) a `sleep_phases` nastaví na `_FAZE` (6 nocí, hluboký 20 %, REM 22 %, lehký 50 %, 7,1 h), nebo bez příznaku na stav bez dostatku dat z jedné noci Garmin. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 12 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 8, 9, 10, 12, 13, 15).

<a id="symbol-85fd7b126313cbc1"></a>
#### `_t`

**ID:** `SYMBOL-85fd7b126313cbc1` · **Umístění:** `71–73` · **Role:** pomocná definice

Vstup: HTML. Rozbalí entity, odstraní diakritiku přes [`_fold`](#symbol-9ee2d0fb5539ddc7) a nezlomitelnou mezeru nahradí mezerou; značky HTML ponechá. Podle výskytu jména ve zdroji ho používá 11 z 15 případů modulu (č. 1, 2, 4, 5, 6, 8, 9, 10, 12, 13, 15).

<a id="symbol-f06eae75522b4577"></a>
#### `_legenda_dp`

**ID:** `SYMBOL-f06eae75522b4577` · **Umístění:** `76–81` · **Role:** pomocná definice

Vstup: HTML. Vrátí úsek od posledního začátku sekce před kotvou mřížky `dailyGrid` po konec bloku za prvním výskytem `TIR%` za touto kotvou (popis a legenda denních profilů). Chybějící kotva vyvolá výjimku `ValueError`. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 1, 2).

<a id="symbol-ebe69c7c5713639c"></a>
#### `_cislo`

**ID:** `SYMBOL-ebe69c7c5713639c` · **Umístění:** `84–86` · **Role:** pomocná definice

Vstupy: číslo a jazyk. Vrátí číslo s jedním desetinným místem, česky s desetinnou čárkou. Podle výskytu jména ve zdroji ho používají 3 z 15 případů modulu (č. 1, 4, 5).

## Modul 6: `test_r1_6_zargon_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_6_zargon_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.6: z lékařské zprávy má zmizet interní žargon a reklama (DO-11, DO-12, N-6, N-7), například „Sprint 10“, „Fáze 1“, „Confidence“, „Data z iob_timeline“, validace 30min predikce, vzorce IOB filtru a stackingu, označení pera, „GlucoBite App v1.0 | Report v2.0“ (nahrazuje verze backendu `build_info.BACKEND_VERSION`) a věty o LibreView a Dexcom Clarity. Výpočty, IOB model, prahy a barvy se podle docstringu nemění. Část případů renderuje modelová data modulu 10 přes [`_render`](#symbol-0155b1f8e14a7202) (modul importovaný jako `san`); cílené rendery skládá vlastní [`_render`](#symbol-b1ed12dd1e313236) s minimálními daty. Celé HTML pro hledání skládá [`_vse`](#symbol-0090c67ed41f5825). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí.

### Dohledatelné test cases

<a id="symbol-f2a87443c55710c2"></a>
#### 1. Modelový render bez žargonu a reklamy

**ID:** `SYMBOL-f2a87443c55710c2` · **Funkce:** `88–92` · **Dekorátor:** ř. 86–87 · **Původní název:** `test_model_bez_zargonu_a_reklamy_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`) a `locale` (`cs`, `en`); HTML z [`_render`](#symbol-0155b1f8e14a7202) přes [`_vse`](#symbol-0090c67ed41f5825). Seznam `ZAKAZANE` má 22 regulárních výrazů (mimo jiné `Sprint 10`, `Faze 1`, `Phase 1`, `Confidence:`, `iob_timeline`, `App v1.0`, `Report v2.0`, `LibreView`, `Dexcom Clarity`, třídy odznaků „unikátní“, „dynamicky prah“, „Data ulozena v UTC“, „CIQ widget“ a „Popis vpravo“).

**Požadovaný assert contract:** Žádný výraz se v textu nenajde (bez ohledu na velikost písmen); slovník nálezů je prázdný.

**Meze:** Místa, která modelová data nevykreslí, tento případ nepokrývá (viz případ 11). Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-199eff3309b5e68d"></a>
#### 2. Verze serveru z `build_info` na čtyřech místech

**ID:** `SYMBOL-199eff3309b5e68d` · **Funkce:** `96–100` · **Dekorátor:** ř. 95 · **Původní název:** `test_verze_serveru_z_build_info_2026_10_06`

**Příprava:** Parametr `locale`; HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202); `BACKEND_VERSION` z `build_info` (nečteno).

**Požadovaný assert contract:** `GlucoBite (verze serveru X)` (EN `server version`) s hodnotou `BACKEND_VERSION` je v HTML přesně čtyřikrát.

**Meze:** Podle docstringu dvě patičky souhrnu, patička reportu a „Generovano“; umístění test neověřuje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-6235e19ed4a4b3aa"></a>
#### 3. Jistota návrhů kalkulačky lidsky

**ID:** `SYMBOL-6235e19ed4a4b3aa` · **Funkce:** `107–109` · **Dekorátor:** ř. 103–106 · **Původní název:** `test_jistota_navrhu_lidsky_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202) (model: osm návrhů s jistotou `high`).

**Požadovaný assert contract:** HTML obsahuje `Jistota návrhu kalkulačky: vysoká&#160;8.` (EN `Certainty of calculator suggestions: high&#160;8.`).

**Meze:** Jen jeden stupeň jistoty. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-98936523817c6ee4"></a>
#### 4. Jistota: pořadí stupňů a neznámý stupeň

**ID:** `SYMBOL-98936523817c6ee4` · **Funkce:** `113–125` · **Dekorátor:** ř. 112 · **Původní název:** `test_jistota_vsechny_stupne_poradi_a_neznamy_2026_10_06`

**Příprava:** Parametr `locale`; [`_render`](#symbol-b1ed12dd1e313236) s `bolus_assistant` (10 návrhů, 5 potvrzených) a rozpadem jistoty `low` 1, `unknown` 2, `high` 3, `medium` 4 a neznámým klíčem `zvlastni` 5.

**Požadovaný assert contract:** Česky HTML obsahuje `Jistota návrhu kalkulačky: vysoká&#160;3 | střední&#160;4 | nízká&#160;1 | neuvedená&#160;2 | zvlastni&#160;5.`, anglicky `Certainty of calculator suggestions: high&#160;3 | medium&#160;4 | low&#160;1 | not stated&#160;2 | zvlastni&#160;5.`; `Confidence` v HTML není.

**Meze:** Neznámý klíč se podle očekávání tiskne bez překladu na konci. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-806ab3fff049ab1a"></a>
#### 5. Definice stackingu lidskou větou s citací

**ID:** `SYMBOL-806ab3fff049ab1a` · **Funkce:** `129–140` · **Dekorátor:** ř. 128 · **Původní název:** `test_stacking_definice_lidskou_vetou_2026_10_06`

**Příprava:** Parametr `locale`; HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** HTML obsahuje větu, že stacking je nová dávka podaná, když z předchozích dávek ještě působilo víc než 1,5 U aktivního inzulinu (práh desetina průměrné denní dávky rychlého inzulinu, nejméně 1,5 U), a že může vést ke kumulativní hypoglykémii, ukončenou začátkem horního indexu (česky s diakritikou, anglicky obdobně s 1.5 U).

**Meze:** Odkud šablona bere číslo 1,5 U, test neurčuje; výpočet prahu se zde nehodnotí. Číslo citace (podle docstringu L2-23) test nekontroluje. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-e06bc06d7a3c33b4"></a>
#### 6. Označení pera se netiskne

**ID:** `SYMBOL-e06bc06d7a3c33b4` · **Funkce:** `151–161` · **Dekorátor:** ř. 150 · **Původní název:** `test_oznaceni_pera_se_netiskne_2026_10_06`

**Příprava:** Parametr `locale`; [`_render`](#symbol-b1ed12dd1e313236) s jedním perem (syntetické označení se sériovým číslem, typ `fiasp`) a hodinový průběh IOB `_IOB_HOD` (24 hodin, IOB 1,0, CGM 6,0), potom se dvěma pery (`fiasp`, `novorapid`).

**Požadovaný assert contract:** U jednoho pera HTML nemá sériovou část označení a obsahuje `Fiasp &#8212; DIA=` nebo `Fiasp — DIA=`. U dvou per nemá koncové části obou označení a obsahuje `Fiasp: DIA=` a `NovoRapid: DIA=`.

**Meze:** Syntetická označení per stránka neopisuje. Hodnoty DIA test nečte. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-741d534ee4cdb82e"></a>
#### 7. Zdroj parametrů IOB „výchozí nastavení“ místo „převzato“

**ID:** `SYMBOL-741d534ee4cdb82e` · **Funkce:** `166–175` · **Dekorátor:** ř. 164–165 · **Původní název:** `test_prevzato_z_drivejsi_verze_lidsky_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; [`_render`](#symbol-b1ed12dd1e313236) s `iob_aktivni_inzulin` (Humalog, DIA 270 min, vrchol 65 min, zdroj `migrace`, platnost od 2. 10. 2026) a hodinový průběh IOB `_IOB_HOD` (24 hodin, IOB 1,0, CGM 6,0).

**Požadovaný assert contract:** HTML obsahuje `(zdroj: výchozí nastavení)` (EN `(source: default settings)`) a nemá `převzato` ani `carried over`. Text souboru `services/iob_parametry.py` (cesta z importovaného modulu) dál obsahuje `převzato z dřívější verze`.

**Meze:** Soubor `iob_parametry.py` se zde nečetl; test čte jeho text za běhu. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-07adcffb48647e17"></a>
#### 8. Validace 30min predikce se netiskne

**ID:** `SYMBOL-07adcffb48647e17` · **Funkce:** `179–187` · **Dekorátor:** ř. 178 · **Původní název:** `test_validace_predikce_netiskne_2026_10_06`

**Příprava:** Parametr `locale`; [`_render`](#symbol-b1ed12dd1e313236) se třemi denními profily s `prediction_accuracy` (průměrná chyba 0,8, 70 % do 1, 40 predikcí); HTML přes [`_vse`](#symbol-0090c67ed41f5825) malými písmeny.

**Požadovaný assert contract:** Text nemá žádnou z osmi frází (`zpetna validace`, `30min predikce`, `validovanych predikci`, `linearni model` a čtyři anglické obdoby).

**Meze:** Jen nepřítomnost frází. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-dc17f67f8399f2ea"></a>
#### 9. IOB filtr glykémie nalačno lidskou větou

**ID:** `SYMBOL-dc17f67f8399f2ea` · **Funkce:** `191–202` · **Dekorátor:** ř. 190 · **Původní název:** `test_iob_filtr_nalacno_lidskou_vetou_2026_10_06`

**Příprava:** Parametr `locale`; [`_render`](#symbol-b1ed12dd1e313236) s `night_stats.fasting_stats` (medián 6,1, průměr 6,2, CV 10,0, 10 dní, použitý práh IOB 0,9).

**Požadovaný assert contract:** HTML nemá `IOB filtr`, `IOB filter` ani `TDD&times;3`. Česky obsahuje `&#8505; Bez měření, kdy byl aktivní inzulin &ge; <b>0,90 U</b> (práh = 3 % průměrné denní dávky inzulinu, nejméně 0,5 U).`, anglicky obdobně `Excluding readings when active insulin was` s `0.90 U`.

**Meze:** Práh se tiskne z dat; jeho výpočet test nekontroluje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-3afe41dc838fd6d9"></a>
#### 10. Štítek spouštěče „relativní“ lidsky

**ID:** `SYMBOL-3afe41dc838fd6d9` · **Funkce:** `207–220` · **Dekorátor:** ř. 205–206 · **Původní název:** `test_stitek_relativni_kroky_lidsky_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; hluboká kopie [`_model`](#symbol-2777eb56c97d1ba1) `standard` s jedním detailem TAR po aktivitě (1. 10. 2026, okno 14–17, spouštěče `kroky` a `relativni`), render přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0).

**Požadovaný assert contract:** HTML obsahuje `2026-10-01` (řádek detailu se vykreslil) a `kroky nad 130 % průměru` (EN `steps above 130% of average`); `relativni` jako samostatný obsah značky v něm není; anglicky je [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) prázdný.

**Meze:** Podle docstringu se sekce vzorců kreslí jen s mapou o aspoň 50 buňkách; proto model. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-a51aeb9e008d9730"></a>
#### 11. Zdrojový text šablony bez žargonu

**ID:** `SYMBOL-a51aeb9e008d9730` · **Funkce:** `223–236` · **Původní název:** `test_zdrojovy_text_sablony_bez_zargonu_2026_10_06`

**Příprava:** Čte text souboru `routers.report_html` (`_SRC`) a vynechá řádky, které po odstranění úvodních mezer začínají `#`.

**Požadovaný assert contract:** Zbylý text nemá žádný z 18 řetězců (věty o LibreView a Dexcom Clarity, `Sprint 10`, `(Faze 1)`, `Confidence:`, zmínky o `iob_timeline`, `Zpetna validace`, staré verze aplikace a reportu, `CIQ widgetu`, `Data ulozena v UTC`, `Popis vpravo`, třídy odznaků „unikátní“ a escapovaný zápis „převzato z d…“).

**Meze:** Docstring říká, že se hledá jen v řetězcích šablony bez komentářů. Kód ale vynechá jen celé řádky komentářů a prohledá i kód, jména, docstringy a komentáře za kódem na témže řádku; docstring nebo koncový komentář s řetězcem `Dexcom Clarity` by případ shodil. Komentář na ř. 229 s kódem v rozporu není: připouští, že docstringy smějí zmínit „srovnat s LibreView/Clarity“, a proto se hledají jen úzké tištěné věty, ne samotné slovo LibreView. **Platí kód** (FIND-D3-1790). Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-b265be3b30405fb1"></a>
#### 12. Nové klíče R-1.6 v obou katalozích

**ID:** `SYMBOL-b265be3b30405fb1` · **Funkce:** `256–267` · **Původní název:** `test_nove_klice_cs_en_2026_10_06`

**Příprava:** Konstanta `KLICE_R16` s 24 klíči `report.r1.…`; katalogy `locales.cs` a `locales.en`.

**Požadovaný assert contract:** Každý klíč je v obou katalozích, český a anglický text se liší a žádný neobsahuje 12 zakázaných slov (`Sprint`, `Faze`, `Phase`, `Confidence`, `iob_timeline`, `LibreView`, `Clarity`, `CIQ`, `UTC`, `vpravo`, `v1.0`, `v2.0`). Čtyři staré klíče (`report.p3b.only_rapid_insulin_assigned_meal_sprint`, `report.b7.prevzato`, `report.p3b.page_1_2_glucobite_app_v1`, `report.p3b.analysis_not_available_libreview_dexcom_clarity`) v obou katalozích zůstávají.

**Meze:** Podle komentáře zůstávají staré klíče do úklidu po 31. 10.; test to nehlídá časově. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-305081ede5ea343e"></a>
#### 13. Anglický modelový render bez češtiny

**ID:** `SYMBOL-305081ede5ea343e` · **Funkce:** `271–272` · **Dekorátor:** ř. 270 · **Původní název:** `test_en_bez_cestiny_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení z `san.NASTAVENI`); anglické HTML z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný.

**Meze:** Jen anglicky. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-6-zargon-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_6_zargon_2026_10_06.py` · **Umístění:** `1–272` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.6 (6. 10. 2026), nálezy DO-11, DO-12, N-6 a N-7 v `KONTROLA-ZAPIS-1.37.6` (nečteno); test kontroluje jen tištěné texty. Importuje `html`, `re`, `datetime`, `pathlib.Path`, `pytest`, `BACKEND_VERSION`, katalogy `locales.cs` a `locales.en`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, modul 10 jako `san` a `_czech_hits`. Konstanty `UTC`, `LOCALES`, `_SRC`, `ZAKAZANE`, `_IOB_HOD` a `KLICE_R16` nemají vlastní identitu.

<a id="symbol-b1ed12dd1e313236"></a>
#### `_render`

**ID:** `SYMBOL-b1ed12dd1e313236` · **Umístění:** `43–63` · **Role:** pomocná definice

Vstupy: slovník `advanced` a jazyk (výchozí `cs`). Výchozí `advanced` má profil s cílem 3,9–10,0 a `tir_std_pct` 80,0; `user_profile` ze vstupu se do něj sloučí, ostatní klíče přepíšou. Odpověď [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) má 14 dní k 5. 10. 2026 22:00 UTC, CGM s TIR 80 %, TBR1 1 %, TAR1 19 %, 4 000 čteními a průměrem 6,5, inzulin s TDD 50 (rychlý 32, bazální 18) a výchozí kvalitu dat; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 5 z 13 případů modulu (č. 4, 6, 7, 8, 9).

<a id="symbol-0090c67ed41f5825"></a>
#### `_vse`

**ID:** `SYMBOL-0090c67ed41f5825` · **Umístění:** `66–68` · **Role:** pomocná definice

Vstup: HTML. Rozbalí entity v celém HTML včetně atributů a odstraní diakritiku přes [`_fold`](#symbol-9ee2d0fb5539ddc7). Podle výskytu jména ve zdroji ho používají 2 z 13 případů modulu (č. 1, 8).

## Modul 7: `test_r1_7_rady_drobnosti_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_7_rady_drobnosti_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.7: rozkazovací rady pacientovi nahrazuje neutrální „chybí data“ (N-4, lékařská zpráva je pro lékaře), dále drobnosti DO-16 („DM1 1 let“, „-0 min“, Body Battery s procenty, překlep u nespárovaných bolusů), skloňování podle čísla (N-5), řádek GMI proti laboratornímu HbA1c (N-3), fajfku jen při nenulovém počtu dní (N-8), definici trendu tlaku (N-9), poznámku „Zobrazeno 20 z N“ pod oříznutou tabulkou (N-10) a noční TBR s jedním desetinným místem (N-12). Docstring jmenuje helper skloňování `sklonuj_r17`; případy volají [`tvar_cz_r17`](../backend/jazyk-reportu.md#symbol-a1651e5e1d7556c7) a [`objem_dne_r17`](../backend/report-popisky.md#symbol-f934a70877c598b8) (produkční kód se zde nečetl). Část případů renderuje modelová data modulu 10 přes [`_render`](#symbol-0155b1f8e14a7202) (modul importovaný jako `san`), cílené rendery skládá vlastní [`_render`](#symbol-e46440a32c2169dd). Pomocná data skládají [`_hypo`](#symbol-f03cd3f15fcbe831), [`_ew`](#symbol-161fbd2b08d40777) a [`_tk`](#symbol-df8b2c1b4923225e), řádek GMI vyřízne [`_radek_gmi`](#symbol-e760ebaebe6afaaf), klíče R-1.7 vypíše [`_r17_klice`](#symbol-e2e9a7f3be325d47). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-86356b6dccddae28"></a>
#### 1. Modelový render bez pokynů pacientovi

**ID:** `SYMBOL-86356b6dccddae28` · **Funkce:** `94–99` · **Dekorátor:** ř. 93 · **Původní název:** `test_model_bez_pokynu_pacientovi_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × dva jazyky); HTML z [`_render`](#symbol-0155b1f8e14a7202) přes [`_vse`](#symbol-b1c6405cb2826925). Seznam `ZAKAZANE_CS` má 15 a `ZAKAZANE_EN` 13 regulárních výrazů rozkazovacích tvarů (například „Používejte tlačítko“, „Naskenujte“, „Zadejte“, „Pokračujte v nošení“, „Wear the“, „Enter the“).

**Požadovaný assert contract:** V jazyce renderu se žádný výraz nenajde (bez ohledu na velikost písmen).

**Meze:** Jen modelová data; jiné stavy pokrývají cílené případy. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-44badb767ee16e6c"></a>
#### 2. Modelový render říká „chybí data“ neutrálně

**ID:** `SYMBOL-44badb767ee16e6c` · **Funkce:** `119–122` · **Dekorátor:** ř. 102–118 · **Původní název:** `test_model_chybi_data_neutralne_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; HTML nastavení `vlastni_3_6` z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** HTML obsahuje sedm očekávaných vět, česky například `Chybí data: bez zapsané léčby nelze popsat dobu zotavení s léčbou a bez léčby.`, `Chybí noční data CGM.`, `Chybí data z hodinek Garmin.` a `Typ inzulínu u per není v aplikaci nastavený.`, anglicky jejich obdoby (`Missing data: …`, `Missing overnight CGM data.`, `The insulin type of the pens is not set in the app.`).

**Meze:** Jen přítomnost vět; ke které sekci patří, test neověřuje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-0aeaeec7f87d06dc"></a>
#### 3. Léčba hypa 0 z 25 bez pokynu

**ID:** `SYMBOL-0aeaeec7f87d06dc` · **Funkce:** `125–129` · **Původní název:** `test_m193_a_lecba_0_bez_pokynu_2026_10_06`

**Příprava:** České HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** HTML obsahuje `(0/25). Chybí data: u ostatních příhod léčba není zapsaná &#8212; popis doby zotavení je proto neúplný.` a `<b>Chybí data:</b> zápisy léčby hypa v aplikaci`.

**Meze:** Počet 25 příhod plyne z modelových dat; test ho nepočítá. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-966ea358dcef33b0"></a>
#### 4. Anglický modelový render bez českých zbytků

**ID:** `SYMBOL-966ea358dcef33b0` · **Funkce:** `133–140` · **Dekorátor:** ř. 132 · **Původní název:** `test_model_en_bez_ceskych_zbytku_2026_10_06`

**Příprava:** Parametr `nastaveni` (tři nastavení); anglické HTML z [`_render`](#symbol-0155b1f8e14a7202), text přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný; text nemá `příhod zaznamenáno`, `× z 9`, `Zobrazeno`, `nejnovejsi` ani `Chybí data` a obsahuje `3× of 9 assessable active days`.

**Meze:** Podle komentáře jde o ASCII češtinu, kterou `_czech_hits` nezachytí. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-a4d3247dfdec3b9e"></a>
#### 5. Varování o chybějícím IOB bez pokynu

**ID:** `SYMBOL-a4d3247dfdec3b9e` · **Funkce:** `151–156` · **Dekorátor:** ř. 147–150 · **Původní název:** `test_varovani_no_iob_bez_pokynu_2026_10_06`

**Příprava:** Parametry `locale,ocekavane,stare`; text varování `report.quality.no_iob` z `translator(locale)` ([`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65)); [`_render`](#symbol-e46440a32c2169dd) bez `advanced` s tímto varováním v kvalitě dat.

**Požadovaný assert contract:** Text varování dál obsahuje starý pokyn (`Naskenujte pero`, EN `Scan the insulin pen`); HTML obsahuje blok varování s textem `Chyb&#237; data aktivn&#237;ho inzulinu (IOB).` (EN `Missing active insulin (IOB) data.`) a starý pokyn v něm není.

**Meze:** Podle komentáře zůstává text v datech pro export a mobil beze změny. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-baa5a3f0ce811517"></a>
#### 6. HbA1c jen v záznamech: řádek GMI má čísla

**ID:** `SYMBOL-baa5a3f0ce811517` · **Funkce:** `173–180` · **Dekorátor:** ř. 172 · **Zmrazený rozsah (historie):** `173–179` · **Původní název:** `test_n3_hba1c_jen_v_zaznamech_radek_ma_cisla_2026_10_06`

**Příprava:** Parametr `locale`; [`_render`](#symbol-e46440a32c2169dd) s slovníkem `_GL` (laboratorní HbA1c 7,1 % z 30. 9. 2026, GMI 7,0 %, rozdíl −0,1, 6 dní od měření, zdroj `hba1c_readings`) a bez `gmi_hba1c_delta`; řádek z [`_radek_gmi`](#symbol-e760ebaebe6afaaf).

**Požadovaný assert contract:** Řádek obsahuje `GMI&nbsp;7.0%&nbsp;vs.&nbsp;HbA1c&nbsp;7.1%` (česky s desetinnými čárkami a s `vs.`) a `-0.1` (česky `-0,1`) a nemá `Zadejte`, `Enter the`, `Chyb` ani `Missing`.

**Meze:** Podle komentáře rozlišuje formát čísla bod BE-4. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-d5da6eb214a43ee1"></a>
#### 7. Záznam HbA1c má přednost před profilem

**ID:** `SYMBOL-d5da6eb214a43ee1` · **Funkce:** `183–190` · **Zmrazený rozsah (historie):** `182–189` · **Původní název:** `test_n3_zaznam_ma_prednost_pred_profilem_2026_10_06`

**Příprava:** [`_render`](#symbol-e46440a32c2169dd) s slovníkem `_GL` (laboratorní HbA1c 7,1 % z 30. 9. 2026, GMI 7,0 %, rozdíl −0,1, 6 dní od měření, zdroj `hba1c_readings`) a se starším údajem profilu `gmi_hba1c_delta` (HbA1c 8,0 % z 1. 1. 2026, 278 dní); řádek z [`_radek_gmi`](#symbol-e760ebaebe6afaaf).

**Požadovaný assert contract:** Řádek obsahuje `HbA1c&nbsp;7,1%` a neobsahuje `8,0%`.

**Meze:** Podle docstringu vybírá nejnovější záznam export; test dodává už vybraná data. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-d496c48a8073f279"></a>
#### 8. Bez HbA1c řádek říká „chybí data“

**ID:** `SYMBOL-d496c48a8073f279` · **Funkce:** `197–200` · **Dekorátor:** ř. 193–196 · **Zmrazený rozsah (historie):** `196–199` · **Původní název:** `test_n3_bez_hba1c_chybi_data_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; [`_render`](#symbol-e46440a32c2169dd) bez `advanced`; řádek z [`_radek_gmi`](#symbol-e760ebaebe6afaaf).

**Požadovaný assert contract:** Řádek obsahuje `Chyb&#237; data: laboratorn&#237; HbA1c nen&#237; v z&#225;znamech ani v profilu.` (EN `Missing data: laboratory HbA1c is neither in the records nor in the profile.`) a nemá `Zadejte` ani `Enter the latest`.

**Meze:** Jen tento stav. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-d09800e43d98f639"></a>
#### 9. Starý laboratorní výsledek bez „aktualizujte“

**ID:** `SYMBOL-d09800e43d98f639` · **Funkce:** `203–207` · **Zmrazený rozsah (historie):** `202–206` · **Původní název:** `test_n3_stary_lab_bez_aktualizujte_2026_10_06`

**Příprava:** [`_render`](#symbol-e46440a32c2169dd) s `_GL`, ale 200 dní od měření a `stale` pravda; úsek z [`_radek_gmi`](#symbol-e760ebaebe6afaaf) a 900 znaků od začátku řádku.

**Požadovaný assert contract:** Úsek obsahuje `; k diskusi s l&#233;ka&#345;em.` následované koncem buňky a řádku; `aktualizujte` v HTML není.

**Meze:** Práh stáří test nečte. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-3fe0fa80b5d5d488"></a>
#### 10. Chybějící datum narození bez pokynu

**ID:** `SYMBOL-3fe0fa80b5d5d488` · **Funkce:** `216–218` · **Dekorátor:** ř. 210–215 · **Zmrazený rozsah (historie):** `215–217` · **Původní název:** `test_datum_narozeni_bez_pokynu_2026_10_06`

**Příprava:** Parametry `locale,ocekavane,stare`; [`_render`](#symbol-e46440a32c2169dd) bez `advanced`.

**Požadovaný assert contract:** HTML obsahuje `let). Datum narozen&#237; v profilu chyb&#237; &#8212; c&#237;le bez v&#283;kov&#233;ho` (EN `years). Date of birth is missing in the profile &#8212; targets without age`) a nemá `Zadejte datum` (EN `Enter the date of birth`).

**Meze:** Jen tento stav. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-d4f24ca645dc1fd2"></a>
#### 11. Trvání DM1 se skloňuje podle čísla

**ID:** `SYMBOL-d4f24ca645dc1fd2` · **Funkce:** `229–236` · **Dekorátor:** ř. 225–228 · **Zmrazený rozsah (historie):** `228–235` · **Původní název:** `test_dm1_roky_sklonovani_2026_10_06`

**Příprava:** Parametry `roky,cs_tvar,en_tvar`: 1 rok / year, 3 roky / years, 12 let / years a 0 let / years; [`_render`](#symbol-e46440a32c2169dd) s profilem `dm1_years` a začátkem 1. 1. 2014, česky i anglicky.

**Požadovaný assert contract:** České HTML obsahuje `DM1&nbsp;` + počet + tvar a buňky `Trvání DM1` s počtem, tvarem a `(od 2014)`; anglické obsahuje `DM1&nbsp;` + počet + anglický tvar a žádné `&nbsp;let`, `&nbsp;rok` ani `&nbsp;roky` jako samostatné slovo.

**Meze:** Jen tyto čtyři počty. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-63c8d4bd3d074e4f"></a>
#### 12. Průměrné načasování bolusů bez „-0 min“

**ID:** `SYMBOL-63c8d4bd3d074e4f` · **Funkce:** `241–245` · **Dekorátor:** ř. 239–240 · **Zmrazený rozsah (historie):** `240–244` · **Původní název:** `test_bolus_timing_bez_minus_nuly_2026_10_06`

**Příprava:** Parametry `avg,ocekavane`: −0,3, 0,4 a −0,5 → `0 min`, −4,2 → `-4 min` a 6,0 → `+6 min`; [`_render`](#symbol-e46440a32c2169dd) s `bolus_timing` (5 dávek, 40 % před jídlem).

**Požadovaný assert contract:** Blok s velkým tučným písmem (styl `font-size:28px;font-weight:700;color:#455A64`) existuje a jeho obsah začíná očekávaným textem, za nímž hned začíná další značka.

**Meze:** Hodnota −0,5 dává `0 min`; způsob zaokrouhlení test neurčuje. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-4e00ae645e3920ee"></a>
#### 13. Body Battery bez znaku procent

**ID:** `SYMBOL-4e00ae645e3920ee` · **Funkce:** `248–253` · **Zmrazený rozsah (historie):** `247–252` · **Původní název:** `test_body_battery_bez_procent_2026_10_06`

**Příprava:** HTML z [`_render`](backend-report-bez-rad-k-davce-neutralni-barvy-a-citace.md#symbol-6cd459c489310073) modulu `tests.test_d7_6_interni_skore_nositelna_2026_10_06` (import uvnitř případu).

**Požadovaný assert contract:** HTML obsahuje buňky `30,0` a `70,0` a nemá buňky `30.0%` a `70.0%` ani `BB &lt;25%`.

**Meze:** Data cizího helperu popisuje jeho přijatá reference. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-402c80e69a709dd2"></a>
#### 14. Věta o nespárovaných bolusech bez překlepu

**ID:** `SYMBOL-402c80e69a709dd2` · **Funkce:** `256–261` · **Zmrazený rozsah (historie):** `255–260` · **Původní název:** `test_nesparovane_bolusy_2026_10_06`

**Příprava:** HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202), česky i anglicky.

**Požadovaný assert contract:** Česky obsahuje `Korekční dávky a nespárované bolusy se nepočítají.` a nemá `nespačrované`; anglicky obsahuje `Correction doses and unpaired boluses are not counted.`.

**Meze:** Jen tato věta. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-246f99cf621fb773"></a>
#### 15. Tvar podle čísla

**ID:** `SYMBOL-246f99cf621fb773` · **Funkce:** `270–271` · **Dekorátor:** ř. 268–269 · **Zmrazený rozsah (historie):** `269–270` · **Původní název:** `test_tvar_cz_2026_10_06`

**Příprava:** Parametry `n,tvar`: 0 → 5, 1 → 1, 2 → 2, 4 → 2, 5 → 5, 21 → 5, 1,5 → 5, `None` → 5 a −3 → 2; volá [`tvar_cz_r17`](../backend/jazyk-reportu.md#symbol-a1651e5e1d7556c7).

**Požadovaný assert contract:** Funkce vrátí očekávaný tvar (1, 2 nebo 5).

**Meze:** Jen těchto devět vstupů; −3 dává tvar 2. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-9690b37ace8d6802"></a>
#### 16. Objem dne se skloňuje

**ID:** `SYMBOL-9690b37ace8d6802` · **Funkce:** `280–281` · **Dekorátor:** ř. 274–279 · **Zmrazený rozsah (historie):** `279–280` · **Původní název:** `test_objem_dne_2026_10_06`

**Příprava:** Parametry `n,unit,ocekavane` (sedm trojic); volá [`objem_dne_r17`](../backend/report-popisky.md#symbol-f934a70877c598b8).

**Požadovaný assert contract:** Výsledky: 288 → `288 vzorků tepu`, 2 → `2 vzorky tepu`, 1 → `1 vzorek tepu`, 3 minutových vzorků → `3 minutové vzorky`, 1 vzorků tepu z telefonu → `1 vzorek tepu z telefonu`, 2 záznamů → `záznamů: 2` a 7 bez jednotky → `7`.

**Meze:** Jen těchto sedm vstupů. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-c3099fea7e7ae03e"></a>
#### 17. Šablona volá objem dne dvakrát

**ID:** `SYMBOL-c3099fea7e7ae03e` · **Funkce:** `284–288` · **Zmrazený rozsah (historie):** `283–287` · **Původní název:** `test_objem_dne_ve_sablone_2026_10_06`

**Příprava:** Zdrojový text [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `objem_dne_r17(` přesně dvakrát a neobsahuje starý zápis objemu s `best_day_volume` a `volume_unit`.

**Meze:** Kontroluje text zdroje, ne vykreslený výsledek. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-fb00ee23a6848e9e"></a>
#### 18. Počet hypoglykemických příhod se skloňuje

**ID:** `SYMBOL-fb00ee23a6848e9e` · **Funkce:** `300–310` · **Dekorátor:** ř. 298–299 · **Zmrazený rozsah (historie):** `299–309` · **Původní název:** `test_prihody_sklonovani_2026_10_06`

**Příprava:** Parametry `n,cs_tvar,en_tvar`: 1 `příhoda` / `event`, 3 `příhody` / `events`, 5 `příhod` / `events`; [`_render`](#symbol-e46440a32c2169dd) s `n` příhodami z [`_hypo`](#symbol-f03cd3f15fcbe831), `hypo_count` a `hypo_nocturnal` n.

**Požadovaný assert contract:** Česky HTML obsahuje `Celkem: <b>n</b>` s tvarem a `Noční:`, `<b>n</b>` s tvarem a `za 14 dní` a `n` s tvarem a `bez zjištěné souvislosti v datech`. Anglicky `Total: <b>n</b>` s tvarem a `Overnight:` a `n` s tvarem a `with no context found in the data`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) je prázdný a `příhod` v anglickém HTML není.

**Meze:** Jen tyto tři počty. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-9ef2f9dd9f7fff66"></a>
#### 19. Šablona bez překlepů „ukázatele“ a „jídle“

**ID:** `SYMBOL-9ef2f9dd9f7fff66` · **Funkce:** `313–316` · **Zmrazený rozsah (historie):** `312–315` · **Původní název:** `test_ukazatele_a_jidlem_2026_10_06`

**Příprava:** Text zdrojového souboru `routers.report_html`.

**Požadovaný assert contract:** Text nemá `ukázatele` (ani v escapovaném zápisu), `párovatelným jídle.` ani `každý jídle`.

**Meze:** Kontroluje text zdroje. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-0548e4048c32764c"></a>
#### 20. Nula dní do cíle bez fajfky

**ID:** `SYMBOL-0548e4048c32764c` · **Funkce:** `336–339` · **Dekorátor:** ř. 331–335 · **Zmrazený rozsah (historie):** `335–338` · **Původní název:** `test_n8_nula_dni_bez_fajfky_2026_10_06`

**Příprava:** Parametry `locale,veta`; [`_render`](#symbol-e46440a32c2169dd) s daty z [`_ew`](#symbol-161fbd2b08d40777) (poslední jídlo ve 21:00, cíl 19:00).

**Požadovaný assert contract:** HTML obsahuje `Poslední jídlo do vašeho nastaveného cíle 19:00: <b>0</b> z 6 dní.` (EN `Last meal by your set target 19:00: <b>0</b> of 6 days.`), ale ne s předponou `&#10003; `.

**Meze:** Podle komentáře report vyká (R2-d). Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-9f186fcc260b610a"></a>
#### 21. Víc než nula dní do cíle: fajfka zůstává

**ID:** `SYMBOL-9f186fcc260b610a` · **Funkce:** `342–347` · **Zmrazený rozsah (historie):** `341–346` · **Původní název:** `test_n8_vic_nez_nula_beze_zmeny_2026_10_06`

**Příprava:** [`_render`](#symbol-e46440a32c2169dd) s daty z [`_ew`](#symbol-161fbd2b08d40777) (poslední jídlo v 18:00), česky.

**Požadovaný assert contract:** HTML obsahuje `&#10003; Poslední jídlo do vašeho nastaveného cíle 19:00: <b>6</b> z 6 dní.`, nemá `tveho nastaveného` a obsahuje styl rámečku `background:#E8F5E9;border-left:4px solid #2E7D32`.

**Meze:** Barvu test hlídá jen jako přesný řetězec stylu. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-7928867ae6306116"></a>
#### 22. Popisek trendu tlaku jako definice

**ID:** `SYMBOL-7928867ae6306116` · **Funkce:** `367–370` · **Dekorátor:** ř. 362–366 · **Zmrazený rozsah (historie):** `366–369` · **Původní název:** `test_n9_tk_trend_definice_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; [`_render`](#symbol-e46440a32c2169dd) s daty tlaku z [`_tk`](#symbol-df8b2c1b4923225e) (6 měření).

**Požadovaný assert contract:** HTML obsahuje `(trend = systolický tlak, rozdíl průměru první a druhé poloviny měření &gt; 5 mmHg)` (anglicky obdobně) a nemá starý popisek `systolický tlak: rozdíl` v bloku `ms`.

**Meze:** Výpočet trendu test nekontroluje. Vazba: [CALC-REPORT-BP-SUMMARY](../../technika/report-zdravotni-rady.md).

<a id="symbol-6ca55bfb959e357b"></a>
#### 23. Tabulka příhod ukáže nejnovějších 20 z 25

**ID:** `SYMBOL-6ca55bfb959e357b` · **Funkce:** `376–388` · **Dekorátor:** ř. 373–375 · **Zmrazený rozsah (historie):** `375–387` · **Původní název:** `test_n10_hypo_tabulka_nejnovejsich_20_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; 25 příhod z [`_hypo`](#symbol-f03cd3f15fcbe831) (devět, devět s daty 10.–18. 10. a sedm s daty 19.–25. 10.), `hypo_count` 25; render přes [`_render`](#symbol-e46440a32c2169dd).

**Požadovaný assert contract:** Seznam má 25 položek; HTML obsahuje `Zobrazeno 20 z 25 (nejnovější).` (EN `Shown 20 of 25 (most recent).`). V úseku tabulky od nadpisu s `(25 celkem)` (EN `(25 total)`) do konce tabulky není buňka `01.10` a je buňka `25.10`.

**Meze:** Pořadí zbylých řádků test nekontroluje (komentář uvádí vzestupné). Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-b221af25a8fe947f"></a>
#### 24. Bez ořezu bez poznámky

**ID:** `SYMBOL-b221af25a8fe947f` · **Funkce:** `391–396` · **Zmrazený rozsah (historie):** `390–395` · **Původní název:** `test_n10_bez_orezu_bez_poznamky_2026_10_06`

**Příprava:** [`_render`](#symbol-e46440a32c2169dd) s pěti příhodami z [`_hypo`](#symbol-f03cd3f15fcbe831); přímo [`oriznuto_r17`](../backend/report-popisky.md#symbol-d6641df0c63768c7) a [`nejnovejsi_r17`](../backend/report-popisky.md#symbol-311591c41c203a37).

**Požadovaný assert contract:** HTML nemá `Zobrazeno`; `oriznuto_r17(20, 20)` je prázdný řetězec a `oriznuto_r17(20, 21)` ne; `nejnovejsi_r17([1, 2, 3], 2)` je `[2, 3]` a `nejnovejsi_r17(None, 2)` je prázdný seznam.

**Meze:** Text poznámky pro 21 položek test nekontroluje. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-037f9a27d6ffb32f"></a>
#### 25. Poznámka o ořezu u hmotnosti

**ID:** `SYMBOL-037f9a27d6ffb32f` · **Funkce:** `399–405` · **Zmrazený rozsah (historie):** `398–404` · **Původní název:** `test_n10_hba1c_hmotnost_poznamka_2026_10_06`

**Příprava:** [`_render`](#symbol-e46440a32c2169dd) s `weight_trend` (25 měření, poslední 82,4).

**Požadovaný assert contract:** HTML obsahuje `Hmotnost: Zobrazeno 20 z 25 (nejnovější).` a nemá `HbA1c: Zobrazeno`.

**Meze:** HbA1c data případ nedodává; jen nepřítomnost poznámky. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-42c1cdf0e29bfd28"></a>
#### 26. Šablona bez „prvních N“ u ořezaných tabulek

**ID:** `SYMBOL-42c1cdf0e29bfd28` · **Funkce:** `408–416` · **Zmrazený rozsah (historie):** `407–415` · **Původní název:** `test_n10_zdroj_bez_prvnich_n_2026_10_06`

**Příprava:** Zdrojový text [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) přes `inspect.getsource`.

**Požadovaný assert contract:** Text nemá `hypo_events[:20]`, `tar_episodes[:20]`, `tar_episodes_cil[:20]`, `_rs_events[:15]` ani `Zobrazeno prvních 15` a obsahuje `Zobrazeno prvních 20 z {_ag_n} aktivit.`.

**Meze:** Podle komentáře zůstávají aktivity „prvních 20“ s pravdivou poznámkou. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

<a id="symbol-8199ad674f72e689"></a>
#### 27. Noční TBR karty bazálu s desetinným místem

**ID:** `SYMBOL-8199ad674f72e689` · **Funkce:** `428–432` · **Dekorátor:** ř. 423–427 · **Zmrazený rozsah (historie):** `427–431` · **Původní název:** `test_n12_bazal_tbr_desetinne_misto_2026_10_06`

**Příprava:** Parametry `locale,ocekavane`; HTML modelu `standard` z [`_render`](#symbol-0155b1f8e14a7202) (model: noční TBR 4,5 %).

**Požadovaný assert contract:** Česky HTML obsahuje `jste pod 3,9 mmol/L 4,5 % času — cíl &lt;4 %`, anglicky `for 4.5% of the night (00:00–06:00) — target &lt;4`; nemá `jste pod 3,9 mmol/L 4 % času`, `for 4% of the night` ani `jsi pod`.

**Meze:** Podle komentáře report vyká (R2-d). Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-5364c2bda683f73c"></a>
#### 28. Oprava textu TBR jen při přesném tvaru

**ID:** `SYMBOL-5364c2bda683f73c` · **Funkce:** `435–442` · **Zmrazený rozsah (historie):** `434–441` · **Původní název:** `test_n12_helper_jen_presny_tvar_2026_10_06`

**Příprava:** Volá [`tbr_bazal_text_r17`](../backend/report-popisky.md#symbol-4e54f3832e156b0f) s exportní větou `V noci (00–06 h) jsi pod 3,9 mmol/L 4 % času — cíl &lt;4 %.` a dalšími vstupy.

**Požadovaný assert contract:** Pro 4,5 vrátí tutéž větu s `4,5 % času`; text bez tvaru `N % času` pro 4,5 vrátí beze změny; pro `None` beze změny; `for 5% of the night` pro 4,6 vrátí `for 4,6% of the night`; pro 5,4 (jiné číslo než v textu) vrátí větu beze změny.

**Meze:** Podle komentáře export píše `4` (formát bez desetinných míst zaokrouhlí 4,5 na sudou). Anglický vstup dostane desetinnou čárku; test to tak požaduje. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-336d578cd8fee9ff"></a>
#### 29. Nové klíče R-1.7 v obou katalozích

**ID:** `SYMBOL-336d578cd8fee9ff` · **Funkce:** `455–465` · **Zmrazený rozsah (historie):** `454–464` · **Původní název:** `test_nove_klice_cs_en_2026_10_06`

**Příprava:** Klíče z [`_r17_klice`](#symbol-e2e9a7f3be325d47).

**Požadovaný assert contract:** Klíčů je aspoň 40; každý je v obou katalozích, texty se liší, [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) nad anglickým textem je prázdný a ani jeden text neobsahuje 11 rozkazovacích slov (`Používejte`, `Logujte`, `Noste`, `Zadejte`, `Skenujte`, `Pojmenujte`, `Use the`, `Log meals`, `Wear the`, `Enter the`, `Scan the`). Český text `report.r1.rapid_k_jidlu_r17` nemá `nespačrované`.

**Meze:** Přesný počet klíčů test nekontroluje. Vazba: bez CALC karty (případ kontroluje katalog textů nebo zdrojový text šablony, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-7-rady-drobnosti-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_7_rady_drobnosti_2026_10_06.py` · **Umístění:** `1–465` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.7 (6. 10. 2026), nálezy N-3, N-4, N-5, N-8, N-9, N-10, N-12 a DO-16 v `KONTROLA-ZAPIS-1.37.6` (nečteno); test kontroluje jen tištěné texty a výběr řádků tabulek. Importuje `html`, `re`, `datetime`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, modul 10 jako `san`, `_czech_hits` a `translator`. Konstanty `UTC`, `LOCALES`, `ZAKAZANE_CS`, `ZAKAZANE_EN` a `_GL` nemají vlastní identitu.

<a id="symbol-e46440a32c2169dd"></a>
#### `_render`

**ID:** `SYMBOL-e46440a32c2169dd` · **Umístění:** `46–67` · **Role:** pomocná definice

Vstupy: slovník `advanced`, jazyk (výchozí `cs`) a pojmenované argumenty kvality dat. Výchozí `advanced` má profil s cílem 3,9–10,0 a `tir_std_pct` 80,0; `user_profile` ze vstupu se sloučí, ostatní klíče přepíšou. Odpověď [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) má 14 dní k 5. 10. 2026 22:00 UTC, CGM s TIR 80 %, GMI 7,0 % (53 mmol/mol), inzulin s TDD 50 a kvalitu dat z pojmenovaných argumentů; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 15 z 29 případů modulu (č. 5, 6, 7, 8, 9, 10, 11, 12, 18, 20, 21, 22, 23, 24, 25).

<a id="symbol-b1c6405cb2826925"></a>
#### `_vse`

**ID:** `SYMBOL-b1c6405cb2826925` · **Umístění:** `70–72` · **Role:** pomocná definice

Vstup: HTML. Rozbalí entity v celém HTML včetně atributů a odstraní diakritiku přes [`_fold`](#symbol-9ee2d0fb5539ddc7). Podle výskytu jména ve zdroji ho používá 1 z 29 případů modulu (č. 1).

<a id="symbol-e760ebaebe6afaaf"></a>
#### `_radek_gmi`

**ID:** `SYMBOL-e760ebaebe6afaaf` · **Umístění:** `167–169` · **Role:** pomocná definice

Vstup: HTML. Vrátí úsek od začátku řádku tabulky `GMI vs. lab HbA1c` po konec řádku; když řádek chybí, vyvolá výjimku `ValueError`. Podle výskytu jména ve zdroji ho používají 4 z 29 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-f03cd3f15fcbe831"></a>
#### `_hypo`

**ID:** `SYMBOL-f03cd3f15fcbe831` · **Umístění:** `291–295` · **Zmrazený rozsah (historie):** `290–294` · **Role:** pomocná definice

Vstup: počet. Vrátí seznam nočních příhod úrovně 1 (start 1. 10. 2026 03:00 UTC a dále po dnech, místní čas 05:00, 30 min, nejnižší hodnota 3,5, příčina `Nezjistena`). Datum skládá jako `2026-10-0` + pořadí, takže smysl dává pro nejvýš devět příhod; případ 23 data delších seznamů přepisuje. Podle výskytu jména ve zdroji ho používají 3 z 29 případů modulu (č. 18, 23, 24).

<a id="symbol-161fbd2b08d40777"></a>
#### `_ew`

**ID:** `SYMBOL-161fbd2b08d40777` · **Umístění:** `323–328` · **Zmrazený rozsah (historie):** `322–327` · **Role:** pomocná definice

Vstup: hodina posledního jídla. Vrátí `advanced` s cílovým koncem jídel 19:00 a stravovacím oknem šesti dnů (20.–25. 9. 2026, první jídlo 8:00, okno 10 h) s danou hodinou posledního jídla. Podle výskytu jména ve zdroji ho používají 2 z 29 případů modulu (č. 20, 21).

<a id="symbol-df8b2c1b4923225e"></a>
#### `_tk`

**ID:** `SYMBOL-df8b2c1b4923225e` · **Umístění:** `354–359` · **Zmrazený rozsah (historie):** `353–358` · **Role:** pomocná definice

Vstup: počet měření. Vrátí `advanced` s krevním tlakem (průměr 128/80, trend `stable`) a daným počtem měření 128/80 s pulsem 60 v září 2026. Podle výskytu jména ve zdroji ho používá 1 z 29 případů modulu (č. 22).

<a id="symbol-e2e9a7f3be325d47"></a>
#### `_r17_klice`

**ID:** `SYMBOL-e2e9a7f3be325d47` · **Umístění:** `449–452` · **Zmrazený rozsah (historie):** `448–451` · **Role:** pomocná definice

Bez vstupů. Přečte text souboru českého katalogu, vezme část od komentáře „R-1.7 (6. 10. 2026, N-4 / DO-16“ do konce a vrátí klíče `report.r1.…` zapsané jako klíče slovníku. Podle výskytu jména ve zdroji ho používá 1 z 29 případů modulu (č. 29).

<a id="novy-symbol-test-r1-7-rady-drobnosti-2026-10-06-test-n3-hba1c-jen-v-zaznamech-radek-ma-cisla-2026-10-06-lambda-1"></a>
#### Nový symbol mimo zmrazený inventář: `test_n3_hba1c_jen_v_zaznamech_radek_ma_cisla_2026_10_06.lambda#1`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `176` · **Původní název:** `test_n3_hba1c_jen_v_zaznamech_radek_ma_cisla_2026_10_06.lambda#1`

Lambda na ř. 176 uvnitř případu 7.6 (podle komentáře bod BE-4): pro `cs` nahradí v řetězci tečky čárkami a přiřadí se do `_c`. Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

<a id="novy-symbol-test-r1-7-rady-drobnosti-2026-10-06-test-n3-hba1c-jen-v-zaznamech-radek-ma-cisla-2026-10-06-lambda-2"></a>
#### Nový symbol mimo zmrazený inventář: `test_n3_hba1c_jen_v_zaznamech_radek_ma_cisla_2026_10_06.lambda#2`

**ID:** žádné (nový symbol, není klíčem C1) · **Umístění:** `176` · **Původní název:** `test_n3_hba1c_jen_v_zaznamech_radek_ma_cisla_2026_10_06.lambda#2`

Druhá lambda na ř. 176 uvnitř případu 7.6: pro `en` vrátí řetězec beze změny. Symbol není ve zmrazeném inventáři a na této stránce má jen popis.

## Modul 8: `test_r1_8_tisice_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_8_tisice_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.8 (DO-3): oddělovač tisíců podle jazyka reportu. Česky se tisíce oddělují mezerou, anglicky čárkou; hodnoty, prahy a výpočty se nemění. Podle komentáře z 28. 10. 2026 je česká mezera nezlomitelná (`&#160;`). Případy volají [`_tisice_r18`](../backend/report-popisky.md#symbol-1681fe5c6a6a0e7f) přímo a renderují modelová data modulu 10 (z modulu 10 importuje přímo `NASTAVENI`, [`_render`](#symbol-0155b1f8e14a7202) a [`_txt`](#symbol-897b31ab0f5be7a4)); podle docstringu má model práh kroků 7 500, relativní práh 10 186 a průměr 7 836. Vlastní pomocné definice modul nemá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní, bez asynchronních funkcí. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-afc8d18a5fed333f"></a>
#### 1. Helper tisíců: česky mezera, anglicky čárka

**ID:** `SYMBOL-afc8d18a5fed333f` · **Funkce:** `32–49` · **Zmrazený rozsah (historie):** `32–48` · **Původní název:** `test_helper_cz_mezera_en_carka_2026_10_07`

**Příprava:** Volá [`_tisice_r18`](../backend/report-popisky.md#symbol-1681fe5c6a6a0e7f) nejprve se zapnutým, potom s vypnutým přepínač desetinné čárky `rh._DESETINNA_CARKA_D89` (hodnota kontextové proměnné, po kontrole vrácená tokenem).

**Požadovaný assert contract:** Se zapnutou čárkou: 7500 → `7&#160;500`, 10186 → `10&#160;186`, 1234567 → `1&#160;234&#160;567`, 999 → `999` a 7836,5 → `7&#160;836,5`. S vypnutou: 7500 → `7,500`, 10186 → `10,186` a 7836,5 → `7,836.5`.

**Meze:** Jen tyto vstupy. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-6a2c45a1cd506857"></a>
#### 2. Helper tisíců nemění číslice

**ID:** `SYMBOL-6a2c45a1cd506857` · **Funkce:** `52–60` · **Zmrazený rozsah (historie):** `51–59` · **Původní název:** `test_helper_nemeni_hodnotu_2026_10_07`

**Příprava:** Pro hodnoty 0, 7, 999, 1000, 7836, 10186, 123456789 a 7836,25 volá [`_tisice_r18`](../backend/report-popisky.md#symbol-1681fe5c6a6a0e7f) se zapnutým přepínač desetinné čárky `rh._DESETINNA_CARKA_D89` (hodnota kontextové proměnné, po kontrole vrácená tokenem).

**Požadovaný assert contract:** Výsledek bez `&#160;` a s čárkou nahrazenou tečkou se rovná výchozímu textovému zápisu čísla v Pythonu.

**Meze:** Podle docstringu bez zaokrouhlení; test to dokládá jen pro těchto osm hodnot. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-2f8182414a02b83f"></a>
#### 3. Český render: kroky s mezerou v tisících

**ID:** `SYMBOL-2f8182414a02b83f` · **Funkce:** `66–72` · **Dekorátor:** ř. 65 · **Zmrazený rozsah (historie):** `65–71` · **Původní název:** `test_cz_kroky_tisice_mezerou_2026_10_07`

**Příprava:** Parametr `nastaveni` (tři nastavení z `NASTAVENI` modulu 10); text českého renderu z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Text obsahuje `kroky >7 500`, `(10 186)`, `30d: 7 836` a `za den: 7 836 kroků` a nemá `7,500`, `10,186` ani `7,836`.

**Meze:** `_txt` převádí nezlomitelnou mezeru na obyčejnou, takže test nerozliší druh mezery v HTML. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-66fb15eaf74efb06"></a>
#### 4. Anglický render: kroky s čárkou v tisících

**ID:** `SYMBOL-66fb15eaf74efb06` · **Funkce:** `76–82` · **Dekorátor:** ř. 75 · **Zmrazený rozsah (historie):** `75–81` · **Původní název:** `test_en_kroky_tisice_carkou_beze_zmeny_2026_10_07`

**Příprava:** Parametr `nastaveni` (tři nastavení z `NASTAVENI` modulu 10); text anglického renderu z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Text obsahuje `7,500`, `(10,186)` a `7,836` a nemá `7 500`, `10 186` ani `7 836`.

**Meze:** Jen tyto tři hodnoty. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-8-tisice-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_8_tisice_2026_10_06.py` · **Umístění:** `1–82` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.8 (7. 10. 2026, DO-3). Importuje `pytest`, `routers.report_html` jako `rh` a z modulu 10 jména `NASTAVENI`, `_render` a `_txt`. Konstanty `_NASTAVENI` a `_KROKY` (česká a anglická podoba čtyř údajů o krocích) nemají vlastní identitu. Pomocné funkce ani fixture modul nemá.

## Modul 9: `test_r1_9_pocitadla_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_9_pocitadla_2026_10_06.py`

Serverový modul hlídá podle docstringu bod R-1.9 (N-2, DO-2): počítadla dnů s daty jen za uzavřené dny období. Ve 14denní zprávě s daty i z dneška stálo „15 dní s daty“. Bez databáze se hlídají [`_r19_uzavrene_dny_z_daily`](../backend/report-zdroje-metadata.md#symbol-ca617c0124988a9c) (řádky Oury ve „Zdrojích“), [`_r19_uzavrene_dny_zdroju`](../backend/report-zdroje-metadata.md#symbol-cf4aaeef52d4c832) (aditivní `days_closed_r19` a věta `summary`; `days` a `state` jako vstup analýzy se nemají měnit) a šablona (řádek wearables a odznak „Oura Ring (Nd)“). Spánek a jídla podle docstringu hlídá databázová vrstva modulu 10. Pevné datum je 7. 10. 2026 v časovém pásmu `Europe/Prague`. Registr zdrojů se importuje jako `wsr`, data a render pro tři stavy wearables z `tests.test_wearables_report_three_states_2026_09_09` jako `w3`. Vlastní fixture [`setup_schema`](#symbol-61fb4012bba7feaa) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá; docstring uvádí běh `--noconftest`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; dva volají asynchronní funkci přes `asyncio.run`.

### Dohledatelné test cases

<a id="symbol-a776c7f2bdb13b7b"></a>
#### 1. Oura: z denních položek jen dny před dneškem

**ID:** `SYMBOL-a776c7f2bdb13b7b` · **Funkce:** `52–54` · **Původní název:** `test_r19_oura_daily_jen_uzavrene_dny_2026_10_07`

**Příprava:** Patnáct denních položek s daty 7. 10. 2026 a 14 dny zpět (včetně dneška); [`_r19_uzavrene_dny_z_daily`](../backend/report-zdroje-metadata.md#symbol-ca617c0124988a9c) s dosavadním počtem 15.

**Požadovaný assert contract:** Funkce vrátí 14.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-654957ab77823a9a"></a>
#### 2. Oura: bez seznamu zůstává dosavadní číslo

**ID:** `SYMBOL-654957ab77823a9a` · **Funkce:** `57–63` · **Původní název:** `test_r19_oura_daily_chybejici_seznam_necha_dosavadni_2026_10_07`

**Příprava:** [`_r19_uzavrene_dny_z_daily`](../backend/report-zdroje-metadata.md#symbol-ca617c0124988a9c) se seznamem `None`, s položkou s nečitelným datem a se dvěma platnými dny při dosavadním počtu 1.

**Požadovaný assert contract:** Bez seznamu i s nečitelným datem vrátí dosavadní 9; se dvěma dny vrátí dosavadní 1 (podle komentáře nikdy víc než dosavadní).

**Meze:** Podle komentáře jde o pravidlo DK11 (nic nezmizí potichu). Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-1abc2babb6650e5c"></a>
#### 3. Registr bere dnešek včetně, o mikrosekundu dřív včera

**ID:** `SYMBOL-1abc2babb6650e5c` · **Funkce:** `68–71` · **Původní název:** `test_r19_registr_local_dates_bere_dnesek_a_minus_mikrosekunda_vcera_2026_10_07`

**Příprava:** 14denní okno z [`_okno`](#symbol-faa3f29a05dd7a22); [`_local_dates`](../backend/registr-wearables.md#symbol-d844017d02f8818b) s koncem okna a s koncem zmenšeným o 1 µs.

**Požadovaný assert contract:** Lokální datum konce je 7. 10. 2026; o mikrosekundu dřív 6. 10. 2026.

**Meze:** Podle komentáře je to důvod nálezu N-2; test jen popisuje chování registru. Vazba: bez CALC karty (případ kontroluje převod hranic období na lokální data v registru zdrojů, ne výpočet popsaný kartou).

<a id="symbol-3e988c446a65d834"></a>
#### 4. Dny zdrojů: uzavřené v souhrnu i řádku

**ID:** `SYMBOL-3e988c446a65d834` · **Funkce:** `102–118` · **Původní název:** `test_r19_dny_zdroju_uzavrene_v_summary_a_radku_2026_10_07`

**Příprava:** Fixture `monkeypatch`; 14denní okno z [`_okno`](#symbol-faa3f29a05dd7a22); atrapy [`_FakeSpec`](#symbol-934b514973e23fd1) s 15 daty (včetně dneška) pro Ouru a Garmin dosazené přes [`_patch_specs`](#symbol-11dddf86f167562e); přehled z [`_prehled`](#symbol-3b36ebc484d70fdf) s 15 dny u obou; [`_r19_uzavrene_dny_zdroju`](../backend/report-zdroje-metadata.md#symbol-cf4aaeef52d4c832) s [`_Db`](#symbol-60fe6bf114a5ab28) a uživatelem 1 přes `asyncio.run`.

**Požadovaný assert contract:** Před voláním souhrn obsahuje `(15 dní s daty)`. Po volání ho nemá, `(14 dní s daty)` je v něm přesně dvakrát, oba zdroje mají `days_closed_r19` 14 a dvojice `state` a `days` obou zdrojů se nezměnily.

**Meze:** Atrapa počítá dny sama; skutečné dotazy registru se zde nevolají. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-143b2294f80e423f"></a>
#### 5. Dny zdrojů: chyba a vynechaný zdroj nechají dosavadní

**ID:** `SYMBOL-143b2294f80e423f` · **Funkce:** `121–133` · **Původní název:** `test_r19_dny_zdroju_chyba_a_vynechany_zdroj_necha_dosavadni_2026_10_07`

**Příprava:** Fixture `monkeypatch`; Oura s atrapou [`_FakeSpec`](#symbol-934b514973e23fd1), která vyvolá chybu, Garmin s druhou atrapou; přehled z [`_prehled`](#symbol-3b36ebc484d70fdf) s Ourou 15 dní a Garminem vynechaným (15 dní); volání přes [`_patch_specs`](#symbol-11dddf86f167562e) a [`_Db`](#symbol-60fe6bf114a5ab28).

**Požadovaný assert contract:** Oura má `days_closed_r19` 15 (podle komentáře fail-safe), Garmin 15 (vynechaný) a atrapa Garminu nebyla volána.

**Meze:** Jen tyto dva stavy. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-008b49d9bd6a492b"></a>
#### 6. Dny zdrojů bez přehledu nic nedělají

**ID:** `SYMBOL-008b49d9bd6a492b` · **Funkce:** `136–141` · **Původní název:** `test_r19_dny_zdroju_bez_prehledu_nic_nedela_2026_10_07`

**Příprava:** 14denní okno z [`_okno`](#symbol-faa3f29a05dd7a22); [`_r19_uzavrene_dny_zdroju`](../backend/report-zdroje-metadata.md#symbol-cf4aaeef52d4c832) s [`_Db`](#symbol-60fe6bf114a5ab28) nejprve s přehledem `None`, potom s přehledem bez zdrojů a se souhrnem `x`.

**Požadovaný assert contract:** První volání nesmí skončit výjimkou; po druhém je souhrn dál `x`.

**Meze:** Jiný výsledek prvního volání test nečte. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-650476a920899bae"></a>
#### 7. Šablona: řádek wearables a odznak Oury s uzavřenými dny

**ID:** `SYMBOL-650476a920899bae` · **Funkce:** `164–170` · **Původní název:** `test_r19_sablona_radek_wearables_a_odznak_oury_2026_10_07`

**Příprava:** `advanced` z [`_adv_oura`](#symbol-dc5425f85b923afc) s 15 dny včetně dneška a 14 uzavřenými; HTML z [`_render`](soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-063804ba63321d35).

**Požadovaný assert contract:** HTML obsahuje `používá &#8212; 14 dní s daty` a `Oura Ring (14d)` a nemá `používá &#8212; 15 dní s daty` ani `Oura Ring (15d)`.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-ac23ddc190a10753"></a>
#### 8. Šablona: stará data bez pole beze změny

**ID:** `SYMBOL-ac23ddc190a10753` · **Funkce:** `173–177` · **Původní název:** `test_r19_sablona_stara_data_bez_pole_beze_zmeny_2026_10_07`

**Příprava:** `advanced` z [`_adv_oura`](#symbol-dc5425f85b923afc) s 12 dny a bez `days_closed_r19`; HTML z [`_render`](soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-063804ba63321d35).

**Požadovaný assert contract:** HTML obsahuje `používá &#8212; 12 dní s daty` a `Oura Ring (12d)`.

**Meze:** Podle komentáře jde o zpětnou kompatibilitu. Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-9-pocitadla-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_9_pocitadla_2026_10_06.py` · **Umístění:** `1–177` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.9 (7. 10. 2026, N-2 / DO-2), zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` (nečteno). Importuje `asyncio`, `datetime`, `zoneinfo.ZoneInfo`, `pytest`, `routers.export_report` jako `er`, `services.wearable_source_registry` jako `wsr` a testový modul wearables jako `w3`. Konstanty `_TZ` a `_DNES` nemají vlastní identitu.

<a id="symbol-61fb4012bba7feaa"></a>
#### `setup_schema`

**ID:** `SYMBOL-61fb4012bba7feaa` · **Umístění:** `34–35` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-faa3f29a05dd7a22"></a>
#### `_okno`

**ID:** `SYMBOL-faa3f29a05dd7a22` · **Umístění:** `42–47` · **Role:** pomocná definice

Bez vstupů. Vrátí začátek a konec 14denního okna v UTC: od místní půlnoci 14 dní před 7. 10. 2026 do místní půlnoci 7. 10. 2026 v `Europe/Prague` (podle docstringu jako v jádru reportu). Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-934b514973e23fd1"></a>
#### `_FakeSpec`

**ID:** `SYMBOL-934b514973e23fd1` · **Umístění:** `74–85` · **Role:** pomocná definice

Atrapa specifikace zdroje s metodou `count_data_days` jako v registru; drží seznam dnů, příznak chyby a záznam volání. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 4, 5).

<a id="symbol-f50833134477c352"></a>
#### `_FakeSpec.__init__` (metoda)

**ID:** `SYMBOL-f50833134477c352` · **Umístění:** `77–78` · **Role:** pomocná definice · **Vlastník:** [`_FakeSpec`](#symbol-934b514973e23fd1)

Vstupy: seznam dnů a jménem příznak `chyba` (výchozí ne). Uloží je a založí prázdný seznam `volani`.

<a id="symbol-341d049b91ad4772"></a>
#### `_FakeSpec.count_data_days` (metoda)

**ID:** `SYMBOL-341d049b91ad4772` · **Umístění:** `80–85` · **Role:** pomocná definice · **Vlastník:** [`_FakeSpec`](#symbol-934b514973e23fd1)

Asynchronní; vstupy jako v registru (databáze, uživatel, začátek a konec období, časové pásmo). Konec období připíše do `volani`; s příznakem chyby vyvolá `RuntimeError` se simulovanou chybou databáze. Jinak převede meze na lokální data přes [`_local_dates`](../backend/registr-wearables.md#symbol-d844017d02f8818b) a vrátí počet dnů seznamu v uzavřeném intervalu.

<a id="symbol-60fe6bf114a5ab28"></a>
#### `_Db`

**ID:** `SYMBOL-60fe6bf114a5ab28` · **Umístění:** `88–90` · **Role:** pomocná definice

Atrapa databázové session s jedinou metodou `rollback`. Podle výskytu jména ve zdroji ho používají 3 z 8 případů modulu (č. 4, 5, 6).

<a id="symbol-f240b5cff2482a55"></a>
#### `_Db.rollback` (metoda)

**ID:** `SYMBOL-f240b5cff2482a55` · **Umístění:** `89–90` · **Role:** pomocná definice · **Vlastník:** [`_Db`](#symbol-60fe6bf114a5ab28)

Asynchronní; nic nedělá a vrátí `None`.

<a id="symbol-3b36ebc484d70fdf"></a>
#### `_prehled`

**ID:** `SYMBOL-3b36ebc484d70fdf` · **Umístění:** `93–95` · **Role:** pomocná definice

Vstupy: počty dnů podle zdroje a volitelně vynechané zdroje. Vrátí přehled z [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) pro vlastnictví z [`_own`](soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-2c3d8e919d9b6944) (Oura a Garmin ano, Health Connect neurčeno). Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 4, 5).

<a id="symbol-11dddf86f167562e"></a>
#### `_patch_specs`

**ID:** `SYMBOL-11dddf86f167562e` · **Umístění:** `98–99` · **Role:** pomocná definice

Vstupy: fixture `monkeypatch` a slovník atrap. Nahradí [`spec_for`](../backend/registr-wearables.md#symbol-9076b48708ed9b3e) lambdou, která vrátí atrapu ze slovníku podle klíče zdroje. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 4, 5).

<a id="symbol-dc5425f85b923afc"></a>
#### `_adv_oura`

**ID:** `SYMBOL-dc5425f85b923afc` · **Umístění:** `146–161` · **Role:** pomocná definice

Vstupy: počet dní Oury včetně dneška a počet uzavřených dní (nebo `None`). Vezme přehled z [`_overview`](soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-a5bb035930eca418) jen s Ourou; zadaný počet uzavřených dní zapíše do `days_closed_r19` zdroje Oura. `advanced` začne z [`_adv_no_wearables`](soukromi-hesla-v-archivu-odhlaseni-tokeny-wearables-a-widget.md#symbol-928579301df76d35), doplní přehled, `data_sources_used` z [`_build_data_sources_used`](../backend/report-zdroje-metadata.md#symbol-567b436e5747be35) (Oura s uzavřenými dny, jinak s dny včetně dneška; 42 jídel, 14 dní, CGM 90 %, zdroj `dexcom`) a blok `oura` s počtem dní včetně dneška. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 7, 8).

## Modul 10: `test_r1_sanity_renderu_2026_10_06.py`

**Zdroj:** `backend/tests/test_r1_sanity_renderu_2026_10_06.py`

Serverový modul je podle docstringu sanity test R-1.T renderu reportu pro lékaře. Kontroluje invarianty 1–12 (vztahy mezi čísly a přítomnost nebo nepřítomnost vět), ne konkrétní znění, aby přežil přeformulování textů v bodech R-1.1 až R-1.9. Vrstva bez databáze renderuje přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) modelová data: deterministickou řadu CGM za 14 dní po 5 min (z [`_hodnota`](#symbol-f4b51c96afe19cd0) a [`_cgm_rows`](#symbol-3d9ba0c945e8f7a2)) prohnanou čistými funkcemi `export_report` a ručně doplněné sekce `advanced`, vždy pro tři nastavení cíle (`vlastni_3_6` 3,6–9,0, `vlastni_4_4` 4,4–8,0, `standard` 3,9–10,0) a dva jazyky. Data a HTML ukládají [`_model`](#symbol-2777eb56c97d1ba1) a [`_render`](#symbol-0155b1f8e14a7202) do mezipaměti modulu. Databázová vrstva (marker `db`, tři asynchronní případy) jde celou cestou [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba) nad daty z [`_seed_db`](#symbol-aa3bd5ad78ec772d); podle docstringu se lokálně nespouští a invarianty 2 a 3 jsou jen v ní. Podle docstringu měly invarianty, které na verzi R-1.0 selhávaly, značku xfail; podle komentářů ji body R-1.1 až R-1.9 odstranily a žádný parametr ji dnes nedostává (`_vsechna` se volá bez `pada_kdyz` a slovník `_DNES_V_RENDERU_7` je prázdný, `{}`). Modul slouží jako knihovna modulům 1, 3–8 této stránky (importují ho přímo). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Tři asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `55b361347`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-f74e6b4302ed7497"></a>
#### 1. Invariant 1: „z toho“ není větší než celek

**ID:** `SYMBOL-f74e6b4302ed7497` · **Funkce:** `334–340` · **Dekorátor:** ř. 333 · **Původní název:** `test_inv01_z_toho_neni_vetsi_nez_celek_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); dvojice z [`_dvojice_z_toho`](#symbol-b70b1659d0e6e63a) nad [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** Mimo `vlastni_3_6` jsou dvojice aspoň tři; u žádné dvojice není část větší než celek o víc než 1e-9.

**Meze:** U `vlastni_3_6` může být dvojic i nula (podle komentáře se „z toho … 3,9“ při dolní mezi pod 3,9 netiskne). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-65d068a3673420fb"></a>
#### 2. Invariant 4: šipka TIR ve stejném měřítku

**ID:** `SYMBOL-65d068a3673420fb` · **Funkce:** `355–365` · **Dekorátor:** ř. 354 · **Původní název:** `test_inv04_sipka_tir_stejne_meritko_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); HTML z [`_render`](#symbol-0155b1f8e14a7202) a data z [`_model`](#symbol-2777eb56c97d1ba1). Karta TIR podle regulárního výrazu `_KARTA_TIR`, text karty přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Model: TIR každého měsíce trendu se rovná `tir_std_pct`. Karta TIR existuje a v jejím textu není šipka `↑` ani `↓` s číslem o absolutní hodnotě aspoň 0,5 (převod přes [`_f`](#symbol-31d4483912468330)).

**Meze:** Kartu vymezuje začátek další karty, jinak 3 000 znaků. Malou šipku pod 0,5 test připouští. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-f3fec550c9ea9ad7"></a>
#### 3. Invariant 5: česky tisíce bez čárky

**ID:** `SYMBOL-f3fec550c9ea9ad7` · **Funkce:** `384–387` · **Dekorátor:** ř. 383 · **Zmrazený rozsah (historie):** `382–385` · **Původní název:** `test_inv05_cz_tisice_bez_carky_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) jen pro `cs` (tři nastavení); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Regulární výraz `_TISICE_CARKOU` (jedna až tři číslice začínající nenulou, čárka a tři číslice, bez předchozí číslice, tečky, čárky nebo minusu a bez navazující číslice či čárky) se v textu nenajde.

**Meze:** Podle komentáře 1423 (28. 10. 2026) nesmí chytit korelaci se třemi desetinnými místy; citace „[1,4]“ odstraní `_txt`. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-5d490e365e5c3582"></a>
#### 4. Invariant 5: česky žádné „o 0,0“ u rozdílu

**ID:** `SYMBOL-5d490e365e5c3582` · **Funkce:** `393–396` · **Dekorátor:** ř. 392 · **Zmrazený rozsah (historie):** `391–394` · **Původní název:** `test_inv05_cz_zadne_o_0_0_u_rozdilu_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) jen pro `cs` (tři nastavení); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Výraz `o 0,0` nebo `o 0.0` (případně se znaménkem a bez další číslice) v textu není.

**Meze:** Podle modelu je rozdíl víkendu proti pracovním dnům 0,0 a 0,1. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-8dcb6ae9d6b7c0a0"></a>
#### 5. Invariant 6: stravovací okno bez „probrat“

**ID:** `SYMBOL-8dcb6ae9d6b7c0a0` · **Funkce:** `412–416` · **Dekorátor:** ř. 411 · **Zmrazený rozsah (historie):** `410–414` · **Původní název:** `test_inv06_stravovaci_okno_bez_probrat_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); data z [`_model`](#symbol-2777eb56c97d1ba1), podsekce s kotvou grafu `ewChart` z [`_podsekce`](#symbol-19ce32b05b376dba) nad [`_render`](#symbol-0155b1f8e14a7202), text přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Model: |r| korelace pozdního jídla je pod 0,1 a podíl nocí s hyperglykémií po pozdním jídle (D8-6) je 0. Výraz `_PROBRAT` (`probrat s lekarem`, `s lekarem probrat` nebo `discuss` … `clinician`) se v podsekci nenajde.

**Meze:** Jen modelová data bez nálezu. Vazba: [CALC-REPORT-EATING-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-9cb764eebc85a00e"></a>
#### 6. Invariant 6: víkend bez hypotézy

**ID:** `SYMBOL-9cb764eebc85a00e` · **Funkce:** `420–422` · **Dekorátor:** ř. 419 · **Zmrazený rozsah (historie):** `418–420` · **Původní název:** `test_inv06_vikend_hypoteza_jen_nad_prahem_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); podsekce s entitou `&#128188;` z [`_podsekce`](#symbol-19ce32b05b376dba) nad [`_render`](#symbol-0155b1f8e14a7202), text přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Výraz `_HYPOTEZA` (`naznac`, `naznač`, `indicat`, `suggest`, bez ohledu na velikost písmen) se v podsekci nenajde.

**Meze:** Model má rozdíl pod prahem; „nad prahem“ z názvu tento případ nezkouší (viz modul 3). Vazba: [CALC-REPORT-WEEKDAY-WEEKEND](../../technika/report-heatmap-aktivita.md).

<a id="symbol-98333dfbd8b0b38c"></a>
#### 7. Invariant 7: zakázané řetězce v HTML

**ID:** `SYMBOL-98333dfbd8b0b38c` · **Funkce:** `497–500` · **Dekorátor:** ř. 496 · **Zmrazený rozsah (historie):** `495–498` · **Původní název:** `test_inv07_zakazane_retezce_2026_10_06`

**Příprava:** Parametry `zid,vzor,nastaveni,locale` z [`_params_7`](#symbol-833ffba42eb29bda): 26 položek `ZAKAZANE` (žargon R-1.6, dlaždice „Doporuceni“ R-1.5 a 17 rozkazovacích pokynů N-4 bodu R-1.7) × tři nastavení × dva jazyky; vzor v jazyce renderu. HTML z [`_render`](#symbol-0155b1f8e14a7202) s rozbalenými entitami přes [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Vzor se v celém HTML (i v atributech) nenajde (bez ohledu na velikost písmen).

**Meze:** Slovník `_DNES_V_RENDERU_7` je prázdný (`{}`, podle komentáře po bodech R-1.5 až R-1.7), takže žádný parametr nemá xfail. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-0ec48c03b4148344"></a>
#### 8. Invariant 8: počet hypoglykémií všude stejný

**ID:** `SYMBOL-0ec48c03b4148344` · **Funkce:** `514–526` · **Dekorátor:** ř. 513 · **Zmrazený rozsah (historie):** `512–524` · **Původní název:** `test_inv08_pocet_hyp_shrnuti_tabulka_bloky_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4), počet `hypo_count` z [`_model`](#symbol-2777eb56c97d1ba1), součty z [`_soucet`](#symbol-f43c5ac809817d6a).

**Požadovaný assert contract:** Model má víc než 20 hypoglykémií. Počty z primárního nálezu (`celkem N hypo`), nadpisu tabulky (`(N celkem)`) a paty tabulky (`Celkem: N`, anglicky obdobně) jsou aspoň tři a všechny rovny `hypo_count`. Pro karty bloků (`N × hypo`) i lékařský souhrn (`Hypo úseky Nx`) je výskytů pět a jejich součet se rovná `hypo_count`.

**Meze:** Počet bloků dne pět je pevný v testu. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-546a34ef7a4a99be"></a>
#### 9. Invariant 8: TBR v souhrnu se rovná tabulce

**ID:** `SYMBOL-546a34ef7a4a99be` · **Funkce:** `530–540` · **Dekorátor:** ř. 529 · **Zmrazený rozsah (historie):** `528–538` · **Původní název:** `test_inv08_tbr_shrnuti_rovna_se_tabulce_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4), `cgm.tbr1_percent` z [`_model`](#symbol-2777eb56c97d1ba1) s jedním desetinným místem; před porovnáním se kontext skládá přes [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Údaje `TBR` nebo `TBR1` celého období (bez těch, za nimiž následuje `Hypo`, a bez těch, před nimiž do 12 znaků stojí noc, night, den nebo day) jsou aspoň tři; údaj tabulky `Pod 3,9 celkem (…) N %` (EN `Below 3.9 total`) je právě jeden; po převodu čárky na tečku jsou všechny rovny `tbr1_percent`.

**Meze:** Shoda se ověřuje na jedno desetinné místo. Vazba: bez CALC karty (případ kontroluje shodu téhož čísla na více místech renderu, ne výpočet).

<a id="symbol-f542313912b2245b"></a>
#### 10. Invariant 8: TAR epizody celkem = bloky

**ID:** `SYMBOL-f542313912b2245b` · **Funkce:** `544–551` · **Dekorátor:** ř. 543 · **Zmrazený rozsah (historie):** `542–549` · **Původní název:** `test_inv08_tar_epizody_celkem_rovna_se_bloky_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4), `tar_episodes` z [`_model`](#symbol-2777eb56c97d1ba1), součty z [`_soucet`](#symbol-f43c5ac809817d6a).

**Požadovaný assert contract:** Údaj `N epizod celkem` (EN `episodes in total`) je právě jeden a rovná se počtu epizod modelu. Pro `N × hyper` i `Hyper Nx` je výskytů pět a součet se rovná počtu epizod.

**Meze:** Počet bloků dne pět je pevný v testu. Vazba: [CALC-REPORT-BLOKY](../../medicina/report-semafory.md).

<a id="symbol-400f1f35bab326a8"></a>
#### 11. Invariant 8: TDD = rychlý + bazál

**ID:** `SYMBOL-400f1f35bab326a8` · **Funkce:** `555–561` · **Dekorátor:** ř. 554 · **Zmrazený rozsah (historie):** `553–559` · **Původní název:** `test_inv08_tdd_rovna_se_rychly_plus_bazal_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4).

**Požadovaný assert contract:** Trojic „TDD U … R (Rapid) + B (Bazal, Basal)“ je aspoň dvě a u každé se TDD liší od součtu rychlého a bazálního inzulinu nejvýš o 0,1 (převod přes [`_f`](#symbol-31d4483912468330)).

**Meze:** Kde trojice v reportu stojí, test neurčuje. Vazba: [CALC-REPORT-TDD-SUMMARY](../../technika/report-souhrnne-ukazatele.md).

<a id="symbol-780b5ad45fdc62f4"></a>
#### 12. Invariant 9: anglicky bez češtiny

**ID:** `SYMBOL-780b5ad45fdc62f4` · **Funkce:** `569–572` · **Dekorátor:** ř. 568 · **Zmrazený rozsah (historie):** `567–570` · **Původní název:** `test_inv09_en_bez_cestiny_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) jen pro `en` (tři nastavení); [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) importovaný uvnitř případu; HTML z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** Seznam nálezů češtiny je prázdný.

**Meze:** Co se počítá za češtinu, popisuje přijatá reference helperu. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-2dc4b72707b52ede"></a>
#### 13. Invariant 9: anglicky bez desetinných čárek

**ID:** `SYMBOL-2dc4b72707b52ede` · **Funkce:** `576–579` · **Dekorátor:** ř. 575 · **Zmrazený rozsah (historie):** `574–577` · **Původní název:** `test_inv09_en_bez_desetinne_carky_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) jen pro `en` (tři nastavení); [`_carky`](backend-report-d8-zamer-wearables-deid-a-pizza-efekt.md#symbol-7e60c29e3e864631) importovaný uvnitř případu; HTML z [`_render`](#symbol-0155b1f8e14a7202).

**Požadovaný assert contract:** Seznam nálezů desetinné čárky je prázdný.

**Meze:** Co se počítá za desetinnou čárku, popisuje přijatá reference helperu. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-d5bad05ce9c04e6d"></a>
#### 14. Invariant 10: oříznutá tabulka říká „20 z N“

**ID:** `SYMBOL-d5bad05ce9c04e6d` · **Funkce:** `594–599` · **Dekorátor:** ř. 590–593 · **Zmrazený rozsah (historie):** `592–597` · **Původní název:** `test_inv10_oriznuta_tabulka_rika_20_z_n_2026_10_06`

**Příprava:** Parametry `seznam,klic` (TAR mezinárodně, TAR nad cílem, hypoglykemické příhody) a `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd); seznam z [`_model`](#symbol-2777eb56c97d1ba1), text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7).

**Požadovaný assert contract:** Když seznam chybí nebo má nejvýš 20 položek, případ se přeskočí (`pytest.skip`). Jinak text obsahuje `20 z N`, `20 of N` nebo `20 / N` s délkou seznamu.

**Meze:** Ke které tabulce poznámka patří, test neověřuje; kolik kombinací se přeskočí, závisí na modelu. Vazba: bez CALC karty (případ kontroluje tištěný text, popisek nebo jazyk, ne výpočet).

<a id="symbol-75033e80132887ad"></a>
#### 15. Invariant 11: věta o směru jen mimo nulu

**ID:** `SYMBOL-75033e80132887ad` · **Funkce:** `637–645` · **Dekorátor:** ř. 636 · **Zmrazený rozsah (historie):** `635–643` · **Původní název:** `test_inv11_korelace_smer_jen_mimo_nulu_2026_10_06`

**Příprava:** Parametry `kid,nastaveni,locale` z [`_params_11`](#symbol-6838dd24e63b2f01) (spánek, kroky a pozdní jídlo × tři nastavení × dva jazyky); r a n z [`_model`](#symbol-2777eb56c97d1ba1), meze z [`interval_korelace`](../backend/report-souvislosti.md#symbol-1512ecf72eb48a74); úsek přes [`_sekce`](#symbol-74ac48c3607fb768) nebo u pozdního jídla [`_podsekce`](#symbol-19ce32b05b376dba) nad [`_render`](#symbol-0155b1f8e14a7202); věty z [`_vety_se_smerem`](#symbol-35face0d99b13969).

**Požadovaný assert contract:** Model: interval obsahuje nulu. V úseku není žádná věta se směrem.

**Meze:** Jen modelová data s intervalem přes nulu; věty se směrem při jisté souvislosti zkouší modul 4. Vazba: [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-7996359f79c464e9"></a>
#### 16. Invariant 12: procento proti cíli bez zaokrouhlení na hranici

**ID:** `SYMBOL-7996359f79c464e9` · **Funkce:** `661–669` · **Dekorátor:** ř. 660 · **Zmrazený rozsah (historie):** `659–667` · **Původní název:** `test_inv12_procento_proti_cili_bez_zaokrouhleni_na_hranici_2026_10_06`

**Příprava:** Parametry `nastaveni,locale` z [`_vsechna`](#symbol-16b552164a91acdd) (tři nastavení × `cs`, `en`); text z [`_render`](#symbol-0155b1f8e14a7202) přes [`_txt`](#symbol-897b31ab0f5be7a4); dvojice „X % … cíl pod Y %“ podle výrazu `_X_CIL`, převod přes [`_f`](#symbol-31d4483912468330).

**Požadovaný assert contract:** Dvojice existuje aspoň jedna; žádná nemá celé číslo X rovné Y a žádná s X menším než Y nemá v úseku `nad cilem` ani `above target`.

**Meze:** Podle komentáře model nese noční TBR 4,5 %; skutečnou hodnotu z textu test nezná. Vazba: bez CALC karty (případ kontroluje formát čísla nebo tvar slova, ne výpočet).

<a id="symbol-fd40d91afd0246e1"></a>
#### 17. Invariant 2 (databáze): kvalita dat bez procent nad 100

**ID:** `SYMBOL-fd40d91afd0246e1` · **Funkce:** `792–797` · **Dekorátor:** ř. 790–791 · **Zmrazený rozsah (historie):** `790–795` · **Původní název:** `test_inv02_db_kvalita_dat_zadne_procento_nad_100_2026_10_06`

**Příprava:** Marker `db`; parametr `locale`; fixture `db` a `test_user` z conftestu; HTML z [`_render_db`](#symbol-12ba5a9283c32923).

**Požadovaný assert contract:** Odznaky kvality dat podle výrazu `_ODZNAK` existují a žádné procento v nich není větší než 100.

**Meze:** Vyžaduje databázi; podle docstringu se lokálně nespouští. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje vztah čísel v renderu celé cesty s databází, ne jednu výpočetní kartu).

<a id="symbol-9d0e9029a2ab14ed"></a>
#### 18. Invariant 3 (databáze): počítadla v mezích období

**ID:** `SYMBOL-9d0e9029a2ab14ed` · **Funkce:** `825–856` · **Dekorátor:** ř. 823–824 · **Zmrazený rozsah (historie):** `823–854` · **Původní název:** `test_inv03_db_pocitadla_v_mezich_obdobi_2026_10_06`

**Příprava:** Marker `db`; parametr `locale`; fixture `db` a `test_user`; HTML z [`_render_db`](#symbol-12ba5a9283c32923), text přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7) bez počtů analýz podle `_N_ANALYZY_R19`; meze období z [`_export_period_bounds`](../backend/report-vynechani-sestaveni.md#symbol-1a29b51e0ba3a6a9).

**Požadovaný assert contract:** Počítadla `_POCITADLA_INV03` („N dní / nocí s daty“, „(Nd)“, „(N nocí)“) existují a největší je nejvýš 14. V HTML je řádek jídel ve „Zdrojích“ (entita `&#127860;` a „(Nx)“) a N se rovná počtu nesmazaných jídel uživatele v období podle dotazu do databáze.

**Meze:** Podle docstringu je invariant zúžený: n korelací, holé „N nocí“ ve spánkových sekcích a „Složení spánku (N nocí)“ nehlídá. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-SOURCE-DISPLAY](../../technika/report-zdroje-a-provenience.md).

<a id="symbol-e1335c2ae10dd1cb"></a>
#### 19. Invariant 1 (databáze): bez „z toho … 3,9“ při mezi 3,6

**ID:** `SYMBOL-e1335c2ae10dd1cb` · **Funkce:** `860–872` · **Dekorátor:** ř. 859 · **Zmrazený rozsah (historie):** `858–870` · **Původní název:** `test_inv01_db_z_toho_neni_vetsi_nez_celek_2026_10_06`

**Příprava:** Marker `db`; fixture `db` a `test_user`; české HTML z [`_render_db`](#symbol-12ba5a9283c32923) (cíl 3,6–9,0); dvojice z [`_dvojice_z_toho`](#symbol-b70b1659d0e6e63a).

**Požadovaný assert contract:** Žádná dvojice nemá část větší než celek a dvojic není vůbec; text (přes [`_txt`](#symbol-897b31ab0f5be7a4) a [`_fold`](#symbol-9ee2d0fb5539ddc7)) obsahuje `pod 3,9 (mezinarodne):`.

**Meze:** Podle docstringu jde databázová cesta přes týž `_build_html` jako vrstva bez databáze. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-r1-sanity-renderu-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_r1_sanity_renderu_2026_10_06.py` · **Umístění:** `1–872` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: R-1.T (6. 10. 2026), zadání `docs/audit-overeni-2026-10-02/PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` a příloha A (nečteno). Importuje `html`, `math`, `re`, `unicodedata`, `datetime`, `SimpleNamespace`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `services.denni_okna` a `services.glucose_stats` jako `gs`. Konstanty a mezipaměti (`UTC`, `_KONEC`, `_DNI`, `NASTAVENI`, `LOCALES`, `_DATA`, `_HTML`, regulární výrazy a seznamy invariantů) nemají vlastní identitu.

<a id="symbol-f4b51c96afe19cd0"></a>
#### `_hodnota`

**ID:** `SYMBOL-f4b51c96afe19cd0` · **Umístění:** `60–81` · **Role:** pomocná definice

Vstup: místní čas. Deterministická glykémie: základ 7,6 + 2,6 · sin((hodina − 6) / 24 · 2π), pak postupně přepisy (pozdější vyhrává): 2–3 h 3,75; dny dělitelné 3 ve 3:00–3:30 2,8; sudé dny ve 23:00–23:30 3,7; liché dny ve 22:00–22:45 11,2; dny dělitelné 4 v 10:00–10:30 3,7; dny dělitelné 7 v 16:00–16:30 3,3; 13–14 h 14,6; 18:30–19:15 11,5. Vrátí hodnotu plus 0,05 · sin(minuta) zaokrouhlenou na dvě místa. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_cgm_rows`](#symbol-3d9ba0c945e8f7a2). Jiný modul této stránky ho nevolá.

<a id="symbol-3d9ba0c945e8f7a2"></a>
#### `_cgm_rows`

**ID:** `SYMBOL-3d9ba0c945e8f7a2` · **Umístění:** `84–90` · **Role:** pomocná definice

Bez vstupů. Od 14 dní před koncem období (5. 10. 2026 22:00 UTC) do konce po 5 min vytvoří řádky s časem a hodnotou z [`_hodnota`](#symbol-f4b51c96afe19cd0) pro místní čas z [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_data`](#symbol-601dc8f335de7dc5). Jiný modul této stránky ho nevolá.

<a id="symbol-8f3dce5a08f9a1b1"></a>
#### `_mesic`

**ID:** `SYMBOL-8f3dce5a08f9a1b1` · **Umístění:** `93–96` · **Role:** pomocná definice

Vstupy: popisek měsíce a TIR. Vrátí měsíc trendu s daty, GMI 7,0, CV 33,0, průměrem 8,0, TDD 50,0, dvěma hypoglykémiemi a pokrytím 95,0 %. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_data`](#symbol-601dc8f335de7dc5). Jiný modul této stránky ho nevolá.

<a id="symbol-601dc8f335de7dc5"></a>
#### `_data`

**ID:** `SYMBOL-601dc8f335de7dc5` · **Umístění:** `99–230` · **Role:** pomocná definice

Vstupy: meze cíle a jazyk (výchozí `cs`). Z řady [`_cgm_rows`](#symbol-3d9ba0c945e8f7a2) spočítá časové váhy ([`vahy_casem`](../backend/glykemicka-knihovna.md#symbol-12735b876e637780)), pásma pro cíl a pro 3,9–10,0 ([`glucose_band_percentages`](../backend/glykemicka-knihovna.md#symbol-f5cda6594e02c0e6)), průměr, SD a CV ([`mean_sd_cv`](../backend/glykemicka-knihovna.md#symbol-a9a2f2ce36c7950d)), statistiky nočního bloku, pozdního večera a dne ([`_calc_block_stats`](../backend/report-korekce-jidla-bloky.md#symbol-d5ab22db28e17d1a)), hypoglykémie a úroveň 2 ([`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), [`detect_hypo_events_uroven2`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5da2e7c58d17e232)), noční bezpečnost ([`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7)) a TAR epizody ve dvou měřítkách ([`hyper_epizody_dve_meritka`](../backend/report-tar-rebound.md#symbol-ce8e8ba98a1de9b1)). Sestaví `advanced`: profil (84 kg, 180 cm, dospělý, jídla 8–19 h), bloky, hypoglykémie s frekvencí ([`hypo_frekvence_za_tyden_mereni`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5431e3bf56fc6a2c)), rizikové bloky ([`_calc_hypo_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-a5507ad675fdd408), [`_calc_tar_risk_blocks`](../backend/report-numerika-a-bloky.md#symbol-251f14f78718f27e)), trend tří měsíců z [`_mesic`](#symbol-8f3dce5a08f9a1b1) se stejným mezinárodním TIR, stravovací okno bez nálezu (r 0,05), pracovní dny a víkend (rozdíl 0,0 a 0,1), kroky (práh 7 500, průměr 7 836, relativní práh 10 186), spánek (r −0,45, n 15), aktivitu (r 0,12, n 14), HbA1c 7,1 jen v záznamech, noční TBR bazálu 4,5 %, stacking bez dat, statistiky kalkulačky, zdroje výživy (42 jídel), žebříček jídel a dávky podle kategorie. V kontextu jazyka reportu doplní mapu týdne ([`_calc_heatmap`](../backend/report-semafory.md#symbol-071350c80edc8b3f)), její vzorce ([`_calc_heatmap_patterns`](../backend/report-heatmap-aktivita.md#symbol-de0aac00f3432fc8)), TAR clustery ([`_detect_tar_clusters`](../backend/report-heatmap-aktivita.md#symbol-a2156c700a2f0145)) a vzorce ([`_detect_patterns`](../backend/report-vzorce-a-stres.md#symbol-edd14d1c514b7075)). Vrátí [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_model`](#symbol-2777eb56c97d1ba1). Jiný modul této stránky ho nevolá.

<a id="symbol-2777eb56c97d1ba1"></a>
#### `_model`

**ID:** `SYMBOL-2777eb56c97d1ba1` · **Umístění:** `237–242` · **Role:** pomocná definice

Vstupy: název nastavení a jazyk. Meze vezme z `NASTAVENI`, data z [`_data`](#symbol-601dc8f335de7dc5) uloží do mezipaměti `_DATA` a vrátí je. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 2, 5, 8, 9, 10, 14, 15); dále helper [`_render`](#symbol-0155b1f8e14a7202). Z dalších modulů této stránky ho podle výskytu jména volají moduly 1, 3, 4, 5 a 6 (přes import modulu).

<a id="symbol-0155b1f8e14a7202"></a>
#### `_render`

**ID:** `SYMBOL-0155b1f8e14a7202` · **Umístění:** `245–250` · **Role:** pomocná definice

Vstupy: název nastavení a jazyk. HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`_model`](#symbol-2777eb56c97d1ba1) uloží do mezipaměti `_HTML` a vrátí ho. Podle výskytu jména ve zdroji ho používá 16 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16). Z dalších modulů této stránky ho podle výskytu jména volají moduly 1, 6, 7 a 8 (přes import modulu).

<a id="symbol-897b31ab0f5be7a4"></a>
#### `_txt`

**ID:** `SYMBOL-897b31ab0f5be7a4` · **Umístění:** `260–267` · **Role:** pomocná definice

Vstup: HTML. Vrátí viditelný text: bez bloků `script` a `style`, značky nahradí mezerou, rozbalí entity, seznamy citací typu „[1,4]“ nahradí `[]` a sloučí bílé znaky do jedné mezery. Podle výskytu jména ve zdroji ho používá 13 z 19 případů modulu (č. 2, 3, 4, 5, 6, 8, 9, 10, 11, 14, 16, 18, 19); dále helpery [`_dvojice_z_toho`](#symbol-b70b1659d0e6e63a), [`_vety_se_smerem`](#symbol-35face0d99b13969). Z dalších modulů této stránky ho podle výskytu jména volají moduly 1, 3, 4, 7 a 8 (přes import modulu).

<a id="symbol-9ee2d0fb5539ddc7"></a>
#### `_fold`

**ID:** `SYMBOL-9ee2d0fb5539ddc7` · **Umístění:** `270–272` · **Role:** pomocná definice

Vstup: text. Vrátí text bez diakritiky (normalizace NFKD bez kombinujících znaků). Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 5, 6, 7, 9, 14, 18, 19); dále helper [`_vety_se_smerem`](#symbol-35face0d99b13969). Z dalších modulů této stránky ho podle výskytu jména volají moduly 1, 3, 5, 6 a 7 (přes import modulu).

<a id="symbol-31d4483912468330"></a>
#### `_f`

**ID:** `SYMBOL-31d4483912468330` · **Umístění:** `275–276` · **Role:** pomocná definice

Vstup: text čísla. Vrátí desetinné číslo po nahrazení čárky tečkou. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 2, 11, 16); dále helper [`_dvojice_z_toho`](#symbol-b70b1659d0e6e63a). Jiný modul této stránky ho nevolá.

<a id="symbol-74ac48c3607fb768"></a>
#### `_sekce`

**ID:** `SYMBOL-74ac48c3607fb768` · **Umístění:** `279–284` · **Role:** pomocná definice

Vstupy: HTML a kotva. Vrátí blok sekce od posledního začátku sekce před kotvou po začátek další sekce nebo konec; chybějící kotva vyvolá `ValueError`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 15). Z dalších modulů této stránky ho podle výskytu jména volá modul 4 (přes import modulu).

<a id="symbol-19ce32b05b376dba"></a>
#### `_podsekce`

**ID:** `SYMBOL-19ce32b05b376dba` · **Umístění:** `287–293` · **Role:** pomocná definice

Vstupy: HTML a kotva. Vrátí úsek od posledního nadpisu podsekce před kotvou po další nadpis podsekce nebo sekci, jinak do konce. Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 5, 6, 15). Z dalších modulů této stránky ho podle výskytu jména volá modul 3 (přes import modulu).

<a id="symbol-35f12c1e4548d270"></a>
#### `_p`

**ID:** `SYMBOL-35f12c1e4548d270` · **Umístění:** `296–299` · **Role:** pomocná definice

Vstupy: nastavení, jazyk a volitelný bod R-1.x. Vrátí `pytest.param` s identifikátorem „nastavení-jazyk“; se zadaným bodem přidá značku xfail se `strict=True`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_vsechna`](#symbol-16b552164a91acdd). Jiný modul této stránky ho nevolá.

<a id="symbol-16b552164a91acdd"></a>
#### `_vsechna`

**ID:** `SYMBOL-16b552164a91acdd` · **Umístění:** `302–303` · **Role:** pomocná definice

Vstupy: funkce `pada_kdyz` (výchozí lambda vracející `None`) a seznam jazyků (výchozí `LOCALES`). Vrátí parametry z [`_p`](#symbol-35f12c1e4548d270) pro tři nastavení × zadané jazyky. Podle výskytu jména ve zdroji ho používá 14 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 8, 9, 10, 11, 12, 13, 14, 16). Z dalších modulů této stránky ho podle výskytu jména volá modul 7 (přes import modulu).

<a id="symbol-b70b1659d0e6e63a"></a>
#### `_dvojice_z_toho`

**ID:** `SYMBOL-b70b1659d0e6e63a` · **Umístění:** `319–328` · **Role:** pomocná definice

Vstup: HTML. V textu z [`_txt`](#symbol-897b31ab0f5be7a4) najde údaje „z toho“ nebo „of which“ s procentem do 60 znaků, ponechá jen ty, jejichž část zmiňuje 3,9 nebo 3.9 jako samostatné číslo, a ke každému najde nejbližší předchozí celek „Pod cílem / Below target … %“ do 400 znaků (jinak selže assert). Vrátí trojice (celek, část, úsek textu) převedené přes [`_f`](#symbol-31d4483912468330). Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 1, 19). Z dalších modulů této stránky ho podle výskytu jména volá modul 1 (přes import modulu).

<a id="symbol-833ffba42eb29bda"></a>
#### `_params_7`

**ID:** `SYMBOL-833ffba42eb29bda` · **Umístění:** `484–493` · **Zmrazený rozsah (historie):** `482–491` · **Role:** pomocná definice

Bez vstupů. Pro položky `ZAKAZANE` × tři nastavení × dva jazyky vrátí `pytest.param` (id, vzor v jazyce, nastavení, jazyk) s identifikátorem; xfail jen pro dvojice ve slovníku `_DNES_V_RENDERU_7`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 7). Jiný modul této stránky ho nevolá.

<a id="symbol-f43c5ac809817d6a"></a>
#### `_soucet`

**ID:** `SYMBOL-f43c5ac809817d6a` · **Umístění:** `507–510` · **Zmrazený rozsah (historie):** `505–508` · **Role:** pomocná definice

Vstupy: regulární výraz a text. Vrátí součet nalezených celých čísel a počet výskytů. Podle výskytu jména ve zdroji ho používají 2 z 19 případů modulu (č. 8, 10). Jiný modul této stránky ho nevolá.

<a id="symbol-35face0d99b13969"></a>
#### `_vety_se_smerem`

**ID:** `SYMBOL-35face0d99b13969` · **Umístění:** `620–622` · **Zmrazený rozsah (historie):** `618–620` · **Role:** pomocná definice

Vstup: úsek HTML. Text z [`_txt`](#symbol-897b31ab0f5be7a4) bez diakritiky z [`_fold`](#symbol-9ee2d0fb5539ddc7) rozdělí na věty a vrátí ty, které mají slovo směru (nizsi, vyssi, lower, higher) a slovo glykémie a nemají `nebo`, `or`, `citliv`, `sensitiv`, `jina` ani `differ`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 15). Jiný modul této stránky ho nevolá.

<a id="symbol-6838dd24e63b2f01"></a>
#### `_params_11`

**ID:** `SYMBOL-6838dd24e63b2f01` · **Umístění:** `627–633` · **Zmrazený rozsah (historie):** `625–631` · **Role:** pomocná definice

Bez vstupů. Pro tři korelace (`spanek`, `kroky`, `pozdni_jidlo`) × tři nastavení × dva jazyky vrátí `pytest.param` s identifikátorem, bez značek. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 15). Jiný modul této stránky ho nevolá.

<a id="symbol-aa3bd5ad78ec772d"></a>
#### `_seed_db`

**ID:** `SYMBOL-aa3bd5ad78ec772d` · **Umístění:** `677–768` · **Zmrazený rozsah (historie):** `675–766` · **Role:** pomocná definice

Asynchronní; vstupy: session, uživatel, jménem meze cíle a počet dní (výchozí 21). Podle docstringu seed z přílohy A beze změny logiky. Doplní profil (84 kg, 180 cm, narození 1. 5. 1984, diabetes od 1. 3. 2025, cíl, `Europe/Prague`, jídla 8–19 h). S generátorem `random.Random(11)` vloží CGM po 5 min od `days` + 3 dní zpět až do teď (i dnešek) se vzorem a šumem omezeným na 2,2–22,0, denně tři jídla s rychlým inzulinem 4–9 U, bazál 18 U ve 20 h, data Oura a Garmin, záznamy hodinek po 2 h a sudé dny tlak; dále HbA1c 7,1 před 5 dny a hmotnost 84,0 před 2 dny. Nakonec nastaví záměr „use“ pro Ouru a Garmin přes [`set_source_intent`](../backend/registr-wearables.md#symbol-0297ac03501884dd). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_render_db`](#symbol-12ba5a9283c32923). Jiný modul této stránky ho nevolá.

<a id="symbol-12ba5a9283c32923"></a>
#### `_render_db`

**ID:** `SYMBOL-12ba5a9283c32923` · **Umístění:** `771–779` · **Zmrazený rozsah (historie):** `769–777` · **Role:** pomocná definice

Asynchronní; vstupy: session, uživatel, jazyk a jménem meze (výchozí 3,6–9,0). Zavolá [`_seed_db`](#symbol-aa3bd5ad78ec772d), založí token reportu na 14 dní s platností 1 den a vrátí HTML z [`_build_report_artifact`](../backend/report-priprava.md#symbol-300367151a4297ba). Podle výskytu jména ve zdroji ho používají 3 z 19 případů modulu (č. 17, 18, 19). Jiný modul této stránky ho nevolá.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořené lambdy nejsou samostatné test cases; mají původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-eef5fc0ba2f81dc6"></a>`SYMBOL-eef5fc0ba2f81dc6` · 99 | `_patch_specs.lambda#1`, náhrada `wsr.spec_for` přes `monkeypatch.setattr` | [helper modulu 9 `_patch_specs`](#symbol-11dddf86f167562e) | Pro klíč zdroje vrátí atrapu ze slovníku `specs`, pro neznámý klíč `None`. |
| <a id="symbol-527d47937ac58009"></a>`SYMBOL-527d47937ac58009` · 302 | `_vsechna.lambda#1`, výchozí hodnota parametru `pada_kdyz` | [helper modulu 10 `_vsechna`](#symbol-16b552164a91acdd) | Pro libovolné nastavení a jazyk vrátí `None`, takže [`_p`](#symbol-35f12c1e4548d270) nepřidá značku xfail. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „ve všech variantách“ nebo „dnes spadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Většina případů hledá řetězce v HTML nebo ve viditelném textu; pořadí a umístění v reportu ověřují jen tam, kde to výslovně uvádějí. Několik případů modulů 5, 6 a 7 čte místo renderu zdrojový text šablony nebo katalogu (soubor nebo `inspect.getsource`). Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 192 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi ani síť. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční `routers/report_html.py`, `routers/export_report.py`, `services/wearable_source_registry.py`, `services/glucose_stats.py`, `services/denni_okna.py`, `services/report_zdroje.py`, `services/iob_parametry.py`, `utils/i18n.py`, `build_info.py`, katalogy `locales/cs.py` a `locales/en.py`, cizí testové moduly (`test_report_en_p3b_2026_09_28`, `test_d8_9_en_tecka_cache_2026_10_06`, `test_o1_barvy_2026_10_06`, `test_d7_6_interni_skore_nositelna_2026_10_06`, `test_wearables_report_three_states_2026_09_09`) ani zadání `PROMPT-R-1-TEXTY-REPORTU-2026-10-06.md` se zde nově nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
