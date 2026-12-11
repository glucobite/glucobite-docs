# Serverové souhlasy a studijní souhrn

[Reference](../README.md) · [Technický výklad](../../technika/dohled-server-souhlasy-studie.md) · [Účty a souhlasy](../../dohled/ucty-a-souhlasy.md)

Vlastník: vývoj backendu a souhlasových procesů. Sedm původních funkcí,51 kontrol se syntetickými výsledky. Technický popis nevyjadřuje právní schválení. [Platnost vydání](../../zmeny/vydani.md).

## Modul `backend/services/admin_dashboard_service.py`

<a id="symbol-567d28c1d8c2b190"></a>
### `_consent_breakdown`

**ID:** `SYMBOL-567d28c1d8c2b190` · **Umístění:** `backend/services/admin_dashboard_service.py:1317`

```python
_consent_breakdown(db: AsyncSession)
```

Sestaví rozpis udělení a odvolání pro každý kanonický účel mezi aktivními účty.

**Vstupy, výsledek, účinky a meze:** Načte množinu aktivních User.id, dotazem GROUP BY user_id,purpose a HAVING count>1 zjistí duplicity a potom načte časy souhlasů. Revoked_at ne-None má přednost, jinak granted_at ne-None→granted, jinak vnitřní unknown. Mapa purpose/uid přepisuje při duplicitě posledním načteným řádkem; dotaz nemá ORDER BY. Výstup pro CONSENT_PURPOSES: granted/revoked podle mapy, unknown=max(0,n_active-len(states)). Existující řádek bez obou časů je tedy vynechán ze všech tří čísel, přestože v mapě dostal unknown. Chybějící řádek se naopak do unknown započte. Nečte status ani consent_version. Vrátí seznam a conflict, žádná osobní pole. Bez vlastního _probe/except; get_accounts_consents také tento call nezachytí.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-dfd3ac9a4171d373"></a>
### `_aktivni_ids`

**ID:** `SYMBOL-dfd3ac9a4171d373` · **Umístění:** `backend/services/admin_dashboard_service.py:1365`

```python
_aktivni_ids(db: AsyncSession) -> list[int] | None
```

Vrátí ID aktivních účtů pouze jako interní podklad navazujících kontrol.

**Vstupy, výsledek, účinky a meze:** V _probe vykoná select User.id where is_active is True a vrátí list scalars all, bez řazení a deduplikace navíc. Chyba→None, prázdný úspěšný výsledek→[]. Volá get_accounts_consents pro _reconsent_stav a _sber_bez_souhlasu. Identifikátory touto funkcí nejdou do odpovědi; výsledek není sám počet skutečných pacientů, servisní účty se zde nevyřazují.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-8fe8fb72f0ba50ec"></a>
### `_reconsent_stav`

**ID:** `SYMBOL-8fe8fb72f0ba50ec` · **Umístění:** `backend/services/admin_dashboard_service.py:1382`

```python
_reconsent_stav(db: AsyncSession, active_ids: list[int] | None) -> dict
```

Spočítá aktivní účty čekající na nové znění již uděleného souhlasu.

**Vstupy, výsledek, účinky a meze:** Čte lhůtu a přepínač zastavení ze settings; vstup active_ids=None→neznámé počty, []→ceka 0, po_lhute0 jen při určené lhůtě. Prázdná množina účelů s textem→neznámé počty. Ze všech aktivních ConsentVersion vybere nejvyšší číslo pro každý účel s textem; žádná odpovídající aktivní verze→nuly. Potom vybere souhlasové řádky aktivních ID, jen status=granted a verzeNone nebo menší než aktivní. Deduplikuje čekající osoby přes účely. Věk je floor((now-created_at aktivní verze)/86400), naivní čas UTC; nejdelší věk může být záporný u budoucí verze. Po lhůtě jen celé dny>lhuta. Chybějící created_at zachová čekání bez stáří, nepřičte po lhůtě. Oba SQL dotazy mají _probe, chyby vracejí neznámé počty. Nezastavuje sběr a neuděluje souhlas; oznamuje přepínač. Aktuální default v config.py je 10 dní, nikoli None ze starého docstringu.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-cc630a28d6237e3b"></a>
### `_sber_bez_souhlasu`

**ID:** `SYMBOL-cc630a28d6237e3b` · **Umístění:** `backend/services/admin_dashboard_service.py:1516`

