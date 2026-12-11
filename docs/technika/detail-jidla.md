# Detail katalogového jídla

[Technika](README.md) · [Uživatelský průchod](../uzivatel/detail-jidla.md) · [Reference 100 symbolů](../reference/mobile/detail-jidla.md) · [Katalog a kategorie](katalog-a-kategorie.md)

FoodDetailPage propojuje tři odlišné zdroje: místní katalog a jeho změnovou frontu, přímo čtenou serverovou deklaraci pozdního vzestupu a místní historii událostí. Identita katalogu je lokální mealId; serverová karta používá zvlášť MealsTableData.serverId. Tyto identifikátory nejsou zaměnitelné.

Tento celý modul má 100 významových karet. Původní vybrané řídicí metody prošly 74 izolovanými kontrolami; původní serverové validační třídy dalších 19. Vizuální metody byly přečteny bez Flutter renderu. Snímek a dostupnost se řídí [evidencí vydání](../zmeny/vydani.md).

## Vstup a vlastnictví stavu

Katalog otevírá FoodDetailPage přes imperativní navigaci s lokálním ID. Rodičovský State vlastní kopii jídla, fotografickou cestu, hlavní i výživové textové kontroléry, kategorii, oblíbenost a příznak změny. Samostatné child stavy vlastní serverový pohled a načtenou historii.

~~~mermaid
sequenceDiagram
  participant U as Uživatel
  participant P as FoodDetailPage
  participant L as Místní katalog
  participant Q as Helper a změnová fronta
  participant S as SyncService
  participant B as Backend
  U->>P: Otevřít lokální mealId
  P->>L: getById a místní fotografie
  L-->>P: Editor jídla
  P->>P: Jednorázová kontrola rozdílu se serverem
  U->>P: Uložit změnu katalogu
  P->>Q: Úplný companion a lokální ID
  Q-->>P: Dokončen místní ukládací krok
  P->>S: Spuštění synchronizace bez čekání
  P-->>U: Uloženo
  P->>L: Opětovné načtení editoru
  S->>B: Přenos fronty, pokud je možný
~~~

Dokončení synchronizace běží nezávisle na hlášce a opětovném načtení editoru. Hláška nepotvrzuje dokončení sítě. Žádná z těchto operací nevytváří skutečně snědenou událost ani podanou dávku.

## Načtení a rozdíl vůči serveru

_load čeká nejprve na DAO a potom na FoodPhotoService.getPhotoPath; fotografii čte i při nenalezeném jídle. Teprve po obou výsledcích a mounted kontrole naplní stav. Čtyři hlavní texty a všech pět maker přepíše z načtené položky. Porce/sacharidy používají toString, makra textMakra. Dirty se samotným načtením neruší.

Null jídlo ukáže „Jídlo nenalezeno“. Výjimka při DAO nebo fotografii ale nemá vlastní catch a může ponechat spinner. To jsou odlišné větve, nikoli stejný prázdný stav (FIND-D3-383).

_zeptatNaRozdilSeServerem kontroluje existenci jídla, mounted a flag. Flag nastaví před await katalogového dialogu omezeného na tuto položku. Po kladném rozhodnutí znovu načte data. K dalšímu dotazu ve stejném State už nedojde ani po výjimce nebo zrušení dialogu; algoritmus řešení rozdílů má [samostatný kontext katalogu](katalog-a-kategorie.md).

## Validace a hlavní uložení

Každá editace zavolá _markDirty a překreslí validaci; nezjišťuje se shoda s původní hodnotou. _vstupyPlatne zahrnuje pouze porci, sacharidy a pětici maker. Nezahrnuje jméno. _save proto navíc trimuje název a při prázdném tiše skončí. Tlačítko přitom může působit jako dostupné.

| Údaj | Kontrola v detailu | Další serverová podmínka |
|---|---|---|
| Název | Po trim neprázdný až v _save | 2–255 znaků |
| Výchozí množství | Kladné konečné číslo | 0,01–2000 včetně |
| Jednotka | Trim; prázdné nahradí ks | 1–50 znaků |
| Sacharidy | Prázdné nebo nezáporné číslo | Nejvýše 2000 g a osobní strop |
| Pět výživových polí | [Sdílené meze](cisla-a-vyzivovy-formular.md) | Odpovídající jednotlivé schema meze |

Izolovaný běh doložil předání porce 0,001 i 2001 a sacharidů 2001 do ukládacího helperu. Původní MealUpdate je samostatně odmítl. Testy neodesílaly skutečný API požadavek; prokazují nesoulad validačních vrstev (FIND-D3-377). MealService má navíc kontrolu osobního stropu sacharidů, při chybějící hodnotě profilu 500 g; samotná stránka ji nenačítá. Tento strop je pravidlo softwaru, nikoli individuální doporučení.

