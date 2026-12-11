# Texty, kategorie a karta odvolacího kódu

[Uživatelský postup](../../uzivatel/darovani-dat.md) · [Technický tok](../../technika/darovani-dat-mobil.md)

Tato reference popisuje 33 jednotlivých definic a 9 doplňkových polí. Aktuální stavová/dokumentová delta má vlastní čtyřsouborový zdrojový snímek a jediný nový pasivní syntax AST. Původní ID se zachovávají podle události a těla; pole se nepřičítají jako funkce. Nesouvisející přijaté karty mají své původní důkazy. [Stav a dokumenty](../../technika/darovani-dat-obrazovky-a-dokumenty.md) · [Dostupnost vydání](../../zmeny/vydani.md).

- [Datové modely a REST klient darování](darovani-dat-modely-a-api.md)
- [Řízení stavu a trezor odvolacího kódu](darovani-dat-rizeni.md)
- [Hlavní stránka a změna nastavení darování](darovani-dat-stranka.md)
- [Sedmikrokový průvodce darováním](darovani-dat-pruvodce.md)
- [Zdrojové testy mobilního darování](darovani-dat-testy.md)

## Jednotlivé definice

<a id="symbol-9fe6c987acc25113"></a>

### `textDuvodu`

**ID:** `SYMBOL-9fe6c987acc25113` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:11–76`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textDuvodu(AppLocalizations l10n, String? kod)
```

**Účel:** Převede stavový důvod darování na srozumitelnou lokalizovanou větu.

**Vstupy:** AppLocalizations a String? kod.

**Výstup:** Lokalizovaný String.

**Postup:** Null, prázdno a nevime mají Nevíme proč; přesný switch rozpoznává také schránkové důvody, not_revoked/no_identity/documents_unavailable/cycle_data_not_collected/cycle_consent_missing a místní server_unsupported/spojeni. Neznámý kód předá f9DuvodNeznamy(kod).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Text není ověřením skutečné konfigurace serveru; neznámý kód se výslovně předává do přeloženého vysvětlení.

**Volající a návaznosti:** Stavová a dokumentová stránka, průvodce, textOdeslaniOdvolani, snackbary a chybové karty; kDonationReasonCodes není v této funkci čten.

**Čas a souběh:** Synchronní překlad aktuálně předaného kódu.

<a id="symbol-63ebc3f019175feb"></a>

### `nazevKategorie`

**ID:** `SYMBOL-63ebc3f019175feb` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:99–135`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String nazevKategorie(AppLocalizations l10n, String klic)
```

**Účel:** Zobrazí název známé datové kategorie.

**Vstupy:** Lokalizace a klíč kategorie.

**Výstup:** String.

**Postup:** Switch pro šest základních a devět známých volitelných kategorií včetně cycle; neznámý klíč předá f9KatNeznama(klic).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Název kategorie není důkaz sběru konkrétních dat. Cycle může být v UI pojmenovaná, i když aplikace menstruační data nyní nesbírá; původ dat musí doložit serverový kontrakt.

**Volající a návaznosti:** KategoriePrepinace.

**Čas a souběh:** Synchronní.

<a id="symbol-23fafa6a88e77509"></a>

### `textRizika`

**ID:** `SYMBOL-23fafa6a88e77509` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:137–148`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textRizika(AppLocalizations l10n, DonationRisk r)
```

**Účel:** Pojmenuje deklarovanou úroveň rizika kategorie.

**Vstupy:** Lokalizace a DonationRisk r.

**Výstup:** Text nízké/střední/vysoké/neznámé.

**Postup:** Úplný switch enumu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není klinickým skóre nebo zárukou anonymity.

**Volající a návaznosti:** KategoriePrepinace.

**Čas a souběh:** Synchronní.

<a id="symbol-a3da83fa3dfe52eb"></a>

### `textStavuBalicku`

**ID:** `SYMBOL-a3da83fa3dfe52eb` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:150–166`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textStavuBalicku(AppLocalizations l10n, String? stav)
```

**Účel:** Pojmenuje stav záznamu balíčku.

**Vstupy:** Lokalizace a String? status.

**Výstup:** String pro building, ready, sent, failed, deleted, deleted_revoked nebo parametrizované neznámé.

**Postup:** Switch přes šest známých stavů včetně sent; jiný stav předá f9BalicekStavNeznamy(stav??otazník).

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nerozhoduje o dostupnosti samotného souboru; neznámý stav není automaticky ready.

**Volající a návaznosti:** _BalicekKarta.

