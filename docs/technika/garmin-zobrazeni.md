# Jak Garmin vybírá a kreslí uložené údaje

[Widget pro uživatele](../uzivatel/garmin-widget.md) · [Current cache](garmin-current-cache.md) · [Otevřený widget](garmin-otevreny-widget.md) · [Párovací klient](garmin-parovani-klient.md) · [Reference 74 deklarací](../reference/garmin/zobrazeni.md)

Datová odpověď ze serveru, místně dostupná hodnota a číslo viditelné na displeji jsou různé věci. Current ukládá podklad, Info vyhodnotí jeho stav a stáří a Draw/DrawFg jej rozloží do prostoru. Krátký náhled v seznamu hodinek, zvaný glance, používá stejné základní stavy, ale má menší plochu a vlastní podmíněné stažení. Plný widget má další stránky a samostatnou foreground obnovu.

Výklad pokrývá celé GlucoBiteInfo, GlucoBiteGlanceView/Net, GlucoBiteDraw a GlucoBiteDrawFg: 74 deklarací. Je ověřený čtením zdroje a primárních API smluv, bez nového nativního spuštění nebo fotografií. Hodinky zde nepočítají novou dávku ani nepřepočítávají křivku IOB. Časové a barevné meze jsou pravidla této prezentace, nikoli potvrzení vhodnosti léčebného rozhodnutí.

## Cesta od cache k obrazu

```mermaid
flowchart TD
    C["Current: typově zpracovaná odpověď a čas přijetí"] --> I["Info.snapshot: stav, stáří CGM a IOB"]
    I --> W["Plný widget: stránky a další kontext"]
    I --> G["Glance: číslo, šipka, volitelné IOB, stavový řádek"]
    W --> D["Draw/DrawFg: fonty, barvy, řádky, graf a okraje"]
    G --> D
    G --> Q{"shouldFetch splní brány?"}
    Q -->|Ano, po pokusu kreslení| N["GET current, Bearer, asynchronní callback"]
    N --> R["Kontrola generace, store, requestUpdate"]
    R --> C
```

