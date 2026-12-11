# Odhlášení: schéma, router, rozhodnutí a lookup

[Reference](../README.md) · [Celá autentizace](autentizace.md) · [Kontrakt odhlášení](../../api/odhlaseni.md)

Čtyři změněné či nové symboly odhlášení U7 v pracovním zdroji backendu 1.39.0. Původní AST těla vykonána v111 kontrolách; skutečné FastAPI/Pydantic a kompilace SQL, DB a ověření identity nahrazené pamětí. Nasazení je samostatný stav.


**Platnost dotčených modulů:** `backend/routers/auth.py` — přezkum celého souboru 22. října 2026. Aktuální výklad zachovává stejná pravidla; mění se pouze vymezené textové hlášky. Rozsah ostatních modulů na této stránce se tím nerozšiřuje. [Provedené kontroly a jejich meze](../../vyvoj/overeni-dokumentace.md#overeni-serverove-texty-20261022).

## Modul `backend/routers/auth.py`

<a id="symbol-1fb71fd01d7f3439"></a>
### `LogoutRequest`

**ID:** `SYMBOL-1fb71fd01d7f3439` · **Umístění:** `backend/routers/auth.py:296`

```python
LogoutRequest(_BaseModel)
```

Definuje nepovinné JSON tělo odhlášení pro klienta bez cookie jaru.

**Vstupy, výsledek, účinky a meze:** Refresh_token je volitelný string nebo null, default null, nejvýše 1024 znaků. Pydantic nepřidává trim ani minimální délku; prázdný string službu nespustí, mezery ano. Tělo jako celek je nepovinné. Neplatné tělo může způsobit 422 i při platné cookie, protože se validuje před handlerem. Bez I/O; používá logout.

**Souvislosti:** [HTTP kontrakt a varianty](../../api/odhlaseni.md), [bezpečnostní souvislosti](../../technika/bezpecnost.md) a [mobilní úklid](../../technika/prihlaseni-mobilu.md).

<a id="symbol-9715d08639789cc2"></a>
### `logout`

**ID:** `SYMBOL-9715d08639789cc2` · **Umístění:** `backend/routers/auth.py:314`

```python
logout(response: Response, body: Optional[LogoutRequest]=None, refresh_token: Optional[str]=Cookie(None, alias=REFRESH_COOKIE), credentials: Optional[HTTPAuthorizationCredentials]=Depends(bearer_scheme), service: AuthService=Depends(_get_auth_service))
```

Pokusí se odvolat předloženou obnovovací relaci a při úspěšném dokončení smaže klientskou cookie.

**Vstupy, výsledek, účinky a meze:** Vstup Response, volitelné LogoutRequest, cookie refresh_token, volitelné Bearer credentials a AuthService. Pokud credentials existují, získá uživatele; HTTPException i ValueError převede na neznámé user_id=None, jiné chyby propouští. Neprázdná cookie má přednost před tělem. Je-li token truthy, zavolá service.logout(token,user_id); jinak službu vynechá. Po návratu delete_cookie a200message. Cizí token při platném přístupu neodvolá služba, HTTP zůstane 200. Chyba služby předchází mazání cookie. Bez vlastního limiteru nebo idempotency key; databázový a klientský úklid jsou odlišné kroky.

**Souvislosti:** [HTTP kontrakt a varianty](../../api/odhlaseni.md), [bezpečnostní souvislosti](../../technika/bezpecnost.md) a [mobilní úklid](../../technika/prihlaseni-mobilu.md).

## Modul `backend/services/auth_service.py`

<a id="symbol-4cade585a65db89a"></a>
### `AuthService.logout`

**ID:** `SYMBOL-4cade585a65db89a` · **Umístění:** `backend/services/auth_service.py:295`

```python
logout(self, refresh_token: str, user_id: int | None) -> None
```

Zneplatní jeden obnovovací token podle jeho otisku a uloží audit podle dostupné identity.

**Vstupy, výsledek, účinky a meze:** Get_by_token načte i prošlý či revokovaný token. Je-li známé user_id jiné než vlastník nalezeného tokenu, pouze varovný log bez tajemství a return. Neznámý token spolu s user_id=None skončí bez auditu/commitu. Nalezený neodvolaný řádek nastaví is_revoked=True a flush. Potom audit auth.logout s předanou známou identitou nebo vlastníkem řádku, commit a log access_token_valid. Již odvolaný token se neflushuje, ale znovu audituje a commituje. Neznámý token se známou identitou také audituje. Chyby lookup/flush/audit/commit se propouštějí; služba nemá vlastní rollback. Neodvolává ostatní relace, access JWT ani device tokeny. Bez explicitního row locku; SQL/commit na skutečné DB neověřeny.

**Souvislosti:** [HTTP kontrakt a varianty](../../api/odhlaseni.md), [bezpečnostní souvislosti](../../technika/bezpecnost.md) a [mobilní úklid](../../technika/prihlaseni-mobilu.md).

## Modul `backend/repositories/refresh_token_repo.py`

<a id="symbol-e8ff944022164d8f"></a>
### `RefreshTokenRepository.get_by_token`

**ID:** `SYMBOL-e8ff944022164d8f` · **Umístění:** `backend/repositories/refresh_token_repo.py:54`

```python
get_by_token(self, token: str) -> Optional[RefreshToken]
```

Najde obnovovací token i tehdy, když už expiroval nebo byl odvolán, aby odhlášení znalo jeho vlastníka.

**Vstupy, výsledek, účinky a meze:** Vstup plaintext token, implicitně session a hash_token se serverovým pepperem. Jediná WHERE podmínka je RefreshToken.token==hash_token(token); bez filtru user_id, expires_at a is_revoked. Scalar_one_or_none vrátí řádek nebo None; více řádků či DB chyba se propouští. Pouze SELECT, bez flush či commit. Volá AuthService.logout, která teprve porovná známého uživatele. Tuto metodu nelze zaměnit za get_valid používané při obnově přihlášení.

**Souvislosti:** [HTTP kontrakt a varianty](../../api/odhlaseni.md), [bezpečnostní souvislosti](../../technika/bezpecnost.md) a [mobilní úklid](../../technika/prihlaseni-mobilu.md).
