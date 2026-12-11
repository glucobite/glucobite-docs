# Grafy a denní karty uvnitř reportu

[Sestavení reportu](report-skladani.md) · [Serverové grafy a SVG](report-grafy.md) · [Reference JavaScriptu](../reference/backend/report-grafy-javascript.md) · [Ovládání a tisk](report-vykresleni-a-ovladani.md)

Hotový report obsahuje vlastní JavaScript, který předává připravené řady knihovně Chart.js, vytváří denní karty a reaguje na některá tlačítka. Tento kód nepočítá původní TIR, dávky, ISF ani korelace z databáze. Rozhoduje však o tom, které již připravené hodnoty budou v grafu vidět, jaké dostanou popisky a co se ukáže při nedostatku dat.

Společný grafový blok má **21 okamžitě volaných inicializátorů a 92 vlastních callbacků**, celkem 113 funkcí. Všechny mají jednotlivou významovou kartu. Další samostatnou jednotkou je inline přepínač dalších stacking příhod. Již popsané ovládání lékařského souhrnu a hodinové mapy zůstává v [původní referenci ovládání](../reference/backend/report-ovladani.md); nepřičítá se znovu.

## Kdy se grafový kód dostane ke slovu

Server vloží datové řady do společného skriptu a před něj odkazy na grafové knihovny. Anotační plugin se registruje, pokud existuje `window.ChartAnnotation`. Inicializátory se potom vykonají postupně ve stejném skriptu. Nemají společný vlastní záchyt výjimek; chyba typu nebo knihovny může zabránit pokračování dalších příkazů. To není totéž jako platný návrat kvůli nedostatku bodů.

Běžná větev vloží grafový skript; vnitřní `for_pdf=True` jej nahradí prázdným řetězcem. Serverové SVG obrázky, HTML tabulky a samostatné ovládací skripty mají jiné umístění. Otevřený dokument proto nemusí být celý závislý na Chart.js, ale například dynamická denní mřížka se bez společného inicializátoru sama nenaplní.

Pro většinu grafů platí dvě nezávislé podmínky: potřebná data a existující cílový canvas. AGP, denní TIR a denní TDD mají kontrolu dat, ale vlastní kontrolu nepřítomnosti canvasu nemají. Vnější Pythonová šablona má navíc své podmínky vložení sekce; minimum v JavaScriptu samo není kompletní pravidlo dostupnosti analýzy.

## Přehled všech inicializátorů

| Graf nebo blok | Minimální vstup v JavaScriptu | Co vlastní kreslicí vrstva |
|---|---|---|
| AGP | Neprázdné percentily | Dvě percentilová pásma, medián a značky p5 pod 3,9; osa 2–16 mmol/L |
| Denní TIR | Neprázdné denní pole | Sloupce 0–100 %, osobní/standardní barevná větev z Pythonu |
| Denní TDD | Neprázdné denní pole | Sloupce připravených dávek v U |
| Stres × TIR | Alespoň 5 párů | Scatter, obě osy 0–100; kompatibilní y z `tir`, jinak starého `cgm` |
| Denní skóre zátěže | Neprázdné denní pole | Hodnocený sloupec nebo zvláštní nehodnocený sloupec, tooltip kvality |
| Spánek × ranní glykémie | Alespoň 3 páry | Scatter, pevné osy 3–12 h a 3–12 mmol/L |
| Čas bolusu | Pravdivý objekt košů | Šest pevně seřazených košů počtů, neutrální barva |
| Body Battery v čase | Alespoň 3 body | Čára 0–100 a čára nízkého BB |
| Oura HRV a teplota | Alespoň 5 dní | Dvě osy: ms a odchylka °C |
| Ranní Strain | Alespoň 5 dní | Neutrální sloupce 0–100 a vlastní čára prahu |
| Krevní tlak | Alespoň 3 měření | Systola/diastola v mmHg a případné dospělé cílové čáry |
| Laboratorní HbA1c | Alespoň 2 měření | Čára procent a případná cílová anotace |
| Hmotnost | Alespoň 2 měření | Čára kilogramů |
| BMI | Alespoň 2 měření | Hotové BMI a případná dospělá anotace |
| Kroky × glykémie | Alespoň 3 páry | Scatter, glykémie pevně 3–12 mmol/L |
| Měsíční trendy | Alespoň 2 měsíce s `has_data` | Až tři grafy TIR/GMI/CV, mezery měsíců zůstanou na ose |
| Denní karty | Neprázdné denní profily a kontejner | Vytvoření každé karty, CGM, dávkových čar a případného IOB |
| Průměrný IOB × CGM | Alespoň 3 hodinové body | IOB sloupce, volitelná CGM čára a druhá osa |
| ISF po blocích dne | Neprázdné bloky | Hotový odhad, jistota, rozsah a počet v tooltipu |
| Poslední jídlo | Neprázdné denní pole | Hodina posledního jídla, případný osobní cíl, osa 10–24 h |
| Mapa jídel | Alespoň 3 jídla | AUC/vrchol, tvar skupiny, poloměr podle bolusu a tooltip |

