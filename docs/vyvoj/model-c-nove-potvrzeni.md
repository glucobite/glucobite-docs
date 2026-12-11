# Model C: potvrzování PSO1, MiniDose, CTR3 a CTR

[Vývoj](README.md) · [PSO3/PSO4](model-c-nocni-pso.md) · [Kalibrace M3-v2](model-c-m3-v2.md) · [Úplná reference](../reference/backend/model-c-nove-potvrzeni.md)

`nightly_model_c_confirm_new_cohorts.py` odděluje dva výzkumné výsledky: formální potvrzení absolutních pravděpodobností po cílové kalibraci a popisnou rozlišovací schopnost bez cílové kalibrace. V [dokumentovaném snímku](../zmeny/vydani.md) hlavní běh obou režimů zastaví ochrana historické verze labelu. Příručka popisuje zachovanou implementaci a její meze; úspěšná samostatná syntetická kontrola není novým otevřením těchto kohort.

## Vstupy a ochrana jejich původu

Pevná specifikace a rodičovská hypotéza určují metodu `target_platt_ridge20_n16`. Skript ověřuje jejich otisky a otisky jedenácti datových souborů čtyř studií. Teprve za těmito třinácti kontrolami následuje současné odmítnutí historického labelu. Data se tak před ochranou čtou jako bajty pro hashování, ale neprocházejí normalizací a nevytváří se nový ledger nebo výsledkový soubor. Chyba chybějícího vstupu či odlišného SHA může nastat dříve než chyba labelu.

Konfigurace tabulek je součástí kódu. `_source` sestavuje cestu, přenositelný relativní název, očekávaný SHA a názvy sloupců. Není to obecný validátor konfigurace; předané doplňkové položky mohou technicky přepsat i základní klíče. Pevný otisk specifikace se nepromítá do automatického porovnání všech jejích parametrů s konstantami programu.

| Studie | CGM | Fyzicky dodaný bolus | Čas a doplňkový zdroj |
|---|---|---|---|
| PSO1 | `CGM.txt`: `DeidentID`, `DataDtTm`, `CGM` | `Pump.txt`: stejné ID a čas, `BolusDeliv` | Absolutní čas; `SensorHypoReview.txt` jen pro počty posouzení. |
| MiniDose | `IDataCGM.txt`: `PtID`, `DeviceDtDaysFromEnroll`, `DeviceTm`, `Glucose` | `IDataPump.txt`: stejné ID a časové sloupce, `BolusVolDeliv` | Relativní den a čas; `IDeviceGlookoHypoMap.txt` jen pro počty událostí. |
| CTR3 | `MonitorCGM.txt`: `DeidentID`, `LocalDtTm`, `CGM` | `MonitorMealBolus.txt` a `MonitorCorrectionBolus.txt`: `DeidentID`, `LocalDeliveredDtTm`, `DeliveredValue` | Spojení dokončených jídelních a korekčních dávek podle osoby a přesného času. |
| CTR | `DexCom.txt`: `DeidentID`, `DisplayDtTm`, `Value` | `OmnipodBolus.txt`: `DeidentID`, `BolusDtTm`, `AmountDelivered` | CGM je vybíráno podle číselné hodnoty a rozsahu; není zde další filtr typu události. |

Všechny tabulky jsou Latin-1 se svislítkovým oddělovačem. Hodnoty CGM jsou mg/dl, dávky jsou jednotky inzulinu. Bazální nebo souhrnné inzulinové proudy do zdejší konfigurace nepatří. Dřívější PSO3/PSO4 a další již použité externí studie nejsou novým potvrzovacím vstupem této čtveřice.

## Čas a slučování událostí

Absolutní čas přijímá osm explicitních formátů: rok–měsíc–den s hodinami a minutami, případně sekundami; americké měsíc/den/čtyřmístný rok ve 24hodinové i 12hodinové podobě, s minutami nebo sekundami; a měsíc/den/dvoumístný rok se sekundami ve 24hodinové i 12hodinové podobě. Potom zkouší převod NumPy. Prázdný text explicitně odmítá, ale řetězec `NaT` následný převod neodmítne. Nepřevádí všechny studie do jednoho časového pásma.

Čas dne pro MiniDose může být číslo od nuly včetně do jedné bez jedné, které představuje podíl 24 hodin, nebo 24hodinový/12hodinový čas s minutami a případně sekundami. Hodnota 0,5 tedy znamená poledne; číslo 1 není přijato jako další půlnoc. Relativní den se převádí přes `int(float(...))`, takže desetinná část se odřízne směrem k nule. K výsledku se přičte pomocný počátek 1. ledna 2000. Tento počátek slouží k časovým rozdílům v rámci osoby; nedokládá skutečné kalendářní datum ani spojení událostí různých osob.

