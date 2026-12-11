# Mobilní kontrakt kalkulačky a vysvětlení návrhu

**Výpočtová identita:** `CALC-BOLUS-MOBILE-DISPLAY-CONTRACT` — Texty ISF, stropů, korekční rovnice a přiřazení řádku pera k dávce.

[Technika](README.md) · [API kalkulačky](../api/kalkulacka.md) · [Výpočet dávky](../medicina/davka.md) · [Jídlo a návrh](../uzivatel/jidlo-a-navrh.md) · [Reference](../reference/mobile/kalkulacka-mobilni-kontrakt.md)

Tato vrstva přenáší podklady mezi telefonem a serverem a převádí odpověď pro obrazovky. **Sama nepočítá terapeutický návrh ani nezaznamenává skutečně podaný inzulin.** Serverový výpočet, rozhodování mobilního Cubitu, zobrazení karty a následný zápis injekce jsou samostatné části řetězce. Aktuální dostupnost určuje [evidence vydání](../zmeny/vydani.md).

Celý soubor bolus_calculator_api_client.dart má 85 významově popsaných symbolů: 80 v této referenci a pět dříve dokončených v [historii jídla](../reference/mobile/historie-jidla.md). Nových 158 kontrol spustilo původní modul s původními datovými závislostmi. Nahrazen byl síťový transport v paměti. Kontroly nesimulují správnost medicínského rozhodnutí a nepotvrzují skutečný serverový zápis, telefon ani provoz.

## Místo v průchodu

~~~mermaid
flowchart LR
  A[Otevření karty jídla nebo korekce] --> B[BolusCalculatorCubit]
  B --> C[Čerstvost glykémie a místní dávky]
  C --> D[BolusCalculatorApiClient]
  D --> E[Serverová kalkulačka]
  E --> F[BolusSuggestionResponse]
  F --> B
  B --> G[Stav a zobrazení karty]
  G --> H[Potvrzení s novou kontrolou vstupů]
  H --> D
~~~

Dio, který konstruktor klienta dostane, už má konfiguraci adresy a navazujících interceptorů. Klient sám nezískává token, nevytváří offline frontu a neopakuje požadavky. Chování celého HTTP řetězce proto nelze odvodit jen z tohoto wrapperu; popisuje je [síťová vrstva](sitova-vrstva.md).

Karta ani korekční obrazovka nesmějí pokládat getter hasSuggestion nebo maCislo za úplný verdikt bezpečnosti. Cubit před vytvořením stavu Ready rozlišuje chybějící/staré měření a nejistotu dávek a při confirmDose znovu ověřuje podklady. Zdejší modely pouze nesou data.

## Pět operací klienta

| Metoda | HTTP cesta za /api/v1/bolus-calculator | Vstup a výsledek |
|---|---|---|
| suggest | POST /suggest | Jídlo a živý kontext → BolusSuggestionResponse |
| getMealHistory | GET /meal-history/{mealId} | Serverové ID → MealHistoryResponse |
| confirmSuggestion | POST /confirm | ID návrhu, přijatá dávka a volitelná kontrolní data → void |
| korekce | POST /korekce | Živý kontext bez jídla → KorekceOdpoved |
| stropOdkryt | POST /strop-odkryt | ID návrhu → void |

suggest i korekce používají sendTimeout=45 s a receiveTimeout=45 s. Nenastavují connectTimeout ani celkový deadline. Ostatní tři metody používají nastavení dodaného Dio. Případné rušení nebo ochranu proti opakovanému klepnutí musí zajistit volající.

Žádná z metod sama nehlídá kladné ID, konečnost či rozmezí čísel. Syntetické kontroly prokazují přenos nuly, false a prázdného UUID, nikoli to, že server všechny takové vstupy přijme.

## Vstupy jídelního návrhu a korekce

