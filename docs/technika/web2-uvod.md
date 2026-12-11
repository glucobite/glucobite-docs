# Úvod webu 2, galerie a klientská obsluha odběru

[Technická příručka](README.md) · [Čtenářský postup](../uzivatel/web2-uvod-a-odber.md) · [Reference](../reference/web/web2-uvod.md) · [Worker](web2-worker.md) · [Funkce](web2-funkce.md) · [Průvodní stránky](web2-pruvodni.md) · [Kontakt a stavové stránky](web2-komunikace.md)

Úvod a O projektu tvoří prezentační vrstvu webu 2. Úvod posílá čtenáře k tématům a sám odpovídá na otázku Je to pro vás?; O projektu rozlišuje osobní příběh, vývoj, budoucí nápady, spolupráci a licence. Samostatná stránka Je to pro mě je od 19. 11. 2026 zrušená. Vlastní galerie, obrazové obaly a formulář mají sestavovací výběr; klientské skripty pak řeší dialogy, odhalení obsahu a odeslání odběru. To je oddělené od skutečných zdravotních funkcí aplikace.

## Složení a dostupnost

Na HEAD webu `8d61f7d` vedou hlavní tlačítka úvodu na `/co-to-je`, `/co-umi` a video; blok `#je-to-pro-vas` odpovídá přímo na úvodu. Pod galerií souvislostí je video `VideoDen` vedle šesti karet, pak Cesta a cena s `Milniky` (zaokrouhlené náklady), krátký příběh, výzva k pomoci s darováním dat a novinky e-mailem. Štítky v hero uvádějí aplikaci ve vývoji, zdrojový kód zdarma a sestavení na vlastní odpovědnost. [Dřívější obsah 0.37 a jeho důkazy](web2-obsah037.md) oddělují kompozici od tvrzení o hotové aplikaci.

O projektu nemá V kostce ani Co je nového; začíná ilustrací autora a příběhem, pak vývoj, nápady, podcast, Pomoct a oddíl Licence, známka a peníze. `LICENCE` je na HEAD vyplněná a stránka odkazuje na veřejné repozitáře `glucobite` a `glucobite-garmin`. Sestavení se na právní stav známky nedotazuje. Na revizi webu `9a19500` (commit `ed23aa4`) je průběh projektu v rozbalovacím oddílu „Jak to šlo“ časovou osou deseti měsíců s rokem, od Března 2026 do Prosince 2026; poslední zápis je první veřejná open-source verze s odkazem na Vydání. Dřívější poslední položka „Den spuštění“ v kódu není.

Komponenta Vydani umí zobrazit první POSLEDNI z již popsaného datového modulu, překlad štítků, označení zástupných dat a odkaz na detail. V prohlédnutých vlastních šablonách nebyl nalezen její import ani vložení. Přítomnost souboru se proto nevydává za aktivně viditelný souhrn vydání. Na revizi webu `9a19500` komponenta bez sestavy nevykreslí nic a dál ji nevkládá žádná stránka.

## Sestavovací přepínače a nezávislý Worker

`rezim.ts` dává PRODUKCE jen pro přesné `process.env.WEB2_REZIM === "produkce"`. Je to sestavovací údaj. Worker má vlastní REZIM při požadavku a oba stavy se musí posuzovat odděleně. Produkční HTML nezaručí povolené API a nastavení Workeru nepřepíše již sestavené HTML.

Na úvodu se OdberFormular vkládá jen v produkční JSX větvi. Náhled místo něj nabízí ODBER_ZIVY_WEB. Samotná komponenta má ještě dvě podmínky: základ ODBER_ZAPNUTY může přesně přepsat PUBLIC_SIGNUP_ENABLED=true/false a aktivní formulář vyžaduje neprázdný veřejný klíč. Jiná hodnota přepínače se vrací k základu; prázdná env hodnota klíče se vrací k TURNSTILE_SITE_KEY. Délka větší než nula není validita klíče u poskytovatele a mezera jí projde.

Současné vlastní nastavení má ODBER_ZAPNUTY=true a veřejný klíč přítomný. To neznamená spuštěný odběr v nynějším náhledu nebo v libovolném Workeru. Tajný Turnstile klíč není součástí tohoto veřejného souboru. Nastaveni navíc poskytuje kontakt, odkazy podcastu a prázdnou LEKARKA; veřejný repozitář, licence a analytika jsou v jiném modulu spusteni.

