# Testy backendu: události pod 3,0, text nemoci, úlohy na pozadí, Health Connect, diagnostika, Oura, výmaz souborů a verze

**Vlastník oblasti:** vývoj / serverové testy událostí pod 3,0 v reportu, textu možné nemoci, úloh na pozadí, parametrů IOB, volitelného Health Connect, odjmenování diagnostiky, zálohy skóre Oura, výmazu souborů účtu a verzí backendu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_b20_8_udalosti_pod_3_2026_10_03.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_b20_8_udalosti_pod_3_2026_10_03.py` | `a6bce40cdc850cb8ea8be35bbb512b3fbf73d6a1e24de80dfe79a277ef8e5004` | 147 |
| `backend/tests/test_b27_2_text_nemoci_2026_10_03.py` | `8cf29b063a6a931d30a9ff9412d4bf73ca999150493d04e0c8e73274b8f88682` | 77 |
| `backend/tests/test_b4_ulohy_na_pozadi_2026_09_29.py` | `4e76b4c7e0e9cde29b06407cd8b7f777e07a0076975c8472de6ff31fe66d27ed` | 303 |
| `backend/tests/test_b7_dodelavka_2026_10_03.py` | `9f28538e653de4b06931a5f6dfeb0316583642ddc3191382c63235fac4f619c3` | 79 |
| `backend/tests/test_b7_hc_volitelny_2026_09_30.py` | `d7ebfc3cb74157847c8c649ad3d23c81dd2495c65eebc5e333b0126d9ea34cee` | 249 |
| `backend/tests/test_b7_hc_volitelny_db_2026_09_30.py` | `e372aebcf63be52f999b500f423266f9214c422183cef6aa0cc9a3d39e79397c` | 96 |
| `backend/tests/test_b8_diagnostika_odjmenovani_2026_10.py` | `0d394833984a4672b5d33991fa97d4dd6c97b9cac0a0baccbdaf567cccbd6e8b` | 254 |
| `backend/tests/test_b8_oura_zamek_zaloha_2026_10.py` | `2fea6c5de3870ab76703faa3148cbcb6d0c741f766effa265f2728b5923d0393` | 172 |
| `backend/tests/test_b8_vymaz_souboru_neovereno_2026_10.py` | `72c348b8fc632cb3f8a542eb5173ff6f0cdfec2f10a60dee1796d0c1d7b5eb4e` | 320 |
| `backend/tests/test_backend_version_2026_09_02.py` | `1c582da5d2b90ef9a36b727aa695779d6aeacbdff964bd59b33c525fd7cf0b90` | 79 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Epizody v reportu](../backend/report-epizody-zotaveni-frekvence.md) · [Ukazatele možné nemoci](../backend/ukazatele-mozne-nemoci.md) · [Životní cyklus](../backend/zivotni-cyklus.md) · [Parametry IOB](../backend/iob-parametry.md) · [Dohled pacientů](../backend/dohled-pacientu.md) · [Pacientské zdroje](../backend/pacientske-zdroje.md) · [Výmaz diagnostiky](../backend/diagnostika-vymaz.md) · [Oura](../backend/oura-provider-auth.md) · [Vlastní data](../backend/vlastni-data.md) · [Verze](../provoz/verze-a-ignorovani.md)

Deset serverových testových modulů hlídá události pod 3,0 mmol/l v reportu pro lékaře, jeden text při možné nemoci bez rady k dávce, úlohy na pozadí a jejich zámky v PostgreSQL, dodělávku parametrů IOB, volitelnost Health Connect v dohledu pacientů, odjmenování serverové diagnostiky po odvolání souhlasu, zálohu historického skóre Oura, výmaz souborů účtu s neověřitelnou cestou a shodu verzí backendu s changelogy. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 141 evidovaných identit: 63 terminálních test cases, 67 vlastních pomocných definic (funkce, fixture, třídy a jejich metody, z toho 11 pojmenovaných vnořených funkcí a tříd uvnitř případů a helperů), 10 registračních kořenů (každý modul jako celek) a 1 vnořená lambda. Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `472c9978d` existují. Modul 3 má navíc 6 nových symbolů mimo zmrazený inventář (3 případy a 3 pomocné funkce); mají vlastní kotvu a popis, ale nejsou klíči C1.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, inzulin a IOB v jednotkách U, teplota ve °C, pokles HRV a růst klidového tepu v %, čas v sekundách, minutách, hodinách nebo dnech podle testu. Golden hodnota v testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-CGM-EPISODES](../../medicina/epizody.md) a [CALC-REPORT-NIGHT-WINDOW](../../technika/report-jidlo-noc-stacking.md) — události pod 3,0 mmol/l, úroveň epizody a noční souhrn v reportu (modul 1).
- [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md) — ukazatele možné nemoci (teplota ve °C, pokles HRV a růst klidového tepu v %), které text nemoci uvádí (modul 2, případy 1 až 3).
- [CALC-IOB](../../medicina/iob.md) a [CALC-IOB-PARAMETRY](../../medicina/iob.md) — IOB v jednotkách U nad sadou dávek a validace parametrů IOB (modul 4, případy 1 a 2).
- [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md) — očekávání Health Connect podle záměru a stáří dat (moduly 5 a 6).
- [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md) — zámek a záloha skóre spánku Oura (modul 8).

Případy bez glykemických hodnot a bez výpočtu (úlohy na pozadí, texty zdroje, chybové odpovědi, nálezy oprávnění, diagnostika, soubory a verze) vlastní CALC vazbu nemají; u každého je důvod uvedený. Odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_b20_8_udalosti_pod_3_2026_10_03.py`

**Zdroj:** `backend/tests/test_b20_8_udalosti_pod_3_2026_10_03.py`

