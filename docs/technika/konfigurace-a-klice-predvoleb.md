# Flag překladu, název předvolby a skutečná hodnota

[Technická příručka](README.md) · [Všechny tři kontrakty a 74 deklarací](../reference/mobile/konfigurace-a-klice-predvoleb.md) · [Ukládání místního nastavení](mistni-nastaveni.md) · [Stav průvodce](pruvodce-stav-a-rovnost.md)

Stejně pojmenované „nastavení“ může označovat tři různé věci. `AppConfig` obsahuje hodnoty připravené při překladu programu. `PrefKeys` obsahuje především **názvy**, podle kterých jiná služba hledá hodnoty v místním úložišti. Skutečný uložený údaj a chování při jeho absenci musí zajistit tato služba. Samotný namespace nepřipojuje senzor, neobnovuje účet ani nepotvrzuje platné alarmové nastavení.

## Co dělá AppConfig

Šest bool konstant se inicializuje přes `const bool.fromEnvironment`. Je to konfigurační prostředí překladu, nikoli čtení `.env`, libovolné OS proměnné či runtime předvolby. Změna obsahu telefonu nebo účtu tyto konstanty sama nepřepne. Sedmou konstantou je `isDebugMode`, odkaz na `kDebugMode`.

| Volby | Konfigurační názvy | Default při chybějící nebo neplatné textové hodnotě |
|---|---|---|
| Mock API, mock CGM, mock NFC, seed | `MOCK_API`, `MOCK_CGM`, `MOCK_NFC_PEN`, `SEED_LOCAL_DATABASE` | `false` |
| Viditelnost vstupu do registrace, průvodce V2 | `ENABLE_REGISTRATION`, `WIZARD_V2` | `true` |
| Diagnostický režim | Bez dalšího vlastního klíče | `kDebugMode` |

Podle přečteného primárního lokálního SDK kontraktu jsou platné přesné texty `"true"` a `"false"`. Jiné texty použijí default. Například neplatný symbolický text pro mock flag znamená výchozí `false`, ale pro `ENABLE_REGISTRATION` jeho explicitní `true`. Tabulka je ruční výklad API, nikoli vykonaný test, kontrola příkazu sestavení nebo důkaz konkrétního APK. SDK nebyl spuštěn.

`kDebugMode` je v přečteném primárním Flutter zdroji `!kReleaseMode && !kProfileMode`. Hodnota `false` tedy sama nerozliší release a profile. Ternární diagnostický popisek nepředstavuje kompletní ověření režimu, podpisu, application ID nebo instalace.

## Existence flagu není aktivní cesta

Při omezeném čtení byly doloženy následující přímé vazby. Nejde o nový úplný přezkum příslušných služeb ani podporu skutečného zařízení.

| Pole | Doložená hranice použití |
|---|---|
| `mockCgm` | `SensorRegistry.getDriver` má větev vytvářející mock driver. Neznamená to reálné CGM měření nebo klinickou správnost dat. |
| `mockApi`, `mockNfc` | Cílené hledání přímých odkazů pod `mobile/lib` ukázalo diagnostické zobrazení. Samotné názvy nejsou důkazem přepojení API či NFC skeneru. |
| `seedDatabase` | Přečtené startup volání `seedIfEmpty` v `injection.dart` je zakomentované. Změna bool konstanty jej sama neodkomentuje. |
| `enableRegistration` | Login volá helper s flagem i serverovými moduly registrace/pozvánek. Default `true` není povolení serverové registrace a negarantuje nabídku ve všech stavech serveru. |
| `wizardV2Enabled` | Router vybírá `WizardV2Page` nebo alternativní `WizardPage`. Neurčuje datový stav uživatele ani výsledek dokončení. |
| `isDebugMode` | Používají jej diagnostické popisky a omezená větev kontextu zařízení. Tato práce nezjišťovala skutečné ID zařízení či režim instalovaného APK. |

