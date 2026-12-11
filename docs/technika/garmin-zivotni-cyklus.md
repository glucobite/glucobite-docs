# Životní cyklus widgetu Garmin a obnova v popředí

[Ovládání widgetu](../uzivatel/garmin-otevreny-widget.md) · [Hlavní obrazovka a pravidla](garmin-otevreny-widget.md) · [Reference životního cyklu](../reference/garmin/zivotni-cyklus.md) · [Párování](../uzivatel/garmin-parovani.md) · [Platnost vydání](../zmeny/vydani.md)

Widget má několik různých životních cyklů. Malá karta v seznamu není plná obrazovka. Popředí má vlastní požadavky a krátký párovací ticker, zatímco background službu probouzí systémová událost. Zavření jedné view proto neznamená odpojení účtu nebo odstranění background registrace.

Tato kapitola pokrývá 41 deklarací čtyř souborů: GlucoBiteWidgetApp, GlucoBiteDelegate, GlucoBiteFetcher a GlucoBitePairPoll. Všechny nové karty mají zdrojový přezkum s vyváženou lexikální inventurou, ne nativní AST nebo vykonaný Monkey C. Čísla níže jsou pravidla kódu; skutečná přesnost časování, spotřeba a odezva konkrétního modelu zde měřené nebyly.

## Od spuštění k jednotlivým režimům

Manifest jmenuje entry GlucoBiteWidgetApp, typ widget a minApiLevel 5.0.0. AppBase inicializace sama nepáruje. OnStart nastaví dokončovací callback párování a zkusí udržet background registrace. Samotný párovací požadavek z tohoto těla neodchází. Konkrétní režim potom získá svůj objekt:

```mermaid
flowchart TD
    OS["Systém spouští widget"] --> A["App.initialize / onStart"]
    A --> R["Podmíněná registrace temporal a activity události"]
    A --> G["getGlanceView: malá karta"]
    A --> F["getInitialView: WidgetView + BehaviorDelegate"]
    A --> B["getServiceDelegate: Background"]
    F --> P["onShow: foreground párování / PairPoll"]
    F --> C["Fetcher: foreground current"]
    B --> T["onTemporalEvent: samostatný background cyklus"]
    P --> Q["Čekající účet: výslovné potvrzení uživatelem"]
    C --> S["Current.store: společná cache a dostupnost"]
```

GetInitialView předá delegátu stejnou view, kterou vrací systému. Číslo stránky, patičku a diagnostické stránky vlastní tato view. GetGlanceView vrací samostatnou kartu; její případná síťová cesta není totéž jako spuštění foreground párování. GetServiceDelegate nejprve zkusí registrace a potom vytvoří background delegáta, ne okamžitě provedený sběr.

OnStop nemá vlastní úklid. Foreground PairPoll se zastavuje při skrytí hlavní view nebo po změně párovacího stavu. Temporal registrace se tu záměrně nemaže. Žádný z těchto kroků sám nepotvrzuje, že server právě dostal nová data.

<a id="temporal"></a>
## Kdy se obnovuje registrace background služby

**CALC-GARMIN-TEMPORAL-REGISTRATION** je projektové pravidlo údržby registrace. Vstupy jsou přítomnost neprázdného tokenového řetězce nebo rozpracované párování, místní epochové sekundy a dvě diagnostické stopy. Výstupem je rozhodnutí zkusit registraci Duration 300 s, nebo ji ponechat. Nejde o léčebný výpočet ani ověření platnosti JWT.

Bez tokenu i párování helper nic nového neregistruje, ale dosavadní událost ani nemaže. Při práci nejprve vyhodnotí stopu:

| Kontrola | Rozhodnutí |
|---|---|
| Last_bg_run je Number. | Má přednost jako referenční čas. |
| Last_bg_run není Number. | Zkusit Number lastTimerRegister. |
| Ani jedna použitelná stopa. | Zkusit registraci. |
| Now je před referenčním časem. | Zkusit registraci; časový podklad je nejistý. |
| Now−reference je přísně nad 1800 s. | Zkusit registraci bez ohledu na další API odpověď. |
| Stopa je nejvýše 1800 s stará. | Pokračovat ke zjištění registrovaného intervalu. |

