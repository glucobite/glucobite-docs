# Nastavení oznámení: skutečné zápisy, plánování a stav povolení

Stránka `/notifications` má patnáct přepínačů, devět číselných sliderů, dvě volby času a vlastní komponentu systémového povolení. Každý ovladač má konkrétní zapisovací cestu. Změna jeho vzhledu není automaticky uložený serverový práh, nasazený alarm nebo skutečně doručené oznámení.

[115 individuálních definic](../reference/mobile/nastaveni-oznameni.md) · [Původní místní nastavení a postMeal pending](mistni-nastaveni.md) · [Obnova a vědomé změny](obnova-nastaveni.md) · [Dávková připomínka](denni-pripominka-stav.md) · [Ostatní připomínky](pripominky-zivotni-cyklus.md) · [Pizza plán a text](pizza-pripominky.md) · [Historie UI](historie-oznameni-ui.md)

## Stav ověření

Vlastník oblasti: mobil a místní nastavení. Celá obrazovka a všech 115 individuálních významů prošlo zdrojovým přezkumem a jeho nezávislou kontrolou 24.10.2026. Osmdesát callbacků má vlastní stálou roli. Existující závislosti a jejich dřívější důkazy zůstávají zachované.

Jde o zdrojový rozbor,bez spuštění aplikace,Flutter testu,permission requestu,diagnostiky,prefs,secure storage,DB,HTTP nebo notifikace. Nový [uživatelský návod](../uzivatel/nastaveni-oznameni.md) byl samostatně nezávisle přezkoumán proti všem ovladačům a českým textům. Průchod na telefonu a klinické schválení číselných hodnot tím nevznikly.

## Dva nezávislé zdroje stavu a lazy provider

`NotificationsPage.build` předává do BlocProvider create callback `SettingsCubit(...)..loadSettings()`, ale vlastní `lazy` nenastaví. Lokální flutter_bloc 8.1.6 má default **lazy=true** a create použije až při vyžádání poskytované instance. Samotná cascade je uvnitř callbacku; z vrácení widgetu se proto nesmí odvodit bezpodmínečně spuštěný loadSettings. V celém vlastním souboru není BlocBuilder, BlocListener ani `read<SettingsCubit>`. Přečtené vložené StatusBanner a DataSourcesLinkTile také cubit nečtou: banner používá GetIt/prefs a tile pouze navigaci. Vlastní stránka má lokální načítání nezávislé na poskytovaném cubitu.

Viditelné hodnoty pocházejí z `_NotificationsViewState` a jeho vlastního `_loadAll`. Provider callback by při skutečném vyžádání sestavil pět DI závislostí a bez await zahájil loadSettings; nepřevádí ale jeho state do lokálních fields této stránky. Stav obnovy v samostatném banneru je zase jiný údaj než aktuální stav konkrétního slideru. Ani stisk banneru Retry nepředstavuje zdejší opakované `_loadAll` všech lokálních hodnot.

## Etapy načtení a počáteční hodnoty

View ihned kreslí deklarované defaulty; nemá loading/error/busy model. `initState` spustí `_loadAll` bez čekání. První prefs singleton se v této metodě nerealoaduje. Při mounted se do jednoho setState načtou alarmové a rizikové přepínače, prahy, BP a dávkové volby. Potom loader samostatně načte pera, secure zapnutí kontroly po jídle a secure upozornění při korekci. Pera mají vlastní catch, tyto dva bool gettery nejsou obalené společným catch loaderu.

PostMeal práh je poslední etapa: getInstance, `flushPendingPostMealThreshold` přes profilový PUT, catchovaný GET profilu, převod `post_meal_threshold as num?`, `resolvePostMealThreshold`, závěrečný mounted setState. Resolve má již vlastní pravidlo `CALC-POSTMEAL-PENDING-RESOLUTION`: existující pending lokální hodnota má přednost, potom server, cache a default 10. Resolve samo nepersistuje serverovou hodnotu do cache. HTTP chyba i špatný typ čísla uvnitř GET try mohou ponechat serverValue null.

