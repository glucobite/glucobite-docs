# Testy reportu D3–D6: stacking, citace, věkové rozpětí, banner, heatmapa a fakta textů

**Vlastník oblasti:** vývoj / testy textů reportu pro lékaře (stacking, barvy, citace, kroky, věkové rozpětí, úklid katalogů, banner hypoglykémie, heatmapa rizika, fakta a rozporné věty) a pravidla souběžných session v `CLAUDE.md`.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_d3_3_stacking_nula_znamych_2026_10_04.py`, `test_d3_4_barvy_neutralne_2026_10_04.py`, `test_d4_2_riddell_citace_2026_10_04.py`, `test_d4_3_kroky_nedostatek_dat_2026_10_05.py`, `test_d4_5_uklid_2026_10_05.py`, `test_d6_1_banner_hypa_heatmapa_2026_10_05.py`, `test_d6_2_fakta_2026_10_05.py` a `test_d6_3_rozpory_2026_10_05.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitech `700456a50` a `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_d3_3_stacking_nula_znamych_2026_10_04.py` | `0747d9fecc316361b4c569f555eba94ff5bb04764a16391a459a75b53eb5cb11` | 91 |
| `backend/tests/test_d3_4_barvy_neutralne_2026_10_04.py` | `f7f4e902af992213db99a3cdfb1a864e88d041d9de645729647ffaca3bde3d7f` | 84 |
| `backend/tests/test_d4_1_soubezne_session_2026_10_05.py` | `8ff1c87d5299d779d696e51f5e8bc801f688cc032854b0242875888336672e74` | 41 |
| `backend/tests/test_d4_2_riddell_citace_2026_10_04.py` | `64fec0b2382731a303d91e826e2a5bfdd6d74a446476af61719a61482889a013` | 186 |
| `backend/tests/test_d4_3_kroky_nedostatek_dat_2026_10_05.py` | `a0160598c9f429fb69cf34d874063596277caaf60bf4226aa401bd208a0aa5b8` | 118 |
| `backend/tests/test_d4_4_dospeli_18_64_2026_10_05.py` | `eee8a7cc86366cb26a4314906212f53bd0b25fe239eb17eff9a211db3261489e` | 98 |
| `backend/tests/test_d4_5_uklid_2026_10_05.py` | `312cbeb867f1aa36e1b2a7ea5409ae45c205b86a9b4da26a17be6bbfaecc3222` | 143 |
| `backend/tests/test_d6_1_banner_hypa_heatmapa_2026_10_05.py` | `2f774f27e1186b01d0ea878c21a404e637394139e73b8a4d311bf550b229f621` | 196 |
| `backend/tests/test_d6_2_fakta_2026_10_05.py` | `a6ce662d025afe00afcf3b92aa0cf6fba4c9ffe5939ece511d38e9afc2322abf` | 236 |
| `backend/tests/test_d6_3_rozpory_2026_10_05.py` | `f7261edf364d86af7bbffe6278ccc2e7155e8852d53bc9add1a177b5429033a9` | 196 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Sestavení reportu](../backend/report-skladani.md) · [Souvislosti a stacking](../backend/report-souvislosti.md) · [Citace reportu](../backend/citace-reportu.md) · [Jazyk reportu](../backend/jazyk-reportu.md) · [Prahy reportu](../backend/report-prahy.md) · [Kandidáti na nezapsaná jídla](../backend/report-phantom-isf-auc.md) · [Spánek](../backend/report-spanek-bb.md) · [Reporty](../../technika/reporty.md)

Deset serverových testových modulů z oprav D3 až D6 (4. a 5. 10. 2026) hlídá texty reportu pro lékaře: sekci stackingu při neznámém aktivním inzulinu, neutrální barvy, jednotné citace zdroje L4-27, variantu sekce kroků bez analýzy, věkové rozpětí dospělých, úklid katalogů a tvar slova dávka, banner hypoglykémie a heatmapu rizika, fakta v textu (GMI, kandidáti na nezapsaná jídla, horní mez, SpO2) a odstranění vět v rozporu s dřívějšími rozhodnutími. Jeden modul hlídá místo reportu projektové pravidlo v `CLAUDE.md`. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co moduly hlídají

