# Model C M3: kalibrace mezi studiemi a vnější ověření

[Vývoj](README.md) · [M2](model-c-m2.md) · [Příznaky a metriky](../medicina/model-c-riziko.md) · [Všechny funkce M3](../reference/backend/model-c-m3.md)

**Současný hlavní běh tohoto historického protokolu je zastaven kontrolou verze labelu před načtením vstupů.** To platí pro předběžnou kontrolu i pro zvolené otevření externích dat. Původní M3 patří starší definici cíle; nesmí být opakován s opraveným labelem pod stejnou autoritou. Nové hodnocení potřebuje samostatně přezkoumaný a předem určený protokol. [Kontrakt](../medicina/model-c-kontrakt.md#verze-labelu-a-chráněná-historická-hodnocení) vysvětluje tuto hranici.

Zachovaný skript `model_c_m3_cross_cohort.py` spojuje dva odlišné druhy rozboru. Z již existujících predikčních souborů M2 zkoumá kalibraci a následný inzulin. Pro tři další studie popisuje použití dříve určeného modelu z Loop bez nového přizpůsobení. Výklad níže popisuje celé tělo současného kódu za ochrannou závorou; netvrdí nově provedený skutečný potvrzovací běh. Platnost je vymezena [snímkem](../zmeny/vydani.md).

## Vstupy a jejich původ

M2 část pracuje s DCLP3, DCLP5, Flair a Loop. Nepotřebuje znovu skenovat jejich surové testovací CGM, protože používá uložené labely, pravděpodobnosti, osoby a auditní příznaky. Každý soubor NPZ se hledá podle přesného SHA z manifestu M2. Musí existovat právě jedna shoda; nulová nebo vícenásobná shoda je chyba. Po načtení se ještě porovná logický otisk názvů polí, datových typů, rozměrů a bajtů. Samotný uložený `cache_key` se z výsledku odstraní.

Hlavní postup ověřuje devět pevných vstupních otisků M0/M1-v2/M2 a tabulky MetaboNet. U deníku M2 navíc vyžaduje dokončené jediné otevření, počet pokusů 1, žádný druhý raw scan a žádné následné doladění. Hashování celého souboru tabulky je čtení bajtů pro provenienci; není totéž jako nový výběr a rozbor testovacích výsledků.

Specifikace má vlastní pevný SHA. Její verifier kontroluje předchozí zmrazení, zákaz surového M2 reskenování, přesné externí studie, očekávaný otisk Loop modelu a definice rizikových pásem. Celý hash specifikace neznamená, že verifier samostatně porovnává každou její číselnou podmínku se všemi runtime konstantami.

## Model a externí výběr

Zachovaná větev připraví pouze vývojové osoby Loop, znovu je rozdělí na finální fit a kalibraci postupem [M2](model-c-m2.md#finální-učení-pouze-na-vývojových-osobách) a vytvoří modely. Logický otisk výsledného naučeného stavu se musí přesně rovnat zmrazenému otisku Loop modelu. Jinak se nepokračuje. Tím se nepovoluje hledání nové nejlepší varianty na externích výsledcích.

Externí studie jsou v tomto protokolu pevně PEDAP, ReplaceBG a T1D-UOM. Výběr přečte ID osob, které mají alespoň jeden nenulový platný bolus větší než nula. Nevytváří při něm ještě budoucí CGM label. Seznam se setřídí a porovná počet i kanonický hash: zmrazený protokol očekává 65, 208 a 14 osob. Jsou to podmínky identity původního vstupu, nikoli nové ověřené počty dnešní kohorty.

Primární logistika, sekundární LightGBM, base-rate i rizika pravidla pocházejí z vývojového Loop fitu. Externí studie se nepoužijí pro přepočítání kalibrace, výběr příznaků nebo rizikového prahu. Nejsou spojeny do jednoho trénovacího souboru.

## Jednorázová příprava externích predikcí

Hlavní funkce vyžaduje právě jeden režim, odmítne existující šestici výstupních cest i existující externí adresář a poté kontroluje historický label. V zachovaném pokračování by po kontrole vstupů, Loop fitu a výběru externích ID sestavila předotevírací manifest. Předběžná kontrola by pouze vypsala jeho otisk a výsledek; vývojová cache však může během přípravy zapisovat. Dnešní hlavní běh je zastaven dříve.

Před skutečným externím skenováním by se uložil manifest a výhradně vytvořil deník `EXTERNAL_OPEN_IN_PROGRESS`. Každá ze tří studií by následně měla jeden scanner průchod a jeden predikční soubor. Ochrana existujících cest a výhradního deníku má stejný místní rozsah a stejné meze obnovy jako [M2](model-c-m2.md#předotevírací-manifest-a-nevratná-hranice).

Scanner vyžaduje souvislé bloky osob a přesnou přítomnost vybraných ID. Čte čas, CGM a bolus pro původní builder 51 příznaků a navíc věk a údaje o způsobu léčby. Věkové a léčebné údaje používá jen pro tabulky výsledků, nikoli jako predikční vstupy. Příklady řadí podle osoby a času; uchová i souhrny osob bez hodnotitelného okna.

Predikční soubor je kopií připravených polí bez matice příznaků, doplněnou o čtyři vektory pravděpodobností v `float64`. Pomocník zde nemá vlastní kontrolu konečnosti predikcí, jakou má M2. Další metriky mají svou validaci, ale pouhé vytvoření této struktury samo neznamená, že jsou všechny pravděpodobnosti použitelné. Označení neměnného podkladu popisuje disciplínu hlavního postupu; pole NumPy nejsou technicky uzamčena proti zápisu.

## Kalibrace v pěti pásmech

Kromě bias, ECE a Brierova skóre se posuzují pevné pravděpodobnostní intervaly:

| Pásmo | Přesné zařazení pravděpodobnosti |
|---|---|
| Pod 1 % | 0 ≤ p < 0,01 |
| 1 až pod 2 % | 0,01 ≤ p < 0,02 |
| 2 až pod 5 % | 0,02 ≤ p < 0,05 |
| 5 až pod 10 % | 0,05 ≤ p < 0,10 |
| Nejméně 10 % | 0,10 ≤ p ≤ 1 |

V každém pásmu se počítá počet příkladů a pozitivních výsledků, průměrná předpověď, pozorovaná četnost, absolutní rozdíl a podhodnocení rizika. Prázdné pásmo má číselné souhrny `None`. Podporované pásmo vyžaduje alespoň 200 příkladů a 20 pozitivních výsledků. Aby prošlo, absolutní chyba i podhodnocení nesmějí překročit 3 procentní body.

Celý panel musí mít alespoň jedno podporované pásmo a všechna podporovaná pásma musejí projít. Nepodporovaná pásma zůstávají popisná; nedostávají výsledek PASS a jejich absence se nezaměňuje za bezpečnost při takovém riziku. Funkce sama neklipuje pravděpodobnosti na 0–1: hodnoty mimo rozsah nebo NaN se do těchto pásem nezařadí.

## Rozbor uložených výsledků M2

Metriky i párová srovnání se nejprve z uložených predikcí přepočítají a jejich kanonický JSON musí být totožný s položkami původního M2 reportu. Nesoulad ukončí vyhodnocení. Je to další důvod, proč změna sdílené metriky nebo labelu neopravňuje automaticky přepsat historický výsledek.

Pro jednu původní M2 studii platí současně tři kohortní kalibrační podmínky — bias nejvýše 1 pp v absolutní hodnotě, ECE nejvýše 1,5 pp a Brier nehorší než base-rate — a úspěch podporovaných rizikových pásem. M3 pro tuto část požaduje nejméně tři procházející studie ze čtyř.

Následná péče se dělí na přesně 0 U, více než 0 a méně než 2 U a nejméně 2 U. Samostatná „clean“ podmnožina zahrnuje méně než 2 U. V ní musejí projít kladné dolní meze CI proti base-rate i pravidlu a tři kalibrační kontroly. Takto mají projít nejméně dvě M2 studie. Podmnožiny používají již existující predikce; žádný nový model se v nich nefitne. Prázdná nebo jednotřídní podmnožina je `NOT_EVALUABLE`.

M2 výsledky byly při návrhu M3 již známé. Tento rozbor je tedy následná analýza uloženého testu, nikoli nové nezávislé potvrzení. Vyřazení následného inzulinu není kontrafaktuální odhad výsledku bez této péče.

## Podmínky jedné externí studie

Externí vyhodnocení vyžaduje obě třídy. Potom počítá devět kontrol: nejméně 8 hodnotitelných osob, 500 příkladů a 20 pozitivních výsledků; kladnou dolní mez rozdílu makro AUPRC proti base-rate i pravidlu; tři stejné kalibrační podmínky a úspěch rizikových pásem. Rovnosti podpůrných minim procházejí, dolní mez CI však musí být ostře větší než nula.

Chybějící celé povinné srovnání znamená neúspěšnou podmínku. Markdown renderer u hodnotitelných tabulek předpokládá existující číselné CI, takže neúplné výsledky mohou později vyvolat chybu při jejich formátování. Samotný stav `EVALUATED` znamená proveditelnost základních metrik, nikoli splněnou celou bránu ani zaručeně kompletní čtenářský report.

Globální přechod pouze k přípravě M4 vyžaduje alespoň tři kalibrované M2 studie, dvě úspěšné M2 clean podmnožiny, dvě procházející nové externí studie, žádné opakované surové otevření M2 a žádné doladění po výsledku. Kód nadále neexportuje registry bundle a serving zůstává nepovolen.

## Věk a způsob léčby

Za osobu se nejprve shromáždí množina různých konečných hodnot věku z celého čteného záznamu. Z těchto unikátních hodnot se vezme medián. Není to medián vážený četností řádků ani věk k času každé dávky. Například mnoho řádků s věkem 10 a jediný s věkem 70 dá medián unikátních hodnot 40. Chybějící věk je `unknown`; další pásma jsou pod 18, 18 až pod 40, 40 až pod 65 a nejméně 65 let.

Léčba se určuje textovou shodou s prioritou AID, pak MDI, pak SAP; jinak `unknown`. AID pozná text `aid` v modalitě nebo `control-iq` v algoritmu. MDI pozná `mdi` nebo `multiple daily injections` v zařízení. Nejde o ověření skutečné léčby lékařem a kombinovaná historie osoby se nerozdělí po jednotlivých dávkách.

Podskupina je označena jako podporovaná při alespoň 500 oknech a 20 pozitivních výsledcích. Kalibrační souhrn může mít i menší skupina, pokud obsahuje obě třídy; renderer zobrazuje pouze podporované skupiny s dostupnou kalibrací. Jednotřídní skupina může splnit početní minimum a přitom mít kalibraci `None`. Tyto tabulky nemění globální bránu a nejsou modelovými příznaky.

## Kontrola shodných dnů

Pro každý kalendářní den vezme scanner konečná CGM měření, seřadí je a u duplicitního času ponechá nejnižší hodnotu. Den potřebuje alespoň 100 různých časů. Hashuje časové odstupy od prvního měření v celých sekundách a CGM na šest desetinných míst; skutečné datum a absolutní začátek nejsou součástí otisku. Stejný průběh posunutý na jiný den proto může mít stejný otisk.

Audit hlásí otisk vyskytující se ve více externích studiích. Opakování uvnitř jedné studie do této kategorie nezapočítá. Ukáže nejvýše 100 skupin kolizí a zvlášť uvede, zda seznam zkrátil. Kontrola se vztahuje jen na nově připravené externí soubory. Záměrně neporovnává jejich surové CGM s původními čtyřmi M2 kohortami.

**Počet kolizí není součástí globální rozhodovací brány.** M3 jej reportuje, ale úspěch ostatních komponent sám neprokazuje nezávislost populací. Absence přesných denních shod rovněž není důkazem, že ve dvou zdrojích nemůže být stejný člověk.

## Výstupy a ověření dokumentace

Hlavní postup dvakrát provede rozbor stejných M2 a externích predikcí a audit shodných dnů; porovná kanonické JSON bajty. Dvakrát také sestaví SVG kalibračních křivek a vyžaduje totožné bajty. Graf má nejvýše sedm panelů v mřížce 2 × 4, porovnává průměrné riziko a skutečnou četnost a velikostí bodu naznačuje počet oken. Zobrazuje neprázdná pásma, včetně těch bez dostatečné podpory; bod v grafu proto sám není PASS.

SVG renderer vrací bajty z dočasného souboru; hlavní funkce až poté provádí finální atomický zápis. Výsledkový JSON, Markdown, SVG a manifest se ukládají jednotlivě a nakonec se deník označí `EXTERNAL_OPENED_ONCE_COMPLETE`. Sada není transakční. Pevné datum a obecné věty šablony nenahrazují důkaz provedení. Pevný seznam historicky vyřazených zdrojů v tomto reportu platí pro daný protokol; novější opravy jednotlivých adaptérů nejsou automatickou změnou jeho výběru.

Dokumentační běh provedl 67 kontrol původních funkcí: současné odmítnutí hlavního běhu, Arrow scanner nad vymyšlenými daty, metadata, otisky dnů, syntetické NPZ, podpůrné meze, skutečné metriky a bootstrap a Markdown renderer. Predikční pomocník měl pro své oddělené kontroly výslovně zadaný syntetický prediktor. Skutečné M2 predikční soubory, nové veřejné kohorty, hlavní běh za závorou, trénink modelu ani SVG renderer nebyly při tomto ověření spuštěny.

Samostatný [vývoj kalibrace M3-v2](model-c-m3-v2.md) zkoumá osm metod na vývojových cache. Jeho vybraná hypotéza nemění potvrzovací verdikt tohoto protokolu.
