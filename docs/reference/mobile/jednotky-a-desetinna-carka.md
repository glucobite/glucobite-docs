# Jednotky glykémie a desetinný oddělovač v mobilu

[Reference implementace](../README.md) · [Výklad zobrazení](../../technika/zobrazeni-cisel.md) · [Místní nastavení](../../technika/mistni-nastaveni.md)

Ruční statická revize dvou celých malých modulů ověřených 29. října 2026. 31. října 2026 doplněn [přehled míst](#mista-n10), kde je mobil v současném kódu repozitáře nově používá; samotné moduly se nezměnily. Přesné otisky, rozsah čtení volajících míst a časová osa jsou v pracovní evidenci. Neproběhl běh Flutteru, Dart analyzer, AST/parser, test, databáze, síť ani zařízení.

## Konstanta převodu glykémie

`mobile/lib/core/constants/glukoza_jednotky.dart` deklaruje jedinou hodnotu `const double kMgdlNaMmol = 18.0`. Platí `mmol/L = mg/dL / kMgdlNaMmol` a `mg/dL = mmol/L * kMgdlNaMmol`. Konstanta sama nic nepřevádí, nezaokrouhluje, nevaliduje vstup a nemá vedlejší účinky. O použití a zaokrouhlení rozhoduje volající. Nativní Kotlin má vlastní konstantu se stejnou hodnotou; samostatné výzkumné nástroje mají odlišný faktor.

Konstantu čtou mobilní adaptéry Dexcom, Libre a Syai a alias `UserSettingsService.mgdlPerMmol`. Nejde o uživatelskou volbu ani léčebný parametr. Deklarace `library` nemá běhové parametry. Tato konstanta je evidovaná jako deklarace v supplementu; historické raw schéma ji nepočítá jako samostatnou funkci.

## Modul `mobile/lib/core/utils/mmol_text.dart`

<a id="symbol-50f13ffc44a137b1"></a>
### `mmolText`

**ID:** `SYMBOL-50f13ffc44a137b1` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/mmol_text.dart:12–15`

```dart
String mmolText(double v, String jazyk, {int mista = 1})
```

**Účel:** Vytvoří číselný text s pevným počtem desetinných míst a oddělovačem podle přesného kódu jazyka.

**Vstupy:** double v, String jazyk a pojmenované int mista s výchozí 1.

**Výsledek:** String z v.toStringAsFixed(mista); pouze přesné en zachová tečku, ostatní jazyky zamění tečky za čárky.

**Postup:** Nejprve formátování toStringAsFixed, potom jazyk == en ? původní text : replaceAll tečky za čárku.

**Účinky:** Pouze nový text; nemění vstupní double, úložiště, serverová data ani dávkový výpočet.

**Chyby a meze:** Nemá vlastní test konečnosti, rozsahu ani platnosti mista; chování a případnou chybu toStringAsFixed nepřekládá. Nejde o převod jednotek nebo parser vstupního pole.

**Souvislosti:** mmolUi, korekceRadekText a další čistě zobrazovací místa karty dávky; helper se používá také pro inzulinové U a ISF. V současném kódu repozitáře jej s jazykem z `l10n.localeName` volají i Deník, statistiky, export, pera, katalog a rada N3 ([přehled](#mista-n10)).

**Životní cyklus:** Synchronní čistý formátovač; nerozhoduje o čerstvosti, dostupnosti ani klinické přijatelnosti hodnoty.

<a id="symbol-f5802e1fdb61c85d"></a>
### `desetinnaCarkaVTextu`

**ID:** `SYMBOL-f5802e1fdb61c85d` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/mmol_text.dart:20–25`

```dart
String desetinnaCarkaVTextu(String text, String jazyk)
```

**Účel:** Upraví oddělovač v již sestaveném zobrazovaném textu bez přepočtu čísel.

**Vstupy:** String text a přesný String jazyk.

**Výsledek:** Pro en vstup beze změny; pro ostatní kódy nový text s nahrazenými shodami číslice-tečka-číslice.

**Postup:** replaceAllMapped s RegExp(r'(\d)\.(\d)') a callbackem zachovávajícím obě zachycené číslice; shody se nepřekrývají.

**Účinky:** Jen nový řetězec; původní hodnoty a podkladový textový producent se nemění.

**Chyby a meze:** Nejde o rozpoznání čísel či jednotek; může upravit i verzi 1.2.3 na 1,2.3. Tečka mimo dvojici číslic se nemění. Nezaokrouhluje a neslučuje tisíce.

**Souvislosti:** desetinnaCarkaVTextuUi; v Korekci až nad textem korekceRozpadText.

**Životní cyklus:** Pouze zobrazovací dokončení textu; výstup nepatří do double.parse nebo dat odesílaných na server.

<a id="symbol-8a57ba7844d04705"></a>
### `desetinnaCarkaVTextu.@replaceAllMapped:1`

**ID:** `SYMBOL-8a57ba7844d04705` · **Druh:** `callback` · **Umístění:** `mobile/lib/core/utils/mmol_text.dart:24–24`

```dart
(m) => '${m[1]},${m[2]}'
```

**Účel:** Sestaví náhradu jedné nalezené dvojice číslic oddělených tečkou.

**Vstupy:** Match m poskytovaný replaceAllMapped; používá skupiny 1 a 2 předepsaného regulárního výrazu.

**Výsledek:** String první číslice, čárka, druhá číslice.

**Postup:** Interpolace m[1], doslovné čárky a m[2]; žádná numerická konverze.

**Účinky:** Žádné IO nebo změna hodnot.

**Chyby a meze:** Sám nekontroluje existenci zachycených skupin; bezpečnost tvaru vychází z uzavřeného vlastního RegExp.

**Souvislosti:** desetinnaCarkaVTextu prostřednictvím text.replaceAllMapped pro každou nepřekrývající se shodu.

**Životní cyklus:** Krátkodobý callback uvnitř jednoho synchronního formátování.

<a id="symbol-f14a9f5ad3ae6f81"></a>
### `desetinnaCarkaVTextuUi`

**ID:** `SYMBOL-f14a9f5ad3ae6f81` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/mmol_text.dart:29–33`

```dart
String desetinnaCarkaVTextuUi(BuildContext context, String text)
```

**Účel:** Přizpůsobí hotový text jazyku dostupnému z Flutter kontextu.

**Vstupy:** BuildContext context a String text.

**Výsledek:** String vrácený desetinnaCarkaVTextu.

**Postup:** Localizations.maybeLocaleOf(context)?.languageCode ?? en předá textovému helperu.

**Účinky:** Čte lokalizační kontext; nic neukládá ani neodesílá.

**Chyby a meze:** Bez lokalizace použije en a nechá tečky. Není volbou jazyka, změnou locale nebo úplnou lokalizací slov ve větě.

**Souvislosti:** Textové vysvětlení Korekce nad výstupem korekceRozpadText. V současném kódu repozitáře také věty serveru v Korekci a na kartě dávky (důvod nulové dávky, vysvětlení, strop IOB), porce jídel, laboratorní hodnoty, velikosti souborů předvyplnění editovatelných polí (Profil, opravy v Deníku, laboratoř, katalog jídel, katalog léčby hypo) a text připomínky pizzy ([přehled](#mista-n10)).

**Životní cyklus:** Závisí na locale kontextu v okamžiku volání; nemá vlastní cache.

<a id="symbol-9882ecce8f927d8a"></a>
### `mmolUi`

**ID:** `SYMBOL-9882ecce8f927d8a` · **Druh:** `function` · **Umístění:** `mobile/lib/core/utils/mmol_text.dart:37–42`

```dart
String mmolUi(BuildContext context, double v, {int mista = 1})
```

**Účel:** Vytvoří číselný text podle lokalizace Flutter kontextu.

**Vstupy:** BuildContext context, double v a pojmenované int mista s výchozí 1.

**Výsledek:** String vrácený mmolText, jednotku sám nepřipojuje.

**Postup:** Získá languageCode nebo náhradní en a deleguje včetně mista do mmolText.

**Účinky:** Čte lokalizační kontext; pouze zobrazovací řetězec.

**Chyby a meze:** Dědí omezení mmolText; název neznamená kontrolu jednotky nebo automatický převod mg/dL↔mmol/L.

**Souvislosti:** BigGlucoseReadout, pomocník _u v Korekci, CGM i IOB a další číselné řádky MealInsightCard. V současném kódu repozitáře i Deník, statistiky, grafy, náhled exportu, katalog a posuvníky průvodce a ruční glykémie ([přehled](#mista-n10)).

**Životní cyklus:** Synchronní formátování při sestavování UI; nemá vlastní stav ani dostupnostní bránu.

<a id="mista-n10"></a>
## Kde mobil desetinnou čárku používá po N10

Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře (commity `1d4fc0e2`, `87bf6015` a `0e3e13f3`, [v původní evidenci run5: nenasazeno](../../zmeny/vydani.md#run5-nenasazeno); poprvé ve vydaném APK 1.42.0+56, je i ve vydaných APK 1.44.0+58 a 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026, viz [evidence vydání](../../zmeny/vydani.md); starší APK 1.41.0+55 je nemá) přešla další čísla na obrazovkách z pevné tečky na tyto pomocníky. Modul `mmol_text.dart` se přitom nezměnil. V současném kódu repozitáře leží volání ve vrstvě `presentation` s jedinou výjimkou: služba připomínky pizzy (`pizza_effect_reminder_service.dart`, od úpravy `0e3e13f3d`) jimi formátuje druhou část dávky v textu opožděného oznámení a v potvrzovacím dialogu. Datové modely, synchronizace, API klient ani výpočet dávky (`bolus_calculator*`, `iob*`) je nevolají.

| Oblast | Co se zobrazuje s čárkou (cs, sk; en s tečkou) | Pomocník |
|---|---|---|
| Deník | porce jídla, dávky inzulinu (i přiřazené a v párování), HbA1c, váha, léčba hypo a gramy sacharidů, ruční glykémie | `mmolUi`, `desetinnaCarkaVTextuUi` |
| Přehled | porce v řádku jídla Posledních záznamů | `desetinnaCarkaVTextu` s jazykem z kontextu |
| Výskyt a detail jídla | porce v hlavičkách a řádcích, dávky v okně, popisek osy IOB | `mmolUi`, `mmolText`, `desetinnaCarkaVTextuUi` |
| Karta dávky a Korekce | porce v hlavičce karty, historie výskytů, náhradní text stropu IOB a jeho detail, v Korekci také věta o důvodu nulové dávky a vysvětlení ze serveru, rada N3 o aktivním inzulinu | `mmolUi`, `mmolText`, `desetinnaCarkaVTextuUi` |
| Katalog, Rychlé přidání, Jídlo s AI, hledání a karta potraviny | výchozí porce, průměr první dávky, sacharidy na 100 g, makroživiny, text tlačítka zápisu | `mmolUi`, `mmolText`, `desetinnaCarkaVTextuUi` |
| Statistiky a trendy | průměr a SD glykémie, GMI a jeho poznámka, podíl pod 3,9, popisek rozmezí TIR, legenda pruhu TIR, průměr U/den, bubliny grafů, ISF na dvě místa, dávky k jídlu, osa a bubliny grafu HbA1c/váhy | `mmolUi`, `mmolText`, `desetinnaCarkaVTextuUi` |
| Export a Moje data | náhled TIR, GMI, CV a průměru, průběh stahování v MB, velikost souboru a karantény | `mmolUi`, `mmolText`, `desetinnaCarkaVTextuUi` |
| Pera, zásoby, laboratoře, léčba hypo | množství per při odečtu, denní spotřeba, hodnota a rozmezí ukazatele, velikost dokumentu, gramy na jednotku, glykémie v nadpisu dialogu | `mmolText`, `desetinnaCarkaVTextu(Ui)`, `mmolUi` |
| Průvodce a ruční glykémie | štítky posuvníků starého průvodce, živá hodnota CGM, rychlé volby a štítek posuvníku ruční glykémie; cíle a prahy nového průvodce | `mmolUi` |
| Připomínka pizzy a otázka k pizza dávce | druhá část dávky v opožděném oznámení (jazyk uložený s plánem, výchozí `cs`) a v potvrzovacím dialogu, množství v kartě otázky k dávce (dřív čárka napevno i v en) | `mmolText`, `mmolUi` |

Počet desetinných míst a zaokrouhlení zůstaly u všech míst stejné; mění se jen oddělovač. Jazyk se bere buď z `Localizations.maybeLocaleOf(context)?.languageCode` (bez lokalizace `en`), nebo z `l10n.localeName` před podtržítkem. Výjimkou je `textZTohoPod39`: bez předané lokalizace používá češtinu, takže nově vrací čárku. Doslovný popisek okna párování stresu se změnil na „±7,5 min“ i v angličtině.

**Vstup a ukládání.** Ve vydaném APK 1.46.0+60, v APK 1.46.2+62 nainstalovaném 17. 11. 2026 i v současném kódu repozitáře vkládají text s čárkou do editovatelných polí tato místa: Profil (váha, výška, HbA1c, ruční ISF a ICR) a krok Profil nového průvodce (ISF a ICR) od `87bf6015d`; od úpravy `0e3e13f3d` také opravy HbA1c, váhy, dávky inzulinu a množství léčby hypo v Deníku, hodnota a meze v laboratoři, výchozí porce v dialogu katalogu jídel a gramáž na kus v editorech katalogu léčby hypo (Nastavení i průvodce). Každé čtení těchto polí přijímá čárku i tečku: Profil, průvodce, HbA1c, váha a laboratoř nahrazují čárku tečkou před `double.tryParse`, oprava dávky a dialog katalogu používají `parseLocalizedPositive` a množství léčby hypo [`mnozstviLecbyHypoZTextu`](denik-helpery.md#symbol-846bd77f43afb584). Gramáž léčby hypo čte od úpravy `5ce11cc20` [`gramyLecbyHypoZTextu`](cisla-vyzivovy-formular.md#symbol-8cfe972899937216) po kontrole [`chybaGramuLecbyHypo`](cisla-vyzivovy-formular.md#symbol-daf18444558fa4fe); nečitelné, nulové nebo záporné číslo tam uložení zablokuje (ve starším APK 1.41.0+55 se uložilo jako neznámá gramáž). U čísel, která se už dřív četla správně, je proto uložená a odeslaná hodnota stejná jako dříve; množství léčby hypo zapsané s čárkou se nově uloží jako číslo místo dřívějšího neuvedeného množství. Zaokrouhlení předvyplněného čísla zůstává beze změny (ruční ISF a ICR v Profilu, opravy v Deníku na jedno místo, laboratoř na dvě místa; FIND-D3-898, FIND-D3-201). Posuvníky ukládají číslo z vlastní hodnoty, ne ze štítku. Soubor exportu stahuje aplikace ze serveru a tyto pomocníky na něj nepoužívá. Hlavička modulu dál uvádí, že se výstup nemá vkládat do polí formuláře; v současném kódu repozitáře je to bezpečné jen díky převodu čárky u všech čtenářů těchto polí. Množství v úpravě léčby hypo v Deníku dřív čárku nepřevádělo: „2,5“ se uložilo jako množství neuvedené, bez hlášky. Úprava `0e3e13f3d` je čte čárkou i tečkou a nečitelný text označí chybou u pole se zablokovaným Uložit ([uložení úpravy](denik-rescue-a-glykemie.md#ui-history-rescue-save)); ve starším APK 1.41.0+55 vada trvá, v APK 1.46.0+60 a v APK 1.46.2+62 nainstalovaném 17. 11. 2026 už ne.

