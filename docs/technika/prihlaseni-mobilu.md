# Přihlášení, relace a odhlášení v telefonu

[Technická příručka](README.md) · [První spuštění](../uzivatel/prvni-spusteni.md) · [Účet a data](../uzivatel/ucet-a-data.md) · [Serverová autentizace](../api/autentizace.md) · [Mobilní symboly](../reference/mobile/prihlaseni.md) · [Úklid účtu](uklid-uctu.md)

Mobil rozlišuje odpověď serveru, uložený přístupový token, cookie pro obnovu, místní identitu vlastníka dat a signál routeru. Tyto údaje se mění v několika po sobě jdoucích krocích. Nelze je zaměňovat za jeden příznak „přihlášeno“, jehož změna by současně a neomylně potvrdila každý zápis.

## Zapojení do aplikace

`injection.dart` nejprve načte a zaregistruje AccountScope. AuthStorage zaregistruje samostatně a přítomností tokenu předvyplní AuthStateNotifier. AuthApi dostává vlastní Dio sdílející cookie jar s hlavním klientem, tentýž jar i callback AuthStorage.getBackgroundRefreshToken pro obnovu z bezpečného zrcadla při chybějící cookie. Datum platnosti zapisuje API klient ještě před návratem access tokenu repository. Konkrétní AuthRepositoryImpl obdrží notifier, scope, databázi i nastavení; absence těchto závislostí je možná v testovacích konstrukcích, není zamýšlená běžná konfigurace telefonu.

Router má AuthStateNotifier jako `refreshListenable`. Po signálu znovu vyhodnotí redirect a zavolá asynchronní `AuthRepository.isAuthenticated`. Notifier oznamuje jen změnu booleánu, nepřihlásí uživatele sám. Repository při čtení přihlášení zjišťuje pouze nenulový token v AuthStorage; podpis, expiraci ani aktuální povolení účtu tím neověřuje.

Obdobně `AccountSession.hasActiveSession` slouží místnímu zápisu CGM: registrované úložiště bez tokenu znamená false, ale chybějící DI nebo neočekávaná vyhozená výjimka true. Pokud AuthStorage chybu samo zachytí a vrátí null, brána vrátí false. Nenulový prázdný text projde oběma kontrolami. Skutečnou platnost přístupu určuje server a další ochrana sběračů; tyto lokální pomocníky nelze použít jako náhradu autorizace.

## Ruční přihlášení

```mermaid
sequenceDiagram
    participant UI as Přihlášení v telefonu
    participant R as AuthRepositoryImpl
    participant API as AuthApi / vlastní Dio
    participant S as Server
    participant V as Trezor a cookie jar
    participant P as Datum relace v prefs
    participant A as AccountScope a místní data
    participant N as Router a monitoring
    UI->>R: login(email, password)
    R->>A: zvýšit generaci relace
    R->>API: POST /api/v1/auth/login
    API->>S: ověřit přihlášení
    S-->>API: access a cookie odpověď
    API->>P: uložit datum před návratem repository
    API-->>R: access token v paměti
    R->>A: zjistit server + sub a případné neodeslané
    alt známé přepnutí a blokující nebo neznámý počet
        R->>V: zkusit smazat cookie jar
        R->>A: znovu zvýšit generaci
        R-->>UI: NeodeslaneZaznamyException
    else pojistka dovolí pokračovat nebo se přeskočí
        R->>V: uložit access a čas zápisu
        R->>A: smířit server + sub, případně postupný úklid
        R->>V: zkusit zrcadlit refresh pro aktuální origin
        R->>N: oznámit přihlášení
        R->>N: zkusit zprávu, příznak tokenu a monitoring
    end
```

Generace se zvýší již před HTTP požadavkem. Selhání serveru ji tedy nevrací zpět. AuthApi odesílá e-mail a heslo tak, jak je dostal od formuláře; vlastní validaci či trim zde nepřidává. Z odpovědi přímo vyžaduje řetězcový `access_token`. Chybějící nebo neplatné odpovědní pole může vyhodit jinou výjimku než běžnou Dio chybu.

