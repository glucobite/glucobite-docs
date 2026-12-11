# Potvrzované odvolání a místní vysvětlení dopadů

[Reference](../README.md) · [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md) · [Návod](../../uzivatel/souhlasy.md)

Úplné významové karty uvedených souborů; celá sada má 99 symbolů pěti modulů. 74 kontrol vykonalo vybrané původní řídicí metody a pomocníky s výslovnými náhradami závislostí. Vizuální stromy byly posouzeny staticky, bez Flutter renderu.

## Modul `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart`

<a id="symbol-6f4da1edacf5474a"></a>
### `telo409`

**ID:** `SYMBOL-6f4da1edacf5474a` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:52`

```dart
Map<dynamic, dynamic>? telo409(DioException e)
```

Převezme rozbalení strukturované chyby z centrálního konfliktniTelo.

**Vstupy, výsledek, účinky a meze:** Zkouší obaly error, detail a přímé tělo podle jejich obsahu s řetězcovým code. Samotná delegace nekontroluje HTTP status, nepřekládá JSON řetězec a neprovádí síť; používá rozpoznání i výklad dopadu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-45f6cbe41d98143e"></a>
### `jeZastaveniSberu`

**ID:** `SYMBOL-45f6cbe41d98143e` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:85`

```dart
bool jeZastaveniSberu(DioException e)
```

Rozpozná přesně HTTP 409 s kódem revoke_stops_data_collection.

**Vstupy, výsledek, účinky a meze:** Jiný konflikt, chybějící response nebo jiný stav vrátí false. Nestačí libovolný status 409. Rozbalení kódu deleguje telo409; bez zápisu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-5a7690916de5f21b"></a>
### `DopadOdvolani`

**ID:** `SYMBOL-5a7690916de5f21b` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:95`

```dart
class DopadOdvolani
```

Drží seznam zdrojů, které se zastaví, a seznam zdrojů s neznámým stavem.

**Vstupy, výsledek, účinky a meze:** Není výsledkem provedeného odpojení; jde o varování sestavené z chybové odpovědi před potvrzeným revoke. Getter popis skládá české vysvětlení.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-7ac56345e2faa8e7"></a>
### `DopadOdvolani.new`

**ID:** `SYMBOL-7ac56345e2faa8e7` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:98`

```dart
const DopadOdvolani({required this.zastaviSe, required this.nejiste})
```

Uchová oba povinné seznamy názvů pro potvrzovací dialog.

**Vstupy, výsledek, účinky a meze:** Neověřuje jejich jména, neodstraňuje duplicity a nekopíruje předané seznamy. Const konstruktor nemá I/O.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-f4b763e37948a4da"></a>
### `DopadOdvolani.popis`

**ID:** `SYMBOL-f4b763e37948a4da` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:106`

```dart
String get popis
```

Sestaví odstavce o známých a nejistých zdrojích; pokud oba seznamy chybí, uvede obecné zastavení připojených zdrojů.

**Vstupy, výsledek, účinky a meze:** Vždy doplní, že dřívější zdravotní záznamy zůstávají a jejich výmaz je samostatný. Neprázdná věta není důkazem skutečného odpojení nebo dokončeného výmazu. Používá dialog zastavení sběru.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-16146ad0f8e881b7"></a>
### `rozeberDopad`

**ID:** `SYMBOL-16146ad0f8e881b7` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:149`

```dart
DopadOdvolani rozeberDopad(DioException e)
```

Z rozbalené chyby vytvoří DopadOdvolani, přednostně z názvů zastavi_se a nejiste.

**Vstupy, výsledek, účinky a meze:** Pokud je alespoň jeden nový seznam neprázdný, starší počty se už nedoplňují. Jinak čte aktivni_integrace: pouze int>0 zastavení, int<0 nejistota, ostatní ignoruje. Neznámý klíč zachová jako text. Bez detailu vrátí dva prázdné seznamy, které popis vysvětlí obecně.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-470f4c38377d2c8a"></a>
### `rozeberDopad.@forEach:1`