Serverový modul B20.8 (NOC-SKIP-02, 3. 10. 2026) hlídá události pod 3,0 mmol/l v reportu pro lékaře: funkci [`detect_hypo_events_uroven2`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5da2e7c58d17e232), souhrn epizod [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a), noční souhrn [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7) a výstup [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle docstringu se „L2“ v reportu sjednotilo na počet událostí pod 3,0 mmol/l. Řady měření po 5 min skládá [`_rada`](#symbol-90113af172248a2a), pokročilá data reportu [`_adv`](#symbol-e5d2b591de655bbc) a HTML [`_render`](#symbol-31bd0b13f9e38a18). Bez DB; případy jsou synchronní a nemají argumenty. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Glykémie je v mmol/l, délky v minutách. Hodnoty řad jsou syntetické. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `472c9978d`.

### Dohledatelné test cases

<a id="symbol-c6f0d9622a7ffd7d"></a>
#### 1. Modelová řada s 20 min pod 3,0 mmol/l dá jednu událost úrovně 2 s nejnižší hodnotou 2,7 a začátkem 14:20

**ID:** `SYMBOL-c6f0d9622a7ffd7d` · **Funkce:** `67–75` · **Původní název:** `test_udalost_pod_3_0_20_min_2026_10_03`

**Příprava:** [`_rada`](#symbol-90113af172248a2a) od 14:00 pražského času 2. 9. 2026 s modelovou řadou `_MODEL_20_MIN` (ř. 64): 4,6, 4,4, 3,6, 3,3, pak pět hodnot pod 3,0 (2,9, 2,8, 2,7, 2,8, 2,9), 3,4, 4,2 a šestkrát 4,8 mmol/l.

**Požadovaný assert contract:** [`detect_hypo_events_uroven2`](../backend/report-epizody-zotaveni-frekvence.md#symbol-5da2e7c58d17e232) vrátí 1 událost s `nadir` 2,7, `level` 2, `duration_min` aspoň 20 a `start_local` `14:20`. [`detect_hypo_events`](../backend/report-epizody-zotaveni-frekvence.md#symbol-8a277acf2233d23a) vrátí 1 epizodu s `level` 2.

**Meze:** Konec události ani přesnou délku test nekontroluje, jen dolní mez 20 min. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-42f6ec80f4d8de2a"></a>
#### 2. Jedno ani dvě po sobě jdoucí čtení pod 3,0 mmol/l nejsou událost

**ID:** `SYMBOL-42f6ec80f4d8de2a` · **Funkce:** `78–85` · **Původní název:** `test_jedno_cteni_2_9_neni_udalost_2026_10_03`

**Příprava:** Dvě řady od 14:00. V první je v epizodě 3,4–3,8 mmol/l jedno čtení 2,9; ve druhé dvě po sobě jdoucí čtení 2,9 a 2,8 (podle docstringu 10 min).

**Požadovaný assert contract:** U první řady vrátí `detect_hypo_events_uroven2` prázdný seznam a `detect_hypo_events` jednu epizodu s `level` 1. U druhé řady vrátí `detect_hypo_events_uroven2` prázdný seznam.

**Meze:** Úroveň epizody u druhé řady test nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-31250e7bdb03bfc7"></a>
#### 3. Dva úseky pod 3,0 mmol/l v jedné noční epizodě dají dvě události v souhrnu, nočním souhrnu i HTML

**ID:** `SYMBOL-31250e7bdb03bfc7` · **Funkce:** `88–105` · **Původní název:** `test_sjednoceni_l2_dve_udalosti_v_jedne_epizode_2026_10_03`

**Příprava:** Řada od 1:00 pražského času: 4,6, 3,6, čtyřikrát 2,8, pětkrát 3,5, čtyřikrát 2,7, 3,6, 4,4 a šestkrát 4,8 mmol/l. HTML z [`_adv`](#symbol-e5d2b591de655bbc) a [`_render`](#symbol-31bd0b13f9e38a18).

**Požadovaný assert contract:** `detect_hypo_events` vrátí 1 epizodu s `level` 2 a `detect_hypo_events_uroven2` 2 události. [`_calc_night_safety`](../backend/report-jidlo-noc-stacking.md#symbol-137690a1cdc312a7) s oknem `denni_okna.NOC` vrátí `hypo_l2` 2 s předaným seznamem událostí i bez něj. HTML obsahuje `Závažné (L2): <b>2</b>`, `Události pod 3,0 (alespoň 15 min souvisle): 2&#215;` a nezávisle `Noční L2: <b` a `>2</b></p>`.

**Meze:** Poslední aserce hledá dva podřetězce odděleně, ne jako jeden řetězec. Docstring popisuje mezeru mezi úseky jako 20 min na 3,5 mmol/l; délku mezery test nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md), [CALC-REPORT-NIGHT-WINDOW](../../technika/report-jidlo-noc-stacking.md).

<a id="symbol-cc7eb33b7ed62c70"></a>
#### 4. Seznam událostí v HTML má počet 1, sloupec nejnižší hodnoty, začátek 14:20 a nejnižší hodnotu 2,7

**ID:** `SYMBOL-cc7eb33b7ed62c70` · **Funkce:** `108–115` · **Původní název:** `test_seznam_udalosti_v_reportu_2026_10_03`

**Příprava:** Modelová řada jako v případu 1; HTML z [`_adv`](#symbol-e5d2b591de655bbc) a [`_render`](#symbol-31bd0b13f9e38a18).

**Požadovaný assert contract:** HTML obsahuje `Události pod 3,0 (alespoň 15 min souvisle): 1&#215;`, `<th>Nejnižší (mmol/L)</th>`, buňku `<td>14:20</td>` (po nahrazení buňky se stylem `white-space:nowrap` prostou buňkou), buňku `<td style="font-weight:700">2,7</td>` a větu `Počet &#8222;Závažné (L2)&#8220; = počet těchto událostí`.

**Meze:** Délku události ani datum v HTML test nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-4e278f122ff49bb4"></a>
#### 5. Událost s výpadkem dat má nepozorovaný konec a HTML to uvede

**ID:** `SYMBOL-4e278f122ff49bb4` · **Funkce:** `118–125` · **Původní název:** `test_udalost_bez_konce_je_dolni_mez_2026_10_03`

**Příprava:** Řada od 14:00 s hodnotami 4,6, 3,6, 2,8, 2,7, 2,8 a 2,7 mmol/l a další řada od 15:00 se šesti hodnotami 4,8; mezi nimi přes 30 min bez dat.

**Požadovaný assert contract:** `detect_hypo_events_uroven2` vrátí 1 událost s `konec_pozorovan` `False`. HTML obsahuje `min (konec nepozorován)`.

**Meze:** Docstring popisuje délku jako dolní mez; test kontroluje jen konec řetězce, ne číslo délky. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-460ddaf4c628a909"></a>
#### 6. Hypoglykémie pod 3,9 mmol/l bez události pod 3,0 dá v HTML „žádná“ a starý payload bez klíče řádek nevypíše

**ID:** `SYMBOL-460ddaf4c628a909` · **Funkce:** `128–139` · **Původní název:** `test_zadna_udalost_a_stary_payload_2026_10_03`

**Příprava:** Řada od 14:00 s epizodou 3,5–3,8 mmol/l bez hodnoty pod 3,0; pokročilá data z [`_adv`](#symbol-e5d2b591de655bbc).

**Požadovaný assert contract:** `hypo_count` je 1 a `hypo_events_l2` prázdný seznam; HTML obsahuje `Události pod 3,0 (alespoň 15 min souvisle): žádná.` Po odebrání klíče `hypo_events_l2` HTML řetězec `Události pod 3,0` neobsahuje.

**Meze:** Starý payload z cache (podle komentáře) je simulovaný odebráním klíče; cache se neotevírá. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

<a id="symbol-540d9f4476047d17"></a>
#### 7. Anglický report má větu o událostech pod 3.0 a sloupec „Lowest“ bez českých textů

**ID:** `SYMBOL-540d9f4476047d17` · **Funkce:** `142–147` · **Původní název:** `test_anglicky_report_b208_2026_10_03`

**Příprava:** Modelová řada jako v případu 1; [`_render`](#symbol-31bd0b13f9e38a18) s jazykem `en`.

**Požadovaný assert contract:** HTML obsahuje `Events below 3.0 (at least 15 min continuously): 1&#215;` a `Lowest (mmol/L)` a neobsahuje `Události pod 3,0`, `Nejnižší`, `Událost = CGM` ani `těchto událostí`.

**Meze:** Ostatní texty anglického reportu test nekontroluje. Vazba: [CALC-CGM-EPISODES](../../medicina/epizody.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b20-8-udalosti-pod-3-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b20_8_udalosti_pod_3_2026_10_03.py` · **Umístění:** `1–147` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na runbook B18.3 a B20.1 (událost je aspoň 15 min souvisle pod 3,0 mmol/l, konec po aspoň 15 min nad 3,0) a uvádí sjednocení „L2“ na počet událostí pod 3,0 v seznamu, souhrnu a noční kartě; celou definici modul neověřuje, jen vyjmenované aserce. Podle docstringu testy před opravou padaly; je to tvrzení autora testu. Importuje `routers.export_report` jako `er`, `routers.report_html` jako `rh` a `services.denni_okna`. Konstanty `UTC`, `PRAHA` a `_MODEL_20_MIN` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-90113af172248a2a"></a>
#### `_rada`

**ID:** `SYMBOL-90113af172248a2a` · **Umístění:** `27–31` · **Role:** pomocná definice

Vstupy: hodina začátku, seznam hodnot v mmol/l a den v září 2026 (výchozí 2). Vrátí seznam `SimpleNamespace` s `timestamp` v UTC po 5 min od zadané pražské hodiny a s `value`. Docstring: Dexcom po 5 min; zdroj na objektu není. Podle výskytu jména ve zdroji ji používá všech 7 případů modulu.

<a id="symbol-31bd0b13f9e38a18"></a>
#### `_render`

**ID:** `SYMBOL-31bd0b13f9e38a18` · **Umístění:** `34–52` · **Role:** pomocná definice

Vstupy: pokročilá data reportu a jazyk (výchozí `cs`). K datům přidá profil s cíli 3,9 a 10,0 mmol/l a `tir_std_pct` 80,0, sestaví `ReportDataResponse` za 14 dní s pevným souhrnem CGM (TIR 80 %, 4 000 měření, průměr 6,5 mmol/l, aktivní senzor 95 %) a vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) bez snímků. Podle výskytu jména ve zdroji ji používá 5 z 7 případů modulu (č. 3, 4, 5, 6, 7).

<a id="symbol-e5d2b591de655bbc"></a>
#### `_adv`

**ID:** `SYMBOL-e5d2b591de655bbc` · **Umístění:** `55–60` · **Role:** pomocná definice

Vstup: řada měření. Vrátí slovník s `hypo_events` a `hypo_count` z `detect_hypo_events`, `hypo_events_l2` a `hypo_level2` z `detect_hypo_events_uroven2` a `hypo_nocturnal` jako počtem epizod s příznakem `nocturnal`. Podle výskytu jména ve zdroji ji používá 5 z 7 případů modulu (č. 3, 4, 5, 6, 7).

## Modul 2: `test_b27_2_text_nemoci_2026_10_03.py`

**Zdroj:** `backend/tests/test_b27_2_text_nemoci_2026_10_03.py`

Serverový modul B27.2 (M-098, medicínský audit, 3. 10. 2026) hlídá jeden text při možné nemoci bez rady ke změně dávky: funkci [`sestav_text_nemoci`](../backend/ukazatele-mozne-nemoci.md#symbol-b558c5276166b3f7) a text zdroje `backend/services/sick_day_service.py`. Konstanty `ZAKAZANE` (tři zakázané řetězce), `SLUZBA` (cesta ke zdroji služby) a `OCEKAVANY_TEXT_OURA_06` (očekávaný text pro teplotu +0,6 °C, podle komentáře na ř. 18 od U14 / E1 A s vykáním) nemají vlastní identitu. Funkci služby importují případy uvnitř těla. Případy jsou synchronní a nemají argumenty. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Práh ketonů v textu je v mmol/l. Výpočet dávky se nemění.

### Dohledatelné test cases

<a id="symbol-4f51c04ccbc334a6"></a>
#### 1. Stupeň `alert` s teplotou +0,6 °C dá nadpis „Možná nemoc“ a očekávaný text bez zakázaných řetězců

**ID:** `SYMBOL-4f51c04ccbc334a6` · **Funkce:** `26–36` · **Původní název:** `test_text_nemoci_oura_teplota_bez_smeru_davky_2026_10_03`

**Příprava:** `sestav_text_nemoci` se stupněm `alert`, odchylkou teploty 0,6 a nulovým poklesem HRV i růstem tepu.

**Požadovaný assert contract:** Nadpis je `Možná nemoc` a text se rovná konstantě `OCEKAVANY_TEXT_OURA_06`: rada inzulin nevysazovat, protože při nemoci potřeba často roste, měřit častěji glykémii a ketony (hlavně nad 11,1 mmol/l) a postup probrat s lékařem. Text malými písmeny neobsahuje žádný řetězec z `ZAKAZANE`.

**Meze:** Docstring případu uvádí „přesně text z runbooku“. Podle docstringu modulu runbook text tyká, kód ale očekává vykání (komentář ř. 18); platí kód (FIND-D3-1611). Vazba: [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md).

<a id="symbol-572d97b92585e546"></a>
#### 2. Stupně `warning`, `alert` a `urgent` mění jen nadpis a text rady je jeden

**ID:** `SYMBOL-572d97b92585e546` · **Funkce:** `39–53` · **Původní název:** `test_text_nemoci_stupne_meni_jen_nadpis_2026_10_03`

**Příprava:** Volání pro tři stupně se stejnými ukazateli (teplota +0,6 °C, HRV a tep beze změny).

**Požadovaný assert contract:** `warning` má nadpis `Tělo pod zátěží`, `alert` a `urgent` nadpis `Možná nemoc`; množina tří textů má právě jeden prvek.

**Meze:** Obsah textu tu test nekontroluje; to dělá případ 1. Vazba: [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md).

<a id="symbol-718fcfd3cd8a2e64"></a>
#### 3. Při poklesu HRV a růstu klidového tepu text uvede oba ukazatele, práh ketonů 11,1 mmol/l a žádné „dávk“

**ID:** `SYMBOL-718fcfd3cd8a2e64` · **Funkce:** `56–65` · **Původní název:** `test_text_nemoci_ukazatele_hrv_a_tep_2026_10_03`

**Příprava:** Stupeň `alert`, odchylka teploty 0, pokles HRV 0,25 a růst tepu 0,12.

**Požadovaný assert contract:** Text obsahuje `(Oura: HRV −25 %, klidový tep +12 %)` a `11,1 mmol/l` a malými písmeny neobsahuje `dávk`.

**Meze:** Nadpis test nekontroluje. Podřetězec `dávk` hlídá jen tvar s diakritikou. Vazba: [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md).

<a id="symbol-7b80ea9c26367787"></a>
#### 4. Zdroj služby nemoci bez celořádkových komentářů neobsahuje zakázané řetězce

**ID:** `SYMBOL-7b80ea9c26367787` · **Funkce:** `68–77` · **Původní název:** `test_sick_day_service_bez_zakazanych_textu_2026_10_03`

**Příprava:** Text `backend/services/sick_day_service.py` (konstanta `SLUZBA`) bez řádků, které po odstranění úvodních mezer začínají `#`, převedený na malá písmena.

**Požadovaný assert contract:** Žádný řetězec z `ZAKAZANE` (`opatrnější dávk`, `opatrnejsi davk`, `13,9`) ve zbylém textu není.

**Meze:** Docstring případu mluví o celém zdroji včetně komentářů s výjimkou řádků, které zákaz citují jako historii. Kód vynechá všechny celořádkové komentáře a komentáře za kódem ponechá; platí kód (FIND-D3-1610). Služba se nespouští; jde o textovou kontrolu zdroje. Vazba: bez CALC karty (případ kontroluje text zdroje služby, ne ukazatele ani glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b27-2-text-nemoci-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b27_2_text_nemoci_2026_10_03.py` · **Umístění:** `1–77` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring uvádí, že funkce `sestav_text_nemoci` dřív neexistovala a služba obsahovala rady k opatrnějšímu dávkování a k ketonům při CGM nad 13,9 mmol/l; model z runbooku (teplota +0,6 °C) má nově dát jeden text bez směru dávky. Jde o tvrzení autora testu. Na nejvyšší úrovni importuje jen `Path`. Nemá `pytestmark` ani asynchronní případy.

## Modul 3: `test_b4_ulohy_na_pozadi_2026_09_29.py`

**Zdroj:** `backend/tests/test_b4_ulohy_na_pozadi_2026_09_29.py`

Serverový modul B4 (29. 9. 2026, doplněný 31. 10. a 3. 11. 2026) hlídá, aby úloha na pozadí nepřežila svůj test a nedržela transakci se zámkem: [`fire_and_forget`](../backend/zivotni-cyklus.md#symbol-2227847c33a3fd93), [`shutdown_background_tasks`](../backend/zivotni-cyklus.md#symbol-ea7edcab5350a61f) a pracovník K1 [`_recalc_isf`](../backend/invalidace.md#symbol-a2e36c34b1838346). Podle docstringu zamrzlá úloha z jiného testu držela zámek na `user_profiles` a pozdější DDL čekal bez konce; opravu podle docstringu provádí autouse fixture `_ulohy_na_pozadi_nepreziji_test` v `tests/conftest.py`. Případy pracují se skutečnou testovací PostgreSQL (`pg_locks`, `pg_stat_activity`, poradní zámky). Příprava závisí na fixture `db` a `fresh_engine_pool` z `backend/tests/conftest.py`; ten modul patří do souběžné dávky W2-01, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Pořadí případů je záměrné: případ 2 má smysl jen po případu 1 a případ 7 jen po případu 6 (sdílený slovník `_STAV`). Asynchronní případy mají dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 4 ze 4 zmrazených případů i u 3 nových). Soubor se od zmrazeného inventáře rozšířil o pomocnou funkci [`_v_transakci`](#novy-symbol-v-transakci) a případy 5 až 7 s vnořenými funkcemi; jsou popsané jako nové symboly mimo C1. Soubor se od zmrazeného pinu změnil; rozsahy jsou čerstvé z revize `472c9978d`, zmrazené rozsahy jsou uvedené jen jako historie.

### Dohledatelné test cases

<a id="symbol-ebb8cd9b398ab1a0"></a>
#### 1. Úloha na pozadí drží transakci se zámkem na `user_profiles` a test ji schválně nedočká

**ID:** `SYMBOL-ebb8cd9b398ab1a0` · **Funkce:** `73–92` · **Dekorátor:** ř. 72 · **Zmrazený rozsah (historie):** `47–66` · **Původní název:** `test_b4_1_uloha_na_pozadi_drzi_transakci_se_zamkem`

**Příprava:** Fixture `db` a `fresh_engine_pool`. Vnořená [`test_b4_1_uloha_na_pozadi_drzi_transakci_se_zamkem._prepocet_ktery_nedobehne`](#symbol-3f1bb043ec362b4c) běží přes `fire_and_forget` v nové úloze; test čeká nejvýš 10 s, než úloha nastaví událost.

**Požadovaný assert contract:** Počet udělených zámků na `user_profiles` od jiných procesů (dotaz z [`_zamky_user_profiles_sql`](#symbol-dd6e1e36353c29bd)) je aspoň 1. Potom zapíše do `_STAV` příznak `b4_1_probehl`.

**Meze:** Úloha po skončení případu běží dál; její zrušení má podle docstringu zajistit fixture v `conftest.py` a ověřuje ho až případ 2. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="symbol-c6b516f8b6b768c6"></a>
#### 2. Po případu 1 nikdo nedrží zámek na `user_profiles`, DDL s `lock_timeout` 3 s projde a žádné spojení nevisí v transakci

**ID:** `SYMBOL-c6b516f8b6b768c6` · **Funkce:** `96–118` · **Dekorátor:** ř. 95 · **Zmrazený rozsah (historie):** `70–92` · **Původní název:** `test_b4_2_ddl_po_testu_s_ulohou_na_pozadi_neceka`

**Příprava:** Fixture `db`; běží po případu 1 (pořadí v souboru).

**Požadovaný assert contract:** Zámků na `user_profiles` od jiných procesů je 0. Po `SET LOCAL lock_timeout = '3s'` projde přejmenování sloupce `data_source_preferences` tam a zpět. Jiných spojení ve stavu `idle in transaction` v testovací DB je 0 a `_STAV` obsahuje `b4_1_probehl`.

**Meze:** DDL podle komentáře vrátí fixture `db` na konci transakce. Případ dokládá jen stav po případu 1 v témže procesu; bez případu 1 selže poslední aserce. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="symbol-75948492f0323c3f"></a>
#### 3. Pracovník K1 během čekání na obsazený zámek ISF nedrží spojení z poolu ani novou transakci a po uvolnění přepočítá právě jednou

**ID:** `SYMBOL-75948492f0323c3f` · **Funkce:** `128–208` · **Dekorátor:** ř. 121–127 · **Zmrazený rozsah (historie):** `96–151` · **Původní název:** `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni`

**Příprava:** Fixture `db`, `fresh_engine_pool` a `monkeypatch`; parametrizace `krok_s` 0,05 a 0,5 s (dvě instance, druhá s id `pomaly_stroj_2026_11_05`). [`calculate_isf_from_corrections`](../backend/isf.md#symbol-ad00b81f7600ce65) nahrazena vnořenou [`test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._calc`](#symbol-efe2a89e04c1e13b), `ZAMEK_KROK_S` nastaven na `krok_s` a modul `asyncio` v `recalc_invalidation` nahrazen sondou [`test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou`](#symbol-916e7d6ec35ab358). Testovací spojení drží poradní zámek `LOCK_CLASS_ISF_RECALC` pro uživatele 924 401. Cizí spojení `idle in transaction` před startem (přes [`_v_transakci`](#novy-symbol-v-transakci)) si zapamatuje a ohlásí varováním `RuntimeWarning`.

**Požadovaný assert contract:** Do `max(10, 20 × krok_s)` s nastane druhé čekání pracovníka, jinak `AssertionError`. Do té doby se nepočítalo, čekání byla aspoň dvě, při všech měla aplikace půjčeno 0 spojení z poolu a při druhém čekání nepřibylo jiné spojení `idle in transaction`. Po uvolnění zámku úloha do 10 s vrátí `done` a výpočet proběhl jednou pro uživatele 924 401.

**Meze:** Měří se jen pool aplikačního enginu a spojení, která přibyla proti stavu před startem; cizí zbytky jsou jen varování. Provozní dobu blokování z docstringu test neověřuje. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="symbol-bc1b6ec4b04de159"></a>
#### 4. Vypínání úloh na pozadí skončí do 2 s i s úlohou, která zrušení spolkne

**ID:** `SYMBOL-bc1b6ec4b04de159` · **Funkce:** `212–236` · **Dekorátor:** ř. 211 · **Zmrazený rozsah (historie):** `155–179` · **Původní název:** `test_b4_4_shutdown_background_tasks_je_omezeny_i_pri_uklidu`

**Příprava:** Vestavěná fixture `monkeypatch` (v těle se nepoužije). Vnořená [`test_b4_4_shutdown_background_tasks_je_omezeny_i_pri_uklidu._tvrdohlava`](#symbol-5cc02d4642204a7f) běží přes `fire_and_forget`; [`shutdown_background_tasks`](../backend/zivotni-cyklus.md#symbol-ea7edcab5350a61f) s `timeout=0.1` a `cancel_timeout=0.2` a s vnějším limitem 5 s.

**Požadovaný assert contract:** Funkce vrátí 1 (proměnná `zruseno`) a celé volání trvá méně než 2 s. Potom test úlohu uvolní, zruší a čeká na ni nejvýš 1 s.

**Meze:** Zda úloha po vypnutí skutečně skončila, test neměří. Bez DB. Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="novy-symbol-test-b4-5-sonda-vidi-transakci-vzniklou-po-prvnim-cteni-2026-11-03"></a>
#### 5. Sonda vidí transakci, která vznikla po prvním čtení `pg_stat_activity` v téže transakci (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Funkce:** `242–258` · **Dekorátor:** ř. 241 · **Původní název:** `test_b4_5_sonda_vidi_transakci_vzniklou_po_prvnim_cteni_2026_11_03`

**Příprava:** Fixture `db`. První čtení dotazu `_SQL_V_TRANSAKCI` bez zahození snímku; potom nové spojení aplikačního enginu otevře transakci a provede `SELECT 1`.

**Požadovaný assert contract:** [`_v_transakci`](#novy-symbol-v-transakci) vrátí právě jedno spojení, které v prvním čtení nebylo. Transakce se pak vrátí zpět a engine se uvolní (`dispose`).

**Meze:** Podle docstringu sonda dřív kvůli snímku novou transakci neviděla; neověřuje se. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03"></a>
#### 6. Úloha založená při zrušení jiné úlohy drží transakci (příprava pro případ 7) (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Funkce:** `262–292` · **Dekorátor:** ř. 261 · **Původní název:** `test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03`

**Příprava:** Fixture `db` a `fresh_engine_pool`. Vnořené [`test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03._prvni_vlna`](#novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03-prvni-vlna) a [`test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03._druha_vlna`](#novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03-druha-vlna); první vlna běží přes `fire_and_forget`.

**Požadovaný assert contract:** Kromě časových limitů nemá aserci: počká nejvýš 10 s na rozjetí první vlny a zapíše do `_STAV` příznak `b4_6_probehl`.

**Meze:** Zrušení úloh po skončení případu má podle docstringu zajistit `conftest.py`; ověřuje to případ 7. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

<a id="novy-symbol-test-b4-7-po-b4-6-nezustala-transakce-2026-11-03"></a>
#### 7. Po případu 6 nezůstala transakce ani zámek na `user_profiles` (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Funkce:** `296–303` · **Dekorátor:** ř. 295 · **Původní název:** `test_b4_7_po_b4_6_nezustala_transakce_2026_11_03`

**Příprava:** Fixture `db`; běží po případu 6 (pořadí v souboru).

**Požadovaný assert contract:** `_STAV` obsahuje `b4_6_probehl`; zámků na `user_profiles` od jiných procesů ([`_zamky_user_profiles_sql`](#symbol-dd6e1e36353c29bd)) je 0 a [`_v_transakci`](#novy-symbol-v-transakci) vrátí prázdný seznam.

**Meze:** Dokládá stav po případu 6 v témže procesu. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje úlohy na pozadí, zámky a transakce PostgreSQL, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b4-ulohy-na-pozadi-2026-09-29"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b4_ulohy_na_pozadi_2026_09_29.py` · **Umístění:** `1–303` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje zamrznutí brány G5 (záznam `B4-BRANA-VISENI.md`, neotevřen) a hlídky B4-1 až B4-4; hlídky K-R5B-1 z 3. 11. 2026 (případy 5 až 7) docstring modulu nepopisuje. Importuje `asyncio`, `warnings`, `text` ze SQLAlchemy, `isf_service` a `recalc_invalidation` jako `ri`. Konstanty `_SQL_V_TRANSAKCI` a `_STAV` nemají vlastní identitu. Nemá `pytestmark`; asynchronní případy mají `@pytest.mark.asyncio` a jeden případ má parametrizaci (2 instance).

<a id="novy-symbol-v-transakci"></a>
#### `_v_transakci` (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Umístění:** `51–61` · **Role:** pomocná definice

Nová pomocná korutina (K-R5B-1, 3. 11. 2026). Vstup: `db`. Zahodí snímek statistik (`pg_stat_clear_snapshot()`) a vrátí řádky dotazu `_SQL_V_TRANSAKCI`: id procesu, jméno aplikace, sekundy od změny stavu a zkrácený dotaz jiných spojení v testovací DB ve stavu `idle in transaction`. Podle docstringu PostgreSQL drží obsah `pg_stat_activity` po prvním čtení v transakci až do jejího konce. Podle výskytu jména ve zdroji ji používá 3 z 7 případů modulu (č. 3, 5, 7).

<a id="symbol-dd6e1e36353c29bd"></a>
#### `_zamky_user_profiles_sql`

**ID:** `SYMBOL-dd6e1e36353c29bd` · **Umístění:** `64–69` · **Zmrazený rozsah (historie):** `38–43` · **Role:** pomocná definice

Bez vstupu. Vrátí text SQL, který spočítá udělené zámky na tabulce `user_profiles` držené jinými procesy než aktuálním (`pg_locks`). Podle výskytu jména ve zdroji ji používá 3 z 7 případů modulu (č. 1, 2, 7).

<a id="symbol-3f1bb043ec362b4c"></a>
#### `test_b4_1_uloha_na_pozadi_drzi_transakci_se_zamkem._prepocet_ktery_nedobehne`

**ID:** `SYMBOL-3f1bb043ec362b4c` · **Umístění:** `82–86` · **Zmrazený rozsah (historie):** `56–60` · **Role:** pomocná definice · **Vlastník:** [případ 1 `test_b4_1_uloha_na_pozadi_drzi_transakci_se_zamkem`](#symbol-ebb8cd9b398ab1a0)

Vnořená korutina případu 1, bez vstupu a výstupu. V nové session `database.AsyncSessionLocal` přečte počet řádků `user_profiles`, nastaví událost `drzi` a čeká bez konce (podle komentáře „dlouhý přepočet“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 88.

<a id="symbol-efe2a89e04c1e13b"></a>
#### `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._calc`

**ID:** `SYMBOL-efe2a89e04c1e13b` · **Umístění:** `149–151` · **Zmrazený rozsah (historie):** `110–112` · **Role:** pomocná definice · **Vlastník:** [případ 3 `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni`](#symbol-75948492f0323c3f)

Vnořená náhrada `calculate_isf_from_corrections` v případu 3. Vstupy `db`, `user_id`, `from_time` a `to_time` (volitelné); zapíše `user_id` do seznamu `volano` a vrátí 0. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 170.

<a id="symbol-916e7d6ec35ab358"></a>
#### `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou`

**ID:** `SYMBOL-916e7d6ec35ab358` · **Umístění:** `153–168` · **Zmrazený rozsah (historie):** `114–123` · **Role:** pomocná definice · **Vlastník:** [případ 3 `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni`](#symbol-75948492f0323c3f)

Vnořená třída případu 3, náhrada modulu `asyncio` v `recalc_invalidation`. Docstring: `sleep` si zapíše, kolik spojení aplikačního enginu je právě půjčených. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 172.

<a id="symbol-8f5abace2c306a45"></a>
#### `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou.__getattr__`

**ID:** `SYMBOL-8f5abace2c306a45` · **Umístění:** `157–158` · **Zmrazený rozsah (historie):** `118–119` · **Role:** pomocná definice · **Vlastník:** [`test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou`](#symbol-916e7d6ec35ab358)

Vstup: jméno atributu. Vrátí stejnojmenný atribut skutečného modulu `asyncio`; kromě `sleep` se sonda chová jako `asyncio`. Volá ji Python při přístupu k chybějícímu atributu.

<a id="symbol-fb092aa3d794bb16"></a>
#### `test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou.sleep`

**ID:** `SYMBOL-fb092aa3d794bb16` · **Umístění:** `160–168` · **Zmrazený rozsah (historie):** `121–123` · **Role:** pomocná definice · **Vlastník:** [`test_b4_3_k1_pracovnik_pri_cekani_na_zamek_nedrzi_spojeni._AsyncioSeSondou`](#symbol-916e7d6ec35ab358)

Vstup: délka čekání v sekundách. Zapíše počet půjčených spojení poolu aplikačního enginu do `pujcenych_pri_cekani`. Při druhém zápisu přidá do `transakce_pri_cekani` řádky z [`_v_transakci`](#novy-symbol-v-transakci), jejichž proces nebyl ve stavu před startem, a nastaví událost `druhe_cekani`. Pak čeká přes skutečné `asyncio.sleep`.

<a id="symbol-5cc02d4642204a7f"></a>
#### `test_b4_4_shutdown_background_tasks_je_omezeny_i_pri_uklidu._tvrdohlava`

**ID:** `SYMBOL-5cc02d4642204a7f` · **Umístění:** `219–224` · **Zmrazený rozsah (historie):** `162–167` · **Role:** pomocná definice · **Vlastník:** [případ 4 `test_b4_4_shutdown_background_tasks_je_omezeny_i_pri_uklidu`](#symbol-bc1b6ec4b04de159)

Vnořená korutina případu 4, bez vstupu a výstupu: dokud není nastavena událost `pust`, čeká po 10 s a `CancelledError` spolkne a pokračuje. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 226.

<a id="novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03-druha-vlna"></a>
#### `test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03._druha_vlna` (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Umístění:** `274–278` · **Role:** pomocná definice · **Vlastník:** [případ 6 `test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03`](#novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03)

Vnořená korutina případu 6, bez vstupu a výstupu: v nové session `database.AsyncSessionLocal` přečte počet řádků `user_profiles`, nastaví událost `drzi` a čeká bez konce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 285 (uvnitř `_prvni_vlna`).

<a id="novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03-prvni-vlna"></a>
#### `test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03._prvni_vlna` (nový symbol)

**ID:** žádné (nový symbol mimo zmrazený inventář, není klíčem C1) · **Umístění:** `280–288` · **Role:** pomocná definice · **Vlastník:** [případ 6 `test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03`](#novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03)

Vnořená korutina případu 6, bez vstupu a výstupu: nastaví událost `rozjeto` a čeká. Při `CancelledError` založí přes `fire_and_forget` úlohu s [`test_b4_6_uloha_zalozena_pri_zruseni_drzi_transakci_2026_11_03._druha_vlna`](#novy-symbol-test-b4-6-uloha-zalozena-pri-zruseni-drzi-transakci-2026-11-03-druha-vlna), počká nejvýš 10 s na událost `drzi` a zrušení znovu vyvolá. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 6) na ř. 290.

## Modul 4: `test_b7_dodelavka_2026_10_03.py`

**Zdroj:** `backend/tests/test_b7_dodelavka_2026_10_03.py`

Serverový modul B7 dodělávka (noc 3. 10. 2026) hlídá nálezy NOC-B7-01, 05, 07 a 08 kolem parametrů IOB: výpočet [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) proti pevným hodnotám, odmítnutí duplicitního subtypu v [`uloz_nastaveni`](../backend/iob-parametry.md#symbol-3b8afeafdb7a6391), odpověď 503 z [`_iob_parametry_uzivatele`](../backend/bolus-router.md#symbol-7ab3f1e60f2effeb) při selhání [`efektivni_iob_parametry`](../backend/iob-parametry.md#symbol-28dd69ba15056bba) a textovou stráž předávání parametrů v routeru a varování v [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8). Docstring uvádí, že výpočet IOB se nemění; stránka ho nehodnotí. Z testového modulu `test_iob_parametry_2026_10_02.py` importuje `NOW`, `_SADA_DAVEK` a [`_migrovany`](iob-parametry-prepocet-atribuce.md#symbol-0a1de93822edb1f4) (přijatá reference [modulu `test_iob_parametry_2026_10_02.py`](iob-parametry-prepocet-atribuce.md#pymodule-backend-tests-test-iob-parametry-2026-10-02)). Očekávané hodnoty čte z JSON `fixtures/iob_main_pred_b7_2026_10_03.json` (konstanta `_FIX`), který se v tomto balíku nečetl. Případy jsou synchronní, asynchronní funkce spouštějí přes `asyncio.run` a jménem žádají jen vestavěnou fixture `monkeypatch`. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Bez DB.

### Dohledatelné test cases

<a id="symbol-73e4f8b36cb1772b"></a>
#### 1. IOB v 97 časech nad sadou dávek se rovná pevným hodnotám z JSON fixture

**ID:** `SYMBOL-73e4f8b36cb1772b` · **Funkce:** `38–44` · **Původní název:** `test_b7_07_migrace_rovna_hodnotam_z_main_2026_10_03`

**Příprava:** Očekávané hodnoty `hodnoty` z JSON `_FIX`; parametry z `_migrovany()`; časy od `NOW` minus 2 h po 5 min, k = 0 až 96.

**Požadovaný assert contract:** Pro každé k se dvojice `[iob, aktivnich]` z [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f) nad `_SADA_DAVEK` s `iob_params` rovná `ocekavane[k]` (přesná rovnost).

**Meze:** Obsah fixture se nečetl; podle docstringu modulu ho vygeneroval důkazní skript auditora z `main` před B7. Sadu dávek a parametry popisuje přijatá reference zdrojového testového modulu. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-be15ba04e50a5add"></a>
#### 2. Dvakrát uvedený subtyp `fiasp` v uložení parametrů vyvolá `NeplatneParametry` s kódem `duplicitni_subtyp`

**ID:** `SYMBOL-be15ba04e50a5add` · **Funkce:** `47–54` · **Původní název:** `test_b7_05_duplicitni_subtyp_odmitnut_2026_10_03`

**Příprava:** [`uloz_nastaveni`](../backend/iob-parametry.md#symbol-3b8afeafdb7a6391) přes `asyncio.run` bez DB (`db` je `None`) pro uživatele 1 se dvěma řádky subtypu `fiasp` (360 a 55, 300 a 55), předvolbou `vlastni` a autorem změny 1.

**Požadovaný assert contract:** Vyhodí [`NeplatneParametry`](../backend/iob-parametry.md#symbol-c5a762182e5d5fbb) a mezi `chyby` je dvojice (`duplicitni_subtyp`, `fiasp`). [`text_kodu`](../backend/iob-parametry.md#symbol-d683bfad9c7d2ae0) pro tento kód, subtyp `fiasp` a jazyk `cs` obsahuje `dvakrát`.

**Meze:** Že se nic nezapíše (docstring), test dokládá jen tím, že volání bez DB skončí výjimkou. Význam čísel v řádcích se zde nehodnotí. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-ef6015b9a872d1fb"></a>
#### 3. Selhání načtení parametrů IOB vrátí v routeru 503 s kódem `iob_parametry_nedostupne`

**ID:** `SYMBOL-ef6015b9a872d1fb` · **Funkce:** `57–66` · **Původní název:** `test_b7_08_selhani_parametru_je_503_s_duvodem_2026_10_03`

**Příprava:** `monkeypatch` nahradí `efektivni_iob_parametry` v routeru vnořenou [`test_b7_08_selhani_parametru_je_503_s_duvodem_2026_10_03._boom`](#symbol-bdac4165f21858b4). [`_iob_parametry_uzivatele`](../backend/bolus-router.md#symbol-7ab3f1e60f2effeb) přes `asyncio.run` s `db=None` a uživatelem s `id` 1.

**Požadovaný assert contract:** Vyhodí `HTTPException` se `status_code` 503 a `detail` s klíčem `kod` rovným `iob_parametry_nedostupne`.

**Meze:** Text chyby ani logování test nekontroluje. Vazba: bez CALC karty (případ kontroluje chybovou odpověď nebo text zdroje routeru a služby, ne výpočet IOB).

<a id="symbol-3f49263e652984b3"></a>
#### 4. Zdroj routeru obsahuje tři volání výpočtu dávky, každé právě jednou, a třikrát předání parametrů uživatele

**ID:** `SYMBOL-3f49263e652984b3` · **Funkce:** `69–74` · **Původní název:** `test_b7_01_router_predava_parametry_vsude_2026_10_03`

**Příprava:** `inspect.getsource` modulu `routers.bolus_calculator`.

**Požadovaný assert contract:** Řetězce `bolus_calculator_service.suggest_dose(`, `bolus_calculator_service.korekce_dose(` a `bolus_calculator_service.confirm_suggestion(` jsou ve zdroji každý právě jednou a `iob_parametry=_jen_parametry(iob_parametry)` přesně třikrát ([`_jen_parametry`](../backend/bolus-router.md#symbol-83be5f1ca5d34859)).

**Meze:** Textová kontrola zdroje. Komentář na ř. 73 popisuje záměr, že parametry dostane každý vstup výpočtu; ověřený je jen počet řetězců, ne běh. Vazba: bez CALC karty (případ kontroluje chybovou odpověď nebo text zdroje routeru a služby, ne výpočet IOB).

<a id="symbol-c5e3bb8cff69dfc4"></a>
#### 5. Zdroj `_compute_server_iob` obsahuje varování `iob.parametry.nepredane_server_iob`

**ID:** `SYMBOL-c5e3bb8cff69dfc4` · **Funkce:** `77–79` · **Původní název:** `test_b7_01_chybejici_parametry_hlasi_warning_2026_10_03`

**Příprava:** `inspect.getsource` funkce [`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8).

**Požadovaný assert contract:** Zdroj obsahuje `logger.warning("iob.parametry.nepredane_server_iob"`.

**Meze:** Textová kontrola; kdy se varování zapíše, test nespouští. Vazba: bez CALC karty (případ kontroluje chybovou odpověď nebo text zdroje routeru a služby, ne výpočet IOB).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b7-dodelavka-2026-10-03"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b7_dodelavka_2026_10_03.py` · **Umístění:** `1–79` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring jmenuje čtyři nálezy a jejich dřívější chování (test porovnával nový kód sám se sebou, dva aktivní řádky, odpověď 500 bez důvodu, jen `logger.debug`); jde o tvrzení autora testu. Importuje router `bolus_calculator` jako `router_bc`, `bolus_calculator_service` jako `bcs`, `iob_parametry` jako `ip`, `calculate_iob_at_time` a z testového modulu `NOW`, `_SADA_DAVEK` a `_migrovany`. Konstanta `_FIX` (cesta k JSON fixture) nemá vlastní identitu. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-bdac4165f21858b4"></a>
#### `test_b7_08_selhani_parametru_je_503_s_duvodem_2026_10_03._boom`

**ID:** `SYMBOL-bdac4165f21858b4` · **Umístění:** `58–59` · **Role:** pomocná definice · **Vlastník:** [případ 3 `test_b7_08_selhani_parametru_je_503_s_duvodem_2026_10_03`](#symbol-ef6015b9a872d1fb)

Vnořená náhrada `efektivni_iob_parametry` v případu 3. Vstupy `db` a `uid`; vždy vyhodí `RuntimeError` s textem o chybějící tabulce. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 3) na ř. 61.

## Modul 5: `test_b7_hc_volitelny_2026_09_30.py`

**Zdroj:** `backend/tests/test_b7_hc_volitelny_2026_09_30.py`

Serverový modul B7 (30. 9. 2026) hlídá, že Health Connect je volitelný: nález oprávnění (`hc_permissions_missing` dá `degraded`, `hc_permissions_unknown` dá `unknown`) vzniká v [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) jen tam, kde se Health Connect očekává. Jednu definici očekávání hlídá v [`health_connect_expected`](../backend/pacientske-zdroje.md#symbol-13f68127df1c41f7), [`health_connect_expected_from_sources`](../backend/pacientske-zdroje.md#symbol-d266a23ec194686d), [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) a [`data_within_expected_window`](../backend/pacientske-zdroje.md#symbol-4ef955f71b2b9308); zapojení do [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) kontroluje textem zdroje. Při importu nastaví přes `os.environ.setdefault` testovací `DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_EMAIL`, `ADMIN_PASSWORD` a `ENVIRONMENT` (jen pokud v prostředí chybí); hodnoty se neopisují. Podle docstringu jde o statické testy spustitelné s `--noconftest`. Případy jsou synchronní a jejich argumenty jsou jen parametry parametrizace. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Konstanty `NOW` (30. 9. 2026 10:00 UTC), `TH` (výchozí [`Thresholds`](../backend/dohled-pacientu.md#symbol-136af499dd447ac6)) a `HC_REASONS` nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-5ba3b269f584674a"></a>
#### 1. Tester bez oprávnění Health Connect, u něhož se HC neočekává nebo to není známo, nemá nález HC a je `ok`

**ID:** `SYMBOL-5ba3b269f584674a` · **Funkce:** `100–109` · **Dekorátor:** ř. 99 · **Původní název:** `test_tester_bez_health_connectu_nesviti`

**Příprava:** Parametrizace `hc_expected` `False` a `None` (dvě instance); [`_eval`](#symbol-427a7dd879d670c3) s oprávněním `False`.

**Požadovaný assert contract:** `reasons` neobsahuje `hc_permissions_missing` ani `hc_permissions_unknown`, `state` je `ok` a `permissions` má `hc_permissions_granted` `False`.

**Meze:** Podle docstringu případ na kódu před B7 padal; neověřuje se. Zobrazení v kartě (šedě, podle komentáře) test nekontroluje. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-4949650d43f301fb"></a>
#### 2. Volání `evaluate_patient` bez `hc_expected` při chybějícím oprávnění nemá nález `hc_permissions_missing` a je `ok`

**ID:** `SYMBOL-4949650d43f301fb` · **Funkce:** `112–120` · **Původní název:** `test_bez_parametru_je_to_nevime_a_nesviti`

**Příprava:** Přímé volání [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) bez `hc_expected` se vstupy jako v [`_eval`](#symbol-427a7dd879d670c3): tep z [`_hb`](#symbol-61bd6350e43282b1) s oprávněním `False` a noční časy z [`_series`](#symbol-a5e91dd8b5c9eab5) za 12 h.

**Požadovaný assert contract:** `hc_permissions_missing` není v `reasons` a `state` je `ok`.

**Meze:** Nález `hc_permissions_unknown` tento případ nekontroluje. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-f502edcc9f0ec343"></a>
#### 3. Očekávaný Health Connect bez oprávnění dá nález `hc_permissions_missing` a stav `degraded`

**ID:** `SYMBOL-f502edcc9f0ec343` · **Funkce:** `123–127` · **Původní název:** `test_ocekavany_hc_bez_opravneni_je_degraded`

**Příprava:** [`_eval`](#symbol-427a7dd879d670c3) s oprávněním `False` a `hc_expected=True`.

**Požadovaný assert contract:** `hc_permissions_missing` je v `reasons` a `state` je `degraded`.

**Meze:** Docstring „vidět, budit ne“ tento případ dokládá jen stavem `degraded`. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-b56376f6944ecab3"></a>
#### 4. Neznámé oprávnění dá u očekávaného HC nález `hc_permissions_unknown` a stav `unknown`, u neočekávaného nic

**ID:** `SYMBOL-b56376f6944ecab3` · **Funkce:** `130–135` · **Původní název:** `test_ocekavany_hc_nevime_je_unknown_neocekavany_mlci`

**Příprava:** [`_eval`](#symbol-427a7dd879d670c3) s oprávněním `None`; `hc_expected` nejprve `True`, potom `False` a `None`.

**Požadovaný assert contract:** Při `True` obsahuje `reasons` `hc_permissions_unknown` a `state` je `unknown`. Při `False` i `None` nemá `reasons` žádný prvek `HC_REASONS` a `state` je `ok`.

**Meze:** Jen tyto tři hodnoty `hc_expected`. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-d0613a4bb14e0eca"></a>
#### 5. S udělenými oprávněními není nález HC a stav je `ok` pro tři hodnoty `hc_expected`

**ID:** `SYMBOL-d0613a4bb14e0eca` · **Funkce:** `138–141` · **Původní název:** `test_opravneni_ma_nikdy_nic`

**Příprava:** [`_eval`](#symbol-427a7dd879d670c3) s oprávněním `True` pro `hc_expected` `True`, `False` a `None`.

**Požadovaný assert contract:** `reasons` nemá žádný prvek `HC_REASONS` a `state` je `ok`.

**Meze:** Ostatní pole tepu jsou ve všech voláních zdravá. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-0d7c54e903e0f031"></a>
#### 6. Zakázané notifikace dál dají stav `critical` a očekávaný HC bez oprávnění `critical` nedá

**ID:** `SYMBOL-0d7c54e903e0f031` · **Funkce:** `144–153` · **Původní název:** `test_alarmova_cesta_beze_zmeny`

**Příprava:** Přímé volání [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s tepem bez oprávnění HC i bez oprávnění k notifikacím a `hc_expected=False`; druhé volání [`_eval`](#symbol-427a7dd879d670c3) s oprávněním `False` a `hc_expected=True`.

**Požadovaný assert contract:** V prvním volání je `notifications_denied` v `reasons` a `state` je `critical`; ve druhém `state` není `critical`.

**Meze:** Docstring tvrdí, že HC nikdy nezvedne `critical` ani nesmaže alarmové nálezy; test to dokládá jen na těchto dvou vstupech. Vazba: bez CALC karty (případ kontroluje nálezy oprávnění Health Connect a stav dohledu; čas posledního CGM je jen čerstvé pozadí a glykemické hodnoty se nevyhodnocují).

<a id="symbol-5884b51913defebd"></a>
#### 7. Očekávání Health Connect podle záměru a stáří dat s hranicí 30 dní včetně

**ID:** `SYMBOL-5884b51913defebd` · **Funkce:** `173–174` · **Dekorátor:** ř. 161–172 · **Původní název:** `test_health_connect_expected`

**Příprava:** Parametrizace `intent, last, expected` (sedm instancí): záměr `True` bez dat; záměr `False` s daty před 1 dnem; bez záměru s daty před 10 dny, 30 dny, 30 dny a 1 s a 40 dny; bez záměru a bez dat.

**Požadovaný assert contract:** [`health_connect_expected`](../backend/pacientske-zdroje.md#symbol-13f68127df1c41f7) s `now=NOW` vrátí (identitou `is`) `True` pro 1., 3. a 4. instanci a `False` pro ostatní.

**Meze:** Komentáře u parametrů popisují záměr; ověřené jsou jen těchto sedm bodů. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-5e4cf0f9b93628d0"></a>
#### 8. Hranice nedávných dat v inventáři zdrojů a v očekávání HC je stejná pro sedm stáří dat

**ID:** `SYMBOL-5e4cf0f9b93628d0` · **Funkce:** `177–186` · **Původní název:** `test_hranice_je_stejna_jako_v_inventari_zdroju`

**Příprava:** Stáří dat 0, 1, 29, 30, 31, 45 a 365 dní; [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) pro `health_connect` s `expected=None`, kotvou `data` a detekcí `none`.

**Požadovaný assert contract:** Pro všech sedm stáří platí: stav položky je jiný než `STATE_NOT_EXPECTED` právě tehdy, když [`data_within_expected_window`](../backend/pacientske-zdroje.md#symbol-4ef955f71b2b9308) vrátí pravdu, a `health_connect_expected` bez záměru vrátí tutéž hodnotu.

**Meze:** Jen tyto body; hodnotu hranice samu test nečte. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-b8e9a9dfd4b1a372"></a>
#### 9. `health_connect_expected_from_sources` určí očekávání z hotového bloku `sources` ve čtyřech situacích

**ID:** `SYMBOL-b8e9a9dfd4b1a372` · **Funkce:** `201–215` · **Původní název:** `test_z_bloku_sources_bez_dotazu_do_db`

**Příprava:** Bloky z [`_blok`](#symbol-ae2fc88d7969f541) s položkou z [`_hc_item`](#symbol-c093ad5ab7e3d792).

**Požadovaný assert contract:** [`health_connect_expected_from_sources`](../backend/pacientske-zdroje.md#symbol-d266a23ec194686d) vrátí `False` pro detekci `heartbeat` bez dat, `True` pro detekci `heartbeat` s `expected=False` a daty před 3 dny, `True` pro detekci `intent` s `expected=True` bez dat a `False` pro detekci `intent` s `expected=False` a daty před 2 h.

**Meze:** Že funkce nedělá dotaz do DB (název), test dokládá jen tím, že jí žádnou DB nepředá. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-3211b9acfeec0218"></a>
#### 10. Chybějící blok, blok bez souhlasu, prázdné položky nebo selhaná sonda dají `None`

**ID:** `SYMBOL-3211b9acfeec0218` · **Funkce:** `227–229` · **Dekorátor:** ř. 218–226 · **Původní název:** `test_z_bloku_nevime_je_none`

**Příprava:** Parametrizace `block` (šest instancí): `None`, prázdný slovník, [`block_without_consent`](../backend/pacientske-zdroje.md#symbol-33960d4c69bfb841) se stavem `missing` a `unknown`, blok se souhlasem bez položek a blok s položkou `health_connect` s detekcí `probe_failed` a stavem `unknown`.

**Požadovaný assert contract:** `health_connect_expected_from_sources(block, now=NOW)` je `None`.

**Meze:** Jen těchto šest tvarů bloku. Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

<a id="symbol-8a83dde3881cddb0"></a>
#### 11. Zdroj `collect_patient_ops` předává `hc_expected` z bloku `sources` a služba nemá druhou definici

**ID:** `SYMBOL-8a83dde3881cddb0` · **Funkce:** `237–244` · **Původní název:** `test_collect_predava_hc_expected_ze_sources`

**Příprava:** `inspect.getsource` funkce [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) a celého modulu `patient_ops_service`.

**Požadovaný assert contract:** Zdroj funkce obsahuje `hc_expected=_pss.health_connect_expected_from_sources(sources`, výskyt `collect_for_user(` je dřív než `evaluate_patient(` a zdroj modulu neobsahuje `EXPECTED_WITHIN` ani `user_source_intents`.

**Meze:** Textová kontrola; dotazy do DB ani běh test neověřuje. Vazba: bez CALC karty (případ kontroluje text zdroje služby dohledu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b7-hc-volitelny-2026-09-30"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b7_hc_volitelny_2026_09_30.py` · **Umístění:** `1–249` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje, že dohled dával testerovi stav „Vidět, neřešit hned“ jen kvůli chybějícímu oprávnění k Health Connect, který tester nepoužíval, a popisuje nové pravidlo: nález jen při záměru „používat“ nebo při datech z HC za posledních 30 dní; očekávání má jednu definici. Testovací proměnné prostředí nastavuje na ř. 35–41 před importem služeb. Importuje `patient_ops_service` jako `ops`, `patient_sources_service` jako `pss`, `Thresholds` a `evaluate_patient`. Nemá `pytestmark` ani asynchronní případy; tři případy mají parametrizaci (2, 7 a 6 instancí). Konec souboru tvoří komentáře „EOF buffer“.

<a id="symbol-61bd6350e43282b1"></a>
#### `_hb`

**ID:** `SYMBOL-61bd6350e43282b1` · **Umístění:** `54–75` · **Role:** pomocná definice

Vstup: přepisy polí. Vrátí slovník zdravého tepu monitoringu (docstring: APK od 1.12.0): přijat 5 min před `NOW`, monitoring a služba v popředí běží, zdroj `dexcom_share` připojený, oprávnění k notifikacím, baterii, přesným alarmům a DND udělená, alarm nízké glykémie zapnutý, `hc_permissions_granted` pravda a verze `1.20.0+28`; přepisy se použijí nakonec. Podle výskytu jména ve zdroji ji používá 2 z 11 případů modulu (č. 2, 6); dále helper [`_eval`](#symbol-427a7dd879d670c3).

<a id="symbol-a5e91dd8b5c9eab5"></a>
#### `_series`

**ID:** `SYMBOL-a5e91dd8b5c9eab5` · **Umístění:** `78–79` · **Role:** pomocná definice

Vstupy: konec, počet minut zpět a krok (výchozí 5 min). Vrátí časy od konce zpět po kroku, včetně konce i nejstaršího času. Podle výskytu jména ve zdroji ji používá 2 z 11 případů modulu (č. 2, 6); dále helper [`_eval`](#symbol-427a7dd879d670c3).

<a id="symbol-427a7dd879d670c3"></a>
#### `_eval`

**ID:** `SYMBOL-427a7dd879d670c3` · **Umístění:** `82–91` · **Role:** pomocná definice

Vstupy: hodnota `hc_permissions_granted` a další pojmenované argumenty. Zavolá [`evaluate_patient`](../backend/dohled-pacientu.md#symbol-d8a20ed5bf6e7099) s `NOW`, štítkem `P-b7`, posledním CGM 4 min před `NOW`, nočními časy z [`_series`](#symbol-a5e91dd8b5c9eab5) za 12 h, tepem z [`_hb`](#symbol-61bd6350e43282b1) s danou hodnotou oprávnění a prahy `TH` a vrátí výsledek. Podle výskytu jména ve zdroji ji používá 5 z 11 případů modulu (č. 1, 3, 4, 5, 6).

<a id="symbol-ae2fc88d7969f541"></a>
#### `_blok`

**ID:** `SYMBOL-ae2fc88d7969f541` · **Umístění:** `189–192` · **Role:** pomocná definice

Vstupy: položka nebo `None` a souhlas (výchozí `granted`). Při jiném souhlasu vrátí [`block_without_consent`](../backend/pacientske-zdroje.md#symbol-33960d4c69bfb841); jinak blok se souhlasem, seznamem s položkou (nebo prázdným) a prázdným `not_expected`. Podle výskytu jména ve zdroji ji používá 1 z 11 případů modulu (č. 9).

<a id="symbol-c093ad5ab7e3d792"></a>
#### `_hc_item`

**ID:** `SYMBOL-c093ad5ab7e3d792` · **Umístění:** `195–198` · **Role:** pomocná definice

Vstupy: `expected`, detekce a čas posledních dat. Vrátí [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) pro klíč `health_connect` k `NOW`; kotva je `data`, pokud jsou data, jinak `None`. Podle výskytu jména ve zdroji ji používá 1 z 11 případů modulu (č. 9).

## Modul 6: `test_b7_hc_volitelny_db_2026_09_30.py`

**Zdroj:** `backend/tests/test_b7_hc_volitelny_db_2026_09_30.py`

Serverový modul B7 (30. 9. 2026) měří nad DB, že [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) předá do vyhodnocení rozhodnutí z bloku `sources`: dva uživatelé s tepem bez oprávnění Health Connect, tester bez HC a uživatel s daty z HC. Funkci [`collect_for_user`](../backend/pacientske-zdroje.md#symbol-c2a6d553d773893c) nahrazuje vnořená [`test_collect_hc_nalez_jen_u_pacienta_ktery_hc_pouziva._podstrceny_blok`](#symbol-76bb543570f2d3fe); souhlas, záměr a kotvu HC podle docstringu hlídá jiný testový modul (`test_ocekavane_zdroje_pacienta_2026_09_23.py`, nečten). Čisté pravidlo bez DB popisuje [modul 5](#pymodule-backend-tests-test-b7-hc-volitelny-2026-09-30). Příprava závisí na fixture `db` z `backend/tests/conftest.py`; ten modul patří do souběžné dávky W2-01, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případ má dekorátor `@pytest.mark.asyncio` (strojově ověřeno u 1 z 1). Testovací uživatelé mají syntetické e-maily a zástupnou hodnotu hesla; hodnoty se neopisují.

### Dohledatelné test cases

<a id="symbol-817a5ea5ce4bc7e6"></a>
#### 1. Nález `hc_permissions_missing` a stav `degraded` dostane jen uživatel, u něhož blok `sources` ukazuje data z HC

**ID:** `SYMBOL-817a5ea5ce4bc7e6` · **Funkce:** `44–91` · **Dekorátor:** ř. 43 · **Původní název:** `test_collect_hc_nalez_jen_u_pacienta_ktery_hc_pouziva`

**Příprava:** Fixture `db` a `monkeypatch`. Dva noví uživatelé; každému měření z [`_cteni`](#symbol-da19a86e5e89557e) po 5 min od 14 h do 3 min před `NOW` a tep z [`_tep`](#symbol-57adff83a7b457d7). [`collect_for_user`](../backend/pacientske-zdroje.md#symbol-c2a6d553d773893c) nahrazena vnořenou [`test_collect_hc_nalez_jen_u_pacienta_ktery_hc_pouziva._podstrceny_blok`](#symbol-76bb543570f2d3fe). Volá [`collect_patient_ops`](../backend/dohled-pacientu.md#symbol-4c57d709905c89d1) s `now=NOW` a pacienty hledá podle [`pseudonym`](../backend/dohled-pacientu.md#symbol-1096197f59a7090b) se solí `patient_ops_pseudonym_salt` z nastavení, nebo prázdnou.

**Požadovaný assert contract:** Tester: `hc_permissions_missing` není v `reasons`, `state` je `ok`, `permissions` má `hc_permissions_granted` `False` a první položka bloku `sources` má klíč `health_connect`. Uživatel s HC: `hc_permissions_missing` je v `reasons` a `state` je `degraded`.

**Meze:** Komentář uvádí, že na kódu před B7 měl tester `degraded`; neověřuje se. Hodnotu soli stránka nezjišťovala. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: [CALC-PATIENT-SOURCES](../../technika/pacientske-zdroje.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b7-hc-volitelny-db-2026-09-30"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b7_hc_volitelny_db_2026_09_30.py` · **Umístění:** `1–96` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring odkazuje na statický modul bez DB a uvádí příkaz ke spuštění v sandboxu s PostgreSQL. Na nejvyšší úrovni importuje jen `uuid`, `datetime` a `pytest`; modely a služby importují případ a helpery uvnitř těla. Konstanta `NOW` (30. 9. 2026 10:00 UTC) nemá vlastní identitu. Nemá `pytestmark`; asynchronní případ má `@pytest.mark.asyncio`. Konec souboru tvoří komentáře „EOF buffer“.

<a id="symbol-da19a86e5e89557e"></a>
#### `_cteni`

**ID:** `SYMBOL-da19a86e5e89557e` · **Umístění:** `23–27` · **Role:** pomocná definice

Vstupy: id uživatele a čas. Vrátí nový `GlucoseReading` s hodnotou 6,0 mmol/l, zdrojem `dexcom_share` a náhodným klíčem idempotence (UUID). Podle výskytu jména ve zdroji ji používá jediný případ modulu.

<a id="symbol-57adff83a7b457d7"></a>
#### `_tep`

**ID:** `SYMBOL-57adff83a7b457d7` · **Umístění:** `30–40` · **Role:** pomocná definice

Vstupy: id uživatele a id zařízení. Vrátí nový `DeviceMonitorHeartbeat` přijatý 5 min před `NOW` s verzí `1.20.0+28`: monitoring a služba běží, oprávnění k notifikacím, baterii, přesným alarmům a DND udělená, `hc_permissions_granted` nepravda, zdroj `dexcom_share` připojený. Podle výskytu jména ve zdroji ji používá jediný případ modulu.

<a id="symbol-76bb543570f2d3fe"></a>
#### `test_collect_hc_nalez_jen_u_pacienta_ktery_hc_pouziva._podstrceny_blok`

**ID:** `SYMBOL-76bb543570f2d3fe` · **Umístění:** `64–74` · **Role:** pomocná definice · **Vlastník:** [případ 1 `test_collect_hc_nalez_jen_u_pacienta_ktery_hc_pouziva`](#symbol-817a5ea5ce4bc7e6)

Vnořená náhrada `collect_for_user`. Vstupy `_db`, `user_id`, `now` a volitelný tep. Pro uživatele s HC vrátí blok se souhlasem a položkou [`classify_source`](../backend/pacientske-zdroje.md#symbol-4fa580eda2c8124e) pro `health_connect` s `expected=False`, daty před 3 dny, kotvou `data` a detekcí `heartbeat`; pro ostatní stejnou položku bez dat a bez kotvy. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 1) na ř. 76.

## Modul 7: `test_b8_diagnostika_odjmenovani_2026_10.py`

**Zdroj:** `backend/tests/test_b8_diagnostika_odjmenovani_2026_10.py`

Serverový modul B8-DIAG (vlna B8, nález 4 / SO29-NEW-02, říjen 2026) hlídá odjmenování serverových diagnostických řádků při odvolání souhlasu `analytics_diagnostics`: [`purge_diagnostics_for_user`](../backend/diagnostika-vymaz.md#symbol-b410c965204f72e4), [`unlink_server_rows_for_user`](../backend/diagnostika-vymaz.md#symbol-bc56102721dd39ee), [`upsert_system_rows`](../backend/diagnostika-vymaz.md#symbol-5848511053a16320) v [`AppErrorLogRepository`](../backend/diagnostika-vymaz.md#symbol-b1340e0b1f81fda8), [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) a route [`delete_my_errors`](../backend/diagnostika-prijem.md#symbol-14e8f01014d132f6) (`DELETE /api/v1/app-errors`). Podle docstringu dřív zůstávalo ID uživatele čitelné v klíči `idempotency_key` a druhé odvolání ve stejném 5min kbelíku shodilo celý UPDATE; po opravě má odjmenovaný řádek klíč `anon:` s id řádku. Podle docstringu potřebuje skutečnou PostgreSQL (parciální unikátní index) a modul má `pytestmark = pytest.mark.db`. Příprava závisí na fixture `db`, `test_user`, `client` a `auth_headers` z `backend/tests/conftest.py`; ten modul patří do souběžné dávky W2-01, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`. Synchronní je jen případ 8. Konstanta `T` (1. 10. 2026 10:02 UTC) nemá vlastní identitu.

### Dohledatelné test cases

<a id="symbol-06fdab220ea2622c"></a>
#### 1. Po odvolání má serverový řádek klíč `anon:` s id řádku a bez ID uživatele

**ID:** `SYMBOL-06fdab220ea2622c` · **Funkce:** `79–95` · **Původní název:** `test_t1_po_odvolani_klic_bez_id_uzivatele`

**Příprava:** Fixture `db` a `test_user`. [`_flush_se_souhlasem`](#symbol-dc548894a6247c62) zapíše chybu uživatele se souhlasem; předpoklad: klíč končí `:u` a ID uživatele.

**Požadovaný assert contract:** Po [`purge_diagnostics_for_user`](../backend/diagnostika-vymaz.md#symbol-b410c965204f72e4) a commitu je v tabulce 1 řádek s `user_id` `None`, klíčem `anon:` a id téhož řádku, bez `:u` a ID uživatele, a s délkou klíče nejvýš 64 znaků.

**Meze:** Podle docstringu na kódu před opravou padal; neověřuje se. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-ee6867a535f2fcf3"></a>
#### 2. Druhé odvolání ve stejném kbelíku nechá dva anonymní řádky se součtem výskytů 2 a stejným otiskem

**ID:** `SYMBOL-ee6867a535f2fcf3` · **Funkce:** `98–118` · **Původní název:** `test_t2_druhe_odvolani_ve_stejnem_kbeliku_odjmenuje_vse`

**Příprava:** Zápis se souhlasem, odvolání, znovu zápis téže chyby a druhé odvolání, vždy s commitem.

**Požadovaný assert contract:** Žádný řádek nemá `user_id` uživatele. Řádky jsou 2, oba s `user_id` `None` a klíčem `anon:` s vlastním id; součet `occurrence_count` je 2 a `fingerprint` mají stejný.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-9856cc2b3ee44878"></a>
#### 3. `DELETE /api/v1/app-errors` po kolizi vrátí 204, smaže mobilní řádky a serverové nechá odjmenované

**ID:** `SYMBOL-9856cc2b3ee44878` · **Funkce:** `121–142` · **Původní název:** `test_t3_delete_app_errors_po_kolizi_vraci_204`

**Příprava:** Fixture `db`, `client`, `test_user` a `auth_headers`. Zápis, odvolání, znovu zápis a mobilní řádek z [`_mobilni_radek`](#symbol-5c77e658f419e742); pak `DELETE` s hlavičkami přihlášení.

**Požadovaný assert contract:** Odpověď 204; žádný řádek se zdrojem `http`; žádný řádek s `user_id` uživatele; 2 řádky se zdrojem ze `SERVER_SOURCES`, oba s klíčem `anon:` a vlastním id.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-506fe1cd9d1d6bad"></a>
#### 4. Selhání odjmenování v route nevrátí 500 ani výmaz mobilních řádků a zapíše varování `diagnostics.purge_failed`

**ID:** `SYMBOL-506fe1cd9d1d6bad` · **Funkce:** `159–189` · **Původní název:** `test_t4_selhani_odjmenovani_v_route_nevrati_vymaz_ani_500`

**Příprava:** Mobilní řádek; `logger` routeru nahrazen [`_SpionLogu`](#symbol-5f114b6014a07c5e); metoda `unlink_server_rows_for_user` nahrazena vnořenou [`test_t4_selhani_odjmenovani_v_route_nevrati_vymaz_ani_500._unlink_spadne`](#symbol-548c6a1eb405de77), která v DB provede dělení nulou.

**Požadovaný assert contract:** `DELETE` vrátí 204; mobilní řádky (`http`) jsou pryč; první varování `diagnostics.purge_failed` má `step` `unlink_route`, `user_id` uživatele a neprázdné `error`.

**Meze:** Komentář uvádí, že `error` nese typ chyby, ne text s daty; test kontroluje jen neprázdnost. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-7c56b3113b9a62c6"></a>
#### 5. Dvě chyby s různým otiskem se odjmenují obě

**ID:** `SYMBOL-7c56b3113b9a62c6` · **Funkce:** `192–203` · **Původní název:** `test_t5_dva_fingerprinty_odjmenovane_oba`

**Příprava:** Dva zápisy se souhlasem s kódy `E_A` a `E_B` a endpointy `/api/v1/a` a `/api/v1/b`.

**Požadovaný assert contract:** Před odjmenováním mají řádky 2 různé `fingerprint`. Přímé [`unlink_server_rows_for_user`](../backend/diagnostika-vymaz.md#symbol-bc56102721dd39ee) vrátí 2 a po commitu mají všechny řádky `user_id` `None` a klíč `anon:` s vlastním id.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-0551879913d95da6"></a>
#### 6. Odjmenování se nedotkne mobilního řádku a druhé volání vrátí 0

**ID:** `SYMBOL-0551879913d95da6` · **Funkce:** `206–220` · **Původní název:** `test_kontrola_mobilni_radky_se_neodjmenovavaji_a_druhe_volani_je_noop`

**Příprava:** Zápis se souhlasem a mobilní řádek z [`_mobilni_radek`](#symbol-5c77e658f419e742).

**Požadovaný assert contract:** První volání `unlink_server_rows_for_user` vrátí 1, druhé 0. Mobilní řádek má dál `user_id` uživatele a klíč `mob-1`.

**Meze:** Docstring mluví o idempotenci; test ji dokládá dvěma voláními. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-27f88afb5855b0cb"></a>
#### 7. Po odjmenování se nová anonymní chyba téhož kbelíku zapíše a druhý zápis ji slije

**ID:** `SYMBOL-27f88afb5855b0cb` · **Funkce:** `223–245` · **Původní název:** `test_kontrola_anonymni_chyba_po_odjmenovani_se_dal_slevaji`

**Příprava:** Zápis se souhlasem a odvolání; dvakrát [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) bez souhlasu nad [`_item`](#symbol-f18ed15d1b85790e) a `upsert_system_rows` s commitem.

**Požadovaný assert contract:** V obou kolech má řádek `user_id` `None` a klíč nekončí `:u` s ID uživatele. Na konci jsou 2 řádky: jeden s klíčem `srv:` a `occurrence_count` 2 a jeden s klíčem `anon:` a počtem 1.

**Meze:** Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

<a id="symbol-2f21dfec9f1b9670"></a>
#### 8. Předpona `anon:` s největším 64bitovým číslem má nejvýš 25 znaků a sloupec klíče má délku 64

**ID:** `SYMBOL-2f21dfec9f1b9670` · **Funkce:** `248–254` · **Původní název:** `test_kontrola_klic_se_vejde_do_sloupce`

**Příprava:** Import `ANON_KEY_PREFIX` z repozitáře uvnitř těla; bez DB.

**Požadovaný assert contract:** `ANON_KEY_PREFIX` je `anon:` a nezačíná `srv:`; předpona s číslem 2^63 − 1 má nejvýš 25 znaků; délka typu sloupce `idempotency_key` modelu `AppErrorLog` je 64.

**Meze:** Modul má `pytestmark` `db`, i když tento případ DB nepoužívá. Vazba: bez CALC karty (případ kontroluje klíče a řádky diagnostiky, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b8-diagnostika-odjmenovani-2026-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b8_diagnostika_odjmenovani_2026_10.py` · **Umístění:** `1–254` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dřívější chování (a) a (b), opravu a kontrolní SQL majitele z 1. 10. 2026, podle kterého se jednorázový úklidový skript nedělá; to modul neověřuje. Podle docstringu vychází z dočasného `test_ov4_unlink_pg.py`. Importuje router `app_errors`, `logging_telemetry` jako `tel`, model `AppErrorLog`, `AppErrorLogRepository` a `purge_diagnostics_for_user`. Nastavuje `pytestmark = pytest.mark.db` (marker z `backend/pytest.ini` pro testy se skutečnou PostgreSQL). Asynchronní případy nemají dekorátor `asyncio`; sběr je spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`.

<a id="symbol-f18ed15d1b85790e"></a>
#### `_item`

**ID:** `SYMBOL-f18ed15d1b85790e` · **Umístění:** `42–48` · **Role:** pomocná definice

Vstupy: id uživatele, kód chyby (výchozí `E_TEST`) a endpoint (výchozí `/api/v1/test`). Vrátí položku agregace serverové chyby: klíč ze zdroje `SOURCE_SERVER_EXCEPTION`, `error`, `exception`, kódu, 500, endpointu a `routers.test`, dále `user_id`, počet 1, `first_at` `T`, prázdný detail a metodu `GET`. Podle výskytu jména ve zdroji ji používá 1 z 8 případů modulu (č. 7); dále helper [`_flush_se_souhlasem`](#symbol-dc548894a6247c62).

<a id="symbol-dc548894a6247c62"></a>
#### `_flush_se_souhlasem`

**ID:** `SYMBOL-dc548894a6247c62` · **Umístění:** `51–57` · **Role:** pomocná definice

Vstupy: `db`, id uživatele a přepisy pro [`_item`](#symbol-f18ed15d1b85790e). Sestaví řádky přes [`build_rows`](../backend/serverovy-sber-chyb.md#symbol-fa6728f57e6e0f27) s uživatelem mezi souhlasy, ověří, že první řádek nese `user_id`, zapíše je [`upsert_system_rows`](../backend/diagnostika-vymaz.md#symbol-5848511053a16320), provede commit a vrátí `idempotency_key` prvního řádku. Podle výskytu jména ve zdroji ji používá 6 z 8 případů modulu (č. 1, 2, 3, 5, 6, 7).

<a id="symbol-5c77e658f419e742"></a>
#### `_mobilni_radek`

**ID:** `SYMBOL-5c77e658f419e742` · **Umístění:** `60–66` · **Role:** pomocná definice

Vstupy: `db`, id uživatele a klíč (výchozí `mob-1`). Přidá řádek `AppErrorLog` se zdrojem `http`, druhem `DioException`, verzí `1.21.0`, platformou `android` a otiskem z 32 znaků `m` a provede commit. Podle výskytu jména ve zdroji ji používá 3 z 8 případů modulu (č. 3, 4, 6).

<a id="symbol-a596e5dbf4038aa9"></a>
#### `_radky`

**ID:** `SYMBOL-a596e5dbf4038aa9` · **Umístění:** `69–76` · **Role:** pomocná definice

Vstup: `db`. Vrátí n-tice (`id`, `user_id`, `idempotency_key`, `occurrence_count`, `source`, `fingerprint`) řádků `AppErrorLog` seřazené podle `id`. Podle výskytu jména ve zdroji ji používá 7 z 8 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-5f114b6014a07c5e"></a>
#### `_SpionLogu`

**ID:** `SYMBOL-5f114b6014a07c5e` · **Umístění:** `145–156` · **Role:** pomocná definice

Třída náhrady loggeru routeru; v `varovani` sbírá dvojice (událost, pojmenované argumenty). Podle výskytu jména ve zdroji ji používá 1 z 8 případů modulu (č. 4).

<a id="symbol-069d9492a0982c96"></a>
#### `_SpionLogu.__init__`

**ID:** `SYMBOL-069d9492a0982c96` · **Umístění:** `146–147` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-5f114b6014a07c5e)

Založí prázdný seznam `varovani`.

<a id="symbol-1bd4b0dea1cb427b"></a>
#### `_SpionLogu.warning`

**ID:** `SYMBOL-1bd4b0dea1cb427b` · **Umístění:** `149–150` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-5f114b6014a07c5e)

Vstupy: událost a pojmenované argumenty; přidá dvojici do `varovani`.

<a id="symbol-290129f2d33f3c93"></a>
#### `_SpionLogu.error`

**ID:** `SYMBOL-290129f2d33f3c93` · **Umístění:** `152–153` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-5f114b6014a07c5e)

Ignoruje argumenty a vrátí `None`.

<a id="symbol-6d250f4d774eb8f9"></a>
#### `_SpionLogu.info`

**ID:** `SYMBOL-6d250f4d774eb8f9` · **Umístění:** `155–156` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-5f114b6014a07c5e)

Ignoruje argumenty a vrátí `None`.

<a id="symbol-548c6a1eb405de77"></a>
#### `test_t4_selhani_odjmenovani_v_route_nevrati_vymaz_ani_500._unlink_spadne`

**ID:** `SYMBOL-548c6a1eb405de77` · **Umístění:** `169–173` · **Role:** pomocná definice · **Vlastník:** [případ 4 `test_t4_selhani_odjmenovani_v_route_nevrati_vymaz_ani_500`](#symbol-506fe1cd9d1d6bad)

Vnořená náhrada metody `unlink_server_rows_for_user`. Vstupy `self` a `user_id`; přes `self.db` provede `SELECT 1/0`, takže selže přímo v PostgreSQL (podle komentáře by bez savepointu otrávila celou transakci). Návrat 0 se nedosáhne. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 4) na ř. 178.

## Modul 8: `test_b8_oura_zamek_zaloha_2026_10.py`

**Zdroj:** `backend/tests/test_b8_oura_zamek_zaloha_2026_10.py`

Serverový modul B8-OURA (vlna B8, nález 5 / NEW-INT-29-01, říjen 2026) hlídá zálohu historického čísla připravenosti při zámku skóre spánku Oura: [`_sync_sleep`](../backend/oura-provider-auth.md#symbol-4bd86b6560b9054e), [`_sync_daily_sleep`](../backend/oura-provider-auth.md#symbol-7685e9abfc691a15), [`_is_legacy_readiness_score`](../backend/oura-provider-auth.md#symbol-5b9a6656a523f43d) a [`_zalohuj_historickou_pripravenost`](../backend/oura-provider-auth.md#symbol-7ed15726e1123a5b). Podle docstringu je chyba v produkční DB jen latentní (kontrolní SQL majitele z 1. 10. 2026) a oprava se přesto dělá; to modul neověřuje. Bez DB: falešný klient [`_Client`](#symbol-ae589baaf1c1f9cc) s odpověďmi [`_Resp`](#symbol-0370f4dce216a1d0) a falešná session [`_DB`](#symbol-d7cc32fef7852d5a) s výsledkem [`_Res`](#symbol-373e40406c6b9b55); jeden běh synchronizace skládá [`_beh`](#symbol-73176bb50e4887ba) a řádek spánku [`_radek`](#symbol-c4696ef8f958b9df). Případy jsou synchronní, asynchronní běh spouštějí přes `asyncio.run` a nemají argumenty. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Konstanty `DAY` (20. 9. 2026), `PRED_CUTOVER` (21. 9. 2026 6:00 UTC) a `PO_CUTOVERU` (28. 9. 2026 6:00 UTC) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-df78d332d5285cbc"></a>
#### 1. Dva běhy se změněnou připraveností: první zazálohuje 83 a skóre nechá, druhý přepíše skóre na 58

**ID:** `SYMBOL-df78d332d5285cbc` · **Funkce:** `90–105` · **Původní název:** `test_1_dva_behy_zmenena_pripravenost_historicke_cislo_se_zazalohuje`

**Příprava:** Řádek z [`_radek`](#symbol-c4696ef8f958b9df) (skóre 83, bez zálohy, připravenost v `raw_json` 83, vytvořen před cutoverem); klient [`_Client`](#symbol-ae589baaf1c1f9cc) s připraveností 80 a skóre spánku 58.

**Požadovaný assert contract:** Po 1. běhu vrátí [`_beh`](#symbol-73176bb50e4887ba) množinu s 20. 9. 2026, `score` je 83, záloha 83 a připravenost v `raw_json` 80. Po 2. běhu vrátí prázdnou množinu, `score` je 58 a záloha 83.

**Meze:** Falešná session a klient; API Oura ani DB se nevolají. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-a9132cebf0920c6b"></a>
#### 2. Dva běhy s nezměněnou připraveností: záloha 83 a po druhém běhu skóre 58

**ID:** `SYMBOL-a9132cebf0920c6b` · **Funkce:** `108–117` · **Původní název:** `test_2_dva_behy_nezmenena_pripravenost_nove_chovani_o_b8_6`

**Příprava:** Výchozí řádek; klient s připraveností 83 a skóre 58.

**Požadovaný assert contract:** Po 1. běhu je `score` 83 a záloha 83; po 2. běhu `score` 58 a záloha 83.

**Meze:** Docstring odkazuje na rozhodnutí O-B8-6 A a skript O111; neověřuje se. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-3c99f2205e2aa202"></a>
#### 3. Existující záloha 70 zůstane a skóre se po dvou bězích přepíše na 58

**ID:** `SYMBOL-3c99f2205e2aa202` · **Funkce:** `120–128` · **Původní název:** `test_3_existujici_zaloha_se_nikdy_neprepise`

**Příprava:** Řádek se skóre 83 a zálohou 70; klient s připraveností 83 a skóre 58; dva běhy.

**Požadovaný assert contract:** Záloha je 70 a `score` 58.

**Meze:** Stav po prvním běhu test nekontroluje. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-8ab4f5b3bffe8434"></a>
#### 4. Řádek vytvořený po cutoveru se nezamyká ani nezálohuje

**ID:** `SYMBOL-8ab4f5b3bffe8434` · **Funkce:** `131–139` · **Původní název:** `test_4_novy_radek_po_cutoveru_83_83_nezamyka_ani_nezalohuje`

**Příprava:** Řádek vytvořený `PO_CUTOVERU` s připraveností 83; klient s připraveností 83 a skóre 58; jeden běh.

**Požadovaný assert contract:** [`_beh`](#symbol-73176bb50e4887ba) vrátí prázdnou množinu, `score` je 58 a záloha `None`.

**Meze:** Jen jeden řádek po cutoveru. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-d7f23536f57cbc8e"></a>
#### 5. Zámek zjištěný až v denním skóre spánku také zazálohuje a skóre v tomto běhu nemění

**ID:** `SYMBOL-d7f23536f57cbc8e` · **Funkce:** `142–156` · **Původní název:** `test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje`

**Příprava:** Výchozí řádek; vnořená třída [`test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje._JenDaily`](#symbol-9ef2c1c464f6c7e6) s prázdnou odpovědí `/sleep` a denním skóre 58; jeden běh.

**Požadovaný assert contract:** [`_beh`](#symbol-73176bb50e4887ba) vrátí množinu s 20. 9. 2026, `score` je 83 a záloha 83.

**Meze:** Druhý běh test nedělá. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-012778e7b0a5d007"></a>
#### 6. Rozpoznání historického skóre: bez zálohy pravda, se zálohou nebo s jinou připraveností nepravda

**ID:** `SYMBOL-012778e7b0a5d007` · **Funkce:** `159–163` · **Původní název:** `test_6_is_legacy_readiness_score_beze_zmeny`

**Příprava:** Tři řádky z [`_radek`](#symbol-c4696ef8f958b9df): výchozí, se zálohou 83 a s připraveností 80 v `raw_json`.

**Požadovaný assert contract:** [`_is_legacy_readiness_score`](../backend/oura-provider-auth.md#symbol-5b9a6656a523f43d) vrátí `True` pro výchozí řádek a `False` pro oba další.

**Meze:** Docstring tvrdí, že se chování nezměnilo; test dokládá jen tyto tři vstupy. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

<a id="symbol-e109e7b9626ecd72"></a>
#### 7. Zálohovací pomocník nepřepíše existující zálohu a chybějící doplní ze skóre

**ID:** `SYMBOL-e109e7b9626ecd72` · **Funkce:** `166–172` · **Původní název:** `test_7_zalohovaci_pomocnik_neprepise_zalohu`

**Příprava:** Dva řádky se skóre 83: se zálohou 70 a bez zálohy.

**Požadovaný assert contract:** Po [`_zalohuj_historickou_pripravenost`](../backend/oura-provider-auth.md#symbol-7ed15726e1123a5b) má první řádek zálohu 70 a druhý 83.

**Meze:** Jen tyto dva řádky. Vazba: [CALC-OURA-SLEEP-AND-LEGACY](../../technika/oura-provider-auth.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b8-oura-zamek-zaloha-2026-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b8_oura_zamek_zaloha_2026_10.py` · **Umístění:** `1–172` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje rozhodnutí majitele O-B8-6 A z 1. 10. 2026, dřívější chybu (zámek se zjistil, ale `raw_json` se přepsal a druhý běh zapsal skóre bez zálohy) a opravu; řádky po cutoveru (VINT-04) se nezálohují. Podle docstringu vychází z dočasného `test_ov5_oura.py`. Importuje `services.oura_sync_service` jako `oss`. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-0370f4dce216a1d0"></a>
#### `_Resp`

**ID:** `SYMBOL-0370f4dce216a1d0` · **Umístění:** `33–39` · **Role:** pomocná definice

Třída falešné HTTP odpovědi. Podle výskytu jména ve zdroji ji žádný z 7 případů modulu nevolá přímo; používá ji helper [`_Client`](#symbol-ae589baaf1c1f9cc).

<a id="symbol-0b5cd315da9c9999"></a>
#### `_Resp.__init__`

**ID:** `SYMBOL-0b5cd315da9c9999` · **Umístění:** `34–36` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-0370f4dce216a1d0)

Vstup: data. Nastaví `status_code` 200 a data uloží.

<a id="symbol-a070db4e779bbfae"></a>
#### `_Resp.json`

**ID:** `SYMBOL-a070db4e779bbfae` · **Umístění:** `38–39` · **Role:** pomocná definice · **Vlastník:** [`_Resp`](#symbol-0370f4dce216a1d0)

Vrátí slovník s daty pod `data` a `next_token` `None`.

<a id="symbol-ae589baaf1c1f9cc"></a>
#### `_Client`

**ID:** `SYMBOL-ae589baaf1c1f9cc` · **Umístění:** `42–50` · **Role:** pomocná definice

Třída falešného klienta Oura. Podle výskytu jména ve zdroji ji používá 5 z 7 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-a6eef87220b7b6e5"></a>
#### `_Client.__init__`

**ID:** `SYMBOL-a6eef87220b7b6e5` · **Umístění:** `43–47` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-ae589baaf1c1f9cc)

Vstupy: připravenost a skóre spánku. Uloží položku `/sleep` pro `DAY` (typ `long_sleep`, délka 25 000 s, připravenost) a denní skóre spánku pro `DAY`.

<a id="symbol-504417f5c292a49a"></a>
#### `_Client.get`

**ID:** `SYMBOL-504417f5c292a49a` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_Client`](#symbol-ae589baaf1c1f9cc)

Vstupy: URL, parametry a hlavičky. Vrátí [`_Resp`](#symbol-0370f4dce216a1d0) s denním skóre, pokud URL končí `/daily_sleep`, jinak s položkami `/sleep`.

<a id="symbol-373e40406c6b9b55"></a>
#### `_Res`

**ID:** `SYMBOL-373e40406c6b9b55` · **Umístění:** `53–58` · **Role:** pomocná definice

Třída falešného výsledku dotazu. Podle výskytu jména ve zdroji ji žádný z 7 případů modulu nevolá přímo; používá ji helper [`_DB`](#symbol-d7cc32fef7852d5a).

<a id="symbol-1de73bd3d4ed3a89"></a>
#### `_Res.__init__`

**ID:** `SYMBOL-1de73bd3d4ed3a89` · **Umístění:** `54–55` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-373e40406c6b9b55)

Uloží předaný řádek.

<a id="symbol-541fa70e15ab73dd"></a>
#### `_Res.scalar`

**ID:** `SYMBOL-541fa70e15ab73dd` · **Umístění:** `57–58` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-373e40406c6b9b55)

Vrátí uložený řádek.

<a id="symbol-d7cc32fef7852d5a"></a>
#### `_DB`

**ID:** `SYMBOL-d7cc32fef7852d5a` · **Umístění:** `61–69` · **Role:** pomocná definice

Třída falešné session. Podle výskytu jména ve zdroji ji žádný z 7 případů modulu nevolá přímo; používá ji helper [`_beh`](#symbol-73176bb50e4887ba).

<a id="symbol-b5edc7ac8cd5b72d"></a>
#### `_DB.__init__`

**ID:** `SYMBOL-b5edc7ac8cd5b72d` · **Umístění:** `62–63` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-d7cc32fef7852d5a)

Uloží předaný řádek.

<a id="symbol-203c46af22bb659d"></a>
#### `_DB.execute`

**ID:** `SYMBOL-203c46af22bb659d` · **Umístění:** `65–66` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-d7cc32fef7852d5a)

Ignoruje argumenty a vrátí [`_Res`](#symbol-373e40406c6b9b55) s uloženým řádkem.

<a id="symbol-5fd076cae7b93f4c"></a>
#### `_DB.add`

**ID:** `SYMBOL-5fd076cae7b93f4c` · **Umístění:** `68–69` · **Role:** pomocná definice · **Vlastník:** [`_DB`](#symbol-d7cc32fef7852d5a)

Vyhodí `AssertionError` s textem, že se nemá zakládat nový řádek; tím případy hlídají, že synchronizace řádek nepřidá.

<a id="symbol-73176bb50e4887ba"></a>
#### `_beh`

**ID:** `SYMBOL-73176bb50e4887ba` · **Umístění:** `72–79` · **Role:** pomocná definice

Vstupy: řádek a klient. Docstring: jeden běh synchronizace spánku tak, jak ho skládá `sync_oura_data` (nečteno). Zavolá [`_sync_sleep`](../backend/oura-provider-auth.md#symbol-4bd86b6560b9054e) a potom [`_sync_daily_sleep`](../backend/oura-provider-auth.md#symbol-7685e9abfc691a15) pro uživatele 1 a den `DAY`, každou s novou [`_DB`](#symbol-d7cc32fef7852d5a) nad řádkem a se společným slovníkem `sleep_by_day` a množinou `legacy_score_days`; vrátí tu množinu. Podle výskytu jména ve zdroji ji používá 5 z 7 případů modulu (č. 1, 2, 3, 4, 5).

<a id="symbol-c4696ef8f958b9df"></a>
#### `_radek`

**ID:** `SYMBOL-c4696ef8f958b9df` · **Umístění:** `82–87` · **Role:** pomocná definice

Vstupy: skóre (výchozí 83), záloha (výchozí `None`), čas vytvoření (výchozí `PRED_CUTOVER`) a připravenost v `raw_json` (výchozí 83). Vrátí `SimpleNamespace` řádku spánku s délkou 25 000 s a `raw_json` pro `DAY`. Podle výskytu jména ve zdroji ji používá všech 7 případů modulu.

<a id="symbol-9ef2c1c464f6c7e6"></a>
#### `test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje._JenDaily`

**ID:** `SYMBOL-9ef2c1c464f6c7e6` · **Umístění:** `148–151` · **Role:** pomocná definice · **Vlastník:** [případ 5 `test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje`](#symbol-d7f23536f57cbc8e)

Vnořená třída případu 5, potomek [`_Client`](#symbol-ae589baaf1c1f9cc) s prázdnými položkami `/sleep`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 5) na ř. 153.

<a id="symbol-53fbff441845fa94"></a>
#### `test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje._JenDaily.__init__`

**ID:** `SYMBOL-53fbff441845fa94` · **Umístění:** `149–151` · **Role:** pomocná definice · **Vlastník:** [`test_5_zamek_zjisteny_az_v_daily_sleep_taky_zazalohuje._JenDaily`](#symbol-9ef2c1c464f6c7e6)

Zavolá konstruktor [`_Client`](#symbol-ae589baaf1c1f9cc) s připraveností 83 a skóre 58 a potom nastaví `sleep` na prázdný seznam.

## Modul 9: `test_b8_vymaz_souboru_neovereno_2026_10.py`

**Zdroj:** `backend/tests/test_b8_vymaz_souboru_neovereno_2026_10.py`

Serverový modul B8-SOUBORY (vlna B8, nález 3 / SO29-NEW-01, říjen 2026) hlídá výmaz souborů účtu podle DK11: když nejde ověřit, zda soubory existují, nesmí se to hlásit jako smazané. Volá [`_presun_do_kose`](../backend/vlastni-data.md#symbol-1a77ce5e3b3b685b), [`_smaz_strom`](../backend/vlastni-data.md#symbol-9f825d2c7ff4a5eb), [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013), [`_stav_cesty`](../backend/vlastni-data.md#symbol-e32a09aebebe4420), [`_user_upload_dir`](../backend/vlastni-data.md#symbol-9b9ec62df01ee062) a [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca). Chyby práv simuluje helper [`_nepristupne`](#symbol-9d225d26d49c58f6) náhradou `os.stat` a `os.lstat` (`PermissionError` jen pro cílové cesty), aby test podle docstringu platil i pod rootem. Variantu se skutečným `chmod` uvádí docstring jako jednorázově ověřenou mimo tento soubor. Vlastní fixture [`up`](#symbol-eb1360d1507797f8) připraví adresář uploadů uživatele 4242 se dvěma soubory a [`spion`](#symbol-3c0dd479642ec047) nahradí logger služby atrapou [`_SpionLogu`](#symbol-1626f83bc2cabac1). Úklid koše dostává falešnou session [`_FakeDB`](#symbol-dfd80ddbdf530c79) bez živých účtů. Příprava závisí na fixture `db` z `backend/tests/conftest.py`; ten modul patří do souběžné dávky W2-01, zatím není přijatý a v tomto balíku se nečetl. Popis přípravy vychází jen z volání v testu a z docstringu. Jediný asynchronní případ (4) nemá dekorátor `asyncio`, má `@pytest.mark.db` a spoléhá na `asyncio_mode = auto` v `backend/pytest.ini`; ostatní případy jsou synchronní a asynchronní úklid spouštějí přes `asyncio.run`. Testovací uživatel případu 4 má syntetický e-mail a testovací heslo; hodnoty se neopisují. Konstanty `UID` (4242) a `UTC` nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-9eadcaa90969733e"></a>
#### 1. Přesun do koše při neověřitelné cestě vyhodí `PermissionError`, zapíše chybu a nic nepřesune

**ID:** `SYMBOL-9eadcaa90969733e` · **Funkce:** `121–131` · **Původní název:** `test_a_presun_do_kose_pri_neoverene_ceste_vyhodi`

**Příprava:** Fixture [`up`](#symbol-eb1360d1507797f8), `monkeypatch` a [`spion`](#symbol-3c0dd479642ec047); adresář uživatele nepřístupný přes [`_nepristupne`](#symbol-9d225d26d49c58f6).

**Požadovaný assert contract:** [`_presun_do_kose`](../backend/vlastni-data.md#symbol-1a77ce5e3b3b685b) vyhodí `PermissionError` a v chybách logu je `account.files_path_unverifiable`. Po vrácení náhrad má adresář uživatele dál 2 soubory ([`_souboru`](#symbol-d4b2712dd9604e89)).

**Meze:** Chyba práv je simulovaná. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-5d292cca3893aa5e"></a>
#### 2. Mazání stromu s neověřitelným kořenem vrátí 0 smazaných a aspoň 1 zbylý

**ID:** `SYMBOL-5d292cca3893aa5e` · **Funkce:** `134–141` · **Původní název:** `test_a_smaz_strom_neovereny_koren_neni_hotovo`

**Příprava:** Jako případ 1.

**Požadovaný assert contract:** [`_smaz_strom`](../backend/vlastni-data.md#symbol-9f825d2c7ff4a5eb) vrátí 0 smazaných a aspoň 1 zbylý; po vrácení náhrad jsou soubory 2.

**Meze:** Chyba práv je simulovaná. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-55560c056d88be57"></a>
#### 3. Kroky 4 a 8 výmazu složené z dílčích funkcí: koš `None`, mazání po commitu a aspoň 1 čekající položka

**ID:** `SYMBOL-55560c056d88be57` · **Funkce:** `144–158` · **Původní název:** `test_a_kroky_4_a_8_poskladane_jako_delete_account`

**Příprava:** Nepřístupný adresář uživatele; `_presun_do_kose`, při `OSError` cesta z [`_user_upload_dir`](../backend/vlastni-data.md#symbol-9b9ec62df01ee062), pak `_smaz_strom` na koš nebo tuto cestu.

**Požadovaný assert contract:** Koš je `None`, cesta k mazání po commitu je adresář uživatele, počet čekajících je aspoň 1 a podmínka plánování (čekající, koš `None` a cesta po commitu) je pravdivá.

**Meze:** Docstring uvádí kroky „přesně podle `hard_delete`“; test skládá dílčí funkce sám, `hard_delete` volá až případ 4. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-e78a6305f8ece58b"></a>
#### 4. Celé `hard_delete` nad DB s neověřitelným adresářem hlásí čekající soubory a plán úklidu a nic navíc nesmaže

**ID:** `SYMBOL-e78a6305f8ece58b` · **Funkce:** `162–209` · **Dekorátor:** ř. 161 · **Původní název:** `test_a2_cele_smazani_uctu_hlasi_ceka_a_planuje`

**Příprava:** Fixture `db`, `monkeypatch` a `tmp_path`; marker `db`. [`cesta_deniku`](../backend/denik-odvolani.md#symbol-68c68a10ded86984) přesměrována vnořenou lambdou do `tmp_path`. Nový uživatel; v jeho adresáři pod `settings.upload_dir` fotka a dokument v `medical_docs`. Logger služby nahrazen [`_SpionLogu`](#symbol-1626f83bc2cabac1) a adresář znepřístupněn přes [`_nepristupne`](#symbol-9d225d26d49c58f6).

**Požadovaný assert contract:** [`hard_delete`](../backend/vlastni-data.md#symbol-2f1dfe9a63b5a7ca) vrátí `files_cleanup_pending` aspoň 1 a `files_cleanup_scheduled` `deferred_marker` nebo `unscheduled`; v chybách logu jsou `account.files_path_unverifiable` a `account.files_cleanup_pending`. Po vrácení náhrad soubor `foto.webp` existuje a při `deferred_marker` je v koši právě jedna značka s číslem uživatele a příponou `.odlozeno`.

**Meze:** V `finally` test smaže adresář uživatele a položky koše s jeho číslem. Hodnota `settings.upload_dir` v testech se nečetla. Fixture z `conftest.py` se nečetly (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-863dadf58a894f82"></a>
#### 5. Značka odloženého mazání zůstane, když `lstat` adresáře uživatele selže

**ID:** `SYMBOL-863dadf58a894f82` · **Funkce:** `223–233` · **Původní název:** `test_b_znacka_zustane_kdyz_lstat_selze`

**Příprava:** Značka stará 2 dny z [`_znacka`](#symbol-834cb317ba69ab36); `lstat` adresáře uživatele vyhodí `PermissionError` (`stat` beze změny); [`uklid_kose`](../backend/vlastni-data.md#symbol-96d50bb60005b013) s [`_FakeDB`](#symbol-dfd80ddbdf530c79).

**Požadovaný assert contract:** `znacky_ponechano` je 1, `znacky_vyrizeno` 0, značka existuje a v chybách logu je `account.files_cleanup_pending`.

**Meze:** Že účet neexistuje (docstring), zajišťuje jen falešná session. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-99df9e78a5e56911"></a>
#### 6. Při selhání `stat` i `lstat` zůstane značka i soubory

**ID:** `SYMBOL-99df9e78a5e56911` · **Funkce:** `236–245` · **Původní název:** `test_b2_znacka_zustane_kdyz_selze_stat_i_lstat`

**Příprava:** Značka z [`_znacka`](#symbol-834cb317ba69ab36); `stat` i `lstat` adresáře uživatele vyhodí `PermissionError`.

**Požadovaný assert contract:** `znacky_ponechano` je 1, `znacky_vyrizeno` 0, `zbylo` aspoň 1, značka existuje a po vrácení náhrad jsou soubory 2.

**Meze:** Chyba práv je simulovaná. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-f237e54e9d012967"></a>
#### 7. Bez poruchy úklid smaže 2 soubory a značku vyřídí

**ID:** `SYMBOL-f237e54e9d012967` · **Funkce:** `248–254` · **Původní název:** `test_b_kontrola_citelna_znacka_se_vyridi`

**Příprava:** Fixture [`up`](#symbol-eb1360d1507797f8) a [`spion`](#symbol-3c0dd479642ec047); značka z [`_znacka`](#symbol-834cb317ba69ab36).

**Požadovaný assert contract:** `znacky_vyrizeno` je 1 a `smazano` 2; značka ani adresář uživatele neexistují.

**Meze:** Pozitivní kontrola bez náhrad `os`. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-efcb43abd1682836"></a>
#### 8. Skutečně chybějící adresář: přesun vrátí `None` a mazání stromu (0, 0)

**ID:** `SYMBOL-efcb43abd1682836` · **Funkce:** `259–263` · **Původní název:** `test_c_kontrola_skutecne_chybejici_adresar`

**Příprava:** Fixture [`up`](#symbol-eb1360d1507797f8); adresář uživatele smazán.

**Požadovaný assert contract:** `_presun_do_kose(UID)` je `None`; `_smaz_strom` s prázdnou cestou i s adresářem uživatele vrátí `(0, 0)`.

**Meze:** Log se nekontroluje. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-64cf0127c98dbd55"></a>
#### 9. Nečitelný kořen koše dá `kos_neoveren` 1, chybu v logu a nic nesmaže

**ID:** `SYMBOL-64cf0127c98dbd55` · **Funkce:** `268–277` · **Původní název:** `test_d_necitelny_koren_kose_neni_prazdny_kos`

**Příprava:** Značka z [`_znacka`](#symbol-834cb317ba69ab36); kořen `.trash` nepřístupný přes [`_nepristupne`](#symbol-9d225d26d49c58f6).

**Požadovaný assert contract:** `kos_neoveren` je 1, v chybách logu je `account.trash_unverifiable` a `smazano` 0; po vrácení náhrad značka existuje a soubory jsou 2.

**Meze:** Chyba práv je simulovaná. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-cd797aec5be7bd63"></a>
#### 10. Kořen koše, který nejde vypsat, dá také `kos_neoveren` 1

**ID:** `SYMBOL-cd797aec5be7bd63` · **Funkce:** `280–294` · **Původní název:** `test_d2_koren_kose_nejde_vypsat`

**Příprava:** Značka z [`_znacka`](#symbol-834cb317ba69ab36); `os.listdir` nahrazen vnořenou [`test_d2_koren_kose_nejde_vypsat._listdir`](#symbol-c0e47b009a325d0e).

**Požadovaný assert contract:** `kos_neoveren` je 1 a v chybách logu je `account.trash_unverifiable`.

**Meze:** Soubory a značku po náhradě test nekontroluje. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-231601bdadb6aec6"></a>
#### 11. Chybějící koš je prázdný bez chyby v logu

**ID:** `SYMBOL-231601bdadb6aec6` · **Funkce:** `297–300` · **Původní název:** `test_d_kontrola_chybejici_kos_je_prazdny`

**Příprava:** Fixture [`up`](#symbol-eb1360d1507797f8) a [`spion`](#symbol-3c0dd479642ec047); koš se nezakládá.

**Požadovaný assert contract:** `kos_neoveren` je 0, `smazano` 0 a seznam chyb atrapy logu je prázdný.

**Meze:** Pozitivní kontrola bez náhrad `os`. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

<a id="symbol-6227a27580ca49da"></a>
#### 12. `_stav_cesty` vrátí `ano` nebo `ne` a při chybě práv `nevim` se zápisem typu chyby

**ID:** `SYMBOL-6227a27580ca49da` · **Funkce:** `305–320` · **Původní název:** `test_stav_cesty`

**Příprava:** Vestavěné fixture `tmp_path` a `monkeypatch` a fixture [`spion`](#symbol-3c0dd479642ec047); soubor `f.txt` v `tmp_path`.

**Požadovaný assert contract:** [`_stav_cesty`](../backend/vlastni-data.md#symbol-e32a09aebebe4420) vrátí `ano` pro adresář jako adresář i pro soubor jako soubor a `ne` pro soubor jako adresář, neexistující cestu, cestu pod souborem a prázdný řetězec; chyb zatím není. Po znepřístupnění `tmp_path` vrátí `nevim` s `adresar` pravda i nepravda, událost `account.files_path_unverifiable` je v chybách dvakrát a `error` je u všech chyb `PermissionError`.

**Meze:** Komentář uvádí, že log nenese text chyby, jen typ; test kontroluje hodnotu pole `error`, ne nepřítomnost jiných polí. Vazba: bez CALC karty (případ kontroluje soubory, koš a záznamy v logu, ne glykemické hodnoty).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-b8-vymaz-souboru-neovereno-2026-10"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_b8_vymaz_souboru_neovereno_2026_10.py` · **Umístění:** `1–320` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje dřívější chování: `os.path.isdir` a `os.path.lexists` spolkly chybu `stat`, takže výmaz účtu hlásil nula čekajících souborů, úklid koše smazal značku jako vyřízenou a nečitelný kořen koše byl prázdný koš. Oprava podle docstringu zavádí `_stav_cesty` se stavy `ne` a `nevim`; podle rozhodnutí O-B8-5 B se export dat nemění. Importuje `services.data_subject_service` jako `dss`. Nemá `pytestmark`; jediný asynchronní případ má marker `db` a spoléhá na `asyncio_mode = auto`.

<a id="symbol-1626f83bc2cabac1"></a>
#### `_SpionLogu`

**ID:** `SYMBOL-1626f83bc2cabac1` · **Umístění:** `41–59` · **Role:** pomocná definice

Třída náhrady loggeru služby; sbírá chyby do `errory` a varování do `varovani` jako dvojice (událost, pojmenované argumenty). Podle výskytu jména ve zdroji ji používá 1 z 12 případů modulu (č. 4); dále helper [`spion`](#symbol-3c0dd479642ec047).

<a id="symbol-16a7e1a65ad73554"></a>
#### `_SpionLogu.__init__`

**ID:** `SYMBOL-16a7e1a65ad73554` · **Umístění:** `42–44` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Založí prázdné seznamy `errory` a `varovani`.

<a id="symbol-d72abecbd2110188"></a>
#### `_SpionLogu.error`

**ID:** `SYMBOL-d72abecbd2110188` · **Umístění:** `46–47` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Vstupy: událost a pojmenované argumenty; přidá dvojici do `errory`.

<a id="symbol-69da8f081433f7e6"></a>
#### `_SpionLogu.exception`

**ID:** `SYMBOL-69da8f081433f7e6` · **Umístění:** `49–50` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Vstupy: událost a pojmenované argumenty; přidá dvojici do `errory` stejně jako `error`.

<a id="symbol-6c7def284788ebc9"></a>
#### `_SpionLogu.warning`

**ID:** `SYMBOL-6c7def284788ebc9` · **Umístění:** `52–53` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Vstupy: událost a pojmenované argumenty; přidá dvojici do `varovani`.

<a id="symbol-fd5ac8f5567ae8fd"></a>
#### `_SpionLogu.info`

**ID:** `SYMBOL-fd5ac8f5567ae8fd` · **Umístění:** `55–56` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Ignoruje argumenty a vrátí `None`.

<a id="symbol-e6c5dd01a3059fbd"></a>
#### `_SpionLogu.udalosti`

**ID:** `SYMBOL-e6c5dd01a3059fbd` · **Umístění:** `58–59` · **Role:** pomocná definice · **Vlastník:** [`_SpionLogu`](#symbol-1626f83bc2cabac1)

Vrátí seznam událostí z `errory` bez argumentů.

<a id="symbol-c8854451f09471aa"></a>
#### `_FakeRes`

**ID:** `SYMBOL-c8854451f09471aa` · **Umístění:** `62–67` · **Role:** pomocná definice

Třída falešného výsledku dotazu bez živých účtů. Podle výskytu jména ve zdroji ji žádný z 12 případů modulu nevolá přímo; používá ji helper [`_FakeDB`](#symbol-dfd80ddbdf530c79).

<a id="symbol-0a2542e5352f05c5"></a>
#### `_FakeRes.scalars`

**ID:** `SYMBOL-0a2542e5352f05c5` · **Umístění:** `63–64` · **Role:** pomocná definice · **Vlastník:** [`_FakeRes`](#symbol-c8854451f09471aa)

Vrátí sám sebe.

<a id="symbol-fbd723c6644405e4"></a>
#### `_FakeRes.all`

**ID:** `SYMBOL-fbd723c6644405e4` · **Umístění:** `66–67` · **Role:** pomocná definice · **Vlastník:** [`_FakeRes`](#symbol-c8854451f09471aa)

Vrátí prázdný seznam (komentář: žádný živý účet).

<a id="symbol-dfd80ddbdf530c79"></a>
#### `_FakeDB`

**ID:** `SYMBOL-dfd80ddbdf530c79` · **Umístění:** `70–72` · **Role:** pomocná definice

Třída falešné session pro úklid koše. Podle výskytu jména ve zdroji ji používá 6 z 12 případů modulu (č. 5, 6, 7, 9, 10, 11).

<a id="symbol-81c2ea271fe753c7"></a>
#### `_FakeDB.execute`

**ID:** `SYMBOL-81c2ea271fe753c7` · **Umístění:** `71–72` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-dfd80ddbdf530c79)

Ignoruje argumenty a vrátí nový [`_FakeRes`](#symbol-c8854451f09471aa).

<a id="symbol-9d225d26d49c58f6"></a>
#### `_nepristupne`

**ID:** `SYMBOL-9d225d26d49c58f6` · **Umístění:** `75–95` · **Role:** pomocná definice

Vstupy: `monkeypatch`, cesty a přepínače `stat` a `lstat` (výchozí oba pravda). Podle přepínačů nahradí `os.stat` a `os.lstat` vnořenými funkcemi [`_nepristupne._stat`](#symbol-0f5b062d9ecd0652) a [`_nepristupne._lstat`](#symbol-5433939f734e2550); výstup žádný. Docstring: pro dané cesty `PermissionError` (EACCES). Podle výskytu jména ve zdroji ji používá 8 z 12 případů modulu (č. 1, 2, 3, 4, 5, 6, 9, 12).

<a id="symbol-0f5b062d9ecd0652"></a>
#### `_nepristupne._stat`

**ID:** `SYMBOL-0f5b062d9ecd0652` · **Umístění:** `81–84` · **Role:** pomocná definice · **Vlastník:** [`_nepristupne`](#symbol-9d225d26d49c58f6)

Vnořená náhrada `os.stat`: pro řetězec, bajty nebo `PathLike` shodné s cílovou cestou vyhodí `PermissionError` (13), jinak volá původní `os.stat`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_nepristupne`) na ř. 86.

<a id="symbol-5433939f734e2550"></a>
#### `_nepristupne._lstat`

**ID:** `SYMBOL-5433939f734e2550` · **Umístění:** `90–93` · **Role:** pomocná definice · **Vlastník:** [`_nepristupne`](#symbol-9d225d26d49c58f6)

Vnořená náhrada `os.lstat`: pro řetězec, bajty nebo `PathLike` shodné s cílovou cestou vyhodí `PermissionError` (13), jinak volá původní `os.lstat`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_nepristupne`) na ř. 95.

<a id="symbol-eb1360d1507797f8"></a>
#### `up`

**ID:** `SYMBOL-eb1360d1507797f8` · **Umístění:** `99–105` · **Role:** pomocná definice

Fixture (dekorátor `@pytest.fixture` na ř. 98). Vstupy `tmp_path` a `monkeypatch`. Založí `uploads/4242/medical_docs`, soubory `foto.jpg` a `medical_docs/zprava.pdf`, nastaví `settings.upload_dir` služby na `uploads` a vrátí cestu. Jménem ji žádá 10 z 12 případů modulu (č. 1, 2, 3, 5, 6, 7, 8, 9, 10, 11).

<a id="symbol-d4b2712dd9604e89"></a>
#### `_souboru`

**ID:** `SYMBOL-d4b2712dd9604e89` · **Umístění:** `108–109` · **Role:** pomocná definice

Vstup: adresář uploadů. Vrátí počet souborů ve stromu adresáře uživatele `UID` (`os.walk`). Podle výskytu jména ve zdroji ji používá 4 z 12 případů modulu (č. 1, 2, 6, 9).

<a id="symbol-3c0dd479642ec047"></a>
#### `spion`

**ID:** `SYMBOL-3c0dd479642ec047` · **Umístění:** `113–116` · **Role:** pomocná definice

Fixture (dekorátor `@pytest.fixture` na ř. 112). Vstup `monkeypatch`. Nahradí `logger` služby novou atrapou [`_SpionLogu`](#symbol-1626f83bc2cabac1) a vrátí ji. Jménem ji žádá 10 z 12 případů modulu (č. 1, 2, 3, 5, 6, 7, 9, 10, 11, 12).

<a id="symbol-834cb317ba69ab36"></a>
#### `_znacka`

**ID:** `SYMBOL-834cb317ba69ab36` · **Umístění:** `214–220` · **Role:** pomocná definice

Vstupy: adresář uploadů a stáří (výchozí 2 dny). Založí `.trash`, zapíše prázdnou značku s číslem `UID`, razítkem času posunutým o stáří a příponou `.odlozeno` a vrátí její cestu. Podle výskytu jména ve zdroji ji používá 5 z 12 případů modulu (č. 5, 6, 7, 9, 10).

<a id="symbol-c0e47b009a325d0e"></a>
#### `test_d2_koren_kose_nejde_vypsat._listdir`

**ID:** `SYMBOL-c0e47b009a325d0e` · **Umístění:** `286–289` · **Role:** pomocná definice · **Vlastník:** [případ 10 `test_d2_koren_kose_nejde_vypsat`](#symbol-cd797aec5be7bd63)

Vnořená náhrada `os.listdir` v případu 10: pro kořen koše vyhodí `PermissionError`, jinak volá původní `os.listdir`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 291.

## Modul 10: `test_backend_version_2026_09_02.py`

**Zdroj:** `backend/tests/test_backend_version_2026_09_02.py`

Serverový modul pojistky verzí (2. 9. 2026, doplněný 8. 9. 2026) hlídá, že konstanty `build_info` souhlasí s changelogy: [`BACKEND_VERSION`](../provoz/verze-a-ignorovani.md#symbol-ae12f34d5dc7ec17) s prvním vydáním v `docs/changelog/CHANGELOG-BACKEND.md` a [`LATEST_APP_VERSION`](../provoz/verze-a-ignorovani.md#symbol-12fc5e23633add4e) s prvním vydaným APK v `docs/changelog/CHANGELOG-APK.md`. Dále hlídá, že veřejné `GET /api/health` ([`readiness`](../backend/zivotni-cyklus.md#symbol-eba749f120cd84d0)) nedostane verzi backendu přes `FastAPI(version=...)`. Oba případy proti changelogům (s pomocníkem `_newest_changelog_version`) jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód; veřejný soubor čte jen text `backend/main.py` a z aplikace importuje jen `BACKEND_VERSION` z `build_info`. Případy jsou synchronní a nemají argumenty. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá; zda tam jsou autouse fixture, se nečetlo (modul patří do dávky W2-01). Konkrétní hodnoty verzí ani obsah changelogů se v tomto balíku nečetly. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`). Karty kontrol, které commit `700456a50` přesunul do soukromé části testu mimo veřejný kód, zůstávají kvůli stabilním odkazům bez podrobností.

### Dohledatelné test cases

<a id="symbol-20ac4f4ac26f3048"></a>
#### 1. `BACKEND_VERSION` má tvar tří čísel oddělených tečkou

**ID:** `SYMBOL-20ac4f4ac26f3048` · **Funkce:** `36–40` · **Původní název:** `test_backend_version_is_plain_semver`

**Příprava:** Konstanta [`BACKEND_VERSION`](../provoz/verze-a-ignorovani.md#symbol-ae12f34d5dc7ec17).

**Požadovaný assert contract:** Hodnota odpovídá výrazu `^\d+\.\d+\.\d+$`.

**Meze:** Docstring: žádný hash, `-dev` ani `+build`; to plyne z výrazu. Vazba: bez CALC karty (případ kontroluje verze a zdrojový text, ne výpočet).

<a id="symbol-8be44baffe9c741f"></a>
#### 2. Přesunuto do soukromé části testu

**ID:** `SYMBOL-8be44baffe9c741f` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_backend_version_matches_newest_changelog_entry`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_backend_version_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-a0ee451c00084b8c"></a>
#### 3. Přesunuto do soukromé části testu

**ID:** `SYMBOL-a0ee451c00084b8c` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `test_latest_app_version_matches_newest_apk_release`

Tato kontrola je od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_backend_version_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

<a id="symbol-c3e8d9dec9e65e93"></a>
#### 4. `backend/main.py` má právě jedno `FastAPI(version=...)` a jeho hodnota je konstanta `1.0.0`

**ID:** `SYMBOL-c3e8d9dec9e65e93` · **Funkce:** `43–74` · **Původní název:** `test_public_health_endpoint_does_not_leak_backend_version`

**Příprava:** Text `backend/main.py` parsovaný modulem `ast`, bez importu aplikace.

**Požadovaný assert contract:** V souboru je právě jedno volání `FastAPI` s argumentem `version` a jeho hodnota je konstanta `1.0.0`.

**Meze:** Docstring uvádí, že [`readiness`](../backend/zivotni-cyklus.md#symbol-eba749f120cd84d0) (`GET /api/health`) je neautentizovaný a veřejný přes nginx a verze jde ven jen za `X-API-Key` a admin identitou. Test ověřuje jen argument `version`, ne obsah odpovědi. Vazba: bez CALC karty (případ kontroluje verze a zdrojový text, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-backend-version-2026-09-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_backend_version_2026_09_02.py` · **Umístění:** `1–79` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring vysvětluje původ pojistky (rozjeté verze mobilu, příručka 40) a uvádí, že soubor nesahá na DB, síť ani `main` a čte dva soubory. Veřejný soubor čte jen `backend/main.py` (bez importu); dva případy proti changelogům jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Importuje `BACKEND_VERSION` z `build_info`. Konstanty `_REPO_ROOT` a `_SEMVER` nemají vlastní identitu. Nemá `pytestmark` ani asynchronní případy. Konec souboru tvoří komentáře „EOF buffer“.

<a id="symbol-8aef2e4b236fc53d"></a>
#### `_newest_changelog_version`

**ID:** `SYMBOL-8aef2e4b236fc53d` · **Stav:** přesunuto mimo veřejný kód (19. 11. 2026) · **Původní název:** `_newest_changelog_version`

Tato pomocná definice patří ke kontrolám, které jsou od commitu `700456a50` (19. 11. 2026) v soukromé části testu mimo veřejný kód. Veřejný soubor `backend/tests/test_backend_version_2026_09_02.py` ji už neobsahuje; karta zůstává kvůli stabilním odkazům a podrobnosti se na ní neuvádějí.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce a třídy mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka. Vnořená lambda není samostatný test case; má původní ID a vlastníka s vlastní kotvou na této stránce, vlastníkem je nejbližší obalující identita.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-54195586591b170d"></a>`SYMBOL-54195586591b170d` · 170 | `test_a2_cele_smazani_uctu_hlasi_ceka_a_planuje.lambda#1`, náhrada `cesta_deniku` | [případ 9.4 `test_a2_cele_smazani_uctu_hlasi_ceka_a_planuje`](#symbol-e78a6305f8ece58b) | Vrátí cestu `denik.jsonl` v `tmp_path`. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy a docstringy jako „nikdy“, „vše“, „beze změny“ nebo „idempotentní“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Několik případů ověřuje produkční kód jen textovou přítomností výrazu ve zdroji routeru, služby nebo `main.py`, ne jeho během; meze to uvádějí. Chyby práv souborů, klient a session Oura, služby a logger jsou v řadě případů atrapy. Tvrzení o produkčním chování (prahy, konstanty, texty, fixture, changelogy) se zde nově nečetla a vedou na přijaté reference nebo jsou výslovně označená jako nečtená.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. Přiřazení všech 141 existujících identit k případům, pomocným definicím, registraci a vnořené lambdě zachovává doprovodná evidence modulů. Nové symboly mimo zmrazený inventář se do C1 nepočítají. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, prohlížeč, fixture `backend/tests/conftest.py`, JSON fixture IOB, changelogy, proměnné prostředí ani zařízení. Produkční moduly routerů, služeb, repozitářů, `build_info` a `main.py` a hodnoty jejich konstant se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
