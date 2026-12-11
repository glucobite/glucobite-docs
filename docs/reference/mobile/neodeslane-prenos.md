# Přenos neodeslaných záznamů – úplná reference

Tato reference zachovává úplný základ 138 jednotek souboru `mobile/lib/data/local/neodeslane_prenos.dart`. Aktualizace N-4 z 4. 11. 2026 níže mění šest vlastněných jednotek pro nepřenositelné změny senzorů. Ostatní zdrojové řádky a otisky zůstávají historickým základem; nejsou hromadně nově ověřené. Navazuje na [technický průchod](../../technika/neodeslane-prenos.md). Statický přezkum neprokazuje instalaci ani běh mobilu.

## Rozsah

- historický základ 29. 10.: 1 457 řádků, SHA-256 `3501b6a2573143a54a5b874b3b132b0f36324aff324d42390cb68ee74c6415f3`;
- aktuální soubor N-4 má 1 466 řádků, SHA-256 `8c3d256ecadc7056908363e6037edad4d83bac34726cb5eeb2ce431f9609f4d9`; jeho úplné ruční čtení slouží vymezení změny, aktualizace registrů se týká pouze šesti uvedených jednotek;
- inventář: 138 vlastněných symbolů – 86 pojmenovaných deklarací a 52 vnořených callbacků;
- top-level konstanty, pole tříd a výchozí hodnoty jsou v pracovním supplementu; nejsou uměle vydávány za funkce;
- odkazy na databázi, Syai a UI jsou kontext, nikoli vlastnictví této reference.

## Kontrolní slovo

<a id="symbol-d16ec6ddcb9c595a"></a>
### `slovoMojeOpsano`

- Druh: `function`; řádky 72.
- Podpis: `bool slovoMojeOpsano(String vstup)`.
- Význam: Po ořezání a převodu na velká písmena ověří kontrolní slovo MOJE.

## Přenosný model

<a id="symbol-9be78052811d7938"></a>
### `NeodeslanyZaznam`

- Druh: `class`; řádky 89–138.
- Podpis: `class NeodeslanyZaznam`.
- Význam: Neměnný přenosný záznam se druhem, idempotentním klíčem, UTC časem a JSON daty.

<a id="symbol-a409cd91bfc48e79"></a>
### `NeodeslanyZaznam.new`

- Druh: `constructor`; řádky 90–95.
- Podpis: `const NeodeslanyZaznam({required druh, required klic, required cas, required data})`.
- Význam: Vytvoří přenosný záznam; validaci obsahu neprovádí.

<a id="symbol-deaeb38a3941ad70"></a>
### `NeodeslanyZaznam.toJson`

- Druh: `method`; řádky 109–114.
- Podpis: `Map<String, Object?> toJson()`.
- Význam: Serializuje druh, klíč, UTC čas a datový objekt.

<a id="symbol-1b87f4db63810efe"></a>
### `NeodeslanyZaznam.fromJson`

- Druh: `method`; řádky 117–137.
- Podpis: `static NeodeslanyZaznam fromJson(Object? j)`.
- Význam: Načte a tvarově ověří přenosný záznam; neznámý druh nebo vadný tvar odmítne.

## Identita serveru a účtu

<a id="symbol-f148b398900967f5"></a>
### `ZdrojNeodeslanych`

- Druh: `class`; řádky 143–179.
- Podpis: `class ZdrojNeodeslanych`.
- Význam: Nese adresu serveru a číselné ID účtu a odvozuje jejich otisky.

<a id="symbol-ba7389e901ea1279"></a>
### `ZdrojNeodeslanych.new`

- Druh: `constructor`; řádky 144.
- Podpis: `const ZdrojNeodeslanych({required server, required userId})`.
- Význam: Vytvoří popis zdroje, včetně případu neznámé identity.

<a id="symbol-0ac5813a937214cb"></a>
### `ZdrojNeodeslanych.otiskServeru`

- Druh: `getter`; řádky 149.
- Podpis: `String? get otiskServeru`.
- Význam: Vrací otisk originu serveru, nebo null při neznámé adrese.

<a id="symbol-64b9fc9b531f910a"></a>
### `ZdrojNeodeslanych.otiskUctu`

- Druh: `getter`; řádky 152–154.
- Podpis: `String? get otiskUctu`.
- Význam: Vrací otisk složeného klíče server|uživatel, jen jsou-li obě části známé.

<a id="symbol-7408077010037839"></a>
### `ZdrojNeodeslanych.jeStejny`

- Druh: `method`; řádky 157–161.
- Podpis: `bool jeStejny({required String? server, required int? userId})`.
- Význam: Porovná účet i server pomocí otisku; neúplná identita nikdy není shoda.

<a id="symbol-6b7e287ff5502f70"></a>
### `ZdrojNeodeslanych.toJson`

- Druh: `method`; řádky 163–168.
- Podpis: `Map<String, Object?> toJson()`.
- Význam: Zapíše server, oba otisky a user ID do hlavičky.

<a id="symbol-af1a2a37e11fef3f"></a>
### `ZdrojNeodeslanych.fromJson`

- Druh: `method`; řádky 170–178.
- Podpis: `static ZdrojNeodeslanych fromJson(Object? j)`.
- Význam: Tolerantně načte identitu; vadná pole převede na neznámá.

## Počty

<a id="symbol-cda4f10eba75323e"></a>

## `NeprenesitelneNeodeslane`

`SYMBOL-cda4f10eba75323e` · class · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:183`.

```dart
class NeprenesitelneNeodeslane
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Nese pět nepřenášených složek pro exportní hlavičku a vysvětlení před uvolněním dat. |
| Vstupy a jednotky | fotky,upravy,operace,telemetrie,senzory jsou int s výchozí nulou; senzory v běžném sběru znamenají příznak0/1 neodeslané změny seznamu. |
| Výsledek | Objekt s jednotlivými počty a odvozeným blokujici; neobsahuje skutečný seznam senzorů ani zdravotní payload. |
| Postup a větve | Uchová pole; blokujici sčítá fotky+upravy+operace+senzory, telemetrii vynechá. toJson zapisuje všech pět polí, fromJson je tolerantně čte. |
| Možné účinky při volání | Samotný model nemá I/O, nic neodesílá ani nemaže. |
| Chyby a meze | Nevaliduje nezápornost ani horní mez; libovolně sestavený senzory není vynucený bool. Počet v JSON nepřenáší seznam senzorů. |
| Volající a souvislosti | seberNeodeslane, sestavExport/parsujBalik a exportní/přepínací dialogy. |
| Čas a souběh | Synchronní hodnotový model; žádné hodiny, timeout nebo atomické propojení s aktuálním prefs seznamem. |

