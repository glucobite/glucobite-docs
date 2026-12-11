# Glykémie kolem aktivity: okna, prahy a omezení počtů

[Medicínská příručka](README.md) · [Jak číst sekci](../uzivatel/aktivity-v-reportu.md) · [Datový tok](../technika/aktivita-glykemie.md) · [Reference funkcí](../reference/backend/aktivita-glykemie.md) · [Obecné epizody CGM](epizody.md)

**ID:** CALC-ACTIVITY-GLUCOSE. **Vlastník:** reportové výpočty. **Implementace:** `activity_glucose_service.py`, reportový volající a HTML sekce aktivit. **Platnost:** [doložený stav](../zmeny/vydani.md). **Ověření:** 135 izolovaných syntetických kontrol původního kódu. Klinické posouzení tohoto pravidla nebylo provedeno.

Výpočet připojuje dostupná měření ke konkrétním aktivitám a vrací řádky i souhrnné počty. Neodhaduje účinek budoucího sportu, nepřepočítává IOB a nevytváří návrh dávky. Použití označení „hypo“ v této sekci označuje níže popsaný softwarový příznak, nikoli automatickou shodu s časovou definicí [epizody CGM](epizody.md).

## Vstupy, jednotky a časové intervaly

Aktivita má začátek S, konec E, uloženou délku v sekundách, vzdálenost v metrech a číselný druh sportu. CGM vstup je časově seřazená posloupnost dvojic času a glykémie v mmol/l. Report předá také převod místního času a dolní mez H svého osobního cílového pásma. Výchozí H služby je 3,9 mmol/l, ale volající může předat jinou osobní mez.

| Účel | Přesný interval | Poznámka |
|---|---|---|
| Kontextová křivka | [S−60 min, E+360 min] | Včetně obou krajů. |
| Během aktivity | [S, E] | Bod v E patří sem. |
| Po aktivitě | (E, E+360 min] | Bod v E už se znovu nezahrne. |
| Pozdní okno | [E+240 min, E+720 min] | Čtvrtá až šestá hodina se překrývá s předchozím oknem. |
| Jídla kolem aktivity | [S−60 min, E+60 min] | Včetně známých i neznámých gramáží. |
| Rescue | [S, E+720 min] | Oddělené od jídel. |
| Nejbližší IOB | [S−15 min, S+15 min] | I bod po startu je přípustný. |

Intervaly jsou vlastní volby implementace. Počty „po“ a „pozdě“ se nesčítají na počet jedinečných událostí: překryv může zahrnout stejnou posloupnost. Stejná nízká hodnota může navíc vstoupit do oken více blízkých aktivit. Pozdní okno se vybírá z celé načtené řady, nikoli z kratší křivky.

## Začátek, konec a směr

CGM start je první dostupná hodnota v [S,E], CGM end poslední. Výpočet nedopočítává hodnotu přesně v S nebo E. Při nejméně dvou řádcích vznikne:

`delta = round(CGM_end − CGM_start, 1)` v mmol/l.

Směr je „klesala“ pro delta ≤ −0,6, „stoupala“ pro delta ≥ +0,6 a jinak „beze změny“. Bez dvou bodů je neznámý. Rozhoduje již zaokrouhlená delta: 6,00 → 6,56 mmol/l dává +0,6 a „stoupala“, přestože nezaokrouhlený rozdíl je menší než 0,6.

Není to lineární trend, rychlost v mmol/l/min ani výrok o klinickém významu změny. Hodnoty start/end v datovém řádku zůstávají v původní přesnosti; HTML je formátuje zvlášť. Minimum a maximum během i minima dalších oken se zaokrouhlují na jedno desetinné místo. Časové řazení zajišťuje loader; čistý pomocník nesprávně seřazený vstup sám neopravuje.

## Co zde splňuje příznak nízkých hodnot

1. Za nízký se považuje řádek s glykémií **striktně pod H**. Rovnost mezí není nízká.
2. Projde se původní pořadí. Hodnota pod H prodlužuje posloupnost, hodnota H nebo vyšší ji přeruší.
3. Vybere se nejdelší taková posloupnost podle počtu řádků. Při shodě délky zůstává první.
4. Nejméně dva řádky ve vybrané posloupnosti nastaví příznak True. Neověřuje se minimální trvání, maximální mezera ani jedinečnost časů.
5. Minimum a čas minima se vezmou z vybrané nejdelší posloupnosti. Počet nízkých bodů naproti tomu zahrnuje všechny nízké body okna, i mimo tuto posloupnost.

Pokud existují pouze oddělené jednotlivé nízké body, příznak zůstane False, ale minimum a jeho čas se přesto vyplní z těchto bodů. Pokud žádný bod není nízký, minimum a čas jsou None a počet nula.

Tato pravidla mají ověřené důsledky. Dva nízké řádky vzdálené osm hodin bez jiného řádku mezi nimi splní podmínku. Splní ji i dvě nízké hodnoty se stejným časem. Delší posloupnost 3,8 / 3,7 / 3,6 má při H=3,9 přednost před pozdější kratší posloupností 2,5 / 2,6. Výstupní minimum kvalifikované posloupnosti je pak 3,6, zatímco minimum celého okna může být 2,5 mmol/l.

Jde o doložené chování programu. Nelze z něj odvodit, že osamocený bod je vždy artefakt nebo že dva libovolně vzdálené body dokazují souvislou klinickou epizodu. Úvodní komentáře programu nepředstavují odborné ověření těchto voleb.

