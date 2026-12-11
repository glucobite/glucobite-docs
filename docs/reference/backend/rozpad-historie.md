# Rozpad dávky a historie nanečisto: úplná reference

[Reference](../README.md) · [Výklad a souvislosti](../../medicina/rozpad-historicke-davky.md)

Vlastník: historie dávkování a srovnávací výpočty. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

79 syntetických kontrol vykonalo všech deset původních čistých helperů. Bez databáze, síťových služeb a importu aplikace. Aktuální volající vrstvy byly čteny; dokumentační ověření je samostatně nevykonalo a nenahrazuje klinickou či telefonní kontrolu.


## `backend/services/historie_rozpad.py` — celý modul


<a id="symbol-bd2454ff7a8d3ea1"></a>

### `_cislo`

Identita `SYMBOL-bd2454ff7a8d3ea1`.

```python
_cislo(x: Any) -> float | None
```

Převede použitelný skalár na konečný float a jinak vrátí None.

**Účinky, chyby a čas:** Čisté; boolean výslovně odmítá, TypeError/ValueError zachytí. Neomezuje znaménko ani neřeší všechny možné výjimky vlastních konverzních objektů.

**Návaznosti a ověření:** Společný převod rozpadových vstupů. Kladnost porce/ISF kontrolují až jejich vlastní větve.


<a id="symbol-73d5ad879a4d3725"></a>

### `_pole`

Identita `SYMBOL-73d5ad879a4d3725`.

```python
_pole(obj: Any, klic: str) -> Any
```

Přečte klíč slovníku nebo atribut objektu snímku; bez objektu či pole vrátí None.

**Účinky, chyby a čas:** Čisté, bez databázového lookupu. Podporuje běžný dict, ORM objekt a SimpleNamespace.

**Návaznosti a ověření:** Umožňuje shodnou aritmetiku nad uloženým návrhem i syntetickým snímkem.


<a id="symbol-2e4c65ebbc17718e"></a>

### `trend_jako_kalkulacka`

Identita `SYMBOL-2e4c65ebbc17718e`.

```python
trend_jako_kalkulacka(trend: str | None, rychlost: float | None) -> float
```

Vrátí −0,5 U pro falling s rychlostí pod −0,05, +0,5 U pro rising nad +0,05, jinak nulu.

**Účinky, chyby a čas:** Čisté; rychlost musí být konečná, rovnost na prahu neaktivuje úpravu. Samotné znaménko bez odpovídajícího slovního trendu nestačí.

**Návaznosti a ověření:** Dopočet historické dávky; vstupní rychlost v mmol/l/min. Nejde o definici grafické trendové šipky.


<a id="symbol-c90fe109da5cef5d"></a>

### `rozpad_davky`

Identita `SYMBOL-c90fe109da5cef5d`.

```python
rozpad_davky(*, davka: float, snimek: Any=None, cgm_before: float | None=None, iob_before: float | None=None, cgm_trend: str | None=None, cgm_trend_rate: float | None=None, isf: float | None=None, cil: float | None=None) -> dict
```

Ze skutečné první dávky a použitelného snímku nebo dopočtu určí složku na jídlo, korekci, odečet IOB a trend v U, včetně původu a použitých ISF/cíle.

**Účinky, chyby a čas:** Čisté; neplatná dávka vyvolá ValueError. Snímek s suggested_dose≤0 přejde na dopočet; nekladná složka jídla se zde nevyřazuje. Komponenty zaokrouhlí na 2 místa, ISF na 3.

**Návaznosti a ověření:** Builder protokolu a přestavba rozpadu. CALC-MEAL-SPLIT vysvětluje znaménka, nulový snímek, fallback a rozdíl mezi návrhem a skutečnou dávkou. Samotný helper nevybírá dávku ani neověřuje účet.


<a id="symbol-9bf2c964d1f6f31a"></a>

### `_porce_protokolu`

Identita `SYMBOL-9bf2c964d1f6f31a`.

```python
_porce_protokolu(protokol: Any) -> float | None
```

Z první slovníkové akce typu meal získá konečnou kladnou absolutní porci, jinak None.

**Účinky, chyby a čas:** Čisté; přeskočí neslovníkové akce, ale neplatná první meal akce ukončí hledání bez zkoušení druhé.

