# Nabídka Obsah, podcast a popis jídla na webu

[Web jako celek](informacni-web.md) · [Návod návštěvníka](../uzivatel/informacni-web.md) · [Reference](../reference/web/obsah-podcast-jidlo.md) · [Konfigurace](../reference/web/konfigurace-a-soubory.md) · [Vydání](../zmeny/vydani.md)

Samostatný informační web vysvětluje projekt lidem, kteří aplikaci ještě nemají. Zde popsané části jsou statický obsah sestavený Astrem a malá obsluha nabídky. Nevytvářejí jídlo, návrh dávky, přihlášení ChatGPT ani propojení se zdravotním serverem. Platnost zdrojů a doložené nasazení se posuzují odděleně podle matice vydání.

## Jak se hlavní stránka skládá

Index vloží společný layout, úvodní lištu s kotvami a prezentační obsah. Po kompatibilitě a příběhu následuje Podcast a JidloDavka. Tři velké karty a třináct malých představují šestnáct oblastí; první čtyři malé jsou viditelné, dalších devět patří do rozbalení. Štítek a vysvětlující tlačítko jsou volitelné v obou částech. Karta Jídlo s AI otevírá dlg-ai přes existující skript galerie.js.

Základní požadavky mají tři skupiny: CGM, Android a vlastní server. Dvě další skupiny představují volitelné pero a nositelná zařízení. Filtr rozděluje pevná data podle potreba; prohlížeč žádné připojené zařízení nezkoumá. U položek zařízení má pouze stav ne křížek; ano i info mají znak zaškrtnutí, zatímco jejich CSS třída zůstává rozdílná.

## Plovoucí Obsah

Lista má prop kotvy s výchozí hodnotou false. S false vloží logo. Při true přidá horní navigaci, details se summary Obsah a menu.js. Do šířky 1080 px CSS ukáže pevné tlačítko vpravo dole a skryje horní odkazy kromě výzvy k novinkám. Panel je nad tlačítkem, má omezenou šířku a maximálně 70 vh s vlastním svislým posuvem. Pro tisk je skrytý.

Obsah nabízí kompatibilitu, příběh, podmíněný podcast, jídlo a dávku, schopnosti, ukázky, zamýšlený způsob distribuce, otevřená omezení, novinky projektu, nápady do budoucna, pomoc, otázky a odběr novinek. Horní navigace má kratší výběr; oba seznamy nejsou totožné.

Nativní details zajistí otevření a zavření i bez skriptu. Původní menu.js provede jeden querySelector a připojí události pouze tehdy, pokud nabídku najde. Klepnutí na existující odkaz odstraní open bez preventDefault, takže běžný přechod na kotvu zůstává prohlížeči. Escape zavře otevřenou nabídku a zaměří summary, pokud existuje. Kliknutí mimo podstrom nabídku zavře bez nuceného přesunu focusu. Ostatní klávesy a kliknutí uvnitř mimo odkaz nic nemění.

Skript nevytváří modal, zámek posouvání ani focus trap. Odkazy vložené později nemají vlastní zavírací listener. S více nabídkami by obsloužil jen první. To odpovídá dnešní statické stránce; při budoucím dynamickém nahrazování obsahu by bylo třeba posoudit inicializaci a odpojení listenerů znovu.

## Podcast a jeho média

PODCAST_URL řídí přítomnost podcastové části, úvodní karty i kotvy Obsahu při sestavení. PODCAST_NAZEV je viditelný nadpis. PODCAST_VIDEO_URL přidá druhé tlačítko pro video uvnitř již povolené podcastové části; samo zapnuté video s prázdným hlavním URL tuto část nezobrazí. Změna nastavení vyžaduje nové sestavení a nasazení HTML.

Podcast.astro hledá eager globem soubor podcast v podporovaných obrazových příponách a vezme první Object.values výsledek. Při více kandidátech není zvlášť deklarovaná přednost přípony. Nenalezená fotografie skryje figure, zbytek podcastu zůstane. Astro Image dostane šířky 480, 760 a 1100, odpovídající sizes, alt text a odkazovaný popisek Foto: Diabetes podcast. Zdrojový komentář zaznamenává svolení autora; dokumentační kontrola nezávisle neověřovala oprávnění a neotevírala obrázek.

Tlačítka Poslechnout díl a Video na YouTube jsou odkazy s target=_blank a rel=noopener. Web nevkládá iframe, audio ani video přehrávač. Dekorativní vlna má 28 sloupků s cyklem sedmi výšek a aria-hidden; není závislá na skutečném zvuku. Zda cílová služba zpřístupňuje obsah konkrétnímu návštěvníkovi, neřeší zdroj webu.

## Od jídla k návrhu dávky

JidloDavka je čistá šablona se třemi kroky: určení sacharidů z katalogu, ručně nebo přes AI; aplikací vypočtený návrh; uchování souvislostí. Uvádí ICR, ISF, IOB, cíl a historii. Sama nevykonává žádný z těchto výpočtů. Odkaz Ukázka na skutečném jídle vede na #priklad, jehož dostupnost závisí na vložené galerii a jejích aktivech.

Pro skutečné použití jsou rozhodující návody [Jídlo s AI](../uzivatel/jidlo-s-ai.md), [kontrola odhadu](../uzivatel/kontrola-odhadu-ai.md), [ruční jídlo](../uzivatel/jidlo-bez-katalogu.md) a [karta návrhu](../uzivatel/karta-navrhu.md). Veřejný stručný popis nelze chápat jako úplný kontrakt:

