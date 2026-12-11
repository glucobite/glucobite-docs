# Výběr zdroje denních údajů

[Uživatelský průvodce](../uzivatel/zdravi-a-zdroje.md) · [Technická příručka](README.md) · [CGM a čas](../medicina/cgm-a-cas.md)

Serverový modul `services/wearable_source_priority.py` vybírá pro každý den a metriku nejvýše jeden použitelný zdroj. Nesčítá kroky Oura, Garminu a telefonu dohromady. Klientský `wearable_metric_catalog.dart` poskytuje názvy a formátování; rozhodnutí serveru nenahrazuje.

Přístup k místnímu Health Connectu má samostatné [nastavení oprávnění a dostupnosti](health-connect-nastaveni.md). Jeho zelený stav ani seznam zdrojů nepotvrzují nové měření nebo serverové přijetí; priorita denních hodnot je jiná volba.

## Registr a preference

`_REGISTRY` mapuje metriku na uspořádaný seznam dvojic model/sloupec. `priority_for` vychází z výchozího pořadí a přesune preferovaný dostupný zdroj dopředu. Zbylé zdroje ponechá jako náhradní. Explicitní parametr `priority` má přednost před profilem. Neznámá preference či preference pro zdroj, který danou metriku neposkytuje, nevytváří nový podklad.

`parse_preferences` přijímá mapu řetězců a převádí starší klientské klíče `oura_ring` a `garmin_ciq` na `oura` a `garmin`. Neplatné typy a hodnoty ignoruje. `PREF_KEY_MAP` váže více metrik na jednu volbu: spánek zahrnuje délku, skóre a připravenost; pohyb sdílí kroky, kalorie, patra, aktivní minuty a vzdálenost. Rozsah zdrojů je přesto určen zvlášť pro každou metriku.

`resolve_daily` dotazuje data vlastníka včetně obou krajních kalendářních dnů. Pro den postupuje podle priority a vybere první použitelnou hodnotu. Výsledek `ResolvedPoint` obsahuje hodnotu i skutečný zdroj a jeho popisek. Chybějící den se nevyplňuje nulou ani poslední známou hodnotou.

## Nula

Pro patra, aktivní minuty, vzdálenost a počet měření SpO₂ je nula platný údaj. U ostatních metrik je výchozím pravidlem nulu přeskočit. Výjimka pro kroky připustí nulu, pokud tentýž den existuje svědecký údaj: u Garminu nenulová přítomnost sloupce stresu nebo Body Battery, u Health Connectu průměrného tepu. Podmínka kontroluje `is not None`, nikoli `> 0`; i vyplněná nula v některém svědeckém sloupci potvrzuje přítomnost záznamu.

Tato heuristika brání tomu, aby technická výchozí nula prázdného řádku potlačila jiný zdroj. Není to fyziologická validace nulového pohybu. Vrstvy, které hodnotu načtou mimo tento resolver, mohou mít jinou politiku nul; pravidlo nelze bez ověření vztáhnout na každou kartu aplikace.

## Spánek a původ

`resolve_daily_sleep` vybere zdroj s kladnou délkou spánku a převezme jeho délku, hluboký, REM a lehký spánek jako celek. Nedoplní chybějící fázi od jiného přístroje. Tím drží jednu metodiku pro danou noc; součet fází přesto nemusí přesně odpovídat celkové délce, pokud jej tak poskytovatel nevrací.

`source_breakdown` počítá dny podle zdroje. `primary_source` volí zdroj s největším počtem dnů; při shodě rozhodne pořadí registru. `source_segments` slučuje sousední položky se stejným zdrojem v seřazených dostupných dnech. Nekontroluje návaznost kalendářních dnů: segment může překlenout den bez výsledku. Délka segmentu `days` znamená počet dostupných dnů, nikoli úplné kalendářní pokrytí intervalu.

Noční minimum tepu Oura, hodnota klidového tepu Garminu a hodnota Health Connectu nejsou automaticky srovnatelná měření. Registr u Garminu eviduje změnu metodiky od 27. srpna 2026. Změna zdroje může změnit úroveň trendu bez skutečné změny stavu člověka; statistické souvislosti musejí uvádět původ a dostupnost.

## Hlídání zdroje

`wearable_source_registry.py` definuje integrace a záměr uživatele. `watch_from_intent` vrací nehlídat pro `dont_use` a `pause`; `use` i dosud nevyjádřená hodnota `null` znamenají hlídání. `null` však při exportu zůstává odlišné od výslovného souhlasu „používám“.

