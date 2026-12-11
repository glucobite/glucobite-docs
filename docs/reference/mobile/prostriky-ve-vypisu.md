# Prostřiky a přiřazené dávky ve výpisu

[Reference implementace](../README.md) · [Technický tok](../../technika/prostriky-ve-vypisu.md) · [Viditelnost a nastavení](../../technika/vzhled-aplikace.md) · [Klasifikace prostřiku](../../medicina/prostriky.md)

Tento modul upravuje, které z již načtených položek mají samostatný řádek. Neskrývá dávku v databázi, nemaže ji ani nemění příznak prostřiku. Přiřazená dávka se může zobrazit pod jídlem místo druhého samostatného řádku. Prostřik lze v seznamu dočasně odhalit bez změny trvalého nastavení.

Vlastní soubor je `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart`. Následuje všech devět jednotek a šest polí. Výklad vychází z doslovného čtení aktuálního zdroje dne 5. listopadu 2026; aplikace, widget, DB ani syntetický výpočet nebyly spuštěny. Starší posudky notifieru, klasifikace a IOB tím nejsou obnoveny.

## Pole a předané callbacky

| Vlastník | Deklarace | Výchozí hodnota a význam |
|---|---|---|
| `VyrezVypisu<T>` | `final List<T> radky` | Povinné, bez výchozí hodnoty. Pořadí vybraných položek; seznam není kopírován ani zmrazen. |
| `VyrezVypisu<T>` | `final int skrytychProstriku` | Povinné, bez výchozí hodnoty. Počet samostatně skrytých prostřiků konečného procházeného prefixu. |
| `top-level` | `final ValueNotifier<bool> _nezobrazovatVychozi = ValueNotifier<bool>(false)` | Počáteční `false`. Jediný sdílený měnitelný fallback. |
| `SkryteProstrikyRadek` | `static const Key radekKey = Key('b7_skryte_prostriky')` | Konstantní klíč vnitřního `InkWell`. |
| `SkryteProstrikyRadek` | `final int pocet` | Povinné, bez výchozí hodnoty. Hodnota `<= 0` skrývá celý widget. |
| `SkryteProstrikyRadek` | `final VoidCallback onZobrazit` | Povinné, bez výchozí hodnoty. `void Function()`, předané přímo `onTap`, bez vlastní persistence. |

Obě funkce pro čtení položek jsou synchronní: `InsulinDoseRow? Function(T polozka)` a `int? Function(T polozka)`. Vrácené `null` má odlišnou roli od nulového ID nebo nulového množství. Akce řádku má typ `VoidCallback`, tedy `void Function()`. Žádný z těchto kontraktů sám nepotvrzuje trvalé uložení či dokončení vzdálené operace.

<a id="symbol-c097de0fc5eb91b3"></a>

## 1. VyrezVypisu

ID: `SYMBOL-c097de0fc5eb91b3`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:32` až řádek 39.

```dart
class VyrezVypisu<T>
```

**Účel.** Přenáší výsledek výběru: samostatné řádky a počet prostřiků skrytých v procházené části vstupu.

**Vstupy a výchozí hodnoty.** Typ T je typ původní položky. Dvě povinná pole doplňuje konstruktor: `List<T>` radky a int skrytychProstriku. Žádná implicitní výchozí hodnota.

**Výstup.** Objekt `VyrezVypisu<T>`; radky zachovávají relativní pořadí vybraných vstupů.

**Postup a větve.** Třída je označená @immutable a obě pole jsou final. Seznam se ale nekopíruje ani nemění na neměnný; final chrání referenci, nikoli obsah List.

**Vedlejší účinky.** Třída sama nemá I/O, výpočty ani posluchače.

**Chyby a omezení.** Neověřuje záporný počet ani soulad počtu s obsahem. Externí změna předaného seznamu se projeví ve stejném objektu.

**Životnost a souběh.** Bez vlastní synchronizace a životního cyklu; stabilitu seznamu musí zajistit držitel.

**Volající a návaznosti.** Vytváří jej vnitřní vyber, čte Přehled i Deník při sestavování řádků.

**Ruční příklad `FEED9-01` — neprovedený.** Konstrukci předáme symbolický seznam [A], potom do téhož seznamu přidáme B. Očekávaně radky obsahuje i B; příklad nebyl spuštěn.

<a id="symbol-42571055ae22b3ab"></a>

## 2. VyrezVypisu.new

ID: `SYMBOL-42571055ae22b3ab`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:33` až řádek 33.

