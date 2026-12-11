# Reference GlucoBite Face: všech 64 definic

[Uživatelský postup](../../uzivatel/garmin-cifernik.md) · [Technický výklad](../../technika/garmin-cifernik.md) · [Sestavení](../../instalace/garmin-cifernik.md) · [Reference](../README.md)

Všech 64 deklarací v šesti MC souborech má individuální významový rozbor. Druh důkazu je čtení původních těl a volajících se zmrazenými zdroji; nejde o vykonané Monkey C, simulátor, obrazové převzetí nebo nativní zotavení odběru. Konkrétní sestavení a instalaci odděluje evidence vydání.

<a id="symbol-4dd09ddf9a7d63b7"></a>
## `FaceData`

**ID:** `SYMBOL-4dd09ddf9a7d63b7` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:22`

```text
module FaceData
```

Vlastní paměťový stav přijatého GB DATA, jeho odběr, parser a formátovací helpery Face.

**Vstupy, výstup, stav, účinky a volající:** Nově drží bolusAt:Number|null vedle glykémie, fetched a IOB. parse čte volitelné koncové pole a fmtBolus kombinuje jeho věk s čerstvostí odpovědi. Dřívější find/refresh, hranice stáří a ostatní formáty mají stejné kódové tokeny. Přijímá String platformní komplikace a lokální now view; nečte server nebo Storage widgetu přímo. U chybného prefixu/X mění stav bez čištění všech dřívějších čísel; view je musí bránit stavem ST_OK. Uložení _raw před parse a ID před odběrem zachovává dřívější omezení zotavení.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-48dafbd6f44fb44f"></a>
## `FaceData.find`

**ID:** `SYMBOL-48dafbd6f44fb44f` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:58`

```monkeyc
function find(cb as Method) as Void
```

Vyhledá první viditelnou komplikaci s popiskem GB DATA a zkusí přihlásit odběr.

**Vstupy, výsledek, účinky a meze:** Při _id=null projde getComplications a porovná longLabel přesným equals. První shodné ID uloží, potom registruje callback a subscribeToUpdates; z počátečního stavu přejde do čekání. Všechno obaluje try s výpisem chyby. Uložené ID není důkaz úspěšného odběru: návrat přihlášení se nevyhodnocuje a po výjimce za uložením ID další find tento blok přeskočí. Nehledá podle aplikačního ID ani nevlastní odhlášení. Viditelnost soukromé komplikace a podpis jsou samostatné platformní podmínky.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-38f94a3b0ea6ba1c"></a>
## `FaceData.refresh`

**ID:** `SYMBOL-38f94a3b0ea6ba1c` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:84`

```monkeyc
function refresh(cb as Method) as Void
```

Při vykreslení znovu přečte poslední hodnotu komplikace.

**Vstupy, výsledek, účinky a meze:** Chybějící ID nejprve hledá, jinak getComplication čte vybrané ID. Nový String odlišný od _raw uloží do _raw a předá parse. Stejný text, null a jiný typ ignoruje; předchozí data se při nich nemažou. Výjimku vypíše a zachová uložené ID, takže odebraná či nefunkční komplikace sama nevyvolá nové hledání. _raw je uložený před parsováním: při jeho výjimce se tentýž rámec příště znovu neparsuje. Pravidelné přepočítávání stáří je ve view nezávislé na změně textu; tento helper sám nezajišťuje periodu platformy.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-c3443cdcc8493d77"></a>
## `FaceData.parse`

**ID:** `SYMBOL-c3443cdcc8493d77` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:98`

```text
function parse(t as String) as Void
```

Rozebere běžný třinácti nebo čtrnáctipolový G1 do paměťových hodnot ciferníku.

**Vstupy, výstup, stav, účinky a volající:** Minimum zůstává 13 polí, G1;X odpárování a ostatní prefix chybný formát. Po dosavadních hodnotách a CSV nastaví bolusAt = f.size()>13 ? _num(f[13]) : null, potom ST_OK. Starší 13 polový nebo prázdný 14. údaj tedy výslovně ruší dříve známý bolus. Nevaliduje jednotku, fyziologické rozsahy, epochu nebo budoucnost bolusu; další pole za 14. ignoruje. Chyba číselného převodu může nechat dílčí stav, protože pole nepřipravuje jako atomický nový objekt. Volá refresh jen při změně _raw.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-9e67f7c7104d45cb"></a>
## `FaceData.gluAge`

**ID:** `SYMBOL-9e67f7c7104d45cb` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:127`

```monkeyc
function gluAge(now as Number) as Number or Null
```

Určí stáří glykémie z absolutního času měření.

**Vstupy, výsledek, účinky a meze:** Vstupem je současná epochová sekunda; bez measured vrací null. Jinak odečte measured a záporný výsledek ořízne na nulu. Budoucí čas se tedy hodnotí jako stáří nula, nikoli jako chyba synchronizace hodin. Nemění data a neodvozuje čerstvost ze stažení. FaceView předává výsledek level při každém vykreslení.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-4b0ca42608a9a37b"></a>
## `FaceData.iobAge`

**ID:** `SYMBOL-4b0ca42608a9a37b` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:134`

```monkeyc
function iobAge(now as Number) as Number or Null
```

Určí stáří serverového výpočtu IOB podle času stažení.

**Vstupy, výsledek, účinky a meze:** Bez fetched vrací null; jinak max(0,now−fetched). Nepoužívá stáří poslední dávky ani čas CGM. Rozdíl dovoluje zobrazit čerstvě vypočtené IOB i při starším senzoru. Sám IOB nesnižuje a neposouvá přijatý čas. Používá jej plné zobrazení IOB.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-5ba67df13eee5980"></a>
## `FaceData.level`

