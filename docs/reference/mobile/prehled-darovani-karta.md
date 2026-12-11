# Karta nabídky darování na Přehledu: úplná reference

[Reference](../README.md) · [Jak Přehled sestavuje karty](../../technika/prehled-karty-a-obnova.md) · [Návod k darování dat](../../uzivatel/darovani-dat.md)

Vlastník: mobil / darování dat. Stránka popisuje kartu „Chcete pomoci výzkumu diabetu?“, kterou přidal commit `f08e31bac` z 13. 11. 2026, a její test. Zdroj `mobile/lib/presentation/pages/dashboard/darovani_karta.dart` má 201 řádků (SHA-256 obsahu `b7b6f220c6b1…`), test `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart` 167 řádků (`26fa659675ba…`). V APK 1.46.1+61 je karta widget uvnitř CGM karty Přehledu, hned za žlutým [pruhem platnosti přihlášení](prihlaseni-pruh.md); tam se bez CGM dat nesestaví. Od commitu `6e7f910f1` (16. 11. 2026; obsahuje ho APK 1.46.2+62, nainstalované u majitele 17. 11. 2026) stojí samostatně v pevném horním bloku Přehledu hned pod CGM kartou a sestaví se vždy, když Přehled místo prázdného stavu ukazuje seznam karet. Ukáže se nejdřív 24 hodin po prvním zobrazení, jen když server darování nabízí a člověk ho nemá. Volba Teď ne ji odloží o 30 dní, druhá Teď ne nebo Už se neptat ji vypne natrvalo a Zjistit víc otevře stránku darování a počítá se jako Teď ne.

**Časová osa.** Karta je ve vydaných APK od 1.46.1+61 (sestaveno 16. 11. 2026 z revize `e0aa438f1`); soubor `darovani_karta.dart` je v této revizi shodný s HEAD. V APK 1.46.1+61 je uvnitř CGM karty. Přesun pod CGM kartu (`6e7f910f1`) obsahuje APK 1.46.2+62, které projekt sestavil 17. 11. 2026 ve 21:06 z revize `7b0b6e029` a majitel ho nainstaloval 17. 11. 2026. Starší APK 1.46.0+60 (zdroj `2aef011b2`) ani dřívější kartu nemají. Dostupnost sestavení uvádí [evidence vydání](../../zmeny/vydani.md).

Karty vznikly ručním čtením celých zdrojů v revizi `f08e31bac`. Aplikace, Flutter, test ani analyzer se při dokumentování nespouštěly (NOT_EXECUTED). Stránka má 31 karet: 18 jednotek widgetu, 11 jednotek jeho testu a 2 jednotky testu umístění z 16. 11. 2026 (oddíl na konci stránky). Statické konstanty (čtyři klíče úložiště, 24 h a 30 dní) a anonymní funkce volající server nemají vlastní identitu; popisují je karty třídy a metody `_nacti`. Výpočtu dávky, IOB ani alarmů se karta netýká.

## Modul `mobile/lib/presentation/pages/dashboard/darovani_karta.dart`

<a id="symbol-dc4d73d631f8d5e0"></a>
### `DarovaniKarta`

**ID:** `SYMBOL-dc4d73d631f8d5e0` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:14–57`

```dart
class DarovaniKarta
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Jednorázová nabídka darování dat pro výzkum jako karta v aplikaci na Přehledu (v APK 1.46.1+61 uvnitř CGM karty, od 6e7f910f1 a APK 1.46.2+62 samostatně pod ní) s titulkem „Chcete pomoci výzkumu diabetu?“.

**Vstupy:** Volitelné testovací švy ted (zdroj času) a nactiStav (zdroj stavu darování); v produkci DateTime.now a DonationApiClient.getStatus. Statické konstanty: klíče SharedPreferences darovani_karta_prvni_prehled, darovani_karta_odlozeno_do, darovani_karta_pocet_odlozeni a darovani_karta_nikdy, zpozdeni 24 h a odlozeni 30 dní.

**Výstup:** StatefulWidget; stav vytváří createState.

