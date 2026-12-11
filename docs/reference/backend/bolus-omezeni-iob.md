# Bolus: omezení, IOB, výzva k sacharidům a B+ — reference

[Reference](../README.md) · [Technický průchod](../../technika/bolus-omezeni-iob.md)

Vymezená další část bolusové služby: 11 vrchních definic, vnořená podmínka a řadicí lambda, celkem 13 karet. Původní těla byla prověřena 110 izolovanými kontrolami, včetně SQL/ORM v RAM SQLite s výslovnými nosiči. Celá orchestrace návrhu/potvrzení má samostatný rozsah.


**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `backend/services/bolus_calculator_service.py`

<a id="symbol-e7d1dd7215942e02"></a>
### `_apply_shared_guardrails`

**ID:** `SYMBOL-e7d1dd7215942e02` · **Umístění:** `backend/services/bolus_calculator_service.py:3058`

```python
_apply_shared_guardrails(dose: float, *, relative_cap: float | None, cap_label: str, current_cgm: float, current_iob: float, tdd: float | None, guardrails: list[str], warnings: list[str], locale: str | None=None, limits: list[dict] | None=None) -> float
```

Uplatní společná omezení na jednu výpočetní větev v pevném pořadí.

**Vstupy, výsledek, účinky a meze:** G4 při CGM<4,5 vynásobí dose × 0,8 a round1, i zápornou dávku. G1 omezí nad relative_cap, pokud není None. Při TDD>0: G2 jen pro dose>0 a round(IOB,1)>0 a součet nad round(TDD × 0,4,1), výsledek round(zaokrouhlený strop−IOB,1), může být záporný; G5 jen upozorní při IOB>TDD × 0,2. Pak tvrdý strop 30 U a poslední bezezměnový warning při dose>round(TDD × 0,4,1). Mutuje guardrails/warnings a volitelné limits. Kódy G4/G1/G2/G5/G_abs deduplikuje, události ne; zprávy G1/G2/G_abs mohou přibýt opakovaně. Při G2 nahradí poslední zprávu G1 z tohoto volání verzí bez mezivýsledku. Žádná minimální podlaha ani zápis DB. Neprovádí hypo hard-block, ten patří vnějšímu vstupnímu bodu.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-65df8b0a4366e374"></a>
### `_uplatni_strop_iob`

**ID:** `SYMBOL-65df8b0a4366e374` · **Umístění:** `backend/services/bolus_calculator_service.py:3196`

```python
_uplatni_strop_iob(limits: list[dict], dose: float | None, *, current_iob: float, tdd: float | None, tr) -> tuple[float | None, dict | None]
```

Převede výsledek po G2 na prezentaci stropu aktivního inzulinu.

**Vstupy, výsledek, účinky a meze:** Dose=None nebo chybějící G2 vrací původní dávku a None. Jinak bere from_u prvního G2 jako dávku bez stropu. Záporný nebo intervalově nulový výsledek převede na kladnou 0,0 a označí na_strope; jiný výsledek nemění. Vrací dávku a dict iob/davka_bez_stropu/davka_se_stropem/strop_u/na_strope/text/text_odkryti/reason, číselná prezentace round1. Strop_u=round(TDD × 0,4,1) pro truthy TDD, jinak None. Nula kvůli G2 má vlastní důvod a nevytváří výzvu k jídlu. Nevynucuje G2 znovu, důvěřuje předaným událostem.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-f38b6d68d4f793fd"></a>
### `_save_eat_carbs_response`

**ID:** `SYMBOL-f38b6d68d4f793fd` · **Umístění:** `backend/services/bolus_calculator_service.py:3311`

