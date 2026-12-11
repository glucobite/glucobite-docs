# Obrazovka asistenta katalogu

**Výpočtová identita:** `CALC-AI-WAIT-DISPLAY` — Minutes or hours/minutes shown until next local attempt.

[Technický rozcestník](README.md) · [Uživatelský postup](../uzivatel/asistent-katalogu.md) · [Reference celé stránky](../reference/mobile/asistent-obrazovka.md) · [Služba asistenta](asistent-sluzba.md) · [Připojení ChatGPT](chatgpt-obrazovky.md) · [Vydání](../zmeny/vydani.md)

AsistentPage převádí uživatelský dotaz na rozhovor a případný návrh importu katalogu. Sama neukládá jídlo ani událost deníku a nepočítá dávku. Tato kapitola pokrývá celý modul včetně fotografií, chybových větví a callbacků: **69 aktuálních významových karet**; dřívější 71 izolovaných kontrol doplňuje 58 kontrol společného U8 toku vybraných původních řídicích metod.

Změny U6 včetně fotografií a jejich převodu patří do sestavení APK **1.29.0+39**, doloženého 13.10.21:09. Poslední doložené sestavení a instalace jsou odlišná vrstva evidence. Oprávnění a služba v testech používají výslovné náhrady; kontrola není průchodem poskytovatelem ani Flutter renderem.

## Vstup a závislosti

Katalog nabízí **🤖 Zeptat se ChatGPT**. Jeho obsluha otevře AsistentPage nad hlavním navigátorem. Stránka si líně vezme sdílené AsistentKatalogu a SiwcSluzba z DI, pokud nedostala náhrady. Lze předat také otevření náhledu, nastavení, odkazu, výběr a převod snímku.

Výchozí náhled je MealCatalogImportPage se zdroj=ai a přesně předaným dokumentem. Výchozí přihlášení je ChatGptNastaveniPage. Obě podstránky používají [root navigaci](chatgpt-obrazovky.md), čekají na návrat a zachovávají stav původní konverzační stránky. Z návratu náhledu samotná stránka neodvozuje, kolik položek bylo skutečně uloženo.

~~~mermaid
flowchart TD
    K[Katalog: Zeptat se ChatGPT] --> S[Načtení stavu SIWC]
    S -->|bez oprávnění| N[Vysvětlení a Nastavení]
    N --> S
    S -->|oprávnění dostupné| C[Konverzace a místní počet]
    C --> T[Text a případná fotografie]
    T --> A[Služba asistenta]
    A -->|chyba| E[Chybová bublina a dostupné akce]
    E -->|ruční opakování| A
    A -->|úspěch| H[Text a historie v paměti]
    H -->|návrh položek| P[Náhled importu se zdrojem AI]
    P -->|návrat| C
~~~

## Načtení, přihlášení a oprávnění

Při initState se spustí načtení bez čekání. Dokud _stav chybí, build ukazuje spinner. stav() ze SIWC vrací některý z přihlášených, nepřihlášených, chybových či čekajících stavů. Jakákoli výjimka tohoto čtení se převádí na nepřihlášení s důvodem ulozisteNecitelne.

Konverzace je dostupná pouze pro SiwcPrihlaseno s asistentPovolen=true. Přihlášení bez scope ukáže chybiOpravneni a cestu do Nastavení. Ostatní stavy ukážou vysvětlení; přihlašování je řízené v Nastavení a tato stránka nemá jeho samostatný průběhový formulář.

Po načtení oprávněného stavu následuje čtení místní kvóty a [kontrola uvítání](chatgpt-obrazovky.md). Při návratu z Nastavení se postup opakuje. Pokud již stránka není připojená, pozdní stav se neuloží. Souběh dvou čtení ale nemá pořadové číslo; mounted není kontrola aktuálnosti účtu.

## Co stránka uchovává

| Hodnota | Účel a životnost |
|---|---|
| _zpravy | Všechny uživatelské, úspěšné a chybové bubliny daného State. Bez místního limitu počtu. |
| _historie | Úspěšné uživatelské a asistentovy tahy pro další dotaz. Služba z nich vybírá posledních šest jednotlivých zpráv. |
| _pole | Rozepsaný text; při odeslání se vyprázdní ještě před síťovým výsledkem. |
| _fotka a _zamer | Právě přiložené bajty a interpretace etiketa/talíř. |
| _posledniDotaz a _posledniFotka | Vstup opakovaného pokusu. Snímek se po úspěchu nastaví na null, po chybě zůstává. |
| _zivyText | Průběžný text právě běžící odpovědi. |
| _zbyva a _casDoDalsiho | Poslední přečtený místní počet a čekání, bez timeru. |
| _webOznameno | Nedostupnost hledání na webu již byla v tomto State vysvětlena. |

