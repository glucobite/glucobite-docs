# Jak dohled vykresluje společné prvky

[Technická příručka](README.md) · [Ovládání dohledu](../dohled/ovladani.md) · [Úplná reference šablon](../reference/dohled/spolecne-sablony.md) · [Webový průchod](dohled-web.md)

Přihlášené stránky dohledu dědí společný základ base.html. Ten určuje navigaci, odhlášení, čas stažení, ovládání obnovy a místo pro obsah. Samostatná login.html ukazuje pouze přihlášení. Sdílená macros.html sjednocuje stavové odznaky, nápovědy, časy a metriky. Žádná z těchto šablon sama nenačítá backend ani nezjišťuje oprávnění; tyto kroky zajišťuje [serverová webová vrstva](dohled-web.md).

## Základ a přihlášení

Horní navigace obsahuje devět ploch: Přehled, Pacienti, Systém, Modely, Chyby appky, Potraviny, Účty a souhlasy, Studie a Provenance. Přesná shoda proměnné section určí aria-current=page. Značka GlucoBite Dohled vrací Přehled. Přístup na jednotlivé adresy kontrolují handlery; pouhé zobrazení odkazu nedokládá oprávnění.

Odhlášení je POST formulář se skrytým csrf_token. Přihlašovací stránka má samostatný login_csrf_token, povinný E-mail a Heslo a tlačítko Přihlásit. Pravdivou chybu vykreslí jako escapovaný text s role=alert. HTML požadavek required nenahrazuje serverovou validaci a formulář nemá vlastní skript pro přímé přihlášení k backendu.

Počáteční horní pruh má stav Neznámé a čeká na JavaScript. Čas v liště je fetched_at, tedy sestavení odpovědi dohledu, nikoli poslední úspěšné měření všech zdrojů. Ruční odkaz Obnovit používá samotnou cestu bez query. Tlačítko CSV je v HTML neaktivní a automatická obnova nezaškrtnutá; následné skripty je mohou přenastavit podle grafů a uložené volby. Podrobnosti mají [browserové funkce](dohled-prohlizec.md).

Patička obsahuje pevný text o Cache-Control a síťovém omezení. Šablona neověřuje skutečné hlavičky odpovědi ani pravidla reverzní proxy. Také věta o serverové paměti tokenů popisuje architekturu, není automatickým auditem všech dat obsažených v odpovědi.

## Načítání skriptů a důvěra v text

Základ odkazuje na styles.css a favicon. Chart.js4.4.0 je externí skript s integritním hashem, crossorigin a referrerpolicy; po něm následují místní charts.js a dashboard.js, všechny s defer. Závislost grafů na dostupnosti knihovny se netýká samotného serverového vykreslení karet. Login grafové skripty neobsahuje.

Veřejná policy se vloží jen při pravdivé hodnotě. Jinja tojson ji uloží do script typu application/json s escapováním znaků [varovné slovo] pro ukončení značky. Původní vykreslení na syntetickém řetězci obsahujícím ukončení script potvrdilo, že zůstal daty. Běžné názvy, chyby, skryté tokeny a popisky používají HTML autoescape.

Poznámky verzí mají zvláštní filtry: note_plain pro atribut title a note_html pro omezené zvýraznění v obsahu. Neznamená to, že se každý libovolný objekt znovu zbaví důvěryhodnosti; explicitní Markup se řídí pravidly filtru a Jinja. Jeho hranice vysvětluje [reference verzí](../reference/dohled/verze.md). Nápovědy běžně dostávají text, nikoli libovolný externí HTML kód.

## Stavové odznaky a jejich meze

Makro status_badge zná patnáct stavů a pro každý používá vlastní ikonu, český název a title. Neznámý klíč ukáže s otazníkem a původním textem; prázdný stav se změní na Neznámé. Jde o překlad předaného výsledku, nikoli další kontrolu jeho pravdivosti.

