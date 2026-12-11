<a id="syai-fronta-místní-db-a-krok-na-pozadí--62-semantic-karet-čtyř-modulů"></a>

# Syai: fronta, místní DB a krok na pozadí — 63 semantic karet čtyř modulů

[Reference](../README.md) · [Technický průchod](../../technika/syai-prijem-a-fronta.md) · [Android receiver](../android/syai-broadcast-prijem.md)

Úplná reference mobilní fronty a místního přenosu pokrývá 63 jednotek ve čtyřech Dart modulech. Dalších 93 polí a konstant tvoří deklarativní doplnění, nikoli další funkce. Výklad propojuje parser, kurzory, databázi a krok na pozadí; chování je ověřené čtením kódu. [Stav vydání](../../zmeny/vydani.md) se posuzuje samostatně.

Příjem Syai není telefonní ani serverový quality guard. Tato cesta kontroluje tvar, číselný rozsah a budoucí čas, ale nevytváří `quality_flag` a neprovádí heuristiky warm-up, expirace nebo zamrznuté řady.

## `syai_klice.dart`

<a id="symbol-307962b9a8fefa43"></a>

### `SyaiKlice`

Identita `SYMBOL-307962b9a8fefa43`.

```dart
class SyaiKlice
```

Jediný konstantový kontrakt mezi Kotlin receiverem, Dart frontou, přenosem a úklidem účtu. Stabilní identity jsou `syai`, `syai_app`, `syai_tag` a prefix `syai_`.

Souborové konstanty popisují bránu `zapnuto`, aktuální a otočené JSONL díly, diagnostiku, deduplikační paměť a záchranné soubory. Preference oddělují push kurzor, DB kurzor, hranici předchozího účtu, živost, podpis, stav podpory serveru a diagnostiku prvního místního DB selhání s posledním odhadem čekajících hodnot. Klíče `prefDbZapisChybaOd` a `prefDbZapisChybaPocet` jsou zahrnuté v `prefKlice`, takže je širší úklid účtu nebo serveru odstraňuje spolu s ostatním stavem Syai.

**Meze:** třída sama nic nečte, nezapisuje ani neověřuje; shodu Kotlin/Dart a provozní účinnost tato statická revize nespustila.

<a id="symbol-a2f765a1ff34c59f"></a>

### `SyaiKlice._`

Identita `SYMBOL-a2f765a1ff34c59f`.

```dart
SyaiKlice._()
```

Soukromý konstruktor brání vytváření instancí čistě statického nosiče konstant.

<a id="symbol-9c14975a018e12c5"></a>

### `SyaiKlice.idempotencyKey`

Identita `SYMBOL-9c14975a018e12c5`.

```dart
static String idempotencyKey(int dateMs)
```

Vrátí `syai_{dateMs ~/ 1000}`. Všechna měření ve stejné epochové sekundě sdílejí klíč; milisekundy se záměrně zahodí stejně jako při ukládání času do Drift.

<a id="symbol-34a7a3441fb55e0f"></a>

### `SyaiKlice.mgdlNaMmol`

Identita `SYMBOL-34a7a3441fb55e0f`.

```dart
static const double mgdlNaMmol = kMgdlNaMmol
```

Alias společného mobilního faktoru `kMgdlNaMmol`, aktuálně `18.0`. `SyaiFronta.parsujRadek` dělí `sgv` tímto faktorem bez zaokrouhlení.

**Meze důkazu:** jde o současný mobilní alias. Některé výzkumné a syntetické nástroje mimo tento tok stále obsahují 18.0182; nelze proto tvrdit, že celý repozitář používá jedinou hodnotu.

## `syai_fronta.dart`

<a id="symbol-09eccdec56b5a9d3"></a>

### `SyaiPolozka`

Identita `SYMBOL-09eccdec56b5a9d3`.

```dart
class SyaiPolozka
```

Platný parsovaný řádek: čas měření, syrové mg/dL, nezaokrouhlené mmol/L, monotónní čas přijetí a volitelné metadata směru, odesílatele a podpisu.

<a id="symbol-6cf74df7d00ae4e3"></a>

### `SyaiPolozka.new`

Identita `SYMBOL-6cf74df7d00ae4e3`.