**Postup:** Pravidla z dokumentačního komentáře (ř. 14–24): karta se ukáže nejdřív 24 h po prvním zobrazení Přehledu, jen když server darování nabízí a člověk ho nemá; Zjistit víc otevře stránku darování a počítá se jako Teď ne; Teď ne odloží nabídku o 30 dní, podruhé už nikdy; Už se neptat ji vypne. Časové pravidlo je ve statické smiUkazat, načtení a volby ve stavu _DarovaniKartaState.

**Vedlejší účinky:** Třída sama žádné; zápisy do SharedPreferences a čtení stavu darování ze serveru dělá stav.

**Chyby a meze:** Karta v aplikaci, ne systémová notifikace. Konstanty nemají vlastní identitu, popisuje je tato karta. Výpočtu dávky ani alarmů se netýká.

**Volající a návaznosti:** _DashboardContent.build v dashboard_page.dart (od 6e7f910f1 const DarovaniKarta() hned za CgmCombinedCard(state: state), ř. 633 na HEAD a ve zdroji APK 1.46.2+62); v APK 1.46.1+61 CgmCombinedCard.build (hned za VyprseniPrihlaseniPruh, ř. 1087 zdroje e0aa438f1); testy darovani_karta_2026_11_13_test.dart a darovani_karta_mimo_hero_2026_11_16_test.dart.

**Čas a souběh:** Na HEAD instance vzniká v pevném horním bloku ListView Přehledu vždy, když Přehled místo prázdného stavu ukazuje seznam karet (state.hasAnyData nebo state.currentGlucose != null); nezávisí na tom, zda CGM karta ukazuje hodnotu. V APK 1.46.1+61 vzniká jen ve větvi CgmCombinedCard.build s aktuální hodnotou glykémie (state.currentGlucose != null); bez CGM dat se tam karta nesestaví. Při běžném přestavění Flutter zachová týž stav (widget je const a bez klíče). Když element zanikne, například při přepnutí Přehledu na prázdný stav nebo v APK 1.46.1+61 při přepnutí CGM karty na panel bez dat, vznikne při dalším zobrazení nový stav a načtení včetně dotazu na server proběhne znovu.

<a id="symbol-310f5f560a24b609"></a>
### `DarovaniKarta.new`

**ID:** `SYMBOL-310f5f560a24b609` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:26–26`

```dart
const DarovaniKarta({super.key, this.ted, this.nactiStav})
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Vytvoří kartu s výchozími nebo testovacími zdroji času a stavu.

**Vstupy:** key, `DateTime Function()? ted`, `Future<DonationStatus> Function()? nactiStav`.

**Výstup:** Konstantní instance DarovaniKarta.

**Postup:** Const konstruktor; jen uloží švy.

**Vedlejší účinky:** Žádné; v konstruktoru se nic nečte.

**Chyby a meze:** Bez validace; null švy znamenají produkční zdroje.

**Volající a návaznosti:** _DashboardContent.build od 6e7f910f1, v APK 1.46.1+61 CgmCombinedCard.build (v obou bez parametrů); test pust (s UniqueKey, ted a nactiStav).

**Čas a souběh:** Synchronní.

<a id="symbol-e46217140d1f92bf"></a>
### `DarovaniKarta.smiUkazat`

**ID:** `SYMBOL-e46217140d1f92bf` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:42–53`

```dart
static bool smiUkazat({required DateTime ted, DateTime? prvni, DateTime? odlozenoDo, bool nikdy = false})
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Čisté časové pravidlo bez serveru: smí se karta podle času a dřívějších voleb ukázat?

**Vstupy:** ted (současný čas), prvni (čas prvního zobrazení Přehledu), odlozenoDo (konec odložení), nikdy (volba Už se neptat nebo druhé Teď ne).

**Výstup:** bool: true = časově smí; o skutečném zobrazení rozhoduje ještě stav darování ze serveru.

**Postup:** nikdy nebo prvni == null ⇒ false; ted − prvni < 24 h ⇒ false; odlozenoDo zadané a ted je před ním ⇒ false; jinak true. Přesně 24 h po prvním Přehledu už vrátí true a v okamžiku odlozenoDo také (isBefore je ostré).