**ID:** `SYMBOL-5ba67df13eee5980` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:141`

```monkeyc
function level(age as Number or Null) as Number
```

Převede stáří na tři stupně zobrazení.

**Vstupy, výsledek, účinky a meze:** Null znamená 2, tedy skrytí čísla. Stáří nejvýše 900 s včetně vrátí 0; nejvýše 3600 s včetně vrátí 1; větší 2. Helper sám nezamítá záporný vstup, normální gluAge/iobAge jej oříznou. Jde o vlastní zobrazovací hranice projektu, ne posouzení léčebné použitelnosti. Stejná funkce se volá zvlášť pro měření a IOB, nikoli jednou pro celý ciferník.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-3ca6dfe0cd53ad48"></a>
## `FaceData.isMgdl`

**ID:** `SYMBOL-3ca6dfe0cd53ad48` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:150`

```monkeyc
function isMgdl() as Boolean
```

Rozliší mg/dL větev formátování a rozsahu grafu.

**Vstupy, výsledek, účinky a meze:** Vrátí true, pokud text unit obsahuje přesné malé mg. Nejde o úplné ověření jednotky nebo převod hodnot; neznámý text bez této podřetězcové shody jde mmol větví. Zdroj serveru běžně posílá mmol/L nebo mg/dL. Používají fmt10, delta a graf.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-bb9f98433e7ded56"></a>
## `FaceData.fmt10`

**ID:** `SYMBOL-bb9f98433e7ded56` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:155`

```monkeyc
function fmt10(v as Number) as String
```

Zformátuje desetinně škálovanou glykémii nebo deltu.

**Vstupy, výsledek, účinky a meze:** V mg větvi vytvoří text z celočíselné hodnoty dělené deseti. V mmol větvi oddělí znaménko, absolutní celé desítky a zbytek modulo 10 čárkou; 74 odpovídá 7,4. Čísla již přicházejí v zobrazovací jednotce krát 10, proto neprovádí převod mmol↔mg. Nezaokrouhluje znovu původní měření a nepřidává jednotku. Výsledek předávají view a fmtDelta kreslicím pomocníkům.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-c376cb20bbb20e4d"></a>
## `FaceData.fmtDec`

**ID:** `SYMBOL-c376cb20bbb20e4d` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:162`

```monkeyc
function fmtDec(v as Number) as String
```

Zformátuje IOB v desetinách inzulinové jednotky.

**Vstupy, výsledek, účinky a meze:** Oddělí znaménko, podíl deseti a poslední číslici čárkou bez ohledu na jednotku glykémie. Například 18 znamená 1,8, včetně větve mg/dL. Nepřidává j/U a nekontroluje čas ani fyziologický rozsah; příslušný popisek a stáří doplní view.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-b184c0f34b0ebc5e"></a>
## `FaceData.fmtDelta`

**ID:** `SYMBOL-b184c0f34b0ebc5e` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:167`

```monkeyc
function fmtDelta() as String or Null
```

Vytvoří zobrazovací rozdíl se znaménkem.

**Vstupy, výsledek, účinky a meze:** Null vrátí null. Kladnému delta přidá plus a hodnotu formátuje přes fmt10; nula plus nedostane, záporné znaménko dodá fmt10. Nevyhledává referenční měření, trend ani rychlost změny. View jej zobrazuje pouze v čerstvé větvi s přítomnou glykémií; časovou bránu tento helper nemá.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-3a3a08d2269c4f87"></a>
## `FaceData.fmtAgo`

**ID:** `SYMBOL-3a3a08d2269c4f87` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:173`

```monkeyc
function fmtAgo(s as Number) as String
```

Převede dobu na text před kolika minutami bylo měřeno.

**Vstupy, výsledek, účinky a meze:** Dělí sekundy na celé minuty; pod jednu minutu vrací ASCII ted, pod 60 před N min a jinak před H h M min. Nepřidává datum a neurčuje, zda se smí číslo zobrazit. Volá se až po určení stupně stáří ve view.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-c33ba53db78e2138"></a>
## `FaceData.fmtDur`

**ID:** `SYMBOL-c33ba53db78e2138` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:193`

```monkeyc
function fmtDur(s as Number) as String
```

Vytvoří stručnou délku stáří nebo mezery grafu.

**Vstupy, výsledek, účinky a meze:** Ze sekund bere celé minuty. Do 59 min vrací N min, dále H h M min bez slova pred. Nulová doba tak zůstává 0 min. Používá se v popisku starých dat a grafové šrafované oblasti; tato délka je od času posledního hlavního měření, nikoli délka každé mezery CSV.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-759cf02b410b628f"></a>
## `FaceData.fmtClock`

**ID:** `SYMBOL-759cf02b410b628f` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:201`

```monkeyc
function fmtClock(t as Number) as String
```

Převede epochový čas na místní hodinový údaj hodinek.

**Vstupy, výsledek, účinky a meze:** Gregorian.info dostane Time.Moment a SHORT; podle is 24 Hour vytvoří HH:mm nebo 12 h hodinu s nulou nahrazenou 12 a minutami na dvě místa. V 12 h větvi nepřidává AM/PM. Používá se pro staré měření a čas stažení IOB, takže nejde o čas poslední dávky. Časovou zónu a kalendář dodává platforma.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-f71ddfdb38e54ac3"></a>
## `FaceData._split`

**ID:** `SYMBOL-f71ddfdb38e54ac3` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:214`

```monkeyc
function _split(t as String, sep as String) as Array
```

Rozdělí rámec a zachová prázdná pole.

**Vstupy, výsledek, účinky a meze:** Opakovaně hledá sep, přidává část před ním a pokračuje od indexu+1; na konci přidá zbytek včetně prázdného řetězce. Volající používají jednoznakové středník a čárku, pro něž posun+1 odpovídá délce oddělovače. Není to obecný splitter víceznakového sep ani escapeovaný CSV parser. Prázdné koncové hodnoty grafu tak zůstávají chybějícími body.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-04d5818ae35eba56"></a>
## `FaceData._num`

**ID:** `SYMBOL-04d5818ae35eba56` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:227`

```monkeyc
function _num(s as String) as Number or Null
```

Předá neprázdný číselný text převodu platformy.

**Vstupy, výsledek, účinky a meze:** Prázdný String vrací null, ostatní přímo s.toNumber. Nemá vlastní trim, rozsah, kontrolu konečnosti, vlastní náhradní nulu ani catch. Přesné zacházení SDK s nestandardním číselným textem není v tomto dokumentačním běhu nově provedeno; parse výsledek přebírá bez další validace.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-d47becfacdb446a9"></a>
## `FaceDraw`

