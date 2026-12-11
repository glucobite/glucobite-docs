# Pohlaví a těhotenství: úplná reference mobilních voleb

[Návod pro uživatele](../../uzivatel/profil-pohlavi-a-tehotenstvi.md) · [Technický tok](../../technika/profil-mobil-demografie.md) · [Profil a měření](../../uzivatel/profil-a-mereni.md)

Každá současná definice má individuální osmipolový výklad a úplný prototyp. Pole se počítají zvlášť; anonymní role se již počítají mezi definicemi. Jde o současné statické čtení bez aplikace, účtu nebo zařízení. Starší izolované důkazy se vztahují ke svým původním otiskům.

## SYMBOL-84f197f73da942f5

`nabidnoutTehotenstvi`

```dart
bool nabidnoutTehotenstvi(String? pohlavi)
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 31–31; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Určí, zda nabídnout těhotenství pro předaný kód pohlaví.

**Vstupy:** Nullable raw String pohlavi.

**Výstup:** Bool false pouze pro přesný male.

**Postup:** Vrátí pohlavi != male přesnou řetězcovou rovností.

**Vedlejší účinky:** Žádné vedlejší účinky.

**Chyby a meze:** Bez trim/lowercase; null a neznámý kód vrací true.

**Volající a návaznosti:** Widget build s normalizovaným p, helper payloadu s raw kódem.

**Čas a souběh:** Čistá synchronní podmínka, žádná evidence souhlasu.

## SYMBOL-916e40f30b7ef8b4

`tehotenstviKOdeslani`

```dart
String? tehotenstviKOdeslani(String? pohlavi, String? tehotenstvi)
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 34–35; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Zajistí pregnancy_status=null pro mužský profil z této mobilní cesty.

**Vstupy:** Nullable raw pohlaví a těhotenství.

**Výstup:** Původní těhotenství nebo null u male.

**Postup:** Zavolá nabidnoutTehotenstvi a při true vrátí původní tehotenstvi, jinak null.

**Vedlejší účinky:** Čistý výběr hodnoty payloadu.

**Chyby a meze:** Neověřuje whitelist a nemaže rodičovskou proměnnou.

**Volající a návaznosti:** _save pouze při _umiTehotenstvi.

**Čas a souběh:** Synchronní; neuděluje cycle souhlas.

## SYMBOL-97a28aff01c4be2c

`PohlaviTehotenstviPole`

```dart
class PohlaviTehotenstviPole extends StatelessWidget
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 37–147; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Soustředí nepovinné demografické volby a vysvětlení jejich účelu.

**Vstupy:** Dvě capability, dva nullable kódy, dva callbacky.

**Výstup:** StatelessWidget demografických voleb.

**Postup:** Bez obou capability vrací shrink. Jinak ukáže příslušné volby; těhotenství schová pro normalizované male.

**Vedlejší účinky:** Sám nečte ani neukládá profil.

**Chyby a meze:** Skryté pole staršího serveru není hodnota nula ani souhlas.

**Volající a návaznosti:** _ProfileViewState.build.

**Čas a souběh:** Rodič vlastní raw data, widget normalizuje jen zobrazení.

## SYMBOL-47dee6fc4e20ff52

`PohlaviTehotenstviPole.new`

```dart
const PohlaviTehotenstviPole({
    super.key,
    required this.ukazPohlavi,
    required this.ukazTehotenstvi,
    required this.pohlavi,
    required this.tehotenstvi,
    required this.onPohlavi,
    required this.onTehotenstvi,
  })
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 38–46; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Konstruuje demografickou část s výslovně předanými vstupy.

**Vstupy:** Key a šest required konfigurací včetně dvou nullable kódů.

**Výstup:** Konstantně konstruovatelný PohlaviTehotenstviPole.

**Postup:** Předá key předkovi a uloží dvě capability, dva kódy a dva callbacky.

**Vedlejší účinky:** Pouze uložení konfigurací.

**Chyby a meze:** Required nullable nemá automatickou default hodnotu ani validaci.

**Volající a návaznosti:** Profil a statické testové fixture.

**Čas a souběh:** Rebuild dostává aktuální rodičovské hodnoty, bez persistentní cache.

## SYMBOL-8a19be1ff1371169

`PohlaviTehotenstviPole.textPohlavi`

