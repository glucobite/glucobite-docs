# Bezpečnostní helpery a omezení požadavků

[Reference](../README.md) · [Přístup a ochrana dat](../../technika/bezpecnost.md) · [Přihlášení](../../uzivatel/prvni-spusteni.md)

Vlastník: správce backendu. Vydání: [snímek V1](../../zmeny/vydani.md). Úplná významová reference čtyř modulů: hesla/JWT, politika hesel, šifrování polí a omezení požadavků. Nezahrnuje zatím úplné symbolové karty autentizačních routerů a služeb; jejich vztahy vysvětluje společná technická kapitola.

Každá karta uvádí signaturu, význam vstupů/výstupů, účinky, chyby a návaznosti. Bezpečnostní vlastnosti sestavy vyžadují současně správnou registraci, konfiguraci, proxy a DB; izolovaný helper není jejich důkazem. Ruční čtení doplňuje 46 syntetických kontrol vybraných původních těl s testovací konfigurací. Kontrola nevyužila skutečné účty, síť ani DB. SHA-256 souborů a vazby na kontrolní případy jsou v pracovní evidenci.


## Modul `backend/utils/security.py`


<a id="symbol-01977355222ec082"></a>

### `hash_password`

Identita `SYMBOL-01977355222ec082`.

```python
hash_password(password: str) -> str
```

Z textového hesla vytvoří bcrypt hash přes sdílený CryptContext s faktorem 12. Vrací zakódovaný hash, ne původní heslo.

**Účinky a chyby:** Výpočetně náročná synchronní operace s náhodnou solí. Knihovní chyba se propouští. Politiku délky sama nekontroluje; přesah 72 bajtů se v této sestavě zkracuje.

**Návaznosti:** Seed a hash_password_async; změna hashovací konfigurace není automatická migrace starých hashů.


<a id="symbol-bc433b802d055403"></a>

### `verify_password`

Identita `SYMBOL-bc433b802d055403`.

```python
verify_password(plain: str, hashed: str) -> bool
```

Porovná zadaný text se zadaným uloženým hashem a vrátí bool.

**Účinky a chyby:** Synchronní bcrypt, bez DB. Nesprávný formát hashe může vyvolat knihovní výjimku; False znamená běžnou neshodu. Stejný 72bajtový začátek může projít i s jiným koncem.

**Návaznosti:** verify_password_async a testy; výběr správného účtu patří volajícímu.


<a id="symbol-5d62e1017f55d6f6"></a>

### `_get_bcrypt_semaphore`

Identita `SYMBOL-5d62e1017f55d6f6`.

```python
_get_bcrypt_semaphore() -> asyncio.Semaphore
```

Vrátí pro aktuální event loop semafor se čtyřmi místy, při prvním volání ho založí.

**Účinky a chyby:** Mění weak mapu; potřebuje běžící loop. Limit není sdílen mezi procesy nebo různými loopy.

**Návaznosti:** Obě asynchronní heslové obálky; oddělení loopů umožňuje opakované testovací prostředí.


<a id="symbol-abeec8be78d3da19"></a>

### `hash_password_async`

Identita `SYMBOL-abeec8be78d3da19`.

```python
hash_password_async(password: str) -> str
```

Vstup password předá hash_password v pracovním vlákně až po získání místa semaforu. Vrátí hash.

**Účinky a chyby:** Čeká na kapacitu a nepřenáší CPU práci do hlavního loopu; výjimky se propouštějí. Neprovádí DB commit ani politiku hesla.

**Návaznosti:** Registrace, změna/reset hesla a další služby vyžadující hashování.


<a id="symbol-8b046bb9b0d689b8"></a>

### `verify_password_async`

Identita `SYMBOL-8b046bb9b0d689b8`.

```python
verify_password_async(plain: str, hashed: str) -> bool
```

Vstupy plain/hashed předá verify_password do vlákna s omezením souběhu; vrátí bool.

**Účinky a chyby:** Stejné kryptografické chování jako synchronní varianta. Semafor se uvolní při opuštění bloku; zrušení čekání samo není důkaz zastavení již běžícího vlákna.

**Návaznosti:** Login, změna hesla a potvrzení citlivých účetních operací.


<a id="symbol-2a8ef78c6cf3f71b"></a>

### `create_access_token`

Identita `SYMBOL-2a8ef78c6cf3f71b`.

```python
create_access_token(subject: str, secret_key: str, algorithm: str='HS256', expires_minutes: int=60, expires_delta: timedelta | None=None, extra_claims: dict | None=None) -> str
```

Sestaví sub/exp/type=access a podepíše JWT zadaným klíčem/algoritmem. Použije pravdivé expires_delta, jinak expires_minutes; nulové timedelta tedy spadne do minutové větve.

**Účinky a chyby:** Bez DB. extra_claims aktualizuje celý payload a může přepsat i základní klíče. Jednotky jsou minuty nebo timedelta; chyby encode se propouštějí.

