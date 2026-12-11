# Model A: registry, výpočet a sběr nanečisto

[Migrační původ šesti shadow kotev 0094](migrace-korekce-idempotence-a-kotvy.md) nepředstavuje nový výběr zdroje nebo doplnění reality; staré NULL se nebackfillují.

[Technická příručka](README.md) · [Matematická karta](../medicina/model-a.md) · [Datový model](data/dohled.md) · [Dohledové metriky](../dohled/metriky-modelu.md)

Vlastník: backend a výzkum. Platnost: [snímek V1](../zmeny/vydani.md). Kód byl čten staticky; produkční databáze ani skutečné modelové váhy se při této dokumentační kontrole neotevírají. Zápisy popsané dále provádí aplikace ve své běžící instalaci, nikoli dokumentační běh.

## Složení a tok

`cgm_data_contract` připraví měření, vybere kotvu a později vytváří label. `model_a_features` sestaví 18 příznaků. `model_service` načte LightGBM a vrátí bod/interval nebo nedostupnost. `model_shadow_service` koordinuje pokusy, ochrany a zápisy. `tasks/model_shadow_sync` plánuje práci. `model_registry` a `artifact_io` vytvářejí ověřovaný balík artefaktů pro výzkumné předání; jeho vytvoření samo nezapíná model.

