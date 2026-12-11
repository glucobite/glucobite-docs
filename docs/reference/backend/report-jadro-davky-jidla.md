# Reference ISF události a řetězce dávek v hlavním reportu

[Reference](../README.md) · [Záznamy a porovnání](../../technika/report-zaznamy-a-porovnani-inzulinu.md) · [Jídla a dávky](../../technika/report-jidla-a-parovani-davek.md)

Dvě vnořené definice propojují společný ISF odhad s jednotlivou událostí a explicitní dávkové vazby s textovým řetězcem. Související inline výpočty hlavního těla mají samostatné karty; celé jádro se tím nevydává za spuštěné.

## Modul `backend/routers/export_report.py`

<a id="symbol-870000602cdf5116"></a>
### `_build_report_data_core._isf_rc`

**ID:** `SYMBOL-870000602cdf5116` · **Umístění:** `backend/routers/export_report.py:9007`

```python
_isf_rc(_e)
```

Zprostředkuje ISF pro konkrétní hypo událost ze společného odhadu reportu a reportové zóny.

**Vstupy, výsledek, účinky a meze:** Vstup event dict se start jako ISOstring; uzavírá _isf_odhad_rc a _rc_tz. Při KeyError/TypeError/ValueError parsování vrací None. Jinak předá původnímu _isf_report_pro_udalost(odhad,datetime,tz). Sám nepočítá nový odhad ani nezprůměrovává snímky; underlying helper rozlišuje použitelný blok a denní odhad. Parse catch nepokrývá samotné delegované volání. Bez DB/mutace/retry/cache, čte pouze předaný kontext. Původní nested tělo vykonáno v45 společných kontrolách s explicitním marker providerem cílového ISF helperu, tedy důkaz správného předání a chybných ISO vstupů; původní underlying ISF helper byl přijat v předchozím dokumentačním ověření a znovu se nepřičítá. Žádný nový skutečný ISF odhad/DB nebo celý core.

**Souvislosti:** [Kalendářní počty a průzkumné skupiny](../../technika/report-zaznamy-a-porovnani-inzulinu.md) · [Jednotlivé odezvy, kategorie a histogram](../../technika/report-jidla-a-parovani-davek.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jadro-davky-jidla-20261023).

<a id="symbol-b0950dce5c614c04"></a>
### `_build_report_data_core._format_dose_chain`

**ID:** `SYMBOL-b0950dce5c614c04` · **Umístění:** `backend/routers/export_report.py:9243`

```python
_format_dose_chain(meal_ts, linked_rows) -> str
```

Složí lidsky čitelný řetězec skutečně navázaných dávek k jednomu jídlu, odděleně od proximálního číselného součtu.

**Vstupy, výsledek, účinky a meze:** Vstup meal_ts a linked_rows v pořadí načteném callerem. Prázdno vrací pomlčku. Offset round((dose.ts−meal.ts).seconds/60) na celé minuty se nejprve zaokrouhlí, potom <-5 pre-bolus, −5..5 včetně při jídle, >5 plusminuty. Amount formátuje na jednu desetinu U, chybějící subtype jako rapid, části spojuje +. Pořadí nemění, žádná vlastní časová/typová validace ani IO/mutace/retry/catch. Query calleru používá canonical meal_event_id, exactrapid/nesmazané/neprostřikové a řadí podle timestamp; nemá vlastní časový limit dávky. Naproti tomu bolus_u/effective_icr v tomto žebříčku stále používají nejbližší přiřazení ±60min se shodou pro dřívější jídlo. Tyto dva výsledky nemusí tvořit stejné přiřazení. Původní nested helper i celé okolní vymezené ranking statements se vykonaly v45 společných kontrolách; SQL jen PGcompile a RAM preselected rows, ne skutečné DB joiny/párovací služba či celý core.

**Souvislosti:** [Kalendářní počty a průzkumné skupiny](../../technika/report-zaznamy-a-porovnani-inzulinu.md) · [Jednotlivé odezvy, kategorie a histogram](../../technika/report-jidla-a-parovani-davek.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-report-jadro-davky-jidla-20261023).