**ID:** `SYMBOL-d47becfacdb446a9` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:15`

```monkeyc
module FaceDraw
```

Sdružuje rozměrové a kreslicí pomocníky ciferníku.

**Vstupy, výsledek, účinky a meze:** Modul vlastní paletu barev, výběr fontů, tětivu kruhu, čísla s kreslenou čárkou, šipky a ikony. Nemá síť, storage ani klinické výpočty. Některé vzory jsou převzaté z kreslení widgetu, ale jde o samostatný zdroj a změny se automaticky nepřenášejí. Plný a úsporný view volají stejné pomocníky s jinými rozměry.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-bba1b7a41da16b96"></a>
## `FaceDraw.pickFont`

**ID:** `SYMBOL-bba1b7a41da16b96` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:28`

```monkeyc
function pickFont(dc as Graphics.Dc, maxH as Number, fonts as Array) as Graphics.FontType
```

Vybere první font, který se vejde do zadané výšky.

**Vstupy, výsledek, účinky a meze:** Projde dodaný seznam v jeho pořadí a porovná getFontHeight<=maxH. Když se nevejde žádný, vrátí poslední prvek i tehdy, když je větší. Neřeší šířku a nemá větev pro prázdný seznam; interní volající předávají neprázdné seznamy. Výsledkem je typ fontu, žádný kreslicí účinek.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-4d7499fa7bf1a3bb"></a>
## `FaceDraw.bigNumberFont`

**ID:** `SYMBOL-4d7499fa7bf1a3bb` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:36`

```monkeyc
function bigNumberFont(dc as Graphics.Dc, maxH as Number) as Graphics.FontType
```

Nabídne pořadí fontů pro hlavní číslo.

**Vstupy, výsledek, účinky a meze:** Předá pickFont číselné HOT/MEDIUM/MILD a poté běžné LARGE až XTINY. Výběr závisí pouze na výšce; případné následné zmenšení podle dostupné šířky zajišťuje _drawFull. Sám nic nekreslí.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-822c02905de11205"></a>
## `FaceDraw.textFont`

**ID:** `SYMBOL-822c02905de11205` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:44`

```monkeyc
function textFont(dc as Graphics.Dc, maxH as Number) as Graphics.FontType
```

Vybere běžný font pro krátký text nebo neznámou šipku.

**Vstupy, výsledek, účinky a meze:** Deleguje pickFont seznam LARGE, MEDIUM, SMALL, TINY, XTINY. Poslední možnost se vrátí i při nedostatečné výšce. Trendový otazník používá tento pomocník místo číselného fontu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-a7699105ac63ecae"></a>
## `FaceDraw.chord`

**ID:** `SYMBOL-a7699105ac63ecae` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:52`

```monkeyc
function chord(dc as Graphics.Dc, round as Boolean, y as Number) as Number
```

Spočítá dostupnou šířku kruhového displeje ve zvolené výšce.

**Vstupy, výsledek, účinky a meze:** Hranatému displeji vrátí celou šířku. Pro kruhový použije r=šířka/2.0, d=y−výška/2.0 a 2 sqrt(r²−d²), převedené na Number; při nekladném výrazu nulu. Jde o geometrický předpoklad kruhu podle rozměrů Dc, nikoli měření textu. View výsledek ještě zmenšuje poměrovým okrajem.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-1d8a025a593ef224"></a>
## `FaceDraw._commaParts`

**ID:** `SYMBOL-1d8a025a593ef224` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:63`

```monkeyc
function _commaParts(text as String) as Array
```

Rozdělí text hlavního čísla u první čárky.

**Vstupy, výsledek, účinky a meze:** Bez čárky nebo při null výsledku substring vrátí jednoprvkové pole s původním textem. Jinak vrací hlavu a zbytek za první čárkou. Další čárky nerozkládá. Pole používají shodně výpočet šířky a skutečné kreslení, aby prostor pro vlastní čárku odpovídal.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-a3a666d67838c7bc"></a>
## `FaceDraw._commaUnit`

**ID:** `SYMBOL-a3a666d67838c7bc` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:72`

```monkeyc
function _commaUnit(dc as Graphics.Dc, font as Graphics.FontType) as Number
```

Určí základní rozměr kreslené desetinné čárky.

**Vstupy, výsledek, účinky a meze:** Z výšky fontu bere 5,5 %, převádí na celé číslo a zajistí minimum 2. Neodvozuje šířku glyfů. Rozměr používá polygon čárky i výpočet minimální šířky.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-db423be3dbcab67d"></a>
## `FaceDraw._commaWidth`

**ID:** `SYMBOL-db423be3dbcab67d` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:77`

```monkeyc
function _commaWidth(dc as Graphics.Dc, font as Graphics.FontType) as Number
```

Vyhradí vodorovný prostor vlastní čárky.

**Vstupy, výsledek, účinky a meze:** Vezme 20 % výšky fontu, ale alespoň trojnásobek _commaUnit. Jde o mezeru mezi oběma textovými částmi, nikoli systémový glyf čárky. Používají bigNumberWidth a bigNumber.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-4ed047559e3cbecf"></a>
## `FaceDraw.bigNumberWidth`

**ID:** `SYMBOL-4ed047559e3cbecf` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:83`

```monkeyc
function bigNumberWidth(dc as Graphics.Dc, font as Graphics.FontType, text as String) as Number
```

Změří číslo stejným způsobem, jakým se později nakreslí.

**Vstupy, výsledek, účinky a meze:** Bez rozdělení vrací šířku celého textu v Dc. S čárkou sečte obě textové části a vlastní _commaWidth. Netestuje dostupný prostor ani nic nezapisuje. _drawFull jej opakuje při zmenšování fontu; AOD používá výsledek pro vystředění.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-ab6b62b12cf20a8b"></a>
## `FaceDraw.bigNumber`

**ID:** `SYMBOL-ab6b62b12cf20a8b` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:91`

