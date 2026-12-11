# Reference PKCE, callbacku a ověřování ID tokenu

[Reference](../README.md) · [Ověření přihlášení](../../technika/chatgpt-overeni.md) · [Služba](../../technika/chatgpt-prihlaseni.md)

41 karet tří celých modulů. 81 kontrol původních těl, skutečné knihovny crypto a PointyCastle, syntetické RSA klíče, HTTP MockClient a paměťový nosič posluchače. Síť, účet, porty a zařízení neovládány. [Platnost](../../zmeny/vydani.md).

## Modul `mobile/lib/core/ai/siwc/siwc_pkce.dart`

<a id="symbol-05cfb24692e67a3d"></a>
### `SiwcPokus`

**ID:** `SYMBOL-05cfb24692e67a3d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:7`

```dart
class SiwcPokus
```

Drží jednorázová tajemství jednoho přihlašovacího pokusu.

**Vstupy, výsledek, účinky a meze:** Verifier, odvozená challenge, state a nonce. Není zde persistence ani sdílení mezi pokusy; toString je redigovaný. Samotná instance negarantuje náhodnost ručně předaných hodnot.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-14ffa56b59b18edf"></a>
### `SiwcPokus.new`

**ID:** `SYMBOL-14ffa56b59b18edf` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:13`

```dart
SiwcPokus({
    required this.codeVerifier,
    required this.state,
    required this.nonce,
  }) : codeChallenge = SiwcPkce.challengeZ(codeVerifier)
```

Převezme verifier/state/nonce a vypočte S256 challenge.

**Vstupy, výsledek, účinky a meze:** Nevynucuje délku nebo abecedu podle protokolu; ne-ASCII verifier může selhat v ascii.encode. Žádný síťový účinek.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-33a7fde9617a59b9"></a>
### `SiwcPokus.novy`

**ID:** `SYMBOL-33a7fde9617a59b9` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:19`

```dart
factory SiwcPokus.novy([Random? nahoda])
```

Vytvoří nový verifier, state a nonce ze společného generátoru.

**Vstupy, výsledek, účinky a meze:** Výchozí Random.secure, nebo předaný Random. Postupně 32 / 24 / 24 bajtů; bez výplně 43 / 32 / 32 znaků. Konstruktor dopočítá 43znakovou challenge. Ověření s deterministickým Random dokládá transformaci a pořadí, nikoli kvalitu produkční entropie.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-e03ba14d115096fb"></a>
### `SiwcPokus.toString`

**ID:** `SYMBOL-e03ba14d115096fb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:34`

```dart
String toString()
```

Vrátí označení pokusu bez jeho tajemství.

**Vstupy, výsledek, účinky a meze:** Pevný řetězec SiwcPokus(…); jiná serializace zde neexistuje.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-f16bf90c5967d09b"></a>
### `SiwcPkce`

**ID:** `SYMBOL-f16bf90c5967d09b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:39`

```dart
class SiwcPkce
```

Poskytuje base64url, náhodné řetězce a S256 transformaci.

**Vstupy, výsledek, účinky a meze:** Statické pomocné metody pro SiwcPokus; cryptographic digest z package:crypto. Neprovádí serverovou validaci ani výměnu kódu.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-eecef7a078ae3e53"></a>
### `SiwcPkce.base64UrlBezVyplne`

**ID:** `SYMBOL-eecef7a078ae3e53` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:40`

```dart
static String base64UrlBezVyplne(List<int> bajty)
```

Zakóduje bajty jako base64url bez výplňových rovnítků.

**Vstupy, výsledek, účinky a meze:** Předá seznam kodéru a odstraní =. Prázdný vstup→prázdný výstup, bez změny argumentu.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-976d0276f0fbe253"></a>
### `SiwcPkce.nahodnyRetezec`

**ID:** `SYMBOL-976d0276f0fbe253` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:44`

```dart
static String nahodnyRetezec(int pocetBajtu, [Random? nahoda])
```

Naplní zadaný počet bajtů a zakóduje je bez výplně.

