# Inzulin, pera, náplně a prostřiky

[Rozcestník](../README.md) · [Jídlo a návrh](jidlo-a-navrh.md) · [IOB](../medicina/iob.md) · [Technické čtení pera](../technika/nfc-pera.md)

GlucoBite eviduje dávky z ručního zápisu nebo z paměti pera. Neukládá se tím příkaz k podání inzulinu. **Potvrzený návrh**, **zapsaná dávka**, **načtený záznam pera** a **skutečné podání** mají odlišný význam. Správnost množství, času, typu inzulinu a označení prostřiku ovlivňuje následný odhad aktivního inzulinu (IOB).

[Úplná správa per, náplně a jehly](sprava-inzulinovych-per.md) obsahuje přesné kroky editoru, oddělené výsledky uložení/synchronizace/skladu, mez zrušení výměny jehly a smazání konfigurace. Klepnutí na kartu pera otevře úpravu, ne volbu aktivního pera pro příští podání.

## Přidat pero

Otevřete **Menu → Inzulínová pera → Přidat pero**. Průvodce **Přidat pero** má pět kroků. Otevře se také při přidávání před prvním skenem nebo po načtení dosud neznámého pera. Druhá cesta už může nést skutečný serial a připravené dávky; není totožná s novým čtením.

Před importem ověřte skutečný obsah pera. Uložení konfigurace, načtení a místní zápis dávek, označení prostřiků, sklad a serverová synchronizace jsou oddělené kroky. Zavření průvodce již provedené kroky nevrací. Tento postup je zkontrolovaný podle kódu; nový fyzický NFC průchod dokumentátora nebyl proveden.

### 1. Název a model

1. V **Jak chcete pero pojmenovat?** zkontrolujte pole **Název**, předvyplněné jako NovoPen 6. Pro **Další** je potřeba neprázdné jméno; pole dovoluje nejvýše 50 znaků.
2. V **Model pera** lze vybrat NovoPen 6 nebo NovoPen Echo Plus a volbu opět zrušit. Model není pro pokračování povinný. Pokud ponecháte jméno přesně podle jednoho z těchto modelů, výběr druhého jej může přejmenovat; vlastní název se takto nepřepisuje.
3. U Echo Plus se zobrazuje aplikační upozornění. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) zní **Pero čtěte s kolečkem na 0, po dokončené dávce a ne rychle po sobě s jinou aplikací.**; APK 1.48.1+65 a starší před ním dodávalo, že ověřená podpora je zatím jen pro NovoPen 6. Samotná tato volba nedokládá, že právě vaše pero bylo fyzicky ověřeno. Model může později doplnit také heuristika skenu.

Zvolte **Další**. **Zpět** v dalších krocích zachovává rozepsané údaje. Křížek nahoře průvodce zavře; jeho význam po importu se liší od odchodu před prvním uložením.

### 2. Typ a podtyp inzulinu

V **Jaký typ inzulínu pero obsahuje?** vyberte **Rychlý (rapid)**, **Pomalý (bazální)** nebo **Smíšený** (v nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71); starší APK psalo **Pomalý (long)**). U rychlého je nutné zvolit také podtyp: Fiasp (faster aspart), NovoRapid (aspart), Humalog (lispro), Apidra (glulisine), případně **Jiný / Nevím**. Tento průvodce má užší nabídku než editor stávajícího pera; samostatná volba Lyumjev zde není.

Jméno a model pera nejsou automatickou náhradou správného typu obsahu. Krátké texty karet ještě uvádějí pevné DIA/peak. Nejsou úplnou specifikací současných osobních parametrů [IOB](../medicina/iob.md) ani nezávislým klinickým potvrzením. Před uložením dávkových záznamů ověřte vybranou kombinaci.

### 3. Barva