```monkeyc
function bigNumber(dc as Graphics.Dc, x as Number, cy as Number,
                       font as Graphics.FontType, text as String, color as Number) as Void
```

Nakreslí číslo z levého okraje a případně polygon desetinné čárky.

**Vstupy, výsledek, účinky a meze:** Nastaví barvu a průhledné pozadí. Bez čárky kreslí celý text vlevo a svisle na středu. Jinak nakreslí hlavu, vlastní čtyřbodový polygon u spodní části číslice a ocas za _commaWidth. Neprovádí číselný převod ani kontrolu platnosti. Dc a souřadnice určuje view; kreslicí výjimky nemá vlastní catch.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-841897bef057da43"></a>
## `FaceDraw.trendArrow`

**ID:** `SYMBOL-841897bef057da43` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:110`

```monkeyc
function trendArrow(dc as Graphics.Dc, cx as Number, cy as Number, r as Number,
                        color as Number, trend as String) as Void
```

Nakreslí směr trendu nebo otazník pro doslovné unknown.

**Vstupy, výsledek, účinky a meze:** Pro unknown kreslí ? přes textFont. Rising/rising_fast/falling/falling_fast nastaví sin/cos rotace sedmibodového polygonu. Výchozí vodorovná orientace pokrývá běžné flat, ale také jakýkoli jiný neznámý neprázdný text, protože vlastní enum validace chybí. Není to výpočet trendu z CGM. View funkci volá pouze při čerstvém hlavním čísle; zobrazení na různých displejích zde nebylo provedeno.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-09935fa853926dc9"></a>
## `FaceDraw.icon`

**ID:** `SYMBOL-09935fa853926dc9` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:138`

```monkeyc
function icon(dc as Graphics.Dc, kind as Number, x as Number, cy as Number, s as Number) as Void
```

Nakreslí symbol zvoleného nativního pole hodinek.

**Vstupy, výsledek, účinky a meze:** Kind 0 je srdce,1 stopy,2 blesk Body Battery,3 baterie a 4 obálka oznámení. Kombinuje kruhy, elipsy, polygony a čáry, mění barvu podle typu. Pro jiné číslo nic nekreslí; F_NONE přeskočí už _drawFields. Ikona sama nečte tep, stav baterie ani počet oznámení.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-ae2b3c9b0664b17c"></a>
## `FaceDraw.phone`

**ID:** `SYMBOL-ae2b3c9b0664b17c` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceDraw.mc:168`

```monkeyc
function phone(dc as Graphics.Dc, x as Number, cy as Number, s as Number, off as Boolean) as Void
```

Nakreslí obrys telefonu a volitelnou čáru odpojení.

**Vstupy, výsledek, účinky a meze:** Off nastaví oranžovou a přes obrys nakreslí diagonálu s perem 2, které pak vrátí na 1. Připojenou variantu kreslí šedě. Plný view tuto funkci volá při phoneConnected=false, bez vlastní kontroly datového přenosu nebo internetu. Ikona tedy vyjadřuje hlášení hodinek o spojení telefonu, nikoli zdraví backendu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-b367b9d2d7ffefc4"></a>
## `FaceFields`

**ID:** `SYMBOL-b367b9d2d7ffefc4` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceFields.mc:10`

```monkeyc
module FaceFields
```

Poskytuje nativní údaje hodinek do tří volitelných polí.

**Vstupy, výsledek, účinky a meze:** Odděluje tep, kroky, Body Battery, baterii a počet oznámení od zdravotního rámce GlucoBite. Nemá cloud, účet ani vlastní storage. Jediný value převádí dostupný údaj na text; neznámý vrací null a view zobrazuje dvě pomlčky. To nečiní z ciferníku zdroj CGM nebo alarmů.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-53da4e9f60420523"></a>
## `FaceFields.value`

**ID:** `SYMBOL-53da4e9f60420523` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceFields.mc:12`

```monkeyc
function value(kind as Number) as String or Null
```

Přečte jednu nativní hodnotu podle zvolené kategorie.

**Vstupy, výsledek, účinky a meze:** Tep nejprve hledá v Activity.currentHeartRate, potom posledním vzorku historie s vyřazením INVALID_HR_SAMPLE. Kroky čte ActivityMonitor.getInfo; Body Battery vyžaduje přítomnost SensorHistory/getBodyBatteryHistory a vezme první data.toNumber; baterii převede na celé procento a připojí %, oznámení na text z notificationCount. Vše obaluje společný try; chyba v první tepové cestě už nepokračuje náhradní historií, ale vrací null. Nerozlišuje stáří nativního vzorku a nepočítá vlastní součet oznámení. F_NONE i jiný typ vrací null. Native API a známé neodchytitelné platformní chyby zde nebyly zkoušeny.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-960f10448ac402b7"></a>
## `FaceSettings`

**ID:** `SYMBOL-960f10448ac402b7` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:13`

```monkeyc
module FaceSettings
```

Vlastní volbu tří horních polí a délky grafu v samostatném úložišti Face.

**Vstupy, výsledek, účinky a meze:** Klíče f 1/f 2/f 3/gl patří Application.Storage této aplikace; jejich stejný text ve starších pokusech nepřenáší automaticky hodnoty mezi identitami aplikací. Šest voleb pole jde od tepu po prázdné, graf má pouze 1 h/3 h. Výchozí jsou tep, kroky, baterie a 3 h. Modul nemá přepínač hlavní glykémie, IOB, stáří nebo grafu a neukládá klíče jen tím, že vrátí default.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-1fb78e4958d08bd0"></a>
## `FaceSettings.opts`

**ID:** `SYMBOL-1fb78e4958d08bd0` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:28`

```monkeyc
function opts(i as Number) as Array
```

Vrátí nabídku pro pole nebo délku grafu.

**Vstupy, výsledek, účinky a meze:** Pouze index 3 dostane GRAPH_OPTS, ostatní FIELD_OPTS. Nevaliduje rozsah indexu 0..3; interní menu jej drží podle délky KEYS. Výsledek používají get, label a next pro společné meze a cyklus.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-875e65637af5326a"></a>
## `FaceSettings.get`

**ID:** `SYMBOL-875e65637af5326a` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:32`