| JSON pole | Jednotka / význam | Přenos |
|---|---|---|
| meal_id | Serverové ID jídla | Povinné jen u suggest |
| portions | Množství v jednotce jídla podle kontraktu volajícího/serveru | Povinné jen u suggest; klient nepřevádí |
| current_cgm | mmol/l, zvolená glykémie; může pocházet i z glukometru | Vždy |
| current_iob | U, aktuální aktivní inzulin mobilu | Vždy |
| current_trend | Strojový trend | Vždy |
| current_trend_rate | mmol/l/min | Vždy |
| carbs_grams | g sacharidů | Volitelně jen suggest |
| current_cgm_timestamp | Čas samotného měření | Jen nenull; převod do UTC ISO 8601 |
| cgm_fresh | Informace klienta o čerstvosti | Jen nenull; false se neztrácí |
| client_unsynced_iob | U z nesynchronizovaných dávek | Jen nenull; 0 se posílá |
| client_dose_count_5h | Počet dávek v okně IOB; název API zachovává původních pět hodin | Jen nenull; 0 se posílá |
| client_max_dose_ts | Čas nejnovější dávky | Jen nenull, UTC ISO |
| meal_event_local_uuid | Místní UUID právě zapsaného jídla | Volitelně jen suggest; kontext upozornění |
| pen_step_u | Krok pera v U | Jen nenull; pro serverové zobrazení „Na pero“ |

Čas 12:00 s offsetem +02:00 odchází jako 10:00Z. Chybějící pole a explicitní nula mají odlišný význam, zejména u souhrnu nesynchronizovaných dávek. Klient souhrn nepočítá a nemůže sám doložit jeho úplnost. Současný Cubit načítá dávky podle nejdelší aktivní DIA; název client_dose_count_5h tak již sám nevystihuje délku aktuálního vstupního okna.

confirmSuggestion vždy odešle suggestion_id a actual_dose. meal_event_id, current_cgm, current_cgm_timestamp a current_iob přidá jen při nenull hodnotě. Stávající confirmDose v Cubitu posílá aktuálně ověřenou glykémii, čas a IOB; v tomto volání neposílá meal_event_id. Hodnota actual_dose zde znamená číslo přijaté na kartě, nikoli důkaz podání injekce.

Úspěch confirmSuggestion a stropOdkryt nevyžaduje čtení těla. suggest, korekce a getMealHistory naopak používají response.data!: null vyvolá chybu. Síťová a parserová chyba se předá volajícímu; wrapper nevrací fiktivní nulovou dávku.

## Společná odpověď návrhu

| Skupina | Pole modelu a význam | Chybějící údaje |
|---|---|---|
| Identita a číslo | suggestionId, suggestedDose v U | null |
| Kvalita | confidence, midiAvg v U, midiCount | insufficient, null, 0 |
| Blokace měření | cgmStale | false, případně odvození ze confidence |
| Autorita dávek | iobAuthorityUncertain, serverLedgerBehind, iobAuthorityReason | false, false, null |
| Vysvětlení | message, missingInputs, warnings | null, prázdné seznamy |
| Zásahy | doseLimited | null |
| Rozpis | breakdown | null |
| Historie | history | null |
| Pozdní vzestup | delayedAbsorption | null |
| Načasování | preBolusMin v minutách | null |
| Sacharidy místo dávky | eatCarbsInstead, recommendedCarbsG, eatCarbsReason | false, null, null |
| Přesná nula | noMoreInsulinNeeded, zeroDoseReason | false, null |
| Dvě větve | primarySource, midiSuggestion, icrSuggestion | null |
| Životnost | generatedAt, expiresAt | null při chybění či neparsovatelném textu |
| ISF | isfEvidence | null |
| Aktivní inzulin na stropu | iobStrop | null |
| Korekční upozornění | upozorneniKorekce | prázdný seznam |
| Pero | naPero | null |
| Důvod nenabídnuté historie | historieNabidka a historieNabidkaPoslana | null a false |

