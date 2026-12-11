# Přihlášení ChatGPT: průchod, obnova a odhlášení

**Výpočtová identita:** `CALC-SIWC-REFRESH-TIME` — Rozhodnutí o obnovení access tokenu.

[Technická příručka](README.md) · [Profil a stavy](chatgpt-profil-a-stavy.md) · [Reference služby](../reference/mobile/chatgpt-prihlaseni.md) · [Nastavení](../uzivatel/nastaveni.md) · [Platnost vydání](../zmeny/vydani.md)

SiwcSluzba propojuje systémový prohlížeč, jednorázový návrat do telefonu, samostatného HTTP klienta a zabezpečený profil ChatGPT. Asistent katalogu si od ní žádá přístupový token a nastavení modelu. SiwcCubit převádí výsledky služby na stavy obrazovky Nastavení. Identita ChatGPT je samostatná vedle identity GlucoBite.

Tato kapitola popisuje dvě celé implementace služby a Cubitu, 56 symbolů. Kryptografický ověřovač, PKCE a místní HTTP posluchač mají vlastní odpovědnost; v uvedených 109 kontrolách byly výslovně nahrazeny. Výsledek tedy dokládá pořadí, payloady, chyby a souběh služby, nikoli funkčnost poskytovatele nebo kryptografickou bezpečnost celé integrace.

## Aktuální hranice integrace k 28. říjnu 2026

Current-source audit potvrdil 17 souborů pod `mobile/lib/core/ai`, vloženou sekci `ChatGptSekce` v `/settings` a místní otevření asistenta z `/meals-catalog`. Jediná samostatná AI route je `/meal-ai`; route `/chatgpt` v routeru není. `SiwcSluzba` i `AsistentKatalogu` jsou ručně registrované lazy singletony v `injection.dart`, nikoli automaticky generované položky v `injection.config.dart`.

Autorizační návrat nepoužívá Android callback intent-filter. Aplikace dočasně poslouchá na `127.0.0.1`, sestaví cestu `/auth/callback` a preferuje port 1455; skutečný bind může zvolit jiný port. Přihlášení, JWKS, seznam modelů i Responses API volá mobil vlastním HTTP klientem přímo u externí služby. V backendu GlucoBite nebyl v aktuálním stromu nalezen ChatGPT/OpenAI/SIWC router; backend přebírá až uživatelem potvrzenou položku katalogu se zdrojem `ai`.

Jde o staticky doložený kontrakt zdroje, ne o nový důkaz funkčního přihlášení, dostupnosti externích endpointů nebo kompatibility konkrétní instalace APK 1.38.0+52. Jeho sestavení je doložené, instalace zatím nikoli; podrobnosti obsahuje [evidence vydání](../zmeny/vydani.md). Dvacet přítomných testových souborů bylo pouze přečteno a nebylo spuštěno.

## Vlastnictví a hranice

V injection je služba registrována jako lazy singleton. Vlastní HTTP klient package:http, úložiště profilu, hodiny, způsob otevření prohlížeče a čekání, ověřovač ID tokenu, referenci na aktivní loopback, jednu sdílenou obnovu a frontu zápisů. Konstruktor nevolá síť ani nenačítá profil. Služba nemá vlastní metodu zavření HTTP klienta.

ChatGptSekce vytváří svůj Cubit, v initState zahájí načtení a při zániku zavře Cubit. Zavření Cubitu samo neodhlašuje účet ani neruší službu. AsistentKatalogu volá platnyAccessToken; důvody SIWC převádí na vlastní důvody nedostupnosti. Samostatná cesta přihlášení nepoužívá backendový ApiClient a nepřidává vlastní práci na pozadí.

~~~mermaid
sequenceDiagram
    participant U as Nastavení / Cubit
    participant S as SiwcSluzba
    participant T as Trezor telefonu
    participant P as Prohlížeč a loopback
    participant O as Externí autorizační služba
    U->>S: Přihlásit
    S->>T: Načíst profil, případně uložit host ID
    S->>P: Spustit posluchač, otevřít authorize URL
    P->>O: Přihlášení a rozhodnutí uživatele
    O-->>P: Callback s kódem a stavem
    P-->>S: Přijatý výsledek callbacku
    S->>T: Při první registraci uložit clientId
    S->>O: Výměna kódu a PKCE verifieru
    O-->>S: Tokenová odpověď
    S->>S: Ověřit ID token a shodu sub
    S->>T: Uložit kompletní profil
    S-->>U: Stav přihlášení a oprávnění asistenta
