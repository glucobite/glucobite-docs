# Obrazovka Nastavení: úplná reference

NS-1 doplňuje šest deklarací samostatného seznamu a zachovává identitu přesunutého M20 reduceru. Starší celé obrazovky a jejich izolované důkazy zůstávají původním datovaným rozsahem; tento dodatek je znovu nepřejímá. [Přesné rozložení](../../technika/nastaveni-obrazovka.md#ns1-seznam-a-spodni-odsazeni).


**F9 přezkum 25. října 2026:** aktuální rozsahy/aliasy a tematické změny jsou zdrojově aktualizované. Dřívější uvedené runtime výsledky zůstávají historické u svých původních snímků; nebyly zopakovány ani rozšířeny na současnou F9 větev. [Mobilní darování](../../technika/darovani-dat-mobil.md).

[Reference](../README.md) · [Obrazovka](../../technika/nastaveni-obrazovka.md) · [Nastavení](../../uzivatel/nastaveni.md)

109 karet celého současného SettingsPage po F9 rozšíření. Přezkum 22. října 2026 potvrzuje celý zdrojový rozdíl a správné identity obsluh. Kontakt má samostatný komponentový výklad. Dřívější izolované důkazy nezměněných řídicích metod zůstávají zachované; nové vykreslení Flutteru neproběhlo. [Vydání](../../zmeny/vydani.md).

## Modul `mobile/lib/presentation/pages/settings/settings_page.dart`

<a id="symbol-da58325d23175113"></a>
### `SettingsPage`

**ID:** `SYMBOL-da58325d23175113` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:47–63`

```dart
class SettingsPage
```

Vstupní stránka Nastavení vytváří vlastní řídicí Cubit pro tento průchod.

**Vstupy, výsledek, účinky a meze:** Stateless obal; data a změny deleguje SettingsCubit, podřízené systémové dlaždice si zjišťují vlastní stav.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-e94a73297dd595e5"></a>
### `SettingsPage.new`

**ID:** `SYMBOL-e94a73297dd595e5` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:48–48`

```dart
const SettingsPage({super.key})
```

Sestaví vstupní widget Nastavení.

**Vstupy, výsledek, účinky a meze:** Volitelný Flutter key, žádné načítání v konstruktoru. Stránku používá registrovaná navigace Nastavení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-2cff49c91f825043"></a>
### `SettingsPage.build`

**ID:** `SYMBOL-2cff49c91f825043` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:50–62`

```dart
Widget build(BuildContext context)
```

Obalí vlastní pohled poskytovatelem nového SettingsCubit.

**Vstupy, výsledek, účinky a meze:** BuildContext; vrací BlocProvider s _SettingsView. Vytvoření a načtení řídí create callback, nikoli celý vizuální strom.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-ad687b05847288be"></a>
### `SettingsPage.build.@create:1`

**ID:** `SYMBOL-ad687b05847288be` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:53–59`

```dart
(_)
```

Získá pět závislostí a spustí první načtení nastavení.

**Vstupy, výsledek, účinky a meze:** GetIt dodává UserSettingsService, AuthRepository, AppSettingsNotifier, LLU a ProfileRepository. Nový Cubit okamžitě volá loadSettings bez await; UI sleduje jeho loading stav.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-ad64116032266bc8"></a>
### `_SettingsView`

**ID:** `SYMBOL-ad64116032266bc8` · **Zdroj:** `mobile/lib/presentation/pages/settings/settings_page.dart:65–376`

```dart
class _SettingsView extends StatelessWidget
```

**Účel:** Skládá sekce a navigační položky Nastavení.

**Vstupy:** SettingsState, lokalizace a podřízené komponenty.

**Výstup:** Scaffold a seznam sekcí.

**Postup:** V soukromí mezi Souhlasy a Mými daty je nově Darovat data. Kontakt, ChatGPT a rozpis dávky mají vlastní komponenty a cesty. Dlaždice Zásady ochrany osobních údajů otevře od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) dialog funkcí `ukazZasadyOchranyDat`, který text zásad načítá ze serveru provozovatele (`GET /api/v1/app/privacy`); při chybě nebo u serveru bez této služby ukáže příčinu, krátký obecný text `privacyPolicyText` a Zkusit znovu. Popisky dlaždice Souhlasy a soukromí dat jsou od commitu `ba77f0fde` (17. 11. 2026, rovněž v APK 1.47.0+63) z ARB v jazyce aplikace, česky beze změny. APK 1.46.2+62 (nainstalované 17. 11. 2026) ukazuje v dialogu Nastavení pevný text zásad `privacyPolicyText` a popisky dlaždice Souhlasy pevně česky.

**Vedlejší účinky:** Interakce deleguje na Cubit nebo komponenty; dlaždice F9 pouze naviguje.

**Chyby a meze:** Nemá vlastní persistenci. Nedostupnost darování řeší cílová stránka.

**Současný kód** (HEAD `472c9978d`): Seznam staví `NastaveniSeznam`. Ve vydaném APK 1.44.0+58 už jsou dlaždice Vzhled (`AppearanceModeTile`: tmavý, světlý nebo podle systému), server (`_ServerTile`), pruh karantény (`KarantenaPruh`, jen když v ní něco čeká) a import neodeslaných záznamů. Zkouška alarmu (`ZkouskaAlarmuTile`, zkouší skutečnou cestu hypo alarmu a alarm nezapisuje), ID aplikace (`IdAplikaceTile`) a Nahlásit problém (`/nahlasit-problem`) jsou v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026 (ne v předchozím 1.44.0+58).

**Volající a návaznosti:** SettingsPage.

**Čas a souběh:** Překreslení podle SettingsCubit; nevytváří darovací zámek alarmů.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

<a id="symbol-3492c42108a4b1b4"></a>
### `_SettingsView.new`

**ID:** `SYMBOL-3492c42108a4b1b4` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:66–66`

```dart
const _SettingsView()
```

Vytvoří bezparametrický vnitřní pohled stránky.

**Vstupy, výsledek, účinky a meze:** Const konstruktor; očekává poskytovaný SettingsCubit a lokalizaci nad sebou.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-828a29c8a066ad2a"></a>
### `_SettingsView.build`

**ID:** `SYMBOL-828a29c8a066ad2a` · **Zdroj:** `mobile/lib/presentation/pages/settings/settings_page.dart:69–375`

```dart
Widget build(BuildContext context)
```

**Účel:** Připraví lokalizaci a reakci Nastavení na SettingsState.

**Vstupy:** BuildContext s AppLocalizations.

**Výstup:** `BlocBuilder<SettingsCubit,SettingsState>`.

**Postup:** Získá lokalizaci a předá builder. Jeho úplný strom nyní obsahuje dlaždici F9. NS-1 mění ne-loading obsah na samostatný NastaveniSeznam uvnitř SafeArea; vlastní přepínače a jejich ukládání tato delta nepřezkoumává. Dlaždice Zásady ochrany osobních údajů otevře od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) dialog funkcí `ukazZasadyOchranyDat`, který text zásad načítá ze serveru provozovatele (`GET /api/v1/app/privacy`); při chybě nebo u serveru bez této služby ukáže příčinu, krátký obecný text `privacyPolicyText` a Zkusit znovu. Popisky dlaždice Souhlasy a soukromí dat jsou od commitu `ba77f0fde` (17. 11. 2026, rovněž v APK 1.47.0+63) z ARB v jazyce aplikace, česky beze změny. APK 1.46.2+62 (nainstalované 17. 11. 2026) ukazuje v dialogu Nastavení pevný text zásad `privacyPolicyText` a popisky dlaždice Souhlasy pevně česky.

**Vedlejší účinky:** Při vykreslení neuděluje darovací souhlas ani nezapíná darování.

**Chyby a meze:** Dosah a ukládání řídí podřízené komponenty.

**Současný kód** (HEAD `472c9978d`): Builder vkládá i dlaždice Vzhled, server, pruh karantény a import neodeslaných (i ve vydaném APK 1.44.0+58). Zkouška alarmu, ID aplikace a Nahlásit problém jsou v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, ne v předchozím 1.44.0+58 (viz `_SettingsView`).

**Volající a návaznosti:** Flutter build _SettingsView.

**Čas a souběh:** Přestavování přes BlocBuilder; v tomto bloku neproběhl nový Flutter render.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

**Rozsah NS-1:** aktuální změna obálky seznamu je posouzena samostatně; dřívější F9, logout a ostatní podřízené komponenty tím nedostávají nový blanket přezkum.

<a id="ui-f6f21852ff710006"></a>
**Otevření dialogu `UI-f6f21852ff710006`** (`showDialog<void>`, `settings_page.dart:264`, vlastník `_SettingsView.build`): Informace o metodě výpočtu bolusu po klepnutí na kartu metody (`showDialog<void>`). Posuvný text skládá čtyři lokalizované odstavce: `settingsBolusMethodMidi`, `…Classic`, `…IsfPriority` a `…IcrPriority`; tlačítko OK dialog zavře. Dialog jen zobrazuje text a nic nepočítá ani nemění.

<a id="ui-17d68f6a7b39a2a2"></a>
**Otevření dialogu `UI-17d68f6a7b39a2a2`** (`showDialog<void>`, `settings_page.dart:293`, vlastník `_SettingsView.build`): **Spouštěč:** položka „Zásady ochrany soukromí“ v sekci O aplikaci (`_SettingsView.build`). **Druh a obsah:** `showDialog<void>` s titulkem `aboutPrivacyPolicy` a posuvným textem `privacyPolicyText` z lokalizace. **Účinek a zrušení:** tlačítko Zavřít i klepnutí mimo dialog jen zavřou; nic se neukládá.

<a id="symbol-3cf4a2051a1bfa04"></a>
### `_SettingsView.build.@builder:1`

**ID:** `SYMBOL-3cf4a2051a1bfa04` · **Zdroj:** `mobile/lib/presentation/pages/settings/settings_page.dart:73–373`

```dart
(context, state)
```

**Účel:** Sestaví skutečný seznam položek Nastavení.

**Vstupy:** Context, SettingsState a zachycená lokalizace.

**Výstup:** Indikátor načítání nebo úplný seznam sekcí.

**Postup:** Vloží dlaždici /donation v soukromí. My data a ostatní obsluhy zůstávají stejné podle akce, i když se posouvá jejich lexikální pořadí. NS-1 ve větvi po načtení používá SafeArea → NastaveniSeznam(children). Odsazení a overscroll:false nyní vlastní tento helper; loading větev zůstává samostatný indikátor. Dlaždice Zásady ochrany osobních údajů otevře od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) dialog funkcí `ukazZasadyOchranyDat`, který text zásad načítá ze serveru provozovatele (`GET /api/v1/app/privacy`); při chybě nebo u serveru bez této služby ukáže příčinu, krátký obecný text `privacyPolicyText` a Zkusit znovu. Popisky dlaždice Souhlasy a soukromí dat jsou od commitu `ba77f0fde` (17. 11. 2026, rovněž v APK 1.47.0+63) z ARB v jazyce aplikace, česky beze změny. APK 1.46.2+62 (nainstalované 17. 11. 2026) ukazuje v dialogu Nastavení pevný text zásad `privacyPolicyText` a popisky dlaždice Souhlasy pevně česky.

**Vedlejší účinky:** Registruje navigace a podřízené ovládání.

**Chyby a meze:** Původní ID obsluh zůstávají; jedenáct posunutých vnořených obsluh má explicitní alias aktuálního názvu.

**Současný kód** (HEAD `472c9978d`): Seznam vkládá i dlaždice Vzhled (`AppearanceModeTile`), server (`_ServerTile`), pruh karantény a import neodeslaných (i ve vydaném APK 1.44.0+58). Zkouška alarmu (`ZkouskaAlarmuTile`), ID aplikace a Nahlásit problém jsou v repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026 (ne v předchozím 1.44.0+58).

**Volající a návaznosti:** BlocBuilder.builder.

**Čas a souběh:** Synchronní sestavení. Nové klepnutí otevře samostatnou stránku a její Cubit darování.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.

**Rozsah NS-1:** aktuální změna obálky seznamu je posouzena samostatně; dřívější F9, logout a ostatní podřízené komponenty tím nedostávají nový blanket přezkum.

<a id="_settingsviewbuildbuilder1reduce1"></a>

<a id="symbol-6e0217400d204ffd"></a>
### `NastaveniSeznam.spodniOdsazeni.@reduce:1`

`SYMBOL-6e0217400d204ffd` · `callback` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:33` · rozsah 33–33