noMoreInsulinNeeded neznamená totéž jako eatCarbsInstead a ani jedno není automaticky odvozeno z čísla 0. Pole reason se načte jako eatCarbsReason vždy; jako zeroDoseReason jen při no_more_insulin_needed=true. O použití správné větve rozhoduje stav a zobrazení.

primarySource a obě mapy návrhů se v tomto modulu nevalidují proti známým hodnotám ani mezi sebou. zapornaPotrebaHistorieU přijme jakékoli num pod klíčem zaporna_potreba_u, nikoli pouze záporné číslo. Je to podklad informativního řádku, nikoli místní rozhodnutí, že se mají jíst sacharidy.

historieNabidkaPoslana používá containsKey: nepřítomné historie_nabidka se liší od přítomného null nebo nesprávného kontejneru. [Důvody nenabídnuté historie](historie-jidla-a-nabidka.md) tento rozdíl využívají.

## Čas a použitelnost

hasSuggestion je true, pokud existuje suggestedDose, confidence není insufficient, eatCarbsInstead je false a existují generatedAt i expiresAt. Přesná nula je platné číslo. Getter neověřuje ID, stáří vůči aktuálním hodinám, pořadí časů, stale flag, autoritu dávek ani konečnost a nezápornost. Syntetická odpověď se starým expiresAt proto může mít hasSuggestion=true.

isExpired považuje chybějící konec platnosti za vypršení. Jinak je návrh platný pouze **před** expiresAt; přesně v tomto okamžiku už vypršel. Volitelný argument času usnadňuje deterministickou kontrolu, v provozu se použije aktuální čas zařízení.

Samostatná korekce má maCislo: vyžaduje stav davka, nula nebo na_strope a nenull suggestedDose. Tento getter nevyžaduje hasSuggestion ani časy. Podmínky, za kterých se lze skutečně dostat k potvrzení, patří do řídicího průchodu, nikoli do této zkratky.

## Pravidla parseru a kompatibilita

Parser není plošně „tolerantní“:

- Hlavní bool, int a num pole používají přímý cast; například řetězec dávky nebo desetinné ID způsobí TypeError.
- missing_inputs vybere jen String a zachová jejich pořadí, duplicity i neznámé kódy.
- warnings a breakdown.guardrails používají cast\<String>(), který může odložit chybu až na čtení či iteraci seznamu.
- dose_limited, isf_evidence, iob_strop, na_pero a historie_nabidka nejprve ověřují typ mapy. Jiný kontejner se považuje za chybějící. Špatné typy uvnitř mapy však mohou selhat.
- breakdown, history a delayed_absorption vyžadují správnou mapu už při nenull hodnotě. Totéž přímým castem platí pro midi_suggestion a icr_suggestion.
- Číselné doplňky přes _cislo přijmou num, ostatní typy nahradí null. _celeCislo použije toInt, tedy desetinnou část usekne směrem k nule; není to kontrola celočíselnosti.
- _text trimuje a prázdný text vrací jako null. Přímé konstruktory toto pravidlo obcházejí.

Výslovné cgm_stale=false má přednost před confidence=cgm_stale. Jen chybějící/null cgm_stale použije starší fallback z confidence. Toto přesné pořadí je důležité při rozporuplné odpovědi.

Žádný obecný parser neověřuje fyziologický rozsah, soulad procent a počtů ani konečnost přímých num hodnot. Test s NaN v paměti dokládá mez helperu; nedokládá, že taková hodnota projde standardním JSON nebo dnešním serverem. U modelů [pozdního vzestupu](pozdni-vzestup-mobilni-kontrakt.md) platí jejich vlastní přísnější či odlišné větve.

## Rozpis a zásahy do dávky

BreakdownInfo nese mealDose, correction, iobAdjustment a trendAdjustment v U. Dále targetCgm v mmol/l, isf, isfSource, iobTotal/iobMatched/iobFree v U a názvy aplikovaných pravidel. Chybějící čísla zůstávají null; až karta může při skládání textu použít nulu. Model neověřuje, že se součet rovná výsledku.