```dart
const VyrezVypisu({required List<T> radky, required int skrytychProstriku})
```

**Účel.** Přiřadí obě povinné hodnoty výsledku bez úprav.

**Vstupy a výchozí hodnoty.** `List<T>` radky a int skrytychProstriku jsou povinné, bez defaultu. Typové doplnění popisuje this-parametry zdroje.

**Výstup.** Nová instance `VyrezVypisu<T>`; možnost const vyžaduje odpovídající konstantní argumenty.

**Postup a větve.** Přímo uloží odkazy/hodnoty do polí; žádná kopie, normalizace ani kontrola počtu.

**Vedlejší účinky.** Žádný zápis mimo vytvářený objekt.

**Chyby a omezení.** Ani záporný počet zde nevyvolá vlastní validační chybu.

**Životnost a souběh.** Samotné vytvoření nezamyká předaný seznam.

**Volající a návaznosti.** Používá jej vyrezVypisu.vyber pro každý nový průchod.

**Ruční příklad `FEED9-02` — neprovedený.** Předáme prázdný seznam a skrytychProstriku=-1. Konstruktor hodnotu přijme; až widget s počtem <=0 zůstane prázdný.

<a id="symbol-fad074828f05167d"></a>

## 3. vyrezVypisu

ID: `SYMBOL-fad074828f05167d`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:58` až řádek 116.

```dart
VyrezVypisu<T> vyrezVypisu<T>({required List<T> polozky, required InsulinDoseRow? Function(T polozka) davka, required int? Function(T polozka) serverIdJidla, required bool zobrazitProstriky, bool vazanyProstrikPodJidlem = true, int? limit})
```

**Účel.** Vybere samostatné řádky výpisu, skryje volitelné prostřiky a zabrání dvojímu vykreslení dávky vedle viditelného jídla.

**Vstupy a výchozí hodnoty.** Vstupní `List<T>` již musí být správně vyfiltrovaný a seřazený. Synchronní davka vrací dávku nebo null; serverIdJidla vrací serverové ID jídla nebo null. zobrazitProstriky je povinné. vazanyProstrikPodJidlem má default true; limit má default null, tedy bez omezení.

**Výstup.** `VyrezVypisu<T>` s novým seznamem, ale stejnými odkazy na položky. Počet skrytých je počet vyřazených samostatných prostřiků pouze v konečném procházeném prefixu, nikoli všech prostřiků databáze.

**Postup a větve.** Nejprve projde všechny polozky pro množinu ID jídel. Spustí vyber, chybějící pohlcující jídla přidává do vyloučených a výběr opakuje. Při deterministických callbacks nad stabilním vstupem každé opakování přidá dosud nevyloučené ID, takže skončí. Nesortuje a nevyřazuje smazané, staré či cizí záznamy.

**Vedlejší účinky.** Vytváří místní seznamy/množiny; databázi ani příznaky dávky nemění. Předané callbacky mohou mít vlastní účinky a bývají volány opakovaně, nejsou memoizované.

**Chyby a omezení.** Bez catch. Chyba callbacku nebo iterace se propaguje. Neověřuje stabilitu callbacků, množství, účet ani ID>0. Pro limit0 či záporný limit je výstup prázdný a skrytychProstriku0, ale předběžný sběr ID všech jídel stále proběhne.

**Životnost a souběh.** Čistě synchronní koordinace, žádné await, zrušení, transakce či generační ochrana. Mutace vstupu nebo stavové callbacks mohou narušit předpoklad stabilního průchodu.

**Volající a návaznosti.** Přehled volá přes _vyrezPoslednichZaznamu s limitem7 a vazanyProstrikPodJidlem:false. Deník přes vyrezDeniku používá defaulttrue a nemá lokální limit.

**Ruční příklad `FEED9-03` — neprovedený.** Symbolické pořadí [dávka k jídlu J, jiný řádek X, jídlo J], limit1: první průchod pohltí dávku, ukáže X a zjistí chybějící J; po vyloučení J vrátí samostatnou dávku.

<a id="symbol-87b800cc14c1c75c"></a>

## 4. vyrezVypisu.vyber

ID: `SYMBOL-87b800cc14c1c75c`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:72` až řádek 105.

