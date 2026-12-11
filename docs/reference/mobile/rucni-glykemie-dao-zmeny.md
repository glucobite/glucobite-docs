# Ruční glykémie: místní úpravy a potvrzení DAO

[Reference](../README.md) · [Postup stavů a meze](../../technika/rucni-glykemie-mistni-zmeny.md) · [Dřívější DAO](glykemie-dao.md)

Zdrojový posudek z 5. listopadu 2026 doplňuje 27 nově evidovaných rolí a dvě změněné role. Jde o 12 metod a 17 callbacků v již existujícím souboru DAO. Nová identita v registru neznamená novou vydanou funkci aplikace. Původní přezkum z 20. října ani jeho běhové výsledky se neopakovaly. Žádná skutečná databáze, dotaz, server ani zařízení se při tomto posudku nespustily.

DAO je vrstva místního přístupu k tabulce. Tombstone znamená řádek s příznakem smazání; řádek může fyzicky zůstat uložený. Stav `synced` zde sám neprokazuje skutečné doručení požadavku. Callback `where` sestavuje SQL výraz nad popisem tabulky, nevyhodnocuje měření po jednom v Dartu.

Dvě již existující role si ponechávají původní ID. Ostatních 27 je ručně doložených podle aktuálních lexikálních rodičů; nevznikly spuštěním parseru. Generické cílové typy callbacků pocházejí z místního textu Drift 2.31.0; přesná analyzer inference se netvrdí.

U metod jsou mezery v signaturách sjednocené. Zápis `(t)` u anonymní funkce uvádí její parametry; vlastní výraz a výsledek popisuje příslušná karta. Zápis `() async { ... }` zkracuje tělo a nepředstavuje celou implementaci.

<a id="symbol-a04566b917dbcd59"></a>
## `GlucoseReadingDao.markSynced`

**ID:** `SYMBOL-a04566b917dbcd59` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:162–189`

```dart
Future<int> markSynced({required String localUuid, required int serverId})
```

**Parametry:** `localUuid` — `String` (povinný); `serverId` — `int` (povinný).

**Účel:** Doplní serverové ID a při potvrzení původního založení zachová mezitím čekající opravu nebo smazání.

**Vstupy:** localUuid: String; serverId: int. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<int>` s počtem dotčených řádků; nejde o bool ani potvrzení síťového přenosu.

**Postup:** V transakci nejprve podle localUuid aktualizuje řádky, jejichž syncStatus není v pending_update/deleted: zapíše serverId, synced a DateTime.now(). Potom pro stejné UUID se stavem v této dvojici zapíše jen serverId. Vrací n + m, součet počtů obou aktualizací.

**Účinky:** Dva místní zápisy přes Drift v transaction. U čekajících změn druhý zápis nemění hodnotu, isDeleted, stav ani updatedAtLocal.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Doložená přímá volání jsou v SyncService, mobile/lib/data/remote/sync_service.dart na řádcích 2300, 2316–2319 a 5270. Tyto callsite výrazy se čtou pouze jako návaznost; okolní větve synchronizace se zde znovu neposuzují. Metoda sama používá transakční callback a dva where callbacky.

**Životní cyklus a meze:** Filtry neomezují source, isCalibration ani isDeleted. Oddělení větví chrání uvedené dva stavy, nikoli libovolnou novější revizi nebo celý síťový souběh.

**Příklad — NOT_EXECUTED:** Záznam se stejným UUID a pending_update po potvrzení založení ponechá stav i místní hodnotu a pouze získá serverId.

<a id="symbol-0e688a54c57d4137"></a>
## `GlucoseReadingDao.markSynced.@where:1`

**ID:** `SYMBOL-0e688a54c57d4137` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:169–171`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** První filtr potvrzení založení.

**Vstupy:** DSL tabulky t, uzavřené localUuid a pevný seznam _cekajiciZmenyRucni.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid se rovná argumentu a syncStatus není v pending_update/deleted.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v markSynced; fyzický rozsah 169–171.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** UUID odpovídá, stav pending_update: tato první větev nevybírá řádek.

<a id="symbol-fcec29c1d66027b3"></a>
## `GlucoseReadingDao.markSynced.@transaction:1`

**ID:** `SYMBOL-fcec29c1d66027b3` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:166–188`

```dart
() async { ... }
```

