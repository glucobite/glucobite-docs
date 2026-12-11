# Tok místních DAO jídel a kategorií

[Úplné deklarace schématu jídel a kategorií](jidla-kategorie-schema.md) doplňují tento tok o vlastní tabulkové gettery, jejich defaulty, nullable hodnoty a nevynucená obsahová omezení. Přezkum zdejších DAO a companionů tím není obnoven.

[Technická příručka](README.md) · [Reference DAO](../reference/mobile/jidelni-dao.md) · [Odlišné repository jídelních událostí](jidelni-repozitar.md) · [Synchronizační služba](../reference/mobile/synchronizacni-sluzba.md) · [Datový model jídla](data/jidlo.md)

DAO je rozhraní pro přístup k databázi: tato dvě rozhraní skládají dotazy a změny místního katalogu jídel a kategorií. Položka katalogu slouží jako předloha; konkrétní snědené jídlo je jídelní událost v jiné tabulce a s jiným repository. Odkaz na repository událostí níže proto není popisem MealRepositoryImpl.

`AppDatabase` registruje obě DAO. `MealRepositoryImpl` nad nimi mapuje místní řádky na doménové entity. Jeho metoda seedIfEmpty kontroluje prázdnost kategorií před vnější transakcí a v transakci může vložit připravené kategorie i jídla. Startovní volání této metody je však v injection.dart zakomentované; přítomnost metody nedokládá dnešní automatické naplnění katalogu. DAO sama transakci nezakládají.

Čtecí cesta rozlišuje asynchronní jednorázový výsledek (`get…`) od reaktivního streamu (`watch…`). Predikáty a řazení se vytvoří synchronně z tabulkových metadat. `get` zahájí čtení a vrátí Future; `watch` vytvoří SQL/stream, skutečné načítání řídí Drift při přihlášení odběratele nebo obnově výsledku po invalidaci. Může sdílet snapshot stejného dotazu; nejde o timer DAO ani síťový polling. Aktivní katalog filtruje isActive=true, přímý lookup místního/serverového ID tento filtr nemá. DB/mapovací chyba se nepřekládá na prázdný seznam nebo null.

Mazací cesta má tři odlišné operace: deleteMeal nastaví pouze isActive=false, getDeletedWithServerId vybere neaktivní řádky se serverId IS NOT NULL a hardDeleteMeal řádek fyzicky odstraní. Žádná z nich sama nemění čas ani neposílá HTTP. IS NOT NULL neověřuje platné ID a samo neodmítne 0. Synchronizace následně zkouší serverové DELETE a lokální hard-delete volá pro kódy 200/204/404, včetně 404 výjimky. Obnovovací keepDeleted je jiný explicitní caller hard-delete. Počet lokálních řádků není potvrzení serveru; fotografie a ostatní soubory uklízí vnější vrstva.

Kategorie nemají v tomto DAO vlastní soft-delete filtr. `findByServerId` používá `LIMIT 1`, kdežto `updateByServerId` nemá limit a změní všechny shody. Databázová jedinečnost a případné konflikty proto nelze domýšlet z názvu helperu.

## Companion, null a partial update

V lokálně připnutém Driftu 2.31.0 je nutné číst vlastní implementaci společně s generovaným companionem. `write` používá `toColumns(true)`, avšak tento companion přesto zahrne každé present pole včetně explicitního Value(null). Absent zůstane vynechané. Prázdný patch dokončí 0 bez SQL; nula tedy nemusí znamenat chybějící řádek.

`replace` je odlišný UPDATE podle PK, nikoli upsert. Provádí vkládací validaci povinných polí a vynechané defaultované sloupce doplní SQL defaultem. U jídla tak může být doplněno isActive=true či isFavorite=false. Tento konkrétní companion vynechává absent nullable položky i při toColumns(false); pokud nemají SQL default, neznamená to automatický reset na NULL. Explicitní Value(null) je jiná operace. Obecný komentář knihovny nelze převzít jako opačné chování tohoto generovaného kódu.

DAO samo nenormalizuje název, nedoplňuje nynější čas, nesynchronizuje a neposkytuje undo. Seed transakci vlastní repository, kontrola prázdnosti kategorií přitom probíhá před ní. AppDatabase při čištění účtu maže tabulky přímo a nevolá tyto DAO.deleteAll wrappery.

## Doplňkový kontrakt 26 polí

Tabulka popisuje vstup do DAO. Nejde o nové funkce ani o nové medicínské pravidlo. Povinnost insert/replace se liší od možnosti vynechat pole při partial write. Typové hodnoty a jednotky nejsou doporučením dávky nebo příjmu.

