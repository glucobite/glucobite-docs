# Bolus: samostatná korekce, potvrzení, odkrytí a historie — reference

[Reference](../README.md) · [Technický průchod](../../technika/bolus-potvrzeni-korekce.md)

Pět dalších definic služby, včetně vnořené konstrukce odpovědi korekce. Původní těla a SQL byla vykonána v 86 izolovaných kontrolách. Nosiče upstream parametrů, párování a částí prostředí jsou výslovné. Úplný HTTP/telefonní průchod ani PostgreSQL souběh nebyly provedeny.


**Platnost bolusového modulu:** celý příslušný zdroj znovu porovnán 23. října 2026. Původní algoritmické doklady jsou zachované; nový přezkum pokrývá výběr vysvětlení chybějících sacharidů a vykání validačních hlášek. Nemění meze ani vstupy výpočtu. [Přesný rozsah 50 nových kontrol](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023). Ostatní moduly případně uvedené na této stránce tím nejsou nově převzaté.

## Modul `backend/services/bolus_calculator_service.py`

<a id="symbol-0c0e4afaed85eece"></a>
### `korekce_dose`

**ID:** `SYMBOL-0c0e4afaed85eece` · **Umístění:** `backend/services/bolus_calculator_service.py:2280`

```python
korekce_dose(db: AsyncSession, user_id: int, *, current_cgm: float, current_iob: float, current_trend: str, current_trend_rate: float, current_cgm_timestamp: datetime | None=None, cgm_fresh: bool | None=None, client_unsynced_iob: float | None=None, client_dose_count_5h: int | None=None, client_max_dose_ts: datetime | None=None, locale: str | None=None) -> dict
```

Vytvoří samostatný korekční návrh bez jídla nebo konkrétní stav nedostupnosti.

**Vstupy, výsledek, účinky a meze:** Dekorátor přenese parametry IOB. Pořadí: hypo <3,9 uloží 0 U/15 g, potom 14denní směsný inzulin, čerstvost CGM, autorita serverového IOB, ISF/cíl. Chybějící podklady vrátí bez čísla a bez nového ID. Společnou korekci a IOB/trend sčítá na desetinu; nula vznikne při CGM≤cíl, nekladné potřebě bez trendu nebo nekladném celku. Jen kladná větev prochází sdílenými guardy bez relativního jídelního stropu; G2 na_strope je jiný stav než běžná nula. Sestaví dose_limited, TDD upozornění a G10; SQL G10 nemá horní časovou mez. Uloží BolusSuggestion druhu korekce s meal_id=None, commit a refresh. Nezapisuje injekci, nepoužívá B+ ani historický průměr. Opakování vytváří nový návrh. Podrobná tabulka stavů, textů a transakcí je v kontextové kapitole.

**Souvislosti:** [Potvrzení a stavy korekce](../../technika/bolus-potvrzeni-korekce.md), [matematika korekce](../../medicina/korekce.md), [API](../../api/operace/bolus_calculator.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce).

<a id="symbol-0b59dd5a8c3c1af1"></a>
### `korekce_dose._bez_cisla`

**ID:** `SYMBOL-0b59dd5a8c3c1af1` · **Umístění:** `backend/services/bolus_calculator_service.py:2331`

```python
_bez_cisla(stav: str, message: str, **extra) -> dict
```

Sestaví jednotný základ odpovědi samostatné korekce bez dostupné dávky.

**Vstupy, výsledek, účinky a meze:** Zachytává lokální warnings/guardrails a vrací suggestion_id=None, suggested_dose=None, stav/message/reason, druh=korekce, false pro no_more/eat_carbs, výchozí příznaky čerstvosti/IOB a confidence=insufficient. Guardrails kopíruje, warnings sdílí. Dose_limited kopíruje mělce. Poté extra přepíše libovolná výchozí pole. Hypo větev tento základ také použije, ale doplní uložené ID, číslo 0, 15 g a confidence=high. Sama funkce nedělá DB zápis.

**Souvislosti:** [Potvrzení a stavy korekce](../../technika/bolus-potvrzeni-korekce.md), [matematika korekce](../../medicina/korekce.md), [API](../../api/operace/bolus_calculator.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce).

<a id="symbol-08e0c5a198964e1f"></a>
### `zaznamenat_odkryti_stropu`

**ID:** `SYMBOL-08e0c5a198964e1f` · **Umístění:** `backend/services/bolus_calculator_service.py:2615`

