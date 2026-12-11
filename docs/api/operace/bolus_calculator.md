# API — bolus_calculator

[API rozcestník](../README.md) · [Datové kontrakty](../schema/README.md)

Tato reference vychází ze skutečné registrace tras, nikoli z odhadu prefixu podle jména souboru. Uvádí kontrakt a dohledatelné prováděcí větve. Všech sedm operací má níže lidský výklad podle aktuálních služeb a routeru. Celý router a schémata mají 181 izolovaných ASGI/Pydantic kontrol současné verze s výslovnými náhradami navazujících služeb; skutečné JWT, produkční middleware a účet se nevykonávaly. Z toho 75 kontrol ověřuje nové nebo změněné chování U12.

<a id="api-77317cd2321dbd86"></a>
## POST `/api/v1/bolus-calculator/suggest`

**ID:** API-77317cd2321dbd86. Přihlášenému účtu vytvoří návrh k jídlu nebo konkrétní stav bez čísla. Handler `routers.bolus_calculator.suggest` používá get_current_user, databázovou závislost a načtení efektivních parametrů IOB. Volá jej mobilní kalkulačka. Statický starší popisek OpenAPI o „11 guardrailech G1–G11“ není úplný seznam dnešních pravidel; rozhodující je [současný průchod](../../technika/bolus-navrh-jidla.md).

**Vstup:** povinné JSON tělo [SuggestRequest](../schema/SuggestRequest.md). Meal_id je celé číslo ≥0, portions skutečné množství a carbs_grams celkové sacharidy aktuální porce. Profilový limit sacharidů se kontroluje před výpočtem. U kladného meal_id se katalogová reference čte pouze pro vlastní předlohu. Pokud pro účet neexistuje, handler předá výpočtu i nabídce historie meal_id=0, pokračuje bez katalogových hodnot a přidá meal_not_found=true a lokalizované varování. Nedostupná vlastní a cizí předloha mají stejné chování; nevrací se její obsah. Nula je režim bez předlohy a případný uložený návrh používá NULL. Pro vlastní nalezenou předlohu nebo vstupní nulu je meal_not_found=false. Toto aditivní chování patří do zdrojového backendu 1.41.0; nasazení viz [vydání](../../zmeny/vydani.md).

**Čas a jednotky:** CGM mmol/l, IOB U, sacharidy g, rychlost mmol/l/min, čas CGM a poslední dávky s pásmem. Chybějící čas CGM není automaticky důkaz čerstvosti. Slovní trend není enum; samostatný krok ±0,5 U vyžaduje odpovídající řetězec i rychlost. UUID jídla slouží vazbám a upozorněním, nikoli deduplikaci požadavku.

**Odpověď 200:** JSON objekt bez pevného response modelu. Při úspěšném návratu handleru je vždy přidaný boolean meal_not_found; nepřítomnost v odpovědi staršího serveru se nesmí vydávat za nový doložený stav false. Běžná větev obsahuje suggestion_id, suggested_dose, primary_source, message/missing_inputs, příznaky nuly/stropu, MIDI a ICR větev, breakdown, iob_breakdown, dose_limited, historii, delayed_absorption, warnings a informace o porci/čerstvosti/IOB. Časné odpovědi mají užší sadu polí. Výzva k sacharidům vrací eat_carbs_instead a recommended_carbs_g, ale společný helper nevrací primary_source ani oba návrhy. Pole proto nesmějí být klientem považována za vždy přítomná.

