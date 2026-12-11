# Garmin: telefonní kopie staršího tokenu

`GarminTokenService` spravuje přístupový token uložený v telefonu pro zachovanou starší větev Garmin Connect IQ. Umí jej načíst, převést ze starého úložiště, místně posoudit datum, vyžádat nový token a zkusit vymazat místní kopie. Tato služba nepřenáší nový token do hodinek. Současný průchod začíná [osmiznakovým kódem z hodinek](../uzivatel/garmin-parovani.md); jeho [mobilní párování](garmin-parovani-mobil.md) používá jiné operace.

Platnost: zdrojový snímek z 25. října 2026. Produktový stav je zachovaná kompatibilní implementace se skrytou navigační cestou; dokument je ověřen čtením kódu. Nové vydání tokenu, úložiště telefonu, notifikace ani průchod na zařízení zde nebyly spuštěny. Doklady sestavení a nasazení celého projektu mají vlastní [evidenci vydání](../zmeny/vydani.md); samy nedokládají provedení tohoto konkrétního průchodu.

## Dosažitelnost a životní cyklus

`injection.dart` registruje singleton se sdíleným `apiClient.dio`. Konstruktor ponechá HTTP klienta a zvolí vložené `FlutterSecureStorage`, případně výchozí instanci. Konstrukce nečte úložiště a neověřuje jeho dostupnost.

