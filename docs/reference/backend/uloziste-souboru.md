# Úložiště fotografií a dokumentů

[Reference](../README.md) · [Šifrovací funkce](bezpecnost-zaklad.md) · [Fotografie pro uživatele](../../uzivatel/fotografie.md)

Přečteny oba celé moduly ve zdrojovém stavu 9. října 2026. Úložiště neřeší samo databázové vlastnictví, souhlas ani HTTP limit. Jeho použití proto vždy závisí také na routeru.

## backend/services/storage_service.py

<a id="symbol-3ba7688570f94128"></a>
### InvalidPhotoError

Identita `SYMBOL-3ba7688570f94128`.

```python
InvalidPhotoError(ValueError)
```

Označuje neplatný obrázek při dekódování, zmenšení nebo převodu do WebP.

**Účinky a omezení:** Routery tuto chybu mapují na 415; MemoryError a chyby šifrování či zápisu zůstávají jinými chybami. Chybějící Pillow je mimo dekódovací try blok.

**Návaznosti:** Rozdíl umožňuje klientovi rozlišit trvale odmítnutý obrázek a přechodnou chybu serveru.

<a id="symbol-40d77143ccca2271"></a>
### _user_dir

Identita `SYMBOL-40d77143ccca2271`.

```python
_user_dir(user_id: int) -> str
```

Odvodí adresář uživatele pod settings.upload_dir převodem identifikátoru na int a pak text.

**Účinky a omezení:** Nekontroluje vlastnictví účtu, existenci adresáře ani jeho oprávnění; samotný převod není autentizace. Relativní upload_dir dá relativní výsledek.

**Návaznosti:** Základ všech souborových cest tohoto modulu.

<a id="symbol-fdf15b3c229f075c"></a>
### get_meal_photo_path

Identita `SYMBOL-fdf15b3c229f075c`.

```python
get_meal_photo_path(user_id: int, event_id: int) -> str
```

Připojí číselné event_id s příponou .webp k adresáři vlastníka.

**Účinky a omezení:** Cestu jen sestavuje, soubor nemusí existovat. Název původního souboru od klienta se nepoužije.

**Návaznosti:** Čtou ji save/read/delete konkrétní události a router fotografie.

<a id="symbol-4770f4976fcf5702"></a>
### _encode_photo_webp_encrypted

Identita `SYMBOL-4770f4976fcf5702`.

```python
_encode_photo_webp_encrypted(raw_bytes: bytes) -> bytes
```

Pillow otevře bajty, převede aktuální obraz na RGB, zmenší delší stranu nejvýše na 1024 pixelů a v paměti vytvoří WebP s kvalitou 82 a method=4. Teprve hotové bajty šifruje.

**Účinky a omezení:** Malé obrázky nezvětšuje. Neuchovává alfa kanál ani celou animaci; explicitní EXIF orientaci nenarovnává. Neplatné dekódování zabalí do InvalidPhotoError, MemoryError propustí. Šifrování je mimo blok obrázkových chyb. Samo nekontroluje limit HTTP těla ani seznam MIME.

**Návaznosti:** Sdílené jádro fotografie katalogu i události; rozlišení přijímaných formátů závisí také na routeru.

<a id="symbol-df8cf003cb0c4a68"></a>
### save_meal_photo

Identita `SYMBOL-df8cf003cb0c4a68`.

```python
save_meal_photo(user_id: int, event_id: int, raw_bytes: bytes) -> str
```

Nejprve vytvoří šifrovaný WebP, potom vytvoří uživatelský adresář a zapíše soubor události. Vrátí relativní cestu pro DB.

**Účinky a omezení:** Používá přímé otevření wb, takže existující soubor přepisuje bez atomického přejmenování dočasného souboru. Chyba šifrování nastane před otevřením cíle. DB nemění.

**Návaznosti:** Router následně samostatně ukládá photo_path; syntakticky .webp na disku obsahuje šifrované bajty.

<a id="symbol-821433168fccba37"></a>
### _catalog_photos_dir

Identita `SYMBOL-821433168fccba37`.

```python
_catalog_photos_dir(user_id: int) -> str
```

Připojí podadresář meals k adresáři uživatele.

**Účinky a omezení:** Odděluje ID katalogové položky od stejného ID historické události. Adresář zde nevytváří.

**Návaznosti:** Základ cest katalogových fotografií.

<a id="symbol-bce4d78f0a92ac8e"></a>
### get_catalog_photo_path

Identita `SYMBOL-bce4d78f0a92ac8e`.

```python
get_catalog_photo_path(user_id: int, meal_id: int) -> str
```

Sestaví cestu uživatel/meals/číselné_meal_id.webp.

**Účinky a omezení:** Neověřuje vlastnictví ani fyzickou existenci.