**Návaznosti:** AuthService pro přístup a router/párování pro dlouhý device token s doplňujícími claims.


<a id="symbol-9d1929fbcd984c17"></a>

### `verify_access_token`

Identita `SYMBOL-9d1929fbcd984c17`.

```python
verify_access_token(token: str, secret_key: str, algorithm: str='HS256') -> dict
```

Vrátí dekódovaný payload při platném podpisu a knihovní validaci JWT, omezené na předaný jediný algoritmus.

**Účinky a chyby:** Nepřipojuje DB, nekontroluje aktivní účet, vlastnictví ani odvolání zařízení. JWTError propouští.

**Návaznosti:** AuthService a zařízení; návazná služba doplňuje aplikační podmínky.


<a id="symbol-94b9bf57599f9876"></a>

### `generate_refresh_token`

Identita `SYMBOL-94b9bf57599f9876`.

```python
generate_refresh_token() -> str
```

Vytvoří secrets.token_urlsafe z 64 náhodných bajtů a vrátí text obnovovacího tajemství.

**Účinky a chyby:** Bez DB; samotný návrat nemá expiraci, ta se ukládá vedle otisku.

**Návaznosti:** AuthService.login před vytvořením záznamu RefreshTokenRepository.


<a id="symbol-4083fc6709df6aa5"></a>

### `hash_token`

Identita `SYMBOL-4083fc6709df6aa5`.

```python
hash_token(token: str) -> str
```

Vrátí hex SHA-256 UTF-8 konkatenace tokenu a JWT_SECRET_KEY.

**Účinky a chyby:** Čistý hash se čtením nastavení; není HMAC ani šifrování. Změna JWT klíče změní otisky všech předchozích tokenů zpracovaných tímto helperem.

**Návaznosti:** RefreshTokenRepository a router password_reset; reportové tokeny mají samostatnou implementaci.


## Modul `backend/utils/password_policy.py`


<a id="symbol-f241986560b7f285"></a>

### `PasswordPolicyError`

Identita `SYMBOL-f241986560b7f285`.

```python
PasswordPolicyError(ValueError)
```

Vlastní podtřída ValueError označuje odmítnutí textu hesla.

**Účinky a chyby:** Bez vlastního stavu a metod; zpráva je určena pro převod na validační odpověď.

**Návaznosti:** validate_password; zachytávají registrace, změna a reset hesla.


<a id="symbol-ab2eb1cdc22505a8"></a>

### `validate_password`

Identita `SYMBOL-ab2eb1cdc22505a8`.

```python
validate_password(password: str) -> None
```

Přijme str délky 8–128 včetně, odmítne kratší/delší nebo lower-case shodu s pevným blocklistem. Úspěch None.

**Účinky a chyby:** Bez I/O, chyby PasswordPolicyError. Neprovádí strip, požadavek na znakové třídy ani kontrolu počtu UTF-8 bajtů; osm mezer může projít.

**Návaznosti:** Registrační/resetovací služby a router změny hesla; není totéž co konfigurační kontrola tajemství.


## Modul `backend/utils/field_crypto.py`


<a id="symbol-6f742d696fd07837"></a>

### `FieldCryptoError`

Identita `SYMBOL-6f742d696fd07837`.

```python
FieldCryptoError(RuntimeError)
```

Rozlišuje neexistující datový šifrovací klíč jako RuntimeError.

**Účinky a chyby:** Bez vlastních metod; podmínku vytváří _fernet. Nezahrnuje automaticky každý druh chyby Fernet konstruktoru.

**Návaznosti:** Zápisové služby převádějí nebo propagují; dešifrovací fallbacky ji zachytávají.


<a id="symbol-967e298f8178de16"></a>

### `_fernet`

Identita `SYMBOL-967e298f8178de16`.

```python
_fernet() -> Fernet
```

Z settings.data_encryption_key vytvoří Fernet; text kóduje do bajtů. Chybějící klíč odmítne FieldCryptoError.

**Účinky a chyby:** Bez cache a bez čtení dat, pouze již načtené nastavení. Vadný neprázdný formát může vyvolat ValueError z knihovny.

**Návaznosti:** Všechny šifrovací/dešifrovací helpery při každém použití.


<a id="symbol-595142ce5d85988b"></a>

### `looks_like_token`

Identita `SYMBOL-595142ce5d85988b`.

```python
looks_like_token(value: Any) -> bool
```

Vrátí True jen pro str začínající gAAAAA.

**Účinky a chyby:** Čistá formátová heuristika, ne ověření podpisu, platnosti nebo rozšifrování tokenu.

**Návaznosti:** decrypt_str a is_encrypted_json.


<a id="symbol-51f1e3627f7e0f89"></a>

### `is_encrypted_json`

