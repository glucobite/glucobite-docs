# Notifikace: serverový archiv, deduplikace a historie

Vlastník oblasti: backend a upozornění. Stav: přezkoumaný aktuální pracovní kód 24. 10. 2026, bez nového dokladu nasazení. [Návod k upozorněním](../uzivatel/upozorneni.md) · [API](../api/operace/notifications.md) · [Devět individuálních definic](../reference/backend/notifikace-archiv-historie.md). Nové vykonané HTTP, SQL nebo poskytovatelské případy: žádné.

## Co přijímá a co nedokazuje

Router registruje `main.py:191` pod `/api/v1/notifications`. POST `/log` archivuje autentizované klientské tvrzení o notifikaci, GET `/log` vrací základní metriky a GET `/history` stránkovaný archiv s textem. Žádná z těchto funkcí neposílá vzdálenou notifikaci, nevytváří provider pokus, nečeká na doručení a neukládá read/kliknutí ACK.

V nalezeném aktivním toku risk monitor pouze loguje risk.alert, proactive monitor zapisuje NotificationLog a mobil si příslušná data pollingem převezme pro lokální zobrazení. Z těchto vlastních zdrojů se vzdálený server push neprokazuje. To není tvrzení o nezkoumaných externích službách nebo skutečném nasazení. Monitor/model/crypto karty už jsou přijaté a tento blok je neduplikuje.

## Vstupy a skuteční mobilní volající

NotificationLogIn má povinný type bez enum/min_length, který se při insertu usekne na 40 znaků. Deklarované optional float metriky dědí finite guard; nemají ale rozsahovou nebo klinickou validaci. Extra je volný dict[str,Any] a zůstává plaintext. Proto finite základna neznamená ověření významu nebo všech vnořených hodnot extra.

Fired_at je optional plain str. Další pole jsou title do 4000/body do 8000 vstupních znaků, channel do 60, client ID a idempotency key do 64, nullable actionable. Nejsou vyžadována ani propojena s OS zobrazením.

Skutečně nalezený BackgroundCgmService._logNotification posílá type, now UTC ISO, metriky a extra; request má 8sekundový timeout a chyby pohltí. Čtená foreground post-meal cesta POSTuje až při svém shown výsledku, opět metriky/extra včetně případného delivered_late, bez title/body/idempotency_key. Toto jsou konkrétní client pravidla, ne obecný důkaz, že libovolný přijatý POST znamenal doručení.

Aktuální přečtená obrazovka NotificationHistoryPage volá NotificationCenter.load, tedy lokální SharedPreferences historii. NotificationCenter.record zde zapisuje jen lokálně. Aktivní vlastní mobilní HTTP GET `/notifications/history` ani GET `/log` caller v prohledaném kódu nalezen nebyl. Schopnost serveru archivovat plný text proto není doloženou plnou synchronizací mobilního textového archivu. Starý UI komentář, že server text vůbec neumí, je naopak užší než současný router.

## Čas, encryption a prázdné hodnoty

POST začne serverovým now UTC. Truthy fired_at zkusí datetime.fromisoformat; ValueError/TypeError tiše ponechá now. Úspěšně parsovaný čas se neoznačí UTC ani neověří na budoucnost/stáří. Validní naive ISO proto není stejně zacházené jako nevalidní text; případné následné DB bind chování se zde nezkoušelo.

Title/body procházejí `_clip`: None a whitespace se změní na null, jinak trim a 2000 znaků. Je to menší uložená mez než raw vstup a klient se nedozví truncation. `_encrypt_text` pak použije encrypt_str. FieldCryptoError/ValueError/TypeError zaloguje jen typ a vrátí null, aby záznam mohl vzniknout bez textu. Plaintext fallback v této zápisové větvi není; jiné výjimky mohou propagovat.

Channel/client ID se jen prázdným řetězcem přes or změní na null, whitespace se netrimuje. Extra a numerické/typové metriky tato cesta nešifruje. Nečetl se klíč, config, databáze nebo záznam skutečného pacienta.

## Deduplikace a transakce

Klíč je `strip(idempotency_key)[:64] or None` a dedup je per user. S neprázdným klíčem první SELECT vrátí existující ID okamžitě. Neporovnává fired_at, type, text nebo metriky a nic neaktualizuje. Replay proto neopraví původně zahozený text. Bez klíče se řádek nevylučuje ani při stejných metrikách/čase.

Nový záznam se addne a commitne. IntegrityError udělá rollback a s klíčem znovu vyhledá stejné user+key. Je-li nalezen, vrátí duplicate; jinak původní chybu propustí. Catch neověřuje název constraintu, jde o následnou existenci stejné identity. Modelový partial unique index tento běžný závod podporuje; žádný SQL případ nebyl spuštěn.

Po úspěšném commitu se provede refresh a odpověď `{id,duplicate:false}`. Chyba refresh/response může nastat po zápisu. U duplicate i nového výsledku dekorátor určuje HTTP 201, ne 200. Záznam ani duplicate bool nedokazují, že člověk upozornění uviděl nebo provedl akci. Endpoint nemá retry/delivery queue a nevyhodnocuje outcome.

<a id="calc-notification-archive-pagination"></a>
## Čtení archivu a offset historie

**Technická karta `CALC-NOTIFICATION-ARCHIVE-PAGINATION`.** Vstupy jsou offset, celkový počet a skutečný počet vrácených položek; výstup has_more je `(offset + počet položek) < total`. Toto porovnání řádkových počtů není potvrzením přečtení či doručení.

| Cesta | Filtry/pořadí | Hranice |
|---|---|---|
| GET `/log` | user_id, fired_at DESC, limit default 100 v 1–500 | Bez textu/decrypt; při stejném fired_at nemá ID tiebreaker. |
| GET `/history` | user_id v count i page, optional since/type, fired_at DESC,id DESC, limit default 50 v 1–200,offset>=0 | Dva dotazy; has_more=(offset+len(items))<total. |

Nevalidní since se tiše ignoruje, čímž časově neomezí historii; validní naive čas se nenormalizuje. Type filtr je přesný bez trim/lower, prázdný se ignoruje. Order by ID stabilizuje shodná razítka, ale offset při souběžných insertech není snapshot/cursor a může položky přesouvat mezi stránkami. Count a page tu nemají společný vlastní lock.

History decryptuje title/body. Legacy plaintext/None projde; při vybraném decrypt selhání může helper vrátit původní ciphertext. Extra zůstává plaintext. Null text může mít příčinu už ve vstupu, clippingu/encryption, legacy datech nebo retenci. Modelové/DB chyby mimo uvedené větve propagují.

Fired_at je čas uvedený klientem nebo fallback serveru, created_at serverový příjem a evaluated_at pozdější vyhodnocení outcome. Outcome hit/miss/na není doručovací ACK a tento router ho ani nepočítá. Přečtená cleanup definice scrubuje text po 365 dnech a defaultně celé řádky nemaže; rozhoduje created_at. Provozní splnění retence z toho nebylo odvozeno.

[Přesná reference](../reference/backend/notifikace-archiv-historie.md) odděluje vstupní tvrzení, archivní zápis, čtení a stránky. Archivní řádek, vyhodnocený outcome a potvrzení doručení mají rozdílný význam.
