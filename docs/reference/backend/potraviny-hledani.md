# Reference vyhledávání a cache veřejných potravin

[Reference](../README.md) · [Technický výklad](../../technika/potraviny-server.md) · [HTTP operace](../../api/potraviny-hledani.md)

26 karet:23 symbolů služby před částí metrik a3zbývajícíroutery.143kontrol služby s SQL kompilací a37kontrol routerů přesASGI. Celou službu doplňuje 18karet metrik a router dalších 2karet ops/sken; vlastní symboly nejsou dvojitě počítané.

## Modul `backend/services/food_lookup_service.py`

<a id="symbol-806bb8e957b4dc39"></a>
### `_bezpecna_hlavicka`

**ID:** `SYMBOL-806bb8e957b4dc39` · **Umístění:** `backend/services/food_lookup_service.py:96`

```python
_bezpecna_hlavicka(text: str) -> str | None
```

Připraví text nastavení pro ASCII User-Agent.

**Vstupy, výsledek, účinky a meze:** Prázdný vstup vrátíNone. Běhy CR/LF/tab nahradí jednou mezerou, trim, NFKD a odstranění combining znaků. Pokud zbytek není ASCII, None; jinak text. Nesloučí všechny mezery a neověří syntaxi kontaktu ani všechny řídicí ASCII znaky, například NUL může projít. Bez logu/I/O; používá obálka nastavení.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-770d0380e30ab7a2"></a>
### `_hlavicka_z_nastaveni`

**ID:** `SYMBOL-770d0380e30ab7a2` · **Umístění:** `backend/services/food_lookup_service.py:115`

```python
_hlavicka_z_nastaveni(nazev: str, hodnota: str) -> str | None
```

Spojí normalizaci hlavičky s jedním varováním pro chybný název nastavení.

**Vstupy, výsledek, účinky a meze:** Vstupy název proměnné a hodnota. Vrací výsledek _bezpecna_hlavicka. Při neblank hodnotě, která neprojde, zaznamená název do procesního setu a warning právě jednou pro tento název. Samotnou hodnotu nekopíruje do logu. Oprava nastavení během procesu sama nevymaže historii varování.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-d355dd90cf15909f"></a>
### `user_agent`

**ID:** `SYMBOL-d355dd90cf15909f` · **Umístění:** `backend/services/food_lookup_service.py:131`

```python
user_agent() -> str
```

Vybere úplný User-Agent nebo jej složí z verze a kontaktu.

**Vstupy, výsledek, účinky a meze:** Líně importuje settings. Přijatý OFF_USER_AGENT má přednost. Jinak OFF_CONTACT přes stejnou normalizaci a GlucoBite/BACKEND_VERSION (kontakt). Chybějící/nepřijatý kontakt nahradí contact not configured a jednou varuje. Hodnotu kontaktu si nevymýšlí, neověřuje e-mail a nemá síť. Oba OFF požadavky jej posílají jako hlavičku; USDA cesta ji zde nepřebírá.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-36fbffa348928c98"></a>
### `_parse_serving_g`

**ID:** `SYMBOL-36fbffa348928c98` · **Umístění:** `backend/services/food_lookup_service.py:157`

```python
_parse_serving_g(raw: str | None) -> float | None
```

Vybere první číselný údaj před písmenem g v popisu porce.

**Vstupy, výsledek, účinky a meze:** Vstup string neboNone, false hodnota→None. Regex hledá jednu posloupnost číslic s nejvýše jednou desetinnou tečkou/čárkou a mezerami předg, na lower textu. Vrací float neboNone. Neprovádí převod kg/ml ani násobení balení: 2×20g→20. Záporné znaménko se ignoruje, -30g→30; neplatný řetězec 1.2.3g může najít 2.3. Je to jednoduchá extrakce, nikoli validátor gramáže.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-ef933f7ec0e97090"></a>
### `_off_product_to_dict`

**ID:** `SYMBOL-ef933f7ec0e97090` · **Umístění:** `backend/services/food_lookup_service.py:167`