**Návaznosti:** Používají ji katalogové save/read/delete a kontrola existence v routeru.

<a id="symbol-95c0d283412f4a5f"></a>
### save_catalog_photo

Identita `SYMBOL-95c0d283412f4a5f`.

```python
save_catalog_photo(user_id: int, meal_id: int, raw_bytes: bytes) -> str
```

Zakóduje a zašifruje fotografii, vytvoří katalogový podadresář a zapíše soubor; vrátí relativní cestu.

**Účinky a omezení:** Přepisuje stejný cíl přímo a DB neaktualizuje. Převod, chyby a kvalita jsou stejné jako u události, ale HTTP katalogový router předtím přidává kontrolu magic bytes.

**Návaznosti:** Cesta má samostatný prostor meals, takže nekoliduje s fotografií události stejného číselného ID.

<a id="symbol-d8e70cfa67e28559"></a>
### read_catalog_photo_bytes

Identita `SYMBOL-d8e70cfa67e28559`.

```python
read_catalog_photo_bytes(user_id: int, meal_id: int) -> bytes
```

Načte celý soubor odvozený z vlastníka a meal_id a předá ho decrypt_bytes.

**Účinky a omezení:** Při chybějícím souboru propouští FileNotFoundError. Dešifrovací helper při neplatném klíči či tokenu může vrátit původní šifrované bajty; úspěšný návrat proto sám nepotvrzuje platný WebP.

**Návaznosti:** Router před čtením kontroluje existenci, ale to nevylučuje závod se smazáním.

<a id="symbol-5ba71f5c82018e85"></a>
### delete_catalog_photo

Identita `SYMBOL-5ba71f5c82018e85`.

```python
delete_catalog_photo(user_id: int, meal_id: int) -> bool
```

Odstraní jediný odvozený katalogový soubor a vrátí True, pokud odstranění proběhlo.

**Účinky a omezení:** Chybějící soubor vrací False; jiné souborové chyby propouští. Sama nevymaže photo_path ani katalogový řádek.

**Návaznosti:** Router po souboru samostatně uloží photo_path=None.

<a id="symbol-c68013181268a460"></a>
### read_meal_photo_bytes

Identita `SYMBOL-c68013181268a460`.

```python
read_meal_photo_bytes(user_id: int, event_id: int) -> bytes
```

Načte soubor konkrétní události a vrátí výsledek decrypt_bytes.

**Účinky a omezení:** Stejný přechodný fallback umožňuje starší nešifrované soubory, ale při špatném klíči může propustit nerozšifrovaný token. Neověřuje dekódovatelnost obrázku.

**Návaznosti:** Používá jej autentizovaný router fotografie události.

<a id="symbol-5aef683e8cd25d14"></a>
### delete_meal_photo

Identita `SYMBOL-5aef683e8cd25d14`.

```python
delete_meal_photo(user_id: int, event_id: int) -> bool
```

Smaže jeden odvozený soubor události; True znamená odstranění, False nepřítomnost.

**Účinky a omezení:** Neodstraňuje událost ani její cestu v DB. Existence utility neznamená, že ji volá běžné logické smazání jídla.

**Návaznosti:** Životní cyklus souborů závisí na skutečných volajících a provozním úklidu.

<a id="symbol-457b3f77ca80691e"></a>
### _medical_docs_dir

Identita `SYMBOL-457b3f77ca80691e`.

```python
_medical_docs_dir(user_id: int) -> str
```

Sestaví podadresář medical_docs uvnitř adresáře uživatele.

**Účinky a omezení:** Pouze odvození cesty, bez vytvoření a bez kontroly účtu.

**Návaznosti:** Zdravotní dokumenty tak mají prostor oddělený od obou druhů fotografií.

<a id="symbol-5036f569b9b2198b"></a>
### _doc_abs_path_from_ref

Identita `SYMBOL-5036f569b9b2198b`.

```python
_doc_abs_path_from_ref(user_id: int, file_ref: str) -> str
```

Z file_ref vezme jen basename a spojí jej s adresářem zdravotních dokumentů daného uživatele. Po normpath ověří společný kořen.

**Účinky a omezení:** Ochrana je lexikální podle os.path dané platformy; sama neověřuje databázového vlastníka ani neřeší symbolické odkazy. Prázdný basename nemusí být soubor. Nespoléhá na adresářové části dodané reference.

**Návaznosti:** Čtení a smazání dokumentu musí předcházet kontrola vlastnictví řádku v routeru.

<a id="symbol-4e98cd9e252c3c98"></a>
### save_medical_document

Identita `SYMBOL-4e98cd9e252c3c98`.

```python
save_medical_document(user_id: int, raw_bytes: bytes) -> str
```

