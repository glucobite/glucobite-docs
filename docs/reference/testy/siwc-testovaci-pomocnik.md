# Testovací pomocník SIWC: všech 31 vlastních jednotek

[Reference implementace](../README.md) · [Zapojení a meze testové opory](../../technika/siwc-testovaci-pomocnik.md) · [Datovaný výklad produkčního přihlášení](../../technika/chatgpt-prihlaseni.md) · [Datovaný ověřovač](../../technika/chatgpt-overeni.md)

Soubor `mobile/test/core/ai/siwc/siwc_pomocnik.dart` obsahuje vlastní testové pomocníky, nikoli přihlášení uživatele. Paměťový trezor, testový RSA holder, falešný poskytovatel, falešný browser a obecný HTTP helper umožňují řízené scénáře v testech. Jejich existence není důkaz skutečného přihlášení ChatGPT, bezpečnosti celé integrace nebo dostupnosti poskytovatele.

Všech 31 jednotek aktuálního 307řádkového souboru bylo popsáno z bezpečného čtení zdroje dne 5. listopadu 2026. Nejde o hromadné vyřazení testů z dokumentace. Zároveň nebyl spuštěn žádný test, import, podpis, generátor RSA, token, SDK, browser ani HTTP request. Historické výsledky jiných kapitol se tím nepřehrávají ani nepotvrzují.

## Bezpečné signatury a co zůstává opaque

Signatury rozvíjejí typy this-parametrů a callbacků. Ve dvou String defaultech používají symbolická jména `TESTOVACI_SUB` a `TESTOVACI_EMAIL`; nejsou to skutečné konstanty projektu ani kód ke zkopírování. Pevné fixture tokenové prefixy, účty, e-mail, namespace URL, nonce, kód a některé další testové texty nejsou opsány. Přesný DER parametr signeru rovněž zůstává opaque.

Pracovní doklady oddělují raw region SHA od výslovně nedoslovného bezpečného výřezu s vynechanými celými řádky. Typový kontrakt proto není tvrzením, že byly zveřejněny nebo nově kryptograficky ověřeny všechny skryté literály. Skutečná přihlašovací data, účty, klíče, prostředí, logy a databáze se nečetly.

## 22 polí a jejich životnost

| Vlastník | Deklarace | Počátek nebo zdroj | Význam |
|---|---|---|---|
| `TrezorVPameti` | `final Map<String, String> data` | {} | Veřejná měnitelná mapa, nikoli pluginový trezor. |
| `TrezorVPameti` | `bool cteniHazi` | false | Ovlivňuje pouze simulované read. |
| `RsaKlic` | `final String kid` | povinný parametr | Identifikační text holderu, skutečný obsah se nečte. |
| `RsaKlic` | `final RSAPublicKey verejny` | povinný parametr | Předaný veřejný objekt, bez nové validace. |
| `RsaKlic` | `final RSAPrivateKey soukromy` | povinný parametr | Předaný soukromý objekt, nikdy zde nevytvářený ani exportovaný. |
| `FalesnaOpenAi` | `final RsaKlic klic` | povinný parametr | Sdílený signing holder. |
| `FalesnaOpenAi` | `final List<http.Request> pozadavky` | [] | Původní mutable Request reference v pořadí zachycení. |
| `FalesnaOpenAi` | `String? nonce` | null | Přepsáno falešným browserem před callbackem. |
| `FalesnaOpenAi` | `String vydanyClientId` | pevná testovací hodnota vynechána | Měnitelný testový identifikátor, ne skutečná registrace klienta. |
| `FalesnaOpenAi` | `String sub` | pevná testovací hodnota vynechána | Testový subjekt do standardních claimů. |
| `FalesnaOpenAi` | `String scope` | Odvozeno z `SiwcKonstanty.scopes` přes `join`; obsah i oddělovač zůstávají opaque. | Testová scope hodnota, ne ověřené oprávnění. |
| `FalesnaOpenAi` | `int citacTokenu` | 0 | Zvýší se až po override větvích standardní tokenové odpovědi. |
| `FalesnaOpenAi` | `String? posledniIdToken` | null | Při běhu by držel vytvořený idt, nikoli automaticky přijaté přihlášení. |
| `FalesnaOpenAi` | `(int, String)? odpovedObnovy` | null | Override statusu a textu refresh odpovědi. |
| `FalesnaOpenAi` | `(int, String)? odpovedVymeny` | null | Override pro větev jinou než refresh. |
| `FalesnaOpenAi` | `int odpovedRevoke` | 200 | Mock status, bez důkazu reálné revokace. |
| `FalesnaOpenAi` | `Completer<void>? brzdaObnovy` | null | Řízené zdržení před čtením refresh override. |
| `FalesnyProhlizec` | `final FalesnaOpenAi openAi` | povinný parametr | Stejný mutable fake provider. |
| `FalesnyProhlizec` | `final List<Uri> otevreno` | [] | Původní URI zachycené ještě před další validací. |
| `FalesnyProhlizec` | `Map<String, String> Function(Uri authorize)? dotaz` | null | Vlastní návratová mapa nahradí celý fallback. |
| `FalesnyProhlizec` | `int? posledniStatus` | null | Mění se jen úspěšným then callbackem, před dalším pokusem se sám nemaže. |
| `FalesnyProhlizec` | `Future<void>? posledniVolani` | null | Future zahájeného requestu; otevrit na ni nečeká. |

`final` u seznamu či mapy chrání odkaz, nikoli obsah nebo requestové objekty. Nepřidává ani sdílený lock, transakci, account generation či hluboký neměnný snapshot.

<a id="symbol-5af7626d827af5ed"></a>

## 1. TrezorVPameti

