# Senzorová karta přehledu a REST klient relací

Zdrojově ověřený popis z 24. 10. 2026 doplňuje dva celé zdroje: `sensor_status_card.dart` (255 řádků) a `sensor_sessions_api_client.dart` (62 řádků). Má 22 nových individuálních významů a pět callback rolí. Původní časový helper `textDneNasazeniSenzoru` a jeho důkazy se nemění. [Přesná reference](../reference/mobile/senzor-prehled-api.md), [služba evidence](senzorove-relace-sluzba.md), [správa v hubu](senzorove-relace-ui.md), [server](senzorove-relace-zivotnost.md) a [uživatelská cesta](../uzivatel/senzory.md). Žádná aplikace, síť, preference, databáze nebo zařízení se zde nespouštěly.

## Skutečné napojení

Injection vytvoří `SensorSessionsApiClient(dio:apiClient.dio)` a předá jej singletonu SensorSessionService. Klient si autentizaci, úložiště ani účet nevytváří: používá předaný Dio. Služba volá list při obnově do prázdna, putAll pro zálohu, delete z čekajících tombstones a detected pro návrh aktivace. Tato spojení sama nejsou novým důkazem nasazení nebo běžícího requestu.

DashboardPage `_movableCard` při render none nevrátí žádný widget. Pro sensor id jinak vytvoří `SensorStatusCard(onlyWhenWarning:warningOnly)`. Režim warningOnly je rozhodnutí layoutu, nikoli glukózový stav nebo nový přepínač přímo v kartě. Skutečný tap přidá route `/sensor`; router zde vytváří SensorHubPage, jehož 12 definic je už popsáno. Tato cesta používá hub se správou životnosti, nikoli přímý detail konkrétního Libre/Dexcom.

## Čtyři operace klienta

| Metoda | Request | Výstup a vlastní mez |
|---|---|---|
| list(limit=20) | GET `/api/v1/sensors/sessions` s query limit | NeList response vrátí []; nonMap položky vynechá, Map.from kopíruje. |
| putAll(sessions) | PUT stejná cesta, body se seznamem pod klíčem sessions | Stejný list/map filtr jako GET. Služba response řádky nepoužívá. |
| delete(id) | DELETE `/api/v1/sensors/sessions/{encodedId}` | Id je Uri.encodeComponent segment; body se ignoruje, await vrací void. |
| detected() | GET `/api/v1/sensors/sessions/detected` | NeMap vrací null; jinak String-key Map kopie. |

Klient sám neřadí, nepaginuje, nekontroluje duplicate ID, schéma modelu, datum, finite hodnoty, source, počet nebo rozsah limitu. Vlastní catch/retry/cache/TTL/generation/CancelToken zde nejsou. Map.from může vyhodit kvůli neřetězcovému klíči; dynamic hodnoty ponechá pro další deserializaci služby. Malformovaná neList odpověď je naopak považována za prázdný výstup. U detected teprve služba ověřuje available a activated_at a převádí chyby na null.

Výchozí GET limit 20 je vlastnost tohoto volání. Server má validaci 1–100, uživatelský predikát a started DESC/id DESC řazení; klient je neprovádí znovu. Výchozí návrat nelze vydávat za všechny serverové relace nebo stream. GET zahrnuje i ukončené; aktivitu vybírá až služba podle endedAt.

PUT tělo server upsertuje podle vlastní klientské identity. Nepřítomné relace nemaže, počet body validuje nejvýše 50 a může oživit tombstone. Klient nic z toho sám nevyhodnocuje. Servercommit může předcházet response převodu a klientskému parsování: pozdější error není důkaz nezapsání. Naopak neList PUT response se převede na[], a služba může přesto považovat dokončení klienta za úspěšné. Žádný per-item reject nebo merge odpovědí zde není.

DELETE sám nemá obsluhu 404. Případnou 404 jako potvrzené smazání interpretuje až vnitřní flush služby; současný server pro chybějící/cizí/již smazaný řádek vrací 204. Klient id nevaliduje na UUID/prázdno a nedělá místní mazání nebo odečet zásob.

## Načtení karty a obnova

State začíná prázdnými sessions a liveFamilies, bez loading/error pole. Init přihlásí revision listener a spustí load; dispose jej odstraní, běžící čtení ale neruší. OnRevision při mounted spustí další load. Není zde periodický timer, DAO subscription ani účetní epoch.

