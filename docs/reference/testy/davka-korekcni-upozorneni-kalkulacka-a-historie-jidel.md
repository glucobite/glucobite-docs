# Testy dávky: korekční upozornění, karta kalkulačky a historie jídel

**Vlastník oblasti:** vývoj / testy informačních upozornění při korekci, stavu kalkulačky bez dávky, upozornění na nedávnou léčbu hypoglykemie, převodu sacharidů, obnovy smazaného jídla po synchronizaci, DAO jídelních událostí a historie jídla v Deníku a na kartě návrhu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/core/utils/upozorneni_korekce_2026_10_02_test.dart` | `8870d02258fb5eaced4ce5af5a11b6052dbf1798f03a80f73685e3708f3eb0f2` | 332 |
| `mobile/test/jidlo_obnova_po_409_2026_09_23_test.dart` | `a275e5f3687caa80a868b1a427d5db44552e02a8365adfe37da03b12c0d1b048` | 598 |
| `mobile/test/meal_event_dao_server_id_2026_09_23_test.dart` | `21653244e1c621ebda3a3fa240616e7cb90de8d96f79620c6c9392a2c3b6789a` | 188 |
| `mobile/test/presentation/bolus_no_dose_explains_test.dart` | `593b13a51703a6cce44ef5a896d3768cd0cd999473f7582609ecea60b0971aad` | 223 |
| `mobile/test/presentation/bolus_rescue_disclaimer_test.dart` | `cced43527f93bee34d845bc7057cbbb6add1f83bd45bbe8384a974357dbc0c8e` | 172 |
| `mobile/test/presentation/carbs_scaler_test.dart` | `ec5a7a28b7b1a23fb57faeca7a601643ad6f48a98c1d3622bd1a44086746e8a4` | 24 |
| `mobile/test/presentation/historie_hledani_id_jidla_2026_09_28_test.dart` | `19c319c0b2e1b8eeb121984f6b378bfe8acd45b4a94ae5d5802aaccc68f47327` | 154 |
| `mobile/test/presentation/historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | `c832346dedc321a892f733513ba5e805db675ea3ad5f2ee9946a83649db2490d` | 393 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Testy dávky: záchrana, rozpad, strop a druhá dávka](davka-zachrana-rozpad-strop-a-druha-davka.md) · [Korekční upozornění v mobilu](../../technika/iob-casova-osa-a-upozorneni.md) · [Řízení kalkulačky](../../technika/kalkulacka-rizeni.md) · [Karta návrhu](../../technika/karta-navrhu.md) · [Historie jídla](../../technika/historie-jidla-a-nabidka.md) · [Obnovení předlohy](../../technika/katalog-rozhodnuti.md) · [Místní jídelní událost](../../technika/jidelni-udalosti-uloziste.md)

Osm mobilních testových modulů Flutteru. Hlídají informační upozornění při korekci N1 až N3 (podmínky podle společného fixture se serverem, vstupy, hlavní obrazovku, box a texty), obnovu dřív smazaného jídla po odpovědi 409 a výpisy katalogu bez limitu 100, DAO jídelních událostí podle serverového ID, stav kalkulačky bez dávky a jeho vysvětlení na kartě, upozornění na nedávnou léčbu hypoglykemie bez změny návrhu dávky, převod sacharidů pro kalkulačku, převod ID jídla při importu z hledání v Deníku a historii jídla podle názvu. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 196 evidovaných identit: 57 terminálních test cases, 42 vlastních pomocných definic, 40 registračních kořenů (osm mobilních `main`, jejich skupiny a lifecycle `setUpAll`, `setUp` a `tearDown`) a 57 vnořených callbacků (35 v případech, 22 v pomocných definicích a registracích). Každá identita má níže vlastní kotvu a vlastní popis. Nové symboly mimo zmrazené universe vlastní výčet nenašel.

## Jednotky a vazba na výpočetní karty

Glykemie a korekční cíl jsou v mmol/l, rychlost změny glykemie v mmol/l/min, aktivní inzulin (IOB) a návrhy dávky v jednotkách inzulinu U, sacharidy a porce v g. ICR (g/U) a ISF (mmol/l/U) se v testech objevují jen jako chybějící vstupy kalkulačky, bez číselné hodnoty. Časy jsou místní nebo UTC podle zápisu v testu, stáří v min nebo h. ID jídel, počty řádků, volání a položek jsou bez jednotky. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky ani IOB tato stránka nemění ani nehodnotí: návrhy dávky v testech jsou pevné odpovědi atrapy serveru a informační upozornění dávku nemění.

- [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile) — podmínky informačních upozornění N1 až N3 (glykemie a cíl v mmol/l, rychlost v mmol/l/min, IOB v U, jídlo 30–180 min) a textová hodnota IOB.
- [CALC-CORRECTION-WARNING-TARGET](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-warning-target) — korekční cíl pro upozornění v mmol/l zaokrouhlený na 0,1 mmol/l a výběr posledního jídla do `now`.
- [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility) — viditelnost boxu upozornění, přepínač a texty.
- [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost) — rychlost změny glykemie v mmol/l/min ze série jednoho senzoru.
- [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md) — čtení polí odpovědi `/suggest` (`missing_inputs`, `upozorneni_korekce`) a jejich výchozí hodnoty.
- [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md) — stavy mobilní kalkulačky (připravený návrh, nedostatek dat) a vstupy požadavku na server.
- [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md) — co karta návrhu zobrazí ve stavu nedostatku dat.
- [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice) — stáří poslední léčby hypoglykemie v celých minutách s oknem 2 h.
- [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) — převod sacharidů předlohy v g na zadané množství s mezí 500 g.
- [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection) — výběrové podmínky DAO jídelních událostí (smazané, serverové ID, rozsah dat).
- [CALC-HISTORY-SEARCH-IMPORT](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import) — import výsledků hledání v Deníku a překlad ID jídla.

Komentáře a dokumentační komentáře testů uvádějí záměr a odvození čísel. Jde o tvrzení autora testu, ne o nový výpočet této reference. Kde komentář nebo název testu odporuje kódu, platí kód; rozpor je uveden v mezích případu nebo u pomocné definice.

## Modul 1: `upozorneni_korekce_2026_10_02_test.dart`

**Zdroj:** `mobile/test/core/utils/upozorneni_korekce_2026_10_02_test.dart`

Mobilní testy B9 (medicínský audit 2026-10) informačních upozornění při korekci N1, N2 a N3: čistá funkce [`upozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-c5346028c21f7fc4) nad společným fixture `../backend/tests/fixtures/upozorneni_korekce_2026_10_02.json` (konstanta `_fixture`, ř. 29; tentýž soubor podle komentáře ř. 6–9 čte i [serverový případ nad stejným fixture](davka-zachrana-rozpad-strop-a-druha-davka.md#symbol-6bb02b58daae70a5)), příprava korekčního cíle [`korekcniCilProUpozorneni`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-0d1bea615171b30e), výběr posledního jídla [`posledniJidloDo`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-8a5329f46999ad43), čtení pole `upozorneni_korekce` v [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e), rychlost pro N2 [`DashboardBloc.rychlostProUpozorneniKorekce`](../mobile/dashboard-bloc.md#symbol-00f62403fa9bba18), obal hlavní obrazovky [`upozorneniKorekceProDashboard`](../mobile/prehled-cgm-a-graf.md#symbol-aa8fdef5f2e04858), box [`UpozorneniKorekceBox`](../mobile/korekcni-upozorneni-box.md#symbol-584684ef7166b5db) a texty [`textyUpozorneniKorekce`](../mobile/korekcni-upozorneni-box.md#symbol-b72a022947c93220) v češtině, angličtině a slovenštině. Fixture se zde nečetl; počet a obsah jeho případů ani jejich golden hodnoty proto stránka neuvádí. Testy se podle komentáře ř. 9 spouštějí z `mobile/`. Komentář ř. 3–4 popisuje stav před B9 („dnes spadne“). Proměnné bez vlastní identity: `data` a `now` skupiny 1 (ř. 80–82), `now` skupiny 3 (ř. 201), `jidloV` a `n1n2` skupiny 4 (ř. 269–273).

### Dohledatelné test cases

<a id="symbol-d680eecbb3be7a6f"></a>
#### 1. Výsledek N1 až N3 se shoduje s očekáváním společného fixture

**ID:** `SYMBOL-d680eecbb3be7a6f` · **Callback:** `84–98` · **Původní název:** `${p['nazev']} _2026_10_02`

**Příprava:** Pro jeden případ `p` fixture [`upozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-c5346028c21f7fc4) s glykemií `cgm` v mmol/l, korekčním cílem `korekcni_cil` v mmol/l, rychlostí `rychlost` v mmol/l/min, časem posledního jídla `posledni_jidlo`, IOB `iob` v U (převody `_num` a `_dt`) a časem `now` z fixture.