ID: `SYMBOL-5af7626d827af5ed`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:22`, konec na řádku 73. Typový kontrakt s výše popsanou redakcí:

```dart
class TrezorVPameti implements FlutterSecureStorage
```

**Účel.** Nahrazuje v testech část rozhraní zabezpečeného úložiště obyčejnou mapou.

**Vstupy.** Dvě veřejná pole: final `Map<String, String>` data={} a bool cteniHazi=false; platformní options přijímají metody jen kvůli rozhraní.

**Výstup.** Objekt se třemi podporovanými operacemi read/write/delete a fallback noSuchMethod.

**Postup a větve.** Nepoužívá plugin, šifrování, disk ani účetní oddělení. Mapa je měnitelná i zvenčí.

**Vedlejší účinky.** Pouze paměťové změny provedené vlastními metodami.

**Chyby a omezení.** Není úplným emulátorem FlutterSecureStorage. Nepodporované API se nestává úspěšnou operací jen díky implements.

**Čas, souběh a životnost.** Žádný dispose, odběr, lock nebo trvalá životnost. Future rozhraní samo neprokazuje asynchronní chování reálného pluginu.

**Volající a návaznosti.** Testy přihlášení a redakce předávají tento objekt jako testovou závislost; jejich těla ani výsledek se zde znovu nepřejímají.

**Ruční příklad `SIWC31-01` — neprovedený.** Vytvořit paměťový trezor a přímo změnit jeho data. Mapa je sdílená a měnitelná; helper neposkytuje skutečné šifrované či trvalé úložiště.

<a id="symbol-7033a1bf5c6307c7"></a>

## 2. TrezorVPameti.read

ID: `SYMBOL-7033a1bf5c6307c7`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:27`, konec na řádku 38. Typový kontrakt s výše popsanou redakcí:

```dart
Future<String?> read({
    required String key,
    IOSOptions? iOptions,
    AndroidOptions? aOptions,
    LinuxOptions? lOptions,
    WebOptions? webOptions,
    MacOsOptions? mOptions,
    WindowsOptions? wOptions,
})
```

**Účel.** Přečte hodnotu z testové mapy nebo simuluje chybu čtení.

**Vstupy.** Povinný String key, šest volitelných nullable platformních options, bez vlastních defaultů; options ignoruje.

**Výstup.** `Future<String?>`; null pro chybějící klíč, nebo Future s Exception při cteniHazi.

**Postup a větve.** V async těle bez await nejprve zkontroluje cteniHazi, poté vrátí data[key]. Pevný text testové výjimky je vynechán.

**Vedlejší účinky.** Mapu nemění, nečte skutečný trezor.

**Chyby a omezení.** Simulace jedné Exception není úplnou sadou skutečných pluginových poruch. Chyba se projeví přes vrácenou Future.

**Čas, souběh a životnost.** Bez await proběhne vlastní práce v rámci zahájení async volání; není zde přístup do platformního isolátu.

**Volající a návaznosti.** TrezorVPameti jako testová závislost profilových/přihlašovacích cest.

**Ruční příklad `SIWC31-02` — neprovedený.** cteniHazi=true a volat read se symbolickým klíčem. Vrácená Future skončí Exception s neopsanou pevnou testovou zprávou, nikoli výsledkem pluginu.

<a id="symbol-86e38184e188ed27"></a>

## 3. TrezorVPameti.write

ID: `SYMBOL-86e38184e188ed27`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:41`, konec na řádku 56. Typový kontrakt s výše popsanou redakcí:

```dart
Future<void> write({
    required String key,
    required String? value,
    IOSOptions? iOptions,
    AndroidOptions? aOptions,
    LinuxOptions? lOptions,
    WebOptions? webOptions,
    MacOsOptions? mOptions,
    WindowsOptions? wOptions,
})
```

**Účel.** Zapíše hodnotu do mapy, nebo při null odstraní klíč.

**Vstupy.** Povinný String key a povinný String? value; šest nullable options je přijato a ignorováno.

**Výstup.** `Future<void>`.

**Postup a větve.** Pokud value==null, data.remove(key); jinak data[key]=value. Neprovádí kopii nebo trim.

**Vedlejší účinky.** Okamžitá paměťová změna v async těle bez await; žádný pluginový commit.

**Chyby a omezení.** cteniHazi nemění zápis. Úspěšné dokončení není důkazem trvalého uložení či šifrování.

**Čas, souběh a životnost.** Žádná fronta, transakce ani simulace skutečného platformního souběhu.

**Volající a návaznosti.** Testované služby používají rozhraní úložiště; přesná produkční write politika není součástí tohoto helperu.

**Ruční příklad `SIWC31-03` — neprovedený.** write stejného symbolického klíče nejprve s textem a potom s null. Druhé volání položku odstraní; platformní options neovlivní výběr mapy.

<a id="symbol-c014fa42a0461dcb"></a>

## 4. TrezorVPameti.delete

ID: `SYMBOL-c014fa42a0461dcb`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:59`, konec na řádku 69. Typový kontrakt s výše popsanou redakcí:

```dart
Future<void> delete({
    required String key,
    IOSOptions? iOptions,
    AndroidOptions? aOptions,
    LinuxOptions? lOptions,
    WebOptions? webOptions,
    MacOsOptions? mOptions,
    WindowsOptions? wOptions,
})
```

**Účel.** Odstraní klíč z testové mapy.

**Vstupy.** Povinný String key a šest ignorovaných nullable options.

**Výstup.** `Future<void>`.

**Postup a větve.** Volá data.remove(key); chybějící klíč nezaloží.

**Vedlejší účinky.** Pouze paměťová mutace.

**Chyby a omezení.** Neodstraňuje skutečný účet, token z telefonu ani jinou databázi.

**Čas, souběh a životnost.** Async tělo bez await, bez vlastní synchronizace.

**Volající a návaznosti.** Testová storage závislost; neplést s nepodporovanou deleteAll.

**Ruční příklad `SIWC31-04` — neprovedený.** delete symbolického klíče, který v mapě není. remove nezaloží položku ani neprovede skutečný zásah do trezoru.

<a id="symbol-4f6796777238f9de"></a>

## 5. TrezorVPameti.noSuchMethod