**Typová mez:** `Future<T> Function()`. Typový parametr `T` je výsledkem transakce, zde podle návratové smlouvy rodiče `int` nebo `bool`; přesná inference closure se netvrdí.

**Účel:** Transakční tělo metody markSynced.

**Vstupy:** Bez formálních parametrů; uzavírá localUuid, serverId a instanci DAO.

**Výsledek:** `Future<int>` podle cílové smlouvy transakční funkce; přesný analyzer-inferovaný typ closure se netvrdí.

**Postup:** V transakci nejprve podle localUuid aktualizuje řádky, jejichž syncStatus není v pending_update/deleted: zapíše serverId, synced a DateTime.now(). Potom pro stejné UUID se stavem v této dvojici zapíše jen serverId. Vrací n + m, součet počtů obou aktualizací.

**Účinky:** Dva místní zápisy přes Drift v transaction. U čekajících změn druhý zápis nemění hodnotu, isDeleted, stav ani updatedAtLocal.

**Chyby:** Nemá vlastní catch; případná chyba putuje do transaction a volající metody. Konkrétní DB se nespouštěla.

**Vazby:** Předáno jako action jedinému transaction v markSynced; nejde o síťovou úlohu.

**Životní cyklus a meze:** Filtry neomezují source, isCalibration ani isDeleted. Oddělení větví chrání uvedené dva stavy, nikoli libovolnou novější revizi nebo celý síťový souběh.

**Příklad — NOT_EXECUTED:** Záznam se stejným UUID a pending_update po potvrzení založení ponechá stav i místní hodnotu a pouze získá serverId.

<a id="symbol-4fa10deabbd4dc98"></a>
## `GlucoseReadingDao.markSynced.@transaction:1.@where:2`

**ID:** `SYMBOL-4fa10deabbd4dc98` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:182–184`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Druhý filtr zachovávající čekající změnu.

**Vstupy:** DSL tabulky t, uzavřené localUuid a pevný seznam _cekajiciZmenyRucni.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid se rovná argumentu a syncStatus je v pending_update/deleted.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v markSynced; fyzický rozsah 182–184.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** UUID odpovídá, stav deleted: tato větev připraví omezený zápis pouze serverId.

<a id="symbol-a0917edc80c07de4"></a>
## `GlucoseReadingDao._jeUpravitelnaRucni`

**ID:** `SYMBOL-a0917edc80c07de4` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:211–214`

```dart
Expression<bool> _jeUpravitelnaRucni($GlucoseReadingsTableTable t)
```

**Parametry:** `t` — `$GlucoseReadingsTableTable` (povinný).

**Účel:** Sestaví společnou SQL podmínku pro místní úpravu nebo smazání ručního záznamu.

**Vstupy:** t: $GlucoseReadingsTableTable. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Expression<bool>`; nečte řádek ani nevrací bool pro konkrétní měření.

**Postup:** Vrátí konjunkci source.equals(zdrojRucni), isCalibration.equals(false) a isDeleted.equals(false). zdrojRucni je statické manual.

**Účinky:** Pouze vytváří SQL výraz. Sama nevolá get ani write.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji používá where callback v GlucoseReadingDao._upravitelnaRucni (řádek 219); následné úpravy a mazání ji získávají přes tento lookup.

**Životní cyklus a meze:** Neobsahuje podmínku serverId, syncStatus, času, vlastníka nebo fyziologické platnosti hodnoty.

**Příklad — NOT_EXECUTED:** Výraz obsahuje manual AND nekalibrační AND nesmazaný; i odmítnutý stav zůstává touto dílčí podmínkou přípustný.

<a id="symbol-b1ce00ec873fd815"></a>
## `GlucoseReadingDao._upravitelnaRucni`

**ID:** `SYMBOL-b1ce00ec873fd815` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:216–222`

```dart
Future<GlucoseReadingRow?> _upravitelnaRucni(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Načte nejvýše jeden místně upravitelný ruční záznam se zadaným UUID.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<GlucoseReadingRow?>`; při nenalezení null.

**Postup:** Select na glucoseReadingsTable omezí localUuid a _jeUpravitelnaRucni(t), nastaví limit(1) a zavolá getSingleOrNull().