```python
_off_product_to_dict(product: dict) -> dict
```

Převede externí produkt OFF na interní slovník veřejné potraviny.

**Vstupy, výsledek, účinky a meze:** Z product bere code současně jako barcode/source_id, název product_name nebo anglický nebo?, český název, brands, nutriments na 100g, serving_size a první categories_tags. Zdrojoff; confidenceB jen při truthy completeness>0.7, jinakC. Živiny numericky nevaliduje, nedopočítává ani neodečítá vlákninu. Porce přes parser. Chybné typy mohou vyvolat výjimku; nepřidává id ani serverové příznaky.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-c08afa6c49b5ccfe"></a>
### `_can_search_off`

**ID:** `SYMBOL-c08afa6c49b5ccfe` · **Umístění:** `backend/services/food_lookup_service.py:191`

```python
_can_search_off() -> bool
```

Rezervuje jeden procesní slot pro první textové hledání OFF.

**Vstupy, výsledek, účinky a meze:** Bez vstupu, používá monotonic. Z listu odstraní záznamy s věkem>=60s; při 10položkáchFalse, jinak přidá čas aTrue. Rezervace je před HTTP a nevrací se po chybě. Sdílí seznam s celosvětovým doplňkem, nikoli se skenem. Bez per-user/per-IP databázového sdílení, časovače či čekání.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-dc9ffb19a90dfbe2"></a>
### `_can_fetch_off_product`

**ID:** `SYMBOL-dc9ffb19a90dfbe2` · **Umístění:** `backend/services/food_lookup_service.py:201`

```python
_can_fetch_off_product() -> bool
```

Rezervuje procesní slot pro čtení produktu podle kódu.

**Vstupy, výsledek, účinky a meze:** Stejný mechanismus posledních 60s, ale samostatný list a limit 12. Přesně 60s starý záznam se vyřadí. False vede v lookup na stavlimit bez OFF dotazu. Platný cache nález se vyhodnocuje před touto funkcí. Není měřením aktuální kvóty externího serveru ani koordinací více procesů.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-1d290fcc29322e10"></a>
### `_can_search_off_svet`

**ID:** `SYMBOL-1d290fcc29322e10` · **Umístění:** `backend/services/food_lookup_service.py:213`

```python
_can_search_off_svet() -> bool
```

Povolí druhé textové hledání jen se zachováním rezervy.

**Vstupy, výsledek, účinky a meze:** Čistí společný search list podle 60s. Pokud len+1+4>10, False bez rezervace; jinak append aTrue. Doplňkové hledání smí spotřebovat šestý slot, sedmý již ne. První hledání má nadále vlastní plnou hranici 10. Souběh procesů není sdílen.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-4eb1f38174a22a91"></a>
### `_carbs_include_fiber`

**ID:** `SYMBOL-4eb1f38174a22a91` · **Umístění:** `backend/services/food_lookup_service.py:239`

```python
_carbs_include_fiber(source: str | None) -> bool | None
```

Přiřadí datovému zdroji známý příznak definice sacharidů.

**Vstupy, výsledek, účinky a meze:** Přesné source usda→True, bls_katalog.SOURCE→False, jiné včetněoff/seed/None→None. Bez převodu velikosti písmen či odečtu vlákniny. Jde o implementované značení zdroje, nikoli nové nezávislé měření složení konkrétní potraviny.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-c79b4a8056e7dc37"></a>
### `_needs_refresh`

**ID:** `SYMBOL-c79b4a8056e7dc37` · **Umístění:** `backend/services/food_lookup_service.py:253`

```python
_needs_refresh(food: PublicFood) -> bool
```

Označí uložený řádek, který se má znovu ověřit.

**Vstupy, výsledek, účinky a meze:** Pro jiné zdroje nežoff/usdaFalse. Uoff/usda bez last_fetched_atTrue. Dále uoff s truthybarcode i source_id a jejich rozdílemTrue. Stáří samo funkce neporovnává; starý, ale konzistentní řádek může mítFalse. Uusda rozdíl barcode/source_id netestuje. Používá se ve výstupním příznaku i v cache větvi skenu.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-bd0b8f89edea08ae"></a>
### `_s_priznaky`