**Příklad/kontrola (NOT_EXECUTED):** Model má fotky=2, senzory=1 a telemetrie=7, ostatní0. Očekávání: blokujici je3; telemetrie jej nezvyšuje. Objekt stále neobsahuje jedinou položku senzorového seznamu.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-23266870374135c4"></a>

## `NeprenesitelneNeodeslane.new`

`SYMBOL-23266870374135c4` · constructor · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:184`.

```dart
const NeprenesitelneNeodeslane({int fotky=0, int upravy=0, int operace=0, int telemetrie=0, int senzory=0})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vytvoří pět nepřenášených složek s výchozí nulou. |
| Vstupy a jednotky | Pět volitelných int podle podpisu; N4 přidává senzory=0. |
| Výsledek | Nový objekt s přesně předanými počty. |
| Postup a větve | Field-formals uloží hodnoty beze změny a bez validace. |
| Možné účinky při volání | Jen vytvoření objektu v paměti. |
| Chyby a meze | Záporné nebo větší senzory se neoříznou; běžný0/1 kontrakt dodává DB sběr. |
| Volající a souvislosti | Sběr, parsování hlavičky a výchozí prázdné nepřenesené hodnoty exportu. |
| Čas a souběh | Synchronní const konstrukce, bez čtení stavu nebo čekání. |

**Příklad/kontrola (NOT_EXECUTED):** Konstruktor bez argumentů; potom pouze senzory=1. Očekávání: První objekt má všech pět složek0, druhý senzorovou složku1. Konstruktor nic nenačte ani neověří její původ.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-1228e79079fd02d5"></a>

## `NeprenesitelneNeodeslane.blokujici`

`SYMBOL-1228e79079fd02d5` · getter · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:210`.

```dart
int get blokujici
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Vyčíslí nepřenositelné složky vyžadující vědomé zahození při přesunu. |
| Vstupy a jednotky | fotky,upravy,operace,senzory; telemetrie do součtu nevstupuje. |
| Výsledek | int prostého součtu čtyř složek. |
| Postup a větve | fotky+upravy+operace+senzory; bez deduplikace, clamp a DB dotazu. |
| Možné účinky při volání | Bez I/O. |
| Chyby a meze | Není počet přenositelných zdravotních řádků ani potvrzení jejich zálohy; ručně záporná složka může součet snížit. |
| Volající a souvislosti | OdeslatNaNovyServerDialog rozhoduje o potřebě slova ZAHODIT; samostatné přenositelné záznamy jsou stále nutné. |
| Čas a souběh | Okamžitý synchronní výpočet z polí této instance, ne nový snapshot prefs. |

**Příklad/kontrola (NOT_EXECUTED):** fotky=2, upravy=1, operace=0, senzory=1 a telemetrie=9. Očekávání: Výsledek4, protože telemetrie je mimo součet. Nejde o čtyři přenositelné zdravotní řádky.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-1f3a153f14ce8c62"></a>

## `NeprenesitelneNeodeslane.toJson`

`SYMBOL-1f3a153f14ce8c62` · method · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:212`.

```dart
Map<String,Object?> toJson()
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Zapíše do přenosné hlavičky všech pět nepřenesených počtů. |
| Vstupy a jednotky | Pole instance fotky,upravy,operace,telemetrie,senzory. |
| Výsledek | Nová Map&lt;String,Object?&gt; s pěti stejně pojmenovanými int hodnotami. |
| Postup a větve | Přímé přiřazení hodnot do mapy; senzory je pouze údaj o nepřenesení. |
| Možné účinky při volání | Lokální alokace mapy, bez zápisu souboru. |
| Chyby a meze | Nedoplňuje seznam senzorů, jeho owner ani potvrzení serveru; hodnoty neověřuje. |
| Volající a souvislosti | sestavExport.zakoduj jako nepreneseno; verze souboru zůstává1. |
| Čas a souběh | Synchronní serializační krok; čas exportu řeší hlavička jinde. |

**Příklad/kontrola (NOT_EXECUTED):** Instance má senzory=1. Očekávání: Výstupní mapa má číselné pole senzory:1 vedle dalších čtyř počtů; nemá pole se senzorovými sezeními. Samotná metoda soubor ještě neuloží.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-44599997d8c341b3"></a>

## `NeprenesitelneNeodeslane.fromJson`

`SYMBOL-44599997d8c341b3` · method · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:220`.

```dart
static NeprenesitelneNeodeslane fromJson(Object? j)
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Přečte pět informativních počtů i ze starší hlavičky bez senzory. |
| Vstupy a jednotky | Libovolný Object?; uvnitř lokální n převede num.toInt, ostatní nahradí0. |
| Výsledek | Model s pěti poli; nonMap dává všechny nuly, chybějící senzory také0. |
| Postup a větve | Pro Map zpracuje každé pole přes n; nezápornost ani0/1 senzory neověřuje. |
| Možné účinky při volání | Jen vytvoření modelu. |
| Chyby a meze | Není obecná ochrana před každou výjimkou num.toInt; zde vlastní catch není. Neobnovuje senzorová sezení. |
| Volající a souvislosti | parsujBalik při čtení nepreneseno z exportu. |
| Čas a souběh | Synchronní převod bez hodin, preference ani DB; chybějící údaj nepřepočítává z telefonu. |

**Příklad/kontrola (NOT_EXECUTED):** Starší nepreneseno mapa bez senzory; alternativně senzory je string "1" nebo číselná hodnota2.9. Očekávání: Výsledná složka je postupně0,0,2. Převod num.toInt neověřuje nezápornost ani příznak0/1 a nenahrává žádné senzory.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-67b084ea44936c6b"></a>
### `NeprenesitelneNeodeslane.fromJson.n`

- Druh: `function`; řádky 214.
- Podpis: `int n(Object? v)`.
- Význam: Lokální převod čísla na int s nulovým fallbackem.