**Vedlejší účinky:** Žádné; čistá funkce.

**Chyby a meze:** Hodiny sám nečte, čas dostane od volajícího. Časové pásmo ani posun hodin telefonu neřeší.

**Volající a návaznosti:** _DarovaniKartaState._nacti; testová skupina smiUkazat (čistá logika).

**Čas a souběh:** Synchronní, bez stavu.

<a id="symbol-9ee75e1414f5ac84"></a>
### `DarovaniKarta.createState`

**ID:** `SYMBOL-9ee75e1414f5ac84` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:55–56`

```dart
@override
State<DarovaniKarta> createState()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Přidělí kartě vlastní stav.

**Vstupy:** Žádné.

**Výstup:** Nová instance _DarovaniKartaState.

**Postup:** Vrátí _DarovaniKartaState(); načítání začne až v initState.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez chybové větve.

**Volající a návaznosti:** Rámec Flutteru při vložení widgetu do stromu.

**Čas a souběh:** Synchronní.

<a id="symbol-2c0bb40f22c791f8"></a>
### `_DarovaniKartaState`

**ID:** `SYMBOL-2c0bb40f22c791f8` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:59–201`

```dart
class _DarovaniKartaState
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Stav karty: rozhoduje, zda je karta vidět, a ukládá volby člověka.

**Vstupy:** Widget (švy ted a nactiStav), SharedPreferences a v produkci DonationApiClient z getIt.

**Výstup:** Jediné pole _ukazat (výchozí false); build podle něj vrací kartu nebo prázdné místo.

**Postup:** initState spustí _nacti; tlačítka volají _nikdy, _tedNe a _zjistitVic. Načítá se jen jednou při vzniku stavu; signál ObnovaPrehledu ani DashboardBloc kartu znovu nenačítají.

**Vedlejší účinky:** Zápisy čtyř klíčů SharedPreferences; čtení stavu darování ze serveru; navigace na /donation.

**Chyby a meze:** Chyby čtení a zápisu se pohltí; při chybě načtení karta zůstane skrytá. Výpočtu dávky ani alarmů se netýká.

**Volající a návaznosti:** DarovaniKarta.createState.

**Čas a souběh:** Asynchronní načtení po vzniku; zápis do stavu chrání mounted. Nemá timer ani zámek souběžných akcí.

<a id="symbol-a27aaa488fd61e0f"></a>
### `_DarovaniKartaState._ted`

**ID:** `SYMBOL-a27aaa488fd61e0f` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:62–62`

```dart
DateTime _ted()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Vrátí současný čas z testovacího švu nebo z hodin telefonu.

**Vstupy:** widget.ted.

**Výstup:** DateTime.

**Postup:** (widget.ted ?? DateTime.now)().

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Bez chybové větve.

**Volající a návaznosti:** _nacti a _tedNe.

**Čas a souběh:** Synchronní.

<a id="symbol-d3caa1f5b1453bc1"></a>
### `_DarovaniKartaState.initState`

**ID:** `SYMBOL-d3caa1f5b1453bc1` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:64–68`

```dart
@override
void initState()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Při vzniku stavu spustí načtení.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** super.initState(); unawaited(_nacti()).

**Vedlejší účinky:** Spustí asynchronní čtení SharedPreferences a případně serveru.

**Chyby a meze:** Chyby řeší _nacti.

**Volající a návaznosti:** Rámec Flutteru.

**Čas a souběh:** Výsledek nečeká; build mezitím vrací prázdné místo.

<a id="symbol-c1dba62e3b85f8f7"></a>
### `_DarovaniKartaState._nacti`

**ID:** `SYMBOL-c1dba62e3b85f8f7` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:70–100`

```dart
Future<void> _nacti()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Rozhodne, zda kartu ukázat, a při úplně prvním Přehledu si jen zapamatuje čas.