**ID:** `SYMBOL-470f4c38377d2c8a` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:175`

```dart
(klic, hodnota)
```

Převede jeden starší počet připojení na název ve známé nebo nejisté skupině.

**Vstupy, výsledek, účinky a meze:** Dexcom/Libre/Garmin/Oura mají místní názvy, jiný klíč se vypíše doslova. Nula, double, řetězec a null se nepřidají; chybějící klíče se automaticky neoznačí za nejisté. Rozsah je kompatibilní starší odpověď, ne inventura všech dnešních integrací.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-6e0ba37b1f961f0d"></a>
### `_seznamTextu`

**ID:** `SYMBOL-6e0ba37b1f961f0d` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:190`

```dart
List<String> _seznamTextu(dynamic raw)
```

Z listového vstupu vytvoří pevný seznam neprázdných oříznutých textů.

**Vstupy, výsledek, účinky a meze:** Jiný typ vrátí prázdný seznam. Prvky převádí toString, takže přijme i čísla; neočekávané hodnoty nejsou validací serverových jmen.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-895dc723cc121413"></a>
### `_seznamTextu.@map:1`

**ID:** `SYMBOL-895dc723cc121413` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:193`

```dart
(e)
```

Převede nenulový prvek na oříznutý String, null na prázdný text.

**Vstupy, výsledek, účinky a meze:** Bez lokalizace nebo seznamu povolených názvů; následná where odstraňuje prázdné prvky.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-b8b8938c1405be98"></a>
### `_seznamTextu.@where:1`

**ID:** `SYMBOL-b8b8938c1405be98` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:194`

```dart
(s)
```

Ponechá pouze neprázdný výsledek textového převodu.

**Vstupy, výsledek, účinky a meze:** Neodstraňuje duplicity a nezjišťuje, zda zdroj existuje nebo je připojen.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-8113fcea3c4fd62b"></a>
### `zeptejSeNaOdvolani`

**ID:** `SYMBOL-8113fcea3c4fd62b` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:202`

```dart
Future<bool> zeptejSeNaOdvolani(BuildContext context, String purpose)
```

Zobrazí místní dopad odvolání běžného účelu a vrátí vědomé potvrzení jako bool.

**Vstupy, výsledek, účinky a meze:** Dopad bere z dopadPro, u neznámého účelu přizná neznalost rozsahu. Zavření bez výsledku znamená false. Samotná funkce nevolá revoke. V izolované orchestraci byl výsledek dialogu výslovně nahrazen; strom kontrolován staticky.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="ui-010d013eacda0d48"></a>
**Otevření dialogu `UI-010d013eacda0d48`** (`showDialog<bool>`, `odvolani_s_potvrzenim.dart:211`, vlastník `zeptejSeNaOdvolani`): Obecný dialog před odvoláním souhlasu (`showDialog<bool>`). Titulek a text dopadu jsou z `dopadPro(purpose)`; u neznámého účelu dialog přizná, že neumí popsat, co se vypne. „Nechat zapnuté“ vrátí `false`, „Přesto odvolat“ `true`; zavření bez volby se bere jako `false`.

<a id="symbol-6374f0dd5b21bbd8"></a>
### `zeptejSeNaOdvolani.@builder:1`

**ID:** `SYMBOL-6374f0dd5b21bbd8` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:213`

```dart
(dialogContext)
```

Sestaví posuvný dialog s názvem, vysvětlením a dvojicí jednoznačných akcí.

**Vstupy, výsledek, účinky a meze:** Nečte serverový právní katalog a nemění souhlas. Místní texty je nutné vykládat podle skutečných bran, nikoli jako samostatný důkaz všech jejich účinků.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-d985f199ccd13d6f"></a>
### `zeptejSeNaOdvolani.@builder:1.@onPressed:1`

