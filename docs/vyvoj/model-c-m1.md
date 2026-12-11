# Model C M1: oddělení osob, srovnání modelů a rozhodovací podmínky

[Vývoj](README.md) · [Předchozí audit M0](model-c-m0.md) · [Výpočty rizika a příznaky](../medicina/model-c-riziko.md) · [Rozšířená varianta M1-v2](model-c-m1-v2.md) · [Všechny funkce obou skriptů](../reference/backend/model-c-m1.md)

M1 zkoumá, zda lze z údajů známých při dávce předpovědět budoucí nízkou glukózu lépe než pomocí jednoduchých základních modelů. Jde o výzkum na vývojových osobách každé veřejné studie zvlášť. Výsledek této fáze neschvaluje doporučování inzulinu ani zapnutí modelu v aplikaci. Platnost popisu odpovídá [dokumentovanému snímku](../zmeny/vydani.md); historický report se nesmí považovat za nový běh současné implementace.

## Vstupy a výsledek

Skript `model_c_m1_risk_backtest.py` potřebuje tabulku MetaboNet, rozdělení osob z M0 a report M0. Podporuje DCLP3, DCLP5, Flair a Loop. Z rozdělení přebírá vývojové osoby a uzamčené osoby určené pro pozdější test. Před čtením studie odmítne jejich průnik. Po načtení připravených příkladů ještě zkontroluje, že mezi jejich osobami není nikdo z uzamčené skupiny.

Samotný soubor M0 reportu neslouží jako závora vyžadující předchozí GO: hlavní funkce jeho stav výslovně nekontroluje. Použije z něj osobní souhrnné počty pro interpretační poznámku. Předání těchto souborů proto není automaticky důkazem splnění všech předchozích podmínek. [M0](model-c-m0.md) popisuje vlastní datovou podporu odděleně.

Výstup tvoří výsledkový JSON, čtenářský Markdown, manifest rozdělení a manifest původu. Trénované váhy se tímto skriptem neexportují do registru modelů. `serving_approved` zůstává `false` i při GO do M2. Úspěšný návrat procesu s kódem 0 znamená dokončení výstupu, nikoli splněnou výzkumnou nebo klinickou podmínku.

## Jak vznikají příklady

Scanner vybere pouze zvolenou studii a výslovně předaná ID osob. Čte sloupce `id`, `date`, `CGM` a `bolus`, po blocích nejvýše 131 072 řádků, bez souběžných vláken Arrow. Všechny řádky jedné osoby musí být v tabulce souvislé. Opakované objevení již uzavřené osoby nebo nepřítomnost některého požadovaného ID vyvolá chybu.

Pro každou osobu zavolá [rizikový builder](../medicina/model-c-riziko.md), který zkontroluje dávky, historii, pokrytí a cílové okno. Nezávislá dávková okna vybírá před prohlížením labelů. Cíl používá aktuální [C kontrakt](../medicina/model-c-kontrakt.md): souvislý nízký úsek musí celý splnit předepsané trvání v budoucím čtyřhodinovém okně. M1 si neuchovává vlastní odlišnou starou definici labelu.

Scanner vrátí 22 příznaků na příklad, binární label, čas rozhodnutí, osobu, následný inzulin a příznak pozdější dávky. Zvlášť ponechá počty kandidátů, čistých dávek, nezávislých příkladů a dodatečně vyřazených příznaků za každou načtenou osobu. Osoba bez hodnotitelného okna se objeví v načteném souhrnu, ale ne mezi osobami modelového hodnocení. Tyto dva počty mají odlišný význam.

Příznaky a následné jednotky se ukládají jako `float32`, labely a příznaky jako `uint8`, časy a souhrnné počty jako `int64`; textové ID používá `U64`. Toto úložiště není neomezeným formátem pro libovolně dlouhé identifikátory. Následný inzulin je zde pouze údaj pro rozbor výsledku, nevstupuje mezi příznaky modelu.

## Pět vnějších skupin a vnitřní kalibrace

