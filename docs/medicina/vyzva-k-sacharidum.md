# Gramáž ve výzvě k sacharidům

[Medicínská a matematická příručka](README.md) · [Celý návrh dávky](davka.md) · [Technický průchod](../technika/bolus-omezeni-iob.md) · [ISF](isf.md)

ID: CALC-VYZVA-SACHARIDY. Stav: aktivní výstup serverové větve výzvy po rozhodnutí volajícího. Účel: popsat číslo `recommended_carbs_g`, které doprovází nulový návrh inzulinu. Implementace: `_save_eat_carbs_response`, `_isf_pro_radu_k_jidlu`, `_prebytek_pro_radu_k_jidlu` a sdílené guardy v `backend/services/bolus_calculator_service.py`. Platnost podle [snímku V1](../zmeny/vydani.md).

Tato karta popisuje pravidlo programu. Nejde o individuální doporučení léčby. Samotné kladné minimum 5 g z této rovnice není důkazem, že daný člověk potřebuje další sacharidy. Rozhodnutí, zda vůbec výzvu zobrazit, musí být posouzeno spolu s předchozí výpočetní větví a dostupností vstupů.

## Tři různé nulové výsledky

| Situace | Jaký je význam |
|---|---|
| Čistá potřeba je intervalově přesná nula | Návrh 0 U bez automatické výzvy k jídlu |
| Kladnou potřebu snížil G2 pod nulu nebo do nulového intervalu | Nula „na stropu“ s důvodem aktivního inzulinu; sama není výzvou k sacharidům |
| Volající rozhodl o skutečné větvi přebytku | Vstup do `_save_eat_carbs_response`; dopočte gramáž výzvy |

Úvodní hypo hard-block má samostatnou větev a pevný údaj 15 g popsaný v [celkovém pořadí](davka.md). Není odvozen níže uvedenou rovnicí 5–40 g. Ani tato výzva sama nezapisuje skutečně snědené cukry; jejich záznam je jiný průchod [léčby hypo](../uzivatel/lecba-hypo.md).

## Vstupy a jejich původ

Vstupem je již vypočtený přebytek inzulinu v U, použitý ISF v mmol/l na U, evidence nevybraných nočních kandidátů ISF, korekční cíl a komponenty návrhu. Dále se předávají CGM, IOB, trend, historický průměr a počty, jistota, seznam ochran a případné srovnávací hodnoty. Helper znovu nečte senzor, nekontroluje čas vstupu a nevybírá protokoly. Čerstvost, nejistota evidence a případně chybějící ISF musejí zůstat součástí výstupu; nulový návrh je automaticky neodstraňuje.

ISF rady vybírá `_isf_pro_radu_k_jidlu`. K běžnému ISF přidá dostupné hodnoty `noc_isf_nepouzit` a `noc_dalsi_nepouzit` a vezme maximum. Bez truthy původního ISF vrátí jeho prázdnou/nulovou hodnotu. Jde o větev gramáže; zpětně neupravuje původní inzulinovou dávku ani její korekci. Předpokládá smysluplné kandidáty od předchozího výběru ISF, není samostatným validátorem cizích parametrů.

## Výpočet v pořadí

Nejprve se případně přepočte přebytek pro gramy. To nastane jen pokud existuje původní ISF, větší ISF rady, původní korekce je záporná a cíl není None. Jinak se přebytek ponechá.

```text
korekce_rady = round((CGM − cíl) / ISF_rady, 1)
čistá_potřeba_rady = round(jídelní_základ + korekce_rady + odečet_IOB + trend, 1)
čistá_potřeba_rady = sdílené_guardy(čistá_potřeba_rady, relativní_strop=None, IOB=0, TDD=None)
přebytek_pro_gramy = round(min(původní_přebytek, max(0, −čistá_potřeba_rady)), 1)
```

