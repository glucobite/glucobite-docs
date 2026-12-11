# Dialog nesouladu ručního ISF

[Uživatelský postup](../../uzivatel/isf-nesouhlas.md) · [Mobilní kontrakt návrhu](kalkulacka-mobilni-kontrakt.md) · [Pravidla ISF](../../medicina/isf.md) · [Profilové API](../../api/profil-a-mereni.md)

Soubor `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart` řídí zobrazení, volbu a návazné operace profilu. Nepočítá ISF, procentní práh nesouladu nebo dávku. Vstupem je `IsfManualNesouhlas` z návrhu serveru. Individuální karty níže zachovávají identitu deklarací i vnořených callbacků.

Hodnoty `rucni` a `vypocteny` používají projektovou jednotku **mmol/l na jednotku inzulinu**, popsanou v [modulovém výkladu ISF](../../medicina/isf.md). Dvě desetinná místa v registračním klíči jsou pouze formát místního porovnání; payload používá původní hodnoty. Níže uvedené signatury jsou ručně vyjádřený současný kontrakt. Jména `builder`, `onPressed` a `callback` označují role anonymních funkcí, nikoli nově pojmenované deklarace v aplikaci.

## Průchod od odpovědi k výsledku

`MealInsightCard` v Ready předává `suggestion.isfEvidence?.nesouhlas`, při `potvrzuji` místo něj null. V EatCarbs předává nesoulad bez této Ready podmínky. V obou větvích váže `poUprave` na `BolusCalculatorCubit.prepocitat`; ostatní stavové větve tento obal nepoužívají. Jde o zdejší dosažitelnou cestu, nikoli ověření celého výpočtu nebo obrazovky.

`initState` a `didUpdateWidget` zkusí plánování. Registr vyžaduje neprázdný model, true serverový flag a dosud neoznačený klíč. Označí jej dříve než přidá post-frame callback. Ten drží tehdejší model; pozdější změna vstupu callback neruší. Dialog a profil chrání vybrané kontroly `mounted`, nikoli zámek generace nebo společný busy příznak.

Dialog vrací enum nebo null. Tři callbacky jen zavřou route s volbou; neprovádějí serverový zápis. `Upravit` otevírá profil a po návratu volá `poUprave` i bez doložené změny formuláře. `prepocitat` použije poslední požadavek; při jeho absenci, uzavřeném cubitu nebo Ready potvrzování končí. Nové načtení se přes `VoidCallback` v hlídači nečeká. Uložení `Smazat ruční` a `Nechat` samo tento callback nespustí.

Typový alias `UlozProfil = Future<void> Function(Map<String,dynamic> pole)` umožňuje nahradit výchozí ukládání. Obdobně lze nahradit otevření profilu. Produkční výchozí cesta je GetIt → ProfileRepository.updateProfile → ProfileApiClient.updateProfile → PUT `/api/v1/profile`; vrácená mapa se v tomto hlídači nepoužije. [Přijetí a slučování profilových polí](../../api/profil-a-mereni.md) je samostatný již popsaný kontrakt.

## Paměť, text a chyby

`static final Set<String> _ukazano` není uložená preference účtu. Klíč obsahuje pouze dvě hodnoty s `toStringAsFixed(2)`, oddělené `|`; jiná přesná čísla mohou mít stejný klíč a účet v něm není. Značka zůstává při zavření bez volby, úpravě profilu, úspěšném uložení i zániku widgetu před otevřením. Catch ukládací části ji odstraňuje, avšak další dialog sama neplánuje. Různé klíče se mohou naplánovat souběžně; registr není obecná modální fronta. Testovací `vymazat` není automatický produkční reset.

Titulek, tlačítka a zprávy používají lokalizace. Obsah `n.popis` bere předaný text nebo český náhradní popis modelu, takže se nepřekládá jen změnou jazyka ovládání. Payload ponechání používá `n.nechatKlic` (výchozí modelový klíč `isf_nesouhlas_nechat`) a původní double hodnoty; tato funkce je místně nevaliduje ani nezaokrouhluje.

Ukládací try zahrnuje await a úspěchový snackbar. Chyba zobrazení po dokončeném zápisu tedy může vést ke stejné catch zprávě a odznačení jako chyba požadavku. Mimo try zůstává dialog, otevření profilu i získání lokalizací a messengeru před ukládáním. Po await uložení zde další mounted kontrola není. Zachycené `e` jde do debugPrint bez místního maskování; z tohoto statického čtení nelze vyvozovat obsah skutečných logů. Nebyl proveden telefonní průchod, běh testů ani síťový požadavek; [obrazové scénáře](../../media/isf-nesouhlas.md) jsou pouze plán.

