# Potřeba obnovení souhlasu a dohled

[Reference](../README.md) · [Brány souhlasů](../../technika/souhlasove-brany.md) · [Rozhodnutí a lhůty](../../technika/souhlasy-server.md)

Úplná reference těchto modulů; dokumentační ověření dohromady obsahuje 18 symbolů šesti souborů a 62 izolovaných kontrol původních těl s explicitními závislostmi.

## Modul `backend/services/reconsent_potreba.py`

<a id="symbol-d2a429d9afac97bb"></a>
### `Verdikt`

**ID:** `SYMBOL-d2a429d9afac97bb` · **Umístění:** `backend/services/reconsent_potreba.py:81`

```python
Verdikt()
```

Neměnná dataclass s potreba True/False/None, stav_souhlasu a volitelným důvodem.

**Vstupy, výsledek, účinky a meze:** True znamená doložený sběr bez doloženého souhlasu; False prokázaně není potřeba tohoto dotazu; None nešlo zjistit. Stav není příkazem k vypnutí a sám nemění účty ani integrace.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-72d07f81d30c02aa"></a>
### `_sbira_se`

**ID:** `SYMBOL-72d07f81d30c02aa` · **Umístění:** `backend/services/reconsent_potreba.py:100`

```python
_sbira_se(pocty: dict[str, int]) -> bool | None
```

Vrací True při jakémkoli kladném počtu; jinak None při záporném počtu nebo menším počtu klíčů než registrovaných integrací; jinak False.

**Vstupy, výsledek, účinky a meze:** Pozitivní důkaz má přednost před jinou neznámou integrací. Úplnost zde ověřuje počtem klíčů, nikoli přesnou množinou jmen; očekává kontrakt pocet_aktivnich_integraci. Přímý neplatný typ může vyvolat výjimku. Bez I/O.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-f774d462bff40798"></a>
### `potreba_obnovit`

**ID:** `SYMBOL-f774d462bff40798` · **Umístění:** `backend/services/reconsent_potreba.py:124`

```python
potreba_obnovit(db: AsyncSession, user_id: int) -> Verdikt
```

Načte pozorovací stav souhlasu. Granted vrátí False bez dotazů na integrace, nevime vrátí None. U chybějícího/odvolaného zjistí počty a podle _sbira_se vrátí False, None nebo True s konkrétním důvodem.

**Vstupy, výsledek, účinky a meze:** Výjimky obou načítacích kroků zachytí a hlásí neznámý výsledek. Přímá chyba nesmluvní mapy v _sbira_se je za těmito try bloky. Nic neblokuje. Volá get_status pro uživatelský příznak; nejisté případy jsou určeny i dohledu.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-093c08950079af11"></a>
### `prehled_pro_dohled`

**ID:** `SYMBOL-093c08950079af11` · **Umístění:** `backend/services/reconsent_potreba.py:172`

```python
prehled_pro_dohled(db: AsyncSession, active_ids: list[int] | None) -> dict
```

Pro seznam aktivních ID vrátí čtyři agregované počty: sbira_bez_souhlasu, odvolano, chybi a nevime. None seznam→všechno None, prázdný→nuly. Jinak načte souhlasy a po jednom dotazu aktivní vlastníky každé ze čtyř integrací.

**Vstupy, výsledek, účinky a meze:** Chyba jedné integrace zachová prokázaný sběr z ostatních; u dosud neprokázaných a bez granted zvyšuje nevime. Chyba souhlasového/dalšího vnějšího bloku vrací vše None. Duplicity souhlasu přepíše posledním neřazeným řádkem; jediná osoba se přes více integrací počítá jednou, vstupní seznam ID se ale nededuplikuje. Bez osobních ID ve výsledku, bez zápisu. Volá admin_dashboard_service; nejde o záruku identity s individuální scalar_one_or_none při duplicitních řádcích.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

