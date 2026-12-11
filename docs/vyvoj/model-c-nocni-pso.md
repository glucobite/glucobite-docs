# Model C: noční potvrzovací protokol PSO3 a PSO4

[Vývoj](README.md) · [Vývoj kalibrace M3-v2](model-c-m3-v2.md) · [Datový a rizikový výpočet](../medicina/model-c-riziko.md) · [Úplná reference](../reference/backend/model-c-nocni-pso.md)

Skript `nightly_model_c_new_cohorts.py` obsahuje výzkumný protokol pro ověření jedné předem určené kalibrační metody na PSO3 a PSO4. Jeho běžný vstupní bod je v [současném snímku](../zmeny/vydani.md) zablokován ochranou historické verze labelu. Ani režim `primary`, ani `reproduce` dnes nemá dokončit původní potvrzovací výpočet. Níže je přesný význam zachovaného kódu a jeho samostatných pomocných funkcí; nejde o návod k obejití ochrany nebo k aktivaci modelu.

## Co ověřuje a kdy se zastaví

Pevná hypotéza je `target_platt_ridge20_n16`: zdrojový logistický model, zdrojová Plattova kalibrace s rovnou celkovou vahou studií a další cílová úprava interceptu i sklonu s penalizací 20 na šestnácti osobách. Tento skript žádného jiného kandidáta nevybírá. Vstupní specifikace i rodičovská hypotéza musejí odpovídat pevným SHA. Jejich JSON obsah se po ověření otisku znovu neporovnává po položkách s běhovými konstantami.

Po kontrole těchto dvou souborů se hashují oba původní ZIP archivy. Teprve potom se volá `require_historical_label_lineage`. Současný label v2 tuto starou lineage odmítne před rozbalováním datových tabulek, učením a zápisem výstupů. **Ochrana tedy není před vším čtením vstupů:** výpočet SHA již četl bajty archivů. Chybějící soubor nebo nesprávný otisk může být první chybou ještě před ochranou labelu.

Výzkumný výsledek má vždy `serving_approved=false` a `m4_started=false`. Dvě úspěšné kohorty by vytvořily výzkumný verdikt `GO_MODEL_C_M3_V2`, nikoli uživatelské varování nebo schválení modelu k dávkování. Starý výsledkový soubor nelze vydávat za nově provedené hodnocení současného builderu a metrik.

## Jak se normalizují tabulky

PSO3 používá členy archivu `DataTables/cgm.txt` a `DataTables/pump.txt`; PSO4 používá `DataTables/PSO4CGM.txt` a `DataTables/PSO4Pump.txt`. Obě konfigurace čtou osobu `DeidentID`, čas `DataDtTm`, CGM `CGM` v mg/dl a fyzicky dodaný bolus `BolusDeliv` v jednotkách inzulinu. Soubory jsou oddělené svislítkem a dekódované jako Latin-1. Čtou se přímo ze ZIP, bez rozbalení do stromu aplikace.

CGM musí mít neprázdné ID a konečnou hodnotu od 9 do 720 mg/dl včetně. Bolus musí mít neprázdné ID a konečné množství větší než nula. Prázdné pole bolusu se přeskočí ještě před parsováním času. Hodnoty mimo rozsah, NaN nebo nekladné dávky se filtrují; nejsou automaticky započteny jako syntakticky vadný řádek. Počítadlo `malformed_rows` zachycuje pouze konkrétní výjimky `KeyError`, `TypeError` a `ValueError`.

Čas se ořízne a převede přes NumPy na nanosekundy. Tento helper nemá explicitní odmítnutí NaT: prázdný řetězec se převede na minimální celé číslo int64 a řádek s jinak platnou hodnotou může vstoupit do vstupních souhrnů. Počty přijatých řádků proto nejsou důkazem jejich úplné časové platnosti. Neprobíhá sjednocení časových pásem ani samostatné ověření dobové dostupnosti `available_at`; protokol předpokládá dostupnost podle času zařízení.

