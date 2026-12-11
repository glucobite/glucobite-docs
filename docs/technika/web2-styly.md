# Styly webu 2, kaskáda a podmínky menšího zobrazení

[Technická příručka](README.md) · [Reference](../reference/web/web2-styly.md) · [Navigace](web2-navigace.md) · [Úvod a galerie](web2-uvod.md) · [Starlight](web2-starlight.md) · [Čtenářský průvodce](../uzivatel/web2-pruvodce.md)

Vlastní web 2 má tři styly s různou rolí. Vzhled zde dokumentujeme ze zdroje, nikoli z nově vykreslených pixelů. Parsované pravidlo nebo viditelný focus ve zdroji není samo o sobě splněním přístupnosti, správného kontrastu nebo pohodlného ovládání na konkrétním telefonu.

## Dvě cesty načtení

Vlastní layout Zaklad importuje nejprve zivy.css a potom global.css. Zivy je celý bajtově shodný s kořenovým stylem původního informačního webu; dodává jeho obecný základ, hero, telefon, dlaždice, formulář a galerii. Global přidává nové gb-* komponenty a může pozdějšími pravidly původní vzhled přepsat.

Starlight v konfiguraci přidává vlastní global.css a starlight.css. Nemá z této konfigurace import zivy.css; základ těla a standardních prvků řeší knihovna. Starlightový doplněk mění barvy, font a výšku dvouřádkové hlavičky: základ 6,5 rem, do 720 px 8 rem. To není měření skutečné výšky pro každý font/zoom nebo překlad.

Kaskáda záleží nejen na pořadí souborů, ale i specificitě a podmínce media. V jednom souboru se opakují selektory a max-width pravidla; pozdější deklarace stejné síly může nahradit dřívější. Komentář o starší úpravě není samostatný dnešní vizuální důkaz.

## Co styly vlastní

| Oblast | Odpovědnost a návaznost |
|---|---|
| Tokeny a základ | Vlastní barvy, systémové písmo, obal a focus; ne účet nebo oprávnění |
| Horní lišta | Desktopové a mobilní rozložení Lista, nativní details a vrstvy nabídek |
| Obsahové rámečky | Brány, příprava, verze, bezpečnost, drobečky a patička; barva není schválení |
| Karty a rozbalení | Mřížky, sekce funkcí, FAQ a vysvětlení; nevytvářejí chybějící obsah |
| Vydání a problémy | Tabulkový posuv, štítky a zvýraznění; pořadí/prioritu určuje datový modul |
| Průvodce a pojmy | Aktuální krok, shrnutí, hover/focus bubliny; neuloží splnění kroku |
| Role a milníky | Mřížka čtenářů a CSS číslování; Start/Cíl mají vlastní symboly |
| Diagram dat | Rozložení krabic/šipek; text a protokol zůstávají rozhodující |
| Formulář a stav | Pole, souhlas, honeypot, disabled a data-druh; nevytvoří přijetí u poskytovatele |
| Galerie a dialogy | Mřížka/pás, škálování a backdrop; otevření řeší klientský skript |
| Příběh a historie | Fotografie, pevné role/čísla/měsíce; nic se nepřepočítává z Gitu |
| Animace | Dekorace a odhalit/videt s omezením pohybu; nejsou datovou aktualizací |

Šestnáct logických rodin v referenci popisuje všechny tři soubory podle těchto odpovědností. Aktuální global.css má 374 parsovaných pravidel s umístěním, deklaracemi a obalovými at-rule; další dva nezměněné soubory mají samostatný předchozí seznam. Počet pravidel není počet funkcí, uživatelských schopností ani testů. Seskupení je výslovné: pravidla jedné komponenty mohou mít pozdější přepisy v jiné části souboru.

Přilepená vlastní hlavička dál deklaruje sticky/top 0/z-index 90 a dropdown panel 330 px/z-index 95. Nové položky mají výšku 40 px a váhu 500 bez tučnější aktivní položky; active používá barvu a spodní linku. Šipka je borderová stříška s transformací, Hledat má jemný rámeček. Mobilní menu zachovává omezenou výšku/rolování. [Třicet přesně vymezených změněných skupin](web2-obsah037.md) není důkaz skutečného chování prohlížeče.

## Menší zobrazení

Vlastní navigace přepíná na gb-menu při max 1080 px. Nové karty jsou při max 600 px ve dvou kolonách; některé starší mřížky z kopie mají při max 360 px jednu. Z toho nelze vyvozovat univerzální jediný počet sloupců pro všechny komponenty.

Čtyřkrokový průvodce má text aktuálního kroku a dílky 34×8 px. Každý odkaz nese název ve skryté třídě gb-sr s 1 px/clip, nezávisle na viewportu. Barvy určují indexové třídy ze šablony; nejde o záznam dokončení. Bubliny pojmů jsou na široké obrazovce nad pojmem, do 640 px fixované u dolního okraje. Otevírají se pomocí hover/focus-within; skutečný dotyk a čtečka se neprováděly.

Diagram dat přejde do 760 px na jeden sloupec se svislými šipkami. Galerie do 760 px používá vodorovný posuv a snap, nikoli dlouhý svislý seznam. Podcast přejde do 860 px na jeden sloupec a jídelní tok do 980 px na svislé kroky. Je to zdrojová deklarace; nejsou tím změřené konkrétní mobily nebo zvětšené písmo.

