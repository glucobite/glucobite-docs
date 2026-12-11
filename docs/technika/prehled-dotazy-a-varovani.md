# Otázky, zrušená připomínka a neúplná dávka v Přehledu

[Přehled](../uzivatel/prehled.md) · [Pizza odpověď](../uzivatel/pizza-oznaceni.md) · [Denní připomínka](../uzivatel/denni-pripominka-davky.md) · [Správa per](../uzivatel/sprava-inzulinovych-per.md)

Tři malé prvky ukazují tři různé skutečnosti: nevyplněnou klasifikaci již uložené dávky, místní záznam zrušené připomínky a neúplný záznam pera. Jejich společná obnova nesjednocuje zdroj dat, zacházení s chybou ani výsledek akce. Tato kapitola vysvětluje celé tři widgety v současném zdroji, včetně detailové volby pizza štítku ze stejného souboru.

## Rozsah a platnost

| Prvek | Vstupní podklad | Akce uživatele | Co akce přímo potvrzuje |
|---|---|---|---|
| Byla to pizza dávka? | Serverový seznam vhodných dávek a místně odložená ID | Ano / Ne / Teď ne | Úspěch PATCH štítku nebo místní pokus o odložení |
| Pizza dávka? v detailu | Samostatné čtení štítku podle serverového ID | Ano / Ne / Neoznačeno | Samostatný zápis štítku, nezávislý na editoru množství |
| Dnešní připomínka zrušena | Snapshot z preferences | Řádek nemá akční tlačítko | Vysvětluje místní stav; neposkytuje potvrzení všech systémových budíků |
| IOB může být vyšší | Otevřené neúplné dávky ze secure storage v časovém okně | Doplnit | Otevře ruční formulář; samotný stisk dávku nevytváří |

Popis odpovídá zdrojovému snímku 25. října 2026 a zahrnuje obnovu po návratu z pozadí. [Matice vydání](../zmeny/vydani.md) samostatně uvádí, která verze byla sestavena nebo instalována; samotný zdrojový popis nepotvrzuje chování konkrétního telefonu.

## Jak se prvky obnovují

Vlastní stav každého ze tří hlavních prvků používá `ObnovaPrehleduMixin`. Při připojení mixin zaznamená společný čas, přihlásí posluchač a vlastní `initState` zahájí první načtení. Při odstranění se sdílený posluchač odhlásí. Koordinátor má jediný lifecycle observer od prvního přihlášení do posledního odhlášení.

Přechod přes paused, hidden nebo detached připraví obnovu při následném resumed. Samotné inactive ji nepřipraví. Společná brzda má 60 sekund od posledního zaznamenání nebo vydaného signálu; nezpětný časový rozdíl kratší než brzda další signál odmítne. Čas se mění už při registraci karty a při vydání signálu, nikoli až po prokázaném úspěchu načtení každé karty. Jeden nový widget tedy může posunout společnou bránu i jiným kartám.

Signál vyvolá hook pouze u mounted stavu. Hooky vracejí `void`, na asynchronní načtení se společně nečeká. Pizza otázka při `_ukladam` obnovu přeskočí, řádek zrušení žádá nucené překreslení a upozornění na neúplnou dávku spouští `unawaited(_reload())`. `unawaited` neznamená potlačení výjimky. Žádný z těchto widgetů nemá vlastní periodický časovač ani zámek všech souběžných čtení.

Sdílená obnova opravuje zejména případ konstantních vložených widgetů: pouhý rebuild rodiče nemusí zavolat jejich `didUpdateWidget`. Přesnou smlouvu koordinátoru popisuje [samostatná reference obnovy](../reference/mobile/obnova-prehledu.md) a [souvislosti ostatních karet](prehled-karty-a-obnova.md); tato kapitola její funkce znovu nepočítá.

## Otázka k pizza dávce

### Načtení a výběr

`PizzaDavkaDotazKarta` je na Přehledu vložená přímo, s vnějším dolním okrajem. Stav nejprve zkusí sdílený testovací `clientOverride`; jinak z registrovaného `ApiClient.dio` vytvoří `PizzaLabelApiClient`. Chybějící registrace vrací null a čtení skončí beze změny.

Klient volá `GET /api/v1/insulin/pizza-dotazy`. Widget předá receive timeout 8 sekund a obalí Future desetisekundovým timeoutem. Poté načte `pizza_dotaz_odbyto_ids` ze SharedPreferences bez `reload`, převede seznam na množinu a odfiltruje odpovídající řetězce serverových ID. Zbylé položky sám neřadí: vezme první nebo null. Serverový helper vybírá nejnovější dávky první a omezuje nejprve kandidáty na 20; mobil neprohledává další stránku jen proto, že všech těchto dvacet místně odložil.

