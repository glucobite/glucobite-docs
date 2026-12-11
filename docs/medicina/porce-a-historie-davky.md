# Převod porce a kontrola dávky proti historii jídla

[Medicínská a matematická příručka](README.md) · [Celý návrh](davka.md) · [Technický průchod](../technika/bolus-pomocne.md) · [Reference](../reference/backend/bolus-pomocne.md)

ID: CALC-PORCE-HISTORIE. Účel: přepočítat skutečně zadané množství a historické dávky na společný základ pro aktivní větev „Z historie“ a určit mez G12. Stav: aktivní serverová matematika při dostupné historii. Výstupem této karty není finální dávka. Vlastník: dávkovací služba; implementace `backend/services/bolus_calculator_service.py`, zejména `_resolve_portion_multiplier`, `_protocol_portion_value`, `_normalize_first_doses`, `_history_dose_limit`, a jejich volající `suggest_dose`. Platnost podle [snímku V1](../zmeny/vydani.md).

## Data, jednotky a předzpracování

| Vstup | Původ a význam | Podmínky |
|---|---|---|
| `portions` | Dnešní skutečné množství jídla z požadavku | Kladné konečné číslo; název neznamená počet katalogových porcí |
| `portion_unit` | Volitelná jednotka klienta | Text; normalizuje se trim/lowercase/koncové tečky |
| `catalog_portion_value` a jednotka | Referenční porce katalogového jídla | Pro poměr musí být hodnota konečná kladná |
| Historické první dávky, U | Předem vybrané protokoly stejného jídla | Výběr účtu, úspěchu a skutečných podání dělá volající, nikoli helper |
| Historické množství | První akce `type=meal` v každém protokolu | Konečné kladné `portions`; bez něj fallback na katalogovou porci |

Helpery neprovádějí deduplikaci, časové okno ani hodnocení úspěšnosti jídla. Předvýběr protokolů a jejich počet vysvětluje [návrh dávky](davka.md) a [historie jídla](../uzivatel/historie-jidla.md). Normalizace očekává spárované seznamy dávky/množství; `zip` jinak tiše vynechá nepárový konec. U první meal akce s neplatným množstvím vrátí parser None a nehledá další meal akci.

## Matematika a všechny větve převodu

```text
násobek = skutečné množství / katalogová porce
historická dávka na katalogovou porci_i = dávka_i × katalogová porce / tehdejší množství_i
průměr = aritmetický průměr normalizovaných prvních dávek
jídelní základ = round(průměr × dnešní násobek, 1)
mez G12 = 3 × max(platné původní první dávky) + 2 U
```

Poslední řádek používá původní dávky, nikoli normalizované hodnoty. Je použitelný až při třech konečných kladných prvních dávkách. G12 pak porovnává **jídelní základ**, nikoli součet s korekcí a IOB. Při `jídelní základ > mez` volající ukončí celý požadavek před větví ICR, i se zadanými sacharidy; rovnost není překročení. G12 není oříznutí výsledku na tuto mez.

| Podmínka převodu | Výsledek a důvod |
|---|---|
| Množství nekladné, nefinitní nebo nepřevoditelné | Neurčitý násobek, `invalid_portions` |
| Katalogová porce platí, obě známé jednotky se liší | `unit_mismatch` |
| Platný poměr větší než 20 | `portion_over_catalog_multiple` |
| Platný poměr nejvýše 20 | Poměr, `catalog` |
| Katalogová porce chybí/neplatí a některá známá jednotka je měřená | `measured_unit_without_catalog` |
| Bez katalogu, neměřená/neznámá jednotka a množství >10 | `unresolved_large_portions` |
| Bez katalogu, zbývající množství nejvýše 10 | Původní číslo, `legacy_no_catalog` |

Měřené zápisy v implementaci jsou g, gram, gramy, gramu, gramů, kg, ml, mililitr, mililitry, l, litr, litry, dl. Seznam je rozpoznávač chybějící reference, nikoli převodník jednotek. `kg` a `g` se tedy při přítomnosti obou jednotek neshodují; stejně tak `gram` a `g`. Pokud jednu jednotku neznáme, porovnání se neprovede. U fallbacku se nepoužívá whitelist počitatelných jednotek; projde i neznámý zápis, je-li množství v limitu.

