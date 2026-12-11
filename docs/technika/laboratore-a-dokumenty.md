# Laboratorní výsledky a zdravotní dokumenty

[Rozcestník](../README.md) · [Uživatelský postup](../uzivatel/karta-pacienta.md) · [Devět API operací](../api/laboratore.md) · [Úplná reference serveru](../reference/backend/laboratore.md)

Karta pacienta propojuje dvě samostatné evidence. Laboratorní výsledek je jedno číslo konkrétního markeru s jednotkou, referenčními mezemi a časem odběru. Dokument je celý soubor se základními metadaty. Volitelná vazba dokumentu na jeden výsledek je odkaz; nahrání zprávy samo nepřepíše její obsah do číselných výsledků. Příznak source=doc pouze označuje původ, nepředstavuje provedené OCR.

## Cesta z telefonu na server

LabsPage → LabsRepository → LabsApiClient → /api/v1/labs používá přímé serverové operace. Repository nemá vlastní Drift tabulku ani odloženou frontu. Při výpadku sítě tedy nelze úspěch odvodit z toho, že se formulář zavřel; po chybě je nutné znovu načíst skutečný stav. Vytvoření výsledku ani upload nepoužívají idempotency key. Pokud server uložil data, ale odpověď se ztratila, opakování může vytvořit další řádek.

API klient předává chyby Dio výše. Seznam převádí z pole map; odpověď jiného tvaru vrátí jako prázdný seznam, prvky mimo Map vynechá. Při downloadu očekává bajty a chybějící tělo převede na prázdné pole. Nejde o potvrzení čitelného souboru.

Mobilní formulář vybírá marker z katalogu; při editaci je marker zamčený, ale umí zobrazit uložený neznámý kód. Server naproti tomu přijímá i rozšiřující kód a PATCH dovoluje kód změnit. Nová hodnota předvyplní první položku katalogu. Změna markeru společně nahradí jednotku i meze. Změna jednotky vyprázdní meze patřící jiné jednotce; neprovádí přepočet čísla. Přesná porovnávací pravidla jsou v [kapitole mezí](../medicina/laboratorni-meze.md).

Výběr data v mobilu dovoluje kalendář od roku 2000 do současnosti a posílá vybraný den jako 12:00 UTC. Toto je konvence aplikace, nikoli přesný čas odběru. Server sám nemá toto datumové omezení. Při pozdějším zobrazení v místním pásmu nelze pro všechna světová pásma zaručit stejný kalendářní den.

## Uložená hodnota a výsledek validace