Identita `SYMBOL-51f1e3627f7e0f89`.

```python
is_encrypted_json(value: Any) -> bool
```

Vyžaduje dict s právě jedním klíčem a hodnotou _enc splňující looks_like_token.

**Účinky a chyby:** Bez I/O. Dodatečný klíč v jinak platné obálce znamená False a zabrání tomuto rozpoznání.

**Návaznosti:** decrypt_json; nepoužívá se jako autentizační kontrola.


<a id="symbol-6e1a45c8a8869dab"></a>

### `is_encrypted_bytes`

Identita `SYMBOL-6e1a45c8a8869dab`.

```python
is_encrypted_bytes(b: Any) -> bool
```

Přijme bytes/bytearray/memoryview a porovná prvních 6 bajtů s prefixem; jiné typy False.

**Účinky a chyby:** Čistá heuristika, ne kryptografická verifikace. Prázdný/krátký vstup False.

**Návaznosti:** Rozpoznání souborového formátu v reportové a úložné cestě.


<a id="symbol-0db7bba08d36d7d2"></a>

### `encrypt_str`

Identita `SYMBOL-0db7bba08d36d7d2`.

```python
encrypt_str(plaintext: Optional[str]) -> Optional[str]
```

None zachová; ostatní vstup převede str, UTF-8, zašifruje a vrátí ASCII token.

**Účinky a chyby:** Nové náhodné šifrování; chybějící/vadný klíč nepohlcuje. Nezapisuje soubor ani DB samo.

**Návaznosti:** Notifikační texty a encrypt_json; před vlastní perzistencí volajícího.


<a id="symbol-1741304a6e9096b1"></a>

### `decrypt_str`

Identita `SYMBOL-1741304a6e9096b1`.

```python
decrypt_str(value: Any) -> Any
```

Nerozpoznaný token vrátí beze změny. Rozpoznaný dešifruje a dekóduje UTF-8.

**Účinky a chyby:** Zachytí vyjmenované kryptografické/typové chyby, zaloguje třídu a vrátí původní vstup. Ciphertext po selhání není úspěšné čtení.

**Návaznosti:** Notifikační čtení a další kompatibilní čteči; podporuje starší plaintext.


<a id="symbol-64b0be91a65592cc"></a>

### `encrypt_json`

Identita `SYMBOL-64b0be91a65592cc`.

```python
encrypt_json(obj: Any) -> Optional[dict]
```

None zachová; objekt serializuje kompaktním JSON s ensure_ascii=False a default=str, zabalí encrypt_str pod _enc.

**Účinky a chyby:** Bez DB; typy nepodporované JSON mohou ztratit původní typ převedením na text. Chyby serializace/šifrování se propouštějí.

**Návaznosti:** Event/error repozitáře a metriky snapshotu reportu před insertem.


<a id="symbol-d3f897b287c6d45a"></a>

### `decrypt_json`

Identita `SYMBOL-d3f897b287c6d45a`.

```python
decrypt_json(value: Any) -> Any
```

Pokud obálka nevyhovuje is_encrypted_json, vrátí původní hodnotu. Jinak dešifruje a json.loads vrátí původní JSON typ.

**Účinky a chyby:** Při vyjmenované chybě loguje a vrátí původní obálku. Nemění DB a nepřešifrovává legacy obsah.

**Návaznosti:** Čtení aplikačních událostí/chyb, statistik/reportových metrik a export uživatele.


<a id="symbol-ab5447d2874874b3"></a>

### `encrypt_bytes`

Identita `SYMBOL-ab5447d2874874b3`.

```python
encrypt_bytes(b: Optional[bytes]) -> Optional[bytes]
```

None zachová, jinak bytes(vstup) šifruje a vrátí token v bajtech.

**Účinky a chyby:** Bez souborového zápisu, chybějící/vadný klíč vyvolá chybu. Volající odpovídá za omezení velikosti.

**Návaznosti:** storage_service a reportová cache před uložením souboru.


<a id="symbol-e8e6ff1effbe7be5"></a>

### `decrypt_bytes`

Identita `SYMBOL-e8e6ff1effbe7be5`.

```python
decrypt_bytes(b: Optional[bytes]) -> Optional[bytes]
```

None zachová; zkusí dešifrovat bajty, při vyjmenované chybě vrací původní bytes.

**Účinky a chyby:** Loguje varování při fallbacku i pro starší plaintext. Návrat nemusí znamenat úspěšné dešifrování; není zde oddělený příznak úspěchu.

**Návaznosti:** Čtení fotografií/dokumentů/cache a datový export; další vrstva musí rozumět očekávanému formátu.


## Modul `backend/middleware/rate_limit.py`

Zdrojová delta z 5. 11. 2026 níže obnovuje `_purge_stale` a `_check` a doplňuje tři skutečné pomocné funkce. Ostatní karty si ponechávají původní datované posudky; shoda jejich těl sama neprokazuje stejné chování po změně společného limiteru. Paměťová okna a limity vysvětluje [technická kapitola](../../technika/bezpecnost.md).


