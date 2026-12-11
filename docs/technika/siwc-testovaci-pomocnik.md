# Jak testovací pomocník SIWC odděluje závislosti

[Technická příručka](README.md) · [Všech 31 kontraktů](../reference/testy/siwc-testovaci-pomocnik.md) · [Datovaný přihlašovací průchod](chatgpt-prihlaseni.md) · [Datovaný ověřovač](chatgpt-overeni.md)

`mobile/test/core/ai/siwc/siwc_pomocnik.dart` je testová opora, nikoli produkční autentizační služba. Pomáhá připravit paměťový trezor, testové podpisové objekty, odpovědi falešného poskytovatele a návrat z falešného prohlížeče. **Žádný test ani helper nebyl při tomto doplnění spuštěn.** Nevznikl klíč, podpis, JWT, request nebo přihlášení.

Tento výklad z 5. listopadu 2026 nezvyšuje platnost historických kontrol produkční služby či kryptografického ověřovače. Zdroj testového helperu, lokální úspěch testu a skutečné přihlášení ChatGPT jsou tři odlišné druhy důkazu. Zde je pouze první z nich, s chráněnými fixture hodnotami.

## Souvislý testový tok

| Část | Co nahrazuje nebo připravuje | Hranice |
|---|---|---|
| `TrezorVPameti` | Read/write/delete přes běžnou mapu | Není skutečným šifrovaným trezorem ani úplnou implementací pluginu. |
| `RsaKlic`, `b64u`, `_bigIntBajty` | Lokální materiál a textové části testového podpisu | Deterministický testový generátor není produkční klíčová politika; kryptografie nebyla vykonána. |
| `obsahIdTokenu` | Mapu claimů z parametrů a testových defaultů | Claimy neověřuje a nevydává je skutečný poskytovatel. |
| `FalesnaOpenAi` a `MockClient` | Zachycení requestů a řízené HTTP odpovědi | Není vnější provider, neprovádí skutečné ověření účtu, code či PKCE. |
| `FalesnyProhlizec` | Sestavení návratové URI a odložené zjištění statusu | Neotevírá systémový browser; jeho `true` není dokončené přihlášení. |
| `zavolat` | Obecné HTTP volání pro callback scénář | Při běhu by použilo skutečný `HttpClient`, bez vlastní loopback brány. |

Sourozenecké testy odkazují na tyto pomocníky. Jejich callery jsou doloženy názvy, čísly řádků a otisky; skutečné fixture argumenty se neopsaly a celé testové scénáře se nepřejímaly znovu.

## Paměťový trezor a rozdíl od pluginu

Mapa `data` má typ `Map<String, String>` a je veřejně měnitelná. `final` chrání její referenci, ne obsah. `read` s `cteniHazi=true` skončí vrácenou Future s obyčejnou testovou `Exception`; přesný pevný text není publikován. Jinak vrátí položku nebo `null`. `write` s `null` položku odstraní, s textem ji přiřadí. `delete` pouze volá `remove`.

Šest platformních options se přijímá kvůli rozhraní, ale neovlivňuje výsledek. Async těla těchto metod nemají vlastní `await`, platformní I/O ani commit. Nejde o simulaci všech časování, poruch a záruk skutečného `FlutterSecureStorage`. Nepokryté API deleguje přes `noSuchMethod` předka a není automaticky úspěšnou operací.

Tento namespace nemá účetní oddělení, transakci, lock, readAll/deleteAll emulaci nebo trvalé uložení. Přesun testů do této mapy by proto nebyl novým důkazem správné práce skutečného trezoru.

## Testové RSA a kódování

`b64u` deleguje base64url a odstraní padding. `_bigIntBajty` jde přes hexadecimální text a dvojice znaků; vlastní validaci záporných čísel nemá. JWK z holderu exportuje veřejné části `n` a `e`, nikoli soukromý exponent.

Factory `RsaKlic.novy` připraví 32 seedovacích bajtů podle `(i * 7 + seme) % 256`, pak předá generátoru exponent 65537, délku 1024 bitů a parametr 64. Tyto hodnoty se zde pouze čtou. Deterministická testová konstrukce a krátký testový klíč nejsou doporučením pro produkční zabezpečení.

Signing zvolí nenulovou vlastní hlavičku jako **celou náhradu**, jinak použije default `alg`/`kid`. Nepřidává chybějící defaultní položky do prázdné mapy. JSON se kóduje přes UTF-8 a base64url; signer SHA-256/RSA podepisuje spojené segmenty a vrací třísegmentový text. Sám nevaliduje claimy ani soulad vlastní hlavičky se zvoleným signerem.

Přesný pevný hex řetězec argumentu signeru zůstal chráněný. Byla samostatně doložena pouze jeho **struktura**: konstrukce `RSASigner` s `SHA256Digest`, jedním pevným String argumentem bez interpolace a navazující inicializace pro soukromý klíč. Jeho byty nebyly opsány ani nově kryptograficky posouzeny. To není plná bezpečnostní přejímka podpisového algoritmu.

Stejně jsou chráněné dva tokenové formáty: celé typed parametry jsou `String accessToken(int n)` a `String refreshToken(int n)`. Bezpečná strukturní kontrola doložila jediný vrácený interpolovaný String s jednou interpolací `n`, bez dalších operací mimo výraz. Přesný pevný text zůstává opaque, nevydává se za skutečný vendor formát ani platný token.