historieNovyZaklad má zakladU za referenční porci, davkaJidloU za dnešní porci, pocet, vyrazeno a bezRozpadu. Jde o serverem spočítaný doplňkový pohled nanečisto. Tato třída nic nepřepočítává ani jím nenahrazuje suggestedDose.

DoseLimitedInfo odděluje strop limited, úpravu adjusted a pouhé upozornění warned. Závažnost severity určuje getter changed: libovolná hodnota odlišná od none znamená způsobilost zobrazit box, i když se dávka numericky nezměnila.

Když severity chybí, parser odvodí critical z limited, jinak notice z adjusted, jinak none. Samotné warned=true bez severity tedy nevytvoří warning. Explicitní severity=none má přednost i nad limited=true. Jde o kompatibilní kontrakt; tato dokumentace netvrdí, že dnešní server takto rozpornou odpověď vydává.

Každá DoseLimitEvent nese guardrail, kind a nullable fromU/toU. Parser neověřuje známý kód, pořadí ani směr změny. jenStropAktivnihoInzulinu vyžaduje neprázdný seznam událostí kind=cap a všechny typu G2. Jiné úpravy mimo cap mu nevadí. stropAktivnihoInzulinuVRetezu stačí jediná událost cap+G2, i vedle G1 či absolutního stropu. Tato druhá podmínka zajišťuje skrytí původního čísla i při kombinovaných stropech.

## Vysvětlení ISF a aktivního inzulinu

IsfEvidence preferuje hotový serverový text. Jinak z hodnota/zdroj/blok/pocetKorekci sestaví český popis pro blokový, celodenní, ruční nebo pravidlem 100 odvozený ISF. Neznámý zdroj zobrazí jen hodnotu. Bez hodnoty vznikne vysvětlení chybějícího ISF pouze pro zdroj=null a duvod=bez_isf.

formatIsfCs vypíše dvě desetinná místa, odstraní jednu koncovou nulu a použije čárku: 1→1,0; 1,68→1,68. nazevBlokuCs převádí známé kódy na české názvy; neznámý kód zachová. Tyto náhradní texty se nepřepínají podle jazyka rozhraní.

IsfManualNesouhlas vyžaduje obě číselné hodnoty, jinak parser vrátí null. Flag zobrazitDialog, procentní rozdíl a klíč nechatKlic přebírá; práh rozdílu znovu nepočítá. Výchozí klíč je isf_nesouhlas_nechat. Text nabízí smazání, úpravu nebo ponechání, ale model sám žádnou akci neprovede.

IsfZmenaTydne také upřednostňuje serverový text. Náhrada vyžaduje obě hodnoty a volitelně přidá procento zaokrouhlené na celé číslo, u kladného s +. Nekontroluje, zda uplynul týden ani zda změna překračuje 25 %.

IobStrop má tři oddělené texty:

| Getter | Účel | Náhradní chování |
|---|---|---|
| varovani | Běžný box stropu | Uvede konečný návrh, známý IOB a strop; nevypíše davkaBezStropu |
| textOdkryti | Text po kliknutí na odkrytí | Vyžaduje původní číslo; bez něj null, pokud není serverový text |
| duvodNuly | Text k nule ze stropu | reason, jinak pevné „0 U — aktivní inzulin je na stropu.“ |

Náhradní text odkrytí používá při neznámé konečné dávce 0 U. To je textový fallback, nikoli nově odvozený návrh. Serverový text má vždy přednost; mobil neověřuje, zda se jeho čísla shodují se strukturovanými poli. Zobrazení, které text vloží do karty, musí hlídat příslušné podmínky.

## Řádek „Na pero“

NaPeroPole má hlavní větev navrh a větve zHistorie/zGramu. proZalozku('midi') vrátí historii, 'icr' gramy, jiná hodnota/null hlavní návrh. U známé, ale chybějící větve neprovede fallback; ten případně řeší karta.

Jedna NaPero vyžaduje číselné celkem_u a neprázdný text, jinak se odmítne. stav má výchozí davka, davka_u může chybět, dolu označuje směr a poznamka důvod. Neznámý stav se zachová.

