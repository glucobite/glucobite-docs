# Jak server určuje stav zdroje pro telefon

[Technická příručka](README.md) · [Registr připojení](registr-wearables.md) · [API](../api/operace/data_sources.md) · [Reference](../reference/backend/stavy-zdroju-api.md) · [Zdroje pro uživatele](../uzivatel/zdravi-a-zdroje.md)

Router data_sources vytváří aktuální stav každého zdroje pro mobilní rozcestník. Přitom spojuje fakt připojení, uloženou volbu uživatele a poslední dostupnou kotvu dat. Používá osm stavů, které se liší od tří reportových stavů za celé období.

Vlastník: serverová integrace a mobilní rozcestník. Celý router a schémata mají 11 významových karet. Vlastní těla, skutečné registry a čtecí ORM cesty prošly 55 kontrolami v RAM SQLite a FastAPI TestClient. Identita, hodiny, logger a zápisová závislost měly explicitní náhrady; PostgreSQL upsert byl samostatně zkompilován v [ověření registru](registr-wearables.md). Zde je ověřeno pořadí routeru a chybové větve, nikoli skutečná produkční transakce. [Platnost snímku](../zmeny/vydani.md).

## Rozhodovací pořadí

První splněná řádka rozhodne. Novější data automaticky nezmění ruční volbu pause nebo dont_use.

| Pořadí | Podmínka | Stav | Význam a rada |
|---|---|---|---|
| 1 | intent=dont_use | not_used | Uživatel uvedl, že zdroj nepoužívá; bez rady. |
| 2 | intent=pause | paused | Uživatel dočasně vypnul hlídání; bez rady. |
| 3 | connected=False | not_connected | Chybí evidované propojení; bez rady k výpadku. |
| 4 | connected=None | unknown | Server připojení neumí určit; běžný případ HC. |
| 5 | ever=None | unknown | Neumí určit čerstvost, například kvůli chybě kotvy. |
| 6 | ever=False a připojení mladší než 7 dní | pending | Čekání na první data; bez rady k výpadku. |
| 7 | ever=False a nejméně 7 dní od připojení nebo since=None | never_arrived | První data nebyla doložena; dostává radu. |
| 8 | ever=True a stale je pravdivé | stale | Data jsou za hranicí stáří; dostává radu. |
| 9 | Ostatní případ s doloženými daty | ok | Podmínka stale není splněna; bez rady. |

Přesně sedm dní už znamená never_arrived. Záporné stáří připojení se neomezuje, takže budoucí since při absenci dat může stále dát pending. Přímý helper s ever=True a stale=None vrací ok; běžný _freshness_verdict ale pro chybu vrací ever=None, a tím unknown.

U HC není pozitivní detekce ani FreshnessSpec. Ani intent=use z něj sám neudělá connected=True nebo ok. To vysvětluje, proč volba používání a neurčený aktuální stav mohou existovat vedle sebe.

## Čerstvost a časová pole

FreshnessSpec pochází z registru. Stale je pravda až pro **věk větší než** interval_min × stale_factor. Pro Ouru je hranice 2 880 minut, pro Garmin 90 minut. Přesně na hranici jsou data ještě čerstvá. Budoucí kotva má záporný věk a zde není stale.

Kotva None znamená ever=False,stale=False,last_data_at=None. Chybějící specifikace nebo zachycená výjimka kotvy znamená všechny tři hodnoty None. Naivní datum kotvy se bere jako UTC. Typ kotvy data/inserted router zahodí; u Oury tedy může last_data_at při fallbacku znamenat vložení starého spánkového řádku.

| Pole | Význam |
|---|---|
| since | Od kdy je doloženo připojení, například vznik příslušného tokenu. |
| updated_at | Kdy byla naposledy zapsána volba používání zdroje. |
| last_data_at | Kotva posledních dostupných dat; obvykle čas měření, u Oura fallbacku vložení. |

