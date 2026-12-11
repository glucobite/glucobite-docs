# Řízení stavu a trezor odvolacího kódu

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Tato reference popisuje 38 jednotlivých definic a 14 doplňkových polí. Aktuální pracovní snímek z 25. 10. 2026 navazuje na datovaný historický rozbor core107: tři nové zdrojové otisky mají jediný nový úspěšný pasivní AST se 113 definicemi a 110 poli. Původní identity zůstávají zachované. První neúspěšný start nástroje skončil před otevřením zdrojů a je uchován odděleně; žádný dřívější úspěšný parser se neopakoval. Aplikace ani test nebyly vykonány. Ostatní dříve přijaté definice v tomto dokumentu si zachovávají původní důkaz. Pole se nepřičítají jako funkce. [Souvislý technický kontrakt](../../technika/darovani-dat-mobil-core.md) rozlišuje modelové příznaky od doručení; dostupnost konkrétní instalace určuje [matice vydání](../../zmeny/vydani.md).

- [Datové modely a REST klient darování](darovani-dat-modely-a-api.md)
- [Hlavní stránka a změna nastavení darování](darovani-dat-stranka.md)
- [Sedmikrokový průvodce darováním](darovani-dat-pruvodce.md)
- [Texty, kategorie a karta odvolacího kódu](darovani-dat-komponenty.md)
- [Zdrojové testy mobilního darování](darovani-dat-testy.md)

## Jednotlivé definice

<a id="symbol-4079cf8747d8ff0c"></a>

### `SdileniSouboru`

**ID:** `SYMBOL-4079cf8747d8ff0c` · **Druh:** typedef · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:13–14`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
typedef SdileniSouboru = Future<void> Function(String cesta);
```

**Účel:** Vymezuje předání jednoho místního souboru zvolenému sdílecímu mechanismu.

**Vstupy:** Jediná cesta souboru String cesta; název je již součástí cesty.

**Výstup:** Future bez hodnoty.

**Postup:** Typ funkce dovoluje nahradit systémové sdílení injektovanou implementací.

**Vedlejší účinky:** Samotná definice nic nesdílí.

**Chyby a meze:** Dokončení Future nezaručuje přijetí výzkumným příjemcem.

**Volající a návaznosti:** DarovaniCubit konstruktor/stahnoutASdilet a injektovatelný předvýmazový helper.

**Čas a souběh:** Nemá smlouvu rušení ani potvrzení doručení.
<a id="symbol-89dea0d0f6744ce4"></a>

### `_sdilejSystemove`

**ID:** `SYMBOL-89dea0d0f6744ce4` · **Druh:** function · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:16–20`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<void> _sdilejSystemove(String cesta)
```

**Účel:** Otevře systémové sdílení exportovaného balíčku.

**Vstupy:** Jediná cesta místního souboru String cesta.

**Výstup:** Dokončení Share.shareXFiles.

**Postup:** Vytvoří XFile s MIME application/octet-stream a předá seznam s jediným souborem.

**Vedlejší účinky:** Volá systémový sdílecí plugin; soubor nemaže.

**Chyby a meze:** Výjimka se propaguje do obalu akce; úspěch pluginu není důkaz odeslání ani importu.

**Volající a návaznosti:** Výchozí SdileniSouboru v DarovaniCubit.

**Čas a souběh:** Čeká na plugin; nedrží generaci účtu.
<a id="symbol-4a1407d9d55803fd"></a>

### `DarovaniCubit`

**ID:** `SYMBOL-4a1407d9d55803fd` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:22–203`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
class DarovaniCubit extends Cubit<DarovaniState>
```

**Účel:** Řídí načítání stavu a samostatné operace stránky darování.

**Vstupy:** DonationApiClient, úložiště kódu, poskytovatel exportního adresáře a sdílení.

**Výstup:** Proud DarovaniState a výsledky DarovaniVysledek.

**Postup:** Odděluje načtení statusu od změnových akcí s příznakem pracuje. Odeslání dat a odvolání vrací odlišné typy DTO; jeOk neurčuje vnořený výsledek odvolací zprávy.

**Vedlejší účinky:** Může provést HTTP, práci s trezorem, místní soubory a systémové sdílení.

**Chyby a meze:** Zavření Cubitu zamezí emit, nikoli pokračování již rozběhnutých vedlejších účinků.

**Volající a návaznosti:** DarovaniPage, podstránka změny nastavení a dočasný Cubit v nabidnoutOdvolaniPredVymazem.

**Čas a souběh:** Nemá epochu účtu, pořadové číslo načtení ani společnou transakci.
<a id="symbol-6a30d299c08a27a8"></a>

### `DarovaniCubit.new`

**ID:** `SYMBOL-6a30d299c08a27a8` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:27–36`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DarovaniCubit({ required DonationApiClient api, OdvolaciKodUloziste? uloziste, Future<Directory> Function()? adresar, SdileniSouboru? sdilej, })
```

**Účel:** Sestaví řadič s výchozími nebo testem dodanými závislostmi.

**Vstupy:** Povinný api a nepovinné uloziste, adresar a sdilej.

**Výstup:** Cubit s výchozím DarovaniState.

**Postup:** Uloží _api; úložiště nahradí OdvolaciKodUloziste, adresar nahradí AccountSwitchCleanup.adresarExportu a sdilej funkcí _sdilejSystemove.

**Vedlejší účinky:** Samotný konstruktor nezahajuje načítání.

**Chyby a meze:** Vytvoření závislosti může selhat; konstruktor nepokrývá všechna budoucí pluginová selhání.

**Volající a návaznosti:** DarovaniPage.build v callbacku BlocProvider.create, předvýmazová nabídka a syntetické zdrojové testy.

**Čas a souběh:** Načtení spouští teprve volající nacti.
<a id="symbol-e030e33dbecddc54"></a>

### `DarovaniCubit._e`

**ID:** `SYMBOL-e030e33dbecddc54` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:46–49`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
void _e(DarovaniState s)
```

