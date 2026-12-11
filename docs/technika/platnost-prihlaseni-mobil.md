# Platnost přihlášení a upozornění v telefonu

[Technická příručka](README.md) · [Celý přihlašovací tok](prihlaseni-mobilu.md) · [Serverová platnost](platnost-prihlaseni-server.md) · [Reference mobilního jádra](../reference/mobile/platnost-prihlaseni.md) · [Návod pro uživatele](../uzivatel/prihlaseni-platnost.md)

Vlastník: správci mobilu, autentizace a pozadí. Platnost: [centrální evidence vydání](../zmeny/vydani.md). Kontrola 17. října 2026: 162 izolovaných kontrol původních tříd PlatnostPrihlaseni, VynuceneOdhlaseni, AuthApi a AuthStorage a čtyř metod obnovy na pozadí. Jde o Dart se syntetickými úložišti a službami; žádná skutečná notifikace, telefon, relace ani síť se nepoužily. Zapojení obrazovek je v této kapitole doloženo čtením kódu, nikoli vykreslením Flutteru.

## Co si mobil pamatuje

Datum `refresh_expires_at` pochází z odpovědi serveru na přihlášení nebo obnovu. Označuje konec obnovovací relace, nikoli konec krátkého access JWT. `PlatnostPrihlaseni` je ukládá jako UTC ISO text do netajného klíče `server_prihlaseni_vyprsi_at` v SharedPreferences. V tomto klíči není token. Tajemství pro obnovu leží v cookie jaru a jeho zrcadlo pro pozadí v bezpečném úložišti.

| Odpověď | Nové přihlášení heslem | Obnova stávající relace |
|---|---|---|
| Čitelné datum | Uloží datum a zvýší lokální notifier změny. | Stejný postup. |
| Pole chybí, je null, prázdné či neparsovatelné | Smaže předchozí datum a zvýší notifier. | Ponechá dosavadní datum, bez notifieru. |
| Získání prefs či zápis vyhodí výjimku | Chybu zaloguje a pokračuje bez potvrzení zápisu. | Totéž; přihlášení nesmí selhat jen kvůli diagnostickému datu. |

Parser přijímá mapu s řetězcem a používá `DateTime.tryParse(...).toUtc()`. Nejde o striktní kontrolu kalendářního data: Dart například normalizuje 32. říjen na 1. listopad. Datum bez pásma se vyhodnotí podle parseru jako místní čas a pak převede do UTC. Serverový writer proto zůstává důležitou součástí kontraktu.

Zápisy čekají na dokončení Future, ale nekontrolují vrácený bool SharedPreferences. Změnový signál tedy není potvrzením trvalého uložení. Notifier žije pouze v zapisujícím izolátu; zápis pozadí nevyvolá přímo listener popředí. Čtení `vyprsi(prefs)` vrací null při neparsovatelném textu, ale chybu typu nebo samotného úložiště samo nechytá. Obrazovka ji zachytí a zobrazování varování vynechá.

## Kdy se ukáže žlutý pruh

Pruh je vložen v kombinované CGM kartě Přehledu. Ukáže se jen při známém datu a rozdílu **přísně menším než 14 dní**. Přesně 14 dní se nezobrazí. Nulový nebo záporný rozdíl se tímto pravidlem také zobrazí; žlutá barva sama nedokazuje, že serverová relace dosud platí. Mobil zde neprovádí ověření serveru.

Počet dní se počítá jako `ceil(celé zbývající minuty / 1440)`; nekladný rozdíl vrací nulu. Nejprve se tedy zahodí sekundy a teprve potom se zaokrouhluje nahoru. Zbývajících 59 sekund dává 0, jeden den a 59 sekund dává 1, třináct dní a téměř celý další den může zobrazit 14. Text pro nulu používá variantu „dnes“ také u již minulého data.

Widget načítá prefs po vzniku, po lokálním signálu změny, při návratu aplikace do popředí a po návratu z přihlášení. Před čtením zavolá `reload()`. Nemá vlastní periodický časovač: samotné překročení hranice při trvale otevřené obrazovce nemusí okamžitě vyvolat nové sestavení. Načítání chybu převádí na neznámé datum a stav mění jen při mounted a jiném výsledku.

Tlačítko otevře `/relogin`. Tuto cestu router připouští při přihlášeném i nepřihlášeném stavu. LoginPage v tomto režimu rovnou nabídne formulář a dostupnost biometrie; automatická obnova ani automatický biometrický dialog při vstupu neběží. Po úspěchu se vrátí na předchozí stránku, pokud je kam, jinak na Přehled. Červené hlášky o chybějícím či nečitelném serverovém přihlášení vedou na stejnou cestu; ostatní varování o senzoru dál vedou na senzor.

