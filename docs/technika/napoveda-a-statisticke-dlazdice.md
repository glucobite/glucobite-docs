# Nápověda a statistické dlaždice

InfoButton otevírá vysvětlení, StatTile zobrazuje předem připravený popisek a hodnotu a StatTilesRow skládá řadu těchto dlaždic. Komponenty neposuzují naměřená data ani nepočítají novou statistiku. Význam textů, jednotek, zaokrouhlení a barev připravuje konkrétní caller.

[Individuální reference všech 14 definic](../reference/mobile/napoveda-a-statisticke-dlazdice.md)

## Dvě aktivace jedné nápovědy

InfoButton přijímá required title a description. Optional idealValues je nullable a color má výchozí pevnou šedou 0xFF888888. color barví obrys kruhu a znak?, nikoli zelený obsah dialogu. Konstruktor nic neotevírá a neověřuje neprázdnost nebo věcnou správnost textu.

Build vytváří vlastní sémantický uzel container/button s lokalizovaným infoButtonSemantics(title). excludeSemantics:true nahrazuje dětskou sémantiku; vedle Semantics.onTap je samostatný GestureDetector.onTap s HitTestBehavior.opaque. Obě zdrojové closure volají _showInfo(context) a mají rozdílné stabilní role. Jejich existence sama nedokazuje dvě otevření jedním fyzickým klepnutím.

Kód požaduje SizedBox 48×48 logických jednotek, uvnitř centruje kruh 18×18 s border 1.2 a? textem 11/w600. minTapTarget = 48 je statická konstanta, ne konstruktorová volba. Výsledný rozměr pod konkrétními parent constraints ani TalkBack čtení nebyly změřeny; komentář není náhradou A11Y testu.

## Dialog a jeho meze

_showInfo vrací void a Future showDialog ignoruje. Nepřidává busy, debounce, await uzavření nebo catch. Z předaných textů nevytváří nový serverový dotaz ani zápis do profilu. Používá defaulty knihovny, protože barrierDismissible/useRootNavigator/useSafeArea nepředává. Přečtené místní SDK má tyto tři výchozí argumenty true a showDialog předává jejich hodnoty dalším dialogovým vrstvám. Specifické větve platformy, windowing, konkrétní pop mechanismus zařízení nebo historická APK se tím neověřují.

Builder dostává vlastní ctx, ale Theme.of používá vnější stránkový context. Titulek je řádekℹ️ a Expanded Text(title); obsah je SingleChildScrollView s prostým Text(description). Text není Markdown nebo HTML. Když idealValues!=null, přidá se zelený obal, lokalizované záhlaví „🎯 Ideální hodnoty:“ a Text(idealValues!). Nenull prázdný řetězec blok stále vytvoří; trim nebo další validace neprobíhá.

Zelená používá Colors.green a její alfa/odstín, nezávisle na color tlačítka. Zelené záhlaví ani slovo „ideální“ nepřidává důkaz pravdivosti, klinické platnosti nebo osobního doporučení. Ve statistikách jdou do dialogů i konkrétní tvrzení o IOB, korelaci či ISF; komponenta je jen předává. Posouzení těchto tvrzení patří jejich původu a odborným podkladům.

Zavírací TextButton má lokalizovaný popisek infoButtonOk („Rozumím“ v češtině). Volá Navigator.pop(ctx), tedy context dialogového builderu, bez explicitního výsledku. Jde o navigaci, nikoli souhlas, uložení změny nebo potvrzení zdravotního závěru. Komponenta neplánuje následný refresh.

## Jedna dlaždice

StatTile bere required String label a value, Color valueColor default DT.text. Oba texty i barva jsou final fields. Hodnota se neparsuje a zde nemá implicitní jednotku, rounding nebo chybějící stav. Caller musí například předat pomlčku nebo jednotku, pokud ji chce zobrazit.

Build má podklad DT.surface, padding 10 horizontálně a 13 vertikálně. Popisek převádí pomocí String.toUpperCase a kreslí centrovaně, font 11/w600/text3 s rozestupem písmen 0.5. Hodnota zůstává beze změny, používá DT.numStyle 19/w800 s valueColor a odstupem 4 od popisku. numStyle deleguje do font(tnum:true), který zapíná tabulkové číslice; nejde o převod nebo přepočet čísla.

Oba Text mají overflow.ellipsis, ale vlastní maxLines komponenta nenastavuje. Nelze z toho slíbit obecně jednořádkovou sazbu nebo rozložení na každé šířce. Uppercase nepoužívá locale formátování. Default DT.text je běžná textová barva, nikoli vlastní glykemický semafor.

## Řada dlaždic

StatTilesRow má required List\<StatTile> tiles, bez kopie nebo kontroly délky. Tělo prochází všechny položky v původním pořadí. Každou vloží do Expanded s default flex 1 a před každou kromě první vloží SizedBox(width:1). Pro n > 0 tak vznikne n dlaždic a n − 1 separátorů; při n = 0 je children prázdný.

ClipRRect používá radius 14; podklad DT.border, uvnitř IntrinsicHeight a Row se stretch. Separátor 1 je logická jednotka, nikoli zaručený jeden fyzický pixel. Komentář „grid 3“ popisuje běžné použití, ale kód nepřikazuje tři položky. Komponenta nemá vlastní vodorovný scroll nebo speciální prázdnou kartu. final tiles chrání přiřazení reference, nikoli případnou mutaci neconst listu; změny se samy nesledují listenerem.

## Skuteční callery a texty

InsulinStatisticsPage vytváří 6 InfoButton: přehled CGM, TIR trend, IOB, stres, ISF a dávky podle kategorií. _CGMStatsCard skládá 2 řady po 3 StatTile. Průměr dostane glucoseColor(avgGlucose), CV/aktivita callerem vybraný semafor, GMI/SD/počet používají defaultní textovou barvu. StatTile sám tyto prahy nezavádí.

DashboardPage._TirCard vytváří řadu 3 dlaždic, pokud stats.count > 0: průměr, min a max, všechny fixed1. Min caller barví při <3.9, max při >10.0; průměr ponechá DT.text. To je konkrétní chování tohoto calleru, nikoli pravidlo uvnitř obecné dlaždice. Výpočty QuickStats nebo TIR nejsou novým scope tohoto modulu.

Tři rámcové texty dialogu mají český,anglický a slovenský překlad. Vlastní title,description a idealValues se automaticky nepřekládají; jazyk určuje caller.

## Stav ověření

Celé oba vlastní zdroje a všechny jejich individuální významy byly přečtené a zkontrolované. Odsazení a offsety jsou přesné původní celé řádkové oblasti inventáře v LF textu zdrojového blobu,nikoli nově parsované AST spany. Nebyla spuštěna aplikace,Flutter,UI renderer,čtečka obrazovky,DB/HTTP nebo zařízení. Nominální rozměr a barva nenahrazují nativní nebo klinické ověření.
