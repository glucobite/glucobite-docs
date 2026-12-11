# Korekční upozornění: zobrazení a skrytí rad

[Reference](../README.md) · [Uživatelský postup](../../uzivatel/korekce.md#než-si-dáte-korekci-a-skrývání-rad) · [Serverové podmínky](../../technika/korekcni-upozorneni.md)

Box **Než si dáte korekci** zobrazuje předané rady N1–N3. Jeho vlastní úloha je vytvořit text, respektovat vypínač a na přehledu umožnit dočasné skrytí. Nezjišťuje znovu glykémii, nepřepočítává IOB, neukládá dávku a nevytváří systémové oznámení. Poslední doložené sestavení a nasazení sleduje [matice vydání](../../zmeny/vydani.md).

**Vzhled podle stavu aplikace:** Ve vydaném APK 1.44.0+58 (nainstalováno 6. 11. 2026) už existuje volba Tmavý / Světlý / Podle systému, ale box upozornění na korekci používá barvy zadané přímo v kódu, stejné v obou režimech. V repozitáři, v přeskočeném APK 1.45.0+59, v APK 1.46.0+60 a v novějších, včetně APK 1.46.2+62 nainstalovaného 17. 11. 2026, bere box barvy z tématu (commity `481c51fa1`). Oranžový podklad a rámeček mají token `SemanticColors.upozorneniKorekce` se stejnou hodnotou jako dřív, v obou režimech. Výpočet dávky, vstupy, zaokrouhlení, jednotky, výchozí hodnoty ani texty hodnot se tím nemění; jde jen o vzhled. Repozitář hlídá test [`mobile/test/core/theme/p5c_nula_barev_natvrdo_2026_11_10_test.dart`](../testy/mobil-barvy-z-tematu-rucni-glykemie-metadata-darovani-skener-texty-a-id-aplikace.md#symbol-cea14343a4a14d47) (v `lib/` mimo téma žádné barvy natvrdo kromě zdůvodněných výjimek); tato dokumentace ho nespouštěla a vzhled na telefonu neověřovala.

Na přehledu je varianta s křížkem; může být pod kartou aktivního inzulinu nebo pod CGM při jiné podobě IOB karty. Stránka Korekce i karta návrhu používají nezavíratelnou variantu. Karta návrhu box v doloženém místě vloží pouze při kladném breakdown.correction. To je podmínka calleru, nikoli kontrola samotného widgetu.

## Jak spolu části souvisejí

Producent předá seznam okolností. Mobilní čistý pomocník v běžné větvi skládá N2,N1,N3, ale formatter zachovává skutečně předané pořadí. N1 překládá čas přes místní zónu zařízení; serverové profilové pásmo tím nově neověřuje. N3 formátuje dodanou hodnotu na jedno desetinné místo metodou toStringAsFixed(1); česky přeložená věta sama nemění tento číselný parametr na locale formatter.

```mermaid
flowchart TD
  A[Předaný seznam rad] --> B{Vypínač zapnutý?}
  B -->|ne| E[Prázdný podstrom; filtr se nevolá]
  B -->|ano| C{Zavíratelná varianta?}
  C -->|ne| D[Původní neprázdný seznam bez filtru]
  C -->|ano| F[Filtr skrytí, i pro prázdný seznam]
  F --> G[Úklid neaktuálních klíčů a případný návrat N3]
  G --> H[Viditelné řádky]
  H --> I[Křížek skryje právě tyto rady]
  I --> F
```

Zavření znamená pouze změnu paměti zobrazení. Vypínač v Nastavení a křížek jsou dvě různé operace. Nezavíratelná stránka může stejnou radu dál ukazovat, i když byla na přehledu zavřená.

<a id="calc-correction-warning-visibility"></a>
## Pravidlo návratu skryté rady

**CALC-CORRECTION-WARNING-VISIBILITY** popisuje prezentační pravidlo, nikoli novou léčebnou dávku. N1 má klíč podle UTC času konkrétního jídla, N2 klíč n2 a N3 klíč n3. Při každém skutečném volání filtru se zapomenou skryté klíče nepřítomné v současném seznamu.

Pro N3 se při zavření uloží pásmo `b₀=floor(iobU)` předané hodnoty v U. Pokud je později N3 stále skrytá a nové konečné pásmo `b` splní `b>b₀`, znovu se ukáže. Stejné nebo nižší pásmo ji neobnoví; pokles základnu nesnižuje. Pokud uložené pásmo chybí, jakékoli nové konečné pásmo stačí k obnovení. Chybějící nebo nekonečná hodnota znamená neznámé pásmo, nikoli nulu.

Příklad: po zavření při 2,4U zůstává rada při 2,9U skrytá a při 3,0U se obnoví. Pokles na 1,5U a následný vzestup na 2,1U uložené pásmo 2 nepřekročí. Pásmo pracuje s hodnotou dodanou v radě, která již může být producentem zaokrouhlená pro text. Nejde o nový odhad skutečně působícího inzulinu ani obecnou záruku bezpečnosti korekce.

Paměť je statická v daném Dart izolátu, bez zdejší persistence, časového limitu či klíče účtu. Třída sama nemá odhlašovací hook. Vypnutý nebo nezavíratelný box filtr nevolá, takže samotný konec situace v čase nemusí ihned vyčistit skrytí. Reset vyčistí data, ale nezvýší notifier.

## Samostatné funkce, třídy a callbacky

<a id="symbol-9805c8b48721ade4"></a>
## `casJidlaProUpozorneni`

`String casJidlaProUpozorneni(DateTime t)`

**ID:** `SYMBOL-9805c8b48721ade4` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:10–14`.

**Účel:** Převede čas jídla na krátký hodinový a minutový text pro položku N1.

**Vstupy a výchozí hodnoty:** Jeden povinný DateTime t bez defaultu. Používá místní časové pásmo běhového zařízení.

**Výstup:** String HH:mm s dvoumístnou hodinou a minutou, bez data, sekund a značky zóny.

**Postup a jednotky:** Zavolá t.toLocal(), hodině a minutě zvlášť doplní nuly zleva a spojí je dvojtečkou. Nečte profilové pásmo ani aktuální hodiny.

**Stav a vedlejší účinky:** Pouze vytvoření textu; nemění událost jídla, profil ani úložiště.

**Chyby a meze:** Nemá vlastní catch. Samotný krátký text nerozlišuje dva dny ani opakovanou místní hodinu při změně letního času.

**Volající a souvislosti:** Volá jej textyUpozorneniKorekce pro N1. Serverová lokalizace má vlastní časový kontext, který tento helper nepřebírá.

**Životní cyklus a souběh:** Synchronní formátování při sestavení řádku, bez cache nebo odběru změny pásma.

<a id="symbol-b72a022947c93220"></a>
## `textyUpozorneniKorekce`

`List<String> textyUpozorneniKorekce(AppLocalizations l10n, List<UpozorneniKorekce> upozorneni)`

**ID:** `SYMBOL-b72a022947c93220` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:17–34`.

**Účel:** Vytvoří lokalizovaný text každé předané korekční rady.

**Vstupy a výchozí hodnoty:** Povinná instance lokalizace a seznam položek s kódem n1/n2/n3. N1 potřebuje jidloV, N3 iobU v U; helper nemá defaulty.

**Výstup:** Nový seznam String se stejným pořadím a počtem položek jako vstup; pro prázdný vstup prázdný seznam.

**Postup a jednotky:** Pro N1 vloží místní HH:mm, pro N2 vezme hotový překlad a pro N3 vloží `mmolText(iobU, jazyk)` s jazykem z `l10n.localeName`: jedno desetinné místo, v cs a sk s čárkou („0,6 U“), v en s tečkou (od N10, je i ve vydaném APK 1.44.0+58, [evidence vydání](../../zmeny/vydani.md#nasazeni-run8-20261106); APK 1.41.0+55 používalo tečku ve všech jazycích). Sám neřadí N2,N1,N3 ani nevypočítává spouštěcí podmínky. Hodnota ani zaokrouhlení IOB se nemění.

**Stav a vedlejší účinky:** Jen vytvoření řetězců. Nemění dávku, IOB, seznam rad ani skrytí.

**Chyby a meze:** jidloV! a iobU! jsou null assertions, ne validace: neúplná ručně vytvořená položka může vyhodit chybu. Konečnost iobU ani klinickou pravdivost textu tento helper neověřuje; vlastní catch chybí.

**Volající a souvislosti:** Používá jej _box. Bounded čtení čistého producenta vysvětluje obvyklé N2,N1,N3; obecný formatter zachovává libovolné předané pořadí.

**Životní cyklus a souběh:** Synchronní opakované formátování při buildu; není to časovač ani oznámení.

<a id="symbol-88511c847e608010"></a>
## `klicUpozorneniKorekce`

`String klicUpozorneniKorekce(UpozorneniKorekce u)`

**ID:** `SYMBOL-88511c847e608010` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:39–44`.

**Účel:** Určí identitu situace, kterou může přehled dočasně skrýt.

**Vstupy a výchozí hodnoty:** Jedna povinná položka u. Pro N1 používá případný čas jídla; pro N2/N3 číselnou hodnotu nepoužívá.

**Výstup:** N1 vrací n1@ plus UTC ISO čas, nebo n1@ při chybějícím čase; N2 vrací n2 a N3 n3.

**Postup a jednotky:** Switch rozliší kód. Jen N1 převádí DateTime na UTC a toIso8601String. Dvě časová vyjádření stejného okamžiku proto míří na stejnou časovou identitu.

**Stav a vedlejší účinky:** Neukládá klíč; je společným vstupem pro množinu skrytí a filtr viditelnosti.

**Chyby a meze:** Nevyžaduje neprázdný čas N1 a neobsahuje identitu účtu. N1 s null může získat klíč, i když by následné textové formátování na null assertion selhalo.

**Volající a souvislosti:** Používají jej viditelne a skryj. Stejný kód N3 neznamená stejný číselný IOB; obnovení řeší zvlášť uložené pásmo.

**Životní cyklus a souběh:** Synchronní čisté mapování, bez expirace a bez vlastní paměti.

<a id="symbol-70376558390ed496"></a>
## `SkryteRadyKorekce`

`class SkryteRadyKorekce`

**ID:** `SYMBOL-70376558390ed496` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:55–113`.

**Účel:** Vlastní paměť dočasně skrytých rad a rozhoduje o jejich návratu na přehled.

**Vstupy a výchozí hodnoty:** Statické metody přijímají seznam či iterovatelnou posloupnost rad. Stav tvoří _skryte:Set\<String>, nullable _n3Pasmo:int a zmena:ValueNotifier\<int> s počáteční 0.

**Výstup:** viditelne vrací filtrovaný seznam; skryj a reset vracejí void. Notifier oznamuje provedení skryj, ne dokončení výpočtu nebo uložení dat.

**Postup a jednotky:** Skrytí je podle klíče situace. Filtr vyřadí neaktuální klíče a může znovu povolit N3 při vyšším floor pásmu. Skrytí neaktuální situace se zapomene až při dalším zavolání filtru.

**Stav a vedlejší účinky:** Statický stav je společný v daném Dart izolátu, není per-widget a nemá zde klíč účtu, perzistenci ani vlastní odhlašovací hook. Pole jsou popsána zde jako vlastnictví třídy, nikoli vymyšlené další callable funkce.

**Chyby a meze:** Třída sama neprovádí účetní izolaci ani časovou expiraci. Nezavíratelná varianta a vypnuté upozornění filtr nevolají; nelze z pouhého uběhnutí času dovodit vyčištění skrytí.

**Volající a souvislosti:** Zavíratelný UpozorneniKorekceBox na přehledu používá filtr a notifier; ostatní doložené callery skrytí neaplikují.

**Životní cyklus a souběh:** Paměť běžícího izolátu; nový start ji vytváří znovu. Metody jsou synchronní a nemají vlastní zámek nebo síť.

<a id="symbol-c73fb816d712411a"></a>
## `SkryteRadyKorekce._`

`SkryteRadyKorekce._()`

**ID:** `SYMBOL-c73fb816d712411a` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:56–56`.

**Účel:** Vyjadřuje pomocný soukromý konstruktor třídy se statickým rozhraním.

**Vstupy a výchozí hodnoty:** Bez parametrů a vlastních defaultů; podtržítko je soukromé v rámci Dart knihovny.

**Výstup:** Konstruktorový výsledek instance, nikoli nový nezávislý registr skrytí.

**Postup a jednotky:** Prázdný konstruktor bez vlastního těla. Členové skrytí jsou static a nejsou vytvářeni pro každou instanci.

**Stav a vedlejší účinky:** Nemá vlastní mutaci množiny, pásma nebo notifieru.

**Chyby a meze:** Nejde o veřejné tovární API ani reset; soukromost se nevydává za bezpečnostní hranici mezi účty.

**Volající a souvislosti:** Doložené callery využívají statické metody, ne tento konstruktor.

**Životní cyklus a souběh:** Sám nezavádí životní cyklus, zdroje k dispose ani asynchronní práci.

<a id="symbol-e1dced8b25584138"></a>
## `SkryteRadyKorekce._pasmoIob`

`static int? _pasmoIob(UpozorneniKorekce u)`

**ID:** `SYMBOL-e1dced8b25584138` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:68–72`.

**Účel:** Převede dodaný IOB na celočíselné pásmo pro rozhodnutí o návratu N3.

**Vstupy a výchozí hodnoty:** Položka u s nullable iobU v U. Nekontroluje kód u ani nově nepočítá aktivní inzulin.

**Výstup:** floor(iobU) jako int pro konečné číslo; null pro chybějící nebo nekonečný/NaN údaj.

**Postup a jednotky:** Po kontrole null/isFinite vrátí floor. Pásma mají šířku 1U dodané hodnoty, nikoli krok pera. Nevyžaduje kladnost; záporné konečné hodnoty rovněž projdou floor.

**Stav a vedlejší účinky:** Žádný zápis. Je-li iobU již zaokrouhlené producentem pro text, pracuje se právě s touto předanou hodnotou.

**Chyby a meze:** Null zde znamená neurčitelné pásmo, nikoli 0U. Neověřuje fyziologickou správnost IOB ani úplnost dávek.

**Volající a souvislosti:** Volá jej skryj pro uloženou základnu a viditelne při porovnání nové N3.

**Životní cyklus a souběh:** Synchronní číselný pomocník bez historie; porovnávací základnu vlastní _n3Pasmo.

<a id="symbol-cf6bd7c513d8f8b3"></a>
## `SkryteRadyKorekce.viditelne`

`static List<UpozorneniKorekce> viditelne(List<UpozorneniKorekce> vse)`

**ID:** `SYMBOL-cf6bd7c513d8f8b3` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:79–98`.

**Účel:** Vrátí rady, které nemají zůstat dočasně skryté, a uklidí staré situace.

**Vstupy a výchozí hodnoty:** Aktuální seznam vse v původním pořadí. Používá dříve uložené klíče a pásmo při skrytí.

**Výstup:** Nový seznam zachovaných původních objektů. Může být prázdný, i když vstup obsahuje skryté rady.

**Postup a jednotky:** Vytvoří množinu nynějších klíčů a odstraní skryté klíče, které v ní nejsou. Není-li skryté n3, vymaže jeho pásmo. U skryté N3 s konečným pásmem obnoví radu, pokud základna chybí nebo nové pásmo je přísně vyšší. Nakonec filtruje podle klíče bez řazení.

**Stav a vedlejší účinky:** Mění _skryte a _n3Pasmo přímo při čtení viditelnosti; není to čistý getter. Změnu sám neoznamuje přes zmena.

**Chyby a meze:** Stejné či nižší pásmo při nepřerušené N3 skrytí neobnoví. Nižší mezilehlá hodnota nesnižuje uloženou základnu. Neaktuální situace se čistí jen při skutečném volání, ne na časovač.

**Volající a souvislosti:** Volá vnitřní builder zavíratelného boxu. Prázdný seznam musí touto větví projít, aby se neaktuální skrytí zapomnělo.

**Životní cyklus a souběh:** Synchronní mutace v aktuálním buildu; nečeká na data a nemá vlastní obnovovací interval.

<a id="symbol-7f0b1a76563a2937"></a>
## `SkryteRadyKorekce.viditelne.@removeWhere:1`

`(k) => !aktualni.contains(k)`

**ID:** `SYMBOL-7f0b1a76563a2937` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:81–81`.

**Účel:** Označí skrytý klíč k odstranění, pokud už není v aktuálním seznamu rad.

**Vstupy a výchozí hodnoty:** Jeden klíč k z množiny skrytí; uzavírá lokální množinu aktualni vytvořenou callerem.

**Výstup:** bool: true při nepřítomnosti klíče. True zde znamená odstranit skrytí, ne skrýt novou radu.

**Postup a jednotky:** Vrací negaci contains. Výběr klíče situace už předtím provedl klicUpozorneniKorekce.

**Stav a vedlejší účinky:** Samotný predikát nezapisuje; removeWhere podle jeho výsledku mění vlastněnou množinu.

**Chyby a meze:** Nekontroluje čas ani trend; jediná autorita této větve je předaný aktuální seznam.

**Volající a souvislosti:** Předává se do _skryte.removeWhere uvnitř viditelne. Současná pojmenovaná role je predikát skončené situace.

**Životní cyklus a souběh:** Synchronní krátký callback pro aktuální průchod množinou.

<a id="symbol-84f35e1f5e0ae379"></a>
## `SkryteRadyKorekce.skryj`

`static void skryj(Iterable<UpozorneniKorekce> rady)`

**ID:** `SYMBOL-84f35e1f5e0ae379` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:100–106`.

**Účel:** Zapamatuje skrytí právě předaných rad a vyvolá obnovu posluchačů boxu.

**Vstupy a výchozí hodnoty:** Iterovatelná posloupnost rady; close callback předává pouze nyní viditelný seznam konkrétního boxu.

**Výstup:** void; nemá návratové potvrzení persistence ani výsledek nového výpočtu.

**Postup a jednotky:** Pro každou radu přidá klíč do _skryte. Pro N3 uloží její aktuální floor pásmo, případně null. Po průchodu zvýší zmena.value i u prázdného vstupu. Při více N3 ve vstupu přepíše pásmo poslední z nich.

**Stav a vedlejší účinky:** Mutace statické množiny a základny N3, následovaná synchronní změnou notifieru. Nezapisuje nastavení, DB, dávku nebo alarm.

**Chyby a meze:** Nemá vlastní catch ani transakční rollback: pokud iterace nebo závislost vyhodí chybu, dřívější mutace mohou zůstat. Není trvalým vypnutím upozornění.

**Volající a souvislosti:** Zavíratelné _box.@onPressed zavolá metodu s viditelnými radami; ostatní stránky tento křížek nedostávají.

**Životní cyklus a souběh:** Synchronní reakce na stisk. Skrytí trvá do vyhodnoceného konce situace, vyššího pásma N3 nebo nového stavu po restartu, bez časové lhůty.

<a id="symbol-061cbf2d01c4353f"></a>
## `SkryteRadyKorekce.reset`

`static void reset()`

**ID:** `SYMBOL-061cbf2d01c4353f` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:109–112`.

**Účel:** Vyprázdní paměť skrytých situací pro izolované použití pomocníka.

**Vstupy a výchozí hodnoty:** Bez parametrů; metoda je označená visibleForTesting, ale zůstává běžnou statickou metodou.

**Výstup:** void. Nevrací nový seznam ani nezvyšuje notifier.

**Postup a jednotky:** Vymaže _skryte a nastaví _n3Pasmo=null. Hodnota zmena zůstává beze změny.

**Stav a vedlejší účinky:** Jen paměťové vyčištění. Nemění uživatelský přepínač a samo si nevynutí překreslení existujícího builderu.

**Chyby a meze:** Není automatickým důkazem produkčního resetu při přihlášení/odhlášení; tato třída takový hook nemá.

**Volající a souvislosti:** Vlastní widget ji nevolá; slouží explicitnímu resetu, typicky izolovaným zdrojovým testům, které zde nebyly spuštěny.

**Životní cyklus a souběh:** Synchronní; další build již uvidí vyčištěný stav, ale tato metoda sama build neplánuje.

<a id="symbol-584684ef7166b5db"></a>
## `UpozorneniKorekceBox`

`class UpozorneniKorekceBox extends StatelessWidget`

**ID:** `SYMBOL-584684ef7166b5db` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:124–209`.

**Účel:** Zobrazí lokalizovaný souhrnný box korekčních rad s volitelným zavřením.

**Vstupy a výchozí hodnoty:** Vlastní final upozorneni:List\<UpozorneniKorekce>, margin:EdgeInsetsGeometry a zavritelny:bool. Seznam sám nevypočítává ani nevaliduje.

**Výstup:** Widgetový podstrom, nebo prázdný SizedBox podle nastavení a aktuální větve.

**Postup a jednotky:** build sleduje globální přepínač. Nezavíratelná větev ukazuje neprázdný vstup beze skrytí; zavíratelná navíc sleduje notifier a používá filtr. _box skládá texty a styl.

**Stav a vedlejší účinky:** Nemá vlastní State. Přepínač i skrytí vlastní jiné statické objekty; final reference seznamu sama nedělá jeho obsah neměnným.

**Chyby a meze:** Zobrazení je informativní a nevytváří notifikaci ani dávku. Dostupnost dat, správnost IOB a klinickou vhodnost rad tato třída neprokazuje.

**Volající a souvislosti:** Dva doložené callery přehledu volí zavritelny=true; běžná korekce a karta návrhu ponechávají defaultfalse. Vložení karty návrhu má vlastní kladnou correction bránu.

**Životní cyklus a souběh:** Sestavování podle Flutter rebuildů a změn notifierů; bez vlastního timeru, DB nebo síťového transportu.

<a id="symbol-e26e53885700aa2c"></a>
## `UpozorneniKorekceBox.new`

`const UpozorneniKorekceBox({super.key, required this.upozorneni, this.margin = const EdgeInsets.only(bottom: 8), this.zavritelny = false})`

**ID:** `SYMBOL-e26e53885700aa2c` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:125–130`.

**Účel:** Připraví neměnné konstruktorové odkazy widgetu a výchozí variantu bez křížku.

**Vstupy a výchozí hodnoty:** Povinný seznam upozorneni, volitelný key, margin default spodní 8 logických bodů a zavritelny defaultfalse.

**Výstup:** Instance UpozorneniKorekceBox. Const možnost sama nevytváří hlubokou kopii obecně předaného seznamu.

**Postup a jednotky:** Přiřadí parametry bez vlastního těla, normalizace nebo odvozování podmínek N1–N3.

**Stav a vedlejší účinky:** Nastavení instance; neskrývá rady a nečte zatím lokalizaci nebo uživatelské preference.

**Chyby a meze:** Nevynucuje neprázdný seznam ani úplnost hodnot N1/N3; případné selhání formatteru může nastat až při kreslení.

**Volající a souvislosti:** Přehled přepisuje zavritelny a někdy margin na bottom 12; Korekce a MealInsightCard používají nezavíratelný default.

**Životní cyklus a souběh:** Konstrukce není provedením build ani dokladem, že je box právě viditelný.

<a id="symbol-e28b99167e498e94"></a>
## `UpozorneniKorekceBox.build`

`Widget build(BuildContext context)`

**ID:** `SYMBOL-e28b99167e498e94` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:137–158`.

**Účel:** Připojí vykreslení boxu k živému vypínači korekčních upozornění.

**Vstupy a výchozí hodnoty:** Flutter BuildContext; používá upozorneni a zavritelny instance a UserSettingsService.upozorneniKorekceZapnuto.

**Výstup:** ValueListenableBuilder\<bool> s callbackem pro příslušnou větev.

**Postup a jednotky:** Předá notifier a vlastní builder. Zpracování hodnoty vypínače a případné druhé poslouchání je rozdělené do samostatných callbacků.

**Stav a vedlejší účinky:** Vytváří poslouchající widgety; samo neukládá přepínač ani nepřihlašuje ručně neodhlašované listenery.

**Chyby a meze:** Samotné vytvoření podstromu neznamená, že proběhl filtr, textové formátování nebo uživatelský stisk. Vlastní catch chybí.

**Volající a souvislosti:** Flutter volá build; outer builder rozhoduje o vypnutí a nezavíratelné variantě.

**Životní cyklus a souběh:** Framework řídí rebuildy a život posluchačů; funkce nemá vlastní asynchronní úlohu.

<a id="symbol-d6474154736f7375"></a>
## `UpozorneniKorekceBox.build.@builder:1`

`builder: (context, zapnuto, _)`

**ID:** `SYMBOL-d6474154736f7375` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:140–156`.

**Účel:** Rozhodne, zda je box vypnutý, přímý nebo vybavený filtrem skrytí.

**Vstupy a výchozí hodnoty:** Kontext callbacku, bool zapnuto z notifieru a nepoužitý child argument. Uzavírá parametry widgetu.

**Výstup:** Prázdný SizedBox, přímý _box, nebo ValueListenableBuilder\<int> skrytí.

**Postup a jednotky:** Při false ihned vrátí prázdno. Při zapnuto a !zavritelny kontroluje prázdnost původního seznamu a případně kreslí bez filtru. Jinak vytvoří druhý builder nad SkryteRadyKorekce.zmena.

**Stav a vedlejší účinky:** V této větvi ještě nepřepisuje skryté klíče. Při vypnutí ani v nezavíratelné variantě se viditelne nevolá.

**Chyby a meze:** Vypnutí nezaručuje vyčištěnou paměť skrytí. Prázdný původní seznam se v zavíratelné variantě nesmí předčasně obejít, protože jej druhý builder používá k úklidu.

**Volající a souvislosti:** Je callbackem bool builderu vytvořeného build. Současná pojmenovaná role je volba podle vypínače a zavíratelnosti.

**Životní cyklus a souběh:** Synchronní framework callback; změna nastavení vyvolává jeho opětovné sestavení.

<a id="symbol-c81003b08319303f"></a>
## `UpozorneniKorekceBox.build.@builder:1.@builder:1`

`builder: (context, _, __)`

**ID:** `SYMBOL-c81003b08319303f` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:148–154`.

**Účel:** Vyhodnotí aktuální skrytí a zobrazí jen zbývající rady přehledu.

**Vstupy a výchozí hodnoty:** Kontext a nepoužívané argumenty int notifieru/child. Uzavírá původní upozorneni widgetu.

**Výstup:** Prázdný SizedBox, pokud filtr vrátí prázdno; jinak _box s filtrovaným seznamem.

**Postup a jednotky:** Nejdřív vždy volá viditelne(upozorneni), včetně prázdného vstupu. Potom teprve kontroluje prázdnost a kreslí.

**Stav a vedlejší účinky:** Přes filtr může uklidit nebo obnovit skrytí. _box dostává právě viditelný seznam, který následně uzavře close callback.

**Chyby a meze:** Nemá vlastní catch. Výsledek je závislý na aktuálním buildu; bez nového vstupu nebo rebuild impulsu se nezavádí samostatná pravidelná aktualizace.

**Volající a souvislosti:** Je callbackem int builderu vytvořeného outer builderem pouze při zapnuto a zavritelny.

**Životní cyklus a souběh:** Synchronní rebuild po změně notifieru nebo nadřazeného widgetu, bez čekání na server.

<a id="symbol-31a5f3c063887530"></a>
## `UpozorneniKorekceBox._box`

`Widget _box(BuildContext context, List<UpozorneniKorekce> rady)`

**ID:** `SYMBOL-31a5f3c063887530` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:160–208`.

**Účel:** Sestaví jeden oranžový panel s nadpisem, textovými řádky a případným křížkem.

**Vstupy a výchozí hodnoty:** BuildContext a konkrétní seznam rady. Z instance čte margin a zavritelny, lokalizaci bere přes AppLocalizations.of(context)!.

**Výstup:** Container s klíčem upozorneni_korekce_box; bez vlastní kontroly prázdnosti, kterou zajišťují callery.

**Postup a jednotky:** Nejdřív vytvoří texty. Použije plnou šířku, oranžové pozadí alpha 0.14 a border shade700/radius8 (v repozitáři a v APK 1.45.0+59 / 1.46.0+60 z tokenu `SemanticColors.upozorneniKorekce` = `Colors.orange`, stejná hodnota jako dřív natvrdo ve vydaném APK 1.44.0+58, v obou režimech); nadpis 12 a řádky 11.5logických bodů. Zavíratelnost mění pravý padding 10→4 a přidává tlačítko close velikosti 16 s minimem 32×32 a lokalizovaným tooltipem.

**Stav a vedlejší účinky:** Pouze widgetový popis. Stisk je předán samostatnému callbacku; barva není vypočtená klinická závažnost ani systémový alarm.

**Chyby a meze:** Chybějící lokalizace nebo neúplná rada může selhat před vrácením panelu. Není zde fallback překlad ani catch. Statický styl nedokládá skutečný vzhled, zalamování či ovladatelnost na telefonu.

**Volající a souvislosti:** Volají jej dva buildery s původním nebo filtrovaným seznamem. textyUpozorneniKorekce určuje řádky; close callback uzavírá právě rady z této invokace.

**Životní cyklus a souběh:** Synchronní konstrukce podstromu bez renderovacího nebo device ověření.

<a id="symbol-58bb2e4ed2506b4e"></a>
## `UpozorneniKorekceBox._box.@onPressed:1`

`onPressed: () => SkryteRadyKorekce.skryj(rady)`

**ID:** `SYMBOL-58bb2e4ed2506b4e` · **Zdroj:** `mobile/lib/presentation/widgets/upozorneni_korekce_box.dart:203–203`.

**Účel:** Po stisku křížku skryje právě zobrazené rady tohoto panelu.

**Vstupy a výchozí hodnoty:** Žádný callback parametr; uzavírá rady předané do konkrétního _box.

**Výstup:** void, bez potvrzovacího dialogu nebo hodnoty výsledné dávky.

**Postup a jednotky:** Jediné volání SkryteRadyKorekce.skryj(rady). Nezahrnuje jiné právě nezobrazené rady ani nezapisuje globální vypínač.

**Stav a vedlejší účinky:** Delegovaná paměťová změna skrytí a zvýšení notifieru. Nepodává ani neeviduje inzulin.

**Chyby a meze:** Není trvalým vypnutím a nelze z něj dovodit odstranění vstupní podmínky. Vlastní catch chybí.

**Volající a souvislosti:** Je onPressed tlačítka vytvořeného jen při zavritelny=true. Současná pojmenovaná role je zavření viditelného souhrnu.

**Životní cyklus a souběh:** Synchronní uživatelská událost; samotná existence callbacku není doklad skutečného stisku.

## Ručně odvozené příklady

Všechny příklady mají stav **NOT_EXECUTED**. Popisují řízení z přečteného zdroje, nikoli provedený test, telefonní vzhled nebo klinické posouzení.

| Příklad | Vstupní situace | Očekávaná větev |
|---|---|---|
| KBOX-01 | Čas jídla v jiné zóně než zařízení | HH:mm se odvodí z toLocal zařízení, nikoli z profilové zóny. |
| KBOX-02 | Vstupní pořadí N3,N2 | Formatter vrátí N3,N2; pořadí sám nepřerovná. |
| KBOX-03 | N1 bez jidloV | Klíč může být n1@, ale vykreslení textu používá ! a může selhat. |
| KBOX-04 | N3 s iobU=2.4 | Textový parametr je 2.4 s jedním místem; pásmo pro skrytí je 2. |
| KBOX-05 | Skrytí N3 při 2.4, potom 2.9 | Pásmo zůstává 2, N3 zůstane skrytá. |
| KBOX-06 | Skrytí při 2.4, potom 3.0 | Nové pásmo 3 je vyšší než 2, N3 se obnoví. |
| KBOX-07 | Skrytí při 2.4, potom 1.5 a2.1 | Původní základna 2 se poklesem nesníží; při 2.1 se N3 neobnoví. |
| KBOX-08 | Skrytá N3 s neurčitelnou základnou, pak konečné pásmo | Konečné nové pásmo obnoví N3, protože základna byla null. |
| KBOX-09 | Neurčitelné nové pásmo | N3 se jen kvůli null pásmu neobnoví. |
| KBOX-10 | N2 byla skrytá a aktuální vstupní seznam vse už N2 neobsahuje | Její klíč se zapomene; při pozdější nové N2 se může ukázat. |
| KBOX-11 | Nové jídlo s jiným UTC okamžikem | N1 má jiný klíč a není skryté starým jídlem. |
| KBOX-12 | Stejný okamžik N1 v jiném časovém vyjádření | UTC ISO identita zůstává stejná. |
| KBOX-13 | Zavíratelný box s prázdným seznamem a zapnutím | Filtr prázdný seznam zpracuje a uklidí neaktuální klíče, potom vrátí prázdný podstrom. |
| KBOX-14 | Vypnutý globální přepínač | Vrací se prázdný podstrom ještě před filtrem; paměť skrytí se tím sama nevyčistí. |
| KBOX-15 | Nezavíratelná varianta se stejnou radou | Neskrytý původní seznam se ukazuje bez použití registru skrytí přehledu. |
| KBOX-16 | Stisk křížku nad N2,N3 | Předají se právě obě viditelné rady; změna notifieru vyvolá nový průchod. |
| KBOX-17 | skryj s prázdným iterable | Přesto zvýší notifier, i když nepřibude klíč. |
| KBOX-18 | Explicitní reset | Vymaže množinu a pásmo, ale nezmění notifier ani nastavení. |
| KBOX-19 | Dvě N3 v jednom volání skryj | Základnu určí poslední N3; helper vstup nededuplikuje ani nevaliduje. |
| KBOX-20 | Restart izolátu | Vzniká nový výchozí statický paměťový stav; nejde o obnovu uloženého seznamu skrytí. |
| KBOX-21 | Karta návrhu bez kladné correction | Doložený caller tento box vůbec nevloží; samotný widget korekci nevyhodnocuje. |
| KBOX-22 | Chybějící lokalizace v _box | Null assertion není tichý fallback; není doloženo bezpečné vykreslení. |
| KBOX-23 | Obnovení N3 při vyšším pásmu | Nemění se dávka ani IOB; mění se jen filtr viditelnosti. |
| KBOX-24 | Samotné časové čekání bez dalšího volání filtru | Nevzniká automatická časová expirace skrytí. |

## Meze doložení

Vlastní widgetový soubor byl celý přečten ručně. U volajících míst, nastavení a překladů jsou popsány jen konkrétní návaznosti. Nebyl spuštěn Flutter, výpočet, test, zařízení ani síť; zdrojový styl není snímek obrazovky. Podmínky N1–N3 a jejich odborná omezení mají vlastní [serverovou kartu](../../technika/korekcni-upozorneni.md#calc-correction-information-warnings). Klinická vhodnost textového pokynu, soulad se skutečným podáním a úplnost IOB vyžadují samostatné posouzení.