**Účinky:** Místní čtecí dotaz při skutečném běhu, bez přímého zápisu.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaitují transakční těla upravitRucni (řádek 234) a smazatRucni (řádek 255). Používá _jeUpravitelnaRucni a vlastní where callback.

**Životní cyklus a meze:** Samostatné načtení neuzamyká síťovou revizi. Používá se uvnitř transakcí upravitRucni a smazatRucni; neprokazuje autorizaci uživatele.

**Příklad — NOT_EXECUTED:** Nenalezené UUID nebo smazaný či kalibrační záznam nedá použitelný výsledek a navazující úprava vrátí false.

<a id="symbol-0197ef23f72c80bb"></a>
## `GlucoseReadingDao._upravitelnaRucni.@where:1`

**ID:** `SYMBOL-0197ef23f72c80bb` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:219–219`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr načtení upravitelného ručního záznamu.

**Vstupy:** DSL tabulky t, uzavřené localUuid a výsledek pomocného výrazu _jeUpravitelnaRucni(t).

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid se rovná argumentu a současně platí _jeUpravitelnaRucni(t).

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v _upravitelnaRucni; fyzický rozsah 219–219.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Shodné UUID nestačí, je-li isCalibration=true.

<a id="symbol-c9d8054346d24fde"></a>
## `GlucoseReadingDao.upravitRucni`

**ID:** `SYMBOL-c9d8054346d24fde` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:229–248`

```dart
Future<bool> upravitRucni({required String localUuid, required double hodnota})
```

**Parametry:** `localUuid` — `String` (povinný); `hodnota` — `double` (povinný).

**Účel:** Přepíše místní hodnotu upravitelné ruční glykémie a nastaví odpovídající čekající stav.

**Vstupy:** localUuid: String; hodnota: double. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<bool>` podle počtu dotčených řádků, nikoli podle přijetí serverem.

**Postup:** V transaction načte _upravitelnaRucni. Při null vrátí false. Pro rejected zvolí pending, jinak pending_update. Podle localId zapíše value=hodnota, nový stav a DateTime.now(); vrátí n > 0.

**Účinky:** Místní update hodnoty, stavu a času; serverId se zde nemění.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Doložené přímé UI volání je v mobile/lib/presentation/pages/record_history/record_history_page.dart na řádcích 2648–2651. Před ním je null/mounted brána a po await kontrola mounted; celé dialogové zadání a jeho validace se tím nově neposuzují.

**Životní cyklus a meze:** Zdroj zde neověřuje rozsah, konečnost ani klinickou vhodnost hodnota. rejected má jinou větev než ostatní stavy; ani serverId=null nemění tuto volbu.

**Příklad — NOT_EXECUTED:** U rejected se oprava zařadí jako pending; u synced jako pending_update. Nenalezená upravitelná položka vede k false.

<a id="symbol-f526d90c37c146ed"></a>
## `GlucoseReadingDao.upravitRucni.@transaction:1`

**ID:** `SYMBOL-f526d90c37c146ed` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:233–247`

```dart
() async { ... }
```

**Typová mez:** `Future<T> Function()`. Typový parametr `T` je výsledkem transakce, zde podle návratové smlouvy rodiče `int` nebo `bool`; přesná inference closure se netvrdí.

**Účel:** Transakční tělo metody upravitRucni.

**Vstupy:** Bez formálních parametrů; uzavírá localUuid, hodnota a instanci DAO.

**Výsledek:** `Future<bool>` podle cílové smlouvy transakční funkce; přesný analyzer-inferovaný typ closure se netvrdí.

**Postup:** V transaction načte _upravitelnaRucni. Při null vrátí false. Pro rejected zvolí pending, jinak pending_update. Podle localId zapíše value=hodnota, nový stav a DateTime.now(); vrátí n > 0.

**Účinky:** Místní update hodnoty, stavu a času; serverId se zde nemění.

**Chyby:** Nemá vlastní catch; případná chyba putuje do transaction a volající metody. Konkrétní DB se nespouštěla.

**Vazby:** Předáno jako action jedinému transaction v upravitRucni; nejde o síťovou úlohu.

**Životní cyklus a meze:** Zdroj zde neověřuje rozsah, konečnost ani klinickou vhodnost hodnota. rejected má jinou větev než ostatní stavy; ani serverId=null nemění tuto volbu.

