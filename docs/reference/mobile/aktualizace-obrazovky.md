# Kořen aplikace a aktualizační obrazovky: úplná reference

[Reference](../README.md) · [Technický kontext](../../technika/verze-mobilu.md) · [Návod](../../uzivatel/aktualizace.md)

Čtyři celé moduly mají významové karty. Vybrané původní stavové metody a pravidlo odkladu byly izolovaně vykonány; build a vykreslení zůstávají zdrojově ověřené.

## Modul `mobile/lib/app.dart`

<a id="symbol-3b2c9cf9dffdcfa5"></a>
### `GlucoBiteApp`

**ID:** `SYMBOL-3b2c9cf9dffdcfa5` · **Umístění:** `mobile/lib/app.dart:12`

```dart
class GlucoBiteApp
```

Je kořenem Flutter aplikace a propojuje vzhled, jazyk, router a bránu aktualizace.

**Vstupy, výsledek, účinky a meze:** StatelessWidget čte AppSettingsNotifier z DI. Poslouchá jeho změny i AppVersionGate.updateRequired; běžnou větev obaluje nabídkou nové verze. Vlastní účet ani sync neřídí. Render byl staticky přečten, při tvorbě dokumentace se Flutter nespouštěl.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-11a62fe8b7353a85"></a>
### `GlucoBiteApp.new`

**ID:** `SYMBOL-11a62fe8b7353a85` · **Umístění:** `mobile/lib/app.dart:13`

```dart
const GlucoBiteApp({super.key})
```

Vytvoří konstantní kořen aplikace.

**Vstupy, výsledek, účinky a meze:** Přebírá pouze volitelný Flutter key. Neprovádí inicializaci DI; main ji musí dokončit před runApp.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-8d04e24e32f24d65"></a>
### `GlucoBiteApp.build`

**ID:** `SYMBOL-8d04e24e32f24d65` · **Umístění:** `mobile/lib/app.dart:15`

```dart
Widget build(BuildContext context)
```

Naváže přestavování aplikace na změny uživatelského vzhledu a aktualizační brány.

**Vstupy, výsledek, účinky a meze:** BuildContext poskytne kontext Flutter; metoda vyžaduje zaregistrovaný AppSettingsNotifier. Vrací ListenableBuilder, nemění jeho nastavení ani neposílá požadavky. Chybějící DI není zde zachycena.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-e77a2f975235cd13"></a>
### `GlucoBiteApp.build.@builder:1`

**ID:** `SYMBOL-e77a2f975235cd13` · **Umístění:** `mobile/lib/app.dart:21`

```dart
(context, _)
```

Po změně nastavení znovu sestaví posluchač povinné aktualizace.

**Vstupy, výsledek, účinky a meze:** Callback ListenableBuilder používá zachycený notifier; vrací ValueListenableBuilder nad updateRequired. Nevyhodnocuje číslo verze sám.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-93189c53de9cc7f8"></a>
### `GlucoBiteApp.build.@builder:1.@builder:1`

**ID:** `SYMBOL-93189c53de9cc7f8` · **Umístění:** `mobile/lib/app.dart:26`

```dart
(context, update, __)
```

Vybere běžný router nebo samostatnou obrazovku povinné aktualizace.

**Vstupy, výsledek, účinky a meze:** Nenulové update vytvoří MaterialApp s ForceUpdatePage; null MaterialApp.router s AppRouter.router. Obě větve dostanou světle/tmavě pojmenované theme továrny, themeMode, locale a lokalizace. Skutečnou podobu témat určuje AppTheme, ne názvy těchto voleb. Nevytváří potvrzení funkčnosti služeb na pozadí.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-0bc0745f01df0310"></a>
### `GlucoBiteApp.build.@builder:1.@builder:1.@builder:1`

**ID:** `SYMBOL-0bc0745f01df0310` · **Umístění:** `mobile/lib/app.dart:59`

```dart
(context, child)
```

Obalí obsah běžného routeru neblokující nabídkou nové verze.

