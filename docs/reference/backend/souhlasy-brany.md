# HTTP, diagnostické, úlohové a tréninkové brány

[Reference](../README.md) · [Brány souhlasů](../../technika/souhlasove-brany.md) · [Rozhodnutí a lhůty](../../technika/souhlasy-server.md)

Úplná reference těchto modulů; dokumentační ověření dohromady obsahuje 18 symbolů šesti souborů a 62 izolovaných kontrol původních těl s explicitními závislostmi.

## Modul `backend/utils/consent_gate.py`

<a id="symbol-528e4272a07b4663"></a>
### `require_consent`

**ID:** `SYMBOL-528e4272a07b4663` · **Umístění:** `backend/utils/consent_gate.py:32`

```python
require_consent(purpose)
```

Továrna dependency: enum převede na value, ostatní vstup na str, ověří kanonický účel a vrátí uzávěr pro daný účel.

**Vstupy, výsledek, účinky a meze:** Neznámý účel vyvolá ValueError již při vytvoření dependency. Samotné vytvoření nečte účet/DB; používá deklarace chráněných HTTP tras.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-c5ac29b2d0a748dd"></a>
### `require_consent._dependency`

**ID:** `SYMBOL-c5ac29b2d0a748dd` · **Umístění:** `backend/utils/consent_gate.py:43`

```python
_dependency(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> None
```

Po vyhodnocení autentizačních/session dependencies zkontroluje consent_enforced. Při vypnutí jen debug log a návrat; při zapnutí volá has_consent a False převádí na 403 consent_required:purpose.

**Vstupy, výsledek, účinky a meze:** Chybu služby nezachytává. Vypnutí této kontroly neznamená odstranění autentizační dependency ani vypnutí samostatné diagnostické brány. Bez vlastní mutace. Původní tělo bylo vykonáno přímo, HTTP resolver dependency nikoli.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

## Modul `backend/utils/diagnostics_consent.py`

<a id="symbol-7b363895fceb0e53"></a>
### `has_diagnostics_consent`

**ID:** `SYMBOL-7b363895fceb0e53` · **Umístění:** `backend/utils/diagnostics_consent.py:45`

```python
has_diagnostics_consent(db: AsyncSession, user_id: int) -> bool
```

Pro zadaný účet vyžádá has_consent účelu analytics_diagnostics.

**Vstupy, výsledek, účinky a meze:** Libovolnou Exception loguje a vrátí False. Neřídí se společným consent_enforced; chrání samostatnou automatickou diagnostickou cestu. Výsledek může zohlednit lhůtu přes ConsentService, ale přístup k DB byl v kontrole nosičem.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-271eec15b058de15"></a>
### `require_diagnostics_consent`

**ID:** `SYMBOL-271eec15b058de15` · **Umístění:** `backend/utils/diagnostics_consent.py:63`

```python
require_diagnostics_consent(current_user=Depends(get_current_user), db: AsyncSession=Depends(get_db)) -> None
```

Načte kontrolu diagnostického souhlasu; True pustí návratem None, jinak loguje a vyvolá 403 consent_required:analytics_diagnostics.

**Vstupy, výsledek, účinky a meze:** Používá get_current_user a get_db. Ani vypnutá obecná brána nenahrazuje toto ověření. Registrovaný volající je ingest app_errors; tato funkce sama neodstraňuje dřívější telemetrii.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

## Modul `backend/utils/consent_pro_ulohy.py`

<a id="symbol-ae1708b5cf4372c2"></a>
### `stav_souhlasu_integraci`

**ID:** `SYMBOL-ae1708b5cf4372c2` · **Umístění:** `backend/utils/consent_pro_ulohy.py:66`

```python
stav_souhlasu_integraci(db: AsyncSession, user_id: int) -> str
```

SELECT status souhlasu third_party_integrations pro účet vyhodnotí přes scalar_one_or_none. Bez řádku missing, přesné granted→granted, jiná nenulová hodnota→revoked.

**Vstupy, výsledek, účinky a meze:** Chybu včetně více řádků zachytí a vrátí nevime s logem. Na rozdíl od ConsentRepository.get nevybírá nejvyšší ID. Nic nezapisuje, nekontroluje lhůtu ani stav jednotlivých integrací; má poskytnout pozorování běžící úloze.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-4af05ab0a56ef5d9"></a>
### `zkontroluj_a_nahlas`

**ID:** `SYMBOL-4af05ab0a56ef5d9` · **Umístění:** `backend/utils/consent_pro_ulohy.py:132`

```python
zkontroluj_a_nahlas(db: AsyncSession, user_id: int, uloha: str) -> bool
```

Zjistí stav souhlasu; granted vrátí True bez varování, ostatní stavy varovně zapíše s názvem úlohy, důvodem a aware UTC časem.

**Vstupy, výsledek, účinky a meze:** Vrací True i při revoked, missing a nevime. Je pozorovací funkcí, nikoli branou zastavující sběr. Volají Libre, Dexcom a wearables úlohy; skutečný výběr aktivních připojení má jinou podmínku. Z logu o nevime nelze odvodit porušení souhlasu.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

## Modul `backend/services/consent_data_gate.py`

<a id="symbol-a18abe023e798138"></a>
### `is_training_eligible`

**ID:** `SYMBOL-a18abe023e798138` · **Umístění:** `backend/services/consent_data_gate.py:25`

```python
is_training_eligible(db: AsyncSession, user_id: int) -> bool
```

Pro jediný účet vrátí ConsentService(db).has_consent pro model_training.

**Vstupy, výsledek, účinky a meze:** Bez vlastní kontroly obecného consent_enforced, bez zápisu. Chyby služby se šíří. Tato odpověď ještě nezahrnuje aktivní training_suppressions, které posuzuje navazující datasetová cesta.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

<a id="symbol-25425b3d816a407a"></a>
### `eligible_training_user_ids`

**ID:** `SYMBOL-25425b3d816a407a` · **Umístění:** `backend/services/consent_data_gate.py:31`

```python
eligible_training_user_ids(db: AsyncSession) -> set[int]
```

V SQL sestaví nejvyšší UserConsent.id pro tréninkový účel každého účtu, připojí odpovídající řádky se status=granted a vytvoří množinu ID. Potom pro každé ID načte zastavené účely a vyřadí trénink po lhůtě.

**Vstupy, výsledek, účinky a meze:** Vrací množinu, bez pořadí a bez zápisu; při vyřazení loguje počet jako text. Neřeší zde is_active uživatele, dostupnost textu ani suppression list. Při vypnuté lhůtě obálka u každého ID skončí bez dalších SQL; jinak jde o další individuální kontroly. Výjimku dependency tato funkce sama nezachytává, její běžný fallback je popsán v reconsent_stav.

**Souvislosti:** [Matice bran a dohledu](../../technika/souhlasove-brany.md) vysvětluje jednotlivé volající, důsledky chyb a druhy neznámého stavu. [Souhlasy](../../technika/souhlasy.md) a [deník](../../technika/denik-odvolani.md) popisují vazbu na odvolání a obnovu. Ověření používá výslovné SQL a službové náhrady; skutečná integrace se neodpojovala.

