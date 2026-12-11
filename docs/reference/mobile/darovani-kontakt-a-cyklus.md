# Kontakt a samostatný cyklický souhlas: úplná reference

[Uživatelský průchod](../../uzivatel/darovani-pruvodce.md) · [Technický tok](../../technika/darovani-pruvodce-kontakt-cyklus.md) · [Přehled darování](../../uzivatel/darovani-dat.md)

Každá definice a anonymní role má vlastní kartu s osmi významovými poli. Pole tříd jsou doplňkové kontrakty; nejsou dalšími funkcemi. Rozsahy a prototypy odpovídají nyní přečtenému zdroji. Jde o statické ověření bez vlastního telefonního nebo síťového průchodu.

## SYMBOL-43cf3e16b075e43f

`KontaktVolby`

```dart
class KontaktVolby extends StatelessWidget
```

Zdroj: `mobile/lib/presentation/pages/darovani/widgets/kontakt_volby.dart`, deklarace 12–94; SHA-256 `6fef265cf06351cfb29f37784e295abc5f212314af51721fa5f6150e6f8f309a`.

**Účel:** Zobrazuje dobrovolný kontakt a příslušnost k domácnosti.

**Vstupy:** Devět hodnot a callbacků, key a lokalizovaný kontext.

**Výstup:** StatelessWidget bez vlastního serverového stavu.

**Postup:** Sestaví jen podporované přepínače a při kontaktu i e-mail; validaci vystaví statickou emailOk.

**Vedlejší účinky:** Konstrukce sama nevolá síť ani nic neukládá.

**Chyby a meze:** Neznámá podpora skrývá ovládání; rodič odpovídá za skutečné uložení.

**Volající a návaznosti:** Průvodce _krokKategorie a editor hlavní DarovaniPage.

**Čas a souběh:** Nemá vlastní State; initialValue e-mailového pole se nesmí zaměnit za průběžně řízený controller.

## SYMBOL-34278b3b308c4f88

`KontaktVolby.new`

```dart
const KontaktVolby({
    super.key,
    required this.ukazKontakt,
    required this.ukazDomacnost,
    required this.kontakt,
    required this.email,
    required this.domacnost,
    required this.onKontakt,
    required this.onEmail,
    required this.onDomacnost,
    this.povoleno = true,
  })
```

Zdroj: `mobile/lib/presentation/pages/darovani/widgets/kontakt_volby.dart`, deklarace 13–24; SHA-256 `6fef265cf06351cfb29f37784e295abc5f212314af51721fa5f6150e6f8f309a`.

**Účel:** Přiřadí konfiguraci společného kontaktního widgetu.

**Vstupy:** Povinná podpora, aktuální hodnoty a tři ValueChanged callbacky; povoleno má default true.

**Výstup:** Konstantně konstruovatelný KontaktVolby.

**Postup:** Předá key a přiřadí devět finálních polí.

**Vedlejší účinky:** Žádné ukládání ani automatické přepnutí opt-in.

**Chyby a meze:** Předané false zůstane false; default true se týká pouze ovladatelnosti.

**Volající a návaznosti:** _krokKategorie průvodce a _ZmenaNastaveniPage v navazujícím scope.

**Čas a souběh:** Každý rodičovský rebuild může dodat novou konfiguraci, vlastní e-mailový FormField však používá initialValue.

## SYMBOL-2fa381e616ae967e

`KontaktVolby.emailOk`

```dart
static bool emailOk({required bool kontakt, required String email})
```

Zdroj: `mobile/lib/presentation/pages/darovani/widgets/kontakt_volby.dart`, deklarace 37–38; SHA-256 `6fef265cf06351cfb29f37784e295abc5f212314af51721fa5f6150e6f8f309a`.

**Účel:** Ověří podmínku povinné syntakticky přijatelné adresy při kontaktu.

**Vstupy:** required bool kontakt a required String email.

**Výstup:** bool splnění místní syntaktické e-mailové brány.

**Postup:** Vrátí !kontakt||jePlatnyEmail(email); při false kontaktu druhou část díky zkrácení nevyhodnocuje.

**Vedlejší účinky:** Čistý místní výpočet bez ověření schránky.

**Chyby a meze:** Kontakt=true s prázdnou či regexem odmítnutou adresou vrací false. Server má navíc limit délky a jiný regex.

**Volající a návaznosti:** _emailOk průvodce a brána ukládání editoru.

**Čas a souběh:** Bez asynchronního ověřování; true není slib serverového úspěchu.