Uložení přístupu po povolení předuložovací pojistkou má pořadí token → současný UTC čas → odstranění starých plaintext zrcadel. Pokud selže druhý krok, token už může být uložen. Při povoleném přechodu známého účtu A na B je token B uložen před úklidem A; DB wipe nebo vyčištění kurzorů v `_reconcileAccount` mohou vyhodit před uložením nové identity. Dřívější izolovaný nosič doložil dílčí zápis nového tokenu s původním ID a dosud nezměněným notifierem; není to nově vykonaná Q3 kontrola. Není zde rollback všech předchozích kroků.

Po dokončené reconciliaci se pro aktuální `ServerConfig.origin` vezme první neprázdná cookie `refresh_token` vhodná podle cookie jar a uloží se zrcadlo pro pozadí. Při neznámém origin se metoda vrátí. Chyba jar nebo chybějící cookie je tolerovaná; existující staré zrcadlo se touto metodou nemaže. Ani selhání zápisu zrcadla nevyvolá chybu loginu, protože vlastní setter jej chytá. To je rozdíl mezi uložením hlavního access tokenu a doplňkové kopie refresh tokenu.

Nakonec se nastaví notifier na true a ve čtyřech odděleně zachycených krocích se zkusí vyřešit zprávu vynuceného odhlášení, odstranit příznak chybějícího backend tokenu, obnovit dříve zapnutý monitoring a zapnout dosud nerozhodnutý monitoring. Návrat loginu sám neprokazuje skutečný běh služby, úspěšný CGM cyklus ani doručení alarmu.

## Automatické přihlášení a přechodný výpadek

Bránou je místní `isLoggedInWithin(Duration(days:7))`. Čte čas **posledního uložení access tokenu**, který se mění i po refresh. Není to doba od posledního zadání hesla ani serverová platnost refresh relace. Rozdíl nyní−uložený čas musí být striktně menší než sedm dní; chybějící/neparsovatelný čas neprojde. Kontrola nemá dolní mez, takže budoucí místní čas projde také.

Pokud brána dovolí pokračovat, proběhnou nejvýše dva refreshe. Druhý je naplánován s dvousekundovou prodlevou. Po odpovědi se zkontroluje generace zachycená na začátku; starý výsledek se při rozdílu zahodí před uložením access tokenu. Datum platnosti však už mohl zapsat AuthApi. Následuje ještě předuložovací pojistka neodeslaných dat: její nenull výsledek vrátí false bez saveAccessToken, reconcile, mirror či notifieru. Jinak následují právě tyto kroky a true. Generace se po await pojistky znovu nekontroluje; nejde o zámek celé posloupnosti.

| Výsledky pokusů | Chování tohoto repository |
|---|---|
| Úspěch, stejná generace a povolení pojistkou | Uloží přístup, smíří účet a vrátí true |
| Pojistka vrátí odmítnutí kvůli neodeslaným | False bez nového access zápisu a bez finálního cleanup; nikoli typed exception do UI |
| Dvě Dio chyby s HTTP 401/403 | Při stále stejné generaci zavolá `_forceCleanup`, vrátí false |
| Alespoň jedna dočasná Dio chyba, žádný úspěch | Vrátí false; tato větev tokeny nemaže a sběrače nezastavuje |
| Nová generace před zpracováním starého úspěchu | Vrátí false bez uložení jeho tokenu |
| Nová generace před finálním úklidem po odmítnutí | Přeskočí úklid nové relace |
| Jiný typ výjimky než Dio | Může se šířit ven; celé tělo nemá obecný catch |

401/403 se určují podle statusu odpovědi. Timeout, 5xx, zrušení nebo absence odpovědi nedokládají odmítnutí přihlášení. Smíšená dvojice 401+500 nebo 500+401 nevyvolá destruktivní větev. Samotný návrat false také neříká, který důvod nastal; jeho interpretaci doplňuje UI.

Úspěšné `tryAutoLogin` přímo nevolá obnovení monitoringu ani vyřešení zprávy odhlášení, které má ruční `login`. Dvojí odmítnutí zase přímo používá `_forceCleanup`, nikoli `forceLogout`, takže z tohoto těla nevyplývá vyvolání okamžitého `VynuceneOdhlaseni.nastalo`. Jiné startovní či UI kroky je potřeba posuzovat zvlášť.

## Časové překryvy a generace