**Vstupy, výsledek, účinky a meze:** Callback MaterialApp.router.builder předá child do NewerVersionNotice, při null použije prázdný SizedBox. Proužek patří pouze této větvi; není přímo systémovou notifikací.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/pages/force_update_page.dart`

<a id="symbol-ab9414d7b335dec1"></a>
### `ForceUpdatePage`

**ID:** `SYMBOL-ab9414d7b335dec1` · **Umístění:** `mobile/lib/presentation/pages/force_update_page.dart:6`

```dart
class ForceUpdatePage
```

Zobrazuje povinnou výzvu k instalaci požadované verze místo běžného routeru.

**Vstupy, výsledek, účinky a meze:** StatelessWidget drží AppUpdateInfo od AppVersionGate. PopScope zakazuje běžné Zpět, ukazuje zprávu, aktuální verzi a podle odkazu tlačítko nebo instrukci ke správci studie. Nenabízí vlastní nové ověření či reset brány.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-fdfabbd9351e930a"></a>
### `ForceUpdatePage.new`

**ID:** `SYMBOL-fdfabbd9351e930a` · **Umístění:** `mobile/lib/presentation/pages/force_update_page.dart:10`

```dart
const ForceUpdatePage({required this.info, super.key})
```

Převezme údaje povinné výzvy.

**Vstupy, výsledek, účinky a meze:** Povinné info a volitelný key pouze uloží; nevaliduje URL ani text a nic neinstaluje.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-92948e46b3cc7188"></a>
### `ForceUpdatePage._openUpdate`

**ID:** `SYMBOL-92948e46b3cc7188` · **Umístění:** `mobile/lib/presentation/pages/force_update_page.dart:14`

```dart
Future<void> _openUpdate()
```

Zkusí otevřít odkaz povinné aktualizace v externí aplikaci.

**Vstupy, výsledek, účinky a meze:** Info.updateUrl ořízne, prázdný nebo neparsovatelný URI ignoruje. Volá launchUrl(externalApplication), chybu zachytí a bool výsledek nevyhodnotí. Neomezuje scheme na HTTP/HTTPS a nehlásí neúspěch; neprovádí stažení ani instalaci vlastními silami.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-11bb443a1f948eb2"></a>
### `ForceUpdatePage.build`

**ID:** `SYMBOL-11bb443a1f948eb2` · **Umístění:** `mobile/lib/presentation/pages/force_update_page.dart:26`

```dart
Widget build(BuildContext context)
```

Sestaví nezavíratelnou obrazovku aktualizace.

**Vstupy, výsledek, účinky a meze:** Kontext dodá téma; neprázdná message po trim nahradí český výchozí text. Neprázdná URL po trim zpřístupní Aktualizovat, jinak text Novou verzi získáte od správce studie. Zobrazuje AppVersionGate.currentVersion. Pouhá neprázdnost odkazu není validace ani záruka otevření.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/widgets/newer_version_notice.dart`

<a id="symbol-cddb8105604bbe3d"></a>
### `NewerVersionNoticeSnooze`

**ID:** `SYMBOL-cddb8105604bbe3d` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:8`

```dart
class NewerVersionNoticeSnooze
```

Určuje, zda se stejná nabídka nové verze smí po zavření znovu připomenout.

**Vstupy, výsledek, účinky a meze:** Čistá statická pravidla s odstupem 24h a dvěma prefs klíči pro verzi a epochové milisekundy. Chybějící údaj nebo jiná verze dovolí zobrazení; budoucí čas stejné verze ho odloží. Neplánuje timer.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Jen zalomení deklarace keyDismissedVersion; chování beze změny. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-bb3ba18527e4d52d"></a>
### `NewerVersionNoticeSnooze._`

**ID:** `SYMBOL-bb3ba18527e4d52d` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:24`

```dart
const NewerVersionNoticeSnooze._()
```

Znemožní vytváření instancí pravidel odkladu.

**Vstupy, výsledek, účinky a meze:** Soukromý konstantní konstruktor bez I/O; používají se statické konstanty a shouldShow.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-5ed6010498729a3b"></a>
### `NewerVersionNoticeSnooze.shouldShow`