Odznak používá .status-badge, a proto jej může číst souhrnný browserový pruh. Ne každý přeložený stav ale patří do kritické nebo varovné množiny policy. Naproti tomu verdikt verze používá .patient-flag a sám do stavového pruhu nevstupuje. Verze může být neznámá, aniž tím tento prvek sám vyhlásí provozní poruchu.

Popisky Zapnuto a funguje, Vypnuto vědomě nebo Vidí to tenhle kontejner je nutné číst podle jejich skutečných vstupů. Nepotvrzují doručení konkrétního oznámení ani úmysl konkrétního člověka. Starší vysvětlující datum v nápovědě suppressed není nový důkaz konfigurace běžící instance. Aktuální provozní význam vysvětluje [katalog upozornění](../dohled/upozorneni.md) a [sdílená pravidla](dohled-pravidla.md).

## Hodnota, chybějící údaj a prázdný stav

| Prvek | Pravidlo a důležitá hranice |
|---|---|
| metric_card / metric_row | Jen explicitní None se změní na pomlčku. Nula a false zůstávají hodnotami; chybějící Undefined může být prázdný text. Karta připojuje suffix i k pomlčce. |
| version_line | Každou falsy verzi, včetně číselné 0, nahrazuje textem nedorazilo nic. Textová 0 je hodnota. |
| local_time | Falsy čas je pomlčka, neprázdný se předá do datetime bez parsování. Lokalizace proběhne až v dashboard.js. |
| iqr_range | Vyžaduje sekvenci délky 2 mimo řetězec. Neověřuje čísla ani pořadí; dvouprvková mapa může projít Jinja testem sequence. |
| unavailable | suppressed má přednost; jinak vyžaduje přesně data=None. Prázdný dict nebo chybějící atribut jako Undefined náhradní panel nevytvoří. |

Příklad: karta s hodnotou 0 a příponou ms vypíše 0 ms. HodnotaNone s příponou % vypíše— %, ale skutečně chybějící atribut může ponechat prázdné místo. Není správné takové místo číst jako nulu. Formátovací makra proto nenahrazují validaci datového kontraktu klienta.

Source_state vypíše label, state, freshness, as_of a případný error_code. Stáří nepřepočítává; pouze vykresluje výsledek již zkontrolované obálky. Empty_state sjednocuje titulek, zprávu, odznak a volitelný kód. Role=alert se používá jen pro unknown,error,conflict, ostatní včetně critical mají role=status. Tyto atributy nenahrazují kontrolu se čtečkou obrazovky.

Nápověda je nativní details/summary s otazníkem a popisem metriky. Otevírá se i bez aplikačního JavaScriptu. Makra nepřidávají editor, automatické opravování hodnot ani ukládání dat.

## Ověření

Původní šablony a všech jedenáct maker prošly 121 kontrolami v Jinja s původními filtry poznámek a syntetickými daty. Ověřena je navigace, formuláře, autoescape, JSON vložení, prázdné stavy, tvarové hranice, texty a HTML atributy. V referenci je 22 jednotek: osm částí základu, tři části přihlášení a jedenáct maker.

Tento důkaz nezahrnuje vzhled CSS, funkční čtečku obrazovky, skutečné přihlášení, cookies ani síťové omezení konkrétní instalace. Každá dědící stránka potřebuje vlastní kontrolu obsahu a stavů. Veškeré výstupy vznikly v dokumentační složce a aplikace se nezměnila.

## Provozní deklarace v patičce

Současná base.html zobrazuje IP allowlist podle provoz.ip_allowlist_label z konfigurace. Bez neprázdného popisku uvede nenastaveno (s ikonou otazníku). Známé lan_vpn se v konfiguraci přeloží na aktivní · LAN + VPN; nejde o živou kontrolu proxy. Vlastní popisek se HTML escapuje. Pevná věta Cache-Control: no-store rovněž není čtením skutečné HTTP hlavičky. [Nastavení a jeho účinnost](../instalace/konfigurace-dohledu.md).
