# Model A: reference noční diagnostiky

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-a-nocni.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 37 kontrol se skutečnými původními numerickými helpery, CGM kontraktem, příznaky, pevným profilem a 2 000 bootstrapy. Modelové prediktory a loader byly výslovně nahrazeny deterministickou syntetickou implementací; main také používá tři náhradní SHA odpovědi. Skutečné váhy, kohorty a produkce použity nebyly.


## `backend/scripts/nightly_model_a_robustness.py` — celý modul


<a id="symbol-ea6753b4b70b688b"></a>

### `_read_cgm`

Identita `SYMBOL-ea6753b4b70b688b`.

```python
_read_cgm(config: Mapping[str, object]) -> dict[str, list[tuple[datetime, float]]]
```

Z ZIP člena Latin-1 a pipe CSV vrátí mapu neprázdných osob na dvojice čas/CGM; konečné hodnoty 9–720 mg/dl dělí 18.

**Účinky, chyby a čas:** Čtení; KeyError/TypeError/ValueError řádku potichu přeskočí. ISO času přepíše tzinfo na UTC bez převodu offsetu. Žádné počítadlo vyřazených řádků.

**Návaznosti a ověření:** _evaluate; syntetické hranice, převod jednotek i čas 12:00+02→12:00Z skutečně ověřeny.


<a id="symbol-50e22aa8b62768f0"></a>

### `_empty_panel`

Identita `SYMBOL-50e22aa8b62768f0`.

```python
_empty_panel() -> dict
```

Vytvoří nový sedmipoložkový akumulátor počtu, součtů absolutních chyb, pokrytí a šířek.

**Účinky, chyby a čas:** Čisté, každý návrat samostatná mutovatelná mapa.

**Návaznosti a ověření:** Tři panely overall/rapid/hypo; prázdný stav ověřen.


<a id="symbol-449c6b3c61012f11"></a>

### `_final_panel`

Identita `SYMBOL-449c6b3c61012f11`.

```python
_final_panel(panel: Mapping[str, float]) -> dict
```

Z akumulátoru vrátí MAE v mmol/l, relativní zlepšení, raw/coherent pokrytí v procentech a šířky v mmol/l, zaokrouhlené na šest míst.

**Účinky, chyby a čas:** Čisté; nula oken vrátí jen count, nulová persistence dává improvement None. Konzistenci sum neověřuje.

**Návaznosti a ověření:** Report; ověřeny přesné MAE 0 a 2, zlepšení 100 %, prázdný i nulový základ.


<a id="symbol-0f97f9942346a4bf"></a>

### `_add`

Identita `SYMBOL-0f97f9942346a4bf`.

```python
_add(panel: dict, *, observed: float, point: float, persistence: float, low: float, high: float) -> None
```

Přidá jeden vzorek do předané mapy; coherent meze min(low,bod)/max(high,bod) zahrnou bod bez změny bodové chyby.

**Účinky, chyby a čas:** Mutuje akumulátor. Pokrytí včetně mezí; raw pořadí mezí neověřuje a může vzniknout záporná šířka.

**Návaznosti a ověření:** _evaluate; explicitní 3–4 proti bodu/skutečnosti 5 i obrácené meze skutečně ověřeny.


<a id="symbol-b25cbdb5f60531fa"></a>

### `_bootstrap`

Identita `SYMBOL-b25cbdb5f60531fa`.

```python
_bootstrap(blocks: Mapping[str, tuple[float, float, int]]) -> dict
```

Z alespoň dvou bloků osoba–den provede 2 000 výběrů s opakováním se seedem 20260721; interval relativního zlepšení tvoří kvantily 2,5/97,5 %.

**Účinky, chyby a čas:** Čisté numerické výpočty, sčítá chyby i počty, neprůměruje procenta bloků. Méně než dva bloky evaluable False; všechna nulová persistence vede k chybě prázdných kvantilů.