Kontrola generace auto-loginu probíhá po HTTP odpovědi, nikoli po každém následném await. V nosiči změna generace až uvnitř již zahájeného ukládání nezabránila dokončení starého zápisu a metoda nakonec vrátila true. Jde o mez kontrolního bodu, nikoli o důkaz reálného přepnutí účtu na telefonu v tomto okamžiku.

Ruční `login` generaci zvýší, ale před přijetím své odpovědi ji neporovnává. Dva přímo vyvolané souběžné loginy při opačném pořadí odpovědí skončily identitou staršího požadavku, který doběhl poslední. Toto je vlastnost repository; možnost vyvolat takový souběh přes aktuální formulář nebyla při tvorbě dokumentace prokázána. Zámek tlačítka ve formuláři a další volající vyžadují samostatné posouzení.

## Místní identita tokenu

`_userIdFromJwt` očekává přesně tři části tokenu. Z payloadu po doplnění base64url paddingu dekóduje JSON, pak přijme `sub` jako integer nebo parsovatelný celočíselný text. Jiný typ a chyby vracejí null. Záporné ID zde nemá vlastní zákaz. Header, podpis a expirace se neověřují: jde o místní výběr účtu z tokenu obdrženého od serveru, nikoli o samostatnou autentizační kontrolu.

Nečitelný token nebo chybějící scope dovolí tiché přeskočení reconciliace. Identita je kombinace serveru a ID. `jePrepnutiUctu` při chybějícím starém ID vrátí false; jiná známá ID znamenají změnu vždy. Při stejném ID a některém neznámém serveru vrátí false jako kompatibilitní pravidlo před migrací. Teprve dva známé servery se porovnají přesně, takže stejné ID na různých serverech spouští [úklid účtu](uklid-uctu.md). Helper sám adresy nenormalizuje; běžný caller je bere přes ServerConfig. Po průchodu AccountScope nejprve změní aktivní ID v paměti a potom se je pokusí uložit do preferencí; chybu tohoto zápisu loguje bez vyhození. Při známém cíli následuje pokus o server a klíč izolátu `origin|id`. Návrat proto nepotvrzuje společný úspěšný zápis identity. ID přežívá běžné odhlášení; neznámá původní identita není důkaz stejného člověka.

## Pojistka před uložením tokenu

`_odmitnoutKvuliNeodeslanym` dekóduje ID ještě z tokenu v paměti. Při nečitelném ID, nedostupném scope nebo DB vrátí null a kontrola se přeskočí. Bez rozpoznaného přepnutí se počet nečte. V dostupném kontextu změny nejprve zkusí převést čekající Syai ze souborové fronty do staré DB a až potom spočítá neodeslané. Přes komentář o čisté kontrole tedy může zapisovat měření a kurzor. Tento převod není odeslání dat tokenem nového účtu.

Když Syai převod vrátí false a následný počet uvádí syaiFronta 0, použije zástupnou 1. Když počet vyhodí, vznikne zástupná frontová operace `?` s počtem 1. To blokuje pokračování, ale neudává přesný počet ztracených či čekajících záznamů. Telemetrie do blokujícího součtu nepatří. DI chyby nejsou v lokálním count catch a nemusí se převést na typed exception. Běžný AccountScope při chybě čtení uloženého ID naopak vrací paměťovou hodnotu _cached, případně null; tato fallback hodnota ovlivňuje kompatibilitní rozhodnutí, není potvrzením prázdných dat.

