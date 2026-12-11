# Model B: úplná reference osobních a veřejných adaptérů

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-b-data.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Společné dokumentační ověření adaptérů a kontextu má 100 syntetických kontrol, včetně nově vytvořených CSV, ZIP a malého Parquet souboru. Použita jsou původní těla funkcí a skutečná knihovna PyArrow. Skutečné osobní exporty, veřejné kohorty, DB, modelové učení a klinická validace v dokumentačním běhu použity nebyly.


## `backend/services/model_b_personal_data.py` — celý modul


<a id="symbol-dbbb556494211fe6"></a>

### `PersonalMealActionDataset`

Identita `SYMBOL-dbbb556494211fe6`.

```python
PersonalMealActionDataset()
```

Neměnný obal subjektu, kandidátů jídlo–dávka, všech časů jídel, identit uložených odpovědí, inventury, otisku a časového pásma.

**Účinky, chyby a čas:** Bez I/O a vlastní validace. Vložené mapy nejsou hluboce neměnné.

**Návaznosti a ověření:** Výstup osobního adaptéru pro M0 a další výzkum B/C. Kandidát ještě není způsobilá epizoda kontraktu.


<a id="symbol-232436729c035cbd"></a>

### `_Meal`

Identita `SYMBOL-232436729c035cbd`.

```python
_Meal()
```

Interní záznam jídla s fyzickým časem, časy vytvoření/změny, smazáním, identitou potraviny, porcí a katalogovými sacharidy.

**Účinky, chyby a čas:** Bez I/O a vlastních validačních pravidel. Velikost porce a katalogová výchozí porce jsou oddělená pole.

**Návaznosti a ověření:** Osobní loader z něj rekonstruuje sacharidy; created_at/updated_at nepoužije jako důkaz tehdejší znalosti jídla.


<a id="symbol-042fb7860441919d"></a>

### `_Dose`

Identita `SYMBOL-042fb7860441919d`.

```python
_Dose()
```

Interní záznam podané dávky v U s časem, dostupností, zdrojem, typem/podtypem, vazbou na jídlo a příznaky prostřiku/smazání.

**Účinky, chyby a čas:** Bez I/O. Způsobilost výslovně vyhodnocuje vlastnost valid_rapid, nikoli konstruktor.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Pole `insulin_subtype` má typ `str | None`: prázdný subtyp v exportu je `None` = neznámý (majitel 3. 11. 2026; dřív se tiše dosazoval `novorapid`). Dávka s neznámým subtypem do rekonstrukce IOB nevstupuje.

**Návaznosti a ověření:** Loader nejprve vytvoří záznamy a potom z platných sestaví vazby a inzulinový stream.


<a id="symbol-c36d5328a360aa38"></a>

### `_Dose.valid_rapid`

Identita `SYMBOL-c36d5328a360aa38`.

```python
valid_rapid(self) -> bool
```

Vrátí True pouze pro konečné kladné U, kanonický rychlý typ, zdroj jiný než mock a nesmazanou dávku bez prostřiku.

**Účinky, chyby a čas:** Čisté pravidlo. Typ se převádí na malá písmena, ale neořezává; zdroj se ořezává. Pravidlo neověřuje časový vztah k jídlu.

**Návaznosti a ověření:** Platné události mohou být kandidátní akcí i minulým IOB; osamocená dávka bez jídla se z inzulinového streamu nevyřadí.


<a id="symbol-0e3082b1e1fcc526"></a>

### `math_is_positive`

Identita `SYMBOL-0e3082b1e1fcc526`.

```python
math_is_positive(value: float) -> bool
```

Ověří konečnost čísla a ostrou kladnost.

**Účinky, chyby a čas:** Čistá funkce; nečíselný objekt může vyvolat TypeError.

**Návaznosti a ověření:** Částky dávek, odhady sacharidů a výchozí katalogová porce sdílejí tuto kontrolu.


<a id="symbol-2fa5c283af7ab576"></a>

### `_parse_datetime`

Identita `SYMBOL-2fa5c283af7ab576`.

```python
_parse_datetime(value: str | None) -> datetime
```

Normalizuje ISO Z a zkrácený offset, zlomek sekundy upraví na šest číslic, vyžádá pásmo a vrátí UTC datetime.

