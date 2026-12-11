# Používat a spravovat vlastní katalog jídel

[Uživatelská příručka](README.md) · [Potraviny a katalog](potraviny-a-katalog.md) · [Detail jídla](detail-jidla.md) · [Technické souvislosti](../technika/katalog-obrazovka.md)

Katalog uchovává předlohy pro opakované použití: název, výchozí množství, jednotku a známé živiny. Založení předlohy není zápis konzumace. Jednotlivá snědená jídla patří do [deníku](denik.md).

## Najít vlastní jídlo

1. Otevřete **Menu → Katalog jídel**.
2. Do hledání napište část názvu. Velikost písmen nevadí, diakritika se rozlišuje a okolní mezery se ignorují.
3. Případně zvolte kategorii. Opětovné klepnutí na tutéž ji zruší; **Všechny kategorie** vrátí celý místní seznam.
4. Klepněte na řádek jídla pro jeho [detail](detail-jidla.md).

Křížek vymaže hledání, ale nezruší kategorii. Při neúspěšném hledání proto zkontrolujte obě podmínky. Toto pole hledá ve vlastním katalogu, nikoli v celé veřejné databázi.

U prázdného výsledku použijte nabídku přidání vlastní položky nebo hledání v databázi potravin. Pokud katalog nečekaně vypadá prázdně, ověřte přihlášení a synchronizaci a obrazovku znovu otevřete: nynější zobrazení neumí každou chybu místního načtení odlišit od skutečně prázdného seznamu.

## Vytvořit předlohu

Horním **+** otevřete **Přidat jídlo**. Vyplňte název, výchozí porci a jednotku. Nové jídlo začíná množstvím 1 ks; změňte obě pole podle toho, co předloha znamená.

Sacharidy i další živiny zadávejte **pro celou výchozí porci**. Například předloha 80 g pečiva s 40 g sacharidů neznamená 40 g sacharidů na 100 g. Prázdné sacharidy jsou neznámé; 0 je známá nula.

Porce musí být kladná, čárka i tečka fungují. Volitelnou energii, bílkoviny, tuky, vlákninu a hmotnost porce vysvětlují [výživová pole](vyzivova-pole.md). Kategorie a **Oblíbené** jsou volitelné. Nemáte-li kategorie, můžete vytvořit předlohu bez kategorie; synchronizace jí sama žádnou nevybere.

Zkontrolujte název a klepněte jednou na **Uložit**. Při prázdném názvu může tlačítko vypadat dostupně, ale nic se neuloží. Prázdná jednotka se při uložení změní na ks.

Vyčkejte na zavření dialogu a ověřte nový řádek v katalogu. Pokud dialog zůstane po chybě otevřený, před opakováním zkontrolujte seznam; formulář nemá úplnou ochranu proti dvěma souběžným zápisům ani vlastní hlášku každé databázové chyby. Zavření během ukládání už zahájený zápis nezruší.

## Upravit, importovat nebo použít asistenta

Úprava existujícího jídla vede klepnutím na jeho řádek do **detailu**. V seznamu není samostatné řádkové menu pro editaci. Oprava předlohy sama nepřepisuje dávno uložené snímky všech konzumací.

Tlačítko **Zeptat se ChatGPT** otevírá [asistenta katalogu](asistent-katalogu.md). Je viditelné i bez připojení; asistent potom vysvětlí potřebný krok. Samotné otevření nic neuloží.

V horním menu jsou **Import z AI** a **Exportovat katalog**. [Importní návod](import-katalogu.md) rozlišuje zadání, náhled a skutečné uložení. Nezaměňujte import předloh s importem deníku konzumace.

## Rozumět řádku a odznakům

Vedle názvu může být hvězda oblíbené položky, značka importu nebo AI odhad. Pod ním je výchozí porce a známé sacharidy či energie. Chybějící číslo zde neznamená nulu.

Statistický odznak je serverová historie dané předlohy. **Úsp: nevyhodnoceno** znamená chybějící použitelný poměr nebo nulový počet vyhodnocení, nikoli nulovou úspěšnost. **Ø 1. dávka** je průměr první zaznamenané dávky ve vybraných historických podkladech. Není to doporučení pro další porci ani výsledek se současným aktivním inzulinem.

Štítky **Spolehlivé**, **Orientační**, **Nové jídlo** a **Bez dat** mají pravidla popsaná ve [statistikách katalogu](../medicina/statistiky-katalogu.md). Pozdní vzestup navíc odlišuje vaše zadání, naměřený příznak a jejich kombinaci.