## Jednotlivé jednotky

<a id="symbol-159ceb937f0891d0"></a>

### `IsfNesouhlasVolba`

**Signatura:**

```dart
enum IsfNesouhlasVolba { smazat, upravit, nechat }
```

**Identita:** `SYMBOL-159ceb937f0891d0` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:25–25`

**Účel:** Pojmenuje tři možné výsledky dialogu nesouladu ručního a vypočteného ISF.

**Vstupy:** Nemá argumenty; hodnoty jsou smazat, upravit a nechat.

**Výsledek:** Typovaná volba. Zavření bez volby představuje null v návratovém typu dialogu, nikoli čtvrtou položku enumu.

**Postup:** Jde o deklaraci hodnot, nikoli rozhodnutí podle čísel. Význam přiřazuje až isfNesouhlasPayload a _ukazat.

**Vedlejší účinky:** Žádné; deklarace neukládá profil ani nemění dávku.

**Chyby a meze:** Sama nevaliduje ISF ani dostupnost serveru.

**Návaznosti:** Tři onPressed callbacky vracejí konkrétní hodnotu; payload a hlídač ji rozlišují.

<a id="symbol-4b41fe276f194a10"></a>

### `IsfNesouhlasRegistr`

**Signatura:**

```dart
class IsfNesouhlasRegistr
```

**Identita:** `SYMBOL-4b41fe276f194a10` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:37–57`

**Účel:** Drží v paměti sdílený seznam dvojic ISF, pro které už byl dialog naplánovaný.

**Vstupy:** Metody přijímají IsfManualNesouhlas; smiUkazat dovoluje null.

**Výsledek:** Klíč dvojice, podmínka zobrazení nebo změna statické množiny podle volané metody.

**Postup:** Soukromý konstruktor a statické metody pracují s jednou final Set\<String> _ukazano. Klíč obsahuje pouze ruční a vypočtenou hodnotu formátovanou na dvě desetinná místa.

**Vedlejší účinky:** Mění pouze paměť procesu; nečte ani nezapisuje serverovou preferenci.

**Chyby a meze:** Klíč neobsahuje účet, identitu widgetu ani přesná nezaokrouhlená čísla. Nejde o trvalou perzistenci, globální frontu dialogů nebo ověření platnosti hodnot.

**Návaznosti:** _naplanovat používá kontrolu a označení, zachycená chyba v _ukazat odznačuje. vymazat je označené pro testy.

<a id="symbol-98997f6400fc787a"></a>

### `IsfNesouhlasRegistr._`

**Signatura:**

```dart
IsfNesouhlasRegistr._()
```

**Identita:** `SYMBOL-98997f6400fc787a` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:38–38`

**Účel:** Uzavírá běžné vytváření instancí statického registru soukromým pojmenovaným konstruktorem.

**Vstupy:** Žádné argumenty.

**Výsledek:** Instance by vznikla jen při přístupném volání ze stejné knihovny; zde se registr používá staticky.

**Postup:** Prázdné tělo konstruktoru neprovádí inicializaci ani vyčištění množiny.

**Vedlejší účinky:** Neresetuje _ukazano a nevolá žádné úložiště.

**Chyby a meze:** Soukromí konstruktoru není zámek souběhu ani izolace podle uživatele.

**Návaznosti:** V přečteném produkčním souboru není jeho volání; statické metody jej nepotřebují.

<a id="symbol-b747b8ee10671a4c"></a>

### `IsfNesouhlasRegistr.klic`

**Signatura:**

```dart
static String klic(IsfManualNesouhlas n)
```

**Identita:** `SYMBOL-b747b8ee10671a4c` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:42–43`

**Účel:** Sestaví porovnávací klíč dvojice pro potlačení opakovaného dialogu.

**Vstupy:** n.rucni a n.vypocteny typu double.

**Výsledek:** String ve tvaru ruční.toStringAsFixed(2)|vypočtený.toStringAsFixed(2).

**Postup:** Zavolá toStringAsFixed(2) pro obě hodnoty v daném pořadí a spojí je znakem |. Neměří procentní rozdíl.

