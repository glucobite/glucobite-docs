# Jídelní klient a štítky dávky: hranice požadavků

[Reference 26 jednotek](../reference/mobile/jidlo-klient-a-stitky.md) · [Technická příručka](README.md) · [Importní obrazovka](import-katalogu-obrazovka.md) · [Repository katalogu](detail-jidla-repository-tok.md)

Tři malé moduly oddělují doménové čtení katalogu, síťový import/export a čtení či změnu štítku dávky. Všechny pracují s jídlem, ale nemají společnou transakci nebo jednotný způsob chyb. Tato kapitola vysvětluje jejich skutečné hranice podle zdrojů přečtených 5. listopadu 2026. Neprovádí import, export, HTTP ani zápis dat a nepřezkoumává znovu celé již popsané DAO, serverové algoritmy nebo UI.

## Co je místní rozhraní a co je HTTP klient

`MealRepository` je abstraktní typ se sedmi deklaracemi. V DI je pod ním registrován `MealRepositoryImpl` nad `AppDatabase`; podrobné mapování a pravidla DAO mají [samostatný výklad](detail-jidla-repository-tok.md). Samotná signatura nevykonává query, nezařizuje cache ani nezaručuje atomickou změnu. `Stream` také potřebuje konkrétní implementaci a odběratele.

| Metoda rozhraní | Výsledek a důležitý argument |
| --- | --- |
| `watchMeals({int? limit})` | `Stream<List<MealEntity>>`, vynechaný limit je null |
| `watchByCategory(int categoryId, {int? limit})` | `Stream<List<MealEntity>>`, nullable limit a povinné ID |
| `watchFavorites({int limit = 50})` | `Stream<List<MealEntity>>`, default 50 je odlišný od null |
| `getById(int id)` | `Future<MealEntity?>`, nenalezení může být null |
| `watchCategories()` | `Stream<List<MealCategoryEntity>>` |
| `getCategories()` | `Future<List<MealCategoryEntity>>` |
| `seedIfEmpty()` | `Future<void>`, konkrétní test prázdnosti a zápisy určuje implementace |

Null limit neznamená historický pevný ořez na 100. Výchozích 50 však zůstává součástí smlouvy oblíbených. Deklarace nevalidují kladnost ID/limitu ani neobsahují vlastní catch. Název `seedIfEmpty` sám není globální mutex nebo důkaz počtu vložených jídel; omezený přečtený caller kontroluje kategorie a má vlastní transakční tělo. Tento starší implementační algoritmus se zde nepřejímá znovu. Obvyklé volání `seedIfEmpty()` při startu je v `injection.dart` zakomentované; samotná deklarace proto nedokládá automatické naplnění katalogu.

Síťové klienty naopak callery vytvářejí s konkrétním `Dio`, typicky `ApiClient.dio` z GetIt. Klienti sami nevytvářejí přihlášení nebo baseURL a nepřidávají vlastní request-generation, cancel či retry. To nevylučuje další chování sdíleného transportu; jeho celý přezkum není součástí této kapitoly.

## Mapa vlastních síťových metod

| Metoda | Cesta | Co vrací klient |
| --- | --- | --- |
| `importovat` | `POST /api/v1/meals/import` | `Future<VysledekImportu>` |
| `exportovat` | `GET /api/v1/meals/export` | `Future<String>` s JSON textem |
| `vyzivaDne` | `GET /api/v1/statistics/nutrition/day` | `Future<VyzivaDne>` |
| `dotazy` | `GET /api/v1/insulin/pizza-dotazy` | `Future<List<PizzaDotaz>>` |
| `label` | `GET /api/v1/insulin/doses/{id}/pizza-label` | `Future<String?>` |
| `nastav` | `PATCH /api/v1/insulin/doses/{id}/pizza-label` | `Future<void>` |