**Čas a souběh:** Synchronní stavový štítek bez obnovy serveru.

<a id="symbol-30ba39c2b44b7b08"></a>

### `textIntervalu`

**ID:** `SYMBOL-30ba39c2b44b7b08` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:168–178`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textIntervalu(AppLocalizations l10n, int dni)
```

**Účel:** Převede počet dnů na popis četnosti.

**Vstupy:** Lokalizace a int dny.

**Výstup:** Text denně/týdně/měsíčně nebo parametrizované N dnů.

**Postup:** Rozlišuje 1, 7 a 30; ostatní hodnoty předá obecnému textu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Formátování nevaliduje interval; například záporná hodnota nezpůsobí místní výjimku.

**Volající a návaznosti:** Průvodce a změna nastavení.

**Čas a souběh:** Synchronní; skutečný termín přináší server zvlášť.

<a id="symbol-68c76e92e12f7390"></a>

### `formatDatum`

**ID:** `SYMBOL-68c76e92e12f7390` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:180–189`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String formatDatum(DateTime d, String jazyk)
```

**Účel:** Formátuje datum bez času v místním časovém pásmu.

**Vstupy:** Nenulový DateTime d a String jazyk.

**Výstup:** Krátký datumový String bez času.

**Postup:** Převede d.toLocal; en rok-měsíc-den s dvoumístným měsícem/dnem, ostatní den. měsíc. rok s mezerami.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ztrácí čas a zónu; nejde o údaj o dokončení přenosu.

**Volající a návaznosti:** Stránka, průvodce a karty.

**Čas a souběh:** Zobrazení závisí na lokálním pásmu zařízení.

<a id="symbol-d7250253a7273a0e"></a>

### `formatVelikost`

**ID:** `SYMBOL-d7250253a7273a0e` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:191–202`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String formatVelikost(int bajty, String jazyk)
```

**Účel:** Převede bajty na čitelný text s desetinnými jednotkami.

**Vstupy:** Int bajty a String jazyk; hodnota 0 je přípustný vstup a zobrazí se jako 0 B.

**Výstup:** Text s jednotkou B, kB nebo MB.

**Postup:** Prahy 1000 a 1000000; kB/MB jedno desetinné místo. Pro en text beze změny, pro jiný jazyk nahradí tečky čárkami.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Neomezuje velikost stahování ani neodmítá záporné hodnoty; GB nemá samostatnou větev.

**Volající a návaznosti:** _BalicekKarta.

**Čas a souběh:** Synchronní, zaokrouhlení je pouze prezentační.

<a id="symbol-55896e0a7a145a70"></a>
### `KategoriePrepinace`

**ID:** `SYMBOL-55896e0a7a145a70` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:8–120`

```dart
class KategoriePrepinace extends StatelessWidget
```

**Účel:** Zobrazí katalog kategorií a povinné informace o rozsahu darování.

**Vstupy:** Katalog serveru, mapa výběru, onZmena a povoleno.

**Výstup:** Sloupec přepínačů s riziky a vysvětleními.

**Postup:** Povinné jádro vynutí zapnuté a uzamčené; ostatní hodnoty bere z mapy.

**Vedlejší účinky:** Při interakci předá změnu rodiči; samotný build neposílá nastavení.

**Chyby a meze:** Riziko je údaj o soukromí. Chybějící katalog nevytvoří šest položek; neznámý klíč zobrazí lokalizovaný fallback s tímto klíčem.

**Volající a návaznosti:** Průvodce kategoriemi a změna nastavení.

**Čas a souběh:** Výběr patří rodiči; komponenta nemá HTTP ani vlastní zámek.

<a id="symbol-df5c3bde43076de8"></a>
### `KategoriePrepinace.new`

**ID:** `SYMBOL-df5c3bde43076de8` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:14–20`

```dart
const KategoriePrepinace({
    super.key,
    required this.katalog,
    required this.vyber,
    required this.onZmena,
    this.povoleno = true,
  })
```

**Účel:** Předá podklady a callback seznamu kategorií.

**Vstupy:** required katalog, vyber, onZmena; povoleno=true.

**Výstup:** KategoriePrepinace.

**Postup:** Uloží final reference a výchozí příznak povolení.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Mapu a seznam hluboce nekopíruje.

**Volající a návaznosti:** _krokKategorie a stránka nastavení.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-ea936a4d39f58f5a"></a>
### `KategoriePrepinace.ikonaRizika`