**Účel:** Potlačí publikaci nového stavu po uzavření řadiče.

**Vstupy:** Nový DarovaniState.

**Výstup:** Bez návratové hodnoty.

**Postup:** Ověří !isClosed a pak emit.

**Vedlejší účinky:** Mění proud stavu pouze při otevřeném Cubitu.

**Chyby a meze:** Kontrola neruší HTTP, zápis souboru nebo trezoru, které již proběhly.

**Volající a návaznosti:** nacti a _akce.

**Čas a souběh:** Jde o bránu publikace, nikoli o zámek nebo identitu účtu.
<a id="symbol-931cfd96248e9f81"></a>

### `DarovaniCubit.nacti`

**ID:** `SYMBOL-931cfd96248e9f81` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:51–78`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<void> nacti()
```

**Účel:** Načte status, seznam balíčků a přítomnost místního kódu.

**Vstupy:** Aktuální klient a trezor; bez parametrů.

**Výstup:** Future bez hodnoty a nový stav stránky.

**Postup:** Nastaví načítání a smaže chybu; status je povinný. Seznam načte zvlášť, jeho selhání zaznamená a použije prázdný seznam; potom čte příznak trezoru.

**Vedlejší účinky:** Dvě HTTP čtení a jedno čtení bezpečného úložiště.

**Chyby a meze:** Chyba statusu ukončí načítání chybovým stavem; chyba seznamu může vypadat jako žádné balíčky.

**Volající a návaznosti:** Otevření/Obnovit/návrat průvodce, úspěšné původní změnové akce a nové send metody i po chybě výsledku _akce.

**Čas a souběh:** Souběžná načtení nejsou seřazena; starší odpověď může přepsat novější stav.
<a id="symbol-1f56a3b13a3fbcca"></a>

### `DarovaniCubit._akce`

**ID:** `SYMBOL-1f56a3b13a3fbcca` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:80–96`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<T>> _akce<T>( Future<T> Function() f, { bool noveRozhrani = false, })
```

**Účel:** Společně zachytí chyby změnových a souborových operací.

**Vstupy:** Future\<T> Function() f a noveRozhrani bool=false.

**Výstup:** DarovaniVysledek\<T> s hodnotou nebo kódem chyby.

**Postup:** Při state.pracuje okamžitě vrátí nevime. Jinak publikuje pracuje=true, await f a vrátí ok; chybu přeloží kodDuvodu(noveRozhrani: flag), finally vrátí pracuje=false.

**Vedlejší účinky:** Publikuje stav pracuje; ostatní účinky určuje předaná operace.

**Chyby a meze:** Při odmítnutí souběhu nepřidává frontu. Nevrací původní výjimku.

**Volající a návaznosti:** pozastavit, vytvoritTed, smazatBalicek, nahledBalicku, stahnoutASdilet, odeslatBalicek, odeslatOdvolani, ulozitNastaveni a odvolat.

**Čas a souběh:** Zámek skončí před navazujícím nacti, takže obnova a další akce se mohou překrývat.
<a id="symbol-f80f78726c6cbf26"></a>

### `DarovaniCubit.pozastavit`

**ID:** `SYMBOL-f80f78726c6cbf26` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:98–103`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationStatus>> pozastavit()
```

**Účel:** Požádá server o pozastavení dalšího darování a obnoví stránku.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek disable.

**Postup:** Spustí api.disable v _akce; při jeOk znovu načte stav.

**Vedlejší účinky:** HTTP změna serverového příznaku a následná čtení.

**Chyby a meze:** Pauza není odvolání souhlasu a neodstraní již sdílené kopie; obnova může selhat po úspěšné změně.

**Volající a návaznosti:** Přepínač pozastavení v _Obsah.

**Čas a souběh:** Oddělený požadavek a obnova bez rollbacku.
<a id="symbol-292899c0b257613b"></a>

### `DarovaniCubit.kodZTelefonu`

**ID:** `SYMBOL-292899c0b257613b` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:105–106`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<String?> kodZTelefonu()
```

**Účel:** Vrátí uložený odvolací kód pro zobrazení na stránce.

**Vstupy:** Bez parametrů.

**Výstup:** Future<String?>.

**Postup:** Přímo deleguje nacti na úložiště kódu.

**Vedlejší účinky:** Čte trezor.

**Chyby a meze:** Null pokrývá chybějící, prázdný i nečitelný kód; příčiny nerozlišuje.

**Volající a návaznosti:** _Obsah._zobrazitKod v hlavní stránce; nevolá se při samotném vykreslení kódu.

**Čas a souběh:** Není součástí zámku pracuje.
<a id="symbol-95301855a5b05151"></a>

### `DarovaniCubit.vytvoritTed`

**ID:** `SYMBOL-95301855a5b05151` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:108–112`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationPackage>> vytvoritTed()
```

**Účel:** Požádá o vytvoření balíčku a obnoví přehled.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek api.buildPackage.

**Postup:** Použije _akce a při úspěchu nacti.

**Vedlejší účinky:** Zahájí serverový požadavek tvorby.

**Chyby a meze:** Přijetí požadavku není hotový balíček ani jeho odeslání.

**Volající a návaznosti:** Tlačítko Vytvořit nyní na hlavní stránce.

**Čas a souběh:** Serverová tvorba může doběhnout až po této Future.
<a id="symbol-18a7c48eedf15713"></a>

### `DarovaniCubit.smazatBalicek`

**ID:** `SYMBOL-18a7c48eedf15713` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:114–123`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<bool>> smazatBalicek(DonationPackage p)
```

**Účel:** Požádá o serverové smazání vybraného balíčku a při bezvýjimečném návratu obnoví stránku.

**Vstupy:** DonationPackage; id je nullable int. Metoda odmítá pouze null a neověřuje kladnost ani přípustný rozsah ID.

**Výstup:** Výsledek mazání a případná obnova.

**Postup:** Při null id vrátí nevime; jinak spustí delete v _akce a na úspěch nacti.

