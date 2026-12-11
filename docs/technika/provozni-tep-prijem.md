# Příjem provozního tepu telefonu

Vlastník oblasti: backend a provozní kontrakty. Stav: úplný zdrojový přezkum s nezávislou kontrolou,včetně všech 7 individuálních významů;celé vlastní moduly a všechny významy byly při kontrole přečteny. Bez nového runtime/SQL nebo nasazovacího důkazu.

`POST /api/v1/monitor-heartbeat` přijímá snapshot jedné instalace pro autentizovaného uživatele. Route předá ID z autentizace a payload do service; po jejím commitu a refresh vrátí HTTP 200 s `received_at` a `next_after_seconds`. Tento ACK dokládá příjmovou cestu. Není potvrzením spuštěného alarmu, doručeného upozornění ani skutečně uděleného oprávnění OS.

## Payload a význam neznámých údajů

`MonitorHeartbeatIn` povoluje 32 pojmenovaných polí a zakazuje další klíče. Povinný je jen `device_id`: 4 až 64 znaků z `A-Za-z0-9_.-`. Zbývajících 31 polí má výchozí `None`. Jde o časy klienta, verzi aplikace a OS, stav monitoringu a cyklů, zdroj posledního měření/přenosu, kódy a počty chyb, watchdog, oprávnění a přepínače alarmů. Přesný seznam je v [referenci](../reference/backend/provozni-tep-prijem.md).

Deset datetime polí musí mít `tzinfo` a helper je převede na UTC. Nekontroluje stáří, budoucnost ani vzájemné pořadí těchto časů. `os_name` se ořízne a převede na malá písmena; `android` a `ios` zůstanou, ostatní vstupy včetně prázdného textu se změní na `other`. SDK je 0..999, dva čítače 0..9999, technické kódy nejvýše 48 znaků. Ostatní krátké texty nejsou obsahově filtrované enumy. Absence float a `extra="forbid"` vymezují tvar kontraktu, neprokazují obsah všech povolených hodnot nebo pravdivost hlášení.

Mobil `buildPayload` hodnoty null vynechává. Server je doplní jako `None` a service přepíše všech 31 allowlist polí, i těch vynechaných. Nejde o patch. Neznámé oprávnění může přepsat staré True na NULL; NULL nesmí být vyloženo jako False. Background caller čte některá oprávnění z cache hlavního isolátu, zde je sám neověřuje.

## Uložení, pořadí a chyby

`record_heartbeat` vyhledá řádek podle `user_id` a `device_id`, případně vytvoří nový. Zapíše serverový `received_at`, všechna mapped pole a provede commit, refresh a návrat. Argument `now` lze předat explicitně, ale service sama jeho timezone nebo budoucnost neověří. U HTTP calleru se používá aktuální UTC serveru.

`sent_at` neřídí pořadí zápisu. Pozdní starý snapshot může přepsat novější obsah a získat nové `received_at`. Kód neobsahuje revizi, generační kontrolu nebo zámek. SELECT/add není atomický SQL upsert; dva první souběžné requesty na stejný pár mohou narazit na unique constraint bez vlastního retry/rollback. Úspěšný commit navíc předchází refresh i sestavení ACK: chyba těchto kroků neprokazuje, že se nic neuložilo.

Model a migrace deklarují unikátní pár uživatel/instalace. Neukládá se historie snapshotů téhož páru, nové device ID však vytváří další řádky a uživatel může mít více instalací. Klientské ID vzniká z lokálního času a identity objektu preferencí a přetrvává v preferencích; není to ověřená identita fyzického telefonu. Model je již samostatně zdokumentovaný a jeho stará karta se zachovává.

## Serverový interval a aktuální mobilní caller

Route vrací `int(getattr(settings, "patient_ops_heartbeat_interval_sec", 1800))`. Nemá vlastní kladné meze, clamp ani limiter requestů. Skutečná konfigurace se při tomto přezkumu nečetla. Ani `MonitorHeartbeatAck` nemá vlastní kladný/aware validator.

Mobil při dalším pokusu clampuje uložený interval na 300..86400 sekund. Běžný stabilní stav čeká celý interval, změna otisku smí projít po 300 sekundách, chybějící poslední čas a záporný rozdíl času propustí pokus a `force` obě brzdy přebije. Proto `next_after_seconds` není tvrdá dolní mez všech tepů. Single-flight je uvnitř isolátu; běžný souběžný pokus se zahodí, poslední vynucený stav se odloží k odeslání po běžícím pokusu. Nejde o serverovou serializaci instalací.

Mobilní POST má osm sekund timeout. Až po 2xx uloží lokální čas pokusu a otisk, pak zkusí z ACK přečíst celočíselný interval. Nečitelný body ponechá původní interval; už uložené lokální potvrzení se tím nevrací. `received_at` neporovnává. Zdrojový catch chrání caller před chybou pokusu; nebyla ověřována síť ani účinnost této cesty za běhu.

## Spotřebitel a hranice důkazu

PatientOps vybere nejnovější `received_at` ze všech instalací uživatele a vynechá `id`, `user_id` a `device_id` z projekce. Nemá zde sekundární tie-break při shodném čase. Stav nejčerstvějšího zařízení není závěr o všech instalacích. Tabulka je rovněž uvedena v registru `OwnedTable` pro datové operace; samotná registrace zde neověřuje jejich provedení.

Registrace routeru v main, cesta mobilního API a přímý caller ve službě monitoringu potvrzují aktivní zapojení podle zdrojů. Tato dokumentace neověřuje klinickou funkci, souhlas, nasazení migrací, aktuální počet řádků ani stav konkrétního zařízení. Tvrzení zdrojových komentářů o obsahu a funkci se neopakují jako nezávislý důkaz.

## Platnost a druh důkazu

Aktuální zdroj byl přezkoumán 24.10.2026. Zdrojové změny a starší varianty jsou vedené v oddělené časové ose. Datum zdroje nepotvrzuje nasazení,obsah konkrétních dat ani úspěšný běh. [Přesná reference](../reference/backend/provozni-tep-prijem.md) obsahuje všech sedm definic.