**ID:** `SYMBOL-ea936a4d39f58f5a` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:27–38`

```dart
static IconData ikonaRizika(DonationRisk r)
```

**Účel:** Přiřadí úrovni rizika rozlišitelný tvar.

**Vstupy:** DonationRisk.

**Výstup:** IconData.

**Postup:** Nízké kruh, střední trojúhelník, vysoké výstraha, neznámé otazník.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Ikona není výpočtem bezpečnosti nebo anonymity.

**Volající a návaznosti:** KategoriePrepinace.build.

**Čas a souběh:** Synchronní úplný switch enumu.

<a id="symbol-6b2c5e4b8a03bbdd"></a>
### `KategoriePrepinace.barvaRizika`

**ID:** `SYMBOL-6b2c5e4b8a03bbdd` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:40–51`

```dart
static Color barvaRizika(DonationRisk r, ColorScheme s)
```

**Účel:** Doplní k ikoně rizika barvu.

**Vstupy:** DonationRisk a ColorScheme.

**Výstup:** Color.

**Postup:** Nízké `SemanticColors.darRizikoNizke` (0xFF43A047, stejná hodnota jako dřívější green 600), střední `SemanticColors.darRizikoStredni` (0xFFFFA000, dřívější amber 700), vysoké theme.error, neznámé theme.outline.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Barva nemá léčebný význam a není jediným nositelem údaje.

**Volající a návaznosti:** KategoriePrepinace.build.

**Čas a souběh:** Synchronní závislost na tématu.

<a id="symbol-08d60484bfa30f0f"></a>
### `KategoriePrepinace.build`

**ID:** `SYMBOL-08d60484bfa30f0f` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:53–119`

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví všechny přepínače v pořadí katalogu.

**Vstupy:** BuildContext a hodnoty widgetu.

**Výstup:** Column se SwitchListTile, jádrem a informačními kartami.

**Postup:** Povinné položky mají true a null onChanged; ostatní vyber[key]??false. hasData==false přidá šedý popis.

**Vedlejší účinky:** Zaregistruje onZmena, nevykonává HTTP.

**Chyby a meze:** Null hasData není stejný jako false; neznámou kategorii přeloží fallback klíčem.

**Volající a návaznosti:** Flutter build v průvodci a nastavení.

**Čas a souběh:** V průběhu povoleno=false jsou všechny přepínače uzamčeny.

<a id="symbol-329fcfc094ed1e82"></a>
### `KategoriePrepinace.build.@any:1`

**ID:** `SYMBOL-329fcfc094ed1e82` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:60–60`

```dart
(c)
```

**Stálá role callbacku:** `donation.mobile.kategorie-prepinace.rozhodne-zda-ukazat-vysvetleni-uzamceneho-jadra`

**Účel:** Rozhodne, zda ukázat vysvětlení uzamčeného jádra.

**Vstupy:** Jedna DonationCategory z katalog.any.

**Výstup:** c.povinna.

**Postup:** Vrátí povinnost položky; any skončí u první true.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nekontroluje úplnost celého šestiprvkového jádra.

**Volající a návaznosti:** KategoriePrepinace.build.

**Čas a souběh:** Synchronní predikát při vykreslení.

<a id="symbol-1c46be5cf5c0ed17"></a>
### `KategoriePrepinace.build.@callback:1`

**ID:** `SYMBOL-1c46be5cf5c0ed17` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:79–79`

```dart
(v)
```

**Stálá role callbacku:** `donation.mobile.kategorie-prepinace.preda-novou-hodnotu-volitelne-kategorie-rodici`

**Účel:** Předá novou hodnotu volitelné kategorie rodiči.

**Vstupy:** Bool v a zachycené c.key.

**Výstup:** Volání onZmena.

**Postup:** Callback vzniká jen při povoleno && !c.povinna.

**Vedlejší účinky:** Rodič může změnit mapu výběru.

**Chyby a meze:** Nepovoluje odemknout jádro a sám nic neposílá serveru.

**Volající a návaznosti:** SwitchListTile.onChanged.

**Čas a souběh:** Synchronní UI událost bez vlastní debounce.

<a id="symbol-ffcfa7bd394d08b9"></a>
### `NazvyJidelInfo`

**ID:** `SYMBOL-ffcfa7bd394d08b9` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:122–143`

```dart
class NazvyJidelInfo extends StatelessWidget
```

**Účel:** Trvale připomíná, že názvy jídel jsou součástí balíčku.

**Vstupy:** Lokalizace a barevné téma.

**Výstup:** Informační řádek s ikonou jídla.