```dart
const SyaiPolozka({required int dateMs, required double sgvMgdl, required double hodnotaMmol, required int prijatoMs, String? direction, String? odesilatel, String? podpisSha256})
```

Neměnný konstruktor bez vlastní validace. Platnost zajišťuje `parsujRadek` a následné filtry `vyber`.

<a id="symbol-c08ed747b9a4e315"></a>

### `SyaiPolozka.cas`

Identita `SYMBOL-c08ed747b9a4e315`.

```dart
DateTime get cas
```

Převede epoch ms na místní `DateTime` po oříznutí na celou sekundu. Neprovádí převod na UTC; serializace pro push volá `toUtc()` později.

<a id="symbol-64bee1770a06a1d2"></a>

### `SyaiPolozka.idempotencyKey`

Identita `SYMBOL-64bee1770a06a1d2`.

```dart
String get idempotencyKey
```

Deleguje na `SyaiKlice.idempotencyKey(dateMs)`.

<a id="symbol-81ebc0e311637bdf"></a>

### `SyaiDavka`

Identita `SYMBOL-81ebc0e311637bdf`.

```dart
class SyaiDavka
```

Výsledek jednoho čtení: platné deduplikované položky, nový kurzor z parsovatelných řádků nad mezí a počty odmítnutí tvaru, rozsahu, budoucnosti a duplicit. Neparsovatelný úplný řádek kurzor neposune; řádek odmítnutý až rozsahem, budoucností či duplicitou už jej posunout může.

<a id="symbol-97e58df2cb67e4ce"></a>

### `SyaiDavka.new`

Identita `SYMBOL-97e58df2cb67e4ce`.

```dart
const SyaiDavka({required List<SyaiPolozka> polozky, required int? novyKurzor, required int zahozenoTvar, required int zahozenoRozsah, required int zahozenoBudoucnost, required int duplicit})
```

Neměnný obal; seznam uvnitř tímto konstruktorem hluboce zmrazen není.

<a id="symbol-04840ed6e7f374cf"></a>

### `SyaiDavka.jePrazdna`

Identita `SYMBOL-04840ed6e7f374cf`.

```dart
bool get jePrazdna
```

Vrátí, zda dávka nemá platnou položku. Neříká, zda chyběl soubor nebo byly všechny nové řádky odmítnuty.

<a id="symbol-70ffd3d334dc9642"></a>

### `SyaiFronta`

Identita `SYMBOL-70ffd3d334dc9642`.

```dart
class SyaiFronta
```

Statické čtení append-only fronty, monotónní posun kurzoru, bezpečný úklid otočených dílů a početní diagnostika. Sama nezapisuje měření do fronty, DB ani na server.

<a id="symbol-01dff465df8a2c03"></a>

### `SyaiFronta._`

Identita `SYMBOL-01dff465df8a2c03`.

```dart
SyaiFronta._()
```

Soukromý konstruktor statické služby.

<a id="symbol-d8a2fa89032076bf"></a>

### `SyaiFronta.vyber`

Identita `SYMBOL-d8a2fa89032076bf`.

```dart
static Future<SyaiDavka> vyber({required Directory dir, required DateTime ted, int? kurzor, int? hranice, int? stopPodPrijato})
```

Čte nejprve aktuální díl a teprve poté zjistí staré díly od nejvyššího čísla. Dolní mez je maximum kurzoru a hranice předchozího účtu. Poslední neukončený řádek každého dílu přeskočí bez posunu kurzoru.

Každý úplný řádek nejprve parsuje. Jen parsovatelný řádek nad mezí může zvýšit nejvyšší `prijato`; teprve potom se odmítá hodnota mimo 0,5–40 mmol/L, více než 15 minut v budoucnosti nebo duplicita sekundového klíče. Neúplný konec ani neparsovatelný úplný řádek kurzor neposunou. Výsledek řadí podle času měření.

**Souběh:** otočení mezi čtením aktuálního dílu a výpisem starých vede nejvýše k duplicitě. `stopPodPrijato` je optimalizace staré historie, nikoli další validační hranice.

<a id="symbol-952e41889705015a"></a>

### `SyaiFronta.vyber.precti`

Identita `SYMBOL-952e41889705015a`.

```dart
Future<String?> precti(String jmeno)
```