**Účinky, chyby a čas:** Čistá funkce; prázdný, neplatný nebo bezpásmový čas vyvolá ValueError. Delší zlomek se ořízne, nezaokrouhluje.

**Návaznosti a ověření:** Všechny povinné časy osobního CSV, včetně created_at pro dávky a CGM.


<a id="symbol-e5b866c828d6f21b"></a>

### `_optional_datetime`

Identita `SYMBOL-e5b866c828d6f21b`.

```python
_optional_datetime(value: str | None) -> datetime | None
```

Prázdné pole převede na None, ostatní deleguje povinnému parseru času.

**Účinky, chyby a čas:** Čistá obálka, dědí chyby parseru.

**Návaznosti a ověření:** Deleted_at jídla: jakýkoli platný čas znamená smazanou událost.


<a id="symbol-155a22170f3b2589"></a>

### `_float`

Identita `SYMBOL-155a22170f3b2589`.

```python
_float(value: str | None) -> float | None
```

Ořízne text, desetinnou čárku změní na tečku a převede na float; prázdný či nečíselný text vrací jako None.

**Účinky, chyby a čas:** Čistý parser; NaN a nekonečno zde ponechává. Následná validace závisí na konkrétním poli.

**Návaznosti a ověření:** Odlišuje se od kontextového a veřejného parseru, které nekonečná čísla vyřazují už zde.


<a id="symbol-e50ffa750d85a77e"></a>

### `_bool`

Identita `SYMBOL-e50ffa750d85a77e`.

```python
_bool(value: str | None) -> bool
```

Přijme po ořezu a převodu na malá písmena 1, t, true, yes nebo y; ostatní včetně prázdného pole jsou False.

**Účinky, chyby a čas:** Čistý parser bez chyby pro neznámý text.

**Návaznosti a ověření:** Příznaky kalibrace/smazání CGM a prostřiku/smazání dávky.


<a id="symbol-967be94293194344"></a>

### `_rows`

Identita `SYMBOL-967be94293194344`.

```python
_rows(path: Path) -> list[dict[str, str]]
```

Načte celý čárkový CSV do seznamu slovníků v UTF-8 s podporou BOM.

**Účinky, chyby a čas:** Čtení souboru; chyby souboru a kódování propouští. Žádný zápis.

**Návaznosti a ověření:** Společná vstupní funkce osobního exportu; velký soubor se drží v paměti.


<a id="symbol-3733f17486958243"></a>

### `_require_columns`

Identita `SYMBOL-3733f17486958243`.

```python
_require_columns(path: Path, required: set[str]) -> None
```

Z hlavičky CSV ověří přítomnost předané množiny sloupců.

**Účinky, chyby a čas:** Čtení souboru, při chybějících názvech ValueError s jejich setříděným seznamem. Nevaliduje řádky.

**Návaznosti a ověření:** Výslovně používají inzulinové CSV a soubor offline sacharidů; jiné tabulky mají vlastní následné čtení polí.


<a id="symbol-51fe427f2adce721"></a>

### `_OfflineCarbs`

Identita `SYMBOL-51fe427f2adce721`.

```python
_OfflineCarbs()
```

Neměnná identita potraviny, odhad základních sacharidů v g a třída důvěry.

**Účinky, chyby a čas:** Bez I/O a validace konstruktorem.

**Návaznosti a ověření:** _load_offline_carbs provede validaci před vytvořením; název a poznámka se do objektu nepřenášejí.


<a id="symbol-69df536bccc24385"></a>

### `_source_fingerprint`

Identita `SYMBOL-69df536bccc24385`.

```python
_source_fingerprint(root: Path, names: tuple[str, ...], *, offline_carbs_path: Path) -> str
```

Spojí verzi adaptéru, názvy a binární SHA povinných souborů a verzi/obsah offline sacharidů do jediného SHA s prefixem.

**Účinky, chyby a čas:** Čte celé soubory, nic nepíše. Změna bajtů nebo pořadí předaných názvů změní digest; volitelný kontext zde zahrnut není.

**Návaznosti a ověření:** Výstupní provenience osobního balíku. Nejde o anonymizaci ani kontrolu souhlasu.


<a id="symbol-92cd6bfc2de3a368"></a>

### `_load_offline_carbs`

Identita `SYMBOL-92cd6bfc2de3a368`.

