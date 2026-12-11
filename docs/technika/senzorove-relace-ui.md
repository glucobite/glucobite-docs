# Mobilní karta evidence senzorových relací

Zdrojově ověřený popis z 24. 10. 2026 zahrnuje celý `sensor_session_card.dart`: 1 123 řádků, 76 raw definic, z nich 74 nových meaning8 a 27 nových callback rolí. Dvě již popsané funkce `textDatumCasuSenzoru` a její `two` se zachovávají včetně důkazů. [Reference](../reference/mobile/senzorove-relace-ui.md) obsahuje každý nový význam. Navazuje na [mobilní službu](senzorove-relace-sluzba.md), [serverový kontrakt](senzorove-relace-zivotnost.md), [připomínky](pripominky-zivotni-cyklus.md) a [uživatelskou cestu](../uzivatel/senzory.md). Aplikace, preference, HTTP, databáze ani notifikace se zde nespouštěly.

## Skutečná cesta a ovládání

SensorHubPage vloží `SensorSessionHubCard` do sekce životnosti senzoru. Karta na přehledu používá stejnou službu a textové helpery; Libre i Dexcom detail používají `TrackedSensorLifetime`. Všechny tyto vazby jsou skuteční source callers, nikoli nové vykonané UI případy.

Při prvním načtení je spinner. Bez relací je text „Sledování životnosti senzoru“ a „Vyměněn teď“. Pro každou aktivní relaci je název, stav, zaznamenaný start a délka, očekávaný konec, ubývající plnost a vlastní „Vyměněn teď“/„Upravit“. Pod sadou je „Přidat další senzor“. Počet řádků zde nemá vlastní limit. Kód neobsahuje tlačítko samostatného smazání nebo ukončení, ač komentář o správě připouští ukončování. Na `deleteSession` se tento UI modul nenapojuje.

| Akce | Režim a výsledek |
|---|---|
| Vyměněn teď bez evidované relace | Otevře default výměnu; služba při skutečném provedení ukončuje všechny aktivní. |
| Vyměněn teď v konkrétním řádku | Předá replaces s jeho id; cíleně ukončí právě něj a založí novou relaci. |
| Přidat další senzor | addAnother=true; nic z předchozích aktivních neukončí. |
| Upravit | existing!=null; update stejného id, bez nové spotřeby a bez vrácené nové relace. |

Defaultní výměna vychází ze snapshotu prázdné karty. Není zde atomické zajištění, že se mezitím nestala další aktivní relace. Komentář o vzájemně výlučných režimech se assertem nevynucuje; při kombinaci parametrů má submit přednostně edit, zatímco část nápovědy čte add flag samostatně. Běžní zdejší volající předávají odlišené režimy.

## Načítání a životní cyklus

Init přidá listener statické revision a spustí `_load`; dispose listener odstraní. Load postupně načte všechny aktivní relace, živé rodiny a serverový návrh aktivace. Pokud návrh vrátí null, zkusí telefonní LLU fallback. Návrh alreadyTracked UI odstraní. Mounted chrání závěrečný setState, ale není epochou načítání nebo účtu. Více revision může rozběhnout více load a starší odpověď přepsat novější snapshot.

Loading se při dalších načteních znovu nenastavuje true. Catch pouze skryje první spinner, neukáže chybovou hlášku a zachová dosavadní data. Služba navíc některé chyby vrací jako prázdný seznam nebo null návrh. Prázdný úvod proto nemusí prokazovat úspěšný čerstvý dotaz. Karta nemá vlastní timer, DAO subscription ani automatickou obnovu odpočtu po každé minutě.

## Návrh Libre je potvrzovaná nabídka

Primární serverový detected je návrh z uložené aktivace. Telefonní fallback čte již dostupné `LibreLinkUpService.sensorInfo`, nikoli nový provider request. Vyžaduje activatedAt; prázdné sérium změní na null a zavolá místní dedup s family libre. Délku nabídne z `defaultDurationFor('libre2plus')`, tedy 15 dní. Nečte sensor.w jako životnost a neprověřuje zde stáří aktivace. Vlastní default není potvrzením výrobce.

„Teď ne“ pouze přiřadí `_detected=null`. Nezapíše odmítnutí na server ani do preferences; další load může nabídku vrátit. „Použít“ vyhledá `activeForFamily('libre')`, včetně služby legacy fallbacku pro neurčený typ. Při nálezu provede cílenou výměnu jeho id, jinak přidání. Zapíše typ libre2plus, source auto_llu, čas návrhu a sérium. Potom zkusí přeplánovat celou aktivní sadu a až při platném UI kontextu nabídne zásoby.

Accept nemá vlastní busy flag, předběžný nový dedup ani catch. Opakované kliknutí může zahájit více zpracování téhož snapshotu. Jde o konkrétní souběhovou mez zdroje, bez tvrzení, že k duplicitě na zařízení skutečně došlo. Žádná z těchto větví sama fyzicky nerozpozná výměnu hardware.

