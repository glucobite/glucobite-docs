# Sdílené karty a rozhraní kroku průvodce

[První nastavení](../uzivatel/prvni-spusteni.md) · [Všech 26 definic](../reference/mobile/pruvodce-karty-a-kontrakt.md) · [Navigace](pruvodce-navigace.md) · [Baterie a Nerušit](../reference/mobile/pruvodce-v2-pero-dnd-baterie.md)

Společné bloky sjednocují podobu vysvětlení a oprávnění. Přijímají texty a stavy od kroků; samy nepřihlašují, neukládají profil, nezjišťují systémová oprávnění a neřídí alarmy. Rozhraní kroku popisuje jeho identitu, viditelnost a tělo. Navigaci a dokončení vlastní shell a controller.

## Pět komponent a jejich odpovědnost

| Komponenta | Úloha | Co sama nepotvrzuje |
|---|---|---|
| `WizardHowItWorksCard` | Ikona a vysvětlující text. | Porozumění čtenáře nebo správnost rady. |
| `WizardDoDontCard` | Kladné a potom varovné odrážky. | Kontrolu obsahu, deduplikaci nebo klinické doporučení. |
| `WizardLearnMore` | Nadpis a rozbalovací text. | Otevření textu nebo uložené přečtení. |
| `WizardPermissionRow` | Předaný tri-state stav a akce. | Nový dotaz na Android, dokončení akce nebo funkční alarm. |
| `WizardDisclaimerFooter` | Dodaný text pod průvodcem. | Přijetí souhlasu, právní či klinické schválení. |

Všechny jsou `StatelessWidget`. Build skládá widgety a čte Theme; rozbalení delšího textu vlastní framework komponenta. Lokalizaci předávají volající. Prázdný text nemá vlastní fallback. Final seznam odrážek je reference, nikoli automaticky hluboká kopie; jeho mutace sama nevyžádá rebuild. Pořadí je všechny doItems a potom všechny dontItems, bez filtrování či třídění.

## Oprávnění: tři stavy a zvláštní busy

`bool? granted` má kladnou větev pouze při true. Ukáže `grantedText` a tlačítko nevytvoří. False ukáže `missingText`, null `unknownText`; obě větve mají záporné ikony a nabídnou akci. Neznámé se tedy nezmění na „povoleno“, ale ikonou se od false neodlišuje.

`busy` přichází zvlášť od volajícího. V non-ok větvi vypne tlačítko a ukáže spinner. Při true není tlačítko ani spinner, i když busy je true. Spinner sám není měřením skutečně běžícího systémového úkolu, jen zobrazením předaného pole.

Povinný `VoidCallback onPressed` se při build nespouští. Dostupnému tlačítku se předá jeho reference, při busy null. Komponenta nemá vlastní async/await, catch, retry ani přepínání busy. Při předání asynchronní obsluhy void kontrakt neposkytuje výsledek Future. Životnost a chyby řeší konkrétní krok; baterie a Nerušit mají vlastní již přijaté obsluhy. Jejich celý přezkum zde neprobíhá znovu.

Barvy jsou role tématu. Komentáře o modré, zelené či červené nejsou zárukou konkrétní barvy, kontrastu nebo čitelnosti při zvětšeném písmu. Žádné nové měření telefonu neproběhlo.

## Kontrakt kroku

Abstraktní `WizardStep` vyžaduje `String get id`, `String title(BuildContext context)` a `Widget build(BuildContext context)`. Sám jejich výsledek nevytváří. `bool get optional` má default false, `bool showFor(WizardStepContext ctx)` default true; potomci je mohou přepsat.

ID je stabilní identita, nikoli procento hotového nastavení. Getter nemá vlastní kontrolu číselného tvaru nebo duplicit. Controller ID používá pro lookup a uloženou pozici, číselný historický formát překládá jako index. Požadavek v komentáři není runtime validací v této třídě.

Optional není validace formuláře. Controller najde první optional krok a od této hranice může nabídnout časné dokončení, které stále respektuje gate aktuálního kroku. Komentář o vždy aktivním Další nesmí přebít [skutečnou navigaci](pruvodce-navigace.md). ShowFor je výchozí filtr, nikoli kontrola přihlášení, DI nebo oprávnění. Shell vloží build tělo do scrollu, patička a navigační tlačítka jsou zvlášť.

## Kontext a status

`WizardStepContext` má povinné `bool isAndroid` a volitelné `bool hasRescueCatalog = false`. Shell je při init sestaví z platformy a registrace katalogové služby. Objekt pouze uchová bool hodnoty; není observer nebo DI kontejner. Pozdější změna okolí je sama nepřepočítá.

`StepStatus` deklaruje `pending`, `done`, `skipped`. Aktuální doslovné hledání `mobile/lib` doložilo pouze tuto deklaraci jména. Samotný enum není stavovým automatem, perzistencí ani důkazem užití dnešním checklistem. Skutečné shrnutí má samostatnou implementaci.

## Ověření

Dne 5. listopadu 2026 byly doslovně přečteny oba vlastní soubory (226 a 75 řádků), všech 26 identit a nezbytní callerové. [Reference](../reference/mobile/pruvodce-karty-a-kontrakt.md) uvádí každou smlouvu, všech 17 polí, předávaný callback a konkrétní neprovedené příklady. Neproběhlo nové celé ověření průvodce, parser/AST, analyzér, aplikace, test, systémový dialog, storage, DB, HTTP, zařízení, build ani klinické/právní schválení textů. [Evidence vydání](../zmeny/vydani.md) samostatně rozlišuje zdroj a instalaci.