patriK dovolí řádek pouze pokud rozdíl mezi zobrazovanou dávkou a celkemU je menší než 0,05 U a původní celkemU má absolutní hodnotu alespoň 0,05 U. Po jiné ruční úpravě proto nesmí řádek popisovat zastaralé číslo; téměř nulový návrh se neopakuje. KrokU a davkaU se touto metodou nijak nezmění. Číselné hranice jsou výrazy v double, nikoli samostatná desetinná aritmetika.

## Samostatná korekce a text rovnice

KorekceOdpoved převádí tentýž celý JSON i na BolusSuggestionResponse. Doplní stav, vysvetleni a dvě složky breakdown: correction_bez_g9 a vypocet v U. Chybějící/prázdný stav nahradí nevim_isf. Neznámý neprázdný stav uchová, ale maCislo pro něj vrátí false.

Přestože parser korekce pro svůj výběr dvou složek umí náhradní prázdnou mapu, špatný nenull typ breakdown stále shodí společný parser návrhu. Tato větev proto není obecná ochrana před poškozeným rozpisem.

KorekceStropyRozpadu.zOdpovedi vyžaduje suggestedDose. G2 pozná přítomností iobStrop nebo událostí kind=cap s G2. Absolutní strop vezme z **poslední** cap události G_abs_cap. Jeho toU předá textovému callbacku jako celé číslo nebo jedno desetinné místo; při null jako ?. Jiné druhy a stropy tento pomocný model ignoruje.

korekceRozpadText čísla nesčítá: sestaví popisky, odečítání absolutní hodnoty IOB a trend při abs>=0,05 U. Bez zásahu skončí zadaným celkem. Se stropy přidá G2, pak absolutní strop a nakonec serverový vysledek. Mezivýsledek před G2 je skrytý do odkrytí; při samotném absolutním stropu zůstává vidět. Všechny dávkové složky vypisuje na jedno místo.

Rozporná přímo vytvořená data mohou dát aritmeticky nesouhlasící text. Helper není ověřovač rovnice a klinickou správnost z textu nelze vyvozovat.

## Dva historické souhrny

HistoryInfo uvnitř návrhu má navíc průměrný vrchol glykémie, čas do vrcholu a TAR. nevyhodnoceno vrací true při neznámém procentu úspěchu nebo známém evaluated<=0. Známých 0 % s evaluated>0 znamená vyhodnocenou nulovou úspěšnost.

MealHistoryResponse z GET má ID a počty protokolů, úspěšnost a rozdělení vyhodnoceno/nelze posoudit. Nemá jednotlivé záznamy, graf ani tento getter. Místní seznam výskytů karty načítá jiná cesta z DAO; serverový souhrn a seznam telefonu se nesmějí zaměňovat.

## Doložení a meze

Kontroly pokrývají všechny operace klienta, payloady včetně nul a UTC, časovou hranici platnosti, typové chyby a kompatibilitu, větve ISF, nulu, stropy, korekční rovnici, pero a neznámou úspěšnost. První běh 156/158 obsahoval dvě chybně typované syntetické prázdné mapy. Po opravě pouze fixture na Map<String,dynamic> proběhl konečný běh 158/158; první důkaz zůstal uložený a nepočítá se podruhé.

Přímé konstruktory dovolují neúplné a rozporné modely. Kontroly těchto mezí slouží k přesnému popisu odpovědnosti vrstev, nikoli jako tvrzení o chybné současné léčbě nebo o datech reálného uživatele. Řídicí průchod má navazující samostatnou úplnou revizi; celá vizuální karta má rovněž [samostatný výklad](karta-navrhu.md).

Celý [řídicí průchod Cubitu](kalkulacka-rizeni.md) už doplňuje 55karet a118kontrol. Dokládá, kde se jednotlivé blokace uplatní, jak se volí měření a jak se znovu kontrolují vstupy při potvrzení.
