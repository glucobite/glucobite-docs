# Kontrola a obnova zabezpečeného úložiště

[Technický tok a meze obnovy](../../technika/mistni-db-klic-a-obnova.md) · [Účet a vlastní data](../../uzivatel/ucet-a-data.md) · [Reference](../README.md)

Zdroj: `mobile/lib/core/services/secure_storage_recovery.dart`, SHA-256 `2e6025d872b9b81d37a51cac14a07596baa6f33c67a43c0f7261204171e577ea`. Celý vlastní soubor byl přečten. Tato stránka pokrývá **5 vlastních jednotek**; počet sekundárních deklarací je **5**. Identifikátory původní inventury jsou zachované; anonymní role už patří do počtu jednotek. Generované metody se nepřičítají.

**Ověření:** významy jsou odvozené staticky ze zdroje a přímých souvislostí. Aplikace, storage, preference, DB, test ani zařízení nebyly spuštěné. `NOT_EXECUTED` označuje tuto hranici důkazu a nenahrazuje níže popsané skutečné možné účinky metod. Stav sestavení či instalace má vlastní [matici vydání](../../zmeny/vydani.md).

## Jednotky

- [SecureStorageRecovery](#symbol-8d0f33b9c5971a71)
- [SecureStorageRecovery.new](#symbol-c4fac585e496a8a1)
- [SecureStorageRecovery.zkontrolujAObnov](#symbol-31ad1e05b674493a)
- [SecureStorageRecovery._daSeZasePsat](#symbol-d9aeec1f40f19c03)
- [SecureStorageRecovery._zapisPriznakResetu](#symbol-2ab19000b93c39b4)

<a id="symbol-8d0f33b9c5971a71"></a>

## `SecureStorageRecovery`

`SYMBOL-8d0f33b9c5971a71` · class · deklarace ř. 46, původní rozsah inventury 8–179 (může zahrnovat úvodní komentář).

```dart
class SecureStorageRecovery
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Řídí stupňovaný pokus o opětovnou použitelnost zabezpečeného úložiště při startu. |
| Vstupy | Injektovaná nebo výchozí FlutterSecureStorage a pauza; kontrolní klíč, probe klíč a přesný AuthSecureKeys seznam jsou statické závislosti. |
| Výstup | Objekt s veřejným Future\<bool> zkontrolujAObnov a interními preference/probe helpery. |
| Postup a větve | Začíná opakovaným čtením. Teprve po dvou chybách zkusí diagnostiku, tři auth delete a zápisovou zkoušku. Nouzové deleteAll následuje pouze po neúspěšné zkoušce. |
| Možné účinky při volání | Volané metody mohou odstranit auth klíče i celý obsah zvolené konfigurace secure storage a zapsat diagnostiku. Třída sama neotevírá DB ani neobnovuje staré řádky. |
| Chyby a meze | Zkouška není důkaz bezpečné obnovy původního master klíče. Uklizení DB souboru řeší jiná vrstva. Deklarovaný záměr dostupnosti neznamená bezpodmínečnou funkčnost telefonu nebo alarmů. |
| Volající a souvislosti | main před configureDependencies; testové helpery a testy auth/úklidu předávají paměťové náhrady. |
| Čas a souběh | Konstrukce je synchronní, kontroly a úklid čekají sekvenčně. Služba nemá společnou závoru nad dvěma současnými startup kontrolami nebo probe klíčem. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 35](../../technika/mistni-db-klic-a-obnova.md#localdb-example-35). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-c4fac585e496a8a1"></a>

## `SecureStorageRecovery.new`

`SYMBOL-c4fac585e496a8a1` · constructor · deklarace ř. 47, původní rozsah inventury 47–51 (může zahrnovat úvodní komentář).

```dart
SecureStorageRecovery({FlutterSecureStorage? storage, Duration pauzaMeziPokusy = const Duration(milliseconds: 400)})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří kontrolní službu nad konkrétní storage a pauzou mezi čteními. |
| Vstupy | Nepovinné FlutterSecureStorage? storage a Duration pauzaMeziPokusy s defaultem 400 ms. Null storage volí const FlutterSecureStorage(). |
| Výstup | Nová SecureStorageRecovery s final _storage a _pauza. |
| Postup a větve | Vybere závislost a uloží pauzu bez další validace. |
| Možné účinky při volání | Pouze inicializuje objekt; nečte kontrolní klíč ani nemaže přístupy. |
| Chyby a meze | Konstruktor neověřuje dostupnost platformy. Neplatí, že nulová nebo záporná pauza vyvolá chybu: podmíněné čekání se později vynechá. |
| Volající a souvislosti | main používá výchozí hodnoty; _obnova a další testové konstrukce injektují náhradu a Duration.zero. |
| Čas a souběh | Synchronní konstrukce bez await. První skutečná kontrola začne až zavoláním zkontrolujAObnov. |

### Parametry

| Parametr | Typ a vazba | Výchozí hodnota | Význam a validace | Jednotka |
|---|---|---|---|---|
| `storage` | `FlutterSecureStorage?`; nepovinný pojmenovaný | `null` | Náhrada zabezpečeného úložiště; null vybere výchozí FlutterSecureStorage. Konstruktor neověřuje funkčnost nativní storage. | Nevztahuje se |
| `pauzaMeziPokusy` | `Duration`; nepovinný pojmenovaný | `const Duration(milliseconds: 400)` | Čekání mezi opakovanými pokusy. Bez dolní meze; pomocník čeká jen kladnou Duration. | duration |

[Konkrétní neprovedený příklad 36](../../technika/mistni-db-klic-a-obnova.md#localdb-example-36). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-31ad1e05b674493a"></a>

## `SecureStorageRecovery.zkontrolujAObnov`

`SYMBOL-31ad1e05b674493a` · method · deklarace ř. 73, původní rozsah inventury 70–134 (může zahrnovat úvodní komentář).

```dart
Future<bool> zkontrolujAObnov()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyhodnotí úvodní použitelnost storage a podle potřeby provede stupňovaný úklid. |
| Vstupy | Bez parametrů; dvě kontrolní čtení klíče __storage_health_check__, pauza, tři auth klíče a interní probe. |
| Výstup | Future\<bool>: true při úvodním čtení bez výjimky nebo úspěšném probe; false při neúspěšném nouzovém zásahu/probe. |
| Postup a větve | Každý úspěšný návrat kontrolního read přijme jako true bez testu jeho obsahu. Po dvou chybách zkusí zapsat resetovou značku, jednotlivě smaže auth klíče s catch, provede probe a při false zkusí deleteAll a probe znovu. |
| Možné účinky při volání | Může změnit resetovou preference značku, odstranit přihlášení, vytvořit probe a v nouzi smazat všechny položky dané konfigurace storage. DB soubory sama nepřesouvá. |
| Chyby a meze | Úvodní true neověřuje zápis nebo platnost DB klíče. Diagnostika nemusí být trvale uložená. Nouzový deleteAll může ztratit i jiné klíče; vznik nového použitelného trezoru není obnovení původních dat. Main bool dále nevyhodnocuje. Vnější kroky nemají jediný všeobecný catch nebo deadline. |
| Volající a souvislosti | main v try/catch před DI; také staticky přečtené testové konstrukce s explicitní náhradou storage. |
| Čas a souběh | Nejvýše dvě úvodní sekvenční read s jednou podmíněnou pauzou 400 ms. Potom se awaituje preference pokus, tři jednotlivá delete, probe a případná nouze. Žádná vlastní horní mez čekání na platformní operaci nebo in-flight zámek. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 37](../../technika/mistni-db-klic-a-obnova.md#localdb-example-37). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-d9aeec1f40f19c03"></a>

## `SecureStorageRecovery._daSeZasePsat`

`SYMBOL-d9aeec1f40f19c03` · method · deklarace ř. 145, původní rozsah inventury 136–166 (může zahrnovat úvodní komentář).

```dart
Future<bool> _daSeZasePsat()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkouší, zda se jedna kontrolní hodnota dá zapsat a zpětně přečíst. |
| Vstupy | Bez parametrů; používá __storage_write_probe__ a text DateTime.now().microsecondsSinceEpoch. |
| Výstup | Future\<bool> se shodou přečtené a zapsané hodnoty; běžná write/read chyba vrací false. |
| Postup a větve | Zapíše časový text a přečte jej. Při úspěšném čtení uloží rovnost do funguje, potom zvlášť zkusí probe delete. Chyba úklidu verdikt nemění; při dřívější výjimce se vrací false už před úklidem. |
| Možné účinky při volání | Může vytvořit, přepsat a odstranit probe položku; loguje chyby. Nečte původní DB klíč ani nezaručuje zachování jiných hodnot nativní vrstvy. |
| Chyby a meze | Mismatched read vrací false i po dokončeném zápisu. Časová probe hodnota není náhodný šifrovací klíč. Paralelní probe používají stejný název a nemají vlastní koordinaci. |
| Volající a souvislosti | zkontrolujAObnov po jmenovitém úklidu a po případném deleteAll. |
| Čas a souběh | Jedna sekvence await write → await read, pak samostatný await delete, bez opakování a timeoutu. Úklid nemusí proběhnout po dřívější write/read chybě. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 38](../../technika/mistni-db-klic-a-obnova.md#localdb-example-38). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

<a id="symbol-2ab19000b93c39b4"></a>

## `SecureStorageRecovery._zapisPriznakResetu`

`SYMBOL-2ab19000b93c39b4` · method · deklarace ř. 168, původní rozsah inventury 168–178 (může zahrnovat úvodní komentář).

```dart
Future<void> _zapisPriznakResetu()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zkusí uložit čas, kdy kontrola storage přistoupila k resetovému úklidu. |
| Vstupy | Bez parametrů; klíč PrefKeys.secureStorageResetAt a nynější epoch milisekundy. |
| Výstup | Future\<void> po pokusu o diagnostický zápis, i při potlačené chybě. |
| Postup a větve | Načte preferences a awaituje setInt aktuálního času. Výjimky potlačí a návratový bool zápisu nevyhodnocuje. |
| Možné účinky při volání | Může přepsat poslední resetový čas v preferences. Sama nemaže token ani DB klíč. |
| Chyby a meze | Návrat nezaručuje trvale uloženou stopu a podmínku resetu nijak znovu neověřuje. Značka není potvrzením úspěšné opravy nebo obnovených dat. |
| Volající a souvislosti | zkontrolujAObnov po vyčerpání dvou úvodních kontrol a před jmenovitým mazáním auth klíčů. |
| Čas a souběh | Samostatný awaitovaný pokus před mazáním. Pozdější úklid se provede i po potlačeném selhání diagnostiky; nejde o společnou transakci s trezorem. |

**Parametry:** žádné explicitní parametry této jednotky; zachycený kontext a stav instance jsou popsány ve vstupech.

[Konkrétní neprovedený příklad 39](../../technika/mistni-db-klic-a-obnova.md#localdb-example-39). Důkazní základ tvoří uvedený SHA, deklarace, rozsah a popsané větve; runtime se tím nepotvrzuje.

## Pole, konstanty a hodnoty výčtu

Tyto položky se **nepočítají jako další funkce**. U každé je rozlišená hodnota od jejího pozdějšího použití. Typy a defaulty pocházejí z deklarace; knihovní operace mají vlastní hranice vysvětlené v technickém toku.

### `_storage`

Ř. 53 · typ `FlutterSecureStorage` · hodnota/definice `storage ?? const FlutterSecureStorage()`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určuje konkrétní backend čtení/zápisu trezoru. |
| Vstupy | FlutterSecureStorage; storage ?? const FlutterSecureStorage() |
| Výstup | Čtení pole poskytuje hodnotu typu FlutterSecureStorage: storage ?? const FlutterSecureStorage(). Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Určuje konkrétní backend čtení/zápisu trezoru. |
| Možné účinky při volání | Final odkaz nastaví konstruktor; operace storage mohou později měnit nativní úložiště. |
| Chyby a meze | Final neznamená úložiště beze změn; nativní dostupnost není ověřena konstrukcí. |
| Volající a souvislosti | Asynchronní metody vlastní služby. |
| Čas a souběh | Odkaz se během života instance nemění, ale mezi await operacemi může storage změnit jiný caller. |

### `_pauza`

Ř. 56 · typ `Duration` · hodnota/definice `pauzaMeziPokusy, výchozí 400 ms`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Určuje čekání mezi opakováními, nikoli timeout storage operace. |
| Vstupy | Duration; pauzaMeziPokusy, výchozí 400 ms |
| Výstup | Čtení pole poskytuje hodnotu typu Duration: pauzaMeziPokusy, výchozí 400 ms. Neprovádí samo uvedené pozdější operace callerů. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Určuje čekání mezi opakováními, nikoli timeout storage operace. |
| Možné účinky při volání | Final odkaz nastaví konstruktor, jinak se nemění. |
| Chyby a meze | Nulová/záporná Duration nečeká; čas volání storage není touto hodnotou omezen. |
| Volající a souvislosti | Opakovací větev služby. |
| Čas a souběh | Pauza se čeká jen mezi zbývajícími pokusy, nikoli po konečném pokusu. |

### `pocetKontrolnichCteni`

Ř. 61 · typ `int` · hodnota/definice `2`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Počet úvodních health read pokusů před resetovou větví. |
| Vstupy | int; 2 |
| Výstup | int 2, počet dovolených úvodních kontrolních čtení. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Počet úvodních health read pokusů před resetovou větví. |
| Možné účinky při volání | Neměnná deklarace; skutečné write/delete provádí až metoda. |
| Chyby a meze | Dva pokusy nejsou timeoutem; čekající read nemusí skončit jen uplynutím pauzy. |
| Volající a souvislosti | SecureStorageRecovery.zkontrolujAObnov řídí touto hodnotou read smyčku. |
| Čas a souběh | Konstanta se čte synchronně bez I/O; při použití omezí počet po sobě jdoucích úvodních read, nikoli délku jednotlivého Future. |

### `klicZkousky`

Ř. 65 · typ `String` · hodnota/definice `__storage_health_check__`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Klíč úvodního čtení; libovolný vrácený obsah včetně null se považuje za funkční čtení. |
| Vstupy | String; __storage_health_check__ |
| Výstup | String __storage_health_check__, jméno sentinel read položky. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Klíč úvodního čtení; libovolný vrácený obsah včetně null se považuje za funkční čtení. |
| Možné účinky při volání | Neměnná deklarace; skutečné write/delete provádí až metoda. |
| Chyby a meze | Null nebo libovolný text tohoto sentinel klíče neověřuje ostatní položky ani schopnost zápisu. |
| Volající a souvislosti | SecureStorageRecovery.zkontrolujAObnov předává jméno do úvodního storage.read. |
| Čas a souběh | Samotné čtení konstantního jména je synchronní. Asynchronní read nad tímto jménem provede až caller a přijme jakýkoli návrat bez výjimky. |

### `_klicProbe`

Ř. 68 · typ `String` · hodnota/definice `__storage_write_probe__`.

| Oblast | Konkrétní význam |
|---|---|
| Účel | Klíč pro pokus write/read stejného timestampu a následný delete. |
| Vstupy | String; __storage_write_probe__ |
| Výstup | String __storage_write_probe__, jméno write/read/delete zkušební položky. |
| Postup a větve | Deklarovaná hodnota či stav se používá takto: Klíč pro pokus write/read stejného timestampu a následný delete. |
| Možné účinky při volání | Neměnná deklarace; skutečné write/delete provádí až metoda. |
| Chyby a meze | Úspěšná read-back shoda se neobrací při pozdější chybě delete, probe tedy může zůstat uložená. |
| Volající a souvislosti | SecureStorageRecovery._daSeZasePsat jej používá pro write, read-back a pokus o delete. |
| Čas a souběh | Jméno je synchronní neměnná konstanta. Dvě souběžné probe nad stejným jménem mohou přepsat hodnotu mezi write a read; vlastní mutex není. |