**ID:** `SYMBOL-bd0b8f89edea08ae` · **Umístění:** `backend/services/food_lookup_service.py:271`

```python
_s_priznaky(d: dict, *, needs_refresh: bool=False) -> dict
```

Doplní do předaného slovníku příznaky pro mobil.

**Vstupy, výsledek, účinky a meze:** Mění dict in-place a vrací stejný objekt. Carbs_include_fiber podle zdroje, carbs_note je český USDA_CARBS_NOTE jen přiTrue, jinakNone, needs_refresh podle pojmenovaného argumentu defaultFalse. Číselné živiny se nemění. Běžně pracuje s kopií převedených dat, ale vlastnictví kopie určuje volající.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-255e586eb756ccfe"></a>
### `food_to_dict`

**ID:** `SYMBOL-255e586eb756ccfe` · **Umístění:** `backend/services/food_lookup_service.py:280`

```python
food_to_dict(food: PublicFood) -> dict
```

Převede ORM potravinu včetně příznaků důvěry v cache.

**Vstupy, výsledek, účinky a meze:** Zavolá PublicFood.to_dict a _s_priznaky s _needs_refresh(food). Nevytváří DB dotaz. Základ obsahuje identifikaci, původ, porci a výživu, ale ne datum serverového fetch. Výsledek používá sken, místní hledání a detail podleid.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-87da9ef77dc6dcfa"></a>
### `_upsert_food`

**ID:** `SYMBOL-87da9ef77dc6dcfa` · **Umístění:** `backend/services/food_lookup_service.py:287`

```python
_upsert_food(db: AsyncSession, data: dict) -> PublicFood
```

Najde odpovídající veřejný řádek a připraví jeho aktualizaci nebo vložení.

**Vstupy, výsledek, účinky a meze:** Vstupy: DB session a slovník dat. S neprázdným barcode hledá přesný kód, nejvýše jeden řádek. Při nenalezení a neprázdném name/source smí hledat stejný název a zdroj pouze mezi řádky bez barcode a se stejným source_id; chybějící source_id připouští NULL nebo prázdný string. Existující řádek aktualizuje jen nenull hodnotami povolených polí; nula či prázdný string platí, source se nemění. Chybějící barcode může doplnit, last_fetched_at/updated_at posune na UTC now. Nový PublicFood předá db.add s defaulty source=off a confidence=C. Sama neprovádí flush, commit, rollback ani zamykání; chyby se propustí.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-867b41a53e8d0507"></a>
### `lookup_barcode`

**ID:** `SYMBOL-867b41a53e8d0507` · **Umístění:** `backend/services/food_lookup_service.py:356`

```python
lookup_barcode(db: AsyncSession, barcode: str) -> dict | None
```

Poskytne jednodušší návrat skenu bez diagnostického stavu.

**Vstupy, výsledek, účinky a meze:** Zavolá a vyčká lookup_barcode_detail(db, barcode), potom vrátí pouze první část dvojice: potravinu nebo None. Důvod None zahodí a výjimky nezachytává. HTTP router používá podrobnější variantu, protože potřebuje odlišit 404 a dva důvody 503.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-f79704daaed9429d"></a>
### `lookup_barcode_detail`

**ID:** `SYMBOL-f79704daaed9429d` · **Umístění:** `backend/services/food_lookup_service.py:367`

```python
lookup_barcode_detail(db: AsyncSession, barcode: str) -> tuple[dict | None, str]
```

Vyhledá kód v platné serverové cache a případně obnoví produkt z OFF.