## Formulář a klientská posloupnost

Aktivní HTML má pevný POST na `/api/odber`, pole e-mailu s maximem 254, skrytý honeypot web, souhlas, ochranný kontejner, stavový odstavec a výchozí vypnuté tlačítko. Používá novalidate, protože vlastní handler ověřuje e-mail přes checkValidity a další podmínky sám. Nativní cíl není GET; serverový kontrakt vyžaduje JSON. Klientský skript se vkládá jen pro aktivní formulář.

```mermaid
sequenceDiagram
    participant H as HTML formuláře
    participant J as Vlastní klientský skript
    participant T as Turnstile
    participant W as Worker API
    participant B as Služba odběru
    H->>J: Nalezen formulář a připojena obsluha
    J->>T: Žádost o vykreslení ochrany
    T-->>J: Dočasný token callbackem
    H->>J: Submit
    J->>J: E-mail, souhlas a token
    J->>W: POST JSON, vlastní čekání20s
    W->>B: Podle serverového režimu a validace
    W-->>J:202 nebo kód chyby / nejistoty
    J->>H: Stavový text, uvolnění tlačítka
    Note over H,B:202 není dokončené potvrzení adresy
```

Skript hledá formulář jednou při spuštění. `ukaz` vloží bezpečně textContent, druh do datasetu a alert pro chybu nebo status pro jiný výsledek. Nepředpokládá obecný proměnlivý DOM: při existujícím formuláři očekává odpovídající tlačítko a stav.

`pripravTurnstile` čeká nejvýše 75 odložených opakování po 200 ms, potom ukáže nedostupnost ochrany. Není to tvrdá patnáctisekundová záruka neaktivní karty. Dostupný widget má češtinu, light, action odber_novinek a compact při šířce kontejneru pod 300 px, jinak normal. Úspěšný callback uloží token; expired/error jej vymažou. Chyba renderu zde nemá vlastní catch. Zpřístupnění tlačítka a platný token jsou rozdílné stavy.

Submit zabrání nativnímu odeslání a vezme nový FormData. Ořízne text e-mailu, ověří neprázdnost a checkValidity pole, přesný souhlas on a token. Při chybě e-mailu také zaostří pole. Až poté zablokuje tlačítko a pošle JSON s email, souhlas=true, web a turnstile, credentials=same-origin a Content-Type/Accept JSON.

Po 20 s vlastní timer požádá AbortController o přerušení. To neodvolá již přijatý požadavek u poskytovatele. HTTP 202 ukáže podmíněné přijetí a resetuje formulář, nikoli tvrzení o dokončeném double opt-in. Ostatní HTTP odpovědi čtou kod; nečitelné JSON nahradí prázdný objekt. Síťová výjimka a přerušení mají nejistý výsledek. Finally zruší timer, obnoví tlačítko, vymaže token a resetuje existující widget včetně ID 0. Automatické opakování požadavku zde není; vypnuté tlačítko není obecný programový mutex proti ručně vyvolaným souběžným událostem.

| Klientský stav | Význam |
|---|---|
| email, souhlas, overeni | Místní nebo serverem popsaný problém vstupu/ochrany; před opravou není důvod očekávat přijatý odběr |
| overeni_nedostupne | Vlastní čekání na knihovnu ochrany bylo vyčerpané |
| vypnuto | Odběr je v dané serverové větvi vypnutý |
| prilis_casto | Příliš mnoho pokusů; text žádá pozdější pokus |
| limit_dne | Potvrzený kód limitu rozesílací služby; nejde o obecný popis každé chyby |
| doruceni | Poskytovatel žádost nepřijal podle vráceného kódu |
| nejiste | Není známý konečný výsledek; nejprve se má zkontrolovat schránka |
| Neznámý/nečitelný kód | Obecná chyba, bez vymyšleného konkrétního důvodu |

Pevné následné stránky Potvrzeno a Odhlášeno neověřují token nebo stav u poskytovatele; mají [samostatný výklad](web2-komunikace.md). Skutečné přijetí a limity řeší [Worker](web2-worker.md), nikoli pouze klientské texty.

