# Testy dávky: golden sada bolusové kalkulačky

**Vlastník oblasti:** vývoj / testy serverové kalkulačky dávky.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 12. listopadu 2026, revize `472c9978d`. Nejde o verzi APK, nasazení, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `backend/tests/test_bolus_golden.py` | `844829e250bac08a9dd184cf9662a0f429b8d47af9f6b967419080ed580deb41` | 3476 |

[Reference](../README.md) · [Testování](../../vyvoj/testovani.md) · [Návrh dávky a potvrzení](../../medicina/davka.md) · [ISF, ICR a TDD](../../medicina/isf.md) · [Porce a historie dávky](../../medicina/porce-a-historie-davky.md) · [Pořadí omezení](../../technika/bolus-omezeni-iob.md) · [Pomocné výpočty](../../technika/bolus-pomocne.md) · [Potvrzení](../../technika/bolus-potvrzeni-korekce.md) · [HTTP rozhraní](../../technika/bolus-router.md)

Modul `test_bolus_golden.py` je golden sada serverové kalkulačky dávky: ochranná pravidla, čerstvost CGM, autorita IOB, výběr ISF a ICR, celý návrh `suggest_dose`, potvrzení `confirm_suggestion`, meze schématu API, převod porce s pojistkou G12 a české chybové hlášky. Reference vychází z ruční četby současného zdroje. **Tato testová sada zde nebyla spuštěna.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souboru je 199 evidovaných identit: 161 terminálních test cases, 31 vlastních pomocných definic (fixture, náhrady DB a stavební kameny dat), 1 registrační kořen (modul jako celek) a 6 vnořených callbacků. Každá identita má níže vlastní kotvu a vlastní popis. Tři novější symboly mimo zmrazenou evidenci jsou popsány samostatně a do počtů se nezapočítávají.

## Jednotky a vazba na výpočetní karty

Dávky, IOB a strop jsou v jednotkách inzulinu U. Glykémie je v mmol/l, ISF v mmol/l na U, ICR v g na U, sacharidy v g, TDD v U za den, čas v minutách. Násobitel porce je bezrozměrný. Golden hodnota testu dokládá, co program podle testu očekává, nikoli medicínskou správnost ani klinickou vhodnost. Výpočet dávky tato stránka nemění ani nehodnotí.

- [CALC-DAVKA](../../medicina/davka.md) — pořadí návrhu k jídlu, vstupy a meze API, blok hypa a směsného inzulinu.
- [CALC-KOREKCE-SLOZKA](../../medicina/davka.md) — korekční složka, čerstvost CGM a trend.
- [CALC-IOB-AUTORITA](../../medicina/davka.md) — odhad neviděného inzulinu a nejistá autorita IOB.
- [CALC-DAVKA-GUARDY](../../medicina/davka.md) — ochranná pravidla G4, G1, G2, G5, absolutní strop a vrstvení.
- [CALC-POTVRZENI](../../medicina/davka.md) — potvrzení návrhu, opakování a revalidace.
- [CALC-ISF-VYBER](../../medicina/isf.md) — pořadí zdrojů ISF a cílové glykémie.
- [CALC-TDD-FALLBACK](../../medicina/isf.md) — náhradní pravidla 100/TDD a 500/TDD a minimum dnů.
- [CALC-ICR](../../medicina/isf.md) — ruční a náhradní ICR.
- [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md) — násobitel porce, normalizace historie a mez G12.
- [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md) — gramáž výzvy k sacharidům.

Komentáře a docstringy v testech uvádějí, z jakých výpočtů očekávání vznikla. Jsou to poznámky autora testu, ne nový výpočet této reference. Kde komentář odporuje kódu testu, stránka uvádí „platí kód“ a odkazuje na nález nízké závažnosti.

## Modul: `test_bolus_golden.py`

**Zdroj:** `backend/tests/test_bolus_golden.py`

Případy volají produkční funkce, konstanty a schémata přímo (případ routeru volá funkci routeru jako běžnou funkci), bez HTTP klienta a bez databáze. Databázi nahrazuje třída `FakeDb`, která vrací připravené výsledky v pořadí volání a SQL nespouští; obsah dotazů dokládají jen 3 případy, které čtou kompilovaný text příkazu přes `_compiled`. Výraz **standardní fronta MIDI** níže znamená 7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná. Náhradami se rozumí `_no_pizza` místo `mps.detect_delayed_absorption` a `_server_iob(X)` místo `bcs._compute_server_iob`. 74 z 161 případů je asynchronních.

Příprava závisí také na fixture `monkeypatch` (pytest) a na případných autouse fixture z `backend/tests/conftest.py`; ten patří do odloženého modulu a v tomto balíku se nečetl. Modul nahrazuje jeho session fixture `setup_schema` vlastní verzí bez akce. Popis přípravy vychází jen z volání v testu a z docstringu.

### Dohledatelné test cases

#### A. Ochranná pravidla v čisté funkci

<a id="symbol-96fce4d26bf6ccdc"></a>
##### 1. Pevné klinické konstanty kalkulačky

**ID:** `SYMBOL-96fce4d26bf6ccdc` · **Funkce:** `266–285` · **Původní název:** `test_clinical_constants_are_pinned`

**Příprava:** Bez přípravy; čte konstanty modulu `bcs`.

**Požadovaný assert contract:** Přesné rovnosti: `ABSOLUTE_MAX_BOLUS_U == 30.0` (U na jeden bolus), `TDD_WARNING_FRACTION == 0.4` (podíl TDD), `CGM_FRESH_MAX_AGE_MIN == 15` (min), `IOB_AUTHORITY_MAX_UNSEEN_U == 0.5` (U), `IOB_REVALIDATION_TOLERANCE_U == 0.3` (U), `MIN_TDD_DAYS_FOR_FALLBACK == 5` (dní s daty), `BOLUS_SUGGESTION_TTL == timedelta(minutes=5)`, `CGM_REVALIDATION_TOLERANCE_MMOL == 0.5` (mmol/l) a `_CGM_DECISION_THRESHOLDS == (3.9, 4.5)` (mmol/l).