Normalizátor přijímá konečné CGM od 9 do 720 mg/dl včetně a neprázdná ID. Neplatný rozsah se v této větvi započítává do `malformed_rows.cgm`, stejně jako vybrané chyby parsování. Prázdné, nekladné a nekonečné dávky mají zvláštní počítadlo; neplatný čas neprázdné dávky patří mezi syntaktické chyby. Zachycují se i `OverflowError`.

Všechny přijaté dávky se deduplikují podle přesné dvojice osoba a čas **maximem množství**. Dávky 2 U a 3 U se stejnou dvojicí tedy vytvoří 3 U, nikoli 5 U. Pravidlo se provádí pro všechny čtyři studie; není podmíněno pouze konfigurační položkou `dose_union` u CTR3. Zaznamenává se počet kladných řádků před sloučením i počet výsledných fyzických dávek. Jde o předpoklad této konkrétní normalizace, ne o univerzální pravidlo pro libovolné dvě současně dodané dávky.

Osoby s CGM i inzulinem pokračují do [builderu v2](../medicina/model-c-riziko.md). Výsledná pole mají stejný význam jako u PSO3/PSO4, ale textové ID má kapacitu 96 znaků. Souhrn rozlišuje kandidátní, čisté a nezávislé příklady. Prázdná matice má tvar 0 × 51 a prázdná četnost je konvenčně nula.

## Klinické tabulky jsou pouze početní srovnání

PSO1 kontrola vrací počet všech řádků posouzení, řádků s verdiktem začínajícím `true positive` a unikátních dvojic osoby a relace mezi nimi. Neprovádí časový průnik s modelovým oknem, který obsahoval jiný skript PSO3.

MiniDose kontrola vrací počty řádků, unikátních dvojic `PtID`/`HypoEventID` a osob. Při deduplikaci dvojic neořezává mezery; při počtu osob je ořezává. Dvojice s `PtID=" 2 "` a `PtID="2"` tak mohou znamenat dvě unikátní události, ale jednu osobu. Prázdná dvojice se může započíst mezi události. Tyto souhrny nejsou validací jednotlivých CGM labelů ani odhadem senzitivity.

## Zdrojový model a absolutní potvrzení

