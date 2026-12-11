# API provozního přehledu nenalezených potravin

[API](README.md) · [Význam metriky](../provoz/potraviny-nenalezeno.md) · [Reference](../reference/backend/potraviny-nenalezeno.md) · [Operace foods](operace/foods.md)

**GET /api/v1/foods/ops/not-found**, identita API-f163c5b5db3c16ad. Vlastník backend/provoz. Vrací agregát kódů a textů, které nedaly výsledek; neprovádí nové hledání v OFF/USDA a nečte tabulku jídel ani účty. Ověřená implementace je ze 15.10.2026; změny U7 a nasazení rozlišuje [evidence vydání](../zmeny/vydani.md).

## Vstup a oprávnění

| Parametr | Umístění | Podmínka |
|---|---|---|
| top | Query | Integer1..500, výchozí 50; počet položek pro každý ze dvou seznamů |
| X-API-Key | Hlavička | Musí být neprázdný a odpovídat nakonfigurovanému STATUS_API_KEY |
| Tělo | — | Operace žádné tělo nevyžaduje |

Když serverový klíč není nakonfigurovaný, operace přístup odmítá. Hlavička je ve schématu formálně nullable/nepovinná, ale handler její nepřítomnost mění na 401. Porovnává UTF-8 bytes pomocí secrets.compare_digest; neASCII neplatná hlavička nevyvolá dřívější typovou chybu porovnání stringů.

Tato cesta nepoužívá běžný uživatelský Bearer ani dependency správce. Platný přístup do mobilu proto není automaticky oprávněním k této operaci. Nová cesta administrace dohledu /foods/not-found má vlastní prefix a jinou ochranu service key + admin; nelze zaměňovat její klíč s tímto.

## Výsledek200

Odpověď je přímo objekt přehledu. Nemá obálku source_state/freshness/as_of. Handler sám nepřidává Cache-Control:no-store; případné globální middleware a proxy nejsou potvrzené tímto izolovaným kontraktem.

~~~json
{
  "od": "2026-10-15",
  "celkem": {"sken": 3, "hledani": 2},
  "nenalezeno_unikatnich": {"sken": 1, "hledani": 1},
  "nenalezeno_vyskytu": {"sken": 2, "hledani": 1},
  "sken": [{
    "ean": "00000000",
    "pocet": 2,
    "off_neodpovedel": 1,
    "prvni": "2026-10-15",
    "posledni": "2026-10-15",
    "pocet_off_odpovedel": 1
  }],
  "hledani": [{
    "dotaz": "syntetický výrobek",
    "pocet": 1,
    "off_neodpovedel": 0,
    "prvni": "2026-10-15",
    "posledni": "2026-10-15",
    "pocet_off_odpovedel": 1
  }],
  "strop_polozek": 2000,
  "poznamka": "Textová vysvětlivka metriky."
}
~~~

Jde o syntetickou ukázku tvaru, nikoli převzatá provozní data; poznámka je zkrácená. Kód samých nul demonstruje strukturální validaci, ne skutečný registrovaný výrobek.

Souhrnné počty zahrnují celý uchovaný stav. Top omezuje pouze seznamy. Data jsou seřazena podle četnosti, posledního dne a klíče; pokud nic není uchováno, seznamy jsou prázdné a počty nula. Podrobné rozdíly mezi celkem, uchovanými výskyty a odpovědí OFF popisuje [provozní výklad](../provoz/potraviny-nenalezeno.md).

## Chyby a opakování

| Výsledek | Příčina a význam |
|---|---|
| 200 | Souhrn byl sestaven; nemusí dokazovat úplnost diskového sběru |
| 401, důvod invalid_api_key | Nenastavený stavový klíč, chybějící/prázdná nebo neodpovídající hlavička |
| 422 | Neplatný top, například 0,501 či nečíselný text |
| Neošetřená výjimka | Může uniknout z přehledu; výsledné globální zpracování je samostatná vrstva |

Přesný vnější tvar 401 v nasazené aplikaci může ovlivnit společný HTTP handler. Izolované ověření použilo skutečný router a výchozí FastAPI; nevydává jeho detail obálku za zaručený formát celého backendu.

Čtení přehledu samo nezvyšuje počet skenů/hledání a nevyvolává diskový zápis. První čtení však může načíst a uložit do paměti soubor. Další odpovědi mohou odrážet přibývající požadavky. Není zde transakční snímek více procesů ani automatická obnova po chybě načtení.

Zachycená chyba JSON uvnitř služby může přesto vést na 200 s prázdným či částečným stavem. Při posuzování dostupnosti rozlišujte „endpoint odpověděl“ a „metrika je kompletní“.

## Ověření

Původní handler s dekorátorem, Header a Query běžel přes FastAPI v místním ASGI transportu bez sítě. Ověření zahrnuje chybějící/chybný/platný klíč, nenastavenou konfiguraci, neASCII neplatnou hlavičku, hranice top a propagaci výjimky přehledu. Je součástí 112 kontrol agregace.

[Rozsah kontroly API kontraktu](../vyvoj/overeni-dokumentace.md#overeni-potraviny-nenalezeno) a [výsledky](../vyvoj/overeni-dokumentace.md#overeni-potraviny-nenalezeno) mají zaznamenaný původ. Nebyly použity skutečné klíče ani provozní soubory. Kontrakt neprokazuje ochranu celé běžící sestavy či nasazení U7.