**Postup:** Zobrazuje f9NazvyJidel.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nejde o další přepínač vypnutí názvů; poznámky mají jinou smlouvu.

**Volající a návaznosti:** Účel, kategorie a náhled průvodce i změna nastavení skrze KategoriePrepinace.

**Čas a souběh:** Synchronní statická informace.

<a id="symbol-b4e06b1e5cd1d2b4"></a>
### `NazvyJidelInfo.new`

**ID:** `SYMBOL-b4e06b1e5cd1d2b4` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:125–125`

```dart
const NazvyJidelInfo({super.key})
```

**Účel:** Vytvoří informační widget o názvech jídel.

**Vstupy:** Volitelný key.

**Výstup:** NazvyJidelInfo.

**Postup:** Const konstrukce bez datového dotazu.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nevytváří kopii skutečného exportu.

**Volající a návaznosti:** Průvodce a KategoriePrepinace.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-eb50b92fcd2a542a"></a>
### `NazvyJidelInfo.build`

**ID:** `SYMBOL-eb50b92fcd2a542a` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:127–142`

```dart
Widget build(BuildContext context)
```

**Účel:** Vykreslí přeloženou větu o názvech jídel a poznámkách.

**Vstupy:** BuildContext.

**Výstup:** Padding, Row, ikona restaurant_menu a Expanded Text.

**Postup:** Použije lokalizaci a scheme.primary.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Vyžaduje dostupné AppLocalizations; text není náhradou souhlasu.

**Volající a návaznosti:** Flutter build.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-c7ce2e2ffe06b221"></a>
### `OdvolaciKodKarta`

**ID:** `SYMBOL-c7ce2e2ffe06b221` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:8–34`

```dart
class OdvolaciKodKarta extends StatefulWidget
```

**Účel:** Zobrazuje jednorázově obdržený kód a způsoby jeho uchování.

**Vstupy:** Kód, úložiště, výsledek automatického uložení a volitelné sdílení textu.

**Výstup:** Stateful karta s kopírováním, sdílením a případně opakovaným uložením.

**Postup:** Lokálně sleduje úspěch ukládání; samotný kód poskytuje rodič.

**Vedlejší účinky:** Interakce mohou použít schránku, trezor a sdílecí plugin.

**Chyby a meze:** Nemá callback aktualizující rodičovský _kodUlozen.

**Volající a návaznosti:** Šestý, kódový krok průvodce (index 5).

**Čas a souběh:** Lokální příznak není součástí transakce enable.

<a id="symbol-51988622f88aca47"></a>
### `OdvolaciKodKarta.new`

**ID:** `SYMBOL-51988622f88aca47` · **Druh:** constructor · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:15–21`

```dart
const OdvolaciKodKarta({
    super.key,
    required this.kod,
    required this.uloziste,
    this.uzUlozeno = false,
    this.sdilejText,
  })
```

**Účel:** Předá kód a obsluhu jeho uchování kartě.

**Vstupy:** required kod a uloziste; uzUlozeno=false; sdilejText?.

**Výstup:** OdvolaciKodKarta.

**Postup:** Přiřadí final pole; nic nekopíruje do trezoru.

**Vedlejší účinky:** Žádné při konstrukci.

**Chyby a meze:** Prázdný kód konstruktor neodmítne; rodič rozhoduje, zda kartu vůbec vytvoří.

**Volající a návaznosti:** _krokKod.

**Čas a souběh:** Synchronní konstrukce.

<a id="symbol-63f113c54c39ee84"></a>
### `OdvolaciKodKarta.createState`

**ID:** `SYMBOL-63f113c54c39ee84` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:32–33`

```dart
State<OdvolaciKodKarta> createState()
```

**Účel:** Vytvoří místní stav uložení kódu.

**Vstupy:** Aktuální widget.

**Výstup:** _OdvolaciKodKartaState.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Žádné pluginové volání.

**Chyby a meze:** Není zde předání výsledku zpět do průvodce.

**Volající a návaznosti:** Flutter mount karty.

**Čas a souběh:** Stav žije do odstranění widgetu.

<a id="symbol-acc962810affac1c"></a>
### `_OdvolaciKodKartaState`

**ID:** `SYMBOL-acc962810affac1c` · **Druh:** class · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:36–133`

```dart
class _OdvolaciKodKartaState extends State<OdvolaciKodKarta>
```

**Účel:** Obsluhuje kopírování, sdílení a ruční opakování zápisu.

**Vstupy:** widget.kod, uloziste, sdilejText a uzUlozeno.

