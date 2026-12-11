# M3: jak se skládají externí potvrzení

[Technická příručka](README.md) · [Osm funkcí](../reference/backend/m3-slouceni-externich-potvrzeni.md) · [Kalibrace M3](../medicina/model-a-kalibrace.md) · [Výzkumné brány Modelu A](../medicina/model-a-vyzkum.md)

Skript `backend/scripts/m3_hypo_generalization_merge.py` patří k offline výzkumnému a provoznímu zpracování. Spojuje vývojový report a čtyři externí komponenty do společného reportu, manifestu, Markdownu a SVG. Nepřipravuje novou dávku inzulinu a sám nepovoluje M4, M5 ani produkční zobrazení. Tato kapitola vysvětluje současný zdroj přečtený 5. listopadu 2026; žádná kohorta, vstupní report, skript ani model nebyl pro dokumentaci spuštěn.

## Vstupní role a hranice

Vývojový report musí hlásit zmrazený profil a projít vymezenými guardy. Čtyři komponenty mají zastupovat `DCLP3`, `DCLP5`, `Flair` a `IOBP2`. `ShanghaiT1DM-direct` je zvláštní doplňkový výsledek, který se nepočítá mezi tyto čtyři potvrzující studie. Očekávané názvy jsou zdrojová politika tohoto nástroje; nejsou novým odborným schválením dat nebo osob.

`compose` skutečně deleguje načtení externích dat, pokud jej někdo vyvolá. Nejde tedy pouze o spojení několika řetězců JSON. Dokumentační čtení se omezilo na zdroj a přijaté otisky závislostí; žádné skutečné studie ani obsah souborů s výsledky se neotevíraly.

Typy `Mapping` a `Sequence` samy nepřidávají validaci. Převážná část struktury se čte přímými klíči. Chybějící údaj proto často znamená chybu, nikoli prázdný výsledek nebo nulu. Vlastní funkce i konkrétní neprovedené příklady jsou rozepsány v [referenci](../reference/backend/m3-slouceni-externich-potvrzeni.md).

<a id="argumenty-a-vystupy"></a>

## Argumenty a výstupy

`main()` nepřijímá Python parametry; argumenty získává přes `argparse`. Každá cesta se převádí na `Path`. Tabulka popisuje rozhraní, není pokynem spouštět skript nad skutečnými daty.

| Argument | Povinnost / výchozí hodnota | Úloha |
|---|---|---|
| `--external-data-root` | Povinný | Kořen Parquet a podcesty Shanghai. |
| `--dev-report` | Povinný | JSON vývojového reportu. |
| `--dev-manifest` | Povinný | JSON vývojového manifestu. |
| `--component-json` | Povinné čtyři cesty přes `nargs=4` | Čtyři reporty. |
| `--component-manifest` | Povinné čtyři cesty přes `nargs=4` | Čtyři manifesty, pozice musí odpovídat reportům. |
| `--report-json` | `docs/M3-HYPO-GENERALIZACE-EXTERNAL-VYSTUP.json` pod odvozeným kořenem repozitáře | Výsledný JSON. |
| `--report-md` | `docs/M3-HYPO-GENERALIZACE-EXTERNAL-VYSTUP.md` | Čitelná zpráva. |
| `--manifest` | `docs/M3-HYPO-GENERALIZACE-EXTERNAL-MANIFEST.json` | Souborový manifest. |
| `--calibration-svg` | `docs/M3-HYPO-GENERALIZACE-EXTERNAL-CALIBRATION.svg` | Grafický payload delegovaného rendereru. |

Kořen je `Path(__file__).resolve().parents[2]`, nezávisle na aktuální pracovní složce. Výchozí cesty nejsou důkaz existence nebo aktuálnosti artefaktů. Tělo zde zvlášť nezakazuje, aby si volající zadal kolidující výstupní cesty. Markdown používá pevný název SVG odkazu; změna `--calibration-svg` sama nepřepíše tento text.

## Kontroly před skládáním