**Vedlejší účinky:** Serverové DELETE; nemaže dříve exportovaný místní soubor.

**Chyby a meze:** Výsledek true znamená návrat DELETE bez výjimky. Není ověřením fyzického smazání souboru nebo všech kopií; chybu ID/HTTP neřeší náhradním hledáním.

**Volající a návaznosti:** _BalicekKarta potvrzené smazání.

**Čas a souběh:** Samostatná změna a obnova; bez společné transakce.
<a id="symbol-3cade793ba5bd4a7"></a>

### `DarovaniCubit.smazatBalicek.@_akce:1`

**ID:** `SYMBOL-3cade793ba5bd4a7` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:117–120`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-cubit.provede-konkretni-serverove-smazani-pod-priznakem-pracuje`.

**Účel:** Provede konkrétní serverové smazání pod příznakem pracuje.

**Vstupy:** Zachycené id:int po konkrétní null kontrole rodiče; nulové/záporné id zde samo nezakazuje.

**Výstup:** True po úspěšném DELETE.

**Postup:** Await api.deletePackage(id), kde lokální id už prošlo null kontrolou; potom return true.

**Vedlejší účinky:** Volá serverový DELETE; skutečný serverový úklid a jeho meze mají vlastní důkaz.

**Chyby a meze:** Výjimku převádí nadřazená _akce.

**Volající a návaznosti:** smazatBalicek → _akce.

**Čas a souběh:** Čeká na DELETE; nečeká na likvidaci sdílených kopií.
<a id="symbol-1aaa0b0975cb5f1f"></a>

### `DarovaniCubit.nahledBalicku`

**ID:** `SYMBOL-1aaa0b0975cb5f1f` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:125–129`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<String>> nahledBalicku(DonationPackage p)
```

**Účel:** Získá textový náhled již vytvořeného balíčku.

**Vstupy:** DonationPackage; kontroluje id proti null.

**Výstup:** Výsledek se String náhledu.

**Postup:** Odmítne chybějící id a jinak předá čtení náhledu do _akce.

**Vedlejší účinky:** HTTP čtení; žádné stažení šifrovaného souboru.

**Chyby a meze:** Chyba nebo chybějící preview se projeví kódem; odvolací balíček nemusí mít náhled.

**Volající a návaznosti:** Dialog náhledu _BalicekKarta.

**Čas a souběh:** Používá stejný zámek pracuje jako změnové akce.
<a id="symbol-893e0d650c375c81"></a>

### `DarovaniCubit.nahledBalicku.@_akce:1`

**ID:** `SYMBOL-893e0d650c375c81` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:128–128`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-cubit.deleguje-konkretni-cteni-nahledu-balicku`.

**Účel:** Deleguje konkrétní čtení náhledu balíčku.

**Vstupy:** Zachycená lokální proměnná id:int, která prošla null kontrolou rodiče.

**Výstup:** Future\<String> z klienta.

**Postup:** Přímo vrací _api.packagePreview(id); kladnost nebo existenci ID samo neověřuje.

**Vedlejší účinky:** HTTP GET náhledu.

**Chyby a meze:** Propagaci zachytí _akce.

**Volající a návaznosti:** nahledBalicku.

**Čas a souběh:** Neukládá text do souboru ani do stavu mezi požadavky.
<a id="symbol-395c0ae9c9f306c3"></a>

### `DarovaniCubit.stahnoutASdilet`

**ID:** `SYMBOL-395c0ae9c9f306c3` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:131–149`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<bool>> stahnoutASdilet(DonationPackage p)
```

**Účel:** Stáhne balíček do exportního adresáře a otevře sdílení.

**Vstupy:** DonationPackage s id.

**Výstup:** Výsledek akce, následně obnovený stav stránky.

**Postup:** Odmítne null id. Pod _akce uklidí staré exporty, stáhne bajty, připraví adresář, zapíše flush a awaituje sdílení. Pouze při v.jeOk poté awaituje nacti.

**Vedlejší účinky:** HTTP, úklid starých exportů, zápis místního souboru a plugin sdílení.

**Chyby a meze:** Bez ověření maximální velikosti nebo hashe v mobilu; úspěch sdílení nepotvrzuje příjemce a neodstraní soubor.

**Volající a návaznosti:** Sdílet na kartě s modelovým ready nebo sent, dialog odvolání a předvýmazová větev _sdilet. Serverová dostupnost souboru je samostatná podmínka.

**Čas a souběh:** Po každém await může doběhnout změna účtu; metoda nemá kontrolu generace účtu.
<a id="symbol-9dcce8acb021fce1"></a>

### `DarovaniCubit.stahnoutASdilet.@_akce:1`

**ID:** `SYMBOL-9dcce8acb021fce1` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:135–146`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-cubit.vykona-souborovou-cast-stazeni-a-sdileni`.

**Účel:** Vykoná souborovou část stažení a sdílení.

**Vstupy:** Zachycený balíček, API, adresář a injektované sdílení.

**Výstup:** True po návratu sdílecí funkce.

**Postup:** smazExporty(starsiNez:1h), download, vytvoření adresáře recursive, writeAsBytes(flush:true), sdileni.

**Vedlejší účinky:** Může zanechat stažený soubor i při pozdějším selhání sdílení.

**Chyby a meze:** Chyby stahování, vytvoření adresáře, zápisu nebo pluginu přejdou do _akce; úklid sám některé chyby potlačuje.

**Volající a návaznosti:** stahnoutASdilet → _akce.

**Čas a souběh:** Úklid předchází zápisu; není atomický se změnou účtu ani následujícím sdílením.
<a id="symbol-3cfd1af882f48bd1"></a>

### `DarovaniCubit.ulozitNastaveni`

**ID:** `SYMBOL-3cfd1af882f48bd1` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:172–190`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationSettings>> ulozitNastaveni({ required Map<String, bool> kategorie, required int interval, bool? kontakt, String? email, bool? domacnost, })
```