```monkeyc
function get(i as Number) as Number
```

Načte podporovanou uloženou volbu, jinak vrátí výchozí.

**Vstupy, výsledek, účinky a meze:** V try přečte KEYS[i] a přijme jen Lang.Number v rozsahu 0<=v<opts(i).size. Chybějící, cizí typ, záporná, příliš velká nebo chybná storage vede k DEFAULTS[i]. Tato poslední indexace je mimo try a pro neplatný interní index může selhat; nejde o obecně zabezpečené veřejné API. Neupravuje uloženou chybnou hodnotu a neprovádí migraci starých sond.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-ad5dcc9b86773246"></a>
## `FaceSettings.label`

**ID:** `SYMBOL-ad5dcc9b86773246` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:42`

```monkeyc
function label(i as Number) as String
```

Převede aktuální číselnou volbu na popisek menu.

**Vstupy, výsledek, účinky a meze:** Vrátí opts(i)[get(i)] jako String. Vlastní catch ani nový výběr nemá; get zajišťuje podporovanou volbu pro normální index menu. Volá jej vytvoření položek a znovu obsluha výběru, takže se po pokusu o zápis přečte skutečně uložený stav.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-a4ec9a88b6355083"></a>
## `FaceSettings.next`

**ID:** `SYMBOL-a4ec9a88b6355083` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:46`

```monkeyc
function next(i as Number) as Void
```

Posune volbu jedné položky cyklicky dopředu.

**Vstupy, výsledek, účinky a meze:** Z aktuální get(i) vypočte (hodnota+1)%početvoleb a uloží pod KEYS[i]. Výjimky pohltí; nevrací potvrzení úspěchu a nevlastní opakování. Šesté pole Prazdne se vrací na Tep,3 h se vrací na 1 h. Po selhání může menu dál ukázat původní hodnotu, protože delegát label znovu načte.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-be3b1fbf39a6cd0f"></a>
## `FaceSettings.graphSeconds`

**ID:** `SYMBOL-be3b1fbf39a6cd0f` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:52`

```monkeyc
function graphSeconds() as Number
```

Převede index délky grafu na časové okno.

**Vstupy, výsledek, účinky a meze:** GRAPH_S[get(3)] vrací 3600 nebo 10800 sekund. Nemění počet serverových bodů ani frekvenci stahování a neslibuje uloženou historii po celou zvolenou dobu. Pro 3 h stále platí serverový limit 200 a dostupnost řady; pro 1 h view pouze ořízne kreslení.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-5ca62e6d0618807e"></a>
## `FaceSettingsMenu`

**ID:** `SYMBOL-5ca62e6d0618807e` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:57`

```monkeyc
class FaceSettingsMenu extends WatchUi.Menu2
```

Sestavuje čtyřpoložkové menu nastavení ciferníku.

**Vstupy, výsledek, účinky a meze:** Třída rozšiřuje WatchUi.Menu 2. Data a zápis volby deleguje FaceSettings, samotný výběr FaceSettingsDelegate. Není to menu widgetu ani nastavení serveru a nevyžaduje nové párování. Platformní dosažitelnost systémového menu zde nebyla znovu překlikána.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-8e60fd104b822b50"></a>
## `FaceSettingsMenu.initialize`

**ID:** `SYMBOL-8e60fd104b822b50` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:58`

```monkeyc
function initialize()
```

Vytvoří položky menu s aktuálními popisky.

**Vstupy, výsledek, účinky a meze:** Inicializuje Menu 2 s titulem GlucoBite Face a pro všechny čtyři KEYS přidá MenuItem(TITLES[i],label(i),i,{}). ID je přímo index 0..3. Nečte zdravotní data a neukládá žádné výchozí hodnoty. Menu tak nabízí Pole 1, Pole 2, Pole 3 a Delka grafu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-6cd163ea1b87f8e7"></a>
## `FaceSettingsDelegate`

**ID:** `SYMBOL-6cd163ea1b87f8e7` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:67`

```monkeyc
class FaceSettingsDelegate extends WatchUi.Menu2InputDelegate
```

Obsluhuje výběr a návrat z menu Face.

**Vstupy, výsledek, účinky a meze:** Menu 2 InputDelegate poskytuje platformní vstupy; vlastní kód nezavádí swipe nebo zvláštní gesta. Výběr cyklí existující položku a požádá o překreslení, Back popne view. Nenastavuje alarm, token ani délku serverového dotazu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-38bcc2404760605a"></a>
## `FaceSettingsDelegate.initialize`

**ID:** `SYMBOL-38bcc2404760605a` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:68`

```monkeyc
function initialize()
```

Inicializuje základní delegát menu.

**Vstupy, výsledek, účinky a meze:** Jediným účinkem je Menu 2 InputDelegate.initialize. Nenastavuje nové lokální volby a nečte storage; vytvoří jej GlucoBiteFaceApp.getSettingsView společně s menu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-43e1415f839d9108"></a>
## `FaceSettingsDelegate.onSelect`

**ID:** `SYMBOL-43e1415f839d9108` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:70`

```monkeyc
function onSelect(item as WatchUi.MenuItem) as Void
```

Přepne zvolenou nabídku a obnoví její popisek.

**Vstupy, výsledek, účinky a meze:** Převezme item.getId jako Number, zavolá next(i), poté setSubLabel(label(i)) a requestUpdate. Výsledek zápisu se nepotvrzuje a chyby mimo next nemá vlastní catch. Index očekává z vlastního čtyřpoložkového menu. Neotvírá nový editor ani potvrzovací dialog.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-325f9544933cb239"></a>
## `FaceSettingsDelegate.onBack`

