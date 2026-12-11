# API skenování veřejné potraviny

[API](README.md) · [Mobilní skener](../technika/skener-potravin.md) · [Provozní měření](../provoz/potraviny-nenalezeno.md) · [Reference handleru](../reference/backend/potraviny-sken.md)

**GET /api/v1/foods/barcode/{barcode}**, identita API-d0b14e36b350e8d0. Vlastník backend / veřejné potraviny. Vrací potravinu podle kódu nebo rozlišený neúspěch. Kontrakt níže odpovídá pracovní změně **U7-1b** nad zdrojem backendu 1.39.0; poslední doložené nasazení určuje [matice verzí](../zmeny/vydani.md).

## Vstup a přístup

Barcode je povinný string v cestě. Router sám nevaliduje délku, kontrolní číslici nebo registraci kódu a neprovádí trim. Kód předá službě lookup_barcode_detail s databázovou session; služba následně provádí vlastní oříznutí a hledání.

Handler nemá uživatelský Bearer ani admin dependency. Pracuje s veřejným katalogem. Toto konstatování se týká vlastní trasy; případná síťová ochrana a společný middleware jsou oddělené vrstvy.

Požadavek nemá vlastní JSON tělo, parametr porce ani identitu jídelního záznamu. Nález neznamená, že bylo něco snědeno nebo zapsáno do deníku.

## Výsledky a přesné pořadí

| Výsledek lookup | Odpověď | Záznam metriky |
|---|---|---|
| Stav limit | 503 off_rate_limited | Přeskočí se úplně |
| Nenull potravina, jiný stav | 200 s modelem potraviny | Proběhne před odpovědí |
| Null a stav off_neodpovedel | 503 off_unavailable | Proběhne před chybovou odpovědí |
| Null a jiný stav než limit/off_neodpovedel | 404 s textovým důvodem nenalezení | Proběhne před chybovou odpovědí |
| Lookup vyhodí neošetřenou výjimku | Chyba přejde do nadřazené vrstvy | Ještě neproběhne |

Stav limit má přednost i před hypotetickým nenull výsledkem. U off_neodpovedel je 503 podmíněna výsledkem null; nekonzistentní nenull výsledek by router vrátil 200. Běžnou konzistenci dvojice zajišťuje služba, nikoli router.

**Off_rate_limited** znamená, že vlastní procesní limiter nedovolil další externí dotaz na produkt. Nejde o externí odpověď OFF. **Off_unavailable** znamená, že služba nezískala použitelnou odpověď externí databáze a nemá použitelný nález pro tuto cestu. Zahrnuje například externí 429/503 a timeout, které služba označí off_neodpovedel.

**404** znamená, že cesta neposkytla použitelnou potravinu a nejde o uvedené dvě 503. Ani tato odpověď nepotvrzuje registraci či fyzickou neexistenci výrobku: služba například odmítá produkt bez požadovaného názvu. Stáří cache, kontrola slitých řádků a přesné externí větve patří do implementace lookup služby.

## Tělo chyb a opakování

Původní společný HTTPException handler rozbaluje detail dict s textovým error do kořene odpovědi. Obě 503 proto mají tvar:

~~~json
{
  "error": "off_unavailable",
  "message": "Databáze výrobků je teď přetížená. Zkuste to prosím za minutu, nebo zadejte hodnoty ručně.",
  "retry_after_s": 60,
  "status_code": 503
}
~~~

U vlastního limitu je error místo toho off_rate_limited. Message a retry_after_s zůstávají stejné. Hlavička Retry-After zde nevzniká; informace je v JSON těle. Handler hlavičky z HTTPException nepřenáší.

404 pro běžné nenalezení používá současný text bez diakritiky:

~~~json
{
  "error": "Produkt s timto carovym kodem nenalezen.",
  "status_code": 404
}
~~~

Router nečeká minutu, neprovádí retry ani nevytváří frontu. Retry_after_s je pevná hodnota 60, nikoli výpočet času do nejbližšího uvolněného místa. Další požadavek může znovu zasáhnout limiter nebo externí službu.

Přítomnost pouze 200/422 v automaticky generovaném OpenAPI nevyčerpává skutečné odpovědi. Dekorátor této operace samostatné 404/503 schéma nedeklaruje; výše uvedené větve jsou doložené vykonaným tělem.

## Nález a vztah k telefonu

200 vrací model veřejné potraviny s identifikací, názvy, zdrojem, důvěrou, porcí, výživou na 100g a příznaky. Přesné mobilní převody i nullable hodnoty vysvětluje [datový kontrakt](../technika/potraviny-mobilni-kontrakt.md). Nejde o garantované zjištění skutečného složení aktuálního balení.

Mobilní lookupBarcode mění pouze 404 na null. Dvě známé 503 propustí jako DioException; jePretizeniDatabazeVyrobku je rozpozná a helper nabídne místní zálohu s datem. Bez zálohy skener ukáže stejnou větu o přetížení. Jiná 503, například obecná odpověď proxy, není automaticky známou chybou databáze a vede do běžné větve nedostupnosti spojení.

Oba 503 kódy mají stejnou lidskou větu, ale rozdílné provozní počítání. Vlastní limiter se z nenalezených skenů vynechá. Externí nedostupnost se dál započítá s příznakem neodpovězeného OFF. Zpráva v telefonu tedy není spolehlivým podkladem pro odvození konkrétního serverového čítače.

## Ověření a platnost

[32 kontrol](../vyvoj/overeni-dokumentace.md#overeni-u7-1b-sken) vykonalo původní router, jeho dekorátor a původní společný HTTPException handler přes skutečné FastAPI v lokálním ASGI transportu. Ověřeny jsou statusy, kořenové tělo chyby, retry_after_s, absence Retry-After, předání kódu i pořadí záznamu metrik.

Lookup i záznam metrik byly při tomto běhu řízené paměťové funkce. Neproběhl dotaz OFF, čtení DB ani celá produkční middleware sestava. Samotné metriky mají oddělených 112 kontrol; mobilní aktuální průchod 96 kontrol. Tyto běhy se nezaměňují za jedno end-to-end ověření skutečného telefonu a nasazeného serveru.

[Původ a rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-u7-1b-sken) a [Rozsah kontroly API kontraktu](../vyvoj/overeni-dokumentace.md#overeni-u7-1b-sken) umožňují rozlišit zdrojový důkaz od provozní dostupnosti.
