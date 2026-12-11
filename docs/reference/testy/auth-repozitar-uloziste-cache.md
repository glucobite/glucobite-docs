# Testy přihlášení: repozitář, úložiště a úklid cache

**Vlastník oblasti:** vývoj / mobilní testy přihlášení.  
**Stav ověření:** ručně přečtený zdroj; source-only, `NOT_EXECUTED`.  
**Dokumentovaný stav:** zdrojový snímek z 6. listopadu 2026. Nejde o verzi APK, runtime ověření ani testový PASS.

| Zdrojový soubor | SHA-256 celého přečteného souboru | Řádky |
|---|---|---:|
| `mobile/test/auth/auth_repository_test.dart` | `d27d88c015dd94126ea9acd47f7835a8a9be5233bb14b568a1d4cfe113d1dc1e` | 187 |
| `mobile/test/auth/auth_storage_test.dart` | `309e51d937f4f282657b53d5096f6d20a6054be2172527a9a941f97f4150ac0f` | 244 |
| `mobile/test/auth/auth_wearable_intent_cache_cleanup_failopen_test.dart` | `f0e21bdaf3c459a543bfed776fff34936aec02b16313c51ad5cdd12279eed37d` | 103 |

[Reference](../README.md) · [Vrstvy testů přihlášení](../../vyvoj/testy-jidla-a-prihlaseni.md) · [Repozitář přihlášení](../mobile/prihlaseni.md) · [Úložiště a platnost](../mobile/platnost-prihlaseni.md) · [Konfigurace a klíče](../mobile/konfigurace-a-klice-predvoleb.md) · [Cache zdrojů](../mobile/zdroje-cache-a-karty.md)

Tři související mobilní testové moduly popisují delegování přihlášení a odhlášení, práci s lokálním úložištěm a očekávaný úklid cache při nedostupných preferences. Reference vychází z ruční četby současného zdroje. **Tyto testové sady zde nebyly spuštěny.** Každý níže uvedený výsledek je assert contract: co by test při svém spuštění požadoval, nikoli nově zjištěný PASS.

V souborech je 27 terminálních testových callbacků, 102 dalších callbacků uvnitř těchto případů a 33 jiných identit pro vlastní mock třídy, lifecycle a registraci. Počet 129 jmen obsahujících marker `@test` proto není počet test cases. Přesné seznamy případů jsou níže; vlastní pomocné definice mají oddělený popis. Identita vnořeného callbacku se nemaže ani nepřeznačuje na rodičovskou funkci.

Fixture hodnoty přihlašovacích údajů, tokenů a identifikátorů jsou záměrně symbolické. Software klíče jako `access_token` označují testované položky úložiště, ne skutečný token. Reference nedokládá bezpečnost platformního úložiště, skutečnou autorizaci, doručování ani funkčnost konkrétního telefonu. Importované produkční a SDK implementace nejsou tímto čtením nově schváleny.

## Jak číst náhrady a scope

Prázdné třídy `extends Mock implements …` samy nemají vlastní čtecí, zápisový nebo síťový algoritmus. `when` vybírá očekávané volání, `thenAnswer` zde dodává fixture hodnotu nebo prázdnou asynchronní odpověď a `verify`/`verifyNever` popisují požadované interakce. Vnořené callbacky pro tyto registrace, volání a matchery jsou v evidenci přiřazené konkrétnímu testu nebo jeho přípravě. Nejsou automaticky dalšími test cases.

Testovanými objekty jsou importované `AuthRepositoryImpl`, `AuthStorage`, `AuthStateNotifier` a `WearableIntentCache`. Jejich spolupracovníci jsou nahrazeni jen tam, kde to zdroj výslovně ukazuje. Tato reference nepřebírá výsledky starších U9 modulů s jinými názvy a nevydává nové source assertions za skutečný běh aplikace.

## Společné kontrakty vlastních pomocných definic

Následující výklad platí pro pomocné definice a jejich ID v jednotlivých modulech; nepřidává jim produkční ani SDK implementaci.

- Všechny tři vstupní funkce mají lokální signaturu `void main()`: nemají argumenty ani návratovou hodnotu pro volajícího. Inicializují uvedené testové prostředí a registrují přípravy, skupiny a případy. Volajícím je testovací framework; samotná registrace není výsledek testu.
- Callbacky `group` a `setUp` nemají vlastní parametry. Používají proměnné zachycené z příslušného `main`; skupiny registrují případy a přípravy vytvářejí mocky, testované objekty a popsaný počáteční stav. Nemají explicitní doménovou návratovou hodnotu. Příprava se uplatňuje před případem, nikoli jako samostatný test case.
- Vnořené setup selectory předají konkrétní volání mocku; answer callbacky přijmou nepoužitý parametr od mockovacího rozhraní a asynchronně vrátí uvedenou fixture, `null` nebo žádnou hodnotu. Jejich vstupem je zachycená příprava a dané mock volání. Nemají vlastní rozhodování o skutečném účtu či úložišti a jejich ID zůstávají vázaná na vlastníka přípravy.
- Prázdné třídy `MockAuthApi`, `MockAuthStorage` a `MockCookieJar` deklarují rozhraní `AuthApi`, `AuthStorage` a `PersistCookieJar`; `MockFlutterSecureStorage` deklaruje `FlutterSecureStorage`. Nemají vlastní metody ani vlastní konstruktorové tělo. Jejich instance vznikají v přípravě a chování se zadává stuby; zděděné chování `Mock` ani produkční rozhraní zde nejsou znovu přezkoumány.
- Jediný místní `tearDown` je bezparametrický callback a po případu deleguje na `debugSet(null)` testové cache. Návratový kontrakt importovaného helperu se tímto čtením nerozšiřuje. Místní `main`, přípravy, registrace a tento úklid nemají vlastní `try/catch`; případné chyby registrace, konstruktorů nebo přípravné aserce zde nejsou lokálně zachyceny. Konkrétní typy chyb importovaných knihoven nejsou novým závěrem této reference.

## Modul 1: `auth_repository_test.dart`

**Zdroj:** `mobile/test/auth/auth_repository_test.dart`

Před každým případem vznikne nový mock API, storage a cookie jar a nový repozitář. Přímé vstupy jsou fixture přihlašovací údaje, návraty mocků, výjimky a boolean z časového okna. Výstupem assercí jsou návratové hodnoty, propagace výjimky a počty volání. Sedmidenní okno je v těchto případech předané mocku; nepočítá se zde skutečné stáří přihlášení.

### Dohledatelné test cases

<a id="symbol-5c611824fba3a295"></a>
#### 1. Úspěšné přihlášení

**ID:** `SYMBOL-5c611824fba3a295` · **Callback:** `34–44`

**Příprava:** API login je nastaveno na vrácení neprůhledné fixture hodnoty; storage save má prázdnou asynchronní náhradu.

