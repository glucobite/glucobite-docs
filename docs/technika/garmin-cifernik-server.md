# Serverová řada a delta pro Garmin ciferník

[API pro hodinky](../api/operace/garmin_ciq.md) · [Datový kontrakt](../api/schema/CurrentResponse.md) · [Reference](../reference/backend/garmin-cifernik-server.md) · [Rámec GB DATA](garmin-complications-g1.md) · [Stav ciferníku](../vyvoj/garmin-cifernik-experiment.md) · [Vydání](../zmeny/vydani.md)

Backend **1.45.0**, nasazený 23. října 2026, zachoval zde popsanou řadu a deltu a přidal samostatný [čas posledního bolusu](garmin-posledni-bolus.md). Od 8. prosince 2026 (07:19) je nasazen backend 1.56.11 ze Sestavy 1.0.0 (předtím od 7. prosince 2026 ve 20:41 backend 1.56.10, od 3. prosince 2026 ve 13:15 backend 1.56.9, od 2. prosince 2026 v 11:35 backend 1.56.8, od 2. prosince 2026 v 07:35 backend 1.56.7, od 25. listopadu 2026 ve 22:36 backend 1.56.6, od 24. listopadu 2026 ve 12:04 backend 1.56.5, od 20. listopadu 2026 ve 20:54 backend 1.56.4, od 19:48 téhož dne backend 1.56.3, od 19. listopadu 2026 backend 1.56.1 a od 18. listopadu 2026 backend 1.56.0); tento přezkum popisuje stav verze 1.45.0. Výchozí nastavení GARMIN_CIFERNIK_DATA zůstává true. Datovaný projektový doklad uvádí nasazení 23. října v 20:37 a text routeru odpovídá přezkoumanému zdroji. Celé AST mimo tři bolusové definice zůstalo shodné. Přenos, instalace a vykreslení konkrétní verze hodinek mají [samostatné důkazy](../zmeny/vydani.md); tento serverový přezkum je nenahrazuje.

Doplňky slouží ke zobrazení uložených měření. Nevytvářejí návrh inzulinu, nový alarm ani nové měření. Delta není rychlost za minutu a graf není interpolovaná predikce. Smlouva používá stejné zobrazovací jednotky jako hlavní glucose: mmol/L nebo mg/dL.

<a id="zapnuti"></a>

## Zapnutí a společné tělo odpovědi

**Výpočtová identita:** `CALC-GARMIN-CIFERNIK-GATE` — Výchozí zapnutí doplňků, explicitní vypnutí a degradace společného builderu.

Settings má boolean garmin_cifernik_data s výchozím true. Konfigurace má case_sensitive=False a nemá vlastní prefix tohoto pole; provozní název je GARMIN_CIFERNIK_DATA. Objekt settings vzniká při importu konfigurace a jeho přístup je kešovaný. Změna externího nastavení se proto nemá zaměňovat za automatickou změnu už běžícího procesu. Dokumentační ověření skutečnou konfiguraci ani prostředí služby nečetlo a nic nepřepínalo.

build_current_payload sdílí GET `/api/v1/garmin-ciq/current` a přiložený current v odpovědi POST `/api/v1/garmin-ciq/batch`. Nová větev je v tomto společném místě. Není zavedená samostatná definice grafu pro batch. Samotný sdílený builder necommitne; obalové endpointy mají své transakční účinky popsané v [přenosu](garmin-ciq-prenos.md).

1. Dosavadní první dotaz získá kandidáty pro výběr aktuálního CGM. Výchozí okno dotazu zůstává 45 minut a výběr zdroje používá dosavadní preferenci.

2. Není-li vybraný bod, builder vrací None před novou větví. Samostatný endpoint jej překládá na 204; přiložené current nemá co zobrazit.

3. Hlavní glucose, stáří a trend se připraví dosavadním způsobem. Při vypínači false zůstanou delta/series None a druhý grafový dotaz se neprovede.

4. Při true se delta počítá z prvního dotazu vůči vybranému bodu. Samostatný druhý dotaz použije lookback 3 h pro graf téhož vybraného zdroje.

5. Výjimka delty, druhého dotazu nebo sestavení série se zachytí, zaloguje omezeným textem a **oba doplňky** se nastaví naNone. Builder pokračuje statistikami a IOB. Prázdná série bez výjimky může naopak ponechat platnou deltu.

6. Po statistikách a IOB následuje nezávislá větev [posledního bolusu](garmin-posledni-bolus.md); vrací se CurrentResponse včetně nullable delta/series a samostatného last_bolus_ago_s. Model má tato pole i při vypnutí; vypnutí není požadavek na jejich odstranění z JSON schématu.

Nová větev nepřidává čerstvostní bránu, která by při stale automaticky odstranila doplňky. Delta tak může popisovat starší vybraný bod, zatímco poslední časové okno grafu je prázdné. Čtenář musí posuzovat measured_ago_s/stale spolu s hodnotami. Úspěch Python větve není důkaz úspěšného HTTP požadavku, commitu nebo doručení hodinkám. Ze zachycené chyby skutečného SQL také nelze bez testu transakce vyvozovat, že je PostgreSQL relace dále použitelná.