**ID:** `SYMBOL-d985f199ccd13d6f` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:228`

```dart
()
```

Akcí Nechat zapnuté zavře dialog s výsledkem false.

**Vstupy, výsledek, účinky a meze:** Volající neodešle běžné odvolání. U již neudělené položky může být popisek nepřesný; sám nic nezapíná.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-6eca22f8eaa0ed3b"></a>
### `zeptejSeNaOdvolani.@builder:1.@onPressed:2`

**ID:** `SYMBOL-6eca22f8eaa0ed3b` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:233`

```dart
()
```

Akcí Přesto odvolat zavře dialog s výsledkem true.

**Vstupy, výsledek, účinky a meze:** Teprve nadřazený odvolejSPotvrzenim následně odešle serverový požadavek; stisk sám nezaručuje úspěch API.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-fe556bf3a867c89e"></a>
### `zeptejSeNaZastaveniSberu`

**ID:** `SYMBOL-fe556bf3a867c89e` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:242`

```dart
Future<bool> zeptejSeNaZastaveniSberu(
  BuildContext context,
  DioException e,
)
```

Ukáže konkrétní serverový dopad odpojení a upozornění na ztrátu alarmových vstupů při jediném zdroji glykémie.

**Vstupy, výsledek, účinky a meze:** Dopad parsuje rozeberDopad. True vrátí jen potvrzovací akce, dismiss je false. Nedělá druhý HTTP požadavek sama; jeho provedení řídí odvolejSPotvrzenim. Zobrazení nebylo Flutter testem provedeno.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="ui-de9bfb5297fa96e2"></a>
**Otevření dialogu `UI-de9bfb5297fa96e2`** (`showDialog<bool>`, `odvolani_s_potvrzenim.dart:251`, vlastník `zeptejSeNaZastaveniSberu`): Dialog „Odvoláním se zastaví sběr dat“ (`showDialog<bool>`) podle odpovědi serveru (`rozeberDopad`). Ukáže popis dopadu, tučně větu o nočních alarmech u jediného zdroje glykémie a možnost souhlas znovu udělit. „Zrušit“ vrátí `false`, „Odvolat a zastavit sběr“ `true`, zavření bez volby `false`.

<a id="symbol-d59afd0d74dbb235"></a>
### `zeptejSeNaZastaveniSberu.@builder:1`

**ID:** `SYMBOL-d59afd0d74dbb235` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:253`

```dart
(dialogContext)
```

Sestaví dialog Odvoláním se zastaví sběr dat se seznamem dopadů a výrazným upozorněním na jediný zdroj.

**Vstupy, výsledek, účinky a meze:** Obsah vysvětluje ponechání zdravotní historie a možnost znovu připojit zdroje. Nezaručuje odpojení každého současného transportu; rozsah má serverová implementace.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-29d808e017c4b0b9"></a>
### `zeptejSeNaZastaveniSberu.@builder:1.@onPressed:1`

**ID:** `SYMBOL-29d808e017c4b0b9` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:279`

```dart
()
```

Zavře dialog akcí Zrušit a vrátí false.

**Vstupy, výsledek, účinky a meze:** Druhý potvrzený požadavek se neodešle. První serverový konflikt není dokončené odvolání.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-33992ff86ec2e41a"></a>
### `zeptejSeNaZastaveniSberu.@builder:1.@onPressed:2`

**ID:** `SYMBOL-33992ff86ec2e41a` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:283`

```dart
()
```

Zavře dialog akcí Odvolat a zastavit sběr a vrátí true.

**Vstupy, výsledek, účinky a meze:** Volající teprve potom odešle potvrzujiVypnutiSberu:true. Návrat dialogu není důkazem odpovědi druhého požadavku.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-86152c77b51ddf84"></a>
### `odvolejSPotvrzenim`

