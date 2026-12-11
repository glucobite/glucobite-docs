# Vykreslení a ovládání reportu

[Životní cyklus reportu](reporty.md) · [Návod čtení a sdílení](../uzivatel/report-a-sdileni.md) · [Reference ovládání](../reference/backend/report-ovladani.md) · [Doložené ověření](../vyvoj/overeni-dokumentace.md#overeni-report-renderer)

Tato kapitola vysvětluje hranici mezi připravenými daty, výslednou HTML stránkou a jejím ovládáním v prohlížeči. Serverová funkce **_build_html** sestavuje zprávu; JavaScript v hotové stránce vykresluje interaktivní grafy, mění zobrazení mapy a otevírá lékařský souhrn. Tato tlačítka nevytvářejí nový token a nemění záznamy účtu.

## Co renderer přijímá a co vrací

| Vstup | Význam a odpovědnost |
|---|---|
| data | Připravený model reportu: období, identifikace pacienta, CGM, inzulin, kvalita a rozšířené analýzy. Renderer nesmí být zaměněn s databázovým sestavením tohoto modelu. |
| agp | Již vypočtené percentily v časových slotech. Vstupem nejsou jednotlivé nezpracované hodnoty senzoru. Dostupnost se ještě omezuje podle počtu dostatečně pokrytých dnů. |
| for_pdf | Větev HTML určená pro prostředí bez běžných interaktivních grafů. Sama nevytvoří PDF soubor. |
| expires_str, remaining_str | Texty platnosti odkazu doplněné volajícím. Samy neověřují oprávnění ani expiraci; to dělá přístupová cesta. |
| snapshots | Volitelná historie uložených souhrnů. Nejde o archiv všech měření ani celých HTML zpráv. |
| locale | Požadovaný jazyk a kontext formátování čísel. Po dokončení se obnoví předchozí kontext volajícího. |

Výsledkem je řetězec kompletního HTML včetně stylů, vložených dat a skriptů. Funkce je synchronní a používá mnoho přímých přístupů k atributům a číselných formátů. Nejde o veřejný validátor libovolného slovníku: nesplněný vnitřní kontrakt může vyvolat chybu. Čisté ověření rendereru proto nezastupuje kontrolu schémat, dotazů a autorizace před ním.

Jméno pacienta v hlavičkách: backend 1.52.0 (nasazený 30. října 2026) ho skládal z části e-mailu před zavináčem (tečky nahradil mezerami, upravil velikost písmen) a vkládal bez HTML escapování. Současný kód repozitáře (změna N6, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../zmeny/vydani.md)) bere jméno a příjmení z profilu pacienta s diakritikou, bez jména dosavadní část e-mailu a bez e-mailu „Pacient“. Protože jméno nyní píše člověk, renderer ho na všech třech místech (lékařský souhrn, tisková hlavička, hlavní hlavička) escapuje přes `_esc`: například `<b>Jan</b>` se zobrazí doslova, nevykreslí se tučně. Zpráva pro lékaře (i sdílený odkaz a její tisk do PDF z prohlížeče) tak po nasazení ukáže celé jméno z profilu, ne přezdívku z e-mailu.

## Jak se zpráva skládá