<a id="body-zdroje"></a>

## Společné body zdroje a jejich kvalita

Nový _points_of_source sjednocuje dosavadní výběr bodů trendu s deltou a grafem. Ponechá pouze body, jejichž source_id_for_reading odpovídá vybranému zdroji. Vyžaduje datetime čas a hodnotu převoditelnou float; TypeError/ValueError hodnoty přeskočí. Naivní čas označí jako UTC. Aware čas může zachovat jiný offset, ale porovnání a timestamp používají jeho okamžik.

Body se stabilně řadí od nejstaršího. Shodné časy se nededuplikují a jejich pořadí může rozhodnout, který bod zvolí další helper. Tento převod sám nefiltruje kalibraci, smazání, ruční zdroj, účet, quality_flag ani nekonečné hodnoty. Tyto odpovědnosti se nesmějí připsat tomuto helperu podle názvu.

Původní repository list_recent_for_arbitration v běžném průchodu požaduje správný účet, is_deleted=False, is_calibration=False, source jiné než manual a přesnou časovou mez `[now−lookback,now]`. Quality_flag se záměrně nevyřazuje. Dotaz řadí čas sestupně a má společný limit 200 řádků. Tyto SQL filtry se použijí i pro nový tříhodinový dotaz; helpery po něm neprovádějí novou nezávislou arbitráž zdroje.

<a id="rada"></a>

## Přesné vytvoření 36 oken

**Výpočtová identita:** `CALC-GARMIN-CIFERNIK-SERIES` — 36 pětiminutových oken vybraného zdroje a společný limit 200.

Označme `N=int(now.timestamp())`, krok `K=300` sekund a počet `M=36`.

```text

poslední_začátek = N − (N mod 300)

start = poslední_začátek − 35 × 300

values = [null] × 36

pro vybraný zdroj, vzestupně podle času:

    t = int(timestamp)

    pokud t < start nebo t > N: přeskočit

    index = (t − start) // 300

    values[index] = hodnota převedená do jednotky displeje

pokud jsou všechny položky null: series = null

jinak: series = {start, step_s:300, values}

```

Každá položka odpovídá pětiminutovému oknu začínajícímu `start+i×300`. Při více měřeních v okně vyhraje nejnovější čas. Při shodném času vyhraje poslední bod ve stabilním vstupním pořadí. Žádný bod se nedopočítává; mezera je null. Skutečná číselná nula není zaměněná za chybějící bod, ačkoli normální příjem má vlastní pravidla přijatelnosti glykémie.

Pro now 12:02:30 UTC je poslední začátek 12:00 a start 09:05. Od start do now je 177,5 min, nikoli 180 min přesných bodových vzorků. Označení „3 h“ znamená 36 pětiminutových oken včetně právě probíhajícího. Slovo „zarovnané“ zde znamená pětiminutové hranice epochového času.

Mmol/L se zaokrouhlují na jedno desetinné místo; mg/dL používají původní převod×18 a Python round na celé číslo. Krok a 36 položek zajišťuje builder; samotné Pydantic schéma CurrentSeries nemá min/max délky nebo konstantu step_s. Přímý špatně sestavený model proto není automaticky stejný kontrakt jako výsledek tohoto builderu.

Převod timestampů v přímém helperu zkracuje zlomky sekundy. Budoucí zlomek ve stejné celé sekundě jako now tak sám helper může přijmout. Normální repository používá přesnou horní mez timestamp<=now. Izolovaný příklad této hrany proto není důkazem, že skutečný databázový dotaz vrací budoucí body.

<a id="limit-dotazu"></a>

## Limit 200 se sdílí mezi zdroji

Tříhodinový lookback nemění limit dotazu. Řádky se omezují **před** výběrem bodů jednoho zdroje. Při častých nebo souběžných zdrojích proto starší měření mohou v grafu chybět, přestože jsou uložená v databázi.

Ověřený syntetický příklad vložil 180 minutových bodů Dexcomu a 180 druhého zdroje. Původní SQL dotaz v paměťové SQLite s limitem 200 vrátil 100 nejnovějších bodů každého zdroje. Nejstarší bod vybraného zdroje byl jen 100 min starý. Původní grafový helper z těchto skutečně vrácených řádků vyplnil 21 oken a prvních 15 z 36 ponechal null. Doplňující SQL kontrola zároveň prokázala vyřazení cizího účtu, smazaných, kalibračních, ručních a budoucích zkušebních řádků před limitem.

Z toho plyne důležitý význam mezery: null znamená, že builder do tohoto okna nedostal použitelný bod vybraného zdroje. Samotná mezera neprokazuje fyzický výpadek senzoru. Původní nový test se dvěma pětiminutovými řadami po 36 bodech má jen 72 řádků a toto omezení nezachytí. Nález popisuje kombinaci nového volání a dosavadního limitu; kód nebyl dokumentátorem opraven.

<a id="delta"></a>

## Delta vůči vybranému bodu

