# Nový krevní tlak — formulář a místní uložení

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/profil-a-mereni.md) · [Technické souvislosti](../../technika/profil-a-mereni.md)

Úplný zdrojový výklad uvedených modulů k 9. říjnu 2026. [54 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-tlak-mobil) vykonalo původní validátor, zařazení, mapování barvy/názvu, save a dispose. Skutečný Flutter, lokalizace, DAO/SQL, telefon a síť jsou nahrazeny nebo nejsou spuštěné.

## `mobile/lib/presentation/pages/blood_pressure/blood_pressure_entry_page.dart` — celý modul

<a id="symbol-b49d4bf2e9878fb8"></a>

### `chybaMereniTlaku`

Identita `SYMBOL-b49d4bf2e9878fb8`.

```dart
/// Chyba měření tlaku (text pro uživatele), nebo `null`, když projde i serverem.
/// Puls a poznámka jsou nepovinné; nečíselný puls ⛔ už NEznamená tiše „bez
/// pulsu", ale chybu.
String? chybaMereniTlaku({
  required AppLocalizations l10n,
  required String systolicky,
  required String diastolicky,
  String puls = '',
  String poznamka = '',
})
```

Ověří texty nového měření v pevném pořadí: povinná celočíselná dvojice, systolický 80–250, diastolický 40–150, sys>dia, nepovinný puls 30–220 a oříznutá poznámka nejvýše 500 UTF-16 jednotek.

**Účinky, chyby a čas:** Vrací první lokalizovanou chybu, jinak null. Prázdný puls je nepovinný, nečíselný puls už není tiše vynechán. Rozsahy odpovídají serveru, ale tento helper neověřuje HTTP, souhlas, datum nebo skutečný přístroj.

**Návaznosti a ověření:** Původní funkce vykonána pro prázdné hodnoty, formát, meze, pořadí chyb a Unicode délku. Textové lokalizace v testu nahrazeny značkami.

<a id="symbol-bd806dcf2b51f6ee"></a>

### `BloodPressureEntryPage`

Identita `SYMBOL-bd806dcf2b51f6ee`.

```dart
class BloodPressureEntryPage
```

Stavová stránka pro nové ručně zadané měření tlaku.

**Účinky, chyby a čas:** Záznam ukládá nejprve místně; na úspěch síťové synchronizace nečeká.

**Návaznosti a ověření:** Vstupní cesta + → Tlak, opravy existujících měření řeší Deník.

<a id="symbol-d3cb746db462e2d8"></a>

### `BloodPressureEntryPage.new`

Identita `SYMBOL-d3cb746db462e2d8`.

```dart
const BloodPressureEntryPage({super.key})
```

Vytvoří widget s volitelným klíčem.

**Účinky, chyby a čas:** Sama neotevírá připojení a nevytváří databázový záznam.

**Návaznosti a ověření:** State vytvoří createState.

<a id="symbol-4ba943ab5a9cf5b6"></a>

### `BloodPressureEntryPage.createState`

Identita `SYMBOL-4ba943ab5a9cf5b6`.

```dart
@override
  State<BloodPressureEntryPage> createState()
```

Vytvoří _BPEntryState s prázdnými poli, současným časem a jedním UUID na dobu života formuláře.

**Účinky, chyby a čas:** Nový formulář má jinou identitu než předchozí.

**Návaznosti a ověření:** Stabilní klíč a synchronní latch spolu chrání opakované ukládání téže otevřené stránky.

<a id="symbol-45dc6b04d3ba735b"></a>

### `_BPEntryState`

Identita `SYMBOL-45dc6b04d3ba735b`.

```dart
class _BPEntryState
```

Drží systolický/diastolický tlak, puls, poznámku, čas měření, stabilní klíč a příznak ukládání.

**Účinky, chyby a čas:** Výchozí čas je DateTime.now. Neuchovává údaje napříč znovuotevřením stránky mimo místní uložení.

**Návaznosti a ověření:** Vybrané původní metody jsou ověřeny s výslovnými nosiči; ne celý Flutter widget.

<a id="symbol-dbee422cf55be788"></a>

### `_BPEntryState._classification`

Identita `SYMBOL-dbee422cf55be788`.

```dart
String get _classification
```

Nejprve ověří jen dvojici tlaků pomocí chybaMereniTlaku. Neplatnou dvojici vrátí jako prázdnou kategorii, pak použije větve 140/90, 130/80, systolický 120 a normal.