**Vstupy, výsledek, účinky a meze:** Ořízne barcode a sestaví hranici UTC now minus 30 dní. Hledá přesný kód a last_fetched_at >= hranice, nejvýše jeden řádek. Cache vrátí jen při _needs_refresh=False. Potom produktový limiter: odmítnutí dává (None, limit). GET world/api/v2/product/{barcode}.json posílá fields a User-Agent, timeout 10 s, bez cc. HTTP 200/404 se posuzuje podle JSON status rovného 1 a neprázdného product_name. Vadný 404 JSON znamená nenalezeno, vadný 200 nebo jiný HTTP kód off_neodpovedel. Výjimky uvnitř fetch mají také off_neodpovedel. Konverze, upsert a commit jsou až mimo tento catch a mohou chybu propustit. Potom food_to_dict a stav off; stará cache se při chybě nevrací jako záloha.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-d045c98023e2cd8c"></a>
### `_klic_potraviny`

**ID:** `SYMBOL-d045c98023e2cd8c` · **Umístění:** `backend/services/food_lookup_service.py:437`

```python
_klic_potraviny(barcode, source, name) -> str
```

Určí klíč deduplikace externích výsledků vůči dosavadním výsledkům.

**Vstupy, výsledek, účinky a meze:** Vstupy barcode, source a name. Neprázdný kód po trimu stringu dává kod:kód; jinak jmeno:zdroj|oříznutý-název-malými-písmeny. Různé kódy zachovají stejně pojmenované výrobky odděleně. Zdroj se uplatní pouze u bezkódového klíče. Nestandardní neprázdný ne-string barcode se interpoluje; ne-string name může selhat. Bez odstraňování diakritiky či I/O.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-339cf7567fb0c942"></a>
### `_off_hledej`

**ID:** `SYMBOL-339cf7567fb0c942` · **Umístění:** `backend/services/food_lookup_service.py:452`

```python
_off_hledej(query: str, page_size: int, *, cz: bool) -> tuple[str, list[dict]]
```

Provede jeden český nebo celosvětový požadavek OFF na text.

**Vstupy, výsledek, účinky a meze:** Vstupy query, page_size a pojmenované cz. GET world/cgi/search.pl má search_terms, search_simple=1, action=process, json=1, fields a lc=cs; page_size omezuje do 1..50. Cz přidá cc=cz, světová varianta cc vynechá. Timeout 10 s, vlastní User-Agent. HTTP jiné než 200 dává chyba a prázdný seznam. HTTP 200 dává ok a list(products or []), i když pole products chybí. Malformovaný JSON a jiné Exception se změní na chyba/[] s varováním. Elementy seznamu dále filtruje _pridej. V této funkci samotné není limiter.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-2f96c9c9a954dc11"></a>
### `_slozit_sql`

**ID:** `SYMBOL-2f96c9c9a954dc11` · **Umístění:** `backend/services/food_lookup_service.py:489`

```python
_slozit_sql(sloupec)
```

Sestaví SQL výraz pro hledání bez vybrané diakritiky.

**Vstupy, výsledek, účinky a meze:** Přijímá SQL sloupec a vrací výraz lower(translate(sloupec, SQL_DIAKRITIKA_Z, SQL_DIAKRITIKA_NA)). Nic v databázi nevykonává. Pevné znakové mapování BLS není rozšíření unaccent ani univerzální Unicode normalizace. Výraz používá místní hledání.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-d0427a367b26832b"></a>
### `_lokalni_hledani`

**ID:** `SYMBOL-d0427a367b26832b` · **Umístění:** `backend/services/food_lookup_service.py:498`

```python
_lokalni_hledani(query: str, local_limit: int)
```

Vytvoří SQL dotaz do veřejného katalogu s pořadím relevance.

**Vstupy, výsledek, účinky a meze:** Vstupy query a local_limit. Dotaz kombinuje OR původních ILIKE name/name_cs/brand, normalizovaných LIKE obou názvů, při více slovech všech slov délky alespoň 2 v coalesce(name_cs,name) a případných BLS source_id ze synonym. Řadí přesnou shodu, prefix, začátek slova, synonymum a ostatní; potom confidence vzestupně, délku zobrazovaného názvu a name. LIMIT předává beze změny. Wildcards % a _ neescapuje; nemá časový ani needs_refresh filtr. SQL bylo zkompilováno, jeho kolace a skutečný výsledek na PostgreSQL se tím neověřily.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-d868887fa9ff544f"></a>
### `search_foods`