**ID:** `SYMBOL-5ed6010498729a3b` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:34`

```dart
static bool shouldShow({
    required String latestVersion,
    required String? dismissedVersion,
    required int? dismissedAtMs,
    required DateTime now,
  })
```

Porovná nabídku s posledním zavřením a aktuálním časem.

**Vstupy, výsledek, účinky a meze:** Vstupy latestVersion, nullable dismissedVersion/dismissedAtMs a now jsou povinně pojmenované. Chybění jednoho uloženého údaje vrátí true; jiná verze také. U stejné verze DateTime z epochových ms, záporný odstup false, odstup ≥24h true. Extrém mimo rozsah DateTime může vyhodit výjimku; volající _decide ji zachytí.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-5c6efe34229ae86f"></a>
### `NewerVersionNotice`

**ID:** `SYMBOL-5c6efe34229ae86f` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:80`

```dart
class NewerVersionNotice
```

Obaluje běžný obsah aplikace a pod něj přidává případnou nabídku aktualizace.

**Vstupy, výsledek, účinky a meze:** StatefulWidget drží child a volitelné injekce prefs, now, openUrl. Bez viditelné nabídky vrací přímo child. Nemění router, login ani sběr dat; odběr nabídky a odklad vlastní stav.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Tělo beze změny; doc komentář widgetu nyní stojí nad novou konstantou kServerReleaseDismissedKey, takže třída sama doc komentář nemá (FIND-D3-985). V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-ab2032f31aea1eff"></a>
### `NewerVersionNotice.new`

**ID:** `SYMBOL-ab2032f31aea1eff` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:81`

```dart
const NewerVersionNotice({
    required this.child,
    super.key,
    this.prefs,
    this.now,
    this.openUrl,
  })
```

Předá obsahu a testovacím injekcím kontext nabídky aktualizace.

**Vstupy, výsledek, účinky a meze:** Child je povinný; prefs je asynchronní továrna, now hodiny a openUrl asynchronní otevření URI. Null používá platformní služby. Konstruktor je bez I/O.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-c97c4192d856a23f"></a>
### `NewerVersionNotice.createState`

**ID:** `SYMBOL-c97c4192d856a23f` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:100`

```dart
State<NewerVersionNotice> createState()
```

Vytvoří stav, který řídí viditelnost proužku.

**Vstupy, výsledek, účinky a meze:** Bez vstupů vrátí nový _NewerVersionNoticeState; samotný odběr notifieru nastane až v initState.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-1003fca428d1ae83"></a>
### `_NewerVersionNoticeState`

**ID:** `SYMBOL-1003fca428d1ae83` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:104`

```dart
class _NewerVersionNoticeState
```

Vlastní aktuálně povolenou viditelnou nabídku a její uložení po zavření.

**Vstupy, výsledek, účinky a meze:** _visible je nullable AppUpdateOffer v paměti. Stav poslouchá globální updateOffer, čte prefs asynchronně a před zobrazením ověřuje mounted i aktuálnost nabídky. Nemá jedinečný identifikátor každého paralelního čtení stejné nabídky ani timer 24h.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc _serverVisible a metody _onServerChanged, _decideServer, _dismissServer, _openNotes, _serverRow, _apkRow. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-6bf4c2a361ccc052"></a>
### `_NewerVersionNoticeState.initState`

**ID:** `SYMBOL-6bf4c2a361ccc052` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:111`

```dart
void initState()
```

Připojí posluchač nabídky a ihned vyhodnotí už existující hodnotu.

**Vstupy, výsledek, účinky a meze:** Volá super, addListener(_onOfferChanged) a _onOfferChanged. Nečeká na načtení prefs; párové odpojení je v dispose.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc posluchač serverRelease a první volání _onServerChanged. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-3166d541e53bd953"></a>
### `_NewerVersionNoticeState.dispose`