<a id="symbol-2c8ef7a52fe021cb"></a>
### `pocetPodleDruhu`

- Druh: `function`; řádky 256–267.
- Podpis: `PocetNeodeslanych pocetPodleDruhu(Iterable<NeodeslanyZaznam> zaznamy)`.
- Význam: Sečte záznamy podle druhu a vrátí nulové fronty, fotky a telemetrii.

## Sběr

<a id="symbol-b0dc6d7eb54d3197"></a>
### `SberNeodeslanych`

- Druh: `class`; řádky 235–253.
- Podpis: `class SberNeodeslanych`.
- Význam: Výsledek sběru: přenosné záznamy, celkové počty a nepřenositelné počty.

<a id="symbol-023f5a11ce1f0ad9"></a>
### `SberNeodeslanych.new`

- Druh: `constructor`; řádky 236–240.
- Podpis: `const SberNeodeslanych({required zaznamy, required pocet, required nepreneseno})`.
- Význam: Složí výsledek sběru.

<a id="symbol-2b79710b2fb4b973"></a>
### `SberNeodeslanych.prenositelne`

- Druh: `getter`; řádky 244.
- Podpis: `PocetNeodeslanych get prenositelne`.
- Význam: Přepočítá přenosné záznamy do společného počítacího modelu.

<a id="symbol-b99600d81aa961a1"></a>

## `seberNeodeslane`

`SYMBOL-b99600d81aa961a1` · function · zdroj `mobile/lib/data/local/neodeslane_prenos.dart:310`.

```dart
Future<SberNeodeslanych> seberNeodeslane(AppDatabase db, {SharedPreferences? prefs})
```

| Oblast | Konkrétní význam |
|---|---|
| Účel | Připraví přenositelné neodeslané řádky sedmi druhů a oddělí nepřenositelné včetně změny senzorů. |
| Vstupy a jednotky | AppDatabase a volitelné prefs; DB se vybírá bez vlastního user filtru, podle účtově izolovaného místního úložiště. |
| Výsledek | SberNeodeslanych s časově vzestupnou unmodifiable list a celkovým PocetNeodeslanych; nepreneseno.senzory přebírá aktuální pocet.senzory. |
| Postup a větve | Nejdřív převod Syai, potom pending bez serverId (u prvních tří druhů i isDeleted=false). U první větve pro glykémie je od 5. listopadu 2026 výběr stavů rozšířen také o `pending_update`; současně dál platí `serverId IS NULL` a `isDeleted=false`. Aktualizace této jediné stavové podmínky neobnovuje ostatní části posudku. Mapuje původní data/klíče; jídlu dohledá serverMealId. Celkový počet a frontu čte zvlášť; kladný rozdíl počtů jsou úpravy, meal_event se stejným UUID vynechá z nepřenesených operací bez kontroly operation. Seřadí podle cas a sestaví pět nepřenesených složek. |
| Možné účinky při volání | Čte DB a prefs; závislostní převod Syai může již zapisovat DB. Sama nemaže ani neodesílá soubor/server. |
| Chyby a meze | DB/závislostní chyby propagují; nejde o čisté čtení ani atomický snapshot. Senzory nejsou osmý přenosný druh a neobsahují sezení. |
| Volající a souvislosti | ServerPole a login přesun do karantény, živý export a související dialogy. |
| Čas a souběh | Více postupných await bez společné transakce; počty a řádky mohou zachytit různé okamžiky. Před uvolněním má volající své opakované porovnání. |

**Příklad/kontrola (NOT_EXECUTED):** Telefon má jednu přenositelnou pending dávku bez serverId a senzorový marker s neprázdným seznamem. Očekávání: Přenositelný seznam může obsahovat dávku, nikoli senzor; nepreneseno.senzory je1. Syai převod může před sběrem zapisovat. Jednotlivé await nejsou společný snapshot.

