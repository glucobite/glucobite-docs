# Přístup, relace a ochrana uložených dat

[Technická příručka](README.md) · [Konfigurace](../instalace/konfigurace-backendu.md) · [Účet a data](../uzivatel/ucet-a-data.md) · [Obnova](../provoz/obnova.md)

Vlastník: správci backendu, klientů a provozu. Vydání: [snímek V1](../zmeny/vydani.md). Stav: čtení autentizačních a šifrovacích cest, omezení požadavků a síťové konfigurace. Nejde o penetrační test nebo prohlášení o úplné bezpečnosti systému.

## Různé druhy přístupu

| Přístup | Ověření | Rozsah |
|---|---|---|
| Uživatel | Bearer JWT, načtený existující aktivní účet | Příslušné účtované API; další závislosti řeší souhlasy a vlastnictví zdrojů. |
| Správce | Běžný uživatel a `is_admin` | Výslovně správní operace, například pozvánky. Není automatickým oprávněním libovolného zařízení. |
| Interní dohled | JWT správce a samostatný servisní klíč | Omezené interní API, provozní řezy a auditní zápis. |
| Stavový servis | `STATUS_API_KEY` | Vyjmenované stavové cesty; poslední jídlo obsahuje zdravotní údaje jednoho nakonfigurovaného účtu. |
| Zařízení Garmin | JWT s device claimy a případným `jti`, kontrola odvolání | Jen cesty výslovně přijímající zařízení. Běžná uživatelská dependency device token odmítá. |
| Držitel reportového odkazu | Samostatný token, jeho platnost, odvolání a brány reportu | Konkrétní zpřístupněný report. Znalost odkazu je přístupovým prostředkem. |

Autentizace určí účet, ale sama nedokazuje vlastnictví řádku. Konkrétní router/repozitář musí omezit dotaz podle vlastníka; technický čtenář má tuto vazbu ověřit v [API referenci](../api/README.md). Jedna obecná kontrola JWT není důkazem izolace všech endpointů.

## Přihlášení a obnovení relace

Přihlášení vyhledá účet podle e-mailu a ověří bcrypt hash hesla. Použitý kontext má pracovní faktor 12. Asynchronní helper provádí výpočet mimo hlavní smyčku a omezuje souběh na čtyři bcrypt operace v daném event loopu. Neplatné údaje mají obecnou 401; neaktivní účet se rovněž nepřihlásí.

Při úspěchu server vytvoří krátkodobý přístupový JWT a náhodný obnovovací token. JWT obsahuje `sub`, `exp` a `type=access`; výchozí platnost je 60 minut. Obnovovací token má v DB uložen pouze SHA-256 otisk řetězce `token + JWT_SECRET_KEY`. Jeho platnost je při vydání odvozena z nastavení, standardně 30 dní.

Přihlašovací router předá přístupový token v JSON a obnovovací token v cookie `refresh_token` s `HttpOnly`, `Secure` a `SameSite=Strict`. Cookie má `Max-Age` podle zbývajících celých sekund vrácené platnosti; při chybě výpočtu rozdílu použije záložních 30 dní. JSON navíc obsahuje `refresh_expires_at`, datum platnosti obnovovací relace. Na obyčejném HTTP nelze očekávat stejné browser chování Secure cookie jako na HTTPS.

Obnova relace přijímá cookie, kontroluje její DB otisk, neodvolaný stav, čas a aktivní účet. Vrací nový přístupový JWT a pokusí se prodloužit stejnou obnovovací relaci; tajemství se neotáčí. Výchozí kandidát je dalších 30 dní nejvýše do 365 dní od vzniku, dosavadní pozdější platnost se nezkracuje. Při chybě zápisu vrátí access JWT a staré datum. Přesné hranice, cookie a souběh vysvětluje [platnost přihlášení](platnost-prihlaseni-server.md).

Odhlášení podle [zdrojového kontraktu U7](../api/odhlaseni.md) může odvolat předložený refresh i bez platného přístupového tokenu; známou identitu porovná s vlastníkem. Cookie smaže až po úspěšném dokončení. Dostupnost této změny závisí na verzi serveru. Neodvolává tím automaticky již vydaný přístupový JWT. Změna hesla kontroluje staré heslo, odlišnost nového a jeho politiku; odvolá všechny refresh tokeny účtu. Existující access tokeny dál podléhají vlastní expiraci a kontrole aktivního účtu; zařízení mají samostatnou evidenci odvolání.

## Registrace a heslová politika

Povolená veřejná registrace a studijní pozvánka jsou různé větve. Obě kontrolují heslo, vytvářejí profil, výchozí kategorie a kopii šablony IOB. Obsazený e-mail má stejnou obecnou přijatou odpověď jako nový; nevzniká nový duplicitní účet ani automatické přihlášení. Studijní větev navíc ověřuje a spotřebuje použitelnou pozvánku a označuje e-mail jako ověřený podle tohoto procesu.