**ID:** `SYMBOL-3166d541e53bd953` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:120`

```dart
void dispose()
```

Odpojí posluchač a ukončí životní cyklus stavu.

**Vstupy, výsledek, účinky a meze:** RemoveListener a super.dispose; rozběhnutý Future nezruší, jeho dokončení je chráněno mounted v _decide.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Navíc odpojí posluchač serverRelease. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-2862cb377b177058"></a>
### `_NewerVersionNoticeState._onServerChanged`

**ID:** `SYMBOL-2862cb377b177058` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:127`

```dart
void _onServerChanged()
```

Zareaguje na změnu serverRelease.

**Vstupy, výsledek, účinky a meze:** Vstupy: AppVersionGate.instance.serverRelease.value. Výsledek: void. Postup: Null skryje řádek serveru (je-li vidět a mounted); jinak spustí _decideServer. Účinky: setState. Chyby a meze: Žádné. Volající: Posluchač z initState a první volání v initState. Životnost: Po dobu života stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-742278aef8a4c6a5"></a>
### `_NewerVersionNoticeState._onServerChanged.@setState:1`

**ID:** `SYMBOL-742278aef8a4c6a5` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:131`

```dart
()
```

Skryje řádek nové verze serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: void. Postup: _serverVisible = null. Účinky: Překreslení. Chyby a meze: Žádné. Volající: _onServerChanged. Životnost: Okamžitě.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-4ffb32ae9dc465e8"></a>
### `_NewerVersionNoticeState._decideServer`

**ID:** `SYMBOL-4ffb32ae9dc465e8` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:138`

```dart
Future<void> _decideServer(ServerReleaseOffer offer) async
```

Rozhodne, zda se řádek serveru smí ukázat.

**Vstupy, výsledek, účinky a meze:** Vstupy: ServerReleaseOffer. Výsledek: Future\<void>. Postup: Ukáže, pokud uložený klíč server_release_notice_dismissed není roven tagu. Chyba úložiště => neukazovat. Po await kontroluje mounted a aktuálnost nabídky. Účinky: Čte SharedPreferences, setState. Chyby a meze: Chybu úložiště zachytí (ticho). Volající: _onServerChanged. Životnost: Zavření platí pro daný tag trvale, bez 24h odkladu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-7b8fa9fe734a03ba"></a>
### `_NewerVersionNoticeState._decideServer.@setState:1`

**ID:** `SYMBOL-7b8fa9fe734a03ba` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:150`

```dart
()
```

Použije rozhodnutí pro stále platnou nabídku serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: show a offer. Výsledek: void. Postup: _serverVisible = show ? offer : null. Účinky: Překreslení. Chyby a meze: Žádné. Volající: _decideServer. Životnost: Okamžitě.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-a5edeef22b9d47f3"></a>
### `_NewerVersionNoticeState._dismissServer`

**ID:** `SYMBOL-a5edeef22b9d47f3` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:153`

```dart
Future<void> _dismissServer(ServerReleaseOffer offer) async
```

Zavře řádek nové verze serveru a zapamatuje si tag.

**Vstupy, výsledek, účinky a meze:** Vstupy: ServerReleaseOffer. Výsledek: Future\<void>. Postup: Nejdřív skryje (mounted), pak setString(server_release_notice_dismissed, tag). Účinky: Zápis SharedPreferences. Chyby a meze: Chybu zápisu zachytí; po dalším startu se řádek může vrátit. Volající: Tlačítko zavřít v _serverRow. Životnost: Klíč je společný pro celé zařízení, ne pro účet.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-f6a822979dca7b07"></a>
### `_NewerVersionNoticeState._dismissServer.@setState:1`

**ID:** `SYMBOL-f6a822979dca7b07` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:154`

```dart
()
```

Okamžitě skryje řádek serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Žádné. Výsledek: void. Postup: _serverVisible = null. Účinky: Překreslení. Chyby a meze: Žádné. Volající: _dismissServer. Životnost: Před zápisem úložiště.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-7f1d58a64aba2918"></a>
### `_NewerVersionNoticeState._openNotes`

**ID:** `SYMBOL-7f1d58a64aba2918` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:163`

```dart
Future<void> _openNotes(ServerReleaseOffer offer) async
```

Otevře poznámky k vydání.

