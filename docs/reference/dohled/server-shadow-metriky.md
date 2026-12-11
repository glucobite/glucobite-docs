# Serverové výpočty stínových metrik

[Reference](../README.md) · [Výpočetní karta](../../dohled/metriky-modelu.md) · [Číselné příklady](../../technika/dohled-shadow-priklady.md)

Vlastník: vývoj Modelu A a dohledu. Osm původních funkcí ověřeno 79 kontrolami se syntetickými pokusy a původní eligibility. Matematická shoda není klinické schválení. [Platnost](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-4729e7298da4e064"></a>
### `_normalize_reason`

**ID:** `SYMBOL-4729e7298da4e064` · **Umístění:** `backend/services/admin_dashboard_service.py:962`

```python
_normalize_reason(reason: str) -> str
```

Převede interní důvod stínového pokusu na omezenou výstupní kategorii.

**Vstupy, výsledek, účinky a meze:** Vstup reason nebo prázdný text ořízne strip. Podřetězec no_label má nejvyšší přednost. Dále přesný model_timeout, model_error nebo model_output_unparseable→model_error, shadow_rolled_back, model_not_deployed, člen CONTRACT_ABSTAIN_REASONS→contract_abstain, ostatní→other. Case není normalizován. Pravdivý netext může vyvolat AttributeError. Volá get_model_a_shadow pouze pro ne-ok řádky nebo ok s no_label; raw důvod se nevrací. Kategorie není sama rozhodnutím o eligibility. Bez I/O kromě importu kanonického seznamu.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-f12ac2a69f2173d5"></a>
### `_p95_ceil`

**ID:** `SYMBOL-f12ac2a69f2173d5` · **Umístění:** `backend/services/admin_dashboard_service.py:982`

```python
_p95_ceil(values) -> Optional[float]
```

Vybere p95 latence metodou nejbližšího vyššího pořadí.

**Vstupy, výsledek, účinky a meze:** Odstraní pouze None, zbývající hodnoty seřadí a vrátí prvek na nulovém indexu max(0,ceil(0.95×n)-1). Prázdná řada→None. Sama nezaokrouhluje a nepřevádí typy; obvyklá jednotka latencí je ms. Z dvaceti hodnot 1 až 20 vrací 19, z jednadvaceti1 až 21 vrací 20. Záporné nebo nekonečné hodnoty nefiltruje; smíšené nesrovnatelné typy mohou selhat. Používají _shadow_metrics, _shadow_distribution a ingest agregace; nejde o lineární kvantil.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-c0e9d689eea85a0f"></a>
### `get_model_a_shadow`

**ID:** `SYMBOL-c0e9d689eea85a0f` · **Umístění:** `backend/services/admin_dashboard_service.py:1067`

```python
get_model_a_shadow(db: AsyncSession, window: str) -> dict
```

Vrátí jednouživatelský provozní souhrn stínových pokusů pro vybrané okno.

**Vstupy, výsledek, účinky a meze:** Přijímá 24h/7d/30d, jiné okno→unknown/None bez SQL. Dotaz na UID z MODEL_SHADOW_USER_ID přes shadow_user_id(); při None se dotaz přesto provede s NULL filtrem (model deklaruje user_id jako nonnullable, skutečné DB schéma se zde nekontrolovalo). Dále decision_at>=now-delta, LIMIT50000 bez ORDER BY a bez horní meze; vybírá jen potřebné stavové/numerické sloupce. SQL/import chyba→unknown, ale následné metriky a reason buckets jsou mimo try. _shadow_metrics dodá výsledky; důvody z ne-ok nebo no_label řádků normalizuje a řadí. Support MAE/coverage označí dostatečný počet při>=100, výsledek se počítá i pod prahem. m4_verdict vždy None. Prázdný výběr vrátí ok/fresh s nulovými počty a nedostupnými metrikami, odlišně od prázdné distribuce. Strop nemá příznak truncation. Volá router model-a/shadow; nevrací jednotlivé hodnoty, ID nebo časy rozhodnutí a neovlivňuje serving.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-3833a7bf303061a5"></a>
### `_rapid_block_not_instrumented`

**ID:** `SYMBOL-3833a7bf303061a5` · **Umístění:** `backend/services/admin_dashboard_service.py:1752`

```python
_rapid_block_not_instrumented() -> dict
```

Vrátí přesnou prázdnou informaci o nedostupné instrumentaci rychlé změny.

**Vstupy, výsledek, účinky a meze:** Dvě pole: state=not_instrumented a definition_version=model-a-rapid-change-v1. Žádné nuly, počty, metriky nebo anonymization. Používá _rapid_block, když žádný řádek nemá známý tag. Nepočítá sklon CGM ani nezjišťuje, zda skutečně nastala rychlá změna.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-6f6a326082e4c738"></a>
### `_rapid_block`

**ID:** `SYMBOL-6f6a326082e4c738` · **Umístění:** `backend/services/admin_dashboard_service.py:1762`

```python
_rapid_block(rows) -> dict
```

Vybere již označené rychlé změny a použije společnou distribuční metodu.

**Vstupy, výsledek, účinky a meze:** Nejdříve řádky s is_rapid_change odlišným od None; chybějící atribut má default None. Pokud nejsou, vrátí _rapid_block_not_instrumented. Jinak vybere pouze is_rapid_change is True, zavolá _shadow_distribution a přidá verzi definice. Samé False znamenají známý prázdný řez, ne chybějící tagování. Číselná 1 je známý atribut, ale není True a nevybere se. Výsledek může být suppressed podle společného přepínače. Neodvozuje tag z dat ani nespojuje neznámé tagy s False.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-f583f9f0cf92e47d"></a>
### `_shadow_distribution`

**ID:** `SYMBOL-f583f9f0cf92e47d` · **Umístění:** `backend/services/admin_dashboard_service.py:1777`

```python
_shadow_distribution(rows) -> dict
```

Vytvoří distribuci výsledků napříč uživateli a společnou distribuci latencí.

**Vstupy, výsledek, účinky a meze:** Seskupí podle user_id všech řádků; active_users je počet takových skupin, včetně skupiny bez eligible nebo spárovaných pokusů. Nejdříve suppression, potom prázdná kohorta→not_instrumented/no_rows_in_window s metadaty 0. Pro každý účet _shadow_metrics, součet paired_count a pouze ne-None per-user MAE/coverage do kvantilů. Výstup obsahuje median, IQR dvojici q25/q75 a n_users. Latence se sbírají ze všech eligible řádků společně: p50 interpolovaný round 4, p95 pořadový round 3, počet n. Kohorta s jedním nepoužitelným pokusem může mít state ok a všechny metriky nedostupné. Nevrací user_id ani per-user řádky. Volají rapid a agregované historické průchody.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-d6cab520b515b19c"></a>
### `_shadow_metrics`

**ID:** `SYMBOL-d6cab520b515b19c` · **Umístění:** `backend/services/admin_dashboard_service.py:1847`

```python
_shadow_metrics(rows) -> dict
```

Spočítá provozní dostupnost, chybu, intervalové pokrytí a latenci nad řádky řezu.

**Vstupy, výsledek, účinky a meze:** Attempt_count=len(rows), eligible podle původní is_eligible_shadow_attempt. Ok/unavailable jsou počty všech řádků se stejným statusem; availability používá jen eligible ok / eligible, round 3, bez denominatoru None. Pairing vyžaduje ok a predicted_value/actual_cgm ne-None, nikoli eligibility; číselná nula je platná. MAE průměr absolutních chyb v mmol/l round 4. Coverage používá spárované řádky s oběma mezemi a low<=high, zásah včetně obou mezí, procento round 3. P95 z eligible ne-None latencí round 3 ms. Vrací navíc coverage_eligible_count. Bez validace konečnosti či fyziologického rozsahu. Volají snapshot, historie a per-user distribuce. Žádný zápis, nové párování nebo inferenční běh.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).

<a id="symbol-cd56651c0a058ab5"></a>
### `_quantile`

**ID:** `SYMBOL-cd56651c0a058ab5` · **Umístění:** `backend/services/admin_dashboard_service.py:2084`

```python
_quantile(sorted_vals, q: float)
```

Lineárně interpoluje z již seřazeného seznamu hodnot.

**Vstupy, výsledek, účinky a meze:** Prázdný seznam vrátí None, jediný prvek float se round(...,4). Jinak pozice q×(n-1), lo=int(pos), hi=min(lo+1,n-1), frakce pos-lo a vážený součet zaokrouhlený na 4 desetinná místa. Neřadí, neodstraňuje None a nevaliduje q. Volající musí dodat seřazená data a běžně q0.25/0.5/0.75; mimo rozsah může extrapolovat nebo vyvolat IndexError. Jednotka zůstává jednotkou vstupu: mmol/l, procenta nebo ms podle metriky. Používají distribuční a ingest funkce; bez I/O.

**Souvislosti:** [Společná karta metrik](../../dohled/metriky-modelu.md), [nezávislé příklady a meze](../../technika/dohled-shadow-priklady.md), [serverové karty modelů](server-modely.md) a [agregační pravidla](server-jadro.md).
