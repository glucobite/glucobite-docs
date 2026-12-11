# Karta pacienta — obrazovka, formuláře a pomocníky

[Reference](../README.md) · [Uživatelský návod](../../uzivatel/karta-pacienta.md) · [Technické souvislosti](../../technika/laboratore-a-dokumenty.md)

Úplný zdrojový výklad uvedených modulů podle [dokumentovaného snímku](../../zmeny/vydani.md). Celá LabsPage je znovu porovnána 22. října 2026 včetně zapojení souhrnu HbA1c. Identita i podpis odpovídají inventuře; callbacky jsou ponechané kvůli dohledatelnosti a vysvětlené v kontextu nadřazené metody. [63 izolovaných kontrol](../../vyvoj/overeni-dokumentace.md#overeni-laboratore-dart) vykonalo klienta a repository s náhradou sítě a vybraná původní těla formuláře a helperů. Úplné widgety, telefon, picker a sdílení nebyly spuštěny.

## `mobile/lib/presentation/pages/labs/labs_page.dart` — celý modul

<a id="symbol-97aa2971e004b2e1"></a>
### `_LabsPageState._nactiHba1cZProfilu`

**ID:** `SYMBOL-97aa2971e004b2e1` · **Umístění:** `mobile/lib/presentation/pages/labs/labs_page.dart:114`

```dart
/// ⭐ U14 / E5: HbA1c z profilu (telefon, synchronizovaný s `/api/v1/hba1c/`).
  /// ⛔ Chyba nesmí shodit Kartu pacienta — jen se řekne (DK11).
  Future<void> _nactiHba1cZProfilu()
```

Načte poslední místní profilový bod HbA1c jako druhý podklad laboratorního souhrnu.

**Vstupy, výsledek, účinky a meze:** Bez parametrů. Je-li Hba1cDao registrovaný v getIt, čeká na getLatest, jinak použije null. Uloží řádek do _hba1cProfil a znovu ověří registraci pro _hba1cProfilChyba. Výjimka v tomto bloku uloží null a true. Registrovaný DAO s prázdným výsledkem je naopak známá absence s false. Nevolá setState, neprovádí synchronizaci ani zápis a nemá vlastní mounted guard. Volající řídí zveřejnění.

**Souvislosti:** _loadAll jej volá po serverových seznamech, _reloadResults před serverovým čtením. [Dva zdroje a zobrazení neznáma](../../technika/hba1c-souhrn.md).

<a id="symbol-8d46b5a88713c642"></a>

### `LabsPage`

Identita `SYMBOL-8d46b5a88713c642`.

```dart
class LabsPage
```

Vstupní stavová obrazovka Karty pacienta se záložkami Hodnoty a Dokumenty.

**Účinky, chyby a čas:** Samotný widget neobsahuje síťovou logiku; vytvoří _LabsPageState s repository z getIt.

**Návaznosti a ověření:** Uživatelský průchod je v návodu Karta pacienta; dostupnost obrazovky závisí na navigaci přihlášené aplikace.

<a id="symbol-aaec541a75d77ba1"></a>

### `LabsPage.new`

Identita `SYMBOL-aaec541a75d77ba1`.

```dart
const LabsPage({super.key})
```

Vytvoří neměnný widget s volitelným Flutter key.

**Účinky, chyby a čas:** Bez síťových a datových účinků.

**Návaznosti a ověření:** Stav se vytvoří až přes createState.

<a id="symbol-5b676d34b319e622"></a>

### `LabsPage.createState`

Identita `SYMBOL-5b676d34b319e622`.

```dart
@override
  State<LabsPage> createState()
```

Vrátí nový _LabsPageState pro tuto instanci obrazovky.

**Účinky, chyby a čas:** Vytvoření stavu samo nepotvrzuje načtená data.

**Návaznosti a ověření:** Framework následně volá initState a build.

<a id="symbol-46e864ff0f11a984"></a>

### `_LabsPageState`

Identita `SYMBOL-46e864ff0f11a984`.

```dart
class _LabsPageState
```

Drží dvouzáložkový ovladač, příznaky načítání/chyby a tři seznamy katalogu, výsledků a dokumentů.

**Účinky, chyby a čas:** Data jsou v paměti obrazovky, nikoli v místní frontě. mounted brání některým pozdním změnám UI; zde není vlastní generační token požadavku nebo účtu.

**Návaznosti a ověření:** Metody níže propojují přímou serverovou práci s formuláři a systémovým výběrem/sdílením souboru.

<a id="symbol-66cd793b70153dce"></a>

### `_LabsPageState.initState`

Identita `SYMBOL-66cd793b70153dce`.

```dart
@override
  void initState()
```

Vytvoří TabController délky dvě, připojí listener pro přepnutí hlavního tlačítka a spustí _loadAll.

**Účinky, chyby a čas:** Na počáteční načtení nečeká synchronně; renderuje se loading stav. Listener při mounted vyvolá překreslení.

**Návaznosti a ověření:** Inicializace životního cyklu Flutter, v izolovaném běhu nebyla vykonána.

<a id="symbol-17113882533d07ce"></a>

### `_LabsPageState.initState.@addListener:1`

Identita `SYMBOL-17113882533d07ce`.

```dart
()
```

Při změně TabControlleru ověří mounted a vyvolá prázdné setState, aby se změnil text, ikona a akce hlavního tlačítka.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState.initState. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-7421f564e8600859"></a>

### `_LabsPageState.initState.@addListener:1.@setState:1`

Identita `SYMBOL-7421f564e8600859`.

```dart
()
```

Prázdné tělo pouze požádá Flutter o překreslení; aktivní záložka už je v TabControlleru.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState.initState. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-e6d56a7aa418b822"></a>

### `_LabsPageState.dispose`

Identita `SYMBOL-e6d56a7aa418b822`.

```dart
@override
  void dispose()
```

Uvolní TabController a zavolá rodičovské dispose.

**Účinky, chyby a čas:** Probíhající síťové požadavky zde aktivně neruší.

**Návaznosti a ověření:** Pozdější odpovědi musí respektovat mounted v navazujících metodách.

<a id="symbol-32fb01aa03f3ceb2"></a>

### `_LabsPageState._loadAll`

Identita `SYMBOL-32fb01aa03f3ceb2`.

```dart
Future<void> _loadAll()
```

Nejprve zapne loading a vymaže chybu; postupně načte katalog, výsledky a dokumenty a potom zkusí místní HbA1c profilu. Po úspěchu serverových seznamů společně zveřejní data i dostupnost profilu; jeho vlastní chyba je zachycená uvnitř helperu.

**Účinky, chyby a čas:** Po await kontroluje mounted. Chyba serverové fáze zobrazí obecné selhání načtení a zastaví loading; dílčí nová data se nezveřejní. Požadavky jsou sekvenční a nejsou zde rušeny ani chráněny pořadovým číslem.

**Návaznosti a ověření:** Volá se při vstupu a tlačítkem Zkusit znovu. Chyba souhlasové brány může být uživatelsky zjednodušena na problém připojení.

<a id="symbol-a1542e677937e041"></a>

### `_LabsPageState._loadAll.@setState:1`

Identita `SYMBOL-a1542e677937e041`.

```dart
()
```

Nastaví loading=true a vymaže předchozí chybu před prvním síťovým požadavkem.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._loadAll. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-9dcbef4574f4923a"></a>

### `_LabsPageState._loadAll.@setState:2`

Identita `SYMBOL-9dcbef4574f4923a`.

```dart
()
```

Společně nahradí katalog, výsledky i dokumenty úspěšnými odpověďmi a ukončí loading.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._loadAll. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-13057e2b16fc1d39"></a>

### `_LabsPageState._loadAll.@setState:3`

Identita `SYMBOL-13057e2b16fc1d39`.

```dart
()
```

Uloží obecné hlášení o neúspěšném načtení a ukončí loading; dříve držené seznamy nepřepisuje.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._loadAll. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-94c8ac21af658b3a"></a>

### `_LabsPageState._reloadResults`

Identita `SYMBOL-94c8ac21af658b3a`.

```dart
Future<void> _reloadResults()
```

Načte znovu pouze seznam výsledků a při mounted jej nahradí.

**Účinky, chyby a čas:** Při chybě zachová dosavadní seznam, ukáže krátké hlášení a výjimku dál nešíří. Neobnovuje katalog ani dokumenty.

**Návaznosti a ověření:** Používá pull-to-refresh a následky vytvoření, úpravy či smazání hodnoty; úspěch mutace proto není totéž jako úspěch obnovení seznamu.

**Souhrn HbA1c:** Nejprve čeká na _nactiHba1cZProfilu, potom na listResults. Profilový helper sám nevolá setState. Při chybě vzdálených výsledků může být profilové pole již změněné bez samostatného překreslení; tato větev pouze nabídne hlášku.

<a id="symbol-1cc7947e5625f6b7"></a>

### `_LabsPageState._reloadResults.@setState:1`

Identita `SYMBOL-1cc7947e5625f6b7`.

```dart
()
```

Nahradí pouze seznam výsledků novou odpovědí; ostatní paměťový stav zachová.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._reloadResults. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-4926aff87388da5a"></a>

### `_LabsPageState._reloadDocuments`

Identita `SYMBOL-4926aff87388da5a`.

```dart
Future<void> _reloadDocuments()
```

Načte znovu pouze metadata dokumentů a při mounted je vymění.

**Účinky, chyby a čas:** Při chybě zobrazí hlášení a zachová starý seznam; chybu spolkne.

**Návaznosti a ověření:** Upload může po neúspěšném refresh přesto ukázat Dokument nahrán., protože tento Future sám nevyhodí chybu.

<a id="symbol-7be5a4529c8220cb"></a>

### `_LabsPageState._reloadDocuments.@setState:1`

Identita `SYMBOL-7be5a4529c8220cb`.

```dart
()
```

Nahradí pouze seznam metadat dokumentů novou odpovědí.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._reloadDocuments. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-10a1fd8d403aa519"></a>

### `_LabsPageState._snack`

Identita `SYMBOL-10a1fd8d403aa519`.

```dart
void _snack(String msg)
```

Zobrazí předaný text jako SnackBar jen pokud je obrazovka stále připojená.

**Účinky, chyby a čas:** Nevyvolává další síťový požadavek a nezmění uložené seznamy.

**Návaznosti a ověření:** Společná zpětná vazba načítání, ukládání, mazání a sdílení.

<a id="symbol-7b5c9af5fd4d2b03"></a>

### `_LabsPageState._markerFor`

Identita `SYMBOL-7b5c9af5fd4d2b03`.

```dart
Map<String, dynamic>? _markerFor(String code)
```

Lineárně vrátí první položku katalogu se stejným code, jinak null.

**Účinky, chyby a čas:** Používá přesnou shodu, bez normalizace a bez síťového dotazu.

**Návaznosti a ověření:** Určuje název známého markeru a zařazení neznámého kódu na konec seznamu skupin.

<a id="symbol-9d6b447417b811fc"></a>

### `_LabsPageState._labelFor`

Identita `SYMBOL-9d6b447417b811fc`.

```dart
String _labelFor(String code)
```

Vrátí label nalezeného markeru nebo samotný code, pokud marker či název chybí.

**Účinky, chyby a čas:** Čisté čtení paměťového katalogu; žádný automatický překlad názvů ze serveru.

**Návaznosti a ověření:** Text nad kartou hodnot.

<a id="symbol-c37f6f6d0f3061ab"></a>

### `_LabsPageState.build`

Identita `SYMBOL-c37f6f6d0f3061ab`.

```dart
@override
  Widget build(BuildContext context)
```

Sestaví Scaffold s lokalizovaným názvem, dvěma lokalizovanými záložkami a hlavním tlačítkem podle aktivní záložky.

**Účinky, chyby a čas:** Při loading nebo chybě hlavní tlačítko skryje. Při úspěchu vede na formulář hodnoty nebo nabídku uploadu. Převážná část navazujících formulářů je stále česky.

**Návaznosti a ověření:** Překresluje jej listener záložky; data a chybové stavy sestavuje _buildBody.

<a id="symbol-045b292ed404945d"></a>

### `_LabsPageState._buildBody`

Identita `SYMBOL-045b292ed404945d`.

```dart
Widget _buildBody()
```

Rozliší načítání s indikátorem, chybu s tlačítkem Zkusit znovu a úspěšnou TabBarView.

**Účinky, chyby a čas:** Neúspěšné načtení se nezobrazuje jako prázdná evidence. Retry znovu spouští celé sekvenční načtení.

**Návaznosti a ověření:** Rozhoduje o dosažitelnosti obou seznamů.

<a id="symbol-5fea0a78bd993f21"></a>

### `_LabsPageState._buildValuesTab`

Identita `SYMBOL-5fea0a78bd993f21`.

```dart
Widget _buildValuesTab()
```

Seskupí _results podle test_code, skupiny známých markerů řadí podle katalogu a neznámé přidá nakonec.

**Účinky, chyby a čas:** Uvnitř skupiny zachová pořadí serverového seznamu; sama časy netřídí. Přidá informační banner, prázdný stav a RefreshIndicator.

**Návaznosti a ověření:** Každá _MarkerCard dostává konkrétní seznam a delegace úpravy/mazání.

**Souhrn nahoře:** Po disclaimeru a před běžným seznamem markerů vkládá NejnovejsiHba1cKarta s výběrem z _results a _hba1cProfil. Předává oddělené profilNedostupny. Jde pouze o čtení; původní laboratorní seznam může být prázdný i při známém profilovém souhrnu. [Pravidlo výběru](../../technika/hba1c-souhrn.md).

<a id="symbol-a0a91498cdf89dc4"></a>

### `_LabsPageState._buildValuesTab.@putIfAbsent:1`

Identita `SYMBOL-a0a91498cdf89dc4`.

```dart
()
```

Vytvoří prázdný seznam při prvním výskytu určitého test_code; aktuální řádek se do něj následně přidá.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._buildValuesTab. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-892a456bcdc9e1ef"></a>

### `_LabsPageState._buildValuesTab.@onDelete:1`

Identita `SYMBOL-892a456bcdc9e1ef`.

```dart
(id)
```

Předá ID řádku do _deleteResult; nepřidává potvrzovací dialog.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._buildValuesTab. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-a4fe2c1bf9193038"></a>

### `_LabsPageState._buildValuesTab.@onEdit:1`

Identita `SYMBOL-a4fe2c1bf9193038`.

```dart
(row)
```

Otevře _openValueForm s úplnou mapou vybraného existujícího výsledku.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._buildValuesTab. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-1beb18d8de4dfdda"></a>

### `_LabsPageState._disclaimerBanner`

Identita `SYMBOL-1beb18d8de4dfdda`.

```dart
Widget _disclaimerBanner()
```

Vykreslí informační text o citlivých zdravotních datech a konzultaci s lékařem.

**Účinky, chyby a čas:** Zobrazení textu není získání ani uložení souhlasu. Neovládá serverovou souhlasovou bránu.

**Návaznosti a ověření:** Banner je v obou záložkách; obdobný text se objevuje v obou formulářích.

<a id="symbol-00332fa21f9986e3"></a>

### `_LabsPageState._deleteResult`

Identita `SYMBOL-00332fa21f9986e3`.

```dart
Future<void> _deleteResult(int id)
```

Bez dalšího potvrzovacího dialogu zavolá smazání ID a pak obnovení výsledků.

**Účinky, chyby a čas:** Chybu smazání převádí na obecný SnackBar. Refresh vlastní chybu spolkne; starý řádek může zůstat zobrazený do dalšího načtení.

**Návaznosti a ověření:** Zpětné vytvoření smazaného záznamu není implementováno.

<a id="symbol-6b41169430c7c0e1"></a>

### `_LabsPageState._openValueForm`

Identita `SYMBOL-6b41169430c7c0e1`.

```dart
Future<void> _openValueForm({Map<String, dynamic>? existing})
```

Při neprázdném katalogu otevře _ValueForm; zrušení bez vrácené mapy ukončí akci. Vrácenou mapu odešle jako create nebo update existujícího ID.

**Účinky, chyby a čas:** Prázdný katalog blokuje i úpravu známé hodnoty. Formulář se zavírá před serverovým uložením. Po úspěchu obnoví výsledky, chybu ukládání vysvětlí přes describeApiError.

**Návaznosti a ověření:** Formulář vrací všechna svá pole, proto zaokrouhlení při předvyplnění může změnit hodnotu i při úpravě poznámky (FIND-D3-201).

<a id="symbol-82c6ccb950f96182"></a>

### `_LabsPageState._openValueForm.@builder:1`

Identita `SYMBOL-82c6ccb950f96182`.

```dart
(_)
```

Vytvoří _ValueForm s právě načteným katalogem a případnou mapou existing; builder sám nic neukládá.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._openValueForm. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-b628cd64989016a4"></a>

### `_LabsPageState._buildDocumentsTab`

Identita `SYMBOL-b628cd64989016a4`.

```dart
Widget _buildDocumentsTab()
```

Sestaví obnovitelný seznam metadat s bannerem, prázdným stavem nebo jednotlivými _DocumentCard.

**Účinky, chyby a čas:** Nepřidává nové řazení, nekontroluje fyzické soubory a nevytváří náhledy jejich obsahu.

**Návaznosti a ověření:** Karta dostane konkrétní dokument pro stažení a jeho ID pro mazání.

<a id="symbol-91d3ed7127a7c34d"></a>

### `_LabsPageState._buildDocumentsTab.@onOpen:1`

Identita `SYMBOL-91d3ed7127a7c34d`.

```dart
()
```

Předá konkrétní mapu dokumentu do _downloadAndShare, aby měla ID i původní název.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._buildDocumentsTab. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-07a47d77bf26b098"></a>

### `_LabsPageState._buildDocumentsTab.@onDelete:1`

Identita `SYMBOL-07a47d77bf26b098`.

```dart
()
```

Vytáhne celočíselné ID dokumentu a deleguje smazání; nesprávný typ ID by při přetypování selhal.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._buildDocumentsTab. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-c3e6473ce56c0930"></a>

### `_LabsPageState._deleteDocument`

Identita `SYMBOL-c3e6473ce56c0930`.

```dart
Future<void> _deleteDocument(int id)
```

Přímo požádá server o smazání dokumentu a potom obnoví metadata.

**Účinky, chyby a čas:** Bez potvrzovacího dialogu a bez speciálního lokálního rozlišení serverové 503. Chybu zobrazí jako Smazání se nezdařilo.

**Návaznosti a ověření:** Server se při opakování řídí samostatným životním cyklem souboru a řádku.

<a id="symbol-b9eb2c0246dba48a"></a>

### `_LabsPageState._downloadAndShare`

Identita `SYMBOL-b9eb2c0246dba48a`.

```dart
Future<void> _downloadAndShare(Map<String, dynamic> doc)
```

Stáhne bajty podle ID, získá dočasný adresář, vyčistí zobrazovaný název a zapíše čitelnou lokální kopii; poté otevře Share.shareXFiles.

**Účinky, chyby a čas:** Znaky mimo regex word, tečku a pomlčku mění na podtržítko. Neprázdný název přímo použije, takže opakované stejné jméno může přepsat tentýž dočasný soubor. Po sdílení zde není úklid. Chyby stažení, zápisu i sdílení se sloučí do stejného hlášení.

**Návaznosti a ověření:** Sdílení je samostatná uživatelská volba. Smazání na serveru neodvolá tuto kopii. Skutečné lokální soubory telefonu nebyly při dokumentaci použity.

<a id="symbol-5e4be7d7d2ef3057"></a>

### `_LabsPageState._openUploadSheet`

Identita `SYMBOL-5e4be7d7d2ef3057`.

```dart
Future<void> _openUploadSheet()
```

Otevře spodní formulář druhu, data a zdroje fotografie; při vrácené mapě zavolá _pickAndUpload.

**Účinky, chyby a čas:** Zrušení bez mapy nic neodesílá. Samotný sheet ještě nevybírá ani neukládá soubor.

**Návaznosti a ověření:** Mapa má source, kind a taken_at; není zde linked_lab_id.

<a id="symbol-b495bde6fdc0b207"></a>

### `_LabsPageState._openUploadSheet.@builder:1`

Identita `SYMBOL-b495bde6fdc0b207`.

```dart
(_)
```

Vytvoří nový _UploadSheet s výchozími volbami; ještě neotevírá fotoaparát.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _LabsPageState._openUploadSheet. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-d97bed05e1df38fc"></a>

### `_LabsPageState._pickAndUpload`

Identita `SYMBOL-d97bed05e1df38fc`.

```dart
Future<void> _pickAndUpload({
    required String source,
    required String kind,
    String? takenAt,
  })
```

Vybere jednu fotografii z fotoaparátu pro source=camera, jinak z galerie; požaduje kvalitu 85 a maxWidth 2200. Při výsledku ukáže nahrávání a odešle soubor s druhem a datem.

**Účinky, chyby a čas:** Zrušení pickeru nic neodešle. Po uploadu obnoví metadata a ukáže úspěch; chyba obnovy může být jen samostatný SnackBar. Výjimky z výběru či uploadu vysvětluje describeApiError. Není obecný výběr PDF ani lokální offline fronta.

**Návaznosti a ověření:** Po dobu čekání tato metoda sama nezamyká ostatní ovládací prvky. Chování systémových oprávnění a pickeru vyžaduje telefonní kontrolu.

<a id="symbol-aa31f6e75d332110"></a>

### `_MarkerCard`

Identita `SYMBOL-aa31f6e75d332110`.

```dart
class _MarkerCard
```

Zobrazuje skupinu hodnot jednoho markeru se společným názvem a akcemi úpravy a mazání.

**Účinky, chyby a čas:** Data nemění ani nenačítá; spoléhá na předané pořadí.

**Návaznosti a ověření:** Jedna karta vzniká pro každý přítomný kód v _buildValuesTab.

<a id="symbol-cc537f778e46efd5"></a>

### `_MarkerCard.new`

Identita `SYMBOL-cc537f778e46efd5`.

```dart
const _MarkerCard({
    required this.label,
    required this.values,
    required this.onDelete,
    required this.onEdit,
  })
```

Přijme povinný label, seznam values a dva callbacky pro úpravu a smazání.

**Účinky, chyby a čas:** Bez vedlejších účinků, neověřuje význam hodnot.

**Návaznosti a ověření:** Callbacky propojují stateless kartu se stavem obrazovky.

<a id="symbol-2ed1a35eb1c11564"></a>

### `_MarkerCard.build`

Identita `SYMBOL-2ed1a35eb1c11564`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí název markeru a řádek pro každou hodnotu pomocí _valueRow.

**Účinky, chyby a čas:** Neomezuje počet řádků ani je netřídí.

**Návaznosti a ověření:** Pořadí vychází ze serverové odpovědi a seskupení na obrazovce.

<a id="symbol-8ec46d3cccc72f42"></a>

### `_MarkerCard._valueRow`

Identita `SYMBOL-8ec46d3cccc72f42`.

```dart
Widget _valueRow(BuildContext context, Map<String, dynamic> v)
```

Z mapy přečte číslo, jednotku, volitelné meze, datum a poznámku. Hodnotu mimo přítomné meze označí červeně a varovnou ikonou.

**Účinky, chyby a čas:** Porovnává nezaokrouhlené číslo přísnými < a >; vykreslený text je zaokrouhlený _fmtNum. Rovnost není odchylka. Chybějící číslo zobrazí pomlčkou; prázdnou poznámku vynechá. Akce upravit/smazat pouze deleguje.

**Návaznosti a ověření:** CALC-LABS-REF-RANGE; původní výraz porovnání byl vykonán samostatně, nikoli celá Flutter řádka.

<a id="symbol-6acdf7ae46909e9a"></a>

### `_MarkerCard._valueRow.@onPressed:1`

Identita `SYMBOL-6acdf7ae46909e9a`.

```dart
()
```

Předá celou mapu hodnoty v do callbacku onEdit.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _MarkerCard._valueRow. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-bd741c713df4c42f"></a>

### `_MarkerCard._valueRow.@onPressed:2`

Identita `SYMBOL-bd741c713df4c42f`.

```dart
()
```

Z mapy v vybere celočíselné ID a předá je onDelete; sám nic nemaže.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _MarkerCard._valueRow. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-263f70a6ab69b8ae"></a>

### `_MarkerCard._refText`

Identita `SYMBOL-263f70a6ab69b8ae`.

```dart
static String? _refText(double? low, double? high, String unit)
```

Vytvoří text dolní–horní, samotné ≤ horní nebo ≥ dolní; při obou chybějících mezích vrací null.

**Účinky, chyby a čas:** Použije _fmtNum; parametr unit v této funkci není použit a jednotka se zobrazuje vedle výsledku. Bez datových účinků.

**Návaznosti a ověření:** Řádek před text doplní datum a ref; zaokrouhlení textu nemění pravidlo odchylky.

<a id="symbol-90190c152bfa43a3"></a>

### `_DocumentCard`

Identita `SYMBOL-90190c152bfa43a3`.

```dart
class _DocumentCard
```

Zobrazuje metadata jednoho dokumentu a delegace otevření a smazání.

**Účinky, chyby a čas:** Nemá vlastní souborový obsah ani stav stažení.

**Návaznosti a ověření:** ListTile lze otevřít klepnutím na kartu i tlačítkem stažení.

<a id="symbol-e98bdce907dd4967"></a>

### `_DocumentCard.new`

Identita `SYMBOL-e98bdce907dd4967`.

```dart
const _DocumentCard({
    required this.data,
    required this.onOpen,
    required this.onDelete,
  })
```

Přijme mapu data a dva povinné callbacky onOpen/onDelete.

**Účinky, chyby a čas:** Nevyvolává síťové ani souborové operace.

**Návaznosti a ověření:** Konkrétní ID a mapu naváže rodičovská obrazovka.

<a id="symbol-d7378a033a581913"></a>

### `_DocumentCard.build`

Identita `SYMBOL-d7378a033a581913`.

```dart
@override
  Widget build(BuildContext context)
```

Vybere název, druh, datum dokumentu nebo náhradně nahrání a velikost. PDF ikonu zvolí podle MIME obsahujícího pdf nebo názvu končícího .pdf, jinak obrázkovou.

**Účinky, chyby a čas:** Ikona je informativní a nekontroluje skutečné bajty. Název ořízne vizuálně na jeden řádek, velikost formátuje binárními dělítky. Datum dokumentu a čas nahrání používají různé helpery.

**Návaznosti a ověření:** Kliknutí a tlačítko stažení volají stejné onOpen; smazání přímo onDelete.

<a id="symbol-a4f2c4cb825afdc6"></a>

### `mezeNeplatiProJednotku`

Identita `SYMBOL-a4f2c4cb825afdc6`.

```dart
/// HR03 (audit 2026-09-23, minimum bez migrace): referenční meze platí jen
/// pro jednotku, ke které byly zadané (katalog / uložený záznam / ručně).
/// Změní-li uživatel jednotku (HbA1c 48 mmol/mol → 6,5 %), staré meze 20–42
/// by u „6,5 %" ukázaly „pod normou" ⇒ meze se vyprázdní. Vrací `true`, když
/// je třeba meze smazat. Porovnání bez ohledu na velikost písmen a mezery.
bool mezeNeplatiProJednotku(String? jednotkaMezi, String novaJednotka)
```

Určí, zda nová jednotka po textové normalizaci neodpovídá známé jednotce referenčních mezí.

**Účinky, chyby a čas:** Neznámá původní jednotka null vrací false. Neprovádí číselnou konverzi; normalizuje pouze trim, malá písmena a běžné mezery.

**Návaznosti a ověření:** Pomocník HR03 pro vymazání neslučitelných mezí, zahrnutý do izolovaného Dartu.

<a id="symbol-37eec2c288637d28"></a>

### `mezeNeplatiProJednotku.norm`

Identita `SYMBOL-37eec2c288637d28`.

```dart
String norm(String u)
```

Ořízne okraje, převede text jednotky na malá písmena a odstraní všechny běžné mezery.

**Účinky, chyby a čas:** Vnitřní tabulátor ani všechny Unicode varianty jednotek nesjednotí; žádné vedlejší účinky.

**Návaznosti a ověření:** Lokální helper pro porovnání původní a nové jednotky.

<a id="symbol-36f3f5e79d4cc3f9"></a>

### `_ValueForm`

Identita `SYMBOL-36f3f5e79d4cc3f9`.

```dart
class _ValueForm
```

Spodní stavový formulář nového nebo existujícího výsledku.

**Účinky, chyby a čas:** Přijímá katalog a volitelnou existující mapu; sám neodesílá požadavek.

**Návaznosti a ověření:** Vrací mapu přes Navigator.pop, kterou zpracuje _openValueForm.

<a id="symbol-dcf8aec8fe21ebb2"></a>

### `_ValueForm.new`

Identita `SYMBOL-dcf8aec8fe21ebb2`.

```dart
const _ValueForm({required this.catalog, this.existing})
```

Uloží povinný katalog a volitelný existující výsledek.

**Účinky, chyby a čas:** Bez síťových účinků; null existing znamená režim založení.

**Návaznosti a ověření:** Inicializace controllerů patří stavu.

<a id="symbol-42cb95ac1778c051"></a>

### `_ValueForm.createState`

Identita `SYMBOL-42cb95ac1778c051`.

```dart
@override
  State<_ValueForm> createState()
```

Vrátí _ValueFormState s formulářovými controllery.

**Účinky, chyby a čas:** Bez uložení serverových dat.

**Návaznosti a ověření:** Framework pokračuje initState a build.

<a id="symbol-72aab5dd7f4dcf31"></a>

### `_ValueFormState`

Identita `SYMBOL-72aab5dd7f4dcf31`.

```dart
class _ValueFormState
```

Drží kód, datum, pět textových controllerů, klíč validace a jednotku, ke které aktuálně patří referenční meze. V současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)) drží také příznak `_lokalizovano`: předvyplněná čísla hodnoty a mezí převede jednou na desetinnou čárku podle jazyka ([`didChangeDependencies`](#symbol-def7ad1f34c53818), [`_ui`](#symbol-e45f09aaa7a79509)).

**Účinky, chyby a čas:** Načítá hodnoty z předaného katalogu nebo výsledku. Výstupem po Uložit je mapa všech viditelných polí, nikoli jen uživatelem změněných.

**Návaznosti a ověření:** Rozdělení validace mobil/server, rounding a datum popisuje technická kapitola a FIND-D3-201.

<a id="symbol-749a3102ba7168d3"></a>

### `_ValueFormState._isEdit`

Identita `SYMBOL-749a3102ba7168d3`.

```dart
bool get _isEdit
```

Vrací true, když widget.existing není null.

**Účinky, chyby a čas:** Čistá vlastnost bez dalších účinků; neurčuje existenci serverového řádku.

**Návaznosti a ověření:** Řídí zamknutí markeru, nadpis a vynechání source při odeslání.

<a id="symbol-4e15c8a66ba98cc9"></a>

### `_ValueFormState._onUnitChanged`

Identita `SYMBOL-4e15c8a66ba98cc9`.

```dart
/// HR03: změna jednotky ⇒ meze z jiné jednotky pryč (uživatel je může
  /// zadat znovu, pak patří k nové jednotce).
  void _onUnitChanged(String unit)
```

Když obě pole mezí jsou prázdná, zapomene jejich jednotku. Jinak při odlišné normalizované jednotce vymaže obě pole i vazbu jednotky.

**Účinky, chyby a čas:** Při stejné jednotce nic nemění; samotnou hodnotu výsledku nepřepočítá. Změny controllerů proběhnou v setState.

**Návaznosti a ověření:** Navázáno na změny pole Jednotka; původní tělo bylo vykonáno s náhradními controllery.

<a id="symbol-48f7774ec9b31f11"></a>

### `_ValueFormState._onUnitChanged.@setState:1`

Identita `SYMBOL-48f7774ec9b31f11`.

```dart
()
```

Vyprázdní oba controllery mezí a nastaví jejich známou jednotku na null.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState._onUnitChanged. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-c2b9e5eb4556e585"></a>

### `_ValueFormState._onRefChanged`

Identita `SYMBOL-c2b9e5eb4556e585`.

```dart
/// HR03: ručně zadané meze patří k jednotce, která je právě vyplněná.
  void _onRefChanged(String _)
```

Zapamatuje aktuální oříznutý text jednotky jako jednotku právě ručně upravovaných mezí.

**Účinky, chyby a čas:** Argument nového textu pole ignoruje; nevaliduje číslo ani nepřepočítá hodnoty.

**Návaznosti a ověření:** Obě mezní textová pole používají stejný callback.

<a id="symbol-e45f09aaa7a79509"></a>

### `_ValueFormState._ui`

Identita `SYMBOL-e45f09aaa7a79509`.

```dart
String _ui(String text)
```

Převede předvyplňovaný číselný text na desetinnou čárku podle jazyka, ale až po první lokalizaci formuláře.

**Účinky, chyby a čas:** Před nastavením `_lokalizovano` vrací text beze změny. Potom volá `desetinnaCarkaVTextuUi(context, text)`: v cs/sk nahradí tečku mezi číslicemi čárkou, v en a bez lokalizace text nemění. Hodnotu ani počet míst nemění. Platí v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)).