Router `/api/v1/data-sources` odvozuje stav v pořadí: nepoužívaný → pozastavený → nepřipojený → neznámý → čekání na první data / data nikdy nepřišla → zastaralý → v pořádku. Čekací okno nového připojení je méně než sedm dní. Zastarávání Oura používá interval 1 440 minut × 2, Garmin 30 minut × 3, s podmínkou stáří přísně větší než práh. Health Connect zde nemá vlastní měření čerstvosti; absence takového důkazu může vést k neznámému stavu.

Příznak `receiving_anyway` se uplatní jen u nehlídaného zdroje, pokud známá čerstvá data přišla až po změně záměru. Nepřepíše uživatelskou volbu automaticky. Nabízí návrat k hlídání. PUT přijímá částečnou změnu jen poslaných klíčů; prázdný seznam nic nemění, neznámý klíč nebo záměr vrátí 422. Identita vychází z přihlášeného účtu.

## Mobilní uložení a souběh

Záměr zdroje se optimisticky zobrazí a při chybě serveru vrátí. Priorita hodnot má jiné chování: nejprve se označí jako čekající a uloží do předvoleb; `WearablePriorityServerSync` se ji pokouší přenést do profilu. Při načítání serverového profilu se nemají přepsat dosud čekající místní klíče. Kontrola generace účtu omezuje použití odpovědi z dřívější identity.

Vlastník: denní data a integrace. Stav: ověřena implementace výběru a rozlišení stavů; tento dokument není důkazem úplnosti konkrétních denních dat ani klinické srovnatelnosti přístrojů. [Platnost](../zmeny/vydani.md).

## Přesný mobilní model a rozcestník

[Úplná reference rozcestníku](../reference/mobile/zdravi-hub.md) má 64 symbolů ověřených čtením celého zdroje. [Model, klient a nápověda](../reference/mobile/zdroje-klient.md) mají dalších 24 symbolů a [71 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-zdroje-klient). Tyto kontroly používají řízené odpovědi Dio a náhradní preferences; skutečné Flutter widgety a účet se nespouštěly.

Seznam a popisky zdrojů přicházejí ze serveru. Neznámý klíč může být zobrazen s obecnou ikonou; prázdný klíč se při parsování seznamu zahodí. Duplicitní klíče se nededuplikují. Neznámý stav se převede na unknown, neznámý záměr na null. Connected přijme jen bool; ostatní hodnoty zůstanou neznámé. Receiving_anyway zapne informaci pouze při true a současně rozpoznaném pause/dont_use.

Tři časy model převádí do místního pásma. Updated_at patří změně záměru, since počátku připojení a last_data_at posledním datům. Ok a stale používají výhradně last_data_at; chybějící čas se zobrazí pomlčkou. Never_arrived počítá celé uplynulé dny od since, s nulou pro neznámý nebo budoucí čas. Pending zobrazuje pevný text. Relativní čas menší než minuta či budoucí okamžik se ukáže jako <1 min, dále celé minuty, hodiny a dny. Tyto formattery samy nerozhodují, zda jsou data čerstvá.

Rada Co s tím? preferuje lokalizovaný známý hint_key, pak serverovou větu hint. Bez obojího se tlačítko nezobrazí. Klient rozpoznává oura_open_app, garmin_check_widget a health_connect_pull_refresh; neznámý klíč se uživateli nevypíše jako náhradní rada. Názvy zdrojů zůstávají serverové.

## Načtení a optimistická změna

Samostatná sekce rozezná načítání, chybu s opakováním, úspěšné prázdno a seznam. Chybějící registrovaný klient se zobrazí jako chyba sekce. Prázdný seznam ukáže obecnou nápovědu; nelze jej bez dalšího interpretovat jako důkaz odpojení všech zařízení. Zbytek navigace zůstává samostatný.

UI před změnou zkontroluje stejný záměr a probíhající ukládání tohoto klíče. Při Nepoužívám a connected true nebo null otevře potvrzení; pro false nikoli. Sadu saving nastaví až po případném dialogu. Optimisticky změní řádek, PUT pošle jen tento klíč a při chybě obnoví původní záměr se zprávou. Neprázdnou odpověď sloučí podle dotčeného klíče, prázdnou ponechá optimisticky. Dvě současně otevřená potvrzení nebyla v telefonu ani widget testu ověřena.

Klient vede společné pořadí GET/PUT pro všechny své instance v jednom isolate. Nejnovější požadavek zapisuje celou cache; předběhnutý GET nezapíše nic a starší PUT jen své klíče. Kontrolované opačné pořadí odpovědí pro dvě různé volby zachovalo obě novější hodnoty. Sloučení UI rovněž zachovává ostatní současné řádky a nové serverové klíče připojuje na konec.

