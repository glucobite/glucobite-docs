# Garmin CIQ: přenos, historie a aktuální údaje

[Technická dokumentace](README.md) · [Widget a jeho fronta](garmin-widget.md) · [Párování na serveru](garmin-parovani-server.md) · [API](../api/operace/garmin_ciq.md) · [Reference přenosu](../reference/backend/garmin-ciq-prenos.md)

Server přijímá z hodinek fyziologické a pohybové metriky a opačným směrem jim poskytuje glykémii, aktivní inzulin a statistiky. Tyto směry mají různé zdroje i časy: přijatý tep není CGM, poslední síťový kontakt není nové měření a čas poslední dávky není čas stažení IOB. Hodinky slouží jako displej; tyto operace nevyvolávají alarm ani nepočítají doporučenou dávku.

## Přehled operací a úložišť

| Operace pod /api/v1/garmin-ciq | Účel | Hlavní účinek |
|---|---|---|
| POST /data | Kompatibilní push tepu, Body Battery, stresu, kroků | Upsert do garmin_realtime_readings a commit |
| POST /batch | Současný přenos až 200 vzorků a 20 aktivit | Raw vzorky, kompatibilní kopie, aktivity, kontakt/verze zařízení; potom potvrzení |
| GET /latest | Poslední metriky pro přihlášený telefon | Čtení čtyř historických metrik a sedmi dalších metrik |
| GET /history | Řádky pro grafy telefonu | Čtení kompatibilní tabulky za 1–168 hodin, výchozí 24 |
| GET /current | Glykémie a doplňky pro hodinky | Výpočet z podkladů účtu; může zapsat poslední kontakt tokenu |
| POST /unpair | Odvolání vlastního přístupu hodinek | Revokace jti ověřeného volajícího a commit |

Párovací operace popisuje [samostatný protokol](garmin-parovani-server.md). Zdejší get_device_context nejprve předává token společné autentizační službě s povolením device tokenů a až potom čte jeho ověřené claimy. Nepřidává další vlastní požadavek na konkrétní device_type. Skutečnou přijatelnost uživatelského či device tokenu určuje společná autentizační vrstva; izolovaná kontrola pořadí ji nenahrazuje.

V běžném spárovaném přístupu má device_id z tokenu přednost před hodnotou v těle. Starší token bez tohoto claimu použije ID z těla, případně zástupné legacy. Identita se zkrátí na 64 znaků, ale netrimuje. Je to jiná konstanta než legacy-app označující starý směr párování.

| Tabulka | Co představuje | Jedinečný klíč |
|---|---|---|
| garmin_ciq_samples | Jednotlivé metriky s vlastními časy a desetinnou hodnotou | účet, instalace, metrika, timestamp |
| garmin_realtime_readings | Kompatibilní čtyřsloupcová kopie pro staré klienty, grafy a další čtenáře | účet, timestamp; bez instalace |
| garmin_activities | Interval dokončené aktivity, sport, volitelně podtyp a vzdálenost | účet, instalace, started_at |

Raw vzorky dvou instalací jsou oddělené. Kompatibilní kopie na stejném účtu a čase se může sloučit napříč instalacemi. Výstup latest/history tedy není výběrem konkrétních hodinek.

## Co znamená jeden vzorek

V metrics je název metriky a seznam dvojic [Unix sekundy, hodnota]. Timestamp je čas příslušného měření nebo odečtení denního čítače, ne automaticky čas odeslání dávky. Příjem povoluje body od now−48 hodin do now+10 minut včetně. Budoucí tolerance chrání před menším rozdílem hodin, nezaručuje, že každý přijatý čas leží v minulosti.

| Klíč | Význam / jednotka | Přijímací rozsah | Druh dashboardu |
|---|---|---|---|
| heart_rate | Tep, bpm | 20–250 | sample |
| body_battery | Body Battery, skóre | 0–100 | sample |
| stress | Stres, skóre | 0–100 | sample |
| steps | Denní kroky | 0–200 000 | day_total |
| resting_heart_rate | Klidový tep zprůměrovaný Garminem, bpm | 25–120 | avg_7d |
| calories | Denní energie, kcal | 0–30 000 | day_total |
| floors | Denní vystoupaná patra | 0–2 000 | day_total |
| active_minutes | Denní aktivní minuty | 0–1 440 | day_total |
| respiration | Dechová frekvence, dechů/min | 2–60 | sample |
| spo2 | SpO₂, % | 50–100 | sample |
| distance | Denní vzdálenost, m | 0–1 000 000 | day_total |

