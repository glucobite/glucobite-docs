# Počet a deaktivace registrovaných integrací

[Reference](../README.md) · [Brány souhlasů](../../technika/souhlasove-brany.md) · [Rozhodnutí a lhůty](../../technika/souhlasy-server.md)

Úplná reference těchto modulů; dokumentační ověření dohromady obsahuje 18 symbolů šesti souborů a 62 izolovaných kontrol původních těl s explicitními závislostmi.

## Modul `backend/services/integrations_disconnect.py`

<a id="symbol-a517dc48af378d04"></a>
### `Integrace`

**ID:** `SYMBOL-a517dc48af378d04` · **Umístění:** `backend/services/integrations_disconnect.py:64`

```python
Integrace(NamedTuple)
```

Neměnný NamedTuple popisující jeden registrovaný zdroj: klic, importní modul, třída ORM a lidsky_nazev.

**Vstupy, výsledek, účinky a meze:** Čtyři položky INTEGRACE jsou Dexcom, FreeStyle Libre, Garmin Connect a Oura Ring. Jejich společný seznam používá počet, odpojení i přehled obnovy; nejde o seznam všech toků či zařízení aplikace.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-c9b6bf7a041f3f27"></a>
### `_nacti_model`

**ID:** `SYMBOL-c9b6bf7a041f3f27` · **Umístění:** `backend/services/integrations_disconnect.py:92`

```python
_nacti_model(integrace: Integrace)
```

Dynamicky importuje modul uvedený v Integrace a vrátí jeho pojmenovanou třídu.

**Vstupy, výsledek, účinky a meze:** Bez SQL, ale import může vyvolat ImportError nebo AttributeError. Odpojení zachytí pouze ImportError této fáze, počítací obálka zachytí každou Exception. V ověření byly načteny původní modelové deklarace.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-ca0bc0d5a5716762"></a>
### `_deaktivuj`

**ID:** `SYMBOL-ca0bc0d5a5716762` · **Umístění:** `backend/services/integrations_disconnect.py:104`

```python
_deaktivuj(db: AsyncSession, model, user_id: int, nazev: str) -> int
```

UPDATE konkrétního modelu omezuje na user_id a is_active IS TRUE, nastaví False a vrátí int(rowcount or 0). Nenulový počet loguje.

**Vstupy, výsledek, účinky a meze:** Neodstraňuje credentials ani zdravotní historii a necommituje. Jakoukoli Exception zachytí, varuje a vrátí 0, takže nula může znamenat i chybu. Neprovádí lokální rollback/savepoint; dopad skutečné SQL chyby na sdílenou transakci není tímto nosičem prokázán.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-8e9a3f31590c6968"></a>
### `disconnect_all_integrations`

**ID:** `SYMBOL-8e9a3f31590c6968` · **Umístění:** `backend/services/integrations_disconnect.py:151`

```python
disconnect_all_integrations(db: AsyncSession, user_id: int) -> dict[str, int]
```

Postupně načte a deaktivuje čtyři modely společného seznamu, vrátí mapu klíč→počet a souhrnně loguje.

**Vstupy, výsledek, účinky a meze:** Chybějící importovaný model z mapy vynechá, chybu UPDATE převádí _deaktivuj na 0 a pokračuje. AttributeError načtení třídy se šíří. Commit zajišťuje volající revoke nebo přehrání deníku. Nezahrnuje DeviceToken Garmin CIQ ani místní telefonní přihlašovací údaje.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-b1b3253f9c5739d6"></a>
### `pocet_aktivnich_integraci`

**ID:** `SYMBOL-b1b3253f9c5739d6` · **Umístění:** `backend/services/integrations_disconnect.py:187`

```python
pocet_aktivnich_integraci(db: AsyncSession, user_id: int) -> dict[str, int]
```

Pro každý registrovaný model vybere ID vlastních aktivních řádků a vrátí délku seznamu.

**Vstupy, výsledek, účinky a meze:** Při chybě importu nebo dotazu vrátí pro daný klíč -1; nula znamená úspěšně prázdný výběr. Bez zápisu a bez commitu. Používá odvolání před potvrzením a potreba_obnovit; žádná integrace se tím nevypne.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-b3dfb0d144831586"></a>
### `popis_dopadu`

**ID:** `SYMBOL-b3dfb0d144831586` · **Umístění:** `backend/services/integrations_disconnect.py:214`

```python
popis_dopadu(aktivni: dict[str, int]) -> dict[str, list[str]]
```

Z mapy počtů sestaví seznamy zastavi_se a nejiste. Známé klíče jmenuje podle registru: kladná hodnota→zastaví, záporná/chybějící/None→nejisté, nula→bez položky.

**Vstupy, výsledek, účinky a meze:** Neznámé klíče s nenulovou nebo None hodnotou přidá doslovně mezi nejisté. Pořadí známých jmen je pořadí registru, neznámých pořadí vstupu. Bez I/O; jde o vysvětlení předpokládaného dopadu, ne potvrzení skutečného úspěchu UPDATE.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