**ID:** `SYMBOL-d868887fa9ff544f` · **Umístění:** `backend/services/food_lookup_service.py:550`

```python
search_foods(db: AsyncSession, query: str, limit: int=20) -> dict
```

Vrátí textové výsledky bez diagnostiky externí odpovědi.

**Vstupy, výsledek, účinky a meze:** Zavolá search_foods_detail(db, query, limit=limit) a vrátí pouze výsledný dict. Default limit je 20. USDA doplněk provádí až HTTP router, nikoli tato obálka. Výjimky se zde samostatně nezachytávají.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-db6023c73e40f0fe"></a>
### `search_foods_detail`

**ID:** `SYMBOL-db6023c73e40f0fe` · **Umístění:** `backend/services/food_lookup_service.py:559`

```python
search_foods_detail(db: AsyncSession, query: str, limit: int=20) -> tuple[dict, str]
```

Spojí místní katalog s českým a podmíněně světovým OFF hledáním.

**Vstupy, výsledek, účinky a meze:** Ořízne dotaz; méně než 2 znaky vrací prázdno/nevolano bez DB. Místní limit je min(limit,15); všechny místní řádky přidá do seznamu a jejich klíče do seen, místní duplicity nevyřazuje. Pokud zbývá místo, rezervuje první search slot a hledá v českém OFF. Úspěšná i prázdná odpověď znamená odpovedel, chyba znamená chyba, odmítnutý slot limit. _pridej doplní produkty. Světové hledání smí následovat jen po českém ok, při zbývajícím místě, počtu výsledků menším než min(5,limit) a dostupné rezervě; žádá zbyva+len(produkty_cz). Commit je uvnitř catch: chyba přidávání nebo commitu se jen loguje a může zůstat částečná odpověď. Vrací results[:limit], total však počítá před oříznutím.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-77603110d41b83c8"></a>
### `search_foods_detail._pridej`

**ID:** `SYMBOL-77603110d41b83c8` · **Umístění:** `backend/services/food_lookup_service.py:592`

```python
_pridej(produkty: list[dict]) -> int
```

Přidá dosud neznámé použitelné externí produkty v pořadí zdroje.

**Vstupy, výsledek, účinky a meze:** Uzávěr pracuje s DB, results a seen_keys. Vynechá nedict položku a neprázdný product_name vyžaduje před konverzí. Po převodu OFF dat vytvoří klíč a přeskočí známý produkt. Vyčká _upsert_food; do odpovědi přidá kopii dat s příznaky, nikoli serializaci uloženého ORM řádku, takže obvykle bez id. Přidá klíč a zvýší počet nových položek. Smyčka nemá vlastní limit. Chyba pozdější položky ponechá předchozí nasbíraný stav.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-f2e93dee7d5b51bc"></a>
### `lookup_usda`

**ID:** `SYMBOL-f2e93dee7d5b51bc` · **Umístění:** `backend/services/food_lookup_service.py:647`

```python
lookup_usda(db: AsyncSession, query: str, limit: int=5) -> list[dict]
```

Doplní výsledky textového hledání z USDA, pokud je nakonfigurován klíč.

**Vstupy, výsledek, účinky a meze:** Čte USDA_API_KEY; bez neprázdného klíče vrátí [] bez sítě. GET fdc/v1/foods/search používá query, pageSize jako text limitu, api_key, dataType Foundation,SR Legacy a timeout 10 s. Ne-200 dává []. Pro každé food vytvoří mapu nutrientName→value; pozdější stejné jméno přepíše předchozí bez kontroly jednotek. Bere description nebo ?, source=usda, source_id=str(fdcId), confidence=A, živiny a kategorii. Každou položku upsertuje a přidá příznaky bez odečtu vlákniny; commit je na konci. Jakákoli Exception v celé cestě znamená varování a prázdný doplněk; již přidané objekty mohou zůstat v session, vlastní rollback není. Bez vlastního limiteru.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

