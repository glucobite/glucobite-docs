# Přihlášení, obnovení a čtení stavů dohledu

[Dohledové centrum](README.md) · [Telefonní upozornění](../uzivatel/upozorneni.md) · [Účet a data v telefonu](../uzivatel/ucet-a-data.md)

Tento návod je určen správci. Ověřen proti kódu a skutečným šablonám, prohlížečový průchod čeká. Adresu přiděluje provozovatel; veřejná dokumentace neobsahuje adresu soukromé instance ani přístupové údaje.

## Přihlášení a ukončení práce

1. Otevřete adresu dohledu přes povolenou síťovou cestu. Nasazení může vyžadovat LAN nebo VPN. Samotný nápis v patičce není nezávislý důkaz, že síťová pravidla dané instalace správně fungují.
2. Ve formuláři **GlucoBite Dohled** zadejte **E-mail** a **Heslo** svého administrátorského účtu. Použijte **Přihlásit**.
3. Po úspěchu se otevře **Přehled**. Běžný pacientský účet bez administrátorského oprávnění nestačí. Dohled navíc při komunikaci s backendem potřebuje vlastní servisní přístup nastavený provozovatelem.
4. Po dokončení použijte **Odhlásit** v horní liště. Zavření jedné záložky samo není odhlášení serverové relace.

Hlášení **Přihlášení se nezdařilo** nerozlišuje veřejně všechny příčiny. Může jít o údaje účtu, dostupnost backendu nebo chybné nastavení dohledu. **Přihlášení vypršelo — přihlaste se prosím znovu** znamená zaniklou či neobnovitelnou relaci. Při `csrf_invalid` otevřete přihlašovací stránku znovu a odešlete čerstvý formulář; formulářový token má cookie platnou deset minut. Při `request_not_allowed` ověřte používanou adresu s provozovatelem — opakování jiného hesla nevyřeší zákaz adresy nebo původu požadavku.

Výchozí relace zaniká po více než 15 minutách bez požadavku nebo po více než osmi hodinách od vzniku. Automatické obnovování je aktivita a může posouvat nečinnost, nikoli osmihodinovou mez. Restart procesu dohledu zruší relace, protože jsou jen v paměti. Po 45 minutách od poslední obnovy přístupového tokenu se při další chráněné návštěvě aplikace pokusí o obnovu; při jejím selhání vyžádá nové přihlášení. Nemá smysl spoléhat na přesnou délku relace při chybě backendu.

Prohlížeč dostává náhodnou cookie relace s příznaky Secure, HttpOnly a SameSite=Strict. Přístupový token backendu a jeho obnovovací cookie uchovává server dohledu. Z toho neplyne, že stránka neobsahuje žádné citlivé provozní údaje: obsah stránky a stažené soubory zůstávají odpovědností správce.

## Navigace a čas

Horní odkazy přepínají stránky; značka **GlucoBite Dohled** vrací **Přehled**. U každého zdroje je řádek s názvem, stavem, čerstvostí a údajem **platné k**. Malé technické názvy pod kartami slouží k dohledání metriky. Otazník u metriky rozbalí vysvětlení; opětovným použitím se sbalí.

Časy se zobrazují v **Europe/Prague** včetně přechodu letního času. Původní hodnota UTC může být v nápovědě nad časem. Rozlišujte:

| Čas | Význam |
|---|---|
| Vytvořeno backendem / generated_at | Kdy vznikla odpověď serveru |
| Platné k / as_of | Ke kterému okamžiku se vztahují data |
| Staženo dashboardem / fetched_at | Kdy dohled sestavil zobrazenou odpověď |
| Poslední úspěch | Poslední doložený úspěch konkrétního procesu, nikoli obecný čas otevření webu |

Relativní text v horní liště se přepočítává každou sekundu. To samo nenačítá nová data. I nově otevřená stránka může mít staré podklady; kontrolujte **platné k**, ne jen čas stažení.