```python
_load_offline_carbs(path: Path) -> dict[str, _OfflineCarbs]
```

Vyžádá pět sloupců, neprázdné jedinečné meal_id, konečný kladný odhad a důvěru high/med/low; vytvoří mapu identit na odhady.

**Účinky, chyby a čas:** Čtení CSV; neplatný řádek nebo duplicita vyvolá ValueError. Název/poznámku pouze vyžaduje v hlavičce.

**Návaznosti a ověření:** Druhá větev rekonstruovaných sacharidů; model odhad nově nevolá.


<a id="symbol-8cb48854e9e05387"></a>

### `_scaled_carbs`

Identita `SYMBOL-8cb48854e9e05387`.

```python
_scaled_carbs(*, base_carbs: float | None, meal: _Meal) -> float | None
```

Při platném základu a katalogové výchozí porci a přesně shodných jednotkách vrátí základ × skutečná porce / výchozí porce.

**Účinky, chyby a čas:** Čistý výpočet; bez podmínek None. Neprovádí převod jednotek ani vlastní kontrolu kladnosti skutečné porce.

**Návaznosti a ověření:** Společné měřítko katalogových i odhadovaných sacharidů. Záporný výsledek musí odmítnout navazující kontrakt.


<a id="symbol-84eaedf15a2f5dd9"></a>

### `_carbs_available_for`

Identita `SYMBOL-84eaedf15a2f5dd9`.

```python
_carbs_available_for(meal: _Meal, offline_carbs: Mapping[str, _OfflineCarbs]) -> tuple[float | None, str, str | None]
```

Nejprve zkusí katalogové sacharidy, potom offline odhad podle meal_id. Vrátí g, původ a důvěru, případně None s důvodem.

**Účinky, chyby a čas:** Čistá volba; nepoužívá dávku ani outcome. Označení user_entered je původ současného exportovaného pole, nikoli historická verifikace.

**Návaznosti a ověření:** Osobní loader přiřadí takto rekonstruovaným sacharidům dostupnost v čase dávky.


<a id="symbol-06a4a97d21d624e6"></a>

### `load_personal_model_b_export`

Identita `SYMBOL-06a4a97d21d624e6`.

```python
load_personal_model_b_export(root: Path, *, offline_carbs_path: Path) -> PersonalMealActionDataset
```

Ověří soubory a schema, načte CGM, jídla, dávky a odhady, vytvoří kandidáty s právě jednou explicitní dávkou a společný inzulinový stream s inventurou.

**Účinky, chyby a čas:** Pouze čte soubory. Chybějící vstup FileNotFoundError, nesprávná meta/verze či řádek ValueError. Pevná identita osobního subjektu; interval pokrytí od první do poslední platné dávky je předpoklad. Není to víceuživatelská souhlasová brána.

**Současný kód** (HEAD `b035f4456`; je i v backendu 1.55.1, revize `d240ba394`, nasazeném 12. 11. 2026): Prázdný `insulin_subtype` načte jako `None` (dřív `novorapid`). Platné rychlé dávky s neznámým subtypem do inzulinového streamu pro rekonstrukci IOB nevstupují; jejich počet (`iob_excluded_unknown_subtype_dose_count`) je v `inventory` i v `metadata` subjektu, seznam ID (`iob_excluded_unknown_subtype_dose_ids`) a `iob_reconstruction_dose_count` jen v `inventory`. Kandidáti akcí jídla (dávka jako rozhodnutí) se tím nemění.

**Návaznosti a ověření:** M0 a navazující B/C offline skripty. Technická kapitola vysvětluje všechny vstupní soubory, párování, časové předpoklady, otisk a význam počtů.


<a id="symbol-e019514041ec926a"></a>

### `load_personal_model_b_export.lambda#1`

Identita `SYMBOL-e019514041ec926a`.

```python
lambda item
```

Řadicí klíč čas dávky a dose_id pro dávky připojené k jídlu.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí před kontrolou právě jedné dávky; nevytváří časové párování nepřipojených dávek.


<a id="symbol-5140832d18bfaaa7"></a>

### `load_personal_model_b_export.lambda#2`

Identita `SYMBOL-5140832d18bfaaa7`.

```python
lambda item
```