**Vedlejší účinky:** Žádné vlastní I/O nebo změna množiny.

**Chyby a meze:** Různé hodnoty se stejným formátovaným výsledkem sdílejí klíč. Funkce zde hodnoty neomezuje, nekontroluje konečnost a nepřidává identitu účtu.

**Návaznosti:** smiUkazat, oznacit a odznacit.

<a id="symbol-08144af3b6901616"></a>

### `IsfNesouhlasRegistr.smiUkazat`

**Signatura:**

```dart
static bool smiUkazat(IsfManualNesouhlas? n)
```

**Identita:** `SYMBOL-08144af3b6901616` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:45–47`

**Účel:** Rozhodne, zda lze pro předanou dvojici naplánovat dialog.

**Vstupy:** Nullable IsfManualNesouhlas a nynější obsah statické množiny.

**Výsledek:** true právě při n != null, n.zobrazitDialog a nepřítomnosti klic(n) v _ukazano.

**Postup:** Použije zkrácené logické vyhodnocení v uvedeném pořadí. Pro null se nečte flag ani nevytváří klíč.

**Vedlejší účinky:** Pouze čte registr; sama nic neoznačuje.

**Chyby a meze:** Neověřuje procenta, účet, aktivní route nebo to, zda je jiný dialog otevřený. Serverový flag je nutná, nikoli jediná podmínka.

**Návaznosti:** _naplanovat při inicializaci a aktualizaci hlídače.

<a id="symbol-7319571a56d4582b"></a>

### `IsfNesouhlasRegistr.oznacit`

**Signatura:**

```dart
static void oznacit(IsfManualNesouhlas n)
```

**Identita:** `SYMBOL-7319571a56d4582b` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:49–49`

**Účel:** Zapamatuje dvojici ještě před zobrazením dialogu.

**Vstupy:** IsfManualNesouhlas, z něhož klic vytvoří řetězec.

**Výsledek:** void; klíč je obsažen ve statické množině.

**Postup:** Provede _ukazano.add(klic(n)); opakované přidání téhož klíče netvoří další položku.

**Vedlejší účinky:** Změna paměti sdíleného registru.

**Chyby a meze:** Neukládá uživatelovu volbu a neznamená, že se dialog skutečně vykreslil nebo byl potvrzen.

**Návaznosti:** _naplanovat před addPostFrameCallback.

<a id="symbol-b209385b82836a0e"></a>

### `IsfNesouhlasRegistr.odznacit`

**Signatura:**

```dart
static void odznacit(IsfManualNesouhlas n)
```

**Identita:** `SYMBOL-b209385b82836a0e` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:51–52`

**Účel:** Znovu dovolí budoucí naplánování této dvojice po zachycené chybě.

**Vstupy:** IsfManualNesouhlas se stejným formátovaným klíčem.

**Výsledek:** void; klíč je odstraněn z množiny, pokud tam byl.

**Postup:** Provede _ukazano.remove(klic(n)). Sama další dialog nenaplánuje.

**Vedlejší účinky:** Změna paměti registru bez serverového požadavku.

**Chyby a meze:** Neodvolá případnou již uloženou změnu profilu. Další zobrazení stále vyžaduje další průchod _naplanovat a true serverový flag.

**Návaznosti:** catch větev _ukazat po chybě v chráněné ukládací části.

<a id="symbol-c6fe99a346b1eb64"></a>

### `IsfNesouhlasRegistr.vymazat`

**Signatura:**

```dart
static void vymazat()
```

**Identita:** `SYMBOL-c6fe99a346b1eb64` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:54–56`

**Účel:** Vyčistí celý paměťový registr pro oddělení testovacích případů.

**Vstupy:** Žádné argumenty.

**Výsledek:** void; množina je prázdná.

**Postup:** Přímo volá _ukazano.clear(); anotace visibleForTesting vyjadřuje zamýšlené použití.

**Vedlejší účinky:** Odstraňuje všechny místní klíče, ne serverové preference.

**Chyby a meze:** Není to uživatelská volba resetu ani doložený reset při změně účtu. Z existence helperu nelze dovodit automatické produkční volání.

**Návaznosti:** V nalezených testovacích callbackách setUp/tearDown; hlídač jej nevolá.

<a id="symbol-2c63c529b61ac681"></a>

### `isfNesouhlasPayload`

**Signatura:**

