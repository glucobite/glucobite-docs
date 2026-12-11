# Rychlé jídlo: hledání, výživa, katalog a místní zápis

[Technická příručka](README.md) · [Nabídka plus](nabidka-akci.md) · [Výpočet sacharidů](../medicina/sacharidy-rychleho-jidla.md) · [Reference jádra](../reference/mobile/rychle-jidlo-jadro.md) · [Katalogový formát](mobilni-katalog-format.md)

Vlastník: mobil / jídlo a synchronizace. Platnost: aktuální implementace U8 podle [evidence vydání](../zmeny/vydani.md). Rychlé jídlo může vzniknout z ručně zadaných sacharidů nebo z člověkem zkontrolovaného odhadu AI. Jádro připraví výživové hodnoty, případně založí katalogovou předlohu a zapíše konzumaci. Samo nepočítá dávku inzulinu.

## Čtyři odlišné výsledky

| Výsledek | Která vrstva jej vytváří | Co ještě neprokazuje |
|---|---|---|
| Číslo sacharidů za snědené jídlo | Ruční formulář nebo kontrola položek AI | Správnost odhadu, klinickou vhodnost nebo existenci záznamu |
| Katalogová předloha | Lokální manual insert nebo serverový AI import | Že vznikl záznam snědení |
| Výskyt jídla a fronta | `_zapsatZaznam` v místní DB transakci | Doručení na server nebo podání inzulinu |
| Nabídka dávky | Navazující sdílené rozhodnutí a MealInsightCard | Že uživatel návrh přijal nebo dávku skutečně podal |

Jídlo obsahuje název, čas konzumace, množství s jednotkou, poznámku a sacharidy **za celé snědené množství**. Volitelná kcal, bílkoviny, tuky, vláknina a hmotnost mají stejný význam. Null zůstává neznámou hodnotou. Writer tato čísla již nenásobí porcí; předpokládá ověření volajícím. Přímé vložení nevalidního objektu neodmítne ve své vrstvě.

## Hledání v katalogu

Rychlé přidání používá `odpovidaHledani`. Nejprve převede text na malá písmena, nahradí vybrané latinské znaky podle pevné tabulky, vše mimo ASCII písmena a číslice změní na mezery a odstraní okrajové mezery. Každé slovo dotazu musí být podřetězcem normalizovaného názvu; pořadí slov nerozhoduje. Například `zrnn roh` najde Rohlík celozrnný.

Jde o konkrétní tabulkovou normalizaci, nikoli úplnou podporu jazyků. Rozložené Unicode znaménko může slovo rozdělit; znaky jiné abecedy se mohou odstranit celé. Prázdný normalizovaný dotaz, například samotná interpunkce, propustí všechna jídla. Počet kategorií/oblíbených jídel omezuje jiná vrstva před filtrem.

Pro nabídku „máte v katalogu“ existuje odlišná heuristika `podobnaJidla`: vynechá slova kratší než tři znaky, celá čísla a pevný seznam výplně. Dvě slova jsou stejná při přesné rovnosti nebo společném začátku alespoň `max(4, délka kratšího slova − 2)` znaků. Položka projde, pokud pokrývá celý dotaz, nebo pokud celý název pokrývá alespoň polovinu počtu významných slov dotazu.

Výsledné skóre je počet pokrytých slov dotazu / počet slov dotazu. Není to pravděpodobnost stejného jídla, porce ani stejné výživy. Řazení upřednostní skóre, oblíbenost a kratší název; standardně se nabídnou nejvýše tři položky. Duplicity slov se nededuplikují, takže například opakovaný název může změnit početní bránu. Záporný parametr max není podporovaný ověřenou validací a může vyvolat RangeError; běžný caller používá kladný default.

## Názvy pro AI a ověření vrácené shody

`nazvyProAi` připravuje jména, ne celé objekty MealEntity. Seřadí je podle oblíbenosti, místní četnosti záznamů a nakonec sestupného lokálního ID. Vynechá jména odmítnutá katalogovou validací, každé zkrátí na 80 Unicode znaků a odstraní duplicity klíčem bez ohledu na velikost a mezery. Diakritiku tento duplicitní klíč zachovává. Default je nejvýše 200 názvů; helper má parametr max a sám nezakazuje jeho zvýšení.

Četnosti, ID ani makra ve výsledném seznamu nejsou. Obsah samotného názvu se však nepřepisuje podle významu; uživatelem vložený osobní údaj ve jméně tím automaticky nezmizí. Pomocník názvy sám neodesílá. Předání do konkrétního dotazu zajišťuje asistent a jeho stránka; seznam se nemá zaměňovat za celý katalogový záznam.

AI vrácená shoda musí odpovídat jednomu odeslanému názvu a také některé položce současného katalogu. Porovnání používá stejný očištěný a zkrácený klíč. **Shoda není stabilní identifikátor jídla.** Dvě odlišná jména se stejnými prvními 80 znaky se mohou slít; při ověření se vrátí první odpovídající položka v aktuálním pořadí katalogu, i když AI seznam předtím upřednostnil jinou oblíbenou položku. Nabídka shody proto nenahrazuje kontrolu uživatelem.

