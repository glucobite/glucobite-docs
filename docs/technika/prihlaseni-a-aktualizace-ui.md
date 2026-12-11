# Přihlašovací obrazovka a stavové přechody aktualizací

[Technická příručka](README.md) · [Přihlášení: repository](prihlaseni-mobilu.md) · [Síťová vrstva](sitova-vrstva.md) · [Návod přihlášení](../uzivatel/prihlaseni.md) · [Reference LoginPage](../reference/mobile/prihlaseni-obrazovka.md) · [Reference aktualizačního UI](../reference/mobile/aktualizace-obrazovky.md)

LoginPage nabízí několik cest ke stejné repository, ale každá má jiné čekání, následné kroky a stav chyb. UI hláška tedy není vždy přímým obrazem stavu tokenů. Obnova, místní ověření zařízení, ruční heslo a ovládání aktualizace mají samostatné stavové přechody.

## Vznik přihlašovací stránky

initState spotřebuje čekající e-mail z LoginEmailPrefill a připojí listener pro další registraci. V běžném režimu spustí _tryAutoLogin; dokud není _autoLoginAttempted, build ukazuje spinner. Automatický pokus je omezen wrapperem na 10 s. Úspěch naviguje pojmenovanou trasou dashboard; skutečný router může následně uplatnit další brány aplikace.

Režim znovuPrihlaseni na /relogin nastaví _autoLoginAttempted ihned a jen připraví dostupnost biometrického tlačítka. Automatickou obnovu ani automatický biometrický dialog nespouští. Přidává záhlaví Znovu přihlásit k serveru s návratem; po vědomém úspěchu se vrátí na předchozí stránku, případně /dashboard.

Při neúspěchu běžného úvodního pokusu či jeho zachycené chybě stránka postupně přečte povolení biometrie a uložené údaje, reload prefs s příznakem vynuceného odhlášení a stav authRepo.isAuthenticated. Teprve potom povolí formulář. Chyba dílčího čtení se většinou zachytí, ale některá získání DI jsou mimo try; samotný 10 s limit tedy není univerzální horní hranicí celého načítání obrazovky.

LoginEmailPrefill je jednorázová paměťová schránka. RegisterPage do ní vloží email.trim a zvýší notifier i pro prázdnou hodnotu. Otevřená LoginPage proto předvyplnění přijme i bez nového initState. Vyzvednutí schránku vyprázdní před kontrolou mounted; po zániku spotřebitele může být hodnota spotřebována bez zobrazení. Heslo ani token schránkou neprocházejí.

## Čtyři cesty a jejich rozdíly

| Cesta | Čekání UI | Po úspěchu | Po neúspěchu |
|---|---|---|---|
| Úvodní automatický pokus |10 s; timeout=false | Požadavek navigace dashboard | Připravit formulář, karty a možnost biometrie |
| Zkusit znovu |10 s; vlastní ochrana souběhu retry | Navigace; busy zůstane do zániku stránky | Přepočítat kartu podle místního tokenu a dříve načteného forced timestamp |
| Ověření zařízení + uložené heslo | Systémové ověření; poté 15 s na repository.login | Sync bez await; v relogin návrat nebo /dashboard, jinak pojmenovaný dashboard | Chyba serverlogin do formuláře; chyba systémového ověření se potlačí |
| Ruční formulář | Bez vlastního timeout wrapperu | Nastavit wasLoggedIn, uložit credentials, spustit sync bez await, návrat podle režimu | Detail Dio nebo text jiné výjimky; finally vypne loading |

Future.timeout **neruší původní operaci**. Syntetické scénáře po timeoutu dokončily původní Future; u biometrické cesty mohla repository následně změnit svůj stav. Záruky skutečné repository a její generace jsou vyloženy [samostatně](prihlaseni-mobilu.md); UI timeout je nenahrazuje.

Spuštění sync bez await není potvrzením dokončeného přenosu. Tento bundle ověřoval pouze vyvolání náhradní služby, nikoli skutečné přenesení dat.

## Karty a ověřování zařízení

Dočasná karta má dvě podmíněné varianty. Původní helper `loginNabidnoutZkusitZnovu` vyžaduje neúspěch, zachované místní přihlášení a nepřítomnost známého vynucení. Nový `loginVysvetlitDocasnouObnovu` vyžaduje neúspěch, informační příznak dočasné obnovy, naopak nezachované místní přihlášení a také žádné známé vynucení. Pro stejný snímek vstupů jsou tyto alternativy vzájemně vyloučené. Místní isAuthenticated znamená nenull token, nikoli serverové ověření; chybová cesta jeho čtení může dát false.