Řadicí klíč čas a dose_id pro celý platný inzulinový stream.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** První a poslední událost zároveň vymezují předpokládané pokrytí.


<a id="symbol-69e750b43e806982"></a>

### `load_personal_model_b_export.lambda#3`

Identita `SYMBOL-69e750b43e806982`.

```python
lambda item
```

Řadicí klíč čas jídla a event_id pro kandidátní akce.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí výstupu, odlišné od řazení podle času dávky.


## `backend/services/model_b_public_data.py` — celý modul


<a id="symbol-bd437b9078a09879"></a>

### `PublicMealActionDataset`

Identita `SYMBOL-bd437b9078a09879`.

```python
PublicMealActionDataset()
```

Neměnný obal veřejného datasetu, kandidátních akcí, všech časů jídel po osobách a inventury.

**Účinky, chyby a čas:** Bez I/O a vlastní validace; mapy uvnitř zůstávají měnitelné.

**Návaznosti a ověření:** AZT1D adaptér předává do auditů B; kontrakt zvlášť hodnotí měřitelnost epizody.


<a id="symbol-53b3ba76e7685b89"></a>

### `_float_or_none`

Identita `SYMBOL-53b3ba76e7685b89`.

```python
_float_or_none(value: str | None) -> float | None
```

Převede neprázdný text na konečný float, jinak vrátí None.

**Účinky, chyby a čas:** Čistý parser; NaN a inf odmítá, desetinnou čárku nepřepisuje.

**Návaznosti a ověření:** Bazál, bolus, gramy a složky dávky veřejného CSV; neznalost se nesmí považovat za nulu.


<a id="symbol-956d0757a15f8adb"></a>

### `_azt1d_timestamp`

Identita `SYMBOL-956d0757a15f8adb`.

```python
_azt1d_timestamp(value: str) -> datetime
```

Parsuje YYYY-MM-DD HH:MM:SS jako America/Phoenix a převede do UTC.

**Účinky, chyby a čas:** Čistý parser; neplatný formát ValueError. Nepřijímá všechny alternativy základního public_data adaptéru.

**Návaznosti a ověření:** Párování stejného řádku a rekonstrukce přísného inzulinového streamu.


<a id="symbol-3f84d502c4e86fa7"></a>

### `_strict_azt1d_insulin_subject`

Identita `SYMBOL-3f84d502c4e86fa7`.

```python
_strict_azt1d_insulin_subject(base: PublicSubject, path: Path) -> tuple[PublicSubject, dict[str, object]]
```

Znovu načte CSV a nahradí inzulin subjektu proudem s konečným bazálem 0–15 U/h a známým nezáporným bolusem. Neznámý údaj nebo mezera >10 min rozpojí pokrytí.

**Účinky, chyby a čas:** Čtení souboru; nesprávný čas propouští jako chybu. Bazál tvoří z aktuální rychlosti a minulého intervalu, v původním pořadí CSV. Platný kladný bolus zachová i při neplatném bazálu.

**Návaznosti a ověření:** Zpřísnění obecného AZT1D adaptéru pro B; diagnózy a hranice popisuje technická kapitola. Limit 15 U/h není návod dávkování.


<a id="symbol-8846efe0a5fc3877"></a>

### `_strict_azt1d_insulin_subject.close_coverage`

Identita `SYMBOL-8846efe0a5fc3877`.

```python
close_coverage() -> None
```

Pokud existují obě hrany, připojí uzavřený interval a potom resetuje začátek i předchozí bazální čas.

**Účinky, chyby a čas:** Lokální mutace seznamu a nonlocal proměnných, bez souborového zápisu. Může uložit interval nulové délky.

**Návaznosti a ověření:** Neplatný řádek, dlouhá mezera nebo konec CSV ukončuje souvislý známý inzulinový stream.


<a id="symbol-a7d0ecd1ee8fec28"></a>

### `_strict_azt1d_insulin_subject.lambda#1`

Identita `SYMBOL-a7d0ecd1ee8fec28`.

```python
lambda item
```

Klíč timestamp a event_id pro výsledné inzulinové události.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Konečné řazení nezmění bazální částky dříve spočtené podle pořadí CSV.


<a id="symbol-f6196dbbc8dc85ef"></a>

### `load_azt1d_meal_actions`

Identita `SYMBOL-f6196dbbc8dc85ef`.

