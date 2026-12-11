# GlucoBite Face: glykémie a IOB na ciferníku

[Widget](garmin-widget.md) · [Párování Garminu](garmin-parovani.md) · [Sestavení a instalace](../instalace/garmin-cifernik.md) · [Technický výklad](../technika/garmin-cifernik.md) · [Doložené vydání](../zmeny/vydani.md)

GlucoBite Face je samostatný ciferník. Ukazuje čas, poslední předanou glykémii, její trend, informativní IOB a stáří údajů. Nahoře může mít tři běžná pole hodinek. Data GlucoBite získává z widgetu **GlucoBite**, který je dál samostatně nainstalovaný a spárovaný. Ciferník se nepřihlašuje k účtu, nestahuje ze serveru a nepřebírá alarmy telefonu.

Ciferník **0.2.1**, který majitel hlásil na hodinkách od 26. 10. 2026, přidal podporovaný cíl **vívoactive 6**; jeho manifest uvádí sedm modelů. Projektová evidence uvádí sestavení 25. října ve 20:34 pro **7/7 modelů**. Majitel 26. října hlásí instalaci Face 0.2.1 a widgetu 1.30.1 na vívoactive 6; samostatná fotografie Face v dokladu není. Novější verze 0.3.0 má v manifestu 69 modelů. Projekt ji 17. 11. 2026 sestavil pro sedm modelů výchozí sady a majitel ji 18. 11. 2026 ráno nahrál na své vívoactive 6. Dříve ji zkušebně přeložila projektová matice (zkušební klíč, simulátor) a projektová zkouška ve virtuálním počítači pro jediný model. [Matice vydání](../zmeny/vydani.md) odděluje poslední buildy, nasazení backendu a jednotlivá hlášení hodinek.

## Co potřebujete

Na vívoactive 6 používejte widget alespoň 1.30.1 a Face alespoň 0.2.1, které tento model deklarují. Potřebujete podporovaný model, správně podepsaný soubor ciferníku pro tento model a widget alespoň 1.29.0. Pro předání posledního bolusu potřebujete widget alespoň 1.30.0 a backend alespoň 1.45.0; se starším zdrojem může Face ukázat `bolus --`. Soukromé předání GB DATA vyžaduje odpovídající podpis widgetu i ciferníku; samotný stejný název aplikací nestačí. Widget musí být spárovaný a přijímat aktuální odpovědi. Zdravotní údaje a jejich jednotku přebírá Face od widgetu, takže jednotku neměníte v menu ciferníku.

Po instalaci vyberte na hodinkách **GlucoBite Face** jako ciferník. Projděte stavový text dole, přítomnost hlavního čísla a jeho stáří. Čas hodinek se zobrazuje i tehdy, když zdravotní data chybějí. Samotná viditelná plocha proto nepotvrzuje úspěšné spojení se serverem. [Postup přípravy souboru](../instalace/garmin-cifernik.md) řeší sestavení odděleně od instalace.

## Jak číst hlavní plochu

V horní řadě jsou zvolená pole hodinek. Pod nimi je vlevo čas a den s datem, vpravo glykémie. Po odpojení telefonu přibude přeškrtnutý symbol telefonu. Vyjadřuje stav spojení hlášený hodinkami; samotná ikona neurčuje stav senzoru, internetu nebo serveru.

Čerstvá glykémie je zelená v předaném osobním cíli, červená přísně pod dolní mezí a žlutá přísně nad horní. Rovnost s mezí je uvnitř cíle. Chybějící hodnota je `--`, nikoli nula. Trendová šipka pochází z předaných dat; doslovné `unknown` se kreslí jako otazník. Delta je samostatný rozdíl proti staršímu měření ze serveru, nikoli změna za minutu nebo pokyn k nové dávce.

| Stáří glykémie od měření | Hlavní číslo a doprovod |
|---|---|
| Do 15 minut včetně | Číslo v cílové barvě; může mít trend a dostupnou deltu. Dole relativní stáří. |
| Více než 15 minut až 60 minut včetně | Číslo šedé, bez trendové šipky a delty; dole čas měření a doba stáří. |
| Více než 60 minut nebo neznámý čas měření | Místo čísla `--`; podle dostupného času text o chybějících datech nebo neznámém stáří. |

Stáří se přepočítává při každém vykreslení z absolutního času měření. Nové stažení starého měření jej neudělá čerstvým. Frekvenci vykreslení a systémové události řídí hodinky; Face nemá vlastní alarm ani vlastní minutový síťový požadavek.

## IOB má vlastní čas

IOB je převzatý serverový výpočet, který ciferník průběžně nepřepočítává. Jeho stáří se počítá od **stažení odpovědi**, protože tehdy server výpočet provedl. Není to stáří poslední dávky ani stáří glykémie.

Do 15 minut včetně se dostupné IOB ukazuje modře. Mezi 15 a 60 minutami včetně šedě s hodinou stažení, potom jako `IOB neaktualni`. Chybějící hodnota je `IOB --`. Glykémie a IOB proto mohou mít odlišný stupeň stáří. Čas převzatého údaje používá nastavení 12 h/24 h hodinek; ve 12 h variantě kód nepřidává AM/PM.