**Vstupy, výsledek, účinky a meze:** Uint8List délky pocetBajtu, každý bajt pomocí nextInt(256). Výchozí Random.secure; nula→prázdný řetězec, neplatná velikost podléhá konstruktoru pole. Neověřuje minimální délku verifieru.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-08bc667b74a654cd"></a>
### `SiwcPkce.challengeZ`

**ID:** `SYMBOL-08bc667b74a654cd` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_pkce.dart:55`

```dart
static String challengeZ(String verifier)
```

Vypočte base64url(SHA256(ASCII(verifier))) bez výplně.

**Vstupy, výsledek, účinky a meze:** Přesná původní transformace prošla vektorem RFC 7636, příloha B. Ne-ASCII vyhazuje ArgumentError. Helper nevaliduje protokolovou délku nebo tvar vstupního verifieru.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

## Modul `mobile/lib/core/ai/siwc/siwc_id_token.dart`

<a id="symbol-194e6013f7f5188b"></a>
### `SiwcIdTokenUdaje`

**ID:** `SYMBOL-194e6013f7f5188b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:12`

```dart
class SiwcIdTokenUdaje
```

Předává přijatou identitu po kontrole ID tokenu.

**Vstupy, výsledek, účinky a meze:** Sub, seznam audience, UTC expirace a volitelný e-mail/plán. Neobsahuje vlastní token nebo podpis; neměnnost seznamu aud constructor nevynucuje.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-17c8f11892f654ac"></a>
### `SiwcIdTokenUdaje.new`

**ID:** `SYMBOL-17c8f11892f654ac` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:19`

```dart
const SiwcIdTokenUdaje({
    required this.sub,
    required this.aud,
    required this.exp,
    this.email,
    this.plan,
  })
```

Vytvoří výsledek ověřovače z předaných hodnot.

**Vstupy, výsledek, účinky a meze:** Sub/aud/exp povinné; konstruktor sám podpis ani claims neověřuje.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-5c33fca1305b2470"></a>
### `SiwcIdTokenUdaje.toString`

**ID:** `SYMBOL-5c33fca1305b2470` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:35`

```dart
String toString()
```

Vrátí technické označení bez osobních údajů.

**Vstupy, výsledek, účinky a meze:** Pevné SiwcIdTokenUdaje(…), bez sub/email/plánu.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-affd018df40d1807"></a>
### `SiwcJwks`

**ID:** `SYMBOL-affd018df40d1807` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:39`

```dart
class SiwcJwks
```

Načítá a uchovává mapu RSA veřejných klíčů pro ověřovač.

**Vstupy, výsledek, účinky a meze:** Vlastní HTTP klient, hodiny, URL a cache podle kid. Výchozí endpoint pevný; závislosti lze předat. Souběžné downloady neslučuje a nesprávný podpis pod známým kid nevyvolá nový download.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-fffed700f6b69b6c"></a>
### `SiwcJwks.new`

**ID:** `SYMBOL-fffed700f6b69b6c` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:42`

```dart
SiwcJwks({
    http.Client? klient,
    DateTime Function()? hodiny,
    Uri? url,
  })  : _klient = klient ?? http.Client(),
        _hodiny = hodiny ?? DateTime.now,
        _url = url ?? Uri.parse(SiwcKonstanty.jwksUrl)
```

Připraví klienta, hodiny a adresu sady klíčů.

**Vstupy, výsledek, účinky a meze:** Nevytváří požadavek; výchozí klient package:http a URL z konstant. Třída nemá vlastní close klienta.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-a41597c838cafd4b"></a>
### `SiwcJwks.klice`

**ID:** `SYMBOL-a41597c838cafd4b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:60`

```dart
Future<List<RSAPublicKey>> klice(String? kid)
```

Vrátí kandidátní klíče podle kid a obnoví neplatnou cache.

**Vstupy, výsledek, účinky a meze:** Čerstvost je difference < 12 h; přesná rovnost vyvolá fetch, záporný rozdíl při posunu hodin je stále čerstvý. Neznámý nenulový kid vyvolá nové stažení při každém volání. Null kid vrátí všechny klíče. Po síťové chybě vyhodí i když stará mapa existuje.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-437a42fe9d863667"></a>
### `SiwcJwks._stahnout`

**ID:** `SYMBOL-437a42fe9d863667` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:72`

