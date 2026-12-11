# Technické logy: redakce textu a souhrn čtení pera

[Souvislosti a pravidla](../../technika/logy-redakce-a-cteni-pera.md) · [Reference](../README.md) · [Dříve popsaný maskMac](mobilni-ochrany-r1-md.md)

Maskování textu a záznam čtení pera jsou dvě vrstvy. První nahrazuje známé vzory markery. Druhá uloží vybraný souhrn do místních preferences a sama jeho obsah nerediguje. Diagnostický export jejich výsledky teprve propojí.

Všech 18 zde uvedených jednotek odpovídá zdrojům přečteným 5. listopadu 2026. Již přijatý `maskMac` zůstává pouze kontext; jeho tělo se znovu neposuzovalo. Příklady jsou **NOT_EXECUTED** a obsahují výhradně symbolické řetězce. Skutečné logy, tokeny, série, databáze nebo zachycená data nebyly otevřeny. Popis kódu nepotvrzuje anonymizaci, bezpečnost, klinickou vhodnost nebo úplnost ochrany osobních údajů.

## Konstanty a deklarovaná data

`PenReadLog.prefsKey` je `static const String` s hodnotou `'pen_nfc_read_log_v1'`. `maxEntries` je `static const int` s hodnotou `50`; omezení se uplatní při přidávání, nikoli při každém čtení. `nativeKeys` je `static const List<String>` se 17 jmény vypsanými v technické kapitole. `_phi` je `const String` s hodnotou `'<phi>'`.