## Obrazové obaly a galerie

Telefon, Pribeh a Podcast používají eager glob a první default z Object.values. Bez obrázku Telefon nabídne označenou ilustraci, Pribeh iniciály a Podcast může zůstat bez fotografie. Pořadí přípon není samostatně upřednostněné. Krátký Pribeh nyní přidává třívětý text vedle figury, plná varianta časovou osu; obě odstranily klouzavé stáří zkušenosti. Odkaz míří na začátek /o-projektu. LEKARKA má obecnou náhradu, nikoli validaci souhlasu osoby. Nový AST přezkum skutečné fotografie ani glob nevykonával.

Galerie hledá přesný basename bez poslední přípony. První shoda vyhrává, neznámá velikost písmen neprojde. Šest obecných a tři jídelní definice přidají obrazek a následně vyřadí chybějící. Ostatní soubory se samy nestanou novou kartou. cast volí obě části, jen souvislosti nebo jen obecné ukázky; sbalit řídí otevření obecného details, bezVyzvy vynechá budoucí odběrovou výzvu.

Vnější galerie má nyní podmínku neprázdného seznamu obecných ukázek. Když syntetický glob obsahoval jen jídelní obrázek, vzniklo nula obecných a jedna jídelní položka; celá šablonová sekce by se touto podmínkou vynechala. Navíc při cast=souvislosti, které používá úvod, vnější sekce odkazuje aria-labelledby na ukazky-h, ale tento nadpis patří do vynechané obecné větve. Jde o podmíněnou zdrojovou nesrovnalost; skutečný render nebo dopad na čtečku nebyly provedené.

Každá viditelná karta má náhledové tlačítko data-dialog a odpovídající nativní dialog s křížkem. galerie.js připojí otevření pouze pokud existuje dialog a showModal; chybějící křížek toleruje. Klik na křížek zavře, klik na samotný dialog také, klik na vnitřní obrázek nezavře. Escape a chování fokusu nejsou vlastní implementací těchto callbacků a vyžadují skutečný prohlížeč. Na revizi webu `acd4e90` (1. 12. 2026) přidá galerie.js před každý posuvný pás ještě dvě šipky ‹ ›, které pás posunou o kus doleva nebo doprava; styl je zobrazí jen na úzké obrazovce (do 760 px).

V tomto přezkumu se žádné skutečné obrázky nečetly, nekopírovaly ani neupravovaly. Glob dostal pouze umělá metadata. Poznámky zdrojů o souhlasu k dřívějším fotografiím nejsou oprávnění k jejich novému vložení do této dokumentace. Skutečná anonymizace, obsah snímků a jejich převzetí zůstávají samostatnou mediální oblastí.

## Odhalení obsahu a historické texty

Vlastní odhaleni.js při omezeném pohybu nebo bez IntersectionObserver nic neskrývá. Jinak vybere jen prvky s top přísně větším než výška okna, přidá odhalit a sleduje je s threshold 0.05 a spodním rootMargin−6%. Průnik přidá videt a ukončí sledování konkrétního prvku. Záložní timer po 2000 ms ukáže celý původně vybraný zbytek a odpojí observer; ani tato hodnota není tvrdá lhůta pozastavené karty. Bez skriptu má obsah zůstat ve výchozím CSS viditelný.

Vyvoj mapuje role a dvě stejné sady historických čísel pro široký a rozbalovací pohled. CoJeNoveho je pevná historie, ne živé načtení release registru nebo Git. Jejich starší hodnoty a tvrzení o bězích se nepřičítají do aktuální evidence ověření. Napady mělo při původním přezkumu devět výslovně budoucích témat (na revizi webu `59ddbad` jich má dvacet, viz oddíl Nápady do budoucna a hlasování); přítomnost rodičovské verze nebo COB v tomto textu nemění aktivaci funkce. Podcast má vlastní podmínku PODCAST_URL, volitelnou fotku/videoodkaz a 28 dekorativních sloupků; nepoužívá vložený přehrávač.

## Nápady do budoucna a hlasování

