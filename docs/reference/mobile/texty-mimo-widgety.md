# Mobil: překlady pro texty mimo widgety a pro notifikace

[Reference](../README.md) · [Nastavení aplikace a jazyk](app-settings-notifier.md) · [Testy textů z ARB](../testy/mobil-zasady-ze-serveru-texty-arb-kontrast-pera-a-syai.md)

Commit `8f1f03814` (17. 11. 2026) přidal do souborů ARB 72 textů v češtině, angličtině a slovenštině. 66 z nich dřív bylo v kódu jen česky (mimo jiné hlášky jídla a korekce, LibreLinkUp a připomínek senzoru, jehel a inzulinu); 6 jsou nové texty dialogu zásad ochrany osobních údajů, který týž commit přidal. Česká podoba zůstala podle testu beze změny. Texty v cubitech, službách a notifikacích nemají `BuildContext`, a proto překlady berou z pomocného souboru `l10n_bez_kontextu.dart`. Notifikace mohou vznikat i v isolátu na pozadí, kde jazyk aplikace není k dispozici; tam se použije zrcadlo jazyka v SharedPreferences, jinak čeština.

**Platnost:** Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 tento kód nemá.

Stránka popisuje 5 definic. Zdroje byly přečteny celé na HEAD `828e9871a` přes git bez importu, parseru a spuštění. **Žádný popsaný kód ani test se při dokumentování nevykonal** (`NOT_EXECUTED`); rozsahy řádků určilo ruční čtení.

## Soubor `mobile/lib/core/utils/l10n_bez_kontextu.dart`

Soubor má 50 řádků (SHA-256 obsahu v LF `7ade09041c4ea12ac902d518c9ff9d723f690282d7778572d02119ad16c73ff7`) a přidal ho commit `8f1f03814` (17. 11. 2026). Soubor má ještě soukromou konstantu `_podporovane` (`cs`, `en`, `sk`). Česká podoba textů zůstala podle komentáře beze změny; přibyly anglické a slovenské překlady.

**Platnost:** Kód repozitáře od `8f1f03814` (17. 11. 2026). Obsahuje ho APK 1.47.0+63, které projekt sestavil 17. 11. 2026 z revize `527494428`; u majitele bylo nainstalované po nasazení backendu 1.56.0 (instalace nahlášena 19. 11. 2026). APK 1.46.2+62 (`7b0b6e029`) nainstalované 17. 11. 2026 tento kód nemá.

<a id="symbol-a076008f071e49c4"></a>
### `kZrcadloJazykaKlic`

**ID:** `SYMBOL-a076008f071e49c4` · **Druh:** konstanta · **Zdroj:** `mobile/lib/core/utils/l10n_bez_kontextu.dart:20–20`

```dart
const String kZrcadloJazykaKlic = 'supply_lang';
```

**Účel:** Klíč zrcadla jazyka aplikace v běžných SharedPreferences.

**Vstupy:** Bez vstupu.

**Výstup:** Řetězec `'supply_lang'`, stejný jako `SupplyMonitorService.kLangKey`.

**Postup:** Konstanta.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Shodu se `SupplyMonitorService.kLangKey` hlídá test; při změně jedné strany by se rozešly.

**Volající a návaznosti:** `l10nProNotifikace`; test l10n.

**Čas a souběh:** Konstanta při překladu.

<a id="symbol-7d9508820cf28149"></a>
### `_pro`

**ID:** `SYMBOL-7d9508820cf28149` · **Druh:** funkce · **Zdroj:** `mobile/lib/core/utils/l10n_bez_kontextu.dart:22–24`

```dart
AppLocalizations _pro(String? jazyk) => lookupAppLocalizations(Locale(...))
```

**Účel:** Vrátí překlady pro zadaný jazyk, nepodporovaný jazyk nahradí češtinou.

**Vstupy:** `jazyk: String?`.

**Výstup:** `AppLocalizations`.

**Postup:** `lookupAppLocalizations(Locale(...))` pro `cs`, `en` nebo `sk`, jinak `cs`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Žádné.

**Volající a návaznosti:** `l10nBezKontextu`, `l10nProNotifikace`.

**Čas a souběh:** Synchronní.

<a id="symbol-d93d4d30c946210e"></a>
### `_jazykAplikace`

**ID:** `SYMBOL-d93d4d30c946210e` · **Druh:** funkce · **Zdroj:** `mobile/lib/core/utils/l10n_bez_kontextu.dart:26–34`

```dart
String? _jazykAplikace() {
```

**Účel:** Zjistí jazyk aplikace v hlavním isolátu.

**Vstupy:** Bez parametrů; GetIt.

**Výstup:** Kód jazyka z `AppSettingsNotifier.locale.languageCode`, nebo `null`.

**Postup:** Když je `AppSettingsNotifier` registrovaný v GetIt, vrátí jeho jazyk; jinak `null`. Výjimku spolkne.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Mimo hlavní isolát (například v isolátu na pozadí) GetIt registraci nemá a funkce vrátí `null`.

**Volající a návaznosti:** Obě veřejné funkce.

**Čas a souběh:** Synchronní.

<a id="symbol-16274b76eff96873"></a>
### `l10nBezKontextu`

**ID:** `SYMBOL-16274b76eff96873` · **Druh:** funkce · **Zdroj:** `mobile/lib/core/utils/l10n_bez_kontextu.dart:37–37`

```dart
AppLocalizations l10nBezKontextu() => _pro(_jazykAplikace());
```

**Účel:** Překlady pro texty mimo widgety (cubity, služby), kde není `BuildContext`.

**Vstupy:** Bez parametrů.

**Výstup:** `AppLocalizations` jazyka aplikace, jinak češtiny.

**Postup:** `_pro(_jazykAplikace())`.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nikdy nevyhazuje; bez registrace vrátí češtinu.

**Volající a návaznosti:** Mimo jiné `LibreLinkUpService` (hlášky výběru pacienta), `localized_number.dart` (`neplatneCisloHlaska`), `BolusCalculatorCubit` (hlášky korekce), `SettingsCubit` a `WizardCubit` (hlášky LibreLinkUp).

**Čas a souběh:** Synchronní; jazyk se čte při každém volání.

<a id="symbol-4d2ee0354b6bfe52"></a>
### `l10nProNotifikace`

**ID:** `SYMBOL-4d2ee0354b6bfe52` · **Druh:** funkce · **Zdroj:** `mobile/lib/core/utils/l10n_bez_kontextu.dart:41–50`

```dart
Future<AppLocalizations> l10nProNotifikace({SharedPreferences? prefs}) async {
```

**Účel:** Překlady pro texty notifikací, i v isolátu na pozadí.

**Vstupy:** Nepovinné `prefs: SharedPreferences?` (testy).

**Výstup:** `Future<AppLocalizations>`.

**Postup:** Nejdřív jazyk aplikace z hlavního isolátu; když není, přečte zrcadlo jazyka `kZrcadloJazykaKlic` ze SharedPreferences (předaných nebo `getInstance()`); při chybě čtení čeština. Nepodporovaný jazyk vede na češtinu.

**Vedlejší účinky:** Čtení SharedPreferences.

**Chyby a meze:** Nikdy nevyhazuje. Zrcadlo plní hlavní isolát; bez něj se notifikace zobrazí česky.

**Volající a návaznosti:** Služby připomínek senzoru, inzulinu a jehel (`sensor_reminder_service.dart`, `insulin_cartridge_reminder_service.dart`, `insulin_dose_reminder_service.dart`) a `sync_service.dart`.

**Čas a souběh:** Asynchronní.
