# Testy alarmů a CGM: priorita a porovnání zdrojů, texty reportu a Dexcom poller

**Vlastník oblasti:** vývoj / testy výběru CGM pro alarm, porovnání zdrojů, textů reportu a serverového Dexcom polleru.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Moduly `test_d6_7_wellness_upozorneni_2026_10_05.py`, `test_d7_3_hypo_lecba_2026_10_06.py`, `test_d7_5_heatmapy_glykemie_2026_10_06.py` a `test_d8_3_nocni_hypo_zatez_pasma_2026_10_06.py` jsou dorovnané na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_cgm_source_comparison_2026_08.py` | `1317903c663de682969fb112b9337d222ab4e48aa4b957b5542307260b94fb92` | 376 |
| `backend/tests/test_cgm_source_priority.py` | `827acf97aadbf30b96296bbf6db28ae21ab44d6e9b93223f0e15c2a6ce763d98` | 302 |
| `backend/tests/test_d6_7_wellness_upozorneni_2026_10_05.py` | `6ead7e74acaad37eacd48e052ca02596f74e3e7b0ae45ecf95735e2cad450118` | 157 |
| `backend/tests/test_d7_3_hypo_lecba_2026_10_06.py` | `4af1008d484bb52103d7b5587183add010165623f584b9c696fd933296f86301` | 337 |
| `backend/tests/test_d7_5_heatmapy_glykemie_2026_10_06.py` | `450f820b9b34802f972bc4dee95ad7ed482c65cfcf196ba4ffc21779b572e9aa` | 172 |
| `backend/tests/test_d8_3_nocni_hypo_zatez_pasma_2026_10_06.py` | `cc7c74cdf076840eca56d0c61c387fba538477c2b5587c63aef12eba7ec614ca` | 235 |
| `backend/tests/test_dexcom_504_je_prechodna_chyba_2026_09_19.py` | `97c0917256577fc1477dadcd5c5aab6a749c9d527448e7628cbc2d15f3e9f05d` | 243 |
| `backend/tests/test_dexcom_poller_resilience_2026_08.py` | `29e696334ff82dd13d832703e5184627ca235882999c457fc2e952b28caa0a77` | 114 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Vstupy, čas a pokrytí CGM](../../medicina/cgm-a-cas.md) · [Porovnání CGM](../../medicina/porovnani-cgm.md) · [CGM zdroje a priorita](../backend/cgm-zdroje.md) · [Porovnání zdrojů v kódu](../backend/cgm-porovnani.md) · [Barvy a prahy reportu](../../medicina/report-prahy.md) · [Dexcom Share](../backend/dexcom-share-provider.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md)

Osm serverových testových modulů pokrývá porovnání dvou souběžných CGM zdrojů, prioritu zdroje pro aktuální hodnotu a pro alarm, texty a barvy HTML reportu (Wellness, hypoglykémie a léčba, heatmapy, noční hypoglykémie a pásma) a odolnost serverového Dexcom polleru (přechodné chyby, čtení z budoucnosti). Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 186 evidovaných identit: 117 terminálních test cases, 52 vlastních pomocných definic (včetně šesti testových tříd a čtyř fixture), 8 registračních kořenů (každý modul jako celek) a 9 vnořených funkcí. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (v textech šablony `mmol/L`), čas v minutách, hodinách nebo dnech podle testu, podíly v %, aktivní inzulin v U. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (výběr hodnoty pro alarm, dodávka dat serverovým pollerem) stránka jen popisuje; prahy čerstvosti, rozporu, barev ani pásem nehodnotí.

- [CALC-ALARM](../../medicina/alarmy.md) a [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md) — výběr aktuální hodnoty a hodnoty pro alarm; vazba na alarm je jen tematická, testy neověřují doručení alarmu.
- [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md) — porovnání dvou souběžných CGM zdrojů.
- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md) a [CALC-BANDS](../../medicina/statistiky.md) — Wellness, barvy a meze reportu, pásma hypo a hyperglykémie.
- [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md), [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md), [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md), [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md), [CALC-REPORT-TAR-CLUSTERS](../../technika/report-heatmap-aktivita.md), [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md) a [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md) — dotčené sekce reportu.
- [CALC-DEXCOM-NORMALIZATION-GUARDS](../../technika/dexcom-share-provider.md) a [CALC-DEXCOM-EPOCH-IDENTITY](../../technika/dexcom-share-provider.md) — normalizace čtení Dexcom a idempotenční klíč.

Případy, které kontrolují jen text zdroje, katalog textů, jazyk reportu nebo klasifikaci chyb Dexcom, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy v testech uvádějí, z jakých situací a rozhodnutí očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `test_cgm_source_comparison_2026_08.py`

**Zdroj:** `backend/tests/test_cgm_source_comparison_2026_08.py`

Serverový modul ověřuje porovnání dvou CGM zdrojů, které běžely současně (sekce reportu D4). Proudy čtení skládají helpery `_stream`, `_libre` a `_dexcom` od pevného `T0` = 20. 8. 2026 6:00 UTC; glykémie je v mmol/l, čas v minutách a hodinách od `T0`. Většina případů volá čistou funkci [`compare_rows`](../backend/cgm-porovnani.md#symbol-ad26e2cb1d710f06) nad objekty `_Row`. Čtyři asynchronní případy (19–22) volají [`build_cgm_source_comparison`](../backend/cgm-porovnani.md#symbol-37f5bbb25f5a03a4) nad in-memory SQLite přes helpery `_sqlite_session`, `_insert` a `_close`. ID zdrojů `LIBRE` a `DEXCOM` modul čte z registru při importu. Prahy rozporu stránka uvádí jen tak, jak je test předpokládá, a nehodnotí je. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-6e3b8a2bfaa7c67f"></a>
#### 1. Jediný zdroj sekci nezobrazí

**ID:** `SYMBOL-6e3b8a2bfaa7c67f` · **Funkce:** `81–84` · **Původní název:** `test_jediny_zdroj_sekci_nezobrazi`

**Příprava:** Proud `_libre()`: 8 h po 1 min.

**Požadovaný assert contract:** [`compare_rows`](../backend/cgm-porovnani.md#symbol-ad26e2cb1d710f06) vrací `available is False` a `reason == "single_source"`.

**Meze:** Jen zdroj Libre; jiný jediný zdroj netestuje. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-a77dc85bc9c3e079"></a>
#### 2. Ruční glukometr ani mock nejsou druhý senzor

**ID:** `SYMBOL-a77dc85bc9c3e079` · **Funkce:** `87–95` · **Původní název:** `test_manual_a_mock_nejsou_senzory`

**Příprava:** `_libre(hours=4)` a k tomu 8 řádků `manual` 6,5 mmol/l po 30 min a 48 řádků `mock` 6,5 mmol/l po 5 min od `T0`.

**Požadovaný assert contract:** `available is False`, `reason == "single_source"` a seznam `sources` obsahuje jen `LIBRE`.

**Meze:** Jak služba ruční a mock řádky vyřadí, test nedokládá; kontroluje jen výsledek. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-271e42b4615bc751"></a>
#### 3. Přechod bez souběhu nevyrobí porovnání

**ID:** `SYMBOL-271e42b4615bc751` · **Funkce:** `98–103` · **Původní název:** `test_prechod_bez_soubehu_nevyrobi_porovnani`

**Příprava:** `_libre(hours=6)` od `T0` a `_dexcom(hours=6)` od `T0` + 7 h; proudy se nepřekrývají.

**Požadovaný assert contract:** `available is False` a `reason == "not_enough_pairs"`.

**Meze:** Čistá funkce zde vrací jiný důvod než databázová vrstva v případu 21 (`no_overlap`); stránka rozdíl jen zaznamenává. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-ab7c25bacc3a17c7"></a>
#### 4. Souběh dvou senzorů spočítá průměrný rozdíl a rozptyl

**ID:** `SYMBOL-ab7c25bacc3a17c7` · **Funkce:** `108–120` · **Původní název:** `test_soubeh_dvou_senzoru_spocita_bias_a_rozptyl`

**Příprava:** `_libre(hours=8)` a `_dexcom(hours=8, offset=-1.0)`: Dexcom čte o 1,0 mmol/l níž.

**Požadovaný assert contract:** `available is True`; první dvojice má `a` = `LIBRE`, `b` = `DEXCOM`, `mean_diff` ≈ 1,0 mmol/l (±0,1), `sd_diff` pod 0,15 mmol/l a `discordant == 0`.

**Meze:** Komentáře: kladné znaménko znamená, že zdroj A čte výš, a 1,0 mmol/l je pod podlahou rozporu 1,7. Podlahu test nečte; nula rozporů je jen očekávaná hodnota testu. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-04e3aafdb0ee1a1d"></a>
#### 5. Pokrytí a kadence po zdrojích

**ID:** `SYMBOL-04e3aafdb0ee1a1d` · **Funkce:** `123–130` · **Původní název:** `test_pokryti_per_zdroj`

**Příprava:** `_libre(hours=8)` a `_dexcom(hours=8)` bez posunu.

**Požadovaný assert contract:** Souhrn `sources` má pro `LIBRE` 480 čtení (8 × 60) a pro `DEXCOM` 96 (8 × 12); `readings_per_day` ≈ 1 440 a 288 s relativní tolerancí 2 %.

**Meze:** Komentář: kadence je odvozená z dat. Vzorec kadence služby test nečte. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-a966cf0b1b7b7511"></a>
#### 6. Počet dvojic odpovídá řidšímu zdroji

**ID:** `SYMBOL-a966cf0b1b7b7511` · **Funkce:** `133–144` · **Původní název:** `test_pocet_dvojic_odpovida_ridsimu_zdroji`

**Příprava:** Stejná data jako případ 5.

**Požadovaný assert contract:** První dvojice má `anchor_source_id == DEXCOM`, `dense_source_id == LIBRE` a `n_pairs` od 94 do 96 včetně (8 × 12 − 2 až 8 × 12).

**Meze:** Docstring tvrdí, že kotvení na hustším Libre by dalo asi 2 900 dvojic s každým bodem Dexcomu použitým 5×. V datech testu (8 h) má Libre 480 bodů a 96 bodů Dexcomu × 5 je 480, ne 2 900. Platí kód: test požaduje jen rozmezí 94 až 96 dvojic. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-247bd3825bf4abcc"></a>
#### 7. Žádný bod hustšího zdroje dvakrát

**ID:** `SYMBOL-247bd3825bf4abcc` · **Funkce:** `147–153` · **Původní název:** `test_zadny_bod_hustsiho_zdroje_dvakrat`

**Příprava:** 20 kotev po 5 min od `T0` a 20 hustých bodů posunutých o 10 s, vše 7,0 mmol/l; přímé volání [`_pair_nearest`](../backend/cgm-porovnani.md#symbol-925a2618f29cd5a4).

**Požadovaný assert contract:** Vznikne právě 20 dvojic a časový rozdíl dvojice (`m[3]`, s) je u všech nejvýš `csc.PAIR_WINDOW` v sekundách.

**Meze:** Že se žádný hustý bod nepoužil dvakrát, test dokládá jen počtem 20 dvojic při 20 hustých bodech; identitu partnerů nekontroluje. Hodnotu `PAIR_WINDOW` nečte. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-083a06b19bb18884"></a>
#### 8. Kotvy bez partnera v okně se nespárují

**ID:** `SYMBOL-083a06b19bb18884` · **Funkce:** `156–162` · **Původní název:** `test_dvojice_mimo_okno_se_neparuji`

**Příprava:** 60 kotev po 5 min a 20 hustých bodů po 15 min od `T0`, vše 7,0 mmol/l; přímé volání `_pair_nearest`.

**Požadovaný assert contract:** Počet dvojic je větší než 0 a menší než 60 a časové rozdíly dvojic jsou nejvýš `PAIR_WINDOW`.

**Meze:** Docstring uvádí okno ±2,5 min; test hodnotu nečte a přesný počet dvojic nepožaduje. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-c62e7ca7179ab3b6"></a>
#### 9. Práh rozporu je převzatý z priority zdrojů

**ID:** `SYMBOL-c62e7ca7179ab3b6` · **Funkce:** `167–174` · **Původní název:** `test_prah_je_prevzaty_z_cgm_source_priority`

**Příprava:** Bez dat; konstanty `csp.DISCREPANCY_FLOOR_MMOL` a `csp.DISCREPANCY_RELATIVE`.

**Požadovaný assert contract:** [`discordance_threshold`](../backend/cgm-porovnani.md#symbol-13528b69caf99a14) pro 5,0 mmol/l se rovná `max(DISCREPANCY_FLOOR_MMOL, DISCREPANCY_RELATIVE * 5.0)`, pro 4,0 mmol/l se rovná podlaze a pro 16,0 mmol/l je ≈ 2,4 mmol/l.

**Meze:** Golden 2,4 mmol/l odpovídá relativní části 0,15 × 16,0; jinak test hodnoty konstant nečte. Komentář o převaze relativní části nad asi 11,3 mmol/l test neověřuje. Prahy stránka nehodnotí. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-50189af6f3b5af41"></a>
#### 10. Modul porovnání nemá vlastní číslo prahu

**ID:** `SYMBOL-50189af6f3b5af41` · **Funkce:** `177–182` · **Původní název:** `test_modul_nema_vlastni_cislo_prahu`

**Příprava:** `inspect.getsource(csc)`; text za druhým výskytem trojitých uvozovek (bez docstringu modulu).

**Požadovaný assert contract:** Zbytek zdroje neobsahuje podřetězce `1.7` ani `0.15`.

**Meze:** Textová kontrola zdroje; jiný zápis stejného čísla by neodhalila. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a14c3341abba54e6"></a>
#### 11. Rozdíl nad podlahou je rozpor u všech dvojic

**ID:** `SYMBOL-a14c3341abba54e6` · **Funkce:** `185–191` · **Původní název:** `test_rozpor_se_pocita_podle_prahu`

**Příprava:** `_libre(hours=6)` a `_dexcom(hours=6, offset=-2.5)`.

**Požadovaný assert contract:** `discordant == n_pairs`, `discordant_pct == 100.0` a `mean_diff` ≈ 2,5 mmol/l (±0,1).

**Meze:** Podlahu 1,7 mmol/l uvádí jen docstring. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-b3c47a3ecc0263b6"></a>
#### 12. Běžný rozdíl není rozpor

**ID:** `SYMBOL-b3c47a3ecc0263b6` · **Funkce:** `194–198` · **Původní název:** `test_bezny_rozdil_neni_rozpor`

**Příprava:** Smyčka přes posuny −0,5, −1,0 a −1,5 mmol/l, pro každý 6 h dat.

**Požadovaný assert contract:** U každého posunu má první dvojice `discordant_pct == 0.0`.

**Meze:** Docstring nazývá rozdíl 0,5–1,5 mmol/l normálním provozem dvou CGM; stránka to nehodnotí. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-daaebdb77eb5d338"></a>
#### 13. Neshoda v hypoglykémii bez rozporu

**ID:** `SYMBOL-daaebdb77eb5d338` · **Funkce:** `201–209` · **Původní název:** `test_neshoda_v_hypoglykemii`

**Příprava:** Konstantní proudy přes `_stream`: Libre 4,2 mmol/l po 1 min a Dexcom 3,5 mmol/l po 5 min, 4 h; hodnoty dodávají dvě vnořené lambdy.

**Požadovaný assert contract:** `hypo_disagreement == n_pairs`, `hypo_disagreement_pct == 100.0` a `discordant == 0`.

**Meze:** Hranici 3,9 mmol/l uvádí jen docstring; komentář: rozdíl 0,7 mmol/l je pod podlahou. Klinický význam stránka nehodnotí. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-183be7dc5ffc56d1"></a>
#### 14. Filtr kvality deleguje na sdílenou výluku

**ID:** `SYMBOL-183be7dc5ffc56d1` · **Funkce:** `214–220` · **Původní název:** `test_filtr_kvality_deleguje_na_stejny_zdroj_pravdy`

**Příprava:** Zdrojový text funkce [`_base_filters`](../backend/cgm-porovnani.md#symbol-240c045c7f1d0189) přes `inspect.getsource`.

**Požadovaný assert contract:** Text obsahuje `stats_exclusion_clause`, `is_calibration` a `is_deleted`.

**Meze:** Textová kontrola, ne vybrané řádky. Tvrzení docstringu o `export_report.cgm_quality_clause()` test neověřuje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-cf8c2e1cec9f8e74"></a>
#### 15. Zdrojový predikát segmentu se záměrně nepoužívá

**ID:** `SYMBOL-cf8c2e1cec9f8e74` · **Funkce:** `223–235` · **Původní název:** `test_zdrojovy_predikat_se_zamerne_nepouziva`

**Příprava:** Zdrojový text modulu `csc` a funkce `_base_filters`.

**Požadovaný assert contract:** Text modulu neobsahuje `from routers` ani `import routers` a text `_base_filters` neobsahuje `GlucoseReading.source ==`.

**Meze:** Textová kontrola; jiné omezení na jeden zdroj by neodhalila. Docstring uvádí i ochranu proti cyklickému importu. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7cb8cf1d64e0dcd6"></a>
#### 16. Seznam senzorových zdrojů z registru

**ID:** `SYMBOL-7cb8cf1d64e0dcd6` · **Funkce:** `238–241` · **Původní název:** `test_seznam_senzorovych_zdroju_z_registru`

**Příprava:** Bez dat.

**Požadovaný assert contract:** [`sensor_source_values`](../backend/cgm-porovnani.md#symbol-8dd46febcb8ef447) obsahuje `libre_api` i `dexcom_share` a neobsahuje `manual` ani `mock`.

**Meze:** Další hodnoty nekontroluje. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-e351377c79c98877"></a>
#### 17. Rozbitá data nespadnou

**ID:** `SYMBOL-e351377c79c98877` · **Funkce:** `246–254` · **Původní název:** `test_rozbita_data_nespadnou`

**Příprava:** Čtyři řádky `_Row`: bez času, bez hodnoty, bez zdroje a Dexcom s hodnotou v podobě řetězce `nesmysl`.

**Požadovaný assert contract:** `compare_rows` nevyhodí výjimku a vrátí `available is False`.

**Meze:** Důvod (`reason`) nekontroluje. Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-2d758e741a88a198"></a>
#### 18. Časové razítko bez zóny nespadne

**ID:** `SYMBOL-2d758e741a88a198` · **Funkce:** `257–263` · **Původní název:** `test_naivni_razitko_se_bere_jako_utc`

**Příprava:** 60 řádků Libre po 1 min a 12 řádků Dexcom po 5 min od 20. 8. 2026 6:00 bez časové zóny, vše 7,0 mmol/l.

**Požadovaný assert contract:** `compare_rows` nevyhodí výjimku a vrátí `available is False`.

**Meze:** Název mluví o převodu na UTC; test převod neověřuje, kontroluje jen, že výpočet nespadl (komentář: málo dvojic). Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-ee74cac81c11c8cf"></a>
#### 19. Databázový souběh vrátí porovnání

**ID:** `SYMBOL-ee74cac81c11c8cf` · **Funkce:** `316–325` · **Dekorátor:** ř. 315 · **Původní název:** `test_db_soubeh_vrati_porovnani`

**Příprava:** Asynchronní případ. `_sqlite_session`, pak `_insert` s `_libre(hours=12)` a `_dexcom(hours=12, offset=-1.0)`; v `finally` `_close`.

**Požadovaný assert contract:** [`build_cgm_source_comparison`](../backend/cgm-porovnani.md#symbol-37f5bbb25f5a03a4) pro uživatele 1 a okno `WINDOW` vrací `available is True`, množinu zdrojů z `LIBRE` a `DEXCOM` a `mean_diff` první dvojice ≈ 1,0 mmol/l (±0,1).

**Meze:** In-memory SQLite, ne PostgreSQL. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-277ecd0684fb8cec"></a>
#### 20. Jediný zdroj v databázi skončí na agregačním dotazu

**ID:** `SYMBOL-277ecd0684fb8cec` · **Funkce:** `329–337` · **Dekorátor:** ř. 328 · **Původní název:** `test_db_jediny_zdroj_skonci_na_agregacnim_dotazu`

**Příprava:** Asynchronní případ; v databázi jen `_libre(hours=12)`.

**Požadovaný assert contract:** Výsledek je přesně `{"available": False, "reason": "single_source"}`.

**Meze:** Docstring: nesmí se přenést ani jeden řádek. Dotazy ani přenesené řádky test nesleduje, kontroluje jen výsledek. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-af293948a3370afe"></a>
#### 21. Přechod mezi senzory v databázi není souběh

**ID:** `SYMBOL-af293948a3370afe` · **Funkce:** `341–350` · **Dekorátor:** ř. 340 · **Původní název:** `test_db_prechod_mezi_senzory_neni_soubeh`

**Příprava:** Asynchronní případ; `_libre(hours=10)` od `T0` a `_dexcom(hours=10)` od `T0` + 1 den.

**Požadovaný assert contract:** Výsledek je přesně `{"available": False, "reason": "no_overlap"}`.

**Meze:** Čistá funkce u přechodu vrací `not_enough_pairs` (případ 3). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

<a id="symbol-30e2953a06e8d931"></a>
#### 22. Smazané a kalibrační hodnoty se nepočítají

**ID:** `SYMBOL-30e2953a06e8d931` · **Funkce:** `354–376` · **Dekorátor:** ř. 353 · **Původní název:** `test_db_soft_delete_a_kalibrace_se_nepocitaji`

**Příprava:** Asynchronní případ; souběh 12 h bez posunu a k tomu dva řádky Dexcom 30,0 mmol/l: v `T0` + 3 min smazaný a v `T0` + 4 min kalibrační.

**Požadovaný assert contract:** `max_abs_diff` první dvojice je pod 1,0 mmol/l.

**Meze:** Komentář: hodnota 30 mmol/l by jinak zvýšila maximální rozdíl. Test nerozlišuje, která z obou výluk zapůsobila; kontroluje jen společný účinek. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-CGM-COMPARISON](../../medicina/porovnani-cgm.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-source-comparison-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_source_comparison_2026_08.py` · **Umístění:** `1–376` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (D4, srpen 2026): sekce porovnání se nezobrazí, když běžel jen jeden senzor nebo se dva jen vystřídaly; párování „nejbližší soused, kotva = řidší zdroj“ nepoužije žádné měření dvakrát; práh „rozpor“ se přebírá ze `services/cgm_source_priority.py`; počítá se jen ze senzorových hodnot po kontrole kvality. Před importem služeb nastaví `os.environ.setdefault` tři proměnné prostředí na testovací hodnoty (hodnoty se neopisují). Importuje `services.cgm_source_comparison` jako `csc` a `services.cgm_source_priority` jako `csp`; uvnitř funkcí ještě SQLAlchemy async, `models.base`, `models.glucose_reading`, `models.user` a `uuid`. Modulové konstanty: `T0`, `LIBRE` a `DEXCOM` (výsledek `csc.csp.source_id_for_reading` pro `libre_api` a `dexcom_share` při importu) a `WINDOW` (`T0` − 1 den až `T0` + 2 dny). Nemá `pytestmark`; čtyři asynchronní případy mají dekorátor `@pytest.mark.asyncio` a `backend/pytest.ini` nastavuje `asyncio_mode = auto`. Komentář ř. 266–271 popisuje vlastnost SQLite (výchozí hodnota `false` jako řetězec), kvůli které `_insert` nastavuje příznaky kalibrace a smazání výslovně. Příkaz s `--noconftest` v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-921e0568bc399b6f"></a>
#### `setup_schema`