| Skupina | Počáteční/čtecí default |
|---|---|
| Nízká / vysoká glykémie | enabled true; 3.9 / 10.0 mmol/L |
| Stoupání / klesání | enabled true; 6.5 / 4.5 mmol/L z PrefKeys |
| Rychlý vzestup / rychlý sestup | enabled true; obě 0.2 mmol/L/min |
| Ztráta signálu | enabled true; 15 minut |
| Riziko / noční vzorec / pizza / predikce | true |
| Tlak | false; 14 dní; 08:00 |
| Denní dávková připomínka | false; 08:00; 10 U; long; bez pera; auto |
| Kontrola po jídle / korekční text | true; secure getter má vlastní default |
| PostMeal práh | field 10.0; potom pending/server/cache/default pravidlo |

Nejde o osobní nebo odborně schválené nastavení konkrétního člověka. Chybějící/selhaná hodnota, výchozí field a skutečně potvrzená volba mají odlišný význam. Loader nemá request ID, lock nebo generaci účtu. Uživatel může během čekání změnit ovladač a pozdní setState jeho volbu přepsat. Mounted guard chrání jen konkrétní commit, nezastaví následující I/O po odpojení. Stránka nemá vlastní obnovu všech hodnot na resumed; permission tile má nezávislý observer.

## Přepínače a rozdílné zápisy

Všech patnáct handlerů nejprve mění lokální bool. Není společné Uložit tlačítko nebo rollback. Synchronní první alarmové callbacky Future setteru/helperu vůbec neawaitují. Async callbacky sice uvnitř čekají, ale `_AlarmTile` předá jejich funkci jako SwitchListTile onChanged a nemá vlastní čekání, busy indikátor nebo chybový dialog.

| Ovladač | Přesná zapisovací větev | Další účinek |
|---|---|---|
| Low/high enabled | UserSettingsService secure bool → kanonický prefs mirror | Future zde nečekaná;bez místního markUserSet |
| Rising/falling/rapid-rise/rapid-fall/signal-loss enabled | `_saveBool` → prefs → markUserSet | Zápisy bez await v handleru;signal-loss nemaže/nezapisuje legacy kopii |
| Hypo riziko / noční vzorec / predikce | Přímý prefs bool | Await uvnitř async handleru;bez markUserSet helperu |
| Pizza | Přímý prefs bool | Při false cancel existujícího plánu a podmíněný SnackBar;true jen uloží |
| Upozornění při korekci | UserSettingsService ValueNotifier → secure bool | Text v aplikaci,nikoli OS notifikace nebo alarm |
| Kontrola po jídle | Secure bool | Zde bez přímého rušení fronty/plánu nebo posílání thresholdu |
| Tlak | Prefs enabled → nový BpReminderService.checkAndReschedule | Pokus o změnu BP plánu |
| Denní dávková připomínka | Prefs enabled → GetIt service.checkAndReschedule | Podle služby cancel/disarm při false nebo přenasazení série při true |

Komentář `_saveBool` říká, že každý zápis z této obrazovky je vědomá volba. Skutečný kód volá markUserSet pouze ve třech helper metodách `_saveBool`, `_saveDouble`, `_saveInt`. Přímé rizikové zápisy ani šest secure→prefs low/high/rising/falling setterů tuto větev v přečtených tělech nevolají. MarkUserSet zapíše čas lokální změny a odstraní daný klíč ze seeded listu; automatický serverový push tím sám neprovede. Zápis hodnoty a následné označení nejsou transakce a bool výsledku prefs setteru se zde nevyhodnocuje.