**Požadovaný assert contract:** Seznam upozornění se rovná seznamu `ocekavano` převedenému přes `_ocekavane` (kód, čas jídla a IOB v U; rovnost objektů [`UpozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-fe0b9d7b619c9ff4)).

**Meze:** Golden hodnoty jsou jen ve fixture, který se nečetl; případ dokládá shodu s fixture, ne správnost podmínek. Jedna identita odpovídá tolika běhům, kolik případů fixture obsahuje. Kód jiný než N1 a N2 převede `_ocekavane` na N3. Na serveru stejný fixture čte [serverový případ nad stejným fixture](davka-zachrana-rozpad-strop-a-druha-davka.md#symbol-6bb02b58daae70a5). Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-0e219b2bef501aa9"></a>
#### 2. Korekční cíl z profilu, jinak střed rozmezí zaokrouhlený na 0,1 mmol/l

**ID:** `SYMBOL-0e219b2bef501aa9` · **Callback:** `103–128` · **Původní název:** `korekční cíl z profilu, jinak střed rozmezí _2026_10_02`

**Příprava:** [`korekcniCilProUpozorneni`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-0d1bea615171b30e) třikrát: profil 5,8 mmol/l s rozmezím 3,8–7,8 mmol/l; profil `null` s rozmezím 3,8–7,8 mmol/l; profil `null` s rozmezím 3,9–10,0 mmol/l.

**Požadovaný assert contract:** Výsledky 5,8 mmol/l, 5,8 mmol/l a 7,0 mmol/l (přesná rovnost hodnot `double`).

**Meze:** Aritmetický střed třetího rozmezí je 6,95 mmol/l; test vyžaduje 7,0 mmol/l, tedy zaokrouhlení na 0,1 mmol/l podle reference [CALC-CORRECTION-WARNING-TARGET](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-warning-target). Název testu („střed rozmezí“) zaokrouhlení nezmiňuje. Vazba: [CALC-CORRECTION-WARNING-TARGET](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-warning-target).

<a id="symbol-1dae396ba8f2839a"></a>
#### 3. Poslední jídlo do teď, budoucí jídlo se nebere

**ID:** `SYMBOL-1dae396ba8f2839a` · **Callback:** `130–144` · **Původní název:** `poslední jídlo do teď (budoucí se nebere) _2026_10_02`

**Příprava:** `now` 2. 10. 2026 12:00 UTC; [`posledniJidloDo`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-8a5329f46999ad43) nad časy jídel 9:00, 11:00 a 12:30 UTC; podruhé nad prázdným seznamem.

**Požadovaný assert contract:** Výsledek 2. 10. 2026 11:00 UTC; pro prázdný seznam `null`.

**Meze:** Jídlo přesně v čase `now` netestuje. Vazba: [CALC-CORRECTION-WARNING-TARGET](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-warning-target).

<a id="symbol-95baa7126ff1f0f9"></a>
#### 4. Odpověď /suggest načte pole upozorneni_korekce a přeskočí neznámé položky

**ID:** `SYMBOL-95baa7126ff1f0f9` · **Callback:** `146–168` · **Původní název:** `odpověď /suggest: pole upozorneni_korekce se načte _2026_10_02`

**Příprava:** [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) s mapou (`confidence` `high`, `midi_count` 0, prázdné `warnings`) a polem `upozorneni_korekce` s pěti položkami: N2; N1 s `jidlo_v` 2. 10. 2026 11:00 UTC; N3 s `iob_u` 1,2 U; neznámý kód N9; řetězec `nesmysl`. Podruhé stejná mapa bez pole.

**Požadovaný assert contract:** Kódy [`UpozorneniKorekce.kodText`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-0f38618b9b13208c) jsou v pořadí `N2`, `N1`, `N3`; třetí položka má `iobU` 1,2 U; odpověď bez pole má seznam `upozorneniKorekce` prázdný.

**Meze:** Čas jídla N1 ani texty položek nekontroluje. Komentář ř. 161 („starší server pole neposílá“) popisuje druhou mapu. Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md), [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-e030ca5badc840e2"></a>
#### 5. Rychlost pro N2 se počítá jen z řady vybraného senzoru

**ID:** `SYMBOL-e030ca5badc840e2` · **Callback:** `172–197` (volání na ř. 170) · **Původní název:** `rychlost N2 = trendRateForAlarm nad řadou VYBRANÉHO senzoru _2026_10_02`

**Příprava:** Čas `t0` 2. 10. 2026 12:00 UTC. Řada 20 řádků `_row` po 1 min: deset bodů `libre_api` s hodnotou 9,0 + 0,05 × i mmol/l pro i = 9 až 0 (pokles 0,05 mmol/l/min k času `t0`) a deset bodů `dexcom_share` s hodnotou 9,0 − 0,1 × i mmol/l (vzestup). [`DashboardBloc.rychlostProUpozorneniKorekce`](../mobile/dashboard-bloc.md#symbol-00f62403fa9bba18) se zdrojem `libre_api`, `dexcom_share` a `null`.

**Požadovaný assert contract:** Pro `libre_api` nenull rychlost −0,05 mmol/l/min s tolerancí 0,005 mmol/l/min; pro `dexcom_share` rychlost větší než 0 mmol/l/min; bez zvoleného zdroje `null`.

**Meze:** Že výpočet jde přes `trendRateForAlarm` (název testu), aserce nedokládají; dokládají jen hodnotu a znaménko. Přesnou rychlost řady Dexcom (+0,1 mmol/l/min podle dat) nekontroluje. Vazba: [CALC-CGM-TREND-CENTROIDS](../../medicina/cgm-rychlost.md#centroidy-rychlost), [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-b5db684e74a14882"></a>
#### 6. Aktivní inzulin 0,6 U nad korekčním cílem vede jen na N3

**ID:** `SYMBOL-b5db684e74a14882` · **Callback:** `223–226` · **Původní název:** `aktivní inzulin 0,6 U nad cílem ⇒ N3 _2026_10_02`

**Příprava:** [`upozorneniKorekceProDashboard`](../mobile/prehled-cgm-a-graf.md#symbol-aa8fdef5f2e04858) se stavem `stav(iob: 0.6)`: glykemie 9,0 mmol/l před 2 min, korekční cíl profilu 5,8 mmol/l, IOB 0,6 U, bez rychlosti a bez jídel.

**Požadovaný assert contract:** Kódy `kodText` jsou přesně `[N3]`.

**Meze:** Hodnotu IOB v textu ani vypínač nekontroluje. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile), [CALC-CORRECTION-WARNING-TARGET](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-warning-target).

<a id="symbol-c0780b5723d44b09"></a>
#### 7. Pod korekčním cílem ani při poklesu žádné upozornění

**ID:** `SYMBOL-c0780b5723d44b09` · **Callback:** `228–234` · **Původní název:** `pod korekčním cílem ani při poklesu nic _2026_10_02`

**Příprava:** `stav(cgm: 5.5, iob: 2, rychlost: -0.1)`: glykemie 5,5 mmol/l pod cílem 5,8 mmol/l, IOB 2 U, rychlost −0,1 mmol/l/min.

**Požadovaný assert contract:** Prázdný seznam.

**Meze:** Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-eb5e94f57d478415"></a>
#### 8. Stará glykemie nevede na žádné upozornění

**ID:** `SYMBOL-eb5e94f57d478415` · **Callback:** `236–242` · **Původní název:** `stará glykémie ⇒ nic (korekce se neposuzuje) _2026_10_02`

**Příprava:** `stav(stara: true, iob: 2, rychlost: -0.1)`: glykemie 9,0 mmol/l změřená před 40 min, `isDataStale` `true`, IOB 2 U, rychlost −0,1 mmol/l/min.

**Požadovaný assert contract:** Prázdný seznam.

**Meze:** Hranici stáří mezi 2 a 40 min netestuje; zda rozhoduje příznak `isDataStale`, nebo stáří měření, test neodliší. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-159b8e7865fe1e6b"></a>
#### 9. Smazané jídlo nevede na N1, nesmazané ano

**ID:** `SYMBOL-159b8e7865fe1e6b` · **Callback:** `244–258` · **Původní název:** `smazané jídlo se nebere _2026_10_02`

**Příprava:** Jídlo `_jidlo` před 1 h (60 min), jednou smazané a jednou nesmazané; glykemie 9,0 mmol/l, IOB 0,0 U.

**Požadovaný assert contract:** Se smazaným jídlem prázdný seznam; s nesmazaným kódy přesně `[N1]`.

**Meze:** Hranice 30 a 180 min okna N1 netestuje. Vazba: [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

<a id="symbol-56f8c8e498dfc08e"></a>
#### 10. N1 a N2 v jednom boxu se dvěma řádky

**ID:** `SYMBOL-56f8c8e498dfc08e` · **Callback:** `277–295` · **Původní název:** `N1 + N2 ⇒ jeden box, dva řádky _2026_10_02`

**Příprava:** Přepínač `upozorneniKorekceZapnuto` `true`; [`UpozorneniKorekceBox`](../mobile/korekcni-upozorneni-box.md#symbol-584684ef7166b5db) se seznamem `n1n2` (N2 a N1 s jídlem ve 12:15) v `appka` (čeština).

**Požadovaný assert contract:** Právě jeden widget s klíčem `upozorneni_korekce_box`; právě jednou text N2 o poklesu glykemie a právě jednou text N1 s časem jídla 12:15. Oba texty vykají (komentář ř. 281).

**Meze:** Pořadí řádků nekontroluje. Celé znění je v kódu testu (ř. 284 a 290–291), stránka ho neopakuje. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-411cd5d1b9c00765"></a>
#### 11. Vypnutý přepínač box skryje

**ID:** `SYMBOL-411cd5d1b9c00765` · **Callback:** `297–301` · **Původní název:** `vypnutý vypínač ⇒ nic _2026_10_02`

**Příprava:** Přepínač `upozorneniKorekceZapnuto` `false`; box se seznamem `n1n2`.

**Požadovaný assert contract:** Žádný widget s klíčem `upozorneni_korekce_box`.

**Meze:** Přepínač vrátí na `true` `tearDown` skupiny. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-7226877fc439625b"></a>
#### 12. Prázdný seznam box nevykreslí

**ID:** `SYMBOL-7226877fc439625b` · **Callback:** `303–308` · **Původní název:** `prázdný seznam ⇒ nic _2026_10_02`

**Příprava:** Box s prázdným seznamem upozornění; případ přepínač nenastavuje.

**Požadovaný assert contract:** Žádný widget s klíčem `upozorneni_korekce_box`.

**Meze:** Stav přepínače závisí na výchozí hodnotě nebo na `tearDown` předchozího případu. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility).

<a id="symbol-db529913776ad9b6"></a>
#### 13. Text N3 s 0,6 U v češtině, angličtině a slovenštině

**ID:** `SYMBOL-db529913776ad9b6` · **Callback:** `310–330` · **Původní název:** `N3 text s číslem (cs, en, sk) _2026_10_02`

**Příprava:** [`textyUpozorneniKorekce`](../mobile/korekcni-upozorneni-box.md#symbol-b72a022947c93220) se seznamem jednoho N3 s IOB 0,6 U a s lokalizací `cs`, `en` a `sk`.

**Požadovaný assert contract:** Česky přesně jeden text s „0,6 U inzulinu“ ve vykající větě (celé znění ř. 316–317); anglicky jediný text obsahuje „0.6 U of insulin“; slovensky jediný text obsahuje „0,6 U inzulínu“.

**Meze:** Komentář ř. 314 o vykání se týká českého textu. Vazba: [CALC-CORRECTION-WARNING-VISIBILITY](../mobile/korekcni-upozorneni-box.md#calc-correction-warning-visibility), [CALC-CORRECTION-INFORMATION-WARNINGS](../../technika/iob-casova-osa-a-upozorneni.md#calc-correction-information-warnings-mobile).

### Vlastní pomocné definice a registrace

<a id="symbol-c65429ea2ad5e921"></a>
#### `_dt`

**ID:** `SYMBOL-c65429ea2ad5e921` · **Umístění:** `31` · **Role:** pomocná definice

Převede řetězec ISO 8601 z fixture na `DateTime` přes `DateTime.parse`; `null` vrátí `null`. Použití: 1 z 13 případů modulu ([`main.@group:1.@test:1`](#symbol-d680eecbb3be7a6f)); v definici [`_ocekavane`](#symbol-ad068acc8a610b14).

<a id="symbol-217d051a659f3665"></a>
#### `_num`

**ID:** `SYMBOL-217d051a659f3665` · **Umístění:** `33` · **Role:** pomocná definice

Převede číslo z fixture (celé i desetinné) na `double`; `null` vrátí `null`. Slouží pro glykemii a korekční cíl v mmol/l, rychlost v mmol/l/min a IOB v U. Použití: 1 z 13 případů modulu ([`main.@group:1.@test:1`](#symbol-d680eecbb3be7a6f)); v definici [`_ocekavane`](#symbol-ad068acc8a610b14).

<a id="symbol-ad068acc8a610b14"></a>
#### `_ocekavane`

**ID:** `SYMBOL-ad068acc8a610b14` · **Umístění:** `35–46` · **Role:** pomocná definice

Z jednoho očekávaného objektu fixture sestaví [`UpozorneniKorekce`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-fe0b9d7b619c9ff4): kód `N1` dá [`UpozorneniKorekceKod`](../mobile/iob-casova-osa-a-upozorneni.md#symbol-b856905eaa390979) `n1`, `N2` dá `n2` a jakýkoli jiný kód `n3`; čas jídla `jidlo_v` převede přes `_dt` a IOB `iob_u` v U přes `_num`. Použití: 1 z 13 případů modulu ([`main.@group:1.@test:1`](#symbol-d680eecbb3be7a6f)).

<a id="symbol-a50744cd3cf41ded"></a>
#### `_jidlo`

**ID:** `SYMBOL-a50744cd3cf41ded` · **Umístění:** `48–61` · **Role:** pomocná definice

Vytvoří `MealEventEntity` oběda (lokální ID 1, `mealId` 1, porce 1 `porce`, stav `synced`) s časem `t`; `smazane` nastaví `isDeleted`. Použití: 1 z 13 případů modulu ([`main.@group:3.@test:4`](#symbol-159b8e7865fe1e6b)).

<a id="symbol-0bcaaca4b22ff59d"></a>
#### `_row`

**ID:** `SYMBOL-0bcaaca4b22ff59d` · **Umístění:** `63–76` · **Role:** pomocná definice

Vytvoří `GlucoseReadingRow` se zdrojem `source`, hodnotou `value` v mmol/l a časem `ts`; kalibrace i smazání `false`, stav `synced`. Použití: 1 z 13 případů modulu ([`main.@group:2.@test:4`](#symbol-e030ca5badc840e2)).

<a id="symbol-26002fb03d6e12e9"></a>
#### `main`

**ID:** `SYMBOL-26002fb03d6e12e9` · **Umístění:** `78–332` · **Role:** registrační kořen

Lokální `void main()` registruje čtyři skupiny.

<a id="symbol-51f8ab0addc4f24c"></a>
#### `main.@group:1`

**ID:** `SYMBOL-51f8ab0addc4f24c` · **Umístění:** `79–100` · **Role:** registrační kořen

Registruje skupinu „⭐ B9 shoda se serverem (společný fixture)“. Při registraci synchronně načte fixture `_fixture` jako JSON, čas `now` z klíče `now` a v cyklu (ř. 83–99) zaregistruje jeden případ pro každý prvek seznamu `pripady`. Počet běhů tedy určuje fixture; zmrazený inventář má pro ně jedinou identitu `main.@group:1.@test:1`. Chybějící nebo neplatný fixture by selhal už při registraci.

<a id="symbol-f0637ce812f11c8b"></a>
#### `main.@group:2`

**ID:** `SYMBOL-f0637ce812f11c8b` · **Umístění:** `102–198` · **Role:** registrační kořen

Registruje skupinu „⭐ B9 vstupy“ se čtyřmi případy.

<a id="symbol-594674f964dcefee"></a>
#### `main.@group:3`

**ID:** `SYMBOL-594674f964dcefee` · **Umístění:** `200–259` · **Role:** registrační kořen

Registruje skupinu „⭐ B9 hlavní obrazovka“: čas `now` = `DateTime.now()` při registraci, lokální funkci `stav` a čtyři případy.

<a id="symbol-8653072f26af3698"></a>
#### `main.@group:3.stav`

**ID:** `SYMBOL-8653072f26af3698` · **Umístění:** `202–221` · **Role:** pomocná definice · **Vlastník:** [`main.@group:3`](#symbol-594674f964dcefee)

Sestaví `DashboardState`: glykemie `cgm` (výchozí 9,0 mmol/l) změřená před 2 min, nebo před 40 min při `stara`; `isDataStale` = `stara`; rozmezí 3,8–7,8 mmol/l; korekční cíl profilu 5,8 mmol/l; IOB `iob` (výchozí 0,0 U); rychlost `rychlost` v mmol/l/min (výchozí `null`); seznam jídel `jidla` (výchozí prázdný). Použití: 4 z 13 případů modulu ([`main.@group:3.@test:1`](#symbol-b5db684e74a14882), [`main.@group:3.@test:2`](#symbol-c0780b5723d44b09), [`main.@group:3.@test:3`](#symbol-eb5e94f57d478415), [`main.@group:3.@test:4`](#symbol-159b8e7865fe1e6b)).

<a id="symbol-98eaac94296d3ff2"></a>
#### `main.@group:4`

**ID:** `SYMBOL-98eaac94296d3ff2` · **Umístění:** `261–331` · **Role:** registrační kořen

Registruje skupinu „⭐ B9 box“: lokální funkci `appka`, čas jídla `jidloV` 2. 10. 2026 12:15 (místní čas), seznam `n1n2` s upozorněními N2 a N1 (N1 s časem `jidloV`), jeden `tearDown`, tři widgetové případy a jeden běžný případ.

<a id="symbol-4452f9c5f12870a2"></a>
#### `main.@group:4.appka`

**ID:** `SYMBOL-4452f9c5f12870a2` · **Umístění:** `262–267` · **Role:** pomocná definice · **Vlastník:** [`main.@group:4`](#symbol-98eaac94296d3ff2)

Obalí předaný widget do `MaterialApp` s locale `cs`, delegáty a podporovanými jazyky `AppLocalizations` a se `Scaffold`. Použití: 3 z 13 případů modulu ([`main.@group:4.@testWidgets:1`](#symbol-56f8c8e498dfc08e), [`main.@group:4.@testWidgets:2`](#symbol-411cd5d1b9c00765), [`main.@group:4.@testWidgets:3`](#symbol-7226877fc439625b)).

<a id="symbol-9852dd31128c5d08"></a>
#### `main.@group:4.@tearDown:1`

**ID:** `SYMBOL-9852dd31128c5d08` · **Umístění:** `275` · **Role:** registrační kořen

Po každém případu skupiny vrátí statický přepínač `UserSettingsService.upozorneniKorekceZapnuto` na `true`.

## Modul 2: `jidlo_obnova_po_409_2026_09_23_test.dart`

**Zdroj:** `mobile/test/jidlo_obnova_po_409_2026_09_23_test.dart`

Mobilní testy z 23. 9. 2026 (dokumentační komentář ř. 1–33 s body A až H): když push jídla bez `serverId` dostane od serveru 409 s `is_active=false` (klíč jídla na serveru existuje jako smazaný), [`SyncService.sync`](../mobile/synchronizacni-sluzba.md#symbol-ffcfa612858b1ba9) lokální řádek nesmaže, jen ho odloží do čekárny [`MealRestoreDecisionService`](../mobile/katalog-rozhodnuti.md#symbol-6d327ea9b39631b9) a otázku „obnovit, nebo nechat smazané“ položí katalog. Test používá databázi Drift v paměti, atrapy `Dio` a `ConnectivityService` (mocktail), čekárnu [`InMemoryMealRestorePendingStore`](../mobile/katalog-rozhodnuti.md#symbol-5c024308781d6975) a špiona `SpyMealRestoreService`. Zápisy synchronizace podle komentáře ř. 211–212 nesou generaci účtu v `options`, proto stuby párují i `options`. Cesta jídel je konstanta `ApiConstants.mealsPath` (podle komentářů `/meals/`; konstanta se nečetla). Pomocník `createMockUserSettingsService` z `mobile/test/helpers/mock_user_settings_service.dart` je mimo dávku a nečetl se. Proměnné bez vlastní identity: `db`, `mockDio`, `mockConnectivity`, `mockSettings`, `store`, `restoreService` a `syncService` (ř. 97–103), mapa falešných GET odpovědí `getResponses` (ř. 106) a počítadlo POST na cestu jídel `mealPosts` (ř. 109). Modul nepracuje s dávkou inzulinu ani s glykemií; čísla jsou ID jídel, počty řádků, volání a jídel.

### Dohledatelné test cases

<a id="symbol-ff6f6cf81dc21a8b"></a>
#### 1. Po 409 se smazaným klíčem lokální řádek zůstane a je v čekárně

**ID:** `SYMBOL-ff6f6cf81dc21a8b` · **Callback:** `254–272` · **Původní název:** `lokální řádek se ⛔ NESMAŽE a je v čekárně`

**Příprava:** Lokální jídlo „Zmrzlina“ bez `serverId` (`vlozLokalniJidlo`); `serverOdpovida409Smazane()` (tvar `error`, serverové ID 77); jedna synchronizace [`SyncService.sync`](../mobile/synchronizacni-sluzba.md#symbol-ffcfa612858b1ba9).

**Požadovaný assert contract:** Řádek [`MealDao.getById`](../mobile/jidelni-dao.md#symbol-fe4e7df643e380a1) existuje, `isActive` je `true` a `serverId` `null`; [`MealRestoreDecisionService.pending`](../mobile/katalog-rozhodnuti.md#symbol-2fc1a7a1e21eb3e7) má jednu položku s lokálním ID řádku, serverovým ID 77 a názvem „Zmrzlina“; [`MealRestoreDecisionService.pendingLocalIds`](../mobile/katalog-rozhodnuti.md#symbol-ea50ae97e14d1b63) je množina s tímto lokálním ID.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-ac86e144d906ab9f"></a>
#### 2. Opakované označení téhož řádku čekárnu nezdvojí

**ID:** `SYMBOL-ac86e144d906ab9f` · **Callback:** `274–281` · **Původní název:** `opakovaný 409 téhož řádku čekárnu nezdvojí (idempotence)`

**Příprava:** Lokální jídlo „Zmrzlina“; dvakrát přímo `markPending` špiona s lokálním ID, serverovým ID 77 a názvem „Zmrzlina“.

**Požadovaný assert contract:** `store.items` má jednu položku.

**Meze:** Název mluví o opakovaném 409, test ale volá `markPending` přímo, bez synchronizace a bez stubu 409. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-ec0c2ac31c6c8a16"></a>
#### 3. „Obnovit“ pošle PUT is_active=true a propojí serverové ID

**ID:** `SYMBOL-ec0c2ac31c6c8a16` · **Callback:** `285–309` · **Původní název:** `odejde PUT is_active=true a serverId se nalinkuje`

**Příprava:** „Zmrzlina“, stub 409 a synchronizace jako v bodě A; potom `serverPutObnoviOk()` a [`MealRestoreDecisionService.restore`](../mobile/katalog-rozhodnuti.md#symbol-c1c84f8a49328889) jediné položky čekárny.

**Požadovaný assert contract:** `restore` vrátí `true`; PUT na cestu jídel s ID 77 a tělem `is_active` `true` (libovolné `options`) proběhl právě jednou; řádek má `serverId` 77 a `isActive` `true`; `pending` i `pendingLocalIds` jsou prázdné.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-503c7ff7c09f6bbc"></a>
#### 4. Selhaný PUT nechá řádek i čekárnu (bod G)

**ID:** `SYMBOL-503c7ff7c09f6bbc` · **Callback:** `311–331` · **Původní název:** `G. když PUT selže, řádek i čekárna ZŮSTÁVAJÍ (fail-safe)`

**Příprava:** Stav po 409 a synchronizaci; stub PUT vyhodí `DioException` typu `connectionTimeout`; `restore` jediné položky.

**Požadovaný assert contract:** `restore` vrátí `false`; řádek existuje se `serverId` `null`; čekárna má jednu položku.

**Meze:** Že je případ ve skupině B, je jen organizace zdroje; dokumentační komentář ho vede jako bod G. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-f69735495cc2191d"></a>
#### 5. „Nechat smazané“ smaže řádek až po volbě a bez PUT

**ID:** `SYMBOL-f69735495cc2191d` · **Callback:** `335–348` · **Původní název:** `teprve TEĎ hardDelete; žádný PUT`

**Příprava:** Stav po 409 a synchronizaci; ověří, že řádek existuje; [`MealRestoreDecisionService.keepDeleted`](../mobile/katalog-rozhodnuti.md#symbol-ba8913ed79b239ad) jediné položky.

**Požadovaný assert contract:** Před volbou řádek existuje; po ní [`MealDao.getById`](../mobile/jidelni-dao.md#symbol-fe4e7df643e380a1) vrátí `null`; čekárna je prázdná; PUT s libovolnými argumenty neproběhl.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-33e10fbd3694acb7"></a>
#### 6. Bez rozhodnutí další synchronizace řádek znovu neposílá

**ID:** `SYMBOL-33e10fbd3694acb7` · **Callback:** `353–364` (volání na ř. 352) · **Původní název:** `druhý a třetí sync: POST /meals/ pro ten řádek už neodejde`

**Příprava:** „Zmrzlina“ a stub 409; tři synchronizace.

**Požadovaný assert contract:** Po první `mealPosts` 1; po druhé a třetí stále 1; čekárna má jednu položku.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-be58d599fbdae5f3"></a>
#### 7. Po „Obnovit“ se řádek už neposílá

**ID:** `SYMBOL-be58d599fbdae5f3` · **Callback:** `367–376` (volání na ř. 366) · **Původní název:** `po rozhodnutí „Obnovit" se řádek neposílá (už má serverId)`

**Příprava:** 409, synchronizace, `serverPutObnoviOk`, `restore` jediné položky a další synchronizace.

**Požadovaný assert contract:** `mealPosts` 1.

**Meze:** Že řádek má `serverId` (název testu), tento případ přímo nekontroluje; to dělá případ B. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-eb1530d98e0e9453"></a>
#### 8. Synchronizace volá jen markPending

**ID:** `SYMBOL-eb1530d98e0e9453` · **Callback:** `380–390` · **Původní název:** `sync volá jen markPending — nikdy restore/keepDeleted`

**Příprava:** „Zmrzlina“, stub 409 a dvě synchronizace.

**Požadovaný assert contract:** `calls` špiona je přesně `[markPending]` a neobsahuje `restore` ani `keepDeleted`.

**Meze:** Že druhá synchronizace `markPending` znovu nevolá, plyne jen z rovnosti seznamu s jednou položkou. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-f58fafd11cb2fe18"></a>
#### 9. Zdroj synchronizace a čekárny nemá dialog ani material

**ID:** `SYMBOL-f58fafd11cb2fe18` · **Callback:** `393–406` (volání na ř. 392) · **Původní název:** `sync_service.dart ani služba čekárny nemají dialog/material`

**Příprava:** Čte soubory `lib/data/remote/sync_service.dart` a `lib/core/services/meal_restore_decision_service.dart` relativně k pracovnímu adresáři; když jeden chybí, případ skončí bez aserce (komentář ř. 394).

**Požadovaný assert contract:** Žádný ze dvou zdrojů neobsahuje řetězec `showDialog`, `package:flutter/material.dart` ani `BuildContext`.

**Meze:** Při spuštění mimo `mobile/` nic neověří a projde. Jde o textovou kontrolu zdroje, ne o chování za běhu. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-cea59ca0b6968a33"></a>
#### 10. Jídlo smazané na jiném zařízení se po pullu lokálně zneaktivní

**ID:** `SYMBOL-cea59ca0b6968a33` · **Callback:** `411–440` (volání na ř. 410) · **Původní název:** `jídlo smazané jinde (is_active=false v pullu) se lokálně zneaktivní`

**Příprava:** Lokální jídlo „Palačinky“ se `serverId` 55; GET cesty jídel vrátí `results` s jídlem 55 „Palačinky“, `is_active` `false`, výchozí porcí 1,0 `ks` a `total` 1; jedna synchronizace.

**Požadovaný assert contract:** Řádek existuje s `isActive` `false`; [`MealDao.getAll`](../mobile/jidelni-dao.md#symbol-cc7cb72c074e5c50) je prázdné.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-3345319baa54d4d7"></a>
#### 11. Neznámé smazané jídlo z pullu se nevloží

**ID:** `SYMBOL-3345319baa54d4d7` · **Callback:** `442–451` · **Původní název:** `neznámé smazané jídlo z pullu se ⛔ nevkládá`

**Příprava:** GET cesty jídel vrátí jídlo 56 „Řízek“ s `is_active` `false`; jedna synchronizace.

**Požadovaný assert contract:** [`MealDao.findByServerId`](../mobile/jidelni-dao.md#symbol-7b578c694cfd8895) pro 56 vrátí `null`.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-93f06bc46e4f68ed"></a>
#### 12. Odložený řádek pull nepropojí ani nesmaže

**ID:** `SYMBOL-93f06bc46e4f68ed` · **Callback:** `453–473` · **Původní název:** `odložený řádek pull ani nepropojí, ani nesmaže`

**Příprava:** „Zmrzlina“ a stub 409; GET cesty jídel vrátí jídlo 77 „zmrzlina“ s `is_active` `false`; dvě synchronizace.

**Požadovaný assert contract:** Řádek existuje, `isActive` je `true` a `serverId` `null`; čekárna má jednu položku.

**Meze:** Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-152d89adf9277955"></a>
#### 13. 150 jídel: výpisy katalogu bez limitu vrátí všechna

**ID:** `SYMBOL-152d89adf9277955` · **Callback:** `477–501` · **Původní název:** `150 jídel: getAll/watchAll/watchByCategory vrátí všechna`

**Příprava:** 147 jídel „Jídlo 001“ až „Jídlo 147“ a jídla „Čočka“, „Šunka“ a „Žemle“, všechna v kategorii 9.

**Požadovaný assert contract:** [`MealDao.getAll`](../mobile/jidelni-dao.md#symbol-cc7cb72c074e5c50) má 150 položek a obsahuje „Čočka“, „Šunka“ i „Žemle“; první hodnota [`MealDao.watchAll`](../mobile/jidelni-dao.md#symbol-bf729dae81d7cd13) má 150 položek a obsahuje „Žemle“; první hodnota [`MealDao.watchByCategory`](../mobile/jidelni-dao.md#symbol-aa160fd5eb1c1d32) pro kategorii 9 má 150 položek a obsahuje „Žemle“; `getAll(limit: 10)` má 10 položek.

**Meze:** Řazení podle abecedy přímo nekontroluje. Výpočetní karta CALC pro výpisy katalogu neexistuje; technický popis je [Tok místních DAO jídel a kategorií](../../technika/jidelni-dao.md).

<a id="symbol-7dae6e7d7d65484f"></a>
#### 14. Push jídel neuřízne jídla nad 100

**ID:** `SYMBOL-7dae6e7d7d65484f` · **Callback:** `504–525` (volání na ř. 503) · **Původní název:** `sync push jídel neuřízne jídla nad 100 (getAll bez limitu)`

**Příprava:** 120 jídel bez `serverId`; stub POST pro cestu jídel zvýší `mealPosts` a vrátí 201 s rostoucím ID od 1000; jedna synchronizace.

**Požadovaný assert contract:** `mealPosts` 120; v `getAll` není žádné jídlo se `serverId` `null`.

**Meze:** Výpočetní karta CALC pro výpisy katalogu neexistuje; technický popis je [Tok místních DAO jídel a kategorií](../../technika/jidelni-dao.md).

<a id="symbol-a927b58771e93b71"></a>
#### 15. Rozbalovač 409 přečte is_active=false ve třech tvarech těla

**ID:** `SYMBOL-a927b58771e93b71` · **Callback:** `544–563` (volání na ř. 543) · **Původní název:** „tvar '$tvar': `is_active=false` se PRECTE a radek se ⛔ nesmaze“

**Příprava:** Registrováno v cyklu (ř. 542) pro tvary `error`, `detail` a `plochy`; v běhu „Zmrzlina“, `serverOdpovida409Smazane(serverId: 77, tvar: tvar)` a jedna synchronizace.

**Požadovaný assert contract:** V `getAll` je řádek s lokálním ID; [`MealRestoreDecisionService.pendingLocalIds`](../mobile/katalog-rozhodnuti.md#symbol-ea50ae97e14d1b63) ho obsahuje.

**Meze:** Jedna identita odpovídá třem registrovaným během. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

<a id="symbol-fb4e13c47f87b874"></a>
#### 16. Bez is_active v těle 409 se řádek nesmaže

**ID:** `SYMBOL-fb4e13c47f87b874` · **Callback:** `567–596` (volání na ř. 566) · **Původní název:** „⭐ fail-safe: kdyz `is_active` v tele CHYBI, radek se ⛔ NEMAZE“

**Příprava:** „Zmrzlina“; stub POST vyhodí 409 s tělem `error` (`message` X, `id` 77) a `status_code` 409, bez `is_active`; jedna synchronizace.

**Požadovaný assert contract:** V `getAll` je řádek s lokálním ID.

**Meze:** Stav čekárny nekontroluje. Výpočetní karta CALC pro rozhodnutí o obnově jídla po 409 neexistuje; technický popis je [Obnovení předlohy a rozhodnutí o rozdílech katalogu](../../technika/katalog-rozhodnuti.md).

### Vlastní pomocné definice a registrace

<a id="symbol-0c0bc693d87531b1"></a>
#### `MockDio`

**ID:** `SYMBOL-0c0bc693d87531b1` · **Umístění:** `55` · **Role:** pomocná definice

Atrapa `Dio` (mocktail). Použití: v definici [`main.@setUp:1`](#symbol-345dfa2d886496f6).

<a id="symbol-75d13dacc37b3e4c"></a>
#### `MockConnectivityService`

**ID:** `SYMBOL-75d13dacc37b3e4c` · **Umístění:** `57` · **Role:** pomocná definice

Atrapa `ConnectivityService` (mocktail). Použití: v definici [`main.@setUp:1`](#symbol-345dfa2d886496f6).

<a id="symbol-337d8c8564074c31"></a>
#### `FakeRequestOptions`

**ID:** `SYMBOL-337d8c8564074c31` · **Umístění:** `59` · **Role:** pomocná definice

Náhradní `RequestOptions` (`Fake`) pro `registerFallbackValue`. Použití: v definici [`main.@setUpAll:1`](#symbol-65eb90690940cc80).

<a id="symbol-0a515b442c074c89"></a>
#### `SpyMealRestoreService`

**ID:** `SYMBOL-0a515b442c074c89` · **Umístění:** `61–92` · **Definice:** ř. 62 (rozsah začíná dokumentačním komentářem na ř. 61) · **Role:** pomocná definice

Špion nad [`MealRestoreDecisionService`](../mobile/katalog-rozhodnuti.md#symbol-6d327ea9b39631b9); dokumentační komentář na ř. 61 říká, že sync smí volat jen `markPending`. Seznam `calls` (ř. 69) zapisuje jména volaných metod; přepsané metody pak předají volání rodičovské třídě. Použití: v definici [`main.@setUp:1`](#symbol-345dfa2d886496f6); v těle registrace na ř. 102.

<a id="symbol-59c07578a80f324a"></a>
#### `SpyMealRestoreService.new`

**ID:** `SYMBOL-59c07578a80f324a` · **Umístění:** `63–67` · **Role:** pomocná definice · **Vlastník:** [`SpyMealRestoreService`](#symbol-0a515b442c074c89)

Konstruktor předá `dio`, `db` a `store` rodičovské třídě (`super`). Použití: v definici [`main.@setUp:1`](#symbol-345dfa2d886496f6).

<a id="symbol-06b056e5ab45513f"></a>
#### `SpyMealRestoreService.markPending`

**ID:** `SYMBOL-06b056e5ab45513f` · **Umístění:** `71–79` · **Definice:** ř. 72 (rozsah začíná anotací na ř. 71) · **Role:** pomocná definice · **Vlastník:** [`SpyMealRestoreService`](#symbol-0a515b442c074c89)

Přidá do `calls` řetězec `markPending` a zavolá rodičovskou [`MealRestoreDecisionService.markPending`](../mobile/katalog-rozhodnuti.md#symbol-a27383a59b6c0dcb) s lokálním ID, serverovým ID a názvem. Volá ji také testovaná synchronizace; to dokládá jen obsah `calls` v případu E. Použití: 1 z 16 případů modulu ([`main.@group:1.@test:2`](#symbol-ac86e144d906ab9f)).

<a id="symbol-cfab171498c46e1b"></a>
#### `SpyMealRestoreService.restore`

**ID:** `SYMBOL-cfab171498c46e1b` · **Umístění:** `81–85` · **Definice:** ř. 82 (rozsah začíná anotací na ř. 81) · **Role:** pomocná definice · **Vlastník:** [`SpyMealRestoreService`](#symbol-0a515b442c074c89)

Přidá do `calls` řetězec `restore` a vrátí výsledek rodičovské [`MealRestoreDecisionService.restore`](../mobile/katalog-rozhodnuti.md#symbol-c1c84f8a49328889) (`bool`). Použití: 3 z 16 případů modulu ([`main.@group:2.@test:1`](#symbol-ec0c2ac31c6c8a16), [`main.@group:2.@test:2`](#symbol-503c7ff7c09f6bbc), [`main.@group:4.@test:2`](#symbol-be58d599fbdae5f3)).

<a id="symbol-b14b6db8500ea3c2"></a>
#### `SpyMealRestoreService.keepDeleted`

**ID:** `SYMBOL-b14b6db8500ea3c2` · **Umístění:** `87–91` · **Definice:** ř. 88 (rozsah začíná anotací na ř. 87) · **Role:** pomocná definice · **Vlastník:** [`SpyMealRestoreService`](#symbol-0a515b442c074c89)

Přidá do `calls` řetězec `keepDeleted` a zavolá rodičovskou [`MealRestoreDecisionService.keepDeleted`](../mobile/katalog-rozhodnuti.md#symbol-ba8913ed79b239ad). Použití: 1 z 16 případů modulu ([`main.@group:3.@test:1`](#symbol-f69735495cc2191d)).

<a id="symbol-fd3f450be2ccd313"></a>
#### `main`

**ID:** `SYMBOL-fd3f450be2ccd313` · **Umístění:** `94–598` · **Role:** registrační kořen

Lokální `void main()`: vypne varování Drift o více databázích, deklaruje proměnné uvedené v úvodu modulu, registruje `setUpAll`, `setUp`, `tearDown`, lokální funkce `vlozLokalniJidlo`, `serverOdpovida409Smazane` a `serverPutObnoviOk` a osm skupin A až I (bod G nemá vlastní skupinu, je ve skupině B).

<a id="symbol-65eb90690940cc80"></a>
#### `main.@setUpAll:1`

**ID:** `SYMBOL-65eb90690940cc80` · **Umístění:** `111–113` · **Role:** registrační kořen

Jednou před případy modulu zaregistruje `FakeRequestOptions` jako záložní hodnotu pro `any()`.

<a id="symbol-345dfa2d886496f6"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-345dfa2d886496f6` · **Umístění:** `115–161` · **Role:** registrační kořen

Před každým případem otevře novou databázi Drift v paměti (`closeStreamsSynchronously`), vytvoří atrapy `Dio` a připojení (stav online `true`, prázdný proud změn), prázdnou mapu `getResponses`, lokální `fakeGet` a stuby `mockDio.get` bez a s `queryParameters`. Vynuluje `mealPosts`, vytvoří nastavení `createMockUserSettingsService()`, čekárnu [`InMemoryMealRestorePendingStore`](../mobile/katalog-rozhodnuti.md#symbol-5c024308781d6975), špiona `SpyMealRestoreService` a [`SyncService`](../mobile/synchronizacni-sluzba.md#symbol-0b58f76847110b97) se skutečnými DAO glykemie a dávek a se špionem jako `mealRestore`.

<a id="symbol-cca5fb7b117c671d"></a>
#### `main.@setUp:1.fakeGet`

**ID:** `SYMBOL-cca5fb7b117c671d` · **Umístění:** `129–139` · **Role:** pomocná definice · **Vlastník:** [`main.@setUp:1`](#symbol-345dfa2d886496f6)

Falešný GET: z volání vezme cestu (první poziční argument) a `queryParameters`, najde v `getResponses` obsluhu pro cestu a vrátí `Response` se stavem 200 a daty z obsluhy, jinak s prázdným seznamem. Použití: v definici [`main.@setUp:1`](#symbol-345dfa2d886496f6).

<a id="symbol-b466f4fb82708bd2"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-b466f4fb82708bd2` · **Umístění:** `163–167` · **Role:** registrační kořen

Po každém případu uvolní `syncService` a `restoreService` a zavře databázi.

<a id="symbol-0c2a243d9d85e780"></a>
#### `main.vlozLokalniJidlo`

**ID:** `SYMBOL-0c2a243d9d85e780` · **Umístění:** `170–180` · **Dokumentační komentář:** ř. 169 (těsně před rozsahem inventáře) · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-fd3f450be2ccd313)

Vloží do katalogu přes [`MealDao.insertMeal`](../mobile/jidelni-dao.md#symbol-4b1810bf64f53e9b) jídlo `nazev` bez `serverId` s volitelnou kategorií `categoryId` a časem 23. 9. 2026 12:00; vrátí lokální ID. Dokumentační komentář (ř. 169) popisuje jídlo, které si uživatel zadal znovu. Použití: 13 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-ff6f6cf81dc21a8b), [`main.@group:1.@test:2`](#symbol-ac86e144d906ab9f), [`main.@group:2.@test:1`](#symbol-ec0c2ac31c6c8a16), [`main.@group:2.@test:2`](#symbol-503c7ff7c09f6bbc), [`main.@group:3.@test:1`](#symbol-f69735495cc2191d), [`main.@group:4.@test:1`](#symbol-33e10fbd3694acb7), [`main.@group:4.@test:2`](#symbol-be58d599fbdae5f3), [`main.@group:5.@test:1`](#symbol-eb1530d98e0e9453), [`main.@group:6.@test:3`](#symbol-93f06bc46e4f68ed), [`main.@group:7.@test:1`](#symbol-152d89adf9277955), [`main.@group:7.@test:2`](#symbol-7dae6e7d7d65484f), [`main.@group:8.@test:1`](#symbol-a927b58771e93b71), [`main.@group:8.@test:2`](#symbol-fb4e13c47f87b874)).

<a id="symbol-b76b4e3608ba065c"></a>
#### `main.serverOdpovida409Smazane`

**ID:** `SYMBOL-b76b4e3608ba065c` · **Umístění:** `202–241` · **Dokumentační komentář:** ř. 182–201 (těsně před rozsahem inventáře) · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-fd3f450be2ccd313)

Nastaví stub `mockDio.post` (libovolná cesta, data a `options`). Pro cestu jídel zvýší `mealPosts` a pak vždy vyhodí `DioException` typu `badResponse` s odpovědí 409. Vnitřek těla: `message` `MEAL_KEY_DUPLICATE`, `id` = `serverId` (výchozí 77), `name` (výchozí `zmrzlina`) a `is_active` `false`. Parametr `tvar` (výchozí `error`) volí obal: `error` dá `error` s vnitřkem a `status_code` 409, `detail` dá `detail` s vnitřkem, jiná hodnota (`plochy`) dá vnitřek naplocho se `status_code` 409. Jiný tvar než tyto tři odmítne `assert` (ř. 207–210). Dokumentační komentář (ř. 182–201) uvádí, že dřívější fixture posílala tvar `detail`, který server podle komentáře nikdy neposílal. Komentář ř. 200–201 říká, že `tvar` „umí obojí“ a testy jedou „přes oba“; kód zná tři tvary a skupina I jede přes tři. Platí kód (FIND-D3-1420). Použití: 9 z 16 případů modulu ([`main.@group:1.@test:1`](#symbol-ff6f6cf81dc21a8b), [`main.@group:2.@test:1`](#symbol-ec0c2ac31c6c8a16), [`main.@group:2.@test:2`](#symbol-503c7ff7c09f6bbc), [`main.@group:3.@test:1`](#symbol-f69735495cc2191d), [`main.@group:4.@test:1`](#symbol-33e10fbd3694acb7), [`main.@group:4.@test:2`](#symbol-be58d599fbdae5f3), [`main.@group:5.@test:1`](#symbol-eb1530d98e0e9453), [`main.@group:6.@test:3`](#symbol-93f06bc46e4f68ed), [`main.@group:8.@test:1`](#symbol-a927b58771e93b71)).

<a id="symbol-3281e8c7726198e1"></a>
#### `main.serverPutObnoviOk`

**ID:** `SYMBOL-3281e8c7726198e1` · **Umístění:** `243–251` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-fd3f450be2ccd313)

Nastaví stub `mockDio.put` (libovolná cesta, data a `options`), který vrátí odpověď 200 s tělem `id` = `serverId` (výchozí 77) a `is_active` `true`. Použití: 2 z 16 případů modulu ([`main.@group:2.@test:1`](#symbol-ec0c2ac31c6c8a16), [`main.@group:4.@test:2`](#symbol-be58d599fbdae5f3)).

<a id="symbol-cb300d35179bf361"></a>
#### `main.@group:1`

**ID:** `SYMBOL-cb300d35179bf361` · **Umístění:** `253–282` · **Role:** registrační kořen

Registruje skupinu „A. 409 + is_active=false ⇒ řádek zůstává, čeká na rozhodnutí“ se dvěma případy.

<a id="symbol-925c2d10f47252b7"></a>
#### `main.@group:2`

**ID:** `SYMBOL-925c2d10f47252b7` · **Umístění:** `284–332` · **Role:** registrační kořen

Registruje skupinu „B. „Obnovit"“ se dvěma případy; druhý je bod G dokumentačního komentáře.

<a id="symbol-7dfff6109a5fc1cb"></a>
#### `main.@group:3`

**ID:** `SYMBOL-7dfff6109a5fc1cb` · **Umístění:** `334–349` · **Role:** registrační kořen

Registruje skupinu „C. „Nechat smazané"“ s jedním případem.

<a id="symbol-02f4a21f382686cb"></a>
#### `main.@group:4`

**ID:** `SYMBOL-02f4a21f382686cb` · **Umístění:** `351–377` · **Role:** registrační kořen

Registruje skupinu „D. Bez rozhodnutí se řádek znovu neposílá“ se dvěma případy.

<a id="symbol-e3ae63f1f469096e"></a>
#### `main.@group:5`

**ID:** `SYMBOL-e3ae63f1f469096e` · **Umístění:** `379–407` · **Role:** registrační kořen

Registruje skupinu „E. Sync na pozadí nerozhoduje a nesahá na UI“ se dvěma případy.

<a id="symbol-2984457871c9d2c3"></a>
#### `main.@group:6`

**ID:** `SYMBOL-2984457871c9d2c3` · **Umístění:** `409–474` · **Role:** registrační kořen

Registruje skupinu „F. Regrese Sprint 8 P1 — pull smazané jídlo nevzkřísí“ se třemi případy.

<a id="symbol-40a4bb3fce95e7c2"></a>
#### `main.@group:7`

**ID:** `SYMBOL-40a4bb3fce95e7c2` · **Umístění:** `476–526` · **Role:** registrační kořen

Registruje skupinu „H. LIMIT 100 — konec abecedy se neořezává“ se dvěma případy.

<a id="symbol-3e551a17a9a98c66"></a>
#### `main.@group:8`

**ID:** `SYMBOL-3e551a17a9a98c66` · **Umístění:** `541–597` · **Role:** registrační kořen

Registruje skupinu „🚤 I. Rozbalovac 409 rozumi vsem trem tvarum tela“ (komentář nad skupinou ř. 528–540): v cyklu přes tvary `error`, `detail` a `plochy` registruje případ `main.@group:8.@test:1` (tři běhy jedné identity) a dále jeden případ fail-safe.

## Modul 3: `meal_event_dao_server_id_2026_09_23_test.dart`

**Zdroj:** `mobile/test/meal_event_dao_server_id_2026_09_23_test.dart`

Mobilní test z 23. 9. 2026 je podle dokumentačního komentáře (ř. 1–39) „zámek na dnešní chování“ DAO jídelních událostí: [`MealEventDao.findByServerId`](../mobile/jidelni-udalosti-dao.md#symbol-176a7a44efcb4df3) záměrně nefiltruje měkce smazané řádky, protože hledání v Deníku se ptá, zda řádek se serverovým ID už existuje. Viditelné dotazy [`MealEventDao.getRecent`](../mobile/jidelni-udalosti-dao.md#symbol-7f0e469458e56205), [`MealEventDao.watchRecent`](../mobile/jidelni-udalosti-dao.md#symbol-840ca73edb96b270) a [`MealEventDao.getByDateRange`](../mobile/jidelni-udalosti-dao.md#symbol-56d451097e1472a4) smazané řádky nevracejí, [`MealEventDao.firstByServerId`](../mobile/jidelni-udalosti-dao.md#symbol-4153fa03075db18c) snese duplicitu a [`MealEventDao.getUnsyncedWithoutServerId`](../mobile/jidelni-udalosti-dao.md#symbol-fba2017dc5c4cf00) smazané nevrací. Komentář ř. 18–19 uvádí, že jídlo nevstupuje do IOB; test to nekontroluje. Komentář ř. 42–47 vysvětluje skrytí `isNull` a `isNotNull` z driftu. Databáze Drift je v paměti; proměnná `db` (ř. 57) nemá vlastní identitu. Čísla jsou serverová ID bez jednotky, porce 1 `ks`.

### Dohledatelné test cases

<a id="symbol-dae2c90eff205271"></a>
#### 1. Měkce smazané jídlo se podle serverového ID najde

**ID:** `SYMBOL-dae2c90eff205271` · **Callback:** `98–107` · **Původní název:** `soft-smazané jídlo se podle server_id NAJDE`

**Příprava:** Smazaná událost `a` se serverovým ID 900.

**Požadovaný assert contract:** [`MealEventDao.findByServerId`](../mobile/jidelni-udalosti-dao.md#symbol-176a7a44efcb4df3) pro 900 vrátí nenull řádek s `isDeleted` `true`.

**Meze:** Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-399cf21fa854499e"></a>
#### 2. Živé jídlo se podle serverového ID najde také

**ID:** `SYMBOL-399cf21fa854499e` · **Callback:** `110–114` (volání na ř. 109) · **Původní název:** `živé jídlo se najde taky (metoda rozhoduje o klíči, ne o vzhledu)`

**Příprava:** Nesmazaná událost `b` se serverovým ID 901.

**Požadovaný assert contract:** `findByServerId` pro 901 vrátí řádek s `isDeleted` `false`.

**Meze:** Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-f7fd8a29314687de"></a>
#### 3. Neznámé serverové ID vrátí null

**ID:** `SYMBOL-f7fd8a29314687de` · **Callback:** `117–119` (volání na ř. 116) · **Původní název:** `neznámé server_id ⇒ null (jediný důvod, proč smí vzniknout nový řádek)`

**Příprava:** Prázdná databáze.

**Požadovaný assert contract:** `findByServerId` pro 999 vrátí `null`.

**Meze:** Vznik nového řádku (název testu) netestuje. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-3a1c1c6612b81d57"></a>
#### 4. Viditelné dotazy smazané události nevracejí

**ID:** `SYMBOL-3a1c1c6612b81d57` · **Callback:** `124–140` (volání na ř. 123) · **Původní název:** `getRecent / watchRecent / getByDateRange smazané ⛔ nevracejí`

**Příprava:** Živá událost „Živé“ (serverové ID 910) a smazaná „Smazané“ (911), obě 23. 9. 2026 12:00.

**Požadovaný assert contract:** [`MealEventDao.getRecent`](../mobile/jidelni-udalosti-dao.md#symbol-7f0e469458e56205), první hodnota [`MealEventDao.watchRecent`](../mobile/jidelni-udalosti-dao.md#symbol-840ca73edb96b270) a [`MealEventDao.getByDateRange`](../mobile/jidelni-udalosti-dao.md#symbol-56d451097e1472a4) od 1. 9. do 30. 9. 2026 vrátí názvy přesně `[Živé]`.

**Meze:** Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-e308e57126b4ff91"></a>
#### 5. Duplicitní serverové ID: firstByServerId vrátí první řádek, findByServerId vyhodí chybu

**ID:** `SYMBOL-e308e57126b4ff91` · **Callback:** `145–159` (volání na ř. 144) · **Původní název:** `duplicitní server_id: firstByServerId vrátí řádek, findByServerId poruchu ZAHLÁSÍ (⛔ nepolyká ji)`

**Příprava:** Dvě nesmazané události `dup1` „První“ a `dup2` „Druhý“ se stejným serverovým ID 920 (komentář ř. 146–147: schéma duplicitu nezakazuje).

**Požadovaný assert contract:** [`MealEventDao.firstByServerId`](../mobile/jidelni-udalosti-dao.md#symbol-4153fa03075db18c) pro 920 vrátí řádek „První“; `findByServerId` pro 920 skončí výjimkou `StateError`.

**Meze:** Že `firstByServerId` vrací první vložený řádek, test dokládá jen pro dva řádky. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-3a47911c0f8caaba"></a>
#### 6. firstByServerId najde i smazanou událost

**ID:** `SYMBOL-3a47911c0f8caaba` · **Callback:** `162–166` (volání na ř. 161) · **Původní název:** `firstByServerId vidí i smazané (change-feed musí trefit tombstone)`

**Příprava:** Smazaná událost `c` se serverovým ID 921.

**Požadovaný assert contract:** `firstByServerId` pro 921 vrátí řádek s `isDeleted` `true`.

**Meze:** Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

<a id="symbol-6fa92a17325f747f"></a>
#### 7. Nesynchronizované události bez serverového ID nezahrnují smazané

**ID:** `SYMBOL-6fa92a17325f747f` · **Callback:** `170–186` · **Původní název:** `getUnsyncedWithoutServerId ⛔ nevrací smazané`

**Příprava:** Živá „Čeká“ (`p1`) a smazaná „Smazané čeká“ (`p2`), obě bez serverového ID; [`MealEventDao.updateFieldsByLocalId`](../mobile/jidelni-udalosti-dao.md#symbol-19b05bd65264dbd9) nastaví lokálním ID 1 a 2 stav `pending`.

**Požadovaný assert contract:** [`MealEventDao.getUnsyncedWithoutServerId`](../mobile/jidelni-udalosti-dao.md#symbol-fba2017dc5c4cf00) vrátí názvy přesně `[Čeká]`.

**Meze:** Lokální ID 1 a 2 test předpokládá podle pořadí vložení do prázdné databáze; sám to neověřuje. Vazba: [CALC-MEAL-EVENT-DAO-SELECTION](../../technika/jidelni-udalosti-uloziste.md#calc-meal-event-dao-selection).

### Vlastní pomocné definice a registrace

<a id="symbol-0f5c65108e43407a"></a>
#### `main`

**ID:** `SYMBOL-0f5c65108e43407a` · **Umístění:** `54–188` · **Role:** registrační kořen

Lokální `void main()`: vypne varování Drift o více databázích, registruje `setUp`, `tearDown`, lokální funkci `vlozJidlo` a čtyři skupiny A až D.

<a id="symbol-2f3e5e0ab8c633da"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-2f3e5e0ab8c633da` · **Umístění:** `59–66` · **Role:** registrační kořen

Před každým případem otevře novou databázi Drift v paměti (`closeStreamsSynchronously`).

<a id="symbol-0ac588ca2cededa0"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-0ac588ca2cededa0` · **Umístění:** `68` · **Role:** registrační kořen

Po každém případu databázi zavře.

<a id="symbol-0ada32aacb6b37a2"></a>
#### `main.vlozJidlo`

**ID:** `SYMBOL-0ada32aacb6b37a2` · **Umístění:** `71–95` · **Dokumentační komentář:** ř. 70 (těsně před rozsahem inventáře) · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0f5c65108e43407a)

Vloží přes [`MealEventDao.insertEvent`](../mobile/jidelni-udalosti-dao.md#symbol-753ce2e361ec5269) jídelní událost: `localUuid` `uuid`, volitelné `serverId`, uživatel 1, `mealId` 7, název `nazev` (výchozí „Rohlík“), porce 1 `ks`, čas `kdy` (výchozí 23. 9. 2026 12:00), `isDeleted` = `smazano` a stav `synced`. Dokumentační komentář (ř. 70): `smazano` znamená měkké smazání (tombstone). Použití: 6 z 7 případů modulu ([`main.@group:1.@test:1`](#symbol-dae2c90eff205271), [`main.@group:1.@test:2`](#symbol-399cf21fa854499e), [`main.@group:2.@test:1`](#symbol-3a1c1c6612b81d57), [`main.@group:3.@test:1`](#symbol-e308e57126b4ff91), [`main.@group:3.@test:2`](#symbol-3a47911c0f8caaba), [`main.@group:4.@test:1`](#symbol-6fa92a17325f747f)).

<a id="symbol-6e06ec85bd61b29d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6e06ec85bd61b29d` · **Umístění:** `97–120` · **Role:** registrační kořen

Registruje skupinu „A — findByServerId vidí i smazané (⛔ jinak by se vzkřísila)“ se třemi případy.

<a id="symbol-06d205406ed70686"></a>
#### `main.@group:2`

**ID:** `SYMBOL-06d205406ed70686` · **Umístění:** `122–141` · **Role:** registrační kořen

Registruje skupinu „B — co je VIDĚT, se ptá jinými dotazy a ty filtrují“ s jedním případem.

<a id="symbol-7e3c7af1feae1387"></a>
#### `main.@group:3`

**ID:** `SYMBOL-7e3c7af1feae1387` · **Umístění:** `143–167` · **Role:** registrační kořen

Registruje skupinu „C — skutečný rozdíl findByServerId × firstByServerId“ se dvěma případy.

<a id="symbol-0fccdbb681fd0010"></a>
#### `main.@group:4`

**ID:** `SYMBOL-0fccdbb681fd0010` · **Umístění:** `169–187` · **Role:** registrační kořen

Registruje skupinu „D — sebeléčení orphanů se smazaných netýká“ s jedním případem.

## Modul 4: `bolus_no_dose_explains_test.dart`

**Zdroj:** `mobile/test/presentation/bolus_no_dose_explains_test.dart`

Mobilní testy stavu kalkulačky „dávka nevznikla“: [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) po odpovědi serveru bez dávky (atrapa) musí vytvořit [`BolusCalcNoData`](../mobile/kalkulacka-rizeni.md#symbol-ddcae33b643ce93c) s vysvětlením a seznamem chybějících vstupů a karta [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) je musí ukázat i proti staršímu serveru bez `message` (komentář ř. 1–20). Komentář ř. 17–18 uvádí, že test s výpočtem dávky nesouvisí; serverový výpočet se nevolá. Komentář ř. 11–15 jmenuje tři hlídané věci; čtvrtý případ (čtení `missing_inputs`) je navíc. Databáze Drift v paměti, čerstvé CGM čtení 8,4 mmol/l před 2 min (`setUp`). Konstanta `_serverExplanation` (ř. 35–37) je česká věta serveru o chybějícím ICR (g/U) a historii jídla. Vstup jídla: `mealId` 1, porce 1, sacharidy 60 g. Proměnné `db` a `api` (ř. 61–62) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-b345f46eed787276"></a>
#### 1. Bez ICR i historie nese stav vysvětlení a seznam chybějících vstupů

**ID:** `SYMBOL-b345f46eed787276` · **Callback:** `142–157` (volání na ř. 141) · **Původní název:** `bez ICR i bez historie: stav nese vysvětlení i seznam „co chybí"`

**Příprava:** Stub vrátí `_noDose()`; [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) s `mealId` 1, porcí 1 a sacharidy 60 g.

**Požadovaný assert contract:** Stav je [`BolusCalcNoData`](../mobile/kalkulacka-rizeni.md#symbol-ddcae33b643ce93c); `message` je `_serverExplanation`; [`BolusCalcNoData.needsIcr`](../mobile/kalkulacka-rizeni.md#symbol-dd1d2d5dd66666c3) `true`, [`BolusCalcNoData.needsIsf`](../mobile/kalkulacka-rizeni.md#symbol-d5289e573376e00b) `true`, [`BolusCalcNoData.needsCarbs`](../mobile/kalkulacka-rizeni.md#symbol-5fbb098fcc1988ce) `false`; [`BolusCalcNoData.canFixInProfile`](../mobile/kalkulacka-rizeni.md#symbol-e442149247bc5077) `true`.

**Meze:** Dávku ani požadavek na server nekontroluje. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-f0a62be678cfd902"></a>
#### 2. Karta ukáže důvod a co doplnit

**ID:** `SYMBOL-f0a62be678cfd902` · **Callback:** `161–180` (volání na ř. 160) · **Původní název:** `karta ukáže PROČ se dávka nepočítá a co doplnit`

**Příprava:** Stub `_noDose()`; `loadSuggestion` (60 g) přes `tester.runAsync`; `pumpCard`.

**Požadovaný assert contract:** Právě jeden widget s klíčem `bolus_no_data_message`; aspoň jeden text obsahuje „ICR“; právě jeden `bolus_missing_inputs_box` a právě jeden `bolus_open_profile_button`.

**Meze:** Celé znění vysvětlení ani položky seznamu nekontroluje. Vazba: [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-79f3e7612cc1c4ee"></a>
#### 3. Proti staršímu serveru bez message ukáže karta akční nápovědu

**ID:** `SYMBOL-79f3e7612cc1c4ee` · **Callback:** `184–201` (volání na ř. 183) · **Původní název:** „proti staršímu serveru bez `message` se ukáže akční nápověda“

**Příprava:** Stub `_noDose(message: null, missing: const [])`; načtení jako v předchozím případu a `pumpCard`.

**Požadovaný assert contract:** `message` stavu `BolusCalcNoData` obsahuje „ICR“ i „profil“; box `bolus_missing_inputs_box` chybí; `bolus_no_data_message` je právě jeden.

**Meze:** Komentář ř. 195–196: box se bez serverového seznamu záměrně neukazuje. Náhradní text sám je v produkčním kódu, který se zde nečetl. Vazba: [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md), [CALC-MEAL-CARD-DISPLAY-EQUATION](../../technika/karta-navrhu.md).

<a id="symbol-fa43ae8319520ed2"></a>
#### 4. Odpověď čte missing_inputs a snese jeho chybění

**ID:** `SYMBOL-fa43ae8319520ed2` · **Callback:** `205–222` (volání na ř. 204) · **Původní název:** `BolusSuggestionResponse čte missing_inputs (a snese jeho absenci)`

**Příprava:** [`BolusSuggestionResponse.fromJson`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-cf26e86af1cd1d8e) s mapou (`suggested_dose` `null`, `confidence` `low`, `midi_count` 0, `message` x, `missing_inputs` `icr` a `meal_history`, prázdné `warnings`) a se starší mapou bez `missing_inputs` a bez `message`.

**Požadovaný assert contract:** První `missingInputs` je `[icr, meal_history]`; druhé je prázdné.

**Meze:** Vazba: [CALC-BOLUS-MOBILE-DISPLAY-CONTRACT](../../technika/kalkulacka-mobilni-kontrakt.md).

### Vlastní pomocné definice a registrace

<a id="symbol-4a7fc2d2713acb29"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-4a7fc2d2713acb29` · **Umístění:** `33` · **Role:** pomocná definice

Atrapa `BolusCalculatorApiClient` (mocktail); stub metody [`BolusCalculatorApiClient.suggest`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4ab8fa8320a3cd4) nastavuje `stubSuggest`. Použití: v definici [`main.@setUp:1`](#symbol-d61fa8a5e6e8392d).

<a id="symbol-e61fcde455fee49c"></a>
#### `_noDose`

**ID:** `SYMBOL-e61fcde455fee49c` · **Umístění:** `39–56` · **Definice:** ř. 40 (rozsah začíná dokumentačním komentářem na ř. 39) · **Role:** pomocná definice

Sestaví [`BolusSuggestionResponse`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9e8a3bb13197139b) bez dávky: `suggestedDose` `null`, `confidence` `low`, `midiCount` 0, `message` (výchozí `_serverExplanation`), `missingInputs` (výchozí `icr`, `isf` a `meal_history`), prázdné `warnings`, `primarySource` `none`, `generatedAt` teď a `expiresAt` za 5 min. Použití: 3 z 4 případů modulu ([`main.@test:1`](#symbol-b345f46eed787276), [`main.@testWidgets:1`](#symbol-f0a62be678cfd902), [`main.@testWidgets:2`](#symbol-79f3e7612cc1c4ee)).

<a id="symbol-0ca19b7335ff80b4"></a>
#### `main`

**ID:** `SYMBOL-0ca19b7335ff80b4` · **Umístění:** `58–223` · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu Flutteru, deklaruje `db` a `api`, registruje lokální funkce `stubSuggest`, `createCubit` a `pumpCard`, `setUp`, `tearDown` a čtyři případy na nejvyšší úrovni.

<a id="symbol-b4d52ee2e616cf6c"></a>
#### `main.stubSuggest`

**ID:** `SYMBOL-b4d52ee2e616cf6c` · **Umístění:** `64–79` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0ca19b7335ff80b4)

Nastaví stub [`BolusCalculatorApiClient.suggest`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4ab8fa8320a3cd4) atrapy pro libovolné hodnoty dvanácti pojmenovaných argumentů, který vrátí předanou odpověď. Použití: 3 z 4 případů modulu ([`main.@test:1`](#symbol-b345f46eed787276), [`main.@testWidgets:1`](#symbol-f0a62be678cfd902), [`main.@testWidgets:2`](#symbol-79f3e7612cc1c4ee)).

<a id="symbol-d61fa8a5e6e8392d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-d61fa8a5e6e8392d` · **Umístění:** `81–102` · **Role:** registrační kořen

Před každým případem otevře databázi Drift v paměti, vytvoří atrapu API, vyčistí `GetIt` a zaregistruje v něm databázi (komentář ř. 85: kartu vykresluje i inline historie jídla) a vloží čerstvé CGM čtení 8,4 mmol/l změřené před 2 min se zdrojem `mock`. Komentář ř. 88–89: bez něj by se kalkulačka zastavila dřív a do stavu „nedostatek dat“ by se nedostala.

<a id="symbol-4b1dcb4ab6b07aa6"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-4b1dcb4ab6b07aa6` · **Umístění:** `104–107` · **Role:** registrační kořen

Po každém případu vyčistí `GetIt` a zavře databázi.

<a id="symbol-c45ff33a61e8c034"></a>
#### `main.createCubit`

**ID:** `SYMBOL-c45ff33a61e8c034` · **Umístění:** `109–113` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0ca19b7335ff80b4)

Vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s atrapou API a s DAO glykemie a dávek z testovací databáze. Použití: 3 z 4 případů modulu ([`main.@test:1`](#symbol-b345f46eed787276), [`main.@testWidgets:1`](#symbol-f0a62be678cfd902), [`main.@testWidgets:2`](#symbol-79f3e7612cc1c4ee)).

<a id="symbol-ecfb33e27bd217e7"></a>
#### `main.pumpCard`

**ID:** `SYMBOL-ecfb33e27bd217e7` · **Umístění:** `115–138` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0ca19b7335ff80b4)

Vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) (`mealId` 1, název „Rohlík“, porce 1, prázdné `onConfirm` a `onCancel`) v `MaterialApp` přes `BlocProvider.value` s předaným cubitem. Místo `pumpAndSettle` udělá tři snímky (bez posunu, 50 ms a 50 ms), protože inline historie jídla podle komentáře ř. 132–134 ukazuje nekonečnou animaci. Použití: 2 z 4 případů modulu ([`main.@testWidgets:1`](#symbol-f0a62be678cfd902), [`main.@testWidgets:2`](#symbol-79f3e7612cc1c4ee)).

## Modul 5: `bolus_rescue_disclaimer_test.dart`

**Zdroj:** `mobile/test/presentation/bolus_rescue_disclaimer_test.dart`

Mobilní testy upozornění na nedávnou léčbu hypoglykemie v návrhu dávky. Podle komentáře ř. 1–15 záchranné sacharidy nikdy nevstupují do výpočtu doporučené dávky; test ověřuje, že upozornění se objeví a návrh dávky ani požadavek na server se nezmění. Návrh 3,4 U je pevná odpověď atrapy serveru (`_suggestion`), ne výpočet; [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) ji jen převezme. Čerstvé CGM čtení 9,8 mmol/l před 2 min. Léčba hypoglykemie: 4 tablety glukózy, 16 g sacharidů (`logRescue`). Proměnné `db` a `api` (ř. 48–49) nemají vlastní identitu; `lastRequest` (ř. 52) uchovává pojmenované argumenty posledního volání `/bolus/suggest` bez času CGM.

### Dohledatelné test cases

<a id="symbol-28e89342c9724ca4"></a>
#### 1. Nedávná léčba hypoglykemie zobrazí upozornění, ale návrh dávky nezmění

**ID:** `SYMBOL-28e89342c9724ca4` · **Callback:** `127–161` (volání na ř. 126) · **Původní název:** `nedávná léčba hypo: upozornění se zobrazí, ale DÁVKU NEZMĚNÍ`

**Příprava:** Běh A bez léčby: nový cubit, [`BolusCalculatorCubit.loadSuggestion`](../mobile/kalkulacka-rizeni.md#symbol-c70174b47f4465e5) (`mealId` 1, porce 1, bez sacharidů), uloží stav [`BolusCalcReady`](../mobile/kalkulacka-rizeni.md#symbol-b07f27014e55b396) a požadavek. Běh B: `logRescue` před 18 min (16 g glukózy), nový cubit a totéž načtení.

**Požadovaný assert contract:** Běh A: `recentRescueMinutesAgo` je `null`. Běh B: `recentRescueMinutesAgo` je nenull a v rozsahu 17 až 19 min včetně; `editedDose` a `suggestion.suggestedDose` se rovnají běhu A (odpověď atrapy 3,4 U); pojmenované argumenty požadavku se rovnají běhu A, obsahují klíč `carbsGrams` a jeho hodnota je `null`.

**Meze:** Čas posledního CGM se z porovnání požadavků vyjímá (ř. 74–75). Banner se nevykresluje; komentář ř. 145 jen uvádí, že ho vykreslí nenull hodnota. Stáří počítá [`BolusCalculatorCubit._recentRescueMinutesAgo`](../mobile/kalkulacka-rizeni.md#symbol-fbab1ca84ae5c3e8). Vazba: [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice), [CALC-BOLUS-MOBILE-INPUT-SELECTION](../../technika/kalkulacka-rizeni.md).

<a id="symbol-4af4656ccaccd6f6"></a>
#### 2. Léčba před 5 h upozornění nevyvolá

**ID:** `SYMBOL-4af4656ccaccd6f6` · **Callback:** `163–171` · **Původní název:** `stará léčba (mimo okno) upozornění nevyvolá`

**Příprava:** `logRescue` před 5 h; nový cubit a načtení (`mealId` 1, porce 1).

**Požadovaný assert contract:** `recentRescueMinutesAgo` je `null`.

**Meze:** Komentář ř. 164–165 mluví o dvou hodinách; test používá 5 h, hranici okna 2 h tedy netestuje. Okno 2 h je podle reference [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice). Vazba: [CALC-RESCUE-RECENT-NOTICE](../../medicina/lecba-hypo-ukladani.md#calc-rescue-recent-notice).

### Vlastní pomocné definice a registrace

<a id="symbol-f9abda1318aae790"></a>
#### `MockBolusApi`

**ID:** `SYMBOL-f9abda1318aae790` · **Umístění:** `28` · **Role:** pomocná definice

Atrapa `BolusCalculatorApiClient` (mocktail); stub [`BolusCalculatorApiClient.suggest`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4ab8fa8320a3cd4) nastavuje `setUp`. Použití: v definici [`main.@setUp:1`](#symbol-5bdba21e5704540e).

<a id="symbol-f5e3943057b37049"></a>
#### `_suggestion`

**ID:** `SYMBOL-f5e3943057b37049` · **Umístění:** `30–43` · **Definice:** ř. 32 (rozsah začíná dokumentačním komentářem na ř. 30–31) · **Role:** pomocná definice

Sestaví platný [`BolusSuggestionResponse`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-9e8a3bb13197139b): `suggestionId` 1, `suggestedDose` 3,4 U, `confidence` `high`, `midiCount` 5, prázdné `warnings`, `generatedAt` teď a `expiresAt` za 15 min. Dokumentační komentář (ř. 30–31): bez časů by `hasSuggestion` vrátil `false` a kalkulačka by skončila ve stavu „nedostatek dat“. Použití: v definici [`main.@setUp:1`](#symbol-5bdba21e5704540e).

<a id="symbol-1e636f0c6b314401"></a>
#### `main`

**ID:** `SYMBOL-1e636f0c6b314401` · **Umístění:** `45–172` · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu Flutteru, deklaruje `db`, `api` a `lastRequest`, registruje `setUp`, `tearDown`, lokální funkce `createCubit` a `logRescue` a dva případy.

<a id="symbol-5bdba21e5704540e"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-5bdba21e5704540e` · **Umístění:** `54–95` · **Role:** registrační kořen

Před každým případem otevře databázi Drift v paměti, vytvoří atrapu API, vynuluje `lastRequest`, nastaví stub `api.suggest`, vyčistí `GetIt`, zaregistruje v něm DAO léčby hypoglykemie a vloží čerstvé CGM čtení 9,8 mmol/l změřené před 2 min se zdrojem `mock` (komentář ř. 82: bez něj by kalkulačka návrh nedala).

<a id="symbol-1e3340efee3a5e01"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-1e3340efee3a5e01` · **Umístění:** `97–100` · **Role:** registrační kořen

Po každém případu vyčistí `GetIt` a zavře databázi.

<a id="symbol-ead81f5c46a14d9a"></a>
#### `main.createCubit`

**ID:** `SYMBOL-ead81f5c46a14d9a` · **Umístění:** `102–106` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1e636f0c6b314401)

Vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s atrapou API a s DAO glykemie a dávek z testovací databáze. Použití: 2 z 2 případů modulu ([`main.@test:1`](#symbol-28e89342c9724ca4), [`main.@test:2`](#symbol-4af4656ccaccd6f6)).

<a id="symbol-fa90053d90892421"></a>
#### `main.logRescue`

**ID:** `SYMBOL-fa90053d90892421` · **Umístění:** `108–124` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-1e636f0c6b314401)

Vloží přes DAO léčby hypoglykemie záznam uživatele 1 s časem teď − `ago`: jednotka `tableta`, množství 4, sacharidy 16 g, původ gramáže `declared`, typ `glucose`, položka `glucose_tablet`. Použití: 2 z 2 případů modulu ([`main.@test:1`](#symbol-28e89342c9724ca4), [`main.@test:2`](#symbol-4af4656ccaccd6f6)).

## Modul 6: `carbs_scaler_test.dart`

**Zdroj:** `mobile/test/presentation/carbs_scaler_test.dart`

Mobilní testy převodu sacharidů pro kalkulačku [`scaleCarbsGramsForBolus`](../mobile/rychle-pridani.md#symbol-4d8491a99b7c24f7) s parametry `catalogCarbs` (sacharidy předlohy v g), `defaultPortion` (výchozí množství) a `portions` (zadané množství ve stejné jednotce). Podle reference [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md) je výsledek sacharidy × zadané ÷ výchozí množství, přípustný jen konečný a nejvýše 500 g, a helper nic tiše neořezává. Modul nemá komentář ani pomocné definice.

### Dohledatelné test cases

<a id="symbol-3014938b184d5ff8"></a>
#### 1. Platná katalogová porce se přepočte

**ID:** `SYMBOL-3014938b184d5ff8` · **Callback:** `5–7` · **Původní název:** `scales a valid catalog portion`

**Příprava:** `scaleCarbsGramsForBolus(50, 100, 30)`: sacharidy předlohy 50 g na výchozí množství 100, zadané množství 30 (stejná jednotka množství).

**Požadovaný assert contract:** Výsledek 15 g (50 g × 30 ÷ 100).

**Meze:** Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-4228f5609b4adfdd"></a>
#### 2. Výsledek nad 500 g se odmítne, neořízne

**ID:** `SYMBOL-4228f5609b4adfdd` · **Callback:** `9–14` · **Původní název:** `rejects values above 500g instead of clamping`

**Příprava:** `scaleCarbsGramsForBolus(600, 1, 1)`: sacharidy předlohy 600 g na výchozí množství 1, zadané množství 1.

**Požadovaný assert contract:** Volání vyhodí [`CarbsValidationException`](../mobile/rychle-pridani.md#symbol-0e7a1ddd5c1ae800).

**Meze:** Výsledek by byl 600 g; přesnou hranici 500 g netestuje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

<a id="symbol-11204360371fd2f3"></a>
#### 3. NaN a nekonečna se odmítnou

**ID:** `SYMBOL-11204360371fd2f3` · **Callback:** `16–23` · **Původní název:** `rejects NaN and infinities`

**Příprava:** V cyklu sacharidy předlohy `double.nan`, `double.infinity` a `double.negativeInfinity`, výchozí i zadané množství 1.

**Požadovaný assert contract:** Pro tři hodnoty volání vyhodí `CarbsValidationException`.

**Meze:** Nekonečné výchozí ani zadané množství netestuje. Vazba: [CALC-QUICK-ADD-CARBS-OFFER](../../technika/rychle-pridani.md).

### Vlastní pomocné definice a registrace

<a id="symbol-f50d638368b529d2"></a>
#### `main`

**ID:** `SYMBOL-f50d638368b529d2` · **Umístění:** `4–24` · **Role:** registrační kořen

Lokální `void main()` registruje tři případy na nejvyšší úrovni.

## Modul 7: `historie_hledani_id_jidla_2026_09_28_test.dart`

**Zdroj:** `mobile/test/presentation/historie_hledani_id_jidla_2026_09_28_test.dart`

Mobilní testy N5 / NEW-MOB-05 (audit 27. 9. 2026, rozhodnutí majitele 28. 9. 2026, Q5 A): import výsledku hledání v Deníku přes [`RecordHistoryCubit.searchServerForTest`](../mobile/denik-cubit.md#symbol-d6bff866c4f8c23f) nesmí uložit serverové ID jídla jako místní ID katalogu. Modelová situace podle komentáře ř. 5–12: katalog má „Pizza“ s místním ID 7 a serverovým ID 99; hledání doveze starý záznam jídla se serverovým ID 7 („Guláš“), které v katalogu není. Očekává se stejný převod jako v synchronizaci (komentář ř. 11, [`SyncService.lokalniMealIdZeServeru`](../mobile/synchronizacni-sluzba.md#symbol-0c16dba89318df47)): jídlo v katalogu dostane své místní ID, jinak zápornou značku (−7). Komentáře „Dnes … SPADNE“ (ř. 9–10, 131 a 137) popisují stav před opravou. HTTP obsluhuje vlastní adaptér `_Hledani` bez sítě, databáze Drift je v paměti; pomocník `createMockSyncService` z `mobile/test/helpers/mock_sync_service.dart` je mimo dávku a nečetl se. ID jídel jsou celá čísla bez jednotky, porce záznamu 1,0 `ks`. Proměnná `db` (ř. 64) nemá vlastní identitu.

### Dohledatelné test cases

<a id="symbol-c7ceaac13cded455"></a>
#### 1. Jídlo mimo katalog se serverovým ID 7 dostane značku −7, ne místní ID Pizzy

**ID:** `SYMBOL-c7ceaac13cded455` · **Callback:** `129–133` (volání na ř. 127) · **Původní název:** `⭐ jídlo MIMO katalog (server 7) ⇒ záporná značka -7, ⛔ ne lokální Pizza 7`

**Příprava:** Hledání vrátí záznam 5001 s `meal_id` 7 a názvem „Guláš“; katalog má „Pizza“ (místní ID 7, serverové 99).

**Požadovaný assert contract:** Uložená událost 5001 má `mealId` −7.

**Meze:** Komentář ř. 131 („Dnes: 7 … SPADNE“) popisuje stav před opravou. Vazba: [CALC-HISTORY-SEARCH-IMPORT](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import).

<a id="symbol-b054d1f4184b7438"></a>
#### 2. Jídlo v katalogu se serverovým ID 99 dostane místní ID 7

**ID:** `SYMBOL-b054d1f4184b7438` · **Callback:** `135–139` · **Původní název:** `⭐ jídlo V katalogu (server 99) ⇒ jeho lokální PK 7`

**Příprava:** Hledání vrátí záznam 5002 s `meal_id` 99 a názvem „Pizza“.

**Požadovaný assert contract:** Uložená událost 5002 má `mealId` 7.

**Meze:** Komentář ř. 137 popisuje stav před opravou. Vazba: [CALC-HISTORY-SEARCH-IMPORT](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import).

<a id="symbol-5986c3a63fbe3e8f"></a>
#### 3. Záznam bez meal_id dostane 0

**ID:** `SYMBOL-5986c3a63fbe3e8f` · **Callback:** `141–144` · **Původní název:** `regrese: bez meal_id ⇒ 0 (jídlo bez katalogu)`

**Příprava:** Hledání vrátí záznam 5003 bez `meal_id` (název „X“).

**Požadovaný assert contract:** Uložená událost 5003 má `mealId` 0.

**Meze:** Vazba: [CALC-HISTORY-SEARCH-IMPORT](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import).

<a id="symbol-e4faa8b317ee9487"></a>
#### 4. Bez katalogu v cubitu dostane záznam značku −99

**ID:** `SYMBOL-e4faa8b317ee9487` · **Callback:** `147–153` (volání na ř. 146) · **Původní název:** `⛔ bez katalogu v cubitu ⇒ značka, nikdy kladné serverové číslo`

**Příprava:** Cubit s `sKatalogem: false` (bez `mealDao`); hledání vrátí záznam 5004 s `meal_id` 99.

**Požadovaný assert contract:** Uložená událost 5004 má `mealId` −99.

**Meze:** Případ kontroluje jen výslednou značku; jídlo 99 v katalogu databáze cubit bez `mealDao` nehledá. Vazba: [CALC-HISTORY-SEARCH-IMPORT](../../medicina/denik-rozsahy-a-nacitani.md#calc-history-search-import).

### Vlastní pomocné definice a registrace

<a id="symbol-318f68ab8ceb8054"></a>
#### `_MockApiClient`

**ID:** `SYMBOL-318f68ab8ceb8054` · **Umístění:** `33` · **Role:** pomocná definice

Atrapa `ApiClient` (mocktail); v `cubitS` vrací `Dio` s adaptérem `_Hledani`. Použití: v definici [`main.cubitS`](#symbol-62a50a4074b49476).

<a id="symbol-803f9c6f6cb06cc2"></a>
#### `_Hledani`

**ID:** `SYMBOL-803f9c6f6cb06cc2` · **Umístění:** `35–58` · **Definice:** ř. 36 (rozsah začíná dokumentačním komentářem na ř. 35) · **Role:** pomocná definice

Adaptér `HttpClientAdapter` „HTTP na oko“ (dokumentační komentář ř. 35): na požadavek vrátí seznam `vysledky` (pole na ř. 39) jako JSON se stavem 200. Použití: v definici [`main.cubitS`](#symbol-62a50a4074b49476).

<a id="symbol-09f7686862edda38"></a>
#### `_Hledani.new`

**ID:** `SYMBOL-09f7686862edda38` · **Umístění:** `37` · **Role:** pomocná definice · **Vlastník:** [`_Hledani`](#symbol-803f9c6f6cb06cc2)

Uloží seznam výsledků `vysledky`. Použití: v definici [`main.cubitS`](#symbol-62a50a4074b49476).

<a id="symbol-3cbebea6e06a78cf"></a>
#### `_Hledani.fetch`

**ID:** `SYMBOL-3cbebea6e06a78cf` · **Umístění:** `41–54` · **Definice:** ř. 42 (rozsah začíná anotací na ř. 41) · **Role:** pomocná definice · **Vlastník:** [`_Hledani`](#symbol-803f9c6f6cb06cc2)

Vrátí `ResponseBody.fromString` s JSON kódováním `vysledky`, stavem 200 a hlavičkou `content-type` `application/json`; požadavek ani jeho proud nečte. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá `Dio` přes rozhraní `HttpClientAdapter`.

<a id="symbol-b7c48b5c294edb97"></a>
#### `_Hledani.close`

**ID:** `SYMBOL-b7c48b5c294edb97` · **Umístění:** `56–57` · **Definice:** ř. 57 (rozsah začíná anotací na ř. 56) · **Role:** pomocná definice · **Vlastník:** [`_Hledani`](#symbol-803f9c6f6cb06cc2)

Prázdná metoda rozhraní. Použití: strojové hledání přímé volání v modulu nenašlo; metodu volá `Dio` přes rozhraní `HttpClientAdapter`.

<a id="symbol-0310a26ff42f054a"></a>
#### `main`

**ID:** `SYMBOL-0310a26ff42f054a` · **Umístění:** `60–154` · **Role:** registrační kořen

Lokální `void main()`: inicializuje testovací vazbu Flutteru, vypne varování Drift o více databázích, registruje `setUp`, `tearDown`, lokální funkce `cubitS`, `zaznam`, `ustal` a `ulozeneMealId` a čtyři případy.

<a id="symbol-982ac0b2a4e4ca90"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-982ac0b2a4e4ca90` · **Umístění:** `66–79` · **Role:** registrační kořen

Před každým případem otevře databázi Drift v paměti a vloží do katalogu přes [`MealDao.insertMeal`](../mobile/jidelni-dao.md#symbol-4b1810bf64f53e9b) jídlo „Pizza“ s místním ID 7 a serverovým ID 99 (čas 28. 9. 2026 UTC).

<a id="symbol-1ceb6e1e4432311e"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-1ceb6e1e4432311e` · **Umístění:** `81–83` · **Role:** registrační kořen

Po každém případu databázi zavře.

<a id="symbol-62a50a4074b49476"></a>
#### `main.cubitS`

**ID:** `SYMBOL-62a50a4074b49476` · **Umístění:** `85–102` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0310a26ff42f054a)

Vytvoří [`RecordHistoryCubit`](../mobile/denik-cubit.md#symbol-f3cc9a22719a25ae) se skutečnými DAO testovací databáze, atrapou synchronizace `createMockSyncService()` a atrapou `ApiClient`, jejíž `dio` míří na testovací adresu `test.local` s adaptérem `_Hledani(vysledky)`. Při `sKatalogem` `false` předá `mealDao` `null`. Použití: 4 z 4 případů modulu ([`main.@test:1`](#symbol-c7ceaac13cded455), [`main.@test:2`](#symbol-b054d1f4184b7438), [`main.@test:3`](#symbol-5986c3a63fbe3e8f), [`main.@test:4`](#symbol-e4faa8b317ee9487)).

<a id="symbol-15f815c21b33af56"></a>
#### `main.zaznam`

**ID:** `SYMBOL-15f815c21b33af56` · **Umístění:** `104–112` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0310a26ff42f054a)

Sestaví serverový záznam jídla: `id`, `meal_id` (výchozí `null`), `meal_name_snapshot` (výchozí „X“), porce 1,0 `ks` a čas 24. 12. 2025 18:00. Použití: 4 z 4 případů modulu ([`main.@test:1`](#symbol-c7ceaac13cded455), [`main.@test:2`](#symbol-b054d1f4184b7438), [`main.@test:3`](#symbol-5986c3a63fbe3e8f), [`main.@test:4`](#symbol-e4faa8b317ee9487)).

<a id="symbol-2684265de6ae2e14"></a>
#### `main.ustal`

**ID:** `SYMBOL-2684265de6ae2e14` · **Umístění:** `115–116` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0310a26ff42f054a)

Počká 50 ms, aby doběhlo `loadData()`, které konstruktor cubitu spouští bez `await` (komentář ř. 114). Použití: v definici [`main.ulozeneMealId`](#symbol-0046e4f16b51811e).

<a id="symbol-0046e4f16b51811e"></a>
#### `main.ulozeneMealId`

**ID:** `SYMBOL-0046e4f16b51811e` · **Umístění:** `118–125` · **Role:** pomocná definice · **Vlastník:** [`main`](#symbol-0310a26ff42f054a)

Počká (`ustal`), zavolá [`RecordHistoryCubit.searchServerForTest`](../mobile/denik-cubit.md#symbol-d6bff866c4f8c23f) s dotazem `gulas`, najde událost podle serverového ID přes [`MealEventDao.findByServerId`](../mobile/jidelni-udalosti-dao.md#symbol-176a7a44efcb4df3), znovu počká, zavře cubit a vrátí `mealId` nalezené události, případně `null`. Použití: 4 z 4 případů modulu ([`main.@test:1`](#symbol-c7ceaac13cded455), [`main.@test:2`](#symbol-b054d1f4184b7438), [`main.@test:3`](#symbol-5986c3a63fbe3e8f), [`main.@test:4`](#symbol-e4faa8b317ee9487)).

## Modul 8: `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart`

**Zdroj:** `mobile/test/presentation/historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart`

Mobilní testy F1-3 (rozhodnutí majitele 7. 10. 2026 „b“): historie jídla i u potravin ze skeneru. Pravidlo [`vyskytyJidlaVcetneNazvu`](../mobile/historie-jidla.md#symbol-8945f17dd3b7e5b8) přidá po výskytech podle ID (bez štítku, mají přednost) záznamy se stejným názvem se štítkem „podle názvu“ a vrací [`VyskytJidla`](../mobile/historie-jidla.md#symbol-8134b6c0a0f24ab1); [`jeShodaJenPodleNazvu`](../mobile/historie-jidla.md#symbol-dacca014ddc6ae04) rozhoduje shodu jen podle názvu; původní [`vyskytyJidla`](../mobile/historie-jidla.md#symbol-8404863c4096f6de) (pravidlo U2-3, [`jeVyskytemJidla`](../mobile/historie-jidla.md#symbol-6ce58ed5864e5889)) bere jen shodu podle ID. Pojistky podle komentáře ř. 16–19: `meal_id` 0 nikdy, různé názvy nic cizího, právě zapsané jídlo není dřívější výskyt. Komentář ř. 21–22 uvádí, že `mealId` pro `/suggest` se nemění a test s výpočtem dávky nesouvisí. Druhá skupina vykresluje kartu [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) s inline historií nad databází Drift v paměti; odpověď serveru bez dávky je atrapa. Porce jsou v g (`portionUnit` `g`); karta je podle asercí ukazuje s desetinnou tečkou („33.0 g“). Konstanta `_t0` je 7. 10. 2026 12:00 (ř. 39). Komentář ř. 12–14 popisuje stav před opravou („dnes spadne“). Proměnné `db`, `api` a `cs` skupiny 2 (ř. 186–188) a počítadlo `i` v `setUp` (ř. 207) nemají vlastní identitu.

### Dohledatelné test cases

<a id="symbol-96d9ea08c9c20647"></a>
#### 1. Naskenovaný Tvaroh bez shody ID najde dřívější Tvarohy se štítkem

**ID:** `SYMBOL-96d9ea08c9c20647` · **Callback:** `60–82` (volání na ř. 59) · **Původní název:** `naskenovaný „Tvaroh" bez id-shody ⇒ výskyty „Tvaroh" se štítkem_2026_10_07`

**Příprava:** Záznamy `a` (ID 21, „Tvaroh“, před 30 h), `b` (22, „ tvaroh “ s mezerami, 5 h) a `c` (7, „Pizza“, 2 h); [`vyskytyJidlaVcetneNazvu`](../mobile/historie-jidla.md#symbol-8945f17dd3b7e5b8) bez místního i serverového ID jídla s názvem „Tvaroh“.

**Požadovaný assert contract:** Pořadí `localUuid` je `[b, a]` (od nejnovějšího; velikost písmen a okrajové mezery se nepočítají); u obou `jenPodleNazvu` `true`; původní [`vyskytyJidla`](../mobile/historie-jidla.md#symbol-8404863c4096f6de) se stejnými vstupy vrátí prázdný seznam.

**Meze:** Komentář ř. 76 („Dnes …“) popisuje původní pravidlo U2-3, ne stav před opravou. Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-4dea0901f6879d9c"></a>
#### 2. Shoda podle ID má přednost a je bez štítku

**ID:** `SYMBOL-4dea0901f6879d9c` · **Callback:** `84–103` · **Původní název:** `shoda podle id má přednost a je bez štítku_2026_10_07`

**Příprava:** `novy` (22, „Tvaroh“, 1 h), `vlastni` (23, „Tvaroh“, 48 h) a `stary` (9, „Tvaroh“, 3 h); místní ID jídla 23, název „Tvaroh“.

**Požadovaný assert contract:** Pořadí `[vlastni, novy, stary]`; první je bez štítku (`jenPodleNazvu` `false`), další dva se štítkem; `vlastni` je ve výsledku právě jednou.

**Meze:** Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-07904932677376d8"></a>
#### 3. Záznam s ID 0 se nikdy nevezme, ani při stejném názvu

**ID:** `SYMBOL-07904932677376d8` · **Callback:** `105–131` · **Původní název:** `id 0: ⛔ nikdy, ani se stejným názvem_2026_10_07`

**Příprava:** [`jeShodaJenPodleNazvu`](../mobile/historie-jidla.md#symbol-dacca014ddc6ae04) s ID záznamu 0 a názvem „Tvaroh“ u záznamu i jídla; `vyskytyJidlaVcetneNazvu` nad záznamy `nula` (0, „Tvaroh“) a `nula2` (0, „Rohlík“) bez ID karty; potom nad `nula` s místním i serverovým ID karty 0.

**Požadovaný assert contract:** `jeShodaJenPodleNazvu` vrátí `false`; oba výsledky jsou prázdné.

**Meze:** Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-1b6caca10ce9a0d8"></a>
#### 4. Rýže a pizza: různé názvy nic cizího nepřidají

**ID:** `SYMBOL-1b6caca10ce9a0d8` · **Callback:** `133–156` · **Původní název:** `rýže × pizza: dál nic cizího (U2-3)_2026_10_07`

**Příprava:** `pizza` (7, „Pizza“, 1 h), `ryze` (3, „Rýže“, 2 h) a `ryze-stara` (7, „Rýže“, 3 h); místní ID 3, serverové 7, název „Rýže“ (komentář ř. 134).

**Požadovaný assert contract:** Pořadí `[ryze, ryze-stara]`; žádný nemá štítek; `jeShodaJenPodleNazvu` pro ID 7 a „Pizza“ proti „Rýže“ vrátí `false`.

**Meze:** Záznam `pizza` se stejným ID 7 jako serverové ID karty ve výsledku není; test to dokládá výsledkem, ne zdůvodněním. Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-d6be5bed3d23b814"></a>
#### 5. Právě zapsané jídlo se vynechá a prázdný název nic nenajde

**ID:** `SYMBOL-d6be5bed3d23b814` · **Callback:** `158–180` · **Původní název:** `právě zapsané jídlo se vynechá, prázdný název nic_2026_10_07`

**Příprava:** `teď` (30, „Tvaroh“, 0 h) a `dřív` (21, „Tvaroh“, 20 h) s `vynechatLocalUuid` `teď`; podruhé záznam `x` (5, název ze dvou mezer) a název jídla z jedné mezery.

**Požadovaný assert contract:** První výsledek je `[dřív]`; druhý je prázdný.

**Meze:** Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-5f65b9edd71640e1"></a>
#### 6. Karta ze skeneru ukáže dřívější Tvarohy se štítkem

**ID:** `SYMBOL-5f65b9edd71640e1` · **Callback:** `318–343` (volání na ř. 316) · **Původní název:** `A: ze skeneru (bez lokální položky) ukáže dřívější „Tvarohy" se štítkem_2026_10_07`

**Příprava:** `pumpCard` s `mealId` 0, bez `localMealId`, s názvem „Tvaroh“ a `mealEventLocalUuid` `ev-ted`.

**Požadovaný assert contract:** Klíč `historie_jidla_nedostupna` chybí; právě jednou texty s „33.0 g“, „22.0 g“ a „11.0 g“; tři štítky `stitek_podle_nazvu` a tři texty `historieJidlaPodleNazvu`; právě jedno vysvětlení `historie_jidla_podle_nazvu_vysvetleni`; texty „77.0 g“ (ID 0), „99.0 g“ (pizza) a „55.0 g“ (právě zapsané) chybí; text „(3×)“ je právě jednou.

**Meze:** Důvod u chybějícího klíče (ř. 326) popisuje stav před opravou. Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-b3595dedb4892185"></a>
#### 7. Karta z katalogu ukáže výskyt podle ID bez štítku

**ID:** `SYMBOL-b3595dedb4892185` · **Callback:** `346–381` (volání na ř. 345) · **Původní název:** `B: z katalogu — výskyt podle id bez štítku a první_2026_10_07`

**Příprava:** `pumpCard` s `mealId` 0, `localMealId` 23 a názvem „Tvaroh“, bez vynechání.

**Požadovaný assert contract:** Text „(4×)“ právě jednou; „33.0 g“ právě jednou; v řádku `InkWell` s „33.0 g“ žádný štítek; v řádku s „22.0 g“ právě jeden štítek; „77.0 g“ chybí.

**Meze:** Komentář ř. 353 (4 výskyty, inline 3: 23, 30 a 22) aserce dokládají jen počtem „(4×)“ a dvěma řádky; řádek 30 (55 g) ani pořadí („první“ v názvu testu) nekontrolují. Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

<a id="symbol-158108df38365bd7"></a>
#### 8. Bez shody názvem a bez položky zůstane věta proč

**ID:** `SYMBOL-158108df38365bd7` · **Callback:** `384–391` (volání na ř. 383) · **Původní název:** `C: bez shody názvem a bez položky dál věta proč (DK11)_2026_10_07`

**Příprava:** `pumpCard` s `mealId` 0 a názvem „Rohlík“.

**Požadovaný assert contract:** Právě jeden klíč `historie_jidla_nedostupna` a právě jeden text `historieJidlaNedostupna`; žádný štítek; „77.0 g“ chybí.

**Meze:** Výpočetní karta CALC pro výběr výskytů jídla neexistuje; technický popis je [Historie jídla: totožnost výskytů](../../technika/historie-jidla-a-nabidka.md).

### Vlastní pomocné definice a registrace

<a id="symbol-9df872bfcb472c0a"></a>
#### `_MockBolusApi`

**ID:** `SYMBOL-9df872bfcb472c0a` · **Umístění:** `37` · **Role:** pomocná definice

Atrapa `BolusCalculatorApiClient` (mocktail); stub [`BolusCalculatorApiClient.suggest`](../mobile/kalkulacka-mobilni-kontrakt.md#symbol-a4ab8fa8320a3cd4) nastavuje `setUp` skupiny 2. Použití: v definici [`main.@group:2.@setUp:1`](#symbol-fd668c6c0619d8ab).

<a id="symbol-a356df3780b6ded1"></a>
#### `_r`

**ID:** `SYMBOL-a356df3780b6ded1` · **Umístění:** `41–55` · **Role:** pomocná definice

Sestaví `MealEventRow`: `localUuid` `uuid`, lokální ID z hashe UUID, uživatel 1, `mealId`, název `nazev`, porce 1 g, čas `_t0` − `hodinZpet` h (výchozí 1 h), stav `synced`, bez smazání. Použití: 5 z 8 případů modulu ([`main.@group:1.@test:1`](#symbol-96d9ea08c9c20647), [`main.@group:1.@test:2`](#symbol-4dea0901f6879d9c), [`main.@group:1.@test:3`](#symbol-07904932677376d8), [`main.@group:1.@test:4`](#symbol-1b6caca10ce9a0d8), [`main.@group:1.@test:5`](#symbol-d6be5bed3d23b814)).

<a id="symbol-863ee27a225ee6a9"></a>
#### `main`

**ID:** `SYMBOL-863ee27a225ee6a9` · **Umístění:** `57–393` · **Role:** registrační kořen

Lokální `void main()` registruje dvě skupiny.

<a id="symbol-23bf57da54fd4c43"></a>
#### `main.@group:1`

**ID:** `SYMBOL-23bf57da54fd4c43` · **Umístění:** `58–181` · **Role:** registrační kořen

Registruje skupinu „F1-3 pravidlo vyskytyJidlaVcetneNazvu“ s pěti čistými případy.

<a id="symbol-6d028ef67de4fec2"></a>
#### `main.@group:2`

**ID:** `SYMBOL-6d028ef67de4fec2` · **Umístění:** `183–392` · **Role:** registrační kořen

Registruje skupinu „F1-3 karta návrhu dávky — inline historie podle názvu“: zavolá `TestWidgetsFlutterBinding.ensureInitialized()`, deklaruje `db`, `api` a české texty `cs`, registruje `setUp`, `tearDown`, lokální funkci `pumpCard` a tři widgetové případy.

<a id="symbol-fd668c6c0619d8ab"></a>
#### `main.@group:2.@setUp:1`

**ID:** `SYMBOL-fd668c6c0619d8ab` · **Umístění:** `190–267` · **Role:** registrační kořen

Před každým případem skupiny otevře databázi Drift v paměti, vytvoří atrapu API, vyčistí `GetIt` a zaregistruje databázi, vloží čerstvé CGM čtení 8,4 mmol/l před 2 min a přes lokální `zaznam` šest událostí (komentář ř. 230–232): `ev-ted` (ID 30, „Tvaroh“, 55 g, 1 h), `ev-23` (23, „Tvaroh“, 33 g, 2 h), `ev-22` (22, „tvaroh“, 22 g, 3 h), `ev-21` (21, „Tvaroh “ s mezerou, 11 g, 4 h), `ev-0` (0, „Tvaroh“, 77 g, 5 h) a `ev-pizza` (7, „Pizza“, 99 g, 6 h). Nakonec nastaví stub `api.suggest` s odpovědí bez dávky.

<a id="symbol-8be6d1d667b0a765"></a>
#### `main.@group:2.@setUp:1.zaznam`

**ID:** `SYMBOL-8be6d1d667b0a765` · **Umístění:** `208–228` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2.@setUp:1`](#symbol-fd668c6c0619d8ab)

Zvýší počítadlo `i` a vloží přes [`MealEventDao.insertEvent`](../mobile/jidelni-udalosti-dao.md#symbol-753ce2e361ec5269) jídelní událost (`uuid`, `mealId`, `nazev`, porce `porce` v g, uživatel 1) s časem teď − `i` h. Pořadí volání tak určuje stáří: první vložená událost je nejnovější (1 h). Použití: v definici [`main.@group:2.@setUp:1`](#symbol-fd668c6c0619d8ab).

<a id="symbol-adeff7ca79d00c47"></a>
#### `main.@group:2.@tearDown:1`

**ID:** `SYMBOL-adeff7ca79d00c47` · **Umístění:** `269–272` · **Role:** registrační kořen

Po každém případu skupiny vyčistí `GetIt` a zavře databázi.

<a id="symbol-3d846629a7906386"></a>
#### `main.@group:2.pumpCard`

**ID:** `SYMBOL-3d846629a7906386` · **Umístění:** `274–314` · **Role:** pomocná definice · **Vlastník:** [`main.@group:2`](#symbol-6d028ef67de4fec2)

Vytvoří [`BolusCalculatorCubit`](../mobile/kalkulacka-rizeni.md#symbol-653b581fc5cdf72b) s atrapou API, přes `tester.runAsync` načte návrh (`mealId`, porce 1, sacharidy 60 g), vykreslí [`MealInsightCard`](../mobile/karta-navrhu.md#symbol-3b08bc24c1b63804) (`mealId`, `localMealId`, `mealName`, porce 1, `mealEventLocalUuid`, prázdné `onConfirm` a `onCancel`) a místo `pumpAndSettle` (komentář ř. 307) počká 50 ms reálného času a udělá dva snímky (bez posunu a 50 ms). Vrátí cubit. Použití: 3 z 8 případů modulu ([`main.@group:2.@testWidgets:1`](#symbol-5f65b9edd71640e1), [`main.@group:2.@testWidgets:2`](#symbol-b3595dedb4892185), [`main.@group:2.@testWidgets:3`](#symbol-158108df38365bd7)).

## Dohledatelnost vnořených callbacků

Vnořený callback není samostatný test case. Má původní ID a vlastníka s vlastní kotvou na této stránce. Typové callbacky `when`, `thenAnswer`, `verify`, `verifyNever`, predikáty a `map` mají popis ověřený u každého řádku ve zdroji; callbacky s logikou jsou označené.

| Existující ID a řádek | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-ffd58ee6eb99a865"></a>`SYMBOL-ffd58ee6eb99a865` · `159` | `main.@group:2.@test:3.@map:1`, `map` | [případ `main.@group:2.@test:3`](#symbol-95baa7126ff1f0f9) · `upozorneni_korekce_2026_10_02_test.dart` | Vrátí `kodText` položky. |
| <a id="symbol-6850fad4db887c90"></a>`SYMBOL-6850fad4db887c90` · `225` | `main.@group:3.@test:1.@map:1`, `map` | [případ `main.@group:3.@test:1`](#symbol-b5db684e74a14882) · `upozorneni_korekce_2026_10_02_test.dart` | Vrátí `kodText` upozornění. |
| <a id="symbol-b11c5ba821a976b2"></a>`SYMBOL-b11c5ba821a976b2` · `255` | `main.@group:3.@test:4.@map:1`, `map` | [případ `main.@group:3.@test:4`](#symbol-159b8e7865fe1e6b) · `upozorneni_korekce_2026_10_02_test.dart` | Vrátí `kodText` upozornění. |
| <a id="symbol-e258749256c29e3b"></a>`SYMBOL-e258749256c29e3b` · `124` | `main.@setUp:1.@when:1`, `when(...).thenReturn` | [registrace `main.@setUp:1`](#symbol-345dfa2d886496f6) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí getter `mockConnectivity.isOnline`; navazující `thenReturn` vrátí `true`. |
| <a id="symbol-cff54db8ffc120ed"></a>`SYMBOL-cff54db8ffc120ed` · `125` | `main.@setUp:1.@when:2`, `when` | [registrace `main.@setUp:1`](#symbol-345dfa2d886496f6) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí getter `mockConnectivity.onConnectivityChanged` pro stub. |
| <a id="symbol-8194fba1c6f5a45e"></a>`SYMBOL-8194fba1c6f5a45e` · `126` | `main.@setUp:1.@thenAnswer:1`, `thenAnswer` | [registrace `main.@setUp:1`](#symbol-345dfa2d886496f6) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí prázdný proud `Stream.empty`. |
| <a id="symbol-a8ec02375734059f"></a>`SYMBOL-a8ec02375734059f` · `141` | `main.@setUp:1.@when:3`, `when` | [registrace `main.@setUp:1`](#symbol-345dfa2d886496f6) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.get(any())`; navazující `thenAnswer` předá `fakeGet` jako odkaz na funkci. |
| <a id="symbol-b28b575531f77ca5"></a>`SYMBOL-b28b575531f77ca5` · `143` | `main.@setUp:1.@when:4`, `when` | [registrace `main.@setUp:1`](#symbol-345dfa2d886496f6) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.get` s pojmenovaným `queryParameters`; odpověď opět `fakeGet`. |
| <a id="symbol-b9aa11fe249e6723"></a>`SYMBOL-b9aa11fe249e6723` · `213` | `main.serverOdpovida409Smazane.@when:1`, `when` | [helper `main.serverOdpovida409Smazane`](#symbol-b76b4e3608ba065c) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.post` s libovolnou cestou, daty a `options`. |
| <a id="symbol-353922bc054459c0"></a>`SYMBOL-353922bc054459c0` · `214–240` | `main.serverOdpovida409Smazane.@thenAnswer:1`, `thenAnswer` s logikou | [helper `main.serverOdpovida409Smazane`](#symbol-b76b4e3608ba065c) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Pro cestu jídel zvýší `mealPosts`, sestaví tělo 409 podle `tvar` a vyhodí `DioException` typu `badResponse` se stavem 409. |
| <a id="symbol-f37ceceb4ba582f2"></a>`SYMBOL-f37ceceb4ba582f2` · `244` | `main.serverPutObnoviOk.@when:1`, `when` | [helper `main.serverPutObnoviOk`](#symbol-3281e8c7726198e1) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.put` s libovolnou cestou, daty a `options`. |
| <a id="symbol-dcc0b99f76f68514"></a>`SYMBOL-dcc0b99f76f68514` · `245–249` | `main.serverPutObnoviOk.@thenAnswer:1`, `thenAnswer` | [helper `main.serverPutObnoviOk`](#symbol-3281e8c7726198e1) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí odpověď 200 s tělem `id` = `serverId` a `is_active` `true`. |
| <a id="symbol-58cb10d689424aae"></a>`SYMBOL-58cb10d689424aae` · `296–300` | `main.@group:2.@test:1.@verify:1`, `verify(...).called(1)` | [případ `main.@group:2.@test:1`](#symbol-ec0c2ac31c6c8a16) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Popisuje PUT na cestu jídel s ID 77 a tělem `is_active` `true` (libovolné `options`), který má proběhnout právě jednou. |
| <a id="symbol-9349407a97b9940e"></a>`SYMBOL-9349407a97b9940e` · `315` | `main.@group:2.@test:2.@when:1`, `when(...).thenThrow` | [případ `main.@group:2.@test:2`](#symbol-503c7ff7c09f6bbc) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.put`; navazující `thenThrow` vyhodí `DioException` typu `connectionTimeout`. |
| <a id="symbol-4c0b23a194b1b1bf"></a>`SYMBOL-4c0b23a194b1b1bf` · `347` | `main.@group:3.@test:1.@verifyNever:1`, `verifyNever` | [případ `main.@group:3.@test:1`](#symbol-f69735495cc2191d) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Popisuje PUT s libovolnými argumenty, který nesmí nastat. |
| <a id="symbol-24b51df2895da2a9"></a>`SYMBOL-24b51df2895da2a9` · `421–432` | `main.@group:6.@test:1.@callback:1`, obsluha v `getResponses` | [případ `main.@group:6.@test:1`](#symbol-cea59ca0b6968a33) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Pro libovolný dotaz vrátí `results` s jídlem 55 „Palačinky“ (`is_active` `false`, porce 1,0 `ks`) a `total` 1. |
| <a id="symbol-6aaa188b74d72653"></a>`SYMBOL-6aaa188b74d72653` · `443–448` | `main.@group:6.@test:2.@callback:1`, obsluha v `getResponses` | [případ `main.@group:6.@test:2`](#symbol-3345319baa54d4d7) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí `results` s jídlem 56 „Řízek“ (`is_active` `false`) a `total` 1. |
| <a id="symbol-13bb7d7368067da0"></a>`SYMBOL-13bb7d7368067da0` · `458–463` | `main.@group:6.@test:3.@callback:1`, obsluha v `getResponses` | [případ `main.@group:6.@test:3`](#symbol-93f06bc46e4f68ed) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí `results` s jídlem 77 „zmrzlina“ (`is_active` `false`) a `total` 1. |
| <a id="symbol-6af1bd09cff15e95"></a>`SYMBOL-6af1bd09cff15e95` · `488` | `main.@group:7.@test:1.@map:1`, `map` | [případ `main.@group:7.@test:1`](#symbol-152d89adf9277955) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí název jídla z `getAll`. |
| <a id="symbol-a10f4bdcca94eb9e"></a>`SYMBOL-a10f4bdcca94eb9e` · `493` | `main.@group:7.@test:1.@map:2`, `map` | [případ `main.@group:7.@test:1`](#symbol-152d89adf9277955) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí název jídla z první hodnoty `watchAll`. |
| <a id="symbol-e06c63fa9809bdd4"></a>`SYMBOL-e06c63fa9809bdd4` · `497` | `main.@group:7.@test:1.@map:3`, `map` | [případ `main.@group:7.@test:1`](#symbol-152d89adf9277955) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vrátí název jídla z první hodnoty `watchByCategory(9)`. |
| <a id="symbol-1ef671cc168f5243"></a>`SYMBOL-1ef671cc168f5243` · `509` | `main.@group:7.@test:2.@when:1`, `when` | [případ `main.@group:7.@test:2`](#symbol-7dae6e7d7d65484f) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.post` s libovolnou cestou, daty a `options`. |
| <a id="symbol-9e5ba48ca793b1ab"></a>`SYMBOL-9e5ba48ca793b1ab` · `510–518` | `main.@group:7.@test:2.@thenAnswer:1`, `thenAnswer` s logikou | [případ `main.@group:7.@test:2`](#symbol-7dae6e7d7d65484f) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Pro cestu jídel zvýší `mealPosts`; vrátí 201 s tělem `id` = `nextId` a `nextId` zvýší (od 1000). |
| <a id="symbol-22d32ed3b3038467"></a>`SYMBOL-22d32ed3b3038467` · `524` | `main.@group:7.@test:2.@where:1`, predikát `where` | [případ `main.@group:7.@test:2`](#symbol-7dae6e7d7d65484f) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Jídlo bez `serverId`. |
| <a id="symbol-0bef4bebd426a4a4"></a>`SYMBOL-0bef4bebd426a4a4` · `552` | `main.@group:8.@test:1.@where:1`, predikát `where` | [případ `main.@group:8.@test:1`](#symbol-a927b58771e93b71) · `jidlo_obnova_po_409_2026_09_23_test.dart` | ID řádku je lokální ID vloženého jídla. |
| <a id="symbol-21b6776d2af05fad"></a>`SYMBOL-21b6776d2af05fad` · `570` | `main.@group:8.@test:2.@when:1`, `when` | [případ `main.@group:8.@test:2`](#symbol-fb4e13c47f87b874) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Zachytí `mockDio.post` s libovolnou cestou, daty a `options`. |
| <a id="symbol-9400eb061d4aee43"></a>`SYMBOL-9400eb061d4aee43` · `571–585` | `main.@group:8.@test:2.@thenAnswer:1`, `thenAnswer` s logikou | [případ `main.@group:8.@test:2`](#symbol-fb4e13c47f87b874) · `jidlo_obnova_po_409_2026_09_23_test.dart` | Vyhodí `DioException` typu `badResponse` se stavem 409 a tělem bez `is_active`. |
| <a id="symbol-352a359223bc7673"></a>`SYMBOL-352a359223bc7673` · `590` | `main.@group:8.@test:2.@where:1`, predikát `where` | [případ `main.@group:8.@test:2`](#symbol-fb4e13c47f87b874) · `jidlo_obnova_po_409_2026_09_23_test.dart` | ID řádku je lokální ID vloženého jídla. |
| <a id="symbol-b14f1ff36a039b85"></a>`SYMBOL-b14f1ff36a039b85` · `130` | `main.@group:2.@test:1.@map:1`, `map` | [případ `main.@group:2.@test:1`](#symbol-3a1c1c6612b81d57) · `meal_event_dao_server_id_2026_09_23_test.dart` | Vrátí `mealNameSnapshot` řádku z `getRecent`. |
| <a id="symbol-3794e5505386254c"></a>`SYMBOL-3794e5505386254c` · `133` | `main.@group:2.@test:1.@map:2`, `map` | [případ `main.@group:2.@test:1`](#symbol-3a1c1c6612b81d57) · `meal_event_dao_server_id_2026_09_23_test.dart` | Vrátí `mealNameSnapshot` řádku z `watchRecent`. |
| <a id="symbol-cd36eef10165ec9a"></a>`SYMBOL-cd36eef10165ec9a` · `139` | `main.@group:2.@test:1.@map:3`, `map` | [případ `main.@group:2.@test:1`](#symbol-3a1c1c6612b81d57) · `meal_event_dao_server_id_2026_09_23_test.dart` | Vrátí `mealNameSnapshot` řádku z `getByDateRange`. |
| <a id="symbol-b8799895033ae5a6"></a>`SYMBOL-b8799895033ae5a6` · `185` | `main.@group:4.@test:1.@map:1`, `map` | [případ `main.@group:4.@test:1`](#symbol-6fa92a17325f747f) · `meal_event_dao_server_id_2026_09_23_test.dart` | Vrátí `mealNameSnapshot` nesynchronizovaného řádku. |
| <a id="symbol-a14a96dc2458648c"></a>`SYMBOL-a14a96dc2458648c` · `65–78` | `main.stubSuggest.@when:1`, `when` | [helper `main.stubSuggest`](#symbol-b4d52ee2e616cf6c) · `bolus_no_dose_explains_test.dart` | Zachytí volání `api.suggest` s `any(named: …)` pro dvanáct pojmenovaných argumentů. |
| <a id="symbol-92bcde9941952091"></a>`SYMBOL-92bcde9941952091` · `78` | `main.stubSuggest.@thenAnswer:1`, `thenAnswer` | [helper `main.stubSuggest`](#symbol-b4d52ee2e616cf6c) · `bolus_no_dose_explains_test.dart` | Vrátí předanou odpověď `response`. |
| <a id="symbol-a29021af4fcc30f1"></a>`SYMBOL-a29021af4fcc30f1` · `125` | `main.pumpCard.@onConfirm:1`, argument `onConfirm:` | [helper `main.pumpCard`](#symbol-ecfb33e27bd217e7) · `bolus_no_dose_explains_test.dart` | Prázdný callback potvrzení karty. |
| <a id="symbol-3edc52c9856a2761"></a>`SYMBOL-3edc52c9856a2761` · `126` | `main.pumpCard.@onCancel:1`, argument `onCancel:` | [helper `main.pumpCard`](#symbol-ecfb33e27bd217e7) · `bolus_no_dose_explains_test.dart` | Prázdný callback zrušení karty. |
| <a id="symbol-fec31ca63e98be35"></a>`SYMBOL-fec31ca63e98be35` · `167` | `main.@testWidgets:1.@runAsync:1`, `tester.runAsync` | [případ `main.@testWidgets:1`](#symbol-f0a62be678cfd902) · `bolus_no_dose_explains_test.dart` | Zavolá `cubit.loadSuggestion` (`mealId` 1, porce 1, 60 g) mimo falešnou asynchronní zónu (komentář ř. 164–165). |
| <a id="symbol-07f39dfcf6fc7c01"></a>`SYMBOL-07f39dfcf6fc7c01` · `188` | `main.@testWidgets:2.@runAsync:1`, `tester.runAsync` | [případ `main.@testWidgets:2`](#symbol-79f3e7612cc1c4ee) · `bolus_no_dose_explains_test.dart` | Zavolá `cubit.loadSuggestion` (`mealId` 1, porce 1, 60 g) mimo falešnou asynchronní zónu. |
| <a id="symbol-5dc2909a0aa1e5a1"></a>`SYMBOL-5dc2909a0aa1e5a1` · `59–72` | `main.@setUp:1.@when:1`, `when` | [registrace `main.@setUp:1`](#symbol-5bdba21e5704540e) · `bolus_rescue_disclaimer_test.dart` | Zachytí volání `api.suggest` s `any(named: …)` pro dvanáct pojmenovaných argumentů. |
| <a id="symbol-2f6d6e65d8482889"></a>`SYMBOL-2f6d6e65d8482889` · `72–77` | `main.@setUp:1.@thenAnswer:1`, `thenAnswer` s logikou | [registrace `main.@setUp:1`](#symbol-5bdba21e5704540e) · `bolus_rescue_disclaimer_test.dart` | Uloží kopii pojmenovaných argumentů volání bez `currentCgmTimestamp` do `lastRequest` a vrátí `_suggestion()`. |
| <a id="symbol-4eebda6067ab58cb"></a>`SYMBOL-4eebda6067ab58cb` · `11` | `main.@test:2.@expect:1`, uzávěr pro `expect` | [případ `main.@test:2`](#symbol-4228f5609b4adfdd) · `carbs_scaler_test.dart` | Zavolá `scaleCarbsGramsForBolus(600, 1, 1)`, aby `expect` mohl ověřit výjimku. |
| <a id="symbol-106f6a77d629a813"></a>`SYMBOL-106f6a77d629a813` · `19` | `main.@test:3.@expect:1`, uzávěr pro `expect` | [případ `main.@test:3`](#symbol-11204360371fd2f3) · `carbs_scaler_test.dart` | Zavolá převod s hodnotou z cyklu; vznikne jednou pro tři hodnoty. |
| <a id="symbol-c79a3bbc463504c6"></a>`SYMBOL-c79a3bbc463504c6` · `87` | `main.cubitS.@when:1`, `when(...).thenReturn` | [helper `main.cubitS`](#symbol-62a50a4074b49476) · `historie_hledani_id_jidla_2026_09_28_test.dart` | Zachytí getter `api.dio`; navazující `thenReturn` vrátí `Dio` s adaptérem `_Hledani`. |
| <a id="symbol-31ed2109dbe44aeb"></a>`SYMBOL-31ed2109dbe44aeb` · `72` | `main.@group:1.@test:1.@map:1`, `map` | [případ `main.@group:1.@test:1`](#symbol-96d9ea08c9c20647) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Vrátí `localUuid` záznamu výskytu. |
| <a id="symbol-8931fee979c166e1"></a>`SYMBOL-8931fee979c166e1` · `74` | `main.@group:1.@test:1.@every:1`, predikát `every` | [případ `main.@group:1.@test:1`](#symbol-96d9ea08c9c20647) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Výskyt má `jenPodleNazvu`. |
| <a id="symbol-8bbbd1a49825a6af"></a>`SYMBOL-8bbbd1a49825a6af` · `96` | `main.@group:1.@test:2.@map:1`, `map` | [případ `main.@group:1.@test:2`](#symbol-4dea0901f6879d9c) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Vrátí `localUuid` záznamu výskytu. |
| <a id="symbol-fe14113ff846f01e"></a>`SYMBOL-fe14113ff846f01e` · `100` | `main.@group:1.@test:2.@every:1`, predikát `every` | [případ `main.@group:1.@test:2`](#symbol-4dea0901f6879d9c) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Výskyt má `jenPodleNazvu`. |
| <a id="symbol-83944d36f22071ce"></a>`SYMBOL-83944d36f22071ce` · `101` | `main.@group:1.@test:2.@where:1`, predikát `where` | [případ `main.@group:1.@test:2`](#symbol-4dea0901f6879d9c) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | `localUuid` výskytu je `vlastni`. |
| <a id="symbol-7fe3584c4b9b66bf"></a>`SYMBOL-7fe3584c4b9b66bf` · `145` | `main.@group:1.@test:4.@map:1`, `map` | [případ `main.@group:1.@test:4`](#symbol-1b6caca10ce9a0d8) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Vrátí `localUuid` záznamu výskytu. |
| <a id="symbol-a499873eb15ccf49"></a>`SYMBOL-a499873eb15ccf49` · `146` | `main.@group:1.@test:4.@any:1`, predikát `any` | [případ `main.@group:1.@test:4`](#symbol-1b6caca10ce9a0d8) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Výskyt má `jenPodleNazvu`. |
| <a id="symbol-b4219c1a31ce303f"></a>`SYMBOL-b4219c1a31ce303f` · `170` | `main.@group:1.@test:5.@map:1`, `map` | [případ `main.@group:1.@test:5`](#symbol-d6be5bed3d23b814) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Vrátí `localUuid` záznamu výskytu. |
| <a id="symbol-cc1b0ee240955aef"></a>`SYMBOL-cc1b0ee240955aef` · `240–253` | `main.@group:2.@setUp:1.@when:1`, `when` | [registrace `main.@group:2.@setUp:1`](#symbol-fd668c6c0619d8ab) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Zachytí volání `api.suggest` s `any(named: …)` pro dvanáct pojmenovaných argumentů. |
| <a id="symbol-cc49be4ce804a56b"></a>`SYMBOL-cc49be4ce804a56b` · `253–266` | `main.@group:2.@setUp:1.@thenAnswer:1`, `thenAnswer` s logikou | [registrace `main.@group:2.@setUp:1`](#symbol-fd668c6c0619d8ab) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Vrátí odpověď bez dávky: `suggestedDose` `null`, `confidence` `low`, `midiCount` 0, zpráva „Dávku zatím nespočítám.“, `missingInputs` `meal_history`, `primarySource` `none`, `generatedAt` teď a `expiresAt` za 5 min. |
| <a id="symbol-7cddde684c7da45d"></a>`SYMBOL-7cddde684c7da45d` · `287` | `main.@group:2.pumpCard.@runAsync:1`, `tester.runAsync` | [helper `main.@group:2.pumpCard`](#symbol-3d846629a7906386) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Zavolá `cubit.loadSuggestion` (`mealId`, porce 1, 60 g). |
| <a id="symbol-c49ec313431be8ac"></a>`SYMBOL-c49ec313431be8ac` · `300` | `main.@group:2.pumpCard.@onConfirm:1`, argument `onConfirm:` | [helper `main.@group:2.pumpCard`](#symbol-3d846629a7906386) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Prázdný callback potvrzení karty. |
| <a id="symbol-a2a7aab5be38b30d"></a>`SYMBOL-a2a7aab5be38b30d` · `301` | `main.@group:2.pumpCard.@onCancel:1`, argument `onCancel:` | [helper `main.@group:2.pumpCard`](#symbol-3d846629a7906386) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Prázdný callback zrušení karty. |
| <a id="symbol-5d9eb0c9b0e13b42"></a>`SYMBOL-5d9eb0c9b0e13b42` · `309` | `main.@group:2.pumpCard.@runAsync:2`, `tester.runAsync` | [helper `main.@group:2.pumpCard`](#symbol-3d846629a7906386) · `historie_jidla_podle_nazvu_f1_3_2026_10_07_test.dart` | Počká 50 ms reálného času, aby doběhla inline historie. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy a komentáře jako „dnes spadne → po opravě projde“, „nikdy“ nebo „právě jednou“ popisují záměr nebo historii autora testu; každý případ výše uvádí, co aserce skutečně porovnávají. Návrhy dávky (3,4 U) a odpovědi bez dávky jsou pevné odpovědi atrapy serveru; testy nedokládají výpočet dávky, jen co mobil s odpovědí udělá. Případy nad společným fixture dokládají shodu mobilu s fixture, ne správnost prahů N1 až N3.

Přiřazení všech 196 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky a lokální helpery mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování. Konstanty a proměnné modulů nemají v inventáři vlastní identitu; jsou popsané u svého modulu a do počtu identit se nezapočítávají. U tří lokálních funkcí leží dokumentační komentář těsně před rozsahem inventáře; je uveden zvlášť.

Četba neobsahovala běh Flutter testů, import aplikace do nástroje, zařízení, databázi mimo test ani HTTP. Společný fixture `backend/tests/fixtures/upozorneni_korekce_2026_10_02.json`, pomocníci `mobile/test/helpers/mock_user_settings_service.dart` a `mobile/test/helpers/mock_sync_service.dart`, produkční implementace, překlady a hodnoty importovaných konstant (`ApiConstants.mealsPath`) se zde nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