**Účinky, chyby a čas:** Používá logické nebo u obou vyšších kategorií. Puls a poznámku do tohoto předběžného ověření nepředává, takže barevný odznak může být přítomen i při neplatném pulsu.

**Návaznosti a ověření:** Osm platných dvojic má shodný výsledek jako původní server; další případy ověřily skrytí neplatného tlaku.

<a id="symbol-5c51aff7e9d2fc22"></a>

### `_BPEntryState._classColor`

Identita `SYMBOL-5c51aff7e9d2fc22`.

```dart
Color get _classColor
```

Převede aktuální kategorii na green/amber/orange/red, neznámou na grey.

**Účinky, chyby a čas:** Barva není samostatná diagnóza; build ji používá s textovým označením.

**Návaznosti a ověření:** Původní getter ověřen s nosiči Color, bez kontroly skutečného kontrastu na zařízení.

<a id="symbol-b586f5cf2f1bad1f"></a>

### `_BPEntryState._classLabel`

Identita `SYMBOL-b586f5cf2f1bad1f`.

```dart
String _classLabel(AppLocalizations l10n)
```

Vybere lokalizovaný název normal/elevated/hypertension1/hypertension2, jinak prázdný řetězec.

**Účinky, chyby a čas:** Pravidlo zařazení znovu používá _classification. Samotné překladové soubory nejsou v této náhradní zkoušce vykonány.

**Návaznosti a ověření:** Text doprovází barvu; odborná interpretace je v kartě klasifikace tlaku.

<a id="symbol-5780f4219665e760"></a>

### `_BPEntryState._save`

Identita `SYMBOL-5780f4219665e760`.

```dart
Future<void> _save()
```

Při již probíhajícím uložení skončí. Jinak ověří všechna pole, převede oříznuté texty a ještě před prvním await nastaví _saving=true.

**Účinky, chyby a čas:** Zapíše místní řádek s aktuálním účtem, časem, čísly, volitelnými null hodnotami a stabilním UUID. Selhání insertu při mounted uvolní latch a ukáže chybu; další pokus používá stejný klíč. Úspěch spustí sync bez čekání a při mounted ukáže místní potvrzení a zavře stránku.

**Návaznosti a ověření:** Kontrolovaný Completer doložil jen jeden insert při druhém stisku, zachování klíče po chybě, oříznutí, null i neprovedení navigace po unmount. Skutečná databáze, HTTP a případná chyba získání DAO mimo try nejsou tímto ověřeny.

<a id="symbol-a3d580007c4a7e31"></a>

### `_BPEntryState._save.@setState:1`

Identita `SYMBOL-a3d580007c4a7e31`.

```dart
()
```

Nastaví latch ukládání ještě před await databáze.

**Účinky, chyby a čas:** Zabrání druhému současnému vložení v téže otevřené stránce.

**Návaznosti a ověření:** Callback patří _BPEntryState._save. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-4fa36da5e61fda20"></a>

### `_BPEntryState._save.@setState:2`

Identita `SYMBOL-4fa36da5e61fda20`.

```dart
()
```

Po chybě insertu vrátí _saving=false.

**Účinky, chyby a čas:** Provádí se jen za mounted a zachovává původní UUID.

**Návaznosti a ověření:** Callback patří _BPEntryState._save. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-bcfac6a5e52b3af6"></a>

### `_BPEntryState._save.@then:1`

Identita `SYMBOL-bcfac6a5e52b3af6`.

```dart
(_)
```

Spotřebuje dokončení nebo chybu synchronizace bez další akce.

**Účinky, chyby a čas:** Místní potvrzení není potvrzením přijetí serverem.

**Návaznosti a ověření:** Callback patří _BPEntryState._save. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-14a251085017adc7"></a>

### `_BPEntryState._save.@onError:1`

Identita `SYMBOL-14a251085017adc7`.

```dart
(e)
```

Spotřebuje dokončení nebo chybu synchronizace bez další akce.

**Účinky, chyby a čas:** Místní potvrzení není potvrzením přijetí serverem.

**Návaznosti a ověření:** Callback patří _BPEntryState._save. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-d6e5475250bb3956"></a>

### `_BPEntryState.dispose`

Identita `SYMBOL-d6e5475250bb3956`.

```dart
@override
  void dispose()
```