Kolekce konverzace se zde nepersistují. To neznamená, že celý tok nemá jiné zápisy: služba udržuje kvótu a nastavení profilu, systémový výběr fotografií může používat cache a poskytovatel obdrží odeslaný obsah. Přesné hranice vysvětlují [datový tok](asistent-data-a-odpoved.md) a [místní limit](asistent-mistni-limit.md).

## Odeslání z editoru

Helper trimuje text. Prázdný text bez fotografie, běžící dotaz nebo připravovaný snímek znamená návrat bez změn. S fotografií může být text prázdný; [fotografický helper](asistent-data-a-odpoved.md) doplní dotaz podle záměru.

Před spuštěním služby se editor vymaže, přidá se uživatelská bublina a z pracovního náhledu zmizí snímek i chyba přílohy. Bublina nese jen štítek fotografie, ne její bajty. _odeslat vytvoří cancel token, označí běh a uchová poslední vstup pro opakování.

Historie se kopíruje do nového seznamu. Další změna seznamu stránky proto nemění již předaný seznam. Obsah jednotlivých AsistentTah je neměnný text; o délce odesílaného kontextu rozhoduje služba. Fotografie jde pouze do fotografické varianty dotazu. Automatická opakování služby a ruční opakování po chybě ji mohou odeslat znovu.

Průběžný callback přebírá celý zatím sestavený text, nahradí _zivyText a naplánuje posun dolů. Živá i výsledná bublina používají prostý Text; HTML ani pokyny modelu se zde nevykonávají. Posun používá jumpTo konce po snímku UI a neověřuje, zda uživatel právě čte starší zprávu.

## Úspěch, chyba a náhled

Při úspěchu se do historie přidá uživatelův text, u snímku s textovým zástupcem „(fotka obalu)“ nebo „(fotka jídla)“. Bajty do dalších historických tahů nejdou. Asistentův tah je trimovaný text; pokud chybí a existuje návrh, je to technické shrnutí celkového počtu navržených položek. Prázdný text bez návrhu nepřidá asistentův historický tah.

Ve viditelné odpovědi zůstane text, poznámka návrhu a tlačítko **Zkontrolovat položky**. Jeho počet znamená zobrazené položky, včetně případných neplatných; není to slib počtu úspěšně uložených jídel. Při oříznutí se ukáže vysvětlení rozdílu mezi celkem a zobrazenými. Jednorázové upozornění na nedostupný web se řídí příznakem odpovědi, nikoli dodatečným ověřením zdrojů.

Konkrétní AsistentChyba se zachová v chybové bublině. Jiná výjimka služby se převede na chybaOpenAi, takže obecná hláška nemusí dokazovat problém u poskytovatele. Neúspěšný dotaz se nepřidá do historie modelu; ve viditelném rozhovoru zůstane uživatelská zpráva a chyba.

Finally u připojené stránky zruší příznak běhu, živý text a cancel token. Potom se znovu načte kvóta. Katalogový režim otevírá návrh v importu; při poOdpovedi jej předá režimu Jídlo s AI, včetně samotné katalogové shody. Chyba otevření náhledu již leží mimo catch odesílání: může se šířit, přestože odpověď i návrh zůstaly v konverzaci. Po návratu lze stejný návrh otevřít tlačítkem ve starší bublině. [Import katalogu](../uzivatel/import-katalogu.md) provádí vlastní validaci a výběr k uložení.

## Fotografie a převod

Po klepnutí na fotoaparát se nabídne **Fotoaparát** nebo **Galerie**. Zrušení panelu nebo systémového výběru zachová dřívější přílohu. Výjimka pickeru přidá vysvětlení fotkaNenactena, ale starý snímek také zachová. Naproti tomu úspěšně načtený nový soubor, který neprojde přípravou, starou přílohu odstraní.

Příznak přípravy se nastaví až po návratu pickeru. Původní pripravitFotku pak buď přijme podporované bajty, nebo zkusí převod a zmenšení. Formát, přesné hranice 1 500 000 bajtů, možné konverze a nativní omezení jsou v [samostatném výkladu](asistent-data-a-odpoved.md). Text „jakýkoli obrázek“ v záznamu změny není technickou zárukou dostupnosti dekodéru.

Miniatura má 56×56. Selhání Image.memory ji nahradí ikonou, ale neodstraní bajty ani nenastaví chybu přípravy. Schopnost vykreslit miniaturu a přijetí souboru pomocníkem jsou oddělené.