```dart
Future<void> _stahnout()
```

Stáhne a rozparsuje novou JWKS mapu před nahrazením cache.

**Vstupy, výsledek, účinky a meze:** Počet pokusů zvýší před HTTP. Timeout/SocketException/ClientException→sit/jwks; jiná exception se šíří. Jen 200 je přijaté, 5xx → serverOpenAi, jiné → neocekavanaOdpoved. Bere RSA s chybějícím use nebo use=sig, textové n/e. Kid bez textové hodnoty→vlastní _bez_kid_N; stejné kid přepíše poslední klíč. Alg/key_ops nefiltruje. Jediný chybný parsovaný klíč odmítne celý nový soubor; starou cache nepřepíše. Čas stažení uloží po úspěšném parsování.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-f9cef88569a14c71"></a>
### `SiwcJwks._bigInt`

**ID:** `SYMBOL-f9cef88569a14c71` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:118`

```dart
static BigInt _bigInt(String b64u)
```

Převede base64url neznaménkové bajty RSA parametru na BigInt.

**Vstupy, výsledek, účinky a meze:** Normalizuje výplň, dekóduje a skládá zleva posunem o 8 bitů. Neověřuje délku RSA klíče; chybu formátu řeší nadřazený parser.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-0987ea3869a114f6"></a>
### `SiwcIdTokenOverovac`

**ID:** `SYMBOL-0987ea3869a114f6` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:128`

```dart
class SiwcIdTokenOverovac
```

Ověřuje RS256 podpis a konkrétní identitní tvrzení ID tokenu.

**Vstupy, výsledek, účinky a meze:** Používá SiwcJwks a hodiny. Implementovaný seznam kontrol je konečný; není automaticky úplnou validací každého rozšíření OIDC. Neověřuje access token.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-c6d824977eb2260f"></a>
### `SiwcIdTokenOverovac.new`

**ID:** `SYMBOL-c6d824977eb2260f` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:129`

```dart
SiwcIdTokenOverovac({required SiwcJwks jwks, DateTime Function()? hodiny})
      : _jwks = jwks,
        _hodiny = hodiny ?? DateTime.now
```

Převezme sadu klíčů a zdroj času.

**Vstupy, výsledek, účinky a meze:** JWKS povinné, hodiny výchozí DateTime.now. Bez okamžitého HTTP nebo parsování.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-de4534db351c14cb"></a>
### `SiwcIdTokenOverovac._chyba`

**ID:** `SYMBOL-de4534db351c14cb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:136`

```dart
static Never _chyba(String kod)
```

Ukončí validaci chybou neplatnyIdToken.

**Vstupy, výsledek, účinky a meze:** Přijímá kontrolovaný kód provedené kontroly; návrat Never. Neobsahuje celý token.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-8785705f76136354"></a>
### `SiwcIdTokenOverovac.overit`

**ID:** `SYMBOL-8785705f76136354` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:139`

```dart
Future<SiwcIdTokenUdaje> overit(
    String idToken, {
    required String clientId,
    required String nonce,
  })
```

Ověří kompaktní JWT a vrátí identitu odpovídající pokusu.

**Vstupy, výsledek, účinky a meze:** Pořadí: tři části a JSON/base64 → alg přesně RS256 → klíče podle kid → podpis → iss → aud obsahuje clientId → číselné exp a exp + 60 s > nyní → číselné iat → přesná nonce → neprázdný text sub. Neposuzuje čas iat, nbf, azp ani důvěryhodnost dalších aud; text sub může být mezera. Kořenový text email má přednost i když je prázdný, jinak vnořený profile.email; plán z auth.chatgpt_plan_type. Extrémní číselné exp může vyhodit RangeError mimo standardní chybu.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-5b286f23b962eecb"></a>
### `SiwcIdTokenOverovac.overit.@any:1`