| Tabulka.pole | Typ a NULL | SQL default | Význam |
| --- | --- | --- | --- |
| `meals.id` | `int` | `autoIncrement` | Lokální primární klíč, nikoli serverové ID. Při insertu může být absent nebo explicitní, u replace určuje WHERE a ze SET se odstraňuje. Partial write jej naopak neodstraňuje: present id v companionu může měnit PK nezávisle na ID zachyceném ve WHERE wrapperu. |
| `meals.serverId` | `int?` | `bez defaultu` | Serverová identita. NULL značí nepřiřazeno; 0 není NULL a DAO nekontroluje kladnost. Deklarace zde nemá UNIQUE. |
| `meals.name` | `String` | `bez defaultu` | Název řádku, povinný při insert/replace validaci. DAO neprovádí obsahovou normalizaci nebo kontrolu neprázdnosti. |
| `meals.createdAtLocal` | `DateTime` | `bez defaultu` | Povinně předaný čas při insert/replace, žádný automatický now v DAO. Název Local sám nepřevádí pásmo. |
| `meals.updatedAtLocal` | `DateTime` | `bez defaultu` | Povinný při insert/replace; partial update jej změní jen při present hodnotě. deleteMeal jej sám nepřidá. |
| `meal_categories.id` | `int` | `autoIncrement` | Lokální primární klíč, nikoli serverové ID. Při insertu může být absent nebo explicitní, u replace určuje WHERE a ze SET se odstraňuje. Partial write jej naopak neodstraňuje: present id v companionu může měnit PK nezávisle na ID zachyceném ve WHERE wrapperu. |
| `meal_categories.serverId` | `int?` | `bez defaultu` | Serverová identita. NULL značí nepřiřazeno; 0 není NULL a DAO nekontroluje kladnost. Deklarace zde nemá UNIQUE. |
| `meal_categories.name` | `String` | `bez defaultu` | Název řádku, povinný při insert/replace validaci. DAO neprovádí obsahovou normalizaci nebo kontrolu neprázdnosti. |
| `meal_categories.createdAtLocal` | `DateTime` | `bez defaultu` | Povinně předaný čas při insert/replace, žádný automatický now v DAO. Název Local sám nepřevádí pásmo. |
| `meal_categories.updatedAtLocal` | `DateTime` | `bez defaultu` | Povinný při insert/replace; partial update jej změní jen při present hodnotě. deleteMeal jej sám nepřidá. |
| `meals.categoryId` | `int?` | `bez defaultu` | Místní ID kategorie; nenahrazuje serverové ID. NULL je bez známé vazby. Vlastní deklarace zde nemá references/FK. |
| `meals.defaultPortionUnit` | `String` | `porce` | Jednotka výchozí porce, např. porce/ks/g podle callera. DAO nevaliduje seznam jednotek ani je nepřevádí. |
| `meals.defaultPortionValue` | `double` | `1.0` | Množství v defaultPortionUnit; DAO neprovádí kontrolu klinické nebo nutriční vhodnosti. |
| `meals.carbsGrams` | `double?` | `bez defaultu` | Sacharidy v g na výchozí porci. NULL je neznámo, 0 je jiná známá hodnota; DAO samo nepřepočítává 100 g. |
| `meals.isFavorite` | `bool` | `false` | Lokální oblíbenost. watchFavorites současně požaduje isActive=true; default replace může hodnotu doplnit na false. |
| `meals.isActive` | `bool` | `true` | Aktivní katalogový řádek. false je lokální tombstone, nikoli fyzická absence; absent při replace může dostat SQL default true. |
| `meals.kcal` | `double?` | `bez defaultu` | kcal na výchozí porci podle deklarace. NULL není nula; tento DAO význam není ověření přesnosti jídla nebo dávky. |
| `meals.proteinG` | `double?` | `bez defaultu` | g bílkovin na výchozí porci podle deklarace. NULL není nula; tento DAO význam není ověření přesnosti jídla nebo dávky. |
| `meals.fatG` | `double?` | `bez defaultu` | g tuků na výchozí porci podle deklarace. NULL není nula; tento DAO význam není ověření přesnosti jídla nebo dávky. |
| `meals.fiberG` | `double?` | `bez defaultu` | g vlákniny na výchozí porci podle deklarace. NULL není nula; tento DAO význam není ověření přesnosti jídla nebo dávky. |
| `meals.portionGrams` | `double?` | `bez defaultu` | Hmotnost výchozí porce v gramech, zejména při ks/porce. NULL je neznámá hmotnost, DAO ji nedopočítává. |
| `meals.source` | `String?` | `bez defaultu` | Původ položky. Komentované hodnoty manual/import/barcode/food_db nejsou v DAO vynucené enum omezení; NULL značí starší/neurčený původ. |
| `meal_categories.nameNormalized` | `String` | `bez defaultu` | Povinný normalizovaný název při insert/replace. DAO jej sám neodvozuje z name; partial změna pouze name jej nechá beze změny. |
| `meal_categories.color` | `String` | `#888888` | Text barvy s SQL defaultem; DAO nekontroluje hex formát. |
| `meal_categories.icon` | `String` | `🍽️` | Text ikony s SQL defaultem; žádná kontrola dostupné sady ikon. |
| `meal_categories.sortOrder` | `int` | `0` | Klíč ASC pořadí kategorií. Shodné hodnoty nemají druhé řadicí kritérium; DAO sám nevaliduje rozsah. |

