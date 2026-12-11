# Reference textu o senzoru, pruhu a oznámení

[Reference](../README.md) · [Výklad textů a hranic](../../technika/cgm-pruh-a-oznameni.md) · [Monitoring](../../technika/stav-monitorovani-na-pozadi.md)

Devět karet: všech pět čistých pomocníků, formátovač a obálka oznámení, Dashboard detektor a jeho callback. 61 kontrol čistého Dart a 18 kontrol původního detektoru s výslovnými náhradami závislostí. Odesílací obálka je pouze staticky přečtená. Desátá karta (stav Syai pro text oznámení 41) popisuje definici přidanou do vydaného APK 1.41.0+55, shodnou v APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře; je přečtená ze zdroje, ne vykonaná. Karty kontroly odpojeného zdroje a textu oznámení 41 popisují vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i současný kód repozitáře (liší se jen komentářem); dřívější vykonání formátovače se týká revize `acea272d`, nové větve jsou přečtené ze zdroje. Od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) se v repozitáři liší i cesty ve výzvách k přihlášení: pruh, oznámení 41 a varování Přehledu radí Menu → Senzor místo Nastavení → Senzory. Starší APK 1.46.0+60 má ještě dřívější znění. Zkušební APK 1.46.0+60, které vzniklo 13. 11. 2026 ve VM z revize `4eba05415`, je postavené ze zdroje, který tuto změnu už obsahuje; druhé zkušební APK téhož čísla z revize `d4ab4f08e` je neobsahuje. „APK 1.46.0+60“ na této stránce znamená APK, které měl majitel nainstalované od 12. do 16. 11. 2026; od 16. 11. 2026 má APK 1.46.1+61 a od 17. 11. 2026 APK 1.46.2+62, která změnu od `9b636bf08` obsahují.


**Platnost dotčených služeb:** 23. října porovnáno všech 17 definic NotificationService a devět dříve popsaných metod pozadí. Současné texty používají společný katalog. Z BackgroundCgmService se tím nepřebírá celá síťová smyčka ani start služby; nové prahové metody mají samostatnou referenci. [Rozsah 66 kontrol](../../vyvoj/overeni-dokumentace.md#overeni-alarmy-texty-opakovani-20261023).

## Modul `mobile/lib/core/services/cgm_bez_senzoru.dart`

<a id="symbol-1478986bdccb77c9"></a>
### `maNedavnaCgmData`

**ID:** `SYMBOL-1478986bdccb77c9` · **Umístění:** `mobile/lib/core/services/cgm_bez_senzoru.dart:27`

```dart
bool maNedavnaCgmData({
  required int? posledniMereniMs,
  required DateTime ted,
  Duration okno = kCgmNedavnaDataOkno,
})
```

Posoudí čas měření pro text o nepřihlášeném senzoru.

**Vstupy, výsledek, účinky a meze:** PosledniMereniMs je epoch v milisekundách; null a nekladné hodnoty vracejí False. Spočítá rozdíl od ted. Čas více než 5 minut v budoucnosti odmítne, přesně 5 minut přijme. Minulé měření přijímá do okno včetně, výchozích 30 minut. Nevstupuje do něj hodnota glykémie, původ dat ani stav alarmů. Vlastní kratší okno nemění pěti­minutovou budoucí toleranci. Jde o pravidlo textu, nikoliv znovu ověřený medicínský práh.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-35dc7d0ae47f5c42"></a>
### `novejsiMereniMs`

**ID:** `SYMBOL-35dc7d0ae47f5c42` · **Umístění:** `mobile/lib/core/services/cgm_bez_senzoru.dart:44`

```dart
int? novejsiMereniMs(int? a, int? b)
```

Vybere větší ze dvou kladných časových značek.

**Vstupy, výsledek, účinky a meze:** Nulovou, zápornou a chybějící značku vyřadí. Pokud zbude jedna, vrátí ji; u dvou vrátí větší, při rovnosti druhou se stejnou hodnotou. Neověřuje budoucnost. Dashboard teprve následně testuje stáří vybraného maxima; nesmyslně budoucí větší značka proto může překrýt druhé platné nedávné měření.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-ba205f1c3e0d87e6"></a>
### `textPruhuBezSenzoru`

**ID:** `SYMBOL-ba205f1c3e0d87e6` · **Umístění:** `mobile/lib/core/services/cgm_bez_senzoru.dart:51`

```dart
String textPruhuBezSenzoru({
  required String zdroje,
  required bool nedavnaData,
})
```

Sestaví český text pruhu pro stav bez živého senzoru v telefonu.

**Vstupy, výsledek, účinky a meze:** Zdrojové názvy vkládá do závorky z argumentu zdroje. Při nedavnaData=True říká, že data chodí ze serveru se zpožděním a alarmy se počítají z nich; jinak tvrdí nedostupnost živých hodnot i alarmů. Obě varianty končí výzvou k přihlášení s cestou: v repozitáři od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) Menu → Senzor, ve starším APK 1.46.0+60 ještě Nastavení → Senzory. Funkce sama neověřuje zdroj, připojení, oprávnění ani vykonání alarmu; je pouze formátovač dodaného boolu a názvů.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-c7ced176d7cf337e"></a>
### `textNotifikaceBezSenzoru`

