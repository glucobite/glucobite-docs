# Deník: načtení, zobrazení a opravy událostí

[Technická příručka](README.md) · [Uživatelský postup](../uzivatel/denik.md) · [Reference stránky](../reference/mobile/denik.md) · [Synchronizace](synchronizace.md)

Deník spojuje místně uložené události sedmi druhů. `RecordHistoryCubit` vlastní načítání, období, typové filtry, hledání na serveru a výsledný stav. `RecordHistoryPage` mu předává šest povinných DAO, `SyncService` a `ApiClient`; `MealDao` a `GlucoseReadingDao` se předávají při registraci. V běžné aplikaci je DAO glykémie registrované. Stránka, její vnořený stav a jednotlivé dlaždice se starají o zobrazení a opravy. Rozdílné druhy událostí používají rozdílné ukládací cesty.

Výklad celé stránky vychází z nezměněného kódu ověřeného i po obnovení 22. října 2026. Verze sestavení a hlášení instalace jsou v [evidenci vydání](../zmeny/vydani.md). Izolované zkoušky níže nedokládají nový průchod telefonem ani přijetí údajů serverem.

## Od dat k řádku

```mermaid
flowchart TD
    A[DAO a místní události] --> B[Cubit: období a typové filtry]
    S[Dohledání jídel na serveru] --> B
    B --> C[Stav položek seřazených podle času]
    C --> D[Místní textové hledání]
    D --> E[Počet Nalezeno]
    D --> F[Výřez: skryté prostřiky a dávky pod jídly]
    F --> G[Dlaždice událostí]
    C --> H[Obě pravidla zvýraznění dávek]
    H --> G
    I[Proud záměrů přiřazení dávky] --> G
    J[Místní značky prostřiku a odpovědi dvě dávky] --> G
```

`_RecordHistoryViewState` uchovává doslovný text dotazu, mapu značek prostřiků, množinu odpovědí „dvě dávky“ a dočasné odkrytí prostřiků. Záměry ručního párování sleduje přes proud DAO. Trvalou volbu viditelnosti prostřiků čte sdíleným notifierem; efektivní volba je trvalá **nebo** dočasná. Při změně záložky se dočasná volba vypne a znovu se načtou odpovědi dvojího zápisu. Značky automatického prostřiku se načítají při vytvoření pohledu a po úspěšném uložení ruční změny. Oba asynchronní načítací kroky před změnou UI kontrolují `mounted`; chybu pouze logují a nechají předchozí mapu.

Zobrazení nejprve rozliší načítání, prázdný výsledek a seznam. Vlastní `state.error` zde nemá samostatnou plochu. Chybějící data proudu záměrů se nahrazují prázdnou mapou a chybějící data proudu dávek pod jídlem prázdným seznamem. Text „Žádná přiřazená dávka“ proto sám nerozlišuje skutečnou nepřítomnost, čekání a chybu tohoto proudu. Obnovení tažením deleguje `cubit.loadData`.

## Období a hledání

Čipy předávají Cubitu hodnoty 1, 3, 7, 14 a 30. Vlastní kalendář dovoluje posledních 365 dní až do dneška. `pocatecniRozsahKalendare` převede vstupy na místní kalendářní půlnoci, ořízne předvýběr do mezí a při prázdném průniku vrátí null. Nepřevádí nejprve UTC do místního pásma. Samotná obsluha po návratu z kalendáře nekontroluje, zda její kontext ještě existuje.

Místní hledání převede dotaz i porovnávaný text na malá písmena; neodstraňuje diakritiku ani okolní mezery. Jídlo porovnává podle uloženého názvu události, inzulin podle typu nebo podtypu a léčbu hypo pouze proti slovům `rescue` a `lecba`. Tlak, HbA1c, váha a ruční glykémie při neprázdném hledání touto větví neprojdou. Poznámky se textově neprohledávají. Cubit přitom režim hledání zapíná podle oříznutého textu: samotné mezery mohou aktivovat místní filtr, aniž by rozšířily rozsah načtení.

Počet **Nalezeno** je počet textově vybraných položek před výřezem zobrazení. Nemusí odpovídat počtu hlavních řádků. `vyrezDeniku` deleguje společnému `vyrezVypisu`: samostatnou dávku přesune pod její viditelné jídlo a prostřiky skryje podle nastavení. Pod jídlem se načítají všechny přiřazené dávky bez opakování zdejšího textového filtru či skrytí prostřiků. Pro tuto vazbu se používá serverové ID události; jídlo bez něj vlastní podseznam nemá. Viz [viditelnost prostřiků](prostriky-pera.md).

