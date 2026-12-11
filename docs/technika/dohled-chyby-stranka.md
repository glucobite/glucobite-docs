# Jak stránka Chyby appky zobrazuje diagnostiku

[Technická příručka](README.md) · [Postup správce](../dohled/chyby.md) · [Reference šablony](../reference/dohled/errors-stranka.md) · [Serverová telemetrie](telemetrie-server.md)

Stránka přijímá jedinou agregovanou odpověď errors. Z ní oddělí mobilní kanál, serverový kanál a procesní stav serverové zapisovací služby. Zobrazí souhrny a seskupení, ale sama chyby nesbírá, neřadí podle četnosti a nespravuje souhlasy. Skutečný sběr, vlastníka řádku a ochranu údajů určují [telemetrie](telemetrie-server.md) a [datová vrstva diagnostiky](diagnostika-vymaz.md).

## Vstup a časové okno

GET /errors předává history_window pro odkazy 7/30/90 dní a obálku zdroje. Vykreslený popisek období používá data.window, takže šablona samostatně nesrovnává obě hodnoty. Stavový řádek ukazuje stav, čerstvost, rozhodný čas a případný kód chyby.

Chybějící či prázdná data vyvolají Diagnostiku chyb se nepodařilo načíst a tělo stránky se přeskočí. Při explicitním None se může současně zobrazit obecná hláška Data nejsou dostupná. Pravdivá data naopak dovolí vykreslení i při stale nebo unknown; stavová značka zůstává důležitá. Přímé syntetické rozpory ověřují tuto hranici, ne průchod takového vstupu produkčním klientem.

## Co skutečně ukazuje panel kanálů

| Řádek | Hodnoty a jejich zdroj |
|---|---|
| Mobil (opt-in) | mobile.events a mobile.rows, vlastní mobile.state |
| Server (provozní log) | server.events a server.rows, vlastní server.state |
| Sběrač serverových chyb | Text pipeline.state, ale stavový odznak podle server.state |
| Zachyceno / zapsáno / zahozeno | pipeline.captured,written,dropped |
| Jmenovitě nesbíráno | noise_filtered a rozpis noise_filter_rules, pokud není explicitně None |
| Poslední zápis sběrače | last_flush_at přes společné formátování času |
| Poslední chyba zápisu | Truthy last_flush_error, vždy s degraded odznakem |

Pending, počet průchodů a last_captured_at tato šablona nevypisuje. Tyto údaje mohou existovat v podkladové telemetrii; nejsou ale dalšími viditelnými řádky této stránky. Počítadla pipeline patří procesu od startu, kdežto záznamové agregace mají vybrané časové okno.

Hodnoty se nepřepočítávají. Explicitní None má pomlčku, ale chybějící atribut může být prázdný text. Podmínka noise_filtered is not none navíc může přijmout Undefined a vykreslit řádek bez počtu. Formátování proto není náhradou validace odpovědi.

Poslední průchod zápisem není automaticky úspěšné uložení dat. Podrobně doložená serverová větev může při chybě DB zahodit vybranou dávku bez zvýšení dropped; nula tohoto čítače proto sama nedokládá úplnost. Šablona starou chybu nečistí a nezjišťuje její účinnost.

## Poznámky a prázdné kanály

Tři vysvětlení jsou nezávislá. Příznak empty_but_instrumented zobrazí pozitivní poznámku o nule při doloženém sběru. Mobilní not_instrumented upozorní, že chybějící záznamy nejsou bezchybný provoz. Pipeline s neprázdným stavem mimo alive/disabled vypíše varování o neúplnosti, včetně starting/not_started.

Šablona neověřuje vzájemnou konzistenci těchto vstupů. Synteticky lze vykreslit pozitivní poznámku i další varovný text. Současná backendová cesta pro úplnou nulu není automaticky schopna pozitivní příznak dodat; [návod](../dohled/chyby.md) tuto dosažitelnost odděluje od existence šablonové větve.