**Příklad — NOT_EXECUTED:** U rejected se oprava zařadí jako pending; u synced jako pending_update. Nenalezená upravitelná položka vede k false.

<a id="symbol-8b842566909cde10"></a>
## `GlucoseReadingDao.upravitRucni.@transaction:1.@where:1`

**ID:** `SYMBOL-8b842566909cde10` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:238–238`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr zápisu nové hodnoty.

**Vstupy:** DSL tabulky t a localId již načteného r uzavřeného v transakci.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localId se rovná localId právě načteného r.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v upravitRucni; fyzický rozsah 238–238.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Vybírá místní ID r; neporovnává původní hodnotu ani čas.

<a id="symbol-be8ca44f53170762"></a>
## `GlucoseReadingDao.smazatRucni`

**ID:** `SYMBOL-be8ca44f53170762` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:253–269`

```dart
Future<bool> smazatRucni(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Označí upravitelnou ruční glykémii místním příznakem smazání.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<bool>` podle počtu dotčených řádků.

**Postup:** V transaction načte _upravitelnaRucni a při null vrátí false. U rejected zvolí synced, jinak deleted. Podle localId zapíše isDeleted=true, zvolený stav a DateTime.now(); vrátí n > 0.

**Účinky:** Místní tombstone: řádek fyzicky nemaže, hodnotu ani serverId nepřepisuje.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Doložené přímé UI volání je v mobile/lib/presentation/pages/record_history/record_history_page.dart na řádku 2696. Před ním je potvrzovací/mounted brána a po await kontrola mounted; celý dialog ani stav obrazovky se tím nově neposuzují.

**Životní cyklus a meze:** rejected se označí synced, a proto nepatří do getteru čekajícího smazání se stavem deleted. Jde o zdrojovou volbu, ne nový důkaz stavu serveru.

**Příklad — NOT_EXECUTED:** Smazaný rejected záznam má isDeleted=true/synced; smazaný synced záznam má isDeleted=true/deleted.

<a id="symbol-1cc60fb52a43866a"></a>
## `GlucoseReadingDao.smazatRucni.@transaction:1`

**ID:** `SYMBOL-1cc60fb52a43866a` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:254–268`

```dart
() async { ... }
```

**Typová mez:** `Future<T> Function()`. Typový parametr `T` je výsledkem transakce, zde podle návratové smlouvy rodiče `int` nebo `bool`; přesná inference closure se netvrdí.

**Účel:** Transakční tělo metody smazatRucni.

**Vstupy:** Bez formálních parametrů; uzavírá localUuid a instanci DAO.

**Výsledek:** `Future<bool>` podle cílové smlouvy transakční funkce; přesný analyzer-inferovaný typ closure se netvrdí.

**Postup:** V transaction načte _upravitelnaRucni a při null vrátí false. U rejected zvolí synced, jinak deleted. Podle localId zapíše isDeleted=true, zvolený stav a DateTime.now(); vrátí n > 0.

**Účinky:** Místní tombstone: řádek fyzicky nemaže, hodnotu ani serverId nepřepisuje.

**Chyby:** Nemá vlastní catch; případná chyba putuje do transaction a volající metody. Konkrétní DB se nespouštěla.

**Vazby:** Předáno jako action jedinému transaction v smazatRucni; nejde o síťovou úlohu.

**Životní cyklus a meze:** rejected se označí synced, a proto nepatří do getteru čekajícího smazání se stavem deleted. Jde o zdrojovou volbu, ne nový důkaz stavu serveru.

**Příklad — NOT_EXECUTED:** Smazaný rejected záznam má isDeleted=true/synced; smazaný synced záznam má isDeleted=true/deleted.

<a id="symbol-8cdd07bc17da92bf"></a>
## `GlucoseReadingDao.smazatRucni.@transaction:1.@where:1`

**ID:** `SYMBOL-8cdd07bc17da92bf` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:259–259`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr místního tombstonu.

**Vstupy:** DSL tabulky t a localId již načteného r uzavřeného v transakci.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localId se rovná localId právě načteného r.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v smazatRucni; fyzický rozsah 259–259.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Smazání používá ID načteného r a nepřidává vlastní revizní podmínku.

<a id="symbol-69b52c411f6d7f73"></a>
## `GlucoseReadingDao.getRucniCekajiciOprava`