ID: `SYMBOL-4f6796777238f9de`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:72`, konec na řádku 72. Typový kontrakt s výše popsanou redakcí:

```dart
dynamic noSuchMethod(Invocation invocation)
```

**Účel.** Předá nepokryté volání výchozímu noSuchMethod předka.

**Vstupy.** Invocation invocation bez transformace.

**Výstup.** dynamic nebo chyba předka, nikoli garantovaná Future úspěchu.

**Postup a větve.** Výraz super.noSuchMethod(invocation), bez vlastního seznamu náhrad.

**Vedlejší účinky.** Žádné vlastní ukládání.

**Chyby a omezení.** Nepodporované API vede na standardní chybu nepřítomné metody; helper neimplementuje například úplnou readAll/deleteAll simulaci.

**Čas, souběh a životnost.** Synchronní delegace bez catch.

**Volající a návaznosti.** Automatická jazyková cesta při použití nepokryté části FlutterSecureStorage.

**Ruční příklad `SIWC31-05` — neprovedený.** Zavolat nepokryté API rozhraní storage. noSuchMethod deleguje předka a nesimuluje úspěšnou readAll/deleteAll implementaci.

<a id="symbol-6e5ba92c4baa4d26"></a>

## 6. b64u

ID: `SYMBOL-6e5ba92c4baa4d26`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:77`, konec na řádku 77. Typový kontrakt s výše popsanou redakcí:

```dart
String b64u(List<int> b)
```

**Účel.** Zakóduje předané bajty jako base64url bez paddingu.

**Vstupy.** `List<int>` b, bez vlastního kopírování nebo validace bajtů.

**Výstup.** String.

**Postup a větve.** base64Url.encode(b) následované replaceAll pro znak paddingu.

**Vedlejší účinky.** Pouze lokální kódování, zde nevykonané.

**Chyby a omezení.** Chyby codec vstupu se propagují. Výsledek není podpis, bezpečnostní ověření ani redakce obsahu.

**Čas, souběh a životnost.** Synchronní funkce bez stavu.

**Volající a návaznosti.** RsaKlic.jwk a podepsat pro části testových tokenů.

**Ruční příklad `SIWC31-06` — neprovedený.** Předat symbolické platné bajty pro base64url. Vrátí kódování bez paddingu; žádné skutečné tokenové bajty nebyly vytvořeny.

<a id="symbol-29c73b38eb75b3cc"></a>

## 7. _bigIntBajty

ID: `SYMBOL-29c73b38eb75b3cc`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:79`, konec na řádku 86. Typový kontrakt s výše popsanou redakcí:

```dart
List<int> _bigIntBajty(BigInt v)
```

**Účel.** Převede hexadecimální zápis BigInt do seznamu čísel po dvou znacích.

**Vstupy.** BigInt v, zamýšlené kladné RSA komponenty.

**Výstup.** Nový `List<int>`.

**Postup a větve.** toRadixString(16), při liché délce doplní nulu zleva, po dvojicích int.parse(radix16).

**Vedlejší účinky.** Pouze nový seznam; nevytváří RSA klíč.

**Chyby a omezení.** Nemá guard pro záporné číslo ani obecnou ASN.1 konverzi. Chyby parsování se nechytají.

**Čas, souběh a životnost.** Synchronní bez cache.

**Volající a návaznosti.** Pouze jwk pro modulus a publicExponent.

**Ruční příklad `SIWC31-07` — neprovedený.** Předat nulový nebo záporný BigInt. Nula se po ručním rozpisu mění na jeden nulový bajt. Vlastní guard pro záporná čísla chybí, není to obecná unsigned ASN.1 konverze.

<a id="symbol-d7900a7f36c1ce1c"></a>

## 8. RsaKlic

ID: `SYMBOL-d7900a7f36c1ce1c`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:88`, konec na řádku 146. Typový kontrakt s výše popsanou redakcí:

```dart
class RsaKlic
```

**Účel.** Drží testové RSA identifikační jméno a dvojici předaných klíčových objektů.

**Vstupy.** final String kid, final RSAPublicKey verejny, final RSAPrivateKey soukromy.

**Výstup.** Holder s factory, JWK exportem a testovým signingem.

**Postup a větve.** Konstruktor jen uloží odkazy, factory je samostatná operace.

**Vedlejší účinky.** Sama deklarace nic negeneruje, neodesílá ani nepersistuje.

**Chyby a omezení.** Neověřuje vzájemný soulad klíčů a nedokládá produkční bezpečnost. Skutečné klíče nebyly v dokumentování vytvořeny.

**Čas, souběh a životnost.** Bez automatického mazání paměti nebo dispose.

**Volající a návaznosti.** Fake provider a lokální testovací scénáře ID tokenu.

**Ruční příklad `SIWC31-08` — neprovedený.** Držitel RsaKlic dostane neodpovídající veřejný a soukromý klíč. Konstruktor holderu jejich soulad neověřuje; příklad neprodukuje žádný klíč.

<a id="symbol-0c8063906a812575"></a>

## 9. RsaKlic.new

ID: `SYMBOL-0c8063906a812575`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:89`, konec na řádku 89. Typový kontrakt s výše popsanou redakcí:

```dart
RsaKlic(String kid, RSAPublicKey verejny, RSAPrivateKey soukromy)
```

**Účel.** Uloží tři povinné argumenty do RSA holderu.

**Vstupy.** String kid, RSAPublicKey verejny a RSAPrivateKey soukromy; typy jsou rozvinuté z this-parametrů.

**Výstup.** RsaKlic.

**Postup a větve.** Přímá inicializace polí bez validace.

**Vedlejší účinky.** Žádné vlastní I/O nebo generování.

**Chyby a omezení.** Přijme i nesouvisející veřejný a soukromý objekt; soulad neověří.

**Čas, souběh a životnost.** Holder neřídí životnost předaných objektů.

**Volající a návaznosti.** Factory novy nebo přímé testové sestavení holderu.

**Ruční příklad `SIWC31-09` — neprovedený.** Vytvořit holder ze tří symbolických argumentů. Odkazy se uloží, žádná nová generace ani validace neproběhne.

<a id="symbol-921156d7ef9b3f5d"></a>

## 10. RsaKlic.novy

ID: `SYMBOL-921156d7ef9b3f5d`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:92`, konec na řádku 114. Typový kontrakt s výše popsanou redakcí:

