# Průvodce darováním: úplná reference

[Uživatelský průchod](../../uzivatel/darovani-pruvodce.md) · [Technický tok](../../technika/darovani-pruvodce-kontakt-cyklus.md) · [Přehled darování](../../uzivatel/darovani-dat.md)

Každá definice a anonymní role má vlastní kartu s osmi významovými poli. Pole tříd jsou doplňkové kontrakty; nejsou dalšími funkcemi. Rozsahy a prototypy odpovídají nyní přečtenému zdroji. Jde o statické ověření bez vlastního telefonního nebo síťového průchodu.

## SYMBOL-ce40fa5d3de7063b

`DarovaniPruvodcePage`

```dart
class DarovaniPruvodcePage extends StatefulWidget
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 26–44; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Provádí člověka sedmi kroky zapnutí darování a uchování odvolacího kódu.

**Vstupy:** Volitelný klient API, repozitář souhlasů, úložiště a funkce sdílení.

**Výstup:** StatefulWidget DarovaniPruvodcePage; po odchodu lze vrátit bool.

**Postup:** Uchová závislosti a konstantu sedmi kroků, vytvoří vlastní State.

**Vedlejší účinky:** Konstrukce sama nevolá server ani platformní úložiště.

**Chyby a meze:** Dostupnost a chyby řeší až State; existence obrazovky nedokládá zapnutí serveru.

**Volající a návaznosti:** Router donation-pruvodce; stavová stránka přes /donation/pruvodce; statické widgetové testy.

**Čas a souběh:** Životnost widgetu a State se liší; výsledky požadavků nesou místní kontroly mounted.

## SYMBOL-9659ee922b5c392b

`DarovaniPruvodcePage.new`

```dart
const DarovaniPruvodcePage({
    super.key,
    this.api,
    this.souhlasy,
    this.uloziste,
    this.sdilejText,
  })
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 27–33; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme volitelné závislosti průvodce.

**Vstupy:** key, api, souhlasy, uloziste a sdilejText; všechny kromě key mají implicitně null.

**Výstup:** Konstantně konstruovatelná instance; samotná const deklarace nečiní každé volání konstantním.

**Postup:** Předá key nadřazené třídě a přiřadí finální vstupní pole.

**Vedlejší účinky:** Neprovádí načtení ani zabezpečený zápis.

**Chyby a meze:** Null závislost znamená pozdější výchozí implementaci, nikoli nedostupnost funkce.

**Volající a návaznosti:** GoRoute builder a testovací sestavení DarovaniPruvodcePage.

**Čas a souběh:** Závislosti se ve State řeší lazily; konstruktor neváže jejich operace na generaci účtu.

## SYMBOL-3ceac738bdcc3c70

`DarovaniPruvodcePage.createState`

```dart
State<DarovaniPruvodcePage> createState()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 43–43; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vytvoří soukromý stav průvodce.

**Vstupy:** Instance widgetu spravovaná Flutterem; bez argumentů metody.

**Výstup:** `State<DarovaniPruvodcePage>` jako nová _DarovaniPruvodcePageState.

**Postup:** Vrátí novou instanci State a přenechá inicializaci životnímu cyklu.

**Vedlejší účinky:** Samotné tělo neprovádí HTTP ani ukládání kódu.

**Chyby a meze:** Neobsahuje místní obsluhu konstrukčních chyb.

**Volající a návaznosti:** Flutter při vložení StatefulWidget do stromu.

**Čas a souběh:** Každý nově vytvořený State má vlastní výběr, checkboxy a příznaky načítání.

## SYMBOL-9ff5f23df2a188dd

`_DarovaniPruvodcePageState`

```dart
class _DarovaniPruvodcePageState extends State<DarovaniPruvodcePage>
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 46–803; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Drží výběr, texty, sedm kroků a výsledky oddělených darovacích operací.

**Vstupy:** Widgetové závislosti, serverový stav a uživatelské události.

**Výstup:** Obrazovka v načítání, nedostupnosti nebo jednom ze sedmi kroků.

**Postup:** Načte stav a texty, kontroluje jednotlivé brány, udělí souhlasy, zapne darování a pracuje s kódem.

**Vedlejší účinky:** HTTP, zabezpečené uložení, navigace a zobrazení zpráv vznikají až v konkrétních metodách.

**Chyby a meze:** Po částečném úspěchu není společný rollback; jednotlivé chybové příznaky mají odlišné obrazovky.

**Volající a návaznosti:** DarovaniPruvodcePage.createState; Flutter a callbacky vlastních podřízených widgetů.

**Čas a souběh:** mounted brání pozdnímu setState, neruší celý sled HTTP a místních účinků ani nezachycuje účet.

## SYMBOL-09760830aa7bcd45

`_DarovaniPruvodcePageState._textCyklu`

```dart
ConsentTextEntry? get _textCyklu
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 98–99; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vyhledá aktuálně načtený text samostatného souhlasu cyklu.

**Vstupy:** Mapa _texty.byPurpose a klíč data_donation_cycle.

**Výstup:** ConsentTextEntry?; při nepřítomnosti null.

**Postup:** Vrátí přímý index do mapy, bez dalšího načítání nebo kontroly verze.

**Vedlejší účinky:** Čisté místní čtení.

**Chyby a meze:** Null je podporovaný stav; getter neověřuje neprázdný hash ani udělený souhlas.

**Volající a návaznosti:** _katalog, _zmenKategorii a _zapnout.

**Čas a souběh:** Hodnota se může změnit dokončením načítání textů; nejde o neměnný snapshot celé operace.

## SYMBOL-6ddd0bf8ff51fc1c

`_DarovaniPruvodcePageState._katalog`

```dart
List<DonationCategory> _katalog(DonationStatus s)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 102–105; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví katalog zobrazený při výběru kategorií.

**Vstupy:** DonationStatus s a místní _textCyklu.

**Výstup:** `List<DonationCategory>` v původním pořadí bez nepodporovaného cyklu.

**Postup:** Projde s.catalog; cycle zahrne pouze při nenulovém textu vlastního souhlasu, ostatní položky vždy.

**Vedlejší účinky:** Vytvoří místní seznam; serverový katalog nemění.

**Chyby a meze:** Chybějící text skryje cycle, zatímco jiné položky mohou zůstat; verze zde není podmínkou.

**Volající a návaznosti:** _krokKategorie předává výsledek KategoriePrepinace.

**Čas a souběh:** Pozdější načtení textů vyvolá rebuild a může cycle zpřístupnit bez nové žádosti o status.

## SYMBOL-f2156b4ecd64424a

`_DarovaniPruvodcePageState._zmenKategorii`

```dart
Future<void> _zmenKategorii(String k, bool v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 107–125; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Změní kategorii, u zapnutí cyklu vyžádá samostatné místní potvrzení.

**Vstupy:** Klíč k, bool v, aktuální mapa a případný text cyklu.

**Výstup:** `Future<void>`; úspěch upraví výběr, zrušení cyklu jej nezapne.

**Postup:** Pro cycle=true otevře SouhlasCyklusPage, přijme jen true a mounted; jinak přímo přepíše mapu a při cycle=false zruší potvrzení.

**Vedlejší účinky:** Navigace a synchronní změny State; neuděluje ještě serverový souhlas.

**Chyby a meze:** false, null nebo zaniklý State po návratu nezapnou cycle; případná navigační výjimka zde není zachycena.

**Volající a návaznosti:** Callback _krokKategorie.onZmena.

**Čas a souběh:** Čeká na návrat podstránky; tento krok není atomický se závěrečným grant ani enable.

## SYMBOL-206f8dba8ff0b52d

`_DarovaniPruvodcePageState._zmenKategorii.@builder:1`

```dart
(_)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 111–111; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Postaví podstránku se zněním samostatného cyklického souhlasu.

**Vstupy:** BuildContext callbacku je záměrně nepoužitý; čte _textCyklu rodiče.

**Výstup:** SouhlasCyklusPage s nullable textem.

**Postup:** Předá právě dostupný text do konstruktoru.

**Vedlejší účinky:** Samotný builder nespravuje grant ani stav výběru.

**Chyby a meze:** Při null umí výsledná stránka zobrazit chybějící text a zakázat potvrzení.

**Volající a návaznosti:** MaterialPageRoute v _zmenKategorii.

**Čas a souběh:** Builder může být volán při sestavení trasy; text není načten ani verzově uzamčen tímto callbackem.

## SYMBOL-bbf657531d0f5410

`_DarovaniPruvodcePageState._zmenKategorii.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 115–118; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží kladné místní potvrzení cyklu po návratu stránky.

**Vstupy:** Zachycený klíč k a dosavadní _vyber; volající již ověřil mounted a ano==true.

**Výstup:** void; _cyklusSouhlas=true a _vyber[k]=true.

**Postup:** V jedné synchronní změně nastaví příznak a novou kopii mapy.

**Vedlejší účinky:** Vyvolá rebuild State.

**Chyby a meze:** Callback neprovádí vlastní validaci serverové verze ani grant.

**Volající a návaznosti:** První setState v _zmenKategorii.

**Čas a souběh:** Tělo samo nečeká; potvrzení platí pro tento State, neprokazuje zapsaný souhlas na serveru.

## SYMBOL-6e66d0d2c127ce8e

`_DarovaniPruvodcePageState._zmenKategorii.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 121–124; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Provede přímou změnu kategorie a zruší potvrzení při vypnutí cyklu.

**Vstupy:** k, v a dosavadní mapa.

**Výstup:** void; nová mapa s hodnotou k a případně _cyklusSouhlas=false.

**Postup:** Při shodě klíče cycle nejprve resetuje potvrzení, poté rozbalí mapu a přepíše položku.

**Vedlejší účinky:** Rebuild rodičovské obrazovky.

**Chyby a meze:** Nerozlišuje známé a neznámé klíče; běžný katalog je dodává z modelu.

**Volající a návaznosti:** Druhý setState v _zmenKategorii pro větev mimo cycle=true.

**Čas a souběh:** Synchronní místní změna; serverové nastavení zůstává do závěrečné operace samostatné.

## SYMBOL-e4131773542f25e9

`_DarovaniPruvodcePageState._ukazKontakt`

```dart
bool get _ukazKontakt
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 127–127; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Rozliší, zda serverové settings znají volbu kontaktu.

**Vstupy:** _status?.settings.contactOptIn typu bool?.

**Výstup:** bool; true při true i false, pouze null znamená false.

**Postup:** Porovná nullable hodnotu s null.

**Vedlejší účinky:** Žádné I/O ani změna příznaku kontaktu.

**Chyby a meze:** Nulový status i starší chybějící pole vedou ke skrytí; není to hodnota samotného opt-in.

**Volající a návaznosti:** _emailOk, _krokKategorie a volitelný PUT v _zapnout.

**Čas a souběh:** Odvozuje se z posledního místního statusu; není aktivním dotazem na schopnosti serveru.

## SYMBOL-fd369b55d87c9954

`_DarovaniPruvodcePageState._ukazDomacnost`

```dart
bool get _ukazDomacnost
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 128–128; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Rozliší podporu volby domácnosti.