## Ruční zápis

Bez volby katalogu writer vytvoří jen event s `mealId=0`. Při volbě katalogu nejprve vloží lokální položku se zdrojem `manual`, jejím množstvím a výživou, a teprve potom vytvoří event s touto lokální PK. Lokální PK se vrací také volajícímu pro historii.

Katalogový insert není uvnitř následné eventové transakce. Pokud vložení eventu nebo fronty selže, již vytvořená katalogová položka se touto službou neodstraní. Opakovaný pokus může vytvořit další předlohu; writer neprovádí vlastní kontrolu duplicit jmen.

## AI zápis a serverové ID

Pokud se nemá ukládat katalogová předloha, AI cesta zapíše event bez vazby. Pokud dostane připravenou položku, odešle obálku `format`, `version`, `items` s jediným společným jídlem přes import s `source=ai` a `dry_run=false`. Explicitně vložený testovací importer má v konstruktoru přednost před API klientem.

| První řádek odpovědi importu | Výsledek katalogu | `mealId` eventu |
|---|---|---|
| `created` s kladným číselným ID | `ulozeno` | Záporné serverové ID |
| `created` bez použitelného ID | `ulozeno` | 0, bez vazby |
| `skipped_duplicate` | `uzExistuje` | 0; existující katalogovou položku automaticky nepřipojí |
| `rejected` | `odmitnuto` a důvod | 0 |
| `filled`, jiný stav nebo žádný řádek | `nepodarilo` | 0 |
| Chybějící importer či chyba importu | `nepodarilo` | 0 |

Záporné serverové ID označuje katalogovou položku, která dosud nemusí mít lokální kopii. Je to existující synchronizační konvence, nikoli nová záporná lokální PK. AI writer nevytváří druhou lokální kopii katalogu a ve výsledku nevrací serverové ID jako `lokalniMealId`.

Pole `meal_id` se v mobilním výsledku importu čte pouze z `num` přes `toInt`: řetězec se neparsuje, desetinná část by se odřízla. Kladnost ověřuje až writer. Katalogový souhrn pro jiné obrazovky při rekonstrukci řádků toto pole nepřenáší; rychlý writer používá přímo původní výsledek API.

Serverový import se provede před místní transakcí a nepodléhá jejímu rollbacku. Jestliže import uspěje a místní event selže, katalog může být založen bez záznamu snědení. Importní neúspěch naopak samotný event neblokuje: výsledek pro UI obsahuje oddělený stav katalogu.

## Event, fronta a opakování

`_zapsatZaznam` připraví nové UUID a současný čas zápisu, zatímco eventTime ponechá zadaný čas jídla. Poznámku trimuje a prázdnou převádí na null. V jednom požadavku na DB transakci provede insert eventu a enqueue `meal_event/create` se stejným UUID. Výživový snímek obsahuje sacharidy, kcal, bílkoviny, tuky a vlákninu; hmotnost porce do něj toto tělo nezapisuje.

Po dokončení transakce spustí synchronizační callback bez čekání. Chyba vrácené Future se zachytí a zaloguje. Pokud ale callback vyhodí **synchronně ještě před vrácením Future**, chyba projde ven po commitu. Caller může obdržet neúspěch, ačkoli event i fronta už existují. Opakovaný zápis vytvoří nové UUID a může přidat další event; služba sama nemá idempotentní klíč opakování.

Účet je zadaný v konstruktoru a writer nemá vlastní generační kontrolu. Dlouhý import ani následný zápis tedy samy o sobě nepotvrzují, že se účet během práce nezměnil. Celkovou ochranu aplikace je nutné posuzovat přes volající UI a [životní cyklus účtu](prihlaseni-mobilu.md).

## Ověření

120 izolovaných kontrol vykonalo původní hledání, přepočet, vybrané větve katalogového formátu, celý QuickAddState a celou zápisovou službu. Nosič používá RAM DAO, UUID a importní callback, nikoli skutečný Drift/SQLite engine nebo server. Pro transakci potvrzuje, že původní služba oba zápisy vložila do jednoho callbacku a katalog zůstal mimo něj; rollback dat je vlastnost explicitního nosiče, nikoli nový test databázového enginu.

První výsledek měl 119/120 kvůli chybnému očekávání dokumentačního testu: `RyŽe` a `Rýže` mají v klíči katalogu rozdílnou diakritiku. Po opravě syntetického vstupu prošlo 120/120. První běh zůstává v pracovních podkladech a nezapočítává se znovu. Aplikace se neměnila.

Skutečný AI dotaz, osobní katalog, telefon, síť a klinická vhodnost odhadu nebyly tímto během ověřeny. Obrazovkové kroky mají samostatný přezkum; tento protokol nepředstírá kompletní průchod Flutterem.

Volající stránky a skutečnou dosažitelnost stavů po chybě popisují [formuláře rychlého jídla](rychle-jidlo-obrazovky.md). Původní ruční catch byl ověřen také se synchronně selhávajícím default adapterem sync.