## Hodnotitelnost a noční příznak

Během, po a pozdě mají každý samostatný příznak hodnotitelnosti: alespoň dva CGM řádky v příslušném okně. To nevyžaduje dvě nízké hodnoty a nepočítá časové pokrytí. Nízká důvěra řádku je jiná podmínka, **méně než tři řádky během aktivity**. Dva body tak mohou současně znamenat hodnotitelné okno a nízkou důvěru.

Noční příznak zkoumá pouze čas vybraného pozdního minima po převodu na místní čas: hodina od 0 včetně do 6 bez koncového bodu. Nezjišťuje spánek. Důležitá současná nesrovnalost je, že se nevyžaduje `hypo_late=True`. Jediný nízký bod ve 01:00 proto dává `hypo_late=False`, `late_evaluable=False`, ale `hypo_late_nocturnal=True`.

Souhrn sčítá noční příznaky nezávisle. Při jedné další aktivitě s hodnotitelným pozdním oknem se v původním izolovaném HTML skutečně zobrazilo **pozdní hypo 0× a „z toho v noci“ 1×**. Bez jakéhokoli hodnotitelného pozdního okna renderer obě hodnoty skryje pomlčkou. Karta nočního součtu tedy nemá zaručený vztah podmnožiny a není dokladem počtu kvalifikovaných nočních epizod.

## IOB, sacharidy a tep

IOB se načte z uložené časové osy. Nejbližší bod v toleranci ±15 minut se zaokrouhlí na dvě desetinná místa v U; při shodné vzdálenosti vyhraje dřívější. Nula zůstává nulou, nedostupná hodnota None. Jedno měření IOB může být přiřazeno více aktivitám. Tento přehled neověřuje, zda hodnota již byla známa přesně v okamžiku startu.

Sacharidy jídla vzniknou ze současné katalogové gramáže × porce události / výchozí katalogové porce, pouze při kladných hodnotách a shodných jednotkách. Katalogové nuly resolver hodnotí jako neurčitelné. Sečtou se jen známé výsledky a zvlášť se uvádí počet jídel bez gramáže. Součet se zaokrouhlí až po sčítání. Dvě známé hodnoty 1,24 g tak dávají 2,5 g, ne 2,4 g.

Rescue má samostatný součet známých gramů a počet všech událostí, avšak nemá samostatný výstup počtu neznámých gramáží. `rescue_count` v souhrnu znamená počet aktivit s alespoň jednou rescue událostí. Dvě rescue u jediné aktivity proto znamenají rescue_n=2 v řádku a rescue_count=1 v souhrnu.

Tep je aritmetický průměr a maximum nenulových ve smyslu **ne-NULL** databázových hodnot: skutečná číselná nula se započte. Vzorky musejí patřit témuž účtu, zařízení a časovému intervalu. Nejsou vážené časem, neodvozují intenzitu ani zónu a tato služba jim sama nepřidává kontrolu fyziologického rozsahu.

## Zmenšení křivky není změna výpočtu

Výstupní křivka má relativní minuty od startu a mmol/l, obě hodnoty na jedno desetinné místo. Nejvýše 90 vstupních bodů zůstane všech. Delší vstup se rozdělí podle počtu řádků do nejvýše 45 košů a každý přispěje svým minimem a maximem v časovém pořadí.

Tím se zachovají extrémy, ale nemusí se zachovat první a poslední bod nebo tvar mezi extrémy. Například 92 stejně vysokých bodů se zredukuje na 31 bodů a poslední čas může být minuta 90 místo 91. Výpočty oken a počtů probíhají před tímto zmenšením. Kontrolovaná HTML sekce z těchto dat staví tabulku; samotnou položku curve zde nevykresluje.

## Referenční příklady a druh důkazu

| Příklad | Očekávaný výsledek | Co dokládá |
|---|---|---|
| Bez CGM | Žádná delta, žádné hodnotitelné okno, low_confidence=True. | Chybějící data se nesmějí zaměnit za změřenou stabilitu. |
| Dva body 6,00 a 6,56 | Delta +0,6, směr nahoru, hodnotitelné během, zároveň nízká důvěra. | Pořadí zaokrouhlení a dvě odlišné brány. |
| Dva nízké body vzdálené osm hodin | Příznak True. | Chybějící kontrola délky mezery. |
| Jediný nízký noční bod | Pozdní False, noční True, pozdní hodnotitelnost False. | Omezení nočního součtu. |
| Známé jídlo 10 g a jedno neznámé | 10 g, dvě jídla, jedna neznámá gramáž. | Částečný součet. |
| IOB 15 minut před a po | Dřívější bod, zaokrouhlení na dvě místa. | Inkluzivní tolerance a řešení shody. |

Testy vykonaly celý původní výpočet, minimální SQL modely v RAM a původní izolovaný renderer. Reportový kontext výběru CGM byl výslovnou náhradou; celý report, klinická výkonnost ani skutečná PostgreSQL transakce nebyly při tvorbě dokumentace ověřeny. Textové citace v HTML mají existující ID L5-46, L4-22b a L4-27; ověřeno zde bylo jejich zapojení, **nikoli tím automaticky podpora každé vlastní konstanty či prahu**. Tato karta popisuje softwarová pravidla bez dodatečného tvrzení o jejich odborném schválení.