## Modul `backend/routers/foods.py`

<a id="symbol-d190b935240064c6"></a>
### `search_food`

**ID:** `SYMBOL-d190b935240064c6` · **Umístění:** `backend/routers/foods.py:90`

```python
search_food(q: str=Query(..., min_length=2, max_length=100, description='Search query'), limit: int=Query(default=20, ge=1, le=50), db: AsyncSession=Depends(get_db)) -> dict
```

Poskytne veřejné textové hledání a při málo výsledcích přidá USDA.

**Vstupy, výsledek, účinky a meze:** GET /search: q má délku 2..100, limit rozsah 1..50 a default 20; DB dependency bez uživatelské autorizace. Zavolá search_foods_detail. Pokud result.total < 3, požádá USDA o limit 5 bez ohledu na původní limit. Seen tvoří lower(name) pouze počátečních výsledků a během přidávání je nedoplňuje; duplicitní jména uvnitř USDA doplňku proto mohou projít. Za každé přidání zvýší total a source usda připojí i při úplném odfiltrování doplňku. Zaznamenej_hledani dostává finální len(results), nikoli total. Potom při off_stav=chyba přidá source_unavailable=true a reason=off_unavailable; HTTP zůstává 200 a dílčí výsledky zůstávají. Při limit přidá stejný source_unavailable=true s odlišným reason=off_rate_limited; při odpovedel/nevolano je nepřidá. Světová chyba po úspěšném českém hledání nechává odpovedel. Další oříznutí ani vlastní zachycení chyby není.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-fa57b84480e73a60"></a>
### `get_food_by_id`

**ID:** `SYMBOL-fa57b84480e73a60` · **Umístění:** `backend/routers/foods.py:172`

```python
get_food_by_id(food_id: int, db: AsyncSession=Depends(get_db)) -> dict
```

Vrátí uloženou veřejnou potravinu podle číselného ID.

**Vstupy, výsledek, účinky a meze:** GET /{food_id}: integer bez kladné meze, DB dependency. SELECT podle PublicFood.id a scalar. Bez řádku vrací 404 s důvodem Potravina nenalezena.; jinak food_to_dict včetně příznaků. Neprovádí OFF/USDA obnovu, nepoužívá TTL filtr a nepočítá metriku skenu nebo hledání. Vadný typ path vrací 422 před DB; negativní integer je platný dotaz, obvykle bez nálezu.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).

<a id="symbol-dd1fcee6b7708a27"></a>
### `seed_food_data`

**ID:** `SYMBOL-dd1fcee6b7708a27` · **Umístění:** `backend/routers/foods.py:186`

```python
seed_food_data(db: AsyncSession=Depends(get_db), current_user=Depends(require_admin)) -> dict
```

Předá správci import základního veřejného katalogu.

**Vstupy, výsledek, účinky a meze:** POST /seed nemá vlastní JSON tělo; vyžaduje DB session a Depends(require_admin). Líně importuje scripts.seed_food_data.run_seed, vyčká jej se stejnou DB a vrátí statistiku. Router nemá vlastní deduplikaci, commit, rollback nebo zachycení chyby; účinky a opakovatelnost určuje importer. Komentář o idempotenci není samostatný důkaz všech jeho zápisů. Ověření používá umělý importer a výsledky autorizační závislosti; skutečný import neproběhl.

**Souvislosti:** [Datové zdroje, pořadí a zápis](../../technika/potraviny-server.md), [API](../../api/potraviny-hledani.md), [metrika](../../provoz/potraviny-nenalezeno.md) a [mobilní kontrakt](../../technika/potraviny-mobilni-kontrakt.md).


**Platnost dotčených modulů:** kompletní změněné zdroje byly porovnány 22. října 2026. Starší nezměněné větve mají zachovaný rozsah a důkazy; [nové cílené výsledky](../../vyvoj/overeni-dokumentace.md#overeni-hledani-omezovac) se nepovažují za celý Flutter ani úplný projektový test.
