# CGM: přístup k backendu a obnova LLU přihlášení

[Provozní stav](cgm-provozni-stav.md) · [Zapnutí služby](cgm-monitoring-rizeni.md) · [Přihlášení mobilu](prihlaseni-mobilu.md) · [Přenos](cgm-prenos-a-okna.md) · [Karty implementace](../reference/mobile/cgm-pristup-a-llu.md)

BackgroundCgmService má dva odlišné přístupy: backendový token pro vlastní server a LLU přihlášení pro přímé získání Libre dat. Secure storage a předvolby mají různé role. Předvolby obsahují pracovní zrcadla a historické migrační klíče; nejsou potvrzením, že je účet právě přihlášený nebo že token u serveru platí.

## Pořadí ve skutečném cyklu

Na začátku čtení backendového přístupu caller vynuluje per-isolate `_secureReadFault`, vyžádá `_loadBackendAccessToken` a při null zkusí jednu obnovu samostatnou refresh cestou. Přímá LLU větev potřebuje backendový přístup pro push na vlastní server. Bez něj smí LLU číst a alarmovat jen za podmínek [brány bez tokenu](cgm-synchronizace-celek.md#bez-tokenu). Samotné uložené LLU přihlašovací údaje proto v tomto calleru nejsou náhradou backendové session.

Pokud se backendový token nepodaří získat, classifyMissingBackendToken rozliší nečitelné úložiště a chybějící přihlášení. První zvyšuje čítač selhání, druhé je konfigurační stav bez zvýšení. Obě větve mohou zapsat trvalý marker chybějícího přístupu. Cyklus se pak vrátí, pokud nesplní [bránu bez tokenu](cgm-synchronizace-celek.md#bez-tokenu) s lokálním zdrojem. To není důkaz úspěšného alarmového průchodu; novější životní čas aplikace nebo spuštěná služba nejsou náhradou dostupných podkladů.

<a id="typ-obnovy"></a>
## Typ výsledku obnovy a brána bez tokenu

Ve vydaném APK 1.41.0+55, ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026) i v současném kódu repozitáře vrací obnova na pozadí ([`_bgObnovBackendToken`](../reference/mobile/cgm-pristup-a-llu.md#symbol-7fb37331afbeaa01)) vedle tokenu i typ výsledku. Typ určuje čistá [`klasifikujObnovu`](../reference/mobile/cgm-pristup-a-llu.md#symbol-eaadeb3d37064a71) nebo přímo obnova:

| Situace obnovy | Typ | Smí průchod bez tokenu číst lokální zdroj |
|---|---|---|
| Úložiště čitelné, refresh token chybí nebo je prázdný | `bezRefreshTokenu` | Ne (odhlášení) |
| Refresh token nešel přečíst | `uloziste` | Ano |
| Server vrátil 401/403 (spustí se i hlášení U9) | `odmitnuto` | Ne, pokud v průchodu nebyla porucha úložiště |
| 5xx, 429, 408 nebo výjimka během obnovy | `sit` | Ano |
| Jiný kód, nečitelný JSON, chybějící access token | `jinaChyba` | Ne |
| 200 s access tokenem | `ok` | Netýká se, token je |

„Ano“ platí jen beze změny účtu a jen s lokálním zdrojem; rozhoduje [`smiCistCgmBezTokenu`](../reference/mobile/cgm-pristup-a-llu.md#symbol-2e3305a286b164cc). Lokálním zdrojem jsou LLU zrcadla, zapnuté Syai a od R1-C (`488b56866`, 3. 11. 2026, poprvé ve vydaném APK 1.43.0+57, je i ve vydaném APK 1.44.0+58) také Dexcom Share čtený přímo z telefonu, pokud jsou v trezoru údaje Dexcomu (`maLokalniZdrojCgm`). Trezor Dexcomu se kvůli bráně čte jen tehdy, když čtení bez tokenu smí a nestačí LLU ani Syai. Porucha úložiště se bere za celý průchod, takže povolí čtení i po odmítnuté obnově, když předtím selhalo čtení access tokenu. Typ `sit` vzniká z jakékoli výjimky v obnově, také z chyby zápisu nového tokenu; neprokazuje výpadek sítě. Zamítnutý průchod končí bez vyhodnocení alarmů, ale ne potichu: chyba a trvalý marker nedostupného přístupu jsou zapsané předem a vychází z nich oznámení 41 i pruh. Uživatel jen s Dexcomem, který nemá údaje Dexcomu v telefonu (data čte jen náš server), lokální zdroj nemá, takže bez serveru alarm z pozadí nedostane. Čtení a alarm z přímého Dexcomu bez serveru jsou ověřené automatickými testy; na fyzickém telefonu se zastaveným serverem nevyzkoušené (test `dexcom_pozadi_r1c_2026_11_03_test.dart` ověřuje jednotlivé kroky: přímé čtení T2-1 až T2-6, lokální zdroj bez serveru T2-7 a bránu alarmu T5). Prahy, kanály ani texty alarmů tato brána nemění. Popis je přečtený ze zdroje, nikoli vykonaný.

<a id="migrace-zrcadel"></a>
## Přenos starých zrcadel do trezoru

**Pravidlo `CALC-CGM-AUTH-MIRROR-MIGRATION`** popisuje pořadí úložišť, nikoli ověření hesla nebo bezpečnou transakci.

| Podklad | Současné chování loaderu |
|---|---|
| Secure access není null | Vrátí tento text; metoda sama neověří neprázdnost nebo platnost. |
| Secure access chybí a legacy access existuje | Zkusí jej uložit do nového secure klíče a použít. |
| Legacy refresh existuje a nové refresh pole chybí | Zkusí jej samostatně převést. |
| Chyba uvnitř try | Nastaví read-fault příznak a vrátí null, pokud následný finally návrat nepřepíše výjimkou. |
| Konec, úspěch i neúspěch | Ve finally postupně odstraní oba legacy klíče. |

Neúspěšný secure zápis přesto vede k pokusu odstranit starou kopii. Stejný vzorec byl dříve doložen v AuthRepository jako FIND-D3-229; zde jde o jinou background metodu. Nemá se popisovat jako bezeztrátová migrace. Také selhání migrace refresh může nahradit návrat již dostupného access tokenu hodnotou null.

Kritická je hranice finally: pokud první odstranění vyhodí výjimku, přepíše dříve připravený návrat a druhé odstranění se nezkusí. Tato výjimka není zachycená v předchozím catch a nemusí se projevit stejným read-fault příznakem. Bool návraty odstranění se naopak nevyhodnocují. Komentář o tom, že staré přihlašovací údaje „nesmějí přežít“, tedy není potvrzenka úspěšného perzistentního výmazu.

Přesný zdroj použitého shared_preferences2.5.5 navíc ukazuje, že remove nejprve vyčistí místní cache a až potom vrátí Future s výsledkem podkladového úložiště. RAM fixture s neúspěšným výsledkem modeluje možný stav perzistence; není tvrzením, že skutečný lokální getter po false nutně vrátí starou hodnotu. Skutečné úložiště ani jeho porucha se při dokumentování nevyvolávaly.

Loader sám nevynuluje dřívější fault příznak a nenull výsledek neznamená ověřenou session. Obnova a serverové odmítnutí mají další vrstvy. Pro uživatelské zotavení použijte [popsané přihlášení](prihlaseni-mobilu.md), nikoli ruční přesouvání tokenů nebo zásah do cizích klíčů.

<a id="llu-obnova"></a>
## Dva pokusy LLU a otisk účtu

**Pravidlo `CALC-CGM-LLU-RELOGIN`** používá secure položky llu_email a llu_password. Chybějící nebo prázdná položka skončí bez HTTP. Region je uložený host nebo výchozí api-eu.libreview.io. Nejde o obecný veřejně stabilní Abbott kontrakt; příručka popisuje současný zdroj GlucoBite a zde neověřuje skutečnou dostupnost služby.

Login posílá JSON a produkt llu.ios s verzí 4.16.0 a odpovídajícím iPhone User-Agent. Foreground mobilní služba i serverový poller mají při přezkumu stejnou zdrojovou verzi. Samotný helper GET hlaviček přidá account-id/login-id jen při nenull a neprázdném řetězci; bílé znaky netrimuje a sám neprovádí autorizaci.

Přihlášení má nejvýše dva pokusy. JSON odpověď HTTP 200 může obsahovat redirect=true a region; metoda uloží nový host api-region.libreview.io a pokračuje. To není vlastní obsluha libovolného HTTP3xx přesměrování: rozhoduje o konečném statusu vráceném klientem. Dva JSON redirecty vyčerpají dva pokusy, další login se už v tomto volání neprovede, přesto poslední region může zůstat uložený.

Každé čekání na login HTTP má 15s timeout. Nejde o horní mez celé operace včetně čtení a zápisů úložišť. Při vypršení se vrátí null; pozdější dokončení syntetického Future už původní dokončenou větev nedopsalo. Skutečný vzdálený požadavek a jeho zrušení se tímto testem neověřují.

Při nonnull token řetězci se uloží LLU zrcadlo. Metoda přijme i prázdný řetězec, neověřuje jeho expiraci a neaktualizuje zde patientId nebo loginId. Z neprázdného `user.id.toString` spočítá SHA256 UTF8 jako account-id. Tento otisk je technická hlavička; není heslem, tokenem ani samostatným ověřením identity člověka.

Pokud user.id chybí, starý account-id se v této metodě nevymaže. Pokud jeho zápis selže až po tokenu, metoda vrátí null, ale nový token může zůstat vedle starého otisku. Jde o částečné zápisy bez rollbacku. Převzatý návrat nebo jediný záznam cache proto neprokazují konzistentní nové přihlášení všech navazujících požadavků.

## Čas z Abbottu má společného vlastníka

`_parseAbbottTimestampBg` jen předá ts a nullable zoneName společnému LibreAbbottTimestamp.parse. Nevytváří druhou zónovou heuristiku, ale také sám neověřuje její algoritmus. Při tvorbě dokumentace je tenký obal posouzený ze zdroje; neprovedla se nová zkouška společného parseru, přechodů letního času nebo skutečného senzoru. [Význam časů CGM](../medicina/cgm-a-cas.md) odděluje měření od stažení.

## Historie a rozsah důkazů

Git zachytil loader a GB-017 v commitu 11.7., úpravy při diagnostice přístupu 30.–31.8.; LLU relogin je doložen nejpozději v červnovém commitu a helper hlaviček v commitu 18.8. Zdrojové komentáře uvádějí dřívější auditní dny. Komentář, vložení do commitu a skutečné nasazení jsou samostatné události.

55 nových izolovaných případů původních čtyř metod a podpůrného _readSecure prošlo v prvním úplném běhu. SHA256 vykonala skutečná místní crypto3.0.7 se závislostmi typed_data1.4.0/collection1.19.1, zkopírovanými s licencemi a otisky pouze do pracovního prostoru dokumentace; očekávání otisků byla nezávisle spočtena Python hashlib. Neproběhla instalace knihoven. Původní 15s timeout se nezkracoval. Secure storage, prefs a HTTP byly RAM poskytovatelé s výhradně umělými hodnotami; nedošlo k přihlášení, čtení skutečného trezoru ani síťovému požadavku. [Evidence](../vyvoj/overeni-dokumentace.md#overeni-cgm-pristup-a-llu-20261023).

Vlastník: mobilní background přístup. Zdrojový přezkum 23.10.2026; [vydání](../zmeny/vydani.md). Tento přezkum není celá synchronizační smyčka, skutečná dostupnost Abbottu nebo klinické ověření.
