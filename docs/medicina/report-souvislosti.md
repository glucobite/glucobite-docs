# Souvislosti v reportu: dávky, korelace a vzestup po hypoglykémii

[Medicínská příručka](README.md) · [Práce s reportem](../uzivatel/report-a-sdileni.md) · [Technika reportů](../technika/reporty.md) · [Reference funkcí](../reference/backend/report-souvislosti.md)

**Karty CALC-REPORT-STACKING-ZOBRAZENI, CALC-REPORT-KORELACE a CALC-REPORT-REBOUND-POPIS.** Aktivní pravidla dokumentovaného [snímku a vydání](../zmeny/vydani.md). Vlastník: reporty a odborný posuzovatel. Technický přezkum 18. října 2026; klinické převzetí implementace nebylo provedeno.

Report hledá souvislosti v zaznamenaných datech. Pro správné čtení potřebujeme znát nejen výsledek, ale i jeho jmenovatel, chybějící vstupy a podmínku zobrazení. Tato kapitola vysvětluje tři situace: další dávku při zbývajícím účinku inzulinu, statistické souvislosti mezi dvěma veličinami a vzestup glykémie po hypoglykémii.

Výklad zahrnuje původní zobrazovací helpery a samotný výpočet Pearsonovy korelace s intervalem. Výběr dávek, párování klinických událostí a celý datový export mají další podmínky; ověření této kapitoly je nevykonávalo.

## Dávka na dávku: co procento skutečně počítá

### Definice v programu

Stacking zde znamená další rychlou dávku při aktivním inzulinu z předchozích dávek **nad** hranicí předanou datovým exportem. Vysvětlivka uvádí, že jde o desetinu průměrné denní dávky rychlého inzulinu, nejméně 1,5 U:

    hranice_U = max(1,5 U; 0,10 × průměrná_rapid_TDD_U_za_den)

Helper stacking_definice_r16 hranici nepočítá; vypíše již dodané číslo v U a vysvětlí její původ. Číslo v češtině používá desetinnou čárku. Přesné pořadí výběru dávek a dostupnost IOB patří do datového výpočtu. IOB je modelovaný zbývající účinek, nikoli přímé měření inzulinu v krvi.