**Vstupy:** _status?.settings.shareHousehold typu bool?.

**Výstup:** bool; nenulová false stále znamená podporu ovládání.

**Postup:** Vyhodnotí nerovnost s null.

**Vedlejší účinky:** Pouze místní čtení.

**Chyby a meze:** Null nerozlišuje starý server a neplatně parsovanou hodnotu; ovládání se skryje.

**Volající a návaznosti:** _krokKategorie a nastavení shareHousehold v _zapnout.

**Čas a souběh:** Poslední načtený status není průběžná synchronizace schopností serveru.

## SYMBOL-d2ed40d61373adb0

`_DarovaniPruvodcePageState._emailOk`

```dart
bool get _emailOk
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 129–130; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Určí e-mailovou bránu pokračování z výběru kategorií.

**Vstupy:** _kontakt, podpora _ukazKontakt a _email.

**Výstup:** bool z KontaktVolby.emailOk.

**Postup:** Pošle kontakt&&podpora; při skrytém nebo vypnutém kontaktu projde, jinak syntakticky ověří adresu.

**Vedlejší účinky:** Bez síťového ověřování adresy.

**Chyby a meze:** Místní regex nemá serverový limit 254 znaků; true nedokládá úspěch následného PUT.

**Volající a návaznosti:** _tlacitka pro krok výběru kategorií.

**Čas a souběh:** Čistý okamžitý výpočet nad současným textem; výsledek není ověření doručení zprávy.

## SYMBOL-f0a302b254049882

`_DarovaniPruvodcePageState.initState`

```dart
void initState()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 133–136; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zahájí načtení po vytvoření State.

**Vstupy:** Životní cyklus Flutteru; bez argumentů.

**Výstup:** void; úvodní načtení pokračuje samostatnou Future.

**Postup:** Zavolá super.initState a spustí _nactiStav bez čekání na dokončení Future.

**Vedlejší účinky:** Nepřímo začne GET stavu a následné načtení textů.

**Chyby a meze:** Výjimky samotného načtení obsluhuje _nactiStav, ne initState.

**Volající a návaznosti:** Flutter jednou pro konkrétní State.

**Čas a souběh:** Metoda neblokuje první render; stav začíná v načítání.

## SYMBOL-0b1ce275c7b174f8

`_DarovaniPruvodcePageState._nactiStav`

```dart
Future<void> _nactiStav()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 138–178; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Načte dostupnost, katalog a dříve uložené volby.

**Vstupy:** Sdílený klient API, předchozí State a _texty.isAvailable.

**Výstup:** `Future<void>`; stav nebo strojový chybový kód.

**Postup:** Resetuje chybu, GET status; po mounted obnoví výběr, vynutí cycle=false, zvolí platný uložený interval nebo 1, obnoví kontakt a domácnost; případně spustí texty.

**Vedlejší účinky:** HTTP a změny State; další GET textů běží bez čekání.

**Chyby a meze:** Chyba přejde přes kodDuvodu(proStav:true); pozdní odpověď při !mounted nezapíše State.

**Volající a návaznosti:** initState a Zkusit znovu při chybě načtení.

**Čas a souběh:** Bez pořadí požadavků mohou souběžné odpovědi přepsat novější místní stav; přednačítací _interval = kDonationDefaultInterval (od 5. 11. 2026 jeden den, dřív 7) se přepíše až po úspěšné odpovědi GET; při chybě načtení zůstává.

## SYMBOL-ec3f945eb19bb78b

`_DarovaniPruvodcePageState._nactiStav.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 139–142; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí začátek načítání stavu a odstraní starou chybu.

**Vstupy:** Aktuální State bez parametrů closure.

**Výstup:** void; _nacitaniStavu=true, _chybaStavu=null.

**Postup:** Seskupí dvě synchronní přiřazení.

**Vedlejší účinky:** Rebuild s načítacím indikátorem.

**Chyby a meze:** Před HTTP nemá vlastní mounted test; běžní volající mají živý State.

**Volající a návaznosti:** Úvodní setState v _nactiStav.

**Čas a souběh:** Nečeká a nevymaže starý _status; viditelnost přebírá _nacitaniStavu.

## SYMBOL-a27d7b28e2fae187

`_DarovaniPruvodcePageState._nactiStav.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 146–167; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Promítne úspěšný status do celého úvodního výběru.

**Vstupy:** Lokální s z GET, seznam intervalů 1/7/30 a konstantní nová náhrada 1.

**Výstup:** void; serverový model, mapa, interval a kontaktní volby uložené do State.

**Postup:** Obnoví vychoziVyber; případný cycle přepíše false; platný uložený interval zachová; nullable volby nahradí false/prázdným textem.

**Vedlejší účinky:** Rebuild a konec načítání.

**Chyby a meze:** Neověřuje serverovou identitu ani doručitelnost obnoveného e-mailu.

**Volající a návaznosti:** Úspěšný setState v _nactiStav po kontrole mounted.

**Čas a souběh:** Synchronní projekce jedné odpovědi; novým GET lze přepsat místně rozpracované volby.

## SYMBOL-2e9ffb6a8f1d7f5d

`_DarovaniPruvodcePageState._nactiStav.@setState:3`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 173–176; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zpřístupní důvod neúspěšného načtení stavu.

**Vstupy:** Zachycená výjimka e.

**Výstup:** void; _chybaStavu a _nacitaniStavu=false.

**Postup:** Převede e na DonationApiChyba a použije statusovou variantu důvodu.

**Vedlejší účinky:** Rebuild chybové nebo nedostupné obrazovky.

**Chyby a meze:** Stavové 404 se vykládá jako nepodporovaná cesta; neprokazuje konkrétní serverovou verzi.

**Volající a návaznosti:** Chybový setState v _nactiStav po mounted.

**Čas a souběh:** Pozdní odpověď nemá generační pořadí; starší _status není touto closure vymazán.

## SYMBOL-a9726ebc85ce6806

`_DarovaniPruvodcePageState._nactiNahled`

```dart
Future<void> _nactiNahled()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 180–203; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Připraví ukázku pro současný místní výběr.

**Vstupy:** _vyber, _interval a klient preview.

**Výstup:** `Future<void>`; DonationPreview nebo _chybaNahledu.

**Postup:** Vymaže starý náhled, zavolá POST preview, po mounted uloží model nebo důvod a zruší loading.

**Vedlejší účinky:** HTTP a přestavba obrazovky; serverový router po náhledu provádí rollback.

**Chyby a meze:** Během načítání a bez modelu je běžné pokračování blokované; validita všech polí modelu se neověřuje.

**Volající a návaznosti:** _jdiNa při vstupu do kroku 3 a opakovací tlačítko.

**Čas a souběh:** Bez request ID; interval se odesílá, současný serverový router jej do sluzba.nahled nepředává.

## SYMBOL-87d1f4d2bc438876

`_DarovaniPruvodcePageState._nactiNahled.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 181–185; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Odstraní předchozí náhled a zahájí jeho načítání.

**Vstupy:** Místní State.

**Výstup:** void; loading=true, _nahled=null, chyba=null.

**Postup:** Tři přiřazení v synchronním setState.

**Vedlejší účinky:** Přestavba náhledového kroku a blokace jeho Pokračovat.

**Chyby a meze:** Samotná closure nevolá API a nemá další chybový kanál.

**Volající a návaznosti:** První setState v _nactiNahled.

**Čas a souběh:** Předchází await; starší souběžný požadavek není zrušen.

## SYMBOL-b0df884cf2997378

`_DarovaniPruvodcePageState._nactiNahled.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 192–195; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zveřejní úspěšně přijatý model náhledu.

**Vstupy:** Lokální n typu DonationPreview.

**Výstup:** void; _nahled=n a loading=false.

**Postup:** Uloží model bez kontroly úplnosti jeho jednotlivých polí.

**Vedlejší účinky:** Rebuild včetně případné dostupnosti dalšího kroku.

**Chyby a meze:** Prázdné counts či previewText neznamenají null model a samy nezablokují postup.

**Volající a návaznosti:** Úspěšný setState v _nactiNahled po mounted.

**Čas a souběh:** Neprovádí porovnání s výběrem při dokončení; projev souběhu je podmíněný pořadím odpovědí.

## SYMBOL-811a4dd5b6d12184

`_DarovaniPruvodcePageState._nactiNahled.@setState:3`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 198–201; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Převede chybu náhledu do zobrazitelného důvodu.

**Vstupy:** Výjimka e z preview.

**Výstup:** void; strojový _chybaNahledu, loading=false.

**Postup:** Použije DonationApiChyba.z(e).kodDuvodu().

**Vedlejší účinky:** Rebuild chybové větve se Zkusit znovu.

**Chyby a meze:** Zde se chyba potlačí; žádný platný náhled pro pokračování se nevytvoří.

**Volající a návaznosti:** Chybový setState v _nactiNahled po mounted.

**Čas a souběh:** Bez čítače žádostí; starší chyba může překrýt stav jiného dokončení.

## SYMBOL-16c8ad31e5645fb7

`_DarovaniPruvodcePageState._nactiTexty`

```dart
Future<void> _nactiTexty()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 205–219; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Načte skutečné serverové texty pro jazyk rozhraní.

**Vstupy:** Localizations.localeOf(context).languageCode a repozitář souhlasů.

**Výstup:** `Future<void>`; nový ConsentTexts nebo empty.

**Postup:** Zapne indikátor, await getTexts, při chybě loguje jen runtimeType; po mounted zapíše výsledek a konec načítání.

**Vedlejší účinky:** GET textů, diagnostický debugPrint a změna State.

**Chyby a meze:** Chyba není předána dál; prázdný model blokuje základní zapnutí a skryje cyklus.

**Volající a návaznosti:** _nactiStav, vstup do kroku souhlasu a Zkusit znovu u jeho textů.

**Čas a souběh:** Souběžné žádosti nemají epochu; texty a příznaky potvrzení nejsou atomický serverový snapshot.

## SYMBOL-48379d6899039edf

`_DarovaniPruvodcePageState._nactiTexty.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 207–207; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí probíhající načítání textů.

**Vstupy:** Žádné parametry; místní State.

**Výstup:** void; _textyNacita=true.

**Postup:** Jediné synchronní přiřazení v setState.

**Vedlejší účinky:** Rebuild indikátoru.

**Chyby a meze:** Neodstraňuje dříve načtený _texty ani checkboxy.

**Volající a návaznosti:** Úvodní setState v _nactiTexty.

**Čas a souběh:** Zahajuje místní indikaci, nikoli ochranu proti druhému paralelnímu načtení.

## SYMBOL-95b31d9594878730