```dart
({VyrezVypisu<T> vyrez, Set<int> chybi}) vyber(Set<int> vyloucena)
```

**Účel.** Provede jediný průchod s danou množinou jídel, která nesmějí pohltit samostatné dávky.

**Vstupy a výchozí hodnoty.** `Set<int>` vyloucena je synchronní lokální parametr; ostatní vstupy a úplnou množinu ID jídel čte z uzávěru vyrezVypisu.

**Výstup.** Pojmenovaný record obsahuje vyrez a chybi, tedy množinu ID, jejichž dávka byla pohlcena, ale jídlo se nakonec nezobrazilo.

**Postup a větve.** Před každou položkou ověří limit počtu již přidaných řádků. Připojená dávka se nejprve pohltí, je-li její jídlo přítomné a nevyloučené a platí vazanyProstrikPodJidlem nebo dávka není prostřik. Poté samostatný isPrime podle volby zvýší skryte a přeskočí se. Ostatní položky přidá. Z vybraných řádků znovu sestaví ID jídel a vrátí rozdíl pohlcena minus zobrazena.

**Vedlejší účinky.** Nové místní seznamy a množiny, žádná změna polozky/dávky; skryte je čítač řádků, bez deduplikace.

**Chyby a omezení.** Limit je kontrolován před zpracováním dalšího vstupu: prostřiky za již naplněným limitem se nepočítají. Prostřik pohlcený pod jídlo se nepřičte ke skrytým. Žádný isDeleted filtr ani validace ID, callback chyby nezachytí.

**Životnost a souběh.** Lokální synchronní funkce; neukládá odběr a nelze ji volat mimo uzávěr. serverIdJidla může být pro stejný řádek voláno opakovaně.

**Volající a návaznosti.** Pouze nadřazená vyrezVypisu, poprvé s prázdnou množinou a dále s narůstající vyloucena.

**Ruční příklad `FEED9-04` — neprovedený.** Vstup [prostřik P1, řádek X, prostřik P2], zobrazitfalse a limit1: vrátí [X], skryte1. P2 se neprochází. Při defaulttrue se prostřik přiřazený k viditelnému jídlu pohltí bez zvýšení skryte.

<a id="symbol-bc6db2235457d38c"></a>

## 5. soucetDavekJidla

ID: `SYMBOL-bc6db2235457d38c`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:122` až řádek 134.

```dart
double? soucetDavekJidla(Iterable<InsulinDoseRow> davky, int? serverIdJidla)
```

**Účel.** Sečte skutečné nesmazané dávky z předaného výběru se stejnou serverovou vazbou na jídlo.

**Vstupy a výchozí hodnoty.** `Iterable<InsulinDoseRow>` davky a nullable int serverIdJidla. InsulinDoseRow.amount je double v jednotkách zaznamenaného inzulinu; helper nepřevádí jednotky.

**Výstup.** Null znamená chybějící ID nebo žádný přičtený řádek. Double může být známá nula; není zaměnitelná s null.

**Postup a větve.** Při null ID se ihned vrátí bez iterace. Jinak přeskočí jinou vazbu, isPrime a isDeleted. Každý zbylý amount přičte a zvýší počet; vrátí součet, pokud počet není0.

**Vedlejší účinky.** Pouze čtení předaných řádků. Bez DB dotazu, persistence, převodu či zaokrouhlení.

**Chyby a omezení.** Neověřuje pozitivitu, konečnost, čas, účet, insulinType ani duplicity. Opakovaný řádek se přičte opakovaně; NaN/Infinity se neodfiltrují. Chyba iterátoru se propaguje.

**Životnost a souběh.** Synchronní jediný průchod; žádná atomická vazba na souběžný DB stream.

**Volající a návaznosti.** Přehled u viditelného jídla předá aktuální snapshot navázaných dávek. Při chybějících stream datech caller předává prázdný seznam; to zde vede na null, nikoli důkaz úplné historie. Zobrazení U/zaokrouhlení zajišťuje až existující dashboardMealRowMeta a jeho formatter.

**Ruční příklad `FEED9-05` — neprovedený.** Pro stejné symbolické J obsahuje vstup způsobilé +1U a -1U, navíc prostřik +2U. Vrátí známou0.0; při samotném prostřiku vrátí null. Jde o ruční ilustraci větví, nikoli radu dávkování.

<a id="symbol-effea014a2fd82cd"></a>

## 6. zobrazitProstrikPeraListenable

ID: `SYMBOL-effea014a2fd82cd`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:144` až řádek 149.

