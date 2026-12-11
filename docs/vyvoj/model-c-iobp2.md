# Model C: potvrzovací protokol IOBP2 z iLet záznamů

[Vývoj](README.md) · [CLVer](model-c-clver.md) · [Kalibrace M3-v2](model-c-m3-v2.md) · [Úplná reference](../reference/backend/model-c-iobp2.md)

`nightly_model_c_confirm_iobp2.py` obsahuje výzkumný postup nad původní tabulkou iLet, ve které jsou dodaný bolus a bazál oddělené. Tento vstup je odlišný od harmonizovaného inzulinového sloupce jiného adaptéru. V [současném snímku](../zmeny/vydani.md) může proběhnout předběžná kontrola souborů; vlastní primární i reprodukční běh odmítá ochrana historického labelu. Skript nevytváří produkční model ani oprávnění zobrazovat jeho riziko uživateli.

## Ověření vstupů a dostupné režimy

Výchozí režim je `preflight`. Kontroluje existenci a pevný SHA specifikace, rodičovské hypotézy, ZIP archivu, tabulky iLet, tabulky hlášených hypoglykémií a rosteru. Potom skutečně parsuje specifikaci a odmítne pravdivé `serving_approved` nebo `m4_may_start`. Ostatní parametry specifikace se obecně neporovnávají po položkách s konstantami programu.

Hlavičky musejí obsahovat potřebné názvy: u iLet sedm sloupců uvedených níže, u hypoglykémií `PtID` a `HypoOccurDt`, u rosteru `PtID` a `TrtGroup`. Prázdný soubor vyvolá `StopIteration`; chybějící požadované názvy vyvolají `RuntimeError`. Kontrola hlavičky není ověření platnosti všech řádků.

Při úspěchu preflight vypíše PASS a vrátí se **před** ochranou verze labelu. Režimy `primary` a `reproduce` za stejnými vstupními kontrolami pokračují k této ochraně a při současném labelu v2 skončí před novou normalizací a před zápisem ledgeru. SHA ověření již četlo bajty zdrojových souborů; odmítnutí tedy není záruka žádného čtení vstupů. Skript archiv sám nerozbaluje.

## Co znamená fyzická akce

| Sloupec iLet | Význam v této implementaci |
|---|---|
| `PtID` | Identita osoby pro vlastní časovou řadu a následné rozdělení rolí. |
| `DeviceDtTm` | Čas řádku a čas rozhodnutí pro příznaky i label; není posunut na odhad okamžiku uvnitř předchozího intervalu. |
| `CGMVal` | CGM v mg/dl, ze stejné tabulky jako dodaný inzulin. |
| `BolusDelivPrev` | Jediný zdroj množství fyzicky dodaného bolusu v U; přijímá se konečná kladná hodnota. |
| `BasalDelivPrev` | Pouze početní audit kladného bazálu. Nevstupuje do akce ani bolusového IOB. |
| `MealBolusDelivPrev` | Pouze evidence kladné jídelní složky a jejího souběhu s bolusem. Nepřičítá se k `BolusDelivPrev`. |
| `MealBolus` | Plánovaná jídelní dávka, evidovaná pouze pro počet vyloučených plánů. Není důkazem dodání. |

Protokol interpretuje `BolusDelivPrev` jako množství dodané v předchozím intervalu, doložené až časem aktuálního řádku. Samostatnou CGM tabulku, bazální či celkový inzulinový proud ani tabulku doporučené korekce tento parser nečte. Výsledný IOB proto není součtem všech forem inzulinového působení; má vymezený bolusový kontrakt.

Výstup sám označuje kontext jako autonomní AID. Tento výzkumný výpočet se proto nesmí v dokumentaci vydávat za potvrzení kalibrace lidského rozhodování o dávce. Jde o význam a rozsah datového kontraktu aplikace, nikoli o nové klinické doporučení.

## Načítání a normalizace

Pandas čte Latin-1 tabulku se svislítkovým oddělovačem po 250 000 řádcích. Chybné strukturální řádky mají vyvolat chybu. Na rozdíl od CLVer zde nejsou všechny sloupce od začátku nastaveny na text a zůstává aktivní obvyklé rozpoznávání chybějících hodnot. Čas se převádí v režimu `mixed`, s americkým pořadím data při nejednoznačnosti; neplatný čas dává NaT. Řádky bez osoby nebo platného času se počítají samostatně a do ostatních čítačů hodnot už nevstoupí.