**Výstup:** UI se změnou místního _ulozeno.

**Postup:** Inicializuje _ulozeno jednou z widget.uzUlozeno.

**Vedlejší účinky:** Deleguje schránku, share a trezor.

**Chyby a meze:** Nemá didUpdateWidget ani vlastní příznak probíhající akce; rodičovský příznak se nezmění.

**Volající a návaznosti:** OdvolaciKodKarta.createState.

**Čas a souběh:** Souběžné klepnutí není vlastní logikou blokováno.

<a id="symbol-509b1f4f0ebb32db"></a>
### `_OdvolaciKodKartaState._snack`

**ID:** `SYMBOL-509b1f4f0ebb32db` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:39–41`

```dart
void _snack(String text)
```

**Účel:** Zobrazí krátkou zprávu o práci s kódem.

**Vstupy:** Text.

**Výstup:** Bez návratové hodnoty.

**Postup:** ScaffoldMessenger.of(context).showSnackBar.

**Vedlejší účinky:** UI zpráva.

**Chyby a meze:** Sama nekontroluje mounted; volající jej po await kontrolují při kopii a uložení.

**Volající a návaznosti:** _kopirovat a _ulozit.

**Čas a souběh:** Synchronní zobrazení.

<a id="symbol-40208eee53ba4daa"></a>
### `_OdvolaciKodKartaState._kopirovat`

**ID:** `SYMBOL-40208eee53ba4daa` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:43–46`

```dart
Future<void> _kopirovat(AppLocalizations l10n)
```

**Účel:** Zkopíruje kód do systémové schránky.

**Vstupy:** Lokalizace; kód z widgetu.

**Výstup:** `Future<void>`.

**Postup:** Await Clipboard.setData, potom při mounted zpráva o zkopírování.

**Vedlejší účinky:** Mění obsah schránky.

**Chyby a meze:** Nemá vlastní catch; schránka není potvrzení bezpečné zálohy nebo doručení.

**Volající a návaznosti:** Tlačítko Kopírovat.

**Čas a souběh:** Po await se ověřuje pouze mounted, ne účet.

<a id="symbol-7ae62119cf0a2ca8"></a>
### `_OdvolaciKodKartaState._sdilet`

**ID:** `SYMBOL-7ae62119cf0a2ca8` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:48–55`

```dart
Future<void> _sdilet(AppLocalizations l10n)
```

**Účel:** Předá kód systémovému nebo injektovanému sdílení textu.

**Vstupy:** Lokalizace, kód a volitelná funkce.

**Výstup:** `Future<void>`.

**Postup:** Použije sdilejText, jinak Share.share s předmětem f9KodSdiletPredmet.

**Vedlejší účinky:** Otevírá sdílení citlivého odvolacího kódu.

**Chyby a meze:** Bez vlastního catch a bez potvrzení příjmu; příjemce vybírá uživatel.

**Volající a návaznosti:** Tlačítko Sdílet na kartě kódu.

**Čas a souběh:** Await pluginu neověřuje následné doručení.

<a id="symbol-42dc3bccf09df633"></a>
### `_OdvolaciKodKartaState._ulozit`

**ID:** `SYMBOL-42dc3bccf09df633` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:57–62`

```dart
Future<void> _ulozit(AppLocalizations l10n)
```

**Účel:** Zopakuje neúspěšné automatické uložení kódu.

**Vstupy:** Lokalizace a widget.kod.

**Výstup:** `Future<void>`, místní příznak a zpráva.

**Postup:** Await uloziste.uloz; při mounted nastaví _ulozeno=ok a zobrazí odpovídající zprávu.

**Vedlejší účinky:** Zápis trezoru a stav karty.

**Chyby a meze:** False není výjimka; úspěšné opakování neaktualizuje rodičovské _kodUlozen používané varováním při odchodu.

**Volající a návaznosti:** Tlačítko Uložit do telefonu.

**Čas a souběh:** Nemá vlastní busy guard; změna účtu může proběhnout během await.

<a id="symbol-c3bcdca550992900"></a>
### `_OdvolaciKodKartaState._ulozit.@setState:1`

