# Otevřený widget: stránky, uložená data a rozhodovací pravidla

[Postup v hodinkách](../uzivatel/garmin-otevreny-widget.md) · [Přehled devatenácti stránek](../uzivatel/garmin-widget.md) · [Datové funkce](../reference/garmin/otevreny-widget-data.md) · [Hlavní view](../reference/garmin/otevreny-widget-obrazovka.md) · [Serverový bolus](garmin-posledni-bolus.md) · [Face a G1](garmin-bolus-hodinky.md)

Tato kapitola vysvětluje otevřený widget ve zdroji **1.30.1**; vlastní UI těla zůstala proti 1.30.0 beze změny. Jeho hlavní view není glance, background služba ani ciferník Face. Přijímá již uložené údaje, zprostředkuje akce a při kreslení vybírá texty a velikosti. Sám neodvozuje dávku inzulínu, serverové statistiky nebo chybějící řadu CGM.

## Vlastnictví stavu a životní cyklus

GlucoBiteWidgetView drží jednu instanci foreground fetcheru, číslo stránky a cache místní sondy. Vytvoření začíná na stránce glykémie, cache je prázdná. OnShow nejprve zkusí otevřít potvrzení čekajícího účtu; pokud uspěje, nepokračuje k dalšímu párování nebo obnově. Jinak povolí foreground cestu, zkusí párování a spustí poll. Při probíhajícím párování obnovu current nevyvolá. OnHide se pokusí poll zastavit, neznamená to automatické zrušení všech jiných rozpracovaných operací.

```mermaid
flowchart TD
    D["BehaviorDelegate: další, předchozí, výběr, zpět"] --> V["WidgetView: jedna stránka 1–19"]
    V --> P["Potvrzovací delegáti: účet, odpárování, kurzory"]
    P --> O["PairingFg nebo Diag: skutečné změny"]
    V --> S["Info.snapshot: stav a časová dostupnost"]
    V --> F["InfoFg: statistiky, fronty, čítače a reset"]
    V --> Q["Fetcher: požadavek na obnovení"]
    V --> G["Diag: diagnostické stránky"]
    S --> UI["Kreslení hodnot, textů a patičky"]
    F --> UI
    G --> UI
```

Next/prev cyklí modulo 19. Zpět z vedlejší stránky nejprve vrátí první stránku; teprve delegát na první provede odchod z view. Výběr není všude stejná operace: první tři stránky obnovují, Spojeni nabízí odpárování, Prenos reset kurzorů, tři metrické stránky obnovují sondu, Zdravi resetuje overflow a Spotreba/Radio měřidla. Pravdivý návrat activate značí obslouženou akci, nikoli úspěch sítě nebo zápisu.

InfoFg čte cizí pojmenované klíče a poskytuje čtyři zvláštní údržbové funkce. Current vlastní uloženou glykémii, IOB, bolus a statistiky; Queue vzorky, Activities aktivity a průběh skenu, Cursors serverové/lokální časy metrik. Čítače baterie a rádia jsou stav zařízení či měřicího okna. Počet requestů není počet úspěšně přijatých záznamů ani energie v joulech.

## Jak se vybírá obsah a místo

OnUpdate vychází z dc rozměrů, snapshotu a aktuální stránky. Za paired považuje stav jiný než notoken/pairing; nejde o nový serverový dotaz platnosti přístupu. Neplatné tyto dva stavy vedou na párování a na statistikách k výzvě ke spárování. Další diagnostické stránky vlastní Diag.

Hlavní glykémie vyžaduje state ok a hide false. Šipka navíc vyžaduje fresh. Velké číslo se šipkou se při překročení šířky může nejvýše čtyřikrát zmenšit faktorem 0,8. Jednotka, stáří, IOB, bolus a případný graf následují v tomto pořadí. IOB volí vlastní font do šířky, bolus má pevné XTINY a nepoužívá vlastní fit/wrap. Graf se vykreslí pouze při přítomné řadě a zbývajícím prostoru; nový bolusový řádek mu část místa spotřebuje. Na hlavní stránce má graf horní výšku 22 % displeje, na statistikách 28 %.

Patička má vlastní prioritu: nejprve probíhající obnova, potom současná current chyba na první stránce, jinak akce/navigace. Historický raw kód chyby se nesmí zaměnit za současnou chybu. To je tok zdroje; nové nativní měření fontů, ořezu nebo všech modelů nebylo provedeno.

<a id="pravidlo-bolus-widget"></a>
## Řádek bolusu v hlavním widgetu

**CALC-GARMIN-WIDGET-FOREGROUND-BOLUS** je vlastní pravidlo dostupnosti a formátování. Vlastníci: Garmin klient a serverový datový kontrakt. Vstupem je snapshot a uložený bolusový čas, výstupem text nebo nepřítomný řádek. Nejde o novou farmakokinetiku či o doporučení dávky.