| Kontrola | Co zdroj skutečně vyžaduje | Co z toho samo neplyne |
|---|---|---|
| Počet komponent | Čtyři reporty a stejně manifestů. | Správné spárování při nesprávném pořadí cest. |
| Vývojová brána | `dev_profile_freeze_verdict == "PASS"`; tři vymezené příznaky musejí být falsey. | Striktní booleany nebo nezávislé potvrzení historie ladění. |
| Identita komponenty | Jeden jiný klíč než `ShanghaiT1DM-direct`; celá čtveřice přesně odpovídá očekávané. | Validace všech vnitřních polí. |
| Profil | Celý `frozen_recalibration_profile` shodný; jeho `source_report_sha256` odpovídá raw dev reportu. | Nový fit, opakované klinické hodnocení nebo schválení modelu. |
| Datový inventář | Komponentní `file_sha256` stejný a později stejný jako nově delegovaně inventarizovaný Parquet. | Kompletní obsahová validace každého manifestu. |
| Přispívající subjekty | `contributing_subject_count` je `int`, výslovně není `bool` a je nejméně 8. | Že zobrazený `selected_subject_count` je tentýž počet. |
| Podpora subjektů | Přesná verze importované `SUBJECT_SUPPORT_VERSION`, v přečteném zdroji `evaluated-subjects-v2`. | Nové prověření celého importovaného builderu. |
| Adaptivní přizpůsobení | Vymezené příznaky použití externích outcome nebo adaptivní rekalibrace jsou falsey. | Automatické prokázání všech ostatních guardrails vět. |

Vývojový manifest se parsuje a hashují se jeho raw bytes. Jeho parsovaný obsah se dál významově neporovnává. Hlubokou kopií prvního komponentního reportu vzniká základ společného reportu. „První“ znamená první po seřazení studií, nikoli první argument CLI. Výsledek Shanghai a jeho výběr se přebírají z této jediné komponenty; ostatní kopie Shanghai se navzájem neporovnávají.

## Od prošlých studií ke skupinám

Nejprve se sestaví seřazený seznam studií s truthy `external_dataset_passed`. Tento příznak není v tomto kroku omezen na striktní boolean. Merger nepřepočítává jejich intervaly, coverage ani bootstrap. Kalibrace a její matematika zůstávají u [existujícího algoritmu](../medicina/model-a-kalibrace.md).

Skript pak znovu načte vybrané subjekty čtyř studií, získá denní otisky s `minimum_points=80` a doplní ke každému `confirmation_study`. Otisky Shanghai přidá bez tohoto potvrzujícího označení. Delegovaný audit duplicit je samostatný výstup; vlastní přepočet brány zajišťuje `_independent_confirmation_groups`.

Vlastní helper zakládá komponenty ze všech čtyř očekávaných studií. Shodný otisk alespoň ve dvou z nich spojí celé skupiny. Spojení je transitivní: jestliže A sdílí den s B a B s C, vznikne jedna skupina A/B/C. Až potom se z každé skupiny nechají jen prošlé studie. Neprošlá B tedy může snížit počet potvrzení A a C. Prázdné průniky se vyřadí.

| Pole konečné brány | Význam |
|---|---|
| `passing_external_studies` | Původní seznam jednotlivých raw PASS studií. |
| `raw_passing_external_study_count` | Počet těchto jednotlivých studií. |
| `independent_confirmation_groups` | Seřazené neprázdné skupiny po známých překryvech a průniku s PASS. |
| `passing_external_study_count` | Po přepsání brány počet skupin, nikoli původní počet studií. |
| `real_external_passed` | Alespoň dvě takové skupiny. |
| `verdict` | `GO` při splněné skupinové i předchozí vývojové freeze podmínce, jinak `NO_GO`. |
| `m4_m5_authorized` | Stále `False`. |

V pevné větě `rule` jsou uvedeny alespoň dva nezávislé potvrzující zdroje, nejméně osm deterministicky vybraných subjektů, spodní 95% CI mez zlepšení rapid metriky alespoň 10 %, nejméně 20 rapid bloků, coverage pro 80% interval v pásmu 75–85 % ve všech třech zónách, pro 50% interval 40–60 %, pro 90% interval 85–95 % a žádné crossing/nesting porušení. To je obsah zapsaného pravidla; tato funkce uvedené metriky ani jejich intervaly znovu nevypočítává a tento text není odborná aprobace.

Pro očekávané studie se dispozice přepíše na `evaluated_confirmatory_v13`; pro `Loop` na `eligible_not_selected_in_frozen_v13_panel`. To je označení ve výsledku, nikoli nové měření jiné studie.

Úvodní brána se v `compose` později přepíše skupinovým výsledkem. Nulový známý průnik dnů není důkaz nezávislosti osob. Toto pravidlo omezuje dvojí započtení známých shod; není obecnou klinickou definicí nezávislé populace.

**Ručně odvozený případ — NOT_EXECUTED:** dvě raw PASS studie spojené přes třetí neprošlou studii vytvoří jen jednu potvrzující skupinu. Zůstane seznam dvou raw PASS názvů, ale skupinový počet je jedna a konečný verdikt `NO_GO`. Žádné denní otisky ani datové soubory se pro příklad nevytvářely.

## Tři různé významy otisků