**ID:** `SYMBOL-c3bcdca550992900` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:60–60`

```dart
()
```

**Stálá role callbacku:** `donation.mobile.odvolaci-kod-karta.promitne-vysledek-rucniho-zapisu-pouze-do-karty`

**Účel:** Promítne výsledek ručního zápisu pouze do karty.

**Vstupy:** Zachycené bool ok.

**Výstup:** Přiřazení _ulozeno.

**Postup:** Nastaví _ulozeno=ok.

**Vedlejší účinky:** Vyvolá překreslení karty.

**Chyby a meze:** Nezmění rodičovskou proměnnou průvodce.

**Volající a návaznosti:** _ulozit po mounted kontrole.

**Čas a souběh:** Synchronní setState tělo.

<a id="symbol-1514d295b22bcf02"></a>
### `_OdvolaciKodKartaState.build`

**ID:** `SYMBOL-1514d295b22bcf02` · **Druh:** method · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:64–132`

```dart
Widget build(BuildContext context)
```

**Účel:** Sestaví viditelný kód a tři způsoby uchování.

**Vstupy:** BuildContext, widget.kod a _ulozeno.

**Výstup:** Card s SelectableText, Wrap tlačítek a stavovým řádkem.

**Postup:** Kopírovat a Sdílet jsou stále; Uložit jen při !_ulozeno; stav barvou i textem.

**Vedlejší účinky:** Registruje callbacky; při build nedělá pluginové operace.

**Chyby a meze:** Žádné busy blokování; viditelný kód vyžaduje ohleduplné pořizování případného snímku.

**Volající a návaznosti:** Flutter build karty průvodce.

**Čas a souběh:** UI čte místní příznak, nikoli nové čtení trezoru.

<a id="symbol-30cc2e52bcc2cb68"></a>
### `_OdvolaciKodKartaState.build.@onPressed:1`

**ID:** `SYMBOL-30cc2e52bcc2cb68` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:93–93`

```dart
()
```

**Stálá role callbacku:** `donation.mobile.odvolaci-kod-karta.spusti-kopirovani-z-viditelne-karty`

**Účel:** Spustí kopírování z viditelné karty.

**Vstupy:** Zachycená lokalizace.

**Výstup:** Future _kopirovat.

**Postup:** Deleguje jedinou akci.

**Vedlejší účinky:** Schránku mění až _kopirovat.

**Chyby a meze:** Chyba není zachycena tímto callbackem.

**Volající a návaznosti:** OutlinedButton f9_kod_kopirovat.

**Čas a souběh:** Bez blokování opakování.

<a id="symbol-03303299d531dbdd"></a>
### `_OdvolaciKodKartaState.build.@onPressed:2`

**ID:** `SYMBOL-03303299d531dbdd` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:99–99`

```dart
()
```

**Stálá role callbacku:** `donation.mobile.odvolaci-kod-karta.spusti-sdileni-textoveho-kodu`

**Účel:** Spustí sdílení textového kódu.

**Vstupy:** Zachycená lokalizace.

**Výstup:** Future _sdilet.

**Postup:** Deleguje systémové nebo injektované sdílení.

**Vedlejší účinky:** Může otevřít share sheet.

**Chyby a meze:** Nepotvrzuje doručení příjemci.

**Volající a návaznosti:** OutlinedButton f9_kod_sdilet.

**Čas a souběh:** Bez vlastního zámku.

<a id="symbol-81831d16d18e3cdd"></a>
### `_OdvolaciKodKartaState.build.@onPressed:3`

