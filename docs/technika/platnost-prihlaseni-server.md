# Platnost přihlášení na serveru

[Technická příručka](README.md) · [Mobilní přihlášení](prihlaseni-mobilu.md) · [API přihlášení](../api/autentizace.md) · [Reference obnovy](../reference/backend/platnost-prihlaseni.md) · [Vydání](../zmeny/vydani.md)

Vlastník: správci backendu a klientů. Stav: zdrojově ověřená implementace U9 včetně ochrany při neúspěšném zápisu v backendu 1.40.1; nasazení rozlišuje centrální přehled vydání. Dne 17. října 2026 prošlo 137 izolovaných kontrol původních funkcí, schématu a HTTP cest. Živý server, skutečné přihlášení a souběh PostgreSQL nebyly použity.

## Dva různé tokeny a jeden údaj o platnosti

Přístupový token (access JWT) se přikládá k běžným požadavkům. Má vlastní krátkou platnost, ve výchozí konfiguraci 60 minut. Obnovovací token (refresh) umožňuje získat další access JWT bez opakovaného zadání hesla. Server ukládá otisk obnovovacího tokenu, jeho vlastníka, čas vzniku, konec platnosti a příznak odvolání. Tato relace běžně začíná platností 30 dní.

Odpověď přihlášení i obnovy obsahuje `access_token`, `token_type` a `refresh_expires_at`. Poslední pole říká, do kdy podle právě dokončeného požadavku platí obnovovací relace; není to expirace access JWT. Server je zapisuje jako ISO 8601 v UTC s `+00:00`. Obnovovací tajemství předává cookie `refresh_token`, nikoli tímto datovým polem. Samotné schéma připouští libovolný string nebo `null`; ISO formát zajišťuje router přes `iso_utc`.

Starší klient může nové pole ignorovat. Starší server je nemusí poslat. Absence data není důkazem trvalého přihlášení ani pokynem dopočítat platnost z dnešního dne. Jak ho uchovává a zobrazuje současný mobil, popisuje [mobilní tok](prihlaseni-mobilu.md).

## Přihlášení heslem

`AuthService.login` normalizovaným e-mailem vyhledá uživatele a ověří heslo. Chybějící účet nebo nesprávné heslo zapíše do auditu a vrátí obecnou 401; neaktivní účet rovněž odmítne: backend 1.56.6 (nasazený 25. 11. 2026) i dnes nasazený backend 1.56.11 (8. 12. 2026, Sestava 1.0.0) po správném hesle s 403 `account_deactivated`, dřívější backend 1.56.5 a starší obecnou 401; tato větev audit neúspěchu nezapisuje. Při úspěchu vytvoří access JWT a nové náhodné obnovovací tajemství, předá jeho otisk repozitáři a uloží audit. Teprve po commitu vrátí trojici `(access, refresh, expires_at)`.

Počáteční konec platnosti je `now + REFRESH_TOKEN_EXPIRE_DAYS`. Nastavení `REFRESH_TOKEN_MAX_LIFETIME_DAYS` se zde nepoužívá. Opakované přihlášení proto vytváří další relaci s novým časem vzniku; není pouhým prodloužením starého řádku. Selhání zápisu přihlášení se nepřevádí na úspěch. Ochrana popsaná níže se týká pouze prodloužení již ověřeného refresh tokenu.

## Obnova a přesné pravidlo prodloužení

`POST /api/v1/auth/refresh` přijímá obnovovací token výhradně v cookie. Samotný Bearer ani JSON s tokenem tento endpoint neuspokojí. Chybějící či prázdná cookie se odmítne ještě před službou. Repozitář vyhledá otisk s `is_revoked=False` a `expires_at > now`. Na přesné hranici expirace už relace neplatí. Expirující nebo odvolanou relaci nelze obnovou oživit.

Po nalezení tokenu musí stále existovat aktivní vlastník. Služba si zapamatuje jeho ID, vytvoří access JWT a vypočítá konec platnosti stejného refresh řádku:

```text
kandidát = min(čas obnovy + posuvná délka, vznik relace + maximální délka)
výsledek = max(současná platnost, kandidát)
```

Výchozí posuvná délka je 30 dní a maximální délka 365 dní. Naivní časy bez pásma helper považuje za UTC; časy s pásmem porovnává jako okamžiky. Pokud `created_at` chybí, služba pro tento výpočet použije aktuální čas. Nový konec musí být přísně pozdější, aby se provedl commit; při shodě či pozdějším dosavadním konci žádný zápis nenastane.