**ID:** `SYMBOL-c7ced176d7cf337e` · **Umístění:** `mobile/lib/core/services/cgm_bez_senzoru.dart:65`

```dart
String textNotifikaceBezSenzoru({
  required bool nedavnaData,
  String zdroje = 'Libre ani Dexcom',
})
```

Vytvoří tělo oznámení bez živého senzoru pro notifikaci 41.

**Vstupy, výsledek, účinky a meze:** Volí podle nedavnaData mezi stejným významem serverových dat a nedostupných alarmů. Názvy zdrojů dostává parametrem `zdroje` (výchozí „Libre ani Dexcom“); jediný volající v BackgroundCgmService je skládá z `CgmSourceRegistry.catalog` přes `spojZdrojeDoVety`. Vrací pouze český text, notifikaci sama neposílá. Výzva „Přihlaste se: …“ má v repozitáři od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) cestu Menu → Senzor; starší APK 1.46.0+60 ještě Nastavení → Senzory. CgmDisconnectNotice ji používá až po prioritních chybách přihlášení, resetu a Dexcomu.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-2e0f65dbc64d6624"></a>
### `jePruhBezSenzoruInformativni`

**ID:** `SYMBOL-2e0f65dbc64d6624` · **Umístění:** `mobile/lib/core/services/cgm_bez_senzoru.dart:81`

```dart
bool jePruhBezSenzoruInformativni(String zprava)
```

Rozpozná text, který se má vykreslit žlutě.

**Vstupy, výsledek, účinky a meze:** Vrací startsWith přesného českého prefixu V telefonu není přihlášený žádný senzor. Není to typový stav. Samotný prefix stačí; úvodní mezera nebo jiný jazyk neprojde. _CgmSourceWarningBanner podle výsledku volí DT.warn místo DT.bad. Překlad textu bez odpovídající změny klasifikace by mohl změnit barvu.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

## Modul `mobile/lib/core/services/background_cgm_service.dart`

<a id="symbol-bdebf5f03bed5650"></a>
### `BackgroundCgmService._checkCgmSourceDisconnected`

**ID:** `SYMBOL-bdebf5f03bed5650` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5845`

```dart
static Future<void> _checkCgmSourceDisconnected(
    SharedPreferences prefs,
  )