```dart
(a, b) => a > b ? a : b
```

Jde o anonymní roli v konkrétním místě volání, nikoli o pojmenovanou deklaraci nové veřejné funkce.

**Účel:** Vybere větší ze dvou průběžně porovnávaných insetů.

**Vstupy a defaulty:** a a b: hodnoty typu double odvozené z třípoložkového seznamu bottom insetů MediaQuery; nejsou zde nově čteny z kontextu.

**Výsledek:** a při a>b, jinak b; při rovnosti tedy vrátí b.

**Postup a větve:** Jedno porovnání. Vnější reduce jej pro tři hodnoty použije dvakrát; přídavek 96 je až ve spodniOdsazeni mimo tento callback.

**Možné účinky při volání:** Čistá synchronní role bez IO, ukládání nebo změny children.

**Chyby a meze:** Nevyhledává MediaQuery, nevaliduje číselné hodnoty a není samostatným výpočtem odsazení celé stránky.

**Volající a souvislosti:** NastaveniSeznam.spodniOdsazeni. Stejný výraz byl dříve inline v SettingsView builderu; jeho identita zůstává zachována.

**Čas a souběh:** Synchronní callback bez stavu a cache.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

**Stabilní identita:** původní `_SettingsView.build.@builder:1.@reduce:1` v settings_page.dart je historický alias. Současná role je v nastaveni_seznam.dart:33. Přesun nevytváří druhý reducer ani nové pravidlo výběru maxima; starý přídavek 16 byl mimo callback a současný přídavek 96 je také mimo něj.

<a id="symbol-64c9ada47a269905"></a>
### `_SettingsView.build.@builder:1.@onTap:1`

**ID:** `SYMBOL-64c9ada47a269905` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:115–115`

```dart
()
```

Otevře editor rozložení přehledu.

**Vstupy, výsledek, účinky a meze:** Předá context openDashboardLayoutEditor, Future záměrně nečeká. Uložení editoru je samostatná cesta; kliknutí ho samo nepotvrzuje.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-8cab5c5ce16373de"></a>
### `_SettingsView.build.@builder:1.@onTap:2`

**ID:** `SYMBOL-8cab5c5ce16373de` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:193–193`

```dart
()
```

Přejde z Nastavení do souhlasů.

**Vstupy, výsledek, účinky a meze:** context.push /consents ponechá stránku v navigační historii. Žádný souhlas se kliknutím nepřijímá ani neodvolává.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-18111dba82cf59f7"></a>
### `_SettingsView.build.@builder:1.@onTap:3`

**ID:** `SYMBOL-18111dba82cf59f7` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:214–214`

```dart
()
```

Otevře stránku Moje data a účet.

**Vstupy, výsledek, účinky a meze:** context.push /my-data; export, deaktivace a výmaz se tím nespouštějí.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:4`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-bolus-info"></a>
<a id="symbol-72c8a29fdb3c1c80"></a>
### `_SettingsView.build.@builder:1.@onTap:4`

**ID:** `SYMBOL-72c8a29fdb3c1c80` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:264–288`

```dart
()
```

Otevře informační vysvětlení metody bolusu.

**Vstupy, výsledek, účinky a meze:** showDialog\<void> bez čekání na výsledek; nejde o volbu algoritmu nebo změnu parametrů dávky. Text pochází z lokalizace.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:5`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-bolus-info-content"></a>
<a id="symbol-a6525651556c3ddc"></a>
### `_SettingsView.build.@builder:1.@onTap:4.@builder:1`

**ID:** `SYMBOL-a6525651556c3ddc` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:267–286`

```dart
(ctx)
```

Sestaví rolovatelný dialog čtyř vysvětlení bolusu.

**Vstupy, výsledek, účinky a meze:** Zobrazuje Midi, Classic, prioritu ISF a prioritu ICR v daném pořadí. Jediná akce zavře dialog. Zkrácený text nenahrazuje implementaci kalkulačky.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:5.@builder:1`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-bolus-info-close"></a>
<a id="symbol-ce5e50b90ac6d08d"></a>
### `_SettingsView.build.@builder:1.@onTap:4.@builder:1.@onPressed:1`

**ID:** `SYMBOL-ce5e50b90ac6d08d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:282–282`

```dart
()
```

Zavře dialog metody bolusu.

**Vstupy, výsledek, účinky a meze:** Navigator.pop používá dialogový ctx, bez návratových dat a bez zápisu nastavení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:5.@builder:1.@onPressed:1`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-privacy-text"></a>
<a id="symbol-3c940acce2531c6b"></a>
### `_SettingsView.build.@builder:1.@onTap:5`

**ID:** `SYMBOL-3c940acce2531c6b` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:295–295`

```dart
()
```

Otevře text zásad ochrany soukromí.

**Vstupy, výsledek, účinky a meze:** Od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) volá `ukazZasadyOchranyDat(context)`: dialog s textem zásad ze serveru provozovatele (`GET /api/v1/app/privacy`), při chybě s příčinou, krátkým obecným textem a Zkusit znovu. Nevyžaduje nový souhlas a nemění sdílení dat. APK 1.46.2+62 (nainstalované 17. 11. 2026) otevře přímo `showDialog` s pevným textem `privacyPolicyText`. Přesnost textu je oddělená od aktuálního chování úložišť.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:6`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-privacy-content"></a>
<a id="symbol-6252257eaf3987cf"></a>
### `_SettingsView.build.@builder:1.@onTap:5.@builder:1`

**ID:** `SYMBOL-6252257eaf3987cf` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:295–308`

```dart
(ctx)
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí pro APK 1.46.2+62 (zdroj `7b0b6e029`, nainstalované 17. 11. 2026) a revize před commitem `8f1f03814`: zobrazí `privacyPolicyText` v rolovatelném dialogu s nadpisem lokalizovaným aplikací a zavíracím popiskem z MaterialLocalizations, bez vzdálené stránky. Commit `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) přesunul dialog do funkce `ukazZasadyOchranyDat` v `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart`, která text zásad načítá ze serveru. Nástupce zatím nemá vlastní kartu. ID zůstává kvůli dohledatelnosti.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:6.@builder:1`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-privacy-close"></a>
<a id="symbol-ada27ba70d6c388c"></a>
### `_SettingsView.build.@builder:1.@onTap:5.@builder:1.@onPressed:1`

**ID:** `SYMBOL-ada27ba70d6c388c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:302–302`

```dart
()
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí pro APK 1.46.2+62 (zdroj `7b0b6e029`, nainstalované 17. 11. 2026) a revize před commitem `8f1f03814`: zavře zobrazené zásady přes Navigator.pop s dialogovým ctx; odvolání souhlasů se provádí jinde. Commit `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) přesunul dialog do funkce `ukazZasadyOchranyDat` v `mobile/lib/presentation/widgets/zasady_ochrany_dat_obsah.dart`, která text zásad načítá ze serveru. Nástupce zatím nemá vlastní kartu. ID zůstává kvůli dohledatelnosti.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:6.@builder:1.@onPressed:1`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-chart-range"></a>
<a id="symbol-ce87c81fedf19b12"></a>
### `_SettingsView.build.@builder:1.@onTap:6`

**ID:** `SYMBOL-ce87c81fedf19b12` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:302–314`

```dart
()
```

Otevře výběr výchozí délky grafu.

**Vstupy, výsledek, účinky a meze:** Nabízí řetězcové klíče 3/12/24 a označí současné hodiny. Používá společný _showPicker; uzavření panelu nepotvrzuje dokončený zápis.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:7`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-chart-range-select"></a>
<a id="symbol-c331a68e14fb6c08"></a>
### `_SettingsView.build.@builder:1.@onTap:6.@onSelected:1`

