# Vysvětlení nabídky historie: úplná reference serveru

[Reference](../README.md) · [Výklad a souvislosti](../../technika/historie-jidla-a-nabidka.md)

Vlastník: serverový doplněk nabídky historie. Platnost: [snímek V1](../../zmeny/vydani.md), kontrola 7. října 2026. Níže jsou všechny vlastní symboly uvedených modulů. Automatické metody dataclass jsou vysvětleny u typu. Typová anotace nenahrazuje validaci.

39 kontrol vykonalo původní službu, SQL nad minimálním modelem v RAM SQLite a samostatný původní try blok doplňku v routeru. Žádný HTTP, telefonní ani klinický průchod. Změna je doložená ve zdrojích; uvedené kontroly nedokládají její nasazení.


## `backend/services/historie_nabidky.py` — celý modul


<a id="symbol-341daf362b1a0714"></a>

### `roztrid_protokoly`

Identita `SYMBOL-341daf362b1a0714`.

```python
roztrid_protokoly(protokoly: Iterable[Any]) -> dict[str, int]
```

Rozdělí předané protokoly na čekající, nehodnotitelné, neúspěšné a úspěšné; úspěšné dále na sdílené, bez vlastní dávky a použitelné.

**Účinky, chyby a čas:** Čisté, bez oprav řádků. Podmínky se uplatňují v pevném pořadí; uspech je nadřazený součet tří kategorií, nikoli další výlučná skupina.

**Návaznosti a ověření:** Informační odpověď po hotovém návrhu. Vlastní dávku rozpoznává společným davky_k_jidlu, neopakuje celou dávkovou validaci.


<a id="symbol-e9d8367ba3a313ad"></a>

### `zapocteno_v_navrhu`

Identita `SYMBOL-e9d8367ba3a313ad`.

```python
zapocteno_v_navrhu(navrh: dict) -> Optional[int]
```

Zjistí platný počet podání z midi_count pouze u návrhu, který historii skutečně zpracoval podle přítomnosti klíče midi_suggestion nebo guardu G7/G12.

**Účinky, chyby a čas:** Čisté; odmítá ne-mapový vstup, boolean, záporný počet, float i text. Vrací None pro neznámé, nikoli automatickou nulu; vnořený breakdown očekává mapu.

**Návaznosti a ověření:** Rozlišuje nedostatek historie od návrhu ukončeného dříve. Přítomnost midi_suggestion s None stále splňuje tuto strukturální podmínku.


<a id="symbol-7fdcc4db44f46796"></a>

### `sestav_pole`

Identita `SYMBOL-7fdcc4db44f46796`.

```python
sestav_pole(pocty: Optional[dict[str, int]], *, meal_id: int, zapocteno: Optional[int], min_podani: int) -> dict
```

Z počtů, ID předlohy, započteného počtu a minima sestaví celé historie_nabidka, včetně příznaku nabídky a rozdílu označeného jako jiná skupina IOB.

**Účinky, chyby a čas:** Čisté; kopíruje vstupní mapu. Rozdíl počítá pouze při známém započteném počtu pod 30, nezáporně; od 30 vrací None. Samotné čítače plně nevaliduje.

**Návaznosti a ověření:** Technická kapitola vysvětluje null/nulu, práh od volajícího a rozdíl mezi aritmetickým odhadem skupiny a přímým přepočtem SQL skupin.


<a id="symbol-8f7ecb5b759d7336"></a>

### `historie_nabidka`

Identita `SYMBOL-8f7ecb5b759d7336`.

```python
historie_nabidka(db, *, user_id: int, meal_id: int, navrh: dict, min_podani: int) -> dict
```

Po dokončeném návrhu načte vlastní protokoly katalogového jídla s nejvyšším ID každé jídelní události, roztřídí je a sestaví doplňující počty.

**Účinky, chyby a čas:** Jediný čtecí SELECT, bez kladného meal_id žádný. Nemá vlastní časový/početní limit ani zápis; chyby propouští routeru, který přidá None a rollback. Hlavní dávku nemění.

**Návaznosti a ověření:** POST /suggest volá až po návrhu a části Na pero. Původní SQL ověřeno RAM SQLite s minimálním modelem, původní routerový try blok samostatně; ne celý HTTP handler.