```

Podle uložených příznaků, desetiminutové hystereze a dvanáctihodinové brzdy zobrazí, nechá nebo zruší oznámení 41.

**Vstupy, výsledek, účinky a meze:** Přečte reset úložiště, selhání Dexcom přihlášení, zrcadlo žádného živého zdroje, nedostupný backend token, čas posledního oznámení a začátek souvislé živosti. Reset, Dexcom a token platí hned; „žádný živý zdroj“ až když trvá alespoň 10 minut. Příznak začátek živosti smaže; bez příznaku po dřívějším oznámení se začátek živosti založí. Rozhodnutí vrací [`id41Krok`](mobilni-ochrany-r1-md.md#symbol-2575a8d3a589b339): bez příznaku a bez oznámení nic (jen úklid začátku živosti); bez příznaku zrušení až po alespoň 10 minutách souvislé živosti, dřív oznámení i brzda zůstanou; při zrušení nejprve smaže čas oznámení a začátek živosti, pak zavolá `cancel(41)`, jehož chybu jen zaloguje. S platným příznakem před uplynutím 12 hodin od posledního oznámení nic nepošle; rovnost projde. Jinak sestaví text přes cgmDisconnectNotice s uloženým posledním měřením a stavem Syai, awaituje _showNotification(id=41, channelId=_signalLostChannelId) a až následně zapíše nynější čas. Čas „žádného živého zdroje“ nebo oznámení v budoucnosti zobrazení odkládá. Metoda nemá vlastní catch kolem čtení, zápisu ani zobrazení; zachytí je volající průchod. Glukózové prahy nevyhodnocuje. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře; liší se jen komentářem. Je přečtený ze zdroje, žádné oznámení nebylo odesláno.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-34eddbeb3fb1abb9"></a>
### `BackgroundCgmService.cgmDisconnectNotice`

**ID:** `SYMBOL-34eddbeb3fb1abb9` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:6012`

```dart
static ({String title, String body}) cgmDisconnectNotice({
    required int? resetAt,
    required int? loginFailedAt,
    required int? tokenUnavailableAt,
    required String? tokenFaultCode,
    // U12 / B2: `null` = nevíme o žádné hodnotě ⇒ původní text beze změny.
    int? posledniMereniMs,
    DateTime? ted,
    // 🔌 ZK-3 (Zkušebna Z, 27. 10. 2026): stav Syai. Zapnuté Syai, které
    // mlčí, je PŘESNÝ důvod „žádného živého zdroje" ⇒ notifikace řekne totéž
    // co pruh na Přehledu (`dashboard_bloc`, `textSyaiNedodava`), ⛔ obecné
    // „není přihlášený žádný senzor". `null` = nevíme ⇒ text beze změny.
    SyaiStavPripojeni? syaiStav,
  })
```

Vybere titulek a tělo vysvětlení odpojené cesty ke glykémii.