[Tabulka lab_results](data/dokumenty.md#db-lab-results) uchovává hodnotu i meze v běžných dotazovatelných sloupcích. Fernet používaný pro dokumenty tyto číselné sloupce nešifruje. Komentář o ochraně disku není dokladem, že konkrétní nasazení má skutečně zapnuté šifrování úložiště.

Vstup odmítá nekonečna a NaN a vyžaduje čas s pásmem. Neověřuje medicínskou slučitelnost markeru, jednotky, hodnoty a mezí. Například neznámý kód nebo obrácené meze projdou schématem; neznámý kód pouze přidá informační log. Žádná serverová operace automaticky nedosazuje katalogové meze. Klient, který odešle pouze výsledek a jednotku, dostane zpět meze null.

V PATCH vynechání pole zachová hodnotu. Výslovné null vymaže poznámku nebo meze. Stejné null schéma dovolí i u povinných databázových polí, ale zápis pak poruší DB omezení; handler nemá vlastní převod této chyby na validační odpověď. Toto omezení je doloženo původním modelem a izolovaným SQL ověřením (FIND-D3-200). Prázdný PATCH přesto změní updated_at a zapíše audit.

Seznam výsledků je omezen vlastníkem a volitelným přesným kódem. Řadí se časem odběru sestupně, při shodě vyšším ID první. Nemá stránkování ani pevný počet řádků. Smazání je fyzické: uživatelský koš zde není. Při smazání výsledku se jeho dokumentům nastaví linked_lab_id na null a samotné dokumenty zůstanou.

## Příjem a dostupnost dokumentu

[Tabulka medical_documents](data/dokumenty.md#db-medical-documents) uchovává ID vlastníka, druh, zobrazovaný původní název, MIME, velikost, volitelné datum, vazbu na výsledek a serverový file_ref. Soubor ukládá [souborová služba](soubory-a-fotografie.md) pod generovaným názvem jako zašifrované původní bajty. Původní název neurčuje cestu na disku.

Kontroly uploadu probíhají v tomto pořadí:

1. Druh musí být lab_report, discharge, imaging nebo other. Deklarovaný MIME nebo přípona musí umožnit počáteční přijetí.
2. Případné linked_lab_id musí označovat vlastní výsledek. Kontrola proběhne ještě před čtením těla.
3. Přečte se nejvýše 15 MiB + 1 bajt. Přesně 15 MiB je povoleno, větší soubor má 413, prázdný 415.
4. Detekce signatury musí rozpoznat PDF, JPEG, PNG, WebP, HEIC/HEIF nebo TIFF. Rozpoznaná přípona musí odpovídat; deklarovaný typ musí také odpovídat, s výjimkou prázdného typu, octet-stream a vzájemné kompatibility HEIC/HEIF. image/jpg se normalizuje na image/jpeg.
5. Uloží se soubor a teprve potom řádek, audit a commit. Název v metadatech se ořízne na 255 znaků.

Kontrola signatury čte úvodní bajty; nepotvrzuje úplnou správnost celého PDF/obrázku ani neprovádí bezpečnostní nebo obsahovou analýzu dokumentu. Neznámá přípona s platným povoleným MIME a odpovídající signaturou může projít. Rozpoznaná, ale nesprávná přípona se odmítne. Dokumenty nemají automatické zmenšení, konverzi do WebP ani odstranění metadat jako fotografie jídel.

Mobilní upload používá fotoaparát nebo galerii, kvalitu 85 a maximální šířku 2200. Obecný výběr PDF zde není implementován. API klient parametr linked_lab_id umí; aktuální volání z tohoto formuláře ho nepředává.

Stažení nejprve ověří vlastníka. Chybějící blob znamená 404 document_file_missing. MIME se znovu rozpoznává z vrácených bajtů, uložená metadata se pro tuto hlavičku nepovažují za autoritativní. Neznámý obsah dostane application/octet-stream. Odpověď přidá attachment a nosniff, název bezpečně rozdělí na ASCII filename a UTF-8 filename*. Chybný dešifrovací klíč může kvůli přechodnému fallbacku vrátit původní šifrované bajty; podrobnosti uvádí FIND-D3-199 v kapitole souborů.

## Dvě úložiště a částečný úspěch

| Situace | Doložené chování | Důsledek pro opakování |
|---|---|---|
| Upload: chyba flush, auditu nebo commitu | Rollback a pokus odstranit právě vytvořený soubor. | Úklid může sám selhat; není společná atomická transakce. |
| Upload: chyba refresh po commitu | Uložený řádek i soubor zůstávají. | Před dalším POST obnovit seznam. |
| Smazání: chyba souborové operace | 503 document_delete_failed_retry, řádek se nemaže. | Opakování má stále ID, podle kterého soubor najde. |
| Smazání: soubor již chybí | Pokračuje odstranění řádku. | Opraví částečný předchozí úspěch. |
| Smazání: až DB commit selže | Soubor už může být pryč, řádek po rollbacku zůstává. | Seznam metadat může dočasně obsahovat nedostupný soubor. |
| Opakování již dokončeného smazání | 404 vlastní řádek nenalezen. | Nejde o další dostupnou kopii. |

## Vlastník, souhlas a audit

Všech devět operací vyžaduje přihlášení. Osm datových operací má také bránu labs_docs_processing; její skutečné blokování závisí na [konfiguraci souhlasů](souhlasy.md). Starý komentář NON-ENFORCING nelze použít jako důkaz aktuálního nastavení serveru. Veškeré datové SQL filtruje current_user.id a detail současně ID i vlastníka; cizí a neexistující ID mají stejnou 404.

Čtení výsledků, metadat a stažení zapisuje labs.read. Změny zapisují labs.write. Audit routeru dostává kód markeru, názvy změněných polí, počty, druh a velikost, nikoli číslo výsledku nebo obsah souboru. Z toho plyne, že i zdánlivě čtecí datová operace potřebuje úspěšný zápis a commit auditu. Statický katalog audit nemá.

## Doložení

Úplně přečteny backend/routers/labs.py, utils/lab_catalog.py a oba ORM modely, mobilní API klient a repository; celá mobilní obrazovka s formuláři a callbacky. [89 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-laboratore) použilo původní schémata, handlerová těla a ORM na smyšlené RAM SQLite se zapnutými cizími klíči. Souborové úložiště, audit, IP a auth/consent byly nahrazeny. Šifrování má [oddělené ověření](../vyvoj/overeni-dokumentace.md#overeni-uloziste-souboru). Mobilní vrstvu doplňuje [63 izolovaných kontrol](../vyvoj/overeni-dokumentace.md#overeni-laboratore-dart) původního klienta/repository s náhradou sítě a vybraných těles formuláře s náhradními controllery. Úplnou referenci tvoří [24 klientských karet](../reference/mobile/laboratore-klient.md) a [92 karet obrazovky](../reference/mobile/laboratore-obrazovka.md). Nejde o telefonní, HTTP, PostgreSQL ani klinickou přejímku.

## Přesnost při úpravě a obnova seznamu

Formulář předvyplňuje hodnotu i obě meze přes _fmtNum, který používá nejvýše dvě desetinná místa bez ohledu na decimals v katalogu. Původní hodnota 6,1234 a meze 1,2345 / 9,8765 tak při opětovném uložení odejdou jako 6,12 a 1,23 / 9,88, i když se čísla ručně nezměnila. Serverový PATCH tato předaná čísla skutečně nahrazuje. FIND-D3-201 je doložen původními initState a _submit v izolovaném Dartu; reálný telefon tím otestován není.

Volitelné mezní pole nemá vlastní číselný validator. Neplatný text, například 1..2, se v _parse změní na null a odesláním mez vymaže. Rovněž prázdná poznámka se odesílá jako null.

_loadAll načítá katalog, hodnoty a dokumenty postupně a nový společný stav ukáže až po všech třech úspěších. _reloadResults a _reloadDocuments chybu oznámí a zachovají starý seznam, ale nevyhodí ji dál. Proto může po uploadu následovat hlášení Dokument nahrán. i tehdy, když selhala následná obnova metadat. Funkce mají kontroly mounted, ale tento modul nepoužívá vlastní generační token pro pořadí odpovědí; souběh a změna účtu nebyly při tvorbě dokumentace vykonány.

## Souhrn ze dvou evidencí

Hodnoty v LabsPage mají samostatný čtecí souhrn nejnovějšího HbA1c. Porovná laboratorní řádky hba1c s Hba1cDao.getLatest v telefonu, mezi zdroji podle místního dne se shodou ve prospěch laboratoře. Nepřevádí jednotky a neslučuje tabulky. [Úplný průchod](hba1c-souhrn.md) rozlišuje profilovou chybu, skutečně prázdná data, neodeslaný místní bod a vazbu na úspěšné serverové načtení.