Odebrání nastaví pouze _fotka a _vadaFotky na null. Nezruší probíhající převod ani snímek posledního neúspěšného dotazu. Tlačítko odebrání je při převodu dostupné, pokud neběží dotaz a stará příloha je stále vidět. Kontrola doložila, že pozdější výsledek převodu snímek znovu připojí. Stejně tak lze během přípravy změnit záměr pro následné odeslání.

## Limity a dostupnost ovládání

| Prvek | Kdy je blokovaný |
|---|---|
| Přiložit fotku | Běží dotaz, zobrazený místní zbytek je nejvýše nula nebo probíhá převod. |
| Odeslat | Za běhu je nahrazen Zastavit; jinak blokuje vyčerpaný zbytek nebo převod. |
| Textové pole | Pouze za běhu dotazu. |
| Odebrat fotografii a změnit záměr | Pouze za běhu dotazu. |
| Zkontrolovat starší návrh | Za běhu dotazu. |
| Zkusit znovu | Jen poslední chybová bublina s opravitelným důvodem; za běhu vypnuté. |
| Správa využití a přihlášení z chyby | Nemají obecnou blokaci běžícího nového dotazu. |

Čtení počtu a čekání proběhne postupně; při selhání kteréhokoli z obou zůstanou obě staré hodnoty. Odpočet se automaticky nemění. Po přirozeném vypršení místní kvóty proto může stránka stále ukazovat vyčerpání a blokovat tlačítko, dokud se údaje nenačtou znovu. Nové otevření asistenta provede nové čtení.

Odeslání z klávesnice volá helper bez vlastní kontroly _zbyva. Není to obejití limitu služby: skutečná kvóta se tam ověřuje znovu. Rozdíl jen ukazuje, proč dostupnost tlačítka a kontrola odeslání nejsou jedna podmínka.

TextDoby pracuje s celými sekundami: ceil(inSeconds/60), nejméně jedna minuta; od 60 minut použije hodiny a zbytek. Například 61 s → 2 min, 3599 s → 1 h 0 min, ale 60,5 s → 1 min kvůli ztrátě zlomku před zaokrouhlením. Číslo je formátovaný poslední údaj, nikoli závazný okamžik obnovení poskytovatelovy kvóty.

## Opakování, zastavení a odchod

Ruční opakování zachová poslední text i snímek a nepřidá druhou uživatelskou bublinu. Jen při limitPlanu resetuje místní pauzu služby; neobnoví vyčerpaný plán ani místní počet. Helper opakování nekontroluje přípravu nové fotografie, takže se tyto dvě činnosti mohou překrýt.

Zastavit dokončí cancel token. O chybovém výsledku rozhoduje služba; UI samo nepředstírá, že zpracování u poskytovatele skončilo. Při dispose se zrušení vyvolá také a oba controllery se uvolní. Pozdní úspěšná odpověď po unmount nepřidá historii ani neotevře import. Nativní cache, již odeslaný požadavek a paměťové vynulování tímto postupem ověřené nejsou.

## Hranice identity účtu

Stránka při návratu z přihlášení znovu načte _stav, ale **nevyčistí zprávy, historii, poslední dotaz, neúspěšnou fotografii ani staré návrhy**. Kontrola s připojením A a následně B doložila předání starého textového kontextu do dalšího volání služby po změně stavu.

Nejde o nové čtení zdravotní databáze a test nepoužil skutečné účty. Jde o chybějící vazbu RAM konverzace na identitu. Starší bublina s přihlašovací akcí navíc může otevřít Nastavení během nového dotazu. [Služba sama](asistent-sluzba.md) nemá úplnou ochranu proti pozdní odpovědi starého účtu.

Uživatelský postup proto doporučuje před přechodem k jinému ChatGPT účtu konverzaci zavřít a po změně otevřít novou. Bez tohoto kroku nelze tvrdit, že nový účet dostane jen nově napsané zprávy.

## Rozsah ověření

Původní metody byly vykonány s řízenými Future a výslovnými nosiči State, widgetů panelu, navigatoru, controllerů, služby a SIWC. Použité chyby, datové typy, konstanty, fotografická příprava a vybrané české texty pocházejí z daného snímku kódu. Testy zahrnují zrušení, pozdní výsledky, změnu účtu, výpadky čtení, opakování snímku a chybu navigace.

Vizuální build strom, skutečné systémové oprávnění, dekodér, síť, předplatné a zařízení se v těchto 71 kontrolách nespouštěly. Scénáře pro pořízení snímků jsou evidované samostatně. Kód, kontrolované chování a skutečná instalace zůstávají oddělené.

[Rozšíření U8 pro Jídlo s AI](jidlo-s-ai.md) doplňuje nadpis, úvod, předběžné hledání, seznam názvů, výsledkový callback a ruční alternativu. Jeho souběhy a seznam shody se posuzují podle současného kódu, ne pouze původního importního postupu.
