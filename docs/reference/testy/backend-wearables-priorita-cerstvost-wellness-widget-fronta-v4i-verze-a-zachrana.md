# Testy backendu: priorita a čerstvost wearables, individuální 100 %, wellness, fronta a statistiky widgetu, verze widgetu a idempotence záchrany

**Vlastník oblasti:** vývoj / serverové testy wearables, wellness, Garmin widgetu a záchrany: priorita zdrojů, čerstvost a tři stavy, individuální 100 %, denní a souhrnné wellness, fronta a statistiky widgetu, verze widgetu, idempotence léčby hypoglykémie a 0 g sacharidů.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `55b361347` (testy a zdroj shodné s `472c9978d`). Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_wearables_individual_100_2026_09_09.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_wearable_source_priority_2026_08.py` | `d69b7c5241a120ede09949b18e59f8571edadaeec248497053abd22ba2a511a8` | 256 |
| `backend/tests/test_wearables_freshness_2026_09.py` | `86affb48b8df850b21db051c38c302b127a0b453b6d50b36336f198007c624b9` | 409 |
| `backend/tests/test_wearables_individual_100_2026_09_09.py` | `e9569cb04dbac2d14e867d7cc9347bb499a66fb881926855c4dfe214390ee4af` | 668 |
| `backend/tests/test_wellness_db_2026_08.py` | `2277fbb81f1208b0298711d18bdd4b307d9badbcf9d4d2c6e92972ac2008c47c` | 100 |
| `backend/tests/test_wellness_prague_2026_07.py` | `4fb9b98a7549e8b6b52b1c87fc81dcdc9578d59747e9c0aeec2aa61efb1a544b` | 264 |
| `backend/tests/test_wellness_tir_scale_2026_09_18.py` | `2cf557c84cae97ab6022ff1ec243f83e559fba028c35cbf01a1a2e9376d1cfb5` | 149 |
| `backend/tests/test_widget_oom_fronta_2026_09_30.py` | `edc1387a1282538db3e8eb27e63b2963c7ac435a352a4533bd9c704b3972592d` | 553 |
| `backend/tests/test_widget_v4i_2026_09_2x.py` | `5aadd20f991b3988fe50b92e6165d102b674f9c94c6b814eacce67e815c3357b` | 497 |
| `backend/tests/test_widget_version_sync_2026_09_07.py` | `237aa1b90b6cdf6083c5e3ca752685d36ced9ba27d4b8ea187cdd6bfb7cbec2c` | 155 |
| `backend/tests/test_zachrana_idempotence_2026_09_2x.py` | `6dcffc173674d2955ced29357f6b029677f824e65eb14ef616f3c526c204db29` | 286 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Priorita wearables](../backend/priorita-wearables.md) · [Registr wearables](../backend/registr-wearables.md) · [Wellness v reportu](../backend/report-wellness.md) · [Statické pojistky widgetu](../vyvoj/widget-staticke-pojistky.md) · [Léčba hypoglykémie](../backend/lecba-hypo.md)

Deset serverových testových modulů ze srpna až září 2026 hlídá výběr a čerstvost dat z hodinek a prstenu, pravidlo „sbírá / nesbírá / data chybí“, denní a souhrnné Wellness Score, strukturu zdrojů Garmin widgetu (fronta v pozadí, statistiky, IOB na glance, verze) a idempotentní zápis léčby hypoglykémie. Tři moduly pracují s testovací databází, ostatní s atrapami nebo nad textem zdrojů widgetu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

## Co testy říkají o wearables, wellness, widgetu a záchraně

Testy nedokládají, že hodnoty z hodinek, skóre nebo widget jsou klinicky správné ani že widget na hodinkách běží. Dokládají jen, co volané funkce vrátí nad syntetickými daty, co odpoví API nad testovací databází a jaký tvar mají zdroje widgetu jako text. Příklady:

- [Modul 1, případ 1](#symbol-97ca790476072f4f): kroky dvou zdrojů za týž den se nesčítají a den jen s telefonem se neztratí.
- [Modul 2, případ 1](#symbol-fd3326bef945797e): stáří dat Oury se měří od dat, ne od vložení řádku.
- [Modul 2, případ 9](#symbol-e7b7909af4bcd640): mrtvý token Oury přepne radu na „připoj znovu“.
- [Modul 3, případ 1](#symbol-d9d230bce8136118): kvalita dat wearables má 100 % v nejlepším dni pacienta.
- [Modul 3, případ 16](#symbol-2acbd05d915fb209): report bez wearables nechá nadpisy a napíše „Tato data pacient nesbírá“.
- [Modul 4, případ 1](#symbol-6c735a20f30f7f3b): měření ve 23:30 UTC patří do následujícího pražského dne.
- [Modul 6, případ 1](#symbol-d1bce84897012258): Wellness Score dostává mezinárodní TIR, ne TIR za cílem pacienta.
- [Modul 7, případ 5](#symbol-f97ee16cd616eeca): widget zapíše razítko fáze těsně před uložením fronty.
- [Modul 8, případ 1](#symbol-56f2fb7495285034): nula IOB stará 30 min se na glance neskryje.
- [Modul 9, případ 1](#symbol-3a28693e440febe0): verze widgetu v manifestu a v kódu se shodují.
- [Modul 10, případ 1](#symbol-e4cb62ea5297d2d9): opakovaný zápis léčby se stejným klíčem nezaloží druhý záznam.
- [Modul 10, případ 15](#symbol-48da2ecc0b333b48): jídlo s 0 g sacharidů se uloží jako 0, ne jako neznámá hodnota.

Produkční služby, routery, renderer a zdroje widgetu se zde nečetly; odkazy vedou na jejich přijaté reference. Tvrzení docstringů o tom, co „dnes spadne“, popisují stav před opravou; test ho nedokládá.

V souborech je 252 evidovaných identit: 148 terminálních test cases, 92 vlastních pomocných definic (61 definic nejvyšší úrovně včetně fixture a tříd, 20 metod tříd a 11 pojmenovaných vnořených funkcí a tříd uvnitř případů nebo helperů), 1 vnořená lambda (1 v případech, 0 v helperech) a 10 registračních kořenů (každý modul jako celek). K tomu je 1 místo čtení konfigurace (proměnná prostředí na úrovni modulu 7). Každá identita má níže vlastní kotvu a vlastní popis. Všechny zmrazené identity na revizi `55b361347` existují. Žádný současný symbol není nový mimo inventář; 13 současných symbolů modulu 7 (šest helperů a sedm případů) má už přijatou dokumentaci na jiné stránce a není součástí této dávky.

## Jednotky a vazba na výpočetní karty

Glykémie je v mmol/l, TIR a podíly v %, kvalita dat wearables v % nejlepšího dne pacienta, stáří v minutách a hodinách, délka spánku v sekundách, sacharidy v gramech a Wellness Score v bodech. Čísla v testech jsou syntetická vstupní data nebo očekávané výsledky; dokládají, co program podle testu vrátí, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

- [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md) — výběr denní hodnoty podle priority zdrojů (modul 1).
- [CALC-OURA-TOKEN-VALIDITY](../../technika/oura-provider-auth.md) — platnost tokenu Oury a rada „připoj znovu“ (modul 2).
- [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md) — pokrytí wearables a výzva k akci (moduly 2 a 3).
- [CALC-PROACTIVE-RECOVERY](../../medicina/proaktivni-signaly.md) a [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md) — zotavení a ukazatele nemoci nad čerstvými daty (modul 2).
- [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md) — kvalita dat wearables (modul 3).
- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md) — Wellness Score za období (moduly 3 a 6).
- [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md) — denní Wellness Score (moduly 4 a 5).
- [CALC-GARMIN-COLLECT-QUEUE-CAP](../../technika/garmin-sber-fronta-kurzory.md) a [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md) a [CALC-GARMIN-COLLECT-ACK-CLEAR](../../technika/garmin-sber-fronta-kurzory.md) — strop fronty, náprava po pádu a mazání odeslaných vzorků ve widgetu (modul 7).
- [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md) a [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md) — řádek IOB na glance a stáří statistik v popředí widgetu (modul 8).

Případy nad strukturou zdrojů, texty, odpověďmi API, schématy, migrací a verzí karty nemají a uvádějí důvod bez karty. Komentáře a docstringy testů uvádějí záměr a historii změn. Jde o tvrzení autora testu, ne o výsledek této reference. Kde komentář odporuje kódu, platí kód.

## Modul 1: `test_wearable_source_priority_2026_08.py`

**Zdroj:** `backend/tests/test_wearable_source_priority_2026_08.py`

Serverový modul hlídá podle docstringu jedno pravidlo priority zdrojů wearables pro všechny čtenáře: kroky se nesčítají, volba uživatele posune zdroj na první místo bez ztráty zálohy, každá hodnota nese zdroj, report rozhoduje stejnou službou a spánek a HRV mají podle docstringu zůstat na Ouře. Volá službu `services.wearable_source_priority` (importovanou jako `wp`) bez databáze; odpovědi dotazů podává falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) v pořadí volání `execute`. Pevná data jsou 20., 21. a 22. 8. 2026 (`D1` až `D3`). Před importem služby modul nastaví přes `os.environ.setdefault` tři proměnné prostředí (`DATABASE_URL`, `JWT_SECRET_KEY`, `ADMIN_PASSWORD`) na syntetické hodnoty; ty se neopisují. Vlastní fixture [`setup_schema`](#symbol-162fe5a08fb8b305) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Osm asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-97ca790476072f4f"></a>
#### 1. Kroky dvou zdrojů za týž den se nesčítají

**ID:** `SYMBOL-97ca790476072f4f` · **Funkce:** `79–95` · **Původní název:** `test_steps_never_summed_when_both_sources_report_same_day`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) s odpověďmi Garmin (D1 8000, D2 9000) a Health Connect (D1 7500, D2 8800, D3 6000); [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro metriku `steps` za D1 až D3.

**Požadovaný assert contract:** D1 má hodnotu 8000 ze zdroje `garmin`, D2 má 9000 a D3 má 6000 ze zdroje `health_connect` (podle komentáře se den jen s telefonem nesmí ztratit). Žádná vrácená hodnota není 15500 ani 17800 (součty obou zdrojů).

**Meze:** Případ vylučuje jen tyto dva konkrétní součty; jiné kombinace nekontroluje. Pořadí dotazů určuje služba, atrapa jen vrací dávky v pořadí volání. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-50e58875174dcbdd"></a>
#### 2. Kroky mají právě dva zdroje v pořadí Garmin, Health Connect

**ID:** `SYMBOL-50e58875174dcbdd` · **Funkce:** `98–103` · **Původní název:** `test_steps_registry_has_no_additive_path`

**Příprava:** [`sources_for`](../backend/priorita-wearables.md#symbol-2cf941c4274f4240) pro `steps`.

**Požadovaný assert contract:** Seznam zdrojů je přesně `garmin`, `health_connect`.

**Meze:** Docstring popisuje strukturální pojistku proti třetímu zdroji; případ kontroluje jen seznam, ne jiné cesty součtu. Funkce je asynchronní, i když nic neočekává. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-03cccc0474a23a95"></a>
#### 3. Hodnota nese zdroj a jeho popisek

**ID:** `SYMBOL-03cccc0474a23a95` · **Funkce:** `109–113` · **Původní název:** `test_every_value_carries_its_source`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) se třemi dávkami (D1 55.0; D1 48; prázdná); [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro `resting_hr` za den D1.

**Požadovaný assert contract:** Hodnota D1 má zdroj `oura` a `to_json()` vrací `source_label` „Oura Ring“.

**Meze:** Jen jedna metrika a jeden den. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-2e647b5072bc14e2"></a>
#### 4. Rozpad podle zdroje a převládající zdroj

**ID:** `SYMBOL-2e647b5072bc14e2` · **Funkce:** `116–120` · **Původní název:** `test_source_breakdown_and_primary`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) s dávkami (D1 60.0; D2 58 a D3 57; prázdná); [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro `resting_hr` za D1 až D3, potom [`source_breakdown`](../backend/priorita-wearables.md#symbol-7a67322eddd6cf7d) a [`primary_source`](../backend/priorita-wearables.md#symbol-431ab7e1036c6b80).

**Požadovaný assert contract:** Rozpad je `oura` 1 a `garmin` 2; převládající zdroj je `garmin`.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-f3da6ccc0d6a234a"></a>
#### 5. Volba uživatele posune zdroj na první místo a zálohy zůstanou

**ID:** `SYMBOL-f3da6ccc0d6a234a` · **Funkce:** `126–130` · **Původní název:** `test_user_preference_moves_source_first_but_keeps_fallback`

**Příprava:** [`priority_for`](../backend/priorita-wearables.md#symbol-d4fbfe3a72a132f8) pro `resting_hr` s preferencí `hr` = `garmin_ciq`.

**Požadovaný assert contract:** První v pořadí je `garmin` a pořadí jako množina obsahuje `garmin`, `oura` a `health_connect`.

**Meze:** Pořadí záloh za prvním místem případ nekontroluje. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-1e2f24095b20a72f"></a>
#### 6. Vadná preference nic nezmění ani neshodí

**ID:** `SYMBOL-1e2f24095b20a72f` · **Funkce:** `133–138` · **Původní název:** `test_unknown_preference_is_ignored_not_fatal`

**Příprava:** [`priority_for`](../backend/priorita-wearables.md#symbol-d4fbfe3a72a132f8) pro `resting_hr` s osmi vadnými preferencemi (`None`, prázdný slovník, `auto`, číslo 42, neznámé `fitbit`, vnořený blok `cgm`, řetězec a číslo 7).

**Požadovaný assert contract:** Pro každou vrátí totéž pořadí jako [`default_priority`](../backend/priorita-wearables.md#symbol-0ee2f3aaa95b22e3) pro `resting_hr`; žádná nevyvolá výjimku.

**Meze:** Jen metrika `resting_hr`. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-a86f1d14f704d492"></a>
#### 7. Převod preferencí přeskočí vnořený blok CGM

**ID:** `SYMBOL-a86f1d14f704d492` · **Funkce:** `141–146` · **Původní název:** `test_parse_preferences_skips_nested_cgm_block`

**Příprava:** [`parse_preferences`](../backend/priorita-wearables.md#symbol-7e7e577ab8c40650) se slovníkem s `steps` = `garmin_ciq` a vnořeným blokem `cgm`.

**Požadovaný assert contract:** Výsledek je přesně `steps` = `garmin`.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-193bddc0fa38df8a"></a>
#### 8. Preferovaný zdroj nesmaže dny, které nemá

**ID:** `SYMBOL-193bddc0fa38df8a` · **Funkce:** `149–158` · **Původní název:** `test_preference_does_not_drop_days_the_chosen_source_lacks`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) s Garminem jen pro D2 (7000) a Health Connect pro D1 až D3; [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) pro `steps` s preferencí `steps` = `garmin_ciq`.

**Požadovaný assert contract:** D2 má zdroj `garmin`, D1 a D3 mají zdroj `health_connect`.

**Meze:** Hodnoty případ nekontroluje, jen zdroje. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-26c23d7fb41982e7"></a>
#### 9. HRV má jediný zdroj Oura

**ID:** `SYMBOL-26c23d7fb41982e7` · **Funkce:** `164–165` · **Původní název:** `test_hrv_has_exactly_one_source`

**Příprava:** [`sources_for`](../backend/priorita-wearables.md#symbol-2cf941c4274f4240) pro `hrv`.

**Požadovaný assert contract:** Seznam zdrojů je přesně `oura`.

**Meze:** Jen metrika `hrv`. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-79168cfe6047d399"></a>
#### 10. Priorita spánku začíná Ourou

**ID:** `SYMBOL-79168cfe6047d399` · **Funkce:** `168–169` · **Původní název:** `test_sleep_priority_starts_with_oura`

**Příprava:** [`default_priority`](../backend/priorita-wearables.md#symbol-0ee2f3aaa95b22e3) pro `sleep_duration`.

**Požadovaný assert contract:** První zdroj je `oura`.

**Meze:** Případ kontroluje jen první místo; další zdroje spánku nevylučuje. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-3128b5b37e4b287b"></a>
#### 11. Fáze spánku jsou ze stejného zdroje jako délka

**ID:** `SYMBOL-3128b5b37e4b287b` · **Funkce:** `172–183` · **Původní název:** `test_sleep_phases_come_from_the_same_source_as_duration`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) se třemi dávkami: Oura (délka 25200 s, fáze 5400, 4800, 15000), podle komentáře Garmin (21600, 1000, 1000, 19600) a prázdná; [`resolve_daily_sleep`](../backend/priorita-wearables.md#symbol-d5124b927adc1917) za den D1.

**Požadovaný assert contract:** Den D1 má zdroj `oura`, délku 25200 a hluboký spánek 5400 (ne 1000 z druhé dávky).

**Meze:** Zbylé fáze případ nekontroluje. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-07814de3daf8be38"></a>
#### 12. Spánek s nulovou délkou se přeskočí na další zdroj

**ID:** `SYMBOL-07814de3daf8be38` · **Funkce:** `186–193` · **Původní název:** `test_sleep_skips_source_with_zero_duration`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) s Ourou s nulami (podle komentáře neměřeno), druhou dávkou označenou komentářem jako Garmin (21600 s) a prázdnou třetí; [`resolve_daily_sleep`](../backend/priorita-wearables.md#symbol-d5124b927adc1917) za den D1.

**Požadovaný assert contract:** Den D1 má zdroj `garmin`.

**Meze:** Kód případu tedy počítá s Garminem jako zdrojem spánku. Docstring modulu (bod 5) a komentář sekce na ř. 162 přitom tvrdí, že spánek a HRV umí jen Oura a Garmin se do registru spánku nemá dostat; pro spánek platí kód (FIND-D3-1870). Pro HRV tvrzení komentáře odpovídá případu 9. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-05af67013a077e88"></a>
#### 13. Report používá sdílenou službu priority

**ID:** `SYMBOL-05af67013a077e88` · **Funkce:** `199–207` · **Původní název:** `test_report_delegates_to_the_shared_service`

**Příprava:** Import `routers.export_report` jako `er` uvnitř případu; [`_wearable_source_registry`](../backend/report-spanek-bb.md#symbol-bcc833fe0bb3b0b8) a [`metric_registry`](../backend/priorita-wearables.md#symbol-6a325e9de75d9883).

**Požadovaný assert contract:** Mapy `_WEAR_METRIC_TO_PREFKEY` a `_WEAR_SOURCE_KEY_MAP` reportu jsou tytéž objekty jako `PREF_KEY_MAP` a `SOURCE_KEY_MAP` služby. Pro každou metriku registru služby má starý registr reportu stejné pořadí zdrojů.

**Meze:** Případ porovnává objekty a pořadí, ne výsledné hodnoty reportu. Vazba: bez CALC karty (případ kontroluje sdílené objekty a pořadí zdrojů služby a reportu, ne výpočet).

<a id="symbol-cef5e868036e9498"></a>
#### 14. Proaktivní signály neimportují router reportu

**ID:** `SYMBOL-cef5e868036e9498` · **Funkce:** `210–218` · **Původní název:** `test_alerts_do_not_import_the_report_router`

**Příprava:** Text souboru `services/proactive_alerts_service.py` (cesta od testového souboru).

**Požadovaný assert contract:** Text nemá `from routers.export_report import resolved_daily` a obsahuje `wearable_source_priority`.

**Meze:** Hledají se řetězce v textu, včetně komentářů; jiný tvar importu by případ nezachytil. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-4f6b381b1e8a5ec9"></a>
#### 15. Nové metriky mají zdroj a popis agregace

**ID:** `SYMBOL-4f6b381b1e8a5ec9` · **Funkce:** `229–232` · **Dekorátor:** ř. 224–228 · **Původní název:** `test_new_metrics_are_registered_and_documented`

**Příprava:** Parametr `metric` z devíti metrik (`respiration_avg`, `respiration_min`, `spo2_avg`, `spo2_min`, `spo2_measurements`, `calories`, `floors`, `active_minutes`, `distance`); [`sources_for`](../backend/priorita-wearables.md#symbol-2cf941c4274f4240) a slovník `METRIC_AGGREGATION`.

**Požadovaný assert contract:** Metrika má aspoň jeden zdroj a neprázdný popis agregace.

**Meze:** Obsah popisu případ nekontroluje. Vazba: bez CALC karty (případ kontroluje registr metrik služby, ne výpočet).

<a id="symbol-17f09b69cf6290c2"></a>
#### 16. Každá známá metrika má popis agregace

**ID:** `SYMBOL-17f09b69cf6290c2` · **Funkce:** `235–237` · **Původní název:** `test_every_registered_metric_has_an_aggregation_note`

**Příprava:** [`known_metrics`](../backend/priorita-wearables.md#symbol-f68daf0626ae32da) a slovník `METRIC_AGGREGATION`.

**Požadovaný assert contract:** Seznam metrik bez popisu agregace je prázdný.

**Meze:** Obsah popisů případ nekontroluje. Vazba: bez CALC karty (případ kontroluje registr metrik služby, ne výpočet).

<a id="symbol-7287029aa3f7b2a4"></a>
#### 17. U kumulativních počítadel je nula skutečná hodnota

**ID:** `SYMBOL-7287029aa3f7b2a4` · **Funkce:** `240–246` · **Původní název:** `test_cumulative_counters_treat_zero_as_a_real_value`

**Příprava:** Množina `_ZERO_IS_REAL` služby.

**Požadovaný assert contract:** Obsahuje `floors` a `active_minutes`, neobsahuje `sleep_duration` ani `hrv`.

**Meze:** Jen tyto čtyři metriky. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

<a id="symbol-185e41296663f988"></a>
#### 18. Nula pater zůstane, nula spánku ne

**ID:** `SYMBOL-185e41296663f988` · **Funkce:** `249–256` · **Původní název:** `test_zero_floors_is_kept_but_zero_sleep_is_not`

**Příprava:** Falešná session [`_FakeDB`](#symbol-bebe455c251e4ab6) s jednou dávkou (D1 0) pro `floors`; druhá atrapa se třemi dávkami nul pro `sleep_duration`; obojí přes [`resolve_daily`](../backend/priorita-wearables.md#symbol-07e6ef1654418e52) za den D1.

**Požadovaný assert contract:** Patra mají pro D1 hodnotu 0; spánek vrátí prázdný výsledek.

**Meze:** Jen den D1. Vazba: [CALC-WEARABLE-SOURCE-RESOLUTION](../../technika/priorita-wearables.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wearable-source-priority-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wearable_source_priority_2026_08.py` · **Umístění:** `1–256` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: priorita zdrojů wearables, pět hlídaných pravidel a záměrně bez databáze; databázová část a statické kontroly migrace jsou podle něj v jiných modulech (zde nečteno). Importuje `os`, `datetime.date`, `pytest` a službu jako `wp`; před importem služby nastaví tři proměnné prostředí na syntetické hodnoty (neopisují se). Konstanty `D1` až `D3` nemají vlastní identitu.

<a id="symbol-162fe5a08fb8b305"></a>
#### `setup_schema`

**ID:** `SYMBOL-162fe5a08fb8b305` · **Umístění:** `41–43` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-c62a43d868063aa7"></a>
#### `_FakeResult`

**ID:** `SYMBOL-c62a43d868063aa7` · **Umístění:** `47–52` · **Role:** pomocná definice

Atrapa výsledku dotazu: drží předané řádky a metodou `all` je vrátí. Podle výskytu jména ve zdroji ho žádný z 18 případů modulu nevolá přímo; používá ho helper [`_FakeDB`](#symbol-bebe455c251e4ab6).

<a id="symbol-add64c06440319dc"></a>
#### `_FakeResult.__init__` (metoda)

**ID:** `SYMBOL-add64c06440319dc` · **Umístění:** `48–49` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-c62a43d868063aa7)

Vstup: řádky; uloží je do `_rows`.

<a id="symbol-dcbd2a51ff7ea3f3"></a>
#### `_FakeResult.all` (metoda)

**ID:** `SYMBOL-dcbd2a51ff7ea3f3` · **Umístění:** `51–52` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-c62a43d868063aa7)

Vrátí uložené řádky beze změny.

<a id="symbol-bebe455c251e4ab6"></a>
#### `_FakeDB`

**ID:** `SYMBOL-bebe455c251e4ab6` · **Umístění:** `55–68` · **Role:** pomocná definice