<a id="cfg-58229099f877bc76"></a>
**Místo čtení konfigurace `ENVIRONMENT`** (`CFG-58229099f877bc76`, `backend/middleware/rate_limit.py:74`, `os.getenv`, výchozí `production`). Modul při importu jednou vypočte příznak `_ENABLED`. Limiter je vypnutý jen tehdy, když se hodnota přesně rovná `test`; mezery se neořezávají a velikost písmen se rozlišuje. Chybějící proměnná znamená zapnutý limiter. Všechny limity modulu procházejí funkcí `_check`, která se při vypnutí vrací hned, takže žádný z nich nevrátí 429 ani nezapíše čas požadavku. Pozdější změna prostředí běžícího procesu příznak nepřepočítá. Hodnota není tajemství ani osobní údaj.

<a id="symbol-4be74b166a201ecb"></a>

### `_purge_stale`

Identita `SYMBOL-4be74b166a201ecb`. Vlastní zdrojový rozsah 94–107, revize 5. 11. 2026; běh **NOT_EXECUTED**.

```python
def _purge_stale(now: float) -> None:
```

**Účel:** Úklid nepotřebných klíčů v procesové paměti.

**Vstupy:**

- `now: float`; povinný parametr. Čas, vůči kterému se rozhoduje stáří poslední položky; _check předává time.time().

**Postup a větve:** Nastaví _last_purge=now. Vybere prázdné seznamy nebo klíče s now−poslední_čas >= _okno_klice.get(key,60.0). Smaže jejich záznam z _buckets i _okno_klice. Rozdíl proti starému zdroji je maximum okna na klíč místo jediného _max_window_seen.

**Výstup:** None; nevrací seznam odstraněných klíčů.

**Účinky:** Mění dva procesové slovníky a čas úklidu. Samostatně nezískává zámek.

**Chyby a omezení:** Nemá vlastní catch ani validaci vstupu nebo struktury slovníků; chybné typy mohou selhat.

**Návaznosti:** _check uvnitř _lock, periodicky po 300 s nebo při kapacitním tlaku s odstupem alespoň 1 s.

**Čas a životní cyklus:** Práh stáří je včetně rovnosti; nejde o trvale běžící časovač ani distribuovaný úklid.

**Příklad / kontrola — NOT_EXECUTED:** Klíč s oknem 60 a posledním časem 100 je při now 160 způsobilý k úklidu; jiný klíč s oknem 3600 a posledním časem 100 ještě ne. Prázdný seznam odstraní i uložené okno daného klíče. Jde o ruční očekávání ze zdroje, nikoli provedený test.

<a id="symbol-951c56ac81bd28a0"></a>

### `_check`

Identita `SYMBOL-951c56ac81bd28a0`. Vlastní zdrojový rozsah 110–151, revize 5. 11. 2026; běh **NOT_EXECUTED**.

```python
def _check(key: str, max_requests: int, window_seconds: int = 60) -> None:
```

**Účel:** Sdílená synchronní kontrola klouzavého limitu.

**Vstupy:**

- `key: str`; povinný parametr. Název samostatné procesové skupiny.
- `max_requests: int`; povinný parametr. Horní počet přijatých časů v požadovaném okně.
- `window_seconds: int`; výchozí `60`. Délka aktuálně filtrovaného okna v sekundách.

**Postup a větve:** Při _ENABLED=False vrátí ihned. Jinak přečte systémový čas pomocí time.time(), pod _lock případně provede periodický úklid a načte seznam. Pro nový klíč hlídá 10 000 skupin; při plné kapacitě zkusí úklid pouze pokud poslední byl alespoň před 1 s, poté může vrátit 429. Vyfiltruje t s now−t < window_seconds. Při dosaženém počtu zavolá _uloz bez přidání času a vyvolá 429. Jinak přidá now a zavolá _uloz.

**Výstup:** None při průchodu; HTTPException 429 při plné kapacitě nebo dosažení limitu.

**Účinky:** Čte hodiny; pod threading.Lock mění procesové slovníky. Při neúspěšném kapacitním úklidu může zalogovat agregovaný počet skupin. Odmítnutý pokus kvůli vlastnímu počtu nepřidává nový čas, uloží však filtrovaný seznam i max okno.

**Chyby a omezení:** Nevaliduje znaménko limitu/okna, typy nebo důvěryhodnost klíče; vedle vyjmenovaných 429 nechytá univerzálně další chyby.

**Návaznosti:** Vlastní limitery v témže souboru; nové verification_resend_account_limit jej volá dvakrát. _purge_stale a _uloz jsou přímé pomocné funkce.

**Čas a životní cyklus:** Systémový wall-clock; žádný globální čítač přes více procesů. Restart ztratí stav. Odečet času je před získáním zámku.