**ID:** `SYMBOL-81831d16d18e3cdd` · **Druh:** callback · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:106–106`

```dart
()
```

**Stálá role callbacku:** `donation.mobile.odvolaci-kod-karta.spusti-opakovany-zapis-kodu-do-telefonu`

**Účel:** Spustí opakovaný zápis kódu do telefonu.

**Vstupy:** Zachycená lokalizace.

**Výstup:** Future _ulozit.

**Postup:** Deleguje zápis pouze když je tlačítko přítomno.

**Vedlejší účinky:** Může zapisovat trezor.

**Chyby a meze:** Dostupnost tlačítka vychází z místního false, nikoli z nového čtení trezoru.

**Volající a návaznosti:** OutlinedButton f9_kod_ulozit.

**Čas a souběh:** Bez vlastního zámku.

<a id="symbol-011173ed4ecf3bb2"></a>

### `textOdeslani`

**ID:** `SYMBOL-011173ed4ecf3bb2` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:78–80`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textOdeslani(AppLocalizations l10n, DonationSendResult r)
```

**Účel:** Vybere krátkou větu po datovém send požadavku.

**Vstupy:** AppLocalizations a DonationSendResult r.

**Výstup:** String.

**Postup:** Pouze r.uzDrive dává větu už odesláno dříve; všechny ostatní stavy běžné Odesláno do schránky.

**Vedlejší účinky:** Pouze lokální text.

**Chyby a meze:** Neznámý nebo null status s uzDrive=false může dostat pozitivní popisek; reuse FINDING-DONATION-MOBILE-SEND-RESPONSE.

**Volající a návaznosti:** Datová větev _BalicekKarta._odeslat.

**Čas a souběh:** Synchronní výběr podle dokončeného DTO; neověřuje síť nebo příjemce.

<a id="symbol-2fcf536d66639ab1"></a>

### `textOdeslaniOdvolani`

**ID:** `SYMBOL-2fcf536d66639ab1` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:82–97`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String textOdeslaniOdvolani(
  AppLocalizations l10n,
  DonationRevocationSendResult r,
)
```

**Účel:** Složí výsledek odeslání odvolání a dostupné počty úklidu.

**Vstupy:** Lokalizace, DonationRevocationSendResult, nullable revocation/důvod a tři nullable int počty.

**Výstup:** String.

**Postup:** Null revocation vybere chybovou větu s textDuvodu; jinak already_sent nebo odvolání odesláno. Když maPocty, připojí všechny tři počty přes místní n.

**Vedlejší účinky:** Jen text; nic nemaže ani neposílá.

**Chyby a meze:** Nenull zpráva nevaliduje status; nepřítomné počty jsou ?, nikoli 0. Nenalezeno nelze samo vydávat za prokázané vyzvednutí výzkumníkem.

**Volající a návaznosti:** Karta, _OdvolanoDialog a předvýmazový helper; jejich primární definice jsou jiné rozsahy.

**Čas a souběh:** Synchronní zpracování jedné odpovědi.

<a id="symbol-64034885830b68c6"></a>

### `textOdeslaniOdvolani.n`

**ID:** `SYMBOL-64034885830b68c6` · **Zdroj:** `mobile/lib/presentation/pages/darovani/darovani_duvody.dart:94–94`

**SHA-256 zdroje:** `f0c8a4ca6402ca0ae3791c46e0c554f24ddbdb50d850001e8d9270eaab77af2d`. Pasivní syntax AST; volání jsou unresolved, bez aplikačního běhu.

```dart
String n(int? x)
```

**Účel:** Převede jeden známý počet nebo ponechá výslovně neznámý údaj.

**Vstupy:** int? x; jednotka počet balíčků podle serveru.

**Výstup:** String.

**Postup:** x?.toString() ?? otazník.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Nulu ani záporné číslo neodmítne; číslo není místním důkazem fyzického výmazu.

**Volající a návaznosti:** Tři argumenty f9OdvolaniDropy v textOdeslaniOdvolani.

**Čas a souběh:** Synchronní lokální helper bez vlastní persistence.

## Doplňkové kontrakty polí

<a id="field-370658646a4fa2fa"></a>
### `KategoriePrepinace.katalog`

**Místní ID:** `FIELD-370658646a4fa2fa` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:21–21`

```dart
final List<DonationCategory> katalog;
```

**Účel:** Pořadí a metadata kategorií.

**Vstupy:** Přesný typ deklarace: `List<DonationCategory>`. Povinný List.

**Výstup:** Hodnota pole KategoriePrepinace.katalog.

**Postup:** Vznik a změny: Povinný List.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Neověřuje unikátní nebo úplné klíče.

**Volající a návaznosti:** Build seznamu.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-84308df43ffa418f"></a>
### `KategoriePrepinace.vyber`

**Místní ID:** `FIELD-84308df43ffa418f` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:22–22`

```dart
final Map<String, bool> vyber;
```

**Účel:** Pracovní hodnoty přepínačů.

**Vstupy:** Přesný typ deklarace: `Map<String, bool>`. Povinná Map.

**Výstup:** Hodnota pole KategoriePrepinace.vyber.

**Postup:** Vznik a změny: Povinná Map.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Jádro value vynuceno truebez ohledu na mapu.

**Volající a návaznosti:** value položek.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-20259996cdc3f138"></a>
### `KategoriePrepinace.onZmena`

**Místní ID:** `FIELD-20259996cdc3f138` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:23–23`

```dart
final void Function(String klic, bool zapnuto) onZmena;
```

**Účel:** Zpětná vazba rodiči o volitelné položce.

**Vstupy:** Přesný typ deklarace: void Function(String klic, bool zapnuto). Povinná funkce key,bool.

**Výstup:** Hodnota pole KategoriePrepinace.onZmena.

**Postup:** Vznik a změny: Povinná funkce key,bool.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Sama neukládá na server.

