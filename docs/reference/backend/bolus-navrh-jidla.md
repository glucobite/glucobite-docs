# Návrh dávky k jídlu: úplný řídicí průchod — reference

[Reference](../README.md) · [Technický průchod](../../technika/bolus-navrh-jidla.md)

Hlavní průchod návrhu a jeho pomocníci. Společně s dalšími referenčními stránkami je významově popsaných všech 59 současných definic služby. Dokumentační ověření vykonalo původní suggest_dose a jeho lokální pomocníky v 98 izolovaných kontrolách. Úplný HTTP a telefonní průchod ani odborná revize tím nejsou nahrazeny.


**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `backend/services/bolus_calculator_service.py`

<a id="symbol-c1a5fb77e027c6fb"></a>
### `suggest_dose`

**ID:** `SYMBOL-c1a5fb77e027c6fb` · **Umístění:** `backend/services/bolus_calculator_service.py:1004`

```python
suggest_dose(db: AsyncSession, user_id: int, meal_id: int, portions: float, current_cgm: float, current_iob: float, current_trend: str, current_trend_rate: float, carbs_grams: float | None=None, current_cgm_timestamp: datetime | None=None, cgm_fresh: bool | None=None, client_unsynced_iob: float | None=None, client_dose_count_5h: int | None=None, client_max_dose_ts: datetime | None=None, locale: str | None=None, portion_unit: str | None=None, catalog_portion_unit: str | None=None, catalog_portion_value: float | None=None, catalog_carbs_grams: float | None=None, meal_event_local_uuid: str | None=None) -> dict
```

Vytvoří návrh k jídlu, zvolí hlavní větev z historie nebo sacharidů a uloží její podklady.

**Vstupy, výsledek, účinky a meze:** Asynchronní služba volaná POST suggest; dekorátor předává efektivní parametry IOB. Vstupy jsou účet a předloha, skutečné množství/jednotka a katalogová reference, sacharidy v g, CGM v mmol/l s časem, IOB v U a diagnostika klienta, slovní trend a rychlost mmol/l/min. SQL čte dávky a protokoly účtu; helpery dodají ISF/cíl, ICR a TDD. Postup a každá hlavní návratová větev jsou v technické kapitole: hypo, směsný inzulin, autorita IOB, porce, historie, G12, MIDI, pozdní odezva, ICR, volba hlavního výsledku a zápis. Historie používá nejnovější protokol události, úspěch, nesdílený bolus a první přiřazenou dávku; nejvýše 30 po Python filtru. MIDI se předvolí od 3 podání, jinak ICR, při chybě ICR může zůstat i řídká MIDI. G12 ukončí celý požadavek před ICR. Záporná potřeba se řeší odlišně podle předvolby; výzva k sacharidům nemá stejné klíče jako běžná odpověď. B+ a nový medián jsou nanečisto, dávku nepřepisují. Vytváří BolusSuggestion, commit a refresh, nikdy novou injekci. Opakovaný požadavek nemá idempotentní klíč a vytvoří další návrh. Pozdní stav primary_source=none ukládá suggested_dose=0, ale vrací None; ID proto není důkaz platného čísla. Chyba commit/refresh či detekce pozdní odezvy se může šířit, zatímco nové nanečisto výpočty mají ochranu. Souběžná čtení nejsou jedním globálním zámkem. Pět definic této reference bylo vykonáno 98 kontrolami s původními SQL/ORM v RAM a výslovnými upstream nosiči.

**Souvislosti:** [Úplný průchod](../../technika/bolus-navrh-jidla.md), [výběr hlavního návrhu](../../medicina/vyber-navrhu-jidla.md), [API](../../api/operace/bolus_calculator.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).

<a id="symbol-861a42905485b73e"></a>
### `suggest_dose._lap`

**ID:** `SYMBOL-861a42905485b73e` · **Umístění:** `backend/services/bolus_calculator_service.py:1047`

```python
_lap(label: str) -> None
```

Zapíše čas dosažení kontrolního bodu uvnitř jednoho výpočtu.

**Vstupy, výsledek, účinky a meze:** Zachytává počáteční time.perf_counter, účet a meal_id. Pro textový label loguje suggest.timing a uplynulé milisekundy zaokrouhlené na desetinu. Vrací None, nemění dávku ani DB. Volá se na určených místech, nikoli před každým možným návratem; nepřítomnost posledního labelu není sama úplná diagnóza chyby. Měří relativní dobu, nikoli datum vzniku návrhu nebo TTL.

**Souvislosti:** [Úplný průchod](../../technika/bolus-navrh-jidla.md), [výběr hlavního návrhu](../../medicina/vyber-navrhu-jidla.md), [API](../../api/operace/bolus_calculator.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).

<a id="symbol-611bfca906ae4dc4"></a>
### `suggest_dose._historie`

**ID:** `SYMBOL-611bfca906ae4dc4` · **Umístění:** `backend/services/bolus_calculator_service.py:1336`

```python
_historie(*podminky) -> list
```

Vybere poslední použitelné protokoly podle dodaných SQL podmínek a přítomnosti vlastní dávky.

**Vstupy, výsledek, účinky a meze:** Lokální asynchronní pomocník dostává rozbalené where podmínky a zachytává db. Přidá jen_nejnovejsi_protokol_jidla, řadí created_at a ID sestupně, načte všechny řádky, v Pythonu vyřadí protokoly bez davky_k_jidlu a teprve pak vezme prvních 30. Účet, meal_id, success/outcome/shared a případný IOB cluster dodává hlavní funkce. Nejde o SQL LIMIT ani okno posledních dnů. Deduplikace podle meal_event_id může vyřadit starší úspěch i tehdy, když nejnovější protokol už není způsobilý. Výstup je seznam ORM protokolů; nezapisuje ani necachuje, chyby DB se šíří. Volá se nejprve pro stejný IOB bucket a za podmínek fallbacku pro všechny.