## Obnova v popředí, pokud chybí cookie

`AuthApi` používá vlastní Dio sdílející cookie jar s hlavním klientem. Při sestavení závislostí dostává také tentýž jar a callback `AuthStorage.getBackgroundRefreshToken`.

Před refresh načte cookies pro přesnou adresu obnovy. Existuje-li neprázdná cookie s názvem přesně `refresh_token`, zrcadlo vůbec nečte a nedoplňuje vlastní hlavičku. Pokud cookie chybí, zkusí zrcadlo v trezoru. Přijme pouze řetězec odpovídající `[A-Za-z0-9._~+/=-]` o délce 1–1024; mezery, středníky, čárky, uvozovky a řídicí znaky neprojdou. Přijatou hodnotu pošle v explicitní hlavičce `cookie: refresh_token=…`.

Chybějící zapojení závislostí, chyba čtení jaru nebo trezoru, null a nevyhovující hodnota znamenají návrat na obvyklou obnovu bez doplněné hlavičky. Tato větev sama nic nemaže. Platnost zrcadla nakonec rozhodne server, nikoli přítomnost textu v telefonu. Odpověď serveru může jar znovu doplnit pomocí Set-Cookie; izolovaná kontrola neprováděla skutečný CookieManager ani zápis souboru jaru.

Login i refresh vyžadují mapovou odpověď a string `access_token`. Chybějící nebo špatný token způsobí chybu před uložením data platnosti. Samotný AuthApi přístupový token do trezoru neukládá; to následuje v repository. Datum naproti tomu ukládá už API klient před návratem. Při změně známého účtu následující osobní úklid smaže i toto právě přijaté datum; úspěšný pozdější refresh je může doplnit. Při doběhnutí staré automatické obnovy po novém loginu zase datum ze staré odpovědi přepíše nový údaj ještě před kontrolou generace. Repository starý access token správně odmítne, ale datum už nezvrátí. Obě posloupnosti byly vykonány v izolovaném původním auth řetězci s přesným prefs blokem úklidu; nejde o jednu transakci.

## Obnova v pozadí a hlášení odmítnutí

Pozadí čte zrcadlo bezpečného úložiště, odešle je jako cookie a čeká nejvýše 15 sekund. Sběrač nesdílí cookie jar popředí. Bez zrcadla nebo při neúspěchu vrací null. Úspěšná HTTP 200 musí obsahovat neprázdný access token; potom jej nejdřív uloží do trezoru a teprve následně ukládá datum platnosti a uklízí hlášení odmítnutí.

HTTP 401 nebo 403 na samotném refresh zvýší `bg_obnova_odmitnuta_pocet`. Jiné kódy, síťová chyba, nečitelné úložiště či vadná odpověď čítač nezvyšují, ale ani jej nenulují. Přesný význam proto je **dvě odmítnutí od poslední úspěšně uložené obnovy či úklidu přihlášení**. Mohou mezi nimi být jiné neúspěšné pokusy. Syntetická posloupnost 401 → 500 → 429 → 403 vyvolala oznámení.

Při počtu alespoň 2 metoda dále ověří, zda už existuje příznak hlášení z pozadí nebo vynuceného odhlášení z popředí. Pokud ano, další oznámení nepřidá. Jinak nejdřív uloží epochový čas `vynucene_odhlaseni_na_pozadi_at`, sestaví payload s `kind=prihlaseni`, požádá o zobrazení a až poté o uložení historie.

Oznámení používá ID 44, vlastní kanál `ucet_odhlasen` a důležitost high. Text vybízí k přihlášení a upozorňuje na nefungující alarmy na pozadí. Není to kanál hypoglykemického alarmu. Tento hlásič sám nemaže tokeny ani nezastavuje služby; hlásí neúspěch obnovy. Skutečný stav sběrného cyklu vyplývá z navazujícího kódu, ne z úspěchu zobrazení hlášky.

## Příznak, zobrazení a historie nejsou totéž

| Selhání | Co zůstane |
|---|---|
| Uložení čítače vyhodí výjimku | Metoda vrátí false a k oznámení nedojde. |
| Zobrazení selže po uloženém příznaku | Vrátí false, příznak zůstane; další odmítnutí už zobrazení neopakuje. |
| Zobrazení uspěje, historie selže | Vrátí false, ačkoli gateway již dostala úspěšný požadavek show. |
| Obnova uspěje | Smaže čítač a příznak pozadí; oznámení ruší jen pokud popředí nehlásí stejné odhlášení. |
| Ruční přihlášení uspěje | `vyreseno` zkusí odstranit oba příznaky i čítač a v odděleném bloku ruší ID 44. |