**ID:** `SYMBOL-c331a68e14fb6c08` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:311–313`

```dart
(v)
```

Převede zvolený klíč grafu na počet hodin a předá jej Cubitu.

**Vstupy, výsledek, účinky a meze:** int.parse(v) a setDefaultChartRangeHours; pouze nabídka omezuje hodnoty na 3/12/24. Nesprávný řetězec by vyhodil, není zde vlastní validace.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:7.@onSelected:1`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="ui-settings-diagnostics"></a>
<a id="symbol-3c6092e25fce80e3"></a>
### `_SettingsView.build.@builder:1.@onTap:7`

**ID:** `SYMBOL-3c6092e25fce80e3` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:334–334`

```dart
()
```

Přejde do diagnostiky a exportu logů.

**Vstupy, výsledek, účinky a meze:** context.push /diagnostics. Kliknutí samo žádné logy neexportuje ani neposílá; popisek o neobsahování citlivých dat není důkaz sanitizace.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

**Aktuální lexikální název při F9 přezkumu:** `_SettingsView.build.@builder:1.@onTap:8`. Původní ID, kanonický název a role stejné akce zůstávají zachované.

<a id="symbol-2b02bf2ebfc9bc0d"></a>
### `_SectionHeader`

**ID:** `SYMBOL-2b02bf2ebfc9bc0d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:380–401`

```dart
class _SectionHeader
```

Vykresluje názvy skupin nastavení stejným stylem.

**Vstupy, výsledek, účinky a meze:** Bez vlastního stavu nebo akcí; používá současný barevný akcent.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-fe32278071f836a8"></a>
### `_SectionHeader.new`

**ID:** `SYMBOL-fe32278071f836a8` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:381–381`

```dart
const _SectionHeader({required this.title})
```

Uloží požadovaný nadpis sekce.

**Vstupy, výsledek, účinky a meze:** Povinný String title; nepřekládá jej, lokalizovanou hodnotu dodává rodič.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-73a49ec25893f4d7"></a>
### `_SectionHeader.build`

**ID:** `SYMBOL-73a49ec25893f4d7` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:385–400`

```dart
Widget build(BuildContext context)
```

Zobrazí nadpis velkými písmeny a s odsazením.

**Vstupy, výsledek, účinky a meze:** title.toUpperCase, velikost 12, zvýraznění AccentPalette. Výsledkem Padding/Text, žádné vedlejší datové účinky.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-931a6c79a1725103"></a>
### `_LanguageTile`

**ID:** `SYMBOL-931a6c79a1725103` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:405–430`

```dart
class _LanguageTile
```

Samostatná položka stránky pro volbu jazyka rozhraní.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-46a019473f71aeed"></a>
### `_LanguageTile.new`

**ID:** `SYMBOL-46a019473f71aeed` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:406–406`

```dart
const _LanguageTile({required this.state})
```

Vytvoří položku pro volbu jazyka rozhraní.

**Vstupy, výsledek, účinky a meze:** Povinný SettingsState s language. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c2955b9bc385640a"></a>
### `_LanguageTile.build`

**ID:** `SYMBOL-c2955b9bc385640a` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:412–429`

```dart
Widget build(BuildContext context)
```

Zobrazí známý český, anglický nebo slovenský název jazyka a nabídne výběr.

**Vstupy, výsledek, účinky a meze:** Neznámý kód zobrazí přímo state.language; získá Cubit z context. Aktuální hodnota je snímek stavu, nikoli nové čtení úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-7966a65324dc75ee"></a>
### `_LanguageTile.build.@onTap:1`

**ID:** `SYMBOL-7966a65324dc75ee` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:421–427`

```dart
()
```

Otevře výběr cs/en/sk a předá uložení jazyka Cubitu.

**Vstupy, výsledek, účinky a meze:** Pevná mapa Čeština/English/Slovenčina, selected=state.language, onSelected=setLanguage. Neznámá současná volba nebude mít označenou položku.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-01f97dfff5e312b9"></a>
### `_GlucoseUnitTile`

**ID:** `SYMBOL-01f97dfff5e312b9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:442–465`

```dart
class _GlucoseUnitTile
```

Samostatná položka stránky pro volbu zobrazovací jednotky glykémie.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-b6114b0fdaec0ee1"></a>
### `_GlucoseUnitTile.new`

**ID:** `SYMBOL-b6114b0fdaec0ee1` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:443–443`

```dart
const _GlucoseUnitTile({required this.state})
```

Vytvoří položku pro volbu zobrazovací jednotky glykémie.

**Vstupy, výsledek, účinky a meze:** Povinný SettingsState s glucoseUnit. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-b1a098fc6b22171c"></a>
### `_GlucoseUnitTile.build`

**ID:** `SYMBOL-b1a098fc6b22171c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:447–464`

```dart
Widget build(BuildContext context)
```

Ukáže současnou zobrazovací jednotku a vstup do jejího výběru.

**Vstupy, výsledek, účinky a meze:** Text state.glucoseUnit; nejde o převod uložených měření. Používá lokalizovaný název z průvodce.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-5b66bfb8bdd7f28e"></a>
### `_GlucoseUnitTile.build.@onTap:1`

**ID:** `SYMBOL-5b66bfb8bdd7f28e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:456–462`

```dart
()
```

Nabídne dvě podporované jednotky zobrazení.

**Vstupy, výsledek, účinky a meze:** mmol/L a mg/dL předává setGlucoseUnit. Vlastní číselný převod zde neprobíhá a panel na dokončení Future nečeká.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-64b155aa56adb6b9"></a>
### `_CgmSmoothingTile`

**ID:** `SYMBOL-64b155aa56adb6b9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:469–487`

```dart
class _CgmSmoothingTile
```

Samostatná položka stránky pro přepínač vyhlazování CGM grafu.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-784282d91b79f01b"></a>
### `_CgmSmoothingTile.new`

**ID:** `SYMBOL-784282d91b79f01b` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:470–470`

```dart
const _CgmSmoothingTile({required this.state})
```

Vytvoří položku pro přepínač vyhlazování CGM grafu.

**Vstupy, výsledek, účinky a meze:** Povinný SettingsState s cgmSmoothingEnabled. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-aa13fba7828854b3"></a>
### `_CgmSmoothingTile.build`

**ID:** `SYMBOL-aa13fba7828854b3` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:474–486`

```dart
Widget build(BuildContext context)
```

Propojí přepínač kreslení křivky se stavem a ukládáním v Cubitu.

**Vstupy, výsledek, účinky a meze:** SwitchListTile čte cgmSmoothingEnabled, onChanged=setCgmSmoothingEnabled. Nezpracovává měření ani neposkytuje klinický filtr.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-318473a5685550f5"></a>
### `_BiometricAuthTile`

**ID:** `SYMBOL-318473a5685550f5` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:495–513`

```dart
class _BiometricAuthTile
```

Samostatná položka stránky pro přepínač možnosti biometrického přihlášení.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-26d94929566d7eb9"></a>
### `_BiometricAuthTile.new`

**ID:** `SYMBOL-26d94929566d7eb9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:496–496`

```dart
const _BiometricAuthTile({required this.state})
```

Vytvoří položku pro přepínač možnosti biometrického přihlášení.

**Vstupy, výsledek, účinky a meze:** Povinný SettingsState s biometricAuthEnabled. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-d4dcdc09a971b98a"></a>
### `_BiometricAuthTile.build`

**ID:** `SYMBOL-d4dcdc09a971b98a` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:500–512`

```dart
Widget build(BuildContext context)
```

Propojí přepínač biometrického přihlášení s místní preferencí.

**Vstupy, výsledek, účinky a meze:** SwitchListTile čte biometricAuthEnabled a volá setter. Nekontroluje dostupný senzor, nevyvolá autentizační dialog a samo neukládá přihlašovací údaje.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-485f05c5ba6ebf64"></a>
### `_RerunWizardTile`

**ID:** `SYMBOL-485f05c5ba6ebf64` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:517–535`

```dart
class _RerunWizardTile
```

Samostatná položka stránky pro opětovné otevření průvodce.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-ae7605272d2d15d5"></a>
### `_RerunWizardTile.new`

**ID:** `SYMBOL-ae7605272d2d15d5` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:518–518`

```dart
const _RerunWizardTile({required this.l10n})
```

Vytvoří položku pro opětovné otevření průvodce.

**Vstupy, výsledek, účinky a meze:** Povinný AppLocalizations l10n. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-5c4fe6e840513d89"></a>
### `_RerunWizardTile.build`

**ID:** `SYMBOL-5c4fe6e840513d89` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:522–534`

```dart
Widget build(BuildContext context)
```

Zobrazí položku znovuspuštění průvodce.

**Vstupy, výsledek, účinky a meze:** Lokalizovaný název a ikona restartu; načte SettingsCubit a připojí callback. Žádná druhá potvrzovací otázka.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c39121a35f97ce40"></a>
### `_RerunWizardTile.build.@onTap:1`

**ID:** `SYMBOL-c39121a35f97ce40` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:529–532`

```dart
()
```

Nejprve resetuje značky průvodce a potom přejde na jeho začátek.

**Vstupy, výsledek, účinky a meze:** await cubit.resetWizard; pouze mounted context.go /wizard. Výjimka zabrání navigaci a nemá místní chybový dialog; zdravotní data tato metoda přímo nemaže.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-8caee44d596d34f9"></a>
### `_LogoutTile`

**ID:** `SYMBOL-8caee44d596d34f9` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:632–657`

```dart
class _LogoutTile
```

Samostatná položka stránky pro vstup do potvrzeného odhlášení.

**Vstupy, výsledek, účinky a meze:** Stateless komponenta; řídicí akci získává z nadřazeného SettingsCubit. Sama nevlastní úložiště.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-9ba8a636b414885d"></a>
### `_LogoutTile.new`

**ID:** `SYMBOL-9ba8a636b414885d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:633–633`

```dart
const _LogoutTile({required this.l10n})
```

Vytvoří položku pro vstup do potvrzeného odhlášení.

**Vstupy, výsledek, účinky a meze:** Povinný AppLocalizations l10n. Konstrukce nezapisuje data a nespouští akci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-f281e7ec3adf4c03"></a>
### `_LogoutTile.build`

**ID:** `SYMBOL-f281e7ec3adf4c03` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:637–656`