Do tvorby příkladů pokračují pouze osoby s CGM i dávkou. Řadí se nejprve podle délky textového ID, potom abecedně, takže `2` je před `10`. Časová pole CGM a dávek se spojí; u dávky je CGM NaN a u CGM je množství dávky NaN. Další řazení, deduplikaci, nezávislost oken, příznaky a label řeší společný [builder v2](../medicina/model-c-riziko.md). Výzkumné ID dostává předponu studie.

Normalizovaný výsledek obsahuje 51 příznaků ve float32, labely a příznak pozdější dávky v uint8, nanosekundové časy v int64, pozdější inzulin ve float32 a textová ID s kapacitou 64 znaků. Prázdný výsledek má správně dvourozměrnou matici 0 × 51. Nulová `positive_rate_pct` u prázdného výsledku je konvence souhrnu, nikoli doložené nulové riziko.

Souhrn rozlišuje přijaté syrové řádky, osoby s jednotlivým typem dat, jejich průnik, kandidátní dávky, čisté dávky a výsledná nezávislá okna. Počty syrových řádků zahrnují i osoby, které nemají druhý typ dat a nevytvoří příklad. Každá osoba v průniku má navíc vlastní souhrn.

## Zdrojový model a cílové osoby

Zdrojové vstupy jsou čtyři ověřené vývojové cache DCLP3, DCLP5, Flair a Loop. Jejich loader a pevná lineage jsou popsány u [M3-v2](model-c-m3-v2.md#přesně-vymezené-vstupy). V každé studii se oddělí zdrojové kalibrační osoby; jejich počet je větší z osmi a zaokrouhlených 20 %. Zbytek tvoří fit. Příliš malý vstup může vyčerpat celou studii na kalibraci; tento helper nemá automatickou opravu nedostatku trénovacích příkladů.

Všechny zdrojové fit řádky se spojí do jedné logistické pipeline s mediánovým doplněním chybějících příznaků, standardizací, C=1 a vyvážením tříd. Kalibrační osoby se nepoužijí pro učení tohoto modelu. Na predikcích pro tyto osoby se fituje jediný zdrojový Plattův převod; celková váha každé studie je stejná. To neznamená stejné vážení osob nebo studií v samotném sdruženém fitu.

Pro cílovou studii se berou pouze osoby s výslednými příklady. Deterministické pořadí podle studie, role `target_calibration` a ID vyhradí prvních šestnáct osob pro kalibraci, všechny zbývající pro hodnocení. Žádné náhodné dělení oken stejného člověka mezi role se neprovádí.

Při méně než šestnácti osobách výsledek skončí jako nehodnotitelný. Přesně šestnáct osob již dovolí cílový fit, ale nezbude nikdo k hodnocení; výsledek pak používá obecný důvod `evaluation_has_one_label_class`, ačkoli hodnoticí množina je prázdná. S nejméně jedním hodnoticím příkladem musejí být zastoupeny obě třídy, jinak jsou metriky `None` a průchod je nepravdivý.

Cílová úprava používá pouze labely šestnácti kalibračních osob, stejnou celkovou váhu každé osoby a ridge penalizaci 20 směrem k původnímu interceptu 0 a sklonu 1. Předpovědi se spočtou pro celou cílovou matici, ale hodnoticí labely parametry neučí. Výsledek uchovává seznamy obou rolí, průnik, počty oken a pozitivních labelů, parametry zaokrouhlené na dvanáct míst a jednotlivé podmínky.

## Podmínky úspěchu

| Podmínka cílové studie | Přesný význam |
|---|---|
| Podpora osob | Nejméně osm hodnoticích osob mimo šestnáct kalibračních. |
| Pozitivní výsledky | Nejméně dvacet pozitivních hodnoticích příkladů. |
| Obě třídy | Bez nich nevzniká hodnotitelný panel metrik. |
| Průměrná kalibrace | Absolutní bias nejvýše 1 procentní bod a ECE nejvýše 1,5 procentního bodu. |
| Riziková pásma | Alespoň jedno podporované pásmo; všechna podporovaná musejí splnit absolutní chybu i podhodnocení nejvýše 3 procentní body. Podpora pásma je nejméně 200 oken a 20 pozitivních příkladů. |
| Celek | Nejméně dvě úspěšné kohorty; při zdejší pevné dvojici tedy obě. |

Na rozdíl od jiné větve M3 zde není samostatná podmínka 500 hodnoticích oken celé studie ani bootstrapový důkaz lepší diskriminace proti pravidlu. Brierovo skóre a diskriminační metriky jsou výstupy společného panelu, ale Brier proti základní četnosti není zvláštní podmínkou této brány. Nedostatek podporovaných pásem nelze přeměnit na úspěch pouhým úspěšným výpočtem AUPRC.

## Klinické posouzení nocí PSO3

Samostatná kontrola čte `SensorHypoReview.txt` a `Session.txt`. Za kladné posouzení bere text verdiktu začínající po oříznutí a převodu na malá písmena na `true positive`. Dvojice osoby a relace se deduplikují. Relace se mapují na začátek a konec; opakovaný klíč v tabulce relací přepíše předchozí interval.

U každého pozitivně označeného modelového příkladu se zkoumá, zda jeho interval od dávky do dalších 240 minut protíná alespoň jednu takto posouzenou noc stejné osoby. Dotyk hranic se počítá jako průnik. Nehledá se přesná shoda okamžiku nízké CGM ani přiřazení jedna dávka k jedné noci. Negativní příklady se tímto čítačem nehodnotí.

Výstup odlišuje všechny unikátní kladně posouzené noci, noci s nalezeným intervalem a pozitivní modelová okna s průnikem. Výslovná role je `cross_check_only_not_a_label`: toto srovnání nenahrazuje CGM label a samo neprokazuje klinickou přesnost ani nezávislost potvrzovacího souboru.

## Zápisy a omezení opakování

Za ochranou historické verze následuje evidence otevření. Primární větev odmítne existující ledger, poté jej zapíše atomickým helperem. Kombinace kontroly existence a pozdějšího zápisu není výhradní vytvoření souboru jako `O_EXCL`; souběžný primární běh tím není spolehlivě vyloučen. Datum otevření je pevná konstanta programu.

Opakování vyžaduje přesně shodné bajty ledgeru. Pokud existují normalizované NPZ i jeho souhrnný JSON, načtou se. Loader sice používá `allow_pickle=False`, ale nepřepočítává ani neporovnává uložené logické a souborové otisky. Pokud kterýkoli z dvojice chybí, větev znovu čte syrové CGM a bolusové tabulky a normalizuje je. Posouzení nocí PSO3 se z archivu čte znovu i při dostupné cache. Režim `reproduce` tedy není záruka práce výhradně s původní ověřenou normalizovanou kopií.

NPZ, souhrny, ledger a oba výsledkové soubory se ukládají jednotlivě. Celý běh netvoří jednu transakci; chyba může zanechat jen část artefaktů. Neprovádí se nové automatické otevření starých holdoutů ani produkční zápis vah. JSON výsledek zaznamenává zdrojové počty, vývojovou provenienci a omezení; Markdown zobrazuje tabulku a pevné metodické věty. Například jeho obecná věta o přesně šestnácti kalibračních osobách nenahrazuje kontrolu nehodnotitelné větve s menším počtem.

## Co bylo při dokumentování ověřeno

Prošlo 43 kontrol původních funkcí nad nově vytvořenými syntetickými ZIP a poli. Zahrnují skutečný builder v2, filtry a prázdné vstupy, NPZ, malý skutečný zdrojový model s kalibrací, cílový ridge fit, oddělení hodnoticích labelů, hraniční počty osob, klinický průnik a renderer. Původní `main` byl spuštěn pouze po současné odmítnutí historického labelu, s výslovnými náhradními výsledky hashování; skutečné archivy se nečetly. Celá větev za ochranou byla přečtena, nikoli spuštěna. Toto ověření nepředstavuje nový potvrzovací kohortní běh.

Samostatný [protokol PSO1, MiniDose, CTR3 a CTR](model-c-nove-potvrzeni.md) má vlastní adaptéry, důslednější ověřování cache při opakování a oddělené absolutní a popisné hodnocení. Pravidla jednotlivých skriptů nejsou zaměnitelná.