```python
_save_eat_carbs_response(db: AsyncSession, *, user_id: int, save_meal_id: int | None, current_cgm: float, current_iob: float, current_trend: str, midi_avg: float, midi_count: int, confidence: str, correction: float, iob_adj: float, trend_adj: float, guardrails: list[str], warnings: list[str], meal_dose: float, matched_iob: float, free_iob: float, excess_insulin: float, isf_value: float | None, pizza: dict, cgm_stale: bool=False, iob_diag: str | None=None, iob_authority_uncertain: bool=False, iob_authority_reason: str | None=None, server_ledger_behind: bool=False, locale: str | None=None, dose_limited: dict | None=None, iob_breakdown: dict | None=None, isf_evidence: dict | None=None, target_cgm: float | None=None, midi_avg_new: float | None=None, bplus: dict | None=None) -> dict
```

Uloží nulový inzulinový návrh a vrátí výzvu k sacharidům.

**Vstupy, výsledek, účinky a meze:** Použije již popsané _isf_pro_radu_k_jidlu/_prebytek_pro_radu_k_jidlu, faktor max(5,ISF_rady × 3), bez truthy ISF faktor 10; gramy round(clamp(přebytek×faktor,5,40)). Vytvoří BolusSuggestion se suggested_dose=0, vstupy, komponentami, původem pozdního vstřebávání a volitelnými hodnotami nanečisto. Add→commit→refresh, až poté vloží warning na začátek předaného seznamu a vrátí výstup. Guardrails kopíruje přidáním M279, nemění původní list. Gramy jsou výstup odpovědi, model nemá jejich samostatný sloupec. Opakované volání tvoří nový návrh; bez idempotentního klíče. Výjimky nezachytává: refresh může selhat po úspěšném commitu. Nezapisuje injekci ani skutečně snědené sacharidy.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-2d38f2652927e559"></a>
### `_bplus_zaklad_a_strop`

**ID:** `SYMBOL-2d38f2652927e559` · **Umístění:** `backend/services/bolus_calculator_service.py:3849`

```python
_bplus_zaklad_a_strop(zdroj: str, *, icr_dose: float | None, meal_dose: float, avg_first_dose: float, portion_multiplier: float | None) -> tuple[float | None, float | None]
```

Vybere podklad a relativní strop pro srovnávací větev B+.

**Vstupy, výsledek, účinky a meze:** Pro zdroj icr s icr_dose is not None vrací tuto dávku a round(2×icr_dose,1); i nula je zde zadaná. Pro midi s portion_multiplier is not None vrací meal_dose a round(2×avg_first_dose×portion_multiplier,1). Jinak (None,None). Čistý pomocník nevolí aktivní větev, nevaliduje znaménko ani dostupnost ostatních vstupů.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-9e9528ae23461683"></a>
### `_bplus_nanecisto`

**ID:** `SYMBOL-9e9528ae23461683` · **Umístění:** `backend/services/bolus_calculator_service.py:3869`

```python
_bplus_nanecisto(db: AsyncSession, user_id: int, *, davky: list[dict] | None, matched_iob: float, current_iob: float, korekce: float, zaklad: float, trend_adj: float, relative_cap: float | None, current_cgm: float, tdd: float | None, locale: str | None, meal_id: int | None=None, meal_event_klic: str | None=None) -> dict | None
```

Spočítá alternativní návrh B+ ze zbytků dřívějších dávek.

**Vstupy, výsledek, účinky a meze:** Davky=None a matched_iob>0 vrací None, protože atribuce chybí; bez kladného matched použije prázdno. Unikátní neprázdná ID návrhů načte pouze pro user_id v begin_nested. Při event klíči a vazbě dávky na event dohledá vlastní MealEvent. Odstraní dávky právě počítaného jídla, ostatní předá původnímu iob_jidlo_z_davek. Jídelní IOB omezí mezi 0 a current_iob, použije bplus_iob_adj, spočítá round(základ+korekce+odečet+trend,1) a aplikuje stejné guardy i převod G2. Zbylý záporný nebo intervalově nulový výsledek nastaví 0. Vrací davka/iob_jidlo/iob_korekce; nic zde trvale neukládá a aktivní dávku nepřepisuje. Výjimky se šíří k volajícímu, samotný helper nemá fallback catch.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-92b3f152281628d5"></a>
### `_bplus_nanecisto._k_pocitanemu_jidlu`