Server kontroluje vlastní nesmazané rychlé neprostřikové neoznačené dávky v posledních šesti hodinách. U vhodného jídla sestaví dávkové akce a ověří existenci první dávky i význam další dávky. Samotný mobil tyto podmínky z času a názvu nedopočítává. Podrobnosti zůstávají v [API inzulinu](../api/insulin.md) a [výkladu druhé dávky](../medicina/druha-davka.md).

DTO převádí čas dávky a jídla přes `toLocal`; `_hhmm` potom pouze vypíše hodiny a minuty. Množství má jedno desetinné místo a widget vždy nahradí tečku čárkou, také při anglickém jazyce. Chybějící název jídla nahradí pomlčkou. Zobrazený čas neobsahuje datum ani označení pásma.

### Ano, Ne a Teď ne

Ano a Ne předají přesnou hodnotu `ano` nebo `ne` do PATCH `/doses/{id}/pizza-label`. Před čekáním se nastaví `_ukladam=true` a zneaktivní všechna tři tlačítka. Úspěšné dokončení požadavku kartu skryje, ukáže potvrzení a znovu načte seznam. Chyba nebo chybějící klient odemkne původní otázku a ukáže chybový text. Touto cestou nevzniká místní fronta nezdařených odpovědí. Timeout sám nedokazuje, že server mezitím necommitnul hodnotu; při nejistotě je autoritou nové čtení detailu. Časový limit této Future omezuje čekání na výsledek; původní Future může dokončit práci později. Tento rozdíl výslovně popisuje [oficiální Dart Future.timeout](https://api.dart.dev/dart-async/Future/timeout.html).

Teď ne žádný PATCH neposílá. Do kopie místního listu připojí ID, uloží posledních 50 **položek** a kartu skryje. Opakovaná ID nededuplikuje; bool výsledku `setStringList` nezkoumá a výjimku spolkne. I po chybě zápisu tedy aktuální kartu schová. Další otázku touto akcí hned nenačítá a nenaplánuje pozdější upozornění. Klíč je společný instalační řetězec, sám nenese ID účtu; z této vlastnosti nelze bez dalšího tvrdit zobrazení cizích serverových dávek.

### Detail v Deníku

`PizzaLabelVolba` je samostatný stav stejného zdrojového souboru. Editor ji nabízí podle **původní** rapid/ne-prime dávky. Null nebo nekladné serverové ID zobrazí vysvětlení o synchronizaci. Kladné ID zahájí GET s timeoutem 8 sekund; teprve jeho úspěch nastaví `_nacteno=true`. Úspěšný label null je řádně načtené Neoznačeno, nikoli chyba.

Tři ChoiceChip vždy předají `ano`, `ne` nebo null; parametr selected ignorují. I klepnutí na již vybraný chip tedy může odeslat tutéž hodnotu znovu. Změna se nejprve optimisticky zvýrazní a s desetisekundovým timeoutem ihned uloží. Při chybě se vrátí staré zvýraznění, což není serverový rollback. Při úspěchu není kontrolní GET ani úspěchový SnackBar. Hlavní Uložit nebo zavření editoru již provedený PATCH nevrací.

Detail nemá obnovovací mixin ani `didUpdateWidget`: při zachování téhož State a změně ID automaticky nepřenačte. Běžný návrat ze sítě také sám chybné první načtení neopakuje; uživatelský postup je detail znovu otevřít.

## Řádek zrušené připomínky

`PripominkaDavkyZrusenaRadek` čte `InsulinDoseReminderService.dnesniZruseni`. Helper přijímá pouze snapshot pro stejný kalendářní den a stejnou hodinu, minutu a typ nynějšího plánu. Chybějící nebo poškozený snapshot vrací null. Tato kontrola znovu neověřuje v databázi dávku ani skutečný stav všech systémových budíků. Vlastní pravidlo, kdy dávka ruší dnešní plán, má [samostatnou techniku](denni-pripominka-stav.md).

Při připojení stav poslouchá také `zmenaZruseni` v hlavním isolate. `_nacti` nejprve zaznamená začátek pokusu, potom získá preference a zkusí `reload`. Chybu tohoto reload ignoruje a může pokračovat s cache. Pokud nové zrušení textově odpovídá původnímu, běžné čtení zbytečný setState přeskočí: `doJson()` zde vrací **String**, porovnání tedy není identita map.

Po lifecycle návratu se žádá `vzdyPrekreslit:true`, aby úspěšné čtení překreslilo i stejný snapshot, například po půlnoci. `didUpdateWidget` je jiná cesta: čte jen při prázdném `_naposledy` nebo absolutním rozdílu **striktně větším než 30 sekund**. Třicet sekund přesně nestačí a nejde o třicetisekundový timer. Konstantní caller může tuto lifecycle metodu zcela obejít.

Build při null či jiném dni vrátí shrink. Jinak předá snapshot a jazyk z `Localizations.maybeLocaleOf` do `textZruseni`: en a sk mají vlastní větev, ostatní případně použijí cs. `AppLocalizations` tento řádek nevyžaduje. Vnější čtecí chyba dřívější snapshot nevymaže. Bez dalšího buildu nebo signálu není zaručeno okamžité zmizení při půlnoci.

## Upozornění na neúplnou dávku a Doplnit

`PenUnknownIobWarning` se používá také na Korekci a v jídelním návrhu. Stav jednou vybere `widget.store ?? PenUnknownDoseStore()` do late final pole. Změna widget.store za běhu jeho identitu automaticky nepřepne; naproti tomu hodiny widget.now se vyhodnocují při každém reload.

Default store načte neúplné záznamy ze secure storage, seřadí je podle času sestupně a vezme jen status `open` s časem **včetně** hranic `nyní−6 hodin` až `nyní+5 minut`. Horní tolerance znamená, že text „v posledních 6 h“ není úplný popis filtru. Jiné stavy, starší položky nebo vzdálenější budoucí časy se neukážou. Vlastní widget už seznam znovu nefiltruje.

Prázdný seznam skryje celé varování. Default metoda `all` převádí i chybu čtení/JSON na `[]`; následný reload tak může dřívější varování skrýt bez samostatné chybové zprávy. Injektovaný store naopak může vyhodit výjimku, kterou `_reload` ani `unawaited` samy nezachytí. Nepřítomnost varování se proto nevydává za doloženou nepřítomnost neúplných dávek.

Doplnit vybere `_open.first`, tedy nejnovější položku defaultního seznamu, a otevře `InsulinEntryPage` s jejím časem, ID a stejným store. Množství ani typ z neúplného záznamu nepředává. Formulář je třeba vyplnit podle známého skutečného podání; pouhé otevření nebo jeho zrušení žádnou dávku nezapisuje.

Cílový formulář po úspěšném místním zápisu samostatně zkusí `markResolved`. To je pozdější krok: jeho chyba nevrací již vloženou dávku. Default store také může chybu zápisu stavu spolknout. Pokud se položka dále nabízí, nejprve je nutné ověřit Deník, aby nevznikl další ruční záznam téže skutečné dávky. [Ruční zápis](rucni-zapis-davky.md) podrobně odlišuje lokální insert, další účinky a serverovou synchronizaci.

Po libovolném návratu z formuláře `_fill` znovu načte seznam; návratový výsledek nevyhodnocuje. Nemá vlastní busy guard proti opakovanému otevření a před zahájením tohoto reload znovu nekontroluje mounted. Teprve `_reload` chrání závěrečný setState. V popředí není vlastní expirační timer: překročení šestihodinové meze se projeví až dalším načtením, nikoli pouhým plynutím hodin.

## Chyby a souběhy v souvislostech

| Cesta | První chyba | Chyba po dřívějším úspěchu |
|---|---|---|
| Seznam pizza otázek | Zůstane úvodní null, nic se neukáže | Starý dotaz může zůstat |
| Čtení štítku v detailu | Volby zůstanou skryté | Samotný catch starý načtený stav nesmaže |
| Snapshot zrušení | Zůstane null | Starý snapshot může zůstat; build samostatně hlídá den |
| Default unknown store | Vrátí [], varování chybí | [] může dřívější varování skrýt |
| Injektovaný unknown store, který vyhodí | Widget nemá vlastní catch | Future může skončit nezachycenou chybou podle volajícího |

Žádný ze tří widgetů nemá token pořadí čtení. Je-li více asynchronních pokusů v letu, pozdější dokončení staršího pokusu může přepsat stav z novějšího. `mounted` pouze brání setState po odstranění widgetu; neověřuje aktuální účet ani pořadí odpovědí. Jde o hranice odvozené z kódu, nikoli nově reprodukovaný závod na telefonu.

## Reference a ověření

- [35 definic otázky a detailové volby](../reference/mobile/pizza-dotaz-a-volba.md).
- [12 definic řádku zrušené připomínky](../reference/mobile/pripominka-zrusena-radek.md).
- [11 definic upozornění na neúplnou dávku](../reference/mobile/pen-neznama-davka-varovani.md).
- [Plán obrazových scénářů](../media/prehled-dotazy-a-varovani.md).

Všech 58 definic má individuální význam, čistý prototyp, zdrojový rozsah a vazby. Zachovává se 55 původních raw identit a přidávají tři skutečně nové hooky; 17 polí a 17 anonymních rolí se nezapočítává znovu jako dalších 34 funkcí. Jediná nová pasivní syntaktická inventura neimportovala aplikaci a skončila bez diagnostik. Zde nebyl spuštěn widget, aplikace, HTTP ani secure storage; ruční očekávání a obrazové scénáře jsou neprovedené. Společný nový test obnovy patří samostatné dokumentační sadě a nebyl zde znovu parsován ani vykonán. [Druhy důkazů](../vyvoj/overeni-dokumentace.md) vysvětlují jejich meze.
