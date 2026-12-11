# Čísla a výživový formulář katalogu

[Technika](README.md) · [Uživatelský postup](../uzivatel/vyzivova-pole.md) · [Reference 25 symbolů](../reference/mobile/cisla-vyzivovy-formular.md) · [Výživa a záznamy](vyziva-a-zaznamy.md)

Společný parser sjednocuje zápis desetinné čárky a tečky v mobilních polích. Sdílený formulář pak obsluhuje pět nepovinných výživových údajů katalogu. Odděluje neznámý údaj od známé nuly a vrací rodiči buď platnou pětici, nebo chybu celého formuláře. Neukládá jídlo, nezapisuje snědenou událost a nepočítá dávku.

Platí pro zdrojový snímek uvedený v [evidenci vydání](../zmeny/vydani.md). Parser a výživová pole jsou starší funkce; novější značka AI má vlastní podmínky dostupnosti v uvedené evidenci. Celé dva moduly mají významovou referenci. 69 izolovaných kontrol ověřilo původní parser, řídicí logiku polí, kontroléry a souhrnný text; vykreslení Flutteru a skutečná klávesnice ověřeny nebyly.

## Od textu k uložitelnému záznamu

1. Rodič vytvoří MakraKontrolery, případně z existujícího MealsTableData.
2. MakraFormular vykreslí texty a pro každé pole vypočte chybu. Změna vyvolá onChanged rodiče; rodič obvykle nastaví neuloženou změnu a nové vykreslení.
3. Getter hodnoty předá všech pět textů do hodnotyMakerZTextu. Jediná neplatná hodnota způsobí null za celý formulář.
4. Platný záznam může mít všechny hodnoty null. Teprve rodič rozhodne o uložení do katalogu a synchronizační fronty.
5. Při opětovném načtení naplnit přepíše všech pět textů. Vlastník nakonec uvolní kontroléry přes dispose.

MakraKontrolery používají dialog v MealsCatalogPage a FoodDetailPage. Krátký text výživy se používá u snímku konkrétní události v MealOccurrenceView. Tyto dvě role se nesmějí zaměnit: změna katalogu není přepsání již uloženého snímku události. Přesné navazující pravidlo popisuje [výživový snímek](../medicina/vyziva-snimky.md).

## Pravidla obecného parseru

parseLocalizedNumber přijímá String? a přepínač nulaPovolena, výchozí false. Po odstranění okolních mezer přijme číslice s nejvýše jednou čárkou nebo tečkou a s číslicemi za oddělovačem. Úvodní číslice mohou chybět: ,5 i .5 znamenají 0,5. Čárku převede na tečku a ověří konečnou nezápornou hodnotu double. parseLocalizedPositive je obal se zákazem nuly.

| Vstup | Výsledek |
|---|---|
| 12,5 nebo 12.5 | 12,5 |
| Mezery kolem 0,5 | 0,5 |
| 0 nebo 0,0 | Pouze s nulaPovolena |
| Prázdné, null | Bez číselného výsledku |
| +1, -1, -0 | Odmítnuto |
| 1e-7, 1 000, 1,2.3, 12, | Odmítnuto |
| Nekonečno, NaN, extrémní přetečení double | Odmítnuto |

Parser neurčuje jednotku ani horní mez. Samotný kladný výsledek tedy není důkaz splnění serverového rozsahu konkrétního pole. Nevynucuje ani maximální počet desetinných míst. U extrémně malého čísla v dlouhém desetinném zápisu může double podtéct na nulu; potom rozhoduje pravidlo povolené nuly. To je numerický limit datového typu, nikoli zaokrouhlení stanovené výživovým formulářem.

chybaLokalizovanehoCisla navíc rozlišuje povolené prázdné pole. Neprázdný chybný text se nepromění na neznámou hodnotu. Text běžné číselné chyby je stále pevně český; nepřepíná se s jazykem aplikace a i pro pole s povolenou nulou říká „kladné číslo“.

