# Fotografie, dokumenty a jejich souborové uložení

[Migrace 0087 a návrat schématu](migrace-puvodu-souhlasu-fotek-a-davek.md) oddělují DB vazbu fotografie katalogu od fyzického souboru. Znovupřidání sloupce staré soubory automaticky nenapojí.

[Technická příručka](README.md) · [Fotografie pro uživatele](../uzivatel/fotografie.md) · [Zdravotní dokumenty](../uzivatel/karta-pacienta.md) · [Obnova](../provoz/obnova.md) · [Reference](../reference/backend/uloziste-souboru.md)

GlucoBite uchovává souborový obsah odděleně od databázových metadat. V databázi je například příznak fotografie nebo file_ref dokumentu, zatímco soubor leží pod nakonfigurovaným upload_dir. Samotný řádek s odkazem proto nedokazuje, že soubor existuje a jde rozšifrovat.

## Tři různé prostory

| Obsah | Relativní cesta | Databázová vazba |
|---|---|---|
| Fotografie snědeného jídla | user_id/event_id.webp | meal_events.photo_path |
| Fotografie katalogové předlohy | user_id/meals/meal_id.webp | meals.photo_path |
| Zdravotní dokument | user_id/medical_docs/UUID.enc | medical_documents.file_ref |

Číselná ID se v cestách převádějí přes int. Pro dokument vzniká nové UUID na serveru. Klientský původní název fotografie neurčuje cílovou cestu. Při čtení dokumentu se z reference použije jen basename a ověří se společný adresář. To je ochrana odvození cesty, nikoli náhrada ověření vlastníka v routeru.

## Co se stane s obrázkem

Pillow otevře obsah, převede aktuální obraz na RGB a zmenší jej tak, aby delší strana nepřekročila 1024 pixelů. Menší obraz nezvětšuje. Ukládá WebP s kvalitou 82 a nastavením method=4, nejprve do paměti. Nový soubor neobsahuje původní EXIF. Tato cesta ale sama nepoužívá korekci orientace podle EXIF a převodem na RGB neponechává průhlednost; z animace nezachovává celý pohyb.

Katalogový router ještě před dekódováním požaduje podpis JPEG, PNG nebo WebP. Router fotografie historické události tuto samostatnou bránu nevolá a přijatelnost dále určuje dekodér. Syntetický GIF například dekodér převede, ale katalogová brána jej odmítne. Z toho nelze odvozovat, že mobilní výběr nabízí všechny formáty podporované knihovnou.

Magic bytes jsou krátká hlavička, nikoli kontrola celého souboru. Samotný prefix JPEG projde rozpoznáním, ale poškozené tělo následně odmítne Pillow. Limit 10 MiB patří routerům; úložiště samo velikost příchozího těla neomezuje. Volání synchronních souborových funkcí se z asynchronních handlerů přesouvá do vedlejšího vlákna.

## Šifrování a skutečný výsledek čtení

Hotové WebP bajty se před zápisem šifrují přes field_crypto. Zdravotní dokument se šifruje celý ve svém původním formátu: například PDF zůstane uvnitř šifrovaného obalu přesně původním PDF. Tato dokumentová cesta neodstraňuje vnitřní metadata obsahu. Šifrování používá nastavený datový klíč a jeho konfigurační fallbacky, popsané v [konfiguraci](../instalace/konfigurace-backendu.md).

Bez použitelného klíče nový zápis selže před otevřením cílového souboru. Čtení používá přechodný režim pro starší nešifrované soubory: při chybě dešifrování vrátí původní bajty. Stejné chování nastane i u skutečně šifrovaného souboru čteného jiným klíčem. Vrácené bajty tedy mohou být nerozšifrovaným tokenem.

Fotografický router po tomto návratu nepokládá nový dotaz dekodéru a odpověď označuje image/webp. Dokumentový router znovu rozpoznává formát a neznámé bajty označí application/octet-stream. Při provozním ověření obnovy proto nestačí samotný HTTP 200 nebo nepřítomnost výjimky; známý testovací obsah musí jít skutečně zobrazit či porovnat.

## Chyby a přepisování

Neplatný obrázek při dekódování, zmenšení nebo konverzi se převádí na InvalidPhotoError a router jej vrací jako 415. MemoryError zůstává chybou prostředí; šifrování a zápis jsou mimo blok obrázkových chyb. Chybějící Pillow taktéž není klasifikováno jako vadná fotografie. Routery fotografie chybu samotného ukládání kromě InvalidPhotoError převádějí na 503.

Fotografický soubor stejného jídla se otevírá přímo v režimu wb. Zápis nepoužívá dočasný soubor s atomickým přejmenováním. Poškození či chyba během zápisu tedy nemusí zachovat předchozí obraz, i když chyba šifrování před zápisem starý soubor ponechá. Odpovědnost za přenos a další pokus má klientská fronta.

Soubor a databázová cesta nejsou jednou transakcí. U fotografií uložení souboru předchází databázovému photo_path. Zdravotní dokumentový upload při chybě flush, auditu nebo commitu provádí rollback a pokouší se nově uložený soubor odstranit; selhání samotné kompenzace je další možná chyba. Pozdější refresh po commitu už není součástí tohoto bloku.

## Mazání

Souborové delete helpery vracejí True při odstranění a False, pokud soubor již chybí. Jiné chyby propouštějí volajícímu. Samy nemění databázové řádky. Smazání katalogové fotografie provede nejprve soubor a poté vyprázdní photo_path. Smazání zdravotního dokumentu provede nejprve soubor a teprve poté metadata; při chybě úložiště se metadata ponechají a požadavek lze opakovat.

Logické smazání události jídla není přímé volání delete_meal_photo. Stejně tak smazání katalogové předlohy není automatické fyzické smazání její fotografie. Provozní životní cyklus a záloha musí řešit soubory zvlášť; o jejich odstranění nelze rozhodnout jen podle zmizení položky v seznamu.

## Rozsah ověření

Přečteno bylo všech 19 vlastních symbolů storage_service a file_magic i celé již dříve popsané field_crypto. Ověření použilo skutečný Pillow, Fernet s jednorázovým testovacím klíčem a vymyšlené obrázky a dokument. Všechny fyzické soubory vznikly a byly případně odstraněny pouze uvnitř přidělené dokumentační složky, což hlídal také auditní guard. Skutečné zdravotní dokumenty, produkční klíče, přihlášené HTTP požadavky ani provozní obnova se neotevíraly. Chování cest bylo vykonáno na Windows; linuxová platforma z toho nemá samostatnou přejímku.

Kanonický výsledek dokumentačního ověření: 46/46 kontrol prošlo. Přípravné opakování se nepřičítá podruhé.

[Mobilní cesta fotografií](fotografie-mobil.md) vysvětluje místní kopie a preference, dvě odesílací fronty, historickou cache a dílčí selhání. Šifrování serverového souboru se nesmí automaticky připisovat místnímu obrázku telefonu.
