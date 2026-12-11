# Doplnění snapshotu sacharidů u navázané dávky

[Reference](../README.md) · [Přiřazení dávek](../backend/parovani-davek.md) · [Životní cyklus backendu](../backend/zivotni-cyklus.md) · [Vydání](../../zmeny/vydani.md)

**Vlastník oblasti:** vývoj / serverové snapshoty dávek.

Skript `backend/scripts/backfill_meal_carbs_snapshot.py` vybírá navázané dávky bez uloženého snapshotu sacharidů, vyhodnotí vlastní podmínky dostupnosti a časů a v zapisovacím režimu doplní dva atributy dávky. Bez příznaku `--apply` má vlastní režim dry-run. Tento zdrojový popis není doporučením spouštět operaci nad skutečnými daty ani důkazem, že byly historické hodnoty správně zrekonstruovány nebo uloženy.

Popsán je celý současný soubor o 157 řádcích a dvě vlastní funkce k 6. listopadu 2026. Celý zdroj má SHA-256 `6ed9093979a1361fbfb105fb5160195e1109c2a9dc204ac76d06ce133f726a18`. Skutečná databáze, datové soubory, účty, zdravotní hodnoty, prostředí a klíče nebyly otevřeny; skript ani jeho závislosti nebyly importovány nebo spuštěny.

## Vstupy, závislosti a hranice

Vlastní CLI definuje jediný přepínač `--apply` s akcí `store_true`. Bez něj předává `main` hodnotu `False`, s ním `True`. Neobsahuje vlastní parametr uživatele, časového intervalu, omezení počtu řádků nebo velikosti dávky. Zvolený rozsah tedy určuje níže uvedený dotaz, nikoli skrytě předpokládaný jeden účet.

