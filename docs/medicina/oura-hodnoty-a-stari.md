# Oura: význam hodnot, neznámo a stáří noci

[Medicínská příručka](README.md) · [Návod](../uzivatel/oura.md) · [Připojení a klient](../technika/oura-pripojeni-a-klient.md) · [Sběr](../technika/oura-synchronizace.md) · [API](../api/operace/oura.md)

Tato karta vysvětluje, co klient a router zachovávají, zaokrouhlují nebo považují za dostupné. Samostatné výpočty známek nemoci a ranního skóre vlastní serverové služby. Správný přenos jejich výstupu není klinická validace použitých prahů.

**ID pravidel:** `CALC-OURA-LATEST-ASSEMBLY`, `CALC-OURA-MOBILE-FRESHNESS`, `CALC-OURA-MOBILE-UNKNOWN`. **Vlastník:** integrace Oura / mobilní Přehled. **Platnost:** současný kód [snímku](../zmeny/vydani.md), významový přezkum 22. října 2026. **Odborné převzetí:** neprovedeno.

## Vstupy a jejich jednotky

| Veličina | Význam v tomto kontraktu | Co z ní nevyvozovat |
|---|---|---|
| `temperature_deviation`, `temp_deviation` | Odchylka teploty v °C, jak ji interpretuje a textuje GlucoBite | Absolutní tělesná teplota nebo sama o sobě diagnóza horečky |
| `average_hrv` | Průměrná noční variabilita srdečního rytmu v ms | Univerzální dobrá či špatná hodnota společná všem lidem |
| `hrv_drop_pct`, `rhr_rise_pct` | Procentní změna, například 18 znamená 18 %, nikoli zlomek 0,18 | Samotná změna inzulinové citlivosti nebo množství dávky |
| `sleep_score`, `readiness_score` | Bezrozměrné skóre poskytovatele | Měření glykémie nebo kalibrovaná pravděpodobnost poruchy kompenzace |
| `score` ranní zátěže | Bezrozměrné vlastní skóre GlucoBite; mobil jej zaokrouhluje na int | Výstup Oura nebo procentní pravděpodobnost jen podle rozsahu 0–100 |
| `sleep`, `readiness`, `heartrate`, `spo2` ve výsledku syncu | Počet zpracovaných řádků | Hodnota zdraví, například tep nebo saturace |

