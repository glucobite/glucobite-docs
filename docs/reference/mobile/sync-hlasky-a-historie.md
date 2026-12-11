# Synchronizace: hlášky, neodeslané dávky a historie smazané léčby

[Reference](../README.md) · [Synchronizace](../../technika/synchronizace.md) · [Uživatelský postup](../../uzivatel/synchronizace.md)

Čtyři zde uvedené definice z rozsáhlé služby SyncService. Přezkum 22. října 2026; deset izolovaných kontrol vykonalo tři původní metody včetně callbacku s výslovnými náhradami DAO a historie v paměti. Nejde o úplnou referenci všech 229 inventarizovaných definic této služby ani o skutečnou synchronizaci telefonu.

## Modul `mobile/lib/data/remote/sync_service.dart`

<a id="symbol-03493164ed8da0fc"></a>
### `SyncService.textNeodeslanePoleKatalogu`

**ID:** `SYMBOL-03493164ed8da0fc` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1912`

```dart
static String textNeodeslanePoleKatalogu(List<String> pole)
```

Sestaví důvod, proč se úprava předlohy katalogu na serveru nepotvrdila, přestože místní hodnota zůstává v telefonu.

**Vstupy, výsledek, účinky a meze:** Přijme seznam technických klíčů a přeloží známé názvy v jejich původním pořadí: název, sacharidy, porce, jednotka, kategorie, kcal, bílkoviny, tuky, vláknina a hmotnost porce. Neznámý klíč nechá doslova, neodstraňuje duplicity. Doplní společný prefix kNeodeslanoServerNeumi a větu „V telefonu zůstává vaše hodnota.“ Vrací text, sama nečte ani nemění databázi. I prázdný seznam vytvoří text s prázdným výčtem; samotná hláška není potvrzením shody se serverem.

**Souvislosti:** [Fronta a opakování](../../technika/fronta-a-opakovani.md) vysvětluje čekání a retry. [Synchronizace](../../technika/synchronizace.md) propojuje domény a server; [návod](../../uzivatel/synchronizace.md) pomáhá vyřešit konkrétní záznam. Zápis historie a odstranění řádku jsou samostatné kroky.

<a id="symbol-b3cc272851e7ba80"></a>
### `SyncService.textNeodeslanePoleKatalogu.@map:1`

**ID:** `SYMBOL-b3cc272851e7ba80` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:1928`

```dart
(k)
```

Přeloží jeden klíč neodeslaného pole na popisek pro uživatele.

**Vstupy, výsledek, účinky a meze:** Z lokální konstantní mapy vrací popisek, při chybějícím klíči vrací původní řetězec. Bez zápisu, lokalizační služby nebo zvláštního filtrování; jeho výsledky spojí volající čárkou.

**Souvislosti:** [Fronta a opakování](../../technika/fronta-a-opakovani.md) vysvětluje čekání a retry. [Synchronizace](../../technika/synchronizace.md) propojuje domény a server; [návod](../../uzivatel/synchronizace.md) pomáhá vyřešit konkrétní záznam. Zápis historie a odstranění řádku jsou samostatné kroky.

<a id="symbol-0d572714d8ae6ff6"></a>
### `SyncService._hlasitNeodeslatelneDavky`

**ID:** `SYMBOL-0d572714d8ae6ff6` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:2481`

```dart
Future<void> _hlasitNeodeslatelneDavky(StringBuffer log)
```

Zahrne trvale neodeslané dávky do výsledku právě probíhajícího synchronizačního cyklu.

**Vstupy, výsledek, účinky a meze:** Načte počet přes countNeodeslatelne. Chybu čtení zapíše do předaného StringBuffer a skončí bez doménového výsledku; nelze ji vydávat za nulový počet. Přesná nula nic nehlásí. Jiný počet zapíše do logu a předá _domainFail doménu insulin_neodeslano a text „… dávek se na server nedostalo (odmítnutá dávka, oprava nebo smazání) — zkontrolujte je v historii“. Metoda sama nepřepisuje dávky ani neobnovuje jejich odesílání; doména insulin tím automaticky neselhává. Volá ji _pushInsulinDoses po upsertech a smazáních.

**Souvislosti:** [Fronta a opakování](../../technika/fronta-a-opakovani.md) vysvětluje čekání a retry. [Synchronizace](../../technika/synchronizace.md) propojuje domény a server; [návod](../../uzivatel/synchronizace.md) pomáhá vyřešit konkrétní záznam. Zápis historie a odstranění řádku jsou samostatné kroky.

<a id="symbol-5f4a30d88d4b164a"></a>
### `SyncService._ukoncitZachranuSmazanouNaServeru`

**ID:** `SYMBOL-5f4a30d88d4b164a` · **Umístění:** `mobile/lib/data/remote/sync_service.dart:3951`

```dart
Future<void> _ukoncitZachranuSmazanouNaServeru(
    RescueEventRow ev,
    int serverId,
    StringBuffer log,
  )
```

Dokončí místní odstranění záznamu léčby hypoglykémie, o němž příslušná serverová odpověď říká, že už neexistuje.

**Vstupy, výsledek, účinky a meze:** Přijme místní RescueEventRow, serverové ID a StringBuffer. Sekvenčně čeká na hardDelete(localId) a hardDeleteByServerId(serverId), potom zapíše vysvětlení do logu. Tyto kroky leží před try, jejich chyba se proto šíří volajícímu. Následuje pokus o záznam typu rescue_sync do NotificationCenter: místní datum/čas, známé sacharidy zaokrouhlené toStringAsFixed(0), jinak žádné gramy, nový identifikátor a payload historie. Nevyvolává zde vyskakovací notifikaci ani nové podání léčby. Chybu přípravy/záznamu historie jen loguje; již provedená smazání nevrací. Titulek a text historie bere v APK 1.47.0+63 (sestavené 17. 11. 2026, nainstalované, instalace nahlášena 19. 11. 2026) z lokalizace přes `l10nProNotifikace` (klíče `rescueDeletedElsewhereTitle` a `rescueDeletedElsewhereBody` s časem a gramy), v APK 1.46.2+62 nainstalovaném 17. 11. 2026 jsou pevně české. Česká podoba vyká a je beze změny. Automatickou obnovu záznamu nevytváří.

**Souvislosti:** [Fronta a opakování](../../technika/fronta-a-opakovani.md) vysvětluje čekání a retry. [Synchronizace](../../technika/synchronizace.md) propojuje domény a server; [návod](../../uzivatel/synchronizace.md) pomáhá vyřešit konkrétní záznam. Zápis historie a odstranění řádku jsou samostatné kroky.