## SYMBOL-350c4eedd34c2d82

`KontaktVolby.build`

```dart
Widget build(BuildContext context)
```

Zdroj: `mobile/lib/presentation/pages/darovani/widgets/kontakt_volby.dart`, deklarace 41–93; SHA-256 `6fef265cf06351cfb29f37784e295abc5f212314af51721fa5f6150e6f8f309a`.

**Účel:** Sestaví kontaktní prvky a jejich srozumitelná upozornění.

**Vstupy:** Konfigurace widgetu, context, l10n a theme.

**Výstup:** SizedBox.shrink nebo Column s přepínači a e-mailovým polem.

**Postup:** Bez obou podpor skončí; odvodí spatny/prazdny, zobrazí kontakt s varováním, při true adresu, případně domácnost.

**Vedlejší účinky:** Pouze render; onChanged předává rodičovské callbacky.

**Chyby a meze:** povoleno=false zakáže přepínače a pole. Chybový text nevolá server a neurčuje důvěryhodnost správce.

**Volající a návaznosti:** Flutter při sestavení KontaktVolby.

**Čas a souběh:** E-mail má initialValue; vlastní State FormField může žít přes rebuild. Zapnutí není serverově potvrzené v okamžiku přepnutí.

## SYMBOL-d520692b993118e9

`SouhlasCyklusPage`

```dart
class SouhlasCyklusPage extends StatefulWidget
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 14–21; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Poskytuje samostatné potvrzení citlivé kategorie cyklu.

**Vstupy:** Nullable ConsentTextEntry text a key.

**Výstup:** StatefulWidget SouhlasCyklusPage s výsledkem navigace bool?.

**Postup:** Uchová předaný text a vytvoří State s neoznačeným checkboxem.

**Vedlejší účinky:** Konstrukce neuděluje souhlas ani nevolá API.

**Chyby a meze:** Null text je podporovaný chybový stav s vysvětlením.

**Volající a návaznosti:** MaterialPageRoute builder v _zmenKategorii; statické widgetové testy.

**Čas a souběh:** Vrácené true je místní potvrzení; serverový grant přijde až v závěrečném _zapnout.

## SYMBOL-f2c83bfe488ff904

`SouhlasCyklusPage.new`

```dart
const SouhlasCyklusPage({super.key, required this.text})
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 15–15; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Předá konkrétní znění cyklického souhlasu na stránku.

**Vstupy:** required ConsentTextEntry? text a key; required připouští hodnotu null.

**Výstup:** Konstantně konstruovatelná SouhlasCyklusPage.

**Postup:** Přiřadí finální text a předá key nadřazené třídě.

**Vedlejší účinky:** Žádné načítání textu ani ukládání potvrzení.

**Chyby a meze:** Chybějící text nelze opravit samotným konstruktorem.

**Volající a návaznosti:** Builder podstránky v průvodci a test chybějícího textu.

**Čas a souběh:** Předaná reference reprezentuje znění pro tuto konfiguraci, není dokladem současné serverové verze.

## SYMBOL-bc65cc74d113bf50

`SouhlasCyklusPage.createState`

```dart
State<SouhlasCyklusPage> createState()
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 20–20; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Vytvoří místní stav potvrzení cyklu.

**Vstupy:** Životní cyklus Flutteru; bez argumentů.

**Výstup:** `State<SouhlasCyklusPage>` jako nová _SouhlasCyklusPageState.

**Postup:** Vrátí novou instanci State.

**Vedlejší účinky:** Bez HTTP a platformního úložiště.

**Chyby a meze:** Nemá vlastní výjimkový převod.

**Volající a návaznosti:** Flutter pro SouhlasCyklusPage.

**Čas a souběh:** Každý nový State začíná s _chk=false; dřívější návštěva nezaškrtává nové potvrzení.

## SYMBOL-ab4b63a354f1d761

`_SouhlasCyklusPageState`

```dart
class _SouhlasCyklusPageState extends State<SouhlasCyklusPage>
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 23–80; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Drží pouze místní checkbox cyklického souhlasu.

**Vstupy:** Widget.text a uživatelské změny checkboxu.

**Výstup:** Obrazovka se zněním nebo chybou a výsledkem true/false/null.

**Postup:** _chk začíná false; build povolí potvrzení jen při textu a zaškrtnutí.

**Vedlejší účinky:** Navigační pop v akcích; třída sama neuděluje serverový účel.