1. `_sha` hash rovnou z dodaných bytes doplní o prefix `sha256:`. Používá se pro původní reporty a manifesty; i jiný konec řádku je jiný byte vstup.
2. `manifest_content_sha256` vzniká bez starého stejnojmenného pole přes `json.dumps` se seřazenými klíči, kompaktními oddělovači a výchozím `ensure_ascii=True`; poté UTF-8 bez LF a prefix `sha256:`. Tento obsahový otisk se uloží i jako `report.external_manifest_sha256`.
3. `main` serializuje hotový manifest přes přijaté `canonical_json` a hash těchto souborových bytes přes `sha256_hex` vloží do `report.manifest_artifact_sha256`. Teprve poté vytvoří reportový JSON a jeho souborový hash. Nejde o totéž co obsahový manifest hash.

Tyto role nejsou zaměnitelné. Merger také zaznamenává raw otisky komponent, nikoli jen jejich jména. Samotný otisk nic nevypovídá o odborné, právní nebo klinické správnosti obsahu.

## Co je zapsaná šablona a co provedená kontrola

`REPORT_VERSION`, `MANIFEST_VERSION`, `INDEPENDENCE_VERSION` a čtveřice studií jsou pevné zdrojové deklarace. `RUN_DATE` má hodnotu `2026-07-17`; renderer nezjišťuje aktuální čas. Zobrazení tohoto data není nový doklad běhu.

`evaluation_design`, část `guardrails`, invarianty manifestu i rozsáhlé odstavce Markdownu obsahují pevné příběhy o výběru, pokusech, dřívější kompatibilitní chybě, opakovatelnosti, ladění, soukromí, přípustnosti dat a serving/produkčním stavu. Kód jejich zapsáním tyto události sám neověřuje. Například statický výběrový text o prvních osmi subjektech je třeba odlišit od skutečně použitých `selected_subject_ids` převzatých z komponent. Počet předchozích opakování není čten z doloženého provozního deníku.

Studijní Markdown tabulka používá `selected_subject_count`, zatímco vstupní guard ověřuje `contributing_subject_count`. Úvodní slovní počet „studií“ vychází z počtu skupin. Tyto rozdíly jsou popisem současného zdroje, nikoli novou výzkumnou nebo klinickou interpretací.

`_fmt` rozlišuje `None` a nulu, provádí float převod a tři desetinná místa. Nefiltruje nekonečné hodnoty a nevynucuje procentní meze. `_coverage_triplet` pouze vkládá již vypočtené coverage v pořadí overall, rapid change, hypo observed. Nevhodná data mohou selhat při přístupu nebo formátování; nemají automatickou náhradu nulou. Markdownová pole se samostatně neescapují.

## Pořadí výstupů a neúspěch

`main` nejprve vytvoří manifest payload, report payload, Markdown payload a SVG payload. Pokud příprava některého z nich selže, žádný ze čtyř následných výstupních zápisů se ještě nezačal. Vstupy už ale mohly být čteny.

Pak postupně volá `verified_atomic_write` pro manifest, report JSON, Markdown a SVG. Převzatá atomická vlastnost jednoho cíle neznamená transakci nad čtyřmi soubory. Při selhání pozdějšího zápisu mohou zůstat předchozí dokončené artefakty; vlastní orchestrace je nemaže a neopakuje. Souběh dvou procesů tato funkce samostatně nezamyká.

Teprve po všech zápisech vytiskne souhrn s verdiktem, raw seznamem prošlých studií a dvěma souborovými SHA. Úspěšná cesta vrací `0` i při `NO_GO`. Automatický volající proto nemůže zaměnit návratový kód za splněnou výzkumnou bránu. Bez vlastního catch se dále šíří chyby čtení, JSON, schématu, guardů, rendereru a zápisu; vestavěné argumentové chyby řeší `argparse` svým `SystemExit`.

## Rozsah doložení

Vlastněných je osm funkcí v [referenci](../reference/backend/m3-slouceni-externich-potvrzeni.md), s konkrétním neprovedeným příkladem každé. Vstup modulu volající `main` je omezený kontext, nikoli devátá vlastní funkce. Přijaté adaptéry a artefaktové helpery byly převzaty přes stejné zdrojové otisky, bez nové kontroly jejich algoritmů. Testové importy jsou pouze lokátory použití, ne nově provedené testy.

Tento source-only rozbor nedokládá skutečný výzkumný průchod, aktuální data, numerickou validaci, anonymizaci, práva k datům, klinickou aprobaci, nasazení ani běh mobilního UI. Doložené je chování přečtené implementace a její přesně vymezené závislosti.
