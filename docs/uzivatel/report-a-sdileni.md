# Report pro lékaře a vydané odkazy

[Uživatelská příručka](README.md) · [Účet a export osobních dat](ucet-a-data.md) · [Jak vzniká report](../technika/reporty.md)

Report shrnuje záznamy uložené na serveru. V aplikaci otevřete **Export pro lékaře**, vyberte **14, 30 nebo 90 dní** a stiskněte **Načíst náhled**. Samotné otevření obrazovky report nepočítá. Výchozí období je 14 dní; změna období dosavadní náhled odstraní.

## Příprava a vytvoření

1. Otevřete **Menu → Export pro lékaře**. Dokončete synchronizaci telefonu a používaných zařízení. Pokud dávky získáváte z pera, načtěte jeho paměť; ověřte také záznamy jídel. Report nedokáže poznat událost, která dosud nebyla zaznamenána nebo odeslána.
2. Načtěte náhled. Uvidíte úplnost dat, počet dnů s daty, základní CGM hodnoty a případná upozornění. Zelená ikona u úplnosti znamená dosažení hranice 70 % v tomto ukazateli; nepotvrzuje úplnost jídel, dávkování ani klinickou správnost zprávy. Nulový počet použitelných dnů vyvolá zvláštní upozornění.
3. Zvolte **Vygenerovat report**. Přípravný dialog ukáže období. Rozhodující je časová zóna profilu na serveru: základní období končí začátkem dneška. Některé doplňkové analýzy mají odlišné okno popsané níže. Když se údaje o období nepodaří načíst, dialog použije orientační údaj vypočtený telefonem; skutečné období potom ověřte v reportu.
4. Přečtěte upozornění na sdílení. **Kdokoli s odkazem může po dobu jeho platnosti zobrazit zdravotní údaje bez přihlášení.** Tlačítko **Rozumím, vytvořit odkaz** potvrzuje právě tento úkon. Zavření dialogu odkaz nevytvoří.
5. Pokud některý zdroj označený jako nepoužívaný stále obsahuje data v období, aplikace nabídne jejich zahrnutí nebo vynechání. Volba se vztahuje k tomuto reportovému odkazu; nemění připojení zdroje, jeho historii ani nastavení ostatních reportů. Při chybě přípravného dotazu se tento dialog nemusí objevit a výchozí postup data zahrnuje.
6. Po vytvoření můžete report otevřít v prohlížeči nebo odkaz předat přes systémové sdílení. Zkontrolujte příjemce v aplikaci, kterou pro sdílení vyberete. Pouhé vytvoření odkazu jej samo lékaři neodešle. Když je adresa serveru soukromá, ukáže novější aplikace upozornění, že se k odkazu lékař nejspíš nedostane ([oddíl níže](#dosah-odkazu)).

Ukazatele procent při načítání náhledu a vytváření odkazu v telefonu jsou časová animace, která se zastaví nejvýše na 95 % do dokončení odpovědi. Nejde o měření skutečného podílu hotového výpočtu. Server může při prvním otevření odkazu ještě připravovat HTML a grafy; stránka průběh sleduje a obnoví se sama.

<a id="dosah-odkazu"></a>
## Když se lékař k odkazu nedostane

**Dostupnost:** v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) (u majitele od 7. 12. 2026); kontrola upozornění na telefonu podle projektu ještě čeká. Předchozí APK 1.44.0+58 toto upozornění nemá.

Odkaz na report staví server z nastavení `PUBLIC_BASE_URL`, a když ho správce nevyplnil, z adresy, přes kterou se telefon připojil. Lékař odkaz otevře jen tehdy, když je ta adresa dosažitelná z internetu. Po vytvoření odkazu proto aplikace v nabídce **Report vygenerován** odhadne podle tvaru adresy, kam odkaz dosáhne. V těchto případech ukáže upozornění **Lékař se k odkazu nejspíš nedostane**:

| Adresa v odkazu | Důvod v upozornění |
|---|---|
| Tailscale (`100.64.0.0/10`, `fd7a:115c:a1e0::/48`) | Odkaz otevře jen zařízení přihlášené ve vaší síti Tailscale. |
| Jméno končící `.ts.net` | Lékař mimo vaši síť Tailscale odkaz neotevře, pokud nemáte zapnutý Tailscale Funnel. |
| Domácí nebo místní síť (`192.168.x.x`, `10.x.x.x`, `172.16–31.x.x`, `localhost`, `.local`, `.lan`, `.home`, jméno bez tečky…) | Odkaz otevře jen zařízení ve stejné síti. |
| Odkaz bez adresy serveru | Správce nenastavil veřejnou adresu, takže lékař odkaz sám neotevře. |

Upozornění je jen odhad. Aplikace nic nezkouší přes internet a odkaz neblokuje: můžete ho dál otevřít i sdílet (lékař může být ve stejné síti). U veřejné adresy se upozornění neukáže, i když by ve skutečnosti dosažitelná nebyla.

Pošlete lékaři raději PDF. Otevřete report v prohlížeči, klepněte na **Tisknout / Uložit PDF** (nebo v menu prohlížeče Sdílet → Tisk), jako tiskárnu zvolte **Uložit jako PDF**, zkontrolujte, že PDF obsahuje grafy, a pošlete ho lékaři e-mailem. Na serveru 1.56.8 a novějším (nasazený je 1.56.11 ze Sestavy 1.0.0, 8. 12. 2026) se grafy do PDF dostanou i při uložení z prohlížeče Chrome v telefonu s Androidem; starší server je tam tiskl jako prázdná místa. Podle zkoušky na telefonu majitele má PDF z telefonu grafy i lékařský souhrn. Se serverem 1.56.8 a 1.56.9 je graf AGP v něm jen asi přes polovinu šířky stránky a pruh s platností odkazu radí i na telefonu „Ctrl+P“ ([Známé problémy](../zmeny/zname-problemy.md)). Server 1.56.10 (nasazený 7. 12. 2026) a beze změny i nasazený server 1.56.11 ze Sestavy 1.0.0 (8. 12. 2026) to mění: pruh radí „tlačítko Tisknout / Uložit PDF vpravo dole“, velké grafy včetně AGP se v PDF z telefonu roztáhnou přes šířku stránky, menší grafy v polovičním sloupci zůstávají jako dřív a dlouhé oddíly se smějí rozdělit mezi stránky, takže je v PDF méně prázdných míst. Ve zkoušce ve Zkušebně (7. 12. 2026, Chrome v emulátoru telefonu) mělo PDF téhož reportu 26 stran místo 33. Na telefonu majitele s nasazeným serverem 1.56.10 se podle changelogu 7. 12. 2026 grafy vytiskly přes šířku stránky a tisk lékařského souhrnu vytiskl jen souhrn. PDF obsahuje vaše zdravotní údaje, posílejte ho jen lékaři. Vlastní PDF aplikace ani server nevyrábí; adresa `/report/<token>/pdf` vrací jen návod na tisk.

Upozornění je ověřené jen čtením zdroje, na telefonu zatím ne. [Reference modulů](../reference/mobile/export-obrazovka.md#dosah-odkazu).

## Když report čeká v prohlížeči

Nechte čekací stránku otevřenou. Ukazuje fázi přípravy a po dokončení sama zobrazí report. Čekání na kapacitu neznamená, že už se počítají vaše data; proto neurčitý ukazatel není měřič procent. Opakované otevírání stejného odkazu výpočet samo neurychlí.

Při dočasném vytížení se stránka doptává méně často. Po více než šesti minutách automatického čekání nabídne ruční obnovení. Pokud vidíte tlačítko **Zkusit znovu**, můžete stránku načíst znovu. Při vypnutém JavaScriptu se čekací stránka obnovuje po několika sekundách. Jestliže odkaz mezitím vypršel nebo byl odvolán, je potřeba platný odkaz; samotné opakování jeho platnost neprodlouží.

## Co platí pro období a uloženou kopii

Odkaz uchovává **počet dnů**, nikoli pevné datum začátku a konce. Při novém sestavení zprávy server použije poslední uzavřené dny podle aktuálního data a zóny profilu. Pozdější synchronizace nebo oprava záznamu se může při dalším otevření projevit. Dočasně může být použita serverová cache.

Přehled zdrojů a zobrazené počty jídel, nocí a dní nositelných zařízení směřují k tomuto uzavřenému období. Některé vlastní analýzy Oury a spánku však stále zahrnují dnešek a mohou mít jiný počet podkladů; také část ukazatelů kvality používá původní širší vstup. Při chybě přepočtu může zůstat původní počet. Proto vždy čtěte počet a období konkrétní sekce, nikoliv pouze hlavní nadpis. Přesné rozdíly popisuje [technická příručka reportu](../technika/reporty.md).

Potřebujete-li uchovat přesnou zprávu z konkrétního dne, otevřete ji a uložte nebo vytiskněte v prohlížeči. Ověřte datum období, čas sestavení, varování a úplnost grafů. V současné implementaci server neposílá hotový PDF soubor: cesta s koncovkou `/pdf` ukazuje pokyny k tisku HTML. Na počítači otevřete report, použijte **Ctrl+P** (na macOS **⌘+P**) a zvolte uložení do PDF. Na telefonu použijte tlačítko **Tisknout / Uložit PDF** nebo tisk z menu prohlížeče. Uloženou kopii už zneplatnění odkazu neodstraní.

## Vydané odkazy

Na spodku obrazovky Export otevřete **Vydané odkazy**. Seznam se získává ze serveru; stažením dolů jej obnovíte. Obsahuje nejvýše posledních 100 dochovaných záznamů. Expirované záznamy server při vytváření dalších odkazů odstraňuje, takže to není úplný dlouhodobý archiv.

| Stav / údaj | Jak mu rozumět a co lze udělat |
|---|---|
| Platný | Server odkaz při posledním načtení seznamu považoval za platný. Zbývající čas je přepočítán podle hodin telefonu. |
| Vypršel | Server již nové otevření nepovolí. Pro další sdílení vytvořte nový odkaz. |
| Zneplatněno | Odkaz byl odvolán. Tuto akci nelze vrátit; lze vytvořit jiný odkaz. |
| Stav neznámý | Telefon nezná hodnotu vrácenou serverem. Neprohlašuje odkaz za platný, ale dovoluje pokus o zneplatnění. |
| Otevřeno / naposledy | Počet evidovaných vydání HTML odpovědi a poslední takový přístup. Nejde o počet různých lidí ani potvrzení, že lékař report přečetl. Opakované otevření může počet zvýšit, chyba evidence jej může podhodnotit. |
| Vynecháno | Zdroje vynechané při vytváření tohoto odkazu. |
| Samotný odkaz z tohoto telefonu nemáme | Server zná jeho stav, ale telefon nemá původní URL. Může jít o jiný telefon, reinstalaci či neúspěšné místní uložení. Odkaz lze stále zneplatnit. |

Přesnou platnost určuje server a aplikace ji po vytvoření ukáže. Výchozí konfigurace serveru je 48 hodin, ale provozovatel ji může změnit. Neodvozujte datum vypršení jen z této příručky.

## Jak zneplatnit odkaz

U příslušné položky zvolte **Zneplatnit**, přečtěte potvrzovací dialog a potvrďte. Po přijetí požadavku se aplikace pokusí seznam znovu načíst. Potvrzení zneplatnění se může ukázat i vedle chyby tohoto obnovení; stav potom ověřte novým úspěšným načtením. Odvolání blokuje následné ověření odkazu; již zobrazenou nebo staženou kopii nevezme příjemci zpět. Požadavek, který už odkaz ověřil a běžel při odvolání, může ještě dokončit odeslání. Nové otevření odkaz ověřuje znovu.

Při chybě akce aplikace zobrazí oznámení. Obnovte seznam a ověřte stav; po výpadku spojení nelze jen z chybového hlášení spolehlivě určit, zda server změnu přijal. Opakované zneplatnění stejného vlastního odkazu je podporováno. Odhlášení z telefonu, ztráta místního URL ani změna jiného souhlasu nenahrazují tuto akci.

## Porovnání dvou zdrojů CGM

Pokud v období souběžně dodávaly data dvě rodiny senzorů a vznikne dost blízkých dvojic měření, report nabídne jejich porovnání. Kladný průměrný rozdíl znamená, že první uvedený zdroj četl v těchto párech výše; záporný znamená vyšší druhý zdroj. Podíl rozporů a neshoda pod 3,9 mmol/L popisují různé situace. Výsledek neurčuje, který senzor má pravdu, a nemění vaši prioritu zdroje ani alarmy.

Chybějící sekce není důkaz shody senzorů: může chybět druhý zdroj, dostatečný souběh nebo dostatek párů; výpočet může být také nedostupný. Přesné podmínky, příklady a význam všech čísel uvádí [porovnání CGM v reportu](../medicina/porovnani-cgm.md).

## Jak číst porovnání a jednotky

V porovnání s předchozím obdobím jsou rozdíly TIR, TBR a GMI vyjádřené v **procentních bodech**. Například zvýšení TIR ze 70,0 % na 72,3 % znamená **+2,3 p. b.** Anglický report používá **+2.3 pp**. Počet hypoglykémií zůstává počtem a rozdíl celkové denní dávky má jednotku U.

Šipka pouze ukazuje směr změny; sama neříká, že je výsledek lepší nebo horší. Text „beze změny“ u TIR/TBR/GMI znamená, že absolutní rozdíl je menší než 0,5 procentního bodu. Je to pravidlo zobrazení, ne potvrzení klinické bezvýznamnosti. Pomlčka může znamenat chybějící podklad; upozornění na jiné měřítko znamená, že předchozí a nynější číslo nemají srovnatelnou definici. U GMI se zvlášť hlídá dostupnost potřebných dat.

„Souvislost (r)“ popisuje vztah dvou ukazatelů v zaznamenaných datech. Například společný výskyt většího počtu kroků a nižší průměrné glykémie sám nepotvrzuje příčinu. Čtěte také počet podkladů a případný interval uvedený u konkrétní analýzy. Jednotky zdrojů rozlišují noci, dny a počty záznamů; správný popisek „14 nocí“ nemění časové okno dané sekce.

Popsaná podoba popisků je obsažena v kontrolovaném zdrojovém snímku. V aktuálním zdroji používají vybraná viditelná desetinná čísla českého reportu čárku; tato změna se týká zápisu, nikoli výpočtu hodnot, dávkových pravidel nebo klinických mezí. Technická anglická větev ponechává tečku, ale veřejná cesta zkoumaného zdroje stále vynucuje češtinu. [Platnost vydání](../zmeny/vydani.md) uvádí poslední doložený provoz; [technický výklad](../technika/report-format-cisel.md) popisuje přesné podmínky, výjimky a rozdíl mezi viditelným textem a strojovou geometrií.

## Neúplný konec příhody a zkrácené tabulky

U délky příhody může být **≥ N min** s dovětkem „konec mimo data“ nebo „konec nepozorován“. Jde o nejméně pozorovanou dobu, ne o přesně známou celkovou délku. V buňce zotavení znamená „bez konce v datech“ nedostupnost potvrzeného konce; pomlčka znamená chybějící údaj. Tyto stavy se nemají číst jako nulová doba zotavení.

Text „Zobrazeno X z Y“ znamená zkrácení tabulky na nejnovější položky. Neříká, že starší položky neexistují. U jídel vyřazených kvůli pokrytí senzorem neznáme srovnatelný výsledek; jejich vynechání není hodnocení „dobré jídlo“. Souvislosti uvedené u hypoglykémie popisují záznamy v okolí události a samy nepotvrzují příčinu.

## Osobní cíl a historie reportů

U TIR vždy přečtěte uvedené rozmezí. Osobní TIR používá váš nastavený cíl, standardní TIR pevně 3,9–10,0 mmol/L. Rozdíl těchto procent sám není chybou. Barva standardního TIR a CV vyjadřuje konkrétní pravidlo aplikace; není celkovým posouzením zdravotního stavu. [Jak fungují barvy](../medicina/report-prahy.md).

Obecná vysvětlivka ADA k HbA1c a glykémii po jídle (PPG) se vztahuje k většině **netěhotných dospělých s diabetem** a nenahrazuje individuální cíl. Report tento dospělý kontext skrývá u dětského zařazení, ale tato konkrétní větev těhotenství neověřuje. Přítomnost věty nebo čáry proto nepotvrzuje osobní vhodnost srovnání ani úplnost data narození; chybějící věk může vést do dospělé větve. [Populace, dostupnost dat a meze vysvětlivek](../medicina/report-klinicke-popisky.md#populace-podkladu-a-brana-zobrazeni).

V historii jsou šipky šedé a říkají pouze směr změny. „Jiná metodika“ nebo „jiný cíl“ znamená, že aplikace tuto dvojici nesrovnává; ne že zmizela původní měření. „Nelze hodnotit“ u standardního TIR neznamená nulu. Řádek je snímek metrik při sestavení reportu, nikoli celý archiv daného dne. [Podrobnosti srovnání](../technika/report-snimky.md).

## CSV a ostatní exporty

Po vytvoření reportu nabídka umožňuje také **Exportovat CGM data (CSV)** a **Exportovat inzulín (CSV)**. Telefon stáhne soubor s přihlášením a nabídne systémové sdílení. CGM CSV obsahuje UTC i místní čas, glykémii v mmol/l a zdroj. Inzulinové CSV přidává dávku v U, typ/název inzulinu, zdroj a případné sériové číslo pera; vynechává smazané dávky a prostřiky.

**CSV používá klouzavé období od okamžiku stažení o zvolený počet dnů zpět.** Není totožné s uzavřenými kalendářními dny HTML reportu a CGM CSV neprovádí stejné omezení na zvolenou rodinu senzoru. Rozdíl počtu řádků nebo průměru tedy sám o sobě neznamená chybu reportu. Tyto dva CSV soubory nejsou úplná záloha účtu; tu popisuje [export osobních dat](ucet-a-data.md).

## Když něco nefunguje

| Situace | Další krok |
|---|---|
| Náhled hlásí chybu | Zkontrolujte připojení a přihlášení, použijte **Zkusit znovu**. Pro příjem odpovědi má tento požadavek nastavený limit pět minut; nejde o záruku celkové doby úkonu. |
| Náhled ukazuje málo dat | Zkontrolujte zdroj CGM a synchronizaci. Chybějící dny nelze doplnit změnou barev nebo opakovaným vytvořením odkazu. |
| Prohlížeč připravuje report | Nechte stránku dokončit. Je-li server vytížený, může nejprve čekat na kapacitu. Odhad času není záruka. |
| Odkaz není nalezen | Může být chybný, expirovaný nebo odvolaný. Tyto důvody se příjemci nerozlišují. V aplikaci ověřte seznam a případně vytvořte nový odkaz. |
| Opakované časové chyby nebo chyba serveru | Zkuste později; správci předejte čas chyby a zvolený rozsah, nikoli veřejný token do běžného logu. |
| Po přerušení vytváření nevidíte výsledek | Prohlédněte Vydané odkazy. Server mohl odkaz vytvořit ještě před ztrátou odpovědi; další pokus vytváří další odkaz. |

**ID:** U-REPORT-01. **Vlastník oblasti:** mobil / reporty. **Stav:** ověřeno čtením UI, repository, tokenových a exportních cest; průchod na telefonu neproveden. **Vydání:** [evidence vydání](../zmeny/vydani.md). **Implementace:** `ExportPage`, `VydaneOdkazyPage`, `VydaneOdkazyRepository`, `generate_report`, `get_html_report`, `get_pdf_report`, `list_report_tokens`, `revoke_report_token`.

## Jak číst kvalitu dat a chybějící zdroje

Kvalita dat porovnává každý den s nejbohatším dnem stejného zdroje ve vybraném období.100 % proto není potvrzení nepřetržitého nošení ani úplnosti všech měření. Jinak vybrané období může změnit i procento pro stejný den. Chybějící den snižuje výsledek; zdroj, který nepoužíváte a nemá v období data, se do průměru nezahrne. [Příklad a přesná pravidla](../medicina/kvalita-dat-wearables.md).

Rozlišujte připojení bez dat, nepoužívaný zdroj a zdroj vynechaný na vaše přání. Pokud úvodní souhrnná věta působí nejasně, čtěte také konkrétní stav a vysvětlení vynechání. Současný souhrn může začít větou o nepoužívání i v případě připojeného zdroje bez dat; [registr](../technika/registr-wearables.md) toto omezení popisuje.

Podrobný [návod pro pohybové aktivity](aktivity-v-reportu.md) vysvětluje jednotlivé sloupce i současná omezení: jiné pravidlo nízkých hodnot, „bez dat“ i při jednom bodu, noční součet a tabulku nejvýše dvaceti aktivit.

Report pro lékaře se nyní zobrazuje vždy česky, včetně čekacích a chybových zpráv. Změna jazyka telefonu, profilu ani prohlížeče jej nepřepne do angličtiny; anglické reportové texty čekají na odbornou revizi. Datum konce platnosti se zobrazuje v zóně vlastníka, při nedostupné zóně v Europe/Prague. Zbývající čas ukazuje celé minuty: text 0 minut může znamenat poslední necelou minutu před expirací. Počet otevření není počet různých osob ani potvrzení přečtení. [Podrobná pravidla přístupu a času](../technika/report-vstupy.md).

## Jak číst dávky a souvislosti

U souběhu dávek si přečtěte také počet dávek se známým a neznámým aktivním inzulinem. Text „málo dat“ znamená nedostatek podkladů pro běžné procento; není to nula událostí. U korelace sledujte interval i počet dní či nocí, ne pouze znaménko r. Označení souvislosti nevysvětluje příčinu. U vzestupu po hypoglykémii může hlavní a vedlejší procento používat jinou horní mez; popisky ukazují kterou. [Význam čísel a podmínky zobrazení](../medicina/report-souvislosti.md).

## Vynechaný zdroj a chybějící data

Jednorázové vynechání zařízení ze zprávy není jeho odpojení. Zpráva je má výslovně označit. Současný náhradní box některých sekcí může k tomuto označení připojit nepřesnou větu, že zařízení nepoužíváte; rozhodující pro význam je výslovné oznámení vynechání a přehled zdrojů. [Podmínky a známé omezení](../technika/report-dostupnost.md).

## Čtení barevných částí dne a mapy

Semafor části dne může hlásit, že nelze hodnotit, i když jednotlivá měření existují: potřebuje dostatečně pokryté období. Malá mapa má jiné seskupení a počítá měření. Při vlastní horní mezi odlišné od 10,0 mmol/L současná malá mapa nezobrazuje žluté zvýraznění vysokých hodnot, ale zelenou stále označuje V cíli. Samotnou zelenou proto nečtěte jako potvrzení splnění všech cílů; porovnejte číselné podíly a jejich meze. [Přesná pravidla a ověřený příklad](../medicina/report-semafory.md).

## Malý profil AGP v lékařském souhrnu

AGP skládá více dní do společného profilu. V současné malé SVG podobě může čára překlenout chybějící úsek; nepovažujte ji proto za důkaz měření v každém okamžiku. Číselný Medián pod miniaturou je průměrem mediánů zobrazených časových slotů a nemusí odpovídat mediánu všech měření. [Význam a ověřené příklady](../technika/report-grafy.md).

## Jak číst řádky příhod

Pomlčka znamená neznámý údaj a může zůstat i vedle známé starší hodnoty IOB. Značka dolní meze délky říká, že konec epizody nebyl v dostupných datech zachycen. Sloupec Souvislost popisuje záznamy v okolí příhody; sám nepotvrzuje její příčinu. [Podrobný výklad tabulek](../technika/report-tabulky-prihod.md).

## Souhrny opakovaných jídel

„Nejméně / nejvíce inzulinu na porci“ popisuje záznamy, ne vhodnost jídla. BVI ukazuje rozptyl absolutních dávek stejného názvu; nezohledňuje odlišné porce a jeho vytištěná dvojice není doporučením dávky. [Jak souhrny vznikají a co znamenají](../technika/report-souhrnne-panely.md).

## Otevření lékařského souhrnu a čtení na telefonu

V úvodu hotové zprávy zvolte **Zobrazit lékařský souhrn**. Stránka se přesune ke kompaktní podobě; stejné tlačítko ji zase skryje. Pro vytištění této části použijte její tiskovou volbu. Běžné **Tisknout / Uložit PDF** tiskne hlavní zprávu a souhrn při něm vynechává. Text „2 strany A4“ není zárukou stejného počtu stran při každém nastavení tiskárny.

Na úzkém displeji pokračují některé úvodní ukazatele vpravo mimo první pohled. Zkontrolujte i vodorovně posunutou část nebo otevřete report na širším displeji; neviditelná karta neznamená nulovou hodnotu. Se serverem 1.56.8 a novějším se do strany posouvá jen obsah zprávy a tlačítko **Tisknout / Uložit PDF** zůstává na obrazovce. Hodinová mapa má navíc vlastní posouvání a tlačítka průměru a variability. [Výklad ovládání, snímek a meze ověření](../technika/report-vykresleni-a-ovladani.md).

## Rady podle používaných zařízení

Ve zdrojovém mobilu 1.32.0+46 se přípravný dialog přizpůsobuje uložené volbě. Bez vybraného nebo evidovaného pera připomene **Zkontrolujte zapsané dávky**; jinak nabídne kontrolu načtení pera. Garmin připomíná jen při výslovné volbě jeho používání. Když nastavení nelze přečíst, mohou se zobrazit obě obecné rady. Jejich přítomnost ani absence nepotvrzuje skutečně dokončenou synchronizaci. Zkontrolujte vlastní záznamy a potom případně potvrďte **Rozumím, vytvořit odkaz**. [Podrobná pravidla](../technika/pruvodce-a-stavove-texty.md#rady-před-reportem).

## Na co myslet během vytváření a stahování

Upozornění na nulový počet dnů s daty samo tlačítko generování nezakáže. Před předáním proto zkontrolujte, zda zpráva skutečně obsahuje potřebné podklady. Při přípravě ponechte zvolený rozsah a vyčkejte na dokončení; opakovaná akce může vytvořit další odkaz.

Pokud animace skončí a žádná nabídka ani chyba se neukáže, zkontrolujte **Vydané odkazy** a připojení. Současná aplikace totiž neumí zvlášť vysvětlit odpověď, v níž chybí samotné URL. Samotné zavření obrazovky také nezaručuje zrušení již odeslaného požadavku nebo stahování CSV.

Při stahování CSV neměňte rozsah dnů a před sdílením ověřte obsah souboru. Název může při změně rozsahu během čekání odpovídat pozdější volbě. Systémová nabídka sdílení se může objevit i po odchodu z exportu. Akce **Sdílet odkaz** otevírá systémové sdílení; podtitul „Zkopírovat URL“ zde neznamená, že se odkaz už uložil do schránky.

Platnost v nabídce je jednorázový údaj podle hodin telefonu, nikoli živý odpočet. „0 min“ může být poslední necelá minuta. Chybějící datum serveru aplikace označí jako omezenou platnost bez konkrétního času. [Technické podmínky a rozsah ověření](../technika/export-obrazovka.md).

## Nejistý výsledek zneplatnění a chybějící URL

Po chybě zneplatnění obnovte **Vydané odkazy** a ověřte stav. Hláška „platí dál“ může být pouze náhradním textem při ztracené odpovědi; sama neprokazuje, že server úkon neprovedl. Pokud po zprávě o úspěchu vidíte zároveň chybu načtení seznamu, odvolání a obnova jsou dva různé kroky — seznam obnovte znovu.

Místní URL se může ztratit také při chybě úložiště nebo souběžném ukládání, přestože server dál zná záznam odkazu. To neznamená zneplatnění. Aktivní položku bez místního URL lze stále zneplatnit; potřebujete-li ji znovu sdílet a původní adresu nemáte jinde bezpečně uloženou, vytvořte nový odkaz.

Text „Zatím nikdo neotevřel“ ani prázdný seznam nepovažujte za dlouhodobý audit přístupů. Server uchovává omezený seznam a při neúplné odpovědi může mobil chybějící údaj zobrazit jako nulu. [Podrobnosti správy odkazů](../technika/vydane-odkazy.md).


## Proč může stejný report ukázat různý počet údajů

Úvodní zjištění mají místo nejvýše pro tři položky a body k diskusi pro šest. Další podklady mohou zůstat v podrobných sekcích. Lékařský souhrn má vlastní výběr tabulek; nemusí zobrazit stejné řádky jako dlouhá stránka. Každá analýza také potřebuje jiný počet dní, jídel či měření. Prázdný graf nebo chybějící řádek proto sám neznamená nulový výsledek. Čtěte místní důvod a stav zdroje. [Podmínky sestavení jednotlivých částí](../technika/report-skladani.md).


## Přijato a skutečně podáno

Údaj **Přijato vs. skutečně podáno** porovnává přijatou hodnotu z kalkulačky s doloženým podáním. Neznámé podání není nula ani shoda. Je to jiný rozdíl než změna navržené dávky při potvrzení. Podrobný seznam může být zkrácený na 20 položek, zatímco souhrn počítá všechny způsobilé řádky. Rozdíly jsou zaokrouhlené na jedno místo; textová nula proto nemusí znamenat totožnost původních čísel. [Význam a příklad](../technika/report-cas-a-podane-davky.md).


## Který senzor report zahrnul

Při výměně senzoru může report používat postupně různé zdroje; při souběhu vybírá pro konkrétní časovou část jednoho vlastníka. Součet všech načtených bodů obou senzorů proto nemusí být počtem bodů reportu. Časové pokrytí, řídká data a počet dnů s dostatkem dat jsou různé údaje. Vysoké pokrytí samo neznamená stejně hustá měření po celé období.

Pokud krátký nový úsek senzoru v reportu chybí, porovnej uvedené období a zdroje s historií. Report má doložené omezení krátkého koncového předání a výběru před filtrem kvality; samotná mezera v reportu neprokazuje zastavení příjmu či alarmů. Při porovnání s jinou obrazovkou nejprve sjednoť období a zahrnuté zdroje. [Srozumitelný výklad a přesné příklady](../technika/report-cgm-vyber-a-pokryti.md).


## Podíly a počty událostí v části dne

V bloku dne odlišuj procento času pod či nad mezí, počet začátků událostí a dostupnost dat. Počet událostí sám neurčuje barvu; málo dat není příznivý výsledek. Osobní horní mez mění doplňkový osobní podíl, standardní hyperglykemický semafor vychází z pevných mezí. [Přesný význam polí](../technika/report-numerika-a-bloky.md).


## Zotavení a týden měření

Současný souhrn zotavení začíná začátkem epizody a končí prvním bodem návratu, který data následně potvrdila. Bez pozorovaného konce je doba neznámá a nevstupuje do průměru. Není to starší údaj od nejnižší hodnoty ke dvěma návratovým měřením.

Frekvence je přepočtená na týden času zastoupeného CGM. Pod 72 hodin měření nebo 20% pokrytí se neuvádí; mezi datovým minimem a 70% pokrytím je orientační. Zaokrouhlené popisky se mohou zdát na hranici, zatímco příznak vychází z přesnějšího podkladu. Neznámá frekvence není nula a počet L2 není vždy počtem řádků obecné tabulky s označením L2. [Příklady a přesný význam](../technika/report-epizody-zotaveni-frekvence.md).


## Ranní vzestup a probuzení

Ranní popis porovnává průměr krajních čtvrthodin zvoleného okna. Jeho délka neprokazuje souvislé měření uvnitř a den se posuzuje podle zaznamenaných událostí. Doplňkový text „od probuzení do prvního jídla“ má doložené omezení: současný výpočet může skončit i rychlou dávkou či záchrannými sacharidy. Při čtení podúdaje proto neodvozuj automaticky, že právě přišlo jídlo. [Okna, známé meze a příklad](../technika/report-oura-a-rano.md).


## Proč souhrnná karta může chybět

Výpočet podkladu, vytvoření karty a zobrazení v hlavním boxu mají různá pravidla. Hodinový seznam může obsahovat více položek, než kolik jich karta vypíše; nejisté korelace mohou být v odděleném sledovaném přehledu. Absence karty není obecné potvrzení, že jev nebo souvislost nejsou přítomné.

Při porovnávání stresové korelace se zbytkem reportu ber v úvahu její časovou mez: současná cesta nemá stejný horní konec a může přidat další dostatečně pokrytou část dne. [Přesná pravidla a doložené meze](../technika/report-vzorce-a-stres.md).


## Jak číst dvě Wellness skóre

Souhrnné číslo za období a denní sloupce nejsou stejná metoda. Souhrn používá CGM a dostupné Oura složky; denní skóre CGM a dostupné Garmin složky. Změna sestavy může změnit číslo bez změny glykémií. Jde o vlastní experimentální ukazatele a nejsou podkladem k samostatné změně léčby. [Srozumitelný výklad a modelové příklady](../medicina/wellness.md).

Šedé „nevyhodnoceno“ znamená nedostatečnou datovou bránu. Chybějící souhrnný box sám nestačí k určení příčiny: současná podmínka skryje také platnou nulu. Denní „bez hodnocení“ není nula a den bez CGM může v seznamu úplně chybět. Označený den není totéž co nízké skóre. Na dni změny času se denní dostupnost navíc může lišit od jiných počtů dnů s daty; [podrobnosti aktuálního chování](../technika/report-wellness.md).


## Omezení údajů o spánku a Body Battery

Při porovnání spánkových částí kontroluj nejen počet nocí, ale také zdroj a význam čísla. Korelace hlubokého spánku dnes nemusí převzít stejnou volbu zdroje jako přehled fází. Nulové REM či lehký spánek mohou v současném průměru pocházet i z chybějící fáze, pokud byla hluboká fáze známá. Tyto nuly proto samy neprokazují naměřenou nepřítomnost dané fáze.

Údaj Body Battery před hypo se počítá jen z epizod, které se podařilo spárovat s BB. Když žádná hypo nebyla, není chybějící analýza problémem sběru z hodinek. [Příklady, výběr zdrojů a doložené meze](../technika/report-spanek-bb.md).


## Jak se čtou další údaje z hodinek a prstenu

U klidového tepu sleduj uvedený zdroj a počet jeho dnů: hlavní číslo se nepočítá smícháním všech zařízení. Dechová „baseline“ používá starší dostupná pozorování a poslední tři hodnoty; při výpadcích nejde nutně o poslední tři kalendářní dny. Neznámé porovnání není výsledek „v pořádku“.

Saturace může zůstat bez průměru kvůli malému počtu měření. Současné zobrazení při zároveň dostupném dechu její vysvětlující upozornění může vynechat. Při chybě nepovinné části se v kvalitě reportu eviduje třída selhání; to je jiný stav než běžně chybějící data. [Přesná pravidla a příklady](../technika/report-aktivita-dech-tep.md).


## Jak číst týdenní vzorce a aktivní dny

„N ze 7 dnů týdne“ u vzorce znamená zastoupené typy dnů týdne, například pondělí a středu; není to počet hypo epizod. Stabilní okno znamená nízkou proměnlivost buněk, nikoli automaticky hodnoty v cíli. Obecný vzorec nad 9 a shluk nad osobním cílem mají různé prahy.

U údajů po aktivitě rozlišuj všechny aktivní dny, dny s alespoň jedním CGM bodem v okně a dny s vysokým bodem. Výpočet nezná přesný čas konkrétního cvičení. Popisek „průměr kroků 30d“ navíc dnes není dokladem pevného třicetidenního výběru. [Příklady a přesná pravidla](../technika/report-heatmap-aktivita.md).


## Různé noční intervaly a dávka na dávku

Noční podíl po pozdním jídle, korelace a karta nočních epizod mají jiné hranice a jiné počty. Nejde o tři názvy stejného čísla. Jídelní okno navíc popisuje zaznamenaná jídla; krátký výsledek sám neprokazuje úplný režim. U korelace při malém počtu vyčištěných nocí současný report může tvrdit vyloučení korekcí, přestože výpočet použil původní data.

U dávky na dávku se procento týká jen dávek se známým IOB. Chybějící IOB není nula. Zobrazených nejstarších 20 událostí nemusí obsahovat celkové maximum ze všech událostí. [Příklady, hranice a omezení](../technika/report-jidlo-noc-stacking.md).


## Proč se rescue záznam může objevit jen v některé části reportu

Souhrn záchranných sacharidů, přiřazení do hypo tabulky a graf zotavení používají různé podmínky. Známé gramy bez počtu kusů se v současném grafu nezahrnou, i když souhrn gramy zná. Hypo tabulka také může textově zaokrouhlit 1,5 kusu na 2; raw údaj a gramáž zůstávají oddělené.

Původ „potvrzené“ znamená potvrzení uživatelem, nikoli nezávislé měření. Odhadovaný součet nemusí mít ve všech cestách stejný převod neznámé jednotky. Časová blízkost záznamu a epizody sama nepotvrzuje příčinu zotavení. [Příklady a přesné meze](../technika/report-rescue.md).


## Jak rozlišit vysokou epizodu a vzestup po hypo

Vysoká epizoda vyžaduje časové potvrzení. Ukazatel vzestupu po hypo může započítat už jediný bod ve svém následném okně; nepřítomnost dalších dat přitom není nula. Čti vždy počet hodnotitelných příhod a počet bez dat. Dnešní report tento výsledek popisuje neutrálně, nepoužívá staré stupně „rizika“.

Časové okno se v kódu odvozuje ze začátku a vážených minut hypo a nemusí přesně začínat potvrzeným zotavením. Také poznámka o téměř shodné osobní mezi nezaručuje stejná procenta. [Příklady, přesná pravidla a doložené meze](../technika/report-tar-rebound.md).


## Jak číst souvislost u vysoké epizody

Kategorie u hyper epizody popisuje zaznamenané okolnosti. „Bez zapsané dávky“ znamená, že výběr nenašel rychlou dávku v daném časovém okně. „Menší dávka na 10 g“ srovnává dávku vůči zaznamenaným sacharidům jiných stejnojmenných jídel; není to pokyn dávku zvýšit.

Report vybírá první splněné pravidlo. Jídlo či dřívější kategorie tak může potlačit zobrazení stresové nebo ranní souvislosti. „Po hypu“ je časové přiřazení, ne důkaz, že právě hypo způsobilo vzestup. [Význam kategorií a přesná okna](../technika/report-tar-souvislosti.md).


## Kandidáti na nezapsané jídlo a orientační ISF

Detekované nezapsané jídlo je kandidát z časových záznamů dávky a CGM, nikoli potvrzení skutečného jídla. Text o stabilitě před dávkou může v dnešním opožděném kritériu vzniknout i bez předchozích dat; příručka tuto mez přiznává. [Výběr a příklad](../technika/report-phantom-jidla.md).

U ISF lze vidět orientační číslo s malým počtem korekcí, které posouzení konkrétní události ještě nepoužije. Čti příznak a počet, ne pouze existenci hodnoty či stav ok. [Přesný rozdíl zobrazení a použitelnosti](../technika/report-isf-auc.md).


## Proč může hypo mít jinou nebo nezjištěnou souvislost

Kategorie se vybírá podle prvního splněného pravidla a dostupných údajů. Neznámý IOB na začátku se nemá číst jako nula ani automaticky nahradit starým číslem. Popisek korekce, pohybu či nočního kontextu sám nepotvrzuje skutečnou příčinu nebo chybu dávky.

Záložní výběr může pracovat už se dvěma CGM body nebo časovou absencí jídla u dávky. Jeho názvy jistoty nejsou vypočítanou pravděpodobností. [Pořadí pravidel, data a meze](../technika/report-hypo-souvislosti.md).


## Večerní páry a údaj nalačno

Večerní dávka a pozdější hypo v reportu znamenají časový pár v limitu podle nastavení účinku dávky, ne potvrzenou příčinu. Počítá se nejvýše jeden pár za den dávky; denní poznámka může existovat i bez souhrnného warningu dvou dnů. [Jak se páruje a odkud je limit](../technika/report-vecerni-parovani.md).

Statistika nalačno je výběr CGM v hodinách 02–05. Dnešní text karty může být přesnější, než dovolují chybějící IOB údaje: do výběru mohou vstoupit body s nedávnou rychlou dávkou, jestliže blízký IOB chybí v zapnutém globálním IOB režimu. Tato příručka proto neslibuje potvrzené lačnění či známou absenci inzulinu. [Podmínky a doložený příklad](../technika/report-nalacno.md).


## Proč odlišovat počet jídel, čas a PPG peak

Podíl contribution v jídelním přehledu je v dnešním výpočtu podíl počtů nad mezí mezi prvními deseti skupinami. Text „celkový čas“ v tooltipu proto není přesnou definicí čísla. PPG zase přebírá vrchol až do 180 minut po jídle, ačkoli karta píše dvě hodiny.

Také 0 minut do peaku může být náhrada při chybějících časových údajích, ne naměřený okamžitý vrchol. [Výběry, příklady a doložené nálezy](../technika/report-korekce-a-jidla.md).


## Jak číst zdroje dat na začátku zprávy

Řádek může ukázat zdroj s počtem, text „data chybí“, nebo být vynechaný, pokud příslušný zdroj nepoužíváte. Počty nemají všude stejný význam: CGM ukazuje zaokrouhlený ekvivalent plně pokrytých dnů, spánek noci a jídla či tlak počty událostí. Oranžová tečka sama neprokazuje poruchu sběru.

Údaj u Body Battery nyní přebírá počet dnů se stresem. Není nezávislým potvrzením, že byla Body Battery měřena každý uvedený den. Tři řádky Oura také přebírají společný počet dnů. [Podrobné vysvětlení jednotlivých řádků](../technika/report-zdroje-a-provenience.md).


## Co znamená jednorázově vynechat zdroj

Vynechání měření ze zprávy neodpojí zařízení, nesmaže jeho data a nezmění trvalou volbu používání zdroje. Omezuje vstup jedné zprávy a příjemce má dostat vysvětlení v přehledu zdrojů. Pokud při zjišťování počtu dnů selže dotaz, může být vysvětlující počet náhradní nula; takový údaj není sám potvrzením, že žádná data nebyla. [Podrobný tok a meze](../technika/report-vynechani-zdroju.md).


## Omezení souhrnného Wellness při řídkém konci období

Pokud má poslední den s čistými CGM daty právě jeden bod, současný report může do Wellness předat váš osobní TIR místo standardního. Může se to projevit i při dostatečném celkovém pokrytí, pokud se osobní cíl liší od 3,9–10,0 mmol/L. Číslo proto nelze vždy chápat jako nezávislé na osobně nastaveném cíli. [Doložené podmínky a syntetický příklad](../technika/report-denni-profily.md#wellness-posledni-den-find673).


## Proč se mohou lišit data zdravotních tabulek

Vývoj tlaku, váhy a HbA1c patří do zvoleného období zprávy. Přehled posledních laboratorních hodnot a měřený HbA1c pro porovnání s GMI se naopak hledají napříč historií. Kontrolujte proto i datum odběru a zdroj. Při shodě data má laboratoř přednost, ale novější profilový údaj může vyhrát nad starším odběrem. [Podrobný výklad](../technika/report-laboratorni-souhrny.md).


## Jak vykládat zaznamenané dávky a jídelní souhrny

Počet dnů bez dávkového záznamu neznamená počet dnů bez podaného inzulinu. Stejně tak průměr jednotlivých dávek v kategorii není průměrem celkového inzulinu na jedno jídlo. U jednotlivých jídel může číselná dávka podle časové blízkosti používat jiné přiřazení než vypsaný řetězec podle uložené vazby. [Příklady a jednotky](../technika/report-jidla-a-parovani-davek.md).

Průzkumné porovnání inzulinu mezi skupinami dnů má vlastní minima a náhradní metodu bez AUC. Samotné číslo neprokazuje příčinu ani neurčuje novou dávku. [Přesný výpočet a podmínky](../technika/report-zaznamy-a-porovnani-inzulinu.md).


## Jak číst úplnost a souhrn asistenta

Úplnost reportu je podíl splněných podmínek dostupnosti. Stoprocentní údaj sám neprokazuje úplnou historii všech dávek a jídel. Nepoužívaný Garmin se do jmenovatele nezahrnuje; chybějící bazál přesto může mít vlastní upozornění. [Přesné podmínky a rozdíl mezi dny s bodem a pokrytými dny](../technika/report-souhrnne-ukazatele.md).

Úspěšnost vyhodnotitelných jídel se počítá z jídelních protokolů a nemusí odpovídat použití asistenta. Neposouditelné jídlo se nepočítá jako neúspěch. Dostupnost sacharidových podkladů v reportu navíc popisuje vybraná katalogová metadata; nezastupuje součet skutečně snědených gramů. [Příklady a stavy bez výsledku](../technika/report-asistent-a-zdroje-vyzivy.md).


## Měsíce, minulé období a GMI

V náhledu exportu se u prázdného nebo krátkého období může ukázat GMI „0,0 %“ nebo číslo z příliš malého počtu měření. „0,0 %“ znamená chybějící data, ne výsledek ([známý problém V14](../zmeny/zname-problemy.md#odhad-gmi-se-může-ukázat-i-bez-dostatku-měření)).

Dlouhodobý měsíční TIR používá pevné rozmezí 3,9–10,0mmol/L. Srovnání předchozího stejně dlouhého období používá osobní cíl reportu. Tyto části proto nemusí mít stejná čísla. Známý měsíční řádek nebo použitelné předchozí období mohou mít přesto neznámé GMI, pokud chybí potřebný počet pokrytých dnů. [Výběr období a příklady](../technika/report-historicka-obdobi.md).


## Rozdíl odkazu a CSV

Odkaz umožňuje pozdější sestavení zprávy; CSV je samostatný textový výpis a používá jiné časové okno a filtry. Zvolených 14 dnů proto automaticky neznamená stejné řádky v obou výstupech. Při změně letního času může být místní čas v CSV dvojznačný; rozliší jej ISO časový sloupec. [Podrobné vysvětlení](../technika/report-csv-presny-kontrakt.md).


## Přesný význam barev, průběhu a akcí

[Přehled čtyř pravidlových karet](../medicina/export-stavy-a-volby.md) vysvětluje zelenou hranici náhledu před zaokrouhlením,časovou animaci procent,dostupné akce podle stavu odkazu a jednorázovou volbu zdrojů. Nabídka Sdílet odkaz používá systémové sdílení;její podtitulek „Zkopírovat URL“ sám nedokládá zápis do schránky.
