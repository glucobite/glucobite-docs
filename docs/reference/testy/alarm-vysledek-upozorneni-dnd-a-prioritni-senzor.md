# Testy alarmů: výsledek upozornění, režim Nerušit, prioritní senzor a relace CGM

**Vlastník oblasti:** vývoj / testy vyhodnocení a záznamu výsledku upozornění, „dnů bez hypo“ ve wellness skóre, výchozího monitoringu a režimu Nerušit, výběru senzoru pro alarm na pozadí, brány alarmu po zdrojích a relace CGM při změně účtu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS. Modul `test_wellness_hypo_free_measured_days_2026_09_23.py` je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a citace textů zprávy s diakritikou po commitu `98361b77b`).

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_vyhodnoceni_alarmu_v2_2026_09_25.py` | `7a7bac3ae745819829d2cb5b68c1ca11eb99bf37fe37d2a8d9078ffb30bc67a6` | 472 |
| `backend/tests/test_vysledek_upozorneni_2026_09_24.py` | `ecfe20f7dfe3150ff3326f0859478e5e681b85a315bcf1474e0a8221756f2877` | 375 |
| `backend/tests/test_wellness_hypo_free_measured_days_2026_09_23.py` | `8a332ea82938c51cdf46050fd59a22ace012d8746f7d4931bf6373f4d80f2ae7` | 266 |
| `mobile/test/core/services/alarm_default_on_and_dnd_test.dart` | `2c2f2e52f3149922c08e121d0d3fc2d804eb59a071c946bfd8bc57d7d281cbf6` | 452 |
| `mobile/test/core/services/alarm_prioritni_senzor_2026_09_25_test.dart` | `4aa09f65a73dcc3ba11fafa5d2965eef94904d6de3c09fe9deb654b34784a224` | 789 |
| `mobile/test/core/services/b8_cgm_relace_zmena_uctu_2026_10_test.dart` | `7d207ec6f23c1d16808fd6062a4f73e91066b3944145f929f9fc544fcaa2802c` | 810 |
| `mobile/test/core/services/background_cgm_freshness_test.dart` | `e98b7384b54f247afa6233c095253eb3b1e23a45c69fbdf0eb8756456f12f0c1` | 43 |
| `mobile/test/core/services/cgm_alarm_multisource_test.dart` | `bec8cce0328978ec5fad8b4f55b780d31be3c24b684239f38f3879ce9b3c9878` | 173 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Pravidla alarmů](../../medicina/alarmy.md) · [Zpětné výsledky](../../medicina/zpetne-vysledky.md) · [Wellness](../../medicina/wellness.md) · [Alarm a Nerušit](../../technika/alarm-dnd.md) · [Adaptéry alarmu CGM](../../technika/cgm-alarm-adaptery.md) · [Testy hlídání CGM a epizod](alarm-cgm-hlidani-data-a-epizody.md) · [Testy priority CGM, reportu a Dexcom](alarm-cgm-priorita-report-a-dexcom.md) · [Testy glykémie, statistik a hypo rizika](alarm-glykemie-statistiky-hypo-riziko-a-libre.md) · [Testy nočního vzorce, archivu a souhlasů](alarm-nocni-vzorec-archiv-souhlas-a-zdroje.md)

Tři serverové a pět mobilních testových modulů pokrývá vyhodnocení výsledku upozornění (hit, miss, „nevíme“) s pokrytím okna, prioritním zdrojem a zásahem, záznam výsledku mimo alarmovou cestu a bez souhlasu, „dny bez hypo“ ve wellness skóre ze změřených dnů, výchozí zapnutí monitoringu a kanál hypo alarmu přes režim Nerušit, výběr senzoru pro alarm na pozadí podle priority, bránu alarmu po zdrojích a zahození pozdní odpovědi přihlášení k CGM po změně účtu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 267 evidovaných identit: 137 terminálních test cases, 72 vlastních pomocných definic (třídy na oko s metodami, helpery, lokální funkce a dvě fixture), 25 registračních kořenů (tři serverové moduly jako celek, pět mobilních `main`, jejich skupiny a `setUp`) a 33 vnořených funkcí a closure. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky, prahy a vazba na výpočetní karty

Glykémie je v mmol/l (Dexcom na oko v testu B8 v mg/dL s převodem děleným 18), čas v minutách, sekundách nebo milisekundách podle testu, dávka v U, dny jako počet kalendářních dnů. Golden hodnota a práh v testu dokládají, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Alarmovou cestu (výběr zdroje pro prahy, brána čerstvého čtení, kanál hypo alarmu, záznam výsledku až po alarmu) stránka jen popisuje; prahy, okna ani lhůty nehodnotí. Výchozí práh nízké glykémie test nepíše číslem; používá `PrefKeys.defaultLowThreshold` (komentář souboru PRI uvádí 3,9).

- [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md) a [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md) — vyhodnocení výsledku upozornění a dávky po čase (moduly 1 a 2).
- [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period) — složka „Bez hypo“ wellness skóre (modul 3).
- [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md) a [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md) — pojistka monitoringu a slyšitelnost kanálu hypo alarmu (modul 4).
- [CALC-CGM-ALARM-SERVER-PULL](../../technika/cgm-alarm-adaptery.md), [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md) a [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md) — doplnění serveru, čerstvé řady predikce a tichá hláška o náhradním zdroji (modul 5).
- [CALC-ALARM](../../medicina/alarmy.md) — výběr zdroje a brána čtení před prahy alarmu (moduly 5, 7 a 8); žádný test zde nespouští ani nedoručuje alarm.

Případy, které kontrolují jen text zdroje, odolnost zápisu, souhlas, relaci služby CGM nebo výchozí nastavení, vlastní CALC vazbu nemají; odkazují na přijatou referenci dotčeného kódu. Komentáře a docstringy v testech uvádějí, z jakých situací a rozhodnutí očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet dávky, IOB ani alarmů tato stránka nemění ani nehodnotí.

## Modul 1: `test_vyhodnoceni_alarmu_v2_2026_09_25.py`

**Zdroj:** `backend/tests/test_vyhodnoceni_alarmu_v2_2026_09_25.py`

Serverový modul (V1-G2, 25. 9. 2026) hlídá druhou verzi vyhodnocení výsledku upozornění: `miss` (planý poplach) jen při dostatečném pokrytí okna jedním zdrojem, jinak „nevíme“; klasifikace z prioritního zdroje s příznakem rozporu senzorů; zásah (rescue) v okně není `miss`; starší řádky v1 se nepřepisují; a monitor výsledku dávky vyžaduje rozložení čtení, ne jen počet. Volá [`_evaluate_user`](../backend/zpetne-vysledky.md#symbol-5ffd681d4575124c) a [`_max_mezera_min`](../backend/zpetne-vysledky.md#symbol-21c247498d9ba9ca) monitoru `tasks.notification_outcome_monitor` a [`bolus_outcome_monitor._evaluate_user`](../backend/zpetne-vysledky.md#symbol-35c1eb0e326be3b8). Zápis alarmu tu dělá test sám do databáze; vyvolání ani doručení alarmu test nepokrývá. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu a v tomto balíku se nečetl. Příprava závisí na fixture `db` a `test_user` z něj; ty se zde nečetly. Popis přípravy vychází jen z volání v testu a z docstringu. Sedmnáct případů je asynchronních bez dekorátoru; pytest je spustí díky `asyncio_mode = auto` v `backend/pytest.ini`. Modul nemá `pytestmark`.

### Dohledatelné test cases

<a id="symbol-60d7ed3879f0c1b2"></a>
#### 1. Jediné čtení 5,0 v okně není planý poplach

**ID:** `SYMBOL-60d7ed3879f0c1b2` · **Funkce:** `129–142` · **Původní název:** `test_new01_jedno_cteni_5_0_neni_plany_poplach`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Jediné čtení Dexcom 5,0 mmol/l v 10. minutě po alarmu (`_rada`). Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome` není `OUTCOME_MISS` a je `None`; součet `miss` v registru (`_soucty`) je 0.

**Meze:** Pokrytí okna počítá produkční monitor; test zná jen výsledek. Že se řádek zkusí znovu, uvádí docstring; test to neověřuje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-1271b21d670b59e8"></a>
#### 2. Plné pokrytí Dexcomem bez hypoglykémie je oprávněný miss s kontraktem v2

**ID:** `SYMBOL-1271b21d670b59e8` · **Funkce:** `145–166` · **Původní název:** `test_new01_dexcom_12_bodu_bez_hypa_je_miss_a_nese_v2`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Dvanáct čtení Dexcom 5,5 mmol/l po 5 min v minutách 0–55 (`PLNE_OKNO`). Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_MISS`. Záznam v `extra` pod `nom.EXTRA_KLIC` (`_eval`): `kontrakt` začíná `notif-outcome-v2-`, `vysledek == "miss"`, `pokryti_ok is True`, `max_mezera_min <= 15`, `zdroj is None`, `zdroj_klasifikace == "dexcom_share"`, `pocet_zdroju == 1` a `rozpor is False`. Součty registru jsou `{"hit": 0, "miss": 1, "unknown": 0}`.

**Meze:** Komentář u `zdroj` vysvětluje význam z v1 (zdroj potvrzení, u miss žádný). Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-2772be41d40c461d"></a>
#### 3. Mezera 25 min uprostřed okna znamená „nevíme“

**ID:** `SYMBOL-2772be41d40c461d` · **Funkce:** `169–180` · **Původní název:** `test_new01_mezera_25_min_je_nevime`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Čtení Dexcom 6,0 mmol/l v minutách 0, 5, 10, 15, 40, 45, 50, 55 a 60, tedy mezera 25 min mezi 15. a 40. minutou. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome` není `OUTCOME_MISS` a je `None`.

**Meze:** Hranici mezery (15 min) uvádí docstring modulu; test ji neladí. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-1073298fcc167aac"></a>
#### 4. Data jen v první polovině okna znamenají „nevíme“

**ID:** `SYMBOL-1073298fcc167aac` · **Funkce:** `183–193` · **Původní název:** `test_new01_konec_okna_bez_dat_je_nevime`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Sedm čtení Dexcom 6,0 mmol/l v minutách 0–30 po 5 min; dál v okně nic. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome is None`.

**Meze:** Délku okna test nepíše; docstring modulu uvádí 60 min. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-234dfd98cf1a8013"></a>
#### 5. Po vypršení dosyncu se řádek uzavře jako na a „nevíme“

**ID:** `SYMBOL-234dfd98cf1a8013` · **Funkce:** `196–217` · **Původní název:** `test_new01_po_vyprseni_dosyncu_je_na_a_nevime_ne_miss`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm vyvolaný před `NEVIME_UZAVRIT_PO` + 1 h; konstantu bere test přes `getattr` s náhradou 13 dní. Jediné čtení 5,0 mmol/l v 10. minutě. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_NA`; záznam má `vysledek == reg.OUTCOME_UNKNOWN`, `duvod == "malo_dat"` a kontrakt v2. Součty mají `miss == 0` a `unknown == 1`; `outcome_hit_rate_pct` ve snapshotu je `None`.

**Meze:** Hodnotu produkční konstanty test nezná; při jejím chybění použije 13 dní. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-aff8234c6d1f7293"></a>
#### 6. Okno bez dat se po vypršení uzavře jako „nevíme“

**ID:** `SYMBOL-aff8234c6d1f7293` · **Funkce:** `220–232` · **Původní název:** `test_new01_prazdne_okno_se_po_vyprseni_uzavre_jako_nevime`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm vyvolaný před `NEVIME_UZAVRIT_PO` + 1 h (náhrada 13 dní), bez jediného čtení. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_NA` a `vysledek == reg.OUTCOME_UNKNOWN`.

**Meze:** Dřívější stav (NULL navždy) uvádí jen docstring. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-f404f007880ed80c"></a>
#### 7. Naměřené hypo z jediného čtení je hit

**ID:** `SYMBOL-f404f007880ed80c` · **Funkce:** `235–248` · **Původní název:** `test_new01_namereny_hit_i_z_jedineho_cteni_plati`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Jediné čtení Dexcom 3,5 mmol/l ve 20. minutě. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_HIT`; záznam má `pokryti_ok is False` a `lead_min == 20.0`.

**Meze:** Práh hypoglykémie produkčního monitoru test nepíše. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-e6f4b0f7700af93d"></a>
#### 8. Libre 3,5 a Dexcom 5,0 současně je rozpor senzorů

**ID:** `SYMBOL-e6f4b0f7700af93d` · **Funkce:** `255–275` · **Původní název:** `test_new02_libre_3_5_a_dexcom_5_0_soucasne_je_rozpor`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Plné okno čtení Libre (`libre_api`) 3,5 mmol/l a plné okno Dexcom 5,0 mmol/l ve stejných minutách. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome` není `OUTCOME_HIT`; záznam má `rozpor is True`, `pocet_zdroju == 2`, `vysledek != "hit"` a `duvod == "rozpor"`. Po zdrojích: `zdroje["libre_linkup"]["min"] == 3.5` a `zdroje["dexcom_share"]["max"] == 5.0`.

**Meze:** Čtení se ukládají se zdrojem `libre_api`, záznam je klíčuje ID z registru zdrojů `libre_linkup` (komentář testu). Hranici rozporu (1 mmol/l) uvádí docstring. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-e96688acdede3487"></a>
#### 9. Klasifikace bere prioritní Dexcom

**ID:** `SYMBOL-e96688acdede3487` · **Funkce:** `278–298` · **Původní název:** `test_new02_klasifikuje_prioritni_zdroj`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Profil uživatele s preferencí CGM `{"mode": "prefer", "preferred": "dexcom_share"}`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Plné okno Dexcom 4,5 mmol/l a plné okno Libre 4,4 mmol/l, jen ve 30. minutě 3,7 (lambda hodnot). Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_MISS`; záznam má `zdroj_klasifikace == "dexcom_share"`, `pocet_zdroju == 2` a `rozpor is False`.

**Meze:** Docstring uvádí Dexcom „4,4–4,6“; kód zapisuje stálých 4,5 mmol/l. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-eb5d9bb865d2c61e"></a>
#### 10. Při prioritním Libre táž data dají hit

**ID:** `SYMBOL-eb5d9bb865d2c61e` · **Funkce:** `301–318` · **Původní název:** `test_new02_prioritni_libre_s_hypem_je_hit`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Profil s preferencí `"preferred": "libre_linkup"`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Táž data jako případ 9 (Dexcom 4,5; Libre 4,4, ve 30. minutě 3,7). Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_HIT`; záznam má `zdroj == LIBRE` (`libre_api`) a `lead_min == 30.0`.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-b9470af69ad06552"></a>
#### 11. Okno jen s ručním glukometrem je „nevíme“

**ID:** `SYMBOL-b9470af69ad06552` · **Funkce:** `321–332` · **Původní název:** `test_new02_jen_rucni_glukometr_je_nevime`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Dvě čtení 3,5 mmol/l se zdrojem `manual` v 15. a 45. minutě. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome is None`.

**Meze:** Že prst není průběžné měření, je vysvětlení docstringu. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-d22447a99fabddaf"></a>
#### 12. Kalibrace a smazané čtení se nepočítají

**ID:** `SYMBOL-d22447a99fabddaf` · **Funkce:** `335–349` · **Původní název:** `test_new02_kalibrace_a_smazane_se_nepocitaji`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Plné okno Dexcom 5,5 mmol/l; navíc 3,0 mmol/l ve 12. minutě s `is_calibration=True` a 3,0 ve 13. minutě s `is_deleted=True`. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == OUTCOME_MISS`.

**Meze:** Filtr `glucose_reading_repo` zmiňuje jen docstring; nečten. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-2ecaf60ef2273967"></a>
#### 13. Zásah v okně není planý poplach

**ID:** `SYMBOL-2ecaf60ef2273967` · **Funkce:** `356–375` · **Původní název:** `test_c16_rescue_v_okne_neni_miss`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Plné okno Dexcom 4,4 mmol/l a záznam zásahu `RescueEvent` s 15 g sacharidů 5 min po alarmu. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome` není `OUTCOME_MISS` a je `OUTCOME_NA`; záznam má `vysledek == reg.OUTCOME_UNKNOWN`, `duvod == "zasah"` a `zasah is True`; součet `miss` je 0.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-f7ed3efdd47916a2"></a>
#### 14. Smazaný zásah se nepočítá

**ID:** `SYMBOL-f7ed3efdd47916a2` · **Funkce:** `378–389` · **Původní název:** `test_c16_smazany_rescue_se_nepocita`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm typu `low` vyvolaný před 3 h (`_alarm`, výchozí `cgm_value` 5,0). Plné okno Dexcom 4,4 mmol/l a zásah 15 g 5 min po alarmu s `is_deleted=True`. Potom `nom._evaluate_user`.

**Požadovaný assert contract:** Po novém načtení je `outcome == OUTCOME_MISS`.

**Meze:** Případ nemá docstring. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-2104f7dcc8a0c07a"></a>
#### 15. Starý vyhodnocený řádek v1 se nepřepíše

**ID:** `SYMBOL-2104f7dcc8a0c07a` · **Funkce:** `392–405` · **Původní název:** `test_v1_radky_se_neprepisuji`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Alarm před 3 h s `outcome="miss"` a `extra` se záznamem v1 (`vysledek` miss, kontrakt `notif-outcome-v1-2026-09-24`); jediné čtení 5,0 mmol/l v 10. minutě. Potom `nom._evaluate_user(test_user.id)` a nové načtení řádku přes `_znovu`.

**Požadovaný assert contract:** `outcome == "miss"` a záznam `_eval` je roven původnímu slovníku v1.

**Meze:** Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-b861144b646f883c"></a>
#### 16. Verze kontraktu v2 platí a v1 zůstává pojmenovaná

**ID:** `SYMBOL-b861144b646f883c` · **Funkce:** `408–410` · **Původní název:** `test_verze_kontraktu_v2_a_v1_zustava_pojmenovana`

**Příprava:** Bez fixture a bez databáze; čte jen konstanty monitoru.

**Požadovaný assert contract:** `nom.VYSLEDEK_KONTRAKT_VERZE` začíná `notif-outcome-v2-2026-09-2` a `nom.VYSLEDEK_KONTRAKT_VERZE_V1 == "notif-outcome-v1-2026-09-24"`.

**Meze:** Jen hodnoty konstant. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-3f8339f294212f55"></a>
#### 17. Největší mezera počítá i začátek a konec okna

**ID:** `SYMBOL-3f8339f294212f55` · **Funkce:** `417–423` · **Původní název:** `test_max_mezera_pocita_i_zacatek_a_konec_okna`