Companion obsahuje název, nullable kategorii, porci/jednotku, oblíbenost, nullable sacharidy, všech pět nullable maker a lokální DateTime.now. Neznámé makro se tedy předává výslovně, ne jako vynechaná změna. ulozitJidloKatalogu deleguje na [uložení a potvrzení AI původu](potvrzeni-ai-hodnot.md); zde nevzniká další transakční obal.

Po dokončení helperu se případně spustí registrovaný SyncService, jehož chybu zachytí pouze debugPrint. Při mounted se vypne dirty, zobrazí Uloženo na dvě sekundy a znovu načte katalog. Chyba helperu propaguje bez vlastní obsluhy; chyba následného reload může nastat až po hlášce.

Metoda nemá busy guard. Dvě volání mohou předat dvě úpravy; pozdní odpověď a reload mohou přepsat novější editaci a vypnout její dirty. Obě větve byly vyvolány řízenými Future (FIND-D3-378). Stránka nemá vlastní potvrzovací ochranu odchodu. Mounted chrání část dokončení UI, nenahrazuje zámek ani kontrolu generace účtu.

## Fotografie je samostatná operace

_changePhoto nabízí camera/gallery a remove, pokud existuje cesta. Zrušení panelu nic nemění. Nenull cesta vrácená FoodPhotoService.pickAndSave se nejprve pokusí zapsat do fotografické fronty a potom se zobrazí. Chyby fronty jsou v _enqueueCatalogPhotoUpload potlačené; chybějící registrace služby je rovněž tichá. „Zařadí do fronty“ proto není bezpodmínečná záruka.

_removePhoto nejprve čeká na lokální odstranění mimo catch. Potom zkusí registrovat serverové odstranění, jehož chybu potlačí, a při mounted nastaví cestu null. Dlouhé podržení fotografie vede rovnou na tuto metodu, bez potvrzovacího dialogu. Ve větvi remove v _changePhoto není mazání uvnitř catch pro fotografický picker.

Tyto operace nespouštějí okamžitý sync a nemění dirty hlavního formuláře. Hlavní Uložit je tedy pro fotografii irelevantní. Trvalé katalogové fotografie, fotografie událostí a jejich fronty jsou podrobně v [souborovém úložišti](soubory-a-fotografie.md). Nejde o dočasnou přílohu asistenta.

_PhotoCircle používá FileImage při nenull cestě a zástupnou ikonu pouze při null. Nenull poškozený soubor nemá vlastní handler. Stejně miniatura události nemá errorBuilder pro chybu dekódování; Future bez cesty naproti tomu zobrazí ikonu hodin.

## Potvrzení AI hodnot

AI pruh se vkládá podle uloženého source přes jeZdrojAi. Jeho tlačítko je při dirty nedostupné a vysvětluje potřebu nejprve uložit. _potvrditHodnotyAi sama tento guard znovu nekontroluje a nemá busy flag.

Po výslovném ano v dialogu a mounted zavolá helper potvrzení, při false výsledku skončí, jinak spustí sync bez čekání, ukáže potvrzení a obnoví data. Transakční a synchronizační meze jsou v [samostatném výkladu](potvrzeni-ai-hodnot.md). Při tvorbě dokumentace se vizuální část AI potvrzení kontrolovala čtením; dřívější kontrola jeho datového helperu se do zdejších 93 kontrol znovu nezapočítává.

## Serverová karta pozdního vzestupu

Karta vzniká pouze při nenull serverId; kód v tomto místě neověřuje >0. GET nepředává portions ani vlastní timeout. Úspěch obnoví view a editor, jakákoli zachycená chyba nastaví failed a skryje celou kartu. Na stránce není samostatná chyba nebo retry. Absence karty proto není negativní výsledek detekce.

_syncControllers určuje přepínač z declared.hasSecondRise??detected a čas nezávisle z declared.delayMin??suggestedDelayMin. Ruční false může mít v kontroléru doplněný čas, ačkoli textové pole je skryté. Vlastní [mobilní model a klient](pozdni-vzestup-mobilni-kontrakt.md) uchovávají měření a deklaraci odděleně.

_saveEdit používá int.tryParse(trim). Neplatný nebo desetinný text se mění na null bez chyby. Při true se odešle výsledek, při false vždy null. Serverové schéma přijímá null, ale číselný čas jen 20–300 minut. Kontroly prokázaly abc/60,5→null a -1/19/301 předané serveru; původní schéma číselné hodnoty mimo rozsah odmítlo (FIND-D3-379).

