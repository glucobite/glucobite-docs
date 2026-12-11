# Model A: vzorky, baseline a výzkumné brány

[Model A](model-a.md) · [Kalibrace M3](model-a-kalibrace.md) · [Průběžná M4](model-a-hodnoceni.md) · [Datové adaptéry](../vyvoj/model-a-data.md)

ID: `CALC-MODEL-A-BACKTEST`. Vlastník: výzkum modelů. Platnost: [snímek V1](../zmeny/vydani.md). Implementace: `cgm_backtest.py` a `public_backtest.py`. Jde o offline výzkumné nástroje, jejichž výsledky neovládají dávkování ani samy neschvalují zobrazení predikce.

## Od měření k párovému vzorku

Každý vzorek obsahuje okamžik rozhodnutí, kotvu, historii posledních 30 minut, cíl za 30 minut a skutečné měření vybrané [CGM kontraktem](model-a.md). Historie musí patřit stejné session, být časově nejvýše u kotvy a být dostupná při rozhodnutí. Chybějící historie se neinterpoluje. Bez platné kotvy nebo labelu vzorek vůbec nevznikne; může však vzniknout bez všech lagů nutných pro složitější model.

Identita vzorku závisí na verzi kontraktu/backtestu, čase rozhodnutí, session a identitách kotvy, labelu i historie. Výsledný hash má 24 hex znaků. Kontrola také odmítne kolizi identit. Otisk identit sám není otiskem všech naměřených hodnot; proto se uchovává i původ dat a jejich obsahový otisk.

Sedm lagů je v čase 0, 5, 10, 15, 20, 25 a 30 minut zpět, tolerance ±2:30. Při shodné vzdálenosti vyhraje pozdější bod. Nultý lag je kotva. Sklon je OLS z alespoň tří bodů, rozpětí alespoň 10 minut a sousedních mezer nejvýše 10 minut. Má jednotku mmol/l/min; rapid začíná včetně absolutní hodnoty 0,10.

## Osobní dělení bez hodnocení odloženého konce

Osobní větev vymezí posledních 20 % **časového rozpětí** rozhodnutí. Všechny session zasahující tento blok zařadí celé do holdoutu. Uzávěr rozšiřuje zpět, dokud zahrne i session překrývající nejstarší příznakovou hranici holdoutu. Z předchozího vývoje navíc odstraní vzorky, jejichž label leží blíže než 60 minut před touto hranicí.

Z vývojové části vytváří až čtyři postupné validační bloky celých session, přibližně vyvážené počtem vzorků. První validační session musí začít nejdříve 30 dní od počátku vývoje. Každý trénink má skutečné časové rozpětí alespoň 30 dní a končí před validační příznakovou hranicí s dalším 60min embargem. Bez alespoň dvou platných foldů nastane chyba.

Kontroluje se nepřekrytí session a referencí jednotlivých CGM bodů. Holdout IDs nesmějí vstoupit do trénování ani validace v `evaluate_folds`. Manifest obsahuje jeho identity a počty, nikoli jeho label hodnoty nebo výkonnostní metriky. **Vzorky a jejich labely přesto již existují v paměti před dělením.** SEALED zde vyjadřuje vyloučení z fitu/hodnocení touto cestou, nikoli technické zašifrování dat nebo důkaz, že je žádný jiný program nečetl.

## Šest srovnávacích metod

| Metoda | Výpočet a podmínka dostupnosti |
|---|---|
| Persistence | Predikce = hodnota kotvy. Dostupná pro každý platný vzorek. |
| Lineární trend | Kotva + OLS sklon × počet minut od skutečného času kotvy k cíli. Bez sklonu abstinuje. |
| Ridge AR | Sedm lagů standardizovaných trénovacím průměrem a populační SD; lineární regrese s L2 penalizací α=1. Fit potřebuje alespoň 30 úplných vzorků. |
| Kalman | Pevný dvoustavový filtr hodnoty a rychlosti, potom lineární extrapolace k cíli. Potřebuje alespoň tři spojité body a kladné časové kroky. |
| server_m278 | Výzkumně reprodukovaná podmíněná větev staršího serverového hypo upozornění. |
| mobile_m278 | Výzkumně reprodukovaná podmíněná větev staršího mobilního hypo upozornění. |