```dart
factory RsaKlic.novy(String kid, int seme)
```

**Účel.** Připraví deterministicky seedovaný testový generátor a vytvoří RSA pár.

**Vstupy.** String kid a int seme, bez defaults.

**Výstup.** RsaKlic s RSAPublicKey/RSAPrivateKey z generátoru.

**Postup a větve.** FortunaRandom seeduje 32 bajty z vlastního callbacku. RSAKeyGenerator má exponent 65537, délku 1024 bitů a parametr 64; poté generateKeyPair a typové casty.

**Vedlejší účinky.** Při skutečném volání by prováděla RNG a generování klíče. V této dokumentaci nebyla volána.

**Chyby a omezení.** Deterministické testové seedování a krátké testové RSA nejsou produkční klíčová politika ani nová kryptografická aprobace. Chyby knihovny se propagují.

**Čas, souběh a životnost.** Synchronní výpočet, žádný izolát, timeout nebo perzistence.

**Volající a návaznosti.** Testovací setup ID-tokenových a přihlašovacích scénářů; argumenty fixtures nejsou opisovány.

**Ruční příklad `SIWC31-10` — neprovedený.** Zavolat factory dvakrát se stejným symbolickým seme. Zdroj používá deterministický přípravný seed a testové RSA parametry; nejde o nový důkaz entropie nebo vhodnosti pro produkci, factory zde nebyla volána.

<a id="symbol-3d40201d3f377031"></a>

## 11. RsaKlic.novy.@callback:1

ID: `SYMBOL-3d40201d3f377031`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:97`, konec na řádku 97. Typový kontrakt s výše popsanou redakcí:

```dart
(int i) => (i * 7 + seme) % 256
```

**Účel.** Určí jeden seedovací bajt podle indexu a vstupního seme.

**Vstupy.** Odvozený int i z `List<int>`.generate, zachycený int seme.

**Výstup.** int.

**Postup a větve.** Výraz (i*7+seme)%256 pro každý z 32 indexů.

**Vedlejší účinky.** Žádné vlastní I/O.

**Chyby a omezení.** Je to deterministická testová konstrukce, ne tvrzení o entropii či náhodnosti produkčního přihlášení.

**Čas, souběh a životnost.** Synchronní callback.

**Volající a návaznosti.** Pouze factory RsaKlic.novy při přípravě KeyParameter.

**Ruční příklad `SIWC31-11` — neprovedený.** RNG index i a symbolické seme. Callback popisuje (i*7+seme)%256, bez vytváření vzorku nebo volání RNG.

<a id="symbol-8bf45038aea04601"></a>

## 12. RsaKlic.jwk

ID: `SYMBOL-8bf45038aea04601`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:120`, konec na řádku 127. Typový kontrakt s výše popsanou redakcí:

```dart
Map<String, dynamic> jwk()
```

**Účel.** Sestaví veřejný JWK pro testový holder.

**Vstupy.** Bez parametrů; čte kid a veřejný klíč.

**Výstup.** `Map<String, dynamic>` s kty/use/alg/kid/n/e.

**Postup a větve.** Pro n/e převede BigInt komponenty a base64url; hodnoty kty/use/alg jsou protokolové konstanty.

**Vedlejší účinky.** Nová mapa a kódování, bez síťové publikace.

**Chyby a omezení.** Null assertion veřejných komponent nebo codec může vyhodit. Neexportuje soukromý exponent, ale není důkazem ověření skutečného provider klíče.

**Čas, souběh a životnost.** Synchronní, bez cache či rotace.

**Volající a návaznosti.** JWKS větev FalesnaOpenAi.klient.

**Ruční příklad `SIWC31-12` — neprovedený.** JWK z již předaného holderu. Vrací veřejné RSA parametry a kid, ne soukromý exponent; žádný skutečný JWK nebyl generován.

<a id="symbol-71be8e9615721746"></a>

## 13. RsaKlic.podepsat

ID: `SYMBOL-71be8e9615721746`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:129`, konec na řádku 145. Typový kontrakt s výše popsanou redakcí:

```dart
String podepsat(Map<String, dynamic> obsah, {Map<String, dynamic>? hlavicka})
```

**Účel.** Sestaví a podepíše testový třísegmentový JWS text.

**Vstupy.** `Map<String, dynamic>` obsah a optional nullable `Map<String, dynamic>` hlavicka.

**Výstup.** String ve formátu zakódovaná hlavička, payload a podpis.

**Postup a větve.** Nenulová hlavicka nahradí celou defaultní mapu, jinak alg s hodnotou RS256 a kid. JSON→UTF8→base64url; signer SHA256/RSA s opaque DER parametrem podepíše ASCII spojených segmentů.

**Vedlejší účinky.** Při volání by prováděla signing; zde nebyl vytvořen žádný podpis či token.

**Chyby a omezení.** Nepotvrzuje claimy, headeralg, issuer či audience. Chyby JSON, typů a kryptografické knihovny se propagují. Přesný DER literal je chráněný a neopsaný.

**Čas, souběh a životnost.** Synchronní bez správy klíčové životnosti.

**Volající a návaznosti.** Fake tokenová větev a testy s vlastními hlavičkami/obsahy.

**Ruční příklad `SIWC31-13` — neprovedený.** podepsat s explicitní prázdnou hlavickou. Prázdná mapa nahradí celý default včetně alg/kid, zatímco signer zůstává zvolený kódem. Podpis nebyl proveden.

<a id="symbol-3260c40f127aea53"></a>

## 14. obsahIdTokenu

ID: `SYMBOL-3260c40f127aea53`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:148`, konec na řádku 169. Typový kontrakt s výše popsanou redakcí:

```dart
Map<String, dynamic> obsahIdTokenu({
  required String aud,
  required String nonce,
  String sub = TESTOVACI_SUB,
  String email = TESTOVACI_EMAIL,
  DateTime? exp,
  String iss = SiwcKonstanty.issuer,
})
```

**Účel.** Připraví testovou mapu ID-tokenových claimů.

**Vstupy.** Povinné String aud/nonce; String sub/email mají pevné testové defaulty vyjádřené symbolicky, exp je DateTime?, iss má default SiwcKonstanty.issuer.

