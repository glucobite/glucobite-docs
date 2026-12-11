# Moje data: exportní a účtový klient

[Reference](../README.md) · [Technický průchod](../../technika/moje-data-mobil.md) · [Návod](../../uzivatel/ucet-a-data.md)

Úplný výklad 11 symbolů klienta. HTTP byl vykonán jen přes explicitní paměťovou náhradu.

## Modul `mobile/lib/data/remote/data_subject_api_client.dart`

<a id="symbol-8ad5b32e102b3fc2"></a>
### `DataSubjectApiClient`

**ID:** `SYMBOL-8ad5b32e102b3fc2` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:3`

```dart
class DataSubjectApiClient
```

Obálka tří účtových operací: export, deaktivace a výmaz. Odděluje HTTP kontrakt od dialogů MyDataPage.

**Vstupy, výsledek, účinky a meze:** Drží injektované Dio a relativní cesty. Autentizaci zajišťuje sdílená síťová vrstva; sám nevybírá ID uživatele, neukládá heslo ani nespravuje místní data. Chyby předává volajícímu.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-b4646dcb9c89b8dd"></a>
### `DataSubjectApiClient.new`

**ID:** `SYMBOL-b4646dcb9c89b8dd` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:24`

```dart
DataSubjectApiClient({required this.dio})
```

Převezme již připravený HTTP klient.

**Vstupy, výsledek, účinky a meze:** Povinné Dio uloží bez síťového požadavku či vlastní validace jeho konfigurace. Životní cyklus klienta neukončuje.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-f7361861097453bd"></a>
### `DataSubjectApiClient.exportAll`

**ID:** `SYMBOL-f7361861097453bd` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:38`

```dart
Future<DataExportFile> exportAll({
    String format = 'zip',
    void Function(int received, int total)? onProgress,
  })
```

Stáhne export do paměti a vrátí bajty s návrhem názvu.

**Vstupy, výsledek, účinky a meze:** GET s query format, default zip; jiné hodnoty lokálně neodmítá. ResponseType.bytes, send/receive timeout 5 minut; nepřepisuje connect timeout. Předá progress callback, null tělo změní na prázdný seznam. Celý přijatý obsah drží v paměti, ačkoli server může odesílat proud. Neověří MIME, ZIP obsah ani neprázdnost. Chyba Dio se šíří.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-4968e398a9cfa25c"></a>
### `DataSubjectApiClient.deactivateAccount`

**ID:** `SYMBOL-4968e398a9cfa25c` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:64`

```dart
Future<void> deactivateAccount()
```

Odešle žádost o deaktivaci současného účtu.

**Vstupy, výsledek, účinky a meze:** POST bez těla; po úspěšném návratu ignoruje obsah odpovědi. Místní odhlášení provádí až MyDataPage. Nemá vlastní zámek, retry ani kontrolu generace účtu.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-a6df71cafb5121be"></a>
### `DataSubjectApiClient.deleteAccount`

**ID:** `SYMBOL-a6df71cafb5121be` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:69`

```dart
Future<AccountDeleteResult> deleteAccount({required String password})
```

Odešle výslovné potvrzení a heslo pro serverové znovuověření před výmazem.

**Vstupy, výsledek, účinky a meze:** DELETE /account s confirm=true a nezměněným heslem. Z odpovědi čte pouze total_rows/files_deleted jako num→int, null dává nulu. Nepřijímá textové číslo; to vyvolá chybu až po úspěšné HTTP odpovědi. Záporné hodnoty neodmítá, status ani files_cleanup_pending nevyhodnocuje. Sám nic místně nemaže.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-4719e14428bd986c"></a>
### `DataSubjectApiClient._fileNameFrom`

**ID:** `SYMBOL-4719e14428bd986c` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:86`

```dart
static String _fileNameFrom(Headers headers, String format)
```

Vybere a omezí název souboru z Content-Disposition.

**Vstupy, výsledek, účinky a meze:** Regulární výraz hledá malé filename=, nikoli filename*= nebo velké FILENAME. Ukončí jméno u uvozovky či středníku, trimuje a všechny znaky mimo ASCII word, tečku a pomlčku nahradí podtržítkem. Ponechá samotné tečky; další ochranu má UI. Fallback glucobite_data_<místní datum>.\<format> používá DateTime.now. Nekóduje zpět RFC5987 ani neověřuje příponu.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-e048755775f1d19a"></a>
### `DataExportFile`

**ID:** `SYMBOL-e048755775f1d19a` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:104`

```dart
class DataExportFile
```

Výsledek exportního klienta: přijatý seznam bajtů a název.

**Vstupy, výsledek, účinky a meze:** Dvě final reference nejsou hluboká neměnnost; předaný List může jeho držitel dále měnit. Typ nezapisuje soubor, nerozbaluje archiv a neobsahuje identitu účtu.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-52ff86a9aa4f81b1"></a>
### `DataExportFile.new`

**ID:** `SYMBOL-52ff86a9aa4f81b1` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:106`

```dart
const DataExportFile({required this.bytes, required this.fileName})
```

Spojí bajty a název exportu.

**Vstupy, výsledek, účinky a meze:** Oba parametry jsou povinné, bez kopie či validace obsahu a jména. Const lze použít pro konstantní syntetická data.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-a0fa20bf6fdce71f"></a>
### `DataExportFile.sizeBytes`

**ID:** `SYMBOL-a0fa20bf6fdce71f` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:111`

```dart
int get sizeBytes
```

Vrátí délku aktuálního seznamu bajtů.

**Vstupy, výsledek, účinky a meze:** Výstup int je počet přijatých bajtů, nikoli počet záznamů nebo deklarovaný Content-Length. Prázdný seznam vrací nulu; bez vedlejších účinků.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-1d3842b65cf0b331"></a>
### `AccountDeleteResult`

**ID:** `SYMBOL-1d3842b65cf0b331` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:114`

```dart
class AccountDeleteResult
```

Malý mobilní výsledek serverového výmazu.

**Vstupy, výsledek, účinky a meze:** Uchovává jen počty řádků a smazaných souborů pro zprávu. Nemá pole pro nedokončený úklid, seznam tabulek ani důkaz odvolání všech externích kopií.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

<a id="symbol-f97184b9d329fb03"></a>
### `AccountDeleteResult.new`

**ID:** `SYMBOL-f97184b9d329fb03` · **Umístění:** `mobile/lib/data/remote/data_subject_api_client.dart:116`

```dart
const AccountDeleteResult({
    required this.totalRows,
    required this.filesDeleted,
  })
```

Převezme oba počty pro potvrzovací zprávu.

**Vstupy, výsledek, účinky a meze:** Povinné int parametry nevaliduje na nezápornost. Nemá vedlejší účinky; vzniká až v deleteAccount po parsování odpovědi.

**Souvislosti:** [Moje data: průchod a meze](../../technika/moje-data-mobil.md) obsahuje volající, rozlišení serveru/telefonu, chybové větve, časovou osu a rozsah 77 izolovaných kontrol. Vazby na klinické algoritmy nejsou přímé; operace mění dostupnost jejich podkladů. Platnost dle [matice vydání](../../zmeny/vydani.md).