Last_data_at není obecně „kdy telefon právě něco odeslal“. Například opožděný přenos staršího měření může mít starou kotvu i po dnešním doručení. Tyto časy se nemají navzájem nahrazovat.

## Nová data při vypnutém hlídání

Receiving_anyway je doplňková informace. Vyžaduje pause nebo dont_use, existenci updated_at i last_data_at, přesné stale=False a ostré last_data_at>updated_at. Při rovnosti nevznikne. Naivní oba časy se před porovnáním berou jako UTC.

Server čte kotvu i u vypnutého hlídání a může ji číst i při connected=False. To umožní doložit přítomná data navzdory nehlídání. Stav přesto zůstane paused nebo not_used; systém sám neobnoví hlídání ani nepřepíše volbu.

Pokud receiving_anyway není pravda, router nehlídanému zdroji last_data_at skryje jako None. Neznamená to, že v databázi žádná starší data neexistují. Pokud je rozpor doložen, kotva zůstane vidět. Výjimka výpočtu rozporu se zachytí a dá False.

## Rada a jazyk

Hint a hint_key se vracejí společně pouze u stale nebo never_arrived. Hint je česká věta registru; hint_key umožní telefonu použít vlastní lokalizaci. Chybějící nebo neznámý překlad má klientský fallback. Výsledný text telefonu je popsán v [uživatelském návodu](../uzivatel/zdravi-a-zdroje.md).

Pending, unknown, ok, not_connected, not_used a paused tyto rady nedostávají. Receiving_anyway je vlastní informace, která nezpůsobí přidání reconnect rady k pozastavenému zdroji.

## Sestavení a uložení

GET sestaví celý registrovaný seznam. Nejprve čte vlastnictví přes registr a potom přímo plné řádky záměrů, aby měl set_by a updated_at. Druhé čtení _intent_rows už nemá vlastní zachycení chyby ani SAVEPOINT. Tolerantní chování prvního čtení v registru tedy nezaručuje úspěch celého GET.

PUT je částečný zápis poslaných klíčů. Chybějící zdroje zachová, prázdný seznam jen znovu čte. Nejdříve validuje všechny položky, potom sestaví mapu změn. U opakovaného klíče zvítězí poslední položka; zapíše se jednou. Neznámý klíč, intent nebo nepovolený klientský původ odmítne před jakýmkoli zápisem této dávky.

Po postupných upsertech následuje jediný commit, pak log a nový celý přehled. Úspěšný status 200 tak nese současné zdroje, ne pouze poslané klíče. Selhání před commit a selhání po commit mají různý význam: **chyba odpovědi může nastat i po úspěšném uložení**. Izolovaný nosič to doložil jak pro logger, tak pro nové sestavení odpovědi.

Opakované zaslání stejné volby zachovává sémantiku intent, ale upsert znovu aktualizuje updated_at. Tím mění hranici pro receiving_anyway. API nemá klientský idempotency key, číslo verze ani podmíněný zápis; souběžné změny stejného klíče rozhoduje pořadí zápisů.

## Návaznosti a meze

Mobilní DataSourcesApiClient již má vlastní [referenci zdrojů](../reference/README.md) a ochrany cache/souběhu popsané v [prioritách a zdrojích](priority-zdroju.md). Serverový úplný seznam v PUT odpovědi proto není důkaz, že jej mobil ve všech souběžných situacích použije celý.

Odvození pending zde používá ostrou hranici sedmi dnů. [Proaktivní coverage](../medicina/proaktivni-signaly.md) má vlastní klasifikaci podle celých dnů a odlišné podmínky. Reportové stavy used/connected_no_data/not_used se zase vztahují k celému zvolenému období. Při vysvětlování uživateli je potřeba uvést konkrétní obrazovku a ukazatel.

Ověření neodesílalo skutečné volby účtu, nepropojovalo zařízení a neprocházelo fyzickou obrazovku. Schémata a izolované API mají vlastní důkaz; platnost skutečné autentizace a PostgreSQL obnovy při chybě nebyla touto sadou znovu ověřena.