**Chyby a meze:** Nemá vlastní načtení ani opakování textu.

**Volající a návaznosti:** SouhlasCyklusPage.createState a Flutter.

**Čas a souběh:** Čas potvrzení zde není serverově zaznamenán; rodič později samostatně provede grant.

## SYMBOL-009d095e64e5e9b3

`_SouhlasCyklusPageState.build`

```dart
Widget build(BuildContext context)
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 27–79; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Zobrazí úplný předaný text cyklu a bránu potvrzení.

**Vstupy:** BuildContext, l10n, widget.text a _chk.

**Výstup:** Scaffold s ListView a dolními tlačítky.

**Postup:** Při null ukáže chybu; jinak nadpis, tělo a checkbox. Zpět vrací false, potvrzení je aktivní jen text!=null&&_chk.

**Vedlejší účinky:** Render a navigační callbacky.

**Chyby a meze:** Systémové Zpět může vrátit null; žádný grant ani síťová náprava se zde neprovádí.

**Volající a návaznosti:** Flutter rebuild _SouhlasCyklusPageState.

**Čas a souběh:** Stav potvrzení žije pouze na podstránce; návrat true rodič přijímá až po mounted kontrole.

## SYMBOL-ee35d22c2ed957f1

`_SouhlasCyklusPageState.build.@onChanged:1`

```dart
(v)
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 49–49; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Přijme změnu checkboxu cyklického souhlasu.

**Vstupy:** Hodnota v typu bool? z cyklického checkboxu; null se vyloží jako false.

**Výstup:** void; nové potvrzení cyklu zapíše vnořený setState.

**Postup:** Zavolá setState s _chk=v??false.

**Vedlejší účinky:** Rebuild povolení potvrzovacího tlačítka.

**Chyby a meze:** Callback existuje jen ve větvi s textem.

**Volající a návaznosti:** CheckboxListTile f9_cyklus_chk.

**Čas a souběh:** Synchronní místní volba; neprovádí serverový záznam.

## SYMBOL-63c1a2881de82447

`_SouhlasCyklusPageState.build.@onChanged:1.@setState:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 49–49; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Uloží místní checkbox cyklu.

**Vstupy:** Zachycené bool? v.

**Výstup:** void; _chk=v??false.

**Postup:** Null převede na false a přiřadí.

**Vedlejší účinky:** Pouze změna State.

**Chyby a meze:** Neověřuje verzi ani hash textu.

**Volající a návaznosti:** Vnořený setState v build.onChanged.

**Čas a souběh:** Platí do zániku State, nic se nezapisuje do zabezpečeného úložiště.

## SYMBOL-4f61978a2c4a688c

`_SouhlasCyklusPageState.build.@onPressed:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 63–63; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Vrátí se bez kladného potvrzení cyklu.

**Vstupy:** Context podstránky.

**Výstup:** void; pop(false).

**Postup:** Navigator.of(context).pop(false).

**Vedlejší účinky:** Zavře samostatnou stránku.

**Chyby a meze:** Rodič false nepovažuje za zapnutí cycle; jiné dřívější souhlasy na serveru tím nejsou odvolané.

**Volající a návaznosti:** TextButton f9_cyklus_zpet.

**Čas a souběh:** Synchronní návrat; nový lokální průvodce nechá cycle vypnutý.

## SYMBOL-069c0f6e65cf7ff6

`_SouhlasCyklusPageState.build.@callback:1`

```dart
()
```

Zdroj: `mobile/lib/presentation/pages/darovani/souhlas_cyklus_page.dart`, deklarace 70–70; SHA-256 `e861c08bed03a751f2f5b4bb72c65d6c8f058230ffbe34035a6e587421c76fe0`.

**Účel:** Vrátí kladné místní potvrzení znění cyklu.

**Vstupy:** Context; v okamžiku sestavení text!=null a _chk=true.

**Výstup:** void; pop(true).

**Postup:** Vrátí true přes Navigator.

**Vedlejší účinky:** Zavře podstránku; parent poté aktualizuje výběr.

**Chyby a meze:** Samo neuděluje serverový souhlas; při chybějícím textu nebo checkboxu onPressed=null.

**Volající a návaznosti:** FilledButton f9_cyklus_souhlasim.

**Čas a souběh:** Mezi návratem a pozdějším grant existují další kroky a možné chyby; nejde o atomické zapnutí exportu.

## Pole a jejich životnost

### FIELD-89257a24f8be6d33

