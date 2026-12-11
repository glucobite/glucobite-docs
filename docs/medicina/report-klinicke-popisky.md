# Klinické vysvětlivky, orientační čáry a kategorie v reportu

[Medicínská příručka](README.md) · [Prahy barev](report-prahy.md) · [Reference](../reference/backend/report-klinicke-popisky.md) · [Bibliografie](zdroje.md)

**Karta CALC-REPORT-KLINICKE-POPISKY.** Aktivní vysvětlivky rendereru podle [dokumentovaného snímku a vydání](../zmeny/vydani.md). Vlastník: reporty a odborný posuzovatel. Technický přezkum 18. října 2026; klinické schválení implementace neproběhlo.

Report vedle naměřených nebo vypočtených čísel uvádí obecný odborný kontext. Věta, orientační čára, kategorie a barevné upozornění jsou rozdílné výstupy. Zde popsané helpery většinou pouze sestaví text: nepřepočítávají laboratorní výsledek ani nevolí osobní léčebný cíl.

## Kdy se vysvětlivky zobrazují

Aktuální renderer potlačuje dospělé cíle HbA1c, tlaku, PPG a spánku, dospělé štítky BMI a související čáry grafů, pokud má profil skupinu pediatrie. Čísla samotných měření tím obecně nezmizí. Není doplněn náhradní dětský cíl nebo percentil.

Brána vychází z předaného age_group. Neznámý řetězec se nepočítá jako pediatrie; datový export navíc chybějící věk řadí do dospělé větve. Vysvětlivka pro dospělé tedy sama nepotvrzuje úplnost data narození. [Věkové zařazení a jeho meze](report-prahy.md).

<a id="populace-podkladu-a-brana-zobrazeni"></a>
### Populace podkladu a brána zobrazení