Seznam a odznaky se neobnovují vždy současně. Po změně nebo synchronizaci otevřete detail a vraťte se, případně znovu otevřete katalog. Odznak neuvádí vlastní čas posledního načtení. Fotografie může také zůstat starší; při nečekaném obrázku ověřte identitu v detailu, nevybírejte pouze podle obrázku.

## Smazat předlohu

**Podržte řádek** a v dialogu **Smazat jídlo** zkontrolujte název. Zrušení nic nového neodstraňuje; **Smazat** spustí odstranění předlohy.

Aplikace se nejprve pokusí o smazání na serveru, pak uklidí fotografii a skryje místní položku. Bez spojení může zmizet místně dříve, než je změna potvrzena na serveru. Samotné zmizení proto není důkaz dokončené synchronizace.

Pokud položka po potvrzení zůstane nebo se objeví chyba, ověřte katalog a synchronizaci. Chyba úklidu fotografie může přerušit postup po serverovém kroku. Nepovažujte proto každý neúspěch automaticky za stav „nikde se nic nezměnilo“. Tento úkon není postupem pro smazání jednotlivé konzumace z deníku.

## Rozhodnout o obnovení smazané předlohy

Otázka **Obnovit smazané jídlo?** se používá, když se nová místní předloha střetne s odpovídající dříve smazanou serverovou položkou. Přečtěte název v otázce a zvolte podle svého záměru:

- **Obnovit** požádá server o aktivování předlohy a při úspěchu ji propojí s místním jídlem. Toto tlačítko samo neodesílá všechny nové živiny místní předlohy.
- **Nechat smazané** odstraní čekající místní předlohu. Není to smazání vybrané konzumace v deníku.
- Zavření bez volby ponechá rozhodnutí na později. Otázka se může vrátit při synchronizaci, změně čekárny či návratu do aplikace; odklad není pevně do druhého dne.

Po volbě ověřte katalog a stav [synchronizace](synchronizace.md). Jestliže mezitím serverová předloha úplně zmizela, aplikace může místní jídlo uvolnit pro nové založení při příštím sync. Při chybě obnovení nepočítejte automaticky s tím, že se nikde nic nezměnilo: aktivování na serveru a propojení telefonu jsou dva kroky. Pokud otázka zůstává nebo se vrací, zkontrolujte konkrétní předlohu a připojení před dalším rozhodováním.

## Vybrat, co platí v telefonu a na serveru

Dialog **název jídla — co platí?** ukazuje hodnoty **v telefonu** a **na serveru**. Objevuje se v katalogu nebo při otevření dotčeného detailu, pokud je uložený nevyřešený rozdíl.

1. Přečtěte všechny vypsané řádky. Porovnávají se název, sacharidy, výchozí porce, jednotka a oblíbené. Sacharidy patří celé výchozí porci; **nevím** je něco jiného než **0 g**.
2. Zvolte **Platí telefon**, pokud chcete odeslat místní předlohu. Změna se zařadí do fronty; zavřený dialog ještě nepotvrzuje přijetí serverem.
3. Zvolte **Platí server**, pokud chcete do telefonu převzít zobrazený serverový podklad. Přijme se celá tato skupina pěti polí, ne výběr jednotlivých řádků.
4. Použijte **Rozhodnu později**, pokud podklady nestačí. Zbývající otázky se nyní neotevřou. Dříve potvrzené volby v této sérii zůstávají provedené.

Energie, bílkoviny, tuky, vláknina, kategorie, původ a fotografie se tímto dialogem neporovnávají. Zobrazený serverový podklad pochází z okamžiku odložení rozdílu; otevřený dialog jej průběžně neaktualizuje. Při mezitím provedených úpravách proto předlohu po rozhodnutí zkontrolujte v detailu.

Po volbě telefonu sledujte frontu synchronizace. Pokud přenos neběží nebo další otázka skončila chybou, otevřete [synchronizaci](synchronizace.md) a ověřte čekající položky. Podrobné účinky a hranice vysvětluje [technický průchod rozhodnutím](../technika/katalog-rozhodnuti.md).

Popsané kroky jsou ověřené proti zdrojům a vybraným řídicím metodám. Nový skutečný telefonní průchod a snímky čekají na ověření; dostupnost funkcí určuje [matice vydání](../zmeny/vydani.md).