**Účel:** Předá kategorie, interval a případné známé kontaktní/domácnostní volby, pak při úspěchu obnoví přehled.

**Vstupy:** required kategorie Map<String,bool>, interval int; kontakt bool?, email String?, domacnost bool?.

**Výstup:** DarovaniVysledek\<DonationSettings> z putSettings.

**Postup:** V _akce zavolá putSettings s mapováním kontakt→contactOptIn, email→contactEmail, domacnost→shareHousehold; při jeOk await nacti.

**Vedlejší účinky:** HTTP PUT nastavení.

**Chyby a meze:** Sama nekontroluje jádro, interval nebo formát e-mailu. Null parametry nové klíče vynechají; false kontakt se u klienta přeloží na požadavek null e-mailu. Obnova může selhat po úspěšném serverovém PUT.

**Volající a návaznosti:** _ZmenaNastaveniPageState._ulozit.

**Čas a souběh:** Obnova po úspěchu není součástí stejné transakce.
<a id="symbol-f75497ea4b714e80"></a>

### `DarovaniCubit.ulozitNastaveni.@_akce:1`

**ID:** `SYMBOL-f75497ea4b714e80` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:180–186`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-cubit.preda-konkretni-volbu-serverovemu-klientovi`.

**Účel:** Předá konkrétní volbu serverovému klientovi.

**Vstupy:** Zachycené kategorie, interval, nullable kontakt/email/domacnost.

**Výstup:** Future\<DonationSettings> klienta.

**Postup:** Vrátí _api.putSettings(categories:kategorie, intervalDays:interval, contactOptIn:kontakt, contactEmail:email, shareHousehold:domacnost).

**Vedlejší účinky:** HTTP PUT.

**Chyby a meze:** Výjimku překládá _akce.

**Volající a návaznosti:** ulozitNastaveni.

**Čas a souběh:** Při await nedrží kopii generace účtu.
<a id="symbol-cf0bab4138b59c59"></a>

### `DarovaniCubit.odvolat`

**ID:** `SYMBOL-cf0bab4138b59c59` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:192–202`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationRevokeResult>> odvolat()
```

**Účel:** Požádá o odvolání a pokusí se odstranit kód z telefonu.

**Vstupy:** Bez parametrů.

**Výstup:** Výsledek api.revoke, který volající dále zobrazí.

**Postup:** Spustí revoke v _akce; na jeOk smaže místní kód a znovu načte stránku.

**Vedlejší účinky:** Serverové odvolání, best effort smazání trezoru a HTTP obnova.

**Chyby a meze:** Lokální úspěch je odvozen z absence výjimky, nikoli z hodnoty revoked; smazání trezoru může potichu selhat.

**Volající a návaznosti:** _Obsah._odvolat po potvrzení a _zajistiBalicek v předvýmazové nabídce před běžným varováním a heslem účtu.

**Čas a souběh:** Serverové odvolání a místní úklid nejsou atomické; opakování nemusí znovu vrátit původní kód.
<a id="symbol-1edea8a4094b710e"></a>
### `DarovaniFaze`

**ID:** `SYMBOL-1edea8a4094b710e` · **Druh:** enum · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:3–4`

```dart
enum DarovaniFaze
```

**Účel:** Rozlišuje načítání, načtený obsah a chybu stránky.

**Vstupy:** Výčtové hodnoty nacitani, nacteno, chyba.

**Výstup:** Typ stavu řadiče.

**Postup:** Nemá další výpočet ani údaje o průběhu tvorby balíčku.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Fáze sama neříká, zda serverový balíček je building nebo ready.

**Volající a návaznosti:** DarovaniState a _DarovaniView.build.

**Čas a souběh:** Přechody určuje Cubit; enum sám nic nesynchronizuje.

<a id="symbol-cbd873f859f96a2d"></a>
### `DarovaniState`

**ID:** `SYMBOL-cbd873f859f96a2d` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:6–52`

```dart
class DarovaniState
```

**Účel:** Uchovává zobrazený status, balíčky a provozní příznaky stránky.

**Vstupy:** Fáze, status, seznam, kód chyby, pracuje a kodVTelefonu.

**Výstup:** Neměnný objekt s final poli.

**Postup:** Kopírování zachovává nepředané hodnoty a dovoluje zvlášť smazat chybu.

**Vedlejší účinky:** Žádné HTTP ani uložení kódu.

**Chyby a meze:** Final seznam není hluboce neměnný; status může při opětovném načítání zůstat starý.

**Volající a návaznosti:** DarovaniCubit a BlocBuilder stránky.

**Čas a souběh:** Neobsahuje identifikátor požadavku nebo účtu.

<a id="symbol-fe3c5c7344df67c5"></a>
### `DarovaniState.new`

**ID:** `SYMBOL-fe3c5c7344df67c5` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:11–18`

```dart
const DarovaniState({
    this.faze = DarovaniFaze.nacitani,
    this.status,
    this.balicky = const [],
    this.kodChyby,
    this.pracuje = false,
    this.kodVTelefonu = false,
  })
```

**Účel:** Vytvoří počáteční nebo explicitně zadaný stav.

**Vstupy:** Volitelné hodnoty šesti stavových polí.

**Výstup:** DarovaniState.

**Postup:** Výchozí fáze je nacitani, status a kód null, seznam prázdný, oba příznaky false.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Prázdný seznam sám nerozlišuje nenačteno a skutečně žádné balíčky.

**Volající a návaznosti:** Cubit konstruktor a copyWith.

**Čas a souběh:** Synchronní konstrukce bez načtení serveru.

<a id="symbol-e59c1c944c9e8c8e"></a>
### `DarovaniState.serverNezna`

**ID:** `SYMBOL-e59c1c944c9e8c8e` · **Druh:** getter · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:33–33`

```dart
bool get serverNezna
```

**Účel:** Rozpozná místní kód nepodporovaného serverového endpointu.

**Vstupy:** kodChyby v tomto stavu.

**Výstup:** Bool porovnání kodChyby s kDonationServerUnsupported.