U řádků s platným klíčem se CGM a všechny inzulinové sloupce převedou na čísla. CGM musí být konečné a od 9 do 720 mg/dl včetně. Dodaný bolus musí být konečný a větší než nula. Každý proud se vybírá samostatně: platný bolus může být zachován i bez platného CGM v témže řádku a naopak. Bazál, dodaná jídelní složka a plán slouží jen uvedeným čítačům.

Přijaté části se ukládají po osobách. Chybějící typ proudu má korektní prázdné pole odpovídajícího typu, takže osoba pouze s CGM nebo pouze s bolusem může být započtena, aniž by vytvářela příklad. Do builderu pokračuje až průnik obou proudů. Dávky se seřadí podle času a přesné časové duplicity jedné osoby se sloučí maximem. Odstraněné duplicity se v souhrnu počítají pouze u osob, které mají oba proudy; osoby bez CGM se do tohoto kroku nedostanou.

CGM a dávky pak přebírá společný [builder v2](../medicina/model-c-riziko.md), který určuje použitelnost, nezávislost oken, 51 příznaků a CGM label. Průběžně uložené hodnoty CGM a dávek mají float32. Výsledná šestice polí zachovává příznaky ve float32, labely a příznak pozdější dávky v uint8, časy v int64, pozdější inzulin ve float32 a ID `IOBP2:<osoba>` s kapacitou 96 znaků. Prázdný výsledek má features 0 × 51.

### Omezení identity osob při odhadu datových typů

Teprve po načtení části se `PtID` převádí na řetězec. Jestliže pandas předtím vyhodnotí sloupec jako číselný, původní textová reprezentace se může ztratit. V syntetické kontrole se ID `002` v části obsahující také prázdné ID změnilo na `2.0`. Při načtení stejných řádků po menších částech se tatáž osoba převedla na `2`.

Textové ID se používá pro spojování proudů a deterministické rozdělení do kalibrační a hodnoticí role. Toto chování proto nelze popsat jako obecně neměnnou identitu nezávislou na velikosti části. Kontrola prokázala možnost na vymyšleném vstupu, nikoli její výskyt v konkrétním původním IOBP2 souboru. Pevný vstupní SHA rovněž není náhradou za popis typu parseru a jeho verze.

## Roster, hlášené hypoglykémie a souhrny

Roster a tabulka hypoglykémií se načtou přes `csv.DictReader`. Roster dává počet unikátních neprázdných osob a počet **řádků** každé léčebné skupiny; opakovaná osoba může tedy přispět do skupinového čítače vícekrát. Prázdná skupina se uvádí jako `<blank>`. Roster není povoleným seznamem omezujícím osoby iLet.

Tabulka hypoglykémií poskytne pouze počet řádků a unikátních neprázdných osob. Přestože hlavička vyžaduje `HypoOccurDt` a specifikace zmiňuje časově provázané srovnání, parser čas této události neparsuje a nepřiřazuje ji k modelovým oknům. V syntetické kontrole se započítaly i dva řádky s neplatným textem času. `adjudicated_hypo_used_as_label` zůstává `false`.

Souhrn rozlišuje syrové řádky, chyby klíče, platné a neplatné CGM, kladné inzulinové složky, osoby jednotlivých proudů, kandidátní dávky, čisté a nezávislé příklady, pozitivní i negativní labely a četnost. Otisky zdrojů vložené tímto helperem jsou pevné deklarované hodnoty; parser je sám nepřepočítává. Skutečné ověření původu je odpovědností předchozího kroku hlavního běhu.

## Učení, cílové hodnocení a celkový stav