## Ručně odvozené příklady — NOT_EXECUTED

- `watchAll()` bez limitu by zahrnul všechna aktivní jídla a vynechal `isActive=false`.
- `getById(id)` může vrátit i neaktivní řádek, protože nemá filtr aktivity.
- `deleteMeal(id)` s neexistujícím ID by podle návratového kontraktu zápisu vedl k počtu 0; tento případ nebyl spuštěn.
- Tombstone bez `serverId` by nebyl ve `getDeletedWithServerId`; nejde z toho odvodit stav serveru.
- Dvě kategorie se stejným `sortOrder` nemají v DAO druhotné pořadí.
- Partial write s Value(null) nullable pole výslovně maže na NULL; Value.absent je nepošle do SET. Prázdný companion může dokončit 0 i pro existující ID, bez SQL.
- Replace s požadovanými poli a absent isActive jídla doplní default true. Naproti tomu absent serverId bez defaultu tento companion automaticky nenuluje.
- Replace kategorie pouze s id a name neprojde validací chybějícího nameNormalized a obou časů.

Všechny tyto vstupy a výstupy jsou ručně odvozené, nikoli spuštěné; deset konkrétních pracovních příkladů není novým testovým výsledkem.

Mapování katalogových entit zajišťuje MealRepositoryImpl, synchronizaci SyncService. Tato stránka popisuje databázové operace pod nimi; návazné operace mohou mít další kontrolu účtu, síťové přenosy nebo úklid fotografií.

## Deset konkrétních syntetických příkladů

Každý řádek je ručně odvozené očekávání ze zdroje a knihovního kontraktu. **NOT_EXECUTED:** nejde o výsledek spuštěného SQL, aplikace nebo testu.

| Příklad | Syntetický vstup | Očekávání a mez |
| --- | --- | --- |
| 1 | {"watchAll_limit": null, "rows": [{"id": 1, "isActive": true}, {"id": 2, "isActive": false}]} | Při vykonání odpovídajícího dotazu by aktivní seznam obsahoval id 1, ne id 2; bez SQL LIMIT. Zde se nevytvořila DB ani stream subscription. |
| 2 | {"getById": 2, "stored_row_isActive": false} | Neaktivní řádek je přímým lookupem dostupný; filtr aktivity zde není. Není to nová změna nebo otevření skutečné databáze. |
| 3 | {"deleteMeal_id": 999, "matching_rows": 0} | Future by dokončila počet 0; neznamená smazání serverového jídla. Nevykonáno; úspěch transportu a zdraví DB nejsou z očekávání doloženy. |
| 4 | {"tombstones": [{"serverId": null}, {"serverId": 0}]} | IS NOT NULL vyřadí první, ale 0 samo nevyřadí. Neověřuje se platnost serverové identity ani skutečné DELETE. |
| 5 | {"sortOrder_A": 0, "sortOrder_B": 0} | DAO neurčuje sekundární pořadí obou kategorií. Nevymýšlí se konkrétní fyzické pořadí ani česká kolace. |
| 6 | {"partial_companion_carbsGrams": "Value(null)", "other_field": "Value.absent"} | Explicitní nullable hodnota se zapíše jako NULL; absent položka se ze SET vynechá. Typový/schema kontrakt z generated toColumns, nikoli spuštěný Drift test. |
| 7 | {"existing_id": 1, "partial_companion": "všechna pole Value.absent"} | write skončí 0 bez SQL statementu, i když id existuje. Proto počet 0 nelze vysvětlit pouze jako nenalezený řádek. |
| 8 | {"replace_meal_id": 1, "required_fields": "name + oba časy přítomné", "isActive": "Value.absent", "stored_isActive": false} | replace doplní SQL default isActive=true. Tato metoda nemá v omezeném produkčním hledání přímého callera; nevydává se za dosažitelnou UI chybu. |
| 9 | {"replace_meal_id": 1, "required_fields": "přítomné", "serverId": "Value.absent", "stored_serverId": 17} | Companion serverId vynechá a nemá SQL default, takže se nevkládá automatické SET server_id=NULL. Value(null) by byl jiný explicitní zápis. Zdrojová interpretace konkrétního companionu a Drift 2.31.0, ne obecná vlastnost každého Insertable. |
| 10 | {"updateCategory_replace": "companion pouze s id a name"} | Chybějící nameNormalized a oba časy neprojdou vkládací integritní validací replace; partial write je jiné API. Žádná knihovní funkce nebyla volána a žádná výjimka zde skutečně vyvolána. |