**Souvislosti:** [Úplný průchod](../../technika/bolus-navrh-jidla.md), [výběr hlavního návrhu](../../medicina/vyber-navrhu-jidla.md), [API](../../api/operace/bolus_calculator.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).

<a id="symbol-b36d58a233c56ec6"></a>
### `suggest_dose._spocti_bplus`

**ID:** `SYMBOL-b36d58a233c56ec6` · **Umístění:** `backend/services/bolus_calculator_service.py:1725`

```python
_spocti_bplus(zdroj: str, icr_dose: float | None=None) -> dict | None
```

Spočítá srovnávací B+ pro zvolený základ, aniž změní aktivní návrh.

**Vstupy, výsledek, účinky a meze:** Asynchronně přijímá zdroj midi/icr a volitelný již vypočtený ICR základ v U; zachytává historii, násobek, dávky, přiřazení IOB, cíl a současné složky. _bplus_zaklad_a_strop určí základ/relativní mez; při chybějícím základu nebo None detailu přiřazení vrací None. Jinak volá _bplus_nanecisto s původními dávkami, celkovým a přiřazeným IOB a lokálním UUID jídla. Běžnou výjimku zachytí, zaloguje a vrátí None. Volá se pro finální hlavní výsledek a výzvy k sacharidům. Sama necommitne; volající uloží jen tři B+ hodnoty do návrhu, běžná odpověď je neobsahuje.

**Souvislosti:** [Úplný průchod](../../technika/bolus-navrh-jidla.md), [výběr hlavního návrhu](../../medicina/vyber-navrhu-jidla.md), [API](../../api/operace/bolus_calculator.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).

<a id="symbol-001d3c5053fa1c57"></a>
### `suggest_dose._midi_vyzva_k_jidlu`

**ID:** `SYMBOL-001d3c5053fa1c57` · **Umístění:** `backend/services/bolus_calculator_service.py:1752`

```python
_midi_vyzva_k_jidlu(zaporna: float, pizza: dict) -> dict
```

Převede zápornou historickou potřebu na společnou uloženou výzvu k sacharidům.

**Vstupy, výsledek, účinky a meze:** Přijímá zápornou hodnotu v U a již připravený slovník pozdní odezvy. Z místních MIDI omezení sestaví dose_limited, případný text vloží na začátek warnings, spočítá B+ nanečisto a předá _save_eat_carbs_response úplný kontext včetně abs(záporná potřeba), ISF/cíle, autority IOB a nového historického základu. Helper uloží návrh 0 U a vrátí recommended_carbs_g. Volá se buď okamžitě při předvolené záporné MIDI, nebo později, pokud řídká záporná MIDI nemá dostupnou ICR náhradu. Rozdíl okamžiku je podstatný: první cesta získá pizza bez parametrů porce a bez TDD obohacení, pozdější je již má. Sama nepřidává primary_source do odpovědi. Chyba ukládání se šíří.

**Souvislosti:** [Úplný průchod](../../technika/bolus-navrh-jidla.md), [výběr hlavního návrhu](../../medicina/vyber-navrhu-jidla.md), [API](../../api/operace/bolus_calculator.md), [rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).



<a id="symbol-68eeff73375c8648"></a>
### `_text_bez_sacharidu`

**ID:** `SYMBOL-68eeff73375c8648` · **Umístění:** `backend/services/bolus_calculator_service.py:989`

```python
_text_bez_sacharidu(klic: str, catalog_carbs_grams: float | None) -> str
```

Zvolí pravdivé vysvětlení, proč v požadavku chybějí sacharidy, když je katalogová předloha již obsahuje.

**Vstupy, výsledek, účinky a meze:** Dostává základní překladový klíč a katalogové sacharidy v g nebo None. Původní `_is_finite_positive` zkusí převod na float; pro kladné konečné číslo vrátí klíč s příponou `.carbs_not_sent`, jinak nezměněný klíč. Nula, záporné číslo, NaN, obě nekonečna, None a nepřevoditelný text příponu nedostanou. Vnitřní převod přijme i číselný řetězec a True; to nerozšiřuje podporovaný veřejný datový kontrakt. Neověřuje existenci překladu, neformátuje počet výskytů a nepřepisuje žádnou hodnotu. Je synchronní, bez zápisu, sítě, cache či vlastního časového stavu.

**Souvislosti:** `suggest_dose` jej volá ve dvou místech: časná G7 s klíčem `bolus.insufficient_history` a pozdější vysvětlení `bolus.no_dose.needs_carbs`. Až původní Translator vybere cs/en a doplní total. Katalogové gramy slouží jen výběru hlášky; **nedosazují se za chybějící `carbs_grams`**. Nové ověření vykonalo oba klíče a 12 variant vstupu, překlady v obou jazycích, celý časný průchod a přesný pozdější textový blok se zadaným stavem. Poslední z těchto kontrol nedokládá dosažitelnost celé pozdější větve konkrétním HTTP požadavkem. [Výklad bez čísla](../../technika/bolus-navrh-jidla.md#chybejici-sacharidy-a-vysvetleni) · [Meze kontroly](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023).