Cesty jsou deklarované v telefonu; samy nedokládají dostupnost běžícího serveru. Serverový import má [vlastní reference](../reference/backend/katalog-import.md), štítky mají [uživatelský postup](../uzivatel/pizza-oznaceni.md) a [vlastní UI kontrakt](../reference/mobile/pizza-dotaz-a-volba.md). Jejich dřívější posudek nebo medicínské souvislosti se tímto novým výkladem klientů neobnovují.

## Import: délka, query a výsledek

`importovat` nejprve serializuje předaný `Map<String, Object?>` pomocí `jsonEncode`. Potom změří délku UTF-8 bajtů. Až hodnota striktně přes `1024 * 1024` vyvolá `payload_too_large`; rovnost guardu vyhoví. Nejde o limit počtu znaků nebo položek. Také nepodporovaný obsah mapy může selhat při serializaci. Obě operace jsou před lokálním try, ale uvnitř async metody, takže jejich chyba se projeví v jejím `Future` a není přeložena větví pro `DioException`.

Request posílá JSON text s nastaveným content type. Query obsahuje `dry_run` jako řetězec `true` nebo `false`, `fill_empty` jen při neprázdném seznamu a `source` jen tehdy, když se liší od výchozího `import`. `ListFormat.multi` je v lokálním primárním `Dio` 5.9.2 definováno jako více výskytů parametru, nikoli jeden CSV text. Client však zde neověřuje rozsah indexů nebo whitelist zdroje. `ai` je předávaný štítek původu, nikoli důkaz správnosti navrženého obsahu.

Importní UI nejprve žádá `dryRun=true`, následně může odeslat stejný výběr s false. Wrapper rychlého AI jídla může volat rovnou false se zdrojem ai. Tento klient pouze posílá flag; jeho samotná existence není lokální transakční ochrana ani nezávislé ověření serverového dry-run algoritmu.

Odpověď převede `VysledekImportu.zeServeru`. Vrchní hodnota musí být mapa a její `items` seznam, jinak přijde `ChybaSouboruKatalogu('server_invalid')`. `dryRun` výsledku je true jen při hodnotě rovné `bool` true. Jiný nebo chybějící údaj tedy není automaticky shodný s odeslaným požadavkem.

Z prvků items se nejprve zachovají pouze mapy. Ty se převedou na `Map<String, dynamic>` a předají již existujícímu parseru `VysledekPolozky`. To má dvě odlišné meze: ne-map prvek se může tiše ztratit, zatímco neřetězcové klíče nebo chybný vnitřní cast mohou přerušit celé parsování. Klient negarantuje jeden výsledkový řádek pro každý vstup a nebalí každou chybu do rejected položky. DTO má final referenci na seznam, nikoli hlubokou kopii dodaného seznamu.

## Překlad chyb má omezený rozsah

Import a export chytají pouze `DioException`. Jejich helper vrací:

| Status nebo stav | Kód |
| --- | --- |
| response status chybí | `offline` |
| 413 | `payload_too_large` |
| 429 | `rate_limited` |
| 404 nebo 405 | `server_old` |
| 422 a mapový `String` `error` | předaný řetězec bez zdejšího whitelistu |
| 422 bez takového řetězce | `format_invalid` |
| ostatní status | `server_error`, detail obsahuje status |

Štítek offline neprokazuje skutečnou příčinu: response status může chybět například i u timeoutu. Server_old není obecný důkaz, proč server vrátil 404/405. Ostatní parserové a serializační výjimky se tímto helperem nepřekládají. Denní výživa a pizza klient tuto překladovou větev vůbec nemají.

Chybějící odpověď nebo timeout neprokazují, že na serveru nic nevzniklo. Klient nemá vlastní následné ověřovací čtení nebo retry politiku; UI a server mají své samostatné meze. Neznámý výsledek proto nelze označit za úspěch s prázdným seznamem jen kvůli typu návratu.

## Export a denní výživa