**ID:** `SYMBOL-69b52c411f6d7f73` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:272–283`

```dart
Future<List<GlucoseReadingRow>> getRucniCekajiciOprava({int limit = 200})
```

**Parametry:** `limit` — `int` (výchozí `200`).

**Účel:** Vybere čekající místní opravy ručních glykémií.

**Vstupy:** limit: int (výchozí 200). Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<List<GlucoseReadingRow>>` v pořadí určeném updatedAtLocal.

**Postup:** Select filtruje source=manual, isDeleted=false a syncStatus=pending_update, řadí updatedAtLocal vzestupně, použije limit a get().

**Účinky:** Čtecí dotaz, bez označení vybraných řádků za odeslané.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny při úvodním načítání seznamů úprav a smazání; tento transport má samostatný přijatý kontrakt. Zde getter sestavuje vlastní where/orderBy callbacky a nic neposílá.

**Životní cyklus a meze:** Nefiltruje serverId ani isCalibration, nekontroluje kladnost limit a nemá druhotné řazení shodných časů. Sama nic neodesílá.

**Příklad — NOT_EXECUTED:** Výchozí limit je 200; deleted nebo source jiné než manual do této podmínky nepatří.

<a id="symbol-05fe908db7de04c0"></a>
## `GlucoseReadingDao.getRucniCekajiciOprava.@where:1`

**ID:** `SYMBOL-05fe908db7de04c0` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:275–278`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr fronty ručních oprav.

**Vstupy:** DSL tabulky t a statické zdrojové hodnoty manual/pending_update; parametr limit se v této closure nepoužívá.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: source=manual AND isDeleted=false AND syncStatus=pending_update.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v getRucniCekajiciOprava; fyzický rozsah 275–278.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** manual/pending_update se serverId=null není tímto filtrem vyloučen.

<a id="symbol-dab057f4bf77aef7"></a>
## `GlucoseReadingDao.getRucniCekajiciOprava.@callback:1`

**ID:** `SYMBOL-dab057f4bf77aef7` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:280–280`

```dart
(t) => OrderingTerm.asc(t.updatedAtLocal)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `OrderClauseGenerator<T> = OrderingTerm Function(T tbl)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Sestaví vzestupné řazení pro getRucniCekajiciOprava.

**Vstupy:** DSL tabulky t předaná orderBy, nikoli konkrétní datový řádek.

**Výsledek:** OrderingTerm.asc(t.updatedAtLocal).

**Postup:** Vrátí jeden OrderingTerm pro updatedAtLocal ve vzestupném směru.

**Účinky:** Pouze výraz řazení; sama nic nečte a nezapisuje.

**Chyby:** Nezachytává výjimky a nevaliduje obsah budoucího výsledku dotazu.

**Vazby:** Jediný prvek seznamu orderBy v getRucniCekajiciOprava.

**Životní cyklus a meze:** Neobsahuje druhotné kritérium pro shodné časy ani stránkování. Pořadí není potvrzení přenosu.

**Příklad — NOT_EXECUTED:** Dvě položky se shodným updatedAtLocal nemají touto closure určené vzájemné pořadí.

<a id="symbol-d7eef591f29c6de2"></a>
## `GlucoseReadingDao.getRucniCekajiciSmazani`

**ID:** `SYMBOL-d7eef591f29c6de2` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:286–297`

```dart
Future<List<GlucoseReadingRow>> getRucniCekajiciSmazani({int limit = 200})
```

**Parametry:** `limit` — `int` (výchozí `200`).

**Účel:** Vybere čekající místní smazání ručních glykémií.

**Vstupy:** limit: int (výchozí 200). Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<List<GlucoseReadingRow>>`; vybrané řádky zůstávají v tabulce.

**Postup:** Select filtruje source=manual, isDeleted=true a syncStatus=deleted, řadí updatedAtLocal vzestupně, použije limit a get().

**Účinky:** Pouze čtecí dotaz při běhu.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny při úvodním načítání seznamů úprav a smazání; tento transport má samostatný přijatý kontrakt. Zde getter sestavuje vlastní where/orderBy callbacky a nic neposílá.

**Životní cyklus a meze:** Nefiltruje serverId ani isCalibration. Nezaručuje přesné pořadí při stejném updatedAtLocal a sama neprovádí serverové smazání.