Falešná databázová session: podle docstringu vrací řádky podle pořadí volání `execute`, takže pořadí odpovědí kontroluje i pořadí dotazů služby. Podle výskytu jména ve zdroji ho používá 7 z 18 případů modulu (č. 1, 3, 4, 8, 11, 12, 18).

<a id="symbol-c446e9b1b578641e"></a>
#### `_FakeDB.__init__` (metoda)

**ID:** `SYMBOL-c446e9b1b578641e` · **Umístění:** `62–64` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-bebe455c251e4ab6)

Vstup: libovolný počet dávek řádků. Uloží je jako seznam a nastaví počítadlo `calls` na 0.

<a id="symbol-3327b036f293b40f"></a>
#### `_FakeDB.execute` (metoda)

**ID:** `SYMBOL-3327b036f293b40f` · **Umístění:** `66–68` · **Role:** pomocná definice · **Vlastník:** [`_FakeDB`](#symbol-bebe455c251e4ab6)

Asynchronní; dotaz ignoruje. Zvýší `calls` a vrátí [`_FakeResult`](#symbol-c62a43d868063aa7) s první zbývající dávkou, nebo s prázdným seznamem, když dávky došly.

## Modul 2: `test_wearables_freshness_2026_09.py`

**Zdroj:** `backend/tests/test_wearables_freshness_2026_09.py`

Serverový modul s databází hlídá podle docstringu čerstvost dat wearables a pravidlo „nevíme → mlčíme“: kotvou stáří Oury mají být data (vzorky tepu, konec spánku), ne čas vložení řádku; práh je 48 h; mrtvý token Oury přepne radu na „připoj znovu“ a `/oura/status` ho nesmí prozradit; Health Connect nikdy nežádá pozornost; banner zotavení a nemoci se nesmí tvářit dnešně nad starými daty. Podle docstringu nic z toho nevstupuje do výpočtu dávky, IOB ani alarmů. Komentář u [`_valid_token`](#symbol-57638a92ad1aea0d) uvádí, že řádek `oura` dostane od 9. 9. 2026 jen uživatel s tokenem v `oura_tokens` a že sada 9. 9. 2026 v sandboxu neběžela. Řádky zakládají helpery [`_sleep_row`](#symbol-f021fa8825359628), [`_hr_row`](#symbol-576f1a9a0fe0e5ae) a [`_token`](#symbol-425246dd842bf794); odpověď endpointu čerstvosti čte [`_oura`](#symbol-c2e3b51ccbe87b65). Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9), [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) a [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Sedmnáct asynchronních případů má značku `pytest.mark.asyncio`; dva případy jsou synchronní bez databáze.

### Dohledatelné test cases

<a id="symbol-fd3326bef945797e"></a>
#### 1. Kotva stáří jsou data, ne čas vložení

**ID:** `SYMBOL-fd3326bef945797e` · **Funkce:** `101–116` · **Dekorátor:** ř. 100 · **Původní název:** `test_anchor_is_real_data_not_created_at`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d); řádek spánku z [`_sleep_row`](#symbol-f021fa8825359628) za včerejšek (konec spánku před 30 h, vložen před 40 h) a vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 2 h; řádek Oury z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `ever` je pravda, `stale` nepravda, `anchor` je `data`, `action_hint` je `None` a `age_minutes` leží mezi 100 a 140 (komentář: asi 2 h, ne 40 h).

**Meze:** Podle docstringu by stará kotva `created_at` s prahem 36 h vyvolala falešný poplach; to případ nespouští. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-a1c849052b0a08cf"></a>
#### 2. Bez vzorků tepu je kotvou konec spánku

**ID:** `SYMBOL-a1c849052b0a08cf` · **Funkce:** `120–132` · **Dekorátor:** ř. 119 · **Původní název:** `test_anchor_falls_back_to_bedtime_end_without_heartrate`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d); dnešní řádek spánku z [`_sleep_row`](#symbol-f021fa8825359628) s koncem spánku před 5 h a vložením před 45 h, bez vzorků tepu; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `anchor` je `data`, `stale` nepravda a `age_minutes` leží mezi 280 a 320.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-6b8bbc068d45153a"></a>
#### 3. Starý řádek bez konce spánku a tepu má kotvu podle vložení

**ID:** `SYMBOL-6b8bbc068d45153a` · **Funkce:** `136–148` · **Dekorátor:** ř. 135 · **Původní název:** `test_anchor_falls_back_to_created_at_for_legacy_rows`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d); dnešní řádek spánku z [`_sleep_row`](#symbol-f021fa8825359628) bez konce spánku, vložený před 10 h; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `ever` je pravda, `anchor` je `inserted` a `stale` nepravda.

**Meze:** Stáří v minutách případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-3887fbdbb8618b64"></a>
#### 4. Nikdy nepřipojený zdroj v odpovědi není

**ID:** `SYMBOL-3887fbdbb8618b64` · **Funkce:** `152–158` · **Dekorátor:** ř. 151 · **Původní název:** `test_never_connected_source_is_not_in_response`

**Příprava:** Bez tokenu a dat; `GET /api/v1/statistics/source-freshness` (handler [`get_source_freshness`](../backend/statistiky-signaly-trendy.md#symbol-5ec482bf71358108)) přímo přes klienta.

**Požadovaný assert contract:** Stav HTTP je 200 a seznam `sources` je prázdný (podle docstringu ani Garmin bez spárování).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-3707520a172b8fda"></a>
#### 5. Odpojený zdroj se starými daty v odpovědi není

**ID:** `SYMBOL-3707520a172b8fda` · **Funkce:** `162–170` · **Dekorátor:** ř. 161 · **Původní název:** `test_disconnected_source_with_old_data_is_not_in_response`

**Příprava:** Vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 72 h, bez tokenu; `GET /api/v1/statistics/source-freshness` (handler [`get_source_freshness`](../backend/statistiky-signaly-trendy.md#symbol-5ec482bf71358108)).

**Požadovaný assert contract:** Stav HTTP je 200 a mezi klíči zdrojů není `oura`.

**Meze:** Podle docstringu jádro nálezu B-03. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-a33163a73eab6592"></a>
#### 6. Připojený zdroj bez dat je „nikdy nedorazilo“, ne zastaralý

**ID:** `SYMBOL-a33163a73eab6592` · **Funkce:** `174–186` · **Dekorátor:** ř. 173 · **Původní název:** `test_connected_without_any_data_is_never_arrived_not_stale`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d) bez dat; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `configured` je pravda, `ever` a `stale` nepravda, `state` je `never_arrived` a `last_ts`, `anchor` i `action_hint` jsou `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-8e16835e2d22aada"></a>
#### 7. 40 h stará data nejsou zastaralá

**ID:** `SYMBOL-8e16835e2d22aada` · **Funkce:** `192–199` · **Dekorátor:** ř. 191 · **Původní název:** `test_40h_old_data_is_not_stale`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d); vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 40 h; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `stale` nepravda, `state` je `ok` a `expected_interval_min` je 1440.

**Meze:** Hodnotu prahu 48 h uvádí docstring a komentář sekce; případ ji nečte, ověřuje jen bod 40 h. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-b47e25c40ef0abd8"></a>
#### 8. 50 h bez dat je výpadek s radou otevřít aplikaci Oura

**ID:** `SYMBOL-b47e25c40ef0abd8` · **Funkce:** `203–212` · **Dekorátor:** ř. 202 · **Původní název:** `test_50h_old_data_is_stale_with_open_app_hint`

**Příprava:** Platný token z [`_valid_token`](#symbol-57638a92ad1aea0d); vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 50 h; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `stale` pravda, `state` je `stale` a `action_hint` je `open_oura_app`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď endpointu čerstvosti, ne výpočetní kartu).

<a id="symbol-e7b7909af4bcd640"></a>
#### 9. Mrtvý token přepne radu na „připoj znovu“

**ID:** `SYMBOL-e7b7909af4bcd640` · **Funkce:** `218–226` · **Dekorátor:** ř. 217 · **Původní název:** `test_dead_token_switches_hint_to_reconnect`

**Příprava:** Vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 50 h a token z [`_token`](#symbol-425246dd842bf794) prošlý před 2 dny; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `stale` pravda a `action_hint` je `reconnect_oura`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-TOKEN-VALIDITY](../../technika/oura-provider-auth.md).

<a id="symbol-a2685fbc1795b0d2"></a>
#### 10. Token prošlý před hodinou ještě nemění radu

**ID:** `SYMBOL-a2685fbc1795b0d2` · **Funkce:** `230–239` · **Dekorátor:** ř. 229 · **Původní název:** `test_recently_expired_token_keeps_open_app_hint`

**Příprava:** Vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 50 h a token z [`_token`](#symbol-425246dd842bf794) prošlý před 1 h; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `action_hint` zůstává `open_oura_app`.

**Meze:** Podle docstringu se refresh ještě nemusel stihnout (poller 6 h). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-TOKEN-VALIDITY](../../technika/oura-provider-auth.md).

<a id="symbol-02dda829058c8426"></a>
#### 11. Mrtvý token při tekoucích datech nehlásí výpadek

**ID:** `SYMBOL-02dda829058c8426` · **Funkce:** `243–253` · **Dekorátor:** ř. 242 · **Původní název:** `test_dead_token_alone_does_not_fake_an_outage`

**Příprava:** Vzorek tepu z [`_hr_row`](#symbol-576f1a9a0fe0e5ae) před 1 h a token z [`_token`](#symbol-425246dd842bf794) prošlý před 2 dny; řádek z [`_oura`](#symbol-c2e3b51ccbe87b65).

**Požadovaný assert contract:** `stale` nepravda a `action_hint` je `None`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-OURA-TOKEN-VALIDITY](../../technika/oura-provider-auth.md).

<a id="symbol-401c510c299de136"></a>
#### 12. Pravidlo „potřebuje znovu připojit“ je opatrné

**ID:** `SYMBOL-401c510c299de136` · **Funkce:** `256–273` · **Původní název:** `test_needs_reconnect_rule_is_conservative`

**Příprava:** Pevný čas 4. 9. 2026 12:00 UTC; vnořená třída [`test_needs_reconnect_rule_is_conservative._T`](#symbol-bb883b596f03a18b) s polem `expires_at`; [`needs_reconnect`](../backend/oura-provider-auth.md#symbol-6627accd53f1cb72).

**Požadovaný assert contract:** Bez tokenu, bez expirace, s expirací za 30 dní a s expirací před 5 h vrací nepravdu (komentář: uvnitř rezervy); s expirací před 7 h a s naivním datem 1. 9. 2026 (podle komentáře bráno jako UTC) vrací pravdu.

**Meze:** Přesnou délku rezervy případ nevyčísluje; leží mezi 5 a 7 h. Bez databáze. Vazba: [CALC-OURA-TOKEN-VALIDITY](../../technika/oura-provider-auth.md).

<a id="symbol-69a357615cc46cce"></a>
#### 13. `/oura/status` hlásí nutnost připojit znovu a token neprozradí

**ID:** `SYMBOL-69a357615cc46cce` · **Funkce:** `279–293` · **Dekorátor:** ř. 278 · **Původní název:** `test_status_reports_needs_reconnect_without_leaking_token`

**Příprava:** Token z [`_token`](#symbol-425246dd842bf794) prošlý před 2 dny (se syntetickými zašifrovanými hodnotami); `GET /api/v1/oura/status` (handler [`oura_status`](../backend/oura-router.md#symbol-0bc95d10382034e3)).

**Požadovaný assert contract:** Stav HTTP je 200; `connected` a `needs_reconnect` jsou pravda a `connection_state` je `needs_reconnect`. Syntetické hodnoty obou tokenů v textu odpovědi nejsou a tělo nemá klíče `access_token` ani `refresh_token`.

**Meze:** Hledají se jen celé syntetické hodnoty, ne jejich části (komentář mluví i o částech). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-89392a36cf5936b4"></a>
#### 14. `/oura/status` s platným tokenem je v pořádku

**ID:** `SYMBOL-89392a36cf5936b4` · **Funkce:** `297–301` · **Dekorátor:** ř. 296 · **Původní název:** `test_status_valid_token_is_ok`

**Příprava:** Token z [`_token`](#symbol-425246dd842bf794) platný 20 dní; `GET /api/v1/oura/status`.

**Požadovaný assert contract:** `needs_reconnect` je nepravda a `connection_state` je `ok`.

**Meze:** Stav HTTP případ nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-d693515a48e4a6ec"></a>
#### 15. Health Connect nikdy nežádá pozornost, Oura ano

**ID:** `SYMBOL-d693515a48e4a6ec` · **Funkce:** `307–328` · **Dekorátor:** ř. 306 · **Původní název:** `test_health_connect_never_needs_attention`

**Příprava:** Řádek `HealthConnectDaily` před 30 dny (1234 kroků), platný token z [`_valid_token`](#symbol-57638a92ad1aea0d) a řádek spánku z [`_sleep_row`](#symbol-f021fa8825359628) před 30 dny; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1).

**Požadovaný assert contract:** Health Connect: `ever` pravda, `gap_days` 30, `needs_attention` nepravda. Oura: `needs_attention` pravda a `state` je `gap`. Garmin v pokrytí není a `health_connect` je v `COVERAGE_NO_ATTENTION_SOURCES`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-783b0a21388ccf40"></a>
#### 16. Odpojená Oura se starými daty nemá řádek pokrytí

**ID:** `SYMBOL-783b0a21388ccf40` · **Funkce:** `332–339` · **Dekorátor:** ř. 331 · **Původní název:** `test_disconnected_oura_with_old_data_gets_no_coverage_row`

**Příprava:** Řádek spánku z [`_sleep_row`](#symbol-f021fa8825359628) před 30 dny bez tokenu; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1).

**Požadovaný assert contract:** V pokrytí není `oura`.

**Meze:** Podle docstringu jádro nálezu B-01. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-8edb691b46379621"></a>
#### 17. Stará „dnešní“ hodnota se zahodí, základna zůstane

**ID:** `SYMBOL-8edb691b46379621` · **Funkce:** `344–357` · **Původní název:** `test_split_current_baseline_drops_stale_current`

**Příprava:** Pevné datum 4. 9. 2026; čerstvá řada (1 až 5 dní zpět a dnešek s hodnotou 20.0) a stará řada (9 až 5 dní zpět); [`_split_current_baseline`](../backend/proaktivni-signaly.md#symbol-c35bf53c3575022c) s parametrem `today` i bez něj.

**Požadovaný assert contract:** Čerstvá řada: dnešní hodnota je 20.0 a průměr není `None`. Stará řada s `today`: dnešní hodnota je `None` a průměr není `None`. Stará řada bez `today` vrátí dnešní hodnotu jinou než `None` (komentář: staré chování pro volající mimo modul).

**Meze:** Bez databáze; směrodatnou odchylku a počet případ nečte. Vazba: [CALC-PROACTIVE-RECOVERY](../../medicina/proaktivni-signaly.md).

<a id="symbol-43b917c3f672f436"></a>
#### 18. Zotavení nad starými daty není dostupné, ale řekne, z jakého dne je

**ID:** `SYMBOL-43b917c3f672f436` · **Funkce:** `361–374` · **Dekorátor:** ř. 360 · **Původní název:** `test_recovery_status_unavailable_on_stale_data`

**Příprava:** Pět řádků spánku z [`_sleep_row`](#symbol-f021fa8825359628) před 9 až 5 dny (HRV 49 až 45, klidový tep 55, skóre 80); [`compute_recovery_status`](../backend/proaktivni-signaly.md#symbol-d5c8f01e8f35d3f5).

**Požadovaný assert contract:** `available` je nepravda, `status` je `normal`, `stale` pravda a `as_of` je datum před 5 dny.

**Meze:** Docstring mluví o týden starých datech; nejnovější noc je ve skutečnosti 5 dní stará. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-PROACTIVE-RECOVERY](../../medicina/proaktivni-signaly.md).

<a id="symbol-20378b16d6d80a4e"></a>
#### 19. Ukazatele nemoci ignorují 5 dní staré noci

**ID:** `SYMBOL-20378b16d6d80a4e` · **Funkce:** `378–409` · **Dekorátor:** ř. 377 · **Původní název:** `test_sick_day_ignores_stale_nights`

**Příprava:** Vnořená funkce [`test_sick_day_ignores_stale_nights._rows`](#symbol-aaee17a050234989) skládá čtyři noci (tři klidné a jedna s velkou teplotní odchylkou); řádky přes [`_sleep_row`](#symbol-f021fa8825359628) posunuté o 5 dní, potom smazání spánku uživatele a tytéž noci končící dneškem; [`check_sick_day_indicators`](../backend/ukazatele-mozne-nemoci.md#symbol-326073b8866a721e).

**Požadovaný assert contract:** Pro 5 dní staré noci vrátí `None`. Pro noci končící dneškem vrátí výsledek s `detected` pravda, `data_age_days` 0 a `date` dnešní.

**Meze:** Podle docstringu leží 5 dní ještě uvnitř 8denního okna služby; okno případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-SICK-DAY-INDICATOR-SELECTION](../../technika/ukazatele-mozne-nemoci.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wearables-freshness-2026-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wearables_freshness_2026_09.py` · **Umístění:** `1–409` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: čerstvost wearable dat a „nevíme“ místo falešných tvrzení (4. 9. 2026), tři falešné pojistky (kotva `created_at`, mrtvý token Oury, pokrytí Health Connectu) a dvě informativní cesty bez limitu stáří; pravidlo tří stavů. Importuje modely spánku, tepu, tokenu Oury a Health Connectu, služby `oura_auth_service`, `proactive_alerts_service` (jako `pas`), `check_sick_day_indicators` a `today_prague`. Konstanta `FRESHNESS_URL` nemá vlastní identitu.

<a id="symbol-df033d4fc383d628"></a>
#### `_now`

**ID:** `SYMBOL-df033d4fc383d628` · **Umístění:** `46–47` · **Role:** pomocná definice

Bez vstupu; vrátí aktuální čas v UTC. Podle výskytu jména ve zdroji ho používá 11 z 19 případů modulu (č. 1, 2, 3, 5, 7, 8, 9, 10, 11, 13, 14); dále helper [`_valid_token`](#symbol-57638a92ad1aea0d).

<a id="symbol-f021fa8825359628"></a>
#### `_sleep_row`

**ID:** `SYMBOL-f021fa8825359628` · **Umístění:** `50–61` · **Role:** pomocná definice

Asynchronní; vstupy: session, uživatel a jménem den, konec spánku, čas vložení, HRV, klidový tep, teplotní odchylka a skóre (výchozí 80). Založí řádek `OuraDailySleep`; zadaný čas vložení přepíše `created_at`. Přidá ho, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 1, 2, 3, 15, 16, 18, 19).

<a id="symbol-576f1a9a0fe0e5ae"></a>
#### `_hr_row`

**ID:** `SYMBOL-576f1a9a0fe0e5ae` · **Umístění:** `64–66` · **Role:** pomocná definice

Asynchronní; vstupy: session, uživatel, čas a tep (výchozí 60). Přidá řádek `OuraHeartrate` a provede `flush`. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 1, 5, 7, 8, 9, 10, 11).

<a id="symbol-425246dd842bf794"></a>
#### `_token`

**ID:** `SYMBOL-425246dd842bf794` · **Umístění:** `69–78` · **Role:** pomocná definice

Asynchronní; vstupy: session, uživatel, expirace a rozsahy (výchozí `extapi:daily extapi:heartrate`). Založí `OuraToken` se dvěma syntetickými zašifrovanými hodnotami tokenů (neopisují se), přidá ho, provede `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 5 z 19 případů modulu (č. 9, 10, 11, 13, 14); dále helper [`_valid_token`](#symbol-57638a92ad1aea0d).

<a id="symbol-c2e3b51ccbe87b65"></a>
#### `_oura`

**ID:** `SYMBOL-c2e3b51ccbe87b65` · **Umístění:** `81–86` · **Role:** pomocná definice

Asynchronní; vstupy: klient a hlavičky. Zavolá `GET` na `FRESHNESS_URL`, vyžaduje stav 200 a v odpovědi zdroj `oura`; vrátí zdroje jako slovník podle klíče. Podle výskytu jména ve zdroji ho používá 9 z 19 případů modulu (č. 1, 2, 3, 6, 7, 8, 9, 10, 11).

<a id="symbol-57638a92ad1aea0d"></a>
#### `_valid_token`

**ID:** `SYMBOL-57638a92ad1aea0d` · **Umístění:** `94–95` · **Role:** pomocná definice

Asynchronní; vstupy: session a uživatel. Založí přes [`_token`](#symbol-425246dd842bf794) token s expirací za 20 dní podle [`_now`](#symbol-df033d4fc383d628). Komentář nad ní: od 9. 9. 2026 (rozbor tří stavů, B-03) dostane řádek `oura` jen uživatel s tokenem a sada 9. 9. 2026 v sandboxu neběžela. Podle výskytu jména ve zdroji ho používá 7 z 19 případů modulu (č. 1, 2, 3, 6, 7, 8, 15).

<a id="symbol-bb883b596f03a18b"></a>
#### `test_needs_reconnect_rule_is_conservative._T` (vnořená třída)

**ID:** `SYMBOL-bb883b596f03a18b` · **Umístění:** `259–261` · **Role:** pomocná definice · **Vlastník:** [případ 2.12 `test_needs_reconnect_rule_is_conservative`](#symbol-401c510c299de136)

Vnořená atrapa tokenu s jediným polem `expires_at`. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 12) na ř. 264, 266, 268, 270, 273.

<a id="symbol-8f31db7ed9953b92"></a>
#### `test_needs_reconnect_rule_is_conservative._T.__init__` (metoda)

**ID:** `SYMBOL-8f31db7ed9953b92` · **Umístění:** `260–261` · **Role:** pomocná definice · **Vlastník:** [`test_needs_reconnect_rule_is_conservative._T`](#symbol-bb883b596f03a18b)

Vstup: expirace; uloží ji do `expires_at`.

<a id="symbol-aaee17a050234989"></a>
#### `test_sick_day_ignores_stale_nights._rows` (vnořená funkce)

**ID:** `SYMBOL-aaee17a050234989` · **Umístění:** `385–392` · **Role:** pomocná definice · **Vlastník:** [případ 2.19 `test_sick_day_ignores_stale_nights`](#symbol-20378b16d6d80a4e)

Vstup: posun ve dnech. Vrátí čtyři noci (datum, HRV, klidový tep, teplotní odchylka) končící dnem `dnes − posun`: tři klidné (HRV 45, 44, 46, tep 55, odchylka 0,0 až 0,1) a poslední s HRV 30, tepem 62 a odchylkou 0,9 (komentář: „nemoc“). Podle výskytu jména ve zdroji ji používá jen vlastník (případ 19) na ř. 394, 403.

## Modul 3: `test_wearables_individual_100_2026_09_09.py`

**Zdroj:** `backend/tests/test_wearables_individual_100_2026_09_09.py`

Serverový modul bez databáze hlídá podle docstringu zadání majitele „individuálních 100 %“ (9. 9. 2026): wellness jen ze zdrojů, které pacient má; kvalita dat podle zdroje, kde 100 % je nejlepší den pacienta; sekce reportu se nemažou a mají dva různé texty („Tato data pacient nesbírá“ a „Data za toto období chybí“); u skóre stojí, z čeho se počítalo; pokrytí, čerstvost a `wearables.daily` vracejí zdroj jen tomu, kdo ho má; hlídač Garminu „spárováno, neteče“. Podle docstringu nic z toho nesahá na IOB, bolus ani alarmy glykémie a testy běží bez databáze s `--noconftest`. Volá registr `services.wearable_source_registry` (`wsr`), router reportu (`er`), renderer (`rh`), proaktivní signály (`pas`) a úlohu `tasks.wearables_sync` (`ws`). Dotazy obsluhuje falešná [`RoutingDb`](#symbol-f02bbffc8329e21b) podle textu SQL (predikáty z [`_has`](#symbol-eb7d9f7f328b612f), výsledky [`_Res`](#symbol-a4f366cb05c3cbae)); asynchronní volání spouští [`_run`](#symbol-35fb07808f2703e6). Vlastní fixture [`setup_schema`](#symbol-7df2b34d5d924347) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní; tři (č. 32, 33 a 35) používají vestavěnou fixture `monkeypatch`. Soubor se od zmrazeného pinu změnil, rozsahy všech identit ale zůstaly stejné; jsou čerstvé z revize `55b361347`.

### Dohledatelné test cases

<a id="symbol-d9d230bce8136118"></a>
#### 1. Kvalita dat: nejlepší den je 100 %, ostatní poměrně

**ID:** `SYMBOL-d9d230bce8136118` · **Funkce:** `113–122` · **Původní název:** `test_quality_best_day_is_100_and_others_are_relative`

**Příprava:** [`data_quality_from_volumes`](../backend/registr-wearables.md#symbol-2310ff53345a69ac) s objemy 960 a 640 pro 1. a 2. 9. 2026 za období 1. až 3. 9.

**Požadovaný assert contract:** Nejlepší den je 1. 9. s objemem 960; denní podíly 100.0, 66.7 a 0.0; `quality_pct` 55.6; 2 dny s daty z 3.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-665b53cbc950873c"></a>
#### 2. Kdo nosí hodinky stále stejně, má 100 %

**ID:** `SYMBOL-665b53cbc950873c` · **Funkce:** `125–130` · **Původní název:** `test_quality_user_who_always_wears_16h_has_100_percent`

**Příprava:** [`data_quality_from_volumes`](../backend/registr-wearables.md#symbol-2310ff53345a69ac) se sedmi dny po 960.

**Požadovaný assert contract:** `quality_pct` je 100.0 (podle docstringu ne 67 % vůči 24 h).

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-6a284ce3ca7d9ab4"></a>
#### 3. Bez dat je kvalita 0, ne `None`, a bez nejlepšího dne

**ID:** `SYMBOL-6a284ce3ca7d9ab4` · **Funkce:** `133–136` · **Původní název:** `test_quality_without_any_data_is_zero_not_none_and_has_no_best_day`

**Příprava:** [`data_quality_from_volumes`](../backend/registr-wearables.md#symbol-2310ff53345a69ac) s prázdnými objemy za 5 dní.

**Požadovaný assert contract:** `quality_pct` je 0.0, `best_day` `None`, 0 dní s daty z 5.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-3d222fbb0518358f"></a>
#### 4. Celková kvalita bere jen zdroje, které pacient má

**ID:** `SYMBOL-3d222fbb0518358f` · **Funkce:** `139–149` · **Původní název:** `test_build_data_quality_excludes_sources_patient_does_not_have`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) (Oura ano, Garmin ne, Health Connect neurčeno, Oura 10 dní); [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) s kvalitou Oury 80.0.

**Požadovaný assert contract:** `overall_pct` je 80.0, zdroje jsou jen `oura`, `basis` je „Oura Ring“ a `disclaimer` obsahuje „nelze ji srovnávat mezi pacienty“ a „nejlepší den“.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-ed42af8bc6f2839f"></a>
#### 5. Připojený zdroj bez dat má 0 % a vstupuje do průměru

**ID:** `SYMBOL-ed42af8bc6f2839f` · **Funkce:** `152–160` · **Původní název:** `test_build_data_quality_two_sources_average_and_connected_no_data_is_zero`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) (Oura a Garmin ano, Garmin 0 dní); [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) s kvalitou jen pro Ouru 80.0.

**Požadovaný assert contract:** Garmin má `quality_pct` 0.0 a stav `connected_no_data`, celek je 40.0 a jednotka objemu Garminu je „minutových vzorků“.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-baa9622cf0fbcf60"></a>
#### 6. Bez zdroje není kvalita číslo

**ID:** `SYMBOL-baa9622cf0fbcf60` · **Funkce:** `163–166` · **Původní název:** `test_build_data_quality_without_any_source_is_none_not_a_number`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) bez zdrojů; [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) s prázdnými kvalitami.

**Požadovaný assert contract:** `overall_pct` je `None` a seznam zdrojů je prázdný.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-703f356a57700ac9"></a>
#### 7. Kvalita z databáze se počítá po lokálních dnech

**ID:** `SYMBOL-703f356a57700ac9` · **Funkce:** `169–185` · **Původní název:** `test_build_report_data_quality_queries_group_by_local_day`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) (Oura ano, 3 dny); [`RoutingDb`](#symbol-f02bbffc8329e21b) s pravidlem z [`_has`](#symbol-eb7d9f7f328b612f) pro `oura_heartrate` a `group by` vracejícím [`_Res`](#symbol-a4f366cb05c3cbae) s 200 a 100 vzorky za 1. a 2. 9.; období 1. až 3. 9. 2026 v Praze; [`build_report_data_quality`](../backend/registr-wearables.md#symbol-0dbd0a87bcd30988) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Zdroj má objem nejlepšího dne 200, 3 dny a kvalitu 50.0 (komentář: (100 + 50 + 0) / 3). Zaznamenané SQL obsahuje `timezone(` a `GROUP BY` a neobsahuje `garmin_realtime_readings` (Garmin pacient nemá).

**Meze:** Atrapa vrací řádky podle textu dotazu; skutečné SQL nad databází se nespouští. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-5dbfe339d0bb2a32"></a>
#### 8. Wellness bez prstenu je úplné pro sestavu CGM

**ID:** `SYMBOL-5dbfe339d0bb2a32` · **Funkce:** `199–210` · **Původní název:** `test_wellness_without_oura_is_complete_for_cgm_setup`

**Příprava:** Skóre z [`_gw`](#symbol-bb8bfa46f6777858) se stavem Oury `not_used`.

**Požadovaný assert contract:** Skóre 100, `partial` nepravda, `complete_for_setup` pravda; očekávané složky `tir` a `hypo_free` (2), nesbírané `readiness`, `sleep` a `hrv_trend`, chybějící data žádná; zdroj `CGM`, základ `cgm`; readiness má stav `not_collected` a interpretace nezmiňuje `recovery`.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-09d1225dfdb7caa0"></a>
#### 9. Prsten bez dat znamená chybějící data, ne „nesbírá“

**ID:** `SYMBOL-09d1225dfdb7caa0` · **Funkce:** `213–222` · **Původní název:** `test_wellness_with_oura_connected_but_no_data_is_missing_data_not_not_collected`

**Příprava:** Skóre z [`_gw`](#symbol-bb8bfa46f6777858) se stavem Oury `connected_no_data`.

**Požadovaný assert contract:** Očekáváno 5 složek, zahrnuto 2; chybějící data `readiness`, `sleep`, `hrv_trend`; nesbírané žádné; `partial` pravda, základ `cgm+oura` a skóre 100 (komentář: bez náhradní hodnoty, jen z CGM).

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-4ce70497970c8d18"></a>
#### 10. Krátká řada HRV chybí jen jako trend

**ID:** `SYMBOL-4ce70497970c8d18` · **Funkce:** `225–229` · **Původní název:** `test_wellness_with_oura_used_and_short_hrv_marks_only_trend_missing`

**Příprava:** Skóre z [`_gw`](#symbol-bb8bfa46f6777858) se stavem `used`, readiness 50, spánkem 50 a bez trendu HRV.

**Požadovaný assert contract:** Chybí jen `hrv_trend`, očekáváno 5 složek a skóre 79 (komentář: (30+20+10+7,5)/85).

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-8799faf0a78483ba"></a>
#### 11. Plná sestava: číslo beze změny a interpretace zotavení

**ID:** `SYMBOL-8799faf0a78483ba` · **Funkce:** `232–236` · **Původní název:** `test_wellness_full_setup_number_unchanged_and_recovery_interpreted`

**Příprava:** Skóre z [`_gw`](#symbol-bb8bfa46f6777858) se stavem `used`, readiness 80, spánkem 70 a trendem `stabilni`.

**Požadovaný assert contract:** Skóre 88, `partial` nepravda, `complete_for_setup` pravda a interpretace obsahuje `recovery`.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-e5cfce50a3b0a161"></a>
#### 12. Stejná glykémie dá stejné skóre s prstenem i bez

**ID:** `SYMBOL-e5cfce50a3b0a161` · **Funkce:** `239–245` · **Původní název:** `test_wellness_same_cgm_scores_the_same_regardless_of_ring_ownership`

**Příprava:** Dvě skóre z [`_gw`](#symbol-bb8bfa46f6777858) s TIR 50.0: stav `not_used` a `connected_no_data`.

**Požadovaný assert contract:** Skóre se rovnají a základy výpočtu se liší.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-b5cd5b79372f7586"></a>
#### 13. Za chybějící prsten se nedosazuje hodnota

**ID:** `SYMBOL-b5cd5b79372f7586` · **Funkce:** `248–257` · **Původní název:** `test_wellness_never_substitutes_a_value_for_missing_ring`

**Příprava:** Sedm hypoglykemických dnů 1. až 7. 9. 2026 a TIR 70.0; skóre z [`_gw`](#symbol-bb8bfa46f6777858) pro stavy `not_used`, `connected_no_data` a `None`.

**Požadovaný assert contract:** Skóre je pro každý stav 80; pro `not_used` není 71.

**Meze:** Docstring a komentář uvádějí výpočty 80, 67 a 71 jako mutační kotvy; případ ověřuje jen 80 a nerovnost se 71. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-983eead55840f081"></a>
#### 14. Dva různé texty pro chybějící obsah

**ID:** `SYMBOL-983eead55840f081` · **Funkce:** `264–276` · **Původní název:** `test_absence_two_distinct_texts`

**Příprava:** Konstanty `ABSENT_TEXT_NOT_COLLECTED` a `ABSENT_TEXT_NO_DATA`; přehledy z [`_overview`](#symbol-edf39c96f7f1c632) (bez zdrojů; Garmin připojený bez dat; Garmin s 5 dny) a [`absence_for`](../backend/registr-wearables.md#symbol-4efe16ab1d5e1565) pro Garmin.

**Požadovaný assert contract:** Konstanty se liší. Bez zdrojů: druh `not_collected`, text „Tato data pacient nesbírá“, prázdná nápověda. Garmin bez dat: druh `no_data`, text „Data za toto období chybí“, nápověda obsahuje „widget GlucoBite“. Garmin s daty i chybějící přehled (`None`) vrátí `None`.

**Meze:** Jen zdroj Garmin. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-da91448abc560d84"></a>
#### 15. U smíšených zdrojů má přednost „data chybí“

**ID:** `SYMBOL-da91448abc560d84` · **Funkce:** `279–283` · **Původní název:** `test_absence_mixed_sources_prefers_connected_no_data_over_not_collected`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) (Oura ne, Garmin připojený bez dat); [`absence_for`](../backend/registr-wearables.md#symbol-4efe16ab1d5e1565) pro Ouru, Garmin a Health Connect.

**Požadovaný assert contract:** Druh `no_data` a zařízení jsou jen „hodinky Garmin“.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-2acbd05d915fb209"></a>
#### 16. Report bez wearables zachová nadpisy a říká „nesbírá“

**ID:** `SYMBOL-2acbd05d915fb209` · **Funkce:** `327–348` · **Původní název:** `test_html_no_wearables_keeps_headings_and_says_not_collected`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) bez zdrojů; HTML z [`_render`](#symbol-f0a3c69265580cfa) nad `advanced` z [`_adv`](#symbol-d7988724b3d070fa).

**Požadovaný assert contract:** HTML obsahuje šest nadpisů (`Oura Ring &#8212; noční recovery`, `Body Battery x hypoglykemie`, Dech a saturace, Doplňková analýza, Spánek x Ranní glykem., Fyzická aktivita x Glykemie) a nemá starý nadpis `Body Battery x Riziko hypoglykemie`. Text „Tato data pacient nesbírá“ je v HTML aspoň pětkrát; „Data za toto období chybí“ ani `Noste Garmin` v něm nejsou. Wellness: `Skóre se u tohoto pacienta počítá z: CGM</b>`, bez `z 5 složek`, s `nelze srovnávat mezi pacienty` a `Wellness: 100/100 (CGM)`. Řádek `Kvalita dat z nositelné elektroniky` v HTML není.

**Meze:** Hledají se řetězce v celém HTML; umístění pod jednotlivými nadpisy případ nekontroluje. Komentář uvádí změnu nadpisu D7-6 (6. 10. 2026). Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-1d8d89bc23dc0145"></a>
#### 17. Připojený Garmin bez dat: „data chybí“ s nápovědou

**ID:** `SYMBOL-1d8d89bc23dc0145` · **Funkce:** `351–366` · **Původní název:** `test_html_garmin_connected_without_data_says_data_missing_with_hint`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) s Garminem bez dat, kvalita z [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd); HTML z [`_render`](#symbol-f0a3c69265580cfa) nad [`_adv`](#symbol-d7988724b3d070fa).

**Požadovaný assert contract:** HTML obsahuje „Data za toto období chybí“, `zařízení je připojené (hodinky Garmin)` a „widget GlucoBite“, nemá starý nadpis Body Battery. Úsek 900 znaků od nadpisu `Body Battery x hypoglykemie` má „Data za toto období chybí“ a nemá „nesbírá“; úsek od nadpisu Oury má „Tato data pacient nesbírá“. Řádek kvality dat má červenou barvu `#C62828` a hodnotu `0&nbsp;%`.

**Meze:** Úseky mají pevnou délku 900 znaků. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-7d5881a05c85c058"></a>
#### 18. Používaná Oura: sestava, kvalita a upozornění na nejlepší den

**ID:** `SYMBOL-7d5881a05c85c058` · **Funkce:** `369–382` · **Původní název:** `test_html_oura_used_shows_setup_quality_and_best_day_disclaimer`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) s Ourou 12 dní, kvalita z [`build_data_quality`](../backend/registr-wearables.md#symbol-db5357ce902d0bdd) (83.3 %, nejlepší den 5. 9. s 288 vzorky), skóre z [`_gw`](#symbol-bb8bfa46f6777858) s plnou sestavou; HTML z [`_render`](#symbol-f0a3c69265580cfa) nad [`_adv`](#symbol-d7988724b3d070fa).

**Požadovaný assert contract:** HTML obsahuje `počítá z: CGM + Oura Ring</b>`, `Wellness: 88/100 (CGM + Oura Ring)`, řádek kvality se zelenou barvou `#2E7D32` a `83&nbsp;%`, „100 % = nejlepší den pacienta“, „288 vzorků tepu“, `Kvalita dat wearables: 83%` (komentář: lékařský souhrn) a „nelze ji srovnávat mezi pacienty“.

**Meze:** Jen tento vstup. Vazba: [CALC-WEARABLE-DATA-QUALITY](../../medicina/kvalita-dat-wearables.md).

<a id="symbol-b4faace499924038"></a>
#### 19. Krátká řada HRV: složka má „data chybí“

**ID:** `SYMBOL-b4faace499924038` · **Funkce:** `385–391` · **Původní název:** `test_html_oura_used_but_hrv_short_says_data_missing_for_that_component`

**Příprava:** Přehled z [`_overview`](#symbol-edf39c96f7f1c632) s Ourou, skóre z [`_gw`](#symbol-bb8bfa46f6777858) bez trendu HRV; HTML z [`_render`](#symbol-f0a3c69265580cfa) nad [`_adv`](#symbol-d7988724b3d070fa).

**Požadovaný assert contract:** HTML obsahuje `data za toto období chybí (trend HRV potřebuje`, `Složky HRV trend: data za toto období chybí` a `4 z 5 složek`.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-3f534ea7daca78ec"></a>
#### 20. Starší JSON wellness bez nových polí se vykreslí

**ID:** `SYMBOL-3f534ea7daca78ec` · **Funkce:** `394–402` · **Původní název:** `test_html_legacy_wellness_json_without_expected_still_renders`

**Příprava:** Ručně složený starší slovník wellness (skóre 88, pět složek s příspěvky a vahami, bez `expected` a `status`); HTML z [`_render`](#symbol-f0a3c69265580cfa).

**Požadovaný assert contract:** HTML obsahuje `GlucoBite Wellness Score` a `počítá z: CGM + Oura Ring`.

**Meze:** Že render nespadne, plyne jen z toho, že se HTML vrátí. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-5fd498f8070f0a64"></a>
#### 21. Renderer nemá napevno seznam zdrojů wearables

**ID:** `SYMBOL-5fd498f8070f0a64` · **Funkce:** `405–410` · **Původní název:** `test_report_html_has_no_hardcoded_wearable_source_list`

**Příprava:** Text souboru modulu `routers.report_html` (přes `__file__`).

**Požadovaný assert contract:** Text nemá slovník Oura/Garmin ani seznam `oura`, `garmin`, `health_connect` v uvedeném tvaru a obsahuje `ABSENT_TEXT_NO_DATA` i `ABSENT_TEXT_NOT_COLLECTED`.

**Meze:** Hledají se přesné řetězce včetně komentářů; jiný zápis seznamu by případ nezachytil. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-023053c6d64783e2"></a>
#### 22. Pravidlo „zdroj je nastavený“

**ID:** `SYMBOL-023053c6d64783e2` · **Funkce:** `417–421` · **Původní název:** `test_is_configured_rule`

**Příprava:** [`is_configured`](../backend/registr-wearables.md#symbol-cdf712277b2e7e3a) se čtyřmi kombinacemi připojení a dat.

**Požadovaný assert contract:** Připojený bez dat je nastavený; odpojený s daty není; neurčený (Health Connect) s daty je; neurčený bez dat není.

**Meze:** Jen tyto čtyři kombinace. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-021064e763736b25"></a>
#### 23. Klasifikace pokrytí pro sedm stavů

**ID:** `SYMBOL-021064e763736b25` · **Funkce:** `433–434` · **Dekorátor:** ř. 424–432 · **Původní název:** `test_classify_coverage`

**Příprava:** Parametry `kw` a `expected` ze sedmi kombinací (nenastavený s daty; nastavený s 90 % a mezerou 1 den; s 20 %; s mezerou 5 dní; bez dat 10 dní od spárování; 2 dny; bez data spárování); [`classify_coverage`](../backend/proaktivni-signaly.md#symbol-5e6e82ec4355434a) s `no_attention` nepravda.

**Požadovaný assert contract:** Výsledky v pořadí: (`None`, nepravda), (`ok`, nepravda), (`gap`, pravda), (`gap`, pravda), (`never_arrived`, pravda), (`pending`, nepravda), (`pending`, nepravda).

**Meze:** Jen těchto sedm bodů; hranice prahů případ nevyčísluje. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-069d05c53e900af9"></a>
#### 24. Health Connect nikdy nežádá pozornost

**ID:** `SYMBOL-069d05c53e900af9` · **Funkce:** `437–439` · **Původní název:** `test_classify_coverage_health_connect_never_needs_attention`

**Příprava:** [`classify_coverage`](../backend/proaktivni-signaly.md#symbol-5e6e82ec4355434a) pro nastavený zdroj s daty, 0 % a mezerou 30 dní při `no_attention` pravda.

**Požadovaný assert contract:** Výsledek je (`gap`, nepravda).

**Meze:** Jen tento vstup. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-e021dfef397f7b63"></a>
#### 25. Odpojený zdroj se starými daty v pokrytí není

**ID:** `SYMBOL-e021dfef397f7b63` · **Funkce:** `458–465` · **Původní název:** `test_coverage_disconnected_source_with_old_data_is_omitted_entirely`

**Příprava:** [`_coverage_db`](#symbol-875bd42989ce3208) bez tokenů a se spánkem Oury před 30 dny; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Pokrytí je prázdný seznam.

**Meze:** Podle docstringu jádro rozboru B-01. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-a99513e8c6d41cbe"></a>
#### 26. Připojený zdroj s mezerou dál hlásí

**ID:** `SYMBOL-a99513e8c6d41cbe` · **Funkce:** `468–475` · **Původní název:** `test_coverage_connected_source_with_gap_still_alerts`

**Příprava:** [`_coverage_db`](#symbol-875bd42989ce3208) s tokenem Oury, posledním spánkem před 30 dny a spárováním před 200 dny; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Pokrytí má jen `oura`; `needs_attention` pravda, `state` `gap` a `configured` pravda.

**Meze:** Jen tento vstup. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-0c359d5f72189c38"></a>
#### 27. Spárováno 10 dní bez dat je vidět, čerstvě spárované ne

**ID:** `SYMBOL-0c359d5f72189c38` · **Funkce:** `478–486` · **Původní název:** `test_coverage_connected_never_arrived_after_a_week_is_visible`

**Příprava:** [`_coverage_db`](#symbol-875bd42989ce3208) s tokenem Garminu spárovaným před 10 dny a druhá s 1 dnem; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Po 10 dnech má Garmin stav `never_arrived` a `needs_attention` pravda; po 1 dni stav `pending` a `needs_attention` nepravda.

**Meze:** Jen tyto dva body. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-2ff7fdea4b1cc2e9"></a>
#### 28. Health Connect má řádek podle dat, ale nežádá pozornost

**ID:** `SYMBOL-2ff7fdea4b1cc2e9` · **Funkce:** `489–495` · **Původní název:** `test_coverage_health_connect_row_from_data_but_never_attention`

**Příprava:** [`_coverage_db`](#symbol-875bd42989ce3208) jen s posledním dnem Health Connectu před 30 dny; [`compute_wearables_coverage`](../backend/proaktivni-signaly.md#symbol-fbb222475e44ddb1) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Pokrytí má jen `health_connect`, `ever` pravda a `needs_attention` nepravda.

**Meze:** Jen tento vstup. Vazba: [CALC-PROACTIVE-COVERAGE](../../medicina/proaktivni-signaly.md).

<a id="symbol-d7330b56f41ea011"></a>
#### 29. Pokrytí prochází registr, ne vlastní seznam

**ID:** `SYMBOL-d7330b56f41ea011` · **Funkce:** `498–501` · **Původní název:** `test_coverage_iterates_registry_not_a_local_list`

**Příprava:** Text souboru modulu `services.proactive_alerts_service`.

**Požadovaný assert contract:** Text nemá n-tici `("oura", "Oura", OuraDailySleep)` a obsahuje `all_sources()`.

**Meze:** Hledají se řetězce včetně komentářů. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-52f31ffd3f46a01e"></a>
#### 30. Čerstvost vynechá odpojený Garmin, připojený je zastaralý

**ID:** `SYMBOL-52f31ffd3f46a01e` · **Funkce:** `522–536` · **Původní název:** `test_source_freshness_omits_disconnected_garmin_with_stale_data`

**Příprava:** Import `routers.statistics` uvnitř případu; [`_freshness_db`](#symbol-8d3d6344f3fda121) s posledními daty Garminu před 3 dny bez tokenu a s tokenem; [`get_source_freshness`](../backend/statistiky-signaly-trendy.md#symbol-5ec482bf71358108) s uživatelem [`_User`](#symbol-0c8149d2273bde82) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Bez tokenu je seznam zdrojů prázdný. S tokenem má Garmin `stale`, `ever` a `configured` pravda, stav `stale`, očekávaný interval 30 min a druh `realtime`.

**Meze:** Podle docstringu jádro nálezu B-03. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-1f5ca602e8e42446"></a>
#### 31. Připojená Oura bez dat a prahy z registru

**ID:** `SYMBOL-1f5ca602e8e42446` · **Funkce:** `539–549` · **Původní název:** `test_source_freshness_connected_never_arrived_and_thresholds_from_registry`

**Příprava:** Import `routers.statistics`; [`_freshness_db`](#symbol-8d3d6344f3fda121) s tokenem Oury bez dat; [`get_source_freshness`](../backend/statistiky-signaly-trendy.md#symbol-5ec482bf71358108) s [`_User`](#symbol-0c8149d2273bde82) přes [`_run`](#symbol-35fb07808f2703e6); text souboru routeru.

**Požadovaný assert contract:** Oura má `ever` a `stale` nepravda, stav `never_arrived`, interval 1440 min a druh `daily`. Text routeru nemá n-tici `("garmin", "Garmin", GarminRealtimeReading`.

**Meze:** Že prahy pocházejí z registru, případ dokládá jen nepřítomností této n-tice v textu routeru. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-9ac08a0b6f9026b7"></a>
#### 32. `wearables.daily` rozliší „chybí“ a „nenastaveno“

**ID:** `SYMBOL-9ac08a0b6f9026b7` · **Funkce:** `552–569` · **Původní název:** `test_wearables_daily_splits_missing_and_not_configured`

**Příprava:** Fixture `monkeypatch`; import `routers.wearables`; vnořené atrapy [`test_wearables_daily_splits_missing_and_not_configured._no_data`](#symbol-98625b1afce318a3) (prázdná data) a [`test_wearables_daily_splits_missing_and_not_configured._ov`](#symbol-9c903bb271cc511f) (přehled z [`_overview`](#symbol-edf39c96f7f1c632) s Ourou bez dat) nahradí `resolve_daily` a `build_report_overview` routeru; [`RoutingDb`](#symbol-f02bbffc8329e21b) s pravidlem z [`_has`](#symbol-eb7d9f7f328b612f) pro preference vracejícím [`_Res`](#symbol-a4f366cb05c3cbae) s `None`; [`get_wearable_daily`](../backend/priorita-wearables.md#symbol-a1455eee9b79df67) pro 7 dní a metriky `hrv`, `stress`, `steps` s [`_User`](#symbol-0c8149d2273bde82) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** `hrv` je mezi chybějícími; `stress` je mezi nenastavenými a ne mezi chybějícími; `steps` je mezi nenastavenými.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-4ec3fbe4dace2930"></a>
#### 33. Při chybě přehledu spadne vše do „chybí“

**ID:** `SYMBOL-4ec3fbe4dace2930` · **Funkce:** `572–585` · **Původní název:** `test_wearables_daily_falls_back_to_missing_when_overview_fails`

**Příprava:** Fixture `monkeypatch`; atrapy [`test_wearables_daily_falls_back_to_missing_when_overview_fails._no_data`](#symbol-a30e71dbe5aebd40) a [`test_wearables_daily_falls_back_to_missing_when_overview_fails._boom`](#symbol-59455d07659dc24c) (vyvolá `RuntimeError`); [`RoutingDb`](#symbol-f02bbffc8329e21b) z [`_has`](#symbol-eb7d9f7f328b612f) a [`_Res`](#symbol-a4f366cb05c3cbae); [`get_wearable_daily`](../backend/priorita-wearables.md#symbol-a1455eee9b79df67) pro metriku `stress` s [`_User`](#symbol-0c8149d2273bde82) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Chybějící jsou přesně `stress` a nenastavené žádné.

**Meze:** Jen tento vstup. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-a2ff6d0de5577caa"></a>
#### 34. Klasifikace toku dat z Garminu

**ID:** `SYMBOL-a2ff6d0de5577caa` · **Funkce:** `595–601` · **Původní název:** `test_classify_garmin_ingest`

**Příprava:** Pevný čas `NOW` 9. 9. 2026 12:00 UTC; [`classify_garmin_ingest`](../backend/oura-sber.md#symbol-33dfbf67e706cb37) s pěti kombinacemi.

**Požadovaný assert contract:** Nepřipojený: `not_connected`; data před 5 h: `ok`; data před 49 h: `stale`; bez dat a spárováno před 49 h: `never_arrived`; spárováno před 3 h: `pending`.

**Meze:** Čte se jen první prvek výsledku; hranice prahů případ nevyčísluje. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-343aab62d98c5fee"></a>
#### 35. Hlídač Garminu loguje chybu jen u spárovaných hodinek bez dat

**ID:** `SYMBOL-343aab62d98c5fee` · **Funkce:** `613–639` · **Původní název:** `test_garmin_watchdog_logs_error_only_for_paired_watch_without_data`

**Příprava:** Fixture `monkeypatch` nahradí `ws.logger.error` vnořenou lambdou, která zapisuje do seznamu `calls`; vyprázdní `_last_garmin_stale_log`; [`_watchdog_db`](#symbol-d6f88fd43cc0fd38) v pěti situacích; [`_check_garmin_ingest_health`](../backend/oura-sber.md#symbol-b69fa571679fccb6) přes [`_run`](#symbol-35fb07808f2703e6).

**Požadovaný assert contract:** Bez hodinek: `not_connected` a žádný zápis. Data před 2 h: `ok` a žádný zápis. Data před 3 dny a hodinky se ozvaly před 1 h: `stale`, jeden zápis `wearables.garmin.ingest_stale` s `watch_pinging` pravda. Druhý běh o hodinu později zápis nepřidá (komentář: throttle 12 h). Po vyprázdnění paměti a spárování před 10 dny bez dat pro uživatele 2: `never_arrived` a poslední zápis má `user_id` 2.

**Meze:** Délku throttle případ nevyčísluje, ověřuje jen bod +1 h. Vazba: bez CALC karty (případ kontroluje stav zdroje nebo odpověď endpointu, ne výpočetní kartu).

<a id="symbol-897ffe9e3a53f467"></a>
#### 36. Registr wearables neimportuje kód dávkování ani alarmů

**ID:** `SYMBOL-897ffe9e3a53f467` · **Funkce:** `646–668` · **Původní název:** `test_registry_is_not_imported_by_dosing_or_alarm_code`

**Příprava:** Kořen backendu podle souboru registru; soubory `services/*.py` a `routers/*.py`; potom `*.py` v kořeni a rekurzivně ve viditelných podsložkách kromě `tests`.

**Požadovaný assert contract:** Žádný soubor, jehož jméno obsahuje `iob`, `bolus`, `insulin`, `alarm`, `cgm_source` nebo `glucose`, neobsahuje text `wearable_source_registry`. Slovo `ir_modifier` se mimo cesty s `tests` vyskytuje přesně v souborech `export_report.py` a `report_html.py`.

**Meze:** Kontrola jmen souborů a textu; importy přes jiné jméno modulu by nezachytila. Komentář popisuje opravu procházení z 21. 9. 2026 (skryté adresáře se přeskakují). Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wearables-individual-100-2026-09-09"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wearables_individual_100_2026_09_09.py` · **Umístění:** `1–668` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: zadání majitele „individuálních 100 %“ (9. 9. 2026), šest pravidel a běh bez databáze s `--noconftest`; `report_html` podle něj vyžaduje Python 3.12. Importuje `asyncio`, `re`, `datetime`, `pathlib.Path`, `pytest`, `routers.export_report` (`er`), `routers.report_html` (`rh`), `proactive_alerts_service` (`pas`), registr wearables (`wsr`) a `tasks.wearables_sync` (`ws`). Konstanty `D0` a `NOW` nemají vlastní identitu.

<a id="symbol-7df2b34d5d924347"></a>
#### `setup_schema`

**ID:** `SYMBOL-7df2b34d5d924347` · **Umístění:** `45–46` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-35fb07808f2703e6"></a>
#### `_run`

**ID:** `SYMBOL-35fb07808f2703e6` · **Umístění:** `49–50` · **Role:** pomocná definice

Vstup: korutina; spustí ji přes `asyncio.run` a vrátí výsledek. Podle výskytu jména ve zdroji ho používá 10 z 36 případů modulu (č. 7, 25, 26, 27, 28, 30, 31, 32, 33, 35).

<a id="symbol-a4f366cb05c3cbae"></a>
#### `_Res`

**ID:** `SYMBOL-a4f366cb05c3cbae` · **Umístění:** `57–71` · **Role:** pomocná definice

Atrapa výsledku dotazu s jednou skalární hodnotou a seznamem řádků. Podle výskytu jména ve zdroji ho používají 3 z 36 případů modulu (č. 7, 32, 33); dále helpery [`RoutingDb`](#symbol-f02bbffc8329e21b), [`_coverage_db`](#symbol-875bd42989ce3208), [`_freshness_db`](#symbol-8d3d6344f3fda121), [`_watchdog_db`](#symbol-d6f88fd43cc0fd38).

<a id="symbol-b1a8b58204ca116b"></a>
#### `_Res.__init__` (metoda)

**ID:** `SYMBOL-b1a8b58204ca116b` · **Umístění:** `58–59` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-a4f366cb05c3cbae)

Vstupy: skalár a řádky (výchozí `None` a prázdný seznam); uloží je.

<a id="symbol-058d493d7643a14f"></a>
#### `_Res.scalar` (metoda)

**ID:** `SYMBOL-058d493d7643a14f` · **Umístění:** `61–62` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-a4f366cb05c3cbae)

Vrátí uložený skalár.

<a id="symbol-386af83e9557bc57"></a>
#### `_Res.scalar_one_or_none` (metoda)

**ID:** `SYMBOL-386af83e9557bc57` · **Umístění:** `64–65` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-a4f366cb05c3cbae)

Vrátí uložený skalár.

<a id="symbol-c16d1896175c2ee8"></a>
#### `_Res.all` (metoda)

**ID:** `SYMBOL-c16d1896175c2ee8` · **Umístění:** `67–68` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-a4f366cb05c3cbae)

Vrátí kopii seznamu řádků.

<a id="symbol-b9ce4a7ce84439a7"></a>
#### `_Res.fetchall` (metoda)

**ID:** `SYMBOL-b9ce4a7ce84439a7` · **Umístění:** `70–71` · **Role:** pomocná definice · **Vlastník:** [`_Res`](#symbol-a4f366cb05c3cbae)

Vrátí kopii seznamu řádků.

<a id="symbol-f02bbffc8329e21b"></a>
#### `RoutingDb`

**ID:** `SYMBOL-f02bbffc8329e21b` · **Umístění:** `74–87` · **Role:** pomocná definice

Falešná session: podle docstringu seznam pravidel (predikát nad textem SQL, výsledek), vyhrává první shoda. Podle výskytu jména ve zdroji ho používají 3 z 36 případů modulu (č. 7, 32, 33); dále helpery [`_coverage_db`](#symbol-875bd42989ce3208), [`_freshness_db`](#symbol-8d3d6344f3fda121), [`_watchdog_db`](#symbol-d6f88fd43cc0fd38).

<a id="symbol-d3add0da919ecf4b"></a>
#### `RoutingDb.__init__` (metoda)

**ID:** `SYMBOL-d3add0da919ecf4b` · **Umístění:** `77–79` · **Role:** pomocná definice · **Vlastník:** [`RoutingDb`](#symbol-f02bbffc8329e21b)

Vstup: pravidla; uloží je a založí prázdný seznam `stmts`.

<a id="symbol-c67573ae68071ac6"></a>
#### `RoutingDb.execute` (metoda)

**ID:** `SYMBOL-c67573ae68071ac6` · **Umístění:** `81–87` · **Role:** pomocná definice · **Vlastník:** [`RoutingDb`](#symbol-f02bbffc8329e21b)

Asynchronní; převede dotaz na text, připíše ho do `stmts` a vrátí výsledek prvního pravidla, jehož predikát platí (volatelný výsledek zavolá). Bez shody vrátí [`_Res`](#symbol-a4f366cb05c3cbae) s `None` a prázdnými řádky.

<a id="symbol-eb7d9f7f328b612f"></a>
#### `_has`

**ID:** `SYMBOL-eb7d9f7f328b612f` · **Umístění:** `90–94` · **Role:** pomocná definice

Vstup: slova; vrátí predikát [`_has._p`](#symbol-1210fe54bfa00598), který platí, když text SQL obsahuje všechna slova bez ohledu na velikost písmen. Podle výskytu jména ve zdroji ho používají 3 z 36 případů modulu (č. 7, 32, 33); dále helpery [`_coverage_db`](#symbol-875bd42989ce3208), [`_freshness_db`](#symbol-8d3d6344f3fda121), [`_watchdog_db`](#symbol-d6f88fd43cc0fd38).

<a id="symbol-1210fe54bfa00598"></a>
#### `_has._p` (vnořená funkce)

**ID:** `SYMBOL-1210fe54bfa00598` · **Umístění:** `91–93` · **Role:** pomocná definice · **Vlastník:** [`_has`](#symbol-eb7d9f7f328b612f)

Vstup: text SQL; převede ho na malá písmena a vrátí pravdu, když obsahuje všechna zadaná slova. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `_has`) na ř. 94.

<a id="symbol-b59e9e169d7654de"></a>
#### `_own`

**ID:** `SYMBOL-b59e9e169d7654de` · **Umístění:** `97–99` · **Role:** pomocná definice

Vstupy jménem: klíče zdrojů s hodnotou připojení. Vrátí slovník [`SourceOwnership`](../backend/registr-wearables.md#symbol-7fffe6e9b92d75b5) s popiskem z [`label_for`](../backend/registr-wearables.md#symbol-43e7a75c2e7727e4). Podle výskytu jména ve zdroji ho žádný z 36 případů modulu nevolá přímo; používá ho helper [`_overview`](#symbol-edf39c96f7f1c632).

<a id="symbol-edf39c96f7f1c632"></a>
#### `_overview`

**ID:** `SYMBOL-edf39c96f7f1c632` · **Umístění:** `102–103` · **Role:** pomocná definice

Vstupy jménem: připojení Oury, Garminu a Health Connectu a počty dnů. Vrátí přehled z [`build_overview`](../backend/registr-wearables.md#symbol-9970e62c5b95ae46) nad vlastnictvím z [`_own`](#symbol-b59e9e169d7654de). Podle výskytu jména ve zdroji ho používá 11 z 36 případů modulu (č. 4, 5, 6, 7, 14, 15, 16, 17, 18, 19, 32).

<a id="symbol-bb8bfa46f6777858"></a>
#### `_gw`

**ID:** `SYMBOL-bb8bfa46f6777858` · **Umístění:** `192–196` · **Role:** pomocná definice

Vstupy jménem přepíší výchozí parametry (TIR 70.0, období 14 dní, bez hypoglykémií a hodnot Oury, 4000 měření CGM). Vrátí výsledek [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b). Podle výskytu jména ve zdroji ho používá 8 z 36 případů modulu (č. 8, 9, 10, 11, 12, 13, 18, 19); dále helper [`_adv`](#symbol-d7988724b3d070fa).

<a id="symbol-f0a3c69265580cfa"></a>
#### `_render`

**ID:** `SYMBOL-f0a3c69265580cfa` · **Umístění:** `290–305` · **Role:** pomocná definice

Vstup: slovník `advanced`, doplněný o profil s cílem 3.9 až 10.0 a `tir_std_pct` 80.0. Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) za 14 dní se syntetickým CGM (TIR 80 %, 4000 měření), prázdným inzulinem a kvalitou bez Garminu a vrátí české HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0). Podle výskytu jména ve zdroji ho používá 5 z 36 případů modulu (č. 16, 17, 18, 19, 20).

<a id="symbol-5b743d1cde557cf2"></a>
#### `_dsu`

**ID:** `SYMBOL-5b743d1cde557cf2` · **Umístění:** `308–312` · **Role:** pomocná definice

Vstup: přehled wearables. Vrátí [`_build_data_sources_used`](../backend/report-zdroje-metadata.md#symbol-567b436e5747be35) bez dat wearables, s inzulinem, CGM 90 %, 10 jídly, 14 dny a zdrojem `dexcom`. Podle výskytu jména ve zdroji ho žádný z 36 případů modulu nevolá přímo; používá ho helper [`_adv`](#symbol-d7988724b3d070fa).

<a id="symbol-d7988724b3d070fa"></a>
#### `_adv`

**ID:** `SYMBOL-d7988724b3d070fa` · **Umístění:** `315–324` · **Role:** pomocná definice

Vstup: přehled a jménem wellness a kvalita dat. Vrátí `advanced` s přehledem, zdroji dat z [`_dsu`](#symbol-5b743d1cde557cf2), wellness (zadaným, jinak z [`_gw`](#symbol-bb8bfa46f6777858) podle stavu Oury z [`states_by_key`](../backend/registr-wearables.md#symbol-b4cbe10f9742a8a6)), kvalitou, jedním denním skóre a prázdnou korelací stresu. Podle výskytu jména ve zdroji ho používají 4 z 36 případů modulu (č. 16, 17, 18, 19).

<a id="symbol-875bd42989ce3208"></a>
#### `_coverage_db`

**ID:** `SYMBOL-875bd42989ce3208` · **Umístění:** `442–455` · **Role:** pomocná definice

Vstupy jménem: počty tokenů Oury a Garminu, poslední dny Oury, Garminu a Health Connectu a časy spárování. Vrátí [`RoutingDb`](#symbol-f02bbffc8329e21b) s pravidly z [`_has`](#symbol-eb7d9f7f328b612f) a výsledky [`_Res`](#symbol-a4f366cb05c3cbae) pro počty tokenů, minima spárování, maxima dat a prázdné řady dnů. Podle výskytu jména ve zdroji ho používají 4 z 36 případů modulu (č. 25, 26, 27, 28).

<a id="symbol-0c8149d2273bde82"></a>
#### `_User`

**ID:** `SYMBOL-0c8149d2273bde82` · **Umístění:** `504–505` · **Role:** pomocná definice

Atrapa uživatele s `id` 7. Podle výskytu jména ve zdroji ho používají 4 z 36 případů modulu (č. 30, 31, 32, 33).

<a id="symbol-8d3d6344f3fda121"></a>
#### `_freshness_db`

**ID:** `SYMBOL-8d3d6344f3fda121` · **Umístění:** `508–519` · **Role:** pomocná definice

Vstupy jménem: počty tokenů Oury a Garminu, poslední data Garminu a poslední tep Oury. Vrátí [`RoutingDb`](#symbol-f02bbffc8329e21b) s pravidly z [`_has`](#symbol-eb7d9f7f328b612f) a výsledky [`_Res`](#symbol-a4f366cb05c3cbae); dotaz na `oura_tokens` vrací `None` (komentář: žádný token). Podle výskytu jména ve zdroji ho používají 2 z 36 případů modulu (č. 30, 31).

<a id="symbol-98625b1afce318a3"></a>
#### `test_wearables_daily_splits_missing_and_not_configured._no_data` (vnořená funkce)

**ID:** `SYMBOL-98625b1afce318a3` · **Umístění:** `555–556` · **Role:** pomocná definice · **Vlastník:** [případ 3.32 `test_wearables_daily_splits_missing_and_not_configured`](#symbol-9ac08a0b6f9026b7)

Asynchronní atrapa `resolve_daily`; vrátí prázdný slovník. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 32) na ř. 561.

<a id="symbol-9c903bb271cc511f"></a>
#### `test_wearables_daily_splits_missing_and_not_configured._ov` (vnořená funkce)

**ID:** `SYMBOL-9c903bb271cc511f` · **Umístění:** `558–559` · **Role:** pomocná definice · **Vlastník:** [případ 3.32 `test_wearables_daily_splits_missing_and_not_configured`](#symbol-9ac08a0b6f9026b7)

Asynchronní atrapa [`build_report_overview`](../backend/registr-wearables.md#symbol-4cfacc07c81eb903); vrátí přehled z [`_overview`](#symbol-edf39c96f7f1c632) s Ourou bez dat. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 32) na ř. 562.

<a id="symbol-a30e71dbe5aebd40"></a>
#### `test_wearables_daily_falls_back_to_missing_when_overview_fails._no_data` (vnořená funkce)

**ID:** `SYMBOL-a30e71dbe5aebd40` · **Umístění:** `575–576` · **Role:** pomocná definice · **Vlastník:** [případ 3.33 `test_wearables_daily_falls_back_to_missing_when_overview_fails`](#symbol-4ec3fbe4dace2930)

Asynchronní atrapa `resolve_daily`; vrátí prázdný slovník. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 33) na ř. 581.

<a id="symbol-59455d07659dc24c"></a>
#### `test_wearables_daily_falls_back_to_missing_when_overview_fails._boom` (vnořená funkce)

**ID:** `SYMBOL-59455d07659dc24c` · **Umístění:** `578–579` · **Role:** pomocná definice · **Vlastník:** [případ 3.33 `test_wearables_daily_falls_back_to_missing_when_overview_fails`](#symbol-4ec3fbe4dace2930)

Asynchronní atrapa přehledu; vyvolá `RuntimeError` se zprávou o nedostupné databázi. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 33) na ř. 582.

<a id="symbol-d6f88fd43cc0fd38"></a>
#### `_watchdog_db`

**ID:** `SYMBOL-d6f88fd43cc0fd38` · **Umístění:** `604–610` · **Role:** pomocná definice

Vstupy jménem: počet tokenů (výchozí 1), poslední data, čas spárování a poslední ozvání hodinek. Vrátí [`RoutingDb`](#symbol-f02bbffc8329e21b) s pravidly z [`_has`](#symbol-eb7d9f7f328b612f) a výsledky [`_Res`](#symbol-a4f366cb05c3cbae). Podle výskytu jména ve zdroji ho používá 1 z 36 případů modulu (č. 35).

## Modul 4: `test_wellness_db_2026_08.py`

**Zdroj:** `backend/tests/test_wellness_db_2026_08.py`

Serverový modul s databází PostgreSQL (značka modulu `pytestmark = pytest.mark.db`) je podle docstringu chybějící pojistka denního Wellness Score proti skutečným řádkům: SQLAlchemy si řádky skládá sama, takže rozchod `select(...)` s kódem nad řádky spadne zde. Docstring výslovně zakazuje přepis na falešnou databázi. Měření CGM zakládá helper [`_add`](#symbol-dbdaf33359395ef6); volá se [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2). Příprava závisí na fixture [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Tři asynchronní případy nemají značku `asyncio` a spoléhají na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-6c735a20f30f7f3b"></a>
#### 1. Denní skóre nad skutečnými řádky a pražské dny

**ID:** `SYMBOL-6c735a20f30f7f3b` · **Funkce:** `35–69` · **Původní název:** `test_wellness_scores_run_against_real_rows`

**Příprava:** Období 14. až 16. 7. 2026 v časovém pásmu `REPORT_TZ`; přes [`_add`](#symbol-dbdaf33359395ef6) 10 měření 6.0 od 14. 7. 8:00 UTC, jedno měření 3.2 ve 23:30 UTC 14. 7. (komentář: 01:30 pražského času 15. 7.) a 9 měření 6.0 od 15. 7. 8:00 UTC; `flush`.

**Požadovaný assert contract:** Dny jsou přesně 14. a 15. 7. 2026; TIR 14. 7. je 100.0 a 15. 7. je 90.0 (měření z 23:30 UTC patří do 15. 7.). U obou dnů je `is_red_flag` typu `bool`, `score` je `None`, `unavailable` pravda a `unavailable_reason` je `low_coverage` (komentář: N3 / CL-NEW-04, 28. 9. 2026, 10 měření za den je pokrytí asi 3 %).

**Meze:** Skóre samotné se nevyhodnotí kvůli nízkému pokrytí; případ ověřuje jen přiřazení dnů, TIR a důvod nedostupnosti. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-866b9e9ad5ae7afd"></a>
#### 2. Ruční měření a kalibrace do denního TIR nevstupují

**ID:** `SYMBOL-866b9e9ad5ae7afd` · **Funkce:** `72–92` · **Původní název:** `test_wellness_excludes_manual_and_calibration`

**Příprava:** Období 14. až 15. 7. 2026; přes [`_add`](#symbol-dbdaf33359395ef6) 10 měření 6.0, 5 ručních měření 3.0 (zdroj `manual`) a 5 kalibrací 3.0.

**Požadovaný assert contract:** Je přesně jeden den a jeho TIR je 100.0.

**Meze:** Skóre případ nečte. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-b8c9b68f4273e1b8"></a>
#### 3. Prázdné období vrátí prázdný seznam

**ID:** `SYMBOL-b8c9b68f4273e1b8` · **Funkce:** `95–100` · **Původní název:** `test_wellness_empty_period_returns_empty_list`

**Příprava:** Období 14. až 16. 7. 2026 v časovém pásmu `REPORT_TZ` bez dat.

**Požadovaný assert contract:** Výsledek je prázdný seznam.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wellness-db-2026-08"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wellness_db_2026_08.py` · **Umístění:** `1–100` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: Wellness Score proti reálné PostgreSQL jako pojistka, která chyběla, když byl modul `test_wellness_prague_2026_07.py` půl roku červený; nepřepisovat na falešnou DB. Importuje `datetime`, `pytest`, model `GlucoseReading` a z routeru reportu `REPORT_TZ` a `calc_wellness_scores`. Značka modulu `pytestmark = pytest.mark.db`.

<a id="symbol-dbdaf33359395ef6"></a>
#### `_add`

**ID:** `SYMBOL-dbdaf33359395ef6` · **Umístění:** `28–32` · **Role:** pomocná definice

Vstupy: session, uživatel, čas, hodnota, klíč idempotence a jménem zdroj (výchozí `dexcom_share`) a příznak kalibrace. Přidá do session `GlucoseReading` s `is_deleted` nepravda (bez `flush`). Podle výskytu jména ve zdroji ho používají 2 z 3 případů modulu (č. 1, 2).

## Modul 5: `test_wellness_prague_2026_07.py`

**Zdroj:** `backend/tests/test_wellness_prague_2026_07.py`

Serverový modul bez databáze hlídá podle docstringu opravu AUDIT-FIX 2026-07 (kap. 2.6) v [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2): denní okna od pražské půlnoci a filtr jen senzorových měření CGM. Docstring popisuje přepis z 28. 8. 2026: od úpravy výkonu (PERF-FIX) dělá funkce jeden rozsahový dotaz na zdroj a dny skládá v paměti podle [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de), proto atrapy řádků musejí mít atributy `value` a `timestamp`. Dotazy obsluhuje falešná [`RoutingFakeDb`](#symbol-4b8c50428749ffc1), která zaznamenává statementy; období skládá [`_period`](#symbol-76e02bb9740c5a81) přes [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6), měření [`_cgm_at`](#symbol-7d944be9c0dec332) a asynchronní volání [`_run`](#symbol-d81f7b12ed955330). Vlastní fixture [`setup_schema`](#symbol-35f5997d5bbe267e) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-a3078dc19c7788a9"></a>
#### 1. Dny se dělí pražskou půlnocí (léto)

**ID:** `SYMBOL-a3078dc19c7788a9` · **Funkce:** `136–153` · **Původní název:** `test_days_are_bucketed_by_prague_midnight_summer`

**Příprava:** Období 3 dny do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); čtyři měření z [`_cgm_at`](#symbol-7d944be9c0dec332) (13. 7. 10:00 a 23:30 UTC, 14. 7. 10:00 a 22:30 UTC); falešná [`RoutingFakeDb`](#symbol-4b8c50428749ffc1) a [`calc_wellness_scores`](../backend/report-wellness.md#symbol-8f086452b2f7e1e2) přes [`_run`](#symbol-d81f7b12ed955330).

**Požadovaný assert contract:** Dny jsou 13., 14. a 15. 7. 2026 (měření ve 23:30 a 22:30 UTC patří podle komentářů do následujícího pražského dne). Na CGM i Garmin padl právě jeden dotaz.

**Meze:** Hodnoty skóre případ nečte. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-87e155e28c45ebff"></a>
#### 2. Hranice rozsahového dotazu jsou pražské půlnoci

**ID:** `SYMBOL-87e155e28c45ebff` · **Funkce:** `157–169` · **Původní název:** `test_range_query_bounds_are_prague_midnights`

**Příprava:** Období 3 dny do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); jedno měření z [`_cgm_at`](#symbol-7d944be9c0dec332); datetime parametry prvního dotazu CGM z [`_dt_params`](#symbol-1379cd939fd2942c); převod přes [`to_local`](../backend/report-cas-a-podane-davky.md#symbol-f477dd1bb7d3c5de).

**Požadovaný assert contract:** Dolní mez je místní půlnoc 13. 7. 2026, horní mez místní půlnoc 16. 7. 2026 a dolní mez v UTC má hodinu 22.

**Meze:** Jen letní čas. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-0e1030af8a252ab2"></a>
#### 3. Okno a dny přes jarní změnu času

**ID:** `SYMBOL-0e1030af8a252ab2` · **Funkce:** `173–192` · **Původní název:** `test_window_and_buckets_across_spring_dst`

**Příprava:** Období 3 dny do 31. 3. 2026 z [`_period`](#symbol-76e02bb9740c5a81) (28. až 30. 3., změna času 29. 3.); tři měření z [`_cgm_at`](#symbol-7d944be9c0dec332); meze z [`_dt_params`](#symbol-1379cd939fd2942c).

**Požadovaný assert contract:** Obě meze jsou místní půlnoci, rozdíl mezí v UTC je 71.0 h a dny jsou 28., 29. a 30. 3. 2026.

**Meze:** Komentář vysvětluje nutnost převodu do UTC před odečtením; případ to dodržuje. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-0a9de63319d2f079"></a>
#### 4. Dotaz CGM filtruje ruční měření a kalibrace

**ID:** `SYMBOL-0a9de63319d2f079` · **Funkce:** `196–216` · **Původní název:** `test_cgm_query_filters_manual_and_calibration`

**Příprava:** Období 1 den do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); jedno měření z [`_cgm_at`](#symbol-7d944be9c0dec332); text a parametry prvního dotazu CGM a text dotazu Garmin.

**Požadovaný assert contract:** Text dotazu CGM obsahuje `source NOT IN`, `is_calibration`, `is_deleted` a `quality_flag`; mezi řetězcovými nebo seznamovými parametry je `manual`. Text dotazu Garmin neobsahuje `source` ani `is_calibration`.

**Meze:** Kontroluje se přítomnost sloupců v textu, ne směr podmínek. Komentář popisuje zobecnění filtru z 28. 8. 2026. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-bcc2c1354ff8f69e"></a>
#### 5. Vzorec skóre na známých datech

**ID:** `SYMBOL-bcc2c1354ff8f69e` · **Funkce:** `220–240` · **Původní název:** `test_score_formula_unchanged`

**Příprava:** Období 1 den do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); 224 měření [`_CgmRow`](#symbol-dc02fbdab467d5e6) 5.0 a 56 měření 3.5 po 5 min od pražské půlnoci 15. 7.; dva řádky [`_GarminRow`](#symbol-2ca17d9bc859c953) (Body Battery 80 a 60, stres 20 a 40) v 10:00 UTC; falešná [`RoutingFakeDb`](#symbol-4b8c50428749ffc1) a [`_run`](#symbol-d81f7b12ed955330).

**Požadovaný assert contract:** Je jeden den s TIR 80.0, skóre 61 a `is_red_flag` pravda.

**Meze:** Rozpis 40 + 0 + 14 + 7 je jen v komentáři; případ ověřuje součet. Komentář uvádí 280 měření jako asi 97% pokrytí (N3 / CL-NEW-04). Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-3c80d5be863326da"></a>
#### 6. Den bez dat vypadne

**ID:** `SYMBOL-3c80d5be863326da` · **Funkce:** `243–248` · **Původní název:** `test_day_without_data_is_skipped`

**Příprava:** Období 2 dny do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); jedno měření z [`_cgm_at`](#symbol-7d944be9c0dec332) 15. 7.; falešná [`RoutingFakeDb`](#symbol-4b8c50428749ffc1) a [`_run`](#symbol-d81f7b12ed955330).

**Požadovaný assert contract:** Dny jsou přesně jen 15. 7. 2026.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

<a id="symbol-33d62c70bf335a50"></a>
#### 7. Příznak `is_red_flag` je vždy `bool`

**ID:** `SYMBOL-33d62c70bf335a50` · **Funkce:** `252–264` · **Původní název:** `test_red_flag_is_always_bool`

**Příprava:** Období 1 den do 16. 7. 2026 z [`_period`](#symbol-76e02bb9740c5a81); 10 měření [`_CgmRow`](#symbol-dc02fbdab467d5e6) 5.5 od 15. 7. 10:00 UTC bez dat Garmin; falešná [`RoutingFakeDb`](#symbol-4b8c50428749ffc1) a [`_run`](#symbol-d81f7b12ed955330).

**Požadovaný assert contract:** První den má `is_red_flag` přesně `False` (ne prázdný seznam).

**Meze:** Skóre případ nečte. Vazba: [CALC-REPORT-WELLNESS-DAILY](../../medicina/wellness.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wellness-prague-2026-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wellness_prague_2026_07.py` · **Umístění:** `1–264` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: AUDIT-FIX 2026-07 (pražská půlnoc a filtr jen senzorového CGM) a přepis z 28. 8. 2026 po dlouhodobě červeném stavu; databázová vrstva je falešná a testy ověřují bind parametry, klauzule WHERE a dělení na pražské dny. Importuje `asyncio`, `datetime`, `pytest` a z routeru reportu `REPORT_TZ`, `calc_wellness_scores`, `prague_period_start` a `to_local`.

<a id="symbol-35f5997d5bbe267e"></a>
#### `setup_schema`

**ID:** `SYMBOL-35f5997d5bbe267e` · **Umístění:** `51–53` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-dc02fbdab467d5e6"></a>
#### `_CgmRow`

**ID:** `SYMBOL-dc02fbdab467d5e6` · **Umístění:** `56–66` · **Role:** pomocná definice

Náhrada řádku `select(value, timestamp)` se `__slots__` `value` a `timestamp`; podle docstringu musí mít tytéž atributy jako sloupce dotazu. Podle výskytu jména ve zdroji ho používají 2 ze 7 případů modulu (č. 5, 7); dále helper [`_cgm_at`](#symbol-7d944be9c0dec332).

<a id="symbol-cb946cc714b9a01f"></a>
#### `_CgmRow.__init__` (metoda)

**ID:** `SYMBOL-cb946cc714b9a01f` · **Umístění:** `64–66` · **Role:** pomocná definice · **Vlastník:** [`_CgmRow`](#symbol-dc02fbdab467d5e6)

Vstupy: hodnota a čas; uloží je.

<a id="symbol-2ca17d9bc859c953"></a>
#### `_GarminRow`

**ID:** `SYMBOL-2ca17d9bc859c953` · **Umístění:** `69–77` · **Role:** pomocná definice

Náhrada řádku `select(body_battery, stress, timestamp)` se stejnojmennými `__slots__`. Podle výskytu jména ve zdroji ho používá 1 ze 7 případů modulu (č. 5).

<a id="symbol-c668492cc7b9797d"></a>
#### `_GarminRow.__init__` (metoda)

**ID:** `SYMBOL-c668492cc7b9797d` · **Umístění:** `74–77` · **Role:** pomocná definice · **Vlastník:** [`_GarminRow`](#symbol-2ca17d9bc859c953)

Vstupy: Body Battery, stres a čas; uloží je.

<a id="symbol-f622ec4a169a93ca"></a>
#### `FakeResult`

**ID:** `SYMBOL-f622ec4a169a93ca` · **Umístění:** `80–85` · **Role:** pomocná definice

Atrapa výsledku dotazu s metodou `fetchall`. Podle výskytu jména ve zdroji ho žádný ze 7 případů modulu nevolá přímo; používá ho helper [`RoutingFakeDb`](#symbol-4b8c50428749ffc1).

<a id="symbol-434d919e53691814"></a>
#### `FakeResult.__init__` (metoda)

**ID:** `SYMBOL-434d919e53691814` · **Umístění:** `81–82` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-f622ec4a169a93ca)

Vstup: řádky; uloží je.

<a id="symbol-4749b2d3cc7ba3c4"></a>
#### `FakeResult.fetchall` (metoda)

**ID:** `SYMBOL-4749b2d3cc7ba3c4` · **Umístění:** `84–85` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-f622ec4a169a93ca)

Vrátí kopii seznamu řádků.

<a id="symbol-4b8c50428749ffc1"></a>
#### `RoutingFakeDb`

**ID:** `SYMBOL-4b8c50428749ffc1` · **Umístění:** `88–110` · **Role:** pomocná definice

Falešná session: směruje dotazy podle tabulky a zaznamenává statementy (podle docstringu jeden rozsahový dotaz na zdroj). Podle výskytu jména ve zdroji ho používá všech 7 případů modulu.

<a id="symbol-12d64b3903eb905d"></a>
#### `RoutingFakeDb.__init__` (metoda)

**ID:** `SYMBOL-12d64b3903eb905d` · **Umístění:** `96–100` · **Role:** pomocná definice · **Vlastník:** [`RoutingFakeDb`](#symbol-4b8c50428749ffc1)

Vstupy: řádky CGM a volitelně řádky Garmin (jinak prázdné). Uloží je a založí prázdné seznamy `cgm_stmts` a `garmin_stmts`.

<a id="symbol-adbacc118726865c"></a>
#### `RoutingFakeDb.execute` (metoda)

**ID:** `SYMBOL-adbacc118726865c` · **Umístění:** `102–110` · **Role:** pomocná definice · **Vlastník:** [`RoutingFakeDb`](#symbol-4b8c50428749ffc1)

Asynchronní; dotaz s `glucose_readings` zaznamená do `cgm_stmts` a vrátí [`FakeResult`](#symbol-f622ec4a169a93ca) s řádky CGM, dotaz s `garmin_realtime_readings` zaznamená do `garmin_stmts` a vrátí řádky Garmin; jiný dotaz vyvolá `AssertionError`.

<a id="symbol-1379cd939fd2942c"></a>
#### `_dt_params`

**ID:** `SYMBOL-1379cd939fd2942c` · **Umístění:** `113–117` · **Role:** pomocná definice

Vstup: statement. Vrátí seřazené bind parametry typu `datetime` z `stmt.compile().params`. Podle výskytu jména ve zdroji ho používají 2 ze 7 případů modulu (č. 2, 3).

<a id="symbol-d81f7b12ed955330"></a>
#### `_run`

**ID:** `SYMBOL-d81f7b12ed955330` · **Umístění:** `120–121` · **Role:** pomocná definice

Vstup: korutina; spustí ji přes `asyncio.run`. Podle výskytu jména ve zdroji ho používá všech 7 případů modulu.

<a id="symbol-76e02bb9740c5a81"></a>
#### `_period`

**ID:** `SYMBOL-76e02bb9740c5a81` · **Umístění:** `124–127` · **Role:** pomocná definice

Vstupy: rok, měsíc, den a počet dní. Vrátí začátek z [`prague_period_start`](../backend/report-cas-a-podane-davky.md#symbol-6a15f028036d2be6) pro místní půlnoc zadaného dne a konec jako tuto půlnoc v UTC (podle docstringu jako v endpointu). Podle výskytu jména ve zdroji ho používá všech 7 případů modulu.

<a id="symbol-7d944be9c0dec332"></a>
#### `_cgm_at`

**ID:** `SYMBOL-7d944be9c0dec332` · **Umístění:** `130–132` · **Role:** pomocná definice

Vstupy: datum, hodina, minuta (výchozí 0) a hodnota (výchozí 5.0). Vrátí [`_CgmRow`](#symbol-dc02fbdab467d5e6) s časem v UTC. Podle výskytu jména ve zdroji ho používá 5 ze 7 případů modulu (č. 1, 2, 3, 4, 6).

## Modul 6: `test_wellness_tir_scale_2026_09_18.py`

**Zdroj:** `backend/tests/test_wellness_tir_scale_2026_09_18.py`

Serverový modul bez databáze hlídá podle docstringu rozhodnutí majitele z 18. 9. 2026: GlucoBite Wellness Score bere TIR z `advanced["tir_std_pct"]` (mezinárodní pásmo 3,9–10,0), ne z `cgm.tir_percent` (cíl pacienta). Docstring uvádí tři důvody (kalibrace na cíl 70 %, zdánlivé zhoršení při užším cíli, srovnatelnost v čase) a cenu rozhodnutí (skóre neodpovídá hlavnímu TIR reportu; to podle něj hlídá jiný modul). Skóre bez prstenu skládá [`_score`](#symbol-6abe851ad105ca01) přes [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b); jeden případ čte zdrojový text [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f). Vlastní fixture [`setup_schema`](#symbol-497fd17e00789632) stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01), takže se schéma testovací databáze pro modul nezakládá. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-d1bce84897012258"></a>
#### 1. Jádro reportu posílá do skóre mezinárodní TIR

**ID:** `SYMBOL-d1bce84897012258` · **Funkce:** `62–80` · **Původní název:** `test_report_feeds_wellness_with_international_tir`

**Příprava:** Zdrojový text [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) přes `inspect.getsource`; úsek od `_calc_gbite_wellness(` po první `)` na konci řádku.

**Požadovaný assert contract:** Úsek obsahuje `advanced["tir_std_pct"]` a nemá přiřazení `tir = cgm.tir_percent`.

**Meze:** Podle docstringu jde o stráž nad zdrojem, ne nad chováním; skutečné volání s databází se nespouští. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-f82af8c2d6a3f663"></a>
#### 2. Docstring funkce skóre jmenuje rozhodnutí majitele

**ID:** `SYMBOL-f82af8c2d6a3f663` · **Funkce:** `83–87` · **Původní název:** `test_wellness_docstring_names_the_owner_decision`

**Příprava:** Docstring [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b).

**Požadovaný assert contract:** Obsahuje `tir_std_pct` a „18. 9. 2026“.

**Meze:** Obsah zdůvodnění případ nekontroluje. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-d45e4ab6969b16cc"></a>
#### 3. Složka TIR je kalibrovaná na cíl 70 %

**ID:** `SYMBOL-d45e4ab6969b16cc` · **Funkce:** `99–104` · **Dekorátor:** ř. 93–98 · **Původní název:** `test_tir_component_is_normalized_to_ada_target_70`

**Příprava:** Parametry `tir` a `expected_contrib`: (0.0, 0), (35.0, 15), (70.0, 30), (95.0, 30); složka `tir` ze [`_score`](#symbol-6abe851ad105ca01).

**Požadovaný assert contract:** Váha složky je 30 a příspěvek se rovná očekávané hodnotě.

**Meze:** Jen čtyři body; vzorec `min(tir / 70.0, 1.0)` uvádí docstring, případ ho dokládá jen těmito body. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-0bbf50d566c4c2a2"></a>
#### 4. Užší cíl by skóre snížil o víc než 10 bodů

**ID:** `SYMBOL-0bbf50d566c4c2a2` · **Funkce:** `107–118` · **Původní název:** `test_narrower_target_would_lower_the_score_which_is_why_we_dont_use_it`

**Příprava:** Skóre ze [`_score`](#symbol-6abe851ad105ca01) pro TIR 78.0 (podle komentáře za 3,9–10,0) a 52.0 (tatáž data za cílem 3,8–7,8).

**Požadovaný assert contract:** Skóre pro 52.0 je menší než skóre pro 78.0 minus 10.

**Meze:** Přepočet TIR mezi pásmy je jen tvrzení komentáře; případ dosazuje obě čísla ručně. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-425c0a6188585bdb"></a>
#### 5. TIR 0 % je výsledek, ne chybějící hodnota

**ID:** `SYMBOL-425c0a6188585bdb` · **Funkce:** `124–129` · **Původní název:** `test_zero_tir_is_a_result_not_a_missing_value`

**Příprava:** Složka `tir` ze [`_score`](#symbol-6abe851ad105ca01) pro TIR 0.0.

**Požadovaný assert contract:** Příspěvek 0, hodnota 0.0 a stav `included`.

**Meze:** Jen tento vstup. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-85e08edb30dbdcd3"></a>
#### 6. Chybějící TIR není totéž co nula

**ID:** `SYMBOL-85e08edb30dbdcd3` · **Funkce:** `132–141` · **Původní název:** `test_missing_tir_is_not_the_same_as_zero`

**Příprava:** Složka `tir` ze [`_score`](#symbol-6abe851ad105ca01) pro `None` a pro 0.0.

**Požadovaný assert contract:** Pro `None` je příspěvek 15 a hodnota `None`; příspěvek se liší od příspěvku pro 0.0.

**Meze:** Jen tyto dva vstupy. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

<a id="symbol-11716cc1fe846402"></a>
#### 7. Bez měření CGM je skóre vypnuté

**ID:** `SYMBOL-11716cc1fe846402` · **Funkce:** `144–149` · **Původní název:** `test_no_cgm_readings_still_disables_the_score_entirely`

**Příprava:** Skóre ze [`_score`](#symbol-6abe851ad105ca01) pro TIR `None` a 0 měření CGM.

**Požadovaný assert contract:** Skóre je 0 a `unavailable` pravda.

**Meze:** Vykreslení šablony, o kterém mluví docstring, případ nekontroluje. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-wellness-tir-scale-2026-09-18"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wellness_tir_scale_2026_09_18.py` · **Umístění:** `1–149` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: Wellness Score krmí mezinárodní TIR podle rozhodnutí majitele z 18. 9. 2026, tři trvalé důvody, důvod vzniku testu a cena rozhodnutí; běh bez PostgreSQL s `--noconftest`. Importuje `inspect`, `re`, `pytest` a router reportu jako `er`.

<a id="symbol-497fd17e00789632"></a>
#### `setup_schema`

**ID:** `SYMBOL-497fd17e00789632` · **Umístění:** `44–46` · **Role:** pomocná definice

Fixture s rozsahem `session` bez `autouse`; jen předá řízení (`yield`). Stejným jménem přepisuje automatickou session fixture conftestu [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Jménem ji žádný případ nežádá.

<a id="symbol-6abe851ad105ca01"></a>
#### `_score`

**ID:** `SYMBOL-6abe851ad105ca01` · **Umístění:** `49–56` · **Role:** pomocná definice

Vstupy: TIR a jménem přepisy výchozích parametrů (10 dní, bez hypoglykémií a hodnot Oury, 1000 měření CGM, stav Oury `not_used`). Vrátí výsledek [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b); podle docstringu tak do výsledku mluví jen TIR a „bez hypo“. Podle výskytu jména ve zdroji ho používá 5 ze 7 případů modulu (č. 3, 4, 5, 6, 7).

## Modul 7: `test_widget_oom_fronta_2026_09_30.py`

**Zdroj:** `backend/tests/test_widget_oom_fronta_2026_09_30.py`

Serverový pytest modul bez databáze, sítě a SDK hlídá podle docstringu opravu widgetu 1.28.0 (W128): smyčku Out Of Memory fronty v pozadí na Venu Sq 2 (29.–30. 9. 2026, fronta 117 vzorků), complication „GB IOB“ a v sekci C zeštíhlené pozadí 1.28.1 (1.28.0 se podle docstringu nikdy nenasadila, pozadí 32 333 B). Hlídá strukturu zdrojů Monkey C ve `garmin-widget/GlucoBiteWidget` jako text: razítko fáze `bg_stage` před `_save` a jeho mazání, detekci pádu na začátku cyklu, nemazané `bg_oom_n`, strop `MAX_SAMPLES` a ořez před přidáním. Kořen repa určuje konstanta `_REPO_ROOT` s místem čtení proměnné prostředí `GB_W128_REPO` (viz níže). Pomocné funkce `_read`, `_strip_comments`, `_code`, `_function`, `_const` a `_is_background` a sedm případů tohoto souboru (complication oddílu B a `test_verze_1_28_1`) jsou zdokumentované a přijaté na stránce [Původní statické pojistky widgetu](../vyvoj/widget-staticke-pojistky.md); zde se na ně jen odkazuje a číslování případů níže je jen pro zbývajících dvacet. Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-2d7fd957865dde89"></a>
#### 1. Strop fronty `MAX_SAMPLES` je nejvýš 200

**ID:** `SYMBOL-2d7fd957865dde89` · **Funkce:** `113–116` · **Původní název:** `test_max_samples_je_nejvys_200`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); konstanta z [`_const`](../vyvoj/widget-staticke-pojistky.md#symbol-e38cceaa973be0f4).

**Požadovaný assert contract:** Celé číslo `MAX_SAMPLES` je nejvýš 200.

**Meze:** Docstring („dnes spadne“, pád u asi 130 vzorků) popisuje stav 1.27.0; případ ho nedokládá. Vazba: [CALC-GARMIN-COLLECT-QUEUE-CAP](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-d080f42113566820"></a>
#### 2. Fronta se ořízne před přidáním a podle paměti

**ID:** `SYMBOL-d080f42113566820` · **Funkce:** `119–130` · **Původní název:** `test_enqueue_orezava_pred_pridanim_a_podle_pameti`

**Příprava:** Tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `enqueue` a `_free` ve zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e).

**Požadovaný assert contract:** V těle `enqueue` jsou `_load()`, `_cut(` a `q.add(` v tomto pořadí a dále `_free()` a `cap()`. Tělo `_free` obsahuje `System.getSystemStats().freeMemory`.

**Meze:** Pořadí se určuje podle prvního výskytu textu. Vazba: [CALC-GARMIN-COLLECT-QUEUE-CAP](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-1aeae2dca95e2af8"></a>
#### 3. Paměťová mez snižuje celý strop i pro konečný ořez

**ID:** `SYMBOL-1aeae2dca95e2af8` · **Funkce:** `133–148` · **Původní název:** `test_pametova_mez_plati_i_pro_konecny_orez`

**Příprava:** Tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `enqueue` ve zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e).

**Požadovaný assert contract:** Tělo obsahuje výpočet `room` jako `(f0 - RESERVE) / (2 * per)`, snížení `lim` na `room`, podlahu `lim` 0, `var keep = lim - add;`, `q.add(` a konečný ořez na `lim` přes `_cut`, a to v tomto pořadí.

**Meze:** Tvar se ověřuje regulárními výrazy nad textem; hodnoty `RESERVE` ani `per` případ nečte. Vazba: [CALC-GARMIN-COLLECT-QUEUE-CAP](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-19a29d449c93b222"></a>
#### 4. Příznak `_staged` se nastaví před větví bez sběru

**ID:** `SYMBOL-19a29d449c93b222` · **Funkce:** `151–158` · **Původní název:** `test_naprava_bez_odeslani_razitko_nenecha_viset`

**Příprava:** Tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `_collectIntoQueue` ve zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e).

**Požadovaný assert contract:** `_staged = true;` je v těle dřív než podmínka `skip == 1`.

**Meze:** Jen pořadí v textu. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-f97ee16cd616eeca"></a>
#### 5. Razítko fáze se zapíše těsně před `_save`

**ID:** `SYMBOL-f97ee16cd616eeca` · **Funkce:** `161–173` · **Původní název:** `test_razitko_faze_se_zapise_tesne_pred_save`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); konstanta `STAGE_KEY` z [`_const`](../vyvoj/widget-staticke-pojistky.md#symbol-e38cceaa973be0f4); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `enqueue`.

**Požadovaný assert contract:** `STAGE_KEY` je `"bg_stage"`. V `enqueue` je zápis velikosti fronty do `STAGE_KEY` před `_save(q)` a mezi nimi je jen jeden středník (komentář: razítko = „právě ukládám N“). `GlucoBiteCursors.advanceLocal(` následuje až po `_save(q)`.

**Meze:** Jen první výskyty textu. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-ab9312c816d84d06"></a>
#### 6. Razítko se na konci cyklu maže

**ID:** `SYMBOL-ab9312c816d84d06` · **Funkce:** `176–186` · **Původní název:** `test_razitko_se_na_konci_cyklu_maze`

**Příprava:** Zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `_unstage`, `_endCycle`, `_exit` a `onTemporalEvent`.

**Požadovaný assert contract:** `_unstage` obsahuje `deleteValue(GlucoBiteQueue.STAGE_KEY)`; `_endCycle` i `_exit` obsahují `_unstage();`. V `onTemporalEvent` má blok `if (pairing)` volání `_unstage();` (komentář: párovací brána končí bez `_exit`).

**Meze:** Blok párování se hledá jednoduchým výrazem bez vnořených závorek. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-32688c6311a70b9e"></a>
#### 7. Detekce pádu je na začátku cyklu před sběrem

**ID:** `SYMBOL-32688c6311a70b9e` · **Funkce:** `189–206` · **Původní název:** `test_detekce_padu_je_na_zacatku_cyklu_pred_sberem`

**Příprava:** Zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e) a zdroj `GlucoBiteActivities.mc`; tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `onTemporalEvent`, `_collectIntoQueue` a `collect`.

**Požadovaný assert contract:** V `onTemporalEvent` jsou `_beginCycle();`, `GlucoBiteQueue.crashCheck(now)` a `_collectIntoQueue(now` v tomto pořadí a sběr dostane výsledek jako `_collectIntoQueue(now, crash)`. `_collectIntoQueue` má `if (skip == 1) { return;`. V `collect` aktivit je brána `shouldScan` před zápisem razítka `STAGE_ACT` a ten před `UserProfile.getUserActivityHistory()`.

**Meze:** Význam hodnot 1 a 2 uvádí jen komentář. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-378f49226509a3d1"></a>
#### 8. Razítko i před načtením fronty

**ID:** `SYMBOL-378f49226509a3d1` · **Funkce:** `209–217` · **Původní název:** `test_razitko_i_pred_nactenim_fronty`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `enqueue` a `recover`.

**Požadovaný assert contract:** V `enqueue` je zápis `STAGE_LOAD` do `STAGE_KEY` před `_load()`. `recover` porovnává fázi s `STAGE_FIX` nebo `STAGE_LOAD`.

**Meze:** Jen text. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-dd17a5742d550f66"></a>
#### 9. Náprava podle fáze pádu

**ID:** `SYMBOL-dd17a5742d550f66` · **Funkce:** `220–239` · **Původní název:** `test_naprava_podle_faze`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `crashCheck`, `recover` a `_cut`; konstanta `MIN_CAP` z [`_const`](../vyvoj/widget-staticke-pojistky.md#symbol-e38cceaa973be0f4).

**Požadovaný assert contract:** `crashCheck` obsahuje `_bump(OOM_N_KEY, 1)`, `setValue(OOM_AT_KEY, now)`, `shrink();` a `recover(s)`. V `recover` je razítko `STAGE_FIX` před `_load()`, dále `deleteValue(KEY)`, `_bump(WIPE_KEY, 1)`, `setValue(CAP_KEY, c)` a výraz `stage * 2 / 3`. `MIN_CAP` je aspoň 20 a `_cut` obsahuje `_bump("q_dropped", drop)`.

**Meze:** Podle docstringu se při pádu nápravy fronta smaže bez načtení; případ ověřuje jen přítomnost `deleteValue(KEY)`, ne jeho polohu. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-74b680ccb2e54309"></a>
#### 10. Jedno visící razítko odeslání není pád

**ID:** `SYMBOL-74b680ccb2e54309` · **Funkce:** `242–258` · **Původní název:** `test_jedno_visici_razitko_odeslani_neni_pad`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `crashCheck` a `grow`.

**Požadovaný assert contract:** V `crashCheck` je `s == STAGE_SEND` před `_bump(OOM_N_KEY, 1)`; úsek mezi nimi obsahuje `SEND_X_KEY` a `return 0;` a nemá `shrink()`. `grow` obsahuje `deleteValue(SEND_X_KEY)`.

**Meze:** Že až druhé visící razítko je pád, uvádí docstring; případ to dokládá jen strukturou textu. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-d3b935f7445cbbf0"></a>
#### 11. Počítadlo pádů `bg_oom_n` se nikde nemaže

**ID:** `SYMBOL-d3b935f7445cbbf0` · **Funkce:** `261–270` · **Původní název:** `test_bg_oom_n_se_nikde_nemaze`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e) (konstanta `OOM_N_KEY`); každý soubor `source/*.mc` bez komentářů z [`_strip_comments`](../vyvoj/widget-staticke-pojistky.md#symbol-eb5e2dc6139ff694).

**Požadovaný assert contract:** `OOM_N_KEY` je `"bg_oom_n"`. Žádný soubor nemá `deleteValue` s `"bg_oom_n"` nebo `OOM_N_KEY` a žádný seznam `deleteKeys([...])` je neobsahuje.

**Meze:** Jen tyto dva tvary mazání. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-55fcb1c1dd96e566"></a>
#### 12. Diagnostika ukazuje strop a pády jen v popředí

**ID:** `SYMBOL-55fcb1c1dd96e566` · **Funkce:** `273–280` · **Původní název:** `test_diagnostika_ukazuje_strop_a_pady_jen_v_popredi`

**Příprava:** Zdroj `GlucoBiteDiagView.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `drawTransfer` a `drawRecent`; surový text přes [`_read`](../vyvoj/widget-staticke-pojistky.md#symbol-d722d2f1e3394bb3) a [`_is_background`](../vyvoj/widget-staticke-pojistky.md#symbol-48aa326496471461).

**Požadovaný assert contract:** `drawTransfer` obsahuje `GlucoBiteQueue.cap()` a `"/"`; `drawRecent` obsahuje `"Pady"` a `GlucoBiteQueue.OOM_N_KEY`; soubor nemá anotaci pozadí.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-c77d5eab1cce87d1"></a>
#### 13. `clearSent` nedrží druhou ruční kopii fronty

**ID:** `SYMBOL-c77d5eab1cce87d1` · **Funkce:** `283–285` · **Původní název:** `test_clear_sent_nedrzi_druhou_rucni_kopii`

**Příprava:** Tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `clearSent` ve zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e).

**Požadovaný assert contract:** Tělo obsahuje `q.slice(count` a nemá `rest.add(`.

**Meze:** Jen text. Vazba: [CALC-GARMIN-COLLECT-ACK-CLEAR](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-26623fe367767c7d"></a>
#### 14. Záložní endpoint `/data` je pryč

**ID:** `SYMBOL-26623fe367767c7d` · **Funkce:** `411–423` · **Původní název:** `test_zalozni_data_endpoint_je_pryc`

**Příprava:** Každý soubor `source/*.mc` bez komentářů z [`_strip_comments`](../vyvoj/widget-staticke-pojistky.md#symbol-eb5e2dc6139ff694); zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e) a tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `onTemporalEvent`.

**Požadovaný assert contract:** Žádný soubor nemá symboly `_sendLegacy`, `onLegacyReceive`, `_batchSupported` ani `BATCH_RECHECK_S` a nezapisuje klíč `batch_unsupported` (komentář: úklid při odpárování smí zůstat). Pozadí nemá `"/data"` a `onTemporalEvent` obsahuje `_sendBatch(token, batch, acts);`.

**Meze:** Docstring uvádí historii (`/batch` na serveru od 26. 8. 2026, úspora asi 730 B); případ ji nedokládá. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-c311c24274805ae8"></a>
#### 15. Odpověď 404 na `/batch` je obyčejná chyba a frontu nesmaže

**ID:** `SYMBOL-c311c24274805ae8` · **Funkce:** `426–444` · **Původní název:** `test_404_na_batch_je_obycejna_chyba_a_frontu_nemaze`

**Příprava:** Zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `onBatchReceive` a `_handleError`; blok úspěchu z [`_block_after`](#symbol-e4c8e2ba834bd8cd).

**Požadovaný assert contract:** `onBatchReceive` nemá zvláštní větev `responseCode == 404` a končí `_handleError(responseCode);`. Blok za podmínkou úspěchu 200 nebo 201 volá `GlucoBiteQueue.clearSent(` a celé tělo ho volá právě jednou. `_handleError` obsahuje `_noteSendErr(responseCode`, nemá `clearSent`, mazání fronty, `"q_v2"` ani `clearQueue`, má větev `responseCode == -102`, nemá text `404` a končí voláním `_endCycle` se stavem `error` a kódem odpovědi.

**Meze:** Jen text. Vazba: [CALC-GARMIN-COLLECT-ACK-CLEAR](../../technika/garmin-sber-fronta-kurzory.md).

<a id="symbol-06e385681572b21a"></a>
#### 16. Stará cesta párování z App Settings je pryč

**ID:** `SYMBOL-06e385681572b21a` · **Funkce:** `447–465` · **Původní název:** `test_stara_cesta_parovani_je_pryc`

**Příprava:** Každý soubor `source/*.mc` bez komentářů z [`_strip_comments`](../vyvoj/widget-staticke-pojistky.md#symbol-eb5e2dc6139ff694); složka `resources` widgetu a soubor textů `strings.xml` přes [`_read`](../vyvoj/widget-staticke-pojistky.md#symbol-d722d2f1e3394bb3).

**Požadovaný assert contract:** Žádný soubor nemá dvacet starých symbolů párování (např. `_tryLegacy`, `PROP_CODE`, `URL_PAIR`, `onSettingsChanged`, `dropLegacy`), `Application.Properties`, `"pair_v1"` ani `"pairCode"`. Soubor `properties.xml` ani složka `settings` neexistují a texty nemají definici textu `SettingPairCode`.

**Meze:** Podmínky smazání uvádí docstring; případ je nedokládá. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-5c0337c3e3af2075"></a>
#### 17. Nová cesta párování a potvrzení zůstávají

**ID:** `SYMBOL-5c0337c3e3af2075` · **Funkce:** `468–486` · **Původní název:** `test_nova_cesta_parovani_a_potvrzeni_zustavaji`

**Příprava:** Zdroj `GlucoBitePairing.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `tryPair`, `_onPoll`, `send` a `handleResponse`; konstanta `REQ_UNPAIR` z [`_const`](../vyvoj/widget-staticke-pojistky.md#symbol-e38cceaa973be0f4).

**Požadovaný assert contract:** `tryPair` posílá `REQ_POLL` i `REQ_INIT` a větev `if (fromBackground)` je před `_send(REQ_INIT`. `_onPoll` volá `_stashToken(token, data, now);` a soubor nezapisuje klíč `jwt_token`. `send` obsahuje `URL_INIT`, `URL_POLL`, `"device_model"` a `"code"`; `handleResponse` zná `REQ_INIT`, `REQ_POLL` a `REQ_UNPAIR`; `REQ_UNPAIR` je 3.

**Meze:** Že `handleResponse` nezná jiné druhy, případ nekontroluje (komentář říká „jen“). Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-2db7183653a47c10"></a>
#### 18. Stav párování nemůže uvíznout na App Settings

**ID:** `SYMBOL-2db7183653a47c10` · **Funkce:** `489–500` · **Původní název:** `test_stav_parovani_nemuze_uviznout_na_app_settings`

**Příprava:** Zdroj `GlucoBitePairing.mc` z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e); tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `isPairing`, `shouldPair` a `onTemporalEvent` pozadí.

**Požadovaný assert contract:** Volání v `isPairing` jsou podmnožinou `hasPendingToken`, `isBusy`, `needsPairing`, `liveCode`, `value`, `now`; v `shouldPair` podmnožinou `hasPendingToken`, `hasToken`, `needsPairing`. V `onTemporalEvent` je `_collectIntoQueue(now` před `GlucoBitePairing.shouldPair()`.

**Meze:** Expirace stavů uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-18f8bece4760bc83"></a>
#### 19. Stav párování pro UI je mimo pozadí

**ID:** `SYMBOL-18f8bece4760bc83` · **Funkce:** `503–520` · **Původní název:** `test_stav_parovani_pro_ui_je_mimo_pozadi`

**Příprava:** Zdroje `GlucoBitePairing.mc` a `GlucoBiteInfo.mc` (surový text přes [`_read`](../vyvoj/widget-staticke-pojistky.md#symbol-d722d2f1e3394bb3), anotace přes [`_is_background`](../vyvoj/widget-staticke-pojistky.md#symbol-48aa326496471461)); devět souborů pozadí z `_BG_FILES` a každý soubor `source/*.mc` bez komentářů z [`_strip_comments`](../vyvoj/widget-staticke-pojistky.md#symbol-eb5e2dc6139ff694).

**Požadovaný assert contract:** `GlucoBitePairing.mc` nedefinuje `status` ani `pendingHint`. `GlucoBiteInfo.mc` má anotaci `(:glance)` a ne pozadí; `pairStatus` obsahuje `"busy"`, `"pending"` a `"msg"` a nemá `"hasCode"`; `pendingHint` volá `GlucoBitePairing.hasPendingToken()`. Žádný soubor pozadí nemá `GlucoBiteInfo.` a žádný soubor nevolá `GlucoBitePairing.status(` ani `GlucoBitePairing.pendingHint(`.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-2cadb741e944334d"></a>
#### 20. Kontrola pádu maže razítko hned a náprava zůstává v `try`

**ID:** `SYMBOL-2cadb741e944334d` · **Funkce:** `523–539` · **Původní název:** `test_crash_check_maze_razitko_hned_a_naprava_zustava`

**Příprava:** Zdroj `GlucoBiteQueue.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e), zdroj `GlucoBiteBackground.mc` bez komentářů z [`_code`](../vyvoj/widget-staticke-pojistky.md#symbol-25717afa4c568d5e) a zdroj `GlucoBiteDiagView.mc`; tělo funkce z [`_function`](../vyvoj/widget-staticke-pojistky.md#symbol-2a8a9a00c89df269) `crashCheck`, `onTemporalEvent` a `drawTransfer`.

**Požadovaný assert contract:** V `crashCheck` je smazání `STAGE_KEY` před `s == STAGE_SEND` i před prvním `return` po zúžení typu; obsahuje `try { recover(s); } catch (e) {} return 1;` a `if (s == STAGE_ACT) { return 2;`. `onTemporalEvent` volá `crashCheck` v `try` a `drawTransfer` volá `GlucoBiteQueue.cap()` v `try`.

**Meze:** Komentáře uvádějí historii zeštíhlení (7 bloků `try` na 2); případ ji nedokládá. Vazba: [CALC-GARMIN-COLLECT-CRASH-RECOVERY](../../technika/garmin-sber-fronta-kurzory.md).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-widget-oom-fronta-2026-09-30"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_widget_oom_fronta_2026_09_30.py` · **Umístění:** `1–553` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: W128, widget 1.28.0 (smyčka Out Of Memory fronty a complication „GB IOB“), sekce C pro 1.28.1; podle docstringu testy na kódu 1.27.0 padají a ověření proti jiné kopii repa jde přes proměnnou `GB_W128_REPO`. Importuje `os`, `re`, `pathlib.Path` a `pytest`. Konstanty `_REPO_ROOT`, `_W`, `_SRC`, `_RES` a `_BG_FILES` nemají vlastní identitu; místo čtení proměnné prostředí v `_REPO_ROOT` má vlastní ID níže.

<a id="symbol-e4c8e2ba834bd8cd"></a>
#### `_block_after`

**ID:** `SYMBOL-e4c8e2ba834bd8cd` · **Umístění:** `390–408` · **Role:** pomocná definice

Vstupy: text a hledaný řetězec. Najde první výskyt (bez něj selže `assert`), od následující `{` počítá hloubku závorek mimo řetězce a vrátí obsah bloku bez vnějších závorek; nevyvážené závorky vedou na `pytest.fail`. Docstring uvádí „bez komentářů“: komentáře funkce sama neodstraňuje, dostává už očištěný text. Podle výskytu jména ve zdroji ho používá 1 z 20 případů modulu (č. 15).

### Místo čtení konfigurace

<a id="cfg-5de0407e972f7d54"></a>
#### Proměnná prostředí `GB_W128_REPO`

**ID:** `CFG-5de0407e972f7d54` · **Čtení:** ř. 43 · **Role:** místo čtení konfigurace · **Vlastník:** [modul 7 jako celek](#pymodule-backend-tests-test-widget-oom-fronta-2026-09-30)

Původní ID místa čtení konfigurace z inventáře přímých čtení (klíč `GB_W128_REPO`, mechanismus `os.environ.get`, ř. 43). Ve zdroji je to přiřazení konstanty `_REPO_ROOT` na úrovni modulu: když proměnná chybí nebo je prázdná, použije se kořen repa odvozený od cesty testového souboru (dvě úrovně nad složkou `backend/tests`). Podle komentáře a docstringu modulu slouží proměnná jen k ověření testů proti jiné kopii repa (stav „před“, kód 1.27.0). Z `_REPO_ROOT` se odvozují cesty `_W`, `_SRC` a `_RES`, ze kterých čtou případy modulu. Skutečná hodnota proměnné se při dokumentaci nezjišťovala. Nejde o funkci ani o samostatný test; čtení neleží v žádné funkci, takže vlastníkem je modul jako registrační kořen.

## Modul 8: `test_widget_v4i_2026_09_2x.py`

**Zdroj:** `backend/tests/test_widget_v4i_2026_09_2x.py`

Serverový pytest modul bez databáze, sítě a SDK hlídá podle docstringu opravu V4-I widgetu (audit INT04 a INT05): nula IOB se na glance skryje jen čerstvá (do 15 min) a staré statistiky se netváří jako aktuální; později doplněno O116 (V4-20, 26. 9. 2026): po odpovědi 204 věta „Server nema data ze senzoru.“. Modul podle docstringu dělá dvě věci: malé logické funkce Monkey C překládá vlastním mini-překladačem ([`_compile`](#symbol-dc78332cf8ac13b3), [`_stmt`](#symbol-bd2f40f30b8b6645), [`_expr`](#symbol-8b3545463057e3d7)) do Pythonu a skutečně je vyhodnocuje nad modelovými daty, a strukturu zbytku kontroluje nad textem zdrojů ([`_read`](#symbol-87a23cca6bfeaa09), [`_strip_comments`](#symbol-90759e3d5267be9c), [`_function`](#symbol-09a2d4288a5764b1), [`_block_after`](#symbol-128d8930a005d44d), [`_annotation`](#symbol-90267ddbc5cd3f3a)). Při načtení modulu čte [`_ps1_cislo`](#symbol-a625fe24baa49126) ze skriptu `garmin-widget/build-widget.ps1` výchozí stav a toleranci brány G3b. Fixture modulu jsou [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d), [`stats_fns`](#symbol-466689420d558c77) a [`o116_text`](#symbol-44921f17d2f15182). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-56f2fb7495285034"></a>
#### 1. Nula IOB stará 30 min se na glance neskryje

**ID:** `SYMBOL-56f2fb7495285034` · **Funkce:** `203–209` · **Původní název:** `test_int05_nula_stara_30_min_se_na_glance_neskryje`

**Příprava:** Funkce `iobIsConfirmedZero` z `GlucoBiteInfo.mc` přeložená do Pythonu fixture [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d); snímek [`_McDict`](#symbol-c4b76704c6e58814) s IOB 0.0, stářím 30 min, `iobFresh` nepravda a `iobHide` nepravda.

**Požadovaný assert contract:** Funkce vrátí `False`.

**Meze:** Docstring („dnes spadne“) popisuje verzi 1.26.0; případ ji nedokládá. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-5fd88dbce8c229d3"></a>
#### 2. Chybějící příznak čerstvosti není čerstvost

**ID:** `SYMBOL-5fd88dbce8c229d3` · **Funkce:** `212–215` · **Původní název:** `test_int05_chybejici_priznak_cerstvosti_neni_cerstvost`

**Příprava:** Funkce `iobIsConfirmedZero` z `GlucoBiteInfo.mc` přeložená do Pythonu fixture [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d); snímek [`_McDict`](#symbol-c4b76704c6e58814) s IOB 0.0 a `iobHide` nepravda, bez `iobFresh`.

**Požadovaný assert contract:** Funkce vrátí `False`.

**Meze:** Jen tento vstup. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-54c9ec6ee2b0b740"></a>
#### 3. Čerstvá nula se dál skrývá

**ID:** `SYMBOL-54c9ec6ee2b0b740` · **Funkce:** `218–223` · **Původní název:** `test_int05_cerstva_nula_se_dal_skryva`

**Příprava:** Funkce `iobIsConfirmedZero` z `GlucoBiteInfo.mc` přeložená do Pythonu fixture [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d); snímky [`_McDict`](#symbol-c4b76704c6e58814) s IOB 0.0 (stáří 5 min) a 0.04, oba s `iobFresh` pravda a `iobHide` nepravda.

**Požadovaný assert contract:** Funkce vrátí pro oba `True`.

**Meze:** Hranici „nuly“ mezi 0.04 a 0.3 případ nevyčísluje. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-fc2f39b44f922969"></a>
#### 4. Nic jiného než čerstvá nula není potvrzená nula

**ID:** `SYMBOL-fc2f39b44f922969` · **Funkce:** `236–238` · **Dekorátor:** ř. 226–235 · **Původní název:** `test_int05_nic_jineho_nez_cerstva_nula_neni_potvrzena_nula`

**Příprava:** Funkce `iobIsConfirmedZero` z `GlucoBiteInfo.mc` přeložená do Pythonu fixture [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d); parametr `snap` z pěti snímků [`_McDict`](#symbol-c4b76704c6e58814) (IOB 0.3; nula s `iobHide` pravda; nula bez `iobHide`; chybějící IOB; prázdný snímek).

**Požadovaný assert contract:** Funkce vrátí `False`.

**Meze:** Jen těchto pět snímků. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-d1a13ddeb5e02c14"></a>
#### 5. `iobFresh` znamená stáří do 15 minut

**ID:** `SYMBOL-d1a13ddeb5e02c14` · **Funkce:** `241–248` · **Původní název:** `test_int05_iobfresh_znamena_do_15_minut`

**Příprava:** Zdroj `GlucoBiteInfo.mc` bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c) a [`_read`](#symbol-87a23cca6bfeaa09); konstanta z [`_const`](#symbol-c1955211d6eabde5).

**Požadovaný assert contract:** Zdroj obsahuje přiřazení `out["iobFresh"] = sinceFetch <= IOB_STALE_AFTER_S;` a `const IOB_STALE_AFTER_S = STALE_AFTER_S;`; `STALE_AFTER_S` je 15 × 60.

**Meze:** Tvar se ověřuje regulárními výrazy. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-1a7036c23a364795"></a>
#### 6. Glance skrývá IOB jen přes `iobIsConfirmedZero`

**ID:** `SYMBOL-1a7036c23a364795` · **Funkce:** `251–255` · **Původní název:** `test_int05_glance_skryva_jen_pres_iobIsConfirmedZero`

**Příprava:** Zdroj `GlucoBiteGlanceView.mc` bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c) a [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** Zdroj obsahuje `if (!GlucoBiteInfo.iobIsConfirmedZero(snap)) {`.

**Meze:** Jiné cesty skrytí případ nevylučuje; hledá jen tento řádek. Vazba: [CALC-GARMIN-DISPLAY-IOB-LINE](../../technika/garmin-zobrazeni.md).

<a id="symbol-de0facf866b8fb3b"></a>
#### 7. Odpověď 204 maže statistiky

**ID:** `SYMBOL-de0facf866b8fb3b` · **Funkce:** `269–278` · **Původní název:** `test_int04_odpoved_204_maze_statistiky`

**Příprava:** Tělo `store` z [`_function`](#symbol-09a2d4288a5764b1) nad `GlucoBiteCurrent.mc` přes [`_read`](#symbol-87a23cca6bfeaa09); blok větve `responseCode == 204` z [`_block_after`](#symbol-128d8930a005d44d).

**Požadovaný assert contract:** Blok obsahuje řádek `_clearStats();` a ten je před zápisem `Application.Storage.setValue(K_FETCHED`.

**Meze:** Jen pořadí v textu. Vazba: [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md).

<a id="symbol-f6a6ca8f0939d21d"></a>
#### 8. Každý zápis `cg_at` statistiky zapíše nebo smaže

**ID:** `SYMBOL-f6a6ca8f0939d21d` · **Funkce:** `281–300` · **Původní název:** `test_int04_kazda_cesta_ktera_posouva_cg_at_resi_statistiky`

**Příprava:** Zdroj `GlucoBiteCurrent.mc` bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c) a [`_read`](#symbol-87a23cca6bfeaa09); tělo `_store200` z [`_function`](#symbol-09a2d4288a5764b1); ostatní soubory `source/*.mc`.

**Požadovaný assert contract:** V `GlucoBiteCurrent.mc` jsou přesně dva zápisy `Application.Storage.setValue(K_FETCHED`. `_store200` obsahuje `_putIf(K_TIR,` a `_clearStats();`. Žádný jiný soubor nezapisuje `GlucoBiteCurrent.K_FETCHED` ani `"cg_at"`.

**Meze:** Že druhý zápis leží ve větvi 204, uvádí jen chybová zpráva. Vazba: [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md).

<a id="symbol-af25ac532a35f85f"></a>
#### 9. Statistiky jsou aktuální jen do 15 minut

**ID:** `SYMBOL-af25ac532a35f85f` · **Funkce:** `340–347` · **Dekorátor:** ř. 330–339 · **Původní název:** `test_int04_statistiky_jsou_aktualni_jen_do_15_minut`

**Příprava:** Dvojice `statsAge` a `statsFresh` z `GlucoBiteInfoFg.mc` s úložištěm z fixture [`stats_fns`](#symbol-466689420d558c77); parametry `fetched_ago` a `expected`: 5 min pravda, 15 min pravda, 15 min + 1 s nepravda, 24 h nepravda, −100 s pravda (komentář: hodinky přetočené dozadu); čas 1 790 000 000.

**Požadovaný assert contract:** `statsFresh(statsAge(now))` vrátí očekávanou hodnotu.

**Meze:** Hranice 15 min přichází z konstanty `STALE_AFTER_S` zdroje `GlucoBiteInfo.mc`. Vazba: [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md).

<a id="symbol-3a7f2d5fcb768964"></a>
#### 10. Nikdy nestažené statistiky nejsou aktuální

**ID:** `SYMBOL-3a7f2d5fcb768964` · **Funkce:** `350–355` · **Původní název:** `test_int04_nikdy_nestazeno_neni_aktualni`

**Příprava:** Dvojice `statsAge` a `statsFresh` z `GlucoBiteInfoFg.mc` s úložištěm z fixture [`stats_fns`](#symbol-466689420d558c77); prázdné úložiště.

**Požadovaný assert contract:** `statsAge` vrátí `None` a `statsFresh(None)` vrátí `False`.

**Meze:** Jen tento vstup. Vazba: [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md).

<a id="symbol-586e2feb60b7c905"></a>
#### 11. Stránky statistik se ptají na stáří dřív než na čísla

**ID:** `SYMBOL-586e2feb60b7c905` · **Funkce:** `359–371` · **Dekorátor:** ř. 358 · **Původní název:** `test_int04_stranky_statistik_se_ptaji_na_stari_driv_nez_na_cisla`

**Příprava:** Parametr `fn` (`_drawStats`, `_drawStats2`); tělo z [`_function`](#symbol-09a2d4288a5764b1) nad zdroj `GlucoBiteWidgetView.mc` přes [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** `GlucoBiteInfoFg.statsFresh(` je před `GlucoBiteInfoFg.stats()`; úsek mezi nimi obsahuje `_drawStatsStale(` a `return;`. Pokud tělo volá `GlucoBiteInfoFg.series()`, je to až po bráně.

**Meze:** Jen první výskyty textu. Vazba: [CALC-GARMIN-WIDGET-FOREGROUND-STATS](../../technika/garmin-otevreny-widget.md).

<a id="symbol-278d25dc539e8f2c"></a>
#### 12. Hláška slovy říká, že statistiky nejsou aktuální

**ID:** `SYMBOL-278d25dc539e8f2c` · **Funkce:** `374–378` · **Původní název:** `test_int04_hlaska_rika_slovy_ze_statistiky_nejsou_aktualni`

**Příprava:** Tělo `_drawStatsStale` z [`_function`](#symbol-09a2d4288a5764b1) nad zdroj `GlucoBiteWidgetView.mc` přes [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** Tělo obsahuje `"Statistiky nejsou aktualni."` a nemá `stats()` ani `series()`.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-ba5a52afe4ac9fe2"></a>
#### 13. Nové funkce jsou jen v plné aplikaci

**ID:** `SYMBOL-ba5a52afe4ac9fe2` · **Funkce:** `396–406` · **Původní název:** `test_pamet_nove_funkce_jsou_jen_v_plne_aplikaci`

**Příprava:** Anotace modulu `GlucoBiteInfoFg` z [`_annotation`](#symbol-90267ddbc5cd3f3a) přes [`_read`](#symbol-87a23cca6bfeaa09); soubory `source/*.mc` s anotací pozadí nebo glance, bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c).

**Požadovaný assert contract:** `GlucoBiteInfoFg` nemá anotaci a žádný soubor pozadí ani glance nevolá `GlucoBiteInfoFg.`.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-1286edfeda6eb835"></a>
#### 14. Pozadí nepřerostlo bránu G3b

**ID:** `SYMBOL-1286edfeda6eb835` · **Funkce:** `409–421` · **Původní název:** `test_pamet_pozadi_brana_g3b_nenarostla`

**Příprava:** Konstanty `_G3B_BASELINE` a `_G3B_TOLERANCE` načtené při importu přes `_ps1_cislo`; soubory `source/*.mc` s anotací pozadí a `GlucoBiteWidgetApp.mc`.

**Požadovaný assert contract:** Počet neprázdných řádků, které nezačínají `//`, je nejvýš součet výchozího stavu a tolerance.

**Meze:** Hodnoty brány se čtou ze skriptu sestavení; docstring jiného případu uvádí 2389, tento případ číslo nepevní. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-9055703cdbaf4b33"></a>
#### 15. Po 204 říká, že server nemá data ze senzoru

**ID:** `SYMBOL-9055703cdbaf4b33` · **Funkce:** `447–451` · **Původní název:** `test_o116_po_204_rika_ze_server_nema_data_ze_senzoru`

**Příprava:** Funkce `_statsMissingText` z `GlucoBiteWidgetView.mc` přeložená fixture [`o116_text`](#symbol-44921f17d2f15182); konstanta `_O116_TEXT`.

**Požadovaný assert contract:** S příznakem 204 vrátí pro obě původní věty („Rozdeleni casu zatim neposila server.“ a „Chybejici cisla neposila server.“) text `Server nema data ze senzoru.`.

**Meze:** Jen tyto dvě věty. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-999b2e5b75ea163c"></a>
#### 16. Bez 204 zůstanou původní věty

**ID:** `SYMBOL-999b2e5b75ea163c` · **Funkce:** `454–458` · **Původní název:** `test_o116_bez_204_puvodni_vety_zustavaji`

**Příprava:** Fixture [`o116_text`](#symbol-44921f17d2f15182) s příznakem nepravda.

**Požadovaný assert contract:** Pro obě původní věty vrátí tutéž větu.

**Meze:** Jen tyto dvě věty. Vazba: bez CALC karty (případ kontroluje text nebo nadpis renderu, ne výpočet).

<a id="symbol-e54568bd86c7b43f"></a>
#### 17. Stav „nodata“ se pozná ze snímku

**ID:** `SYMBOL-e54568bd86c7b43f` · **Funkce:** `461–466` · **Původní název:** `test_o116_nodata_se_pozna_ze_snapshotu`

**Příprava:** Tělo `_stavBezDatSenzoru` z [`_function`](#symbol-09a2d4288a5764b1) nad zdroj `GlucoBiteWidgetView.mc` přes [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** Tělo obsahuje `snap["state"]` a `"nodata"` a nemá `Storage`.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-0ce1bd1736fe7195"></a>
#### 18. Stránky statistik používají přesnou větu

**ID:** `SYMBOL-0ce1bd1736fe7195` · **Funkce:** `474–485` · **Dekorátor:** ř. 469–473 · **Původní název:** `test_o116_stranky_statistik_pouzivaji_presnou_vetu`

**Příprava:** Parametry `fn` a `puvodni` (`_drawStats` s větou o rozdělení času, `_drawStats2` s větou o chybějících číslech); tělo z [`_function`](#symbol-09a2d4288a5764b1) nad zdroj `GlucoBiteWidgetView.mc` přes [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** Tělo obsahuje `_statsMissingText(` a `_stavBezDatSenzoru(snap)`; každé volání `centeredParagraph` s původní větou obsahuje i `_statsMissingText(`; `GlucoBiteInfoFg.statsFresh(` je před `_statsMissingText(`.

**Meze:** Jen text. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

<a id="symbol-368f28c346fd3f30"></a>
#### 19. Věta O116 není v pozadí ani glance

**ID:** `SYMBOL-368f28c346fd3f30` · **Funkce:** `488–497` · **Původní název:** `test_o116_text_neni_v_pozadi_ani_glance`

**Příprava:** Soubory `source/*.mc` s anotací pozadí nebo glance, bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c); zdroj `GlucoBiteWidgetView.mc` přes [`_read`](#symbol-87a23cca6bfeaa09).

**Požadovaný assert contract:** Žádný takový soubor neobsahuje `_O116_TEXT` ani `_statsMissingText`; samotný view nemá anotaci pozadí ani glance.

**Meze:** Hodnotu brány G3b z docstringu případ nečte. Vazba: bez CALC karty (případ kontroluje strukturu zdrojového textu, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-widget-v4i-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_widget_v4i_2026_09_2x.py` · **Umístění:** `1–497` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V4-I Garmin widget (audit INT04 a INT05), důvod existence (widget nemá CI ani SDK v sandboxu), dvě činnosti modulu a modelové situace. Importuje `pathlib.Path`, `types.SimpleNamespace`, `re` a `pytest`. Konstanty cest (`_REPO_ROOT`, `_SRC`, `_CURRENT`, `_INFO`, `_INFO_FG`, `_VIEW`, `_BUILD_WIDGET_PS1`), `_G3B_BASELINE`, `_G3B_TOLERANCE` a `_O116_TEXT` nemají vlastní identitu.

<a id="symbol-a625fe24baa49126"></a>
#### `_ps1_cislo`

**ID:** `SYMBOL-a625fe24baa49126` · **Umístění:** `58–62` · **Role:** pomocná definice

Vstup: jméno proměnné. Ve skriptu `build-widget.ps1` (čteno jako ASCII) najde řádek `$jméno = číslo`; bez něj `pytest.fail`. Vrátí číslo. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používají ho deklarace modulu na ř. 65, 66.

<a id="symbol-87a23cca6bfeaa09"></a>
#### `_read`

**ID:** `SYMBOL-87a23cca6bfeaa09` · **Umístění:** `71–74` · **Role:** pomocná definice

Vstup: cesta. Chybějící soubor vede na `pytest.fail`, jinak vrátí text v UTF-8. Podle výskytu jména ve zdroji ho používá 10 z 19 případů modulu (č. 5, 6, 7, 8, 11, 12, 13, 17, 18, 19); dále helpery [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d), [`o116_text`](#symbol-44921f17d2f15182), [`stats_fns`](#symbol-466689420d558c77).

<a id="symbol-90759e3d5267be9c"></a>
#### `_strip_comments`

**ID:** `SYMBOL-90759e3d5267be9c` · **Umístění:** `77–94` · **Role:** pomocná definice

Vstup: zdroj Monkey C. Na řádcích odstraní `//` komentáře mimo řetězce. Docstring: blokové komentáře projekt nepoužívá. Podle výskytu jména ve zdroji ho používá 5 z 19 případů modulu (č. 5, 6, 8, 13, 19); dále helpery [`_function`](#symbol-09a2d4288a5764b1), [`stats_fns`](#symbol-466689420d558c77).

<a id="symbol-4d6a4617374efdb3"></a>
#### `_match_brace`

**ID:** `SYMBOL-4d6a4617374efdb3` · **Umístění:** `97–113` · **Role:** pomocná definice

Vstupy: text a index otevírací `{`. Vrátí index párové `}` (řetězce přeskočí); nevyvážené závorky vedou na `pytest.fail`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používají ho helpery [`_block_after`](#symbol-128d8930a005d44d), [`_function`](#symbol-09a2d4288a5764b1).

<a id="symbol-09a2d4288a5764b1"></a>
#### `_function`

**ID:** `SYMBOL-09a2d4288a5764b1` · **Umístění:** `116–125` · **Role:** pomocná definice

Vstupy: zdroj a jméno funkce. Ve zdroji bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c) najde `function jméno(`; chybějící funkce vede na `pytest.fail`. Vrátí signaturu a tělo bez vnějších závorek (konec z [`_match_brace`](#symbol-4d6a4617374efdb3)). Podle výskytu jména ve zdroji ho používá 6 z 19 případů modulu (č. 7, 8, 11, 12, 17, 18); dále helper [`_compile`](#symbol-dc78332cf8ac13b3).

<a id="symbol-8b3545463057e3d7"></a>
#### `_expr`

**ID:** `SYMBOL-8b3545463057e3d7` · **Umístění:** `130–137` · **Role:** pomocná definice

Vstup: výraz Monkey C. Odstraní přetypování `as Lang.…`, převede `||`, `&&`, `!`, `null`, `true` a `false` na Python. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používají ho helpery [`_compile`](#symbol-dc78332cf8ac13b3), [`_stmt`](#symbol-bd2f40f30b8b6645).

<a id="symbol-bd2f40f30b8b6645"></a>
#### `_stmt`

**ID:** `SYMBOL-bd2f40f30b8b6645` · **Umístění:** `140–150` · **Role:** pomocná definice

Vstup: příkaz. Bez středníku vyvolá `AssertionError`; `return` a přiřazení (s nebo bez `var`) převede přes [`_expr`](#symbol-8b3545463057e3d7), jiný příkaz vyvolá `AssertionError`. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`_compile`](#symbol-dc78332cf8ac13b3).

<a id="symbol-dc78332cf8ac13b3"></a>
#### `_compile`

**ID:** `SYMBOL-dc78332cf8ac13b3` · **Umístění:** `153–170` · **Role:** pomocná definice

Vstupy: zdroj, jméno funkce a prostředí. Z [`_function`](#symbol-09a2d4288a5764b1) vezme signaturu a tělo, z parametrů `x as …` složí hlavičku Python funkce, jednořádkové `if` a ostatní řádky převede přes [`_expr`](#symbol-8b3545463057e3d7) a [`_stmt`](#symbol-bd2f40f30b8b6645), výsledek spustí přes `exec` v kopii prostředí a vrátí funkci. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používají ho helpery [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d), [`o116_text`](#symbol-44921f17d2f15182), [`stats_fns`](#symbol-466689420d558c77).

<a id="symbol-c4b76704c6e58814"></a>
#### `_McDict`

**ID:** `SYMBOL-c4b76704c6e58814` · **Umístění:** `173–177` · **Role:** pomocná definice

Slovník se sémantikou Monkey C: chybějící klíč vrátí `None` místo výjimky. Podle výskytu jména ve zdroji ho používají 4 z 19 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-60d44072cab92aa1"></a>
#### `_McDict.__missing__` (metoda)

**ID:** `SYMBOL-60d44072cab92aa1` · **Umístění:** `176–177` · **Role:** pomocná definice · **Vlastník:** [`_McDict`](#symbol-c4b76704c6e58814)

Pro chybějící klíč vrátí `None`.

<a id="symbol-65fe297542b321f8"></a>
#### `_to_float`

**ID:** `SYMBOL-65fe297542b321f8` · **Umístění:** `180–185` · **Role:** pomocná definice

Vstup: hodnota. `bool` a jiné typy než číslo vrátí jako `None`, celé nebo desetinné číslo jako `float`. Náhrada `_toFloat` pro přeloženou funkci. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nevolá přímo; používá ho helper [`iob_is_confirmed_zero`](#symbol-1a30acb441cb4f1d).

<a id="symbol-c1955211d6eabde5"></a>
#### `_const`

**ID:** `SYMBOL-c1955211d6eabde5` · **Umístění:** `188–191` · **Role:** pomocná definice

Vstupy: zdroj a jméno. Najde `const jméno = výraz;` z číslic, mezer a `*` (bez shody selže `assert`) a vrátí jeho celočíselnou hodnotu přes `eval` (komentář: jen „15 * 60“). Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 5); dále helper [`stats_fns`](#symbol-466689420d558c77).

<a id="symbol-1a30acb441cb4f1d"></a>
#### `iob_is_confirmed_zero`

**ID:** `SYMBOL-1a30acb441cb4f1d` · **Umístění:** `199–200` · **Role:** pomocná definice

Fixture s rozsahem `module`. Vrátí funkci `iobIsConfirmedZero` ze `GlucoBiteInfo.mc` přeloženou přes [`_compile`](#symbol-dc78332cf8ac13b3) (čtení [`_read`](#symbol-87a23cca6bfeaa09)) s náhradou `_toFloat` z [`_to_float`](#symbol-65fe297542b321f8). Jménem nebo přes `usefixtures` ji žádají 4 z 19 případů modulu (č. 1, 2, 3, 4).

<a id="symbol-128d8930a005d44d"></a>
#### `_block_after`

**ID:** `SYMBOL-128d8930a005d44d` · **Umístění:** `262–266` · **Role:** pomocná definice

Vstupy: tělo a regulární výraz. Najde výraz (bez shody selže `assert`) a vrátí obsah bloku od nejbližší `{` po párovou závorku z [`_match_brace`](#symbol-4d6a4617374efdb3). Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 7).

<a id="symbol-466689420d558c77"></a>
#### `stats_fns`

**ID:** `SYMBOL-466689420d558c77` · **Umístění:** `304–327` · **Role:** pomocná definice

Fixture s rozsahem `module`. Založí prázdné úložiště, prostředí s vnořenou funkcí [`stats_fns._int`](#symbol-539da620977c6158), jmenným prostorem `GlucoBiteCurrent` (`K_FETCHED` = `cg_at`) a `GlucoBiteInfo` (`STALE_AFTER_S` z [`_const`](#symbol-c1955211d6eabde5) nad zdrojem bez komentářů z [`_strip_comments`](#symbol-90759e3d5267be9c)). Z `GlucoBiteInfoFg.mc` přeloží přes [`_compile`](#symbol-dc78332cf8ac13b3) funkce `statsAge` a `statsFresh` a vrátí úložiště a obě funkce. Jménem nebo přes `usefixtures` ji žádají 2 z 19 případů modulu (č. 9, 10).

<a id="symbol-539da620977c6158"></a>
#### `stats_fns._int` (vnořená funkce)

**ID:** `SYMBOL-539da620977c6158` · **Umístění:** `308–316` · **Role:** pomocná definice · **Vlastník:** [`stats_fns`](#symbol-466689420d558c77)

Vstup: klíč. Z úložiště fixture vrátí celé číslo (desetinné převede), `bool` a jiné typy jako `None`. Podle výskytu jména ve zdroji ji používá jen vlastník (helper `stats_fns`) na ř. 319.

<a id="symbol-90267ddbc5cd3f3a"></a>
#### `_annotation`

**ID:** `SYMBOL-90267ddbc5cd3f3a` · **Umístění:** `385–393` · **Role:** pomocná definice

Vstupy: zdroj a jméno modulu. Najde řádek `module jméno` a vrátí předchozí řádek, pokud začíná `(:`, jinak `None`; chybějící modul vede na `pytest.fail`. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 13).

<a id="symbol-94e9d6e9ac6ae6b1"></a>
#### `_McStr`

**ID:** `SYMBOL-94e9d6e9ac6ae6b1` · **Umístění:** `435–439` · **Role:** pomocná definice

Řetězec s metodou `equals` jako v Monkey C. Podle výskytu jména ve zdroji ho žádný z 19 případů modulu ani jiná definice nevolá.

<a id="symbol-5c1fae12bdffaafa"></a>
#### `_McStr.equals` (metoda)

**ID:** `SYMBOL-5c1fae12bdffaafa` · **Umístění:** `438–439` · **Role:** pomocná definice · **Vlastník:** [`_McStr`](#symbol-94e9d6e9ac6ae6b1)

Vstup: druhý řetězec; vrátí shodu textů.

<a id="symbol-44921f17d2f15182"></a>
#### `o116_text`

**ID:** `SYMBOL-44921f17d2f15182` · **Umístění:** `443–444` · **Role:** pomocná definice

Fixture s rozsahem `module`. Vrátí funkci `_statsMissingText` z `GlucoBiteWidgetView.mc` přeloženou přes [`_compile`](#symbol-dc78332cf8ac13b3) (čtení [`_read`](#symbol-87a23cca6bfeaa09)) s prázdným prostředím. Jménem nebo přes `usefixtures` ji žádají 2 z 19 případů modulu (č. 15, 16).

## Modul 9: `test_widget_version_sync_2026_09_07.py`

**Zdroj:** `backend/tests/test_widget_version_sync_2026_09_07.py`

Serverový pytest modul bez databáze, sítě a SDK je podle docstringu pojistka, aby se verze Garmin widgetu nerozešla: číslo žije v `manifest.xml` (atribut `version`) a v konstantě `WIDGET_VERSION` v `GlucoBiteCurrent.mc`, a widget sám verzi na dálku nehlásí. Kontrola je proto mimo widget, v `backend/tests/`. Regulární výrazy modulu (`_MANIFEST_VERSION` jen tvaru x.y.z, protože manifest má i verzi schématu „3“; `_MC_VERSION` jen pro literál; `_RELEASE_HEADING` pro nadpis vydání `# [x.y.z]` v `docs/changelog/CHANGELOG-WIDGET.md`) jsou konstanty bez vlastní identity. Text čte [`_read`](#symbol-1f58f97583e77223), verze vracejí [`_manifest_version`](#symbol-27af06ab0bf00c40) a [`_code_version`](#symbol-e46daec2a4050f93). Jménem žádnou fixture z `backend/tests/conftest.py` nežádá (přijatá reference W2-01). Vlastní `setup_schema` nemá; při běhu s conftestem se uplatní jeho automatická session fixture [`setup_schema`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-de53196d6bc1c367) (přijatá reference W2-01). Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-3a28693e440febe0"></a>
#### 1. Verze v manifestu a v kódu se shodují

**ID:** `SYMBOL-3a28693e440febe0` · **Funkce:** `87–99` · **Původní název:** `test_manifest_and_code_versions_match`

**Příprava:** Verze z [`_manifest_version`](#symbol-27af06ab0bf00c40) a [`_code_version`](#symbol-e46daec2a4050f93).

**Požadovaný assert contract:** Obě verze jsou stejné.

**Meze:** Konkrétní číslo případ nepevní. Vazba: bez CALC karty (případ kontroluje číslo verze v textu souborů, ne výpočet).

<a id="symbol-2dd670113682b49b"></a>
#### 2. Nejnovější záznam changelogu odpovídá kódu

**ID:** `SYMBOL-2dd670113682b49b` · **Funkce:** `102–120` · **Původní název:** `test_changelog_newest_entry_matches_code`

**Příprava:** První nadpis `# [x.y.z]` v `CHANGELOG-WIDGET.md` přes [`_read`](#symbol-1f58f97583e77223) (bez něj `pytest.fail`); verze z [`_code_version`](#symbol-e46daec2a4050f93).

**Požadovaný assert contract:** Verze v kódu se rovná prvnímu nadpisu vydání.

**Meze:** Že nejnovější vydání je nahoře, případ předpokládá; pořadí ostatních nadpisů nekontroluje. Vazba: bez CALC karty (případ kontroluje číslo verze v textu souborů, ne výpočet).

<a id="symbol-6e7d45ca14cce931"></a>
#### 3. `GlucoBiteDiagView.mc` nemá druhý literál verze

**ID:** `SYMBOL-6e7d45ca14cce931` · **Funkce:** `123–142` · **Původní název:** `test_diag_view_has_no_second_literal`

**Příprava:** Text `GlucoBiteDiagView.mc` přes [`_read`](#symbol-1f58f97583e77223) a výraz `_MC_VERSION`.

**Požadovaný assert contract:** V souboru není `const WIDGET_VERSION = "x.y.z"`.

**Meze:** Podle docstringu se hlídá tvar kódu, ne zmínka; komentáře se neodstraňují, ale výraz vyžaduje literál, takže zmínky v komentářích nevadí. Že je v souboru alias, případ nekontroluje. Vazba: bez CALC karty (případ kontroluje číslo verze v textu souborů, ne výpočet).

<a id="symbol-9fbc6d5c5d65c231"></a>
#### 4. Verze je prosté x.y.z

**ID:** `SYMBOL-9fbc6d5c5d65c231` · **Funkce:** `145–150` · **Původní název:** `test_version_is_plain_semver`

**Příprava:** Verze z [`_code_version`](#symbol-e46daec2a4050f93).

**Požadovaný assert contract:** Verze odpovídá celá tvaru tří čísel oddělených tečkami.

**Meze:** Tvar x.y.z vynucuje už výraz `_MC_VERSION`; případ to jen opakuje. Vazba: bez CALC karty (případ kontroluje číslo verze v textu souborů, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-widget-version-sync-2026-09-07"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_widget_version_sync_2026_09_07.py` · **Umístění:** `1–155` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: pojistka verze Garmin widgetu (7. 9. 2026), proč to nejde vyřešit uvnitř widgetu a že jde o stejný vzor jako u tří dalších součástí; modul záměrně nesahá na DB, síť, `main` ani SDK. Importuje `pathlib.Path`, `re` a `pytest`. Konstanty cest a tři regulární výrazy nemají vlastní identitu. Konec souboru tvoří komentářová výplň.

<a id="symbol-1f58f97583e77223"></a>
#### `_read`

**ID:** `SYMBOL-1f58f97583e77223` · **Umístění:** `56–62` · **Role:** pomocná definice

Vstup: cesta. Chybějící soubor vede na `pytest.fail` se zprávou, že test se nesmí přeskočit ani smazat; jinak vrátí text v UTF-8. Podle výskytu jména ve zdroji ho používají 2 ze 4 případů modulu (č. 2, 3); dále helpery [`_code_version`](#symbol-e46daec2a4050f93), [`_manifest_version`](#symbol-27af06ab0bf00c40).

<a id="symbol-27af06ab0bf00c40"></a>
#### `_manifest_version`

**ID:** `SYMBOL-27af06ab0bf00c40` · **Umístění:** `65–72` · **Role:** pomocná definice

Bez vstupu. V textu `manifest.xml` z [`_read`](#symbol-1f58f97583e77223) najde první `version="x.y.z"`; bez shody `pytest.fail`. Vrátí verzi. Podle výskytu jména ve zdroji ho používá 1 ze 4 případů modulu (č. 1).

<a id="symbol-e46daec2a4050f93"></a>
#### `_code_version`

**ID:** `SYMBOL-e46daec2a4050f93` · **Umístění:** `75–84` · **Role:** pomocná definice

Bez vstupu. V textu `GlucoBiteCurrent.mc` z [`_read`](#symbol-1f58f97583e77223) najde `const WIDGET_VERSION = "x.y.z"`; bez shody `pytest.fail`. Vrátí verzi. Podle výskytu jména ve zdroji ho používají 3 ze 4 případů modulu (č. 1, 2, 4).

## Modul 10: `test_zachrana_idempotence_2026_09_2x.py`

**Zdroj:** `backend/tests/test_zachrana_idempotence_2026_09_2x.py`

Serverový modul s databází hlídá podle docstringu opravu V4-F1 (audit 23. 9. 2026). M20: ztracená odpověď nesmí zdvojit záznam léčby hypoglykémie; mobil posílá `idempotency_key` a server při existujícím klíči téhož uživatele nic nezakládá a vrátí původní záznam s `idempotent_replay` pravda, bez klíče (stará APK 1.15.0) každý POST založí nový záznam. FOOD02: 0 g sacharidů je známá hodnota (validace `ge=0` místo `gt=0`). Podle docstringu to na výpočet dávky nemá vliv; tato stránka výpočet nehodnotí. Tělo požadavku skládá [`_telo`](#symbol-2725f38043ff43b4), počet záznamů vrací [`_pocet`](#symbol-d62b7c3d700ecf61), pevný klíč je konstanta `KLIC`. Příprava závisí na fixture [`client`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-43f23c43db8fda42), [`auth_headers`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-e0a63e89b6b01072), [`db`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-497fe0f6123ae3d9) a [`test_user`](backend-conftest-telemetrie-audity-auc-a-report-b20.md#symbol-08c681e23b77613f) z `backend/tests/conftest.py` (přijatá reference W2-01; v tomto balíku se conftest znovu nečetl). Popis přípravy vychází z volání v testu, z docstringu a z přijaté reference. Vlastní fixture [`druhy_uzivatel`](#symbol-6313fa548695cd2e) zakládá druhého uživatele se syntetickým e-mailem a heslem (neopisují se). Deset asynchronních případů nemá značku `asyncio` a spoléhá na `asyncio_mode = auto` z `backend/pytest.ini`.

### Dohledatelné test cases

<a id="symbol-e4cb62ea5297d2d9"></a>
#### 1. Stejný klíč dvakrát: jeden záznam

**ID:** `SYMBOL-e4cb62ea5297d2d9` · **Funkce:** `69–81` · **Původní název:** `test_m20_stejny_klic_dvakrat_jeden_zaznam`

**Příprava:** Dva požadavky `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s tělem z [`_telo`](#symbol-2725f38043ff43b4) a klíčem `KLIC`; počet z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Požadovaný assert contract:** Oba mají stav 200 a stejné `id`; uživatel má 1 záznam; první odpověď má `idempotent_replay` nepravda, druhá pravda a `idempotency_key` rovné `KLIC`.

**Meze:** Docstring („dnes spadne“) popisuje stav před opravou. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-c7ccf2ced48bb109"></a>
#### 2. Bez klíče: dva záznamy

**ID:** `SYMBOL-c7ccf2ced48bb109` · **Funkce:** `84–90` · **Původní název:** `test_m20_bez_klice_jako_dnes_dva_zaznamy`

**Příprava:** Dva požadavky `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s tělem z [`_telo`](#symbol-2725f38043ff43b4) bez klíče.

**Požadovaný assert contract:** Oba mají stav 200, různá `id` a uživatel má 2 záznamy z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Podle docstringu kompatibilita se starou APK 1.15.0. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-a54fbe7471a64612"></a>
#### 3. Prázdné tělo s klíčem se uloží

**ID:** `SYMBOL-a54fbe7471a64612` · **Funkce:** `93–98` · **Původní název:** `test_m20_prazdne_tele_se_ulozi_i_s_klicem`

**Příprava:** Požadavek `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) jen s klíčem `KLIC`.

**Požadovaný assert contract:** Stav 200 a uživatel má 1 záznam z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-b6a8b2e3abf2a25d"></a>
#### 4. Prázdný nebo příliš dlouhý klíč se ignoruje

**ID:** `SYMBOL-b6a8b2e3abf2a25d` · **Funkce:** `101–110` · **Původní název:** `test_m20_prazdny_nebo_prilis_dlouhy_klic_se_ignoruje`

**Příprava:** Tři požadavky `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s tělem z [`_telo`](#symbol-2725f38043ff43b4) a klíčem prázdným, ze tří mezer a ze 101 znaků.

**Požadovaný assert contract:** Každý má stav 200 a v odpovědi `idempotency_key` `None`; uživatel má 3 záznamy z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Podle docstringu fail-open podle docstringu routeru (nečten). Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-05c6a5d60346d847"></a>
#### 5. Opakování s jiným tělem vrátí původní záznam

**ID:** `SYMBOL-05c6a5d60346d847` · **Funkce:** `113–124` · **Původní název:** `test_m20_opakovani_s_jinym_telem_vrati_puvodni`

**Příprava:** Dva požadavky `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s klíčem `KLIC` z [`_telo`](#symbol-2725f38043ff43b4): poznámka „noc“ a potom „noc, pak ještě džus“.

**Požadovaný assert contract:** Druhá odpověď má stejné `id`, poznámku „noc“ a `idempotent_replay` pravda; uživatel má 1 záznam z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Dorovnání přes PATCH v mobilu uvádí jen docstring. Stav HTTP případ nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-81994a763e81f50d"></a>
#### 6. Klíč platí jen v rámci uživatele

**ID:** `SYMBOL-81994a763e81f50d` · **Funkce:** `136–151` · **Původní název:** `test_m20_klic_plati_jen_v_ramci_uzivatele`

**Příprava:** Fixture [`druhy_uzivatel`](#symbol-6313fa548695cd2e); `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s klíčem `KLIC` z [`_telo`](#symbol-2725f38043ff43b4) za prvního uživatele; přihlášení druhého přes `POST /api/v1/auth/login` a týž klíč s poznámkou „b“ s jeho tokenem.

**Požadovaný assert contract:** Přihlášení i druhý zápis mají stav 200; druhý zápis má jiné `id` a `idempotent_replay` nepravda; každý uživatel má 1 záznam z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-39629704cb76de17"></a>
#### 7. Souběh: unikátní index vrátí původní záznam

**ID:** `SYMBOL-39629704cb76de17` · **Funkce:** `154–178` · **Původní název:** `test_m20_soubeh_unikatni_index_vrati_puvodni`

**Příprava:** Fixture `monkeypatch`; import `routers.rescue` uvnitř případu; první `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s klíčem z [`_telo`](#symbol-2725f38043ff43b4); potom [`_najit_podle_klice`](../backend/lecba-hypo.md#symbol-fdf5c524b7488a82) nahrazená vnořenou funkcí [`test_m20_soubeh_unikatni_index_vrati_puvodni._nejdriv_nic`](#symbol-d1191a30acb566a7), která při prvním volání nic nenajde; druhý stejný požadavek.

**Požadovaný assert contract:** Druhý požadavek má stav 200, stejné `id`, `idempotent_replay` pravda a uživatel má 1 záznam z [`_pocet`](#symbol-d62b7c3d700ecf61).

**Meze:** Souběh se jen simuluje (podle docstringu druhý zápis narazí na unikátní index); skutečné souběžné požadavky se neposílají. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-8c462a00d9cb7435"></a>
#### 8. Seznam vrací klíč pro spárování v mobilu

**ID:** `SYMBOL-8c462a00d9cb7435` · **Funkce:** `181–191` · **Původní název:** `test_m20_list_vraci_klic_pro_parovani_v_mobilu`

**Příprava:** `POST /api/v1/rescue/log` (handler [`log_rescue`](../backend/lecba-hypo.md#symbol-e2d6b9bb2d68d637)) s klíčem `KLIC` z [`_telo`](#symbol-2725f38043ff43b4); `GET /api/v1/rescue/list` (handler [`list_rescue`](../backend/lecba-hypo.md#symbol-73407cc2f60f01cf)) za 25. až 27. 9. 2026.

**Požadovaný assert contract:** Stav 200 a klíče řádků seznamu jsou přesně `KLIC`.

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

<a id="symbol-da0d602182cdf8ea"></a>
#### 9. Migrace 0091 navazuje na 0090

**ID:** `SYMBOL-da0d602182cdf8ea` · **Funkce:** `205–207` · **Původní název:** `test_migrace_0091_navazuje_na_0090`

**Příprava:** Modul migrace z [`_migrace_0091`](#symbol-168647fbbab08055).

**Požadovaný assert contract:** `revision` je `0091` a `down_revision` `0090`.

**Meze:** Bez databáze. Vazba: bez CALC karty (případ kontroluje migraci databáze, ne výpočet).

<a id="symbol-d25b551a3dd1708e"></a>
#### 10. Migrace 0091 je idempotentní oběma směry

**ID:** `SYMBOL-d25b551a3dd1708e` · **Funkce:** `210–248` · **Původní název:** `test_migrace_0091_upgrade_downgrade_idempotentni`

**Příprava:** Modul z [`_migrace_0091`](#symbol-168647fbbab08055); jeden záznam léčby (kostky, 2) uložený přes `flush`; spojení session; vnořené funkce [`test_migrace_0091_upgrade_downgrade_idempotentni._beh`](#symbol-23b6597251cf8895) (spustí kroky migrace) a [`test_migrace_0091_upgrade_downgrade_idempotentni._stav`](#symbol-f538810d60c3de48) (sloupce a indexy `rescue_events`) přes `run_sync`.

**Požadovaný assert contract:** Po dvojím `downgrade` není sloupec `idempotency_key` ani index migrace. Po dvojím `upgrade` sloupec je a index je unikátní nad `user_id` a `idempotency_key`. Uložený záznam má dál `kostky` a 2.0.

**Meze:** Podle docstringu běží DDL uvnitř transakce testu, která se na konci vrátí; to případ přímo nekontroluje. Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje migraci databáze, ne výpočet).

<a id="symbol-9e5e1c955f24cbbf"></a>
#### 11. `MealCreate` s 0 g projde

**ID:** `SYMBOL-9e5e1c955f24cbbf` · **Funkce:** `253–256` · **Původní název:** `test_food02_meal_create_nula_projde`

**Příprava:** [`MealCreate`](../backend/katalog-format.md#symbol-1aaf7723355f1498) s názvem kávy bez cukru a `carbs_grams` 0.

**Požadovaný assert contract:** Model vznikne a `carbs_grams` je 0.

**Meze:** Bez databáze. Vazba: bez CALC karty (případ kontroluje validaci schématu, ne výpočet).

<a id="symbol-28b8c7eee7c4226a"></a>
#### 12. `MealUpdate` s 0 g projde

**ID:** `SYMBOL-28b8c7eee7c4226a` · **Funkce:** `259–261` · **Původní název:** `test_food02_meal_update_nula_projde`

**Příprava:** [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89) s `carbs_grams` 0.

**Požadovaný assert contract:** `carbs_grams` je 0.

**Meze:** Bez databáze. Vazba: bez CALC karty (případ kontroluje validaci schématu, ne výpočet).

<a id="symbol-03e2dd98e3dfd8ce"></a>
#### 13. Záporné, nekonečné a příliš velké hodnoty neprojdou

**ID:** `SYMBOL-03e2dd98e3dfd8ce` · **Funkce:** `265–269` · **Dekorátor:** ř. 264 · **Původní název:** `test_food02_zaporne_a_nekonecne_dal_neprojde`

**Příprava:** Parametr `spatne` z hodnot −0.5, −1, NaN, nekonečno a 2000.5; [`MealCreate`](../backend/katalog-format.md#symbol-1aaf7723355f1498) a [`MealUpdate`](../backend/katalog-format.md#symbol-2cebfd3eceb6fc89).

**Požadovaný assert contract:** Oba modely vyvolají `ValidationError`.

**Meze:** Název případu zmiňuje jen záporné a nekonečné hodnoty; parametr 2000.5 navíc ověřuje horní mez. Bez databáze. Vazba: bez CALC karty (případ kontroluje validaci schématu, ne výpočet).

<a id="symbol-249e11add2630bd2"></a>
#### 14. Neznámá hodnota sacharidů zůstane `None`

**ID:** `SYMBOL-249e11add2630bd2` · **Funkce:** `272–274` · **Původní název:** `test_food02_neznama_hodnota_zustava_none`

**Příprava:** [`MealCreate`](../backend/katalog-format.md#symbol-1aaf7723355f1498) bez `carbs_grams`.

**Požadovaný assert contract:** `carbs_grams` je `None`.

**Meze:** Bez databáze. Vazba: bez CALC karty (případ kontroluje validaci schématu, ne výpočet).

<a id="symbol-48da2ecc0b333b48"></a>
#### 15. API uloží jídlo s 0 g

**ID:** `SYMBOL-48da2ecc0b333b48` · **Funkce:** `277–286` · **Původní název:** `test_food02_api_ulozi_jidlo_s_nulou`

**Příprava:** `POST /api/v1/meals/` (handler [`create_meal`](../backend/katalog-routery.md#symbol-8bb72500c6456e16)) s klíčem `kava_nula_food02` a `carbs_grams` 0; dotaz na `Meal` podle klíče.

**Požadovaný assert contract:** Stav 201, odpověď má `carbs_grams` 0 a uložený řádek má `carbs_grams` 0 (ne `None`).

**Meze:** Fixture z `conftest.py` popisuje přijatá reference (viz úvod modulu). Vazba: bez CALC karty (případ kontroluje odpověď API nebo uložení, ne výpočet).

### Vlastní pomocné definice

<a id="pymodule-backend-tests-test-zachrana-idempotence-2026-09-2x"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_zachrana_idempotence_2026_09_2x.py` · **Umístění:** `1–286` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring: V4-F1, záchrana idempotentně (M20) a jídlo s 0 g (FOOD02), modelová situace a spuštění přes sandboxový skript PostgreSQL. Importuje `importlib.util`, `math`, `pathlib`, `pytest`, `pytest_asyncio`, `ValidationError`, `func` a `select`, modely `Meal`, `RescueEvent` a `User`, schémata `MealCreate` a `MealUpdate` a `hash_password`. Konstanty `_PW` (syntetické heslo, neopisuje se) a `KLIC` nemají vlastní identitu.

<a id="symbol-d62b7c3d700ecf61"></a>
#### `_pocet`

**ID:** `SYMBOL-d62b7c3d700ecf61` · **Umístění:** `46–50` · **Role:** pomocná definice

Asynchronní; vstupy: session a uživatel. Vrátí počet řádků `RescueEvent` uživatele. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 2, 3, 4, 5, 6, 7).

<a id="symbol-2725f38043ff43b4"></a>
#### `_telo`

**ID:** `SYMBOL-2725f38043ff43b4` · **Umístění:** `53–64` · **Role:** pomocná definice

Vstupy jménem přepíší výchozí tělo (čas 26. 9. 2026 03:10 UTC, tableta, 3 kusy, 15 g glukózy, poznámka „noc“). Vrátí slovník bez klíčů s hodnotou `None`. Podle výskytu jména ve zdroji ho používá 7 z 15 případů modulu (č. 1, 2, 4, 5, 6, 7, 8).

<a id="symbol-6313fa548695cd2e"></a>
#### `druhy_uzivatel`

**ID:** `SYMBOL-6313fa548695cd2e` · **Umístění:** `128–133` · **Role:** pomocná definice

Asynchronní fixture `pytest_asyncio.fixture` nad `db`. Založí aktivního uživatele bez admina se syntetickým e-mailem, jménem `zachrana_b` a hashem syntetického hesla, provede `flush` a vrátí ho. Jménem nebo přes `usefixtures` ji žádá 1 z 15 případů modulu (č. 6).

<a id="symbol-d1191a30acb566a7"></a>
#### `test_m20_soubeh_unikatni_index_vrati_puvodni._nejdriv_nic` (vnořená funkce)

**ID:** `SYMBOL-d1191a30acb566a7` · **Umístění:** `166–170` · **Role:** pomocná definice · **Vlastník:** [případ 10.7 `test_m20_soubeh_unikatni_index_vrati_puvodni`](#symbol-39629704cb76de17)

Asynchronní náhrada vyhledání podle klíče: zvýší počítadlo volání; při prvním vrátí `None`, jinak zavolá původní funkci. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 7) na ř. 172.

<a id="symbol-168647fbbab08055"></a>
#### `_migrace_0091`

**ID:** `SYMBOL-168647fbbab08055` · **Umístění:** `196–202` · **Role:** pomocná definice

Bez vstupu. Načte soubor `migrations/versions/0091_rescue_idempotency_key.py` přes `importlib.util` jako modul `mig0091` a vrátí ho. Podle výskytu jména ve zdroji ho používají 2 z 15 případů modulu (č. 9, 10).

<a id="symbol-23b6597251cf8895"></a>
#### `test_migrace_0091_upgrade_downgrade_idempotentni._beh` (vnořená funkce)

**ID:** `SYMBOL-23b6597251cf8895` · **Umístění:** `225–229` · **Role:** pomocná definice · **Vlastník:** [případ 10.10 `test_migrace_0091_upgrade_downgrade_idempotentni`](#symbol-d25b551a3dd1708e)

Vstupy: synchronní spojení a seznam kroků. V kontextu `Operations` nad `MigrationContext` zavolá postupně funkce migrace podle jmen kroků. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 237, 241.

<a id="symbol-f538810d60c3de48"></a>
#### `test_migrace_0091_upgrade_downgrade_idempotentni._stav` (vnořená funkce)

**ID:** `SYMBOL-f538810d60c3de48` · **Umístění:** `231–235` · **Role:** pomocná definice · **Vlastník:** [případ 10.10 `test_migrace_0091_upgrade_downgrade_idempotentni`](#symbol-d25b551a3dd1708e)

Vstup: synchronní spojení. Vrátí množinu jmen sloupců a slovník indexů tabulky `rescue_events` z inspektoru. Podle výskytu jména ve zdroji ji používá jen vlastník (případ 10) na ř. 238, 242.

## Dohledatelnost vnořených funkcí

Pojmenované vnořené funkce, vnořené třídy a metody tříd mají vlastní odstavec mezi pomocnými definicemi svého modulu s odkazem na vlastníka; vlastníkem je přímý kvalifikovaný rodič (`ROOT-UPRESNENI-VNORENE-FUNKCE.json`). Vnořená lambda není samostatný test case; má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-4ffb356b3a99b975"></a>`SYMBOL-4ffb356b3a99b975` · 615 | `test_garmin_watchdog_logs_error_only_for_paired_watch_without_data.lambda#1`, náhrada `ws.logger.error` přes `monkeypatch.setattr` | [případ 3.35 `test_garmin_watchdog_logs_error_only_for_paired_watch_without_data`](#symbol-343aab62d98c5fee) | Zprávu a pojmenované argumenty zapíše jako slovník do seznamu `calls` případu. |

## Rozsah důkazu

Assert contract případu může být užší než jeho název. Názvy, komentáře a docstringy jako „nikdy“, „všude“ nebo „dnes spadne“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Moduly 7, 8 a 9 hledají řetězce a regulární výrazy v textu zdrojů widgetu; pořadí určují podle prvního výskytu textu. Odkazy na helpery na této stránce build ověřuje strojově: případ nebo helper odkazuje jen na definici, kterou ve svém těle (včetně dekorátorů) opravdu volá.

Rozsahy řádků jsou čerstvé z revize `55b361347`. Přiřazení všech 252 existujících identit k případům, pomocným definicím a registraci zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, síť ani překlad widgetu. Fixture `backend/tests/conftest.py` jsou popsané jen přes přijatou referenci W2-01. Produkční služby a routery (`wearable_source_priority`, `wearable_source_registry`, `proactive_alerts_service`, `oura_auth_service`, `sick_day_service`, `routers/statistics.py`, `routers/oura.py`, `routers/wearables.py`, `routers/export_report.py`, `routers/report_html.py`, `routers/rescue.py`, `routers/meals.py`, `schemas/meal.py`, `tasks/wearables_sync.py`), migrace 0091, zdroje Monkey C a `manifest.xml` widgetu, `build-widget.ps1` ani `CHANGELOG-WIDGET.md` se zde nečetly; odkazy vedou na jejich přijaté reference, kde existují. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