**Příprava:** Bez fixture. Okno od 25. 9. 2026 2:00 UTC do +60 min; [`_max_mezera_min`](../backend/zpetne-vysledky.md#symbol-21c247498d9ba9ca) s body podle `PLNE_OKNO`, s jediným bodem v 10. minutě a bez bodů.

**Požadovaný assert contract:** Výsledky jsou 5,0, 50,0 a 60,0 min.

**Meze:** Čistá funkce; jiný tvar okna test nezkouší. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-d952e2e8d5313127"></a>
#### 18. Osm čtení nahromaděných na začátku nedá výsledek dávky

**ID:** `SYMBOL-d952e2e8d5313127` · **Funkce:** `449–459` · **Původní název:** `test_c16_bolus_8_cteni_nahromadenych_na_zacatku_je_null`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Návrh dávky a dávka 3,0 U před 5 h (`_bolus`); osm čtení 7,0 mmol/l v minutách 0–35 po 5 min. Potom [`bolus_outcome_monitor._evaluate_user`](../backend/zpetne-vysledky.md#symbol-35c1eb0e326be3b8).

**Požadovaný assert contract:** Po novém načtení návrhu (`_sug_znovu`) je `outcome is None`.

**Meze:** Délku okna 4 h a minimum šesti čtení uvádí jen docstring. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-53e0258f7af67e3a"></a>
#### 19. Plné pokrytí výsledek dávky spočítá

**ID:** `SYMBOL-53e0258f7af67e3a` · **Funkce:** `462–472` · **Původní název:** `test_c16_bolus_plne_pokryti_se_spocita`

**Příprava:** Asynchronní případ. Fixture `prostredi` (testovací session `db`) a `test_user`. Dávka 3,0 U před 5 h (`_bolus`); 49 čtení 7,0 mmol/l v minutách 0–240 po 5 min. Potom `bom._evaluate_user`.

**Požadovaný assert contract:** `outcome` návrhu není `None` a `outcome["n_readings"] == 49`.

**Meze:** Jiná pole výsledku dávky test nekontroluje. Mez přípravy: `conftest.py` nečten (viz modul). Vazba: [CALC-BOLUS-OUTCOME](../../medicina/zpetne-vysledky.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-vyhodnoceni-alarmu-v2-2026-09-25"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_vyhodnoceni_alarmu_v2_2026_09_25.py` · **Umístění:** `1–472` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (V1-G2, 25. 9. 2026) vysvětluje, že monitor z 24. 9. zapisoval `miss` i při jediném čtení v 60min okně a četl zdroje najednou bez priority; soubor zamyká NEW01, NEW02, C16 a novou verzi kontraktu záznamu. Importuje `database`, modely `BolusSuggestion`, `GlucoseReading`, `InsulinDose`, `NotificationLog`, `RescueEvent`, `UserProfile` a moduly `tasks.bolus_outcome_monitor` (`bom`), `tasks.notification_outcome_monitor` (`nom`) a `tasks.task_registry` (`reg`). Konstanty `DEX` (`dexcom_share`), `LIBRE` (`libre_api`) a `PLNE_OKNO` (12 minut 0–55 po 5 min). Nemá `pytestmark`; sedmnáct asynchronních případů bez dekorátoru spustí pytest podle `asyncio_mode = auto`.

<a id="symbol-013e5084d2f7323a"></a>
#### `_Ctx`

**ID:** `SYMBOL-013e5084d2f7323a` · **Umístění:** `52–62` · **Role:** třída na oko

Asynchronní kontextový manažer na oko (docstring: `AsyncSessionLocal()` vrátí testovací session se savepointem z fixture `db`). Podle výskytu jména ve zdroji ho žádný z 19 případů modulu nepoužívá přímo; používá ho helper [`prostredi`](#symbol-9723a69fba44043a).

<a id="symbol-0d1608225110975b"></a>
#### `_Ctx.__init__`

**ID:** `SYMBOL-0d1608225110975b` · **Umístění:** `55–56` · **Role:** člen třídy · **Vlastník:** [`_Ctx`](#symbol-013e5084d2f7323a)

Uloží předanou session.

<a id="symbol-183227511b96c706"></a>
#### `_Ctx.__aenter__`

**ID:** `SYMBOL-183227511b96c706` · **Umístění:** `58–59` · **Role:** člen třídy · **Vlastník:** [`_Ctx`](#symbol-013e5084d2f7323a)

Vrátí uloženou session.

<a id="symbol-f2a8e4a1486bce07"></a>
#### `_Ctx.__aexit__`

**ID:** `SYMBOL-f2a8e4a1486bce07` · **Umístění:** `61–62` · **Role:** člen třídy · **Vlastník:** [`_Ctx`](#symbol-013e5084d2f7323a)

Vrátí `False`, takže výjimku z bloku nepotlačí.

<a id="symbol-9723a69fba44043a"></a>
#### `prostredi`

**ID:** `SYMBOL-9723a69fba44043a` · **Umístění:** `66–79` · **Dekorátor:** ř. 65 · **Role:** pomocná definice

Fixture (docstring: monitor jde přes testovací session, záznam výsledku je zapnutý a souhlas udělen). Vynuluje registr (`reg.reset_for_tests`), přes `monkeypatch` nahradí `database.AsyncSessionLocal` lambdou vracející `_Ctx(db)`, zapne `settings.task_outcome_recording_enabled` a nahradí `nom._ma_souhlas_care_analytics` vnořenou `_souhlas`; vydá `db` a po testu registr znovu vynuluje. Podle jména parametru ji používá 17 z 19 případů modulu; nepoužívají ji č. 16, 17.

<a id="symbol-6a923d4399b535ad"></a>
#### `prostredi._souhlas`

**ID:** `SYMBOL-6a923d4399b535ad` · **Umístění:** `74–75` · **Role:** pomocná definice · **Vlastník:** [`prostredi`](#symbol-9723a69fba44043a)

Vnořená asynchronní funkce fixture; argumenty ignoruje a vrátí `True` (souhlas `care_analytics` udělen).

<a id="symbol-0104c5b929ab7638"></a>
#### `_now`

**ID:** `SYMBOL-0104c5b929ab7638` · **Umístění:** `82–83` · **Role:** pomocná definice

Vrátí aktuální čas UTC ze skutečných hodin stroje. Podle výskytu jména ve zdroji ho používá 17 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 18, 19).

<a id="symbol-4866d76a98286cba"></a>
#### `_cteni`

**ID:** `SYMBOL-4866d76a98286cba` · **Umístění:** `86–90` · **Role:** pomocná definice

Vytvoří `GlucoseReading` pro uživatele, čas, hodnotu (mmol/l) a zdroj (výchozí `DEX`) s náhodným idempotenčním klíčem; další klíčové argumenty (`is_calibration`, `is_deleted`) předá modelu. Do DB nezapisuje. Podle výskytu jména ve zdroji ho používá 1 z 19 případů modulu (č. 12); dále helper [`_rada`](#symbol-26ab680f1879dddf).

<a id="symbol-bd587074df12b01a"></a>
#### `_alarm`

**ID:** `SYMBOL-bd587074df12b01a` · **Umístění:** `93–97` · **Role:** pomocná definice

Asynchronní helper. Vytvoří `NotificationLog` s typem (výchozí `low`), časem vyvolání a `cgm_value` (výchozí 5,0); další klíčové argumenty (`outcome`, `extra`) předá modelu. Přidá ho do session, zavolá `flush` a vrátí ho. Podle výskytu jména ve zdroji ho používá 15 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15).

<a id="symbol-26ab680f1879dddf"></a>
#### `_rada`

**ID:** `SYMBOL-26ab680f1879dddf` · **Umístění:** `100–104` · **Role:** pomocná definice

Asynchronní helper. Pro každou minutu z `minuty` přidá čtení `_cteni` v čase `start` + minuta; hodnota je konstanta nebo výsledek funkce minuty. Nakonec `flush`. Podle výskytu jména ve zdroji ho používá 16 z 19 případů modulu (č. 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 18, 19).

<a id="symbol-26b5b65607b532fd"></a>
#### `_znovu`

**ID:** `SYMBOL-26b5b65607b532fd` · **Umístění:** `107–110` · **Role:** pomocná definice

Asynchronní helper. Znovu načte `NotificationLog` podle ID přes `select` a `scalar_one`. Podle výskytu jména ve zdroji ho používá 15 z 19 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15).

<a id="symbol-71b59156897a18b7"></a>
#### `_eval`

**ID:** `SYMBOL-71b59156897a18b7` · **Umístění:** `113–114` · **Role:** pomocná definice

Vrátí záznam vyhodnocení z `extra` pod klíčem `nom.EXTRA_KLIC`, při chybění prázdný slovník. Podle výskytu jména ve zdroji ho používá 9 z 19 případů modulu (č. 2, 5, 6, 7, 8, 9, 10, 13, 15).

<a id="symbol-229fb0883262b7b4"></a>
#### `_soucty`

**ID:** `SYMBOL-229fb0883262b7b4` · **Umístění:** `117–119` · **Role:** pomocná definice

Ze snapshotu registru vezme úlohu výsledku upozornění a vrátí součty `hit`, `miss` a `unknown`. Podle výskytu jména ve zdroji ho používá 4 z 19 případů modulu (č. 1, 2, 5, 13).

<a id="symbol-89f97d9a8202b737"></a>
#### `_bolus`

**ID:** `SYMBOL-89f97d9a8202b737` · **Umístění:** `430–440` · **Role:** pomocná definice

Asynchronní helper. Vytvoří návrh dávky (`suggested_dose` 3,0 U, `current_cgm` 7,0 mmol/l), `flush`, a k němu dávku 3,0 U `rapid` Fiasp ze zdroje `manual` v čase `dose_ts` s odkazem na návrh; `flush` a vrátí návrh. Podle výskytu jména ve zdroji ho používá 2 z 19 případů modulu (č. 18, 19).

<a id="symbol-cdcb825774678188"></a>
#### `_sug_znovu`

**ID:** `SYMBOL-cdcb825774678188` · **Umístění:** `443–446` · **Role:** pomocná definice

Asynchronní helper. Znovu načte `BolusSuggestion` podle ID. Podle výskytu jména ve zdroji ho používá 2 z 19 případů modulu (č. 18, 19).

## Modul 2: `test_vysledek_upozorneni_2026_09_24.py`

**Zdroj:** `backend/tests/test_vysledek_upozorneni_2026_09_24.py`

Serverový modul (24. 9. 2026) hlídá záznam výsledku upozornění do procesního registru úloh: „nevíme“ není `miss`, selhání zápisu neshodí ani nezdrží vyhodnocení, jeden přepínač záznam vypne, bez souhlasu se nezapisuje, týž alarm se započte jednou a záznam má verzovaný tvar pro modely. Volá [`_zapis_vysledek`](../backend/zpetne-vysledky.md#symbol-4d73c136499f152a), [`_classify`](../backend/zpetne-vysledky.md#symbol-3d85a413c2425ed5) a [`_prvni_potvrzeni`](../backend/zpetne-vysledky.md#symbol-6a15971e33e1d8a0) a funkce registru [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4), [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc), [`record_tick`](../backend/zivotni-cyklus.md#symbol-ff94c2145c52d34d) a [`record_success`](../backend/zivotni-cyklus.md#symbol-8da23aa701358d95). Pět případů čte jen zdrojový text nebo existenci souboru (registr, alarmová cesta, přepínač, monitor, kontrola souhlasu). Alarmovou cestu stránka jen popisuje. Všech 24 případů je synchronních; databázi ani `conftest.py` fixture podle jména nepoužívají. Soubor `backend/tests/conftest.py` patří do odloženého kolizního modulu a v tomto balíku se nečetl; jeho případné automatické fixture tento popis nezná.

### Dohledatelné test cases

<a id="symbol-af9097130938ece7"></a>
#### 1. Trefa se zapíše jako hit

**ID:** `SYMBOL-af9097130938ece7` · **Funkce:** `68–71` · **Původní název:** `test_trefa_se_zapise_jako_hit`

**Příprava:** Autouse `_cisty_registr`. [`_zapis_vysledek`](../backend/zpetne-vysledky.md#symbol-4d73c136499f152a) s `notif_id=1`, `outcome=OUTCOME_HIT`, `souhlas=True`.

**Požadovaný assert contract:** Součet `hit` je 1 a `miss` 0 (`_soucty`).

**Meze:** Jen procesní registr. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-697c8d68157fb444"></a>
#### 2. Planý poplach se zapíše jako miss

**ID:** `SYMBOL-697c8d68157fb444` · **Funkce:** `74–77` · **Původní název:** `test_plany_poplach_se_zapise_jako_miss`

**Příprava:** Autouse `_cisty_registr`. `_zapis_vysledek` s `notif_id=2`, `OUTCOME_MISS`, souhlas.

**Požadovaný assert contract:** Součet `miss` je 1 a `hit` 0.

**Meze:** Jen procesní registr. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-2d1bb1f9be09e3e9"></a>
#### 3. Nejasný případ je „nevíme“, ne miss

**ID:** `SYMBOL-2d1bb1f9be09e3e9` · **Funkce:** `80–87` · **Původní název:** `test_nejasny_pripad_je_nevime_a_NIKDY_ne_miss`

**Příprava:** Autouse `_cisty_registr`. `_zapis_vysledek` s `notif_id=3`, `OUTCOME_NA`, souhlas.

**Požadovaný assert contract:** Součet `unknown` je 1 a `miss` 0.

**Meze:** Jen procesní registr. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-5adf5981230f68d6"></a>
#### 4. „Nevíme“ neředí úspěšnost

**ID:** `SYMBOL-5adf5981230f68d6` · **Funkce:** `90–100` · **Původní název:** `test_nevime_neredi_uspesnost`

**Příprava:** Autouse `_cisty_registr`. Zápis jednoho `hit` (id 10), jednoho `miss` (id 11) a osmi `na` (id 20–27).

**Požadovaný assert contract:** `rate == 50.0` a `total == 10`.

**Meze:** Jmenovatel `hit + miss` uvádí docstring; test dokládá jen tyto dvě hodnoty. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-07505e1445b87ea9"></a>
#### 5. Bez dat je úspěšnost „nevíme“, ne 0 %

**ID:** `SYMBOL-07505e1445b87ea9` · **Funkce:** `103–107` · **Původní název:** `test_bez_dat_je_uspesnost_NEVIME_a_ne_nula_procent`

**Příprava:** Autouse `_cisty_registr`; nic se nezapisuje.

**Požadovaný assert contract:** `rate is None` a `total == 0`.

**Meze:** Jen prázdný registr. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-ba5bce1976d84ef5"></a>
#### 6. Neznámá hodnota výsledku spadne do „nevíme“

**ID:** `SYMBOL-ba5bce1976d84ef5` · **Funkce:** `110–115` · **Původní název:** `test_neznama_hodnota_spadne_do_nevime_a_ne_do_miss`

**Příprava:** Autouse `_cisty_registr`. [`record_outcome`](../backend/zivotni-cyklus.md#symbol-82cccaf6b1bb2ea4) pro úlohu výsledku upozornění s neznámou hodnotou `"neco_uplne_jineho"` a klíčem `"x"`.

**Požadovaný assert contract:** `unknown == 1` a `miss == 0`.

**Meze:** Jedna neznámá hodnota. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-a3bf0b98db34fb27"></a>
#### 7. Výbuch zápisu výsledku neshodí vyhodnocení

**ID:** `SYMBOL-a3bf0b98db34fb27` · **Funkce:** `122–135` · **Původní název:** `test_kotva_vybuch_pri_zapisu_vysledku_NESHODI_vyhodnoceni`

**Příprava:** Autouse `_cisty_registr`; fixture `monkeypatch` a `caplog`. `nom.record_outcome` nahradí vnořená `_vybuch`, která vyvolá `RuntimeError`. Potom `_zapis_vysledek` s `notif_id=42`, `OUTCOME_HIT`, souhlas, bez `pytest.raises`.

**Požadovaný assert contract:** Volání nevyhodí výjimku a vrátí `None`.

**Meze:** Že se výjimka zaloguje, uvádí docstring; `caplog` se předává, ale aserce se ho netýká. Vazba: bez CALC karty (případ ověřuje odolnost a přepínač záznamu výsledku, ne výpočet nad glykemickými hodnotami).

<a id="symbol-f7096ee8aea6be9d"></a>
#### 8. Ani rozbitý vnitřek registru nevyhodí výjimku

**ID:** `SYMBOL-f7096ee8aea6be9d` · **Funkce:** `138–147` · **Původní název:** `test_kotva_ani_sam_registr_nevyhodi_kdyz_je_uvnitr_rozbito`

**Příprava:** Autouse `_cisty_registr`; `monkeypatch` nahradí [`_get_or_create`](../backend/zivotni-cyklus.md#symbol-3bb59b88767d11b0) vnořenou `_vybuch` s `RuntimeError`. Potom `reg.record_outcome(…, OUTCOME_HIT, key="k1")`.

**Požadovaný assert contract:** Volání doběhne bez výjimky a [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) vrátí `dict`.

**Meze:** Obsah snapshotu se nekontroluje. Vazba: bez CALC karty (případ ověřuje odolnost a přepínač záznamu výsledku, ne výpočet nad glykemickými hodnotami).

<a id="symbol-2f2f306275c448e7"></a>
#### 9. Zápis výsledku je čistá práce s pamětí

**ID:** `SYMBOL-2f2f306275c448e7` · **Funkce:** `150–161` · **Původní název:** `test_kotva_zapis_vysledku_je_cista_pamet_bez_DB_a_bez_cekani`

**Příprava:** Bez přípravy kromě autouse. Zdroj `reg.record_outcome` přes `inspect`.

**Požadovaný assert contract:** `record_outcome` není korutina a jeho zdroj neobsahuje ani jeden z pěti řetězců `await `, `AsyncSessionLocal`, `requests.`, `httpx` a `sleep`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Jiné způsoby čekání nebo I/O výčet nezachytí. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-15239afb4698074b"></a>
#### 10. Soubory alarmové cesty o zápisu výsledku nevědí

**ID:** `SYMBOL-15239afb4698074b` · **Funkce:** `164–189` · **Původní název:** `test_kotva_alarmova_cesta_o_zapisu_vysledku_VUBEC_NEVI`

**Příprava:** Bez přípravy kromě autouse. Seznam `alarmova_cesta` se sedmi soubory backendu s popisem: `routers/notifications.py`, `tasks/proactive_alerts_monitor.py`, `tasks/post_meal_monitor.py`, `routers/post_meal_alerts.py`, `tasks/risk_monitor.py`, `routers/statistics.py` a `routers/glucose.py`; čte je jako text UTF-8.

**Požadovaný assert contract:** Ani jeden soubor neobsahuje text `record_outcome`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Alarmovou cestu stránka jen popisuje; nepřímé volání přes jiný modul test nepokrývá. Že se výsledek zapisuje v samostatné smyčce asi o 90 min později, uvádí jen docstring. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-a1ac83af7e88280f"></a>
#### 11. Vypnutý přepínač nic nezapíše

**ID:** `SYMBOL-a1ac83af7e88280f` · **Funkce:** `196–203` · **Původní název:** `test_vypnuto_prepinacem_nic_nezapisuje`

**Příprava:** Autouse `_cisty_registr`; `monkeypatch` nastaví `settings.task_outcome_recording_enabled` na `False`. Potom `_zapis_vysledek` (`notif_id=7`, hit) a `reg.record_outcome` (miss, klíč `"y"`).

**Požadovaný assert contract:** Čtveřice součtů `(hit, miss, unknown, total)` je `(0, 0, 0, 0)`.

**Meze:** Jen registr; `extra` notifikace se tu nekontroluje. Vazba: bez CALC karty (případ ověřuje odolnost a přepínač záznamu výsledku, ne výpočet nad glykemickými hodnotami).

<a id="symbol-50ecdf8d0d1a0b71"></a>
#### 12. Vypnutý přepínač nic nerozbije

**ID:** `SYMBOL-50ecdf8d0d1a0b71` · **Funkce:** `206–222` · **Původní název:** `test_vypnuto_prepinacem_NIC_NEROZBIJE`

**Příprava:** Autouse `_cisty_registr`; přepínač na `False`. `_zapis_vysledek` (`notif_id=8`, hit); potom [`record_tick`](../backend/zivotni-cyklus.md#symbol-ff94c2145c52d34d) s `interval_sec=1800` a [`record_success`](../backend/zivotni-cyklus.md#symbol-8da23aa701358d95) s `processed=3`.

**Požadovaný assert contract:** `_zapis_vysledek` vrátí `None`; snapshot obsahuje `tasks` a úlohu výsledku upozornění; po tiku a úspěchu je `tick_count == 1` a `processed_count == 3`.

**Meze:** Že smyčka běží dál, dokládá jen čitelný registr. Vazba: bez CALC karty (případ ověřuje odolnost a přepínač záznamu výsledku, ne výpočet nad glykemickými hodnotami).

<a id="symbol-7fd2a44af170474a"></a>
#### 13. Přepínač záznamu existuje a je jeden

**ID:** `SYMBOL-7fd2a44af170474a` · **Funkce:** `225–232` · **Původní název:** `test_prepinac_existuje_a_je_jeden`

**Příprava:** Autouse; `settings` z `config`. Zdroj [`_outcomes_enabled`](../backend/zivotni-cyklus.md#symbol-a9b7d35770d310e9) a `nom._zapis_vysledek` přes `inspect`.

**Požadovaný assert contract:** `settings` má atribut `task_outcome_recording_enabled` a jeho jméno je ve zdroji obou funkcí.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Že jiný přepínač neexistuje, test nedokládá. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-08e5c9864ec3791d"></a>
#### 14. Bez souhlasu se nic nezapíše

**ID:** `SYMBOL-08e5c9864ec3791d` · **Funkce:** `239–244` · **Původní název:** `test_bez_souhlasu_se_nic_nezapise`

**Příprava:** Autouse. `_zapis_vysledek` s `notif_id=9`, hit a `souhlas=False`.

**Požadovaný assert contract:** Vrátí `None` a `total == 0`.

**Meze:** Klíč v `extra` se tu nekontroluje. Vazba: bez CALC karty (případ ověřuje souhlas se záznamem, ne výpočet nad glykemickými hodnotami).

<a id="symbol-ddbe8fc8dfa940a8"></a>
#### 15. Zámek souhlasu je jen na záznamu, ne na doručení

**ID:** `SYMBOL-ddbe8fc8dfa940a8` · **Funkce:** `247–264` · **Původní název:** `test_bez_souhlasu_ALARM_PRESTO_DOJDE`

**Příprava:** Autouse. Cesta `tests/test_alarmova_cesta_neni_za_zamkem_2026_09_14.py` pod `backend` a zdroj celého modulu `nom` přes `inspect`.

**Požadovaný assert contract:** Soubor pojistky existuje; zdroj monitoru obsahuje `CARE_ANALYTICS` a neobsahuje ani jeden ze čtyř řetězců `send_push`, `push_service`, `fcm` a `notify_user`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Odkazovaná pojistka je popsána v [testy alarmové cesty mimo zámek souhlasu](alarm-cgm-hlidani-data-a-epizody.md#pymodule-backend-tests-test-alarmova-cesta-neni-za-zamkem-2026-09-14); zde se ověřuje jen existence souboru. Že se souhlas zjišťuje jen kvůli záznamu, test nedokládá. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-2bf58f687e6da153"></a>
#### 16. Kontrola souhlasu je fail-closed

**ID:** `SYMBOL-2bf58f687e6da153` · **Funkce:** `267–275` · **Původní název:** `test_souhlas_je_fail_closed_kdyz_se_nejde_zeptat`

**Příprava:** Autouse. Zdroj [`_ma_souhlas_care_analytics`](../backend/zpetne-vysledky.md#symbol-888b97b5ed970fca) přes `inspect`.

**Požadovaný assert contract:** Zdroj obsahuje `return False`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Že `False` vrací právě při chybě dotazu, test nedokládá. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-0a1f6ba120201e44"></a>
#### 17. Týž alarm vyhodnocený pětkrát je jeden záznam

**ID:** `SYMBOL-0a1f6ba120201e44` · **Funkce:** `282–289` · **Původní název:** `test_tyz_alarm_vyhodnoceny_dvakrat_je_JEDEN_zaznam`

**Příprava:** Autouse. Pětkrát `_zapis_vysledek` s `notif_id=123`, hit, souhlas.

**Požadovaný assert contract:** `hit == 1` a `total == 1`.

**Meze:** Jen procesní registr. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-9096cd37956e99f0"></a>
#### 18. Idempotence nespolkne jiný alarm

**ID:** `SYMBOL-9096cd37956e99f0` · **Funkce:** `292–296` · **Původní název:** `test_idempotence_nesmi_spolknout_JINY_alarm`

**Příprava:** Autouse. `_zapis_vysledek` s `notif_id=201` a `202`, obojí hit.

**Požadovaný assert contract:** `hit == 2`.

**Meze:** Jen dva různé klíče. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-e7f6e295b41c0434"></a>
#### 19. Paměť idempotenčních klíčů je ohraničená

**ID:** `SYMBOL-e7f6e295b41c0434` · **Funkce:** `299–304` · **Původní název:** `test_idempotencni_pamet_je_ohranicena`

**Příprava:** Autouse. `reg._SEEN_MAX + 50` volání `reg.record_outcome` (hit) s klíči `n:0`, `n:1`, …

**Požadovaný assert contract:** `_SEEN_MAX > 0` a po zápisech `len(reg._seen_keys) <= reg._SEEN_MAX`.

**Meze:** Hodnotu `_SEEN_MAX` test nezná. Vazba: bez CALC karty (případ ověřuje odolnost a přepínač záznamu výsledku, ne výpočet nad glykemickými hodnotami).

<a id="symbol-c474ab08532b51ab"></a>
#### 20. Záznam nese údaje pro modely

**ID:** `SYMBOL-c474ab08532b51ab` · **Funkce:** `311–325` · **Původní název:** `test_zaznam_nese_co_modely_potrebuji`

**Příprava:** Autouse. `_zapis_vysledek` s `notif_id=301`, hit, souhlas, `lead_min=17.5`, `zdroj="dexcom"` a `pocet_cteni=9`.

**Požadovaný assert contract:** Vrácený záznam není `None`; `vysledek == "hit"`, `lead_min == 17.5`, `zdroj == "dexcom"`, `pocet_cteni == 9` a `okno_min == nom.EVAL_WINDOW_MIN`.

**Meze:** Hodnotu `EVAL_WINDOW_MIN` test nezná. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-315321ac5f07f5df"></a>
#### 21. Záznam je verzovaný

**ID:** `SYMBOL-315321ac5f07f5df` · **Funkce:** `328–341` · **Původní název:** `test_zaznam_je_VERZOVANY`

**Příprava:** Autouse. `_zapis_vysledek` s `notif_id=302`, miss, souhlas.

**Požadovaný assert contract:** `kontrakt == nom.VYSLEDEK_KONTRAKT_VERZE`; verze začíná `notif-outcome-v2-` a `VYSLEDEK_KONTRAKT_VERZE_V1` obsahuje `2026-09-24`.

**Meze:** Komentář (25. 9. 2026) vysvětluje vědomou změnu na v2. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-2614a946798e5b1f"></a>
#### 22. Záznam neobsahuje přímý identifikátor ani volný text

**ID:** `SYMBOL-2614a946798e5b1f` · **Funkce:** `344–355` · **Původní název:** `test_zaznam_neobsahuje_primy_identifikator_ani_volny_text`

**Příprava:** Autouse. `_zapis_vysledek` s `notif_id=303`, hit, souhlas, `lead_min=5.0`, `zdroj="libre"`, `pocet_cteni=4`.

**Požadovaný assert contract:** Klíč `user_id` v záznamu není a množina klíčů je přesně `vysledek`, `lead_min`, `zdroj`, `pocet_cteni`, `okno_min` a `kontrakt`.

**Meze:** Šifrování textu v `models/notification_log` zmiňuje jen docstring. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-4411854dfa322bcb"></a>
#### 23. Doba předstihu se počítá shodně s klasifikací

**ID:** `SYMBOL-4411854dfa322bcb` · **Funkce:** `358–367` · **Původní název:** `test_lead_time_se_pocita_shodne_s_klasifikaci`

**Příprava:** Bez přípravy kromě autouse. Hodnoty `[5.6, 4.4, 3.6, 3.2]`; [`_classify`](../backend/zpetne-vysledky.md#symbol-3d85a413c2425ed5) a [`_prvni_potvrzeni`](../backend/zpetne-vysledky.md#symbol-6a15971e33e1d8a0) pro typ `low` s predikcí 5,6 a ostatními vstupy `None`.

**Požadovaný assert contract:** `_classify` vrátí `OUTCOME_HIT` a `_prvni_potvrzeni` index 2.

**Meze:** Platí kód: docstring modulu (ř. 23–24) tvrdí, že soubor klasifikaci samotnou nehlídá, ale tento a následující případ výsledek `_classify` pro dané hodnoty vyžadují; docstring případu (ř. 362) sám uvádí práh 3,9. Viz FIND-D3-1360. Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

<a id="symbol-20b61934bb8f1020"></a>
#### 24. U planého poplachu doba předstihu neexistuje

**ID:** `SYMBOL-20b61934bb8f1020` · **Funkce:** `370–375` · **Původní název:** `test_lead_time_u_planeho_poplachu_neexistuje`

**Příprava:** Bez přípravy kromě autouse. Hodnoty `[7.0, 7.2, 6.9]`, typ `low`, predikce 7,0.

**Požadovaný assert contract:** `_classify` vrátí `OUTCOME_MISS` a `_prvni_potvrzeni` vrátí `None`.

**Meze:** Platí kód: i tento případ vyžaduje výsledek klasifikace (FIND-D3-1360). Vazba: [CALC-NOTIFICATION-OUTCOME](../../medicina/zpetne-vysledky.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-vysledek-upozorneni-2026-09-24"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_vysledek_upozorneni_2026_09_24.py` · **Umístění:** `1–375` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (rozhodnutí majitele 24. 9. 2026) jmenuje čtyři mantinely: „nevíme“ není `miss`, selhání zápisu neshodí ani nezdrží alarm, jeden přepínač vše vypne a bez souhlasu se nezapisuje; klasifikaci samotnou podle docstringu soubor nehlídá (k tomu FIND-D3-1360). Importuje `inspect`, `Path`, `tasks.notification_outcome_monitor` (`nom`) a `tasks.task_registry` (`reg`); konstanta `_BACKEND` je adresář `backend` odvozený od umístění testu. Nemá `pytestmark` ani asynchronní případy.

<a id="symbol-76631e40d152a87b"></a>
#### `_cisty_registr`

**ID:** `SYMBOL-76631e40d152a87b` · **Umístění:** `40–48` · **Dekorátor:** ř. 39 · **Role:** pomocná definice

Fixture (docstring: prázdný procesní registr a zapnutý přepínač). Vynuluje registr, přes `monkeypatch` zapne `settings.task_outcome_recording_enabled`, vydá řízení a po testu registr znovu vynuluje. Je `autouse=True`, takže ji pytest použije u všech 24 případů modulu; podle jména parametru ji žádný případ nebere.

<a id="symbol-b7315676627f7c3d"></a>
#### `_soucty`

**ID:** `SYMBOL-b7315676627f7c3d` · **Umístění:** `51–61` · **Role:** pomocná definice

Vstup: jméno úlohy (výchozí úloha výsledku upozornění). Ze [`snapshot`](../backend/zivotni-cyklus.md#symbol-d515f5582b99d5cc) (docstring: to, co uvidí dohled na `GET /api/health/ops`) vrátí `hit`, `miss`, `unknown`, `total` a `rate` (`outcome_hit_rate_pct`). Podle výskytu jména ve zdroji ho používá 10 z 24 případů modulu (č. 1, 2, 3, 4, 5, 6, 11, 14, 17, 18).

<a id="symbol-39c922f45fb69490"></a>
#### `test_kotva_vybuch_pri_zapisu_vysledku_NESHODI_vyhodnoceni._vybuch`

**ID:** `SYMBOL-39c922f45fb69490` · **Umístění:** `126–127` · **Role:** pomocná definice · **Vlastník:** [`test_kotva_vybuch_pri_zapisu_vysledku_NESHODI_vyhodnoceni`](#symbol-a3bf0b98db34fb27)

Vnořená funkce případu 7: přijme libovolné argumenty a vyvolá `RuntimeError` se zprávou o simulovaném výbuchu zápisu. Případ ji dosadí místo `nom.record_outcome`.

<a id="symbol-20d40a1a26d13c64"></a>
#### `test_kotva_ani_sam_registr_nevyhodi_kdyz_je_uvnitr_rozbito._vybuch`

**ID:** `SYMBOL-20d40a1a26d13c64` · **Umístění:** `141–142` · **Role:** pomocná definice · **Vlastník:** [`test_kotva_ani_sam_registr_nevyhodi_kdyz_je_uvnitr_rozbito`](#symbol-f7096ee8aea6be9d)

Vnořená funkce případu 8: přijme libovolné argumenty a vyvolá `RuntimeError` („rozbitý registr“). Případ ji dosadí místo `reg._get_or_create`.

## Modul 3: `test_wellness_hypo_free_measured_days_2026_09_23.py`

**Zdroj:** `backend/tests/test_wellness_hypo_free_measured_days_2026_09_23.py`

Serverový modul (rozhodnutí majitele 23. 9. 2026) hlídá, že složka „Bez hypo“ wellness skóre reportu dělí počtem změřených dnů, ne dny období; nula změřených dnů znamená „nevíme“, ne 0 ani 100 %; při plných datech je výsledek shodný se starým výpočtem; HTML reportu ukáže základ výpočtu; a report předává existující `quality.valid_days`. Volá [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) a [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) nad [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) a čte zdroj [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f). Modul se alarmu přímo netýká; je v dávce alarmů, protože pracuje s hypoglykemickými dny. Podle docstringu běží bez databáze s `--noconftest`; `conftest.py` se nečetl. Případy jsou synchronní.

### Dohledatelné test cases

<a id="symbol-83e9392db3d22ad6"></a>
#### 1. „Bez hypo“ se počítá ze změřených dnů: 16 z 18, ne 28 z 30

**ID:** `SYMBOL-83e9392db3d22ad6` · **Funkce:** `87–102` · **Původní název:** `test_hypo_free_pocita_ze_zmerenych_dnu_16_z_18_ne_28_z_30`

**Příprava:** `_score` s obdobím 30 dní, hypoglykémií ve dnech 3 a 11 a `measured_days=18`.

**Požadovaný assert contract:** Složka `hypo_free`: `days == 16`, `measured_days == 18`, `total == 30`, `value` ≈ `round(16 / 18 * 100, 1)` a ne ≈ `round(28 / 30 * 100, 1)`, `contribution == round(16 / 18 * 20)`, `included is True` a `status == "included"`.

**Meze:** Dřívější výpočet (28 z 30, 19 bodů) uvádí docstring. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-0eaf5e4e19d171c0"></a>
#### 2. Bez measured_days zůstává jmenovatelem období

**ID:** `SYMBOL-0eaf5e4e19d171c0` · **Funkce:** `105–111` · **Původní název:** `test_hypo_free_stara_cesta_bez_measured_days_zustava_beze_zmeny`

**Příprava:** `_score` s obdobím 30 dní a hypoglykémií ve dnech 3 a 11, bez `measured_days`.

**Požadovaný assert contract:** `days == 28`, `measured_days == 30`, `total == 30` a `value` ≈ `round(28 / 30 * 100, 1)`.

**Meze:** Jediné období. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-ea554e90cc03db47"></a>
#### 3. Nula změřených dnů znamená „nevíme“

**ID:** `SYMBOL-ea554e90cc03db47` · **Funkce:** `118–142` · **Původní název:** `test_nula_zmerenych_dnu_znamena_nevime_ne_nulu_ani_sto_procent`

**Příprava:** `_score` s obdobím 30 dní, bez hypoglykémie a `measured_days=0`.

**Požadovaný assert contract:** Složka: `value`, `days` a `contribution` jsou `None`, `included is False`, `status == "missing_data"`, `measured_days == 0`, `total == 30`. V `computed_from` je `hypo_free` v `excluded` a `missing_data`, ne v `included`; `partial is True`, `weight_total == 30` a `score == round(min(75.0 / 70.0, 1.0) * 100)`.

**Meze:** Komentář říká, že skóre se přeškáluje jen na TIR; jiné složky jsou vypnuté helperem. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-8f5471f075684372"></a>
#### 4. Nula změřených dnů se nezamění s nepředaným údajem

**ID:** `SYMBOL-8f5471f075684372` · **Funkce:** `145–151` · **Původní název:** `test_nula_zmerenych_dnu_neni_falsy_zamena_s_none`

**Příprava:** Dvakrát `_score` s obdobím 14 dní bez hypoglykémie: s `measured_days=0` a bez něj.

**Požadovaný assert contract:** S nulou je `value is None`, bez parametru `value == 100.0`.

**Meze:** Jedno období. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-171bf0414dd0fa10"></a>
#### 5. Report při nule změřených dnů nekreslí sloupec a uvede důvod

**ID:** `SYMBOL-171bf0414dd0fa10` · **Funkce:** `154–166` · **Původní název:** `test_nula_zmerenych_dnu_v_reportu_nekresli_sloupec_a_rekne_proc`

**Příprava:** `_score` s 30 dny a `measured_days=0`; HTML z `_render`.

**Požadovaný assert contract:** HTML obsahuje `GlucoBite Wellness Score`; regulární výraz řádku „Bez hypo“ (`Bez hypo</span>(.{0,400}?)</div>`) najde shodu; řádek obsahuje `nehodnoceno` a `žádný změřený den` a neobsahuje `20/20` ani `0/20`; HTML obsahuje `žádný změřený den z 30 dnů období`.

**Meze:** Barvu („šedě“) uvádí jen docstring; test hledá text. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-74a89b9e17082347"></a>
#### 6. Plná data dají stejný výsledek jako starý výpočet

**ID:** `SYMBOL-74a89b9e17082347` · **Funkce:** `189–205` · **Dekorátor:** ř. 185 · **Původní název:** `test_plna_data_daji_bit_identicky_vysledek`

**Příprava:** Parametrizace dvojicí `period_days, hypo_days` (8 instancí: 30 dní bez hypo, s 1 dnem a se 3 dny, 14 a 7 dní se 7 dny, 90 dní se 4 dny, 1 den bez a s hypo). Starý výsledek dává `_stary_vypocet`; nový `_score` s `measured_days` rovným období a „legacy“ bez parametru.

**Požadovaný assert contract:** U nového i legacy výsledku je `days` rovno starému počtu dnů bez hypo, `value == round(old_norm * 100, 1)` a `contribution == round(old_norm * 20)`; `score` i `contribution` nového a legacy výsledku se rovnají.

**Meze:** Shodu se starým kódem dokládá kopie v helperu, ne historický zdroj. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-836082dd56d4bdc1"></a>
#### 7. Report ukáže, z kolika dnů se „Bez hypo“ počítalo

**ID:** `SYMBOL-836082dd56d4bdc1` · **Funkce:** `212–222` · **Původní název:** `test_report_ukaze_z_kolika_dnu_se_bez_hypo_pocitalo`

**Příprava:** `_score` s 30 dny, hypoglykémií ve dnech 3 a 11 a `measured_days=18`; HTML z `_render`.

**Požadovaný assert contract:** HTML obsahuje `GlucoBite Wellness Score`, `18 změřených dnů`, `18 z 30 dnů období se změřilo`, `16 bez hypo` a `ze dnů, kdy senzor měřil`.

**Meze:** Umístění textů v HTML test neověřuje. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-bc023855f4ad948c"></a>
#### 8. Report ukáže základ i při plných datech

**ID:** `SYMBOL-bc023855f4ad948c` · **Funkce:** `225–229` · **Původní název:** `test_report_ukaze_zaklad_i_pri_plnych_datech`

**Příprava:** `_score` s 30 dny bez hypo a `measured_days=30`; HTML z `_render`.

**Požadovaný assert contract:** HTML obsahuje `30 z 30 dnů období se změřilo`.

**Meze:** Jen jeden text. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-4e3b74906362c083"></a>
#### 9. Starý JSON bez measured_days napíše dny období

**ID:** `SYMBOL-4e3b74906362c083` · **Funkce:** `232–238` · **Původní název:** `test_stary_json_bez_measured_days_pise_poctive_dny_obdobi`

**Příprava:** `_score` se 14 dny, hypoglykémií ve 2. dni a `measured_days=14`; z výsledku test klíč `measured_days` smaže a vyrenderuje HTML se 14 dny.

**Požadovaný assert contract:** HTML obsahuje `14 z 14 dnů období se změřilo`.

**Meze:** Simuluje jen chybějící klíč. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-7a72687cb77247e1"></a>
#### 10. Report předává existující definici změřeného dne

**ID:** `SYMBOL-7a72687cb77247e1` · **Funkce:** `245–257` · **Původní název:** `test_report_krmi_wellness_existujici_definici_zmereneho_dne`

**Příprava:** Zdroj [`_build_report_data_core`](../backend/report-jadro-zaklad.md#symbol-8b4082968ccb9e6f) přes `inspect`; výřez od `_calc_gbite_wellness(` po první `\n    )\n`.

**Požadovaný assert contract:** Výřez volání odpovídá `measured_days\s*=\s*quality\.valid_days\b` a celý zdroj odpovídá `valid_days\s*=\s*len\(cgm\.daily_tir\)`.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Komentář vysvětluje, proč výřez nekončí prvním `")\n"`. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

<a id="symbol-02df8599f5fff096"></a>
#### 11. „Co zlepšit“ nevybere „nevíme“ jako nejslabší složku

**ID:** `SYMBOL-02df8599f5fff096` · **Funkce:** `260–266` · **Původní název:** `test_co_zlepsit_nevybere_nevime_jako_nejslabsi_slozku`

**Příprava:** `_score` s 30 dny, `measured_days=0` a TIR 40,0 %; HTML z `_render`.

**Požadovaný assert contract:** HTML neobsahuje `mate příliš mnoho dní s hypoglykemií`.

**Meze:** Docstring zmiňuje i „None / 20“; test hledá jen jeden text. Vazba: [CALC-REPORT-WELLNESS-PERIOD](../../medicina/wellness.md#calc-report-wellness-period).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-wellness-hypo-free-measured-days-2026-09-23"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_wellness_hypo_free_measured_days_2026_09_23.py` · **Umístění:** `1–266` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring (rozhodnutí majitele 23. 9. 2026, `GB-REP-WELLNESS-HYPOFREE`): ukazatel „Bez hypo“ dělil všemi dny období, takže výpadek senzoru report nadhodnocoval; „změřený den“ je existující `quality.valid_days`; v reportu musí být vidět základ. Docstring uvádí běh bez DB s `--noconftest` a Python 3.12. Importuje `inspect`, `re`, `routers.export_report` (`er`) a `routers.report_html` (`rh`). Nemá `pytestmark` ani asynchronní případy; jeden případ je parametrizovaný.

<a id="symbol-04da3f7f66630df7"></a>
#### `_hypo`

**ID:** `SYMBOL-04da3f7f66630df7` · **Umístění:** `44–46` · **Role:** pomocná definice

Vstup: den v září 2026. Vrátí jednu hypoglykemickou událost s `start_date_local` `2026-09-DD` a `start` v 3:00 téhož dne. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 6); dále helper [`_score`](#symbol-a23a580d79a45ac5).

<a id="symbol-a23a580d79a45ac5"></a>
#### `_score`

**ID:** `SYMBOL-a23a580d79a45ac5` · **Umístění:** `49–59` · **Role:** pomocná definice

Klíčové vstupy `period_days`, `hypo_days`, volitelně `measured_days` a TIR (výchozí 75,0 %). Zavolá [`_calc_gbite_wellness`](../backend/report-wellness.md#symbol-b4f8285d8f46952b) jen s CGM složkami: události z `_hypo`, údaje prstenu `None`, `cgm_readings` 1000 a `oura_state` `not_used`; `measured_days` předá jen, když není `None`; další argumenty doplní. Podle výskytu jména ve zdroji ho používá 10 z 11 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 8, 9, 11).

<a id="symbol-4a19e1a01ad6859d"></a>
#### `_render`

**ID:** `SYMBOL-4a19e1a01ad6859d` · **Umístění:** `62–80` · **Role:** pomocná definice

Vstup: wellness objekt a období (výchozí 30). Sestaví [`ReportDataResponse`](../backend/report-wearable-schema.md#symbol-b00f6356750c0f8a) s pevnými CGM daty (TIR 75 %, TBR 1 %, TAR 24 %, 1000 čtení, průměr 6,5 mmol/l, senzor aktivní 60 %), prázdnými daty inzulinu, kvalitou za období a profilem s cílem 3,9–10,0 mmol/l; vrátí HTML z [`_build_html`](../backend/report-skladani.md#symbol-cf64a715546183f0) s locale `cs`. Čas je skutečný UTC. Podle výskytu jména ve zdroji ho používá 5 z 11 případů modulu (č. 5, 7, 8, 9, 11).

<a id="symbol-ff824f3e9690ff25"></a>
#### `_stary_vypocet`

**ID:** `SYMBOL-ff824f3e9690ff25` · **Umístění:** `173–182` · **Role:** pomocná definice

Kopie starého výpočtu (docstring: přesná kopie kódu před 23. 9. 2026). Z událostí sebere různé dny (`start_date_local`, jinak prvních 10 znaků `start`); dny bez hypo = max(0, období − počet dnů); podíl = dny bez hypo / období, při nulovém období 0,5. Vrátí obojí. Podle výskytu jména ve zdroji ho používá 1 z 11 případů modulu (č. 6).

## Modul 4: `alarm_default_on_and_dnd_test.dart`

**Zdroj:** `mobile/test/core/services/alarm_default_on_and_dnd_test.dart`

Mobilní modul (první tester, 31. 8. 2026) hlídá dvě díry podle komentáře `main`: výchozí vypnutý monitoring na pozadí a chybějící obejití režimu Nerušit. Testuje rozhodnutí o monitoringu [`hasEnabledDecision`](../mobile/cgm-monitoring-rizeni.md#symbol-c3827f9999f09b82), [`isEnabledIn`](../mobile/cgm-monitoring-rizeni.md#symbol-13b30d17b54217cc), [`isMonitoringOn`](../mobile/cgm-monitoring-rizeni.md#symbol-3bd67b62ba110e13), [`shouldEnableByDefault`](../mobile/cgm-monitoring-rizeni.md#symbol-01b1eaf897bfba0f) a [`enableByDefaultIfUndecided`](../mobile/cgm-monitoring-rizeni.md#symbol-385ba0e991db132c), nasazení pojistky [`armWatchdogOnDelivery`](../mobile/monitor-watchdog.md#symbol-a693a1d622c668cd) s [`BackgroundMonitorWatchdog.armedFor`](../mobile/monitor-watchdog.md#symbol-6c4abbbe8dee8589) a volbu kanálu hypo alarmu [`resolveLowChannelId`](../mobile/alarm-dnd.md#symbol-b6921e6a63053a6c), [`wantsBypass`](../mobile/alarm-dnd.md#symbol-3c3ba009996aa537), [`lowAlarmChannelId`](../mobile/alarm-dnd.md#symbol-faefbff1e0e4e869), [`isLowAlarmChannel`](../mobile/alarm-dnd.md#symbol-5f7f9b7754bdff27), [`setEnabled`](../mobile/alarm-dnd.md#symbol-825ab30f7897ef8a) a [`refresh`](../mobile/alarm-dnd.md#symbol-297c35e73fc44c9f). Nativní stranu nahrazují třídy `_FakeDndPlatform` a `_ThrowingDndPlatform` (rozhraní [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4)), plánovač notifikací třída `_FakeGateway` (rozhraní [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db)). `SharedPreferences` jsou v paměti (`setMockInitialValues`). Žádný případ nezobrazuje notifikaci ani nevolá Android.

### Dohledatelné test cases

<a id="symbol-5a4541bbb263f3b0"></a>
#### 1. Čerstvá instalace má monitoring zapnutý

**ID:** `SYMBOL-5a4541bbb263f3b0` · **Volání:** ř. 38 · **Callback:** `38–55` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `čerstvá instalace: monitoring MÁ být zapnutý`

**Příprava:** Prázdné `SharedPreferences` přes `prefsWith`.

**Požadovaný assert contract:** [`hasEnabledDecision`](../mobile/cgm-monitoring-rizeni.md#symbol-c3827f9999f09b82) je `false`, [`isEnabledIn`](../mobile/cgm-monitoring-rizeni.md#symbol-13b30d17b54217cc) `true` a [`shouldEnableByDefault`](../mobile/cgm-monitoring-rizeni.md#symbol-01b1eaf897bfba0f) s `hasSession: true` `true`.

**Meze:** Jen rozhodovací funkce; služba se nespouští. Vazba: bez CALC karty (výchozí stav monitoringu na pozadí; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-2b264c4c69531bd3"></a>
#### 2. Uživatelem vypnutý monitoring se nezapne

**ID:** `SYMBOL-2b264c4c69531bd3` · **Volání:** ř. 57 · **Callback:** `59–76` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `⛔ uživatel monitoring VYPNUL → zapnuté se to nesmí vrátit (ani po restartu, ani po přihlášení)`

**Příprava:** `SharedPreferences` s `bgcgm_enabled: false`.

**Požadovaný assert contract:** `hasEnabledDecision` je `true`, `isEnabledIn` a [`isMonitoringOn`](../mobile/cgm-monitoring-rizeni.md#symbol-3bd67b62ba110e13) `false`, `shouldEnableByDefault` se session `false`; [`enableByDefaultIfUndecided`](../mobile/cgm-monitoring-rizeni.md#symbol-385ba0e991db132c) vrátí `false` a po `reload` je `bgcgm_enabled` stále `false`.

**Meze:** Název zmiňuje restart a přihlášení; test je nesimuluje, volá jen funkce. Vazba: bez CALC karty (výchozí stav monitoringu na pozadí; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-94e090ce7720593a"></a>
#### 3. Zapnutý monitoring běží dál

**ID:** `SYMBOL-94e090ce7720593a` · **Volání:** ř. 78 · **Callback:** `78–88` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `uživatel monitoring ZAPNUL → běží dál`

**Příprava:** `SharedPreferences` s `bgcgm_enabled: true`.

**Požadovaný assert contract:** `isEnabledIn` a `isMonitoringOn` jsou `true`, `shouldEnableByDefault` se session `false`.

**Meze:** Jen rozhodovací funkce. Vazba: bez CALC karty (výchozí stav monitoringu na pozadí; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-cf3e230a79057783"></a>
#### 4. Bez session se služba nerozběhne

**ID:** `SYMBOL-cf3e230a79057783` · **Volání:** ř. 90 · **Callback:** `93–111` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `bez session se služba NEROZBĚHNE (jinak by na přihlašovací obrazovce hlásila chyby a spustila planý poplach pojistky)`

**Příprava:** Prázdné `SharedPreferences`.

**Požadovaný assert contract:** `shouldEnableByDefault` s `hasSession: false` je `false`; `enableByDefaultIfUndecided` vrátí `false` a po `reload` klíč `bgcgm_enabled` neexistuje.

**Meze:** Komentář: v testu není zabezpečené úložiště, token se nenačte; chování s tokenem test nepokrývá. Vazba: bez CALC karty (výchozí stav monitoringu na pozadí; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-7fec325e60575321"></a>
#### 5. Runtime brány čtou skutečný stav, ne přání

**ID:** `SYMBOL-7fec325e60575321` · **Volání:** ř. 113 · **Callback:** `116–121` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `runtime brány čtou SKUTEČNOST, ne přání — nerozhodnuto ⇒ vypnuto (jinak by službu nahodil boot receiver ještě před přihlášením)`

**Příprava:** Prázdné `SharedPreferences`.

**Požadovaný assert contract:** `isEnabledIn` je `true` (komentář „přání“) a `isMonitoringOn` `false` (komentář „skutečnost“).

**Meze:** Boot receiver ze jména testu se nespouští. Vazba: bez CALC karty (výchozí stav monitoringu na pozadí; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-bee5b0cc7830a4dc"></a>
#### 6. Pojistka se nenasadí, dokud monitoring neběží

**ID:** `SYMBOL-bee5b0cc7830a4dc` · **Volání:** ř. 123 · **Callback:** `125–140` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `pojistka mrtvého muže se nenasadí, dokud monitoring reálně neběží (žádný planý poplach na čerstvé instalaci)`

**Příprava:** Prázdné `SharedPreferences` a `_FakeGateway`. [`armWatchdogOnDelivery`](../mobile/monitor-watchdog.md#symbol-a693a1d622c668cd) s jedním doručeným bodem 5,0 (2026-08-31T02:15:00Z) a `now` 31. 8. 2026 2:15.

**Požadovaný assert contract:** `scheduleCalls == 0` a [`BackgroundMonitorWatchdog.armedFor`](../mobile/monitor-watchdog.md#symbol-6c4abbbe8dee8589) vrátí `null`.

**Meze:** Čas `now` je bez zóny; plánovač je na oko. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-6bbef3ace91f514c"></a>
#### 7. Zapnutý monitoring pojistku nasadí

**ID:** `SYMBOL-6bbef3ace91f514c` · **Volání:** ř. 142 · **Callback:** `142–156` · **Skupina:** [`main.@group:1`](#symbol-ffa2a86a024b067a) · **Původní název:** `zapnutý monitoring pojistku nasadí (regrese)`

**Příprava:** `bgcgm_enabled: true`, `_FakeGateway` a týž bod a čas jako případ 6.

**Požadovaný assert contract:** `scheduleCalls == 1`.

**Meze:** Termín naplánování se nekontroluje. Vazba: [CALC-MONITOR-WATCHDOG](../../technika/monitor-watchdog.md).

<a id="symbol-7009d86d75e333e9"></a>
#### 8. Zapnuto a připravený bypass dá bypass kanál

**ID:** `SYMBOL-7009d86d75e333e9` · **Volání:** ř. 161 · **Callback:** `162–167` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `zapnuto + kanál prokazatelně bypassuje → použije se bypass kanál`

**Příprava:** Bez prefs.

**Požadovaný assert contract:** [`resolveLowChannelId`](../mobile/alarm-dnd.md#symbol-b6921e6a63053a6c) s `wanted: true`, `bypassReady: true` vrátí `bypassLowChannelId`.

**Meze:** Hodnoty ID kanálů test nepíše. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-abe7403322982fe2"></a>
#### 9. Zapnuto bez bypassu dá původní kanál

**ID:** `SYMBOL-abe7403322982fe2` · **Volání:** ř. 169 · **Callback:** `171–176` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `zapnuto, ale kanál bypass NEMÁ → původní kanál (alarm se pořád zobrazí, jen Nerušit nepřebije)`

**Příprava:** Bez prefs.

**Požadovaný assert contract:** `wanted: true`, `bypassReady: false` vrátí `legacyLowChannelId`.

**Meze:** Jen volba ID. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-a6a2376340515c35"></a>
#### 10. Vypnuto dá původní kanál i s bypassem

**ID:** `SYMBOL-a6a2376340515c35` · **Volání:** ř. 178 · **Callback:** `178–183` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `vypnuto → původní kanál, i když bypass kanál existuje`

**Příprava:** Bez prefs.

**Požadovaný assert contract:** `wanted: false`, `bypassReady: true` vrátí `legacyLowChannelId`.

**Meze:** Jen volba ID. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-7d11867a6703d8e9"></a>
#### 11. Výchozí stav přepínače je zapnuto

**ID:** `SYMBOL-7d11867a6703d8e9` · **Volání:** ř. 185 · **Callback:** `185–188` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `výchozí stav přepínače je ZAPNUTO`

**Příprava:** Prázdné `SharedPreferences`.

**Požadovaný assert contract:** [`wantsBypass`](../mobile/alarm-dnd.md#symbol-3c3ba009996aa537) vrátí `true`.

**Meze:** Jen výchozí hodnota. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-a8e51144f2cf705d"></a>
#### 12. Background isolate čte kanál z prefs a nesmysl odmítne

**ID:** `SYMBOL-a8e51144f2cf705d` · **Volání:** ř. 190 · **Callback:** `191–224` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `background isolate čte kanál z prefs; nesmysl ⇒ původní kanál`

**Příprava:** Čtyři různé `SharedPreferences` pro [`lowAlarmChannelId`](../mobile/alarm-dnd.md#symbol-faefbff1e0e4e869): bypass kanál s přáním `true`, bypass kanál s přáním `false`, neznámé ID `"nesmysl"` a prázdné prefs.

**Požadovaný assert contract:** První vrátí `bypassLowChannelId`, ostatní tři `legacyLowChannelId`.

**Meze:** Isolate se nespouští; volá se statická funkce. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-63fd33c89bcf75b7"></a>
#### 13. Nerušit smí přebít jen kanál hypoglykémie

**ID:** `SYMBOL-63fd33c89bcf75b7` · **Volání:** ř. 226 · **Callback:** `228–251` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `⛔ Nerušit smí přebít VÝHRADNĚ hypoglykémie — nic jiného (připomínka dávky ve tři ráno je obtěžování)`

**Příprava:** Bez prefs. Seznam 10 ID kanálů: `insulin_dose_reminder`, `insulin_low`, `appointment_reminder`, `supply_low`, `pizza_effect_reminder`, `cgm_alarm_high`, `cgm_signal_lost`, `hypo_prediction_alert`, `proactive_gentle` a `legacyLowChannelId`.

**Požadovaný assert contract:** `dndBypassChannels` je přesně `{bypassLowChannelId}` a žádné ID ze seznamu v něm není.

**Meze:** Jiná ID kanálů seznam nepokrývá; první aserce je ale přesná rovnost množiny. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-43e245722bd24f05"></a>
#### 14. Varování hypo rizika nejde na tichý kanál trvalé notifikace

**ID:** `SYMBOL-43e245722bd24f05` · **Volání:** ř. 253 · **Callback:** `255–269` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `⛔ varování „hypo riziko" NESMÍ chodit na tichý kanál trvalé notifikace (2026-09-01)`

**Příprava:** Bez prefs; konstanta `BackgroundCgmService.hypoRiskChannelId`.

**Požadovaný assert contract:** Není rovna `cgm_foreground` a je rovna `hypo_prediction_alert`.

**Meze:** Důležitost a zvuk kanálu (`Importance.high`) uvádí jen komentář; `createNotificationChannel` se nečetl. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-e7461cf0b621d3a5"></a>
#### 15. Hypo riziko nesmí přebíjet Nerušit

**ID:** `SYMBOL-e7461cf0b621d3a5` · **Volání:** ř. 271 · **Callback:** `273–289` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `⛔ ...ale hypo RIZIKO (predikce) taky nesmí přebíjet Nerušit — to smí jen NAMĚŘENÁ hypoglykémie`

**Příprava:** Bez prefs; `hypoRiskChannelId`.

**Požadovaný assert contract:** `dndBypassChannels` ho neobsahuje a [`isLowAlarmChannel`](../mobile/alarm-dnd.md#symbol-5f7f9b7754bdff27) pro něj vrátí `false`.

**Meze:** Důvod (falešně pozitivní predikce) je komentář. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-a41793aa0af6503e"></a>
#### 16. Kanál hypo alarmu se pozná pod oběma ID

**ID:** `SYMBOL-a41793aa0af6503e` · **Volání:** ř. 291 · **Callback:** `292–305` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `kanál hypo alarmu se pozná pod OBĚMA ID (jinak by ztratil hlasitost)`

**Příprava:** Bez prefs.

**Požadovaný assert contract:** `isLowAlarmChannel` vrátí `true` pro `legacyLowChannelId` i `bypassLowChannelId` a `false` pro `insulin_dose_reminder`.

**Meze:** Hlasitost ze jména testu se neověřuje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-5cd1d6224ee0f70d"></a>
#### 17. Přepínač funguje oběma směry

**ID:** `SYMBOL-5cd1d6224ee0f70d` · **Volání:** ř. 307 · **Callback:** `307–321` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `přepínač funguje OBĚMA směry`

**Příprava:** Prázdné prefs; `_FakeDndPlatform` s oprávněním.

**Požadovaný assert contract:** Třikrát [`setEnabled`](../mobile/alarm-dnd.md#symbol-825ab30f7897ef8a): `true` dá `active` a bypass kanál, `false` dá neaktivní stav a původní kanál, znovu `true` bypass kanál.

**Meze:** Nativní strana na oko. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-8f08a2d8a547d784"></a>
#### 18. Bez oprávnění se kanál nezakládá

**ID:** `SYMBOL-8f08a2d8a547d784` · **Volání:** ř. 323 · **Callback:** `325–345` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `⛔ bez oprávnění se kanál NEZAKLÁDÁ (vzniklý bez bypassu už by ho nikdy nezískal — vlastnosti kanálu jsou neměnné)`

**Příprava:** Prázdné prefs; `_FakeDndPlatform` bez oprávnění. [`refresh`](../mobile/alarm-dnd.md#symbol-297c35e73fc44c9f).

**Požadovaný assert contract:** `created` je `false`, `ensureCalls == 0`; stav má `policyGranted` a `channelReady` `false`, `needsPermission` `true` a původní kanál.

**Meze:** Nativní strážce `AlarmDndChannel.kt` zmiňuje jen komentář. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-ad806275d9c07baf"></a>
#### 19. Vypnutý přepínač kanál nezakládá

**ID:** `SYMBOL-ad806275d9c07baf` · **Volání:** ř. 347 · **Callback:** `347–355` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `vypnutý přepínač kanál nezakládá vůbec`

**Příprava:** Prefs s `alarm_bypass_dnd: false`; platforma s oprávněním; `refresh`.

**Požadovaný assert contract:** `ensureCalls == 0` a `created` je `false`.

**Meze:** Vrácený stav se nekontroluje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-fd43c736aae1ad97"></a>
#### 20. Výsledek se uloží do prefs pro background isolate

**ID:** `SYMBOL-fd43c736aae1ad97` · **Volání:** ř. 357 · **Callback:** `357–366` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `výsledek se ukládá do prefs pro background isolate`

**Příprava:** Prázdné prefs; `refresh` s platformou s oprávněním; `reload`.

**Požadovaný assert contract:** `alarm_low_channel_id` v prefs je `bypassLowChannelId`.

**Meze:** Jen jeden klíč. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

<a id="symbol-821da218d4d4b4fa"></a>
#### 21. Selhání nativní strany nevyhodí výjimku a nechá původní kanál

**ID:** `SYMBOL-821da218d4d4b4fa` · **Volání:** ř. 368 · **Callback:** `369–379` · **Skupina:** [`main.@group:2`](#symbol-fc78403e2d19cc1e) · **Původní název:** `selhání nativní strany nesmí vyhodit výjimku ani ztratit alarm`

**Příprava:** Prázdné prefs; `refresh` s `_ThrowingDndPlatform`.

**Požadovaný assert contract:** Volání doběhne, `channelReady` je `false` a kanál je `legacyLowChannelId`.

**Meze:** Zobrazení alarmu se neověřuje. Vazba: [CALC-ALARM-CHANNEL-AUDIBILITY](../../technika/alarm-dnd.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-f8476b6ddd0b3293"></a>
#### `main`

**ID:** `SYMBOL-f8476b6ddd0b3293` · **Umístění:** `9–381` · **Role:** registrační kořen

Lokální `void main()`. Dokumentační komentář (ř. 9–21) popisuje hlášení prvního testera z 31. 8. 2026: `bgcgm_enabled` bylo výchozí `false` a wizard službu nezapínal; chyběl `bypassDnd`. Inicializuje `TestWidgetsFlutterBinding`, registruje `setUp`, lokální `prefsWith` a dvě skupiny. Volajícím je testovací framework.

<a id="symbol-d58ff5375c8aa41e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d58ff5375c8aa41e` · **Volání:** ř. 25 · **Umístění:** `25–28` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences` a `resetStatic`.

<a id="symbol-c815830d5953a750"></a>
#### `main.prefsWith`

**ID:** `SYMBOL-c815830d5953a750` · **Umístění:** `30–34` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-f8476b6ddd0b3293)

Lokální asynchronní helper v `main`. Nastaví počáteční hodnoty `SharedPreferences`, zavolá `resetStatic` a vrátí instanci. Podle výskytu jména ve zdroji ho používá 14 z 21 případů modulu (č. 1, 2, 3, 4, 5, 6, 7, 11, 12, 17, 18, 19, 20, 21).

<a id="symbol-ffa2a86a024b067a"></a>
#### `main.@group:1`

**ID:** `SYMBOL-ffa2a86a024b067a` · **Volání:** ř. 37 · **Umístění:** `37–157` · **Role:** registrační kořen

Skupina „monitoring na pozadí — výchozí ZAPNUTO“ se sedmi případy.

<a id="symbol-fc78403e2d19cc1e"></a>
#### `main.@group:2`

**ID:** `SYMBOL-fc78403e2d19cc1e` · **Volání:** ř. 160 · **Umístění:** `160–380` · **Role:** registrační kořen

Skupina „hypo alarm × režim Nerušit“ se čtrnácti případy.

<a id="symbol-b9e5fbff3012559e"></a>
#### `_FakeDndPlatform`

**ID:** `SYMBOL-b9e5fbff3012559e` · **Umístění:** `383–407` · **Role:** třída na oko

Nativní strana Nerušit na oko (komentář: pamatuje si, zda by kanál doopravdy vznikl), implementuje [`AlarmDndPlatform`](../mobile/alarm-dnd.md#symbol-9469da4a09705bb4). Pole `granted`, `created` (výchozí `false`) a čítač `ensureCalls`. Podle výskytu jména ve zdroji ho používá 4 z 21 případů modulu (č. 17, 18, 19, 20).

<a id="symbol-94b3fccfc28dce91"></a>
#### `_FakeDndPlatform.new`

**ID:** `SYMBOL-94b3fccfc28dce91` · **Umístění:** `385` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-b9e5fbff3012559e)

Povinný pojmenovaný `granted`.

<a id="symbol-9c6fbd1a987d2d9f"></a>
#### `_FakeDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-9c6fbd1a987d2d9f` · **Umístění:** `391–392` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-b9e5fbff3012559e)

Vrátí `granted`.

<a id="symbol-2414960ba2db025f"></a>
#### `_FakeDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-2414960ba2db025f` · **Umístění:** `394–395` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-b9e5fbff3012559e)

Vrátí `true`.

<a id="symbol-48c1fcd606bcd9d3"></a>
#### `_FakeDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-48c1fcd606bcd9d3` · **Umístění:** `397–403` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-b9e5fbff3012559e)

Zvýší `ensureCalls`; s oprávněním nastaví `created` na `true`; vrátí `created`. Komentář: zrcadlí nativní `AlarmDndChannel.kt` (nečteno).

<a id="symbol-5d9a9dfd8e52653b"></a>
#### `_FakeDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-5d9a9dfd8e52653b` · **Umístění:** `405–406` · **Role:** člen třídy · **Vlastník:** [`_FakeDndPlatform`](#symbol-b9e5fbff3012559e)

Vrátí `created`.

<a id="symbol-d476856d215ae002"></a>
#### `_ThrowingDndPlatform`

**ID:** `SYMBOL-d476856d215ae002` · **Umístění:** `409–425` · **Role:** třída na oko

Nativní strana, která selže: implementuje `AlarmDndPlatform` a jeho čtyři metody vyhodí `StateError` (simulace). Podle výskytu jména ve zdroji ho používá 1 z 21 případů modulu (č. 21).

<a id="symbol-7976f6f1083ad73b"></a>
#### `_ThrowingDndPlatform.isPolicyAccessGranted`

**ID:** `SYMBOL-7976f6f1083ad73b` · **Umístění:** `410–412` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-d476856d215ae002)

Vyhodí `StateError`.

<a id="symbol-7918cb6c4811176a"></a>
#### `_ThrowingDndPlatform.openPolicyAccessSettings`

**ID:** `SYMBOL-7918cb6c4811176a` · **Umístění:** `414–416` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-d476856d215ae002)

Vyhodí `StateError`.

<a id="symbol-e308466280d63156"></a>
#### `_ThrowingDndPlatform.ensureBypassChannel`

**ID:** `SYMBOL-e308466280d63156` · **Umístění:** `418–420` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-d476856d215ae002)

Vyhodí `StateError`.

<a id="symbol-562ca93d4cc0204c"></a>
#### `_ThrowingDndPlatform.isBypassChannelReady`

**ID:** `SYMBOL-562ca93d4cc0204c` · **Umístění:** `422–424` · **Role:** člen třídy · **Vlastník:** [`_ThrowingDndPlatform`](#symbol-d476856d215ae002)

Vyhodí `StateError`.

<a id="symbol-11db383340e1a0dc"></a>
#### `_FakeGateway`

**ID:** `SYMBOL-11db383340e1a0dc` · **Umístění:** `427–452` · **Role:** třída na oko

Plánovač notifikací na oko, implementuje [`NotificationGateway`](../mobile/presne-budiky.md#symbol-d47b73df494c05db). Čítač `scheduleCalls` a mapa `scheduled` (ID → čas). Podle výskytu jména ve zdroji ho používá 2 z 21 případů modulu (č. 6, 7).

<a id="symbol-0dd50f7da5e4738c"></a>
#### `_FakeGateway.show`

**ID:** `SYMBOL-0dd50f7da5e4738c` · **Umístění:** `431–432` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-11db383340e1a0dc)

Nedělá nic.

<a id="symbol-9c7ad729eaaa7b19"></a>
#### `_FakeGateway.scheduleExact`

**ID:** `SYMBOL-9c7ad729eaaa7b19` · **Umístění:** `434–443` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-11db383340e1a0dc)

Zvýší `scheduleCalls`, uloží čas pod ID a vrátí `true`.

<a id="symbol-e9cae0001bc41150"></a>
#### `_FakeGateway.cancel`

**ID:** `SYMBOL-e9cae0001bc41150` · **Umístění:** `445–448` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-11db383340e1a0dc)

Odebere ID z `scheduled`.

<a id="symbol-e995ffef5ccd2467"></a>
#### `_FakeGateway.pendingAlarmIds`

**ID:** `SYMBOL-e995ffef5ccd2467` · **Umístění:** `450–451` · **Role:** člen třídy · **Vlastník:** [`_FakeGateway`](#symbol-11db383340e1a0dc)

Vrátí množinu klíčů `scheduled`.

## Modul 5: `alarm_prioritni_senzor_2026_09_25_test.dart`

**Zdroj:** `mobile/test/core/services/alarm_prioritni_senzor_2026_09_25_test.dart`

Mobilní modul (V1-A, 25. 9. 2026) skládá čisté rozhodovací funkce `BackgroundCgmService` v pořadí cyklu `_bgSyncCGM` podle komentáře souboru: ochrana stahování LLU [`guardLluFetch`](../mobile/cgm-alarm-adaptery.md#symbol-68367ed2bf1b699b), doplnění serveru [`shouldPullServerForAlarm`](../mobile/cgm-alarm-adaptery.md#symbol-cd1121ed93ff3d19) a [`serverReadingsUris`](../mobile/cgm-prenos-a-okna.md#symbol-00b81e146f511c79), výběr řady pro alarm [`selectAlarmSeries`](../mobile/cgm-alarm-adaptery.md#symbol-13a733f2d896300a), tichá hláška [`preferredFallbackNoticeAction`](../mobile/cgm-alarm-adaptery.md#symbol-5cc42c8acd6cbd1e) a [`preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212) a čerstvé řady predikce [`freshSeriesForPrediction`](../mobile/cgm-alarm-adaptery.md#symbol-622855c33f6ec0da) a [`predictionSeriesForAlarm`](../mobile/cgm-alarm-adaptery.md#symbol-29ff201f9e226a42). Dvě poslední skupiny přidávají režim bez nastavené priority (dva čerstvé senzory se hlídají oba) a rozhodnutí popředí [`ForegroundCgmAlarm.decide`](../mobile/librelinkup-sluzba.md#symbol-311fbd8c3153a30f). Vstupy jsou body mapy z helperu `bod` vůči pevnému `now` = 25. 9. 2026 3:00 UTC a preference [`CgmSourcePreference`](../mobile/priority-cgm.md#symbol-00cb4f71cd6b3151). Výběr vrací [`CgmAlarmSelection`](../mobile/priority-cgm.md#symbol-2d235734aa9cca6d); „low alarm“ znamená podle helperu `jeLowAlarm` nejnovější hodnotu pod `PrefKeys.defaultLowThreshold`. Alarm se nespouští ani nedoručuje; prahy stránka nehodnotí.

### Dohledatelné test cases

<a id="symbol-66ddf92df4c53130"></a>
#### 1. Noc s prioritou Dexcom: server dodá Dexcom 3,2 a alarm jde z Dexcomu

**ID:** `SYMBOL-66ddf92df4c53130` · **Volání:** ř. 72 · **Callback:** `74–108` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `⭐ NOC: priorita Dexcom, zamčený telefon, LLU vrací Libre 5,0, server má Dexcom 3,2 (4 min) ⇒ low alarm se sourceId dexcom_share`

**Příprava:** LLU dodá tři body Libre 5,0 (3, 2 a 1 min). [`shouldPullServerForAlarm`](../mobile/cgm-alarm-adaptery.md#symbol-cd1121ed93ff3d19) s `preferDexcom`. Server dodá Dexcom 3,2 (4 min) a tytéž tři body Libre; [`selectAlarmSeries`](../mobile/cgm-alarm-adaptery.md#symbol-13a733f2d896300a) nad oběma seznamy s `preferDexcom`.

**Požadovaný assert contract:** Doplnění serveru je `true`; výběr má `sourceId == "dexcom_share"`, nejnovější hodnotu 3,2 a `jeLowAlarm` `true`.

**Meze:** Síť se nevolá; seznam serveru skládá test. Vazba: [CALC-CGM-ALARM-SERVER-PULL](../../technika/cgm-alarm-adaptery.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-4579069c6d6ce182"></a>
#### 2. Serverový pull pro alarm bere okno 20 min, ne limit 3

**ID:** `SYMBOL-4579069c6d6ce182` · **Volání:** ř. 110 · **Callback:** `111–127` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `serverový pull pro alarm bere okno since = teď − 20 min, ne limit=3`

**Příprava:** [`serverReadingsUris`](../mobile/cgm-prenos-a-okna.md#symbol-00b81e146f511c79) pro `https://example.invalid` a `now`.

**Požadovaný assert contract:** První URI má cestu `/api/v1/glucose/readings/`, `since` rovné `now` − 20 min, `newest_first` `true` a `limit` jiný než `3`; poslední URI má `limit` `3`.

**Meze:** Počet URI test nekontroluje. Vazba: [CALC-CGM-ALARM-SERVER-PULL](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-eea9fb55437ea23f"></a>
#### 3. LLU funguje a server selže: Libre alarm dál funguje

**ID:** `SYMBOL-eea9fb55437ea23f` · **Volání:** ř. 129 · **Callback:** `129–140` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `varianta: LLU OK + server timeout ⇒ Libre alarmy dál fungují`

**Příprava:** `selectAlarmSeries` jen s Libre 3,4 (2 min) a 3,2 (1 min) a `preferDexcom`.

**Požadovaný assert contract:** `sourceId == "libre_linkup"`, nejnovější 3,2 a `jeLowAlarm` `true`.

**Meze:** Selhání serveru jen komentář; test ho nesimuluje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-e92ca9b188550fac"></a>
#### 4. Priorita Dexcom 5,5 a Libre 3,2: žádný low alarm

**ID:** `SYMBOL-e92ca9b188550fac` · **Volání:** ř. 142 · **Callback:** `144–163` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `⭐ VĚDOMÝ DŮSLEDEK K3-1 (DK2): priorita Dexcom, Dexcom 5,5 (2 min) + Libre 3,2 ⇒ ŽÁDNÝ low alarm`

**Příprava:** `selectAlarmSeries` s Libre 3,3 (2 min), Libre 3,2 (1 min) a Dexcom 5,5 (2 min), `preferDexcom`.

**Požadovaný assert contract:** `sourceId == "dexcom_share"`, nejnovější 5,5, `jeLowAlarm` `false` a každý bod `series` je ze zdroje `dexcom_share`.

**Meze:** Vědomý důsledek rozhodnutí majitele podle komentáře; stránka ho nehodnotí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-1c48dc2d9b26ac0a"></a>
#### 5. Jen Dexcom: alarm z Dexcomu

**ID:** `SYMBOL-1c48dc2d9b26ac0a` · **Volání:** ř. 165 · **Callback:** `165–173` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `Dexcom-only (bez LLU): server vrací jen Dexcom ⇒ alarm z Dexcomu`

**Příprava:** Dexcom 3,6 (5 min) a 3,1 (0 min), výchozí preference.

**Požadovaný assert contract:** `sourceId == "dexcom_share"` a `jeLowAlarm` `true`.

**Meze:** Bez LLU. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-016122d44253dc21"></a>
#### 6. Jen neznámý zdroj: vyhodnotí se nejnovější bod

**ID:** `SYMBOL-016122d44253dc21` · **Volání:** ř. 175 · **Callback:** `176–185` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `jen neznámý zdroj (legacy) ⇒ vyhodnotí se nejnovější bod jako dřív`

**Příprava:** Body se zdrojem `server` 3,5 (3 min) a 3,0 (1 min), `preferDexcom`.

**Požadovaný assert contract:** `sourceId` je `null`, nejnovější 3,0 a `jeLowAlarm` `true`.

**Meze:** Bránu `_legacy` zmiňuje jen důvod aserce. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-eb700c1939252e40"></a>
#### 7. Bod z budoucnosti nezablokuje alarm z LLU

**ID:** `SYMBOL-eb700c1939252e40` · **Volání:** ř. 187 · **Callback:** `189–209` · **Skupina:** [`main.@group:1`](#symbol-8a8bdff2923cf58b) · **Původní název:** `⭐ V1-REVIZE N1: serverový bod „z budoucnosti" (+60 min, chyba zóny) nesmí zablokovat alarm z LLU 3,2`

**Příprava:** Libre 3,4 (2 min), 3,2 (1 min) a 5,0 o 60 min v budoucnosti, výchozí preference.

**Požadovaný assert contract:** Nejnovější 3,2, `jeLowAlarm` `true` a žádný bod `series` není po `now`.

**Meze:** Bránu `isNewReadingTimestamp` zmiňuje jen komentář. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-dfa614ed7370a032"></a>
#### 8. Timeout LLU dá llu_timeout a server přinese alarm 3,2

**ID:** `SYMBOL-dfa614ed7370a032` · **Volání:** ř. 225 · **Callback:** `227–243` · **Skupina:** [`main.@group:2`](#symbol-85d330b06667a16a) · **Původní název:** `⭐ NOC: LLU hodí TimeoutException ⇒ llu_timeout ⇒ server ⇒ alarm 3,2 přijde`

**Příprava:** `spust` s fetch, který vyhodí `TimeoutException`; potom `selectAlarmSeries` s Dexcom 3,2 (4 min) a výchozí preferencí.

**Požadovaný assert contract:** Kód je `llu_timeout`, záznam `onException` je `["llu_timeout"]`; výběr má `jeLowAlarm` `true` a nejnovější 3,2.

**Meze:** Volání `fallbackToServer` popisuje jen komentář. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-47f2600e132406cf"></a>
#### 9. Nevalidní JSON z LLU dá llu_parse

**ID:** `SYMBOL-47f2600e132406cf` · **Volání:** ř. 245 · **Callback:** `245–252` · **Skupina:** [`main.@group:2`](#symbol-85d330b06667a16a) · **Původní název:** `⭐ LLU vrátí nevalidní JSON (<html>) ⇒ llu_parse`

**Příprava:** `spust` s fetch, který dekóduje text HTML chybové stránky 502.

**Požadovaný assert contract:** Kód `llu_parse` a záznam `["llu_parse"]`.

**Meze:** Jen klasifikace výjimky. Vazba: bez CALC karty (klasifikace výjimky stahování LLU; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-ecd1ed9f6b006549"></a>
#### 10. JSON jiného tvaru dá llu_parse

**ID:** `SYMBOL-ecd1ed9f6b006549` · **Volání:** ř. 254 · **Callback:** `255–262` · **Skupina:** [`main.@group:2`](#symbol-85d330b06667a16a) · **Původní název:** `LLU vrátí JSON jiného tvaru (TypeError při castu) ⇒ llu_parse`

**Příprava:** `spust` s fetch, který dekóduje `{"data": "nesmysl"}` a přetypuje `data` na mapu, takže vznikne chyba typu.

**Požadovaný assert contract:** Kód `llu_parse`.

**Meze:** Záznam `onException` se nekontroluje. Vazba: bez CALC karty (klasifikace výjimky stahování LLU; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-0d11fbf7c6080a42"></a>
#### 11. Chyba sítě dá llu_network

**ID:** `SYMBOL-0d11fbf7c6080a42` · **Volání:** ř. 264 · **Callback:** `264–273` · **Skupina:** [`main.@group:2`](#symbol-85d330b06667a16a) · **Původní název:** `síť (SocketException / ClientException) ⇒ llu_network`

**Příprava:** Dvakrát `spust`: fetch vyhodí `SocketException` a podruhé `http.ClientException`.

**Požadovaný assert contract:** Oba kódy jsou `llu_network`.

**Meze:** Záznam se nekontroluje. Vazba: bez CALC karty (klasifikace výjimky stahování LLU; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-cc011e7e7743a105"></a>
#### 12. Úspěch a běžný kód chyby projdou beze změny

**ID:** `SYMBOL-cc011e7e7743a105` · **Volání:** ř. 275 · **Callback:** `275–282` · **Skupina:** [`main.@group:2`](#symbol-85d330b06667a16a) · **Původní název:** `regrese: úspěch i běžný kód chyby projdou beze změny`

**Příprava:** `spust` s fetch vracejícím `null` a s fetch vracejícím `llu_http_400`.

**Požadovaný assert contract:** Kódy jsou `null` a `llu_http_400`; oba záznamy jsou prázdné.

**Meze:** Zápis kódu ve `fetchFromLlu` uvádí jen důvod aserce. Vazba: bez CALC karty (klasifikace výjimky stahování LLU; přijatá reference je odkázaná v úvodu modulu).

<a id="symbol-d53259f0e27610a5"></a>
#### 13. Kontrola testu: ze zamrzlých bodů by predikce vyšla

**ID:** `SYMBOL-d53259f0e27610a5` · **Volání:** ř. 312 · **Callback:** `312–319` · **Zmrazený rozsah (historie):** `312–318` · **Skupina:** [`main.@group:3`](#symbol-d63e5ea288eeb810) · **Původní název:** `kontrola testu: z TĚCH bodů by predikce „2,6, sněz ~5 g" vyšla`

**Příprava:** `predikce(zamrzle)`.

**Požadovaný assert contract:** Výsledek není `null`, titulek obsahuje `2,6` a `carbsGrams == 5`.

**Meze:** Komentář (Z5, 28. 10. 2026) uvádí jen formát desetinné čárky. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-8863fc0e0ed7cefe"></a>
#### 14. Senzor zamrzlý v 1:00 ve 3:00 nedá predikci

**ID:** `SYMBOL-8863fc0e0ed7cefe` · **Volání:** ř. 321 · **Callback:** `323–331` · **Zmrazený rozsah (historie):** `322–330` · **Skupina:** [`main.@group:3`](#symbol-d63e5ea288eeb810) · **Původní název:** `⭐ NOC: senzor zamrzl v 1:00, čas 3:00 ⇒ ŽÁDNÁ predikce „hrozí hypo 2,6, sněz 5 g"`

**Příprava:** [`freshSeriesForPrediction`](../mobile/cgm-alarm-adaptery.md#symbol-622855c33f6ec0da) nad `zamrzle` s `now` 3:00 a `maxAge` `PrefKeys.defaultSignalLossMinutes`.

**Požadovaný assert contract:** Výsledná řada je prázdná.

**Meze:** Hodnotu `defaultSignalLossMinutes` test nepíše. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-04833c721aa9e88d"></a>
#### 15. Tytéž body čerstvé dají predikci jako dřív

**ID:** `SYMBOL-04833c721aa9e88d` · **Volání:** ř. 333 · **Callback:** `333–349` · **Zmrazený rozsah (historie):** `332–348` · **Skupina:** [`main.@group:3`](#symbol-d63e5ea288eeb810) · **Původní název:** `regrese: tytéž body čerstvé (0–20 min) ⇒ predikce jako dřív`

**Příprava:** Body `zamrzle` posunuté o 2 h (stáří 0–20 min); `freshSeriesForPrediction` se `defaultSignalLossMinutes`.

**Požadovaný assert contract:** Řada má 4 body a `predikce` z ní není `null`.

**Meze:** Důvod aserce uvádí práh 15 min; hodnota konstanty se v testu nepíše. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-81c9ebc8d9650608"></a>
#### 16. Jen dva čerstvé body: predikce mlčí

**ID:** `SYMBOL-81c9ebc8d9650608` · **Volání:** ř. 351 · **Callback:** `351–365` · **Zmrazený rozsah (historie):** `350–364` · **Skupina:** [`main.@group:3`](#symbol-d63e5ea288eeb810) · **Původní název:** `jen 2 čerstvé body ⇒ mlčí („nevím")`

**Příprava:** Dexcom 4,4 (teď) a 4,7 (5 min), `maxAge` 15 min.

**Požadovaný assert contract:** Řada je prázdná.

**Meze:** Jen dva body. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-c1c49c62b5a3e889"></a>
#### 17. Míchání Libre a Dexcom nedá trend

**ID:** `SYMBOL-c1c49c62b5a3e889` · **Volání:** ř. 367 · **Callback:** `368–388` · **Zmrazený rozsah (historie):** `367–387` · **Skupina:** [`main.@group:3`](#symbol-d63e5ea288eeb810) · **Původní název:** `míchání Libre + Dexcom nedá trend — predikce bere jen vybraný zdroj`

**Příprava:** `selectAlarmSeries` s Libre 6,0 (3 min), Dexcom 5,0 (5 min), Libre 6,0 (2 min), Dexcom 4,4 (0 min), Libre 6,1 (1 min) a `preferDexcom`; potom `freshSeriesForPrediction` nad `sel.series` s `maxAge` 15 min.

**Požadovaný assert contract:** Každý bod `sel.series` je Dexcom a čerstvá řada je prázdná.

**Meze:** Důvod (Dexcom má jen 2 body) je v textu aserce. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md), [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-ac4a5c98a4cfb28b"></a>
#### 18. Dexcom 16 min bez dat: alarm z Libre, jedna tichá hláška a návrat

**ID:** `SYMBOL-ac4a5c98a4cfb28b` · **Volání:** ř. 393 · **Callback:** `396–465` · **Zmrazený rozsah (historie):** `395–464` · **Skupina:** [`main.@group:4`](#symbol-39808bc5694ecac2) · **Původní název:** `⭐ NOC: Dexcom 16 min bez dat + Libre 3,2 ⇒ low alarm z Libre + 1× tichá hláška; další cyklus bez opakování; Dexcom zpět ⇒ alarmy z Dexcomu`

**Příprava:** Tři cykly s `preferDexcom`. Cyklus 1 (3:00): Libre 3,4 a 3,2 a Dexcom 5,8 starý 16 min. Cyklus 2 (3:05): Libre 3,1 a týž Dexcom. Cyklus 3 (3:10): Libre 3,0 a Dexcom 4,6. Tichou hlášku řídí [`preferredFallbackNoticeAction`](../mobile/cgm-alarm-adaptery.md#symbol-5cc42c8acd6cbd1e) s příznakem `shown` a `maxAgeMinutes` `defaultSignalLossMinutes`.

**Požadovaný assert contract:** Cyklus 1: doplnění serveru `true`, zdroj `libre_linkup`, `jeLowAlarm` `true`, `fellBack` `true` a akce `show`. Cyklus 2: zdroj `libre_linkup` a akce `none`. Cyklus 3: zdroj `dexcom_share`, nejnovější 4,6, `jeLowAlarm` `false` a akce `reset`.

**Meze:** Příznak `shown` je místní proměnná testu, ne prefs. Body cyklů 2 a 3 jsou v minutách vůči pevnému `now`. Vazba: [CALC-CGM-ALARM-SERVER-PULL](../../technika/cgm-alarm-adaptery.md), [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-1b230863f4c60a00"></a>
#### 19. Mlčící prioritní Libre vyvolá doplnění serveru

**ID:** `SYMBOL-1b230863f4c60a00` · **Volání:** ř. 467 · **Callback:** `467–484` · **Zmrazený rozsah (historie):** `466–483` · **Skupina:** [`main.@group:4`](#symbol-39808bc5694ecac2) · **Původní název:** `prioritní Libre mlčí ⇒ pozadí stáhne server (Dexcom); živý ⇒ ne`

**Příprava:** `shouldPullServerForAlarm` s `preferLibre` a jedním bodem Libre 6,0 starým 16 min, potom 1 min.

**Požadovaný assert contract:** Poprvé `true`, podruhé `false`.

**Meze:** Jen rozhodnutí o pullu. Vazba: [CALC-CGM-ALARM-SERVER-PULL](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-b8b4c9d13e252bac"></a>
#### 20. Režim „nejnovější“ hlášku nikdy neukáže

**ID:** `SYMBOL-b8b4c9d13e252bac` · **Volání:** ř. 486 · **Callback:** `486–502` · **Zmrazený rozsah (historie):** `485–501` · **Skupina:** [`main.@group:4`](#symbol-39808bc5694ecac2) · **Původní název:** `režim „nejnovější" hlášku nikdy neukáže`

**Příprava:** Výběr z Libre 3,2 (1 min) a Dexcom 5,0 (30 min) s výchozí preferencí; akce s `alreadyShown: false`.

**Požadovaný assert contract:** Akce je `none`.

**Meze:** Jeden vstup. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-bb40cde9b6be13d9"></a>
#### 21. Text tiché hlášky

**ID:** `SYMBOL-bb40cde9b6be13d9` · **Volání:** ř. 504 · **Callback:** `504–512` · **Zmrazený rozsah (historie):** `503–511` · **Skupina:** [`main.@group:4`](#symbol-39808bc5694ecac2) · **Původní název:** `text hlášky: kdo neměří, podle čeho hlídám, GlucoBite je doplněk`

**Příprava:** [`preferredFallbackNotice`](../mobile/cgm-alarm-adaptery.md#symbol-8e8b801e7e452212) se jmény `Dexcom` (preferovaný) a `Libre` (aktivní).

**Požadovaný assert contract:** Titulek `Dexcom neměří 15 min — hlídám podle Libre`; tělo obsahuje `doplněk` a `vrátím`.

**Meze:** Celé tělo hlášky se nekontroluje. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-871e7b785aec5ff2"></a>
#### 22. ID tiché hlášky se nekryje s alarmem

**ID:** `SYMBOL-871e7b785aec5ff2` · **Volání:** ř. 514 · **Callback:** `514–520` · **Zmrazený rozsah (historie):** `513–519` · **Skupina:** [`main.@group:4`](#symbol-39808bc5694ecac2) · **Původní název:** `ID tiché hlášky se nekryje s žádným alarmem`

**Příprava:** Konstantní množina 14 ID alarmů `{1, 2, 3, 4, 5, 6, 7, 11, 21, 22, 31, 33, 41, 43}`.

**Požadovaný assert contract:** Neobsahuje `preferredFallbackNoticeId`.

**Meze:** Úplnost množiny vůči aplikaci test nedokládá. Vazba: [CALC-CGM-PREFERRED-FALLBACK-NOTICE](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-e7b942279063d593"></a>
#### 23. Kontrola testu: jediný výběr by hypo z Dexcomu neviděl

**ID:** `SYMBOL-e7b942279063d593` · **Volání:** ř. 534 · **Callback:** `536–551` · **Zmrazený rozsah (historie):** `535–550` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `kontrola testu: jediný výběr (chování V1-A/K2-1) by hypo z Dexcomu neviděl`

**Příprava:** Libre 5,0 (3, 2 a 1 min) a Dexcom 3,2 (4 min), výchozí preference.

**Požadovaný assert contract:** `sourceId == "libre_linkup"` a `jeLowAlarm` `false`.

**Meze:** Dokládá podle komentáře, že případ 24 umí selhat. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-8300f3907e86b9d4"></a>
#### 24. Bez priority: Libre 5,0 a Dexcom 3,2 dají low alarm z Dexcomu

**ID:** `SYMBOL-8300f3907e86b9d4` · **Volání:** ř. 553 · **Callback:** `555–600` · **Zmrazený rozsah (historie):** `554–599` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `⭐ NOC: režim nejnovější, Libre 5,0 (1 min) + Dexcom 3,2 (4 min) ⇒ low alarm z Dexcomu PŘIJDE`

**Příprava:** Libre 5,0 (3, 2, 1 min), Dexcom 3,7 (9 min) a 3,2 (4 min), výchozí preference. Low cíle dává `lowTargets`.

**Požadovaný assert contract:** `evaluatesAll` `true`; čerstvé zdroje jsou `libre_linkup` a `dexcom_share`; právě jeden low cíl, z `dexcom_share`, s nejnovější 3,2 a řadou jen z Dexcomu; cíle alarmu mají oba zdroje a poslední je Dexcom; akce tiché hlášky je `none`.

**Meze:** Pořadí cílů a přepis hlášek se stejným ID vysvětluje jen komentář. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-0dffe4501f8f6a3f"></a>
#### 25. Trend každého zdroje jen z jeho řady

**ID:** `SYMBOL-0dffe4501f8f6a3f` · **Volání:** ř. 602 · **Callback:** `602–619` · **Zmrazený rozsah (historie):** `601–618` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `trend každého zdroje se počítá jen z jeho řady (nikdy smíchaný)`

**Příprava:** Libre 6,0 (3, 2, 1 min) a Dexcom 4,4, 3,8 a 3,2 (10, 5 a 0 min), výchozí preference.

**Požadovaný assert contract:** Pro každý cíl alarmu má řada jediný zdroj.

**Meze:** Hodnota trendu se nepočítá. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-940ba2148406e2f9"></a>
#### 26. Bez priority a jen Libre 3,2: alarm z Libre

**ID:** `SYMBOL-940ba2148406e2f9` · **Volání:** ř. 621 · **Callback:** `622–632` · **Zmrazený rozsah (historie):** `621–631` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `režim nejnovější + jen Libre 3,2 ⇒ alarm z Libre (DK2, beze změny)`

**Příprava:** Libre 3,4 (2 min) a 3,2 (1 min), výchozí preference.

**Požadovaný assert contract:** `evaluatesAll` `false`, jediný cíl `libre_linkup` a jediný low cíl.

**Meze:** Jen jeden zdroj. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-66dbbb59be084b09"></a>
#### 27. Dexcom 16 min starý: čerstvý je jen Libre

**ID:** `SYMBOL-66dbbb59be084b09` · **Volání:** ř. 634 · **Callback:** `636–644` · **Zmrazený rozsah (historie):** `635–643` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `režim nejnovější, Dexcom 3,2 je 16 min starý ⇒ čerstvý je jen Libre ⇒ jen Libre (starý bod neřídí alarm)`

**Příprava:** Libre 5,0 (1 min) a Dexcom 3,2 (16 min), výchozí preference.

**Požadovaný assert contract:** `evaluatesAll` `false` a jediný cíl `libre_linkup`.

**Meze:** Hranice stáří se neladí. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-654d41f3fa496197"></a>
#### 28. Priorita Dexcom: žádný low alarm z Libre

**ID:** `SYMBOL-654d41f3fa496197` · **Volání:** ř. 646 · **Callback:** `648–663` · **Zmrazený rozsah (historie):** `647–662` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `⭐ K3-1 beze změny: priorita Dexcom + Libre 3,2 + Dexcom 5,5 ⇒ ŽÁDNÝ low alarm`

**Příprava:** Libre 3,3 a 3,2, Dexcom 5,5 (2 min), `preferDexcom`.

**Požadovaný assert contract:** `evaluatesAll` `false`, jediný cíl `dexcom_share` a žádný low cíl.

**Meze:** Vědomý důsledek podle komentáře; nehodnoceno. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-c1458934d5716dad"></a>
#### 29. Predikce v režimu „oba“ nemíchá senzory

**ID:** `SYMBOL-c1458934d5716dad` · **Volání:** ř. 665 · **Callback:** `665–691` · **Zmrazený rozsah (historie):** `664–690` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `predikce v režimu „oba" nemíchá senzory — každá řada z jednoho`

**Příprava:** Střídavě Libre 6,0, 6,0, 6,1 (3, 2, 1 min) a Dexcom 5,0, 4,7, 4,4 (10, 5, 0 min), výchozí preference; [`predictionSeriesForAlarm`](../mobile/cgm-alarm-adaptery.md#symbol-29ff201f9e226a42) s `defaultSignalLossMinutes`.

**Požadovaný assert contract:** Dvě řady; každá z jediného zdroje se třemi body; řada Dexcomu má hodnoty `[4.4, 4.7, 5.0]`.

**Meze:** Výpočet predikce se nevolá. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-2bb5aaff7cb4e6b8"></a>
#### 30. S prioritou je predikce jediná řada prioritního

**ID:** `SYMBOL-2bb5aaff7cb4e6b8` · **Volání:** ř. 693 · **Callback:** `693–713` · **Zmrazený rozsah (historie):** `692–712` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `predikce s nastavenou prioritou = jediná řada prioritního (V1-A)`

**Příprava:** Tytéž body jako případ 29 s `preferDexcom`.

**Požadovaný assert contract:** Jediná řada a každý její bod je Dexcom.

**Meze:** Délka řady se nekontroluje. Vazba: [CALC-CGM-PREDICTION-FRESH-SERIES](../../technika/cgm-alarm-adaptery.md).

<a id="symbol-adfa12d4f2579a0b"></a>
#### 31. Popředí bez priority: poller Dexcomu alarmuje s trendem jen z Dexcomu

**ID:** `SYMBOL-adfa12d4f2579a0b` · **Volání:** ř. 715 · **Callback:** `717–767` · **Zmrazený rozsah (historie):** `716–766` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `⭐ popředí: režim nejnovější, poller Dexcomu dostane 3,2 (4 min), v DB je novější Libre 5,0 ⇒ Dexcom ALARMUJE, trend jen z Dexcomu`

**Příprava:** Řádky DB Libre 5,0 (3, 2, 1 min) a Dexcom 3,8 (9 min). [`ForegroundCgmAlarm.decide`](../mobile/librelinkup-sluzba.md#symbol-311fbd8c3153a30f) pro poller `dexcom_share` s hodnotou 3,2 (4 min) a pro poller `libre_linkup` s hodnotou 5,0 (1 min).

**Požadovaný assert contract:** Rozhodnutí Dexcomu má `drives` `true` a `trend` rovný [`ForegroundCgmAlarm.trendFromSeries`](../mobile/librelinkup-sluzba.md#symbol-38eb09fa43f8b8fe) z řady Dexcom 3,2 a 3,8; rozhodnutí Libre má `drives` `true`.

**Meze:** Platí kód: hlavička souboru (ř. 11–15) tvrdí, že každý test simuluje jen cyklus na pozadí; tento případ volá rozhodnutí popředí (FIND-D3-1361). Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-ed089b1e41e175ac"></a>
#### 32. Popředí s prioritou Dexcom: Libre poller nealarmuje

**ID:** `SYMBOL-ed089b1e41e175ac` · **Volání:** ř. 769 · **Callback:** `770–787` · **Zmrazený rozsah (historie):** `769–786` · **Skupina:** [`main.@group:5`](#symbol-70e42e9a0e805d60) · **Původní název:** `popředí s prioritou Dexcom: Libre poller 3,2 dál NEalarmuje (DK2)`

**Příprava:** `ForegroundCgmAlarm.decide` pro poller `libre_linkup` s hodnotou 3,2 (1 min), řádkem Dexcom 5,5 (2 min) a `preferDexcom`.

**Požadovaný assert contract:** `drives` je `false`.

**Meze:** Platí kód: i tento případ je cesta popředí, ne cyklus na pozadí z hlavičky (FIND-D3-1361). Vazba: [CALC-ALARM](../../medicina/alarmy.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-2ed016c3682b932b"></a>
#### `bod`

**ID:** `SYMBOL-2ed016c3682b932b` · **Umístění:** `55–64` · **Role:** pomocná definice

Dokumentační komentář: bod ve tvaru, v jakém ho `_bgSyncCGM` drží v `readings`. Vstupy zdroj, hodnota (mmol/l) a stáří v minutách vůči modulovému `now` (záporné = budoucnost). Vrátí mapu s `value`, časem ISO 8601, `source` a idempotenčním klíčem ze zdroje a sekund. Podle výskytu jména ve zdroji ho používá 19 z 32 případů modulu (č. 1, 3, 4, 5, 6, 7, 8, 17, 18, 19, 20, 23, 24, 25, 26, 27, 28, 29, 30).

<a id="symbol-91b0d8b988d6918a"></a>
#### `jeLowAlarm`

**ID:** `SYMBOL-91b0d8b988d6918a` · **Umístění:** `66–67` · **Role:** pomocná definice

Pro výběr [`CgmAlarmSelection`](../mobile/priority-cgm.md#symbol-2d235734aa9cca6d) vrátí `true`, když nejnovější bod existuje a jeho hodnota je pod `PrefKeys.defaultLowThreshold`. Podle výskytu jména ve zdroji ho používá 9 z 32 případů modulu (č. 1, 3, 4, 5, 6, 7, 8, 18, 23); dále helper [`main.@group:5.lowTargets`](#symbol-71687aa444f1ac4b).

<a id="symbol-2c659662ff0374cd"></a>
#### `main`

**ID:** `SYMBOL-2c659662ff0374cd` · **Umístění:** `69–789` · **Zmrazený rozsah (historie):** `69–788` · **Role:** registrační kořen

Lokální `void main()`. Registruje pět skupin; nemá `setUp`. Konstanty modulu (`libreApi`, `dexcomShare`, `preferDexcom`, `preferLibre`, `now`) jsou mimo `main`. Volajícím je testovací framework.

<a id="symbol-8a8bdff2923cf58b"></a>
#### `main.@group:1`

**ID:** `SYMBOL-8a8bdff2923cf58b` · **Volání:** ř. 71 · **Umístění:** `71–210` · **Role:** registrační kořen

Skupina „M01 + NEW03 — noc, priorita Dexcom, LLU funguje“ se sedmi případy.

<a id="symbol-85d330b06667a16a"></a>
#### `main.@group:2`

**ID:** `SYMBOL-85d330b06667a16a` · **Volání:** ř. 213 · **Umístění:** `213–283` · **Role:** registrační kořen

Skupina „M02 — výjimka Abbottu přepne cyklus na server“ s lokálním helperem `spust` a pěti případy.

<a id="symbol-c0c58b420aed04ad"></a>
#### `main.@group:2.spust`

**ID:** `SYMBOL-c0c58b420aed04ad` · **Umístění:** `214–223` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-85d330b06667a16a)

Lokální asynchronní helper skupiny 2. Zavolá [`guardLluFetch`](../mobile/cgm-alarm-adaptery.md#symbol-68367ed2bf1b699b) s předaným fetch a s `onException`, které kód zapíše do seznamu; vrátí dvojici (kód, seznam). Podle výskytu jména ve zdroji ho používá 5 z 32 případů modulu (č. 8, 9, 10, 11, 12).

<a id="symbol-d63e5ea288eeb810"></a>
#### `main.@group:3`

**ID:** `SYMBOL-d63e5ea288eeb810` · **Volání:** ř. 286 · **Umístění:** `286–389` · **Zmrazený rozsah (historie):** `286–388` · **Role:** registrační kořen

Skupina „M03 — predikce hypo (id 31) jen z čerstvých bodů“. Ve skupině je čas `jedna` (25. 9. 2026 1:00 UTC) a seznam `zamrzle`: pět bodů Dexcom po 5 min do 1:00 s hodnotou 4,4 + 0,3 × pořadí (nejnovější 4,4). Má lokální helper `predikce` a pět případů.

<a id="symbol-ffdac461dfdceda3"></a>
#### `main.@group:3.predikce`

**ID:** `SYMBOL-ffdac461dfdceda3` · **Umístění:** `298–310` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-d63e5ea288eeb810)

Lokální helper skupiny 3. Z časů a hodnot řady spočítá [`trendRateMmolPerMin`](../mobile/cgm-rychlost.md#symbol-2d86eb50d4595340); bez trendu vrátí `null`, jinak [`HypoPredictionAlert.build`](../mobile/predikce-hypo-renderer.md#symbol-302290a80171b862) s aktuální hodnotou prvního bodu, rychlostí, prahem `PrefKeys.defaultLowThreshold` a stropem rady sacharidů `PrefKeys.defaultRisingThreshold`. Podle výskytu jména ve zdroji ho používá 2 z 32 případů modulu (č. 13, 15).

<a id="symbol-39808bc5694ecac2"></a>
#### `main.@group:4`

**ID:** `SYMBOL-39808bc5694ecac2` · **Volání:** ř. 392 · **Umístění:** `392–521` · **Zmrazený rozsah (historie):** `391–520` · **Role:** registrační kořen

Skupina „NEW04 / K3-1 — prioritní 15 min bez dat“ s pěti případy.

<a id="symbol-70e42e9a0e805d60"></a>
#### `main.@group:5`

**ID:** `SYMBOL-70e42e9a0e805d60` · **Volání:** ř. 530 · **Umístění:** `530–788` · **Zmrazený rozsah (historie):** `529–787` · **Role:** registrační kořen

Skupina „O1 → c — priorita nenastavená + dva čerstvé senzory“ s lokálním helperem `lowTargets` a deseti případy. Komentář (ř. 524–529) vysvětluje rozhodnutí majitele „jednoznačně C“.

<a id="symbol-71687aa444f1ac4b"></a>
#### `main.@group:5.lowTargets`

**ID:** `SYMBOL-71687aa444f1ac4b` · **Umístění:** `531–532` · **Zmrazený rozsah (historie):** `530–531` · **Role:** pomocná definice · **Vlastník:** [`main.@group:5`](#symbol-70e42e9a0e805d60)

Lokální helper skupiny 5: z `alarmTargets` výběru vybere cíle, pro které platí `jeLowAlarm` (předání funkce, ne closure). Podle výskytu jména ve zdroji ho používá 3 z 32 případů modulu (č. 24, 26, 28).

## Modul 6: `b8_cgm_relace_zmena_uctu_2026_10_test.dart`

**Zdroj:** `mobile/test/core/services/b8_cgm_relace_zmena_uctu_2026_10_test.dart`

Mobilní modul (vlna B8, rozhodnutí majitele 1. 10. 2026) hlídá, že pozdní odpověď přihlášení k CGM cloudu po přepnutí účtu, novém připojení nebo odpojení nepřepíše relaci nového účtu a nepustí glykémii starého účtu do databáze ani do alarmu. Testuje služby Dexcom Share ([`login`](../mobile/dexcom-share-sluzba.md#symbol-1c6058eb16e49682), [`prihlasit`](../mobile/dexcom-share-sluzba.md#symbol-2547e05211b5fee6), [`connect`](../mobile/dexcom-share-sluzba.md#symbol-b912df102b80f70a), [`clearCredentials`](../mobile/dexcom-share-sluzba.md#symbol-b8ab87d074b06fd3), [`debugPollOnce`](../mobile/dexcom-share-sluzba.md#symbol-6252a00c40324b57), [`stopPolling`](../mobile/dexcom-share-sluzba.md#symbol-f5e45328d3acf160), [`epochaRelace`](../mobile/dexcom-share-sluzba.md#symbol-154baa1d636bf868), [`epochaPlati`](../mobile/dexcom-share-sluzba.md#symbol-34ff989747fb8e09), [`isLoggedIn`](../mobile/dexcom-share-sluzba.md#symbol-b3a69e82ff12da15), [`isPolling`](../mobile/dexcom-share-sluzba.md#symbol-c96d5b268c171e4a)) a LibreLinkUp ([`login`](../mobile/librelinkup-sluzba.md#symbol-20dc415d52dd6246), [`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673), [`clearCredentials`](../mobile/librelinkup-sluzba.md#symbol-506c620ffa7614d8), [`fetchConnections`](../mobile/librelinkup-sluzba.md#symbol-3bc556882b10d690), [`debugPollOnce`](../mobile/librelinkup-sluzba.md#symbol-8c0058ec4fafc10b)) s přepínáním generace účtu [`AccountScope.bumpGeneration`](../mobile/ucet-scope.md#symbol-b11176d0f5419d17). HTTP nahrazuje `_Http` s držením první odpovědi na danou cestu, cloud nahrazují `_DexcomNaOko` a `_AbbottNaOko`, lokální DB `_FakeDao` (rozhraní [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601)) a alarm záznamník `_zaznam`. Testovací přihlašovací údaje, identifikátory účtů, e-maily a tokeny se na stránce neopisují. Případ T3c čte jen text `lib/injection.dart`. Komentáře „Dnes: … SPADNE“ popisují stav před opravou; ten se zde neověřuje. Modul je dorovnaný na revizi `aae0f183f` (otisk, řádky, polohy a změněné texty po commitu `700456a50`).

### Dohledatelné test cases

<a id="symbol-28ec8e9c7a6c51e8"></a>
#### 1. T1: pozdní re-login A po přepnutí na B pustí do DB a alarmu jen glykémii B

**ID:** `SYMBOL-28ec8e9c7a6c51e8` · **Volání:** ř. 379 · **Callback:** `381–401` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T1 ⭐ pozdní re-login A po přepnutí účtu a připojení B ⇒ do DB, streamu i alarmu jen glykémie B`

**Příprava:** Scénář `_scenarT1`; potom `stopPolling`.

**Požadovaný assert contract:** Hodnoty v DB nejsou prázdné a všechny jsou ≈ `_hodnotaB` (tolerance 1e-9); záznamník alarmu neobsahuje hodnotu A a všechny hodnoty jsou ≈ B; poslední dotaz na čtení nese session účtu B; služba je přihlášená.

**Meze:** Stav před opravou („SPADNE“) uvádí jen komentář. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-129ef1c801fdf7ed"></a>
#### 2. T1b: nové připojení během re-loginu zahodí pozdní odpověď staré relace

**ID:** `SYMBOL-129ef1c801fdf7ed` · **Volání:** ř. 403 · **Callback:** `405–428` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T1b ⭐ nové připojení (bez přepnutí účtu) během re-loginu ⇒ pozdní odpověď staré relace se zahodí`

**Příprava:** Služba Dexcom s `_FakeDao` a záznamníkem; přihlášení A, vypršení první session A, držení odpovědi přihlášení, tik, `connect` účtu B, puštění odpovědi, dokončení tiku a další tik; bez přepnutí účtu.

**Požadovaný assert contract:** Hodnoty v DB i v záznamníku jsou ≈ B a poslední dotaz nese session B.

**Meze:** Hodnota „neprázdné“ se tu nekontroluje. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-fb8b1b2aa34b0c91"></a>
#### 3. T2: zahozený re-login není selhání, re-login B proběhne hned

**ID:** `SYMBOL-fb8b1b2aa34b0c91` · **Volání:** ř. 430 · **Callback:** `432–447` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T2 ⭐ zahozený re-login ⛔ není selhání ⇒ vypršení session B ⇒ re-login B HNED (bez 5min odkladu)`

**Příprava:** Scénář `_scenarT1`; spočítá přihlášení B, označí první session B za vypršelou, provede tik a `stopPolling`.

**Požadovaný assert contract:** Přihlášení B je o jedno víc, služba je přihlášená a poslední dotaz nese druhou session B.

**Meze:** Odklad 5 min se nesimuluje časem. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-87eb8d7f49a2f272"></a>
#### 4. T3: přihlášení při startu zahozené přepnutím účtu

**ID:** `SYMBOL-87eb8d7f49a2f272` · **Volání:** ř. 449 · **Callback:** `451–471` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T3 ⭐ start aplikace: přihlášení drží → přepnutí účtu (clearCredentials) ⇒ zahozeno, ⛔ přihlášeno`

**Příprava:** Služba bez DAO; epocha před přihlášením ([`epochaRelace`](../mobile/dexcom-share-sluzba.md#symbol-154baa1d636bf868)); `login` A drží; `bumpGeneration` a `clearCredentials`; puštění odpovědi.

**Požadovaný assert contract:** Přihlášení vrátí `false`, služba není přihlášená, `lastError` je `null` a [`epochaPlati`](../mobile/dexcom-share-sluzba.md#symbol-34ff989747fb8e09) pro starou epochu `false`.

**Meze:** Chování `injection.dart` uvádí jen komentář. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-616cd6dba27a4537"></a>
#### 5. T3b: zahozená chyba přihlášení se nezapíše do lastError

**ID:** `SYMBOL-616cd6dba27a4537` · **Volání:** ř. 473 · **Callback:** `475–489` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T3b ⭐ zahozená CHYBA přihlášení ⛔ do lastError (UI nového účtu) a prihlasit vrací „zahozeno"`

**Příprava:** [`prihlasit`](../mobile/dexcom-share-sluzba.md#symbol-2547e05211b5fee6) A se špatným heslem drží; `clearCredentials`; cloud nastaví odmítnutí; puštění odpovědi.

**Požadovaný assert contract:** Výsledek je `VysledekPrihlaseniCgm.zahozeno` ([`VysledekPrihlaseniCgm`](../mobile/cgm-relace-start-a-stari.md#symbol-7b1be74bd1f93f06)) a `lastError` je `null`.

**Meze:** Generace účtu se tu nemění. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-bb88fd9a34c2326a"></a>
#### 6. T3c: injection.dart zachytí epochu před přihlášením

**ID:** `SYMBOL-bb88fd9a34c2326a` · **Volání:** ř. 491 · **Callback:** `493–508` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T3c injection.dart: startovní blok Dexcom zachytí epochu PŘED přihlášením a zahozené ⛔ zapíše jako selhání (banner)`

**Příprava:** Synchronní případ čte `lib/injection.dart` (relativně k pracovní složce testu) a hledá pět textů: zachycení epochy, volání `login`, větev neplatné epochy, klíč banneru a `startPolling`.

**Požadovaný assert contract:** Epocha je na pozici větší než 0 a před `login`; větev je za `login` a před `startPolling` i před klíčem banneru.

**Meze:** Kontroluje text zdrojového souboru, ne chování za běhu. Pořadí textů nedokládá skutečný tok; `injection.dart` se zde nečetl. Vazba: bez CALC karty (případ kontroluje jen text zdroje nebo existenci souboru).

<a id="symbol-6306b35f29d009f9"></a>
#### 7. T6: připojení A předběhnuté B nezastaví poller ani relaci B

**ID:** `SYMBOL-6306b35f29d009f9` · **Volání:** ř. 510 · **Callback:** `512–536` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `T6 ⭐ připojení A předběhnuté přepnutím a připojením B ⇒ ⛔ nezastaví poller ani nesmaže relaci B`

**Příprava:** `connect` A drží; přepnutí účtu, `connect` B, puštění odpovědi A.

**Požadovaný assert contract:** Připojení A vrátí `false`; [`isPolling`](../mobile/dexcom-share-sluzba.md#symbol-c96d5b268c171e4a) a `isLoggedIn` jsou po něm `true`.

**Meze:** Hodnoty v DB se nekontrolují. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-bb5f9fa0045eb342"></a>
#### 8. P1: re-login téhož účtu vloží body a alarm zazní

**ID:** `SYMBOL-bb5f9fa0045eb342` · **Volání:** ř. 539 · **Callback:** `540–557` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `P1 relogin TÉHOŽ účtu po vypršení ⇒ body se vloží a alarm zazní`

**Příprava:** Přihlášení A, vypršení session A, tik bez držení.

**Požadovaný assert contract:** Přihlášení `["A", "A"]`; DB i záznamník mají jedinou hodnotu ≈ `_hodnotaA`.

**Meze:** Pozitivní kontrola podle komentáře. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-2c3310f7c335bae7"></a>
#### 9. P1b: špatné údaje bez akce nad relací jsou selhání

**ID:** `SYMBOL-2c3310f7c335bae7` · **Volání:** ř. 559 · **Callback:** `561–575` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `P1b špatné údaje BEZ akce nad relací ⇒ „selhalo" + lastError (červený banner v injection.dart zůstává)`

**Příprava:** Cloud odmítá; epocha před pokusem; `prihlasit` A se špatným heslem.

**Požadovaný assert contract:** Výsledek `selhalo`, `lastError == "Bad credentials"` a epocha dál platí.

**Meze:** Banner v `injection.dart` uvádí jen název. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-772ec18227db7c7e"></a>
#### 10. P2: odhlášení téhož účtu během re-loginu relaci nezahodí

**ID:** `SYMBOL-772ec18227db7c7e` · **Volání:** ř. 577 · **Callback:** `579–606` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `P2 🪤 odhlášení TÉHOŽ účtu během re-loginu (jen stopPolling, bez clearCredentials) ⇒ relace z re-loginu zůstane`

**Příprava:** Re-login A drží; `stopPolling` a `bumpGeneration` bez `clearCredentials`; puštění; potom nová generace téhož účtu a tik.

**Požadovaný assert contract:** Po re-loginu je služba přihlášená; přihlášení `["A", "A"]`; DB i záznamník mají jedinou hodnotu ≈ A.

**Meze:** Jen Dexcom. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-8bf9dc01d55f92a9"></a>
#### 11. P3: account_id_changed během re-loginu téhož účtu relaci nezahodí

**ID:** `SYMBOL-8bf9dc01d55f92a9` · **Volání:** ř. 608 · **Callback:** `610–634` · **Skupina:** [`main.@group:1`](#symbol-25a823167343fb55) · **Původní název:** `P3 🪤 account_id_changed během re-loginu téhož účtu (past R1) ⇒ relace zůstane a další tik zapíše`

**Příprava:** Re-login A drží; `bumpGeneration("account_id_changed")`; puštění; tik.

**Požadovaný assert contract:** Služba je přihlášená, přihlášení `["A", "A"]`, DB i záznamník mají jedinou hodnotu ≈ A.

**Meze:** Jen jeden důvod změny generace. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-f5d0b8a85afa418f"></a>
#### 12. T4: re-login A po přepnutí a připojení B: token, hlavičky i zrcadlo patří B

**ID:** `SYMBOL-f5d0b8a85afa418f` · **Volání:** ř. 639 · **Callback:** `641–671` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `T4 ⭐ auto re-login A drží → přepnutí účtu → připojení B → pustit A ⇒ token, hlavičky i zrcadlo pro pozadí patří B`

**Příprava:** Služba LibreLinkUp nad `_AbbottNaOko` a EU adresou; poskytovatel údajů vrací údaje A. Tik bez tokenu spustí tichý re-login A, který drží; přepnutí účtu, [`connectWithResult`](../mobile/librelinkup-sluzba.md#symbol-3bf29df9ecb4b673) B (`ok`), puštění, `stopPolling`.

**Požadovaný assert contract:** Token pro pozadí v prefs, hlavička `authorization` a hlavička `login-id` patří účtu B; ID pacienta pro pozadí je pacient B; služba je přihlášená.

**Meze:** Hodnoty tokenu a e-mailu se neopisují. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-c72b7fc434ff01ea"></a>
#### 13. T4b: re-login A a jen přepnutí účtu nic nezapíše

**ID:** `SYMBOL-c72b7fc434ff01ea` · **Volání:** ř. 673 · **Callback:** `675–698` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `T4b ⭐ auto re-login A drží → jen přepnutí účtu (clearCredentials) ⇒ nic se nezapíše`

**Příprava:** Jako T4, ale bez připojení B.

**Požadovaný assert contract:** Služba není přihlášená, token pro pozadí je `null`, hlavička `authorization` chybí a `lastError` je `null`.

**Meze:** Jen Libre. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-a8bbad229d234886"></a>
#### 14. T4c: zahozený re-login nespotřebuje 10min odklad

**ID:** `SYMBOL-a8bbad229d234886` · **Volání:** ř. 700 · **Callback:** `702–729` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `T4c ⭐ zahozený re-login ⛔ spotřebuje 10min odklad ⇒ účet B se přihlásí hned při dalším tiku`

**Příprava:** Údaje poskytovatele jsou proměnná; re-login A drží; přepnutí účtu a změna údajů na B bez `connect`; puštění; další tik.

**Požadovaný assert contract:** Přihlášení přišla v pořadí e-mail A, e-mail B; hlavička a token pro pozadí patří B.

**Meze:** Odklad se nesimuluje časem. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-3f2676ff92302f72"></a>
#### 15. T5: přesměrování regionu A po připojení B se neuplatní

**ID:** `SYMBOL-3f2676ff92302f72` · **Volání:** ř. 731 · **Callback:** `733–753` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `T5 ⭐ odpověď A = přesměrování regionu, drží → připojení B ⇒ ⛔ adresa regionu A ani další přihlášení A`

**Příprava:** Cloud přesměruje přihlášení A na region `us`; `login` A drží; `connectWithResult` B; puštění.

**Požadovaný assert contract:** Přihlášení A vrátí `false`; `baseUrl` zůstane EU adresa; e-mail A se v přihlášeních vyskytne jednou; hlavička patří B.

**Meze:** Jen jedna podoba přesměrování. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-baa57e057aceb4f8"></a>
#### 16. T7: připojení A předběhnuté B neodhlásí ani nezastaví poller B

**ID:** `SYMBOL-baa57e057aceb4f8` · **Volání:** ř. 755 · **Callback:** `757–782` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `T7 ⭐ připojení A předběhnuté přepnutím a připojením B ⇒ ⛔ odhlášení ani zastavení polleru B`

**Příprava:** `connectWithResult` A drží; přepnutí účtu, připojení B, puštění.

**Požadovaný assert contract:** Výsledek A má `outcome == LluConnectOutcome.accountChanged` ([`LluConnectOutcome`](../mobile/librelinkup-sluzba.md#symbol-cdce2615858ad1e1)); `isPolling` a `isLoggedIn` jsou `true`; hlavička patří B.

**Meze:** Jen Libre. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

<a id="symbol-aa2fb9b7da824994"></a>
#### 17. P4: 401 na grafu vyvolá re-login týmiž údaji a zápis

**ID:** `SYMBOL-aa2fb9b7da824994` · **Volání:** ř. 784 · **Callback:** `785–808` · **Skupina:** [`main.@group:2`](#symbol-fdbdf188c45bd083) · **Původní název:** `P4 401 na grafu ⇒ re-login TÝMIŽ údaji ⇒ poller pokračuje a zapíše`

**Příprava:** Graf `_grafLibre(6.2, _ted() − 1 min)`; služba s `_FakeDao`; `login` A a [`fetchConnections`](../mobile/librelinkup-sluzba.md#symbol-3bc556882b10d690); jeden vypršelý graf (401); tik.

**Požadovaný assert contract:** Přihlášení dvakrát e-mail A; DB má hodnoty `[6.2]`; služba je přihlášená.

**Meze:** Pozitivní kontrola; záznamník alarmu se nekontroluje. Vazba: bez CALC karty (relace a epocha služby CGM, ne výpočet nad glykemickými hodnotami).

### Vlastní pomocné definice a lifecycle

<a id="symbol-566251a51f072090"></a>
#### `_Drzeni`

**ID:** `SYMBOL-566251a51f072090` · **Umístění:** `41–49` · **Role:** třída na oko

Dokumentační komentář: jedno „držení“ odpovědi. Pole `cesta`, příznak `zachyceno` (výchozí `false`) a dvě `Completer` `odeslano` a `pustit`. Podle výskytu jména ve zdroji ho žádný z 17 případů modulu nepoužívá přímo; používá ho helper [`_Http`](#symbol-6b7507e877e30380).

<a id="symbol-ad01bc8b246d888d"></a>
#### `_Drzeni.new`

**ID:** `SYMBOL-ad01bc8b246d888d` · **Umístění:** `43` · **Role:** člen třídy · **Vlastník:** [`_Drzeni`](#symbol-566251a51f072090)

Poziční `cesta`.

<a id="symbol-6b7507e877e30380"></a>
#### `_Http`

**ID:** `SYMBOL-6b7507e877e30380` · **Umístění:** `51–93` · **Role:** třída na oko

HTTP adaptér na oko (`HttpClientAdapter`); komentář: zkopírováno z testu připojení při změně účtu a rozšířeno o držení první odpovědi na cestu. Pole funkce `route`, seznam `volani` a seznam držení. Podle výskytu jména ve zdroji ho používá 14 z 17 případů modulu (č. 2, 4, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17); dále helpery [`_dio`](#symbol-1bdfa34faf883812), [`_ScenarDexcom`](#symbol-b52a591b77023c43), [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-1fcfb782fa9fa82c"></a>
#### `_Http.new`

**ID:** `SYMBOL-1fcfb782fa9fa82c` · **Umístění:** `54` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-6b7507e877e30380)

Poziční `route`.

<a id="symbol-2c770527362b43f4"></a>
#### `_Http.drzet`

**ID:** `SYMBOL-2c770527362b43f4` · **Umístění:** `60–64` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-6b7507e877e30380)

Vytvoří `_Drzeni` pro část cesty, přidá ho do seznamu a vrátí.

<a id="symbol-302966710286b9c5"></a>
#### `_Http.fetch`

**ID:** `SYMBOL-302966710286b9c5` · **Umístění:** `66–89` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-6b7507e877e30380)

Zapíše požadavek; pro první dosud nezachycené držení, jehož část je v cestě, ho označí, dokončí `odeslano` a počká na `pustit`. Potom vezme stav a tělo z `route` a vrátí `ResponseBody` s JSON (text těla beze změny, jinak `jsonEncode`).

<a id="symbol-274abf081b1f325e"></a>
#### `_Http.close`

**ID:** `SYMBOL-274abf081b1f325e` · **Umístění:** `91–92` · **Role:** člen třídy · **Vlastník:** [`_Http`](#symbol-6b7507e877e30380)

Nedělá nic.

<a id="symbol-1bdfa34faf883812"></a>
#### `_dio`

**ID:** `SYMBOL-1bdfa34faf883812` · **Umístění:** `95–96` · **Role:** pomocná definice

Vrátí `Dio` s danou `baseUrl` a adaptérem `_Http`. Podle výskytu jména ve zdroji ho používá 14 z 17 případů modulu (č. 2, 4, 5, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17); dále helper [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-6a5c0993787f63cc"></a>
#### `_row`

**ID:** `SYMBOL-6a5c0993787f63cc` · **Umístění:** `100–118` · **Role:** pomocná definice

Komentář: lokální DB na oko zkopírovaná z testu priority pollerů. Vytvoří `GlucoseReadingRow` se zdrojem, hodnotou a časem, `userId` (výchozí 1), `localId` 0, lokálním UUID ze zdroje a milisekund, bez kalibrace a smazání, stavem `synced`. Podle výskytu jména ve zdroji ho žádný z 17 případů modulu nepoužívá přímo; používá ho helper [`_FakeDao`](#symbol-0bc350c7aea7c722).

<a id="symbol-0bc350c7aea7c722"></a>
#### `_FakeDao`

**ID:** `SYMBOL-0bc350c7aea7c722` · **Umístění:** `120–166` · **Role:** třída na oko

DAO glykémie na oko (`Fake` implementující [`GlucoseReadingDao`](../mobile/glykemie-dao.md#symbol-6dbc882f192db601)). Seznamy `rows` a `inserted`. Podle výskytu jména ve zdroji ho používá 6 z 17 případů modulu (č. 2, 7, 8, 10, 11, 17); dále helpery [`_ScenarDexcom`](#symbol-b52a591b77023c43), [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-cb575c96f604c7c8"></a>
#### `_FakeDao.hodnoty`

**ID:** `SYMBOL-cb575c96f604c7c8` · **Umístění:** `125–127` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-0bc350c7aea7c722)

Hodnoty vložených záznamů v pořadí vložení.

<a id="symbol-6a1e7267972a4637"></a>
#### `_FakeDao.existsByTimestamp`

**ID:** `SYMBOL-6a1e7267972a4637` · **Umístění:** `129–131` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-0bc350c7aea7c722)

Vrátí, zda některý řádek má týž okamžik.

<a id="symbol-2e5379e0267c627f"></a>
#### `_FakeDao.existsByTimestampAndSource`

**ID:** `SYMBOL-2e5379e0267c627f` · **Umístění:** `133–140` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-0bc350c7aea7c722)

Vrátí, zda některý řádek má týž okamžik a zdroj.

<a id="symbol-017649e74f188dd7"></a>
#### `_FakeDao.insertReading`

**ID:** `SYMBOL-017649e74f188dd7` · **Umístění:** `142–154` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-0bc350c7aea7c722)

Zapíše záznam do `inserted` a odpovídající řádek přes `_row` do `rows`; vrátí počet vložených.

<a id="symbol-310cb0c69fca303c"></a>
#### `_FakeDao.getRecentForArbitration`

**ID:** `SYMBOL-310cb0c69fca303c` · **Umístění:** `156–165` · **Role:** člen třídy · **Vlastník:** [`_FakeDao`](#symbol-0bc350c7aea7c722)

Vrátí řádky ne starší než `lookback` (výchozí 45 min) vůči skutečným hodinám, seřazené od nejnovějšího, nejvýš `limit` (výchozí 200).

<a id="symbol-73f605492bbe8e4d"></a>
#### `_zaznam`

**ID:** `SYMBOL-73f605492bbe8e4d` · **Umístění:** `168–176` · **Role:** pomocná definice

Dokumentační komentář: záznamník alarmu (jen hodnoty). Vrátí closure typu `CgmAlarmSink`, která hodnotu přidá do předaného seznamu; trend, čas a zdroj ignoruje. Podle výskytu jména ve zdroji ho používá 11 z 17 případů modulu (č. 2, 7, 8, 10, 11, 12, 13, 14, 15, 16, 17); dále helper [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-82a8031a718b7272"></a>
#### `_ted`

**ID:** `SYMBOL-82a8031a718b7272` · **Umístění:** `178–181` · **Role:** pomocná definice

Dokumentační komentář: „teď“ zaokrouhlené na celé sekundy (dolů) ze skutečných hodin. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 17); dále helper [`_DexcomNaOko`](#symbol-b8089fbde20c0acf).

<a id="symbol-b8089fbde20c0acf"></a>
#### `_DexcomNaOko`

**ID:** `SYMBOL-b8089fbde20c0acf` · **Umístění:** `192–245` · **Role:** třída na oko

Dexcom Share na oko pro dva účty. Pole čtení podle účtu, čítač přihlášení, seznam `prihlaseni` (A/B), množina `vyprsele` session, seznam `cteniSession` a příznak `odmitnout`. Testovací ID účtů se neopisují; komentář uvádí glykémii A 54 mg/dL (3,0) a B 126 mg/dL (7,0). Podle výskytu jména ve zdroji ho používá 8 z 17 případů modulu (č. 2, 4, 5, 7, 8, 9, 10, 11); dále helpery [`_ScenarDexcom`](#symbol-b52a591b77023c43), [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-438b9482debe6bc0"></a>
#### `_DexcomNaOko.new`

**ID:** `SYMBOL-438b9482debe6bc0` · **Umístění:** `193–199` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-b8089fbde20c0acf)

Nastaví body: A 54 mg/dL 2 min a B 126 mg/dL 1 min před `_ted()`.

<a id="symbol-2c86d9e86d801409"></a>
#### `_DexcomNaOko.route`

**ID:** `SYMBOL-2c86d9e86d801409` · **Umístění:** `216–244` · **Role:** člen třídy · **Vlastník:** [`_DexcomNaOko`](#symbol-b8089fbde20c0acf)

Přihlášení: podle ID účtu v těle zapíše A nebo B; s `odmitnout` vrátí neplatné nulové ID, jinak novou session s pořadím přihlášení účtu. Čtení: zapíše session z dotazu; chybějící nebo vypršelá dá 500 `SessionIdNotFound`, jinak 200 s jedním bodem účtu podle session. Jinak 404.

<a id="symbol-b52a591b77023c43"></a>
#### `_ScenarDexcom`

**ID:** `SYMBOL-b52a591b77023c43` · **Umístění:** `247–256` · **Role:** třída na oko

Dokumentační komentář: spuštěný scénář T1 (sdílí T1 a T2). Drží cloud na oko, HTTP, službu, DAO a seznam alarmů. Podle výskytu jména ve zdroji ho žádný z 17 případů modulu nepoužívá přímo; používá ho helper [`_scenarT1`](#symbol-9dea272835f88a88).

<a id="symbol-c242e647d2dbcf15"></a>
#### `_ScenarDexcom.new`

**ID:** `SYMBOL-c242e647d2dbcf15` · **Umístění:** `249` · **Role:** člen třídy · **Vlastník:** [`_ScenarDexcom`](#symbol-b52a591b77023c43)

Pět pozičních polí.

<a id="symbol-9dea272835f88a88"></a>
#### `_scenarT1`

**ID:** `SYMBOL-9dea272835f88a88` · **Umístění:** `258–284` · **Role:** pomocná definice

Dokumentační komentář popisuje scénář T1. Sestaví cloud, HTTP, DAO a službu Dexcom se záznamníkem; ověří přihlášení A (`expect`), označí první session A za vypršelou, podrží odpověď přihlášení, spustí tik a počká na odeslání. Potom `bumpGeneration("test-logout")`, `clearCredentials`, `bumpGeneration("test-login-B")` a ověří `connect` B (`expect`); pustí odpověď A, dokončí tik, provede další tik a vrátí `_ScenarDexcom`. Helper sám obsahuje dvě aserce. Podle výskytu jména ve zdroji ho používá 2 z 17 případů modulu (č. 1, 3).

<a id="symbol-357e49ca4c7770da"></a>
#### `_AbbottNaOko`

**ID:** `SYMBOL-357e49ca4c7770da` · **Umístění:** `292–353` · **Role:** třída na oko

LibreLinkUp na oko pro dva účty. Seznam `prihlaseni` (e-maily), příznak `presmerovatA`, čítač `grafVyprsel` a volitelný `graf`. Testovací e-maily a tokeny se neopisují. Podle výskytu jména ve zdroji ho používá 6 z 17 případů modulu (č. 12, 13, 14, 15, 16, 17).

<a id="symbol-15b9f4718e127cd7"></a>
#### `_AbbottNaOko.route`

**ID:** `SYMBOL-15b9f4718e127cd7` · **Umístění:** `304–352` · **Role:** člen třídy · **Vlastník:** [`_AbbottNaOko`](#symbol-357e49ca4c7770da)

Přihlášení: zapíše e-mail; u účtu A s `presmerovatA` na EU adrese vrátí přesměrování do regionu `us`, jinak token a ID uživatele podle účtu. Ostatní cesty rozliší účet podle hlavičky `authorization`: `/llu/connections` vrátí pacienta účtu, `/graph` vrátí 401, dokud `grafVyprsel` není 0, jinak uložený graf. Jinak 404.

<a id="symbol-ba816636bc538208"></a>
#### `_grafLibre`

**ID:** `SYMBOL-ba816636bc538208` · **Umístění:** `355–368` · **Role:** pomocná definice

Vrátí odpověď grafu LLU s jedním měřením: jednotky 0, hodnota v mmol/l, mg/dL jako mmol × 18,0 (komentář: majitel 27. 10. 2026), čas UTC a šipka trendu 3; prázdná `graphData`. Podle výskytu jména ve zdroji ho používá 1 z 17 případů modulu (č. 17).

<a id="symbol-ed03f7d76eaec519"></a>
#### `main`

**ID:** `SYMBOL-ed03f7d76eaec519` · **Umístění:** `370–810` · **Role:** registrační kořen

Lokální `void main()`. Inicializuje `TestWidgetsFlutterBinding`, registruje `setUp` a skupiny Dexcom Share a LibreLinkUp. Volajícím je testovací framework.

<a id="symbol-990fd3ec109e4c20"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-990fd3ec109e4c20` · **Volání:** ř. 373 · **Umístění:** `373–375` · **Role:** registrační kořen

Lifecycle před případy modulu: prázdné počáteční hodnoty `SharedPreferences` (bez `resetStatic`).

<a id="symbol-25a823167343fb55"></a>
#### `main.@group:1`

**ID:** `SYMBOL-25a823167343fb55` · **Volání:** ř. 378 · **Umístění:** `378–635` · **Role:** registrační kořen

Skupina „Dexcom Share“ s jedenácti případy (T1–T6 a pozitivní kontroly P1–P3).

<a id="symbol-fdbdf188c45bd083"></a>
#### `main.@group:2`

**ID:** `SYMBOL-fdbdf188c45bd083` · **Volání:** ř. 638 · **Umístění:** `638–809` · **Role:** registrační kořen

Skupina „LibreLinkUp“ se šesti případy (T4–T7 a P4).

## Modul 7: `background_cgm_freshness_test.dart`

**Zdroj:** `mobile/test/core/services/background_cgm_freshness_test.dart`

Mobilní modul s jediným případem hlídá [`isNewReadingTimestamp`](../mobile/alarm-prah-a-opakovani.md#symbol-205b94eedd0487e2): čerstvé čtení projde jen s časem přísně novějším než naposledy přijaté a ne z budoucnosti. Čas je pevný (11. 7. 2026 12:00 UTC). Nemá skupinu ani `setUp`.

### Dohledatelné test cases

<a id="symbol-71a184238592795d"></a>
#### 1. Projde jen přísně novější čas, který není z budoucnosti

**ID:** `SYMBOL-71a184238592795d` · **Volání:** ř. 5 · **Callback:** `5–42` · **Původní název:** `accepts only a strictly newer non-future reading timestamp`

**Příprava:** `now` 11. 7. 2026 12:00 UTC, naposledy přijatý čas `now` − 5 min; [`isNewReadingTimestamp`](../mobile/alarm-prah-a-opakovani.md#symbol-205b94eedd0487e2) se čtyřmi časy.

**Požadovaný assert contract:** `now` − 1 min projde (`true`); týž čas jako naposledy přijatý, o 1 s starší a `now` + 1 ms neprojdou (`false`).

**Meze:** Jen jeden zdroj; ukládání času se netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-093f0ca05cf830f8"></a>
#### `main`

**ID:** `SYMBOL-093f0ca05cf830f8` · **Umístění:** `4–43` · **Role:** registrační kořen

Lokální `void main()` s jediným `test` na nejvyšší úrovni; bez skupiny a lifecycle. Volajícím je testovací framework.

## Modul 8: `cgm_alarm_multisource_test.dart`

**Zdroj:** `mobile/test/core/services/cgm_alarm_multisource_test.dart`

Mobilní modul (25. 8. 2026, hlavička přepsána 25. 9. 2026) hlídá bránu alarmu [`acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be) po zdrojích CGM: čtení druhého zdroje projde, i když je starší než poslední čtení prvního; týž bod podruhé, starší bod téhož zdroje a bod z budoucnosti neprojdou; čas ztráty signálu je společný a neklesá. Podle hlavičky o tom, který zdroj se k bráně dostane, rozhoduje [`CgmSourceSelector.selectForAlarm`](../mobile/priority-cgm.md#symbol-14c2b5cd4b2fe648); brána prioritu nezná. Čas je pevný `now` = 25. 8. 2026 3:00 UTC, `SharedPreferences` jsou v paměti. Alarm se nespouští.

### Dohledatelné test cases

<a id="symbol-d179673d3fc23f4c"></a>
#### 1. Starší čtení druhého zdroje projde bránou

**ID:** `SYMBOL-d179673d3fc23f4c` · **Volání:** ř. 53 · **Callback:** `56–68` · **Skupina:** [`main.@group:1`](#symbol-0b79d8ea92e10853) · **Původní název:** `brána nezná prioritu: čtení druhého zdroje PROJDE — i když má starší razítko než poslední čtení toho prvního (K2-1: KTERÝ zdroj sem dojde, rozhoduje selectForAlarm, ne brána)`

**Příprava:** `accept` Libre teď, potom Dexcom 3 min starý.

**Požadovaný assert contract:** Obě volání vrátí `true`.

**Meze:** Brána prioritu nezná; výběr zdroje se tu netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-376606eb7887b55f"></a>
#### 2. Regrese: se společnou bránou by hypo propadla

**ID:** `SYMBOL-376606eb7887b55f` · **Volání:** ř. 70 · **Callback:** `71–80` · **Skupina:** [`main.@group:1`](#symbol-0b79d8ea92e10853) · **Původní název:** `regrese: se SPOLEČNOU bránou (stav do 8/2026) by hypo propadla`

**Příprava:** `accept` se zdrojem `null` teď a znovu se zdrojem `null` 3 min starý.

**Požadovaný assert contract:** První `true`, druhé `false`.

**Meze:** Simulace starého chování jedním klíčem. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-bc41cb8f0c02d008"></a>
#### 3. Rychlejší zdroj druhý neumlčí

**ID:** `SYMBOL-bc41cb8f0c02d008` · **Volání:** ř. 82 · **Callback:** `83–89` · **Skupina:** [`main.@group:1`](#symbol-0b79d8ea92e10853) · **Původní název:** `rychlejší zdroj může chodit libovolně často a druhý neumlčí`

**Příprava:** Smyčka 11 volání `accept` Libre se stářím 10 až 0 min; potom Dexcom 5 min.

**Požadovaný assert contract:** Všechna volání Libre i Dexcom vrátí `true`.

**Meze:** Jen dva zdroje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-1bf864e5e413f3eb"></a>
#### 4. Při výpadku jednoho zdroje druhý prochází

**ID:** `SYMBOL-1bf864e5e413f3eb` · **Volání:** ř. 91 · **Callback:** `91–96` · **Skupina:** [`main.@group:1`](#symbol-0b79d8ea92e10853) · **Původní název:** `při VÝPADKU preferovaného zdroje převezme prahy ten druhý`

**Příprava:** Dexcom 20 min, Libre 2 min a 1 min.

**Požadovaný assert contract:** Tři volání vrátí `true`.

**Meze:** Název mluví o preferovaném zdroji; brána prioritu nepoužívá. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-bf41d0eb2415d3ca"></a>
#### 5. Návrat prioritního Dexcomu projde i po novějším Libre

**ID:** `SYMBOL-bf41d0eb2415d3ca` · **Volání:** ř. 100 · **Callback:** `102–114` · **Skupina:** [`main.@group:2`](#symbol-79792cd7e312a2b9) · **Původní název:** `návrat prioritního Dexcomu: jeho bod projde, i když Libre během výpadku zapsal novější razítko`

**Příprava:** Libre 1 min a teď; potom Dexcom 2 min.

**Požadovaný assert contract:** Tři volání vrátí `true`.

**Meze:** Přepnutí výběru se netestuje. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-985ccefd29eadbdc"></a>
#### 6. Totéž měření podruhé neprojde

**ID:** `SYMBOL-985ccefd29eadbdc` · **Volání:** ř. 118 · **Callback:** `118–121` · **Skupina:** [`main.@group:3`](#symbol-a63c1a8d522da374) · **Původní název:** `TOTÉŽ měření podruhé neprojde (žádné dvojité cinknutí)`

**Příprava:** Dvakrát Dexcom 2 min.

**Požadovaný assert contract:** Poprvé `true`, podruhé `false`.

**Meze:** Jen jeden zdroj. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-978408939c58cb0b"></a>
#### 7. Starší bod téhož zdroje neprojde

**ID:** `SYMBOL-978408939c58cb0b` · **Volání:** ř. 123 · **Callback:** `123–126` · **Skupina:** [`main.@group:3`](#symbol-a63c1a8d522da374) · **Původní název:** `starší bod TÉHOŽ zdroje neprojde (opožděný backfill)`

**Příprava:** Libre 1 min, potom Libre 9 min.

**Požadovaný assert contract:** Poprvé `true`, podruhé `false`.

**Meze:** Jen jeden zdroj. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-dc9987550e14aa39"></a>
#### 8. Čas z budoucnosti neprojde

**ID:** `SYMBOL-dc9987550e14aa39` · **Volání:** ř. 128 · **Callback:** `128–130` · **Skupina:** [`main.@group:3`](#symbol-a63c1a8d522da374) · **Původní název:** `razítko z budoucnosti neprojde`

**Příprava:** Libre 5 min v budoucnosti.

**Požadovaný assert contract:** Vrátí `false`.

**Meze:** Jedna hodnota. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-ea14ead3aabced70"></a>
#### 9. Starší bod pomalejšího zdroje neposune čas ztráty signálu dozadu

**ID:** `SYMBOL-ea14ead3aabced70` · **Volání:** ř. 134 · **Callback:** `134–144` · **Skupina:** [`main.@group:4`](#symbol-22037a2fd07f2d8b) · **Původní název:** `starší bod pomalejšího zdroje neposune čas dozadu`

**Příprava:** Libre teď; uloží `bgcgm_last_reading_ts`; potom Dexcom 4 min.

**Požadovaný assert contract:** Hodnota `bgcgm_last_reading_ts` se nezmění.

**Meze:** Klíč prefs je v testu napsán přímo. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-35f98e44a48afbbe"></a>
#### 10. Novější bod čas ztráty signálu posune

**ID:** `SYMBOL-35f98e44a48afbbe` · **Volání:** ř. 146 · **Callback:** `146–151` · **Skupina:** [`main.@group:4`](#symbol-22037a2fd07f2d8b) · **Původní název:** `novější bod čas posune`

**Příprava:** Dexcom 4 min; uloží čas; potom Libre teď.

**Požadovaný assert contract:** Nový čas je větší než uložený.

**Meze:** Jen směr dopředu. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-38e417d2688b654d"></a>
#### 11. Každý zdroj má vlastní klíč brány

**ID:** `SYMBOL-38e417d2688b654d` · **Volání:** ř. 155 · **Callback:** `155–166` · **Skupina:** [`main.@group:5`](#symbol-e8aebac670108d1c) · **Původní název:** `každý zdroj má vlastní klíč brány`

**Příprava:** Libre teď a Dexcom 3 min; klíče `PrefKeys.cgmAlarmGateTsPrefix` + ID zdroje.

**Požadovaný assert contract:** Oba klíče existují a jejich hodnoty se liší.

**Meze:** Hodnotu předpony test nepíše. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

<a id="symbol-df5e7646fec877ae"></a>
#### 12. Neznámý zdroj má vlastní bránu

**ID:** `SYMBOL-df5e7646fec877ae` · **Volání:** ř. 168 · **Callback:** `168–171` · **Skupina:** [`main.@group:5`](#symbol-e8aebac670108d1c) · **Původní název:** `neznámý zdroj (mock/legacy) má vlastní bránu, ne cizí`

**Příprava:** Libre teď, potom zdroj `null` 7 min starý.

**Požadovaný assert contract:** Druhé volání vrátí `true`.

**Meze:** Jen `null` jako neznámý zdroj. Vazba: [CALC-ALARM](../../medicina/alarmy.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-004c672cc3e5f4ff"></a>
#### `main`

**ID:** `SYMBOL-004c672cc3e5f4ff` · **Umístění:** `33–173` · **Role:** registrační kořen

Lokální `void main()`. Hlavička souboru (ř. 1–24) vysvětluje zrušení dřívějšího pravidla o vyhodnocení hypoglykémie z kteréhokoli zdroje bez ohledu na preferenci rozhodnutím K2-1/K3-1 a proč je brána po zdrojích dál nutná. Inicializuje `TestWidgetsFlutterBinding`, deklaruje `prefs` a `now` (25. 8. 2026 3:00 UTC), registruje `setUp`, lokální `accept` a pět skupin.

<a id="symbol-a7fe91118423f057"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-a7fe91118423f057` · **Volání:** ř. 39 · **Umístění:** `39–42` · **Role:** registrační kořen

Asynchronní lifecycle před případy modulu: prázdné `SharedPreferences` a uložení instance do `prefs`.

<a id="symbol-a342fd2dbb561941"></a>
#### `main.accept`

**ID:** `SYMBOL-a342fd2dbb561941` · **Umístění:** `44–50` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-004c672cc3e5f4ff)

Lokální helper v `main`: [`acceptAlarmReading`](../mobile/alarm-prah-a-opakovani.md#symbol-32d000b115f839be) s `prefs`, zdrojem (může být `null`), časem `now` − stáří a `now`. Podle výskytu jména ve zdroji ho používá všech 12 případů modulu.

<a id="symbol-0b79d8ea92e10853"></a>
#### `main.@group:1`

**ID:** `SYMBOL-0b79d8ea92e10853` · **Volání:** ř. 52 · **Umístění:** `52–97` · **Role:** registrační kořen

Skupina „brána alarmu je PER ZDROJ“ se čtyřmi případy.

<a id="symbol-79792cd7e312a2b9"></a>
#### `main.@group:2`

**ID:** `SYMBOL-79792cd7e312a2b9` · **Volání:** ř. 99 · **Umístění:** `99–115` · **Role:** registrační kořen

Skupina „K3-1: přepínání prioritní ↔ druhý senzor v noci“ s jedním případem.

<a id="symbol-a63c1a8d522da374"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a63c1a8d522da374` · **Volání:** ř. 117 · **Umístění:** `117–131` · **Role:** registrační kořen

Skupina „původní účel brány zůstal zachován“ se třemi případy.

<a id="symbol-22037a2fd07f2d8b"></a>
#### `main.@group:4`

**ID:** `SYMBOL-22037a2fd07f2d8b` · **Volání:** ř. 133 · **Umístění:** `133–152` · **Role:** registrační kořen

Skupina „signal-loss zůstává SPOLEČNÝ a monotónní“ se dvěma případy.

<a id="symbol-e8aebac670108d1c"></a>
#### `main.@group:5`

**ID:** `SYMBOL-e8aebac670108d1c` · **Volání:** ř. 154 · **Umístění:** `154–172` · **Role:** registrační kořen

Skupina „klíče“ se dvěma případy.

## Dohledatelnost vnořených funkcí

Vnořené funkce, lambdy a closure nejsou samostatné test cases. Každá má původní ID a vlastníka s vlastní kotvou na této stránce. Ordinál `lambda#N` (Python) nebo `@štítek:N` (Dart; štítek je jméno pojmenovaného argumentu, volané funkce nebo `callback`) se počítá ve zdrojovém pořadí uvnitř vlastníka.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a0a834ddff699f44"></a>`SYMBOL-a0a834ddff699f44` · 71 | `prostredi.lambda#1`, náhrada `database.AsyncSessionLocal` | [helper `prostredi`](#symbol-9723a69fba44043a) | Bez vstupů; vrátí `_Ctx(db)` s testovací session. |
| <a id="symbol-9527cf6fdbb82273"></a>`SYMBOL-9527cf6fdbb82273` · 290 | `test_new02_klasifikuje_prioritni_zdroj.lambda#1`, hodnota čtení pro `_rada` | [případ 1.9 `test_new02_klasifikuje_prioritni_zdroj`](#symbol-e96688acdede3487) | Vstup: minuta. Vrátí 3,7 ve 30. minutě, jinak 4,4 mmol/l. |
| <a id="symbol-3b547f1f4b10c45b"></a>`SYMBOL-3b547f1f4b10c45b` · 311 | `test_new02_prioritni_libre_s_hypem_je_hit.lambda#1`, hodnota čtení pro `_rada` | [případ 1.10 `test_new02_prioritni_libre_s_hypem_je_hit`](#symbol-eb5d9bb865d2c61e) | Vstup: minuta. Vrátí 3,7 ve 30. minutě, jinak 4,4 mmol/l. |
| <a id="symbol-acb04821ea636574"></a>`SYMBOL-acb04821ea636574` · 161 | `main.@group:1.@test:4.@every:1`, predikát `every` | [případ 5.4 `main.@group:1.@test:4`](#symbol-e92ca9b188550fac) | Bod je ze zdroje `dexcom_share`. |
| <a id="symbol-831ec663fda3916c"></a>`SYMBOL-831ec663fda3916c` · 205 | `main.@group:1.@test:7.@any:1`, predikát `any` | [případ 5.7 `main.@group:1.@test:7`](#symbol-eb700c1939252e40) | Čas bodu je po `now`. |
| <a id="symbol-1b0ce6c5ddd45cb2"></a>`SYMBOL-1b0ce6c5ddd45cb2` · 220 | `main.@group:2.spust.@onException:1`, pojmenovaný argument `onException:` | [helper `main.@group:2.spust`](#symbol-c0c58b420aed04ad) | Asynchronně přidá kód do seznamu `zaznam`. |
| <a id="symbol-c86c2c7b92ef2c38"></a>`SYMBOL-c86c2c7b92ef2c38` · 229 | `main.@group:2.@test:1.@spust:1`, fetch pro `spust` | [případ 5.8 `main.@group:2.@test:1`](#symbol-dfa614ed7370a032) | Vyhodí `TimeoutException`. |
| <a id="symbol-332104c1739092f2"></a>`SYMBOL-332104c1739092f2` · 246–249 | `main.@group:2.@test:2.@spust:1`, fetch pro `spust` | [případ 5.9 `main.@group:2.@test:2`](#symbol-47f2600e132406cf) | Dekóduje text HTML chybové stránky jako JSON (selže) a jinak vrátí `null`. |
| <a id="symbol-60ca66e9407885b5"></a>`SYMBOL-60ca66e9407885b5` · 256–260 | `main.@group:2.@test:3.@spust:1`, fetch pro `spust` | [případ 5.10 `main.@group:2.@test:3`](#symbol-ecd1ed9f6b006549) | Dekóduje JSON s textovým `data` a přetypuje ho na mapu, takže selže typem. |
| <a id="symbol-8dca8585fc9c5ab1"></a>`SYMBOL-8dca8585fc9c5ab1` · 266 | `main.@group:2.@test:4.@spust:1`, fetch pro `spust` | [případ 5.11 `main.@group:2.@test:4`](#symbol-0d11fbf7c6080a42) | Vyhodí `SocketException`. |
| <a id="symbol-bf870dd9c08c1c26"></a>`SYMBOL-bf870dd9c08c1c26` · 269 | `main.@group:2.@test:4.@spust:2`, fetch pro `spust` | [případ 5.11 `main.@group:2.@test:4`](#symbol-0d11fbf7c6080a42) | Vyhodí `http.ClientException`. |
| <a id="symbol-42f24f0e73b940ff"></a>`SYMBOL-42f24f0e73b940ff` · 276 | `main.@group:2.@test:5.@spust:1`, fetch pro `spust` | [případ 5.12 `main.@group:2.@test:5`](#symbol-cc011e7e7743a105) | Vrátí `null` (úspěch). |
| <a id="symbol-3b75cef26add8a6d"></a>`SYMBOL-3b75cef26add8a6d` · 277 | `main.@group:2.@test:5.@spust:2`, fetch pro `spust` | [případ 5.12 `main.@group:2.@test:5`](#symbol-cc011e7e7743a105) | Vrátí `llu_http_400`. |
| <a id="symbol-cd9e92a2b3151191"></a>`SYMBOL-cd9e92a2b3151191` · 385 | `main.@group:3.@test:5.@every:1`, predikát `every` | [případ 5.17 `main.@group:3.@test:5`](#symbol-c1c49c62b5a3e889) | Bod je ze zdroje `dexcom_share`. |
| <a id="symbol-02e40e4c8825ffc8"></a>`SYMBOL-02e40e4c8825ffc8` · 579 | `main.@group:5.@test:2.@every:1`, predikát `every` | [případ 5.24 `main.@group:5.@test:2`](#symbol-8300f3907e86b9d4) | Bod je ze zdroje `dexcom_share`. |
| <a id="symbol-91136506e3937dcd"></a>`SYMBOL-91136506e3937dcd` · 583 | `main.@group:5.@test:2.@map:1`, projekce `map` | [případ 5.24 `main.@group:5.@test:2`](#symbol-8300f3907e86b9d4) | Vrátí `sourceId` cíle. |
| <a id="symbol-69a65feb91b1b4eb"></a>`SYMBOL-69a65feb91b1b4eb` · 616 | `main.@group:5.@test:3.@map:1`, projekce `map` | [případ 5.25 `main.@group:5.@test:3`](#symbol-0dffe4501f8f6a3f) | Vrátí zdroj bodu. |
| <a id="symbol-4920b5f9edb221a0"></a>`SYMBOL-4920b5f9edb221a0` · 685 | `main.@group:5.@test:7.@map:1`, projekce `map` | [případ 5.29 `main.@group:5.@test:7`](#symbol-c1458934d5716dad) | Vrátí zdroj bodu řady. |
| <a id="symbol-476abd5cad85b5c7"></a>`SYMBOL-476abd5cad85b5c7` · 689 | `main.@group:5.@test:7.@firstWhere:1`, predikát `firstWhere` | [případ 5.29 `main.@group:5.@test:7`](#symbol-c1458934d5716dad) | První bod řady je ze zdroje `dexcom_share`. |
| <a id="symbol-342d35984349b6f4"></a>`SYMBOL-342d35984349b6f4` · 690 | `main.@group:5.@test:7.@map:2`, projekce `map` | [případ 5.29 `main.@group:5.@test:7`](#symbol-c1458934d5716dad) | Vrátí hodnotu bodu. |
| <a id="symbol-668283aacbe3e545"></a>`SYMBOL-668283aacbe3e545` · 712 | `main.@group:5.@test:8.@every:1`, predikát `every` | [případ 5.30 `main.@group:5.@test:8`](#symbol-2bb5aaff7cb4e6b8) | Bod je ze zdroje `dexcom_share`. |
| <a id="symbol-0b26f73fb6ac671a"></a>`SYMBOL-0b26f73fb6ac671a` · 131 | `_FakeDao.existsByTimestamp.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestamp`](#symbol-6a1e7267972a4637) | Řádek má týž okamžik. |
| <a id="symbol-b15eb52e4bcac957"></a>`SYMBOL-b15eb52e4bcac957` · 139 | `_FakeDao.existsByTimestampAndSource.@any:1`, predikát `any` | [helper `_FakeDao.existsByTimestampAndSource`](#symbol-2e5379e0267c627f) | Řádek má týž okamžik a zdroj. |
| <a id="symbol-a324d07f1639ddbc"></a>`SYMBOL-a324d07f1639ddbc` · 162 | `_FakeDao.getRecentForArbitration.@where:1`, predikát `where` | [helper `_FakeDao.getRecentForArbitration`](#symbol-310cb0c69fca303c) | Řádek není starší než hranice. |
| <a id="symbol-84dc5c0d6ae00854"></a>`SYMBOL-84dc5c0d6ae00854` · 163 | `_FakeDao.getRecentForArbitration.@sort:1`, porovnání `sort` | [helper `_FakeDao.getRecentForArbitration`](#symbol-310cb0c69fca303c) | Řadí od nejnovějšího času. |
| <a id="symbol-30a453e4ed64c68f"></a>`SYMBOL-30a453e4ed64c68f` · 169–176 | `_zaznam.@callback:1`, vrácený záznamník alarmu | [helper `_zaznam`](#symbol-73f605492bbe8e4d) | Asynchronně přidá hodnotu do seznamu; ostatní pojmenované argumenty ignoruje. |
| <a id="symbol-1f3d3da396cf3a76"></a>`SYMBOL-1f3d3da396cf3a76` · 434 | `main.@group:1.@test:3.@where:1`, predikát `where` | [případ 6.3 `main.@group:1.@test:3`](#symbol-fb8b1b2aa34b0c91) | Přihlášení patří účtu B (počet před tikem). |
| <a id="symbol-ce322bc2838545c3"></a>`SYMBOL-ce322bc2838545c3` · 441 | `main.@group:1.@test:3.@where:2`, predikát `where` | [případ 6.3 `main.@group:1.@test:3`](#symbol-fb8b1b2aa34b0c91) | Přihlášení patří účtu B (počet po tiku). |
| <a id="symbol-22f67290881501d9"></a>`SYMBOL-22f67290881501d9` · 647 | `main.@group:2.@test:1.@callback:1`, přiřazení `credentialsProvider` | [případ 6.12 `main.@group:2.@test:1`](#symbol-f5d0b8a85afa418f) | Asynchronně vrátí testovací údaje účtu A (neopisují se). |
| <a id="symbol-c0173e88fa9dddf6"></a>`SYMBOL-c0173e88fa9dddf6` · 681 | `main.@group:2.@test:2.@callback:1`, přiřazení `credentialsProvider` | [případ 6.13 `main.@group:2.@test:2`](#symbol-c72b7fc434ff01ea) | Asynchronně vrátí testovací údaje účtu A. |
| <a id="symbol-468de685c2710b2e"></a>`SYMBOL-468de685c2710b2e` · 709 | `main.@group:2.@test:3.@callback:1`, přiřazení `credentialsProvider` | [případ 6.14 `main.@group:2.@test:3`](#symbol-a8bbad229d234886) | Asynchronně vrátí aktuální hodnotu proměnné `udaje` (nejprve A, potom B). |
| <a id="symbol-2816016d598160c0"></a>`SYMBOL-2816016d598160c0` · 751 | `main.@group:2.@test:4.@where:1`, predikát `where` | [případ 6.15 `main.@group:2.@test:4`](#symbol-3f2676ff92302f72) | Přihlášení s e-mailem účtu A. |
| <a id="symbol-9989f9e70595d46d"></a>`SYMBOL-9989f9e70595d46d` · 797 | `main.@group:2.@test:6.@callback:1`, přiřazení `credentialsProvider` | [případ 6.17 `main.@group:2.@test:6`](#symbol-aa2fb9b7da824994) | Asynchronně vrátí testovací údaje účtu A. |

## Rozsah důkazu

Název testu nerozšiřuje to, co dokládají jeho aserce. Názvy jako „nikdy“, „nesmí“ nebo „noc“ popisují záměr autora testu; co test opravdu požaduje, uvádí vždy assert contract a meze. Docstringy a komentáře o incidentech, rozhodnutích majitele, stavu před opravou („Dnes: … SPADNE“) a dřívějším kódu jsou historické poznámky, ne výsledek této reference. Kde komentář odporuje kódu, platí kód.

Rozsahy řádků jsou čerstvé z revize `472c9978d`. U souboru `alarm_prioritni_senzor_2026_09_25_test.dart` přibyl proti zmrazenému pinu 23. 10. řádek 316 (komentář „Z5“), proto se čerstvé rozsahy od ř. 316 liší o jeden řádek; zmrazený rozsah je u dotčených identit uveden jako historie. Soubor `b8_cgm_relace_zmena_uctu_2026_10_test.dart` má jiný SHA než zmrazený pin, rozsahy všech jeho identit se ale shodují. Přiřazení všech 267 existujících identit k případům, pomocným definicím, registraci a vnořeným funkcím zachovává doprovodná evidence modulů. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest ani flutter test, import aplikace do nástroje, databázi, HTTP klienta ani zařízení. Dart soubory jsem rozebral vlastním statickým výčtem tokenů, ne Dart SDK. Fixture `backend/tests/conftest.py` (`db`, `test_user`) a produkční moduly (monitory výsledků, registr úloh, `config.py`, report, mobilní služby CGM, Nerušit, priority zdrojů, `pref_keys.dart`, `injection.dart`) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Hodnoty produkčních konstant (okna, lhůty, prahy, ID kanálů) tato stránka neuvádí, pokud je neuvádí sám test. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
