# Cache veřejných potravin v telefonu

[Technická příručka](README.md) · [Mobilní hledání](hledani-potravin-mobil.md) · [Skener](skener-potravin.md) · [Reference 30 symbolů](../reference/mobile/cache-potravin.md)

Vlastník: mobil / úložiště. Platnost: aktuální zdroj a schéma v [matici vydání](../zmeny/vydani.md). Ověření: 55 kontrol původního DAO a generovaného schématu na skutečném Driftu a SQLite v paměti. Android SQLCipher, celé databázové migrace a skutečný telefon nejsou tímto výsledkem ověřeny.

## Co se zde uchovává

Tabulka public_foods_cache uchovává místní kopie veřejných potravin, aby skener a hledání dokázaly nabídnout dostupné údaje také při výpadku spojení. Neslouží jako osobní katalog receptů nebo deník toho, co uživatel snědl. Záznam jídla vzniká až navazující akcí [karty potraviny](karta-potraviny.md).

FoodCacheDao sdílí instanci AppDatabase; sestavení závislostí registruje db.foodCacheDao do GetIt. Přístup je jednorázový přes Future, bez vlastního sledovaného streamu. DAO neprovádí HTTP ani synchronizaci s účtem. O serverové čerstvosti a náhradním použití telefonu rozhoduje vrstva [výběru podle kódu](skener-potravin.md).

## Datový slovník

| Pole | Typ, jednotka a povinnost | Význam |
|---|---|---|
| localId | Integer, primární klíč, automatický přírůstek | Identita řádku pouze v telefonu. |
| serverId | Nullable integer | Volitelné ID veřejné potraviny na serveru; není FK ani deduplikační klíč DAO. |
| barcode | Nullable text | Přesný kód včetně úvodních nul. Null, prázdný text a text s mezerami jsou odlišné. |
| name | Povinný text | Původní název; prázdný text schéma nezakazuje. |
| nameCz | Nullable text | Český název, bez automatického překladu. |
| brand | Nullable text | Značka či výrobce. |
| carbsPer100g | Nullable real, g/100 g | Dodané sacharidy. Není zde uložen příznak zahrnutí vlákniny. |
| fatPer100g | Nullable real, g/100 g | Tuk. |
| proteinPer100g | Nullable real, g/100 g | Bílkoviny. |
| energyKcalPer100g | Nullable real, kcal/100 g | Energie; žádný automatický přepočet z kJ nebo maker. |
| fiberPer100g | Nullable real, g/100 g | Vláknina, součást aktuálního schématu. |
| servingSizeG | Nullable real, g | Referenční gramáž porce; není množstvím již zaznamenaného jídla. |
| servingDescription | Nullable text | Slovní popis referenční porce. |
| source | Povinný text | Původ dat; schéma nemá omezení na seznam známých zdrojů. |
| confidence | Povinný text, default C | Štítek dodaných dat; slouží i k řazení. |
| category | Nullable text | Kategorie veřejné potraviny, bez FK na osobní kategorii jídel. |
| cachedAt | Povinný DateTime, default aktuální databázový čas při insertu | Okamžik uložení kopie, pokud jej volající nepředá výslovně. |

Null výživového pole znamená chybějící údaj; nula je hodnota. Tabulka neobsahuje kontrolu nezápornosti maker či gramáže, enum štítků ani validační pravidlo pro kód. Izolované kontroly doložily přijetí prázdných textů, neznámého štítku a záporného čísla. To popisuje hranici databázové validace, nikoli doporučený vstup do aplikace.

V tabulce chybí mimo jiné userId, sugarPer100g, sourceId externího poskytovatele, needsRefresh a příznaky definice sacharidů. Převod do/z cache proto není bezeztrátovou kopií PublicFood. Podrobnosti mapování a textové náhrady USDA jsou v [mobilním kontraktu](potraviny-mobilni-kontrakt.md) a [referenci skeneru](../reference/mobile/skener-potravin.md).

## Přesné chování zápisu

Upsert má dvě větve. Pokud entry.barcode.value není null, vyhledá přesnou shodu kódu s limitem jeden. Při nálezu aktualizuje řádek podle nalezeného localId. Pokud kód chybí nebo nebyl nalezen, provede insertOrReplace.

Komentář „podle kódu nebo name+source“ neodpovídá implementaci: druhé vyhledání podle názvu a zdroje zde není. Jedinou jedinečnou identitou schématu je localId. Běžné opakované uložení bez kódu i bez localId vytvoří další řádek. Stejný serverId tomu nebrání.

Syntetický příklad: dvě volání s name=Demo, source=seed a barcode=null vytvořila dva řádky. U stejného neprázdného kódu druhé volání aktualizovalo první nalezený řádek a zachovalo jeho localId. Prázdný řetězec kódu je nenull, takže i ten funguje jako klíč aktualizace. Mezery DAO neodstraňuje.