Getter `_obnovaDocasne` je OR lokálního `_autoLoginVyprsel` a společného příznaku repository. Wrapper nejprve lokální flag čistí, potom čeká na `tryAutoLogin().timeout(10 s)`; callback vypršení flag nastaví a vrátí false. Reset příznaku neznamená úspěšnou obnovu. Příznaky nejsou označené účtem, pořadím pokusu ani časem čerstvosti a samotný timeout neurčuje síťovou příčinu. Repository a jeho vybrané generační kontroly mají [vlastní výklad](prihlaseni-mobilu.md).

Úvodní pokus po neúspěchu čte settings, forced timestamp a místní auth stav, vypočte obě varianty a při mounted je uloží. Celé načtení formuláře proto nemá univerzální desetisekundovou horní mez. Retry po neúspěchu znovu čte místní auth, ale forced timestamp používá dříve načtený. Jeho busy guard brání jen dalšímu retry: build tlačítko neřídí `_loading`, takže nejde o společný zámek s ručním nebo biometrickým loginem. DI lookup je po nastavení busy a mimo try; chyba může ponechat busy true. Úspěšná navigační větev jej také před návratem neresetuje.

Build zobrazuje kartu až po počátečním spinner gate, při alespoň jedné dočasné variantě a při null forced timestamp. Varianta se zachovaným přihlášením má přednost pro klíč a text; varianta bez tokenu používá `login-docasna-obnova-bez-tokenu` a lokalizaci `vzkLoginObnovaDocasneSelhala`. Retry je pojmenovaný method tear-off, ne nová closure. Text o pokračujících alarmech je tvrzení UI; tyto bool podmínky běh senzoru ani služeb neměří. [Osm úplných karet a scoped render](../reference/mobile/prihlaseni-obrazovka.md#symbol-a86378da0997e03b) dokládá konkrétní jednotky bez nového vykonání.

V běžném režimu karta „Byli jste odhlášeni“ vychází z uloženého timestamp. Její český text vysvětluje zastavené vyhodnocování alarmů; tato stránka skutečný běh služeb neměří. Kartu vykreslí až po neúspěšném automatickém pokusu. Při chybě čtení příznaku ji může vynechat. Jeho zápis zajišťuje samostatné VynuceneOdhlaseni po forceLogout, nikoli každá chyba obnovy.

Biometrické tlačítko je dostupné podle uloženého enable flagu a credentials. Schopnost zařízení se kontroluje až při použití: postačí canCheckBiometrics **nebo** isDeviceSupported. Authenticate má stickyAuth=true, biometricOnly=false a anglický důvod. Může tedy použít systémový fallback; nejde o samostatnou biometrickou autentizaci serveru. Po místním přijetí odešle běžný e-mail a heslo. Úvodní neúspěšný auto-login může tento dialog automaticky spustit po 500 ms.

Čtení biometrického enable flagu a credentials v _tryBiometricLogin je před vnitřními catch. Chyba těchto závislostí se může šířit. Výjimka samotného authenticate naopak vymaže _error, aniž rozlišuje zrušení a platformní závadu.

## Formulář a současné meze

Email validator vyžaduje pouze neprázdný text po trim; neověřuje formát. Heslo vyžaduje pouze neprázdnost bez trim, takže mezery projdou a odešlou se beze změny. Registrační heslová politika není tímto validatorovým pravidlem.

Ruční login vždy po úspěchu uloží credentials pro budoucí ověření zařízení, i když je biometrika aktuálně vypnutá. Selhání tohoto následného zápisu se zobrazí jako chyba formuláře; již úspěšné přihlášení repository se nevrací zpět. Nosič doložil přihlášenou repository, nastavené wasLoggedIn, chybu credentials a nevyvolanou navigaci/sync. V reálné aplikaci může navíc na změnu relace reagovat router nezávisle.

Loading vypne hlavní tlačítko, biometrické tlačítko a registrační odkaz. Heslové onFieldSubmitted ale volá _submit bez podmínky; samotná _submit nemá guard. Dvě kontrolovaná vyvolání proto provedla dva loginy, dvě uložení a dva požadavky sync/navigace. Skutečný průchod klávesnicí v Androidu nebyl vykonán, vazba události v build je však doložena zdrojem.

Současný Dio catch ručního formuláře před změnou UI kontroluje mounted. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) nejdřív `serverNeodpovedel` pozná, že server vůbec neodpověděl (chyba spojení nebo vypršený čas bez odpovědi), a pak se ukáže `loginServerNedostupny`. Odpověď 403 s kódem `account_deactivated` ukáže větu `loginUcetDeaktivovan`; kód se čte z pole `error` těla odpovědi (do něj chyby přebaluje server), záložně z `detail`. Ostatní viditelný text se získává přes `textChybyPrihlaseni`. Seznam detailů s lokací email vede k lokalizované větě pro neplatný e-mail; jiný seznam použije neprázdné message nebo obecnou chybu. Neprázdný řetězec detail/message se použije po trim. Chybějící data se tedy nepřevádějí automaticky na doslovný text null ani se zde přímo nevypisuje celý validační seznam. Tato cílená oprava prose používá již přijatý současný `_submit` a ručně přečtený formatter; jeho MD-3 symbolové záznamy a historické kontroly se znovu nepřebírají.