Oura popisuje svou HRV v milisekundách a noční průměr jako složení pětiminutových měření. Zdůrazňuje osobní charakter metriky. To podporuje význam veličiny, nikoli konkrétní detekční meze GlucoBite. [Heart Rate Variability](https://support.ouraring.com/hc/en-us/articles/360025441974-Heart-Rate-Variability).

Oura teplotní ukazatel popisuje jako noční změnu vůči osobnímu základu a odlišuje kožní teplotu od teploty tělesného jádra. Denní hodnota se také liší od vyhlazeného vícedenního trendu v aplikaci Oura. Přečtený článek sám výslovně nedoložil jednotku konkrétního API pole; °C výše jsou doloženy textováním `sick_day_service.py`, nikoli domyšlenou citací. [Body Temperature](https://support.ouraring.com/hc/en-us/articles/360025587493-Body-Temperature).

Přehled metrik Oura rozlišuje teplotu a SpO₂ hlavního spánku od HRV dostupné u spánkových relací. Nezaručuje tím, že všechny hodnoty vrácené konkrétním endpointem GlucoBite patří ke stejné noci. [Metrics Available via the Oura API](https://partnersupport.ouraring.com/hc/en-us/articles/28571089902227-Metrics-Available-via-the-Oura-API).

<a id="calc-oura-latest-assembly"></a>
## CALC-OURA-LATEST-ASSEMBLY — skládání posledních údajů

Router vybere vlastní poslední spánek a poslední readiness každý samostatně podle data sestupně. Není-li ani jeden, vrátí `available=false`. Jinak je dostupný souhrn, nikoli nutně každá hodnota. Skóre převezme z příslušného řádku. Teplotní odchylku zaokrouhlí na dvě místa při nenull vstupu; HRV na jedno místo pouze při pravdivé nenulové hodnotě. `last_date` upřednostní datum spánku. V této funkci se nestanovuje maximální stáří ani shoda nocí.

Syntetický příklad: spánek je z 20. října s HRV 42,34 ms a odchylkou 0 °C, readiness z 22. října se skóre 81. Endpoint vrátí HRV 42,3, odchylku 0, readiness 81 a last_date 20. října. Poslední datum tak není datum readiness. Při HRV přesně 0 endpoint vrátí null; přímé převedení `OuraLatest.fromJson` by číselnou nulu zachovalo. Rozdíl vzniká už na serveru.

To jsou implementační rozhodnutí o sestavení odpovědi. Nejde o odborně doložené pravidlo, že lze různé noci bez omezení spojovat. Výsledek čtěte s vědomím původu a stáří každé veličiny.

<a id="calc-oura-mobile-freshness"></a>
## CALC-OURA-MOBILE-FRESHNESS — kalendářní stáří

Mobil parsuje `date` přes `DateTime.tryParse`. Z roku, měsíce a dne výsledku i předaného now vytvoří UTC půlnoci. Rozdíl dní nejvýše nula vrátí jako dnes, jedna jako včera a větší jako stará. Neúspěšný převod vrátí neznámá. Tento postup odstraňuje hodinovou délku dne při přechodu letního času; neprovádí předem převod komponent noci do pásma telefonu.

Pro syntetické now 22. října je 22. i 23. říjen zařazen jako dnes, 21. říjen jako včera a 20. říjen jako stará. Budoucí datum tedy není důkaz časové správnosti. Parser může přijmout i text s časem nebo přetečeným kalendářním dnem; zdejší model není striktní validátor data noci.

Toto stáří je jiné než devadesátisekundová cache klienta, desetiminutová brzda popředí a dvacetiminutový serverový limit od dokončení pokusu. Žádný z těchto tří časovačů sám nepotvrzuje čerstvou noc.

<a id="calc-oura-mobile-unknown"></a>
## CALC-OURA-MOBILE-UNKNOWN — zachování neznámých hodnot

`MorningStrainResult` zachová nullable hodnoty `components.<složka>.value`. Jen číselný vstup převede na double, chybějící nebo nečíselný ponechá null. Seznam neznámých složek převádí na texty, ale neověřuje jejich katalog a výsledek znovu nepočítá. `available=false` může zároveň nést datum, důvod a poslední datum; tyto údaje se nezahazují.

`detected=false` z jednoduché odpovědi známek nemoci nerozlišuje normální nález od nedostatku dat, protože router tak převádí None ze služby. Naproti tomu neznámá potřeba reconnectu má v mobilu null pouze při absenci obou stavových polí; neznámý nenull `connection_state` se převede na false. Tuto kompatibilní větev nelze rozšiřovat na obecné potvrzení zdravého připojení.

Prázdné texty nemoci se oříznou a nahradí současnou záložní větou. Starší `recommended_actions` se znovu neskládají do odstavce. Karta tím popisuje výběr textu; odborný původ jednotlivých medicínských vět musí být doložen samostatně.

## Důkazy a omezení

Původní těla klienta, parserů, cache a routeru mají nových 111 izolovaných kontrol. Zahrnují nulovou teplotu proti HRV nule, dvě různé noci, neznámé komponenty, zaokrouhlení, budoucí a neparsovatelná data i změnu času. Očekávání byla stanovena pro syntetické vstupy; výsledek je kontrola implementace, nikoli validační studie metrik.

Primární texty Oura byly přečteny 22. října 2026 v uvedených pasážích; dvě uživatelské stránky uváděly aktualizaci 1. října a přehled metrik 26. srpna 2026. Úplné technické schéma Oura API nebylo v tomto průchodu textově dostupné. Jeho neprovedené čtení se nepoužívá jako důkaz mapování polí. [Bibliografie](zdroje.md#source-oura-hrv-2026) a [evidence ověření](../vyvoj/overeni-dokumentace.md#overeni-oura-klient-router).