```python
load_azt1d_meal_actions(*, tabular_root: Path, source_archive: Path) -> PublicMealActionDataset
```

Načte základní AZT1D, zpřísní inzulin a ze stejných řádků s carbs >=5 g a celkovým bolusem >0 U sestaví kandidáty. Zvlášť eviduje všechna jídla >=5 g.

**Účinky, chyby a čas:** Čtení datasetu a archivu přes základní loader, žádný zápis. Chyby parseru či provenience propouští. FoodDelivered není povinná kladná složka; dostupnost je fyzický timestamp.

**Návaznosti a ověření:** M0 veřejný audit a další B výzkum. Před vytvořením splitu tato funkce již četla řádky všech nalezených osob.


<a id="symbol-bb9ac623161ba91a"></a>

### `load_azt1d_meal_actions.lambda#1`

Identita `SYMBOL-bb9ac623161ba91a`.

```python
lambda path
```

Z názvu Subject N vezme číslo pro pořadí CSV souborů.

**Účinky, chyby a čas:** Čistý callback; neodpovídající název může chybovat při regexové extrakci.

**Návaznosti a ověření:** Stabilní číselné pořadí zdrojových osob.


<a id="symbol-1761806a14f6d197"></a>

### `load_azt1d_meal_actions.lambda#2`

Identita `SYMBOL-1761806a14f6d197`.

```python
lambda item
```

Řadí zpřísněné subjekty podle subject_key.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Deterministické pořadí osob ve výsledném datasetu.


<a id="symbol-294e2f89f36e9cdb"></a>

### `load_azt1d_meal_actions.lambda#3`

Identita `SYMBOL-294e2f89f36e9cdb`.

```python
lambda item
```

Řadí kandidáty podle subjektu, času jídla a event_id.

**Účinky, chyby a čas:** Čistý callback.

**Návaznosti a ověření:** Stabilní pořadí akcí pro následující audit.


<a id="symbol-93058f22613944c8"></a>

### `audit_metabonet_meal_fields`

Identita `SYMBOL-93058f22613944c8`.

```python
audit_metabonet_meal_fields(parquet_path: Path, *, studies: Sequence[str]=('DCLP3', 'DCLP5', 'IOBP2')) -> dict
```

V Parquet spočte po studiích řádky, kladné carbs/bolus a platné meal_label, připojí projektovou politiku, velikost, počet a SHA souboru.

**Účinky, chyby a čas:** Čte přes PyArrow a souborový hash, nic nezapisuje. strict count 0 a NO_KNOWN_CARBS jsou konstanty bez ohledu na počty; neznámou studii odmítá policy_for.

**Návaznosti a ověření:** Inventurní M0 helper, nikoli nové párování strict trojic. Syntetický Parquet s kladnými carbs prokázal rozdíl mezi měřeným počtem a pevným statusem.


<a id="symbol-eb6593dd35926213"></a>

### `freeze_subject_split`

Identita `SYMBOL-eb6593dd35926213`.

```python
freeze_subject_split(subject_keys: Sequence[str], *, dataset_hash: str, holdout_subject_count: int, prior_split: Mapping | None=None) -> dict
```

Při první inicializaci určí role unikátních osob podle SHA verze, zdroje a identity. S předaným platným priorem role zachová, i když se změní zdrojový hash.

**Účinky, chyby a čas:** Čistá funkce. Odmítá neplatné/otevřené/průnikové části, změnu osob nebo velikosti holdoutu. Bez prioru nevyžaduje zvláštní initialize argument; tuto bránu mají vstupní skripty.

**Návaznosti a ověření:** M0 a třífázový výzkum B. Zachování rolí není fyzický zákaz čtení souborů; původní split hash zůstává, nový zdrojový hash se připojí zvlášť.


<a id="symbol-9d30982a3ff57e0d"></a>

### `freeze_subject_split.lambda#1`

Identita `SYMBOL-9d30982a3ff57e0d`.

```python
lambda key
```

Řadicí klíč je SHA verze adaptéru, dataset_hash, účelu holdoutu a identity, doplněný samotnou identitou.

**Účinky, chyby a čas:** Čistý callback bez čtení outcomes.

**Návaznosti a ověření:** Použije se jen při první inicializaci; existující správné role znovu nelosuje.