## Čas posledního bolusu

Za IOB se v plné i úsporné ploše přidává čas posledního serverem známého bolusu, tedy rychlého inzulínu, například `bolus 2 h 15`. Nejde o stáří IOB ani o pokyn k další dávce. Server nemůže ukázat dosud nesynchronizovanou dávku a údaj sám nepotvrzuje fyzické podání inzulínu.

`bolus --` znamená, že použitelná odpověď neobsahuje známý čas bolusu. `bolus ?` znamená chybějící nebo více než hodinu starý podklad odpovědi, i kdyby byla starší dávka uložená. Čas opravdu čerstvé známé dávky může být `bolus ted`. Bolus se může odehrát dávno, přesto mít čerstvě stažený podklad. [Přesné hranice a minutové rozlišení](../technika/garmin-bolus-hodinky.md#text).

## Graf a prázdná místa

Pokud server/widget předá řadu, graf zobrazuje poslední zvolené časové okno 1 h nebo 3 h. Chybějící body nechává prázdné a nespojuje je čárou. Neprovádí interpolaci ani predikci. Svislý rozsah současného zdroje je pevný **2–16 mmol/L**, případně **36–288 mg/dL**; hodnoty mimo rozsah kreslí na jeho hraně. Graf se podle hodnot automaticky nezvětšuje.

Šrafovaná barevná oblast při starých hlavních datech ukazuje čas od posledního hlavního měření do současnosti. Neoznačuje automaticky příčinu každé jednotlivé mezery v řadě. Prázdné místo může souviset i s limitem serverového dotazu nebo nepředanou řadou, nikoli jen s fyzickým výpadkem senzoru. [Přesný serverový limit](../technika/garmin-cifernik-server.md#limit-dotazu).

## Zprávy při chybějících datech

| Text na ciferníku | Co stav říká a co zkontrolovat |
|---|---|
| `chybi widget GlucoBite` | Face nenašel viditelnou položku GB DATA. Ověřte instalaci/verzi widgetu a odpovídající podpis sestavy; text sám tyto příčiny nerozliší. |
| `widget neni sparovany` | Widget předal stav bez tokenu. Párování řešte ve widgetu a telefonu. |
| `cekam na data widgetu` | Položka byla nalezena, dosud ale nebyl zpracovaný použitelný rámec. Zkontrolujte běžný přenos widgetu. |
| `aktualizuj widget` | Přijatý text neodpovídá rozpoznanému formátu. Zkontrolujte vzájemnou kompatibilitu sestav. |
| `stari ?` nebo `--` | Chybí čas nebo číslo; nelze je nahradit nulou či odhadnutou čerstvostí. |

Uložené ID odběru se po některých chybách samo znovu nehledá. Kód proto nedokládá automatické zotavení všech poruch odběru. Neberte samotný název zprávy jako úplnou diagnostiku. Pro podklady k problému zaznamenejte verze, model, stavový text a zobrazené stáří; skutečné zdravotní logy nejsou součástí této příručky.

## Nastavení polí a délky grafu

Otevřete systémové nastavení tohoto ciferníku na hodinkách. Aplikace poskytuje menu **GlucoBite Face** se čtyřmi položkami; přesné systémové gesto závisí na modelu a nebylo v tomto běhu nově provedeno. Výběrem položky se hodnota posune na další možnost. Návrat změnu neruší: každá volba se ukládá při výběru.

<a id="f1"></a><a id="f2"></a><a id="f3"></a>
První tři položky `Pole 1–3` cyklí **Tep → Kroky → Body Battery → Baterie → Notifikace → Prazdne**. Výchozí jsou tep, kroky a baterie. `Prazdne` dané pole vynechá. Nedostupný nativní údaj ukáže `--`; Body Battery není zaručená na každém modelu nebo při každé platformní situaci. Tato pole nepocházejí ze serveru GlucoBite.

<a id="gl"></a>
`Delka grafu` přepíná **1 h / 3 h**, výchozí jsou 3 h. Nemění sběr senzoru, četnost stahování nebo délku serverového dotazu. Glykémii, IOB a samotný graf tímto menu vypnout nelze. Chybná uložená hodnota má návrat k výchozí; nezdařený zápis nemusí vyvolat chybový dialog a menu může ponechat původní volbu.

## Úsporné zobrazení

Při spánku a současně hlášené ochraně proti vypálení používá Face 0.2 větší variantu s časem, velkou glykémií, čerstvou šipkou, tenkou křivkou, IOB, bolusem a stářím. Vynechá deltu, datum a tři horní pole; jejich nepřítomnost neruší uloženou volbu. Obsah posouvá podle minuty o několik pixelů. Na displeji bez této ochrany zůstává plná větev i po callbacku spánku. Spotřeba, čitelnost všech dlouhých řádků a chování skutečného Always-On nejsou novým měřením dokumentace.