**ID:** `SYMBOL-86152c77b51ddf84` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:292`

```dart
Future<bool> odvolejSPotvrzenim({
  required BuildContext context,
  required ConsentsRepository repo,
  required String purpose,
})
```

Spojuje oba potvrzovací postupy a vrací true po úspěšném revoke nebo false při odstoupení či ztrátě kontextu před potřebným dialogem.

**Vstupy, výsledek, účinky a meze:** Běžný účel nejprve vyžaduje mounted a místní potvrzení. Integrace zkusí API přímo. Rozpoznaný konflikt 409 vyžádá serverový dialog a pak druhé revoke s příznakem true; odmítnutí nic neopakuje. Nerozpoznaná Dio chyba se diagnostikuje a propustí, jiné chyby také propagují. Druhá HTTP chyba už nemá další potvrzovací smyčku. Integrace nemá mounted kontrolu před prvním API. Bez obecného automatického retry.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-bbb270ff71b8624b"></a>
### `_cernaSkrinka`

**ID:** `SYMBOL-bbb270ff71b8624b` · **Umístění:** `mobile/lib/presentation/pages/consents/odvolani_s_potvrzenim.dart:352`

```dart
void _cernaSkrinka(DioException e, String purpose, {required String duvod})
```

Zaznamená důvod neotevřeného dialogu a tvar chyby do debug výstupu a asynchronní telemetrie.

**Vstupy, výsledek, účinky a meze:** Předává typy obalů, účel, HTTP stav, metodu/cestu a případný řetězcový code z detail; responseBody nastaví null. U obalu error tento konkrétní diagnostický výběr code nečte. Nejde o záznam celé odpovědi ani univerzální důkaz absence citlivých metadat. Try zachytí synchronní chyby; nečekaná Future telemetrie není awaitována.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

## Modul `mobile/lib/presentation/pages/consents/dopad_souhlasu.dart`

<a id="symbol-70a1a1fdeef8557a"></a>
### `DopadSouhlasu`

**ID:** `SYMBOL-70a1a1fdeef8557a` · **Umístění:** `mobile/lib/presentation/pages/consents/dopad_souhlasu.dart:51`

```dart
class DopadSouhlasu
```

Místní textový model odlišuje stav bez souhlasu od změny při odvolání.

**Vstupy, výsledek, účinky a meze:** Tři povinné texty, volitelná prosba a příznak doporučení. Šest záznamů konstantní mapy se používá v panelu a dialogu, ne k serverové autorizaci. Znění UI obsahuje širší tvrzení než podmíněné brány; příručka je nepřebírá jako provozní či klinické záruky.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-6c5e24780e10908c"></a>
### `DopadSouhlasu.new`

**ID:** `SYMBOL-6c5e24780e10908c` · **Umístění:** `mobile/lib/presentation/pages/consents/dopad_souhlasu.dart:54`

```dart
const DopadSouhlasu({
    required this.bezSouhlasu,
    required this.nadpisOdvolani,
    required this.priOdvolani,
    this.prosba,
    this.doporucujeme = false,
  })
```

Sestaví neměnný textový popis s nepovinnou prosbou a doporucujeme:false ve výchozím stavu.

**Vstupy, výsledek, účinky a meze:** Nemá vedlejší účinky. Doporučení true mají oba diagnostické účely; stránka však příznak sama nevyhodnocuje, zobrazuje případnou prosbu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

<a id="symbol-7b6674a7bcd451c5"></a>
### `dopadPro`

**ID:** `SYMBOL-7b6674a7bcd451c5` · **Umístění:** `mobile/lib/presentation/pages/consents/dopad_souhlasu.dart:222`

```dart
DopadSouhlasu? dopadPro(String purpose)
```

Vrátí místní popis známého účelu nebo null.

**Vstupy, výsledek, účinky a meze:** Přímý lookup v šesti položkách, bez trimu, náhradního serverového textu nebo HTTP. Neznámý účel řeší volající přiznáním neznámého dopadu.

**Souvislosti:** [Průchod obrazovkami](../../technika/souhlasy-obrazovky.md), [mobilní datová cesta](../../technika/souhlasy-mobil.md) a [serverové rozhodnutí](../../technika/souhlasy-server.md) rozlišují zobrazení, místní značku, serverový účinek a jeho ověření.