**ID:** `SYMBOL-5b286f23b962eecb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:166`

```dart
(k)
```

Zkouší platnost podpisu kandidátním veřejným klíčem.

**Vstupy, výsledek, účinky a meze:** Any skončí při prvním true; chyby kryptografické knihovny helper převádí na false. Bez klíčů se tato větev nespustí.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-8c434a6dd5f0d258"></a>
### `SiwcIdTokenOverovac._json`

**ID:** `SYMBOL-8c434a6dd5f0d258` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:213`

```dart
static Map<String, dynamic> _json(String b64u)
```

Dekóduje jednu base64url část JWT na JSON objekt.

**Vstupy, výsledek, účinky a meze:** Base64 normalizace→bajty→UTF-8→JSON. Jiný kořen vyhodí FormatException(jwt), volající jej mapuje na format.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-a97d50adffea827d"></a>
### `SiwcIdTokenOverovac._overPodpis`

**ID:** `SYMBOL-a97d50adffea827d` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_id_token.dart:221`

```dart
static bool _overPodpis(
    RSAPublicKey klic,
    Uint8List zprava,
    Uint8List podpis,
  )
```

Ověří RS256 podpis zprávy prostřednictvím PointyCastle.

**Vstupy, výsledek, účinky a meze:** RSASigner se SHA256Digest a OID 0609608648016503040201, init pro veřejný klíč. VerifySignature vrací boolean; jakákoli exception→false. Test používá skutečnou knihovnu a syntetické klíče v paměti, nikoli serverový klíč.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

## Modul `mobile/lib/core/ai/siwc/siwc_loopback.dart`

<a id="symbol-f25410271b4df4cb"></a>
### `SiwcCallback`

**ID:** `SYMBOL-f25410271b4df4cb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:8`

```dart
class SiwcCallback
```

Předává jediný přijatý výsledek návratu z prohlížeče.

**Vstupy, výsledek, účinky a meze:** Code a volitelné clientId/scope; payload je citlivý, toString obsah neuvádí. Samotná konstrukce nenahrazuje kontrolu state.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-6451641907577f2e"></a>
### `SiwcCallback.new`

**ID:** `SYMBOL-6451641907577f2e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:10`

```dart
const SiwcCallback({required this.code, this.clientId, this.scope})
```

Uloží kód a volitelné údaje callbacku.

**Vstupy, výsledek, účinky a meze:** Povinný code typu String; konstruktor sám neodmítá prázdný kód, validaci provádí posluchač.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-31d106688649bf6f"></a>
### `SiwcCallback.toString`

**ID:** `SYMBOL-31d106688649bf6f` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:18`

```dart
String toString()
```

Vrátí pevné označení callbacku bez kódu.

**Vstupy, výsledek, účinky a meze:** SiwcCallback(…), bez jiného účinku.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-b0b345c1724e2151"></a>
### `SiwcLoopbackTexty`

**ID:** `SYMBOL-b0b345c1724e2151` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:22`

```dart
class SiwcLoopbackTexty
```

Seskupuje tři zprávy stránky prohlížeče.

**Vstupy, výsledek, účinky a meze:** Úspěšný callback, nedokončené přihlášení a neplatný požadavek. Výchozí české, volající může dodat lokalizované; HTML lang ale zůstává pevně cs.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-a8aa38723b27befd"></a>
### `SiwcLoopbackTexty.new`

**ID:** `SYMBOL-a8aa38723b27befd` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:25`

```dart
const SiwcLoopbackTexty({
    this.hotovo = 'Přihlášení proběhlo. Můžete se vrátit do aplikace '
        'GlucoBite — zavřete toto okno (✕).',
    this.nedokonceno = 'Přihlášení nebylo dokončeno. Vraťte se do aplikace '
        'GlucoBite — zavřete toto okno (✕).',
    this.neplatne = 'Neplatný požadavek. Vraťte se do aplikace GlucoBite.',
  })