## Meze pěti výživových polí

Všechny údaje se vztahují k výchozí porci katalogu.

| Pole | Jednotka | Platný známý rozsah | Prázdné |
|---|---|---|---|
| Energie | kcal | 0 až 5000 včetně | null |
| Bílkoviny | g | 0 až 2000 včetně | null |
| Tuky | g | 0 až 2000 včetně | null |
| Vláknina | g | 0 až 2000 včetně | null |
| Hmotnost porce | g | Více než 0, nejvýše 5000 | null |

Stropy pocházejí z konstant formátu katalogu. kodChybyMakra vrací cislo při chybném zápisu a max při překročení stropu; rovnost stropu je přípustná. MakraFormular._chyba překládá max lokalizovanou větou s mezí. Jde o technické validační rozsahy, nikoli doporučené hodnoty k jídlu.

Formulář sám nekontroluje součet živin vůči hmotnosti, energetickou bilanci, vztah vlákniny k sacharidům ani věrohodnost názvu. Hmotnost porce není totožná s množstvím v hlavním poli Porce: hlavní jednotka může být kus, zatímco hmotnost stále znamená gramy. [Import katalogu](mobilni-katalog-format.md) má další společná pravidla; jejich existence neznamená, že je vykonává každý ruční formulář.

## Editační a souhrnný text mají různé účely

textMakra zachová přesnost toString a pouze odstraní koncovou .0. Neprovádí převod na čárku ani zaokrouhlení. Význam null zachová jako prázdný řetězec. Při načítání se proto může objevit tečka i v českém rozhraní.

kratkyTextVyzivy zobrazuje energii, na výslovný požadavek sacharidy, potom bílkoviny, tuky a vlákninu. Neznámé položky vynechá, známou nulu zachová. Pokud nezbude žádná položka, vrátí null a volající může celý řádek vynechat. Hmotnost se v tomto souhrnu nevypisuje. cisloVyzivy používá u hodnot nejméně 10 celé číslo, jinak jedno desetinné místo, odstraní koncovou nulu a vloží čárku. Například 10,4 se v krátkém souhrnu zobrazí jako 10; uložená hodnota se tím nemění.

**Doložené omezení:** textMakra(0.0000001) vytvoří 1e-7. Vstupní parser tento text odmítne, ačkoli původní kladná hodnota je v rozsahu pole. Po načtení tak může být uložení zablokované bez nové editace. Ruční desetinný zápis stejné hodnoty projde. Nález je evidován jako FIND-D3-375; aplikace v rámci dokumentace opravena nebyla.

## Značky původu

ZImportuZnacka pouze kreslí lokalizovaný štítek; katalog a detail rozhodnou o zobrazení podle source == import. ZAiZnacka zobrazuje „AI odhad“ s delší nápovědou; obě dohledaná volající místa používají jeZdrojAi. Samotný widget původ neověřuje ani nepotvrzuje hodnoty. Značka AI v těchto místech patří k jídlu v katalogu a detailu, nikoli do výběru kalkulačky.

Potvrzení a změnu AI původu řeší [samostatný průchod](potvrzeni-ai-hodnot.md). Zobrazení značky neprokazuje věrohodnost, úplnost nebo správnost živin.

## Důkaz a jeho hranice

Původní těla funkcí byla spuštěna s výslovnými paměťovými náhradami TextEditingController a databázových řádků, s původními konstantami a českými texty ARB. Kontroly zahrnují hranice, odmítnuté zápisy, známou nulu, přepis a uvolnění kontrolérů, souhrn a neslučitelnost exponentu.

Vizuální metody, barevné tokeny a volající místa byly přečteny. Nebyl proveden render, skutečné ukládání na telefon, serverová synchronizace, dávkový průchod ani klinické posouzení. Tato kapitola popisuje software; zdravotní interpretaci živin nepřidává.