[Souvislý technický tok](../../technika/neodeslane-prenos.md#neodeslana-zmena-senzoru). Ručně čtený zdroj; aplikace, DB, prefs ani test nebyly spuštěny.

<a id="symbol-bac799e1c9f0e46e"></a>
### `seberNeodeslane.@where:1`

- Druh: `callback`; řádky 322–325 (HEAD; v revizi inventury 311–314).
- Podpis: `(t)`.
- Význam: Od 5. listopadu 2026 sestavuje SQL podmínku pro stav `pending` **nebo** `pending_update`, současně `serverId IS NULL` a `isDeleted=false`. Nezahrnuje již odeslané řádky se serverovým ID ani smazané řádky jen kvůli stavu `pending_update`.
- Zdrojová návaznost: historická identita a řádky 311–314 zůstávají; vlastní přesný bridge ji váže na starý predikát 319–322 a současný 322–325. Nevznikl nový callback ani číslování.
- Typový kontext: `t` je bez zdrojové anotace. Kontrakt Drift `where` očekává tabulkový DSL vstup a výstup `Expression<bool>` pro SQL; nejde o vyhodnocení každého řádku Dart funkcí.

<a id="neodeslane-glykemie-delta-20261105"></a>

**Ruční příklady — NOT_EXECUTED:** `pending_update` s `serverId NULL` a nesmazaným stavem podmínku splní; jakákoli hodnota `serverId` odlišná od SQL `NULL` nebo smazaný řádek ji nesplní. `pending` zůstává povolený; stav mimo tuto dvojici podmínku nesplní. Žádná DB, úložiště, soubor, schránka, export, sdílení nebo přenos se při dokumentaci neotevřely ani nespustily. Změna tohoto predikátu není novou úplnou revizí sběru, dialogů, SyncService nebo všech DAO.

<a id="symbol-77e786428ef1d0c8"></a>
### `seberNeodeslane.@where:2`

- Druh: `callback`; řádky 348–351.
- Podpis: `(t)`.
- Význam: Filtr pending, bez server ID a nesmazané dávky.

<a id="symbol-e854d1df9f0c595c"></a>
### `seberNeodeslane.@where:3`

- Druh: `callback`; řádky 380–383.
- Podpis: `(t)`.
- Význam: Filtr pending, bez server ID a nesmazaná jídla.

<a id="symbol-73ad7b10ca1e8c3f"></a>
### `seberNeodeslane.@where:4`

- Druh: `callback`; řádky 381.
- Podpis: `(t)`.
- Význam: Vyhledá katalogové jídlo podle lokálního ID.

<a id="symbol-c17cbfb17795c520"></a>
### `seberNeodeslane.@where:5`

- Druh: `callback`; řádky 409.
- Podpis: `(t)`.
- Význam: Filtr pending hypo bez server ID.

<a id="symbol-f069a3af46fb2b4f"></a>
### `seberNeodeslane.@where:6`

- Druh: `callback`; řádky 431.
- Podpis: `(t)`.
- Význam: Filtr pending tlaku bez server ID.

<a id="symbol-b8bac7af259955d5"></a>
### `seberNeodeslane.@where:7`

- Druh: `callback`; řádky 453.
- Podpis: `(t)`.
- Význam: Filtr pending HbA1c bez server ID.

<a id="symbol-69ff6aaf7adccc7c"></a>
### `seberNeodeslane.@where:8`

- Druh: `callback`; řádky 471.
- Podpis: `(t)`.
- Význam: Filtr pending hmotnosti bez server ID.

<a id="symbol-70889ec6848d1f2a"></a>
### `seberNeodeslane.@sort:1`

- Druh: `callback`; řádky 512.
- Podpis: `(a, b)`.
- Význam: Řadí přenosné záznamy podle času.

## Chyby

<a id="symbol-453b4e661954d09d"></a>
### `ChybaBaliku`

- Druh: `class`; řádky 271–278.
- Podpis: `class ChybaBaliku implements Exception`.
- Význam: Kódovaná chyba čtení nebo kompatibility exportního balíku.

<a id="symbol-91d7d5b178aeae70"></a>
### `ChybaBaliku.new`

- Druh: `constructor`; řádky 264.
- Podpis: `const ChybaBaliku(String kod)`.
- Význam: Uloží kód chyby.

<a id="symbol-7de108064944a381"></a>
### `ChybaBaliku.toString`

- Druh: `method`; řádky 269.
- Podpis: `String toString()`.
- Význam: Vrátí diagnostický text s kódem.

<a id="symbol-ecf6afe5db21549b"></a>
### `ExportNadLimit`

- Druh: `class`; řádky 282–290.
- Podpis: `class ExportNadLimit implements Exception`.
- Význam: Chyba, když export nelze rozdělit do povolených souborů.

<a id="symbol-b96907edf4d7c19e"></a>
### `ExportNadLimit.new`

- Druh: `constructor`; řádky 275.
- Podpis: `const ExportNadLimit(String duvod)`.
- Význam: Uloží důvod překročení limitu.

<a id="symbol-ec6cbef56eff8bcb"></a>
### `ExportNadLimit.toString`

- Druh: `method`; řádky 281.
- Podpis: `String toString()`.
- Význam: Vrátí diagnostický text s důvodem.

## Převodní pomocníci

<a id="symbol-86d87f72b96e1795"></a>
### `_iso`

- Druh: `function`; řádky 286.
- Podpis: `String _iso(DateTime d)`.
- Význam: Převede čas na UTC ISO 8601.

<a id="symbol-0f618aa8e101f51d"></a>
### `_cas`

- Druh: `function`; řádky 296–299.
- Podpis: `DateTime? _cas(Object? v)`.
- Význam: Zkusí načíst textový čas a normalizuje jej do UTC.

<a id="symbol-2070f127d2da39a4"></a>
### `_cislo`

- Druh: `function`; řádky 293.
- Podpis: `double? _cislo(Object? v)`.
- Význam: Převede num na double, jinak vrátí null.

<a id="symbol-0470d9159bb5ffda"></a>
### `_cele`

- Druh: `function`; řádky 294.
- Podpis: `int? _cele(Object? v)`.
- Význam: Převede num na int, jinak vrátí null.

<a id="symbol-d87917330f7ce72f"></a>
### `_text`

- Druh: `function`; řádky 295.
- Podpis: `String? _text(Object? v)`.
- Význam: Vrátí String, jinak null.

## Záchrana Syai

<a id="symbol-b01a4f4bc11022ab"></a>
### `zachranaSyaiJakoZaznamy`

- Druh: `function`; řádky 541–564.
- Podpis: `List<NeodeslanyZaznam> zachranaSyaiJakoZaznamy(List<SyaiPolozka> mereni, {DateTime? ted})`.
- Význam: Převede Syai položky beze změny mmol/L na přenosné glykémie se zdrojem syai_app.

<a id="symbol-c7a13979f3f73246"></a>
### `zachranaSyaiKExportu`

- Druh: `function`; řádky 572–580.
- Podpis: `List<NeodeslanyZaznam> zachranaSyaiKExportu({Directory? dir})`.
- Význam: Best-effort načte záchranné Syai soubory; neznámá složka nebo chyba znamená prázdný seznam.

## Export

<a id="symbol-c53b5c494f5ede3a"></a>
### `noveIdExportu`

- Druh: `function`; řádky 585–591.
- Podpis: `String noveIdExportu([Random? rnd])`.
- Význam: Vygeneruje 16 náhodných bajtů jako 32 hex znaků; volitelný Random usnadňuje deterministické volání.

<a id="symbol-ef360cb9bdeabfe7"></a>
### `sestavExport`

- Druh: `function`; řádky 596–654.
- Podpis: `List<Uint8List> sestavExport({required zaznamy, required zdroj, nepreneseno = const NeprenesitelneNeodeslane(), DateTime? ted, String? exportId, int limitBajtu = kLimitSouboruNeodeslanych})`.
- Význam: Sestaví nejméně jednu JSON část, hlídá bajtový limit i maximální počet částí.

<a id="symbol-b9a74447c297bea5"></a>
### `sestavExport.zakoduj`

- Druh: `function`; řádky 607–621.
- Podpis: `Uint8List zakoduj(List<NeodeslanyZaznam> cast, int i, int n)`.
- Význam: Lokálně zakóduje jednu část s hlavičkou, zdrojem, počty a záznamy.

<a id="symbol-1016ad5c68be34cc"></a>
### `nazevSouboruExportu`

- Druh: `function`; řádky 657–667.
- Podpis: `String nazevSouboruExportu({required DateTime ted, required int cast, required int casti})`.
- Význam: Vytvoří lokálně časované jméno souboru a pro vícedílný export přidá čísla částí.

<a id="symbol-1e21c576e784a6a5"></a>
### `nazevSouboruExportu.d2`

- Druh: `function`; řádky 650.
- Podpis: `String d2(int n)`.
- Význam: Lokálně doplní číslo zleva nulou na dva znaky.

<a id="symbol-d2d9933597f47028"></a>
### `overTrvalouKopii`

- Druh: `function`; řádky 724–744.
- Podpis: `bool overTrvalouKopii({required Uint8List ulozeno, required Uint8List? zpetne})`.
- Význam: Zpětně načte obě kopie a porovná export ID, část a pořadí dvojic druh+klíč.

<a id="symbol-83e8e73359410618"></a>
### `noveIdExportu.@generate:1`

- Druh: `callback`; řádky 577.
- Podpis: `(_)`.
- Význam: Vytvoří jeden náhodný bajt jako dvoumístný hex.

## Čtení balíku

<a id="symbol-9f400f424039487c"></a>
### `BalikNeodeslanych`

- Druh: `class`; řádky 671–687.
- Podpis: `class BalikNeodeslanych`.
- Význam: Načtená část exportu s identitou, pořadím částí, záznamy a nepřenosnými počty.

<a id="symbol-c967833f4c55d88c"></a>
### `BalikNeodeslanych.new`

- Druh: `constructor`; řádky 672–679.
- Podpis: `const BalikNeodeslanych({required exportId, required cast, required casti, required zdroj, required zaznamy, required nepreneseno})`.
- Význam: Složí načtený balík.

<a id="symbol-6a90c27dda59e184"></a>
### `parsujBalik`

- Druh: `function`; řádky 690–720.
- Podpis: `BalikNeodeslanych parsujBalik(Uint8List bajty)`.
- Význam: Ověří limit, UTF-8/JSON, formát a verzi a načte záznamy; starší verzi nezakazuje.

## Kontrola před uvolněním

<a id="symbol-b308123b9ca9140d"></a>
### `stejnyPocet`

- Druh: `function`; řádky 748–754.
- Podpis: `bool stejnyPocet(PocetNeodeslanych a, PocetNeodeslanych b)`.
- Význam: Porovná blokující součet, fotky, sedm druhů a mapu fronty před uvolněním.

## Náhled a import

<a id="symbol-c7cffd84cb19a8f5"></a>
### `StavPolozkyImportu`

- Druh: `enum`; řádky 759–772.
- Podpis: `enum StavPolozkyImportu { nova, uzExistuje, moznaDuplicita, neplatna }`.
- Význam: Čtyři výsledky náhledu jedné importované položky.

<a id="symbol-3a6fa1f86e43f6d2"></a>
### `PolozkaImportu`

- Druh: `class`; řádky 775–783.
- Podpis: `class PolozkaImportu`.
- Význam: Spojuje záznam, stav náhledu a volitelný důvod odmítnutí.

<a id="symbol-6eb9c2facc7ceafb"></a>
### `PolozkaImportu.new`

- Druh: `constructor`; řádky 764.
- Podpis: `const PolozkaImportu(NeodeslanyZaznam zaznam, StavPolozkyImportu stav, {String? duvod})`.
- Význam: Vytvoří položku náhledu.

<a id="symbol-2361251b54cc2642"></a>
### `NahledImportu`

- Druh: `class`; řádky 787–822.
- Podpis: `class NahledImportu`.
- Význam: Neměnný náhled importu s klasifikací položek a informací o cizím zdroji.

<a id="symbol-3f4dd11d1255700c"></a>
### `NahledImportu.new`

- Druh: `constructor`; řádky 788–792.
- Podpis: `const NahledImportu({required polozky, required zdroj, required ciziZdroj})`.
- Význam: Složí náhled.

<a id="symbol-4599d6bf26d1287c"></a>
### `NahledImportu._se`

- Druh: `method`; řádky 800–801.
- Podpis: `Iterable<PolozkaImportu> _se(StavPolozkyImportu s)`.
- Význam: Vyfiltruje položky jediného stavu.

<a id="symbol-0e91d7183b0a8cf0"></a>
### `NahledImportu.nove`

- Druh: `getter`; řádky 791.
- Podpis: `int get nove`.
- Význam: Počet nových položek.

<a id="symbol-af4b17d11a052d1c"></a>
### `NahledImportu.existujici`

- Druh: `getter`; řádky 792.
- Podpis: `int get existujici`.
- Význam: Počet položek se shodným klíčem.

<a id="symbol-289a5d6034dfefde"></a>
### `NahledImportu.duplicity`

- Druh: `getter`; řádky 793.
- Podpis: `int get duplicity`.
- Význam: Počet možných obsahových duplicit.

<a id="symbol-45ae5960ffbb2a30"></a>
### `NahledImportu.neplatne`

- Druh: `getter`; řádky 794.
- Podpis: `int get neplatne`.
- Význam: Počet neplatných položek.

<a id="symbol-6c379d2e6bda679e"></a>
### `NahledImportu.podleDruhu`

- Druh: `getter`; řádky 809–813.
- Podpis: `PocetNeodeslanych get podleDruhu`.
- Význam: Sečte platné položky podle druhu.

<a id="symbol-f3af7b8cf32de2bb"></a>
### `NahledImportu.od`

- Druh: `getter`; řádky 815–817.
- Podpis: `DateTime? get od`.
- Význam: Nejstarší čas položky, nebo null pro prázdný náhled.

<a id="symbol-f0a2663ddb67a645"></a>
### `NahledImportu.doCasu`

- Druh: `getter`; řádky 819–821.
- Podpis: `DateTime? get doCasu`.
- Význam: Nejnovější čas položky, nebo null pro prázdný náhled.

<a id="symbol-cb4a39098b57aed3"></a>
### `VysledekImportu`

- Druh: `class`; řádky 826–843.
- Podpis: `class VysledekImportu`.
- Význam: Souhrn vložených, přeskočených a neplatných položek a vyřízených klíčů.

<a id="symbol-e0e89c9b993cd4f9"></a>
### `VysledekImportu.new`

- Druh: `constructor`; řádky 827–832.
- Podpis: `const VysledekImportu({required vlozeno, required preskoceno, required neplatne, required vyrizeneKlice})`.
- Význam: Složí výsledek importu.

<a id="symbol-5d75cb844d889d12"></a>
### `pripravNahledImportu`

- Druh: `function`; řádky 1029–1062.
- Podpis: `Future<NahledImportu> pripravNahledImportu(AppDatabase db, {required zaznamy, required zdroj, required String? aktualniServer, required int? aktualniUcet, DateTime? ted})`.
- Význam: Postupně označí neplatnost, duplicitu klíče a možnou obsahovou duplicitu a určí cizí zdroj.

<a id="symbol-f28521676b26ea11"></a>
### `provedImport`

- Druh: `function`; řádky 1072–1126.
- Podpis: `Future<VysledekImportu> provedImport(AppDatabase db, {required nahled, required int userId, required String? aktualniServer, bool vynechatDuplicity = true, DateTime? ted})`.
- Význam: V jedné transakci vloží zvolené položky jako pending a znovu kontroluje klíč proti souběhu.

<a id="symbol-edd29ba6d3dc6382"></a>
### `_vloz`

- Druh: `function`; řádky 1128–1279.
- Podpis: `Future<void> _vloz(AppDatabase db, NeodeslanyZaznam z, {required int userId, required bool stejnyServer, required DateTime ted})`.
- Význam: Vloží jeden ze sedmi druhů, zachová vazby jen na shodném serveru a pro jídlo vytvoří sync operaci.

<a id="symbol-17e7a7fc9b94a1da"></a>
### `NahledImportu._se.@where:1`

- Druh: `callback`; řádky 789.
- Podpis: `(p)`.
- Význam: Vybere položky požadovaného stavu.

<a id="symbol-c7437eef6c8b2962"></a>
### `NahledImportu.podleDruhu.@where:1`

- Druh: `callback`; řádky 799.
- Podpis: `(p)`.
- Význam: Vynechá neplatné položky ze souhrnu.

<a id="symbol-8cd06af7e380a349"></a>
### `NahledImportu.podleDruhu.@map:1`

- Druh: `callback`; řádky 800.
- Podpis: `(p)`.
- Význam: Převede položku náhledu na záznam.

<a id="symbol-53790b68bb80a313"></a>
### `NahledImportu.od.@map:1`

- Druh: `callback`; řádky 805.
- Podpis: `(p)`.
- Význam: Převede položku na čas záznamu.

<a id="symbol-70612eff585c20ee"></a>
### `NahledImportu.od.@reduce:1`

- Druh: `callback`; řádky 805.
- Podpis: `(a, b)`.
- Význam: Vybere starší ze dvou časů.

<a id="symbol-3cd2b39b68a28e1f"></a>
### `NahledImportu.doCasu.@map:1`

- Druh: `callback`; řádky 809.
- Podpis: `(p)`.
- Význam: Převede položku na čas záznamu.

<a id="symbol-0ddf7d2776cdab25"></a>
### `NahledImportu.doCasu.@reduce:1`

- Druh: `callback`; řádky 809.
- Podpis: `(a, b)`.
- Význam: Vybere novější ze dvou časů.

<a id="symbol-f734ed902ff094fd"></a>
### `provedImport.@transaction:1`

- Druh: `callback`; řádky 1087–1117.
- Podpis: `()`.
- Význam: Transakční smyčka importu včetně opakované kontroly identity.

<a id="symbol-c73a89f30ca08271"></a>
### `_vloz.@where:1`

- Druh: `callback`; řádky 1175.
- Podpis: `(t)`.
- Význam: Hledá lokální katalogové jídlo podle server ID.

## Validace

<a id="symbol-1d1422d7920e3377"></a>
### `_duvodNeplatnosti`

- Druh: `function`; řádky 851–901.
- Podpis: `String? _duvodNeplatnosti(NeodeslanyZaznam z, DateTime ted)`.
- Význam: Kontroluje budoucnost, povinný tvar a obranné rozsahy všech sedmi druhů.

<a id="symbol-5b998ae8d0380744"></a>
### `_duvodNeplatnosti.mimo`

- Druh: `function`; řádky 856–857.
- Podpis: `bool mimo(double? v, double min, double max)`.
- Význam: Lokální kontrola null, nekonečna a uzavřeného rozsahu.

## Idempotence a duplicity

<a id="symbol-ede64851c95058c7"></a>
### `_stejne`

- Druh: `function`; řádky 903–904.
- Podpis: `bool _stejne(double? a, double? b, {double eps = 0.001})`.
- Význam: Porovná dvě čísla s přísnou tolerancí menší než eps.

<a id="symbol-2676203a1ab51b43"></a>
### `_existuje`

- Druh: `function`; řádky 907–959.
- Podpis: `Future<bool> _existuje(AppDatabase db, NeodeslanyZaznam z)`.
- Význam: Hledá přesnou identitu v odpovídající tabulce; u hypo porovnává čas a vybraná pole.

<a id="symbol-f7c2f46ec20f2582"></a>
### `_moznaDuplicita`

- Druh: `function`; řádky 963–1026.
- Podpis: `Future<bool> _moznaDuplicita(AppDatabase db, NeodeslanyZaznam z)`.
- Význam: Hledá záznam stejného druhu v okně ±5 minut se stejnou hodnotou nebo množstvím.

<a id="symbol-b87b3ff850ea7b47"></a>
### `_existuje.@where:1`

- Druh: `callback`; řádky 900.
- Podpis: `(t)`.
- Význam: Hledá glykemii podle local UUID.

<a id="symbol-45bca5b83a21e20a"></a>
### `_existuje.@where:2`

- Druh: `callback`; řádky 919–921.
- Podpis: `(t)`.
- Význam: Hledá dávku podle idempotency key nebo local UUID.

<a id="symbol-7bf4bcaf43bc92d6"></a>
### `_existuje.@where:3`

- Druh: `callback`; řádky 914.
- Podpis: `(t)`.
- Význam: Hledá jídlo podle local UUID.

<a id="symbol-b615bd2de9341a8a"></a>
### `_existuje.@where:4`

- Druh: `callback`; řádky 922.
- Podpis: `(t)`.
- Význam: Hledá hypo podle přesného času.

<a id="symbol-c4ae2cccb799383e"></a>
### `_existuje.@any:1`

- Druh: `callback`; řádky 937–941.
- Podpis: `(r)`.
- Význam: Porovná pole hypo řádku.

<a id="symbol-fe7b5e2abbb99cf3"></a>
### `_existuje.@where:5`

- Druh: `callback`; řádky 932.
- Podpis: `(t)`.
- Význam: Hledá tlak podle idempotency key.

<a id="symbol-74cf1eb80b6df4f8"></a>
### `_existuje.@where:6`

- Druh: `callback`; řádky 937.
- Podpis: `(t)`.
- Význam: Hledá HbA1c podle idempotency key.

<a id="symbol-4258c276f641fb0e"></a>
### `_existuje.@where:7`

- Druh: `callback`; řádky 942.
- Podpis: `(t)`.
- Význam: Hledá hmotnost podle idempotency key.

<a id="symbol-3382968d2b2bd330"></a>
### `_moznaDuplicita.@where:1`

- Druh: `callback`; řádky 971–973.
- Podpis: `(t)`.
- Význam: Vymezí nesmazané glykémie v časovém okně.

<a id="symbol-82957f05ec761c35"></a>
### `_moznaDuplicita.@any:1`

- Druh: `callback`; řádky 964.
- Podpis: `(x)`.
- Význam: Porovná glykemii s tolerancí 0,05.

<a id="symbol-b1e71c6419bae878"></a>
### `_moznaDuplicita.@where:2`

- Druh: `callback`; řádky 980–982.
- Podpis: `(t)`.
- Význam: Vymezí nesmazané dávky v časovém okně.

<a id="symbol-4bdd8befd778f047"></a>
### `_moznaDuplicita.@any:2`

- Druh: `callback`; řádky 973.
- Podpis: `(x)`.
- Význam: Porovná množství dávky.

<a id="symbol-a5f506b329fe9310"></a>
### `_moznaDuplicita.@where:3`

- Druh: `callback`; řádky 989–991.
- Podpis: `(t)`.
- Význam: Vymezí nesmazaná jídla v časovém okně.

<a id="symbol-d6dbee3bfb336bd7"></a>
### `_moznaDuplicita.@any:3`

- Druh: `callback`; řádky 995–998.
- Podpis: `(x)`.
- Význam: Porovná porci i jednotku jídla.

<a id="symbol-cc8de9ca670059f6"></a>
### `_moznaDuplicita.@where:4`

- Druh: `callback`; řádky 989.
- Podpis: `(t)`.
- Význam: Vymezí hypo v časovém okně.

<a id="symbol-ea13e06c3df64d2e"></a>
### `_moznaDuplicita.@any:4`

- Druh: `callback`; řádky 992.
- Podpis: `(x)`.
- Význam: Porovná sacharidy nebo množství hypo.

<a id="symbol-074d4b798ca51362"></a>
### `_moznaDuplicita.@where:5`

- Druh: `callback`; řádky 995.
- Podpis: `(t)`.
- Význam: Vymezí tlaky v časovém okně.

<a id="symbol-4f7ab62951883421"></a>
### `_moznaDuplicita.@any:5`

- Druh: `callback`; řádky 1010–1013.
- Podpis: `(x)`.
- Význam: Porovná systolický a diastolický tlak.

<a id="symbol-7f22a918c9365942"></a>
### `_moznaDuplicita.@where:6`

- Druh: `callback`; řádky 1004.
- Podpis: `(t)`.
- Význam: Vymezí HbA1c v časovém okně.

<a id="symbol-6e584db348cb5470"></a>
### `_moznaDuplicita.@any:6`

- Druh: `callback`; řádky 1006.
- Podpis: `(x)`.
- Význam: Porovná hodnotu HbA1c.

<a id="symbol-2da689247e99181c"></a>
### `_moznaDuplicita.@where:7`

- Druh: `callback`; řádky 1009.
- Podpis: `(t)`.
- Význam: Vymezí hmotnosti v časovém okně.

<a id="symbol-cbe74aee2226e995"></a>
### `_moznaDuplicita.@any:7`

- Druh: `callback`; řádky 1011.
- Podpis: `(x)`.
- Význam: Porovná hodnotu hmotnosti.

## Karanténa

<a id="symbol-8b5f0481df9daa10"></a>
### `RadekKaranteny`

- Druh: `class`; řádky 1285–1305.
- Podpis: `class RadekKaranteny`.
- Význam: Jeden databázový řádek karantény se záznamem, zdrojem, cílem a stavem.

<a id="symbol-904297dab5b4ee21"></a>
### `RadekKaranteny.new`

- Druh: `constructor`; řádky 1286–1294.
- Podpis: `const RadekKaranteny({required id, required zaznam, required zdroj, required zdrojOtisk, required cilServer, required cilUcet, required stav})`.
- Význam: Složí řádek karantény.

<a id="symbol-ea8db82fa2b81c19"></a>
### `KarantenaSouhrn`

- Druh: `class`; řádky 1309–1347.
- Podpis: `class KarantenaSouhrn`.
- Význam: Neměnný souhrn řádků pro nabídku, export a přenos.

<a id="symbol-0dc039ef82ef1345"></a>
### `KarantenaSouhrn.new`

- Druh: `constructor`; řádky 1298.
- Podpis: `const KarantenaSouhrn(List<RadekKaranteny> radky)`.
- Význam: Vytvoří souhrn.

<a id="symbol-537d86162acc5b93"></a>
### `KarantenaSouhrn.jePrazdna`

- Druh: `getter`; řádky 1304.
- Podpis: `bool get jePrazdna`.
- Význam: Označí prázdný souhrn.

<a id="symbol-83189a13f56f3031"></a>
### `KarantenaSouhrn.pocet`

- Druh: `getter`; řádky 1305.
- Podpis: `int get pocet`.
- Význam: Počet řádků.

<a id="symbol-de9a2880b27f72f9"></a>
### `KarantenaSouhrn.podleDruhu`

- Druh: `getter`; řádky 1320–1321.
- Podpis: `PocetNeodeslanych get podleDruhu`.
- Význam: Sečte řádky podle druhu.

<a id="symbol-801364e93daf6c37"></a>
### `KarantenaSouhrn.davky`

- Druh: `getter`; řádky 1312.
- Podpis: `int get davky`.
- Význam: Počet dávek v karanténě; nejde o IOB.

<a id="symbol-6b788ee04c78f240"></a>
### `KarantenaSouhrn.od`

- Druh: `getter`; řádky 1326–1328.
- Podpis: `DateTime? get od`.
- Význam: Nejstarší čas, nebo null.

<a id="symbol-3e5ee0d6462b6681"></a>
### `KarantenaSouhrn.doCasu`

- Druh: `getter`; řádky 1330–1332.
- Podpis: `DateTime? get doCasu`.
- Význam: Nejnovější čas, nebo null.

<a id="symbol-b3da976d90520d20"></a>
### `KarantenaSouhrn.zdroj`

- Druh: `getter`; řádky 1322.
- Podpis: `ZdrojNeodeslanych? get zdroj`.
- Význam: Zdroj prvního řádku, nebo null.

<a id="symbol-92f4fb6558d37f7e"></a>
### `KarantenaSouhrn.prenositelneUctem`

- Druh: `method`; řádky 1338–1343.
- Podpis: `List<RadekKaranteny> prenositelneUctem(String? klicAktualnihoUctu)`.
- Význam: Vrátí čekající řádky přiřazené přesně aktuálnímu cílovému účtu.

<a id="symbol-0d0056962d52f280"></a>
### `KarantenaSouhrn.lzePrenest`

- Druh: `method`; řádky 1345–1346.
- Podpis: `bool lzePrenest(String? klicAktualnihoUctu)`.
- Význam: Určí, zda pro účet existuje alespoň jeden přenositelný řádek.

<a id="symbol-38f2e7b258c4d3f7"></a>
### `nactiKarantenu`

- Druh: `function`; řádky 1351–1382.
- Podpis: `Future<KarantenaSouhrn> nactiKarantenu(AppDatabase db)`.
- Význam: Načte řádky; vadný JSON zachová jako položku s prázdnými daty pro pozdější odmítnutí.

<a id="symbol-bb573b7cd06bef72"></a>
### `presunDoKaranteny`

- Druh: `function`; řádky 1389–1427.
- Podpis: `Future<int> presunDoKaranteny(AppDatabase db, {required sber, required zdroj, required String cilServer, SharedPreferences? prefs, DateTime? ted})`.
- Význam: V jedné transakci vloží přenositelné řádky, po jejím commitu zpětně ověří přítomnost každé dvojice druh+klíč a pak samostatně volá uvolnění; nejde o jednu atomickou transakci ani kontrolu celého payloadu.

<a id="symbol-5f367919e79eb87d"></a>
### `prenesZKaranteny`

- Druh: `function`; řádky 1432–1456.
- Podpis: `Future<VysledekImportu> prenesZKaranteny(AppDatabase db, {required radky, required nahled, required int userId, required String aktualniServer, bool vynechatDuplicity = true})`.
- Význam: Použije běžný import a následně smaže vyřízené řádky podle klíče.

<a id="symbol-f2f5736638a77870"></a>
### `skupinyKaranteny`

- Druh: `function`; řádky 1459–1469.
- Podpis: `List<({ZdrojNeodeslanych zdroj, List<NeodeslanyZaznam> zaznamy})> skupinyKaranteny(KarantenaSouhrn k)`.
- Význam: Seskládá exportní skupiny podle otisku zdroje.

<a id="symbol-b711b91318885d30"></a>
### `KarantenaSouhrn.podleDruhu.@map:1`

- Druh: `callback`; řádky 1309.
- Podpis: `(r)`.
- Význam: Převede řádek karantény na přenosný záznam.

<a id="symbol-bfa5596ee8c2f87c"></a>
### `KarantenaSouhrn.davky.@where:1`

- Druh: `callback`; řádky 1312.
- Podpis: `(r)`.
- Význam: Vybere dávky z karantény.

<a id="symbol-7cf96661d6ff2d64"></a>
### `KarantenaSouhrn.od.@map:1`

- Druh: `callback`; řádky 1316.
- Podpis: `(r)`.
- Význam: Převede řádek na čas.

<a id="symbol-3909dbb585a353fb"></a>
### `KarantenaSouhrn.od.@reduce:1`

- Druh: `callback`; řádky 1316.
- Podpis: `(a, b)`.
- Význam: Vybere starší čas.

<a id="symbol-ade59d09b980c4b8"></a>
### `KarantenaSouhrn.doCasu.@map:1`

- Druh: `callback`; řádky 1320.
- Podpis: `(r)`.
- Význam: Převede řádek na čas.

<a id="symbol-25475176aed71380"></a>
### `KarantenaSouhrn.doCasu.@reduce:1`

- Druh: `callback`; řádky 1320.
- Podpis: `(a, b)`.
- Význam: Vybere novější čas.

<a id="symbol-a34c863ec953bf16"></a>
### `KarantenaSouhrn.prenositelneUctem.@where:1`

- Druh: `callback`; řádky 1329.
- Podpis: `(r)`.
- Význam: Vybere čekající řádky cílového účtu.

<a id="symbol-529e2dc6766f3552"></a>
### `presunDoKaranteny.@transaction:1`

- Druh: `callback`; řádky 1398–1412.
- Podpis: `()`.
- Význam: Uvnitř jedné karanténní transakce postupně volá vložení pro všechny přenositelné řádky; propagovaná výjimka transakci vrátí zpět.

<a id="symbol-0db226390219638d"></a>
### `presunDoKaranteny.@where:1`

- Druh: `callback`; řádky 1403.
- Podpis: `(r)`.
- Význam: Vybere uložené řádky stejného zdrojového otisku.

<a id="symbol-28a222f29781b18d"></a>
### `presunDoKaranteny.@map:1`

- Druh: `callback`; řádky 1404.
- Podpis: `(r)`.
- Význam: Převede uložený řádek na ověřovací dvojici druh|klíč.

<a id="symbol-fdc81012630295e4"></a>
### `skupinyKaranteny.@putIfAbsent:1`

- Druh: `callback`; řádky 1451.
- Podpis: `()`.
- Význam: Založí prázdnou skupinu pro nový zdrojový otisk.

## Hranice reference

Importní meze jsou obrana proti poškozenému nebo podvrženému souboru, nikoli léčebná doporučení. Modul nepřepočítává dávku, IOB ani výživu. Nevykonaná pole strukturálního registru `calls`, `returns`, `raises` a `branches` nejsou v návrhu vyplněna prázdnými poli; jejich úplnost nebyla generována analyzátorem.