Ruční login při odmítnutí zkusí vyprázdnit celý cookie jar, znovu zvýší generaci a vyhodí specializovanou výjimku. API již mohlo změnit datum nebo cookies; věta „token se neuložil“ označuje nový access zápis v repository, nikoli příslib nulových vedlejších účinků. Auto-login místo vyhození této instance vrátí false. Export, karanténu a vědomé zahození obsluhuje [přijatý uživatelský postup](../uzivatel/prihlaseni.md#když-změnu-zastaví-neodeslané-záznamy); repository je samo neprovádí.

Statický příznak `posledniObnovaDocasneSelhala` doplňuje UI vysvětlení po dočasných Dio výsledcích auto-loginu. Čistí se na začátku pokusu, je společný instancím a není označený účtem ani časem. Samotné false proto neznamená úspěšnou obnovu; typed odmítnutí guardu jej také nenastavuje. Testovací reset je prosté přiřazení false, ne odhlášení ani oprava serveru. Konkrétní vykreslení nové temporary karty má samostatný UI rozsah.

## Odhlášení, vynucení a výmaz

| Operace | Server a místní dopad |
|---|---|
| `logout` | Zkusí POST logout s aktuálním tokenem. Dio chybu zachytí a pokračuje do lokálního cleanup s `vypnulUzivatel=true`. Jiná výjimka před cleanup jej může přeskočit. |
| `forceLogout` | Bez serverového logout provede lokální cleanup s false, potom zkusí oznámit vynucené odhlášení. Používá se z interceptoru, aby se nevkládal další request do jeho vlastní fronty. |
| `_forceCleanup` | Zvýší generaci, požádá o stop sběračů, smaže auth klíče a cookies, fotografie, Garmin token a cache záměrů; nakonec nastaví notifier false. DB a CGM přístupy zachová. |
| `purgeLocalAccountData` | Po již potvrzeném serverovém výmazu navíc zkusí místní CGM přístupy, zdravotní DB, kurzory, karanténu a exporty. Finálně volá `_forceCleanup`; celý osobní preference cleanup přímo nevolá. |

Stop sběračů je postupná žádost background službě a registrovaným Libre/Dexcom pollerům, každá část má catch. Slovo „atomicky“ v některých komentářích není zárukou společné transakce nebo potvrzení ukončení všech procesů. Příznak `vypnulUzivatel` přebírá background služba pro svůj režim vypnutí a pojistky; zde se skutečný systémový budík neověřuje.

`AuthStorage.clearAll` a `cookieJar.deleteAll` v hlavním cleanup nejsou odděleně zachyceny. Selhání prvního auth delete tak může zastavit další tokeny, cookies, fotografie i změnu notifieru. Také následné oznámení ve `forceLogout` se pak neprovede. Metoda výmazu sice chytá dílčí chyby DB a kurzorů, ale její poslední cleanup může stejně vyhodit. Závěrečná věta komentáře „nevynechatelný krok“ proto není průkazem úspěšného odhlášení při poruše úložiště.

Fotografie se naopak čistí třemi samostatnými tolerantními voláními: jídla, potraviny a registrovaná fronta katalogu. Selhání jednoho nebrání dalším. Tyto přijaté žádosti nebyly v dokumentačním ověření autentizace skutečnými operacemi se soubory.

## Trezor, starší zrcadla a chyba čtení

AuthSecureKeys vymezuje právě `access_token`, `last_login_timestamp` a `background_refresh_token`. Klíč šifrované databáze, CGM přihlašovací údaje a osobní prahy se při tomto pojmenovaném auth úklidu nemažou. Není použit plošný deleteAll nad sdíleným trezorem.

`getAccessToken` nejprve zkusí přenos starých `bg_backend_token` a `bg_refresh_token` ze SharedPreferences. Nový secure klíč má přednost; migruje se jen při null. V bloku finally se staré plaintext položky odstraní, pokud se podařilo získat prefs, **také při neúspěšném zápisu do trezoru**. Syntetická chyba migrace tak odstranila jedinou starší kopii a vrátila null. To popisuje skutečné pořadí migrace, nikoli tvrzení, že proběhla bezeztrátová obnova přihlášení.

Při následné chybě čtení je rozhodující typ výjimky. Každá `PlatformException` bez kontroly code/message spustí jmenovité mazání auth klíčů. Nosič použil kód `synthetic-channel-error` a prošel stejnou větví jako chyba označená kryptograficky. Implementace tedy neposuzuje konkrétní důkaz poškozeného ciphertextu; komentář o prokázané poruše je širší než skutečná klasifikace.

Jiný typ chyby pouze vrátí null a zachová secure auth klíče. Jmenovitý poruchový cleanup `_smazJenAuthKlice` má každý delete v samostatném catch, na rozdíl od běžného `clearAll`. Potom zkusí odstranit legacy zrcadla a uložit epochový čas `secureStorageResetAt`. Tato značka je diagnostika, nikoli potvrzení, že všechny delete uspěly.

## Registrace a hranice klienta

AuthApi.register pošle e-mail, heslo a pouze neprázdnou trim pozvánku. Neodešle automaticky časové pásmo či jazyk, ačkoli serverové schema je umí. Odpověď zahodí, neobdrží z ní access token a neprovede automatický login. Dostupnost veřejné/studijní větve, politika hesla a neenumerující odpověď jsou popsány v [serverovém kontraktu](../api/autentizace.md).

## Ověření

Výchozí přezkum sedmi modulů vytvořil 48 karet a vykonal 93 izolovaných kontrol tehdejších auth tříd. Současných 12 jednotek Q3/ZK-4 z této dávky je přezkoumáno staticky včetně callerů a závislostí. Nová pojistka, převod Syai ani aktuální souběh nebyly těmito historickými nosiči znovu vykonány; žádný účet nebo telefon se při této aktualizaci nepoužil. Dříve doložené nezměněné větve si ponechávají svůj původní rozsah důkazu.

Dio, cookie jar, preference, trezor, GetIt a platformní služby byly výslovné náhrady. Požadovaná dvousekundová prodleva retry byla zaznamenána, ale ve speciální Dart Zone provedena hned; nejde o měření dvou sekund reálného čekání. Žádný skutečný token, účet, připojení serveru, soubor cookie, zdravotní DB nebo systémový alarm se nepoužil. Skutečný přihlašovací formulář a interceptor mají samostatné navazující ověření; tato kapitola je sama nepokrývá.

**ID:** `MOD-MOBILE-AUTH`. [Platnost vydání](../zmeny/vydani.md). Technické nálezy nejsou v této dokumentační zakázce opravami aplikace.

Pravidla obnovy při chybě běžného API, opakování požadavku a jeho generace popisuje [síťová vrstva](sitova-vrstva.md). Liší se od samostatného auto-login při startu.

[Přihlašovací UI](prihlaseni-a-aktualizace-ui.md) doplňuje vlastní 10s/15s čekání, událost klávesnice, následné ukládání credentials a karty; nevztahuje na ně automaticky záruky repository.

[Serverové odhlášení U7](../api/odhlaseni.md) doplňuje klientský průchod o revokaci při vypršelém přístupu. Mobilní metoda stále závisí na předané cookie; serverová novinka sama nedokončuje místní úklid.

Samostatná [platnost mobilního přihlášení](platnost-prihlaseni-mobil.md) popisuje současné ukládání refresh_expires_at, doplnění cookie ze secure zrcadla, hlášení odmítnutí z pozadí a úklid příznaků. Jádro U9 má 162 izolovaných kontrol; původních 93 kontrol nad dřívějšími těly zůstává historickým důkazem v rozsahu nezměněných větví, nikoli novým průchodem celé aplikace.

## Datum relace při změně účtu a souběhu

Aktuální pořadí má dva doložené důsledky. Při známém přechodu A → B AuthApi nejprve uloží datum B. Následující `_reconcileAccount` zavolá osobní úklid, jehož seznam obsahuje právě toto datum; po úspěšném loginu tak může být údaj neznámý. Přihlášení ke stejnému účtu ani první přiřazení identity tuto větev nevyvolávají. Další úspěšný refresh s datem je může doplnit.

Pokud starý automatický refresh doběhne až po novém ručním loginu, AuthApi uloží datum staré odpovědi. Repository poté díky rozdílné generaci vrátí false a starý access token neuloží. Zachovaný nový token a přepsané datum tedy mohou patřit různým odpovědím. Datum je upozorňovací údaj, nikoli důkaz identity či platnosti současného přístupu.

Tyto dvě posloupnosti prošly 31 izolovanými kontrolami původních auth tříd a přesného prefs bloku úklidu. Databáze, adresáře, monitoring a ostatní úklidové služby byly explicitní paměťové náhrady; nebyl spuštěn celý systémový úklid. Dalších 97 kontrol pokrývá vybrané původní metody přihlašovací stránky, pruhu, routeru a cílení upozornění. [Úplný výklad a limity](platnost-prihlaseni-mobil.md), [referenční karty návazností](../reference/mobile/prihlaseni-navaznosti.md).

[Background loader a LLU přihlášení](cgm-pristup-a-llu.md) doplňují samostatnou cestu po secure zrcadlech a hranice finally; nelze je zaměnit za celou běžnou přihlašovací obrazovku.