**Vstupy:** SharedPreferences (darovani_karta_prvni_prehled, darovani_karta_odlozeno_do, darovani_karta_nikdy), _ted() a stav darování.

**Výstup:** `Future<void>`; výsledek se projeví změnou _ukazat.

**Postup:** Chybí-li uložený čas prvního Přehledu, uloží současný čas v milisekundách a karta se neukáže. Jinak sestaví smiUkazat z uložených hodnot (nikdy výchozí false). Jen když časové pravidlo pustí, načte stav darování (widget.nactiStav, jinak anonymní funkce volající `getIt<DonationApiClient>().getStatus()`) a ukáže kartu při available && !maDarovani; maDarovani je enabled, existující identita dárce nebo udělený souhlas. Nakonec při mounted a změně zavolá setState.

**Vedlejší účinky:** Zápis prvního času do SharedPreferences; síťové čtení stavu darování jen po splnění časového pravidla.

**Chyby a meze:** Jakákoli výjimka (úložiště, server) ⇒ karta se neukáže. Čas prvního Přehledu se ukládá při prvním vzniku stavu v instalaci, která kartu obsahuje; po aktualizaci ze starší verze se 24 h počítá od prvního Přehledu v nové verzi. Stav vzniká jen tehdy, když CGM karta má aktuální hodnotu (state.currentGlucose != null); bez CGM dat se čas prvního Přehledu neuloží a karta se neukáže.

**Volající a návaznosti:** initState.

**Čas a souběh:** Asynchronní; souběžné běhy se nezamykají, setState chrání mounted.

<a id="symbol-02230ccf05aa5550"></a>
### `_DarovaniKartaState._nacti.@setState:1`

**ID:** `SYMBOL-02230ccf05aa5550` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:99–99`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Přepne viditelnost karty po načtení.

**Vstupy:** Lokální ukazat.

**Výstup:** void.

**Postup:** _ukazat = ukazat; volá se jen při mounted a změně hodnoty.

**Vedlejší účinky:** Překreslení karty.

**Chyby a meze:** Bez chybové větve.

**Volající a návaznosti:** _nacti.

**Čas a souběh:** Synchronní uvnitř setState.

<a id="symbol-8a6f1d2f198f1a99"></a>
### `_DarovaniKartaState._tedNe`

**ID:** `SYMBOL-8a6f1d2f198f1a99` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:102–119`

```dart
Future<void> _tedNe()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Volba Teď ne: skryje kartu a odloží ji o 30 dní, podruhé ji vypne.

**Vstupy:** SharedPreferences (darovani_karta_pocet_odlozeni), _ted().

**Výstup:** `Future<void>`.

**Postup:** setState skryje kartu. Počet odložení se zvýší o 1 a uloží. Při počtu 2 a více uloží darovani_karta_nikdy = true, jinak uloží darovani_karta_odlozeno_do = teď + 30 dní v milisekundách.

**Vedlejší účinky:** Zápisy do SharedPreferences.

**Chyby a meze:** Výjimku pohltí; podle komentáře se pak karta příště ukáže znovu.

**Volající a návaznosti:** build.@onPressed:2 a _zjistitVic.

**Čas a souběh:** Asynchronní; bez zámku proti dvojímu klepnutí.

<a id="symbol-267c3e0a70d85a8a"></a>
### `_DarovaniKartaState._tedNe.@setState:1`

**ID:** `SYMBOL-267c3e0a70d85a8a` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:103–103`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Okamžitě skryje kartu.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** _ukazat = false.

**Vedlejší účinky:** Překreslení.

**Chyby a meze:** Bez chybové větve.

**Volající a návaznosti:** _tedNe.

**Čas a souběh:** Synchronní.

<a id="symbol-1f37e4b4fb53af72"></a>
### `_DarovaniKartaState._nikdy`

**ID:** `SYMBOL-1f37e4b4fb53af72` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:121–127`

```dart
Future<void> _nikdy()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Volba Už se neptat: skryje kartu natrvalo.

**Vstupy:** SharedPreferences.

**Výstup:** `Future<void>`.

**Postup:** setState skryje kartu, potom uloží darovani_karta_nikdy = true.