Lokální helper přečte existující díl jako UTF-8 s `allowMalformed=true`. Chybějící soubor nebo `FileSystemException` vrací `null`, aby souběžné otočení/smazání nezrušilo celý výběr.

<a id="symbol-4b8a7367d802368d"></a>

### `SyaiFronta.jmenoDilu`

Identita `SYMBOL-4b8a7367d802368d`.

```dart
static String jmenoDilu(int n)
```

Sestaví `fronta.<n>.jsonl`; kladnost nekontroluje.

<a id="symbol-8f21af410dc1ee78"></a>

### `SyaiFronta.cisloDilu`

Identita `SYMBOL-8f21af410dc1ee78`.

```dart
static int? cisloDilu(String jmeno)
```

Přijme jen kanonické kladné celé číslo mezi předponou a příponou. `fronta.jsonl`, nula, záporné číslo, vedoucí nuly a jiný tvar vrací `null`.

<a id="symbol-e402ebae2a02a027"></a>

### `SyaiFronta.cislaDilu`

Identita `SYMBOL-e402ebae2a02a027`.

```dart
static Future<List<int>> cislaDilu(Directory dir)
```

Vrátí čísla souborových starých dílů sestupně. Chybějící složka nebo chyba výpisu znamená prázdný seznam; odkazy nesleduje.

<a id="symbol-89f4dc52d1e79158"></a>

### `SyaiFronta.hranice`

Identita `SYMBOL-89f4dc52d1e79158`.

```dart
static int? hranice(SharedPreferences prefs)
```

Čte `syai_hranice_prijato`. `null` znamená, že hranice předchozího účtu nebyla uložena.

<a id="symbol-d9dc63dd5c2f2670"></a>

### `SyaiFronta.parsujRadek`

Identita `SYMBOL-d9dc63dd5c2f2670`.

```dart
static SyaiPolozka? parsujRadek(String radek)
```

Požaduje JSON mapu s číselnými `date`, `sgv` a `prijato`; `date` musí být kladné a `sgv` konečné. Volitelná metadata přijme jen jako text.

`hodnotaMmol` vypočte `sgv / SyaiKlice.mgdlNaMmol` bez zaokrouhlení. Rozsah a budoucí čas kontroluje až `vyber`. Konečnost kontroluje jen u `sgv`; `date` a `prijato` převádí `toInt()` bez finite kontroly a desetinnou část ořízne. Zachytí pouze `FormatException`, takže jiná výjimka může zrušit vyšší krok čtení.

<a id="symbol-12506506a4a37876"></a>

### `SyaiFronta.kurzor`

Identita `SYMBOL-12506506a4a37876`.

```dart
static int? kurzor(SharedPreferences prefs)
```

Čte push kurzor `syai_kurzor_date`; volající izolát má předem reloadovat preference.

<a id="symbol-c5fbd6061d4c0861"></a>

### `SyaiFronta.posunKurzor`

Identita `SYMBOL-c5fbd6061d4c0861`.

```dart
static Future<int> posunKurzor(SharedPreferences prefs, int novy)
```

Po `reload()` uloží pouze hodnotu větší než současná. Vrací skutečný kurzor; souběžný starší volající jej nemůže snížit.

<a id="symbol-53c8ec167f86ce2c"></a>

### `SyaiFronta.uklidDilu`

Identita `SYMBOL-53c8ec167f86ce2c`.

```dart
static Future<SyaiUklidDilu> uklidDilu({required Directory dir, required DateTime ted, required int? kurzorPush, required int? kurzorDb, int? hranice})
```

Maže jen staré díly kromě nejvyššího, pokud existují oba kladné kurzory, každý čitelný řádek je potvrzen oběma, je nejméně 24 hodin starý a nepatří předchozímu účtu. Aktuální díl nemaže.

Neprázdný nečitelný řádek (`parsujRadek` vrátí null) díl ochrání: celý díl se nemaže (R3-12, 3. 11. 2026). Prázdné řádky se přeskočí; díl bez jediného čitelného řádku se také nemaže. Chyby čtení/smazání vedou k zachování; neočekávaná chyba vrací `starychDilu=-1`.

<a id="symbol-71bbfe76ae72f172"></a>

### `SyaiFronta.uklidDiluZPrefs`

Identita `SYMBOL-71bbfe76ae72f172`.