Z ověřených vývojových cache DCLP3, DCLP5, Flair a Loop se vytvoří stejný zdrojový postup jako u [PSO3/PSO4](model-c-nocni-pso.md#zdrojový-model-a-cílové-osoby): oddělení zdrojových fit a kalibračních osob, sdružená logistická pipeline a Plattův převod s rovnou celkovou vahou studií. Hlavní běh navíc ověří přesnou množinu těchto čtyř názvů bez ohledu na velikost písmen. Pomocný `_source_surface` sám tuto množinu nevynucuje.

Pro cílovou studii se deterministicky vyhradí šestnáct kalibračních osob, zbytek je hodnoticí. Nejprve se kontroluje podpora: alespoň osm hodnoticích osob a dvacet pozitivních oken. Při jejím nedostatku se vrátí `insufficient_support` s `metrics=None` a `target_parameters=None` ještě před predikcí a cílovým učením. Tato větev není metrický neúspěch `fail`, ale ani úspěch `pass`.

Teprve dostatečná podpora spustí cílový ridge-Platt fit na kalibračních osobách, se stejnou celkovou vahou osoby a penalizací 20. Hodnoticí labely parametry neučí. Metriky hodnoticích osob používají tři [kalibrační kontroly M3-v2](model-c-m3-v2.md#jak-vznikne-vítěz): bias, ECE a podporovaná riziková pásma. Není zde samostatné minimum 500 oken, bootstrapová podmínka zlepšení ani Brier proti základní četnosti.

Tato absolutní větev neověřuje, že hodnoticí množina obsahuje obě třídy. Dostatečný počet výhradně pozitivních oken projde podporou a zavolá metriky; v ověřené knihovní konfiguraci vzniklo AUROC NaN a výsledek stále použil důvod `frozen_absolute_gate_evaluated`. Takové AUROC nemá hodnotitelný význam. Není správné z tohoto stavu odvozovat podporu rozlišovací schopnosti.

Celková formální brána vyžaduje dvě úspěšné kohorty ze čtyř. `insufficient_support` se eviduje odděleně, do počtu úspěchů nevstupuje. Výsledné `GO_MODEL_C_M3_V2` nebo `NO_GO_MODEL_C_M3_V2` jsou výzkumné verdikty; `serving_approved=false` a `m4_started=false` zůstávají v obou případech.

## Rozlišovací schopnost bez cílového učení

Panel `zero_shot_discrimination` používá jen zdrojový model a zdrojový Plattův převod. Zahrnuje všechny cílové příklady, včetně osob vyhrazených v absolutní větvi pro kalibraci. Zde se cílové labely vůbec neučí. Obě větve proto nemají totožnou hodnoticí množinu a jejich metriky se nemají mechanicky porovnávat jako dva modely na stejném testu.

Podpůrný výsledek studie vyžaduje současně AUROC alespoň 0,60, poměr AUPRC k četnosti pozitivních oken alespoň 1,50 a správné pořadí nejnižšího a nejvyššího podporovaného pásma. Musejí existovat alespoň dvě podporovaná pásma a nejvyšší musí mít přísně vyšší pozorovanou četnost než nejnižší. Nekontroluje se monotónnost všech mezilehlých pásem ani osobní relativní skóre proti vlastní historii.

Celkový popisný závěr je `ANO_DESKRIPTIVNE`, pokud všechny tři podmínky splní nejméně tři ze čtyř kohort. Pole `formal_gate_effect` zůstává `none`. Ani kladný popisný závěr nepřepíná absolutní verdikt, neotvírá M4 a nedokládá schválené uživatelské varování.

Neprázdná jednotřídní množina se vrací jako nehodnotitelná. U zcela prázdné matice se však nejprve volá `predict_proba`; původní sklearn model vyvolá chybu ještě před vlastní větví pro prázdné labely. Ne každý prázdný ingest tedy doběhne až k přehlednému `insufficient_support` celého reportu.

## Ledger, technická změna a cache

Primární větev za historickou ochranou zapisuje ledger s verzí, pevným datem, SHA specifikace, SHA skriptu, seznamem kohort a stavem otevření. Existenci kontroluje před zápisem; nejde o výhradní vytvoření se souběžnou zárukou. Ledger není databázová transakce a jeho pevné datum není časem skutečného spuštění.

Reprodukce kontroluje vyjmenované invarianty JSON; jiné položky navíc toleruje. Změněný SHA skriptu vyžaduje samostatný technický dodatek se shodným původním i současným SHA a přesnými boolean hodnotami `method_or_gate_changed=false` a `outcome_metrics_seen_before_patch=false`. Číselná nula nenahrazuje `False`. Jde o kontrolu deklarace dodatku, nikoli automatické posouzení významu změny kódu nebo důkaz, co autor před opravou viděl.

Primární normalizace ukládá NPZ a souhrn s logickým i souborovým hashem. Reprodukce vyžaduje oba soubory a po načtení porovnává oba otisky. Při chybějící cache nebo neshodě skončí; nemá automatický návrat k opětovnému normalizování syrových tabulek. Otisky jsou ovšem uloženy v samostatném souhrnu, nikoli chráněny podpisem tohoto souhrnu. Kontrola shody není nezávislou zárukou proti společné změně NPZ i jeho deklarace.

Vstupní tabulky se při reprodukci stále hashují před historickou ochranou. Klinická početní kontrola se za ochranou provádí pouze při primárním ingestu, při reprodukci se použije uložený souhrn. Zdrojový model se znovu učí z vývojových vstupů.

## Report a rozsah ověření

JSON odděluje absolutní stav, počet průchodů, nedostatečnou podporu, popisné kritérium a zdrojovou provenienci. Markdown zobrazuje ingest, absolutní kalibraci, diskriminaci a doporučení. Má však pevnou větu, že plný popisný závěr zůstává „NE“, i když předaný report uvádí `ANO_DESKRIPTIVNE` a čtyři podpůrné výsledky. Nadpis se řídí reportem, tato věta ne. Automatický text proto potřebuje porovnání se strukturovanými výsledky.

Specifikace požaduje dva bajtově totožné běhy. Jeden zdejší `main` provádí jeden fit a jedno hodnocení; sám druhý běh nespouští ani neporovnává reporty mezi dvěma spuštěními. Doklad této podmínky musí pocházet ze samostatně doloženého opakování, nikoli z existence režimu `reproduce`. Zápis JSON a Markdown je jednotlivě atomický, souborová sada netvoří jednu transakci.

Při dokumentování prošlo 58 kontrol. Použily vymyšlené tabulky, skutečný builder, malý logistický model a kalibrátory, původní metriky a renderer. Samostatně se provedly původní bloky kontroly ledgeru, technického dodatku a cache nad novými dokumentačními soubory. Hlavní vstupní bod se ověřoval jen po odmítnutí současného labelu s výslovně náhradními výsledky hashování. Žádná původní kohorta, soukromý export nebo historická cache se neotevřela a nový potvrzovací verdikt nevznikl.

Samostatný [protokol CLVer](model-c-clver.md) zachovává obdobnou cílovou kalibraci, ale má vlastní filtry kvality a preflight. Jeden jeho úspěch při pevné nule předchozích úspěchů nestačí na celkovou bránu dvou kohort.