~~~

Šipka zpět z prohlížeče ještě není konec celé operace. Následuje síťová výměna, ověření a místní zápis, z nichž každý může selhat.

## První a opakované přihlášení

1. Služba požádá předchozí aktivní loopback o zrušení. Načte profil; nečitelný záznam zkusí odstranit.
2. Bez profilu vytvoří host ID ve tvaru urn:uuid a hned jej uloží. Neúspěch dalších kroků proto nemusí vytvořit novou identitu hosta.
3. Vytvoří nový přihlašovací pokus a spustí loopback před otevřením prohlížeče. Konkrétní generování náhody a kontrolu callbacku vlastní jejich moduly.
4. Sestaví authorize URL. Při první registraci použije dynamické client ID a název GlucoBite; při opakované vydané clientId, případně uložený ID token a e-mail jako nápovědu. Přidává resource, scopes, state, nonce, S256 challenge a redirect. Každou hodnotu kóduje samostatně; mezery mají podobu %20.
5. Upřednostní systémový režim inAppBrowserView, pokud dotaz na jeho podporu uspěje. Jinak použije externí aplikaci prohlížeče. Výjimka nebo false při otevření skončí důvodem prohlizecNejde.
6. Po přijatém callbacku při první registraci **uloží vydané clientId před výměnou kódu**. I odmítnutá výměna tak ponechá registraci pro další pokus.
7. Požadavek výměny posílá code, code_verifier, redirect_uri, client_id, resource a grant_type=authorization_code. Neobsahuje client secret. Jednotlivý požadavek má limit 30 sekund a tato cesta jej automaticky neopakuje.
8. Úspěšná odpověď musí mít access, refresh a ID token. Služba předá ID token ověřovači s očekávaným clientId a nonce.
9. Pokud už profil má sub a nový ověřený sub se liší, nepřepíše původní identitu. Jednou zkusí odvolat nově získaný refresh a vrátí jinyUcet.
10. Jinak uloží kompletní profil. Scopes z token endpointu mají přednost před scopes callbacku; pokud chybějí oba, seznam je prázdný a asistent není povolen. ExpiresAt počítá od času po odpovědi, přičtením expires_in. Chybějící earliest_refresh_at vymaže dřívější hodnotu; důvod předchozího odhlášení odstraní.

CopyWith ponechá původní nepovinný e-mail nebo plán, pokud nový argument je null. Nově ověřená identita proto nemusí vyprázdnit dřívější nepovinné metadata.

Finally odstraní pouze referenci na svůj loopback a nedokončený posluchač zruší. Odmítnutí kódu, chybějící ID nebo neplatný podpis nemají v tomto kroku obecné vzdálené odvolání všech případně získaných tokenů; výslovný pokus o odvolání je zde u jiného sub.

## Co znamená stav „přihlášeno“

Stav pro obrazovku se odvozuje z nenulové přítomnosti access a refresh tokenu. **Neprovádí kontrolu času ani obnovu.** Přihlášený zobrazovaný stav proto může obsahovat již vypršelý access token. Použitelnost se zkoumá až při požadavku asistenta.

Bez tokenů může stav stále ukazovat známý účet podle uloženého clientId. S tokeny rozhoduje o asistentPovolen přesná přítomnost scope chatgpt.tokens.use.direct. Plán ani e-mail samy přístup nepovolují. Tyto podmínky jsou popisem klienta GlucoBite, nikoli ověřením nabídky nebo smluvních podmínek externí služby.

## Obnova tokenu

Před poskytnutím tokenu asistentovi služba načte profil, ověří přítomnost tokenové dvojice a potřebný scope. Potom uplatní následující pořadí:

| Stav | Rozhodnutí |
|---|---|
| ExpiresAt chybí | Obnovit |
| ExpiresAt je nyní nebo v minulosti | Obnovit bez ohledu na earliestRefreshAt |
| Do vypršení zbývá nejméně 5 minut | Neobnovovat |
| Zbývá méně než 5 minut, earliestRefreshAt chybí nebo již nastal | Obnovit |
| Zbývá méně než 5 minut, earliestRefreshAt teprve nastane | Zatím použít současný token |
| Volající vynutil obnovu | Obnovit i před oběma časovými mezemi |

Například při zbývajících přesně 300 sekundách ještě obnova není potřebná. Při 299 sekundách a bez dalšího omezení potřebná je. Při již vypršelém tokenu ji neodloží ani budoucí earliestRefreshAt.