**Vedlejší účinky:** Zápis do SharedPreferences.

**Chyby a meze:** Výjimku pohltí prázdným catch; pokud zápis selže, nabídka se může při příštím vzniku stavu znovu ukázat.

**Volající a návaznosti:** build.@onPressed:1.

**Čas a souběh:** Asynchronní.

<a id="symbol-9d0b8169e55c6856"></a>
### `_DarovaniKartaState._nikdy.@setState:1`

**ID:** `SYMBOL-9d0b8169e55c6856` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:122–122`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Okamžitě skryje kartu.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** _ukazat = false.

**Vedlejší účinky:** Překreslení.

**Chyby a meze:** Bez chybové větve.

**Volající a návaznosti:** _nikdy.

**Čas a souběh:** Synchronní.

<a id="symbol-3fe9c2ddc6babaa1"></a>
### `_DarovaniKartaState._zjistitVic`

**ID:** `SYMBOL-3fe9c2ddc6babaa1` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:129–133`

```dart
Future<void> _zjistitVic(BuildContext context)
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Volba Zjistit víc: započítá se jako Teď ne a otevře stránku darování.

**Vstupy:** BuildContext.

**Výstup:** `Future<void>`.

**Postup:** await _tedNe(); když context už není připojený, skončí; jinak unawaited(context.push('/donation')).

**Vedlejší účinky:** Zápisy jako _tedNe a navigace na /donation.

**Chyby a meze:** Bez vlastní chybové větve; výsledek navigace nečeká.

**Volající a návaznosti:** build.@onPressed:3.

**Čas a souběh:** Asynchronní.

<a id="symbol-5a65001bbfeb4e61"></a>
### `_DarovaniKartaState.build`

**ID:** `SYMBOL-5a65001bbfeb4e61` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:135–200`

```dart
@override
Widget build(BuildContext context)
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Vykreslí kartu, nebo nic.

**Vstupy:** BuildContext, _ukazat, AppLocalizations a barvy context.gb.

**Výstup:** Widget.

**Postup:** !_ukazat ⇒ SizedBox.shrink(). Jinak Padding (nahoře 8) s Containerem s klíčem darovani-karta (pozadí infoBg, okraj infoLine, zaoblení DT.rChip): řádek s ikonou volunteer_activism_outlined a titulkem darovaniKartaTitulek, text darovaniKartaText a vpravo zarovnaný Wrap se třemi TextButton v pořadí Už se neptat (darovani-karta-nikdy), Teď ne (darovani-karta-ted-ne) a Zjistit víc (darovani-karta-zjistit).

**Vedlejší účinky:** Žádné kromě obsluhy tlačítek.

**Chyby a meze:** Předpokládá dostupné AppLocalizations (operátor !).

**Volající a návaznosti:** Rámec Flutteru.

**Čas a souběh:** Synchronní.

<a id="symbol-bf22a7d6b03c77a7"></a>
### `_DarovaniKartaState.build.@onPressed:1`

**ID:** `SYMBOL-bf22a7d6b03c77a7` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:181–181`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Obsluha tlačítka Už se neptat.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** unawaited(_nikdy()).

**Vedlejší účinky:** Jako _nikdy.

**Chyby a meze:** Výsledek nečeká.

**Volající a návaznosti:** TextButton s klíčem darovani-karta-nikdy v build.

**Čas a souběh:** Synchronní spuštění asynchronní práce.

<a id="symbol-189e1fa4c1d32669"></a>
### `_DarovaniKartaState.build.@onPressed:2`

**ID:** `SYMBOL-189e1fa4c1d32669` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:186–186`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Obsluha tlačítka Teď ne.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** unawaited(_tedNe()).

**Vedlejší účinky:** Jako _tedNe.

**Chyby a meze:** Výsledek nečeká.

**Volající a návaznosti:** TextButton s klíčem darovani-karta-ted-ne v build.

**Čas a souběh:** Synchronní spuštění asynchronní práce.

<a id="symbol-610b4035d2371d2a"></a>
### `_DarovaniKartaState.build.@onPressed:3`

**ID:** `SYMBOL-610b4035d2371d2a` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/dashboard/darovani_karta.dart:191–191`