**Návaznosti a ověření:** Převod části dávky na společnou referenční porci. Porce není automaticky počet katalogových porcí.


<a id="symbol-34abe7bf06df9555"></a>

### `novy_zaklad_nanecisto`

Identita `SYMBOL-34abe7bf06df9555`.

```python
novy_zaklad_nanecisto(protokoly: Iterable[Any], catalog_portion_value: float | None) -> dict | None
```

Nad již vybranými protokoly převede konečné jídelní části na referenční porci, spočítá medián všech částí, vyřadí nekladné a hodnoty nad jeho trojnásobkem a vrátí medián zbytku s počty.

**Účinky, chyby a čas:** Čisté; reference chybějící/nekladná znamená 1, chybějící porce ponechá část beze změny. Bez konečných částí vrátí None; při vyřazení všech mapu s prázdným základem a nulovým počtem. Nemá vlastní minimum tří vzorků.

**Návaznosti a ověření:** suggest_dose používá stejnou historii jako hlavní větev, výsledek ukládá do midi_avg_new a samostatného breakdown. Aktivní midi_avg z celých dávek nepřepisuje. CALC-HISTORY-SHADOW.


<a id="symbol-c9c6cc0c79ef6e4f"></a>

### `snimek_bez_davky`

Identita `SYMBOL-c9c6cc0c79ef6e4f`.

```python
snimek_bez_davky(snimek: Any) -> bool
```

Rozpozná snímek s konečnou nekladnou suggested_dose.

**Účinky, chyby a čas:** Čisté; chybějící nebo neplatné číslo znamená False, nikoli automatický nulový návrh.

**Návaznosti a ověření:** Společná ochrana rozpadu a jídelního podílu B+; název a komentář o nule zahrnují v implementaci i záporné hodnoty.


<a id="symbol-5d0eb258f3fadc9f"></a>

### `podil_jidla_ze_snimku`

Identita `SYMBOL-5d0eb258f3fadc9f`.

```python
podil_jidla_ze_snimku(snimek: Any) -> float
```

Z kladného návrhu rekonstruuje nezápornou jídelní složku a její podíl na součtu s kladnou korekcí.

**Účinky, chyby a čas:** Čisté, vrací podíl 0–1. Bez použitelného kladného návrhu nebo kladného jmenovatele nulu; chybějící dílčí komponenty dosazuje nulou.

**Návaznosti a ověření:** B+ používá podíl snímku návrhu, nikoli meal_part_u protokolu. CALC-BPLUS-SHADOW uvádí přesná znaménka odečtu IOB a trendu.


<a id="symbol-b6d55c6668b7adb2"></a>

### `iob_jidlo_z_davek`

Identita `SYMBOL-b6d55c6668b7adb2`.

```python
iob_jidlo_z_davek(davky: Iterable[dict], snimky: dict) -> float
```

Sečte kladné konečné zbytky dávek násobené jídelním podílem navázaného snímku.

**Účinky, chyby a čas:** Čisté; vynechá chybějící ID/návrh, label ano a nekladný/neplatný zbytek. Sám nekontroluje meal_event_id ani účet a součet neořízne k celkovému IOB.

**Návaznosti a ověření:** Předvýběr dávek patří volajícímu _bplus_nanecisto a jeho podkladům; wrapper doplní vyloučení právě počítaného jídla i ořezání. Vstup zbytek_u je v U.


<a id="symbol-3c94e21f785ac280"></a>

### `bplus_iob_adj`

Identita `SYMBOL-3c94e21f785ac280`.

```python
bplus_iob_adj(current_iob: float, iob_jidlo: float, korekce: float) -> float
```

Pro srovnávací variantu vypočte záporný odečet korekčního IOB a pouze takové části jídelního IOB, která kryje zbývající kladnou korekci.

**Účinky, chyby a čas:** Čisté; jídelní IOB omezí na rozsah celku a výsledek nejvýše odečtem současné větve. Používá float přímo, předpokládá konečný nezáporný celkový IOB od volajícího, není univerzální validátor.

**Návaznosti a ověření:** Výsledek vstupuje jen do _bplus_nanecisto. Bez jídelního IOB přesně odpovídá −round(current_iob,1). Rounding a 324kombinační invariant ověřeny; klinická vhodnost není výsledkem této kontroly.