Při přípravě se zdroj ořízne a převede na malá písmena; `_source_family` následně rozpoznává prefixy libre, dexcom a syai, jiné názvy zachovává. Například syai_app dostane rodinu syai. To není whitelist příjmu ani důkaz dostupnosti dat: mobilní katalog mapuje přesně syai_app a má samostatné ID syai. Source a sensor_key nadále určují session, společná rodina neslučuje různé názvy zdroje. Na cestě kotva→label používá ContractConfig pouze pro přesnou rodinu libre výchozí mez 16min, pro Syai/Dexcom/ostatní10min; nejde o interpolaci ani o záruku kadence konkrétního senzoru. [Rozlišení katalogu, rodiny a živosti](priority-zdroju.md#katalog-rodina-zivost) a [přesný helper](../reference/backend/model-a.md#symbol-7aaf39fd987a23f0) zachovávají tyto hranice. Samotné rozpoznání Syai nemění nastavení modelu, váhy ani aktivaci výpočtu.

Sběr používá `model_a_shadow_predictions`; nesmí se zaměnit s historickou dávkou, návrhem kalkulačky nebo notifikací. Tabulka rozlišuje zdroj spouštěcího měření `sensor_source` a skutečný zdroj kotvy `anchor_source`. Dva zdroje mohou v témže čase vyvolat dva řádky se stejnou predikcí, protože společný kontrakt vybere tutéž kotvu.

## Balík a kontrola jeho identity

`stage_bundle` přijímá kořen registru, manifest a neprázdnou mapu jméno → bytes. Odmítá absolutní, skryté a víceúrovňové názvy artefaktů. Modelové ID odpovídá vzoru malých písmen/číslic s tečkou, podtržítkem a pomlčkou, délka 3–80 znaků, první znak písmeno nebo číslice. Do manifestu doplní schéma registru, SHA každého artefaktu a vždy `serving_approved=False`.

Manifest musí obsahovat identitu modelu, verzi kontraktu a příznaků včetně přesného pořadí, otisky datasetu a rozdělení, datum tréninku, metriky a kalibraci. U dvou vstupních otisků se kontroluje jen prefix `sha256:`, nikoli celý formát digestu nebo existence datasetu. Kontrola přítomnosti metrik není jejich odborné posouzení.

Existující modelové ID lze zopakovat jen s byte-identickým manifestem a shodnými předanými artefakty; jinak nastane `FileExistsError`. Jednotlivé soubory se zapisují přes dočasný soubor, fsync, až osm pokusů o nahrazení a následné přečtení. Původní soubor může mít záložní kopii. Nejde o atomickou transakci přes celý balík: chyba uprostřed může ponechat část souborů, manifest se zapisuje poslední. Shodná data se nepřepisují. Pevná jména dočasných souborů nejsou zámkem proti souběžným zapisovatelům stejného cíle.

Loader `LightGbmPredictorBundle.from_directory` standardně vyžaduje `serving_approved is True`. Ověřuje SHA položek uvedených v `artifact_sha256`, načte bodový a šest kvantilových modelů a kalibraci. Aktuální loader nevyžaduje, aby mapa SHA vůbec existovala, ani nezaručuje pokrytí každého načítaného souboru touto mapou. S cestami v manifestu zachází jako s důvěryhodným lokálním vstupem. Není to ověřování podpisu nebo oprávnění autora balíku.

## Co konfigurace skutečně mění

| Klíč | Výchozí hodnota a účinnost |
|---|---|
| `MODEL_SHADOW_ENABLED` | `False` v Settings; plánovač čte hodnotu objektu při každém tiku. Změna souboru `.env` sama tento objekt automaticky nenačte znovu. Vypnutý tik také vymaže místní stav automatického zastavení. |
| `MODEL_SHADOW_USER_ID` | `None`; účet pro interní sběr a jednotlivé dohledové pohledy. Bez cíle enabled tik přeskočí pracovní sessions; nejde o fallback na účet 1. |
| `MODEL_A_REGISTRY_ROOT` | Odvozené `data/model-registry` podle umístění backendu. Čte se při prvním úspěšném vytvoření cache služby. Vlastní instalace potřebuje vlastní cestu a práva. |
| `MODEL_A_MODEL_ID` | `model-a-azt1d-v13-shadow`; spojí se s kořenem registru. Není zde stejná validace ID jako ve stagingu. |
| `MODEL_A_MAXIMUM_INTERVAL_WIDTH_MMOL` | `5.0`, převod přes `float`; mez šířky až po zahrnutí bodu do intervalu. Neplatný text vyvolá chybu; NaN/nekonečno konstruktor explicitně neodmítá. |

Poslední tři položky čte přímo `os.environ`, nejsou poli hlavního Settings. Služba je uložena v `lru_cache(maxsize=1)`; úspěšně načtené váhy a konfigurace zůstanou v procesu do vyprázdnění cache či restartu. Selhání při prvním načtení se jako úspěšný výsledek neukládá. Změna souborů registru sama neznamená nové váhy v běžícím procesu.

Jediný modulový vstup `infer` volá interní načtení s `require_serving_approved=False`. Tato výjimka umožňuje vyhodnocení neschváleného balíku nanečisto; manifest nemění. Izolace je doložena aktuálními volajícími. Samotný název funkce ani Python přístupová práva nezabrání budoucímu chybnému importu do jiné cesty.

## Jeden plánovací tik

Plánovač má interval 300 s a používá PostgreSQL advisory zámek. Neúspěch získání zámku znamená přeskočení práce; registr úlohy přesto dostane úspěšný tik s nulou. Při povolení běhu zavolá nejprve nové predikce a potom doplnění reality, každé ve vlastní session a vlastním zachycení výjimky. Selhání prvního kroku tedy nezablokuje druhý. Úspěch vnějšího tiku sám nezaručuje, že oba vnitřní kroky uspěly.

<a id="cilovy-ucet"></a>

### Cílový účet a nenastavený sběr

Plánovač nyní jednou za enabled tik vyřeší MODEL_SHADOW_USER_ID přes shadow_user_id() a totéž UID předá sběru i doplnění reality. Kódový default je None, nikoli účet 1. Bez nastavení se neotevřou jejich dvě pracovní sessions; po prvním INFO model_shadow.skipped s reason=shadow_user_not_configured další takové tiky mlčí. Příznak oznámení se smaže až při enabled tiku s UID. Vypnutí resetuje rollback runtime, ale tento příznak samo nemaže; nenastavený účet naopak rollback neresetuje.

Obě service metody mají user_id: Optional[int]=None. Pouze None přepne na konfiguraci, další None vrátí 0 před hodinami a datovými loadery. Explicitní 0 nebo záporné ID tuto větev nespustí; ani explicitní ani konfigurované číslo není potvrzením existujícího nebo povoleného účtu. Getter int konvertuje pouze konfigurovanou hodnotu; explicitní argument service nekonvertuje. [Konfigurace](../instalace/konfigurace-backendu.md#cfg-be-model-shadow-user-id) popisuje prázdný text a životnost settings.

Early skip není tvrzení o nulovém DB provozu celé smyčky: advisory lock je před _run_once a může otevřít spojení. record_success(processed=0) je evidence dokončení vnějšího tiku, nikoli sběru. Chyby obou pracovníků se zachycují odděleně; fill může běžet po běžné chybě predikce a jeho počet se do návratu tiku nezapočítává. Nová konfigurace nemění již přijaté rollback prahy, zdrojové rodiny ani schválení použití. Neprokazuje nasazení nebo spuštěný model.


Nové spouštěče se hledají nejvýše dvě hodiny zpět. Pro každý aktivní zdroj se vezme maximum jeho dosavadních `decision_at` a dvouhodinové dolní hranice; nový čas musí být **striktně větší**. Neberou se smazaná a kalibrační měření ani přesné zdroje `manual`/`mock`. SQL nevynucuje horní mez času `now`, takže vadná budoucí data nejsou touto podmínkou sama vyloučena.

Každý zdroj nabídne nejvýše 30 kandidátů; duplicity zdroj/čas se odstraní a celkových 30 míst se rozdělí střídavě podle setříděných názvů zdrojů. Po výběru se spouštěče seřadí časově. Historie sahá tři hodiny před nejstarší vybraný čas. Pro shodný čas rozhodnutí se model v jednom tiku zavolá jen jednou a výsledek se použije pro všechny jeho zdroje.

Zápis používá `ON CONFLICT DO NOTHING` na `(user_id, decision_at, sensor_source)` a commit. Návratový počet je počet připravených řádků, nikoli zjištěný počet skutečně vložených řádků po konfliktu. Pozdní řádek pod již uloženou časovou hranicí stejného zdroje se nepřepočítá; pomocné logování pouze sleduje některé pozdní příchody za posledních 15 minut.

## Timeout, nedostupnost a automatické zastavení

Model má limit čekání 2 s. Asynchronní funkce běží přes `wait_for`; synchronní ve výchozím executor vláknu. Vypršení čekání není důkaz ukončení již běžící synchronní práce ve vlákně. Výsledkem pro tento pokus je `model_timeout`; běžná výjimka vytvoří `model_error`. Chyba importu vstupu znamená `model_not_deployed`.

Automatické zastavení sleduje v paměti nejvýše **200 způsobilých pokusů**. Čtyři kontraktové důvody abstence ani `model_not_deployed` a `shadow_rolled_back` do okna nevstupují; timeout a vadný výstup v něm zůstávají jako neúspěch. Vlastní abstence modelu znamená, že byl vstup způsobilý, ale model odmítl vrátit číslo: přesný důvod `prediction_interval_too_wide` se u neúspěšného výsledku označí `model_abstain`. Po oříznutí se porovnává celý důvod, nikoli jeho podřetězec. Úspěšný `ok` zůstává úspěchem i při neobvyklém souběhu tohoto důvodu.

Od **30 položek celého okna** se vyhodnocují tři samostatné provozní podmínky:

| Podmínka zastavení | Jmenovatel a hranice |
|---|---|
| `availability` | `100 × počet ok / počet neabstenčních pokusů`, až když je neabstenčních pokusů alespoň **30**; při menším počtu je dostupnost `null` a tato podmínka se nevyhodnotí. Zastaví až hodnota **pod 95 %**. |
| `p95_latency` | Všechny známé latence v okně **včetně vlastní abstence**. p95 je prvek ve vzestupném pořadí `ceil(0,95 × n)`; zastaví až **nad 250 ms**. Bez známé latence je p95 `null`. |
| `model_abstain_rate` | `100 × počet model_abstain / počet všech položek okna`; zastaví až **nad 50 %**, i když ještě není 30 neabstenčních pokusů. |

Rovnost 95 %, 250 ms nebo 50 % sama příslušnou podmínku nespouští. Při souběhu se do `model_shadow.rollback_triggered` zapíší všechny splněné důvody v pořadí dostupnost, latence, abstence a nastaví se `rolled_back`. Log obsahuje také podíl a počet vlastní abstence a velikost okna. Helper z latencí odstraňuje pouze `None`: nula zůstává a konečnost ani libovolný typ zde znovu neověřuje; nesmí se mu přisuzovat úplná validace vadného ručně sestaveného výsledku.

Například **26 ok + 4 vlastní abstence** s krátkou latencí zastavení nespustí: pro dostupnost je teprve 26 neabstenčních pokusů a abstence tvoří 13,33 %. **14 ok + 16 abstencí** už překročí 50 % a zastavení spustí. **28 ok + 2 skutečná selhání** znamená 93,33% provozní dostupnost a zastavení. U **30 ok po 5 ms + 2 abstencí po 1 000 ms** je dostupnost 100 %, ale 31. řazená latence z 32 je 1 000 ms a spustí podmínku latence. Jsou to odvozené syntetické příklady pravidla, nikoli nově spuštěné testy aplikace.

**Zmrazené hodnocení M4 používá jiný účel a zachovává svůj jmenovatel.** `prediction_interval_too_wide` v něm zůstává způsobilým neúspěšným pokusem; 26 ok ze 30 proto dává 86,67 % M4 eligible dostupnosti, i když provozní pojistka model nezastaví. Nelze mezi těmito procenty zaměňovat názvy ani provozní pravidlo vydávat za nové klinické schválení. Přesné konstanty a úplný postup mají [karty provozní pojistky](../reference/backend/model-a.md#symbol-ad1b9ce4dfa3c886).

Další pokusy pak vracejí `shadow_rolled_back` bez modelu. Stav je místní procesu; není trvalý databázový zákaz ani změna příznaku Settings. Resetuje jej vypnutý tik nebo nový proces. Doplnění reality může pokračovat. Tato běhová ochrana nesleduje MAE, klinickou chybu nebo zhoršení proti persistenci.

Samostatný čistý `model_shadow.evaluate_rollback` umí navíc porovnat MAE a počty incidentů, ale tento obecný helper není totožný s právě popsaným aktivním mechanismem. Jeho pole `rollback_required` samo nic nevypíná; musí je použít volající.

## Doplnění reality a konec čekání

Při každém běhu se nejprve uzavře nejvýše 2 000 nevyřízených řádků s cílem **starším než 24 h**. Dostanou prázdnou realitu a čas ukončení, nikoli nulu. Potom se řeší nejvýše 60 nejnovějších cílů od `now−2 h` do `now−2 min` včetně a 20 starších od `now−24 h` včetně do `now−2 h` bez horní rovnosti. Čerstvé a starší pásmo se tím neblokují navzájem.

Výběr labelu používá uložené ID kotvy, zdroj, čas a hash klíče senzoru. Starší řádek bez identity kotvy se uzavře s `legacy_no_anchor`; abstence při původním rozhodnutí se uzavře s `source_abstained_at_decision`. Změněná či dočasně nenalezená kotva zůstává čekající do dalšího běhu nebo terminálního stáří. Přesný cíl musí být 30 minut po rozhodnutí, jinak `target_mismatch`. Chyba jednoho řádku se zaloguje a nezastaví ostatní.

`actual_filled_at` znamená vyřízení, ne nutně existenci `actual_cgm`. Metriky proto musí filtrovat skutečně dostupné páry. Důvody se doplňují oddělovačem; pomocné zkrácení má 255 znaků, hromadné SQL uzavření připojuje `|no_label` samostatně.

## Interní HTTP čtení

`GET /api/model-shadow/recent?days=7` má vlastní kontrolu `X-API-Key` proti `STATUS_API_KEY` a při chybějícím serverovém či klientském klíči vrací 401 `invalid_api_key`. Rozsah `days` je 1–90; chybný parametr vrací validační 422. Nejde o uživatelský JWT endpoint a nemá prefix `/api/v1`.

Výsledek 200 obsahuje nejvýše 5 000 řádků pevného účtu, sestupně podle `decision_at`, a souhrn **jen těchto vrácených řádků**. Bez stránkování nebo údaje o celkovém počtu nelze limitovaný souhrn pokládat za celý zadaný časový úsek. `availability_pct` zde dělí počet přesných stavů `ok` všemi vrácenými řádky, nikoli způsobilým jmenovatelem ochrany. MAE se počítá jen z `ok` s predikcí i skutečností. Prázdná množina má `count=0`, procento a MAE `null`.

Operace provádí jen SELECT, lze ji opakovat, ale časové okno je klouzavé a data se mezitím mohou doplnit. API samo nedeklaruje cache ani zvláštní rate limit v tomto handleru. Vrací jednotlivé záznamy včetně časů; není to agregované rozhraní dohledu s potlačením malých skupin. Servisní klíč proto určuje jiný rozsah přístupu než pohled na dohledovou kartu.

[Reference kontraktu, výpočtu a sběru](../reference/backend/model-a.md) uvádí konkrétní signatury, účinky a volající.

Navazuje [přesný výklad M4 metrik](../medicina/model-a-hodnoceni.md) a [tvorba artefaktů](../vyvoj/model-a-artefakty.md).

Přínos senzorového kontextu zkoumá samostatný [experiment A-v2](../vyvoj/model-a-wearable.md). Jeho poslední doložený výsledek INCONCLUSIVE nemění zde popsaný běhový Model A.

[Diagnostika O146](../provoz/zpozdeni-kotvy-modelu-a.md) měří zaznamenané zpoždění kotvy. Existující SQL samo není doklad provedeného měření ani změny časové logiky modelu.

Aktualizace 15.10.: hlavní záznam O146 již obsahuje převzaté měření a rozhodnutí majitele **A — ponechat čas měření**. Podmínkou je uvádět typické zpoždění 2,5min a přeměřit jiný zdroj/offline provoz. [Výsledky a jejich meze](../provoz/zpozdeni-kotvy-modelu-a.md). Není to změna kódu ani M4 PASS.

Poslední kontrola M4 z 15. října ponechává model ve stínu. Dostatečný počet v celém Dexcom řezu není dostatečný počet v řezu pouze s kotvou; formální výstup je NOT_EVALUATED. Žádná nová runtime změna z této zprávy neplyne.

Doplňkovou dvojici mezí a její přesné pořadí kontroly popisuje [90% interval Modelu A](model-a-interval-90.md). Ukládání vyžaduje schéma 0103; nejde o zpětné doplnění starých řádků ani zapnutí uživatelské predikce.