```dart
Map<String, dynamic>? isfNesouhlasPayload(IsfNesouhlasVolba volba, IsfManualNesouhlas n)
```

**Identita:** `SYMBOL-2c63c529b61ac681` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:59–79`

**Účel:** Převede volbu na omezenou změnu profilu, aniž by požadavek odeslala.

**Vstupy:** IsfNesouhlasVolba a IsfManualNesouhlas obsahující hodnoty a nechatKlic.

**Výsledek:** smazat → {'isf_manual': null}; nechat → {'data_source_preferences': {n.nechatKlic: {'rucni': n.rucni, 'vypocteny': n.vypocteny}}}; upravit → null.

**Postup:** Switch přes všechny tři hodnoty enumu. Pro ponechání přenáší původní double hodnoty bez zdejšího zaokrouhlení a používá předaný nechatKlic.

**Vedlejší účinky:** Vytváří novou mapu. Neprovádí I/O, přepočet ani lokální mutaci modelu.

**Chyby a meze:** Nekontroluje rozsah čísel nebo povolenost klíče. Zaokrouhlení klíče registru se nepřenáší automaticky do payloadu. Smazání ručního pole nemaže vypočtenou historii.

**Návaznosti:** _ukazat po výsledku dialogu; upravit se v něm řeší dřívější vlastní větví.

<a id="symbol-b2f5adcaf8c2b576"></a>

### `ukazIsfNesouhlasDialog`

**Signatura:**

```dart
Future<IsfNesouhlasVolba?> ukazIsfNesouhlasDialog(BuildContext context, IsfManualNesouhlas n)
```

**Identita:** `SYMBOL-b2f5adcaf8c2b576` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:81–112`

**Účel:** Otevře výběrový dialog s popisem nesouladu a vrátí uživatelovu volbu.

**Vstupy:** BuildContext s AppLocalizations a model nesouladu n.

**Výsledek:** Future<IsfNesouhlasVolba?> z showDialog; null znamená zavření bez enum volby.

**Postup:** Načte lokalizace přes of(context)!, zavolá showDialog a builder sestaví AlertDialog. Titulek a tlačítka jsou lokalizované; obsah je přímo n.popis.

**Vedlejší účinky:** Otevře dialog v navigaci. Tato funkce sama nevolá repository a neoznačuje registr.

**Chyby a meze:** Nemá vlastní catch, mounted kontrolu ani override barrierDismissible. Sama netestuje zobrazitDialog a nepočítá práh rozdílu. Absence lokalizací může selhat před otevřením.

**Návaznosti:** _ukazat; hlídač zpracovává až vrácenou volbu.

<a id="ui-ca029d0b24b6c25b"></a>
**Otevření dialogu `UI-ca029d0b24b6c25b`** (`showDialog<IsfNesouhlasVolba>`, `isf_nesouhlas_dialog.dart:87`, vlastník `ukazIsfNesouhlasDialog`): Dialog NEW11 o nesouhlasu ručního ISF (`showDialog<IsfNesouhlasVolba>`): titulek `isfDisagreeTitle` a popis ze serveru (`n.popis`). Volby jsou smazat ruční hodnotu, upravit a nechat; zavření bez volby vrátí `null`. Dialog volbu jen vrací, její provedení popisují karty této stránky; hodnoty se tu nehodnotí (DK11).

<a id="symbol-f6e3351fd3fec0cc"></a>

### `ukazIsfNesouhlasDialog.@builder:1`

**Signatura:**

```dart
Widget builder(BuildContext ctx)
```

**Identita:** `SYMBOL-f6e3351fd3fec0cc` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:89–110`

**Účel:** Sestaví konkrétní obsah dialogu a tři návratová tlačítka.

**Vstupy:** Dialogový context ctx a uzavřené n a l10n z funkce.

**Výsledek:** AlertDialog s key isf_nesouhlas_dialog, Text(n.popis) a třemi actions.

**Postup:** V pořadí vloží TextButton Smazat ruční, TextButton Upravit a FilledButton Nechat. Každé tlačítko má samostatný key a callback Navigator.pop.

**Vedlejší účinky:** Sestavení widgetů bez ukládání profilu.

**Chyby a meze:** Text modelu není přeložen tímto builderem; serverový nebo český náhradní text může zůstat i při jiné lokalizaci. FilledButton zde sám nedokládá doporučení konkrétní volby.

**Návaznosti:** Flutter showDialog z ukazIsfNesouhlasDialog.

<a id="symbol-c1b8a23a835cec5d"></a>

### `ukazIsfNesouhlasDialog.@builder:1.@onPressed:1`

**Signatura:**

```dart
void onPressed()
```

**Identita:** `SYMBOL-c1b8a23a835cec5d` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:96–96`

