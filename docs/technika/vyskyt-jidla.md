# Detail konkrétní konzumace: data, časová osa a graf

[Technika](README.md) · [Návod](../uzivatel/vyskyt-jidla.md) · [Výpočtová karta](../medicina/graf-vyskytu.md) · [Reference 66 symbolů](../reference/mobile/vyskyt-jidla.md)

MealOccurrenceView je sdílené retrospektivní zobrazení jedné MealEventRow. Samostatná MealOccurrencePage přidá lištu Výskyt jídla. Tento modul pouze čte: neobsahuje úpravu porce, smazání události, párování nebo zápis dávky.

Celý soubor má 66 významových karet. Sedmdesát šest kontrol vykonalo původní načítací metody, číselné a časové helpery, tvorbu markerů a původní datové úseky obou builderů. Původní IOB a výživové závislosti byly připojeny z aktuálních zdrojů. DAO, State, fotografie, lokalizační rozhraní a typy bodů/markerů měly náhrady v paměti. Samotné Flutter/fl_chart vykreslení ani SQL se nevykonávaly.

## Dostupné cesty

- Deník: klepnutí na hlavní řádek jídla otevře výskyt. **Podržení** řádku otevírá editor jídla.
- Detail katalogové předlohy: klepnutí na řádek v Historii otevře stejnou samostatnou stránku.
- Kompaktní historie dávkové karty také otevírá samostatnou stránku.
- Přehled historických výskytů s listováním vkládá MealOccurrenceView přímo a používá ValueKey místního ID.

Constructor má showHeader=true, chartHeight 260 a padding 16. Detail nemá vlastní síťový požadavek pro obnovení cílové události podle serverového ID. Přebírá řádek, který mu předal volající.

## Načtení a výběr podkladů

Čas T je eventTime cílového jídla. Viditelné okno je uzavřený interval [T−60 min, T+240 min]. Načtení je sekvenční: glykémie → dávky → ostatní jídla → léčby hypo → výpočet IOB.

| Podklad | Skutečná volaná DAO větev |
|---|---|
| Glykémie | Nesmazané řádky od začátku do konce včetně, čas vzestupně, bez vlastního limitu a bez filtru zdroje |
| Dávky | Nesmazané řádky od začátku okna minus IobCalculator.oknoMin do konce, DAO vrací čas sestupně |
| Ostatní jídla | Nesmazané události v okně, nejvýše 500 nejnovějších; cílové localId se následně vynechá |
| Léčby hypo | SyncStatus jiný než deleted, stejné okno, nejvýše 500 nejnovějších |

Tyto dotazy nemají samostatný filtr userId. Spoléhají na oddělení místní databáze účtu okolní autentizací a úklidem. Není použita společná čtecí transakce, takže čtyři výsledky nemusejí představovat jeden databázový okamžik.

Dávky pro viditelné markery se přesným časem zúží na pětihodinové okno a seřadí vzestupně. Zachovají se i pomalé dávky a prostřiky. Dávky starší než začátek viditelného okna mohou ovlivnit IOB, ale nemají marker. Vazba dávky k vybranému jídlu se pro tento seznam nepoužije.

Glykémie se zde znovu nevybírají podle aktuálního primárního senzoru. Pokud místní tabulka obsahuje různé zdroje nebo ruční měření, dotaz je může vrátit společně. Zobrazení nese označení CGM, ale samotný modul nezaručuje jeden senzor nebo odstranění shodných časů. FIND-D3-430.

Komentář „všechny události“ má omezení: místní synchronizovanost a limity 500 pro jídla/léčby. U těchto limitů není indikátor oříznutí. Kontrola potvrdila skutečné výchozí argumenty a statické SQL větve; skutečný dotaz nad 501 řádky nebyl proveden. FIND-D3-436.

## Obnova a souběh

Init uloží Future z _load. DidUpdateWidget jej nahradí jen při změně occurrence.localId. Změna času nebo porce při stejném ID nový dotaz nevyvolá. Hlavička i referenční čas grafu už přitom pocházejí z aktuálního widgetu; tím může vzniknout rozpor s dříve načteným oknem.

Není zde odběr změn databáze, dokončení sync ani IobCalculator.zmenaParametru. Otevřený graf se proto po nových datech nebo změně parametrů sám nepřepočítá. Pro běžné obnovení je třeba výskyt opustit a znovu otevřít. FIND-D3-429.