Pevná `min/max` osa může omezit viditelnou část grafu. Hodnota mimo tento rozsah se tím nepřepočítá ani nezmizí z připraveného datového pole. Naproti tomu `suggestedMin/suggestedMax` u tlaku či HbA1c jsou pouze návrhem automatického rozsahu. Tyto dva typy nastavení se nemají číst jako stejný ořez nebo klinický interval.

## Zobrazení neznámého údaje

Denní skóre používá `score == null`, takže nerozlišuje `null` a nepřítomnou hodnotu. Pro nehodnocený den předá grafu dvojici `[0,100]` a zvláštní barvu; tooltip výslovně řekne **Bez hodnocení**. Dvojice tedy není přiřazené skóre 100. Známá nula naopak zůstane hodnocenou nulou.

Měsíční grafy ponechávají celé pole měsíců jako popisky. Callback podle `has_data` vloží známé číslo nebo `null`; u čar je `spanGaps:false`. Filtr měsíců s daty se používá k rozhodnutí, zda grafy vůbec vytvořit, nikoli k odstranění prázdných měsíců z časové osy. Slabé pokrytí může změnit barvu a tooltip, aniž samo skryje číslo.

Průměrný IOB graf přidá CGM řadu, jestliže existuje alespoň jeden záznam s `avg_cgm != null`. Známá nula projde jako známá hodnota. Další neznámé body se tím nedopočítají. Každý takový predikát má v referenci vlastní kartu.

## Denní karta je také vlastní obsah

Pro každý den se vytvoří nový DOM prvek a vloží se do denní mřížky. Obsahuje den a datum, TIR, průměrnou glykémii, počet měření vůči očekávanému počtu, informaci o hypo a počet zaznamenaných dávek. Následuje případná časová souvislost bolusu s hypoglykémií, výslovně označená jako souvislost, ne příčina.

Karta vznikne před kontrolou CGM bodů. Může proto zůstat viditelná i bez založeného grafu. Zdroj předpokládá pole `dose_points` a `cgm_points`; není obecným validátorem libovolných dat. Textový obsah se vkládá přes `innerHTML` podle vnitřního kontraktu, bez vlastního univerzálního sanitizeru.

Denní CGM graf má osu minut 0–1440 a glykémie 2–14 mmol/L. Callback nahradí rysky glykémie osobními mezemi, ale nezmění tím pevný rozsah osy. Inzulinová dávka dostane svislou čáru; její číselný popisek se zapne od 4 U, zatímco samotná čára existuje i u menší dávky. IOB řada se přidá od tří bodů a horní mez dostane maximum IOB plus 0,5 U. Zobrazení není nové podání dávky ani výpočet IOB modelu.

## Mapa jídel a význam velikosti bodu