**Účel:** Vrátí z dialogu volbu Smazat ruční.

**Vstupy:** Klepnutí na isf_nesouhlas_smazat a uzavřený dialogový ctx.

**Výsledek:** Navigator.pop(ctx, IsfNesouhlasVolba.smazat).

**Postup:** Jedním voláním zavře route a předá enum hodnotu čekajícímu Future.

**Vedlejší účinky:** Zavření dialogu; žádný přímý zápis profilu.

**Chyby a meze:** Kliknutí není potvrzení serverového smazání; následné ukládání může selhat.

**Návaznosti:** TextButton v builderu dialogu; výsledek přijímá _ukazat.

<a id="symbol-6f33e82549aed13e"></a>

### `ukazIsfNesouhlasDialog.@builder:1.@onPressed:2`

**Signatura:**

```dart
void onPressed()
```

**Identita:** `SYMBOL-6f33e82549aed13e` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:101–101`

**Účel:** Vrátí z dialogu volbu Upravit.

**Vstupy:** Klepnutí na isf_nesouhlas_upravit a dialogový ctx.

**Výsledek:** Navigator.pop(ctx, IsfNesouhlasVolba.upravit).

**Postup:** Zavře dialog a vrátí enum. Profil otevírá teprve _ukazat po návratu.

**Vedlejší účinky:** Pouze navigační výsledek dialogu.

**Chyby a meze:** Samo neotevírá ani neukládá formulář a nezaručuje, že v něm uživatel něco změní.

**Návaznosti:** Druhý TextButton v builderu; větev upravit v _ukazat.

<a id="symbol-72136911333f16c2"></a>

### `ukazIsfNesouhlasDialog.@builder:1.@onPressed:3`

**Signatura:**

```dart
void onPressed()
```

**Identita:** `SYMBOL-72136911333f16c2` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:106–106`

**Účel:** Vrátí z dialogu volbu Nechat.

**Vstupy:** Klepnutí na isf_nesouhlas_nechat a dialogový ctx.

**Výsledek:** Navigator.pop(ctx, IsfNesouhlasVolba.nechat).

**Postup:** Zavře dialog s hodnotou nechat; mapu preference vytváří až isfNesouhlasPayload.

**Vedlejší účinky:** Zavření dialogu bez vlastní perzistence.

**Chyby a meze:** Samotné klepnutí nedokládá uložení preference, odstranění budoucích všech dialogů ani klinickou vhodnost ISF.

**Návaznosti:** FilledButton v builderu; ukládací větev _ukazat.

<a id="symbol-850144dba47f6320"></a>

### `IsfNesouhlasHlidac`

**Signatura:**

```dart
class IsfNesouhlasHlidac extends StatefulWidget
```

**Identita:** `SYMBOL-850144dba47f6320` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:114–141`

**Účel:** Obalí existující kartu návrhu logikou jednorázového dialogu a zpracováním volby.

**Vstupy:** Povinný nullable nesouhlas a child; nepovinné ulozProfil, otevritProfil a poUprave.

**Výsledek:** StatefulWidget, jehož build vrací původní child, zatímco stav provádí plánování.

**Postup:** Definuje neměnná vstupní pole a vytvoří _IsfNesouhlasHlidacState. UlozProfil je typedef Future\<void> Function(Map<String,dynamic>); volitelný callback nahrazuje výchozí repository cestu.

**Vedlejší účinky:** Konstrukce sama nic neukazuje ani neukládá. Účinky vznikají v životním cyklu stavu.

**Chyby a meze:** Obal nepřepočítává ISF nebo dávku. Injektované callbacky jsou alternativy, nikoli současně volané doplňky výchozího chování.

**Návaznosti:** MealInsightCard pro BolusCalcReady a BolusCalcEatCarbs.

<a id="symbol-26800b4b6c31d3f7"></a>

### `IsfNesouhlasHlidac.new`

**Signatura:**

```dart
const IsfNesouhlasHlidac({Key? key, required IsfManualNesouhlas? nesouhlas, required Widget child, UlozProfil? ulozProfil, Future<void> Function(BuildContext context)? otevritProfil, VoidCallback? poUprave})
```

**Identita:** `SYMBOL-26800b4b6c31d3f7` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:117–124`