**Postup:** Přímá rovnost.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není nezávislým důkazem verze serveru; kód může vzniknout při status HTTP 404.

**Volající a návaznosti:** V aktuálním mobile/lib a mobile/test není nalezen přímý caller tohoto getteru. Chybové UI používá kodChyby a mapování DonationApiChyba.kodDuvodu.

**Čas a souběh:** Bez vlivu na časování požadavků.

<a id="symbol-8b6f5ee42b124e52"></a>
### `DarovaniState.copyWith`

**ID:** `SYMBOL-8b6f5ee42b124e52` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:35–51`

```dart
DarovaniState copyWith({
    DarovaniFaze? faze,
    DonationStatus? status,
    List<DonationPackage>? balicky,
    String? kodChyby,
    bool smazatChybu = false,
    bool? pracuje,
    bool? kodVTelefonu,
  })
```

**Účel:** Sestaví další stav se zachováním nepředaných hodnot.

**Vstupy:** Volitelné parametry všech stavových polí a smazatChybu.

**Výstup:** Nový DarovaniState.

**Postup:** Použije ?? pro zachování hodnot; kód chyby vynuluje výslovně jen smazatChybu.

**Vedlejší účinky:** Pouze alokace objektu.

**Chyby a meze:** Parametrem status:null nelze smazat dřívější status; obdobně nelze prostým null vymazat kód.

**Volající a návaznosti:** nacti a _akce.

**Čas a souběh:** Neposkytuje ochranu před přepsáním novějšího stavu starší odpovědí.

<a id="symbol-a323fe038bd51bdd"></a>
### `DarovaniVysledek`

**ID:** `SYMBOL-a323fe038bd51bdd` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:54–63`

```dart
class DarovaniVysledek<T>
```

**Účel:** Nese výsledek jedné řídicí operace pro UI.

**Vstupy:** Hodnota T? hodnota a důvod String? kodChyby.

**Výstup:** Generický obal výsledku.

**Postup:** Konstruktory oddělují větev ok a chyba; jeOk testuje jen kód.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** JeOk neznamená pravdivost hodnoty ani potvrzené doručení souboru.

**Volající a návaznosti:** Metody DarovaniCubit a jejich UI volající.

**Čas a souběh:** Nevytváří transakci s následnou obnovou.

<a id="symbol-0ba5ded8fba3cfa2"></a>
### `DarovaniVysledek.ok`

**ID:** `SYMBOL-0ba5ded8fba3cfa2` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:56–56`

```dart
const DarovaniVysledek.ok(T this.hodnota) : kodChyby = null
```

**Účel:** Označí dokončení operace bez zachycené výjimky.

**Vstupy:** Hodnota T včetně případného null dle T.

**Výstup:** Obal s kodChyby:null.

**Postup:** Uloží hodnotu a nastaví null kód.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje business pole enabled nebo revoked uvnitř hodnoty.

**Volající a návaznosti:** _akce.

**Čas a souběh:** Synchronní zabalení výsledku po await.

<a id="symbol-8b052a19a87a8940"></a>
### `DarovaniVysledek.chyba`

**ID:** `SYMBOL-8b052a19a87a8940` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:57–57`

```dart
const DarovaniVysledek.chyba(String this.kodChyby) : hodnota = null
```

**Účel:** Označí chybu důvodovým kódem.

**Vstupy:** String kodChyby.

**Výstup:** Obal s hodnota:null.

**Postup:** Přímé uložení kódu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Samotný konstruktor nekontroluje známý seznam kódů.

**Volající a návaznosti:** _akce a odmítnutí chybějícího id.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-c2bef8088695f616"></a>
### `DarovaniVysledek.jeOk`

**ID:** `SYMBOL-c2bef8088695f616` · **Druh:** getter · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:62–62`

```dart
bool get jeOk
```

**Účel:** Rozliší větev úspěchu podle nepřítomnosti kódu.

**Vstupy:** kodChyby tohoto výsledku.

**Výstup:** Bool kodChyby == null.

**Postup:** Přímé porovnání.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Prázdný řetězec kódu je chyba; null hodnota sama úspěch nevyvrací.

**Volající a návaznosti:** Cubit následné obnovy a UI zpětná vazba.

**Čas a souběh:** Bez dalšího ověření serverového stavu.

<a id="symbol-4d6d3e0ab62e2bc8"></a>
### `OdvolaciKodUloziste`

**ID:** `SYMBOL-4d6d3e0ab62e2bc8` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:4–57`

```dart
class OdvolaciKodUloziste
```

**Účel:** Zpřístupňuje jediný místní odvolací kód přes bezpečný trezor.

**Vstupy:** FlutterSecureStorage, výchozí nebo injektovaný.

**Výstup:** Metody bool, String? a void.

**Postup:** Čte a zapisuje pevný klíč donation_revocation_code. Chyby zápisu a mazání loguje pouze typem; chyby čtení mění na null nebo false bez logování.

**Vedlejší účinky:** Používá plugin bezpečného úložiště.

**Chyby a meze:** Klíč není rozdělen podle účtu; chyby jsou záměrně zploštěny na false/null nebo void.

**Volající a návaznosti:** Průvodce, karta kódu, Cubit a account cleanup.

**Čas a souběh:** Nemá vlastní generaci účtu, zámek nebo transakci.

<a id="symbol-f9bdbec4f53a2865"></a>
### `OdvolaciKodUloziste.new`

**ID:** `SYMBOL-f9bdbec4f53a2865` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:13–14`

```dart
OdvolaciKodUloziste({FlutterSecureStorage? trezor})
      : _trezor = trezor ?? const FlutterSecureStorage()
