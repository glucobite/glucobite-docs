# Verze, diagnostická hlavička a společné API pomocníky

Osm definic popisuje několik oddělených kontraktů. Registrace rout je doložena v aktuálním main.py. Žádný HTTP požadavek ani nastavení serveru nebyly čteny/spuštěny.

## Dva různé kanály verze

GET /api/v1/version-info vrací čtyři atributy settings přímo. Nemá route-level auth ani vlastní porovnání,response_model,URL validaci či načítání souboru při každém požadavku. AppVersionGate.checkAtStartup jej skutečně volá. Celý mobilní soubor ukazuje nabídku novější verze a samostatnou min-version větev; chování celé appky nelze odvozovat jen ze starého komentáře routeru nebo diagnostické hlavičky.

app_version_from_request se skutečně používá v handlerech chyb 422 a 500. Vyzvedne x-app-version a parse_app_version vrátí omezený text/None; nic neautorizuje. Přijatá hodnota může být podvržená klientem. Převod nejprve provede strip, pak měří 40 znaků; nejde o strop délky nezpracovaného raw. Regex s Unicode číslicemi,jednou až třemi číselnými složkami a volitelným build/suffix není plná SemVer specifikace. Běžné Exception vracejíNone; BaseException není obecně zachycena. Vlastní helper nezapisuje DB,údaj použije caller v logování.

## Stránkovaná obálka a kódy chyb

PaginatedResponse má sedm polí a build jen dopočítá ceil(total/page_size) pro kladné page_size,jinak 0; has_next=page<pages,has_prev=page>1. Neposkytuje dotaz,slice,clamping nebo společný snapshot počtu a položek. Aktivní list routes jídel a událostí omezují HTTPpage>=1,page_size1–100 a předem validují položky na MealRead/MealEventRead; toto omezení není uvnitř helperu nebo přímé invokace.

ErrorResponse je zachovaný model se třemi poli bez nalezeného externího použití. Nesmí být prezentován jako univerzální tvar současných chyb. AppError sdružuje obyčejné třídní řetězcové konstanty, z nichž callery vybírají kódy; není Enum ani Exception. Jejich přehled a zdrojový snímek uvádí [individuální reference](../reference/backend/verze-a-api-pomocnici.md#symbol-97c23143e9788657). Status a JSON tvar určuje služba/handler. Existence konstanty sama nedokládá aktivní feature.

## Inkrementální route since

GET /api/v1/meal-events/since je v main registrován před dynamickou /meal-events/{event_id}. Přijímá timestamp a limit 500/1–2000 s auth/db dependencies. Selectuje uživatele a updated_at>=timestamp,řadí pouze podle updated_at a vrací i smazané události s boolean is_deleted. Uvnitř nemění žádný kurzor nebo ACK. Přímý mobilní literal caller nebyl nalezen v prohledaném mobile/lib.

server_time je awareUTC a vzniká po query; není watermarkem všech změn ani zárukou úplného pullu. Odpověď neobsahuje updated_at položky,nextcursor nebo has_more. Limit může rozdělit shodné updated_at bez id tie-break; inclusive porovnání může opakovat již vydané položky. Naivní vstup route sama nenormalizuje a nepoužívá AwareDatetime. Popis „after“ se musí číst jako skutečné včetně (>=).

[Individuální reference](../reference/backend/verze-a-api-pomocnici.md) obsahuje všech osm vlastních definic; ErrorResponse zůstává explicitně nepoužitý model.

[Technická příručka](README.md) · [Individuální reference](../reference/backend/verze-a-api-pomocnici.md).

<a id="calc-api-pagination-metadata"></a>
## Počet stránek a směrové příznaky

**ID `CALC-API-PAGINATION-METADATA`.** Již vybrané items, celkový total, požadovaná page a page_size; bez zdravotních jednotek.

pages=ceil(total/page_size), pokud page_size>0, jinak 0; has_next=page\<pages a has_prev=page>1. Helper nevytváří dotaz ani neopravuje neplatnou stránku.

Statické odvození: total 0,size 20,page1→pages 0/nextfalse/prevfalse; total 21,size 20,page1→pages 2/nexttrue/prevfalse; stejný total a page3→pages 2/nextfalse/prevtrue. Přímá size 0 se vyhne dělení, není odmítnuta helperem. Tyto příklady jsou ručně odvozené, nikoli nově vykonané testy.

HTTP callery omezují page a page_size samostatně. Přímé volání nemá stejné validační meze. Počet a položky nejsou tímto helperem zajištěny jako společný DB snapshot. Žádné nové vykonané případy; statické příklady se nepřičítají.