V této přepočtové cestě je podstatný G4 při CGM<4,5, který násobí i zápornou potřebu 0,8 a zaokrouhlí na desetinu. Nepřičítá se nový aktivní inzulin a neaplikuje se podílový strop TDD, protože tato volba parametrů je výslovně nulová/prázdná. Přepočet nesmí dát více než původní přebytek ani méně než 0. Nerozhoduje znovu, zda výzva vznikne.

Potom:

```text
faktor = max(5, 3 × ISF_rady), pokud je ISF_rady truthy
faktor = 10, pokud ISF_rady chybí nebo je nulový
gramy = round(max(5, min(přebytek_pro_gramy × faktor, 40)))
```

Faktor slouží zde jako číselný převod U na g podle vlastní heuristiky. Koeficient 3 není odvozen z jednotek ISF samotného; rozměrový popis ISF neprokazuje klinickou správnost tohoto převodu. Výstup je celé číslo 5–40 g; Python round bez druhého argumentu používá standardní zaokrouhlování na celé číslo. Minimum se aplikuje i při nulovém přepočteném přebytku, pokud se tento helper již zavolal.

## Syntetické příklady s mezikroky

| Vstup do této větve | Mezivýsledek | Výstup |
|---|---|---:|
| Přebytek 2 U, ISF rady 2 | Faktor 6; součin 12 | 12 g |
| Přebytek 0,1 U, ISF rady 2 | Součin 0,6; dolní omezení 5 | 5 g |
| Přebytek 100 U, ISF rady 2 | Součin 600; horní omezení 40 | 40 g |
| Přebytek 2 U, bez ISF | Fallback faktor 10; součin 20 | 20 g |
| Přebytek 2 U, ISF rady 1 | Minimum faktoru 5; součin 10 | 10 g |

**Noční přepočet:** původní ISF 2, ISF rady 4, CGM 4, cíl 6, původní korekce−1 U, jídelní základ 2 U, odečet IOB−3 U, trend 0 a původní přebytek 1,6 U. Nová korekce rady je−0,5 U. Potřeba rady je−1,5 U; G4 ji upraví na−1,2 U. Přebytek pro gramy je 1,2 U, faktor 12, součin 14,4 g a konečný výstup 14 g. Původní rozhodnutí o inzulinové dávce se tímto dílčím přepočtem nezmění.

Příklady jsou smyšlené kontrolní vstupy. Nejsou určené k osobnímu dávkování nebo léčbě konkrétní hypoglykémie.

## Výstup, evidence a omezení

Server vytvoří `BolusSuggestion` se suggested_dose=0 a M279_eat_carbs, uloží vstupní komponenty, použité ISF a cíl a případné hodnoty nanečisto. Po commitu a refresh vrátí `eat_carbs_instead=true`, `recommended_carbs_g`, důvod, rozklad a původní příznaky jistoty/čerstvosti. Gramy výzvy nemají vlastní sloupec v tomto modelu. Návrh není injekcí ani skutečně zaznamenaným příjmem cukru.

Podklady tohoto pravidla jsou aktuální zdroj a časová osa projektu. Konkrétní faktor 3, fallback 10, minimum faktoru 5 a meze 5–40 g jsou vlastní heuristiky, pro které tato dokumentace nedokládá klinickou validaci v určené populaci. Obecná doporučení pro léčbu hypoglykémie nejsou důkazem této personalizované rovnice; nelze je zaměnit. Odborná revize jejich vhodnosti zůstává neprovedená. [Evidence zdrojů](zdroje.md) vede tato omezení odděleně.

[110 kontrol pomocného ověření](../vyvoj/overeni-dokumentace.md#overeni-bolus-omezeni-iob) zahrnulo původní výpočet gramáže, noční přepočet, meze, uložený nulový návrh a chyby před/po commitu. Starší helpery ISF byly znovu použity, nikoli podruhé započteny jako nové karty. Nebyl proveden celý HTTP průchod, skutečné podání, klinické porovnání ani nový test na telefonu. Poslední platná formulace vychází z aktuálního kódu; postup úprav uvádí [technická kapitola](../technika/bolus-omezeni-iob.md).