Omezení je přesné: dva přímo souběžné PUT stejného klíče mohou v cache skončit starší hodnotou. Test to prokázal pro klienta bez UI; běžný již ukládaný řádek má v hubu blokování. Jde o podmínku, kterou musí respektovat všichni volající, nikoli o doložený běžný uživatelský průchod.

## Cache a identita

Cache je jediná JSON mapa data_source_intents_cache. Celá odpověď ji nahradí nenulovými známými záměry; částečná promítne pouze vrácené požadované klíče, null záměr odstraní. Prázdná plná odpověď tedy cache vyprázdní, i když UI po prázdné odpovědi PUT ponechá optimistický řádek.

Zápis cache odmítne jen prokázanou neshodu známého uloženého ID před a po požadavku. Při neznámém ID zůstává povolený. Výjimka cache je potlačená a úspěšnou odpověď sítě nemění v chybu. Čtení neplatného JSON vrátí prázdnou mapu znamenající nevíme; počáteční getString stojí před try, takže jeho vlastní výjimka se ze samostatného readCachedIntents může šířit.

Fetch/setIntents i po odmítnutí cache vracejí celý původně přijatý seznam volajícímu. Ověřeno také pro starší GET a změnu identity. Stránka _load sama kontroluje mounted, nikoli pořadí nebo generaci účtu. Nelze tedy popsat ochranu cache jako úplný důkaz ochrany každého vykreslení po změně relace. Skutečný přechod účtů v aplikaci vyžaduje navazující ověření celého životního cyklu.

## Doložená historie

Diff 7b61133a z 26. září 2026 19:24:42 +02:00 přidal pořadí požadavků, částečný zápis staršího PUT a sloučení konkrétního řádku hubu (HUB02). Datum auditu v komentáři 23. září není datem této revize. Diff f85e59af z 28. září 19:04:23 +02:00 nahradil pevné české texty hlavní navigace lokalizovanými klíči. Aktuální příručka proto nepřebírá starší poznámky TODO o nepřeloženém rozcestníku. Tyto revize samy neprokazují nasazení.

## Paměťová cache předávaná kartám

[WearableIntentCache a zobrazovací widget](../reference/mobile/zdroje-cache-a-karty.md) mají úplných 29 karet a 44 izolovaných kontrol původní cache. Dont_use dovoluje volajícím skrýt kartu, pause ponechat ji bez varování; samotný WearableIntentGate jen předává záměr builderu. Neznámý záměr ponechá výchozí zobrazení. Pozvánka k připojení zmizí jen při dont_use u všech tří pevných klíčů Garmin/Oura/Health Connect; pauza ji sama nevypne.

Čtení preferences má minimální rozestup pět sekund mezi začátky pokusů a sdílí rozpracovaný Future. Force obejde dobu, nikoli již probíhající čtení. Widget žádá reload při build; nejde o samostatný pětisekundový timer. Chybějící nebo poškozená cache nastaví neznámý stav. Platná prázdná mapa má hasCache=true, ale neprokazuje používání ani nepoužívání žádného zdroje.

Clear zvýší vlastní generaci cache, ihned vyčistí paměť, zkusí odstranit jediný preference klíč, vyčká staré čtení a paměť vyčistí znovu. ApplyResponse se starou předanou generací odmítne odpověď; kontroluje také změnu během získání preferences a během zápisu. Kontrolované souběhy neobnovily staré skrytí karty. Tato generace je jiný čítač než AccountScope.

ApplyResponse může po selhání trvalého zápisu stále aplikovat odpověď do paměti a vrátit true. Bool false ze setString nekontroluje. Jeho návrat proto neznamená zaručenou perzistenci po restartu (FIND-D3-207). Zjištění samo nepopírá úspěch předchozího serverového PUT.

Tichá upozornění při příjmu dat z pozastaveného/nepoužívaného zdroje mají [samostatná pravidla epizod a času](zdroje-upozorneni.md). Sdílený název kanálu neznamená stejnou politiku všech upozornění.

Úplné [místní uložení priorit, potvrzení a souběh](priority-zdroju.md) doplňuje 147 symbolových karet a 122 izolovaných kontrol. Samostatně rozlišuje ochranu čekajících klíčů, omezený rozsah kontroly identity, výjimky úložiště a převody katalogu.

[Mobilní modely Garminu a Health Connectu](garmin-hc-modely.md) podrobně odlišují poslední zprávu, vlastní stáří metriky, historický bod a denní JSON. Jednotné denní wearables mají jiný [model a klienta](mobilni-denni-data.md).