```

Přijme zprávy nebo použije české výchozí hodnoty.

**Vstupy, výsledek, účinky a meze:** Pouze textová data, před HTML výstupem je _odpovez escapuje. Nevytváří systémové oznámení.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-ba3b76496f2dcaaa"></a>
### `SiwcLoopback`

**ID:** `SYMBOL-ba3b76496f2dcaaa` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:38`

```dart
class SiwcLoopback
```

Řídí jednorázový návrat OAuth přes místní IPv4 posluchač.

**Vstupy, výsledek, účinky a meze:** Vlastní server, očekávaný state/clientId, požadavek clientId, texty, Completer a časovač. Port uchovává zvlášť proredirect po zavření. Dokončuje výsledek nejvýše jednou; HTTP handlery mohou běžet souběžně.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-81b8e021a6830d6f"></a>
### `SiwcLoopback._`

**ID:** `SYMBOL-81b8e021a6830d6f` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:47`

```dart
SiwcLoopback._(
    this._server, {
    required String ocekavanyState,
    required String? ocekavanyClientId,
    required bool vyzadovatClientId,
    required SiwcLoopbackTexty texty,
    required Duration limit,
  })  : port = _server.port,
        _state = ocekavanyState,
        _ocekavanyClientId = ocekavanyClientId,
        _vyzadovatClientId = vyzadovatClientId,
        _texty = texty
```

Převezme otevřený server a připojí čekání na callback.

**Vstupy, výsledek, účinky a meze:** Uloží port, připojí ignore k chybě výsledku bez posluchače, spustí Timer(limit) a naslouchání _obsluz. Chybu streamu ignoruje a cancelOnError=false. Skutečný server je v testech paměťový nosič.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-b6cf426625e248b9"></a>
### `SiwcLoopback._.@Timer:1`

**ID:** `SYMBOL-b6cf426625e248b9` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:63`

```dart
()
```

Ukončí nevyřízený callback po časovém limitu.

**Vstupy, výsledek, účinky a meze:** Zapíše callback_casovy_limit a _dokoncit(casovyLimit). Neomezuje následnou tokenovou výměnu po přijatém callbacku.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-4a8254cc7a25f6a3"></a>
### `SiwcLoopback._.@onError:1`

**ID:** `SYMBOL-4a8254cc7a25f6a3` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:69`

```dart
(Object _)
```

Ignoruje chybu proudu požadavků.

**Vstupy, výsledek, účinky a meze:** Nemění Completer ani neposkytuje vlastní zotavení; čekání může trvat až do limitu.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-36e261e3c794c5ed"></a>
### `SiwcLoopback.spustit`

**ID:** `SYMBOL-36e261e3c794c5ed` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:74`

```dart
static Future<SiwcLoopback> spustit({
    required String ocekavanyState,
    String? ocekavanyClientId,
    bool vyzadovatClientId = false,
    int preferovanyPort = SiwcKonstanty.preferovanyPort,
    Duration limit = SiwcKonstanty.limitPrihlaseni,
    SiwcLoopbackTexty texty = const SiwcLoopbackTexty(),
  })
```

Otevře IPv4 loopback na preferovaném nebo volném portu.

**Vstupy, výsledek, účinky a meze:** Bind InternetAddress.loopbackIPv4, výchozí 1455. Jen SocketException vyvolá druhý bind port 0; druhá SocketException → posluchacNejde. Jiná exception se šíří. Očekávané hodnoty a limit předá soukromému konstruktoru. Test nedělá skutečný bind.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-1bc8851531fa3781"></a>
### `SiwcLoopback.redirectUri`

**ID:** `SYMBOL-1bc8851531fa3781` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:121`

```dart
String get redirectUri
```

Vrátí URI callbacku se skutečně zvoleným portem.

**Vstupy, výsledek, účinky a meze:** Deleguje konstantám; getter neověřuje zda server ještě běží.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-1a0cbad5d435f814"></a>
### `SiwcLoopback.vysledek`

**ID:** `SYMBOL-1a0cbad5d435f814` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:123`

```dart
Future<SiwcCallback> get vysledek
```

Poskytne Future výsledku callbacku.