```dart
static Future<SyaiUklidDilu> uklidDiluZPrefs({required SharedPreferences prefs, required Directory dir, DateTime? ted})
```

Reloaduje oba kurzory a hranici a deleguje úklid. Výjimka vrací `smazano=0, starychDilu=-1`.

<a id="symbol-d6c0f282aca886a8"></a>

### `SyaiFronta.diagnostika`

Identita `SYMBOL-d6c0f282aca886a8`.

```dart
static Future<SyaiDiagnostikaFronty> diagnostika(Directory dir)
```

Spočítá staré díly, záchranné soubory a čitelné záchranné řádky. Nevrací hodnoty. Chyba celku dává tři `-1`; chyba čtení jednotlivé záchrany zachová počet souborů.

<a id="symbol-9a306fd9f9ac90fb"></a>

### `SyaiUklidDilu`

Identita `SYMBOL-9a306fd9f9ac90fb`.

```dart
class SyaiUklidDilu
```

Výsledek úklidu: počet smazaných a zbývajících starých dílů.

<a id="symbol-e42c0e8869f2e4aa"></a>

### `SyaiUklidDilu.new`

Identita `SYMBOL-e42c0e8869f2e4aa`.

```dart
const SyaiUklidDilu({required int smazano, required int starychDilu})
```

Konstruktor bez validace; `-1` je vyhrazené neznámo.

<a id="symbol-7b584867ea8fe6f9"></a>

### `SyaiUklidDilu.nadLimit`

Identita `SYMBOL-7b584867ea8fe6f9`.

```dart
bool get nadLimit
```

Vrátí `true` pouze nad 20 starých dílů. Neprovádí automatické mazání.

<a id="symbol-60955d181a3ba6a9"></a>

### `SyaiDiagnostikaFronty`

Identita `SYMBOL-60955d181a3ba6a9`.

```dart
class SyaiDiagnostikaFronty
```

Početní diagnostika starých dílů a odložených záchran.

<a id="symbol-6d59250ab7d999b9"></a>

### `SyaiDiagnostikaFronty.new`

Identita `SYMBOL-6d59250ab7d999b9`.

```dart
const SyaiDiagnostikaFronty({required int starychDilu, required int zachranaSouboru, required int zachranaMereni})
```

Konstruktor bez validace; `-1` odlišuje neznámý počet od nuly.

<a id="symbol-345132b1382f0b0e"></a>

### `SyaiDiagnostikaFronty.nadLimit`

Identita `SYMBOL-345132b1382f0b0e`.

```dart
bool get nadLimit
```

Porovnává počet starých dílů s mezí 20; záporné neznámo není nad limitem.

## `syai_do_db.dart`

<a id="symbol-8e08ebaa358198f4"></a>

### `SyaiDoDbVysledek`

Identita `SYMBOL-8e08ebaa358198f4`.

```dart
class SyaiDoDbVysledek
```

Diagnostický výsledek místního přenosu: zapsané, bezpečně přeskočené, přerušení změnou účtu a kód chyby.

<a id="symbol-10a6495fdfa722cb"></a>

### `SyaiDoDbVysledek.new`

Identita `SYMBOL-10a6495fdfa722cb`.

```dart
const SyaiDoDbVysledek({int zapsano=0, int preskoceno=0, bool prerusenoUctem=false, String? chyba})
```

Výchozí výsledek znamená žádnou práci, nikoli potvrzení existence dat.

<a id="symbol-5d301a5fd5abbc8d"></a>

### `jeKolizeUnikatnihoKlice`

Identita `SYMBOL-5d301a5fd5abbc8d`.

```dart
bool jeKolizeUnikatnihoKlice(Object e)
```

Textově rozpozná `UNIQUE constraint failed` nebo `SqliteException(2067)`. Jde o úzkou klasifikaci chyby, ne obecné potvrzení, že konkrétní Syai řádek už existuje.

<a id="symbol-ed7cf9253316c81d"></a>

### `SyaiDoDb`

Identita `SYMBOL-ed7cf9253316c81d`.

```dart
class SyaiDoDb
```

