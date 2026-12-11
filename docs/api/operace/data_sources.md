# API — stavy a volby wearable zdrojů

[API rozcestník](../README.md) · [Schémata](../schema/README.md) · [Rozhodování stavu](../../technika/stavy-zdroju-api.md) · [Registr](../../technika/registr-wearables.md) · [Reference](../../reference/backend/stavy-zdroju-api.md)

Obě operace pracují s aktuálním přihlášeným uživatelem přes get_current_user. Nemají vstup user_id ani přepnutí cizího účtu. Sdílená autentizace má vlastní ověření; v této sadě identitu nahradil explicitní nosič. Server vrací metadata zdrojů a jejich stavu, nikoli seznam naměřených zdravotních hodnot.

<a id="api-5f27d6219217ad34"></a>
## GET /api/v1/data-sources

ID: API-5f27d6219217ad34. Vrací 200 a [DataSourcesResponse](../schema/DataSourcesResponse.md), obálku sources v pořadí registru Oura, Garmin, HC. Žádné tělo, stránkování nebo query filtr. Volby nedoplňuje a neprovádí commit.

Každá položka [DataSourceOut](../schema/DataSourceOut.md) obsahuje:

| Pole | Typ / význam |
|---|---|
| key, label | Identifikátor a serverový popisek. |
| intent | use/dont_use/pause, nebo null bez uložené volby. |
| set_by | Původ user/wizard/system, nebo null bez řádku. |
| updated_at | Poslední změna uložené volby, nebo null. |
| connected | true/false/null; null znamená, že server fakt neumí určit. |
| state | Jeden ze současných osmi stavů; schéma má obecný řetězec. |
| since | Od kdy je evidováno připojení, nebo null. |
| last_data_at | Dostupná kotva; u nehlídaného zdroje skrytá, není-li doložen receiving_anyway. |
| receiving_anyway | Bool, zda nehlídaný zdroj má čerstvou kotvu novější než změna volby. |
| hint, hint_key | Česká rada a klíč pro lokalizaci; společně pouze u stale/never_arrived, jinak null. |

Watch není samostatné pole odpovědi. Odvozuje se z intent. Since, updated_at a last_data_at mají různý význam a nelze je zaměňovat. [Stavová tabulka](../../technika/stavy-zdroju-api.md) uvádí přesné hranice, priority a chybové větve.

Chyba kotvy se může projevit jako unknown bez selhání operace. Chyba přímého načtení plných záměrů se naopak propaguje a může vést na 500. Proto 200 není záruka dostupnosti všech integrací a500 není vždy chyba jejich připojení.

<a id="api-2bf469a1d1471b20"></a>
## PUT /api/v1/data-sources

ID: API-2bf469a1d1471b20. Povinné JSON tělo [DataSourcesPut](../schema/DataSourcesPut.md). Úspěch 200 vrací stejné celé sources jako GET.

Příklad jedné změny:

    {"sources":[{"key":"garmin","intent":"pause","set_by":"user"}]}

Sources může obsahovat nejvýše 32 položek. Jeho vynechání nebo prázdný seznam je no-op s přečtením aktuální odpovědi. Tělo{} tedy žádné volby nemaže. Sources=null schéma nepovoluje. Extra pole na obálce i položce jsou zakázaná.

[DataSourceIntentIn](../schema/DataSourceIntentIn.md) vyžaduje key délky 1–32 a intent délky 1–16. Set_by je volitelný řetězec délky 1–16 nebo null; chybějící/null se ukládá jako user. Klient smí použít jen user nebo wizard. System smí zapisovat vnitřní služba, tento endpoint jej odmítne. Hodnoty se netrimují ani nepřevádějí na malá písmena.

Validní klíče jsou přesné klíče registru, aktuálně oura,garmin,health_connect. Validní intent je use,dont_use,pause. Handler nejdříve projde celou dávku a při neplatné položce vrátí 422 před zahájením zápisu. Pydantic odmítne porušené typy/délky/extra pole stejným statusem; tvar detailu může být strukturovaný validační seznam, zatímco sémantické chyby handleru mají českou větu.

Duplicitní key není chyba: poslední položka určuje intent i set_by. Ostatní neodeslané klíče zůstanou uložené beze změny. Vlastník se vždy bere z přihlášení.

## Transakce, opakování a nejistá odpověď

Handler volá upsert pro každou plánovanou změnu a potom jeden commit. Až poté loguje a znovu čte celý přehled. Samotná služba set_source_intent necommituje. Jedinečnost user_id/source_key omezuje počet řádků; při konfliktu se aktualizuje záměr, původ a updated_at.

Při opakování stejné volby zůstává záměr stejný, ale updated_at se obnoví. Nejde tedy o byte-identickou odpověď a mění se hranice pro posouzení nově přicházejících dat. Neexistuje parametr očekávané verze, ETag nebo idempotency key.

Selhání loggeru nebo sestavení odpovědi **po commit** může vrátit 500, přestože volba je již uložená. Následný GET umožní aktuální stav zjistit. Opakování PUT znovu posune čas změny. Tato odlišnost je důležitá pro řešení nejistého výsledku v telefonu.

55 izolovaných kontrol doložilo schémata, rozhodovací hranice, vlastníka, částečný zápis, duplicity, prázdnou dávku, validaci před zápisem a selhání před/po commit. Zápisový adaptér byl výslovně syntetický se skutečnou RAM SQLite; skutečný PostgreSQL UPSERT, přihlášení a fyzický telefon nebyly touto sadou vykonány.