**Účel:** Předá vstupy a volitelné náhradní operace do hlídače.

**Vstupy:** key, required nesouhlas a child, optional ulozProfil, otevritProfil, poUprave.

**Výsledek:** Instance widgetu; const konstruktor umožňuje const použití při konstantních argumentech.

**Postup:** Field-formal argumenty uloží hodnoty do final polí; neprovádí vlastní validaci nebo I/O.

**Vedlejší účinky:** Žádný vlastní zápis, zobrazení nebo vyčištění registru.

**Chyby a meze:** required nesouhlas může být null. Povinnost předat pole neznamená přítomnost serverového nesouladu.

**Návaznosti:** Dvě větve MealInsightCard a syntetické testovací sestavení, jehož běh se zde neopakoval.

<a id="symbol-d158d61a22dafad1"></a>

### `IsfNesouhlasHlidac.createState`

**Signatura:**

```dart
State<IsfNesouhlasHlidac> createState()
```

**Identita:** `SYMBOL-d158d61a22dafad1` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:139–140`

**Účel:** Poskytne Flutteru stavovou část hlídače.

**Vstupy:** Žádné vlastní argumenty.

**Výsledek:** Nová _IsfNesouhlasHlidacState jako State\<IsfNesouhlasHlidac>.

**Postup:** Jednovýrazová návratová konstrukce stavu; samotné plánování začne až initState.

**Vedlejší účinky:** Vytvoření stavového objektu, nikoli reset statické množiny.

**Chyby a meze:** Nový stav není nový paměťový registr a sám nedovolí znovu stejnou dvojici.

**Návaznosti:** Framework při vložení StatefulWidget do stromu.

<a id="symbol-a7905b653ae658ef"></a>

### `_IsfNesouhlasHlidacState`

**Signatura:**

```dart
class _IsfNesouhlasHlidacState extends State<IsfNesouhlasHlidac>
```

**Identita:** `SYMBOL-a7905b653ae658ef` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:143–216`

**Účel:** Řídí načasování dialogu, navigaci k profilu a uložení dvou zbývajících voleb.

**Vstupy:** Aktuální widget a lifecycle callbacky; výsledek dialogu a asynchronních operací.

**Výsledek:** Původní child a vedlejší dialogové, navigační či ukládací účinky.

**Postup:** initState i didUpdateWidget volají _naplanovat; _ukazat po post-frame provede vybranou větev. Nemá vlastní busy flag, frontu nebo lokální kopii dávkového výpočtu.

**Vedlejší účinky:** Sdílený registr, navigace, PUT profilu přes repository, snackbar a debugPrint zachycené chyby.

**Chyby a meze:** Označení stejné dvojice brání opakování, ale různé dvojice se mohou naplánovat zvlášť. Kontroly mounted neruší již běžící operaci ani nejsou zámkem nové generace vstupu.

**Návaznosti:** Stav vrácený createState, jeho metody volá framework a místní callbacky.

<a id="symbol-ae512d292a367eec"></a>

### `_IsfNesouhlasHlidacState.initState`

**Signatura:**

```dart
void initState()
```

**Identita:** `SYMBOL-ae512d292a367eec` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:144–148`

**Účel:** Při vzniku stavu nabídne první naplánování dialogu.

**Vstupy:** Aktuální widget.nesouhlas po frameworkové inicializaci.

**Výsledek:** void; případně naplánovaný post-frame callback.

**Postup:** Nejprve super.initState(), potom _naplanovat(). Rozhodnutí o null, flagu a duplicitě deleguje registru.

**Vedlejší účinky:** Možné okamžité označení dvojice a naplánování budoucího zobrazení.

**Chyby a meze:** Nečeká na dialog a neověřuje dostupnost serveru nebo úplnost výpočtu.

**Návaznosti:** Flutter při vložení nového stavu do stromu.

<a id="symbol-f2f132952b4a04bd"></a>

### `_IsfNesouhlasHlidacState.didUpdateWidget`

**Signatura:**

```dart
void didUpdateWidget(covariant IsfNesouhlasHlidac oldWidget)
```

**Identita:** `SYMBOL-f2f132952b4a04bd` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:150–154`