**Návaznosti a ověření:** Volá ji `didChangeDependencies` a `_applyMarker` při změně markeru. Čtení polí (`validator`, `_parse`) nahrazuje čárku tečkou, takže odeslaná hodnota se nemění.

<a id="symbol-def7ad1f34c53818"></a>

### `_ValueFormState.didChangeDependencies`

Identita `SYMBOL-def7ad1f34c53818`.

```dart
@override
  void didChangeDependencies()
```

Při prvním volání převede předvyplněnou hodnotu a obě referenční meze na desetinnou čárku podle jazyka aplikace.

**Účinky, chyby a čas:** Volá `super`; je-li `_lokalizovano` nastavené, hned skončí. Jinak příznak nastaví a texty hodnoty a obou mezí projde přes `_ui`. Převod proběhne jen jednou: změna jazyka během otevřeného formuláře text nepřevede zpět, čtení ale přijímá čárku i tečku. Uložená a odeslaná hodnota zůstává stejná, protože `_parse` i validátor hodnoty nahradí čárku tečkou před `double.tryParse`. Platí v současném kódu repozitáře (úprava `0e3e13f3d`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md)).

**Návaznosti a ověření:** Flutter lifecycle po `initState`. Zaokrouhlení předvyplnění na dvě místa zůstává (FIND-D3-201). Nečitelný text v mezích se odešle jako null bez hlášky (FIND-D3-899).