```dart
final bool ukazKontakt;
```

**Účel:** Určuje viditelnost kontaktového přepínače.

**Vstupy:** Deklarovaný typ bool; povinný nenulový pojmenovaný parametr ukazKontakt dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.ukazKontakt typu bool.

**Postup:** Povinný bool od rodiče; průvodce používá nullable support.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor KontaktVolby. Samotná deklarace není síťová operace.

**Chyby a meze:** False skrývá prvek; neprokazuje zrušení dřívějšího serverového souhlasu.

**Volající a návaznosti:** Čtení: build v rozhodnutí o skrytí a kontaktové větvi.

**Čas a souběh:** Finální konfigurace pro aktuální rebuild.

### FIELD-ae1448122f83b6bd

```dart
final bool ukazDomacnost;
```

**Účel:** Určuje viditelnost domácnosti.

**Vstupy:** Deklarovaný typ bool; povinný nenulový pojmenovaný parametr ukazDomacnost dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.ukazDomacnost typu bool.

**Postup:** Povinný bool od rodiče.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor KontaktVolby. Samotná deklarace není síťová operace.

**Chyby a meze:** Skrytí nic nemaže na serveru.

**Volající a návaznosti:** Čtení: build pro společné skrytí a domácnost.

**Čas a souběh:** Finální konfigurace widgetu.

### FIELD-8e4432848a156696

```dart
final bool kontakt;
```

**Účel:** Předává aktuální hodnotu kontaktového přepínače.

**Vstupy:** Deklarovaný typ bool; povinný nenulový pojmenovaný parametr kontakt dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.kontakt typu bool.

**Postup:** Povinný bool kontakt.

**Vedlejší účinky:** Zápis či inicializace: Rodič při konstrukci widgetu. Samotná deklarace není síťová operace.

**Chyby a meze:** Není místní kopií serverového potvrzení v tomto StatelessWidget.

**Volající a návaznosti:** Čtení: build, spatny/prazdny a zobrazení e-mailu.

**Čas a souběh:** Nová konfigurace z rodiče se projeví rebuildem.

### FIELD-d98f004359143438

```dart
final String email;
```

**Účel:** Předává počáteční adresu textovému poli a validaci.

**Vstupy:** Deklarovaný typ String; povinný nenulový pojmenovaný parametr email dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.email typu String.

**Postup:** Povinný String email.

**Vedlejší účinky:** Zápis či inicializace: Rodič při konstrukci. Samotná deklarace není síťová operace.

**Chyby a meze:** initialValue není controller; cizí změna vstupu se nesmí bez ověření vydávat za přepsání již živého pole.

**Volající a návaznosti:** Čtení: build a initialValue TextFormField.

**Čas a souběh:** Pole má vlastní životnost FormField State v podstromu.

### FIELD-07ad4d35320a9cf7

```dart
final bool domacnost;
```

**Účel:** Předává aktuální bool domácnosti.

**Vstupy:** Deklarovaný typ bool; povinný nenulový pojmenovaný parametr domacnost dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.domacnost typu bool.

**Postup:** Povinný bool domacnost.

**Vedlejší účinky:** Zápis či inicializace: Rodič při konstrukci. Samotná deklarace není síťová operace.

**Chyby a meze:** Samotný render true neposílá identifikátor do exportu.

**Volající a návaznosti:** Čtení: SwitchListTile.value.

**Čas a souběh:** Finální hodnota aktuální konfigurace.

### FIELD-9fe3d9f89293f90f

```dart
final ValueChanged<bool> onKontakt;
```

**Účel:** Předává změnu kontaktu rodiči.

**Vstupy:** Deklarovaný typ `ValueChanged<bool>`; povinný nenulový pojmenovaný parametr onKontakt dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.onKontakt typu `ValueChanged<bool>`.

**Postup:** Build předá funkci kontaktovému SwitchListTile.onChanged jen při povoleno=true; při false předá null. Skutečnou místní změnu obsluhuje rodič.

**Vedlejší účinky:** Zápis či inicializace: Rodič do konstruktoru. Samotná deklarace není síťová operace.

**Chyby a meze:** Při povoleno=false se na ovládání předá null.

**Volající a návaznosti:** Čtení: SwitchListTile.onChanged při povoleno.

**Čas a souběh:** Field callback sám není nová funkční definice; vlastní closure má samostatnou kartu rodiče.

### FIELD-7e8e2ad49854d95b

```dart
final ValueChanged<String> onEmail;
```

