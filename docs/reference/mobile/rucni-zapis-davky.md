# Reference ručního formuláře dávky a předání z karty

[Reference](../README.md) · [Průchod a hranice zápisu](../../technika/rucni-zapis-davky.md) · [Návod per a dávek](../../uzivatel/inzulin-a-pera.md)

Úplných 37 definic formuláře a devět nových nebo změněných definic karty. Ostatní části karty mají samostatnou referenci. Vybraná původní těla byla vykonána s výslovnými paměťovými náhradami; widgetové stromy, jehla, náplň, databáze a skutečné API nebyly spuštěny.


**Platnost karty:** všech 157 identit současného MealInsightCard zachováno při přezkumu 23. října. Celý Dart AST se liší jen osmi změnami mezí zobrazení malých kroků a přidaným rámečkem2px. Nových 31 kontrol tvoří jedno porovnání a30 provedení původní rovnice/formatteru; úplný Flutter strom a kontrast nebyly nově vykresleny. [Přesný rozsah](../../vyvoj/overeni-dokumentace.md#overeni-karta-male-kroky-20261023). Ostatní moduly na této stránce tím nejsou nově převzaté.

## Modul `mobile/lib/presentation/widgets/meal_insight_card.dart`

<a id="symbol-3b08bc24c1b63804"></a>
### `MealInsightCard`

**ID:** `SYMBOL-3b08bc24c1b63804` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:106`

```dart
class MealInsightCard
```

Zobrazuje návrh, jeho podklady a původ explicitně předaných sacharidů.

**Vstupy, výsledek, účinky a meze:** Existující karta s serverovým mealId, odděleným localMealId, názvem/porcí/jednotkou, callbacky, časem/UUID, USDApříznakem a novým sacharidyOdhadAi. AIflag jen zobrazuje řádek, nevolí algoritmus a neoznačuje automaticky každý katalogový AI původ. Další celé tělo má dřívější významové karty. Nová ruční cesta U12 používá davkaKRucnimuZapisu a sdílené _prijmout. Tlačítko Zapsat dávku ručně existuje jen při nenulovém výsledku selectoru a během potvrzování je vypnuté. Následuje předvyplněný InsulinEntryPage, nikoli automatické uložení injekce. Obě potvrzovací akce používají stejnou revalidaci. Celý vizuální strom byl pro tuto změnu zkontrolován staticky. Statická `show` otevírá list v kořenovém navigátoru (`useRootNavigator: true`, `useSafeArea: true`), tedy nad spodní lištou i plovoucím „+“ a pod stavovým řádkem. Po vytvoření Cubitu se nejprve čeká na `SyaiDoDb.predVstupemDavky` (přenos fronty Syai do místní DB, výchozí limit 3 s) a teprve potom, pokud Cubit mezitím nebyl zavřen, se zavolá `loadSuggestion` se stejnými vstupy jídla. Do návrhu tak může vstoupit novější glykémie ze Syai; po limitu nebo při chybě přenosu se pokračuje s hodnotou, která už v DB je. Vzorec výpočtu se tím nemění; podrobnosti jsou na stránce o [cestě výstupu na pero](../../technika/na-pero-cesta-vystupu.md).

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-920a69b00bdecfae"></a>
### `MealInsightCard._buildReady`

**ID:** `SYMBOL-920a69b00bdecfae` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:495`

```dart
Widget _buildReady(BuildContext context, BolusCalcReady state)
```

Sestaví plnou kartu s dávkou, vysvětlením a potvrzením.

**Vstupy, výsledek, účinky a meze:** Rozlišuje confidence, historii, glykémii, varování IOB a korekce, zásahy, záložky, číslo, pero, ISF, rozpis, informativní bannery a dvě hlavní akce. Pokud chybí číslo i obě mapy, vrátí zvláštní disclaimer. Pořadí, rozdíl nuly a stropu i návaznost připomínky jsou podrobně uvedeny v kapitole; výpočtové pole není samo odborným doporučením. Nová ruční cesta U12 používá davkaKRucnimuZapisu a sdílené _prijmout. Tlačítko Zapsat dávku ručně existuje jen při nenulovém výsledku selectoru a během potvrzování je vypnuté. Následuje předvyplněný InsulinEntryPage, nikoli automatické uložení injekce. Obě potvrzovací akce používají stejnou revalidaci. Celý vizuální strom byl pro tuto změnu zkontrolován staticky. Glykémii, IOB, průměrný vrchol historie a dávku zobrazuje přes `mmolUi` podle jazyka aplikace, důvod nuly ze stropu IOB přes `desetinnaCarkaVTextuUi`. Pod glykémií a IOB ukazuje zdroj glykémie (`ZdrojGlykemieKartyDavky`; nedohledaný zdroj se uvede jako neznámý), řádek posledního bolusu (`PosledniBolusRadek`) a upozornění na dávky v karanténě (`KarantenaDavkyIobVarovani`). Vše je jen zobrazení, do výpočtu nic nevstupuje. Řádek historie (přes `textHistorie`), řádek glukometru s IOB, popisek informativní historie, náhradní text nulové dávky a úvod ISF bere od commitu `8f1f03814` (17. 11. 2026; v APK 1.47.0+63, nainstalovaném u majitele podle hlášení z 19. 11. 2026) z ARB (`mealInfoRowGlucometer`, `mealHistoryInformative`, `mealBolusZeroDoseFallback`, `mealIsfUsed`) v jazyce aplikace, česky beze změny; APK 1.46.2+62 (nainstalované 17. 11. 2026) je má pevně česky.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-7561d8f301fe54f4"></a>
### `MealInsightCard._buildReady.@callback:2`

**ID:** `SYMBOL-7561d8f301fe54f4` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1116`

```dart
()
```

Obslouží běžné Přijmout doporučení.

**Vstupy, výsledek, účinky a meze:** Předá context, zachycený Ready stav a Cubit do _prijmout bez ruční hodnoty. Callback nic nepočítá ani přímo nezapisuje dávku. Tlačítko je při potvrzuji vypnuté; další postup a chyby vlastní společná metoda.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-fda43f226ed3eee8"></a>
### `MealInsightCard._buildReady.@callback:3`

**ID:** `SYMBOL-fda43f226ed3eee8` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1133`

```dart
()
```

Obslouží Zapsat dávku ručně.

**Vstupy, výsledek, účinky a meze:** Znovu vybere hodnotu z aktuálně zachycené suggestion a editedDose pomocí davkaKRucnimuZapisu a předá ji jako rucneZapsat do _prijmout. Hodnota se vybírá před asynchronním potvrzením. Callback nepředává aktivní záložku ani ID konkrétního pera. Je dostupný pouze při výsledku selectoru odlišném od null a nepovoleném potvrzování.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-52ccacdfcb9aaf72"></a>
### `MealInsightCard._l10nCs`

**ID:** `SYMBOL-52ccacdfcb9aaf72` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1169`

```dart
static AppLocalizations _l10nCs(BuildContext context)
```

Získá texty formuláře a nové akce s českou náhradou.

**Vstupy, výsledek, účinky a meze:** Nejprve AppLocalizations.of(context), při null lookupAppLocalizations(Locale(cs)). Používá se pro nové tlačítko a vysvětlení, aby existovaly i v prostředí bez lokalizačních delegátů. Nemění lokalizaci celé aplikace ani již pevně napsané starší řetězce. Pouze statický přezkum.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-25b762977a8b3c57"></a>
### `MealInsightCard.davkaKRucnimuZapisu`

**ID:** `SYMBOL-25b762977a8b3c57` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1174`

```dart
static double? davkaKRucnimuZapisu(
    BolusSuggestionResponse s,
    double zobrazenaDavka,
  )
```

Vybere množství v U pro předvyplněný ruční formulář.

**Vstupy, výsledek, účinky a meze:** Zobrazená dávka menší než 0,05 U vrací null. Jinak prochází řádky Na pero v pevném pořadí navrh, zHistorie, zGramu. Přeskočí null a řádky, pro něž patriK nezjistí shodu; ta vyžaduje absolutní rozdíl menší než 0,05 U a nenulový základ řádku. První shoda vrátí davkaU jen při stav=davka, známém čísle a nejméně 0,05 U; jinak hned null, bez zkoušení dalších shod. Bez shody vrátí zobrazené číslo. Nezaokrouhluje, nespočítá novou dávku, nečte aktivní záložku, příznak naStrope ani sám neověřuje konečnost čísla. Syntetické extrémní vstupy jsou kontrolou kontraktu, nikoli doloženým výskytem odpovědi serveru.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-b302e55c8434092e"></a>
### `MealInsightCard._prijmout`

**ID:** `SYMBOL-b302e55c8434092e` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1201`

```dart
Future<void> _prijmout(
    BuildContext context,
    BolusCalcReady state,
    BolusCalculatorCubit cubit, {
    double? rucneZapsat,
  })
```

Spojí přijetí návrhu s běžným návratem nebo s otevřením ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Zachytí navigátor před prvním await, potom volá potvrditNavrh s pozorovatelem platnosti karty. Null nebo již odpojený context ukončí postup. Po úspěchu zavře kartu a zavolá onConfirm se zachyceným editedDose. Je-li rucneZapsat známé, bez čekání na zavření nové route otevře InsulinEntryPage(initialAmount: rucneZapsat, predvyplnenoZKarty: true) přes zachycený navigátor. Nepředává čas jídla; čas formuláře vzniká při jeho otevření. Jinak při mounted zobrazí původní hlášku o přijetí. Pak při detected, známém suggestedDelayMin a mounted může awaitovat dialog pozdního vzestupu s původním časem jídla. Formulář a tento dialog nejsou sekvenčně oddělené čekáním na návrat z formuláře. Chyba potvrzení či synchronní chyba onConfirm se zde nezachytává. Paměťové ověření dokládá pořadí a podmínky; skutečný Flutter životní cyklus nebyl vykonán.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-f1a5061c58604c29"></a>
### `MealInsightCard._prijmout.@kartaPlati:1`

**ID:** `SYMBOL-f1a5061c58604c29` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1218`

```dart
()
```

Průběžně zpřístupní platnost původní karty potvrzovacímu helperu.

**Vstupy, výsledek, účinky a meze:** Bez argumentu vrací _kartaPlati(context). Helper jej volá okolo asynchronních kroků. Výsledek znamená mounted a aktivní route, nikoli nutně aktuálně nejvyšší route; související omezení navigace zůstává v kapitole karty.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-fa68591a0b855e9b"></a>
### `MealInsightCard._prijmout.@builder:1`

**ID:** `SYMBOL-fa68591a0b855e9b` · **Umístění:** `mobile/lib/presentation/widgets/meal_insight_card.dart:1232`

```dart
(_)
```

Vytvoří formulář s množstvím převzatým z karty.

**Vstupy, výsledek, účinky a meze:** Ignoruje dodaný context stavitele a vrátí InsulinEntryPage s initialAmount=rucneZapsat a predvyplnenoZKarty=true. Není předán initialTime ani unknownDoseId. Samotný konstruktor nic neukládá; množství, typ a čas může uživatel ve formuláři změnit.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

## Modul `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart`

<a id="symbol-4564fe57a5614bb4"></a>
### `InsulinEntryPage`

**ID:** `SYMBOL-4564fe57a5614bb4` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:22`

```dart
class InsulinEntryPage
```

Vymezuje samostatný formulář skutečně zaznamenané inzulinové dávky.

**Vstupy, výsledek, účinky a meze:** StatefulWidget přijímá nepovinný čas, ID neúplné dávky a testovatelné úložiště, nepovinné množství v U a příznak původu z karty. Vlastní stav vytváří _InsulinEntryPageState. Společný krok ovladače amountStep je 0,5 U. Nevolá sám API potvrzení ani lokální insert; uložit musí obsluha tlačítka. Dosažitelný z nabídky dávek, doplnění neznámého záznamu i z nové karty návrhu.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-b968968580358cfe"></a>
### `InsulinEntryPage.new`

**ID:** `SYMBOL-b968968580358cfe` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:33`

```dart
const InsulinEntryPage({
    super.key,
    this.initialTime,
    this.unknownDoseId,
    this.unknownDoseStore,
    this.initialAmount,
    this.predvyplnenoZKarty = false,
  })
```

Převezme počáteční údaje formuláře.

**Vstupy, výsledek, účinky a meze:** InitialTime, unknownDoseId, unknownDoseStore a initialAmount jsou volitelné; predvyplnenoZKarty má výchozí false. Konstruktor nedělá kontrolu dávky, času, identity ani ukládání. UnknownDoseId mění pozdější vazbu na návrh, zatímco příznak původu jen zapíná vysvětlení v UI.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-c49329b7d47b6750"></a>
### `InsulinEntryPage.formatUnits`

**ID:** `SYMBOL-c49329b7d47b6750` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:63`

```dart
static String formatUnits(double units, String languageCode)
```

Formátuje evidované jednotky pro velký údaj množství.

**Vstupy, výsledek, účinky a meze:** Celočíselnou hodnotu vypíše bez desetinné části, jinak na jedno desetinné místo. Jen languageCode=en ponechá tečku; ostatní hodnoty ji nahrazují čárkou. Vrací text bez přípony U, tu doplní build. Nezmění interní _amount ani uloženou dávku: například 2,25 U se zobrazí 2,3, ale hodnota v paměti zůstává 2,25. Původní tělo izolovaně vykonáno.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-985b34019aac7a61"></a>
### `InsulinEntryPage.createState`

**ID:** `SYMBOL-985b34019aac7a61` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:71`

```dart
State<InsulinEntryPage> createState()
```

Vytvoří nový stav pro jedno otevření ručního formuláře.

**Vstupy, výsledek, účinky a meze:** Vrací _InsulinEntryPageState; nový stav má vlastní stabilní UUID. Nejde o klíč společný se záznamem pera ani se samostatně znovu otevřeným formulářem.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-7db748a834f62713"></a>
### `_InsulinEntryPageState`

**ID:** `SYMBOL-7db748a834f62713` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:75`

```dart
class _InsulinEntryPageState
```

Vlastní rozpracované údaje a životnost jednoho zápisu dávky.

**Vstupy, výsledek, účinky a meze:** Převezme kladné initialAmount beze změny, jinak 1 U. Hodnota se nenormalizuje na krok 0,5 U. Čas je initialTime.toLocal nebo DateTime.now; výchozí typ rapid, podtyp fiasp, nová jehla false. Drží poznámku, příznaky saving/saved a UUID vytvořené jednou pro celý stav. Init načítá podtyp a dostupnost sledované jehly. Zápis vlastní _save, následné služby jsou oddělené. Neuchovává generaci účtu; pozdní získání vlastníka je doložené omezení.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-63860fd1d47da480"></a>
### `_InsulinEntryPageState.initState`

**ID:** `SYMBOL-63860fd1d47da480` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:124`

```dart
void initState()
```

Po vytvoření formuláře spustí dvě nezávislá čtení.

**Vstupy, výsledek, účinky a meze:** Po super.initState zavolá _loadLastSubtype a _refreshNeedleAvailability bez čekání na dokončení. Ani jedna cesta zde nevkládá dávku. Jejich návraty kontrolují mounted a chyby pouze logují; počet a pořadí obnovení UI záleží na dokončení čtení.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-0ddb326666bad89a"></a>
### `_InsulinEntryPageState._refreshNeedleAvailability`

**ID:** `SYMBOL-0ddb326666bad89a` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:131`

```dart
Future<void> _refreshNeedleAvailability()
```

Zjistí, zda se má nabídnout Nová jehla.

**Vstupy, výsledek, účinky a meze:** Načte PenConfig přes UserSettingsService a any hledá libovolné pero se zapnutým needleTrackingEnabled, bez filtru vybraného typu inzulinu. Při mounted aktualizuje dostupnost a při false vynuluje _newNeedle. Chyba se loguje a dosavadní stav zůstane. Volá initState i změna typu; starší komentář o peru daného typu neodpovídá vlastnímu filtru.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-28fdf4d323c35b6b"></a>
### `_InsulinEntryPageState._refreshNeedleAvailability.@any:1`

**ID:** `SYMBOL-28fdf4d323c35b6b` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:140`

```dart
(PenConfig p)
```

Rozpozná pero se zapnutou evidencí jehly.

**Vstupy, výsledek, účinky a meze:** Vrátí pouze p.needleTrackingEnabled; typ inzulinu a poslední použití nezkoumá. Any končí první vyhovující položkou.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-b7ae7f5abbc3dda8"></a>
### `_InsulinEntryPageState._refreshNeedleAvailability.@setState:1`

**ID:** `SYMBOL-b7ae7f5abbc3dda8` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:142`

```dart
()
```

Promítne dostupnost jehly do formuláře.

**Vstupy, výsledek, účinky a meze:** Uloží available do _needlePenAvailable. Při nedostupnosti vypne _newNeedle; při dostupnosti zachová uživatelskou volbu. Samotné zaškrtnutí ani tato aktualizace nic nemění v evidenci pera.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-940ed601b5a2db51"></a>
### `_InsulinEntryPageState._loadLastSubtype`

**ID:** `SYMBOL-940ed601b5a2db51` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:152`

```dart
Future<void> _loadLastSubtype()
```

Předvyplní známý podtyp poslední rychlé dávky.

**Vstupy, výsledek, účinky a meze:** Volá InsulinDoseDao.getRecentForIob(hoursBack:720), vybere rapid s neprázdným podtypem a vezme první v pořadí DAO. Jen pokud patří do podporované šestice a stav je mounted, přepíše _subtype. Nehledá další podporovaný podtyp, je-li první neznámý. Při chybě ponechá dosavadní hodnotu a loguje. Pozdní návrat může přepsat mezitím provedenou volbu; metoda nemá vlastní token změny formuláře.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-164526a859cb7397"></a>
### `_InsulinEntryPageState._loadLastSubtype.@where:1`

**ID:** `SYMBOL-164526a859cb7397` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:158`

```dart
(d)
```

Vybere kandidáty posledního rychlého inzulinu.

**Vstupy, výsledek, účinky a meze:** Podmínka rapid, insulinSubtype!=null a isNotEmpty. Neprovádí trim ani kontrolu seznamu podporovaných hodnot; ta nastane až pro první výsledek v nadřazené metodě.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-7f54ccb7e422e8cb"></a>
### `_InsulinEntryPageState._loadLastSubtype.@setState:1`

**ID:** `SYMBOL-7f54ccb7e422e8cb` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:166`

```dart
()
```

Převezme načtený podporovaný podtyp do stavu.

**Vstupy, výsledek, účinky a meze:** Nastaví _subtype=last. Předchozí metoda ověřila mounted a seznam možností; callback sám neřeší, zda uživatel mezitím něco vybral.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-961cc997aa936095"></a>
### `_InsulinEntryPageState.dispose`

**ID:** `SYMBOL-961cc997aa936095` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:174`

```dart
void dispose()
```

Uvolní textový ovladač poznámky.

**Vstupy, výsledek, účinky a meze:** Zavolá _noteController.dispose a super.dispose. Nezruší rozběhnutý _save, synchronizaci ani potvrzení návrhu. Odpojení widgetu se proto nesmí považovat za vrácení již zahájeného zápisu.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-a55285d6f359cdb1"></a>
### `_InsulinEntryPageState._save`

**ID:** `SYMBOL-a55285d6f359cdb1` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:180`

```dart
Future<void> _save()
```

Uloží jeden místní záznam a spustí navazující činnosti.

**Vstupy, výsledek, účinky a meze:** Při saving nebo saved hned končí; jinak synchronně zamkne formulář. Před await zachytí množství, typ, podtyp, čas, trimovanou poznámku, ID neúplné dávky a stabilní UUID, ale nikoli userId. Pro běžný rapid nejprve čte čekající návrh. Pak přes DAO hledá UUID; nalezený záznam znovu nevkládá. Nový insert obsahuje aktuální AccountScope.userId získané až po čekání, source=manual, syncStatus=pending a volitelný bolusSuggestionId. Chyba této fáze při mounted odemkne a hlásí neúspěch. Po úspěchu nastaví saved; novému záznamu spustí bezpečnou připomínkovou reakci, případné neúplné dávce markResolved. Sync běží bez čekání; chybějící registrace vede k hlášce uloženo/odeslání později, pozdější async chyba pouze do logu. Jen pro nový záznam spustí odečet náplně a pro běžný rapid potvrzení actualDose. Nakonec při mounted ohlásí místní uložení a zavře formulář. Tyto poslední chyby už záznam nevracejí a neodemknou formulář. Bezpečnost proti dvojímu stisku je lokální tomuto stavu/UUID; nebrání druhému formuláři ani samostatnému NFC záznamu. Chybí kontrola generace účtu a mounted před insertem. DAO, identita, úložiště a navazující služby byly v ověření nahrazeny paměťovými nosiči.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-8201bcd42a9c8e5a"></a>
### `_InsulinEntryPageState._save.@setState:1`

**ID:** `SYMBOL-8201bcd42a9c8e5a` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:183`

```dart
()
```

Uzamkne formulář proti opakovanému stisku.

**Vstupy, výsledek, účinky a meze:** Nastaví _saving=true ještě před prvním await. Tlačítko navíc čte příznak ve build; ochrana v metodě funguje i před dalším vykreslením.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-69553e92f5c3c298"></a>
### `_InsulinEntryPageState._save.@setState:2`

**ID:** `SYMBOL-69553e92f5c3c298` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:244`

```dart
()
```

Umožní opravu a další pokus po neúspěšné místní fázi.

**Vstupy, výsledek, účinky a meze:** Při zachycené chybě DAO nebo získání závislosti nastaví _saving=false, pokud je stav mounted. Po úspěšném insertu se tato větev nepoužívá. Případná neurčitá chyba samotného DAO není v tomto UI zpětně dokazována dotazem.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-95040d9b81a7340b"></a>
### `_InsulinEntryPageState._save.@then:1`

**ID:** `SYMBOL-95040d9b81a7340b` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:282`

```dart
(_)
```

Spotřebuje úspěšné dokončení asynchronní synchronizace.

**Vstupy, výsledek, účinky a meze:** Prázdný callback nic nepřepisuje ani neposílá další hlášku; nečeká na něj zavření formuláře. Uživatelské potvrzení uložení proto není potvrzením této dokončené synchronizace.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-c3434c3d5e41be20"></a>
### `_InsulinEntryPageState._save.@onError:1`

**ID:** `SYMBOL-c3434c3d5e41be20` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:283`

```dart
(Object e)
```

Zaloguje pozdější chybu synchronizace.

**Vstupy, výsledek, účinky a meze:** Přijímá Object e a volá debugPrint. Nepřepne odeslaniPozdeji, neodemkne formulář a nezruší dávku. OdeslaniPozdeji mění jen synchronní chyba spuštění v okolním try.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-9045f63cb37b7359"></a>
### `_InsulinEntryPageState._pickDateTime`

**ID:** `SYMBOL-9045f63cb37b7359` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:327`

```dart
Future<void> _pickDateTime()
```

Vybere datum a čas skutečného záznamu.

**Vstupy, výsledek, účinky a meze:** Zachytí lokalizaci a nynější čas, nabídne datum od now−7 dní; je-li již předvyplněný čas starší, posune první den na něj. Po každém dialogu končí při zrušení nebo odpojení stavu. Kombinuje zvolený místní den a hodinu/minutu. Budoucnost porovnává s časem zachyceným ještě před oběma dialogy; při pozdějším překročení tohoto původního času ukáže chybu. Sekundy výsledku jsou nula. Předvyplněné initialTime se samostatně tímto dialogem nevaliduje, dokud jej uživatel neotevře.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="ui-869ceac79cf51aab"></a>
**Otevření dialogu `UI-869ceac79cf51aab`** (`showDatePicker`, `insulin_entry_page.dart:335`, vlastník `_InsulinEntryPageState._pickDateTime`): První krok výběru času dávky: `showDatePicker` od 7 dní zpět, nebo od staršího času rozpracované dávky, do dneška, výchozí je čas dávky. Zrušení skončí bez změny.

<a id="ui-7b385d9769fffb49"></a>
**Otevření dialogu `UI-7b385d9769fffb49`** (`showTimePicker`, `insulin_entry_page.dart:344`, vlastník `_InsulinEntryPageState._pickDateTime`): Druhý krok: `showTimePicker` s výchozím časem dávky. Zrušení skončí bez změny. Složený okamžik v budoucnosti odmítne hláškou `insulinEntryDateInFuture`, jinak nastaví `_time`.

<a id="symbol-cb89a5dc0bd6cb6f"></a>
### `_InsulinEntryPageState._pickDateTime.@setState:1`

**ID:** `SYMBOL-cb89a5dc0bd6cb6f` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:364`

```dart
()
```

Uloží vybraný nebudoucí čas do formuláře.

**Vstupy, výsledek, účinky a meze:** Přepíše _time místním combined DateTime. Dávka ještě není zapsaná; skutečné použití času následuje až v _save.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-077e6673cba63479"></a>
### `_InsulinEntryPageState.build`

**ID:** `SYMBOL-077e6673cba63479` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:367`

```dart
Widget build(BuildContext context)
```

Vykreslí jednotlivá pole a akci Uložit.

**Vstupy, výsledek, účinky a meze:** Posuvný formulář obsahuje případné upozornění na původ z karty, rychlý/pomalý typ, šest podtypů pro rapid, ovladač množství, datum/čas, podmíněnou jehlu, poznámku a Uložit. Minus je aktivní při _amount>0,5 a odečte 0,5, plus vždy přidá 0,5 bez horní meze. Předvyplnění mimo mřížku se nezaokrouhlí; samotná podmínka minus proto nezaručuje univerzální minimum 0,5. Save je zakázané při saving/saved, ostatní pole vlastní zákaz nemají. Číslo formátuje formatUnits na nejvýše jednu desetinu. Vizuální strom pouze zdrojově zkontrolován.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-53fa7fe065eb46ce"></a>
### `_InsulinEntryPageState.build.@onSelectionChanged:1`

**ID:** `SYMBOL-53fa7fe065eb46ce` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:409`

```dart
(v)
```

Změní rychlý nebo pomalý typ a obnoví nabídku jehly.

**Vstupy, výsledek, účinky a meze:** Vezme první prvek množiny výběru, přes setState nastaví _type a spustí _refreshNeedleAvailability. Prázdná množina by neměla první prvek; zde se spoléhá na kontrakt SegmentedButton. Změna typu nepřepočítá množství a nesmaže držený podtyp.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-3b5635eedebc2b4b"></a>
### `_InsulinEntryPageState.build.@onSelectionChanged:1.@setState:1`

**ID:** `SYMBOL-3b5635eedebc2b4b` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:410`

```dart
()
```

Zapíše vybraný typ do místního stavu.

**Vstupy, výsledek, účinky a meze:** Nastaví _type=v.first. Hodnota long skryje podtyp v UI, ale uchovaný řetězec se nemění; _save jej pro long neposílá.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-f7f32cc4fbf6b397"></a>
### `_InsulinEntryPageState.build.@map:1`

**ID:** `SYMBOL-f7f32cc4fbf6b397` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:432`

```dart
(s)
```

Vytvoří položku nabídky podtypu inzulinu.

**Vstupy, výsledek, účinky a meze:** Z kódu s vytvoří DropdownMenuItem(value:s) a text z _subtypeLabels, případně samotný kód. Podporované hodnoty jsou fiasp, novorapid, humalog, apidra, lyumjev a other. Pevný popisek Jiný zde není odvozený z lokalizačního souboru.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-787a3abfe78e43c9"></a>
### `_InsulinEntryPageState.build.@onChanged:1`

**ID:** `SYMBOL-787a3abfe78e43c9` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:438`

```dart
(v)
```

Převezme neprázdný výběr podtypu.

**Vstupy, výsledek, účinky a meze:** Při v!=null nastaví podtyp přes setState; null ignoruje. Množství, čas a parametry IOB v tomto callbacku nemění.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-c99721f9b0e1358b"></a>
### `_InsulinEntryPageState.build.@onChanged:1.@setState:1`

**ID:** `SYMBOL-c99721f9b0e1358b` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:439`

```dart
()
```

Uloží nový podtyp do rozepsaného formuláře.

**Vstupy, výsledek, účinky a meze:** Při předem ověřeném neprázdném v nastaví _subtype. Trvalý záznam a případný název inzulinu vzniknou až při ukládání.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-cfd0691da5593820"></a>
### `_InsulinEntryPageState.build.@callback:1`

**ID:** `SYMBOL-cfd0691da5593820` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:455`

```dart
()
```

Obslouží povolený stisk minus.

**Vstupy, výsledek, účinky a meze:** Zavolá setState s odečtem amountStep. Vykreslení callback připojí jen při _amount>0,5; callback sám mez znovu nekontroluje. Není to normalizace na násobek kroku.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-118e5c82467a307e"></a>
### `_InsulinEntryPageState.build.@callback:1.@setState:1`

**ID:** `SYMBOL-118e5c82467a307e` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:456`

```dart
()
```

Sníží množství přesně o krok formuláře.

**Vstupy, výsledek, účinky a meze:** Odečte 0,5 U od stávajícího double. Bez clamp či zaokrouhlení, proto předvyplněných 0,7 vede po stisku na přibližně 0,2 U; jde o důsledek zdrojového výrazu, nikoli uživatelský návrh.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-7c6eebe5f1551d62"></a>
### `_InsulinEntryPageState.build.@onPressed:1`

**ID:** `SYMBOL-7c6eebe5f1551d62` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:473`

```dart
()
```

Obslouží stisk plus.

**Vstupy, výsledek, účinky a meze:** Přes setState přidá amountStep. Tento ovladač nemá horní limit ani vlastní zákaz při ukládání; _save však množství zachytí před čekáním.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-ed3186798bb0babd"></a>
### `_InsulinEntryPageState.build.@onPressed:1.@setState:1`

**ID:** `SYMBOL-ed3186798bb0babd` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:474`

```dart
()
```

Zvýší rozepsané množství o 0,5 U.

**Vstupy, výsledek, účinky a meze:** Použije _amount+=amountStep bez převodu na mřížku a bez nového návrhu z kalkulačky. Zobrazení následně zaokrouhluje pouze text.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-90c92c5cc092d6e6"></a>
### `_InsulinEntryPageState.build.@onChanged:2`

**ID:** `SYMBOL-90c92c5cc092d6e6` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:523`

```dart
(v)
```

Převezme volbu Nová jehla.

**Vstupy, výsledek, účinky a meze:** Předá bool v do setState. Switch existuje jen při _needlePenAvailable. Fyzickou jehlu ani její evidenci zatím nemění; odečet a reset navazují až na uložení dávky.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-dadb9a3f8ba6ed60"></a>
### `_InsulinEntryPageState.build.@onChanged:2.@setState:1`

**ID:** `SYMBOL-dadb9a3f8ba6ed60` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:523`

```dart
()
```

Uloží místní příznak nové jehly.

**Vstupy, výsledek, účinky a meze:** Nastaví _newNeedle=v. Na rozdíl od množství jej _save nesnímá do lokální konstanty; _deductCartridge čte stav při svých navazujících krocích.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-042e08429f97f9df"></a>
### `_InsulinEntryPageState._isToday`

**ID:** `SYMBOL-042e08429f97f9df` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:557`

```dart
static bool _isToday(DateTime dt)
```

Rozpozná stejný místní kalendářní den.

**Vstupy, výsledek, účinky a meze:** Porovná rok, měsíc a den dt s DateTime.now. Nepoužívá rozdíl 24 hodin ani vlastní převod pásma; předpokládá čas formuláře v místním pásmu. Slouží jen podtitulu Dnes.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-f40213f54bc1b0d5"></a>
### `_InsulinEntryPageState._daysAgoText`

**ID:** `SYMBOL-f40213f54bc1b0d5` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:562`

```dart
static String _daysAgoText(AppLocalizations l10n, DateTime dt)
```

Vytvoří podtitulek minulého data.

**Vstupy, výsledek, účinky a meze:** Sestaví místní půlnoci dneška a dt a spočítá difference.inDays. Pro 1 vrátí Včera, pro více pluralizovaný počet dní, jinak prázdný řetězec. Nejde o kalendářní odečtení datumů: přechod letního času může změnit délku mezidne. Nevstupuje do času ukládané dávky; pouze zdrojová kontrola.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-ff1a00cd7889ed00"></a>
### `_InsulinEntryPageState._deductCartridge`

**ID:** `SYMBOL-ff1a00cd7889ed00` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:572`

```dart
Future<void> _deductCartridge(double amountU, String type)
```

Pokusí se odečíst evidovanou náplň a navázat jehlu.

**Vstupy, výsledek, účinky a meze:** Volá InsulinCartridgeService.onDoseRecorded s penSerial=null, množstvím, typem a aktuálním _newNeedle. Pro vrácené pero vyhodnotí náplň i jehlu a při nové jehle zruší její připomínku. Bez vhodného pera, ale s novou jehlou, načte konfigurace a prvnímu libovolnému peru s hlídáním jehly zavolá changeNeedle a resetNeedleForPen. Výběr tak nemusí být stejného typu inzulinu. Obě úrovně chyb se jen logují; dávka zůstává zapsaná. Tento helper byl přečten, v izolovaném save testu jej nahrazuje pozorovatel volání, nikoli reálný odečet.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-6d07b581f748f932"></a>
### `_InsulinEntryPageState._peekPendingSuggestionId`

**ID:** `SYMBOL-6d07b581f748f932` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:622`

```dart
Future<int?> _peekPendingSuggestionId()
```

Přečte dosud čekající ID návrhu pro nový rychlý záznam.

**Vstupy, výsledek, účinky a meze:** Čte sdílené klíče pending_bolus_suggestion_id a pending_bolus_suggestion_ts, chybějící čas bere jako 0. Null ID nebo stáří přísně větší než 30 minut vrátí null. Rovnost projde; budoucí čas také, neboť nemá další kontrolu. Nic nekonzumuje ani nemaže, chyby vracejí null. Není zde filtr účtu, jídla, skutečného času injekce ani původu otevření formuláře. Původní tělo vykonáno s paměťovými preferences.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.

<a id="symbol-bc8c96a261591272"></a>
### `_InsulinEntryPageState._confirmPendingSuggestion`

**ID:** `SYMBOL-bc8c96a261591272` · **Umístění:** `mobile/lib/presentation/pages/insulin/insulin_entry_page.dart:640`

```dart
Future<void> _confirmPendingSuggestion(double actualDose)
```

Potvrdí skutečně zaznamenané množství pro právě čekající návrh.

**Vstupy, výsledek, účinky a meze:** Znovu čte dvojici sdílených klíčů nezávisle na _peek. Bez ID končí; při stáří přes 30 minut odstraní oba klíče. Jinak awaituje confirmSuggestion(suggestionId:sid,actualDose:actualDose) a potom oba klíče odstraní. Při chybě jen loguje; dávka zůstává zapsaná. Klíč nemaže podmíněně podle původního ID: novější návrh zapsaný během čekání se může ztratit. Rovněž se může potvrzovat jiné ID než dříve vložené na lokální řádek, pokud se dvojice mezitím změnila. Dva zápisy nejsou transakce a nemají vlastní zámek nebo generaci. Ověřený souběh je syntetický, nikoli telefonní incident.

**Souvislosti:** [Průchod ruční dávky](../../technika/rucni-zapis-davky.md) spojuje návrh, formulář, místní zápis a navazující potvrzení. [Karta návrhu](../../technika/karta-navrhu.md), [NFC](../../technika/nfc-pera.md) a [IOB](../../medicina/iob.md) vysvětlují okolní části. [Přesný rozsah ověření](../../vyvoj/overeni-dokumentace.md#overeni-u12-rucni-davka) rozlišuje původní tělo od náhrad prostředí.