| Vstup | Význam a jednotka |
|---|---|
| state | Stav snapshotu; potřebuje přesný řetězec ok. |
| iobHide / iobFresh | Příznaky dostupnosti a čerstvosti výpočtu podle Info.snapshot. Nejsou to časy posledního bolusu. |
| K_BOLUS_AT | Uložený Number: epochové sekundy okamžiku posledního serverem známého rapid bolusu; může chybět. |
| Time.now | Místní epochové sekundy hodinek při kreslení. |
| K_FETCHED a IOB | Nepřímé vstupy snapshotu. IobHide se přepočítá jen ve větvi s existující hodnotou IOB. |

Pořadí podmínek je součástí výsledku:

1. Bez String state ok `_bolusText` vrátí null a řádek se nekreslí.
2. Při chybějícím/true iobHide vrátí **bolus ?**, ještě před čtením bolusového klíče.
3. Teprve při použitelné větvi přečte K_BOLUS_AT. Není-li Number, vrátí **bolus --**.
4. Rozdíl `s=now−bolusAt` pod 60 s dává **bolus ted**. Jinak celé minuty `m=s/60`: pod 60 minut text s minutami, do 1440 minut hodiny a zbytek minut, dále celé dny. Záporný rozdíl má stejnou větev ted.

Snapshot má iobHide původně true. Na false jej nastaví jen při existujícím IOB a stáří odpovědi nejvýše hodinu, po splnění předešlé current větve. Známý bolus proto může dát **?**, pokud IOB chybí, i když cache bolusový čas zná. Známé numerické IOB 0 je jiný stav než null. Bolus přitom přímo nepoužívá příznak hide stáří CGM; měření a stažený výpočet mají odlišné hodiny.

| Zdrojově odvozená ilustrace | Výsledek formátovače |
|---|---|
| State nodata, ostatní údaje libovolné. | Řádek se nevytvoří. |
| State ok, bolusový čas známý, IOB chybí. | bolus ? |
| State ok, iobHide false, bolusový čas chybí. | bolus -- |
| Použitelná větev, bolus před 30 s. | bolus ted |
| Použitelná větev, bolus před 135 min. | bolus pred 2 h 15 min |
| Použitelná větev, bolus přesně před 24 h. | bolus pred 1 dny — doslovná podoba zdroje. |