**Vstupy, výsledek, účinky a meze:** Vstupy: ServerReleaseOffer s notesUrl. Výsledek: Future\<void>. Postup: Uri.tryParse; injektované openUrl nebo launchUrl(externalApplication). Účinky: Otevření externí aplikace. Chyby a meze: Chybu zachytí a jen vypíše; řádek nezavře. Volající: Tlačítko Co je nového v _serverRow. Životnost: Bez stavu.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-89e7675dd48acbbe"></a>
### `_NewerVersionNoticeState._prefs`

**ID:** `SYMBOL-89e7675dd48acbbe` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:177`

```dart
Future<SharedPreferences> _prefs()
```

Získá nastavení z injekce nebo systémové singleton služby.

**Vstupy, výsledek, účinky a meze:** Vrací Future\<SharedPreferences>. Chybu samo nezachytí; zachytí ji _decide či _remember. Nemá vlastní cache.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-670962754090f83a"></a>
### `_NewerVersionNoticeState._now`

**ID:** `SYMBOL-670962754090f83a` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:180`

```dart
DateTime _now()
```

Získá čas z injektovaných hodin nebo DateTime.now.

**Vstupy, výsledek, účinky a meze:** Bez parametrů vrací DateTime. Volá jej vyhodnocení a zápis odkladu; nejde o serverový čas.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-30bfd78ac3bf10f4"></a>
### `_NewerVersionNoticeState._onOfferChanged`

**ID:** `SYMBOL-30bfd78ac3bf10f4` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:182`

```dart
void _onOfferChanged()
```

Zareaguje na změnu globální nabídky.

**Vstupy, výsledek, účinky a meze:** Null nabídku ihned skryje, pokud byla vidět a stav je mounted. Nenulovou předá asynchronnímu _decide bez čekání. Dříve viditelnou jinou nabídku před tímto čekáním nevyčistí, takže může krátce zůstat starý proužek.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-7271a1f3dfb16b35"></a>
### `_NewerVersionNoticeState._onOfferChanged.@setState:1`

**ID:** `SYMBOL-7271a1f3dfb16b35` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:185`

```dart
()
```

Skryje proužek, protože globální nabídka zmizela.

**Vstupy, výsledek, účinky a meze:** Callback bez parametrů nastaví _visible=null; okolní metoda ověřila mounted a dosavadní viditelnost.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-b836119d28d48702"></a>
### `_NewerVersionNoticeState._decide`

**ID:** `SYMBOL-b836119d28d48702` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:193`

```dart
Future<void> _decide(AppUpdateOffer offer)
```

Načte uložené zavření a rozhodne o zobrazení konkrétní nabídky.

**Vstupy, výsledek, účinky a meze:** Přebírá AppUpdateOffer. Chyby prefs i odkladu znamenají show=false. Po await odmítne unmounted stav a nabídku odlišnou od aktuální hodnotovou rovností; jinak nastaví _visible na nabídku/null. Výsledek není potvrzením dostupnosti URL.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-8030c2501cb9dc00"></a>
### `_NewerVersionNoticeState._decide.@setState:1`

**ID:** `SYMBOL-8030c2501cb9dc00` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:214`

```dart
()
```

Použije rozhodnutí odkladu pro stále platnou nabídku.

**Vstupy, výsledek, účinky a meze:** Zachycené show a offer určují _visible. Callback nečte prefs podruhé a nemění global updateOffer.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-a8fadd5ae1b89407"></a>
### `_NewerVersionNoticeState._remember`

**ID:** `SYMBOL-a8fadd5ae1b89407` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:217`

```dart
Future<void> _remember(AppUpdateOffer offer)
```

Uloží verzi a čas odmítnuté nabídky.

**Vstupy, výsledek, účinky a meze:** Sekvenčně setString a setInt. Výjimku zachytí, bool výsledky ignoruje; zápis není transakční a false může znamenat neuložený odklad. Vrací Future\<void>, tedy žádné potvrzení persistence pro UI.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-aece81bebd7d617b"></a>
### `_NewerVersionNoticeState._dismiss`

**ID:** `SYMBOL-aece81bebd7d617b` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:233`