V aktualizační větvi Drift Companion rozlišuje nepřítomné pole a přítomný null: nepřítomné pole zachová starou hodnotu, přítomný null vymaže nullable údaj, nula se uloží jako nula. Update bez cachedAt datum sám neposune. Běžný mapovací helper potravinaDoCache ale nový čas předává výslovně.

Výslovně dodaný localId může v insertOrReplace větvi nahradit řádek pod stejným primárním klíčem. Vynechaná pole pak dostanou insertové defaulty nebo null; nejde o tutéž operaci jako částečný update podle kódu.

Metoda nemá vlastní transakci, opakování ani zámek mezi čtením a zápisem. Tabulka dovolí duplicitní kódy a lookup nemá ORDER BY. Když duplicity už existují, upsert změní pouze vybraný jeden řádek. Přesné pořadí souběhu více databázových instancí nebylo tímto během ověřeno.

## Hledání a nedávné položky

Lookup kódu je přesná rovnost s LIMIT 1. Nevyhodnocuje délku, kontrolní součet ani stáří kopie. Novější a starší záznam rozlišuje až okolní tok aplikace, pokud má odpovídající informace.

Textové hledání používá LIKE s oboustranným zástupným znakem nad name, nameCz a brand. Podmínky spojuje OR a řadí pouze confidence vzestupně. Výchozí limit DAO je 15, ale obrazovka hledání jej snižuje na 10. Neprobíhá slovní relevance, skládání diakritiky ani trim.

Vzor se předává jako SQL parametr, takže apostrof nevytváří SQL příkaz. Znaky % a _ však zůstávají zástupnými znaky LIKE. Prázdný dotaz proto může vrátit všechny položky v rámci limitu. DAO nehlídá rozsah limitu: nula v ověřeném prostředí vrací prázdný seznam a −1 umožňuje neomezený výsledek.

Na použitém Windows SQLite rozlišoval LIKE velká/malá ASCII písmena bez ohledu na velikost, ale neprováděl odpovídající převod českých znaků. Přesná česká shoda fungovala, hledání bez diakritiky nikoli. Toto je doložený výsledek daného enginu; stejné kolacionální chování na Android SQLCipher vyžaduje vlastní kontrolu.

GetRecent řadí cachedAt sestupně, standardně vrací deset položek. Čtení ani použití položky datum automaticky neposouvá. Při shodných časech nemá druhý řadicí klíč. Neodstraňuje duplicity. Textová obrazovka může shodné klíče při sloučení skrýt, ale tím se duplicity v databázi nesmažou; navíc už mohly spotřebovat místa v omezeném místním dotazu.

## Životnost, účet a migrace

DAO nemá TTL, maximální počet řádků ani vlastní mazání starých položek. Kopie z roku 2020 byla v syntetickém testu dostupná i nyní. Datum uložené kopie proto nepovažujte za automatickou záruku použitelnosti; slouží k vysvětlení jejího původu.

Ve zdroji AppDatabase je vytvoření tabulky součástí upgradu z verze nižší než 8 a vláknina se přidává při upgradu z verze nižší než 14 přes pomocnou kontrolu existence sloupce. Aktuální schemaVersion je 14. Tyto větve byly přečteny; zkouška starých skutečných databází se při tvorbě dokumentace neprováděla.

WipeAllHealthData tuto tabulku úmyslně neodstraňuje. Nemá userId a veřejné kopie zůstávají po běžném přepnutí účtu ve stejném telefonu. To je rozdíl oproti osobnímu katalogu a zdravotním událostem. Není to příslib zachování po odinstalaci nebo smazání celé databáze.

AppDatabase používá pro běžné zařízení vlastní cestu otevření a šifrování. Zdejší paměťová databáze ji záměrně vůbec neotevřela; nebyly čteny klíče, účty nebo soubor s daty telefonu.

## Co dokládá ověření

Běh používal původní DAO, původní generované třídy tabulky/řádku/Companion, Drift 2.31.0, balíček sqlite3 2.9.4 a Windows SQLite 3.51.1. Zmenšená databázová obálka vlastnila jen tuto jednu tabulku a čerstvá syntetická data v paměti. 55 kontrol pokrývá schéma, defaulty, zápis, duplicity, přesný lookup, LIKE, pořadí, limity, stáří a propagaci chyby.

Definice Table byla porovnána s použitými generovanými sloupci. To není potvrzení nové regenerace souborů ani kompletní migrační zkouška. První pokus skončil chybou JSON porovnání data v dokumentačním nosiči; po opravě nosiče prošlo všech 55 kontrol. Aplikace se neměnila.
