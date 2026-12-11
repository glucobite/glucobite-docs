# Oura při otevření aplikace a obnova odznaků

[Reference](../README.md) · [Průchod serverem a mobilem](../../technika/oura-synchronizace.md) · [Uživatelský návod](../../uzivatel/oura.md)

Šest karet celé třídy OuraForegroundSync včetně callbacku. Dřívější sada 58 kontrol zůstává platná pro svůj vymezený rozsah; jedenáct karet klienta je nyní v úplné referenci s vlastními novými důkazy.

## Modul `mobile/lib/core/services/oura_foreground_sync.dart`

<a id="symbol-d4fa6eb1fcdff52e"></a>
### `OuraForegroundSync`

**ID:** `SYMBOL-d4fa6eb1fcdff52e` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:7`

```dart
class OuraForegroundSync
```

Drží stav automatického pokusu Oury při zobrazení aplikace.

**Vstupy, výsledek, účinky a meze:** Sdílená instance přežívá přestavění Přehledu. Vlastní čas posledního pokusu, generaci účtu, příznak běhu a čítač obnovaOdznaku. Stav je pouze procesní; nemá vlastní časovač ani trvalé úložiště. Dashboard jej volá při initState a resumed bez čekání. Služba sama nečte lifecycle, takže popředí je smlouva volajících, nikoliv další vnitřní kontrola. Nezapojena do CGM smyčky či WorkManageru v přečtené cestě.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

<a id="symbol-7dace70d74d1671e"></a>
### `OuraForegroundSync.new`

**ID:** `SYMBOL-7dace70d74d1671e` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:27`

```dart
OuraForegroundSync({
    OuraApiClient? api,
    DateTime Function()? hodiny,
    int Function()? generaceUctu,
  })  : _api = api,
        _hodiny = hodiny ?? DateTime.now,
        _generaceUctu = generaceUctu ?? (() => AccountScope.currentGeneration)
```

Sestaví koordinátor se zadaným klientem, hodinami a zdrojem generace účtu.

**Vstupy, výsledek, účinky a meze:** Volitelné api se použije před GetIt. Bez hodin je DateTime.now; bez generace callback na AccountScope.currentGeneration. Konstruktor síť nevolá, značky posledního pokusu jsou prázdné a notifier začíná nulou. Závislosti dovolují izolované kontroly bez Flutter runtime.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

<a id="symbol-b45d48fa45a0155d"></a>
### `OuraForegroundSync.new.@callback:1`

**ID:** `SYMBOL-b45d48fa45a0155d` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:33`

```dart
()
```

Při každém dotazu načte právě platnou generaci účtu.

**Vstupy, výsledek, účinky a meze:** Nulární callback vrací AccountScope.currentGeneration, nikoliv snímek při konstrukci. Použije se při startu pokusu i po čekání na API. Změna generace ruší časovou brzdu pro další pokus a brání obnově odznaků ze starého účtu.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

<a id="symbol-3a7090e85ce08e1e"></a>
### `OuraForegroundSync._klient`

**ID:** `SYMBOL-3a7090e85ce08e1e` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:52`

```dart
OuraApiClient? _klient()
```

Vybere explicitní nebo registrovaný Oura klient.

**Vstupy, výsledek, účinky a meze:** Pokud konstruktor dostal api, vrátí jej. Jinak se ptá GetIt.instance.isRegistered\<OuraApiClient> a při registraci klienta vyzvedne; bez registrace vrátí null. Samotné nalezení klienta neověřuje přihlášení či propojení prstenu. Chybu registru zachytává nadřazené naPopredi.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

<a id="symbol-c26999f644e393c4"></a>
### `OuraForegroundSync.smiZkusit`