Souběžní volající sdílejí jednu Future obnovy. Uvnitř fronty se profil čte znovu, aby se nepoužil dříve zachycený refresh po odhlášení nebo rotaci. Nový vynucený požadavek, který se připojí k běžící obnově, dostane její výsledek; nespustí druhý refresh.

Obnovovací požadavek obsahuje refresh_token, client_id, resource a grant_type=refresh_token. Neposílá nový scope ani client secret. Nový access nahradí starý; chybějící refresh znamená ponechání původního. Chybějící scopes ponechají starý seznam, dodané jej nahradí. ID token z refresh odpovědi se v této cestě znovu neověřuje ani neukládá; zůstává dřívější nápověda.

**Mez oprávnění:** po úspěšné obnově se nový seznam scopes znovu nekontroluje. Pokud odpověď nově vynechá potřebné oprávnění a dodá jiný seznam, právě probíhající volání vrátí nový access token. Až další volání začne kontrolou nového profilu a skončí chybiOpravneni. Izolovaný test tuto posloupnost doložil; přijetí takového požadavku externím serverem z ní neplyne.

## Chyby výměny a obnovy

| Situace | Reakce |
|---|---|
| Výjimka/timeout HTTP výměny | sit/vymena |
| Výjimka/timeout obnovy | sit/obnova; současné tokeny zůstávají |
| Výměna vrátí 4xx bez přesného invalid_client | vymenaKoduOdmitnuta |
| Odpověď obsahuje přesný invalid_client | chybaKonfigurace; má přednost i před statusem 5xx |
| Odpověď 5xx bez předchozí výjimky | serverOpenAi |
| Obnova obsahuje přesný terminální kód | Uložit profil bez tokenů s relaceVyprsela, potom vyhodit chybu |
| Jiná nepřijatá odpověď obnovy | neocekavanaOdpoved |
| HTTP 200 s nečitelným JSON nebo chybějícím access | neocekavanaOdpoved s kódem parseru |

Terminální kódy jsou definované v [konstantách](chatgpt-profil-a-stavy.md). Výběr kódů z JSON je citlivý na velikost písmen. Například INVALID_GRANT není terminální shoda, přestože následné očištění textu pro zobrazení může vytvořit invalid_grant. Řetězce kódů se berou v pořadí error, error.code/type a kořenové code/error_code; duplicity se zachovávají.

Při terminální chybě může selhat místní zápis odhlášeného profilu. V takovém případě se šíří chyba úložiště a staré tokeny mohou zůstat; samotné rozhodnutí o terminální chybě není důkaz dokončeného odstranění.

## Parsování platnosti odpovědi

Tokenový parser přijímá neprázdné řetězce, ale netrimuje je. Kladné číselné expires_in převede na celé sekundy pomocí toInt; chybějící, nečíselná nebo nekladná hodnota znamená 3600 sekund. Hodnota 0,5 se tak změní na nulu a nevyvolá hodinový fallback. Token_type se zde neposuzuje.

Earliest_refresh_at je vlastní tolerantní parser: číslo nad 10¹¹ bere jako epochové milisekundy, nad 10⁹ jako epochové sekundy, ostatní číselné hodnoty vracejí null. Číselný text používá stejné pravidlo, ostatní text se zkusí jako ISO datum. Výsledek je UTC. Jde o implementační heuristiku, nikoli potvrzenou definici externího kontraktu. Neplatný formát vrací null, extrémní číselný rozsah může vyhodit nezachycený RangeError.

## Odhlášení a úplné zapomenutí

Odhlášení nejdřív zruší nedokončený callback a počká na existující refresh. Chybu čekané obnovy ignoruje, pak ve frontě načte aktuální profil. Bez profilu vrací potvrzený výsledek. S refresh tokenem a clientId zkusí vzdálené odvolání, potom uloží profil bez přístupové dvojice.

| Odpověď na odvolání | Reakce |
|---|---|
| HTTP 200 | Potvrzeno, konec |
| Jakýkoli jiný status pod 500, včetně 204 | Nepotvrzeno, bez opakování |
| 5xx nebo síťová výjimka | Až 3pokusy; prodlevy 2 a4 sekundy |
| Refresh chybí | Bez požadavku, potvrzeno |

Vzdálený neúspěch nebrání pokusu o místní odhlášení. **Místní write však může selhat**, takže nelze tvrdit, že se přístupové tokeny vždy odstraní. Zůstávající identitu při úspěšném běžném odhlášení popisuje [datový profil](chatgpt-profil-a-stavy.md).