Zdrojový model používá pouze ověřené vývojové cache DCLP3, DCLP5, Flair a Loop. Fit a zdrojová kalibrace jsou oddělené po osobách. Sdružená logistická pipeline a Plattův převod s rovnou vahou studií jsou stejné jako v [CLVer](model-c-clver.md#zdrojové-učení-a-dva-cílové-panely).

Cílové pořadí používá studii `IOBP2` a roli `target_calibration`. Šestnáct osob kalibruje ridge-Platt převod s penalizací 20 a rovnou celkovou vahou osoby. Hodnocení vyžaduje dalších osm osob a nejméně dvacet pozitivních oken. Nedostatek podpory skončí před predikcí jako `insufficient_support`. Dostatečná podpora vede k původním kontrolám biasu, ECE a podporovaných pásem, bez samostatného minima 500 oken. Stejně jako související absolutní větve explicitně nevyžaduje oba hodnoticí labely; podpora pozitivních oken sama nezaručuje definované AUROC.

Zero-shot panel používá všechny cílové příklady, zdrojový model a zdrojový Plattův převod bez cílového učení. Vrací samostatně AUROC, AUPRC, četnost, poměr AUPRC k četnosti a podporovaná pásma. Diskriminační čísla počítá přímo ze sklearn a zaokrouhluje na osm míst; pásma přebírá ze společného panelu. Nevrací společný boolean `supportive` ani trojici prahových kontrol AUROC/lift/pásma jako čtyřkohortní potvrzení. Role je `descriptive_only_no_gate_effect`. Prázdná matice může selhat při predikci před vlastním rozlišením nehodnotitelnosti.

Výsledek kohorty rozlišuje PASS, FAIL a nedostatečnou podporu. Celkový stav přičítá nanejvýš jeden úspěch k pevné nule předchozích úspěchů a vyžaduje dvě kohorty. Při těchto konstantách tedy samotný IOBP2 neotevře celkové GO. Skript nepřipočítává automaticky pozdější jiné reporty.

Pole `public_absolute_confirmation_path_closed=true` je pevné rozhodnutí tohoto protokolu, stejně jako text o vyčerpání veřejné potvrzovací cesty. Výpočet právě neprovádí inventuru všech dostupných světových dat. Stav nepovoluje recyklovat již použité kohorty jako nový nezávislý test. `serving_approved=false` a `m4_started=false` zůstávají zachovány.

## Primární artefakty a skutečná kontrola reprodukce

Za současnou ochranou by primární větev nejprve zapsala ledger s pevným datem, SHA skriptu a specifikace a poté jednou parsovala iLet. Ledger kontroluje existenci před zápisem, nemá však výhradní vytvoření odolné souběhu. Následuje normalizované NPZ a souhrn s logickým i souborovým hashem, zdrojové učení, hodnocení a finální JSON, Markdown a manifest. Každý soubor se zapisuje zvlášť atomicky; všechny dohromady nejsou jedna transakce.

Manifest eviduje pět artefaktů: specifikaci, oba reporty, normalizované NPZ a ingest souhrn. U každého uvádí SHA a velikost, přidává SHA skriptu, logický hash normalizace a rozhodnutí protokolu. Cesty převádí vzhledem ke kořenu repozitáře; cesta mimo něj vyvolá chybu. Ledger ani rodičovská hypotéza nejsou samostatnými položkami této pětice.

Reprodukce vyžaduje přesně stejné bajty ledgeru včetně SHA skriptu, oba normalizované vstupy a shodu jejich souborového i logického otisku. Syrovou iLet tabulku znovu neparsuje, ale při úvodním ověření ji stále hashováním čte. Znovu naučí zdrojový model a vytvoří výsledky z normalizovaných polí.

Na rozdíl od předchozích potvrzovacích skriptů má tato větev přímo kontrolu bajtové shody výsledkového JSON, Markdown a znovu sestaveného manifestu s uloženými soubory. Při kterékoli neshodě vyvolá `RuntimeError` a nezapíše úspěšné potvrzení reprodukce. Teprve všechny tři shody zapíší samostatný `reproduction.json` s `all_pass=true`. Tato kontrola porovnává výstupy dvou spuštění; samotná existence přepínače stále neznamená, že oba skutečně proběhly.

## Rozsah dokumentačního ověření

Prošlo 45 kontrol původních funkcí nad nově vytvořenými tabulkami a poli, včetně pandas 2.3.3, builderu v2, rozlišení bolusu a bazálu, duplicity, identity osob, malého skutečného zdrojového a cílového fitu, NPZ, rendereru a manifestu. Samostatný původní blok reprodukce nad syntetickými artefakty potvrdil shodu a odmítl změněný Markdown. Main proběhl pouze jako syntetický preflight nebo po současné odmítnutí labelu, s výslovně náhradními hodnotami SHA. Původní data, skutečný historický report, klinický běh ani větev hlavního programu za ochranou použity nebyly.

Samostatné [relativní review](model-c-relativni.md) má vlastní pevný seznam sedmi dřívějších normalizovaných kohort. IOBP2 do tohoto seznamu automaticky nepřidává.