```dart
Widget build(BuildContext context)
```

Zobrazí odhlašovací položku výraznou chybovou barvou.

**Vstupy, výsledek, účinky a meze:** Lokalizovaný text a SettingsCubit; skutečná akce je za potvrzovacím dialogem. Není zde příznak probíhajícího odhlašování.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-e84789d61416177a"></a>
### `_LogoutTile.build.@onTap:1`

**ID:** `SYMBOL-e84789d61416177a` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:647–654`

```dart
()
```

Po kladném potvrzení vyčká na volání odhlášení a při stále otevřené stránce přejde k přihlášení.

**Vstupy, výsledek, účinky a meze:** Potvrzovací wrapper vrací `Future<bool>`; pro `false` obsluha ihned skončí. Neurčitý výsledek vnitřního dialogu wrapper převádí na `false`. Pro `true` a platné `context.mounted` vyčká na `SettingsCubit.logout()` typu `Future<void>` a při stále platném kontextu otevře `/login`. Samotný callback nemá výslovnou návratovou anotaci; cílem `ListTile.onTap` je `GestureTapCallback`, tedy `void Function()`. Chyba nemá místní `catch` ani vlastní zobrazení. Normální dokončení volání není samostatným důkazem změny identity nebo dokončeného úklidu účtu; implementace odhlášení se tímto přezkumem neobnovuje.

**Rozsah ověření k 6. 11. 2026:** Aktuálně přečten je jen malý volající a potřebné typové deklarace. Tělo potvrzovacího dialogu je převzato z dříve přijatého shodného zdroje; skutečné odhlášení ani přenos dat se znovu neprováděly. Starší důkazy implementace zůstávají datované ke své revizi.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0d277d1cfc0ab44a"></a>
### `_VersionFooter`

**ID:** `SYMBOL-0d277d1cfc0ab44a` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:661–666`

```dart
class _VersionFooter
```

Dolní zobrazení čísla sestavení s vývojovou akcí.

**Vstupy, výsledek, účinky a meze:** Stateful pouze kvůli počítání klepnutí. Akce buildem odstraněna mimo kDebugMode; běžný release ji nemá.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-aa4d185b92268f28"></a>
### `_VersionFooter.new`

**ID:** `SYMBOL-aa4d185b92268f28` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:662–662`

```dart
const _VersionFooter()
```

Vytvoří patičku verze bez parametrů.

**Vstupy, výsledek, účinky a meze:** Const widget; číslo bere z AppBuildInfo.display, nikoli ze serverové nabídky novějšího APK.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-14ec333b66bfc56b"></a>
### `_VersionFooter.createState`

**ID:** `SYMBOL-14ec333b66bfc56b` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:664–665`

```dart
State<_VersionFooter> createState()
```

Vytvoří stav počítající klepnutí na číslo verze.

**Vstupy, výsledek, účinky a meze:** Vrací novou _VersionFooterState s nulovým čítačem. Žádná persistence mezi novými instancemi.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-d5b561599b5e0526"></a>
### `_VersionFooterState`

**ID:** `SYMBOL-d5b561599b5e0526` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:668–716`

```dart
class _VersionFooterState
```

Drží počet debug klepnutí během života patičky.

**Vstupy, výsledek, účinky a meze:** Požadováno 7; bez časového limitu mezi klepnutími. Kromě navigace neukládá nastavení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0394e572dca65dd7"></a>
### `_VersionFooterState.build`

**ID:** `SYMBOL-0394e572dca65dd7` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:672–715`

```dart
Widget build(BuildContext context)
```

Zobrazí číslo verze a pouze v debug sestavení připojí akci.

**Vstupy, výsledek, účinky a meze:** Text GlucoBite v + AppBuildInfo.display; onTap null při !kDebugMode. Nelze odvodit dostupnost debug stránky v release z existence callbacku.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-ee290bc6f96e25a4"></a>
### `_VersionFooterState.build.@callback:1`

**ID:** `SYMBOL-ee290bc6f96e25a4` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:685–702`

```dart
()
```

Po sedmém debug klepnutí otevře vývojovou stránku.

**Vstupy, výsledek, účinky a meze:** Každé klepnutí inkrementuje;4–6 ukáže anglický odpočet na 1 sekundu;≥7 vynuluje a push /debug. Čítač se nezobrazuje přes setState a mezi klepnutími nevyprší.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-a3755af9447a6c21"></a>
### `_showPicker`

**ID:** `SYMBOL-a3755af9447a6c21` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:727–761`

```dart
Future<void> _showPicker(
  BuildContext context, {
  required String title,
  required Map<String, String> items,
  required String selected,
  required Future<void> Function(String) onSelected,
})
```

Sdílený spodní panel pro jazyk, jednotku a délku grafu.

**Vstupy, výsledek, účinky a meze:** Vstupy context, title, mapa klíč/popisek, selected a asynchronní callback. Vrací Future zavření panelu; ne Future dokončení uložení. Neobsahuje vlastní SafeArea ani rolování.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="ui-e228cced93bd9dc1"></a>
**Otevření dialogu `UI-e228cced93bd9dc1`** (`showModalBottomSheet<void>`, `settings_page.dart:749`, vlastník `_showPicker`): **Spouštěč:** sdílená funkce `_showPicker`, kterou používají dlaždice jazyka, jednotek glykémie a výchozího rozsahu grafu. **Druh a obsah:** `showModalBottomSheet<void>` s titulkem a seznamem voleb s přepínači; vybraná volba má zaškrtnutý přepínač. **Účinek:** klepnutí zavolá `onSelected(klíč)` bez čekání a list zavře. **Zrušení:** zavření listu nic nemění.

<a id="symbol-5b12a63ec005d113"></a>
### `_showPicker.@builder:1`

**ID:** `SYMBOL-5b12a63ec005d113` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:736–759`

```dart
(_)
```

Sestaví nadpis a seznam všech nabízených hodnot.

**Vstupy, výsledek, účinky a meze:** Column s minimální výškou podle obsahu; používá Theme rodičovského context. Nečte aktualizované úložiště během otevření.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-142f923e55cdd5a0"></a>
### `_showPicker.@builder:1.@map:1`

**ID:** `SYMBOL-142f923e55cdd5a0` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:744–755`

```dart
(e)
```

Převede záznam mapy na řádek volby s rádiovou ikonou.

**Vstupy, výsledek, účinky a meze:** Klíč porovná se zachyceným selected, popisek e.value. Zvolená hodnota je stále kliknutelná a znovu vyvolá callback.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c7701765dd821219"></a>
### `_showPicker.@builder:1.@map:1.@onTap:1`

**ID:** `SYMBOL-c7701765dd821219` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:751–754`

```dart
()
```

Předá vybraný klíč a ihned zavře panel.

**Vstupy, výsledek, účinky a meze:** onSelected(e.key) se nečeká; potom Navigator.pop rodičovského context. Asynchronní chyba uložení se zde nezachytí; zavřený panel není potvrzením persistence.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-efc287170effd5dd"></a>
### `bgMonitorErrorLabel`

**ID:** `SYMBOL-efc287170effd5dd` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:765–838`

```dart
String bgMonitorErrorLabel(String? code)
```

Překládá strojový kód poslední chyby monitorování na český popisek.

**Vstupy, výsledek, účinky a meze:** null→prázdný text; pevné kódy pro LLU, token, obecnou exception a pull serveru; prefixy server_http_/llu_http_/push_http_ doplní zbytek bez validace. Neznámý kód vrátí původní. exception se nazývá výpadek sítě, což samo nedokazuje příčinu.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Přibyly kódy přímého čtení Dexcom Share z telefonu: `dexcom_odmitnuto`, `dexcom_zamek`, `dexcom_429`, `dexcom_odklad`, `dexcom_sit`, `dexcom_no_data`, `dexcom_relace`, `dexcom_parse` a `dexcom_exception` (společný text) a `dexcom_ucet_zmenen`. Prefix `dexcom_http_` doplní kód. Každý má českou větu s důvodem. Text `dexcom_odmitnuto` radí v repozitáři od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) zkontrolovat přihlášení „(Menu → Senzor)“; starší APK 1.46.0+60 má ještě „(Nastavení → Senzory)“.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-47e551c0e941ec0c"></a>
### `_BackgroundMonitoringTile`

**ID:** `SYMBOL-47e551c0e941ec0c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:840–846`

```dart
class _BackgroundMonitoringTile
```

Samostatně zjišťuje stav služby, přání monitorovat a zdravotní stav přenosu.

**Vstupy, výsledek, účinky a meze:** Stateful dlaždice nezávislá na SettingsState. Obsahuje také oprávnění, obnovu nastavení a stavové časy.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-d8e36064adbf14bb"></a>
### `_BackgroundMonitoringTile.new`

**ID:** `SYMBOL-d8e36064adbf14bb` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:841–841`

```dart
const _BackgroundMonitoringTile()
```

Vytvoří dlaždici monitorování bez parametrů.

**Vstupy, výsledek, účinky a meze:** Const widget; zjišťování stavu začne až v initState podřízeného stavu.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-5d506482adb1d7be"></a>
### `_BackgroundMonitoringTile.createState`

**ID:** `SYMBOL-5d506482adb1d7be` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:843–845`

```dart
State<_BackgroundMonitoringTile> createState()
```

Vytvoří místní stav monitorovacího panelu.

**Vstupy, výsledek, účinky a meze:** Nová _BackgroundMonitoringTileState; počáteční running/enabled=false a health=null nejsou výsledek měření systému.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-fe56e0c24f9fa066"></a>
### `_BackgroundMonitoringTileState`

**ID:** `SYMBOL-fe56e0c24f9fa066` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:848–1250`

```dart
class _BackgroundMonitoringTileState
```

Vlastní snímek monitorování a periodickou obnovu panelu.

**Vstupy, výsledek, účinky a meze:** Drží running, enabled, health a Timer. Zruší časovač při dispose; běžící požadavky neruší, jejich zápis chrání mounted. Chybí zámek a generace požadavku.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0841db89c4b0c9d0"></a>
### `_BackgroundMonitoringTileState.initState`

**ID:** `SYMBOL-0841db89c4b0c9d0` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:862–870`