**Katalog a chybějící gramy:** `catalog_carbs_grams` načtené pro vlastní předlohu se nedosazují za chybějící `carbs_grams`. Kladný konečný katalogový údaj pouze zvolí vysvětlení „sacharidy u jídla uložené jsou, ale do návrhu nepřišly“. Časná G7 má nadále null dávku, bez ID a missing_inputs carbs+meal_history. [Podrobné větve](../../technika/bolus-navrh-jidla.md#chybejici-sacharidy-a-vysvetleni).

**Bez čísla a nula:** suggested_dose=null není 0 U. Některé časné odmítavé odpovědi nemají nové ID; pozdní větev bez historie/ICR ID má a ukládá interní suggested_dose=0. ID samo není potvrzení použitelného návrhu. Běžná nula, G2 nula a výzva k sacharidům se rozlišují příznaky, nikoli samotným číslem.

**Doplňky routeru:** generated_at zachycuje čas před výpočtem, expires_at přidává pět minut. Upozorneni_korekce může při chybě být [], na_pero null, historie_nabidka null. Převod Na pero má vlastní krok a může být samostatně zapsán do již vytvořeného návrhu; nemění původní matematické suggested_dose. Zápis tohoto doplňku má vlastní commit a při chybě rollback. Nenulová dostupnost doplňku není podmínkou existence předchozího návrhu.

**Chyby:** schéma a profilový limit používají 422; profilový nadlimit má detail.error=carbs_over_user_limit, field=carbs_grams, zadané číslo a limit_g. Společná autentizace a závislost parametrů IOB mohou požadavek ukončit před handlerem. Nezachycená chyba hlavní služby/SQL není překládána na chybějící návrh. Úspěch HTTP 200 neznamená přijetí plánu ani zaznamenání injekce.

Při nedostupných parametrech IOB dependency vrací 503 s `detail.kod=iob_parametry_nedostupne` a zprávou „Nastavení aktivního inzulinu se nepodařilo načíst — návrh dávky teď nespočítám. Zkuste to prosím za chvíli.“ Validátory porcí a sacharidů nyní vykají; jejich kódy a meze zůstávají stejné. [50 cílených kontrol textové změny](../../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023) nepřičítá znovu předchozí širší sady.

**Účinky a opakování:** hlavní služba může vytvořit BolusSuggestion a commitnout; opakovaný požadavek vytvoří další ID. Není tu stránkování ani cache odpovědi. Syntetický běh s 50 g, ICR 10 g/U, cílovou CGM, IOB0 a bez historie vrací hlavní ICR 5 U. Bez historie i ICR vrátí null, ale může uložit interní nulu. Skutečný profil určuje ICR, klient jej v těle této operace neposílá.

**Ověření:** 98 izolovaných kontrol původní služby a SQL/ORM; současný router dále 181 kontrol se službou nahrazenou řízenou odpovědí. [Meze ověření U12](../../vyvoj/overeni-dokumentace.md#overeni-u12-bolus-potraviny). Plné HTTP middleware, PostgreSQL souběh a telefon nebyly při tvorbě dokumentace vykonány. [Rozhodovací karta](../../medicina/vyber-navrhu-jidla.md) · [Ověření](../../vyvoj/overeni-dokumentace.md#overeni-bolus-navrh-jidla).

<a id="api-d43719309c2e7061"></a>
## GET `/api/v1/bolus-calculator/meal-history/{meal_id}`

**ID:** `API-d43719309c2e7061`. Čtecí přehled až 20 nejnovějších protokolů jednoho jídla.

**Vstup:** meal_id jako integer v cestě; bez těla, stránkování či query filtrů. Přihlášený účet se vždy přidá do SQL filtru. Neexistující nebo cizí ID jídla vrací prázdný přehled, nikoli 404.

**Odpověď 200:** meal_id, total_protocols, successful_count, success_rate_pct, evaluated, nelze_posoudit a items. Výběr vyžaduje outcome_evaluated=True, ale zahrnuje shared_bolus i success=False/None. Procento používá pouze success≠None. Prázdno má míru 0, jen neurčitá data null. Počty platí pro okno20, nikoli celý účet.

**Položka:** protocol_id, date=created_at v ISO, time_of_day, cgm_before, iob_before, bolus_total, peak_cgm, peak_time_min, tir_pct, success, success_score, shared_bolus. `time_of_day` je v současném kódu repozitáře (TZ-N3, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) určen z místního času pacienta při sestavení protokolu; starší protokoly mohou nést blok podle UTC. Bolus_total sčítá všechny bolus akce na desetinu. Není to pouze první způsobilá vlastní dávka pro kalkulačku.

**Účinky:** bez zápisu/cache; opakování čte případně změněný stav. Chyba typu amount v uložených actions se neřeší jako prázdná historie. Chyba integer cesty má frameworkovou 422.

**Klienti:** mobilní BolusApiClient a příslušná kalkulačka/historická karta. [Technický průchod](../../technika/bolus-potvrzeni-korekce.md) popisuje větve, přesné meze a transakce. 86 kontrol vykonalo původní služby s vymezenými nosiči; HTTP handlery, autentizace a middleware zde nebyly celé spuštěny.

<a id="api-168c723d0b8d861b"></a>
## POST `/api/v1/bolus-calculator/confirm`

**ID:** `API-168c723d0b8d861b`. Přijmout plán návrhu nebo doplnit jeho první později pozorovanou dávku.

**Vstup:** povinný JSON [ConfirmRequest](../schema/ConfirmRequest.md). Suggestion_id>0, konečné actual_dose0–100 U; volitelné meal_event_id a current_cgm/current_cgm_timestamp/current_iob. Pro první přijetí musí být všechna tři revalidační pole přítomná. CGM1–30 mmol/l, IOB0–50 U, timestamp aware. Rozsah actual_dose není doporučený léčebný rozsah.

**Přístup a závislosti:** autentizace, vlastní návrh, nastavení IOB přes dependency. Preferovaný CGM zdroj se načte z profilu, klient jej tímto tělem neurčuje. Nedostupná dependency IOB může vrátit 503 ještě před službou. Samotná služba má FOR UPDATE nad návrhem; celé chování PostgreSQL nebylo při tvorbě dokumentace testováno.

**Odpověď 200:** status=confirmed s override_amount; při opakování idempotent_replay=true. Nenalezený/cizí návrh má 200 se status=not_found. Chybové stavy expired, inputs_changed a revalidation_required mapuje handler na 409; neplatné schéma na 422. Databázové výjimky nejsou touto mapou pokryté.

**Pozorované podání:** je-li plán již přijatý a všechny tři revalidační údaje chybí, další actual_dose se jednou uloží jako observed_dose. Odpověď přidá observed_dose/observed_recorded. Novější konflikt první pozorování nepřepíše; původní plán actual_dose zůstává. Opakování s alespoň jedním revalidačním polem je pouze replay.

**Transakce:** po kontrolách se uloží plán a rozdíl; nepřijatý cizí meal_event se ignoruje. Vlastní event může spojit existující nepřiřazenou rapid dávku v okně−30 až+5min. Commit předchází následné přestavbě. Nevzniká nová injekce a ruční actual_dose se znovu neořezává doporučovacími capy.

**Klienti:** mobilní BolusApiClient a příslušná kalkulačka/historická karta. [Technický průchod](../../technika/bolus-potvrzeni-korekce.md) popisuje větve, přesné meze a transakce. 86 kontrol vykonalo původní služby s vymezenými nosiči; HTTP handlery, autentizace a middleware zde nebyly celé spuštěny.

<a id="api-b18a2746d3dacd16"></a>
## POST `/api/v1/bolus-calculator/korekce`

**ID:** `API-b18a2746d3dacd16`. Vytvořit samostatný návrh korekce bez jídla.

**Vstup:** povinný [KorekceRequest](../schema/KorekceRequest.md), autentizace a účinné IOB parametry. Glykémie je povinná; klientské IOB má default 0, trend stable a rychlost 0. Čerstvost/čas a diagnostika klientských dávek jsou samostatná pole. Jazyk určuje společný resolver z profilu/požadavku.

**Odpověď 200:** stav davka/nula/na_strope/hypo nebo smesny_inzulin/nevim_cgm/nevim_iob/nevim_isf. Poslední čtyři vracejí null číslo a ID. Hypo ukládá 0 a údaj 15g; běžná nula, stropová nula a kladný návrh mají samostatné příznaky. Úspěšný HTTP status není důkazem dostupné dávky.

**Doplňky routeru:** generated_at před výpočtem a expires_at o 5 min později, upozorneni_korekce N1–N3 a na_pero. Číselná pole odpovědi zůstávají JSON čísla s tečkou. České texty `korekce.*` a `bolus.*` (vysvětlení nuly, varování, popisky) mají v současném kódu repozitáře (N10, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); nasazeno s backendem 1.53.0 1. listopadu 2026 a obsaženo i v backendu 1.55.1, nasazeném 12. listopadu 2026, viz [evidence vydání](../../zmeny/vydani.md)) desetinnou čárku; výjimkou je text N3, viz [upozornění při korekci](../../technika/korekcni-upozorneni.md). Vstupní schéma a čtení čísel se nemění. Chyby těchto informačních doplňků se zachytí a nahradí prázdným seznamem/null. Případné pen_dose_u se dopisuje v další transakci; její selhání neodstraní předchozí návrh. Suggested_dose se tím nemění.

**Účinky:** číselné stavy uloží nový BolusSuggestion druhu korekce, bez meal_id. Není idempotentní klíč; opakované vytvoření přidá další návrh. Nezapisuje skutečný inzulin. Schéma má 422, dependency nastavení IOB může 503; chyby DB se mohou šířit.

**Klienti:** mobilní BolusApiClient a příslušná kalkulačka/historická karta. [Technický průchod](../../technika/bolus-potvrzeni-korekce.md) popisuje větve, přesné meze a transakce. 86 kontrol vykonalo původní služby s vymezenými nosiči; HTTP handlery, autentizace a middleware zde nebyly celé spuštěny.

<a id="api-3f894fa50d97eba2"></a>
## POST `/api/v1/bolus-calculator/strop-odkryt`

**ID:** `API-3f894fa50d97eba2`. Zaznamenat první odkrytí hodnoty před stropem pro analýzu.

**Vstup:** povinný [StropOdkrytRequest](../schema/StropOdkrytRequest.md), suggestion_id>0 a autentizace. Služba hledá pouze vlastní návrh. Neověřuje skutečný G2, druh návrhu, TTL ani přijetí.

**Odpověď 200:** status=ok, first a strop_odkryt_at. První sekvenční volání uloží UTC čas a first=true; další vrací původní čas a false. Nenalezení/cizí návrh má 404 detail=not_found, neplatné tělo 422.

**Účinky:** změní pouze analytický timestamp, nikoli číslo, potvrzení ani podání. Bez FOR UPDATE a podmíněného atomického update; sekvenční opakování je doložené, jediný první čas při souběhu ověřen nebyl.

**Klienti:** mobilní BolusApiClient a příslušná kalkulačka/historická karta. [Technický průchod](../../technika/bolus-potvrzeni-korekce.md) popisuje větve, přesné meze a transakce. 86 kontrol vykonalo původní služby s vymezenými nosiči; HTTP handlery, autentizace a middleware zde nebyly celé spuštěny.

<a id="api-084766acb3ff5138"></a>
## POST `/api/v1/bolus-calculator/backfill`

**ID:** API-084766acb3ff5138. Správní přestavba odvozených protokolů pro vlastní účet přihlášeného správce. Původní dependency require_admin kontroluje is_admin; nesprávná role dostane 403 před spuštěním přestavby. Vstup pro jiný user_id tu není.

**Parametry:** query days, integer 1–365 včetně, default 90. Tělo se nepoužívá. Handler předá prestav_okno okno UTCnow−days až None a current_user.id. Celá historie nad 365 dní má jinou cestu datovým skriptem; tento endpoint nemá neomezený režim.

**Odpověď 200:** status=completed, protocols_created=prestaveno, outcomes_evaluated=vyhodnoceno, errors=chyb. Zachovaný název protocols_created zahrnuje i přestavěné existující protokoly. Completed může obsahovat errors>0 a samo neprokazuje úspěch každé položky. Například syntetický výstup se 5 přestavbami, 4 hodnoceními a 2 chybami zůstává completed.

**Účinky a chyby:** přestavba mění odvozené protokoly a může commitovat po položkách. Není to jediná atomická transakce celého okna, chyba může ponechat již dokončenou část. Žádné stránkování, job ID, cache ani idempotentní klíč požadavku. Meze days mají 422, role 403, nezachycená chyba služby se šíří. [Podrobné filtry, čítače a opakování](../prestavba-jidel.md).

**Ověření:** původní handler a require_admin vykonány přes místní ASGI se syntetickou identitou a výsledkem přestavby. Skutečný účet a provozní přestavba neprovedeny. Dřívější samostatné ověření vlastní přestavovací služby má jiný rozsah. [HTTP průchod](../../technika/bolus-router.md).

<a id="api-e1d6120eed20d256"></a>
## POST `/api/v1/bolus-calculator/reevaluate-protocols`

**ID:** API-e1d6120eed20d256. Znovu posoudí protokoly vlastního přihlášeného účtu. Nevyžaduje admin a nemá parametr cizího účtu. Nejde o nové sestavení vstupních dávek a jídel jako při backfill.

**Parametry:** query reset_null boolean defaulttrue, reset_all boolean defaultfalse. Tělo se nepoužívá. Alespoň jeden true zavolá prehodnot_protokoly s vse=reset_all; poté vždy evaluate_pending_outcomes. Mode je smart_all při reset_all, jinak null_only při reset_null, jinak pending_only. Při obou true je jedno přímé kolo v režimu smart_all.

**Odpověď 200:** reset z resetovano (bez přímého kola 0), recalculated z prehodnoceno, reevaluated jako počet z čekajících plus počet USPECH/NEUSPECH přímého kola, nelze_posoudit pouze z přímého kola a mode. Výchozí null_only přehodnocuje neurčité výsledky přímo, nevrací je do fronty. Tyto čítače se nesmějí prostě sečíst jako disjunktní položky jednoho úplného výsledku.

**Účinky:** aktualizace hodnocení odvozených protokolů. Přímá služba má dílčí commity a může pokračovat po chybě položky; čítače nemusí dokazovat trvalé uložení každé operace. Není jeden rollback celého požadavku, idempotentní klíč, stránkování nebo cache. Neplatná query má 422; nechráněná chyba služby se může šířit i po částečném výsledku. [Výběr podle stáří, success/null, podrobná formule a meze čítačů](../prestavba-jidel.md).

**Klienti a ověření:** dřívější inventura nenašla přímý mobilní klient podle tohoto názvu, proto se zde nedokládá tlačítko v aplikaci. Všechny kombinace režimů a výchozí query byly vykonány původním handlerem přes ASGI, s explicitními výsledky přehodnocení. Nešlo o skutečnou přestavbu historie uživatele ani ověření JWT. [Rozsah důkazů](../../vyvoj/overeni-dokumentace.md#overeni-bolus-router).