**Meze:** Ověřuje jen hodnoty konstant, ne jejich použití. Docstring zdůvodňuje, proč jsou hodnoty pevné; jeho formulace se zde nepřebírá. Komentář B2 (1. 10. 2026) uvádí dřívější strop 20 U jako historii. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-POTVRZENI](../../medicina/davka.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-aa95672d5905a623"></a>
##### 2. G4: glykémie přesně 4,5 mmol/l dávku nekrátí

**ID:** `SYMBOL-aa95672d5905a623` · **Funkce:** `288–298` · **Původní název:** `test_g4_low_glucose_boundary_exactly_45_does_not_reduce`

**Příprava:** Volání [`_apply_shared_guardrails`](../backend/bolus-omezeni-iob.md#symbol-e7d1dd7215942e02) s dávkou 5,0 U, `relative_cap=None`, CGM 4,5 mmol/l, IOB 0 U, `tdd=None` a prázdnými seznamy.

**Požadovaný assert contract:** Výsledek `== 5.0` U a `"G4_low_glucose_warning"` není v seznamu ochran.

**Meze:** Jen hodnota přesně na hranici; seznam varování nekontroluje. Úvaha docstringu o dopadu posunu hranice je poznámka autora testu. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-405fe34e99435a0d"></a>
##### 3. G4: glykémie 4,49 mmol/l krátí dávku o 20 %

**ID:** `SYMBOL-405fe34e99435a0d` · **Funkce:** `301–309` · **Původní název:** `test_g4_low_glucose_just_below_boundary_reduces_by_20_pct`

**Příprava:** Stejné volání jako předchozí případ, CGM 4,49 mmol/l.

**Požadovaný assert contract:** Výsledek `== 4.0` U, kód G4 je v seznamu ochran a překlad `_TR("bolus.low_cgm")` je ve varováních.

**Meze:** Text překladu se neporovnává s pevným řetězcem; jen přítomnost téhož překladu. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-f5f1f85ae26c3d2b"></a>
##### 4. G4 běží před relativním stropem G1

**ID:** `SYMBOL-f5f1f85ae26c3d2b` · **Funkce:** `312–325` · **Původní název:** `test_g4_is_applied_before_g1_relative_cap`

**Příprava:** Dávka 10,0 U, `relative_cap=8.0` U, CGM 4,0 mmol/l, IOB 0 U, `tdd=None`.

**Požadovaný assert contract:** Výsledek `== 8.0` U, G4 je v seznamu ochran a `"G1_max_dose_cap"` v něm není.

**Meze:** Opačné pořadí (6,4 U) uvádí jen docstring; test dokládá pořadí nepřímo výsledkem a nepřítomností G1. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-c73f97b6f04b84ac"></a>
##### 5. G1 omezí dávku na relativní strop

**ID:** `SYMBOL-c73f97b6f04b84ac` · **Funkce:** `328–335` · **Původní název:** `test_g1_relative_cap_caps_and_reports`

**Příprava:** Dávka 34,0 U, `relative_cap=12.0` U se štítkem `_TR("bolus.cap.average")`, CGM 8,0 mmol/l, IOB 0 U, `tdd=None`.

**Požadovaný assert contract:** Výsledek `== 12.0` U a G1 je v seznamu ochran.

**Meze:** Varování ani text štítku nekontroluje. Pravidlo dvojnásobku průměru uvádí docstring; test předává strop přímo. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-16371d9a2e398813"></a>
##### 6. G2: IOB + dávka přesně 40 % TDD projde

**ID:** `SYMBOL-16371d9a2e398813` · **Funkce:** `338–347` · **Původní název:** `test_g2_kombiob_boundary_exactly_at_40_pct_tdd_is_allowed`

**Příprava:** Dávka 5,0 U, CGM 8,0 mmol/l, IOB 3,0 U, TDD 20,0 U.

**Požadovaný assert contract:** Výsledek `== 5.0` U a seznam ochran je prázdný (`g == []`).

**Meze:** Jen jedna hranice; docstring počítá 3,0 + 5,0 = 8,0 = 0,4 × 20. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-29d6d41c285df744"></a>
##### 7. G2: těsně nad hranicí ořízne na zbývající prostor

**ID:** `SYMBOL-29d6d41c285df744` · **Funkce:** `350–360` · **Původní název:** `test_g2_kombiob_limit_trims_dose_to_headroom`

**Příprava:** Dávka 5,1 U, CGM 8,0 mmol/l, IOB 3,0 U, TDD 20,0 U.

**Požadovaný assert contract:** Výsledek `== 5.0` U (komentář: 0,4 × 20 − 3,0) a `"G2_kombiob_limit"` je v seznamu ochran.

**Meze:** Neověřuje zaokrouhlení mezivýsledků ani záznam do seznamu zásahů. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-f26d8943c4fce62c"></a>
##### 8. G2 se při záporné potřebě nespouští

**ID:** `SYMBOL-f26d8943c4fce62c` · **Funkce:** `363–374` · **Původní název:** `test_g2_does_not_fire_when_dose_is_already_non_positive`

**Příprava:** Dávka −4,0 U, `relative_cap=10.0` U, CGM 8,0 mmol/l, IOB 10,0 U, TDD 20,0 U.

**Požadovaný assert contract:** Výsledek `== -4.0` U, G2 není v seznamu ochran a `"G5_high_iob_warning"` v něm je (komentář: IOB 10 nad 20 % TDD).

**Meze:** Neověřuje, co s zápornou hodnotou udělá navazující větev výzvy k sacharidům. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-d513300c2c2b3b5e"></a>
##### 9. G5: přesně 20 % TDD ještě nevaruje

**ID:** `SYMBOL-d513300c2c2b3b5e` · **Funkce:** `377–389` · **Původní název:** `test_g5_high_iob_warning_boundary_exactly_20_pct`

**Příprava:** Dvě volání s dávkou 1,0 U, CGM 8,0 mmol/l a TDD 20,0 U: IOB 4,0 U a IOB 4,1 U, každé s vlastními seznamy.

**Požadovaný assert contract:** Při IOB 4,0 U není G5 v seznamu ochran, při 4,1 U v něm je.

**Meze:** Návratovou dávku obou volání test neasertuje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-61a9d7381bc60bc5"></a>
##### 10. Absolutní strop 30 U platí při jakémkoli TDD

**ID:** `SYMBOL-61a9d7381bc60bc5` · **Funkce:** `392–418` · **Původní název:** `test_absolute_cap_wins_over_relative_tdd_cap_for_high_tdd`

**Příprava:** První volání: dávka 35,0 U, IOB 0 U, TDD 100,0 U, CGM 8,0 mmol/l, seznam `limits`. Druhé volání: dávka 45,0 U, IOB 2,0 U, TDD 100,0 U.

**Požadovaný assert contract:** První volání vrací `== bcs.ABSOLUTE_MAX_BOLUS_U == 30.0` U, G2 v seznamu není, `"G_abs_cap"` je a seznam zásahů má právě `["G_abs_cap"]`. Druhé volání vrací `== 30.0` U a obsahuje G2 i G_abs.

**Meze:** Mezihodnotu G2 (komentář 40 − 2 = 38 U) test neověřuje. Docstring popisuje dřívější stav se stropem 20 U jako historii; název testu pochází z té doby. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-b61801077e0d11cb"></a>
##### 11. Kód ochrany se při dvou voláních nezdvojí

**ID:** `SYMBOL-b61801077e0d11cb` · **Funkce:** `421–434` · **Původní název:** `test_guardrail_codes_are_deduplicated_across_midi_and_icr_branches`

**Příprava:** Dvě stejná volání (dávka 10,0 U, `relative_cap=5.0` U, CGM 4,0 mmol/l, IOB 0 U, `tdd=None`) nad týmiž seznamy.

**Požadovaný assert contract:** G4 i G1 jsou v seznamu ochran právě jednou (`count == 1`).

**Meze:** Výsledek dávky ani seznam varování nekontroluje. Souvislost s větvemi MIDI a ICR je výklad docstringu. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-a39c383f40ae47a3"></a>
##### 12. Nulová dávka zůstane nulová

**ID:** `SYMBOL-a39c383f40ae47a3` · **Funkce:** `437–443` · **Původní název:** `test_zero_dose_passes_through_all_guardrails_unchanged`

**Příprava:** Dávka 0,0 U, `relative_cap=10.0` U, CGM 4,0 mmol/l, IOB 0 U, TDD 30,0 U.

**Požadovaný assert contract:** Výsledek `== 0.0` U.

**Meze:** Seznam ochran nekontroluje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

#### B. Čerstvost CGM

<a id="symbol-9055749e0856e342"></a>
##### 13. CGM stará 5 min je čerstvá

**ID:** `SYMBOL-9055749e0856e342` · **Funkce:** `456–457` · **Původní název:** `test_cgm_fresh_recent_timestamp`

**Příprava:** Pevné `_NOW` (31. 7. 2026 12:00 UTC), čas CGM `_NOW − 5 min`, bez příznaku klienta.

**Požadovaný assert contract:** [`_is_cgm_stale`](../backend/bolus-pomocne.md#symbol-36f31d29b2acfa85)`(None, ts, _NOW) is False`.

**Meze:** Jen jeden bod uvnitř okna. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-59271cb52df986cb"></a>
##### 14. CGM stará přesně 15 min je ještě čerstvá

**ID:** `SYMBOL-59271cb52df986cb` · **Funkce:** `460–466` · **Původní název:** `test_cgm_freshness_boundary_exactly_15_minutes_is_still_fresh`

**Příprava:** Čas `_NOW − CGM_FRESH_MAX_AGE_MIN` minut (hodnota 15 min podle prvního případu).

**Požadovaný assert contract:** `_is_cgm_stale(None, ts, _NOW) is False`.

**Meze:** Hranici bere z konstanty, nepíše ji číslem. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-df4c9000924b53b1"></a>
##### 15. CGM o sekundu starší než okno je stará

**ID:** `SYMBOL-df4c9000924b53b1` · **Funkce:** `469–471` · **Původní název:** `test_cgm_freshness_one_second_past_boundary_is_stale`

**Příprava:** Čas `_NOW − 15 min − 1 s` přes konstantu.

**Požadovaný assert contract:** `_is_cgm_stale(None, ts, _NOW) is True`.

**Meze:** Jen jedna sekunda za hranicí. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-170c5981256e48ee"></a>
##### 16. CGM z budoucnosti je stará

**ID:** `SYMBOL-170c5981256e48ee` · **Funkce:** `474–480` · **Původní název:** `test_cgm_timestamp_in_the_future_is_stale`

**Příprava:** Dvě volání: bez příznaku a čas `_NOW + 2 min`; s `cgm_fresh=True` a čas `_NOW + 30 min`.

**Požadovaný assert contract:** Obě volání vracejí `True`.

**Meze:** Mikrosekundový případ zmíněný v docstringu je v jiném modulu, zde se nečetl. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-98af29cd121cba76"></a>
##### 17. Příznak klienta „nečerstvé“ přebije čerstvý čas

**ID:** `SYMBOL-98af29cd121cba76` · **Funkce:** `483–485` · **Původní název:** `test_client_flag_false_overrides_fresh_timestamp`

**Příprava:** Příznak `False` a čas `_NOW − 30 s`.

**Požadovaný assert contract:** `_is_cgm_stale(False, ts, _NOW) is True`.

**Meze:** Jen jedna kombinace. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-c411fd7ac0ca9276"></a>
##### 18. Bez údaje o čerstvosti je CGM stará

**ID:** `SYMBOL-c411fd7ac0ca9276` · **Funkce:** `488–491` · **Původní název:** `test_no_freshness_information_at_all_is_stale`

**Příprava:** Příznak `None` a čas `None`.

**Požadovaný assert contract:** `_is_cgm_stale(None, None, _NOW) is True`.

**Meze:** Souvislost s mobilní náhradní hodnotou 6,0 mmol/l je výklad docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-77ee9a841b31a483"></a>
##### 19. Příznak „čerstvé“ bez času server přijme

**ID:** `SYMBOL-77ee9a841b31a483` · **Funkce:** `494–500` · **Původní název:** `test_client_flag_true_without_timestamp_is_trusted`

**Příprava:** Příznak `True` a čas `None`.

**Požadovaný assert contract:** `_is_cgm_stale(True, None, _NOW) is False`.

**Meze:** Docstring to výslovně označuje za dokumentaci chování: server tu věří klientovi bez důkazu. Test to jen připíná. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-929352e6f3af0c95"></a>
##### 20. Naivní čas se bere jako UTC

**ID:** `SYMBOL-929352e6f3af0c95` · **Funkce:** `503–509` · **Původní název:** `test_naive_timestamp_is_treated_as_utc`

**Příprava:** Čas `_NOW − 5 min` bez časové zóny.

**Požadovaný assert contract:** `_is_cgm_stale(None, naive, _NOW) is False`.

**Meze:** Jen posun 5 min; jiné zóny neověřuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

#### C. Autorita IOB

<a id="symbol-368397cd9c9af2d8"></a>
##### 21. Klient a server se shodují

**ID:** `SYMBOL-368397cd9c9af2d8` · **Funkce:** `519–524` · **Původní název:** `test_iob_authority_ok_when_client_and_server_agree`

**Příprava:** Volání [`_reconcile_iob_authority`](../backend/bolus-pomocne.md#symbol-cdf74a81486e10e5) s IOB klienta i serveru 2,0 U, nesynchronizovaným IOB 0,0 U, počtem dávek za 5 h 1 a bez času.

**Požadovaný assert contract:** Výsledek `(iob, ok, reason) == (2.0, True, None)`.

**Meze:** Jedna shodná dvojice. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-43f2792a9dca019e"></a>
##### 22. Šum 0,05 U autoritu nezpochybní

**ID:** `SYMBOL-43f2792a9dca019e` · **Funkce:** `527–533` · **Původní název:** `test_iob_authority_tolerates_rounding_noise`

**Příprava:** IOB klienta 2,05 U, serveru 2,0 U, ostatní vstupy `None`.

**Požadovaný assert contract:** `ok is True` a `iob == 2.0` U.

**Meze:** Důvod `reason` nekontroluje. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-e50a2d5a6ea0ae91"></a>
##### 23. Neviděný inzulin přesně 0,5 U ještě projde

**ID:** `SYMBOL-e50a2d5a6ea0ae91` · **Funkce:** `536–545` · **Původní název:** `test_iob_authority_boundary_exactly_at_threshold_is_still_ok`

**Příprava:** IOB klienta i serveru 2,0 U, `client_unsynced_iob = IOB_AUTHORITY_MAX_UNSEEN_U` (0,5 U).

**Požadovaný assert contract:** `ok is True` a `reason is None`.

**Meze:** Hodnotu IOB nekontroluje. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-bbe7e3fd0270937b"></a>
##### 24. Offline dávka: nejistá autorita a větší IOB

**ID:** `SYMBOL-bbe7e3fd0270937b` · **Funkce:** `548–558` · **Původní název:** `test_offline_unsynced_dose_triggers_fail_closed_and_conservative_iob`

**Příprava:** IOB klienta 3,0 U, serveru 1,0 U, nesynchronizovaný 2,0 U, 2 dávky za 5 h, čas `_NOW`.

**Požadovaný assert contract:** `ok is False`, `iob == 3.0` U, důvod obsahuje `unsynced` a `client_doses_5h=2`.

**Meze:** Přesný tvar řetězce důvodu nekontroluje, jen dva podřetězce. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-3cfcfb9bb629156b"></a>
##### 25. Starý klient: rozdíl IOB sám spustí nejistotu

**ID:** `SYMBOL-3cfcfb9bb629156b` · **Funkce:** `561–571` · **Původní název:** `test_client_server_gap_alone_triggers_fail_closed_for_old_clients`

**Příprava:** IOB klienta 4,0 U, serveru 1,0 U, nesynchronizovaný `None`.

**Požadovaný assert contract:** `ok is False`, `iob == 4.0` U a důvod obsahuje `client_server_gap`.

**Meze:** Jen rozdíl 3,0 U. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-bd3eeab01bbf64d8"></a>
##### 26. Rozdíl IOB platí i při hlášené nule nesynchronizovaných

**ID:** `SYMBOL-bd3eeab01bbf64d8` · **Funkce:** `574–582` · **Původní název:** `test_gap_triggers_even_when_client_claims_everything_is_synced`

**Příprava:** IOB klienta 3,0 U, serveru 1,0 U, nesynchronizovaný 0,0 U.

**Požadovaný assert contract:** `ok is False` a `iob == 3.0` U.

**Meze:** Důvod nekontroluje. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-6d0827ac1f46fe1a"></a>
##### 27. Vyšší serverový IOB autoritu nezpochybní

**ID:** `SYMBOL-6d0827ac1f46fe1a` · **Funkce:** `585–592` · **Původní název:** `test_server_iob_higher_than_client_is_not_a_problem`

**Příprava:** IOB klienta 1,0 U, serveru 4,0 U.

**Požadovaný assert contract:** Výsledek `(4.0, True, None)`.

**Meze:** Jen jedna dvojice. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md).

#### D. ISF, ICR a cílová glykémie

<a id="symbol-887e35a8f2e69fda"></a>
##### 28. Bez vypočteného ISF vyhraje ruční ISF a cíl po jídle

**ID:** `SYMBOL-887e35a8f2e69fda` · **Funkce:** `601–613` · asynchronní · **Původní název:** `test_manual_isf_and_postmeal_target_win_without_computed_isf`

**Příprava:** Autouse `bez_vypocteneho_isf` (žádný vypočtený ISF). FakeDb s jediným profilem: ISF 2,5 mmol/l/U, cíl po jídle 6,5 mmol/l, pásmo 4,5–9,0 mmol/l. Volání [`_get_correction_params`](../backend/isf.md#symbol-fcc80e9e2d09751f)`(db, 1)`.

**Požadovaný assert contract:** `(target, isf, source) == (6.5, 2.5, "manual")`, `warning is None` a `db.remaining == 0` (jediný dotaz).

**Meze:** Pořadí s vypočteným ISF zde nenastává; docstring popisuje změnu pořadí K5-2 z 25. 9. 2026. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-17109856f65a050b"></a>
##### 29. Bez cíle po jídle se cíl vezme ze středu pásma

**ID:** `SYMBOL-17109856f65a050b` · **Funkce:** `616–625` · asynchronní · **Původní název:** `test_target_falls_back_to_midpoint_when_postmeal_missing`

**Příprava:** Profil s ISF 2,0 mmol/l/U, bez cíle po jídle, pásmo 4,5–9,0 mmol/l.

**Požadovaný assert contract:** `target == 6.8` mmol/l a `isf == 2.0` mmol/l/U.

**Meze:** Počet dotazů (`remaining`) nekontroluje; zaokrouhlení středu neověřuje jinou hodnotou. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-0462a194bedbe5c8"></a>
##### 30. Bez profilu: cíl 7,0 mmol/l a ISF chybí

**ID:** `SYMBOL-0462a194bedbe5c8` · **Funkce:** `628–638` · asynchronní · **Původní název:** `test_defaults_when_user_has_no_profile_row`

**Příprava:** FakeDb: profil `fetchone=None` a prázdné dávky pro TDD (komentář: dotaz na `isf_estimates` zmizel).

**Požadovaný assert contract:** `target == 7.0` mmol/l, `isf is None`, `source is None` a `warning == _TR("bolus.isf_unavailable")`.

**Meze:** Počet dotazů nekontroluje. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-88f4a14049d6601a"></a>
##### 31. Vypočtený ISF bloku až od pěti korekcí

**ID:** `SYMBOL-88f4a14049d6601a` · **Funkce:** `665–689` · asynchronní · **Původní název:** `test_computed_isf_requires_at_least_five_samples`

**Příprava:** Dvě části přes `_vypocteny` a `_odhad_isf`. (1) blok „vecer“ ISF 2,7 se 4 korekcemi, den 2,7 s 9; profil bez ručního ISF; prázdné TDD. (2) blok 2,7 s 5 korekcemi, den 2,4 s 9; profil s ručním ISF 3,0.

**Požadovaný assert contract:** (1) `isf is None`, `source is None`, `db.remaining == 0`. (2) `(isf2, source2) == (2.7, "computed")` mmol/l/U a `db2.remaining == 0` (TDD se nečte).

**Meze:** Prahy 5 a 10 korekcí test bere z konstant `isf_service` přes `_odhad_isf`, jejich hodnoty zde nečte. Část (1) ukazuje jen, že 9 celodenních korekcí nestačí; následující případ používá 22 korekcí. Přesnou hranici 10 žádný případ netestuje. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-3b347bf0632b2ee7"></a>
##### 32. Celodenní vypočtený ISF má přednost před ručním

**ID:** `SYMBOL-3b347bf0632b2ee7` · **Funkce:** `692–700` · asynchronní · **Původní název:** `test_k5_2_computed_whole_day_beats_manual`

**Příprava:** `_vypocteny` s blokem „rano“ (ISF 1,9, 2 korekce) a dnem (ISF 1,5, 22 korekcí); profil s ručním ISF 3,0. Volání [`_vyber_korekce`](../backend/isf.md#symbol-edb9944d113c4428)`(db, 1)`.

**Požadovaný assert contract:** `(isf, source) == (1.5, "computed")` mmol/l/U, `ev["zdroj"] == "den"`, `ev["duvod"] == "blok_malo_korekci"` a `db.remaining == 0`.

**Meze:** Cíl ani varování nekontroluje. Vazba: [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-a94b85addc2d8def"></a>
##### 33. Pravidlo 100/TDD až od pěti dnů dat

**ID:** `SYMBOL-a94b85addc2d8def` · **Funkce:** `703–725` · asynchronní · **Původní název:** `test_rule_of_100_fallback_needs_enough_days_of_data`

**Příprava:** Profil bez ručního ISF. (1) `_tdd_doses(40.0, 3)`, tedy 3 dny po 40 U. (2) `_tdd_doses(40.0, 5)`.

**Požadovaný assert contract:** (1) `isf is None`, `source is None` a varování `_TR("bolus.isf_tdd_sparse", days=3, minimum=MIN_TDD_DAYS_FOR_FALLBACK)`. (2) `(2.5, "rule_100")`, tj. ISF 2,5 mmol/l/U (komentář 100 / 40).

**Meze:** Docstring uvádí kontext podhodnoceného TDD; test ověřuje jen dva počty dní. Počet dotazů nekontroluje. Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md), [CALC-ISF-VYBER](../../medicina/isf.md).

<a id="symbol-b0d9cc6032065a3d"></a>
##### 34. Pravidlo 500/TDD až od pěti dnů dat

**ID:** `SYMBOL-b0d9cc6032065a3d` · **Funkce:** `728–744` · asynchronní · **Původní název:** `test_icr_rule_500_fallback_needs_enough_days_of_data`

**Příprava:** (1) bez ručního ICR (`scalar=None`) a 4 dny po 40 U; (2) bez ručního ICR a 5 dní po 40 U. Volání [`_get_user_icr`](../backend/isf.md#symbol-998e898fd4247692).

**Požadovaný assert contract:** (1) `(None, None)`. (2) `(12.5, "rule_500")`, tj. ICR 12,5 g/U (komentář 500 / 40).

**Meze:** Hodnotu 88 g/U z docstringu test nepočítá. Vazba: [CALC-ICR](../../medicina/isf.md), [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="symbol-96fe9d6e80482162"></a>
##### 35. Ruční ICR má přednost

**ID:** `SYMBOL-96fe9d6e80482162` · **Funkce:** `747–750` · asynchronní · **Původní název:** `test_manual_icr_wins_over_rule_500`

**Příprava:** FakeDb s jediným výsledkem ručního ICR 11,0 g/U.

**Požadovaný assert contract:** `_get_user_icr(db, 1) == (11.0, "manual")` a `db.remaining == 0`.

**Meze:** Bez docstringu; TDD se nečte. Vazba: [CALC-ICR](../../medicina/isf.md).

#### E. Celý návrh dávky `suggest_dose`

<a id="symbol-b4fed66cf2f28364"></a>
##### 36. GOLDEN #1: historie, korekce a odečet IOB

**ID:** `SYMBOL-b4fed66cf2f28364` · **Funkce:** `761–811` · asynchronní · **Původní název:** `test_golden_midi_carbs_correction_and_iob_subtraction`

**Příprava:** Náhrady `_no_pizza` místo `mps.detect_delayed_absorption` a `_server_iob(X)` místo `bcs._compute_server_iob` s IOB 1,5 U. FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná); profil: ISF 2,0 mmol/l/U, cíl 6,0 mmol/l. Jídlo 10, porce 1,0, CGM 8,0 mmol/l, IOB 1,5 U, trend `stable` 0,0, čerstvý čas CGM z `_fresh_cgm_ts()` a `cgm_fresh=True`.

**Požadovaný assert contract:** `suggested_dose == 5.5` U, `primary_source == "midi"`; rozpad: `meal_dose == 6.0`, `correction == 1.0`, `iob_adjustment == -1.5`, `trend_adjustment == 0.0` (U), `target_cgm == 6.0` mmol/l, `isf == 2.0`, `isf_source == "manual"`, `iob_source == "server"`, žádná ochrana. `confidence == "high"`, `cgm_stale is False`, `iob_authority_uncertain is False`. `midi_suggestion` je přesně slovník s dávkou 5,5, `confidence` high, `count` 5, `midi_cluster` `same_bucket_medium`, `current_iob_bucket` `medium`, `informativni` False a `min_podani` 3. `icr_suggestion is None`, upozornění `_TR("bolus.disclaimer.v1")` je ve varováních, návrh je uložen (`committed`, `added[0].suggested_dose == 5.5`) a `remaining == 0`.

**Meze:** Docstring: 6,0 + 1,0 − 1,5 = 5,5 U jako referenční číslo. Hodnotu dokládá test, ne medicínskou správnost. Volání [`suggest_dose`](../backend/bolus-navrh-jidla.md#symbol-c1a5fb77e027c6fb) s FakeDb neověřuje obsah SQL. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-7e438930872ff4c9"></a>
##### 37. GOLDEN #2: větev ICR s nevýchozím profilem

**ID:** `SYMBOL-7e438930872ff4c9` · **Funkce:** `814–852` · asynchronní · **Původní název:** `test_golden_icr_branch_with_non_default_profile`

**Příprava:** Náhrady s IOB 0 U. FakeDb s frontou ICR (8 výsledků: směsný inzulin 0, prázdná historie MIDI, profil, sonda přiřazeného IOB 0, TDD, G10 0, prázdná historie protokolů, ruční ICR): profil ISF 2,5 mmol/l/U a cíl 6,5 mmol/l, TDD `_tdd_doses(40.0, 7)`, ruční ICR 12,0 g/U. CGM 10,0 mmol/l, IOB 0 U, sacharidy 60 g, čerstvý čas CGM z `_fresh_cgm_ts()` a `cgm_fresh=True`.

**Požadovaný assert contract:** `suggested_dose == 6.4` U, `primary_source == "icr"`, `midi_suggestion is None`, `icr_suggestion == {"dose": 6.4, "icr": 12.0, "icr_source": "manual", "carbs_grams": 60.0}`, cíl 6,5 mmol/l, ISF 2,5, korekce 1,4 U, `confidence == "low"`, žádná ochrana a `remaining == 0`.

**Meze:** Docstring: 60 g / 12 g/U = 5,0 U + (10,0 − 6,5) / 2,5 = 1,4 U. Strop G2 při TDD 40 U zde nezasahuje; test ho samostatně neověřuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-8565a2cbc00658ac"></a>
##### 38. GOLDEN #3: klesající trend sníží korekci a odečte 0,5 U

**ID:** `SYMBOL-8565a2cbc00658ac` · **Funkce:** `855–885` · asynchronní · **Původní název:** `test_golden_falling_trend_scales_correction_and_subtracts_half_unit`

**Příprava:** Náhrady s IOB 0 U, FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 9,0 mmol/l, trend `falling` s rychlostí −0,06 (jednotku test neuvádí; předpověď 7,2 mmol/l za 30 min v docstringu odpovídá mmol/l za minutu).

**Požadovaný assert contract:** `correction == 0.6` U (komentář: místo 1,5), `trend_adjustment == -0.5` U, `suggested_dose == 6.1` U a v ochranách jsou `G9_falling_correction_scaled` i `G9_falling_trend`; `remaining == 0`.

**Meze:** Docstring: korekce z předpovědi za 30 min (7,2 − 6,0) / 2. Rostoucí trend netestuje. Vazba: [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-de793e1cf92f0c89"></a>
##### 39. Stará CGM: bez korekce a s nízkou jistotou

**ID:** `SYMBOL-de793e1cf92f0c89` · **Funkce:** `888–918` · asynchronní · **Původní název:** `test_stale_cgm_removes_correction_and_downgrades_confidence`

**Příprava:** Náhrady s IOB 1,5 U, FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 8,0 mmol/l, IOB 1,5 U, bez času a bez příznaku čerstvosti.

**Požadovaný assert contract:** `cgm_stale is True`, korekce `0.0`, `suggested_dose == 4.5` U (komentář 6,0 − 1,5), `confidence == "low"`, `"G_cgm_stale"` v ochranách, `_TR("bolus.cgm_stale.v1")` ve varováních a `remaining == 0`.

**Meze:** Trendovou složku při staré CGM nezkouší (trend je stabilní). Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-32d4a713f2fcd463"></a>
##### 40. CGM z budoucnosti: bez korekce

**ID:** `SYMBOL-32d4a713f2fcd463` · **Funkce:** `921–947` · asynchronní · **Původní název:** `test_future_cgm_timestamp_removes_correction`

**Příprava:** Náhrady s IOB 0 U, FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 14,0 mmol/l, čas teď + 5 min a `cgm_fresh=True`.

**Požadovaný assert contract:** `cgm_stale is True`, korekce `0.0` a `suggested_dose == 6.0` U; `remaining == 0`.

**Meze:** Jistotu ani varování nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-852cb57a0f940cf8"></a>
##### 41. Offline dávka potlačí kladnou korekci

**ID:** `SYMBOL-852cb57a0f940cf8` · **Funkce:** `950–984` · asynchronní · **Původní název:** `test_offline_unsynced_dose_suppresses_positive_correction`

**Příprava:** Náhrady s IOB 1,5 U, FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 8,0 mmol/l, IOB 1,5 U, čerstvý čas CGM z `_fresh_cgm_ts()` a `cgm_fresh=True`, nesynchronizovaný IOB 2,0 U a 2 dávky za 5 h.

**Požadovaný assert contract:** `iob_authority_uncertain is True`, `server_ledger_behind is True`, `iob_authority_reason == _TR("bolus.iob_unsynced.v1")`, korekce `0.0`, `iob_source == "conservative_max"`, `iob_client_unsynced == 2.0` U, `suggested_dose == 4.5` U, `confidence == "low"`, `"G_iob_unsynced"` v ochranách a `remaining == 0`.

**Meze:** Klientský i serverový IOB jsou zde shodně 1,5 U, takže případ nedokládá volbu většího ze dvou různých IOB. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-09449aca74028801"></a>
##### 42. Offline dávka: záporná korekce zůstává

**ID:** `SYMBOL-09449aca74028801` · **Funkce:** `987–1014` · asynchronní · **Původní název:** `test_offline_dose_keeps_negative_correction`

**Příprava:** Jako předchozí případ, ale CGM 5,0 mmol/l (pod cílem 6,0) a jen nesynchronizovaný IOB 2,0 U.

**Požadovaný assert contract:** `iob_authority_uncertain is True`, `correction == -0.5` U a `suggested_dose == 4.0` U (komentář 6,0 − 0,5 − 1,5); `remaining == 0`.

**Meze:** Jistotu ani ochrany nekontroluje. Vazba: [CALC-IOB-AUTORITA](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-6763e1368f2b106f"></a>
##### 43. Směsný inzulin zablokuje návrh i se sacharidy

**ID:** `SYMBOL-6763e1368f2b106f` · **Funkce:** `1017–1037` · asynchronní · **Původní název:** `test_mixed_insulin_blocks_even_when_carbs_are_provided`

**Příprava:** Bez náhrad. FakeDb s jediným výsledkem `scalar=1` (komentář: jedna směsná dávka v okně 14 dní). CGM 12,0 mmol/l, sacharidy 80 g, čerstvá CGM.

**Požadovaný assert contract:** `suggested_dose is None`, `confidence == "low"`, `"G_mixed_insulin_unsupported"` v ochranách, `icr_suggestion` chybí nebo je `None`, nic se neukládá (`added == []`, `committed is False`) a `remaining == 0`.

**Meze:** Délku okna 14 dní uvádí jen komentář; dotaz FakeDb nečte. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-b8c2244ecb2d99d4"></a>
##### 44. Blok směsného inzulinu v angličtině

**ID:** `SYMBOL-b8c2244ecb2d99d4` · **Funkce:** `1040–1051` · asynchronní · **Původní název:** `test_mixed_insulin_block_is_localised_for_english_clients`

**Příprava:** FakeDb `scalar=1`, CGM 8,0 mmol/l, `cgm_fresh=True`, `locale="en"`.

**Požadovaný assert contract:** Zpráva obsahuje `mixed insulin`.

**Meze:** Tvrzení komentáře, že větev obchází katalog překladů, se zde v produkci nečetlo. Počet dotazů nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-1f96ed6745473591"></a>
##### 45. Blok hypa má přednost před směsným inzulinem

**ID:** `SYMBOL-1f96ed6745473591` · **Funkce:** `1054–1071` · asynchronní · **Původní název:** `test_hypo_hard_block_takes_precedence_over_mixed_insulin`

**Příprava:** Prázdná FakeDb (každý dotaz by vyvolal `AssertionError`). CGM 3,2 mmol/l, bez času.

**Požadovaný assert contract:** `suggested_dose == 0`, `eat_carbs_instead is True`, `recommended_carbs_g == 15` g, `"G3_hypo_block"` v ochranách a směsný inzulin v nich není.

**Meze:** Pořadí dokládá prázdná fronta: návrh vznikne bez dotazu do DB. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-d118af3bd623d6b4"></a>
##### 46. Blok hypa nejde obejít sacharidy

**ID:** `SYMBOL-d118af3bd623d6b4` · **Funkce:** `1074–1088` · asynchronní · **Původní název:** `test_hypo_hard_block_cannot_be_bypassed_by_sending_carbs`

**Příprava:** Prázdná FakeDb, porce 2,0, CGM 3,89 mmol/l, sacharidy 120 g, `cgm_fresh=True`.

**Požadovaný assert contract:** `suggested_dose == 0`, `icr_suggestion is None` a `confidence == "high"`.

**Meze:** Hodnotu přesně 3,9 mmol/l podle docstringu pokrývá jiný modul; ten se zde nečetl. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-da55a155884148fa"></a>
##### 47. Při bloku hypa je stav autority IOB neutrální

**ID:** `SYMBOL-da55a155884148fa` · **Funkce:** `1091–1105` · asynchronní · **Původní název:** `test_hypo_block_reports_neutral_iob_authority_state`

**Příprava:** Prázdná FakeDb, CGM 3,0 mmol/l, IOB 5,0 U, nesynchronizovaný IOB 9,0 U.

**Požadovaný assert contract:** `iob_authority_uncertain is False`, `server_ledger_behind is False` a `iob_authority_reason is None`.

**Meze:** Samotnou nulovou dávku zde neasertuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-7c76ca397d4d458c"></a>
##### 48. CGM 0,0 skončí blokem hypa, ne výjimkou

**ID:** `SYMBOL-7c76ca397d4d458c` · **Funkce:** `1108–1117` · asynchronní · **Původní název:** `test_zero_glucose_input_hits_hypo_block_not_an_exception`

**Příprava:** Prázdná FakeDb, CGM 0,0 mmol/l.

**Požadovaný assert contract:** `suggested_dose == 0` a `"G3_hypo_block"` v ochranách.

**Meze:** Schéma API by tuto hodnotu odmítlo (viz oddíl G); test volá službu přímo. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-a880001cc3531a37"></a>
##### 49. Málo historie bez sacharidů: žádné číslo

**ID:** `SYMBOL-a880001cc3531a37` · **Funkce:** `1120–1141` · asynchronní · **Původní název:** `test_insufficient_history_returns_no_dose_not_a_guess`

**Příprava:** Jen náhrada serverového IOB 0 U. FakeDb se 4 výsledky: směsný inzulin 0, dva protokoly `_proto(6.0)`, záložní výběr všech skupin se dvěma protokoly a celkový počet výskytů 7.

**Požadovaný assert contract:** `suggested_dose is None`, `confidence == "insufficient"`, ochrany přesně `["G7_insufficient_data"]`, zpráva `== _TR("bolus.insufficient_history", total=7)` a `remaining == 0`.

**Meze:** Práh tří protokolů uvádí docstring; test ověřuje jen dva. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-61d669e60cc4538c"></a>
##### 50. Relativní strop zabere dřív než absolutní

**ID:** `SYMBOL-61d669e60cc4538c` · **Funkce:** `1144–1171` · asynchronní · **Původní název:** `test_relative_cap_binds_before_absolute_cap`

**Příprava:** Náhrady s IOB 0 U; FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row(isf_manual=0.5)`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 20,0 mmol/l.

**Požadovaný assert contract:** `correction == 28.0` U, `suggested_dose == 12.0` U (komentář 2 × 6,0), `"G1_max_dose_cap"` v ochranách a `"G_abs_cap"` v nich není; `remaining == 0`.

**Meze:** Docstring uvádí absolutní strop 20 U; kód absolutní strop nečíslí a podle prvního případu je konstanta 30 U. **Platí kód** (FIND-D3-1210). Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-b55ff70fc8f4fb2a"></a>
##### 51. G4 zkrátí celou dávku včetně jídla

**ID:** `SYMBOL-b55ff70fc8f4fb2a` · **Funkce:** `1174–1199` · asynchronní · **Původní název:** `test_low_glucose_reduces_the_whole_dose_by_20_pct`

**Příprava:** Náhrady s IOB 0 U, fronta jako GOLDEN #1, ale profil s ISF 2,5 mmol/l/U. CGM 4,2 mmol/l.

**Požadovaný assert contract:** `correction == -0.7` U (komentář (4,2 − 6,0) / 2,5), `suggested_dose == 4.2` U (komentář (6,0 − 0,7) × 0,8) a G4 v ochranách; `remaining == 0`.

**Meze:** Hlášku o úpravě zde nekontroluje (viz oddíl H5). Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-8bb89466ba7120c0"></a>
##### 52. Malá kladná dávka bez podlahy 0,5 U

**ID:** `SYMBOL-8bb89466ba7120c0` · **Funkce:** `1202–1244` · asynchronní · **Původní název:** `test_tiny_positive_dose_is_shown_as_computed_no_floor`

**Příprava:** Náhrady s IOB 1,8 U, fronta s pěti protokoly `_proto(2.0)` a výchozím profilem. CGM 6,0 mmol/l (rovná se cíli), IOB 1,8 U.

**Požadovaný assert contract:** `suggested_dose == 0.2` U (s chybovou zprávou pro případ návratu podlahy) a `"G6_min_floor"` není v ochranách; `remaining == 0`.

**Meze:** Docstring popisuje rozhodnutí majitele z 16. 9. 2026 a záměrně obrácený dřívější test. Převod na krok pera ([CALC-NA-PERO](../../medicina/davka.md)) test neověřuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-a5c9044120a5abee"></a>
##### 53. Vysoký IOB ve větvi ICR: výzva k sacharidům

**ID:** `SYMBOL-a5c9044120a5abee` · **Funkce:** `1247–1281` · asynchronní · **Původní název:** `test_high_iob_in_icr_branch_recommends_carbs_instead_of_insulin`

**Příprava:** Náhrady s IOB 10,0 U. FakeDb s frontou ICR (8 výsledků: směsný inzulin 0, prázdná historie MIDI, profil, sonda přiřazeného IOB 0, TDD, G10 0, prázdná historie protokolů, ruční ICR): výchozí profil (ISF 2,0, cíl 6,0), TDD `_tdd_doses(20.0, 5)`, ICR 12,0 g/U. CGM 8,0 mmol/l, IOB 10,0 U, sacharidy 60 g.

**Požadovaný assert contract:** `suggested_dose == 0`, `eat_carbs_instead is True`, `recommended_carbs_g == 24` g (komentář: absolutní hodnota −4,0 × max(5, ISF × 3)), `M279_eat_carbs` a `G5_high_iob_warning` v ochranách, `iob_total == 10.0` U, uložený návrh s dávkou 0 a `remaining == 0`.

**Meze:** Výpočet gramáže je jen v komentáři; podrobnosti má karta výzvy. Docstring zmiňuje dřívější podlahu 0,5 U jako historii. Vazba: [CALC-VYZVA-SACHARIDY](../../medicina/vyzva-k-sacharidum.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-bb5acb7b8c608e4e"></a>
##### 54. G10: vrstvení jen varuje, dávku nemění

**ID:** `SYMBOL-bb5acb7b8c608e4e` · **Funkce:** `1284–1310` · asynchronní · **Původní název:** `test_stacking_alert_warns_but_does_not_change_the_dose`

**Příprava:** Náhrady s IOB 1,5 U; FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=2`, historie prázdná). Vstupy jako GOLDEN #1.

**Požadovaný assert contract:** `suggested_dose == 5.5` U (stejně jako GOLDEN #1), `"G10_stacking_alert"` v ochranách, `_TR("bolus.stacking")` ve varováních a `remaining == 0`.

**Meze:** Hranici 60 min uvádí docstring; fronta obsahuje jen počet. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-f34c0aa15a67b609"></a>
##### 55. Jídlo 0 se uloží jako NULL

**ID:** `SYMBOL-f34c0aa15a67b609` · **Funkce:** `1313–1339` · asynchronní · **Původní název:** `test_meal_id_zero_is_stored_as_null_not_as_fk_zero`

**Příprava:** Náhrady s IOB 0 U, FakeDb s frontou ICR (8 výsledků: směsný inzulin 0, prázdná historie MIDI, profil, sonda přiřazeného IOB 0, TDD, G10 0, prázdná historie protokolů, ruční ICR) (ICR 10,0 g/U, prázdné TDD). `meal_id=0`, CGM 6,0 mmol/l, sacharidy 50 g.

**Požadovaný assert contract:** `suggested_dose == 5.0` U (komentář 50 / 10, korekce 0), `db.added[0].meal_id is None` a `remaining == 0`.

**Meze:** Chybu FK z docstringu test nevyvolává; FakeDb FK nezná. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-91809fdde8369333"></a>
##### 56. Porce násobí jídelní dávku

**ID:** `SYMBOL-91809fdde8369333` · **Funkce:** `1342–1369` · asynchronní · **Původní název:** `test_portions_scale_the_meal_dose`

**Příprava:** Náhrady s IOB 0 U, FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row()`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). Porce 2,0, CGM 6,0 mmol/l (rovná se cíli).

**Požadovaný assert contract:** `meal_dose == 12.0` U, `suggested_dose == 12.0` U, `midi_avg == 6.0` U a `remaining == 0`.

**Meze:** Docstring uvádí, že schéma pouští porce až do 100; podle případu mezí INCIDENT-PORTION #5 je mez 2000. **Platí kód** (FIND-D3-1212). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-a4068421528bfb27"></a>
##### 57. Průměr historie krát porce = jídelní dávka

**ID:** `SYMBOL-a4068421528bfb27` · **Funkce:** `1372–1402` · asynchronní · **Původní název:** `test_midi_avg_is_consistent_with_meal_dose_for_multiple_portions`

**Příprava:** Stejná příprava jako předchozí případ (porce 2,0).

**Požadovaný assert contract:** `meal_dose == pytest.approx(midi_avg * 2.0)`, `meal_dose == 12.0` U a `suggested_dose == 12.0` U.

**Meze:** Počet dotazů nekontroluje. Docstring popisuje opravený NALEZ-1. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

#### F. Potvrzení návrhu `confirm_suggestion`

<a id="symbol-ad3816951e307176"></a>
##### 58. První potvrzení zapíše dávku a odchylku

**ID:** `SYMBOL-ad3816951e307176` · **Funkce:** `1426–1447` · asynchronní · **Původní název:** `test_confirm_happy_path_records_actual_dose_and_override`

**Příprava:** Náhrada serverového IOB 1,5 U. `_suggestion()` s výchozími hodnotami (id 42, návrh 5,5 U, CGM 8,0 mmol/l, IOB 1,5 U, stáří 0 min) a FakeDb se třemi výsledky: návrh, `scalar=0` (žádná cizí změněná dávka) a `scalar=None` (žádná novější CGM). Volání [`confirm_suggestion`](../backend/bolus-potvrzeni-korekce.md#symbol-5927e87599d94ca7) s `actual_dose=6.0`, CGM 8,0 mmol/l, čerstvým časem a `current_iob=1.5`.

**Požadovaný assert contract:** Výsledek přesně `{"status": "confirmed", "override_amount": 0.5}` (U), `s.actual_dose == 6.0` U, `committed` a `remaining == 0`.

**Meze:** Vazbu na jídlo nezkouší. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-d2008d8264992d9b"></a>
##### 59. Opakované potvrzení nic nezapíše

**ID:** `SYMBOL-d2008d8264992d9b` · **Funkce:** `1450–1470` · asynchronní · **Původní název:** `test_confirm_replay_is_a_pure_noop`

**Příprava:** Návrh už potvrzený (`actual_dose=6.0`, `override_amount=0.5`); FakeDb s jediným výsledkem. `meal_event_id=77`, revalidační vstupy jako výše.

**Požadovaný assert contract:** Výsledek `{"status": "confirmed", "override_amount": 0.5, "idempotent_replay": True}`, `committed is False`, `consumed == 1` a `remaining == 0`.

**Meze:** Zámek `FOR UPDATE` FakeDb nedokládá. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-f12850c71dea70be"></a>
##### 60. Opakování s jinou dávkou nepřepíše záznam

**ID:** `SYMBOL-f12850c71dea70be` · **Funkce:** `1473–1489` · asynchronní · **Původní název:** `test_confirm_replay_never_overwrites_the_audited_dose`

**Příprava:** Potvrzený návrh jako výše, FakeDb s návrhem; nová `actual_dose=99.0`.

**Požadovaný assert contract:** `s.actual_dose == 6.0` U, `s.override_amount == 0.5` a výsledek nese `override_amount == 0.5`.

**Meze:** Stav `idempotent_replay` ani počet dotazů nekontroluje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-f252546d93064fa7"></a>
##### 61. Opakování funguje i po vypršení platnosti

**ID:** `SYMBOL-f252546d93064fa7` · **Funkce:** `1492–1505` · asynchronní · **Původní název:** `test_confirm_replay_works_even_after_ttl_expiry`

**Příprava:** Potvrzený návrh starý 30 min, bez revalidačních vstupů.

**Požadovaný assert contract:** `status == "confirmed"` a `idempotent_replay is True`.

**Meze:** Délku TTL bere z konstanty služby; zde 30 min převyšuje 5 min z prvního případu. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-3fe7804219c787f2"></a>
##### 62. Cizí nebo neexistující návrh

**ID:** `SYMBOL-3fe7804219c787f2` · **Funkce:** `1508–1518` · asynchronní · **Původní název:** `test_confirm_unknown_or_foreign_suggestion_is_not_found`

**Příprava:** Bez náhrady IOB; FakeDb vrací `scalar=None`.

**Požadovaný assert contract:** Výsledek přesně `{"status": "not_found"}`.

**Meze:** Omezení dotazu na účet FakeDb nedokládá; docstring to uvádí jako záměr. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-17b7a5cc6c13cd7a"></a>
##### 63. Návrh po uplynutí platnosti vyprší

**ID:** `SYMBOL-17b7a5cc6c13cd7a` · **Funkce:** `1521–1538` · asynchronní · **Původní název:** `test_confirm_expires_exactly_at_ttl`

**Příprava:** Návrh s `created_at` = teď − `BOLUS_SUGGESTION_TTL` − 1 s; FakeDb s návrhem.

**Požadovaný assert contract:** Výsledek `{"status": "expired"}` a `s.actual_dose is None`.

**Meze:** Název a docstring mluví o přesné hranici, kód ale testuje o sekundu později. **Platí kód** (FIND-D3-1213). Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-b784b10bfe657ef2"></a>
##### 64. Bez revalidačních vstupů se nepotvrdí

**ID:** `SYMBOL-b784b10bfe657ef2` · **Funkce:** `1541–1558` · asynchronní · **Původní název:** `test_confirm_without_revalidation_inputs_is_refused`

**Příprava:** Tři průchody, pokaždé nový návrh a FakeDb: chybí CGM, chybí čas CGM, chybí IOB.

**Požadovaný assert contract:** Každý průchod vrací `{"status": "revalidation_required"}` a `actual_dose` zůstává `None`.

**Meze:** Kombinace více chybějících polí nezkouší. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-ed5529ad0324af9f"></a>
##### 65. Změněná glykémie zneplatní návrh

**ID:** `SYMBOL-ed5529ad0324af9f` · **Funkce:** `1561–1571` · asynchronní · **Původní název:** `test_confirm_refuses_when_glucose_value_changed`

**Příprava:** Návrh s CGM 8,0 mmol/l, potvrzení s CGM 8,5 mmol/l; FakeDb jen s návrhem.

**Požadovaný assert contract:** `{"status": "inputs_changed"}` a `actual_dose is None`.

**Meze:** Jen jedna změna 0,5 mmol/l. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-7f200638a5ac96f4"></a>
##### 66. Stará nebo budoucí CGM při potvrzení

**ID:** `SYMBOL-7f200638a5ac96f4` · **Funkce:** `1574–1586` · asynchronní · **Původní název:** `test_confirm_refuses_stale_and_future_cgm_timestamps`

**Příprava:** Dva průchody: čas CGM teď − 20 min a teď + 5 min.

**Požadovaný assert contract:** Oba vrací `{"status": "inputs_changed"}` a `actual_dose is None`.

**Meze:** Hranici 15 min zde nezkouší. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-c658cb893d09a19b"></a>
##### 67. Posun serverového IOB o 0,5 U zneplatní návrh

**ID:** `SYMBOL-c658cb893d09a19b` · **Funkce:** `1589–1606` · asynchronní · **Původní název:** `test_confirm_refuses_when_server_iob_drifted`

**Příprava:** Serverový IOB 2,0 U, návrh s IOB 1,5 U, FakeDb se třemi výsledky; potvrzení s `current_iob=2.0`.

**Požadovaný assert contract:** `{"status": "inputs_changed"}` a `actual_dose is None`.

**Meze:** Docstring tvrdí, že přesně 0,3 U se záměrně netestuje; tuto hranici ale testuje případ deterministické tolerance níže. **Platí kód** (FIND-D3-1211). Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-c4114bbf93bd5f6b"></a>
##### 68. Drobný posun IOB 0,25 U projde

**ID:** `SYMBOL-c4114bbf93bd5f6b` · **Funkce:** `1609–1621` · asynchronní · **Původní název:** `test_confirm_tolerates_small_server_iob_drift`

**Příprava:** Serverový IOB 1,25 U, návrh 1,5 U, potvrzení s IOB 1,25 U.

**Požadovaný assert contract:** `status == "confirmed"`.

**Meze:** Zápis dávky nekontroluje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-207509acf8d260d7"></a>
##### 69. Klient hlásí víc IOB, než server vysvětlí

**ID:** `SYMBOL-207509acf8d260d7` · **Funkce:** `1624–1642` · asynchronní · **Původní název:** `test_confirm_refuses_when_client_reports_unseen_insulin`

**Příprava:** Serverový IOB 1,5 U, návrh 1,5 U, potvrzení s IOB klienta 2,5 U.

**Požadovaný assert contract:** `{"status": "inputs_changed"}` a `actual_dose is None`.

**Meze:** Rozdíl 1,0 U; hranici řeší další případ. Vazba: [CALC-POTVRZENI](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-03c4a9bf15a69687"></a>
##### 70. Rozdíl přesně 0,5 U při potvrzení projde

**ID:** `SYMBOL-03c4a9bf15a69687` · **Funkce:** `1645–1660` · asynchronní · **Původní název:** `test_confirm_unseen_insulin_boundary_at_threshold_passes`

**Příprava:** Serverový IOB 1,5 U, návrh 1,5 U, potvrzení s IOB 2,0 U (komentář: rozdíl přesně 0,5).

**Požadovaný assert contract:** `status == "confirmed"`.

**Meze:** Shodu s prahem v `suggest` dokládá jen tím, že oba testy používají 0,5 U. Vazba: [CALC-POTVRZENI](../../medicina/davka.md), [CALC-IOB-AUTORITA](../../medicina/davka.md).

<a id="symbol-1fd62eb6016d9326"></a>
##### 71. Revalidační dotaz na dávky vylučuje vlastní, prostřik a smazané

**ID:** `SYMBOL-1fd62eb6016d9326` · **Funkce:** `1673–1699` · asynchronní · **Původní název:** `test_confirm_dose_check_excludes_own_dose_prime_and_deleted`

**Příprava:** Serverový IOB 1,5 U, `_suggestion()` s výchozími hodnotami (id 42, návrh 5,5 U, CGM 8,0 mmol/l, IOB 1,5 U, stáří 0 min) a FakeDb se třemi výsledky: návrh, `scalar=0` (žádná cizí změněná dávka) a `scalar=None` (žádná novější CGM); potvrzení proběhne a test přečte druhý zachycený dotaz přes `_compiled`.

**Požadovaný assert contract:** SQL text obsahuje `count(insulin_doses.id)`, `insulin_doses.is_prime IS false`, `insulin_doses.is_deleted IS false`, `insulin_doses.bolus_suggestion_id IS NULL` a `insulin_doses.bolus_suggestion_id != 42`.

**Meze:** Hledá podřetězce v kompilovaném SQL, logické spojení podmínek ani výsledek potvrzení neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-a9bcb56a04824aaf"></a>
##### 72. Cizí změněná dávka dál blokuje

**ID:** `SYMBOL-a9bcb56a04824aaf` · **Funkce:** `1702–1723` · asynchronní · **Původní název:** `test_confirm_still_refuses_when_an_unrelated_dose_changed`

**Příprava:** Serverový IOB 1,5 U; FakeDb: návrh a `scalar=1` (jedna cizí dávka po vzniku návrhu); `meal_event_id=77`.

**Požadovaný assert contract:** `{"status": "inputs_changed"}`, `actual_dose is None` a `remaining == 0` (k párování se průchod nedostal).

**Meze:** Kontrolu CGM ani IOB zde nedosáhne. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-b184ac10dd367ad0"></a>
##### 73. Běžný tok injekce, synchronizace a potvrzení dojde k párování

**ID:** `SYMBOL-b184ac10dd367ad0` · **Funkce:** `1726–1765` · asynchronní · **Původní název:** `test_confirm_normal_flow_inject_sync_confirm_reaches_dose_pairing`

**Příprava:** Serverový IOB 1,5 U; `dose_enrichment.set_dose_meal_link` nahrazen vnořeným `_fake_link`. Jídelní událost (id 77, uživatel 1) a dávka (id 555, bez jídla, `bolus_suggestion_id=42`). FakeDb: návrh, 0, `None`, vlastnictví události a dávka.

**Požadovaný assert contract:** `status == "confirmed"`, záznam volání `calls == [(injected, meal_event)]`, `committed` a `remaining == 0`.

**Meze:** Snímek sacharidů pro Model B uvádí docstring; [`set_dose_meal_link`](../backend/parovani-davek.md#symbol-5cc876f93ce76779) je nahrazen a nečte se. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-cc480d2ca05427bd"></a>
##### 74. Revalidace CGM čte hodnotu nejnovějšího měření

**ID:** `SYMBOL-cc480d2ca05427bd` · **Funkce:** `1770–1793` · asynchronní · **Původní název:** `test_confirm_cgm_check_reads_newest_value_not_row_count`

**Příprava:** Serverový IOB 1,5 U, `_suggestion()` s výchozími hodnotami (id 42, návrh 5,5 U, CGM 8,0 mmol/l, IOB 1,5 U, stáří 0 min) a FakeDb se třemi výsledky: návrh, `scalar=0` (žádná cizí změněná dávka) a `scalar=None` (žádná novější CGM); test přečte třetí zachycený dotaz.

**Požadovaný assert contract:** SQL neobsahuje `count(` (bez ohledu na velikost písmen) a obsahuje `glucose_readings.value`, `glucose_readings.timestamp >`, `ORDER BY glucose_readings.timestamp DESC` a `glucose_readings.is_deleted IS false`.

**Meze:** Výsledek potvrzení neasertuje. Souvislost s doplňováním dat Libre je výklad docstringu. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-e80ccca62494b71d"></a>
##### 75. Kotvu okna CGM klient neposune

**ID:** `SYMBOL-e80ccca62494b71d` · **Funkce:** `1796–1822` · asynchronní · **Původní název:** `test_confirm_cgm_window_anchor_cannot_be_widened_by_the_client`

**Příprava:** Návrh starý 2 min, FakeDb se třemi výsledky; čas CGM od klienta „právě teď“.

**Požadovaný assert contract:** Čas za `glucose_readings.timestamp > ` ve třetím dotazu se od `s.created_at` liší o méně než 1,0 s.

**Meze:** Parsuje řetězec SQL; při naivním čase doplní UTC. Opačný směr (klient starší) nezkouší. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-00fb8ff692fcc208"></a>
##### 76. Nové měření v toleranci ±0,5 mmol/l neblokuje

**ID:** `SYMBOL-00fb8ff692fcc208` · **Funkce:** `1826–1844` · asynchronní · **Dekorátor:** ř. 1825 · **Původní název:** `test_confirm_tolerates_new_cgm_reading_within_tolerance`

**Příprava:** Parametrizace `latest` = 8,0; 8,4; 7,6; 8,5 a 7,5 mmol/l (dekorátor `parametrize`). Návrh s CGM 8,0, FakeDb: návrh, 0, `latest`.

**Požadovaný assert contract:** Každá hodnota vede k `status == "confirmed"`.

**Meze:** Úvahu o ISF a MARD v docstringu test neověřuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-7b0004c0ae1096d6"></a>
##### 77. Materiální změna nového měření blokuje

**ID:** `SYMBOL-7b0004c0ae1096d6` · **Funkce:** `1848–1867` · asynchronní · **Dekorátor:** ř. 1847 · **Původní název:** `test_confirm_refuses_when_new_cgm_reading_materially_differs`

**Příprava:** Parametrizace `latest` = 8,6; 9,5; 7,4; 5,0 a 12,0 mmol/l.

**Požadovaný assert contract:** Každá hodnota vede k `{"status": "inputs_changed"}` a `actual_dose is None`.

**Meze:** Žádná z hodnot nepřekračuje rozhodovací hranice 3,9 a 4,5 mmol/l (návrh i všechna nová měření jsou nad 4,5), takže případ zkouší jen toleranci ±0,5 mmol/l. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-5f8ecf81d03f2aab"></a>
##### 78. Překročení rozhodovací hranice blokuje i malý krok

**ID:** `SYMBOL-5f8ecf81d03f2aab` · **Funkce:** `1875–1893` · asynchronní · **Dekorátor:** ř. 1870–1874 · **Původní název:** `test_confirm_refuses_when_new_cgm_crosses_a_guardrail_threshold`

**Příprava:** Parametrizace dvojic (CGM návrhu, nové měření) v mmol/l: (4,6; 4,4), (4,0; 3,85) a (3,8; 4,0).

**Požadovaný assert contract:** Každá dvojice vede k `{"status": "inputs_changed"}`.

**Meze:** Hranice 3,9 a 4,5 mmol/l jsou z konstanty; `actual_dose` zde nekontroluje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-52d98c45b1c97b00"></a>
##### 79. Pomocná kontrola materiální změny je přesná na hranici

**ID:** `SYMBOL-52d98c45b1c97b00` · **Funkce:** `1896–1906` · **Původní název:** `test_cgm_material_change_helper_is_float_safe`

**Příprava:** Přímá volání [`_cgm_materially_changed`](../backend/bolus-pomocne.md#symbol-68ef131c55532007).

**Požadovaný assert contract:** `(8.0, 8.5)` False, `(8.0, 8.51)` True, `(8.0, 7.5)` False, `(8.0, 7.49)` True a `(4.6, 4.4)` True (mmol/l).

**Meze:** Zaokrouhlení `round(..., 3)` uvádí docstring; test ho dokládá jen výsledky. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-8bd40586c0ad92f0"></a>
##### 80. Tolerance IOB přesně 0,3 U projde

**ID:** `SYMBOL-8bd40586c0ad92f0` · **Funkce:** `1909–1926` · asynchronní · **Původní název:** `test_confirm_iob_tolerance_boundary_is_deterministic`

**Příprava:** Serverový IOB 1,8 U, návrh 1,5 U, potvrzení s IOB 1,8 U.

**Požadovaný assert contract:** `status == "confirmed"`.

**Meze:** Docstring vysvětluje plovoucí chybu 0,30000000000000004; formulace jeho poslední věty se nepřebírá. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-d7adac12515e8fe2"></a>
##### 81. Cizí jídelní událost se nepřipojí

**ID:** `SYMBOL-d7adac12515e8fe2` · **Funkce:** `1929–1953` · asynchronní · **Původní název:** `test_confirm_ignores_meal_event_belonging_to_another_user`

**Příprava:** Serverový IOB 1,5 U; FakeDb: návrh, 0, `None` a vlastnictví `scalar_one_or_none=None`; `meal_event_id=777`.

**Požadovaný assert contract:** `status == "confirmed"`, `actual_dose == 6.0` U a `remaining == 0` (hledání dávky se nespustilo).

**Meze:** Neověřuje obsah dotazu na vlastnictví. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-79a752f0194b3086"></a>
##### 82. Vlastní událost se spáruje s nejnovější volnou dávkou

**ID:** `SYMBOL-79a752f0194b3086` · **Funkce:** `1956–1994` · asynchronní · **Původní název:** `test_confirm_pairs_own_meal_event_with_latest_unlinked_dose`

**Příprava:** Jako běžný tok výše, ale dávka (id 555, bez jídla) nemá vazbu na návrh; `set_dose_meal_link` nahrazen vnořeným `_fake_link`.

**Požadovaný assert contract:** `status == "confirmed"`, `calls == [(dose, meal_event)]`, `committed` a `remaining == 0`.

**Meze:** Výhradnost cesty přes `set_dose_meal_link` dokládá jen záznam jednoho volání. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-e03fb2698998c3c5"></a>
##### 83. Odmítnutí návrhu se zapíše jako 0 U

**ID:** `SYMBOL-e03fb2698998c3c5` · **Funkce:** `1997–2014` · asynchronní · **Původní název:** `test_confirm_records_zero_dose_when_user_refuses_the_suggestion`

**Příprava:** Serverový IOB 1,5 U, návrh 5,5 U, FakeDb se třemi výsledky; `actual_dose=0.0`.

**Požadovaný assert contract:** Výsledek `{"status": "confirmed", "override_amount": -5.5}` a `actual_dose == 0.0` U.

**Meze:** Počet dotazů nekontroluje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

#### G. Schéma API a limity sacharidů

<a id="symbol-2e56f053a44b04fa"></a>
##### 84. Schéma odmítne nepravděpodobnou glykémii

**ID:** `SYMBOL-2e56f053a44b04fa` · **Funkce:** `2029–2032` · **Dekorátor:** ř. 2028 · **Původní název:** `test_schema_rejects_implausible_glucose`

**Příprava:** Parametrizace CGM 0,0; 0,9; −5,0; 30,1 a 99,0 mmol/l v `_valid_suggest_payload`.

**Požadovaný assert contract:** [`SuggestRequest`](../backend/bolus-router.md#symbol-ffabf1dc182090cb) vyvolá `ValidationError` pro každou hodnotu.

**Meze:** Text chyby nekontroluje. Rozsah 1,0–30,0 mmol/l uvádí docstring. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-7db1872d4a67482a"></a>
##### 85. Schéma přijme hranice 1,0 a 30,0 mmol/l

**ID:** `SYMBOL-7db1872d4a67482a` · **Funkce:** `2036–2037` · **Dekorátor:** ř. 2035 · **Původní název:** `test_schema_accepts_glucose_range_boundaries`

**Příprava:** Parametrizace CGM 1,0 a 30,0 mmol/l.

**Požadovaný assert contract:** Model vznikne a `current_cgm` se rovná vstupu.

**Meze:** Bez docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-43ef454d3bbbd1b8"></a>
##### 86. Schéma odmítne nulové, záporné a příliš velké sacharidy

**ID:** `SYMBOL-43ef454d3bbbd1b8` · **Funkce:** `2041–2045` · **Dekorátor:** ř. 2040 · **Původní název:** `test_schema_rejects_zero_negative_and_over_absolute_carbs`

**Příprava:** Parametrizace 0,0; −1,0; −0,001 g a `CARBS_ABSOLUTE_MAX_G + 0.1`.

**Požadovaný assert contract:** Každá hodnota vyvolá `ValidationError`.

**Meze:** Hodnotu stropu (2000 g podle docstringu) test bere z konstanty. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-e79e3bb4e5defefc"></a>
##### 87. Schéma přijme sacharidy přesně na stropu

**ID:** `SYMBOL-e79e3bb4e5defefc` · **Funkce:** `2048–2051` · **Původní název:** `test_schema_accepts_carbs_at_absolute_maximum`

**Příprava:** Sacharidy `CARBS_ABSOLUTE_MAX_G`.

**Požadovaný assert contract:** `carbs_grams` se rovná konstantě.

**Meze:** Bez docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-cc5baa06a10d8c65"></a>
##### 88. Schéma odmítne neplatné množství porce

**ID:** `SYMBOL-cc5baa06a10d8c65` · **Funkce:** `2056–2063` · **Dekorátor:** ř. 2054–2055 · **Původní název:** `test_schema_rejects_invalid_portions`

**Příprava:** Parametrizace porce 0,0; −1,0; 0,009 a `PORTIONS_ABSOLUTE_MAX + 0.1`.

**Požadovaný assert contract:** Každá hodnota vyvolá `ValidationError`.

**Meze:** Docstring vysvětluje, proč horní mez už není 100. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-ce3a1434def2d3bd"></a>
##### 89. Schéma odmítne záporný nebo příliš velký IOB

**ID:** `SYMBOL-ce3a1434def2d3bd` · **Funkce:** `2067–2073` · **Dekorátor:** ř. 2066 · **Původní název:** `test_schema_rejects_impossible_iob`

**Příprava:** Parametrizace IOB −0,1; −5,0 a 50,1 U.

**Požadovaný assert contract:** Každá hodnota vyvolá `ValidationError`.

**Meze:** Tvrzení, že služba zápornou hodnotu sama nekontroluje, se zde nečetlo. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-368aa1056f52b165"></a>
##### 90. Jídlo 0 projde, záporné ne

**ID:** `SYMBOL-368aa1056f52b165` · **Funkce:** `2076–2080` · **Původní název:** `test_schema_rejects_negative_meal_id_but_allows_zero`

**Příprava:** `meal_id=0` a `meal_id=-1`.

**Požadovaný assert contract:** Pro 0 vznikne model s `meal_id == 0`; pro −1 `ValidationError`.

**Meze:** Bez dalších hodnot. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-6b22d1dc099d59b5"></a>
##### 91. Čas CGM bez zóny schéma odmítne

**ID:** `SYMBOL-6b22d1dc099d59b5` · **Funkce:** `2083–2090` · **Původní název:** `test_schema_requires_timezone_aware_cgm_timestamp`

**Příprava:** Naivní čas 31. 7. 2026 12:00.

**Požadovaný assert contract:** `ValidationError`.

**Meze:** Text chyby řeší oddíl I4. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-92c37b856fe1d4cf"></a>
##### 92. Schéma potvrzení odmítne nemožnou dávku

**ID:** `SYMBOL-92c37b856fe1d4cf` · **Funkce:** `2094–2096` · **Dekorátor:** ř. 2093 · **Původní název:** `test_confirm_schema_rejects_impossible_actual_dose`

**Příprava:** Parametrizace `actual_dose` −0,1; −5,0 a 100,1 U v [`ConfirmRequest`](../backend/bolus-router.md#symbol-43ad5409bb1c2806) s `suggestion_id=1`.

**Požadovaný assert contract:** Každá hodnota vyvolá `ValidationError`.

**Meze:** Bez docstringu; hodnotu přesně 100 U netestuje. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-4b1f623b2edeef52"></a>
##### 93. Schéma potvrzení vyžaduje kladné ID návrhu

**ID:** `SYMBOL-4b1f623b2edeef52` · **Funkce:** `2099–2101` · **Původní název:** `test_confirm_schema_requires_positive_suggestion_id`

**Příprava:** `suggestion_id=0`, `actual_dose=5.0`.

**Požadovaný assert contract:** `ValidationError`.

**Meze:** Bez docstringu. Vazba: [CALC-POTVRZENI](../../medicina/davka.md).

<a id="symbol-996313ae3015ee0b"></a>
##### 94. Výchozí strop sacharidů na účet

**ID:** `SYMBOL-996313ae3015ee0b` · **Funkce:** `2104–2117` · **Původní název:** `test_per_user_carbs_limit_defaults_to_500_g`

**Příprava:** Volání [`_enforce_carbs_limit`](../backend/bolus-router.md#symbol-0faf8fe57cc67087): přesně `CARBS_DEFAULT_MAX_G` bez profilu, o 0,1 g víc bez profilu a 600 g s profilem `carbs_max_g=None`.

**Požadovaný assert contract:** První nevyvolá výjimku, druhé vyvolá `HTTPException` se stavem 422 a třetí `HTTPException`.

**Meze:** Hodnotu 500 g uvádí název a docstring; číselně ji dokládá až text chyby v oddílu H7. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-c6d05157f50cd0f4"></a>
##### 95. Zvýšený strop v profilu

**ID:** `SYMBOL-c6d05157f50cd0f4` · **Funkce:** `2120–2125` · **Původní název:** `test_per_user_carbs_limit_can_be_raised_in_profile`

**Příprava:** Profil `carbs_max_g=2000.0`: 1500 g a 2000,1 g.

**Požadovaný assert contract:** 1500 g projde, 2000,1 g vyvolá `HTTPException`.

**Meze:** Stavový kód zde nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-e9609a933ed34c00"></a>
##### 96. Bez sacharidů se strop neřeší

**ID:** `SYMBOL-e9609a933ed34c00` · **Funkce:** `2128–2130` · **Původní název:** `test_per_user_carbs_limit_ignores_missing_carbs`

**Příprava:** `_enforce_carbs_limit(None, None)`.

**Požadovaný assert contract:** Volání skončí bez výjimky.

**Meze:** Jen tato kombinace. Vazba: [CALC-DAVKA](../../medicina/davka.md).

#### H1. Násobitel porce

<a id="symbol-6b83f97cab1fa7c3"></a>
##### 97. Počitatelná porce se nemění

**ID:** `SYMBOL-6b83f97cab1fa7c3` · **Funkce:** `2156–2165` · **Původní název:** `test_countable_portion_with_unit_catalog_behaves_exactly_as_before`

**Příprava:** Volání [`_resolve_portion_multiplier`](../backend/bolus-pomocne.md#symbol-cbd34be7226a3a4e): porce 2,0 „porce“, katalog „porce“ 1,0.

**Požadovaný assert contract:** Výsledek `(2.0, "catalog")`.

**Meze:** Podíl „99 % běžných dávek“ v docstringu test nedokládá. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-6c0824c65f882bd4"></a>
##### 98. Gramy jsou poměr ke katalogové porci

**ID:** `SYMBOL-6c0824c65f882bd4` · **Funkce:** `2168–2177` · **Původní název:** `test_grams_are_a_ratio_to_the_catalogue_portion_not_a_count`

**Příprava:** 100 g, katalog 300 g.

**Požadovaný assert contract:** `basis == "catalog"`, násobitel `pytest.approx(1 / 3, abs=1e-9)` a menší než 1,0.

**Meze:** Jen jedna dvojice. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-7ead57ce9dc91750"></a>
##### 99. Přesná katalogová porce dá násobitel 1

**ID:** `SYMBOL-7ead57ce9dc91750` · **Funkce:** `2180–2189` · **Původní název:** `test_exact_catalogue_portion_gives_multiplier_one`

**Příprava:** 300 g, katalog 300 g.

**Požadovaný assert contract:** Výsledek `(1.0, "catalog")`.

**Meze:** Bez dalších jednotek. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-ee289393b2d3ffa6"></a>
##### 100. Nulová nebo chybějící katalogová porce nedělí nulou

**ID:** `SYMBOL-ee289393b2d3ffa6` · **Funkce:** `2193–2201` · **Dekorátor:** ř. 2192 · **Původní název:** `test_zero_or_missing_catalogue_portion_never_divides_by_zero`

**Příprava:** Parametrizace katalogové porce 0,0; `None`; −5,0 a `nan` pro 100 g.

**Požadovaný assert contract:** Každá vede k `(None, "measured_unit_without_catalog")`.

**Meze:** Jen gramy. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-cc83ff0639306eca"></a>
##### 101. Různé jednotky klienta a katalogu

**ID:** `SYMBOL-cc83ff0639306eca` · **Funkce:** `2204–2212` · **Původní název:** `test_unit_mismatch_between_client_and_catalogue_is_fail_closed`

**Příprava:** 2,0 „ks“ proti katalogu „g“ 100,0.

**Požadovaný assert contract:** Výsledek `(None, "unit_mismatch")`.

**Meze:** Jedna dvojice jednotek. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-daed695579adc9aa"></a>
##### 102. Bez katalogu malý počet porcí jako dřív

**ID:** `SYMBOL-daed695579adc9aa` · **Funkce:** `2215–2223` · **Původní název:** `test_missing_catalogue_keeps_legacy_behaviour_for_small_counts`

**Příprava:** Porce 2,0, jednotky i katalog `None`.

**Požadovaný assert contract:** Výsledek `(2.0, "legacy_no_catalog")`.

**Meze:** Mez `MAX_UNRESOLVED_PORTIONS` zde neprochází. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-280b9bc31043d760"></a>
##### 103. Bez katalogu velký počet porcí odmítne

**ID:** `SYMBOL-280b9bc31043d760` · **Funkce:** `2226–2234` · **Původní název:** `test_missing_catalogue_refuses_implausibly_large_counts`

**Příprava:** Porce 100,0 bez jednotky a katalogu.

**Požadovaný assert contract:** Výsledek `(None, "unresolved_large_portions")`.

**Meze:** Hranici 10,0 (viz konstanty H2) netestuje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-dff88217b1967692"></a>
##### 104. Neplatná porce nedá násobitel

**ID:** `SYMBOL-dff88217b1967692` · **Funkce:** `2238–2242` · **Dekorátor:** ř. 2237 · **Původní název:** `test_invalid_portions_never_produce_a_multiplier`

**Příprava:** Parametrizace porce 0,0; −1,0; `None` a `inf`, katalogová porce 1,0.

**Požadovaný assert contract:** Každá vede k `(None, "invalid_portions")`.

**Meze:** Jednotky nepředává. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

#### H2. Mez G12 z historie

<a id="symbol-b09fd88b8799848b"></a>
##### 105. G12 se pod třemi vzorky neaktivuje

**ID:** `SYMBOL-b09fd88b8799848b` · **Funkce:** `2247–2255` · **Původní název:** `test_history_limit_is_none_below_the_minimum_sample_count`

**Příprava:** Volání [`_history_dose_limit`](../backend/bolus-pomocne.md#symbol-f8ed4f1b808ffd35) se seznamy `[4.0, 4.0]`, `[]` a `[4.0, 4.0, 4.0]` (U).

**Požadovaný assert contract:** První dva `None`, třetí `pytest.approx(14.0)` U.

**Meze:** Docstring zdůvodňuje minimum; test ověřuje jen 2 a 3 vzorky. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-05ad2ea6f626ec9a"></a>
##### 106. Mez se řídí maximem úspěšných dávek

**ID:** `SYMBOL-05ad2ea6f626ec9a` · **Funkce:** `2258–2266` · **Původní název:** `test_history_limit_uses_the_largest_dose_that_provably_worked`

**Příprava:** Seznam `[2.0, 2.0, 2.0, 10.0]` U (komentář: medián 2, maximum 10).

**Požadovaný assert contract:** Výsledek `pytest.approx(32.0)` U.

**Meze:** Že jde jen o úspěšné protokoly, uvádí docstring; funkce dostává čísla. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-59d45db80e2db485"></a>
##### 107. Absolutní rezerva u malých dávek

**ID:** `SYMBOL-59d45db80e2db485` · **Funkce:** `2269–2274` · **Původní název:** `test_history_limit_absolute_margin_protects_small_doses`

**Příprava:** Seznam `[0.5, 0.5, 0.5]` U.

**Požadovaný assert contract:** Výsledek `pytest.approx(3.5)` U.

**Meze:** Příklad korekce 4 mmol/l při ISF 2 je jen v docstringu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-caf868ad08ea1e4a"></a>
##### 108. Nuly a None mez nerozhodí

**ID:** `SYMBOL-caf868ad08ea1e4a` · **Funkce:** `2277–2279` · **Původní název:** `test_history_limit_ignores_nonsense_values`

**Příprava:** Seznam `[4.0, 0.0, None, 4.0, 4.0]`.

**Požadovaný assert contract:** Výsledek `pytest.approx(14.0)` U.

**Meze:** Záporné číslo v seznamu chybí, přestože ho docstring zmiňuje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-13d797f081e231e3"></a>
##### 109. Pevné konstanty pojistky G12

**ID:** `SYMBOL-13d797f081e231e3` · **Funkce:** `2282–2287` · **Původní název:** `test_incident_portion_constants_are_pinned`

**Příprava:** Bez přípravy; čte konstanty `bcs`.

**Požadovaný assert contract:** `MEAL_DOSE_HISTORY_FACTOR == 3.0`, `MEAL_DOSE_HISTORY_ABS_MARGIN_U == 2.0` (U), `MEAL_DOSE_HISTORY_MIN_SAMPLES == 3` a `MAX_UNRESOLVED_PORTIONS == 10.0`.

**Meze:** Jen hodnoty, ne použití. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

#### H2b. Porce v historii protokolů

<a id="symbol-00eea183b2bcea1b"></a>
##### 110. Porce protokolu se čte z akce jídla

**ID:** `SYMBOL-00eea183b2bcea1b` · **Funkce:** `2292–2307` · **Původní název:** `test_protocol_portion_is_read_from_the_meal_action`

**Příprava:** Volání [`_protocol_portion_value`](../backend/bolus-pomocne.md#symbol-3df96709a97a5cb9) s protokolem (bolus 4,0 U a jídlo s `portions` 100,0), s prázdnými akcemi, s `actions=None` a s porcí 0.

**Požadovaný assert contract:** Výsledky 100,0; `None`; `None`; `None`.

**Meze:** Záporná porce chybí. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-cee3ff81a98ee36a"></a>
##### 111. Historie se přepočte na katalogovou porci

**ID:** `SYMBOL-cee3ff81a98ee36a` · **Funkce:** `2310–2313` · **Původní název:** `test_history_is_rescaled_to_the_catalogue_portion`

**Příprava:** Volání [`_normalize_first_doses`](../backend/bolus-pomocne.md#symbol-06ac69e2bc68c3e2)`([4.0, 4.0], [100.0, 100.0], 300.0)`.

**Požadovaný assert contract:** Výsledek `[12.0, 12.0]` U.

**Meze:** Jedna dvojice. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-558bee7807cfcdae"></a>
##### 112. Protokol bez porce jako jedna porce

**ID:** `SYMBOL-558bee7807cfcdae` · **Funkce:** `2316–2321` · **Původní název:** `test_protocol_without_recorded_portion_is_treated_as_one_portion`

**Příprava:** `_normalize_first_doses([6.0], [None], 300.0)`.

**Požadovaný assert contract:** Výsledek `[6.0]` U.

**Meze:** Jen jeden protokol. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-8348d927ac6ca298"></a>
##### 113. Bez katalogu zůstanou původní čísla

**ID:** `SYMBOL-8348d927ac6ca298` · **Funkce:** `2324–2332` · **Původní název:** `test_without_catalogue_normalisation_reproduces_the_original_numbers`

**Příprava:** `([6.0, 5.0], [None, None], None)` a `([8.0], [2.0], None)`.

**Požadovaný assert contract:** Výsledky `[6.0, 5.0]` a `[4.0]` U.

**Meze:** Kombinaci katalogu a záznamu porce řeší předchozí případ. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-bf047d6ef9954cbc"></a>
##### 114. Nesmyslná částka nevyvolá výjimku

**ID:** `SYMBOL-bf047d6ef9954cbc` · **Funkce:** `2335–2337` · **Původní název:** `test_normalisation_survives_garbage_dose_values`

**Příprava:** `([None, "x"], [None, None], None)`.

**Požadovaný assert contract:** Výsledek `[0.0, 0.0]`.

**Meze:** Jen dva druhy nesmyslu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

#### H3. Celý průchod incidentu porce ze 4. 7. 2026

<a id="symbol-bc83471675414aba"></a>
##### 115. Incident 4. 7. 2026: starší protokoly bez porce

**ID:** `SYMBOL-bc83471675414aba` · **Funkce:** `2363–2397` · asynchronní · **Původní název:** `test_incident_2026_07_04_musli_100g_no_longer_produces_400_units`

**Příprava:** Náhrady s IOB 0 U, `_incident_db()` (historie 4 U). Porce 100 g, katalog 300 g, CGM 6,0 mmol/l.

**Požadovaný assert contract:** `meal_dose == 1.3` U (komentář 4,0 × 100/300), `suggested_dose == 1.3` U a různé od 400,0 i 14,4; `portion_multiplier` `approx(0.3333, abs=1e-4)`, `portion_basis == "catalog"`, žádná ochrana, `dose_limited["limited"] is False` a `remaining == 0`.

**Meze:** Průběh incidentu (14,4 U, 11 U, glykémie) je popis autora testu, zde se neověřoval. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-8d02ba66cf4e6cee"></a>
##### 116. G12 zachytí chybný násobitel 15

**ID:** `SYMBOL-8d02ba66cf4e6cee` · **Funkce:** `2400–2437` · asynchronní · **Původní název:** `test_incident_regression_g12_catches_the_bug_even_without_the_fix`

**Příprava:** Náhrady s IOB 0 U; FakeDb se 4 výsledky (směsný 0, pět `_proto(4.0)`, profil, sonda 0; komentář: G12 vrací před TDD). Porce 15 „ks“, katalog „ks“ 1,0.

**Požadovaný assert contract:** `suggested_dose is None`, `"G12_meal_dose_vs_history"` v ochranách, `remaining == 0` a zpráva obsahuje `NEDOPORUČUJI`, `4,0 U`, `60,0 U`, `porci`, `jednotku`, `ICR`, `ISF` a `IOB`.

**Meze:** Práh 3 × 4 + 2 = 14 U a mez násobitele 20× uvádí docstring. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-3512af651c8f9c6b"></a>
##### 117. Protokoly s porcí: výsledek odpovídá historii

**ID:** `SYMBOL-3512af651c8f9c6b` · **Funkce:** `2440–2477` · asynchronní · **Původní název:** `test_incident_with_real_history_returns_the_dose_that_actually_worked`

**Příprava:** Náhrady s IOB 0 U; standardní fronta, ale pět protokolů `_proto_at(4.0, 100.0)`. Porce 100 g, katalog 300 g.

**Požadovaný assert contract:** `suggested_dose == 4.0` U, mimo (400,0; 14,4; 1,3), `meal_dose == 4.0`, `midi_avg == 12.0` U, `meal_dose` `approx(midi_avg * portion_multiplier, abs=0.05)`, žádná ochrana a `remaining == 0`.

**Meze:** Hodnocení správné odpovědi je výklad docstringu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-a975e6fe8523c3b8"></a>
##### 118. Dvojnásobné množství zdvojnásobí dávku

**ID:** `SYMBOL-a975e6fe8523c3b8` · **Funkce:** `2480–2505` · asynchronní · **Původní název:** `test_double_portion_of_the_same_meal_doubles_the_dose`

**Příprava:** Jako předchozí případ, porce 200 g.

**Požadovaný assert contract:** `suggested_dose == 8.0` U, G12 není v ochranách, `remaining == 0`.

**Meze:** Linearitu ověřuje jen jeden bod. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-36eea5f8b6502c03"></a>
##### 119. G12 zablokuje desetinásobek

**ID:** `SYMBOL-36eea5f8b6502c03` · **Funkce:** `2508–2532` · asynchronní · **Původní název:** `test_g12_blocks_an_order_of_magnitude_jump_over_real_history`

**Příprava:** Náhrady s IOB 0 U; FakeDb se 4 výsledky (protokoly `_proto_at(4.0, 100.0)`). Porce 1000 g, katalog 300 g.

**Požadovaný assert contract:** `suggested_dose is None`, G12 v ochranách a `remaining == 0`.

**Meze:** Hodnoty 40 U a práh 14 U uvádí jen docstring. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-adcf2857c6b25fa2"></a>
##### 120. G12 nezablokuje dvojitou porci

**ID:** `SYMBOL-adcf2857c6b25fa2` · **Funkce:** `2535–2554` · asynchronní · **Původní název:** `test_g12_does_not_block_a_legitimately_large_meal`

**Příprava:** Náhrady s IOB 0 U, `_incident_db()`. Porce 600 g, katalog 300 g.

**Požadovaný assert contract:** `suggested_dose == 8.0` U (komentář 4,0 × 2), G12 není v ochranách a `remaining == 0`.

**Meze:** Jen násobitel 2. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-652bf6e513147371"></a>
##### 121. G12 se při malé historii neuplatní

**ID:** `SYMBOL-652bf6e513147371` · **Funkce:** `2557–2589` · asynchronní · **Původní název:** `test_g12_is_inactive_when_history_is_too_small`

**Příprava:** Náhrady s IOB 0 U; fronta jako standardní, ale se třemi protokoly `_proto(4.0)`; druhý výsledek se pak přepíše na `[_proto(4.0), _proto(4.0), _proto(0.0)]`. Porce 1500 g, katalog 300 g.

**Požadovaný assert contract:** G12 není v ochranách, `suggested_dose is not None`, `suggested_dose <= bcs.ABSOLUTE_MAX_BOLUS_U` a `remaining == 0`.

**Meze:** Docstring i komentář uvádějí absolutní strop 20 U; kód porovnává s konstantou, která je podle prvního případu 30 U. Který strop zasáhl, test neověřuje. **Platí kód** (FIND-D3-1210). Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA-GUARDY](../../medicina/davka.md).

#### H4. Porci nelze určit

<a id="symbol-ca164e0a04a8f5c9"></a>
##### 122. Gramy bez katalogu: žádná dávka

**ID:** `SYMBOL-ca164e0a04a8f5c9` · **Funkce:** `2594–2614` · asynchronní · **Původní název:** `test_measured_unit_without_catalogue_refuses_to_dose`

**Příprava:** Jen náhrada serverového IOB 0 U; FakeDb s jediným výsledkem (směsný inzulin 0). Porce 100 g bez katalogu.

**Požadovaný assert contract:** `suggested_dose is None`, `"G_portion_unresolved"` v ochranách, zpráva obsahuje `Nedoporučuji dávku`, `gramech/mililitrech`, `ICR` a `IOB`; `remaining == 0`.

**Meze:** Detekce pizzy se nenahrazuje; průchod k ní nedojde. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-7f894c39ac037e13"></a>
##### 123. Neurčená porce: větev ICR dál funguje

**ID:** `SYMBOL-7f894c39ac037e13` · **Funkce:** `2617–2648` · asynchronní · **Původní název:** `test_unresolved_portion_still_lets_the_icr_branch_rescue_the_request`

**Příprava:** Náhrady s IOB 0 U; FakeDb s 8 výsledky (pět `_proto(4.0)`, výchozí profil, ICR 10,0 g/U). Porce 100 g bez katalogu, sacharidy 50 g.

**Požadovaný assert contract:** `primary_source == "icr"`, `suggested_dose == 5.0` U (komentář 50 / 10), `midi_suggestion is None`, `"G_portion_unresolved"` v ochranách a `remaining == 0`.

**Meze:** Text pro uživatele nekontroluje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-ICR](../../medicina/isf.md).

#### H5. Zásah stropu a úpravy je vidět

<a id="symbol-276d7effa972c4ac"></a>
##### 124. Zásah stropu ukáže původní i výslednou dávku

**ID:** `SYMBOL-276d7effa972c4ac` · **Funkce:** `2653–2687` · asynchronní · **Původní název:** `test_cap_reports_original_and_final_dose_to_the_user`

**Příprava:** Náhrady s IOB 0 U; FakeDb se standardní frontou MIDI (7 výsledků v pořadí sekce E: směsný inzulin `scalar=0`, pět protokolů `_proto(6.0)`, profil `_profile_row(isf_manual=0.5)`, sonda přiřazeného IOB `scalar=0`, TDD prázdné, G10 `scalar=0`, historie prázdná). CGM 20,0 mmol/l.

**Požadovaný assert contract:** `suggested_dose == 12.0` U; `dose_limited`: `limited is True`, `original_dose == 34.0` (komentář 6,0 + 28,0), `final_dose == 12.0`, události `["G1_max_dose_cap"]` s `kind == "cap"`. První varování je zpráva `dose_limited` a obsahuje `34,0 U`, `12,0 U` a `porci`; `remaining == 0`.

**Meze:** Text [`_build_dose_limited`](../backend/bolus-pomocne.md#symbol-d06d6195284d42c6) jinak nekontroluje. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-92635f2806021fa2"></a>
##### 125. Bez zásahu žádné hlasité varování

**ID:** `SYMBOL-92635f2806021fa2` · **Funkce:** `2690–2712` · asynchronní · **Původní název:** `test_no_cap_means_no_scary_warning`

**Příprava:** Náhrady s IOB 0 U, `_incident_db()`. Porce 1,0, CGM 6,0 mmol/l.

**Požadovaný assert contract:** `dose_limited` je přesně slovník: `limited`, `adjusted`, `warned` a `changed` False, `severity` `none`, `original_dose` a `final_dose` 4,0 U, prázdné `events` a `message` `None`. První varování je `_TR("bolus.disclaimer.v1")`; `remaining == 0`.

**Meze:** Pole `warned` přibylo podle komentáře B2. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-04491f906936e8a0"></a>
##### 126. Úprava G4 se dostane až do odpovědi

**ID:** `SYMBOL-04491f906936e8a0` · **Funkce:** `2715–2746` · asynchronní · **Původní název:** `test_low_cgm_reduction_reaches_the_user_end_to_end`

**Příprava:** Náhrady s IOB 0 U, `_incident_db()`. CGM 4,2 mmol/l.

**Požadovaný assert contract:** `suggested_dose == 2.5` U (komentář 4,0 + (4,2 − 6,0) / 2,0 = 3,1, × 0,8 = 2,5); `dose_limited`: `severity == "notice"`, `limited` False, `adjusted` True, `original_dose == 3.1`, `final_dose == 2.5`, události `["G4_low_glucose_warning"]` s `kind == "adjustment"`, zpráva obsahuje `3,1 U` a `2,5 U` a je prvním varováním; `_TR("bolus.low_cgm")` ve varováních, G4 v ochranách a `remaining == 0`.

**Meze:** Hranici hypa nezkouší. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md), [CALC-KOREKCE-SLOZKA](../../medicina/davka.md).

<a id="symbol-8aba45f0ab71ed85"></a>
##### 127. Pole `dose_limited` je v každé odpovědi

**ID:** `SYMBOL-8aba45f0ab71ed85` · **Funkce:** `2749–2758` · **Původní název:** `test_dose_limited_is_present_in_every_response_shape`

**Příprava:** Volání [`_build_response`](../backend/bolus-omezeni-iob.md#symbol-ffc487a43e676d35) pro odpověď bez dávky (`confidence="insufficient"`).

**Požadovaný assert contract:** `dose_limited == bcs._EMPTY_DOSE_LIMITED`, ale není to tentýž objekt.

**Meze:** Ostatní tvary odpovědi nezkouší. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-ac93d43b4247a60c"></a>
##### 128. Úprava G4 je vidět, ale mírnějším stupněm

**ID:** `SYMBOL-ac93d43b4247a60c` · **Funkce:** `2761–2797` · **Původní název:** `test_low_glucose_adjustment_is_visible_but_in_a_milder_tier`

**Příprava:** `_apply_shared_guardrails(10.0, relative_cap=None, CGM 4,0 mmol/l, IOB 0, tdd=None, locale="cs", limits=…)`, potom `_build_dose_limited(limits, original=10.0, final=8.0)`.

**Požadovaný assert contract:** Výsledek 8,0 U; `limits` je přesně jedna událost G4 `adjustment` z 10,0 na 8,0 U. Payload: `limited` False, `adjusted` True, `changed` True, `severity == "notice"`; varování je zpráva payloadu a obsahuje `10,0 U`, `8,0 U`, `2,0 U`, `4,5` a `20 %`, ale ne `zkontroluj porci`.

**Meze:** Jen česká lokalizace. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-9789a99ad758c9df"></a>
##### 129. Starý záznam podlahy G6 zůstává tichý

**ID:** `SYMBOL-9789a99ad758c9df` · **Funkce:** `2800–2824` · **Původní název:** `test_min_floor_alone_is_recorded_but_silent`

**Příprava:** [`_record_limit`](../backend/bolus-pomocne.md#symbol-09d18c5f048925cd) zapíše `G6_min_floor` (`floor`, 0,3 → 0,5 U); `_build_dose_limited` s 0,3 a 0,5 U.

**Požadovaný assert contract:** `severity == "none"`, `changed is False`, varování `None` a první událost je `G6_min_floor`.

**Meze:** Docstring: podlaha byla odstraněna 16. 9. 2026 a test chrání jen překlad starých záznamů. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-173bfadbb478b8ab"></a>
##### 130. Strop i úprava: obě hlášky, strop první

**ID:** `SYMBOL-173bfadbb478b8ab` · **Funkce:** `2827–2859` · **Původní název:** `test_cap_and_adjustment_together_keep_both_messages_cap_first`

**Příprava:** `_apply_shared_guardrails(50.0, relative_cap=35.0, CGM 4,0, IOB 0, tdd=None, limits)`, potom `_build_dose_limited(original=50.0, final=out)`.

**Požadovaný assert contract:** Výsledek `30.0` U, kódy přesně `["G4_low_glucose_warning", "G1_max_dose_cap", "G_abs_cap"]`, `severity == "critical"`, `limited` i `adjusted` True, varování začíná překladem `bolus.dose_limited.v1` s 50,0 → 30,0 U a štítky G1 a G_abs a obsahuje `40,0 U`.

**Meze:** Komentář: 50 × 0,8 = 40 → G1 35 → G_abs 30 U; dřívější 20 U je uvedeno jako historie. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

<a id="symbol-8acbcb2d1d1ab69b"></a>
##### 131. Každý strop má vlastní hodnotu před a po

**ID:** `SYMBOL-8acbcb2d1d1ab69b` · **Funkce:** `2862–2883` · **Původní název:** `test_every_cap_is_recorded_with_its_own_before_and_after`

**Příprava:** `_apply_shared_guardrails(50.0, relative_cap=30.0, CGM 8,0, IOB 5,0 U, TDD 40,0 U, limits)`.

**Požadovaný assert contract:** Kódy `["G1_max_dose_cap", "G2_kombiob_limit"]`, G1 50,0 → 30,0 U, G2 30,0 → 11,0 U (komentář 16 − 5), výsledek 11,0 U, `limited` True; varování neobsahuje `50,0 U` a obsahuje `11,0 U`.

**Meze:** Komentář R8 (3. 10. 2026) uvádí jedinou schválenou změnu textové aserce. Vazba: [CALC-DAVKA-GUARDY](../../medicina/davka.md).

#### H6. Sacharidy proti katalogu

<a id="symbol-01397a3231bb728e"></a>
##### 132. Sacharidy mimo katalog vyvolají upozornění

**ID:** `SYMBOL-01397a3231bb728e` · **Funkce:** `2888–2918` · asynchronní · **Původní název:** `test_client_carbs_wildly_off_catalogue_are_flagged_not_silently_used`

**Příprava:** Náhrady s IOB 0 U, FakeDb s frontou ICR (8 výsledků: směsný inzulin 0, prázdná historie MIDI, profil, sonda přiřazeného IOB 0, TDD, G10 0, prázdná historie protokolů, ruční ICR) (ICR 10,0 g/U). Porce 100 g, katalog 300 g se 159 g sacharidů, od klienta 1000 g (komentář: katalog by dal 53 g).

**Požadovaný assert contract:** `"G_carbs_catalog_mismatch"` v ochranách, některé varování obsahuje `Sacharidy z aplikace` a `remaining == 0`.

**Meze:** Docstring uvádí příklad 5300 g místo 53 g, kód posílá 1000 g. **Platí kód** (FIND-D3-1214). Dávku test neasertuje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md).

<a id="symbol-d6b59f031a51c63a"></a>
##### 133. Shodné sacharidy upozornění nevyvolají

**ID:** `SYMBOL-d6b59f031a51c63a` · **Funkce:** `2921–2947` · asynchronní · **Původní název:** `test_matching_carbs_do_not_trigger_the_mismatch_warning`

**Příprava:** Jako předchozí případ, sacharidy 53 g (komentář 159 × 100/300).

**Požadovaný assert contract:** Upozornění není v ochranách, `suggested_dose == 5.3` U a `remaining == 0`.

**Meze:** Hranici faktoru odchylky nezkouší. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md).

#### H7. Srozumitelné chyby místo holého 422

<a id="symbol-cc2727c1975360b3"></a>
##### 134. Překročený strop účtu: kód i česká věta

**ID:** `SYMBOL-cc2727c1975360b3` · **Funkce:** `2952–2968` · **Původní název:** `test_carbs_over_user_limit_returns_a_code_and_a_human_sentence`

**Příprava:** `_enforce_carbs_limit(600.0, None)`.

**Požadovaný assert contract:** `HTTPException` se stavem 422; detail: `error == "carbs_over_user_limit"`, `carbs_grams == 600.0`, `limit_g == CARBS_DEFAULT_MAX_G`, `field == "carbs_grams"`; zpráva obsahuje `600 g`, `500 g`, `porci`, `jednotku` a `ICR`.

**Meze:** Celou větu neporovnává. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-8f7765c87a77fee8"></a>
##### 135. Absolutní strop sacharidů česky

**ID:** `SYMBOL-8f7765c87a77fee8` · **Funkce:** `2971–2981` · **Původní název:** `test_carbs_over_absolute_limit_message_is_czech_and_actionable`

**Příprava:** Sacharidy `CARBS_ABSOLUTE_MAX_G + 1` v `SuggestRequest`.

**Požadovaný assert contract:** Text chyby obsahuje `bezpečnostní strop` a `2001 g` a neobsahuje `Input should be`.

**Meze:** Stavový kód API neověřuje; jde o výjimku schématu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-92d2655f3e0a3ee1"></a>
##### 136. Nekladné sacharidy: česká hláška

**ID:** `SYMBOL-92d2655f3e0a3ee1` · **Funkce:** `2985–2988` · **Dekorátor:** ř. 2984 · **Původní název:** `test_non_positive_carbs_message_explains_what_to_do`

**Příprava:** Parametrizace 0,0 a −1,0 g.

**Požadovaný assert contract:** Text chyby obsahuje `větší než 0`.

**Meze:** Bez docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-1639fdd3e8592049"></a>
##### 137. Jednotka porce je volitelná

**ID:** `SYMBOL-1639fdd3e8592049` · **Funkce:** `2991–2995` · **Původní název:** `test_portion_unit_is_accepted_and_optional`

**Příprava:** Payload bez jednotky a s `portion_unit="g"`.

**Požadovaný assert contract:** `portion_unit is None` a `== "g"`.

**Meze:** Neplatné jednotky řeší oddíl I4. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-b46fef155b68a2f9"></a>
##### 138. Slovníkový detail HTTP chyby se rozbalí

**ID:** `SYMBOL-b46fef155b68a2f9` · **Funkce:** `2998–3024` · asynchronní · **Původní název:** `test_http_error_with_dict_detail_reaches_the_client_readable`

**Příprava:** Pokus o `import main`; při výjimce `pytest.skip`. Volání [`http_exception_handler`](../backend/zivotni-cyklus.md#symbol-89498097899a41dc) se 422 a slovníkem a s 401 a řetězcem `invalid_api_key`.

**Požadovaný assert contract:** Tělo 422 má `error == "carbs_over_user_limit"`, `message == "Zkontroluj porci."` a `status_code == 422`. Tělo 401 je přesně `{"error": "invalid_api_key", "status_code": 401}`.

**Meze:** Případ se může přeskočit, pokud `main` nejde importovat; komentář uvádí požadavek Pythonu 3.12. Zde nespuštěno. Vazba: bez medicínské hodnoty; jde o text, formát nebo kód chyby.

#### I. Meze množství porce (INCIDENT-PORTION #5)

<a id="symbol-29f30920d7ac2198"></a>
##### 139. Pevné meze množství porce

**ID:** `SYMBOL-29f30920d7ac2198` · **Funkce:** `3044–3051` · **Původní název:** `test_incident_portion5_limits_are_pinned`

**Příprava:** Bez přípravy; čte konstanty routeru a služby.

**Požadovaný assert contract:** `PORTIONS_MIN_VALUE == 0.01`, `PORTIONS_ABSOLUTE_MAX == 2000.0`, `bcs.PORTION_MULTIPLIER_MAX == 20.0` a `PORTIONS_ABSOLUTE_MAX > 300.0`.

**Meze:** Jednotky g/ml uvádí jen komentář. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-bfd6632f0be9d8a1"></a>
##### 140. Meze porce odpovídají schématu jídelní události

**ID:** `SYMBOL-bfd6632f0be9d8a1` · **Funkce:** `3054–3071` · **Původní název:** `test_portion_limits_mirror_the_meal_event_contract`

**Příprava:** Import `schemas.meal_event.MealEventCreate`; z metadat pole `portion_value` se vyberou atributy `ge` a `le`.

**Požadovaný assert contract:** `bounds == {"ge": 0.01, "le": 2000.0}`, `PORTIONS_MIN_VALUE == ge` a `PORTIONS_ABSOLUTE_MAX == le`.

**Meze:** Schéma `MealEventCreate` se zde v produkci nečetlo. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-132f926cf8325071"></a>
##### 141. 300 g čokolády schéma přijme

**ID:** `SYMBOL-132f926cf8325071` · **Funkce:** `3076–3081` · **Původní název:** `test_chocolate_300_g_is_accepted_by_the_schema`

**Příprava:** Payload s porcí 300,0 „g“ a sacharidy 159 g.

**Požadovaný assert contract:** `portions == 300.0` a `portion_unit == "g"`.

**Meze:** Výpočet dávky zde neprobíhá. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-26d7004221517fa4"></a>
##### 142. Schéma přijme celý gramový rozsah katalogu

**ID:** `SYMBOL-26d7004221517fa4` · **Funkce:** `3085–3088` · **Dekorátor:** ř. 3084 · **Původní název:** `test_schema_accepts_the_whole_gram_range_of_the_users_catalogue`

**Příprava:** Parametrizace porce 10, 100, 200, 300 a 1000.

**Požadovaný assert contract:** `portions` se rovná vstupu.

**Meze:** Tvrzení o katalogu uživatele je výklad docstringu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-f6dd028e84fe55ce"></a>
##### 143. Router vrátí dávku pro 300 g čokolády

**ID:** `SYMBOL-f6dd028e84fe55ce` · **Funkce:** `3091–3132` · asynchronní · **Původní název:** `test_router_returns_a_dose_for_300_g_of_chocolate_not_a_422`

**Příprava:** Náhrady s IOB 0 U. FakeDb s 10 výsledky: router profil `None`, router katalog (300 g, 159 g sacharidů) a 8 výsledků jako ve frontě ICR, s ruční ICR 10,0 g/U. Volání routeru [`suggest`](../backend/bolus-router.md#symbol-01d58fd0d24d7ca3) s `SuggestRequest` (jídlo 7, 300 g, 159 g, CGM 6,0 mmol/l, IOB 0 U, čerstvá CGM), prázdnými hlavičkami a uživatelem 1.

**Požadovaný assert contract:** `suggested_dose == 15.9` U (komentář 159 g ÷ ICR 10), `portion_multiplier == 1.0`, `portion_basis == "catalog"`, `G_portion_unresolved` ani `G_carbs_catalog_mismatch` nejsou v ochranách, `dose_limited["limited"] is False` a `remaining == 0`.

**Meze:** Router se volá jako funkce, ne přes HTTP. Doplňky routeru mimo tyto klíče nekontroluje. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-ICR](../../medicina/isf.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

#### I2. Poměr ke katalogové porci

<a id="symbol-7b97261e68013a61"></a>
##### 144. Dvojnásobek i desetinásobek porce je povolen

**ID:** `SYMBOL-7b97261e68013a61` · **Funkce:** `3137–3146` · **Původní název:** `test_amount_equal_to_many_catalogue_portions_is_still_allowed`

**Příprava:** 600 g proti 300 g a 100 g proti 10 g.

**Požadovaný assert contract:** `(2.0, "catalog")` a `(10.0, "catalog")`.

**Meze:** Hranici 20× řeší další případ. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-428a529ddca2bf31"></a>
##### 145. Násobitel přesně 20× projde

**ID:** `SYMBOL-428a529ddca2bf31` · **Funkce:** `3149–3155` · **Původní název:** `test_multiplier_exactly_at_the_limit_passes`

**Příprava:** 6000 g proti 300 g.

**Požadovaný assert contract:** `(multiplier, basis) == (bcs.PORTION_MULTIPLIER_MAX, "catalog")`.

**Meze:** Hodnotu 20,001× z docstringu netestuje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-1e77890f8620cb9b"></a>
##### 146. Množství daleko nad katalogem: bez násobitele

**ID:** `SYMBOL-1e77890f8620cb9b` · **Funkce:** `3158–3172` · **Původní název:** `test_amount_far_above_the_catalogue_portion_is_fail_closed`

**Příprava:** 300 „ks“ proti 1 ks a `PORTIONS_ABSOLUTE_MAX` g proti 10 g.

**Požadovaný assert contract:** Oba výsledky `(None, "portion_over_catalog_multiple")`.

**Meze:** Souvislost se 400 U je výklad docstringu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-78918c7e3b173304"></a>
##### 147. Důvod překročeného násobku má český text

**ID:** `SYMBOL-78918c7e3b173304` · **Funkce:** `3175–3181` · **Původní název:** `test_portion_over_catalog_multiple_has_a_czech_explanation`

**Příprava:** Překlady `bolus.portion_unresolved.reason.portion_over_catalog_multiple` a `bolus.portion_unresolved.v1` s tímto důvodem.

**Požadovaný assert contract:** Důvod obsahuje `porce` a `jednotku`; zpráva obsahuje `Nedoporučuji dávku` a `katalogu`.

**Meze:** Jen česká lokalizace. Vazba: bez medicínské hodnoty; jde o text, formát nebo kód chyby.

<a id="symbol-23c0fa95b0c48a26"></a>
##### 148. Absurdní násobitel se k dávce nedostane

**ID:** `SYMBOL-23c0fa95b0c48a26` · **Funkce:** `3184–3201` · asynchronní · **Původní název:** `test_absurd_multiplier_never_reaches_the_meal_dose`

**Příprava:** Jen náhrada serverového IOB 0 U; FakeDb s jediným výsledkem (směsný inzulin 0). `PORTIONS_ABSOLUTE_MAX` „ks“ proti 1 ks.

**Požadovaný assert contract:** `suggested_dose is None`, `G_portion_unresolved` v ochranách, zpráva obsahuje `mnohonásobkem vaší běžné porce` a `remaining == 0`.

**Meze:** Komentář U6-9 (13. 10. 2026) uvádí přechod textů na vykání. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-1bf68c5b2885a4e8"></a>
##### 149. Zablokovaný násobitel: větev sacharidů funguje

**ID:** `SYMBOL-1bf68c5b2885a4e8` · **Funkce:** `3204–3234` · asynchronní · **Původní název:** `test_blocked_multiplier_still_lets_the_carb_branch_work`

**Příprava:** Náhrady s IOB 0 U; FakeDb s 8 výsledky (pět `_proto(4.0)`, ICR 10,0 g/U). 300 „ks“ proti 1 ks, sacharidy 50 g.

**Požadovaný assert contract:** `G_portion_unresolved` v ochranách, `suggested_dose == 5.0` U (komentář 50 g ÷ ICR 10) a `remaining == 0`.

**Meze:** Strop sacharidů 500/2000 g uvádí jen docstring. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md), [CALC-ICR](../../medicina/isf.md).

#### I3. Absolutní mez schématu

<a id="symbol-e3fc125f01409936"></a>
##### 150. Množství 100000 odmítne s českou hláškou

**ID:** `SYMBOL-e3fc125f01409936` · **Funkce:** `3239–3249` · **Původní název:** `test_absurd_amount_is_rejected_with_a_czech_actionable_message`

**Příprava:** Porce 100000 v `SuggestRequest`.

**Požadovaný assert contract:** Text chyby obsahuje `100000`, `2000`, `porci` a `jednotku`, neobsahuje `Input should be` a typ první chyby je `portions_over_absolute_limit`.

**Meze:** Celé znění neporovnává. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-e54c4d462e0bf276"></a>
##### 151. Nulové nebo záporné množství česky

**ID:** `SYMBOL-e54c4d462e0bf276` · **Funkce:** `3253–3258` · **Dekorátor:** ř. 3252 · **Původní název:** `test_zero_or_negative_amount_message_is_czech`

**Příprava:** Parametrizace porce 0,0; −3,0 a 0,009.

**Požadovaný assert contract:** Text obsahuje `Množství porce musí být alespoň 0.01` a typ chyby je `portions_not_positive`.

**Meze:** Bez docstringu. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-30bf6eeb74f92458"></a>
##### 152. Nekonečné množství i NaN schéma odmítne

**ID:** `SYMBOL-30bf6eeb74f92458` · **Funkce:** `3262–3265` · **Dekorátor:** ř. 3261 · **Původní název:** `test_non_finite_amount_is_rejected_before_any_arithmetic`

**Příprava:** Parametrizace `nan` a `inf`.

**Požadovaný assert contract:** Typ chyby `portions_not_finite`.

**Meze:** Bez docstringu; text nekontroluje. Vazba: [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

#### I4. České validační hlášky

<a id="symbol-7c898d1a59ba7715"></a>
##### 153. Chyba meze pole je česky a nese hodnotu i mez

**ID:** `SYMBOL-7c898d1a59ba7715` · **Funkce:** `3277–3291` · **Původní název:** `test_field_limit_error_is_czech_and_carries_value_and_limit`

**Příprava:** `_described(current_cgm=99.0)` (výstup [`describe_validation_errors`](../backend/validacni-hlasky.md#symbol-aa6bc8109342ad17)).

**Požadovaný assert contract:** `field == "current_cgm"`, `constraint == "less_than_equal"`, `limit == 30.0`, `value == 99.0`; zpráva obsahuje `Aktuální glykémie`, `99`, `30`, `mmol/L` a `dávka inzulinu`, ne `Input should`.

**Meze:** Jen horní mez glykémie. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-c3d92702b9f17d12"></a>
##### 154. Chyba dolní meze IOB česky

**ID:** `SYMBOL-c3d92702b9f17d12` · **Funkce:** `3294–3301` · **Původní název:** `test_field_lower_bound_error_is_czech`

**Příprava:** `_described(current_iob=-2.0)`.

**Požadovaný assert contract:** `constraint == "greater_than_equal"`, `limit == 0.0`; zpráva obsahuje `-2`, `0` a `IOB`, ne `Input should`.

**Meze:** Jen IOB. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-504552f2f885b747"></a>
##### 155. Chybějící povinné pole česky

**ID:** `SYMBOL-504552f2f885b747` · **Funkce:** `3304–3314` · **Původní název:** `test_missing_required_field_is_reported_in_czech`

**Příprava:** `SuggestRequest(meal_id=1)` bez glykémie, popis přes `describe_validation_errors`.

**Požadovaný assert contract:** `field == "current_cgm"`, `constraint == "missing"`, zpráva obsahuje `chybí` a ne `Field required`, `value is None`.

**Meze:** Komentář: celé tělo požadavku se do chyby nevrací. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-32c2e04c4159f643"></a>
##### 156. Chyba naivního času vysvětlí zónu

**ID:** `SYMBOL-32c2e04c4159f643` · **Funkce:** `3317–3322` · **Původní název:** `test_naive_timestamp_error_explains_the_time_zone_in_czech`

**Příprava:** `_described(current_cgm_timestamp=…)` s naivním časem.

**Požadovaný assert contract:** `constraint == "timezone_aware"`, zpráva obsahuje `časovou zónu` a `ISO 8601`, ne `Input should`.

**Meze:** Bez docstringu. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-37bbc823143c6e9b"></a>
##### 157. Nečíselná porce česky

**ID:** `SYMBOL-37bbc823143c6e9b` · **Funkce:** `3325–3329` · **Původní název:** `test_unparseable_number_is_reported_in_czech`

**Příprava:** `_described(portions="hodne")`.

**Požadovaný assert contract:** `constraint == "float_parsing"` a zpráva obsahuje `není platné číslo`, ne `Input should`.

**Meze:** Bez docstringu. Vazba: bez medicínské hodnoty; jde o text, formát nebo kód chyby.

<a id="symbol-8e9b7de39b7ffbbc"></a>
##### 158. Vlastní hláška validátoru má přednost

**ID:** `SYMBOL-8e9b7de39b7ffbbc` · **Funkce:** `3332–3340` · **Původní název:** `test_own_validator_message_wins_over_the_generic_translation`

**Příprava:** `_described` se sacharidy `CARBS_ABSOLUTE_MAX_G + 1` a s porcí 100000.

**Požadovaný assert contract:** Sacharidy: zpráva obsahuje `bezpečnostní strop` a `constraint == "value_error"`. Porce: `constraint == "portions_over_absolute_limit"`, `limit == PORTIONS_ABSOLUTE_MAX` a zpráva obsahuje `2000`.

**Meze:** Jen dva validátory. Vazba: [CALC-DAVKA](../../medicina/davka.md), [CALC-PORCE-HISTORIE](../../medicina/porce-a-historie-davky.md).

<a id="symbol-4445830e9f1c2814"></a>
##### 159. Žádná anglická hláška Pydantic

**ID:** `SYMBOL-4445830e9f1c2814` · **Funkce:** `3359–3369` · **Dekorátor:** ř. 3343–3358 · **Původní název:** `test_no_english_pydantic_text_ever_reaches_the_user`

**Příprava:** Parametrizace 14 payloadů (meze glykémie, IOB a jídla, vlastní validátory porce a sacharidů, špatné typy, délka jednotky, počet dávek, naivní čas).

**Požadovaný assert contract:** Zpráva žádného payloadu neobsahuje `Input should`, `Field required`, `Value error,`, `valid number` ani `String should` a `constraint` není prázdný.

**Meze:** Kontrakt platí jen pro těchto 14 vstupů, ne pro „žádnou“ chybu obecně, jak říká docstring. Vazba: bez medicínské hodnoty; jde o text, formát nebo kód chyby.

<a id="symbol-13e1c24a30ddb4a1"></a>
##### 160. Handler validace vrací češtinu i strojový kód

**ID:** `SYMBOL-13e1c24a30ddb4a1` · **Funkce:** `3372–3424` · asynchronní · **Původní název:** `test_validation_handler_returns_the_czech_message_and_a_machine_code`

**Příprava:** Pokus o `import main`, při výjimce `pytest.skip`. Tři volání [`validation_error_handler`](../backend/zivotni-cyklus.md#symbol-9595a30beedb6aa6) s chybami z porce 100000, glykémie 99 a porce `nan`.

**Požadovaný assert contract:** Porce 100000: stav 422, `error == "validation_error"`, `field == "portions"`, `constraint == "portions_over_absolute_limit"`, `limit == PORTIONS_ABSOLUTE_MAX`, zpráva s `2000` a `100000` bez `Input should`, neprázdný seznam `detail`. Glykémie 99: `less_than_equal`, `limit == 30.0`, `Aktuální glykémie`. `nan`: tělo bez `NaN` a `Infinity` a `constraint == "portions_not_finite"`.

**Meze:** Může se přeskočit, pokud `main` nejde importovat. Zde nespuštěno. Vazba: [CALC-DAVKA](../../medicina/davka.md).

<a id="symbol-59aa50d71092fa16"></a>
##### 161. Nekonečné hodnoty se do JSON nedostanou

**ID:** `SYMBOL-59aa50d71092fa16` · **Funkce:** `3427–3435` · **Původní název:** `test_non_finite_values_never_leak_into_the_json_body`

**Příprava:** Přímá volání [`jsonable`](../backend/validacni-hlasky.md#symbol-8eb4f16bb8c4f4da).

**Požadovaný assert contract:** `inf` → `"inf"`, `nan` → `"nan"`, 3,5 → 3,5, `None` → `None`, `datetime(2026, 7, 31, 12, 0)` → `"2026-07-31 12:00:00"`.

**Meze:** Jiné typy nezkouší. Vazba: bez medicínské hodnoty; jde o text, formát nebo kód chyby.

### Vlastní pomocné definice a lifecycle

<a id="pymodule-backend-tests-test-bolus-golden"></a>
#### Modul jako celek

**ID:** `LOCAL:PYMODULE:backend/tests/test_bolus_golden.py` · **Umístění:** `1–3476` · **Role:** registrační kořen

Pytest modul jako kořen sběru. Nemá `pytestmark`. Importuje `services.dose_enrichment`, `services.meal_protocol_service` (jako `mps`), z `routers.bolus_calculator` konstanty `CARBS_ABSOLUTE_MAX_G`, `CARBS_DEFAULT_MAX_G`, `PORTIONS_ABSOLUTE_MAX`, `PORTIONS_MIN_VALUE`, schémata `ConfirmRequest`, `SuggestRequest` a funkci `_enforce_carbs_limit`, dále modul routeru (`bc_router`), `HTTPException`, `ValidationError`, službu `services.bolus_calculator_service` (jako `bcs`), `translator`, `describe_validation_errors` a `PRAGUE_TZ`. Konstanty modulu: `_TR = translator("cs")` (ř. 80) a `_NOW` = 31. 7. 2026 12:00 UTC (ř. 453). 74 asynchronních případů nemá dekorátor; spustí je jen konfigurace `asyncio_mode = auto` v `backend/pytest.ini`. Podle téže konfigurace (`python_classes = Test*`) se třídy `FakeResult` a `FakeDb` nesbírají. Docstring popisuje sekce A až G a tři opravené nálezy NALEZ-1 až NALEZ-3 a doporučuje příkaz spuštění; je to projektový pokyn, ne zde provedený běh. Tvrzení, že testy byly ověřeny „čtením a spuštěním“, je tvrzení autora testu. Docstring zmiňuje označení `xfail`; v souboru žádné `xfail` není. Sekce H, I a doplněk K-DST-1 v přehledu docstringu chybí. Část docstringu s regulatorním označením se nepřebírá. Dva případy volají `pytest.skip`, pokud nejde importovat `main`. Modul definuje dvě fixture: session [`setup_schema`](#symbol-dc7b604a93a9ce55) bez akce, která pro modul nahrazuje stejnojmennou fixture z `conftest.py`, a autouse [`bez_vypocteneho_isf`](#symbol-060fa0740fe19791), která platí pro všech 161 případů i pro nový symbol mimo evidenci.

<a id="symbol-dc7b604a93a9ce55"></a>
#### `setup_schema`

**ID:** `SYMBOL-dc7b604a93a9ce55` · **Umístění:** `85–87` · **Role:** pomocná definice

Fixture `@pytest.fixture(scope="session")` (dekorátor na ř. 84) se jménem session fixture z `backend/tests/conftest.py`. Jen `yield`, nic nepřipravuje. Pro tento modul tak nahrazuje přípravu PostgreSQL z `conftest.py`; co původní fixture dělá, se zde nečetlo (podle docstringu modulu PG setup).  Jako parametr ji vyžaduje 0 z 161 případů.

<a id="symbol-baaf77b554934460"></a>
#### `prazdny_odhad_isf`

**ID:** `SYMBOL-baaf77b554934460` · **Umístění:** `99–106` · **Role:** pomocná definice

Vrátí `isf_service.IsfOdhad` bez korekcí: všechny bloky `_uroven([], MIN_KOREKCI_BLOK)`, den `_uroven([], MIN_KOREKCI_DEN)`, okamžik teď v UTC a `ODHAD_OKNO_DNI`. Importuje `services.isf_service` uvnitř funkce. Bez vedlejších účinků. Hodnoty konstant `isf_service` se zde nečetly. Žádný případ ho přímo nevolá (0 z 161); dále `bez_vypocteneho_isf`, `_odhad_isf`, `bez_vypocteneho_isf._nic`.

<a id="symbol-060fa0740fe19791"></a>
#### `bez_vypocteneho_isf`

**ID:** `SYMBOL-060fa0740fe19791` · **Umístění:** `110–116` · **Role:** pomocná definice

Autouse fixture (dekorátor `@pytest.fixture(autouse=True)` na ř. 109). Přes `monkeypatch` nahradí `bcs._nacti_vypocteny_isf` vnořenou funkcí `_nic`, takže kalkulačka dostane blok „odpoledne“ a dva prázdné odhady ISF bez dotazu do FakeDb. Podle pytest se aktivuje u každého testu tohoto modulu; případy s `_vypocteny` ji v těle přepíší. Komentář nad ní odkazuje na rozhodnutí K5-2 a na jiný modul s výběrem podle bloku. Jako parametr ji vyžaduje 0 z 161 případů; působí jako autouse a 2 případy ji přepíšou přes `_vypocteny`.

<a id="symbol-76d065807d094116"></a>
#### `FakeResult`

**ID:** `SYMBOL-76d065807d094116` · **Umístění:** `123–143` · **Role:** pomocná definice

Náhrada výsledku `await db.execute(...)`. Drží připravené odpovědi pro `scalars().all()`, `scalar()`, `scalar_one_or_none()` a `fetchone()`. Vlastní logiku dotazu nemá. Pytest ji jako test nesbírá (`python_classes = Test*`). Instanci vytváří 64 z 161 případů; dále `_incident_db`.

<a id="symbol-7baa60b055d6046f"></a>
#### `FakeResult.__init__`

**ID:** `SYMBOL-7baa60b055d6046f` · **Umístění:** `126–131` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-76d065807d094116)

Jen klíčové argumenty `scalars_all=None`, `scalar=None`, `fetchone=None`, `scalar_one_or_none=None`. Chybějící `scalars_all` nahradí prázdným seznamem, ostatní uloží beze změny.

<a id="symbol-6ed675e7c5482a3e"></a>
#### `FakeResult.scalars`

**ID:** `SYMBOL-6ed675e7c5482a3e` · **Umístění:** `133–134` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-76d065807d094116)

Vrátí `SimpleNamespace` s atributem `all`, což je vnořená lambda vracející kopii seznamu. Napodobuje `result.scalars().all()`; volá ji testovaná služba, testy přímo ne.

<a id="symbol-c79e33198b958460"></a>
#### `FakeResult.scalar`

**ID:** `SYMBOL-c79e33198b958460` · **Umístění:** `136–137` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-76d065807d094116)

Vrátí uložený skalár. Ve frontách nese počty (směsný inzulin, G10, změněné dávky), ruční ICR, návrh, dávku k párování nebo nejnovější CGM.

<a id="symbol-67a2db0f11e6195e"></a>
#### `FakeResult.scalar_one_or_none`

**ID:** `SYMBOL-67a2db0f11e6195e` · **Umístění:** `139–140` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-76d065807d094116)

Vrátí uloženou hodnotu `scalar_one_or_none`. Ve frontách nese jídelní událost při potvrzení a profil v případu routeru.

<a id="symbol-59bfe57a8ecbc74b"></a>
#### `FakeResult.fetchone`

**ID:** `SYMBOL-59bfe57a8ecbc74b` · **Umístění:** `142–143` · **Role:** pomocná definice · **Vlastník:** [`FakeResult`](#symbol-76d065807d094116)

Vrátí uložený řádek `fetchone`. Ve frontách nese profil z `_profile_row` nebo katalog jídla v případu routeru.

<a id="symbol-c3069aea97ea71d6"></a>
#### `FakeDb`

**ID:** `SYMBOL-c3069aea97ea71d6` · **Umístění:** `146–190` · **Role:** pomocná definice

Náhrada asynchronní DB session. Vrací připravené `FakeResult` v pořadí volání `execute`, zachycuje příkazy, přidané objekty a commit. SQL nespouští. Docstring říká, že `remaining` musí být na konci 0; vynucuje to jen případ, který `db.remaining == 0` výslovně asertuje, nebo `execute` při vyčerpané frontě. Pytest ji jako test nesbírá. Instanci vytváří 68 z 161 případů; dále `_incident_db`.

<a id="symbol-77b9730a08e38184"></a>
#### `FakeDb.__init__`

**ID:** `SYMBOL-77b9730a08e38184` · **Umístění:** `155–163` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Vstup: posloupnost výsledků, uloží její kopii. Nastaví `consumed = 0`, `added = []`, `committed = False` a `statements = []` pro zachycené příkazy.

<a id="symbol-02aa16a584c7c135"></a>
#### `FakeDb.execute`

**ID:** `SYMBOL-02aa16a584c7c135` · **Umístění:** `165–173` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Asynchronní. Při prázdné frontě vyvolá `AssertionError` se zprávou o počtu spotřebovaných výsledků. Jinak zvýší `consumed`, uloží první poziční argument (příkaz) do `statements` a odebere a vrátí první výsledek. Mění stav fronty.

<a id="symbol-8e42f49fa43b1eb0"></a>
#### `FakeDb.add`

**ID:** `SYMBOL-8e42f49fa43b1eb0` · **Umístění:** `175–176` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Přidá objekt do `added`. Tak test vidí uložený návrh (`added[0]`).

<a id="symbol-7eacba994fee7282"></a>
#### `FakeDb.commit`

**ID:** `SYMBOL-7eacba994fee7282` · **Umístění:** `178–179` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Asynchronní; nastaví `committed = True`.

<a id="symbol-ff152330672a25d9"></a>
#### `FakeDb.flush`

**ID:** `SYMBOL-ff152330672a25d9` · **Umístění:** `181–182` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Asynchronní; nedělá nic.

<a id="symbol-3d794b854073a767"></a>
#### `FakeDb.refresh`

**ID:** `SYMBOL-3d794b854073a767` · **Umístění:** `184–186` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Asynchronní; objektu bez `id` nastaví `id = 999`, jinak nic.

<a id="symbol-2f76d35363614749"></a>
#### `FakeDb.remaining`

**ID:** `SYMBOL-2f76d35363614749` · **Umístění:** `189–190` · **Role:** pomocná definice · **Vlastník:** [`FakeDb`](#symbol-c3069aea97ea71d6)

Vlastnost (`@property` na ř. 188): počet nespotřebovaných výsledků. Asertuje ji 43 z 161 případů.

<a id="symbol-161448da39195723"></a>
#### `_proto`

**ID:** `SYMBOL-161448da39195723` · **Umístění:** `195–200` · **Role:** pomocná definice

Vstup `amount` (U) a `linked=True`. Vrátí `SimpleNamespace` s jedinou akcí `{"type": "bolus", "amount": amount}`, při `linked` navíc `linked_to = "this_meal"`. Představuje úspěšný protokol jídla bez záznamu porce. Přímo ho volá 18 z 161 případů; dále `_incident_db`.

<a id="symbol-49859818c7a0cf18"></a>
#### `_profile_row`

**ID:** `SYMBOL-49859818c7a0cf18` · **Umístění:** `203–209` · **Role:** pomocná definice

Klíčové vstupy s výchozími hodnotami: ruční ISF 2,0 mmol/l/U, cíl po jídle 6,0 mmol/l, pásmo 4,0–8,0 mmol/l. Vrátí `SimpleNamespace` řádku profilu ve tvaru, jak ho podle docstringu čte `_get_correction_params`. Přímo ho volá 31 z 161 případů; dále `_incident_db`.

<a id="symbol-d655d7d52dd1086e"></a>
#### `_tdd_doses`

**ID:** `SYMBOL-d655d7d52dd1086e` · **Umístění:** `212–236` · **Role:** pomocná definice

Vstupy: denní množství (U), počet dní a typ inzulinu (výchozí `rapid`). Pro každý den i vytvoří jednu dávku v 12:00 místního času Prahy dne „dnes − 1 − i“, takže leží jen v uzavřených dnech. Docstring popisuje opravy K-DST-1 (30. 10. 2026) a K-Z133-1 (3. 11. 2026): mění se umístění dat, ne očekávané TDD ani počty dní. Funkce čte `datetime.now(PRAGUE_TZ)`. Délka těla se proti zmrazenému rozsahu změnila (viz Rozsah). Přímo ho volá 4 z 161 případů: [`test_rule_of_100_fallback_needs_enough_days_of_data`](#symbol-a94b85addc2d8def), [`test_icr_rule_500_fallback_needs_enough_days_of_data`](#symbol-b0d9cc6032065a3d), [`test_golden_icr_branch_with_non_default_profile`](#symbol-7e438930872ff4c9), [`test_high_iob_in_icr_branch_recommends_carbs_instead_of_insulin`](#symbol-a5c9044120a5abee) a nový symbol mimo universe (viz níže).

<a id="symbol-a325859e3de5dfb6"></a>
#### `_no_pizza`

**ID:** `SYMBOL-a325859e3de5dfb6` · **Umístění:** `239–244` · **Role:** pomocná definice

Asynchronní náhrada `mps.detect_delayed_absorption` s libovolnými klíčovými argumenty; vždy vrátí `{"detected": False}`. Komentář: kontext porce kvůli druhé dávce se jen spolkne, golden testy ověřují první dávku. Jako náhradu ho dosazuje 30 z 161 případů.

<a id="symbol-9c5e8018af0aee60"></a>
#### `_server_iob`

**ID:** `SYMBOL-9c5e8018af0aee60` · **Umístění:** `247–253` · **Role:** pomocná definice

Vstup: hodnota IOB (U). Vrátí asynchronní vnořenou funkci `_inner`, která místo `bcs._compute_server_iob` vrací tuto hodnotu. Docstring: izoluje serverový IOB, model IOB testuje jiný modul. Přímo ho volá 53 z 161 případů.

<a id="symbol-6f910c43cbc0bb2a"></a>
#### `_fresh_cgm_ts`

**ID:** `SYMBOL-6f910c43cbc0bb2a` · **Umístění:** `256–258` · **Role:** pomocná definice

Vrátí čas teď v UTC minus 2 min, tedy uvnitř 15minutového okna čerstvosti. Přímo ho volá 54 z 161 případů.

<a id="symbol-8b6b2294a686ce31"></a>
#### `_odhad_isf`

**ID:** `SYMBOL-8b6b2294a686ce31` · **Umístění:** `641–656` · **Role:** pomocná definice

Klíčové vstupy: název bloku (výchozí „vecer“), ISF a počet korekcí bloku a dne. Vychází z `prazdny_odhad_isf()`; při kladném počtu nahradí blok nebo den úrovní `IsfUroven` s `pouzitelny` podle porovnání s `MIN_KOREKCI_BLOK`, resp. `MIN_KOREKCI_DEN`. Vrátí nový `IsfOdhad`. Bez DB. Přímo ho volá 2 z 161 případů: [`test_computed_isf_requires_at_least_five_samples`](#symbol-88f4a14049d6601a), [`test_k5_2_computed_whole_day_beats_manual`](#symbol-3b347bf0632b2ee7).

<a id="symbol-36ae2d522bd7a1ea"></a>
#### `_vypocteny`

**ID:** `SYMBOL-36ae2d522bd7a1ea` · **Umístění:** `659–662` · **Role:** pomocná definice

Vstupy `monkeypatch`, blok a odhad. Nahradí `bcs._nacti_vypocteny_isf` vnořenou funkcí `_f`, která vrací blok a dvakrát tentýž odhad. Přepíše tak autouse `bez_vypocteneho_isf`. Přímo ho volá 2 z 161 případů: [`test_computed_isf_requires_at_least_five_samples`](#symbol-88f4a14049d6601a), [`test_k5_2_computed_whole_day_beats_manual`](#symbol-3b347bf0632b2ee7).

<a id="symbol-c45759ded6591522"></a>
#### `_suggestion`

**ID:** `SYMBOL-c45759ded6591522` · **Umístění:** `1412–1423` · **Role:** pomocná definice

Klíčové vstupy s výchozími hodnotami: potvrzená dávka `None`, návrh 5,5 U, CGM 8,0 mmol/l, IOB 1,5 U, stáří 0 min, odchylka `None`. Vrátí `SimpleNamespace` návrhu s `id=42`, `created_at` = teď v UTC minus stáří a `meal_protocol_id=None`. Přímo ho volá 24 z 161 případů.

<a id="symbol-313e7c3c8d4d8102"></a>
#### `_compiled`

**ID:** `SYMBOL-313e7c3c8d4d8102` · **Umístění:** `1665–1670` · **Role:** pomocná definice

Vstup: SQLAlchemy příkaz. Vrátí řetězec `stmt.compile(compile_kwargs={"literal_binds": True})` s dosazenými hodnotami. Docstring: FakeDb SQL nespouští, proto se podmínky revalidace hlídají textem. Přímo ho volá 3 z 161 případů: [`test_confirm_dose_check_excludes_own_dose_prime_and_deleted`](#symbol-1fd62eb6016d9326), [`test_confirm_cgm_check_reads_newest_value_not_row_count`](#symbol-cc480d2ca05427bd), [`test_confirm_cgm_window_anchor_cannot_be_widened_by_the_client`](#symbol-e80ccca62494b71d).

<a id="symbol-e284bf023a4abe4b"></a>
#### `_valid_suggest_payload`

**ID:** `SYMBOL-e284bf023a4abe4b` · **Umístění:** `2022–2025` · **Role:** pomocná definice

Vrátí slovník `{"meal_id": 10, "current_cgm": 8.0}` doplněný o zadané klíčové přepisy. Přímo ho volá 17 z 161 případů; dále `_described`.

<a id="symbol-0e76096d3ba91d98"></a>
#### `_proto_at`

**ID:** `SYMBOL-0e76096d3ba91d98` · **Umístění:** `2342–2347` · **Role:** pomocná definice

Vstupy `amount` (U) a `portions`. Vrátí protokol se dvěma akcemi: bolus s `linked_to = "this_meal"` a jídlo „Musli“ s porcí, při které dávka vznikla. Přímo ho volá 3 z 161 případů: [`test_incident_with_real_history_returns_the_dose_that_actually_worked`](#symbol-3512af651c8f9c6b), [`test_double_portion_of_the_same_meal_doubles_the_dose`](#symbol-a975e6fe8523c3b8), [`test_g12_blocks_an_order_of_magnitude_jump_over_real_history`](#symbol-36eea5f8b6502c03).

<a id="symbol-7734a1df5e22bd33"></a>
#### `_incident_db`

**ID:** `SYMBOL-7734a1df5e22bd33` · **Umístění:** `2350–2360` · **Role:** pomocná definice

Vrátí novou FakeDb se standardní frontou MIDI pro historii 4 U: směsný inzulin 0, pět `_proto(4.0)`, výchozí profil, sonda 0, prázdné TDD, G10 0 a prázdná historie. Přímo ho volá 4 z 161 případů: [`test_incident_2026_07_04_musli_100g_no_longer_produces_400_units`](#symbol-bc83471675414aba), [`test_g12_does_not_block_a_legitimately_large_meal`](#symbol-adcf2857c6b25fa2), [`test_no_cap_means_no_scary_warning`](#symbol-92635f2806021fa2), [`test_low_cgm_reduction_reaches_the_user_end_to_end`](#symbol-04491f906936e8a0).

<a id="symbol-e1250344866499d3"></a>
#### `_described`

**ID:** `SYMBOL-e1250344866499d3` · **Umístění:** `3270–3274` · **Role:** pomocná definice

Klíčové přepisy payloadu. Ověří, že `SuggestRequest` vyvolá `ValidationError` (jinak selže uvnitř `pytest.raises`), a vrátí `describe_validation_errors(exc.value.errors())`, tedy popis první chyby, jak ho podle docstringu dostane klient. Přímo ho volá 6 z 161 případů: [`test_field_limit_error_is_czech_and_carries_value_and_limit`](#symbol-7c898d1a59ba7715), [`test_field_lower_bound_error_is_czech`](#symbol-c3d92702b9f17d12), [`test_naive_timestamp_error_explains_the_time_zone_in_czech`](#symbol-32c2e04c4159f643), [`test_unparseable_number_is_reported_in_czech`](#symbol-37bbc823143c6e9b), [`test_own_validator_message_wins_over_the_generic_translation`](#symbol-8e9b7de39b7ffbbc), [`test_no_english_pydantic_text_ever_reaches_the_user`](#symbol-4445830e9f1c2814).

## Dohledatelnost vnořených callbacků

Vnořené callbacky nejsou samostatné test cases. Každý má původní ID a vlastníka s vlastní kotvou na této stránce.

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-4d66e71abddb1480"></a>`SYMBOL-4d66e71abddb1480` · `114–115` | `bez_vypocteneho_isf._nic`, náhrada `_nacti_vypocteny_isf` | [helper `bez_vypocteneho_isf`](#symbol-060fa0740fe19791) | Asynchronní; vstupy `db`, `user_id`, `now` ignoruje a vrací `("odpoledne", prazdny_odhad_isf(), prazdny_odhad_isf())`. |
| <a id="symbol-4e280df8efc5fea0"></a>`SYMBOL-4e280df8efc5fea0` · `134–134` | `FakeResult.scalars.lambda#1`, `scalars().all()` | [helper `FakeResult.scalars`](#symbol-6ed675e7c5482a3e) | Bez argumentů vrátí nový seznam z uložených `_scalars_all`. |
| <a id="symbol-ea939af973dbacbe"></a>`SYMBOL-ea939af973dbacbe` · `251–252` | `_server_iob._inner`, náhrada `_compute_server_iob` | [helper `_server_iob`](#symbol-9c5e8018af0aee60) | Asynchronní; vstupy `db`, `user_id` ignoruje a vrací zachycenou hodnotu IOB v U. |
| <a id="symbol-23306897db0041c8"></a>`SYMBOL-23306897db0041c8` · `660–661` | `_vypocteny._f`, náhrada `_nacti_vypocteny_isf` | [helper `_vypocteny`](#symbol-36ae2d522bd7a1ea) | Asynchronní; vstupy ignoruje a vrací `(blok, odhad, odhad)` zachycené z `_vypocteny`. |
| <a id="symbol-a01acc722d160060"></a>`SYMBOL-a01acc722d160060` · `1739–1740` | `test_confirm_normal_flow_inject_sync_confirm_reaches_dose_pairing._fake_link`, náhrada `set_dose_meal_link` | [případ `test_confirm_normal_flow_inject_sync_confirm_reaches_dose_pairing`](#symbol-b184ac10dd367ad0) | Asynchronní; připíše dvojici `(dose, meal_event)` do seznamu `calls` případu. Jinak nic. |
| <a id="symbol-6343ce9e0b31dcec"></a>`SYMBOL-6343ce9e0b31dcec` · `1970–1971` | `test_confirm_pairs_own_meal_event_with_latest_unlinked_dose._fake_link`, náhrada `set_dose_meal_link` | [případ `test_confirm_pairs_own_meal_event_with_latest_unlinked_dose`](#symbol-79a752f0194b3086) | Asynchronní; připíše dvojici `(dose, meal_event)` do seznamu `calls` případu. Jinak nic. |

## Nové symboly mimo zmrazenou evidenci

Tyto tři definice přibyly po zmrazení evidence 23. 10. 2026 (oprava K-DST-1, 30. 10. 2026). Nemají C1 klíč, nejsou součástí 199 identit a do C1 se nepočítají. Popisují se zde jen proto, aby stránka pokryla celý soubor.

<a id="novy-symbol-test-tdd-doses-dst-2026-10-30"></a>
### `test_tdd_doses_kazda_davka_jiny_mistni_den_i_pres_zmenu_casu_2026_10_30`

**Umístění:** `3453–3476` · **Dekorátor:** ř. 3443–3452 · **Druh:** synchronní parametrizovaný test, bez C1 klíče

**Příprava:** Pět sad parametrů `okamzik, dnu` (UTC): 26. 10. 2026 10:30 a 5 dní; 30. 10. 2026 10:30 a 7 dní; 30. 10. 2026 10:30 a 14 dní; 7. 11. 2026 10:30 a 14 dní; 29. 3. 2027 10:30 a 14 dní. `monkeypatch` nahradí `datetime` v tomto modulu třídou `_Zmrazeny`; pak se zavolá `_tdd_doses(40.0, dnu)`.

**Požadovaný assert contract:** [`daily_tdd_local`](../backend/isf.md#symbol-03e12726236d3b9d) vrátí přesně `dnu` místních dnů, [`avg_tdd_from_daily`](../backend/isf.md#symbol-1e6c5a40504cc879) dá `40.0` U za den, [`uzavrene_dny`](../backend/isf.md#symbol-e690432c46e82c22) s dneškem okamžiku v Praze a 14 dny vrátí tytéž dny a každá dávka leží před okamžikem.

**Meze:** Testuje jen testovací data helperu [`_tdd_doses`](#symbol-d655d7d52dd1086e), ne výpočet TDD v kalkulačce. Komentář nad testem popisuje dřívější selhání kolem změny času. Vazba: [CALC-TDD-FALLBACK](../../medicina/isf.md).

<a id="novy-symbol-test-tdd-doses-zmrazeny"></a>
### `_Zmrazeny`

**Umístění:** `3460–3463` · **Vlastník:** [nový test výše](#novy-symbol-test-tdd-doses-dst-2026-10-30) · bez C1 klíče

Lokální podtřída `datetime` uvnitř testu. Slouží jen k zmrazení „teď“ pro `_tdd_doses`.

<a id="novy-symbol-test-tdd-doses-zmrazeny-now"></a>
### `_Zmrazeny.now`

**Umístění:** `3462–3463` · **Dekorátor:** `@classmethod` na ř. 3461 · bez C1 klíče

Se zónou vrátí okamžik parametru převedený do této zóny, bez zóny týž okamžik jako naivní čas.

## Rozsah důkazu

Název testu se zde nečte šířeji než jeho aserce. Názvy jako „golden“ nebo „never“ popisují záměr autora testu; aserce platí jen pro uvedené vstupy. Popisy incidentů, rozhodnutí majitele a dřívějších stavů v docstringech jsou historické poznámky, ne výsledek této reference.

Řádky na této stránce jsou čerstvé z revize `472c9978d`. Zmrazená evidence z 23. 10. 2026 (pin `75c65be5757f…`, 3423 řádků) měla prvních 22 definic o řádek a zbylých 176 o 12 řádků výš; tělo se prodloužilo jen u `_tdd_doses`. Identita se ověřila podle souboru, kvalifikovaného jména a druhu; zmrazené rozsahy vede registr jen jako historii.

Přiřazení všech 199 existujících identit k případům, pomocným definicím, registraci a vnořeným callbackům zachovává doprovodná evidence modulů. Vnořené callbacky mají vlastní původní ID a přesného vlastníka. Nejde o plošné vyřazení testů ani o tvrzení, že helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh pytest, import aplikace do nástroje, databázi, HTTP klienta ani fixture `conftest.py`. Produkční služba kalkulačky, router, schémata, překlady a validační hlášky se zde nově nečetly; odkazy vedou na jejich přijaté reference. Pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
