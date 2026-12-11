# Rescue sacharidy: typy, původ a legacy převody

Vlastník oblasti: odpovědný modul mobilu nebo backendu. Stav: původní těla a individuální významy úplně přezkoumány a nezávisle zkontrolovány 24.10.2026;bez nového aplikačního,SQL nebo klinického důkazu.

**ID modulu:** `MOD-RESCUE-CARBS-CONTRACTS`. Přehled uzavírá zbývající deklarace celého souboru `backend/services/rescue_carbs.py` po samostatně zdokumentovaném významu `resolve_carbs_grams` (`SYMBOL-f492b5cb6ddd0a50`). Tyto kontextové funkce se znovu nezapočítávají.

**Rozsah ověření:** celé vlastní tělo modulu a níže uvedené individuální významy; pouze statické čtení původního zdroje. Žádný nový aplikační, SQL, telefonní nebo klinický test. Komentáře o schválení či léčebných účincích nejsou samostatný důkaz.

**Zdroj SHA256:** `5d3f3ba67bdbc47cb66606c570de327b2bf457e6a09654dfef8eb5108979769d`.

Výpočtový kontext je existující [CALC-RESCUE-CARBS](../../medicina/zachranne-sacharidy.md). Původ gramáže a typ jsou metadata záznamu; zdejší identita nepředstavuje nezávislé klinické potvrzení léčby.

<a id="symbol-9c99c38abf3ff86f"></a>

## `is_estimate`

**ID:** `SYMBOL-9c99c38abf3ff86f`. **Druh:** `function`. **Zdroj:** `backend/services/rescue_carbs.py:113–120`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
is_estimate(carbs_source: Optional[str]) -> bool
```

**Účel:** Rozliší v serverové doméně přesný token declared od všech ostatních zdrojů gramáže.

**Vstupy:** carbs_source: nullable string; známé tokeny declared/catalog/estimated.

**Výstup:** False pouze pro přesně declared; True pro None, catalog, estimated, prázdný nebo jiný token.

**Postup:** Přímé carbs_source != CARBS_SOURCE_DECLARED. Bez normalizace, bez zkoumání gramáže či uživatele.

**Vedlejší účinky:** Žádné IO a žádný zápis označení do historie.

**Chyby a meze:** Příznak původu je metadatová klasifikace; neověřuje obal výrobku, skutečnou hmotnost ani klinickou účinnost. Case a mezery mění výsledek.

**Návaznosti:** backend/routers/rescue.py _to_response:544 vytváří carbs_is_estimate. Mobilní CarbsSource.isEstimate má stejnou porovnávací smlouvu pro své typované vstupy, nikoli totožnou source identitu.

**Čas a souběh:** Synchronní bez stáří, času nebo účtové izolace; ta patří callerům.

<a id="symbol-4fab1e0429bb4ae9"></a>

## `legacy_grams`

**ID:** `SYMBOL-4fab1e0429bb4ae9`. **Druh:** `function`. **Zdroj:** `backend/services/rescue_carbs.py:144–155`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
legacy_grams(unit_type: Optional[str], amount: Optional[float]) -> Optional[float]
```

**Účel:** Přepočte známou starou pseudojednotku na retrospektivní gramy sacharidů.

**Vstupy:** unit_type nullable text, amount nullable množství v původní jednotce.

**Výstup:** None při chybějícím amount/unit_type nebo neznámém klíči; jinak float g zaokrouhlený round(...,1).

**Postup:** Přesný lookup LEGACY_GRAMS_PER_UNIT: kostky=5.0 a lzicky=5.0 g/jednotku; round(float(amount)*factor,1). Klíč se netrimuje ani nemění case.

**Vedlejší účinky:** Jen číslo; nepřepisuje historický řádek a samo nevrací token estimated. Ten při fallbacku přidává _resolve_carbs.

**Chyby a meze:** Nekontroluje kladnost, bool, finite ani klinickou správnost převodu; float může vyhodit výjimku. Faktor 5 je současná historická aplikační konvence, nikoli univerzální hmotnost kostky či lžičky.

**Návaznosti:** backend/routers/rescue.py _resolve_carbs:506 až po explicitních gramech a katalogovém výpočtu.

**Čas a souběh:** Synchronní bez data vzniku léčby; historii oproti novému záznamu samo nerozpoznává.

<a id="symbol-ffe81d5744286f57"></a>

## `legacy_carb_type`

**ID:** `SYMBOL-ffe81d5744286f57`. **Druh:** `function`. **Zdroj:** `backend/services/rescue_carbs.py:158–162`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
legacy_carb_type(unit_type: Optional[str]) -> Optional[str]
```

**Účel:** Přiřadí známému legacy tokenu technický typ sacharidu.

**Vstupy:** unit_type nullable string.

**Výstup:** sucrose pro kostky; mixed pro lzicky; None pro None nebo neznámý klíč.

**Postup:** None guard a přesný lookup LEGACY_CARB_TYPES. Bez trim/case normalizace.

**Vedlejší účinky:** Jen vrácený token; nemění historii ani katalog.

**Chyby a meze:** Neurčuje skutečné složení konkrétní snědené potraviny ani rychlost absorpce; jde o pevné mapování starého popisku.

**Návaznosti:** backend/routers/rescue.py _resolve_carbs:484 jako fallback typu po explicitním typu a typu položky.

**Čas a souběh:** Synchronní bez časové/účtové logiky.

<a id="symbol-dac87ad965472d9b"></a>

## `normalize_carb_type`

**ID:** `SYMBOL-dac87ad965472d9b`. **Druh:** `function`. **Zdroj:** `backend/services/rescue_carbs.py:274–286`.

Původní signatura inventáře (včetně jeho zachycených komentářů a formátování):

```python
normalize_carb_type(value: Optional[str]) -> Optional[str]
```

**Účel:** Očistí serverový text typu sacharidu a převede neznámý neprázdný typ na other.

**Vstupy:** value: nullable string.

**Výstup:** None pro None/prázdný po trimu; jinak glucose/sucrose/mixed/other.

**Postup:** Po None guardu strip().lower(); prázdné vrátí None, člen VALID_CARB_TYPES zachová, jiný neprázdný token nahradí other.

**Vedlejší účinky:** Nevyvolává IO ani aktualizaci řádku.

**Chyby a meze:** Ne-string mimo deklarovanou smlouvu může selhat na strip. Není zcela ekvivalentní CarbType.fromWire: mobil převádí null/prázdné přímo na other, server zde ponechá None pro další fallback.

**Návaznosti:** RescueItemIn._norm_carb_type:141 používá ještě or other; _resolve_carbs:473/481 ponechává None pro fallback.

**Čas a souběh:** Synchronní bez cache a času.

[Samostatná funkce resolve_carbs_grams](rescue-gramaz-helpery.md) doplňuje zbytek celého modulu.