Politika `validate_password` přijímá text dlouhý 8–128 znaků a odmítá pevný seznam běžných hesel bez ohledu na velikost písmen. Nevyžaduje konkrétní složení znakových tříd. To je skutečné pravidlo programu, nikoli posouzení síly každého hesla, které projde.

V použité sestavě se bcrypt vstup za **72 bajty** tiše zkracuje. Dvě hesla se stejnými prvními 72 bajty a odlišným koncem proto při syntetické kontrole prošla jako shodná. Limit znaků ve formuláři tuto hranici nehlídá; vícebajtové znaky ji mohou dosáhnout dříve. Jde o doložené omezení současné implementace, ne o doporučenou politiku. Chování odpovídá popisu výchozího `truncate_error=False` v [dokumentaci Passlib bcrypt](https://passlib.readthedocs.io/en/stable/lib/passlib.hash.bcrypt.html), oddíl Interface a Security Issues.

Konfigurační validator vyžaduje pro veřejnou registraci příznak `EMAIL_VERIFICATION_ENABLED`. V přečtené běhové větvi registrace však není odeslání ověřovacího e-mailu; `login` a `get_current_user_from_token` nekontrolují `email_verified`. Samotné zapnutí tohoto příznaku tedy nedokládá hotový proces ověření vlastnictví e-mailu. Veřejná registrace je ve výchozí konfiguraci vypnutá. Tento bod je překážkou tvrzení, že zapnutím příznaků vznikne plně ověřený veřejný registrační tok.

## Token zařízení a odvolání

Token zařízení standardně platí 365 dní. Změna ani obnova hesla ho neodvolá, odvolá ho jen odpojení zařízení ([známý problém V19](../zmeny/zname-problemy.md#spárované-hodinky-zůstanou-připojené-i-po-změně-hesla)). Nové vydání eviduje náhodné `jti`, účet, typ, model a expiraci. Seznam ukazuje i odvolané položky. Odvolání je omezeno vlastníkem; další použití evidovaného odvolaného či neznámého `jti` odmítne autentizační cesta.

Existuje kompatibilní větev tokenů bez `jti`: požadavek na povinné `jti` je v kódu vypnutý. Takový starý token se v nové evidenci nemusí zobrazit a nejde jednotlivě odvolat přes její řádek. Při chybě naznačující chybějící tabulku tokenů kontrola odvolání také pokračuje bez výsledku, s varováním; jiné běžné chyby kontroly vedou k odmítnutí. Proto je součástí provozního ověření i správné schéma, ne jen podpis JWT.

Zápis `last_seen_at` je omezen nejvýše na jednu aktualizaci za hodinu. Hlášená verze widgetu má vlastní formát tří čísel a obnovu nejpozději po 24 hodinách při dalším vhodném požadavku. Tyto časy nejsou úplným záznamem každého kontaktu hodinek. Podrobnosti párování popisuje [widget](garmin-widget.md).

## Síťová hranice a browser

Kontejnerová sestava publikuje backend na loopback hostitele a vnější provoz směruje přes Nginx. Konfigurace proxy nastavuje TLS, bezpečnostní hlavičky, omezení cest a privátní přístupové sítě dohledu. Jejich skutečnou účinnost musí ověřit nasazená topologie; přímé veřejné otevření backendového portu by tato proxy pravidla obcházelo.

Rate limiter bere přednostně `X-Real-IP`; očekává, že důvěryhodná proxy tuto hlavičku přepíše. Nginx ji na API a dohledu nastavuje podle připojeného klienta. API zároveň odmítá URL-encoded těla zápisů s výjimkou vymezené Garmin CIQ cesty. Statická pravidla proxy nenahrazují validaci JSON a oprávnění na backendu.

CORS používá konfigurované originy a credentials. Seznam metod obsahuje GET/POST/PUT/DELETE/OPTIONS, nikoli PATCH. To je omezení browser klienta používajícího PATCH; nativní mobilní požadavek není totéž co browser preflight. Interní Swagger/ReDoc/OpenAPI se registrují pouze v development a cesta `/internal/` má v Nginxu vlastní allowlist.

Globální HTTPException handler zachová kód a JSON chybu, ale nepředá její vlastní hlavičky. Například `WWW-Authenticate` přidané autentizační dependency proto touto cestou nemusí doputovat do odpovědi. Samotná přítomnost hlavičky v místě vyvolání výjimky není důkazem vnějšího HTTP kontraktu.

## Omezení četnosti požadavků

Backend drží limity v paměti jednoho procesu. Používá klouzavé okno, přijímá nejvýše uvedený počet a další pokus odmítne 429. Záznam přesně na hranici stáří už do okna nepatří. Restart procesovou paměť ztratí; více pracovníků nemá společné počítadlo. `ENVIRONMENT=test` tuto vrstvu vypíná.

| Cesta/skupina | Klíč | Limit |
|---|---|---|
| Login, registrace | IP, oddělené skupiny | 5 / 60 s |
| Refresh | IP | 30 / 60 s |
| Žádost o reset hesla | IP | 3 / 60 s |
| Provedení resetu a mazání účtu | IP, oddělené skupiny | 5 / 60 s |
| Starší Garmin pair, lookup a confirm | IP, oddělené skupiny | 5 / 900 s |
| Garmin pair code | IP | 10 / 60 s |
| Garmin pair init | IP | 6 / 600 s |
| Garmin pair podle uživatele | ID účtu | 10 / 900 s |
| Garmin polling | IP | 90 / 300 s |
| Garmin unpair | IP | 10 / 900 s |
| Crash report | IP | 5 / 60 s |
| Dávka aplikačních chyb | IP | 12 / 60 s |
| Veřejný report | Společná IP skupina a otisk tokenu | IP 60 / 60 s, token reportu 30 / 60 s |
| Stav přípravy reportu | Stejná IP skupina a oddělený otisk tokenu stavu | IP 60 / 60 s, token stavu 120 / 60 s |

Tabulka popisuje helpery; registrace konkrétního helperu je součástí kontraktu endpointu. Nginx dohledu má navíc samostatný login limit 5 požadavků za minutu s burst 5. Není totožný s backendovou pamětí.

Paměť je omezena na 10 000 skupin. Pokud nelze uvolnit staré skupiny, i nové klíče dostanou 429. Token reportu se pro skupinu hashuje a zkracuje; plaintext token není jejím názvem. Časování používá systémový čas, takže nesprávné hodiny mohou ovlivnit chování okna.

Úklid nyní uchovává nejdelší dosud použité okno pro každý klíč zvlášť. Při periodickém úklidu po 300 sekundách nebo vymezeném kapacitním tlaku odstraní prázdné skupiny nebo skupiny s posledním časem starým alespoň jejich okno; odstraní i jejich záznam okna. Starší globální maximum pro všechny klíče již není tímto pravidlem. Kratší následné okno téhož klíče jeho uložené maximum samo nesníží. Přesný [kontrakt úklidu a zápisu](../reference/backend/bezpecnost-zaklad.md#symbol-4be74b166a201ecb) rozlišuje dobu uchování od filtrování právě kontrolovaného okna.

Opakované ověření e-mailu má navíc dva oddělené klíče: účet a zkrácený otisk upravené adresy, každý s limitem tří přijatých průchodů za 3 600 sekund v procesu. Nejde o počet doručených zpráv. Kontroly běží postupně; průchod prvního se při odmítnutí druhého nevrací. Podrobnosti uvádí [samostatný helper](../reference/backend/bezpecnost-zaklad.md#symbol-1b03b236bfb3dec3). Revize těchto pěti funkcí je zdrojová a bez běhu aplikace; neobnovuje celý bezpečnostní posudek.

## Šifrování uloženého obsahu

Šifrování přístupových údajů externích integrací používá klíč připojení. Datová pole a soubory mají helper `field_crypto` s vlastní volbou datového klíče a případným fallbackem. V prověřených volajících se tím chrání například JSON detailu telemetrie, texty oznámení, metriky reportového snapshotu, vybrané uploady a souborová cache reportu. Neznamená to plošné šifrování každého sloupce PostgreSQL.

Nové šifrování bez použitelného klíče selže. Čtení však podporuje starší nešifrované hodnoty: rozpoznává prefix či obálku, a u chyby dešifrování může zalogovat chybu a vrátit původní hodnotu. Vrácený ciphertext tedy není úspěšně přečtený zdravotní údaj. `None` zůstává chybějící hodnota. Převod JSON používá textový fallback pro nepodporované typy; není obecnou bezztrátovou serializací libovolných objektů.

Ochrana databáze, disků a záloh musí zahrnovat i nešifrované provozní metainformace, logy a klíče. Redakce vybraných URL tokenů a filtr logů nezaručují odstranění každé osobní informace. [Diagnostika](../uzivatel/diagnostika.md) proto rozlišuje automatické maskování od skutečné kontroly exportovaného obsahu.

Zdrojové kotvy: `backend/routers/auth.py`, `services/auth_service.py`, `services/device_token_service.py`, `repositories/refresh_token_repo.py`, `utils/security.py`, `utils/password_policy.py`, `utils/field_crypto.py`, `middleware/rate_limit.py`, `main.py`, `nginx/nginx.conf`, `nginx/security_headers.conf`. Reportové a souhlasové brány mají vlastní [modulové kapitoly](README.md).