Tyto rozsahy jsou softwarem přijímané hodnoty, nikoli doporučené zdravotní cíle nebo meze normálního zdravotního stavu. Null znamená nepřítomnost údaje; například 0 kroků nebo stres 0 je jiný stav.

Význam klidového tepu ověřuje přímo dokumentace Garminu: averageRestingHeartRate je sedmidenní průměr v bpm a při nedostatku dat může chybět. Není to minimum denního tepu ani uživatelem ručně nastavené restingHeartRate. [Garmin Profile](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile/Profile.html#averageRestingHeartRate-var).

Jednotky vzdálenosti na straně Garminu závisí na zdroji: UserActivity.distance u dokončené aktivity je v metrech, zatímco ActivityMonitor.Info.distance pro dnešní součet je v centimetrech. Serverový kontrakt GlucoBite očekává metry; převod denního čítače musí provést widget. [Garmin UserActivity](https://developer.garmin.com/connect-iq/api-docs/Toybox/UserProfile/UserActivity.html#distance-var), [Garmin ActivityMonitor.Info](https://developer.garmin.com/connect-iq/api-docs/Toybox/ActivityMonitor/Info.html#distance-var). Ověřeno v primárních podkladech 18. října 2026.

## Přijetí, odmítnutí a opakování dávky

Handler před zápisem odmítne celou dávku nad 200 vzorků nebo nad 20 aktivit odpovědí 400 batch_too_large / too_many_activities. Do počtu vzorků zahrnuje položky seznamů i u neznámých metrik. Prázdná dávka je povolená; zmínka no_metrics ve starém deklarovaném popisu není vykonávanou odmítací větví.

metrics musí být slovník podle Pydantic schématu, ale jeho hodnoty jsou úmyslně volné Any. Parser potom rozlišuje malformed, unknown_metric, stale_sample, future_sample a out_of_range. Běžně se zahodí jen vadný bod a ostatní pokračují. Převod float odmítne NaN/nekonečnou hodnotu následným porovnáním rozsahu, ale nezakazuje boolean — například true u kroků projde jako 1. Samotný parser nemá limit počtu; ten je odpovědností handleru.

V jedné dávce vyhrává první platná dvojice metrika/čas, další se přičítají k duplicates. Databázový INSERT DO NOTHING RETURNING zachová první uloženou raw hodnotu a accepted počítá jen skutečně vložené řádky. duplicates = počet zpracovaných unikátních bodů − accepted + opakování uvnitř dávky. Stejný klíč proto nevytvoří další raw řádek.

**Kompatibilní kopie má jiné pravidlo.** Zrcadlení zpracuje všechny parsované body včetně těch, které už raw tabulka má. Pro stejné user_id/timestamp použije COALESCE(nové,staré): nové neprázdné číslo vyhrává. Izolovaný průchod poslal nejprve tep 72 a potom 75 se stejným klíčem; raw zůstal 72, dávka hlásila duplicates=1, ale kompatibilní kopie používaná latest měla 75 (FIND-D3-591). Idempotence počtu řádků tedy není zárukou neměnnosti všech kopií při odlišné opakované hodnotě.

Čtyři kopírované metriky se zaokrouhlují na celé číslo; ostatní metriky se do kompatibilní tabulky nezapisují. Pozdější částečný push nepřepíše existující číslo na null. Stejné pravidlo používá stará cesta /data, která však nemá batch rozsahy ani stáří: kladný timestamp převede, chybějící/nekladný nahradí aktuálním časem. Nejde proto o rovnocenně validovaný druhý vstup.

## Aktivity jako intervaly

Aktivita vyžaduje start_ts, sport a platné trvání. duration_s má přednost; jen pokud chybí, dopočítá se rozdíl end_ts−start_ts. Celé sekundy vznikají odseknutím desetinné části, přijímá se 60 až 86 400 včetně. Výsledný konec se vždy znovu sestaví start+duration. Rozpor zaslaného end_ts s přítomnou délkou se nevyhodnocuje.

Povolené stáří začátku je 30 dní, budoucí tolerance deset minut. Tato kontrola se týká začátku, nikoli odvozeného konce. Označení „dokončená aktivita“ tedy vyjadřuje zamýšlený vstup widgetu; samotný server může přijmout interval končící v budoucnu. Sport/subsport se převádí na int 0–255, boolean je zde odmítnut. Nejde o ověření každého čísla proti konkrétnímu seznamu sportů Garminu.

distance_m je volitelná kladná celočíselná vzdálenost. Při průměru nad 30 m/s se ponechá aktivita, ale vzdálenost se zahodí a přibude activity_distance_dropped. Rovnost 30 m/s je přijatelná. Absence či nulová číselná vzdálenost sama není chybou intervalu.

Dva stejné začátky v jedné dávce sloučí parser opačně než vzorky: poslední položka vyhrává a activity_dup_in_batch se objeví v rejected. Není zahrnuta v activities_duplicates, které se odvozují od existujících databázových řádků. Při konfliktu v DB se změní sport, konec a délka. Nové neprázdné sub_sport/distance_m mohou přepsat staré neprázdné hodnoty; nové null je zachová. Starší komentář ORM zjednodušující změnu na „jen null→hodnota“ není úplným popisem vykonávaného COALESCE.

Nález FIND-D3-590 vymezuje výjimku z izolace vadných položek: pomocníci pro enum, délku a vzdálenost nechytají OverflowError. Například validní JSON text duration_s="1e400" se převede na nekonečné float a následné int vyvolá výjimku. Původní handler ji při parsování nechytí, takže nevznikne běžný záznam rejected a může selhat celá dávka. Přímá výjimka byla reprodukována bez HTTP serveru; finální síťový status nebyl tímto testem měřen.

## Transakce a kurzory

Vzorky a kompatibilní kopie se zapisují v hlavní transakci. Zápis aktivit používá vnořenou transakci/savepoint, aby jeho selhání mohlo vrátit jen tuto část a zachovat vzorky. Samotné try/except by u PostgreSQL nestačilo. Při chybě aktivity se vrátí activity_write_failed podle počtu parsovaných aktivit. Odmítací čítač dohledu se volá už před zápisem; dodatečné activity_write_failed do něj v tomto místě není znovu zaznamenáno.

Potom se při přítomném jti aktualizuje poslední kontakt/verze widgetu a provede commit. Teprve po něm se čtou kurzory a skládá current. Chyba přiloženého current se zachytí a vrátí current:null; vzorky už byly commitnuté. Chyba hlavního dotazu kurzoru chráněná není. Ani neúspěšné doručení odpovědi tedy neznamená, že dávka nebyla uložena.

cursor mapuje známé vyžádané metriky na nejvyšší uložený timestamp právě tohoto účtu a instalace. activity znamená nejvyšší started_at aktivity. Hodnoty jsou celé Unix sekundy, bez omezení na čerstvé okno. Chybějící klíč znamená chybějící potvrzený podklad, nikoli nulu epochy. Metrika může vrátit dosavadní kurzor, i když aktuální dávka obsahovala jen neplatné body.

Aktivity mají před upsertem samostatný SELECT existujících začátků pro výpočet accepted/duplicates. Unikátní klíč chrání počet řádků; přesnost těchto dvou počtů při současných requestech nebyla doložena testem PostgreSQL. SQLite kontroly níže jsou postupné.

## Poslední hodnoty a historie v telefonu

/latest hledá každou ze čtyř historických metrik samostatně v posledních 48 hodinách. Plochá pole mají jeden společný timestamp nejnovější metriky a metriky starší o více než 60 minut vynechají. Podrobnější metrics obsahuje jednotlivé časy. dashboard_metrics přidává všech jedenáct klíčů s value, measured_at, age_seconds, unit a kind; dashboard_metrics_as_of je čas sestavení přehledu, nikoli čas měření všech metrik.

U sedmi dalších metrik se nejprve hledá maximum času a potom hodnota pro každou metriku zvlášť. Při stejném čase dvou instalací rozhodne vyšší ID zápisu. Čas nemá horní mez; věk budoucího přijatého vzorku se omezí zdola nulou. Kind day_total sám neprovádí kontrolu, že záznam patří k dnešnímu místnímu dni. Čtenář musí použít jeho skutečný čas.

Pokud čtyři historické metriky v okně nejsou, server sáhne po jediném nejnovějším kompatibilním řádku i starším než 48 hodin. Přizná starý čas a nevytváří nové měření. Pokud není vůbec žádný kompatibilní řádek, vrací 404 ještě před čtením sedmi dalších metrik. Samotná čerstvá respirace v raw samples tedy nestačí k úspěchu /latest; tento okraj byl reprodukován (FIND-D3-592).

/history vrací řádky kompatibilní tabulky od nyní UTC−hours včetně, vzestupně; hours je 1–168 hodin, výchozí 24. Nepovinné metric=heart_rate|body_battery|stress|steps ponechá jen řádky, ve kterých příslušný sloupec není NULL. Nula je skutečná hodnota a zůstává. Ostatní pole odpovědi se filtrem neodstraňují; například stress=0 se vrátí a vedlejší heart_rate může být null. Vynechání metric zachovává původní dotaz. Současný mobilní GarminDashboardPage._fetchGarminHistory posílá pouze hours a tuto nefiltrovanou větev používá. FastAPI odmítá jinou nebo prázdnou hodnotu metric odpovědí 422. Handler nemá omezení horního času, stránkování, filtr instalace ani sjednocení do stejně hustých bodů. Nevrací všech jedenáct metrik. Graf nemá null vydávat za nuly. [Přesný kontrakt a syntetický příklad](../api/operace/garmin_ciq.md#api-33215443e13e51a8) · [Reference handleru](../reference/backend/garmin-ciq-prenos.md#symbol-f9b2a6ad524a36cb).

## Aktuální glykémie a IOB na hodinkách

build_current_payload je společná funkce pro /current i current v odpovědi /batch. Celé tělo se znovu sestavuje, nepoužívá vlastní cache. Výběr CGM používá repository a arbitráž zdrojů jako dashboard. Bez použitelného vybraného měření funkce vrací None: samostatná cesta odpoví 204, dávka current:null. Není to glykémie 0 ani samostatná odpověď pouze s IOB.

Glykémie je zastaralá až při stáří větším než 15 minut; přesně 15 minut ještě stale=false. measured_ago_s jsou nezáporné celé sekundy. Server tímto příznakem neprovádí místní pravidlo widgetu pro skrytí po hodině; to vysvětluje [uživatelská příručka](../uzivatel/garmin-widget.md).

Jednotka vychází ze synchronizovaných appsettings.glucose_unit. mg/dl nebo mgdl po oříznutí a změně velikosti písmen znamená mg/dL; vše ostatní či chyba čtení vede k mmol/L. Glykémie, cílové meze a statistický průměr se převádějí společně: mg/dL = round(mmol/L×18), jinak jedno desetinné místo. Hodinky nedostávají mix dvou jednotek. Místní změna v telefonu ještě neodeslaná serveru se zde nemůže projevit.

Trend vybere poslední tři převoditelné body téhož zdroje, seřadí je a použije rozdíl prvního/posledního dělený minutami. Prostřední bod splní počet, ale do sklonu přímo nevstupuje. Potřebuje alespoň tři a kladný rozestup. Hraniční testy jsou přísné: nad 0,17 mmol/l/min rising_fast, nad 0,06 rising, pod −0,17 falling_fast, pod −0,06 falling; ostatní flat. Chybějící zdroj nebo nedostatek bodů znamená unknown. Helper sám neomezuje maximální rozestup ani konečnost, spoléhá také na upstream data. Nejde o předpověď budoucího vývoje.

Statistiky používají cgm_window_stats a sdílená pravidla pásem a kvality, nikoli druhý výpočet v routeru. Tato shoda neznamená automaticky stejné číslo jako každá sekce lékařského reportu: posuvné okno, výběr bodů a bodové versus časové vážení jsou popsány v [knihovně statistik](cgm-statistiky-knihovna.md). Rozklad tvoří below+tir+tar; tbr používá pevný práh a do osobního rozkladu se nemá zaměňovat. stats:null může znamenat nedostatek dat i zachycenou chybu výpočtu. Není to soubor nul.

IOB přichází ze serverové služby kalkulačky se zvolenými osobními parametry; jejich ContextVar se resetuje ve finally. Při nedostupnosti parametrů se zkusí náhradní výpočet. Samotný výpočet zde nebyl nahrazen novým vzorcem ani klinicky ověřován; podrobnosti jsou v [dokumentaci IOB](../medicina/iob.md) a [parametrech](iob-parametry.md).

Pole iob_measured_ago_s je stáří nejnovější známé neodstraněné nepriming dávky nejvýše do now, bez filtru konkrétního typu inzulinu nebo DIA. Není to čas stažení výpočtu ani úplnost synchronizace. Pokud výpočet IOB uspěje a až dotaz na tento věk selže, iob_u může zůstat vyplněné a věk bude null. Chyba IOB sama nemusí skrýt glykémii.

Dílčí zachytávání výjimek není úplnou obnovou databázové transakce: builder při chybě čtení jednotky, statistik nebo parametrů neprovádí rollback. Samostatný /current po builderu ještě může provést touch_last_seen a commit. Bez testu skutečné PostgreSQL chyby proto nelze tvrdit, že každý případ degradace skončí úspěšnou HTTP odpovědí.

## Volitelná řada a delta pro ciferník

Zdroj přidává GARMIN_CIFERNIK_DATA s výchozí true. Při zapnutí společný builder doplní deltu proti měření téhož zdroje přibližně před pěti minutami a 36 pětiminutových oken. [Přesný algoritmus a limit dotazu](garmin-cifernik-server.md) vysvětlují i mezery při společném limitu 200, volbu při shodných časech a chybovou degradaci. Tato nová větev je před statistikami/IOB; její výjimka nastaví oba doplňky na null. Nasazení této přezkoumané větve backendu 1.44.0 nově dokládá datovaný projektový záznam; vlastní živý HTTP tok, hodnotu .env a přenos na hodinky tato zdrojová kontrola neprováděla.

## Odpojení a platnost podkladů

/unpair odvolává jti z ověřeného tokenu vlastního volajícího, commitne a vrátí unpaired s revoked. Tělo s cizím ID nepřijímá. Revoked=false není totožné se síťovou chybou; může jít o token bez evidovaného jti. Již odvolaný token může při opakování skončit na autentizaci 401. Při nedoručeném požadavku samotný místní výmaz tokenu neprokazuje serverové odvolání. [Postup pro uživatele](../uzivatel/garmin-parovani.md).

Git dokládá rozšíření o raw vzorky/aktivity a skutečný klidový tep v 8f6eb1ba dne 27. srpna; statistiky/odvolání v baf5887b téhož dne; společné current v dávce v d00db6d6 dne 30. srpna; evidenci verze widgetu v 316461f3 dne 8. září a savepoint aktivit v d46f5dd5 téhož dne. Pozdější c66a8438 zahrnuje dashboard metriky a 78bd6f74 dne 2. října osobní parametry IOB. Datum komentáře se nemusí rovnat datu commitu. Stav skutečných vydání uvádí [evidence](../zmeny/vydani.md).

Současný router má 61 dohledatelných definic: 18 párovacích, 38 definic této reference a pět nových definic serverového grafu/delty. Úplnost vlastního routeru neznamená automaticky celý přezkum všech volaných služeb. 142/142 kontrol vykonalo původní definice a tři původní ORM modely nad SQLite v paměti. SQL bylo současně přeloženo pro PostgreSQL, ale nebylo na ní spuštěno. Profil, nastavení a dávky měly úzké syntetické tabulky; autentizace, podpis, tokenová evidence, arbitráž, CGM repository, statistiky a IOB byly označené náhrady.

Nové změněné definice doplňuje [64 izolovaných případů řady a delty](garmin-cifernik-server.md#co-bylo-skutečně-ověřeno), včetně čtyř původního repository SQL a jednoho složení grafu. Žádný běh neprováděl živý server, síť, skutečnou databázi, hodinky nebo pacientský scénář.

Na přijaté vzorky navazují [denní souhrny Garminu](garmin-denni-souhrny.md). Kapitola vysvětluje jiné zacházení s nulovým stresem, sedmidenní klidový tep, historii více zdrojů a hranice inkrementálního přepočtu.

## Samostatné stáří posledního bolusu

Společný builder přidává `last_bolus_ago_s` pro poslední způsobilý rychlý inzulín. Původní `iob_measured_ago_s` dál bere všechny typy dávek. [Přesný průchod](garmin-posledni-bolus.md) vysvětluje SQL filtr, chybějící hodnotu, platnou nulu a hranice Python versus databázové chyby. Změna se používá shodně pro GET current i přiložené current po batch.

Klientskou polovinu doplňuje [samostatný výklad 35 deklarací sběru, fronty a kurzorů](garmin-sber-fronta-kurzory.md). Serverové okno stáří ani počty accepted neznamenají, že widget načetl všechny historické body; příjem, lokální ořez a odebrání pending prefixu mají vlastní pravidla.

[Hodinková orchestrace aktivit a pozadí](garmin-aktivity-pozadi.md#batch-odpoved) vysvětluje přebírání batch výsledku, přiložené current a rozdíl last_sync/last_send_ok. Serverový commit, lokální úklid a dostupnost displeje mají oddělené důkazní meze.