```dart
ValueNotifier<bool> zobrazitProstrikPeraListenable()
```

**Účel.** Vybere sdílený živý notifier trvalé volby zobrazování prostřiků.

**Vstupy a výchozí hodnoty.** Bez parametrů. Používá `GetIt.instance` a top-level fallback _nezobrazovatVychozi s počáteční false.

**Výstup.** Přímo `ValueNotifier<bool>` z AppSettingsNotifier, pokud je registrován; jinak přímo společný fallback. Nejde o bool snímek ani nový notifier při každém volání.

**Postup a větve.** Ověří `isRegistered<AppSettingsNotifier>()`, potom vyzvedne instanci. Samotný helper nic nenačítá, nepřihlašuje se na změnu registrace a nepersistuje.

**Vedlejší účinky.** Pouze DI lookup. Vrácený notifier je měnitelný a sdílený; callery jej v tomto flow čtou.

**Chyby a omezení.** DI lookup nemá catch. Chybějící registrace nevyhodí vlastní chybu, použije fallback. Pozdější registrace nenahradí automaticky již držený odkaz na fallback.

**Životnost a souběh.** Pomocník neposkytuje dispose. Příjemce si vypůjčuje sdílený notifier, vlastnictví tím nepřebírá. Top-level final chrání odkaz na fallback, nikoli jeho value.

**Volající a návaznosti.** Přehled a Deník inicializují pole z výsledku a poslouchají jej. DI načte AppSettingsNotifier před jeho registrací; jeho setter a persistence jsou již samostatně popsány.

**Ruční příklad `FEED9-06` — neprovedený.** Bez registrace dvě volání vrátí stejný fallback. Změní-li jej jiný držitel, změní se sdílená value; helper ji při dalším volání neresetuje nafalse.

<a id="symbol-2738730f02777f16"></a>

## 7. SkryteProstrikyRadek

ID: `SYMBOL-2738730f02777f16`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:154` až řádek 201.

```dart
class SkryteProstrikyRadek extends StatelessWidget
```

**Účel.** Představuje informační řádek o skrytých prostřicích a akci pro jejich dočasné odhalení.

**Vstupy a výchozí hodnoty.** Povinný int pocet a VoidCallback onZobrazit, volitelný zděděný Key? key. Statická konstanta radekKey má typ Key a hodnotu Key('b7_skryte_prostriky').

**Výstup.** Bezstavový widget; vlastní build vrátí prázdný widget nebo klepatelný lokalizovaný řádek.

**Postup a větve.** Data drží ve final polích. Neprovádí výběr ani přepočet skrytých řádků. Jeho radekKey identifikuje vnitřní InkWell.

**Vedlejší účinky.** Jen sestavení stromu widgetů; žádné úložiště, callback odběr ani interní setState.

**Chyby a omezení.** Nemá vlastní fallback pro chybějící lokalizaci v neprázdné větvi. Počet není validován konstruktorem.

**Životnost a souběh.** Žádný vlastní timer/listener/busy stav. Nový počet přichází z rodiče při jeho sestavení.

**Volající a návaznosti.** Přehled jej umístí pod seznam; Deník před seznam. Každý rodič při klepnutí nastaví vlastní dočasný bool a resetuje jej při změně záložky.

**Ruční příklad `FEED9-07` — neprovedený.** Rodič předá pocet3 a symbolický callback. Widget počet nesníží ani nezmění trvalou volbu, pouze zobrazí řádek a předá akci.

<a id="symbol-43a687d1b0714cba"></a>

## 8. SkryteProstrikyRadek.new

ID: `SYMBOL-43a687d1b0714cba`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:155` až řádek 158.

```dart
const SkryteProstrikyRadek({Key? key, required int pocet, required VoidCallback onZobrazit})
```