## Claimy a čas nejsou ověření

`obsahIdTokenu` připraví `iss`, jednoprvkovou `aud`, `sub`, `email`, `exp`, `iat`, `nonce` a testový provider namespace. Volitelné `sub`/`email` mají chráněné pevné defaulty; `iss` odkazuje na existující konstantu. V referenční signatuře jsou dva defaulty záměrně symbolické, ne skutečný kód nebo účty.

Chybějící `exp` se nahradí aktuálním časem plus hodina. `iat` čte hodiny zvlášť. Obě hodnoty se převádějí na epochové sekundy pomocí `~/ 1000`; není zde jedna injektovaná hodina, kontrola čerstvosti nebo podmínka `exp > iat`. Dodaná neplatná či nekonzistentní kombinace se sama neodmítá. O přijetí rozhoduje až jiný testovaný ověřovač, jehož celý algoritmus zde není znovu posuzován.

Pevná hodnota v provider claim části je jen fixture. Není to skutečný plán, účet, oprávnění nebo schválení čerpání asistenta.

## Jak odpovídá falešný poskytovatel

Každý `klient()` vytvoří nový `MockClient`, ale zachytí stejnou instanci `FalesnaOpenAi`. Dva klienti proto sdílejí seznam požadavků, čítač, nonce, overridy a signing holder. Request se zaznamená ještě před větvením a zůstává původním mutable objektem.

| Exact URL větev | Chování helperu |
|---|---|
| JWKS konstanta | 200 s mapou veřejného JWK |
| Revoke konstanta | Prázdné tělo a nastavitelný `odpovedRevoke`, default 200 |
| Token konstanta | Čtení formulářových polí, řízený override nebo syntetická tokenová odpověď |
| Jiná URL | Mock404 s chráněným pevným textem |

Porovnává se celé `url.toString()`, nikoli pouze hostname nebo prefix. Metoda požadavku se zde neověřuje. Helper také neprovádí reálnou validaci autorizačního kódu, PKCE, klientského tajemství nebo legitimity účtu. Jeho mock větve se nesmějí přidávat jako nové veřejné API trasy aplikace.

U `grant_type == refresh_token` může handler čekat na `brzdaObnovy`. Až potom načte aktuální `odpovedObnovy`; změna během čekání tedy může ovlivnit výsledek. U ostatních grantů použije `odpovedVymeny`. Nenulový override vrací status a text **před** zvýšením čítače a podpisem; tělo může být záměrně neplatné.

Bez override se čítač zvýší, audience se vezme z `client_id` s null assertion, nonce z pole nebo chráněného fallbacku a subjekt z pole. Vytvořený idt se uloží do `posledniIdToken`. Odpověď obsahuje testové access/refresh texty, `Bearer`, 3600 sekund a pole scope. **ID token se vrací pouze při přesném `authorization_code`**, přestože standardní větev může vygenerovat a uložit lokální idt i pro jiný grant.

Chyby parsování `bodyFields`, chybějícího `client_id`, signingu či tvorby odpovědi se nechytají. Záznam requestu nebo jiné předchozí mutace se při nich nevracejí. Samotné počítadlo nebo seznam requestů není neměnný audit.

## Falešný browser a skutečná HTTP hranice

`otevrit` nejprve přidá URI do seznamu a uloží nonce z query do fake provideru. Vlastní `dotaz` nahradí celou návratovou mapu; ani prázdná mapa se neslučuje s defaultem. Defaultní mapa obsahuje chráněný testový kód, `state` z query, vydaný testový client ID a scope fake provideru.

Cíl vzniká z `redirect_uri` předaného v authorize URI. Helper jej parsuje a nahradí query parametry, ale sám neověřuje schéma, host nebo loopback. Pak uloží Future `zavolat(cil).then(...)` a vrátí `true` bez čekání. Změna `posledniStatus` přijde až úspěšným dokončením requestu; chyba jej sama nemaže. Více volání nemá generační ochranu a může přepsat slot posledního volání.

`zavolat` vytváří obecný `HttpClient`, nastaví třísekundový **connection timeout**, otevře request, uzavře jej, odčerpá tělo a vrátí status i pro 4xx/5xx. Connection timeout není celkový deadline odpovědi či drain. Po vstupu do `try` se v `finally` pokusí klienta zavřít přes `force:true`; chyba přípravy klienta je ještě před tímto blokem.

Zamýšlená testová role je lokální callback. Vlastní obecný helper ji však neprosazuje host guardem. Při této práci nebyl otevřen listener ani provedeno žádné HTTP, ani lokální.

## Co tento zdroj dokládá

31 individuálních neprovedených scénářů doplňují přesné kontrakty a 22 polí. Tři chráněné řádky signeru/tokenových formátů mají zvláštní bezpečný operační skeleton, raw otisk a explicitní stav `NOT_REVIEWED_VALUE_REDACTED` pro obsah pevných řetězců. Struktura není plný literal review, produkční bezpečnostní schválení nebo výsledek spuštěného testu.

Přijaté AI příručky jsou jen datovaný kontext vlastního produkčního zdroje. Žádné jejich historické počty či runtime výsledky nebyly znovu provedeny. Soubor testového pomocníka nemůže doložit aktuální dostupnost přihlášení, podporu konkrétní instalace, souhlas poskytovatele ani skutečný účet. Během dokumentování se nečetly skutečné tokeny, klíče, prostředí, pacientská data, logy nebo DB.