**Návaznosti a ověření:** Rapid panel; skutečný bootstrap s přesným CI 50–50 %, jedním blokem i nulovým základem proveden.


<a id="symbol-349748a1de784017"></a>

### `_evaluate`

Identita `SYMBOL-349748a1de784017`.

```python
_evaluate(study: str, config: Mapping[str, object], predictor: LightGbmPredictorBundle) -> dict
```

Načte a seřadí CGM, sestaví skutečné 30minutové vzorky a 18 příznaků, předpoví bod/kvantily, uspořádá kvantily a aplikuje pevný profil; vrátí tři panely a rapid bootstrap.

**Účinky, chyby a čas:** Čte ZIP a volá prediktory přímo, nic nezapisuje a netrénuje. Vyžaduje profil, nepoužije legacy fallback obalového predict. Hypo je budoucí CGM<3,9 a rapid abs(slope)≥0,10; panely se překrývají.

**Návaznosti a ověření:** Původní builder/profil i bootstrap skutečně provedeny s explicitně náhradními modely: 98 CGM, 74 oken. Modelové váhy ani reálné kohorty nebyly použity.


<a id="symbol-381e8688409f6644"></a>

### `_evaluate.lambda#1`

Identita `SYMBOL-381e8688409f6644`.

```python
lambda 
```

Vytvoří nový seznam dvou součtů chyb a počtu pro dosud neznámý rapid blok.

**Účinky, chyby a čas:** Factory defaultdict; každý klíč má vlastní seznam.

**Návaznosti a ověření:** Synteticky ověřeny dva samostatné bloky osob.


<a id="symbol-27b823465bf40f17"></a>

### `_evaluate.lambda#2`

Identita `SYMBOL-27b823465bf40f17`.

```python
lambda value
```

Vrátí délku ID a ID jako klíč řazení osob.

**Účinky, chyby a čas:** Čistý callback, nejde o plné číselné parsování ID.

**Návaznosti a ověření:** Syntetické osoby 2 a 10 se zpracovaly v tomto pořadí.


<a id="symbol-a22d0cb24bd508bd"></a>

### `_evaluate.lambda#3`

Identita `SYMBOL-a22d0cb24bd508bd`.

```python
lambda item
```

Vrátí timestamp dvojice čas/hodnota pro řazení osoby.

**Účinky, chyby a čas:** Čistý callback, shody zachovají původní pořadí stabilního sortu.

**Návaznosti a ověření:** Před tvorbou RawCgmReading a společných vzorků.


<a id="symbol-a2262e216d3994fc"></a>

### `_markdown`

Identita `SYMBOL-a2262e216d3994fc`.

```python
_markdown(report: Mapping) -> bytes
```

Vytvoří český UTF-8 Markdown s pevnou rolí/datací a tabulkou chyb a coherent pokrytí tří panelů.

**Účinky, chyby a čas:** Čisté bajty. Raw podrobnosti zůstávají v JSON; None improvement může zobrazit None %. Nevytváří PASS/FAIL bránu 75–85 %.

**Návaznosti a ověření:** Syntetický report skutečně vykreslen; nejde o nový důkaz klinické přesnosti.


<a id="symbol-b20ba35b4bed0faa"></a>

### `main`

Identita `SYMBOL-b20ba35b4bed0faa`.

```python
main() -> None
```

Ověří SHA specifikace a dvou ZIP, načte registry bez požadavku serving, vyhodnotí oba cíle a jednotlivě atomicky zapíše JSON/Markdown.

**Účinky, chyby a čas:** Neparsuje spec ani explicitně neporovná ID modelu s ní. Nemá ledger/reproduce ani transakci obou souborů. Současná role nemění fáze ani produkci.

**Návaznosti a ověření:** Celý původní tok proveden s výslovně náhradním loaderem modelu a třemi SHA odpověďmi na nových ZIP v dokumentaci; odmítnuta chybná SHA a ověřeno přijetí odlišného model_id od loaderu.
