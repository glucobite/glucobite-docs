# Jak se ukládá režim vzhledu

[Technická příručka](README.md) · [Sedm přesných smluv](../reference/mobile/appearance-store.md) · [Notifier](../reference/mobile/app-settings-notifier.md)

`AppearanceStore` pracuje s jediným klíčem `app_vzhled_rezim`. Jde o deklarovaný název softwaru, nikoli hodnotu přečtenou z telefonu. Enum mapuje `dark`, `light` a `system` na stejnojmenné Flutter režimy. Výchozí je `AppearanceMode.dark`.

## Čtení a výchozí volba

`load()` čeká na `SharedPreferences.getInstance()`, potom čte `prefs.get(prefKey)`. API má návratový typ `Object?`; pouze `String` předá do `fromId`, pro jiný typ předá `null`. Přesné porovnání nepřevádí velikost písmen ani neodstraňuje mezery: `light` vrátí světlý režim, `Light`, neznámý text nebo `null` vrátí tmavý výchozí režim.

Výjimka uvnitř `try` vede do diagnostiky obsahující zachycené `e`, potom na výchozí režim. Stejný návrat tak sám nerozliší chybějící klíč, špatný typ, neznámou volbu a zachycené selhání. Catch nemá další ochranu kolem diagnostické funkce. Přesné statické logové popisky nebyly přepisovány, žádné skutečné logy se nečetly.

## Zápis a jeho meze

`save(mode)` čeká na preference API a potom na `setString(prefKey, mode.id)`. SDK metoda vrací `Future<bool>`, ale store hodnotu `bool` nevyhodnotí. Vrácené `false` tedy není jeho vlastní chybovou větví. Výjimku zachytí, předá diagnostice a explicitně ji znovu nevyhodí. Návratový `Future<void>` není potvrzení trvalého zápisu.

Store nemá retry, rollback, zámek ani generační čítač mezi více voláními. Pořadí dokončení souběžných zápisů neřídí. Neprovádí merge celé mapy, nepřidává ke klíči účetní identifikátor a neobsahuje vlastní migraci nebo mazání staré textové volby. Tyto skutečnosti nejsou důkazem výsledku úklidu účtu, restartu nebo obnovy zálohy.

## Návaznost na notifier

Ve zdrojovém volajícím používá `AppSettingsNotifier` store při počátečním `load` a po změně volby v `setAppearance`. Jeho změna pole a oznámení jsou oddělené účinky: konstruktor store nic nečte a `save` sám nevolá `notifyListeners`. Pořadí notifieru vysvětluje jeho vlastní reference; zde se znovu nepřebírá celá jeho implementace.

## Rozsah doložení

Výklad vymezuje sedm zdrojových rolí tohoto souboru a jejich čtyři pole. U místního `SharedPreferences` 2.5.5 byly čteny metoda `getInstance`, metoda `get` přistupující ke cache a předávající část `setString`. Nejde o úplnou revizi platformního úložiště, trvalosti zápisu nebo všech pravidel cache. Místní zdroj a verze v závislostech nejsou samy důkazem verze SDK uvnitř nainstalovaného APK.

Všech sedm ručních příkladů má stav **NOT_EXECUTED**. Nebyl spuštěn plugin, čteny preference zařízení, sestavena ani vykreslena aplikace. Tato softwarová volba není klinický práh nebo důkaz přístupnosti, kontrastu či nového nasazení.
