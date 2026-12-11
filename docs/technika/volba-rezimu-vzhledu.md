# Jak funguje volba režimu vzhledu

[Deset přesných smluv](../reference/mobile/appearance-mode-tile.md) · [Nastavení pro uživatele](../uzivatel/nastaveni.md) · [Notifier](../reference/mobile/app-settings-notifier.md)

## Cesta a české popisky

`SettingsPage` v části **Profil** po dlaždici akcentu vkládá `AppearanceModeTile` s aplikačním notifierem. Z přijaté navigace Nastavení jde o cestu **Menu → Nastavení → Profil → Tmavý / světlý režim**. Zdrojově dostupné volby jsou **Tmavý (výchozí)**, **Světlý** a **Podle systému telefonu**. Skutečný průchod na telefonu nebyl proveden.

Poznámka pod titulkem používá český lokalizační text o stejném významu barev glykémie v obou režimech. To je zobrazené zdrojové sdělení; tento prezentační výklad znovu neověřuje medicínské prahy ani kontrast.

## Co znamená zaškrtnutí

Dlaždice i panel čtou `notifier.appearance`, tedy aktuální enum v paměti. `ListTile.selected` a ikona zaškrtnutí porovnávají `mode == current`. Pro systémový režim může být zaškrtnuto **Podle systému telefonu**, zatímco výsledné zobrazení je podle okolního systému světlé nebo tmavé. Tento UI soubor jas nepoužívá k rozhodování, který řádek je vybraný.

Vnější dlaždice má `ListenableBuilder`. Panel si při vyvolání vlastního `WidgetBuilder` načte aktuální volbu a styly ze `sheetContext`; nevytváří vlastní posluchač notifieru. Lokální hodnota není záruka automatického obnovení již otevřeného panelu.

## Otevření, výběr a zavření

Obsluha dlaždice volá `unawaited(showAppearancePicker(context, notifier))`. Samotná funkce vrací modální `Future<void>`, není `async` a předává SDK `isScrollControlled: true`. Obsah tvoří `SafeArea` a rolovatelný sloupec; poznámka používá `DT.font(fontSize: 13, color: gb.text2)`.

Výběr zavolá nejprve `Navigator.pop(sheetContext)` a pak `unawaited(notifier.setAppearance(mode))`. Zápis se v tomto callbacku nečeká. Zavření panelu tedy není potvrzením trvalého uložení a zvolený řádek si ponechává handler i při opakovaném výběru. Chování stejné volby patří setteru, který není v tomto UI řešen znovu.

Při zavření bez výběru wrapper sám setter nevolá. Skutečná dostupnost gest a rozložení panelu se tím netestovala; nevznikl screenshot, storage ACK nebo důkaz instalovaného sestavení.

## Typy a hranice

Vnější builder má cílový kontrakt `TransitionBuilder` s `BuildContext` a ignorovaným `Widget? child`. Panel má `WidgetBuilder` s jedním `BuildContext`. Obsluhy klepnutí mají cílový `GestureTapCallback` vracející `void`; `unawaited` je SDK funkce s návratem `void`, nikoli error handler. U neanotovaných zdrojových callbacků se nevydává analyzérem odvozený prototyp.

Popsáno je všech deset rolí tohoto malého UI souboru a jen nezbytný caller island v Nastavení. Celé Nastavení, palety, notifier, úložiště a lokální SDK tím nejsou znovu přijaté. Deset ručních příkladů v referenci je **NOT_EXECUTED**.