Tyto ilustrace jsou nezávislý výklad větví a aritmetiky, **ne vykonané Monkey C testy**. Number je podle [Garmin API](https://developer.garmin.com/connect-iq/api-docs/Toybox/Lang/Number.html) celé 32bitové číslo; kontext operátorů popisuje [jazyková reference](https://developer.garmin.com/connect-iq/reference-guides/monkey-c-reference/). Nativní přetečení, fonty a čas zařízení se zde neměřily. GetValue v tomto formátovači nemá vlastní catch; neexistuje zde náhradní text pro vyhozenou výjimku úložiště.

Přesnost závisí na synchronizaci záznamů, hodinách a [zaokrouhlení bolusové epochy v cache](garmin-bolus-hodinky.md#ulozeni). Údaj neprokazuje, že na server dorazily všechny skutečné dávky. Není to potvrzení, že mimo evidenci nebyl podaný inzulín.

### Vztah k ciferníku Face

G1 publikátor po ověřeném fetched pokračuje do datového rámce i při chybějícím IOB; jeho pole může zůstat prázdné, zatímco fetched a bolus jsou známé. FaceData.parse čte fetched nezávisle na iob. Face formátovač bolusu hlídá stáří fetched, zatímco hlavní widget používá výše popsaný iobHide. Za těchto podmínek mohou jejich formátovače vrátit odlišný výsledek. Jde o podmíněnou vazbu zdrojů, nikoli zde pozorované dvě obrazovky na zařízení. [Přesný Face formátovač](garmin-bolus-hodinky.md#text) má vlastní texty a pravidla.

<a id="pravidlo-statistiky-widget"></a>
## Stáří odpovědi a dostupnost statistických čísel

**CALC-GARMIN-WIDGET-FOREGROUND-STATS** je vlastní pravidlo čtenářského rozhraní. StatsAge čte K_FETCHED a s now v sekundách vypočte `age=max(0, now−fetched)`. Při neznámém klíči/type/chybě čtení vrací null. StatsFresh vrací false pro null, jinak `age<=15×60`. Přesně 900 s ještě patří do čerstvé větve, 901 s už ne; budoucí fetched se v běžném volajícím omezí na stáří 0.

Obě statistické stránky před čísly ověří párovací stav a tuto dostupnost odpovědi. Při neaktuální nebo neznámé odpovědi ukážou vysvětlení místo starých procent/průměru. Nejde o test stáří každého měření, serverového stale nebo správnosti celé statistické metody. Fetched označuje odpověď, ne začátek datového okna.

| Položka | Podmínka zobrazení a význam |
|---|---|
| below / tir / tar | Tři samostatně nullable podíly pod/v/nad cílem. Stačí jeden známý pro vykreslení sloupců; ostatní mají ?. Hodinky součet neupravují. |
| tbr | Samostatný serverový údaj v řádku Pod 3,9 (hypo), nepřičítá se jako čtvrté pásmo cíle. |
| avg / avgWindowH | Průměr v jednotce snapshotu. Vlastní okno se přidá do popisku, pokud není shodné s oknem přítomných pásem. |
| count | Počet měření ze serveru; null je nedostupne, nikoli 0. |
| series | Musí být uložené pole alespoň dvou prvků a zbývat místo. Čtení zde neověřuje každý prvek, další práci vlastní sparkline. |

Samotné fresh tedy nepřidává chybějící statistiku. Při nodata se použije přesnější vysvětlení server nemá data ze senzoru; jinak jde o chybějící čísla. Text Zatim nic nestazeno při null age je textovou volbou UI, ne nezávislým důkazem, že se nikdy nepodařil přenos. Původní komentář o dosud nedostupné serverové řadě není platnou obecnou podmínkou dnešního backendu. [Serverové statistiky](cgm-statistiky-knihovna.md) vysvětlují skutečný výběr dat a výpočet; toto pravidlo je pouze nespočítá na hodinkách.

## Změna účtu, fronty a kurzory

ResetCurrent nově zahrnuje deltu a bolusový čas vedle ostatních current klíčů. Všechny resetové sekvence InfoFg jsou best effort: první výjimka v jednom try ukončí jeho zbytek, chybí readback a návrat potvrzeného úspěchu. Aktivace nového tokenu a odpárování volají zvlášť current, vzorkovou frontu, kurzory a aktivity. Není správné z pouhého přechodu view dovodit úspěšné smazání všech klíčů.

Samostatné **Rozjet sber znovu?** maže oba prefixy kurzorů, ne token/fronty. Při ztraceném kurzoru používá navazující readFrom první omezené okno, v běžném background historickém čtení dvě hodiny a zároveň limit maximálního stáří. Není to znovunačtení celé minulosti ani paušální odstranění všech vzorků před okamžikem resetu. Souhrny ztrát a aktivit se při odpárování mohou vyčistit; nejsou neměnným celoživotním čítačem.

## Rozsah ověření a platnost

Oba moduly mají 67 deklarací: modul/třídu a 65 funkcí. Přesné staré zdroje byly dohledané z manifestových SHA, ale tento starý inventář neznamenal významové pokrytí. V aktuálním kódu je 62 deklarací lexikálně shodných, dvě změněné kontejnerové deklarace, dva změněné staré funkční úseky a nový bolusový helper. Každá z 67 položek má vlastní význam a návaznosti; vyvážený lexer není Monkey C AST nebo překladač.

Nový nativní případ, SDK build, simulátor, zařízení, soukromý klíč nebo skutečná data nebyly použité. Pozdější datované projektové buildy/hlášení instalace mají vlastní rozsah a překonávají obecný starší text build čeká; ověření bolusu a většího AOD s živými daty zůstává otevřené podle [evidence](../zmeny/vydani.md). [Vývojová evidence](../vyvoj/overeni-dokumentace.md#overeni-zbyla-delta-20261023) rozlišuje tyto zdrojové karty od vykonaných výsledků aplikace.

Ovládací události, obnovu current a foreground ticker zprostředkuje [životní cyklus widgetu](garmin-zivotni-cyklus.md). Pravidla registrace služby jsou samostatná od čerstvosti hodnot na této obrazovce.

[Společné Info/Draw/DrawFg a krátký náhled](garmin-zobrazeni.md) mají nyní úplnou referenci 74 deklarací. Výběr fallback fontu, zalamování po slovech a přednost pravé hodnoty jsou konkrétní pokusy rozložení; neznamenají obecnou záruku bez ořezu každého textu na všech modelech.

[Podrobný sběr a kurzory](garmin-sber-fronta-kurzory.md#kurzory) vysvětlují, proč reset obou prefixů nevytvoří neomezený backfill. Místní postup, serverový kurzor a počet čekajících položek nejsou jeden ukazatel úplnosti historie.

[Úplná diagnostika a sonda](garmin-diagnostika-sonda.md) rozlišují stránku Přenos s max místním/serverovým kurzorem tepu od sondy se serverovým kurzorem. Detektory přesahu jsou omezené, cached a nenahrazují skutečnou kontrolu všech obrazovek.