**ID:** `SYMBOL-c26999f644e393c4` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:58`

```dart
bool smiZkusit(DateTime ted, int generace)
```

Rozhodne o souběhu a desetiminutové brzdě pokusu.

**Vstupy, výsledek, účinky a meze:** Při _bezi vrací False ještě před posouzením generace. Bez předchozího pokusu nebo při jiné generaci dovolí True. Zpětný skok hodin dovolí nový pokus; jinak vyžaduje nejméně 10 minut od posledního začátku, přesná rovnost projde. Funkce nic nezapisuje. Nový účet tedy neobchází právě běžící starý požadavek.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

<a id="symbol-499cd5ea1b1ff0b2"></a>
### `OuraForegroundSync.naPopredi`

**ID:** `SYMBOL-499cd5ea1b1ff0b2` · **Umístění:** `mobile/lib/core/services/oura_foreground_sync.dart:69`

```dart
Future<OuraSyncResult?> naPopredi()
```

Podle brzdy odešle tichý požadavek a případně vyvolá obnovu odznaků.

**Vstupy, výsledek, účinky a meze:** Načte nynější čas/generaci, otestuje smiZkusit a získá klienta. Bez klienta vrací null bez spotřeby brzdy. Před await zapne _bezi a zapíše čas i generaci pokusu; chybný požadavek proto brzdu také spotřebuje. Po syncIfStale při výsledku stahlNovaData a stále stejné generaci invaliduje tři cache a zvýší notifier. Vrací i výsledek starého účtu, ale bez jeho invalidace/notifieru; současný Dashboard návrat nepoužívá. Chybu zachytí, debugPrint a null. Finally uvolní _bezi jen volání, které jej získalo; přeskočení souběžného volání zámek předčasně neotevře. Neplánuje automatické opakování po selhání ani po změně účtu během běhu.

**Souvislosti:** [Koordinace a čerstvost](../../technika/oura-synchronizace.md) vysvětlují brzdu, generaci účtu a obnovu tří cache. [API](../../api/oura-synchronizace.md) určuje význam serverové odpovědi. Flutter obrazovka ani skutečný účet nebyly v těchto izolovaných kontrolách použity.

## Úplná současná reference

[Celý modul](oura-klient.md). Zachované vstupy starších odkazů:

<a id="symbol-1c9b5952fc8ad757"></a>

- [`OuraApiClient.syncIfStale`](oura-klient.md#symbol-1c9b5952fc8ad757).

<a id="symbol-12749bce12c89d98"></a>

- [`OuraApiClient.invalidateDashboardCache`](oura-klient.md#symbol-12749bce12c89d98).

<a id="symbol-9de48142da6c7885"></a>

- [`OuraSyncResult`](oura-klient.md#symbol-9de48142da6c7885).

<a id="symbol-24ff4e4be3186e7f"></a>

- [`OuraSyncResult.new`](oura-klient.md#symbol-24ff4e4be3186e7f).

<a id="symbol-ce8969f6b7192a31"></a>

- [`OuraSyncResult.fromJson`](oura-klient.md#symbol-ce8969f6b7192a31).

<a id="symbol-66f41d960ae5e174"></a>

- [`OuraSyncResult.fromJson.@map:1`](oura-klient.md#symbol-66f41d960ae5e174).

<a id="symbol-226e1de702c246ca"></a>

- [`OuraSyncResult.isFullSuccess`](oura-klient.md#symbol-226e1de702c246ca).

<a id="symbol-cef71de7d79a8553"></a>

- [`OuraSyncResult.isPartial`](oura-klient.md#symbol-cef71de7d79a8553).

<a id="symbol-9d170789d853b5ed"></a>

- [`OuraSyncResult.isSkipped`](oura-klient.md#symbol-9d170789d853b5ed).

<a id="symbol-62017a96ebe348b4"></a>

- [`OuraSyncResult.isError`](oura-klient.md#symbol-62017a96ebe348b4).

<a id="symbol-a359c2e77b19272c"></a>

- [`OuraSyncResult.stahlNovaData`](oura-klient.md#symbol-a359c2e77b19272c).