**ID:** `SYMBOL-92b3f152281628d5` · **Umístění:** `backend/services/bolus_calculator_service.py:3951`

```python
_k_pocitanemu_jidlu(d: dict) -> bool
```

Rozhodne, zda zbytek dávky náleží právě počítanému jídlu.

**Vstupy, výsledek, účinky a meze:** S neprázdným meal_event_klic porovnává nalezené vlastní event ID s dávkou; nenalezený klíč vrací False a nepřepíná se na katalog. Bez klíče vyhledá snímek podle bolus_suggestion_id a srovná meal_id s aktuálním katalogovým jídlem. Úspěch vede k vyřazení této dávky z jídelního IOB B+, nikoli z celkového aktivního IOB. Používá uzavřený kontext jednoho výpočtu.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-458934123fd49356"></a>
### `build_iob_breakdown`

**ID:** `SYMBOL-458934123fd49356` · **Umístění:** `backend/services/bolus_calculator_service.py:3982`

```python
build_iob_breakdown(*, current_iob: float, matched_iob: float | None, free_iob: float | None, meal_doses: list[dict] | None) -> dict | None
```

Vytvoří informativní rozpad celkového IOB pro zobrazení.

**Vstupy, výsledek, účinky a meze:** Pokud detail, matched nebo free je None, vrátí None. Jinak float/round2 pro total, meal_attributed a correction, přidá předaný seznam meal_doses, informational_only=True a phase=0. Seznam nekopíruje. TypeError/ValueError loguje a vrací None; nevaliduje konečnost ani vzájemný součet složek. Čistá konstrukce výstupu, nevstupuje do odečtu celé IOB.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-5b5a43c5d1311e9a"></a>
### `_compute_matched_iob`

**ID:** `SYMBOL-5b5a43c5d1311e9a` · **Umístění:** `backend/services/bolus_calculator_service.py:4025`

```python
_compute_matched_iob(db: AsyncSession, user_id: int) -> float
```

Zachová starší číselné rozhraní nad podrobným výpočtem přiřazeného IOB.

**Vstupy, výsledek, účinky a meze:** Awaituje _compute_matched_iob_with_detail a vrátí pouze total; detail zahodí. Zůstávají všechny dotazy, možné výjimky i zápis vedlejšího ContextVar _BPLUS_DAVKY. Nejde o nezávislý druhý IOB model.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-ed01edd97122f4f9"></a>
### `_compute_matched_iob_with_detail`

**ID:** `SYMBOL-ed01edd97122f4f9` · **Umístění:** `backend/services/bolus_calculator_service.py:4077`

```python
_compute_matched_iob_with_detail(db: AsyncSession, user_id: int) -> tuple[float, list[dict]]
```

Vybere dávky propojené s jídly a spočítá jejich zbývající IOB i detail.

**Vstupy, výsledek, účinky a meze:** Jedno now v UTC, okno [now−max_dia(parametry),now] včetně. Rychlý count pro vlastní meal_event_id ignoruje příznaky smazání/prostřiku; nula vrací 0,[] a uloží [] do _BPLUS_DAVKY. Vlastní výběr již vyřadí is_deleted/is_prime, řadí čas vzestupně. Bez výsledku stejný návrat; jinak načte vlastní mapu podtypů per. calculate_iob_at_time použije pro celek i každou dávku s totožnými parametry. Sběr B+ uchová nezobrazeně zbytek, suggestion ID, pizza_label a meal_event ID. Veřejný detail vyřadí zbytek po round 2 ≤0,05 U, ostatním dá částku, zbytek, ISO čas a celé minutes_ago. Seřadí nejnovější první, uloží sběr do ContextVar a vrátí round(total,2),detail. Bez commitu/zámku; chyby se šíří. Může vykonat zbytečný druhý dotaz při countu jen smazaných či prostřikových záznamů, ale do výpočtu je nepustí.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-6a54c0c4716ddd66"></a>
### `_compute_matched_iob_with_detail.lambda#1`

