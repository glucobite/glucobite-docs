# Libre: serverové připojení a cesta měření

[Migrační původ sensor_absent_since v 0093](migrace-korekce-idempotence-a-kotvy.md) odděluje nullable schéma od pozdějšího zjišťování stavu senzoru.

[Technická příručka](README.md) · [Návod připojení](../uzivatel/senzory.md) · [API](../api/operace/libre.md) · [Úplná reference](../reference/backend/libre-server.md)

Server stahuje data LibreLinkUp samostatně vedle telefonní cesty. Umožňuje získávat měření i bez otevřené mobilní obrazovky; dostupnost poskytovatele, platné přihlášení a správná volba člověka zůstávají nutné. Pravidelný plánovač nezaručuje souvislou historii ani doručení každého alarmu. Výklad popisuje současný zdroj podle [evidence vydání](../zmeny/vydani.md), nikoli novou zkoušku skutečného účtu Abbott.

## Zapojení a vlastnictví stavu

Mobilní LibreLinkUpService po vlastním přihlášení předává údaje a vybranou osobu na POST /api/v1/libre/connect. Telefonní úspěch a úspěch serverového předání jsou odlišné výsledky. Router je registrovaný pod /api/v1; server při startu registruje také schedule_libre_sync. [Plánované úlohy](sber-planovane-ulohy.md) vysvětlují minutovou prodlevu, aktivní účty, advisory lock, session a dohled.

LibreLinkUpPoller drží databázovou session a Fernet. LibreConnection má nejvýše jeden řádek na uživatele GlucoBite. E-mail i heslo jsou šifrované; token poskytovatele a stav volby osoby jsou v paměti procesu. Restart nezruší DB připojení, ale odstraní token cache a informaci, zda byla osoba naposledy dostupná.

```mermaid
flowchart TD
  A["Připojení pod účtem GlucoBite"] --> B["Login a seznam lidí u poskytovatele"]
  B --> C{"Jednoznačná volba člověka?"}
  C -->|Ne| D["Volba osoby nebo chyba, bez uložení"]
  C -->|Ano| E["Šifrované údaje a patient_id v DB"]
  E --> F["Periodická serverová úloha"]
  F --> G["Ověření uložené osoby v seznamu"]
  G -->|Chybí| H["Stav patient_missing, žádný graf"]
  G -->|Přítomna| I["Metadata senzoru a graf"]
  I --> J["Jednotky, UTC, deduplikace a limit"]
  J --> K["Příznaky kvality a společný příjem"]
  K --> L["Výsledek a čas synchronizace"]
```

Diagram rozlišuje vazbu účtu, stahování a uložení. Prázdný graf může rovněž potvrdit úspěšný pokus, přestože neprojde žádný bod do příjmu.

## Připojení a volba osoby

Připojení ověří host, provede login a načte seznam spojení. Více použitelných položek bez explicitní volby vrací LLU_MULTIPLE_PATIENTS a nabídku identifikátorů s iniciálami. Explicitní ID mimo nabídku vrací LLU_PATIENT_NOT_FOUND. Jediná nabídka se vybere automaticky. Seznam není deduplikovaný; počet znamená počet položek s ID.

Až potom se šifrují e-mail a heslo a vloží či aktualizuje řádek. Commit předchází zápisu tokenu do procesní cache. Síťová/auth chyba před touto fází dosavadní spojení nepřepíše. Opakované úspěšné připojení řádek aktualizuje; nejde o databázový atomický upsert a není tu vlastní zámek proti další akci.

**Dvě meze:** neprázdný seznam objektů bez použitelného patientId může projít jako připojení s patient_id=null. Při přepojení na jinou osobu se automaticky nemažou last_sync a sensor_* včetně sensor_absent_since. Do další aktualizace proto stav může obsahovat metadata předchozího spojení (FIND-D3-599). Nejde o důkaz nového měření nové osoby.

## Host, přihlášení a cache

Klientský region musí mít přesný povolený tvar. Služba navíc používá _safe_host: trim, malá písmena, při neplatnosti evropský fallback. Stejnou kontrolou projde uložený region i host složený z JSON přesměrování. Nejde o libovolný HTTP redirect. Login dovolí tři navazující regionové změny, tedy čtyři HTTP pokusy; bez tokenu na posledním pokusu vznikne auth chyba.

Hlavičky se identifikují jako LibreLinkUp 4.16.0 pro iOS. Account-id je SHA-256 ID účtu poskytovatele, login-id e-mail. Jde o kompatibilní implementaci, nikoli doložené oficiální veřejné API nebo záruku neměnnosti kontraktu.

Token se obnoví, když chybí nebo expires_at minus 120 sekund není větší než nyní. Číselná expirace se přebírá, jiný typ dostane náhradních 50 minut. Connections a graph mají každý jeden retry po 401/403: login a opakování dotazu. Konečná auth chyba cache odstraní, běžná síťová chyba či graph 400 ji zachová. Kód nemá obecný odklad podle Retry-After; minutová smyčka není důkaz vhodnosti této četnosti u poskytovatele.

