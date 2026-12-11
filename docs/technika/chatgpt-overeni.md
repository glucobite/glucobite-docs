# Ověření přihlášení: PKCE, návrat z prohlížeče a ID token

**Výpočtová identita:** `CALC-SIWC-ID-TOKEN-VALIDITY` — Přijetí/odmítnutí ID tokenu a kandidátních klíčů.

[Technická příručka](README.md) · [Celý přihlašovací průchod](chatgpt-prihlaseni.md) · [Profil a konstanty](chatgpt-profil-a-stavy.md) · [Reference](../reference/mobile/chatgpt-overeni.md) · [Platnost vydání](../zmeny/vydani.md)

Tři moduly vytvářejí jednorázový pokus, přijímají návrat z prohlížeče a ověřují ID token. Každý řeší jinou vazbu: state spojuje callback s otevřeným pokusem, PKCE váže výměnu kódu na jednorázový verifier a nonce se kontroluje v ID tokenu. Samotný úspěšný callback ještě neznamená úspěšné přihlášení; nadřazená služba musí dokončit výměnu, ověření a uložení.

Kapitola vychází z celých modulů SiwcPkce/SiwcPokus, SiwcLoopback a SiwcJwks/SiwcIdTokenOverovac. Všech 41 symbolů má významovou kartu. 81 izolovaných kontrol vykonalo jejich původní těla. Výpočet SHA-256 a podpisy používaly skutečné nainstalované knihovny crypto 3.0.7 a PointyCastle 3.9.1; HTTP odpovědi a posluchač byly nahrazené paměťovými nosiči.

## Jednorázový pokus a PKCE

SiwcPokus.novy vezme jeden generátor Random.secure, nebo výslovně předaný Random, a postupně vytvoří:

| Hodnota | Náhodné bajty | Výsledný text |
|---|---:|---:|
| Code verifier | 32 | 43 znaků base64url |
| State | 24 | 32 znaků base64url |
| Nonce | 24 | 32 znaků base64url |
| Code challenge | SHA-256 z ASCII verifieru | 43 znaků base64url |

