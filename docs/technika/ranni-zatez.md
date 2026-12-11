# Ranní zátěž ze serverových dat Oura

Serverový modul sestavuje interní vážené skóre z teplotní odchylky, HRV, skóre spánku, průměrného tepu ve spánku a readiness. Sám nevypočítává pravděpodobnost klinického výsledku, diagnózu ani dávku. Starší úvodní komentář a pole `prediction` nepředstavují nezávislé potvrzení prediktivní platnosti. Čtyři vlastní funkce mají individuální [referenční kontrakty](../reference/backend/ranni-zatez.md).

Dnešní API nejprve zjistí zónu profilu a lokální dnešek. Fallback zóny vede přes nastavenou aplikační zónu a Europe/Prague. Sleep data filtruje od `today−8` do `today` včetně, tedy až devět kalendářních dat, a řadí sestupně. Potřebuje alespoň tři celkové sleep řádky; první je hodnocená noc a zbytek baseline. Nejde tedy o požadavek tří baseline nocí ani o přesně sedm minulých dnů. Pro HRV/RHR se vybírají truthy hodnoty, což vynechá nulu; HRV potřebuje alespoň jednu takovou baseline hodnotu. Sample stdev použije až při alespoň třech HRV hodnotách, jinak mean×0,15.

Noc musí být dnešní nebo včerejší podle kalendáře pacienta. Readiness se hledá jen pro její datum. Unknown seznam vzniká pouze testem `is None` pro pět složek. Více než jedna chybějící složka znamená `available=false`, bez skóre. Nedostatek sleep/HRV baseline vrací služba jako `None`; route jej převádí na `available=false, reason=insufficient_data`. Žádný stav API tu není novým Oura HTTP dotazem nebo kontrolou doby poslední synchronizace.

| Složka | Vnitřní škála a příspěvek |
|---|---|
| Teplotní odchylka | Jen kladná; +1 °C ->100 před clamp, váha 30 %. Chybí/nekladná ->0. |
| HRV | Z-score vůči baseline, z=−2 ->100 před clamp, váha 25 %. Nevyhodnotitelné ->0. |
| Sleep score | 100−score, clamp 0..100, váha 25 %. None ->50 před vahou. |
| Průměrný tep ve spánku | Jen kladný relativní růst, +20 % ->100 před clamp, váha 15 %. Nevyhodnotitelné ->0. |
| Readiness | 100−score, clamp 0..100, váha 5 %. None ->50 před vahou. |

HRV a tep se přebírají z Oura sloupců ve zdrojové jednotce, bez převodu nebo samostatného jednotkového validátoru; z/delta jsou bezrozměrné. Každý vážený příspěvek se zaokrouhlí samostatným Python `round`, pak se omezí a zaokrouhlí součet. Váhy se při chybějícím údaji nepřerozdělují. Risk keys mají prahy 75/50/25/0; jde o názvy implementace, nikoli nový klinický důkaz. Žádná z funkcí není obecný finite/physiological validátor všech DB hodnot. Zejména zero HRV/RHR není unknown, ale může být vynecháno výpočtem nebo zobrazeno jako null.

`strain_for_day_detail` sdílí aritmetiku složek, ale nemá API podmínku aktuální noci, minimální baseline ani maximálního počtu chybějících složek. Vrací jen score a unknown seznam. Report jej používá při nejméně čtyřech načtených Oura nocích a baseline počítá přes celé reportové období včetně právě hodnocené noci a případných pozdějších nocí. Report readiness map přeskakuje nulu. Proto stejné datum a stejný vzorec nezaručují shodné API a report skóre. Výrok stejná pravidla z komentáře se nesmí rozšířit na shodná data a dostupnost. Skalární `calculate_strain_for_day` jen zahodí unknown seznam; současný report už volá přímo detail helper a externí aktivní caller obálky nebyl nalezen.

Původ hodnot je přímo OuraDailySleep/OuraDailyReadiness, nikoli registry pořadí wearable zdrojů. Používá se `average_heart_rate`, nikoli nejnižší tep. Sleep score se bere přímo z `sleep_row.score`; modul sám nečte `score_legacy_readiness` a neopravuje historii. Modelový komentář o starších readiness v tomto poli není důkazem, které konkrétní uložené řádky jsou nyní opravené. Do skutečných dat se nepřistupovalo.

API provádí čtení a při úspěchu loguje score/risk; vlastní DB zápis, commit, rollback ani persistence skóre zde nejsou. Funkce chyby nepohlcují. Oura route převede pouze `None`, nemá zde obecný catch. Report obklopuje blok catch, nastaví jeho výsledek na None a označí sekci degraded. Mobilní badge a reportové HTML mají navíc vlastní zobrazovací podmínky; tato omezená četba není potvrzením vykreslení na telefonu.

## Stav ověření

Celý vlastní zdroj a všechny individuální významy prošly zdrojovým čtením a jeho nezávislou kontrolou 24.10.2026. Jde o implementační rozbor;nevykonávala se aplikace,skutečná data,DB/SQL,HTTP nebo testy. Přezkum primárních odborných podkladů probíhá samostatně. Úvodní komentář,produktový text a vlastní číselné prahy nejsou klinickým schválením této dokumentace.

<a id="calc-morning-strain-internal"></a>
## Interní vážené skóre a oddělená dostupnost API/reportu

**ID `CALC-MORNING-STRAIN-INTERNAL`.** Oura teplotní odchylka v°C,HRV,průměrný noční tep,sleep a readiness skóre;baseline,dnešek v zóně profilu. Výstupní body jsou bezrozměrné.

Příspěvky mají váhy 30/25/25/15/5%. Teplota škáluje jen kladnou odchylku do+1°C;HRV záporné z do−2;spánek/readiness používají 100−score;tep kladný relativní růst do 20%. Každý příspěvek má vlastní Python round,pak clamp a round součtu. Úrovně od 75/50/25/0. API čte today−8..today, vyžaduje nejméně 3 řádky včetně hodnocené noci, dnešní nebo včerejší noc a nanejvýš jednu složku s hodnotou None. Report detail tyto availability podmínky nemá a caller mu dodává baseline z celého období.

Tři celkové noci mohou znamenat jen dvě baseline noci. Unknown se určuje výrazem is None, zatímco nulové HRV/RHR v některých větvích funguje jako false. Stejné datum a vzorec samy nezaručují stejné API/report skóre. Statický příklad,bez nového vykonání.

Vlastní vážený ukazatel není kalibrovaná pravděpodobnost,diagnóza,předpověď ani dávka. Váhy a prahy nemají v tomto přijetí nové klinické schválení.

[Odborný přezkum](../medicina/ranni-zatez-nemoc-upozorneni.md) rozlišuje interní skóre od procentní pravděpodobnosti. Současné označení mobilu Ranní predikce samo není validací; přesné váhy a pásma zůstávají vlastní heuristikou.