| Syntetická situace při obnově | Výsledek |
|---|---|
| Relace vznikla před 10 dny a zbývá jí 1 den | Nově zbývá 30 dní. |
| Do hranice 365 dní zbývá 5 dní | Prodlouží se nejvýše k této hranici. |
| Uložený konec již leží 40 dní v budoucnu | Zůstane 40 dní; obnova jej nezkrátí na 30. |
| Uložený konec leží za hranicí vzniku + 365 dní | Zachová se pozdější uložený konec. Pravidlo nezkrácení má přednost. |
| Token vypršel právě teď | Odmítnutí 401 před výpočtem prodloužení. |

Označení „strop 365 dní“ tedy platí pro nově počítaného kandidáta. Není to bezpodmínečné omezení všech řádků v databázi. Vlastní nastavení například počáteční platnosti 400 dní může tuto dobu přesáhnout už při loginu; konfigurace délky nemá v této implementaci samostatnou kontrolu jejich vztahu. Záporné nebo extrémní hodnoty nejsou doporučeným provozním nastavením a nemají zde ochranu rozsahu; extrémní hodnota může vyvolat chybu práce s datem.

## Když prodloužení nelze uložit

Pokud při změně `expires_at` nebo commitu nastane výjimka, služba se pokusí o rollback. Do varování zapíše ID uživatele a typ chyby, nikoli hodnotu tokenu. Vrátí už vytvořený access JWT a **původní konec platnosti**. Ani případné selhání rollbacku nemění tento návrat. Po rollbacku už nečte atributy uživatele ani tokenového řádku, což zabraňuje nechtěnému asynchronnímu dočítání ORM objektů.

Klient proto může obdržet 200, a přesto se jeho přihlášení neprodloužilo. Rozhodující je vrácené datum. Tato ochrana nezakrývá chyby při hledání tokenu, načtení uživatele, tvorbě JWT nebo výpočtu data; ty leží před chráněným zápisem. Není zde nové automatické opakování commitu.

## Cookie a opakování

Router po úspěšném loginu i refresh nastaví `refresh_token` s `HttpOnly`, `Secure`, `SameSite=Strict` a cestou `/`. `Max-Age` je počet celých zbývajících sekund, zdola omezený nulou. Desetinná část sekundy se zahodí; například zbývajících 0,9 sekundy znamená `Max-Age=0`. Při chybě výpočtu rozdílu použije helper záložních 30 dní. Chybu samotného `set_cookie` nepohlcuje.

Při obnově zůstává hodnota cookie stejná; aktualizuje se její platnost. Nevzniká nový refresh řádek a nedochází k rotaci tajemství. To dovoluje popředí a pozadí telefonu používat stejnou relaci. Samotný tento postup ale nezaručuje pořadí současných zápisů: načtení řádku není uzamčené a běžný ORM update znovu neověřuje, že je nová hodnota vyšší než mezitím uložená hodnota jiného požadavku. Izolované kontroly neprokazují odolnost vůči souběhu na PostgreSQL.

Refresh lze po dobu platné relace opakovat, ale není to operace bez účinků: vydává další access JWT, může zapisovat nové datum a loguje obnovu. Změna hesla a odhlášení mají vlastní pravidla odvolání. Obnovení neodvolává staré access JWT a nemění přístup zařízení Garmin.

## Konfigurace, vazby a důkaz

| Nastavení | Výchozí hodnota | Použití |
|---|---|---|
| `ACCESS_TOKEN_EXPIRE_MINUTES` | 60 minut | Platnost nového access JWT při přihlášení a obnově. |
| `REFRESH_TOKEN_EXPIRE_DAYS` | 30 dní | Počáteční platnost při přihlášení a posuvná délka při obnově. |
| `REFRESH_TOKEN_MAX_LIFETIME_DAYS` | 365 dní | Horní hranice kandidáta při obnově, od vzniku relace. |

Hodnoty jsou výchozí stav kódu, nikoli přečtená konfigurace živého serveru. Provozní změny se načítají přes `Settings` při startu procesu. Rozhraní používá mobilní `AuthApi`, jeho služba na pozadí a klient dohledu; neúspěch lokálního uložení nebo cookie jaru je samostatná vrstva.

Ověření vykonalo původní těla helperů, služeb a routerů, skutečné Pydantic schéma a FastAPI požadavky uvnitř procesu. Původní SQL vyhledání tokenu a jeho následné prodloužení prošly syntetickou databází SQLite v paměti. Hesla, JWT, hodiny, uživatelé, audit i chybující zápisy byly výslovné náhrady. Test zahrnoval selhání commitu i rollbacku, nečtení ORM po rollbacku, přesnou expiraci, cookie, odmítnuté vstupy a kompatibilní `null`. Nešlo o celý server, skutečný omezovač požadavků, penetrační test ani ověření telefonu.