**Výstup.** `Map<String, dynamic>`, nikoli ověřený nebo podepsaný token.

**Postup a větve.** Audience je jednoprvkový `List<String>`. Exp je dodané datum nebo nyní+1h, exp/iat se převedou na epochové sekundy ~/1000; iat čte now samostatně. Přidá nonce a opaque provider namespace s pevnou testovou claim hodnotou.

**Vedlejší účinky.** Čte systémové hodiny jen pokud by helper běžel; tato funkce nebyla spuštěna.

**Chyby a omezení.** Nevaliduje exp vůči iat, issuer, e-mail ani příslušnost účtu. Symbolická defaultní hodnota není skutečný identifikátor nebo platný vendor profil.

**Čas, souběh a životnost.** Bez injektovaných hodin a bez společného časového snímku obou now.

**Volající a návaznosti.** FalesnaOpenAi tokenová větev a cílené testy ověřovače.

**Ruční příklad `SIWC31-14` — neprovedený.** Předat exp v minulosti a libovolný iss. Helper je vloží bez ověření platnosti; exp a iat nevznikají z jedné injektované hodiny.

<a id="symbol-feaece275c3ab638"></a>

## 15. FalesnaOpenAi

ID: `SYMBOL-feaece275c3ab638`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:174`, konec na řádku 261. Typový kontrakt s výše popsanou redakcí:

```dart
class FalesnaOpenAi
```

**Účel.** Simuluje provider HTTP odpovědi přes MockClient a drží pozorování požadavků.

**Vstupy.** Dvanáct polí je v tabulce; holder, veřejný seznam requestů, kontrolní/fixture údaje a override/barrier sloty.

**Výstup.** Objekt fake provideru; klient vzniká až metodou klient.

**Postup a větve.** Řídí pouze testové URL větve a syntetické odpovědi. Neprovádí opravdový provider login, PKCE kontrolu nebo autentizaci uživatele.

**Vedlejší účinky.** V MockClient větvi žádný externí HTTP provider; paměťové záznamy a při default tokenové odpovědi signing, kdyby test běžel.

**Chyby a omezení.** Veřejný seznam drží původní Request reference. Nejde o kompletní serverovou implementaci nebo bezpečnostní integraci.

**Čas, souběh a životnost.** Klienti ze stejné instance sdílejí pole; helper nemá zámek, dispose nebo account generation.

**Volající a návaznosti.** Přihlašovací/ID-tokenové/redakční testy; jejich dosavadní výsledky se nepřehrávají.

**Ruční příklad `SIWC31-15` — neprovedený.** Použít dva klienty ze stejné FalesnaOpenAi. Sdílejí záznamy a konfigurační pole, nejde o dva nezávislé poskytovatele.

<a id="symbol-b4e375bf0f83708b"></a>

## 16. FalesnaOpenAi.new

ID: `SYMBOL-b4e375bf0f83708b`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:175`, konec na řádku 175. Typový kontrakt s výše popsanou redakcí:

```dart
FalesnaOpenAi(RsaKlic klic)
```

**Účel.** Uloží RSA holder a inicializuje testový fake provider.

**Vstupy.** Povinný RsaKlic klic; typ rozvinut z this-parametru.

**Výstup.** FalesnaOpenAi.

**Postup a větve.** Vlastní konstruktor tělo nemá; ostatní pole mají deklarované počátky v tabulce.

**Vedlejší účinky.** Žádný síťový request nebo registrace reálného klienta.

**Chyby a omezení.** Předaný holder není nově ověřen.

**Čas, souběh a životnost.** Jedna instance je sdílený testový stav.

**Volající a návaznosti.** Setup testů nebo FalesnyProhlizec přijatý od setupu.

**Ruční příklad `SIWC31-16` — neprovedený.** Vytvořit FalesnaOpenAi z holderu. Uloží holder a počáteční testová pole; konstrukce nezahájí provider HTTP.

<a id="symbol-ca0887e99b4b5d05"></a>

## 17. FalesnaOpenAi.accessToken

ID: `SYMBOL-ca0887e99b4b5d05`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:187`, konec na řádku 187. Typový kontrakt s výše popsanou redakcí:

```dart
String accessToken(int n)
```

**Účel.** Vytvoří rozlišitelný testový access-tokenový text pro číslo n.

**Vstupy.** Povinný int n. Pevná textová šablona je chráněná, neopsaná.

**Výstup.** String, nikoli skutečně vydaný access token.

**Postup a větve.** Interpoluje n do pevné testové šablony. Nemění čítač sama.

**Vedlejší účinky.** Pouze lokální text, bez autentizace nebo persistence.

**Chyby a omezení.** Přesný fixture prefix nebyl znovu zveřejněn a nesmí se vydávat za vendor formát nebo platný token.

**Čas, souběh a životnost.** Synchronní bez expirace či revokace.

**Volající a návaznosti.** Defaultní tokenová odpověď po zvýšení citacTokenu.

**Ruční příklad `SIWC31-17` — neprovedený.** accessToken se symbolickým n. Vrací text testové šablony odvozený z n; přesný prefix se neopisuje a žádná autorizace tím nevzniká.

<a id="symbol-c94f7d1dcf3e07a2"></a>

## 18. FalesnaOpenAi.refreshToken

ID: `SYMBOL-c94f7d1dcf3e07a2`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:188`, konec na řádku 188. Typový kontrakt s výše popsanou redakcí:

```dart
String refreshToken(int n)
```

**Účel.** Vytvoří testový refresh-tokenový text odvozený z n.

**Vstupy.** Povinný int n a pevná chráněná šablona.

**Výstup.** String, nikoli skutečně vydaný refresh token.

**Postup a větve.** Interpolace n bez vlastní změny stavových polí.

**Vedlejší účinky.** Žádný refresh request, zápis či síť.

**Chyby a omezení.** Šablona neprokazuje kryptografii, platnost ani chování reálného poskytovatele.

**Čas, souběh a životnost.** Synchronní, bez životnosti tokenu.