**Požadovaný assert contract:** Po await login ověřuje jedno volání API se stejnými fixture vstupy a jeden saveAccessToken s vrácenou hodnotou.

**Meze:** Neověřuje síť, formát nebo skutečnou platnost tokenu.

<a id="symbol-afb8e190f4bc567c"></a>
#### 2. Odmítnuté přihlašovací údaje

**ID:** `SYMBOL-afb8e190f4bc567c` · **Callback:** `46–61`

**Příprava:** API mock vyvolá DioException s response 401.

**Požadovaný assert contract:** Volání repo.login je předáno matcheru `throwsA(isA<DioException>())`.

**Meze:** Matcher nekontroluje jednotlivá pole vrácené výjimky ani skutečný server.

<a id="symbol-e3fc82152075130b"></a>
#### 3. Automatické přihlášení mimo okno

**ID:** `SYMBOL-e3fc82152075130b` · **Callback:** `65–73`

**Příprava:** isLoggedInWithin s `Duration(days: 7)` je nahrazeno false.

**Požadovaný assert contract:** tryAutoLogin vrací false; refresh nesmí být volán.

**Meze:** Věk a sedmidenní hranici zde určuje mock, nikoli skutečný čas.

<a id="symbol-b7d1d8b6422ae6b7"></a>
#### 4. Obnova v dostupném okně

**ID:** `SYMBOL-b7d1d8b6422ae6b7` · **Callback:** `75–86`

**Příprava:** Window mock vrací true, refresh vrací fixture hodnotu a save je stub.

**Požadovaný assert contract:** Výsledek je true a uloží se právě jednou stejná fixture hodnota.

**Meze:** Není zde samostatný verify počtu refresh volání ani kontrola skutečného úložiště.

<a id="symbol-24d1b81ab2682bc5"></a>
#### 5. Dvojí odmítnutí obnovy

**ID:** `SYMBOL-24d1b81ab2682bc5` · **Callback:** `88–113`

**Příprava:** Window mock vrací true; refresh vyvolává DioException typu badResponse s kódem 401; úklidy jsou stuby.

**Požadovaný assert contract:** Výsledek false; refresh přesně dvakrát, storage.clearAll a cookieJar.deleteAll jednou.

**Meze:** Nejde o důkaz síťového retry nebo všech typů chyb.

<a id="symbol-62bff7b1f5700b64"></a>
#### 6. Dvojí timeout bez úklidu

**ID:** `SYMBOL-62bff7b1f5700b64` · **Callback:** `116–136`

**Příprava:** Window mock true, refresh vyvolává connectionTimeout.

**Požadovaný assert contract:** Výsledek false; refresh dvakrát, clearAll ani deleteAll nesmějí být volány.

**Meze:** Tato větev se nesmí zaměnit s předchozím úklidem po 401.

<a id="symbol-cba31442c3462ad7"></a>
#### 7. Odhlášení s odpovědí mock API

**ID:** `SYMBOL-cba31442c3462ad7` · **Callback:** `140–152`

**Příprava:** Storage vrací fixture hodnotu, serverové odhlášení a oba úklidy mají prázdné stuby.

**Požadovaný assert contract:** Await logout a po jednom API.logout, storage.clearAll a cookieJar.deleteAll.

**Meze:** Skutečné cookie, zabezpečené úložiště a server se nepoužívají jako tento testový důkaz.

<a id="symbol-7300fcb21f7962fb"></a>
#### 8. Odhlášení při výjimce API

**ID:** `SYMBOL-7300fcb21f7962fb` · **Callback:** `154–169`

**Příprava:** API.logout vyvolá DioException, oba úklidy jsou stuby.

**Požadovaný assert contract:** Await repo.logout má doběhnout; clearAll a deleteAll se ověřují jednou.

**Meze:** Není zde výslovný verify přesného počtu API.logout; jde o volání mocku.

<a id="symbol-6cd32e2e1fea1d50"></a>
#### 9. Přítomná uložená hodnota

**ID:** `SYMBOL-6cd32e2e1fea1d50` · **Callback:** `173–178`

**Příprava:** getAccessToken mock vrací neprůhlednou fixture hodnotu.

**Požadovaný assert contract:** repo.isAuthenticated je true.

**Meze:** Přítomnost není ověření expirace nebo bezpečnostní platnosti.

<a id="symbol-f9c89a0a3483e8a7"></a>
#### 10. Chybějící uložená hodnota

**ID:** `SYMBOL-f9c89a0a3483e8a7` · **Callback:** `180–185`

**Příprava:** getAccessToken mock vrací null.

**Požadovaný assert contract:** repo.isAuthenticated je false.

**Meze:** Nezachycuje přepnutí účtu ani všechny chybové stavy úložiště.

### Vlastní pomocné definice a lifecycle

<a id="symbol-561e119b3885c304"></a>
#### `MockAuthApi`

**ID:** `SYMBOL-561e119b3885c304` · **Umístění:** `10–10`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-ea556e3ed657ed07"></a>
#### `MockAuthStorage`

**ID:** `SYMBOL-ea556e3ed657ed07` · **Umístění:** `12–12`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-c82ae6f0b0799289"></a>
#### `MockCookieJar`

**ID:** `SYMBOL-c82ae6f0b0799289` · **Umístění:** `14–14`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-fe69d454de332fea"></a>
#### `main`

**ID:** `SYMBOL-fe69d454de332fea` · **Umístění:** `16–187`

Registruje lifecycle, skupiny a testové případy tohoto souboru; není výsledkem provedení testů.