Redaktor používá 16 deklarací typu `RegExp`. Jejich přesné algoritmické vzory, case flags a meze jsou v [technické kapitole](../../technika/logy-redakce-a-cteni-pera.md#regexove-deklarace). Vzory nejsou skutečné citlivé vstupy. Konstanty ani jednotlivá native jména nejsou další funkční identity.

## Přehled jednotek

- [`maskSerial`](#symbol-ca8f2d406633494f)
- [`redactTechnical`](#symbol-64da55c19fbc2069)
- [`redactTechnical.@replaceAllMapped:1`](#symbol-c992fb1b44d5c3a3)
- [`redactTechnical.@replaceAllMapped:2`](#symbol-52ab7dbef7c43987)
- [`redactTechnical.@replaceAllMapped:3`](#symbol-f3e1fb6800c9b9e6)
- [`redactTechnical.@replaceAllMapped:4`](#symbol-50dddbfad3860258)
- [`redactTechnical.@replaceAllMapped:5`](#symbol-4bf980efc4b4b5cd)
- [`redactTechnical.@replaceAllMapped:6`](#symbol-12bd9c9e18192973)
- [`redactTechnical.@replaceAllMapped:7`](#symbol-8b91487335134d01)
- [`sanitizeForTelemetry`](#symbol-cce785ab29bdb003)
- [`PenReadLog`](#symbol-f3a3ab21ae6b4912)
- [`PenReadLog._`](#symbol-cd22421b52cf39cb)
- [`PenReadLog.append`](#symbol-63d2a9e6bc9f6a19)
- [`PenReadLog.entries`](#symbol-314240e5b88df385)
- [`PenReadLog._decode`](#symbol-ef6c2775fc41199e)
- [`PenReadLog.exportLines`](#symbol-cc61e4fb033dab63)
- [`PenReadLog.formatEntry`](#symbol-09f5cde2cc2cab2c)
- [`PenReadLog.formatEntry.kv`](#symbol-aaffeee49be35bb4)

<a id="symbol-ca8f2d406633494f"></a>

## `maskSerial`

Převede sérii na prefix sn# a prvních osm hex znaků SHA256 z UTF8.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 26–34.

```dart
String maskSerial(String? serial)
```

**Vstupy a typy:** Povinný poziční `String? serial`. Null je dovolené; whitespace se neodstraňuje.

**Postup a větve:** Null/prázdno vrací `sn#—`. Jinak `sha256.convert(utf8.encode(serial)).toString()` a prvních osm znaků s prefixem `sn#`. Catch vrací `sn#?`.

**Výstup:** `String`: marker nebo zkrácený lowercase hex otisk. Bez soli a bez další kontextové identifikace.

**Vedlejší účinky:** Žádné I/O, uložení nebo síť. Hash se spočítá pouze v aplikaci při skutečném volání; zde neproběhl.

**Chyby a meze:** Není anonymizace, tajemství ani garantovaně jedinečné ID. Stejné vstupy zůstávají spojitelné a zkrácené otisky se mohou shodnout i pro jiné vstupy.

**Čas, stav a souběh:** Synchronní, bez mutable sdíleného stavu. Změna whitespace/case změní zpracovaný vstup; helper nenormalizuje.

**Volající a návaznosti:** NFC driver při úspěšném PenReadLog.append a běžných log řádcích, scan helper, cartridge service, DiagnosticsService wrapper a serial callback v redactTechnical.

**Konkrétní příklad — NOT_EXECUTED (LOG18-01):** null a prázdno mají stejný marker; stejný symbolický vstup opakovaně stejný tvar sn# +8 lowercasehex, skutečný digest nebyl počítán.

<a id="symbol-64da55c19fbc2069"></a>

## `redactTechnical`

Postupně nahrazuje rozpoznané textové vzory pro tajemství, identifikátory a klinický text.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 158–198.

```dart
String redactTechnical(String input)
```

**Vstupy a typy:** Povinný `String input`, bez délkového limitu v této funkci.

**Postup a větve:** Empty beze změny; jinak 16 regexů v pevném pořadí tajemství → identifikátory → klinický text → dlouhé číselné řady. Volný text je před klinickými páry/jednotkami; sedm callbacků zachová jen vybrané skupiny.

**Výstup:** `String` po náhradách nebo `<redaction-failed>` při zachycené výjimce. Vstupní řetězec se nemění, vrací se nová hodnota.

**Vedlejší účinky:** Žádné I/O nebo odeslání. Vytváří průběžné textové kopie; samotné volání neukládá log.

**Chyby a meze:** Textové vzory nejsou JSON/URL parser. Nevolá maskMac a nezaručuje odstranění libovolného osobního údaje. Obecná krátká čísla mohou zůstat; bezklíčové série či nepokryté tvary mohou zůstat také.

**Čas, stav a souběh:** Synchronní postup; pozdější regexy pracují s výsledky předchozích náhrad. Catch kryje tělo try, není to schválení libovolných dat pro sdílení.

**Volající a návaznosti:** DiagnosticsService._redact, sanitizeForTelemetry a jeho bounded callerové ErrorTelemetry/DeviceContext. Celé služby a serverový redaktor se zde nepřejímají znovu.

**Konkrétní příklad — NOT_EXECUTED (LOG18-02):** Symbolické password=X => password=`<redacted>`; obyčejné line42 zůstává; bare MAC není v této funkci samostatně maskována.

<a id="symbol-c992fb1b44d5c3a3"></a>

## `redactTechnical.@replaceAllMapped:1`

Zachová prefix pragma key a nahradí jeho hodnotu.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 164–164.

```dart
(m) => '${m.group(1)}<redacted>'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Použije `m.group(1)` z `_rePragmaKey` a připojí `<redacted>`. Skupina nese původní pragma/rekey prefix s oddělovačem.

**Výstup:** `String` pro náhradu jednoho match.

**Vedlejší účinky:** Nevykonává SQL pragma; pouze skládá text.

**Chyby a meze:** Platnost skupiny vychází z konkrétního regexu. Nemá vlastní catch; chybu náhrady zachytává vnější try redaktoru.

**Čas, stav a souběh:** Synchronní callback, bez await nebo vlastního stavu.

**Volající a návaznosti:** První replaceAllMapped uvnitř redactTechnical; není externí handler DB.

**Konkrétní příklad — NOT_EXECUTED (LOG18-03):** Pro symbolický pragma key=X zachová prefix a doplní `<redacted>`; původní X se nekopíruje.

<a id="symbol-52ab7dbef7c43987"></a>

## `redactTechnical.@replaceAllMapped:2`

Zachová jméno secret klíče, ale sjednotí oddělovač na rovnítko.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 167–167.

```dart
(m) => '${m.group(1)}=<redacted>'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Zachová `m.group(1)` jako klíč a připojí `=<redacted>`. Původní dvojtečka/mezery se nepřenášejí.

**Výstup:** `String` náhrady jednoho secret key/value match.

**Vedlejší účinky:** Pouze textová náhrada; žádná změna tokenu nebo hesla v úložišti.

**Chyby a meze:** Regex končí na vlastních stopznacích: u hodnoty s mezerami nemusí odstranit celý volný text. Klíč zůstává v původním case.

**Čas, stav a souběh:** Synchronní; pracuje po dřívějších pragma/Bearer/JWT náhradách.

**Volající a návaznosti:** Druhý replaceAllMapped redaktoru, nad `_reSecretKv`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-04):** Symbolické PIN:X => PIN=`<redacted>`; mezery/uvozovky vstupu se tímto callbackem nereprodukují.

<a id="symbol-f3e1fb6800c9b9e6"></a>

## `redactTechnical.@replaceAllMapped:3`

Zachová vybraný query prefix včetně ? či & a rovnítka.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 168–168.

```dart
(m) => '${m.group(1)}<redacted>'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Zachová `m.group(1)` včetně `?`/`&`, názvu query parametru a `=`, připojí `<redacted>`.

**Výstup:** `String` náhrady jednoho vybraného query match.

**Vedlejší účinky:** Žádné skutečné otevření URL ani HTTP.

**Chyby a meze:** Jen vyjmenované query klíče a textový tvar; neprovádí percent-decoding ani validaci URL.

**Čas, stav a souběh:** Synchronní; vidí text už po `_reSecretKv`.

**Volající a návaznosti:** Třetí replaceAllMapped redaktoru, `_reUrlSecret`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-05):** Query prefix ?auth= se zachová a syntetická hodnota je nahrazena markerem; celý URL se nevaliduje.

<a id="symbol-50dddbfad3860258"></a>

## `redactTechnical.@replaceAllMapped:4`

Nahradí hodnotu rozpoznaného serial klíče hashovým markerem.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 174–174.

```dart
(m) => '${m.group(1)}=${maskSerial(m.group(2))}'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Zachová serial klíč z group1; hodnotu group2 předá maskSerial a spojí rovnítkem. Vzor vyžaduje první alfanumerický znak a další nejméně tři alfanumerické/hyphen znaky.

**Výstup:** `String` s klíčem a hashovým markerem, případný nepokrytý suffix vstupu zůstane mimo match.

**Vedlejší účinky:** Pouze transformace textu a hash helperu, nikoli zápis do pera.

**Chyby a meze:** Underscore není součást hodnoty regexu; může zůstat suffix. Bare serial bez rozpoznaného klíče není tímto callbackem vyhledán.

**Čas, stav a souběh:** Synchronní; bez čekání a bez cache série.

**Volající a návaznosti:** Čtvrtý replaceAllMapped redaktoru, `_reSerialKv`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-06):** Syntetický zápis serial=DEVICE-A odpovídá celé alfanumerické/hyphen hodnotě a vrátí serial=sn# následované osmi hex znaky. U syntetického serial=DEVICE_A vzor skončí před podtržítkem: suffix _A zůstane. Skutečný digest nebyl vypočítán.

<a id="symbol-4bf980efc4b4b5cd"></a>

## `redactTechnical.@replaceAllMapped:5`

Nahradí rozpoznanou volnotextovou hodnotu markerem `<phi>`.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 181–181.

```dart
(m) => '${m.group(1)}=$_phi'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Zachová klíč z group1 a doplní `=<phi>`. Regex bere volný text do stopznaku nebo rozpoznané hranice dalšího klíče.

**Výstup:** `String` s markerem místo rozpoznané volnotextové oblasti.

**Vedlejší účinky:** Žádné čtení pacientských poznámek zde; příklady jsou pouze symbolické.

**Chyby a meze:** Seznam názvů a regexová hranice nejsou univerzální rozpoznání citlivého textu. Formát i cizí nepokryté části se mohou zachovat.

**Čas, stav a souběh:** Běží před klinickými páry a jednotkami, aby se nepřeredigovalo jen první číslo uvnitř textu.

**Volající a návaznosti:** Pátý replaceAllMapped redaktoru, `_rePhiFreeTextKv`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-07):** Symbolické note=TEXT_A TEXT_B;code=X => note=`<phi>`;code=X pro rozpoznanou oblast note, žádný reálný text.

<a id="symbol-12bd9c9e18192973"></a>

## `redactTechnical.@replaceAllMapped:6`

Nahradí jednu rozpoznanou klinickou klíč/hodnota dvojici.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 182–182.

```dart
(m) => '${m.group(1)}=$_phi'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Zachová group1 klíče a doplní `=<phi>`. Hodnota je podle regexu jeden vymezený úsek, nikoli nutně číselná.

**Výstup:** `String` náhrady klinického key/value match.

**Vedlejší účinky:** Žádný výpočet glukózy, dávky nebo léčebné rozhodnutí.

**Chyby a meze:** Nevyhodnocuje klinickou pravdivost či jednotky. Vyjmenované klíče mohou maskovat i technický text, ostatní mohou minout.

**Čas, stav a souběh:** Synchronní, po volném textu a před near/bg/unit pravidly.

**Volající a návaznosti:** Šestý replaceAllMapped redaktoru, `_rePhiKv`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-08):** Symbolické glucose=X a iob=Y se zpracují jako oddělené rozpoznané páry; nejde o výpočet glukózy.

<a id="symbol-8b91487335134d01"></a>

## `redactTechnical.@replaceAllMapped:7`

Zachová klinické slovo i omezenou mezeru před číslem.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 185–185.

```dart
(m) => '${m.group(1)}${m.group(2)}$_phi'
```

**Vstupy a typy:** Implicitní `Match m`; cílový typ `String Function(Match m)`.

**Postup a větve:** Vrátí group1 klinického slova, group2 povolených spojovacích znaků a `<phi>` místo čísla. Spojovací část má omezenou délku a nesmí obsahovat číslici, newline, dvojtečku, tečku nebo lomítko.

**Výstup:** `String`, zachová slovo a jeho separátor.

**Vedlejší účinky:** Pouze text, ne klinická interpretace čísla.

**Chyby a meze:** Jde o konkrétní slovní prefixy/číslicové meze; rozpoznání všech jazyků či čísel nezaručuje.

**Čas, stav a souběh:** Synchronní callback, jeho výjimky spadají do vnějšího try.

**Volající a návaznosti:** Sedmý replaceAllMapped redaktoru, `_rePhiNear`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-09):** Syntetické glucose následované jednou mezerou a číslem => glucose `<phi>`; oddělovač s : je z near vzoru vyloučen.

<a id="symbol-cce785ab29bdb003"></a>

## `sanitizeForTelemetry`

Rediguje, ořízne okrajové whitespace a potom omezí délku.

Umístění: `mobile/lib/core/utils/log_redaction.dart`, řádky 201–206.

```dart
String? sanitizeForTelemetry(String? input, int maxLen)
```

**Vstupy a typy:** Povinné poziční `String? input` a `int maxLen`.

**Postup a větve:** Null vrátí null; jinak redactTechnical, trim; empty po trim vrátí null. Až pak porovná `String`.length a případně zavolá substring(0,maxLen).

**Výstup:** `String?`; nula jako limit může z neprázdného textu udělat prázdný nenull řetězec.

**Vedlejší účinky:** Žádný upload; pouze sestavení návratového textu.

**Chyby a meze:** Záporný limit není validován a může způsobit RangeError mimo catch redaktoru. Oříznutí může rozdělit i marker; počet podle `String`.length není byte limit exportu.

**Čas, stav a souběh:** Synchronní, bez catch vlastního substring/trim kroku. Null nebo empty redakce obejdou délkové porovnání.

**Volající a návaznosti:** ErrorTelemetry při vybraných polích s kladnými limity, DeviceContext._clean. Sanitace jednotlivého pole nedokládá redakci celé události.

**Konkrétní příklad — NOT_EXECUTED (LOG18-10):** Nenulový neprázdný symbolický text a maxLen0 => prázdný nenull řetězec; maxLen−1 => chyba substring; null input => null i při−1.

<a id="symbol-f3a3ab21ae6b4912"></a>

## `PenReadLog`

Sdružuje statické ukládání a textový export souhrnu čtení pera.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 24–150.

```dart
class PenReadLog
```

**Vstupy a typy:** Statická utility třída se třemi vlastními konstantami: prefsKey:`String`, maxEntries:`int`=50, nativeKeys:`List<String>` se 17 klíči.

**Postup a větve:** append sestaví souhrn, entries dekóduje seznam, exportLines a formatEntry jej formátují. Soukromý konstruktor není veřejná inicializace.

**Výstup:** Statické metody a konstanty; nejde o stream nebo databázový auditní model.

**Vedlejší účinky:** Append čte/zapisuje preferences; ostatní metody jen čtou nebo formátují.

**Chyby a meze:** Žádný owner/account/server namespace v klíči; vlastní třída obsah povolených stringů nerediguje. Z toho nelze dovodit skutečný únik nebo rozsah cizího úklidu při logout.

**Čas, stav a souběh:** Žádný vlastní mutex, serial queue, transakce, retry nebo doba expirace.

**Volající a návaznosti:** NovoPen6NfcDriver přidává výsledek čtení; DiagnosticsService.export čte texty a teprve je rediguje.

**Konkrétní příklad — NOT_EXECUTED (LOG18-11):** Dva oddělené izoláty či nezávislé zastaralé cache mohou vycházet ze stejného dřívějšího seznamu. Třída nemá cross-isolate transakční merge; běžné append v jednom izolátu nelze bez dalšího označit za stejnou race, protože setter aktualizuje jeho cache synchronně. Jde o ruční kontrakt, nikoli pozorovanou ztrátu.

<a id="symbol-cd22421b52cf39cb"></a>

## `PenReadLog._`

Soukromý bezparametrový konstruktor pro statickou utility třídu.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 25–25.

```dart
PenReadLog._();
```

**Vstupy a typy:** Bez argumentů; private `PenReadLog._()`, není const.

**Postup a větve:** Prázdné tělo; nepřistupuje k preferences, čtení pera ani registraci.

**Výstup:** Instance `PenReadLog` vytvořitelná tímto konstruktorem jen ve stejné Dart knihovně.

**Vedlejší účinky:** Žádné.

**Chyby a meze:** Není externě dostupný konstruktor služby ani povinný veřejný inicializační krok.

**Čas, stav a souběh:** Synchronní, bez stavu nebo lifecycle hooks.

**Volající a návaznosti:** Veřejné použití je přes statické metody, ne přes konstrukci z jiné knihovny.

**Konkrétní příklad — NOT_EXECUTED (LOG18-12):** Vnější knihovna používá PenReadLog.append; private constructor není veřejný krok inicializace.

<a id="symbol-63d2a9e6bc9f6a19"></a>

## `PenReadLog.append`

Sestaví JSON záznam a uloží jej na konec seznamu preferences.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 53–87.

```dart
static Future<void> append({required String source, required String outcome, String? code, String? serialMask, Map<Object?, Object?>? native, int? dartDurationMs, DateTime? now})
```

**Vstupy a typy:** Povinné pojmenované `String source`, `String outcome`; volitelné `String? code`, `String? serialMask`, `Map<Object?, Object?>? native`, `int? dartDurationMs`, `DateTime? now`.

**Postup a větve:** Sestaví at ISO8601 a základní pole; nullable volitelné se přidají jen při nenull. Z native převezme pouze 17 vyjmenovaných klíčů s hodnotou `num`/`bool`/`String`. Read-copy-add-trim od začátku na50-write.

**Výstup:** `Future<void>`; potlačená chyba se neliší od dokončeného zápisu. Bool výsledku setStringList není použit.

**Vedlejší účinky:** Čtení a zápis jednoho SharedPreferences StringList. now není převáděn na UTC, timestamp zůstane v podobě toIso8601String předaného `DateTime`.

**Chyby a meze:** serialMask se pouze uloží do serial, nekontroluje se maska. Klíčový/typový allowlist nevaliduje obsah model/error_class a dalších stringů. JsonEncode nebo prefs chyba se potlačí, nepřibude potvrzení či retry.

**Čas, stav a souběh:** Mezi načtením seznamu a voláním setStringList zde není await. Přečtený legacy SharedPreferences2.5.5 setter synchronně aktualizuje cache stejného izolátu před návratem platformního Future, takže běžné dvě append ve stejném izolátu tímto postupem samy nedokládají přepsání stejného snapshotu. Vlastní lock ani transakční merge mezi oddělenými či zastaralými cache a platformním úložištěm však třída neposkytuje. Skutečná ztráta dat nebyla pozorována. Cap počítá uložené JSON řetězce, ne jejich byte délku ani úspěšně dekódované záznamy.

**Volající a návaznosti:** NFC driver success předává maskSerial(serial) a read_log; null result/PlatformException/generic catch přidávají odlišné souhrny. Celý NFC algoritmus se neobnovuje.

**Konkrétní příklad — NOT_EXECUTED (LOG18-13):** Nepovolený native klíč se nepřevezme, povolený model:`String` se převezme beze změny. Při51uložených položkách po append zůstane posledních50 seznamu, nikoli podle timestamps.

<a id="symbol-314240e5b88df385"></a>

## `PenReadLog.entries`

Načte uložený seznam a zachová úspěšně dekódované mapy v pořadí.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 90–101.

```dart
static Future<List<Map<String, Object?>>> entries()
```

**Vstupy a typy:** Bez argumentů.

**Postup a větve:** Získá prefs seznam, pro každou položku zavolá _decode a do nového seznamu vloží jen mapy. Při chybě načítání vrátí prázdný seznam.

**Výstup:** `Future<List<Map<String, Object?>>>` ve stávajícím pořadí uloženého seznamu, bez časového sortu.

**Vedlejší účinky:** Čte preferences; nic nemaže ani neopravuje v uloženém seznamu.

**Chyby a meze:** Nedělá další maxEntries cap, allowlist hodnot, redakci ani account filter. Prázdno nerozlišuje absenci a selhání načítání.

**Čas, stav a souběh:** Jednorázový snapshot, ne odběr změn; malformed položky se jen při vrácení vynechají.

**Volající a návaznosti:** exportLines; _decode je pomocník pro každý `String`.

**Konkrétní příklad — NOT_EXECUTED (LOG18-14):** Seznam validmap, malformedtext, validmap => dvě mapy v původním pořadí; [] nerozlišuje prázdno a chybu preferences.

<a id="symbol-ef6c2775fc41199e"></a>

## `PenReadLog._decode`

Zkusí dekódovat JSON objekt do mapy s řetězcovými klíči.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 103–110.

```dart
static Map<String, Object?>? _decode(String raw)
```

**Vstupy a typy:** Povinný `String raw`, pouze JSON text jedné položky.

**Postup a větve:** jsonDecode; jen `Map<String,dynamic>` se převede přes `Map<String,Object?>`.from, jiný typ nebo catch => null.

**Výstup:** `Map<String, Object?>?`; vnitřní objekty/listy/null mohou zůstat.

**Vedlejší účinky:** Žádné storage změny a žádná redakce.

**Chyby a meze:** Není schema validator. Nevyžaduje at/source/outcome a nefiltruje neznámé klíče.

**Čas, stav a souběh:** Synchronní dekódování jedné předané položky; chyby nekazí jiné položky v entries.

**Volající a návaznosti:** PenReadLog.entries.

**Konkrétní příklad — NOT_EXECUTED (LOG18-15):** JSONarray se vynechá, JSONobject s neznámým klíčem se přijme; nežádoucí data se zde neověřují.

<a id="symbol-cc61e4fb033dab63"></a>

## `PenReadLog.exportLines`

Převede každou načtenou mapu na jeden textový element seznamu.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 113–116.

```dart
static Future<List<String>> exportLines()
```

**Vstupy a typy:** Bez argumentů.

**Postup a větve:** Await entries a pro každou vrácenou mapu zavolá formatEntry.

**Výstup:** `Future<List<String>>`; jeden element na přijatou mapu, nikoli záruka jednoho fyzického řádku.

**Vedlejší účinky:** Nevytváří soubor a neodesílá síť; pouze načte preferences a sestaví texty.

**Chyby a meze:** Nemá vlastní catch nebo redakci. Newline v předaném textovém poli se neescapuje; případná chyba formátování může propagovat.

**Čas, stav a souběh:** Jednorázový snapshot; žádný stream, automatický export nebo retry.

**Volající a návaznosti:** DiagnosticsService získané řádky před zápisem do bufferu výslovně předává _redact.

**Konkrétní příklad — NOT_EXECUTED (LOG18-16):** Dvě mapy => dva prvky `List<String>`; soubor se nevytvoří a text může být následně redigován diagnostics callerem.

<a id="symbol-09f5cde2cc2cab2c"></a>

## `PenReadLog.formatEntry`

Složí pevně uspořádaný technický souhrn z vybraných polí.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 118–149.

```dart
static String formatEntry(Map<String, Object?> e)
```

**Vstupy a typy:** Povinná `Map<String, Object?> e`.

**Postup a větve:** `StringBuffer` nejprve at/source/outcome s otazníkem při null. Poté 20 kv volání v pevném pořadí; serial se zobrazí pod labelem pero, ostatní label/key mapování je vypsáno v technické kapitole.

**Výstup:** `String` technického souhrnu, bez koncového newline přidaného touto metodou.

**Vedlejší účinky:** Mutuje pouze lokální `StringBuffer`, vstupní mapu nemění.

**Chyby a meze:** Čas neparsuje; redakci, hash, JSON quoting nebo newline escaping nedělá. Není obecně chráněn catch; spoléhá na stringify předaných hodnot.

**Čas, stav a souběh:** Synchronní, bez řazení nebo kontroly stáří. Podstatné je pořadí kv volání, ne pořadí klíčů mapy.

**Volající a návaznosti:** exportLines; nested kv čte uzavřenou mapu e.

**Konkrétní příklad — NOT_EXECUTED (LOG18-17):** Nulová a false hodnota vybraného pole se objeví; null a prázdný text se nepřidají; timestamp řetězec není parsován ani řazen.

<a id="symbol-aaffeee49be35bb4"></a>

## `PenReadLog.formatEntry.kv`

Vnořený helper přidá neprázdnou přítomnou hodnotu do sdíleného bufferu.

Umístění: `mobile/lib/core/services/pen_read_log.dart`, řádky 123–126.

```dart
void kv(String label, String key)
```

**Vstupy a typy:** Povinné poziční `String label` a `String key`; uzavírá `Map<String, Object?> e` a `StringBuffer b`.

**Postup a větve:** v=e[key]; jen při v!=null a neprázdném textu interpolace doplní mezeru, label, rovnítko a hodnotu.

**Výstup:** `void`; návratem je pouze doplnění lokálního bufferu.

**Vedlejší účinky:** Mutuje uzavřený `StringBuffer`, ne mapu nebo preferences.

**Chyby a meze:** Bez trim: whitespace není empty. 0 a false se nepřeskakují. Bez redakce a vlastního catch převodu na text.

**Čas, stav a souběh:** Synchronní lokální funkce, nedá se samostatně získat jako veřejná metoda třídy.

**Volající a návaznosti:** Dvacet explicitních volání ve formatEntry; nestává se novou veřejnou API cestou.

**Konkrétní příklad — NOT_EXECUTED (LOG18-18):** 0 => label=0, false => label=false, jedna mezera se zachová, null a empty se vynechají; žádné maskování.