**Příklad / kontrola — NOT_EXECUTED:** Při vypnutém limiteru _check nečte čas a nevstoupí do zámku. Při délce filtrovaného seznamu rovné max_requests uloží seznam bez nového času a vyvolá 429. Čas přesně na hranici now−t==window_seconds už neprojde filtrem. Nový klíč při plné kapacitě může skončit 429 i bez předchozího vlastního seznamu. Jde o ruční očekávání ze zdroje, nikoli provedený test.

<a id="symbol-1389e4a51a4a2294"></a>

### `_uloz`

Identita `SYMBOL-1389e4a51a4a2294`. Vlastní zdrojový rozsah 154–159, revize 5. 11. 2026; běh **NOT_EXECUTED**.

```python
def _uloz(key: str, bucket: list[float], window_seconds: int) -> None:
```

**Účel:** Uložení seznamu a dosud nejdelšího okna pro tentýž klíč.

**Vstupy:**

- `key: str`; povinný parametr. Klíč cílové skupiny.
- `bucket: list[float]`; povinný parametr. Seznam časů, uloží se přímým přiřazením bez kopie.
- `window_seconds: int`; povinný parametr. Nově použité okno; dosavadní maximum zvyšuje pouze při větší hodnotě.

**Postup a větve:** Provede _buckets[key]=bucket. Pokud window_seconds > _okno_klice.get(key,0.0), uloží float(window_seconds). Kratší nebo rovná hodnota maximum nesníží.

**Výstup:** None.

**Účinky:** Mění sdílené slovníky, uchovává stejný objekt seznamu. Samostatně nezamyká ani nespouští úklid.

**Chyby a omezení:** Bez vlastního catch a validace; typová nebo konverzní chyba může nastat až po přiřazení seznamu.

**Návaznosti:** Dvě volání v _check: při odmítnutí pro vlastní počet a při úspěšném přidání času; obě uvnitř zámku. _purge_stale později čte okno.

**Čas a životní cyklus:** Maximum okna platí do úklidu záznamu nebo ztráty procesové paměti; nejde o trvalou konfiguraci.

**Příklad / kontrola — NOT_EXECUTED:** Po uloženém okně 3600 nová hodnota 60 maximum pro tentýž klíč nesníží. Přiřazený seznam je stejný objekt, helper jej nekopíruje a sám nezamyká. Jde o ruční očekávání ze zdroje, nikoli provedený test.

<a id="symbol-212af10a140dbd1b"></a>

### `_client_ip`

Identita `SYMBOL-212af10a140dbd1b`.

```python
_client_ip(request: Request) -> str
```

Přednostně vrátí stripnutý X-Real-IP, jinak request.client.host, bez klienta unknown.

**Účinky a chyby:** Nevaliduje IP ani důvěryhodnost hlavičky. Bez I/O; bezpečné použití závisí na proxy přepisu.

**Návaznosti:** IP limitery; neshoda topologie umožní nesprávné sdílení/obcházení skupin.


<a id="symbol-3e60de6ee0460b66"></a>

### `login_rate_limit`

Identita `SYMBOL-3e60de6ee0460b66`.

```python
login_rate_limit(request: Request) -> None
```

Pro oblast přihlášení vezme IP z request přes _client_ip a zavolá _check nad skupinou login:identifikátor, limit 5 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-b0738cd15c3e62ef"></a>

### `register_rate_limit`

Identita `SYMBOL-b0738cd15c3e62ef`.

```python
register_rate_limit(request: Request) -> None
```

Pro oblast registrace vezme IP z request přes _client_ip a zavolá _check nad skupinou register:identifikátor, limit 5 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-ae2a44549f734abe"></a>

### `refresh_rate_limit`

Identita `SYMBOL-ae2a44549f734abe`.

```python
refresh_rate_limit(request: Request) -> None
```

Pro oblast obnova relace vezme IP z request přes _client_ip a zavolá _check nad skupinou refresh:identifikátor, limit 30 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-fa033554dad1160a"></a>

### `password_reset_request_rate_limit`

Identita `SYMBOL-fa033554dad1160a`.

```python
password_reset_request_rate_limit(request: Request) -> None
```

Pro oblast žádost o reset hesla vezme IP z request přes _client_ip a zavolá _check nad skupinou pwreset_req:identifikátor, limit 3 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-7e729e3d62374437"></a>

### `klice_limitu_overeni`

Identita `SYMBOL-7e729e3d62374437`. Vlastní zdrojový rozsah 219–225, revize 5. 11. 2026; běh **NOT_EXECUTED**.

```python
def klice_limitu_overeni(user_id: int, email: str) -> tuple[str, str]:
```

**Účel:** Dvojice samostatných klíčů pro opakované ověření e-mailu.

**Vstupy:**

