# Bibliografie a meze citovaných tvrzení

[Technický zdroj SOURCE-LOCAL-TIMEZONE-0-9-4](../technika/casove-pasmo-telefon-profil.md#source-local-timezone-0-9-4) dokládá inicializaci místní zóny; nepředstavuje klinický podklad.

[Matematická příručka](README.md)

Identifikátory `L…` zachovávají registr citací reportu; `SOURCE-…` označují další ověřované podklady. Číslo citace vytištěné v reportu vzniká podle prvního výskytu a nemusí mezi dvěma reporty označovat stejnou publikaci. Rozhoduje úplná citace a stabilní ID.

Stav kontroly uvádíme pro konkrétní tvrzení. Pouhý odkaz na článek neopravňuje připsat mu nepřečtenou konstantu. Projektové heuristiky zůstávají označené i vedle standardních klinických ukazatelů.

## L1-18

**Citace:** American Diabetes Association Professional Practice Committee. Standards of Care in Diabetes—2026. Section 9, Pharmacologic Approaches. Diabetes Care. 2026;49(Suppl 1):S183-S215. doi:10.2337/dc26-S009

[Zdroj](https://diabetesjournals.org/care/article/49/Supplement_1/S183/163934/9-Pharmacologic-Approaches-to-Glycemic-Treatment)

**Vztah k dokumentaci:** Kontext TDD a podílu bazálu v inzulinové léčbě dospělého DM1.

**Pasáž:** Pharmacologic Therapy for Adults With Type 1 Diabetes, odstavec o obvyklé celkové dávce a tabulka 9.1.

**Populace a rozsah:** Dospělí s DM1, individuální plán bazální a prandiální léčby.

**Omezení:** Nevaliduje vlastní detekční meze, automatický návrh, pediatrii ani univerzální nastavení ostatních populací.

**Dostupnost a kontrola (2026-10-18):** Přečtena konkrétní pasáž původního indexovaného textu a tabulka; ne celý dlouhý článek. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Vydání 2026. Úzké hledání errata podle DOI nenašlo doloženou relevantní opravu; absence všech změn není prokázána.

[Použití v reportu](report-klinicke-popisky.md).

## L1-19

**Citace:** Holt RIG, DeVries JH, Hess-Fischl A, et al. The management of type 1 diabetes in adults. A consensus report by the American Diabetes Association (ADA) and the European Association for the Study of Diabetes (EASD). Diabetologia. 2021;64(12):2609-2652. doi:10.1007/s00125-021-05568-3

[Zdroj](https://doi.org/10.1007/s00125-021-05568-3)

**Vztah k dokumentaci:** Starší klinický kontext léčby hypo; aktuální návaznost viz SOURCE-ADA-EASD-2026-ADULTS.

**Pasáž:** Oddíl 8, Treatment of hypoglycaemia; čtena indexovaná pasáž, nikoli celý konsenzus.

**Populace a rozsah:** Dospělí s DM1.

**Omezení:** Nepotvrzuje vlastní gramové převody, UI okna ani klinickou výkonnost GlucoBite.

**Dostupnost a kontrola (2026-10-24):** Přečtená konkrétní primární pasáž a metadata vydavatele; úplný obsah opravy 2021 není přístupný. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Pro posuzovanou léčbu hypo aktuální návaznost ve vydání 2026. Oprava zveřejněná 1.12.2021 (číslo časopisu 2022), DOI 10.1007/s00125-021-05600-6, obsahově nepřezkoumána; nejde o plošné zneplatnění všech pasáží 2021.


## L4-01

**Citace:** Battelino T, Danne T, Bergenstal RM, et al. Clinical Targets for Continuous Glucose Monitoring Data Interpretation: Recommendations From the International Consensus on Time in Range. Diabetes Care. 2019;42(8):1593-1603. doi:10.2337/dci19-0028

[Zdroj](https://pmc.ncbi.nlm.nih.gov/articles/PMC6973648/)

**Vztah k dokumentaci:** Standardní pásma, populačně odlišené cíle a rámec dostupnosti CGM dat.

**Pasáž:** Tabulky 2–3. Přesná hranice TIR versus software je vyložena v kartě report-prahy.

**Populace a rozsah:** Konsenzus odlišuje dospělé T1/T2, starší/vysoce rizikové a těhotenství.

**Omezení:** Nepodporuje vlastní algoritmus časových vah, interpolace mezer, kvalifikace částečných dnů ani klinickou validitu GlucoBite.

**Dostupnost a kontrola (2026-10-18):** Znovu přečtené indexované tabulky původního článku. Přímé PMC vyžaduje kontrolu prohlížeče a PDF se přímo neotevřelo; úplný stažený text se netvrdí. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Srovnáno s L4-20 (ADA 2026). Úzké hledání oprav/stažení nenašlo doloženou relevantní položku; systematické vyloučení se netvrdí.

[Výklad použití v reportu](report-prahy.md).

## L4-02

**Citace:** Danne T, Nimri R, Battelino T, et al. International Consensus on Use of Continuous Glucose Monitoring. Diabetes Care. 2017;40(12):1631-1640. doi:10.2337/dc17-1600

[Primární plný text](https://pmc.ncbi.nlm.nih.gov/articles/PMC6467165/) · [Bibliografie](https://pubmed.ncbi.nlm.nih.gov/29162583/)

**Vztah k dokumentaci:** Historický původ časové podmínky pro [CGM epizody](epizody.md).

**Pasáž:** Oddíl 4, Recommendations, a tabulka 1, řádek 12. Začátek CGM hypoglykemické události vyžaduje hodnoty pod příslušnou hranicí alespoň 15 minut; konec hodnoty alespoň 3,9 mmol/L po dobu 15 minut.

**Populace a metoda:** Doporučení mezinárodního panelu ATTD z roku 2017, založené na posouzení literatury. Jde o konsenzus pro CGM v péči a výzkumu diabetu, nikoli studii konkrétního automatu GlucoBite.

**Omezení:** Shodné číslo 15 neověřuje projektové vážené minuty, extrapolaci podpory krajního bodu, izolovaná měření ani zpracování mezer. Přečtená formulace neurčuje tento softwarový postup. Záznam ze senzoru sám nepotvrzuje symptomy ani klinickou příhodu úrovně 3 vyžadující pomoc další osoby.

**Dostupnost a kontrola (2026-11-05):** Přečten celý primární oddíl 4, metodický úvod a vybraný řádek tabulky v HTML; nikoli supplement, PDF nebo úplný dlouhý článek.

**Aktualizace:** Doložena pouze uvedená definice z roku 2017. Nejnovější klinická doporučení, všechny populační výjimky ani odborné schválení implementace tím nejsou uzavřeny.

## L4-03

**Citace:** Battelino T, Alexander CM, Amiel SA, et al. Continuous glucose monitoring and metrics for clinical trials: an international consensus statement. Lancet Diabetes Endocrinol. 2023;11(1):42-57. doi:10.1016/S2213-8587(22)00319-9

[Zdroj](https://doi.org/10.1016/S2213-8587(22)00319-9)

**Vztah k dokumentaci:** CGM metriky v klinických studiích; odlišit od osobního dávkování.

**Pasáž:** Abstrakt vymezuje CGM jako sledovaný ukazatel nebo doplnění HbA1c v prospektivních klinických studiích; cílem je sjednocení sběru a vykazování výsledků. [Abstrakt v PubMed](https://pubmed.ncbi.nlm.nih.gov/36493795/), [abstrakt v repozitáři spoluautorů](https://kclpure.kcl.ac.uk/portal/en/publications/continuous-glucose-monitoring-and-metrics-for-clinical-trials-an-/).

**Populace a rozsah:** Prospektivní studie u lidí s diabetem podle abstraktu. Podrobné rozdělení populací a výjimky nebyly z plného textu ověřeny.

**Omezení:** Doložen je jen abstraktový účel. Neověřuje projektové hranice, časové váhy, mezery, zotavení ani klinickou platnost aplikace. Úplný článek a vlastní obsah propojené opravy zůstávají nedočtené.

**Dostupnost a kontrola (2026-11-05):** Skutečně přečten abstrakt v PubMed 36493795 a v repozitáři spoluautorů King’s College London. Přímé stránky Lancet a ScienceDirect vrátily 403. Dílčí výňatky ve vyhledávacím indexu nejsou vydávány za plný text. Kopie třetích stran nebyly použity. Stav `primary_abstract_purpose_only_fulltext_and_correction_body_open`.

**Aktualizace:** PubMed výslovně propojuje opravu z roku 2024: DOI 10.1016/S2213-8587(24)00001-9, PMID 38272612. Ověřena metadata, nikoli vlastní obsah; stránky vydavatele vrátily 403. Systematické prověření všech oprav a stažení tím není uzavřeno. [Metadata opravy](https://pubmed.ncbi.nlm.nih.gov/38272612/).

## L4-04

**Citace:** Bergenstal RM, Beck RW, Close KL, et al. Glucose Management Indicator (GMI): A New Term for Estimating A1C From Continuous Glucose Monitoring. Diabetes Care. 2018;41(11):2275-2280. doi:10.2337/dc18-1581

[Bibliografie](https://pubmed.ncbi.nlm.nih.gov/30224348/) · [Primární plný text](https://pmc.ncbi.nlm.nih.gov/articles/PMC6196826/)

**Vztah k dokumentaci:** Původ rovnice GMI byl ověřen dříve. Nový úzký přezkum doplňuje podklad k rozdílu GMI a laboratorního HbA1c.

**Pasáž:** Sekce „How Is GMI Calculated?“ a tabulky 2–3. Pooled regrese vychází z 528 osob s DM1/DM2. V tabulce 3 má 28 % účastníků absolutní rozdíl nejméně 0,5 procentního bodu HbA1c; 95% interval spolehlivosti podílu je 24–32 %. Jde o popis souboru, nikoli pravděpodobnost výsledku konkrétního člověka.

**Omezení:** GMI není laboratorní měření HbA1c. Shoda na populační úrovni nezaručuje shodu jednotlivce, jiné senzory nebo jinou situaci. Publikace nevaliduje datové filtry, kvalifikované dny ani klinickou vhodnost GlucoBite.

**Dostupnost a kontrola (2026-11-05):** Přečteny uvedené primární HTML oddíly a tabulky; nikoli celý supplement. Verze senzorů v hlavním textu a popisku obrázku 1 nejsou popsány shodně, tento detail zůstává otevřený.

**Aktualizace:** [Novější uGMI práce z roku 2026](https://doi.org/10.1007/s00125-026-06739-w) je zde jen bibliografická/abstraktová návaznost. Tento text nedokládá převzetí jiného vzorce do aplikace ani úplné aktuální klinické posouzení.

## L4-06

**Citace:** Klonoff DC, Wang J, Rodbard D, et al. A Glycemia Risk Index (GRI) of Hypoglycemia and Hyperglycemia for Continuous Glucose Monitoring Validated by Clinician Ratings. J Diabetes Sci Technol. 2023;17(5):1226-1242. doi:10.1177/19322968221085273

[Primární článek](https://doi.org/10.1177/19322968221085273) · [Bibliografie PubMed](https://pubmed.ncbi.nlm.nih.gov/35348391/)

**Vztah k dokumentaci:** Původ koeficientů a horní meze [GRI](statistiky.md#gri).

**Pasáž:** Tabulka 2, rovnice 4 a související odstavec (strana 1232): čtyři nepřekrývající se pásma s koeficienty 3,0; 2,4; 1,6; 0,8, horní mez 100.

**Populace a metoda:** 225 inzulinem léčených dospělých a čtrnáctidenní CGM záznamy; model předpovídal hodnocení 330 kliniků. Jde o odvození podle jejich hodnocení, nikoli ověření klinických výsledků.

**Omezení:** Shoda vzorce nedokládá klinickou vhodnost GlucoBite, jeho filtrování dat ani dávkování. Původní soubor nelze automaticky přenést na jiné populace; pozdější klinické studie zde nejsou uzavřeny. Souhrn nenahrazuje jednotlivé metriky a časové profily.

**Dostupnost a kontrola (UTC 2026-11-04):** Přečteny vybrané pasáže primárního textu vydavatele a institucionálního [PDF téhož článku](https://escholarship.org/content/qt7ng0s8wt/qt7ng0s8wt.pdf), nikoli celý článek nebo supplement. Ověření se týká uvedené rovnice a jejích mezí. Dostupnost textu sama neuděluje právo k jeho dalšímu použití.

**Aktualizace:** Publikace online 2022, číslo 2023. Novější konsenzus 2026 (DOI `10.1177/19322968261432498`) zde ověřen jen bibliograficky a abstraktem; nejde o plošnou aktuální klinickou rešerši.

## L4-08

**Citace:** Monnier L, Colette C, Wojtusciszyn A, et al. Toward Defining the Threshold Between Low and High Glucose Variability in Diabetes. Diabetes Care. 2017;40(7):832-838. doi:10.2337/dc16-1769

[Bibliografie a původní abstrakt](https://pubmed.ncbi.nlm.nih.gov/28039172/) · [Autorský accepted manuscript](https://cronfa.swan.ac.uk/Record/cronfa31333/Download/0031333-29112016152645.pdf)

**Vztah k dokumentaci:** Podklad hranice CV 36 %; barvy reportu jsou samostatné aplikační rozhodnutí.

**Pasáž:** Methods s. 4–6, Results s. 7–8 a vybrané Conclusions s. 8–12 v číslování rukopisu. Hranice vznikla jako horní mez CV referenční skupiny, nikoli jako deklarované optimum ROC nebo percentil.

**Populace a metoda:** Retrospektivní observační studie 376 osob T1/T2 v Montpellier; reference 82 osob s T2 na dietě a/nebo inzulinových senzibilizátorech. Hodnoceny byly dva celé dny ze třídenního CGM a průměr jejich denních CV.

**Omezení:** Starší CGM, krátké sledování a jediná metrika omezují přenos výsledků. Studie nedokládá klinickou vhodnost GlucoBite, jeho barev ani dávkování; její protokol nelze automaticky ztotožnit s agregací aplikace.

**Dostupnost a kontrola (2026-11-05):** Skutečně přečteny uvedené vybrané metody, výsledky a omezení v autorském accepted manuscriptu Swansea. Finální text vydavatele nebyl přístupný. Nejde o přezkum celého článku, jeho příloh nebo úplnou aktuální rešerši.

**Aktualizace:** Rukopis uložen 2016; finální citace je z roku 2017. Předchozí abstraktové posouzení zůstává pracovně doložené, nové čtení neuzavírá opravy/stažení ani novější klinické studie.

[Výklad použití v reportu](report-prahy.md).

## L4-09

**Citace:** Kovatchev BP, Cox DJ, Gonder-Frederick LA, Clarke W. Symmetrization of the blood glucose measurement scale and its applications. Diabetes Care. 1997;20(11):1655-1658. doi:10.2337/diacare.20.11.1655

[Zdroj](https://doi.org/10.2337/diacare.20.11.1655) · [Přečtený primární abstrakt](https://pubmed.ncbi.nlm.nih.gov/9353603/)

**Vztah k dokumentaci:** Původ logaritmické symetrizace glykémie pro statistickou analýzu. Přesné odvození konkrétních koeficientů není tímto přezkumem potvrzené.

**Pasáž:** Primární abstrakt v [PubMed](https://pubmed.ncbi.nlm.nih.gov/9353603/) a vybrané Subjects/Procedure, Results a Conclusions z [autorské textové kopie](https://www.researchgate.net/publication/13875133_Symmetrization_of_the_Blood_Glucose_Measurement_Scale_and_Its_Applications), s. 1655–1657.

**Populace a rozsah:** Abstrakt uvádí 127 osob s diabetem 1. typu. Vybrané části metod byly dočteny; úplný protokol se tím nepřejímá.

**Omezení:** Tento rozsah neposkytuje klinické schválení GlucoBite ani potvrzení přesných koeficientů, výběru CGM dat nebo individuálního rizika.

**Dostupnost a kontrola (2026-11-05):** Přečten primární abstrakt a následně vybrané části autorské kopie jako text. Původní nedostupnost PDF vydavatele je zachovaná v pracovním dokladu; autorský PDF také nebyl dostupný. Rozbité OCR není vizuální ověření rovnic nebo tabulek.

**Aktualizace:** Omezené hledání podle DOI a názvu nedoložilo konkrétní opravu této práce; úplná kontrola oprav, stažení a novějšího klinického použití zůstává otevřená.

[Výklad LBGI, HBGI a ADRR](statistiky.md#lbgi-hbgi-a-adrr).

## L4-10

**Citace:** Kovatchev BP, Cox DJ, Gonder-Frederick LA, et al. Assessment of risk for severe hypoglycemia among adults with IDDM: validation of the low blood glucose index. Diabetes Care. 1998;21(11):1870-1875. doi:10.2337/diacare.21.11.1870

[Zdroj](https://doi.org/10.2337/diacare.21.11.1870)

**Vztah k dokumentaci:** LBGI a souvislost s těžkou hypoglykémií.

**Pasáž a populace:** Studie LBGI u 96 dospělých s IDDM používala měsíční SMBG, pak šest měsíců sledování SH.

**Omezení:** Načasování SMBG může zkreslit výsledek. HBGI/ADRR ani aplikační CGM tím nejsou validovány.

**Dostupnost a kontrola (2026-11-05):** [Autorský přepis](https://www.researchgate.net/publication/13483256_Assessment_of_risk_for_severe_hypoglycemia_among_adults_with_IDDM) a [PubMed](https://pubmed.ncbi.nlm.nih.gov/9802735/). Bez vizuálního ověření rovnic/tabulek či klinické aprobace.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-11

**Citace:** Kovatchev BP, Otto E, Cox D, Gonder-Frederick L, Clarke W. Evaluation of a new measure of blood glucose variability in diabetes. Diabetes Care. 2006;29(11):2433-2438. doi:10.2337/dc06-1085

[Zdroj](https://doi.org/10.2337/dc06-1085)

**Vztah k dokumentaci:** ADRR: průměr denních součtů maxima nízké a vysoké rizikové větve. Původní ověření je ze SMBG, nikoli automatická validace CGM aplikace nebo GRI.

**Pasáž:** Metody (s. 2434) popisují denní maxima; Výsledky (s. 2435) a tabulky 1–2 (s. 2437) zachycují původní ověření. Závěry (s. 2435–2438) vymezují použití. Dočtený je [veřejný přepis autorčina původního článku](https://www.researchgate.net/publication/6729927_Evaluation_of_a_New_Measure_of_Blood_Glucose_Variability_in_Diabetes); čitelnost všech rovnic v PDF doložena není.

**Populace a rozsah:** Archivní SMBG: vývojová sada 39 osob s DM1 a 31 s DM2; oddělená validační sada 254 s DM1 a 81 s DM2. První měsíc určil index, další tři měsíce sloužily k porovnání s budoucími nízkými a vysokými záznamy. Zdroj není ověřením přenosu na dnešní husté CGM řady.

**Omezení:** Doložená je denní agregace a původní SMBG validační rámec. Přepis má neuzavřenou čitelnost škálování rizikové funkce a odlišně vyjádřené krajní body počtu dnů/kategorií; nejde o potvrzení každé numerické konstanty, dnešního filtru dnů, CGM použití, léčebného rozhodnutí ani účinku zpětné vazby.

**Dostupnost a kontrola (2026-11-05):** Abstrakt ověřen přes [PubMed 17065680](https://pubmed.ncbi.nlm.nih.gov/17065680/). Publisher PDF byl nedostupný; skutečné čtení Methods/Results/Conclusions vychází z autorčina vloženého přepisu. Stav `primary-article-author-mirror-transcription-bounded-OCR-limits`.

**Aktualizace:** Cílené hledání přímo přiřazené opravy či stažení je omezené; systematická kontrola zůstává neuzavřená.

## L4-14

**Citace:** Molnar GD, Taylor WF, Ho MM. Day-to-day variation of continuously monitored glycaemia: a further measure of diabetic instability. Diabetologia. 1972;8(5):342-348. doi:10.1007/BF01218495

[Zdroj](https://doi.org/10.1007/BF01218495)

**Vztah k dokumentaci:** MODD; původ metriky, nikoli specifický toleranční algoritmus GlucoBite.

**Pasáž:** Methods, s. 343–344; Comment, s. 345–347. MODD průměruje absolutní rozdíly pětiminutových hodnot párovaných o 24 hodin později.

**Populace a rozsah:** 22 vyšetření u 13 osob; 48hodinové kontinuální měření krevní glukózy za standardizovaných podmínek.

**Omezení:** Malý historický soubor a dvě po sobě jdoucí 24hodinová období. Nejde o validaci dnešního intersticiálního CGM, tolerančního párování, nulového výsledku bez párů ani implementace GlucoBite. Citované studie nebyly jednotlivě přezkoumány.

**Dostupnost a kontrola (2026-11-05):** Vybrané oddíly [primárního PDF vydavatele](https://link.springer.com/content/pdf/10.1007/BF01218495.pdf) byly dočteny jako parsovaný text. Obrázky nebyly vizuálně ověřeny. Stav `primary-selected-MODD-method-read`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-15

**Citace:** Wojcicki JM. "J"-index. A new proposition of the assessment of current glucose control in diabetic patients. Horm Metab Res. 1995;27(1):41-42. doi:10.1055/s-2007-979906

[Zdroj](https://doi.org/10.1055/s-2007-979906)

**Vztah k dokumentaci:** Historická metrika; ověřit aktuální dostupnost před převzetím do příručky.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-16

**Citace:** Bergenstal RM, Ahmann AJ, Bailey T, et al. Recommendations for standardizing glucose reporting and analysis to optimize clinical decision making in diabetes: the Ambulatory Glucose Profile. J Diabetes Sci Technol. 2013;7(2):562-578. doi:10.1177/193229681300700234

[Zdroj](https://doi.org/10.1177/193229681300700234)

**Vztah k dokumentaci:** AGP – souhrnný profil, nikoli jeden naměřený den.

**Pasáž:** „Modální den“ skládá záznamy více dnů podle denního času; samostatný denní pohled zobrazuje konkrétní dny (s. 573–574, Part 2/3).

**Populace a rozsah:** Doporučení expertního panelu, hlavně CGM/T1DM; otázky specifické pro SMBG ponechává dalšímu rozpracování. Nejde o novou pacientskou kohortu.

**Omezení:** Historický návrh nedokládá implementaci GlucoBite ani současné prahy nebo klinickou vhodnost.

**Dostupnost a kontrola (2026-11-05):** Vybrané pasáže [primárního vydavatelského PDF](https://journals.sagepub.com/doi/pdf/10.1177/193229681300700234) skutečně přečteny. Bez úplného či vizuálního posouzení všech tabulek a obrázků. Stav `primary-selected-passages-read`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.


## L4-17

**Citace:** Johnson ML, Martens TW, Criego AB, et al. Utilizing the Ambulatory Glucose Profile to Standardize and Implement Continuous Glucose Monitoring in Clinical Practice. Diabetes Technol Ther. 2019;21(S2):S217-S225. doi:10.1089/dia.2019.0034

[Zdroj](https://doi.org/10.1089/dia.2019.0034)

**Vztah k dokumentaci:** AGP 2019: popis metrik, souhrnného a denního zobrazení a zavádění CGM do klinické praxe. Citované prediktivní asociace nejsou novou validací konkrétní aplikace.

**Pasáž:** Oddíly o společných metrikách, tabulka 1, popis AGP a zavádění CGM do praxe. Modální souhrn a jednotlivé denní profily mají různé role.

**Populace a rozsah:** Klinický kontext DM1 a DM2, zejména intenzivní inzulinová léčba, s diskusí širšího využití CGM. Článek shrnuje citované studie a institucionální zkušenost autorů; nepředkládá zde novou společnou pacientskou validační kohortu.

**Omezení:** Převzaté výsledky jednotlivých citovaných studií tímto čtením nebyly samostatně znovu ověřeny. Historický report z roku 2019 a jeho doporučení nedokládají aktuální implementaci GlucoBite, numerickou shodu algoritmů, validaci predikce, univerzální prahy ani léčebné schválení.

**Dostupnost a kontrola (2026-11-05):** Vybrané oddíly [primárního HTML vydavatele](https://journals.sagepub.com/doi/10.1089/dia.2019.0034) a tabulka 1 skutečně dočteny. PDF ani obrázek reportu nebyly vizuálně ověřeny. Stav `primary-selected-AGP2019-implementation-read`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-19

**Citace:** Riddlesworth TD, Beck RW, Gal RL, et al. Optimal Sampling Duration for Continuous Glucose Monitoring to Determine Long-Term Glycemic Control. Diabetes Technol Ther. 2018;20(4):314-316. doi:10.1089/dia.2017.0455

[Hlavní vydavatelský PDF](https://journals.sagepub.com/doi/pdf/10.1089/dia.2017.0455?cf-mal-redirected=true) · [Abstrakt a bibliografie vydavatele](https://journals.sagepub.com/doi/abs/10.1089/dia.2017.0455) · [Vstupní kritéria S1](https://journals.sagepub.com/doi/suppl/10.1089/dia.2017.0455/suppl_file/sj-pdf-1-dtt-10.1089_dia.2017.0455.pdf) · [Kohorta S2](https://journals.sagepub.com/doi/suppl/10.1089/dia.2017.0455/suppl_file/sj-pdf-2-dtt-10.1089_dia.2017.0455.pdf) · [Výsledky podle délky S3](https://journals.sagepub.com/doi/suppl/10.1089/dia.2017.0455/suppl_file/sj-pdf-3-dtt-10.1089_dia.2017.0455.pdf)

**Vztah k dokumentaci:** Reprezentativnost délky CGM záznamu; nikoli validace projektových vah a kvalifikovaných dnů.

**Pasáž a populace:** Vybrané Methods (s. 314–315), Results (s. 315) a Conclusions (s. 316): 257 osob s DM1, věk 10–78 let. Kratší úseky 1–30 dnů se porovnávaly se 3 měsíci; R² znamená druhou mocninu Spearmanovy korelace, nikoli individuální mez chyby. Shoda se lišila mezi metrikami.

**Omezení:** U odhadu HbA1c závěry předpokládají nepřítomnost nedávných významných trvalých změn léčby či dalších faktorů. Studie neověřuje projektové váhy, alarmy ani dávkování. Konsenzus 14 dnů / přibližně 70 % v [L4-01](#l4-01) je oddělený podklad.

**Dostupnost a kontrola (2026-11-05):** Přečteny byly výše uvedené vybrané hlavní pasáže vydavatelského PDF a samostatně texty S1–S3. Nezávislá kontrola přesných tabulkových údajů doplňků zůstává otevřená. Nejde o přečtení celého článku/doplňků ani klinické schválení. Obrazová kontrola tabulek nebyla provedena.

**Aktualizace:** Bibliografie vydané práce ověřena; úplná kontrola oprav, stažení a současné klinické použitelnosti zůstává otevřená.

## L4-20

**Citace:** American Diabetes Association Professional Practice Committee. 6. Glycemic Goals, Hypoglycemia, and Hyperglycemic Crises: Standards of Care in Diabetes-2026. Diabetes Care. 2026;49(Suppl 1):S132-S149. doi:10.2337/dc26-S006

[Zdroj](https://diabetesjournals.org/care/article/49/Supplement_1/S132/163927/6-Glycemic-Goals-Hypoglycemia-and-Hyperglycemic)

**Vztah k dokumentaci:** Individuální klinické cíle a standardní rozlišení pásem; TIR nad 70 % pro mnoho netěhotných dospělých. Pro počáteční léčbu při zachovaném vědomí preferuje glukózu.

**Pasáž:** Doporučení 6.3a–c, nově zkontrolována tabulka 6.2; dřívější přezkum také tabulky 6.4. Dále doporučení 6.15 a Hypoglycemia Treatment, ověřené 24.10.2026.

**Populace a rozsah:** Doporučení odlišuje klinické skupiny a rizika; není univerzálním nastavením každého pacienta.

**Omezení:** Neověřuje vlastní skóre, dávkovací guardy ani doručení alarmu GlucoBite.

**Dostupnost a kontrola (2026-10-24):** Indexovaný primární text a tabulka časopisu, doplněné shodným výpisem primárního PDF. Nové doporučení 6.15 čteno v indexovaném primárním HTML/PDF výpisu, nikoli celý článek. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Vydání 2026, konkrétní pasáže znovu ověřeny 18.10.2026. Omezené hledání errata neprokazuje absenci všech budoucích či neindexovaných změn.


[Výklad použití v reportu](report-prahy.md).

## L4-21

**Citace:** American Diabetes Association Professional Practice Committee. 13. Older Adults: Standards of Care in Diabetes-2026. Diabetes Care. 2026;49(Suppl 1):S277-S296. doi:10.2337/dc26-S013

[Zdroj](https://diabetesjournals.org/care/article/49/Supplement_1/S277/163928/13-Older-Adults-Standards-of-Care-in-Diabetes-2026)

**Vztah k dokumentaci:** Rozlišení zdravotního stavu starších dospělých a individuální výběr cílů; samotný věk není klinická kategorie.

**Pasáž:** Doporučení 13.7a–c, cíle léčby.

**Populace a rozsah:** Starší dospělí s diabetem; odlišné skupiny podle zdravotního, funkčního a kognitivního stavu.

**Omezení:** Nevaliduje automatickou věkovou větev 65+ v aplikaci. Znaménko u TBR 4 % v13.7a se liší mezi indexovaným HTML(≤) a PDF(<); tento přesný detail není uzavřen.

**Dostupnost a kontrola (2026-10-18):** Přečtené primární indexované pasáže HTML/PDF; DOI při přímém otevření 403, netvrdí se úplný přezkum článku. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Porovnána tabulka 6.2 oddílu 6. Hledání errata bylo omezené; neprokazuje vyřešení rozdílu HTML/PDF.

[Výklad použití v reportu](report-prahy.md).

## L4-23

**Citace:** International Hypoglycaemia Study Group. Glucose Concentrations of Less Than 3.0 mmol/L (54 mg/dL) Should Be Reported in Clinical Trials: A Joint Position Statement of the American Diabetes Association and the European Association for the Study of Diabetes. Diabetes Care. 2017;40(1):155-157. doi:10.2337/dc16-2215

[Zdroj](https://doi.org/10.2337/dc16-2215)

**Vztah k dokumentaci:** Klinický význam hodnot pod 3.0 mmol/L; závažnost vyžadující pomoc není odvozena jen z čísla.

**Pasáž:** Úvod a závěr souběžné verze Diabetologia: pod 3,0 mmol/l (54 mg/dl) pro reporting studií; těžká příhoda zahrnuje kognitivní poruchu vyžadující vnější pomoc. Diskuse CGM uvádí nejméně 20 minut. [Primární text vydavatele](https://link.springer.com/article/10.1007/s00125-016-4146-6), [text PDF](https://link.springer.com/content/pdf/10.1007/s00125-016-4146-6.pdf).

**Populace a rozsah:** Stanovisko pro studie léčiv snižujících glykemii u diabetu, nikoli nová kohorta.

**Omezení:** Neověřuje projektovou časovou podporu, 15 minut, mezery, zotavení ani klinickou platnost aplikace.

**Dostupnost a kontrola (2026-11-05):** Přímé otevření původní stránky Diabetes Care vrátilo 403; záznam PubMed 27872155 neobsahuje abstrakt. Skutečně byly přečteny vybrané hlavní pasáže oficiální souběžné verze v Diabetologia jako HTML a text PDF včetně boxu úrovní. Vizuální kontrola neproběhla. Původní bibliografická citace a DOI zůstávají zachovány. U opravy byla dostupná jen bibliografická stránka; systematická kontrola dalších oprav či stažení není uzavřena. [Původní bibliografie](https://pubmed.ncbi.nlm.nih.gov/27872155/), [erratum — dostupná metadata](https://link.springer.com/article/10.1007/s00125-016-4168-0).

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-27

**Citace:** Riddell MC, Gallen IW, Smart CE, et al. Exercise management in type 1 diabetes: a consensus statement. Lancet Diabetes Endocrinol. 2017;5(5):377-390. doi:10.1016/S2213-8587(17)30014-1

[Zdroj](https://doi.org/10.1016/S2213-8587(17)30014-1)

**Vztah k dokumentaci:** Pohyb u T1D; nepodporuje automaticky konkrétní zpětné okno reportové korelace.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-42

**Citace:** Spiegel K, Knutson K, Leproult R, Tasali E, Van Cauter E. Sleep loss: a novel risk factor for insulin resistance and Type 2 diabetes. J Appl Physiol. 2005;99(5). doi:10.1152/japplphysiol.00660.2005

[Zdroj](https://doi.org/10.1152/japplphysiol.00660.2005)

**Vztah k dokumentaci:** Spánek a metabolické souvislosti; populace T2/metabolická není automaticky T1.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## LX3-04

**Citace:** Camerlingo N, Vettoretti M, Sparacino G, Facchinetti A, Mader JK, Choudhary P, Del Favero S. Design of clinical trials to assess diabetes treatment: Minimum duration of CGM data to estimate time-in-ranges with the desired precision. Diabetes Obes Metab. 2021;23(11):2446-2454. doi:10.1111/dom.14483

[Zdroj](https://doi.org/10.1111/dom.14483)

**Vztah k dokumentaci:** Nejistota TIR podle délky pozorování; ověřit konkrétní tabulkové hodnoty.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## LX3-05

**Citace:** Camerlingo N, et al. Choosing the duration of continuous glucose monitoring for reliable assessment of time in range… Diabet Med. 2022;39(5):e14758. doi:10.1111/dme.14758

[Zdroj](https://doi.org/10.1111/dme.14758)

**Vztah k dokumentaci:** Nejistota metrik a počet dnů; zkontrolovat úplný titul a čísla.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L2-23

**Citace:** Walsh J, Roberts R, Heinemann L. Confusion Regarding Duration of Insulin Action: A Potential Source for Major Insulin Dose Errors by Bolus Calculators. J Diabetes Sci Technol. 2014;8(1):170-178. doi:10.1177/1932296813514319

[Zdroj](https://pubmed.ncbi.nlm.nih.gov/24876553/)

**Vztah k dokumentaci:** Zbývající aktivita inzulinu a nastavení DIA při riziku kumulace dávek.

**Pasáž:** Přímo přečtený abstrakt PubMed; indexované primární pasáže PMC o DIA versus IAT.

**Populace a rozsah:** Odborný rozbor bolusových kalkulátorů, zejména lidí s diabetem na pumpové léčbě; nikoli kohorta GlucoBite.

**Omezení:** Nepodporuje vlastní práh 1,5 U/10 % rapid TDD, minimum 20 známých dávek ani validaci reportového detektoru.

**Dostupnost a kontrola (2026-10-18):** PubMed přímo dostupný. Přímý PMC přístup narazil na browser check; indexované pasáže byly dostupné, celý článek nepovažován za nově přečtený.

**Aktualizace:** Úzké hledání přesného DOI/názvu s erratum/correction/retraction nedoložilo konkrétní opravu. Novější související přehled DOI10.1177/19322968221087261 (online 2022, svazek 2023) přezkoumán v abstraktu; není formální opravou ani automatickou změnou implementace. Nejde o systematické vyloučení všech změn.

[Použití v reportu](report-souvislosti.md).

## L2-35

**Citace:** OpenAPS Contributors. oref0 0.7.1, referenční commit `88cf032aa74ff25f69464a7d9cd601ee3940c0b3` z 19. 6. 2022. `lib/iob/calculate.js`; kontext `total.js` a `history.js`. Ověřeno 26. 10. 2026. Alias L6-28 zůstává stejným zdrojem.

[Neměnný zdroj rovnice](https://github.com/openaps/oref0/blob/88cf032aa74ff25f69464a7d9cd601ee3940c0b3/lib/iob/calculate.js#L125-L135) · [Licence stejné revize](https://raw.githubusercontent.com/openaps/oref0/88cf032aa74ff25f69464a7d9cd601ee3940c0b3/LICENSE.txt)

**Vztah:** Reprodukovatelný technický srovnávací bod exponenciálního jádra; nikoli klinická validace nebo potvrzení celé shody IOB pipeline.

**Pasáž:** calculate.js:125–135 obsahuje tau/a/S a zbývající IOB; end=dia·60 je na ř. 117. Upstream sám odkazuje na [matematický komentář dm61 z 26. 7. 2017](https://github.com/LoopKit/Loop/issues/388#issuecomment-317938473). Jednotky a mapování odpovídají místnímu jádru; kontext výběru dávek a hran se liší.

**Licence referenční revize:** MIT; notice `Copyright (c) 2015-2019 OpenAPS Contributors`. Text požaduje zachování oznámení při příslušném kopírování a omezuje záruky. Toto čtení není právní schválení nebo audit splnění licencí celého GlucoBite.

**Rozsah kontroly:** Celé calculate.js, LICENSE.txt a total.js; package metadata a úvod history.js. Git blob rovnice `904e953f4d9091b7fefd1ff4ce09d8949eac53ed`, SHA256 `ca8b738cd5c4db037760949c09028448e01b155680f0bac6c3c081e24300d348`.

**Zbývající mez:** Zkontrolované lokální historie deklarují OpenAPS a později master, ale přesný původní upstream commit neprokazují. Tento snapshot byl zvolen nyní pro opakovatelné srovnání. Numerické ověření se neopakovalo. Stav `technical-reference-pinned-historical-adoption-unproven`.

## L3-04

**Citace z reportu:** Bell KJ, Smart CE, Steil GM, Brand-Miller JC, King B, Wolpert HA. Impact of fat, protein, and glycemic index on postprandial glucose control in type 1 diabetes… Diabetes Care. 2015;38(6):1008-1015. doi:10.2337/dc15-0100

**Úplný název článku:** Impact of Fat, Protein, and Glycemic Index on Postprandial Glucose Control in Type 1 Diabetes: Implications for Intensive Diabetes Management in the Continuous Glucose Monitoring Era

[Zdroj a DOI](https://doi.org/10.2337/dc15-0100) · [Abstrakt vydavatele](https://diabetesjournals.org/care/article/38/6/1008/37384/Impact-of-Fat-Protein-and-Glycemic-Index-on)

**Vztah k dokumentaci:** Tuk/bílkoviny a dávkování; nepřisuzovat článku vlastní pizza heuristiky.

**Pasáž a populace:** Abstrakt METHODS/RESULTS/CONCLUSIONS; přehled studií diabetu 1. typu. Podrobné podsoubory neověřeny.

**Dostupnost a kontrola (2026-10-26):** Přečten indexovaný strukturovaný abstrakt, ne placený plný text ani tabulky. Stav `scoped_publisher_abstract_review_no_clinical_validation`.

**Omezení:** Nepotvrzuje konkrétní pravidla GlucoBite. [Vazba na výklad druhé dávky](druha-davka.md#odborny-kontext).

**Aktualizace:** Cílené hledání neidentifikovalo shodnou opravu či stažení; úplná aktualizační rešerše není uzavřena.

## L3-44

**Citace:** de Bock M, Codner E, Craig ME, et al. ISPAD Clinical Practice Consensus Guidelines 2022: Glycemic targets and glucose monitoring for children, adolescents, and young people with diabetes. Pediatr Diabetes. 2022;23(8):1270-1276. doi:10.1111/pedi.13455

[Zdroj](https://doi.org/10.1111/pedi.13455)

**Vztah k dokumentaci:** ISPAD glykemické cíle mladých; zkontrolovat aktualizaci 2024 před současným použitím.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-07

**Citace:** Diabetes Technology Society. Glycemia Risk Index. https://www.diabetestechnology.org/gri/

[Zdroj](https://www.diabetestechnology.org/gri/)

**Vztah k dokumentaci:** Technické vysvětlení GRI; primární studie zůstává samostatně.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L4-22b

**Citace:** American Diabetes Association Professional Practice Committee. 5. Facilitating Positive Health Behaviors and Well-being to Improve Health Outcomes: Standards of Care in Diabetes—2026. Diabetes Care. 2026;49(Suppl 1):S89-S131. doi:10.2337/dc26-S005

[Zdroj](https://doi.org/10.2337/dc26-S005)

**Vztah k dokumentaci:** Pohyb a životní styl; konkrétní cíle a populace posoudit zvlášť.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## L5-46

**Citace:** Graveling AJ, Frier BM. The risks of nocturnal hypoglycaemia in insulin-treated diabetes. Diabetes Res Clin Pract. 2017;133:30-39. doi:10.1016/j.diabres.2017.08.012

[Zdroj](https://doi.org/10.1016/j.diabres.2017.08.012)

**Vztah k dokumentaci:** Noční hypoglykémie; konkrétní prediktivní pravidlo aplikace je vlastní.

**Pasáž:** Konkrétní pasáž dosud není doložena.

**Populace a rozsah:** Rozsah nelze odvodit pouze z názvu.

**Omezení:** Zařazení v registru není potvrzení, že byl přečten plný text nebo ověřena každá aplikovaná konstanta.

**Dostupnost a kontrola (2026-10-06):** Převzato jako kandidát z aktivního registru reportu; nové odborné posouzení čeká. Stav `bibliography-inventory`.

**Aktualizace:** Aktualizace/opravy/stažení zatím systematicky neuzavřeny.

## LX5-01

**Citace:** American Diabetes Association. Check Your Blood Glucose. diabetes.org. https://diabetes.org/living-with-diabetes/treatment-care/checking-your-blood-sugar (accessed 18 Oct 2026)

[Zdroj](https://diabetes.org/living-with-diabetes/treatment-care/checking-your-blood-sugar)

**Vztah k dokumentaci:** Kontext HbA1c a postprandiální glykémie, s výslovnou individualizací.

**Pasáž:** What are the target ranges?

**Populace a rozsah:** Většina netěhotných dospělých s diabetem.

**Omezení:** Neprokazuje přesnou shodu CGM s kapilární/plazmatickou hodnotou ani osobní cíl.

**Dostupnost a kontrola (2026-10-18):** Aktuální oficiální stránka přímo přečtena. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Průběžně udržovaná stránka; datum přístupu není datum nového doporučení.

[Použití v reportu](report-klinicke-popisky.md).

## LX5-02

**Citace:** American Diabetes Association. Treating Hypertension in People with Diabetes (based on Standards of Care in Diabetes—2026). professional.diabetes.org, March 2026. https://professional.diabetes.org/sites/dpro/files/2026-04/treatinghypertension_hcp-march2026.pdf

[Zdroj](https://professional.diabetes.org/sites/dpro/files/2026-04/treatinghypertension_hcp-march2026.pdf)

**Vztah k dokumentaci:** Cíl při léčbě potvrzené hypertenze u lidí s diabetem; odlišný od klasifikace jediného měření.

**Pasáž:** Jednostránkový materiál: on-treatment target a vysvětlení vysokého CVD/CKD rizika.

**Populace a rozsah:** Lidé s diabetem a potvrzenou hypertenzí.

**Omezení:** Nepodporuje automatickou diagnózu z jednoho měření; report nevybírá každou individuální větev materiálu.

**Dostupnost a kontrola (2026-10-18):** Celá textová vrstva jednostránkového primárního PDF přímo přečtena. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Materiál březen 2026 odkazuje na Standards2026; omezené hledání oprav není systematickým přezkumem dlouhého doporučení.

[Použití v reportu](report-klinicke-popisky.md).

## LX5-03

**Citace:** World Health Organization. Global Health Observatory: Body mass index (BMI). https://www.who.int/data/gho/data/themes/topics/topic-details/GHO/body-mass-index (accessed 18 Oct 2026)

[Zdroj](https://www.who.int/data/gho/data/themes/topics/topic-details/GHO/body-mass-index)

**Vztah k dokumentaci:** Hranice dospělých kategorií používané pro štítek BMI.

**Pasáž:** Related indicators: zvlášť Body mass index among adults a among children.

**Populace a rozsah:** Dospělí pro pevné hranice; dětské ukazatele mají jiný rámec.

**Omezení:** Nevaliduje zaokrouhlení před klasifikací, spolehlivost vstupní hmotnosti/výšky ani individuální diagnózu.

**Dostupnost a kontrola (2026-10-18):** Aktuální oficiální GHO stránka přímo přečtena. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Živý seznam ukazatelů; nelze z přístupu dovodit nové vydání klinické metodiky.

[Použití v reportu](report-klinicke-popisky.md).

## LX5-04

**Citace:** American Academy of Sleep Medicine. Adult Sleep Duration Health Advisory. https://aasm.org/advocacy/position-statements/adult-sleep-duration-health-advisory/ (accessed 18 Oct 2026)

[Zdroj](https://aasm.org/advocacy/position-statements/adult-sleep-duration-health-advisory/)

**Vztah k dokumentaci:** Obecný kontext pravidelné délky nočního spánku dospělých.

**Pasáž:** Hlavní odstavec stanoviska a datum přijetí/aktualizace.

**Populace a rozsah:** Dospělí; individuální potřeby se mohou lišit.

**Omezení:** Nevaliduje přesnost hodinek, jejich skóre nebo diagnózu z jedné noci; neobsahuje univerzální horní hranici.

**Dostupnost a kontrola (2026-10-18):** Oficiální stránka přímo přečtena, oficiální PDF shodně uvádí datum. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Přijato 17.2.2014, aktualizováno 14.8.2015. Pozdější vyhledání bylo omezené; nejde o systematický přehled všech novějších stanovisek.

[Použití v reportu](report-klinicke-popisky.md).

## SOURCE-MDCG-2020-1

**Citace:** [regulační označení, anglicky] Coordination Group. MDCG 2020-1: Guidance on Clinical Evaluation (MDR) / Performance Evaluation (IVDR) of [regulační označení, anglicky] Software. March 2020.

[Zdroj](https://health.ec.europa.eu/system/files/2020-09/md_mdcg_2020_1_guidance_clinic_eva_md_software_en_0.pdf)

**Vztah k dokumentaci:** Rozlišit vědeckou validitu, technické a klinické ověření.

**Pasáž:** Členění důkazů v guidance; přesné mapování pasáží při odborné revizi.

**Populace a rozsah:** Metodický dokument o hodnocení softwaru.

**Omezení:** Použití členění není prohlášení o shodě ani určení regulatorní klasifikace GlucoBite.

**Dostupnost a kontrola (2026-10-06):** Primární PDF otevřeno. Stav `document-opened`.

**Aktualizace:** Aktualizace právního rámce musí posoudit odpovědná osoba.

## SOURCE-ISPAD-2022-INSULIN

**Citace:** Cengiz E, Danne T, Ahmad T, et al. ISPAD Clinical Practice Consensus Guidelines 2022: Insulin treatment in children and adolescents with diabetes. Pediatric Diabetes. 2022;23:1277–1296. doi:10.1111/pedi.13442

[Zdroj](https://www.ispad.org/static/683e33fd-2575-46e6-854de074e692451e/Ch9-InsulinISPAD2022.pdf)

**Vztah k dokumentaci:** Původ pravidel 500/TDD a 1800/TDD resp. 100/TDD jako výchozích individualizovaných poměrů.

**Pasáž:** Oddíl 6, tištěné s. 1284–1285, PDF strany 8–9; řádky 577–609 textového exportu.

**Populace a rozsah:** Děti a dospívající s diabetem, především T1D; pediatrický konsenzus.

**Omezení:** Nedokládá 3h ISF algoritmus, 80 %, 5/10 korekcí ani 5 zaznamenaných dnů GlucoBite. Nelze automaticky přenést na všechny uživatele aplikace.

**Dostupnost a kontrola (2026-10-07T00:10:00.843381+00:00):** Primární PDF na ispad.org, ověřené pasáže a bibliografická první strana. Stav `claim-passage-reviewed`.

**Aktualizace:** Citovaný historický původ konkrétních pravidel, nikoli tvrzení nejnovější úplné klinické guideline.

## SOURCE-WALSH-2011-BOLUS

**Citace:** Walsh J, Roberts R, Bailey T. Guidelines for optimal bolus calculator settings in adults. J Diabetes Sci Technol. 2011;5(1):129–135. doi:10.1177/193229681100500118. PMID 21303635.

[Zdroj](https://pubmed.ncbi.nlm.nih.gov/21303635/)

**Vztah k dokumentaci:** Kontext odvození kalkulačních parametrů z retrospektivních pumpových dat, nikoli validace GlucoBite.

**Pasáž:** PubMed abstrakt a bibliografie.

**Populace a rozsah:** Retrospektivní CSII data Actual Pump Practices; dospělí podle názvu práce.

**Omezení:** Přesná kohorta a metodika této práce nejsou touto bibliografickou kontrolou celé nově replikovány. Nepodporuje konkrétní projektové prahy ISF.

**Dostupnost a kontrola (2026-10-07T00:10:00.843381+00:00):** Primární článek přes PubMed abstrakt; doplňkový textový výsledek PMC. Stav `claim-passage-reviewed`.

**Aktualizace:** Původ a kontext, bez tvrzení nejnovější léčebné volby.

## SOURCE-LIGHTGBM-2017

**Citace:** Ke G, Meng Q, Finley T, et al. LightGBM: A Highly Efficient Gradient Boosting Decision Tree. Advances in Neural Information Processing Systems 30. 2017.

[Zdroj](https://proceedings.neurips.cc/paper_files/paper/2017/hash/6449f44a102fde848669bdd9eb6b76fa-Abstract.html)

**Vztah k dokumentaci:** Původ stromové metody LightGBM; ne klinická validita GlucoBite.

**Pasáž:** Oficiální abstrakt, pojmenování GBDT/GOSS/EFB.

**Populace a rozsah:** Obecné benchmarky strojového učení, nikoli klinická populace GlucoBite.

**Omezení:** Reviewed exact abstract claim only; no GlucoBite performance validation.

**Dostupnost a kontrola (2026-10-07):** Primary abstract read online Stav `claim-passage-reviewed`.

**Aktualizace:** Primary page and visible version history checked; no exhaustive retraction review claimed

## SOURCE-AZT1D-2025

**Citace:** Khamesian S, Arefeen A, Thompson BM, Grando MA, Ghasemzadeh H. AZT1D: A Real-World Dataset for Type 1 Diabetes. arXiv:2506.14789v1. 27 May 2025. doi:10.48550/arXiv.2506.14789.

[Zdroj](https://arxiv.org/abs/2506.14789)

**Vztah k dokumentaci:** 25 osob s T1D na AID, CGM/pumpa a 6–8 týdnů na osobu.

**Pasáž:** Abstrakt arXiv, řádky 16–18; bibliografie a historie v1.

**Populace a rozsah:** Osoby s T1D užívající automatické podávání inzulinu; ne validační kohorta uživatelů per GlucoBite.

**Omezení:** Reviewed exact abstract claim only; no GlucoBite performance validation.

**Dostupnost a kontrola (2026-10-07):** Primary abstract read online Stav `claim-passage-reviewed`.

**Aktualizace:** Primary page and visible version history checked; no exhaustive retraction review claimed

## SOURCE-CQR-2019

**Citace:** Romano Y, Patterson E, Candès EJ. Conformalized Quantile Regression. Advances in Neural Information Processing Systems 32. 2019.

[Zdroj](https://papers.neurips.cc/paper/8613-conformalized-quantile-regression.pdf)

**Vztah k dokumentaci:** Původ CQR, oddělení fit/kalibrace, podepsané skóre a podmíněnost teoretické záruky.

**Pasáž:** §1 marginal/exchangeability; §4 rovnice 6–8 a Theorem1.

**Populace a rozsah:** Obecná regresní metoda a experimenty; nikoli klinické ověření GlucoBite.

**Omezení:** Kód má vlastní floor skóre, diskrétní kvantil a časové vzorky. Nepřenášet theorem na konkrétní serving bez splnění předpokladů.

**Dostupnost a kontrola (2026-10-07):** Primární text/pasáž přečtena v uvedeném rozsahu online. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřeno konkrétní vydání a viditelná bibliografie; systematický přehled všech oprav/stažení tím není tvrzen.

## SOURCE-HUPA-V1

**Citace:** Hidalgo JI, Alvarado J, Botella M, Aramendi A, Velasco JM, Garnica O. HUPA-UCM Diabetes Dataset. Mendeley Data, V1, 25 April 2024. doi:10.17632/3hbcscwz44.1.

[Zdroj](https://data.mendeley.com/datasets/3hbcscwz44/1)

**Vztah k dokumentaci:** Popis kohorty a deklarovaná licence verze 1.

**Pasáž:** Description a Licence na stránce vydavatele datasetu.

**Populace a rozsah:** 25 osobT1D, Libre2/Fitbit, nejméně 14 dní.

**Omezení:** Přečten popis, ne skutečné řady ani úplná metodika bazálního sloupce; parserové předpoklady dokládá kód samostatně.

**Dostupnost a kontrola (2026-10-07):** Primární text/pasáž přečtena v uvedeném rozsahu online. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřeno konkrétní vydání a viditelná bibliografie; systematický přehled všech oprav/stažení tím není tvrzen.

## SOURCE-AZT1D-DATA-V1

**Citace:** Khamesian S, Arefeen A, Thompson BM, Grando A, Ghasemzadeh H. AZT1D: A Real-World Dataset for Type 1 Diabetes. Mendeley Data, V1, 27 May 2025. doi:10.17632/gk9m674wcx.1.

[Zdroj](https://data.mendeley.com/datasets/gk9m674wcx/1)

**Vztah k dokumentaci:** Metadata datového vydání a deklarovaná licence; doplněk samostatné publikace SOURCE-AZT1D-2025.

**Pasáž:** Description a Licence.

**Populace a rozsah:** 25 osobT1D naAID,6–8týdnů.

**Omezení:** Stránka datasetu není validace účinku modelu u uživatelů per, obsah CSV se nečetl.

**Dostupnost a kontrola (2026-10-07):** Primární text/pasáž přečtena v uvedeném rozsahu online. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřeno konkrétní vydání a viditelná bibliografie; systematický přehled všech oprav/stažení tím není tvrzen.

## SOURCE-CLARKE-1987

**Citace:** Clarke WL, Cox D, Gonder-Frederick LA, Carter W, Pohl SL. Evaluating clinical accuracy of systems for self-monitoring of blood glucose. Diabetes Care. 1987;10(5):622–628. doi:10.2337/diacare.10.5.622.

[Zdroj](https://diabetesjournals.org/care/article/10/5/622/852/Evaluating-Clinical-Accuracy-of-Systems-for-Self)

**Vztah k dokumentaci:** Původ error grid pro klinickou přesnost SMBG oproti referenční hodnotě.

**Pasáž:** Primární abstrakt a bibliografie vydavatele.

**Populace a rozsah:** Hodnocení systémů self-monitoring krevní glukózy.

**Omezení:** Plná geometrie proti originálnímu obrázku zde nebyla nově ověřena; code helper je popsán podle vlastních větví. Není klinickou validací 30minpredikce ani dávky.

**Dostupnost a kontrola (2026-10-07):** Primární text/pasáž přečtena v uvedeném rozsahu online. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřeno konkrétní vydání a viditelná bibliografie; systematický přehled všech oprav/stažení tím není tvrzen.

## SOURCE-SKLEARN-172-LOGISTIC

**Citace:** scikit-learn 1.7.2: LogisticRegression

[Zdroj](https://scikit-learn.org/1.7/modules/generated/sklearn.linear_model.LogisticRegression.html)

**Vztah k dokumentaci:** Význam C, L2 a balanced class weights u přesně připnuté knihovny.

**Pasáž:** Parametry C, class_weight a solver; váha N/(počet tříd × četnost třídy).

**Populace a rozsah:** Technická dokumentace knihovny; ne klinická kohorta.

**Omezení:** Dokládá knihovní význam, nikoli schválení GlucoBite. Vlastní programový tok a parametry ověřeny zvlášť v kódu.

**Dostupnost a kontrola (2026-10-07):** Primární verzovaná dokumentace přečtena v uvedených pasážích. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřena verze 1.7.2 shodná s requirements-ml a místním prostředím; nikoli tvrzení nejnovější obecné verze.

## SOURCE-SKLEARN-172-AP

**Citace:** scikit-learn 1.7.2: average_precision_score

[Zdroj](https://scikit-learn.org/1.7/modules/generated/sklearn.metrics.average_precision_score.html)

**Vztah k dokumentaci:** AP používané pod názvem auprc není lichoběžníková plocha.

**Pasáž:** Definice součtu přírůstků recall krát precision a odlišení trapezoidal rule.

**Populace a rozsah:** Technická dokumentace knihovny; ne klinická kohorta.

**Omezení:** Dokládá knihovní význam, nikoli schválení GlucoBite. Vlastní programový tok a parametry ověřeny zvlášť v kódu.

**Dostupnost a kontrola (2026-10-07):** Primární verzovaná dokumentace přečtena v uvedených pasážích. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřena verze 1.7.2 shodná s requirements-ml a místním prostředím; nikoli tvrzení nejnovější obecné verze.

## SOURCE-SKLEARN-172-CALIBRATION

**Citace:** scikit-learn 1.7.2: Probability calibration

[Zdroj](https://scikit-learn.org/1.7/modules/calibration.html#sigmoid)

**Vztah k dokumentaci:** Sigmoidní kalibrace a její omezené předpoklady, oddělení kalibračních dat.

**Pasáž:** §1.16.3 a §1.16.3.1, rovnice sigmoid a omezení přenosu předpokladů.

**Populace a rozsah:** Technická dokumentace knihovny; ne klinická kohorta.

**Omezení:** Dokládá knihovní význam, nikoli schválení GlucoBite. Vlastní programový tok a parametry ověřeny zvlášť v kódu.

**Dostupnost a kontrola (2026-10-07):** Primární verzovaná dokumentace přečtena v uvedených pasážích. Stav `claim-passage-reviewed`.

**Aktualizace:** Ověřena verze 1.7.2 shodná s requirements-ml a místním prostředím; nikoli tvrzení nejnovější obecné verze.

## SOURCE-METABONET-2026

**Citace:** Wolff et al.: MetaboNet, arXiv:2601.11505v2

[Zdroj](https://arxiv.org/html/2601.11505v2)

**Vztah k dokumentaci:** Odlišení veřejné a DUA části a deklarovaný souhlas JAEB s redistribucí v MetaboNet.

**Pasáž:** §2.1–2.2 a tabulka 1; §4 rozlišuje přístup k původním datům.

**Populace a rozsah:** Technický popis zdrojů dat; zde žádná nová klinická analýza.

**Omezení:** Není autorizací zveřejnění soukromých dat ani schválením modelu. Projektová politika ověřena samostatně v kódu.

**Dostupnost a kontrola (2026-10-07):** Primární autorský článek vHTML. Přesné znění jednotlivých smluv nebylo čteno. Stav `claim-passage-reviewed`.

**Aktualizace:** Novější webový zdroj nepřepisuje zmrazený dataset ani zdrojový hash experimentu.

## SOURCE-SHANGHAI-FIGSHARE

**Citace:** Zhao et al.: diabetes_datasets.zip, Figshare21600933

[Zdroj](https://figshare.com/articles/dataset/diabetes_datasets_zip/21600933/1)

**Vztah k dokumentaci:** Repozitář obsahuje ShanghaiT1DM/T2DM, uvádí CC BY4.0 a historii verzí.

**Pasáž:** Metadata verze 1 a přehled historie včetně verze 5.

**Populace a rozsah:** Technický popis zdrojů dat; zde žádná nová klinická analýza.

**Omezení:** Není autorizací zveřejnění soukromých dat ani schválením modelu. Projektová politika ověřena samostatně v kódu.

**Dostupnost a kontrola (2026-10-07):** Čitelná indexovaná stránka verze 1. Přímé otevření hlavní/verze5 stránky a DOI selhalo; neprokazuje hash aktuálně dodaného archivu. Stav `claim-passage-reviewed`.

**Aktualizace:** Novější webový zdroj nepřepisuje zmrazený dataset ani zdrojový hash experimentu.

## SOURCE-JAEB-DATASETS

**Citace:** Jaeb Center for Health Research: Datasets & Documents

[Zdroj](https://public.jaeb.org/datasets/diabetes)

**Vztah k dokumentaci:** Primární registr veřejných balíků a protokolů jednotlivých studií.

**Pasáž:** Položky Loop, DCLP3, DCLP5, FLAIR, PEDAP a IOBP2.

**Populace a rozsah:** Technický popis zdrojů dat; zde žádná nová klinická analýza.

**Omezení:** Není autorizací zveřejnění soukromých dat ani schválením modelu. Projektová politika ověřena samostatně v kódu.

**Dostupnost a kontrola (2026-10-07):** Registr přečten, žádné datové archivy nebyly otevřeny nebo staženy. Stav `claim-passage-reviewed`.

**Aktualizace:** Novější webový zdroj nepřepisuje zmrazený dataset ani zdrojový hash experimentu.

## SOURCE-JAEB-DIRECNET-P

**Citace:** Jaeb Center for Health Research. DirecNet: Study Information, Protocol P.

[Zdroj](https://public.jaeb.org/direcnet/stdy/)

**Vztah k dokumentaci:** Identita protokolu P a datování 2008–2013; nesoulad s 2005 ve frozen spec.

**Pasáž:** Řádek P v seznamu protokolů: název, data a NCT00891995.

**Populace a rozsah:** Studie metabolické kontroly při vzniku T1D.

**Omezení:** Ověřena veřejná metadata, nikoli pacientská tabulka nebo přesná reprezentace analyzované kohorty.

**Dostupnost a kontrola (2026-10-07T05:18:47.570268+00:00):** Primární veřejná stránka skutečně otevřena; bez stažení archivu. Stav `primary-metadata-read`.

**Aktualizace:** Ověřen současný veřejný záznam; návazná klinická ani licenční přejímka se netvrdí.

## SOURCE-JAEB-CLVER

**Citace:** Jaeb Center for Health Research. Public Dataset: CLVer.

[Zdroj](https://public.jaeb.org/dataset/591)

**Vztah k dokumentaci:** Identita CLVer a existence formuláře/podmínek pro získání datasetu.

**Pasáž:** Protocol a podmínky před stažením.

**Populace a rozsah:** Studie hybridního closed-loop/verapamilu při nově vzniklém T1D.

**Omezení:** Podmínky nebyly přijaty a dataset nebyl stažen; nejde o právní schválení konkrétního použití.

**Dostupnost a kontrola (2026-10-07T05:18:47.570268+00:00):** Primární veřejná stránka skutečně otevřena; bez stažení archivu. Stav `primary-metadata-read`.

**Aktualizace:** Ověřen současný veřejný záznam; návazná klinická ani licenční přejímka se netvrdí.

## SOURCE-D1NAMO-ZENODO

**Citace:** Dubosson F, Ranvier JE, Bromuri S, Calbimonte JP, Ruiz J, Schumacher M. The open D1NAMO dataset. Zenodo, version 1.2.0. doi:10.5281/zenodo.5651217.

[Zdroj](https://zenodo.org/records/5651217)

**Vztah k dokumentaci:** Identita zdroje, 20 zdravých a 9 T1D účastníků, existence příslušného diabetes pictures/glucose/food/insulin ZIP.

**Pasáž:** Description, Files, version 1.2.0; published 2018-10-19, record created 2021-11-10.

**Populace a rozsah:** Běžné podmínky; 20 zdravých a devět lidí s T1D.

**Omezení:** Ověřena metadata, ne pacientská data ani klinická platnost. Rights License se nevykreslila; API/export nedostupné; přesná licence nedoložena.

**Dostupnost a kontrola (2026-10-07T05:18:47.570268+00:00):** Primární veřejná stránka skutečně otevřena; bez stažení archivu. Stav `primary-metadata-read`.

**Aktualizace:** Ověřen současný veřejný záznam; návazná klinická ani licenční přejímka se netvrdí.

## SOURCE-SIMGLUCOSE-REPOSITORY

**Citace:** Xie J. simglucose: source repository and README.

[Zdroj](https://github.com/jxx123/simglucose)

**Vztah k dokumentaci:** Identita výzkumného simulátoru a hranice výkladu jeho virtuálních výsledků.

**Pasáž:** README introduction: UVA/Padova 2008 implementation, 30 virtual patients, research purpose only; repository licence MIT.

**Populace a rozsah:** Virtuální pacienti; nejde o klinickou kohortu GlucoBite.

**Omezení:** Čtení veřejné dokumentace není audit celé knihovny, regulační schválení GlucoBite ani důkaz klinického přínosu.

**Dostupnost a kontrola (2026-10-07T05:28:09.106432+00:00):** Primární veřejný zdroj otevřen; bez instalace či stažení balíčku. Stav `primary-documentation-read`.

**Aktualizace:** Současná veřejná stránka; verzi skutečně použité lokální knihovny uvádí ověřovací report.

## SOURCE-SIMGLUCOSE-PYPI

**Citace:** simglucose. Python Package Index, project description.

[Zdroj](https://pypi.org/project/simglucose/)

**Vztah k dokumentaci:** Identita výzkumného simulátoru a hranice výkladu jeho virtuálních výsledků.

**Pasáž:** Project description and package metadata, corresponding research simulator.

**Populace a rozsah:** Virtuální pacienti; nejde o klinickou kohortu GlucoBite.

**Omezení:** Čtení veřejné dokumentace není audit celé knihovny, regulační schválení GlucoBite ani důkaz klinického přínosu.

**Dostupnost a kontrola (2026-10-07T05:28:09.106432+00:00):** Primární veřejný zdroj otevřen; bez instalace či stažení balíčku. Stav `primary-documentation-read`.

**Aktualizace:** Současná veřejná stránka; verzi skutečně použité lokální knihovny uvádí ověřovací report.

## Mapování duplicitních historických ID

`L1-19` odpovídá také historickému `L2-45`, `L2-23` také `L6-17`, technický původ `L2-35` také `L6-28`. Při doplňování nevytvářet nový záznam jen kvůli změně označení stejného zdroje.

## Doplněné ověření krevního tlaku — 9. října 2026

[Samostatná karta](klasifikace-tlaku.md) rozlišuje SOURCE-AHA-BP-2025, SOURCE-ESC-BP-2024 a aktuální čtení LX5-02. U AHA je popsaná také oprava z listopadu 2025. U ESC je pro tento přehled doložen obsah [únorové](https://academic.oup.com/eurheartj/article/46/14/1300/8006480) a [zářijové opravy](https://academic.oup.com/eurheartj/article/46/45/4949/8251519), s rozlišením indexovaného a přímo otevřeného primárního textu. Závěr je omezený na tyto dvě konkrétní opravy, nikoli na všechny možné změny doporučení. Čtyři aplikační kategorie nelze dokládat samotným léčebným cílem ADA. Přesné pasáže, rozsah a omezení přístupu jsou uvedené u příslušného zdroje.

## DOC-SCIPY-FISHER

**Citace:** SciPy developers. PearsonRResult.confidence_interval. SciPy 1.18.0 reference manual. Accessed 18 October 2026.

[Zdroj](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats._result_classes.PearsonRResult.confidence_interval.html)

**Vztah k dokumentaci:** Technický popis Fisherovy transformace a standardní chyby pro interval korelace.

**Pasáž:** Úvodní popis transformace F(r)=arctanh(r), standardní chyby 1/sqrt(n-3) a podmínek.

**Populace a rozsah:** Statistická aproximace pro páry z dvourozměrného normálního rozdělení; nejde o klinickou populaci.

**Omezení:** Nedokládá klinické prahy síly, minimum 30 nebo vhodnost pro časově závislé řady. SciPy pro n<=3 definuje [-1,1]; GlucoBite má vlastní kontrakt a nesmí být vydáván za totožné API.

**Dostupnost a kontrola (2026-10-18):** Oficiální dokumentace přímo přečtena; SciPy zde není testovací runtime ani závislost aplikace.

**Aktualizace:** Verze stránky 1.18.0 doložena při přístupu; nejde o tvrzení o verzi nainstalované v projektu.

[Použití v reportu](report-souvislosti.md).

<a id="source-oura-hrv-2026"></a>
## Oura: definice a noční výpočet HRV

**Identita zdroje:** `SOURCE-OURA-HRV-2026`.

**Citace:** Oura. Heart Rate Variability. Oura Member Care. Aktualizace uvedená stránkou 2026-10-01. Přístup 22. října 2026.

[Primární zdroj](https://support.ouraring.com/hc/en-us/articles/360025441974-Heart-Rate-Variability). **Pasáž:** What Is Heart Rate Variability; How Oura Calculates HRV.

**Podporované tvrzení:** HRV v ms, noční průměr z pětiminutových úseků a individuální charakter metriky.

**Rozsah a omezení:** Definice nositelného měření, nikoli klinická kohorta GlucoBite. Zdroj neověřuje vlastní prahy nemoci, ranního skóre, volbu posledních nocí ani dávkování. Jednotku °C konkrétního pole sám přečtený teplotní článek výslovně nedoložil; GlucoBite ji používá ve svém textování. Úplné schéma API zde textově přečtené nebylo.

[Použití a přesné rozlišení důkazů](oura-hodnoty-a-stari.md).

<a id="source-oura-temp-2026"></a>
## Oura: odchylka teploty od osobního základu

**Identita zdroje:** `SOURCE-OURA-TEMP-2026`.

**Citace:** Oura. Body Temperature. Oura Member Care. Aktualizace uvedená stránkou 2026-10-01. Přístup 22. října 2026.

[Primární zdroj](https://support.ouraring.com/hc/en-us/articles/360025587493-Body-Temperature). **Pasáž:** What Is Body Temperature; Body Temperature Graph.

**Podporované tvrzení:** Noční změna kožní teploty proti osobnímu základu; odlišení denní hodnoty a vyhlazeného trendu.

**Rozsah a omezení:** Definice nositelného měření, nikoli klinická kohorta GlucoBite. Zdroj neověřuje vlastní prahy nemoci, ranního skóre, volbu posledních nocí ani dávkování. Jednotku °C konkrétního pole sám přečtený teplotní článek výslovně nedoložil; GlucoBite ji používá ve svém textování. Úplné schéma API zde textově přečtené nebylo.

[Použití a přesné rozlišení důkazů](oura-hodnoty-a-stari.md).

<a id="source-oura-api-metrics-2026"></a>
## Oura: dostupné metriky API

**Identita zdroje:** `SOURCE-OURA-API-METRICS-2026`.

**Citace:** Oura. Metrics Available via the Oura API. Oura Enterprise Support. Aktualizace uvedená stránkou 2026-08-26. Přístup 22. října 2026.

[Primární zdroj](https://partnersupport.ouraring.com/hc/en-us/articles/28571089902227-Metrics-Available-via-the-Oura-API). **Pasáž:** Nighttime Metrics.

**Podporované tvrzení:** Přehled dostupnosti nočních metrik podle hlavního spánku a spánkových relací.

**Rozsah a omezení:** Definice nositelného měření, nikoli klinická kohorta GlucoBite. Zdroj neověřuje vlastní prahy nemoci, ranního skóre, volbu posledních nocí ani dávkování. Jednotku °C konkrétního pole sám přečtený teplotní článek výslovně nedoložil; GlucoBite ji používá ve svém textování. Úplné schéma API zde textově přečtené nebylo.

[Použití a přesné rozlišení důkazů](oura-hodnoty-a-stari.md).

<a id="source-tech-android-channels"></a>
## Android: název kanálu a jeho zvukové chování

**SOURCE-TECH-ANDROID-CHANNELS** — Android Developers, [Create and manage notification channels](https://developer.android.com/develop/ui/compose/notifications/channels), aktualizace 19. října 2026, ověřeno 23. října. Úvod a oddíl Create a notification channel podporují rozlišení měnitelného uživatelského názvu/popisu a chování kanálu ovládaného po založení uživatelem. Technický podklad pro [alarmovou cestu](../technika/alarmy-prah-a-opakovani.md); není klinickým zdrojem ani důkazem doručení na instalovaném GlucoBite. Přečteny příslušné oddíly, nikoli proveden test zařízení.

## Technické zdroje Android a laboratorního NFC

Přečtené 24. října 2026: [Android PermissionController](https://developer.android.com/reference/androidx/health/connect/client/PermissionController), [nastavení FileProvider](https://developer.android.com/training/secure-file-sharing/setup-sharing), [NIST CMAC příklady](https://csrc.nist.gov/CSRC/media/Projects/Cryptographic-Standards-and-Guidelines/documents/examples/AES_CMAC.pdf) a [DiaBLE Libre2.swift](https://github.com/gui-dos/DiaBLE/blob/main/DiaBLE/Libre2.swift). Jde o technické kontrakty, příklady primitiva a stopu původu. Nepodkládají klinické parametry vlastního ADC, teploty, stáří nebo CURRENT. Přesná podpora i omezení jsou rozepsané v [pravidlových kartách](libre-laboratorni-pravidla.md). Upstream commit DiaBLE není připnutý; lokální implementace má vlastní zaznamenaný SHA.

## SOURCE-ADA-EASD-2026-ADULTS

**Citace:** Holt RIG, DeVries JH, Hess-Fischl A, et al. The management of type 1 diabetes in adults. The updated 2026 consensus report by the American Diabetes Association (ADA) and the European Association for the Study of Diabetes (EASD). Diabetologia. Published 16 September 2026. doi:10.1007/s00125-026-06833-z. PMID 42747450.

[Zdroj](https://link.springer.com/article/10.1007/s00125-026-06833-z)

**Vztah k dokumentaci:** Klinický kontext léčby hypo; běžný postup a AID se rozlišují.

**Pasáž:** Oddíl 9, Treatment of hypoglycaemia.

**Populace a rozsah:** Dospělí s DM1.

**Omezení:** Nepotvrzuje vlastní gramové převody, párování, UI okna ani klinickou výkonnost GlucoBite.

**Dostupnost a kontrola (2026-10-24):** Přečten příslušný oddíl, úvod a změny; celý článek netvrzen jako přečtený. Stav: přezkoumána konkrétní pasáž.

**Aktualizace:** Oprava 30.9.2026, DOI 10.1007/s00125-026-06893-1: jednotky C-peptidu. Úzké hledání DOI/oprav/stažení není systematické vyloučení dalších změn.

## SOURCE-OURA-AUTH-2026

**Citace:** Oura. Oura API Documentation: Authentication.

[Zdroj](https://cloud.ouraring.com/docs/authentication)

**Vztah k dokumentaci:** Autorizační/tokenové URL, scopes, jednorázová obnova a doporučené PKCE.

**Pasáž:** Scopes; Server-side Flow; Refresh Token; code_challenge/code_verifier.

**Rozsah:** Kontrakt poskytovatele Oura API.

**Omezení:** Nedokládá konkrétní účet ani příčinu šestihodinové expirace GlucoBite.

**Kontrola (2026-10-24):** Příslušné oddíly byly přečteny.

**Aktualizace:** Živá dokumentace, bez tvrzení připnuté verze.

## SOURCE-OURA-ERRORS-2026

**Citace:** Oura. Oura API Documentation: Error Handling.

[Zdroj](https://cloud.ouraring.com/docs/error-handling)

**Vztah k dokumentaci:** Rozlišení neplatného tokenu, chybějícího scope a omezení četnosti.

**Pasáž:** Common HTTP Errors; OAuth2 error example and fields.

**Rozsah:** Chybový kontrakt Oura API.

**Omezení:** Samotná 401 není dokladem právě chybějícího SpO₂ scope.

**Kontrola (2026-10-24):** Příslušné oddíly byly přečteny.

**Aktualizace:** Živá dokumentace; konkrétní integrační výsledek nebyl ověřován.

## SOURCE-PYDEXCOM-PUBLISHED-2026

**Citace:** pydexcom maintainers. Published API/source documentation: Dexcom, GlucoseReading and const.

[Zdroj](https://gagebenne.github.io/pydexcom/pydexcom.html)

**Vztah k dokumentaci:** Provenance knihovního klienta; publikovaný parser DT s offsetem, desetinné zaokrouhlení mmol/L a jedno opakování po SessionError.

**Pasáž:** Dexcom constructor and get_glucose_readings; GlucoseReading constructor/mmol_l; const.Region.

**Rozsah:** Kontrakt aktuálně publikované komunitní knihovny, nikoli výrobní nebo klinická garance Dexcom.

**Omezení:** requirements má >=0.5.0; instalovaná verze nebyla zjišťována. Dokumentace upstreamu se může měnit.

**Kontrola (2026-10-24):** Přečtena byla konkrétní zveřejněná těla konstruktoru, parseru a metod. Bez autentizace a provider requestů.

**Aktualizace:** Živá primární dokumentace správce knihovny; není připnutá instalace.

## SOURCE-PYTHON-DATETIME-2026

**Citace:** Python Software Foundation. Python 3.14 documentation: datetime.timestamp.

[Zdroj](https://docs.python.org/3.14/library/datetime.html#datetime.datetime.timestamp)

**Vztah k dokumentaci:** Naivní datetime.timestamp předpokládá lokální systémové pásmo; aware datum respektuje offset.

**Pasáž:** datetime.timestamp; související poznámky o rozsahu a převodu.

**Rozsah:** Kontrakt standardní knihovny, použitý k výkladu vlastního výrazu timestamp().

**Omezení:** Bez zkoušky skutečné zóny backendu nebo konkrétního provider měření.

**Kontrola (2026-10-24):** Příslušný kontrakt přečten v primární dokumentaci; žádné měření reálných dat.

**Aktualizace:** Verzovaná dokumentace řady 3.14; nesvědčí o verzi nasazeného backendu.

## SOURCE-PYTHON-ROUND-2026

**Citace:** Python Software Foundation. Python3.14 documentation: round.

[Zdroj](https://docs.python.org/3.14/library/functions.html#round)

**Vztah k dokumentaci:** Vestavěné round při stejně vzdálených možnostech volí sudou; přesnost float může ovlivnit nejbližší výsledek.

**Pasáž:** Built-in Functions:round,hlavní kontrakt a poznámka o float.

**Rozsah:** Technický kontrakt Python round použitý vlastním helperem délky.

**Omezení:** Neověřuje výrobní životnost,klinickou vhodnost nebo všechny typy přímých vstupů.

**Kontrola (2026-10-24):** Konkrétní primární pasáž byla přečtena.

**Aktualizace:** Verzovaná dokumentace 3.14,nikoli důkaz nasazeného interpreteru.

## SOURCE-DART-DURATION-2026

**Citace:** Dart maintainers. dart:core Duration API.

[Zdroj](https://api.dart.dev/dart-core/Duration-class.html)

**Vztah k dokumentaci:** Duration je nezávislá na kalendáři; den je 24h a inDays krátí celkový interval směrem k nule.

**Pasáž:** Duration class overview and integer-unit getters.

**Rozsah:** Technický kontrakt Dart času.

**Omezení:** Neověřuje konkrétní OS časovou zónu,plánování budíku nebo zdravotní vhodnost intervalu.

**Kontrola (2026-10-24):** Konkrétní primární pasáže byly přečteny; aplikační těla nejsou nově vykonaná.

**Aktualizace:** Živá API dokumentace;není důkaz verze nasazenéhoAPK.

## SOURCE-DART-HASHCODE-2026

**Citace:** Dart maintainers. dart:core Object.hashCode API.

[Zdroj](https://api.dart.dev/dart-core/Object/hashCode.html)

**Vztah k dokumentaci:** Obecný hash kontrakt připouští kolize a nevyžaduje shodu mezi spuštěními.

**Pasáž:** Object.hashCode requirements and collision paragraph.

**Rozsah:** Obecný technický kontrakt hashCode,nikoli měření konkrétního String runtime.

**Omezení:** Nedokládá,že se určitý penId hash skutečně změnil mezi běhy;modulo 1000 má konečnou kapacitu.

**Kontrola (2026-10-24):** Primární pasáž byla přečtena;dřívější syntetický nález 224 se neopakoval.

**Aktualizace:** Živá API dokumentace;bez přiřazení konkrétního Flutter buildu.

## Primární technické zdroje logging kontraktu

- `SOURCE-UVICORN-0271-ACCESS-LOG`:[Uvicorn maintainers. HTTP h11 and httptools implementations,tag 0.27.1.](https://raw.githubusercontent.com/encode/uvicorn/0.27.1/uvicorn/protocols/http/h11_impl.py). Pět access argumentů,cesta/query na indexu 2 a zápis při začátku odpovědi. Rozsah:h11_impl.py441–454;httptools_impl.py450–458. Nejde o důkaz běžící konfigurace nebo klinické vhodnosti. [Druhý HTTP backend](https://raw.githubusercontent.com/encode/uvicorn/0.27.1/uvicorn/protocols/http/httptools_impl.py).
- `SOURCE-PYTHON-311-LOGGING-FILTER`:[Python maintainers. Python3.11 logging,Filter Objects.](https://docs.python.org/3.11/library/logging.html#filter-objects). Filter může odmítnout nebo změnit record;jeho působnost závisí na připojení k loggeru či handleru. Rozsah:Filter Objects,filter(record),logger/handler placement paragraphs. Nejde o důkaz běžící konfigurace nebo klinické vhodnosti.

### SOURCE-SQLALCHEMY-20-SESSION-FLUSH

SQLAlchemy authors. [Session Basics:Flushing](https://docs.sqlalchemy.org/en/20/orm/session_basics.html#flushing),řada 2.0;ověřeno 24.10.2026. Technický podklad ke sdílené session a flush při commit,nikoli klinická publikace. Projekt deklaruje 2.0.28;čtená online řada nyní uvádí 2.0.55. Dokumentace knihovny nedokládá skutečné nastavení nebo vykonání transakce GlucoBite. [Použití v popisu účtu](../technika/ucet-kategorie-bootstrap.md).

## Primární rozhraní textových transformací

[Použití v GlucoBite](../technika/textove-cisteni.md). Technický rozbor zdroje neprokazuje univerzální bezpečnost všech výstupních kontextů.

### SOURCE-BLEACH-640-CLEAN

[Bleach maintainers. Sanitizing text fragments, version 6.4.0.](https://bleach.readthedocs.io/en/v6.4.0/clean.html). Čištění HTML fragmentu nenahrazuje escapování atributů ani jiných výstupních kontextů. GlucoBite navíc vrácený text dekóduje. Pasáž: signatura clean, volby tags/strip/strip_comments a úvodní upozornění na výstupní kontext. Deklarovaná verze není důkaz nasazení; knihovny se nespouštěly.

### SOURCE-PYTHON312-HTML-ESCAPE

[Python Software Foundation. Python3.12 html module.](https://docs.python.org/3.12/library/html.html#html.unescape). unescape dekóduje pojmenované a číselné reference podle pravidel HTML5; escape je samostatná výstupní transformace. Pasáž: popisy funkcí html.escape a html.unescape. Deklarovaná verze není důkaz nasazení; knihovny se nespouštěly.

### SOURCE-PYTHON312-UNICODE-NORMALIZE

[Python Software Foundation. Python3.12 unicodedata.normalize.](https://docs.python.org/3.12/library/unicodedata.html#unicodedata.normalize). NFD provádí kanonický rozklad, který se liší od kompatibilitního rozkladu NFKD. Ztrátový převod na ASCII je další samostatný krok aplikace. Pasáž: přehled normalizačních forem a rozdíl NFD proti NFKD. Deklarovaná verze není důkaz nasazení; knihovny se nespouštěly.

## Odborný kontext ranních ukazatelů a korekčních upozornění

[Výklad](ranni-zatez-nemoc-upozorneni.md) a [matice 28](ranni-zatez-nemoc-tvrzeni.md). Starší autority Oura, ADA/EASD2026 a Walsh2014 se používají opakovaně; nezískávají novou klinickou validaci.

### SOURCE-ISPAD-2022-SICK-DAY

[Phelan et al. Sick day management in children and adolescents with diabetes. Pediatric Diabetes23:912–925,2022.](https://www.ispad.org/static/6551d05a-156c-4772-a32a6d663fcfc2d4/2022CGCh13PediatricDiabetes-2.pdf). DOI `10.1111/pedi.13415`.

Pediatrický konsenzus, nikoli zkouška GlucoBite. Oddíly 3 a 7.2 a tabulka 2; situační potřeba a změna podávané dávky nejsou univerzální procentní změnou rezistence.

Přístup: Oficiální 14stránkové PDF, textově čtené vybrané celé oddíly, ne kompletní bibliografie a tabulky. Verze/opravy: Pediatric Diabetes 23:912–925, 2022. Webový rozcestník datovaný 2024 odkazuje na tentýž dokument 2022. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.

### SOURCE-SMARR-2020-FEVER

[Smarr et al. Feasibility of continuous fever monitoring using wearable devices. Scientific Reports10:21640,2020.](https://www.nature.com/articles/s41598-020-78355-6). DOI `10.1038/s41598-020-78355-6`.

Prvních 50 vybraných samohlášených infekčních epizod; analýza proveditelnosti. Oddíly metod, výsledků a diskuse o teplotních anomáliích; nevaliduje místní skóre, každou nemoc ani dnešní glykémii DM1.

Přístup: Čtené primární indexované Methods/Results/Discussion a PubMed; nikoli nově provedená analýza dat. Verze/opravy: 14. 12. 2020; přečtená oprava 15. 3. 2022 DOI 10.1038/s41598-022-08621-2 upřesňuje osoby s plným přístupem k datům, nikoli validaci GlucoBite. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.

### SOURCE-MASON-2022-TEMPREDICT

[Mason et al. Detection of COVID-19 using multimodal data from a wearable device: results from the first TemPredict Study. Scientific Reports12:3463,2022.](https://www.nature.com/articles/s41598-022-07314-0). DOI `10.1038/s41598-022-07314-0`.

Retrospektivní multimodální model se 73 vybranými tréninkovými a 10 dalšími validačními případy. Abstrakt, výsledky a popis referenčního období pro PX: předstih vůči testu není zaručený předstih vůči příznakům. Jiný model a referenční období.

Přístup: Přímo přístupné primární HTML Results/Discussion/Methods, hlavně L98–203, L279–314. Verze/opravy: 2. 3. 2022; přečtená Author Correction 16. 3. 2022 DOI 10.1038/s41598-022-08723-x opravuje financování. Oura dodala hardware a podporu. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.

### SOURCE-DONGA-2010-SLEEP-T1D

[Donga et al. Partial sleep restriction decreases insulin sensitivity in type 1 diabetes. Diabetes Care33:1573–1577,2010.](https://pubmed.ncbi.nlm.nih.gov/20357381/). DOI `10.2337/dc09-2317`.

Sedm dospělých DM1, normální a omezená noc, euglykemický clamp. Autorský abstrakt: experimentální citlivost není Oura SleepScore, denní predikční pravděpodobnost ani univerzální dávková změna.

Přístup: Přímo přečtený autorský abstrakt na PubMed, indexované metody vydavatele; přímý vydavatel 403, PMC kontrola prohlížeče. Verze/opravy: Diabetes Care33:1573–1577,2010; zde nebyl dohledán samostatný erratum, ne absolutní důkaz absence oprav. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.

### SOURCE-VISWANATH-2026-DM-WEARABLE

[Viswanath et al. Sleep and temperature data from wearable devices support noninvasive detection of diabetes mellitus in a large-scale, retrospective analysis. Communications Medicine6:223,2026.](https://www.nature.com/articles/s43856-026-01501-0). DOI `10.1038/s43856-026-01501-0`.

Retrospektivní samohlášená diagnóza; typy diabetu nerozlišené, bez glukózových dat. Abstrakt, diskuse a omezení: rozlišování diagnózy z delšího okna není predikce dnešní glykémie nebo místní detektor nemoci.

Přístup: Primární HTML Methods/Discussion a metadata; bez přístupu k individuálním datům nebo doplňkovým datasetům. Verze/opravy: Publikováno16.3.2026; stránka uvádí Version of record 14.4.2026. Přiznány vazby části autorů na Oura. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.

### SOURCE-ALEPPO-2017-TREND-ARROWS

[Aleppo et al. A Practical Approach to Using Trend Arrows on the Dexcom G5 CGM System for the Management of Adults With Diabetes. Journal of the Endocrine Society1:1445–1460,2017.](https://academic.oup.com/jes/article/1/12/1445/4642923). DOI `10.1210/js.2017-00388`.

Expertní postup pro dospělé a Dexcom G5; nikoli studie podmínek GlucoBite. Oddíly 2 a 4 a obrázek 4: trend a postprandiální inzulin mají kontext; přesné místní N1–N3 a jejich přínos tím nejsou ověřeny.

Přístup: Přečtený indexovaný primární text sekcí 2/4 a Fig4 z OUP/PubMed; přímé OUP přesměrování selhalo. Verze/opravy: J Endocr Soc1:1445–1460,20.11.2017. Čtena jen jmenovaná relevantní místa, ne všechny klinické příklady. Kontrola 24. 10. 2026. Posouzeny uvedené pasáže, nikoli nová analýza původních dat.