Router zachovává `/garmin-ciq` a `GarminCIQSettingsPage`. Běžná položka Garminu v rozcestníku Zdraví nyní vede na `/garmin-pair`; původní položka vedoucí na kompatibilní obrazovku byla odstraněna. Route se řídí společnými podmínkami přihlášení a dokončení průvodce. Samotná existence route neznamená, že uživatel najde stejnojmennou položku v Nastavení. [Uživatelské vysvětlení zachované obrazovky](../uzivatel/garmin-parovani.md#starší-kompatibilní-obrazovka) popisuje pouze její skutečné ovládání.

Přímými běžnými volajícími jsou kompatibilní obrazovka, denní údržba `BackgroundCgmService` a odhlašovací úklid `AuthRepositoryImpl._forceCleanup`. Pro `isExpired()` nebylo ve zkontrolovaných produkčních voláních nalezeno přímé použití; obrazovka vyhodnocuje vlastní `_daysLeft`. [Individuální reference všech 11 definic](../reference/mobile/garmin-token-telefon.md) zachovává také tento samostatný helper.

## Uložené údaje a migrace

Token je přístupový údaj. Služba používá dva společné klíče bez přípony účtu: `garmin_device_token` a `garmin_token_expiry`. První drží řetězec, druhý text místního data. Kanonické čtení probíhá přes secure storage; stejné názvy ve `SharedPreferences` slouží starší migraci a úklidu. Není zde společná transakce tokenu a data ani ověření jejich souladu s JWT nebo účtem.

Před prvním `getToken()` nebo `getExpiry()` proběhne následující pokus:

1. Je-li `_legacyMigrationDone` již `true`, migrace ihned skončí. Jinak jej nastaví na `true` ještě před prvním čekáním na I/O.
2. Načte starší token z prefs. Chybějící token ukončí pokus; osamocený starší údaj expirace se v této větvi nemaže.
3. Načte secure token. Pouze pokud je `null`, zapíše starší token a případnou starší expiraci. Existující secure token chrání před přepsáním, současně však zabrání i doplnění jeho chybějící expirace.
4. Odstraní oba starší klíče z prefs.

Celý blok zachytí chybu a pokračování čtenáře pak závisí na jeho vlastním secure čtení. Flag se při chybě nevrací na `false`. Neznamená dokončený převod a nesdílí žádný rozpracovaný `Future`: souběžný druhý čtenář může přeskočit právě probíhající migraci. Částečně uskutečněné zápisy a odstranění se nevracejí zpět. Nová instance začíná znovu s `false`, ale odhlášení flag stávající instance nemění.

`getToken()` vrátí uložený řetězec, včetně případného prázdného řetězce; při absenci nebo zachycené chybě vrátí `null`. `getExpiry()` samostatně čte datum a použije `DateTime.tryParse`; neplatný či chybějící text a chyba čtení mají výsledek `null`. Ani metoda neprověřuje platnost serverového přístupu. Neznámé datum nelze zaměnit s nulou dnů.

## Místní dny a meze expirace

Pravidlo `CALC-GARMIN-LEGACY-PHONE-EXPIRY` je technická heuristika. Vstupem je místní datum z úložiště a čas telefonu po jeho přečtení. Výpočet je:

```text
expiry == null → days = null
jinak days = trunc_towards_zero((expiry − phone_now) / 24 hodin)
needsRenewal = days != null && days <= 30
isExpired = days == null || days <= 0
```

`Duration.inDays` vrací celé 24hodinové úseky a zkracuje směrem k nule. Kladných 23 hodin proto dává `0`; helper `isExpired()` již vrátí `true`. Při 30 dnech a 23 hodinách je výsledek `30` a obnova vyhoví prahu; při 31 přesných dnech je `31` a nevyhoví. Chybějící expirace dává současně `needsRenewal=false` a `isExpired=true`. Dostupné budoucí datum lze načíst i bez tokenu.

Kompatibilní obrazovka používá pořadí: chybějící token → šedý stav; jinak známé dny `<=0` → červený; známé dny `<=30` → oranžový; ostatní → zelený. Nenulový token s neznámou expirací se tak může zobrazit jako **„Platny jeste null dni“**. To je omezení implementace, nikoli doložená platnost přístupu. Červený stav také může nastat ještě během posledního kladného zlomku dne. Obrazovka navíc načítá token, datum a počet dnů postupně, takže při souběžné změně nemusí pocházet z jednoho okamžiku.

Toto pravidlo se liší od přímého časového porovnání aktivních zařízení v současném párování. Server při autorizaci posuzuje vlastní token; místní celé dny jeho rozhodnutí nenahrazují.

## Nové vydání a částečné účinky

`generateNewToken()` odešle autentizovaný `POST /api/v1/auth/device-token` s `device_type=garmin_ciq` a pevným názvem `Garmin Venu SQ 2`. Název se neodvozuje z právě připojeného modelu hodinek. Sdílený klient přidává uživatelskou autentizaci přes interceptor; služba sama nepřipojuje opt-in hlídání generace účtu ani zrušovací token.

Backendový `create_device_token` vytvoří nové JTI, podepíše token pro aktuálního uživatele a zaregistruje jej do evidence. Commit nastane před vrácením odpovědi. Tato legacy operace nevolá odvolání předchozích tokenů. Ztracená odpověď proto může nastat až po úspěšném vydání; opakování může vydat další token. Podrobné serverové a současné párovací souvislosti jsou v [technice Garmin párování](garmin-parovani-server.md).

Klient načte `device_token` jako `String?`. Při `null` skončí bez úspěchu; prázdný řetězec místně neodmítá. `expires_in_days` očekává jako `int?`, při `null` použije `365`. Není zde kontrola kladnosti; jiné typy mohou skončit v zachycené chybě. Potom spočítá `DateTime.now().add(Duration(days: daysFromServer))`, samostatně zapíše token, samostatně ISO datum a teprve poté nastaví migrační flag a vrátí token.

Datum telefonu vzniká až po přijetí odpovědi a není přečteným JWT `exp`. `Duration(days:365)` znamená 365 úseků po 24 hodinách, nikoli obecně kalendářní rok. Při změně letního času se může změnit místní hodina. Lokální ISO řetězec nemá příponu `Z` pro UTC; služba zde neukládá samostatný identifikátor časového pásma.

Výjimka v celé operaci vrátí `null`. Může se to stát po serverovém commitu nebo po prvním secure zápisu, takže „Chyba generovani tokenu“ nedokládá nulové účinky. Úspěšný návrat dokládá dokončené dva zápisy z pohledu této metody, avšak nepozoroval hodinky a neověřil na nich přístup. Návrat ani zápisy nemají vlastní zámek; více generování může vzájemně přepsat lokální kopii.

## Automatická údržba a notifikace

`checkAndRenewIfNeeded()` pouze jednou vyhodnotí práh a nejvýše jednou zavolá nové vydání. `true` znamená nenulový návrat z vydání. Samotná služba nemá časovač.

Volající `BackgroundCgmService.initialize` po své předchozí inicializaci spustí údržbu bez čekání a založí `Timer.periodic` s 24hodinovým intervalem. Callback také nečeká na dokončení údržby. Skutečný běh vyžaduje živý proces, úspěšné dosažení této části inicializace a funkční přihlášení a připojení. Kód nezaručuje přesný denní termín na každém Androidu, obnovení zmeškaných termínů ani nepřekrývání souběžných pokusů.

Pokud služba vrátí `true`, údržba žádá zobrazení notifikace s ID `10` v kanálu `cgm_foreground`. Text oznamuje obnovení a vybízí ke zkopírování údaje z telefonu. **Samotný token v notifikaci obsažen není.** Odkazovaný text „Nastavení → Garmin Connect IQ“ neodpovídá současné běžné položce vedoucí na párování kódem. Selhání údržby se loguje; novou notifikaci či úspěšné doručení nikdo tímto čtením neověřil.

Kompatibilní obrazovka přesto obecně slibuje obnovu 30 dnů předem a „notifikaci s novým tokenem“. Příručka proto výslovně popisuje podmíněný pokus o obnovu a oznámení, nikoli automatickou aktualizaci hodinek. V aktuálním `GlucoBiteWidgetApp.mc` je starý příklad pevného vložení tokenu zakomentovaný a výslovně označený k nepoužití; pokyny staré obrazovky nelze přenést do současné instalace widgetu.

## Odhlášení, úklid a souběh účtu

`clearToken()` nejprve v jednom chráněném bloku sekvenčně smaže secure token a datum. Při chybě prvního mazání se druhé nemusí provést. V odděleném bloku zkusí získat prefs a odstranit oba starší klíče; chyba zde opět může přeskočit zbývající krok a je potlačena. Návrat je `void`, bez následného ověřovacího čtení. Jde o pokus odstranit místní kopie, bez požadavku na serverové odvolání a bez důkazu fyzického výmazu všech kopií.

`AuthRepositoryImpl._forceCleanup` nejprve zvedá generaci účtu, zastavuje account pollery a čistí přihlašovací úložiště a cookies; poté se dostává také ke Garmin úklidu. Chyba některého dřívějšího nechráněného čekání může pozdější krok přeskočit. Zvýšení generace účtu samo nezamyká tuto službu: ta nepřidává generační extra k požadavku ani nekontroluje zachycenou generaci po odpovědi. Rozpracované vydání může zapsat lokální údaje i po místním úklidu. Z tohoto statického pořadí nelze odvozovat, že k takové události na skutečném účtu došlo.

Přihlášení, serverová evidence zařízení, token uložený v telefonu a token v hodinkách jsou samostatné stavy. Zkopírování řetězce do schránky rovněž nedokládá jeho přenos do hodinek ani odvolání dřívějšího přístupu. Tokeny nezveřejňujte ve snímcích a diagnostických výpisech.

## Přehled kontroly

Celý primární zdroj, jeho 11 definic a 7 deklarací polí jsou popsány jednotlivě. Související soubory jsou použity jako kontext skutečných volání, nikoli nové duplicitní symboly. Převzatý pasivní AST odpovídá stejnému otisku zdroje; nový parser ani aplikace neběžely. Hraniční příklady jsou ručně odvozené a neprovedené. Ověření telefonu, notifikace, hodinek a souběhu nad skutečnou platformou zůstává samostatným následným úkolem.
