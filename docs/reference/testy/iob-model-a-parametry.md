# Testy IOB: model, mobilní kalkulátor a DB parametry

**Vlastník oblasti:** vývoj / testy výpočtu aktivního inzulinu na serveru a v mobilu.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/utils/iob_calculator_test.dart` | `a6ba1833081d42be54e39e06a8e04079a9029a10384d8a5fd51d2c4479adb82b` | 175 |
| `backend/tests/test_iob_model.py` | `e41422846ec251567230ccabd46cb364f15a0b3e87e0b8c9d4aff7f08ad958d1` | 261 |
| `backend/tests/test_iob_parametry_db_2026_10_02.py` | `f12951ceef4323c99385d6fa4eeafc3dafa2733128e98201e4ba3028cec4888d` | 141 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Aktivní inzulin](../../medicina/iob.md) · [Mobilní IOB](../../technika/iob-mobil.md) · [Parametry IOB](../../technika/iob-parametry.md) · [Časová osa IOB](../../technika/iob-timeline.md) · [Výběr dávek v bolusové službě](../../technika/bolus-omezeni-iob.md) · [API IOB](../../api/operace/iob.md)

Tři testové moduly hlídají model aktivního inzulinu (IOB): tvar zbývajícího podílu dávky, výběr parametrů podle podtypu, shodu mobilního kalkulátoru se serverovým vzorcem, přiřazený IOB bolusové služby a uložení parametrů v databázi. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 54 evidovaných identit: 33 terminálních test cases, 13 vlastních pomocných definic, 6 registračních kořenů (dva serverové moduly jako celek, mobilní `main` a jeho tři skupiny) a 2 vnořené callbacky. Každá identita má níže vlastní kotvu a vlastní popis.

## Jednotky a vazba na výpočetní karty

Dávky a IOB jsou v jednotkách inzulinu U. DIA (doba působení) a vrchol jsou v minutách. Zbývající podíl dávky je bezrozměrný v intervalu 0 až 1. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost.

- [CALC-IOB](../../medicina/iob.md) — rovnice zbývajícího podílu, agregace a stará tabulka parametrů čistých serverových funkcí.
- [CALC-IOB-PARAMETRY](../../medicina/iob.md) — validace a efektivní sada parametrů podle podtypu a času; šablona nového účtu a zachované parametry migrovaného účtu.
- [CALC-IOB-OKNO](../../medicina/iob.md) — pětiminutová serverová časová osa a přepočet.
- [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md) — mobilní kalkulátor, jeho výchozí tabulka a cache parametrů.
- [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md) — celkový a přiřazený IOB z vlastních platných dávek.

Komentáře v testech uvádějí, z jakých hodnot očekávání vznikla. Jde o poznámky autora testu, ne o nový výpočet této reference. Výpočet IOB ani dávky tato stránka nemění ani nehodnotí.

## Modul 1: `iob_calculator_test.dart`

**Zdroj:** `mobile/test/utils/iob_calculator_test.dart`

Mobilní modul porovnává statický kalkulátor `IobCalculator` s očekáváními převzatými ze serverového vzorce. Všechny případy používají pevný místní čas `now` (9. 7. 2026 12:00) a dávky z helperu `_dose`; žádná databáze, síť ani zařízení. Volání nepředávají argument `parametry`, takže očekávání předpokládají výchozí stav kalkulátoru bez načtených uživatelských parametrů. Hodnoty IOB z `calculateIob` jsou podle reference zaokrouhlené na jedno desetinné místo před porovnáním s tolerancí ±0,05 U.

### Dohledatelné test cases

<a id="symbol-9a9683eaad624d1b"></a>
#### 1. NovoRapid 10 U po 120 min

**ID:** `SYMBOL-9a9683eaad624d1b` · **Callback:** `45–52` · **Původní název:** `10 U NovoRapid ve 120 min ≈ 4.1 U (biexp, NE lineárních 5.6)`

**Příprava:** Jedna dávka 10 U z helperu `_dose` s výchozím typem `rapid`, názvem `NovoRapid`, bez podtypu, 120 min před pevným `now`. Komentář testu uvádí serverový podíl 0,4105799… pro 120 min, DIA 300 min a vrchol 75 min, tedy 4,1058 U.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) s `now` vrací hodnotu `closeTo(4.1, 0.05)`, tj. 4,1 U ± 0,05 U.

**Meze:** Neověřuje lineární variantu (5,6 U je jen v názvu a komentáři). Neověřuje, kterou tabulku DIA/vrcholu produkční kalkulátor bez argumentu `parametry` použije; test předpokládá výchozí stav bez načtených parametrů. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-b7abdd052f2cf817"></a>
#### 2. Dávka v čase výpočtu

**ID:** `SYMBOL-b7abdd052f2cf817` · **Callback:** `54–57` · **Původní název:** `t=0 → plná dávka (10 U)`

**Příprava:** Jedna dávka 10 U NovoRapid s časem rovným `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(10.0, 0.05)`, tj. 10,0 U ± 0,05 U.

**Meze:** Jen stáří 0 min; záporné stáří řeší samostatný případ budoucí dávky ve skupině 3. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-f3f65ea08f9d6dbc"></a>
#### 3. NovoRapid 10 U po 60 min

**ID:** `SYMBOL-f3f65ea08f9d6dbc` · **Callback:** `59–64` · **Původní název:** `10 U NovoRapid v 60 min ≈ 7.6 U`

**Příprava:** Jedna dávka 10 U NovoRapid 60 min před `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(7.6, 0.05)`, tj. 7,6 U ± 0,05 U.

**Meze:** Jedna časová značka; průběh křivky mezi body neověřuje. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-ee1ee6ee0cb391d3"></a>
#### 4. NovoRapid na hranici DIA

**ID:** `SYMBOL-ee1ee6ee0cb391d3` · **Callback:** `66–71` · **Původní název:** `t = DIA (300 min NovoRapid) → 0`

**Příprava:** Jedna dávka 10 U NovoRapid přesně 300 min před `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací přesně `0.0` U (porovnání bez tolerance).

