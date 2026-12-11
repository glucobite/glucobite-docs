# Živý vzhled, jazyk a viditelnost prostřiků

[Sestavení tématu a pevné design tokeny](tema-a-design-tokeny.md) doplňují tento tok o úplné smlouvy AppTheme/DT, 54 konstant a šest selected resolverů. Původní přezkum zdejších notifierů, ukládání a ovladačů tím není obnoven.

[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/nastaveni.md) · [Úplná reference](../reference/mobile/vzhled-a-notifier.md) · [Úložiště](mistni-nastaveni.md)

`AppSettingsNotifier` drží v paměti `Locale`, volbu `AppearanceMode` a `AccentPreset`; getter `themeMode` odvozuje Flutter režim z aktuální volby vzhledu. MaterialApp a další posluchači reagují na obecná oznámení. Viditelnost prostřiků má vlastní ValueNotifier, aby jednoduchá změna výpisu nevyvolala oznámení celého tématu.

## Pořadí změny a uložení

| Operace | Pořadí | Důsledek |
|---|---|---|
| `load` při startu | Jazyk → `AppearanceStore.load` → akcent → prostřiky → rozpis dávky | Bez obecného `notifyListeners`; dílčí přiřazení nemají rollback. |
| setLocale | Paměť → trezor → oznámení | Při chybě zápisu může zůstat nový Locale bez oznámení. |
| `setAppearance` | Stejný enum → návrat; jinak paměť → oznámení → `AppearanceStore.save` | Oznámení předchází zápisu; stejná volba zápis neopakuje. |
| `setThemeMode` | Jen `UserSettingsService.setThemeMode(mode)` | Starší textový zápis nemění `appearance` a neoznamuje změnu živého vzhledu. |
| setAccent | Stejný akcent → návrat; jinak paměť → oznámení → prefs | UI se změní před zápisem. Opakovaná stejná volba neprovádí retry. |
| setZobrazitProstrikPera | Samostatný notifier → prefs | Výpis se změní před zápisem; bez obecného oznámení. |
| pingListeners | Obecné oznámení | Bez persistence, například pro vyhlazení grafu. |

AccentStore a PenPrimeDisplayStore zachytí výjimky a ignorují false z prefs. Dokončené Future\<void> proto nepotvrzuje trvalé uložení. Notifier nemá vlastní override dispose pro svůj samostatný ValueNotifier; jeho životnost souvisí s aplikační instancí.

## Účinný režim a akcent

K 5. 11. 2026 je živý vzhled veden samostatným `AppearanceMode` s možnostmi tmavý, světlý a systémový režim; jeho `themeMode` přebírá `MaterialApp`. Výchozí hodnota je tmavá. Dlaždice režimu zavře panel a spustí `setAppearance(mode)` bez čekání na zápis. Výchozí `AppearanceStore` při chybě čtení vrací výchozí režim a při chybě zápisu výjimku zachytí; dokončení setteru proto nepotvrzuje trvalé uložení. Vlastní notifier nemá zámek ani generační ochranu pro souběžné načítání a zápisy.

Starý textový setter `setThemeMode` a samostatný testovací pomocník `effectiveThemeMode` jsou oddělený kontext. Neřídí nynější getter; jejich historická interpretace všech textů jako tmavého režimu neomezuje nabídku nového enumu. [Přesné smlouvy notifieru](../reference/mobile/app-settings-notifier.md) oddělují změnu paměti, oznámení a uložení. Nejde o nové ověření vykreslení, telefonu nebo kontrastu.

Akcent má šest rolí: hlavní barvu, světlejší, stisk, dvě průsvitná pozadí a barvu obsahu na akcentu.

| Uložené ID | Český název | Hlavní barva |
|---|---|---|
| copper | Měděná (výchozí) | `#E0954E` |
| lavender | Levandulová | `#B69CF2` |
| blue | Modrá | `#7B9DF4` |
| teal | Tyrkysová | `#4CC3C0` |
| rose | Růžová | `#EB8BBE` |

AccentPreset.fromId porovnává přesný text; null/neznámé/Rose místo rose vrací copper. AccentPalette.of bere paletu ThemeExtension, bez rozšíření měděnou. Animace deleguje každou roli Flutter Color.lerp; skutečná interpolace, render a přístupnost nebyly tímto dokumentačním nosičem ověřeny.

Akcent mění role používané UI; samostatné barvy glykémie, alarmů a varování nejsou jeho poli. Jejich význam vysvětluje [zobrazení přehledu](../medicina/zobrazeni-prehledu.md).

## Ovladače a persistence

AccentColorTile poslouchá obecný notifier. Ukazuje **Vzhled** a **Barva zvýraznění: …**. Klepnutí otevře posuvný spodní panel pěti položek s názvem, vzorkem a zaškrtnutím aktuální volby. Kruhový vzorek je dekorativní a vyloučený ze sémantického stromu; význam nese text.

Výběr nejprve zavře panel, potom spustí unawaited(setAccent). Zavření tedy není potvrzením zápisu. Návrat bez výběru volbu nemění.

ZobrazitProstrikPeraTile používá samostatný ValueListenableBuilder a přímý setter. Výchozí false skrývá prostřiky ve výpisech; dávky nemaže ani nepřeklasifikuje. Volba neřídí IOB nebo náplň.

AccentStore ukládá do prefs `app_accent_color` a PenPrimeDisplayStore do `show_pen_prime`. Obě volby patří zařízení, [úklid účtu](uklid-uctu.md) je zachovává a serverová záloha neobnovuje. Při chybění/nečitelnosti se vrátí měděná/skryté prostřiky.

## Ověření

Historický přehled uváděl 47 symbolů šesti souborů; tento počet není nový důkaz úplnosti současných zdrojů. Úzká revize k 5. 11. 2026 obnovuje pouze šest rolí notifieru a dokumentuje odstranění jednoho wrapperu; nový dependency soubor `appearance_store.dart` používá jen jako minimální typový a návratový kontext, jeho vlastní role tím nejsou přijaté. Stavové metody, parsování a persistence jsou součástí společných 56 scénářů [místního nastavení](mistni-nastaveni.md). Dva UI ovladače byly přečteny celé s českými lokalizacemi a cestou ze SettingsPage; Flutter build, panel a telefonní ovládání nebyly spuštěny. Nosič Color není důkaz skutečné interpolace.

[Výchozí rozbalení rozpisu dávky](rozpis-davky.md) je další samostatná místní volba U6. Getter zpřístupňuje statický notifier store a setter neoznamuje změnu celé aplikaci. Konkrétní otevřená karta tuto globální volbu průběžně neposlouchá.