Teprve potom čte getTemporalEventRegisteredTime a převádí výsledek přes Current.secondsOf. Jen normalizovaná hodnota 300 vede na „neregistrovat“. Neznámý výsledek, jiná hodnota nebo zachycená chyba vede na nový pokus. Helper přímo nevyžaduje instanci Duration; rozhoduje přijatá číselná hodnota.

Například stopa přesně 1800 s stará ještě dovolí kontrolu API. Při 300 s výsledku se registrace ponechá; stáří 1801 s už žádá nový pokus. To jsou zdrojově odvozené ilustrace, nikoli vykonané nativní testy. Stopa last_bg_run vzniká na začátku onTemporalEvent, před dokončením sběru a přenosu. Její čerstvost proto neprokazuje úspěšně dokončený cyklus.

Garmin popisuje návrat jako registrovaný okamžik/interval nebo null a registrace nahrazuje dřívější temporal událost. API má vlastní minimální rozestup; aplikace tento návrat a chybu interpretuje podle výše uvedeného pravidla. Viz [Toybox.Background](https://developer.garmin.com/connect-iq/api-docs/Toybox/Background.html). Nejde o důkaz, že OS doručí každý 300 s interval přesně.

Po bezvýjimečném registračním volání následuje noteTimerRegistered. Tento zapisovací helper chybu storage pohltí, takže úspěch API a dostupnost diagnostické stopy mohou být rozdílné. První přímé čtení jwt_token v registračním obalu je naopak mimo jeho temporal catch. Celý start aplikace proto nelze označit za bezvýjimečný.

<a id="activity-stopa"></a>
## Registrace dokončení aktivity a četnost diagnostického zápisu

**CALC-GARMIN-ACTIVITY-REGISTRATION-STAMP** rozlišuje systémové volání a zápis stopy. RegisterForActivityCompletedEvent se zkusí při každém vstupu do této části; omezení 86400 s se týká až zápisu act_reg_ok, ne samotné registrace.

Po úspěšném API volání se čte Number předchozí stopy. Při now>=last a rozdílu<86400s se zápis vynechá. Přesná hranice 86400 s, budoucí stopa nebo nečíselný podklad vede k zápisu nynější epochy. Je to odstup 24 h, nikoli přepnutí kalendářního dne.

Catch odstraní act_reg_ok i při chybě čtení/zápisu stopy, nejen při chybě samotné registrace. Mazání v catch už nemá další ochranu. Chybějící stopa tedy není jednoznačnou diagnózou API události a kladná stopa není potvrzením příjmu konkrétní aktivity. [Background API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Background.html) popisuje účel této události, ne výsledky našeho konkrétního zařízení.

<a id="foreground-current"></a>
## Kdy ruční a automatická obnova skutečně zahájí požadavek

**CALC-GARMIN-FOREGROUND-REFRESH-GATE** je místní pravidlo jedné instance GlucoBiteFetcher. `_busy` vyjadřuje rozpracovaný požadavek, `_lastAttempt` čas posledního zahájeného pokusu v epochových sekundách. URL je konstanta klienta pro current; nejde o samostatné nastavitelné pole této obrazovky. Veřejný popis kontraktu je v [Garmin API](../api/operace/garmin_ciq.md).

Refresh v tomto pořadí odmítne:

1. Již nastavené busy.
2. Odstup od posledního pokusu menší než 10 s pro manual nebo 60 s pro automatiku při otevření. Přesná rovnost už touto kontrolou projde; záporný rozdíl po změně hodin také blokuje.
3. Chybějící, nečitelný nebo prázdný tokenový řetězec.
4. AwaitingRepair, tedy čekání na nové spárování po odmítnutém přístupu. Manual tuto podmínku neobchází.

Pak nastaví busy, čas pokusu a zachytí generaci párování. MakeWebRequest dostane GET, Bearer hlavičku, JSON a onResponse. Kladný návrat refresh znamená bezvýjimečné předání této API cestě, nikoli potvrzené stažení, správnost aktuálního účtu nebo čerstvé měření. Synchronní chyba vrátí false a uvolní busy, ale čas pokusu ponechá; další pokus tak stále podléhá rozestupu.

OnResponse nejprve uvolní busy. Odpověď s nevyhovující zachycenou generací neuloží; jen požádá o překreslení. Ostatní předá Current.store spolu s kódem, daty a nynější epochou. Interpretaci 200/204/chyb, stáří CGM, IOB a bolusu vlastní [společná datová vrstva](garmin-current-cache.md), nikoli tento fetcher.

V této instanci není zvláštní watchdog chybějícího callbacku. Busy není dotaz na živé Bluetooth nebo server. Také mapa errorText je klientský popis kódu, ne nově ověřená diagnóza skutečné příčiny. Ruční opakované mačkání proto není způsob potvrzení sítě nebo vynucení nových hodnot.

<a id="pair-ticker"></a>
## Sekundový párovací ticker a méně časté kreslení

**CALC-GARMIN-PAIR-TICK-REDRAW** používá požadovaný timer 1000 ms a čítač obsloužených tiků. PairPoll.start nejprve deduplikuje existující ticker. Pending token znamená čekání na potvrzení člověkem, takže nový ticker nezakládá. Jinak jej zkusí jen při isPairing nebo chybějícím tokenu; chyba prvního čtení vede k nepokračování.

Každý obsloužený tick nejprve znovu vyhodnotí tento stav. Při pending tokenu nebo již nepotřebné práci modul zastaví a požádá o závěrečné překreslení. Při práci zavolá tryPair(false), jehož vlastní podmínky a cooldown rozhodují o skutečném síťovém požadavku. Timer proto není poll serveru každou sekundu.

Po tryPair zvýší čítač a zjistí liveCode. S platným kódem žádá kreslení při každém obslouženém tiku. Bez něj kreslí jen při násobku 5; chyba tohoto pozdějšího čtení upřednostní kreslení. Rozhodnutí je až po párovacím pokusu, aby nově dostupný kód nemusel čekat na celý další interval.

Garmin timer používá milisekundy a opakované události může při zpoždění přeskočit. Pět obsloužených tiků proto není měření přesně pěti sekund, stejně jako nový timer neprokazuje úspěšné párování. Viz [Timer.Timer](https://developer.garmin.com/connect-iq/api-docs/Toybox/Timer/Timer.html).

## Ovládací události a význam odpovědi na dialog

BehaviorDelegate pouze předává další/předchozí stránku, výběr, menu a návrat. Menu i select volají stejnou activate. Back nejprve přejde na hlavní stránku; teprve další vrací view ze zásobníku. Vrácené true znamená obslouženou událost, ne potvrzení síťového nebo ukládacího výsledku.

U odpárování a resetu kurzorů pouze přesné CONFIRM_YES předá akci view; ostatní odpovědi nic neprovádějí. Potvrzení účtu má jinou smlouvu: přesné ano volá pairConfirmed, všechny ostatní odpovědi pairRejected. Není vhodné převést všechny dialogy na jednu větu „zrušení nemá účinek“. Odmítnutí čekajícího účtu má svůj konkrétní význam, jak uvádí [postup párování](../uzivatel/garmin-parovani.md).

## Co je doložené

Jednotlivá těla, vazby na volající a aktuální manifest byly čtené. Vyvážený lexer našel 41 deklarací a zachoval všech 41 původních inventárních ID. Neproběhl compiler, nativní test, skutečný callback, síť, storage, hodinky ani změna účtu. Zdrojové ilustrace a kontroly parseru se nepřičítají k vykonaným aplikačním případům. [Přesná evidence](../vyvoj/overeni-dokumentace.md#overeni-garmin-zivotni-cyklus-20261024) vymezuje tento rozsah samostatně od starší projektové evidence sestavení a instalace.

Přesné podmínky sekundovým tickerem volaného tryPair, aktivace po potvrzení účtu a dokončení requestů popisuje [párovací klient](garmin-parovani-klient.md). Jeho request callbacky nemají stejný generační guard jako zdravotní current odpovědi.