Uvolní všechny čtyři textové ovladače a rodičovský stav.

**Účinky, chyby a čas:** Neodvolává již dokončený místní bod.

**Návaznosti a ověření:** Izolovaně ověřeno uvolnění všech čtyř nosičů.

<a id="symbol-d1b64da390cc2d18"></a>

### `_BPEntryState.build`

Identita `SYMBOL-d1b64da390cc2d18`.

```dart
@override
  Widget build(BuildContext context)
```

Sestaví lokalizovaný scrollovatelný formulář dvojice tlaku, pulsu, odznaku, data/času, poznámky, referenčního textu a uložení.

**Účinky, chyby a čas:** Odznak se ukazuje pouze při platné dvojici, mění se s textem tlaku. Picker povolí dny od nyní−30 dní do dneška; po zrušení data nebo času se čas nemění. Uložení je při latch vypnuté.

**Návaznosti a ověření:** Číselná klávesnice sama není validace; rozhoduje helper při _save. Celý widget, picker, překlady a přístupnost neprovedeny.

<a id="symbol-17a7c4b443e157d9"></a>

### `_BPEntryState.build.@onChanged:1`

Identita `SYMBOL-17a7c4b443e157d9`.

```dart
(_)
```

Po změně systolického textu vyvolá překreslení kategorie.

**Účinky, chyby a čas:** Vnitřní setState nemění další datové pole; hodnotu již drží controller.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-47173b866154da0a"></a>

### `_BPEntryState.build.@onChanged:1.@setState:1`

Identita `SYMBOL-47173b866154da0a`.

```dart
()
```

Po změně systolického textu vyvolá překreslení kategorie.

**Účinky, chyby a čas:** Vnitřní setState nemění další datové pole; hodnotu již drží controller.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-f711e1686ea1d8fc"></a>

### `_BPEntryState.build.@onChanged:2`

Identita `SYMBOL-f711e1686ea1d8fc`.

```dart
(_)
```

Po změně diastolického textu vyvolá překreslení kategorie.

**Účinky, chyby a čas:** Puls a poznámka tuto cestu odznaku nemění.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-6e23d40fc9cd9211"></a>

### `_BPEntryState.build.@onChanged:2.@setState:1`

Identita `SYMBOL-6e23d40fc9cd9211`.

```dart
()
```

Po změně diastolického textu vyvolá překreslení kategorie.

**Účinky, chyby a čas:** Puls a poznámka tuto cestu odznaku nemění.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="symbol-72b549ac756e6725"></a>

### `_BPEntryState.build.@onTap:1`

Identita `SYMBOL-72b549ac756e6725`.

```dart
()
```

Otevře datový a následně časový picker pro měření.

**Účinky, chyby a čas:** Po datu ověří context.mounted, po čase mounted stavu; zrušení kterékoli volby nic nemění.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.

<a id="ui-377e58e771778146"></a>

**Místo otevření (výběr data)** `UI-377e58e771778146` · `showDatePicker` · `mobile/lib/presentation/pages/blood_pressure/blood_pressure_entry_page.dart:270`: klepnutí na řádek data a času ve formuláři tlaku otevře kalendář posledních 30 dnů předvyplněný dosavadním časem měření. Zvolené datum vede na výběr času; zrušení kalendáře nebo zánik kontextu nic nezmění.

<a id="ui-d1156b0cfeb8f5cc"></a>

**Místo otevření (výběr času)** `UI-d1156b0cfeb8f5cc` · `showTimePicker` · `mobile/lib/presentation/pages/blood_pressure/blood_pressure_entry_page.dart:277`: po zvoleném dni otevře výběr hodiny a minuty předvyplněný dosavadním časem. Potvrzení složí nový čas měření ze dne a minuty a překreslí formulář; zrušení ponechá původní čas. Nic se tím ještě neukládá.

<a id="symbol-f3ad0c747e62b151"></a>

### `_BPEntryState.build.@onTap:1.@setState:1`

Identita `SYMBOL-f3ad0c747e62b151`.

```dart
()
```

Sestaví lokální DateTime z vybraného dne a času.

**Účinky, chyby a čas:** Neposílá serveru nový záznam; následný save uloží tento čas místně.

**Návaznosti a ověření:** Callback patří _BPEntryState.build. Testy vykonaly přímo save včetně jeho vnitřních callbacks; picker a build zůstávají statickou četbou.