Ridge nahradí SD <1e−9 hodnotou 1. Na centrovaném cíli řeší `(XᵀX+αI)β=Xᵀ(y−mean_y)`; při singulárním řešení použije `lstsq`. Predikce je `mean_y + standardized_lags·β`. Nemá klinický clamp výsledku.

Kalman začíná stavem `[první CGM, 0]`, kovariancí diag(1;0,01), pozorovací maticí `[1,0]`, měřicím rozptylem 0,09 a procesním koeficientem 0,001. Pro krok d minut je přechod `[[1,d],[0,1]]` a procesní matice `0,001×[[d³/3,d²/2],[d²/2,d]]`. Po standardní inovaci a aktualizaci predikuje `hodnota + rychlost×minuty_do_cíle`. Parametry jsou pevné projektové baseline; nejde o individuálně odhadnutou fyziologii.

Serverová M278 vezme posledních nejvýše pět bodů. Vyžaduje klesající rozdíl mezi nejnovějším a nejstarším, alespoň dva jednotlivé poklesy a známé IOB alespoň 1 U. Predikci za 30 min zaokrouhlí na desetinu a vrátí jen pokud je <3,9. Chybějící IOB považuje za 0 a abstinuje. Příspěvek IOB×ISF do čísla zde není, protože export nemá dobovou historii ISF.

Mobilní M278 vyžaduje nejméně tři body. Rychlost bere z posledních dvou a rozdíl času zkrátí na celé minuty; připouští 1 až 29 minut. Vyžaduje dva poklesy z nejvýše čtyř přechodů, zápornou rychlost a nezaokrouhlenou predikci <3,9. IOB musí být neznámé nebo alespoň 1 U. Tyto dvě podmíněné větve mají odlišnou dostupnost a nejsou kandidáty na globálního vítěze. Jejich názvy neznamenají, že tímto modulem je implementována celá dnešní [alarmová cesta](alarmy.md).

## Metriky a řezy

Používají se pouze konečné vrácené predikce. Každý model se porovnává s persistencí na **stejných identitách vzorků**. Počet predikcí dělený počtem unikátních validačních vzorků je dostupnost modelu, nikoli intervalové pokrytí.

```text
chyba = predikce − pozorování
MAE = průměr(abs(chyba))
RMSE = odmocnina(průměr(chyba²))
bias = průměr(chyba)
zlepšení = 100 × (MAE_persistence_na_týchž_vzorcích − MAE_modelu)
                    / MAE_persistence_na_týchž_vzorcích
```

První tři metriky mají mmol/l. Při nulové chybě persistence není procentní zlepšení definováno. Prázdný řez má metriky `None`. Před zpracováním musí persistence pokrývat přesně všechny validační identity, jinak nastane chyba.

Řezy jsou podle pozorovaného cíle (<3,9; včetně 3,9–10; >10), sklonu (rychlý pokles, mírný/stabilní, rychlý růst, neznámý), rodiny zdroje, lokálních šestihodinových bloků a foldu. Počty jsou bodové; delší/hustší záznam přispívá více řádky. Nejde o časově vážené TIR.

Bootstrap losuje s vracením celé bloky session + lokální den, s počtem losovaných bloků rovným původnímu počtu. V každém opakování ponechá všechny řádky z vybraných bloků. MAE a relativní zlepšení se shrnou lineárně interpolovanými percentily 2,5/97,5 %. Výchozí osobní souhrn používá 2 000 replikací. I jediný blok může vrátit degenerovaný interval stejné dolní a horní hodnoty; to není doložení dostatečné podpory. Seed zahrnuje otisk manifestu, metodu, řez a počet replikací.

Pomocný ukazatel `clarke_error_grid_pct` převádí obě CGM hodnoty koeficientem 18 na mg/dl a klasifikuje v pořadí A, E, C, D, jinak B. Přesné geometrické podmínky jsou v [referenci backtestu](../reference/backend/model-a-vyzkum.md). Jde o vlastní implementaci metriky na predikci budoucí CGM; procento v zóně A samo neprokazuje klinickou bezpečnost doporučené dávky.

