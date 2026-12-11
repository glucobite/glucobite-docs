# HTTP rozhraní kalkulačky a správních přepočtů

[Technická příručka](README.md) · [Úplná reference routeru](../reference/backend/bolus-router.md) · [API operace](../api/operace/bolus_calculator.md) · [Výpočet k jídlu](bolus-navrh-jidla.md)

ID: MOD-BOLUS-ROUTER. Vlastník: backend kalkulačky. Platnost podle [snímku V1](../zmeny/vydani.md). Tato vrstva připravuje vstupy a odpovědi sedmi HTTP operací; není druhým nezávislým dávkovacím algoritmem. Její chyby, limity a transakční hranice přesto ovlivňují, zda klient dostane návrh a jak má výsledek vyložit.

## Rozhraní a přístup

Všechny cesty mají prefix `/api/v1/bolus-calculator`. Přihlášený účet dodá společná autentizace. Backendová oprávnění nejsou odvozena z toho, zda aplikace pro danou funkci zobrazuje tlačítko.

| Operace | Přístup | Účinek handleru |
|---|---|---|
| POST suggest | Přihlášení + nastavení IOB | Profilový limit, katalog, vytvoření návrhu, doplňky |
| GET meal-history/{meal_id} | Přihlášení | Přehled posledních protokolů |
| POST confirm | Přihlášení + nastavení IOB | Přijetí plánu nebo pozorování, preference CGM |
| POST korekce | Přihlášení + nastavení IOB | Samostatný korekční návrh a doplňky |
| POST strop-odkryt | Přihlášení | Analytický timestamp odkrytí |
| POST backfill | Přihlášení a is_admin | Přestavba vlastních protokolů správce v časovém okně |
| POST reevaluate-protocols | Přihlášení | Přehodnocení protokolů vlastního účtu |

Backfill neobsahuje parametr cílového jiného účtu. Role správce tedy neopravňuje tento konkrétní požadavek automaticky rozšířit na všechny uživatele. Reevaluate-protocols naopak admin podmínku nemá, ale stále předává výhradně current_user.id.

## Čtyři schémata a dva různé typy limitů

[SuggestRequest](../api/schema/SuggestRequest.md), [ConfirmRequest](../api/schema/ConfirmRequest.md), [KorekceRequest](../api/schema/KorekceRequest.md) a [StropOdkrytRequest](../api/schema/StropOdkrytRequest.md) mají vlastní účel. Validní JSON neprokazuje dostupnost doporučení ani čerstvost dat; časové a vlastnické kontroly dělají až další vrstvy.

U jídelního návrhu musí portions být konečné a od 0,01 do 2000 včetně. Jde o skutečné množství v jednotce jídla. Sacharidy mohou být null, jinak musí být konečné kladné a nejvýše 2000 g. Následně handler uplatní osobní carbs_max_g; bez profilu či hodnoty použije 500 g. Rovnost s limitem prochází. Schéma tedy může přijmout 600 g, zatímco profil s limitem 500 g je odmítne. Název „bezpečnostní strop“ v chybovém textu je označení aplikace, nikoli odborné potvrzení vhodnosti této meze pro konkrétního člověka.

Porce používá vlastní kódy portions_not_finite, portions_not_positive a portions_over_absolute_limit. Sacharidový validátor používá ValueError a běžné schématové 422. Osobní limit má jiný tvar odpovědi: detail je slovník s error=carbs_over_user_limit, field, limit_g, carbs_grams a message. Klient musí rozumět oběma formám, nečekat všude jednu položku se stejnou strukturou.

Current_trend je v SuggestRequest volný text bez délkové meze; KorekceRequest jej omezuje na 20 znaků. Ani jeden model nepoužívá enum. AwareDatetime vyžaduje časové pásmo, ale neověří, zda je měření dnešní. Unknown pole výchozí Pydantic nastavení ignoruje; zadání nepodporovaného pole do JSON tedy nepřidává novou funkci.