## Ruční a automatická obnova

**Obnovit** načte stránku znovu. Tento odkaz používá samotnou cestu bez parametrů, a proto může vrátit vybranou historii na výchozích **7 dní**. Chcete-li zachovat parametr okna, obnovte aktuální adresu prohlížečem nebo zvolte období znovu.

Zaškrtnutí **automaticky obnovovat po 60 s** ukládá volbu do místního úložiště prohlížeče a opakovaně načítá aktuální adresu včetně parametrů. Výchozí volba je vypnutá, pokud v tomto prohlížeči nebyla dříve zapnuta. Nejde o serverový plánovač a nefunguje jako důkaz nepřetržitého monitoringu zavřené nebo uspávané záložky. K vypnutí políčko odškrtněte.

Historické přepínače tam, kde jsou dostupné, nabízejí **7 dní**, **30 dní**, **90 dní**. Souhrnná karta může mít pevné sedmidenní okno nezávislé na grafu. Trend proti předchozímu období se v prohlížeči počítá pro 7 a 30 dní, nikoli automaticky pro každou zobrazenou devadesátidenní řadu.

## Co znamenají stavové značky

| Text | Praktický význam |
|---|---|
| V pořádku | Doložený stav daného zdroje, v jeho rozsahu a čase |
| Nefunguje / Kritické | Kód hlásí poruchu nebo kritickou podmínku; není to jen chybějící odpověď |
| Zhoršené | Částečný problém nebo zhoršení podle pravidla dané komponenty |
| Zastaralé | Podklady jsou starší než příslušný limit; nečtěte je jako současný výsledek |
| Neznámé | Výsledek není doložen; chyba dotazu není nulová hodnota |
| Zatím neměříme | Chybí instrumentace dané věci; nelze slíbit její zdravý stav |
| Ještě nezačalo | Měřený proces zatím nezačal nebo plánovaná část není aktivní; tento stav sám nebarví platformu jako poruchu |
| Rozpor zdrojů | Dva podklady se neshodují |
| Skryto kvůli soukromí | Backend souhrn nevydal; dohled ho nedopočítává |
| Zapnuto a funguje | Hlídač je sestaven/spuštěn podle místního stavu; samotný odznak není potvrzením doručení každého oznámení |
| Vypnuto vědomě | Konfigurace vypíná hlídač; z ní nelze vyvozovat názor či úmysl konkrétního člověka |
| Zapnuto, ale NEFUNGUJE | Hlídač se nepodařilo sestavit, například kvůli chybějícímu přístupu |
| Vidí to tenhle kontejner / Nevidí to tenhle kontejner | Dostupnost konfiguračního podkladu v dohledu; podklad na hostiteli nemusí být do kontejneru připojen |

Klient dohledu běžnou datovou obálku považuje za zastaralou po více než 15 minutách od `as_of`; některé metriky mají uvnitř vlastní odlišné limity. Neplatný čas také znamená zastarání. Stav `suppressed` se při stárnutí nepřepíše na jiný stav, ale jeho čerstvost může být stale. Podle typu chyby se u řádku objeví `error_code`.

Horní pruh **Stav platformy** skládá stav ze značek a signálů **aktuálně vykreslené stránky**. Není to nezávislé nové měření celého systému. Kritický signál má přednost před varovným; první nalezený dodá vysvětlující text. Nenalezne-li žádný z těchto signálů, může být pruh zelený. Část informačních značek je záměrně mimo toto skládání. Výsledek proto čtěte spolu s konkrétními zdroji, ne jako záruku všeho, co aplikace umí.

## Grafy, CSV a PNG

U dostupného grafu lze použít **Stáhnout PNG**. Vznikne obrázek aktuálního grafu z prohlížeče. **Stáhnout viditelná data CSV** se aktivuje pouze na stránce s vytvořeným exportovatelným grafem. Exportuje číselné hodnoty jeho datových řad se sloupci `graf`, `datum`, `řada`, `hodnota`, v UTF-8 s oddělovačem středník. Nejde o export všech pacientských dat, všech tabulek ani všech karet stránky. Chybějící a nekonečné hodnoty vynechává.