```dart
void initState()
```

Spustí první načtení stavu a obnovu každých 15 sekund.

**Vstupy, výsledek, účinky a meze:** Volá super a _loadStatus bez await, registruje Timer.periodic. Interval je perioda panelu, nikoli záruka nového CGM cyklu.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0e1302fc9b96d429"></a>
### `_BackgroundMonitoringTileState.initState.@periodic:1`

**ID:** `SYMBOL-0e1302fc9b96d429` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:868–868`

```dart
(_)
```

Vyvolá další načtení stavu při tiknutí časovače.

**Vstupy, výsledek, účinky a meze:** Argument Timer se nepoužije. Vrácený Future _loadStatus se nečeká; pomalejší načítání se může překrýt s dalším.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-52657eb3a6137378"></a>
### `_BackgroundMonitoringTileState.dispose`

**ID:** `SYMBOL-52657eb3a6137378` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:872–876`

```dart
void dispose()
```

Ukončí periodické obnovování při opuštění widgetu.

**Vstupy, výsledek, účinky a meze:** Zruší dostupný Timer a volá super.dispose. Nepřerušuje monitorovací službu ani již zahájené async čtení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0ac9f84953ed7980"></a>
### `_BackgroundMonitoringTileState._loadStatus`

**ID:** `SYMBOL-0ac9f84953ed7980` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:878–895`

```dart
Future<void> _loadStatus()
```

Sekvenčně načte běh služby, zapnutí monitorování a diagnostický snímek.

**Vstupy, výsledek, účinky a meze:** Po všech await při mounted jediný setState. Nemá catch ani kontrolu stáří požadavku; chyba ponechá předchozí obraz, pozdní starší běh může přepsat novější. Skutečné isEnabled chyby vrací false, isRunning/getHealthSnapshot nemají celoplošný catch.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-83e5febaf44d0fc6"></a>
### `_BackgroundMonitoringTileState._loadStatus.@setState:1`

**ID:** `SYMBOL-83e5febaf44d0fc6` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:889–893`

```dart
()
```

Společně přiřadí tři právě získané hodnoty panelu.

**Vstupy, výsledek, účinky a meze:** Zachycené running/enabled/health; pouze místní UI stav. Hodnoty však pocházejí ze tří sekvenčních čtení, nikoli z jednoho atomického snímku.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c3611bb872f146bc"></a>
### `_BackgroundMonitoringTileState._ago`

**ID:** `SYMBOL-c3611bb872f146bc` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:897–905`

```dart
String _ago(AppLocalizations l10n, DateTime? t)
```

Formátuje stáří diagnostického času do stručného popisku.

**Vstupy, výsledek, účinky a meze:** null→pomlčka; budoucnost nebo méně než celá minuta→právě teď; do 60min celé minuty, do 24h celé hodiny, jinak celé dny. Používá čas telefonu, bez korekce posunu hodin.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-33d02d192f756a3c"></a>
### `_BackgroundMonitoringTileState._cgmStale`

**ID:** `SYMBOL-33d02d192f756a3c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:907–915`

```dart
bool _cgmStale(BgMonitorHealth h)
```

Určí červené zvýraznění starého měření v panelu.

**Vstupy, výsledek, účinky a meze:** Čte lastReadingAt, nikoli poslední HTTP úspěch. null→false, stáří přísně nad 20min→true, přesně 20min nebo budoucnost→false. Provozní práh zobrazení, ne klinické doporučení ani nastavitelný alarm ztráty signálu.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-bf88283d24851bc3"></a>
### `_BackgroundMonitoringTileState._errorLabel`

**ID:** `SYMBOL-bf88283d24851bc3` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:917–918`

```dart
String _errorLabel(String? code)
```

Deleguje překlad chyby na společný bgMonitorErrorLabel.

**Vstupy, výsledek, účinky a meze:** Nullable kód→String. Umožňuje panelu používat stejnou interpretaci; nic neloguje ani nezjišťuje ze sítě.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-04e8bb57dff4ee89"></a>
### `_BackgroundMonitoringTileState.build`

**ID:** `SYMBOL-04e8bb57dff4ee89` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:920–1132`

```dart
Widget build(BuildContext context)
```

Sestaví přepínač, oprávnění, obnovu a diagnostické časy.

**Vstupy, výsledek, účinky a meze:** Přepínač čte enabled; ikona šedá (`gb.text3`) při vypnutí, zelená (`gb.good`) při enabled+running, oranžová (`gb.warn`) při enabled bez běhu; předchozí APK 1.44.0+58 má pevné barvy. Oprávnění oznámení/baterie a health se ukazují jen při running; banner obnovy a ExactAlarmStatusRow vždy. Green service není důkaz dat.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="ui-3b7afa9cf98f0a10"></a>
**Otevření dialogu `UI-3b7afa9cf98f0a10`** (`showDialog<void>`, `settings_page.dart:970`, vlastník `_BackgroundMonitoringTileState.build`): **Spouštěč:** zapnutí přepínače monitorování na pozadí (`_BackgroundMonitoringTileState.build`, `onChanged`), když po `startService()` systém neuvádí výjimku z optimalizace baterie. **Druh a obsah:** `showDialog<void>` s `barrierDismissible: false` „🔋 Důležité nastavení“: bez vypnuté optimalizace baterie Android sledování v noci ukončí, v dalším kroku se má vybrat „Neomezeno“ nebo „Neoptimalizovat“. **Volby:** „Později“ jen zavře, „Otevřít nastavení“ zavře a otevře nastavení aplikace (`openAppSettings`). **Účinek:** služba už běží bez ohledu na volbu. Po dialogu se znovu načte stav a pošle tep na server.

<a id="symbol-95d08c44312c809d"></a>
### `_BackgroundMonitoringTileState.build.@onChanged:1`

**ID:** `SYMBOL-95d08c44312c809d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:946–1005`

```dart
(v)
```

Zapne nebo vypne monitorování a obnoví stav i provozní tep.

**Vstupy, výsledek, účinky a meze:** Při true await startService, dotaz baterie a případný dialog; při false stopService(vypnulUzivatel:true). Potom await _loadStatus a sendHeartbeatNow. Bez blokace dvojího klepnutí a bez místního catch; chyba dřívějšího kroku přeskočí pozdější.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-240c90d64daf9256"></a>
### `_BackgroundMonitoringTileState.build.@onChanged:1.@builder:1`

**ID:** `SYMBOL-240c90d64daf9256` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:958–988`

```dart
(ctx)
```

Vysvětlí požadovanou změnu optimalizace baterie po zapnutí služby.

**Vstupy, výsledek, účinky a meze:** Dialog nelze zavřít klepnutím mimo něj, nabízí Později/Otevřít nastavení. Text o jistém nočním ukončení je text aplikace, nikoli doložená predikce chování všech telefonů.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-1f6b1ae7fa4dcdc5"></a>
### `_BackgroundMonitoringTileState.build.@onChanged:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-1f6b1ae7fa4dcdc5` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:974–974`

```dart
()
```

Odloží systémové nastavení baterie.

**Vstupy, výsledek, účinky a meze:** Navigator.pop dialogového ctx; neruší již provedené startService. Obsluha přepínače potom pokračuje obnovou a tepem.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-a29caabdaef08b60"></a>
### `_BackgroundMonitoringTileState.build.@onChanged:1.@builder:1.@onPressed:2`

**ID:** `SYMBOL-a29caabdaef08b60` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:978–981`

```dart
()
```

Zavře vysvětlení a otevře systémové nastavení aplikace.

**Vstupy, výsledek, účinky a meze:** Nejprve pop(ctx), pak await openAppSettings. Neuděluje výjimku baterie automaticky; čekání na zavřený dialog není čekáním na návrat ze systému.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-630b14a0812acb7d"></a>
### `_BackgroundMonitoringTileState.build.@builder:1`

**ID:** `SYMBOL-630b14a0812acb7d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1014–1055`

```dart
(ctx, snap)
```

Vyhodnotí Future povolení oznámení pro běžící službu.

**Vstupy, výsledek, účinky a meze:** Při neběžící službě nebo granted se skryje. Chybějící data i chyba Future se přes ??false zobrazí stejně jako zákaz; neodlišuje načítání/neznámo. Obsahuje tlačítko Povolit.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-e72c3ebb9aae8fda"></a>
### `_BackgroundMonitoringTileState.build.@builder:1.@onPressed:1`

**ID:** `SYMBOL-e72c3ebb9aae8fda` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1039–1043`

```dart
()
```

Vyžádá oprávnění oznámení a vynutí nové sestavení řádku.

**Vstupy, výsledek, účinky a meze:** await requestNotificationPermission, potom setState bez mounted kontroly. Pokud už widget zanikl, hrozí volání na zrušený State; skutečný Flutter průchod nebyl testován.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0f44f47fe4e6b607"></a>
### `_BackgroundMonitoringTileState.build.@builder:1.@onPressed:1.@setState:1`

**ID:** `SYMBOL-0f44f47fe4e6b607` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1042–1042`

```dart
()
```

Vynutí nové získání permission Future bez změny polí.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo; účinek je přestavění UI rodiče. Samotné přestavení nedokládá udělené oprávnění.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c74f2d8bfa3b9243"></a>
### `_BackgroundMonitoringTileState.build.@builder:2`

**ID:** `SYMBOL-c74f2d8bfa3b9243` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1065–1112`

```dart
(ctx, snap)
```

Ukáže stav výjimky optimalizace baterie při běžící službě.

**Vstupy, výsledek, účinky a meze:** Chybějící/failed snapshot se pokládá za false. Granted barví zeleně, jinak červeně a nabídne Opravit. Text „sledování bude spolehlivé“ přesahuje samotný ověřený údaj o oprávnění.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-cd5e8724e0f35fc6"></a>
### `_BackgroundMonitoringTileState.build.@builder:2.@onPressed:1`

**ID:** `SYMBOL-cd5e8724e0f35fc6` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1097–1100`

```dart
()
```

Otevře systémové nastavení aplikace z varování baterie.

**Vstupy, výsledek, účinky a meze:** await openAppSettings a prázdné setState bez mounted. Bool úspěchu otevření se nekontroluje, čekání není potvrzením udělení výjimky.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-90c9aa5a733d6591"></a>
### `_BackgroundMonitoringTileState.build.@builder:2.@onPressed:1.@setState:1`

**ID:** `SYMBOL-90c9aa5a733d6591` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1099–1099`