Vypnutí pizzy ukládá false ještě před await zrušení. Zpráva se ukáže jen pro nenull výsledek helperu a stále mounted context; text používá DateTime.now až po čekání. Zapnutí nový plán samo nesestaví. Zrušení nebo vznik záznamu o plánu není nové ověření skutečného doručení na zařízení.

## Číselné ovladače: rozsah, krok, zobrazení a uložení

Rozsahy jsou vlastní UI pravidla. Následující tabulka není výběr klinického cíle nebo doporučené dávky. Sedm prvních ovladačů používá `_ThresholdSlider`; postMeal a dávka mají přímý Slider.

| Ovladač | Rozsah a dílky | Adaptace při změně | Kdy zapisuje |
|---|---|---|---|
| Low | 2.0..5.0 mmol/L;30 | v beze změny | každý onChanged,secure→prefs Future bez await |
| High | 7.0..15.0 mmol/L;80 | v beze změny | každý onChanged,secure→prefs Future bez await |
| Rising | 4.0..12.0 mmol/L;16 | fixed1→double | každý onChanged,secure→prefs Future bez await |
| Falling | 2.5..6.0 mmol/L;35 | fixed1→double | každý onChanged,secure→prefs Future bez await |
| Rapid rise | 0.1..0.5 mmol/L/min;8 | fixed2→double | každý onChanged,_saveDouble bez await |
| Rapid fall | 0.02..0.2 mmol/L/min;9 | fixed2→double | každý onChanged,_saveDouble bez await |
| Signal loss | 5..60 min;11 | v.round() | každý onChanged,_saveInt bez await |
| PostMeal | 5.0..15.0 mmol/L;20 | raw val do náhledu | až onChangeEnd,pending před PUT |
| Dávkové jednotky | 1..60 U;59 | roundToDouble | až onChangeEnd,prefs a reschedule |

Wrapper clampuje jen Slider.value do min/max. Popisek a pravý text počítá z původního field: pro suffix přesně min zaokrouhlený integer,pro každý jiný suffix vždy **jedno desetinné místo**. Rate callback přitom může zapisovat dvě desetinná. Například zdrojová hodnota 0.02 se v tomto formátu může ukázat jako 0.0,aniž se tím persistovaná hodnota změní. Clamp thumb tedy není sanitace field,cache ani textu. Stránka zde nepřevádí prahy na mg/dL.

PostMeal používá raw Slider value bez stejného clampu. Dávkový Slider thumb clampuje 1..60,ale jeho text pořád vychází z raw field zaokrouhleného na celé jednotky. Loader neprovádí vlastní konečnostní/range validaci přečtených čísel. Z toho se neodvozuje nový vykonaný pád nebo účinek alarmu; dokumentuje se rozdíl kontraktů.

PostMeal tažení mění pouze field. OnChangeEnd uloží hodnotu a pending flag,pak zavolá profilový PUT. Při neúspěšném PUT helper vrátí false a UI může ukázat lokalizované Uloženo v telefonu,server nepotvrdil. Helper ale nemá catch kolem všech prefs operací,proto tato věta není univerzální durable storage receipt. Po ACK helper odstraní pending jen pokud se mezitím hodnota nezměnila. Tento existující mechanismus se nepočítá jako nový algoritmus stránky.

## Tlak, denní dávka a volby v čase

BP interval je Set\<int> s možnostmi 7,14,30 dní. Handler používá v.first bez empty guardu,setState,prefs a checkAndReschedule nového service. BP picker začne znovu přečtenými prefs hour/minute s default 08:00. Po prvním await prefs před otevřením kontroluje mounted;po pickeru,zápisech a scheduleru před závěrečným setState už nový mounted guard nemá.

Dávkový picker začne z lokálních UI clock fields. Po nenull výsledku zapíše hour a minute odděleně,přepočte plán a nastaví UI také bez závěrečného mounted guardu. Žádná z těchto dvou cest nezamyká druhý časový dialog nebo souběžný load. Dva klíče hodin/minut nejsou jeden atomický zápis. Zobrazení času je ruční HH:mm,padding nulou,bez data/zóny nebo locale formátu.