1. **Převezme základní metriky a měřítka.** Osobní rozdělení pod cílem / v cíli / nad cílem je oddělené od standardního TBR pod 3,9 mmol/L. Chybějící nové pole může mít výslovný kompatibilní fallback. [Měřítka a prahy](../medicina/report-prahy.md).
2. **Rozhodne o dostupnosti částí.** Použije kvalitu dat, pokrytí dnů, přehled zdrojů a příznaky dostupnosti. Skryté číslo, prázdný seznam, nepoužívané zařízení a vynechaný zdroj mají různé významy. [Dostupnost](report-dostupnost.md).
3. **Připraví popisky, tabulky a souhrny.** Sem patří jednotky, délky příhod, souvislosti, omezení počtu řádků i vlastní seskupení opakovaných jídel. [Popisky](report-popisky.md), [tabulky příhod](report-tabulky-prihod.md), [souhrnné panely](report-souhrnne-panely.md).
4. **Sestaví hlavní a lékařskou podobu.** Kompaktní souhrn má vlastní blok HTML, vlastní SVG miniaturu AGP a menší mapu. Není to pouhé automatické zmenšení celé dlouhé stránky. [Grafy](report-grafy.md) a [semafory](../medicina/report-semafory.md) vymezují rozdíly.
5. **Vloží data grafů a ovládání.** Prohlížeč inicializuje dostupné grafy pomocí Chart.js. Část bez dostatečných podkladů může zůstat s vysvětlením místo grafu. Ne každé přítomné plátno musí mít běžící graf.
6. **Očísluje citace a vytvoří jejich seznam.** Čísla odpovídají pořadí prvního výskytu použitých značek. Seznam a čísla vznikají před překladem. Správný odkaz sám nepotvrzuje správnost odborné interpretace.
7. **Přeloží výsledné HTML a vrátí ho volajícímu.** Teprve okolní cesta rozhoduje o cache a HTTP odpovědi. Její chování popisuje [příprava reportu](report-priprava.md).

Tato mapa je orientací v celém sestavení. [Hlavní kompozice](report-skladani.md) a [jednotlivé grafové callbacky](report-grafy-javascript.md) již mají významovou referenci. Úplný přezkum producentů dat a vykonání všech rozhodovacích větví dosud není uzavřen; úspěšné vygenerování stránky tento zbytek nenahrazuje.

## Lékařský souhrn a dva způsoby tisku

Tlačítko **Zobrazit lékařský souhrn (2 strany A4)** otevře skrytý blok pod úvodem. Tlačítko se přepne na skrytí a stránka se posune k souhrnu. Opakovaná volba blok zavře. Označení dvou stran je text aplikace; počet skutečných vytištěných stran závisí také na obsahu, prohlížeči a nastavení tisku.

**Tisk souhrnu** dočasně zapne zvláštní CSS režim. Pro tisk zůstane lékařský souhrn, ostatní části se skryjí. Byl-li souhrn před vyvoláním skrytý, funkce jej po tisku opět skryje; byl-li otevřený, ponechá jej otevřený. Pomocná třída tiskového režimu se odstraňuje s prodlevou 500 ms. Backend 1.56.7 a starší obojí dělal hned po návratu z tiskového volání; backend 1.56.8 až po události `afterprint`, protože na Androidu volání tisku nečeká na zavření tiskového dialogu. Samotný tisk a jeho zrušení řídí prohlížeč.

Běžné **Tisknout / Uložit PDF** volá tisk celé zprávy. Tiskový styl při něm vynechává lékařský souhrn, aby se nezdvojoval, a skrývá ovládací tlačítka a lištu expirace. Zapnutí viditelnosti souhrnu na obrazovce samo nepřepíná běžný tisk na tisk souhrnu.

**Tisk z telefonu (backend 1.56.8, nasazený 2. 12. 2026; stejně v 1.56.9, nasazeném 3.–7. 12. 2026).** Chrome v Androidu tiskl grafy (prvky canvas knihovny Chart.js) jako prázdná místa. Tlačítko **Tisknout / Uložit PDF** proto nejdřív nahradí každý vykreslený graf obrázkem (`toDataURL`) a teprve asi po 100 ms otevře tisk. Totéž udělá událost `beforeprint`, takže to platí i pro tisk z menu prohlížeče; po tisku (`afterprint`) se grafy vrátí. Graf s nulovými rozměry se přeskočí a chyba jednoho grafu ostatní nezastaví. **Tisk souhrnu** spouští tisk asi po 300 ms, také s převodem grafů. V tisku má obrázek grafu šířku bloku a výšku nejvýš 340 px. Čísla a texty reportu se podle changelogu a kontroly auditora nemění. Changelog uvádí zkoušku na telefonu majitele s tehdy nasazeným serverem 1.56.8: tlačítko je vidět bez oddalování, PDF má grafy, lékařský souhrn je v pořádku, tisk z menu prohlížeče otevře stejný dialog a patička ukazuje verzi serveru 1.56.8. Graf AGP je v PDF z telefonu jen asi přes polovinu šířky stránky a pruh s platností odkazu radí i na telefonu „Ctrl+P“ ([Známé problémy](../zmeny/zname-problemy.md)). Dokumentace report netiskla.