```

**Účel:** Převezme trezor pro kód.

**Vstupy:** Volitelný FlutterSecureStorage.

**Výstup:** Nové úložiště.

**Postup:** Použije předaný objekt nebo const FlutterSecureStorage.

**Vedlejší účinky:** Samotný konstruktor nečte ani nezapisuje.

**Chyby a meze:** Neověřuje dostupnost pluginu.

**Volající a návaznosti:** Výchozí závislosti Cubitu a průvodce; testy.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-f4c5e07f726d770b"></a>
### `OdvolaciKodUloziste.uloz`

**ID:** `SYMBOL-f4c5e07f726d770b` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:20–29`

```dart
Future<bool> uloz(String kod)
```

**Účel:** Pokusí se trvale uložit odvolací kód.

**Vstupy:** String kod bez další místní validace.

**Výstup:** True po úspěšném write, jinak false.

**Postup:** Await trezor.write na pevném klíči; catch zaznamená typ chyby.

**Vedlejší účinky:** Zápis do bezpečného úložiště.

**Chyby a meze:** Selhání se nevyhazuje; UI musí hodnotu false ukázat a nabídnout jiné uchování.

**Volající a návaznosti:** Průvodce po enable a tlačítko Uložit do telefonu.

**Čas a souběh:** Doběhnutí po změně účtu není zastaveno žádnou epochou.

<a id="symbol-1fd823319b0e8ec8"></a>
### `OdvolaciKodUloziste.nacti`

**ID:** `SYMBOL-1fd823319b0e8ec8` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:31–39`

```dart
Future<String?> nacti()
```

**Účel:** Načte neprázdný uložený kód.

**Vstupy:** Pevný klíč trezoru.

**Výstup:** String?; prázdný řetězec i chyba dají null.

**Postup:** Await read, test neprázdnosti, catch typu chyby.

**Vedlejší účinky:** Čtení pluginu.

**Chyby a meze:** Nerozliší chybějící hodnotu od selhání čtení.

**Volající a návaznosti:** Cubit.kodZTelefonu.

**Čas a souběh:** Asynchronní čtení bez revalidace účtu.

<a id="symbol-3eecfba0b8bf0210"></a>
### `OdvolaciKodUloziste.jeUlozen`

**ID:** `SYMBOL-3eecfba0b8bf0210` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:41–48`

```dart
Future<bool> jeUlozen()
```

**Účel:** Zjistí, zda je při čtení přítomen neprázdný kód.

**Vstupy:** Pevný klíč trezoru.

**Výstup:** Bool.

**Postup:** Čte hodnotu, vyhodnotí !=null && isNotEmpty; při chybě false.

**Vedlejší účinky:** Čtení pluginu.

**Chyby a meze:** False nemusí znamenat skutečně prázdný trezor.

**Volající a návaznosti:** Cubit.nacti.

**Čas a souběh:** Jde o okamžik čtení, nikoli záruku pozdější dostupnosti.

<a id="symbol-0d4c378f830de1ea"></a>
### `OdvolaciKodUloziste.smaz`

**ID:** `SYMBOL-0d4c378f830de1ea` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:50–56`

```dart
Future<void> smaz()
```

**Účel:** Pokusí se odstranit místní kód.

**Vstupy:** Bez parametrů.

**Výstup:** `Future<void>`.

**Postup:** Await delete; při chybě loguje pouze typ.

**Vedlejší účinky:** Mazání trezoru.

**Chyby a meze:** Volající neobdrží příznak neúspěchu a může pokračovat, i když klíč zůstal.

**Volající a návaznosti:** DarovaniCubit.odvolat; account cleanup maže stejný klíč přímo.

**Čas a souběh:** Není atomické se serverovým revoke ani se souběžným zápisem kódu.

<a id="symbol-febcc88d49b19b85"></a>

### `DarovaniCubit.api`

**ID:** `SYMBOL-febcc88d49b19b85` · **Druh:** getter · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:43–44`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
DonationApiClient get api
```

**Účel:** Zpřístupní totožný klient potřebný dokumentové podstránce.

**Vstupy:** Vlastní final _api:DonationApiClient.

**Výstup:** Stejná reference DonationApiClient.

**Postup:** Přímo vrátí _api.

**Vedlejší účinky:** Samotný getter nevolá síť ani nemění stav.

**Chyby a meze:** Nevytváří izolovaný klient a neověřuje aktuální účet, token nebo server. Vrácený objekt může mít mutable Dio.

**Volající a návaznosti:** Hlavní stránka při otevření dokumentů předá cubit.api.

**Čas a souběh:** Synchronní přístup, nezahajuje nacti ani neobnovuje registraci.

<a id="symbol-151ee74c67a08ba0"></a>

### `DarovaniCubit.odeslatBalicek`

**ID:** `SYMBOL-151ee74c67a08ba0` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:151–162`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationSendResult>> odeslatBalicek( DonationPackage p, )
```

**Účel:** Odešle požadavek pro balíček s ID a potom obnoví přehled.

**Vstupy:** DonationPackage p; jediná lokální podmínka id != null.

**Výstup:** Future<DarovaniVysledek\<DonationSendResult>>.

**Postup:** Null id→nevime bez requestu/refresh. Jinak _akce closure sendPackage(id) s noveRozhrani=true, poté vždy await nacti a vrátí původní výsledek.

**Vedlejší účinky:** POST send a navazující GET status/seznam+čtení místního kódu.

**Chyby a meze:** Refresh proběhne i po odmítnutí busy nebo chybě send. Běžnou chybu getStatus zachytí nacti a publikuje ji jako samostatný stav; původní send výsledek se pak vrací. Jen jiná nepokrytá výjimka z obnovy by mohla propagovat místo něj. Metoda nevyžaduje ready nebo status sent.

**Volající a návaznosti:** _BalicekKarta._odeslat pro datový balíček po potvrzení UI.

**Čas a souběh:** _akce uvolní pracuje před obnovou; samostatné nacti se může překrývat s jinou akcí nebo zánikem Cubitu.

<a id="symbol-a1baba533552cc49"></a>

### `DarovaniCubit.odeslatBalicek.@_akce:1`

**ID:** `SYMBOL-a1baba533552cc49` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:159–159`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
()
```

**Stabilní role callbacku:** `donation.package.send.request`.

**Účel:** Předá zachycené nenull ID konkrétnímu send požadavku.

**Vstupy:** Zachycené id:int a _api; bez parametrů.

**Výstup:** Future\<DonationSendResult> z _api.sendPackage.

**Postup:** Vrátí _api.sendPackage(id).

**Vedlejší účinky:** Deleguje POST; nepřidává další refresh, potvrzovací dialog nebo soubor.

**Chyby a meze:** Sama chybu nezachytí; převádí ji nadřazená _akce s noveRozhrani=true. Neověřuje kladnost id.

**Volající a návaznosti:** DarovaniCubit.odeslatBalicek→_akce.

**Čas a souběh:** Closure vzniká pro jeden pokus; nedrží generaci účtu a její Future není potvrzením příjmu výzkumníkem.

<a id="symbol-c8564ec291057dbe"></a>

### `DarovaniCubit.odeslatOdvolani`

**ID:** `SYMBOL-c8564ec291057dbe` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:164–170`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`. Jediný úspěšný pasivní AST proběhl nad pracovním snímkem z 25. 10. 2026 (otisk souboru odpovídá revizi `7b3792015`); obsah souboru je na HEAD se snímkem shodný. Volání jsou unresolved. Starší úspěšné průchody se neopakovaly.

```dart
Future<DarovaniVysledek<DonationRevocationSendResult>> odeslatOdvolani()
```

**Účel:** Požádá o odeslání odvolací zprávy a obnoví stav.

**Vstupy:** Bez parametru; používá klientský tearoff sendRevocation.

**Výstup:** Future<DarovaniVysledek\<DonationRevocationSendResult>>.

**Postup:** _akce(_api.sendRevocation,noveRozhrani:true), potom vždy await nacti a vrátí původní výsledek.

**Vedlejší účinky:** POST revocation/send, dva obnovovací GET a čtení místního úložiště.

**Chyby a meze:** Nevolá revoke, nevybírá package id a nekontroluje r.odeslano či vnořený status. Busy chyba přesto vede do refresh. JeOk z nevyhozeného návratu se liší od přítomnosti odvolací zprávy; nejde o transakci s mazáním účtu.

**Volající a návaznosti:** _BalicekKarta pro revocation, _OdvolanoDialog a _odeslat předvýmazového helperu.

**Čas a souběh:** Publikace stavu se po close potlačí, ale běžící síť/refresh se neruší; pracuje končí před refresh.

## Doplňkové kontrakty polí

<a id="field-b5f3b633cde1b3da"></a>

### `DarovaniCubit._api`

**Místní ID:** `FIELD-b5f3b633cde1b3da` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:38–38`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`.

```dart
final DonationApiClient _api;
```

**Účel:** Klient všech darovacích operací stránky.

**Vstupy:** Přesný typ deklarace: DonationApiClient. Required parametr api.

**Výstup:** Hodnota pole DarovaniCubit._api.

**Postup:** Vznik a změny: Required parametr api.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neobsahuje vlastní epochu účtu.

**Volající a návaznosti:** nacti a jednotlivé akce.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-8c7f92d903c2f86e"></a>

### `DarovaniCubit._uloziste`

**Místní ID:** `FIELD-8c7f92d903c2f86e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:39–39`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`.

