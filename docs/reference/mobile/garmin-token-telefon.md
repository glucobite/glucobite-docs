# GarminTokenService: reference telefonu

Tato reference popisuje všech 11 vlastních definic `mobile/lib/core/services/garmin_token_service.dart` a samostatně sedm polí. Zachovává původní ID úspěšné inventury. Všechny karty jsou ověřené čtením stejného 164řádkového snímku, SHA-256 `0fd0a674475f0033c57d4decb21058ea55b9cfdc6b3742460666fb48ff3f940e`; nový parser, úložiště ani síť nebyly spuštěny. Kontext odpovídá 25. říjnu 2026. [Technický tok](../../technika/garmin-token-telefon.md) a [obsluha kompatibilní obrazovky](../../uzivatel/garmin-parovani.md#starší-kompatibilní-obrazovka) vysvětlují použití.

## Definice

### 1. GarminTokenService

<a id="symbol-d4ddc52cc02b47ee"></a>

**SYMBOL-d4ddc52cc02b47ee** · řádky 6–164. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
class GarminTokenService
```

**Účel a role:** Spravuje telefonní kopii dlouhodobého Garmin device tokenu pro starší ruční kompatibilní cestu.

**Vstupy a předpoklady:** `Dio` s uživatelskou autentizací, `FlutterSecureStorage`, staré SharedPreferences, místní hodiny a backend odpověď.

**Výstup:** Služba s načtením, místním posouzením dnů, novým vydáním a úklidem; žádný token se automaticky nepřenáší do hodinek.

**Postup a větve:** Při prvním čtení zkusí legacy migraci, pak čte secure token/expiry. Pro obnovu požádá server o nový token a uloží token a místní expiry odděleně.

**Vedlejší účinky:** Secure read/write/delete, legacy prefs read/remove, POST auth/device-token a debug logy bez explicitního tokenového řetězce.

**Chyby a zotavení:** Lokální existence, datum nebo void z úklidu neověřují podpis, fyzický výmaz ani serverové odvolání. Nejde o současný GarminPairPage flow.

**Volající a závislosti:** Injection registruje singleton; starší GarminCIQSettingsPage čte/generuje, foreground inicializační údržba obnovuje, auth cleanup maže.

**Čas a souběh:** Vlastní timer nemá. Migrační flag není in-flight mutex a žádný save/clear nemá account-generation ani pořadový zámek.

**Příklad a ověření:** `EX-GARMIN-TOKEN-03`: Pokus vrátí; stará expiry není v této větvi odstraněna; flag zůstává true. `EX-GARMIN-TOKEN-29`: Metoda zachytí síťovou chybu a vrátí null; opakování může vydat další JTI. `EX-GARMIN-TOKEN-36`: Bez vlastní generační kontroly mohou pozdější secure zápisy znovu vytvořit kopii; podmíněná zdrojová možnost. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 2. GarminTokenService.new

<a id="symbol-61f99a0f7270d6ab"></a>

**SYMBOL-61f99a0f7270d6ab** · řádky 17–19. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
GarminTokenService({required Dio dio, FlutterSecureStorage? secureStorage})
      : _dio = dio,
        _secureStorage = secureStorage ?? const FlutterSecureStorage()
```

**Účel a role:** Vloží HTTP klienta a vybere secure storage pro službu.

**Vstupy a předpoklady:** Povinné `Dio` dio a volitelné `FlutterSecureStorage?` secureStorage.

**Výstup:** GarminTokenService se dvěma final referencemi a výchozím migračním flagem false.

**Postup a větve:** Ponechá vložené `Dio` a při null storage vytvoří const `FlutterSecureStorage`.

**Vedlejší účinky:** Pouze konstrukce referencí; samotný konstruktor nečte token ani neprovádí HTTP.

**Chyby a zotavení:** Neprovádí registraci GetIt, migraci nebo ověření dostupnosti platformní storage.

**Volající a závislosti:** Injection předává apiClient.dio; případná testovací konstrukce může dosadit storage.

**Čas a souběh:** Synchronní vytvoření; další operace sdílejí stav téže instance.

**Příklad a ověření:** `EX-GARMIN-TOKEN-01`: Reference Dio zachována, zvoleno výchozí const storage; žádné čtení nebo HTTP. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 3. GarminTokenService._migrateLegacyIfNeeded

<a id="symbol-487275310867d351"></a>

**SYMBOL-487275310867d351** · řádky 33–59. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<void> _migrateLegacyIfNeeded()
```

**Účel a role:** Pokusí se převést starý nešifrovaný token a expiraci do secure storage.

**Vstupy a předpoklady:** _legacyMigrationDone, SharedPreferences klíče token/expiry a aktuální secure token.

**Výstup:** `Future<void>`; flag označuje zahájení pokusu, nikoli potvrzené dokončení převodu.

**Postup a větve:** Při true ihned návrat, jinak true před I/O. Načte legacy token; null vrátí bez dalšího úklidu. Při null secure tokenu zapíše token a případnou legacy expiry. Pak odstraní oba legacy klíče.

**Vedlejší účinky:** Případné dva secure zápisy, dvě prefs odstranění a diagnostický log migrace.

**Chyby a zotavení:** Celý blok chybu pohltí. Flag se nevrací na false, částečné zápisy nemají rollback. Existující secure token brání i přenosu případně chybějící secure expiry.

**Volající a závislosti:** getToken a getExpiry před svým vlastním čtením; stejné klíče používají generateNewToken a clearToken.

**Čas a souběh:** Flag se nastaví před prvním await. Souběžný druhý čtenář nečeká na sdílené dokončení a může přečíst stav před prvním převodem.

**Příklad a ověření:** `EX-GARMIN-TOKEN-02`: Návrat bez prefs I/O; true nepotvrzuje, že dřívější pokus uspěl. `EX-GARMIN-TOKEN-03`: Pokus vrátí; stará expiry není v této větvi odstraněna; flag zůstává true. `EX-GARMIN-TOKEN-04`: Secure token a datum zapsány postupně, potom oba prefs klíče odstraněny. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 4. GarminTokenService.getToken

<a id="symbol-bc1484cff2e26543"></a>

**SYMBOL-bc1484cff2e26543** · řádky 61–72. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<String?> getToken()
```

**Účel a role:** Načte místně uložený starší device token bez jeho zobrazení.

**Vstupy a předpoklady:** Implicitní secure storage a případná jednorázová migrace.

**Výstup:** `Future<String?>`; null může být absence nebo chyba čtení, neprázdnost se neověřuje.

**Postup a větve:** Await _migrateLegacyIfNeeded, potom await secure read token key. Výjimku tohoto čtení zachytí a vrátí null.

**Vedlejší účinky:** Čtení storage a nepřímo možná migrační I/O/log.

**Chyby a zotavení:** Neověřuje JWT exp, účet nebo serverové odvolání. Prázdný uložený řetězec se může vrátit jako nenull.

**Volající a závislosti:** GarminCIQSettingsPage._loadState; migrační a secure-storage kontexy.

**Čas a souběh:** Asynchronní; neobsahuje vlastní in-flight sdílení nebo zachycení účtové generace.

**Příklad a ověření:** `EX-GARMIN-TOKEN-09`: Druhý nečeká na první a může číst před jeho secure zápisem. `EX-GARMIN-TOKEN-10`: getToken null, odlišit od důkazu absence nebo fyzického výmazu. `EX-GARMIN-TOKEN-11`: getToken vrátí nenull prázdný řetězec; neprázdnost nekontroluje. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 5. GarminTokenService.getExpiry

<a id="symbol-46ba77bdfaacf6a8"></a>

**SYMBOL-46ba77bdfaacf6a8** · řádky 74–84. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<DateTime?> getExpiry()
```

**Účel a role:** Načte a zkusí rozparsovat místní datum expirace telefonní kopie tokenu.

**Vstupy a předpoklady:** Secure expiry řetězec a migrační stav.

**Výstup:** `Future<DateTime?>`; null pro chybějící hodnotu, neparsovatelné datum nebo chybu čtení.

**Postup a větve:** Await migrace, await expiry read, při nenull `DateTime.tryParse`, jinak null.

**Vedlejší účinky:** Čtení a případná migrační I/O; diagnostický log při chybě.

**Chyby a zotavení:** Nečte JWT obsah ani existenci tokenu a nesrovnává datum se serverem. Pásmo vyplývá z uloženého textu.

**Volající a závislosti:** getDaysUntilExpiry a starší GarminCIQSettingsPage._loadState.

**Čas a souběh:** Asynchronní čtení; místní datum může být neaktuální či nesouladné po částečných zápisech.

**Příklad a ověření:** `EX-GARMIN-TOKEN-12`: getExpiry null, dny null; potřeba obnovy false, isExpired true. `EX-GARMIN-TOKEN-22`: days null, needsRenewal false, isExpired true, UI zelený text null dni. `EX-GARMIN-TOKEN-37`: Tři čtení nejsou atomická a mohou zobrazit hodnoty z různých okamžiků. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 6. GarminTokenService.getDaysUntilExpiry

<a id="symbol-fd7e6497f91b85e3"></a>

**SYMBOL-fd7e6497f91b85e3** · řádky 86–91. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<int?> getDaysUntilExpiry()
```

**Účel a role:** Odvodí celé místní dny do uložené expirace.

**Vstupy a předpoklady:** `DateTime?` z getExpiry a `DateTime.now` v telefonu.

**Výstup:** `Future<int?>`; celé dny, null při chybějící/neurčitelné expiraci.

**Postup a větve:** Await getExpiry; při null vrátí null. Jinak expiry.difference(`DateTime.now`()).inDays.

**Vedlejší účinky:** Čte místní čas a přes getExpiry také secure storage. První čtení může navíc vyvolat migrační zápisy tokenu/data, odstranění legacy prefs a diagnostické logy; sama metoda nový token nevydává.

**Chyby a zotavení:** Navzdory stručnému komentáři nekontroluje token: nenull dny mohou existovat i bez tokenu. inDays zkracuje směrem k nule a nejde o přesný JWT exp.

**Volající a závislosti:** needsRenewal, isExpired a GarminCIQSettingsPage._loadState.

**Čas a souběh:** Nyní se bere až po dokončeném čtení; zbytek kratší než den je 0, i když je kladný nebo mírně záporný.

**Příklad a ověření:** `EX-GARMIN-TOKEN-12`: getExpiry null, dny null; potřeba obnovy false, isExpired true. `EX-GARMIN-TOKEN-13`: getDays = 31, needsRenewal false, isExpired false; UI přesto šedé podle tokenu. `EX-GARMIN-TOKEN-14`: days = 31, needsRenewal false, isExpired false. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 7. GarminTokenService.needsRenewal

<a id="symbol-85c9b22318c130fa"></a>

**SYMBOL-85c9b22318c130fa** · řádky 93–98. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<bool> needsRenewal()
```

**Účel a role:** Rozhodne, zda má jednorázová údržba zkusit nově vydat token.

**Vstupy a předpoklady:** Nullable celé dny z getDaysUntilExpiry a konstanta 30 dnů.

**Výstup:** `Future<bool>`; false pro null, jinak true při days<=30.

**Postup a větve:** Načte dny; neznámé datum znamená bez obnovy, jinak porovná včetně rovnosti a záporných dnů.

**Vedlejší účinky:** Přes getDaysUntilExpiry/getExpiry čte čas a storage a může nepřímo vyvolat legacy migraci včetně zápisů, odstranění a logů. Sama neposílá POST ani notifikaci.

**Chyby a zotavení:** Zkrácené celé dny znamenají, že např. 30 dnů a část dne může už vyhovět. Existence tokenu ani přenos do hodinek se nekontrolují.

**Volající a závislosti:** checkAndRenewIfNeeded; místní technické pravidlo stáří.

**Čas a souběh:** Jednorázové vyhodnocení, nikoli vlastní plánovač. Současné jiné volání se nezamyká.

**Příklad a ověření:** `EX-GARMIN-TOKEN-12`: getExpiry null, dny null; potřeba obnovy false, isExpired true. `EX-GARMIN-TOKEN-13`: getDays = 31, needsRenewal false, isExpired false; UI přesto šedé podle tokenu. `EX-GARMIN-TOKEN-14`: days = 31, needsRenewal false, isExpired false. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 8. GarminTokenService.isExpired

<a id="symbol-a6c320d05cb571d8"></a>

**SYMBOL-a6c320d05cb571d8** · řádky 100–105. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<bool> isExpired()
```

**Účel a role:** Vyhodnotí místní stav expirace podle celých dnů.

**Vstupy a předpoklady:** Nullable celé dny z getDaysUntilExpiry.

**Výstup:** `Future<bool>`; true při null nebo days<=0, jinak false.

**Postup a větve:** Při absenci data vrátí true; jinak porovná celé dny s nulou.

**Vedlejší účinky:** Přes getDaysUntilExpiry/getExpiry čte čas a storage; první čtení může nepřímo spustit migrační zápisy, odstranění legacy klíčů a logy. Sama server nic neodvolává ani nevydává.

**Chyby a zotavení:** Kladný zbytek kratší než den se také jeví jako expirovaný. Opačně lze mít budoucí expiry bez tokenu a dostat false. Není to serverová autorizace.

**Volající a závislosti:** Ve čtených běžných callerových cestách je UI rozhodování vlastní _daysLeft; isExpired je dostupný helper bez doloženého přímého produkčního volání.

**Čas a souběh:** Asynchronní jednorázové čtení; není tokenovým timerem ani odvoláním.

**Příklad a ověření:** `EX-GARMIN-TOKEN-12`: getExpiry null, dny null; potřeba obnovy false, isExpired true. `EX-GARMIN-TOKEN-13`: getDays = 31, needsRenewal false, isExpired false; UI přesto šedé podle tokenu. `EX-GARMIN-TOKEN-14`: days = 31, needsRenewal false, isExpired false. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 9. GarminTokenService.generateNewToken

<a id="symbol-706c0049eec78391"></a>

**SYMBOL-706c0049eec78391** · řádky 107–136. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<String?> generateNewToken()
```

**Účel a role:** Požádá backend o nový device token a uloží telefonní kopii s místním datem.

**Vstupy a předpoklady:** Sdílené `Dio`, pevný device_type garmin_ciq a device_name Garmin Venu SQ 2; odpověď device_token a nullable int expires_in_days.

**Výstup:** `Future<String?>`; nenull řetězec po obou místních zápisech, jinak null.

**Postup a větve:** POST auth/device-token; null token vrátí null. Dny jako int nebo 365; expiry=`DateTime.now`()+Duration(days). Zápis tokenu, zápis expiry, flag=true, log a vrácení tokenu.

**Vedlejší účinky:** Serverové vydání nového přístupu, dva samostatné secure zápisy a log místního data. Nenahraje nic do hodinek.

**Chyby a zotavení:** Catch všech běžných výjimek vrátí null i po serverovém vydání či prvním zápisu. Neprázdnost tokenu a kladnost dnů se nevalidují; chybný typ odpovědi může spadnout do catch. Neodvolává staré tokeny.

**Volající a závislosti:** Starší settings._generate a checkAndRenewIfNeeded; backend create_device_token a register_issued_token jsou již existující kontrakty.

**Čas a souběh:** Místní expiry se počítá po odpovědi, nikoli z JWT exp. Souběžné generate/clear/změna účtu nemají místní generaci ani mutex; aktuální Bearer přidává sdílený klient.

**Příklad a ověření:** `EX-GARMIN-TOKEN-23`: Použije 365, spočte místní now po odpovědi, dva zápisy, flag true, vrátí token. `EX-GARMIN-TOKEN-24`: Použije 7, nikoli 365; statický UI text 365 se nepřepočte. `EX-GARMIN-TOKEN-25`: Není místně odmítnuto; uloží datum podle místního now a vrátí nenull token při úspěšném I/O. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 10. GarminTokenService.checkAndRenewIfNeeded

<a id="symbol-9e40b09f2144dceb"></a>

**SYMBOL-9e40b09f2144dceb** · řádky 138–145. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<bool> checkAndRenewIfNeeded()
```

**Účel a role:** Provede nejvýše jeden pokus obnovy, pokud místní dny vyhoví prahu.

**Vstupy a předpoklady:** needsRenewal a případně generateNewToken.

**Výstup:** `Future<bool>`; true pouze při nenull výsledku generateNewToken.

**Postup a větve:** Při false needsRenewal ihned false. Jinak log, await generateNewToken a kontrola newToken!=null.

**Vedlejší účinky:** Nepřímo POST a secure zápisy; zde jen diagnostický log. Notifikaci případně vlastní caller.

**Chyby a zotavení:** True znamená návrat nenull tokenu ze služby, ne jeho přenos či aktivaci na hodinkách. Null expiry nevyvolá obnovu.

**Volající a závislosti:** BackgroundCgmService._runDailyMaintenance; samostatná initialize cesta plánuje jeho volání.

**Čas a souběh:** Nemá vlastní timer; více souběžných callerů nemá společnou obnovovací bránu.

**Příklad a ověření:** `EX-GARMIN-TOKEN-28`: Prázdný řetězec projde jako nenull; může dát true checkAndRenew a úspěch UI. `EX-GARMIN-TOKEN-31`: checkAndRenew false a nevydává token. `EX-GARMIN-TOKEN-32`: checkAndRenew true; caller může požádat o oznámení, neprokazuje instalaci do hodinek. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

### 11. GarminTokenService.clearToken

<a id="symbol-ecabfab91cf43287"></a>

**SYMBOL-ecabfab91cf43287** · řádky 147–163. Klasifikace: zachovaná kompatibilní služba, individuální významová karta.

```dart
Future<void> clearToken()
```

**Účel a role:** Zkusí odstranit telefonní secure i starší prefs kopie tokenu a expirace.

**Vstupy a předpoklady:** Dvě secure a dvě prefs položky týchž místních klíčů.

**Výstup:** `Future<void>`; návrat bez propagované chyby není potvrzení smazání každé položky.

**Postup a větve:** V prvním try sekvenčně delete token a expiry, při chybě log. V druhém try získá prefs a sekvenčně remove obou klíčů; chybu druhé větve pohltí bez logu.

**Vedlejší účinky:** Místní odstranění uložených údajů; žádný serverový revoke request.

**Chyby a zotavení:** První chyba může přeskočit druhé smazání v daném try. Není rollback, verifikace výmazu ani reset migračního flagu. Jiné souběžné vydání může následně zapsat novou kopii.

**Volající a závislosti:** AuthRepositoryImpl._forceCleanup přes GetIt best-effort; případné platformní úklidy ostatních vrstev jsou samostatné.

**Čas a souběh:** Asynchronní dva nezávislé chráněné bloky; nemá pořadovou nebo účtovou bránu.

**Příklad a ověření:** `EX-GARMIN-TOKEN-34`: Druhé secure delete se přeskočí; prefs blok se přesto zkusí, void bez potvrzení všech smazání. `EX-GARMIN-TOKEN-35`: Prefs expiry remove se může přeskočit; druhá chyba potlačena, void. `EX-GARMIN-TOKEN-36`: Bez vlastní generační kontroly mohou pozdější secure zápisy znovu vytvořit kopii; podmíněná zdrojová možnost. Jde o ručně odvozená, neprovedená očekávání. Úložiště, API ani aplikace nebyly volány; přesné vstupy jsou interně zachované pod uvedenými ID. Výpočty dnů patří k `CALC-GARMIN-LEGACY-PHONE-EXPIRY`.

## Pole a konstanty

Pole jsou doplňkové kontrakty, nikoli sedm dalších raw symbolů. Klíče úložiště nejsou oddělené podle účtu a místní expirace není serverové JWT `exp`.

### GarminTokenService._tokenKey

```dart
static const String _tokenKey = 'garmin_device_token';
```

Řádky 22–22; FIELD-GARMIN-TOKEN-01.

**Účel a role:** Určí společné jméno secure a starší prefs kopie tokenu.

**Vstupy a předpoklady:** Const `String` garmin_device_token, bez jednotky.

**Výstup:** Klíč pro čtení, zápis a mazání.

**Postup a větve:** Stejný literál se používá v obou úložištích při migraci a úklidu.

**Vedlejší účinky:** Sám nic nečte ani neukládá.

**Chyby a zotavení:** Klíč nemá vlastní account suffix; izolaci musí zajistit životní cyklus a úklid, nikoli tento název.

**Volající a závislosti:** _migrateLegacyIfNeeded, getToken, generateNewToken a clearToken.

**Čas a souběh:** Konstanta pro instanci/proces, sama není expirací nebo autentizací.

### GarminTokenService._expiryKey

```dart
static const String _expiryKey = 'garmin_token_expiry';
```

Řádky 23–23; FIELD-GARMIN-TOKEN-02.

**Účel a role:** Určí klíč lokálního textového data expirace telefonní kopie.

**Vstupy a předpoklady:** Const `String` garmin_token_expiry.

**Výstup:** Klíč secure/prefs expiry údaje.

**Postup a větve:** Migrace kopíruje původní text; generate zapíše vlastní ISO8601 datum.

**Vedlejší účinky:** Sama konstanta bez I/O.

**Chyby a zotavení:** Datum je oddělené od tokenu a jeho JWT exp; může chybět nebo být nesouladné.

**Volající a závislosti:** Migrace, getExpiry, generateNewToken a clearToken.

**Čas a souběh:** Neobsahuje účetní generaci ani verzi serverového tokenu.

### GarminTokenService._renewDaysBeforeExpiry

```dart
static const int _renewDaysBeforeExpiry = 30;
```

Řádky 24–24; FIELD-GARMIN-TOKEN-03.

**Účel a role:** Stanoví místní práh pro jednorázové rozhodnutí o novém vydání.

**Vstupy a předpoklady:** Const int s hodnotou 30, jednotka celé dny podle Duration.inDays.

**Výstup:** Práh pro needsRenewal.

**Postup a větve:** Při nenull days se testuje days<=30 včetně rovnosti.

**Vedlejší účinky:** Sama žádný timer nebo POST nespustí.

**Chyby a zotavení:** Prahování celých dnů může vyhovět i při 30 dnech a zlomku dne; nejde o přesný třicetidenní deadline serveru.

**Volající a závislosti:** needsRenewal → checkAndRenewIfNeeded → caller údržby.

**Čas a souběh:** Vlastní technická konstanta, nikoli uživatelské či klinické nastavení.

### GarminTokenService._tokenValidityDays

```dart
static const int _tokenValidityDays = 365;
```

Řádky 25–25; FIELD-GARMIN-TOKEN-04.

**Účel a role:** Dodá záložní počet dnů při chybějící platnosti odpovědi.

**Vstupy a předpoklady:** Const int s hodnotou 365, jednotka dnů.

**Výstup:** Fallback pro nullable int expires_in_days.

**Postup a větve:** Generate použije přijatý int, při null hodnotu 365; není zde clamp nebo ověření kladnosti.

**Vedlejší účinky:** Sama bez I/O.

**Chyby a zotavení:** Nemusí přesně odpovídat JWT exp; místní now se bere po doručení odpovědi.

**Volající a závislosti:** generateNewToken a jeho `DateTime.now`().add(Duration(days:...)).

**Čas a souběh:** Počítá lokální datum telefonní kopie, neprodlužuje serverový token sama.

### GarminTokenService._dio

```dart
final Dio _dio;
```

Řádky 27–27; FIELD-GARMIN-TOKEN-05.

**Účel a role:** Drží klienta pro vydání tokenu přes uživatelský účet.

**Vstupy a předpoklady:** Final `Dio` vložené konstruktorem; běžně sdílené apiClient.dio.

**Výstup:** Reference pro POST /api/v1/auth/device-token.

**Postup a větve:** Generate použije stejný klient, autentizaci přidává jeho interceptor.

**Vedlejší účinky:** Volající přes referenci může odeslat HTTP.

**Chyby a zotavení:** Služba nepřidává vlastní account-generation extra ani CancelToken; běžné chování sdíleného interceptoru není zárukou původní identity delšího flow.

**Volající a závislosti:** Konstruktor, injection registrace a generateNewToken.

**Čas a souběh:** Žije s instancí služby; služba klienta nevytváří ani nezavírá.

### GarminTokenService._secureStorage

```dart
final FlutterSecureStorage _secureStorage;
```

Řádky 28–28; FIELD-GARMIN-TOKEN-06.

**Účel a role:** Drží secure úložiště pro telefonní token a místní expiry.

**Vstupy a předpoklady:** Final `FlutterSecureStorage`; vložená náhrada nebo výchozí const instance.

**Výstup:** Reference pro read/write/delete klíčů.

**Postup a větve:** Každé I/O je samostatný await; služba neprovádí společnou transakci ani potvrzovací re-read po zápisu/mazání.

**Vedlejší účinky:** Migrace, čtení, nové uložení a úklid.

**Chyby a zotavení:** Výjimky bývají místně pohlcené; návrat null/void není důkaz absence či fyzického smazání všech kopií. Skutečná platforma nebyla otevřena.

**Volající a závislosti:** Všechny storage metody služby a volitelný konstruktorový override.

**Čas a souběh:** Souběžné operace nemají vlastní mutex nebo storage generaci.

### GarminTokenService._legacyMigrationDone

```dart
bool _legacyMigrationDone = false;
```

Řádky 31–31; FIELD-GARMIN-TOKEN-07.

**Účel a role:** Zabrání opakovanému migračnímu pokusu v téže instanci.

**Vstupy a předpoklady:** Bool false po konstrukci.

**Výstup:** True znamená zahájený migrační pokus nebo dokončené nové generování, nikoli ověřený převod.

**Postup a větve:** Migrace nastaví true před prvním await; generate po obou zápisech. Clear ji nemění.

**Vedlejší účinky:** Pouze paměťový stav ovlivňující další čtení.

**Chyby a zotavení:** Po chybě migrace zůstává true a nečeká na sdílený in-flight `Future`. Druhý čtenář může přeskočit ještě běžící migraci.

**Volající a závislosti:** _migrateLegacyIfNeeded a generateNewToken.

**Čas a souběh:** Přetrvá do zániku instance; nová instance začne false, není to persistentní version marker.

## Role, pravidlo a hranice ověření

V primárním souboru není žádná vlastní anonymní closure, takže role anonymních callbacků nepřibývají. Volání časovače, dialogu a schránky leží v kontextových souborech a nepřidávají se sem podruhé. Pravidlo místních dnů je technická heuristika, bez klinického tvrzení. Přímé volání `isExpired` není v běžných ověřených produkčních cestách doložené. Jednotlivé I/O operace nejsou transakční a návraty `null`, `false` či `void` mají přesné významy uvedené v kartách.