**Tisk z telefonu v backendu 1.56.10 (nasazený 7. 12. 2026; beze změny i v nasazeném backendu 1.56.11 ze Sestavy 1.0.0, 8. 12. 2026).** Převod grafů na obrázky má čtyři kroky: nejdřív se změří všechny grafy najednou, potom se vyfotí malé grafy, potom se velké grafy dočasně překreslí na 1000 × 340 (Chart.js `resize`), vyfotí a hned vrátí, a obrázky se do stránky vloží až nakonec. Velký je graf, který je na displeji vysoký a úzký (poměr šířky k výšce pod 2) a zabírá aspoň 80 % šířky bloku zprávy (`.pg`); grafy v polovičním sloupci, například trend GMI a CV, zůstávají jako v 1.56.8. Tiskové CSS dovoluje rozdělit dlouhé oddíly (`.sec`) mezi stránky, nadpis oddílu (`.st`) se od obsahu nemá odtrhnout (`break-after: avoid`) a grafy a karty zůstanou celé. Nadpisy grafů trendu GMI a CV v polovičním sloupci ale ve zkoušce u `d97657590` zůstaly samy na konci strany a grafy začaly až na další. Pruh s platností odkazu radí „tlačítko Tisknout / Uložit PDF vpravo dole“ místo „Ctrl+P → Uložit jako PDF“. Čísla reportu se podle changelogu nemění. Zkouška ve Zkušebně (7. 12. 2026, Chrome v emulátoru telefonu) uvádí u konečné revize `d97657590` PDF o 26 stranách (s 1.56.8 jich bylo 33) a velké grafy přes celou šířku textu. Podle changelogu majitel 7. 12. 2026 s nasazeným serverem 1.56.10 na svém telefonu vyzkoušel tlačítko **Tisknout / Uložit PDF** (grafy přes šířku stránky) a tisk lékařského souhrnu (jen souhrn).

Kontroly provedly původní přepínání a ověřily stav v okamžiku volání tisku i návrat. Tiskový dialog byl v syntetickém prohlížeči nahrazen pozorováním; fyzický tisk, výsledný PDF soubor a rozdělení na stránky tím ověřeny nejsou.

## Přepnutí hodinové mapy

Hodinová mapa má sedm řádků dnů týdne a 24 sloupců hodin. Tlačítko **Průměr** ukazuje průměrnou glykémii, **Variabilita (SD)** směrodatnou odchylku ve stejném okně napříč týdny. Přepnutí používá již vložená data, znovu sestaví tabulku a změní legendu, barvu tlačítek a vysvětlení SD. Neprovádí synchronizaci ani nový serverový výpočet.

Buňka se známým číslem vypisuje jednu desetinnou pozici až od tří měření. Barva a bublinová nápověda se však odvozují od známé hodnoty samostatně; prázdná číslice proto nemusí znamenat zcela prázdnou buňku. Chybějící dvojice den/hodina dostane prázdný náhradní záznam. Pro číselné prahy a vlastní pravidla barev používejte [kartu prahů](../medicina/report-prahy.md), nikoliv odhad podle odstínu obrázku.

Hodinová mapa má vlastní vodorovné posouvání. To je jiná situace než níže popsaný přesah celé stránky. Přepínání a dynamická čísla nadále vyžadují JavaScript.

## Úzká obrazovka a známé omezení