**Účel:** Znovu vyhodnotí možnost dialogu při aktualizaci existujícího hlídače.

**Vstupy:** Nový widget a oldWidget stejného typu.

**Výsledek:** void; případně další plánování pro dosud neoznačený klíč.

**Postup:** Po super.didUpdateWidget(oldWidget) vždy zavolá _naplanovat. Neprovádí vlastní porovnání starých a nových hodnot.

**Vedlejší účinky:** Možné označení a callback; stejnou dvojici filtruje registr.

**Chyby a meze:** Neodvolá starší post-frame callback ani dříve otevřený dialog. Změna vstupu sama nevyčistí historii.

**Návaznosti:** Flutter při změně konfigurace stejného stavového widgetu.

<a id="symbol-44fc1d5844fa5277"></a>

### `_IsfNesouhlasHlidacState._naplanovat`

**Signatura:**

```dart
void _naplanovat()
```

**Identita:** `SYMBOL-44fc1d5844fa5277` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:156–163`

**Účel:** Rezervuje dvojici a odloží zobrazení až za nynější snímek.

**Vstupy:** widget.nesouhlas a sdílený registr.

**Výsledek:** void; bez povolení okamžitý návrat, jinak post-frame callback s zachyceným n.

**Postup:** Uloží n do místní proměnné, ověří smiUkazat, hned oznacit(n!) a potom addPostFrameCallback. Rezervace před callbackem potlačuje další naplánování téhož klíče.

**Vedlejší účinky:** Mění množinu ještě před tím, než se dialog otevře.

**Chyby a meze:** Při pozdějším unmount se značka sama nevrací. Callback drží původní n; pozdější změna widget.nesouhlas jej nezruší ani nenahradí.

**Návaznosti:** initState a didUpdateWidget.

<a id="symbol-874d84c7b86b3dcf"></a>

### `_IsfNesouhlasHlidacState._naplanovat.@addPostFrameCallback:1`

**Signatura:**

```dart
void callback(Duration _)
```

**Identita:** `SYMBOL-874d84c7b86b3dcf` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:162–162`

**Účel:** Po dokončení snímku předá zachycenou dvojici asynchronnímu zobrazení.

**Vstupy:** Frameworkový argument _ je ignorován; n je uzavřené z plánování.

**Výsledek:** Spuštěné _ukazat(n); callback nepřidává vlastní čekání nebo catch.

**Postup:** Jednovýrazově zavolá _ukazat pro dříve rezervovaná data.

**Vedlejší účinky:** Zahájí dialogovou cestu, pokud _ukazat projde mounted kontrolou.

**Chyby a meze:** Změnu nynějších vstupů znovu neověřuje. Není to rušení starých návrhů ani bezpečnostní zámek asynchronních operací.

**Návaznosti:** WidgetsBinding.instance.addPostFrameCallback z _naplanovat.

<a id="symbol-bb6e38067d21258c"></a>

### `_IsfNesouhlasHlidacState._ukazat`

**Signatura:**

```dart
Future<void> _ukazat(IsfManualNesouhlas n) async
```

**Identita:** `SYMBOL-bb6e38067d21258c` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:165–200`

**Účel:** Zpracuje volbu dialogu do navigace nebo změny profilu a zobrazí výsledek.

**Vstupy:** Zachycený model n, mounted stav a volitelné callbacky widgetu.

**Výsledek:** Future\<void>; žádný výsledek dávky ani návratový profil nevrací.

**Postup:** Před dialogem kontroluje mounted. Po await při null nebo unmount končí. Upravit zvolí custom/default otevření profilu, await, znovu mounted, potom poUprave?.call() a konec. Jinak vytvoří payload, zachytí messenger/l10n a v try await uloží; poté vypíše úspěch podle smazat/nechat. Catch vypíše debugPrint s e, odznačí dvojici a nabídne chybový snackbar.

**Vedlejší účinky:** Otevření dialogu/profilu, případný PUT, změna registru a snackbar. Při smazat/nechat nevolá poUprave ani nový návrh.

**Chyby a meze:** Null zavření a unmount ponechají značku. Otevření dialogu/profilu, payload a lookup messenger/l10n jsou mimo ukládací try. Catch zahrnuje i úspěchový snackbar, takže odznačení samo neprokazuje neuložený profil. Po await uložení není další mounted kontrola. DebugPrint obsahuje text zachycené chyby bez místního maskování.

**Návaznosti:** Post-frame callback. poUprave je v MealInsightCard navázané na prepocitat; jeho Future se přes VoidCallback zde nečeká.

<a id="symbol-c0f63675ab51f1ac"></a>

### `_IsfNesouhlasHlidacState._ulozProfil`

**Signatura:**

```dart
static Future<void> _ulozProfil(Map<String, dynamic> pole) async
```

**Identita:** `SYMBOL-c0f63675ab51f1ac` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:202–204`