```dart
()
```

**Platnost:** Od vydaného APK 1.46.1+61 (zdroj `e0aa438f1`), tam uvnitř CGM karty Přehledu; pod CGM kartou od `6e7f910f1` (16. 11. 2026), tedy v APK 1.46.2+62 (zdroj `7b0b6e029`) nainstalovaném u majitele 17. 11. 2026. Soubor je od `f08e31bac` beze změny; APK 1.46.0+60 kartu nemá.

**Účel:** Obsluha tlačítka Zjistit víc.

**Vstupy:** Žádné.

**Výstup:** void.

**Postup:** unawaited(_zjistitVic(context)).

**Vedlejší účinky:** Jako _zjistitVic.

**Chyby a meze:** Výsledek nečeká.

**Volající a návaznosti:** TextButton s klíčem darovani-karta-zjistit v build.

**Čas a souběh:** Synchronní spuštění asynchronní práce.

## Test `darovani_karta_2026_11_13_test.dart`

Soubor `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart` přidal týž commit. Má 11 jednotek: funkci `main`, jednu skupinu se třemi testy čisté logiky a šest widgetových testů. Stav darování dodává testovací šev, úložiště je napodobené a server ani telefon se nepoužívají. Testy jsou jen přečtené, ne spuštěné.

<a id="symbol-592e449f60322940"></a>
### `main`

**ID:** `SYMBOL-592e449f60322940` · **Druh:** function · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:13–167`

```dart
void main()
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Účel:** Vstup testu karty nabídky darování: skupina čisté logiky a šest widgetových testů.

**Vstupy:** Žádné parametry.

**Výstup:** void; registrace testů.

**Postup:** Lokální den0 = 13. 11. 2026 8:00; stav() vytvoří DonationStatus (available výchozí true, enabled výchozí false); pust() postaví GoRouter s cestou / (Scaffold s DarovaniKarta s UniqueKey, švem ted a nactiStav) a /donation (text DAROVANI), MaterialApp.router s locale cs a dvakrát pump; karta = vyhledání podle klíče darovani-karta. Lokální funkce nemají vlastní identitu.

**Vedlejší účinky:** Žádné kromě registrací.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-411e7d6bfa5bc57e"></a>
### `main.@group:1`

**ID:** `SYMBOL-411e7d6bfa5bc57e` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:61–92`

```dart
()
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „smiUkazat (čistá logika)“

**Účel:** Skupina testů čistého časového pravidla smiUkazat.

**Vstupy:** Žádné.

**Výstup:** Registrace tří testů.

**Postup:** Volá test třikrát.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.

**Čas a souběh:** Synchronní.

<a id="symbol-faa059b927a1bf72"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-faa059b927a1bf72` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:62–64`

```dart
()
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „bez prvního Přehledu nic“

**Účel:** Test: bez prvního Přehledu nic.

**Vstupy:** Žádné.

**Výstup:** Výsledek expect.

**Postup:** smiUkazat(ted: den0) bez prvni ⇒ false.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-a606559091ef8767"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-a606559091ef8767` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:65–76`

```dart
()
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „před 24 h nic, po 24 h ano“

**Účel:** Test: před 24 h nic, po 24 h ano.

**Vstupy:** Žádné.

**Výstup:** Výsledek expect.

**Postup:** prvni = den0: 23 h ⇒ false, 24 h ⇒ true.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-e2074f9a1764014d"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-e2074f9a1764014d` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:77–91`

```dart
()
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „odloženo a nikdy“

**Účel:** Test: odloženo a nikdy.

**Vstupy:** Žádné.

**Výstup:** Výsledek expect.

**Postup:** den0 + 2 dny: odlozenoDo o den později ⇒ false; nikdy: true ⇒ false.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main.@group:1.

**Čas a souběh:** Synchronní.

<a id="symbol-d6aa268cfcc977b8"></a>
### `main.@testWidgets:1`

**ID:** `SYMBOL-d6aa268cfcc977b8` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:94–101`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „první Přehled jen zapamatuje čas, karta se neukáže“

