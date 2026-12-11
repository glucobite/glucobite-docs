# Mobil: identita sestavení

[Reference](../README.md) · [Verze a lokalizace](../../vyvoj/lokalizace-a-verzove-konstanty.md) · [Vydání](../../zmeny/vydani.md)

Původní přezkum pokrývá třídu AppBuildInfo a její konstruktor jako dva symboly. Úzké doplnění z 5. listopadu 2026 řeší jen deklarovaná čísla a navazující zdrojové výrazy identity; neobnovuje přezkum všech spotřebitelů ani výsledek sestavení. Generované překlady mají oddělený skupinový záznam s původem a přesnými klíči; nezapočítávají se jako nově napsané vlastní funkce.

## Modul `mobile/lib/core/config/app_build_info.dart`

<a id="symbol-93aad1782a9fa5cc"></a>

### `AppBuildInfo`

**ID:** `SYMBOL-93aad1782a9fa5cc` · **Zdroj:** `mobile/lib/core/config/app_build_info.dart:26–44`.

```dart
class AppBuildInfo {
```

**Účel:** Poskytuje synchronní zakompilovanou identitu mobilního sestavení pro obrazovky, diagnostiku a náhradní hlášení verze.

**Vstupy:** Deklarované konstanty `String version="1.48.1"` a `String build="65"`; `kDebugMode` ve výrazu `display`.

**Výsledek ze zdrojových výrazů:** `fullVersion` skládá `1.48.1+65`; výraz `display` při `kDebugMode` přidává `-dev`, jinak ponechává `fullVersion`. Je to čtení deklarací, nikoli naměřená hodnota právě nainstalované aplikace.

**Postup:** Spojí version, znak plus a build; pro display vybere jednu ze dvou podob podle debug příznaku.

**Vedlejší účinky:** Bez platformního pluginu, sítě, čtení telefonu nebo zápisu do úložiště.

**Chyby a meze:** Konstanta neověřuje pubspec, hotový APK ani jeho instalaci. Shodu pubspec hlídá samostatný test; zde byl jen přečten. DeviceContext navíc primárně používá PackageInfo a tuto hodnotu pouze jako fallback. Stejné literály může nést více revizí zdroje; samotné číslo proto neurčuje obsah konkrétního sestavení.

**Návaznosti:** Nastavení, patička menu, Debug, crash_reporter a diagnostics_service; DeviceContext._appVersion při prázdné pluginové verzi nebo výjimce.

**Čas a souběh:** Hodnoty jsou součástí přeloženého kódu a nemění se asynchronním načtením. Nejsou inventářem právě distribuovaných sestavení.

**Platnost a ověření:** Dne 23. listopadu 2026 byly na HEAD `aae0f183f`, kde je složka `mobile/` shodná s revizí `9b125e0a2`, přečteny deklarace `version` a `build` (řádky 30 a 34), výraz `fullVersion` (37) a výraz `display` (42–43) v souboru o SHA-256 `df6d3c8be3cc6737e8d17c635be735ab01c7a68eeaaaaaf48c07665b4a9157e4` (LF). Hodnoty `1.48.1` a `65` zavedl commit `700456a50` (19. 11. 2026); pubspec deklaruje shodně `1.48.1+65`. APK 1.48.1+65 projekt sestavil 20. 11. 2026 v 19:51 z revize `9b125e0a2` a podle changelogu ho majitel týž den nainstaloval přes APK 1.48.0+64 (revize `9d7fd1cac`, konstanty `1.48.0` a `64`) ([vydání](../../zmeny/vydani.md)). Proti APK 1.48.0+64 se v kódu aplikace mění jen tato dvě čísla a shodná verze v `pubspec.yaml`; ostatní změny ve složce `mobile/` jsou v testech. Shoda zdrojových čísel není build, podpis nebo instalace. Dřívější čtení (`1.48.0+64` z 19. listopadu; `1.47.0+63` z 18. listopadu, viz [vydání ze 17. listopadu](../../zmeny/vydani.md#vydani-darovani-20261117); `1.44.0+58` z 5. listopadu, viz [přípravu tehdejšího vydání](../../zmeny/vydani.md#priprava-vydani-20261105)) zůstávají datovaná v historii registru. Žádný test, import, aplikace, APK nebo plugin se při tomto doplnění nespustily.

<a id="symbol-e2166f9ff6a71621"></a>

### `AppBuildInfo._`

**ID:** `SYMBOL-e2166f9ff6a71621` · **Zdroj:** `mobile/lib/core/config/app_build_info.dart:27–27`.

```dart
const AppBuildInfo._();
```

**Účel:** Uzavírá běžné vnější vytváření instancí držáku verzových konstant.

**Vstupy:** Žádné parametry; soukromý pojmenovaný const konstruktor v knihovně AppBuildInfo.

**Výsledek:** Při použití z povoleného kontextu instance AppBuildInfo; veřejné použití verzí probíhá přes statická pole.

**Postup:** Prázdný soukromý const konstruktor bez inicializačního těla.

**Vedlejší účinky:** Žádné vlastní IO, načítání verze nebo změna statických hodnot.

**Chyby a meze:** Soukromí je vlastností knihovny Dart; nejde o síťovou autorizaci nebo runtime validaci hodnot.

**Návaznosti:** Statické čtení AppBuildInfo.version/build/fullVersion/display konstruktor nevolá. V přečteném zdroji není veřejný konstruktor ani další továrna.

**Čas a souběh:** Synchronní const konstrukce bez vlastního časového nebo souběhového stavu. Přesný konstruktorový řádek se proti přijatému zdroji nezměnil.

**Platnost a ověření:** Konstruktor a jeho souvislosti mají původní datovaný přezkum; doplnění z 5. listopadu 2026 je znovu neposuzuje. Nové čtení bylo omezené na číselné deklarace a zdrojové výrazy identity v kartě třídy. [Doložená vydání](../../zmeny/vydani.md) rozlišují zdroj, sestavení, nasazení a hlášení instalace.