Load bez registrované služby vrátí. Jinak await getActive, potom liveSensorFamilies a při mounted zapíše obě pole. GetActive je seznam všech endedAt==null včetně relací po očekávané životnosti. Live helper je samostatné čtení s tříhodinovou heuristikou, limitem 500 a registrovanými zdroji. Tyto snapshoty nevznikají ve společné transakci a live neověřuje fyzický hardware.

Catch nic nepřiřadí. Při první chybě tedy karta zůstane prázdná; při pozdější chybě může dál ukazovat starý snapshot. Komentář „karta se prostě nezobrazí“ je pro opakované chyby širší než skutečné tělo. Bez epoch může pozdní starší load přepsat novější. Mounted chrání setState po zániku widgetu, ne pořadí ani změnu účtu.

Tap používá `context.push('/sensor')` bez await výsledku a bez následného load po návratu. Změny relace běžně zvyšují revision a tím aktualizaci vyvolají, ale samotný návrat z hubu zde nemá vlastní refresh. Časový odpočet se mění při novém evaluate/rebuild, nikoli samostatným časovačem této karty.

## Přesné pořadí viditelnosti

1. Pro každou načtenou relaci se vyloučí jen ta, pro kterou `isSupersededByLiveSensor` vrací true.
2. Je-li výsledná sada prázdná, vrátí se SizedBox.shrink.
3. Při onlyWhenWarning se nad touto zbývající sadou zkusí any(sensorSessionNeedsAttention). Bez jediné true se celá karta skryje.
4. Pokud karta prošla, vykreslí všechny zbývající řádky, včetně těch se stavem ok.

Varovná gate tedy není filtr pouze varovných řádků. Nejprve se uplatní live-family výjimka, potom způsobilost celé skryté karty. Například přeteklá evidence, kterou superseded pravidlo vyloučilo, už nemůže sama otevřít warningOnly kartu.

NeedsAttention pouze nově zavolá evaluate a otestuje state!=ok. Ending znamená kladný zbytek nejvýše 2×24 hodin, overdue konec nebo později. Jde o stejný vlastní odhad jako barva, nikoli o zdravotní stav člověka. Tříhodinová živost není 15minutová čerstvost a neslouží k vypnutí glukózového alarmu. Konkrétní související pravidlo patří k existujícímu CALC-SENSOR-EXPECTED-LIFETIME; nový klinický práh se nevytváří.

Při warningOnly a alespoň jednom varování se nad kartou objeví přesný text „Skrytá karta — ukazuje se kvůli varování“. Note je samostatný již čtený widget; není notifikace a neprovádí zápis. Tato karta sama nemění layout preference.

## Řádky, názvy a čas

Počet pro multi se počítá až po live filtru. Více než jeden viditelný řádek předřadí modelový název do první stavové věty. Při jediném se první věta obejde bez názvu. Mezi řádky jsou oddělovače; pořadí je převzaté ze služby, karta je dál neřadí ani neomezuje.

Každý řádek znovu evaluate získá odhad. Ok má DT.good, ending i overdue DT.warn; varovná barva není červený glukózový alarm. Plnost ukazatele je remainingFraction, tedy ubývající očekávaná část. Po odhadu konce se nezobrazí záporný odpočet, ale společná status věta a footer se startem a očekávaným koncem.

Neoverdue footer má modelový label a přesný konec i při jediném řádku. Overdue footer má lokalizované datum nasazení a konec; při jednom overdue řádku bez showLabel tak modelový název nemusí být nikde v řádku. To je přesnější než absolutní tvrzení, že každý řádek vždy obsahuje název.

Text stavu a konce přebírá společné wrappery ze senzorového UI a služby. Původní textDneNasazeniSenzoru používá jazykový den/měsíc a jeho původní runtime evidence zůstává. Zde se nezadává nová časová zóna pacienta. Filtr,warning gate a samotný řádek mohou evaluate volat v různých okamžicích now; neexistuje společný clock snapshot pro celý build. Na hranici odhadu se výsledky mohou časově lišit bez zápisu relace.

## Rozsah ověření

Oba celé zdroje a všech 22 individuálních významů prošly zdrojovým přezkumem a jeho nezávislou kontrolou. Nebyl vykonán skutečný HTTP požadavek, telefonní průchod, preference, databáze ani klinická validace. Karta nepřidává nové měření, odečet skladu nebo glukózový alarm.