**ID:** `SYMBOL-325f9544933cb239` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/FaceSettings.mc:77`

```monkeyc
function onBack() as Void
```

Vrátí se ze systémového menu nastavení.

**Vstupy, výsledek, účinky a meze:** Volá popView se SLIDE_DOWN. Neprovádí další uložení ani rollback, protože jednotlivé volby se ukládají už při onSelect. Nevlastní odhlášení odběru GB DATA ani konec hlavního ciferníku.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-f8738d9632dfd358"></a>
## `GlucoBiteFaceApp`

**ID:** `SYMBOL-f8738d9632dfd358` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceApp.mc:8`

```monkeyc
class GlucoBiteFaceApp extends Application.AppBase
```

Zpřístupňuje hlavní ciferník a jeho systémové nastavení.

**Vstupy, výsledek, účinky a meze:** AppBase je vstupní třída manifestu watchface. Vlastní pouze inicializaci, vytvoření FaceView a dvojici menu/delegát pro getSettingsView. Nemá síťový klient, background callback, token ani vlastní párování. Zdrojem zdravotních dat zůstává připojený widget.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-0bd1f1eb86e00deb"></a>
## `GlucoBiteFaceApp.initialize`

**ID:** `SYMBOL-0bd1f1eb86e00deb` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceApp.mc:10`

```monkeyc
function initialize()
```

Inicializuje základ aplikace Face.

**Vstupy, výsledek, účinky a meze:** Volá AppBase.initialize bez vedlejší konfigurace nebo načtení zdravotního rámce. První hledání komplikace provede až vytvoření FaceView, nikoli tento konstruktor.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-6516ce58e8751cca"></a>
## `GlucoBiteFaceApp.getInitialView`

**ID:** `SYMBOL-6516ce58e8751cca` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceApp.mc:14`

```monkeyc
function getInitialView() as [WatchUi.Views] or [WatchUi.Views, WatchUi.InputDelegates]
```

Vytvoří hlavní plochu hodinek.

**Vstupy, výsledek, účinky a meze:** Vrací jednoprvkové pole s novým GlucoBiteFaceView. Nepřidává vlastní vstupní delegát hlavní plochy; ve zdroji tedy není klepnutí na glykémii pro otevření či odemčení widgetu. Nastavení je samostatný platformní vstup getSettingsView.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-c83fa855efa882c3"></a>
## `GlucoBiteFaceApp.getSettingsView`

**ID:** `SYMBOL-c83fa855efa882c3` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceApp.mc:19`

```monkeyc
function getSettingsView() as [WatchUi.Views] or [WatchUi.Views, WatchUi.InputDelegates] or Null
```

Poskytne menu nastavení dostupné přes hodinky.

**Vstupy, výsledek, účinky a meze:** Vrací FaceSettingsMenu a FaceSettingsDelegate v jedné dvojici. Není to webový/Garmin Connect konfigurační formulář a neprovádí přenos hodnot z telefonu. Konkrétní systémové otevření a fyzické ovládání na každém modelu nejsou novým průchodem tohoto dokumentačního běhu.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-71c80ff09bc1c67a"></a>
## `GlucoBiteFaceView`

**ID:** `SYMBOL-71c80ff09bc1c67a` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:23`

```text
class GlucoBiteFaceView extends WatchUi.WatchFace
```

Vykresluje plnou i úspornou plochu Face s odděleným stářím glykémie, IOB a bolusu.

**Vstupy, výstup, stav, účinky a volající:** Stav _sleep mění systémové callbacky, onUpdate nejprve čte FaceData a vybírá AOD pouze při _sleep a requiresBurnInProtection. Změněny _drawFull/_drawAod, přidán společný _drawIobRow; ostatních 12 metod má stejné kódové tokeny. Nová úsporná varianta obsahuje IOB/bolus a využívá větší plochu, stále bez předpovědi, síťového volání nebo alarmu. Platforma řídí skutečné události, spotřebu a rozpočty; samotné zdrojové rozložení není důkaz čitelnosti všech fontů nebo ochrany proti vypálení.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-cb23f06a771bc897"></a>
## `GlucoBiteFaceView.initialize`

**ID:** `SYMBOL-cb23f06a771bc897` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:27`

```monkeyc
function initialize()
```

Inicializuje plochu a začne hledat datovou komplikaci.

**Vstupy, výsledek, účinky a meze:** Volá WatchFace.initialize a FaceData.find s metodou onCompl. Nenastavuje vlastní periodicitu ani nečistí modulovou RAM cache. Výjimky platformního hledání obaluje FaceData, nikoli konstruktor. Nalezené ID neznamená potvrzený odběr.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-807a55ed751dada1"></a>
## `GlucoBiteFaceView.onCompl`

**ID:** `SYMBOL-807a55ed751dada1` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:33`

```monkeyc
function onCompl(id as Complications.Id) as Void
```

Po upozornění na změnu požádá platformu o překreslení.

**Vstupy, výsledek, účinky a meze:** Přijaté ID nepoužije k novému výběru ani ke čtení dat. Pouze requestUpdate; poslední hodnotu čte následné onUpdate přes refresh. Tím není zaručeno okamžité vykreslení nebo životnost odběru po jeho selhání.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-088d91cb45f37fed"></a>
## `GlucoBiteFaceView.onEnterSleep`

**ID:** `SYMBOL-088d91cb45f37fed` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:37`

```monkeyc
function onEnterSleep() as Void
```

Označí režim spánku a požádá o nový obraz.

**Vstupy, výsledek, účinky a meze:** Nastaví _sleep=true a zavolá requestUpdate. Samotný tento callback ještě neznamená C 3; onUpdate jej použije pouze na zařízení s requiresBurnInProtection. Nemění přijaté hodnoty nebo odběr komplikace.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-14d1e766450ce132"></a>
## `GlucoBiteFaceView.onExitSleep`

**ID:** `SYMBOL-14d1e766450ce132` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:42`

```monkeyc
function onExitSleep() as Void
```

Vrátí příznak běžného vykreslení.

**Vstupy, výsledek, účinky a meze:** Nastaví _sleep=false a požádá requestUpdate. Neobnovuje explicitně registraci odběru a nespouští síť. Následující onUpdate použije plnou variantu a znovu přečte poslední komplikaci.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-1336b3e48bfda2e7"></a>
## `GlucoBiteFaceView.onUpdate`

