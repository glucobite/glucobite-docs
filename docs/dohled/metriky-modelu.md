# Jak dohled počítá metriky Modelu A

[Přehled](prehled.md) · [Modely](modely.md) · [Medicínské a matematické karty](../medicina/README.md)

**CALC-DOHLED-SHADOW.** Tato karta vysvětluje provozní statistiku uložených pokusů o predikci. Výsledkem není automatický vývojový verdikt M4 ani klinické potvrzení použití modelu. Výchozím zdrojem jsou řádky `ModelAShadowPrediction`, nikoliv aktuální graf CGM v telefonu.

## Výběr a způsobilost

Souhrnné endpointy přijímají okno 24 hodin, 7 nebo 30 dní; Přehled používá pevný souhrn 7 dní. Historie připouští 7, 30, 60 a 90 dní a denní členění. Dolní hranice je `decision_at >= now − délka_okna`. Tyto dotazy nemají samostatnou horní podmínku `decision_at <= now`; nesprávně budoucí záznam proto mohou zahrnout. Jde o klouzavé okno, nikoliv pouze ukončené místní dny reportu.

Jednouživatelský souhrn a jeho historie vybírají UID z MODEL_SHADOW_USER_ID přes shadow_user_id(). Nenastavené UID se v těchto dvou službách používá jako NULL filtr SQL; nejde o časný návrat jako u recent API. Model deklaruje user_id nonnullable, skutečné DB schéma se zde nekontrolovalo. Nenastavení nemaže historii a prázdný výsledek není nulová chyba modelu. [Volba účtu](../technika/model-a.md#cilovy-ucet). Agregát vybírá všechny uživatele, kteří mají záznam. Limity řádků jsou 50 000 pro jednotlivý souhrn, 100 000 pro jeho historii a 200 000 pro agregát i jeho historii. Dotazy před limitem neurčují pořadí. Při dosažení stropu nelze výsledky vydávat za úplné okno; odpověď nemá samostatný příznak zkrácení.

Způsobilý pokus má stav `available`, `ok` nebo `unavailable` a zároveň nemá některý z důvodů:

- nedostupný čerstvý kandidát (`no_fresh_available_candidate`), konflikt senzorů (`concurrent_sensor_conflict`), nedostupná kauzální historie (`causal_history_unavailable`) nebo povinné zpožděné CGM příznaky (`required_cgm_lags_unavailable`);
- model není nasazen (`model_not_deployed`) nebo byl stažen ze stínového provozu (`shadow_rolled_back`).

Důvod se před porovnáním ořízne o okolní mezery. Jiné důvody, například timeout modelu, mohou být způsobilým neúspěšným pokusem. Celkový počet pokusů zahrnuje všechny vybrané řádky, i nezpůsobilé.

## Rovnice jednoho uživatele

| Výstup | Přesná definice |
|---|---|
| Dostupnost | `100 × počet způsobilých řádků se stavem ok / počet způsobilých řádků`; 3 desetinná místa. Bez způsobilých pokusů `null`. |
| Spárovaný výsledek | Řádek se stavem `ok` a nenulovými poli predikce i skutečného CGM (`None` vylučuje řádek, číselná nula nikoliv). Zde se znovu neaplikuje filtr způsobilosti. |
| MAE | Průměr `abs(predikce − skutečné CGM)` přes spárované řádky, v mmol/l, 4 desetinná místa. Bez párů `null`. |
| Pokrytí intervalu | Ze spárovaných řádků se vyberou ty, které mají obě meze a `dolní <= horní`. Výsledek je `100 × počet(dolní <= CGM <= horní) / počet platných intervalů`, na 3 místa. Rovnost s mezí je zásah. Bez intervalů `null`. |
| p95 latence | Způsobilé řádky s vyplněnou latencí se seřadí; vybere se prvek na pořadí `ceil(0,95 × n)` od jedné. Hodnota se zaokrouhlí na 3 místa. Není to interpolovaný percentil. |

Měření latence je v milisekundách. Funkce těchto statistik dodatečně nekontroluje fyziologický rozsah predikce ani znaménko latence; spoléhá na vstupní záznamy. Počty stavů `ok` a `unavailable` jsou samostatné počty všech řádků daného stavu, a proto nemusí mít stejný jmenovatel jako dostupnost.

Podpora zobrazení MAE vyžaduje alespoň 100 párů; podpora pokrytí alespoň 100 platných intervalů. Hodnoty se vypočtou i pod tímto počtem, pouze příznak `sufficient` je nepravdivý. Prahy jsou provozní pravidlo aplikace. Vývojový verdikt se vrací jako `null` a počítá se odděleně mimo dohled.

## Agregace uživatelů a rychlé změny

Nejprve vznikne MAE a pokrytí každého uživatele samostatně. Agregát vrací medián těchto MAE, první a třetí kvartil a počet uživatelů s vypočtenou hodnotou. U pokrytí se obdobně vrací medián; rozšířené distribuce obsahují i kvartily. Počet záznamů uživatele nezvyšuje jeho váhu v mediánu.

Kvantil se lineárně interpoluje na pozici `q × (n − 1)` v seřazeném seznamu a zaokrouhlí na 4 desetinná místa. Jeden prvek je svým mediánem i oběma kvartily. Celkový p95 latence se naopak počítá ze společného seznamu způsobilých latencí všech uživatelů. „Medián MAE uživatelů“ tedy není totéž co „MAE všech pokusů“.

Podskupina rychlých změn používá uložený příznak `is_rapid_change`. Při vytvoření záznamu se vybírá posledních 30 minut CGM dostupných v okamžiku rozhodnutí; žádná později dostupná hodnota do příznaku nevstupuje. Po úvodním požadavku alespoň tří hodnot se ponechá senzorová relace poslední hodnoty a vypočte se lineární sklon. Příznak je pravdivý při absolutním sklonu alespoň **0,10 mmol/l za minutu**, včetně rovnosti. Neurčitelný sklon vede k neznámému příznaku. Verze definice je `model-a-rapid-change-v1`.

Agregace rychlé změny používá jen řádky s příznakem přesně `True`. Pokud žádný řádek nemá známý příznak, vrací stav nedoloženého měření. Pokud označení existují, ale všechna jsou nepravdivá, podskupina je prázdná. Tyto dva případy se věcně liší.

## Reprodukovatelný příklad

Uživatel A má dva páry s absolutní chybou 1 a 3 mmol/l: jeho MAE je 2. Uživatel B má jediný pár s chybou 4: jeho MAE je 4. Agregovaný medián MAE je 3; první a třetí kvartil jsou 2,5 a 3,5. Průměr všech tří chyb by byl 2,6667, což je jiná veličina.

Ze čtyř zapsaných pokusů jsou dva úspěšné, jeden timeout a jeden nenapojený model. Jmenovatel dostupnosti je tři, takže dostupnost je 66,667 %, nikoliv 50 %. Zda jsou oba úspěšné pokusy také spárované, se zjistí až podle dostupnosti skutečného CGM.

## Časová a interpretační omezení

Denní skupiny vznikají podle UTC data rozhodnutí. Jednouživatelská historie označuje bod začátkem dne, agregovaná koncem dne nebo aktuálním časem u dneška. Klient používá datum časové značky a doplňuje chybějící dny prázdnými body, nikoliv nulou. Tento rozdíl značení může posunout agregovaný graf proti grafu jednotlivého konta.

Nízká MAE sama nepopisuje závažnost jednotlivých omylů, chování při hypoglykémii, kalibraci intervalu, reprezentativnost osob ani vhodnost zásahu do léčby. Zdejší metriky jsou popisem implementovaného měření. Odborné použití vyžaduje samostatné doložení modelu a jeho určení.

**Implementace a kontrola:** `admin_dashboard_service.py`: `_shadow_metrics`, `_shadow_distribution`, `_quantile`, `_p95_ceil`, `_rapid_block` a čtyři souhrnné/historické endpointy; `model_shadow.py:is_eligible_shadow_attempt`; `model_shadow_service.py:_rapid_change_at`; `cgm_backtest.py:linear_slope`. Aktuální numerické jádro a jednouživatelský snapshot ověřeny 16. 10. 2026 v 79 kontrolách; historické a agregační dotazové větve následně ověřeny v samostatném dokumentačním ověření s 63 kontrolami. [Příklady a přesné meze](../technika/dohled-shadow-priklady.md) obsahují očekávání i rozdíly prázdných řezů. Ověření není potvrzením skutečného běhu modelu.

Zobrazené šipky porovnávají denní body podle [samostatného pravidla trendu](../technika/dohled-prohlizec.md). Nevážený průměr denních metrik, srovnání posledních hodnot účtů a agregovaná metrika ze všech původních pokusů mají odlišný význam; nezaměňují se.

Neprázdná kohorta může mít `state=ok` i bez vypočtené MAE, pokud obsahuje pouze nezpůsobilé nebo nespárované pokusy. Počet aktivních uživatelů řezu proto kontrolujte spolu s `n_users` konkrétní metriky. Číselné helpery navíc neopakují úplnou kontrolu konečnosti hodnot; syntetické NaN nebo záporná latence nejsou automaticky odmítnuty.

[Podrobný výklad historií](../technika/dohled-server-historie.md) dokládá také výběr nejstarších 180 skupin, chybějící horní časový filtr a rozdíl tvaru snapshotu vůči denní distribuci. Při neplatných budoucích datech mohou agregované historické body získat shodnou časovou značku nyní.