```dart
static String textPohlavi(AppLocalizations l10n, String? v)
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 55–67; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Přeloží kód pohlaví do srozumitelného popisku.

**Vstupy:** Lokalizace a nullable String v.

**Výstup:** Lokalizovaný popisek známé volby nebo Neuvedeno.

**Postup:** Switch female→Žena, male→Muž, other→Jiné, undisclosed→Nechci uvést, ostatní→Neuvedeno podle l10n.

**Vedlejší účinky:** Čisté mapování textu.

**Chyby a meze:** Neznámý raw kód nepřepisuje; undisclosed není null.

**Volající a návaznosti:** Položky dropdownu pohlaví.

**Čas a souběh:** Jazyk určuje l10n při volání.

## SYMBOL-89c36de560fd92ca

`PohlaviTehotenstviPole.textTehotenstvi`

```dart
static String textTehotenstvi(AppLocalizations l10n, String? v)
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 69–79; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Přeloží kód těhotenství bez domýšlení chybějící hodnoty.

**Vstupy:** Lokalizace a nullable String těhotenství.

**Výstup:** Lokalizovaný popisek nebo Neuvedeno.

**Postup:** Switch pregnant→Ano, těhotenství právě probíhá; not_pregnant→Ne; undisclosed→Nechci uvést; ostatní→Neuvedeno podle l10n.

**Vedlejší účinky:** Pouze textové mapování.

**Chyby a meze:** Neodhaduje zdravotní stav ani čas od posledního těhotenství.

**Volající a návaznosti:** Položky dropdownu těhotenství.

**Čas a souběh:** Synchronní, bez domýšlení chybějící hodnoty.

## SYMBOL-36a1fe084ff07b68

`PohlaviTehotenstviPole.build`

```dart
Widget build(BuildContext context)
```

Zdroj `mobile/lib/presentation/pages/profile/pohlavi_tehotenstvi.dart`, deklarace 82–146; SHA-256 `0399633898ee8a11abf4aa906b23442d5f46667f9a2a5514c0346d1f79a8a7d1`.

**Účel:** Vykreslí známé i neznámé demografické hodnoty pro podporovaný server.

**Vstupy:** Context/l10n, capability a raw rodičovské kódy.

**Výstup:** Shrink nebo Column s jedním či dvěma dropdowny.

**Postup:** Ověří capability a l10n, whitelistem převede zobrazované p/t na známé nebo null. Ukáže pohlaví podle capability, těhotenství podle capability a nabidnoutTehotenstvi(p). Nabídky začínají null Neuvedeno, následuje vysvětlení výzkumného účelu.

**Vedlejší účinky:** Render a delegace událostí callbackům.

**Chyby a meze:** Neznámý kód normalizuje pouze pro initialValue; bez editace může rodič poslat neznámý String a server jej odmítne.

**Volající a návaznosti:** Flutter pro PohlaviTehotenstviPole.

**Čas a souběh:** SDK přebírá změněné initialValue; bez callbacku nenormalizuje raw rodiče. Bez I/O.

## Pole a konstanty

### FIELD-88e35075f1be03d7

```dart
/// F9-S druhá vlna (majitel 25. 10. 2026) — volitelné „Pohlaví" a
/// „Těhotenství" v profilu.
///
/// ⭐ Slouží JEN k darování dat pro výzkum (jádro balíčku nese pohlaví,
/// kategorie `cycle` těhotenství). ⛔ Na výpočet dávky, vstupy ani alarmy
/// nemá žádný vliv — hodnoty se jen uloží do profilu na serveru; kalkulačka
/// je nečte.
/// Starší server pole nezná (klíč v odpovědi profilu chybí) ⇒ widget se
/// ⛔ neukáže (DK11: nic se nenabízí, co server neuloží).

/// Hodnoty `sex` na serveru. `null` = neuvedeno.
const List<String> kProfilPohlavi = <String>[
  'female',
  'male',
  'other',
  'undisclosed',
];
```

**Účel:** Známé hodnoty pohlaví.

**Vstupy:** Typ `List<String>`; inicializace/předání: Const female, male, other, undisclosed.

**Výstup:** Hodnota pole kProfilPohlavi typu `List<String>`.

**Postup:** Const female, male, other, undisclosed.

**Vedlejší účinky:** Změna: Top-level const initializer.

**Chyby a meze:** Neuvedeno null není další String v tomto seznamu.

**Volající a návaznosti:** Čtení: Display whitelist a položky dropdownu.

**Čas a souběh:** Neměnný seznam, bez dat pacienta.

### FIELD-3fdbb9db668a54cf

```dart
/// Hodnoty `pregnancy_status` na serveru. `null` = neuvedeno.
const List<String> kProfilTehotenstvi = <String>[
  'pregnant',
  'not_pregnant',
  'undisclosed',
];
```