## Nastavení IOB je samostatná brána

Dependency `_iob_parametry_uzivatele` musí úspěšně načíst efektivní parametry před suggest, korekcí i confirm. Běžnou výjimku převádí na 503 a konkrétní kód iob_parametry_nedostupne. Není zde tichý návrat k výchozím hodnotám po selhání čtení. Platí to také pro opakované potvrzení, i když vlastní potvrzovací služba by mohla rychle vrátit již přijatý plán.

`_jen_parametry` řeší jinou situaci: při přímém volání Python handleru může místo skutečného výsledku zůstat značka Depends. Adaptér ji převede na None. Toto chování přímého volání není síťovým fallbackem po 503. Samotné IOB parametry a jejich časová historie mají [vlastní výklad](iob-parametry.md).

<a id="nedostupna-predloha-jidla"></a>

## Nedostupná předloha jídla

Zdrojový backend **1.41.0** ověřuje kladné meal_id dotazem se současným user_id. Když předloha pro účet neexistuje, pokračuje bez katalogových hodnot a předá **0** výpočtu i následné nabídce historie. Odpověď výslovně nese meal_not_found=true a varování v jazyce uživatele. Vlastní existující předloha a vstupní nula mají false. Samotné nenalezení není 404 a nezaručuje, že z ostatních dat lze vypočítat číslo dávky.

Nula a null zde mají odlišnou roli. Nula při vyhledávání historie porovnává ID s0. Nahrazení parametru hodnotou None by v SQL vytvořilo IS NULL a mohlo vybrat osiřelé protokoly po odstraněných předlohách. Teprve při ukládání návrhu stávající služba převádí nekladnou či prázdnou identitu na NULL. Service výpočtu se v U12 nezměnila; test routeru ověřil předání nuly, nikoliv skutečný databázový zápis.

Přidaný text se připojuje na konec existujícího seznamu warnings. Při jiném typu se vytvoří nový seznam; dřívější nesprávně typovaná hodnota se nepřenáší. Změna je aditivní pro odpověď starším klientům. Její začlenění do kódu není dokladem nasazení, viz [evidence vydání](../zmeny/vydani.md).

## Návrh a následné doplňky nejsou jedna transakce

Hlavní služba může návrh vytvořit a commitnout. Handler poté přidá generated_at/expires_at a výsledky dalších pomocníků. Čas generated_at vzniká před výpočtem, zatímco TTL potvrzení vychází z uloženého created_at. Při pomalé práci nemusí být obě razítka shodná.

Chyby upozornění a převodu Na pero se převádějí na[] a null. Historie nabídky v suggest má také samostatný try/except a při chybě vrací null s pokusem o rollback. Samotný převod `pen_dose_u_k_ulozeni` se volá mimo ochranný blok; nelze tvrdit, že úplně každá možná chyba doplňků je zachycena. Umělá chyba v tomto místě vedla k 500, což je ověření hranice ochrany, nikoli důkaz skutečného výskytu takové chyby.

Je-li hodnota Na pero číselná a existuje ID návrhu, handler provede samostatný UPDATE omezený účtem a ID a commit. Selhání zachytí; i rollback může selhat bez dalšího vyhození. Takový rollback neodčiní dříve úspěšný commit hlavního návrhu. Odpověď může proto obsahovat použitelný návrh, jehož doplňková hodnota pera se nepodařila uložit. Opakování POST suggest vytváří další návrh; lokální UUID jídla není deduplikační klíč této operace.

## Dva rozdílné významy nenalezení

Confirm vrací stav not_found jako úspěšnou HTTP 200 odpověď; pouze expired, inputs_changed a revalidation_required převádí na 409 s textovým detail. Strop-odkryt převádí not_found na 404. Tato asymetrie je skutečný kontrakt a klient ji musí rozlišovat. Historie jídla prostě deleguje službě, která může vrátit prázdný přehled. Žádný z těchto výsledků sám není důkazem oprávnění k cizím datům.