Každá hodnotitelná osoba dostane podle deterministického otisku studie a ID jednu z pěti skupin. Při jednom průchodu je celá tato skupina validační. Z ostatních osob vybere další deterministický otisk přibližně pětinu pro kalibraci; zbývající slouží k fitu. Konkrétní zaokrouhlení a minimum popisuje [referenční modul rizika](../medicina/model-c-riziko.md#dělení-osob-a-kalibrační-podmnožina).

Trénink, kalibrace a validace mají tedy oddělené osoby. Kalibrace převádí surové skóre na pravděpodobnost pomocí Plattovy transformace. Hodnoty z validační skupiny nefitují model ani jeho kalibraci. Každý příklad dostane právě jednu predikci z průchodu, ve kterém byla jeho osoba vynechána z fitu i kalibrace; tomu se v reportu říká OOF.

Při prázdné validační skupině se běh zastaví. Stejně se zastaví, pokud kterákoli role nemá obě třídy. Výsledky s jedinou třídou se nepřepočítají na zdánlivě úspěšnou klasifikaci. Po všech průchodech musí být všechny čtyři predikční vektory konečné; nevyplněné nebo nečíselné hodnoty jsou chybou. Manifest uvádí skutečné seznamy osob jednotlivých rolí a jejich počty příkladů a pozitivních výsledků.

## Co se porovnává

| Model | Co se učí a z čeho | Úloha v M1 |
|---|---|---|
| Base-rate | Jediná pravděpodobnost odpovídající četnosti pozitivních výsledků mezi fit příklady. | Povinný základ pro rozlišování i Brierovo skóre. |
| Klinické pravidlo | Pevné skóre z glukózy, IOB, trendu a dávky; rizika skóre se odvozují z fit skupiny. | Povinné jednoduché srovnání, nikoli schválený klinický prediktor. |
| Základní logistika | Šest příznaků, standardizace z fit skupiny, logistická regrese a samostatná kalibrace. | Povinné srovnání, zda složitější model přináší něco navíc. |
| LightGBM | Všech 22 příznaků, pevné parametry a samostatná kalibrace. | Hlavní kandidát této varianty M1. |

Přesné příznaky, parametry a metriky jsou v [příručce rizika](../medicina/model-c-riziko.md). Nenastavují se zde dodatečně podle nejlepšího validačního výsledku. Studie se nespojují do jednoho trénovacího souboru.

## Osm povinných kontrol jedné studie

Pro přijetí musí současně projít:

1. Dolní mez 95% intervalu rozdílu osobního makro AUPRC LightGBM proti base-rate je ostře větší než nula.
2. Totéž proti klinickému pravidlu.
3. Totéž proti základní logistice.
4. Absolutní rozdíl průměrného předpovězeného a pozorovaného rizika nepřesáhne 1 procentní bod.
5. ECE nepřesáhne 1,5 procentního bodu.
6. Brierovo skóre LightGBM není vyšší než u base-rate.
7. Všechny vývojové příklady dostaly konečnou OOF predikci.
8. Role osob jsou oddělené ve všech průchodech.

Rovnost kalibračních mezí prochází; rovnost nule u dolní meze rozdílu AUPRC neprochází. Bootstrap má 4 000 opakování a pevný seed. Párovou jednotkou je osoba s pozitivními i negativními příklady; report vedle toho uvádí i celkové řádkové metriky. Osoba pouze s jednou třídou může být v celkovém souhrnu, ale neposkytuje příslušný párový makro rozdíl.

Chybí-li některé ze tří požadovaných srovnání nebo jeho dolní mez, příslušná kontrola zůstává přítomná a je neúspěšná. Nestačí, že ostatní dostupné kontroly prošly. Kalibrace používá současný výpočet ECE zachovávající shodné pravděpodobnosti ve stejném intervalu; vysvětlení je v [kalibrační tabulce](../medicina/model-c-riziko.md#kalibrační-tabulka-a-chyby).

Vedle této závazné brány vypočítá kód sedmikrokovou diagnostickou variantu `brief_proposed_checks`, která vypouští srovnání s logistikou. Její úspěch nenahrazuje osm povinných kontrol. Celkový GO do M2 vyžaduje nejméně dvě studie s úspěšnou závaznou branou. Počet názvů studií sám neprovádí novou kontrolu populačních duplicit.

## Pozdější péče a citlivostní rozbor

Odhadovaná událost vzniká za pozorované následné péče. Pozdější inzulin může souviset s výslednou glukózou, ale v čase původní dávky není znám. Skript proto uvádí četnost pozdější dávky a oken s nejméně 2 U následného inzulinu. Přesně 2 U se do této skupiny započítají.

Citlivostní rozbor odstraní okna s nejméně 2 U a přepočítá metriky nad již vzniklými OOF predikcemi. Model znovu neučí a nemění podle výsledku hlavní bránu. Zbude-li prázdný soubor nebo jediná třída, vrací `NOT_EVALUABLE` a počty. Toto vyřazení neposkytuje kontrafaktuální výsledek bez pozdější dávky.

## Cache, otisky a opakovatelnost

Klíč cache obsahuje verze M1, příznaků, kontraktu a labelu, studii a SHA zdrojové tabulky a M0 splitu. Příprava postupuje po dvaceti osobách v jednom odděleném pracovním procesu pro každou dávku. Dílčí názvy obsahují také otisk seznamu osob. Sloučení řadí příklady podle osoby a času a souhrny podle osoby.

Konečný soubor NPZ se při shodě klíče načte bez nového porovnání explicitně předaného seznamu osob. Je proto důležité, aby seznam skutečně vycházel z odpovídajícího M0 splitu; samostatné volání pomocníka s jinými ID a stejnými otisky může dostat starou cache. Hlavní funkce následně odmítá uzamčené osoby, ale neporovnává přesnou množinu ostatních vývojových ID. Poškozený NPZ může ukončit běh chybou; chybějící soubor nebo jiný klíč vede k nové přípravě.

Zápis NPZ používá dočasný soubor, `fsync` a nahrazení cíle. Nepoužívá následné úplné přečtení pro kontrolu. Logický otisk dat zahrnuje názvy polí, jejich typy, rozměry a souvislé bajty. Výsledkové soubory mají samostatné ověřené atomické zápisy; čtyřsouborová sada není jednou transakcí. Manifest eviduje i použití cache, verze knihoven a otisky zdrojů a výstupů.

## Co při čtení reportu ověřit

Datum běhu v kódu je pevná hodnota, nikoli automaticky dnešní datum. Renderer má také pevnou závěrečnou větu o NO-GO M2/M4/M5 a osobní interpretační text obsahuje historický počet šesti pozitivních výsledků. Tyto věty nejsou obecně odvozené z každého nově předaného reportu. Aktuální závěr je nutné číst z čísel, verzí, konkrétní brány a důkazu vykonání, nikoli z takové šablonové věty.

Dokumentační ověření použilo výhradně vymyšlené osoby a tabulky. Skutečně prošlo oběma původními Arrow scannery, cache, pětiskupinovým hodnocením se skutečnými malými fity scikit-learn a LightGBM a renderery. Chybové větve navíc používají výslovně označené náhrady prediktoru či intervalu. Nebyl spuštěn hlavní kohortní běh, čten reálný pacientský export ani vydán nový výzkumný verdikt.