Mapa rozdělí vstup podle přesné `icr_quality`: `good`, `moderate`, `poor` a větev bez pravdivé klasifikace. Názvy skupin v legendě vyjadřují pásma AUC. Tři známé skupiny mají stejnou barvu a rozlišený tvar, takže staré interní názvy nejsou zdravotní známkou.

Souřadnice jsou `auc_value` a `peak_value || 0`. Chybějící nebo jinak nepravdivý vrchol se tím pro kreslení změní na nulu; nevzniklo nové měření nulové glykémie. Pro pravdivý bolus je poloměr `min(15, max(5, 2 × bolus_u))`, pro nepravdivý bolus 8. Velikost bodu není doporučená dávka.

Tooltip znovu vybere příslušnou skupinu a podle indexu dohledá původní jídlo. Vrátí jméno, AUC, vrchol a pravdivý bolus; neznámý bod má náhradně jen souřadnice. Řádek s `effective_icr` se v tomto tooltipu stále doslovně jmenuje ICR, zatímco související tabulky rozlišují MIDI na porci. Samotný popisek tooltipu proto nedokládá jednotku g/U. Neznámá pravdivá klasifikace nemá vlastní náhradní skupinu a do známých řad nevstoupí.

## Drobné popisky mohou měnit dojem

Popisek kroků od 1000 používá celé tisíce: 1500 může zobrazit jako 2k. Jde o zaokrouhlení osy, nikoli změnu uloženého počtu. Tooltip kroků používá `toLocaleString()` bez explicitního jazyka, tedy prostředí prohlížeče. Ostatní callbacky často připojují pouze `%`, `U`, `:00` nebo jedno desetinné místo; nelze jim automaticky připsat celý jazykový kontrakt Pythonového reportu.

Body Battery inicializátor kreslí jednu časovou řadu a nízkou vodorovnou mez. V této vlastní konfiguraci nejsou doplněné bodové značky jednotlivých hypo příhod. Okolní text zprávy je zmiňuje, ale ze samotné konfigurace je nelze slíbit. Ani načtený graf neprokazuje klinickou vhodnost proprietární metriky.

## Rozbalení dalších stacking příhod

Inline tlačítko pracuje s již vloženým `stacking-extra`. Při inline `display:none` jej změní na `table-row-group` a tlačítko přejmenuje na **▲ Skrýt**. V jakémkoli jiném stavu jej skryje a vrátí text s počtem dalších příhod. Prázdný inline display tedy vede do skrývací větve.

Neprobíhá nový dotaz ani načtení chybějících záznamů. Tlačítko může rozbalit pouze položky předané do stránky; dřívější ořez producentem neodstraní. Chybějící cílový prvek nemá vlastní ochranu a původní handler nad syntetickým chybějícím prvkem vyvolal `TypeError`.

## Ověření a návaznost

Všech 113 grafových funkcí bylo individuálně přečteno a přiřazeno stabilnímu názvu podle cíle a účelu callbacku. Syntaxi parser četl z doslovného JavaScriptu s výslovně neprůhlednými náhradami Pythonových vložení; těchto 57 vložení se tím nevydává za skutečně spočtené hodnoty. Význam barev a podmínek se ověřoval také proti původním Pythonovým výrazům.

Čtyři nové izolované případy vykonaly přesný inline stacking handler se syntetickým počtem sedmi dalších položek: otevření, zavření, prázdný inline display a chybějící cíl. Použil se minimální DOM nosič v paměti, nikoli prohlížeč nebo skutečné kliknutí. Nový celý běh 113 grafových funkcí, skutečné Chart.js kreslení, CSS, telefon, tisk, síť ani nasazení v této sadě neproběhly. Dřívější reportové prohlížečové kontroly se pouze odkazují a znovu nezapočítávají. [Přesný rozsah důkazů](../vyvoj/overeni-dokumentace.md#overeni-report-grafy-js-20261023).
