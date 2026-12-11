# Jídelní repozitář: doménová smlouva a místní vytvoření

[Technická příručka](README.md) · [Reference 17 definic](../reference/mobile/jidelni-repozitar.md) · [Tabulka a DAO](jidelni-udalosti-uloziste.md) · [Výživa a záznamy](vyziva-a-zaznamy.md) · [Návod k jídlu](../uzivatel/jidlo-a-navrh.md)

`MealEventRepository` je rozhraní, kterým může vyšší část aplikace pracovat s událostí příjmu bez přímého používání generovaného databázového řádku. Současná `MealEventRepositoryImpl` používá místní `AppDatabase` a vrací `MealEventEntity`. Nejde o serverového klienta ani společného vlastníka všech operací s jídlem: Deník a jiné služby mají pro některé opravy, mazání nebo specializované zápisy jiné cesty.

Celé tři soubory byly přečtené 24. října 2026. Samostatná reference obsahuje všech 17 definic: deset v implementaci včetně tří callbacků, pět v abstraktní smlouvě a dvě v entitě. Syntaxe i původní ID byly ověřené. Rozsah je zdrojový; nebyl proveden nový běh Driftu, skutečná transakce, síť, přihlášení nebo telefonní průchod. Dřívější RAM záznamníky nenahrazují ověření této skutečné databázové vrstvy.

## Co smlouva zpřístupňuje

| Operace | Odpověď současné implementace |
|---|---|
| `watchRecent(limit: 50)` | Proud nejnovějších viditelných událostí z DAO, převedených na entity. |
| `watchByDateRange(from, to, limit: 100)` | Proud událostí předaného intervalu; čas ani limit se v repozitáři znovu neupravují. |
| `getByLocalUuid(uuid)` | Jednorázová entita nebo null. Identitní lookup zahrnuje i tombstone; chyba DAO není automaticky null. |
| `addMealEvent(...)` | Místní vytvoření záznamu a trvalého záměru odeslání. Nevrací serverové ID ani potvrzení HTTP. |

Rozhraní nemá obecný editor nebo metodu odstranění. Z pouhé dostupnosti této abstrakce tedy nelze odvodit, že oprava v Deníku znovu používá celý postup vytvoření. Obě varianty mají vlastní popsané návaznosti.

Registrace v `injection.dart` přiřazuje rozhraní konkrétní implementaci se sdílenou databází. `QuickAddCubit` jej používá pro zápis jídla; `DashboardBloc` má odběr místních událostí pro přehled. Jejich vlastní validace, předvyplnění a životní cyklus nejsou nahrazené touto smlouvou.

## Jak se vytvoří událost

Volající předá stejné lokální UUID, pod kterým má událost později navazovat na frontu a idempotentní odeslání, dále vlastníka, **místní katalogové** `mealId`, zachycený název, porci, jednotku a čas příjmu. Repozitář nejprve zachytí jedno `now` pro oba místní časy.

Uvnitř jedné deklarované `db.transaction` postupuje takto:

1. Podle místního `mealId` načte katalogový řádek a zavolá `snimekZKatalogu` s konzumovanou porcí a jednotkou.
2. Vloží jídelní událost se všemi předanými údaji a pěti výživovými snapshoty. Příznak smazání a počáteční stav odeslání nechá na defaultech tabulky: `false` a `pending`.
3. Zařadí `meal_event`, stejné UUID a operaci `create` do synchronizační fronty.

To je rozdíl proti samotnému `MealEventDao.insertEvent`, který frontu nevytváří. Tělo zde deklaruje společnou transakční hranici. Skutečný SQL commit a rollback při poruše se tímto zdrojovým přezkumem neprováděly. Pokud Future transakce selže, chyba se předá volajícímu a následný logovací blok se neprovede.

Výživový helper patří samostatné [výživové vrstvě](vyziva-a-zaznamy.md). Chybějící katalogový podklad nebo neslučitelná jednotka nejsou důvodem vydávat neznámé živiny za nuly. Pozdější úprava katalogu nepřepočítává při pouhém čtení historickou entitu.

Samotný repozitář nevaliduje kladnost porce, budoucí čas nebo generaci účtu a nepřiděluje za volajícího nové UUID. Současný `QuickAddCubit` má vlastní kontroly a zdroj uživatelského ID. Popis této nízké hranice není tvrzením, že běžný formulář všechny tyto podmínky ignoruje. Lokální dokončení také není důkazem serverového přijetí, dokončené fotografie nebo fyzického příjmu.

## Provozní signál po uložení

Teprve po dokončení místní transakce se zkusí použít registrovaný `AppEventLogger`. Záznam `meal_logged` obsahuje katalogové ID, porci a jednotku, příznak poznámky a čas příjmu v UTC ISO. Posílá se bez čekání z hlavního zápisu. Není to operace `create` ve zdravotní frontě ani potvrzení, že server jídlo přijal.

Aktuální `AppEventLogger.log` má vlastní zachycení asynchronní chyby zápisu do logu. Nepřítomná registrace logování se přeskočí; synchronní chyba okolního zpřístupnění je v repozitáři rovněž potlačená. Selhání provozního logu proto není v tomto toku důvodem znovu vytvářet již uloženou jídelní událost. Skutečná chyba tohoto logu nebyla vyvolávána.

`has_note` používá `note != null && note.isNotEmpty`, tedy bez ořezu mezer. Poznámka složená jen z mezer proto může být pro provozní signál „přítomná“, zatímco [poznámkovým filtrem Deníku](denik-cubit.md) neprojde. Jde o dva různé významy příznaku, ne o změnu nutričního snapshotu.

## Čtení nepřepočítává historii

`_fromRow` přenáší všech dvacet polí přímo: lokální i serverovou identitu, vlastníka, katalogový odkaz, název/kategorii, porci/jednotku, čas příjmu, poznámku, tombstone, stav odeslání, oba místní časy a pět živin. Neopravuje ID, nepřevádí jednotku, znovu nesanitizuje číslo ani nečte dnešní katalog.

Entita má final pole a const konstruktor. Nemá vlastní databázové operace, serializátor, kopírovací helper nebo hodnotové porovnání. Samostatná instance je snímkem předaných údajů, nikoli živým odkazem na měnící se DB. Oba streamové callbacky proto každý vydaný seznam znovu mapují na nové entity a ponechávají pořadí i počet řádků. Vlastník odběru musí řešit jeho ukončení; repozitář zde nemá zvláštní globální start/stop.