```python
_sber_bez_souhlasu(db: AsyncSession, active_ids: list[int] | None) -> dict
```

Předá zjištění aktivních integrací bez souhlasu specializované službě.

**Vstupy, výsledek, účinky a meze:** Await reconsent_potreba.prehled_pro_dohled(db,active_ids), výstup vrátí beze změny. Import nebo call Exception→mapa sbira_bez_souhlasu/odvolano/chybi/nevime se čtyřmi None. Návratový typ zde nevaliduje; delegát vracející None dá None. Volá get_accounts_consents; vlastní SQL a pravidla patří delegátovi, tento obal sám nic nezastavuje ani nepotvrzuje skutečný přenos dat.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-3d8fb60647346568"></a>
### `_consent_texty_stav`

**ID:** `SYMBOL-3d8fb60647346568` · **Umístění:** `backend/services/admin_dashboard_service.py:1537`

```python
_consent_texty_stav(locale: str='cs') -> dict
```

Zobrazí technickou úplnost katalogu souhlasových textů pro zvolený jazyk.

**Vstupy, výsledek, účinky a meze:** Výchozí locale=cs, stejné locale předá ucely_bez_textu a ucely_s_textem. Uplny=not bez, dostupné účely seřadí, vrátí důvody chybějících textů a locale. Exception→uplny/s_textem/bez_textu None s ponechaným locale. Volá get_accounts_consents i ve zkrácených chybových nebo suppressed větvích. Nehodnotí právní vhodnost textu a neověřuje, co četl konkrétní člověk. Historický komentář o chybějícím report_sharing není současným seznamem účelů; autoritou je katalog a kanonický enum.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-48d0ecb39530c4d7"></a>
### `get_accounts_consents`

**ID:** `SYMBOL-48d0ecb39530c4d7` · **Umístění:** `backend/services/admin_dashboard_service.py:1566`

```python
get_accounts_consents(db: AsyncSession) -> dict
```

Spojí účty, rozpis souhlasů, katalog a dvě různé provozní kontroly.

**Vstupy, výsledek, účinky a meze:** Nejdříve _accounts_counts, inactive odečtením; enforcement podle truthiness consent_enforced. Active None→unknown/fresh, enforcement v odpovědi unknown, katalog zachován, bez reconsent/sběr. Alternativní suppression zachová účty/enforcement/katalog, ale vynechá další osobní agregáty. Běžná cesta await _consent_breakdown bez try, pak _aktivni_ids, anonymization podle počtu aktivních účtů, katalog, reconsent a sběr. State je conflict pouze při duplicitě, jinak ok i s neznámými doplňkovými panely. Obálka runtime/fresh neznamená právní schválení. Volá router accounts-consents; žádné grant/revoke, publikace textu nebo změna sběru.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).

<a id="symbol-560a54a7d2d806ae"></a>
### `get_study_summary`

**ID:** `SYMBOL-560a54a7d2d806ae` · **Umístění:** `backend/services/admin_dashboard_service.py:1659`

```python
get_study_summary(db: AsyncSession) -> dict
```

Zrekonstruuje počty a náborovou řadu účtů založených přes studijní pozvánku.

**Vstupy, výsledek, účinky a meze:** Jeden SELECT User.created_at/is_active where created_via=study_invite, LIMIT200000 bez řazení; SQL chyba→unknown/None. Total je počet vrácených řádků, active jejich truthy is_active, inactive rozdíl, active_last_7d vždyNone. Data s created_at převede na UTC den (naivní UTC), seskupí, seřadí a vytvoří date-only body s denním počtem a kumulací. Chybějící datum zůstává v total, ale není v řadě. Při více než 200 dnech ponechá posledních 200 až po výpočtu úplné kumulace. Nepoužívá k-potlačování a nefiltruje aktivní účty. Nevrací pozvánkové kódy nebo ID, nehodnotí skutečnou aktivitu ve studii či její výsledky. Prázdná studie má ok/fresh s nulovým počtem a[]. Chyba po SQL try může uniknout.

**Souvislosti:** [Složení souhrnu](../../technika/dohled-server-souhlasy-studie.md), [katalog](../backend/souhlasy-katalog.md), [obnovení a sběr](../backend/souhlasy-obnoveni.md), [studijní šablona](study-stranka.md) a [historie](server-historie.md).