**ID:** `SYMBOL-6a54c0c4716ddd66` · **Umístění:** `backend/services/bolus_calculator_service.py:4180`

```python
lambda x
```

Určí zobrazovací pořadí detailů zbytků dávek.

**Vstupy, výsledek, účinky a meze:** Sort klíč je minutes_ago vzestupně, takže menší stáří je první. Python sort je stabilní: při stejných celých minutách zachová předchozí pořadí zdrojového výběru. Nemění součet IOB ani sběr podkladů B+.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-45e845470fd4c571"></a>
### `_has_recent_mixed_insulin`

**ID:** `SYMBOL-45e845470fd4c571` · **Umístění:** `backend/services/bolus_calculator_service.py:4186`

```python
_has_recent_mixed_insulin(db: AsyncSession, user_id: int, *, now: datetime) -> bool
```

Zjistí doloženou směsnou dávku v posledních 14 dnech.

**Vstupy, výsledek, účinky a meze:** Count pro konkrétní user_id, insulin_type přesně mixed, nezrušené a neprostřikové dávky s časem od now−14d do now včetně. Vrací count>0; nepoužívá délku účinku rychlého inzulinu. Pojem recent tedy v této bráně znamená 14 dní. Bez zápisu a zachytávání DB výjimek, explicitní now dodává volající.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-ba6f4d0e92e859b8"></a>
### `_compute_server_iob`

**ID:** `SYMBOL-ba6f4d0e92e859b8` · **Umístění:** `backend/services/bolus_calculator_service.py:4204`

```python
_compute_server_iob(db: AsyncSession, user_id: int) -> float
```

Načte vlastní platné dávky a vrátí autoritativní serverový IOB.

**Vstupy, výsledek, účinky a meze:** Použije aktuální UTC now a parametry ContextVar; chybějící parametry zaloguje, dál počítá s původním fallbackem IOB služby. Okno je max_dia parametrů, obě časové hranice včetně. SQL vyloučí smazané a prostřikové dávky, ale nefiltruje samotný insulin_type; ne-rychlé typy vyloučí model. Druhý dotaz vždy načte mapu podtypů per účtu. Původní calculate_iob_at_time dostává oboje a parametry; vrací round(IOB,2). Nezapisuje timeline, neprovádí synchronizaci a nemá zámek vůči souběžnému ingestu.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).

<a id="symbol-ffc487a43e676d35"></a>
### `_build_response`

**ID:** `SYMBOL-ffc487a43e676d35` · **Umístění:** `backend/services/bolus_calculator_service.py:4342`

```python
_build_response(db, user_id, meal_id, *, suggested, confidence, warnings, guardrails, message, midi_count, cgm_stale=False, iob_authority_uncertain=False, iob_authority_reason=None, server_ledger_behind=False, missing_inputs=None)
```

Sestaví odpověď pro větev bez uloženého návrhu.

**Vstupy, výsledek, účinky a meze:** Parametry db/user_id/meal_id nepoužívá. Vrací suggestion_id=None, předané suggested a důvody, příznaky čerstvosti/IOB, placeholder historie 0/0 a delayed_absorption.detected=False. Missing_inputs kopíruje, warnings/guardrails ponechá jako předané seznamy. Dose_limited je mělká kopie konstanty: vnořený prázdný events list je sdílený, spotřebitel jej má považovat za neměnný. Žádný commit, nové ID nebo inzulinový záznam. None návrhu a0 jsou zachovány odlišně.

**Souvislosti:** [Pořadí omezení a IOB](../../technika/bolus-omezeni-iob.md), [gramáž výzvy](../../medicina/vyzva-k-sacharidum.md), [B+ nanečisto](../../medicina/rozpad-historicke-davky.md), [IOB model](../../medicina/iob.md), [rozsah důkazu](../../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob).
