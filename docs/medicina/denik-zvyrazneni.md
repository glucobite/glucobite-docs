# Pravidla barev a zvýraznění v Deníku

[Medicínská příručka](README.md) · [Deník pro uživatele](../uzivatel/denik.md) · [Technický průchod](../technika/denik-zaznamy.md) · [Možný dvojí zápis ruční dávky a pera](dvoji-zapis-davky.md)

Tato karta popisuje pevná pravidla zobrazení konkrétní stránky Deníku. Přezkum kódu k 22. říjnu 2026 potvrzuje níže uvedené větve. Barva nebo varovný popisek sám neověřuje správnost měření, skutečné podání ani individuální léčebný cíl. Odborná vhodnost těchto konkrétních pravidel nebyla v dokumentačním běhu schválena.

## CALC-HISTORY-PEN-NEIGHBORS — podobné dávky stejného pera

**Účel a stav:** aktivní upozornění na více podobných dávkových záznamů, které ještě nejsou označené za prostřik. Implementuje `neoznaceneDvojicePera` a zobrazovací helper `textDvojicePera` v `record_history_page.dart`. Volá je seznam Deníku a používají je samostatné i k jídlu připojené dávkové řádky. Nejde o [automatické označení prostřiku](prostriky.md).

Vstup tvoří dávky již načteného stavu Deníku: místní ID, příznaky smazání/prostřiku, sériové číslo pera, typ, množství U a čas. Nejprve se vyřadí smazané, prostřikové a řádky bez neprázdného čísla pera. Pro každou zbývající dávku `d` se vypočte:

```text
počet(d) = 1 + počet jiných místních ID o, pro která současně platí:
    pero(o) == pero(d)
    typ(o) == typ(d)
    množství(o) == množství(d)       # přesná rovnost double, bez tolerance
    abs(čas(o) − čas(d)) <= 90 sekund
```

Do mapy se zapisují pouze výsledky větší než jedna. Časové okno je společná konstanta `kPenScanMatchWindow` z pomocné obsluhy skenu. Neprovádí se převod typů ani kontrola konečnosti množství uvnitř tohoto helperu. Zahrnutí dávky určuje vstupní stav a jeho filtry; helper si nedočítá celou historii.

Výsledný počet je místní okolí každého záznamu. Pro stejné 2 U ve 12:00:00 a 12:01:30 dostanou oba záznamy počet 2; při druhém času 12:01:30.000001 již dvojici netvoří. Tři stejné dávky v sekundách 0, 80 a 160 dávají počty 2, 3, 2. Nejde o jeden shluk se stejným počtem u všech členů. Rozdíl množství i o `0.000000001 U` přesnou rovnost nesplní.

Český popisek používá slova **do minuty**, přestože kód připouští 90 sekund. Jde o doložený rozdíl textu a implementace, ne o dodatečně odvozený minutový limit. Zobrazení nepřepíše `isPrime`, nesmaže dávku a nerozhodne, která z dávek byla skutečně podaná. Uživatel musí opravit záznam podle skutečné události. Pokud je současně nalezen možný dvojí zápis ruční/pero, tento popisek má na řádku přednost.

**Původ a ověření:** vlastní technická heuristika projektu. Současný kód a konstanta dokládají chování; samostatný klinický důkaz pro 90sekundové okno či přesnou rovnost množství není touto kartou doložen. Izolovaná sada Deníku vykonala původní párovací helper včetně uvedených hran a vyloučení. Vykreslení upozornění a rozhodnutí skutečného uživatele zkoušené nebylo.

## CALC-HISTORY-TIMING — čas dávky vůči jídlu

**Účel a stav:** aktivní slovní orientace u dávky připojené k události jídla. `_linkedDoseTile` vezme rozdíl `dávka.timestamp − meal.eventTime` a pomocí `Duration.inMinutes` získá celé minuty; zlomková část se zkrátí směrem k nule. `textCasovaniDavkyUJidla` pak rozhodne:

| Celé minuty rozdílu | Zobrazení |
|---|---|
| méně než −5 | Předbolus s absolutním počtem minut |
| −5 až +5 včetně | U jídla |
| více než +5 | `+N min` |

Při jídle ve 12:00 tedy dávka 11:54 patří do předbolusu, 11:55 i 12:05 pod „u jídla“ a 12:06 do `+6 min`. Čas 11:54:01 má rozdíl −5 celých minut, a proto stále spadá pod „u jídla“. Rozhoduje uvedené zkrácení, nikoli zaokrouhlení na nejbližší minutu.

Helper nečte glykémii, typ pera, složení jídla, individuální účinek inzulinu ani plán uživatele. Neověřuje správnost samotného přiřazení událostí. Mez ±5 minut je zde pravidlo popisku aplikace; nepředstavuje tím doložené doporučené časování podání.

**Ověření:** původní textový helper byl vykonán pro −6, −5, 0, +5 a +6 minut s lokalizační náhradou. Rozdíl časů a truncace byly zkontrolované v kódu volajícího; skutečné časové pásmo telefonu ani změna letního času se touto sadou nezkoušely.

## CALC-HISTORY-HEALTH-COLORS — tlak, HbA1c a váha

**Účel a stav:** aktivní místní barva řádku, bez čtení individuálních cílů. Krevní tlak má následující pořadí větví; první splněná určí barvu:

| Podmínka v mmHg | Barva |
|---|---|
| systolický ≥ 140 **nebo** diastolický ≥ 90 | červená |
| jinak systolický ≥ 130 **nebo** diastolický ≥ 80 | oranžová |
| jinak systolický ≥ 120 | jantarová |
| jinak | zelená |

Například 119/79 je podle tohoto kódu zelená, 120/79 jantarová, 119/80 oranžová a 119/90 červená. Poslední dva příklady ukazují význam diastolické větve a pořadí pravidel. Puls ani stáří měření barvu nemění. Tato funkce neověřuje fyziologickou smysluplnost vstupu; samostatný editor tlaku navíc kontroluje pouze převod celých čísel.

HbA1c v procentech je zelené při hodnotě `< 7`, oranžové při `7 ≤ hodnota < 8`, jinak červené. Přesně 7,0 % je tedy oranžová a 8,0 % červená. Barva se určuje z původního čísla a teprve text se vypíše na jedno desetinné místo: 6,99 se může zobrazit jako 7,0 se zelenou barvou. Nečitelná nebo nekonečná číselná data zde nemají samostatný stav kvality. Například `NaN` nesplní ani jedno porovnání a poslední větev jej zbarví červeně; toto je výklad větvení, nikoli doklad skutečně uloženého měření.

Váha se zobrazuje v kg na jedno desetinné místo s neutrální ikonou. Tento řádek neklasifikuje BMI ani riziko podle hmotnosti. Poznámky u všech tří druhů se pro výpis oříznou a mohou se zkrátit na jediný řádek. Čas ukazuje datum události, bez vlastní klasifikace čerstvosti.

**Podklady a meze:** přesné barvy dokládají `_buildBPTile`, `_buildHba1cTile` a `_buildWeightTile`. Komentář HbA1c zmiňuje ADA, ale neobsahuje bibliografický odkaz ani vymezení populace a individuálních výjimek. Tato karta z něj neodvozuje klinickou autoritu. Barevné větve byly zkontrolované čtením; sada 69 kontrol zkoušela příslušné ukládací callbacky, nikoli Flutter vykreslení barev. Pro odborné převzetí je nutné samostatně posoudit hranice, interpretaci a původ citovaného cíle.