## Předvyplnění a skutečné modelové volby

V nainstalovaném APK 1.52.0+72 (stejně jako v 1.51.0+71) je šest čipů: FreeStyle Libre 2 Plus, FreeStyle Libre 3, FreeStyle Libre 3 Plus (`libre3plus`), Dexcom ONE+, Dexcom G7 a Syai Tag. Názvy i dny získávají z centrální služby: 15, 14, 15, 10, 10 a 14. Nabídka tedy není celý katalog podporovaných key služby. Pole je stále editovatelné a nápověda se skládá z těchto šesti dvojic label/days. Čísla jsou vlastní softwarové výchozí hodnoty, nikoli výrobní nebo klinické schválení životnosti. Název zdroje `libre2` z průvodce je „FreeStyle Libre“.

Edit použije start, typ a text délky ze svého existing snapshotu; nespustí nový prefill. Nová relace začne s aktuálním časem a 14 dny. Prefill hledá v tomto pořadí:

1. Rozpoznaný model konkrétní nahrazované relace.
2. Při přidání dalšího první preset rodiny, která podle aktivních relací právě neběží.
3. První rozpoznaný model v celé místní historii od nejnovějšího startu, i mezi ukončenými.
4. Nastavení sensorType; default služby nastavení je none.
5. Při nezjištěném modelu zůstane fallback 14, bez vybraného známého čipu.

Použije modelový default, nikoli vlastní délku dřívější relace. Mapování libre2→libre2plus může dát 15 dní, zatímco přímý defaultDurationFor(libre2) je 14. Výběr podle neběžící rodiny je vlastní heuristika předvyplnění, ne detekce nošeného senzoru.

Doběhlý prefill smí commitnout jen mounted, při nalezeném key, bez _prefilled a bez _userEditedDays. Ruční psaní nastaví editedDays; čip nastaví prefilled. Tím je automatika nepřebije. Vědomý výběr čipu však vždy přepíše controller katalogovými dny, i když uživatel délku předtím upravil. Ignoruje bool onSelected, takže i pokus čip odznačit jej znovu vybere. Komentář o nepřebití ruční úpravy nelze vztáhnout na tuto vědomou akci.

## Datum, text a uložení

Dolní mez pro výběr data se připraví jako `now.subtract(const Duration(days: 60))`. Date picker z ní používá kalendářní den bez hodiny; hodina se volí zvlášť. U ještě starší editované relace se firstDate rozšíří podle uloženého startu, aby initial nebyl mimo meze. Budoucí initial se omezí na zachycené now. Zrušení date pickeru nic nezmění. Po vybraném datu se otevře time picker; jeho zrušení ponechá starou hodinu/minutu, ale přijme nové datum. Výsledný budoucí start se při setState omezí na čerstvé DateTime.now. To je odlišné od prostého zrušení celé volby.

Pole „Životnost (dní)“ má digitsOnly, ale žádný Form validátor nebo inline chybu. Použitá hodnota vznikne trim→int.tryParse→clampDuration. Parse failure znamená 14; 0 se použije jako 1, vysoké číslo nejvýše 30. Controller se tím zpět nepřepíše, takže text v poli a skutečné preview se mohou lišit. Preview je start+N×24h, nikoli kalendářní půlnoci. Datum a čas formátuje již přijatý lokalizovaný helper; jeho původní dvě karty se nemění.

Ukládací text je „Uložit“, „Přidat senzor“ nebo „Zaznamenat výměnu“. Saving vypne datum, Zrušit a submit a ukáže spinner. Textové pole a čipy zůstanou aktivní. Do již zahájeného volání služby se pozdější změna formuláře zpětně nepřenese. `_submit` nemá vlastní vstupní if saving guard; běžné tlačítko se vypíná při rebuild.

L10n lookup a DI getIt proběhnou před try. Uvnitř try se provede update nebo add/replace, potom fail-open přeplánování a route pop. Nenalezený update vrací null, ale UI jej nekontroluje a může edit zavřít jako hotový. Zachycená chyba při mounted obnoví saving a ukáže „Výměnu se nepodařilo uložit“. Mimo catch nebo po zániku kontextu se tato hláška nezaručuje.

Služba čeká na místní uložení a spustí forced push bez await. UI save proto nepotvrzuje serverový ACK. Sheet má default barrier/drag/back bez vlastní blokace: lze jej zavřít při probíhajícím save. Mounted zabrání pozdějšímu popcreated, místní zápis tím ale není automaticky zrušen. Takové null neznamená univerzálně nulový zápis a může vynechat následnou nabídku zásob.

## Přeplánování není doručení

Helper `_rescheduleReminders` čte aktuální celou aktivní sadu a volá rescheduleAll. Bez reminder registrace nebo při chybě mlčky skončí. Nebere jen vrácenou novou relaci, protože služba nejprve ruší celou sadu plánů. UI tak může uložit relaci, i když plán nevznikne. Samotné queue naplánování není důkaz doručené notifikace. Live-family podmínka této UI vrstvy se při doručení časované připomínky neuplatňuje.