- `user_id: int`; povinný parametr. Identifikátor převedený int(user_id) do uživatelského klíče.
- `email: str`; povinný parametr. Adresa normalizovaná pomocí (email or "").strip().lower().encode("utf-8").

**Postup a větve:** Spočítá SHA-256 normalizované adresy, použije prvních 16 hex znaků. Vrátí v tomto pořadí verify_resend_user:{int(user_id)} a verify_resend_email:{otisk}.

**Výstup:** tuple[str,str]: klíč účtu a klíč z otisku adresy.

**Účinky:** Lokální import hashlib a výpočet řetězců; žádný zápis bucketů, DB, pošta, log nebo čtení skutečného účtu.

**Chyby a omezení:** Konverze int a operace na nesprávném typu nejsou zachycené. Falsy fallback v těle není deklarací libovolného vstupního typu. Zkrácení otisku nedokládá jedinečnost ani anonymitu.

**Návaznosti:** verification_resend_account_limit; tamní caller v auth.py předává current_user.id a current_user.email.

**Čas a životní cyklus:** Nevytváří token ani ověření vlastnictví adresy; klíče samy nic neomezí, dokud se nepoužijí v _check.

**Příklad / kontrola — NOT_EXECUTED:** Dva syntetické e-maily lišící se okrajovými mezerami a velikostí písmen dají stejnou normalizovanou vstupní posloupnost, bez výpočtu hashe. Nečíselný syntetický user_id může skončit při int(user_id); helper tuto chybu nechytá. Jde o ruční očekávání ze zdroje, nikoli provedený test.

<a id="symbol-1b03b236bfb3dec3"></a>

### `verification_resend_account_limit`

Identita `SYMBOL-1b03b236bfb3dec3`. Vlastní zdrojový rozsah 228–231, revize 5. 11. 2026; běh **NOT_EXECUTED**.

```python
def verification_resend_account_limit(user_id: int, email: str) -> None:
```

**Účel:** Omezení opakované žádosti pro účet i e-mailovou adresu.

**Vstupy:**

- `user_id: int`; povinný parametr. Účet, pro který se tvoří první klíč.
- `email: str`; povinný parametr. Adresa, jejíž normalizovaný otisk tvoří druhý klíč.

**Postup a větve:** Nejdříve vytvoří celou dvojici přes klice_limitu_overeni. Pak v pořadí účet a e-mail volá _check s max_requests=OVERENI_ZNOVU_MAX_ZA_HODINU (3), window_seconds=3600. První výjimka přeruší smyčku.

**Výstup:** None pokud obě kontroly projdou; může propagovat HTTPException 429 nebo chybu tvorby klíčů.

**Účinky:** Přes _check mění procesový stav samostatně pro každý klíč. Po průchodu prvního a odmítnutí druhého se první změna nevrací. Neodesílá ani neplánuje zprávu.

**Chyby a omezení:** Pár není atomická transakce ani jedna společná zamčená operace. Vypnutí _check nezruší předchozí tvorbu klíčů; jiné chyby se nechytají.

**Návaznosti:** Omezené čtení `auth.py`, řádky 395–416: až po větvi již ověřeného účtu a předběžné dostupnosti pošty, před ev.naplanuj_overeni. Starý IP limiter je oddělená endpointová dependency, bez nové plné revize autentizace.

**Čas a životní cyklus:** Dvě klouzavá hodinová okna jednoho procesu; nikoli omezení počtu doručených e-mailů, distribuovaný limit nebo důkaz runtime funkčnosti.

**Příklad / kontrola — NOT_EXECUTED:** První klíč projde, druhý je na limitu: první již spotřebovaný průchod se nevrací zpět. Průchod dvěma limity pouze umožní pokračovat k naplánování; nedokládá odeslání nebo doručení zprávy. Jde o ruční očekávání ze zdroje, nikoli provedený test.

<a id="symbol-333c9ea9de550032"></a>

### `password_reset_rate_limit`

Identita `SYMBOL-333c9ea9de550032`.

```python
password_reset_rate_limit(request: Request) -> None
```

Pro oblast provedení resetu vezme IP z request přes _client_ip a zavolá _check nad skupinou pwreset:identifikátor, limit 5 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-cd625f9c252a9231"></a>

### `account_delete_rate_limit`

Identita `SYMBOL-cd625f9c252a9231`.

```python
account_delete_rate_limit(request: Request) -> None
```

Pro oblast smazání účtu vezme IP z request přes _client_ip a zavolá _check nad skupinou account_delete:identifikátor, limit 5 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-388d1de30697129d"></a>

### `garmin_pair_rate_limit`

Identita `SYMBOL-388d1de30697129d`.

```python
garmin_pair_rate_limit(request: Request) -> None
```

Pro oblast starší párovací cesta Garminu vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair:identifikátor, limit 5 požadavků za 900 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-67a18ed3d56be516"></a>