```python
zaznamenat_odkryti_stropu(db: AsyncSession, user_id: int, suggestion_id: int, *, now: datetime | None=None) -> dict
```

Zaznamená první odkrytí spočtené hodnoty pro vlastní návrh.

**Vstupy, výsledek, účinky a meze:** Vyhledá návrh podle ID a účtu. Nenalezení vrací status=not_found; existující timestamp vrací ok/first=False bez commitu. Jinak uloží předaný now nebo UTC nyní, commit a vrátí ok/first=True s ISO časem. Nemá FOR UPDATE ani podmíněný atomický update, takže sekvenční opakování je stabilní, souběžné první zápisy tím nejsou prokázaně serializované. Nekontroluje G2, TTL, druh návrhu ani přijetí; nemění dávku či observed_dose. Router jako jediný z těchto dvou zápisových stavových helperů mapuje not_found na 404.

**Souvislosti:** [Potvrzení a stavy korekce](../../technika/bolus-potvrzeni-korekce.md), [matematika korekce](../../medicina/korekce.md), [API](../../api/operace/bolus_calculator.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce).

<a id="symbol-5927e87599d94ca7"></a>
### `confirm_suggestion`

**ID:** `SYMBOL-5927e87599d94ca7` · **Umístění:** `backend/services/bolus_calculator_service.py:2650`

```python
confirm_suggestion(db: AsyncSession, user_id: int, suggestion_id: int, actual_dose: float, meal_event_id: int | None=None, current_cgm: float | None=None, current_cgm_timestamp: datetime | None=None, current_iob: float | None=None, preference: 'cgm_source_priority.CgmSourcePreference | None'=None) -> dict
```

Přijme plán návrhu po revalidaci nebo doplní první pozdější pozorovanou dávku.

**Vstupy, výsledek, účinky a meze:** Vlastní BolusSuggestion načítá FOR UPDATE. Již accepted actual_dose včetně 0 vrací replay; jen při všech třech revalidačních polích None považuje požadavek za pozorování a jednou doplní observed_dose. První přijetí kontroluje TTL5min, úplnost polí, čas CGM0–15min, shodu klientského čísla do 0,01, změněné dávky, nejnovější relevantní CGM, serverový IOB v toleranci 0,3 a klientský přebytek do 0,5. Poté uloží actual_dose a round(actual−suggested,1), ověří vlastní meal_event a případně spojí nejnovější nepřiřazenou rapid dávku v okně−30 až+5min. Commit předchází přestavbě protokolů. Přestavba má vlastní ochranu proti běžným chybám, zde se její návrat nepřevádí na chybu potvrzení. Nevytváří injekci a znovu neuplatňuje capy na ručně přijatou hodnotu. Rozsah 0–100 zajišťuje schéma HTTP, samotná funkce jej nekontroluje. Výjimky DB se šíří; SQLite zkouška nedokládá PostgreSQL souběh.

**Souvislosti:** [Potvrzení a stavy korekce](../../technika/bolus-potvrzeni-korekce.md), [matematika korekce](../../medicina/korekce.md), [API](../../api/operace/bolus_calculator.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce).

<a id="symbol-3d8995675b0f0fff"></a>
### `get_meal_history`

**ID:** `SYMBOL-3d8995675b0f0fff` · **Umístění:** `backend/services/bolus_calculator_service.py:3006`

```python
get_meal_history(db: AsyncSession, user_id: int, meal_id: int) -> dict
```

Vrátí nejvýše 20 posledních vyhodnocených protokolů jednoho jídla pro účet.

**Vstupy, výsledek, účinky a meze:** Filtr user_id/meal_id/outcome_evaluated=True, pořadí created_at sestupně, limit 20. Pro každý protokol sečte amount všech actions s type=bolus, default chybějícího amount 0, round1. Nevyřazuje shared_bolus ani neúspěch a nepřepočítává způsobilost pro dávkovací historii. Vyhodnocené pro jmenovatel jsou success is not None; úspěšné truthy success. Míra=round(úspěšné/vyhodnocené×100,1); při jen neurčitých protokolech None, při prázdnu 0. Počty se týkají vybraného okna, nikoli celé životní historie. Bez stránkování/cache/zápisu. Chybné typy actions/amount mohou vyvolat výjimku, neexistující/cizí jídlo vyjde jako prázdný výsledek.

**Souvislosti:** [Potvrzení a stavy korekce](../../technika/bolus-potvrzeni-korekce.md), [matematika korekce](../../medicina/korekce.md), [API](../../api/operace/bolus_calculator.md), [ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-potvrzeni-korekce).