Na revizi webu `acd4e90` (1. 12. 2026) přibyla na konec global.css další pravidla. Do 380 px je tlačítko Kapitoly menší. Do 369 px zůstane jen kulaté tlačítko s ikonou a nápis menu se nezalomí. Ovládání lišty má velikost v px, aby se při písmu 200 % nepřekrývalo. Pro tisk platí `@media print`: ovládání webu se netiskne, kód je tmavě na bílém a bloky se nedělí mezi strany; jednu kartičku vytiskne skript `public/tisk-karta.js`. V zivy.css přibyly šipky posuvného pásu galerie, viditelné do 760 px. Ani tato pravidla se nevykreslovala ani neměřila. Na revizi `59ddbad` přibyla v zivy.css pravidla sekce Nápady: hlavní karty, tabulka GlucoBite Lite (do 680 px se řádky skládají pod sebe) a tlačítka hlasování „Chci to dřív“. Tlačítka drží text na jednom řádku a stav vybráno ukazují plným pozadím a znakem ✓. Ani tato pravidla se nevykreslovala.

## Zhuštění, kapitoly a milníky

Specifičtější .gb-stranka main .sekce má svislé odsazení 40 px, do 640 px 28 px; hlavička sekce odstup 18 px a vnořená vysvětlení 12 px. Dřívější méně specifické hodnoty proto nelze číst jako výslednou kaskádu. Je to deklarace, nikoli vlastní nové měření počtu obrazovek.

Místní kapitoly VKostce mají zalamované pilulky a cíle [id] nyní scroll-margin-top 76 px. Karty oblastí obsahují nativní details s přepínanými popisky Zobrazit víc/Skrýt. Selektor s :has(> .gb-zobrazit[open]) žádá roztažení otevřené karty přes všechny sloupce. Vnitřní podrobnosti jsou výchozně zavřené i na PC; staré selektory plus/mínus zůstaly ve zdroji, tato stránka je už nepoužívá. Rozhodovací CTA používají adaptivní mřížku s minimem do 300 px, karta posledního vydání max 820 px.

Milniky jsou základně svislé; volitelná třída vodorovne mění až od 900 px rozložení na pět sloupců s horní přerušovanou spojnicí. Bez třídy nebo pod hranicí zůstane svislý základ. Tato grafika nepočítá cenu, dobu ani splnění.

## Popisek hlavního telefonu

Global má při max 600 px pravidlo pro hlavní hero, které omezí telefon na maximální výšku 300 px, ořízne/maskuje jeho spodní část a skryje figcaption i každý odstavec v telefon-obal. Komponenta Telefon přitom používá právě odstavec telefon-popis k označení ilustrace nebo skutečného snímku. Tento popisek je tedy v podmínce úzkého zobrazení zdrojově skrytý.

Jde o konkrétní souvislost šablony a CSS, zapsanou jako nález. Nebyl reprodukovaný skutečný browser, obrazový obsah nebo dopad na čtečku. Příručka proto neslibuje, že označení bude v každém zobrazení viditelné. Zdroj aplikace/webu se kvůli dokumentování neopravoval.

## Pohyb, kontrast a zbytkové selektory

Zivy obsahuje CTA záři/šipku a grafové/dekorativní keyframes. Omezení pohybu vypne všechny animace/přechody!important a ukáže obsah třídy odhalit; global navíc vypíná přechod bubliny pojmu. Klientský skript poskytuje samostatnou dvousekundovou pojistku. Zápis media pravidla není skutečný test nastavení operačního systému.

Focus-visible, oddělené texty štítků, zalamování a explicitní stavové barvy pomáhají orientaci, ale netvoří kompletní audit přístupnosti. Body overflow-x:hidden v kopii může skrýt přesah; neprokazuje absenci přesahu. Historické kontrastní hodnoty z komentářů nebyly v této sadě znovu měřené.

Kopie zivy má také starší navigaci, plovoucí menu a původní třídy, které nynější vlastní šablony nemusí používat. Existence selektoru není důkaz druhého aktivního menu. Podobně styl gb-vydani nezapojí připravenou, nyní neimportovanou komponentu Vydani.

## Evidence

Tři celé vlastní soubory a volající byly přečtené; PostCSS je parsoval bez chyby. Byly zachycené media, keyframes, custom properties a všechny deklarace s umístěním. Nespouštěl se CSS engine, browser, render, přístupnost, kontrast, zoom, zařízení nebo klinická kontrola. Šestnáct logických rodin zůstává v referenci; osm rodin global.css má nový přezkum. 20 nových tvrzení porovnalo aktuální CSS AST a zdroj details, bez computed styles nebo browseru. [Aktuální rozsah](../vyvoj/overeni-dokumentace.md#overeni-web2-menu-035-20261023).

## Současné obsahové a stylové kontrakty 0.37

Společné tlačítko má min-height 46 px a border 1.5 px; vnořené Info bloky v gb-vic nemají další vnitřní boční odsazení a první přímé `h2` se skrývá. Krátký příběh přebírá základní sloupce s textem 17 px/max 60 ch, dveře uvnitř Sekce mají odstup 22 px. Staré gb-vice a konkurenční přímé navigační selektory byly odstraněny; jde o jinou rodinu než stále existující staré gb-oblast-rozbal. Nových šest CSS kontraktů je částí 13 případů [aktuálního obsahu](web2-obsah037.md); předchozích 20 se neopakovalo a jejich původní snímek se nevydává za nově vykreslený výsledek.
