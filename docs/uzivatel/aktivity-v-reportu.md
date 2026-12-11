# Jak číst pohybové aktivity v reportu

[Uživatelská příručka](README.md) · [Vytvoření a sdílení reportu](report-a-sdileni.md) · [Hodinky Garmin](garmin-widget.md) · [Jak výpočet funguje](../medicina/aktivita-glykemie.md)

Sekce **Glykémie během aktivity a po ní** spojuje dokončené sportovní záznamy přijaté z hodinek Garmin s glykémií, aktivním inzulinem, jídly, rescue a tepem. Najdete ji v reportu pro lékaře, pokud server má příslušné aktivity. Kroky nebo tepové vzorky samy o sobě sportovní záznam nevytvoří.

Nejprve vytvořte report podle [návodu](report-a-sdileni.md). V této sekci pak porovnávejte konkrétní řádek aktivity s jeho počty měření a časovým rozsahem. Výstup popisuje souběžně zaznamenaná data; samotná časová návaznost nepotvrzuje, že změnu glykémie způsobila právě aktivita.

## Co znamená řádek aktivity

| Sloupec | Jak jej číst |
|---|---|
| Datum a čas | Začátek a konec v místním čase používaném reportem. Zařazení do období určuje začátek aktivity. |
| Aktivita a typ zátěže | Název podle číselníku Garmin a hrubá skupina sportu. Skupina sama neměří skutečnou intenzitu. |
| Trvání | Uložená délka v sekundách přepočtená a zaokrouhlená na minuty. Může se lišit od rozdílu času začátku a konce. |
| IOB start | Nejbližší uložený odhad aktivního inzulinu do 15 minut před nebo po startu, v U. Pomlčka znamená nedostupný údaj; nula je skutečně načtená nulová hodnota. |
| CGM start → konec | První a poslední dostupná glykémie uvnitř aktivity, v mmol/l. Nemusejí pocházet přesně ze začátku a konce. Za nimi je zaokrouhlený rozdíl. |
| Min. během | Nejnižší dostupná hodnota uvnitř aktivity. |
| Min. po | Nejnižší dostupná hodnota po skončení do šesti hodin včetně. |
| Pozdní hypo | Výsledek vlastního pravidla nad hodnotami čtyři až dvanáct hodin po skončení. Důležité meze tohoto pravidla vysvětluje následující část. |
| Sacharidy | Známé gramy jídel od hodiny před začátkem do hodiny po konci. Rescue je uvedeno samostatně. |
| CGM body | Počty během aktivity / do šesti hodin po / ve čtyřech až dvanácti hodinách po. Nejde o procento časového pokrytí. |
| Tep | Průměr dostupných vzorků z týchž hodinek během aktivity, v závorce jejich počet. Není to tepová zóna. |

Změna glykémie se zobrazuje neutrální barvou. Znaménko plus nebo minus samo nehodnotí výsledek jako dobrý či špatný. Pokud za aktivitu existuje jen jeden bod, není z něj vypočtena změna mezi dvěma měřeními.

## Nízké hodnoty, počet měření a noc

Tato sekce používá osobní dolní hranici cílového pásma předanou reportem; výchozí hodnota je 3,9 mmol/l. Podmínkou označení jsou alespoň dva po sobě jdoucí řádky pod hranicí. Služba přitom nehlídá délku mezery mezi nimi. Její počty proto **nejsou přímo zaměnitelné s počtem epizod v jiné části reportu**, kde může platit minimální trvání a jiné podmínky.

„Ne“ v pozdním sloupci znamená, že pravidlo nad dostupnými řádky nenašlo kvalifikovanou posloupnost. Není to potvrzení, že celý interval byl průběžně změřen. „Bez dat“ se v současném reportu zobrazí i tehdy, když je v okně právě jeden bod: přesnější význam je **méně než dva body pro toto vyhodnocení**. Přečtěte proto také číselný sloupec CGM bodů.

Méně než tři body během aktivity se zvýrazní červeně. Dva body zároveň stačí k internímu označení okna jako hodnotitelného. Tyto dvě podmínky tedy nejsou v rozporu: každá slouží jiné části výstupu. Ani více bodů samo nezaručuje rovnoměrné pokrytí celé aktivity.

Měsíček znamená, že čas vybraného minima spadá do místní noci 00:00 až před 06:00. Neříká, zda člověk spal. Současný noční součet má doložené omezení: jediný nízký noční bod jej může zvýšit, i když nesplní pravidlo pozdní epizody. Karta **„Z toho v noci“ proto nemusí být skutečnou podmnožinou sousedního počtu pozdních epizod**. Při nesouladu čtěte konkrétní řádky a počty bodů; příručka tento součet nepovažuje za spolehlivý počet nočních epizod.

## Jídlo a rescue nejsou jeden součet

U jídla může být známá jen část gramáže. Zápis například **10 g +1×?** znamená deset známých gramů a jedno další jídlo s neznámou gramáží. Samotné **? g** znamená zaznamenané jídlo bez určitelného množství. Hodnoty se odvozují ze současného katalogu a velikosti porce, takže pozdější změna katalogu může změnit i nově sestavený report staré aktivity.

Rescue se počítá od startu aktivity až dvanáct hodin po konci a uvádí se zvlášť. Pokud je u více rescue událostí gramáž známá jen u některých, zobrazený součet obsahuje jen známou část. Současný řádek u něj nemá stejný dodatek počtu neznámých gramáží jako u jídel. Nelze jej proto automaticky vykládat jako úplný příjem sacharidů.

## Co zahrnují souhrny a proč může sekce chybět

Karty sečtou všechny aktivity období, tabulka vypíše nejvýše prvních dvacet v časovém pořadí. U delšího seznamu je uvedena poznámka „Zobrazeno prvních 20 z N aktivit“. Souhrn tak nemusí jít ověřit pouze součtem právě viditelných řádků. Okna po aktivitách mohou přesáhnout konec hlavního reportovaného období; stejný bod může patřit k více blízkým aktivitám.

Pokud v období nejsou aktivity, ale hodinky poslaly jiné vzorky, report uvede, že nedorazila dokončená aktivita. Zkontrolujte její uložení na hodinkách a přenos podle [návodu Garmin](garmin-widget.md). Pokud sekce není vůbec zobrazena, nelze jen z toho rozhodnout, že jste necvičili nebo Garmin nepoužíváte. Mohou chybět zdrojová data nebo se mohla část reportu nepodařit; zkontrolujte také jeho upozornění na neúplné sestavení.

**ID:** GUIDE-ACTIVITY-REPORT. **Vlastník oblasti:** reporty / Garmin. **Platnost:** [evidence vydání](../zmeny/vydani.md). **Ověření:** čtení původní služby a volajícího, 135 syntetických kontrol služby a izolované HTML sekce. Průchod na skutečných hodinkách, telefonu ani úplné vykreslení reportu tím nebyly ověřeny.