N7 typ má rapid/long a po uložení volá checkAndReschedule. Jednotky ukládají po uvolnění a také volají service. Naproti tomu volba pera a auto/nfc režimu **jen zapisují prefs a zde reschedule nevolají**. Existující contentFingerprint služby přitom obsahuje jednotky,typ,pero,režim,účet a jazyk;změnu otisku převezme až jiné skutečné volání checkAndReschedule. Není to okamžité provedení NFC nebo DB vložení.

Dropdown nabízí všechna načtená pera bez filtru podle zvoleného insulinType. Položky zachovají pořadí seznamu a jméno zobrazují s ellipsis. InitialValue je zvolené ID jen pokud se najde v list.any;jinak null. Tato vizuální initialValue větev ale stale field/prefs klíč sama neodstraní. Null uživatelská volba klíč smaže,nenull jej nastaví. Duplicitní ID nebo existenci pera při zápisu callback znovu nevaliduje.

Pod volbou auto/nfc už UI tlačítko Uložit dávku nepopisuje a současný `InsulinDoseReminderService.buildSpec` akční tlačítka nemá. Živé klepnutí přes NotificationCenter má zvláštní route cíl a režim nfc;auto vede do zápisu dávky,nic tím automaticky nepodá ani neuloží. Starší nastavení se tedy musí dokumentovat odděleně od skutečného současného toku. Původní cleanup starých action flags má vlastní kartu.

## Diagnostika je aktivní operace

Tlačítko Diagnostika upozornění je dostupné v zapnuté dávkové sekci. Jeho handler awaituje `runNotificationDiagnostics()`,zkontroluje context.mounted a otevře posuvný modal s výsledkem a lokalizovanou nápovědou. Nemá vlastní busy guard,catch nebo blokaci opakovaných stisků.

Přečtené tělo helperu má skutečné možné efekty: na Androidu žádá notification permission i exact alarms permission,čte stav a pending alarmy,zobrazí okamžitou testovou notifikaci přes plugin a naplánuje další test přímým zonedSchedule na now+60 sekund. Nepoužívá zde stejnou gateway cestu jako běžné exact alarm nasazení. V tomto dokumentačním běhu se **nic z toho neprovedlo**. Helper vrací text včetně případné CHYBA;z dokončení metody nebo textu o odeslání nelze potvrdit,že uživatel cokoliv viděl.

Dialog Zavřít pouze popne modal,nevolá cancel právě naplánovaného testu. Nápověda v ARB spojuje některá pozorování s OEM uspáváním;je zachycena jako aktuální UI text,nikoli nově prokázaná příčina konkrétního zařízení.

## Systémové povolení a jeho vlastní životní cyklus

Permission tile není globální alarmový přepínač. V produkci bez seamů čte Permission.notification.status,případně requestuje permission nebo volá openAppSettings. Vstřikované testovací callbacky mohou dodat vlastní výsledky;samotná instance widgetu není OS atestace.

| Načtený PermissionStatus | UI kategorie | Akce |
|---|---|---|
| ještě nenačteno | Checking | pouze informativní řádek |
| granted nebo limited | granted | bez tlačítka |
| denied | deniedCanAsk | Povolit → request a nové čtení |
| permanentlyDenied nebo restricted | deniedGoToSettings | systémové nastavení |
| null nebo provisional | unknown | systémové nastavení |

Provisional není v mapperu explicitně obsloužen a lokální platform_interface 4.3.0 má jednotlivé gettery jako porovnání různých enum hodnot. Proto padá do unknown. Limited se naopak výslovně mapuje do stejného granted řádku s textem Povoleno systémem. To neprokazuje stav všech kanálů,Nerušit,přesných alarmů nebo účinnost doručení. Z této kategorie se neodvozuje klinická bezpečnost.

