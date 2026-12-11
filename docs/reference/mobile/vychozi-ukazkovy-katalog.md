# Statický ukázkový katalog SeedData

[Technický tok](../../technika/vychozi-ukazkovy-katalog.md) · [Konzument v repository](katalog-jidel-repository.md) · [Reference](../README.md)

`mobile/lib/data/local/seed_data.dart` uchovává ukázkové položky pro katalog. Dvě konstantní kolekce samy nic nevkládají do databáze. Dřívější startovací volání `seedIfEmpty` je v `injection.dart` zakomentované. Z existence této třídy proto neplyne, že nová instalace dostane ukázková jídla.

Rozbor pokrývá obě vlastní jednotky a dvě seskupená statická pole. Konkrétní názvy a ostatní fixture hodnoty se zde neopisují. Následující příklady jsou ruční zdrojová očekávání (`NOT_EXECUTED`); seed, databáze ani aplikace nebyly spuštěny.

## Data a vazba na konzumenta

```dart
static const List<Map<String, Object>> categories
static const List<Map<String, Object>> meals
```

| Pole | Položky ve zdroji | Klíče a očekávání existujícího konzumenta |
|---|---:|---|
| `categories` | 6 | `name`, `nameNormalized`, `color`, `icon`: `String`; `sortOrder`: `int`. |
| `meals` | 10 | `name`: `String`; `category`: konzument čte jako `String?`; `defaultPortionUnit`: `String`; `defaultPortionValue`: `double`. |

Počty vyjadřují strukturu konstant ve zdroji. Nejsou zjištěným stavem lokálního katalogu. Kolekce nejsou zdrojem účtu, živin, klinické platnosti ani aktuálního měření. Typ `Map<String, Object>` používá obecné hodnoty; uvedené konkrétní typy jsou očekávání při převodu v repository, nikoli samostatná typová validace zde. Konstantní kolekce se nemění jako uživatelský katalog.

Existující `MealRepositoryImpl.seedIfEmpty` čte nejprve kategorie a následně jídla. Jeho kontrola prázdnosti, transakce, čas zápisu, nullable vazba a chyby castů jsou popsány v [samostatném kontraktu](katalog-jidel-repository.md#symbol-d2542499c4a563a4). Jeho význam se tímto doplněním neobnovuje. Žádný aktivní startovací caller nebyl v doloženém produkčním `lib` nalezen. Výskyty v testech nejsou důkazem spuštění při instalaci.

## SeedData

<a id="symbol-8376f64ca6d8f592"></a>

Zdroj: `mobile/lib/data/local/seed_data.dart:1` až `111`.

```dart
class SeedData {
```

**Účel:** Uchovává dvě statické konstantní sady ukázkových kategorií a jídel pro samostatného konzumenta katalogu.

**Vstupy a typy:** Žádné konstrukční nebo uživatelské vstupy. Dvě pole `static const List<Map<String, Object>>`: `categories` a `meals`. Hodnoty jsou součástí zdroje, nikoli čtením účtu, serveru nebo databáze.

**Výstup:** Přímý přístup ke dvěma konstantním kolekcím. Současný zdroj deklaruje šest map kategorií a deset map jídel; jde o počet položek ve zdroji, ne počet aktuálně uložených řádků.

**Postup a větve:** Neprovádí výběr podle uživatele, lokalizace ani času. Pole jsou seskupená pod třídou; `categories` poskytuje pět klíčů očekávaných konzumentem a `meals` čtyři. Obecný `Object` v deklaraci mapy není typově zvláštní DTO ani validátor obsahu.

**Chyby a meze:** Třída nemá vlastní validátor, catch, náhradní síťová data nebo obnovovací větev. Chyby klíčů a castů při převodu map do databázových companion objektů patří existujícímu `seedIfEmpty`, nikoli metodě zde. Ukázková sada není výživové či léčebné doporučení.

**Volající a návaznosti:** `MealRepositoryImpl.seedIfEmpty` čte `categories` na řádku 66 a `meals` na řádku 82. Jeho existující význam se přebírá bez nové kontroly DAO. Startup volání `seedIfEmpty` v `injection.dart:118–120` je zakomentované; registrace repository sama seed nevolá.

**Vedlejší účinky:** Samotná deklarace a čtení konstantních polí nezapisují do databáze, neodesílají síťový požadavek ani negenerují identifikátor či čas. Případný explicitní konzument má vlastní vedlejší účinky.

**Čas a souběh:** Žádné hodiny, await, stream, časová platnost, lock, retry nebo účetní generace. Konstanty nejsou cache živých uživatelských dat. Čas zápisu by případně určil samostatný konzument.

**Příklad a kontrola — SEED2-01 (`NOT_EXECUTED`):** Hypotetický konzument přečte `SeedData.categories` a `SeedData.meals`, ale nevolá repository. Očekávaným výsledkem jsou dvě datové kolekce; nevzniká tím databázový zápis, nové ID nebo čas. Počty 6 a 10 stále popisují zdroj, nikoli uložené řádky.

## SeedData._

<a id="symbol-3f91d01145f4c726"></a>

Zdroj: `mobile/lib/data/local/seed_data.dart:2` až `2`.

```dart
SeedData._();
```

**Účel:** Deklaruje soukromý pojmenovaný konstruktor, aby statický kontejner neměl běžný veřejný konstrukční vstup.

**Vstupy a typy:** Bez parametrů, bez defaultů, callbacku a inicializačního seznamu. Podpis `SeedData._();` neobsahuje `const` ani `factory`.

**Výstup:** Při dostupném volání uvnitř definující Dart knihovny vytváří instanci `SeedData`. Není veřejným API pro jinou knihovnu; přístup ke statickým polím instanci nepotřebuje.

**Postup a větve:** Prázdný generativní konstruktor zakončený středníkem. Nejsou zde pole instance ani tělo pro načtení či vložení katalogu.

**Chyby a meze:** Nemá vlastní validaci, explicitní throw nebo obsluhu chyby. Toto zdrojové vymezení není obecná záruka, že konstrukce či okolní runtime nikdy nemohou selhat.

**Volající a návaznosti:** Ve vymezeném produkčním lib nebylo nalezeno skutečné volání konstruktoru. Zápis `SeedData._()` na řádku 2 je jeho deklarace, ne nalezený runtime caller.

**Vedlejší účinky:** Samotná deklarace nic nespouští. Případná konstrukce pouze vytvoří objekt bez vlastní inicializační logiky; nevolá repository, DAO ani službu.

**Čas a souběh:** Synchronní, bez čekání, timeru, zámku, rušení, retry nebo měněného sdíleného stavu. Neprovádí jednorázové spuštění seedu.

**Příklad a kontrola — SEED2-02 (`NOT_EXECUTED`):** Kód v jiné Dart knihovně chce vytvořit objekt přes `SeedData._()`. Tento soukromý konstruktor není veřejný konstrukční vstup. Přístup ke statickým polím instanci nevyžaduje; prázdný konstruktor neprovádí seedování.