## Odečet zásob: samostatné rozhodnutí a dva zápisy

Rodič otevře skladový dotaz jen po vrácené nové relaci nebo potvrzeném návrhu. Edit null novou spotřebu nenabízí. `askSensorSupplyDeduction` při snapshot supplyDeducted=true ihned skončí; jinak načte zásoby a vybere kind sensor s quantity>0. GET nepíše mirror monitoru zásob. Chyba GET nebo dynamic filtru skončí potichu bez dialogu.

Jedna zásoba je předvybraná, u více musí člověk vybrat řádek. Samotný předvýběr nic neodečítá. „Ne, díky“, zavření nebo null výsledek nic nového nezapíše. „Odečíst 1“ vrátí mapu rodiči; až potom běží POST. Název se trimuje, prázdný nahradí Senzory a počet se rounduje. Kladná zlomková zásoba může projít filtrem a v dialogu vypadat jako 0 kusů. Neplatné raw typy nebo nonfinite round mohou vyhodit; zdejší label nemá catch. Vlastní dialog nemá scroll pro dlouhý seznam.

Consume používá `sensor-supply:<sessionId>`. Stabilita relace drží klíč stejný při opakování. Server receipt je však scoped dvojicí supplyId,key; výběr jiné zásoby není stejný receipt. Po úspěšném návratu helperu UI nastaví místní supplyDeducted=true přes updateSession a až potom ukáže „Odečteno 1 ks ze zásob“. Flag je oddělený od serverového receipt, není odečet sám. Update může vrátit null a tento výsledek se neověřuje. Chyba po serverovém commitu může vést k hlášce „Odečet ze zásob se nepovedl“, ačkoli server už změnil stav.

Slovní slib „nikdy nevyhazuje“ má meze: l10n lookup, showDialog a následný chosen id cast jsou mimo catch GET i catch consume/update. Kontrola mounted po GET brání otevření dialogu nad zaniklým kontextem; po jeho potvrzení se mounted používá až pro SnackBar, nikoli jako zrušení zahájeného skladového requestu. Helper nemá vlastní account generation ani opětovné načtení flagu po await.

## Podmíněný konflikt opakované operace

Aktuální `_odecistSenzorIdempotentne` považuje každý Dio 409 za úspěšný návrat. Server ale shodný operation/amount receipt vrací jako 2xx s idempotent_replay=true. Jeho 409 znamená idempotency_key_reused_for_different_operation: neslučitelnou operation nebo amount pro stejnou dvojici supplyId,key. Po pohlcení takového 409 caller pokračuje k supplyDeducted=true.

Běžný zdejší kód vždy volá consume s částkou1 a deterministickým sensor-supply:\<UUID>. Pro stejný supplyId/key si sám jinou operation/amount nevytváří; jeho běžný retry proto má cestu 2xx replay. Prefix byl ve vlastním mobile/lib a backend zdrojích nalezen právě na jediném zdejším místě. Konflikt předpokládá jinak existující neslučitelný receipt nebo neočekávanou odpověď serveru. Není zde důkaz běžné dosažitelnosti konfliktu tímto callerem ani pozorované chybné/dvojité spotřeby.

Tato podmíněná zdrojová mez nedokládá skutečný incident ani rozšíření dříve vykonaných kontrol opakování operací.

## Živé rodiny a společný detail

`liveSensorFamilies` čte DAO getRecentForArbitration s lookback 3h a limitem 500, timestamp sestupně. SQL filtruje notDeleted a timestamp>=cutoff, ne user ID nebo upper-now. Adaptér předá source,value,timestamp,isCalibration beze změny. Společný candidates vynechá kalibrace a zdroje mimo katalog; vezme nejnovější per source a seřadí podle registru. Slučuje i historické raw source aliasy rodiny.

Helper pak vynechá age>3h a přidá rozpoznanou rodinu. Vlastní future timestamp/finite-value kontrolu nemá; čerstvá uložená značka zdroje proto není fyzickým důkazem nošení. Při chybě vrátí prázdnou sadu, takže výzva nezmizí. Tříhodinová UI heuristika se neztotožňuje s15min freshness nebo výběrem alarmu.

Hub všechny aktivní relace ponechá, superseded změní jen větu. TrackedSensorLifetime pro Libre i Dexcom vykreslí stejný odhad, ubývající plnost a jednotný konec; také jen mění větu. Stav ending i overdue má DT.warn,ok DT.good. Na přehledu samostatný caller superseded řádek filtruje. Ani jeden helper sám nemění glukózový alarm,prioritu dat nebo zásoby.

## Rozsah ověření

Celý zdroj o 1 123 řádcích a všech 74 individuálních významů prošly zdrojovým přezkumem a jeho nezávislou kontrolou. Nebyla vykonána aplikace, preference, HTTP, databáze, skutečné plánování či doručení ani klinická validace. Doložená omezení jsou uvedena u konkrétních operací.