**Výpočtová identita:** `CALC-GARMIN-CIFERNIK-DELTA` — Zobrazovací rozdíl vůči bodu 5±2min před vybraným měřením.

Delta používá timestamp vybraného hlavního bodu, nikoli serverové now a nikoli začátek posledního grafového okna. Pro chosen čas C hledá cíl C−5 min mezi body stejného zdroje. Kandidát musí mít čas přísně před C a vzdálenost od cíle nejvýše 2 min včetně. Jde tedy o referenční odstup 3–7 min od hlavního bodu.

Vyhraje kandidát nejblíže cíli. Při stejné vzdálenosti se ponechá starší čas; při shodném referenčním timestampu první stabilní vstup. To se liší od grafového pravidla posledního bodu při shodě. Bez reference je výsledek null a nic se neinterpoluje.

```text

rozdíl_mmol = nezaokrouhlená_hlavní_hodnota − nezaokrouhlená_reference

delta_mmol = round(rozdíl_mmol, 1) + 0.0

delta_mgdl = float(round(rozdíl_mmol × 18)) + 0.0

```

Příklad 7,4−7,1 mmol/L dává+0,3 mmol/L nebo+5 mg/dL. Nevzniká odečtením již zobrazených zaokrouhlených čísel. Přičtení 0,0 normalizuje zápornou nulu. Python round na přesných polovinách používá sudé zaokrouhlení; například 0,25×18=4,5 vede na 4. Tato pravidla reprodukují zobrazovací kód, nejsou doporučením léčebného zásahu.

<a id="widget-a-api"></a>

## Předání widgetu a stav konfigurace

CurrentResponse přidává delta a nullable CurrentSeries. Obě pole mají výchozí None. Modelový výpis i smlouva rozlišují vypnuté/nedostupné doplňky od číselné nuly. Samostatné 204 při úplné absenci hlavního výběru zůstává dosavadní chování. Přiložený batch.current používá stejný builder.

Zdroj widgetu 1.29.0 už umí číst delta/series a publikovat GB DATA. Rozdíl sám nepočítá. Grafový cache/publikátor má své limity a všechny číselné položky rámce G1 kóduje vlastní desetinnou škálou. Při mg/dL se proto nedá přeskočit kontrola jednotky a dekódování. [Přesný rámec](garmin-complications-g1.md) popisuje formát i soukromou viditelnost.

Projektové rozhodnutí navazuje na doložený widget 1.29.0 a majitelovo hlášení instalace ciferníku 0.1.0: výchozí hodnota v kódu je zapnutá. Provozní vypnutí je `GARMIN_CIFERNIK_DATA=false`; při konfiguraci přes Docker `env_file` projekt vyžaduje znovuvytvoření kontejneru, protože pouhý restart znovu nenačte tento soubor. V tomto dokumentačním běhu se nečetla skutečná hodnota provozní proměnné, služba nerestartovala a widget neinstaloval. Žádný nový zdrojový helper proto sám nedokládá živý graf nebo dokončený ciferník.

## Co bylo skutečně ověřeno

59/59 případů vykonalo přesné původní AST definice modelů, helperů a celého build_current_payload zaznamenané před pozdější změnou výchozí hodnoty s výslovnými RAM náhradami dotazu, repository, výběru zdroje, statistik a IOB. Použit byl existující Python 3.12 a Pydantic 2.6.3 odpovídající deklarované závislosti projektu. Přípravný běh týchž scénářů s novější knihovnou je uchovaný zvlášť a do počtu se nepřičítá podruhé.

Další 4 případy vykonaly přesný původní repository SQL přes SQLAlchemy 2.0.28 a SQLite:memory s výslovným sedmisloupcovým testovým modelem. Jeden další případ složil vrácené řádky s původním helperem grafu. Nový součet je 64 odlišných případů ve třech výsledcích, bez započtení opakovaného přípravného běhu. Nejde o původní schéma aplikace nebo PostgreSQL transakční zkoušku.

Původních 13 nových pytest testů a jejich devět dalších pomocných/fixture definic bylo samostatně přečteno. Jejich běh se nehlásí jako dokončený. Díky úzkému načtení původních definic se nespouštěla celá aplikace, konfigurace ani skutečné .env. Ověření také neprokazuje reálný HTTP tok, autentizaci, výběr dat ze skutečné databáze, instalaci widgetu, paměť na hodinkách, zvuk nebo klinickou vhodnost. Schéma pro dva nové/změněné komponenty bylo odvozeno skutečným Pydantic/FastAPI bez importu aplikace; zbytek stávajícího kontraktu se tím neregeneroval.

Následných šest samostatných statických kontrol potvrdilo změnu jediného konfiguračního literálu false → true, osm jinak shodných definic konfigurace, přejmenování a nové tvrzení výchozího testu, dalších 21 shodných testových definic a bajtově shodný router. Původních 64 případů zůstává započteno jednou; jeho kontrola tehdejšího false je historický důkaz, nikoli dnešní výchozí hodnota. Šest nových kontrol nespouštělo Settings, původní pytest ani skutečné prostředí.