## Zapomenuté heslo a registrace

Dialog obnovy hesla začíná prázdným e-mailovým polem; nepřebírá rozepsanou adresu formuláře a nemá form validator. Zrušení vrátí null, Odeslat trim text. Neprázdný výsledek při mounted vyvolá POST requestResetPath přes běžný ApiClient.

Úspěch i **jakákoli zachycená chyba včetně transportní** vedou ke stejnému textu: „Pokud e-mail existuje, byl odeslán odkaz pro obnovení.“ Je to obecná zpětná vazba, ne doklad doručení ani potvrzení, že server žádost přijal. Dialogový kontrolér nemá v této metodě explicitní dispose. Samotný dialog byl zdrojově přečten, nebyl v nosiči vykonán.

Registrační odkaz ovládá sestavovací ENABLE_REGISTRATION, v AppConfig defaulttrue. Loading ho vypíná. Serverové povolení registrace a studijní režim jsou nezávislé; viditelný odkaz nezaručuje dostupnou registraci.

## Aktualizační UI

Kořen GlucoBiteApp přepíná router a ForceUpdatePage podle updateRequired; úplná reference popisuje i všechny vnořené buildery. Neblokující proužek a řádek Nastavení používají dva odlišné notifiery a sdílenou nabídku, [podrobný výklad je zde](verze-mobilu.md).

Doplněné kontrolované hranice:

- shouldShow dovolí tutéž verzi přesně při odstupu 24 h; budoucí timestamp ji blokuje. Extrémní ms mimo rozsah DateTime vyhodí chybu, kterou _decide zachytí a proužek skryje.
- _remember ignoruje false z prefs setterů. Proužek se přesto schová, ale při dalším vyhodnocení se může ihned vrátit, protože čas nebyl uložen.
- Při příchodu jiné nabídky _onOfferChanged nevyčistí starou _visible před await prefs. Starý proužek může krátce zůstat, až nové rozhodnutí jej nahradí.
- _decide po dokončení vyřadí zaniklý stav i hodnotově jinou globální nabídku. Změnu na null skryje ihned.
- Download nejprve schová a uloží odklad, pak otevře URL. Chyba otevření nezruší odklad; null URL se neotevře, ale přímé zavolání metody také uloží zavření.
- ForceUpdatePage ani NewerVersionTile._open samy nefiltrují scheme; první bere syrový text AppUpdateInfo, běžná nabídka řádku prošla filtrem brány. Výjimky launcheru i jeho false zůstanou bez uživatelského potvrzení.

## Provedené ověření

Původní přezkum pěti modulů měl 78 významových karet. Jeho 59/59 kontrol vykonalo vybrané původní metody s náhradami State, DI, repository, settings, prefs, ověření zařízení a launcheru.10 s / 15 s / 500 ms požadované timery byly evidovány a provedeny ihned. Nejde o měření skutečného času ani Flutter render. Výřezy a SHA jsou uložené v pracovní provenienci; symbolové karty zůstávají konzervativně označené source-only s odkazem na konkrétní vykonané části. Současná dočasná obnova má samostatné statické čtení osmi úplných helper/method/callback jednotek a pouze vykreslovací větve 801–841; žádná z těchto změn není nově vykonaným Flutter, biometrickým nebo alarmovým průchodem.

Skutečný telefon, systémová biometrie, heslo uživatele, HTTP, úložiště credentials, synchronizace, prohlížeč a instalace nebyly použity. [Stav vydání](../zmeny/vydani.md) odděluje toto ověření od sestavení a nasazení.

Aktualizace 17.10.2026 nahradila reference LoginPage současnými 43 kartami včetně relogin a doplnila 97 izolovaných kontrol vybraných UI a routových metod. Dřívější nezměněné významy byly přeneseny až po shodě otisku původní revize a tokenů metody. [Současné návaznosti](platnost-prihlaseni-mobil.md) zahrnují i 31 kontrol auth řetězce; Flutter render a telefon tím nejsou ověřeny.