**Účel:** Widgetový test: první Přehled jen zapamatuje čas, karta se neukáže.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Prázdné SharedPreferences, pust v den0: karta nenalezena a darovani_karta_prvni_prehled = den0 v ms.

**Vedlejší účinky:** Zápis do napodobených SharedPreferences.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-c4a13d0524a80148"></a>
### `main.@testWidgets:2`

**ID:** `SYMBOL-c4a13d0524a80148` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:103–110`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „po 24 h a server darování nabízí ⇒ karta“

**Účel:** Widgetový test: po 24 h a server darování nabízí ⇒ karta.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Uložený první Přehled den0, čas den0 + 25 h, stav available: karta i český titulek „Chcete pomoci výzkumu diabetu?“ jsou nalezeny.

**Vedlejší účinky:** Čtení napodobených SharedPreferences.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-770eb6169464da5c"></a>
### `main.@testWidgets:3`

**ID:** `SYMBOL-770eb6169464da5c` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:112–120`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „server darování nenabízí nebo už daruje ⇒ nic“

**Účel:** Widgetový test: server darování nenabízí nebo už daruje ⇒ nic.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Den0 + 3 dny: stav available false ⇒ karta nenalezena; stav enabled true ⇒ karta nenalezena.

**Vedlejší účinky:** Čtení napodobených SharedPreferences.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-8161aa0157d6f7c7"></a>
### `main.@testWidgets:4`

**ID:** `SYMBOL-8161aa0157d6f7c7` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:122–143`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „Teď ne: za 30 dní, podruhé nikdy“

**Účel:** Widgetový test: Teď ne: za 30 dní, podruhé nikdy.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Den0 + 2 dny, klepnutí na Teď ne ⇒ karta zmizí a darovani_karta_odlozeno_do = čas + 30 dní; o 29 dní později nic, o 31 dní později karta znovu; druhé Teď ne ⇒ darovani_karta_nikdy = true.

**Vedlejší účinky:** Zápisy do napodobených SharedPreferences.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-9eeedb33c337934b"></a>
### `main.@testWidgets:5`

**ID:** `SYMBOL-9eeedb33c337934b` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:145–154`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „Už se neptat ⇒ nikdy“

**Účel:** Widgetový test: Už se neptat ⇒ nikdy.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Den0 + 2 dny, klepnutí na Už se neptat ⇒ karta zmizí a darovani_karta_nikdy = true.

**Vedlejší účinky:** Zápis do napodobených SharedPreferences.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

<a id="symbol-45c3b78463fd1769"></a>
### `main.@testWidgets:6`

**ID:** `SYMBOL-45c3b78463fd1769` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_2026_11_13_test.dart:156–166`

```dart
(tester)
```

**Platnost:** Testový kód repozitáře od `f08e31bac` (13. 11. 2026); testy nejsou součástí APK. Kartu, kterou test hlídá, mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`); APK 1.46.0+60 ji nemá.

**Jméno testu:** „Zjistit víc otevře darování a počítá se jako Teď ne“

**Účel:** Widgetový test: Zjistit víc otevře darování a počítá se jako Teď ne.

**Vstupy:** WidgetTester.

**Výstup:** Výsledek expect.

**Postup:** Den0 + 2 dny, klepnutí na Zjistit víc a pumpAndSettle ⇒ zobrazen text DAROVANI cesty /donation a darovani_karta_pocet_odlozeni = 1.

**Vedlejší účinky:** Zápis do napodobených SharedPreferences a navigace testovacího routeru.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED). Server, skutečné úložiště ani telefon test nepoužívá; stav darování dodává šev nactiStav.

**Volající a návaznosti:** main.

**Čas a souběh:** Asynchronní test s pump.

## Test `darovani_karta_mimo_hero_2026_11_16_test.dart`