```dart
Future<void> _dismiss(AppUpdateOffer offer)
```

Ihned schová nabídku a potom zkusí uložit její odklad.

**Vstupy, výsledek, účinky a meze:** U mounted nastaví _visible=null, vždy await _remember(offer), i po unmount. Globální nabídku nemaže; řádek Nastavení může zůstat.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-a4694334d5ec3a24"></a>
### `_NewerVersionNoticeState._dismiss.@setState:1`

**ID:** `SYMBOL-a4694334d5ec3a24` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:234`

```dart
()
```

Schová aktuální proužek po stisknutí zavření nebo stažení.

**Vstupy, výsledek, účinky a meze:** Callback bez vstupů nastaví _visible=null ještě před dokončením zápisu prefs.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-d78e550802fbfeba"></a>
### `_NewerVersionNoticeState._download`

**ID:** `SYMBOL-d78e550802fbfeba` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:238`

```dart
Future<void> _download(AppUpdateOffer offer)
```

Odloží nabídku a otevře její odkaz.

**Vstupy, výsledek, účinky a meze:** Nejprve await _dismiss, teprve potom čte nullable updateUrl a zkusí Uri.tryParse. Volá injektované openUrl nebo launchUrl(externalApplication); chybu zachytí bez obnovení proužku a bez hlášky. Tímto kliknutím se neověřuje stažení či instalace.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-b42a99f3ba5a1885"></a>
### `_NewerVersionNoticeState.build`

**ID:** `SYMBOL-b42a99f3ba5a1885` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:258`

```dart
Widget build(BuildContext context)
```

Sestaví child a pod ním případný proužek nové verze.

**Vstupy, výsledek, účinky a meze:** Při null _visible vrací přímo child; jinak Column s Expanded child a dolním Material/SafeArea. Nabídka s hasDownloadUrl má Stáhnout, bez něj text Odkaz k vyžádání u autora; vždy Zavřít. Texty mají lokalizaci s českými fallbacky. Render velikostí/přetečení nebyl proveden.

**Repozitář a postavená APK (B4, 11. 11. 2026):** Bez obou nabídek vrátí child; jinak Column s Expanded child, pod ním řádek APK (_apkRow) a/nebo řádek nové verze serveru (_serverRow). Vnitřek řádku APK se přesunul do _apkRow. V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026. Text výše popisuje předchozí APK 1.44.0+58.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-86828e9709c94bd9"></a>
### `_NewerVersionNoticeState.build.@onPressed:1`

**ID:** `SYMBOL-86828e9709c94bd9` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:344`

```dart
()
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí jen pro vydané APK 1.44.0+58 (soubor shodný s base `96698914b`). Commit `92d4024d7` přesunul tlačítko z `build` do `_apkRow`; nástupcem je [`_NewerVersionNoticeState._apkRow.@onPressed:1`](#symbol-f19c2b0ac20350b1) (shodné bez ohledu na odsazení). ID zůstává kvůli dohledatelnosti (FIND-D3-986).

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-32789167c5b2ac23"></a>
### `_NewerVersionNoticeState.build.@onPressed:2`

**ID:** `SYMBOL-32789167c5b2ac23` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:368`

```dart
()
```

Vyřazená jednotka: v repozitáři už neexistuje.