_save je přímý PUT. Po úspěchu nahradí celý view, vypne saving/editing a přepíše kontroléry, potom zobrazí Uloženo. Po chybě zruší pouze saving a zobrazí obecnou chybu; view a rozepsaný editor zachová. Není zde lokální fronta. Chyba odpovědi se nemůže vydávat za důkaz neprovedeného serverového commitu.

Akce a přepínač jsou během saving vypnuté, textové pole minut však ne. Pozdní odpověď přepíše i minuty zadané během čekání; prokázáno řízeným Future (FIND-D3-380). Samotná metoda nemá guard dvojího zavolání ani ochranu identity účtu.

## Vysvětlení stavu a rozhodnutí uživatele

Zdrojový štítek je vyžádán jen při view.detected. Podporuje declared/detected/both; neznámý kód nezobrazí. _conversation má následující větve:

| Status | Obsah |
|---|---|
| agreement | Zelená věta pouze při známém měřeném čase |
| declared_only | Informační věta o zatím platném ručním zadání |
| conflict_timing | Oba časy, jsou-li známé, jinak obecná věta o nezjištěném jevu |
| conflict_presence | Věta podle measured.detected, při chybějícím měření false |
| Ostatní | Bez boxu rozhovoru |

Akce vznikají pouze při needsUserDecision. Nechat moje pošle uloženou deklaraci, Přijmout naměřené měřenou přítomnost a čas; obě acknowledge=true. Clear pošle hasSecondRise=null bez potvrzení měření. Tlačítka sama neprovádějí výpočet dávky.

_transparencyText dává přednost measured.detected spolu s nenull frequency, a to i když je frequency prázdná. Potom následuje protocolsNeeded>0 a věta počet/minimum, jinak počet/protokoly s druhou dávkou/occurrencesNeeded. Pole reason se k volbě větve nepoužívá. Význam serverových čísel a vlastní heuristiky patří do [medicínské karty](../medicina/druha-davka.md).

## Historie a kategorie

_HistoryCardState vytvoří _future pouze v initState. Dotaz bere posledních 500 jídelních událostí celkem, pak původní helper vyskytyJidlaVcetneNazvu vytvoří nejprve skupinu podle identity, potom skupinu podle názvu. Každá skupina má vlastní sestupné časové pořadí. Detaily shody místního/negativně označeného serverového ID a názvu uvádí [reference historie](../reference/mobile/historie-jidla.md).

Při zachovaném State se změnou rodičovského meal nevolá nový dotaz, chybí didUpdateWidget. Ani návrat z MealOccurrencePage automaticky neobnoví historii. Syntetická změna widget.meal ponechala identickou Future i staré názvové shody (FIND-D3-381). Nové otevření celého detailu vytvoří nový stav.

FutureBuilder nerozlišuje hasError. Po dokončení použije data??[], takže chyba DAO bez dat dostane text „Zatím žádné výskyty“ (FIND-D3-382). Funkční test doložil propagaci DAO chyby, samotná výsledná vizuální větev byla přečtena; nejde o vykonaný render.

_OccurrenceRow převádí pouze UTC DateTime do místní zóny, datum skládá pevně den.měsíc.rok a čas HH:mm. Poznámku připojí bez trim, porci vypíše toString. Řádek naviguje přes běžný Navigator.push na sdílený detail události. _OccurrenceLeading používá serverové ID události pro vlastní fotografickou cache a může dotaz opakovat při build.

_CategorySelector čte watchAll kategorií. Chyba bez dat a skutečně prázdný seznam se obě projeví úvodní nápovědou. Volba předá nullable místní ID a označí hlavní editor dirty; žádná serverová kategorie se tím nevytváří.

## Rozsah kontroly

74 Dart kontrol spustilo vybrané původní metody s explicitním paměťovým State, kontroléry, DAO, fotografickou službou, synchronizací, deklarací a ukládacím helperem. Původní číselné/výživové validátory, model pozdního vzestupu a helper historie byly skutečné. Testy proto dokládají řízení stránky a předávaná data; nenahrazují prověření reálného Driftu, fronty, nativní fotografie nebo HTTP.

19 Python kontrol spustilo původní AST třídy MealUpdate, SecondRiseDeclarationUpdate a FiniteFloatModel s instalovaným Pydantic a původními katalogovými konstantami. Nenačítaly databázi, routery ani servisní konfiguraci. Ověřily validační hranice, nikoli celý serverový průchod.

Vizuální stavové větve, callbacky panelu fotografie, potvrzovacího dialogu a rozporu byly ověřeny proti zdroji. Skutečný telefon, systémová oprávnění, síťová obnova, render a klinické použití čekají na samostatné převzetí. Všechny nálezy byly zapsány bez změny aplikace.