**Vstupy, výsledek, účinky a meze:** Vstupní příznaky jsou časové značky nebo null; zde se testuje přítomnost, ne stáří. Priorita: tokenUnavailableAt → resetAt → loginFailedAt → mlčící Syai → obecný chybějící senzor. Tokenová chyba má zvláštní secure_storage_unreadable text. Větev Syai („Syai neposílá hodnoty“) platí jen bez resetu úložiště a bez selhání Dexcomu, se známým `syaiStav` a jen když pro něj [`textSyaiNedodava`](syai-texty.md#symbol-ea8b782834354cf8) vrátí text (nic nepřišlo nebo Syai mlčí); vypnuté, připojené nebo teprve čekající Syai i `null` dávají dosavadní texty. Obecná větev používá posledniMereniMs a ted (bez hodnoty DateTime.now) k třicetiminutovému rozlišení a názvy zdrojů z registru zdrojů spojené do věty. Vrací Dart record(title,body), nic nezapisuje. Volající musí rozhodnout, zda vůbec existuje důvod oznámení. Popis větví platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře. Od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) se tělo v repozitáři liší ve dvou textech: reset úložiště a selhání Dexcomu radí Menu → Senzor místo Nastavení → Senzory; starší APK 1.46.0+60 má dřívější znění. Dřívější izolované vykonání všech kombinací priorit se týkalo revize `acea272d` bez parametru `syaiStav`; větev Syai a názvy z registru jsou přečtené ze zdroje, nikoli vykonané.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-814fc579b3142f47"></a>
### `BackgroundCgmService._syaiStavNehazi`

**ID:** `SYMBOL-814fc579b3142f47` · **Umístění:** `mobile/lib/core/services/background_cgm_service.dart:5956`

```dart
/// ZK-3: stav Syai pro text notifikace id 41; chyba ⇒ `null` (text beze
  /// změny). ⛔ Nemění kanál, prioritu ani podmínku zobrazení.
  static SyaiStavPripojeni? _syaiStavNehazi(SharedPreferences prefs)
```

Vrátí stav připojení Syai pro text oznámení 41, nebo null.

**Vstupy, výsledek, účinky a meze:** Zavolá `SyaiNastaveni.stav` s předvolbami a aktuálním časem; při výjimce vrátí `null` bez zápisu a hlášení. Kontrola odpojeného zdroje výsledek předá jako `syaiStav` do textu oznámení 41. Mění jen text; o zobrazení, kanálu ani glukózových alarmech nerozhoduje. Jak stav Syai mění text, popisuje karta [`cgmDisconnectNotice`](#symbol-34eddbeb3fb1abb9) výše. Popis platí pro vydané APK 1.41.0+55, APK 1.46.0+60, APK 1.46.2+62 nainstalované 17. 11. 2026 i pro současný kód repozitáře (přidáno v `c58c7884d`, tělo shodné); je přečtený ze zdroje, nikoli vykonaný.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md), [celý průchod synchronizace](../../technika/cgm-synchronizace-celek.md).

## Modul `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart`

<a id="symbol-f6016662f9a2bda9"></a>
### `DashboardBloc._detectCgmSourceWarning`

**ID:** `SYMBOL-f6016662f9a2bda9` · **Umístění:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:488`

```dart
Future<String?> _detectCgmSourceWarning()
```

Sestaví první použitelné varování o telefonním zdroji, přihlášení a monitorování.

**Vstupy, výsledek, účinky a meze:** Nejprve načte a reloadne prefs. Vrací při resetu úložiště, poté nedostupném backend tokenu a selhání Dexcom přihlášení. Následně čte živé zdroje registru. Bez živého zdroje zapíše `cgmNoLiveSourceAt` pouze při jeho dosavadní nepřítomnosti, vybere maximum `currentGlucose.timestamp` a `prefLastReadingTsKey` a hned vrátí text podle stáří. První marker tak může stárnout pro desetiminutovou vstupní hysterézi ID 41; samotný banner však nečeká na její rozhodnutí. Tato větev neprověří pozdější zdraví monitoru ani oprávnění notifikací. Při živém zdroji marker odstraní; je-li monitoring zapnutý, posoudí novější FGS/WM cyklus proti timeoutu (ne FG cyklus). Pak kontroluje oprávnění notifikací s vlastním potlačením chyby pluginu a nakonec konfiguraci Dexcom bez telefonního připojení. Jinak null. Vnější běžnou chybu loguje a vrací null; null není dokladem úplné kontroly. Původní starší tělo bylo historicky vykonáno s paměťovými náhradami, ale změna R‑1 byla nyní jen staticky revalidována; [current reference](mobilni-ochrany-r1-md.md#r-1--id-41) ji neprohlašuje za nový běh. Texty resetu úložiště a obou variant „Dexcom není přihlášen“ radí v repozitáři od commitu `9b636bf08` (13. 11. 2026; ve vydaných APK od 1.46.1+61, u majitele od 20. 11. 2026 APK 1.48.1+65 se stejným kódem aplikace jako 1.48.0+64, předtím od 19. 11. 2026 1.48.0+64, 1.47.0+63 a od 17. 11. 2026 1.46.2+62) Menu → Senzor; starší APK 1.46.0+60 ještě Nastavení → Senzory.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.

<a id="symbol-fe7e92b4a31c5511"></a>
### `DashboardBloc._detectCgmSourceWarning.@fold:1`

**ID:** `SYMBOL-fe7e92b4a31c5511` · **Umístění:** `mobile/lib/presentation/pages/dashboard/dashboard_bloc.dart:620`

```dart
(acc, t)
```

Vybere novější čas dokončení služby na pozadí nebo WorkManageru.

**Vstupy, výsledek, účinky a meze:** Akumulátor začíná null; callback vrací první čas nebo přísně novější t, při rovnosti ponechá dosavadní. Předchozí whereType odstraní null. Čas popředí nevstupuje. Výsledné stáří kontroluje nadřazená funkce pouze ve větvi se živým zdrojem a zapnutým monitoringem.

**Souvislosti:** [Pruh a oznámení](../../technika/cgm-pruh-a-oznameni.md) vysvětlují časové meze, rozdílné podklady a priority. [Evidence ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-cgm-texty) odděluje výpočet textu od skutečné služby, oprávnění a alarmu.