```dart
final OdvolaciKodUloziste _uloziste;
```

**Účel:** Přístup k místnímu kódu.

**Vstupy:** Přesný typ deklarace: OdvolaciKodUloziste. Injekce nebo nové OdvolaciKodUloziste.

**Výstup:** Hodnota pole DarovaniCubit._uloziste.

**Postup:** Vznik a změny: Injekce nebo nové OdvolaciKodUloziste.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Pluginové chyby se zploští v helperu.

**Volající a návaznosti:** nacti,kodZTelefonu,odvolat.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-20e49574d3a40bcb"></a>

### `DarovaniCubit._adresar`

**Místní ID:** `FIELD-20e49574d3a40bcb` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:40–40`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`.

```dart
final Future<Directory> Function() _adresar;
```

**Účel:** Poskytovatel exportního adresáře.

**Vstupy:** Přesný typ deklarace: Future\<Directory> Function(). Parametr adresar nebo AccountSwitchCleanup.adresarExportu.

**Výstup:** Hodnota pole DarovaniCubit._adresar.

**Postup:** Vznik a změny: Parametr adresar nebo AccountSwitchCleanup.adresarExportu.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Injekce adresáře neodstraní předchozí samostatné volání smazExporty.

**Volající a návaznosti:** stahnoutASdilet.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-30287290e13f311b"></a>

### `DarovaniCubit._sdilej`

**Místní ID:** `FIELD-30287290e13f311b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_cubit.dart:41–41`

**SHA-256 zdroje:** `c436d3d960c10424af1b65643294843ea611fef6fd634ffabb85522faa175f94`.

```dart
final SdileniSouboru _sdilej;
```

**Účel:** Předání cesty systémovému sdílení.

**Vstupy:** Přesný typ deklarace: SdileniSouboru. Parametr sdilej nebo _sdilejSystemove.

**Výstup:** Hodnota pole DarovaniCubit._sdilej.

**Postup:** Vznik a změny: Parametr sdilej nebo _sdilejSystemove.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Dokončení Future není příjemcovo potvrzení.

**Volající a návaznosti:** stahnoutASdilet.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
<a id="field-8048256d956b54dc"></a>
### `DarovaniState.faze`

**Místní ID:** `FIELD-8048256d956b54dc` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:20–20`

```dart
final DarovaniFaze faze;
```

**Účel:** Fáze hlavní stránky.

**Vstupy:** Přesný typ deklarace: DarovaniFaze. Konstruktor defaultnacitani.

**Výstup:** Hodnota pole DarovaniState.faze.

**Postup:** Vznik a změny: Konstruktor defaultnacitani.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není životní stav balíčku.

**Volající a návaznosti:** BlocBuilder.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-e11fa3bfd9d39d76"></a>
### `DarovaniState.status`

**Místní ID:** `FIELD-e11fa3bfd9d39d76` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:21–21`