Garmin definuje glance jako náhled s kreslicím prostorem omezeným jeho kartou, nikoli celým displejem: [GlanceView API](https://developer.garmin.com/connect-iq/api-docs/Toybox/WatchUi/GlanceView.html). Rozměry získané z dc jsou proto důležitější než představa o celém modelu hodinek. [Graphics.Dc API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Graphics/Dc.html) poskytuje měření textu a fontu v pixelech; samotné použití těchto metod nenahrazuje vizuální kontrolu výsledku.

<a id="snapshot-a-casy"></a>
## Stav a tři odlišné časové veličiny

**CALC-GARMIN-DISPLAY-SNAPSHOT** vyhodnocuje nejprve dostupnost základního stavu. Výchozí hodnoty jsou never, neznámé časy, fresh=false a hide=true. Pak následuje toto pořadí:

| Podmínka | Stav a důsledek |
|---|---|
| Chybí neprázdný řetězec aktivního JWT. | notoken, časný návrat bez zdravotních čísel. |
| needs_pairing je přesně true. | pairing, časný návrat. |
| Chybí číselný čas přijetí current. | never. |
| Uložené state je nodata nebo chybí číselná glykémie. | nodata; další IOB část se již nezpracuje. |
| Ostatní podmínky prošly. | ok a vyhodnocení jednotlivých čísel i stáří. |

Tato metoda testuje přesné true, zatímco Pairing.needsPairing uznává jakoukoli nenull značku. Není to obecný ověřovač JWT. Chybová čtečka se vyhodnocuje i pro výchozí mapu. Jednotlivá storage čtení nejsou atomický snapshot.

V ok větvi platí následující zdrojové vztahy; now a fetched jsou epochové sekundy, rozdíly jsou intervaly sekund:

```text
sinceFetch = max(0, now - fetched)
CGM age    = measuredAgoAtReceipt + sinceFetch
IOB age    = sinceFetch
doseAge    = doseAgoAtReceipt + sinceFetch
```

První vztah přičítá ke stáří měření jeho další stárnutí na hodinkách. IOB age je stáří přijatého výpočtu, nikoli poslední dávky. DoseAge je samostatný údaj o dávce libovolného typu, který není totéž co novější samostatné pole posledního bolusu. Tyto zdroje a zaokrouhlený bolusový timestamp vysvětluje [current cache](garmin-current-cache.md#bolus-cache).

| Interval | Čerstvost a skrytí |
|---|---|
| Nejvýše 900 s včetně. | fresh; serverový stale u glykémie může čerstvost odebrat. |
| Více než 900 s až 3600 s včetně. | Nečerstvé číslo, ještě nemusí být skryté. |
| Více než 3600 s. | hide. |

U glykémie bez použitelného measuredAgo je age=null a fresh=false. Číslo se může ještě ukazovat jako nejisté; skrytí se řídí dobou od přijetí odpovědi a nastane až nad 3600 s. Serverový stale=1 nikdy nesmí přidat čerstvost. Budoucí fetched se lokálně omezí na nulový sinceFetch; nejde o změřenou synchronizaci hodin. Current má vlastní kontrolu rozsahu přijatého measuredAgo, kterou zdejší čtečka znovu celou neopakuje.

Zdrojově odvozená ilustrace, nikoli vykonaný Monkey C: od odpovědi uplynulo 300 s a měření už při přijetí mělo 700 s. Glykémie má stáří 1000 s a je nečerstvá, zatímco přijatý výpočet IOB má stáří 300 s. Byla-li poslední dávka při přijetí stará 7200 s, doseAge je 7500 s. Nový přenos sám staré měření neomladí.

<a id="iob-text-a-nula"></a>
## IOB: neznámé, viditelné, zastaralé a vynechané

**CALC-GARMIN-DISPLAY-IOB-LINE** převádí mapu na dvojici text/úroveň:

| Podklad | Text a úroveň |
|---|---|
| Chybí numerické IOB. | IOB --, úroveň 1. |
| iobHide chybí nebo je true. | IOB ?; s požadavkem stáří IOB neaktualni a krátké stáří, úroveň 3. |
| Viditelné číslo a iobFresh=true. | Jedna desetina, jednotka j, úroveň 0. |
| Ostatní viditelné číslo. | Stejné číslo, případně připojené stáří, úroveň 2. |

Glance s cílem šetřit místo vynechá hodnotu, pokud iobIsConfirmedZero projde: číslo existuje, není skryté, je čerstvé a je menší než 0,05. Rovnost 0,05 neprojde. Test není přesná nula ani absolutní hodnota; helper sám nepřidává kontrolu dolní meze. To je zdrojová vlastnost, nikoli tvrzení o skutečně zaslaném záporném IOB nebo klinický důkaz nepřítomnosti účinku inzulinu.

Ve zdroji widgetu **1.31.0** dostává glykémie a její čerstvá šipka přednost. Ostatní IOB nejprve zkouší celé vpravo, pak bez přípony „ j“ ve stejné ploše. Oba pokusy používají font podle dostupné šířky a dodatečné měření; nouzový návrat fitFont sám vejití nezaručuje. Nevejde-li se ani krátké IOB, přesune se vlevo do spodního řádku místo jednotky nebo „nacitam...“. Když se tam nevejde číslo se stářím vpravo, zůstane zvolený pouze štítek **IOB**, který vybízí otevřít plný widget. Navazující rowEnds však dává přednost pravému stáří a fitText může zkrátit nebo odstranit i levý štítek. **Absence IOB v náhledu tedy není spolehlivý signál nulové hodnoty ani důkaz, že vykreslení uspělo.**

Rozložení řídí rozměry karty v pixelech: pad=max(3,toNumber(0,05×w)); pro přesně kulatý tvar je padR=toNumber(0,18×w) při w≥200, jinak toNumber(0,16×w). Jiné tvary používají pad. Pravý odstup padE je běžně padR; partNumber obsahující B4586 nebo B4587 jej změní na toNumber(0,4×w), aby běžný obsah předcházel okénku Instinct 3 AMOLED. Při h≥140 je svislý inset=h/12, jinak 0. Nadpis vyžaduje h−2×inset≥3×lineH+8; dolní řádek začíná na h−inset−lineH. Výrazy s dělením jsou ponechány podle zdroje, bez nového nativního měření.

Párovací výzva má vlastní větev a dostává padR, nikoli speciální padE pro okénko. Proto nelze z běžného IOB rozložení dovozovat průchod všech párovacích stavů na Instinct. Texty a okraje jsou inženýrská prezentační pravidla, nikoli nový výpočet inzulinu či potvrzení správného zobrazení všech zařízení. [Konkrétní implementace](../reference/garmin/zobrazeni.md#symbol-c3e7b4f08df1a061).

<a id="glance-sit"></a>
## Podmíněná síť náhledu

**CALC-GARMIN-DISPLAY-GLANCE-FETCH** má v aktuálním zdroji ENABLED=true. ShouldFetch vyžaduje všechny následující brány:

1. Od posledního zaznamenaného pokusu náhledu neuplynul nezáporný interval menší než 120 s.
2. Ani poslední přijetí current není takto čerstvější než 120 s.
3. Existuje neprázdný řetězec JWT a needs_pairing není přesně true.
4. is_sending není přesně true a párování nehlásí časově platné busy.

Přesná hranice 120 s už těmito časovými kontrolami projde. Budoucí uložený čas nemá nezáporný rozdíl, proto sám těmito dvěma branami neblokuje. Datový is_sending zde naopak nemá vlastní stáří nebo 120s timeout; není totožný s PairingFg._sendBusy. Přítomný tokenový řetězec není ověření podpisu.

OnUpdate nejprve zjistí možnost pokusu, potom zkusí kreslit a zaznamenat výsledek, a až poté volá send. „nacitam...“ proto znamená plánovaný pokus, nikoli již přijatou odpověď. Send kontroluje znovu token, ale neopakuje všechny ostatní brány. Zapíše stopu pokusu, zachytí generaci do pole objektu a požádá o GET `/api/v1/garmin-ciq/current` s Bearer hlavičkou a JSON odpovědí. Platformní request je asynchronní: [Communications.makeWebRequest](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html#makeWebRequest-instance_function). Dostupnost API a spojení není potvrzení skutečného doručení v konkrétní instalaci.

Synchronní chyba nastaví lokální kód -1. Při callbacku se nejprve kontroluje generace; pak se odděleně zkusí uložit kód, předat odpověď do Current.store a požádat o překreslení. Chyba jedné z těchto částí neznamená rollback dřívějších účinků. Pole _gen patří sdílenému objektu a každé send jej přepisuje; nejde o samostatný neměnný kontext každého requestu nebo obecný důkaz korektnosti libovolného souběhu. Skutečný překryv se zde nezkoušel.

<a id="diagnostika-nahledu"></a>
## Co dokládají diagnostické stopy náhledu

**CALC-GARMIN-DISPLAY-GLANCE-DRAW-NOTE** zapisuje čas a 1/0 při změně výsledku kreslení, chybějícím čase, zpětném posunu hodin nebo odstupu alespoň 300 s. Stejný výsledek v kratším kladném intervalu nemusí změnit uloženou stopu. Její stáří tedy není přesný čas posledního onUpdate.

Ok znamená, že hlavní _draw nevyhodilo výjimku. Není důkaz čerstvého měření, úspěšné sítě, všech viditelných řádků nebo kontroly pixelů. Pokud hlavní kreslení selže a uspěje náhradní výzva „! otevri widget“, ok zůstane false. Zápisy jsou best effort a mohou selhat. Síťová stopa naproti tomu používá čas pokusu a zvlášť kód; nula po založení pokusu není HTTP úspěch.

<a id="parovaci-zpravy"></a>
## Viditelnost párovací zprávy a tiché requesty

**CALC-GARMIN-DISPLAY-PAIR-STATUS** doplňuje [párovací jádro](garmin-parovani-klient.md#zpravy). Zprávu bez číselného času skryje; s časem ji skryje až při stáří větším než 1800 s. Přesná hranice 1800 s zůstává viditelná. Budoucí stopa nemá vlastní odmítnutí. To je jiné pravidlo než potlačení opakovaného zápisu stejné zprávy před 1800 s.

Mapa busy potlačuje POLL a UNPAIR, aby běžné čekání nebo odvolání neukazovaly animaci „páruji“. Širší pairing/pending zůstávají samostatné. Pending účet má v párovacím náhledu přednost a vede k „otevri a potvrd“. Kód, potvrzení účtu a odvolání se skutečně provádějí jinými cestami, samotné kreslení je nezaloží.

<a id="barvy-a-meze"></a>
## Barvy hodnot a trendová šipka

**CALC-GARMIN-DISPLAY-COLOR** má pořadí chybějící hodnota → tlumená, nečerstvá → šedá, teprve pak čerstvá pod dolní mezí → červená, nad horní → oranžová, uvnitř včetně přesných mezí → zelená. Použije numerické meze ze storage; bez nich náhradně 3,9/10,0 pro jednotky jiné než přesné mg/dL, nebo 70/180 pro mg/dL. Zde se jednotky nepřevádějí ani neověřuje pořadí mezí. Barevný stav není zvuk alarmu nebo jeho doručení.

**CALC-GARMIN-DISPLAY-TREND-ARROW** kreslí sedmibodový polygon pro rising_fast/rising/falling/falling_fast; šikmé směry používají koeficient 0,707. Null nebo přesné unknown nahradí otazníkem. Jiný nerozpoznaný řetězec ponechá výchozí vodorovný tvar doprava. Volající glance kreslí šipku pouze s čerstvým viditelným číslem; helper sám čerstvost nevyhodnocuje a neodvozuje trend z křivky.

<a id="format-cisel"></a>
## Čísla a krátké časové texty

**CALC-GARMIN-DISPLAY-FORMAT** používá pro přesné mg/dL `toNumber`, které převádí Float směrem k nule, nikoli na nejbližší celé číslo. Ostatní hodnoty formátuje přes `%.1f` a nahradí tečku čárkou. Jde o prezentaci, ne převod glukózových jednotek nebo změnu přesnosti serverového výpočtu. Primární kontrakt: [Lang.Float.toNumber a format](https://developer.garmin.com/connect-iq/api-docs/Toybox/Lang/Float.html).

Krátké stáří vrací pro null ?, pod 60 s „ted“, pod 3600 s celé minuty, pod 48 hodin celé hodiny a pak celé dny. Záporný interval také spadne pod 60 s; tento formatter sám nekontroluje budoucí čas. Čtečka _int přijímá Number/Float.toNumber, _toFloat navíc Double, _str i prázdný String. Typové přijetí není validace celého významu nebo rozsahu.

<a id="fonty-a-desetinna-carka"></a>
## Výběr písma a vlastní desetinná čárka

**CALC-GARMIN-DISPLAY-FONT-COMMA** odlišuje výškový pickFont od fitFont měřícího i šířku textu. Oba mají poslední náhradní font, i když žádný skutečně nevyhověl. Velké číslo upřednostňuje číselné fonty a šířku měří samostatně. Výběr fontu sám není záruka vejití dlouhé hodnoty.

Při textové čárce rozdělí velké číslo na první dvě části. Čárku kreslí vlastním čtyřbodovým polygonem: základní jednotka je max(2, toNumber(0,055×výška fontu)), rezervovaná šířka max(toNumber(0,20×výška), 3×jednotka). Stejnou rezervu použije měření i kreslení. Text bez čárky se kreslí běžně; tečka tuto cestu nespustí. Geometrie nemění hodnotu čísla.

<a id="textove-rozlozeni"></a>
## Přednost hodnot, zalamování a patička

**CALC-GARMIN-DISPLAY-TEXT-LAYOUT** používá mezeru 6 pixelů a několik odlišných řešení:

| Helper | Chování a mez |
|---|---|
| fitText | Ubírá znaky od konce a přidává jednu tečku; nemusí zachovat celé slovo. |
| rowEnds | Zkrátí pouze levý popis; pravou hodnotu kreslí celou. Sama přerostlá pravá hodnota není vyřešená. |
| wrap | Zalamuje mezi slovy. Jedno příliš dlouhé slovo nerozdělí. |
| labelValue | Jednořádek, zkrácený popis alespoň čtyř znaků nebo více řádků; vrací nové y. |
| pairCentered | Centruje dvojici s předností pravé části; vrací jen výšku řádku. |
| footerHints | Při nedostatku místa upřednostní akci, případně odstraní prefix vyber: a použije fitText. |
| centeredParagraph | U kulaté skupiny nejvýše třikrát zpřesní šířku podle počtu řádků a inset. |

Jde o doložené pokusy o rozložení, nikoli obecný důkaz „nikdy se nic nepřekryje“. Dlouhé slovo, příliš malá plocha a fallback font mají vlastní meze. Značky potvrzení/kříže/výstrahy jsou kreslicí operace, nesignalizují samy úspěšnou síť nebo zápis. Helpery obvykle nemají vlastní catch/finally a po kreslení nastavují pero na 1, ne na jeho původní hodnotu.

<a id="sparkline"></a>
## Malý graf a mezery v řadě

**CALC-GARMIN-DISPLAY-SPARKLINE** potřebuje alespoň dva prvky, dvě numerické hodnoty a rozměry w/h větší než 4 pixely. Rozsah začne dolní/horní mezí, rozšíří jej podle čísel a přidá po 8 % na obou stranách. Příliš malý původní rozdíl nahradí 1 před tímto přídavkem.

Vodorovná souřadnice je indexově rovnoměrná `x + w*i/(n-1)`, nikoli rekonstrukce skutečných časů jednotlivých měření. Nečíselná položka přeruší spojnici; neznamená nulu. Úsek má barvu podle pravého bodu, nikoli celé své dráhy. Koncový kruh se kreslí jen při platné poslední položce; po trailing null se nezobrazí. Jeho barva se samostatně nenastavuje, přebírá stav dc. Graf nedopočítává serverové TIR/TAR/TBR nebo průměr. [Uložení a zkrácení řady](garmin-current-cache.md#orez-rady) je samostatná předchozí vrstva.

<a id="kulaty-okraj"></a>
## Kulaté a hranaté okraje

**CALC-GARMIN-DISPLAY-ROUND-INSET** třídí ROUND, SEMI_ROUND i SEMI_OCTAGON do jedné geometrické skupiny. Ostatní používají hranaté rozložení. Získaný číselný tvar se cachuje v procesu; při chybě se použije hranatý fallback. Není to test pixelů nebo přesný model každého nekruhového okraje.

Základní boční okraj plného displeje je 11 % šířky u této kulaté skupiny, 6 % jinak, nejméně 6 pixelů. Horní začátek je 13 % nebo 4 % výšky. Patička ve widgetu 1.31.0 začíná pro hranatou větev na h−rowH−(h≥400 ? h/32 : 2); přesná výška 400 již používá h/32. Kulatá skupina zachovává toNumber(0,90×h)−rowH. Jde o plnou obrazovku, ne o vzorec náhledu. Inset pro konkrétní řádek bere poloměr min(w,h)/2 a větší vzdálenost obou jeho svislých okrajů od středu, tedy kontroluje i dolní hranu. Půltětivu aproximuje vlastní odmocninou s přesně 12 Newtonovými kroky, doplní bezpečnostní okraj a omezení. U hranaté plochy vrací minPad. Mimořádně malé plochy nebo velmi dlouhé texty nemají univerzální záruku vejití.

## Ověření a návaznosti

Všechny nové karty i číselné ilustrace jsou zdrojové. Neproběhl nativní compiler, hodinky, storage, skutečný token, síť, fotografování, měření baterie nebo klinické převzetí. Čtení podpůrných souborů sloužilo konkrétním vazbám, nepřebírá automaticky všechny jejich deklarace. [Důkazní rozsah](../vyvoj/overeni-dokumentace.md#overeni-garmin-zobrazeni-20261024) · [Reference všech 74 deklarací](../reference/garmin/zobrazeni.md).
