# Externí výzkumná data: MetaboNet a ShanghaiT1DM

[Vývoj](README.md) · [Výzkum modelu A](../medicina/model-a-vyzkum.md) · [Vstupy B](model-b-data.md) · [Reference adaptéru](../reference/backend/metabonet.md)

ID: `MOD-METABONET-EXTERNAL`. Celý modul `backend/services/metabonet_external.py`, podle [snímku V1](../zmeny/vydani.md). Adaptér převádí vybraná externí CGM data na společné `PublicDataset` a `PublicSubject`, vybírá osoby bez použití jejich výsledků a hledá opakované denní úseky. Sám netrénuje ani nekalibruje model a neschvaluje jeho nasazení.

MetaboNet slučuje více původních studií. Autoři odlišují veřejnou část od zdrojů dostupných jen podle individuální dohody DUA a popisují souhlas JAEB s redistribucí v rámci MetaboNet. Tyto podmínky nejsou totéž co jednotná licence všech dat. Viz [původní článek, §2.1–2.2](https://arxiv.org/html/2601.11505v2#S2.SS1). Níže uvedené role jsou konkrétní **politika GlucoBite pro externí hodnocení**, nikoli seznam práv udělených čtenáři dokumentace.

## Které studie kód přijme a proč

| Studie | Role v tomto adaptéru | Důvod a licenční označení uložené kódem |
|---|---|---|
| CTR3, DCLP3, DCLP5, Flair, IOBP2, Loop, PEDAP, ReplaceBG | independent_external | Kód uvádí podmínky veřejných dat JAEB a atribuci. Vlastní registr původních balíků je na [webu JAEB](https://public.jaeb.org/datasets/diabetes). |
| BrisT1D, T1D-UOM | independent_external | Kód uvádí CC BY 4.0. |
| ShanghaiT1DM v MetaboNet | duplicate_direct_source | Použije se přímý Excel zdroj, jeho konsolidovaná kopie se nepřičítá jako nezávislá kohorta. |
| AZT1D | excluded_training_leakage | Zmrazené bodové/intervalové modely se učily z vývojové části AZT1D. |
| HUPA-UCM | excluded_proxy_leakage | Již použitý proxy zdroj M3. |
| OhioT1DM | excluded_dua_not_authorized | Projektová politika uvádí omezený přístup a nedoložené individuální oprávnění. |

Povolení je přesná shoda názvu role `independent_external`. Neznámý identifikátor studie vyvolá ValueError; kód jej automaticky nepovolí. U výběru osob i vlastního načtení se politika kontroluje znovu. Inventura ale zjišťuje počty také u vyloučených známých studií a zaznamenává jejich roli.

Politika externího hodnocení se vztahuje k původu již použitých trénovacích dat. Dostupný veřejný dataset nemusí být pro konkrétní model nezávislým testem. Kontrola přesné duplicity popsaná níže navíc neprokazuje, že dvě anonymizované identity vždy představují různé lidi.

## Inventura Parquet: význam „valid“

`inventory_metabonet` zpracovává Parquet po dávkách nejvýše 1 048 576 řádků a čte sedm polí: CGM, source_file, id, date, cgm_device, is_test a subject_split_across_traintest. Pro výchozí zahrnutí řádku používá Arrow `is_valid(CGM)`, tedy **ne-null**, nikoli kontrolu konečného čísla nebo fyziologického rozsahu. NaN může být započten jako validní inventurní řádek a později při vlastním načtení vyřazen.

Po studiích se shromažďují počty ne-null CGM a jejich veřejné testovací podmnožiny, unikátní osoby a testovací identity, rozsah data, zařízení, četnosti testových a mezičástových příznaků a podíl necelých CGM hodnot. Desetinná hodnota sama neprokazuje interpolaci, pouze popisuje uložená čísla. Rozsah data závisí na nenulových datech; pokud všechny CGM řádky studie nemají datum, sestavení výsledku narazí na chybějící časovou hranici.

Výsledek připojí název a velikost souboru, skutečný SHA-256 jeho bajtů, počet všech Parquet řádků a skupin, verzi adaptéru, role a pevné deklarace použití pouze publikovaného testovacího oddílu při následném výběru. Samotná inventura pro své celkové počty čte i ostatní části. Nejde o pacientské výsledkové hodnocení.

## Výběr osob a jeho reprodukovatelnost

Z inventurního seznamu test_subject_ids vybrané povolené studie se osoby seřadí podle SHA-256 kombinace verze adaptéru, otisku zdrojového souboru, studie, doslovného účelu `test` a identity. Při shodě rozhoduje identita. Prvních maximum osob se pak ve výstupu seřadí abecedně.

Výběr nečte budoucí CGM ani odhad chyby modelu. Změna bajtů zdrojového souboru však mění základ hashového pořadí a může změnit vzorek; nejde o zachování předchozího holdoutu napříč novou verzí datasetu. Parametr maximum nemá vlastní validaci: 0 dává prázdný výběr a záporná hodnota použije běžný záporný konec řezu Pythonu. Výběr −1 tedy neznamená odmítnutí, ale vynechání poslední seřazené identity. Vyšší orchestrátor musí dodat smysluplný kladný limit.

## Načtení konkrétní studie

`load_metabonet_study` použije Parquet predikát přesnou studii, předané identity, `is_test == True` a ne-null CGM. Výsledné řádky se načtou do paměti a seřadí podle id a date. Potom se odstraní ne-konečné hodnoty, čísla mg/dl se vydělí 18 a vytvoří se CGM záznamy. Fyziologický rozsah tento adaptér sám nevynucuje; například konečné 1 mg/dl projde sem a musí jej posoudit následný [CGM kontrakt](../medicina/cgm-a-cas.md).

Zařízení se mapují podle textu: Libre/Abbott na libre, Dexcom nebo samotné G4–G7 na dexcom, Guardian/Medtronic na guardian, ostatní na obecný cgm. Každý zdroj nese příponu public_metabonet. Sériová identita senzoru je složená ze studie, osoby a textu zařízení. Změna zařízení tak může vytvořit jinou relaci CGM kontraktu.

Časy bez pásma se označí jako UTC **bez posunu hodin**, aby bylo možné měřit intervaly. Jde o proxy odidentifikovaného času zařízení; není doloženo skutečné UTC. Čas s pásmem se naopak skutečně převede do UTC. Dostupnost se nastaví rovnou na čas měření, protože vstup neobsahuje samostatný čas ingestu. Tyto předpoklady jsou zapsány v metadatech každé osoby a omezují použití příznaků denní doby nebo online dostupnosti.

ID měření zahrnuje hash studie, osoby, času, hodnoty na devět desetinných míst, zařízení a indexu ve vybrané tabulce. Změna rozsahu výběru může posunout indexy; nejde o původní neměnné ID ze senzoru. Duplicitní body adaptér samostatně neslučuje.

Příznak subject_split_across_traintest se ukládá do metadat, ale **nevyřazuje osobu**. Veřejný testový řádek tedy neznamená, že dotyčná osoba nikdy nebyla v trénovací části původního zdroje. U chybějícího příznaku převod bool vytvoří False. Nezávislost vůči konkrétním modelům GlucoBite zajišťuje politika celých studií a další audit, nikoli samotný tento sloupec.

Prázdný seznam identit, zakázaná studie nebo žádné testové řádky vyvolají ValueError. Pokud některá vybraná osoba nemá po odstranění ne-konečných hodnot záznam, výsledek skončí AssertionError. Úspěšný `PublicSubject` obsahuje v tomto adaptéru **jen CGM**, bez inzulinových událostí a pokrytí; nelze z něj bez dalších vstupů předstírat plnohodnotnou dávkovou epizodu B/C.

## Otisky a deklarace původu

Inventura otisk souboru skutečně počítá. Vlastní loader však parametr source_sha256 pouze převezme; aktuální bajty proti němu znovu neporovnává. Zároveň tvoří selection_sha256 z verze, deklarovaného source_sha256, studie, testového oddílu a seřazeného předaného seznamu osob. Nepravdivý předaný hash by proto zůstal ve výstupu jako deklarace, nikoli jako ověřený fakt. Seznam s duplicitní identitou může dát stejnou jednu načtenou osobu, ale jiný výběrový otisk.

Název verze datasetu `MetaboNet-2026-public` je konstanta adaptéru. Pole external_tuning_performed=False popisuje vlastní roli tohoto loaderu; funkce nemůže ověřit, zda někdo stejné osoby už nevyužil jinde. Opakovatelný externí experiment potřebuje také ověřený výchozí soubor a záznam volajícího postupu.

## Přímá větev ShanghaiT1DM

Loader prochází pouze bezprostřední soubory dané složky s příponou .xls nebo .xlsx a ignoruje zámkové soubory začínající `~$`. Žádné soubory znamenají FileNotFoundError. Každý čte přes pandas z výchozího listu; neprochází automaticky všechny listy sešitu. Identita člověka je část názvu před prvním podtržítkem. Bez podtržítka zůstane v identitě i přípona.

Časový sloupec musí po ořezu přesně odpovídat `Date`; CGM je první sloupec, jehož ořezaný název malými písmeny začíná `cgm`. Nenalezený sloupec vyvolá StopIteration. Prázdné datum nebo CGM se přeskočí; konečné CGM mg/dl se převede dělením 18. Ostatní neplatné typy mohou vyvolat chybu převodu.

Datum se interpretuje v Asia/Shanghai a převede do UTC. Implementace použije `replace(tzinfo=...)`, takže i případný již existující offset nahradí, nepoužije jej jako autoritu. Standardní tabulka má být místní čas bez pásma. Dostupnost se opět předpokládá v čase měření. Každý soubor dostane samostatnou sériovou identitu senzoru, i když má stejnou osobu; hranice souboru tak může ovlivnit relace následného kontraktu.

Záznam repozitáře uvádí dvě složky Shanghai_T1DM a Shanghai_T2DM a licenci CC BY 4.0. [Původní záznam Figshare](https://figshare.com/articles/dataset/diabetes_datasets_zip/21600933/1) také nabízí historii verzí. Tento loader sám nekontroluje, že mu byla předána právě složka T1DM, ani obsah neporovnává s publikovaným archivem. Řetězec `Figshare-version-5` je pevný štítek kódu. Aktuální soubory identifikuje vypočtený souhrnný hash, nikoli tento štítek samotný.

Souhrnný hash postupně zahrne seřazený název souboru, nulový oddělovač, binární SHA jeho obsahu a konec řádku. Přejmenování souboru tedy mění otisk i při stejných datech. Nevstupují zámkové soubory. Nepřítomnost CGM v jednom sešitu sama nevytvoří prázdnou osobu, ale takový soubor zůstává součástí počtu a otisku vstupů.

## Hledání přesně opakovaných dnů

Obě fingerprintové funkce rozdělí CGM podle `reading.timestamp.date()`. U standardně převedeného Shanghai jde o den UTC, přestože pole výsledku se jmenuje local_date; funkce sama nepoužije subject.timezone_name. U MetaboNet se používá den jeho UTC proxy. Výchozí den potřebuje alespoň 100 bodů. Řidší den se nekontroluje; pravidelný 15minutový den má jen 96 bodů, takže při tomto výchozím nastavení může zcela vypadnout.

Body se řadí časem a ID. Otisk obsahuje celé uplynulé sekundy od prvního bodu a CGM na šest desetinných míst, ne kalendářní datum. Kopie posunutá o celé dny tak zůstane nalezitelná. Současně se může shodovat i stopa s rozdílem pod přesností zaokrouhlení. Čas prvního bodu v rámci dne se do relativního otisku také nepřenáší.

`subject_day_fingerprints` vrací každou způsobilou denní stopu se subjektem, použitým datem a počtem bodů. `exact_cross_study_day_duplicates` seskupí stejné digesty a oznámí jen skupiny zasahující do více datasetových částí subject_key. Opakování uvnitř jedné studie nehlásí jako cross-study kolizi. Počet kolizí je počet různých shodných digestů, nikoli počet všech dvojic nebo duplicitních dnů.

Nenalezená shoda **neprokazuje rozdílné osoby**: neporovnané krátké dny, jinak upravené hodnoty, chybějící vzorky nebo nepřekrývající se období mohou uniknout. Tento limit uvádí přímo výstup auditu.

## Ověření

Dokumentační běh provedl 60 kontrol původního modulu nad novými malými Parquet a XLSX soubory, včetně skutečných knihoven PyArrow a pandas/openpyxl. Ověřil rozdíl null/NaN, výběr a role, časové převody, převzatý neověřený hash, opakované identity, sloupce Excelu a denní duplicity včetně časového posunu a zaokrouhlení. Skutečná kohorta, pacientská data, veřejné archivy a soukromé smlouvy se neotevíraly. Testy dokládají popsané chování adaptéru, nikoli vlastnosti dosud nezkontrolovaného konkrétního datasetu.