Normalizace historických dávek použije místo neplatné katalogové porce referenci 1. Při neznámém tehdejším množství nechá danou dávku beze změny. Nepřevoditelnou dávku nahradí nulou; negativní či nefinitní číslo však sama neodfiltruje. Následná kontrola G12 naopak filtr konečných kladných dávek má. Rozdíl patří k předpokladům správně připravených dat; tato kapitola nedokládá skutečný výskyt chybných záznamů.

## Syntetické příklady

**Společná reference:** katalog 300 g, historické dávky 4 U při 100 g a 6 U při 150 g. Obě se normalizují na 12 U na katalogovou porci. Dnešních 150 g dává násobek 0,5 a jídelní základ 6,0 U. Přepočet pouze dnešního množství bez normalizace historie by míchal různé referenční porce. V příkladu jsou jen dvě dávky, takže G12 samostatně nemá potřebné minimum.

**G12:** původní první dávky 2, 4 a 6 U dávají mez `3×6+2 = 20 U`. Jídelní základ 20,0 U mez nepřekračuje, 20,1 U ano. Toto číslo není klinicky doporučená ani maximální bezpečná dávka konkrétního člověka; je to reprodukovatelný příklad programové brány.

**Rozpoznání gramáže:** 150 g při katalogových 100 g → 1,5. Dva tisíce při katalogových 100 → 20, ještě povoleno; 2 001 → zamítnuto. Bez katalogové porce je i 2 ml neurčitý vstup pro tuto historickou větev. Neurčitý poměr sám neznamená, že chybějí použitelné sacharidy pro oddělenou gramovou větev.

## Parametry, přesnost a interpretace

Limity poměru 20, fallback množství 10, minimum tří dávek a výraz `3×max+2 U` jsou pevné aplikační konstanty, nikoli uživatelské nastavení. Samotné helpery poměru a normalizace nezaokrouhlují. Volající zaokrouhluje jídelní základ na jednu desetinu a informativní průměr na dvě; Python používá své standardní zaokrouhlování binárních floatů. Výsledek ještě prochází korekcí, IOB a dalšími ochranami popsanými v [celkové kartě](davka.md).

Výstup None znamená neodvoditelný podklad nebo nedostatečnou historii, nikoli potřebu nula. Úspěch protokolu je interní vyhodnocení programu; sám nedokládá bezpečnost násobku jeho dávky. Stará, chybně přiřazená nebo nesrovnatelná historie může měnit význam i při správné aritmetice. Měření porce, párování podání a soulad katalogu proto zůstávají součástí původu dat.

## Podklady, použitelnost a ověření

Převod poměrem je rozměrová aritmetika: stejné jednotky se zkrátí. Výběr historické reference, fallbacky a uvedené prahy jsou vlastní heuristiky GlucoBite. Při tvorbě dokumentace nebyla nalezena ani provedena klinická validace těchto konkrétních koeficientů pro definovanou populaci. Obecné zdroje o inzulinu neopravňují označit právě hranice 20/10/3+2 jako doporučení odborné společnosti. [Evidence zdrojů](zdroje.md) odděluje obecná tvrzení od místních pravidel.

Původní helpery a navazující výpočty byly prověřeny ve 131 izolovaných případech celého pomocného ověření, včetně uvedených porcí, mezí, chybějících údajů, nul a nežádoucích typů. Číselné porovnání evidence normalizuje float na 10 desetinných míst; nijak nepřepisuje výpočet aplikace. [Souhrn ověření](../vyvoj/overeni-dokumentace.md#overeni-bolus-pomocne) vymezuje jeho rozsah. Celý serverový návrh s DB, telefonní průchod a odborné posouzení nebyly při tvorbě dokumentace vykonány.

Kódové kořeny převodu a G12 jsou doložené 31. července 2026, aktuální význam je ověřen proti současnému manifestu. [Technická časová platnost](../technika/bolus-pomocne.md) rozlišuje skutečné commity od dat v komentářích. Otevřený nález trendové brány FIND-D3-600 se týká společné korekce, nikoli této aritmetiky porcí.

Navazující [celý serverový průchod](../technika/bolus-navrh-jidla.md) vykonal i G12 s původními SQL/ORM v RAM: tři dávky po 4 U a poměr 4 odmítly celý požadavek ještě před voláním ICR. Poměr 3,5 se základem 14 U mez nepřekročil. To rozšiřuje dřívější helperové ověření; skutečný HTTP/telefonní průchod zůstává neprovedený.