### `garmin_pair_code_rate_limit`

Identita `SYMBOL-67a18ed3d56be516`.

```python
garmin_pair_code_rate_limit(request: Request) -> None
```

Pro oblast získání párovacího kódu vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair_code:identifikátor, limit 10 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-1faf3ba8259c3be8"></a>

### `garmin_pair_init_rate_limit`

Identita `SYMBOL-1faf3ba8259c3be8`.

```python
garmin_pair_init_rate_limit(request: Request) -> None
```

Pro oblast zahájení reverzního párování vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair_init:identifikátor, limit 6 požadavků za 600 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-2c06508b6310b90b"></a>

### `garmin_pair_lookup_rate_limit`

Identita `SYMBOL-2c06508b6310b90b`.

```python
garmin_pair_lookup_rate_limit(request: Request) -> None
```

Pro oblast hledání reverzní žádosti vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair_lookup:identifikátor, limit 5 požadavků za 900 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-3d05f03f9e925371"></a>

### `garmin_pair_confirm_rate_limit`

Identita `SYMBOL-3d05f03f9e925371`.

```python
garmin_pair_confirm_rate_limit(request: Request) -> None
```

Pro oblast potvrzení párování vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair_confirm:identifikátor, limit 5 požadavků za 900 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-c5f6478816a3e8cc"></a>

### `garmin_pair_user_limit`

Identita `SYMBOL-c5f6478816a3e8cc`.

```python
garmin_pair_user_limit(user_id: int) -> None
```

Pro oblast párování podle vlastníka vezme přímo user_id a zavolá _check nad skupinou garmin_pair_user:identifikátor, limit 10 požadavků za 900 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-b27ae1a2a8337b2f"></a>

### `garmin_pair_poll_rate_limit`

Identita `SYMBOL-b27ae1a2a8337b2f`.

```python
garmin_pair_poll_rate_limit(request: Request) -> None
```

Pro oblast polling výsledku párování vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_pair_poll:identifikátor, limit 90 požadavků za 300 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-6ed1bec6c19801dd"></a>

### `garmin_unpair_rate_limit`

Identita `SYMBOL-6ed1bec6c19801dd`.

```python
garmin_unpair_rate_limit(request: Request) -> None
```

Pro oblast odpojení hodinek vezme IP z request přes _client_ip a zavolá _check nad skupinou garmin_unpair:identifikátor, limit 10 požadavků za 900 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-5898fc2b94519436"></a>

### `crash_report_rate_limit`

Identita `SYMBOL-5898fc2b94519436`.

```python
crash_report_rate_limit(request: Request) -> None
```

Pro oblast ruční crash report vezme IP z request přes _client_ip a zavolá _check nad skupinou crash:identifikátor, limit 5 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-e8e2ab825c3d2064"></a>

### `app_errors_rate_limit`

Identita `SYMBOL-e8e2ab825c3d2064`.

```python
app_errors_rate_limit(request: Request) -> None
```

Pro oblast dávková telemetrie chyb vezme IP z request přes _client_ip a zavolá _check nad skupinou app_errors:identifikátor, limit 12 požadavků za 60 sekund. Úspěch None.

**Účinky a chyby:** Deleguje paměťovou změnu a HTTP 429, samo nemá další I/O ani oprávnění. Výchozí pořadí volání určuje router.

**Návaznosti:** Příslušná auth/reset/account/Garmin/telemetry cesta; vazba na endpoint je odděleně v API registru.


<a id="symbol-70eb12720d976cc0"></a>

### `oura_oauth_start_user_limit`

Identita `SYMBOL-70eb12720d976cc0`. Vlastní zdrojový rozsah 442–448, revize 18. 11. 2026 (HEAD `fa3bffa2d`); běh **NOT_EXECUTED**.

```python
def oura_oauth_start_user_limit(user_id: int) -> None:
```

**Účel:** Omezí vydávání `state` pro připojení prstenu Oura na 20 za 10 minut na jeden účet.

**Vstupy:**

- `user_id: int`; povinný parametr. Identifikátor přihlášeného účtu, převedený `int(user_id)` do klíče skupiny.

**Postup a větve:** Zavolá `_check` nad skupinou `oura_oauth_start:<user_id>` s `max_requests=OURA_OAUTH_START_MAX_ZA_10_MIN` (konstanta modulu, 20) a `window_seconds=600`. Oba začátky přihlášení sdílejí jeden kbelík.

**Výstup:** None, když limit nebyl překročen.

**Účinky:** Přes `_check` zapíše čas požadavku do procesové paměti limiteru; nic dalšího nečte ani nezapisuje.

**Chyby a omezení:** Při překročení propaguje HTTP 429 z `_check`; při `ENVIRONMENT=test` je limiter vypnutý. Paměť je jen v procesu: restart ji smaže a více workerů ji nesdílí.