**Volající a návaznosti.** Defaultní tokenová větev falešného klienta.

**Ruční příklad `SIWC31-18` — neprovedený.** refreshToken se symbolickým n. Obdobně testový text, bez skutečné obnovy nebo uložení přihlášení.

<a id="symbol-30586349df84bd18"></a>

## 19. FalesnaOpenAi.tokenPozadavky

ID: `SYMBOL-30586349df84bd18`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:201`, konec na řádku 203. Typový kontrakt s výše popsanou redakcí:

```dart
List<http.Request> tokenPozadavky()
```

**Účel.** Vybere zaznamenané requesty s přesnou tokenovou URL.

**Vstupy.** Bez parametrů; veřejný seznam pozadavky.

**Výstup.** Nový `List<http.Request>`.

**Postup a větve.** where přes toString URL a poté toList.

**Vedlejší účinky.** Nový seznam obsahuje původní mutable requestové objekty.

**Chyby a omezení.** Neověřuje metodu, body, pořadí protokolu nebo oprávnění. Není immutable audit.

**Čas, souběh a životnost.** Synchronní vyhodnocení aktuálního seznamu.

**Volající a návaznosti.** Testové aserce nad fake providerem, bez nové přejímky jejich těl.

**Ruční příklad `SIWC31-19` — neprovedený.** Pozadavky obsahují přesný tokenUrl i variantu s jiným query. Filtr vybírá přesnou shodu toString, nikoli prefix nebo pouze host/path.

<a id="symbol-0e23a38f11dbb845"></a>

## 20. FalesnaOpenAi.tokenPozadavky.@where:1

ID: `SYMBOL-0e23a38f11dbb845`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:202`, konec na řádku 202. Typový kontrakt s výše popsanou redakcí:

```dart
(http.Request r) => r.url.toString() == SiwcKonstanty.tokenUrl
```

**Účel.** Určí shodu jednoho requestu s tokenovou URL konstantou.

**Vstupy.** Odvozený http.Request r.

**Výstup.** bool.

**Postup a větve.** Porovnání r.url.toString()==SiwcKonstanty.tokenUrl.

**Vedlejší účinky.** Žádné.

**Chyby a omezení.** Jiný query či jiná celá URL nemá prefixovou shodu; metoda se ignoruje.

**Čas, souběh a životnost.** Synchronní callback.

**Volající a návaznosti.** Pouze tokenPozadavky.where.

**Ruční příklad `SIWC31-20` — neprovedený.** Request stejné URL s jinou metodou. Where callback metodu nehodnotí; samotná shoda proto není validací tokenového requestu.

<a id="symbol-f17d443535620e35"></a>

## 21. FalesnaOpenAi.revokePozadavky

ID: `SYMBOL-f17d443535620e35`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:204`, konec na řádku 206. Typový kontrakt s výše popsanou redakcí:

```dart
List<http.Request> revokePozadavky()
```

**Účel.** Vybere zaznamenané requesty s přesnou revoke URL.

**Vstupy.** Bez parametrů; pozadavky.

**Výstup.** Nový `List<http.Request>` se stejnými objekty.

**Postup a větve.** where s revoke predikátem, poté toList.

**Vedlejší účinky.** Pouze seznamová kopie, žádná skutečná revokace.

**Chyby a omezení.** Počet/shoda requestu není důkazem platného odhlášení nebo doručení.

**Čas, souběh a životnost.** Synchronní, bez časového řezu či locku.

**Volající a návaznosti.** Testy odhlášení a simulace revokace.

**Ruční příklad `SIWC31-21` — neprovedený.** Filtrovat revoke požadavky a změnit původní Request. Vrácený seznam je nový, ale jeho objekty jsou původní reference; nejde o neměnný auditní snapshot.

<a id="symbol-c1db23d425ce1c30"></a>

## 22. FalesnaOpenAi.revokePozadavky.@where:1

ID: `SYMBOL-c1db23d425ce1c30`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:205`, konec na řádku 205. Typový kontrakt s výše popsanou redakcí:

```dart
(http.Request r) => r.url.toString() == SiwcKonstanty.revokeUrl
```

**Účel.** Určí přesnou URL shodu pro revoke větev.

**Vstupy.** Odvozený http.Request r.

**Výstup.** bool.

**Postup a větve.** toString URL proti SiwcKonstanty.revokeUrl.

**Vedlejší účinky.** Žádné.

**Chyby a omezení.** Nekontroluje token nebo HTTP metodu.

**Čas, souběh a životnost.** Synchronní callback.

**Volající a návaznosti.** Pouze revokePozadavky.where.

**Ruční příklad `SIWC31-22` — neprovedený.** Request bez tokenu se stejnou revoke URL. Predikát řeší pouze URL, nevytváří důkaz revokace tokenu.

<a id="symbol-eced0f39135dadf7"></a>

## 23. FalesnaOpenAi.pocetJwks

ID: `SYMBOL-eced0f39135dadf7`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:207`, konec na řádku 209. Typový kontrakt s výše popsanou redakcí:

```dart
int get pocetJwks
```

**Účel.** Spočítá aktuálně zaznamenané requesty na JWKS URL.

**Vstupy.** Bez parametrů; pozadavky.

**Výstup.** int.

**Postup a větve.** where přes přesnou URL a length.

**Vedlejší účinky.** Bez requestu nebo stahování klíčů.

**Chyby a omezení.** Není počtem úspěšných ověření podpisu ani nezávislou statistikou skutečného serveru.

**Čas, souběh a životnost.** Synchronní getter nad mutable seznamem.

**Volající a návaznosti.** Testové aserce počtu mock JWKS přístupů.

**Ruční příklad `SIWC31-23` — neprovedený.** Pozadavky obsahují neznámou URL a přesnou JWKS URL. Getter počítá jen přesnou JWKS shodu, přesto seznam zachytává i ostatní requesty.

<a id="symbol-531d0b944cb85543"></a>

## 24. FalesnaOpenAi.pocetJwks.@where:1

ID: `SYMBOL-531d0b944cb85543`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:208`, konec na řádku 208. Typový kontrakt s výše popsanou redakcí:

```dart
(http.Request r) => r.url.toString() == SiwcKonstanty.jwksUrl
```

**Účel.** Filtruje jeden request pro počet JWKS přístupů.

**Vstupy.** Odvozený http.Request r.

**Výstup.** bool.

**Postup a větve.** Exact toString proti SiwcKonstanty.jwksUrl.

**Vedlejší účinky.** Žádné.

**Chyby a omezení.** Ignoruje metodu/status a neověřuje JWK.

**Čas, souběh a životnost.** Synchronní callback.

**Volající a návaznosti.** pocetJwks.where.

**Ruční příklad `SIWC31-24` — neprovedený.** Stejný hostname ale odlišná JWKS URL. Predikát má exact toString porovnání; nepoužívá pouze hostname.

<a id="symbol-273bb212d14ee77d"></a>

## 25. FalesnaOpenAi.klient

ID: `SYMBOL-273bb212d14ee77d`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:211`, konec na řádku 260. Typový kontrakt s výše popsanou redakcí:

```dart
MockClient klient()
```

**Účel.** Vytvoří nový MockClient s vlastním async handlerem nad stejným fake providerem.

**Vstupy.** Bez parametrů; handler zachytí this a všechna mutable pole instance.

**Výstup.** MockClient.

**Postup a větve.** Předá callback konstruktoru, neprovede jej hned a nezavolá skutečného poskytovatele.

**Vedlejší účinky.** Vlastní vytvoření klienta nepřidá request do seznamu.

**Chyby a omezení.** Jde o testový transport, ne celé zabezpečení poskytovatele.

**Čas, souběh a životnost.** Dva klienti sdílejí jeden stav, nevzniká kopie fake provideru.

**Volající a návaznosti.** Setup testované SIWC služby nebo ověřovače.

**Ruční příklad `SIWC31-25` — neprovedený.** Vytvořit MockClient a předat request. Callback zachytí request před větvením; neznámé URL vrátí mock404 s neopsaným fixturetextem, žádná provider síť.

<a id="symbol-02c48395a21fe114"></a>

## 26. FalesnaOpenAi.klient.@MockClient:1

ID: `SYMBOL-02c48395a21fe114`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:211`, konec na řádku 260. Typový kontrakt s výše popsanou redakcí:

```dart
(http.Request req) async { /* tělo mock handleru */ }
```

**Účel.** Zpracuje jeden request bez kontaktu se skutečným poskytovatelem.

**Vstupy.** Odvozený http.Request req; čte mutable odpovědi, barrier, nonce, scope a holder.

**Výstup.** `Future<http.Response>`, případně propagovaná chyba.

**Postup a větve.** Nejdřív append request. Exact JWKS vrátí mapu veřejných klíčů se statusem 200, revoke nastavený status. Token přečte bodyFields; refresh čeká na barrier a potom čte override, ostatní granty čtou exchangeoverride. Override skončí před zvýšením čítače nebo podpisem. Default zvýší čítač, vytvoří idt s aud z povinného client_id!, nonce s opaque fallbackem a sub; uloží posledniIdToken. IDtoken se do odpovědi vloží jen při exact authorization_code. Ostatní tokenová pole jsou testové templates, typ Bearer, doba 3600 sekund a scope. Neznámá URL dostane404 a opaque text.

**Vedlejší účinky.** Mutable capture, counter a případné signing při testovém běhu; žádný provider network call v této větvi.

**Chyby a omezení.** Nekontroluje HTTP metodu, skutečný code/PKCE nebo legitimitu klienta. Chyby bodyFields, chybějící client_id, podpisu či Response se nechytají. Záznam requestu už může zůstat.

**Čas, souběh a životnost.** Override se u refresh čte až po await, takže změna během čekání může ovlivnit výsledek. Žádné cancel/rollback/generation.

**Volající a návaznosti.** MockClient vzniklý metodou klient; helper sám skutečný HTTP loopback nezajišťuje.

**Ruční příklad `SIWC31-26` — neprovedený.** Zablokovat refresh přes brzdaObnovy a během čekání přepsat override. Po uvolnění se čte aktuální override; vrací se před zvýšením čítače a před signingem. Bez override se vytvoří standardní fake odpověď.

<a id="symbol-a52df55a108dc6b6"></a>

## 27. FalesnyProhlizec

ID: `SYMBOL-a52df55a108dc6b6`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:266`, konec na řádku 294. Typový kontrakt s výše popsanou redakcí:

```dart
class FalesnyProhlizec
```

**Účel.** Simuluje otevření prohlížeče a následné volání návratové URI.

**Vstupy.** Pět polí: fake provider, seznam URI, custom dotaz, status a Future posledního volání.

**Výstup.** Objekt, nikoli systémový browser.

**Postup a větve.** otevrit sestaví callback podle authorize URI a spustí obecný HTTP helper.

**Vedlejší účinky.** Kdyby test běžel, callback request by mohl být skutečné HttpClient volání. Zde se nestalo.

**Chyby a omezení.** Zamýšlený loopback není v obecném helperu ověřen cílovou host branou. Není důkazem browserové/vnější integrace.

**Čas, souběh a životnost.** Bez vlastního dispose, cancel či izolace souběžných otevření.

**Volající a návaznosti.** Přihlašovací a redakční testy; ne běžné produkční UI.

**Ruční příklad `SIWC31-27` — neprovedený.** Vytvořit falešný browser. Vlastní seznam URI a stavové sloty jsou jen testové objekty; skutečný systémový browser se neotevře.

<a id="symbol-7f8b1a0d9d2a17f2"></a>

## 28. FalesnyProhlizec.new

ID: `SYMBOL-7f8b1a0d9d2a17f2`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:267`, konec na řádku 267. Typový kontrakt s výše popsanou redakcí:

```dart
FalesnyProhlizec(FalesnaOpenAi openAi)
```

**Účel.** Uloží odkaz na fake provider.

**Vstupy.** Povinný FalesnaOpenAi openAi.

**Výstup.** FalesnyProhlizec.

**Postup a větve.** Přímý this-parametr a počátky polí bez další práce.