Base64url nemá výplňová rovnítka. Challenge se vypočítá jako base64url(SHA-256(ASCII(verifier))). Transformace a referenční příklad pocházejí z [RFC 7636, §4.2 a přílohy B](https://www.rfc-editor.org/rfc/rfc7636.html#appendix-B). Nezávislé očekávání v dokumentačním testu je převzato z této přílohy:

~~~text
verifier:  dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
challenge: E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
~~~

Jde o veřejný testovací vektor, nikoli přihlašovací údaj. Původní helper GlucoBite dává přesně uvedený výsledek. Test generování používá také deterministický Random, aby byly délky a posloupnost kontrolovatelné; nehodnotí tím entropii systémového Random.secure.

Přímý konstruktor přijímá vlastní verifier, state a nonce. Nevynucuje protokolovou délku nebo syntaxi. Helper s nulovým počtem náhodných bajtů vrátí prázdný text; ne-ASCII verifier selže při ASCII převodu. Běžná tovární metoda používá pevné délky výše. Pokus se zde neukládá na disk a jeho toString vrací pouze označení bez hodnot.

## Spuštění místního návratu

SiwcLoopback.spustit žádá bind výhradně na IPv4 loopback. Nejprve použije preferovaný port, výchozí 1455. SocketException způsobí druhý pokus s portem 0, kdy volný port vybírá systém. Druhá SocketException se přeloží na posluchacNejde; jiný typ výjimky se zde neobaluje.

Zvolený port se uloží do objektu a používá v URI `http://127.0.0.1:port/auth/callback`. URI lze přečíst i po dokončení callbacku; getter sám nepotvrzuje běžící server. Uvedený bind byl v dokumentačních kontrolách výslovně nahrazen, takže ověření neprokazuje chování firewallu nebo telefonu.

Konstruktor spustí časovač s výchozím limitem pěti minut a začne přijímat požadavky. Chyba proudu požadavků se ignoruje, čekání může pokračovat až do limitu. Future výsledku má připojenou obsluhu, aby zrušení před připojením příjemce nevytvořilo neobslouženou chybu; další příjemci výsledek stále dostanou.

## Pořadí kontrol callbacku

| Kontrola | HTTP stránka | Co se stane s čekáním |
|---|---|---|
| Výsledek již dokončen, metoda není GET nebo jiná cesta | 404 | Beze změny |
| State není přesně očekávaný | 400 | Čeká se dál |
| Správný state a error=access_denied | 200, nedokončeno | Zrušeno v ChatGPT |
| Správný state a jiný error | 200, nedokončeno | chybaOpenAi s omezeným kódem |
| Uložené clientId i callback clientId existují a liší se | 200, nedokončeno | jinyClientId |
| První registrace a clientId chybí nebo je prázdné | 200, nedokončeno | chybiClientId |
| Code chybí nebo je prázdný | 200, nedokončeno | chybiKod |
| Vše předchozí přijato | 200, hotovo | Předá code, clientId a scope |

Při opakovaném přihlášení může callback clientId vynechat; nadřazená služba použije uložené. Error se posuzuje před kontrolou clientId a code. State musí souhlasit i pro chybový callback.

Stránka s HTTP 200 tedy může označovat i odmítnutí přihlášení. Rozhodující je výsledek Completer a stav aplikace, nikoli samotný status stránky. Výchozí úspěšný text říká „Přihlášení proběhlo“, ale vzniká už po přijetí callbacku. V tu chvíli ještě může následná výměna tokenů nebo zápis profilu selhat.

Nečitelný požadavek či chyba odeslání odpovědi se zaloguje jako callback_vyjimka. Čekání se tím samo nedokončí. Všechny větve kontrolují queryParameters přes standardní Uri parser; samostatnou validaci velikosti celého požadavku tento modul nepřidává.

## Dokončení, zrušení a souběh

Dokončení nejdřív ověří, zda Completer už není uzavřený. Pokud není, zruší časovač, předá callback nebo chybu a zahájí zavření serveru s force=true. Na zavření nečeká; jeho chybu ignoruje. Skonceno proto znamená uzavřený výsledek, nikoli potvrzené zavření socketu nebo konec celého přihlášení.

Zrusit vyvolá stejnou cestu s důvodem zrusenoVAplikaci. Po platném callbacku už jeho výsledek nezmění. Omezení následné tokenové výměny popisuje [služba přihlášení](chatgpt-prihlaseni.md).

Obsluha požadavku čeká na odeslání HTML před dokončením výsledku. Dva souběžné callbacky mohou oba projít úvodní kontrolou a odeslat úspěšnou stránku; výsledek ale získá ten, jehož odpověď se dokončí první. Izolovaný scénář se dvěma řízenými odpověďmi toto doložil. Další požadavek zahájený po dokončení již dostává 404.

## Stránka prohlížeče

Odpověď escapuje dodanou zprávu pomocí HtmlEscape. Nastavuje text/html s UTF-8, Cache-Control no-store a Referrer-Policy no-referrer. Do stránky se nevkládá code, token nebo URL požadavku. Neobsahuje JavaScript pro automatické zavření okna; uživatel se vrací sám.

Volající může dodat lokalizované texty, výchozí jsou české. Atribut HTML lang ale zůstává pevně cs i při jiném jazyce. Technický text callbacku přes toString rovněž neobsahuje code.

## Sada veřejných klíčů

SiwcJwks stahuje veřejnou JWKS přes samostatný HTTP klient, s limitem 30 sekund. Výchozí URL je pevná v konstantách. Konstruktor umožňuje jiného klienta, hodiny nebo URL pro test. Pojem kid slouží k výběru klíče ze sady, jak jej definuje [RFC 7517, §4.5](https://www.rfc-editor.org/rfc/rfc7517.html#section-4.5).

Parser postupuje takto:

1. Očekává JSON objekt s polem keys.
2. Přeskočí prvky, které nejsou objektem, nejsou RSA nebo mají use odlišné od sig. Chybějící use je přijatelné.
3. Požaduje textová n a e a převádí je z base64url na neznaménkové BigInt.
4. Textové kid použije přímo; jinak vytvoří _bez_kid_N.
5. Stejné kid v pozdější položce přepíše dřívější. Pole alg a key_ops při výběru nekontroluje.
6. Až po úspěšném parsování celé odpovědi nahradí mapu a čas stažení.

Vadný base64 parametr jednoho zahrnutého RSA klíče odmítne celou novou odpověď. Dosavadní mapa zůstává v paměti. Prázdná sada se může úspěšně uložit jako prázdná cache. Modul nepřidává vlastní minimální délku RSA klíče nebo audit parametrů.

Timeout, SocketException a http.ClientException se mění na sit/jwks. Jiná výjimka HTTP klienta se šíří. Status5xx dává serverOpenAi, jiný status než 200 neocekavanaOdpoved; nečitelný JSON nebo klíč má kód jwks. Staré klíče nejsou fallback po neúspěchu povinného stažení.

## Platnost a rotace klíčů

| Podmínka | Chování |
|---|---|
| Cache neexistuje nebo je stará nejméně 12 hodin | Stáhnout novou sadu |
| Nenulové kid není v aktuální mapě | Stáhnout novou sadu při tomto volání |
| Kid je známé a cache čerstvá | Použít uložený klíč |
| Kid chybí v tokenu | Vrátit všechny klíče aktuální sady |
| Hodiny se posunou zpět | Záporný rozdíl stále splňuje „méně než 12 hodin“ |
| Několik prvních volání současně | Každé může spustit vlastní stažení |

Neznámé kid nezpůsobí jen jedno obnovení za celý život instance: opakované volání se stejným neznámým kid stahuje znovu. Naopak změna klíče pod již známým kid během platnosti cache vede k neplatnému podpisu bez vynuceného stažení; nová sada se použije až po obvyklé invalidaci. Tyto větve byly ověřeny syntetickými sadami, ne živou rotací poskytovatele.

## Ověření ID tokenu

Ověřovač provádí kontroly v pevném pořadí. Při dřívější chybě se pozdější kroky neprovedou.

| Pořadí | Podmínka |
|---:|---|
| 1 | Přesně tři části JWT; hlavička i payload jsou JSON objekty, podpis base64url |
| 2 | Alg je přesně RS256 |
| 3 | Existuje alespoň jeden kandidátní RSA klíč pro kid; bez textového kid se zkoušejí všechny |
| 4 | Podpis původních zakódovaných částí hlavička.payload je platný |
| 5 | Iss přesně odpovídá issuer z konstant |
| 6 | Aud obsahuje očekávané clientId |
| 7 | Exp je číslo a exp + 60 sekund je přísně později než nyní |
| 8 | Iat je číslo |
| 9 | Nonce přesně odpovídá hodnotě pokusu |
| 10 | Sub je neprázdný řetězec |

Podpis kontroluje RSASigner se SHA256Digest. Výjimka kryptografického ověření se mění na false, následně neplatnyIdToken/podpis. Samotný text JWT se do této chyby nevkládá.

Exp v sekundách se převede na epochové milisekundy pomocí round. Přesně 60 sekund po expiraci už token neprojde; těsně méně může projít. Extrémní číselné exp může vyhodit RangeError ještě před obvyklou chybou exp.

Aud může být text nebo seznam, z něhož se ponechají textové prvky. Přítomnost očekávaného clientId stačí: další audience se neposuzují podle seznamu důvěryhodných příjemců. Iat se porovnává pouze typem, ne se současným časem. Nbf a azp nejsou kontrolované. Sub složené z mezer je neprázdné a projde.

[OpenID Connect Core, §3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation) vymezuje validaci issuer, audience, expirace a nonce; zahrnuje také odmítnutí dalších nedůvěryhodných audience. Kontrola samotného členství clientId proto nedokládá splnění této celé podmínky. Zjištění vychází ze srovnání standardu s kódem, nikoli z prokázaného zneužití reálné identity.

## Vrácená identita

Po úspěchu vznikne SiwcIdTokenUdaje se sub, textovým seznamem aud, UTC exp a nepovinným e-mailem/plánem. Kořenový e-mail má přednost i když je prázdný. Jen pokud kořen není textem, použije se případný text v https://api.openai.com/profile → email. Plán se bere z https://api.openai.com/auth → chatgpt_plan_type.

Ověřovač nedovozuje z plánu oprávnění k asistentovi; to řídí scopes v nadřazené službě. ToString výsledku neuvádí identitu. Přímý konstruktor datového výsledku sám nic neověřuje.

## Důkazy a jejich meze

81 kontrol pokrývá standardní vektor PKCE, délky a abecedu, skutečný RS256 podpis a jeho porušení, pořadí claims, časovou toleranci, parser JWKS, chyby cache, rotaci, souběžná načtení a větve callbacku. RSA fixtures jsou deterministické, pouze 1024bitové, vytvořené v paměti pro ověření logiky; nejsou doporučením délky produkčního klíče. Nebyly použity klíče poskytovatele ani skutečného uživatele.

HTTP MockClient nepoužil síť a náhrada HttpServer neotevřela port. Testy proto nejsou průchodem prohlížeče, operačního systému nebo telefonu. Nepředstavují úplný bezpečnostní audit, potvrzení celého OIDC kontraktu ani nezávislé ověření dostupnosti poskytovatele.

**Vlastník:** mobil / ověření přihlášení. **Stav dokumentace:** celé tři moduly popsány, izolované kontroly provedeny v uvedeném rozsahu. **Produktový stav a vydání:** společná evidence vydání výše. **Primární technické zdroje:** RFC7636, RFC7517 a OpenID Connect Core, konkrétní pasáže otevřeny 13.10.2026.