V **Vyberte barvu pera** zvolte barvu pro orientaci a pokračujte **Další**. Sdílený volič umožňuje i vlastní barvu; jeho podrobný postup je v [barvě a obnově pera](#barva-a-obnova-pera). Barva nemění druh inzulinu. V tomto kroku se konfigurace ještě neukládá.

### 4. Náplň a jehla

V kroku **Náplň a jehla** je **Hlídat zbývající inzulín** zpočátku zapnuté. Předvyplněno je 300 U plné kapacity, 300 U zbývajícího množství a 50 U prahu. Jsou to předvolby aplikace, nikoli měření náplně nebo výrobní či klinické schválení.

1. V **Objem plné náplně (U)** zadejte známou kladnou kapacitu.
2. V **Aktuálně zbývá (U)** zadejte známý kladný zůstatek nejvýše do plné kapacity. Nula při zapnutém hlídání v tomto kroku blokuje **Další**; od pozdější korekce existujícího pera se toto pravidlo liší.
3. V **Práh upozornění (U)** zadejte nezápornou hodnotu, nebo pole ponechte prázdné. Prázdné se při konečném uložení doplní na 50 U, ne na nulu. Práh se zde automaticky neomezuje plnou kapacitou.
4. **Doporučit** převezme vlastní zásobní odhad z evidovaných dávek vybraného typu. Během jeho načítání je toto tlačítko vypnuté. Při nedostatku dat nebo chybě se nynější text pole nezmění. Nápověda může přesto říkat „ponechán výchozí práh 50 U“; pokud jste číslo dříve upravili, přečtěte skutečný obsah pole.
5. Chcete-li vypnout evidenci náplně, změňte **Hlídat zbývající inzulín**. Zadané texty se v rozepsaném průvodci zachovají, ale tato náplňová pole se při vypnutém hlídání do konfigurace neuloží.
6. Volitelné **Hlídat výměnu jehly** je zpočátku vypnuté. Po zapnutí vyplňte kladné celé **Výměna po počtu vpichů**; předvyplněné je 4. Tento průvodce nemá stejný přepínač 1–30 jako editor stávajícího pera. Nastavení je vlastní připomínka, ne odborné schválení opakovaného použití.

Číselná pole náplně přijímají čárku i tečku. Přítomnost číselné klávesnice sama nezaručuje úplnou kontrolu konečnosti nebo všech mezí. Před pokračováním ověřte skutečná čísla a jednotky. Doporučení prahu není doporučením dávky inzulinu.

### 5. Nový sken nebo již připravené dávky

Před čtením je možné zapnout **Automaticky rozpoznat prostřik** a upravit jeho pravidlo. Výchozí stav je vypnuto. Pravidlo může být uložené a použité už při prvním importu, nikoli teprve při závěrečném **Hotovo**. [Význam a meze prostřiků](#automaticky-rozpoznat-prostřik) jsou oddělené od fyzického měření dávky.

Při běžném přidání uvidíte **Naskenujte pero přes NFC** a **Zahájit skenování**. Po spuštění se může nejprve zobrazovat pokyn k přiložení a poté **Čtu pero… držte ho u telefonu, dokud nebude hotovo.** Aplikace má společnou bránu souběžného čtení a pauzu mezi pokusy; při jejím odmítnutí ukáže důvod. [Běžné čtení a řešení chyby](#načíst-dávky-přes-nfc) mají vlastní návaznosti.

Pokud průvodce otevřel předchozí sken s neprázdným seznamem dávek, uvidíte **Dávky z naskenovaného pera jsou připravené** a **Uložit dávky (počet)**. Tato akce nezačne další NFC čtení. Nejprve ověřte typ z kroku 2; import jej přiřadí záznamům spolu s vybraným podtypem. **Zkusit znovu** v této větvi opakuje import, nikoli čtení pera.

Výsledek **Načteno … nových dávek** znamená místní vložení. **Duplikátů přeskočeno** znamená rozpoznané starší řádky, **Žádné nové dávky** nepotvrzuje, že se podání nestalo. Následná synchronizace a požadavek na celý přepočet IOB běží odděleně. Dokončení této obrazovky není potvrzením serveru ani dokončeného přepočtu. Nově uložené záznamy mohou podle samostatných pravidel zrušit odpovídající [dnešní připomínku dávky](../technika/denni-pripominka-stav.md). Zrušení připomínky samo neověřuje fyzické podání.

**Dávky bez velikosti: …** upozorňují na časové záznamy bez použitelných jednotek. Počet v tomto výsledku je počet předaný skenem, nikoli nutně počet právě nově uložených neúplných položek. Doplnění probíhá později podle [dávky neznámé velikosti](#dávka-neznámé-velikosti).

Při automatickém označení se může nabídnout **Vrátit celé načtení**. Vrací označení prostřiků, ne import dávek. Souhrnná hláška o vrácení není v současné obrazovce spolehlivým potvrzením úspěchu všech jednotlivých změn: počet skutečně úspěšných návratů se v této hlášce nevyhodnocuje. Ověřte dotčené záznamy v historii před dalšími úpravami.

### Dokončení, přeskočení a odchod

Bez ukončeného pokusu lze použít **Přeskočit sken**. Konfigurace se uloží i bez nového čtení. Pokud průvodce žádný serial dosud nemá, vytvoří místní identifikátor manual-…; dříve předaný serial však zachová i při přeskočení. Novější zdrojové chování ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) ukazuje takové ID v seznamu per, v úpravě pera a v panelu čtení jako **přidáno ručně (bez NFC)**; starší APK 1.41.0+55 zobrazuje technické manual-…. Uložené ID se tím nemění. Samotné přeskočení nepřidá připravené dávky do historie.

**Platnost vydání k 17. listopadu 2026:** majitel hlásí instalaci APK 1.42.0+56 dne 1. listopadu, 1.43.0+57 dne 4. listopadu, 1.46.0+60 dne 12. listopadu (přes 1.44.0+58; 1.45.0+59 se neinstalovalo, [doklady instalace](../zmeny/vydani.md#nasazeni-syai-hc-20261112)), 1.46.1+61 dne 16. listopadu a nyní používaného 1.46.2+62 dne 17. listopadu (pokaždé přes předchozí verzi, [doklady](../zmeny/vydani.md#vydani-darovani-20261117)). [Doklady run5/run6](../zmeny/vydani.md#run5-nenasazeno) rozlišují sestavení, nasazení serveru a instalaci. Tyto doklady nenahrazují původní zdrojový přezkum ani nový průchod tímto postupem na telefonu.

Po ukončeném pokusu se nabízí **Hotovo**, a to i po chybě čtení nebo importu. Tlačítko proto samo není důkaz úspěšného čtení. Před opakováním nebo dokončením po chybě ověřte historii: některé dávky mohly být uložené před selháním dalšího kroku.

Záznamy se vkládají už akcí skenu/importu, před závěrečným uložením konfigurace. **Zpět**, křížek nebo systémový návrat je nemaže. Návrat do kroku 2 a změna typu rovněž zpětně nepřepíše již vložené dávky. Zkontrolujte typ před importem; při dodatečné opravě postupujte přes skutečnou historii, nikoli předpokladem, že další **Hotovo** přerazítkuje starý import.

**Hotovo** nebo **Přeskočit sken** nejprve ukládá konfiguraci místně. Datum náplně a jehly se u zapnutého hlídání při tomto uložení nastavuje na aktuální čas; samo to nedokládá, kdy jste je fyzicky vyměnili. Krok pera není v tomto průvodci samostatné pole; po přidání jej lze zkontrolovat ve [správě per](sprava-inzulinovych-per.md).

Po místním uložení se může otevřít **Naskladnit do zásob**. Jde o náhradní plné kusy, ne novou dávku ani odečet používané náplně. **Teď ne** nabídku zavře a již uložené pero ponechá. Podrobná čísla a nejistý síťový výsledek vysvětluje [naskladnění v průvodci](naskladneni-v-pruvodci.md).

Během dokončování vyčkejte a neodcházejte současně jinou navigací. Hlavní dokončovací brána chrání opakované volání, ale tlačítka ani křížek nepředstavují úplný zámek celého průchodu. Po čekání na nabídku zásob se průvodce pokouší zavřít zachycenou navigací. Odchod v průběhu není společným rollbackem a může narušit očekávaný návrat.

Po běžném dokončení se vraťte do **Inzulínových per** a ověřte název, ID, typ a evidenci. Pokud se objeví **Chyba při ukládání pera: …**, nejprve ověřte skutečný místní stav; chyba mohla přijít po některém dřívějším zápisu. Místní úspěch není potvrzení serverové zálohy ani mapování podtypu. To se pro některé rychlé typy odesílá až po zavření a případná chyba se jen loguje; **Jiný / Nevím** tuto novou serverovou mapu při dokončení nevytváří.

[Úplná technika průvodce](../technika/pridani-pera-pruvodce.md) odděluje jednotlivé stavy a úspěchy. [Správa již přidaných per](sprava-inzulinovych-per.md) je samostatný postup. Telefon, snímky, skutečný účet a NFC nebyly pro tento dokument spuštěny.

## Načíst dávky přes NFC

Doložená podpora fyzického čtení v podkladech je pro **NovoPen 6** a podle záznamu projektu z 24. 11. 2026, kdy čtení potvrdil majitel, i pro **NovoPen Echo Plus**. Model Echo Plus má vlastní označení a krok 0,5 U. V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) má dlaždici **NFC chytré pero s pamětí dávek (krok 0,5 U)** a na omezené ověření už neupozorňuje; APK 1.48.1+65 a starší uvádělo, že ověřená podpora je zatím jen pro NovoPen 6. Přítomnost volby modelu není důkazem ověření všech per.

1. Ověřte přihlášený účet a konfiguraci fyzického pera v **Inzulínových perech**, zejména skutečný typ a podtyp inzulinu.
2. Otevřete akci **Skenovat**. Při chybějícím peru použijte **Přidat pero →**, dokončete průvodce a vraťte se ke čtení.
3. Přiložte pero podle výzvy a vyčkejte na dokončení přenosu. Během **Čtu pero…** jej držte na místě.
4. Po výsledku porovnejte počet nových dávek, duplikáty a případná neznámá množství. U neznámého pera nejprve určete správný inzulin v nabídnutém průvodci.
5. Otevřete [Deník](denik.md), ověřte čas, množství a označení prostřiku; následně zkontrolujte [synchronizaci](synchronizace.md).

Před čtením musí být znám typ inzulinu přiřazený k peru. Akce **Skenovat** při chybějící konfiguraci nabídne **Přidat pero →**. Přiložte pero k NFC čtečce telefonu, s dávkovacím kolečkem na 0 a po dokončeném použití pera. Držte jej přiložené po dobu hlášky **Čtu pero… držte ho u telefonu, dokud nebude hotovo.**

Bez zachycení pera čekání skončí po 90 sekundách. Tento limit už běžící přenos neukončuje. Po chybě použijte **Zkusit znovu** až po zobrazeném odpočtu; nový pokus se sám po chybě nespouští. Po dokončení či přerušení aplikace vyžaduje alespoň pět sekund před dalším čtením a nepovolí dvě současná čtení. Při ztrátě spojení pero znovu přiložte; při výzvě k nastavení kolečka na nulu proveďte tuto změnu před opakováním. Čtení rychle po jiné aplikaci může narazit na ukončené spojení pera.

**Telefon bez NFC nebo vypnuté NFC.** V novějším zdrojovém chování ([doklady vydání](../zmeny/vydani.md#run5-nenasazeno)) se při vypnutém NFC čtení vůbec nezahájí a hned se ukáže **NFC je vypnuté. Zapněte ho v Nastavení telefonu (Připojená zařízení → NFC) a zkuste to znovu.** Název položky v nastavení se může mezi telefony lišit. Telefon bez NFC hlásí **Tento telefon nemá NFC, pero se proto nedá načíst.** Pero pak lze přidat bez načtení a dávky [zapisovat ručně](#zadat-dávku-ručně). Pokud se čtečku nepodaří spustit, objeví se **Čtečku NFC se nepodařilo spustit. Zkuste to znovu, případně telefon restartujte.** Žádná z těchto hlášek nic neuloží ani nesmaže. Starší APK 1.41.0+55 zapnutí NFC předem nekontroluje: panel podle kódu čeká do 90sekundového limitu a průvodce až do zrušení; bez NFC hlásí panel obecnou chybu čtení a průvodce technický text INIT_ERROR.

Výsledek rozlišuje:

| Výsledek | Význam |
|---|---|
| **Načteno … dávek** | Nové záznamy se známým množstvím vložené do místní databáze. |
| **přeskočeno — duplikáty** | Záznamy rozpoznané jako již přenesené; nejde o chybějící dávky jen proto, že se znovu nevložily. |
| **Žádné nové dávky** | Tento průchod nepřidal nové záznamy. Neprokazuje, že inzulin nebyl použit. |
| **Žádné nové dávky se známou velikostí** | Mohou existovat neúplné záznamy popsané níže. |
| **Neznámé pero** | Je potřeba přiřadit správný typ inzulinu v průvodci. |
| Hláška o prostřiku | Zkontrolujte jednotlivé označené záznamy a případně použijte **Vrátit**. |

Zavření panelu během čekání požádá o zrušení čtení. Pokud již import uložil dávky, zavření je neodstraní a navazující kroky mohou pokračovat. Při chybě nejprve zkontrolujte Deník: část dávek mohla být uložená před selháním dalšího zápisu.

Následuje synchronizace a přepočet navazujících údajů. Počet načtených dávek neznamená automaticky počet nových dávek již potvrzených serverem.

## Možná dvakrát zapsaná dávka

Po importu nových dávek může aplikace nabídnout kontrolu podobného ručního záznamu. **Ano, je to tatáž** ještě otevírá potvrzení smazání ručního záznamu; **Ne, jsou to dvě dávky** oba ponechá. Zavření bez volby rovněž nic nemaže. [Úplný postup a význam upozornění v Deníku](dvoji-zapis-davky.md).

## Dávka neznámé velikosti

Pero může předat čas bez použitelného počtu jednotek. Aplikace takový záznam vede v **Dávkách neznámé velikosti**. Do IOB se nepočítá; zobrazené IOB proto v této situaci nemusí obsahovat všechen podaný inzulin. Není to záznam o 0 U.

**Doplnit** otevře ruční formulář s časem původního záznamu. Vyplňte množství a typ pouze podle známého skutečného údaje. Po uložení se neúplný záznam označí vyřešený. **Nebyla to dávka** odloží daný neúplný záznam jako nepovažovaný za dávku; nevytváří náhradní číselnou dávku. Starší neúplné záznamy nad 14 dní se při importu nepřenášejí a aplikace uvádí jejich počet.

Upozornění aplikace u této situace výslovně říká dávku neopakovat a ověřit glykémii. Samotná neznámá velikost nesmí být vykládána jako důkaz, že inzulin chybí. Návrh dávky a vlastní postup řešte podle aktuální situace a dohodnutého léčebného plánu.

## Zadat dávku ručně

Formulář lze otevřít i přes **Zapsat dávku ručně** na [kartě návrhu](karta-navrhu.md#zapsat-dávku-ručně-přímo-z-karty). Otevření ani předvyplnění samo dávku neuloží; tutéž dávku nepřidávejte současně ručně i pozdějším načtením pera.

V akci **Přidat dávku** vyberte **Rychlý (bolus)** nebo **Pomalý (bazální)**. U rychlého zvolte podtyp. Tlačítka množství mění údaj po 0,5 U. Běžné otevření začíná na 1 U a z této hodnoty lze snížit na 0,5 U. Nová cesta z karty může převzít jiné kladné množství bez dalšího zaokrouhlení; zkontrolujte je před uložením. Počáteční hodnota je pouze předvyplnění. Ovladač plus zde nemá horní mez. To není prohlášení o přípustné dávce; kontrolujte zadávaný údaj.

Otevřete **Čas aplikace** a vyberte skutečný čas. Běžný formulář dovoluje posledních sedm dní; při doplňování starší neúplné dávky zahrne i její původní datum. Budoucí čas odmítne. Volitelně doplňte poznámku a **Nová jehla**, pokud tato dávka představuje první použití nové jehly.

**Uložit** nejprve zapíše dávku místně. Při chybě místního zápisu zůstane formulář otevřený s hláškou **Dávku se nepodařilo uložit. Zkuste to znovu.** Opakovaný stisk během ukládání je blokovaný a stejný formulář používá stabilní identifikátor proti dvojímu vložení. Po úspěchu se formulář zavře. **Dávka inzulínu uložena** dokládá místní zápis; synchronizace běží následně a její pozdější síťová chyba nemusí tuto hlášku změnit.

K běžné nové rychlé dávce se může připojit dosud čekající návrh kalkulačky. Doplnění neznámé starší dávky tuto vazbu záměrně nevytváří. Uložení dávky může uspět i při následném neúspěchu potvrzení návrhu na serveru. Neopakujte již zapsanou dávku jen kvůli této oddělené chybě.

## Automaticky rozpoznat prostřik

V nastavení pera lze zapnout **Automaticky rozpoznat prostřik**. Výchozí stav je vypnuto. Pravidlo platí pro záznamy importované z téhož pera, ne pro ruční zápisy:

- Záznam musí mít kladné množství nejvýše nastavený limit, výchozí 2 U.
- Za ním musí následovat časově pozdější záznam do zvoleného okna, výchozí pět minut. Následující záznam nemusí být větší.
- Alespoň jeden z dvojice musí pocházet z aktuálního importu. Poslední záznam bez následníka zůstane dávkou; může se posoudit při dalším skenu.
- Ručně vrácené označení se při uchované značce znovu automaticky nenastaví.

V dialogu pera přepněte **Automaticky rozpoznat prostřik**. Po zapnutí tlačítky minus/plus upravte limit po 0,5U a okno po jedné minutě; na mezích se příslušné tlačítko vypne. Samotná změna ovladače ještě není trvalé uložení — dokončete potvrzení nadřazeného dialogu pera. Limit je nastavitelný od 0,5 do 4 U po 0,5 a okno od jedné do deseti minut. Jde o odhad podle posloupnosti záznamů, nikoli o měření toho, kam inzulin skutečně odešel. Po skenu aplikace ukáže, co označila. **Vrátit** znovu zahrne záznam jako dávku; při prvním importu v průvodci je dostupné i **Vrátit celé načtení** pro automatická označení tohoto importu. Tato akce neruší import dávek jako takový. V průvodci souhrnná hláška nevyhodnocuje počet skutečně vrácených označení; i po ní ověřte jednotlivé záznamy v historii.

Při částečném selhání označování může být některý řádek změněný, i když není ve vráceném seznamu úspěchů. Také úspěšné **Vrátit** nemusí při chybě úložiště zachovat ochranu proti budoucímu automatickému označení. Skutečný stav lze zkontrolovat v historii. [Přesné pravidlo a meze](../medicina/prostriky.md) rozlišují tyto situace od běžného výsledku skenu.

Prostřik se vynechá z navazujících výběrů dávek pro IOB. Spotřeba náplně se zachovává, protože inzulin z pera odešel. Změnu označení lze provést i v historii, přepínač **Prostřik (test průtoku)** (ve starším APK **Průtok pera (priming)**). Při selhání vrácení aplikace odkáže právě na tuto úpravu.

## Náplň, jehla a zásoby

Vnitřní potvrzení výměny nebo korekce náplně mění jen rozpracovaný formulář; dokončete i hlavní **OK** pera. Korekce zbývajícího množství nemění datum výměny a neodečítá sklad. [Postup náplně a opakování stejného skladového odečtu](sprava-inzulinovych-per.md#náplň-odhad-práh-a-výměna) rozlišuje tyto výsledky.

V kartě pera zapněte **Hlídat zbývající inzulín**. Zobrazí se **Zbývá: … / … U**, práh upozornění a podle dostupné historie přibližný počet dávek či dní. **Doporučit** odvozuje práh z dosavadní spotřeby. V průvodci při nedostatku dat nebo chybě ponechá nynější text pole, který už mohl být ručně změněný; v editoru stávajícího pera je dostupnost tlačítka navázaná na jeho vlastní načtený odhad. Projekce není zjištění skutečného obsahu náplně.

**Náplň vyměněna** nastavuje novou evidovanou náplň a čas výměny. **Upravit zbývající** opravuje odhad stávajícího množství. Rozlišujte je: historické dávky před časem výměny se při následném NFC importu nemají odečíst z nové náplně. Po výměně může aplikace odečíst položku ze zásob. Pokud tento krok selže, zobrazí **Zásobu inzulínu se nepodařilo odečíst** a **Zkusit znovu**; uložení konfigurace pera a odečet skladu jsou oddělené operace.

Ruční dávka bez sériového čísla se pro spotřebu přiřadí sledovanému peru stejného typu. Je-li jich více, použije se naposledy zvolené pro tento typ nebo první vhodné. Záznam proto nemusí bez dalšího určit fyzické pero, ze kterého jste dávku podali. Zkontrolujte odhad náplně, máte-li několik per stejného typu.

**Hlídat jehlu** vede počítadlo záznamů od její výměny. **Jehla vyměněna** počítadlo vynuluje; **Nová jehla** při zápisu dávky nastaví tuto dávku jako první. NFC počítadlo pracuje s novými kladnými záznamy po evidovaném čase výměny a samo neprokazuje skutečný počet vpichů do těla. Nastavený počet použití je uživatelská připomínka, nikoli odborné schválení opakovaného použití jehly.

U jehly se **Jehla vyměněna** již v rozpracovaném editoru pokusí zrušit její připomínku a odložení. Pozdější **Zrušit** hlavního dialogu tento účinek nevrací, i když zahodí změnu počítadla konfigurace. [Celý postup a tato mez](sprava-inzulinovych-per.md#jehla-a-připomínka).

## Upravit nebo smazat konfiguraci

Úprava pera obsahuje název, Pen ID, model, typ, podtyp, barvu a nastavení evidence. **Krok pera (pro „Na pero“)** vybírá 1 U nebo 0,5 U. Mění zaokrouhlený řádek „Na pero“ v návrhu, ne základní výpočet kalkulačky. Potvrďte uložení; při chybě se objeví **Pero se nepodařilo uložit — nic se nezměnilo, zkuste to znovu.**

Při hlavním potvrzování už pole neměňte a vyčkejte; vypnutí OK/Zrušit není celkové uzamčení formuláře. Obecná hláška „nic se nezměnilo“ může být použitá i při chybě odděleného ukládání prostřiku po zápisu pera. Po chybě proto nejprve zkontrolujte skutečnou konfiguraci. [Přesné uložení a návrat](sprava-inzulinovych-per.md#uložení-návrat-a-chyba).

Podtyp může být uložen místně, zatímco jeho synchronizace selhala. Hláška o lokálním uložení a neúspěšné synchronizaci znamená možný rozdíl mezi cestami výpočtu; opakujte synchronizaci a ověřte skutečné parametry IOB. Akce **Smazat** vyžaduje potvrzení a odstraňuje konfiguraci pera, nikoli automaticky celou historickou evidenci inzulinu.

Doklad: stránky `InsulinEntryPage`, `InsulinPensPage`, `AddPenWizardPage`, import `importPenScanDoses`, služby prostřiků, neúplných záznamů a náplní ve [zdrojovém snímku](../zmeny/vydani.md). Pro tento dokument nebyl proveden nový fyzický NFC test.

[Označení druhé dávky k jídlu](pizza-oznaceni.md) je odlišné od prostřiku. [API příjmu inzulinu](../api/insulin.md) podrobně vysvětluje, jak server potvrzuje nový záznam a opravu a proč místní uložení není totéž jako dokončená synchronizace.

Čekající [korekce bez jídla](korekce.md#přijetí-a-následný-zápis) má při skenu vlastní časové pravidlo a vybírá první vhodnou novou dávku. Její hláška o přiřazení nenahrazuje kontrolu skutečného záznamu a synchronizace.

Texty a větve tohoto návodu jsou zkontrolované proti aktuálnímu zdroji. [Přehled vydání](../zmeny/vydani.md) odděluje dostupnost v kódu od doložené instalace. Nový telefonní průchod dokumentátora neproběhl.

## Barva a obnova pera

Modrou nebo šedou zvolíte přímo, volba **Vlastní** otevře editor **Vybrat barvu**. V něm lze barvu vybrat i zadat hex hodnotou; **Zrušit** ji nepotvrdí, potvrzovací tlačítko **Vybrat barvu** ji předá do formuláře pera. Dokončete i uložení tohoto formuláře. Barva označuje pero pro orientaci, neurčuje typ inzulinu.

Serverová kopie konfigurace slouží obnově pouze tehdy, když v telefonu není žádné místní pero. Po obnově ověřte model a **Krok pera (pro „Na pero“)**. Model se nepřenáší: u Echo Plus bez výslovně uloženého kroku se tak může původních 0,5U změnit na výchozí 1U neznámého modelu. Výslovně zadaný krok se obnovuje. Automatické prostřiky a jejich značky se touto kopií nepřenášejí.

Místní smazání při výpadku sítě nemusí odstranit serverovou kopii; služba neuchovává trvalou frontu neúspěšného smazání a samotný pozdější seznam bez pera serveru ke smazání nestačí. Stará konfigurace se potom může objevit při obnově. Také úspěšné místní přidání po přepnutí účtu není samo potvrzení zálohy: ponechané ID vlastníka předchozí sady ji může blokovat. Jde o doložená omezení současné implementace, podrobně popsaná v [technické kapitole](../technika/pera-zaloha-a-barvy.md).


[Přesný průchod ručního formuláře](../technika/rucni-zapis-davky.md) vysvětluje předvyplnění, půlhodinovou pomocnou vazbu, ochranu jednoho formuláře a rozdíl mezi uložením a synchronizací.

V prázdném seznamu per používejte **Přidat pero** v úvodním stavu. Samostatné spodní tlačítko se zobrazuje až při existujících perech, aby prázdný seznam nenabízel tutéž akci dvakrát.


[Podrobný průchod skenu a jeho omezení](../technika/nfc-sken-a-import.md) odlišuje úspěšné čtení, místní dávky, náplň a serverové potvrzení. Celá obsluha skenu je přezkoumaná proti kódu k 22. říjnu 2026; nový fyzický průchod se tím neprohlašuje.

[Jak vzniká připomínka náplně a jehly](../technika/pripominky-zivotni-cyklus.md#pero) vysvětluje práh,cooldown a stav po starém tlačítku. Upozornění výměnu nezapíše; skutečnou výměnu potvrďte v evidenci pera.

Po místním uložení pera může následovat [nabídka naskladnění náhradních náplní](naskladneni-v-pruvodci.md). Již používanou náplň do tohoto počtu nezahrnujte; Teď ne nesmaže přidané pero.

[Obrazové scénáře průvodce přidáním pera](../media/pridani-pera-pruvodce.md): připravený plán, pořízení čeká.