Původním účelem gridu bylo hodnocení systémů samostatného měření glukózy vůči referenčnímu měření. [Clarke et al., 1987](https://diabetesjournals.org/care/article/10/5/622/852/Evaluating-Clinical-Accuracy-of-Systems-for-Self).

## Osobní M1 a připravenost M2

M1 mezi trendem, ridge a Kalmanem připustí jen metody s dostupností alespoň 80 % a neprázdnou MAE/intervalem zlepšení. Vybere nejmenší MAE. GO do vývoje M2 vyžaduje dolní mez intervalu zlepšení >0 a zlepšení alespoň ve `max(2, ceil(0,75×počet_foldů_s_metrikou))` foldech. Jinak STOP. Je to rozhodnutí o dalším výzkumu.

Nízká glykémie má před M2 zmrazenou mez nezhoršení. Při alespoň 20 nízkých session-day blocích a známém intervalu MAE je to polovina šířky intervalu ořezaná na 0,30–0,60 mmol/l a zaokrouhlená na dvě místa. Při 10–19 blocích a známém intervalu je mez 0,60. Pod 10 nebo bez intervalu je brána zablokovaná. Text chybového důvodu v programu zmiňuje 20, ale skutečná větev 10–19 výslovně existuje.

Připravenost M2 navíc potřebuje stabilní přínos M1, alespoň 20 rapid bloků, zmrazenou nízkou bránu a zastoupení každé rodiny zdroje s alespoň 30 vzorky v celém souboru alespoň 30 vzorky ve validaci. Odložený holdout se nesmí použít k opravě nedostatku validačních dat.

## Populační větev

Populační dělení potřebuje alespoň šest osob s neprázdnými vzorky. Pořadí osob určuje hash verze, společného otisku datasetů a identity osoby. Posledních `max(1, ceil(n×0,20))` osob je holdout; musí zbýt alespoň čtyři pro vývoj. Vývojové osoby se rozdělí střídáním do nejvýše pěti validačních skupin. Jedna osoba, její session ani její CGM reference nesmějí být současně v tréninku a validaci téhož foldu.

Parametr `requested_folds` helper sám nekontroluje na kladnost. Hodnota 0 může vytvořit manifest bez foldů; běžná pipeline používá pevnou hodnotu 5. Parametry podílu holdoutu také nejsou obecné validované uživatelské API.

| Pevný parametr LightGBM | Hodnota |
|---|---|
| Bodová účelová funkce | regression_l1 |
| Stromy / learning rate | 240 / 0,03 |
| Listy / maximální hloubka | 15 / 5 |
| Minimum vzorků v listu | 50 |
| Subsample / podíl sloupců | 1 / 0,85 |
| L2 regularizace | 1 |
| Random seed / počet vláken | 20260717 / 1 |
| Deterministic / force_col_wise | True / True |
| Verbosity | −1 |

Tři varianty jsou CGM-only, CGM-only kontrola na řádcích s rekonstruovatelným IOB a CGM+IOB na těchže řádcích. Poslední má 19 místo 18 příznaků. Chybějící IOB není automatická nula. Každý fit potřebuje alespoň 100 použitelných vzorků; nedostatek vrací `None` a daná větev nepředpovídá. Obecný `_predict_lightgbm` vynechá nekonečné výstupy, ale délku vráceného modelového pole porovnává se vzorky pomocí `zip` bez samostatné kontroly shody.

Populační párový bootstrap používá osoba + session + lokální den osoby. Srovnává průnik identit dvou kandidátů. Primární GO_PUBLIC_METHOD vyžaduje alespoň 20 rapid bloků, dolní 95% mez přínosu proti persistenci alespoň +10 %, horní mez zvýšení nízké MAE proti ridge nejvýše 0,60 mmol/l a současně stabilní vítězství proti každé další baseline: alespoň 20 rapid bloků a dolní mez přínosu >0. IOB ablace má vlastní bránu alespoň 20 rapid bloků a dolní mez přínosu alespoň +10 % proti kontrole na stejných řádcích.

Finální vývojový prior se smí fitovat jen na sjednocení trénovacích a validačních identit bez holdoutu. Serializuje se s otiskem a `serving_approved=False`, `clinical_evidence=False`. Tyto výstupy nejsou novým klinickým hodnocením ani přímou změnou běhu aplikace.

Externí data mají samostatný [výklad MetaboNet a ShanghaiT1DM](../vyvoj/externi-vyzkumna-data.md): odlišuje projektové role, skutečné a deklarované otisky a meze testového oddílu.