Zašifruje původní bajty beze změny formátu a uloží je pod novým UUID názvem .enc. Vrátí relativní file_ref.

**Účinky a omezení:** PDF či obrázek nepřekóduje; tedy ani neodstraňuje jejich vnitřní metadata. Validaci typu a velikosti dělá volající. Šifrování předchází vytvoření adresáře a souboru.

**Návaznosti:** Router laboratoře ukládá metadata do DB a při chybě flush/auditu/commitu se pokouší osiřelý soubor kompenzačně odstranit.

<a id="symbol-56778e9f5ea16f7f"></a>
### read_medical_document_bytes

Identita `SYMBOL-56778e9f5ea16f7f`.

```python
read_medical_document_bytes(user_id: int, file_ref: str) -> bytes
```

Bezpečně odvodí cestu z reference, načte všechny bajty a zavolá decrypt_bytes.

**Účinky a omezení:** Chybějící soubor propustí jako FileNotFoundError. Změněný či chybějící klíč může přes fallback vrátit původní ciphertext; metoda nerozhoduje MIME ani Content-Disposition.

**Návaznosti:** Router po přečtení znovu rozpoznává MIME a při neznámém obsahu používá application/octet-stream.

<a id="symbol-1e4578ca879d049a"></a>
### delete_medical_document

Identita `SYMBOL-1e4578ca879d049a`.

```python
delete_medical_document(user_id: int, file_ref: str) -> bool
```

Odstraní odvozený soubor zdravotního dokumentu a vrátí, zda existoval.

**Účinky a omezení:** Zachytává pouze FileNotFoundError. Jiná chyba blokuje pokračování routerového smazání metadat; tato funkce sama žádný DB řádek nemění.

**Návaznosti:** Router nejprve odstraní soubor a teprve poté DB řádek; jde o pořadí a možnost opakování, nikoli společnou atomickou transakci.

## backend/utils/file_magic.py

<a id="symbol-ae6e8061f34c28a6"></a>
### detect_content_type

Identita `SYMBOL-ae6e8061f34c28a6`.

```python
detect_content_type(raw: bytes) -> Optional[str]
```

Rozpozná podpis PDF, JPEG, PNG, RIFF/WebP, oba endianové TIFF a vybrané ftyp značky HEIC/HEIF.

**Účinky a omezení:** Vrací MIME nebo None pouze podle krátké hlavičky. Neověřuje úplnost, dekódovatelnost, bezpečnost PDF ani soulad skutečné struktury. Přípona a klientský Content-Type nejsou vstupem.

**Návaznosti:** Dokumentový router porovnává výsledek i s deklarovaným typem a příponou; katalogové fotografie používají užší allowlist.

<a id="symbol-bd72ae7dad63933d"></a>
### is_photo_image

Identita `SYMBOL-bd72ae7dad63933d`.

```python
is_photo_image(raw: bytes) -> bool
```

Povolí jen detekované image/jpeg, image/png a image/webp.

**Účinky a omezení:** Samotný odpovídající prefix může projít, i když je celý soubor poškozen; navazující Pillow provede skutečné dekódování. TIFF, PDF a HEIC/HEIF jsou pro tuto bránu odmítnuty.

**Návaznosti:** Používá katalogový router. Router fotografie události tuto konkrétní bránu nevolá a závisí na podpoře dekodéru.

## backend/tests/test_labs_file_magic.py

