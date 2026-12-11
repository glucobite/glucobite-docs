# Ověřené příklady a hranice metrik nanečisto

[Technika](README.md) · [Společná výpočetní karta](../dohled/metriky-modelu.md) · [Reference osmi funkcí](../reference/dohled/server-shadow-metriky.md) · [Medicínská příručka](../medicina/README.md)

Tato kapitola propojuje přesná pravidla dohledových metrik s reprodukovatelnými syntetickými příklady. Nejde o výsledky pacientů ani měření kvality skutečně nasazeného modelu. Vlastník je vývoj Modelu A a dohledu. Platnost odpovídá [evidenci vydání](../zmeny/vydani.md); vzorce a definice jmenovatelů má společná karta CALC-DOHLED-SHADOW.

## Od řádků k jednotlivým metrikám

Pro souhrn použijeme šest pokusů. Následující hodnoty jsou umělé a mají jediný účel: ověřit početní definice.

| Uživatel | Stav a důvod | Absolutní chyba mmol/l | Zásah intervalu | Latence ms | Rapid tag |
|---|---|---:|---|---:|---|
| A | ok | 1 | ano | 10 | True |
| A | ok | 3 | ne | 20 | False |
| B | ok | 4 | ano | 30 | True |
| B | unavailable, model_timeout | bez páru | bez intervalu | 40 | None |
| B | unavailable, model_not_deployed | bez páru | bez intervalu | 5000 | None |
| C | available | bez páru | bez intervalu | 50 | False |

Celkový počet je šest. Pokus nenapojeného modelu není eligible, zbývá jmenovatel pět. Stav `available` do něj patří, ale nepočítá se jako `ok`. Dostupnost proto vychází `3/5×100=60 %`. Samostatné počty stavů jsou tři ok a dva unavailable; jejich součet není definicí eligible jmenovatele.

Tři spárované chyby dávají MAE `(1+3+4)/3=2,6667 mmol/l`. Dva ze tří platných intervalů obsahují skutečný údaj, tedy pokrytí `66,667 %`. Latence eligible pokusů jsou 10, 20, 30, 40 a 50 ms. Pořadí p95 je `ceil(0,95×5)=5`, proto p95 činí 50 ms. Latence 5000 ms nezpůsobilého pokusu do něj nevstoupí.

Počty jsou přesné. Dostupnost a pokrytí se zaokrouhlují na tři desetinná místa, MAE na čtyři a výsledný p95 na tři. Očekávání byla zadána nezávisle na provedení původních funkcí.

## Proč agregace uživatelů dává jiné číslo

Uživatel A má vlastní MAE 2 mmol/l, uživatel B 4 mmol/l. Uživatel C nemá pár, takže nepřispívá do distribuce MAE, ale stále patří do počtu uživatelů s jakýmkoli pokusem. Výstup proto obsahuje active_users=3, paired_count=3 a n_users pro MAE pouze 2.

Medián ze dvou uživatelských MAE je 3, kvartily 2,5 a 3,5 mmol/l. Každá známá uživatelská MAE má jednu pozici v seznamu, bez vážení počtem jejích pokusů. Toto číslo není globální MAE 2,6667 z předchozího odstavce.

Uživatel A má pokrytí 50 %, B 100 %. Medián uživatelských pokrytí je 75 % a kvartily 62,5/87,5 %. Naproti tomu globální podíl zásahů byl 66,667 %. Společná latence se neagreguje z uživatelských průměrů: bere všechny eligible latence a dává p50=30 ms, p95=50 ms, n=5.

Lineární kvantil používá pozici `q×(n−1)` v již seřazeném seznamu a výsledek zaokrouhluje na čtyři místa. IQR je zde **dvojice hranic** prvního a třetího kvartilu, nikoli jejich rozdíl. Pořadový p95 je odlišný výpočet: pro hodnoty 1 až 20 vrátí 19, pro 1 až 21 vrátí 20. Tyto dvě metody se nesmějí zaměnit.

## Rychlé změny jsou převzatý výběr

Dohled sklon znovu nepočítá. Vybere přesně boolean `True` v uloženém `is_rapid_change`. V příkladu zůstanou chyby 1 a 4 mmol/l, jejich uživatelský medián je 2,5 a společný medián latence 20 ms. Neznámé tagy do řezu nevstupují.

Žádný známý tag znamená pouze `not_instrumented` s verzí definice. Známé tagy, které jsou všechny False, znamenají odlišný případ: instrumentace něco zapsala, ale rapid řez je prázdný, proto má reason=no_rows_in_window a metadata kohorty 0. Číselná 1 není přesné True a také se nevybere. Kód zde neověřuje klinickou oprávněnost upstream definice rapid.

## Nula, neznámý výsledek a prázdný řez

Prázdný jednouživatelský snapshot vrací obálku ok s počty 0 a metrikami None. Prázdná per-user distribuce vrací not_instrumented/no_rows_in_window. Uživatel pouze s nezpůsobilým pokusem už vytváří neprázdnou kohortu, takže distribuce může mít state=ok, active_users=1 a všechny měřené výsledky stále nedostupné. Stav řezu proto nenahrazuje kontrolu n_users, n a konkrétních hodnot.

Číselná nula predikce či skutečnosti není chybějící údaj; pairing vylučuje pouze None. Naopak chybějící nebo obrácená mez intervalu vyřadí řádek jen z coverage, nikoli z MAE. Rovnost skutečné hodnoty s dolní nebo horní mezí je zásah. Při syntetickém ok řádku s contract-abstain důvodem může být pairing platný, přestože řádek nevstoupí do eligibility jmenovatele. Tyto filtry mají odlišný účel a skutečně se liší.

Aktuální vypnuté k-potlačování dovoluje vypočíst malou kohortu s odpovídajícími metadaty. V alternativní zapnuté větvi má potlačení přednost i před prázdným řezem. Přepínač byl měněn pouze v izolované paměti kontroly, aplikace zůstala beze změny.

## Podpora zobrazení a časové meze

Support u MAE přechází na sufficient při 100 párech, u coverage při 100 platných intervalech. Při 99 už vzniká samotné číslo, jen příznak je False. Jde o provozní pravidlo zobrazení; `m4_verdict` zůstává None a tento endpoint jej nevypočítává.

Jednouživatelský snapshot připouští 24h, 7d nebo 30d, filtruje decision_at od spodní meze a má limit 50 000 bez vlastního řazení. Horní časový filtr zde není a při stropu se nevrací příznak neúplnosti. Neplatné okno končí unknown bez dotazu. Chyba SQL se přeloží na unknown, ale chyba následného výpočtu nebo neplatného typu reason je již mimo tento try.

Číselné helpery neopakují veškerou validaci vstupu. Záporná latence projde, NaN predikce může přejít do MAE a neplatné q kvantilu může extrapolovat nebo vyvolat chybu. Proto jsou určeny pro záznamy odpovídající smlouvě předchozího příjmu; samotný název statistiky není kontrola kvality všech hodnot.

## Stav ověření

Provedeno 79 kontrol původních osmi funkcí a původního kanonického eligibility pravidla. Syntetické SQL výsledky byly předány bez databázového připojení. Jeden původní očekávaný výsledek patologického záporného q byl po ručním přepočtu opraven v dokumentačním příkladu; první výsledek i důvod opravy jsou zachovány v pracovní evidenci. Aplikační vzorce nebyly upraveny.

Matematická shoda zde dokládá popsané operace nad danými vstupy. Není to důkaz klinické výkonnosti, reprezentativní kohorty, přesnosti predikce v budoucím použití nebo bezpečnosti léčebného zásahu.
