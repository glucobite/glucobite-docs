# Mobil: ID aplikace z otisku podpisového klíče

[Reference](../README.md) · [Sestavit a nainstalovat Android aplikaci](../../instalace/android.md#id-aplikace) · [Sestavovací skript APK](../provoz/build-apk-skript.md) · [Veřejný export: hlídky RUN9](../provoz/verejny-export-run9.md)

RUN9-APP-ID varianta D (rozhodnutí majitele 9. 11. 2026): každé vlastní sestavení dostane vlastní ID aplikace odvozené z podpisového klíče, aby ostatní neměli stejné ID jako autor. Stránka popisuje zdroj HEAD `c23642ff8`. Nic se nespouštělo, nestavělo ani neinstalovalo. Soubory klíčů, `key.properties` ani konfiguraci majitele jsem nečetl a žádné skutečné otisky se tu neuvádějí.

## Stav podle evidence

| Stav | Co obsahuje |
|---|---|
| Předchozí APK 1.44.0+58 (`d8a1bf1c4`, u majitele nainstalované 6. 11. 2026) | Nic z RUN9-APP-ID. Prázdné `GB_APPLICATION_ID` tehdy znamenalo `com.glucobite.mobile`. V O aplikaci není řádek ID a otisku. |
| Postavené, nenainstalované APK 1.45.0+59 (11. 11. 09:58) | Groovy skript, nativní plugin i řádek v O aplikaci. Build následoval commit `b10ef3b3d` (09:36), který přepsal skript do Groovy právě kvůli pádu release lintu tohoto buildu. Commit buildu v evidenci uveden není. |
| APK 1.46.0+60 (postaveno 11. 11. 22:46 z `2aef011b2`, u majitele nainstalované 12. 11. 2026) | Totéž, soubory jsou shodné s HEAD. |
| Repozitář HEAD `c23642ff8` | Totéž a navíc `deploy/glucobite.py assetlinks` a hlídka exportu T27. |

Jaké ID mají konkrétní postavená APK, tato stránka nedokládá. Podle komentáře v `build-apk.ps1` má majitel ID v konfiguraci vyplněné výslovně; konfiguraci jsem nečetl. Majitel hlásí, že APK 1.46.0+60 nainstaloval 12. 11. 2026 přes 1.44.0+58 bez odinstalace (`CHANGELOG-APK.md` `[1.46.0+60]`). Android takovou aktualizaci přijme jen při stejném ID aplikace a stejném podpisovém klíči; jiné ID by vytvořilo druhou aplikaci vedle staré (FIND-D3-1012). Hlášení proto odpovídá tomu, že ID aplikace u majitele zůstalo stejné. Samotné ID ani otisk z řádku v O aplikaci projekt nezapsal; větev s prázdným `GB_APPLICATION_ID` tím ověřená není.

## Pravidlo ID: `mobile/android/gradle/gb-application-id.gradle`

Groovy skript bez vlastní identity v registrech, protože registry Groovy nevedou (viz ZBYTEK balíku B6). `build.gradle.kts` ho načte přes `apply(from = "../gradle/gb-application-id.gradle")` a převezme `extra["gbApplicationId"]`. Skript dále nastaví `gbIdPuvod` (`konfigurace`, `otisk` nebo `zalozni`) a `gbOtiskPodpisu`. Původní Kotlin skript `mobile/android/app/gb-application-id.gradle.kts` (commit `37f73eb45`) shazoval release lint (`lintVitalAnalyzeRelease`). Commit `b10ef3b3d` ho proto nahradil Groovy skriptem se stejnou logikou mimo složku modulu.

1. **Konfigurace.** `GB_APPLICATION_ID` z kořenového `glucobite.config.json` (oříznuté). Neplatný JSON nebo tvar mimo regex `^[a-zA-Z][a-zA-Z0-9_]*(\.[a-zA-Z][a-zA-Z0-9_]*)+$` zastaví konfiguraci Gradlu.
2. **Otisk.** Prázdná hodnota ⇒ `app.glucobite.k` + prvních 12 znaků SHA-256 otisku DER certifikátu klíče `keyAlias` z keystore `storeFile` (malá hex, bez dvojteček). Stejnou definici používá `deploy/glucobite.py` pro `assetlinks.json`; obě místa se musí měnit spolu.
3. **Záloha.** Bez `key.properties` nebo s nečitelným klíčem ⇒ `app.glucobite.debug`. Chybová zpráva záměrně neobsahuje text výjimky, aby nic z `key.properties` neuniklo.
4. **Stráž ID autora.** Výsledné `com.glucobite.mobile` nebo `com.glucobite.mobile.<cokoli>` je ID autora. Bez proměnné prostředí `GB_MAJITEL_APP_ID=1` se zastaví úlohy `assembleRelease`, `bundleRelease` a `packageRelease`, a to až při jejich spuštění (`doFirst`). Ladicí build a `flutter run` projdou.
5. **Nečitelný klíč.** Existuje-li `key.properties`, ale klíč nejde přečíst (chybí `storeFile` nebo `keyAlias`, soubor neexistuje, alias v něm není, špatné heslo), zastaví stejné release úlohy. Když `key.properties` chybí úplně, tato stráž se nezapne; release pak zastaví samostatná pojistka AUD8-023 v `build.gradle.kts`.

<a id="ladici-pripona"></a>

**Ladicí přípona.** `build.gradle.kts` (ř. 126–134) přidá ladicímu buildu (`debug`) `applicationIdSuffix = ".zkusebna"` k výsledku pravidla výše. Ladicí APK má tedy ID `<ID z konfigurace>.zkusebna`, `app.glucobite.k<12 hex>.zkusebna`, nebo `app.glucobite.debug.zkusebna`. Komentář na ř. 127–129 i skripty zkušebny (`zkusebna/build-zkusebni-apk.ps1`, `zkusebna/emulator-zkusebna.ps1`, `zkusebna/mobil_tour/adb_ovladani.py`, `zkusebna/navod-aplikace/novy_ucet.py`) ale počítají s pevným `com.glucobite.mobile.zkusebna`. To sedí jen tehdy, když konfigurace nastaví ID autora. Při výchozím `glucobite.config.example.json` s prázdným `GB_APPLICATION_ID` má zkušební APK jiné ID. Kontrola balíku v `build-zkusebni-apk.ps1` pak (je-li k dispozici aapt) skončí kódem 5, `emulator-zkusebna.ps1 instaluj` instalaci (také jen s aapt) odmítne kódem 2 a nástroje emulátoru aplikaci nenajdou (FIND-D3-1017). Týká se to jen vývojových nástrojů, ne aplikace v telefonu pacienta. Ověřeno na `c23642ff8`; na pozdějším HEAD `069fd592f` jsou tyto soubory beze změny.

Při ID z otisku Gradle vypíše ID a celý otisk s dvojtečkami do výstupu buildu. Namespace `com.glucobite.mobile` zůstává; ID aplikace a namespace jsou dvě různé věci. Ve zdroji APK 1.46.0+60 (`2aef011b2`) jde řádek `GlucoBite: ID aplikace …` (při ID z otisku s otiskem, jinak s původem ID) přes `logger.lifecycle`; tuto úroveň podle komentáře, který přidal až `9b636bf08` (ř. 122–125), `flutter build apk` bez `-v` nezobrazí. Od `9b636bf08` v repozitáři (zatím v žádném vydaném APK) jdou oba řádky přes `logger.quiet` (ř. 129 a 134, komentář APK-ID-VYPIS ř. 122–125), takže je podle komentáře výpis ukáže vždy. Na ID ani otisk to vliv nemá; výpis dokumentace nespouštěla. Projektová zkouška 13. 11. 2026 ve virtuálním počítači (zpráva `docs/navody/apk-sestaveni/vm-zkousky/PRO-AGENTA-overeni-2026-11-13.md`, commit `8249b33d6`, SHA-256 `df42eb28b5d9…`) uvádí u zkušebního sestavení z revize `4eba05415` řádek `GlucoBite: ID aplikace …` hned po `pub get` v běžném výpisu a shodu ID s `keytool -list -v`. Jde o sestavení s vymyšleným klíčem, ne o APK u majitele.

## `assetlinks.json` na serveru

`python3 deploy/glucobite.py assetlinks <otisk>` přijme otisk SHA-256 s dvojtečkami i bez nich a zapíše `deploy/nginx/public/assetlinks.json` s ID `app.glucobite.k<12 hex>`. Volba `--id-aplikace <id>` je pro APK s výslovně nastaveným ID a `--prepsat` přepíše existující soubor. `install --otisk-apk <otisk>` soubor vytvoří rovnou, bez otisku jen vysvětlí, co chybí. `doctor` hlásí chybu, když ID tvaru `app.glucobite.k…` nesedí s otiskem v souboru. Nginx soubor posílá na `https://<server>/.well-known/assetlinks.json`. Odkaz z e-mailu pro obnovu hesla otevře appku jen tehdy, když ID i otisk sedí. Podrobnosti nasazení patří balíku B3. Funkce příkazů `assetlinks`, `install` a `doctor` popisuje [reference pomocníka vlastního serveru](../provoz/deploy-glucobite.md).

## Nativní kanál a řádek v O aplikaci

<a id="symbol-6e809d7e88f94f01"></a>
### `IdentitaAplikacePlugin`

**ID:** `SYMBOL-6e809d7e88f94f01` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/IdentitaAplikacePlugin.kt:30–86`

```kotlin
class IdentitaAplikacePlugin : FlutterPlugin
```

Nativní Flutter plugin, který appce sdělí její ID aplikace a otisk podpisového certifikátu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné parametry; při připojení k enginu dostane kontext aplikace a messenger. Výsledek: Kanál `com.glucobite/identita_aplikace` s jedinou metodou `identita`. Postup: Při připojení vytvoří kanál a obsluhu volání, při odpojení ji odstraní. Otisk počítá soukromá funkce otiskPodpisu. Účinky: Registrace obsluhy kanálu; nic nezapisuje, nic nesíťuje. Chyby a meze: Chyby čtení podpisu nevyhazuje, vrací otisk null. Heslo ani klíč nečte; otisk je veřejný údaj. Volající: MainActivity.configureFlutterEngine: `flutterEngine.plugins.add(IdentitaAplikacePlugin())`. Životnost: Žije s Flutter enginem aktivity.

<a id="symbol-ca39b01beb7c8c20"></a>
### `IdentitaAplikacePlugin.Companion`

**ID:** `SYMBOL-ca39b01beb7c8c20` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/IdentitaAplikacePlugin.kt:32–34`

```kotlin
companion object
```

Drží jméno kanálu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Konstanta CHANNEL = `com.glucobite/identita_aplikace`. Postup: Jen deklarace konstanty. Účinky: Žádné. Chyby a meze: Jméno musí sedět s Dart stranou (IdentitaAplikaceService.kanal); překladač to nehlídá. Volající: onAttachedToEngine. Životnost: Statická konstanta.

<a id="symbol-a706dc509c85c682"></a>
### `IdentitaAplikacePlugin.onAttachedToEngine`

**ID:** `SYMBOL-a706dc509c85c682` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/IdentitaAplikacePlugin.kt:38–54`

```kotlin
override fun onAttachedToEngine(binding: FlutterPlugin.FlutterPluginBinding)
```

Zaregistruje obsluhu kanálu identity.

**Vstupy, výsledek, účinky a meze:** Vstupy: FlutterPluginBinding (applicationContext, binaryMessenger). Výsledek: Na metodu `identita` vrátí mapu `{id: packageName, otisk: <64 malých hex> nebo null}`; jiná metoda dostane notImplemented. Postup: Vytvoří MethodChannel, nastaví handler, uloží kanál do pole channel. ID je packageName běžící instalace (u ladicího buildu i s příponou). Účinky: Registrace handleru. Chyby a meze: Výjimky otisku řeší otiskPodpisu (vrací null). Volající: Flutter engine při přidání pluginu. Životnost: Jednou na engine.

<a id="symbol-26e28d51c987ef3a"></a>
### `IdentitaAplikacePlugin.onDetachedFromEngine`

**ID:** `SYMBOL-26e28d51c987ef3a` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/IdentitaAplikacePlugin.kt:56–59`

```kotlin
override fun onDetachedFromEngine(binding: FlutterPlugin.FlutterPluginBinding)
```

Odpojí obsluhu kanálu.

**Vstupy, výsledek, účinky a meze:** Vstupy: FlutterPluginBinding (nepoužit). Výsledek: Žádný. Postup: Nastaví handler na null a pole channel vynuluje. Účinky: Odregistrace handleru. Chyby a meze: Žádné vlastní. Volající: Flutter engine. Životnost: Při zániku enginu.

<a id="symbol-8e4e29406b98dc21"></a>
### `IdentitaAplikacePlugin.otiskPodpisu`

**ID:** `SYMBOL-8e4e29406b98dc21` · **Umístění:** `mobile/android/app/src/main/kotlin/com/glucobite/mobile/IdentitaAplikacePlugin.kt:61–85`

```kotlin
private fun otiskPodpisu(kontext: Context): String?
```

Spočítá SHA-256 otisk certifikátu, kterým je instalace podepsaná.

**Vstupy, výsledek, účinky a meze:** Vstupy: Context aplikace (packageManager, packageName). Výsledek: 64 malých hex znaků bez dvojteček, nebo null. Postup: Android 9+ (SDK ≥ 28): GET_SIGNING_CERTIFICATES; chybí-li signingInfo, vrací null. Víc podepisujících ⇒ apkContentsSigners, jinak poslední položka signingCertificateHistory (aktuální klíč po rotaci). Starší Android: zastaralé GET_SIGNATURES. Pokračuje jen při právě jednom podpisu; SHA-256 z bajtů certifikátu (DER) převede na hex. Účinky: Čtení PackageManageru; nic nezapisuje. Chyby a meze: Víc podpisů nebo žádný ⇒ null. Jakýkoli Throwable ⇒ null (Dart pak ukáže „nevíme“). Volající: Obsluha metody `identita` v onAttachedToEngine. Životnost: Při každém volání `identita` znovu.

<a id="symbol-b142d178ddcc02cd"></a>
### `IdentitaAplikace`

**ID:** `SYMBOL-b142d178ddcc02cd` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:3–37`

```dart
class IdentitaAplikace
```

Neměnná hodnota: ID aplikace a otisk podpisu běžící instalace.

**Vstupy, výsledek, účinky a meze:** Vstupy: Volitelné id a otisk (String?). Výsledek: Objekt s poli id, otisk, konstantou nezjisteno (obě null) a getterem otiskSDvojteckami. Postup: Jen nese hodnoty; neplatný otisk neopravuje. Účinky: Žádné. Chyby a meze: null znamená „nezjištěno“ (DK11: nic se nedopočítává). Volající: IdentitaAplikaceService.nacti, IdAplikaceTile. Životnost: Hodnotový objekt.

<a id="symbol-6380e7d735e2c48b"></a>
### `IdentitaAplikace.new`

**ID:** `SYMBOL-6380e7d735e2c48b` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:15–15`

```dart
const IdentitaAplikace({this.id, this.otisk})
```

Vytvoří hodnotu identity.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pojmenované id a otisk, obojí volitelné. Výsledek: Instance IdentitaAplikace. Postup: Const konstruktor, bez kontrol. Účinky: Žádné. Chyby a meze: Nevaliduje tvar. Volající: nacti, konstanta nezjisteno, testy. Životnost: Const.

<a id="symbol-fcdb2cab45f18c8e"></a>
### `IdentitaAplikace.otiskSDvojteckami`

**ID:** `SYMBOL-fcdb2cab45f18c8e` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:27–36`

```dart
String? get otiskSDvojteckami
```

Vrátí otisk ve tvaru `AA:BB:…`, jaký vypisuje `keytool -list -v` a jaký patří do `assetlinks.json`.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pole otisk. Výsledek: 32 dvojic velkých hex znaků oddělených dvojtečkou, nebo null. Postup: Projde jen otisk o přesně 64 malých hex znacích (regex `^[0-9a-f]{64}$`), rozdělí ho po dvou znacích, převede na velká písmena a spojí dvojtečkou. Účinky: Žádné. Chyby a meze: Chybějící nebo jinak tvarovaný otisk (i velká písmena) ⇒ null. Volající: IdAplikaceTile.build a jeho onTap. Životnost: Čistý getter.

<a id="symbol-d1a27a0f37be330d"></a>
### `IdentitaAplikaceService`

**ID:** `SYMBOL-d1a27a0f37be330d` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:39–63`

```dart
class IdentitaAplikaceService
```

Čte identitu z nativního kanálu `com.glucobite/identita_aplikace`.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Statický kanál kanal a metoda nacti. Postup: Statická třída se soukromým konstruktorem. Účinky: Volání platformního kanálu. Chyby a meze: Viz nacti. Volající: IdAplikaceTile (výchozí nacitac). Životnost: Bez instance.

<a id="symbol-b06efe63d92cd3c2"></a>
### `IdentitaAplikaceService._`

**ID:** `SYMBOL-b06efe63d92cd3c2` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:42–42`

```dart
const IdentitaAplikaceService._()
```

Zabrání vytváření instancí.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Žádný. Postup: Soukromý const konstruktor. Účinky: Žádné. Chyby a meze: Žádné. Volající: Nikdo. Životnost: Const.

<a id="symbol-e47c26621aaaacdb"></a>
### `IdentitaAplikaceService.nacti`

**ID:** `SYMBOL-e47c26621aaaacdb` · **Umístění:** `mobile/lib/core/services/identita_aplikace.dart:47–62`

```dart
static Future<IdentitaAplikace> nacti() async
```

Zjistí ID aplikace a otisk podpisu běžící instalace.

**Vstupy, výsledek, účinky a meze:** Vstupy: Odpověď metody `identita` nativního kanálu. Výsledek: IdentitaAplikace; při nezdaru IdentitaAplikace.nezjisteno. Postup: invokeMapMethod('identita'). Null odpověď ⇒ nezjisteno. id se převezme jen jako neprázdný String, otisk jen jako neprázdný String převedený na malá písmena; jinak null. Účinky: Jedno volání platformního kanálu. Chyby a meze: Nikdy nevyhodí: chybějící kanál (iOS, testy, starší nativní část) nebo jakákoli výjimka ⇒ nezjisteno. Volající: IdAplikaceTile (výchozí nacitac). Životnost: Při každém vytvoření dlaždice.

<a id="symbol-483c1c143382623f"></a>
### `IdAplikaceTile`

**ID:** `SYMBOL-483c1c143382623f` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:7–20`

```dart
class IdAplikaceTile
```

Řádek „ID aplikace a otisk podpisu“ v Nastavení › O aplikaci.

**Vstupy, výsledek, účinky a meze:** Vstupy: Volitelný nacitac (výchozí IdentitaAplikaceService.nacti; v testech náhrada). Výsledek: StatefulWidget. Postup: Stav drží _IdAplikaceTileState. Účinky: Žádné vlastní. Chyby a meze: Viz stav. Volající: SettingsPage, sekce O aplikaci (za řádkem verze). Životnost: Widget.

<a id="symbol-5d76ea78498c9444"></a>
### `IdAplikaceTile.new`

**ID:** `SYMBOL-5d76ea78498c9444` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:13–13`

```dart
const IdAplikaceTile({super.key, this.nacitac = IdentitaAplikaceService.nacti})
```

Vytvoří dlaždici.

**Vstupy, výsledek, účinky a meze:** Vstupy: key, nacitac. Výsledek: Instance. Postup: Const konstruktor s výchozím načítačem. Účinky: Žádné. Chyby a meze: Žádné. Volající: SettingsPage (`const IdAplikaceTile()`), testy. Životnost: Const.

<a id="symbol-b385f332a19caa61"></a>
### `IdAplikaceTile.createState`

**ID:** `SYMBOL-b385f332a19caa61` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:18–19`

```dart
@override
  State<IdAplikaceTile> createState()
```

Vytvoří stav dlaždice.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: _IdAplikaceTileState. Postup: Přímé vytvoření. Účinky: Žádné. Chyby a meze: Žádné. Volající: Flutter framework. Životnost: Jednou na element.

<a id="symbol-4178e1c5e7c6d57a"></a>
### `_IdAplikaceTileState`

**ID:** `SYMBOL-4178e1c5e7c6d57a` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:22–72`

```dart
class _IdAplikaceTileState extends State<IdAplikaceTile>
```

Načte identitu jednou a zobrazí ji.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.nacitac. Výsledek: Pole _identita (null = načítá se). Postup: initState spustí načtení, build kreslí podle _identita. Účinky: setState po dokončení načtení. Chyby a meze: Chyba načítače ⇒ nezjisteno. Volající: Flutter framework. Životnost: Po dobu zobrazení Nastavení.

<a id="symbol-2112ecdf25b76c55"></a>
### `_IdAplikaceTileState.initState`

**ID:** `SYMBOL-2112ecdf25b76c55` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:25–33`

```dart
@override
  void initState()
```

Spustí jedno načtení identity.

**Vstupy, výsledek, účinky a meze:** Vstupy: widget.nacitac. Výsledek: Žádný (asynchronně nastaví _identita). Postup: Zavolá nacitac(); výsledek (then) nebo při chybě (catchError) nezjisteno uloží přes setState, jen pokud je widget stále mounted. Účinky: setState. Chyby a meze: Výjimka načítače se převede na nezjisteno. Volající: Flutter framework. Životnost: Jednou při vložení do stromu.

<a id="symbol-f715dc54253c6692"></a>
### `_IdAplikaceTileState.initState.@then:1`

**ID:** `SYMBOL-f715dc54253c6692` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:28–30`

```dart
(v)
```

Uloží načtenou identitu.

**Vstupy, výsledek, účinky a meze:** Vstupy: v: IdentitaAplikace. Výsledek: Žádný. Postup: Je-li mounted, setState(_identita = v). Účinky: setState. Chyby a meze: Žádné. Volající: Future.then v initState. Životnost: Jednou.

<a id="symbol-c8ea6e82b988f1cd"></a>
### `_IdAplikaceTileState.initState.@then:1.@setState:1`

**ID:** `SYMBOL-c8ea6e82b988f1cd` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:29–29`

```dart
()
```

Přiřadí _identita = v.

**Vstupy, výsledek, účinky a meze:** Vstupy: v. Výsledek: Přiřazená hodnota. Postup: Arrow přiřazení. Účinky: Změna stavu. Chyby a meze: Žádné. Volající: setState. Životnost: Jednou.

<a id="symbol-b690465cf3e8e4de"></a>
### `_IdAplikaceTileState.initState.@catchError:1`

**ID:** `SYMBOL-b690465cf3e8e4de` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:30–32`

```dart
(Object _)
```

Při chybě načítače ukáže „nevíme“.

**Vstupy, výsledek, účinky a meze:** Vstupy: Chyba (ignorována). Výsledek: Žádný. Postup: Je-li mounted, setState(_identita = IdentitaAplikace.nezjisteno). Účinky: setState. Chyby a meze: Chybu nezaznamená. Volající: Future.catchError v initState. Životnost: Nejvýš jednou.

<a id="symbol-7d9f6836adf266e2"></a>
### `_IdAplikaceTileState.initState.@catchError:1.@setState:1`

**ID:** `SYMBOL-7d9f6836adf266e2` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:31–31`

```dart
()
```

Přiřadí _identita = nezjisteno.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: Přiřazená hodnota. Postup: Arrow přiřazení. Účinky: Změna stavu. Chyby a meze: Žádné. Volající: setState. Životnost: Nejvýš jednou.

<a id="symbol-f779fb5450e9516f"></a>
### `_IdAplikaceTileState.build`

**ID:** `SYMBOL-f779fb5450e9516f` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:35–71`

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí řádek s ID a otiskem.

**Vstupy, výsledek, účinky a meze:** Vstupy: _identita, lokalizace run9IdAplikace*. Výsledek: ListTile (klíč settings_id_aplikace_tile, ikona otisku prstu, tři řádky textu). Postup: Dokud _identita je null, podtitul je „…“ (klíč settings_id_aplikace_nacitani, záměrně ne nekonečný indikátor). Pak tři řádky: „ID aplikace: {id}“, „Otisk podpisu (SHA-256): {otisk}“ ve tvaru `AA:BB:…` a nápověda; chybějící hodnota je text „nevíme (aplikace ho nezjistila)“. Klepnutí je povolené, jen když je známé aspoň ID nebo otisk. Účinky: Žádné při kreslení. Chyby a meze: Žádné vlastní. Volající: Flutter framework. Životnost: Při každém překreslení.

<a id="symbol-7e8a0fdf530cc419"></a>
### `_IdAplikaceTileState.build.@onTap:1`

**ID:** `SYMBOL-7e8a0fdf530cc419` · **Umístění:** `mobile/lib/presentation/pages/settings/id_aplikace_tile.dart:59–69`

```dart
() async
```

Zkopíruje ID a otisk do schránky.

**Vstupy, výsledek, účinky a meze:** Vstupy: id a otisk z build (u chybějící hodnoty text „nevíme…“). Výsledek: Žádný. Postup: Uloží ScaffoldMessenger a text zprávy, zapíše dva řádky „ID aplikace: …“ a „Otisk podpisu (SHA-256): …“ přes Clipboard.setData a ukáže SnackBar „ID aplikace a otisk zkopírovány“. Účinky: Zápis do systémové schránky, SnackBar. Chyby a meze: Je-li známá jen jedna hodnota, zkopíruje se u druhé text „nevíme…“. Chyba schránky se nezachytává. Volající: ListTile.onTap. Životnost: Při klepnutí.

## Testy (nespuštěno)

- [`scripts/tests/test_run9_app_id_varianta_d_2026_11_09.py`](../testy/skripty-id-aplikace-z-otisku-klice-a-brany-build-apk.md): chování skriptu se skutečným Gradlem (podle komentáře ve zdroji).
- [`mobile/test/presentation/settings/run9_id_aplikace_o_aplikaci_2026_11_09_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-f31f9ba8df189a5f): řádek v O aplikaci.
- [`scripts/tests/test_vr10_build_apk_majitel_id_try_finally_2026_11_10.py`](../testy/skripty-id-aplikace-z-otisku-klice-a-brany-build-apk.md): úklid `GB_MAJITEL_APP_ID` v `finally`.
- [`scripts/tests/test_bu_build_apk_appid_l10n_adresa_2026_10_29.py`](../testy/skripty-id-aplikace-z-otisku-klice-a-brany-build-apk.md), `mobile/test/core/u11_zkusebna_adresa_serveru_2026_10_17_test.dart` a `zkusebna/tests/test_zkusebni_apk_Z_B_2026_10_17.py`: textové kontroly Gradlu a wrapperu.
- `deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py` a `tools/export/tests/test_run9_app_id_t27_vychozi_id_autora_2026_11_09.py`. Strážce shody s mobilem v deploy testu popisuje [karta níže](#symbol-a031ff6669058fa5); od commitu `b10ef3b3d` do commitu `c7d5c65d0` se vždy přeskočil.

Žádný z nich B6 nespouštěl. Jejich výsledky z commitů nejsou důkazem chování konkrétního telefonu.

<a id="symbol-a031ff6669058fa5"></a>
### `test_stejna_definice_jako_mobil_2026_11_09`

**ID:** `SYMBOL-a031ff6669058fa5` · **Umístění:** `deploy/tests/test_run9_assetlinks_a_reset_hesla_2026_11_09.py:161–169`

```python
def test_stejna_definice_jako_mobil_2026_11_09():
```

Hlídá, že `deploy/glucobite.py` a mobilní pravidlo ID používají stejnou předponu a délku otisku.

**Vstupy, výsledek, účinky a meze:** Vstupy: soubor `mobile/android/gradle/gb-application-id.gradle` v repozitáři a konstanty `ID_PREDPONA` a `ID_HEX` z `deploy/glucobite.py`. Výsledek: Když soubor neexistuje (výřez repozitáře bez mobilu), test se přeskočí (`pytest.skip` s textem „mobil v tomto vyrezu repa neni“). Jinak v něm hledá texty `def gbIdPredpona = "<ID_PREDPONA>"` a `def gbIdDelkaOtisku = <ID_HEX>`. Účinky: Jen čtení souborů. Chyby a meze: Tento tvar platí od commitu `c7d5c65d0` (12. 11. 2026), na HEAD `069fd592f`. Předtím, včetně `c23642ff8`, test hledal smazaný `mobile/android/app/gb-application-id.gradle.kts` a syntaxi `val`. Od commitu `b10ef3b3d`, který Kotlin skript nahradil Groovy skriptem, se proto přeskočil vždy, i v úplném repozitáři, a změnu `ID_PREDPONA` nebo `ID_HEX` by nezachytil (FIND-D3-1014). Hodnoty se shodují: `app.glucobite.k` a 12 na obou místech. Test je mimo APK i otisky nasazení. Volající: pytest. Životnost: Jedno volání na běh sady. Nespuštěno.