- [Modul 1](#pymodule-backend-tests-test-d3-3-stacking-nula-znamych-2026-10-04) `test_d3_3_stacking_nula_znamych_2026_10_04.py`: sekce „Stacking inzulinu“ při 0 známých dávkách, věta „malo dat“ s počtem neznámých dávek a nezměněná větev ve zdroji exportu.
- [Modul 2](#pymodule-backend-tests-test-d3-4-barvy-neutralne-2026-10-04) `test_d3_4_barvy_neutralne_2026_10_04.py`: neutrální barvy karet a tabulky stackingu a boxu „Lecba hypo“, nedotčený červený box „Propojení“.
- [Modul 3](#pymodule-backend-tests-test-d4-1-soubezne-session-2026-10-05) `test_d4_1_soubezne_session_2026_10_05.py`: odstavec o souběžných session v `CLAUDE.md` (projektové pravidlo, ne aplikace).
- [Modul 4](#pymodule-backend-tests-test-d4-2-riddell-citace-2026-10-04) `test_d4_2_riddell_citace_2026_10_04.py`: citace L4-27 místo ručních odkazů na Riddell 2017, stejné číslo citace na zbylých místech a tři citace v pravidle o noční hypoglykémii po zátěži.
- [Modul 5](#pymodule-backend-tests-test-d4-3-kroky-nedostatek-dat-2026-10-05) `test_d4_3_kroky_nedostatek_dat_2026_10_05.py`: varianta „Nedostatek dat kroku“ s popisem a větou o literatuře ze společné konstanty.
- [Modul 6](#pymodule-backend-tests-test-d4-4-dospeli-18-64-2026-10-05) `test_d4_4_dospeli_18_64_2026_10_05.py`: poznámka o cílech pro dospělé bez data narození s rozpětím 18–64 let z konstant.
- [Modul 7](#pymodule-backend-tests-test-d4-5-uklid-2026-10-05) `test_d4_5_uklid_2026_10_05.py`: smazané klíče a hodnoty katalogů, tvar slova dávka u čísla, jmenovatel „k z n dávek“ a pořadí bloků v souboru zdrojů.
- [Modul 8](#pymodule-backend-tests-test-d6-1-banner-hypa-heatmapa-2026-10-05) `test_d6_1_banner_hypa_heatmapa_2026_10_05.py`: věta banneru o mezinárodním TIR, citace L4-01 a barvy, legenda a poznámka heatmapy rizika podle tabulky semaforů.
- [Modul 9](#pymodule-backend-tests-test-d6-2-fakta-2026-10-05) `test_d6_2_fakta_2026_10_05.py`: GMI a HbA1c bez verdiktu, práh kandidátů na nezapsaná jídla z konstanty, věta o podílu korekcí, horní mez v tooltipu a popis SpO2.
- [Modul 10](#pymodule-backend-tests-test-d6-3-rozpory-2026-10-05) `test_d6_3_rozpory_2026_10_05.py`: CV bez kardiovaskulárního rizika, trend bez cíle léčby, popis souvislosti spánku a zotavení bez „vlivu“ a „efektivity“.

Většina případů sestaví HTML reportu z ručně připraveného `ReportDataResponse` a hledá v něm řetězce. Nejde o výpočet z měření: čísla v textu jsou zadaná v payloadu. Výjimkou jsou přímá volání textových helperů (věta „malo dat“, tvar slova dávka, jmenovatel) a jeden případ, který spouští detekci kandidátů na nezapsaná jídla nad syntetickou řadou CGM (modul 9, případ 6). Několik případů kontroluje jen text zdrojového kódu přes `inspect.getsource`. Docstringy modulů tvrdí, že testy před opravou padaly; jde o tvrzení autora testu, ne o zde provedený běh.

V souborech je 102 evidovaných identit: 63 terminálních test cases, 29 vlastních pomocných definic (z toho 1 vnořená pojmenovaná funkce s vlastníkem) a 10 registračních kořenů (každý modul jako celek). Lambdy, anonymní vnořené callbacky ani místa čtení konfigurace v dávce nejsou. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují a žádný současný symbol není mimo zmrazený inventář.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin v jednotkách U, podíly času, TIR, TBR, CV, GMI a HbA1c v %, rozdíl GMI a HbA1c v procentních bodech, věk v letech a čas v minutách nebo dnech podle testu. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočty, prahy, výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md) a [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md) — věta „malo dat“, tvar slova dávka, jmenovatel a barvy sekce stackingu (moduly 1, 2 a 7).
- [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) a [CALC-REPORT-MAPA](../../medicina/report-semafory.md) — věkové rozpětí dospělých, banner hypoglykémie a práh červené v heatmapě rizika (moduly 6 a 8).
- [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md) a [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md) — rozdíl GMI a laboratorního HbA1c a kandidáti na nezapsaná jídla (modul 9).
- [CALC-MEAN-SD-CV](../../medicina/statistiky.md), [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md), [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md) a [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md) — CV, měsíční trend a souvislost spánku s ranní glykémií (modul 10).

Případy, které kontrolují jen citace, jazyk, katalogy textů, zdrojový text nebo projektové soubory, vlastní CALC vazbu nemají; u každého je důvod uvedený. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_d3_3_stacking_nula_znamych_2026_10_04.py`

**Zdroj:** `backend/tests/test_d3_3_stacking_nula_znamych_2026_10_04.py`

Serverový modul D3-3 (4. 10. 2026, K-D2-2) hlídá sekci „Stacking inzulinu“ v reportu pro lékaře, když export nezná aktivní inzulin u žádné dávky: sekce zůstane s textem „málo dat“ a počtem dávek s neznámým aktivním inzulinem, bez neznámých dávek chybí. Report a statistiku stackingu sestavují helpery `_render` a `_stats` z modulu `tests/test_d2_2_stacking_minimum_2026_10_03.py`; ten patří jiné dávce a zde se nečetl. Popis přípravy vychází jen z volání a z asercí. Dále volá [`stacking_malo_dat_text_d22`](../backend/report-souvislosti.md#symbol-586e949e71b6e2fb) a textově kontroluje zdroj [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul).

### Dohledatelné test cases

<a id="symbol-0e12821f49247de0"></a>
#### 1. Při 0 známých a 40 neznámých dávkách zůstane sekce stackingu s textem „málo dat“ bez procenta

**ID:** `SYMBOL-0e12821f49247de0` · **Funkce:** `35–47` · **Původní název:** `test_40_davek_nezname_iob_sekce_s_malo_dat_2026_10_04`

**Příprava:** `_stats(zname=0, stacking=0, celkem=40)` a report z `_render` modulu `tests/test_d2_2_stacking_minimum_2026_10_03.py`; výřez sekce z [`_sekce`](#symbol-9140fb20cb3ef9ac).

**Požadovaný assert contract:** Statistika má `has_data` `False`, `doses_with_iob == 0` a `doses_unknown_iob == 40`. HTML obsahuje začátek sekce `<div class="st">Stacking inzulinu`. Výřez obsahuje `málo dat: 0 dávek se známým aktivním inzulinem (u 40 dávek neznámý; potřeba &#8805; 20)` a neobsahuje `%</div>`. Celé HTML neobsahuje insight `<strong>Stacking inzulinu:</strong>`, pravidlo `Časté korekce při vysokém IOB` ani `Propojení stacking`.

**Meze:** Výřez má pevnou délku 2 500 znaků od nadpisu; chybějící procento se pozná jen podle řetězce `%</div>`. Statistiku i HTML připravují helpery jiného modulu, které se zde nečetly. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-07d079fe2e433dda"></a>
#### 2. Bez rychlých dávek sekce stackingu chybí

**ID:** `SYMBOL-07d079fe2e433dda` · **Funkce:** `50–54` · **Původní název:** `test_0_rychlych_davek_sekce_chybi_2026_10_04`

**Příprava:** `_stats(zname=0, stacking=0, celkem=0)` a `_render`.

**Požadovaný assert contract:** `has_data` je `False` a `doses_unknown_iob` (při chybění 0) je 0. HTML neobsahuje `<div class="st">Stacking inzulinu`.

**Meze:** Kontroluje jen nepřítomnost začátku sekce. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-54a664a1b41eab20"></a>
#### 3. Starší payload jen s `has_data` `False` sekci stackingu nevytvoří

**ID:** `SYMBOL-54a664a1b41eab20` · **Funkce:** `57–59` · **Původní název:** `test_starsi_payload_bez_klice_sekce_chybi_2026_10_04`

**Příprava:** `_render({"has_data": False})`.

**Požadovaný assert contract:** HTML neobsahuje `<div class="st">Stacking inzulinu`.

**Meze:** Jediný tvar staršího payloadu. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-3e62a9d3d8ab0779"></a>
#### 4. Při 2 známých dávkách věta „málo dat“ uvede tvar „2 dávky“ a 58 neznámých dávek

**ID:** `SYMBOL-3e62a9d3d8ab0779` · **Funkce:** `62–67` · **Původní název:** `test_2_zname_z_60_u_58_neznamy_2026_10_04`

**Příprava:** `_stats(zname=2, stacking=1)` s ostatními parametry výchozími a `_render`.

**Požadovaný assert contract:** HTML obsahuje `málo dat: 2 dávky se známým aktivním inzulinem (u 58 dávek neznámý; potřeba &#8805; 20)`.

**Meze:** Celkový počet 60 z názvu plyne z výchozího parametru helperu jiného modulu, který se zde nečetl. Komentář (D4-5 b, 5. 10. 2026) uvádí změnu existujícího testu z tvaru „2 davek“ na „2 davky“. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-d48a4462a448a923"></a>
#### 5. Bez počtu známých dávek věta „málo dat“ uvede, že počet chybí, a počet neznámých připojí jen při jeho přítomnosti

**ID:** `SYMBOL-d48a4462a448a923` · **Funkce:** `70–77` · **Původní název:** `test_varianta_chybi_pocet_znamych_s_neznamymi_2026_10_04`

**Příprava:** [`stacking_malo_dat_text_d22`](../backend/report-souvislosti.md#symbol-586e949e71b6e2fb) se slovníkem `{"doses_unknown_iob": 7}` a s prázdným slovníkem.

**Požadovaný assert contract:** První volání vrátí přesně `málo dat: počet dávek se známým aktivním inzulinem chybí v datech (u 7 dávek neznámý; potřeba &#8805; 20)`. Prázdný slovník vrátí přesně `málo dat: počet dávek se známým aktivním inzulinem chybí v datech (potřeba &#8805; 20)`.

**Meze:** Volá helper přímo, bez sestavení reportu. Komentář: chybějící počet se nemá doplnit nulou. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-2c4c597ae54f9866"></a>
#### 6. Zdroj výpočtu statistiky stackingu dál obsahuje větev pro nula známých dávek

**ID:** `SYMBOL-2c4c597ae54f9866` · **Funkce:** `80–82` · **Původní název:** `test_export_report_has_data_beze_zmeny_2026_10_04`

**Příprava:** Text funkce [`_calc_stacking_stats`](../backend/report-jidlo-noc-stacking.md#symbol-43065d9679159d58) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `if doses_with_iob == 0:`.

**Meze:** Textová kontrola zdroje, ne běh výpočtu; co větev vrací, test neověřuje. Vazba: [CALC-REPORT-STACKING-PRODUCER](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-adb519f34155338d"></a>
#### 7. Anglický report pro 0 známých a 40 neznámých dávek má anglickou větu a žádnou češtinu

**ID:** `SYMBOL-adb519f34155338d` · **Funkce:** `85–91` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_04`

**Příprava:** `_stats(zname=0, stacking=0, celkem=40)` a `_render(…, locale="en")`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13) z modulu `tests/test_report_en_p3b_2026_09_28.py` (import uvnitř případu).

**Požadovaný assert contract:** HTML obsahuje `too little data: 0 doses with known active insulin (unknown for 40 doses; needed &#8805; 20)`, `_czech_hits(html) == []` a HTML neobsahuje `málo dat`.

**Meze:** Co `_czech_hits` považuje za češtinu, uvádí jeho přijatá stránka; zde se to znovu nečetlo. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d3-3-stacking-nula-znamych-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d3_3_stacking_nula_znamych_2026_10_04.py` · **Umístění:** `1–91` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na zadání D3-3: dřív sekce při nula známých dávkách zmizela a lékař nerozlišil „nevíme“ od „nic tam není“; nově jen renderer, výpočet a `has_data` v exportu beze změny. Tvrzení docstringu, že testy před opravou padaly a po ní projdou, je tvrzení autora testu, ne zde provedený běh. Podle docstringu běží bez DB (`--noconftest`). Importuje `inspect`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `_render` a `_stats` z modulu D2-2. Konstanty `_SEKCE`, `_INSIGHT` a `_PRAVIDLO` nemají vlastní identitu. Nemá `pytestmark`, asynchronní ani parametrizované případy.

<a id="symbol-9140fb20cb3ef9ac"></a>
#### `_sekce`

**ID:** `SYMBOL-9140fb20cb3ef9ac` · **Umístění:** `30–32` · **Role:** pomocná definice

Vstup: HTML reportu. Najde první `<div class="st">Stacking inzulinu` a vrátí 2 500 znaků od něj; bez nálezu vyhodí `ValueError` (`str.index`). Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 1).

## Modul 2: `test_d3_4_barvy_neutralne_2026_10_04.py`

**Zdroj:** `backend/tests/test_d3_4_barvy_neutralne_2026_10_04.py`

Serverový modul D3-4 (4. 10. 2026, K-D2-4) hlídá neutrální barvy v sekci „Stacking inzulinu“ a v boxu „Léčba hypo“ reportu pro lékaře a nedotčený box „Propojení stacking → hypoglykémie“. Report sestavují helpery `_render` a `_stats` z modulu `tests/test_d2_2_stacking_minimum_2026_10_03.py` (zde `_render_st`) a `_render` z modulu `tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` (zde `_render_hypo`); oba moduly patří jiným dávkám a zde se nečetly. Popis přípravy vychází jen z volání a z asercí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-75f75663b40b3f76"></a>
#### 1. Karty a tabulka příhod stackingu nemají oranžovou ani červenou hodnoticí barvu

**ID:** `SYMBOL-75f75663b40b3f76` · **Funkce:** `37–47` · **Původní název:** `test_stacking_karty_a_tabulka_bez_hodnotici_barvy_2026_10_04`

**Příprava:** `_stats(zname=30, stacking=12)` a `_render_st`; výřez sekce z [`_stacking_sekce`](#symbol-0a5a8f2ca42465bb).

**Požadovaný assert contract:** Statistika má 12 položek `stacking_events`. Výřez obsahuje `průměr IOB při inj.`, `max komb. IOB` a `<tbody>` a neobsahuje `#E65100` ani `#C62828`. Neobsahuje `font-weight:700">3.0 U` a obsahuje `color:#333">3,0 U</td>` a `color:#333">5,0 U</td>`.

**Meze:** Hodnoty 3,0 a 5,0 U pocházejí z helperu jiného modulu, který se zde nečetl. Kontroluje se jen výřez od nadpisu sekce po vysvětlivku `Komb. IOB = IOB při injekci`. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-48fa3f7e1f1175b7"></a>
#### 2. Zdroj rendereru dál obsahuje červený box „Propojení stacking → hypoglykémie“

**ID:** `SYMBOL-48fa3f7e1f1175b7` · **Funkce:** `50–54` · **Původní název:** `test_box_propojeni_b24_4_nedotcen_2026_10_04`

**Příprava:** Text celého modulu `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `background:#FFEBEE;border-left:4px solid #C62828;` i `<b>Propojení stacking &#8594; hypoglykemie:</b>`.

**Meze:** Oba řetězce se hledají v celém zdroji; jejich souvislost ani vykreslení test neověřuje. Docstring případu: počty v boxu zůstávají červeně. Vazba: bez CALC karty (případ kontroluje text zdroje rendereru, ne výpočet).

<a id="symbol-880f945490f287df"></a>
#### 3. Box „Léčba hypo: 0/3“ je neutrálně šedý a popisuje chybějící data

**ID:** `SYMBOL-880f945490f287df` · **Funkce:** `57–70` · **Původní název:** `test_box_lecba_0_ze_3_neutralne_2026_10_04`

**Příprava:** `_render_hypo(hypo=3, paired=0, s_lecbou=None, bez_lecby=None)`; výřez boxu od posledního `<div` před textem `&#129657; Léčba hypo: 0/3 příhod zaznamenáno.` do 300 znaků za jeho začátkem.

**Požadovaný assert contract:** Výřez obsahuje `background:#F5F5F5;border-left:3px solid #90A4AE` a `color:#546E7A` a neobsahuje `#FFF8E1`, `#F9A825` ani `#F57F17`. Obsahuje `Chybí data: bez zapsané léčby nelze popsat dobu zotavení s léčbou a bez léčby.` a neobsahuje `Používejte tlačítko`. Celé HTML neobsahuje `analýzu efektivity`.

**Meze:** Platí kód: docstring modulu (ř. 10–12) uvádí v neutrálním boxu „výzvu jako D2-3“; komentář případu (R-1.7, 6. 10. 2026, N-4) a aserce vyžadují popis chybějících dat a výzvu `Používejte tlačítko` zakazují. Model hypoglykémií připravuje helper jiného modulu, který se zde nečetl. Vazba: bez CALC karty (případ kontroluje barvy a text boxu z připraveného modelu, ne výpočet).

<a id="symbol-11bfe2ece937bb1b"></a>
#### 4. Anglický box léčby hypoglykémie a anglická sekce stackingu nemají češtinu

**ID:** `SYMBOL-11bfe2ece937bb1b` · **Funkce:** `73–84` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_04`

**Příprava:** `_render_hypo` se stejným modelem jako případ 3 a `locale="en"`; `_render_st(_stats(zname=30, stacking=12), locale="en")`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** U boxu `_czech_hits(html) == []`; HTML obsahuje `&#129657; Hypo treatment: 0/3 events recorded. Missing data: without recorded treatment, recovery time with and without treatment cannot be described.` a neobsahuje `Use the &#129657; Hypo treatment button` ani `the systém will then show the effectiveness analysis` (řetězec testu má od commitu `98361b77b` v anglickém textu „systém“, viz FIND-D3-3415). U stackingu `_czech_hits(html_st) == []`.

**Meze:** Barvy v anglické verzi test nekontroluje. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d3-4-barvy-neutralne-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d3_4_barvy_neutralne_2026_10_04.py` · **Umístění:** `1–84` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D3-4: hodnoticí barvy karet a řádků tabulky stackingu (`#E65100`, `#C62828`) nahradit `#333` a žlutý box „Lecba hypo: 0/N“ neutrálním boxem; box „Propojení“ a „Noční L2“ beze změny. Výzvu v neutrálním boxu popisuje jako „výzvu jako D2-3“; aserce případu 3 vyžadují místo ní popis chybějících dat (rozpor evidovaný u případu 3). Podle docstringu běží bez DB (`--noconftest`). Importuje `inspect`, `routers.report_html` jako `rh` a helpery dvou modulů D2. Konstanta `_HODNOTICI` (dvě barvy) nemá vlastní identitu. Nemá `pytestmark`, asynchronní ani parametrizované případy.

<a id="symbol-0a5a8f2ca42465bb"></a>
#### `_stacking_sekce`

**ID:** `SYMBOL-0a5a8f2ca42465bb` · **Umístění:** `31–34` · **Role:** pomocná definice

Vstup: HTML reportu. Vrátí úsek od `<div class="st">Stacking inzulinu` po první následující `Komb. IOB = IOB při injekci` (bez ní); chybí-li některý řetězec, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používá 1 z 4 případů modulu (č. 1).

## Modul 3: `test_d4_1_soubezne_session_2026_10_05.py`

**Zdroj:** `backend/tests/test_d4_1_soubezne_session_2026_10_05.py`

Serverový modul D4-1 (5. 10. 2026, K-D3-0) hlídá v souboru `CLAUDE.md` v kořeni repozitáře odstavec o souběžných session: commit jen jmenovitě, zákaz `git add -A` a `git commit -a`, zastavení při cizí změně a web jen ve vlastním repozitáři. Aplikační kód ani report nečte; obsah `CLAUDE.md` čte případ za běhu a zde se nečetl. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul).

### Dohledatelné test cases

<a id="symbol-855bb8e6eac05a1e"></a>
#### 1. Odstavec o souběžných session obsahuje podmínku, jmenovitý commit a oba zákazy

**ID:** `SYMBOL-855bb8e6eac05a1e` · **Funkce:** `26–31` · **Původní název:** `test_claude_md_ma_pravidlo_soubeznych_session_2026_10_05`

**Příprava:** Výřez z [`_odstavec`](#symbol-d7ae23da0f44b536).

**Požadovaný assert contract:** Výřez obsahuje `neběží implementační agent ani nasazení` a `jmenovitě` a zákazy příkazů `git add -A` a `git commit -a`, oba se značkou ⛔ a v obrácených apostrofech.

**Meze:** Výřez má 1 200 znaků od nadpisu; obsah souboru se zde nečetl. Jde o projektové pravidlo, ne o chování aplikace. Vazba: bez CALC karty (případ kontroluje text projektového souboru `CLAUDE.md`, ne aplikaci).

<a id="symbol-bd1de7acff03b213"></a>
#### 2. Odstavec jmenuje kontrolu větve a stavu a pokyn ZASTAV

**ID:** `SYMBOL-bd1de7acff03b213` · **Funkce:** `34–37` · **Původní název:** `test_implementacni_agent_zastavi_pri_cizi_zmene_2026_10_05`

**Příprava:** Výřez z [`_odstavec`](#symbol-d7ae23da0f44b536).

**Požadovaný assert contract:** Výřez obsahuje `git branch --show-current`, `git status` a `ZASTAV`.

**Meze:** Kontroluje přítomnost řetězců, ne jejich pořadí ani smysl pokynu. Vazba: bez CALC karty (případ kontroluje text projektového souboru `CLAUDE.md`, ne aplikaci).

<a id="symbol-da680c76a7dc43cd"></a>
#### 3. Odstavec zmiňuje složku webu `Web-GlucoBite/`

**ID:** `SYMBOL-da680c76a7dc43cd` · **Funkce:** `40–41` · **Původní název:** `test_web_commituje_jen_ve_svem_repu_2026_10_05`

**Příprava:** Výřez z [`_odstavec`](#symbol-d7ae23da0f44b536).

**Požadovaný assert contract:** `"Web-GlucoBite/" in _odstavec()`.

**Meze:** Název mluví o commitu webu jen ve vlastním repozitáři; test ověřuje jen výskyt názvu složky ve výřezu. Vazba: bez CALC karty (případ kontroluje text projektového souboru `CLAUDE.md`, ne aplikaci).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d4-1-soubezne-session-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d4_1_soubezne_session_2026_10_05.py` · **Umístění:** `1–41` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí tři dřívější případy cizího obsahu v repozitáři aplikace a rozhodnutí majitele ze 4. 10. 2026 o commitech souběžných session; test měl před doplněním odstavce padat (tvrzení autora testu). Podle docstringu běží bez DB a čte jen soubor. Konstanta `_CLAUDE_MD` (cesta `CLAUDE.md` o dvě úrovně nad složkou testů) nemá vlastní identitu. Nemá `pytestmark`, asynchronní ani parametrizované případy.

<a id="symbol-d7ae23da0f44b536"></a>
#### `_odstavec`

**ID:** `SYMBOL-d7ae23da0f44b536` · **Umístění:** `20–23` · **Role:** pomocná definice

Bez vstupu. Přečte `CLAUDE.md` v UTF-8, najde první výskyt `Souběžné session v repu aplikace` a vrátí 1 200 znaků od něj; bez nálezu vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají všechny 3 případy modulu.

## Modul 4: `test_d4_2_riddell_citace_2026_10_04.py`

**Zdroj:** `backend/tests/test_d4_2_riddell_citace_2026_10_04.py`

Serverový modul D4-2 (5. 10. 2026, K-D3-1) hlídá citace zdroje L4-27 (Riddell 2017) v reportu pro lékaře: žádný ruční odkaz v reportu ani v katalozích textů, stejné číslo citace na zbylých místech a počet značek citací v pravidle o noční hypoglykémii po zátěži. Report sestavuje vlastní [`_render`](#symbol-f4b261416a27cf05) přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s hustou heatmapou z [`_dense_heatmap`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-994f07a66468e20d); značky citací vytváří [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-ae29267edf59be73"></a>
#### 1. V českém i anglickém reportu je Riddell jednou, bez ručního odkazu, s DOI a bez nerozvinuté značky citace

**ID:** `SYMBOL-ae29267edf59be73` · **Funkce:** `107–115` · **Dekorátor:** ř. 106 · **Zmrazený rozsah (historie):** `106–114` · **Původní název:** `test_zadny_rucni_riddell_v_reportu_jen_zdroje_2026_10_05`

**Příprava:** Parametrizace `locale` `cs` a `en` (dvě instance); [`_render`](#symbol-f4b261416a27cf05) s výchozí zátěží `anaerobic`.

**Požadovaný assert contract:** HTML malými písmeny neobsahuje `(riddell 2017)` ani `(riddell mc, lancet` a obsahuje `riddell` právě jednou. HTML obsahuje DOI `10.1016/S2213-8587(17)30014-1` a neobsahuje `⟦CIT:`.

**Meze:** Komentář uvádí, že jediný výskyt je v oddílu „Zdroje“; test ověřuje jen počet výskytů, ne jejich místo. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-ffc9e5c6038ba486"></a>
#### 2. Katalogy textů reportu neobsahují ruční odkaz na Riddell

**ID:** `SYMBOL-ffc9e5c6038ba486` · **Funkce:** `120–123` · **Dekorátor:** ř. 118–119 · **Zmrazený rozsah (historie):** `119–122` · **Původní název:** `test_katalog_bez_rucniho_riddella_2026_10_05`

**Příprava:** Parametrizace `katalog` = `cs.REPORT_TEXTS` a `en.REPORT_TEXTS` (id `cs` a `en`).

**Požadovaný assert contract:** Žádná hodnota katalogu malými písmeny neobsahuje `(riddell 2017)` ani `(riddell mc, lancet`.

**Meze:** Hledá jen dva tvary ručního odkazu; obsah katalogů se zde nečetl. Vazba: bez CALC karty (případ kontroluje obsah katalogu textů, ne výpočet).

<a id="symbol-252c6c5bee5a4473"></a>
#### 3. Za nadpisem Post-cvičení TAR a za větou pravidla stojí stejné číslo citace

**ID:** `SYMBOL-252c6c5bee5a4473` · **Funkce:** `127–131` · **Dekorátor:** ř. 126 · **Zmrazený rozsah (historie):** `126–130` · **Původní název:** `test_vsude_stejne_cislo_citace_2026_10_05`

**Příprava:** Parametrizace (`cs`, `KOTVY_CS`) a (`en`, `KOTVY_EN`): kotva `nadpis` (`&#127939; Post-cvičení TAR`, resp. `&#127939; Post-exercise TAR`) a kotva `pravidlo` (`režim v tréninkové dny`, resp. `the routine on training days`); [`_render`](#symbol-f4b261416a27cf05) a [`_cislo_za`](#symbol-9d5b098ddcf9f7ac).

**Požadovaný assert contract:** Za každou kotvou následuje horní index s číslem (žádná hodnota není `None`) a obě čísla se rovnají.

**Meze:** Komentáře uvádějí, že dřívější kotvy `box_anaerobni` a `veta_aerobni` zmizely se smazanými texty (R-1.5, 6. 10. 2026; RUN8 B4, 5. 11. 2026); test kontroluje jen dvě zbylá místa. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-a3c455185d0764cd"></a>
#### 4. Věta o zátěži v sekci kroků má stejné číslo citace jako nadpis Post-cvičení TAR

**ID:** `SYMBOL-a3c455185d0764cd` · **Funkce:** `134–136` · **Zmrazený rozsah (historie):** `133–135` · **Původní název:** `test_stejne_cislo_jako_veta_v_sekci_kroku_2026_10_05`

**Příprava:** Český report z [`_render`](#symbol-f4b261416a27cf05); konstanta `VETA_KROKY_CS`; [`_cislo_za`](#symbol-9d5b098ddcf9f7ac).

**Požadovaný assert contract:** `_cislo_za(html, VETA_KROKY_CS) == _cislo_za(html, KOTVY_CS["nadpis"])`.

**Meze:** Rovnost projde i tehdy, když číslo za oběma kotvami chybí (obě `None`); test to nevylučuje. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-7b383832c78ff54a"></a>
#### 5. Pravidlo o noční hypoglykémii po aerobní zátěži má tři různé citace, číslo L4-27 jednou

**ID:** `SYMBOL-7b383832c78ff54a` · **Funkce:** `139–152` · **Zmrazený rozsah (historie):** `138–151` · **Původní název:** `test_pravidlo_po_aerobni_zatezi_jedna_citace_2026_10_05`

**Příprava:** [`_render`](#symbol-f4b261416a27cf05) s `zatez="aerobic"`; výřez pravidla z [`_pravidlo`](#symbol-5310dcfcfd20b7b2) od `Noční hypoglykemie po fyzické zátěži`; [`_cislo_za`](#symbol-9d5b098ddcf9f7ac).

**Požadovaný assert contract:** Výřez obsahuje větu `AERO_CS` i `režim v tréninkové dny.`. Čísla horních indexů ve výřezu do 30 znaků za `režim v tréninkové dny.` jsou tři, navzájem různá, a číslo citace za nadpisem Post-cvičení TAR je mezi nimi právě jednou. Výřez neobsahuje `kdy ho pacient nevnímá` a za větou `AERO_CS` stojí stejné číslo jako za nadpisem.

**Meze:** Platí kód: název případu a docstring modulu (ř. 16–17) mluví o jediné citaci v pravidle; komentář (D8-3, 6. 10. 2026, S5-132) a aserce vyžadují tři různé značky a L4-27 jednou. Že další dvě značky patří zdrojům L5-46 a L4-22b, uvádí jen komentář; test čísla zdrojům nepřiřazuje. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-cbd0d02b1089dac3"></a>
#### 6. Pravidlo bez aerobní zátěže má tři citace, číslo L4-27 jednou a jako poslední

**ID:** `SYMBOL-cbd0d02b1089dac3` · **Funkce:** `155–165` · **Zmrazený rozsah (historie):** `154–164` · **Původní název:** `test_pravidlo_bez_aerobni_zateze_citace_na_konci_2026_10_05`

**Příprava:** [`_render`](#symbol-f4b261416a27cf05) s `zatez="anaerobic"`; výřez pravidla z [`_pravidlo`](#symbol-5310dcfcfd20b7b2); [`_cislo_za`](#symbol-9d5b098ddcf9f7ac).

**Požadovaný assert contract:** Výřez neobsahuje `AERO_CS`. Mezi čísly horních indexů do 80 znaků za koncem `režim v tréninkové dny` jsou tři čísla a číslo citace za nadpisem Post-cvičení TAR je mezi nimi právě jednou a jako poslední. Výřez neobsahuje `kdy ho pacient nevnímá`.

**Meze:** Že jsou tři čísla navzájem různá, tento případ nevyžaduje. Rozpor docstringu modulu o jediné citaci je evidovaný u případu 5. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-8246692a4c13d647"></a>
#### 7. Český report má zbylé věty a nemá smazané věty o anaerobní zátěži

**ID:** `SYMBOL-8246692a4c13d647` · **Funkce:** `168–177` · **Zmrazený rozsah (historie):** `167–175` · **Původní název:** `test_obsah_vet_beze_zmeny_2026_10_05`

**Příprava:** [`_render`](#symbol-f4b261416a27cf05) (`cs`).

**Požadovaný assert contract:** HTML obsahuje `K diskusi s lékařem &#8212; režim v tréninkové dny` a `Zařazení je <b>hrubé zjednodušení</b>` a neobsahuje `anaerobní ji naopak`, `je to běžná fyziologická reakce` ani `ne každé cvičení glykemii snižuje`.

**Meze:** Název mluví o obsahu vět beze změny; test kontroluje dvě přítomné a tři odstraněné věty, ne celé znění. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-ec75995b115399a4"></a>
#### 8. Anglický report po aerobní i anaerobní zátěži nemá češtinu a má obě anglické kotvy

**ID:** `SYMBOL-ec75995b115399a4` · **Funkce:** `181–186` · **Dekorátor:** ř. 180 · **Zmrazený rozsah (historie):** `179–184` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_05`

**Příprava:** Parametrizace `zatez` `aerobic` a `anaerobic`; [`_render`](#symbol-f4b261416a27cf05) (`en`) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** `_czech_hits(html) == []` a HTML obsahuje obě hodnoty `KOTVY_EN`.

**Meze:** Čísla citací v anglické verzi kontroluje jen případ 3. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d4-2-riddell-citace-2026-10-04"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d4_2_riddell_citace_2026_10_04.py` · **Umístění:** `1–186` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D4-2: tři ruční odkazy na Riddell 2017 nahradit číslem z registru zdrojů (L4-27) a Riddell ponechat jen v oddílu „Zdroje“. Komentáře u kotev (R-1.5, 6. 10. 2026; RUN8 B4, 5. 11. 2026) uvádějí, že box o anaerobní zátěži i obecná věta boxu „Podle typu zateze“ byly smazány a zbyla dvě místa s citací; model v docstringu (ř. 12–17) tento stav ani pozdější tři značky v pravidle nepopisuje (rozpor evidovaný u případu 5). Podle docstringu běží bez DB (`--noconftest`). Importuje `re`, `datetime`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `_dense_heatmap`. Konstanty `UTC`, `DOI`, `STRAZ`, `KOTVY_CS`, `KOTVY_EN`, `VETA_KROKY_CS` a `AERO_CS` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; parametrizované jsou případy 1, 2, 3 a 8 (po dvou instancích).

<a id="symbol-f4b261416a27cf05"></a>
#### `_render`

**ID:** `SYMBOL-f4b261416a27cf05` · **Umístění:** `59–91` · **Zmrazený rozsah (historie):** `58–90` · **Role:** pomocná definice

Vstupy: jazyk (`locale`) a typ zátěže pozdní hypoglykémie (`zatez`, výchozí `anaerobic`). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, TBR 1 %, TAR 19 %, 4 000 měření, průměr 6,5 mmol/l, senzor 95 %) s `advanced`: profil s cílem 3,9–10,0 mmol/l, `tir_std_pct` 80, heatmapa z [`_dense_heatmap`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-994f07a66468e20d) a `activity_glucose` s počtem 2 aktivit (seznam `activities` je prázdný), jednou pozdní noční hypoglykémií a jedním záznamem `by_load` pro zvolenou zátěž. Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snímků. Docstring: report s pravidlem noční hypoglykémie po zátěži, boxem „Podle typu zateze“ a podsekcí Post-cvičení TAR. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 1, 3, 4, 5, 6, 7, 8).

<a id="symbol-9d5b098ddcf9f7ac"></a>
#### `_cislo_za`

**ID:** `SYMBOL-9d5b098ddcf9f7ac` · **Umístění:** `94–98` · **Zmrazený rozsah (historie):** `93–97` · **Role:** pomocná definice

Vstupy: HTML a kotva. Najde první výskyt kotvy a vrátí číslo z horního indexu `<sup …>` bezprostředně za ní (s volitelnou hranatou závorkou), jinak `None`; chybí-li kotva, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají 4 z 8 případů modulu (č. 3, 4, 5, 6).

<a id="symbol-5310dcfcfd20b7b2"></a>
#### `_pravidlo`

**ID:** `SYMBOL-5310dcfcfd20b7b2` · **Umístění:** `101–103` · **Zmrazený rozsah (historie):** `100–102` · **Role:** pomocná definice

Vstupy: HTML a začátek nadpisu pravidla. Vrátí 2 500 znaků od prvního výskytu; bez nálezu vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají 2 z 8 případů modulu (č. 5, 6).

## Modul 5: `test_d4_3_kroky_nedostatek_dat_2026_10_05.py`

**Zdroj:** `backend/tests/test_d4_3_kroky_nedostatek_dat_2026_10_05.py`

Serverový modul D4-3 (5. 10. 2026, K-D3-2) hlídá v sekci „Fyzická aktivita x Glykemie“ reportu pro lékaře variantu „Nedostatek dat kroků“ (1–4 dny kroků, analýza neproběhla): pod boxem popis dat a větu o literatuře s citací L4-27 ze společné konstanty `_D43_POHYB_BEZ_ANALYZY_HTML`. Report sestavuje vlastní [`_render`](#symbol-1df03e92eb03a505) přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0); citaci skládá [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul).

### Dohledatelné test cases

<a id="symbol-fef942e867294021"></a>
#### 1. Konstanta bloku bez analýzy je přesně popis, věta o literatuře a citace L4-27 v jednom `div`

**ID:** `SYMBOL-fef942e867294021` · **Funkce:** `83–86` · **Původní název:** `test_konstanta_jedna_pro_varianty_bez_analyzy_2026_10_05`

**Příprava:** Konstanty `POPIS_CS` a `VETA_CS` a [`cit`](../backend/citace-reportu.md#symbol-3010bfae9ec2ce0f) s `L4-27`.

**Požadovaný assert contract:** Konstanta `rh._D43_POHYB_BEZ_ANALYZY_HTML` se rovná řetězci z `<div class="se">`, `POPIS_CS`, mezery, `VETA_CS`, výsledku `report_zdroje.cit("L4-27")` a `</div>`.

**Meze:** Docstring tvrdí, že konstantu sdílejí všechny varianty bez analýzy; případ ověřuje jen její hodnotu. Použití ve variantách dokládají případy 2 a 3 jen přítomností textu. Vazba: bez CALC karty (případ kontroluje text a citaci sekce kroků; analýza kroků neproběhla).

<a id="symbol-d5762bb13a34e6c2"></a>
#### 2. Při 3 dnech kroků má sekce box „Nedostatek dat kroků“, pod ním popis a jednu větu o literatuře se stejnou citací jako Post-cvičení TAR

**ID:** `SYMBOL-d5762bb13a34e6c2` · **Funkce:** `89–101` · **Původní název:** `test_nedostatek_dat_3_dny_box_popis_a_citace_2026_10_05`

**Příprava:** [`_render`](#symbol-1df03e92eb03a505) (`cs`, `dni_kroku=3`); výřez z [`_sekce`](#symbol-b43655dd3498a2e3) od `Fyzická aktivita x Glykemie`; [`_cislo_za`](#symbol-689fe15034a0887f).

**Požadovaný assert contract:** Výřez obsahuje `Nedostatek dat kroků`, `(3 dny z 14)`, `POPIS_CS` a `VETA_CS`; popis začíná až za prvním výskytem boxu a věta je ve výřezu právě jednou. Číslo citace za `VETA_CS` existuje a rovná se číslu za `TAR_CS`. HTML neobsahuje `⟦CIT:`.

**Meze:** Pozice popisu se porovnává jen s prvním výskytem textu boxu. Vazba: bez CALC karty (případ kontroluje text a citaci sekce kroků; analýza kroků neproběhla).

<a id="symbol-237b67dbbcea8f97"></a>
#### 3. Bez dat kroků sekce nemá box a má popis i větu právě jednou se stejnou citací

**ID:** `SYMBOL-237b67dbbcea8f97` · **Funkce:** `104–109` · **Původní název:** `test_bez_dat_kroku_text_beze_zmeny_2026_10_05`

**Příprava:** [`_render`](#symbol-1df03e92eb03a505) (`cs`, `dni_kroku=0`); [`_sekce`](#symbol-b43655dd3498a2e3) a [`_cislo_za`](#symbol-689fe15034a0887f).

**Požadovaný assert contract:** Výřez neobsahuje `Nedostatek dat kroků`, `POPIS_CS` i `VETA_CS` jsou v něm právě jednou a číslo citace za `VETA_CS` se rovná číslu za `TAR_CS`.

**Meze:** Rovnost čísel projde i při chybějícím čísle u obou kotev. Vazba: bez CALC karty (případ kontroluje text a citaci sekce kroků; analýza kroků neproběhla).

<a id="symbol-8549b81fd42df0cb"></a>
#### 4. Anglická věta o literatuře má citaci se stejným číslem jako nadpis Post-exercise TAR a report nemá češtinu

**ID:** `SYMBOL-8549b81fd42df0cb` · **Funkce:** `113–118` · **Dekorátor:** ř. 112 · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_05`

**Příprava:** Parametrizace `dni` 3 a 0; [`_render`](#symbol-1df03e92eb03a505) (`en`), [`_cislo_za`](#symbol-689fe15034a0887f) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** HTML obsahuje `VETA_EN` bezprostředně následovanou `<sup`, číslo za `VETA_EN` se rovná číslu za `TAR_EN` a `_czech_hits(html) == []`.

**Meze:** Anglický box a popis se samostatně nekontrolují. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d4-3-kroky-nedostatek-dat-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d4_3_kroky_nedostatek_dat_2026_10_05.py` · **Umístění:** `1–118` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D4-3 a model (3 dny kroků, varianta bez dat kroků, anglická verze bez češtiny); testy kromě hlídače beze změny textu měly před opravou padat (tvrzení autora testu). Podle docstringu běží bez DB (`--noconftest`). Importuje `re`, `datetime`, `pytest`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `services.report_zdroje` a `_dense_heatmap`. Konstanty `UTC`, `POPIS_CS`, `VETA_CS`, `VETA_EN`, `TAR_CS` a `TAR_EN` nemají vlastní identitu; komentář (R2-d, 7. 10. 2026, T-35) uvádí, že report pro lékaře vyká. Nemá `pytestmark` ani asynchronní případy; parametrizovaný je případ 4 (dvě instance).

<a id="symbol-1df03e92eb03a505"></a>
#### `_render`

**ID:** `SYMBOL-1df03e92eb03a505` · **Umístění:** `45–68` · **Role:** pomocná definice

Vstupy: jazyk a počet dní kroků (`dni_kroku`). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, TBR 1 %, průměr 6,5 mmol/l) s `advanced`: profil 3,9–10,0 mmol/l, `tir_std_pct` 80, heatmapa z [`_dense_heatmap`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-994f07a66468e20d) (kvůli podsekci Post-cvičení TAR), `activity_cgm` nedostupné s `n` = počet dní a `dq_steps_days` = počet dní. Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 2, 3, 4).

<a id="symbol-689fe15034a0887f"></a>
#### `_cislo_za`

**ID:** `SYMBOL-689fe15034a0887f` · **Umístění:** `71–74` · **Role:** pomocná definice

Vstupy: HTML a kotva. Vrátí číslo z horního indexu bezprostředně za prvním výskytem kotvy, jinak `None`; chybí-li kotva, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají 3 z 4 případů modulu (č. 2, 3, 4).

<a id="symbol-b43655dd3498a2e3"></a>
#### `_sekce`

**ID:** `SYMBOL-b43655dd3498a2e3` · **Umístění:** `77–80` · **Role:** pomocná definice

Vstupy: HTML a nadpis. Vrátí úsek od prvního výskytu nadpisu po další `<div class="sec">`, a když žádný není, 6 000 znaků; bez nadpisu vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají 2 z 4 případů modulu (č. 2, 3).

## Modul 6: `test_d4_4_dospeli_18_64_2026_10_05.py`

**Zdroj:** `backend/tests/test_d4_4_dospeli_18_64_2026_10_05.py`

Serverový modul D4-4 (5. 10. 2026, K-D3-3) hlídá poznámku o cílech pro dospělé, kterou report pro lékaře ukáže bez data narození: rozpětí 18–64 let (EN 18–64 years) odvozené z konstant `VEK_DOSPELY_OD` a `VEK_SENIOR_OD` modulu `routers.export_report` a čísla mimo katalogy textů. Report sestavuje vlastní [`_render`](#symbol-7c1b65e902e7440f) přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Přiřazení věkové skupiny popisuje přijatá reference [`vekova_skupina`](../backend/report-semafory.md#symbol-aa51dbab9fe302c4). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul).

### Dohledatelné test cases

<a id="symbol-2b08e384b45a8b46"></a>
#### 1. Bez data narození uvede česká poznámka rozpětí 18–64 let a chybějící datum

**ID:** `SYMBOL-2b08e384b45a8b46` · **Funkce:** `57–63` · **Původní název:** `test_bez_data_narozeni_18_az_64_cs_2026_10_05`

**Příprava:** [`_render`](#symbol-7c1b65e902e7440f) (`cs`) bez věku v profilu.

**Požadovaný assert contract:** HTML obsahuje `CS_UVOD` následované `18&#8211;64 let). Datum narozen&#237; v profilu chyb&#237;` a neobsahuje `Zadejte datum narozen` ani `18&#8211;65`.

**Meze:** Komentář (R-1.7, 6. 10. 2026, N-4) uvádí změnu pokynu na popis chybějícího údaje; hranice 18–64 je podle komentáře beze změny. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d133c21f590019dd"></a>
#### 2. Anglická poznámka uvede 18–64 years a chybějící datum narození a report nemá češtinu

**ID:** `SYMBOL-d133c21f590019dd` · **Funkce:** `66–74` · **Původní název:** `test_bez_data_narozeni_18_az_64_en_bez_cestiny_2026_10_05`

**Příprava:** [`_render`](#symbol-7c1b65e902e7440f) (`en`) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** HTML obsahuje `EN_UVOD` následované `18&#8211;64 years). Date of birth is missing in the profile &#8212; targets without age adjustment.`, neobsahuje `Enter the date of birth` ani `18&#8211;65` a `_czech_hits(html) == []`.

**Meze:** Jen profil skupiny `dospeli` bez věku. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-7d940980e0cb19e5"></a>
#### 3. Při `VEK_SENIOR_OD` 70 uvede poznámka rozpětí 18–69

**ID:** `SYMBOL-7d940980e0cb19e5` · **Funkce:** `81–83` · **Dekorátor:** ř. 77–80 · **Původní název:** `test_hranice_senior_z_konstanty_2026_10_05`

**Příprava:** Parametrizace (`cs`, `CS_UVOD` + `18&#8211;69 let).`) a (`en`, `EN_UVOD` + `18&#8211;69 years).`); `monkeypatch` nastaví `er.VEK_SENIOR_OD` na 70; [`_render`](#symbol-7c1b65e902e7440f).

**Požadovaný assert contract:** Očekávaný text je v HTML.

**Meze:** Ověřuje odvození horní meze z konstanty seniora; dolní mez `VEK_DOSPELY_OD` test nemění. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b858a0c5e91b9435"></a>
#### 4. S věkem 40 let poznámka o cílech pro dospělé není

**ID:** `SYMBOL-b858a0c5e91b9435` · **Funkce:** `86–88` · **Původní název:** `test_s_vekem_poznamka_neni_2026_10_05`

**Příprava:** [`_render`](#symbol-7c1b65e902e7440f) (`cs`, `vek=40`).

**Požadovaný assert contract:** HTML neobsahuje `CS_UVOD`.

**Meze:** Jediný věk. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-a2b3c733c28cd4fa"></a>
#### 5. Katalogy textů reportu neobsahují rozpětí 18–65 ani 18–64

**ID:** `SYMBOL-a2b3c733c28cd4fa` · **Funkce:** `93–98` · **Dekorátor:** ř. 91–92 · **Původní název:** `test_katalog_bez_cisel_vekoveho_rozpeti_2026_10_05`

**Příprava:** Parametrizace `katalog` = `cs.REPORT_TEXTS` a `en.REPORT_TEXTS` (id `cs` a `en`).

**Požadovaný assert contract:** Žádná hodnota katalogu neobsahuje `18&#8211;65` ani `18&#8211;64`.

**Meze:** Docstring případu: čísla stojí v šabloně mimo fragmenty, jinak by anglická verze nepřeložila jinou hranici. Test kontroluje jen dva zápisy s entitou pomlčky. Vazba: bez CALC karty (případ kontroluje obsah katalogu textů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d4-4-dospeli-18-64-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d4_4_dospeli_18_64_2026_10_05.py` · **Umístění:** `1–98` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zadání D4-4: poznámka dřív uváděla 18–65 let, od D3-1 je senior od 65 let včetně. Komentář (D6-9, 5. 10. 2026) uvádí, že ruční „ADA 2025“ z poznámky zmizelo; `CS_UVOD` a `EN_UVOD` jsou úvody poznámky bez něj. Podle docstringu běží bez DB (`--noconftest`). Importuje `datetime`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `CS_UVOD` a `EN_UVOD` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; parametrizované jsou případy 3 a 5 (po dvou instancích).

<a id="symbol-7c1b65e902e7440f"></a>
#### `_render`

**ID:** `SYMBOL-7c1b65e902e7440f` · **Umístění:** `36–54` · **Role:** pomocná definice

Vstupy: jazyk a volitelný věk (`vek`). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, TBR 1 %, průměr 6,5 mmol/l) s profilem 3,9–10,0 mmol/l a skupinou `dospeli`; věk doplní jen při zadání; `tir_std_pct` 80. Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používají 4 z 5 případů modulu (č. 1, 2, 3, 4).

## Modul 7: `test_d4_5_uklid_2026_10_05.py`

**Zdroj:** `backend/tests/test_d4_5_uklid_2026_10_05.py`

Serverový modul D4-5 (5. 10. 2026, K-D3-4) hlídá úklid po opravách D2 a D3: smazané osiřelé klíče katalogů reportu a jejich dřívější české hodnoty v kódu, tvar slova dávka u čísla na začátku věty „málo dat“ ([`davka_tvar_d45`](../backend/report-popisky.md#symbol-0613e708033657d2), [`stacking_malo_dat_text_d22`](../backend/report-souvislosti.md#symbol-586e949e71b6e2fb) a překlad [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b)), větu jmenovatele „k z n dávek“ ([`stacking_jmenovatel_text`](../backend/report-souvislosti.md#symbol-6514aac3c6b81257)). Kontrolu pořadí bloků L4-33 a L4-42 v souboru zdrojů přesunul commit `700456a50` (19. 11. 2026, G-2) do soukromé části testu mimo veřejný kód. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul).

### Dohledatelné test cases

<a id="symbol-07706595994a182e"></a>
#### 1. Žádný z 18 smazaných klíčů není v českém ani anglickém katalogu

**ID:** `SYMBOL-07706595994a182e` · **Funkce:** `76–77` · **Dekorátor:** ř. 75 · **Původní název:** `test_smazane_klice_nejsou_v_katalogu_2026_10_05`

**Příprava:** Parametrizace `katalog` = `cs.REPORT_TEXTS` a `en.REPORT_TEXTS` (id `cs` a `en`); n-tice `SMAZANE`.

**Požadovaný assert contract:** Seznam klíčů `SMAZANE` přítomných v katalogu je prázdný.

**Meze:** Obsah katalogů se zde nečetl. Vazba: bez CALC karty (případ kontroluje obsah katalogu textů, ne výpočet).

<a id="symbol-8be24d6f617b8f68"></a>
#### 2. Žádná z 18 dřívějších českých hodnot není v řetězcích kódu složek `routers` a `services`

**ID:** `SYMBOL-8be24d6f617b8f68` · **Funkce:** `97–99` · **Původní název:** `test_smazane_hodnoty_nejsou_v_kodu_2026_10_05`

**Příprava:** Text z [`_retezce_kodu`](#symbol-a527809c42eacee6); n-tice `SMAZANE_HODNOTY`.

**Požadovaný assert contract:** Seznam hodnot obsažených v textu je prázdný.

**Meze:** Hledá přesné řetězce; jinak zapsané nebo za běhu složené znění by test nezachytil. Soubory čte helper za běhu; zde se nečetly. Vazba: bez CALC karty (případ kontroluje řetězce ve zdrojovém kódu, ne výpočet).

<a id="symbol-5da81494f5eddef4"></a>
#### 3. Tvar slova je „dávek“ pro 0, 5 a 19, „dávka“ pro 1 a „dávky“ pro 2 a 4

**ID:** `SYMBOL-5da81494f5eddef4` · **Funkce:** `106–107` · **Dekorátor:** ř. 104–105 · **Původní název:** `test_tvar_slova_2026_10_05`

**Příprava:** Parametrizace šesti dvojic (`n`, tvar); [`davka_tvar_d45`](../backend/report-popisky.md#symbol-0613e708033657d2).

**Požadovaný assert contract:** `rh.davka_tvar_d45(n) == tvar`.

**Meze:** Čísla 3 a 20 a víc test nezkouší. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-48c80c69816240c6"></a>
#### 4. Věta „málo dat“ má správný tvar u čísla na začátku česky i anglicky, s počtem neznámých dávek i bez něj

**ID:** `SYMBOL-48c80c69816240c6` · **Funkce:** `118–133` · **Dekorátor:** ř. 110–117 · **Původní název:** `test_malo_dat_tvar_cs_en_2026_10_05`

**Příprava:** Dvě parametrizace: pět trojic (`n`, začátek české věty, začátek anglické věty) pro 0, 1, 2, 5 a 19 a `m` `None` nebo 3 (10 instancí). Slovník s `doses_with_iob` = `n` a při zadaném `m` i `doses_unknown_iob`; [`stacking_malo_dat_text_d22`](../backend/report-souvislosti.md#symbol-586e949e71b6e2fb); [`localize_report_html`](../backend/jazyk-reportu.md#symbol-01acea5cd700e87b) nad odstavcem `<p>…</p>` s `en`; [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** Česká věta začíná očekávaným textem (např. `málo dat: 1 dávka se známým`); při zadaném `m` obsahuje `(u 3 dávek neznámý; potřeba`. Anglický překlad obsahuje očekávaný text (např. `too little data: 1 dose with known`), při zadaném `m` `(unknown for 3 doses; needed`, jinak `(needed &#8805; 20)`, a `_czech_hits(t_en) == []`.

**Meze:** Překlad se ověřuje nad samostatným odstavcem, ne nad celým reportem. Komentář: „u {m} dávek“ ve 2. pádě zůstává beze změny. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-c4b4320eb49bd19c"></a>
#### 5. Věta jmenovatele stackingu pro 1 z 2 dávek zůstává ve 2. pádě

**ID:** `SYMBOL-c4b4320eb49bd19c` · **Funkce:** `136–139` · **Původní název:** `test_k_z_n_davek_beze_zmeny_2026_10_05`

**Příprava:** [`stacking_jmenovatel_text`](../backend/report-souvislosti.md#symbol-6514aac3c6b81257) se slovníkem `doses_with_iob` 2, `total_stacking_events` 1 a `doses_unknown_iob` 1.

**Požadovaný assert contract:** Výsledek je přesně `1 z 2 dávek se známým aktivním inzulinem (u 1 dávek neznámý)`.

**Meze:** Hlídač beze změny pro jedinou kombinaci. Vazba: [CALC-REPORT-STACKING-ZOBRAZENI](../../medicina/report-souvislosti.md).

<a id="symbol-26b8e7a793012201"></a>
#### 6. Vyřazená jednotka

**ID:** `SYMBOL-26b8e7a793012201` · **Poslední poloha:** `143–150` (revize `f9a65be2d`) · **Jméno:** `test_l4_42_za_l4_33_v_oddilu_e_2026_10_05`

Případ na HEAD `aae0f183f` ve veřejném souboru není: commit `700456a50` (19. 11. 2026, G-2) ho přesunul do soukromé části testu mimo veřejný kód (čte soubor zdrojů, který veřejný export nenese). Identita zůstává kvůli stabilním odkazům; poloha platí pro revizi `f9a65be2d`.

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d4-5-uklid-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d4_5_uklid_2026_10_05.py` · **Umístění:** `1–143` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje body a), b) a d) zadání D4-5; bod c) je podle něj jen přejmenování existujícího testu bez nového testu. Podle docstringu běží bez DB (`--noconftest`) a testy kromě hlídačů beze změny měly před opravou padat (tvrzení autora testu). Importuje `ast`, `Path`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.report_html` jako `rh` a `localize_report_html`. Konstanty `BACKEND`, `SMAZANE` (18 klíčů) a `SMAZANE_HODNOTY` (18 dřívějších českých hodnot) nemají vlastní identitu; hodnoty se zde neopisují. Nemá `pytestmark` ani asynchronní případy; parametrizované jsou případy 1 (dvě instance), 3 (šest) a 4 (dvě parametrizace, 5 × 2 = 10 instancí).

<a id="symbol-a527809c42eacee6"></a>
#### `_retezce_kodu`

**ID:** `SYMBOL-a527809c42eacee6` · **Umístění:** `80–94` · **Role:** pomocná definice

Bez vstupu. Pro soubory `*.py` ve složkách `routers` a `services` (rekurzivně) přidá do výstupu celý text, řetězcové konstanty z `ast` a statické části f-řetězců (vložené výrazy nahradí znakem NUL); vrátí vše spojené novými řádky. Podle výskytu jména ve zdroji ho používá 1 z 5 případů veřejného souboru (č. 2).

## Modul 8: `test_d6_1_banner_hypa_heatmapa_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_1_banner_hypa_heatmapa_2026_10_05.py`

Serverový modul D6-1 (5. 10. 2026, S5-02, S5-03 a S5-88) hlídá v reportu pro lékaře banner „Hypoglykemie — primární nález“ (věta o mezinárodním TIR 3,9–10,0 a citace místo ručního „(ADA/ATTD)“), citaci u pravidla „TBR ma prioritu nad TIR“ a barvy, legendu a poznámku heatmapy rizika podle tabulky `SEMAFOR_PRAHY_B207`. Report sestavuje vlastní [`_render`](#symbol-8c90245fe8795728) přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Prahy tabulky popisuje karta [CALC-REPORT-PRAHY](../../medicina/report-prahy.md); zde se nehodnotí. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-458d71b6ff75d5ad"></a>
#### 1. Při mezinárodním TIR 62 % banner nepíše „je nad cílem“ ani „splnuje“ a uvede cíl ≥ 70 %

**ID:** `SYMBOL-458d71b6ff75d5ad` · **Funkce:** `105–110` · **Původní název:** `test_banner_tir_pod_cilem_nepise_nad_cilem_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tir=62.0`, `tbr1=5.0` a `tir_std=62.0`; výřez z [`_banner`](#symbol-7edcc129da2292a3).

**Požadovaný assert contract:** Banner neobsahuje `je nad cílem` ani `splnuje` a obsahuje `TIR 62,0% (3,9&#8211;10,0), cíl &#8805;&#160;70 %. Čas pod cílem má přednost před TIR`.

**Meze:** Hranice přesně 70 % se nezkouší. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9c35941d34970f61"></a>
#### 2. Při mezinárodním TIR 80 % banner uvede splnění cíle

**ID:** `SYMBOL-9c35941d34970f61` · **Funkce:** `113–118` · **Původní název:** `test_banner_tir_nad_cilem_splnuje_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tir=80.0`, `tbr1=5.0` a `tir_std=80.0`; [`_banner`](#symbol-7edcc129da2292a3).

**Požadovaný assert contract:** Banner obsahuje `splňuje cíl` a `TIR 80,0% (3,9&#8211;10,0) splňuje cíl &#8805;&#160;70 %` a neobsahuje `je nad cílem`.

**Meze:** Jediná hodnota nad hranicí. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-beec69e650189743"></a>
#### 3. Banner nemá ruční „(ADA/ATTD)“ a za větou o přednosti stojí číslo citace

**ID:** `SYMBOL-beec69e650189743` · **Funkce:** `121–126` · **Původní název:** `test_banner_bez_rucni_zkratky_s_citaci_l4_01_2026_10_05`

**Příprava:** Pro TIR 62 a 80 % [`_render`](#symbol-8c90245fe8795728) (`tbr1=5.0`, `tir_std` = TIR) a [`_banner`](#symbol-7edcc129da2292a3); nakonec HTML pro 62 %.

**Požadovaný assert contract:** Banner neobsahuje `(ADA/ATTD)` a obsahuje `přednost před TIR` následované horním indexem s číslem. HTML pro 62 % neobsahuje `⟦CIT:`.

**Meze:** Že jde o zdroj L4-01, uvádí název; test číslo zdroji nepřiřazuje. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-57f8379d1ebf37ef"></a>
#### 4. Při vlastním cíli do 13,0 hodnotí banner mezinárodní TIR a bez něj uvede jen větu o přednosti

**ID:** `SYMBOL-57f8379d1ebf37ef` · **Funkce:** `129–136` · **Původní název:** `test_banner_hodnoti_mezinarodni_tir_ne_tir_pacienta_2026_10_05`

**Příprava:** Nejdřív [`_render`](#symbol-8c90245fe8795728) s `tir=90.0`, `tbr1=5.0`, `tir_std=60.0` a `target_high=13.0`, potom totéž bez `tir_std`; [`_banner`](#symbol-7edcc129da2292a3).

**Požadovaný assert contract:** První banner obsahuje `TIR 60,0% (3,9&#8211;10,0), cíl` a neobsahuje `splnuje`. Druhý obsahuje `&#8505; Čas pod cílem má přednost před TIR<sup` a neobsahuje `TIR 90` ani `splnuje`.

**Meze:** TIR pacienta 90 % i mezinárodní TIR 60 % zadává test jako vstup; výpočet TIR se nespouští. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-fc7c4073885a478f"></a>
#### 5. Za pravidlem „TBR ma prioritu nad TIR“ stojí číslo citace a pokyn probrat vzorec s lékařem

**ID:** `SYMBOL-fc7c4073885a478f` · **Funkce:** `139–143` · **Původní název:** `test_pravidlo_tbr_priorita_s_citaci_l4_01_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tir=80.0`, `tbr1=5.0` a `tir_std=80.0`.

**Požadovaný assert contract:** Bezprostředně za prvním `TBR ma prioritu nad TIR` je horní index s číslem a do 400 znaků za kotvou je `vzorec nízkých hodnot probrat s lékařem.`.

**Meze:** Že jde o L4-01, uvádí jen název. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-a70dff0021676f5f"></a>
#### 6. U skupiny senior jsou buňky heatmapy s 1,5 % pod 3,9 červené

**ID:** `SYMBOL-a70dff0021676f5f` · **Funkce:** `148–151` · **Původní název:** `test_heatmapa_senior_1_5_procenta_cervena_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tbr1=1.5`, `tir_std=80.0`, `age_group="senior"` a heatmapou z [`_heatmapa`](#symbol-e0a07cd9abc14e6f) se 3 z 200 měření pod 3,9 v každé hodině; výřez z [`_heatmapa_html`](#symbol-a96ed7aea5b421e9) a barvy z [`_barvy_bunek`](#symbol-359cd2b080df72a6).

**Požadovaný assert contract:** Množina barev buněk je přesně `{_CERVENA}` (`#EF5350`).

**Meze:** Docstring modulu u tohoto modelu uvádí 70 let; test zadává jen skupinu `senior` bez věku. Skládání bloků heatmapy z hodinové mřížky se zde nečetlo. Vazba: [CALC-REPORT-MAPA](../../medicina/report-semafory.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8cebf44652bf5151"></a>
#### 7. U dospělého s 3 % pod 3,9 nejsou buňky červené ani oranžové a oranžová chybí i v legendě

**ID:** `SYMBOL-8cebf44652bf5151` · **Funkce:** `154–158` · **Původní název:** `test_heatmapa_dospely_3_procenta_ani_cervena_ani_oranzova_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tbr1=3.0`, `tir_std=80.0` a [`_heatmapa`](#symbol-e0a07cd9abc14e6f) se 6 z 200; [`_heatmapa_html`](#symbol-a96ed7aea5b421e9) a [`_barvy_bunek`](#symbol-359cd2b080df72a6).

**Požadovaný assert contract:** Barvy buněk neobsahují `_CERVENA` ani `_ORANZOVA` a výřez heatmapy neobsahuje `#FFA726`.

**Meze:** Jakou barvu buňky mají, test neurčuje. Vazba: [CALC-REPORT-MAPA](../../medicina/report-semafory.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-4b3cb8bed13042ed"></a>
#### 8. U dospělého jsou buňky s 4,5 % pod 3,9 červené

**ID:** `SYMBOL-4b3cb8bed13042ed` · **Funkce:** `161–163` · **Původní název:** `test_heatmapa_dospely_4_5_procenta_cervena_2026_10_05`

**Příprava:** [`_render`](#symbol-8c90245fe8795728) s `tbr1=4.5`, `tir_std=80.0` a [`_heatmapa`](#symbol-e0a07cd9abc14e6f) s 9 z 200; [`_heatmapa_html`](#symbol-a96ed7aea5b421e9) a [`_barvy_bunek`](#symbol-359cd2b080df72a6).

**Požadovaný assert contract:** Množina barev buněk je přesně `{_CERVENA}`.

**Meze:** Hranice přesně 4 % se nezkouší. Vazba: [CALC-REPORT-MAPA](../../medicina/report-semafory.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-73bb53b0801414df"></a>
#### 9. Legenda a poznámka heatmapy uvádějí práh z tabulky semaforů a změna tabulky se propíše do barvy, legendy i poznámky

**ID:** `SYMBOL-73bb53b0801414df` · **Funkce:** `166–181` · **Původní název:** `test_heatmapa_legenda_a_poznamka_z_tabulky_2026_10_05`

**Příprava:** Dospělý s `tbr1=3.0` a [`_heatmapa`](#symbol-e0a07cd9abc14e6f) se 6 z 200, potom totéž se skupinou `senior`; nakonec `monkeypatch.setitem` nastaví v `er.SEMAFOR_PRAHY_B207` klíč `pod_3_9` na 5,0 a report s `tbr1=4.5` a 9 z 200; [`_heatmapa_html`](#symbol-a96ed7aea5b421e9) a [`_barvy_bunek`](#symbol-359cd2b080df72a6).

**Požadovaný assert contract:** HTML neobsahuje `Konzistentní se semafory`. Výřez obsahuje `Pod 3,9 &#8805;&#160;4 %</span>`, neobsahuje `TBR &gt;5%` ani `TBR 2&#8211;5%` a obsahuje `Práh červené = cíl času pod 3,9 z tabulky semaforu (4 %, od 65 let 1 %).`. U seniora obsahuje `Pod 3,9 &#8805;&#160;1 % (od 65 let)</span>`. Po změně tabulky buňky nemají `_CERVENA` a výřez obsahuje `Pod 3,9 &#8805;&#160;5 %</span>` a `semaforu (5 %, od 65 let 1 %).`.

**Meze:** Hodnota tabulky se mění jen pro tento případ (`monkeypatch`). Prahy se zde nehodnotí. Vazba: [CALC-REPORT-MAPA](../../medicina/report-semafory.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9cb9f35ed309c4fe"></a>
#### 10. Anglický report s bannerem, pravidlem a heatmapou nemá češtinu ani staré texty

**ID:** `SYMBOL-9cb9f35ed309c4fe` · **Funkce:** `188–196` · **Dekorátor:** ř. 186–187 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_1_2026_10_05`

**Příprava:** Parametrizace tří čtveřic (TIR, `tir_std`, horní cíl, skupina): (62, 62, 10,0, bez skupiny), (80, 80, 10,0, `senior`) a (90, bez `tir_std`, 13,0, bez skupiny); [`_render`](#symbol-8c90245fe8795728) (`en`, `tbr1=5.0`, [`_heatmapa`](#symbol-e0a07cd9abc14e6f) se 6 z 200) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** `_czech_hits(html) == []`; HTML obsahuje `takes precedence over TIR`, `TBR takes priority over TIR` a `Red threshold = time-below-3.9 target` a neobsahuje `(ADA/ATTD)` ani `Consistent with the traffic lights`.

**Meze:** Barvy ani čísla v anglické verzi se nekontrolují. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-1-banner-hypa-heatmapa-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_1_banner_hypa_heatmapa_2026_10_05.py` · **Umístění:** `1–196` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje body a) banner a b) heatmapa zadání D6-1 a modely (TIR 62 a 80 %, buňky 1,5 %, 3 % a 4,5 %); u modelu 1,5 % uvádí 70 let, případ ale zadává jen skupinu `senior` bez věku. Podle docstringu běží bez DB (`--noconftest`). Importuje `re`, `datetime`, `pytest`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanty `UTC`, `_BANNER`, `_PRAVIDLO_KOTVA`, `_CERVENA` (`#EF5350`) a `_ORANZOVA` (`#FFA726`) nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; parametrizovaný je případ 10 (tři instance).

<a id="symbol-b0f11f1786959f01"></a>
#### `_blok`

**ID:** `SYMBOL-b0f11f1786959f01` · **Umístění:** `41–44` · **Role:** pomocná definice

Vstup: podíl pod 3,9 (`tbr1`, %). Vrátí statistiky části dne: TIR 80 %, TBR = vstup, TBR2 0 %, TAR = 20 − vstup, průměr 7,0 mmol/l, 500 měření, `below_target_percent` = vstup a minimum 3,5 mmol/l. Podle výskytu jména ve zdroji ho žádný z 10 případů modulu nevolá přímo; volá ho jen helper [`_render`](#symbol-8c90245fe8795728), třikrát (statistiky noci, dne a pozdního večera).

<a id="symbol-e0a07cd9abc14e6f"></a>
#### `_heatmapa`

**ID:** `SYMBOL-e0a07cd9abc14e6f` · **Umístění:** `47–54` · **Role:** pomocná definice

Vstup: počet měření pod 3,9 z 200 v hodině (`hypo_na_200`). Vrátí mřížku 7 × 24 buněk (průměr 7,0 mmol/l, SD 1,0, `hypo_count` = vstup, `tar_count` 0, `count` 200), `cgm_min` a `cgm_max` 7,0, `tir_high` 10,0 a oba počty buněk 168. Docstring: podíl pod 3,9 v každém bloku je vstup / 2 %. Podle výskytu jména ve zdroji ho používá 5 z 10 případů modulu (č. 6, 7, 8, 9, 10).

<a id="symbol-8c90245fe8795728"></a>
#### `_render`

**ID:** `SYMBOL-8c90245fe8795728` · **Umístění:** `57–85` · **Role:** pomocná definice

Klíčové vstupy: TIR (80), `tbr1` (5,0), volitelný `tir_std`, horní cíl (10,0), volitelná `age_group`, volitelná heatmapa a jazyk (`cs`). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TBR2 0 %, TAR = 100 − TIR − TBR, 4 000 měření, průměr 7,0 mmol/l, senzor 95 %) s `advanced`: profil s dolním cílem 3,9 a zadaným horním, skupina jen při zadání, statistiky noci, dne a pozdního večera z [`_blok`](#symbol-b0f11f1786959f01) s 0,5 % a nulové počty hypoglykémií úrovně 2; `tir_std_pct` a `heatmap_data` jen při zadání. Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá všech 10 případů modulu.

<a id="symbol-7edcc129da2292a3"></a>
#### `_banner`

**ID:** `SYMBOL-7edcc129da2292a3` · **Umístění:** `88–90` · **Role:** pomocná definice

Vstup: HTML. Vrátí úsek od textu `_BANNER` po první následující `</div></div>` včetně; chybí-li, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-a96ed7aea5b421e9"></a>
#### `_heatmapa_html`

**ID:** `SYMBOL-a96ed7aea5b421e9` · **Umístění:** `93–95` · **Role:** pomocná definice

Vstupy: HTML a nadpis (výchozí `Heatmapa glykemického rizika`). Vrátí úsek od nadpisu po první `</div>` za první následující `</table>` a dalších 6 000 znaků. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 6, 7, 8, 9).

<a id="symbol-359cd2b080df72a6"></a>
#### `_barvy_bunek`

**ID:** `SYMBOL-359cd2b080df72a6` · **Umístění:** `98–100` · **Role:** pomocná definice

Vstup: výřez heatmapy. V části před první `</table>` najde barvy pozadí ve tvaru `background:#RRGGBB;border-radius:3px;cursor:default` a vrátí jejich množinu. Podle výskytu jména ve zdroji ho používají 4 z 10 případů modulu (č. 6, 7, 8, 9).

## Modul 9: `test_d6_2_fakta_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_2_fakta_2026_10_05.py`

Serverový modul D6-2 (5. 10. 2026, S5-65, S5-52, S5-129 a S5-76) hlídá fakta v textu reportu pro lékaře: porovnání GMI a laboratorního HbA1c bez verdiktu a s citací, minimální dávku kandidátů na nezapsaná jídla z konstanty `PHANTOM_MIN_DAVKA_U` v detekci ([`_detect_phantom_meals`](../backend/report-phantom-isf-auc.md#symbol-83811cfcddda5352)) i v textu, větu o podílu korekčních bolusů, horní mez pacienta v tooltipu jídel a popis SpO2 bez slova „SNÍŽENÁ“. Report sestavuje vlastní [`_render`](#symbol-e972b44b7f3bf7cc) přes [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-19fbcc17f0bff01d"></a>
#### 1. Porovnání GMI a HbA1c nemá verdikt ani barvu a uvede rozdíl −0,4 procentního bodu

**ID:** `SYMBOL-19fbcc17f0bff01d` · **Funkce:** `117–126` · **Původní název:** `test_gmi_hba1c_bez_verdiktu_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_gmi_adv`](#symbol-408736483a8f122f).

**Požadovaný assert contract:** HTML neobsahuje `podhodnocuje`, `nadhodnocuje`, `Dobrá shoda` (v seznamu dvakrát: commit `98361b77b` převedl i dřívější tvar bez diakritiky), `glycation gap`, `glykační mezera`, `běžná shoda` ani `Bergenstal 2018, <i>` a obsahuje `Rozdíl GMI &minus; HbA1c: <b>-0,4</b> procentního bodu`. Karta od `Rozdíl (GMI &minus; HbA1c)` po první `</div></div>` obsahuje `-0,4` a `procentního bodu` a neobsahuje `#2563EB` ani `#D97706`.

**Meze:** Rozdíl −0,4 je zadaný v payloadu, nepočítá se. Vazba: [CALC-REPORT-GMI-LAB-HBA1C](../../technika/report-laboratorni-souhrny.md).

<a id="symbol-54a7f85a7cbd3671"></a>
#### 2. Věta o studii uvádí 51 % a 28 % se stejným číslem citace na obou místech

**ID:** `SYMBOL-54a7f85a7cbd3671` · **Funkce:** `129–139` · **Původní název:** `test_gmi_hba1c_veta_51_procent_s_citaci_l4_04_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_gmi_adv`](#symbol-408736483a8f122f); konstanty `rh._GMI_HBA1C_STUDIE_D62` a `rh._GMI_HBA1C_STUDIE_D62_CS`; [`_cislo_za`](#symbol-3d242dfd00444001).

**Požadovaný assert contract:** HTML obsahuje `51 %` a `28 %`. Čísla za oběma konstantami existují a rovnají se. HTML neobsahuje `⟦CIT:`, část za kotvou `zdroje` (atribut `id` v HTML) obsahuje `Bergenstal` a HTML obsahuje `Rozdíl GMI vs. HbA1c je běžný jev a sám o sobě nic nediagnostikuje`.

**Meze:** Hodnoty konstant se zde nečetly. Komentář uvádí Bergenstal jen v oddílu Zdroje; test kontroluje jen výskyt za kotvou `zdroje`, ne nepřítomnost jinde. Vazba: bez CALC karty (případ kontroluje citace a texty reportu, ne výpočet).

<a id="symbol-a0a612e76b521021"></a>
#### 3. Box detekce kandidátů na nezapsaná jídla uvádí čtyřikrát práh 5 U a nikde 3 U

**ID:** `SYMBOL-a0a612e76b521021` · **Funkce:** `144–152` · **Původní název:** `test_phantom_text_minimalni_davka_5_u_vsude_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_phantom_adv`](#symbol-3f68e2daa845500a) (výchozí `delayed=1`).

**Požadovaný assert contract:** HTML neobsahuje `&gt;3U`. Box od `&#128269; Detekováno` po první `</div>` obsahuje `&gt;5U` právě čtyřikrát a texty `U + CGM +2,5 za 45 min před bolusem`, `U + CGM +1,5 za 60 min před bolusem`, `U + CGM +1,0 za 90 min před bolusem` a `nárůst +1,5 za 90–180 min po bolusu`.

**Meze:** Kritéria CGM jsou zde jen text boxu; detekci případ nespouští. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-897ff4c56540cabb"></a>
#### 4. Věta o podílu korekčních bolusů uvede 32 % při přeřazení 4 kandidátů a současných 40 %

**ID:** `SYMBOL-897ff4c56540cabb` · **Funkce:** `155–163` · **Původní název:** `test_phantom_veta_o_podilu_korekci_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_phantom_adv`](#symbol-3f68e2daa845500a).

**Požadovaný assert contract:** HTML neobsahuje `nikoliv`, `Skutečný podíl`, `Bez těchto` ani `se všemi` a obsahuje `Kdyby těchto <b>4</b> kandidátů byly jídelní bolusy, podíl korekčních bolusů by byl <b>32%</b> (teď 40%).`.

**Meze:** Platí kód: docstring modulu (ř. 13–14) uvádí jako nové znění větu „Bez těchto N kandidátů … (se všemi Y %)“; komentář případu (D7-7, 6. 10. 2026, K-D6-2) a aserce toto znění zakazují a vyžadují větu „Kdyby těchto …“. Komentář odvozuje 32 % jako 16 z 50 bolusů; výpočet se zde nehodnotí. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-2d60f449698497e7"></a>
#### 5. Konstanta minimální dávky 5,0 U je v detekci čtyřikrát a její změna na 6,0 se propíše do textu

**ID:** `SYMBOL-2d60f449698497e7` · **Funkce:** `166–172` · **Původní název:** `test_phantom_konstanta_v_detekci_i_textu_2026_10_05`

**Příprava:** Text [`_detect_phantom_meals`](../backend/report-phantom-isf-auc.md#symbol-83811cfcddda5352) přes `inspect.getsource`; `monkeypatch` nastaví `er.PHANTOM_MIN_DAVKA_U` na 6,0; [`_render`](#symbol-e972b44b7f3bf7cc) s [`_phantom_adv`](#symbol-3f68e2daa845500a).

**Požadovaný assert contract:** `er.PHANTOM_MIN_DAVKA_U == 5.0`. Text funkce obsahuje `dose.amount > PHANTOM_MIN_DAVKA_U` právě čtyřikrát a neobsahuje `> 5.0` ani `> 3.0`. HTML po změně obsahuje `&gt;6U` právě čtyřikrát.

**Meze:** Textová kontrola zdroje detekce, ne její běh. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-72bf5b56546f41f8"></a>
#### 6. Detekce najde kandidáta jen u dávky ostře nad 5 U

**ID:** `SYMBOL-72bf5b56546f41f8` · **Funkce:** `184–191` · **Dekorátor:** ř. 183 · **Původní název:** `test_phantom_detekce_beze_zmeny_prah_ostre_nad_5_2026_10_05`

**Příprava:** Parametrizace (dávka, očekávaný počet): (5,0; 0), (5,1; 1) a (3,5; 0). Řada CGM z [`_row`](#symbol-3769ed29c33a22bd) po 5 min od −120 do +180 min kolem 1. 9. 2026 12:00 UTC: 6,0 mmol/l do −60 min, potom lineárně na 8,0 mmol/l v čase dávky a dál 8,0 mmol/l; jedna dávka z [`_davka`](#symbol-120251e2249fabaf) v čase 0 bez jídla; [`_detect_phantom_meals`](../backend/report-phantom-isf-auc.md#symbol-83811cfcddda5352) s prázdným třetím seznamem.

**Požadovaný assert contract:** `out["count"] == ocekavano`.

**Meze:** Docstring: střední úroveň (+2,0 za 60 min) se počítá jen ostře nad 5 U; test dokládá jen počet kandidátů pro tři dávky, ne jejich úroveň. Prahy detekce se zde nehodnotí. Vazba: [CALC-REPORT-PHANTOM-CANDIDATES](../../technika/report-phantom-jidla.md).

<a id="symbol-a40c27a3a20c970b"></a>
#### 7. Tooltip jídel uvádí horní mez pacienta 9,0 mmol/l místo cíle ADA 2024

**ID:** `SYMBOL-a40c27a3a20c970b` · **Funkce:** `196–202` · **Původní název:** `test_tooltip_horni_mez_pacienta_ne_ada_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_meal_adv`](#symbol-a9a00f0f1d993699) a horním cílem 9,0 mmol/l.

**Požadovaný assert contract:** HTML neobsahuje `ADA 2024 cíl`, obsahuje `(vaše horní mez: &lt;9,0 mmol/L za 2h)` a `Vaše horní mez: &lt;9,0 mmol&sol;L` a malými písmeny neobsahuje `tvoje horní mez`.

**Meze:** Platí kód: docstring modulu (ř. 15) uvádí jako nové znění „tvoje horní mez“; komentář (R2-d, 7. 10. 2026, T-35) a aserce vyžadují vykání „vaše horní mez“ a tykání zakazují. Vazba: bez CALC karty (případ kontroluje text z hodnot zadaných v payloadu, ne výpočet).

<a id="symbol-effed4638a55848f"></a>
#### 8. Popis SpO2 uvádí 3 ze 7 nocí pod 95 % bez slova SNIZENA

**ID:** `SYMBOL-effed4638a55848f` · **Funkce:** `207–210` · **Původní název:** `test_spo2_popis_bez_snizena_2026_10_05`

**Příprava:** [`_render`](#symbol-e972b44b7f3bf7cc) s [`_oura_adv`](#symbol-35a541ecaa5d73e6).

**Požadovaný assert contract:** HTML neobsahuje `SNIZENA` a obsahuje `3 z 7 nocí pod 95 %`.

**Meze:** Počty nocí jsou zadané v `spo2_screening`; klasifikace se nespouští. Vazba: bez CALC karty (případ kontroluje text z hodnot zadaných v payloadu, ne výpočet).

<a id="symbol-8e748e8a68bd5dde"></a>
#### 9. Anglický report pro GMI, kandidáty, jídla a Oura nemá češtinu a má anglická znění

**ID:** `SYMBOL-8e748e8a68bd5dde` · **Funkce:** `216–236` · **Dekorátor:** ř. 215 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_2_2026_10_05`

**Příprava:** Parametrizace `extra` `gmi`, `phantom`, `meal` a `oura` vybere payload z [`_gmi_adv`](#symbol-408736483a8f122f), [`_phantom_adv`](#symbol-3f68e2daa845500a), [`_meal_adv`](#symbol-a9a00f0f1d993699) nebo [`_oura_adv`](#symbol-35a541ecaa5d73e6); [`_render`](#symbol-e972b44b7f3bf7cc) (`en`) a [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** `_czech_hits(html) == []` a HTML neobsahuje `SNIZENA` ani `noci`. GMI: obsahuje `51 %` a `percentage points`. Kandidáti: neobsahuje `Without these` a obsahuje `If these <b>4</b> candidates were meal boluses`. Jídla: obsahuje `(your upper limit: &lt;10.0` a `Your upper limit: &lt;10.0 mmol&sol;L` a neobsahuje `(ADA 2024 target: &lt;` ani `ADA 2024 target: &lt;10.0 mmol&sol;L`. Oura: obsahuje `3 of 7 nights below 95 %`.

**Meze:** Komentář: jiné věty s „ADA 2024 target“ odstraní až D6-8; test kontroluje jen dva tvary. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-2-fakta-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_2_fakta_2026_10_05.py` · **Umístění:** `1–236` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje body a) až d) zadání D6-2; znění vět v bodech b) a c) odpovídá stavu před pozdějšími změnami, které uvádějí komentáře případů (D7-7, 6. 10. 2026; R2-d, 7. 10. 2026; rozpory evidované u případů 4 a 7). Podle docstringu běží bez DB (`--noconftest`). Importuje `inspect`, `re`, `datetime`, `timedelta`, `SimpleNamespace`, `pytest`, `routers.export_report` jako `er` a `routers.report_html` jako `rh`. Konstanta `UTC` nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy; parametrizované jsou případy 6 (tři instance) a 9 (čtyři instance).

<a id="symbol-408736483a8f122f"></a>
#### `_gmi_adv`

**ID:** `SYMBOL-408736483a8f122f` · **Umístění:** `37–52` · **Role:** pomocná definice

Bez vstupu. Vrátí `advanced` s `gmi_hba1c_delta` (GMI 7,0 %, laboratorní HbA1c 7,4 %, rozdíl −0,4, 30 dní od odběru, dřívější interpretace `GMI podhodnocuje HbA1c`, spolehlivé) a `gmi_lab_hba1c` (GMI 7,0 % a 53,0 mmol/mol, HbA1c 7,4 %, `delta_pct` −0,4, `agreement` `gmi_lower`, odběr 1. 9. 2026, zdroj `profile`, bez převodu). Docstring: dřív „GMI podhodnocuje“. Podle výskytu jména ve zdroji ho používají 3 z 9 případů modulu (č. 1, 2, 9).

<a id="symbol-3f68e2daa845500a"></a>
#### `_phantom_adv`

**ID:** `SYMBOL-3f68e2daa845500a` · **Umístění:** `55–63` · **Role:** pomocná definice

Vstup: počet opožděných kandidátů (`delayed`, výchozí 1). Vrátí `basal_bolus` (bazál 45 %, bolus 55 %, 30 jídelních a 20 korekčních bolusů, podíl korekcí 40 %, úspěšnost korekcí 60 %) a `phantom_meals` s počtem 3 + `delayed`, po jednom kandidátovi vysoké, střední a nízké úrovně, `delayed` opožděných a prázdným seznamem bolusů. Podle výskytu jména ve zdroji ho používají 4 z 9 případů modulu (č. 3, 4, 5, 9).

<a id="symbol-a9a00f0f1d993699"></a>
#### `_meal_adv`

**ID:** `SYMBOL-a9a00f0f1d993699` · **Umístění:** `66–73` · **Role:** pomocná definice

Bez vstupu. Vrátí `meal_aggregates` se dvěma agregáty z vnořené [`_meal_adv._a`](#symbol-30c96fb5db104203): `Rohlik` (AUC 300,0) a `Ryze` (AUC 250,0). Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 7, 9).

<a id="symbol-30c96fb5db104203"></a>
#### `_meal_adv._a`

**ID:** `SYMBOL-30c96fb5db104203` · **Umístění:** `67–72` · **Role:** pomocná definice · **Vlastník:** [`_meal_adv`](#symbol-a9a00f0f1d993699)

Pojmenovaná vnořená funkce helperu [`_meal_adv`](#symbol-a9a00f0f1d993699) s vlastní logikou (pomocná definice s lexikálním vlastníkem). Vstupy: jméno a AUC. Vrátí agregát jídla: 4 výskyty, průměrná i mediánová AUC = vstup, průměrný vrchol 11,0 mmol/l, trend `stable`, úspěšnost 50 % (2 ze 4), podíl TAR 50 % (2 ze 4) a příspěvek k TAR 10 %. Podle zdroje ji volá jen vlastník [`_meal_adv`](#symbol-a9a00f0f1d993699), dvakrát na ř. 73; případy ji nevolají přímo.

<a id="symbol-35a541ecaa5d73e6"></a>
#### `_oura_adv`

**ID:** `SYMBOL-35a541ecaa5d73e6` · **Umístění:** `76–85` · **Role:** pomocná definice

Bez vstupu. Vrátí `oura` s dostupnými daty za 7 dní (1.–7. 9. 2026: skóre spánku 80, HRV 40,0, klidový tep 50,0, odchylka teploty 0,1, SpO2 94,0 %, hluboký spánek 20 %), průměry, připravenost 75 a `spo2_screening` (průměr 94,0, klasifikace `low`, 3 nízké a 0 kritických ze 7 nocí, bez příznaku OSA). Podle výskytu jména ve zdroji ho používají 2 z 9 případů modulu (č. 8, 9).

<a id="symbol-e972b44b7f3bf7cc"></a>
#### `_render`

**ID:** `SYMBOL-e972b44b7f3bf7cc` · **Umístění:** `88–106` · **Role:** pomocná definice

Vstupy: slovník doplňků `advanced`, jazyk (`cs`) a horní cíl (10,0). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 75 %, TBR 2 %, TAR 23 %, průměr 8,0 mmol/l, SD 2,5, CV 31 %, GMI 7,0 % a 53,0 mmol/mol, průměrná TDD 40,0 U, 14 dní s daty) s profilem od 3,9 do zadaného horního cíle, `tir_std_pct` 75 a doplňky. Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 8 z 9 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9).

<a id="symbol-3d242dfd00444001"></a>
#### `_cislo_za`

**ID:** `SYMBOL-3d242dfd00444001` · **Umístění:** `109–112` · **Role:** pomocná definice

Vstupy: HTML a kotva. Vrátí číslo z horního indexu bezprostředně za prvním výskytem kotvy, jinak `None`; chybí-li kotva, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 2).

<a id="symbol-3769ed29c33a22bd"></a>
#### `_row`

**ID:** `SYMBOL-3769ed29c33a22bd` · **Umístění:** `175–176` · **Role:** pomocná definice

Vstupy: čas a hodnota (mmol/l). Vrátí `SimpleNamespace` s `timestamp` a `value`. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 6).

<a id="symbol-120251e2249fabaf"></a>
#### `_davka`

**ID:** `SYMBOL-120251e2249fabaf` · **Umístění:** `179–180` · **Role:** pomocná definice

Vstupy: čas a dávka (U). Vrátí `SimpleNamespace` s `timestamp`, `amount` a `meal_event_id` `None`. Podle výskytu jména ve zdroji ho používá 1 z 9 případů modulu (č. 6).

## Modul 10: `test_d6_3_rozpory_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_3_rozpory_2026_10_05.py`

Serverový modul D6-3 (5. 10. 2026, S5-04, S5-27, S5-81 a S5-98) hlídá, že report pro lékaře nemá věty v rozporu s dřívějšími rozhodnutími: kardiovaskulární riziko u CV (místo něj dvě citace), větu o cíli léčby u trendu, větu „Více spánku = …“ (místo ní popis souvislosti podle [`calc_sleep_cgm_corr`](../backend/report-spanek-bb.md#symbol-3637d8030124d2a9)) a slova „vliv“ a „efektivita“ u doby zotavení. Report sestavuje vlastní [`_render`](#symbol-c1e444a9368d9aa9) přes [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65), [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) a dále `_render` z modulu `tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` (zde `_render_zotaveni`); ten patří jiné dávce a zde se nečetl. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (odložený modul). Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-6b0c544adb28a100"></a>
#### 1. Věta o vysoké variabilitě CV 42 % nemá kardiovaskulární riziko a nese dvě citace

**ID:** `SYMBOL-6b0c544adb28a100` · **Funkce:** `86–93` · **Původní název:** `test_cv_bez_kardiovaskularniho_rizika_s_citaci_2026_10_05`

**Příprava:** [`_render`](#symbol-c1e444a9368d9aa9) s `cv=42.0`; [`_cislo_za`](#symbol-90a0eaab6af48013) tohoto modulu (připouští čárku mezi čísly).

**Požadovaný assert contract:** HTML neobsahuje `kardiovaskulární riziko` a obsahuje `<strong>Vysoká variabilita:</strong> CV 42,0% (cíl ≤36%)`; horní index za touto kotvou existuje a jeho text obsahuje čárku. HTML neobsahuje `⟦CIT:`.

**Meze:** Že jde o citace L4-08 a L4-02, uvádí jen komentář; test kontroluje jen čárku. CV 42 % je zadané v payloadu. Vazba: [CALC-MEAN-SD-CV](../../medicina/statistiky.md).

<a id="symbol-598a9e12f5914a70"></a>
#### 2. Popis trendu nemá větu o cíli léčby a zdroj rendereru ji neobsahuje

**ID:** `SYMBOL-598a9e12f5914a70` · **Funkce:** `98–103` · **Původní název:** `test_trend_bez_vety_o_cili_lecby_2026_10_05`

**Příprava:** [`_render`](#symbol-c1e444a9368d9aa9) s výchozími hodnotami; text modulu `routers.report_html` přes `inspect.getsource`.

**Požadovaný assert contract:** HTML neobsahuje `Trend je nejdůležitější` ani `cílem léčby` a obsahuje `Graf zobrazuje vývoj TIR, GMI a CV za posledních 12 měsíců.</div>`. Zdroj neobsahuje `'<strong>Trend je nejdůležitější`.

**Meze:** Ve zdroji se hledá jen jeden tvar zápisu věty. Vazba: [CALC-REPORT-MONTHLY-TREND](../../technika/report-historicka-obdobi.md).

<a id="symbol-4eca40a07551ef49"></a>
#### 3. Věta o směru souvislosti spánku a ranní glykémie je jen při r ±0,9; při ±0,5 a 0,2 report uvede nejistý výsledek

**ID:** `SYMBOL-4eca40a07551ef49` · **Funkce:** `124–132` · **Dekorátor:** ř. 117–123 · **Původní název:** `test_spanek_popis_souvislosti_2026_10_05`

**Příprava:** Parametrizace (r, očekávaná věta): (−0,9, `_SPANEK_NIZSI`), (0,9, `_SPANEK_VYSSI`) a pro −0,5, 0,5 a 0,2 bez věty. [`_render`](#symbol-c1e444a9368d9aa9) s daným `r`; interpretaci v payloadu vybere helper podle `r` z katalogu přes [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65).

**Požadovaný assert contract:** Bez očekávané věty HTML neobsahuje žádnou ze dvou vět o směru ani `<b>Bez významné korelace</b>` a obsahuje `n = 10 nocí s daty &#8212; zatím nejisté</b>`. S očekávanou větou obsahuje tuto větu v `<b>…</b>`. V obou větvích HTML neobsahuje `Více spánku`.

**Meze:** Platí kód: docstring modulu (ř. 11–13) uvádí znění „v tvých datech“ a beze změny prahy `|r| > 0,3` pro větu o směru; komentáře (R-1.4, 6. 10. 2026, DO-4; R2-d, 7. 10. 2026, T-35) a aserce vyžadují vykání „ve vašich datech“ a pro r ±0,5 při 10 nocích žádnou větu o směru. Práh 0,3 ve zdroji [`calc_sleep_cgm_corr`](../backend/report-spanek-bb.md#symbol-3637d8030124d2a9) test dál vyžaduje (případ 4); rozpor se týká věty v reportu, ne tohoto prahu. Interval spolehlivosti zmiňuje jen komentář; výpočet se zde nehodnotí. Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md), [CALC-REPORT-KORELACE](../../medicina/report-souvislosti.md).

<a id="symbol-5bff7867294ccbf5"></a>
#### 4. Export čte nové klíče vět o spánku s prahy 0,3 a texty v obou katalozích mají doložku, že nejde o příčinu (anglický je ASCII)

**ID:** `SYMBOL-5bff7867294ccbf5` · **Funkce:** `135–143` · **Původní název:** `test_spanek_export_cte_nove_klice_prahy_beze_zmeny_2026_10_05`

**Příprava:** Text [`calc_sleep_cgm_corr`](../backend/report-spanek-bb.md#symbol-3637d8030124d2a9) přes `inspect.getsource`; `cs.MESSAGES` a `en.MESSAGES`.

**Požadovaný assert contract:** Text obsahuje `_tr("report.sleep.delsi_nizsi_d6") if r < -0.3` a `if abs(r) <= 0.3` a neobsahuje `report.sleep.more_lower` ani `report.sleep.more_higher`. Pro klíče `report.sleep.delsi_nizsi_d6` a `report.sleep.delsi_vyssi_d6` je anglický text ASCII, český obsahuje `ne příčina` a anglický `not a cause`. Požadavek ASCII pro český text commit `98361b77b` odebral (komentář: česká zpráva je s diakritikou).

**Meze:** Textová kontrola zdroje; prahy se zde nehodnotí a obsah katalogů se nečetl. Vazba: [CALC-REPORT-SLEEP-MORNING](../../technika/report-spanek-bb.md).

<a id="symbol-a401562bb8c47d14"></a>
#### 5. Sekce doby zotavení nemá „vliv“ ani „efektivitu“ a má neutrální nadpisy

**ID:** `SYMBOL-a401562bb8c47d14` · **Funkce:** `150–158` · **Dekorátor:** ř. 149 · **Původní název:** `test_zotaveni_bez_vlivu_a_efektivity_2026_10_05`

**Příprava:** Parametrizace `r05` `True` a `False`; `_render_zotaveni(r05=…)` z modulu `tests/test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py` (zde nečten); [`_bez_dnesnich`](#symbol-8de077dcaa37600e).

**Požadovaný assert contract:** [`_bez_dnesnich`](#symbol-8de077dcaa37600e) vrátí prázdný seznam, HTML malými písmeny neobsahuje `efektivit` a obsahuje `&#9889; Doba zotavení se zapsanou léčbou a bez ní` právě dvakrát. Při `True` obsahuje `Záchranné sacharidy — zapsaná léčba a doba zotavení`, jinak `Nedostatek dat pro porovnání doby zotavení.`.

**Meze:** Co parametr `r05` v helperu jiného modulu nastavuje, se zde nečetlo. Vazba: bez CALC karty (případ kontroluje nadpisy a texty sekce zotavení, ne výpočet).

<a id="symbol-c89b071ccdb06ff6"></a>
#### 6. Čtyři české varianty reportu neobsahují žádnou z osmi vyřazených vět

**ID:** `SYMBOL-c89b071ccdb06ff6` · **Funkce:** `163–166` · **Původní název:** `test_zadny_text_dnes_v_cz_reportu_2026_10_05`

**Příprava:** [`_render`](#symbol-c1e444a9368d9aa9) s výchozími hodnotami a s `r=0.5` a `_render_zotaveni` s `r05` `True` a `False`.

**Požadovaný assert contract:** Pro všechna čtyři HTML vrátí [`_bez_dnesnich`](#symbol-8de077dcaa37600e) prázdný seznam.

**Meze:** Hledá jen přesné řetězce n-tice `DNES`. Vazba: bez CALC karty (případ kontroluje nepřítomnost vyřazených vět ve čtyřech českých variantách reportu, ne výpočet).

<a id="symbol-caff9c98eabafa28"></a>
#### 7. Anglické varianty CV a spánku, českého payloadu spánku a zotavení nemají češtinu ani „effectiveness“

**ID:** `SYMBOL-caff9c98eabafa28` · **Funkce:** `170–196` · **Dekorátor:** ř. 169 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_3_2026_10_05`

**Příprava:** Parametrizace `varianta`: `cv_spanek` (anglický report s r −0,5 a −0,9), `spanek_cz_payload` (anglický report s českou interpretací, r 0,5 a 0,9), `r05` a `bez_r05` (`_render_zotaveni` v angličtině); [`_czech_hits`](soukromi-report-cache-predstranka-a-pravdivost.md#symbol-6af482342fef9b13).

**Požadovaný assert contract:** `cv_spanek`: s r −0,5 HTML neobsahuje `(an association, not a cause)` a obsahuje `still uncertain`; s r −0,9 obsahuje `(an association, not a cause)` a `(target ≤36%)` a malými písmeny neobsahuje `cardiovascular`. `spanek_cz_payload`: s r 0,5 neobsahuje `tends to be higher (an association, not a cause)`, s r 0,9 ho obsahuje. `r05`: obsahuje `Rescue carbs — recorded treatment and recovery time` a `Recovery time with and without recorded treatment`. `bez_r05`: obsahuje `Not enough data to compare recovery times.`. Nakonec `_czech_hits(html) == []` a HTML malými písmeny neobsahuje `effectiveness`.

**Meze:** U variant spánku se čeština a `effectiveness` kontrolují jen v posledním sestaveném HTML (r −0,9, resp. 0,9). Komentář: starší český payload přeloží katalog `report.d6.spanek_*`; katalog se zde nečetl. Vazba: bez CALC karty (případ kontroluje jazyk a vybrané texty, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-d6-3-rozpory-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_3_rozpory_2026_10_05.py` · **Umístění:** `1–196` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje čtyři body zadání D6-3; znění bodu S5-81 odpovídá stavu před pozdějšími změnami (R-1.4, 6. 10. 2026; R2-d, 7. 10. 2026), které uvádějí komentáře u konstant `_SPANEK_NIZSI` a `_SPANEK_VYSSI` (rozpor evidovaný u případu 3). Podle docstringu běží bez DB (`--noconftest`). Importuje `inspect`, `re`, `datetime`, `pytest`, katalogy `locales.cs` a `locales.en`, `routers.export_report` jako `er`, `routers.report_html` jako `rh`, `_render` z modulu D2-3 a `translator`. Konstanty `UTC`, `DNES` (osm vyřazených vět), `_SPANEK_NIZSI` a `_SPANEK_VYSSI` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy; parametrizované jsou případy 3 (pět instancí), 5 (dvě) a 7 (čtyři).

<a id="symbol-c1e444a9368d9aa9"></a>
#### `_render`

**ID:** `SYMBOL-c1e444a9368d9aa9` · **Umístění:** `47–71` · **Role:** pomocná definice

Vstupy: CV (42,0 %), korelace `r` (−0,5), jazyk (`cs`) a volitelný jazyk interpretace. Text interpretace vybere [`translator`](../backend/jazyk-reportu.md#symbol-70cb8f7c672a4b65) jazyka interpretace (jinak jazyka reportu): pro `r < -0.3` klíč `report.sleep.delsi_nizsi_d6`, pro `abs(r) <= 0.3` klíč `report.correlation.none`, jinak `report.sleep.delsi_vyssi_d6`. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní (TIR 80 %, TBR 1 %, průměr 7,0 mmol/l, SD 2,9, CV = vstup, senzor 95 %) s profilem 3,9–10,0 mmol/l, `tir_std_pct` 80 a `sleep_cgm` (dostupné, `r`, 10 nocí, průměrný spánek 7,1 h, interpretace, 10 párů po 7,0 h a 7,0 mmol/l). Vrátí [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1, 2, 3, 6, 7).

<a id="symbol-90a0eaab6af48013"></a>
#### `_cislo_za`

**ID:** `SYMBOL-90a0eaab6af48013` · **Umístění:** `74–77` · **Role:** pomocná definice

Vstupy: HTML a kotva. Vrátí obsah horního indexu bezprostředně za prvním výskytem kotvy jako číslice a čárky (např. dvě citace), jinak `None`; chybí-li kotva, vyhodí `ValueError`. Podle výskytu jména ve zdroji ho používá 1 z 7 případů modulu (č. 1).

<a id="symbol-8de077dcaa37600e"></a>
#### `_bez_dnesnich`

**ID:** `SYMBOL-8de077dcaa37600e` · **Umístění:** `80–81` · **Role:** pomocná definice

Vstup: HTML. Vrátí seznam vět z n-tice `DNES`, které HTML obsahuje. Podle výskytu jména ve zdroji ho používají 2 z 7 případů modulu (č. 5, 6).

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy a docstringy jako „všude“, „beze změny“ nebo „jedna citace“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností výrazu ve zdroji funkce nebo modulu, ne jeho během; meze to uvádějí. Hodnoty v payloadech jsou zadané testem, ne vypočtené z měření. Tvrzení o produkčním chování (prahy, konstanty, katalogy textů, čísla citací) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 102 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, fixture `backend/tests/conftest.py`, helpery importované z jiných testových modulů (`test_d2_2_stacking_minimum_2026_10_03.py`, `test_d2_3_zotaveni_bez_hodnoceni_2026_10_03.py`, `test_report_en_p3b_2026_09_28.py`, `test_report_no_false_reassurance_2026_08.py`), soubory `CLAUDE.md` a `docs/audit-medicinsky-2026-10/ZDROJE.md` ani zařízení. Produkční moduly routerů, služeb, katalogů textů a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