**Meze:** Neověřuje stáří těsně pod hranicí ani jinou DIA než 300 min. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-a7ba192aabc87050"></a>
#### 5. Surový podíl pro 120 min, DIA 300 a vrchol 75

**ID:** `SYMBOL-a7ba192aabc87050` · **Callback:** `87–92` · **Původní název:** `raw frakce insulinActivityFractionBiexp(120, 300, 75) = 0.4105799…`

**Příprava:** Bez dávek; přímé volání statické funkce s argumenty 120 min, 300 min a 75 min.

**Požadovaný assert contract:** [`insulinActivityFractionBiexp`](../mobile/iob-vypocet-parametry.md#symbol-5a8799cd9d5b36f2)`(120, 300, 75)` vrací bezrozměrný podíl `closeTo(0.4105799421480341, 0.000001)`.

**Meze:** Komentář nad testem mluví o toleranci ±0,0005, kód však používá ±0,000001; platí kód. Tvrzení komentáře o bitové shodě se serverem je historická poznámka autora testu, ne nový běh. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-797286788094f1b8"></a>
#### 6. Fiasp podle podtypu u dávky

**ID:** `SYMBOL-797286788094f1b8` · **Callback:** `96–107` · **Původní název:** `Fiasp per-dávka subtype: 10 U ve 120 min ≈ 2.4 U (dia 240/peak 55)`

**Příprava:** Dávka 10 U, název `Fiasp`, podtyp `fiasp`, 120 min před `now`. Komentář: serverový podíl pro 120 min, DIA 240 a vrchol 55 je ≈ 0,2394, tj. 2,394 U.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(2.4, 0.05)`, tj. 2,4 U ± 0,05 U.

**Meze:** Parametry Fiasp 240/55 min jsou jen v komentáři; test je kalkulátoru nepředává a spoléhá na jeho výchozí tabulku. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-a8f4ec6796fe910f"></a>
#### 7. Fiasp rozpoznaný z názvu

**ID:** `SYMBOL-a8f4ec6796fe910f` · **Callback:** `109–118` · **Původní název:** `Fiasp detekovaný z NÁZVU (bez per-dávka subtype) → stejné 2.4 U`

**Příprava:** Dávka 10 U s názvem `Fiasp`, bez podtypu u dávky, 120 min před `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(2.4, 0.05)` U, stejně jako při uloženém podtypu.

**Meze:** Jediný název; jiné varianty zápisu názvu ani další podtypy z názvu neověřuje. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-eb21565f7b5475f7"></a>
#### 8. Podtyp u dávky má přednost před názvem

**ID:** `SYMBOL-eb21565f7b5475f7` · **Callback:** `120–131` · **Původní název:** `per-dávka subtype (priorita 1) přebije název`

**Příprava:** Dávka 10 U s názvem `NovoRapid`, ale podtypem `fiasp`, 120 min před `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(2.4, 0.05)` U, tedy hodnotu Fiasp, ne NovoRapid (4,1 U).

**Meze:** Neověřuje kombinaci podtypu u dávky a mapy per. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-4c5858b99effca1f"></a>
#### 9. Mapa per bez podtypu u dávky

**ID:** `SYMBOL-4c5858b99effca1f` · **Callback:** `133–147` · **Původní název:** `pen mapa (priorita 2) když chybí per-dávka subtype`

**Příprava:** Dávka 10 U s názvem `MojePero`, bez podtypu, 120 min před `now`; argument `penSubtypes` je `{'MojePero': 'fiasp'}`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(2.4, 0.05)` U.

**Meze:** Neověřuje pořadí mapy per proti rozpoznání z názvu, protože název pera žádný podtyp nenese. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-1f77c1aafe4dd258"></a>
#### 10. Bazální, směsný inzulin a prostřik se nezapočítají

**ID:** `SYMBOL-1f77c1aafe4dd258` · **Callback:** `151–158` · **Původní název:** `long + mixed + prime se nepočítají → 0`

**Příprava:** Tři dávky po 10 U v čase `now`: typ `long` (název `Tresiba`), typ `mixed` (název `NovoMix`) a rychlý NovoRapid s `isPrime: true`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací přesně `0.0` U.

**Meze:** Jedna společná aserce: neodliší, která výluka by případně selhala. Smazané dávky netestuje, `_dose` vždy nastavuje `isDeleted: false`. Vazba: [CALC-IOB](../../medicina/iob.md), [CALC-IOB-MOBILE-PARAM-CACHE](../../technika/iob-mobil.md).

<a id="symbol-42560130b43028c7"></a>
#### 11. Budoucí dávka se nezapočítá

**ID:** `SYMBOL-42560130b43028c7` · **Callback:** `160–165` · **Původní název:** `budoucí dávka se nepočítá → 0`

**Příprava:** Jedna dávka 10 U NovoRapid 30 min po `now`.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací přesně `0.0` U.

**Meze:** Jediný budoucí posun 30 min. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-51c831bea78f9ec2"></a>
#### 12. Součet aktuální dávky a dávky na hranici DIA

**ID:** `SYMBOL-51c831bea78f9ec2` · **Callback:** `167–173` · **Původní název:** `více dávek se sčítá (10 U teď + 10 U na hraně DIA)`

**Příprava:** Dvě dávky po 10 U NovoRapid: v čase `now` a 300 min před ním.

**Požadovaný assert contract:** [`calculateIob`](../mobile/iob-vypocet-parametry.md#symbol-019866445ed3b12a) vrací `closeTo(10.0, 0.05)` U.

**Meze:** Druhá dávka přispívá 0 U, takže případ nedokládá sčítání dvou nenulových příspěvků ani pořadí zaokrouhlení. Vazba: [CALC-IOB](../../medicina/iob.md).

### Vlastní pomocné definice a lifecycle

<a id="symbol-64db553533c48694"></a>
#### `_dose`

**ID:** `SYMBOL-64db553533c48694` · **Umístění:** `5–39` · **Role:** pomocná definice

Vytvoří syntetický řádek `InsulinDoseRow` pro kalkulátor. Vstupy: povinné `amount` (U) a `timestamp`, volitelné `insulinType` (výchozí `rapid`), `insulinName` (výchozí `NovoRapid`), `insulinSubtype` a `isPrime` (výchozí `false`). Výstup má pevné `localId` 1, `userId` 1, zdroj `manual`, stav synchronizace `synced`, `isDeleted: false` a časy vzniku v roce 2020 UTC. Lokální UUID a idempotenční klíč skládá z mikrosekund času, množství a názvu. Nemá vedlejší účinky ani databázi. Používá ho 11 z 12 případů modulu; případ surového podílu (`main.@group:1.@test:5`) dávky nevytváří. Rozsah registru začíná dokumentačním komentářem souboru na řádku 5; samotná funkce je na řádcích 12–39.

<a id="symbol-900aa557de36ce8d"></a>
#### `main`

**ID:** `SYMBOL-900aa557de36ce8d` · **Umístění:** `41–175` · **Role:** registrační kořen

Lokální `void main()`. Nastaví pevné místní `now = DateTime(2026, 7, 9, 12, 0, 0)` a registruje tři skupiny. Nemá `setUp`, `tearDown` ani volání `nastavParametry`; žádný případ tedy výslovně nenastavuje ani neresetuje parametry kalkulátoru. Volajícím je testovací framework; registrace není výsledek testu.

<a id="symbol-d9b83cf521c11432"></a>
#### `main.@group:1`

**ID:** `SYMBOL-d9b83cf521c11432` · **Umístění:** `44–93` · **Role:** registrační kořen

Registruje skupinu „IobCalculator biexponenciální (server parita)“ s pěti případy: hodnoty pro NovoRapid v 0, 60, 120 a 300 min a surový podíl.

<a id="symbol-65a598fe3c6745e4"></a>
#### `main.@group:2`

**ID:** `SYMBOL-65a598fe3c6745e4` · **Umístění:** `95–148` · **Role:** registrační kořen

Registruje skupinu „IobCalculator subtypy (server parita DIA/peak + priorita výběru)“ se čtyřmi případy Fiasp: podtyp u dávky, název, přednost podtypu a mapa per.

<a id="symbol-a202d5bc402b8167"></a>
#### `main.@group:3`

**ID:** `SYMBOL-a202d5bc402b8167` · **Umístění:** `150–174` · **Role:** registrační kořen

Registruje skupinu „IobCalculator vyloučení (long/mixed/prime/budoucí)“ se třemi případy výluk a součtu.

## Modul 2: `test_iob_model.py`

**Zdroj:** `backend/tests/test_iob_model.py`

Serverový modul pokrývá čisté matematické jádro `services/iob_service.py` a sjednocení přiřazeného IOB v bolusové službě. Prvních třináct případů volá čisté funkce bez stavu. Poslední tři jsou asynchronní a nahrazují databázi třídou `_FakeDb`, která vrací připravené výsledky v pořadí volání. Obsah SQL dotazů proto tyto případy nedokládají.

### Dohledatelné test cases

<a id="symbol-d9cdd5199935b4cf"></a>
#### 1. Celá dávka ve stáří 0 a v záporném stáří

**ID:** `SYMBOL-d9cdd5199935b4cf` · **Funkce:** `32–35` · **Původní název:** `test_biexp_full_dose_at_t0`

**Příprava:** Přímá volání podílu s DIA 300 min a vrcholem 75 min.

**Požadovaný assert contract:** [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb)`(0, 300, 75) == 1.0` a `(-10, 300, 75) == 1.0`, přesná rovnost bezrozměrného podílu.

**Meze:** Záporné stáří ověřuje jen čistou funkci; vynechání budoucí dávky v agregátoru tento test neověřuje. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-fd25b838ce8cf188"></a>
#### 2. Nulový podíl od DIA dál

**ID:** `SYMBOL-fd25b838ce8cf188` · **Funkce:** `38–42` · **Původní název:** `test_biexp_zero_after_dia`

**Příprava:** Stáří 300 a 360 min při DIA 300/vrcholu 75 min; stáří 240 min při DIA 240/vrcholu 55 min.

**Požadovaný assert contract:** [`_iob_fraction_biexp`](../backend/iob-timeline.md#symbol-fccde6af6cf45ddb) vrací ve všech třech voláních přesně `0.0`.

**Meze:** Neověřuje stáří těsně pod DIA. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-0e3cd517b5229a19"></a>
#### 3. Podíl v čase neroste

**ID:** `SYMBOL-0e3cd517b5229a19` · **Funkce:** `45–48` · **Původní název:** `test_biexp_monotonically_non_increasing`

**Příprava:** Hodnoty pro stáří 0 až 300 min po 15 min, DIA 300 a vrchol 75 min.

**Požadovaný assert contract:** Každá hodnota je větší nebo rovna následující (`vals[i] >= vals[i + 1]`).

**Meze:** Jen jedna dvojice parametrů a mřížka 15 min. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-3131b7226f727af0"></a>
#### 4. Podíl zůstává v intervalu 0 až 1

**ID:** `SYMBOL-3131b7226f727af0` · **Funkce:** `51–55` · **Původní název:** `test_biexp_always_within_unit_interval`

**Příprava:** Stáří od −30 do 355 min po 5 min (`range(-30, 360, 5)`), DIA 300 a vrchol 75 min.

**Požadovaný assert contract:** Pro každé stáří platí `0.0 <= f <= 1.0`.

**Meze:** Jen jedna dvojice parametrů; okraj vrcholu rovného polovině DIA netestuje. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-44b5c3dfb410a8af"></a>
#### 5. Golden podíly NovoRapid

**ID:** `SYMBOL-44b5c3dfb410a8af` · **Funkce:** `58–63` · **Původní název:** `test_biexp_known_values_novorapid`

**Příprava:** DIA 300 min a vrchol 75 min; stáří 60, 120, 150 a 240 min.

**Požadovaný assert contract:** Bezrozměrné podíly 0,764006; 0,410580; 0,268113 a 0,032925, každý s `pytest.approx(..., abs=1e-5)`.

**Meze:** Docstring uvádí, že hodnoty pocházejí z přímého výpočtu vzorce; nezávislý zdroj hodnot test neuvádí. Golden hodnota dokládá očekávání programu, ne medicínskou správnost. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-3a6d76e0327a2841"></a>
#### 6. Golden podíly Fiasp

**ID:** `SYMBOL-3a6d76e0327a2841` · **Funkce:** `66–69` · **Původní název:** `test_biexp_known_values_fiasp`

**Příprava:** DIA 240 min a vrchol 55 min; stáří 55 a 120 min.

**Požadovaný assert contract:** Bezrozměrné podíly 0,683895 a 0,239350 s `abs=1e-5`.

**Meze:** Dva body; další podtypy nemají vlastní golden body. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-28f75dd0d70b8775"></a>
#### 7. Fiasp má ve 120 min menší podíl než NovoRapid

**ID:** `SYMBOL-28f75dd0d70b8775` · **Funkce:** `72–75` · **Původní název:** `test_fiasp_decays_faster_than_novorapid`

**Příprava:** Stáří 120 min; Fiasp 240/55 min proti NovoRapid 300/75 min.

**Požadovaný assert contract:** `_iob_fraction_biexp(120, 240, 55) < _iob_fraction_biexp(120, 300, 75)`.

**Meze:** Jedno stáří; slovo „Klinicky“ v docstringu je poznámka autora testu, ne klinický důkaz. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-9ac2d2febf3aa1ed"></a>
#### 8. Starší lineární podíl

**ID:** `SYMBOL-9ac2d2febf3aa1ed` · **Funkce:** `82–86` · **Původní název:** `test_linear_fraction`

**Příprava:** DIA 300 min; stáří 0, 150, 300 a 360 min.

**Požadovaný assert contract:** [`_iob_fraction_linear`](../backend/iob-timeline.md#symbol-667f2865f1733862) vrací `1.0`, `pytest.approx(0.5)`, `0.0` a `0.0`.

**Meze:** Lineární větev je podle karty IOB jen zachovaná kompatibilita; test neříká, kdy se používá. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-ea827cab9dee015d"></a>
#### 9. Parametry Fiasp ve staré tabulce

**ID:** `SYMBOL-ea827cab9dee015d` · **Funkce:** `93–96` · **Původní název:** `test_subtype_params_fiasp`

**Příprava:** Volání se řetězcem `fiasp`.

**Požadovaný assert contract:** [`_get_iob_params_for_subtype`](../backend/iob-timeline.md#symbol-77d371e6178d9eb2) vrací `dia == 240` a `peak == 55` (minuty).

**Meze:** Jde o tabulku čisté serverové funkce, ne o šablonu nového účtu (ta má podle karty IOB 360/55 min). Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-8ac546177bbabba7"></a>
#### 10. Podtyp bez ohledu na velikost písmen

**ID:** `SYMBOL-8ac546177bbabba7` · **Funkce:** `99–100` · **Původní název:** `test_subtype_params_case_insensitive`

**Příprava:** Volání s `FIASP` a s `fiasp`.

**Požadovaný assert contract:** Oba výsledky jsou si rovny.

**Meze:** Neověřuje mezery ani jiné podtypy. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-1c67ba44ca5247f9"></a>
#### 11. Neznámý podtyp dostane výchozí parametry

**ID:** `SYMBOL-1c67ba44ca5247f9` · **Funkce:** `103–108` · **Původní název:** `test_subtype_params_unknown_falls_back_to_default`

**Příprava:** Volání s neexistujícím podtypem `xyz_neexistuje`.

**Požadovaný assert contract:** Výsledek má `dia == 300` a `peak == 75` (minuty).

**Meze:** Docstring nazývá výchozí hodnotu konzervativní; to je výklad autora testu, ne doložené klinické hodnocení. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-1b228f932a9cadba"></a>
#### 12. Chybějící podtyp dostane výchozí parametry

**ID:** `SYMBOL-1b228f932a9cadba` · **Funkce:** `111–113` · **Původní název:** `test_subtype_params_none_falls_back_to_default`

**Příprava:** Volání s `None`.

**Požadovaný assert contract:** Výsledek má `dia == 300` a `peak == 75` (minuty).

**Meze:** Neověřuje prázdný řetězec. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-3cbf8bc6086b9cf1"></a>
#### 13. Čtyři řádky staré tabulky podtypů

**ID:** `SYMBOL-3cbf8bc6086b9cf1` · **Funkce:** `116–121` · **Původní název:** `test_subtype_params_table_documented_values`

**Příprava:** Přímé čtení konstanty `INSULIN_SUBTYPE_PARAMS`.

**Požadovaný assert contract:** `fiasp` = 240/55, `novorapid` = 300/75, `humalog` = 270/65, `apidra` = 255/60 (DIA/vrchol v minutách), jako přesné slovníky.

**Meze:** Lyumjev ani „jiný rychlý“ test nekontroluje. Hodnoty odpovídají sloupci zachovaných parametrů v tabulce karty IOB; uživatelské nastavení ani šablonu nového účtu netestuje. Vazba: [CALC-IOB](../../medicina/iob.md).

<a id="symbol-ada1078d39b806aa"></a>
#### 14. Přiřazený IOB respektuje podtyp

**ID:** `SYMBOL-ada1078d39b806aa` · **Funkce:** `198–226` · **Původní název:** `test_matched_iob_respects_insulin_subtype_fiasp_vs_novorapid`

**Příprava:** Dvě sady dávek navázaných na jídlo z `_linked_dose`: 4,0 U před 60 min a 4,0 U před 120 min, jednou s podtypem `novorapid`, jednou `fiasp`. Každá sada má vlastní `_matched_db`. `now` je skutečný aktuální čas UTC.

**Požadovaný assert contract:** [`_compute_matched_iob`](../backend/bolus-omezeni-iob.md#symbol-5b5a43c5d1311e9a) vrací pro NovoRapid `approx(4.70, abs=0.02)` U a pro Fiasp `approx(3.53, abs=0.02)` U. Navíc je hodnota Fiasp menší než NovoRapid a obě jsou menší než 5,5 U.

**Meze:** Tolerance podle komentáře kryje rozdíl mezi `now` testu a `now` služby. Fake DB ignoruje dotaz, filtry účtu, času a příznaků tedy neověřuje. Uživatelské parametry IOB test nenastavuje. Komentář říká, že přiřazený IOB do doporučené dávky nevstupuje; test to sám neověřuje. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md), [CALC-IOB](../../medicina/iob.md).

<a id="symbol-5103c444bb667b80"></a>
#### 15. Bez navázaných dávek jen jeden dotaz

**ID:** `SYMBOL-5103c444bb667b80` · **Funkce:** `229–233` · **Původní název:** `test_matched_iob_zero_when_no_linked_doses`

**Příprava:** `_FakeDb` s jediným výsledkem `scalar=0` (existenční dotaz).

**Požadovaný assert contract:** [`_compute_matched_iob`](../backend/bolus-omezeni-iob.md#symbol-5b5a43c5d1311e9a) vrací `0.0` U a `db.remaining == 0`, tj. spotřeboval právě jeden připravený výsledek.

**Meze:** Neověřuje obsah dotazu ani kontextové proměnné služby. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md).

<a id="symbol-e21c4f486b9b4496"></a>
#### 16. Přiřazený IOB nepřevýší celkový

**ID:** `SYMBOL-e21c4f486b9b4496` · **Funkce:** `236–261` · **Původní název:** `test_matched_iob_never_exceeds_current_iob`

**Příprava:** Dvě navázané dávky Fiasp 4,0 U před 60 a 120 min a jedna nenavázaná 2,0 U před 30 min (`meal_event_id = None`). Celkový IOB počítá `_compute_server_iob` nad fake DB se všemi třemi řádky a prázdnými podtypy per; přiřazený IOB počítá `_compute_matched_iob` jen nad navázanými.

**Požadovaný assert contract:** `matched <= current`, `round(current - matched, 2) > 0` a `0.0 < current - matched < 2.0` U ([`_compute_server_iob`](../backend/bolus-omezeni-iob.md#symbol-ba6f4d0e92e859b8), [`_compute_matched_iob`](../backend/bolus-omezeni-iob.md#symbol-5b5a43c5d1311e9a)).

**Meze:** Fake DB vrací řádky bez ohledu na dotaz: test nedokládá, že produkční dotaz celkového IOB nenavázanou dávku skutečně vybere. Ověřuje vztah dvou výsledků nad připravenými řádky. Vazba: [CALC-IOB-SERVER-SELECTION](../../technika/bolus-omezeni-iob.md), [CALC-IOB](../../medicina/iob.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-test-iob-model"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_iob_model.py` · **Umístění:** `1–261` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Docstring popisuje záchrannou síť čistého jádra `services/iob_service.py` a od 2026-08 i sjednocení přiřazeného IOB v `services.bolus_calculator_service`. Importuje `INSULIN_SUBTYPE_PARAMS`, `_get_iob_params_for_subtype`, `_iob_fraction_biexp`, `_iob_fraction_linear` a uprostřed souboru modul bolusové služby. Nemá `pytestmark`; docstring doporučuje spouštět s `--noconftest`, protože testy nepotřebují DB ani fixture aplikace. Je to projektový pokyn, ne zde provedený běh.

<a id="symbol-2d6563eb6d36eedd"></a>
#### `_FakeResult`

**ID:** `SYMBOL-2d6563eb6d36eedd` · **Umístění:** `144–157` · **Role:** pomocná definice

Náhrada výsledku `db.execute()`. Drží tři připravené odpovědi: skalár, seznam pro `scalars().all()` a řádky pro iteraci. Nemá vlastní logiku dotazu. Používají ji `_matched_db` a případy přiřazeného IOB.

<a id="symbol-423b8a23756dc6e1"></a>
#### `_FakeResult.__init__`

**ID:** `SYMBOL-423b8a23756dc6e1` · **Umístění:** `145–148` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-2d6563eb6d36eedd)

Vstupy jen jako klíčová slova: `scalar=None`, `scalars_all=()`, `rows=()`. Uloží je beze změny do soukromých atributů. Bez návratové hodnoty a bez jiných účinků.

<a id="symbol-e6f4667f4eee22c3"></a>
#### `_FakeResult.scalar`

**ID:** `SYMBOL-e6f4667f4eee22c3` · **Umístění:** `150–151` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-2d6563eb6d36eedd)

Bez argumentů vrátí uložený skalár. Používá se pro existenční dotaz s počtem navázaných dávek.

<a id="symbol-30ae7cf4315bc41a"></a>
#### `_FakeResult.scalars`

**ID:** `SYMBOL-30ae7cf4315bc41a` · **Umístění:** `153–154` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-2d6563eb6d36eedd)

Bez argumentů vrátí `SimpleNamespace` s atributem `all`. Ten je vnořený callback, který vrací seznam uložených řádků. Napodobuje řetězec `result.scalars().all()`.

<a id="symbol-860b1a60d9372b22"></a>
#### `_FakeResult.__iter__`

**ID:** `SYMBOL-860b1a60d9372b22` · **Umístění:** `156–157` · **Role:** pomocná definice · **Vlastník:** [`_FakeResult`](#symbol-2d6563eb6d36eedd)

Vrátí iterátor nad uloženými řádky. Používá se pro dotaz na podtypy per, v testech vždy prázdný.

<a id="symbol-528fc8fe2ac15070"></a>
#### `_FakeDb`

**ID:** `SYMBOL-528fc8fe2ac15070` · **Umístění:** `160–172` · **Role:** pomocná definice

Náhrada asynchronní DB session: vrací připravené výsledky v pořadí volání `execute`. Dotazy ani parametry nečte, proto test nedokládá obsah SQL. Používají ji všechny tři případy přiřazeného IOB, přímo nebo přes `_matched_db`.

<a id="symbol-57534525553bb48b"></a>
#### `_FakeDb.__init__`

**ID:** `SYMBOL-57534525553bb48b` · **Umístění:** `163–164` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-528fc8fe2ac15070)

Vstup: posloupnost výsledků. Uloží její kopii jako seznam. Bez dalších účinků.

<a id="symbol-13059726cadc041b"></a>
#### `_FakeDb.execute`

**ID:** `SYMBOL-13059726cadc041b` · **Umístění:** `166–168` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-528fc8fe2ac15070)

Asynchronní metoda s libovolnými argumenty, které ignoruje. Aserce selže se zprávou „service provedl více dotazů, než test připravil“, pokud fronta je prázdná. Jinak odebere a vrátí první výsledek. Mění vnitřní frontu.

<a id="symbol-4a0de5ea7dde53ec"></a>
#### `_FakeDb.remaining`

**ID:** `SYMBOL-4a0de5ea7dde53ec` · **Umístění:** `171–172` · **Role:** pomocná definice · **Vlastník:** [`_FakeDb`](#symbol-528fc8fe2ac15070)

Vlastnost (`@property` na řádku 170) vracející počet dosud nespotřebovaných výsledků. Případ bez navázaných dávek ji používá ke kontrole počtu dotazů.

<a id="symbol-392ac506d4dcbe41"></a>
#### `_linked_dose`

**ID:** `SYMBOL-392ac506d4dcbe41` · **Umístění:** `175–186` · **Role:** pomocná definice

Vstupy `amount` (U), `minutes_ago` (min), `subtype` a klíčové `now`. Vrátí `SimpleNamespace` dávky navázané na jídlo: čas `now − minutes_ago`, typ `rapid`, název `pero`, zadaný podtyp, `meal_event_id = 1`, `is_deleted` a `is_prime` false. Bez účinků. Používají ho dva případy přiřazeného IOB ([respektuje podtyp](#symbol-ada1078d39b806aa) a [nepřevýší celkový](#symbol-e21c4f486b9b4496)); druhý z nich jednomu výsledku přepíše `meal_event_id` na `None`. Případ bez navázaných dávek ho nepoužívá.

<a id="symbol-00816ab37fab44e7"></a>
#### `_matched_db`

**ID:** `SYMBOL-00816ab37fab44e7` · **Umístění:** `189–195` · **Role:** pomocná definice

Vstup: seznam dávek. Vrátí `_FakeDb` se třemi výsledky v pořadí: existenční skalár s počtem dávek, samotné dávky a prázdné řádky podtypů per. Pořadí odpovídá očekávání autora testu o dotazech `_compute_matched_iob`; produkční pořadí se zde nově nečetlo. Používají ho případy [respektuje podtyp](#symbol-ada1078d39b806aa) a [nepřevýší celkový](#symbol-e21c4f486b9b4496).

## Modul 3: `test_iob_parametry_db_2026_10_02.py`

**Zdroj:** `backend/tests/test_iob_parametry_db_2026_10_02.py`

Serverový modul je označen `pytest.mark.db` a pracuje se skutečnou testovací PostgreSQL databází a HTTP klientem z fixture `conftest.py` (`db`, `client`, `test_user`, `auth_headers`). Fixture se v tomto balíku nečetly, protože `backend/tests/conftest.py` patří do odloženého kolizního modulu. Případy ověřují efektivní parametry migrovaného a nově registrovaného účtu, API nastavení a neměnnost starších bodů časové osy po změně.

### Dohledatelné test cases

<a id="symbol-2ca729d7aaf6abaa"></a>
#### 1. Migrovaný testovací účet má zachované parametry

**ID:** `SYMBOL-2ca729d7aaf6abaa` · **Funkce:** `38–42` · **Původní název:** `test_migrovany_test_user_ma_dnesni_hodnoty_2026_10_02`

**Příprava:** Fixture `db` a `test_user` z `conftest.py`; podle docstringu modulu má `test_user` řádky s původem migrace.

**Požadovaný assert contract:** [`efektivni_iob_parametry`](../backend/iob-parametry.md#symbol-28dd69ba15056bba) vrací `bez_nastaveni is False`, `aktualni() == ip.PARAMETRY_PRED_B7` a `max_dia() == 300` min.

**Meze:** Hodnoty konstanty `PARAMETRY_PRED_B7` se zde nečetly; fixture `conftest.py` je mimo tento balík. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-805fe5dfab7cde3e"></a>
#### 2. Registrace zkopíruje šablonu v1

**ID:** `SYMBOL-805fe5dfab7cde3e` · **Funkce:** `45–62` · **Původní název:** `test_registrace_zkopiruje_sablonu_v1_2026_10_02`

**Příprava:** `monkeypatch` zapne `enable_registration`. Registrace přes `AuthService(db).register` se syntetickým e-mailem v testovací doméně, testovacím heslem (hodnota se zde neopisuje), zónou `Europe/Prague` a jazykem `cs`.

**Požadovaný assert contract:** Množina podtypů nových řádků `UserIobSetting` je rovna `ip.SUBTYPY`, všechny mají `source == "vychozi_v1"` a efektivní parametry mají `aktualni() == ip.SABLONA_V1`.

**Meze:** Hodnoty `SUBTYPY` a `SABLONA_V1` se zde nečetly; karta IOB uvádí šablonu nového účtu. Neověřuje e-mail, ověření účtu ani jiné části registrace. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-12b70e9bb954e745"></a>
#### 3. Čtení nastavení bez přihlášení

**ID:** `SYMBOL-12b70e9bb954e745` · **Funkce:** `65–67` · **Původní název:** `test_get_nastaveni_bez_prihlaseni_401_2026_10_02`

**Příprava:** Fixture `client` bez autorizační hlavičky.

**Požadovaný assert contract:** `GET /api/v1/iob/nastaveni` vrací stavový kód 401.

**Meze:** Neověřuje tělo chyby ani PUT bez přihlášení. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-b5b8c68216e131d0"></a>
#### 4. Čtení, odmítnutí, uložení a varování nastavení

**ID:** `SYMBOL-b5b8c68216e131d0` · **Funkce:** `70–101` · **Původní název:** `test_get_a_put_nastaveni_2026_10_02`

**Příprava:** Fixture `client` a `auth_headers`. Čtyři požadavky na `/api/v1/iob/nastaveni`: GET, PUT Fiasp DIA 200 min, PUT Fiasp 360/55 min s předvolbou `vlastni` a PUT Fiasp 240/55 min.

**Požadovaný assert contract:** GET 200: `parametry.fiasp` = `{"dia_min": 240, "peak_min": 55}` a všechny `polozky` mají předvolbu `prevzato`. PUT DIA 200 min: 422 a `error.chyby[0].kod == "dia_mimo_meze"`. PUT 360/55 min: 200, Fiasp 360/55, NovoRapid zůstává 300/75 min, `verze` se změní, historie Fiasp má 2 záznamy a druhý má vyplněné `odvolano` (ne `None`). PUT 240/55 min: 200 a kódy varování jsou přesně `["dia_pod_5h"]`.

**Meze:** Komentář v testu vysvětluje obal `error` globálním handlerem; handler se zde nečetl. Neověřuje meze vrcholu ani další podtypy. Vazba: [CALC-IOB-PARAMETRY](../../medicina/iob.md).

<a id="symbol-037863078e3ddc43"></a>
#### 5. Změna nastavení nepřepíše starší body časové osy

**ID:** `SYMBOL-037863078e3ddc43` · **Funkce:** `104–141` · **Původní název:** `test_zmena_nezmeni_starsi_iob_timeline_2026_10_02`

**Příprava:** Řádky nastavení `test_user` se posunou o den zpět (komentář: napodobení pořadí po migraci 0101). `_davka` zapíše 4,0 U Fiasp před 3 h. Časová osa se přepočítá od 5 min před dávkou do `ted`. Potom se uloží Fiasp 360/55 min s účinností 30 min před `ted` a osa se přepočítá znovu.

**Požadovaný assert contract:** Bod nejbližší ke stáří 120 min se před změnou rovná [`calculate_iob_at_time`](../backend/iob-timeline.md#symbol-8937213e238ad80f)`([davka], t)[0]`. Po změně mají všechny body před okamžikem změny stejnou hodnotu jako předtím. Existuje aspoň jeden pozdější bod s IOB větším než 0 U a každý takový bod je větší než předchozí hodnota nebo 0 ([`recalculate_iob_timeline`](../backend/iob-timeline.md#symbol-35423e7dc37dcbea), [`uloz_nastaveni`](../backend/iob-parametry.md#symbol-3b8afeafdb7a6391)).

**Meze:** Jen jedna dávka a jedna změna. Komentář v testu tvrdí, že produkční pořadí migrace stav z fixture vylučuje; to se zde neověřovalo. Kotvu 72 h zmíněnou v docstringu test samostatně nevyvolává. Vazba: [CALC-IOB-OKNO](../../medicina/iob.md), [CALC-IOB-PARAMETRY](../../medicina/iob.md), [CALC-IOB](../../medicina/iob.md).

### Vlastní pomocné definice a lifecycle

<a id="pymodule-test-iob-parametry-db-2026-10-02"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_iob_parametry_db_2026_10_02.py` · **Umístění:** `1–141` · **Role:** registrační kořen

Pytest modul jako kořen sběru s `pytestmark = pytest.mark.db`. Docstring: testy potřebují skutečnou testovací PostgreSQL databázi a fixture `db` a `client` z `conftest.py`; podle něj lokálně v nočním běhu nejdou a spouští je server při nasazení (brána G5). Čisté testy téhož tématu jsou v `test_iob_parametry_2026_10_02.py`. Tvrzení o tom, kde testy běží, je projektový popis, ne zde doložený běh.

<a id="symbol-9e7382895c888d14"></a>
#### `_davka`

**ID:** `SYMBOL-9e7382895c888d14` · **Umístění:** `27–35` · **Role:** pomocná definice

Vstupy `db`, `uid`, `kdy`, volitelně `jednotek=4.0` (U) a `subtyp="fiasp"`. Vytvoří `InsulinDose` typu `rapid`, název `Fiasp`, zdroj `novopen6` a náhodný UUID idempotenční klíč. Přidá ho do session a provede `flush` bez commitu. Vrátí vytvořenou dávku. Účinek: zápis do testovací DB transakce. Používá ho případ časové osy.

## Dohledatelnost vnořených callbacků

Vnořené callbacky nejsou samostatné test cases. Každý má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-3ad8f3dd64194fb0"></a>`SYMBOL-3ad8f3dd64194fb0` · 154 | `_FakeResult.scalars.lambda#1`, `scalars().all()` | [helper `_FakeResult.scalars`](#symbol-30ae7cf4315bc41a) | Bez argumentů vrátí nový seznam ze zachycených řádků `_scalars_all`; každé volání dává novou kopii. Vlastní rozhodování nemá. |
| <a id="symbol-8653f09251be3184"></a>`SYMBOL-8653f09251be3184` · 127 | `test_zmena_nezmeni_starsi_iob_timeline_2026_10_02.lambda#1`, klíč `min(pred, key=…)` | [případ `test_zmena_nezmeni_starsi_iob_timeline_2026_10_02`](#symbol-037863078e3ddc43) | Pro časovou značku bodu osy vrátí absolutní rozdíl v sekundách od cíle „dávka + 120 min“. `min` tak vybere nejbližší existující bod osy jako kontrolní čas. |

## Rozsah důkazu

Testový název není širší než jeho aserce. Názvy jako „server parita“ popisují záměr autora testu; mobilní modul server nevolá a porovnává jen s pevnými čísly. Komentáře o dřívějším ověření na serveru jsou historické poznámky, ne výsledek této reference.

Přiřazení všech 54 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh Flutter ani pytest testů, import aplikace do nástroje, databázi, HTTP klienta, fixture `conftest.py` ani zařízení. Produkční implementace kalkulátoru, služeb a routeru i hodnoty importovaných konstant (`PARAMETRY_PRED_B7`, `SABLONA_V1`, `SUBTYPY`) se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