Na začátku _load se zachytí T. Vyloučení cílového localId se však čte z widgetu až po await. Syntetická změna widgetu během čtení tak vytvořila kontext starého okna s vyloučeným novým ID. Z toho nelze bez vykonání Flutter FutureBuilder vyvozovat, že právě tento opuštěný Future bude vykreslen; doklad popisuje jeho vypočtený obsah.

Lookback IOB se čte až po načtení glykémií. Vzorkování potom používá právě aktivní parametry po načtení všech ostatních podkladů. Změna parametrů mezi těmito kroky může znamenat dotazové okno z jedné tabulky a výpočet z druhé. Ověření s řízeným čekáním prokázalo různé časy čtení parametrů; nešlo o skutečný databázový výpadek dávky.

## IOB v historickém okně

Křivka má 61 bodů po 5 minutách od −60 do +240 včetně. Každý bod volá IobCalculator.calculateIob s příslušným historickým now a stejným seznamem načtených dávek.

Jde o aktuální místní přepočet. Použije právě aktivní DIA/peak a jejich maximální délku pro zpětný dotaz, nejméně 300 min. Nemá-li účet parametry načtené, calculator použije původní záložní tabulku. Tento widget sám neukazuje parametryNactene ani verzi použitých parametrů. Není to archiv tehdejšího serverového výsledku. FIND-D3-434.

Původní calculator vylučuje prostřiky, nebolusové typy a dávky budoucí vůči konkrétnímu vzorku. Výsledek calculateIob má jednu desetinu U. Přítomnost pomalé dávky v seznamu proto neznamená její započtení do IOB. Přesná pravidla subtypů a vzorce popisuje [IOB](../medicina/iob.md).

## Hlavička a fotografie

Název a porce pocházejí z uložené události. U UTC času se datum/čas převede do místní zóny telefonu. Datum má pevný tvar den.měsíc.rok a čas HH:mm, nikoli samostatnou pacientskou serverovou zónu.

Výživa pochází z nutrition_* snímku. Známé hodnoty se vypíší včetně nuly; žádné známé hodnoty znamenají vynechaný řádek. Nepočítá se z dnešního katalogu ani podruhé z aktuálně zobrazené porce.

Miniatura nejprve hledá již staženou fotografii serverového výskytu. Při null přejde na lokální fotografii katalogové předlohy, jinak ukáže ikonu. Detail sám cache nestahuje. Katalogový fallback tedy nemusí zachycovat právě tuto historickou konzumaci.

Při výjimce čtení cache se fallback na katalog nepoužije, protože _resolve nemá catch. Skutečné getPhotoPath může vyhodit například při čtení preferencí; následný builder neukazuje samostatné vysvětlení chyby. Image.file nemá vlastní errorBuilder. FIND-D3-433.

Stateless miniatura při build vytváří nový Future; neuchovává jednou načtenou cestu ve State. Skutečné chování při rychlých rebuildech, zániku souboru a dekódovací chybě zůstává pro zařízení.

## Seznam událostí

Cílové jídlo je vždy přidáno a zvýrazněno jako „toto jídlo“. Za něj se při tvorbě seznamu přidají ostatní jídla, dávky a léčby, potom se celý seznam seřadí podle času. U stejných časů není druhý řadicí klíč. Počet v nadpisu zahrnuje cílovou konzumaci.

Jídla mají porci bez nadbytečného .0; desetinné hodnoty zde používají tečku. Dávky jsou na jednu desetinu U. Překládá se přesné rapid a long, ostatní typy se zobrazí jako uložený text. Prostřik dostane slovní označení.