**Volající a návaznosti:** SwitchListTile.onChanged.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-70988f01f727ef23"></a>
### `KategoriePrepinace.povoleno`

**Místní ID:** `FIELD-70988f01f727ef23` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/kategorie_prepinace.dart:24–24`

```dart
final bool povoleno;
```

**Účel:** Celkové povolení změn.

**Vstupy:** Přesný typ deklarace: bool. Výchozí true.

**Výstup:** Hodnota pole KategoriePrepinace.povoleno.

**Postup:** Vznik a změny: Výchozí true.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Jádro je zakázáno i při true.

**Volající a návaznosti:** onChanged gate.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-b2f4a4a331cc05a5"></a>
### `OdvolaciKodKarta.kod`

**Místní ID:** `FIELD-b2f4a4a331cc05a5` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:23–23`

```dart
final String kod;
```

**Účel:** Jednorázově viditelný odvolací kód.

**Vstupy:** Přesný typ deklarace: String. Povinný String.

**Výstup:** Hodnota pole OdvolaciKodKarta.kod.

**Postup:** Vznik a změny: Povinný String.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Nejde o běžný veřejný údaj; sám se do logů neposílá.

**Volající a návaznosti:** SelectableText,copy,share,uloz.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-e24c24590de98126"></a>
### `OdvolaciKodKarta.uloziste`

**Místní ID:** `FIELD-e24c24590de98126` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:24–24`

```dart
final OdvolaciKodUloziste uloziste;
```

**Účel:** Helper pro ruční opakování zápisu.

**Vstupy:** Přesný typ deklarace: OdvolaciKodUloziste. Povinný helper.

**Výstup:** Hodnota pole OdvolaciKodKarta.uloziste.

**Postup:** Vznik a změny: Povinný helper.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Chyby se vracejí false.

**Volající a návaznosti:** _ulozit.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-b88d6f82cf20e7d4"></a>
### `OdvolaciKodKarta.uzUlozeno`

**Místní ID:** `FIELD-b88d6f82cf20e7d4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:26–27`

```dart
/// Výsledek automatického uložení po zapnutí.
  final bool uzUlozeno;
```

**Účel:** Výsledek automatického zápisu od rodiče.

**Vstupy:** Přesný typ deklarace: bool. Výchozí false.

**Výstup:** Hodnota pole OdvolaciKodKarta.uzUlozeno.

**Postup:** Vznik a změny: Výchozí false.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není obousměrná vazba na rodiče.

**Volající a návaznosti:** Late inicializace _ulozeno.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-bdf762980ad21652"></a>
### `OdvolaciKodKarta.sdilejText`

**Místní ID:** `FIELD-bdf762980ad21652` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:29–30`

```dart
/// Sdílení textu (v testech podvrh). `null` ⇒ systémové sdílení.
  final Future<void> Function(String text, String predmet)? sdilejText;
```

**Účel:** Náhrada systémového sdílení textu.

**Vstupy:** Přesný typ deklarace: `Future<void>` Function(String text, String predmet)?. Volitelná funkce,defaultnull.

**Výstup:** Hodnota pole OdvolaciKodKarta.sdilejText.

**Postup:** Vznik a změny: Volitelná funkce,defaultnull.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Dokončení není potvrzení doručení.

**Volající a návaznosti:** _sdilet.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.

<a id="field-4d920229140311d4"></a>
### `_OdvolaciKodKartaState._ulozeno`

**Místní ID:** `FIELD-4d920229140311d4` · **Zdroj:** `mobile/lib/presentation/pages/darovani/widgets/odvolaci_kod_karta.dart:37–37`

```dart
late bool _ulozeno = widget.uzUlozeno;
```

**Účel:** Místní stav úspěchu uložení v kartě.

**Vstupy:** Přesný typ deklarace: bool. Late widget.uzUlozeno,poté _ulozit ok.

**Výstup:** Hodnota pole _OdvolaciKodKartaState._ulozeno.

**Postup:** Vznik a změny: Late widget.uzUlozeno,poté _ulozit ok.

**Vedlejší účinky:** Samotné pole nedělá I/O; plugin/HTTP/soubor používají až jeho uvedení čtenáři.

**Chyby a meze:** Není didUpdateWidget ani aktualizace rodiče.

**Volající a návaznosti:** Stavovýtext a ručnítlačítko.

**Čas a souběh:** Final/const a late stav jsou doloženy přesnou deklarací níže; mutable UI hodnoty se mění v uvedených setState/řídicích operacích, bez vlastní transakce.