Importovanými rozhraními jsou `AsyncSessionLocal`, `select`, modely `InsulinDose`, `MealEvent`, `Meal` a helper `resolve_meal_carbs`. Jejich implementace nebyly v této práci čteny. [Existující karta helperu](../backend/parovani-davek.md#symbol-843d432afb2ea618) je návazný historicky datovaný popis; nenahrazuje nové čtení jeho současné implementace ani numerické ověření. Typ a přesnost výsledku resolveru proto zde nejsou nově potvrzené.

<a id="symbol-a8fb8ead34440286"></a>
## Vlastní běh: `_run`

**Identita:** `SYMBOL-a8fb8ead34440286`. Současné umístění: `backend/scripts/backfill_meal_carbs_snapshot.py`, řádky 60–145. Historický inventární rozsah 60–145 se zachovává samostatně.

**Vstup a výstup:** `_run(apply)` je asynchronní funkce. `apply` má anotaci `bool`; vlastní větve používají jeho pravdivost, ne další runtime typovou validaci. `main` předává boolean z parseru. Samotné volání vytvoří korutinu, normální dokončení po `await` implicitně vrací `None`. Výsledkem není seznam rekonstruovaných hodnot ani objekt potvrzení; výstupem pro člověka jsou souhrnné výpisy a v režimu apply deklarované databázové účinky.

### Výběr a příprava záznamů

Uvnitř jedné asynchronní relace se deklaruje výběr `InsulinDose` s následujícími podmínkami:

| Atribut | Podmínka v přečteném zdroji |
|---|---|
| `meal_event_id` | Není `None`. |
| `is_deleted` | Porovnání s `False`. |
| `is_prime` | Predikát `is_(False)`. |
| `meal_carbs_snapshot` | Predikát `is_(None)`. |

Dotazový výsledek se celý převezme pomocí `scalars().all()`, bez vlastního stránkování. Z odkazovaných ID se připraví mapa událostí `MealEvent`, poté mapa katalogových položek `Meal`; příslušný dotaz se přeskočí, je-li množina ID prázdná. Tyto načítací dotazy předcházejí vlastním změnám snapshotů ve smyčce. Nejde o vykonaný SQL dotaz nebo ověření schématu, zámků a izolace skutečné DB.

### Přesné pořadí vyhodnocení jedné dávky

| Pořadí | Kontrola a další tok |
|---|---|
| 1 | Nenalezená navázaná událost zvýší `n_no_meal`; záznam se přeskočí. |
| 2 | Zavolá se `resolve_meal_carbs(me, cat)`. Pouze výsledek `None` zvýší `n_not_resolvable` a záznam přeskočí. Nula se nerovná této podmínce chybění; to samo nepotvrzuje medicínskou platnost hodnoty. |
| 3 | Katalogová položka musí existovat a mít obě časová pole `created_at`, `updated_at` jiná než `None` a nejpozději v `d.timestamp`. Nesplnění zvýší `n_cat_edited` a záznam přeskočí. |
| 4 | Událost musí mít `created_at` jiné než `None` a nejpozději v `d.timestamp`. Jinak vzroste `n_late_meal` a záznam se přeskočí. |
| 5 | Událost musí mít `updated_at` jiné než `None` a nejpozději v `d.timestamp`. Jinak vzroste `n_meal_edited` a záznam se přeskočí. |
| 6 | Zvýší se `n_recover` a návratová hodnota resolveru se přidá do `recovered`. Teprve vlastní větev `if apply` provede přiřazení snapshotu. |

Hranice časových podmínek je včetně rovnosti. Zdroj zde neprovádí převod časových zón nebo doplnění chybějícího času. Kompatibilita konkrétních časových typů je závislost; neporovnatelné hodnoty mohou vyvolat výjimku.

Počítadla znamenají **první dosažený důvod přeskočení**. Nejsou nezávislým soupisem všech možných důvodů jednoho záznamu. Označení `n_cat_edited` zahrnuje i chybějící katalog či chybějící časové pole; není samo důkazem skutečné editace. `n_late_meal` zahrnuje i neznámé `created_at`, `n_meal_edited` i neznámé `updated_at`. Popisky programu jsou kratší než tyto skutečné podmínky.

### Rozdíl dry-run a apply

V režimu apply se u přijatého kandidáta přiřadí `meal_carbs_snapshot = float(carbs)` a `meal_carbs_snapshot_at = d.timestamp`. Druhá hodnota je kopie času dávky, nikoli aktuální čas nebo nově ověřený okamžik historického snapshotu. Vlastní přiřazení nemá explicitní zaokrouhlení; chování a případná dřívější přesnost resolveru se tím neověřují.

V dry-run se tato dvě vlastní přiřazení neprovedou. Po souhrnném výstupu normální dry-run větev explicitně zavolá `session.rollback()`. Apply větev na stejném místě jednou zavolá `session.commit()` a až po jeho normálním návratu vypíše zprávu o zápisu. Vlastní smyčka nemá průběžné commity, vlastní retry ani dělení do menších transakcí.

Počet `n_recover` se zvýší před přiřazením a před commitem. Popisek o zapisovatelných nebo zapsaných snapshotech je proto třeba odlišit od počtu skutečně uložených řádků: souhrnný kandidátní počet se vypisuje i v dry-run a není výsledkem ověření uložené DB.

### Souhrnný výstup a chyby

Skript vypisuje režim, počet vybraných dávek, počet kandidátů a jednotlivá počítadla přeskočení. Je-li seznam `recovered` neprázdný, vypíše minimum, medián přes `statistics.median` a maximum s formátem `.0f` a softwarovým popiskem `carbs g`. Jde o formát souhrnného zobrazení bez desetinných míst, nikoli o stejné zaokrouhlení zapisovaného atributu nebo o nový referenční výpočet. Žádná skutečná hodnota nebyla získána či přepočítána.

Vlastní funkce nemá `try/except` ani `finally`. Chyba dotazu, resolveru, porovnání časů, `float`, statistiky, formátování, výpisu, commitu nebo rollbacku se nepřevádí na vlastní stavový výsledek. Při výjimce před koncem nemusí nastat závěrečný explicitní commit či rollback. V apply mohou být už některé objekty v relaci změněné; chování uklizení transakce při odchodu z kontextu je delegované a zde nepřečtené. Nelze z tohoto čtení tvrdit ověřenou atomickou obnovu po selhání nebo úspěšný částečný zápis.

Souhrnné výpisy předcházejí commitu. Výpis závěrečné zprávy naopak následuje až po něm, takže chyba této zprávy není důkazem, že se commit nestal. Dry-run označení nepředstavuje obecný důkaz nulových účinků všech importů, ORM a nepřečtených volaných implementací; výše je přesně vymezené pouze chování vlastních větví.

<a id="symbol-cb2b6a67a81a6a6f"></a>
## Vstup CLI: `main`

**Identita:** `SYMBOL-cb2b6a67a81a6a6f`. Současné umístění: `backend/scripts/backfill_meal_carbs_snapshot.py`, řádky 148–153; stejné historické umístění zůstává inventární údaj.

`main()` nemá formální parametry a při normálním dokončení implicitně vrací `None`. Sestaví `argparse.ArgumentParser`, přidá `--apply` s akcí `store_true`, přečte argumenty a předá boolean do `_run` prostřednictvím `asyncio.run`. Neimplementuje vlastní číselné návratové kódy nebo překlad výjimek na úspěch. Frameworkové ukončení při nápovědě či chybných argumentech je oddělené od normálního dokončení; parser ani nápověda nebyly spuštěny.

<a id="local-pymodule-backend-scripts-backfill-meal-carbs-snapshot-py"></a>
## Modul a životní cyklus

**Existující místní klíč:** `LOCAL:PYMODULE:backend/scripts/backfill_meal_carbs_snapshot.py`, původ `moduly-python.json#/358`. Modulový rozsah je 1–157 a zahrnuje právě dvě vlastní funkce; nevytváří se třetí funkce ani nové kanonické ID.

Na úrovni modulu jsou standardní a databázové importy. Balíček `models` se importuje a jeho položky z `pkgutil.iter_modules` se importují pod názvem `models.<name>`. Potom jsou k dispozici konkrétní modely a resolver a definují se obě vlastní funkce. Registrace/importy se dějí před zpracováním argumentů, tedy i před případnou větví nápovědy či dry-run. Vlastní kód neprovádí rekurzivní procházení balíčků; účinky importovaných modulů nebyly posuzovány.

Podmínka `__main__` na konci souboru volá `main`. Při importním názvu ji vlastní guard neprovede, ale předchozí importy a registrační smyčka nejsou tímto guardem chráněné. Modul ani jeho CLI zde nebyly vykonány.

## Rozsah důkazu a historická epocha

Současný souborový otisk se shoduje s uloženým descriptorem `/files/624` zachyceným 23. října 2026. Současné celé vlastní jednotky byly přesto nově přečteny; shoda descriptoru není samostatný důkaz prvního původního zachycení každé RAW identity, všech importovaných implementací nebo současné aktivní provozní dosažitelnosti skriptu.

Komentáře a úvodní docstring zůstaly neprůhledné; nezbytné softwarové popisky, atributy, flag a formáty byly jednotlivě klasifikovány. Patnáct ručních hraničních situací je `NOT_EXECUTED`, bez nových PASS/FAIL. Nebyl čten skutečný dataset, souborový JSON nebo SQL text, nebyla otevřena DB, prostředí, účet ani klíč. Tento výklad nepotvrzuje klinickou správnost rekonstrukce, bezpečnost skutečného spuštění, nasazení nebo provedený provozní výsledek.