**Účel:** Známé hodnoty těhotenství.

**Vstupy:** Typ `List<String>`; inicializace/předání: Const pregnant, not_pregnant, undisclosed.

**Výstup:** Hodnota pole kProfilTehotenstvi typu `List<String>`.

**Postup:** Const pregnant, not_pregnant, undisclosed.

**Vedlejší účinky:** Změna: Top-level const initializer.

**Chyby a meze:** Neobsahuje menstruaci, žádné odvozování cyklu.

**Volající a návaznosti:** Čtení: Display whitelist a nabídka těhotenství.

**Čas a souběh:** Neměnný seznam tohoto UI.

### FIELD-f677bd1c55f0c209

```dart
final bool ukazPohlavi;
```

**Účel:** Viditelnost nabídky pohlaví.

**Vstupy:** Typ bool; inicializace/předání: Required argument, bez default.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.ukazPohlavi typu bool.

**Postup:** Required argument, bez default.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new od rodiče.

**Chyby a meze:** Hodnota vyjadřuje capability, nikoli vyplněné pohlaví.

**Volající a návaznosti:** Čtení: Early shrink a podmínka prvního dropdownu.

**Čas a souběh:** Finální konfigurace, rodič řídí další rebuild.

### FIELD-ddf0fd5179a002ac

```dart
final bool ukazTehotenstvi;
```

**Účel:** Podpora nabídky těhotenství.

**Vstupy:** Typ bool; inicializace/předání: Required argument, bez default.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.ukazTehotenstvi typu bool.

**Postup:** Required argument, bez default.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new.

**Chyby a meze:** True nepřeváží skrytí u male ani nenahrazuje souhlas.

**Volající a návaznosti:** Čtení: Early shrink a kombinace s nabidnoutTehotenstvi.

**Čas a souběh:** Snímek capability rodiče.

### FIELD-5b09d275e548bc1b

```dart
final String? pohlavi;
```

**Účel:** Předaný raw kód pohlaví.

**Vstupy:** Typ String?; inicializace/předání: Required nullable argument, nikoli nepovinné null.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.pohlavi typu String?.

**Postup:** Required nullable argument, nikoli nepovinné null.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new.

**Chyby a meze:** Neznámá hodnota pro initialValue null nemění sama rodiče.

**Volající a návaznosti:** Čtení: Whitelist zobrazení a výběr těhotenství přes normalizované p.

**Čas a souběh:** Finální reference řetězce jedné konfigurace.

### FIELD-d97e2b103cfcec0d

```dart
final String? tehotenstvi;
```

**Účel:** Předaný raw kód těhotenství.

**Vstupy:** Typ String?; inicializace/předání: Required nullable argument.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.tehotenstvi typu String?.

**Postup:** Required nullable argument.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new.

**Chyby a meze:** Display null nesmaže původní neznámý String v rodiči.

**Volající a návaznosti:** Čtení: Whitelist na známé t a initialValue dropdownu.

**Čas a souběh:** Finální konfigurace; u male může být skrytá.

### FIELD-ad0f45cc6eaeb326

```dart
final ValueChanged<String?> onPohlavi;
```

**Účel:** Akce změny pohlaví.

**Vstupy:** Typ `ValueChanged<String?>`; inicializace/předání: Required callback včetně možnosti null.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.onPohlavi typu `ValueChanged<String?>`.

**Postup:** Required callback včetně možnosti null.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new.

**Chyby a meze:** Nevykonává se jen normalizací display neznámého kódu.

**Volající a návaznosti:** Čtení: onChanged prvního DropdownButtonFormField.

**Čas a souběh:** Událost teprve mění rodičovský State.

### FIELD-23cdae120e10db7c

```dart
final ValueChanged<String?> onTehotenstvi;
```

**Účel:** Akce změny těhotenství.

**Vstupy:** Typ `ValueChanged<String?>`; inicializace/předání: Required nullable-value callback.

**Výstup:** Hodnota pole PohlaviTehotenstviPole.onTehotenstvi typu `ValueChanged<String?>`.

**Postup:** Required nullable-value callback.

**Vedlejší účinky:** Změna: PohlaviTehotenstviPole.new.

**Chyby a meze:** Není grant data_donation_cycle ani přímý PUT.

**Volající a návaznosti:** Čtení: onChanged druhého dropdownu.

**Čas a souběh:** Synchronní událost rozepsané volby, save později.