Soubor `mobile/test/dashboard/darovani_karta_mimo_hero_2026_11_16_test.dart` (24 řádků, SHA-256 obsahu `64082b7c40c7…`) přidal commit `6e7f910f1` (16. 11. 2026) spolu s přesunem karty pod CGM kartu. Má 2 jednotky: funkci `main` a jeden test. Test čte zdrojový text `dashboard_page.dart` jako soubor; widget nestaví a server ani telefon nepoužívá. Test je jen přečtený, ne spuštěný.

<a id="symbol-93cd52a15c109f92"></a>
### `main`

**ID:** `SYMBOL-93cd52a15c109f92` · **Druh:** function · **Zdroj:** `mobile/test/dashboard/darovani_karta_mimo_hero_2026_11_16_test.dart:8–24`

```dart
void main()
```

**Platnost:** Testový kód repozitáře od `6e7f910f1` (16. 11. 2026); testy nejsou součástí APK. Hlídané umístění má APK 1.46.2+62 (zdroj `7b0b6e029`, nainstalované u majitele 17. 11. 2026); APK 1.46.1+61 (zdroj `e0aa438f1`) má kartu ještě uvnitř CGM karty, tedy stav, který test odmítá.

**Účel:** Registruje jediný test umístění karty nabídky darování na Přehledu.

**Vstupy:** Žádné parametry.

**Výstup:** void; registrace testu.

**Postup:** Zavolá test(...) s názvem „DarovaniKarta není uvnitř CgmCombinedCard_2026_11_16“.

**Vedlejší účinky:** Žádné kromě registrace.

**Chyby a meze:** Testová definice je zdrojový kontrakt, ne vykonaný případ. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** Testovací běh Flutteru.

**Čas a souběh:** Synchronní registrace.

<a id="symbol-71fb5a07af4e6742"></a>
### `main.@test:1`

**ID:** `SYMBOL-71fb5a07af4e6742` · **Druh:** callback · **Zdroj:** `mobile/test/dashboard/darovani_karta_mimo_hero_2026_11_16_test.dart:9–23`

```dart
()
```

**Platnost:** Testový kód repozitáře od `6e7f910f1` (16. 11. 2026); testy nejsou součástí APK. Hlídané umístění má APK 1.46.2+62 (zdroj `7b0b6e029`, nainstalované u majitele 17. 11. 2026); APK 1.46.1+61 (zdroj `e0aa438f1`) má kartu ještě uvnitř CGM karty, tedy stav, který test odmítá.

**Jméno testu:** „DarovaniKarta není uvnitř CgmCombinedCard_2026_11_16“

**Účel:** Hlídá, že karta nabídky darování není uvnitř CgmCombinedCard, ale v seznamu Přehledu hned za kartou glykémie.

**Vstupy:** Soubor lib/presentation/pages/dashboard/dashboard_page.dart čtený relativně k pracovnímu adresáři testu.

**Výstup:** Výsledek expect.

**Postup:** Načte celý zdrojový text. Najde začátek `class CgmCombinedCard` (pozice musí být větší než 0) a další výskyt nového řádku následovaného slovem `class ` za ním; ve vymezeném úseku nesmí být text `DarovaniKarta(`. Pak najde první výskyt `CgmCombinedCard(state: state),` a první výskyt `const DarovaniKarta(),`: první pozice musí být větší než 0, druhá za ní a jejich rozdíl menší než 600 znaků.

**Vedlejší účinky:** Čte soubor z disku; nic nezapisuje.

**Chyby a meze:** Test je textový: hledá řetězce ve zdroji, nic nekompiluje ani nestaví widget a nerozliší komentář od kódu. Nehlídá výšku CGM karty ani přetečení. Když soubor chybí, čtení vyhodí výjimku a test selže. V tomto dokumentačním běhu nevykonáno (NOT_EXECUTED).

**Volající a návaznosti:** main; zdroj [`_DashboardContent.build`](prehled-stranka.md#symbol-245e9ef6c6ae40ec) a [`CgmCombinedCard`](prehled-cgm-a-graf.md#symbol-227185b0fded7d32).

**Čas a souběh:** Synchronní test.