```dart
()
```

Vynutí nové zjištění a vykreslení stavu baterie.

**Vstupy, výsledek, účinky a meze:** Prázdné tělo mění pouze požadavek na build. Žádný klíč preference ani systémové nastavení se v něm nemění.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-5d0f5fa961fbfa33"></a>
### `_BackgroundMonitoringTileState._buildHealthInfo`

**ID:** `SYMBOL-5d0f5fa961fbfa33` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1134–1249`

```dart
Widget _buildHealthInfo(AppLocalizations l10n)
```

Zobrazí měření, tři typy cyklů, poslední push a případnou chybu.

**Vstupy, výsledek, účinky a meze:** null/!hasActivity→čekání na první data. Jinak lastReadingAt zvlášť chybí/stáří>20min/čerstvé; cykly FGS, WM, popředí a lastPushSuccessAt přes _ago. Chyba jen při hasError. Snímek s pouhým kódem bez časové aktivity skončí ve větvi čekání.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-70cb6065a5269dc2"></a>
### `_TestNotificationTile`

**ID:** `SYMBOL-70cb6065a5269dc2` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1269–1301`

```dart
class _TestNotificationTile
```

Nabízí jednu zkoušku obecné notifikační cesty.

**Vstupy, výsledek, účinky a meze:** Stateless, nevlastní stav rozpracované akce; opakované klepnutí není blokované. Není to test nízkého alarmového kanálu.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-431ca011df2df2a1"></a>
### `_TestNotificationTile.new`

**ID:** `SYMBOL-431ca011df2df2a1` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1270–1270`

```dart
const _TestNotificationTile()
```

Vytvoří testovací řádek Nastavení.

**Vstupy, výsledek, účinky a meze:** Const bez parametrů. Konstrukce neposílá notifikaci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-cb515517135fbba6"></a>
### `_TestNotificationTile.build`

**ID:** `SYMBOL-cb515517135fbba6` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1272–1300`

```dart
Widget build(BuildContext context)
```

Zobrazí lokalizovaný název a popis zkoušky.

**Vstupy, výsledek, účinky a meze:** Klíč settings_test_notification_tile; akci vykonává onTap. Podtitulek o důsledku nedoručení testu je širší než zkoušený kanál.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-31218b2489e3d127"></a>
### `_TestNotificationTile.build.@onTap:1`

**ID:** `SYMBOL-31218b2489e3d127` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1280–1298`

```dart
()
```

Pošle test prostřednictvím služby a zobrazí výsledek vyvolání.

**Vstupy, výsledek, účinky a meze:** Před await zachytí ScaffoldMessenger; await sendTestNotification→hláška Odesláno; chyba→debugPrint a hláška s textem chyby. Neověřuje zobrazení/zvuk telefonu a nemá kontrolu zániku messengeru po čekání.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="zkouska-alarmu-tile"></a>
<a id="modul-mobilelibpresentationpagessettingszkouska_alarmu_tiledart-repozitář-nenasazeno"></a>
### Modul `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart` (od APK 1.45.0+59 / 1.46.0+60)

Soubor je v repozitáři (commit `2aef011b2`), v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 ho nemá. V repozitáři `_SettingsView.build` vkládá `const ZkouskaAlarmuTile()` hned za `_TestNotificationTile`; karta `_SettingsView.build` tuto změnu zatím nepopisuje (FIND-D3-975).

<a id="symbol-5b543a8430752678"></a>
### `OdeslatZkouskuAlarmu`

**ID:** `SYMBOL-5b543a8430752678` · **Umístění:** `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart:8–11`

```dart
typedef OdeslatZkouskuAlarmu = Future<String> Function({required String title, required String body})
```

V repozitáři (je i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 to nemá): typ funkce, která pošle zkoušku alarmu a vrátí ID použitého kanálu.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pojmenované title a body. Výsledek: Future\<String>. Postup: Typový alias. Účinky: Žádné. Meze: — Volá: ZkouskaAlarmuTile (v aplikaci BackgroundCgmService.sendTestLowAlarm, v testech náhrada).

**Souvislosti:** [Zkouška v Historii upozornění](historie-a-klepnuti.md#symbol-90253a72eb6b83b2), [metoda služby](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-203f9f4d7a3ade1b"></a>
### `ZkouskaAlarmuTile`

**ID:** `SYMBOL-203f9f4d7a3ade1b` · **Umístění:** `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart:21–57`

```dart
class ZkouskaAlarmuTile extends StatelessWidget
```

V repozitáři (je i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 to nemá): dlaždice Nastavení „Vyzkoušet alarm nízké glykémie“.

**Vstupy, výsledek, účinky a meze:** Vstupy: Pole odeslat. Výsledek: StatelessWidget. Postup: Vykreslí ListTile a při klepnutí pošle zkoušku. Účinky: Žádné při konstrukci. Meze: Nic nového nežádá, žádné oprávnění. Volá: _SettingsView.build hned za _TestNotificationTile (const ZkouskaAlarmuTile()).

**Souvislosti:** [Zkouška v Historii upozornění](historie-a-klepnuti.md#symbol-90253a72eb6b83b2), [metoda služby](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-2ee111493e8ec0a9"></a>
### `ZkouskaAlarmuTile.new`

**ID:** `SYMBOL-2ee111493e8ec0a9` · **Umístění:** `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart:22–25`

```dart
const ZkouskaAlarmuTile({super.key, this.odeslat = BackgroundCgmService.sendTestLowAlarm})
```

V repozitáři (je i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 to nemá): uloží odesílač zkoušky.

**Vstupy, výsledek, účinky a meze:** Vstupy: key, odeslat (výchozí BackgroundCgmService.sendTestLowAlarm). Výsledek: const widget. Postup: Přímé přiřazení. Účinky: Žádné. Meze: — Volá: Nastavení, testy.

**Souvislosti:** [Zkouška v Historii upozornění](historie-a-klepnuti.md#symbol-90253a72eb6b83b2), [metoda služby](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-d1717aaacf2e84ec"></a>
### `ZkouskaAlarmuTile.build`

**ID:** `SYMBOL-d1717aaacf2e84ec` · **Umístění:** `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart:30–56`

```dart
Widget build(BuildContext context)
```

V repozitáři (je i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 to nemá): vykreslí dlaždici.

**Vstupy, výsledek, účinky a meze:** Vstupy: Lokalizace. Výsledek: ListTile s klíčem settings_test_low_alarm_tile, ikonou alarmu, titulkem „Vyzkoušet alarm nízké glykémie“ a podtitulkem, že jde o zkušební alarm stejným kanálem a zvukem jako skutečný alarm nízké glykémie včetně přebití Nerušit, pokud je zapnuté a povolené, a že se nezapíše jako skutečný alarm. Postup: ListTile s onTap. Účinky: Žádné. Meze: Opakované klepnutí neblokuje. Volá: Flutter.

**Souvislosti:** [Zkouška v Historii upozornění](historie-a-klepnuti.md#symbol-90253a72eb6b83b2), [metoda služby](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-3690b3da97977d3a"></a>
### `ZkouskaAlarmuTile.build.@onTap:1`

**ID:** `SYMBOL-3690b3da97977d3a` · **Umístění:** `mobile/lib/presentation/pages/settings/zkouska_alarmu_tile.dart:37–54`

```dart
() async
```

V repozitáři (je i v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026; předchozí APK 1.44.0+58 to nemá): pošle zkoušku a ukáže výsledek volání.

**Vstupy, výsledek, účinky a meze:** Vstupy: ScaffoldMessenger zachycený před await, lokalizované texty. Výsledek: Future\<void>. Postup: await odeslat(title „ZKOUŠKA — alarm nízké glykémie“, body „Toto je jen zkouška alarmu. Glykémie se neměřila.“) ⇒ hláška „Zkušební alarm odeslán. Pokud ho neslyšíte, zkontrolujte …“; výjimka ⇒ debugPrint a hláška „Nepodařilo se odeslat: {error}“ (stejný text jako u Vyzkoušet upozornění). Účinky: Systémová notifikace a řádek místní historie (viz sendTestLowAlarm). Meze: Hláška o odeslání znamená dokončené volání, ne potvrzení, že telefon alarm zobrazil nebo přehrál. Volá: ListTile.onTap.

**Souvislosti:** [Zkouška v Historii upozornění](historie-a-klepnuti.md#symbol-90253a72eb6b83b2), [metoda služby](cgm-tep-sestaveni.md#symbol-bb66dfb3b61acfea), [uživatelský popis](../../uzivatel/upozorneni.md#zkouska-nizkeho-alarmu).

<a id="symbol-07f69a72240e3e3d"></a>
### `_DndBypassTile`

**ID:** `SYMBOL-07f69a72240e3e3d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1312–1317`

```dart
class _DndBypassTile
```

Položka přání přebít Nerušit a stavu nízkého alarmového kanálu.

**Vstupy, výsledek, účinky a meze:** Stateful observer návratu aplikace. Vlastní volání AlarmDndService; nepřijímá DND stav ze SettingsCubit.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-56a172bcd9b523ea"></a>
### `_DndBypassTile.new`

**ID:** `SYMBOL-56a172bcd9b523ea` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1313–1313`

```dart
const _DndBypassTile()
```

Vytvoří dlaždici Nerušit bez počátečních faktů.

**Vstupy, výsledek, účinky a meze:** Const konstruktor; načtení provede její State po připojení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-18ba03cac4c73345"></a>
### `_DndBypassTile.createState`

**ID:** `SYMBOL-18ba03cac4c73345` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1315–1316`

```dart
State<_DndBypassTile> createState()
```

Založí místní DND stav a zámek přepínače.

**Vstupy, výsledek, účinky a meze:** Vrací novou _DndBypassTileState se status=null a busy=false.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-f20b1078fa27db02"></a>
### `_DndBypassTileState`

**ID:** `SYMBOL-f20b1078fa27db02` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1319–1484`

```dart
class _DndBypassTileState
```