Pokud je data.total_rows falsy, zobrazí se Za období nedorazil ani jeden záznam a všechny skupiny se přeskočí. Kanálový panel zůstává. Pokud total_rows truthy, vykreslí se total_events a total_rows a níže jednotlivá seskupení. Šablona nepočítá součet skupin a neověřuje, že jsou čítače kladná celá čísla.

## Skupiny a význam popisků

| Skupina panelů | Klíče | Chování prázdna |
|---|---|---|
| Pouze server | kind,screen,endpoint | Prázdná skupina nevytvoří panel. |
| Oba kanály | source,platform,kind,endpoint,screen,version,device,manufacturer,os | Panel vznikne vždy; prázdná skupina má not_instrumented a Žádná data v tomto řezu. |

Top N znamená délku dodaného seznamu, nikoli nově provedený výběr v šabloně. Backendový limit a pořadí jsou samostatnou vlastností agregace. Každý řádek zobrazuje klíč, výskyty a uložené řádky. U kind,endpoint,screen,version se při nenulové hodnotě přidá počet modelů zařízení device_variants. U ostatních pěti kategorií se tento počet nevypisuje. Není to počet jedinečných osob.

Známé serverové události mají doplňující slovník `SERVER_EVENT_LABELS` a helper `server_event_label`, registrovaný do Jinja globals v hlavním modulu. Helper přijme běžný řetězec, ořízne mezery a hledá přesný klíč; neprovádí lower/casefold ani překlad podřetězce. Neřetězec, prázdný nebo neznámý klíč vrací `None`. Zachování původního klíče řeší šablona: při známém přidá `český název · původní klíč` a předřadí vysvětlení do nápovědy, jinak zobrazí původní klíč.

V samostatných serverových panelech se lookup volá u všech tří kategorií `kind`, `screen`, `endpoint`; ve společných panelech pouze při `key == "kind"`. V ostatních společných kategoriích se stejné textové hodnotě český doplněk nepřidá. Popisky nemění počty, kategorie, závažnost ani datový přístup. [Tři známé události a jejich význam](../dohled/chyby.md#české-popisky-serverových-událostí) mají také [samostatné funkční karty](../reference/dohled/pravidla.md#symbol-2256d7c3673acebb).

Last_seen se připojuje do rozbalovací nápovědy jako původní text, bez převodu local_time. Na rozdíl od časů zdroje či posledního flush tedy nemusí být zobrazen v Praze. Chybějící hodnota je pomlčka. Klíče i nápověda používají HTML escapování; v této vrstvě není další anonymizační filtr.

Výskyt chyby u jedné verze nebo výrobce není sám důkaz příčiny. Tooltipy aplikace obsahují v těchto bodech silnější formulace, než poskytuje agregace bez počtu instalací a dalších souvislostí. Příručka je záměrně vykládá jako vodítko k diagnostice, nikoli jako závěr vyšetření. Stejně tak pevná věta nad stránkou o serverových řádcích neprovádí nové právní ani datové posouzení jejich původu.

## Ovládání a ověření

Na stránce není grafové plátno, a proto společný [CSV export grafů](dohled-grafy.md) není exportem těchto tabulek. Není zde editor, oprava, výmaz ani tlačítko odeslání oznámení. Změnu intervalu obstará nový GET; návrat hlavní navigací nevyžaduje ukládání.

Historická verze errors.html s base/macros prošla 63 kontrolami; není to nový běh nynější změny popisků. Dvě změněné jednotky byly aktuálně přečteny staticky. Původní rozsah kontrol: všechna členění, chybějící/explicitní údaje, stavové větve, časové popisky, filtry šumu a HTML escapování. Registry mají 12 logických jednotek. Data byla syntetická; žádné skutečné logy, účty ani síť nebyly použity. Vizuální čitelnost, prohlížeč a dostupnost skutečného sběru jsou oddělené důkazy.