`_DarovaniPruvodcePageState._nactiTexty.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 215–218; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zveřejní načtené nebo prázdné texty.

**Vstupy:** Lokální texty po skončení getTexts nebo zachycené chybě.

**Výstup:** void; _texty=texty a _textyNacita=false.

**Postup:** Provede obě přiřazení beze změny checkboxů.

**Vedlejší účinky:** Rebuild textu, cyklického katalogu a bran.

**Chyby a meze:** Empty po chybě je dovolená hodnota a vede k nedostupnému souhlasu.

**Volající a návaznosti:** Závěrečný setState v _nactiTexty po mounted.

**Čas a souběh:** Neváže potvrzení checkboxů na předchozí hash; odpovědi se mohou dokončit v různém pořadí.

## SYMBOL-3446acfd5350389c

`_DarovaniPruvodcePageState._textSouhlasu`

```dart
ConsentTextEntry? get _textSouhlasu
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 221–222; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Získá text základního darovacího účelu.

**Vstupy:** Mapa _texty.byPurpose a data_donation.

**Výstup:** ConsentTextEntry? nebo null.

**Postup:** Přímý výběr účelu z aktuální mapy.

**Vedlejší účinky:** Pouze místní čtení mapy, bez síťového nebo úložného účinku.

**Chyby a meze:** Chybějící položka vede k vysvětlení a zablokuje _lzeZapnout.

**Volající a návaznosti:** _krokSouhlas, _lzeZapnout a _zapnout.

**Čas a souběh:** Čte současný State; neprokazuje již udělený serverový souhlas.

## SYMBOL-72717503b72a9c20

`_DarovaniPruvodcePageState._verzeSouhlasu`

```dart
String? get _verzeSouhlasu
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 224–225; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Získá řetězec verze základního souhlasu.

**Vstupy:** ConsentTexts.verzeUcelu pro data_donation.

**Výstup:** String?; null při neznámé verzi.

**Postup:** Použije verzi účelu, jinak společnou verzi modelu, a převede ji na String.

**Vedlejší účinky:** Pouze místní čtení a převod.

**Chyby a meze:** Null blokuje zapnutí; hash není tímto getterem ověřován.

**Volající a návaznosti:** _krokSouhlas, _lzeZapnout a _zapnout.

**Čas a souběh:** Výsledek odpovídá právě dostupnému modelu, nikoli samostatnému ověření nejnovějšího serverového znění.

## SYMBOL-a038cb4be545df39

`_DarovaniPruvodcePageState._lzeZapnout`

```dart
bool get _lzeZapnout
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 227–233; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Určí, zda lze nabídnout závěrečné zapnutí.

**Vstupy:** Dvě potvrzení, základní text/verze, _zapinam a nullable available.

**Výstup:** bool dostupnosti závěrečného zapínacího tlačítka.

**Postup:** Vrátí konjunkci obou checkboxů, přítomnosti textu/verze, !busy a available??false.

**Vedlejší účinky:** Bez vedlejšího účinku.

**Chyby a meze:** Nepřítomný status je false; přímo nekontroluje e-mail, náhled ani hash.

**Volající a návaznosti:** _tlacitka a úvodní kontrola _zapnout.

**Čas a souběh:** Zabraňuje běžnému druhému klepnutí během _zapinam, nezajišťuje transakci více serverových požadavků.

## SYMBOL-2d14700a0f09b10e

`_DarovaniPruvodcePageState._nejakaKategorie`

```dart
bool get _nejakaKategorie
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 235–235; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zjistí, zda mapa obsahuje alespoň jednu zapnutou kategorii.

**Vstupy:** Hodnoty _vyber.

**Výstup:** bool přítomnosti alespoň jedné true hodnoty ve výběru.

**Postup:** Použije any s predikátem identity bool.

**Vedlejší účinky:** Žádné změny ani I/O.

**Chyby a meze:** Prázdná nebo samá false mapa vrací false; neověřuje pravidla povinného jádra.

**Volající a návaznosti:** _krokKategorie a navigační brána _tlacitka.

**Čas a souběh:** Okamžitá projekce mapy; katalog ani serverový souhlas neověřuje.

## SYMBOL-249f52f14304b65b

`_DarovaniPruvodcePageState._nejakaKategorie.@any:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 235–235; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vybere první true v kontrole libovolné zapnuté kategorie.

**Vstupy:** Jedna bool hodnota v z mapy.

**Výstup:** Tentýž bool v.

**Postup:** Vrací hodnotu beze změny; any zkrátí průchod při první true.

**Vedlejší účinky:** Bez vedlejšího účinku.

**Chyby a meze:** Bool typ nepřijímá null; samotný callback žádnou chybu nepřekládá.

**Volající a návaznosti:** _nejakaKategorie přes Iterable.any.

**Čas a souběh:** Synchronní predikát nad právě iterovanými hodnotami.

## SYMBOL-401f1632da58f387

`_DarovaniPruvodcePageState._zapnout`

```dart
Future<void> _zapnout()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 237–312; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Provede posloupnost souhlasů, zapnutí, uchování kódu a volitelných nastavení.

**Vstupy:** Základní text/verze, lokální výběr, interval, případný cyklický souhlas a podporované kontaktní volby.

**Výstup:** `Future<void>`; krok odvolacího kódu nebo důvod chyby.

**Postup:** Ověří bránu, grant základního účelu, případně grant cycle; enable použije očištěnou mapu, uloží kód, při kontakt||domácnost provede PUT a pak zobrazí krok 5.

**Vedlejší účinky:** Více HTTP zápisů a zabezpečené úložiště; žádná společná transakce.

**Chyby a meze:** Chyba volitelného PUT se uloží zvlášť a nezruší enable; false/false PUT vynechá, i když server měl dříve true. Ostatní chyby zobrazí _chybaZapnuti.

**Volající a návaznosti:** Tlačítko Souhlasím a zapnout darování v _tlacitka.

**Čas a souběh:** mounted se kontroluje až po účincích; žádná původní generace účtu, zánik State neruší již běžící sled. _kod=null později nemaže _vysledek.revocationCode.

## SYMBOL-2e4aa35a69dac2e9

`_DarovaniPruvodcePageState._zapnout.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 241–244; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zahájí indikaci zapínání a vymaže starou chybu této operace.

**Vstupy:** Místní State po ověření _lzeZapnout.

**Výstup:** void; _zapinam=true a _chybaZapnuti=null.

**Postup:** Synchronní dvojice přiřazení.

**Vedlejší účinky:** Rebuild zakáže checkboxy a základní tlačítka kroku souhlasu.

**Chyby a meze:** Nečistí starý výsledek nebo _chybaVoleb; běžná úspěšná větev je později přepíše.

**Volající a návaznosti:** První setState v _zapnout.

**Čas a souběh:** Předchází prvnímu serverovému grant; místní blokace není serverový lock.

## SYMBOL-966aeefe5f6b5c4c

