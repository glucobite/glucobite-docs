# Úplná reference Přehledu a obnovy

[Uživatelský průchod](../../uzivatel/prehled-obnova-a-karty.md) · [Architektura](../../technika/prehled-karty-a-obnova.md) · [Zobrazovací pravidla](../../medicina/prehled-vizualni-pravidla.md)

Oblast obsahuje celé čtyři zdrojové moduly. Zachovává 254 existujících identit a navrhuje 69 nových. Všech 323 jednotek má individuální výklad osmi polí; 87 datových polí má oddělené kontrakty.

| Část | Jednotky | Účel |
|---|---:|---|
| [Společná obnova Přehledu](obnova-prehledu.md) | 14 | Sdružuje signál obnovy karet po skutečném návratu aplikace z pozadí. |
| [Stránka Přehledu a rozvržení](prehled-stranka.md) | 44 | Poskytuje vstupní obrazovku Přehledu a její bloc. |
| [CGM karta, priorita a graf Přehledu](prehled-cgm-a-graf.md) | 68 | Zobrazuje CGM, stáří, prioritu zdrojů a graf; připravuje také vstupy upozornění při korekci. |
| [Oura, ranní výsledek a IOB na Přehledu](prehled-oura-a-iob.md) | 64 | Zobrazuje poslední dostupný Oura readiness a teplotní odchylku. |
| [Poslední záznamy, náplně a zásoby Přehledu](prehled-zaznamy-a-zasoby.md) | 71 | Skládá poslední záznamy, hlídá skryté IOB upozornění a vykresluje náplně, zásoby i termín kontroly. |
| [Životnost senzoru na Přehledu](prehled-zivotnost-senzoru.md) | 16 | Určí varovnou životnost zaznamenaného senzoru. |
| [Staticky čtené testy obnovy Přehledu](obnova-prehledu-testy.md) | 46 | Registruje izolované testy obnovy Přehledu. |