Tile se při init zaregistruje jako WidgetsBindingObserver a spustí refresh,při resumed jej opakuje,při dispose observer odhlásí. `_refresh` vybere reader nebo plugin,catch převede na null,pak mounted setState status/loaded. Checking se používá před prvním dokončením;další refresh loaded na false neresetuje a původní řádek zůstává do odpovědi. Nemá pořadový guard:pozdní starší dotaz může přepsat novější.

Request výsledek se přímo nepoužije. Po request i po jeho zachycené chybě přijde nový refresh. Otevření nastavení ignoruje bool výsledku a samo refresh nevolá;obnova čeká na lifecycle resumed. Dispose neruší běžící Future. Mounted guard chrání závěrečný UI commit,nikoli všechny budoucí plugin dotazy. Tlačítka během čekání nemají společný busy stav.

## Aktuální texty a jejich meze

Zachyceno je přesně 39 použitých lokalizačních klíčů ve třech jazycích,tedy 117 ARB hodnot. Část ostatních textů (například volby denní připomínky dávky) zůstává natvrdo česky. Zdrojové výřezy zachovávají i Unicode escape zápisy. Přepnutí jazyka samo nepřekládá všechny tyto řádky.

Texty o rizikovém skóre 70/100,noční historii 14 dní či predikci 30 minut jsou popisné UI tvrzení s vlastními původními evaluátory. Renderer je nepočítá a tato stránka neprokazuje úplnou způsobilost,freshness nebo klinickou validaci. Věta „Doporučení: konzervativní 7,5 | standardní 10,0“ je vlastní aktuální text aplikace,nikoli odborné doporučení této dokumentace. Numerické a souběhové brány skutečných služeb mají své stávající autority.

<a id="calc-ui-notifications-sliders"></a>
### Hodnota,zaokrouhlení a popisek posuvníků

**ID `CALC-UI-NOTIFICATIONS-SLIDERS`.** Vstupy a jednotky: Prahy v mmol/l,rychlosti v mmol/l/min,ztráta signálu v minutách a obsah připomínky v U;raw field,min/max,divisions a konkrétní handler.

Předpis:`wrapper thumb=clamp(raw,min,max);label=min suffix?round(raw):fixed1(raw);rapid callbacks save fixed2;postMeal/dose commit only onChangeEnd`. Jednotlivé větve a omezení úložiště/lifecycle jsou rozvedené výše.

Příklady: Uložená rychlost 0.02 se může zobrazit 0.0. Thumb clamp sám nemění raw text/cache. Tažení postMeal je náhled,uložení začne při uvolnění. Jde o zdrojové odvození,bez nového vykonaného případu.

Meze: Pravidlo upravuje meze ovladačů a jejich zobrazení. Nevolí klinický cíl a nedokládá skutečné úložiště,plugin nebo telefon. Klinická nebo nativní účinnost se netvrdí.

<a id="calc-ui-notifications-permission"></a>
### Mapování systémového povolení do řádku

**ID `CALC-UI-NOTIFICATIONS-PERMISSION`.** Vstupy a jednotky: PermissionStatus nebo null,příznak prvního načtení a stav widgetu. Jednotka není numerická.

Předpis:`before first load→checking;granted|limited→granted;denied→ask;permanentlyDenied|restricted→settings;null|provisional→unknown`. Jednotlivé větve a omezení úložiště/lifecycle jsou rozvedené výše.

Příklady: Před prvním výsledkem je checking,null po chybě je unknown. Limited má stejný řádek jako granted. Provisional není explicitně granted a skončí unknown. Jde o zdrojové odvození,bez nového vykonaného případu.

Meze: Kategorie rozhraní nepotvrzuje doručení,režim Nerušit,kanál,přesné budíky ani klinický stav. Pořadí vracejících se dotazů na povolení není chráněno. Klinická nebo nativní účinnost se netvrdí.