<a id="symbol-bc673872dc0b920d"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-bc673872dc0b920d` · **Umístění:** `22–31`

Před každým případem vytvoří nové API/storage/cookie mocky a nový repozitář; žádná vlastní generovaná mock metoda ani síť.

<a id="symbol-1b56a835c8cfc365"></a>
#### `main.@group:1`

**ID:** `SYMBOL-1b56a835c8cfc365` · **Umístění:** `33–62`

Registruje pojmenovanou související skupinu případů; body jednotlivých testů a jejich vnořené callbacky zůstávají oddělené.

<a id="symbol-063528f2e05c4420"></a>
#### `main.@group:2`

**ID:** `SYMBOL-063528f2e05c4420` · **Umístění:** `64–137`

Registruje pojmenovanou související skupinu případů; body jednotlivých testů a jejich vnořené callbacky zůstávají oddělené.

<a id="symbol-06ae77d66900cf19"></a>
#### `main.@group:3`

**ID:** `SYMBOL-06ae77d66900cf19` · **Umístění:** `139–170`

Registruje pojmenovanou související skupinu případů; body jednotlivých testů a jejich vnořené callbacky zůstávají oddělené.

<a id="symbol-fcf778024375b679"></a>
#### `main.@group:4`

**ID:** `SYMBOL-fcf778024375b679` · **Umístění:** `172–186`

Registruje pojmenovanou související skupinu případů; body jednotlivých testů a jejich vnořené callbacky zůstávají oddělené.

## Modul 2: `auth_storage_test.dart`

**Zdroj:** `mobile/test/auth/auth_storage_test.dart`

Soubor inicializuje Flutter test binding. Každá příprava resetuje mock `SharedPreferences`, vytvoří `MockFlutterSecureStorage`, nastaví read na `null` a write/delete na prázdné asynchronní odpovědi, pak předá mock novému `AuthStorage`. Časové příklady používají syntetické UTC datum nebo relativní aktuální čas. Přesná sedmidenní hranice, budoucí datum a vadný ISO text zde nemají samostatný případ.

### Dohledatelné test cases

<a id="symbol-700b670910176289"></a>
#### 1. Uložení hodnoty a času

**ID:** `SYMBOL-700b670910176289` · **Callback:** `37–53`

**Příprava:** Write je mocktail stub; saveAccessToken dostane symbolickou fixture hodnotu.

**Požadovaný assert contract:** Write access_token se stejnou hodnotou jednou a write last_login_timestamp s libovolnou hodnotou jednou.

**Meze:** Timestamp není v této kontrole porovnáván s konkrétní hodinou.

<a id="symbol-aff8a3dc030cb88f"></a>
#### 2. Vrácení uložené hodnoty

**ID:** `SYMBOL-aff8a3dc030cb88f` · **Callback:** `55–62`

**Příprava:** Read access_token vrací fixture hodnotu.

**Požadovaný assert contract:** getAccessToken vrátí stejnou hodnotu.

**Meze:** Neprokazuje platformní dešifrování.

<a id="symbol-0e0a2ef62d765f41"></a>
#### 3. Prázdné úložiště

**ID:** `SYMBOL-0e0a2ef62d765f41` · **Callback:** `64–71`

**Příprava:** Read access_token vrací null.

**Požadovaný assert contract:** getAccessToken je null.

**Meze:** Nejde o chybovou výjimku.

<a id="symbol-aff493dac9317282"></a>
#### 4. ISO datum posledního přihlášení

**ID:** `SYMBOL-aff493dac9317282` · **Callback:** `73–81`

**Příprava:** Read timestamp vrátí ISO řetězec syntetického DateTime.utc.

**Požadovaný assert contract:** getLastLoginTime se rovná původnímu DateTime.

**Meze:** Neobsahuje malformed nebo neplatné ISO.

<a id="symbol-5c2ac0a7a85578ad"></a>
#### 5. Chybějící datum

**ID:** `SYMBOL-5c2ac0a7a85578ad` · **Callback:** `83–90`

**Příprava:** Read timestamp vrací null.

**Požadovaný assert contract:** getLastLoginTime je null.

**Meze:** Neprokazuje zacházení s každým poškozeným textem.

<a id="symbol-247adf6f9735bc6d"></a>
#### 6. Datum uvnitř okna

**ID:** `SYMBOL-247adf6f9735bc6d` · **Callback:** `92–101`

**Příprava:** Fixture používá aktuální UTC čas minus jeden den.

**Požadovaný assert contract:** isLoggedInWithin(`Duration(days: 7)`) je true.

**Meze:** Hodiny nejsou fixované; přesná hranice sedmi dní se netestuje.

<a id="symbol-0df354169e8d9888"></a>
#### 7. Datum mimo okno

**ID:** `SYMBOL-0df354169e8d9888` · **Callback:** `103–112`

**Příprava:** Fixture používá aktuální UTC čas minus deset dní.

**Požadovaný assert contract:** isLoggedInWithin(`Duration(days: 7)`) je false.

**Meze:** Nejde o test všech časových zón nebo změny systémových hodin.

<a id="symbol-3babb534a7bc21df"></a>
#### 8. Okno bez posledního data

**ID:** `SYMBOL-3babb534a7bc21df` · **Callback:** `114–122`

**Příprava:** Read timestamp vrací null.

**Požadovaný assert contract:** isLoggedInWithin(`Duration(days: 7)`) je false.

**Meze:** Odlišné od chybně zapsaného data.

<a id="symbol-292452031b7fa5f1"></a>
#### 9. Úklid tří secure-storage klíčů

**ID:** `SYMBOL-292452031b7fa5f1` · **Callback:** `124–133`

**Příprava:** Delete pro libovolný key má prázdnou náhradu.

**Požadovaný assert contract:** Jednou delete access_token, last_login_timestamp a background_refresh_token.

**Meze:** Název testu mluví o dvou klíčích; zdrojové asserty kontrolují tři. Zde není verifyNever deleteAll.

<a id="symbol-54e7cde635ee9e5b"></a>
#### 10. Obnovovací hodnota pro pozadí

**ID:** `SYMBOL-54e7cde635ee9e5b` · **Callback:** `136–148`

**Příprava:** saveBackgroundRefreshToken dostane fixture hodnotu; preferences jsou mockované.

**Požadovaný assert contract:** Write background_refresh_token s fixture jednou; bg_refresh_token a bg_backend_token v preferences jsou null.

**Meze:** Tvrzení o nepřítomnosti se týká těchto dvou mirror klíčů; není to formální bezpečnostní ověření.

<a id="symbol-4460205d14d3827a"></a>
#### 11. Migrace starších mirror hodnot

**ID:** `SYMBOL-4460205d14d3827a` · **Callback:** `150–174`

**Příprava:** Mock preferences obsahují dvě symbolické legacy hodnoty; default secure read je null.

**Požadovaný assert contract:** getAccessToken vrátí access fixture; secure write access_token a background_refresh_token po jednom; obě legacy preferences jsou smazané.

**Meze:** Jediná invokace neověřuje druhé opakování nebo úplnou idempotenci migrace.

<a id="symbol-ccaafec4cd5a1b36"></a>
#### 12. Klasifikovaná chyba čtení

**ID:** `SYMBOL-ccaafec4cd5a1b36` · **Callback:** `187–204`

**Příprava:** Read access_token vyvolá PlatformException s kódem BadPaddingException.

**Požadovaný assert contract:** getAccessToken je null, PrefKeys.secureStorageResetAt obsahuje nějaké int; deleteAll nesmí být voláno.

**Meze:** Ačkoli název zmiňuje banner a notifikaci, zde se nic nevykresluje ani nedoručuje.

<a id="symbol-6f6a9e68a294fbf2"></a>
#### 13. Obecná neklasifikovaná výjimka

**ID:** `SYMBOL-6f6a9e68a294fbf2` · **Callback:** `207–224`

**Příprava:** Read access_token vyvolá obecnou Exception s neprůhledným textem.

**Požadovaný assert contract:** Výsledek null; secureStorageResetAt zůstává null; deleteAll ani delete libovolného key nesmějí být volány.

**Meze:** Nevyjadřuje chování všech konkrétních platformních kódů.

<a id="symbol-97c23022d07518fa"></a>
#### 14. Úklid starého mirror klíče

**ID:** `SYMBOL-97c23022d07518fa` · **Callback:** `227–242`

**Příprava:** Preferences mají jednu symbolickou legacy bg_backend_token hodnotu.

**Požadovaný assert contract:** Před clearAll je hodnota přítomna, po něm je null.

**Meze:** Tento případ sám nekontroluje všechny existující preferences.

### Vlastní pomocné definice a lifecycle

<a id="symbol-3984d597bd1d1446"></a>
#### `MockFlutterSecureStorage`

**ID:** `SYMBOL-3984d597bd1d1446` · **Umístění:** `10–10`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-01c38cc49324e3ee"></a>
#### `main`

**ID:** `SYMBOL-01c38cc49324e3ee` · **Umístění:** `12–244`

Registruje lifecycle, skupiny a testové případy tohoto souboru; není výsledkem provedení testů.

<a id="symbol-94a41158a8442521"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-94a41158a8442521` · **Umístění:** `20–34`