**ID:** `SYMBOL-921e0568bc399b6f` · **Umístění:** `32–34` · **Dekorátor:** ř. 31 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py`, aby modul nepotřeboval PostgreSQL. Pytest ji použije podle jména; žádný případ ji nevolá.

<a id="symbol-80d4821e038f4b2f"></a>
#### `_Row`

**ID:** `SYMBOL-80d4821e038f4b2f` · **Umístění:** `45–53` · **Role:** pomocná definice

Třída se `__slots__` pro čas, hodnotu a zdroj; docstring: minimum, které `compare_rows` od řádku potřebuje (jako řádek SQLAlchemy). Podle výskytu jména ve zdroji ho používá 3 z 22 případů modulu (č. 2, 17, 18); dále helpery [`_stream`](#symbol-6d11f9e8c40af011).

<a id="symbol-ecc891ba01a3479f"></a>
#### `_Row.__init__`

**ID:** `SYMBOL-ecc891ba01a3479f` · **Umístění:** `50–53` · **Role:** pomocná definice · **Vlastník:** [`_Row`](#symbol-80d4821e038f4b2f)

Uloží `timestamp`, `value` a `source` beze změny a bez kontroly typu; případ 17 tak předává i `None` a řetězec.

<a id="symbol-6d11f9e8c40af011"></a>
#### `_stream`

**ID:** `SYMBOL-6d11f9e8c40af011` · **Umístění:** `56–63` · **Role:** pomocná definice

Vstupy: zdroj a klíčová `minutes_step` (min), `hours` (h), `value_fn` a `start` (výchozí `T0`). Vytvoří `int(hours * 60 / minutes_step)` řádků `_Row` s časem `start` + i × krok a hodnotou `value_fn(i)` v mmol/l. Bez účinků. Podle výskytu jména ve zdroji ho používá 1 z 22 případů modulu (č. 13); dále helpery [`_dexcom`](#symbol-bcbbb27fc6713c23), [`_libre`](#symbol-2a72471b4ddccdb8).

<a id="symbol-2a72471b4ddccdb8"></a>
#### `_libre`

**ID:** `SYMBOL-2a72471b4ddccdb8` · **Umístění:** `66–70` · **Role:** pomocná definice

Vstupy `hours` (výchozí 8), `offset` (mmol/l, výchozí 0,0) a `start`. Vrátí proud `libre_api` po 1 min s hodnotou 7,0 + offset + 0,5 × ((i mod 120) / 120) mmol/l z vnořené lambdy. Komentář mluví o „hladkém sinu kolem 7 mmol/L“; kód ale dává pilovitý průběh, který v každém 120minutovém cyklu lineárně stoupá od 7,0 + offset těsně pod 7,5 + offset a pak skočí zpět. Platí kód. Bez účinků. Podle výskytu jména ve zdroji ho používá 12 z 22 případů modulu (č. 1, 2, 3, 4, 5, 6, 11, 12, 19, 20, 21, 22).

<a id="symbol-bcbbb27fc6713c23"></a>
#### `_dexcom`

**ID:** `SYMBOL-bcbbb27fc6713c23` · **Umístění:** `73–76` · **Role:** pomocná definice

Vstupy jako `_libre`. Vrátí proud `dexcom_share` po 5 min s hodnotou 7,0 + offset + 0,5 × (((i × 5) mod 120) / 120) mmol/l, tedy stejnou křivku jako `_libre` v minutách od začátku, vzorkovanou po 5 min. Bez účinků. Podle výskytu jména ve zdroji ho používá 9 z 22 případů modulu (č. 3, 4, 5, 6, 11, 12, 19, 21, 22).

<a id="symbol-1ad4d1939666f16d"></a>
#### `_sqlite_session`

**ID:** `SYMBOL-1ad4d1939666f16d` · **Umístění:** `273–288` · **Role:** pomocná definice

Asynchronní helper, ne fixture. Uvnitř importuje SQLAlchemy async a modely; vytvoří in-memory engine `sqlite+aiosqlite`, založí jen tabulky `User` a `GlucoseReading`, otevře `AsyncSession`, přidá uživatele s `id=1` a testovacími hodnotami e-mailu, jména a hashe hesla (hodnoty se neopisují) a provede `flush`. Vrátí dvojici (session, engine). Účinek: jen dočasná databáze v paměti. Podle výskytu jména ve zdroji ho používá 4 z 22 případů modulu (č. 19, 20, 21, 22).

<a id="symbol-9f969d697d0d9557"></a>
#### `_close`

**ID:** `SYMBOL-9f969d697d0d9557` · **Umístění:** `291–293` · **Role:** pomocná definice

Asynchronní helper: zavře session a uvolní engine. Podle výskytu jména ve zdroji ho používá 4 z 22 případů modulu (č. 19, 20, 21, 22).

<a id="symbol-bebf82dac0d9c2b1"></a>
#### `_insert`

**ID:** `SYMBOL-bebf82dac0d9c2b1` · **Umístění:** `296–309` · **Role:** pomocná definice

Asynchronní helper: ze zadaných řádků vytvoří `GlucoseReading` uživatele 1 s hodnotou, časem, zdrojem, náhodným idempotenčním klíčem `uuid4` a výslovně `is_calibration=False`, `is_deleted=False` (viz komentář o SQLite) a zapíše je `commit`. Účinek: zápis do dočasné databáze. Podle výskytu jména ve zdroji ho používá 4 z 22 případů modulu (č. 19, 20, 21, 22).

## Modul 2: `test_cgm_source_priority.py`

**Zdroj:** `backend/tests/test_cgm_source_priority.py`

Serverový modul testuje arbitráž „která hodnota je ta aktuální“ mezi CGM zdroji: registr zdrojů, čtení preference, výběr aktuální hodnoty, výběr pro alarm podle prioritního senzoru, statistiku nejnižší hodnoty a hlášení rozporu. Testy jsou metody šesti tříd `Test…`; pytest je sbírá podle `python_classes = Test*` a `python_functions = test_*` v `backend/pytest.ini`. Měření jsou objekty `FakeReading` z helperů `libre` a `dexcom` vůči pevnému `NOW` = 25. 8. 2026 12:00 UTC; stáří je v minutách, glykémie v mmol/l. Alarmovou cestu ([`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b)) stránka jen popisuje; prahy čerstvosti a rozporu nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-47de32aef8a14b41"></a>
#### 1. ID zdrojů pocházejí z registru guardu