Tento oddíl popisuje celý testový modul ve zdrojovém stavu 8. listopadu 2026. Navazuje na [detekci typu dokumentu](#symbol-ae6e8061f34c28a6), [omezenou bránu fotografií](#symbol-bd72ae7dad63933d) a [laboratorní router](laboratore.md). Starší popis produkčních modulů výše tím nedostává nový zdrojový stav. Pro uživatelský kontext viz [laboratorní dokumenty](../../technika/laboratore-a-dokumenty.md).

Testy zde nebyly spuštěny. Viditelná očekávání v kódu dokládají zamýšlené chování testů; nepotvrzují skutečný výsledek detektoru, platnost dokumentu ani bezpečnost nahrávání. Konkrétní bajtový obsah osmi vložených testovacích vzorků zůstává v tomto výkladu skrytý.

<a id="labs-file-magic-testy-modul"></a>
### Testový modul a jeho napojení

Historický modulový kontext `LOCAL:PYMODULE:backend/tests/test_labs_file_magic.py` je vazba na soubor bez samostatného symbolového ID. Modul má dvě současné bezparametrické testové funkce; tři evidované jednotky tedy znamenají modul a dvě funkce.

Na nejvyšší úrovni importuje `_detect_document_content_type` z `routers.labs`. Případné načtení tohoto testového modulu by proto nejprve načítalo importovanou závislost; její tělo, inicializace a tranzitivní účinky nebyly v tomto oddílu znovu prověřeny. Vlastní modul jen deklaruje dvě testové funkce, nevolá je na nejvyšší úrovni a nemá vlastní příkazovou řádku. Zde nebyl proveden ani jeho import.

Obě funkce předávají detektoru pouze vložené bajtové hodnoty. Nepředávají souborovou cestu, příponu ani klientský `Content-Type`. Jejich vlastní těla explicitně neotvírají soubor, síť nebo databázi; případné účinky uvnitř importovaného detektoru z tohoto čtení nelze určit. Nejde o zkoušku celé HTTP cesty, přihlášení, vlastnictví dokumentu, limitu velikosti, šifrování nebo obrazového dekodéru.

Pokud jsou aserce vykonávány a všechny projdou, jde dohromady o šest volání v prvním testu a dvě v druhém. První chyba v jedné funkci zabrání jejím zbývajícím voláním. Při vypnutí asercí optimalizací Pythonu mohou být vypuštěny i výrazy s těmito voláními; samotné dokončení takového běhu by nedokládalo ověření detektoru. Modulový import tím není nahrazen ani doložen jako úspěšný.

<a id="symbol-6c496361152d7e20"></a>
### test_detects_allowlisted_document_signatures

Identita `SYMBOL-6c496361152d7e20`, současná deklarace na řádcích 4–10.

```python
test_detects_allowlisted_document_signatures()
```

**Účel a vstupy:** Funkce nemá parametry. Postupně volá převzatý detektor se šesti pevně vloženými bajtovými vzorky a porovnává jeho návrat operátorem `==` s následujícími softwarovými MIME popisy:

| Pořadí | Řádek testu | Očekávaný popis výsledku |
|---|---|---|
| 1 | 5 | `application/pdf` |
| 2 | 6 | `image/jpeg` |
| 3 | 7 | `image/png` |
| 4 | 8 | `image/webp` |
| 5 | 9 | `image/tiff` |
| 6 | 10 | `image/heic` |

**Průběh a výstup:** Každé porovnání je samostatný `assert`. Další volání se provede, pouze pokud předchozí výraz doběhl a jeho aserce neselhala. Úspěšné dokončení těla má implicitní návrat `None`; funkce nevrací MIME hodnoty svému volajícímu.

**Chyby a vedlejší účinky:** Nesplněná aserce vyvolá `AssertionError` a ukončí tuto funkci. Výjimky detektoru nejsou místně zachyceny. Vlastní tělo neprovádí obnovu ani úklid; chování importované závislosti zůstává mimo toto čtení.

**Omezení a souvislosti:** Název testu vyjadřuje záměr rozpoznat povolené signatury. Skrytý obsah vzorků však nebyl použit jako důkaz platnosti PDF nebo obrázků ani jako úplný přehled podporovaných variant. Tabulka uvádí šest konkrétních očekávání testu, nikoli znovu ověřený produkční seznam všech rozpoznávaných formátů. Produkční prefixová detekce a navazující dekódování zůstávají samostatné kroky popsané výše.

<a id="symbol-4706771ebdf175f1"></a>
### test_rejects_html_disguised_as_pdf_or_image

Identita `SYMBOL-4706771ebdf175f1`, současná deklarace na řádcích 13–15.

```python
test_rejects_html_disguised_as_pdf_or_image()
```

**Účel a vstupy:** Funkce nemá parametry. Název vyjadřuje záměr odmítnout HTML vydávající se za PDF nebo obrázek. Dvěma samostatnými voláními předává detektoru vložené bajtové vzorky; jejich konkrétní obsah zde zůstává skrytý, takže obsah HTML neodvozujeme pouze z názvu testu.

**Průběh a výstup:** Na řádcích 14 a 15 očekává výraz `assert ... is None`. Jde přesně o identitu návratového objektu s `None`; jiná nepravdivá hodnota tuto podmínku nesplní. Pokud oba výrazy doběhnou bez výjimky, funkce sama implicitně vrátí `None`.

**Chyby a vedlejší účinky:** První nesplněná aserce vyvolá `AssertionError` a druhé volání už v téže funkci nenastane. Chyba detektoru se šíří bez místního zachycení. Případné selhání importu závislosti by už předtím bránilo načtení modulu; tento zdroj nedokládá izolovaný úspěšný běh.

**Omezení a souvislosti:** Tělo nepředává deklarovaný typ ani příponu souboru, a nezkouší tak jejich vzájemné porovnání v routeru. Dvě očekávání `None` nepotvrzují odmítnutí všech podob HTML, všech poškozených souborů nebo útočných dokumentů. Jsou úzkým testovým kontraktem vedle širších pravidel [nahrávání laboratorních dokumentů](../../technika/laboratore-a-dokumenty.md).
