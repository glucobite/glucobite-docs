# API informačního webu: odběr novinek

<a id="api-web-odber-post"></a>

[API](README.md) · [Průchod návštěvníka](../uzivatel/informacni-web.md) · [Reference Workeru](../reference/web/informacni-web.md)

Operace **POST /api/odber** patří samostatnému Cloudflare Workeru informačního webu. Nemá prefix /api/v1, není registrována ve FastAPI a nepracuje s JWT, pacientským účtem ani zdravotní databází. Jejím cílem je požádat externí službu o double opt-in, tedy přihlášení potvrzené odkazem v e-mailu. Aktuální kontrakt je doložen ve webu 0.17.0.

## Vstup a dostupnost

Běžným klientem je formulář úvodní stránky. Request musí mít přesný Origin odpovídající PUBLIC_ORIGIN po odstranění jednoho koncového lomítka konfigurace. Chybějící Origin není výjimkou pro přímý nástroj. Content-Type se převede na malá písmena a musí začínat application/json; současná kontrola je prefixová, nikoli úplný parser MIME typu.

| Pole JSON | Typ a podmínka | Význam |
|---|---|---|
| email | String; po trim a lowercase 6–254 znaků, bez řídicích znaků, jednoduchý vzor adresy | Adresa příjemce; tečky a plusová část se zachovávají. |
| souhlas | Přesně boolean true | Výslovné zaškrtnutí souhlasu pro novinky. Text true ani číslo 1 nestačí. |
| turnstile | String délky 10–2048 | Dočasný token ochrany; skutečné ověření proběhne serverově. |
| web | Volitelné skryté pole | Neprázdný trimovaný String je past na automatizované vyplňování; vrací 202 bez externích volání. |

Kořen musí být neprázdný JSON objekt, nikoli pole nebo null. Jakýkoli klíč mimo tuto čtveřici odmítne celý požadavek. Hodnota web jiného typu sama aktivaci pasti nezpůsobí. Limit těla je **8192 skutečně přečtených bajtů včetně rovnosti**, nezávisle na Content-Length; vadné UTF-8 je neplatný požadavek.

Příklad tvaru, který neobsahuje funkční token:

```http
POST /api/odber HTTP/1.1
Host: web.example.test
Origin: https://web.example.test
Content-Type: application/json

{"email":"navstevnik@example.test","souhlas":true,"web":"","turnstile":"NEFUNKCNI-UKAZKOVY-TOKEN"}
```

Takový příklad neprojde skutečným ověřením Turnstile. Pro vlastní instanci se musí shodovat její doména a skutečná serverová konfigurace.

## Pořadí rozhodování

1. SIGNUP_ENABLED musí být řetězec true.
2. Ověří se Origin a typ těla.
3. Ověří se přítomnost požadované konfigurace.
4. Je-li dodán ODBER_LIMIT binding, použije se klíč CF-Connecting-IP, jinak společná hodnota neznama.
5. Načte se omezené tělo, ověří UTF-8, JSON objekt a povolené klíče.
6. Vyplněná past vrátí 202 ještě před souhlasem, adresou a tokenem.
7. Prověří se souhlas, normalizovaná adresa a délka tokenu.
8. Turnstile musí vrátit HTTPok, success přesně true a očekávané hostname i action.
9. Simulace vrátí 202. V live režimu se pošle jedna žádost Brevo a přeloží její odpověď.

Pořadí vysvětluje, proč stejná data mohou při chybějící konfiguraci skončit jiným kódem než při běžném provozu. Rate limit se započítává před čtením a validací těla. Jeho vlastní výjimka není zde zachycena jako některý níže uvedený řízený JSON kód.

## Odpovědi

Úspěšný tvar je pouze `{"ok":true}` s HTTP 202. Chyba je `{"ok":false,"kod":"…"}`; žádný kód se nevrací jako e-mailová adresa či podrobnost poskytovatele.

