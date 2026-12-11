# Potraviny a osobní katalog jídel

[Rozcestník](../README.md) · [Zapsat jídlo a získat návrh](jidlo-a-navrh.md) · [Import katalogu](import-katalogu.md) · [Deník](denik.md) · [Fotografie](fotografie.md)

Katalog je seznam jídel, který opakovaně používáte. Deník zaznamenává jednotlivé události, kdy jste jedli. Úprava názvu či výchozí porce v katalogu a oprava konkrétního snědeného jídla jsou různé úkony.

## Vlastní položka

Otevřete **Menu → Katalog jídel → Přidat jídlo**. Vyplňte název, výchozí porci a její jednotku. Sacharidy v gramech se vztahují k celé této výchozí porci. Například pro „Pečivo“, porci 80 g a sacharidy 40 g má poloviční porce 40 g pečiva a 20 g sacharidů. Gramy porce nejsou automaticky gramy sacharidů.

Sacharidy mohou zůstat prázdné, pokud je neznáte. Prázdné pole znamená neznámý údaj; nula je výslovná nulová hodnota. Porce musí být kladné konečné číslo. Lze doplnit energii v kcal, bílkoviny, tuky, vlákninu a hmotnost porce. Všechny živiny se opět vztahují k výchozí porci. Desetinná čárka je podporovaná.

Vyberte kategorii a případně **Oblíbené**. Bez načtených kategorií lze jídlo uložit bez kategorie. Pozdější dostupnost kategorií není automatické přiřazení jedné z nich k této předloze. **Uložit** vytváří místní položku. Její dostupnost na jiném telefonu závisí na úspěšné synchronizaci. Založení položky samo nezapisuje, že jste jídlo snědli.

V katalogu lze hledat podle názvu a filtrovat kategorie. Otevření položky zobrazí detail s fotografií, editovatelnými údaji a případně informacemi o pozdním vzestupu. Změny potvrďte tlačítkem **Uložit**. Pro úpravu porce již snědeného jídla přejděte do [Deníku](denik.md).

## Hledání ve veřejné databázi

Volba **Hledat v databázi potravin** otevírá hledání podle názvu. Výsledky spojují dříve uložené údaje telefonu a serverové hledání. Server používá vlastní databázi a Open Food Facts; USDA je doplňková větev při malém počtu výsledků a dostupné konfiguraci. Položka BLS představuje tabulkový průměr nebo recepturu, nikoli laboratorně ověřené složení konkrétního zakoupeného kusu.

Otevřete odpovídající výrobek a ověřte jeho název, značku, původ a údaje z obalu. Barevné označení A/B/C či odhad vyjadřuje kategorii zdroje záznamu. Není to klinické schválení ani záruka, že výrobce nezměnil recepturu. U USDA karta upozorňuje, pokud údaj o sacharidech zahrnuje vlákninu; aplikace zobrazené sacharidy automaticky nepřevádí na jinou nutriční definici.

Na nutriční kartě zadejte skutečnou hmotnost v gramech. Výchozí je deklarovaná porce výrobku nebo 100 g. Všechny přepočtené živiny se mění s hmotností; chybějící hodnota se zobrazuje jako otazník. Poté zvolte jednu z akcí:

| Akce | Co vznikne |
|---|---|
| Zapsat jídlo | Položka katalogu a událost jídla s aktuálním časem, snímkem živin a synchronizační frontou. Navazující obrazovka může nabídnout návrh dávky. |
| Pouze přidat do katalogu | Položka pro budoucí použití. Událost jídla ani inzulinu nevzniká. |
| Zavřít kartu před zahájením ukládání | Bez uložení jídla. Již rozběhnutý zápis samotné zavření nezastaví. |

Opakované přidání stejného výrobku touto kartou může vytvořit více osobních položek. Tato cesta nepoužívá stejnou kontrolu názvových duplicit jako hromadný import.

## Čárový kód

Otevřete skener z nabídky jídla a dovolte fotoaparát. Zaměřte kód výrobku. Po rozpoznání se hledání dočasně zablokuje, aby jedno nepřetržité snímání neotevřelo více karet. Po zavření nalezené potraviny bez výběru se skenování obnoví.

Při připojení se ověřuje aktuální serverový výsledek. Nedostupná síť může vést k použití uložené kopie. Karta pak uvádí datum uložení a že údaje nejsou aktuálně ověřené; pokud server výrobek nenajde, jde o odlišné upozornění od výpadku sítě. Bez nalezené či uložené potraviny aplikace nabídne ruční zadání. Neznámý kód neznamená výrobek bez sacharidů.

U výsledku hledání označeného jako vyžadující obnovu může být otevření zablokované, pokud nelze ověřit kód ani použít vhodnou kopii. Připojte se a zopakujte hledání, nebo založte vlastní položku podle obalu. Při souběžném rychlém měnění hledaného textu není ve stránce úplná ochrana pořadí síťových odpovědí; před výběrem zkontrolujte, že výsledek odpovídá poslednímu dotazu.

## Historie výsledků u jídla