**Příklad — NOT_EXECUTED:** Místní tombstone se stavem synced se nevybere; tombstone manual/deleted odpovídá podmínce.

<a id="symbol-73e4b14d0f1b3454"></a>
## `GlucoseReadingDao.getRucniCekajiciSmazani.@where:1`

**ID:** `SYMBOL-73e4b14d0f1b3454` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:289–292`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr fronty ručních smazání.

**Vstupy:** DSL tabulky t a statické zdrojové hodnoty manual/deleted; parametr limit se v této closure nepoužívá.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: source=manual AND isDeleted=true AND syncStatus=deleted.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v getRucniCekajiciSmazani; fyzický rozsah 289–292.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** manual/isDeleted=true/synced do této fronty nepatří.

<a id="symbol-cc31cac9dd9cf5a5"></a>
## `GlucoseReadingDao.getRucniCekajiciSmazani.@callback:1`

**ID:** `SYMBOL-cc31cac9dd9cf5a5` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:294–294`

```dart
(t) => OrderingTerm.asc(t.updatedAtLocal)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `OrderClauseGenerator<T> = OrderingTerm Function(T tbl)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Sestaví vzestupné řazení pro getRucniCekajiciSmazani.

**Vstupy:** DSL tabulky t předaná orderBy, nikoli konkrétní datový řádek.

**Výsledek:** OrderingTerm.asc(t.updatedAtLocal).

**Postup:** Vrátí jeden OrderingTerm pro updatedAtLocal ve vzestupném směru.

**Účinky:** Pouze výraz řazení; sama nic nečte a nezapisuje.

**Chyby:** Nezachytává výjimky a nevaliduje obsah budoucího výsledku dotazu.

**Vazby:** Jediný prvek seznamu orderBy v getRucniCekajiciSmazani.

**Životní cyklus a meze:** Neobsahuje druhotné kritérium pro shodné časy ani stránkování. Pořadí není potvrzení přenosu.

**Příklad — NOT_EXECUTED:** Dvě položky se shodným updatedAtLocal nemají touto closure určené vzájemné pořadí.

<a id="symbol-9993f23e3911d23f"></a>
## `GlucoseReadingDao.potvrditOdeslaniUpravy`

**ID:** `SYMBOL-9993f23e3911d23f` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:301–314`

```dart
Future<bool> potvrditOdeslaniUpravy(GlucoseReadingRow odeslano) async
```

**Parametry:** `odeslano` — `GlucoseReadingRow` (povinný).

**Účel:** Podmíněně ukončí čekání na odeslání konkrétní hodnoty úpravy.

**Vstupy:** odeslano: GlucoseReadingRow. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<bool>`; false může znamenat, že podmínka po místní změně již neodpovídá.

**Postup:** Update vyžaduje stejné localUuid, pending_update, isDeleted=false a value.equals(odeslano.value). Zapíše jen syncStatus=synced a vrátí n > 0.

**Účinky:** Mění pouze stav, ne serverId, hodnotu ani updatedAtLocal.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny po normálně dokončeném PATCH a bool výsledkem podmiňuje přírůstek počtu. Zde se nepřebírá znovu síťový nebo backendový kontrakt.

**Životní cyklus a meze:** Neporovnává timestamp, updatedAtLocal ani revizi. Opakovaná úprava na stejnou hodnotu není tímto filtrem rozlišena. Neověřuje source ani isCalibration.

**Příklad — NOT_EXECUTED:** Jiná aktuální hodnota nepřejde na synced; stejná hodnota s novějším časem touto podmínkou stále projít může.

<a id="symbol-eab1e47407c1b100"></a>
## `GlucoseReadingDao.potvrditOdeslaniUpravy.@where:1`

**ID:** `SYMBOL-eab1e47407c1b100` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:304–308`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr potvrzení odeslané hodnoty.

**Vstupy:** DSL tabulky t a uzavřený objekt odeslano, z něhož se používá localUuid a value; čas se nepoužívá.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid=odeslano.localUuid AND syncStatus=pending_update AND isDeleted=false AND value=odeslano.value.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v potvrditOdeslaniUpravy; fyzický rozsah 304–308.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Stejná hodnota s jiným updatedAtLocal není sama důvodem vyloučení.

<a id="symbol-27f98246f9c00898"></a>
## `GlucoseReadingDao.vratitNaZalozeni`

**ID:** `SYMBOL-27f98246f9c00898` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:317–328`