**Vstupy, výsledek, účinky a meze:** Platí jen pro vydané APK 1.44.0+58 (soubor shodný s base `96698914b`). Commit `92d4024d7` přesunul tlačítko z `build` do `_apkRow`; nástupcem je [`_NewerVersionNoticeState._apkRow.@onPressed:2`](#symbol-5513c054addd8d77) (shodné bez ohledu na odsazení). ID zůstává kvůli dohledatelnosti (FIND-D3-986).

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-1e2313c90fe31537"></a>
### `_NewerVersionNoticeState._serverRow`

**ID:** `SYMBOL-1e2313c90fe31537` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:272`

```dart
Widget _serverRow(BuildContext context, ServerReleaseOffer server)
```

Vykreslí řádek „Vyšla nová verze serveru GlucoBite X. Aktualizaci dělá správce serveru.“

**Vstupy, výsledek, účinky a meze:** Vstupy: BuildContext a ServerReleaseOffer. Výsledek: Widget. Postup: Material (key server_release_notice) s ikonou, lokalizovaným textem p3ServerReleaseNotice, tlačítkem Co je nového jen s notesUrl a ikonou zavření. Účinky: Žádné. Chyby a meze: Bez tooltipu (nad Navigatorem není Overlay). Volající: build. Životnost: Při každém sestavení.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-799a5ead9f30622b"></a>
### `_NewerVersionNoticeState._serverRow.@onPressed:1`

**ID:** `SYMBOL-799a5ead9f30622b` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:299`

```dart
()
```

Tlačítko Co je nového.

**Vstupy, výsledek, účinky a meze:** Vstupy: Zachycená nabídka. Výsledek: void. Postup: _openNotes(server). Účinky: Viz _openNotes. Chyby a meze: Žádné. Volající: TextButton v _serverRow. Životnost: Okamžitě.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-0383236ffba19668"></a>
### `_NewerVersionNoticeState._serverRow.@onPressed:2`

**ID:** `SYMBOL-0383236ffba19668` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:305`

```dart
()
```

Tlačítko zavřít řádek serveru.

**Vstupy, výsledek, účinky a meze:** Vstupy: Zachycená nabídka. Výsledek: void. Postup: _dismissServer(server). Účinky: Viz _dismissServer. Chyby a meze: Žádné. Volající: IconButton v _serverRow. Životnost: Okamžitě.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-47c4df0bb0ea7e45"></a>
### `_NewerVersionNoticeState._apkRow`

**ID:** `SYMBOL-47c4df0bb0ea7e45` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:318`

```dart
Widget _apkRow(BuildContext context, AppUpdateOffer offer)
```

Vykreslí dosavadní řádek nabídky novějšího APK.

**Vstupy, výsledek, účinky a meze:** Vstupy: BuildContext a AppUpdateOffer. Výsledek: Widget. Postup: Stejný obsah jako dřívější vnitřek build: text verze, Stáhnout jen s odkazem, jinak text vsOdkazUSpravce, a zavření. Účinky: Žádné. Chyby a meze: Bez tooltipu. Volající: build. Životnost: Při každém sestavení.

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-f19c2b0ac20350b1"></a>
### `_NewerVersionNoticeState._apkRow.@onPressed:1`

**ID:** `SYMBOL-f19c2b0ac20350b1` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:344`

```dart
()
```

Tlačítko Stáhnout.

**Vstupy, výsledek, účinky a meze:** Vstupy: Zachycená nabídka. Výsledek: void. Postup: _download(offer). Účinky: Viz _download. Chyby a meze: Žádné. Volající: TextButton.icon v _apkRow. Životnost: Nástupce build.@onPressed:1 (shodné bez ohledu na odsazení).

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-5513c054addd8d77"></a>
### `_NewerVersionNoticeState._apkRow.@onPressed:2`

**ID:** `SYMBOL-5513c054addd8d77` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_notice.dart:368`

```dart
()
```

Tlačítko zavřít nabídku APK.

**Vstupy, výsledek, účinky a meze:** Vstupy: Zachycená nabídka. Výsledek: void. Postup: _dismiss(offer). Účinky: Viz _dismiss. Chyby a meze: Žádné. Volající: IconButton v _apkRow. Životnost: Nástupce build.@onPressed:2 (shodné bez ohledu na odsazení).

**Dostupnost:** V předchozím APK 1.44.0+58 tato změna není. Je v repozitáři (commit `c23642ff8`), v přeskočeném APK 1.45.0+59 a v APK 1.46.0+60, nainstalovaném u majitele 12. 11. 2026.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

## Modul `mobile/lib/presentation/widgets/newer_version_tile.dart`

<a id="symbol-08a99c5addba9f2b"></a>
### `NewerVersionTile`

**ID:** `SYMBOL-08a99c5addba9f2b` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:7`

```dart
class NewerVersionTile
```

Ukazuje informaci o novější verzi jako samostatný řádek Nastavení.

**Vstupy, výsledek, účinky a meze:** StatelessWidget poslouchá newerAvailable a updateOffer. Na rozdíl od proužku nepoužívá prefs odkladu; zavření proužku proto tento řádek neskrývá. SettingsPage jej skutečně vytváří.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-2bb0881a3847beec"></a>
### `NewerVersionTile.new`

**ID:** `SYMBOL-2bb0881a3847beec` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:26`

```dart
const NewerVersionTile({super.key})
```

Vytvoří konstantní řádek nabídky verze.

**Vstupy, výsledek, účinky a meze:** Pouze volitelný key, bez I/O či lokálního stavu; údaje bere z globální brány při build.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-f0fa49002a27e688"></a>
### `NewerVersionTile._open`

**ID:** `SYMBOL-f0fa49002a27e688` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:28`

```dart
static Future<void> _open(String url)
```

Otevře předaný odkaz v externí aplikaci.

**Vstupy, výsledek, účinky a meze:** String zkusí přes Uri.tryParse; null ignoruje. Chybu launchUrl zachytí, jeho false ignoruje; samo scheme ani hostitele nekontroluje. Běžný vstup již prošel filtrem AppVersionGate. Neodkládá nabídku.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-5291bd453a20a4a8"></a>
### `NewerVersionTile.build`

**ID:** `SYMBOL-5291bd453a20a4a8` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:38`

```dart
Widget build(BuildContext context)
```

Naváže zobrazení řádku na dostupné číslo verze.

**Vstupy, výsledek, účinky a meze:** Vyžaduje nenulové AppLocalizations.of(context). Vrací ValueListenableBuilder nad newerAvailable; dotaz na server neposílá.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Titulek dlaždice je `l10n.vsNovejsiVerzeSpravce` (text pro správce serveru), dřív `aboutNewerVersionAvailable`.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-fe18869e2d32fd51"></a>
### `NewerVersionTile.build.@builder:1`

**ID:** `SYMBOL-fe18869e2d32fd51` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:43`

```dart
(context, latest, _)
```

Skryje řádek při chybějícím čísle, jinak připojí posluchač odkazu.

**Vstupy, výsledek, účinky a meze:** Latest null nebo prázdné vrací SizedBox.shrink. Jinak předá zachycené latest do vnitřního builderu nad updateOffer. Při nekonzistentních notifierech může číslo pocházet z předchozí odpovědi brány.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Titulek ListTile je `l10n.vsNovejsiVerzeSpravce`.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-4d3269f231118493"></a>
### `NewerVersionTile.build.@builder:1.@builder:1`

**ID:** `SYMBOL-4d3269f231118493` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:47`

```dart
(context, offer, _)
```

Sestaví číslo novější verze a případné tlačítko Stáhnout.

**Vstupy, výsledek, účinky a meze:** Používá latest v lokalizovaném subtitle a offer?.updateUrl pro trailing. Null URL znamená žádné tlačítko; nenulová vede k _open. Nekontroluje shodu latest s offer.latestVersion.

**Současný kód** (HEAD `472c9978d`; je i ve vydaném APK 1.44.0+58): Titulek ListTile je `l10n.vsNovejsiVerzeSpravce`.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

<a id="symbol-4a0b267620fa6109"></a>
### `NewerVersionTile.build.@builder:1.@builder:1.@onPressed:1`

**ID:** `SYMBOL-4a0b267620fa6109` · **Umístění:** `mobile/lib/presentation/widgets/newer_version_tile.dart:62`

```dart
()
```

Předá odkaz řádku Nastavení externímu otevírání.

**Vstupy, výsledek, účinky a meze:** Bez parametrů volá _open se zachyceným url. Nepotvrzuje úspěch a nemění čas odkladu proužku.

**Souvislosti:** [Verze a zobrazení](../../technika/verze-mobilu.md), [stavové průchody UI](../../technika/prihlaseni-a-aktualizace-ui.md).

