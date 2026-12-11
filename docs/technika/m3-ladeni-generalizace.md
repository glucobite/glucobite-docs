# M3: ladění generalizace ve výzkumném skriptu

Tento výzkumný/provozní nástroj není runtime aplikace. Dokumentace vysvětluje zdrojové kroky a rozhraní; nepřidává experimentální výsledky, serving souhlas ani léčebné doporučení. Osm konkrétních rozhraní a neprovedených příkladů je v [referenci](../reference/backend/m3-ladeni-generalizace.md).

## Pojmy potřebné pro čtení

Nástroj porovnává pět způsobů úpravy předpovědních intervalů. Nevybírá léčbu pro konkrétního člověka. Výstup popisuje, která varianta nejlépe odpovídá pořadí kritérií přímo zapsanému v programu.

| Pojem | Význam v tomto toku |
|---|---|
| Fold | Jedno oddělené kolo vývojového porovnání. |
| Kalibrace | Úprava intervalů pomocí samostatně vybraných vývojových vzorků. |
| Coverage | Podíl sledovaných hodnot uvnitř předpovědního intervalu. |
| OOF | Předpovědi z validačních částí jednotlivých vývojových kol. |
| Holdout | Oddělené vzorky, jejichž použití tento výpočet kontroluje a odmítá. |
| Gate | Sada kontrol vedoucí k internímu výsledku PASS nebo FAIL. |

Externí potvrzování je další krok: popisuje je [skládání externích reportů](m3-slouceni-externich-potvrzeni.md). Vývojová kontrola nad stejnými souhrnnými OOF předpověďmi takové potvrzení nenahrazuje.

## Co skript propojuje

`run(data_root)` podle zdroje připravuje vývojové vzorky a fold manifest, odděluje modelové, kalibrační a validační subjekty a kontroluje vybrané průniky s holdout. Deleguje predikce a rekalibraci a porovnává pět metod. Načítání dat, trénink ani vyhodnocení v tomto přezkumu neproběhly; importované implementace nejsou znovu posuzované algoritmy.

Výběr provádí `min` s původní lambdou `run.lambda#1`, která deleguje na `_selection_key`. Tuple upřednostní preservation gate, fold robustnost a počet foldů v pásmu, další odchylky, finální coverage/šířku a nakonec pořadí `METHODS`. Pásma a prahy skriptu jsou výzkumná pravidla, nikoli cíle pro pacienta.

`_apply_final_profile_sanity` posuzuje dodané vývojové predikce s `adaptive=False` a fixed coverage/nesting. Není to nezávislé externí potvrzení. Reportová pole jako `serving_approved` nebo `personal_data_loaded` jsou zdrojové deklarace; literal hodnoty neprokazují skutečný běh, datové souhlasy ani kvalitu výsledků.

Podrobnosti přijatých servisních závislostí uvádí [reference kalibrace](../reference/backend/model-a-kalibrace.md), [příprava výzkumných vzorků](../reference/backend/model-a-vyzkum.md) a [datové adaptéry](../reference/backend/model-a-data.md). Pomocníci importovaní z `m3_hypo_recalibration.py` měli v této tehdejší revizi pouze deklarovaný kontext. Následný [samostatný výklad osmi pomocníků](m3-rekalibrace-pomocnici.md) popisuje jejich diagnostické agregace a meze; dalších šest jednotek celého skriptu zůstává mimo tento přezkum.

## Příkazové rozhraní a artefakty

Zdroj deklaruje `--data-root` jako povinný `Path` a `--report-json`, `--report-md`, `--manifest` s pevnými výchozími cestami, které se nepřebírají. `main()` serializuje manifest/report a hashe, normalizuje Markdown z CRLF na LF, přidává koncový LF a předává tři jednotlivé zápisy `verified_atomic_write`. Z toho se neodvozuje atomická transakce celé trojice. Nic nebylo spuštěno a tento popis nevytvořil výstupy.

`dev_profile_freeze_verdict` je interní PASS/FAIL. `main()` po dokončení vrací 0; samotný reportový FAIL nepřevádí na nenulový exit kód. Nejde o souhlas s nasazením.

## Meze zdrojového důkazu

Pevné osobní popisky Markdown šablon, hlavička, zdrojové štítky a datové cesty zůstávají neprůhledné. Přesný celý výsledný text nebyl přezkoumán. Běžné JSON klíče, CLI volby, enumy a nutné formátovací operandy mají samostatný dodatek po původním source-first. Historické identity a původní source-first se nepřepisují.

Všech osm příkladů je `NOT_EXECUTED`. Nebyly otevřeny datasetové, reportové, CSV, JSON, account nebo env soubory. Nevzniká tvrzení o kvalitě modelu, generalizaci na jiné kohorty, klinické bezpečnosti, zdrojových právech nebo produkčním použití.