- Předběžná místní nabídka podobných jídel je u textu bez fotografie. Fotografie tuto úvodní větev přeskočí.
- Potvrzení sacharidů ukládá výskyt jídla; katalogová předloha je samostatná volba, v AI kontrole předem zapnutá a v ručním formuláři vypnutá. Může selhat nezávisle na uloženém výskytu.
- Nabídka karty dávky závisí na připojení, času a dalších kontrolách. Potvrzení odhadu nezaručuje okamžité zobrazení použitelného návrhu.
- Aplikace k dotazu automaticky nepřipojuje glykémii a inzulinové dávky. Uživatelský text nebo fotografie však nejsou obsahem automaticky očištěny od libovolných zdravotních údajů. Režim jídla přidává vybrané názvy katalogu.
- Místní limit dotazů má klouzavé okno 24 hodin; formulace za den není kalendářní půlnoc. Konkrétní podmínky poskytovatele nejsou ověřeny pouhým textem této stránky.

AI řádek na kartě označuje původ potvrzených sacharidů. Výpočetní payload se kvůli němu nemění. Klinickou vhodnost návrhu ani správnost sacharidů webová prezentace nedokládá.

## Novinky, historie a údaje o vývoji

Sekce #vyvoj-projektu obsahuje redakčně zapsané novinky s daty a rozbalenou historií po měsících. Nečte živě Git ani server. Uvedený měsíc shrnuje práci; není přesným důkazem první instalace každé zmíněné schopnosti. Totéž platí pro plánovaný termín veřejné verze. Nejnovější pevná položka je nyní z 23. října 2026 o ciferníku Garmin; popisuje trend, tříhodinový graf, IOB a čas poslední rychlé dávky, data z mini-aplikace a upozornění ponechaná telefonu. Stejné doplnění je v kopii CoJeNoveho webu2, kde má také vlastní kotvu novinka-2026-10-23.

Vyvoj používá jediné pole cisla ve dvou zobrazeních. Hodnoty přes 1 180 změn, přes 11 000 testů, čtyři části a přes 20 auditů mají společnou poznámku k 16. říjnu. Dokumentace ověřila, že je tento text ve zdroji; tyto počty nepřičítá ke svým vykonaným kontrolám a nevydává je za důkaz bezchybnosti nebo klinické validace.

## Budoucí nápady

Sekce #napady je samostatný statický obsah pod nadpisem Nápady na rozšíření do budoucna. Nyní obsahuje osm směrů: přehled dosud vstřebávaných sacharidů COB, souvislosti tuků/bílkovin, ketony, pohyb/sport, další zařízení, dobrovolné sdílení, rodičovskou verzi a iPhone. Ciferník Garmin je popsán v současné Garmin dlaždici a v novince z 23. října. Text novinky uvádí používání u autora a odlišuje ciferník od alarmu. Změna webového popisu sama nedokládá veřejné nasazení webu nebo fyzickou instalaci ciferníku. Zbývající nápady jsou výslovně bez slibu pořadí či termínu; nejde o registraci jejich funkcí v aplikaci.

Položka plovoucího Obsahu #napady je za novinkami projektu a před pomocí, nezávisle na podmíněném podcastu. Nadpis má vlastní napady-h a sekce na něj odkazuje aria-labelledby. Tlačítko Napsat nápad je mailto s předmětem Nápad pro GlucoBite. Otevře poštovní aplikaci; web žádný formulář nápadu, zdravotní záznam nebo síťový požadavek do backendu nevytváří. Záměr budoucího rozšíření sám nepřebíjí stav jednotlivých implementací v této příručce.

## Rozvržení a sdílení

Podcast přechází při šířce do 860 px do jednoho sloupce; kroky jídla při 980 px pod sebe s otočením šipek. Novinky a měsíční historie při 560 px skládají datum nad text. Omezení pohybu se řídí společnými pravidly CSS. Jde o zjištěná pravidla, nikoli ověřenou čitelnost na všech zařízeních.

Zaklad vytváří canonical a sociální metadata z Astro.site a cesty. Obraz pro sdílení má URL /og.png?v=2. Verze v URL mění klíč odkazu, ale sama negarantuje okamžité obnovení již uložených náhledů externích služeb. Obrázkové bajty ani zveřejněný náhled nebyly v tomto přezkumu kontrolovány.

## Rozsah ověření

Původní menu.js prošlo 23 kontrolami s výslovným paměťovým DOM a řízenými událostmi. Dalších 13 kontrol prověřilo původní datové výrazy, statické kotvy, rozdělení karet a zdrojové vazby. Parser zpracoval současné šablony bez diagnostiky. Nebyl spuštěn Astro build, prohlížečový render, živý odběr, externí přehrávání ani audit přístupnosti. Případné chybějící obrázky či skutečné chování nativních prvků musí potvrdit samostatný publikační průchod.


Nový přezkum celé šablony a nabídky používá AST porovnání a původní inicializátor menu s oběma stavy podcastu. Nová sekce se nepovažuje za prověřené rozšíření zdravotních funkcí. [Přesný rozsah](../vyvoj/overeni-dokumentace.md#overeni-web-tri-zmeny-20261023).