```dart
final DonationStatus? status;
```

**Účel:** Poslední zobrazený serverový stav.

**Vstupy:** Přesný typ deklarace: DonationStatus?. Konstruktor defaultnull.

**Výstup:** Hodnota pole DarovaniState.status.

**Postup:** Vznik a změny: Konstruktor defaultnull.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** copyWith(status:null) jej nedokáže smazat.

**Volající a návaznosti:** _DarovaniView a _Obsah.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-f955d761103b7734"></a>
### `DarovaniState.balicky`

**Místní ID:** `FIELD-f955d761103b7734` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:22–22`

```dart
final List<DonationPackage> balicky;
```

**Účel:** Načtené serverové záznamy.

**Vstupy:** Přesný typ deklarace: `List<DonationPackage>`. Konstruktor defaultconst[].

**Výstup:** Hodnota pole DarovaniState.balicky.

**Postup:** Vznik a změny: Konstruktor defaultconst[].

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Selhání listPackages je potlačeno a může dát prázdný seznam.

**Volající a návaznosti:** Seznam karet.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-b88478b96aba6228"></a>
### `DarovaniState.kodChyby`

**Místní ID:** `FIELD-b88478b96aba6228` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:24–25`

```dart
/// Kód důvodu, proč se stav nenačetl (`server_unsupported`, `spojeni`…).
  final String? kodChyby;
```

**Účel:** Důvod statusové chyby.

**Vstupy:** Přesný typ deklarace: String?. Konstruktor defaultnull.

**Výstup:** Hodnota pole DarovaniState.kodChyby.

**Postup:** Vznik a změny: Konstruktor defaultnull.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** copyWith jej maže explicitně smazatChybu.

**Volající a návaznosti:** serverNezna a _Chyba.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-fdc7ad233fce3376"></a>
### `DarovaniState.pracuje`

**Místní ID:** `FIELD-fdc7ad233fce3376` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:27–28`

```dart
/// Probíhá akce (pauza, stavba, odvolání…) ⇒ tlačítka zašedlá.
  final bool pracuje;
```

**Účel:** Probíhá jedna obalená akce.

**Vstupy:** Přesný typ deklarace: bool. Konstruktor defaultfalse.

**Výstup:** Hodnota pole DarovaniState.pracuje.

**Postup:** Vznik a změny: Konstruktor defaultfalse.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Konec nastává před navazujícím nacti.

**Volající a návaznosti:** _akce guard a akční tlačítka.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-85c84e74c13a8997"></a>
### `DarovaniState.kodVTelefonu`

**Místní ID:** `FIELD-85c84e74c13a8997` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:30–31`

```dart
/// Odvolací kód je uložený v zabezpečeném úložišti telefonu.
  final bool kodVTelefonu;
```

**Účel:** Příznak z čtení trezoru.

**Vstupy:** Přesný typ deklarace: bool. Konstruktor defaultfalse.

**Výstup:** Hodnota pole DarovaniState.kodVTelefonu.

**Postup:** Vznik a změny: Konstruktor defaultfalse.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** False může znamenat chybu čtení a pozdější stav se může změnit.

**Volající a návaznosti:** Zobrazit kód.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-1f4e7933222dea3e"></a>
### `DarovaniVysledek.hodnota`

**Místní ID:** `FIELD-1f4e7933222dea3e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:59–59`

```dart
final T? hodnota;
```

**Účel:** Hodnota jedné operace nebo null při chybě.

**Vstupy:** Přesný typ deklarace: T?. ok uloží T,chyba nastavínull.

**Výstup:** Hodnota pole DarovaniVysledek.hodnota.

**Postup:** Vznik a změny: ok uloží T,chyba nastavínull.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** jeOk nezkoumá pravdivost hodnoty.

**Volající a návaznosti:** UI a navazující nacti.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-14e95e6147963822"></a>
### `DarovaniVysledek.kodChyby`

**Místní ID:** `FIELD-14e95e6147963822` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_state.dart:60–60`

```dart
final String? kodChyby;
```

**Účel:** Důvod chyby jedné operace.

**Vstupy:** Přesný typ deklarace: String?. ok→null,chyba→String.

**Výstup:** Hodnota pole DarovaniVysledek.kodChyby.

**Postup:** Vznik a změny: ok→null,chyba→String.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** JeOk znamená jen nullkód.

**Volající a návaznosti:** jeOk a chybové zprávy.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-e479c58b54d17b04"></a>
### `OdvolaciKodUloziste._trezor`

**Místní ID:** `FIELD-e479c58b54d17b04` · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:16–16`

```dart
final FlutterSecureStorage _trezor;
```

**Účel:** Pluginové úložiště jediného kódu.

**Vstupy:** Přesný typ deklarace: FlutterSecureStorage. Injekce nebo constFlutterSecureStorage.

**Výstup:** Hodnota pole OdvolaciKodUloziste._trezor.

**Postup:** Vznik a změny: Injekce nebo constFlutterSecureStorage.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neobsahuje account-scopedklíč.

**Volající a návaznosti:** uloz,nacti,jeUlozen,smaz.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-48516fe37977e934"></a>
### `OdvolaciKodUloziste.klic`

**Místní ID:** `FIELD-48516fe37977e934` · **Zdroj:** `mobile/lib/presentation/pages/darovani/odvolaci_kod_uloziste.dart:18–18`

```dart
static const String klic = 'donation_revocation_code';
```

**Účel:** Pevný klíč odvolacího kódu.

**Vstupy:** Přesný typ deklarace: String. Konstanta donation_revocation_code.

**Výstup:** Hodnota pole OdvolaciKodUloziste.klic.

**Postup:** Vznik a změny: Konstanta donation_revocation_code.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Cleanup je best effort a souběžný pozdní zápis není blokován.

**Volající a návaznosti:** Helper a AccountSwitchCleanup.trezorOsobni.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