`_DarovaniPruvodcePageState._zapnout.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 297–304; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí výsledek zapnutí a přejde na odvolací kód.

**Vstupy:** v, kod, bool ulozen a případný chybaVoleb po oddělených await.

**Výstup:** void; výsledek, kód, příznak prvního uložení, _zapinam=false a _krok=5.

**Postup:** V jedné synchronní projekci uloží všechny lokální výsledky včetně částečné chyby voleb.

**Vedlejší účinky:** Rebuild kódové stránky.

**Chyby a meze:** Nenulový výsledný model může dál obsahovat citlivý kód; optional chyba zde není rollback.

**Volající a návaznosti:** Úspěšný setState v _zapnout po mounted.

**Čas a souběh:** Nastavuje původní _kodUlozen; pozdější retry podřízené karty rodiči nový úspěch nehlásí.

## SYMBOL-bfc8c3c189347e4a

`_DarovaniPruvodcePageState._zapnout.@setState:3`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 307–310; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zpřístupní chybu hlavní posloupnosti zapnutí.

**Vstupy:** Zachycená výjimka e mimo vnitřní optional catch.

**Výstup:** void; _chybaZapnuti a _zapinam=false.

**Postup:** Převede důvod pomocí DonationApiChyba.z a nechá uživatele ve stávajícím kroku.

**Vedlejší účinky:** Rebuild a opětovná dostupnost ovládání.

**Chyby a meze:** Dřívější grant nebo enable mohl uspět; chyba neznamená prázdný serverový výsledek.

**Volající a návaznosti:** Vnější catch _zapnout po kontrole mounted.

**Čas a souběh:** Bez kompenzace předchozích await; při nejistotě je nutná samostatná obnova stavu a souhlasů.

## SYMBOL-64a071aafff71803

`_DarovaniPruvodcePageState._vytvoritHned`

```dart
Future<void> _vytvoritHned(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 314–333; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Požádá o okamžitou přípravu balíčku z kroku Hotovo.

**Vstupy:** Klient API, kontext a lokalizace l10n.

**Výstup:** `Future<void>`; po přijetí požadavku zavře průvodce s true.

**Postup:** Nastaví busy, await buildPackage; při mounted zobrazí Snackbar a pop(true); při chybě uloží důvod a zruší busy.

**Vedlejší účinky:** HTTP POST, zpráva a navigace.

**Chyby a meze:** Neúspěch zůstane na Hotovo; úspěch odpovědi není ověření dokončení souboru, odeslání ani vyzvednutí.

**Volající a návaznosti:** Tlačítko Vytvořit balíček hned.

**Čas a souběh:** Požadavek se při zániku State neruší; mounted chrání pouze následnou zprávu a navigaci.

## SYMBOL-15dd8c2db5fbfb11

`_DarovaniPruvodcePageState._vytvoritHned.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 315–318; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zahájí místní indikaci přípravy balíčku.

**Vstupy:** Aktuální State.

**Výstup:** void; _vytvarim=true a _chybaVytvoreni=null.

**Postup:** Dvě synchronní přiřazení.

**Vedlejší účinky:** Rebuild zakáže další tlačítko přípravy.

**Chyby a meze:** Nevymaže dříve uložený darovací výsledek.

**Volající a návaznosti:** Úvodní setState _vytvoritHned.

**Čas a souběh:** Lokální blokace před HTTP; nepotvrzuje vznik serverového jobu.

## SYMBOL-439be57085471137

`_DarovaniPruvodcePageState._vytvoritHned.@setState:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 328–331; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí důvod odmítnuté či nejisté přípravy.

**Vstupy:** Zachycená výjimka e.

**Výstup:** void; strojový důvod a _vytvarim=false.

**Postup:** Převede e přes DonationApiChyba.z(e).kodDuvodu().

**Vedlejší účinky:** Rebuild a opětovné povolení běžného pokusu.

**Chyby a meze:** Neurčuje, zda se serverová operace před ztrátou odpovědi částečně provedla.

**Volající a návaznosti:** Catch _vytvoritHned po mounted.

**Čas a souběh:** Nemá request ID ani kompenzaci dřívějšího požadavku.

## SYMBOL-1fadf015e35574b4

`_DarovaniPruvodcePageState._jdiNa`

```dart
void _jdiNa(int krok)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 335–339; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přejde na určený místní krok a zahájí potřebné načtení.

**Vstupy:** int krok, aktuální dostupnost textů.

**Výstup:** void; změní krok a případné načítání zahájí bez čekání.

**Postup:** Nastaví _krok; pro 3 spustí náhled, pro 4 při nedostupných textech spustí texty.

**Vedlejší účinky:** Rebuild a nepřímo HTTP; volané Future nečeká.

**Chyby a meze:** Nemá explicitní kontrolu rozsahu 0–6; běžné UI jej dodržuje.

**Volající a návaznosti:** Zpět a Pokračovat v _tlacitka.

**Čas a souběh:** Návraty a opakované vstupy mohou založit více požadavků; předchozí se neruší.

## SYMBOL-6c6f6328e95041aa

`_DarovaniPruvodcePageState._jdiNa.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 336–336; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží číslo nového kroku.

**Vstupy:** Zachycený int krok.

**Výstup:** void; _krok=krok.

**Postup:** Jediné přiřazení v setState.

**Vedlejší účinky:** Přestavba obsahu a dolní lišty.

**Chyby a meze:** Samo nekontroluje index ani dostupnost serveru.

**Volající a návaznosti:** _jdiNa při každé běžné místní změně kroku.

**Čas a souběh:** Synchronní změna před případným zahájením načítání náhledu nebo textů.

## SYMBOL-1f1c2b2accb47423

`_DarovaniPruvodcePageState._poOdchodu`

```dart
Future<void> _poOdchodu(bool didPop)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 342–370; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Obslouží pokus odejít po zapnutí a případně varuje před neuloženým kódem.

**Vstupy:** didPop, _krok, _kod, _kodUlozen, _vysledek a Navigator.

**Výstup:** `Future<void>`; dialog může ponechat stránku nebo popnout s bool výsledku.

**Postup:** Při didPop se vrátí. Pro krok 5 s kódem a neúspěšným prvním uložením potvrdí odchod; po true a mounted skryje _kod, pak nav.pop(_vysledek!=null).

**Vedlejší účinky:** Dialog, změna jedné reference kódu a navigace.

**Chyby a meze:** Zrušení dialogu či null nechá stránku; _kodUlozen může být po retry dítěte zastaralý.

**Volající a návaznosti:** PopScope.onPopInvokedWithResult.

**Čas a souběh:** Navigator zachytí před await; nulování _kod není výmaz modelu ani zabezpečené kopie. Odchod serverové zapnutí neodvolává.

## SYMBOL-7428f6fa75af2268

`_DarovaniPruvodcePageState._poOdchodu.@builder:1`

```dart
(ctx)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 350–364; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví potvrzení odchodu bez prvního úspěšného uložení kódu.

**Vstupy:** Dialogový BuildContext ctx a l10n.

**Výstup:** AlertDialog se dvěma akcemi.

**Postup:** Zobrazí varování a nabídne Zrušit nebo Odejít.

**Vedlejší účinky:** Sestavení samo neposílá API ani nemaže kód.

**Chyby a meze:** Zavření bez výběru vrací null; výklad výsledku má rodič.

**Volající a návaznosti:** `showDialog<bool>` v _poOdchodu.

**Čas a souběh:** Dialog čeká nezávisle na zabezpečeném úložišti a nereviduje jeho skutečný obsah.

## SYMBOL-484fae8d2a0b8169

`_DarovaniPruvodcePageState._poOdchodu.@builder:1.@onPressed:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 355–355; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zruší potvrzení odchodu.

**Vstupy:** Dialogový ctx.

**Výstup:** void; dialogový výsledek false.

**Postup:** Navigator.of(ctx).pop(false).

**Vedlejší účinky:** Zavře jen dialog.

**Chyby a meze:** Kód ani darování nemění; případnou navigační výjimku lokálně nechytá.

**Volající a návaznosti:** První TextButton v dialogu _poOdchodu.

**Čas a souběh:** Synchronní pop; rodič po await zůstane na kódové stránce.

## SYMBOL-b494c482eec490b8

`_DarovaniPruvodcePageState._poOdchodu.@builder:1.@onPressed:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 360–360; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Potvrdí odchod přes varování kódu.

**Vstupy:** Dialogový ctx.

**Výstup:** void; dialogový výsledek true.

**Postup:** Navigator.of(ctx).pop(true).

**Vedlejší účinky:** Zavře dialog, vlastní stránku následně zavírá rodič.

**Chyby a meze:** Neověřuje alternativní uchování kódu ani bezpečný výmaz.

**Volající a návaznosti:** Tlačítko f9_kod_odejit v dialogu.

**Čas a souběh:** Synchronní návrat výsledku; další účinky až v _poOdchodu.

## SYMBOL-8067adeae734a3f9

`_DarovaniPruvodcePageState._poOdchodu.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 367–367; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Skryje zobrazovací referenci kódu po potvrzeném odchodu.

**Vstupy:** Místní State s _kod.

**Výstup:** void; _kod=null.

**Postup:** Přepíše jedinou proměnnou.

**Vedlejší účinky:** Rebuild; další nav.pop je mimo callback.

**Chyby a meze:** _vysledek.revocationCode a zabezpečená kopie se tím nemažou.

**Volající a návaznosti:** _poOdchodu po true a mounted.

**Čas a souběh:** Synchronní uvolnění reference není nulování paměti ani revokace.

## SYMBOL-df8707639eb81ac2

`_DarovaniPruvodcePageState.build`

```dart
Widget build(BuildContext context)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 373–386; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví rámec průvodce a politiku návratu.

**Vstupy:** BuildContext, l10n a _krok.

**Výstup:** Widget PopScope obalující Scaffold.

**Postup:** Od kroku 5 nastaví canPop=false; vloží nadpis, SafeArea obsahu a dolní tlačítka.

**Vedlejší účinky:** Render; případné akce jsou až v callbacku PopScope.

**Chyby a meze:** Nedostupnost řeší _telo a _tlacitka; build ji sám nezkouší napravit.

**Volající a návaznosti:** Flutter rebuild State.

**Čas a souběh:** Po zapnutí běžné Zpět nevrací k předchozím krokům, ale spustí odchodovou logiku.

## SYMBOL-ab99b36c60549d3c

`_DarovaniPruvodcePageState.build.@onPopInvokedWithResult:1`

```dart
(didPop, _)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 379–379; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Předá skutečný výsledek pokusu popnout do odchodové logiky.

**Vstupy:** didPop a nepoužitý druhý parametr výsledku.

**Výstup:** `Future<void>` z _poOdchodu; Flutter callback jeho dokončení nepoužívá jako rozhodnutí canPop.

**Postup:** Zavolá _poOdchodu(didPop).

**Vedlejší účinky:** Nepřímo může otevřít dialog nebo navigovat.

**Chyby a meze:** Při didPop=true cílová metoda ihned končí.

**Volající a návaznosti:** PopScope.onPopInvokedWithResult v build.

**Čas a souběh:** Samotný callback již nezmění minulý výsledek pop; canPop byl určen při sestavení.

## SYMBOL-b0332f217267bb5e

`_DarovaniPruvodcePageState._telo`

```dart
Widget _telo(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 388–438; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vybere načítání, nedostupnost nebo obsah aktuálního kroku.

**Vstupy:** l10n, status, chybový kód a _krok.

**Výstup:** Widget s indikátorem nebo ListView.

**Postup:** Nejprve loading; pak null/neavailable status s důvodem a případným opakováním; jinak switch 0–5 a default Hotovo, nad ním Krok N z 7.

**Vedlejší účinky:** Render a při obsluze tlačítka nepřímo nové načtení.

**Chyby a meze:** Zkusit znovu je jen při _chybaStavu!=null; neznámý index padá do Hotovo, ne do výjimky rozsahu.

**Volající a návaznosti:** build přes SafeArea.

**Čas a souběh:** Čte místní snapshot; zobrazená dostupnost nemusí odpovídat pozdější serverové změně.

## SYMBOL-f9cf467e46d99c71

`_DarovaniPruvodcePageState._nadpis`

```dart
Widget _nadpis(String text)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 440–443; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vytvoří jednotný nadpis kroku.

**Vstupy:** String text a aktuální theme kontextu.

**Výstup:** Padding s Text v titleLarge.

**Postup:** Použije spodní odsazení 12 a tematický styl.

**Vedlejší účinky:** Jen sestavení widgetu.

**Chyby a meze:** Neořezává délku textu a nevolá síť.

**Volající a návaznosti:** Všech sedm _krok* metod.

**Čas a souběh:** Synchronní render; změna tématu se projeví při rebuild.

## SYMBOL-c089e651339029f3

`_DarovaniPruvodcePageState._krokUcel`

```dart
List<Widget> _krokUcel(AppLocalizations l10n, DonationStatus s)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 445–481; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vysvětlí účel, soukromí a příjemce před volbou dat.

**Vstupy:** l10n a DonationStatus s s příjemci a příznakem přepsání nastavením.

**Výstup:** `List<Widget>` prvního kroku.

**Postup:** Zobrazí účel, pseudonymitu, NazvyJidelInfo a dobrovolnost; při override varovnou kartu; potom jména/otisky nebo nepřítomnost příjemce.

**Vedlejší účinky:** Pouze render a výběr textu uživatelem.

**Chyby a meze:** Zobrazení jména a otisku není ověření důvěry příjemce ani skutečného serverového prostředí.

**Volající a návaznosti:** _telo pro index 0.

**Čas a souběh:** Vychází z posledního GET stavu; nevytváří kryptografické ověření nebo souhlas.

## SYMBOL-6dcd1be8f7fc38ac

`_DarovaniPruvodcePageState._krokKategorie`

```dart
List<Widget> _krokKategorie(AppLocalizations l10n, DonationStatus s)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 483–510; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví výběr kategorií a podporované kontaktní volby.

**Vstupy:** l10n, DonationStatus, _vyber a místní kontakt/e-mail/domácnost.

**Výstup:** `List<Widget>` druhého kroku.

**Postup:** Předá filtrovaný katalog do KategoriePrepinace, případně výzvu k alespoň jedné kategorii; KontaktVolby dostane capability i místní callbacky.

**Vedlejší účinky:** Render; změny se projeví až v callbacku nebo samostatné cyklické stránce.

**Chyby a meze:** Zatím neukládá na server; Povolit kontakt neověřuje doručitelnost e-mailu.

**Volající a návaznosti:** _telo pro index 1.

**Čas a souběh:** Změny jsou místní do _zapnout; pozdější status reload je může přepsat.

## SYMBOL-3af53345f86d05d1

`_DarovaniPruvodcePageState._krokKategorie.@onZmena:1`

```dart
(k, v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 490–490; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Deleguje změnu kategorie na rozlišení cyklického souhlasu.

**Vstupy:** String k a bool v z KategoriePrepinace.

**Výstup:** `Future<void>` z _zmenKategorii.

**Postup:** Předá oba argumenty beze změny.

**Vedlejší účinky:** Nepřímo navigace cyklu nebo změna State.

**Chyby a meze:** Přímý starý vnořený setState byl odstraněn; tento callback nezaměňovat za jeho historické ID.

**Volající a návaznosti:** KategoriePrepinace.onZmena v _krokKategorie.

**Čas a souběh:** Asynchronní návrat se běžnou UI událostí nečeká jako serverové potvrzení.

## SYMBOL-f9eb87a8bf48242e

`_DarovaniPruvodcePageState._krokKategorie.@onKontakt:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 506–506; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme přepnutí dobrovolného kontaktu.

**Vstupy:** bool v z KontaktVolby.onKontakt.

**Výstup:** void; hodnotu kontaktu zapíše vnořený setState.

**Postup:** Zavolá setState, jehož vnitřní closure zapíše _kontakt=v.

**Vedlejší účinky:** Rebuild e-mailového pole a pokračovací brány.

**Chyby a meze:** Neodesílá false ani true na server v okamžiku přepnutí.

**Volající a návaznosti:** KontaktVolby na kroku kategorií.

**Čas a souběh:** Synchronní místní událost; závěrečný PUT má samostatnou podmínku kontakt||domácnost.

## SYMBOL-ec42e63ea1e7a0ba

`_DarovaniPruvodcePageState._krokKategorie.@onKontakt:1.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 506–506; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží nový místní kontaktový přepínač.

**Vstupy:** Zachycený bool v.

**Výstup:** void; _kontakt=v.

**Postup:** Jediné přiřazení.

**Vedlejší účinky:** Rebuild vyvolaný vnějším setState.

**Chyby a meze:** Nemaže _email při false a nevynucuje serverové smazání.

**Volající a návaznosti:** Vnořený setState callback onKontakt.

**Čas a souběh:** Bez await; dříve uložené true se nemusí přepsat, jestliže se závěrečný PUT vynechá.

## SYMBOL-5c082e1c909b64f7

`_DarovaniPruvodcePageState._krokKategorie.@onEmail:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 507–507; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme editaci adresy kontaktu.

**Vstupy:** String v z pole KontaktVolby.

**Výstup:** void; rodičovský State obdrží nově napsanou adresu.

**Postup:** Předá text do vnořené změny State.

**Vedlejší účinky:** Rebuild validace e-mailu.

**Chyby a meze:** Text zde neořezává ani neukládá do zabezpečeného úložiště.

**Volající a návaznosti:** KontaktVolby.onEmail v _krokKategorie.

**Čas a souběh:** Sleduje každý onChanged; initialValue podřízeného pole není obousměrný controller.

## SYMBOL-516a80fc8ba05b4a

`_DarovaniPruvodcePageState._krokKategorie.@onEmail:1.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 507–507; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží rozepsanou kontaktní adresu do State.

**Vstupy:** Zachycený String v.

**Výstup:** void; _email=v.

**Postup:** Přímé přiřazení beze změny whitespace.

**Vedlejší účinky:** Jen místní stav.

**Chyby a meze:** Ořezání provádí až validátor a klient při příslušném PUT, ne tento callback.

**Volající a návaznosti:** Vnořený setState callback onEmail.

**Čas a souběh:** Synchronní; není to potvrzení úspěšné serverové validace.

## SYMBOL-2dca1d773ebb7808

`_DarovaniPruvodcePageState._krokKategorie.@onDomacnost:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 508–508; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme přepnutí sdílení příslušnosti k domácnosti.

**Vstupy:** bool v z KontaktVolby.onDomacnost.

**Výstup:** void; aktualizuje se místní volba domácnosti.

**Postup:** Zavolá setState s přiřazením _domacnost.

**Vedlejší účinky:** Rebuild místní volby.

**Chyby a meze:** Samotné vypnutí neodstraňuje již exportovaný identifikátor domácnosti.

**Volající a návaznosti:** KontaktVolby na kroku kategorií.

**Čas a souběh:** Zápis na server až v podmíněném závěrečném PUT.

## SYMBOL-3e63b4f05049dff5

`_DarovaniPruvodcePageState._krokKategorie.@onDomacnost:1.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 508–508; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží místní hodnotu domácnosti.

**Vstupy:** Zachycený bool v.

**Výstup:** void; _domacnost=v.

**Postup:** Jediné synchronní přiřazení.

**Vedlejší účinky:** Změna RAM State.

**Chyby a meze:** Při false/false může průvodce PUT přeskočit a ponechat dřívější serverovou hodnotu.

**Volající a návaznosti:** Vnořený setState callback onDomacnost.

**Čas a souběh:** Bez I/O; nejde o ověřený výsledek uloženého nastavení.

## SYMBOL-48988d8397024ad4

`_DarovaniPruvodcePageState._krokInterval`

```dart
List<Widget> _krokInterval(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 514–517; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí nyní informační krok frekvence.

**Vstupy:** AppLocalizations l10n pro nadpis a informační text.

**Výstup:** `List<Widget>` s nadpisem a denním vysvětlením.

**Postup:** Vrátí nadpis Jak často a f9IntervalDenneInfo s klíčem f9_interval_denne.

**Vedlejší účinky:** Jen render; _interval nijak nepřepisuje.

**Chyby a meze:** Text o denním odesílání a pouze nových datech není kontrola uloženého 7/30 ani úplná smlouva exportního překryvu.

**Volající a návaznosti:** _telo pro index 2.

**Čas a souběh:** Staré ChoiceChip callbacky již neexistují; editor nastavení mimo průvodce však volič stále má.

## SYMBOL-12f99b3caad5698b

`_DarovaniPruvodcePageState._krokNahled`

```dart
List<Widget> _krokNahled(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 519–580; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí čekání, chybu a dostupné části serverové ukázky.

**Vstupy:** l10n, _nahled, loading a případný strojový důvod.

**Výstup:** `List<Widget>` čtvrtého kroku.

**Postup:** Přidá základní údaje, indikátor nebo opakování, counts, posunuté období, názvy jídel, removed a rozbalitelný previewText.

**Vedlejší účinky:** Render; opakování deleguje _nactiNahled.

**Chyby a meze:** Chybějící hranice nahradí ?, chybějící previewText obecným důvodem, prázdné counts vysvětlí. Model null blokuje pokračování.

**Volající a návaznosti:** _telo pro index 3.

**Čas a souběh:** Počty a malý vzorek nejsou totožné; zde se neověřuje dokončený budoucí balíček ani zobrazené serverové tvrzení.

## SYMBOL-96fe168cc381445f

`_DarovaniPruvodcePageState._krokSouhlas`

```dart
List<Widget> _krokSouhlas(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 582–652; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví základní souhlasový krok a obě potvrzení.

**Vstupy:** Text/verze ze State, loading, _zapinam a chyba zapnutí.

**Výstup:** `List<Widget>` pátého kroku.

**Postup:** Ukáže načítání, při chybě textů opakování; s textem jeho obsah, odkaz Dokumenty k darování (f9DokumentyTlacitko, od RUN10 13. 11. 2026 bez „(NÁVRH)“) a dva checkboxy; případně důvod neúspěchu.

**Vedlejší účinky:** Render; zvláštní dokumentová akce otevírá další UI.

**Chyby a meze:** Odkaz na dokumenty k darování nenahrazuje text základního souhlasu zobrazený v kroku. Checkboxy jsou při _zapinam zakázané.

**Volající a návaznosti:** _telo pro index 4.

**Čas a souběh:** Čte aktuální model textů; samotné zaškrtnutí zde grant ještě neprovede.

## SYMBOL-a9f11c135bccc72d

`_DarovaniPruvodcePageState._krokSouhlas.@onPressed:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 621–621; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Otevře dokumenty k darování ze souhlasového kroku.

**Vstupy:** Aktuální context a klient _api.

**Výstup:** `Future<void>` podle otevritDokumentyDarovani.

**Postup:** Předá kontext a klient společnému helperu.

**Vedlejší účinky:** Nepřímo dokumentový UI tok; vlastní helper se popisuje jinde.

**Chyby a meze:** Tento callback ani navigační helper výjimku nezachytávají. Načtení dokumentů má vlastní chybovou větev až v cílové stránce; callback sám texty ani souhlas neuděluje.

**Volající a návaznosti:** TextButton f9_souhlas_dokumenty.

**Čas a souběh:** Návrat se nevykládá jako souhlas; nové texty souhlasu se tím automaticky nevyžádají.

## SYMBOL-493d10b735e24696

`_DarovaniPruvodcePageState._krokSouhlas.@callback:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 631–631; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme změnu základního potvrzení souhlasu.

**Vstupy:** bool? v z CheckboxListTile.

**Výstup:** void; aktualizace místního základního potvrzení přes setState.

**Postup:** Zavolá vnořený setState s náhradou null=false.

**Vedlejší účinky:** Rebuild _lzeZapnout.

**Chyby a meze:** Callback je při _zapinam nedostupný; udělení na serveru samo neprovádí.

**Volající a návaznosti:** První souhlasový checkbox v _krokSouhlas.

**Čas a souběh:** Synchronní lokální událost před závěrečným grant.

## SYMBOL-3799fd4619f9c6a3

`_DarovaniPruvodcePageState._krokSouhlas.@callback:1.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 631–631; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zapíše místní souhlasový checkbox.

**Vstupy:** Zachycené bool? v.

**Výstup:** void; _chkSouhlas=v??false.

**Postup:** Null vyloží jako nepotvrzeno.

**Vedlejší účinky:** Změna jediné místní proměnné.

**Chyby a meze:** Není důkazem grant ani právní revize textu.

**Volající a návaznosti:** Vnořený setState prvního souhlasového checkboxu.

**Čas a souběh:** Neuchovává hash samostatně spolu s kliknutím; grant použije později dostupný model.

## SYMBOL-642a182c978f2970

`_DarovaniPruvodcePageState._krokSouhlas.@callback:2`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 640–640; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přijme čestné potvrzení dospělosti a vlastních dat.

**Vstupy:** bool? v z druhého CheckboxListTile.

**Výstup:** void; aktualizace místního potvrzení dospělosti přes setState.

**Postup:** Zavolá setState pro _chkDospely.

**Vedlejší účinky:** Rebuild tlačítka zapnutí.

**Chyby a meze:** Není skutečné ověření věku nebo vlastnictví dat; při _zapinam je onChanged null.

**Volající a návaznosti:** Druhý souhlasový checkbox v _krokSouhlas.

**Čas a souběh:** Místní synchronní potvrzení, do enable klient posílá adult_and_own_data=true až v závěrečné posloupnosti.

## SYMBOL-4b0b0cbd95f41ee1

`_DarovaniPruvodcePageState._krokSouhlas.@callback:2.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 640–640; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Uloží stav potvrzení dospělosti.

**Vstupy:** Zachycené bool? v.

**Výstup:** void; _chkDospely=v??false.

**Postup:** Přímé přiřazení s null náhradou.

**Vedlejší účinky:** Změna RAM State.

**Chyby a meze:** Neověřuje profilové datum narození ani identitu.

**Volající a návaznosti:** Vnořený setState druhého checkboxu.

**Čas a souběh:** Bez I/O; hodnota platí pouze po dobu State.

## SYMBOL-8aa2bb940cb6b556

`_DarovaniPruvodcePageState._krokKod`

```dart
List<Widget> _krokKod(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 654–677; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí odvolací kód nebo přesný důvod jeho nepřítomnosti.

**Vstupy:** _kod, _kodUlozen, _uloziste, sdilejText a _vysledek.

**Výstup:** `List<Widget>` šestého kroku.

**Postup:** S nenulovým kódem vloží OdvolaciKodKarta a vysvětlení serverové kopie; jinak rozliší alreadyShown od kódu bez vysvětlení.

**Vedlejší účinky:** Sestavení samo neukládá; podřízená karta má své akce.

**Chyby a meze:** Nepřítomnost kódu není důkaz neexistence identity. Karta pozdější úspěch ukládání rodiči nehlásí.

**Volající a návaznosti:** _telo pro index 5.

**Čas a souběh:** Kód je jednorázově vydaný serverem; local _kod a _vysledek.revocationCode jsou různé reference.

## SYMBOL-fa19ab83d16035d1

`_DarovaniPruvodcePageState._krokHotovo`

```dart
List<Widget> _krokHotovo(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 679–709; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zobrazí konec průvodce a případné částečné chyby.

**Vstupy:** l10n, jazyk, nextDueAt, _chybaVoleb a _chybaVytvoreni.

**Výstup:** `List<Widget>` kroku Hotovo.

**Postup:** Přidá text zapnutí, formátovaný další termín nebo vysvětlení neznámého; odděleně chybu optional voleb a přípravy.

**Vedlejší účinky:** Pouze render s formatDatum.

**Chyby a meze:** Chyba optional voleb je viditelná až zde, nikoli na předchozím kódovém kroku.

**Volající a návaznosti:** _telo při indexu 6 a jiném nevyjmenovaném indexu.

**Čas a souběh:** Informace vychází z výsledku enable, ne z nového GET ani důkazu odeslání.

## SYMBOL-271f2c8c472023d9

`_DarovaniPruvodcePageState._tlacitka`

```dart
Widget? _tlacitka(AppLocalizations l10n)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 711–790; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Sestaví navigační a akční lištu podle kroku.

**Vstupy:** l10n, status.available, loading, kategorie, emailOk, náhled a busy flags.

**Výstup:** Widget?; null při načítání nebo nedostupnosti.

**Postup:** Kroky 0–3 mají Zpět/Pokračovat s branami; krok 4 souhlas; krok 5 skrytí kódu; default zavření a přípravu.

**Vedlejší účinky:** Render; účinky teprve v konkrétních callbackech.

**Chyby a meze:** Kategorie/e-mail brání postupu v 1, model náhledu v 3. Pokračovat z kódu nekontroluje úspěšné uložení.

**Volající a návaznosti:** build jako bottomNavigationBar.

**Čas a souběh:** Busy flags omezují některé akce, nikoli všechny možnosti systémového odchodu nebo změny účtu.

## SYMBOL-b2be6771f3ae556c

`_DarovaniPruvodcePageState._tlacitka.@onPressed:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 728–728; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vrátí se v úvodních krocích o jeden krok.

**Vstupy:** Aktuální _krok>0.

**Výstup:** void; přechod na předchozí krok zajišťuje _jdiNa.

**Postup:** Zavolá _jdiNa(_krok-1).

**Vedlejší účinky:** Rebuild a případná logika vstupu cílového kroku.

**Chyby a meze:** Callback se v kroku 0 nevytváří.

**Volající a návaznosti:** TextButton f9_zpet pro kroky 1–3.

**Čas a souběh:** Hodnotu _krok čte při klepnutí; běžný volající drží rozsah.

## SYMBOL-d361fabeb69f5c5f

`_DarovaniPruvodcePageState._tlacitka.@callback:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 734–734; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Přejde z úvodního kroku na následující.

**Vstupy:** Aktuální _krok a předem vypočtené dale.

**Výstup:** void; přechod na následující krok zajišťuje _jdiNa.

**Postup:** Zavolá _jdiNa(_krok+1).

**Vedlejší účinky:** Rebuild, při vstupu do náhledu/textů nepřímo HTTP.

**Chyby a meze:** Když dale=false, onPressed je null a callback není dostupný.

**Volající a návaznosti:** FilledButton f9_dale pro kroky 0–3.

**Čas a souběh:** Brána je projekce posledního buildu; nejde o serverovou transakční podmínku.

## SYMBOL-c294565f51380569

`_DarovaniPruvodcePageState._tlacitka.@callback:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 743–743; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Vrátí se ze základního souhlasu do náhledu.

**Vstupy:** Místní _zapinam a živý State.

**Výstup:** void; návrat do náhledu zároveň zahájí jeho nové načtení.

**Postup:** Zavolá _jdiNa(3), čímž znovu načte náhled.

**Vedlejší účinky:** Rebuild a nový preview požadavek.

**Chyby a meze:** Během _zapinam je callback null.

**Volající a návaznosti:** TextButton f9_zpet v kroku 4.

**Čas a souběh:** Předchozí texty a checkboxy tím nejsou resetovány; náhled se načte nově.

## SYMBOL-dd5826c9af3bfccb

`_DarovaniPruvodcePageState._tlacitka.@onPressed:2`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 760–763; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Pokračuje z kódové stránky na Hotovo.

**Vstupy:** Místní State, bez argumentů.

**Výstup:** void; kód se skryje a obsah přejde na Hotovo.

**Postup:** Zavolá setState s nulováním _kod a změnou _krok=6.

**Vedlejší účinky:** Rebuild skryje zobrazený kód.

**Chyby a meze:** Nevyžaduje _kodUlozen ani potvrzení odchodu; _vysledek může kód stále nést.

**Volající a návaznosti:** FilledButton f9_dale v kroku 5.

**Čas a souběh:** Synchronní krok nelze běžným Zpět vrátit; není fyzickým vymazáním paměti.

## SYMBOL-63d8a1086762b16d

`_DarovaniPruvodcePageState._tlacitka.@onPressed:2.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 760–763; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Provede vlastní přepnutí kódu na Hotovo.

**Vstupy:** Žádné parametry closure.

**Výstup:** void; _kod=null a _krok=6.

**Postup:** Dvě synchronní přiřazení.

**Vedlejší účinky:** Změna viditelné stránky.

**Chyby a meze:** Neodstraňuje zabezpečenou kopii ani revocationCode výsledného modelu.

**Volající a návaznosti:** Vnořený setState callback Pokračovat v kroku kódu.

**Čas a souběh:** Po přechodu už se optional chyba z _chybaVoleb může zobrazit v Hotovo.

## SYMBOL-f2fdadbc43dc987f

`_DarovaniPruvodcePageState._tlacitka.@onPressed:3`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 772–772; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Zavře dokončený průvodce s kladným navigačním výsledkem.

**Vstupy:** Aktuální context.

**Výstup:** void; pop(true).

**Postup:** Vyhledá Navigator a popne aktuální trasu.

**Vedlejší účinky:** Navigace zpět na stavovou stránku.

**Chyby a meze:** True je výsledek UI, nikoli doručení balíčku nebo ověření optional nastavení.

**Volající a návaznosti:** TextButton f9_zavrit v kroku Hotovo.

**Čas a souběh:** Navazující _otevritPruvodce obnoví Cubit bez ohledu na návratovou bool hodnotu.

## SYMBOL-f87224099595ca63

`_DarovaniPruvodcePageState._tlacitka.@callback:3`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 778–778; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Deleguje okamžitou přípravu z Hotovo.

**Vstupy:** Zachycené l10n, _vytvarim při sestavení.

**Výstup:** `Future<void>` z _vytvoritHned.

**Postup:** Zavolá přípravnou metodu; během jejího busy je onPressed null.

**Vedlejší účinky:** Nepřímo HTTP, Snackbar a navigace.

**Chyby a meze:** Chyby zveřejní cílová metoda, nikoli samostatná closure.

**Volající a návaznosti:** FilledButton f9_vytvorit_hned.

**Čas a souběh:** Místní blokace omezuje opakované klepnutí, nepotvrzuje serverový výsledek po odchodu.

## SYMBOL-69ae76b2fc591560

`_DarovaniPruvodcePageState._hlavni`

```dart
Widget _hlavni(Widget tlacitko)
```

Zdroj: `mobile/lib/presentation/pages/darovani/darovani_pruvodce_page.dart`, deklarace 796–802; SHA-256 `17d7434c69098fa99eaf096f94041f50c80d923800ac58fcf880198f44b49c8d`.

**Účel:** Umístí hlavní tlačítko vpravo bez nepřiměřeného roztažení lišty.

**Vstupy:** Widget tlacitko.

**Výstup:** Flexible obsahující Align.

**Postup:** Použije centerRight a heightFactor=1, uvnitř předané tlačítko.

**Vedlejší účinky:** Jen geometrie renderu.

**Chyby a meze:** Nezajišťuje sám ověření všech velikostí písma nebo šířek; taková měření zde neproběhla.

**Volající a návaznosti:** _tlacitka ve všech běžných větvích.

**Čas a souběh:** Sestavení je synchronní; žádný časovač ani vlastní animace.

## Pole a jejich životnost

### FIELD-e6fe2ffcb8c7bf6b

```dart
final DonationApiClient? api;
```

**Účel:** Umožní vložit klienta API místo výchozí DI instance.

**Vstupy:** Deklarovaný typ DonationApiClient?; initializer ve zdroji: hodnota dodaná konstruktorem nebo implicitní null dle deklarace.

**Výstup:** Hodnota pole DarovaniPruvodcePage.api typu DonationApiClient?.

**Postup:** Null ponechá volbu getIt až na lazy _api.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor widgetu. Samotná deklarace není síťová operace.

**Chyby a meze:** Null není chyba, ale výchozí závislost.

**Volající a návaznosti:** Čtení: Lazy _api ve State.

**Čas a souběh:** Finální pole konkrétní konfigurace widgetu; neváže generaci účtu.

### FIELD-66d96687d43079f1

```dart
final ConsentsRepository? souhlasy;
```

**Účel:** Umožní vložit repozitář textů a udělení souhlasů.

**Vstupy:** Deklarovaný typ ConsentsRepository?; initializer ve zdroji: hodnota dodaná konstruktorem nebo implicitní null dle deklarace.

**Výstup:** Hodnota pole DarovaniPruvodcePage.souhlasy typu ConsentsRepository?.

**Postup:** Null se při prvním použití nahradí `getIt<ConsentsRepository>`().

**Vedlejší účinky:** Zápis či inicializace: Konstruktor widgetu. Samotná deklarace není síťová operace.

**Chyby a meze:** Skutečné selhání getTexts/grant řeší konkrétní metody.

**Volající a návaznosti:** Čtení: Lazy _souhlasy.

**Čas a souběh:** Finální reference; operace repozitáře mohou pokračovat i po odchodu.

### FIELD-183f10e078ddd943

```dart
final OdvolaciKodUloziste? uloziste;
```

**Účel:** Umožní vložit vlastní obal zabezpečeného úložiště kódu.

**Vstupy:** Deklarovaný typ OdvolaciKodUloziste?; initializer ve zdroji: hodnota dodaná konstruktorem nebo implicitní null dle deklarace.

**Výstup:** Hodnota pole DarovaniPruvodcePage.uloziste typu OdvolaciKodUloziste?.

**Postup:** Null se nahradí novým OdvolaciKodUloziste.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor widgetu. Samotná deklarace není síťová operace.

**Chyby a meze:** Neúspěch zápisu vrací obal jako false.

**Volající a návaznosti:** Čtení: přímo initializer _uloziste ve State; _krokKod potom předá již vybranou závislost State podřízené kartě.

**Čas a souběh:** Finální konfigurace, nikoli potvrzení existujícího zápisu.

### FIELD-e9464901835cfacc

```dart
final Future<void> Function(String text, String predmet)? sdilejText;
```

**Účel:** Umožní předat funkci pro sdílení textu kódu.

**Vstupy:** Deklarovaný typ `Future<void>` Function(String text, String predmet)?; initializer ve zdroji: hodnota dodaná konstruktorem nebo implicitní null dle deklarace.

**Výstup:** Hodnota pole DarovaniPruvodcePage.sdilejText typu `Future<void>` Function(String text, String predmet)?.

**Postup:** Předává se podřízené OdvolaciKodKarta; null ponechá její výchozí systémové sdílení.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor widgetu. Samotná deklarace není síťová operace.

**Chyby a meze:** Výsledek sdílení není potvrzením bezpečného uchování kódu.

**Volající a návaznosti:** Čtení: _krokKod a podřízená karta.

**Čas a souběh:** Finální funkční reference; tento field sám nic nespouští.

### FIELD-0c2302012d0180ee

```dart
static const int pocetKroku = 7;
```

**Účel:** Určuje zobrazený celkový počet kroků.

**Vstupy:** Deklarovaný typ int; initializer ve zdroji: 7.

**Výstup:** Hodnota pole DarovaniPruvodcePage.pocetKroku typu int.

**Postup:** Konstanta 7 pro text Krok N z 7.

**Vedlejší účinky:** Zápis či inicializace: Statická konstantní deklarace. Samotná deklarace není síťová operace.

**Chyby a meze:** Konstanta neprovádí kontrolu indexu _krok.

**Volající a návaznosti:** Čtení: _telo.

**Čas a souběh:** Neměnná po celou dobu programu.

### FIELD-e56b1875cac5f69d

```dart
late final DonationApiClient _api =
      widget.api ?? getIt<DonationApiClient>();
```

**Účel:** Drží skutečně používaného darovacího klienta.

**Vstupy:** Deklarovaný typ DonationApiClient; initializer ve zdroji: widget.api ?? `getIt<DonationApiClient>`().

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._api typu DonationApiClient.

**Postup:** Lazy widget.api??`getIt<DonationApiClient>`().

**Vedlejší účinky:** Zápis či inicializace: První čtení late final initializeru. Samotná deklarace není síťová operace.

**Chyby a meze:** DI a metody mohou selhat; síťové chyby obsluhují volající.

**Volající a návaznosti:** Čtení: Stav, náhled, enable, nastavení, příprava a dokumenty.

**Čas a souběh:** Jedna sdílená reference během State, bez původní generace účtu pro celou posloupnost.

### FIELD-76809082f010c574

```dart
late final ConsentsRepository _souhlasy =
      widget.souhlasy ?? getIt<ConsentsRepository>();
```

**Účel:** Drží repozitář pro serverové souhlasy.

**Vstupy:** Deklarovaný typ ConsentsRepository; initializer ve zdroji: widget.souhlasy ?? `getIt<ConsentsRepository>`().

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._souhlasy typu ConsentsRepository.

**Postup:** Lazy widget.souhlasy??`getIt<ConsentsRepository>`().

**Vedlejší účinky:** Zápis či inicializace: První čtení late final initializeru. Samotná deklarace není síťová operace.

**Chyby a meze:** Grant a načtení textů mají různé chybové větve.

**Volající a návaznosti:** Čtení: _nactiTexty a _zapnout.

**Čas a souběh:** Finální reference nemusí znamenat neměnný přihlášený účet.

### FIELD-d05ec63c65a180fd

```dart
late final OdvolaciKodUloziste _uloziste =
      widget.uloziste ?? OdvolaciKodUloziste();
```

**Účel:** Drží obal pro automatický a ruční zápis kódu.

**Vstupy:** Deklarovaný typ OdvolaciKodUloziste; initializer ve zdroji: widget.uloziste ?? OdvolaciKodUloziste().

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._uloziste typu OdvolaciKodUloziste.

**Postup:** Lazy widget.uloziste??OdvolaciKodUloziste().

**Vedlejší účinky:** Zápis či inicializace: První čtení late final initializeru. Samotná deklarace není síťová operace.

**Chyby a meze:** Úspěch prvního zápisu se ukládá odděleně od pozdějšího retry dítěte.

**Volající a návaznosti:** Čtení: _zapnout a _krokKod.

**Čas a souběh:** Operace může doběhnout po změně účtu; field nemá epochu.

### FIELD-6be1a84cd69bd30a

```dart
int _krok = 0;
```

**Účel:** Určuje aktuálně zobrazený krok s nulovým počátkem.

**Vstupy:** Deklarovaný typ int; initializer ve zdroji: 0.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._krok typu int.

**Postup:** Start 0; _jdiNa zapisuje libovolný int, úspěch enable 5 a Pokračovat z kódu 6.

**Vedlejší účinky:** Zápis či inicializace: _jdiNa, _zapnout success a kódové Pokračovat. Samotná deklarace není síťová operace.

**Chyby a meze:** Mimo vyjmenované indexy obsah i tlačítka používají větev Hotovo.

**Volající a návaznosti:** Čtení: _telo, _tlacitka, build a _poOdchodu.

**Čas a souběh:** Po enable běžná navigace zpět zavírá průvodce.

### FIELD-f5e8bcf4ffd705cc

```dart
bool _nacitaniStavu = true;
```

**Účel:** Rozliší počáteční načítání serverového stavu.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: true.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._nacitaniStavu typu bool.

**Postup:** Start true, každý GET true, dokončení nebo chyba false.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav a jeho closure. Samotná deklarace není síťová operace.

**Chyby a meze:** Není čítačem paralelních žádostí.

**Volající a návaznosti:** Čtení: _telo a _tlacitka.

**Čas a souběh:** Starší dokončení může příznak zrušit před jiným souběžným GET.

### FIELD-85c0b3701b7db170

```dart
DonationStatus? _status;
```

**Účel:** Uchová poslední načtený DonationStatus.

**Vstupy:** Deklarovaný typ DonationStatus?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._status typu DonationStatus?.

**Postup:** Start null, úspěch GET jej nahradí celým modelem.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav success. Samotná deklarace není síťová operace.

**Chyby a meze:** Chyba dalšího GET jej nevymaže.

**Volající a návaznosti:** Čtení: Dostupnost, capability, katalog a _lzeZapnout.

**Čas a souběh:** Jde o místní snapshot, ne živou záruku dostupnosti serveru.

### FIELD-7a563cc1510143cf

```dart
String? _chybaStavu;
```

**Účel:** Uchová důvod selhání statusové žádosti.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chybaStavu typu String?.

**Postup:** Start null, před GET null, catch používá proStav=true.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav start/catch. Samotná deklarace není síťová operace.

**Chyby a meze:** 404 je zde vyloženo jako nepodporovaná statusová cesta.

**Volající a návaznosti:** Čtení: _telo, důvod a dostupnost Zkusit znovu.

**Čas a souběh:** Nemá vazbu na pořadové číslo žádosti.

### FIELD-68b7793786f9269e

```dart
Map<String, bool> _vyber = const {};
```

**Účel:** Uchová místní mapu kategorií.

**Vstupy:** Deklarovaný typ `Map<String, bool>`; initializer ve zdroji: const {}.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._vyber typu `Map<String, bool>`.

**Postup:** Start prázdná const mapa; po GET nový výběr s cycle=false, při změně kopie mapy.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav a _zmenKategorii. Samotná deklarace není síťová operace.

**Chyby a meze:** Enable může použít očištěnou kopii, zatímco následný PUT původní mapu.

**Volající a návaznosti:** Čtení: Výběr, náhled, _nejakaKategorie, enable a optional PUT.

**Čas a souběh:** Změny nejsou uloženy samostatně v okamžiku přepnutí.

### FIELD-bfea2bb9b007f84f

```dart
int _interval = kDonationDefaultInterval;
```

**Účel:** Určuje interval posílaný serverovým operacím.

**Vstupy:** Deklarovaný typ int; initializer ve zdroji: kDonationDefaultInterval.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._interval typu int.

**Postup:** Před GET kDonationDefaultInterval = 1 (do 5. 11. 2026 sedm); platný uložený interval 1/7/30 se zachová, jinak se použije kDonationWizardInterval = 1.

**Vedlejší účinky:** Zápis či inicializace: Inicializace a _nactiStav success. Samotná deklarace není síťová operace.

**Chyby a meze:** Informační text denního odesílání toto pole nepřepisuje.

**Volající a návaznosti:** Čtení: preview, enable a optional putSettings.

**Čas a souběh:** Telefon nemá vlastní časovač; platné staré 7/30 nejsou automaticky změněny.

### FIELD-25e24cde9f018a23

```dart
bool _nahledNacita = false;
```

**Účel:** Indikuje načítání náhledu.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._nahledNacita typu bool.

**Postup:** Start false, před preview true, po výsledku false.

**Vedlejší účinky:** Zápis či inicializace: _nactiNahled a jeho closure. Samotná deklarace není síťová operace.

**Chyby a meze:** Není ochranou proti libovolnému paralelnímu požadavku.

**Volající a návaznosti:** Čtení: _krokNahled a navigační brána.

**Čas a souběh:** Poslední dokončivší callback určuje hodnotu.

### FIELD-04785e67aa5acd86

```dart
DonationPreview? _nahled;
```

**Účel:** Uchová přijatý náhled.

**Vstupy:** Deklarovaný typ DonationPreview?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._nahled typu DonationPreview?.

**Postup:** Start null, před novou žádostí null, po úspěchu model.

**Vedlejší účinky:** Zápis či inicializace: _nactiNahled start/success. Samotná deklarace není síťová operace.

**Chyby a meze:** Nenulový model může mít prázdné counts či chybějící text.

**Volající a návaznosti:** Čtení: _krokNahled a Pokračovat.

**Čas a souběh:** Model není podmíněn shodou s novějším výběrem při dokončení.

### FIELD-2016a7b0f6aba4bb

```dart
String? _chybaNahledu;
```

**Účel:** Uchová strojový důvod chyby ukázky.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chybaNahledu typu String?.

**Postup:** Před preview null, catch kodDuvodu().

**Vedlejší účinky:** Zápis či inicializace: _nactiNahled start/catch. Samotná deklarace není síťová operace.

**Chyby a meze:** Strojový kód teprve textDuvodu převede na větu.

**Volající a návaznosti:** Čtení: _krokNahled.

**Čas a souběh:** Bez vlastní generační nebo časové značky.

### FIELD-9ca85e9edb62db19

```dart
bool _textyNacita = false;
```

**Účel:** Indikuje načítání znění souhlasů.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._textyNacita typu bool.

**Postup:** Start false, začátek true, závěr po mounted false.

**Vedlejší účinky:** Zápis či inicializace: _nactiTexty. Samotná deklarace není síťová operace.

**Chyby a meze:** Starý text se při startu nevymaže.

**Volající a návaznosti:** Čtení: _krokSouhlas.

**Čas a souběh:** Souběh žádostí nepoužívá čítač.

### FIELD-111d52f969c4ce95

```dart
ConsentTexts _texty = ConsentTexts.empty;
```

**Účel:** Uchová katalog textů včetně účelových verzí a hashů.

**Vstupy:** Deklarovaný typ ConsentTexts; initializer ve zdroji: ConsentTexts.empty.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._texty typu ConsentTexts.

**Postup:** Start ConsentTexts.empty, závěr GET jej celý nahradí; chyba také vede k empty.

**Vedlejší účinky:** Zápis či inicializace: _nactiTexty success/fallback. Samotná deklarace není síťová operace.

**Chyby a meze:** Hash může být null a verze účelu může použít globální fallback.

**Volající a návaznosti:** Čtení: Texty základního i cyklického účelu, katalog a brány.

**Čas a souběh:** Texty se při načítání nemění atomicky s příznaky již zaškrtnutých checkboxů.

### FIELD-a8962f736c1c1014

```dart
bool _chkSouhlas = false;
```

**Účel:** Uchová místní potvrzení základního textu.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chkSouhlas typu bool.

**Postup:** Start false, změna checkboxu v??false.

**Vedlejší účinky:** Zápis či inicializace: Souhlasový onChanged/setState. Samotná deklarace není síťová operace.

**Chyby a meze:** Samotná true ještě není serverový grant.

**Volající a návaznosti:** Čtení: _lzeZapnout a hodnota checkboxu.

**Čas a souběh:** Při opakovaném načtení textů se automaticky neresetuje.

### FIELD-adddb9e1a9782cee

```dart
bool _chkDospely = false;
```

**Účel:** Uchová místní čestné potvrzení dospělosti a vlastních dat.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chkDospely typu bool.

**Postup:** Start false, checkbox v??false.

**Vedlejší účinky:** Zápis či inicializace: Druhý souhlasový callback. Samotná deklarace není síťová operace.

**Chyby a meze:** Není ověřením věku podle dokladu či profilu.

**Volající a návaznosti:** Čtení: _lzeZapnout a render.

**Čas a souběh:** Příznak platí pro State, ne samostatnou serverovou autentizaci.

### FIELD-17077a50e376e8c6

```dart
bool _zapinam = false;
```

**Účel:** Blokuje některé ovládání při posloupnosti zapnutí.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._zapinam typu bool.

**Postup:** Start false, před grant true, lokální úspěch/chyba false.

**Vedlejší účinky:** Zápis či inicializace: _zapnout a jeho closure. Samotná deklarace není síťová operace.

**Chyby a meze:** Nepokrývá systémový odchod, účet ani všechny serverové účinky.

**Volající a návaznosti:** Čtení: Checkboxy, _lzeZapnout a tlačítko Zpět souhlasu.

**Čas a souběh:** Je místním příznakem, nikoli distribuovaným lockem.

### FIELD-00bf6a5836802b99

```dart
String? _chybaZapnuti;
```

**Účel:** Uchová chybu hlavní posloupnosti zapnutí.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chybaZapnuti typu String?.

**Postup:** Před operací null, vnější catch strojový důvod.

**Vedlejší účinky:** Zápis či inicializace: _zapnout start/catch. Samotná deklarace není síťová operace.

**Chyby a meze:** Nevypovídá o rollback dříve provedeného grant nebo enable.

**Volající a návaznosti:** Čtení: _krokSouhlas.

**Čas a souběh:** Nejistý stav se ověřuje novým načtením, ne samotným textem chyby.

### FIELD-391b5eb4749b2333

```dart
DonationEnableResult? _vysledek;
```

**Účel:** Uchová celý výsledek enable.

**Vstupy:** Deklarovaný typ DonationEnableResult?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._vysledek typu DonationEnableResult?.

**Postup:** Start null, úspěšný závěr uloží v.

**Vedlejší účinky:** Zápis či inicializace: _zapnout success. Samotná deklarace není síťová operace.

**Chyby a meze:** Může stále obsahovat revocationCode i po _kod=null.

**Volající a návaznosti:** Čtení: Odvolací kód, Hotovo a návratový bool při odchodu.

**Čas a souběh:** Zůstává v RAM State do jeho zániku; nulování jiné reference jej nevymaže.

### FIELD-434c42f2791851f8

```dart
/// ⭐ Kód drží JEN krok 6. Po „Pokračovat" se z obrazovky zahodí; kopie
  /// zůstává v zabezpečeném úložišti telefonu (uloženo automaticky).
  String? _kod;
```

**Účel:** Určuje právě zobrazovaný text odvolacího kódu.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._kod typu String?.

**Postup:** Start null, enable v.revocationCode; Pokračovat či potvrzený odchod null.

**Vedlejší účinky:** Zápis či inicializace: _zapnout success, _poOdchodu a kódové Pokračovat. Samotná deklarace není síťová operace.

**Chyby a meze:** Null zde není výmaz modelu ani trezoru, neprokazuje neexistenci serverové kopie.

**Volající a návaznosti:** Čtení: _krokKod a podmínka varování.

**Čas a souběh:** Není fyzickým nulováním paměti.

### FIELD-ea2030cd98539b18

```dart
bool _kodUlozen = false;
```

**Účel:** Pamatuje úspěch prvního automatického uložení.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._kodUlozen typu bool.

**Postup:** Start false, kod!=null&&await uloz(kod).

**Vedlejší účinky:** Zápis či inicializace: _zapnout success. Samotná deklarace není síťová operace.

**Chyby a meze:** Ruční retry karty jej neaktualizuje.

**Volající a návaznosti:** Čtení: Odchodové varování a počáteční uzUlozeno karty.

**Čas a souběh:** Může být zastaralý vůči skutečně později uloženému kódu.

### FIELD-7454377be5144d54

```dart
bool _vytvarim = false;
```

**Účel:** Indikuje lokální čekání na žádost o přípravu.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._vytvarim typu bool.

**Postup:** Start false, před build true, catch false.

**Vedlejší účinky:** Zápis či inicializace: _vytvoritHned. Samotná deklarace není síťová operace.

**Chyby a meze:** Úspěch končí navigací, neposkytuje polling hotového souboru.

**Volající a návaznosti:** Čtení: Tlačítko Vytvořit balíček hned.

**Čas a souběh:** Nejde o serverový package status.

### FIELD-48fb52f2939d2118

```dart
String? _chybaVytvoreni;
```

**Účel:** Uchová důvod neúspěšné přípravy z Hotovo.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chybaVytvoreni typu String?.

**Postup:** Před build null, catch kodDuvodu().

**Vedlejší účinky:** Zápis či inicializace: _vytvoritHned start/catch. Samotná deklarace není síťová operace.

**Chyby a meze:** Není potvrzením, že se na serveru nevytvořilo nic.

**Volající a návaznosti:** Čtení: _krokHotovo.

**Čas a souběh:** Bez pořadového čísla jobu.

### FIELD-075abc1497201e53

```dart
bool _kontakt = false;
```

**Účel:** Uchová místní volbu připojit kontaktní e-mail.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._kontakt typu bool.

**Postup:** Start false, GET settings.contactOptIn??false, callback v.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav a onKontakt. Samotná deklarace není síťová operace.

**Chyby a meze:** Vypnutí obou voleb může PUT vynechat a dřívější true ponechat.

**Volající a návaznosti:** Čtení: KontaktVolby, emailOk a optional PUT.

**Čas a souběh:** Rozpracovaná volba není okamžitý serverový zápis.

### FIELD-c410aad8fccef6cc

```dart
String _email = '';
```

**Účel:** Uchová rozepsaný nebo obnovený e-mail.

**Vstupy:** Deklarovaný typ String; initializer ve zdroji: ''.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._email typu String.

**Postup:** Start prázdný řetězec, GET contactEmail??prázdný, onEmail bez trim.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav a onEmail. Samotná deklarace není síťová operace.

**Chyby a meze:** Frontend nepoužívá serverový limit délky; adresa může později skončit 422.

**Volající a návaznosti:** Čtení: KontaktVolby, validace a putSettings.

**Čas a souběh:** Při vypnutí kontaktu zůstává text v místním State.

### FIELD-8f7dc44211a9c59a

```dart
bool _domacnost = false;
```

**Účel:** Uchová místní volbu společného označení domácnosti.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._domacnost typu bool.

**Postup:** Start false, GET shareHousehold??false, callback v.

**Vedlejší účinky:** Zápis či inicializace: _nactiStav a onDomacnost. Samotná deklarace není síťová operace.

**Chyby a meze:** False bez jiné true volby nemusí odejít na server.

**Volající a návaznosti:** Čtení: KontaktVolby a podmíněné putSettings.

**Čas a souběh:** Tato volba sama neodstraní již předaný identifikátor ze starších balíčků.

### FIELD-2748b3b856158ebf

```dart
String? _chybaVoleb;
```

**Účel:** Uchová chybu následného ukládání kontaktu/domácnosti.

**Vstupy:** Deklarovaný typ String?; nullable instanční pole bez initializeru začíná jako null. Konstruktor stránky do tohoto pole hodnotu nepřebírá.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._chybaVoleb typu String?.

**Postup:** Start null, optional catch kodDuvodu(noveRozhrani:true), success projekce do State.

**Vedlejší účinky:** Zápis či inicializace: pole začíná jako null; závěrečný úspěšný setState v _zapnout přiřadí lokální chybaVoleb z vnitřního catch. Catch sám mění místní proměnnou, ne toto pole.

**Chyby a meze:** Darování zůstalo zapnuté; chyba se na kódovém kroku ještě nezobrazuje.

**Volající a návaznosti:** Čtení: _krokHotovo.

**Čas a souběh:** Po opuštění před Hotovo ji člověk nemusí vidět.

### FIELD-0eb84511d19351da

```dart
bool _cyklusSouhlas = false;
```

**Účel:** Pamatuje kladné potvrzení samostatného cyklického textu v tomto průvodci.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _DarovaniPruvodcePageState._cyklusSouhlas typu bool.

**Postup:** Start false, návrat podstránky true jej nastaví, vypnutí cycle resetuje.

**Vedlejší účinky:** Zápis či inicializace: _zmenKategorii. Samotná deklarace není síťová operace.

**Chyby a meze:** Nenahrazuje serverové ma_souhlas_cyklu ani jeho fail-closed bránu.

**Volající a návaznosti:** Čtení: _zapnout při rozhodnutí grant cycle.

**Čas a souběh:** Je místní a není svázán s vlastní verzí/hash snapshotem polem.