Před každým případem vyprázdní mock preferences, vytvoří secure-storage mock, nastaví read→null a write/delete→prázdné async odpovědi a nový AuthStorage.

Vnořené setup callbacky patří k této konkrétní přípravě; vybírají mock čtení/zápisu/mazání nebo poskytují uvedené návraty. Nemají statut samostatného test case.

<a id="symbol-6fac1982f2062f7d"></a>
#### `main.@group:1`

**ID:** `SYMBOL-6fac1982f2062f7d` · **Umístění:** `36–243`

Registruje pojmenovanou související skupinu případů; body jednotlivých testů a jejich vnořené callbacky zůstávají oddělené.

## Modul 3: `auth_wearable_intent_cache_cleanup_failopen_test.dart`

**Zdroj:** `mobile/test/auth/auth_wearable_intent_cache_cleanup_failopen_test.dart`

Soubor inicializuje Flutter test binding a používá singleton `WearableIntentCache.instance`. Příprava vytváří nové mocky, nastaví `AuthStateNotifier` jako přihlášený a nasadí `dont_use` pro symbolický zdroj přes `debugSet`. `tearDown` volá `debugSet(null)`. Modul úmyslně nestaví běžný mock preferences; první případ výslovně požaduje jejich nedostupnost. Splnění tohoto předpokladu zde nebylo provedeno ani potvrzeno.

### Dohledatelné test cases

<a id="symbol-53371863018e57cd"></a>
#### 1. Předpoklad simulace nedostupných preferences

**ID:** `SYMBOL-53371863018e57cd` · **Callback:** `70–77`

**Příprava:** Tento modul nenasazuje SharedPreferences.setMockInitialValues; používá inicializaci Flutter test bindingu.

**Požadovaný assert contract:** expectLater SharedPreferences.getInstance s `throwsA(isA<Exception>())`.

**Meze:** Je to testovaný předpoklad prostředí, nikoli výsledek z tohoto dokumentačního čtení.

<a id="symbol-6748a6add1b87107"></a>
#### 2. Logout při očekávaném selhání preferences

**ID:** `SYMBOL-6748a6add1b87107` · **Callback:** `80–92`

**Příprava:** Mock spolupracovníci, přihlášený AuthStateNotifier a cache s dont_use pro symbolický zdroj.

**Požadovaný assert contract:** logout completes; API.logout, clearAll a deleteAll jednou; authState false, hasCache false, isDontUse false a intentFor null.

**Meze:** Týká se paměťové cache a mock volání. Skutečné preferences nebo zařízení zde nejsou nově ověřeny.

<a id="symbol-4da08df468414f0e"></a>
#### 3. Force logout při stejném předpokladu

**ID:** `SYMBOL-4da08df468414f0e` · **Callback:** `94–102`

**Příprava:** Stejná izolovaná příprava stavu a cache.

**Požadovaný assert contract:** forceLogout completes; clearAll a deleteAll jednou; authState false, hasCache false a isDontUse false.

**Meze:** Zdroj zde neověřuje never API.logout ani intentFor; nepřidáváme tyto asserty.

### Vlastní pomocné definice a lifecycle

<a id="symbol-3216f6c12b062cd4"></a>
#### `MockAuthApi`

**ID:** `SYMBOL-3216f6c12b062cd4` · **Umístění:** `30–30`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-ebb1fd1864b1f1c4"></a>
#### `MockAuthStorage`

**ID:** `SYMBOL-ebb1fd1864b1f1c4` · **Umístění:** `32–32`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-2fcaf9d254b3848a"></a>
#### `MockCookieJar`

**ID:** `SYMBOL-2fcaf9d254b3848a` · **Umístění:** `34–34`

Prázdná třída extends Mock implements uvedené rozhraní. Vlastní metody nemá; chování dodávají when/thenAnswer v přípravě a případech.

<a id="symbol-6018ea72d66d182f"></a>
#### `main`

**ID:** `SYMBOL-6018ea72d66d182f` · **Umístění:** `36–103`

Registruje lifecycle, skupiny a testové případy tohoto souboru; není výsledkem provedení testů.

<a id="symbol-41e92f3f742bd70b"></a>
#### `main.@setUp:1`

**ID:** `SYMBOL-41e92f3f742bd70b` · **Umístění:** `47–65`

Vytvoří mocky a přihlášený notifier, nový repozitář, prázdné stuby úklidu/logoutu, nasadí dont_use do singleton cache pro symbolický zdroj a ověří výchozí stav.

Vnořené setup callbacky patří k této konkrétní přípravě; vybírají mock čtení/zápisu/mazání nebo poskytují uvedené návraty. Nemají statut samostatného test case.

<a id="symbol-002d95ee4aec0f7c"></a>
#### `main.@tearDown:1`

**ID:** `SYMBOL-002d95ee4aec0f7c` · **Umístění:** `67–67`

Po každém případu vynuluje testovou cache přes debugSet(null).

## Dohledatelnost všech vnořených callbacků

Následujících 116 položek má vlastní existující ID: 102 patří dovnitř testových případů a 14 do příprav. Každá odkazuje na svůj konkrétní případ nebo přípravu, kde jsou popsány vstupy, požadované aserce a meze. Kvalifikovaná událost je strukturální jméno z inventáře; nepublikuje fixture údaje ani původní textové názvy testů. Řádky jsou místem definice v uvedené současné revizi, nikoli samostatnou trvalou identitou. Přiřazení k rodiči je dokumentační souvislost, ne kanonický alias.

Selectory `when`, `verify`, `verifyNever` a `expect` nemají vlastní argumenty a používají zachycené mocky a symbolické vstupy. `thenAnswer` přijímá nepoužitý parametr mockovacího rozhraní a poskytuje uvedenou asynchronní odpověď. Tyto malé callbacky nemají vlastní zachytávání výjimek; výklad importovaného mockovacího či testovacího frameworku se nerozšiřuje. Účel v tabulce popisuje zdrojový kontrakt, nikoli vykonanou kontrolu.