**Návaznosti:** Těla endpointů `/oura/login` a `/oura/login-url` v `backend/routers/oura.py` (ř. 286 a 303) před založením `state`; volá se z těla, protože potřebuje `current_user.id`. Test: [Testy backendu: zásady ze serveru a limity připojení Oura](../testy/backend-zasady-ze-serveru-a-oura-oauth-limity.md).

**Čas a životní cyklus:** Klouzavé okno 600 s v jednom procesu. Strop je záměrně volný: každé volání zakládá řádek v `oauth_states` (platí 10 minut) a limit brání jen tomu, aby zacyklený klient tabulku nafoukl.

**Zařazení do vydání:** Kód od `ff281cb91` (17. 11. 2026), verze backendu 1.56.0, nasazené 18. 11. 2026 z revize `1dae80729`. Předchozí backend 1.55.3 (`035b7b1a9`) ho neměl.

<a id="symbol-e758ee8ee6ec878c"></a>

### `oura_callback_rate_limit`

Identita `SYMBOL-e758ee8ee6ec878c`. Vlastní zdrojový rozsah 451–456, revize 18. 11. 2026 (HEAD `fa3bffa2d`); běh **NOT_EXECUTED**.

```python
def oura_callback_rate_limit(request: Request) -> None:
```

**Účel:** Omezí `GET /oura/callback` na 30 požadavků za minutu z jedné IP adresy.

**Vstupy:**

- `request: Request`; povinný parametr. IP adresu určí `_client_ip`.

**Postup a větve:** Zavolá `_check` nad skupinou `oura_callback:<ip>` s `max_requests=OURA_CALLBACK_MAX_ZA_MINUTU` (konstanta modulu, 30) a `window_seconds=60`.

**Výstup:** None, když limit nebyl překročen.

**Účinky:** Přes `_check` zapíše čas požadavku do procesové paměti limiteru.

**Chyby a omezení:** Při překročení propaguje HTTP 429 z `_check`; při `ENVIRONMENT=test` je limiter vypnutý. Za proxy závisí na tom, jakou adresu vrátí `_client_ip`.

**Návaznosti:** Závislost dekorátoru `GET /oura/callback` (`Depends(rate_limit.oura_callback_rate_limit)`, `backend/routers/oura.py` ř. 355). Endpoint je bez přihlášení; identitu nese jen `state`. Test: [Testy backendu: zásady ze serveru a limity připojení Oura](../testy/backend-zasady-ze-serveru-a-oura-oauth-limity.md).

**Čas a životní cyklus:** Klouzavé okno 60 s v jednom procesu. Strop jen brzdí záplavu; `state` uhodnout prakticky nejde (náhodný nebo podepsaný HMAC).

**Zařazení do vydání:** Kód od `ff281cb91` (17. 11. 2026), verze backendu 1.56.0, nasazené 18. 11. 2026 z revize `1dae80729`. Předchozí backend 1.55.3 (`035b7b1a9`) ho neměl.

<a id="symbol-72498803743cc3ce"></a>

### `public_report_rate_limit`

Identita `SYMBOL-72498803743cc3ce`.

```python
public_report_rate_limit(request: Request, token: str) -> None
```

Předá request/token do společného reportového limiteru s limitem 30/min pro report-token.

**Účinky a chyby:** Vedle IP počítá otisk tokenu; HTTP 429 z delegáta. Nenese oprávnění otevřít report.

**Návaznosti:** GET veřejného reportu a PDF podle registrace; limit nepřepisuje expiraci tokenu.


<a id="symbol-327402cbc80d32d9"></a>

### `public_report_status_rate_limit`

Identita `SYMBOL-327402cbc80d32d9`.

```python
public_report_status_rate_limit(request: Request, token: str) -> None
```

Předá request/token do společné kontroly s oddělenou skupinou report-status-token 120/min.

**Účinky a chyby:** Používá tutéž IP skupinu 60/min jako otevření reportu; polling tedy sdílí její kapacitu.

**Návaznosti:** Stav přípravy reportu; slouží častějšímu pollingu, ne nové tvorbě tokenu.


<a id="symbol-f5bc44498b13e7d0"></a>

### `_public_report_limits`

Identita `SYMBOL-f5bc44498b13e7d0`.

```python
_public_report_limits(request: Request, token: str, *, token_max_requests: int, token_bucket: str='report-token') -> None
```

Připraví lokalizovaný text, IP a 24znakový hexadecimální SHA-256 otisk tokenu. Nejprve zkontroluje IP 60/min, potom zadaný token bucket a limit.

**Účinky a chyby:** Při druhém odmítnutí už IP pokus byl započten. Chybu HTTP přebalí lokalizovaným detailem a původními hlavičkami; globální handler je následně může zahodit.

**Návaznosti:** Obě veřejné reportové obálky; token není zapsán v plaintext názvu skupiny.