Řídí obnovu DND stavu, přepnutí a vysvětlení přístupu.

**Vstupy, výsledek, účinky a meze:** Pozoruje lifecycle, při dispose se odpojí. Busy chrání ovladač přepnutí v UI; samotná _load nemá serializaci ani generaci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-a85ba2866e7c92b6"></a>
### `_DndBypassTileState.initState`

**ID:** `SYMBOL-a85ba2866e7c92b6` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1324–1329`

```dart
void initState()
```

Přihlásí observer a zahájí první DND refresh.

**Vstupy, výsledek, účinky a meze:** Po super.initState addObserver a unawaited _load. Může přes službu zajistit kanál, takže pouhé otevření Nastavení není na telefonu zcela bez vedlejších účinků.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-57182d1f3c34a210"></a>
### `_DndBypassTileState.dispose`

**ID:** `SYMBOL-57182d1f3c34a210` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1331–1335`

```dart
void dispose()
```

Odpojí DND pozorovatele při zániku dlaždice.

**Vstupy, výsledek, účinky a meze:** removeObserver a super.dispose. Běžící refresh nezruší; jeho zápis chrání mounted.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-5b46bbe76b09ed3c"></a>
### `_DndBypassTileState.didChangeAppLifecycleState`

**ID:** `SYMBOL-5b46bbe76b09ed3c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1337–1343`

```dart
void didChangeAppLifecycleState(AppLifecycleState state)
```

Obnoví DND fakta po návratu aplikace do popředí.

**Vstupy, výsledek, účinky a meze:** Pouze resumed→unawaited _load; ostatní stavy nic. Nekontroluje, z které systémové obrazovky návrat nastal.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c9327bdf27d64451"></a>
### `_DndBypassTileState._load`

**ID:** `SYMBOL-c9327bdf27d64451` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1345–1348`

```dart
Future<void> _load()
```

Získá nový DND snímek a uloží jej do živého widgetu.

**Vstupy, výsledek, účinky a meze:** await AlarmDndService.refresh, potom mounted/setState. Nemá vlastní catch ani ochranu před starší pozdní odpovědí; skutečná služba zachytává své běžné chyby.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-ae61edd176289d3c"></a>
### `_DndBypassTileState._load.@setState:1`

**ID:** `SYMBOL-ae61edd176289d3c` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1347–1347`

```dart
()
```

Přiřadí načtený snímek pro DND řádek.

**Vstupy, výsledek, účinky a meze:** Mění _status a vyvolá build; neopravuje data snímku a znovu nečte systém.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0c831dc3ee92c723"></a>
### `_DndBypassTileState._toggle`

**ID:** `SYMBOL-0c831dc3ee92c723` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1350–1367`

```dart
Future<void> _toggle(bool value)
```

Uloží přepnutí, vyvolá tep a podle výsledku nabídne oprávnění.

**Vstupy, výsledek, účinky a meze:** Nastaví busy; await setEnabled(value); unawaited sendHeartbeatNow ještě před mounted kontrolou. Pak uloží status/busy=false a při value && !policyGranted otevře vysvětlení. Obal nemá finally, ale skutečné závislosti běžné chyby zachytávají.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-6a0d93f4c9e3f3ba"></a>
### `_DndBypassTileState._toggle.@setState:1`

**ID:** `SYMBOL-6a0d93f4c9e3f3ba` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1351–1351`

```dart
()
```

Zablokuje DND přepínač po dobu ukládání.

**Vstupy, výsledek, účinky a meze:** Nastaví _busy=true. Výzvu k oprávnění to samostatně neblokuje a již rozběhlý lifecycle refresh nezastaví.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-b5d87e7cb6b32803"></a>
### `_DndBypassTileState._toggle.@setState:2`

**ID:** `SYMBOL-b5d87e7cb6b32803` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1359–1362`

```dart
()
```

Zobrazí vrácený stav a odblokuje přepínač.

**Vstupy, výsledek, účinky a meze:** Přiřadí _status=s a _busy=false v jednom setState. Vrácené wanted nemusí být požadované value při neúspěšném zápisu preference.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-1db6ee6e8164cf54"></a>
### `_DndBypassTileState._askForPermission`

**ID:** `SYMBOL-1db6ee6e8164cf54` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1369–1392`

```dart
Future<void> _askForPermission()
```

Před otevřením systémového přístupu vysvětlí potřebnou volbu.

**Vstupy, výsledek, účinky a meze:** await showDialog\<bool>; true→await openPolicySettings, false/null bez akce. Nekontroluje bool úspěchu otevření ani mounted po dialogu. Neověří udělení, to dělá pozdější refresh.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="ui-3c4292b3afb7515a"></a>
**Otevření dialogu `UI-3c4292b3afb7515a`** (`showDialog<bool>`, `settings_page.dart:1386`, vlastník `_DndBypassTileState._askForPermission`): **Spouštěč:** `_DndBypassTileState._askForPermission`. Volá ji přepínač průchodu alarmu režimem Nerušit, když je zapnutý bez systémového oprávnění, a tlačítko `settingsAllow` u varování o chybějícím přístupu. **Druh a obsah:** `showDialog<bool>` s titulkem `settingsDndDialogTitle`, textem `settingsDndDialogBody` a tlačítky `settingsLater` (`false`) a `openSettings` (`true`). **Účinek:** `true` otevře systémové nastavení (`AlarmDndService.openPolicySettings`) a stav se po návratu do aplikace dorovná sám. **Zrušení:** `settingsLater` nebo zavření nic nemění.

<a id="symbol-570e3e53e105c97d"></a>
### `_DndBypassTileState._askForPermission.@builder:1`

**ID:** `SYMBOL-570e3e53e105c97d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1373–1386`

```dart
(ctx)
```

Sestaví lokalizované vysvětlení přístupu Nerušit.

**Vstupy, výsledek, účinky a meze:** Dialog má Později a Otevřít nastavení. Návrat je pouze bool rozhodnutí o navigaci, nikoli výsledek oprávnění.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-b1c09d7245cd7d38"></a>
### `_DndBypassTileState._askForPermission.@builder:1.@onPressed:1`

**ID:** `SYMBOL-b1c09d7245cd7d38` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1378–1378`

```dart
()
```

Odloží udělení přístupu Nerušit.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,false); přání uložené před dialogem tím nevypne.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-3afd72b8c1308ebd"></a>
### `_DndBypassTileState._askForPermission.@builder:1.@onPressed:2`

**ID:** `SYMBOL-3afd72b8c1308ebd` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1382–1382`

```dart
()
```

Potvrdí pokračování do systémového přístupu Nerušit.

**Vstupy, výsledek, účinky a meze:** Navigator.pop(ctx,true); vlastní otevření provede čekající _askForPermission.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-14a93a2658c61dde"></a>
### `_DndBypassTileState.build`

**ID:** `SYMBOL-14a93a2658c61dde` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1394–1483`

```dart
Widget build(BuildContext context)
```

Rozliší vypnutí, varování kanálu, aktivní bypass, načítání a zbývající neaktivní stav.

**Vstupy, výsledek, účinky a meze:** Přání ze status nebo defaulttrue; active=status.active && !channelMuted. Pořadí podtitulků: vypnuto, muted, active, statusnull, jinak chybějící povolení. Poslední text tedy může zastoupit i jinou příčinu. Tlačítko Povolit při wanted&&!policy; varování kanálu i při wanted=false.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-3d49a541ae9b713e"></a>
### `_DndBypassTileState.build.@callback:1`

**ID:** `SYMBOL-3d49a541ae9b713e` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1435–1435`

```dart
(v)
```

Zahájí přepnutí Nerušit bez čekání obsluhy UI.

**Vstupy, výsledek, účinky a meze:** Bool v předává unawaited _toggle; builder callback nepřipojí při _busy=true. Samotný Future nemá v callbacku catch.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-f0cd5136d9e5c169"></a>
### `_DndBypassTileState.build.@onPressed:1`

**ID:** `SYMBOL-f0cd5136d9e5c169` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1459–1459`

```dart
()
```

Znovu nabídne vysvětlení systémového přístupu Nerušit.

**Vstupy, výsledek, účinky a meze:** unawaited _askForPermission. Tlačítko je přítomno při zapnutém přání a záporném safe policy; nerozlišuje neznámé platformní odpovědi.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-58c484dc24681e6d"></a>
### `_DndBypassTileState.build.@onOpenSettings:1`

**ID:** `SYMBOL-58c484dc24681e6d` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1477–1479`

```dart
()
```

Otevře nastavení kanálu ze zobrazeného varování.

**Vstupy, výsledek, účinky a meze:** Předává zachycené s.lowChannelId do openLowChannelSettings bez čekání. False návrat nevyvolá samostatnou hlášku; systém může zvolit obrazovku celé aplikace.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-0ec37fef5022e28a"></a>
### `AlarmChannelMutedWarning`

**ID:** `SYMBOL-0ec37fef5022e28a` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1486–1556`

```dart
class AlarmChannelMutedWarning
```

Sdílený vizuální blok upozorňující na nevyhovující nastavení oznámení.

**Vstupy, výsledek, účinky a meze:** Stateless; neurčuje samo audibility. Přijímá bool o globálním zákazu a callback otevření nastavení.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-c79d6d8a2a635231"></a>
### `AlarmChannelMutedWarning.new`

**ID:** `SYMBOL-c79d6d8a2a635231` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1493–1497`

```dart
const AlarmChannelMutedWarning({
    super.key,
    required this.notificationsDisabled,
    required this.onOpenSettings,
  })
```

Připraví varování pro zjištěný stav kanálu.

**Vstupy, výsledek, účinky a meze:** Povinné notificationsDisabled a onOpenSettings, volitelný key. Žádná platformní operace při konstrukci.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).

<a id="symbol-3543377609565455"></a>
### `AlarmChannelMutedWarning.build`

**ID:** `SYMBOL-3543377609565455` · **Umístění:** `mobile/lib/presentation/pages/settings/settings_page.dart:1506–1555`

```dart
Widget build(BuildContext context)
```

Vykreslí červený blok s vhodným nadpisem a tlačítkem.