Bool vrácený metodou odmítnutí není spolehlivým potvrzením doručení člověku. Potlačení opakování je založené na uloženém příznaku, nikoli na potvrzeném doručení. Sekvence práce s prefs není atomická; dva izoláty či částečné chyby nemusí mít chování jedné databázové transakce.

`vyreseno` maže tři klíče uvnitř jediného try. Selže-li první remove, další klíče se už v tomto bloku nemažou; pokus o zrušení notifikace se přesto provede. Také úspěšná obnova maže své klíče postupně a chyba může zanechat částečný stav. Příznak se proto nevykládá jako nezpochybnitelný důkaz současného stavu serveru.

Klepnutí na oznámení přes NotificationCenter míří do přihlášení. MainScaffold před otevřením znovu načte prefs a kontroluje, zda stále existuje některý z obou příznaků a zda je obrazovka mounted. Opožděné klepnutí po úspěšném přihlášení tak nemá znovu otevřít formulář. Nejde o nové ověření relace u serveru.

## Odhlášení a meze úklidu

`AuthStorage.clearAll` postupně maže access, čas jeho posledního zápisu a zrcadlo refresh v trezoru. Potom v zachyceném bloku smaže legacy plaintext zrcadla a datum platnosti v prefs. Chyba některého prvního secure delete může tento další úklid přeskočit; nejde o plošné mazání celého trezoru. Nový getter zrcadla naopak při chybě jen vrací null a nic neodstraňuje.

Přepnutí účtu má datum a oba nové příznaky v osobním seznamu AccountSwitchCleanup; životní cyklus této služby a pořadí reconciliace jsou samostatně popsány v [přihlašovacím toku](prihlaseni-mobilu.md) a [úklidu účtu](uklid-uctu.md). Zhasnutí červené hlášky po loginu je diagnostický úklid. Neprokazuje ještě přijetí nové glykémie, dokončení synchronizace ani skutečný běh alarmů.

## Formulář, navigace a rozsah ověření návazností

Route `/relogin` má `LoginPage(znovuPrihlaseni: true)`. Při vzniku nastaví dokončený úvodní pokus a zjistí dostupnost biometrického tlačítka; formulář se otevře bez automatického refresh a bez automatického systémového dialogu. Úspěšný ruční i biometrický login používají `_poPrihlaseni`: při možnosti návratu pop, jinak `/dashboard`. Obyčejné `/login` zachovává automatický pokus i pojmenovaný přechod na Přehled. Zápis credentials po ručním loginu může selhat ještě před synchronizací a touto navigací, přestože repository již přihlášení dokončila.

Router před výjimkou pro relogin stále čeká na `isAuthenticated`. Chyba tohoto čtení se proto může propustit i při přímém otevření `/relogin`; výjimka z průvodce není výjimkou z počátečního čtení stavu. Původní callback byl vykonán s maticí přihlášení, dokončení průvodce a navštívených cest; celý GoRouter spuštěn nebyl.

Červené varování volí přihlášení přes přesnou shodu se dvěma texty v `cgmVarovaniCil`. Změna nebo doplnění textu může změnit cíl na senzor. Po návratu posílá kontrolní událost uloženému DashboardBloc pouze tehdy, pokud není uzavřený. NotificationCenter rozpozná JSON `kind=prihlaseni`; konečný handler před otevřením znovu čte příznak nevyřešeného přihlášení. Neznámý, poškozený či neobjektový payload tuto cílovou akci nevybere.

Po loginu `_clearBackendTokenUnavailable` odstraní čas a chybový kód, pouze pokud existuje časový klíč. Osiřelý kód bez času zůstane. Chyby této diagnostické očisty se potlačí; není to nové měření spojení.

Doplněno 97 kontrol původních vybraných metod UI/routeru a 31 kontrol auth řetězce. Všechny prošly; rozpracované první běhy se znovu nezapočítávají. State, context, prefs, úložiště, služby a platformní biometrie jsou výslovné nosiče. Sestavení widgetů bylo přečteno staticky: toto není render Flutteru, ověření systémového tlačítka Zpět ani doručení oznámení. [Formulářové karty](../reference/mobile/prihlaseni-obrazovka.md), [karty pruhu](../reference/mobile/prihlaseni-pruh.md), [karty návazností](../reference/mobile/prihlaseni-navaznosti.md).

[Konkrétní klíče a napojení závislostí](../vyvoj/napojeni-prihlaseni-a-nabidky.md) vysvětlují sdílený jar, čtení bezpečného zrcadla a úklid osobních preferencí.