<a id="symbol-0ba26152f0e19450"></a>

### `_ValueFormState.initState`

Identita `SYMBOL-0ba26152f0e19450`.

```dart
@override
  void initState()
```

Existující mapu předvyplní včetně čísel a mezí přes _fmtNumOrEmpty, poznámky a data převedeného do místního času. Nový záznam začne prvním markerem katalogu.

**Účinky, chyby a čas:** Předvyplnění čísla zaokrouhlí nejvýše na dvě desetinná místa. Neplatné datum ponechá výchozí nynější datum. Chybějící texty a meze se stanou prázdnými.

**Návaznosti a ověření:** Původní tělo a následné odeslání potvrzují, že editace může změnit původní přesnost (FIND-D3-201).

<a id="symbol-4bcdfc561af9ad96"></a>

### `_ValueFormState._applyMarker`

Identita `SYMBOL-4bcdfc561af9ad96`.

```dart
void _applyMarker(String code)
```

Nastaví code a najde první odpovídající položku katalogu; z ní současně nahradí jednotku a oba mezní texty.

**Účinky, chyby a čas:** Při nenalezení použije prázdnou mapu a prázdná pole. Meze formátuje na nejvýše dvě desetinná místa, po lokalizaci formuláře přes [`_ui`](#symbol-e45f09aaa7a79509) s čárkou podle jazyka (současný kód repozitáře, úprava `0e3e13f3d`), a přiřadí je nové jednotce. Výsledek a poznámku nevynuluje.

**Návaznosti a ověření:** Volá inicializace nového záznamu a změna markeru.

<a id="symbol-e6b487597353dd0e"></a>

### `_ValueFormState._applyMarker.@firstWhere:1`

Identita `SYMBOL-e6b487597353dd0e`.

```dart
(e)
```

Porovná code položky katalogu přesnou shodou s právě zvoleným kódem.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState._applyMarker. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-475b7d28e33d3681"></a>

### `_ValueFormState._applyMarker.@orElse:1`

Identita `SYMBOL-475b7d28e33d3681`.

```dart
()
```

Vrátí prázdnou mapu při nenalezeném markeru, takže návazné jednotky a meze budou prázdné.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState._applyMarker. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-776f24182aa81d61"></a>

### `_ValueFormState.dispose`

Identita `SYMBOL-776f24182aa81d61`.

```dart
@override
  void dispose()
```

Uvolní controller hodnoty, jednotky, dolní/horní meze a poznámky a poté rodičovský stav.

**Účinky, chyby a čas:** Neukládá změny; zavření formuláře bez odeslání je zahodí.

**Návaznosti a ověření:** Počet a uvolnění pěti controllerů ověřeno na náhradních nosičích.

<a id="symbol-c65a7e66cef0cf3b"></a>

### `_ValueFormState._parse`

Identita `SYMBOL-c65a7e66cef0cf3b`.

```dart
double? _parse(TextEditingController c)
```

Ořízne text controlleru; prázdný text vrátí jako null, jinak nahradí čárku tečkou a použije double.tryParse.

**Účinky, chyby a čas:** Neplatný volitelný mezní text se také stane null. Samotný helper nekontroluje konečnost, kladnost ani pořadí mezí.

**Návaznosti a ověření:** Číslo hlavní hodnoty má v build vlastní validator, volitelné meze samostatný číselný validator nemají.

<a id="symbol-ca621f2131d5bb7b"></a>

### `_ValueFormState._pickDate`

Identita `SYMBOL-ca621f2131d5bb7b`.

```dart
Future<void> _pickDate()
```

Otevře systémový Flutter kalendář od roku 2000 do aktuálního dne s dosud vybraným datem.

**Účinky, chyby a čas:** Při výběru datum nahradí, při zrušení je zachová. Po await zde není vlastní mounted kontrola.

**Návaznosti a ověření:** Pozdější _submit datum převede na poledne UTC; picker sám server nic neukládá.

<a id="ui-2dda49290082eb78"></a>

**Místo otevření (výběr data)** `UI-2dda49290082eb78` · `showDatePicker` · `mobile/lib/presentation/pages/labs/labs_page.dart:743`: ve formuláři laboratorní hodnoty otevře kalendář od roku 2000 do dneška s dosud zvoleným datem odběru. Zvolené datum přepíše datum ve formuláři, zrušení ho ponechá; odeslání formuláře je samostatný krok.

<a id="symbol-25d8388e7f3d7525"></a>

### `_ValueFormState._pickDate.@setState:1`

Identita `SYMBOL-25d8388e7f3d7525`.

```dart
()
```

Uloží nenulově vybrané datum do _takenAt; žádný serverový požadavek.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState._pickDate. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-95d8884aa295df41"></a>

### `_ValueFormState._submit`

Identita `SYMBOL-95d8884aa295df41`.

```dart
void _submit()
```

Nejprve validuje formulář a přítomný kód. Sestaví mapu kódu, čísla, oříznuté jednotky, obou mezí, UTC poledne zvoleného dne a poznámky; při založení přidá source=manual.

**Účinky, chyby a čas:** Prázdná poznámka a neparsovatelná/nevložená mez jsou null. Při editaci source vynechá. Zavře dialog s mapou ještě před síťovým uložením; datum není přesný čas odběru.

**Návaznosti a ověření:** Původní metoda byla vykonána s náhradní validací a Navigatorem; síťové tělo pak beze změn předá API klient.

<a id="symbol-bc4d624e83bca608"></a>

### `_ValueFormState.build`

Identita `SYMBOL-bc4d624e83bca608`.

```dart
@override
  Widget build(BuildContext context)
```

Vykreslí marker, hodnotu, jednotku, volitelné meze, datum a poznámku, zrušení a uložení. Upravovanému záznamu zamkne marker a přidá neznámý kód do položek dropdownu.

**Účinky, chyby a čas:** Hodnotu a meze při psaní omezuje na číslice, tečku a čárku; hlavní value musí jít parsovat, jednotka nesmí být prázdná. Meze nemají vlastní validator, jednotka a poznámka zde nemají serverové délkové limity. Banner nepředstavuje souhlas.

**Návaznosti a ověření:** Počet decimals z katalogu se zde nepoužívá pro formátování. Test neprovedl Flutter vykreslení ani klávesnici.

<a id="symbol-c4886e5d688ed48a"></a>

### `_ValueFormState.build.@any:1`

Identita `SYMBOL-c4886e5d688ed48a`.

```dart
(m)
```

Ověří, zda katalog obsahuje aktuální kód; při absenci UI přidá položku pro historický neznámý marker.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-9c4a41a43070f514"></a>

### `_ValueFormState.build.@callback:1`

Identita `SYMBOL-9c4a41a43070f514`.

```dart
(v)
```

Při novém nenulovém výběru markeru vyvolá setState a _applyMarker. V režimu editace není tento callback aktivní.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-9c87463e67a1c69b"></a>

### `_ValueFormState.build.@callback:1.@setState:1`

Identita `SYMBOL-9c87463e67a1c69b`.

```dart
()
```

Spustí _applyMarker pro nový kód, což nahradí kód, jednotku a mezní texty.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-7a723cf30b556c70"></a>

### `_ValueFormState.build.@validator:1`

Identita `SYMBOL-7a723cf30b556c70`.

```dart
(v)
```

Prázdný nebo null kód odmítne textem Vyberte marker, jinak vrátí null bez chyby.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-a450398f493f3aab"></a>

### `_ValueFormState.build.@validator:2`

Identita `SYMBOL-a450398f493f3aab`.

```dart
(v)
```

Nahradí čárku tečkou a zkusí double.tryParse. Při neúspěchu vrátí Zadejte číslo; neověřuje rozsah markeru ani pořadí mezí.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-fe68f63413a42767"></a>

### `_ValueFormState.build.@validator:3`

Identita `SYMBOL-fe68f63413a42767`.

```dart
(v)
```

Jednotku null nebo prázdnou po trim odmítne pomlčkou jako chybovým textem; jinak vrací null.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-59a6c4da87fcc4aa"></a>

### `_ValueFormState.build.@onPressed:1`

Identita `SYMBOL-59a6c4da87fcc4aa`.

```dart
()
```

Zavře formulář přes Navigator.pop bez mapy, což rodič chápe jako zrušení bez uložení.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _ValueFormState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-04e61c91410dd545"></a>

### `_UploadSheet`

Identita `SYMBOL-04e61c91410dd545`.

```dart
class _UploadSheet
```

Spodní formulář pro druh, volitelné datum a volbu fotoaparátu či galerie.

**Účinky, chyby a čas:** Nevybírá ani nenahrává soubor; vrací jen mapu voleb.

**Návaznosti a ověření:** Vlastní picker a upload provede _pickAndUpload v rodiči.

<a id="symbol-0bf896eb80adf282"></a>

### `_UploadSheet.new`

Identita `SYMBOL-0bf896eb80adf282`.

```dart
const _UploadSheet()
```

Vytvoří neměnnou instanci formuláře bez vstupních parametrů.

**Účinky, chyby a čas:** Bez datových a síťových účinků.

**Návaznosti a ověření:** Stav začíná druhem lab_report a prázdným datem.

<a id="symbol-2707c1fbec949b4f"></a>

### `_UploadSheet.createState`

Identita `SYMBOL-2707c1fbec949b4f`.

```dart
@override
  State<_UploadSheet> createState()
```

Vrátí _UploadSheetState.

**Účinky, chyby a čas:** Bez nahrání dokumentu.

**Návaznosti a ověření:** Framework poté vykreslí aktuální volby.

<a id="symbol-5a1e5e9ff71d203c"></a>

### `_UploadSheetState`

Identita `SYMBOL-5a1e5e9ff71d203c`.

```dart
class _UploadSheetState
```

Drží druh dokumentu s výchozím lab_report a nepovinné datum.

**Účinky, chyby a čas:** Mobilní výchozí druh se liší od serverového other při nepředaném poli. Nemá linked_lab_id ani výběr libovolného souboru.

**Návaznosti a ověření:** Změny jsou místní do zavření formuláře s mapou.

<a id="symbol-98c9e483d2a53826"></a>

### `_UploadSheetState._pickDate`

Identita `SYMBOL-98c9e483d2a53826`.

```dart
Future<void> _pickDate()
```

Nabídne datum od roku 2000 do nynějška, předvyplněné uloženou volbou nebo dneškem.

**Účinky, chyby a čas:** Při výběru nastaví datum, zrušení zachová dosavadní stav. Neodesílá serverový požadavek.

**Návaznosti a ověření:** Kalendářní datum dokumentu zůstane datumovým řetězcem, nepřevádí se na UTC poledne jako laboratorní výsledek.

<a id="ui-e4f0c42526040156"></a>

**Místo otevření (výběr data)** `UI-e4f0c42526040156` · `showDatePicker` · `mobile/lib/presentation/pages/labs/labs_page.dart:974`: v panelu nahrání dokumentu otevře kalendář od roku 2000 do dneška, předvyplněný zvoleným datem nebo dneškem. Zvolené datum se později pošle jako datum dokumentu, zrušení ponechá dosavadní volbu (i prázdnou).

<a id="symbol-b6fafa9589076277"></a>

### `_UploadSheetState._pickDate.@setState:1`

Identita `SYMBOL-b6fafa9589076277`.

```dart
()
```

Uloží vybrané datum do _takenAt, pouze v místním formuláři.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _UploadSheetState._pickDate. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-003ebc41cbddbd91"></a>

### `_UploadSheetState._pop`

Identita `SYMBOL-003ebc41cbddbd91`.

```dart
void _pop(String source)
```

Zavře formulář s mapou source, kind a volitelným taken_at ve formátu YYYY-MM-DD.

**Účinky, chyby a čas:** Nevyvolá picker přímo a neobsahuje data souboru; null datum je legitimní.

**Návaznosti a ověření:** Volají tlačítka Vyfotit a Z galerie, rodič potom spustí _pickAndUpload.

<a id="symbol-9dd6f412a8323c86"></a>

### `_UploadSheetState.build`

Identita `SYMBOL-9dd6f412a8323c86`.

```dart
@override
  Widget build(BuildContext context)
```

Zobrazí česky druh dokumentu, volitelné datum, informační text a dvě tlačítka pro fotoaparát/galerii.

**Účinky, chyby a čas:** Nabízí čtyři druhy z lokální mapy. Text o PDF přes galerii není dokladem obecného PDF pickeru, protože následující cesta používá ImagePicker.pickImage.

**Návaznosti a ověření:** Navázáno na stav formuláře; skutečné systémové dialogy nebyly vykonány.

<a id="symbol-fc01102f19564909"></a>

### `_UploadSheetState.build.@onChanged:1`

Identita `SYMBOL-fc01102f19564909`.

```dart
(v)
```

Při změně dropdownu přepíše druh v setState; null nahradí hodnotou other.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _UploadSheetState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-4068a8553b2c3240"></a>

### `_UploadSheetState.build.@onChanged:1.@setState:1`

Identita `SYMBOL-4068a8553b2c3240`.

```dart
()
```

Nastaví _kind na zvolený text nebo other; nevaliduje jej proti serveru.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _UploadSheetState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-c7107a54071bc919"></a>

### `_UploadSheetState.build.@onPressed:1`

Identita `SYMBOL-c7107a54071bc919`.

```dart
()
```

Zavře nabídku přes _pop s příznakem camera; rodič následně spustí fotoaparát.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _UploadSheetState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-5919e92fc75b0edd"></a>

### `_UploadSheetState.build.@onPressed:2`

Identita `SYMBOL-5919e92fc75b0edd`.

```dart
()
```

Zavře nabídku přes _pop s příznakem gallery; rodič následně spustí výběr obrázku.

**Účinky, chyby a čas:** Lokální tělo callbacku; časové podmínky, chyby a případná následná síťová akce jsou popsány u jeho nadřazené metody.

**Návaznosti a ověření:** Součást _UploadSheetState.build. Má samostatnou inventurní identitu; neznamená nezávislou produktovou funkci ani samostatně provedený widgetový test.

<a id="symbol-1ade1d4b7812801d"></a>

### `_fmtNum`

Identita `SYMBOL-1ade1d4b7812801d`.

```dart
String _fmtNum(double v)
```

Celé číslo vypíše bez desetinných míst; jiné číslo zaokrouhlí na dvě místa a odstraní jedinou koncovou nulu.

**Účinky, chyby a čas:** Používá tečku bez lokalizace a nebere decimals z katalogu. Například 6.1234 → 6.12 a 1.999 → 2.0. Bez vedlejších účinků.

**Návaznosti a ověření:** Společný helper vykreslení i předvyplnění editace; jeho použití při editaci může změnit následně odeslané číslo.

<a id="symbol-53a77562729a8c45"></a>

### `_fmtNumOrEmpty`

Identita `SYMBOL-53a77562729a8c45`.

```dart
String _fmtNumOrEmpty(double? v)
```

Pro null vrátí prázdný řetězec, jinak zavolá _fmtNum.

**Účinky, chyby a čas:** Odlišuje chybějící mez od číselné nuly; dědí zaokrouhlení.

**Návaznosti a ověření:** Předvyplňuje textové controllery hodnoty a mezí.

<a id="symbol-ed7b88f48bacc5b4"></a>

### `_fmtDate`

Identita `SYMBOL-ed7b88f48bacc5b4`.

```dart
/// ISO datetime string → 'd.M.yyyy' (lokální čas). Prázdné → '—'.
String _fmtDate(String? iso)
```

Parsuje textový čas, převede jej do místního pásma a vypíše d.M.yyyy.

**Účinky, chyby a čas:** Null, prázdný nebo neparsovatelný text zobrazí jako pomlčku. Výsledek závisí na pásmu telefonu; čas se v zobrazení zahodí.

**Návaznosti a ověření:** Použit pro taken_at laboratorní hodnoty a náhradní uploaded_at dokumentu.

<a id="symbol-55e7d01d8dd3bec5"></a>

### `_fmtDateOnly`

Identita `SYMBOL-55e7d01d8dd3bec5`.

```dart
/// 'YYYY-MM-DD' (nebo ISO) → 'd.M.yyyy'; null/prázdné → null.
String? _fmtDateOnly(String? raw)
```

Parsuje textové datum/čas a přímo vypíše jeho day.month.year, bez dalšího toLocal.

**Účinky, chyby a čas:** Null, prázdný či neplatný vstup vrací null, aby karta mohla použít náhradní datum nahrání.

**Návaznosti a ověření:** U běžného YYYY-MM-DD zachová kalendářní datum; není totožný s _fmtDate.

<a id="symbol-e72918090b141607"></a>

### `_fmtDateOnlyFromDate`

Identita `SYMBOL-e72918090b141607`.

```dart
/// DateTime → 'd.M.yyyy' (default) nebo ISO 'YYYY-MM-DD' (iso:true).
String _fmtDateOnlyFromDate(DateTime d, {bool iso = false})
```

Z DateTime vezme kalendářní složky a vrátí d.M.yyyy nebo při iso=true YYYY-MM-DD s doplněným měsícem a dnem.

**Účinky, chyby a čas:** Nepřevádí časové pásmo a nezapisuje data.

**Návaznosti a ověření:** Používá zobrazení datumových polí a payload uploadu.

<a id="symbol-51a4f063645bac06"></a>

### `_fmtBytes`

Identita `SYMBOL-51a4f063645bac06`.

```dart
String _fmtBytes(int bytes)
```

Velikost pod 1024 zobrazí v B, pod 1024² v celých kB, jinak MB na jedno desetinné místo.

**Účinky, chyby a čas:** Používá binární dělítka 1024, ačkoli popisky jsou kB/MB. Nevaliduje záporný vstup; nezaručuje přesnou velikost zobrazeného zaokrouhleného textu.

**Návaznosti a ověření:** Pomocná informace k metadatům dokumentu; serverový limit se počítá z přesných bajtů.


**Přezkum dotčených modulů 22. října:** celý zdrojový rozdíl je doložený. Starší identity a vymezené runtime důkazy zůstávají zachované. [Nové souhrny a přesné meze kontroly](../../vyvoj/overeni-dokumentace.md#overeni-hba1c-iob-souhrny).