**ID:** `SYMBOL-1336b3e48bfda2e7` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:47`

```monkeyc
function onUpdate(dc as Graphics.Dc) as Void
```

Přečte data a vykreslí plnou nebo úspornou plochu.

**Vstupy, výsledek, účinky a meze:** Nejprve refresh s callbackem, potom vymaže Dc černou, přečte device settings, tvar displeje a Time.now. Při _sleep a přítomné/zapnuté requiresBurnInProtection volá _drawAod, jinak _drawFull. MIP se tím automaticky nepřepíná do stejné úsporné varianty. Metoda nemá vlastní catch kolem celého kreslení; frekvenci událostí určuje platforma, nikoli její vlastní timer.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-6f4d8567211890c7"></a>
## `GlucoBiteFaceView._drawFull`

**ID:** `SYMBOL-6f4d8567211890c7` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:64`

```text
function _drawFull(dc as Graphics.Dc, round as Boolean, now as Number,
                       ds as System.DeviceSettings) as Void
```

Sestaví plnou plochu a doplní společný řádek IOB o text posledního bolusu.

**Vstupy, výstup, stav, účinky a volající:** Původní pole hodinek, čas/datum, CGM, trend/delta, graf a spodní stáří jsou zachované. Řádek v 0.81 výšky nově skládá iobTxt, případnou hodinu stažení iobAt a při ST_OK dvě mezery+fmtBolus(now). Bolus je při čerstvé odpovědi šedý, jinak varovný; dostupnost a barva používají iobAge, ne dobu od dávky. _drawIobRow dostane 92%šířky tětivy a fonty TINY/XTINY. Celá původní metoda jinak zachovává hlavní datové brány: CGM po 60 min schované, stale bez šipky a delty, IOB s vlastní čerstvostí. Volá ji onUpdate v plném režimu.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-55c5ec28151f8e10"></a>
## `GlucoBiteFaceView._timeStr`

**ID:** `SYMBOL-55c5ec28151f8e10` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:208`

```monkeyc
function _timeStr() as String
```

Získá aktuální hodiny/minuty pro hlavní čas.

**Vstupy, výsledek, účinky a meze:** System.getClockTime převede přes _hm. Neodvozuje čas z rámce widgetu, fetched nebo measured. Stejný číselný formát používá úsporné zobrazení; platformní místní čas zůstává nezávislý na čerstvosti zdravotních dat.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-37576d3dc65245cf"></a>
## `GlucoBiteFaceView._hm`

**ID:** `SYMBOL-37576d3dc65245cf` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:213`

```monkeyc
function _hm(hour as Number, min as Number) as String
```

Zformátuje aktuální čas podle 12 h/24 h volby hodinek.

**Vstupy, výsledek, účinky a meze:** 24 h vrací hodiny i minuty na dvě místa. Ve 12 h větvi používá hour%12, nulu nahradí 12 a minuty vždy dvě místa; AM/PM nepřidává. Neřeší datum ani zónu, vstup přichází ze System.getClockTime. Pro čas přijatého měření existuje obdobná FaceData.fmtClock.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-730318332d830a6b"></a>
## `GlucoBiteFaceView._rangeColor`

**ID:** `SYMBOL-730318332d830a6b` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:221`

```monkeyc
function _rangeColor() as Number
```

Vybere barvu hlavní glykémie vůči předanému cíli.

**Vstupy, výsledek, účinky a meze:** Chybějící glu vrátí tlumenou barvu. Hodnota přísně pod nenulovou low je červená; jinak přísně nad high žlutá; ostatní zelená. Rovnost s mezí patří dovnitř a chybějící meze nevytvoří vlastní varování. Nepoužívá zde pevné medicínské hranice ani alarm; stale větev ve view tuto cílovou barvu překryje šedou.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-32cd9212f7378190"></a>
## `GlucoBiteFaceView._statusText`

**ID:** `SYMBOL-32cd9212f7378190` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:230`

```monkeyc
function _statusText() as String
```

Převede stav datového zdroje na krátkou zprávu.

**Vstupy, výsledek, účinky a meze:** NOWIDGET znamená chybi widget GlucoBite, UNPAIRED widget neni sparovany, BADFMT aktualizuj widget a WAIT cekam na data widgetu. Pro OK a jiné číslo vrací prázdný text. Jde o zjednodušené stavové popisky: nenalezení samo nerozliší chybějící instalaci, starý widget, odlišný podpis nebo jiný problém viditelnosti.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-cdb6c0b6b67911ca"></a>
## `GlucoBiteFaceView._drawFields`

**ID:** `SYMBOL-cdb6c0b6b67911ca` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:241`

```monkeyc
function _drawFields(dc as Graphics.Dc, y as Number) as Void
```

Vystředí neprázdná tři pole hodinek s ikonami.

**Vstupy, výsledek, účinky a meze:** Pro indexy 0..2 načte FaceSettings.get, F_NONE přeskočí a hodnotu ostatních získá přes FaceFields.value. Null se změní na --. Sečte šířky textů/ikon a mezery, potom kreslí zleva do vystředěné řady. Bez polí ihned vrací. Nemá vlastní zmenšování dlouhých textů ani kontrolu kolize s okrajem; původní nastavení a nativní API jsou samostatné závislosti.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-cc8145ce6f887413"></a>
## `GlucoBiteFaceView._drawGraph`

**ID:** `SYMBOL-cc8145ce6f887413` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:271`

```monkeyc
function _drawGraph(dc as Graphics.Dc, gx as Number, gy as Number, gw as Number, gh as Number,
                        now as Number, lvl as Number, age as Number or Null, win as Number,
                        thin as Boolean) as Void
```

Nakreslí cílové pásmo, časovou křivku a případnou poslední mezeru.