| Status / kod | Podmínka |
|---|---|
| 202 / bez kod | Přijetí Brevo, jeho rozpoznaná duplicita, simulace nebo vyplněná past. |
| 400 / neplatny_pozadavek | Chyba čtení/dekódování, neplatný JSON, jiný kořen nebo neznámý klíč. |
| 400 / souhlas | souhlas není true. |
| 400 / email | Adresa nesplnila serverový tvar. |
| 400 / overeni | Chybějící/neplatně dlouhý token, neúspěšné ověření, výjimka nebo timeout Turnstile. |
| 403 / odmitnuto | Origin chybí nebo nesouhlasí. |
| 404 / nenalezeno | Jiná cesta začínající /api/. |
| 405 / metoda | Přesná cesta /api/odber s metodou jinou než POST. Současná odpověď nepřidává Allow. |
| 413 / prilis_velke | Tělo překročilo8192bajtů. |
| 415 / neplatny_pozadavek | Content-Type nemá očekávaný prefix. |
| 429 / prilis_casto | Dostupný rate limit binding pokus odmítl. |
| 502 / doruceni | Nerozpoznané neúspěšné HTTP přijetí Brevo. |
| 503 / vypnuto | Serverový přepínač není true. |
| 503 / nedostupne | Chybí nebo nevyhovuje požadovaná konfigurace. |
| 503 / limit_dne | Neúspěšná odpověď Brevo nese code=not_enough_credits. Samotný jiný HTTP402 nestačí. |
| 504 / nejiste | Výjimka nebo timeout při požadavku do Brevo. |

Není implementován vlastní idempotentní klíč ani místní záznam transakce. Rozpoznání duplicity je omezeno na Brevo HTTP 400 s code=duplicate_parameter. Poskytovatelovo HTTPok je pro kód úspěchem bez další kontroly potvrzeného kontaktu. **202 proto nepotvrzuje doručení, nové členství ani dokončení souhlasu.**

## Externí volání, čas a opakování

Turnstile dostává secret, token a volitelnou síťovou adresu. Brevo dostává normalizovaný e-mail, celočíselné ID seznamu a šablony a adresu návratu. Atribut verze souhlasu se připojí pouze tehdy, jsou-li přítomny obě hodnoty BREVO_CONSENT_ATTRIBUTE a CONSENT_VERSION.

Každé externí fetch má AbortController s výchozími 5000ms. Časovač se zruší po dokončení fetch; následné čtení odpovědního JSON tímto serverovým obalem již chráněno není. Limit tedy není zárukou celkové doby celé operace. Prohlížeč má vlastní 20s časovač přes svůj požadavek včetně čtení chybové odpovědi.

Automatické opakování zde není. Po síťové chybě mohl poskytovatel žádost přijmout, přestože odpověď nedorazila. Klient proto nejdřív doporučuje zkontrolovat schránku. Worker nevydává vlastní potvrzovací ani odhlašovací tokeny; stránky /potvrzeno a /odhlaseno jsou jen statické cíle externího průchodu.

## Izolace a ochrana odpovědi

Odpovědi API mají Content-Type JSON UTF-8, no-store, noindex/nofollow, nosniff, no-referrer, restriktivní CSP a HSTS. Origin kontrola není autentizací vlastníka schránky; tímto rozhraním se pouze žádá o e-mailové potvrzení. Kód zde neimplementuje obecný CORS preflight.

Vlastní provozní logger zaznamenává kódy výsledku. Nezapisuje předaný e-mail ani token. Kód nemá vlastní kontaktní databázi ani spojení s backendem GlucoBite. Retenci a logy externích poskytovatelů nelze z této absence odvodit.

Přesměrování alternativních domén 301 proběhne před kontrolou metody a API. Běžný klient má používat hlavní doménu; přesměrování původního POST není idempotentním potvrzením jeho zpracování.

## Ověření

Původní testy Workeru a domén byly skutečně vykonány se zakázanou reálnou sítí. Další izolované kontroly zahrnují streamový limit, vadné UTF-8, neznámé stavy, časovače, header merge i klientské větve. Přesné karty jsou v [referenci](../reference/web/informacni-web.md). Nejde o zkoušku služby Brevo, distribuovaného rate limitu, Cloudflare nasazení či doručení zprávy.
