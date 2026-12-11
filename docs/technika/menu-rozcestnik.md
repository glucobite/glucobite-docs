# Menu mobilu jako navigační rozcestník

NS-1 doplňuje horní zkratku Nastavení a sdílenou rezervu. Starší Menu34 zdrojové a závislostní kontroly zůstávají původním důkazem; nový dodatek je nepřehrává a nedokládá pixelový průchod telefonu.


[Technická příručka](README.md) · [Uživatelský návod](../uzivatel/menu.md) · [Úplná reference](../reference/mobile/menu-rozcestnik.md)

**Časový kontext (5. listopadu 2026):** [Přijatá evidence vydání](../zmeny/vydani.md#run5-nenasazeno) dokládá backend 1.53.0 a majitelem hlášenou instalaci APK 1.42.0+56 z 1. listopadu; od 4. listopadu backend 1.54.0 a hlášenou instalaci APK 1.43.0+57. Případné zmínky o APK 1.41.0+55 a backendu 1.52.0 označují starší srovnávací stavy. Datum a rozsah původního zdrojového přezkumu zůstávají zachované. Doklad instalace nepotvrzuje všechny popsané větve, zařízení ani nasazení pozdějšího pracovního stromu run7.

## Úloha modulu

`MenuPage` je kořen čtvrté větve hlavního `StatefulShellRoute.indexedStack`. Neimplementuje cílové funkce: skládá profilovou hlavičku, tři skupiny odkazů a odhlášení. Každý odkaz pouze zahájí `context.push`; podmínky a stav cíle patří routeru a cílovému modulu.

```
MainScaffold / karta 3
  -> MenuPage
     -> AppBar Nastavení -> /settings (další push na stejný cíl)
     -> _ProfileHeaderCard -> /account
     -> Zdraví            -> 7 push callbacků
     -> Záznamy & data     -> 5 push callbacků (od RUN10 i /donation)
     -> Aplikace           -> /settings nebo _logout
```

## Dosažitelnost

Router registruje `/menu`, čtrnáct push cílů z řádků a hlavičky (od RUN10 včetně `/donation`) a `/login` pro závěrečný přechod odhlášení. To není blanket důkaz dostupnosti. Globální redirect před vstupem na aplikační stránky vyžaduje přihlášený stav a dokončený wizard; jinak volí `/login` nebo `/wizard`. V `menu_page.dart` není row-specific feature flag. Funkčnost tlačítek uvnitř cílových obrazovek je samostatná otázka.

Přepnutí z jiné karty obvykle otevře kořen Menu. Pokud TabNavigace vyhodnotí horní podstránku cílové větve Menu jako rozpracovanou, může ji zachovat nebo respektovat její doNotPop/maybePop. Nejde o obecnou kontrolu všech formulářů právě opouštěné jiné karty. Opakované klepnutí na již aktivní kořen Menu vysílá signál `TabNavigace.naZacatek`; `NavratNaZacatek` pro index 3 provede skok k `minScrollExtent`, pouze pokud má controller klienta. Systémové Zpět na kořeni Menu vrací přehled.

## Vlastnictví stavu a lifecycle

`_MenuPageState` vytváří `_scroll` hned při vzniku State. `initState` připojí `_navrat`; `dispose` nejprve odpojí listener a potom uvolní controller. Pořadí zabraňuje tomu, aby globální signál sáhl do zrušeného controlleru. Indexed stack může State mezi kartami uchovat.

`_ProfileHeaderCardState` vlastní `_displayName` a `_initials`. Obě začínají `null`; dokud se nepoužije odvozený výsledek, build má ikonu osoby a `menuMyProfile`. Obsah prvního viditelného frame zde nebyl vykonáním změřen. `initState` spustí `_load` bez čekání; po úspěchu jediný `setState` změní obě hodnoty. Rebuild samotný secure storage znovu nečte.

## Profilová hlavička

V popsaném kódu run5 (N6, `1d4fc0e26`, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) `_load` nejdřív zkusí jméno a příjmení z profilu účtu. Je-li v DI registrovaný `ProfileRepository`, čeká na `GET /api/v1/profile` nejvýše 8 s a vezme `first_name` a `last_name`. Potom v samostatném try načte e-mail z `UserSettingsService.getBiometricCredentials`; ta vrátí údaje jen tehdy, když jsou uložené e-mail i heslo, a heslo se nepoužije. Výběr dělá čistá funkce [`jmenoHlavickyMenu`](../reference/mobile/menu-rozcestnik.md#symbol-8e0f7a1cf18a0a57):

1. oříznuté neprázdné jméno a příjmení mají přednost; jméno je jejich spojení mezerou, iniciály první znak nejvýše dvou částí;
2. jinak vezme část e-mailu před prvním `@`, rozdělí ji na `.`, `_` nebo `-` a zahodí prázdné segmenty;
3. jméno tvoří segmenty se zvětšeným prvním znakem, iniciály první znak nejvýše dvou segmentů;
4. bez jména i použitelného e-mailu vrátí `null` a hlavička zůstane u ikony osoby a `menuMyProfile`;
5. při stále připojeném State zapíše `_load` obě hodnoty jedním `setState`.

Chyby profilu (offline, timeout) i čtení údajů se polykají bez logu a bez UI chyby. Offline proto může hlavička až 8 s ukazovat ikonu, než použije zálohu z e-mailu. Lokální část složená jen z oddělovačů už nevytvoří prázdný text, ale `null`. Starší APK 1.41.0+55 (`e79978bc5`) jméno z profilu nečte: odvozuje je jen z e-mailu a uvedená hrana tam dál zobrazí prázdný text místo fallbacku. Kliknutí na celou hlavičku spouští `/account`.

## Sekce a směrování

| Sekce | Řádek | Cesta | Callback | Router builder |
|---|---|---|---|---|
| Zdraví | Pacientský profil | `/profile` | `SYMBOL-12d334e73d42db07` | `SYMBOL-48765934b0e2e128` |
| Zdraví | Senzor | `/sensor` | `SYMBOL-4ab5891629a769a5` | `SYMBOL-333973a393d48b38` |
| Zdraví | Inzulínová pera | `/insulin-pens` | `SYMBOL-bab06374ca1455e9` | `SYMBOL-adca627ad00c61c5` |
| Zdraví | Zásoby | `/supplies` | `SYMBOL-41fe52730fccb595` | `SYMBOL-ddaf9fd376c6cde7` |
| Zdraví | Čím léčím hypoglykémii | `/rescue-items` | `SYMBOL-38278b40216f98a0` | `SYMBOL-338aac6056d6de80` |
| Zdraví | Karta pacienta | `/labs` | `SYMBOL-4ce587c89a5f3bde` | `SYMBOL-afe8f2eb09ebab33` |
| Zdraví | Zdraví & wearables | `/health-hub` | `SYMBOL-f4e2873f4aa79c20` | `SYMBOL-6dfaf0aff0d6187d` |
| Záznamy & data | Katalog jídel | `/meals-catalog` | `SYMBOL-93513cc0d149a290` | `SYMBOL-06282434571a7b61` |
| Záznamy & data | Upozornění | `/notifications` | `SYMBOL-a385b5a013905b67` | `SYMBOL-01b614af2882b792` |
| Záznamy & data | Historie upozornění | `/notification-history` | `SYMBOL-d54140a44d7cc577` | `SYMBOL-48aad655dc27554a` |
| Záznamy & data | Export pro lékaře | `/export` | `SYMBOL-93495b5b5fc0e5e6` | `SYMBOL-cda1be02dc520c99` |
| Záznamy & data | Darovat data pro výzkum | `/donation` | `SYMBOL-62f153abdcbfeca1` | `SYMBOL-d865980eb153b94b` |
| Aplikace | Nastavení | `/settings` | `SYMBOL-03f9a56de217be7b` | `SYMBOL-11ab92143a4871cc` |
| Profilová hlavička | Účet | `/account` | `SYMBOL-296ff1b37accce06` | `SYMBOL-0d57d61fc9fa69ef` |
| Aplikace | Odhlásit se | workflow, poté `/login` | `SYMBOL-aabef1873e63b9bc` | `_logout` |

Názvy pocházejí z českého ARB, s výjimkou tří tvrdě zadaných podtitulků `Libre · Dexcom · Syai`, `NovoPen 6 · NFC` a `Oura · Garmin · Health Connect`.

Řádek **Darovat data pro výzkum** přibyl v RUN10 (`e430febf5`, 13. 11. 2026) s klíčem `menu_donation` a texty `f9DlazdiceNazev` a `f9DlazdicePodtitul`. Odkaz v Nastavení › Soukromí zůstává. Callback má identitu `_MenuPageState.build.@onTap:14` a kartu v [úplné referenci](../reference/mobile/menu-rozcestnik.md#symbol-62f153abdcbfeca1). Názvy `@onTap:12` a `@onTap:13` u Nastavení a odhlášení dál označují pořadí ve snapshotu. Identity se nepřejmenovávají, proto nový callback nese číslo 14, ačkoli je v současném kódu 12. `onTap`.

## Odhlášení bez záměny serveru a lokálního stavu

Po potvrzení dialogu `_logout` znovu kontroluje `context.mounted`, zapíše `was_logged_in=true`, čeká na `AuthRepository.logout`, znovu kontroluje lifecycle a teprve potom volá `context.go('/login')`.

Repository nejprve zkusí serverový `POST /api/v1/auth/logout`. Pouze `DioException` tohoto pokusu je ignorována; lokální cleanup pokračuje. Cleanup zvýší generaci účtu, best-effort zastaví pollery, ponechá CGM přihlašovací údaje, smaže auth tokeny/cookies a best-effort uklidí lokální soubory fotografií jídel, jejich mapování a fronty a best-effort Garmin token a cache záměrů. Běžný logout nevolá výmaz zdravotní databáze ani biometrického e-mailu/hesla. Smazání účtu a přepnutí identity jsou jiné úklidové toky, které se tímto potvrzením nespouštějí.

Tento soubor proto nesmí tvrdit „server logout uspěl“ ani „všechna data byla smazána“. Chyba zápisu markeru nebo nechráněného kroku cleanupu může ukončit Future před explicitním `go('/login')`. Auth notifier může po úspěšném lokálním cleanupu aktivovat redirect nezávisle. Callback nemá mutex ani debounce.

## Skládání a čas

`_menuCard` zachová pořadí vstupních řádků a pro `N > 0` vloží `N−1` oddělovačů. `build` je synchronní a může se opakovat; sám nezahajuje I/O. Route callbacky zahájí push synchronně a Future nečekají. `_load` a `_logout` jsou asynchronní. Footer čte `AppBuildInfo.display`. Původní Menu34 přezkum pracoval se snapshotem 1.36.0+50 a debug příponou `-dev`; aktuální zdroj, sestavení a instalaci rozlišuje [evidence vydání](../zmeny/vydani.md). NS-1 neposkytuje nové ověření nainstalovaného APK.

## Důkazní hranice

Byl přečten celý současný zdroj, celá historie souboru a připnuté kontrakty routeru, shellu, navigace, lokalizace, DI, secure storage, logout dialogu, repository/API/cleanupu a sestavení verze. Nebyl spuštěn Flutter, UI, síť, databáze, zařízení, build ani test. Syntetické příklady v [úplné referenci](../reference/mobile/menu-rozcestnik.md) jsou očekávání `NOT_EXECUTED`, ne výsledky.

## Související dokumentace

- [Uživatelská orientace v Menu](../uzivatel/menu.md)
- [Úplná reference 34 symbolů](../reference/mobile/menu-rozcestnik.md)
- [Směrování aplikace](../reference/mobile/smerovani-aplikace.md)
- [Hlavní rámec](../reference/mobile/hlavni-ramec.md)
- [Účet a data](../uzivatel/ucet-a-data.md)


<a id="ns1-horni-nastaveni-a-spodni-rezerva"></a>
## NS-1: horní Nastavení a spodní rezerva

AppBar má `IconButton` s `Icons.settings_outlined`, klíčem `menu_appbar_settings` a tooltipem `settingsTitle` (cs Nastavení, en Settings, sk Nastavenia). Jeho jediný callback provede `context.push('/settings')`; Future neawaituje a nemá vlastní zámek ani catch. Tato akce neodhlašuje a nemění nastavení. Aktuální router registruje `/settings` ve větvi Menu a staví `SettingsPage`. Nejde o další novou cílovou stránku: původní řádek Nastavení v sekci Aplikace zůstává a používá stejný push cíl.

Horní AppBar je mimo rolovací `ListView`. Samotné build sestavení navigaci neprovádí, zahájí ji až stisk. Zůstává třináct původních řádkových akcí plus profilová hlavička; horní zkratka je další, samostatná anonymní role. [Její úplný význam](../reference/mobile/menu-rozcestnik.md#ns-1-horni-ikona-nastaveni) odlišuje navigační požadavek od potvrzení funkčnosti cílových nastavení.

Menu mělo spodní základ 96 již před NS-1. Ve starším APK 1.41.0+55 místo doslovného čísla používá sdílené `kSpodniOdsazeniNadFab`; padding je `18,4,18,96+MediaQuery.padding.bottom`. V popsaném kódu run5 (N9, [run5: doložené nasazení](../zmeny/vydani.md#run5-nenasazeno)) je `ListView` obalený `Padding` s klíčem `menu_nad_fab` a spodním odsazením `kPresahFabu` (31). Výřez seznamu tak končí nad přesahem „+“ a pod tlačítkem v klidové poloze neleží žádný řádek; vnitřní padding seznamu je `18,4,18,16+MediaQuery.padding.bottom`. Položky Menu se tím neubírají. Nastavení naproti tomu používá nový helper s max tří jiných hodnot a lokálním `overscroll:false`. Sdílené číslo neznamená stejný MediaQuery kontext nebo shodné chování rolování. [Přesný helper](nastaveni-obrazovka.md#ns1-seznam-a-spodni-odsazeni) a [uživatelský postup](../uzivatel/menu.md#horni-ikona-nastaveni) navazují bez dalšího přezkumu ostatních Menu funkcí.

Zdrojová autorita je commit `534d2f78a325eaaa3d7d3e8872b38e1c343feecc` z 29. 10. 2026 23:05:59+01 a současné byte piny. Číslo testů ve zprávě commitu není nový běh této dokumentace, screenshot, instalace ani měření rozložení.