Skript CSV prochází všechny datové řady vytvořených grafů; nekontroluje přepnutí jejich viditelnosti v legendě. Řada skrytá klepnutím na legendu tak může být v CSV nadále přítomna. Soubor po stažení zkontrolujte podle názvu řady a zvoleného období. Zkopírovaný či stažený výstup se neodvolá odhlášením z dohledu.

Grafy potřebují JavaScript a načtenou knihovnu Chart.js z deklarovaného CDN. Pokud je knihovna blokovaná, grafy, PNG i aktivace CSV mohou chybět, přestože serverové karty fungují. Prázdné místo není samo důkaz prázdné databáze. U historických grafů chybějící datum tvoří mezeru; neinterpoluje se na nulu. Kliknutí na **Kopírovat** u provozního příkazu pouze kopíruje text. Při odmítnuté schránce se ukáže **Označ text ručně**.

## Při problému

Nejprve určete, zda nefunguje přihlášení, celý zdroj, jediná metrika, graf nebo obnova. Poznamenejte název stránky, čas **platné k**, zvolenou historii a zobrazený kód chyby. Při 401/403 některého načítaného administrátorského zdroje aplikace ruší relaci a vrací přihlášení. Jiná chyba může zůstat jako **Neznámé** uvnitř přihlášené stránky. Dohled se pokouší odeslat audit přístupu serveru; chyba se zapisuje do logu a běžné zobrazení nezablokuje. U Studie a Chyb appky se nyní liší seznam povolených sekcí mezi klientem a serverem, takže úplné auditování těchto návštěv není doloženo. Podrobnosti jsou v [interním API dohledu](../api/dohled.md).

Ověřujte stav konkrétního procesu. Živá serverová smyčka nemusí přenášet použitelná data, aktuální backend nemusí znamenat aktuální telefon a otevřený dohled sám nikomu nedoručí [telefonní alarm](../uzivatel/upozorneni.md).

Implementační opora: `admin-dashboard/app/main.py`, `security.py`, `api_client.py`, `templates/base.html`, `macros.html`, `static/dashboard.js`, `static/charts.js`; serverová brána `require_service_and_admin`. [Platnost podkladů](../zmeny/vydani.md).

Technické souvislosti vysvětlují [relace dohledu](../technika/dohled-relace.md). Odhlášení z dohledu odstraní jeho místní relaci a cookie; nevolá serverové odvolání obnovovacího tokenu. Provozovatel najde přesné parametry v [konfiguraci dohledu](../instalace/konfigurace-dohledu.md).

Trendy používají období končící posledním dostupným dnem, nikoli nutně dneškem. V obou obdobích stačí jediná známá hodnota; mezery se nedoplňují. Proto se srovnání musí číst spolu se stářím a úplností řady. Zákaz místního úložiště může přerušit další inicializaci stránky; text „před NaN h“ znamená neplatný čas, nikoli skutečnou dobu od obnovy. Přesný postup a97 izolovaných kontrol vysvětlují [časy, trendy a stav v prohlížeči](../technika/dohled-prohlizec.md).

Společné formuláře, navigace a stavové prvky mají také 121 kontrol původního HTML se syntetickými údaji. Prázdné místo v kartě nemusí být nula: chybějící atribut se může lišit od explicitního chybějícího výsledku. Tyto hranice a omezení odznaků vysvětlují [společné šablony dohledu](../technika/dohled-sablony.md).

Příprava všech osmi grafů a CSV má 95 izolovaných kontrol původního skriptu; skutečné vykreslení PNG a chování prohlížeče zůstávají samostatným krokem. [Katalog grafů a exportů](../technika/dohled-grafy.md) uvádí řady, jednotky, denní mezery a přesný obsah CSV.