**Vstupy, výsledek, účinky a meze:** notificationsDisabled vybírá nadpis celé aplikace versus kanálu; společné tělo a onOpenSettings. Stabilní klíč alarm-channel-muted-warning. Nevypíná alarmy ani nepřepisuje systémové volby.

**Souvislosti:** [Řídicí tok obrazovky](../../technika/nastaveni-obrazovka.md), [rozpis](../../technika/rozpis-davky.md), [nastavení stavu](../../technika/nastaveni-stav.md).



<a id="symbol-940e990a25d9b7e2"></a>
## Kontakt provozovatele

Položka v seznamu používá KontaktTile s adresou načtenou z vlastní instance serveru. Čekání, nenastavený kontakt, nedostupnost a otevření mailto vysvětluje [samostatná reference](kontakt.md) a [uživatelský návod](../../uzivatel/kontakt.md). [Rozsah statického přezkumu stránky](../../vyvoj/overeni-dokumentace.md#overeni-nastaveni-kontakt-celek).

<a id="symbol-03b7fef5b338050d"></a>
### `_SettingsView.build.@builder:1.@donationOpen:1`

**ID:** `SYMBOL-03b7fef5b338050d` · **Zdroj:** `mobile/lib/presentation/pages/settings/settings_page.dart:203–203`

```dart
()
```

**Stálá role callbacku:** `donation.mobile.settings-page.otevre-darovani-z-casti-soukromi-v-nastaveni`

**Účel:** Otevře darování z části soukromí v Nastavení.

**Vstupy:** Zachycený context; bez parametrů.

**Výstup:** Future navigace /donation.

**Postup:** context.push(/donation).

**Vedlejší účinky:** Navigace; stav načte cílová stránka.

**Chyby a meze:** Kanonická role donationOpen označuje novou darovací obsluhu. Staré ID obsluhy My data se zachovává samostatným mapováním posunutých anonymních callbacků, nikoli převzetím tímto novým symbolem.

**Volající a návaznosti:** ListTile settings_donation_tile.

**Čas a souběh:** Před spuštěním nenavazuje na alarmový zámek nebo dose výpočet.

**Platnost ověření:** Aktuální F9 delta posouzena zdrojově 25. října 2026. Dřívější izolované runtime důkazy zůstávají v historii u původního SHA; žádný se zde neopakoval.


<a id="ns-1-samostatny-seznam-nastaveni"></a>
## NS-1: samostatný seznam Nastavení

Následující deklarace vlastní pouze rolovací obálku, její vstup a odsazení. Obsah jednotlivých dlaždic, jejich persistence a dialogy mají vlastní původní karty. [Technický kontrakt](../../technika/nastaveni-obrazovka.md#ns1-seznam-a-spodni-odsazeni) odlišuje helper od Menu.

<a id="symbol-90ee6f829b65c27f"></a>
### `kSpodniOdsazeniNadFab`

`SYMBOL-90ee6f829b65c27f` · `constant` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:30` · rozsah 30–30

```dart
const double kSpodniOdsazeniNadFab = 96
```

**Účel:** Sdílí základní spodní rezervu obsahu pro Nastavení a Menu.

**Vstupy a defaulty:** Pevná hodnota double 96; bez parametrů či preference.

**Výsledek:** Číslo přičítané k příslušnému systémovému insetu.

**Postup a větve:** Samotná konstanta nic neměří. Nastavení ji přičte k max tří hodnot, Menu k MediaQuery.padding.bottom.

**Možné účinky při volání:** Bez IO a změny nastavení.

**Chyby a meze:** Nejde o změřenou fyzickou mezeru; Menu a Nastavení nesdílejí celý výpočet insetu. Číslo se neodvozuje za běhu z velikosti FAB.

**Volající a souvislosti:** NastaveniSeznam.spodniOdsazeni a _MenuPageState.build.

**Čas a souběh:** Konstanta; měnící se insets dodávají volající.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

<a id="symbol-25ac3be784f6c527"></a>
### `NastaveniSeznam`

`SYMBOL-25ac3be784f6c527` · `class` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:42` · rozsah 42–67

```dart
class NastaveniSeznam extends StatelessWidget
```

**Účel:** Vymezí rolovací obsah Nastavení a místní vypnutí overscroll indikátoru.

**Vstupy a defaulty:** children: List\<Widget>, povinný obsah; key je nepovinný Key? konstruktoru.

**Výsledek:** StatelessWidget, který při build vytvoří ScrollConfiguration a `SingleChildScrollView` s `Column` (seznam se staví celý naráz).

**Postup a větve:** Uchová vstupní seznam; build kopíruje okolní ScrollBehavior s overscroll:false a vypočte bottom padding (`viewPadding` + `kSpodniOdsazeniNastaveni`).

**Možné účinky při volání:** Pouze skládá UI; nic neukládá a neprovádí serverový požadavek.

**Chyby a meze:** Neobsahuje vlastní ScrollController, ScrollPhysics ani globální nastavení rolování. Dodaný seznam nebalí do neměnné kopie.

**Volající a souvislosti:** _SettingsView.build.@builder:1 jej v ne-loading větvi vkládá dovnitř SafeArea.

**Čas a souběh:** Bez vlastního State a cache; údaj MediaQuery čte v konkrétním build kontextu.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

<a id="symbol-0c4f77c318b4509a"></a>
### `NastaveniSeznam.new`

`SYMBOL-0c4f77c318b4509a` · `constructor` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:43` · rozsah 43–43

```dart
const NastaveniSeznam({super.key, required this.children})
```

**Účel:** Uloží konfiguraci seznamu Nastavení.

**Vstupy a defaulty:** key: nepovinný Key? s implicitním null; children: povinný nenull List\<Widget>, bez defaultu.

**Výsledek:** Instance NastaveniSeznam se stejným odkazem children.

**Postup a větve:** Předá key rodiči a přímo uloží children, bez kopie či kontroly počtu.

**Možné účinky při volání:** Žádné IO ani spuštění potomkovských akcí.

**Chyby a meze:** final pole nezamyká obsah běžně předané List. Const použití vyžaduje konstantní argumenty.

**Volající a souvislosti:** Ne-loading větev SettingsView builderu.

**Čas a souběh:** Synchronní konstrukce; odsazení se spočte až v build.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

<a id="symbol-df66c940c15caddc"></a>
### `NastaveniSeznam.children`

`SYMBOL-df66c940c15caddc` · `field` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:45` · rozsah 45–45

```dart
final List<Widget> children
```

**Účel:** Nese položky, které sestavil rodič Nastavení.

**Vstupy a defaulty:** Povinný pojmenovaný List\<Widget> konstruktoru, bez defaultu; stejný předaný odkaz.

**Výsledek:** Seznam předaný do ListView.children.

**Postup a větve:** Pole pouze uloží odkaz; žádné přidávání, filtrování nebo řazení položek.

**Možné účinky při volání:** Bez IO a mutace vstupu uvnitř helperu.

**Chyby a meze:** final zakazuje nové přiřazení pole, nikoli vnější změnu obsahu ne-konstantního seznamu.

**Volající a souvislosti:** Konstruktor pole uloží, NastaveniSeznam.build je předá ListView.

**Čas a souběh:** Není samostatná kopie nebo stream; helper nemá vlastní seznamový stav.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

<a id="symbol-3a4309876a6ab2f6"></a>
### `NastaveniSeznam.spodniOdsazeni`

`SYMBOL-3a4309876a6ab2f6` · `method` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:50` · rozsah 50–51

```dart
static double spodniOdsazeni(BuildContext context)
```

**Účel:** Spočte spodní odsazení pro seznam Nastavení v jeho vlastním kontextu.

**Vstupy a defaulty:** context: povinný nenull BuildContext; čte jen `MediaQuery.viewPaddingOf(context).bottom`.

**Výsledek:** double: `viewPadding.bottom` + `kSpodniOdsazeniNastaveni` (`kPresahFabu` 31 + 16 = 47).

**Postup a větve:** Výraz bez větví: systémový okraj, který tělu shellu zbyl (obvykle 0), plus přesah „+“ a rezerva. Gestovou zónu (`systemGestureInsets`) ani klávesnici nepřičítá.

**Možné účinky při volání:** Pouze čtení kontextu a výpočet UI čísla.

**Chyby a meze:** Bez MediaQuery chyba propaguje; není fallback 0 ani vlastní validace čísel. Kontext helperu je uvnitř SafeArea, proto nelze slíbit stejné insets jako u dřívějšího vnějšího builderu nebo skutečný rozdíl mezery 80 na každém zařízení.

**Volající a souvislosti:** NastaveniSeznam.build. Dřívější reducer SYMBOL-6e0217400d204ffd na HEAD neexistuje.

**Čas a souběh:** Synchronně při každém build, žádné preference nebo cache.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

<a id="symbol-da0b94ca05f50064"></a>
### `NastaveniSeznam.build`

`SYMBOL-da0b94ca05f50064` · `method` · `mobile/lib/presentation/pages/settings/nastaveni_seznam.dart:54` · rozsah 54–66

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví lokálně upravený rolovací seznam.

**Vstupy a defaulty:** context: povinný BuildContext; používá children této konkrétní instance a okolní ScrollConfiguration.

**Výsledek:** ScrollConfiguration s kopií behavior overscroll:false a `SingleChildScrollView` key settings-list s `Column` (`CrossAxisAlignment.stretch`).

**Postup a větve:** SingleChildScrollView dostane EdgeInsets.only(bottom:spodniOdsazeni(context)), Column dostane children. Ostatní hrany tímto EdgeInsets.only zůstávají 0.

**Možné účinky při volání:** Pouze UI sestavení; řádkové akce nevykonává.

**Chyby a meze:** Nenastavuje physics ani vlastní controller. Vypnutí overscroll indikátoru se vztahuje na tento strom, ne automaticky Menu nebo výběrové panely. Výsledek nebyl měřen na telefonu.

**Volající a souvislosti:** Flutter build v podstromu SafeArea SettingsView.

**Čas a souběh:** Synchronní sestavení se může opakovat; žádný vlastní lifecycle observer nebo časovač.

**Ověření:** současný zdrojový rozsah a byte pin; bez nového Flutter renderu, telefonu nebo vykonání metody.