**ID:** `SYMBOL-47de32aef8a14b41` · **Funkce:** `51–54` · **Třída:** [`TestRegistry`](#symbol-93528ade08a1756e) · **Původní název:** `TestRegistry.test_source_ids_come_from_guard_registry`

**Příprava:** Bez dat.

**Požadovaný assert contract:** [`known_source_ids`](../backend/cgm-zdroje.md#symbol-7c76d7e4a656f810) obsahuje `libre_linkup` a `dexcom_share`.

**Meze:** Další ID nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-358edbc2641afb81"></a>
#### 2. Nový zdroj se objeví bez zásahu do modulu priority

**ID:** `SYMBOL-358edbc2641afb81` · **Funkce:** `56–72` · **Třída:** [`TestRegistry`](#symbol-93528ade08a1756e) · **Původní název:** `TestRegistry.test_new_source_appears_without_touching_this_module`

**Příprava:** Import `cgm_ingest_guard` uvnitř testu; [`CgmSourceGuard`](../backend/cgm-zdroje.md#symbol-9ae34715d01bce9c) `test_nightscout` s popiskem `Nightscout` a hodnotou zdroje `nightscout_bridge`, zaregistrovaný přes [`register_guard`](../backend/cgm-zdroje.md#symbol-c17ee866b7b1e1b0) s `replace=True`. V `finally` se záznam odebere z `guard._REGISTRY` (účinek na globální registr během testu).

**Požadovaný assert contract:** [`known_source_ids`](../backend/cgm-zdroje.md#symbol-7c76d7e4a656f810) obsahuje `test_nightscout`; [`source_id_for_reading`](../backend/cgm-zdroje.md#symbol-2da24cade9439f8a) pro `nightscout_bridge` vrací `test_nightscout`; [`parse_preference`](../backend/cgm-zdroje.md#symbol-2db601c874e24730) nad preferencí `prefer` se zdrojem `test_nightscout` dá `preferred == "test_nightscout"`.

**Meze:** Že se modul priority neměnil, test dokládá jen tím, že funguje s novým záznamem registru. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-d78a01c45cd7fb9c"></a>
#### 3. Ruční a neznámý zdroj nejsou kandidáti

**ID:** `SYMBOL-d78a01c45cd7fb9c` · **Funkce:** `74–76` · **Třída:** [`TestRegistry`](#symbol-93528ade08a1756e) · **Původní název:** `TestRegistry.test_manual_and_unknown_sources_are_not_candidates`

**Příprava:** `FakeReading` 5,0 mmol/l se zdrojem `manual` a 6,0 mmol/l se zdrojem `??`, oba v `NOW`.

**Požadovaný assert contract:** [`latest_per_source`](../backend/cgm-zdroje.md#symbol-9369ee7e4b74a6df) vrací prázdný seznam.

**Meze:** Jen dva druhy nevhodných zdrojů. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-eb2bc5e3adadda8a"></a>
#### 4. Nesmyslná preference padá na dnešní chování

**ID:** `SYMBOL-eb2bc5e3adadda8a` · **Funkce:** `89–92` · **Dekorátor:** ř. 84 · **Třída:** [`TestParsePreference`](#symbol-976b44bae72297c3) · **Původní název:** `TestParsePreference.test_garbage_falls_back_to_todays_behaviour`

**Příprava:** Parametrizace 8 instancí argumentu `raw`: `None`, prázdný slovník, `cgm` = `None`, `cgm` = řetězec, jen klíč `steps`, neznámý režim, `prefer` bez zdroje a `prefer` s neexistujícím zdrojem.

**Požadovaný assert contract:** [`parse_preference`](../backend/cgm-zdroje.md#symbol-2db601c874e24730) vrací preferenci s pravdivým `is_latest` a `mode == csp.MODE_LATEST`.

**Meze:** Hodnotu `MODE_LATEST` test nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-c12ab89639371481"></a>
#### 5. Platná preference prefer

**ID:** `SYMBOL-c12ab89639371481` · **Funkce:** `94–97` · **Třída:** [`TestParsePreference`](#symbol-976b44bae72297c3) · **Původní název:** `TestParsePreference.test_valid_prefer`

**Příprava:** Slovník `cgm` s režimem `prefer` a zdrojem `dexcom_share`.

**Požadovaný assert contract:** `is_latest` je nepravda a `preferred == "dexcom_share"`.

**Meze:** Jen jeden platný zdroj. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-6d0c3b92449ae813"></a>
#### 6. Klíče wearables preferenci CGM nerozbijí

**ID:** `SYMBOL-6d0c3b92449ae813` · **Funkce:** `99–105` · **Třída:** [`TestParsePreference`](#symbol-976b44bae72297c3) · **Původní název:** `TestParsePreference.test_wearable_keys_are_ignored`

**Příprava:** Mapa s plochými klíči `steps` = `garmin` a `hr` = `oura` a s `cgm` v režimu `prefer` se zdrojem `libre_linkup`.

**Požadovaný assert contract:** `preferred == "libre_linkup"`.

**Meze:** Režim ani `is_latest` nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-877370803632b984"></a>
#### 7. Normalizace payloadu odmítne nesmysl

**ID:** `SYMBOL-877370803632b984` · **Funkce:** `107–114` · **Třída:** [`TestParsePreference`](#symbol-976b44bae72297c3) · **Původní název:** `TestParsePreference.test_normalize_payload_rejects_garbage`

**Příprava:** Pět vstupů pro [`normalize_preference_payload`](../backend/cgm-zdroje.md#symbol-e580d95e147237a0).

**Požadovaný assert contract:** Vrací `None` pro `prefer` bez zdroje, pro režim `x` a pro řetězec `nope`; `{"mode": "latest"}` vrátí beze změny a `prefer` se zdrojem `dexcom_share` vrátí jako stejný slovník.

**Meze:** Neznámý zdroj v režimu `prefer` netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-4d5bbce18fe52edd"></a>
#### 8. Bez nastavení vyhrává nejnovější hodnota

**ID:** `SYMBOL-4d5bbce18fe52edd` · **Funkce:** `122–128` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_default_is_identical_to_todays_behaviour`

**Příprava:** Libre 9,0 mmol/l stáří 0 min a Dexcom 5,0 mmol/l stáří 3 min; bez preference.

**Požadovaný assert contract:** [`select_current`](../backend/cgm-zdroje.md#symbol-1e53d163f3bf59c3) vybere `libre_linkup`, `value == 9.0` a `fell_back` je nepravda.

**Meze:** Shodné časy netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-64b777358cab0464"></a>
#### 9. Preference None znamená nejnovější

**ID:** `SYMBOL-64b777358cab0464` · **Funkce:** `130–132` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_default_when_preference_is_none`

**Příprava:** Dexcom 5,0 mmol/l 0 min a Libre 9,0 mmol/l 4 min; preference výslovně `None`.

**Požadovaný assert contract:** Vybraný zdroj je `dexcom_share`.

**Meze:** Hodnotu výběru nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-dbb53d49ea558394"></a>
#### 10. Preferovaný zdroj vyhraje i se starší hodnotou

**ID:** `SYMBOL-dbb53d49ea558394` · **Funkce:** `134–141` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_preferred_wins_even_with_older_value`

**Příprava:** Libre 9,0 mmol/l 0 min, Dexcom 5,0 mmol/l 4 min; [`CgmSourcePreference`](../backend/cgm-zdroje.md#symbol-ef50f1511d574554) v režimu `MODE_PREFER` se zdrojem `dexcom_share`.

**Požadovaný assert contract:** Vybraný zdroj `dexcom_share`, `value == 5.0` a `fell_back` je nepravda.

**Meze:** Stáří 4 min je pod hranou 15 min z případu 13. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-3365127872b42f1c"></a>
#### 11. Zastaralý preferovaný zdroj ustoupí druhému

**ID:** `SYMBOL-3365127872b42f1c` · **Funkce:** `143–150` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_falls_back_when_preferred_goes_stale`

**Příprava:** Libre 9,0 mmol/l 1 min, Dexcom 5,0 mmol/l 40 min; preference Dexcom.

**Požadovaný assert contract:** Vybraný zdroj `libre_linkup`, `fell_back is True` a `fell_back_from == "dexcom_share"`.

**Meze:** Mezi 15 a 40 min netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-ec76b9ec01c69f64"></a>
#### 12. Preferovaný zdroj bez dat ustoupí

**ID:** `SYMBOL-ec76b9ec01c69f64` · **Funkce:** `152–157` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_falls_back_when_preferred_never_reported`

**Příprava:** Jen Libre 9,0 mmol/l 1 min; preference Dexcom.

**Požadovaný assert contract:** Vybraný zdroj `libre_linkup` a `fell_back is True`.

**Meze:** `fell_back_from` nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-fa187199ed62b886"></a>
#### 13. Preferovaný zdroj na hraně čerstvosti ještě vyhraje

**ID:** `SYMBOL-fa187199ed62b886` · **Funkce:** `159–162` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_preferred_at_the_freshness_edge_still_wins`

**Příprava:** Libre 9,0 mmol/l 0 min, Dexcom 5,0 mmol/l přesně 15 min; preference Dexcom.

**Požadovaný assert contract:** Vybraný zdroj je `dexcom_share`.

**Meze:** Hrana 15 min je v tomto případu jen v datech; hodnotu konstanty čte případ 22. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-fb2f08c58761aa9b"></a>
#### 14. Bez dat není výběr

**ID:** `SYMBOL-fb2f08c58761aa9b` · **Funkce:** `164–166` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_no_data`

**Příprava:** Prázdný seznam, bez preference.

**Požadovaný assert contract:** `chosen is None` a `value is None`.

**Meze:** Jen prázdný vstup. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-881948eb125f1138"></a>
#### 15. Čas bez zóny nespadne

**ID:** `SYMBOL-881948eb125f1138` · **Funkce:** `168–171` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_naive_timestamps_do_not_explode`

**Příprava:** Libre 5,0 mmol/l, jehož času test odebere časovou zónu.

**Požadovaný assert contract:** Výběr nad tímto řádkem má `value == 5.0`.

**Meze:** Jak služba čas bez zóny interpretuje, test nedokládá. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-1a69a6bafe578da9"></a>
#### 16. Souhrn po zdrojích obsahuje i nevybraný zdroj

**ID:** `SYMBOL-1a69a6bafe578da9` · **Funkce:** `173–176` · **Třída:** [`TestSelectCurrent`](#symbol-2b39a4f2eb3e9528) · **Původní název:** `TestSelectCurrent.test_per_source_is_reported_even_when_not_chosen`

**Příprava:** Stejná data jako případ 8.

**Požadovaný assert contract:** Množina `source_id` v `per_source` je přesně `libre_linkup` a `dexcom_share`.

**Meze:** Hodnoty v `per_source` nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-f7cb7b30e1659401"></a>
#### 17. Čerstvý prioritní Dexcom překryje nízkou hodnotu Libre

**ID:** `SYMBOL-f7cb7b30e1659401` · **Funkce:** `187–193` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_priority_dexcom_fresh_hides_libre_hypo`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,5 mmol/l 1 min; `PREFER_DEXCOM`.

**Požadovaný assert contract:** [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) vrátí hodnotu 5,5 se zdrojem `dexcom_share`.

**Meze:** Docstring (modelová situace K3-1) uvádí vědomý důsledek rozhodnutí DK2: alarm GlucoBite v této situaci nepřijde a hlídá aplikace senzoru. Test dokládá jen výběr hodnoty, ne doručení alarmu. Alarmovou cestu stránka popisuje, nehodnotí. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-f0b655f5d4d05b51"></a>
#### 18. Prioritní zdroj mlčí 20 min, alarm jede podle druhého

**ID:** `SYMBOL-f0b655f5d4d05b51` · **Funkce:** `195–200` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_priority_silent_over_15_min_falls_to_other`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,5 mmol/l 20 min; `PREFER_DEXCOM`.

**Požadovaný assert contract:** Výběr pro alarm má hodnotu 3,2 a zdroj `libre_linkup`.

**Meze:** Mezi 15 a 20 min netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-b41a8424725eae76"></a>
#### 19. Jediný senzor vyhraje bez ohledu na prioritu

**ID:** `SYMBOL-b41a8424725eae76` · **Funkce:** `202–204` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_single_sensor_wins_regardless_of_priority`

**Příprava:** Jen Libre 3,2 mmol/l 2 min; `PREFER_DEXCOM`.

**Požadovaný assert contract:** Hodnota výběru pro alarm je 3,2.

**Meze:** Zdroj výběru nekontroluje. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-2c1812b6ed4e1517"></a>
#### 20. Alarm a obrazovka vyberou stejně

**ID:** `SYMBOL-2c1812b6ed4e1517` · **Funkce:** `206–210` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_alarm_and_display_agree`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,0 mmol/l 1 min; `PREFER_DEXCOM`.

**Požadovaný assert contract:** Hodnota z [`select_for_alarm`](../backend/cgm-zdroje.md#symbol-6fd7dfff1802899b) se rovná hodnotě z [`select_current`](../backend/cgm-zdroje.md#symbol-1e53d163f3bf59c3).

**Meze:** Shodu ověřuje jen pro režim `prefer` s čerstvým prioritním zdrojem; režim `latest` netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-3f7872694820c4ee"></a>
#### 21. Nic čerstvého znamená „nevím“

**ID:** `SYMBOL-3f7872694820c4ee` · **Funkce:** `212–215` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_stale_selection_is_unknown_not_a_value`

**Příprava:** Libre 3,0 mmol/l stáří 90 min bez preference; Dexcom 3,0 mmol/l stáří 16 min s `PREFER_DEXCOM`.

**Požadovaný assert contract:** Oba výběry pro alarm jsou `None`.

**Meze:** Docstring odkazuje na DK11 a čerstvost do 15 min; mezi 15 a 16 min netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-78d5cf8eda5138c8"></a>
#### 22. Čerstvost alarmu a preference je stejných 15 min

**ID:** `SYMBOL-78d5cf8eda5138c8` · **Funkce:** `217–218` · **Třída:** [`TestAlarmFollowsPriority`](#symbol-b13841f4f8e58171) · **Původní název:** `TestAlarmFollowsPriority.test_freshness_threshold_is_the_same_15_min`

**Příprava:** Bez dat.

**Požadovaný assert contract:** `csp.ALARM_FRESHNESS == csp.PREFERRED_STALE_AFTER == timedelta(minutes=15)`.

**Meze:** Kontroluje hodnoty konstant, ne jejich použití. Vazba: [CALC-ALARM](../../medicina/alarmy.md), [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-95bb7f5bbd95caf6"></a>
#### 23. Nejnižší hodnota napříč zdroji

**ID:** `SYMBOL-95bb7f5bbd95caf6` · **Funkce:** `226–230` · **Třída:** [`TestWorstCaseStatistics`](#symbol-4c2977c7ccfd3829) · **Původní název:** `TestWorstCaseStatistics.test_lowest_value_across_sources`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,0 mmol/l 1 min.

**Požadovaný assert contract:** [`worst_case_per_source`](../backend/cgm-zdroje.md#symbol-dc5f6b14717ae40f) vrátí 3,2 se zdrojem `libre_linkup`.

**Meze:** Podle docstringu modulu je to statistika, ne vstup alarmu; test to nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-1c2d59553dbedc67"></a>
#### 24. Nejnižší hodnota i když je starší

**ID:** `SYMBOL-1c2d59553dbedc67` · **Funkce:** `232–234` · **Třída:** [`TestWorstCaseStatistics`](#symbol-4c2977c7ccfd3829) · **Původní název:** `TestWorstCaseStatistics.test_lowest_value_even_when_older`

**Příprava:** Libre 3,2 mmol/l 6 min, Dexcom 5,0 mmol/l 0 min.

**Požadovaný assert contract:** Hodnota výsledku je 3,2.

**Meze:** Zdroj nekontroluje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-036a0099309e7e65"></a>
#### 25. Statistika nemá parametr preference

**ID:** `SYMBOL-036a0099309e7e65` · **Funkce:** `236–241` · **Třída:** [`TestWorstCaseStatistics`](#symbol-4c2977c7ccfd3829) · **Původní název:** `TestWorstCaseStatistics.test_function_signature_has_no_preference`

**Příprava:** `inspect.signature` funkce `worst_case_per_source`.

**Požadovaný assert contract:** Množina parametrů je přesně `readings` a `now`.

**Meze:** Kontroluje podpis, ne chování. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7a51c2a598c433c6"></a>
#### 26. Zastaralý zdroj nedrží nízkou hodnotu

**ID:** `SYMBOL-7a51c2a598c433c6` · **Funkce:** `243–245` · **Třída:** [`TestWorstCaseStatistics`](#symbol-4c2977c7ccfd3829) · **Původní název:** `TestWorstCaseStatistics.test_stale_source_does_not_hold_a_low_value_forever`

**Příprava:** Libre 3,0 mmol/l 90 min, Dexcom 6,0 mmol/l 1 min.

**Požadovaný assert contract:** Hodnota výsledku je 6,0.

**Meze:** Hranici čerstvosti statistiky test nečte. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-915121ed42cb6ecb"></a>
#### 27. Bez čerstvých dat žádná hodnota

**ID:** `SYMBOL-915121ed42cb6ecb` · **Funkce:** `247–248` · **Třída:** [`TestWorstCaseStatistics`](#symbol-4c2977c7ccfd3829) · **Původní název:** `TestWorstCaseStatistics.test_returns_none_without_fresh_data`

**Příprava:** Jen Libre 5,0 mmol/l 120 min.

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Jen jeden zdroj. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-e0abd6e30bff5260"></a>
#### 28. Běžný rozdíl dvou CGM nehlásí rozpor

**ID:** `SYMBOL-e0abd6e30bff5260` · **Funkce:** `259–262` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_ordinary_difference_does_not_warn`

**Příprava:** Smyčka rozdílů 0,2, 0,6, 1,0 a 1,4 mmol/l: Libre 7,0 mmol/l 0 min a Dexcom 7,0 + rozdíl 1 min, přes `_detect`.

**Požadovaný assert contract:** Pro všechny čtyři rozdíly je výsledek `None`.

**Meze:** Docstring mluví o rozdílu do asi 1 mmol/l; test sahá do 1,4. Prahy stránka nehodnotí. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-1bd8d3f1475a067e"></a>
#### 29. Příklad ze zadání: Libre 3,2 proti Dexcom 5,0 hlásí rozpor

**ID:** `SYMBOL-1bd8d3f1475a067e` · **Funkce:** `264–269` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_task_example_libre_3_2_vs_dexcom_5_0_warns`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,0 mmol/l 1 min, přes `_detect`.

**Požadovaný assert contract:** Rozpor není `None`; nižší zdroj `libre_linkup`, vyšší `dexcom_share` a `delta == 1.8`.

**Meze:** Přesná rovnost 1,8 předpokládá zaokrouhlení rozdílu ve službě; to se zde nečetlo. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-3faf93c638c2484d"></a>
#### 30. Relativní práh u vysokých hodnot

**ID:** `SYMBOL-3faf93c638c2484d` · **Funkce:** `271–279` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_relative_threshold_at_high_values`

**Příprava:** Tři dvojice Libre 0 min a Dexcom 1 min: 12,0 a 13,5; 16,0 a 18,2; 12,0 a 15,0 mmol/l.

**Požadovaný assert contract:** První dvě dvojice rozpor nehlásí, třetí ano.

**Meze:** Komentáře uvádějí rozdíly 1,5 (12,5 %), 2,2 (13,75 %) a 3,0 mmol/l (25 %) a relativní část 0,15 × 16,0 = 2,4 mmol/l; konstanty test nečte. Prahy stránka nehodnotí. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-c38143c2ae7ab55c"></a>
#### 31. Měření daleko od sebe v čase nejsou rozpor

**ID:** `SYMBOL-c38143c2ae7ab55c` · **Funkce:** `281–283` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_far_apart_in_time_is_not_a_discrepancy`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 5,0 mmol/l 12 min.

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Docstring: rozdíl lze vysvětlit pohybem glykémie. Časové okno test nečte; mezi 1 a 12 min netestuje. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-6cd8d7163bd661c4"></a>
#### 32. Zastaralý zdroj není rozpor

**ID:** `SYMBOL-6cd8d7163bd661c4` · **Funkce:** `285–286` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_stale_source_is_not_a_discrepancy`

**Příprava:** Libre 3,2 mmol/l 0 min, Dexcom 9,0 mmol/l 40 min.

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Jen jedna zastaralá situace. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-5836ba4fe52df7e4"></a>
#### 33. Jediný zdroj rozpor nehlásí

**ID:** `SYMBOL-5836ba4fe52df7e4` · **Funkce:** `288–289` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_single_source_never_warns`

**Příprava:** Dva řádky Libre 3,2 a 9,0 mmol/l (0 a 1 min).

**Požadovaný assert contract:** Výsledek je `None`.

**Meze:** Jen zdroj Libre. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-4c80f93dfbf9c9e0"></a>
#### 34. Výběr nese informaci o rozporu

**ID:** `SYMBOL-4c80f93dfbf9c9e0` · **Funkce:** `291–296` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_selection_carries_the_discrepancy`

**Příprava:** Libre 3,2 mmol/l 0 min a Dexcom 5,0 mmol/l 1 min přes `select_current` bez preference.

**Požadovaný assert contract:** Pole `discrepancy` není `None` a [`Discrepancy.to_json`](../backend/cgm-zdroje.md#symbol-de33331a6c51d3d8) dává `delta_mmol == 1.8` a hodnotu nižšího zdroje 3,2.

**Meze:** Kontroluje jen dvě pole JSON. Vazba: [CALC-CGM-INPUT](../../medicina/cgm-a-cas.md).

<a id="symbol-e5aaddbe4debaaa8"></a>
#### 35. Práh hlášení je volnější než zdržení modelu

**ID:** `SYMBOL-e5aaddbe4debaaa8` · **Funkce:** `298–302` · **Třída:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62) · **Původní název:** `TestDiscrepancy.test_threshold_is_deliberately_looser_than_model_abstention`

**Příprava:** Import `CgmDataContract` jen pro dostupnost (`noqa: F401`).

**Požadovaný assert contract:** `csp.DISCREPANCY_FLOOR_MMOL` je větší než 1,0.

**Meze:** Docstring: model se zdrží při 1,0, uživateli se hlásí od 1,7. Hodnotu zdržení modelu test nečte; porovnává podlahu s pevným číslem 1,0. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-cgm-source-priority"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_cgm_source_priority.py` · **Umístění:** `1–302` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (25. 8. 2026, změna 25. 9. 2026): do 25. 9. obsahoval třídu `TestAlarmIgnoresPreference` (hypoglykémie z nepreferovaného zdroje alarm vyvolá). Podle docstringu majitel toto pravidlo vědomě zrušil (rozhodnutí K2-1, K3-1 a DK2): alarmy jedou přes `select_for_alarm` (třída `TestAlarmFollowsPriority`) a `worst_case_per_source` zůstává jen jako statistika (třída `TestWorstCaseStatistics`). Citace majitele se zde neopisují. Importuje `services.cgm_source_priority` jako `csp`; uvnitř metod ještě `services.cgm_ingest_guard`, `inspect` a `CgmDataContract`. Modulové konstanty `NOW` a `PREFER_DEXCOM` (preference `prefer` se zdrojem `dexcom_share`, vytvořená při importu). Testové třídy sbírá pytest podle `python_classes = Test*` v `backend/pytest.ini`. Nemá `pytestmark`, asynchronní testy ani přepis `setup_schema`.

<a id="symbol-bbc1baeec5a9fae6"></a>
#### `FakeReading`

**ID:** `SYMBOL-bbc1baeec5a9fae6` · **Umístění:** `25–32` · **Role:** pomocná definice

Minimální náhrada ORM řádku; docstring: modul priority stojí na Protocolu, ne na ORM. Podle výskytu jména ve zdroji ho používá 1 z 35 případů modulu (č. 3); dále helpery [`dexcom`](#symbol-09e1a5931bcce923), [`libre`](#symbol-2d289c36bb235cc7).

<a id="symbol-b08dc1df98f94a45"></a>
#### `FakeReading.__init__`

**ID:** `SYMBOL-b08dc1df98f94a45` · **Umístění:** `28–32` · **Role:** pomocná definice · **Vlastník:** [`FakeReading`](#symbol-bbc1baeec5a9fae6)

Vstupy `value` (mmol/l), `minutes_ago` (výchozí 0), `source` (výchozí `libre_api`) a `now`. Nastaví hodnotu, zdroj a čas = `now` (bez něj 25. 8. 2026 12:00 UTC) minus `minutes_ago` minut.

<a id="symbol-2d289c36bb235cc7"></a>
#### `libre`

**ID:** `SYMBOL-2d289c36bb235cc7` · **Umístění:** `38–39` · **Role:** pomocná definice

Vstupy: hodnota v mmol/l a stáří v minutách (výchozí 0). Vrátí `FakeReading` se zdrojem `libre_api` vůči `NOW`. Bez účinků. Podle výskytu jména ve zdroji ho používá 24 z 35 případů modulu (č. 8, 9, 10, 11, 12, 13, 15, 16, 17, 18, 19, 20, 21, 23, 24, 26, 27, 28, 29, 30, 31, 32, 33, 34).

<a id="symbol-09e1a5931bcce923"></a>
#### `dexcom`

**ID:** `SYMBOL-09e1a5931bcce923` · **Umístění:** `42–43` · **Role:** pomocná definice

Vstupy: hodnota v mmol/l a stáří v minutách (výchozí 0). Vrátí `FakeReading` se zdrojem `dexcom_share` vůči `NOW`. Bez účinků. Podle výskytu jména ve zdroji ho používá 19 z 35 případů modulu (č. 8, 9, 10, 11, 13, 16, 17, 18, 20, 21, 23, 24, 26, 28, 29, 30, 31, 32, 34).

<a id="symbol-93528ade08a1756e"></a>
#### `TestRegistry`

**ID:** `SYMBOL-93528ade08a1756e` · **Umístění:** `50–76` · **Role:** testová třída

Testová třída pytestu bez atributů, fixture a metod `setup`; seskupuje případy 1–3 o registru zdrojů. Komentář nad ní: žádné pevné „libre vs dexcom“.

<a id="symbol-976b44bae72297c3"></a>
#### `TestParsePreference`

**ID:** `SYMBOL-976b44bae72297c3` · **Umístění:** `83–114` · **Role:** testová třída

Testová třída pytestu bez atributů a fixture; seskupuje případy 4–7 o čtení a validaci preference.

<a id="symbol-2b39a4f2eb3e9528"></a>
#### `TestSelectCurrent`

**ID:** `SYMBOL-2b39a4f2eb3e9528` · **Umístění:** `121–176` · **Role:** testová třída

Testová třída pytestu bez atributů a fixture; seskupuje případy 8–16 o výběru aktuální hodnoty.

<a id="symbol-b13841f4f8e58171"></a>
#### `TestAlarmFollowsPriority`

**ID:** `SYMBOL-b13841f4f8e58171` · **Umístění:** `186–218` · **Role:** testová třída

Testová třída pytestu bez atributů a fixture; seskupuje případy 17–22 o výběru pro alarm podle prioritního senzoru. Komentář nad ní odkazuje na rozhodnutí K2-1, K3-1 a DK2 z 25. 9. 2026.

<a id="symbol-4c2977c7ccfd3829"></a>
#### `TestWorstCaseStatistics`

**ID:** `SYMBOL-4c2977c7ccfd3829` · **Umístění:** `225–248` · **Role:** testová třída

Testová třída pytestu bez atributů a fixture; seskupuje případy 23–27 o statistice nejnižší hodnoty. Komentář nad ní: zůstává pro statistiku, ne jako vstup alarmu.

<a id="symbol-4fa7188b1ea5ae62"></a>
#### `TestDiscrepancy`

**ID:** `SYMBOL-4fa7188b1ea5ae62` · **Umístění:** `255–302` · **Role:** testová třída

Testová třída pytestu s jednou pomocnou metodou `_detect`; seskupuje případy 28–35 o rozporu mezi zdroji.

<a id="symbol-0ba1cf1fe2905212"></a>
#### `TestDiscrepancy._detect`

**ID:** `SYMBOL-0ba1cf1fe2905212` · **Umístění:** `256–257` · **Role:** pomocná definice · **Vlastník:** [`TestDiscrepancy`](#symbol-4fa7188b1ea5ae62)

Metoda třídy: vstup řádky. Vrátí výsledek [`detect_discrepancy`](../backend/cgm-zdroje.md#symbol-f2bdf1f60a851eb5) nad výstupem [`latest_per_source`](../backend/cgm-zdroje.md#symbol-9369ee7e4b74a6df) pro tyto řádky, s `now=NOW`. Volá ji 6 z 8 případů třídy (č. 28–33); případ 34 volá `select_current` a případ 35 jen porovnává konstantu.

## Modul 3: `test_d6_7_wellness_upozorneni_2026_10_05.py`

**Zdroj:** `backend/tests/test_d6_7_wellness_upozorneni_2026_10_05.py`

Serverový modul D6-7 hlídá dvě úpravy HTML reportu: Wellness Score se zobrazuje bez slovního verdiktu (zůstává číslo a interní štítek) a z upozornění „POUZE ORIENTAČNÍ SIGNÁLY“ zmizela jediná věta o regulatorním zařazení aplikace, zbytek upozornění zůstal. Report skládá helper `_render` přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s pevnými bloky statistik; data Wellness dodává `_wellness`. Texty šablony jsou od commitu `98361b77b` s diakritikou; vyřazená věta se na této stránce neopisuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje; docstring doporučuje běh s `--noconftest`.

### Dohledatelné test cases

<a id="symbol-631b3f66504e708c"></a>
#### 1. Wellness Score bez slovního verdiktu

**ID:** `SYMBOL-631b3f66504e708c` · **Funkce:** `87–93` · **Dekorátor:** ř. 86 · **Původní název:** `test_wellness_bez_slovniho_verdiktu_2026_10_05`

**Příprava:** Parametrizace 4 instancí skóre 30, 45, 65 a 85 (seřazené klíče `_VERDIKTY`); `_render(score=…)`.

**Požadovaný assert contract:** HTML neobsahuje verdikt daného skóre ani sedm podřetězců verdiktů (např. `Výborný —`, `zvazte konzultaci`).

**Meze:** Kontroluje nepřítomnost textu, ne zobrazení čísla (to dělá případ 2). Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-6bc0e839a7951489"></a>
#### 2. Číslo a interní štítek Wellness zůstávají

**ID:** `SYMBOL-6bc0e839a7951489` · **Funkce:** `96–101` · **Původní název:** `test_wellness_cislo_a_interni_stitek_zustavaji_2026_10_05`

**Příprava:** `_render(score=65)`; úsek 3 000 znaků od nadpisu `GlucoBite Wellness Score`.

**Požadovaný assert contract:** Úsek obsahuje `rh.INTERNI_STITEK` a přesný HTML zápis čísla 65 s příponou `/100`.

**Meze:** Hodnotu `INTERNI_STITEK` test nečte. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-cf04e6538e5b23c1"></a>
#### 3. Výpočet a pole interpretation beze změny

**ID:** `SYMBOL-cf04e6538e5b23c1` · **Funkce:** `104–110` · **Původní název:** `test_wellness_vypocet_a_pole_interpretation_beze_zmeny_2026_10_05`

**Příprava:** Zdrojový text [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) a modulu `rh` přes `inspect`.

**Požadovaný assert contract:** Text výpočtu obsahuje přiřazení `"interpretation": interp` a verdikt pro nízké skóre; text šablony neobsahuje čtení `_gw.get("interpretation"`.

**Meze:** Textová kontrola zdroje; výpočet skóre nespouští. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-5dd01ad6b1d4705a"></a>
#### 4. Upozornění bez věty o regulatorním zařazení, větev bez pravidel

**ID:** `SYMBOL-5dd01ad6b1d4705a` · **Funkce:** `115–122` · **Původní název:** `test_upozorneni_bez_vety_o_[regulační označení v identifikátoru]`

**Příprava:** `_render(score=None)`, TBR1 0,5 %.

**Požadovaný assert contract:** HTML neobsahuje vyřazenou větu, obsahuje dvě zbylé věty upozornění (o lékařských doporučeních s koncem `</span>` a o klinickém úsudku s koncem `</div>`) a nápis `POUZE ORIENTAČNÍ SIGNÁLY` aspoň dvakrát.

**Meze:** Vyřazená věta se zde neopisuje; test hledá její část s diakritikou. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-bf0b5e96f0141ed9"></a>
#### 5. Upozornění bez věty o regulatorním zařazení, větev s pravidly

**ID:** `SYMBOL-bf0b5e96f0141ed9` · **Funkce:** `125–131` · **Původní název:** `test_upozorneni_bez_vety_o_[regulační označení v identifikátoru]`

**Příprava:** `_render(score=None, tbr1=6.0)`; docstring: TBR 6 % spustí pravidla.

**Požadovaný assert contract:** HTML obsahuje `Vysoká priorita` nebo `Střední priorita`, neobsahuje vyřazenou větu a obsahuje větu o lékařských doporučeních s koncem `</span>`.

**Meze:** Které pravidlo se spustilo, test nekontroluje; podmínku spuštění stránka nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-2a6132d073522ff7"></a>
#### 6. Katalog nových textových klíčů

**ID:** `SYMBOL-2a6132d073522ff7` · **Funkce:** `134–142` · **Původní název:** `test_katalog_novych_klicu_d6_7_2026_10_05`

**Příprava:** Import `locales.cs` a `locales.en` uvnitř testu.

**Požadovaný assert contract:** Klíče `report.d6.nejde_o_lekarska_doporuceni` a `report.d6.nenahrazuji_klinicky_usudek` nemají v českém textu kmen slova z vyřazené věty a v anglickém textu anglický ekvivalent vyřazené regulační formulace (přesný řetězec je ve zdroji testu); starý klíč `report.not_[regulační označení, anglicky].v1` je v českém katalogu a `report.p3b.they_do_not_replace_clinical_judgement` v anglickém.

**Meze:** Komentář: staré klíče zůstávají do úklidu. Jiný obsah textů nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-0f32821c411e7079"></a>
#### 7. Anglický report bez češtiny

**ID:** `SYMBOL-0f32821c411e7079` · **Funkce:** `148–157` · **Dekorátor:** ř. 147 · **Původní název:** `test_anglicky_report_bez_cestiny_d6_7_2026_10_05`

**Příprava:** Parametrizace 3 instancí (skóre; TBR1): (30; 0,5), (85; 6,0) a (`None`; 0,5); `locale="en"`.

**Požadovaný assert contract:** `_czech_hits(html) == []`; HTML neobsahuje anglickou ani českou podobu vyřazené věty (přesné podřetězce jsou ve zdroji testu), obsahuje `These are not medical recommendations.` a `they do not replace clinical judgement` a neobsahuje pět slov verdiktů (`Vyborny`, `Nizky`, `zvazte`, `Excellent —`, `Low —`).

**Meze:** Helper `_czech_hits` je z jiného testového modulu a zde se nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-d6-7-wellness-upozorneni-2026-10-05"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d6_7_wellness_upozorneni_2026_10_05.py` · **Umístění:** `1–157` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (D6-7, 5. 10. 2026, S5-15 a S5-48, rozhodnutí 5) odkazuje na zadání v `docs/audit-overeni-2026-10-02/`: a) slovní verdikt Wellness Score (pole `interpretation` z `export_report._calc_gbite_wellness`) se v reportu nezobrazuje, výpočet skóre i pole zůstávají; b) z upozornění se maže jen jedna věta o regulatorním zařazení aplikace. Věta „dnes spadne, po opravě projde“ popisuje stav při vzniku testu, ne zde provedený běh. Importuje router `export_report` jako `er`, `routers.report_html` jako `rh` a `services.glucose_stats` jako `gs`; uvnitř funkcí ještě `inspect`, `locales.cs`, `locales.en` a `_czech_hits` z `tests.test_report_en_p3b_2026_09_28` (jiný testový modul, zde nečten). Modulové konstanty `UTC` a `_VERDIKTY` (čtyři verdikty pro skóre 85, 65, 45 a 30). Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-c02c8faf3e848aec"></a>
#### `_blok`

**ID:** `SYMBOL-c02c8faf3e848aec` · **Umístění:** `38–41` · **Role:** pomocná definice

Bez vstupů vrátí blok statistik části dne: TIR 80,0 %, TBR1 0,5 %, TBR2 0,0 %, TAR1 19,5 %, průměr 7,0 mmol/l, 500 čtení, pod cílem 0,5 % a minimum 3,5 mmol/l. Bez účinků. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_render`](#symbol-3df1639ca7f62ad7).

<a id="symbol-8f280c890690c222"></a>
#### `_wellness`

**ID:** `SYMBOL-8f280c890690c222` · **Umístění:** `44–55` · **Role:** pomocná definice

Vstup: skóre, které musí být klíčem `_VERDIKTY` (jinak `KeyError`). Vrátí slovník Wellness: skóre, `interpretation` = verdikt z `_VERDIKTY`, dvě složky (`tir` s příspěvkem 20 a `hypo_free` s příspěvkem 15, 12 ze 14 dní) a `computed_from` (2 ze 2 složek, váha 50, zdroj CGM). Bez účinků. Podle výskytu jména ve zdroji ho žádný z 7 případů modulu nevolá přímo; používají ho helpery [`_render`](#symbol-3df1639ca7f62ad7).

<a id="symbol-3df1639ca7f62ad7"></a>
#### `_render`

**ID:** `SYMBOL-3df1639ca7f62ad7` · **Umístění:** `58–81` · **Role:** pomocná definice

Klíčové vstupy `score` (výchozí 30, `None` = bez Wellness), `tbr1` (%, výchozí 0,5) a `locale` (výchozí `cs`). Sestaví `advanced` s cílem 3,9–10,0 mmol/l, třemi bloky `_blok` a nulovými hypo počty; při zadaném skóre přidá `gbite_wellness` z `_wellness`. CGM data: TIR 80 %, TBR1 = `tbr1`, TAR1 = 100 − 80 − `tbr1` (nejméně 0), 4 000 čtení, průměr 7,0 mmol/l, aktivní senzor 95 %, GMI 6,8 %, GRI 25,0 a zóna GRI z [`gri_zone`](../backend/glykemicka-knihovna.md#symbol-8dfc623b0b9d4177). Čas období je skutečný aktuální čas UTC. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) za 14 dní bez snímků. Bez účinků. Podle výskytu jména ve zdroji ho používá 5 z 7 případů modulu (č. 1, 2, 4, 5, 7).

## Modul 4: `test_d7_3_hypo_lecba_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_3_hypo_lecba_2026_10_06.py`

Serverový modul D7-3 hlídá, že tabulky a karty hypoglykémií a léčby v HTML reportu nepoužívají hodnoticí barvy a slovní stupně bez zdroje a že žlutá barva heatmapy rizika se řídí tabulkou semaforu (`SEMAFOR_PRAHY_B207`, v testu 25 % času nad 10,0 mmol/l). Report skládá `_render` přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad modelovými daty z `_adv`; úseky HTML vybírá `_usek` a nepřítomnost hodnoticích barev (`HODNOTICI`: červená, oranžová, tmavě žlutá a zelená) kontroluje `_bez_hodnoticich`. Neutrální barva `NEUTRALNI` je `#455A64`. Glykémie je v mmol/l, aktivní inzulin v U, čas v minutách, podíly v %. Barvy ani prahy stránka nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-34fee8c749fc7252"></a>
#### 1. Tabulka hyp: aktivní inzulin, léčba a kategorie neutrálně

**ID:** `SYMBOL-34fee8c749fc7252` · **Funkce:** `142–160` · **Původní název:** `test_tabulka_hyp_aktivni_inzulin_lecba_kategorie_neutralne_2026_10_06`

**Příprava:** Výchozí `_render()`; tabulka od záhlaví `Aktivní inzulin při začátku hypa` po `</table>`, řádky od `<tbody>`. Docstring: 2,5 U dřív červeně tučně, 1,5 U oranžově, léčba +60 min oranžově, Stacking a rychlý pokles červeně.

**Požadovaný assert contract:** Po vyjmutí červené buňky nadiru 3,2 (komentář: nadir červeně zůstává) nejsou v řádcích hodnoticí barvy. Aktivní inzulin 2,5 U a 1,5 U je v neutrální barvě s váhou písma 400 a tučný zápis `2.5 U` chybí. Symboly `⚠` a `✅` chybí, buňka léčby s neutrálním pozadím a symbolem `&#129657;` je tam právě dvakrát, `+60min` je přítomno, oranžové ani zelené pozadí ne. Kategorie `Vysoký aktivní inzulin + další dávka` a pokles `Rychlý (-0,15/min)` jsou neutrální.

**Meze:** Komentář BE-4 uvádí desetinnou čárku v češtině. Barvy stránka nehodnotí. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-HYPO-CONTEXT](../../technika/report-hypo-souvislosti.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-713a710d93459316"></a>
#### 2. Tabulka TAR: kategorie neutrálně

**ID:** `SYMBOL-713a710d93459316` · **Funkce:** `163–168` · **Původní název:** `test_tabulka_tar_kategorie_neutralne_2026_10_06`

**Příprava:** Tabulka od záhlaví `Peak (mmol/L)` a `Typ` po `</table>`; docstring: TAR epizoda „Bez zapsane davky“ dřív červeně.

**Požadovaný assert contract:** Kategorie `Bez zapsane davky` je v neutrální barvě a ne v červené.

**Meze:** Jen jedna TAR epizoda. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-TAR-EVENTS](../../technika/report-tar-rebound.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-fb27e6caa3687fac"></a>
#### 3. Post-cvičení TAR neutrálně

**ID:** `SYMBOL-fb27e6caa3687fac` · **Funkce:** `171–181` · **Původní název:** `test_post_cviceni_tar_neutralne_2026_10_06`

**Příprava:** Karta od `Post-cvičení hyperglykemie</div>` po `Režim po aktivitě`; docstring: post-cvičení TAR 75 %, dřív od 50 % červeně a karta oranžově. Komentář D8-5: koncová kotva `Mozna pricina` byla nahrazena.

**Požadovaný assert contract:** HTML neobsahuje `Možná příčina`; karta nemá hodnoticí barvy a obsahuje neutrální `3&times;`; úsek od nejbližšího `<div` před nadpisem (hledaného do pozice 60 znaků před nadpisem) po nadpis nemá oranžové pozadí `#FFF3E0`.

**Meze:** Počet 3 pochází z `exercise_tar_count` v `_adv`. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d358ec95d57cb7e2"></a>
#### 4. Vynechaný bolus neutrálně bez výstrahy

**ID:** `SYMBOL-d358ec95d57cb7e2` · **Funkce:** `186–192` · **Původní název:** `test_vynechany_bolus_neutralne_bez_vystrahy_2026_10_06`

**Příprava:** Tabulka od záhlaví `Nárůst CGM` a `Status` po `</table>`.

**Požadovaný assert contract:** Stav `Vynechan` a nárůst `+ 4,0 mmol/L` jsou neutrální, zápis s výstražným symbolem chybí a v tabulce není červená.

**Meze:** Jen jedna vynechaná událost. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b1984158947c71d3"></a>
#### 5. Noční okna: počet hyp neutrálně, minimum drží barvu

**ID:** `SYMBOL-b1984158947c71d3` · **Funkce:** `197–205` · **Původní název:** `test_nocni_okna_pocet_hyp_neutralne_minimum_zustava_2026_10_06`

**Příprava:** Tabulka od záhlaví `Hypo epizody` po `</table>`; docstring: noc 2 epizody, pozdní večer 1, minimum 4,2 zeleně.

**Požadovaný assert contract:** Počty `2&#215;` a `1&#215;` jsou neutrální, červené `2&#215;` chybí a minimum 4,2 zůstává zelené (`#2E7D32`).

**Meze:** Komentář odkazuje na L4-01; mez zelené barvy minima test nečte. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-4c77bd7d84bf27b0"></a>
#### 6. Karty hyp u aktivit neutrálně

**ID:** `SYMBOL-4c77bd7d84bf27b0` · **Funkce:** `208–217` · **Původní název:** `test_karty_hyp_u_aktivit_neutralne_2026_10_06`

**Příprava:** Úsek od `Aktivit v období` po `Datum / čas</th>`; docstring: 1 hypo během zátěže, 1 pozdní a 1 v noci.

**Požadovaný assert contract:** U nadpisů `Hypo během zátěže`, `Pozdní hypo` a `Z toho v noci` není v okolí (200 znaků před a 300 po) červená ani zelená a je tam neutrální `1&#215;`; v HTML je neutrální `ne` a chybí zelené `ne`.

**Meze:** Okolí nadpisu je pevné okno znaků. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-c6c00ccf09fe71c7"></a>
#### 7. Rebound v tabulce léčby jako Ano a Ne

**ID:** `SYMBOL-c6c00ccf09fe71c7` · **Funkce:** `222–227` · **Původní název:** `test_rebound_v_tabulce_lecby_ano_ne_neutralne_2026_10_06`

**Příprava:** Tabulka od záhlaví `Rebound &gt;10 do 2h` po `</table>`.

**Požadovaný assert contract:** Tabulka obsahuje buňky `Ano` a `Ne` na konci řádku, ne jejich dřívější podoby se symboly, a nemá hodnoticí barvy.

**Meze:** Dvě události z `_adv`, jedna s reboundem. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-REBOUND-POPIS](../../medicina/report-souvislosti.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-b3e89cd4fda8ac1f"></a>
#### 8. Karty vzorců bez závažnosti a spolehlivosti

**ID:** `SYMBOL-b3e89cd4fda8ac1f` · **Funkce:** `232–247` · **Původní název:** `test_karty_vzorcu_bez_zavaznosti_a_spolehlivosti_2026_10_06`

**Příprava:** Úsek od `Automaticky detekované vzorce` po `Hyperglykemické vzorce (TAR clustering)`; docstring: hypo cluster `high` a stabilní okno.

**Požadovaný assert contract:** Úsek neobsahuje `zavaznost` ani pět slov spolehlivosti, obsahuje `2 z 7 dnů týdne` a `6 z 7 dnů týdne` a nemá hodnoticí barvy, dvě barevná pozadí ani dva barevné symboly; HTML neobsahuje `Spolehlivost: Spolehlivý` a obsahuje vysvětlující větu o počtu dnů týdne bez hodnocení spolehlivosti.

**Meze:** Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-a12fcb9580810928"></a>
#### 9. TAR cluster s popisem místo stupně

**ID:** `SYMBOL-a12fcb9580810928` · **Funkce:** `250–256` · **Původní název:** `test_tar_cluster_popis_misto_stupne_2026_10_06`

**Příprava:** Úsek od `Hyperglykemické vzorce (TAR clustering)` po `Dny: Po, Ut, St`.

**Požadovaný assert contract:** Úsek obsahuje `průměr nad 13,9 mmol/L` a `5 z 7 dnů týdne`, neobsahuje `Vysoká (TAR2` ani `Spolehlivý vzorec` a nemá hodnoticí barvy ani `#B71C1C`.

**Meze:** Hranici 13,9 mmol/l stránka nehodnotí. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-TAR-CLUSTERS](../../technika/report-heatmap-aktivita.md), [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-1cbc9290fd5349e5"></a>
#### 10. Insight hypo vzorce bez zmínky o dávkování

**ID:** `SYMBOL-1cbc9290fd5349e5` · **Funkce:** `259–262` · **Původní název:** `test_insight_hypo_vzorce_bez_davkovani_2026_10_06`

**Příprava:** Výchozí `_render()`.

**Požadovaný assert contract:** HTML neobsahuje větu o dávkování v tomto časovém okně a obsahuje větu `Hypo cluster: Po, Ut v 3h (průměr 3,4 mmol/L). Toto časové okno probrat s lékařem.`

**Meze:** Popis vzorce v `_adv` má `3.4`, aserce čeká `3,4`; převod v šabloně se zde nečetl. Vazba: [CALC-REPORT-HEATMAP-PATTERNS](../../technika/report-heatmap-aktivita.md).

<a id="symbol-bfca7b6f36e24933"></a>
#### 11. Heatmapa: 20 % nad 10,0 už není žlutá

**ID:** `SYMBOL-bfca7b6f36e24933` · **Funkce:** `279–282` · **Původní název:** `test_heatmapa_tar_20_procent_uz_neni_zluta_2026_10_06`

**Příprava:** `_heatmapa(40)`: 40 z 200 bodů = 20 % nad 10,0 mmol/l.

**Požadovaný assert contract:** Množina barev buněk z `_barvy_bunek` je přesně `#66BB6A`.

**Meze:** Docstring: dřív žlutě od 10 %. Prahy stránka nehodnotí. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-09abeab00fb4c422"></a>
#### 12. Heatmapa: 30 % je žlutá a legenda je z tabulky

**ID:** `SYMBOL-09abeab00fb4c422` · **Funkce:** `285–291` · **Původní název:** `test_heatmapa_tar_30_procent_zluta_s_legendou_z_tabulky_2026_10_06`

**Příprava:** `_heatmapa(60)`: 30 % nad 10,0 mmol/l.

**Požadovaný assert contract:** Barvy buněk jsou přesně `#FFD54F`; patička z `_heatmapa_pata` obsahuje legendu `TAR nad 10,0 &#8805;&#160;25 %</span>`, neobsahuje `(&#8805;10%)` a regulární výraz v ní najde větu o prahu žluté z tabulky semaforu (25 %) před značkou `<sup`.

**Meze:** Hodnotu 25 % test čte jen z textu legendy. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-8334082037b28285"></a>
#### 13. Tabulka B20.7 řídí žlutou

**ID:** `SYMBOL-8334082037b28285` · **Funkce:** `294–299` · **Původní název:** `test_heatmapa_tabulka_b207_ridi_zlutou_2026_10_06`

**Příprava:** Fixture `monkeypatch` nastaví `er.SEMAFOR_PRAHY_B207["nad_10_0"]` na 35,0 (jen po dobu testu); `_heatmapa(60)` = 30 %.

**Požadovaný assert contract:** Barvy buněk jsou přesně `#66BB6A` a patička obsahuje `TAR nad 10,0 &#8805;&#160;35 %</span>`.

**Meze:** Docstring: žádná kopie čísla 25. Původní hodnotu tabulky test nečte. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-212ec788df6a838b"></a>
#### 14. Vlastní mez pacienta: žlutá se nekreslí

**ID:** `SYMBOL-212ec788df6a838b` · **Funkce:** `302–310` · **Původní název:** `test_heatmapa_vlastni_mez_pacienta_bez_zlute_2026_10_06`

**Příprava:** `_heatmapa(120, tir_high=12.0)` = 60 % nad 12,0 mmol/l a `target_high=12.0`.

**Požadovaný assert contract:** Mezi barvami buněk není `#FFD54F`, patička nemá žluté pozadí, obsahuje větu, že se žlutá nekreslí, a neobsahuje `Priorita barev`.

**Meze:** Docstring: buňka nezná podíl nad mezinárodní hodnotou 10,0. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-ebcb72bbbb5e7dd2"></a>
#### 15. Funkce žluté barvy heatmapy rizika

**ID:** `SYMBOL-ebcb72bbbb5e7dd2` · **Funkce:** `313–317` · **Původní název:** `test_funkce_zluta_d73_2026_10_06`

**Příprava:** Přímé volání [`heatmapa_rizika_zluta_d73`](../backend/report-prahy.md#symbol-772a886599399ec3) s podílem (%) a mezí (mmol/l).

**Požadovaný assert contract:** Pro (25,0; 10,0) vrací `True`, pro (24,9; 10,0), (90,0; 12,0) a (`None`; 10,0) vrací `False`.

**Meze:** Mezi mezemi 10,0 a 12,0 netestuje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-c6b48e4e20041f72"></a>
#### 16. Anglický report bez češtiny

**ID:** `SYMBOL-c6b48e4e20041f72` · **Funkce:** `323–337` · **Dekorátor:** ř. 322 · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** Parametrizace 2 instancí: `_heatmapa(60)` s mezí 10,0 a `_heatmapa(120, tir_high=12.0)` s mezí 12,0; `locale="en"`. Dekorátor volá `_heatmapa` už při sběru.

**Požadovaný assert contract:** `_czech_hits` je prázdné, `Vynechan` chybí a `>Missed</td>` je přítomno, dále `2 of 7 weekdays`, věta o časovém okně s lékařem a `reliability not assessed.`; při mezi 10,0 legenda `TAR above 10.0 &#8805;&#160;25 %` bez české čárky a věta o prahu žluté, při 12,0 věta, že se žlutá nekreslí.

**Meze:** Komentář D8-9: anglická desetinná tečka. Helper `_czech_hits` je z jiného testového modulu a zde se nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-d7-3-hypo-lecba-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_3_hypo_lecba_2026_10_06.py` · **Umístění:** `1–337` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (D7-3, 6. 10. 2026) odkazuje na zadání v `docs/audit-overeni-2026-10-02/` (S5-34, S5-36, S5-86, S5-99, S5-117, S5-125, S5-134, zbytky D6 a doplněk T-02). Vyjmenovává dřívější barvy a slovní stupně, které se mají změnit na neutrální: aktivní inzulin na začátku hypa, léčbu hypa, kategorie souvislostí, rychlost poklesu, post-cvičení TAR, vynechaný bolus, noční okna, karty hyp u aktivit, rebound, karty vzorců a TAR clustery. Žlutá heatmapy rizika má podle docstringu platit při podílu nad 10,0 aspoň 25 % a jen tehdy, když buňka zná mezinárodní podíl. Věta „dnes spadne, po opravě projde“ popisuje stav při vzniku testu. Importuje `re`, router `export_report` jako `er` a `routers.report_html` jako `rh`; uvnitř funkce `_czech_hits` z `tests.test_report_en_p3b_2026_09_28` (zde nečten). Konstanty `UTC`, `NEUTRALNI` a `HODNOTICI`. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-5993397c0e8adb69"></a>
#### `_blok`

**ID:** `SYMBOL-5993397c0e8adb69` · **Umístění:** `41–45` · **Role:** pomocná definice

Vstup: počet hypo clusterů (výchozí 0). Vrátí blok části dne: TIR 80 %, TBR1 1 %, TAR1 19 %, průměr 7,5 mmol/l, 500 čtení, minimum 4,2 mmol/l, zadaný počet clusterů, 0 epizod úrovně 2 a nejdelší hypo 20 min. Bez účinků. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu nevolá přímo; používají ho helpery [`_adv`](#symbol-872140ea3601df68).

<a id="symbol-a79fde1d78fbaf07"></a>
#### `_hypo`

**ID:** `SYMBOL-a79fde1d78fbaf07` · **Umístění:** `48–54` · **Role:** pomocná definice

Vstupy: aktivní inzulin na začátku (U), zpoždění léčby (min) a příčina (výchozí `Stacking`). Vrátí hypo událost 10. 9. 2026 3:00 UTC (místně 5:00) s nadirem 3,2 mmol/l, trváním 30 min, rychlým poklesem −0,15 mmol/l za minutu, aktivním inzulinem 2 h předem 1,0 U a léčbou 15 g („3 kostky“). Bez účinků. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu nevolá přímo; používají ho helpery [`_adv`](#symbol-872140ea3601df68).

<a id="symbol-2a9ec196007511c2"></a>
#### `_heatmapa`

**ID:** `SYMBOL-2a9ec196007511c2` · **Umístění:** `57–62` · **Role:** pomocná definice

Vstupy: počet bodů nad mezí na buňku a mez `tir_high` (výchozí 10,0 mmol/l). Vrátí mřížku 7 × 24 = 168 buněk s průměrem 8,0 mmol/l, SD 1,0, bez hyp, s `tar_count` = zadaný počet a `count` = 200; podíl nad mezí je tedy počet / 200. Bez účinků. Podle výskytu jména ve zdroji ho používá 5 z 16 případů modulu (č. 11, 12, 13, 14, 16) (u č. 16 jen v dekorátoru parametrizace); dále helpery [`_adv`](#symbol-872140ea3601df68).

<a id="symbol-872140ea3601df68"></a>
#### `_adv`

**ID:** `SYMBOL-872140ea3601df68` · **Umístění:** `65–110` · **Role:** pomocná definice

Klíčové vstupy `heatmap` (výchozí `_heatmapa(0)`) a `target_high` (výchozí 10,0 mmol/l). Vrátí blok `advanced`: cíl 3,9 až `target_high`; bloky `_blok` (noc 2 clustery, den 0, pozdní večer 1); dvě hypo události `_hypo(2.5, 60)` a `_hypo(1.5, 30, "Velky bolus")`; jednu TAR epizodu 60 min s vrcholem 12,0 mmol/l a příčinou „Bez zapsane davky“; vynechaný bolus u 1 z 10 jídel s nárůstem 4,0 mmol/l; sekci léčby se 2 událostmi (rebound u 1 ze 2); aktivity (1 hypo během, 1 pozdní, 1 noční pozdní); heatmapu; dva vzorce heatmapy (hypo cluster se závažností `high` a stabilní okno); jeden TAR cluster 5 ze 7 dní s průměrem 14,5 mmol/l; post-cvičení TAR 75 % (3 ze 4 dní). Bez účinků. Podle výskytu jména ve zdroji ho žádný z 16 případů modulu nevolá přímo; používají ho helpery [`_render`](#symbol-dc34d8aff7d93888).

<a id="symbol-dc34d8aff7d93888"></a>
#### `_render`

**ID:** `SYMBOL-dc34d8aff7d93888` · **Umístění:** `113–127` · **Role:** pomocná definice

Vstupy `locale` (výchozí `cs`) a klíčová slova předaná do `_adv`. CGM data: TIR 80 %, TBR1 1 %, TAR1 19 %, 4 000 čtení, průměr 7,5 mmol/l, aktivní senzor 95 %; období 14 dní ke skutečnému aktuálnímu času UTC. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Bez účinků. Podle výskytu jména ve zdroji ho používá 15 z 16 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 16).

<a id="symbol-cd71998e61de1711"></a>
#### `_usek`

**ID:** `SYMBOL-cd71998e61de1711` · **Umístění:** `130–132` · **Role:** pomocná definice

Vstupy: HTML, začátek a konec. Vrátí úsek od prvního výskytu začátku po nejbližší následující výskyt konce (bez něj); chybějící text skončí `ValueError`. Bez účinků. Podle výskytu jména ve zdroji ho používá 9 z 16 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9).

<a id="symbol-fab8368124c43ca0"></a>
#### `_bez_hodnoticich`

**ID:** `SYMBOL-fab8368124c43ca0` · **Umístění:** `135–137` · **Role:** pomocná definice

Vstup: úsek HTML. Assertem ověří, že v úseku není žádná ze čtyř barev `HODNOTICI`; selhání ohlásí kód barvy. Podle výskytu jména ve zdroji ho používá 5 z 16 případů modulu (č. 1, 3, 7, 8, 9).

<a id="symbol-6d1b0761e0fdc9c0"></a>
#### `_barvy_bunek`

**ID:** `SYMBOL-6d1b0761e0fdc9c0` · **Umístění:** `267–270` · **Role:** pomocná definice

Vstup: HTML. V úseku od nadpisu `Heatmapa glykemického rizika` po nejbližší `</table>` najde regulárním výrazem barvy pozadí buněk (šestimístný hex kód před `;border-radius:3px;cursor:default`) a vrátí jejich množinu. Bez účinků. Podle výskytu jména ve zdroji ho používá 4 z 16 případů modulu (č. 11, 12, 13, 14).

<a id="symbol-c531d21063eff0e4"></a>
#### `_heatmapa_pata`

**ID:** `SYMBOL-c531d21063eff0e4` · **Umístění:** `273–276` · **Role:** pomocná definice

Vstup: HTML. Vrátí 3 000 znaků od konce tabulky heatmapy rizika (patička s legendou). Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 16 případů modulu (č. 12, 13, 14).

## Modul 5: `test_d7_5_heatmapy_glykemie_2026_10_06.py`

**Zdroj:** `backend/tests/test_d7_5_heatmapy_glykemie_2026_10_06.py`

Serverový modul D7-5 hlídá heatmapy glykémie v HTML reportu. Heatmapa průměru má jen čtyři pásma L4-01 (pod 3,9, 3,9–10,0, 10,0–13,9 a nad 13,9 mmol/l), i při vlastním cíli pacienta. Heatmapa SD má jednu neutrální škálu bez hodnoticích slov a věta o rizikových vzorcích zmizela. Report skládá `_render` přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s mřížkou `_grid`; úseky legendy, skriptu a popisu SD vybírají `_legenda`, `_skript` a `_popis_sd`. Barvy a pásma stránka nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-ae4c2b4c886eafc8"></a>
#### 1. Legenda průměru jen s pásmy L4-01 a citací

**ID:** `SYMBOL-ae4c2b4c886eafc8` · **Funkce:** `81–94` · **Původní název:** `test_legenda_prumeru_jen_pasma_l4_01_s_citaci_2026_10_06`

**Příprava:** Výchozí `_render()`; legenda `hmLegendAvg` z `_legenda`.

**Požadovaný assert contract:** Legenda neobsahuje `5.5`, `7.8`, `5,5`, `7,8` ani dvě staré barvy; obsahuje pásma `&lt;3,9 hypo`, `3,9&#8211;10,0`, `10,0&#8211;13,9`, `&gt;13,9` a `bez dat`, číslovanou citaci za `mmol/L` a právě 5 čtverečků 12 × 12 px.

**Meze:** Komentář: 4 pásma a „bez dat“. Pásma stránka nehodnotí. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-a6f62b4fe02bc09a"></a>
#### 2. Barvy buněk průměru jen ve čtyřech pásmech

**ID:** `SYMBOL-a6f62b4fe02bc09a` · **Funkce:** `97–104` · **Původní název:** `test_barvy_bunek_prumeru_jen_ctyri_pasma_2026_10_06`

**Příprava:** Skript z `_skript`, funkce `hmColorAvg` po `hmColorSd`.

**Požadovaný assert contract:** Funkce neobsahuje `5.5`, `7.8` ani dvě staré barvy a obsahuje přesné větvení: pod 3,9 červená `#dc2626`, do 10,0 zelená `#22c55e`, do 13,9 oranžová `#f97316`, jinak `#ef4444`.

**Meze:** Kontroluje text skriptu, ne vykreslení. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-cba2249ca1f55f70"></a>
#### 3. Pásma průměru jsou mezinárodní i při vlastním cíli

**ID:** `SYMBOL-cba2249ca1f55f70` · **Funkce:** `107–113` · **Původní název:** `test_pasma_prumeru_mezinarodni_i_pri_vlastnim_cili_2026_10_06`

**Příprava:** `_render(target_high=12.0)`; docstring: dřív legenda s pásmy 7.8–12.0 a 12.0–13.9.

**Požadovaný assert contract:** Legenda `hmLegendAvg` neobsahuje `12.0` ani `12,0` a obsahuje `3,9&#8211;10,0`.

**Meze:** Cíl pacienta stránka nehodnotí. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md), [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-8fdc136ee0aadbca"></a>
#### 4. Funkce barvy průměru

**ID:** `SYMBOL-8fdc136ee0aadbca` · **Funkce:** `116–122` · **Původní název:** `test_funkce_barvy_prumeru_2026_10_06`

**Příprava:** Přímé volání [`hm_prumer_barva_d75`](../backend/report-prahy.md#symbol-9e9df5950d17dd1a) s průměrem v mmol/l.

**Požadovaný assert contract:** `None` dává `#e5e7eb`; 3,8 dává `#dc2626`; 3,9, 6,0, 9,0 a 10,0 dávají `#22c55e`; 10,1 a 13,9 dávají `#f97316`; 14,0 dává `#ef4444`.

**Meze:** Hodnoty mezi 13,9 a 14,0 netestuje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-925f6639d644cfaa"></a>
#### 5. Legenda SD bez hodnocení s neutrální škálou

**ID:** `SYMBOL-925f6639d644cfaa` · **Funkce:** `127–135` · **Původní název:** `test_legenda_sd_bez_hodnoceni_neutralni_skala_2026_10_06`

**Příprava:** Legenda `hmLegendSd` z `_legenda`.

**Požadovaný assert contract:** Legenda neobsahuje `stabilni`, `vysoka` ani pět hodnoticích barev, obsahuje každou barvu z `rh.HM_SD_BARVY_D75` a popisy `SD &lt;0,5` a `SD &#8805;2,0`.

**Meze:** Hodnoty `HM_SD_BARVY_D75` test nečte. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-10514e54c167b26b"></a>
#### 6. Barvy buněk SD neutrálně

**ID:** `SYMBOL-10514e54c167b26b` · **Funkce:** `138–146` · **Původní název:** `test_barvy_bunek_sd_neutralni_2026_10_06`

**Příprava:** Skript z `_skript`, funkce `hmColorSd` po `hmBuild`.

**Požadovaný assert contract:** Funkce neobsahuje pět hodnoticích barev a obsahuje větve `if(v<0.5)return"#ECEFF1";` a `return"#37474F";`; celý skript neobsahuje `#E65100` (komentář: tlačítko SD dřív oranžově).

**Meze:** Mezilehlé odstíny nekontroluje. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-d487227a58e62d8e"></a>
#### 7. Věta o rizikových vzorcích je pryč

**ID:** `SYMBOL-d487227a58e62d8e` · **Funkce:** `149–157` · **Původní název:** `test_veta_o_rizikovych_vzorcich_pryc_2026_10_06`

**Příprava:** Popis SD z `_popis_sd`.

**Požadovaný assert contract:** HTML neobsahuje `rizikové vzorce` ani `červené okno`; popis neobsahuje `Barevná variabilita`, obsahuje `tmavší buňka = větší rozptyl hodnot v daném okně` a nemá dvě výstražné barvy ani výstražný symbol.

**Meze:** Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-9e1ac6231290ed41"></a>
#### 8. Anglický report bez češtiny

**ID:** `SYMBOL-9e1ac6231290ed41` · **Funkce:** `163–172` · **Dekorátor:** ř. 162 · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** Parametrizace 2 instancí `target_high` 10,0 a 12,0 mmol/l; `locale="en"`.

**Požadovaný assert contract:** `_czech_hits` je prázdné, popis SD obsahuje anglickou větu o rozptylu, HTML neobsahuje `risky patterns`, legenda SD neobsahuje `stable` ani `high` a legenda průměru obsahuje `no data</span>`.

**Meze:** Helper `_czech_hits` je z jiného testového modulu a zde se nečetl. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-d7-5-heatmapy-glykemie-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d7_5_heatmapy_glykemie_2026_10_06.py` · **Umístění:** `1–172` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (D7-5, 6. 10. 2026, S5-45, S5-58, S5-106 a T-03) odkazuje na zadání v `docs/audit-overeni-2026-10-02/`: heatmapa průměru měla dřív šest pásem včetně 5,5 a 7,8 mmol/l bez zdroje, nově jen pásma L4-01 s citací; heatmapa SD byla zelená až červená s hodnoticí legendou, nově má neutrální škálu; věta o rizikových vzorcích je nahrazena popisem rozptylu. Heatmapa rizika se v modulu netestuje. Věta „dnes spadne, po opravě projde“ popisuje stav při vzniku testu. Importuje `re`, router `export_report` jako `er` a `routers.report_html` jako `rh`; uvnitř funkce `_czech_hits` z `tests.test_report_en_p3b_2026_09_28` (zde nečten). Konstanta `UTC`. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-3fc00769202b1b55"></a>
#### `_grid`

**ID:** `SYMBOL-3fc00769202b1b55` · **Umístění:** `30–38` · **Role:** pomocná definice

Bez vstupů vrátí 168 buněk 7 × 24 s průměrem z cyklu 3,5 / 6,0 / 7,0 / 9,0 / 12,0 / 15,0 mmol/l (index `(wd * 24 + h) % 6`), SD z cyklu 0,3 / 0,7 / 1,2 / 1,7 / 2,5 (`% 5`), bez hyp a TAR a s 30 body. Docstring: tím dřív vznikla všechna stará pásma. Bez účinků. Podle výskytu jména ve zdroji ho žádný z 8 případů modulu nevolá přímo; používají ho helpery [`_render`](#symbol-a12369283c413ddc).

<a id="symbol-a12369283c413ddc"></a>
#### `_render`

**ID:** `SYMBOL-a12369283c413ddc` · **Umístění:** `41–61` · **Role:** pomocná definice

Vstupy `locale` (výchozí `cs`) a `target_high` (výchozí 10,0 mmol/l). CGM data: TIR 75 %, TBR1 2 %, TAR1 23 %, 4 000 čtení, průměr 8,0 mmol/l, aktivní senzor 95 %; `advanced` s cílem 3,9 až `target_high` a heatmapou z `_grid` s `tir_high` = `target_high`. Období 14 dní ke skutečnému aktuálnímu času UTC. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Bez účinků. Podle výskytu jména ve zdroji ho používá 7 z 8 případů modulu (č. 1, 2, 3, 5, 6, 7, 8).

<a id="symbol-9d13034d6b8c12ee"></a>
#### `_legenda`

**ID:** `SYMBOL-9d13034d6b8c12ee` · **Umístění:** `64–66` · **Role:** pomocná definice

Vstupy: HTML a `id` prvku. Vrátí úsek od `<div id="…"` po nejbližší `</div>`. Bez účinků. Podle výskytu jména ve zdroji ho používá 4 z 8 případů modulu (č. 1, 3, 5, 8).

<a id="symbol-ba7dd0793b0a0eb9"></a>
#### `_skript`

**ID:** `SYMBOL-ba7dd0793b0a0eb9` · **Umístění:** `69–71` · **Role:** pomocná definice

Vstup: HTML. Vrátí úsek skriptu od `const hmRaw=` po `hmBuild('avg');`. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 8 případů modulu (č. 2, 6).

<a id="symbol-eba607f4889f7bd7"></a>
#### `_popis_sd`

**ID:** `SYMBOL-eba607f4889f7bd7` · **Umístění:** `74–76` · **Role:** pomocná definice

Vstup: HTML. Vrátí odstavec od `<p id="hmDescSd"` po nejbližší `</p>`. Bez účinků. Podle výskytu jména ve zdroji ho používá 2 z 8 případů modulu (č. 7, 8).

## Modul 6: `test_d8_3_nocni_hypo_zatez_pasma_2026_10_06.py`

**Zdroj:** `backend/tests/test_d8_3_nocni_hypo_zatez_pasma_2026_10_06.py`

Serverový modul D8-3 hlídá texty HTML reportu o noční hypoglykémii, zátěži a popisy pásem: zakázané české a anglické fráze zmizely, věty o noční hypoglykémii a o riziku po zátěži mají citaci, popisy pásem jsou definice z konstant a souhrn „TIR pod cílem“ je žlutý místo červeného. Report skládá `_render` přes [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0); fixture `html_cs` a `html_en` s rozsahem `module` ho sestaví jednou pro češtinu a angličtinu. Helpery `_cituje`, `_sup_za`, `_czech_hits` a `_dense_heatmap` jsou importované z jiných testových modulů a zde se nečetly. Texty ani prahy stránka nehodnotí. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-643cbf6f97fe7005"></a>
#### 1. Zakázané české fráze jsou pryč

**ID:** `SYMBOL-643cbf6f97fe7005` · **Funkce:** `114–116` · **Původní název:** `test_zakazane_fraze_pryc_cz_2026_10_06`

**Příprava:** Fixture `html_cs`.

**Požadovaný assert contract:** Žádná z 15 frází `ZAKAZANE_CS` není v HTML (seznam nalezených je prázdný).

**Meze:** Fráze se zde neopisují; hledá se přesný podřetězec s rozlišením velikosti písmen. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-47ebab67b756c4ac"></a>
#### 2. Zakázané anglické fráze jsou pryč

**ID:** `SYMBOL-47ebab67b756c4ac` · **Funkce:** `119–122` · **Původní název:** `test_zakazane_fraze_pryc_en_2026_10_06`

**Příprava:** Fixture `html_en` převedená na malá písmena.

**Požadovaný assert contract:** Žádná z 10 frází `ZAKAZANE_EN`, také malými písmeny, není v HTML.

**Meze:** Bez rozlišení velikosti písmen. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7c44ba6b28925733"></a>
#### 3. Věta o noční hypoglykémii všude s citací L5-46

**ID:** `SYMBOL-7c44ba6b28925733` · **Funkce:** `127–131` · **Původní název:** `test_nocni_hypo_vsude_s_citaci_l5_46_2026_10_06`

**Příprava:** Fixture `html_cs`.

**Požadovaný assert contract:** Věta `NOCNI` je v HTML aspoň čtyřikrát a `_cituje(html_cs, NOCNI, "L5-46")` je pravdivé.

**Meze:** Komentář: noční profil, sekce hypoglykémií, sekce aktivit a pravidlo, karta pravidla je v reportu dvakrát. Co přesně `_cituje` ověřuje, se zde nečetlo. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md).

<a id="symbol-67484806e69cd99c"></a>
#### 4. Věta o zátěži s citací L4-22b v sekci i v pravidle

**ID:** `SYMBOL-67484806e69cd99c` · **Funkce:** `134–136` · **Původní název:** `test_zatez_s_citaci_l4_22b_sekce_i_pravidlo_2026_10_06`

**Příprava:** Fixture `html_cs`.

**Požadovaný assert contract:** Věta `ZATEZ` je v HTML aspoň dvakrát a `_cituje` ji spojí s `L4-22b`.

**Meze:** `_cituje` se zde nečetl. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-23926422e3ea5a02"></a>
#### 5. Noční profil bez odkazu na ADA, okno zůstává

**ID:** `SYMBOL-23926422e3ea5a02` · **Funkce:** `139–141` · **Původní název:** `test_nocni_profil_bez_ref_ada_okno_zustava_2026_10_06`

**Příprava:** Fixture `html_cs`.

**Požadovaný assert contract:** Regulární výraz najde větu `NOCNI`, hned za ní číslovanou citaci `<sup class="cit"…>[n]</sup>` a text `. Noc 00:00&#8211;05:59.`

**Meze:** Že chybí odkaz na ADA, kontroluje jen případ 1 přes `ZAKAZANE_CS`. Vazba: [CALC-REPORT-NIGHT-WINDOW](../../technika/denni-okna.md).

<a id="symbol-c8e92986759c81fd"></a>
#### 6. Sekce aktivit: okno 4–12 h jen jako definice

**ID:** `SYMBOL-c8e92986759c81fd` · **Funkce:** `144–156` · **Původní název:** `test_sekce_aktivit_okno_jen_jako_definice_2026_10_06`

**Příprava:** 6 000 znaků od nadpisu `Glykemie během aktivity a po ní`.

**Požadovaný assert contract:** Sekce obsahuje `<b>Proč to tu je:</b> ` s větou `NOCNI` a větu, že z holé CGM křivky není vidět, kdy se cvičilo; úsek od `Proč to tu je` po první `<br>` neobsahuje `&#8211;` ani `&#160;h`; sekce obsahuje definici `v okně 4&#8211;12&#160;h po skončení` a `<b>Pozdní hypo</b> = hodnota pod` a neobsahuje `opožděný pokles`.

**Meze:** Sekce je pevné okno 6 000 znaků. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-30ea4c30fdcb7ee3"></a>
#### 7. Pravidlo po zátěži: dvě věty a diskuse

**ID:** `SYMBOL-30ea4c30fdcb7ee3` · **Funkce:** `159–164` · **Původní název:** `test_pravidlo_zatez_dve_vety_a_diskuse_2026_10_06`

**Příprava:** 2 500 znaků od `Noční hypoglykemie po fyzické zátěži`.

**Požadovaný assert contract:** Úsek obsahuje `NOCNI`, `ZATEZ` a `K diskusi s lékařem &#8212; režim v tréninkové dny` a neobsahuje `Pokles po tréninku`.

**Meze:** Pevné okno znaků. Kontroluje podřetězce vygenerovaného HTML, ne vzhled. Vazba: [CALC-ACTIVITY-GLUCOSE](../../medicina/aktivita-glykemie.md).

<a id="symbol-1e39a16edd7fe3ba"></a>
#### 8. Tabulka CGM: definice pásem hypoglykémie

**ID:** `SYMBOL-1e39a16edd7fe3ba` · **Funkce:** `169–175` · **Původní název:** `test_tabulka_cgm_definice_pasem_hypo_2026_10_06`

**Příprava:** Fixture `html_cs`; čísla z konstant `rh.HYPO_L2_POD_D83` a `rh.HYPO_L1_DO_D83` přes `_c`.

**Požadovaný assert contract:** HTML obsahuje větu o úrovni 1 (od hodnoty `HYPO_L2_POD_D83` do `HYPO_L1_DO_D83` mmol/L) a úrovni 2 (pod `HYPO_L2_POD_D83`); `_cituje` spojí definici úrovně 2 s `L4-01` a dovětek `&#8212; vyžaduje okamžitou akci` s `L4-20`.

**Meze:** Hodnoty konstant test nečte; pásma stránka nehodnotí. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-0e43aaae0442549b"></a>
#### 9. Tabulka CGM: definice pásem hyperglykémie

**ID:** `SYMBOL-0e43aaae0442549b` · **Funkce:** `178–182` · **Původní název:** `test_tabulka_cgm_definice_pasem_hyper_2026_10_06`

**Příprava:** Fixture `html_cs`; čísla z `rh.HYPER_L1_OD_D83` a `rh.TAR2_PRAH_D73` přes `_c`.

**Požadovaný assert contract:** `_cituje` spojí větu o úrovních 1 a 2 hyperglykémie s `L4-01` a `L4-20` a definici úrovně 2 s `L4-01`.

**Meze:** Hodnoty konstant test nečte; pásma stránka nehodnotí. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-4c40f91b18a88c70"></a>
#### 10. Sekce hypoglykémií: definice a okamžitá akce

**ID:** `SYMBOL-4c40f91b18a88c70` · **Funkce:** `185–191` · **Původní název:** `test_sekce_hypo_definice_a_okamzita_akce_2026_10_06`

**Příprava:** Úsek od věty o příhodě (pod 3,9 mmol/l po dobu aspoň 15 minut) po nejbližší `</div>`.

**Požadovaný assert contract:** Úsek obsahuje `Hypoglykemie úroveň 1 =`, `. Úroveň 2 vyžaduje okamžitou akci` (`_cituje` s `L4-20`) a `NOCNI` a neobsahuje `sympt. hypo`.

**Meze:** Definici příhody (3,9 mmol/l, 15 min) test bere jako kotvu textu; stránka ji nehodnotí. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-4c9edb43ad5fa1d5"></a>
#### 11. Čísla pásem se berou z konstant

**ID:** `SYMBOL-4c9edb43ad5fa1d5` · **Funkce:** `194–197` · **Původní název:** `test_cisla_pasem_z_konstant_2026_10_06`

**Příprava:** Fixture `monkeypatch` nastaví `rh.HYPO_L1_DO_D83` na 3,7 (jen po dobu testu); nové `_render("cs")`.

**Požadovaný assert contract:** HTML obsahuje rozsah od hodnoty `HYPO_L2_POD_D83` do `3,7 mmol/L`.

**Meze:** Ověřuje jen jednu konstantu. Vazba: [CALC-BANDS](../../medicina/statistiky.md).

<a id="symbol-125725d7ec7c5aa2"></a>
#### 12. Souhrn TIR pod cílem žlutě, ne červeně

**ID:** `SYMBOL-125725d7ec7c5aa2` · **Funkce:** `202–209` · **Původní název:** `test_tir_pod_cilem_zlute_ne_cervene_2026_10_06`

**Příprava:** `_render("cs", tir=60.0)`.

**Požadovaný assert contract:** HTML obsahuje poznámku třídy `note tirmiss` s textem `TIR 60,0% — pod cílem`, neobsahuje poznámku `note bad` začínající `TIR`, obsahuje pravidlo CSS `.note.tirmiss` s barvou `rh.TIR_NESPLNUJE_BARVA_D72`, ta se rovná `#F9A825`, a poznámka `note bad` u nízké glykémie zůstává.

**Meze:** Komentář 1432 uvádí desetinnou čárku. Souvislost s [`_tir_barva_d72`](../backend/report-prahy.md#symbol-d360486df4483ce8) uvádí jen docstring modulu. Barvy stránka nehodnotí. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-c12fdf24a0f3d6ed"></a>
#### 13. Splněný cíl TIR zůstává zeleně

**ID:** `SYMBOL-c12fdf24a0f3d6ed` · **Funkce:** `212–214` · **Původní název:** `test_tir_splnuje_cil_zustava_zelene_2026_10_06`

**Příprava:** Fixture `html_cs` (TIR 80 %).

**Požadovaný assert contract:** HTML obsahuje poznámku `note good` s textem `TIR 80,0% — splňuje cíl` a neobsahuje `note tirmiss`.

**Meze:** Mez splnění cíle test nečte. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

<a id="symbol-f874be1944277513"></a>
#### 14. Anglický report bez češtiny

**ID:** `SYMBOL-f874be1944277513` · **Funkce:** `219–229` · **Původní název:** `test_anglicky_report_bez_cestiny_2026_10_06`

**Příprava:** Fixture `html_en`.

**Požadovaný assert contract:** `_czech_hits` je prázdné; HTML obsahuje 11 anglických kotev (věty `NOCNI_EN` a `ZATEZ_EN`, definice úrovní hypo a hyperglykémie, okamžitou akci, noc 00:00–05:59, větu o CGM křivce a diskusi o tréninkových dnech); `_sup_za(html_en, NOCNI_EN)` nevrací žádné `None` a HTML neobsahuje `režim v tréninkové`.

**Meze:** `_sup_za` a `_czech_hits` se zde nečetly. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-e134382abd929a5f"></a>
#### 15. Anglický souhrn TIR pod cílem žlutě

**ID:** `SYMBOL-e134382abd929a5f` · **Funkce:** `232–235` · **Původní název:** `test_anglicky_tir_pod_cilem_zlute_2026_10_06`

**Příprava:** `_render("en", tir=60.0)`.

**Požadovaný assert contract:** HTML obsahuje `<div class="note tirmiss">TIR 60.0%` a `_czech_hits` je prázdné.

**Meze:** Barvu nekontroluje. Helper `_czech_hits` je z jiného testového modulu a zde se nečetl. Vazba: [CALC-REPORT-PRAHY](../../medicina/report-prahy.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-d8-3-nocni-hypo-zatez-pasma-2026-10-06"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_d8_3_nocni_hypo_zatez_pasma_2026_10_06.py` · **Umístění:** `1–235` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (D8-3, 6. 10. 2026, T-12 až T-14) odkazuje na zadání v `docs/audit-overeni-2026-10-02/`: věty o noční hypoglykémii v nočním profilu, sekci hypoglykémií, pravidle po zátěži a sekci aktivit se nahrazují větou „Noční hypoglykemie bývá bez příznaku“ s citací L5-46 a větou o riziku opožděné hypoglykémie po intenzivní zátěži s citací L4-22b; okno 4–12 h zůstává jen jako definice počítání; popisy pásem v tabulce CGM jsou jen definice (L4-01), u úrovně 2 s dovětkem o okamžité akci a citací L4-20; doplněk D7-2: souhrn „TIR X % — pod cílem“ žlutě (`#F9A825`). Věta „dnes spadne, po opravě projde“ popisuje stav při vzniku testu. Importuje `re`, `er`, `rh` a z jiných testových modulů `_cituje` a `_sup_za` (`tests.test_d8_2_citace_2026_10_06`), `_czech_hits` (`tests.test_report_en_p3b_2026_09_28`) a `_dense_heatmap` (`tests.test_report_no_false_reassurance_2026_08`); ty se zde nečetly. Konstanty: `ZAKAZANE_CS` (15 českých frází), `ZAKAZANE_EN` (10 anglických), `NOCNI`, `NOCNI_EN`, `ZATEZ` a `ZATEZ_EN`; zakázané fráze se zde neopisují. Nemá `pytestmark` ani asynchronní testy.

<a id="symbol-2df7d781a20b3577"></a>
#### `_c`

**ID:** `SYMBOL-2df7d781a20b3577` · **Umístění:** `61–62` · **Role:** pomocná definice

Vstup: číslo. Vrátí výsledek [`_cislo_cz_d73`](../backend/jazyk-reportu.md#symbol-23cd16add1dc5e0e) (český zápis čísla). Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 15 případů modulu (č. 8, 9, 11).

<a id="symbol-23bb61f783d1ada6"></a>
#### `_render`

**ID:** `SYMBOL-23bb61f783d1ada6` · **Umístění:** `65–99` · **Role:** pomocná definice

Vstupy `locale` (výchozí `cs`) a klíčová `tir` (%, výchozí 80,0), `tbr1` (5,0), `tbr2` (1,5) a `tar2` (6,0). Docstring: report s noční hypo po zátěži (pravidlo), sekcí aktivit, sekcí hypoglykémií a tabulkou CGM statistik. `advanced`: cíl 3,9–10,0 mmol/l, 3 hypo (1 noční, 1 úrovně 2), heatmapa z `_dense_heatmap()` a aktivity (2 aktivity, okno po aktivitě 360 min, pozdní okno 240–720 min, práh 3,9 mmol/l, 1 pozdní a 1 noční pozdní hypo, aerobní zátěž). CGM data: TAR1 = 100 − `tir` − `tbr1`, 4 000 čtení, průměr 7,5 mmol/l, aktivní senzor 95 %; období 14 dní ke skutečnému aktuálnímu času UTC. Vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Bez účinků. Podle výskytu jména ve zdroji ho používá 3 z 15 případů modulu (č. 11, 12, 15); dále helpery [`html_cs`](#symbol-6857e67175c05d3e), [`html_en`](#symbol-852b65b772c5d637).

<a id="symbol-6857e67175c05d3e"></a>
#### `html_cs`

**ID:** `SYMBOL-6857e67175c05d3e` · **Umístění:** `103–104` · **Dekorátor:** ř. 102 · **Role:** pomocná definice

Fixture s rozsahem `module`: vrátí `_render("cs")` jednou pro celý modul; pytest ji předá podle jména parametru. Podle výskytu jména ve zdroji ho používá 10 z 15 případů modulu (č. 1, 3, 4, 5, 6, 7, 8, 9, 10, 13).

<a id="symbol-852b65b772c5d637"></a>
#### `html_en`

**ID:** `SYMBOL-852b65b772c5d637` · **Umístění:** `108–109` · **Dekorátor:** ř. 107 · **Role:** pomocná definice

Fixture s rozsahem `module`: vrátí `_render("en")` jednou pro celý modul; pytest ji předá podle jména parametru. Podle výskytu jména ve zdroji ho používá 2 z 15 případů modulu (č. 2, 14).

## Modul 7: `test_dexcom_504_je_prechodna_chyba_2026_09_19.py`

**Zdroj:** `backend/tests/test_dexcom_504_je_prechodna_chyba_2026_09_19.py`

Serverový modul (backlog #83) hlídá, že HTTP 504 a podobné odpovědi brány od Dexcom Share jsou přechodná chyba, zatímco špatné heslo, neznámý kód a 403 zůstávají trvalé, a že celá cesta [`DexcomShareService.sync_from_db`](../backend/dexcom-share-provider.md#SYMBOL-a221095851d5983a) zapíše přechodné selhání jako varování bez telemetrie. Výjimky test neskládá ručně: helper `_pydexcom_error` nechá skutečné `Dexcom._post` knihovny pydexcom přebalit podvrženou `requests.Response` z `_response`. Klasifikaci provádějí [`_is_transient_fetch_error`](../backend/dexcom-share-provider.md#SYMBOL-419971bcdfb0bb4b) a [`_upstream_http_status`](../backend/dexcom-share-provider.md#SYMBOL-67d4bd819a26c784). Síť test nepoužívá; `_session.post` nahrazuje vnořená lambda. Alarmovou cestu stránka jen popisuje. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul přepisuje fixture `setup_schema` na prázdnou.

### Dohledatelné test cases

<a id="symbol-c36b7ad87c58e0f9"></a>
#### 1. Holé tělo od brány je přechodná chyba

**ID:** `SYMBOL-c36b7ad87c58e0f9` · **Funkce:** `84–91` · **Dekorátor:** ř. 83 · **Původní název:** `test_a_hole_telo_od_brany_je_prechodne`

**Příprava:** Parametrizace 4 instancí stavu 504, 502, 503 a 429; tělo `error code: <stav>`; výjimka z `_pydexcom_error`.

**Požadovaný assert contract:** Výjimka je `ServerError`, její `__cause__` je `requests.JSONDecodeError`, [`_is_transient_fetch_error`](../backend/dexcom-share-provider.md#SYMBOL-419971bcdfb0bb4b) vrací `True` a [`_upstream_http_status`](../backend/dexcom-share-provider.md#SYMBOL-67d4bd819a26c784) vrací zadaný stav.

**Meze:** Komentář: pojistka, že test reprodukuje produkci. Chování pydexcom závisí na verzi nainstalované při běhu; ta se zde nezjišťovala. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-a08c18893d1b0305"></a>
#### 2. Tělo bez rozpoznatelného stavu je pořád přechodné

**ID:** `SYMBOL-a08c18893d1b0305` · **Funkce:** `94–99` · **Původní název:** `test_a_hole_telo_bez_rozpoznatelneho_stavu_je_porad_prechodne`

**Příprava:** Stav 503 a jako tělo HTML stránka údržby.

**Požadovaný assert contract:** Stav z výjimky je `None` a chyba je přechodná (`True`).

**Meze:** Docstring: aplikace, která chce říct něco trvalého, mluví JSONem. Stránka to nehodnotí. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-fd8bbbbe12658130"></a>
#### 3. JSON chyba se stavem 500 je přechodná

**ID:** `SYMBOL-fd8bbbbe12658130` · **Funkce:** `106–117` · **Původní název:** `test_b_json_chyba_s_500_je_prechodna`

**Příprava:** Stav 500 a JSON tělo s časem, cestou Share API a `status` 500 (komentář: tvar z `app_error_log` 11. 9. 2026).

**Požadovaný assert contract:** Výjimka je `ServerError`, `__cause__` je `requests.HTTPError`, stav je 500 a chyba je přechodná.

**Meze:** Z řady 5xx jen stav 500. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-3ac5e80a4689a2ff"></a>
#### 4. Špatné heslo zůstává trvalá chyba

**ID:** `SYMBOL-3ac5e80a4689a2ff` · **Funkce:** `124–130` · **Původní název:** `test_c_spatne_heslo_zustava_trvale`

**Příprava:** Stav 500 a JSON s kódem `AccountPasswordInvalid`.

**Požadovaný assert contract:** Výjimka je `AccountError` a chyba není přechodná (`False`).

**Meze:** Komentář: Dexcom posílá 500 i u špatného hesla a stav nesmí přebít rozpoznanou chybu přihlášení. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-386ef589a970a668"></a>
#### 5. Neznámý kód od Dexcomu zůstává trvalý

**ID:** `SYMBOL-386ef589a970a668` · **Funkce:** `133–137` · **Původní název:** `test_c_neznamy_kod_od_dexcomu_zustava_trvaly`

**Příprava:** Stav 400 a JSON s neznámým kódem `SSO_SomethingNew`.

**Požadovaný assert contract:** Výjimka je `ServerError` a chyba není přechodná.

**Meze:** Jen jeden neznámý kód. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-887a667e624dfdbf"></a>
#### 6. JSON bez kódu se stavem 403 zůstává trvalý

**ID:** `SYMBOL-887a667e624dfdbf` · **Funkce:** `140–146` · **Původní název:** `test_c_json_bez_kodu_s_403_zustava_trvale`

**Příprava:** Stav 403 a JSON bez kódu se `status` 403; docstring: produkce 11. 9. na `LoginPublisherAccountById`.

**Požadovaný assert contract:** Stav z výjimky je 403 a chyba není přechodná.

**Meze:** Typ výjimky nekontroluje. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-6805a8f53196d6f2"></a>
#### 7. Obyčejná chyba kódu zůstává trvalá

**ID:** `SYMBOL-6805a8f53196d6f2` · **Funkce:** `149–151` · **Původní název:** `test_c_obycejna_chyba_kodu_zustava_trvala`

**Příprava:** Výjimky `ValueError` a `KeyError` vytvořené přímo, bez pydexcom.

**Požadovaný assert contract:** Ani jedna není přechodná.

**Meze:** Jen dva typy výjimek. Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-7e4f9a94e25fffa6"></a>
#### 8. Odpověď 504 projde pollerem jako varování bez telemetrie

**ID:** `SYMBOL-7e4f9a94e25fffa6` · **Funkce:** `190–218` · **Dekorátor:** ř. 189 · **Původní název:** `test_d_504_projde_pollerem_jako_warning_bez_telemetrie`

**Příprava:** Asynchronní případ. `_service_and_conn`; výjimka 504 z `_pydexcom_error` s tělem `GATEWAY_BODY_504`; `monkeypatch` nahradí `DexcomShareService._fetch_readings` vnořenou funkcí `_raise` jako `staticmethod` a `svc.logger` instancí `_Logger`.

**Požadovaný assert contract:** [`DexcomShareService.sync_from_db`](../backend/dexcom-share-provider.md#SYMBOL-a221095851d5983a) pro uživatele 7 vrátí `{"status": "error", "reason": "ServerError"}`, spojení zůstane aktivní a v záznamu je právě jedna událost `dexcom.fetch_failed` úrovně `warning` s `transient is True`, `telemetry is False`, `http_status == 504` a `error == "ServerError"`.

**Meze:** Komentáře: návrat používá `tasks/dexcom_sync.py` a `telemetry=False` drží řádek mimo `app_error_log` (`utils/logging_telemetry.py`); tyto soubory se zde nečetly. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

<a id="symbol-b99a0db91346f8ba"></a>
#### 9. Špatné heslo projde pollerem jako chyba

**ID:** `SYMBOL-b99a0db91346f8ba` · **Funkce:** `222–243` · **Dekorátor:** ř. 221 · **Původní název:** `test_d_spatne_heslo_projde_pollerem_jako_error`

**Příprava:** Asynchronní případ; příprava jako případ 8, výjimka špatného hesla (stav 500, `AccountPasswordInvalid`).

**Požadovaný assert contract:** Právě jedna událost `dexcom.fetch_failed` úrovně `error` s `transient is False` a bez klíče `telemetry`.

**Meze:** Návrat ani stav spojení nekontroluje. Docstring: pojistka, aby se ztišení nerozšířilo na přihlášení. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: bez CALC karty (případ neověřuje výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-dexcom-504-je-prechodna-chyba-2026-09-19"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dexcom_504_je_prechodna_chyba_2026_09_19.py` · **Umístění:** `1–243` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (backlog #83): 13. 9. 2026 přišla z Dexcomu odpověď HTTP 504 s holým tělem (ne JSON, odpověděla brána) a poller ji zapsal jako trvalé selhání úrovně ERROR, tedy řádek v `app_error_log` a podle docstringu kandidáta na poplach na telefon; správné chování je počkat na další tik. Příčina podle docstringu: pydexcom (od 0.5) přebalí `HTTPError` i `JSONDecodeError` do vlastního `ServerError` a stavový kód je až v `__cause__`. Skupiny A–D: holé tělo 504/502/503/429 je přechodné, JSON chyba s 5xx je přechodná, špatné heslo, neznámý kód a 403 jsou trvalé, celá cesta pollerem dá varování s `telemetry=False`, bez odepsání spojení a s návratem stavu `error`. Importuje `json`, `SimpleNamespace`, `requests`, `Fernet`, `Dexcom`, `AccountError`, `ServerError`, `services.dexcom_share_service` jako `svc` a `DexcomShareService`. Konstanta `GATEWAY_BODY_504` (podle komentáře doslovné tělo z produkčního logu). Nemá `pytestmark`; dva asynchronní případy mají dekorátor `@pytest.mark.asyncio` a `backend/pytest.ini` nastavuje `asyncio_mode = auto`. Příkaz spuštění v docstringu je projektový pokyn, ne zde provedený běh.

<a id="symbol-b252ccb618c9a391"></a>
#### `setup_schema`

**ID:** `SYMBOL-b252ccb618c9a391` · **Umístění:** `51–53` · **Dekorátor:** ř. 50 · **Role:** pomocná definice

Fixture s rozsahem `session`, která jen vrátí řízení; přepisuje stejnojmennou fixture z nečteného `conftest.py` (docstring: testy nepotřebují DB). Žádný případ ji nevolá.

<a id="symbol-873fe351c92a4284"></a>
#### `_response`

**ID:** `SYMBOL-873fe351c92a4284` · **Umístění:** `58–65` · **Role:** pomocná definice

Vstupy: stav HTTP a tělo v bajtech. Vytvoří `requests.Response` se stavem, tělem, kódováním UTF-8, adresou Share API s cestou `x` a důvodem `test`. Nic neposílá. Podle výskytu jména ve zdroji ho žádný z 9 případů modulu nevolá přímo; používají ho helpery [`_pydexcom_error`](#symbol-7f11708928bd0ad2).

<a id="symbol-7f11708928bd0ad2"></a>
#### `_pydexcom_error`

**ID:** `SYMBOL-7f11708928bd0ad2` · **Umístění:** `68–76` · **Role:** pomocná definice

Vstupy: stav a tělo. Vytvoří objekt `Dexcom` bez `__init__` (bez přihlášení), nahradí `_session` objektem, jehož `post` (vnořená lambda) vrátí `_response(status, body)`, nastaví základní adresu Share API a zavolá `_post("/General/LoginPublisherAccountById")` uvnitř `pytest.raises(Exception)`. Vrátí zachycenou výjimku; když `_post` nevyhodí, test selže. Docstring: žádné ruční skládání `ServerError`. Síť nepoužívá. Podle výskytu jména ve zdroji ho používá 8 z 9 případů modulu (č. 1, 2, 3, 4, 5, 6, 8, 9).

<a id="symbol-2e3cc81e450e8620"></a>
#### `_Logger`

**ID:** `SYMBOL-2e3cc81e450e8620` · **Umístění:** `158–170` · **Role:** pomocná definice

Zaznamenávající náhrada loggeru se seznamem `calls` trojic (úroveň, událost, klíčové argumenty). Jména `debug`, `info`, `warning`, `error` a `critical` vrací záznamovou funkci, jiné chybějící jméno vyvolá `AttributeError`. Podle výskytu jména ve zdroji ho používá 2 z 9 případů modulu (č. 8, 9).

<a id="symbol-7cb79c89835c053e"></a>
#### `_Logger.__init__`

**ID:** `SYMBOL-7cb79c89835c053e` · **Umístění:** `159–160` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-2e3cc81e450e8620)

Založí prázdný seznam `calls`.

<a id="symbol-9befc6e8b8c4dc56"></a>
#### `_Logger._rec`

**ID:** `SYMBOL-9befc6e8b8c4dc56` · **Umístění:** `162–165` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-2e3cc81e450e8620)

Vstup: úroveň. Vrátí vnořenou funkci `f`, která zapisuje pod touto úrovní.

<a id="symbol-d573f643dcbfddb9"></a>
#### `_Logger.__getattr__`

**ID:** `SYMBOL-d573f643dcbfddb9` · **Umístění:** `167–170` · **Role:** pomocná definice · **Vlastník:** [`_Logger`](#symbol-2e3cc81e450e8620)

Volá se jen pro chybějící atributy. Pro pět jmen úrovní vrátí `_rec(name)`, jinak vyvolá `AttributeError` se jménem.

<a id="symbol-b6b5f7655b3c4628"></a>
#### `_service_and_conn`

**ID:** `SYMBOL-b6b5f7655b3c4628` · **Umístění:** `173–186` · **Role:** pomocná definice

Vstup: fixture `monkeypatch`. Vygeneruje klíč `Fernet`, vytvoří [`DexcomShareService`](../backend/dexcom-share-provider.md#SYMBOL-882b2c0764e70488) s `db=object()` a tímto klíčem a spojení `SimpleNamespace` (aktivní, region `ous`, jméno a heslo zašifrované přes [`DexcomShareService._encrypt`](../backend/dexcom-share-provider.md#SYMBOL-4058f9c37c5d3cf4); testovací hodnoty se neopisují). Přes `monkeypatch` nahradí [`DexcomShareService._get_connection`](../backend/dexcom-share-provider.md#SYMBOL-f4cf259114db87de) instance vnořenou asynchronní funkcí, která vrátí toto spojení. Vrátí dvojici (služba, spojení). Účinek: dočasná změna instance. Podle výskytu jména ve zdroji ho používá 2 z 9 případů modulu (č. 8, 9).

## Modul 8: `test_dexcom_poller_resilience_2026_08.py`

**Zdroj:** `backend/tests/test_dexcom_poller_resilience_2026_08.py`

Serverový modul hlídá, že převod čtení Dexcom Share na položky ([`DexcomShareService._readings_to_items`](../backend/dexcom-share-provider.md#SYMBOL-933803e2f58a0ea5), statická metoda) zahodí jen vadné čtení a nezastaví celý tik. Čtení jsou objekty `_FakeReading` s časem relativním ke skutečnému aktuálnímu času UTC z `_utc` (minuty, záporné = minulost); glykémie je v mmol/l, mg/dl = mmol × 18,0. Podle docstringu je serverový poller pro uživatele jen s Dexcomem jediným dodavatelem dat pro noční alarmy při zavřené aplikaci; alarmovou cestu stránka jen popisuje. Databázi modul nepoužívá. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu (N2/N4) a v tomto balíku se nečetl; případné fixture z něj, které pytest použije automaticky, tento popis nezná. Popis přípravy vychází jen z volání v testu a z docstringu. Modul fixture `setup_schema` nepřepisuje.

### Dohledatelné test cases

<a id="symbol-dd4b83bcdf71b3ce"></a>
#### 1. Čtení z budoucnosti se zahodí, tik pokračuje

**ID:** `SYMBOL-dd4b83bcdf71b3ce` · **Funkce:** `53–65` · **Zmrazený rozsah (historie):** `48–60` · **Původní název:** `test_future_reading_is_dropped_not_fatal`

**Příprava:** Tři čtení: 5,4 mmol/l před 10 min, 6,1 mmol/l za 120 min (komentář: rozbité hodiny přijímače) a 5,6 mmol/l před 5 min.

**Požadovaný assert contract:** [`DexcomShareService._readings_to_items`](../backend/dexcom-share-provider.md#SYMBOL-933803e2f58a0ea5) vrátí 2 položky s hodnotami 5,4 a 5,6 (zaokrouhleno na 2 místa) a stejný počet metadat jako položek.

**Meze:** Hranici 15 min uvádí jen docstring; test ji nečte. Vazba: [CALC-DEXCOM-NORMALIZATION-GUARDS](../../technika/dexcom-share-provider.md).

<a id="symbol-832f1b66fdb146b1"></a>
#### 2. Všechna čtení z budoucnosti dají prázdný výsledek

**ID:** `SYMBOL-832f1b66fdb146b1` · **Funkce:** `68–79` · **Zmrazený rozsah (historie):** `63–74` · **Původní název:** `test_all_readings_in_future_yields_empty_not_exception`

**Příprava:** Dvě čtení 5,0 a 5,2 mmol/l za 60 a 65 min.

**Požadovaný assert contract:** Položky i metadata jsou prázdné seznamy a nevznikne výjimka.

**Meze:** Docstring: prázdný výsledek umí volající `sync_from_db` zpracovat; to test neověřuje. Vazba: [CALC-DEXCOM-NORMALIZATION-GUARDS](../../technika/dexcom-share-provider.md).

<a id="symbol-c6fc0b64a1de9ab5"></a>
#### 3. Malý předstih hodin se přijme

**ID:** `SYMBOL-c6fc0b64a1de9ab5` · **Funkce:** `82–88` · **Zmrazený rozsah (historie):** `77–83` · **Původní název:** `test_small_clock_skew_still_accepted`

**Příprava:** Jedno čtení 7,3 mmol/l za 2 min.

**Požadovaný assert contract:** Vznikne 1 položka.

**Meze:** Mezi 2 a 60 min netestuje. Vazba: [CALC-DEXCOM-NORMALIZATION-GUARDS](../../technika/dexcom-share-provider.md).

<a id="symbol-9a0a7db6dff72d8e"></a>
#### 4. Hodnoty mimo rozsah a chybějící pole se dál přeskočí

**ID:** `SYMBOL-9a0a7db6dff72d8e` · **Funkce:** `91–105` · **Zmrazený rozsah (historie):** `86–100` · **Původní název:** `test_out_of_range_and_missing_fields_still_skipped`

**Příprava:** Pět čtení: 0,2 mmol/l (komentář: pod rozsahem schématu), 99,0 mmol/l (nad rozsahem), bez razítka, bez hodnoty a jediné validní 5,9 mmol/l před 4 min.

**Požadovaný assert contract:** Vznikne 1 položka s hodnotou 5,9 a 1 záznam metadat.

**Meze:** Meze schématu se zde nečetly. Vazba: [CALC-DEXCOM-NORMALIZATION-GUARDS](../../technika/dexcom-share-provider.md).

<a id="symbol-10923b2cf4da9d4e"></a>
#### 5. Idempotenční klíč beze změny

**ID:** `SYMBOL-10923b2cf4da9d4e` · **Funkce:** `108–114` · **Zmrazený rozsah (historie):** `103–109` · **Původní název:** `test_idempotency_key_unchanged`

**Příprava:** Jedno čtení 6,0 mmol/l před 7 min.

**Požadovaný assert contract:** Klíč první položky je `dexcom_` a celé sekundy epochy času čtení a zdroj je `dexcom_share`.

**Meze:** Docstring: mobil i server na klíči deduplikují; to test neověřuje. Vazba: [CALC-DEXCOM-EPOCH-IDENTITY](../../technika/dexcom-share-provider.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-dexcom-poller-resilience-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_dexcom_poller_resilience_2026_08.py` · **Umístění:** `1–114` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (30. 8. 2026): hlášení z provozu o opožděných notifikacích u uživatele s jediným CGM zdrojem Dexcom. Podle docstringu telefon takového uživatele bere CGM data ze serveru (`GET /glucose/readings/`), takže serverový poller je jediným dodavatelem dat pro noční alarmy při zavřené aplikaci. Od 28. 8. 2026 má schéma položky validátor, že razítko nesmí být víc než 15 min v budoucnosti; `_readings_to_items` tehdy tvořilo schéma mimo `try`, takže jedno vadné čtení vyhodilo `ValidationError` a zahodil se celý tik. Libre poller podle docstringu tuto pojistku měl od začátku. Kromě `from __future__ import annotations` importuje jen `datetime`, `timedelta` a `timezone` z modulu `datetime` a `DexcomShareService`. Nemá `pytestmark`, asynchronní testy ani přepis `setup_schema`.

<a id="symbol-52d344bd8d4bee42"></a>
#### `_FakeReading`

**ID:** `SYMBOL-52d344bd8d4bee42` · **Umístění:** `33–46` · **Zmrazený rozsah (historie):** `33–41` · **Role:** pomocná definice

Minimální náhrada `GlucoseReading` z pydexcom (docstring). Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

<a id="symbol-f493ba40f7cc490e"></a>
#### `_FakeReading.__init__`

**ID:** `SYMBOL-f493ba40f7cc490e` · **Umístění:** `36–46` · **Zmrazený rozsah (historie):** `36–41` · **Role:** pomocná definice · **Vlastník:** [`_FakeReading`](#symbol-52d344bd8d4bee42)

Vstupy: čas, hodnota v mmol/l, volitelně mg/dl a směr trendu (výchozí `Flat`). Uloží čas a `mmol_l`; když mg/dl chybí a mmol ne, dopočte mg/dl = mmol × 18,0 a uloží je do `value`. Bez mmol zůstane `value` `None`. Komentář (27. 10. 2026): hodnota se počítá z mg/dl, proto musí být falešné čtení konzistentní (dřív pevných 100).

<a id="symbol-f6a0d3fe32064748"></a>
#### `_utc`

**ID:** `SYMBOL-f6a0d3fe32064748` · **Umístění:** `49–50` · **Zmrazený rozsah (historie):** `44–45` · **Role:** pomocná definice

Vstup: minuty od teď. Vrátí skutečný aktuální čas UTC posunutý o zadané minuty; výsledek závisí na hodinách stroje. Podle výskytu jména ve zdroji ho používá všech 5 případů modulu.

## Dohledatelnost vnořených funkcí

Vnořené funkce a lambdy nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-f6358f0fa484f3ce"></a>`SYMBOL-f6358f0fa484f3ce` · 70–70 | `_libre.lambda#1`, funkce hodnoty `value_fn` proudu Libre | [helper `_libre`](#symbol-2a72471b4ddccdb8) | Vstup: index i. Vrátí 7,0 + offset + 0,5 × ((i mod 120) / 120) mmol/l s `offset` z uzávěru. |
| <a id="symbol-2f710d5ad23eb61e"></a>`SYMBOL-2f710d5ad23eb61e` · 76–76 | `_dexcom.lambda#1`, funkce hodnoty `value_fn` proudu Dexcom | [helper `_dexcom`](#symbol-bcbbb27fc6713c23) | Vstup: index i. Vrátí 7,0 + offset + 0,5 × (((i × 5) mod 120) / 120) mmol/l s `offset` z uzávěru. |
| <a id="symbol-ca5cd396d687cd0e"></a>`SYMBOL-ca5cd396d687cd0e` · 203–203 | `test_neshoda_v_hypoglykemii.lambda#1`, funkce hodnoty proudu Libre | [případ 1.13 `test_neshoda_v_hypoglykemii`](#symbol-daaebdb77eb5d338) | Index ignoruje a vrátí 4,2 mmol/l. |
| <a id="symbol-58b5ce54120459b8"></a>`SYMBOL-58b5ce54120459b8` · 204–204 | `test_neshoda_v_hypoglykemii.lambda#2`, funkce hodnoty proudu Dexcom | [případ 1.13 `test_neshoda_v_hypoglykemii`](#symbol-daaebdb77eb5d338) | Index ignoruje a vrátí 3,5 mmol/l. |
| <a id="symbol-a6221317ffdcbd74"></a>`SYMBOL-a6221317ffdcbd74` · 72–72 | `_pydexcom_error.lambda#1`, náhrada `_session.post` | [helper `_pydexcom_error`](#symbol-7f11708928bd0ad2) | Libovolné argumenty ignoruje a vrátí `_response(status, body)` se stavem a tělem z uzávěru. |
| <a id="symbol-13a22e4bc9166b8e"></a>`SYMBOL-13a22e4bc9166b8e` · 163–164 | `_Logger._rec.f`, záznamová funkce úrovně | [helper `_Logger._rec`](#symbol-9befc6e8b8c4dc56) | Vstupy: událost a klíčové argumenty. Připíše trojici (úroveň, událost, argumenty) do `calls` vlastníka. |
| <a id="symbol-1bbdd4acd8eb7267"></a>`SYMBOL-1bbdd4acd8eb7267` · 182–183 | `_service_and_conn._get_connection`, náhrada `_get_connection` | [helper `_service_and_conn`](#symbol-b6b5f7655b3c4628) | Asynchronní funkce: `user_id` ignoruje a vrátí připravené spojení. |
| <a id="symbol-61c20c58d6bb4f87"></a>`SYMBOL-61c20c58d6bb4f87` · 194–195 | `test_d_504_projde_pollerem_jako_warning_bez_telemetrie._raise`, náhrada `_fetch_readings` | [případ 7.8 `test_d_504_projde_pollerem_jako_warning_bez_telemetrie`](#symbol-7e4f9a94e25fffa6) | Libovolné argumenty ignoruje a vyvolá připravenou výjimku 504. Test ji dosadí jako `staticmethod`. |
| <a id="symbol-b661b1a28c75c6d1"></a>`SYMBOL-b661b1a28c75c6d1` · 229–230 | `test_d_spatne_heslo_projde_pollerem_jako_error._raise`, náhrada `_fetch_readings` | [případ 7.9 `test_d_spatne_heslo_projde_pollerem_jako_error`](#symbol-b99a0db91346f8ba) | Libovolné argumenty ignoruje a vyvolá připravenou výjimku špatného hesla. Test ji dosadí jako `staticmethod`. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „nikdy“, „všude“ nebo „bez češtiny“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, zadáních auditu a dřívějším stavu kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. U modulu `test_dexcom_poller_resilience_2026_08.py` se zmrazené rozsahy registru liší (`_FakeReading.__init__` je na HEAD o pět řádků delší, pozdější definice se posunuly o pět řádků); jsou uvedené jen jako historie, identita stojí na souboru, jménu a druhu. Přiřazení všech 186 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta, knihovnu pydexcom, fixture `backend/tests/conftest.py` ani zařízení. Jiné testové moduly, ze kterých se importují helpery (`_czech_hits`, `_cituje`, `_sup_za`, `_dense_heatmap`), a produkční moduly služeb, routerů a šablony reportu se zde nově nečetly; odkazy vedou na jejich přijaté reference. Hodnoty produkčních konstant (prahy, barvy, okna) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