**Vstupy, výsledek, účinky a meze:** Úspěch SiwcCallback nebo SiwcChyba; více volajících sdílí jeden Completer.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-3e5a2aed1882a64c"></a>
### `SiwcLoopback.skonceno`

**ID:** `SYMBOL-3e5a2aed1882a64c` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:126`

```dart
bool get skonceno
```

Oznámí dokončení výsledku callbacku.

**Vstupy, výsledek, účinky a meze:** Znamená Completer.isCompleted, nikoli dokončení zavírání socketu nebo celého OAuthpřihlášení.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-bdb9968bfcefe911"></a>
### `SiwcLoopback.zrusit`

**ID:** `SYMBOL-bdb9968bfcefe911` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:128`

```dart
Future<void> zrusit()
```

Ukončí dosud nevyřízený callback důvodem zrusenoVAplikaci.

**Vstupy, výsledek, účinky a meze:** Deleguje _dokoncit; po dokončení žádný účinek. Nečeká na dokončení zavírání serveru, neruší HTTP výměnu kódu v nadřazené službě.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-368062a6645747bb"></a>
### `SiwcLoopback._dokoncit`

**ID:** `SYMBOL-368062a6645747bb` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:133`

```dart
void _dokoncit({SiwcCallback? ok, SiwcChyba? chyba})
```

Dokončí jediný výsledek, zruší časovač a zahájí zavření serveru.

**Vstupy, výsledek, účinky a meze:** Při již dokončeném Completer ihned return. Jinak úspěch nebo chyba, unawaited close(force:true) s potlačením chyby. Guard je až po odeslání HTTP stránky v _obsluz.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-a33783f74f5bab14"></a>
### `SiwcLoopback._dokoncit.@catchError:1`

**ID:** `SYMBOL-a33783f74f5bab14` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:142`

```dart
(Object _)
```

Potlačí chybu zavírání serveru.

**Vstupy, výsledek, účinky a meze:** Nezvrátí již doručený callback ani nemění jeho výsledek.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-39fe760b4c16947b"></a>
### `SiwcLoopback._obsluz`

**ID:** `SYMBOL-39fe760b4c16947b` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:145`

```dart
Future<void> _obsluz(HttpRequest req)
```

Zpracuje jeden návratový HTTP požadavek podle očekávaného pokusu.

**Vstupy, výsledek, účinky a meze:** Dokončeno / jiná metoda / jiná cesta→404. Nesouhlas state→400 a čekat dál. Správný state + error → HTTP 200 a zrušení nebo očištěná chyba. Potom porovnání clientId, povinný první clientId a neprázdný code. Každé doménové odmítnutí má HTTP 200 se stránkou nedokončeného přihlášení. Platnýcallback po await odpovědi dokončí Future. Chybu obsluhy pouze zaloguje a čeká dál. Dva souběžné callbacky mohou oba odeslat úspěšnou stránku; výsledek získá první dokončená odpověď.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

<a id="symbol-b4605c5323ae6c1e"></a>
### `SiwcLoopback._odpovez`

**ID:** `SYMBOL-b4605c5323ae6c1e` · **Umístění:** `mobile/lib/core/ai/siwc/siwc_loopback.dart:215`

```dart
static Future<void> _odpovez(HttpRequest req, int status, String text)
```

Odešle jednoduchou HTML stránku bez vložených tokenů.

**Vstupy, výsledek, účinky a meze:** Text projde HtmlEscape, status podle volajícího, Content-Type s UTF-8, Cache-Control no-store a Referrer-Policy no-referrer. HTML lang vždy cs i při jiné lokalizaci; await response.close. Bez JavaScriptu a pokusu zavřít okno. Chyba close se šíří obsluze.

**Souvislosti:** [Ověření přihlášení](../../technika/chatgpt-overeni.md) vysvětluje jednorázový pokus, návrat a kontrolu identity. [SiwcSluzba](../../technika/chatgpt-prihlaseni.md) vytváří pokus, spouští posluchač před prohlížečem, vyměňuje kód a předává JWT ověřovači. Ověřovač používá JWKS; přijaté údaje teprve služba uloží do profilu.