Při ověření šířky 390 CSS pixelů nebyla celá zpráva přizpůsobena šířce displeje. Sedm úvodních ukazatelů zůstává v jedné mřížce; jejich minimální obsah přesahuje rodičovský blok. U syntetické české zprávy měl blok prostor 326 px, zatímco poslední karta TDD končila přibližně na souřadnici 824 px. Část ukazatelů proto zůstává vpravo mimo okamžitý pohled. Podle varianty a změny velikosti grafů měla stránka celkovou šířku přibližně 805–868 px. Měření vzniklo před backendem 1.56.8. Ten (nasazený 2. 12. 2026) dává bloku zprávy vlastní vodorovné posouvání (`overflow-x:auto`, v tisku vypnuté): stránka zůstává široká jako displej, do strany se posouvá jen obsah zprávy a pevné tlačítko **Tisknout / Uložit PDF** zůstává na obrazovce. Úvodní ukazatele se do šířky telefonu dál nevejdou.

![Syntetický report na displeji šířky 390 pixelů: viditelné první tři karty, další ukazatele pokračují vpravo mimo záběr.](../media/report-mobil-presah.png)

*Syntetická data, český report, Chrome, žádný skutečný účet. Obrázek dokládá rozložení stránky; texty a čísla na něm nejsou doporučením léčby.*

Na telefonu zkontrolujte i obsah vpravo, případně otevřete zprávu na širším displeji. Chybějící karta v prvním pohledu neznamená chybějící podklad ani nulovou hodnotu. Ověření na šířce 1100 px neukázalo přesah celé stránky. Závěr se týká kontrolované HTML podoby a uvedeného prohlížeče; nenahrazuje průchod v mobilním WebView ani test všech zařízení.

## Rozsah skutečného ověření

**298 kontrol původního rendereru** používá připravené syntetické modely, původní čisté integrační testy a původní výpočet AGP. Zahrnuje tři cílová rozmezí, češtinu a angličtinu, běžnou i for_pdf větev, vazby podílů, jednotky a vybrané podmínky textů. Dvě explicitně přeskočené varianty se nezapočítávají jako úspěšné.

**199 kontrol prohlížeče** nad 14 uloženými HTML stránkami ověřuje syntaxi skriptů, výjimky, čísla citací, rozměry inicializovaných grafů, otevírání/skrytí souhrnu, tiskový stav a legendy mapy tam, kde jsou dostupné. Původní přesně verzované knihovny grafů byly dodány z místních dokumentačních souborů; prohlížeč se nepřipojoval k účtům, API ani CDN.

Importovaná aplikační část byla přesnou kopií kontrolovaného snímku uvnitř dokumentační složky. Sledování zachytilo 3309 vykonaných řádků reportového souboru; **nejde o procento pokrytí větví**, úplné ověření vloženého JavaScriptu ani klinickou validaci. Nové U12 změny jiných modulů nebyly do tohoto snímku přimíchány. Platnost zdrojů a nasazení rozlišuje [evidence vydání](../zmeny/vydani.md).

**ID:** T-REPORT-RENDERER. **Implementace:** backend/routers/report_html.py, _build_html; backend/routers/export_report.py, _agp_body a sestavení modelu. **Stav dokumentu:** průchod vykreslením a uvedené ovládání doloženy; úplný přezkum všech rozhodovacích větví a datových producentů pokračuje.


[Podrobná kompozice hlavní funkce](report-skladani.md) doplňuje konkrétní brány, výběry a vazby. Jednotlivé grafové callbacky mají vlastní [navazující referenci](report-grafy-javascript.md); úplné vykonání grafů a přezkum producentů pokračují. Předchozí počty kontrol se nepřičítají znovu.


[Vlastní grafové callbacky](report-grafy-javascript.md) mají nyní jednotlivé významy a přesné osy/minima. Nové čtyři případy se týkají jen inline rozbalení stacking tabulky v DOM nosiči, nikoli celého prohlížeče.