Na revizi webu `59ddbad` (1. 12. 2026) má sekce Nápady na stránce O projektu (`/o-projektu#napady`) tři hlavní nápady a sedmnáct dalších. Hlavní jsou GlucoBite Lite se štítkem „Prověřuji možnosti“ (průzkum, jestli by základ mohl běžet jen v telefonu bez vlastního serveru; srovnávací tabulka je označená jako návrh), webové rozhraní na počítači pro vlastní server (s ilustrací s vymyšlenými daty) a přesnější aktivní inzulin (IOB) podle velikosti dávky se štítkem „Výzkum“ (text karty uvádí, že dnešní výpočet se nemění). Texty jsou v `src/data/napady.mjs`. Stránka je výslovně uvádí jako nápady, ne sliby, a žádnou funkci aplikace nezapínají.

U každého nápadu je tlačítko „Chci to dřív“. Skript `public/hlasovani.js` po načtení stránky zavolá `GET /api/hlasy`. Teprve když služba odpoví, skryje text „Hlasování připravuji“ a ukáže tlačítka s počtem hlasů a pořadí „Zatím nejvíc chcete:“ (nejvýš pět nápadů s alespoň jedním hlasem). Kliknutí pošle `POST /api/hlasy` s identifikátorem nápadu a akcí `pridat` nebo `odebrat`; další kliknutí na vybraný nápad hlas vrátí. Výběr nejvýš tří nápadů si skript pamatuje jen v `localStorage` prohlížeče pod klíčem `gb-napady-hlasy`. Čtvrtý výběr odmítne hláškou „Už máte vybrané 3 nápady. Pokud chcete jiný, jeden výběr nejdřív zrušte.“ Limit tří nápadů platí jen v prohlížeči; Worker počet hlasů jednoho návštěvníka nehlídá (komentář kódu: orientační anketa, dá se obejít). Co Worker ukládá a co ne, popisuje [Worker webu 2](web2-worker.md).

Úvod (`/`) na revizi `59ddbad` načítá skript `public/stare-kotvy.js`. Když adresa úvodu nese jednu ze 13 kotev dosavadního webu a prvek s tímto id na stránce není, skript adresu nahradí novým místem. `#napady` vede na `/o-projektu#napady`, `#vyvoj-projektu` na `/o-projektu#vyvoj`, `#otazky` na `/pomoc#otazky`, `#umi` na `/co-umi` a `#kam`, `#s-cim` a `#dlg-ai` na `/co-to-je`. `#dlg-server` vede na `/co-to-je#info-server`, čtyři kotvy `#dlg-senzory`, `#dlg-inzulin`, `#dlg-nositelne` a `#dlg-iphone` na odpovídající oddíly `/podporovana-zarizeni#info-…` a `#narovinu` na `/#je-to-pro-vas`. Cílová id na revizi `59ddbad` ve zdroji existují. Oddíly `info-*` leží uvnitř sbalených rozbalovacích bloků; jestli je prohlížeč po přesměrování rozbalí, se neověřovalo. Nic se nevykreslovalo ani nespouštělo.

## Ověření a znovupoužité důkazy

Šestnáct zdrojů má 28 funkcí a devět logických jednotek. Prošlo 24 nových kontrol: 18 vykonaných nad původním frontmatterem/deklaracemi a šest statických, včetně jedné společné kontroly shody tří klientských kopií. Tři klientské skripty jsou bajtově shodné i s přesnými SHA původního protokolu; navazuje se 34 relevantních dřívějších RAM případů bez nového spuštění a bez přičtení. Celých 54 případů starého protokolu se nepředstírá jako nový test těchto tří kopií.

Nový Astro build, Image transformace, celý JSX render, skutečný DOM/CSS, čtečka, prohlížeč, Turnstile/Brevo, e-mail, fotografie, telefon či nasazení neproběhly. [Předchozí důkazy nezměněných částí](../vyvoj/overeni-dokumentace.md#overeni-web2-uvod-20261023) a [aktuální změna 0.35.0](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).


[Úplný přezkum CSS](web2-styly.md) upřesňuje popisek hlavního telefonu: při max 600 px jej global skrývá. Jeho přítomnost v šabloně proto není záruka viditelného označení v úzkém zobrazení.
