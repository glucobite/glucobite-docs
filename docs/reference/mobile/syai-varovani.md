# Syai varování — úplná reference

[Reference](../README.md) · [Technický průchod](../../technika/syai-varovani.md) · [Syai fronta](syai-fronta-a-prenos.md)

Platnost: úplné statické čtení všech 201 řádků `mobile/lib/core/services/syai/syai_varovani.dart` na HEAD `23c6a581f6d11beedd30a82e6788bb46e18bf1e3`, SHA-256 `745b89a14b2fc5e998a239c22801463674d458453cdfeffc9f32d0bea5357c61`. Nebyl spuštěn Flutter, import, analyzátor/AST/parser, test, databáze, HTTP, build ani zařízení. Soubor je bajtově shodný také v revizi `e79978bc`, ze které bylo sestaveno APK **1.41.0+55**. Poslední projektové doklady hlásí backend **1.52.0** se schématem 0107 od 30. října 2026 ve 20:35, dohled **1.17.11** od 20:36 a majitelem hlášenou instalaci APK **1.41.0+55** ve 20:40. Při dřívější hlášené kontrole APK 1.39.0+53 bylo Syai nezapnuté a pozdější hlášení průchod varovnou cestou nedokládají. [Evidence vydání](../../zmeny/vydani.md) vymezuje platnost těchto samostatných událostí. Tato reference vlastní 16 semantic symbolů: 14 pojmenovaných deklarací a dva vnořené callbacky.

Varování nikdy nezablokuje převzatou hodnotu. Popisované kontroly jsou heuristiky nad metadaty fronty; nejsou autentizací broadcastu, senzoru ani klinickou validací glykémie.

<a id="symbol-889ae93e24b0dcce"></a>
## `SyaiDuvodVarovani`

```dart
enum SyaiDuvodVarovani
```

Čtyři možné důvody: cizí odesílatel, chybějící nebo neviditelná aplikace Syai, jiný podpis a nevěrohodně hustý rytmus. Jde o množinu; jedna dávka může přidat více důvodů.

<a id="symbol-fdfecc3bbf349b6b"></a>
## `SyaiVysledekOvereni`

```dart
class SyaiVysledekOvereni
```

Neměnný výsledek heuristiky: množina důvodů a volitelný otisk určený k uložení při důvěře při prvním použití.

<a id="symbol-efd0224df99a98b6"></a>
## `SyaiVysledekOvereni.new`

```dart
const SyaiVysledekOvereni({required Set<SyaiDuvodVarovani> duvody, String? otiskKUlozeni})
```

Převezme množinu i otisk bez kopie a bez validace. Volající může předat měnitelný `Set`; konstruktor jej hluboce nezmrazí.

<a id="symbol-00d04ca1c1d81ef2"></a>
## `SyaiVysledekOvereni.varovani`

```dart
bool get varovani
```

Vrací `true`, pokud množina důvodů není prázdná. Závažnost ani počet důvodů nerozlišuje.

<a id="symbol-defadcd78b829a07"></a>
## `SyaiVysledekOvereni.stav`

```dart
String get stav
```

Převádí boolean varování na stabilní hodnotu preferences `varovani` nebo `ok`.

<a id="symbol-e30f2bee80a439bc"></a>
## `normalizujOtisk`

```dart
String normalizujOtisk(String? otisk)
```

`null` mění na prázdný řetězec. Jinak rozdělí více podpisů čárkou, v každé části odstraní mezery, další whitespace a dvojtečky, převede ji na malá písmena, zahodí prázdné části a znovu spojí čárkou.

Neověřuje hex znaky, délku ani počet certifikátů a pořadí částí nemění. Dvě stejné množiny signerů v jiném pořadí proto nemusí být shodné.

<a id="symbol-34e5ef954dc15da1"></a>
## `normalizujOtisk.@map:1`

```dart
(d)
```

Normalizuje jednu čárkou oddělenou část: odstraní `RegExp(r'[\s:]')` a převede text na malá písmena.

<a id="symbol-230795c02988d946"></a>
## `normalizujOtisk.@where:1`

```dart
(d)
```

Ponechá jen neprázdné normalizované části před závěrečným spojením.

<a id="symbol-d3074999dcb23578"></a>
## `vyhodnotOvereni`

```dart
SyaiVysledekOvereni vyhodnotOvereni({
  required List<SyaiPolozka> polozky,
  required String? ocekavanyOtisk,
  String otiskZKonfigurace = SyaiKlice.otiskZKonfigurace,
  Iterable<int> nedavneDatumyMs = const <int>[],
})
```

Prázdná dávka vrátí stav bez důvodů a bez otisku k uložení. Neprázdná dávka vyhodnocuje každou položku:

- známý neprázdný `odesilatel` odlišný přesně od `com.syai.tag` přidá `ciziOdesilatel`; neznámý odesílatel sám nevaruje;
- prázdný nebo chybějící podpis přidá `appkaSyaiChybi` a pro danou položku dál podpis neporovnává;
- neprázdný buildový otisk má přednost před uloženým otiskem;
- není-li očekávání ani v buildu ani v preferences, první neprázdný podpis se stane očekáváním i `otiskKUlozeni`;
- další odlišný podpis v téže dávce přidá `jinyPodpis`;
- hustý rytmus přidá `neverohodnyRytmus`.

Výsledek jen popisuje stav. Nic neukládá a žádnou položku neodstraňuje.

**Upřesnění TOFU:** `otiskKUlozeni` může být neprázdný i současně s důvody varování. První neprázdný podpis se při prázdném očekávání vybere pro TOFU i tehdy, když má tatáž položka cizího odesílatele nebo jiná položka dávky přidala důvod. Varování samo pozdějšímu uložení tohoto otisku nebrání.

<a id="symbol-212b8018a26c5c66"></a>
## `_neverohodnyRytmus`

```dart
bool _neverohodnyRytmus(Set<int> datumyMs)
```

Seřadí různé časové body a hledá libovolné tři po sobě jdoucí body, jejichž první a třetí jsou od sebe přísně méně než čtyři minuty. Přesně čtyři minuty nevarují. Vstupní `Set` odstraňuje přesné duplicity; nové položky dávky jsou před voláním zaokrouhleny dolů na celou sekundu, `nedavneDatumyMs` se přidávají tak, jak je předal caller.

<a id="symbol-a9d95735004765f7"></a>
## `maOdejitNotifikaceVarovani`

```dart
bool maOdejitNotifikaceVarovani({
  required String? predchoziStav,
  required String novyStav,
  required int? posledniNotifikaceMs,
  required DateTime ted,
})
```

Vrací `true` jen při přechodu z jiného nebo neznámého stavu do `varovani` a současně bez předchozího času nebo nejméně 24 hodin po něm. Trvající varování, nový stav `ok`, mladší interval i čas notifikace v budoucnosti vracejí `false`.

**Upřesnění throttlingu:** trvající uložené `varovani` vrací `false` bez ohledu na uplynulý čas. Podmínka 24 hodin se uplatní až na novém přechodu do varování po mezilehlém jiném stavu; nejde o periodický retry po 24 hodinách.

<a id="symbol-7a3a0963877b3faa"></a>
## `SyaiVarovaniStav`

```dart
class SyaiVarovaniStav
```

Statická hranice mezi čistou heuristikou a SharedPreferences. Čte viditelný stav a ukládá očekávaný otisk, stav a čas throttlingu.

<a id="symbol-649ef006ccabf08b"></a>
## `SyaiVarovaniStav._`

```dart
SyaiVarovaniStav._()
```

Soukromý konstruktor brání vytváření instancí statické služby.

<a id="symbol-88aa3ffb098703b1"></a>
## `SyaiVarovaniStav.stav`

```dart
static String? stav(SharedPreferences prefs)
```

Vrátí uložený text stavu. Neznámou hodnotu nevaliduje; pouze přesné `varovani` rozsvítí další helper.

<a id="symbol-2f7adea6335299e7"></a>
## `SyaiVarovaniStav.svitiVarovani`

```dart
static bool svitiVarovani(SharedPreferences prefs)
```

Varování je viditelné jen při `syai_enabled=true` a přesném uloženém stavu `varovani`. Vypnutí Syai stav nemaže, ale tento helper jej skryje. Nehodnotí stáří ani současnou dostupnost měření.

**Upřesnění stáří:** vypnutí uložený stav nemaže. Po opětovném zapnutí proto může staré `varovani` znovu svítit, dokud jej nepřepíše vyhodnocení nové neprázdné dávky; při `syai.nove.isEmpty` background helper stav vůbec nevolá.

<a id="symbol-252ad4a8173f6622"></a>
## `SyaiVarovaniStav.uloz`

```dart
static Future<bool> uloz({
  required SharedPreferences prefs,
  required SyaiVysledekOvereni vysledek,
  required DateTime ted,
})
```

Postupně uloží případný TOFU otisk, přečte předchozí stav, rozhodne o notifikaci, při změně zapíše nový stav a při rozhodnutí `true` ihned uloží čas notifikace. Teprve potom vrátí `true` calleru, který skutečně pošle oznámení.

Zápisy nejsou jedna transakce. Výjimku helper nezachytí; background caller ji převádí na log. Proto může zůstat částečně aktualizovaný stav. Čas throttlingu je uložen před skutečným odesláním notifikace, takže následné selhání notifikačního API už může další pokus na 24 hodin potlačit.

**Upřesnění zápisů a notifikace:** návratové booleany `setString`/`setInt` se nekontrolují, takže `false` bez výjimky další kroky nezastaví. Stav `varovani` i čas se zapisují před notifikačním API. Pokud pak odeslání selže, trvající stav zabrání retry i po 24 hodinách; nový pokus vyžaduje mezilehlý jiný stav a pak ještě splnění časové brány.