**Účel.** Uloží počet a synchronní callback, klíč předá předkovi.

**Vstupy a výchozí hodnoty.** Volitelný nullable Key key bez explicitního defaultu; povinný int pocet a VoidCallback onZobrazit. Typy jsou rozvinuté z this/super parametrů aktuálního zdroje a předka StatelessWidget.

**Výstup.** Instance SkryteProstrikyRadek bez vyvolání callbacku.

**Postup a větve.** Žádný assert, normalizace ani tvorba kopie dat. Vnější key widgetu není totéž jako statický radekKey na vnitřním InkWell.

**Vedlejší účinky.** Pouze inicializace objektu.

**Chyby a omezení.** Záporný počet přijme; callback je podle typu nenulový. Jeho případné chyby patří až provedení akce.

**Životnost a souběh.** Nezahajuje asynchronní práci. VoidCallback je void Function(), nelze z něj odvodit potvrzení uložené změny.

**Volající a návaznosti.** Přehled a Deník předají lambda nastavení vlastního _prostrikyDocasne, nikoli setter AppSettingsNotifier.

**Ruční příklad `FEED9-08` — neprovedený.** Předáme key rodiče a callback přičítající symbolický čítač. Konstrukce čítač nezmění; vnitřní identifikační klíč zůstává radekKey.

<a id="symbol-dda1aff3e37f7d9a"></a>

## 9. SkryteProstrikyRadek.build

ID: `SYMBOL-dda1aff3e37f7d9a`. Umístění: `mobile/lib/presentation/widgets/prostriky_ve_vypisu.dart:171` až řádek 200.

```dart
Widget build(BuildContext context)
```

**Účel.** Sestaví prázdnou větev nebo vizuální nabídku odhalení prostřiků.

**Vstupy a výchozí hodnoty.** BuildContext context pro AppLocalizations a zděděné prostředí; stav čte z pocet a onZobrazit.

**Výstup.** Při pocet<=0 const SizedBox.shrink(); jinak InkWell s textem počtu a akce z lokalizace.

**Postup a větve.** V prázdné větvi nevyhledává lokalizaci. V neprázdné používá `AppLocalizations.of(context)!`, InkWell.onTap=onZobrazit, minimální výšku48 logických pixelů, vnitřní vodorovné/svislé odsazení16/8, ikonu visibility_off_outlined velikosti16, mezeru8 a Expanded text velikosti12.5 v `gb.text3`.

**Vedlejší účinky.** Při sestavení callback nevolá. Klepnutí předává callback přímo; v těle není persistentní změna ani vlastní stav.

**Chyby a omezení.** Chybějící AppLocalizations v neprázdné větvi způsobí selhání null assertion. Výjimka callbacku se zde nezachytává. Minimální rozměry a barva jsou deklarace stromu, nikoli výsledek měření/renderu/přístupnosti.

**Životnost a souběh.** Stateless sestavení; žádný vlastní odběr notifieru, zámek nebo čekání na callback.

**Volající a návaznosti.** Flutter sestavení po vložení SkryteProstrikyRadek rodičem; rodič určuje počet, obnovu a účinek akce.

**Ruční příklad `FEED9-09` — neprovedený.** pocet0 i bez lokalizace skončí prázdně. Pro pocet2 s dostupnou českou lokalizací se skládá text „2 prostřiky skryty · zobrazit“; klepnutí volá dodanou akci. Widget ani lokalizace nebyly spuštěny.

## Hranice návazností

Přehled volá výběr s `vazanyProstrikPodJidlem: false`, protože pod jídlem zobrazuje součet bez prostřiků. Deník používá výchozí `true`, protože pod jídlem vykresluje také přiřazený prostřik. Pohlcený prostřik se proto v Deníku nepočítá mezi samostatně skryté. Samotný helper nemá informaci, jak rodič podřízený obsah skutečně vykreslí.

U součtu nepoužitelnost či nedostupnost dat nesmí být vysvětlena jako laboratorně známá nula: `null` a `0.0` jsou různé výsledky. Součet sám nezaokrouhluje a nevaliduje množství. Způsob zápisu U zajišťuje již samostatný formatter Přehledu, ne tento soubor.