`exportovat` vyžaduje mapu s `format == glucobite-meal-catalog` a vytvoří odsazený JSON text. Tady nekontroluje version nebo obsah items a neukládá soubor. Dočasný soubor a systémové sdílení jsou další kroky [importní obrazovky](import-katalogu-obrazovka.md), nikoli výsledek každého volání klienta. V této dokumentaci nebyl žádný skutečný export vytvořen.

`vyzivaDne` sestaví date pomocí year/month/day předaného `DateTime`, bez vlastního `toLocal`/`toUtc`. Poté předá odpověď do `VyzivaDne.zeServeru`. Interpretaci serverového dne nelze odvodit z automatické konverze, která zde není. Metoda také nemá lokální fallback: ten zajišťuje vyšší `nacistVyzivuDne` a [nutriční vrstva](vyziva-mobilni-jadro.md). Parserová či síťová chyba proto není touto metodou změněna na známé nuly.

## Dotaz a štítek dávky

`PizzaDotaz` má šest povinných parametrů: dvě ID, amount a dva časy mají nenulové typy, `mealName` je přitom `String?`. Povinný nullable argument musí být přítomen, jeho hodnota může být null. Constructor nekontroluje kladnost nebo konečnost částky/ID, pořadí časů ani léčebnou interpretaci.

`fromJson` má částečně obranný kontrakt. Jiná hodnota než mapa, chybné typy obou ID/amount nebo nečitelný čas vedou na null. Časy se před parserem stringifikují a po přijetí převedou do místního času. Amount typu `num` se převede na `double`, bez vlastního finite guardu. Nakonec však proběhne `meal_name as String?`: při jiném typu může parser vyhodit chybu. Komentář „vadná položka se přeskočí“ proto neplatí pro všechny vady.

`dotazy` odešle GET a při items jiného typu než seznam vrátí prázdný list. U seznamu filtruje null výsledky parseru; jeho výjimku ale nechytá. Jedna položka s neřetězcovým meal_name proto může zneplatnit celé volání. Šestihodinové serverové okno a systémové účinky štítků nejsou tímto telefonním parserem kontrolovány.

Volitelný timeout se předává jako `Options.receiveTimeout`. Lokální primární `Dio` rozlišuje příjem dat od celkového trvání požadavku; nejde o celkový deadline. Null u vlastních Options nepřidá přepsání základního receiveTimeout sdíleného `Dio`. UI navíc používá vnější `Future.timeout` (například 10 s nad dotazy s receive timeoutem 8 s). Vypršení takového `Future` samo nedokládá zrušení transportu nebo nulové účinky jiného zapisujícího requestu.

`label` vrací jakýkoli `String` z pizza_label, jinak null. Není to místní whitelist ano/ne. `nastav` odešle libovolný předaný nullable `String` v PATCH; null je explicitní hodnota požadavku vrátit neoznačený stav, nikoli vynechané pole. Obě metody nevalidují kladnost ID a nemají vlastní catch. Po úspěšném PATCH se neprovádí readback. Lokální optimismus, chybový text nebo návrat předchozí volby zajišťují UI callery.

## Konkrétní ruční situace

Všechny následující situace jsou **NOT_EXECUTED**, stejně jako 26 individuálních příkladů v referenci:

- Již zakódovaný text o délce přesně 1 MiB nepřekročí velikostní guard; o bajt více ano. To není obsahová validace katalogu.
- Ne-map prvek v items importní odpovědi může zmizet; mapa s chybným typem klíče může naopak přerušit celé parsování.
- `mealName=null` je konstruktorově přípustné, vynechaný required argument nikoli. Jinak čitelný JSON s meal_name jako číslem může skončit výjimkou.
- Nullable výsledek labelu, prázdný list dotazů a chybový `Future` jsou tři odlišné stavy. Timeout neznamená potvrzené odvolání serverového zápisu.

Tyto meze popisují klientský kontrakt a zdrojové chování. Nevzniká nová dávková matematika, výživový předpoklad ani klinické schválení.