```dart
Future<int> vratitNaZalozeni(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Přeřadí čekající nesmazanou opravu do stavu pro založení.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<int>`, nikoli bool.

**Postup:** Update podle localUuid, pending_update a isDeleted=false zapíše jen pending a vrátí počet dotčených řádků.

**Účinky:** Mění pouze syncStatus; serverId nenuluje a updatedAtLocal nemění.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny v catch větvi PATCH při DioException se statusem 404. Samotná tato DAO metoda žádný POST nespouští.

**Životní cyklus a meze:** Název není důkaz úplného obnovení záznamu ani serverové akce. Filtr neobsahuje source, kalibraci nebo revizi.

**Příklad — NOT_EXECUTED:** Odpovídající pending_update přejde na pending, ale stávající serverId zůstane.

<a id="symbol-37db5165afc147f1"></a>
## `GlucoseReadingDao.vratitNaZalozeni.@where:1`

**ID:** `SYMBOL-37db5165afc147f1` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:320–323`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr návratu opravy do pending.

**Vstupy:** DSL tabulky t, uzavřené localUuid a statický stav pending_update.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid odpovídá, syncStatus=pending_update a isDeleted=false.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v vratitNaZalozeni; fyzický rozsah 320–323.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Tombstone isDeleted=true neodpovídá ani se shodným UUID.

<a id="symbol-7ff8fc4b719ff4f3"></a>
## `GlucoseReadingDao.potvrditSmazani`

**ID:** `SYMBOL-7ff8fc4b719ff4f3` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:332–343`

```dart
Future<int> potvrditSmazani(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Ukončí čekání místního tombstonu na smazání.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<int>` s počtem dotčených řádků.

**Postup:** Update podle localUuid, isDeleted=true a syncStatus=deleted zapíše pouze synced.

**Účinky:** Tombstone ponechá isDeleted=true, řádek fyzicky nemaže a čas nepřepisuje.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny po normálně dokončeném DELETE nebo v jeho catch větvi při DioException 404; vrácený int přičítá do počtu. Síťové větve mají samostatný kontrakt.

**Životní cyklus a meze:** Neporovnává hodnotu, čas ani revizi; nefiltruje source nebo serverId a sama neposílá požadavek.

**Příklad — NOT_EXECUTED:** deleted tombstone přejde na synced, ale zůstane skryt příznakem isDeleted=true.

<a id="symbol-9e0c1fb7b8f91b20"></a>
## `GlucoseReadingDao.potvrditSmazani.@where:1`

**ID:** `SYMBOL-9e0c1fb7b8f91b20` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:335–338`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr potvrzení tombstonu.

**Vstupy:** DSL tabulky t, uzavřené localUuid a statický stav deleted.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid odpovídá, isDeleted=true a syncStatus=deleted.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v potvrditSmazani; fyzický rozsah 335–338.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** Nesmazaná položka s chybně nastaveným deleted neodpovídá.

<a id="symbol-f3f04003e1869c7f"></a>
## `GlucoseReadingDao.prijmoutSmazaniZeServeru`

**ID:** `SYMBOL-f3f04003e1869c7f` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:347–357`

```dart
Future<int> prijmoutSmazaniZeServeru(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Promítne oznámené serverové smazání do místního tombstonu podle UUID.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<int>` s počtem dotčených řádků.

**Postup:** Update filtruje jen localUuid a zapíše isDeleted=true, syncStatus=synced a DateTime.now().

**Účinky:** Mění příznak smazání, stav a místní čas; fyzický řádek i hodnota zůstávají.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny v catch větvi PATCH při DioException se statusem 409. Doložení calleru není schválení serverového původu nebo celé statusové smlouvy.

**Životní cyklus a meze:** Nechrání pending_update ani novější revizi, nefiltruje source, kalibraci, serverId nebo předchozí stav. Samotné jméno nedokládá pravost serverové odpovědi.

**Příklad — NOT_EXECUTED:** I místní pending_update se stejným UUID může tímto voláním přejít na smazaný/synced.

<a id="symbol-d29c69b0909fae0a"></a>
## `GlucoseReadingDao.prijmoutSmazaniZeServeru.@where:1`