**Vstupy, výsledek, účinky a meze:** Při ne-OK stavu v plné variantě kreslí rámeček a stavový text, v thin nic. Svislý rozsah je pevný v interních desetinách:20..160 pro mmol, krát 18 pro mg; tedy 2..16 mmol/L nebo 36..288 mg/dL. Plná varianta kreslí cílové pásmo, hodinovou mřížku a při starých datech šrafy od času posledního hlavního měření k nyní s popiskem délky. Křivka časuje vals jako start+i×step, vynechá budoucí, null a body vlevo mimo okno; nullem přeruší spojení. Jen sousední platné body spojuje, poslední platný v plné variantě označí kruhem. Hodnoty mimo svislý rozsah ořízne _y, neautoranguje. Řadu neověřuje znovu a chybějící start/krok znamená bez křivky. Thin vypouští plochy, šrafy a bod, nikoli všechny čáry. Graf nevypočítává predikci ani nevysvětluje příčinu každé mezery.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-0a4e1bd70b2a5fa6"></a>
## `GlucoBiteFaceView._y`

**ID:** `SYMBOL-0a4e1bd70b2a5fa6` · **Zdroj:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:363`

```monkeyc
function _y(v as Number, gy as Number, gh as Number, vmin as Number, vmax as Number) as Number
```

Převede škálovanou hodnotu na výšku grafu.

**Vstupy, výsledek, účinky a meze:** Ořízne v do uzavřeného vmin..vmax a vrátí gy+gh−(v−vmin)×gh/(vmax−vmin). Menší hodnota je dole a větší nahoře. Nevaliduje nulový či opačný rozsah; interní volající používá pevné různé meze. Hodnota mimo osu je kreslena na jejím kraji bez zvláštního znaménka překročení.

**Návaznosti:** Volající, zdroj dat, návrat a chybové větve jsou popsány výše; [společný datový průchod](../../technika/garmin-cifernik.md) propojuje Face, widget a server.

<a id="symbol-2f8ef3a0c7f876c1"></a>
## `GlucoBiteFaceView._drawAod`

**ID:** `SYMBOL-2f8ef3a0c7f876c1` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:373`

```text
function _drawAod(dc as Graphics.Dc, round as Boolean, now as Number) as Void
```

Nakreslí větší úspornou plochu s glykémií, grafem, IOB i bolusem.

**Vstupy, výstup, stav, účinky a volající:** Volá ji onUpdate jen při spánku a vyžadované ochraně displeje. Posun sh=(minute%3-1)*3 v obou osách zůstává. Při označení h jako výšky displeje v pixelech má čas střed přibližně 0.17×h a cílovou výšku 0.16×h, glykémie 0.38×h/cílově 0.26×h, tenký graf začíná 0.53×h s výškou 0.16×h; h zde neznamená hodinu. Šířka grafu je 0.88 tětivy na kulatém/0.86 šířky na ostatním displeji. Při ST_OK řádek IOB/bolusu je 0.77 h, společný _drawIobRow s TINY/XTINY; stáří 0.87 h. IOB používá vlastní hranice stáří podle fetched, fmtBolus je stejný jako v plném režimu. Dále chybí delta, datum a tři horní pole; graf s thin=True nekreslí cílovou výplň, mřížku, šrafy nebo poslední bod. Zvětšená glykémie zde nemá dodatečný fit cyklus plné varianty. Rozložení/šířky/skutečné Always-On nejsou nově nativně změřené.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-352cd56a7f97afe1"></a>
## `FaceData.fmtBolus`

**ID:** `SYMBOL-352cd56a7f97afe1` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/FaceData.mc:182`

```text
function fmtBolus(now as Number) as String
```

Vytvoří relativní text posledního bolusu se samostatnou bránou důvěry v čerstvost dat.

**Vstupy, výstup, stav, účinky a volající:** Vstup je místní now a uložené fetched/bolusAt; výstup String. Nejprve level(iobAge(now))==2 vrací bolus ?, tedy i při známé dávce, pokud je odpověď starší než 60 min nebo fetched chybí. Potom null bolusAt dává bolus --. Jinak m=(now-bolusAt)/60: m<1→bolus ted, m<60→bolus N min, m<1440→bolus H h MM s dvoumístnou minutou, jinak bolus D d. Rovnost 60 min už hodinová větev, rovnost 24 h už dny. Při fetched přesně 60 min není první brána aktivní. Záporný rozdíl neclampuje zvlášť a také spadne do ted; parser neodmítá budoucí epochu. Volají _drawFull i _drawAod; žádný IOB nebo dávku nepočítá. Odvozené příklady a pravidla jsou zdrojové, bez vykonání Monkey C.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.

<a id="symbol-1e5e9c269e3ee5f3"></a>
## `GlucoBiteFaceView._drawIobRow`

**ID:** `SYMBOL-1e5e9c269e3ee5f3` · **Umístění:** `garmin-cifernik/GlucoBiteFace/source/GlucoBiteFaceView.mc:185`

```text
function _drawIobRow(dc as Graphics.Dc, cx as Number, y as Number, maxW as Number,
                         fonts as Array, parts as Array, cols as Array) as Void
```

Vycentruje několik textových částí s jednotlivými barvami do společného řádku.

**Vstupy, výstup, stav, účinky a volající:** Vstupuje kreslicí kontext, střed cx/y, maxW a souběžná pole fonts/parts/cols. Výchozí je poslední font; prochází nabídku a vybere první, pro který součet skutečných platformních šířek částí nepřevýší maxW. Potom znovu změří celou šířku, začne cx-total/2 a neprázdné části kreslí vlevo se svou barvou a průběžným posunem. Pokud se nevejde ani poslední font, stále jej použije: text nezkracuje/neklipuje/nezalamuje a maxW není zárukou výsledného vejití. Nevlastní validaci prázdné nabídky fontů nebo nesouladu počtů barev/částí; aktuální dvě volání předávají odpovídající pole. Volají _drawFull/_drawAod, návrat Void, vedlejší účinky jen kreslení.

**Kontext a meze:** [Předání bolusu a nové rozložení](../../technika/garmin-bolus-hodinky.md) · [cache](../../technika/garmin-current-cache.md) · [G1](../../technika/garmin-complications-g1.md) · [Face](../../technika/garmin-cifernik.md). Jde o čtení zdroje, nikoli nový běh Monkey C.