## Dvě různá zvýraznění

`neoznaceneDvojicePera` vybírá aktivní dávky bez prostřiku a s neprázdným sériovým číslem. Pro každou počítá ostatní záznamy stejného pera, přesného typu a přesného množství ve vzdálenosti nejvýše 90 sekund. Výsledek není tranzitivní shluk: časy 0, 80 a 160 sekund dávají počty 2, 3 a 2. Slovní upozornění „do minuty“ je oproti tomuto oknu nepřesné. Pravidlo samo žádný prostřik neoznačuje.

[Možný dvojí zápis ruční dávky a pera](dvoji-zapis-davky.md) používá jiný modul, 30 minut, toleranci množství a místní výjimky „dvě dávky“. Obě mapy vznikají ze všech dávkových položek aktuálního stavu ještě před textovým hledáním, nikoli z celé neomezené databáze. Pokud se na řádek vztahují obě upozornění, text dvojice téhož pera má přednost. Označení prostřiku vlastní samostatné [pravidlo pera](prostriky-pera.md).

## Místní opravy a jejich pořadí

| Událost | První potvrzený účinek | Další kroky a význam dokončení |
|---|---|---|
| Dávka | `ulozitOpravuDavky` validuje číslo a čas, pak čeká na `updateDoseFields`. | Reconciliace připomínky dávky; obsluha obnoví data, zavře připojený panel a spustí pokus o sync. Ruční značka změny prostřiku běží samostatně. |
| Jídlo | `ulozitUpravuJidla` upraví porci, čas, místní aktualizaci a frontu v transakci DB. | Potom se zkusí upravit připomínka opožděné reakce, obnoví se data a spustí sync. Chyba připomínky nevrací zpět již uložené jídlo. |
| Vazba dávky k jídlu | `ulozitRucniVazbu` předá DAO záměr s místním UUID i případným serverovým ID jídla. | Obsluha spustí sync a obnovu; hláška potvrzuje místní záměr, nikoli serverovou vazbu. Null jídlo je výslovné odpárování. |
| Tlak, HbA1c, váha | Editor čeká na vlastní DAO update, nastaví `pending_update` při serverovém ID, jinak `pending`. | Zavolá obnovení bez čekání a případně zavře panel. Tato obsluha nespouští okamžitý samostatný sync. |
| Léčba hypo | UI předá `updateRescue` a bez čekání zavře panel. | Cubit potom načte řádek, zapíše pending/pending_update, obnoví data a spustí sync. Zavření panelu nedokládá dokončení místního zápisu. |

U známého jídla transakce nahradí předchozí frontové operace **update stejného typu entity a UUID** jednou novou. Ostatní operace tím nemaže. U dosud neodeslaného jídla ponechá `pending` a vrátí jeho odpovídající odmítnutou frontovou položku k odeslání. Helper sám nevaliduje porci ani čas: tuto odpovědnost má obsluha formuláře.

Množství opravy dávky musí být konečné, kladné a nejvýše 100 U. Povoluje čárku i tečku. Čas dávky nesmí být více než dvě minuty **do budoucna**; jídla více než pět minut. Rovnost limitu je povolená. Staré `slow` a `mixed` zůstávají mezi volbami při opravě takového záznamu; neznámý původní typ přejde na `rapid`. Množství dávky se předvyplňuje na jedno desetinné místo: pouhé uložení jiné změny může převzít toto zaokrouhlené číslo. Pole neopravuje podtyp inzulinu.

Obsluhy neposkytují společný zámek opakovaného stisku ani kontrolu generace účtu. Původní DB chyby většinou propouštějí; samostatný chráněný blok připomínky nenahrazuje ochranu prvního zápisu. `recordManualPrimeChange` není atomický s opravou dávky a jeho Future zde nemá vlastní `onError`. [Pizza označení](../uzivatel/pizza-oznaceni.md) v editoru dávky se ukládá samostatně okamžitě, podle původního typu a příznaku prostřiku, i před hlavním uložením editoru.

## Zdravotní editory a jednotky

Tlak zobrazuje systolický/diastolický údaj v mmHg, případně puls v bpm. Save vyžaduje jen parsovatelné celé systolické a diastolické číslo. Nesrovnává jejich vztah ani fyziologické meze. Prázdný i nečitelný puls jsou null. Editor nemá pole změny poznámky, ačkoli dlaždice existující poznámku ukazuje.