**ID:** `SYMBOL-d29c69b0909fae0a` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:349–349`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr přijetí serverového smazání.

**Vstupy:** DSL tabulky t a uzavřené localUuid; další vstup do podmínky nevstupuje.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví jedinou podmínku t.localUuid.equals(localUuid): sloupec localUuid se rovná uzavřenému argumentu localUuid.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v prijmoutSmazaniZeServeru; fyzický rozsah 349–349.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** pending_update se shodným UUID tento filtr nevyloučí.

<a id="symbol-95e7f86efd2a6213"></a>
## `GlucoseReadingDao.oznacitZmenuOdmitnutou`

**ID:** `SYMBOL-95e7f86efd2a6213` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:361–374`

```dart
Future<int> oznacitZmenuOdmitnutou(String localUuid)
```

**Parametry:** `localUuid` — `String` (povinný).

**Účel:** Označí čekající opravu nebo smazání za odmítnutou změnu.

**Vstupy:** localUuid: String. Jde o argumenty zdroje, nikoli čtení skutečných uživatelských hodnot.

**Výsledek:** `Future<int>` s počtem dotčených řádků.

**Postup:** Update podle localUuid a syncStatus v pending_update/deleted zapíše rejected a DateTime.now().

**Účinky:** Mění stav a čas; hodnotu, isDeleted ani serverId nepřepisuje.

**Chyby:** Tělo nezachytává výjimky Drift ani nepřevádí chybu na výsledek; běhová závislost se zde neověřovala.

**Vazby:** Přímo ji awaituje SyncService._pushRucniGlykemieZmeny v catch větvi PATCH při DioException 403/422 a DELETE při DioException 403; ostatní transportní větve se popisují v samostatné synchronizační kartě.

**Životní cyklus a meze:** Neobsahuje porovnání původně odeslané hodnoty/času/revize ani omezení source. Stav pending do této dvojice nepatří.

**Příklad — NOT_EXECUTED:** Čekající deleted lze označit rejected se zachováním isDeleted=true; běžné pending se tímto filtrem nezmění.

<a id="symbol-d3b4ab3fa5b9ed1c"></a>
## `GlucoseReadingDao.oznacitZmenuOdmitnutou.@where:1`

**ID:** `SYMBOL-d3b4ab3fa5b9ed1c` · **Zdroj:** `mobile/lib/data/local/dao/glucose_reading_dao.dart:364–366`

```dart
(t)
```

**Parametry:** `t` — `UNANNOTATED` (bez vlastní typové anotace; cílový kontrakt Drift).

**Typová mez:** `Expression<bool> Function(T table)`. Typový parametr `T` označuje DSL tabulky; tento přezkum nespouští analyzer.

**Účel:** Filtr odmítnutých čekajících změn.

**Vstupy:** DSL tabulky t, uzavřené localUuid a pevný seznam _cekajiciZmenyRucni.

**Výsledek:** `Expression<bool>` pro SQL filtr, nikoli Dart bool vyhodnocený pro každý řádek.

**Postup:** Sestaví podmínku: localUuid odpovídá a syncStatus je v pending_update/deleted.

**Účinky:** Sama jen sestaví výraz. Výběr nebo zápis provede až dotaz nadřazené metody.

**Chyby:** Nepřidává catch, validaci identifikátoru ani převod chyby dotazu.

**Vazby:** Předána do where v oznacitZmenuOdmitnutou; fyzický rozsah 364–366.

**Životní cyklus a meze:** Platí pouze uvedené členy této podmínky; žádná další revizní, uživatelská nebo síťová ochrana se nedovozuje.

**Příklad — NOT_EXECUTED:** pending není členem dvojice čekajících změn a neodpovídá.

## Rozsah důkazů

Vlastní bezpečné čtení pokrývá změněné a nové role na řádcích 148–374. Starý `markSynced` byl srovnán s přesnou strukturovanou kopií rodiče o otisku `6673bb…`. Shodné úseky ostatních rolí jsou doloženy jen otisky a mapou řádků; nejde o nové čtení jejich těl. Celá třída se tímto znovu nepřejímá. Síťová synchronizace, změny na serveru, uživatelské dialogy a klinická vhodnost hodnot zůstávají mimo tento úzký rozsah.