Citace L2-23 podporuje obecnou potřebu započítávat zbývající inzulin a upozorňuje na riziko podceněné doby účinku v bolusových kalkulátorech. Nevytváří pravidlo GlucoBite 1,5 U, desetinu rapid TDD ani minimum 20 dávek. Jde o odborný rozbor především v kontextu pumpových kalkulátorů, nikoli klinickou validaci tohoto detektoru. [Walsh, Roberts a Heinemann 2014, abstrakt a bibliografické údaje](https://pubmed.ncbi.nlm.nih.gov/24876553/).

### Známé a neznámé dávky jsou oddělené

Datový slovník předává tři počty:

| Pole | Co pro čtenáře znamená |
|---|---|
| doses_with_iob | Počet dávek, u kterých je pro tento výpočet známý aktivní inzulin; jmenovatel procenta |
| total_stacking_events | Kolik z těchto dávek splnilo detekční pravidlo |
| doses_unknown_iob | Počet dávek bez použitelného údaje o aktivním inzulinu |

Věta „6 z 20 dávek se známým aktivním inzulinem, u 3 dávek neznámý“ tedy popisuje 30 % z hodnotitelných 20 dávek. **Nevypovídá o 30 % ze všech 23 dávek.** Podíl už přichází z exportu; zobrazovací helper sám dělení neopakuje.

Při chybějícím doses_with_iob vrací helper jmenovatele prázdný text. Věta pro málo dat výslovně uvede chybějící počet, nedosadí nulu. Chybějící počet neznámých dávek se ve větě pro málo dat vynechá. Samostatný helper běžného jmenovatele však při známém n a chybějícím m použije m = 0. Tyto kontrakty proto nejsou vzájemně zaměnitelné.

### Kdy se objeví procento, informace a upozornění

| Stav dat | Současné zobrazení |
|---|---|
| has_data je pravdivé a známých dávek je alespoň 20 | Procento se zobrazí neutrálně, včetně jmenovatele |
| has_data je pravdivé a známých dávek je méně než 20 nebo počet chybí | Místo procenta text „málo dat“, požadavek alespoň 20 a dostupný počet neznámých |
| has_data není pravdivé a neznámých dávek je více než 0 | Sekce zůstane jako informace o chybějících datech; bez procenta a běžné tabulky |
| Není běžný výsledek ani kladný počet neznámých dávek | Tato náhradní větev sekci nevytvoří |

Samostatný insight a pravidlo vyžadují současně has_data, alespoň 20 známých dávek a podíl **větší než 20 %**. Přesně 20 % upozornění nespustí. Minimum počtu i hranice podílu jsou vlastní pravidla aplikace. Procento v kartě nemá červené či zelené hodnocení.

Jiný insight o opakované hypoglykémii při vysokém aktivním inzulinu a další dávce má vlastní podmínku počtu událostí. Není správné vztáhnout minimum 20 známých dávek automaticky na každý odstavec, který zmiňuje inzulin nebo hypoglykémii.

Kontrola stacking_jen_nezname_d33 přímo netestuje, že počet známých dávek je nula: spoléhá na soulad has_data a počtů z exportu. Neúplný nebo vnitřně rozporný slovník tedy není ověřená klinická statistika.

## Korelace: velikost, směr a nejistota

### Co jsou r a n

Pearsonovo r je bezrozměrné číslo popisující lineární souvislost dvou číselných řad. Kladné znaménko znamená, že vyšší hodnoty jedné veličiny v daných párech souvisejí s vyššími hodnotami druhé. Záporné znaménko označuje opačný směr. Samotné r neurčuje příčinu ani změnu léčby.

n je počet použitých párů. Dny, noci nebo týdny určuje datová cesta, která páry sestavila; **nejde automaticky o počet jednotlivých CGM měření**. Shodu dne, časový posun a kvalitu vstupů musí zajistit volající. Samotný početní helper žádné časové značky nepřijímá.

### Početní postup z dvojice řad

korelace_s_nejistotou přijímá seznamy xs a ys a volitelné minimum min_n, standardně 8.

1. Použije délku kratšího seznamu a z obou vezme stejně dlouhý začátek. Přebytečný konec delšího seznamu zahodí; podle data nic nedopáruje.
2. Při počtu menším než max(min_n, 3) ponechá r a interval nedostupné.
3. Spočítá průměry a součty odchylek. Nulový rozptyl kterékoli řady znamená nedostupné r, nikoli r = 0.
4. Vypočte normalizovaný součet součinů odchylek a omezí jej do intervalu −1 až +1.
5. Do výsledku uloží r zaokrouhlené na dvě desetinná místa. Pro interval použije původní nezaokrouhlené r.
6. Při n > 3 spočítá interval, jeho konce uloží na dvě desetinná místa a z nezaokrouhlených konců určí slovní sílu.
7. Příznak jiste je pravdivý jen pro sílu odlišnou od „zatím nejisté“ a n alespoň 30.

Pole jiste je vnitřní název pro možnost zařazení do hlavního boxu; není výrok o jisté příčině nebo klinické správnosti.

    r = součet[(x − průměr_x) × (y − průměr_y)]
        / sqrt(součet[(x − průměr_x)²] × součet[(y − průměr_y)²])

Syntetický příklad používá dvě navzájem kolmé, stejně dlouhé řady x a z a sestaví y = 3x + 4z. Nezávisle očekávané r je 3/5 = 0,60. Původní implementace tento výsledek poskytla.

### Jak vzniká 95% interval

Pro −1 < r < 1 a n > 3 program používá:

    z = atanh(r)
    SE = 1 / sqrt(n − 3)
    dolní_mez = tanh(z − 1,959964 × SE)
    horní_mez = tanh(z + 1,959964 × SE)

Jde o Fisherovu transformaci. Její obvyklá aproximace předpokládá páry z dvourozměrného normálního rozdělení. Oficiální dokumentace SciPy popisuje transformaci a standardní chybu; nejde o klinické ověření GlucoBite. [SciPy, PearsonRResult.confidence_interval](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats._result_classes.PearsonRResult.confidence_interval.html).

Samotný helper interval_korelace vrací při |r| alespoň 1 dvojici (r, r). Předpokládá platné r a n: přímo volané n = 3 vyvolá dělení nulou, n < 3 chybu odmocniny a vstup mimo rozsah r nemusí odmítnout. Běžné nadřazené helpery počet ošetřují; nejde o důkaz takového chybného vstupu v provozu.

Při r = −0,22 a n = 16 vychází po zaokrouhlení interval −0,64 až +0,31. Překračuje nulu, takže tato pravidla ponechají výsledek jako „zatím nejisté“.

Kód neodhaduje autokorelaci časové řady, neupravuje efektivní n ani neprovádí opravu pro mnoho současně zkoumaných souvislostí. Číselný výpočet intervalu proto sám nepotvrzuje, že jsou statistické předpoklady pro konkrétní denní záznamy splněné. Neprovádí ani výpočet p-hodnoty.

### Dva různé slovní popisy síly

Report zachovává dvě cesty. Nelze jejich hranice zaměnit.

| Velikost | Popis pouze z bodového r | Popis z intervalu: bližší mez k nule |
|---|---|---|
| Do 0,3 včetně | Velmi slabá | Pod 0,3: zatím nejisté; přesně 0,3: slabá |
| Nad 0,3 do 0,5 včetně | Slabá | Od 0,3 do méně než 0,5: slabá; přesně 0,5: střední |
| Nad 0,5 do 0,7 včetně | Střední | Od 0,5 do méně než 0,7: střední; přesně 0,7: silná |
| Nad 0,7 | Silná | Od 0,7: silná |

Pokud interval obsahuje nulu včetně svého konce, jeho síla je „zatím nejisté“. Jinak se vezme menší absolutní hodnota jeho konců. Slovní pásma jsou pravidlem projektu, ne medicínskými cíli nebo univerzálními mezemi významnosti.

Popis pouze z r zůstává například u posledního jídla a noční glykémie. Volající u velmi slabé hodnoty vypíše, že v období není zřetelná souvislost; jinak rozliší směr a přidá, že nejde o důkaz příčiny. Běžná korelační tabulka zase zobrazuje směr znaménka a již předanou sílu z intervalu.

### Proč 30 dní není univerzální podmínka

Cesta korelace_s_nejistotou přidává příznak jiste od 30 párů. Výběr vzorců předává položky s příznakem sledujeme do boxu „Sledujeme — zatím nejisté“. Samotný HTML helper boxu již r, sílu ani počet znovu nepřezkoumává; vykreslí předaný seznam.

Spánek × ranní glykémie a kroky × glykémie však používají korelace_z_r_n_r14. Tento helper přijme hotové r a n, při n > 3 doplní interval a sílu, **ale minimum 30 nepřidává**. Následná věta ukáže směr, pokud dodaná síla není „zatím nejisté“ a r není nula. Syntetických r = 0,99 a n = 7 proto může vyvolat směrovou větu. Neznamená to, že každý datový producent skutečně přijme libovolných sedm záznamů.

Tato cesta také nemůže obnovit přesnost r, kterou předchozí výpočet zaokrouhlil. Její interval vzniká z čísla, které dostala. U nečíselného nebo chybějícího r vrátí None a současný volající ponechá původní interpretační text z exportu.

### Formát a neúplné údaje

korelace_s_intervalem_text potřebuje číselné r; chybějící nebo řetězcové r znamená prázdný výstup. Interval vypíše jen při obou číselných koncích. Starší slovník bez síly dostane „zatím nejisté“, bez n počet 0. Parametr jednotka rozpoznává doslova weeks; jinak píše dny. Čísla r a obou konců intervalu mají znaménko a dvě desetinná místa a procházejí `_cislo_cz_znam_be4`: český report píše desetinnou čárku, anglická technická větev tečku. Konce intervalu odděluje středník.

korelace_veta_r14 rovněž používá jazykový kontext pro tečku či čárku (přes `_carka_d89`) a navíc přijme libovolný předaný text jednotky. Směrové věty dodává volající. Helper nepřepočítává sílu ani neověřuje, že odpovídá r a intervalu. Předaná neznámá hodnota síly se textově přeloží jako nejistá, ale při nenulovém r může projít větví směrové věty. To je mez kontraktu pro neplatný slovník; současní popsaní producenti používají definovanou sadu hodnot.

Formátovací vstupy nejsou samostatným rozhraním pro nedůvěryhodné HTML. Nadpisy a směrové věty se vkládají jako připravené fragmenty; samotné helpery je neescapují. Rovněž neprovádějí úplnou kontrolu konečnosti čísel.

## Vzestup po hypoglykémii: dvě měřítka týchž událostí

V hlavním přehledu rebound rate je jedno procento za hlavním prahem, v běžném exportu 10,0 mmol/L. Pod ním může být doplněn podíl za horní mezí konkrétního profilu. Hranice 10,0 pochází ze standardního glykemického pásma; to samo nepotvrzuje klinickou validitu celé metriky vzestupu po hypoglykémii.

build_rebound_scale_note nepáruje události ani znovu nepočítá procento. Dostává práh, příznak shody, předpočítaný podíl a počty hodnotitelných událostí.

| Vstup | Co helper udělá |
|---|---|
| Klíč patient_threshold_mmol úplně chybí | Nic nepřipojí; starší slovník neobohacuje domněnkou |
| Klíč existuje, hodnota je None | Vysvětlí, že v profilu chybí vlastní horní mez |
| Pravdivý patient_threshold_is_intl | Uvede shodu prahů a čísel; neduplikuje procento |
| Vlastní práh je jiný, podíl chybí | Prázdný výstup této poznámky |
| Vlastní práh je jiný, podíl je 0 nebo jiné číslo | Vypíše celé procento a počty k z m; nula zůstane skutečným výsledkem |

Například jedna ze čtyř hodnotitelných událostí za vlastní mezí 8,0 mmol/L může být vyjádřena jako 25 %. Hlavní číslo za 10,0 mmol/L může být jiné. Text vysvětlí, že používají stejné události, ale jinou hranici. Sloupec „Co měří“ se vztahuje k hlavnímu číslu. Poznámka nevytváří verdikt „riziko“.

Příznak shody se přebírá z exportu; helper sám dva prahy neporovnává. Pozdější přezkum producenta doložil, že příznak používá toleranci pod 0,05, která nezaručuje stejná procenta. Vrchol 10,02 při osobní mezi 10,04 dal hlavní 100 %, osobní 0 % a přesto poznámku o shodě. Jde o doložené omezení FIND-D3-666, nikoli o platný příslib shodných výsledků. Helper také neopravuje nesoulad mezi předaným procentem a k/m. Chybějící počet má výchozí 0, výslovné None se však nemusí stát nulou. [Skutečný výpočet a příklady](../technika/report-tar-rebound.md).

Práh a procento se zobrazují v odlišné přesnosti: práh na jednu desetinu, procento na celé číslo. Popis hlavního prahu čte threshold_mmol, při chybějící nebo nečíselné hodnotě použije 10,0. **Tato výchozí hodnota se nepoužije místo chybějícího osobního prahu.**

## Jak výstupy číst společně

Při čtení reportu postupujte od dostupnosti dat k číslu. Nejprve ověřte období a zdroje. U dávek si přečtěte známý i neznámý počet; u souvislosti zkontrolujte r, interval a jednotku n; u reboundu identifikujte, kterému prahu patří procento. Teprve potom porovnávejte období nebo hledejte opakující se vzorec.

Nedostupný výstup není nula a štítek „zatím nejisté“ není důkaz nepřítomnosti souvislosti. Vlastní mez v profilu není totožná s mezinárodním srovnávacím pásmem. Konkrétní terapeutický závěr z těchto helperů nevzniká.

## Důkazy a hranice ověření

**137/137 izolovaných kontrol** vykonalo 12 původních reportových helperů, tři původní exportové funkce a vybrané původní podmínky volajícího. Zahrnují všechny hlavní stavy chybějících vstupů, hranice 19/20 známých dávek, přesně 20 % a hodnotu nad ní, korelační pásma, malé počty, nulový rozptyl, dva číselné jazyky a oba prahy reboundu.

Fisherovy meze byly nezávisle odvozeny logaritmem a exponenciálou v desetinné aritmetice s přesností 45 platných číslic; tolerovaná absolutní odchylka původního výpočtu byla 10⁻¹². Jde o matematický důkaz pro syntetické vstupy, nikoli o potvrzení předpokladů u reálného pacienta.

Nebyly spuštěny databázové dotazy, výběr dávek, detekce hypoglykémií, celý renderer, skutečný prohlížeč reportu ani klinická studie. Devět historických revizí doložilo vývoj aktuálních pravidel; starší rizikové verdikty a zastaralé směrové texty nejsou návodem pro dnešní stav. [Podrobný rozsah ověření](../vyvoj/overeni-dokumentace.md#overeni-report-souvislosti).

Primární L2-23 má [samostatný bibliografický záznam](zdroje.md#l2-23). Novější související práce Walsh a kol. vyšla elektronicky v roce 2022 a ve svazku 2023; její přezkoumaný abstrakt představuje návrh lepších titračních doporučení, nikoli opravu tohoto detektoru nebo validaci jeho prahů. [Bibliografický záznam a abstrakt novější práce](https://pubmed.ncbi.nlm.nih.gov/35369773/).


## Noční a ranní datové párování

[Producenti Oura a ranního vzestupu](../technika/report-oura-a-rano.md) mají 17významových karet a68nových syntetických případů. Rozlišují standardní TIR s vlastní dostupností, stejné a následující datum, poslední naměřené HRV proti kalendářním nocím a ranní krajní průměry proti pokrytí celého okna. Základní výpočet korelace je sdílený, ale konkrétní producent určuje páry a minimum.

Ranní detected je projektový příznak z alespoň tří denních rozdílů s mediánem přísně nad 1,5 mmol/L, po zaokrouhlení denních rozdílů. Neznamená nezávislou diagnózu příčiny; helper neověřuje souvislé pokrytí celého okna a noční hypo vylučuje podle začátku v [00:00,04:00), nikoli všech překryvů. Doplněk od_probuzeni používá první společnou událost jídla/rychlé dávky/záchrany, i když HTML jmenuje první jídlo. Tento rozdíl je součást současných omezení výkladu.


## Podklad konkrétních hodin a generických korelací

[Hodinové vzorce, noční bazál a stres](../technika/report-vzorce-a-stres.md) mají navazujících 15 karet a 74 syntetických případů. Vysvětlují samostatnou bránu počtu nízkých dnů, pokrytí hodin a váženého TBR, kruhový typický čas bazálu a oddělené týdenní průměry. Vstupní minima jsou projektová pravidla; nepředstavují nové cíle pro léčbu.

Týdenní HRV a CV mohou vycházet z rozdílných dnů stejného ISO týdne. Korelace s denním posunem není totéž jako noční Oura vztah stejného či následujícího dne. Stresové párování nemá vlastní horní reportovou hranici a může zahrnout další dostatečně pokrytou část dne. Chybějící karta či prázdný korelační souhrn sám nedokazuje nepřítomnost souvislosti.


## Dvě spánkové korelace a Body Battery

[Čtyři výpočtové karty spánku a Body Battery](../technika/report-spanek-bb.md) popisují jejich úplné vstupy, zaokrouhlení a brány. Starší korelace délky spánku s průměrem rána nejprve zaokrouhluje páry a při nulovém rozptylu vrací dostupné r=0; moderní hluboký spánek proti již spočtenému rannímu vzestupu v takové situaci vrací neznámé r. Obě používají datum probuzení bez dalšího denního posunu. Současné HTML vytváří intervalový výklad délkové korelace vlastním helperem.

Tyto dvě spánkové cesty navíc nemusí použít stejnou preferenci zdroje. U fází známé hluboké složky mohou nulová REM/light procenta znamenat i chybějící vstup. Podíl nízké BB před hypo pak není Pearsonova korelace: jmenovatelem jsou jen epizody se známým průměrem BB v předchozích dvou hodinách. Ani tento podíl nedokládá předpověď nebo příčinu a nemá samostatně potvrzenou klinickou použitelnost.


## Další denní wearable souhrny

[Čtyři výpočtové karty kroků, dechu, saturace a klidového tepu](../technika/report-aktivita-dech-tep.md) vymezují přesné agregace. Kroky používají známou nulu a místní den, ale vlastní korelační konec sahá k dnešnímu datu. Dech porovnává poslední tři dostupná pozorování se všemi staršími, nikoli nutně sousední dny. Saturace průměruje denní průměry bez vážení jejich počty. Hlavní tep je jen z jednoho převažujícího zdroje.

Zde popsané projektové brány a reprodukce nejsou diagnostická pravidla ani klinická validace. Datová třída se správným typem nezaručuje správný vstup, jednotku či vydatelný výsledek; [významy polí a defaultů](../technika/report-datove-struktury.md).


## Vzorce dnů týdne a pevná okna aktivních dnů

[Čtyři karty týdenních vzorců, TAR a víkendů](../technika/report-heatmap-aktivita.md) rozlišují bodový průměr buňky od skutečné epizody a počet dnů týdne od počtu kalendářních událostí. Interní confidence není statistický interval a současná karta nepoužívá staré stupně spolehlivosti. Aktivní den nepředává čas konkrétního cvičení: obě pevná CGM okna se použijí pro všechny označené dny a k hodnotitelnosti stačí jeden bod.

Příslušný podíl proto není důkazem příčiny, skutečně navazujícího cvičení ani potvrzeného trvání vysoké epizody. Porovnání pracovních dnů a víkendů používá bodové podíly a TDD na CGM datech, ne automaticky všechny kalendářní dny reportu. Každá karta uvádí modelové příklady, matematiku a omezení bez nově doložené klinické validace.


## Datoví producenti jídelních oken, noci a stackingu

[Čtyři úplné výpočtové karty](../technika/report-jidlo-noc-stacking.md) doplňují výše uvedené zobrazovací pravidlo. Stacking hledá poslední známý IOB 1–20 minut před dávkou, zaokrouhluje jej před porovnáním s prahem a procento počítá jen ze známých dávek. Datový souhrn může vzniknout před prezentačním minimem 20. Nejstarších 20 detailů je výřez, zatímco průměr a maximum pocházejí ze všech událostí.

Jídelní podíl noci používá 22–04 bez pravého okraje, korelace 22–06 včetně a epizodové karty samostatná startovní okna. Vyčištěné noci po korekcích musí být alespoň 5, jinak se korelace vrací k původním párům. Současný text vyloučení korekcí v tomto fallbacku není přesný. Žádný z těchto vztahů sám nepotvrzuje příčinu nebo bezpečí nepozorovaného času.


## Rescue po události a množství proti zotavení

[Rescue souhrn a graf](../technika/report-rescue.md) mají vlastní kotvy a jmenovatele. Vysoký bod po rescue se hledá v otevřeném/uzavřeném okně (rescue,rescue+2h], hodnocená je jen událost s následným bodem. Časové přiřazení k hypo naproti tomu hledá v ±3h a může stejný záznam připojit více epizodám. Paired počet je počet různých rescue ID, průměry zotavení jsou po epizodách.

Průzkumný graf používá společnou startovní kotvu zotaveni_min−delta, vyřadí neznámé a nekladné výsledky a za splněného počtu vrací regresi i při konstantním x. Nevrací optimální množství. Jeho aktuální kusový vstupní požadavek, gramová/pseudojednotková osa a chybějící provenance odhadů omezují výklad.


## Producent epizod a skutečná kotva reboundu

Doplňující přezkum 23. října vykonal původní TAR a rebound producenty. [Dvě podrobné karty](../technika/report-tar-rebound.md) odlišují 15minutové potvrzení hyper od jednoho vysokého bodu po hypo, hlavní a osobní sadu, jmenovatel hodnotitelných a neznámé údaje.

Rebound kotva je start+zaokrouhlené vážené trvání, ne přímo potvrzené zotavení. Původní hypo řetězec na kraji dat dal trvání 20 a zotavení 15 minut; následné okno se posunulo o pět minut. Také nepozorovaný konec epizody není podmínkou vyřazení. FIND-D3-665 proto brání výkladu „vždy do dvou hodin po potvrzeném zotavení“. Odborné posouzení celé metriky a populace není dokončené; původ prahu 10 sám tuto validitu nedokládá.


## Souvislosti hyper nejsou dávkovací doporučení

[Podrobný producent TAR souvislostí](../technika/report-tar-souvislosti.md) vysvětluje, proč jedna kategorie vyhrává nad ostatními. „Bez zapsané dávky“ je absence časově přiřazeného záznamu, nikoli důkaz nepodání. „Menší dávka“ srovnává U na 10 g proti mediánu nejméně tří jiných jídel, ne absolutní počet U; nejde o návrh budoucí dávky.

Časový join ±90 minut, aktuální pizza příznak, minimum jednoho stresového bodu, dvě okna CGM extrémů i čas po předchozím hypu jsou vlastní výběrová pravidla. Nevytvářejí důkaz kauzality, GI či skutečného složení. Samostatně popsané brány priority znamenají, že text neobsahuje všechny možné konkurenční souvislosti.


## Nezapsané jídlo: kandidát a chybějící předchozí data

[Phantom detektor](../technika/report-phantom-jidla.md) používá vlastní pořadí CGM rozdílů a dávku nad 5 U, nikoli kalibrovanou pravděpodobnost. U opožděné větve se chybějící bod před dávkou nahradí nulovým rozdílem; původní box pak může napsat stabilní CGM bez dat pro tuto stabilitu (FIND-D3-667). Nepřebírá se to jako známý fyziologický průběh či potvrzené složení.

[ISF reportové přenosy](../technika/report-isf-auc.md) zase dovolují zobrazit orientační hodnotu pod minimem použitelnosti. Výběr pro událost vyžaduje použitelný blok nebo den; stejný zdroj odhadu proto nemusí znamenat stejné rozhodnutí o použití.


## Hypo: přednost kategorií a neznámé vstupy

[Podrobné hypo karty](../technika/report-hypo-souvislosti.md) rozlišují přítomný neznámý hlavní IOB a starý slovník bez klíče. Přítomné None se nenahradí údajem dvě hodiny předem. Korekční nerovnost je naopak výslovnou výjimkou používající starší IOB i CGM.

Tepová souvislost může vzniknout silnější větví s alespoň třemi vysokými body nebo pozdější slabší větví s jediným dřívějším bodem; nejde o důkaz souvislé aktivity. Noční nízký rychlý IOB nezjišťuje účinek skutečného bazálu. Záložní CGM/dávková klasifikace nepočítá pravděpodobnost a raw názvy nejsou klinickým potvrzením příčiny.


## Večerní dávka a ranní výběr nalačno

[Večerní vzorec](../technika/report-vecerni-parovani.md) používá skutečné timestampy, zaokrouhlené minuty před kontrolou hranic a DIA platnou v čase dávky. Warning od dvou znamená dva dávkové dny, ne dvě nezávisle potvrzené příčiny hypo. Původ parametrů se přiznává samostatně.

[Statistiky nalačno](../technika/report-nalacno.md) mají známý FIND-D3-668: globální existence IOB řádku může ponechat body bez blízkého IOB, i když před nimi je rychlá dávka, a karta přesto popisuje absenci dávky. Neznámý IOB není známá absence inzulinu. Denní mediány mají rovnou váhu, minimum tří dnů není minimum pokrytí a starý stability verdikt podle CV aktuální HTML nečte.


## Čas, počet jídel a neznámé časy vrcholů

[Tři reportové karty](../technika/report-korekce-a-jidla.md) oddělují počet hodnocených korekcí, výskyty jídel s peaky a celkové časové metriky CGM. Contribution jídel používá jen tar_count první desítky, nikoli trvání hyperglykémie; tooltip a top box mají doložený rozpor.

PPG používá původní tříhodinový peak, ačkoli text říká do 2h. Pokud u známých peaků chybí všechny časy, průměr času se změní na 0 a původní karta ukáže 0min. Příručka z těchto náhradních hodnot nedělá známý klinický výsledek.