Serializovaný přenos fronty do místní Drift DB s vlastním DB kurzorem a kontrolou generace účtu. V aktuální V‑4 větvi navíc zapisuje do SharedPreferences diagnostiku prvního neúspěchu DB zápisu a poslední hrubý počet hodnot čekajících od hranice zastavení; tato diagnostika sama neposouvá kurzor, nemění frontu ani alarmy.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `syai_do_db.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): Chyba nebo timeout dotazu na existenci bodu (`existsByTimestampAndSource`, R2-15, 29. 10. 2026) se nejdřív zapíše do diagnostiky jako selhání zápisu, pokud účet stále platí (`poradOk()`), a teprve pak výjimka pokračuje do vnějšího ošetření; kurzor se neposune.

<a id="symbol-6d0122153979b45c"></a>

### `SyaiDoDb._`

Identita `SYMBOL-6d0122153979b45c`.

```dart
SyaiDoDb._()
```

Soukromý konstruktor statické služby.

<a id="symbol-b5b2e571b6b21836"></a>

### `SyaiDoDb.zapisDiagnostikuZapisu`

Identita `SYMBOL-b5b2e571b6b21836`.

```dart
static Future<void> zapisDiagnostikuZapisu(SharedPreferences p, {required bool chyba, required int nezapsano, required DateTime ted})
```

Při `chyba=true` uloží čas `ted` pouze tehdy, když preference prvního selhání dosud není celočíselně čitelná, a při každém pokusu přepíše poslední hodnotu `nezapsano`. Při `chyba=false` odstraní oba diagnostické klíče, pokud existuje alespoň jeden z nich. Návratové bool hodnoty `setInt` a `remove` nevyhodnocuje; celé tělo zachytí výjimku a pouze ji vypíše do ladicího logu. Metoda tedy neháže, ale ani nedokládá, že zápis nebo smazání preference skutečně uspěly.

Čas je první zachycený údaj, dokud jej úspěšná větev nesmaže. Počet není počet potvrzených DB chyb: caller předává počet bodů s `prijatoMs` na nebo nad nejnižší hranicí zastaveného úseku, takže může zahrnout i body, které již byly zapsané či přeskočené. Nula proto sama neprokazuje, že žádná skutečná chyba neexistuje.

<a id="symbol-0d4a0e9a0391631f"></a>

### `SyaiDoDb.preved`

Identita `SYMBOL-0d4a0e9a0391631f`.

```dart
static Future<SyaiDoDbVysledek> preved({required GlucoseReadingDao dao, SharedPreferences? prefs, Directory? dir, DateTime? ted, int? userId, bool Function()? porad, Future<bool> Function()? maRelaci, bool vcetneVypnuteho=false})
```

Zařadí volání za statický future zámek daného Dart izolátu, počká na předchozí a vždy uvolní další čekající. Samotnou práci deleguje `_preved`.

**Souběh:** zámek je isolate-local; neplatí mezi izoláty ani procesy.

<a id="symbol-0a4eefd23cdd89b7"></a>

### `SyaiDoDb._preved`

Identita `SYMBOL-0a4eefd23cdd89b7`.

```dart
static Future<SyaiDoDbVysledek> _preved(...)
```

Reloaduje preference, ověří zapnutí (pokud není výjimka), generaci účtu a relaci. Čte za DB kurzorem s desetisekundovým limitem. Každý bod deduplikuje podle času+zdroje a zapisuje s deterministickým UUID, `source=syai_app` a `syncStatus=pending`.

Změna účtu vrátí `prerusenoUctem` bez posunu kurzoru. Existence stejného času a zdroje dokládá duplicitu. Vedle toho se textově rozpoznaná SQLite unique chyba také přeskočí, ale sama nedokazuje shodu času a zdroje; jde o reziduální mez. Jiná chyba insertu nastaví zastavení dávky. Hranice je nejnižší `prijatoMs` mezi bodem, na němž zápis selhal, a následujícími body v měřicím pořadí; DB kurzor se posune nejvýše na hranici minus jedna.

Pouze pokud account guard `porad()` zůstane kladný, předá metoda diagnostice stav zápisu. Při chybě předá jako `nezapsano` počet všech bodů dávky s `prijatoMs >= hranice`; nejde jen o počet insertů, které skutečně selhaly. Čistý dokončený průchod volá diagnostiku s `chyba=false` a oba klíče maže. Čas pro diagnostiku bere z nového `DateTime.now()`, nikoli z volitelného `ted` použitého pro výběr fronty.

Časný návrat při vypnutí, chybějící relaci či účtu, změna účtu, timeout, vnější výjimka (mimo chybu dotazu na existenci, viz níže) a větev s nekladným `porad()` diagnostiku nemusí aktualizovat ani smazat; starší údaj tak může zůstat. Timeout je `syai_timeout`, ostatní výjimky `syai_exception`. Statické čtení nedokládá provozní ztrátu dat ani úspěšné opakování na zařízení.

**Současný kód** (HEAD `c11ab06b7`; je i ve vydaném APK 1.44.0+58 a ve vydaných APK od 1.46.0+60 (včetně 1.46.2+62 nainstalovaného 17. 11. 2026); soubor `syai_do_db.dart` je v revizích `2aef011b2`, `e0aa438f1` a `7b0b6e029` shodný s HEAD `c11ab06b7`): Chyba nebo timeout dotazu `existsByTimestampAndSource` (R2-15) zapíše při `poradOk()` diagnostiku `zapisDiagnostikuZapisu(chyba: true)` s `nezapsano` = počet bodů dávky minus zapsané a přeskočené a s časem `DateTime.now()`. Potom výjimku propustí: vnější catch vrátí `syai_exception` nebo `syai_timeout` a kurzor se neposune.

<a id="symbol-a2f36e39fa06dd69"></a>

### `SyaiDoDb.predVstupemDavky`

Identita `SYMBOL-a2f36e39fa06dd69`.

```dart
static Future<void> predVstupemDavky({required GlucoseReadingDao dao, Duration limit=const Duration(seconds: 3), ...})
```

Před vstupem kalkulačky zkusí přenos s třísekundovým limitem. Výjimku ignoruje a kalkulačka pokračuje s existující DB; výpočet dávky nemění.

<a id="symbol-08aa52695a9ff5f4"></a>

### `SyaiDoDb.resetPodnetuProTest`

Identita `SYMBOL-08aa52695a9ff5f4`.

```dart
static void resetPodnetuProTest()
```

Vynuluje procesový podpis popředního hlídače. Produkční tok ji nepotřebuje.

<a id="symbol-5de8765c5b39ef50"></a>

### `SyaiDoDb.podnetPopredi`

Identita `SYMBOL-5de8765c5b39ef50`.

```dart
static Future<bool> podnetPopredi({required GlucoseReadingDao dao, SharedPreferences? prefs, Directory? dir})
```

Při zapnutém Syai porovná velikost a čas změny aktuální fronty. Nový podpis spustí `preved`; jako viděný jej uloží jen bez chyby a bez změny účtu. Vrací, zda se přenos pokusil spustit, nikoli zda něco zapsal.

<a id="symbol-325de9c2d6219d1a"></a>

### `prevedFrontuSyaiPredPrepnutim`

Identita `SYMBOL-325de9c2d6219d1a`.

```dart
Future<bool> prevedFrontuSyaiPredPrepnutim({required AppDatabase db, SharedPreferences? prefs, Directory? dir, DateTime? ted})
```

Před změnou účtu hledá body nad vyšším z push a DB kurzoru, převádí i vypnuté Syai pod starým účtem a bez relace a následně ověří každý chybějící čas+zdroj v DB.

Bez platformního pluginu vrací `true`, protože fronta v čistém prostředí není dostupná. Při selhání obnoví původní DB kurzor a vrátí `false`; konkrétní přihlašovací caller při zbývajícím blokujícím počtu změnu účtu odmítne, jiné callsites však bool nemusí použít stejně. Výběr začíná nad `max(push, db)`: dřívější coarse HTTP ack přes nerozpoznaný reject může bod skrýt před pre-switch převodem, pokud ještě nevznikla nezávislá DB kopie. Jde o reziduální riziko, ne prokázanou ztrátu.

## `syai_krok_pozadi.dart`

<a id="symbol-a819147fcbbc38aa"></a>

### `SyaiKrokPozadi`

Identita `SYMBOL-a819147fcbbc38aa`.

```dart
class SyaiKrokPozadi
```

Výsledek jednoho čtení pro hlavní smyčku: samostatná alarmová řada, push dávka, nové položky pro varování, potvrditelný kurzor, čas nejnovějšího měření a kód chyby.

<a id="symbol-a8353f5249463059"></a>

### `SyaiKrokPozadi.new`

Identita `SYMBOL-a8353f5249463059`.

```dart
const SyaiKrokPozadi({required bool zapnuto, List<Map<String,dynamic>> proAlarm=const [], List<Map<String,dynamic>> kOdeslani=const [], List<SyaiPolozka> nove=const [], int? novyKurzor, int? nejnovejsiMereniMs, String? chyba})
```

Neměnný obal s konstantou `vypnuto`; kolekce nejsou hluboce zmrazeny konstruktorem.

<a id="symbol-b24eeaf9d63d7633"></a>

### `SyaiKrokPozadi.cerstve`

Identita `SYMBOL-b24eeaf9d63d7633`.

```dart
List<Map<String, dynamic>> cerstve(DateTime ted)
```

Vrátí alarmové mapy, jejichž parsovatelný timestamp není starší než 15 minut. Neparsovatelný timestamp se nahradí rokem 0 a vypadne. Budoucí bod zde není znovu odmítnut; vstup už prošel frontou.

<a id="symbol-6ace58c2d803148b"></a>

### `syaiNaReading`

Identita `SYMBOL-6ace58c2d803148b`.

```dart
Map<String, dynamic> syaiNaReading(SyaiPolozka p)
```

Vytvoří mapu `value`, UTC ISO `timestamp`, `source=syai_app` a idempotency key. Směr, odesílatel a podpis do serverové/alarmové mapy nepřenáší.

<a id="symbol-d30e36e4e94d2cf4"></a>

### `nactiKrokSyai`

Identita `SYMBOL-d30e36e4e94d2cf4`.

```dart
Future<SyaiKrokPozadi> nactiKrokSyai({required SharedPreferences prefs, required DateTime ted, Directory? dir, Duration limit=kSyaiLimitCteni, Future<SyaiDavka> Function(...)? cteni})
```

Vypnuté nebo nečitelné nastavení vrací konstantu `vypnuto`. Zapnuté Syai čte zvlášť 12hodinovou alarmovou historii a zvlášť vše za push kurzorem. Každé čtení má standardně pět sekund.

Alarmový timeout celku vrací `syai_timeout`. Timeout pouze push části zachová alarmovou řadu a vrátí prázdný push. Push seřadí podle `prijato`, omezí na 1000 a kurzor nastaví jen za skutečně vybraný úsek; ostatní výjimky jsou `syai_exception`. Přímý background push sám nic nevkládá do Drift; lokální `pending` kopie vzniká jen nezávislou cestou `SyaiDoDb`.

<a id="symbol-ca97e6820ed07547"></a>

### `nactiKrokSyai.cti`

Identita `SYMBOL-ca97e6820ed07547`.

```dart
Future<SyaiDavka> cti({int? dolni, int? stopPod})
```

Lokální adaptér použije injektované čtení, nebo `SyaiFronta.vyber`. U injektované větve se `stopPod` nepředává, protože testovací kontrakt jej nemá; tato revize však testy nespustila.

<a id="symbol-59072bc4a6ba56d4"></a>

### `zadnyZivyZdrojZPozadi`

Identita `SYMBOL-59072bc4a6ba56d4`.

```dart
bool? zadnyZivyZdrojZPozadi({required bool syaiZapnuto, required bool syaiZive, required bool libreZive, required bool? dexcomZrcadlo})
```

Mimo zapnuté Syai vrací `null`. Živý libovolný zdroj vrací `false`; při neznámém Dexcom zrcadle bez jiného živého zdroje také `null`; teprve doložené tři neaktivní zdroje vrátí `true`.

<a id="symbol-d43230c9d5c280bf"></a>

### `syaiZiveVKroku`

Identita `SYMBOL-d43230c9d5c280bf`.

```dart
bool syaiZiveVKroku({required SharedPreferences prefs, required SyaiKrokPozadi krok, required DateTime ted})
```

Vybere novější čas z preferencí a právě načteného kroku a deleguje stavovému helperu. Pouze přesný stav `pripojeno` je `true`; výjimka je `false`.

<a id="symbol-0f8b839fc29c43a9"></a>

### `SyaiHlidacFronty`

Identita `SYMBOL-0f8b839fc29c43a9`.

```dart
class SyaiHlidacFronty
```

Procesový minutový hlídač změny aktuálního souboru. Potvrzuje podpis až po skutečně proběhlém CGM cyklu.

<a id="symbol-29a87fdbb3c50301"></a>

### `SyaiHlidacFronty._`

Identita `SYMBOL-29a87fdbb3c50301`.

```dart
SyaiHlidacFronty._()
```

Soukromý konstruktor statické služby.

<a id="symbol-d06d777ce076af7b"></a>

### `SyaiHlidacFronty.resetProTest`

Identita `SYMBOL-d06d777ce076af7b`.

```dart
static void resetProTest()
```

Vynuluje procesově zapamatovaný podpis; produkční tok ji nepoužívá.

<a id="symbol-6bae1ff467e47725"></a>

### `SyaiHlidacFronty._podpisFronty`

Identita `SYMBOL-6bae1ff467e47725`.

```dart
static Future<String?> _podpisFronty({required SharedPreferences prefs, Directory? dir})
```

Reloaduje preference a při zapnutém Syai vrátí `velikost|mtime` aktuálního dílu. Vypnutí, chybějící soubor nebo chyba je `null`.

<a id="symbol-397181289fc874c7"></a>

### `SyaiHlidacFronty.maNovaData`

Identita `SYMBOL-397181289fc874c7`.

```dart
static Future<bool> maNovaData({required SharedPreferences prefs, Directory? dir})
```

Porovná současný podpis s posledním potvrzeným. Nic nepotvrzuje a při nejistotě vrací `false`.

<a id="symbol-a93156d49f5362a8"></a>

### `SyaiHlidacFronty.tik`

Identita `SYMBOL-a93156d49f5362a8`.

```dart
static Future<bool> tik({required SharedPreferences prefs, required Future<bool> Function() cyklus, Directory? dir})
```

Při novém podpisu zavolá cyklus. Podpis označí jako viděný jen tehdy, když callback vrátí `true`; výjimku převádí na `false`. Změna souboru během cyklu vytvoří jiný podpis a příští tik ji znovu zachytí.

**Hranice:** podpis nerozlišuje obsah se stejnou velikostí a mtime; append běžně mění alespoň jeden z těchto údajů, ale skutečné chování souborového systému nebylo na zařízení ověřeno.

## Vnořené callbacky povýšené na semantic karty

<a id="symbol-2016571175c4b35f"></a>
### `SyaiFronta.vyber.@sort:1`

```dart
(a, b)
```
Seřadí deduplikované platné položky vzestupně podle `dateMs`. Mění jen pořadí výsledného seznamu; shodný čas vrací nulu a stabilita řazení není součástí kontraktu.

<a id="symbol-b9fc4eb4b6eafd4d"></a>
### `SyaiFronta.cislaDilu.@sort:1`

```dart
(a, b)
```
Řadí čísla otočených dílů sestupně pomocí porovnání `b` proti `a`. Platnost jmen už předtím filtruje `cisloDilu`.

<a id="symbol-2f624b333b11b6ad"></a>
### `SyaiDoDb._preved.@callback:1`

```dart
() => AccountScope.isCurrent(generace)
```
Výchozí guard ověřuje generaci účtu zachycenou na vstupu. Je to logická isolate-local kontrola, nikoli atomická transakce s DB nebo preferences.

<a id="symbol-6ab9ce0292be4f73"></a>
### `prevedFrontuSyaiPredPrepnutim.@callback:1`

```dart
() => true
```
Před přepnutím záměrně dovolí převod pod dosavadní účet i bez běžné generation guard. Bezpečnost závisí na úzkém použití account-switch helperu se starým user ID.

<a id="symbol-17304044343bfa38"></a>
### `prevedFrontuSyaiPredPrepnutim.@callback:2`

```dart
() async => true
```
Před přepnutím záměrně obejde požadavek aktivní relace. Callback sám neověřuje identitu ani user ID.

<a id="symbol-a1b624472464beae"></a>
### `nactiKrokSyai.@sort:1`

```dart
(a, b)
```
Seřadí nové push položky podle monotónního `prijatoMs` před omezením na 1000. Neřadí podle času měření; tím určuje prefix dávky i potvrditelný kurzor.


