# Hlavní stránka a změna nastavení darování

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Tato reference popisuje 85 jednotlivých definic a 21 doplňkových polí. Aktuální stavová/dokumentová delta má vlastní čtyřsouborový zdrojový snímek a jediný nový pasivní syntax AST. Původní ID se zachovávají podle události a těla; pole se nepřičítají jako funkce. Nesouvisející přijaté karty mají své původní důkazy. [Stav a dokumenty](../../technika/darovani-dat-obrazovky-a-dokumenty.md) · [Dostupnost vydání](../../zmeny/vydani.md).

**Změna z 13. 11. 2026 (commit `f438c1f66`, od vydaného APK 1.46.1+61).** Odeslaný balíček (stav `sent`) už na kartě nemá tlačítka Náhled, Stáhnout a sdílet ani Smazat. Datová karta místo nich ukáže větu „Balíček je ve schránce výzkumu. Z vašeho serveru se po odeslání smazal, proto ho už nejde zobrazit ani stáhnout.“ Getter `DonationPackage.jeKeStazeni` vrací od téhož commitu true jen pro `ready`. Období balíčku ukazuje nová funkce [`_datumObdobi`](#symbol-2f0a3da1142ecc5f) jen jako datum místo celého časového údaje ze serveru. Karty `_BalicekKarta`, `_BalicekKarta.build` a jeho tří callbacků popisují stav od revize `f438c1f66` (zdroj na HEAD shodný). Definice, které commit posunul nebo přeformátoval, mají novou polohu a SHA-256 `0067d570cc73…`; ostatní zůstávají beze změny a citují SHA-256 `a34335f85119…` předchozí revize. Změnu obsahují vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`; `darovani_page.dart` i `donation_models.dart` jsou v něm shodné s `f438c1f66` a v revizi `7b0b6e029` APK 1.46.2+62, u majitele nainstalovaného 17. 11. 2026, se nezměnily). Starší APK 1.46.0+60 (zdroj `2aef011b2`) má dřívější chování: u odeslaného balíčku nabídne Náhled, Stáhnout a sdílet i Smazat. Test změny popisuje [reference testů](darovani-dat-testy.md#symbol-26402259fa5b3e85).

- [Datové modely a REST klient darování](darovani-dat-modely-a-api.md)
- [Řízení stavu a trezor odvolacího kódu](darovani-dat-rizeni.md)
- [Sedmikrokový průvodce darováním](darovani-dat-pruvodce.md)
- [Texty, kategorie a karta odvolacího kódu](darovani-dat-komponenty.md)
- [Zdrojové testy mobilního darování](darovani-dat-testy.md)

## Jednotlivé definice

<a id="symbol-9488cff9e058a485"></a>

### `DarovaniPage`

**ID:** `SYMBOL-9488cff9e058a485` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:16–43`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class DarovaniPage extends StatelessWidget
```

**Účel:** Vstupní stránka darování s vlastním řadičem.

**Vstupy:** Nepovinná továrna Cubitu.

**Výstup:** BlocProvider s _DarovaniView.

**Postup:** Řadič vybere z továrny nebo z getIt klienta a spustí nacti.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Továrna je i testovací šev; není zdrojem skutečných dat.

**Volající a návaznosti:** GoRoute /donation a navigace z Nastavení/Souhlasů.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-0181a533348c3dd3"></a>

### `DarovaniPage.new`

**ID:** `SYMBOL-0181a533348c3dd3` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:23–23`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const DarovaniPage({super.key, this.vytvorCubit})
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** key a vytvorCubit?.

**Výstup:** DarovaniPage.

**Postup:** Uloží volitelnou továrnu.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** Router a zdrojové testy.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-b711fe5a110a8516"></a>

### `DarovaniPage.build`

**ID:** `SYMBOL-b711fe5a110a8516` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:31–42`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Připojí řadič stránky k podstromu.

**Vstupy:** BuildContext a volitelná továrna.

**Výstup:** Widget.

**Postup:** Vrátí BlocProvider.create a const _DarovaniView.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Načítání je spuštěno bez await při vytvoření řadiče.

**Volající a návaznosti:** Flutter při otevření /donation.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-5a010d11316b4343"></a>

### `DarovaniPage.build.@create:1`

**ID:** `SYMBOL-5a010d11316b4343` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:34–39`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(_)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.vytvori-a-zacne-nacitat-radic`. **Vyložený funkční typ:** DarovaniCubit Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vytvoří a začne načítat řadič.

**Vstupy:** Ignorovaný parametr providera; vytvorCubit nebo getIt DonationApiClient.

**Výstup:** DarovaniCubit.

**Postup:** Vytvoří c, zavolá c.nacti a ihned vrátí c.

**Vedlejší účinky:** Zahájí HTTP načítání.

**Chyby a meze:** Nevyčkává výsledek; chyba načtení patří do stavu Cubitu.

**Volající a návaznosti:** BlocProvider.create.

**Čas a souběh:** Provider vlastní uzavření; rozběhnuté IO tím není rušeno.

<a id="symbol-3f9942cc2ef1f355"></a>

### `_DarovaniView`

**ID:** `SYMBOL-3f9942cc2ef1f355` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:45–87`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _DarovaniView extends StatelessWidget
```

**Účel:** Rozhoduje mezi prvním načítáním, chybou a obsahem.

**Vstupy:** DarovaniState přes BlocBuilder.

**Výstup:** Scaffold.

**Postup:** Toolbar má Dokumenty a Obnovit nezávisle na stavu. Spinner jen při nacitani a null status; chyba při faze chyba nebo null status, jinak _Obsah.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Starý obsah může být vidět při další obnově.

**Volající a návaznosti:** DarovaniPage child.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-231e3f7b4e8e193d"></a>

### `_DarovaniView.new`

**ID:** `SYMBOL-231e3f7b4e8e193d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:46–46`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _DarovaniView()
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** Bez vlastních parametrů.

**Výstup:** _DarovaniView.

**Postup:** Const konstrukce.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** DarovaniPage.build.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-9357ba2435f40221"></a>

### `_DarovaniView.build`

**ID:** `SYMBOL-9357ba2435f40221` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:48–86`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví nadpis, Dokumenty, Obnovit a stavové tělo stránky.

**Vstupy:** BuildContext.

**Výstup:** Widget.

**Postup:** AppBar s oběma akcemi a BlocBuilder nad DarovaniCubit; dokumenty dostanou totožný cubit.api.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Dokumenty i Obnovit jsou bez state.pracuje brány; načtení a jiné akce se mohou překrývat.

**Volající a návaznosti:** Flutter rebuild.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-13df496d36c4c820"></a>

### `_DarovaniView.build.@onPressed:1`

**ID:** `SYMBOL-13df496d36c4c820` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:70–70`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_DarovaniView.build.@onPressed:2`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.obnovi-stranku-z-horni-listy`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Obnoví stránku z horní lišty.

**Vstupy:** Aktuální context.read Cubit.

**Výstup:** Future nacti.

**Postup:** Přímé volání nacti.

**Vedlejší účinky:** Dvě čtení API a trezor podle Cubitu.

**Chyby a meze:** Není opatřeno busy guardem.

**Volající a návaznosti:** IconButton f9_obnovit.

**Čas a souběh:** Souběžné stisky mohou vyvolat více načtení.

<a id="symbol-68a7f6c9c42f1bc5"></a>

### `_DarovaniView.build.@builder:1`

**ID:** `SYMBOL-68a7f6c9c42f1bc5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:75–83`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(context, state)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.vybere-telo-podle-aktualniho-ridiciho-stavu`. **Vyložený funkční typ:** Widget Function(BuildContext, DarovaniState). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vybere tělo podle aktuálního řídicího stavu.

**Vstupy:** context a DarovaniState state.

**Výstup:** Widget.

**Postup:** Vrátí Center spinner, _Chyba nebo _Obsah; dvě podmínky odlišují prvotní loading a chybu, status! se použije až po null kontrole.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Při další loading fázi se starým statusem neukáže celostránkový spinner.

**Volající a návaznosti:** BlocBuilder.builder.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-81dcfc6eeda70e72"></a>

### `_Chyba`

**ID:** `SYMBOL-81dcfc6eeda70e72` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:89–109`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _Chyba extends StatelessWidget
```

**Účel:** Ukazuje důvod selhání načtení a nový pokus.

**Vstupy:** String? kod.

**Výstup:** Seznam textu a tlačítka.

**Postup:** textDuvodu překládá kód; Zkusit znovu volá nacti.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Nezobrazuje původní technickou výjimku.

**Volající a návaznosti:** Chybová větev _DarovaniView.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-48c1234e07b8ad5f"></a>

### `_Chyba.new`

**ID:** `SYMBOL-48c1234e07b8ad5f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:90–90`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _Chyba({required this.kod})
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** required kod, který může být null.

**Výstup:** _Chyba.

**Postup:** Uloží kód.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** _DarovaniView builder.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-98893c114bf59cc3"></a>

### `_Chyba.build`

**ID:** `SYMBOL-98893c114bf59cc3` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:94–108`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví chybovou zprávu a opakování načtení.

**Vstupy:** BuildContext a kod.

**Výstup:** Widget.

**Postup:** ListView s textDuvodu a OutlinedButton.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Null i neznámý kód mají fallback text.

**Volající a návaznosti:** Flutter build chyby.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-471f00d8ea70ea9a"></a>

### `_Chyba.build.@onPressed:1`

**ID:** `SYMBOL-471f00d8ea70ea9a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:103–103`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zkusi-znovu-nacist-cely-stav-darovani`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zkusí znovu načíst celý stav darování.

**Vstupy:** Cubit ze současného context.

**Výstup:** Future nacti.

**Postup:** Přímá delegace.

**Vedlejší účinky:** HTTP čtení a čtení trezoru.

**Chyby a meze:** Není oprava serverové konfigurace.

**Volající a návaznosti:** Tlačítko Zkusit znovu.

**Čas a souběh:** Bez vlastní fronty načítání.

<a id="symbol-067195b608e3780b"></a>

### `_Obsah`

**ID:** `SYMBOL-067195b608e3780b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:111–414`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _Obsah extends StatelessWidget
```

**Účel:** Zobrazuje serverový status, ovládání a seznam balíčků.

**Vstupy:** DarovaniState a nenulový DonationStatus.

**Výstup:** RefreshIndicator a ListView.

**Postup:** Rozhoduje dostupnost, zapnutí, příznak schránky, kontakt/domácnost, metadata balíčků a možnost odvolání odděleně.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Dostupnost není skutečný důkaz aktuálního ENV mimo odpověď konkrétního požadavku.

**Volající a návaznosti:** _DarovaniView úspěšná větev.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-9e1673fba33a0778"></a>

### `_Obsah.new`

**ID:** `SYMBOL-9e1673fba33a0778` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:112–112`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _Obsah({required this.state, required this.status})
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** required state a status.

**Výstup:** _Obsah.

**Postup:** Uloží oba snímky.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** _DarovaniView builder.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-6d0d81b15ecdf78c"></a>

### `_Obsah._snack`

**ID:** `SYMBOL-6d0d81b15ecdf78c` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:117–119`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
void _snack(BuildContext context, String text)
```

**Účel:** Zobrazí výsledek akce ve spodní zprávě.

**Vstupy:** BuildContext a text.

**Výstup:** Void.

**Postup:** ScaffoldMessenger.showSnackBar.

**Vedlejší účinky:** Zobrazení zprávy.

**Chyby a meze:** Sama nekontroluje context.mounted.

**Volající a návaznosti:** _pozastavit, _vytvoritTed, _odvolat.

**Čas a souběh:** Synchronní.

<a id="symbol-0327d4b3e4e46417"></a>

### `_Obsah._otevritPruvodce`

**ID:** `SYMBOL-0327d4b3e4e46417` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:121–125`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _otevritPruvodce(BuildContext context)
```

**Účel:** Otevře sedmikrokové zapnutí a po návratu obnoví stav.

**Vstupy:** BuildContext.

**Výstup:** Future\<void>.

**Postup:** Zachytí Cubit, await context.push\<bool>(cestaPruvodce), výsledek ignoruje a await cubit.nacti.

**Vedlejší účinky:** Navigace a následné HTTP čtení.

**Chyby a meze:** Po návratu neověřuje, zda Cubit mezitím nebyl uzavřen; jeho _e potlačí jen emit.

**Volající a návaznosti:** Tlačítko Zapnout.

**Čas a souběh:** Přes await drží původní Cubit, nikoli generaci účtu.

<a id="symbol-b576b625aa519515"></a>

### `_Obsah._zobrazitKod`

**ID:** `SYMBOL-b576b625aa519515` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:127–147`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _zobrazitKod(BuildContext context, AppLocalizations l10n)
```

**Účel:** Zobrazí kód z telefonu nebo vysvětlení neúspěšného čtení.

**Vstupy:** Context a lokalizace.

**Výstup:** Future\<void>.

**Postup:** Await kodZTelefonu, kontrola mounted, showDialog se SelectableText.

**Vedlejší účinky:** Čte trezor a otevírá dialog.

**Chyby a meze:** Null nerozlišuje chybějící kód a chybu trezoru; dialog zde nemá tlačítka kopírovat/sdílet.

**Volající a návaznosti:** Tlačítko Zobrazit kód.

**Čas a souběh:** Po await kontroluje existenci kontextu.

<a id="symbol-c79e325780a0adff"></a>

### `_Obsah._zobrazitKod.@builder:1`

**ID:** `SYMBOL-c79e325780a0adff` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:132–145`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.sestavi-dialog-drive-ulozeneho-kodu`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Sestaví dialog dříve uloženého kódu.

**Vstupy:** ctx a zachycený String? kod.

**Výstup:** Widget.

**Postup:** AlertDialog s monospaced SelectableText, fallbackem a Zavřít.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Kód se znovu nevyžaduje od serveru.

**Volající a návaznosti:** showDialog v _zobrazitKod.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-1939057d11f88bd9"></a>

### `_Obsah._zobrazitKod.@builder:1.@onPressed:1`

**ID:** `SYMBOL-1939057d11f88bd9` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:141–141`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(bez výsledku).

**Postup:** Popne tento dialog a vrátí bez výsledku.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Zavřít kódový dialog.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-4e18e6c9060e20ee"></a>

### `_Obsah._pozastavit`

**ID:** `SYMBOL-4e18e6c9060e20ee` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:149–154`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _pozastavit(BuildContext context, AppLocalizations l10n)
```

**Účel:** Předá pozastavení a ohlásí případnou chybu.

**Vstupy:** Context a lokalizace.

**Výstup:** Future\<void>.

**Postup:** Await cubit.pozastavit; při !jeOk a mounted zobrazí důvod.

**Vedlejší účinky:** Serverová změna přes Cubit a případný snackbar.

**Chyby a meze:** Nemá vlastní úspěšnou zprávu; pauza není odvolání.

**Volající a návaznosti:** Přepínač darování.

**Čas a souběh:** Po await pouze kontrola mounted před chybovou zprávou.

<a id="symbol-8b80ea3e53d81b5c"></a>

### `_Obsah._vytvoritTed`

**ID:** `SYMBOL-8b80ea3e53d81b5c` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:156–165`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _vytvoritTed(BuildContext context, AppLocalizations l10n)
```

**Účel:** Požádá o nový balíček a ukáže, zda požadavek prošel.

**Vstupy:** Context a lokalizace.

**Výstup:** Future\<void>.

**Postup:** Await Cubit.vytvoritTed, mounted, snackbar spuštěno nebo chyba.

**Vedlejší účinky:** API požadavek a zpráva.

**Chyby a meze:** Spuštěno neznamená ready ani odesláno.

**Volající a návaznosti:** Vytvořit nyní.

**Čas a souběh:** Samotná tvorba na serveru může pokračovat.

<a id="symbol-e571a60f0efaee53"></a>

### `_Obsah._odvolat`

**ID:** `SYMBOL-e571a60f0efaee53` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:167–202`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _odvolat(BuildContext context, AppLocalizations l10n)
```

**Účel:** Vyžádá potvrzení a zobrazí výsledek odvolání.

**Vstupy:** Context a lokalizace.

**Výstup:** Future\<void>.

**Postup:** Zachytí Cubit; await potvrzení. Při true si uloží status.dropboxConfigured??false před odvoláním, await odvolat; po mounted ověří jeOk a hodnotu a otevře _OdvolanoDialog se zachycenou schránkou.

**Vedlejší účinky:** Dialogy, serverové odvolání, místní úklid kódu.

**Chyby a meze:** Před voláním Cubitu po potvrzení nemá mounted kontrolu; UI větev neověřuje r.revoked.

**Volající a návaznosti:** Tlačítko Odvolat.

**Čas a souběh:** Potvrzení a operace jsou oddělené await; nejde o transakci s doručením zprávy příjemci.

<a id="symbol-272972a2c58e7726"></a>

### `_Obsah._odvolat.@builder:1`

**ID:** `SYMBOL-272972a2c58e7726` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:171–185`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.sestavi-vyslovne-potvrzeni-odvolani`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Sestaví výslovné potvrzení odvolání.

**Vstupy:** ctx a lokalizace.

**Výstup:** Widget.

**Postup:** AlertDialog s popisem a false/true volbou.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Pouhé otevření nic neodvolává.

**Volající a návaznosti:** showDialog\<bool> v _odvolat.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-8e54b69082dd86e8"></a>

### `_Obsah._odvolat.@builder:1.@onPressed:1`

**ID:** `SYMBOL-8e54b69082dd86e8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:176–176`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.8e54b6`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(false).

**Postup:** Popne tento dialog a vrátí false.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Zrušit odvolání.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-d31a3cfb5749d80b"></a>

### `_Obsah._odvolat.@builder:1.@onPressed:2`

**ID:** `SYMBOL-d31a3cfb5749d80b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:181–181`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.d31a3c`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(true).

**Postup:** Popne tento dialog a vrátí true.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Potvrdit odvolání.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-ce4ac00e79a8dfc5"></a>

### `_Obsah._odvolat.@builder:2`

**ID:** `SYMBOL-ce4ac00e79a8dfc5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:199–200`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.preda-dokonceny-vysledek-do-dialogu-odvolani`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Předá dokončený výsledek do dialogu odvolání.

**Vstupy:** ctx, zachycený r, Cubit a před odvoláním uložený bool schranka.

**Výstup:** Widget.

**Postup:** Vrátí _OdvolanoDialog(vysledek:r,cubit:cubit,schranka:schranka).

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Dialog nevytváří nový odvolací kód.

**Volající a návaznosti:** showDialog\<void> po úspěšném revoke.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-764ae692c948221b"></a>

### `_Obsah.build`

**ID:** `SYMBOL-764ae692c948221b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:204–413`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví dostupnost, ovládání, seznam a odvolání.

**Vstupy:** Context, state a status.

**Výstup:** Widget.

**Postup:** Nedostupné předchází Zapnuto/Vypnuto; termíny mají fallback do settings a odvolání podmínku enabled/identita/souhlas. Indikátor automatického send řídí modelové available&&enabled&&dropboxConfigured, kontakt/domácnost jen true. Každá karta dostane aktuální známou schránku.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Brány tlačítek mají vlastní dostupnost/busy podmínky. Automatický popisek není doklad denní frekvence nebo doručení; chybějící schránka není vždy zobrazena, protože větve mají další podmínky. Seznam může být prázdný po potlačené chybě načtení.

**Volající a návaznosti:** Flutter obsah stránky.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-105ae982b5c4b060"></a>

### `_Obsah.build.@onRefresh:1`

**ID:** `SYMBOL-105ae982b5c4b060` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:233–233`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.obnovi-prehled-tazenim-dolu`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Obnoví přehled tažením dolů.

**Vstupy:** Cubit z context.

**Výstup:** Future nacti pro RefreshIndicator.

**Postup:** Deleguje plné načtení.

**Vedlejší účinky:** HTTP a trezor.

**Chyby a meze:** Obnovení není odesláním balíčku.

**Volající a návaznosti:** RefreshIndicator.onRefresh.

**Čas a souběh:** Může se překrýt s horním Obnovit.

<a id="symbol-37a523ea9a01382e"></a>

### `_Obsah.build.@onPressed:1`

**ID:** `SYMBOL-37a523ea9a01382e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:330–330`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.otevre-lokalni-zobrazeni-kodu`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Otevře lokální zobrazení kódu.

**Vstupy:** context a l10n.

**Výstup:** Future _zobrazitKod.

**Postup:** Deleguje čtení trezoru.

**Vedlejší účinky:** Dialog a čtení.

**Chyby a meze:** Tlačítko existuje jen při state.kodVTelefonu, následné čtení ale může selhat.

**Volající a návaznosti:** TextButton f9_kod_zobrazit.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-8b03c38d32cf5e04"></a>

### `_Obsah.build.@callback:1`

**ID:** `SYMBOL-8b03c38d32cf5e04` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:347–347`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(_)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zpracuje-vypnuti-zapnuteho-prepinace-jako-pauzu`. **Vyložený funkční typ:** Future\<void> Function(bool), použito v onChanged. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zpracuje vypnutí zapnutého přepínače jako pauzu.

**Vstupy:** Ignorované bool; context a l10n.

**Výstup:** Future _pozastavit.

**Postup:** Přepínač má stále value:true; změna vždy volá pauzu.

**Vedlejší účinky:** API disable přes Cubit.

**Chyby a meze:** Použije !busy, ne status.available.

**Volající a návaznosti:** SwitchListTile f9_pauza.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-c761d55864930b16"></a>

### `_Obsah.build.@callback:2`

**ID:** `SYMBOL-c761d55864930b16` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:354–354`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zahaji-zapnuti-pres-pruvodce`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zahájí zapnutí přes průvodce.

**Vstupy:** context.

**Výstup:** Future _otevritPruvodce.

**Postup:** Callback se poskytne jen available&&!busy.

**Vedlejší účinky:** Navigace.

**Chyby a meze:** Průvodce znovu načítá dostupnost; toto tlačítko nic nepovolí samo.

**Volající a návaznosti:** FilledButton f9_zapnout_darovani.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-b994436fe9dd1f6a"></a>

### `_Obsah.build.@callback:3`

**ID:** `SYMBOL-b994436fe9dd1f6a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:364–364`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zahaji-okamzitou-tvorbu-na-serveru`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zahájí okamžitou tvorbu na serveru.

**Vstupy:** context a l10n.

**Výstup:** Future _vytvoritTed.

**Postup:** Callback existuje jen při enabled a available&&!busy.

**Vedlejší účinky:** API build a zpětná vazba.

**Chyby a meze:** Není potvrzením vytvořeného souboru.

**Volající a návaznosti:** OutlinedButton f9_vytvorit_ted.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-eb09e0122f35fcec"></a>

### `_Obsah.build.@callback:4`

**ID:** `SYMBOL-eb09e0122f35fcec` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:374–381`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.otevre-upravu-kategorii-a-intervalu-se-stejnym-cubitem`. **Vyložený funkční typ:** Future<void?> Function() z Navigator.push\<void>. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Otevře úpravu kategorií a intervalu se stejným Cubitem.

**Vstupy:** context a zachycený status.

**Výstup:** Navigator.push\<void>.

**Postup:** MaterialPageRoute vrátí BlocProvider.value s existujícím řadičem.

**Vedlejší účinky:** Navigace podstránky.

**Chyby a meze:** Dostupnost serveru neblokuje otevření; rozhoduje busy. Snímek statusu může zestárnout.

**Volající a návaznosti:** OutlinedButton f9_zmenit_kategorie.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-902b57be77e13ce0"></a>

### `_Obsah.build.@callback:4.@builder:1`

**ID:** `SYMBOL-902b57be77e13ce0` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:376–379`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(_)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.sdili-puvodni-radic-se-strankou-nastaveni`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Sdílí původní řadič se stránkou nastavení.

**Vstupy:** Ignorovaný route context, zachycený původní context a status.

**Výstup:** Widget.

**Postup:** BlocProvider.value + _ZmenaNastaveniPage.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Nevytváří nový Cubit ani novou načítací operaci.

**Volající a návaznosti:** MaterialPageRoute.builder úpravy nastavení.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-f881460a74e900fe"></a>

### `_Obsah.build.@callback:5`

**ID:** `SYMBOL-f881460a74e900fe` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:405–405`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.otevre-potvrzeni-odvolani`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Otevře potvrzení odvolání.

**Vstupy:** context a l10n.

**Výstup:** Future _odvolat.

**Postup:** Deleguje odvolání jen při !busy a splněné viditelnosti.

**Vedlejší účinky:** Dialog a případná serverová změna.

**Chyby a meze:** Odvolání je dostupné i při unavailable, pokud existuje zapnutí/identita/souhlas.

**Volající a návaznosti:** OutlinedButton f9_odvolat.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-f94878b578036108"></a>

### `_BalicekKarta`

**ID:** `SYMBOL-f94878b578036108` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:424–639`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _BalicekKarta extends StatelessWidget
```

**Účel:** Zobrazuje jeden serverový balíček a povolené operace.

**Vstupy:** DonationPackage, busy, jazyk a bool schranka default false.

**Výstup:** Karta metadat a akcí.

**Postup:** Od f438c1f66 nabídne share a náhled jen připravený balíček (jeKeStazeni = ready); náhled jen datový druh. Ready ještě neodeslaný s nastavenou schránkou nabízí send; Smazat ready a failed. Odeslaný datový balíček má místo tlačítek vysvětlující řádek. Období ukazuje jen datem přes _datumObdobi.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Null id nezakáže tlačítka. V repozitáři před f438c1f66 a ve starším APK 1.46.0+60 (2aef011b2) modelové sent dál nabízí share, náhled i Smazat, ale současný server download i náhled vyžaduje ready a vrátí 410; jde o společný FINDING-DONATION-SENT-DOWNLOAD, od f438c1f66 a ve vydaných APK od 1.46.1+61 (e0aa438f1) uzavřený.

**Volající a návaznosti:** _Obsah.build pro každý záznam.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-26167eff2f92b6b7"></a>

### `_BalicekKarta.new`

**ID:** `SYMBOL-26167eff2f92b6b7` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:425–430`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _BalicekKarta({
    required this.balicek,
    required this.busy,
    required this.jazyk,
    this.schranka = false,
  })
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** required balicek, busy, jazyk a optional schranka=false.

**Výstup:** _BalicekKarta.

**Postup:** Uloží datový snímek a řídicí příznak.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** _Obsah.build.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-8eddbd0782038121"></a>

### `_BalicekKarta._sdilet`

**ID:** `SYMBOL-8eddbd0782038121` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:483–492`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _sdilet(BuildContext context, AppLocalizations l10n)
```

**Účel:** Stáhne a nabídne balíček ke sdílení.

**Vstupy:** Context a lokalizace; balicek widgetu.

**Výstup:** Future\<void>.

**Postup:** Await Cubit.stahnoutASdilet; jen při chybě a mounted snackbar.

**Vedlejší účinky:** HTTP, soubor a sdílecí dialog.

**Chyby a meze:** Neukazuje potvrzení doručení. Sent nabídka může skončit HTTP 410, protože současný server vyžaduje ready.

**Volající a návaznosti:** Stáhnout a sdílet na kartě s modelovým ready nebo sent; ID a serverová dostupnost jsou samostatné callee brány.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-a0128c9021145a95"></a>

### `_BalicekKarta._nahled`

**ID:** `SYMBOL-a0128c9021145a95` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:494–517`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _nahled(BuildContext context, AppLocalizations l10n)
```

**Účel:** Načte a zobrazí čitelný náhled datového balíčku.

**Vstupy:** Context, lokalizace a balicek.

**Výstup:** Future\<void>.

**Postup:** Await Cubit.nahledBalicku, mounted, dialog s hodnotou nebo chybovou větou.

**Vedlejší účinky:** HTTP čtení a dialog.

**Chyby a meze:** Úspěšný null text zobrazí prázdný. Sent současný server odmítne 410; náhled není šifrovaný balíček ani důkaz importu.

**Volající a návaznosti:** Náhled ready nebo sent nerevokační karty.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-a9fd40fbbd03c92c"></a>

### `_BalicekKarta._nahled.@builder:1`

**ID:** `SYMBOL-a9fd40fbbd03c92c` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:499–515`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.sestavi-posuvny-text-nahledu-nebo-duvod-chyby`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Sestaví posuvný text náhledu nebo důvod chyby.

**Vstupy:** ctx a DarovaniVysledek\<String>.

**Výstup:** Widget.

**Postup:** AlertDialog se SelectableText a Zavřít.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Neprovádí další HTTP; zobrazuje již načtený výsledek.

**Volající a návaznosti:** showDialog v _nahled.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-e5f7cef249cb2a7d"></a>

### `_BalicekKarta._nahled.@builder:1.@onPressed:1`

**ID:** `SYMBOL-e5f7cef249cb2a7d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:511–511`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.e5f7ce`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(bez výsledku).

**Postup:** Popne tento dialog a vrátí bez výsledku.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Zavřít náhled.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-811ae9af49404274"></a>

### `_BalicekKarta._smazat`

**ID:** `SYMBOL-811ae9af49404274` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:519–546`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _smazat(BuildContext context, AppLocalizations l10n)
```

**Účel:** Po potvrzení požádá o znepřístupnění serverového balíčku a úklid jeho souborů.

**Vstupy:** Context, lokalizace a balicek.

**Výstup:** Future\<void>.

**Postup:** Zachytí Cubit; await dialog; při true await smazatBalicek; chyba a mounted → snackbar.

**Vedlejší účinky:** Dialog a HTTP DELETE.

**Chyby a meze:** Po potvrzení před akcí neověří mounted. Již uložené nebo sdílené kopie se tím nemažou; u sent serverový lokální úklid není výmazem přijaté schránkové kopie.

**Volající a návaznosti:** Smazat na ready/sent/failed kartě.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-6b57f556076fce6f"></a>

### `_BalicekKarta._smazat.@builder:1`

**ID:** `SYMBOL-6b57f556076fce6f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:523–535`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.vyzada-rozhodnuti-o-smazani-jednoho-balicku`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vyžádá rozhodnutí o smazání jednoho balíčku.

**Vstupy:** ctx a lokalizace.

**Výstup:** Widget.

**Postup:** Dialog s false/true volbou.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Samotný dialog soubor nemaže.

**Volající a návaznosti:** showDialog\<bool> v _smazat.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-d2fe008ea220963f"></a>

### `_BalicekKarta._smazat.@builder:1.@onPressed:1`

**ID:** `SYMBOL-d2fe008ea220963f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:527–527`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.d2fe00`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(false).

**Postup:** Popne tento dialog a vrátí false.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Zrušit mazání.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-3a76fce8061aacba"></a>

### `_BalicekKarta._smazat.@builder:1.@onPressed:2`

**ID:** `SYMBOL-3a76fce8061aacba` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:531–531`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.3a76fc`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(true).

**Postup:** Popne tento dialog a vrátí true.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Potvrdit mazání.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-075f7d19295f2599"></a>

### `_BalicekKarta.build`

**ID:** `SYMBOL-075f7d19295f2599` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:548–638`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví stavová metadata a přesné podmínky akcí.

**Vstupy:** Context, balicek, busy, jazyk a schranka.

**Výstup:** Widget.

**Postup:** Zobrazuje typ, stav, data, období, velikost, downloadedAt, sentAt a send_error jen bez sentAt. Okraje období od f438c1f66 převádí _datumObdobi na samotné datum. U stavu sent mimo odvolací zprávu přidá řádek f9BalicekOdeslanNaServeruNeni (balíček je ve schránce výzkumu a z vašeho serveru se po odeslání smazal). Akční Wrap má ready/sent/failed; share a náhled (náhled jen nerevokační) podle jeKeStazeni, které je od f438c1f66 true jen pro ready; send podle schranka&&jePripraven&&!jeOdeslan; Smazat jen mimo stav sent.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Čas downloadedAt ani sentAt nedokládá převzetí výzkumníkem. Věta o smazání ze serveru vychází jen ze stavu sent; karta sama serverový úklid neověřuje. Odeslaná odvolací zpráva větu nemá a její Wrap zůstane bez tlačítek. Datumová řádka odeslání bez parsovatelného sentAt není zobrazena. Vydaná APK od 1.46.1+61 (e0aa438f1) mají stav od f438c1f66; starší APK 1.46.0+60 (2aef011b2) má dřívější stav: sent nabídne share, náhled i Smazat a server download i náhled odmítne s 410.

**Volající a návaznosti:** Flutter build karty.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-55e6cd59f9c3a5c4"></a>

### `_BalicekKarta.build.@callback:1`

**ID:** `SYMBOL-55e6cd59f9c3a5c4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:602–602`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.stahnout-a-sdilet-vybraneho-balicku`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Stáhnout a sdílet vybraného balíčku.

**Vstupy:** Zachycený context a l10n.

**Výstup:** Future _sdilet.

**Postup:** Deleguje _sdilet při !busy a jeKeStazeni uvnitř aktivní karty; jeKeStazeni je od f438c1f66 true jen pro ready (dřív ready nebo sent).

**Vedlejší účinky:** Účinky příslušné obsluhy karty.

**Chyby a meze:** ID se zde nekontroluje, až v Cubitu.

**Volající a návaznosti:** Tlačítko karty balíčku.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-31a56fab93620778"></a>

### `_BalicekKarta.build.@callback:2`

**ID:** `SYMBOL-31a56fab93620778` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:608–608`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zobrazit-nahled-vybraneho-balicku`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zobrazit náhled vybraného balíčku.

**Vstupy:** Zachycený context a l10n.

**Výstup:** Future _nahled.

**Postup:** Deleguje _nahled při !busy a jeKeStazeni a nerevokačním druhu; jeKeStazeni je od f438c1f66 true jen pro ready (dřív ready nebo sent).

**Vedlejší účinky:** Účinky příslušné obsluhy karty.

**Chyby a meze:** ID se zde nekontroluje, až v Cubitu.

**Volající a návaznosti:** Tlačítko karty balíčku.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-80da7b4dbc357f42"></a>

### `_BalicekKarta.build.@callback:3`

**ID:** `SYMBOL-80da7b4dbc357f42` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:629–629`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_BalicekKarta.build.@callback:4`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.potvrdit-smazani-vybraneho-balicku`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Potvrdit smazání vybraného balíčku.

**Vstupy:** Zachycený context a l10n.

**Výstup:** Future _smazat.

**Postup:** Deleguje _smazat při !busy ve stavu ready nebo failed; od f438c1f66 se u stavu sent tlačítko Smazat neukáže (dřív ready, sent i failed). Stabilní delete role zůstává přes posun zdrojového pořadí.

**Vedlejší účinky:** Účinky příslušné obsluhy karty.

**Chyby a meze:** ID se zde nekontroluje, až v Cubitu.

**Volající a návaznosti:** Tlačítko karty balíčku.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-094a9d46bd161c87"></a>

### `_OdvolanoDialog`

**ID:** `SYMBOL-094a9d46bd161c87` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:641–747`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _OdvolanoDialog extends StatelessWidget
```

**Účel:** Vysvětluje výsledek odvolání a další předání příjemcům.

**Vstupy:** DonationRevokeResult, existující Cubit a bool schranka zachycený před revoke.

**Výstup:** Dialog se serverem vráceným počtem deletedPackages a revokační zprávou nebo ručními údaji. Počet není potvrzením fyzického výmazu všech kopií.

**Postup:** Původní ready revocationPackage dovolí share a se schrankou i send; jinak donorId/kód a případný důvod. Dialog zůstává nad původním snímkem.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Null počet není nula. Při chybě share/send nepřepne automaticky na ruční údaje ani neaktualizuje původní balíček; po send může další share skončit 410.

**Volající a návaznosti:** _Obsah._odvolat.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-e6d59ed11f859ae5"></a>

### `_OdvolanoDialog.new`

**ID:** `SYMBOL-e6d59ed11f859ae5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:644–648`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _OdvolanoDialog({
    required this.vysledek,
    required this.cubit,
    this.schranka = false,
  })
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** required vysledek a cubit; optional schranka=false.

**Výstup:** _OdvolanoDialog.

**Postup:** Předá výsledek a řadič.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** Úspěšná větev _odvolat.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-717b2051b90b4b81"></a>

### `_OdvolanoDialog.build`

**ID:** `SYMBOL-717b2051b90b4b81` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:657–746`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví vysvětlení a možnosti předání revokace.

**Vstupy:** Context, vysledek, cubit a schranka.

**Výstup:** Widget.

**Postup:** lzeSdilet znamená nenull ready balíček. Nabídne share a navíc send při schrance; jinak ruční donorId/kód s ? fallbackem, důvod pouze při null balíčku. Počet null má vlastní větu.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Neověřuje revoked ani stav nenull send DTO. Není BlocBuilder nad busy; tlačítka nemají místní blokaci a původní snapshot se po send neobnoví. Ruční údaje se po neúspěchu akce samy neodhalí.

**Volající a návaznosti:** Flutter build dialogu.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-f64d0447c62981c8"></a>

### `_OdvolanoDialog.build.@onPressed:1`

**ID:** `SYMBOL-f64d0447c62981c8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:725–736`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_OdvolanoDialog.build.@onPressed:2`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.stahne-a-nabidne-revokacni-zpravu-ke-sdileni`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Stáhne a nabídne revokační zprávu ke sdílení.

**Vstupy:** Zachycený ready balíček a cubit.

**Výstup:** Future\<void>.

**Postup:** Await stahnoutASdilet; mounted; při chybě snackbar.

**Vedlejší účinky:** HTTP, exportní soubor a share.

**Chyby a meze:** Neuzavírá dialog a nepřevezme obnovený serverový stav; po předchozím send může stále zkoušet share původního ready DTO a dostat 410. Nemá UI busy blokování ani potvrzení výmazu u příjemce.

**Volající a návaznosti:** f9_odvolani_sdilet.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-5098a517facc90f2"></a>

### `_OdvolanoDialog.build.@onPressed:2`

**ID:** `SYMBOL-5098a517facc90f2` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:741–741`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_OdvolanoDialog.build.@onPressed:3`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uzavre-otevreny-dialog-s-volbou-uzivatele.5098a5`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uzavře otevřený dialog s volbou uživatele.

**Vstupy:** Kontext ctx daného dialogu.

**Výstup:** Navigator.pop(bez výsledku).

**Postup:** Popne tento dialog a vrátí bez výsledku.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Nemění serverový souhlas ani balíček.

**Volající a návaznosti:** Zavřít výsledek odvolání.

**Čas a souběh:** Synchronní kliknutí; navazující Future pokračuje u volajícího.

<a id="symbol-3746ba5e6c29659f"></a>

### `_ZmenaNastaveniPage`

**ID:** `SYMBOL-3746ba5e6c29659f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:749–758`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _ZmenaNastaveniPage extends StatefulWidget
```

**Účel:** Samostatně upravuje uložený výběr a četnost.

**Vstupy:** DonationStatus ze stránky.

**Výstup:** Stateful stránka sdílející Cubit.

**Postup:** Počáteční hodnoty odvodí ze statusu.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Při otevření už může být status zastaralý.

**Volající a návaznosti:** _Obsah navigace nastavení.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-8fc419ea3969a22e"></a>

### `_ZmenaNastaveniPage.new`

**ID:** `SYMBOL-8fc419ea3969a22e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:752–752`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
const _ZmenaNastaveniPage({required this.status})
```

**Účel:** Předá podklady konkrétnímu widgetu.

**Vstupy:** required status.

**Výstup:** _ZmenaNastaveniPage.

**Postup:** Uloží status.

**Vedlejší účinky:** Žádné načítání nebo trvalý zápis.

**Chyby a meze:** Neověřuje aktuálnost serverového snímku.

**Volající a návaznosti:** MaterialPageRoute z _Obsah.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-1b72021ebdb3c2f0"></a>

### `_ZmenaNastaveniPage.createState`

**ID:** `SYMBOL-1b72021ebdb3c2f0` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:756–757`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
State<_ZmenaNastaveniPage> createState()
```

**Účel:** Vytvoří lokální editor nastavení.

**Vstupy:** Widget se statusem.

**Výstup:** _ZmenaNastaveniPageState.

**Postup:** Přímá konstrukce stavu.

**Vedlejší účinky:** Žádný HTTP požadavek.

**Chyby a meze:** Nevytváří nový Cubit.

**Volající a návaznosti:** Flutter mount.

**Čas a souběh:** Synchronní.

<a id="symbol-fe9ab3d913fe685e"></a>

### `_ZmenaNastaveniPageState`

**ID:** `SYMBOL-fe9ab3d913fe685e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:760–865`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
class _ZmenaNastaveniPageState extends State<_ZmenaNastaveniPage>
```

**Účel:** Uchovává rozpracovaný výběr a stav ukládání.

**Vstupy:** widget.status a sdílený Cubit.

**Výstup:** Editor s kategoriemi, intervalem, capability, kontaktem/domácností a _ukladam.

**Postup:** Late výběr a interval z modelu; capability podle nenull flags, lokální volby z uložených hodnot. Změny zůstávají v editoru do Uložit.

**Vedlejší účinky:** Sama definice widgetu nevykonává HTTP; účinky zajišťují popsané obsluhy.

**Chyby a meze:** Nemá didUpdateWidget, takže nepřebírá automaticky nový serverový snímek.

**Volající a návaznosti:** _ZmenaNastaveniPage.createState.

**Čas a souběh:** Životnost je vázána na strom widgetů; sama nezastavuje probíhající operace.

<a id="symbol-65db42564422200d"></a>

### `_ZmenaNastaveniPageState._ulozit`

**ID:** `SYMBOL-65db42564422200d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:773–795`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _ulozit(AppLocalizations l10n)
```

**Účel:** Uloží rozpracované kategorie, interval a známé kontaktní/domácnostní volby.

**Vstupy:** Lokalizace, _vyber, _interval, nullable capability a _kontakt/_email/_domacnost.

**Výstup:** Future\<void>.

**Postup:** Nastaví _ukladam true; Cubit dostane kategorie/interval, kontakt a domácnost jen při známé capability, email vždy. Po mounted vypne indikátor; při jeOk zpráva+pop, jinak důvod chyby.

**Vedlejší účinky:** HTTP nastavení, obnova a navigace.

**Chyby a meze:** Nemá vlastní try/finally ani vstupní guard; běžné chyby API obaluje Cubit, jiné vyhozené chyby mohou ponechat busy.

**Volající a návaznosti:** Tlačítko Uložit nastavení.

**Čas a souběh:** Během _ukladam jsou ovládací prvky UI blokované.

<a id="symbol-82894cb38cf8f1e5"></a>

### `_ZmenaNastaveniPageState._ulozit.@setState:1`

**ID:** `SYMBOL-82894cb38cf8f1e5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:774–774`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.prepne-indikator-ukladani-na-true`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Přepne indikátor ukládání na true.

**Vstupy:** Zachycený stav editoru.

**Výstup:** Přiřazení _ukladam.

**Postup:** _ukladam=true.

**Vedlejší účinky:** Překreslení dostupnosti prvků.

**Chyby a meze:** Nenahrazuje Cubit.pracuje ani serverový zámek.

**Volající a návaznosti:** _ulozit před požadavkem.

**Čas a souběh:** Synchronní tělo setState.

<a id="symbol-bb4532205053e5b4"></a>

### `_ZmenaNastaveniPageState._ulozit.@setState:2`

**ID:** `SYMBOL-bb4532205053e5b4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:783–783`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.prepne-indikator-ukladani-na-false`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Přepne indikátor ukládání na false.

**Vstupy:** Zachycený stav editoru.

**Výstup:** Přiřazení _ukladam.

**Postup:** _ukladam=false.

**Vedlejší účinky:** Překreslení dostupnosti prvků.

**Chyby a meze:** Nenahrazuje Cubit.pracuje ani serverový zámek.

**Volající a návaznosti:** _ulozit po návratu a mounted kontrole.

**Čas a souběh:** Synchronní tělo setState.

<a id="symbol-440a9e5e6b95b9f9"></a>

### `_ZmenaNastaveniPageState.build`

**ID:** `SYMBOL-440a9e5e6b95b9f9` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:797–864`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví přepínače, intervaly a uložení.

**Vstupy:** Context a místní stav.

**Výstup:** Widget.

**Postup:** Katalog cycle filtruje, pokud nebyla již uložená zapnutá. Kategorie a KontaktVolby jsou povolené jen !_ukladam. Intervalové čipy 1/7/30 zůstávají. Uložit vyžaduje !_ukladam, některou true kategorii a emailOk při viditelném zapnutém kontaktu.

**Vedlejší účinky:** Sestaví ovládací prvky a jejich callbacky; při build neprovádí jejich akce.

**Chyby a meze:** Žádná kategorie i neplatný email mohou bránit Uložit; bez true kontaktu se formát emailu touto gate nekontroluje. Nový souhlas cyklu se zde neuděluje; zobrazení staré zapnuté cycle slouží k vypnutí. UI kontrola nenahrazuje serverové invarianty.

**Volající a návaznosti:** Flutter editor nastavení.

**Čas a souběh:** Synchronní vykreslení aktuálního snímku.

<a id="symbol-f9ce7a6c0eb1415a"></a>

### `_ZmenaNastaveniPageState.build.@any:1`

**ID:** `SYMBOL-f9ce7a6c0eb1415a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:800–800`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(v)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zjisti-zda-je-v-mape-nektera-true-hodnota`. **Vyložený funkční typ:** bool Function(bool). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zjistí, zda je v mapě některá true hodnota.

**Vstupy:** Bool v.

**Výstup:** Bool v vrácený beze změny.

**Postup:** Přímý návrat hodnoty.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neověřuje přítomnost jádra v katalogu.

**Volající a návaznosti:** _vyber.values.any.

**Čas a souběh:** Synchronní predikát.

<a id="symbol-53344461c1b7eb1e"></a>

### `_ZmenaNastaveniPageState.build.@onZmena:1`

**ID:** `SYMBOL-53344461c1b7eb1e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:821–821`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(k, v)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.prijme-prepnuti-volitelne-kategorie`. **Vyložený funkční typ:** void Function(String, bool) podle KategoriePrepinace.onZmena. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Přijme přepnutí volitelné kategorie.

**Vstupy:** String k a bool v.

**Výstup:** setState.

**Postup:** V setState nahradí mapu kopii s k:v.

**Vedlejší účinky:** Lokální změna editoru.

**Chyby a meze:** Je dostupné jen při povoleném widgetu; neukládá automaticky serveru.

**Volající a návaznosti:** KategoriePrepinace.onZmena.

**Čas a souběh:** Synchronní UI změna.

<a id="symbol-7b82d72b18c67a55"></a>

### `_ZmenaNastaveniPageState.build.@onZmena:1.@setState:1`

**ID:** `SYMBOL-7b82d72b18c67a55` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:821–821`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zapise-novou-hodnotu-do-kopie-vyberu`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zapíše novou hodnotu do kopie výběru.

**Vstupy:** Zachycené k,v a stará mapa.

**Výstup:** Nová _vyber.

**Postup:** {..._vyber,k:v}.

**Vedlejší účinky:** Překreslení editoru.

**Chyby a meze:** Zachová ostatní položky včetně neznámých klíčů.

**Volající a návaznosti:** onZmena editoru.

**Čas a souběh:** Synchronní setState.

<a id="symbol-961bee9156878185"></a>

### `_ZmenaNastaveniPageState.build.@callback:1`

**ID:** `SYMBOL-961bee9156878185` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:852–852`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(_)
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.zvoli-interval-daneho-cipu`. **Vyložený funkční typ:** void Function(bool) podle onSelected. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zvolí interval daného čipu.

**Vstupy:** Ignorované bool a zachycené d.

**Výstup:** setState.

**Postup:** Nastaví _interval=d bez ohledu na hodnotu onSelected.

**Vedlejší účinky:** Lokální změna.

**Chyby a meze:** Callback není dostupný při _ukladam.

**Volající a návaznosti:** ChoiceChip intervalu.

**Čas a souběh:** Synchronní.

<a id="symbol-5039943159191eb8"></a>

### `_ZmenaNastaveniPageState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-5039943159191eb8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:852–852`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.uchova-zvoleny-interval-v-editoru`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uchová zvolený interval v editoru.

**Vstupy:** Zachycené d z 1/7/30.

**Výstup:** Přiřazení _interval.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** Překreslení selected čipu.

**Chyby a meze:** Je to lokální volba, nikoli serverem potvrzené nastavení.

**Volající a návaznosti:** onSelected čipu.

**Čas a souběh:** Synchronní setState.

<a id="symbol-7a6d7cda93b6d6e4"></a>

### `_ZmenaNastaveniPageState.build.@callback:2`

**ID:** `SYMBOL-7a6d7cda93b6d6e4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:858–858`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.mobile.darovani-page.spusti-ulozeni-rozpracovaneho-nastaveni`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Spustí uložení rozpracovaného nastavení.

**Vstupy:** Lokalizace.

**Výstup:** Future _ulozit.

**Postup:** Deleguje _ulozit jen při !_ukladam a nejaka, která nyní spojuje libovolnou true kategorii a emailOk podle viditelné kontakt capability.

**Vedlejší účinky:** HTTP přes Cubit a případný návrat stránky.

**Chyby a meze:** Neslibuje změnu již vytvořených balíčků.

**Volající a návaznosti:** FilledButton Uložit nastavení.

**Čas a souběh:** Událost nemá vlastní kontrolu generace účtu.

<a id="symbol-c89209aeafb568f3"></a>

### `_DarovaniView.build.@openDonationDocuments:1`

**ID:** `SYMBOL-c89209aeafb568f3` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:61–64`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_DarovaniView.build.@onPressed:1`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._DarovaniView.build.openDonationDocuments`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Otevře dokumenty k darování přímo z horní lišty.

**Vstupy:** Zachycený BuildContext a klient získaný přes context.read\<DarovaniCubit>().api.

**Výstup:** Future\<void> vrácenou navigačním helperem.

**Postup:** Předá context a stejný API klient do otevritDokumentyDarovani.

**Vedlejší účinky:** Navigace; načtení dokumentů spustí až nová stránka.

**Chyby a meze:** Callback není busy ani status bránou blokován; dostupnost dokumentů musí zpracovat vlastní stránka.

**Volající a návaznosti:** IconButton f9_dokumenty v AppBar stavové stránky.

**Čas a souběh:** Událost po klepnutí; dokončení navigační Future není potvrzení načtení dokumentů.

<a id="symbol-8540a006cb1a66f8"></a>

### `_Obsah.build.@any:1`

**ID:** `SYMBOL-8540a006cb1a66f8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:305–305`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(p)
```

**Stabilní role callbacku:** `donation.ui._Obsah.build.any`. **Vyložený funkční typ:** bool Function(DonationPackage). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zjistí, zda je v seznamu alespoň jeden modelově připravený balíček.

**Vstupy:** Parametr p:DonationPackage z state.balicky.

**Výstup:** bool z p.jePripraven.

**Postup:** Vrátí getter, který porovnává status s ready.

**Vedlejší účinky:** Žádné I/O; any může skončit na první true.

**Chyby a meze:** Nečte skutečný soubor ani ID a nerozpozná sent jako ready.

**Volající a návaznosti:** List.any v podmínce vysvětlení neznámé schránky, jen při dropboxConfigured==null.

**Čas a souběh:** Synchronní predikát nad posledním seznamem.

<a id="symbol-3cbe986341c0d94b"></a>

### `_BalicekKarta._odeslat`

**ID:** `SYMBOL-3cbe986341c0d94b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:440–481`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
Future<void> _odeslat(BuildContext context, AppLocalizations l10n)
```

**Účel:** Vyřídí ruční odeslání zvolené datové či odvolací karty.

**Vstupy:** BuildContext, AppLocalizations a balicek widgetu.

**Výstup:** Future\<void>; výsledková věta ve SnackBar.

**Postup:** Zachytí cubit/messenger. Data nejdřív potvrzuje dialogem a pak posílá vybraný balíček; revocation přeskočí tento dialog a volá obecné odeslatOdvolani. Úspěšné typy mají samostatné textové helpery.

**Vedlejší účinky:** Dialog, HTTP přes Cubit, obnova a výsledková zpráva.

**Chyby a meze:** Revocation endpoint nevybírá ID této karty. Pozitivní text není nezávislým ověřením statusu ani importu; po await není explicitní mounted kontrola před posledním messenger voláním.

**Volající a návaznosti:** Tlačítko Odeslat teď nebo Odeslat odvolání do schránky na ready kartě.

**Čas a souběh:** Akce a obnova jsou oddělené; během potvrzení není Cubit.pracuje nastaven touto metodou.

<a id="symbol-771e753e62feb2bd"></a>

### `_BalicekKarta._odeslat.@builder:1`

**ID:** `SYMBOL-771e753e62feb2bd` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:446–462`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(ctx)
```

**Stabilní role callbacku:** `donation.ui._BalicekKarta._odeslat.builder`. **Vyložený funkční typ:** Widget Function(BuildContext). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Sestaví potvrzovací dialog pro okamžité odeslání datového balíčku.

**Vstupy:** ctx route dialogu a zachycená lokalizace.

**Výstup:** AlertDialog.

**Postup:** Nadpis a posuvný text doplní volbami Zrušit false a Odeslat true.

**Vedlejší účinky:** Jen sestavení UI a callbacků.

**Chyby a meze:** Samotné zobrazení nic neodesílá; text o šifrování není kryptografická kontrola této funkce.

**Volající a návaznosti:** showDialog\<bool> v _odeslat, pouze když balicek není revocation.

**Čas a souběh:** Synchronní builder; rozhodnutí uživatele dokončuje Future nadřazené metody.

<a id="symbol-882d41faf09db6b9"></a>

### `_BalicekKarta._odeslat.@builder:1.@onPressed:1`

**ID:** `SYMBOL-882d41faf09db6b9` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:453–453`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._BalicekKarta._odeslat.builder.onPressed`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vrátí volbu Zrušit do potvrzení odeslání.

**Vstupy:** Zachycený ctx potvrzovacího dialogu.

**Výstup:** void; Navigator.pop(false).

**Postup:** Uzavře aktuální dialog s výsledkem false.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Sama funkce neodesílá HTTP; true teprve dovolí pokračovat rodiči.

**Volající a návaznosti:** TextButton nebo FilledButton v datovém potvrzení.

**Čas a souběh:** Synchronní klepnutí, bez vlastní fronty nebo serverové transakce.

<a id="symbol-17e62a93e41ff1a1"></a>

### `_BalicekKarta._odeslat.@builder:1.@onPressed:2`

**ID:** `SYMBOL-17e62a93e41ff1a1` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:458–458`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._BalicekKarta._odeslat.builder.onPressed:2`. **Vyložený funkční typ:** void Function(). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Vrátí volbu Odeslat do potvrzení odeslání.

**Vstupy:** Zachycený ctx potvrzovacího dialogu.

**Výstup:** void; Navigator.pop(true).

**Postup:** Uzavře aktuální dialog s výsledkem true.

**Vedlejší účinky:** Navigace dialogu.

**Chyby a meze:** Sama funkce neodesílá HTTP; true teprve dovolí pokračovat rodiči.

**Volající a návaznosti:** TextButton nebo FilledButton v datovém potvrzení.

**Čas a souběh:** Synchronní klepnutí, bez vlastní fronty nebo serverové transakce.

<a id="symbol-f9001070da06e68e"></a>

### `_BalicekKarta.build.@sendPackage:1`

**ID:** `SYMBOL-f9001070da06e68e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:617–617`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_BalicekKarta.build.@callback:3`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._BalicekKarta.build.sendPackage`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Předá ruční odeslání konkrétní kartě.

**Vstupy:** Zachycený context a l10n.

**Výstup:** Future\<void> z _odeslat.

**Postup:** Deleguje _odeslat. Callback je nabídnut jen při známé schránce, ready, !jeOdeslan a !busy.

**Vedlejší účinky:** Příslušný potvrzovací a serverový tok rodiče.

**Chyby a meze:** ID ani vlastnictví zde neověřuje; data a revocation mají v obsluze jinou posloupnost.

**Volající a návaznosti:** TextButton.icon s klíčem f9_odeslat_ID.

**Čas a souběh:** Samotná closure neposkytuje ochranu před změnou účtu přes await.

<a id="symbol-458b24aa50f21dbe"></a>

### `_OdvolanoDialog.build.@sendRevocation:1`

**ID:** `SYMBOL-458b24aa50f21dbe` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:703–718`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

**Aktuální jméno ve zdroji:** `_OdvolanoDialog.build.@onPressed:1`; stabilní identita odpovídá stejné události před vložením nové dřívější akce.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._OdvolanoDialog.build.sendRevocation`. **Vyložený funkční typ:** Future\<void> Function(); UI callback může výsledek nečekat. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zkusí odeslat připravenou odvolací zprávu z výsledkového dialogu.

**Vstupy:** Zachycený cubit, context a lokalizace; původní dialogový výsledek.

**Výstup:** Future\<void>; SnackBar s výsledkem nebo důvodem.

**Postup:** Await odeslatOdvolani, mounted, potom při jeOk a nenull DTO textOdeslaniOdvolani, jinak důvod.

**Vedlejší účinky:** HTTP a obnova přes Cubit, zobrazení zprávy.

**Chyby a meze:** Tlačítko není zde busy blokováno a původní stateless dialog nepřevezme nový stav balíčku. Null revocation text ohlásí chybu; nenull DTO s neověřeným statusem není potvrzené doručení.

**Volající a návaznosti:** FilledButton f9_odvolani_do_schranky při původním ready balíčku a schranka=true.

**Čas a souběh:** Při opakování zůstává stejný snímek dialogu; Cubit omezuje souběžnou vlastní akci.

<a id="symbol-6764f915bdc63f0a"></a>

### `_ZmenaNastaveniPageState.build.@any:2`

**ID:** `SYMBOL-6764f915bdc63f0a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:823–823`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(v)
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.any:2`. **Vyložený funkční typ:** bool Function(bool). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Zkontroluje mapu pro samostatné upozornění na prázdný výběr.

**Vstupy:** Jeden bool v z _vyber.values.

**Výstup:** Tentýž bool.

**Postup:** Vrátí v; obal any určí existenci true.

**Vedlejší účinky:** Žádné; jde o synchronní predikát.

**Chyby a meze:** Tato větev nevyhodnocuje emailOk a nenahrazuje serverovou validaci kategorií.

**Volající a návaznosti:** Podmínka chybového textu Zapněte aspoň jednu kategorii.

**Čas a souběh:** Synchronně při build editoru.

<a id="symbol-6bbd04733b7a9f3d"></a>

### `_ZmenaNastaveniPageState.build.@onKontakt:1`

**ID:** `SYMBOL-6bbd04733b7a9f3d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:835–835`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(v)
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onKontakt`. **Vyložený funkční typ:** void Function(bool). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Převezme místní změnu _kontakt z volitelného widgetu.

**Vstupy:** Parametr v:bool a stav editoru.

**Výstup:** void; volání setState.

**Postup:** Předá synchronní přiřazovací closure do setState.

**Vedlejší účinky:** Místní UI změna, bez serverového zápisu.

**Chyby a meze:** Samotná closure nevaliduje hodnotu ani neukládá nastavení; dostupnost řídí povoleno=!_ukladam.

**Volající a návaznosti:** KontaktVolby.onKontakt v editoru stavové stránky.

**Čas a souběh:** Událost upraví rozpracovaný snímek do klepnutí na Uložit.

<a id="symbol-3dc7161d3de83d8d"></a>

### `_ZmenaNastaveniPageState.build.@onKontakt:1.@setState:1`

**ID:** `SYMBOL-3dc7161d3de83d8d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:835–835`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onKontakt.setState`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uloží novou hodnotu pole _kontakt do rozpracovaného editoru.

**Vstupy:** Zachycená v:bool a State.

**Výstup:** void.

**Postup:** Přiřadí _kontakt=v.

**Vedlejší účinky:** Změní jedno lokální pole a vyžádá překreslení.

**Chyby a meze:** Nevytváří souhlas ani serverový commit; hodnota může být zatím neplatná.

**Volající a návaznosti:** Closure setState uvnitř onKontakt.

**Čas a souběh:** Synchronní tělo setState; žádné await.

<a id="symbol-85f624a7f169f6db"></a>

### `_ZmenaNastaveniPageState.build.@onEmail:1`

**ID:** `SYMBOL-85f624a7f169f6db` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:836–836`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(v)
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onEmail`. **Vyložený funkční typ:** void Function(String). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Převezme místní změnu _email z volitelného widgetu.

**Vstupy:** Parametr v:String a stav editoru.

**Výstup:** void; volání setState.

**Postup:** Předá synchronní přiřazovací closure do setState.

**Vedlejší účinky:** Místní UI změna, bez serverového zápisu.

**Chyby a meze:** Samotná closure nevaliduje hodnotu ani neukládá nastavení; dostupnost řídí povoleno=!_ukladam.

**Volající a návaznosti:** KontaktVolby.onEmail v editoru stavové stránky.

**Čas a souběh:** Událost upraví rozpracovaný snímek do klepnutí na Uložit.

<a id="symbol-85891e664876f75b"></a>

### `_ZmenaNastaveniPageState.build.@onEmail:1.@setState:1`

**ID:** `SYMBOL-85891e664876f75b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:836–836`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onEmail.setState`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uloží novou hodnotu pole _email do rozpracovaného editoru.

**Vstupy:** Zachycená v:String a State.

**Výstup:** void.

**Postup:** Přiřadí _email=v.

**Vedlejší účinky:** Změní jedno lokální pole a vyžádá překreslení.

**Chyby a meze:** Nevytváří souhlas ani serverový commit; hodnota může být zatím neplatná.

**Volající a návaznosti:** Closure setState uvnitř onEmail.

**Čas a souběh:** Synchronní tělo setState; žádné await.

<a id="symbol-05e618ea7ebc2e4a"></a>

### `_ZmenaNastaveniPageState.build.@onDomacnost:1`

**ID:** `SYMBOL-05e618ea7ebc2e4a` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:837–837`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
(v)
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onDomacnost`. **Vyložený funkční typ:** void Function(bool). Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Převezme místní změnu _domacnost z volitelného widgetu.

**Vstupy:** Parametr v:bool a stav editoru.

**Výstup:** void; volání setState.

**Postup:** Předá synchronní přiřazovací closure do setState.

**Vedlejší účinky:** Místní UI změna, bez serverového zápisu.

**Chyby a meze:** Samotná closure nevaliduje hodnotu ani neukládá nastavení; dostupnost řídí povoleno=!_ukladam.

**Volající a návaznosti:** KontaktVolby.onDomacnost v editoru stavové stránky.

**Čas a souběh:** Událost upraví rozpracovaný snímek do klepnutí na Uložit.

<a id="symbol-910eec7406c81427"></a>

### `_ZmenaNastaveniPageState.build.@onDomacnost:1.@setState:1`

**ID:** `SYMBOL-910eec7406c81427` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:837–837`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
()
```

**Stabilní role callbacku:** `donation.ui._ZmenaNastaveniPageState.build.onDomacnost.setState`. **Vyložený funkční typ:** void Function() podle požadovaného setState callbacku. Jde o ruční kontrakt podle těla a callee, nikoli resolved typovou analýzu.

**Účel:** Uloží novou hodnotu pole _domacnost do rozpracovaného editoru.

**Vstupy:** Zachycená v:bool a State.

**Výstup:** void.

**Postup:** Přiřadí _domacnost=v.

**Vedlejší účinky:** Změní jedno lokální pole a vyžádá překreslení.

**Chyby a meze:** Nevytváří souhlas ani serverový commit; hodnota může být zatím neplatná.

**Volající a návaznosti:** Closure setState uvnitř onDomacnost.

**Čas a souběh:** Synchronní tělo setState; žádné await.

<a id="symbol-2f0a3da1142ecc5f"></a>

### `_datumObdobi`

**ID:** `SYMBOL-2f0a3da1142ecc5f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:416–422`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Ruční čtení zdroje na HEAD, bez analyzátoru a bez aplikačního běhu.

```dart
String _datumObdobi(String? iso, String jazyk)
```

**Platnost:** Od `f438c1f66` (13. 11. 2026); funkci mají vydaná APK od 1.46.1+61 (zdroj `e0aa438f1`), včetně APK 1.46.2+62 nainstalovaného u majitele 17. 11. 2026. Starší APK 1.46.0+60 (zdroj `2aef011b2`) ji nemá a období balíčku ukazuje celým textem ze serveru.

**Účel:** Převede okraj období balíčku ze serveru (ISO čas, posunutý kvůli soukromí) na samotné datum pro kartu balíčku.

**Vstupy:** iso: periodFrom nebo periodTo balíčku (nullable text ze serveru); jazyk: kód jazyka rozhraní.

**Výstup:** String: datum, původní text nebo „?“.

**Postup:** null ⇒ „?“. Jinak DateTime.tryParse(iso); nečitelný text se vrátí beze změny, čitelný čas se předá formatDatum (darovani_duvody.dart), který ho převede na místní čas telefonu (toLocal) a vypíše jen den, měsíc a rok (cs a sk „d. m. rrrr“, en „rrrr-mm-dd“).

**Vedlejší účinky:** Žádné; čistá funkce bez I/O.

**Chyby a meze:** Datum je místní kalendářní den telefonu, takže se u času blízko půlnoci může lišit o den od data zapsaného v ISO textu. Funkce posun kalendáře nevrací zpět; jde stále o posunuté datum, ne o původní datum záznamů.

**Volající a návaznosti:** _BalicekKarta.build pro řádek f9BalicekObdobi (oba okraje); test darovani_odeslany_balicek_2026_11_13_test.dart (období bez času).

**Čas a souběh:** Synchronní, bez stavu.

## Doplňkové kontrakty polí

<a id="field-3b0e215602c84b86"></a>

### `DarovaniPage.vytvorCubit`

**Místní FIELD ID:** `FIELD-3b0e215602c84b86` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:25–26`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
/// Pro testy. `null` ⇒ cubit nad `getIt<DonationApiClient>()`.
  final DarovaniCubit Function()? vytvorCubit;
```

**Účel:** Volitelná továrna řadiče stavové stránky.

**Vstupy:** DarovaniCubit Function()?. Konstruktor předá nullable továrnu; při null build.create použije DarovaniCubit s getIt klientem.

**Výstup:** Hodnota pole DarovaniPage.vytvorCubit; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Konstruktor předá nullable továrnu; při null build.create použije DarovaniCubit s getIt klientem.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Továrna může vyhodit; samotné pole nepředstavuje zdroj skutečných uživatelských dat.

**Volající a návaznosti:** DarovaniPage.build.@create:1.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-86e98c085d94f51c"></a>

### `DarovaniPage.cestaPruvodce`

**Místní FIELD ID:** `FIELD-86e98c085d94f51c` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:28–29`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
/// Cesta průvodce (`app_router.dart`).
  static const String cestaPruvodce = '/donation/pruvodce';
```

**Účel:** Pevná navigační cesta do samostatného zapínacího průvodce.

**Vstupy:** String. Const String /donation/pruvodce.

**Výstup:** Hodnota pole DarovaniPage.cestaPruvodce; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Const String /donation/pruvodce.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Není cesta dokumentového dialogu ani API endpoint.

**Volající a návaznosti:** AppRouter registrace a _Obsah._otevritPruvodce.

**Čas a souběh:** Compile-time konstanta bez vlastní životnosti požadavku.

<a id="field-4f990e5658b4e2f8"></a>

### `_Chyba.kod`

**Místní FIELD ID:** `FIELD-4f990e5658b4e2f8` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:92–92`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final String? kod;
```

**Účel:** Nullable důvod neúspěšného načtení přehledu.

**Vstupy:** String?. Required nullable argument kod se přenese ze stavu Cubitu.

**Výstup:** Hodnota pole _Chyba.kod; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required nullable argument kod se přenese ze stavu Cubitu.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Null znamená neznámý důvod, nikoli úspěch; textDuvodu má vlastní fallback.

**Volající a návaznosti:** _Chyba.build a jeho věta textDuvodu.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-7335c40b5a3ca978"></a>

### `_Obsah.state`

**Místní FIELD ID:** `FIELD-7335c40b5a3ca978` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:114–114`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DarovaniState state;
```

**Účel:** Snímek řídicího stavu pro dostupnost ovládání a balíčky.

**Vstupy:** DarovaniState. Required DarovaniState z BlocBuilder; read-only final reference.

**Výstup:** Hodnota pole _Obsah.state; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required DarovaniState z BlocBuilder; read-only final reference.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Nemá vlastní request generation a seznam může být prázdný po potlačené chybě seznamu.

**Volající a návaznosti:** _Obsah.build čte pracuje, balicky a kodVTelefonu.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-2f794f6c301fd04c"></a>

### `_Obsah.status`

**Místní FIELD ID:** `FIELD-2f794f6c301fd04c` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:115–115`

**SHA-256 zdroje:** `a34335f851190ef480ce959360cd9f64194819eacb6d3d5fdcfccdeba1a304db`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DonationStatus status;
```

**Účel:** Nenull snímek hlavního serverového stavu.

**Vstupy:** DonationStatus. Required DonationStatus předaný až po null kontrole v _DarovaniView.builder.

**Výstup:** Hodnota pole _Obsah.status; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required DonationStatus předaný až po null kontrole v _DarovaniView.builder.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Nemusí být aktuální při dalších await; indikátory nejsou doklad konfigurace živých služeb.

**Volající a návaznosti:** Nadpis, termíny, capability, kontaktní popisky a _odvolat.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-f5e6dda2d1c0c0e5"></a>

### `_BalicekKarta.balicek`

**Místní FIELD ID:** `FIELD-f5e6dda2d1c0c0e5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:432–432`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DonationPackage balicek;
```

**Účel:** Model jednoho datového nebo revokačního balíčku.

**Vstupy:** DonationPackage. Required DonationPackage z přijatého seznamu.

**Výstup:** Hodnota pole _BalicekKarta.balicek; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required DonationPackage z přijatého seznamu.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** ID i metadata mohou chybět; modelový stav neprokazuje čitelnost souboru.

**Volající a návaznosti:** build a _odeslat/_sdilet/_nahled/_smazat.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-738a5413723f7daa"></a>

### `_BalicekKarta.busy`

**Místní FIELD ID:** `FIELD-738a5413723f7daa` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:433–433`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final bool busy;
```

**Účel:** Příznak právě obalené operace Cubitu pro zneaktivnění karty.

**Vstupy:** bool. Required bool od state.pracuje rodiče.

**Výstup:** Hodnota pole _BalicekKarta.busy; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required bool od state.pracuje rodiče.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Není serverový zámek; může skončit před následnou obnovou.

**Volající a návaznosti:** onPressed brány share/preview/send/delete.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-4713bdb9b35b4527"></a>

### `_BalicekKarta.jazyk`

**Místní FIELD ID:** `FIELD-4713bdb9b35b4527` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:434–434`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final String jazyk;
```

**Účel:** Jazykový code pro místní datum a velikost.

**Vstupy:** String. Required String z locale.languageCode.

**Výstup:** Hodnota pole _BalicekKarta.jazyk; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required String z locale.languageCode.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Jiný code než en používá neanglickou větev; není časové pásmo ani locale kompletního formátovacího enginu.

**Volající a návaznosti:** formatDatum a formatVelikost v build.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-3431091a4b557fcf"></a>

### `_OdvolanoDialog.vysledek`

**Místní FIELD ID:** `FIELD-3431091a4b557fcf` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:650–650`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DonationRevokeResult vysledek;
```

**Účel:** Výsledek revoke zachycený před otevřením výsledkového dialogu.

**Vstupy:** DonationRevokeResult. Required DonationRevokeResult z úspěšné větve _Obsah._odvolat.

**Výstup:** Hodnota pole _OdvolanoDialog.vysledek; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required DonationRevokeResult z úspěšné větve _Obsah._odvolat.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Stateless dialog ho po send/refresh sám nenahradí; nullable počet není nula a revoked se samostatně neověřuje.

**Volající a návaznosti:** build, ruční údaje a sdílecí větev.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-d902a6d4a0c72a5d"></a>

### `_OdvolanoDialog.cubit`

**Místní FIELD ID:** `FIELD-d902a6d4a0c72a5d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:651–651`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DarovaniCubit cubit;
```

**Účel:** Stejný řadič hlavní stránky pro navazující předání odvolání.

**Vstupy:** DarovaniCubit. Required instance předaná rodičem; nevzniká nový vlastněný Cubit.

**Výstup:** Hodnota pole _OdvolanoDialog.cubit; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required instance předaná rodičem; nevzniká nový vlastněný Cubit.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Jeho stav není v dialogu odebírán přes BlocBuilder a tlačítka nejsou místně busy-gated.

**Volající a návaznosti:** Odeslat odvolání a Sdílet odvolací zprávu.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-2129beeb2ed6596f"></a>

### `_ZmenaNastaveniPage.status`

**Místní FIELD ID:** `FIELD-2129beeb2ed6596f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:754–754`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
final DonationStatus status;
```

**Účel:** Výchozí model pro otevřený editor.

**Vstupy:** DonationStatus. Required DonationStatus z původního _Obsah.

**Výstup:** Hodnota pole _ZmenaNastaveniPage.status; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Required DonationStatus z původního _Obsah.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Při otevření už může být zastaralý, nejde o nově načtenou konfiguraci.

**Volající a návaznosti:** Late inicializátory State, katalog a capability.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-4df44b1be6e35b3f"></a>

### `_ZmenaNastaveniPageState._vyber`

**Místní FIELD ID:** `FIELD-4df44b1be6e35b3f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:761–761`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late Map<String, bool> _vyber = widget.status.vychoziVyber();
```

**Účel:** Rozpracovaná mapa kategorií editoru.

**Vstupy:** Map<String, bool>. Late Map<String,bool> z widget.status.vychoziVyber; onZmena nahradí kopií {..._vyber,k:v}.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._vyber; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late Map<String,bool> z widget.status.vychoziVyber; onZmena nahradí kopií {..._vyber,k:v}.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Prochází pouze katalog. Při prázdném/nečitelném katalogu se jádro nevymýšlí; změna je místní až do Uložit.

**Volající a návaznosti:** KategoriePrepinace, any gate a _ulozit.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-897de0255cff8bcd"></a>

### `_ZmenaNastaveniPageState._interval`

**Místní FIELD ID:** `FIELD-897de0255cff8bcd` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:762–762`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late int _interval = widget.status.vychoziInterval;
```

**Účel:** Rozpracovaný interval ve dnech.

**Vstupy:** int. Late int z modelového vychoziInterval: uložené 1/7/30, jinak kDonationDefaultInterval = 1 (do 5. 11. 2026 sedm). Čip přiřadí zvolené d.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._interval; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late int z modelového vychoziInterval: uložené 1/7/30, jinak kDonationDefaultInterval = 1 (do 5. 11. 2026 sedm). Čip přiřadí zvolené d.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Editor stále nabízí 1/7/30; průvodcovský fallback kDonationWizardInterval je jiná konstanta, i když má dnes stejnou hodnotu 1. Není skutečný čas odeslání.

**Volající a návaznosti:** ChoiceChip selected a payload _ulozit.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-6f3d836bc672ba1b"></a>

### `_ZmenaNastaveniPageState._ukladam`

**Místní FIELD ID:** `FIELD-6f3d836bc672ba1b` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:763–763`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
bool _ukladam = false;
```

**Účel:** Lokální indikátor ukládání editoru.

**Vstupy:** bool. Bool začíná false; _ulozit nastaví true, po návratu a mounted false.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._ukladam; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Bool začíná false; _ulozit nastaví true, po návratu a mounted false.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Neočekávaná propagovaná výjimka může hodnotu ponechat true; není totožná s Cubit.pracuje.

**Volající a návaznosti:** Povolení kategorií/kontaktu/čipů a Save.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-4ae5682e0fe99abe"></a>

### `_BalicekKarta.schranka`

**Místní FIELD ID:** `FIELD-4ae5682e0fe99abe` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:436–438`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
/// F9-S: server má nastavenou přijímací schránku (`dropbox_configured`).
  /// `false` i u staršího serveru ⇒ tlačítko „Odeslat teď" se neukáže.
  final bool schranka;
```

**Účel:** Známý příznak přijímací schránky pro nabídku send.

**Vstupy:** bool. Optional bool default false; rodič předává status.dropboxConfigured ?? false.

**Výstup:** Hodnota pole _BalicekKarta.schranka; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Optional bool default false; rodič předává status.dropboxConfigured ?? false.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Null podpora se již zde nerozliší od false; nejde o test dosažitelnosti.

**Volající a návaznosti:** build podmínka Odeslat teď/odvolání.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-07da6e487c6ae640"></a>

### `_OdvolanoDialog.schranka`

**Místní FIELD ID:** `FIELD-07da6e487c6ae640` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:653–655`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
/// F9-S: server má přijímací schránku ⇒ nabídnout „Odeslat odvolání do
  /// schránky" (jinak dál jen sdílení souboru).
  final bool schranka;
```

**Účel:** Schránková schopnost zachycená ještě před odvoláním.

**Vstupy:** bool. Optional bool default false; rodič uloží status.dropboxConfigured ?? false před revoke.

**Výstup:** Hodnota pole _OdvolanoDialog.schranka; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Optional bool default false; rodič uloží status.dropboxConfigured ?? false před revoke.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Po obnově se v tomto dialogu automaticky neaktualizuje; sama nezaručuje podporu endpointu.

**Volající a návaznosti:** build nabídka send vedle původního ready balíčku.

**Čas a souběh:** Final reference konkrétního widgetového snímku; není hlubokou kopií modelu nebo živou synchronizací.

<a id="field-9acd9033e66b3fae"></a>

### `_ZmenaNastaveniPageState._ukazKontakt`

**Místní FIELD ID:** `FIELD-9acd9033e66b3fae` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:766–766`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late final bool _ukazKontakt = widget.status.settings.contactOptIn != null;
```

**Účel:** Capability zobrazení volby kontaktu.

**Vstupy:** bool. Late final bool podle widget.status.settings.contactOptIn != null.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._ukazKontakt; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late final bool podle widget.status.settings.contactOptIn != null.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** False znamená skrytou neznámou podporu, nikoli uložený nesouhlas uživatele.

**Volající a návaznosti:** KontaktVolby, emailOk gate a nullable parametr _ulozit.

**Čas a souběh:** Late final snímek inicializovaný jednou; pozdější serverovou změnu sám nepřebírá.

<a id="field-ba4f8c5f8326ede1"></a>

### `_ZmenaNastaveniPageState._ukazDomacnost`

**Místní FIELD ID:** `FIELD-ba4f8c5f8326ede1` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:767–768`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late final bool _ukazDomacnost =
      widget.status.settings.shareHousehold != null;
```

**Účel:** Capability zobrazení volby domácnosti.

**Vstupy:** bool. Late final bool podle widget.status.settings.shareHousehold != null.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._ukazDomacnost; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late final bool podle widget.status.settings.shareHousehold != null.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Nečte skutečný household identifikátor a nemění se podle pozdějšího statusu.

**Volající a návaznosti:** KontaktVolby a nullable parametr domácnosti _ulozit.

**Čas a souběh:** Late final snímek inicializovaný jednou; pozdější serverovou změnu sám nepřebírá.

<a id="field-6d784dba661c3b4d"></a>

### `_ZmenaNastaveniPageState._kontakt`

**Místní FIELD ID:** `FIELD-6d784dba661c3b4d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:769–769`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late bool _kontakt = widget.status.settings.contactOptIn ?? false;
```

**Účel:** Rozpracovaná volba připojení kontaktní adresy.

**Vstupy:** bool. Late bool z contactOptIn ?? false; onKontakt ji mění místně.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._kontakt; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late bool z contactOptIn ?? false; onKontakt ji mění místně.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Dříve uložená true se obnoví; nejde vždy o nově vypnutou volbu. Při true a známé capability je třeba emailOk.

**Volající a návaznosti:** KontaktVolby, Save gate a _ulozit.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-af46fea59091df5d"></a>

### `_ZmenaNastaveniPageState._email`

**Místní FIELD ID:** `FIELD-af46fea59091df5d` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:770–770`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late String _email = widget.status.settings.contactEmail ?? '';
```

**Účel:** Rozpracovaný kontaktní text.

**Vstupy:** String. Late String z contactEmail ?? prázdný text; onEmail přiřazuje text bez místního trim.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._email; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late String z contactEmail ?? prázdný text; onEmail přiřazuje text bez místního trim.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Adresu nelze označit za anonymní údaj; trim a selektivní payload provede až API klient.

**Volající a návaznosti:** KontaktVolby, emailOk a _ulozit.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

<a id="field-d47ab27ee5dde107"></a>

### `_ZmenaNastaveniPageState._domacnost`

**Místní FIELD ID:** `FIELD-d47ab27ee5dde107` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_page.dart:771–771`

**SHA-256 zdroje:** `0067d570cc7399b6be4a39ec5550e49701d5018bfca1d579cfa4b8de07c51b9f`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
late bool _domacnost = widget.status.settings.shareHousehold ?? false;
```

**Účel:** Rozpracovaná volba společného domácnostního označení.

**Vstupy:** bool. Late bool z shareHousehold ?? false; onDomacnost mění místně.

**Výstup:** Hodnota pole _ZmenaNastaveniPageState._domacnost; doplňkový FIELD kontrakt, nikoli další funkce.

**Postup:** Late bool z shareHousehold ?? false; onDomacnost mění místně.

**Vedlejší účinky:** Samotné pole neprovádí I/O; změny UI nebo volání callbacku mají samostatné uvedené čtenáře.

**Chyby a meze:** Mobil zde identifikátor nevytváří ani neověřuje rodinný vztah.

**Volající a návaznosti:** KontaktVolby a _ulozit.

**Čas a souběh:** Místní mutable stav konkrétní obrazovky; účinky nastávají až v uvedené obsluze, bez vlastní serverové transakce.