**Účel:** Předává editovaný e-mail rodiči.

**Vstupy:** Deklarovaný typ `ValueChanged<String>`; povinný nenulový pojmenovaný parametr onEmail dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.onEmail typu `ValueChanged<String>`.

**Postup:** Build předá funkci do TextFormField.onChanged ve viditelné kontaktové větvi. Pole je při !povoleno zakázané; textovou změnu uchovává rodič.

**Vedlejší účinky:** Zápis či inicializace: Rodič do konstruktoru. Samotná deklarace není síťová operace.

**Chyby a meze:** Zakázané pole nevyvolává běžnou editaci; callback nedokládá serverový zápis.

**Volající a návaznosti:** Čtení: TextFormField.onChanged.

**Čas a souběh:** Přijímá postupné uživatelské změny, ne transakční uložení.

### FIELD-5f5822421aa9abd6

```dart
final ValueChanged<bool> onDomacnost;
```

**Účel:** Předává přepnutí domácnosti rodiči.

**Vstupy:** Deklarovaný typ `ValueChanged<bool>`; povinný nenulový pojmenovaný parametr onDomacnost dodává rodič konstruktoru KontaktVolby. Žádný implicitní null ani výchozí výraz pole se nepoužije.

**Výstup:** Hodnota pole KontaktVolby.onDomacnost typu `ValueChanged<bool>`.

**Postup:** Build předá funkci domácnostnímu SwitchListTile.onChanged jen při povoleno=true; při false předá null. Widget sám serverové nastavení nemění.

**Vedlejší účinky:** Zápis či inicializace: Rodič do konstruktoru. Samotná deklarace není síťová operace.

**Chyby a meze:** Nedělá vlastní síťové volání.

**Volající a návaznosti:** Čtení: SwitchListTile.onChanged při povoleno.

**Čas a souběh:** Funkční reference není počítána podruhé jako raw definice.

### FIELD-a884f6194b65e538

```dart
final bool povoleno;
```

**Účel:** Určuje ovladatelnost společného widgetu.

**Vstupy:** Deklarovaný typ bool; nepovinný pojmenovaný parametr povoleno má v konstruktoru výchozí hodnotu true. Pole nemá implicitní null.

**Výstup:** Hodnota pole KontaktVolby.povoleno typu bool.

**Postup:** bool povoleno, konstruktor implicitně true.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor KontaktVolby. Samotná deklarace není síťová operace.

**Chyby a meze:** Není autentizační či souhlasové oprávnění.

**Volající a návaznosti:** Čtení: Přepínače onChanged a TextFormField.enabled.

**Čas a souběh:** Změna ovládání je projekcí rodičovského busy při rebuild.

### FIELD-a902886344b5e57b

```dart
final ConsentTextEntry? text;
```

**Účel:** Nese konkrétní nullable znění samostatného cyklického souhlasu.

**Vstupy:** Deklarovaný typ ConsentTextEntry?; povinný pojmenovaný parametr text musí být výslovně předán a smí mít hodnotu null. Nejde o vynechaný parametr s implicitním defaultem.

**Výstup:** Hodnota pole SouhlasCyklusPage.text typu ConsentTextEntry?.

**Postup:** required ConsentTextEntry?; required neznamená non-null.

**Vedlejší účinky:** Zápis či inicializace: Konstruktor SouhlasCyklusPage. Samotná deklarace není síťová operace.

**Chyby a meze:** Null ukáže vysvětlení a zakáže potvrzení, bez vlastního retry.

**Volající a návaznosti:** Čtení: build State pro znění a podmínku potvrzení.

**Čas a souběh:** Finální reference konfigurace, nikoli samostatně načítaný serverový stav.

### FIELD-f35bdae554ce69e3

```dart
bool _chk = false;
```

**Účel:** Uchová místní checkbox podstránky cyklu.

**Vstupy:** Deklarovaný typ bool; initializer ve zdroji: false.

**Výstup:** Hodnota pole _SouhlasCyklusPageState._chk typu bool.

**Postup:** Start false, onChanged nastaví v??false.

**Vedlejší účinky:** Zápis či inicializace: Vnořený setState podstránky. Samotná deklarace není síťová operace.

**Chyby a meze:** True samotné není serverový grant.

**Volající a návaznosti:** Čtení: Checkbox a aktivace potvrzovacího tlačítka.

**Čas a souběh:** Nový State začíná vždy nepotvrzený; po pop se místní hodnota dále nepoužívá.