Komentáře o dřívějším testování či nasazení nejsou novým runtime dokladem. Sestavení, instalace, SDK, aplikace a zařízení při tomto doplnění neběžely.

## Jak číst PrefKeys

`PrefKeys` má 67 konstant. Šedesát z nich je typu `String`: jde o názvy nebo prefixy klíčů. Jejich typ **není** automaticky typem hodnoty uložené pod tímto názvem. Zbývajících sedm je číselný default: šest `double` a jeden `int`. Všech 67 je jednotlivě vypsáno v [referenční tabulce](../reference/mobile/konfigurace-a-klice-predvoleb.md).

Příklad rozlišení:

| Výraz | Co poskytuje | Co sám nedělá |
|---|---|---|
| `PrefKeys.notifLowThreshold` | Text `notif_low_threshold` | Nevrátí aktuální uživatelův práh. |
| `PrefKeys.defaultLowThreshold` | Deklarované číslo `3.9` | Nic pod klíč nezapíše a neověří jeho klinickou vhodnost. |
| `PrefKeys.cgmAlarmGateTsPrefix` | Prefix `cgm_last_alarm_ts_` | Nepřipojí zdrojové ID a neporovná čas. |
| `PrefKeys.dbKeyCreatedAt` | Název značky související s DB klíčem | Nevrátí šifrovací klíč ani neotevře DB. |
| `PrefKeys.serverPrihlaseniVyprsiAt` | Název údaje o platnosti přihlášení | Není hodnotou tokenu a sám přihlášení neobnoví. |

Třída nečte ani nezapisuje SharedPreferences či trezor, nemigruje staré klíče, neprovádí cleanup, neparsuje JSON a nevyhodnocuje alarm. Chybějící klíč zde sám žádný default nevyvolá. Takový výsledek patří až konkrétnímu spotřebiteli.

## Deprecated a legacy nejsou automatický převod

Dvě slow-fall konstanty mají `@Deprecated`, ale stále vracejí své původní jiné řetězce. `notif_slow_fall_enabled` není totéž jako `notif_rapid_fall_enabled`; obdobně se liší prahové názvy. Atribut je označení API, ne běhový přepis hodnot.

Také `legacyBgcgm*` a `thresholdsMigratedV1` jsou zde pouze deklarace názvů. Skutečná migrace, read-fallback a ukládací pořadí jsou jiný kód. Toto doplnění je znovu nepřejímá a nezvyšuje jeho původní `checked_at`.

## Soukromý konstruktor a životnost

`PrefKeys._();` je prázdný soukromý generativní konstruktor bez parametrů. Není `const` ani factory a nezahajuje úložiště. Spotřebitelé čtou statické konstanty bez instance. Soukromé jméno vymezuje API knihovny; nejde o přihlášení, šifrování nebo ochranu obsahu předvoleb.

Žádná z obou tříd nevlastní odběr, časovač, transakci, cache, lock nebo generační stav účtu. Popis role klíče v komentáři neobnovuje důkaz o souběhu, změně účtu či alarmové cestě. Zejména obecná věta o mapě SharedPreferences není dokladem konkrétního lost-update závodu; tato třída sama nemá append ani zápis.

## Co bylo ověřeno

Oba vlastní soubory byly doslova přečteny celé 5. listopadu 2026 a mají tři individuální karty. Sedm compile-time bool polí a 67 předvolbových konstant jsou seskupená data, nikoli nově napočítané funkce. Tři individuální a deset hraničních příkladů je ručních a **neprovedených**.

Přímé callery a lokální primární SDK dokumentace byly přečteny pouze v nutném rozsahu. Nečetly se skutečné hodnoty předvoleb, `.env`, tokeny, kontakty, databáze ani logy. Neběžel parser/AST, import, aplikace, SDK, test, síť, zařízení, sestavení aplikace nebo vykreslení jejího rozhraní. Číselné defaulty zůstávají deklaracemi programu, bez nové klinické aprobace a bez obnovení starých CALC či provozních posudků.