Úplné zapomenutí nejdřív zkusí odhlášení. Jeho výjimku převede na nepotvrzený výsledek a přesto zkusí ve frontě delete celého klíče. Chyba tohoto delete už se šíří. Není to serverové odstranění účtu ChatGPT.

## Co fronta chrání a co ne

Fronta provádí jednotlivé zápisové akce postupně. Výsledek nebo chybu vrátí samostatnému volajícímu a po chybě pokračuje další akcí. Nastavení asistenta čte profil až uvnitř fronty, takže nepřepíše právě rotovaný refresh starou kopií. Odhlášení čeká na běžící refresh.

Celé přihlášení ale fronta neuzavírá. Po přijatém callbacku nelze přes zrusit zrušit již běžící výměnu kódu. **Doložená posloupnost:** výměna čeká na odpověď → úplné zapomenutí smaže profil → výměna úspěšně doběhne → přihlášení uloží dříve sestavený profil s tokeny. Reference na loopback sama není generační ochrana. Toto chování bylo reprodukováno s původním tělem služby a řízenou odpovědí v paměti; na skutečném telefonu reprodukce neproběhla.

Změna účtu GlucoBite maže profil přes samostatný [úklid účtu](uklid-uctu.md). Zdejší služba nemá parametr generace účtu; místní úklid nelze bez návazné kontroly považovat za důkaz ukončení všech již rozpracovaných operací.

## Cubit a obrazovka

Cubit začíná nepřihlášeným stavem. Nacist čeká na stav služby, po návratu kontroluje isClosed a předá výsledek. Chybu nepřekládá a nemá pořadové číslo načtení. Starší načtení proto může přepsat novější úspěšné přihlášení.

Prihlasit ve stavu Prihlasuje další pokus ignoruje. Jinak nejprve vyšle čekací stav, pak zavolá službu. SiwcChyba se promítne s důvodem a kódem, jiná výjimka jako neocekavanaOdpoved. Kontrola zavření chrání výsledek po await; počáteční emit je před try.

Zrusit pouze deleguje službě. Odhlasit a zapomenout uloží výsledek do posledniOdhlaseni; jakoukoli výjimku těchto operací převedou na odvolaniPotvrzeno=false. Potom znovu volají nacist, již mimo catch. False tedy může znamenat také selhání místního trezoru. V takovém případě může následné načtení znovu ukázat přihlášený stav. Nové přihlášení posledniOdhlaseni samo nemaže.

ChatGptSekce po odhlášení vybírá podle tohoto booleanu hlášku o dokončení nebo nepotvrzeném odvolání. Samotná hláška nepředstavuje zvláštní ověření, že místní profil skutečně přestal obsahovat tokeny.

## Stav ověření

109 kontrol použilo úplná původní těla služby a Cubitu spolu s původními datovými modely. Závislosti na HTTP, prohlížeči, UUID, PKCE, loopbacku, ověřovači ID, Flutter Cubitu a trezoru byly výslovné paměťové náhrady. Testy ověřují větve a payloady, nikoli chování těchto náhrad jako implementací skutečných závislostí.

Kontroly zahrnují časové hranice, sdílený refresh, řazení nastavení, zachování profilu při chybě, registraci před výměnou, jiný sub, výsledek odvolání, chyby místní persistence, pozdní přihlášení a staré načtení Cubitu. Generování PKCE, skutečný podpis JWT, ochrana místního HTTP callbacku, vykreslení Flutteru a provozní průchod mají samostatné ověření.

**Vlastník oblasti:** mobil / přihlášení asistenta. **Produktový stav:** implementováno; konkrétní sestavení a doložené nasazení viz evidence vydání. **Dokumentační stav:** celý řídicí modul významově popsán a izolovaně ověřen v uvedeném rozsahu; integrace na zařízení při tvorbě dokumentace nepřevzata.

Samostatné [ověření PKCE, callbacku a ID tokenu](chatgpt-overeni.md) doplnilo 41 karet a 81 kontrol. Podpisy ověřovala skutečná knihovna se syntetickými klíči; síť a posluchač zůstaly náhradami. Tím se nemění omezení zdejších 109 řídicích kontrol.

Na přihlášení navazují [data asistenta](asistent-data-a-odpoved.md) a [místní počítadlo](asistent-mistni-limit.md). Oprávnění účtu, místní kvóta a dostupnost modelu jsou oddělené podmínky.

Použití této služby v Nastavení, podmínky uvítání a význam hlášek rozebírá [kapitola obrazovek ChatGPT](chatgpt-obrazovky.md).