Časový odstup používá Duration.inMinutes, tedy ořez směrem k nule. U ostatního jídla a léčby je interval −1..1 min „při jídle“; v sekundách sem patří i ±119 s. U dávky je ve vydaném APK 1.41.0+55 interval −5..5 min, tedy i ±359 s, a starší dávka dostane formulaci pre-bolus jen na základě času; text nepotvrzuje účel podání nebo vazbu. V současném kódu repozitáře (N7, `1d4fc0e26`, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) to platí jen pro typ `rapid` ([`casDavkyUJidla`](../reference/mobile/vyskyt-jidla.md#symbol-4cb2710c503ca06b)). Dlouhý, smíšený i neznámý typ má meze ostatních událostí −1..1 min a text bez slova pre-bolus.

Léčba hypo překládá pouze staré jednotky kostky a lzicky. Aktuální tabulka a zapisovací dialog už ukládají libovolný popisek položky, například tableta. Ten zde zmizí: amount 2 s jednotkou tableta se zobrazí pouze jako 2.0. Gramy sacharidů se v této sekci vůbec nepoužijí. FIND-D3-431.

Null amount zobrazí obecnou Léčba hypo. Neprázdná poznámka se připojí za relativní čas. Řádky mají text na jednu řádku s výpustkou; nejsou samy tlačítkem editoru.

## Měřítko a kreslení grafu

[Výpočtová karta grafu](../medicina/graf-vyskytu.md) uvádí vzorce i syntetický příklad. Pevné cílové hranice jsou 3.9 a 10 mmol/l. Podklad nečte osobní cílové meze.

X pro glykémie i markery používá celé ořezané minuty. Dvě měření stejné minuty zůstávají dvěma body. Křivka tvoří jedinou sérii bez vložených mezer při dlouhé absenci měření. CGM s více než 2 body má isCurved=true; 2 body mají přímou spojnici, jediný bod viditelnou tečku. IOB je zakřivené a přerušované, vykresluje se pod CGM. PreventCurveOverShooting je zapnuto, ale nejde o samostatný test grafické knihovny.

Bez CGM a při všech IOB==0 se ukáže „Žádná CGM data ani IOB v tomto okně“. Tento stav může nastat, i když seznam obsahuje jídlo, pomalou dávku nebo prostřik. Nula IOB není totéž jako neexistence událostí.

Rozsah levé osy je omezen 2..24 s dalšími pravidly pro cílové pásmo. Syntetický bod 30 zůstal v sérii, přesto horní osa byla 24; bod 1 zůstal pod spodní osou 2. Případné vykreslení mimo plochu závisí i na knihovně a nebylo vizuálně ověřeno. FIND-D3-435.

Dotykové tooltipy jsou vypnuté. Osa X má značky po hodině: −1h, jídlo, +1h až +4h. Levé a pravé krajní číselné popisky se skrývají. Vodorovná mřížka má interval 2; speciální větev barvy u 3.9 není zárukou samostatné čáry přesně na tomto prahu. Barevná pásma mají vlastní vymezení.

## Markery a přesnost dávky

Cílové jídlo má vždy zelený marker x0. Další jídla jsou modrá s příborem, dávky jantarové a léčby červené s bonbonem. Skupiny se neslévají do časově seřazeného seznamu čar a překrytí není řešeno.

Dávkový marker vypisuje toStringAsFixed(0): 1.5 U → 2 U, 0.4 U → 0 U. Nerozlišuje v popisku prostřik nebo pomalý inzulin. Podrobný seznam má jednu desetinu a příznak prostřiku; původní záznam v Deníku je další místo pro ověření. FIND-D3-432.

Markery navíc kontrolují hranice až po ořezu na celé minuty. Přímý syntetický vstup +240 min 59 s helper ještě umístil na 240. Běžný načítací tok však dávky zúží přesným časem a DAO obdobně filtruje ostatní události; test tohoto helperu není důkaz, že normální SQL zahrne data mimo okno.

## Chyby a časová platnost

Selhání kteréhokoli DAO přeruší celý Future. UI má společnou chybu načtení s textem výjimky; částečný graf se neukáže a není zde vlastní retry tlačítko. Cílové jídlo zůstává předaným objektem, není znovu ověřena jeho dnešní existence na serveru.

Historie zdroje dokládá sdílený detail a fotografie v červencových změnách, následný biexponenciální IOB, zářijový výživový snímek a říjnový B7 přechod na aktivní maximální DIA. Současná příručka nepopisuje starý pevný lookback jako platné pravidlo. [Vydání](../zmeny/vydani.md) vymezuje doloženou dostupnost.

[Samostatný výklad fotografií](fotografie-mobil.md) doplňuje prioritu serverové cache a katalogové náhrady o platnost cest, obnovu, chybové hranice a skutečnost, že existující obrázek nemá kontrolu stáří.