### `auth_repository_test.dart`

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-a6bab38af3aedcc7"></a>`SYMBOL-a6bab38af3aedcc7` · 35 | `main.@group:1.@test:1.@when:1` | [případ 1](#symbol-5c611824fba3a295) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-c7cfe7b2600cece3"></a>`SYMBOL-c7cfe7b2600cece3` · 36 | `main.@group:1.@test:1.@thenAnswer:1` | [případ 1](#symbol-5c611824fba3a295) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-161e94f4bea8e36f"></a>`SYMBOL-161e94f4bea8e36f` · 37 | `main.@group:1.@test:1.@when:2` | [případ 1](#symbol-5c611824fba3a295) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-7106d79f2344da7e"></a>`SYMBOL-7106d79f2344da7e` · 38 | `main.@group:1.@test:1.@thenAnswer:2` | [případ 1](#symbol-5c611824fba3a295) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-7bec4afdd854fad5"></a>`SYMBOL-7bec4afdd854fad5` · 42 | `main.@group:1.@test:1.@verify:1` | [případ 1](#symbol-5c611824fba3a295) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-a9b73b47420a444f"></a>`SYMBOL-a9b73b47420a444f` · 43 | `main.@group:1.@test:1.@verify:2` | [případ 1](#symbol-5c611824fba3a295) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-9c17d6c2e01b0bad"></a>`SYMBOL-9c17d6c2e01b0bad` · 47 | `main.@group:1.@test:2.@when:1` | [případ 2](#symbol-afb8e190f4bc567c) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-faeaeded2f93e781"></a>`SYMBOL-faeaeded2f93e781` · 58 | `main.@group:1.@test:2.@expect:1` | [případ 2](#symbol-afb8e190f4bc567c) | Předá volání přihlášení matcheru očekávané výjimky; není to nový běh. |
| <a id="symbol-7702552c8e73ac97"></a>`SYMBOL-7702552c8e73ac97` · 66 | `main.@group:2.@test:1.@when:1` | [případ 3](#symbol-e3fc82152075130b) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-64715652bf16c3b7"></a>`SYMBOL-64715652bf16c3b7` · 67 | `main.@group:2.@test:1.@thenAnswer:1` | [případ 3](#symbol-e3fc82152075130b) | Poskytne asynchronní false pro popsaný stub. |
| <a id="symbol-6efa2d123cbf4826"></a>`SYMBOL-6efa2d123cbf4826` · 72 | `main.@group:2.@test:1.@verifyNever:1` | [případ 3](#symbol-e3fc82152075130b) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-48aa7de3acde0113"></a>`SYMBOL-48aa7de3acde0113` · 76 | `main.@group:2.@test:2.@when:1` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-7d1c093cb61a0a10"></a>`SYMBOL-7d1c093cb61a0a10` · 77 | `main.@group:2.@test:2.@thenAnswer:1` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Poskytne asynchronní true pro popsaný stub. |
| <a id="symbol-5d3c5ee6311d5701"></a>`SYMBOL-5d3c5ee6311d5701` · 78 | `main.@group:2.@test:2.@when:2` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-7eecbefa80f525d1"></a>`SYMBOL-7eecbefa80f525d1` · 78 | `main.@group:2.@test:2.@thenAnswer:2` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-05c7495eb01fdbaf"></a>`SYMBOL-05c7495eb01fdbaf` · 79 | `main.@group:2.@test:2.@when:3` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-32ca56b9e976c5e7"></a>`SYMBOL-32ca56b9e976c5e7` · 80 | `main.@group:2.@test:2.@thenAnswer:3` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-dfda2f82e34a821b"></a>`SYMBOL-dfda2f82e34a821b` · 85 | `main.@group:2.@test:2.@verify:1` | [případ 4](#symbol-b7d1d8b6422ae6b7) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-852f39b32bf3043c"></a>`SYMBOL-852f39b32bf3043c` · 89 | `main.@group:2.@test:3.@when:1` | [případ 5](#symbol-24d1b81ab2682bc5) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-3b5fc8ac71b47466"></a>`SYMBOL-3b5fc8ac71b47466` · 90 | `main.@group:2.@test:3.@thenAnswer:1` | [případ 5](#symbol-24d1b81ab2682bc5) | Poskytne asynchronní true pro popsaný stub. |
| <a id="symbol-abbf9a51c215d3cf"></a>`SYMBOL-abbf9a51c215d3cf` · 94 | `main.@group:2.@test:3.@when:2` | [případ 5](#symbol-24d1b81ab2682bc5) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-8ea1010107f779f0"></a>`SYMBOL-8ea1010107f779f0` · 104 | `main.@group:2.@test:3.@when:3` | [případ 5](#symbol-24d1b81ab2682bc5) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-c284e3a9f1950c53"></a>`SYMBOL-c284e3a9f1950c53` · 104 | `main.@group:2.@test:3.@thenAnswer:2` | [případ 5](#symbol-24d1b81ab2682bc5) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-b6a3a7ac63c50b28"></a>`SYMBOL-b6a3a7ac63c50b28` · 105 | `main.@group:2.@test:3.@when:4` | [případ 5](#symbol-24d1b81ab2682bc5) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-470408d584630465"></a>`SYMBOL-470408d584630465` · 105 | `main.@group:2.@test:3.@thenAnswer:3` | [případ 5](#symbol-24d1b81ab2682bc5) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-69eb3029aa133af8"></a>`SYMBOL-69eb3029aa133af8` · 110 | `main.@group:2.@test:3.@verify:1` | [případ 5](#symbol-24d1b81ab2682bc5) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-beca4dc6ec7f95a9"></a>`SYMBOL-beca4dc6ec7f95a9` · 111 | `main.@group:2.@test:3.@verify:2` | [případ 5](#symbol-24d1b81ab2682bc5) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-8277f6ce496a439d"></a>`SYMBOL-8277f6ce496a439d` · 112 | `main.@group:2.@test:3.@verify:3` | [případ 5](#symbol-24d1b81ab2682bc5) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-eef3f07ddeb06cb1"></a>`SYMBOL-eef3f07ddeb06cb1` · 119 | `main.@group:2.@test:4.@when:1` | [případ 6](#symbol-62bff7b1f5700b64) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-e4329c1ddb73590c"></a>`SYMBOL-e4329c1ddb73590c` · 120 | `main.@group:2.@test:4.@thenAnswer:1` | [případ 6](#symbol-62bff7b1f5700b64) | Poskytne asynchronní true pro popsaný stub. |
| <a id="symbol-18d9f96065a1f1ac"></a>`SYMBOL-18d9f96065a1f1ac` · 121 | `main.@group:2.@test:4.@when:2` | [případ 6](#symbol-62bff7b1f5700b64) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-6e52001e8eae6167"></a>`SYMBOL-6e52001e8eae6167` · 127 | `main.@group:2.@test:4.@when:3` | [případ 6](#symbol-62bff7b1f5700b64) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-35f83bb082faa1f2"></a>`SYMBOL-35f83bb082faa1f2` · 127 | `main.@group:2.@test:4.@thenAnswer:2` | [případ 6](#symbol-62bff7b1f5700b64) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-e1830101db8d576a"></a>`SYMBOL-e1830101db8d576a` · 128 | `main.@group:2.@test:4.@when:4` | [případ 6](#symbol-62bff7b1f5700b64) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-e6308ca5307ad48d"></a>`SYMBOL-e6308ca5307ad48d` · 128 | `main.@group:2.@test:4.@thenAnswer:3` | [případ 6](#symbol-62bff7b1f5700b64) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-45bf96a79f98868f"></a>`SYMBOL-45bf96a79f98868f` · 133 | `main.@group:2.@test:4.@verify:1` | [případ 6](#symbol-62bff7b1f5700b64) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-c25b31eac4d25a65"></a>`SYMBOL-c25b31eac4d25a65` · 134 | `main.@group:2.@test:4.@verifyNever:1` | [případ 6](#symbol-62bff7b1f5700b64) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-0d17dfcf2e3fbd0f"></a>`SYMBOL-0d17dfcf2e3fbd0f` · 135 | `main.@group:2.@test:4.@verifyNever:2` | [případ 6](#symbol-62bff7b1f5700b64) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-8fdfe2d929ba0d33"></a>`SYMBOL-8fdfe2d929ba0d33` · 141 | `main.@group:3.@test:1.@when:1` | [případ 7](#symbol-cba31442c3462ad7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-820e7c8daaac29fe"></a>`SYMBOL-820e7c8daaac29fe` · 142 | `main.@group:3.@test:1.@thenAnswer:1` | [případ 7](#symbol-cba31442c3462ad7) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-aa81ae02e3a39457"></a>`SYMBOL-aa81ae02e3a39457` · 143 | `main.@group:3.@test:1.@when:2` | [případ 7](#symbol-cba31442c3462ad7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-309879df831dc846"></a>`SYMBOL-309879df831dc846` · 143 | `main.@group:3.@test:1.@thenAnswer:2` | [případ 7](#symbol-cba31442c3462ad7) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-067f0841d4264887"></a>`SYMBOL-067f0841d4264887` · 144 | `main.@group:3.@test:1.@when:3` | [případ 7](#symbol-cba31442c3462ad7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-c75ef0bf7322bc95"></a>`SYMBOL-c75ef0bf7322bc95` · 144 | `main.@group:3.@test:1.@thenAnswer:3` | [případ 7](#symbol-cba31442c3462ad7) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-8b3beb55edfaec33"></a>`SYMBOL-8b3beb55edfaec33` · 145 | `main.@group:3.@test:1.@when:4` | [případ 7](#symbol-cba31442c3462ad7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-5c4f78d71ce9189a"></a>`SYMBOL-5c4f78d71ce9189a` · 145 | `main.@group:3.@test:1.@thenAnswer:4` | [případ 7](#symbol-cba31442c3462ad7) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-126ec53fa979ec45"></a>`SYMBOL-126ec53fa979ec45` · 149 | `main.@group:3.@test:1.@verify:1` | [případ 7](#symbol-cba31442c3462ad7) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-6c23435c86a19fc9"></a>`SYMBOL-6c23435c86a19fc9` · 150 | `main.@group:3.@test:1.@verify:2` | [případ 7](#symbol-cba31442c3462ad7) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-6d59ca4a7ac7f5dc"></a>`SYMBOL-6d59ca4a7ac7f5dc` · 151 | `main.@group:3.@test:1.@verify:3` | [případ 7](#symbol-cba31442c3462ad7) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-3cb20cff73bd4485"></a>`SYMBOL-3cb20cff73bd4485` · 155 | `main.@group:3.@test:2.@when:1` | [případ 8](#symbol-7300fcb21f7962fb) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-80772b478cd53407"></a>`SYMBOL-80772b478cd53407` · 156 | `main.@group:3.@test:2.@thenAnswer:1` | [případ 8](#symbol-7300fcb21f7962fb) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-36c9396ab548ddec"></a>`SYMBOL-36c9396ab548ddec` · 157 | `main.@group:3.@test:2.@when:2` | [případ 8](#symbol-7300fcb21f7962fb) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-bfabfd939cd5eeca"></a>`SYMBOL-bfabfd939cd5eeca` · 162 | `main.@group:3.@test:2.@when:3` | [případ 8](#symbol-7300fcb21f7962fb) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-6c69f007519affeb"></a>`SYMBOL-6c69f007519affeb` · 162 | `main.@group:3.@test:2.@thenAnswer:2` | [případ 8](#symbol-7300fcb21f7962fb) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-7e1586f6c2266355"></a>`SYMBOL-7e1586f6c2266355` · 163 | `main.@group:3.@test:2.@when:4` | [případ 8](#symbol-7300fcb21f7962fb) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-2e63f8eccbc70372"></a>`SYMBOL-2e63f8eccbc70372` · 163 | `main.@group:3.@test:2.@thenAnswer:3` | [případ 8](#symbol-7300fcb21f7962fb) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-67aa950bb739f239"></a>`SYMBOL-67aa950bb739f239` · 167 | `main.@group:3.@test:2.@verify:1` | [případ 8](#symbol-7300fcb21f7962fb) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-ca27c6b5008c2970"></a>`SYMBOL-ca27c6b5008c2970` · 168 | `main.@group:3.@test:2.@verify:2` | [případ 8](#symbol-7300fcb21f7962fb) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-ece8d1387969f1cc"></a>`SYMBOL-ece8d1387969f1cc` · 174 | `main.@group:4.@test:1.@when:1` | [případ 9](#symbol-6cd32e2e1fea1d50) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-82e1580a05a28a68"></a>`SYMBOL-82e1580a05a28a68` · 175 | `main.@group:4.@test:1.@thenAnswer:1` | [případ 9](#symbol-6cd32e2e1fea1d50) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-1d06ea9266d52c94"></a>`SYMBOL-1d06ea9266d52c94` · 181 | `main.@group:4.@test:2.@when:1` | [případ 10](#symbol-f9c89a0a3483e8a7) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-58b3dd8cf0b66a1f"></a>`SYMBOL-58b3dd8cf0b66a1f` · 182 | `main.@group:4.@test:2.@thenAnswer:1` | [případ 10](#symbol-f9c89a0a3483e8a7) | Poskytne asynchronní návrat null pro popsané mock čtení. |

### `auth_storage_test.dart`

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-3c9853a3a3c4475d"></a>`SYMBOL-3c9853a3a3c4475d` · 23 | `main.@setUp:1.@when:1` | [příprava setUp](#symbol-94a41158a8442521) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-2e7f08e076419e4c"></a>`SYMBOL-2e7f08e076419e4c` · 24 | `main.@setUp:1.@thenAnswer:1` | [příprava setUp](#symbol-94a41158a8442521) | Poskytne asynchronní návrat null pro popsané mock čtení. |
| <a id="symbol-91b993a4d0d7728e"></a>`SYMBOL-91b993a4d0d7728e` · 26–29 | `main.@setUp:1.@when:2` | [příprava setUp](#symbol-94a41158a8442521) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-171700239505ad17"></a>`SYMBOL-171700239505ad17` · 30 | `main.@setUp:1.@thenAnswer:2` | [příprava setUp](#symbol-94a41158a8442521) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-0fd30c70035b479c"></a>`SYMBOL-0fd30c70035b479c` · 31 | `main.@setUp:1.@when:3` | [příprava setUp](#symbol-94a41158a8442521) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-3a93c826800cce1f"></a>`SYMBOL-3a93c826800cce1f` · 32 | `main.@setUp:1.@thenAnswer:3` | [příprava setUp](#symbol-94a41158a8442521) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-d32ae7fdf046ba1d"></a>`SYMBOL-d32ae7fdf046ba1d` · 39 | `main.@group:1.@test:1.@when:1` | [případ 1](#symbol-700b670910176289) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-b5e41efb2169f126"></a>`SYMBOL-b5e41efb2169f126` · 41 | `main.@group:1.@test:1.@thenAnswer:1` | [případ 1](#symbol-700b670910176289) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-de89354aabe13e7c"></a>`SYMBOL-de89354aabe13e7c` · 45 | `main.@group:1.@test:1.@verify:1` | [případ 1](#symbol-700b670910176289) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-c9eb44a3ba96a822"></a>`SYMBOL-c9eb44a3ba96a822` · 48–51 | `main.@group:1.@test:1.@verify:2` | [případ 1](#symbol-700b670910176289) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-45e8bc65d6e463f3"></a>`SYMBOL-45e8bc65d6e463f3` · 56 | `main.@group:1.@test:2.@when:1` | [případ 2](#symbol-aff8a3dc030cb88f) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-e12a33d23aed0036"></a>`SYMBOL-e12a33d23aed0036` · 57 | `main.@group:1.@test:2.@thenAnswer:1` | [případ 2](#symbol-aff8a3dc030cb88f) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-79a93dfbb956b2c5"></a>`SYMBOL-79a93dfbb956b2c5` · 65 | `main.@group:1.@test:3.@when:1` | [případ 3](#symbol-0e0a2ef62d765f41) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-ec24d451faa165d3"></a>`SYMBOL-ec24d451faa165d3` · 66 | `main.@group:1.@test:3.@thenAnswer:1` | [případ 3](#symbol-0e0a2ef62d765f41) | Poskytne asynchronní návrat null pro popsané mock čtení. |
| <a id="symbol-ee4f3d683b53123a"></a>`SYMBOL-ee4f3d683b53123a` · 75 | `main.@group:1.@test:4.@when:1` | [případ 4](#symbol-aff493dac9317282) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-f18a0851e4e7791a"></a>`SYMBOL-f18a0851e4e7791a` · 76 | `main.@group:1.@test:4.@thenAnswer:1` | [případ 4](#symbol-aff493dac9317282) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-d6306831db5d2175"></a>`SYMBOL-d6306831db5d2175` · 84 | `main.@group:1.@test:5.@when:1` | [případ 5](#symbol-5c2ac0a7a85578ad) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-534f86a6a3acb9d7"></a>`SYMBOL-534f86a6a3acb9d7` · 85 | `main.@group:1.@test:5.@thenAnswer:1` | [případ 5](#symbol-5c2ac0a7a85578ad) | Poskytne asynchronní návrat null pro popsané mock čtení. |
| <a id="symbol-8b8017a9b06bd5f7"></a>`SYMBOL-8b8017a9b06bd5f7` · 94 | `main.@group:1.@test:6.@when:1` | [případ 6](#symbol-247adf6f9735bc6d) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-c3b4b57154dda973"></a>`SYMBOL-c3b4b57154dda973` · 95 | `main.@group:1.@test:6.@thenAnswer:1` | [případ 6](#symbol-247adf6f9735bc6d) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-c5b8b29b1577bc8e"></a>`SYMBOL-c5b8b29b1577bc8e` · 105 | `main.@group:1.@test:7.@when:1` | [případ 7](#symbol-0df354169e8d9888) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-315f3676441e37d7"></a>`SYMBOL-315f3676441e37d7` · 106 | `main.@group:1.@test:7.@thenAnswer:1` | [případ 7](#symbol-0df354169e8d9888) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-8aa09c9a7cb26f44"></a>`SYMBOL-8aa09c9a7cb26f44` · 115 | `main.@group:1.@test:8.@when:1` | [případ 8](#symbol-3babb534a7bc21df) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-d3592338d533cbcf"></a>`SYMBOL-d3592338d533cbcf` · 116 | `main.@group:1.@test:8.@thenAnswer:1` | [případ 8](#symbol-3babb534a7bc21df) | Poskytne asynchronní návrat null pro popsané mock čtení. |
| <a id="symbol-ae726d9901835391"></a>`SYMBOL-ae726d9901835391` · 125 | `main.@group:1.@test:9.@when:1` | [případ 9](#symbol-292452031b7fa5f1) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-edf7ed8691f12d7c"></a>`SYMBOL-edf7ed8691f12d7c` · 126 | `main.@group:1.@test:9.@thenAnswer:1` | [případ 9](#symbol-292452031b7fa5f1) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-ae1f31995c075be0"></a>`SYMBOL-ae1f31995c075be0` · 130 | `main.@group:1.@test:9.@verify:1` | [případ 9](#symbol-292452031b7fa5f1) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-d9f630315b17bf82"></a>`SYMBOL-d9f630315b17bf82` · 131 | `main.@group:1.@test:9.@verify:2` | [případ 9](#symbol-292452031b7fa5f1) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-1b0fefd6f6f145c9"></a>`SYMBOL-1b0fefd6f6f145c9` · 132 | `main.@group:1.@test:9.@verify:3` | [případ 9](#symbol-292452031b7fa5f1) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-7adbcb660c2b8cb3"></a>`SYMBOL-7adbcb660c2b8cb3` · 140–143 | `main.@group:1.@test:10.@verify:1` | [případ 10](#symbol-54e7cde635ee9e5b) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-bdb8c41a187919ee"></a>`SYMBOL-bdb8c41a187919ee` · 160–163 | `main.@group:1.@test:11.@verify:1` | [případ 11](#symbol-4460205d14d3827a) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-c79edfbcbeb3a139"></a>`SYMBOL-c79edfbcbeb3a139` · 166–169 | `main.@group:1.@test:11.@verify:2` | [případ 11](#symbol-4460205d14d3827a) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-59b7dcafe271fd96"></a>`SYMBOL-59b7dcafe271fd96` · 188 | `main.@group:1.@test:12.@when:1` | [případ 12](#symbol-ccaafec4cd5a1b36) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-f1fd72077bfc63c0"></a>`SYMBOL-f1fd72077bfc63c0` · 190 | `main.@group:1.@test:12.@when:2` | [případ 12](#symbol-ccaafec4cd5a1b36) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-82be75ba203d903e"></a>`SYMBOL-82be75ba203d903e` · 191 | `main.@group:1.@test:12.@thenAnswer:1` | [případ 12](#symbol-ccaafec4cd5a1b36) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-721ce8d3d257375d"></a>`SYMBOL-721ce8d3d257375d` · 203 | `main.@group:1.@test:12.@verifyNever:1` | [případ 12](#symbol-ccaafec4cd5a1b36) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-a3395968841045e2"></a>`SYMBOL-a3395968841045e2` · 208 | `main.@group:1.@test:13.@when:1` | [případ 13](#symbol-6f6a9e68a294fbf2) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-77945eb99661c2a1"></a>`SYMBOL-77945eb99661c2a1` · 222 | `main.@group:1.@test:13.@verifyNever:1` | [případ 13](#symbol-6f6a9e68a294fbf2) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-039183a44b6c4265"></a>`SYMBOL-039183a44b6c4265` · 223 | `main.@group:1.@test:13.@verifyNever:2` | [případ 13](#symbol-6f6a9e68a294fbf2) | Předá mock volání požadavku, že nesmí nastat. |
| <a id="symbol-6d8c8d6b9408395f"></a>`SYMBOL-6d8c8d6b9408395f` · 231 | `main.@group:1.@test:14.@when:1` | [případ 14](#symbol-97c23022d07518fa) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-fc676de67fa1e53c"></a>`SYMBOL-fc676de67fa1e53c` · 232 | `main.@group:1.@test:14.@thenAnswer:1` | [případ 14](#symbol-97c23022d07518fa) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |

### `auth_wearable_intent_cache_cleanup_failopen_test.dart`

| Existující ID a řádky | Kvalifikovaná událost | Vlastník | Delegační účel |
|---|---|---|---|
| <a id="symbol-79164af727970790"></a>`SYMBOL-79164af727970790` · 58 | `main.@setUp:1.@when:1` | [příprava setUp](#symbol-41e92f3f742bd70b) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-4ce9bbb1df043c3c"></a>`SYMBOL-4ce9bbb1df043c3c` · 58 | `main.@setUp:1.@thenAnswer:1` | [příprava setUp](#symbol-41e92f3f742bd70b) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-09f457923a7171f5"></a>`SYMBOL-09f457923a7171f5` · 59 | `main.@setUp:1.@when:2` | [příprava setUp](#symbol-41e92f3f742bd70b) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-4a02d9a0377b5732"></a>`SYMBOL-4a02d9a0377b5732` · 59 | `main.@setUp:1.@thenAnswer:2` | [příprava setUp](#symbol-41e92f3f742bd70b) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-8fda95ca11af3dcc"></a>`SYMBOL-8fda95ca11af3dcc` · 60 | `main.@setUp:1.@when:3` | [příprava setUp](#symbol-41e92f3f742bd70b) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-adf843bbbbaebc69"></a>`SYMBOL-adf843bbbbaebc69` · 60 | `main.@setUp:1.@thenAnswer:3` | [příprava setUp](#symbol-41e92f3f742bd70b) | Poskytne asynchronní symbolický návrat nebo časovou fixture popsanou u vlastníka. |
| <a id="symbol-e87be9842378c790"></a>`SYMBOL-e87be9842378c790` · 61 | `main.@setUp:1.@when:4` | [příprava setUp](#symbol-41e92f3f742bd70b) | Vybere konkrétní mock volání pro stub popsaný u vlastníka. |
| <a id="symbol-6b41b87f820dda5e"></a>`SYMBOL-6b41b87f820dda5e` · 61 | `main.@setUp:1.@thenAnswer:4` | [příprava setUp](#symbol-41e92f3f742bd70b) | Asynchronně dokončí náhradní volání bez vlastní hodnoty. |
| <a id="symbol-8bfae2f4e24958b4"></a>`SYMBOL-8bfae2f4e24958b4` · 84 | `main.@test:2.@verify:1` | [případ 2](#symbol-6748a6add1b87107) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-8ec8c30933438236"></a>`SYMBOL-8ec8c30933438236` · 85 | `main.@test:2.@verify:2` | [případ 2](#symbol-6748a6add1b87107) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-6b108e31bc1a9a1a"></a>`SYMBOL-6b108e31bc1a9a1a` · 86 | `main.@test:2.@verify:3` | [případ 2](#symbol-6748a6add1b87107) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-c1e7e2f1a6f315e3"></a>`SYMBOL-c1e7e2f1a6f315e3` · 97 | `main.@test:3.@verify:1` | [případ 3](#symbol-4da08df468414f0e) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |
| <a id="symbol-3e81fabadeee2d9c"></a>`SYMBOL-3e81fabadeee2d9c` · 98 | `main.@test:3.@verify:2` | [případ 3](#symbol-4da08df468414f0e) | Předá mock volání požadavku na počet interakcí uvedený u vlastníka. |

## Rozsah důkazu a další použití

Testový název není širší než jeho asserty. Případ s `BadPaddingException` kontroluje návrat `null`, přítomnost celočíselného příznaku resetu a zákaz `deleteAll`; neověřuje skutečný banner nebo notifikaci. Případ legacy migrace obsahuje jednu invokaci a kontrolu jejích interakcí; sám nedokládá druhé opakování. U `forceLogout` zde není assertion o zákazu serverového volání, ačkoli se v jiném případu počet serverových volání kontroluje.

Přiřazení všech 162 existujících identit ke konkrétním případům, přípravě a helperům zachovává doprovodná module evidence. 102 vnořených callbacků má vlastní původní ID a přesného vlastníka; 14 dalších callbacků patří k setup, nikoli k test cases. Nejde o plošné vyřazení testů ani o tvrzení, že všechny helpery lze nahradit shrnutím testovaného chování.

Četba neobsahovala běh Flutter testů, generování mocků, import aplikace do nástroje, platformní úložiště, skutečné preferences, účet, cookie, token, síť ani zařízení. Uvedené počty a metody kontrol jsou popisem zdroje; pro skutečné provedení by byl potřeba samostatný doložený výsledek odpovídající stejné revizi a prostředí.