**Vedlejší účinky.** Žádný browser nebo HTTP.

**Chyby a omezení.** Nekontroluje klíče, URL či účet fake provideru.

**Čas, souběh a životnost.** Sdílený odkaz, nikoli kopie.

**Volající a návaznosti.** Testový setup.

**Ruční příklad `SIWC31-28` — neprovedený.** Konstruktor browseru se symbolickou fake službou. Jen uloží odkaz; nevytvoří klienta ani callback listener.

<a id="symbol-6ea06dd2463c57c8"></a>

## 29. FalesnyProhlizec.otevrit

ID: `SYMBOL-6ea06dd2463c57c8`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:277`, konec na řádku 293. Typový kontrakt s výše popsanou redakcí:

```dart
Future<bool> otevrit(Uri url)
```

**Účel.** Sestaví a zahájí callback request a před jeho dokončením vrátí true.

**Vstupy.** Uri url; optional dotaz má typ `Map<String, String>` Function(Uri authorize)?.

**Výstup.** `Future<bool>`, normálně true; chyby přípravy mohou Future odmítnout.

**Postup a větve.** Append otevreno, z query uloží nonce. Custom dotaz úplně nahrazuje default mapu. Jinak code je opaque fixture, state se bere s ! a client_id/scope z fake provideru. Uri.parse(redirect_uri!).replace(queryParameters) vytvoří cíl. Uloží zavolat(cil).then(status assignment) do Future slotu bez await a vrátí true.

**Vedlejší účinky.** Záznam URI, změna fake nonce a zahájení potenciálně skutečného HTTP, pokud by helper běžel.

**Chyby a omezení.** Chybějící state/redirect_uri, custom callback nebo parse může vyhodit po předchozích mutacích. True není úspěšný callback, HTTP status ani login. Staré status/Future sloty se předem nemažou.

**Čas, souběh a životnost.** Žádný generation/cancel/busy. Více otevření může přepsat slot posledního volání.

**Volající a návaznosti.** Předaný launcher testované SIWC služby; ne skutečná launchUrl implementace.

**Ruční příklad `SIWC31-29` — neprovedený.** Custom dotaz vrátí prázdnou mapu. Nahradí celý fallback, nedoplní se automaticky kód/state/client_id; helper přesto zkusí request a vrátí true před jeho dokončením.

<a id="symbol-abdd5c1aa67aebab"></a>

## 30. FalesnyProhlizec.otevrit.@then:1

ID: `SYMBOL-abdd5c1aa67aebab`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:291`, konec na řádku 291. Typový kontrakt s výše popsanou redakcí:

```dart
(int s) => posledniStatus = s
```

**Účel.** Po úspěšném HTTP statusu jej přiřadí do posledniStatus.

**Vstupy.** Odvozený int s z `Future<int>` zavolat.

**Výstup.** Výraz přiřazení má hodnotu s; helper výslednou Future drží jako `Future<void>?` a hodnotu dále nečte.

**Postup a větve.** Jedno přiřazení posledniStatus=s. Zdroj callback nemá explicitní parametr ani return anotaci; safe kontrakt rozvíjí typ vstupu.

**Vedlejší účinky.** Změní jeden slot browseru.

**Chyby a omezení.** Chyba původní Future tuto úspěchovou větev neprovede; není catch ani automatické vynulování starého statusu.

**Čas, souběh a životnost.** Běží až po dokončení requestu, ale otevrit už mohlo vrátit true.

**Volající a návaznosti.** then v FalesnyProhlizec.otevrit.

**Ruční příklad `SIWC31-30` — neprovedený.** Zavolat then po úspěšném statusu. Přiřadí status do slotu. Chyba requestu tuto větev neprovede a starý posledniStatus nemusí být vymazán.

<a id="symbol-99540b4f5b9c13da"></a>

## 31. zavolat

ID: `SYMBOL-99540b4f5b9c13da`. Zdroj `mobile/test/core/ai/siwc/siwc_pomocnik.dart:297`, konec na řádku 307. Typový kontrakt s výše popsanou redakcí:

```dart
Future<int> zavolat(Uri cil, {String metoda = 'GET'})
```

**Účel.** Provede obecný HTTP request, odčerpá odpověď a vrátí status.

**Vstupy.** Uri cil a optional String metoda s defaultem GET.

**Výstup.** `Future<int>` se statusCode, včetně 4xx/5xx; chyby se propagují.

**Postup a větve.** Vytvoří HttpClient s connectionTimeout na tři sekundy. V try await openUrl,close a `drain<void>`, potom status. Finally client.close(force:true).

**Vedlejší účinky.** Kdyby byl spuštěn, jde o skutečné síťové I/O. Během dokumentace nebyl zavolán.

**Chyby a omezení.** URI sám neomezuje na loopback. Connection timeout není celý request/drain deadline. Selhání přípravy klienta je před try; hlavní chyby nemá catch.

**Čas, souběh a životnost.** Po vstupu do try se pokusí o forceclose i při chybě; žádný externí cancel nebo retry.

**Volající a návaznosti.** Falešný browser a loopback testy, pouze jako deklarované callery bez vykonání.

**Ruční příklad `SIWC31-31` — neprovedený.** Předat obecnou HTTP URI a dostat4xxodpověď. Vlastní helper nekontroluje loopback a vrací status po drain; connectionTimeout na tři sekundy není celkový deadline. Žádná URI nebyla zde skutečně volána.

## Hranice důkazu

MockClient nahrazuje provider HTTP transport; není vnějším ověřením účtu či podpisu od poskytovatele. Naproti tomu `zavolat` používá obecný `HttpClient` a sám neomezuje cílovou URI na loopback. Zamýšlená lokální testová role a skutečný guard jsou různé věci. Při dokumentování nebyla tato cesta vykonána.

Přesné callery v sourozeneckých testových souborech jsou doloženy pouze bezpečnými názvy, lokátory a otisky řádků. Jejich fixture argumenty se neopisují a jejich těla či výsledek nejsou novým PASS. Žádný nový security, produkční, klinický nebo release závěr z těchto pomocníků neplyne.
