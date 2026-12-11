# Model C: úplná reference potvrzení IOBP2

[Reference](../README.md) · [Výklad a souvislosti](../../vyvoj/model-c-iobp2.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

Prošlo 45 kontrol původního pandas ingestu, v2 builderu, skutečných malých modelů a kalibrátorů, NPZ, manifestu a samostatné reprodukční větve. Main proběhl jen jako syntetický preflight nebo po současný label guard s náhradními SHA. Původní výzkumná data/cache, celý post-guard běh ani klinická validace použity nebyly.


## `backend/scripts/nightly_model_c_confirm_iobp2.py` — celý modul


<a id="symbol-d3a727285b2724b7"></a>

### `_relative`

Identita `SYMBOL-d3a727285b2724b7`.

```python
_relative(path: Path) -> str
```

Převede cestu pod kořenem repozitáře na relativní text se slash oddělovači.

**Účinky, chyby a čas:** Čisté, cesta mimo kořen ValueError. Nejde o anonymizaci obsahu souboru.

**Návaznosti a ověření:** Klíče manifestu; ověřen odmítnutý vnější kořen a skutečné dokumentační cesty uvnitř repozitáře.


<a id="symbol-323d88cb33997ec5"></a>

### `_verify_header`

Identita `SYMBOL-323d88cb33997ec5`.

```python
_verify_header(path: Path, required: set[str]) -> None
```

Přečte první Latin-1 svislítkový řádek a porovná množinu povinných názvů.

**Účinky, chyby a čas:** Čtení, chybějící názvy RuntimeError, prázdný soubor StopIteration. Neověřuje datové řádky, pořadí ani jedinečnost názvů.

**Návaznosti a ověření:** Součást preflightu; obě chybové větve skutečně ověřeny.


<a id="symbol-5934d11c626aec59"></a>

### `_verify_frozen_inputs`

Identita `SYMBOL-5934d11c626aec59`.

```python
_verify_frozen_inputs(args: argparse.Namespace) -> None
```

Vyžaduje šest souborů s pevnými SHA, ze specifikace odmítne povolený serving/M4 a ověří tři hlavičky.

**Účinky, chyby a čas:** Čte celé soubory pro hash i JSON specifikaci. Neexistence/neshoda RuntimeError, další chyby propaguje. Neověřuje obecně všechny parametry specifikace.

**Návaznosti a ověření:** Před větvením preflight a label guardem. Syntetické skutečné soubory s náhradními SHA ověřily postup i zákaz serving.


<a id="symbol-afec2993d1c2577e"></a>

### `_npz_bytes`

Identita `SYMBOL-afec2993d1c2577e`.

```python
_npz_bytes(arrays: Mapping[str, np.ndarray]) -> bytes
```

Zkomprimuje NumPy pole do paměťových NPZ bajtů.

**Účinky, chyby a čas:** Bez zápisu, bez validace struktury a původu.

**Návaznosti a ověření:** Primární normalizace; syntetický roundtrip ověřen.


<a id="symbol-e32ca0528d22f735"></a>

### `_load_normalized`

Identita `SYMBOL-e32ca0528d22f735`.

```python
_load_normalized(path: Path) -> dict[str, np.ndarray]
```

Vrátí kopie všech NPZ polí s allow_pickle=False.

**Účinky, chyby a čas:** Čtení bez vlastní kontroly SHA; hlavní reprodukční větev kontroluje oba otisky zvlášť.

**Návaznosti a ověření:** Normalizovaná reprodukce; nově vytvořený dokumentační soubor ověřen.


<a id="symbol-dc1ed9ba106ad1e9"></a>

### `_append`

Identita `SYMBOL-dc1ed9ba106ad1e9`.

```python
_append(streams: dict, subject: str, name: str, values: np.ndarray) -> None
```

Neprázdné pole připojí do seznamu konkrétní osoby a pojmenovaného proudu, chybějící slovníky vytvoří.

**Účinky, chyby a čas:** Mění předaný slovník, pole nekopíruje. Prázdný vstup ani nezaloží osobu/proud.

**Návaznosti a ověření:** Chunkový parser; ověřeno prázdno i připojení hodnot.


<a id="symbol-0b1e98d3b6a46daf"></a>

### `_concatenate_or_empty`

Identita `SYMBOL-0b1e98d3b6a46daf`.

```python
_concatenate_or_empty(parts: list[np.ndarray] | None, dtype: np.dtype) -> np.ndarray
```

Spojí seznam polí a převede na požadovaný dtype, nebo vytvoří typované prázdné pole.

**Účinky, chyby a čas:** Čistý výsledek, neověřuje ztrátovost převodu. Při float→int desetinné části zanikají.

**Návaznosti a ověření:** Bezpečné zacházení s osobou pouze jednoho proudu; ověřen prázdný seznam i číselný převod.


<a id="symbol-9b468c83244dc9e6"></a>

### `_parse_iobp2`

Identita `SYMBOL-9b468c83244dc9e6`.

```python
_parse_iobp2(args: argparse.Namespace) -> tuple[dict[str, np.ndarray], dict]
```

Po částech načte iLet, oddělí platné CGM a kladné BolusDelivPrev, ostatní inzulinové složky pouze spočte; průnik osob deduplikuje maximem a předá v2 builderu.

**Účinky, chyby a čas:** Čtení tabulek, bez zápisu. Automatická inference PtID před převodem na text může změnit ID podle chunku; roster nefiltruje a hypo čas se neparsuje. Souhrn obsahuje pevné deklarované SHA, ne vlastní hash kontrolu.

**Návaznosti a ověření:** Celý původní pandas ingest a builder proveden na vymyšlených datech; doložena nulová bazální složka v bolusovém IOB a syntetická změna ID 002→2.0/2.


<a id="symbol-71febead3295ec17"></a>

### `_parse_iobp2.lambda#1`

Identita `SYMBOL-71febead3295ec17`.

```python
lambda item
```

Řadí textová ID dostupných proudů podle délky a textu.

**Účinky, chyby a čas:** Čistý callback; nevrací původní reprezentaci ID ztracenou při pandas inferenci.

**Návaznosti a ověření:** Deterministické pořadí osob před stavbou datových příkladů.


<a id="symbol-06bc8e823d617722"></a>

### `_source_surface`

Identita `SYMBOL-06bc8e823d617722`.

```python
_source_surface(arrays_by_study: Mapping[str, Mapping[str, np.ndarray]]) -> dict
```

Z oddělených vývojových fit a kalibračních osob vytvoří společnou logistickou pipeline a zdrojový Plattův převod s rovnou celkovou vahou studie.

**Účinky, chyby a čas:** Numerické učení v paměti bez souborového zápisu. Nedostatek fitu/tříd může chybovat v podřízené funkci.

**Návaznosti a ověření:** Čtyři vývojové studie ověřuje main. Skutečný malý zdrojový fit proveden, žádné původní cache.


<a id="symbol-c7a8ba602d341898"></a>

### `_absolute_confirmation`

Identita `SYMBOL-c7a8ba602d341898`.

```python
_absolute_confirmation(arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Vyhradí šestnáct cílových osob IOBP2 na ridge-Platt s lambda 20, před fitováním ověří osm hodnoticích osob a dvacet pozitivních oken, pak kalibrační bránu.

**Účinky, chyby a čas:** insufficient_support vrací před predikcí; sám nemá explicitní kontrolu obou hodnoticích tříd. Vrací role, počty, parametry a metriky.

**Návaznosti a ověření:** Skutečný syntetický cílový fit a včasné odmítnutí malé podpory ověřeny; nejde o nový kohortní verdikt.


<a id="symbol-ef19eef577d61ff7"></a>

### `_zero_shot`

Identita `SYMBOL-ef19eef577d61ff7`.

```python
_zero_shot(arrays: Mapping[str, np.ndarray], source: Mapping) -> dict
```

Ze zdrojových predikcí bez cílového učení spočte AUROC/AUPRC, četnost, lift a podporovaná pásma, s rolí descriptive_only_no_gate_effect.

**Účinky, chyby a čas:** Neobsahuje společný supportive boolean ani tři threshold kontroly předchozího skriptu. Predikuje před kontrolou prázdného vstupu; ten může vyvolat ValueError.

**Návaznosti a ověření:** Původní syntetický panel i prázdná chyba ověřeny. Diskriminace neotevírá absolutní bránu.


<a id="symbol-c43404c1c494bffb"></a>

### `_markdown`

Identita `SYMBOL-c43404c1c494bffb`.

```python
_markdown(report: Mapping) -> bytes
```

Vytvoří český UTF-8 report s ingestem, absolutní kalibrací, zero-shot hodnotami, kontextem AID a integritou.

**Účinky, chyby a čas:** Čisté bajty s LF. Pevné tvrzení o uzavřené veřejné cestě a nepoužití kohorty není nově provedená inventura nebo audit.

**Návaznosti a ověření:** Skutečný syntetický report vykreslen a použit při porovnání reprodukce.


<a id="symbol-965e8d508a168700"></a>

### `_manifest`

Identita `SYMBOL-965e8d508a168700`.

```python
_manifest(args: argparse.Namespace, report: Mapping) -> dict
```

Přečte SHA a velikosti specifikace, report JSON/Markdown, NPZ a ingest souhrnu; přidá script SHA, logický hash a pevná rozhodnutí.

**Účinky, chyby a čas:** Read-only souborové metainformace a hashe. Chybějící/vnější cesty nebo klíče chybují; ledger a rodič nejsou mezi pěti artefakty.

**Návaznosti a ověření:** Primární zápis manifestu a reprodukční porovnání. Skutečný manifest nad pěti novými soubory ověřen.


<a id="symbol-e691ecaa53544e90"></a>

### `main`

Identita `SYMBOL-e691ecaa53544e90`.

```python
main() -> None
```

Ověří původ a hlavičky, preflight ukončí PASS, ostatní dnes zastaví label guard. Zachované tělo řídí ledger, jednorázový ingest nebo ověřenou cache, modely, reporty a bajtovou reprodukci.

**Účinky, chyby a čas:** Jednotlivé zápisy, bez transakce a bez O_EXCL. Reprodukce vyžaduje stejný ledger/script a dva cache hashe; porovná JSON/Markdown/manifest, až pak uloží all_pass. Pevná prior nula a minimum dvě nedovolí celkový GO jediným IOBP2 PASS.

**Návaznosti a ověření:** Celé tělo přečteno. Main jen syntetický preflight/aktuální guard s náhradními SHA; původní závěrečná reprodukční AST větev samostatně ověřila shodu a odmítnutí změny. Serving/M4 False.