## Přestavba a opětovné hodnocení

Backfill přijímá days v query, default 90, rozsah 1–365. Předá okno UTCnow−days až None službě prestav_okno a vrátí status=completed spolu s počty. **Completed může obsahovat errors>0.** Počty nejsou důkazem atomického úspěchu celé historie. Syntetický výsledek služby s 5 přestavbami, 4 vyhodnoceními a 2 chybami se přesně takto vrátil s 200.

Reevaluate-protocols používá reset_null=true a reset_all=false jako výchozí hodnoty. Je-li některý true, nejprve zavolá přímé přehodnocení, vždy potom vyhodnocení čekajících protokolů. Oba true mají režim smart_all. Oba false mají pending_only. Reset_all se jako parametr vse předává i při současném reset_null; nejsou to dvě samostatná kola téhož přehodnocení.

Výstup reset je převzatý resetovano, recalculated je prehodnoceno, reevaluated je počet ze čekající fronty plus počet úspěch/neúspěch přímého přehodnocení. Nelze_posoudit pochází jen z přímého přehodnocení. Čítače tedy nejsou vzájemně disjunktní části jednoho úplného součtu. Výchozí null_only nevrací neurčité protokoly do fronty, ale posuzuje je přímo. [Přesné filtry a dílčí commity](../api/prestavba-jidel.md) jsou vlastnostmi navazujících služeb; handler je nepřepočítává.

## Ověření a časová platnost

Všech 18 definic routeru má vlastní významovou kartu. Aktuální běh U12 obsahuje 181kontrol;75nových nebo změněných se přidává do souhrnné evidence,106opakovaných se nepřičítá podruhé. Kontroly použily původní schémata, validátory, handlery, skutečné FastAPI/Pydantic a HTTP transport ASGI v paměti. Původní require_admin běžel nad syntetickou rolí. SQL se pouze kompilovalo nad minimálními nosiči sloupců; jeho výsledky a dávkovací/přestavovací služby byly předem dané náhrady. Tento důkaz doplňuje [vykonanou službu k jídlu](bolus-navrh-jidla.md) a [potvrzení/korekci](bolus-potvrzeni-korekce.md), není celým průchodem produkčního systému.

První inicializaci Windows event loop zastavil zákaz socketů při vytváření interní self-pipe. Nosič proto vytvoří smyčku před zapnutím zákazu sítě; vlastní požadavky jsou stále pouze ASGI v paměti. Meziběh93/93 byl rozšířen o 14 hraničních kontrol a není započten podruhé. Skutečné JWT, účet, síťový backend, provozní přestavba, telefon ani odborné převzetí nebyly použity.

Původní revize a38cde56 z 25. září dokládá přímé přehodnocení a delegaci přestavby. Revize 9240fb2f z 2. října doplnila ukládání hodnoty Na pero, d23bddb2 téhož dne konkrétní 503 při selhání nastavení IOB. Historie_nabidka je doložené aditivní pole od9125e15f ze 7. října. Novější textová úprava b3a174ac ze 13. října nemění zde popsané numerické pravidlo; aktivní příručka vychází ze současných těl, nikoli jen názvů commitů.

## Současné texty validace

Router používá vykání v nápovědě k množství a sacharidům i ve zprávě 503 při nenačtených parametrech IOB. Přesné porovnání celého souboru prokázalo pouze šest vyjmenovaných textových náhrad; validační meze, HTTP mapování, SQL a pořadí volání zůstaly shodné. Původní model skutečně prošel šesti neplatnými vstupy a dvěma platnými hranami porce; přímo vykonána byla také dependency s uměle nedostupnými parametry. [Rozsah a meze kontroly](../vyvoj/overeni-dokumentace.md#overeni-bolus-texty-20261023).