Katalog může zobrazit počet výskytů, **Ø 1. dávka**, úspěšnost z vyhodnocených výskytů a míru opory v datech. Počet snědení není počet použitelných vyhodnocení. **Nevyhodnoceno** se nesmí číst jako 0% úspěch. Průměrná první dávka není automaticky vhodná dávka pro další jídlo; nový [návrh](jidlo-a-navrh.md) zohledňuje aktuální kontext.

Statistiky se získávají ze serveru. Jejich nenačtení nemusí zakrýt místní katalog. Označení „pizza efekt“ rozlišuje zadání uživatele, měření nebo obojí; podrobnosti jsou v detailu potraviny. Nepřenášejte tuto značku na každý výrobek stejného názvu bez kontroly své položky.

## Smazání a opětovné objevení položky

Podržením řádku otevřete **Smazat jídlo** a potvrďte název. Aplikace čeká na pokus o smazání serverové předlohy, poté uklízí fotografii a místně ji označí jako neaktivní. Síťovou chybu ignoruje, chybu úklidu fotografie nebo místního zápisu už ne; výsledek může být částečný. Zmizení z telefonu samo nepotvrzuje smazání na serveru. Otázka **Obnovit smazané jídlo?** se týká jiné konkrétní situace: nové místní jídlo narazí při odeslání na stejný klíč dříve smazané serverové předlohy. Rozhodnutí není pokyn znovu zaznamenat historickou konzumaci.

## Ověření a odpovědnost

Vlastník oblasti: mobil a potravinový katalog. Stav: popis ověřen čtením registrovaných stránek a jejich ukládání; průchod na zařízení v této dokumentaci neproveden. Platnost se řídí [evidencí vydání](../zmeny/vydani.md). Implementace: `FoodSearchPage`, `najdiPotravinuPodleKodu`, `NutritionCard`, `MealsCatalogPage`, `FoodDetailPage`, `routers/foods.py`.

## Jak číst čísla v katalogu

Počet výskytů vychází ze serverových protokolů. Úspěšnost se počítá pouze z vyhodnocených protokolů; bez vyhodnocených dat je neznámá. Průměr první dávky a štítek jistoty jsou historickým souhrnem, který nepřepočítává současnou porci ani aktuální aktivní inzulin. Jejich přesný význam a omezení vysvětlují [statistiky katalogu](../medicina/statistiky-katalogu.md). Pro aktuální návrh použijte odpovídající průchod aplikace.

## Zkontrolovat a potvrdit položku od AI

Položka navržená asistentem může mít v katalogu štítek **AI odhad**. V detailu je pruh **Makroživiny odhadnuté nebo nalezené pomocí AI**. Tato značka neurčuje dávku a sama neříká, které hodnoty jsou odhad a které pocházejí z dohledaného zdroje.

1. Otevřete detail položky a porovnejte velikost porce, jednotku a živiny s podkladem, podle kterého je chcete uložit.
2. Jsou-li čísla správná, klepněte na **Potvrdit hodnoty**. Máte-li neuložené změny, nejprve je uložte; potvrzovací tlačítko je do té doby nedostupné.
3. V dialogu přečtěte vysvětlení a potvrďte **Ano, zkontrolováno**. Zrušení ponechá původ beze změny.
4. Po hlášce **Hodnoty potvrzeny** se detail znovu načte a značka AI zmizí. Čísla se tímto tlačítkem nemění.

Uložení skutečné úpravy živin nebo referenční porce označení také odstraní. Pouhá změna názvu, kategorie nebo oblíbené položky je neodstraňuje. Místní potvrzení čeká na přenos serveru, pokud spojení není dostupné; úspěšná hláška není doklad dokončené synchronizace.

Pokud potvrzení skončí chybou a štítek přesto zmizí, zkontrolujte stav synchronizace. Kód dovoluje dílčí úspěch místního zápisu před chybou zápisu do fronty; opakované klepnutí nemusí chybějící přenos obnovit. [Přesný význam a omezení potvrzení](../technika/potvrzeni-ai-hodnot.md).

Samostatný [návod asistenta katalogu](asistent-katalogu.md) vede od tlačítka Zeptat se ChatGPT přes dotaz až po kontrolu návrhu před uložením; fotografickou část vymezuje verzí.

Podrobný [návod k výživovým polím](vyzivova-pole.md) vysvětluje platný zápis, jednotky, neznámé hodnoty a opravu chyb.

Celý [průchod detailem jídla](detail-jidla.md) vysvětluje samostatné ukládání fotografie a pozdního vzestupu, význam obou tlačítek Uložit, historii a řešení chyb.

[Podrobný návod karty potraviny](karta-potraviny.md) vysvětluje štítky BLS, uloženou hodnotu telefonu, kontrolu počáteční gramáže a dvě různé ukládací akce.

[Podrobná správa katalogu](katalog-jidel.md) rozlišuje filtrování, vytvoření předlohy, aktuální editaci přes detail, čekající obnovu a možné částečné chyby mazání.

Podrobný postup: [skenování a dostupnost výrobku](skenovani-potravin.md).

Podrobný postup [hledání podle názvu](hledani-potravin.md) rozlišuje veřejnou databázi, kopie uložené v telefonu a osobní katalog.