Procesní cache nemá zámek. Sériová práce plánovače nevylučuje souběžné API připojení/odpojení nebo jinou instanci. Kontroly neověřovaly takový závod ani PostgreSQL zámky.

## Ověření uloženého člověka při každém pokusu

Uložené patient_id má přednost před pořadím seznamu. Pokud v neprázdném seznamu chybí, vrací se patient_missing, uložené ID zůstane a graf jiné osoby se nežádá. Starší řádek bez ID s více lidmi vede k patient_selection_required. Jediné použitelné ID může doplnit dříve chybějící volbu.

**Prázdný seznam je odlišná cesta:** _get_connections vyvolá no_connections ještě před rozhodováním o osobě. Vrátí se obecné error, nikoli patient_missing, a starý procesní stav se nepřepíše. GET status může nadále ukazovat poslední ok; čas kontroly tohoto pole neposílá (FIND-D3-598). Stav čtěte spolu s čerstvostí měření a [dohledem úlohy](sber-planovane-ulohy.md).

## Senzor, graf a transakce

Ze správné osoby se před graph získá sdílený SensorState a aktualizují metadata. Chybějící/prošlý senzor sám příjem neblokuje. První známá nepřítomnost se commitne ještě před graph, aby chyba grafu neposouvala začátek nepřítomnosti. Opakování čas nemění. Návrat senzoru jej smaže, ale tento zápis čeká na pozdější commit a chyba grafu jej může vrátit rollbackem.

Fetch část má catch s rollbackem. Známý chybějící/prošlý senzor spolu s chybou až v graph a HTTP 4xx kromě auth vede k no_sensor_no_graph, také při 429. Není to úspěšný přenos. TransportError zůstává error, loguje se však jako warning s telemetry=False. Auth, 5xx a ostatní chyby zůstávají chybové. Logování této větve předává klasifikaci, ne tělo odpovědi.

Parser grafu běží až za fetch catch. Po sestavení položek se volá společný guard; jeho chyba se zachytí a příjem pokračuje bez flags. GlucoseService.create_batch má vlastní ukládací pravidla a tato služba jej neobaluje stejným catch. Výjimka parseru/ingestu tak může odejít do obálky plánovače. Neplatná jednotka jednoho bodu může přerušit celý pokus (FIND-D3-597).

## Význam výsledků

| Pole nebo stav | Přesný význam |
|---|---|
| connected | Aktivní řádek v DB; ne živé ověření hesla a čerstvosti. |
| last_sync | Čas dokončené úspěšné větve, také při prázdném grafu. |
| patient_status=null | Chybějící procesní výsledek, například po restartu. |
| patient_missing | Uložené ID chybí v použitelném neprázdném seznamu. |
| patient_selection_required | Více lidí bez uložené volby. |
| fetched | Počet parsovaných položek po deduplikaci a limitu. |
| accepted / duplicates / rejected | Výsledek společného příjmu; rejected je zde počet. |
| flagged | Počet neprázdných flags předané dávky, nikoli nutně nových DB řádků. |
| sensor_active | bool(present) a expired není True; unknown dává False. |
| sensor_present | None při unknown, jinak bool(present). |
| reached_provider | Klasifikace průchodu; při obecné chybě True jen pro stage=graph. |

Prázdný graf vrací ok a nulové fetched/accepted/duplicates/flagged, bez rejected a quality. Neprázdná úspěšná větev je přidává; slovník tedy má varianty. Pozorovatel úlohy při ok obnoví referenční čas bez kontroly accepted. Ani jeho klid neprokazuje nové měření.

## Odpojení a čtení bez klíče

Odpojení vyprázdní oba šifrované údaje, vypne řádek, odstraní patient_id a po commitu procesní mapy. Měření ani stará metadata senzoru nemaže. DELETE používá službu, a proto vyžaduje klíč i bez dešifrování. GET status má přímý SELECT a bez klíče funguje. Odpojení serveru samo nevypíná telefonní cestu.

## Ověření

47 karet pokrývá celé tři moduly. 144 kontrol vykonalo původní těla, Fernet se syntetickým klíčem a původní Libre ORM v RAM SQLite. HTTP, hodiny, společný guard, ukládání glykémií a auth byly výslovné náhrady. SensorState a schéma glykémie jsou původní. Živá síť, skutečné účty, telefon a klinické převzetí se neprováděly.

První běh měl 143/144 kvůli přesnému porovnání desetinného očekávání s binárním floatem. Opravila se pouze kontrolní tolerance na devět desetinných míst; kód aplikace se nezměnil. První výsledek zůstává uložený, nesčítá se s konečným během.