HbA1c používá procenta a povoluje číselný rozsah 3–20 včetně. Váha používá kg a rozsah 20–300 včetně. Obě obsluhy nahrazují desetinnou čárku, ale po `double.tryParse` nemají kontrolu konečnosti. `NaN` projde nerovnostmi do volání DAO. Tato větev byla vykonána s RAM DAO; není tím doložené její skutečné uložení v Driftu ani serverové přijetí. Prázdná poznámka se mění na null, poznámka z mezer se uchovává. Barvy a přesné hranice shrnuje [karta pravidel zobrazení](../medicina/denik-zvyrazneni.md).

Kalendář dávky/jídla dovoluje sedm posledních dní, tlaku a léčby hypo 30 dní, HbA1c/váhy období od roku 2000. Tyto editory předávají původní datum bez ořezu do mezí. Starší řádek proto může mít neplatný počáteční výběr. Kontrola `mounted` je mezi výběrem dne a času; po druhém dialogu se před změnou lokálního stavu neopakuje. Controllery vytvořené v těchto metodách nemají vlastní explicitní `dispose`.

## Léčba hypo a ruční glykémie

Legacy editor léčby hypo nabízí pouze neurčenou jednotku, kostky a lžičky. Původní katalogový název mimo tuto nabídku nemá odpovídající položku výběru. Formulář nemá přímou opravu gramů sacharidů. Ve vydaném APK 1.41.0+55 ukládání množství používá `double.tryParse` bez normalizace: `1,5` dává null; záporné a `NaN` se zde nezastaví. V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026), viz [evidence vydání](../zmeny/vydani.md)) editor čte čárku i tečku, prázdné pole uloží jako neuvedené množství a nečitelný, záporný nebo `NaN` text označí chybou u pole se zablokovaným Uložit ([uložení úpravy](../reference/mobile/denik-rescue-a-glykemie.md#ui-history-rescue-save)). Předvyplněné množství je tam v cs/sk s desetinnou čárkou. Cubit předává množství jako `Value(amount)`, tedy i výslovně null; server ale null v opravě nemění, takže vymazané množství se po dalším stažení může vrátit. Návazný přepočet živin a serverové validace mají vlastní [výživový průchod](vyziva-a-zaznamy.md).

Řádek léčby ukazuje uloženou jednotku a množství, nikoli doporučený příjem. Chybějící gramy jsou neznámé; u jiného původu než přesného `declared` je před číslem `~`. [Ruční glykémie](../uzivatel/rucni-glykemie-v-deniku.md) nyní v současném zdrojovém toku nabízí po klepnutí i dlouhém stisku úpravu hodnoty a potvrzené smazání. Viditelná nabídka, místní bool DAO a serverové přijetí jsou odlišné výsledky; přesný tok a software validaci popisuje [editor historie](rucni-glykemie-historie-editor.md). Tímto doplňkem se neobnovuje kontrola legacy léčby hypo ani dostupnost v určitém nainstalovaném APK.

## Mazání, čas a rozsah důkazů

Odstranění dávky vyžaduje sdílené potvrzení; až po true se zapíše místní tombstone a obnoví připomínka. Jídlo má vlastní potvrzení a následný pokus o zrušení jeho připomínky. Tyto akce nemažou katalogový recept ani nepřepisují fyzické podání. Tlak, HbA1c a váha čekají na vlastní DAO `markDeleted`; léčba hypo předá mazání Cubitu bez čekání. Dialogy neobsahují obecnou funkci vrácení odstranění.

`_TimeChip` převádí UTC na místní čas a ukazuje HH:MM a den.měsíc bez roku. `_formatTime` ve výběru jídla čte přímo komponenty bez tohoto převodu. Časový posun dávky pod jídlem je `dávka − jídlo` v celých minutách: méně než −5 je předbolus, −5 až +5 „u jídla“, potom `+N min`. Tento text neurčuje vhodnost skutečného časování.

Celá stránka má 208 samostatně vysvětlených definic v [tematické referenci](../reference/mobile/denik.md). Sada 69 izolovaných kontrol vykonala vybrané původní helpery a čtyři save callbacky s náhradami okolí. Ověřila hranice množství/času, 90sekundové okno, záměry, popisky a parsování zdravotních formulářů. Zobrazení widgetů, kalendáře, navigace, SQL transakce, skutečné notifikace a síťový přenos byly posouzené čtením příslušných cest; tato sada je nevykonala.

[Úplný výklad datového řadiče Deníku](denik-cubit.md) doplňuje 34 jeho definic, přesná pravidla importu a 52 nových izolovaných případů. Rozlišuje zastaralé souběžné načtení, paměť vlastního období a ochranu serverového hledání. Těchto 52 případů není opakováním zdejších 69 kontrol Page.