Podklad LX5-01 vztahuje níže citovaný obecný HbA1c a PPG kontext k **většině netěhotných dospělých s diabetem**, s individuální volbou cíle. Brána reportu však ověřuje pouze věkovou skupinu; **těhotenství ani osobní použitelnost těchto hodnot neověřuje**. Zobrazení věty nebo čáry tedy není potvrzením příslušnosti k populaci podkladu. [ADA, cílová rozmezí](https://diabetes.org/living-with-diabetes/treatment-care/checking-your-blood-sugar).

| Situace | Co současná větev skutečně udělá | Co z toho nelze vyvodit |
|---|---|---|
| Známý věk 18–64 let | Datový export zařadí dospělou skupinu; renderer připustí obecný HbA1c a PPG kontext, pokud jsou příslušná data. | Neověřuje těhotenství ani individuální vhodnost obecného cíle. |
| Známý věk alespoň 65 let | HbA1c používá samostatný text L4-21 a pevnou seniorskou čáru; PPG zůstává větví LX5-01. | Věk sám nerozhoduje o zdravotním stavu ani nevybírá osobní cíl. |
| Věk pod 18 let / přesná skupina pediatrie | Dospělý text HbA1c a PPG a příslušná dospělá anotace se vynechají. | Nevzniká tím dětský cíl ani odborné posouzení dítěte. Samotné výsledky měření mohou zůstat. |
| Chybějící věk nebo jiná hodnota skupiny než pediatrie | Export chybějící věk řadí k dospělým. Renderer s chybějícím klíčem použije dospělou skupinu; jiná hodnota než přesné pediatrie projde jeho branou. | Přítomnost obecného kontextu nepotvrzuje známý dospělý věk. |
| Těhotenství nebo jiná okolnost vyžadující individuální posouzení | Tato větev nevybírá variantu podle těhotenství; o zobrazení rozhoduje popsaná věková a datová brána. | Citace ani zobrazení nepotvrzují platnost tohoto obecného srovnání mimo vymezenou populaci. Jiné cíle tato dokumentační revize nestanovuje. |

Věk se v datovém exportu odvozuje od data narození a dne sestavení v reportové časové zóně, nikoli od posledního dne zvoleného období. Samostatné profilové pole v jiné části systému tuto bránu automaticky nemění. Zde je doloženo čtení současného zdroje; případ skutečného uživatele ani klinická přijatelnost reportu tím ověřeny nejsou.

Některé textové helpery se nejprve vypočítají i pro dětský profil a teprve výsledný HTML fragment či anotace se vynechá. Proto samotné volání helperu není důkazem, že text čtenář skutečně uvidí. Tato závislost byla ověřena vykonáním původních podmínek a přiřazení volajícího se smyšlenými profily.

## HbA1c: vysvětlení a čára mají jinou podrobnost

| Větev rendereru | Textový kontext | Čára grafu |
|---|---|---|
| Běžná dospělá | <7 % pro mnoho dospělých | 7 % |
| Senior | Zdraví starší lidé <7,0–7,5 %, složitější zdravotní stav <8,0 % | Pevně 7,5 % |
| Pediatrie | Dospělá věta se vynechá | Dospělá anotace se vynechá |

Věta o HbA1c se v příslušné sekci zobrazí jen při příznaku dostupnosti a počtu alespoň jednoho záznamu HbA1c a při nepediatrické skupině. Plátno trendového grafu navíc vyžaduje alespoň dvě položky v seznamu měření; teprve k takovému grafu může patřit připravená anotace. Jde o samostatné datové podmínky, nikoli ověření populace. Orientační čára je neutrální a její vrácená hodnota není výsledek vyhodnocení zdravotního stavu. U seniora program zvolí horní konec pevného rozmezí; **nevybírá mezi cíli podle skutečné křehkosti, komorbidit nebo funkčního stavu**. Tato omezená volba nesmí být vykládána jako osobní doporučení.

ADA na pacientské stránce uvádí pro většinu netěhotných dospělých **s diabetem** obecný cíl HbA1c pod 7 % a současně potřebu individuální volby. Stejná úvodní populační věta se vztahuje i na tam uvedený PPG kontext. To podporuje vymezené obecné srovnání, ne automatickou diagnózu z jediné hodnoty nebo osobní vhodnost cíle. [LX5-01, část o cílových rozmezích](https://diabetes.org/living-with-diabetes/treatment-care/checking-your-blood-sugar).

Pro starší dospělé se používá L4-21 a jeho rozlišení zdravotního stavu. Přesný rozsah přezkoumaných pasáží je v [bibliografii](zdroje.md#l4-21); pravidlo zařazení podle samotného věku a výběr jedné čáry zůstávají rozhodnutím programu. Laboratorní HbA1c a CGM odhad GMI jsou odlišné veličiny.

## PPG: od začátku jídla a s uvedeným druhem měření

Vysvětlivka PPG v aplikaci uvádí kapilární glykémii 1–2 hodiny **od začátku jídla**, hranici<10,0 mmol/L a dovětek, že CGM je přibližné srovnání. Helper sám nevybírá měření, nepřevádí čas od konce jídla a nevyhodnocuje úspěch bolusu.

Primární stránka ADA uvádí postprandiální plazmatickou glykémii pod 180 mg/dL v uvedeném časovém okně, v témže kontextu většiny netěhotných dospělých s diabetem a individuální volby cíle. Převedený číselný kontext není důkazem přesné ekvivalence senzoru a kapilárního měření u konkrétního člověka. [LX5-01](https://diabetes.org/living-with-diabetes/treatment-care/checking-your-blood-sugar). V reportu musí mít datová sekce alespoň tři analyzovaná jídla a věta navíc vyžaduje nepediatrickou skupinu. Tyto podmínky neověřují těhotenství, úplnost záznamu jídel ani kvalitu následného CGM.

## Krevní tlak: kontext léčby, nikoli diagnóza

Text uvádí **cíl při léčbě hypertenze u diabetu <130/80 mmHg, pokud jej lze bezpečně dosáhnout**. Neříká, že jediné měření nad čarou stanovuje hypertenzi. Nezavádí barevné kategorie jednotlivých záznamů ani automatickou změnu léčby. Podkladový datový export může mít vlastní klasifikaci; to je jiná funkce popsaná v [kartě tlaku](klasifikace-tlaku.md).

Použitý jednostránkový materiál ADA 2026 se týká potvrzené hypertenze a uvádí také odlišný systolický kontext pro vysoké kardiovaskulární či renální riziko. Reportová věta tuto podrobnější větev nevybírá, proto není úplným přepisem doporučení. [LX5-02, oficiální materiál ADA](https://professional.diabetes.org/sites/dpro/files/2026-04/treatinghypertension_hcp-march2026.pdf).

## BMI: nejprve číslo, potom štítek

Helper přijímá již vypočtené BMI v kg/m². Pod 18,5 vrací podváhu, od 30 obezitu, jinak od 25 nadváhu. Interval 18,5 až<25 ponechá bez štítku. Chybějící nebo nepřevoditelný vstup také vrátí prázdný text; **prázdný štítek proto sám neznamená potvrzený běžný výsledek**.

WHO GHO uvádí příslušné hranice pro dospělé a oddělené ukazatele pro děti. Tato stránka neopravňuje použít dospělý štítek místo dětského percentilu. [LX5-03, ukazatele WHO](https://www.who.int/data/gho/data/themes/topics/topic-details/GHO/body-mass-index).

Hlavička reportu používá hmotnost a výšku z profilu: BMI=kg/(cm/100)². Vyžaduje pravdivou hmotnost, pravdivou výšku a výšku>0. Výsledek **zaokrouhlí na jednu desetinu před zařazením do kategorie**. Například syntetických 76,44 kg a175 cm dává 24,96, zobrazené 25,0 a štítek nadváhy. Karta posledního BMI naopak přebírá již připravené číslo datové vrstvy; tento helper neobnovuje jeho původní přesnost.

Štítek je textový, bez hodnotící barvy. Záporné číslo nebo boolean projde převodem float a může vyvolat kategorii; samostatná sonda tohoto helperu nedokládá taková skutečná data. Kontrola vstupu a klinický význam BMI jsou jiné vrstvy.

## Spánek: obecné minimum není hodnocení hodinek

Věta používá 7 a více hodin a citaci AASM. Nevytváří horní mez, osobní skóre ani klinický závěr z jedné noci. Dospělý kontext se v pediatrické větvi skryje.

AASM doporučuje pravidelný noční spánek alespoň 7 hodin u dospělých a připouští individuální potřeby. Stránka uvádí aktualizaci stanoviska14.8.2015; dnešní datum kontroly z ní nedělá nové doporučení 2026. [LX5-04, stanovisko AASM](https://aasm.org/advocacy/position-statements/adult-sleep-duration-health-advisory/). Obecný zdroj nevaliduje přesnost Garmin/Oura odhadu spánku.

## Bazální inzulin: podíl a odborný kontext

bazal_podil_veta_d66 dostává **procento celkové denní dávky**, ne poměr 0–1. Dodané číslo zaokrouhlí na celé procento a připojí kontext 30–50 %. Výpočet bazálu a TDD neprovádí. Věta nehodnotí podíl jako normální či vysoký a nepředepisuje jeho změnu.

ADA 2026 v oddílu pro dospělé s DM1 uvádí obecný podíl bazálu 30–50 % a kontext obvyklé celkové dávky 0,4–1U/kg/den. Popis není univerzálním dávkovacím limitem pro všechny typy diabetu, věky a situace. [L1-18, oddíl 9 a tabulka 9.1](https://diabetesjournals.org/care/article/49/Supplement_1/S183/163934/9-Pharmacologic-Approaches-to-Glycemic-Treatment).

Vlastní detekční prahy karet bazálu, například 30/60 nebo 25 %, jsou od tohoto citovaného rozmezí oddělené programové podmínky. Samotné připojení citace k vysvětlení je nepřevádí na doporučení ADA.

## ISF a AUC: vysvětlivka přebírá algoritmus

Text ISF čte konstanty společné služby: pokles v 3 h okně, předchozí jídlo alespoň 3 h (pizza efekt 5 h), bez jídla/rescue v okně, CGM pokrytí 80 %, jeden senzor, medián 90 dní a minima 5 korekcí pro blok a 10 pro den. Český zdrojový text používá slova „opravdu zapusobil“. Jmenovatelem je však **modelované množství účinku inzulinu v U**, vypočtené z IOB na začátku a konci okna a ze zaznamenaných dávek uvnitř. Nejde o přímo naměřený fyziologický účinek ani o prosté dělení jednou zapsanou dávkou. Tento výklad nepřepisuje text aplikace.

Tato stručná věta není kompletní specifikace výběru korekcí. Služba má například další podmínku pro rescue před korekcí a kontroly průběhu glykémie. Všechny kroky, jednotky a použitelnost patří do [karty ISF](isf.md). Ověření textu neprovádělo nový odhad ISF.

Vysvětlivka patří do záložního sestavení sekce ISF. Renderer ji připraví i tehdy, když ji později nepoužije: rozhoduje typ položky `adv["isf_odhad"]`, nikoli samotné zavolání helperu.

| Předaný podklad | Výsledné sestavení sekce |
|---|---|
| `isf_odhad` chybí, je null nebo není slovník | `_isf_od` je None; záložní větev zahrne tuto vysvětlivku i ve stavu nedostatku dat nebo chyby odhadu |
| `isf_odhad` je slovník, včetně prázdného | Pozdější větev sekci přepíše vlastní tabulkou a metodickým textem bez této vysvětlivky |

Výsledek adaptéru ani samotná přítomnost helperu tedy neprokazují, že stejná věta bude v každém finálním reportu. Toto je čtení aktuálního sestavení sekce; nový celý HTML/PDF průchod nebyl proveden.

auc_pasma_text_d74 vypíše pouze <200/200–500/>500. Nepřidá barvu, klinické hodnocení ani jednotku; tu určuje konkrétní [výpočet odezvy jídla](auc-odezva-jidla.md). Jde o vlastní číselná pásma zobrazení, nikoli o rozhodnutí, že určité jídlo je vhodné či nevhodné.

## Ověření a příklady

| Situace | Výsledek ověřeného kódu |
|---|---|
| BMI 18,5 | Bez štítku podváhy |
| BMI 25 | Nadváha, bez hodnotící barvy |
| BMI 30 | Obezita má přednost před nadváhou |
| Chybějící BMI | Prázdný štítek |
| Dětská skupina, číselné BMI 25 | Číslo může zůstat, dospělý štítek se skryje |
| Senior, anotace HbA1c |7,5 %, nikoli individuálně zvolený cíl |
| Dětská skupina | Potlačené příslušné věty a anotace |
| Podíl bazálu 40,5 % | Python celočíselný formát 40 %, bez nového výpočtu podílu |

**85/85 kontrol** vykonalo 9 původních helperů, skutečné konstanty ISF a vybrané původní výrazy volajícího. Kontrolováno bylo potlačení dospělých popisků a čar u pediatrie, zaokrouhlení BMI, hranice kategorií a texty v obou číselných locale. Citace byla explicitní testovací značka. Bez skutečného profilu, laboratorního záznamu, databáze, plného rendereru nebo klinického posouzení. [Rozsah důkazu](../vyvoj/overeni-dokumentace.md#overeni-report-klinicke-popisky).

## Navazující vykreslení

[Grafy a číselné popisky](../technika/report-grafy.md) doplňují zdravotní šipky, formátování laboratorních hodnot a skutečně používané části jejich návratových hodnot. Barva uložená ve starší pomocné trojici sama nedokládá, že ji současná karta vykreslí.