**Účel:** Provede výchozí uložení mapy přes již registrovaný ProfileRepository.

**Vstupy:** Map<String,dynamic> pole vytvořená payload helperem.

**Výsledek:** Future\<void>; čeká na updateProfile a zahodí jeho vrácenou mapu.

**Postup:** GetIt.instance\<ProfileRepository>() vyhledá repository a zavolá updateProfile(pole). Repository deleguje ProfileApiClient.updateProfile na PUT /api/v1/profile.

**Vedlejší účinky:** Síťový zápis přes existující klientský průchod; helper sám nevytváří offline frontu ani novou cache.

**Chyby a meze:** Vlastní catch nemá. Selhání DI, požadavku či převodu odpovědi propaguje do ukládacího try v _ukazat. Samotné odeslání nepotvrzuje zobrazený nový návrh.

**Návaznosti:** _ukazat pouze pokud widget.ulozProfil není předané.

<a id="symbol-840a472c53864d8a"></a>

### `_IsfNesouhlasHlidacState._otevritProfil`

**Signatura:**

```dart
static Future<void> _otevritProfil(BuildContext context)
```

**Identita:** `SYMBOL-840a472c53864d8a` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:206–212`

**Účel:** Otevře pacientský profil nad nynějším kontextem karty.

**Vstupy:** BuildContext volajícího hlídače.

**Výsledek:** Future\<void> z Navigator.of(context).push\<void>(MaterialPageRoute\<void>(...)).

**Postup:** Použije Navigator.of(context) a route s builderem const ProfilePage. Nepoužívá pojmenovanou route ani zde nevynucuje rootNavigator.

**Vedlejší účinky:** Přidá profil na navigační zásobník; při návratu pokračuje čekající _ukazat.

**Chyby a meze:** Dokončení Future znamená návrat z route, nikoli potvrzení uložení nebo změny ISF. Navigační chyba se v této větvi místně nezachytává.

**Návaznosti:** Větev upravit v _ukazat, pokud není widget.otevritProfil.

<a id="symbol-2f64a73cea2a0245"></a>

### `_IsfNesouhlasHlidacState._otevritProfil.@builder:1`

**Signatura:**

```dart
Widget builder(BuildContext _)
```

**Identita:** `SYMBOL-2f64a73cea2a0245` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:210–210`

**Účel:** Dodá otevřené route obsah pacientského profilu.

**Vstupy:** Argument builderu _ se nepoužívá.

**Výsledek:** const ProfilePage().

**Postup:** Jednovýrazově vytvoří stránku bez předání dvojice ISF nebo callbacku pro uložení.

**Vedlejší účinky:** Zde pouze konstrukce widgetu; životní cyklus celé ProfilePage je samostatný kontrakt.

**Chyby a meze:** Tento builder sám nemění ruční ISF a neprokazuje úspěšné načtení profilu.

**Návaznosti:** MaterialPageRoute v _otevritProfil.

<a id="symbol-509d30bf054af6b7"></a>

### `_IsfNesouhlasHlidacState.build`

**Signatura:**

```dart
Widget build(BuildContext context)
```

**Identita:** `SYMBOL-509d30bf054af6b7` · **Umístění:** `mobile/lib/presentation/widgets/isf_nesouhlas_dialog.dart:214–215`

**Účel:** Ponechá obsah obalené karty beze změny.

**Vstupy:** BuildContext není použit; čte widget.child.

**Výsledek:** Přesně předaný child widget.

**Postup:** Jednovýrazový návrat widget.child; dialog se plánuje přes lifecycle, nikoli přímo v build.

**Vedlejší účinky:** Žádný vlastní zápis, výpočet nebo nové plánování.

**Chyby a meze:** Samotné překreslení tohoto build není nová kontrola registru; tu vykonávají initState a didUpdateWidget.

**Návaznosti:** Flutter při vykreslení stavové části hlídače.

