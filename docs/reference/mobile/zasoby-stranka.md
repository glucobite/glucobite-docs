# Stránka zásob: individuální reference

Celý aktuální 925řádkový soubor má 81 původních definic,každou nově s meaning8. Všech 36 callbacků má vlastní stálou roli. Přesné signatury,řádky,UTF-16 offsety a sourceSHA jsou samostatně v evidenci. Žádná aplikace,Flutter,DB,prefs,HTTP,NFC nebo notifikace se nevykonala.

[Technická souvislost](../../technika/zasoby-stranka.md)

## Zachované konkrétní závislosti

| ID | Definice | Původní karta |
|---|---|---|
| SYMBOL-5293c14ac068d6a6 | `UserSettingsService.getPenConfigs` | [Zachovaný význam](mistni-nastaveni.md#symbol-5293c14ac068d6a6) |
| SYMBOL-6977d4e5e2629251 | `UserSettingsService.isDexcomConnected` | [Zachovaný význam](mistni-nastaveni.md#symbol-6977d4e5e2629251) |
| SYMBOL-709df2a90a03e574 | `_normalize_idempotency_key` | [Zachovaný význam](../backend/zasoby.md#symbol-709df2a90a03e574) |
| SYMBOL-9ba7b8bdc9e387e9 | `_apply_supply_operation` | [Zachovaný význam](../backend/zasoby.md#symbol-9ba7b8bdc9e387e9) |
| SYMBOL-90969d5b08c69fa2 | `SupplyCreate` | [Zachovaný význam](../backend/zasoby.md#symbol-90969d5b08c69fa2) |
| SYMBOL-5b8e23ba743693fc | `SupplyUpdate` | [Zachovaný význam](../backend/zasoby.md#symbol-5b8e23ba743693fc) |
| SYMBOL-8b5f5cbe34a3df07 | `SupplyRestock` | [Zachovaný význam](../backend/zasoby.md#symbol-8b5f5cbe34a3df07) |
| SYMBOL-58638b7c76d6de95 | `_to_response` | [Zachovaný význam](../backend/zasoby.md#symbol-58638b7c76d6de95) |
| SYMBOL-d4da30eeeccf9cf2 | `_get_owned` | [Zachovaný význam](../backend/zasoby.md#symbol-d4da30eeeccf9cf2) |
| SYMBOL-5b3106d0dbf1502b | `list_supplies` | [Zachovaný význam](../backend/zasoby.md#symbol-5b3106d0dbf1502b) |
| SYMBOL-1f7cb1bbf21c2b75 | `create_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-1f7cb1bbf21c2b75) |
| SYMBOL-a1f1f47edd95f044 | `update_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-a1f1f47edd95f044) |
| SYMBOL-7b251535dd100c2b | `delete_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-7b251535dd100c2b) |
| SYMBOL-4162c29416621595 | `consume_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-4162c29416621595) |
| SYMBOL-03b66532f4435664 | `restock_supply` | [Zachovaný význam](../backend/zasoby.md#symbol-03b66532f4435664) |

<a id="symbol-eaecf8a60dce309f"></a>

## _sensorDaysFor

`SYMBOL-eaecf8a60dce309f` · function · zdrojové řádky 61–66

```dart
int _sensorDaysFor(String label)
```

**Účel:** Vybere vlastní předvyplněnou životnost podle přesného labelu.

**Vstupy:** String label.

**Výstup:** int Libre 2 Plus→15, Dexcom One+→10, jinak 14.

**Postup:** Projde dvě pevné records a porovná label; neznámý text dostane 14.

**Vedlejší účinky:** Bez I/O; UI default, nikoli dotaz na senzor.

**Chyby a meze:** Čísla jsou vlastní hardcoded předvolby; nezaručují model/skutečnou životnost zařízení.

**Volající a návaznosti:** _applyKindDefaults, _loadContext a sensor onChanged.

**Čas a souběh:** Žádný čas od aktivace senzoru se zde nepočítá.

<a id="symbol-afc801a20dd1f24d"></a>

## SuppliesPage

`SYMBOL-afc801a20dd1f24d` · class · zdrojové řádky 68–73

```dart
class SuppliesPage
```

**Účel:** Serverový seznam zásob s přidáním, úpravou, odečtem, doplněním a delete.

**Vstupy:** Optional key; bez route argumentu.

**Výstup:** _SuppliesPageState s loading a raw map seznamem.

**Postup:** StatefulWidget předává konstrukci vlastního stavu do createState; samotná třída neobsahuje seznam ani akční obsluhu.

**Vedlejší účinky:** Samotný widget nezačne HTTP; State vytvoří DI repository a initState zavolá load.

**Chyby a meze:** Vstup přes /supplies nemá route payload; načtení může selhat až v DI konstrukci State nebo při jeho _load.

**Volající a návaznosti:** AppRouter /supplies; menu, dashboard a zásobová statistická karta.

**Čas a souběh:** Nemá vlastní account generation nebo proud změn; data se načtou při vstupu/pull refresh/akci.

<a id="symbol-acda74cb36d77b97"></a>

## SuppliesPage.new

`SYMBOL-acda74cb36d77b97` · constructor · zdrojové řádky 69–69

```dart
const SuppliesPage({super.key})
```

**Účel:** Vytvoří vstupní widget seznamu zásob bez parametrů výběru.

**Vstupy:** Volitelný super.key pro identitu widgetu.

**Výstup:** Const SuppliesPage.

**Postup:** Předá key do StatefulWidget; nemá vlastní inicializační tělo ani datová pole.

**Vedlejší účinky:** Pouhá konstrukce widgetu; repository se získá až při createState.

**Chyby a meze:** Konstruktor neověřuje dostupnost DI repository, které používá následný State.

**Volající a návaznosti:** AppRouter builder pro /supplies vrací const SuppliesPage().

**Čas a souběh:** Konstrukce je synchronní; první GET spustí až initState nového stavu.

<a id="symbol-eacf529610b5c274"></a>

## SuppliesPage.createState

`SYMBOL-eacf529610b5c274` · method · zdrojové řádky 71–72

```dart
@override
  State<SuppliesPage> createState()
```

**Účel:** Vytvoří vlastní stav seznamu zásob.

**Vstupy:** Widget instance.

**Výstup:** Nový _SuppliesPageState.

**Postup:** Při konstrukci State se field _repo získá z GetIt, loading má default true.

**Vedlejší účinky:** Synchronní DI lookup; HTTP začne až initState.

**Chyby a meze:** Neregistrovaný repository může selhat už při vytvoření State; není zde catch.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Každá nová State instance začne novým load; zachovaný navigační state se neobnovuje vlastním observerem.

<a id="symbol-5482f2cc0de4bb71"></a>

## _SuppliesPageState

`SYMBOL-5482f2cc0de4bb71` · class · zdrojové řádky 75–270

```dart
class _SuppliesPageState
```

**Účel:** Drží poslední GET výsledek a orchestrace mutation→nový GET→mirror.

**Vstupy:** DI SuppliesRepository načtené při konstrukci State; loading=true, error=null, supplies=[].

**Výstup:** Scaffold a asynchronní akce nad serverovým seznamem.

**Postup:** Výchozí loading/error/seznam drží jeden State; build volí větev a metody řídí repo mutation, nové GET čtení a monitorové zrcadlo.

**Vedlejší účinky:** GET/POST/PATCH/DELETE a prefs mirror jsou až v konkrétních metodách.

**Chyby a meze:** Při úvodním setState není mounted guard; překryv GET a akcí není řazen a stránka nemá vlastní přechod při změně účtu.

**Volající a návaznosti:** SuppliesPage.createState.

**Čas a souběh:** Bez busy serializace a request ID; pozdní odpověď může přepsat novější a změna účtu není vlastní guard.

<a id="symbol-aa59cdd2491adbd6"></a>

## _SuppliesPageState.initState

`SYMBOL-aa59cdd2491adbd6` · method · zdrojové řádky 82–86

```dart
@override
  void initState()
```

**Účel:** Zahájí první načtení zásob.

**Vstupy:** Bez argumentů; již připojený State.

**Výstup:** void.

**Postup:** super.initState a _load bez await.

**Vedlejší účinky:** Spustí GET a následný mirror.

**Chyby a meze:** Neawaitovaná Future není blokující init smlouva; _load má vlastní try až po úvodním setState.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Do dokončení zobrazuje spinner; žádný timer/polling v této page.

<a id="symbol-cc1e3c4081bf3361"></a>

## _SuppliesPageState._load

`SYMBOL-cc1e3c4081bf3361` · method · zdrojové řádky 88–109

```dart
Future<void> _load()
```

**Účel:** Načte serverový seznam a zrcadlí computed stav pro monitor.

**Vstupy:** Repository; mounted State.

**Výstup:** Future\<void>; supplies nebo lokalizované error/loading fields.

**Postup:** SetState loading=true/error=null před try; await repo.list; await saveMirror(list); mounted guard; commit list/loading false. Catch při mounted nastaví error a loading false.

**Vedlejší účinky:** GET; saveMirror prefs reload a zápis JSON i jazyka probíhá ještě před mounted kontrolou.

**Chyby a meze:** Neshodný response typ API vrátí[], což stránka může považovat za empty. Mirror chyba způsobí error i po úspěšném GET. Úvodní setState při zaniklém State není v try.

**Volající a návaznosti:** initState, RefreshIndicator a po úspěšné mutation.

**Čas a souběh:** Bez request/account generation; nepřeruší I/O po zániku a nebrání starší odpovědi přepsat novější. Mirror není skutečné doručení low-stock oznámení.

<a id="symbol-fd3a4edc8c35b0dc"></a>

## _SuppliesPageState._load.@setState:1

`SYMBOL-fd3a4edc8c35b0dc` · callback · zdrojové řádky 89–92

```dart
()
```

Stabilní role: `supplies.ui.load.begin`.

**Účel:** Zahájí vizuální načítání a odstraní minulou chybu.

**Vstupy:** State _loading a _error.

**Výstup:** void; loading=true, error=null.

**Postup:** Dvě přiřazení před try a před requestem.

**Vedlejší účinky:** Lokální UI změna.

**Chyby a meze:** Nemá vlastní mounted test; po zániku může selhat ještě před catch loaderu.

**Volající a návaznosti:** První krok _load.

**Čas a souběh:** Synchronní před prvním await; nevytváří request ID.

<a id="symbol-09351fd7655a1cfb"></a>

## _SuppliesPageState._load.@setState:2

`SYMBOL-09351fd7655a1cfb` · callback · zdrojové řádky 98–101

```dart
()
```

Stabilní role: `supplies.ui.load.commit-list`.

**Účel:** Převezme seznam až po GET a mirror zápisu.

**Vstupy:** Zachycené list z repository.

**Výstup:** void; supplies=list, loading=false.

**Postup:** Vnější mounted guard již prošel, pak dvě přiřazení.

**Vedlejší účinky:** Lokální snapshot, nikoli další serverový zápis.

**Chyby a meze:** Nevaliduje jednotlivé dynamic fields; karty je použijí později.

**Volající a návaznosti:** _load úspěšná větev.

**Čas a souběh:** Bez generačního srovnání; starší load může také commitnout.

<a id="symbol-84c29eca910a7d3d"></a>

## _SuppliesPageState._load.@setState:3

`SYMBOL-84c29eca910a7d3d` · callback · zdrojové řádky 104–107

```dart
()
```

Stabilní role: `supplies.ui.load.commit-error`.

**Účel:** Zobrazí obecnou chybu načtení nebo mirror kroku.

**Vstupy:** Context l10n a State.

**Výstup:** void; error=supplyLoadError, loading=false.

**Postup:** Lokalizovaný text se načte uvnitř callbacku.

**Vedlejší účinky:** UI změna; starý list nemaže.

**Chyby a meze:** L10n! zde může selhat uvnitř catch větve; zpráva nerozliší GET/mirror.

**Volající a návaznosti:** _load catch po mounted guardu.

**Čas a souběh:** Chyba nepředstavuje rollback již proběhlého zápisu nebo mirroru.

<a id="symbol-e5f563dcdef6b8b2"></a>

## _SuppliesPageState._consume

`SYMBOL-e5f563dcdef6b8b2` · method · zdrojové řádky 111–127

```dart
/// ⭐ PA-P5 / V4-9: klíč idempotence vzniká JEDNOU pro ťuknutí „−1";
  /// „Zkusit znovu" v chybové hlášce pošle TENTÝŽ klíč ⇒ ztracená odpověď
  /// (server už odečetl) neodečte podruhé. Nové ťuknutí = nový klíč.
  Future<void> _consume(int id, {String? klic})
```

**Účel:** Odečte jednu zásobu se stabilním klíčem pro konkrétní retry.

**Vstupy:** int id; optional klic, zachycené l10n.

**Výstup:** Future\<void>; po mutation načte nový seznam.

**Postup:** Před try l10n a klic??novyKlicZasob(consume); await repo.consume(id, key); await _load. Catch nabídne _snackZnovu closure se stejným id/key.

**Vedlejší účinky:** POST consume a GET/mirror; snackbar jen při chybě této vnější větve.

**Chyby a meze:** Není busy guard. _load běžné GET chyby zachytí uvnitř, proto se ne každá chyba obnovení mění na retry mutation. Mapový parse může selhat po serverové změně; stejný klíč omezuje opakování na současném serveru.

**Volající a návaznosti:** Card onConsume a vlastní retry closure.

**Čas a souběh:** Nový běžný klik nový UUID klíč; Retry zachová klíč. Nejde o potvrzení podání inzulínu, aktivace senzoru nebo scan zařízení.

<a id="symbol-8c08f30cbbd1a744"></a>

## _SuppliesPageState._consume.@_snackZnovu:1

`SYMBOL-8c08f30cbbd1a744` · callback · zdrojové řádky 124–124

```dart
()
```

Stabilní role: `supplies.ui.consume.retry-same-key`.

**Účel:** Opakuje tentýž odečet se zachovaným klíčem.

**Vstupy:** Zachycené id a idempotencyKey.

**Výstup:** Future\<void> z _consume.

**Postup:** Předá klic:idempotencyKey, nový klíč nevyrábí.

**Vedlejší účinky:** Nový HTTP pokus a následné načtení v callee.

**Chyby a meze:** Platnost stavu hlídá SnackBar action; closure nemá účetní generaci.

**Volající a návaznosti:** Retry nabídka po consume chybě.

**Čas a souběh:** Stejný klíč propojuje síťové pokusy jedné operace; běžný nový klik je jiná operace.

<a id="symbol-565d760dd3c252e2"></a>

## _SuppliesPageState._restock

`SYMBOL-565d760dd3c252e2` · method · zdrojové řádky 129–139

```dart
/// „Doplnil jsem zásoby" (+): zeptej se na množství (default 1) a navyš
  /// quantity server-side přes /restock.
  Future<void> _restock(int id)
```

**Účel:** Vyžádá množství a založí jednu restock operaci.

**Vstupy:** int id; route context.

**Výstup:** Future\<void>; cancel/nekladné množství bez requestu.

**Postup:** Await _RestockDialog; null nebo <=0 → return; mounted guard; _restockOdeslat(id, amount, new restock key).

**Vedlejší účinky:** Modal a podmíněný POST.

**Chyby a meze:** Nemá vlastní finite/max10000 guard; neparsovatelný text dialog vrací null bez chyby.

**Volající a návaznosti:** Card onRestock.

**Čas a souběh:** Klíč vzniká až po platném návratu dialogu; retry už nový dialog neotevírá.

<a id="ui-e4b25978b0c108e3"></a>
**Otevření dialogu `UI-e4b25978b0c108e3`** (`showDialog<double>`, `supplies_page.dart:132`, vlastník `_SuppliesPageState._restock`): Dialog „Doplnil jsem zásoby“ (`showDialog<double>`) s widgetem `_RestockDialog`, výchozí množství je 1. Kladná hodnota se odešle přes `_restockOdeslat` s novým klíčem idempotence; zrušení nebo hodnota ≤ 0 nic nemění.

<a id="symbol-1189a7b60026c7a7"></a>

## _SuppliesPageState._restock.@builder:1

`SYMBOL-1189a7b60026c7a7` · callback · zdrojové řádky 134–134

```dart
(_)
```

Stabilní role: `supplies.ui.restock.amount-dialog`.

**Účel:** Vytvoří dialog množství doplnění.

**Vstupy:** Builder context je ignorovaný.

**Výstup:** Const _RestockDialog.

**Postup:** Přímá konstrukce s vlastním textem default 1.

**Vedlejší účinky:** UI subtree, nikoli HTTP.

**Chyby a meze:** Vytvoření nic nepřičte do zásoby.

**Volající a návaznosti:** showDialog\<double> v _restock.

**Čas a souběh:** Parent awaituje výsledek, nikoli konstrukce tohoto widgetu.

<a id="symbol-1d992fbf1b864aba"></a>

## _SuppliesPageState._restockOdeslat

`SYMBOL-1d992fbf1b864aba` · method · zdrojové řádky 141–154

```dart
/// PA-P5 / V4-9: odeslání doplnění s klíčem; „Zkusit znovu" = stejný klíč
  /// i stejné množství (jiné množství se stejným klíčem by server odmítl 409).
  Future<void> _restockOdeslat(int id, double amount, String klic)
```

**Účel:** Odešle konkrétní doplnění s neměnným množstvím a klíčem.

**Vstupy:** int id, double amount, String klic.

**Výstup:** Future\<void>; mutation pak GET nebo retry snackbar.

**Postup:** l10n před try; await repo.restock(id, amount, key); await _load; catch closure opakuje stejné tři argumenty.

**Vedlejší účinky:** POST a obnovení/mirror.

**Chyby a meze:** Nepřidá místní validaci, rollback nebo obecný busy. Server 409 při stejném klíči s jinou operací/množstvím zůstává obecná loadError zpráva.

**Volající a návaznosti:** _restock a retry callback.

**Čas a souběh:** Closure podrží přesné amount/key i po změně jiných UI fields; server může vrátit idempotent replay, který page samostatně neukazuje.

<a id="symbol-c31f8e244559d00a"></a>

## _SuppliesPageState._restockOdeslat.@_snackZnovu:1

`SYMBOL-c31f8e244559d00a` · callback · zdrojové řádky 151–151

```dart
()
```

Stabilní role: `supplies.ui.restock.retry-same-amount-key`.

**Účel:** Opakuje stejné doplnění s původním množstvím i klíčem.

**Vstupy:** Zachycené id, amount, klic.

**Výstup:** Future\<void> z _restockOdeslat.

**Postup:** Přímé delegování všech tří hodnot beze změny.

**Vedlejší účinky:** HTTP pokus v callee.

**Chyby a meze:** Neotevírá znovu vstupní dialog a nevytvoří nový UUID.

**Volající a návaznosti:** Retry snackbar po restock chybě.

**Čas a souběh:** Zachování amount je nutné vůči serverovému conflict pravidlu stejného klíče.

<a id="symbol-3f952ed700df7896"></a>

## _SuppliesPageState._delete

`SYMBOL-3f952ed700df7896` · method · zdrojové řádky 156–165

```dart
Future<void> _delete(int id)
```

**Účel:** Smaže serverovou zásobu a vyčistí její notifikační flag.

**Vstupy:** int id; l10n předawait.

**Výstup:** Future\<void>.

**Postup:** Await repo.delete; await clearFlag(id); await _load; catch obecný snackbar.

**Vedlejší účinky:** DELETE; remove prefs flag; GET a mirror.

**Chyby a meze:** Není confirm dialog ani rollback:delete může proběhnout i když následný flag/mirror krok selže. Nemaže tím samo již doručenou notifikaci.

**Volající a návaznosti:** Card delete ikona.

**Čas a souběh:** Bez busy/account guardu; mounted kontrola je až _snack/_load commity, ne zákaz původního HTTP.

<a id="symbol-228c9c587ac6fd4d"></a>

## _SuppliesPageState._snack

`SYMBOL-228c9c587ac6fd4d` · method · zdrojové řádky 167–170

```dart
void _snack(String msg)
```

**Účel:** Zobrazí obecnou chybovou zprávu živé page.

**Vstupy:** String msg, mounted a ScaffoldMessenger context.

**Výstup:** void.

**Postup:** Při !mounted return, jinak showSnackBar(Text(msg)).

**Vedlejší účinky:** Jen UI.

**Chyby a meze:** Neodvozuje, který server/prefs krok uspěl; není ACK ani rollback.

**Volající a návaznosti:** _delete a _openForm catch.

**Čas a souběh:** Guard se kontroluje synchronně před messenger lookupem.

<a id="symbol-edc14f2b08c71c7e"></a>

## _SuppliesPageState._snackZnovu

`SYMBOL-edc14f2b08c71c7e` · method · zdrojové řádky 172–189

```dart
/// Chybová hláška s „Zkusit znovu" (PA-P5 / V4-9). Po odchodu ze stránky
  /// se ťuknutí ignoruje (⛔ žádný přístup k mrtvému `context`).
  void _snackZnovu(String msg, Future<void> Function() znovu)
```

**Účel:** Nabídne opakování konkrétní operace se zachycenými argumenty.

**Vstupy:** msg a Future\<void> Function() znovu.

**Výstup:** void; SnackBar s lokalizovanou Retry akcí.

**Postup:** Mounted guard před UI; button později znovu mounted guard a unawaited(znovu()).

**Vedlejší účinky:** Zobrazení zprávy a až klikem callback operace.

**Chyby a meze:** Nemá catch výsledku Future nebo blokaci opakovaných stisků. Samotná zpráva neprokazuje, zda původní mutation server už provedl.

**Volající a návaznosti:** _consume a _restockOdeslat catch.

**Čas a souběh:** Akce se ignoruje při !mounted, tedy po zániku State. Samotné překrytí stránky nebo navigace se zachovaným State není tímto testem vyloučena; closure nemá kontrolu viditelnosti, TTL ani generační guard účtu.

<a id="symbol-2ae44541fa744c8e"></a>

## _SuppliesPageState._snackZnovu.@onPressed:1

`SYMBOL-2ae44541fa744c8e` · callback · zdrojové řádky 182–185

```dart
()
```

Stabilní role: `supplies.ui.retry.run-if-mounted`.

**Účel:** Spustí zachycenou retry operaci jen u žijící stránky.

**Vstupy:** Zachycený Future callback znovu.

**Výstup:** void; nebo časný return.

**Postup:** !mounted→return; jinak unawaited(znovu()).

**Vedlejší účinky:** Až klikem vyvolá další HTTP větev.

**Chyby a meze:** Bez vlastního catch nebo busy; neawaituje Future.

**Volající a návaznosti:** SnackBarAction Retry.

**Čas a souběh:** Mounted znovu ověří v okamžiku kliknutí; nejde o účetní nebo časový TTL guard.

<a id="symbol-148b640f8699eaa6"></a>

## _SuppliesPageState._openForm

`SYMBOL-148b640f8699eaa6` · method · zdrojové řádky 191–209

```dart
Future<void> _openForm({Map<String, dynamic>? existing})
```

**Účel:** Otevře create/edit sheet a odešle vrácená pole.

**Vstupy:** Optional existing map; context; l10n předawait.

**Výstup:** Future\<void>; null cancel bez změny.

**Postup:** Await fields; nenull → POST create pokud existing je null, jinak PATCH existing.id; potom _load. Catch snackbar loadError.

**Vedlejší účinky:** Form modal, POST/PATCH, GET/mirror.

**Chyby a meze:** Po návratu sheetu není mounted guard před requestem nebo _load úvodním setState. Create/update nemají zde idempotency key a chybová zpráva nerozliší selhání po serverovém zápisu.

**Volající a návaznosti:** FAB, emptyCTA a cardedit.

**Čas a souběh:** Edit/create rozlišení vychází z původně zachycené mapy, nikoli následně změněného seznamu; žádná serializace více sheetů.

<a id="symbol-aa9f6bbc752cbd5a"></a>

## _SuppliesPageState._openForm.@builder:1

`SYMBOL-aa9f6bbc752cbd5a` · callback · zdrojové řádky 196–196

```dart
(_)
```

Stabilní role: `supplies.ui.form.render`.

**Účel:** Vytvoří create/edit formulář s původní mapou.

**Vstupy:** Zachycená existing; builder context ignoruje.

**Výstup:** _SupplyForm(existing:existing).

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** UI subtree.

**Chyby a meze:** Samo neodesílá create/update ani nevaliduje mapu.

**Volající a návaznosti:** showModalBottomSheet v _openForm.

**Čas a souběh:** Existing je snapshot reference calleru; skutečný save bude až po návratu mapy.

<a id="symbol-a80a0f8e008e65eb"></a>

## _SuppliesPageState.build

`SYMBOL-a80a0f8e008e65eb` · method · zdrojové řádky 211–226

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Sestaví seznam zásob s refresh a FAB.

**Vstupy:** context, l10n, loading/error/supplies.

**Výstup:** Scaffold, AppBar, FAB a RefreshIndicator(_load).

**Postup:** FAB otevře create form; body deleguje _buildBody.

**Vedlejší účinky:** Sestavení UI; callbacky teprve čtou/mění server.

**Chyby a meze:** Žádná obecná disabledbusy během mutation; RefreshIndicator neprokazuje průběžný serverový stream.

**Volající a návaznosti:** Flutter rebuild.

**Čas a souběh:** Refresh vytváří nezávislé _load; pořadí výsledků není generačně chráněné.

<a id="symbol-2e788622faa18467"></a>

## _SuppliesPageState.build.@onPressed:1

`SYMBOL-2e788622faa18467` · callback · zdrojové řádky 217–217

```dart
()
```

Stabilní role: `supplies.ui.form.open-from-fab`.

**Účel:** Zahájí vytvoření nové zásoby z FAB.

**Vstupy:** Klik bez dat existing.

**Výstup:** Future\<void> z _openForm().

**Postup:** Zavolá create větev formuláře.

**Vedlejší účinky:** Modal a případný pozdější POST.

**Chyby a meze:** Není blokace souběžných kliknutí nebo garantovaný zápis.

**Volající a návaznosti:** FloatingActionButton.

**Čas a souběh:** Klíč idempotence se pro create zde negeneruje.

<a id="symbol-342adbc19115b826"></a>

## _SuppliesPageState._buildBody

`SYMBOL-342adbc19115b826` · method · zdrojové řádky 228–269

```dart
Widget _buildBody(AppLocalizations l10n)
```

**Účel:** Vybere spinner, chybu, prázdný stav nebo karty.

**Vstupy:** l10n a State fields.

**Výstup:** Widget z jedné ze čtyř větví.

**Postup:** Loading→Center; error→ListView s buttonem _load, ale label supplyAdd; empty→Day1EmptyState CTA form; jinak ListView.builder aktuálního seznamu.

**Vedlejší účinky:** Připojí šest callback definic pro seznam/akce; samotný render nic neodešle.

**Chyby a meze:** Error button používá text Přidat zásobu, ale provede reload. Card rawmap cast může hodit při chybném formátu mimo _load catch.

**Volající a návaznosti:** Page.build.

**Čas a souběh:** Akční closure uvnitř itemBuilder čtou _supplies[i] při vyvolání, nezachytí neměnnou row identity; pořadí přebírá server.

<a id="symbol-a3b3ec5c4187225c"></a>

## _SuppliesPageState._buildBody.@onPrimary:1

`SYMBOL-a3b3ec5c4187225c` · callback · zdrojové řádky 255–255

```dart
()
```

Stabilní role: `supplies.ui.form.open-from-empty`.

**Účel:** Otevře přidání ze skutečného prázdného stavu.

**Vstupy:** Klik CTA Day1EmptyState.

**Výstup:** Future\<void> z _openForm().

**Postup:** Stejná create cesta jako FAB.

**Vedlejší účinky:** Modal, případný POST po potvrzení.

**Chyby a meze:** Prázdná response z neList formátu API může také vést do této UI větve.

**Volající a návaznosti:** Empty primary CTA.

**Čas a souběh:** Neprovádí samotný reload nebo automatické vytvoření zásoby.

<a id="symbol-dc51d90b4996d6ed"></a>

## _SuppliesPageState._buildBody.@itemBuilder:1

`SYMBOL-dc51d90b4996d6ed` · callback · zdrojové řádky 261–267

```dart
(context, i)
```

Stabilní role: `supplies.ui.list.build-card`.

**Účel:** Vytvoří kartu pro index aktuálního seznamu.

**Vstupy:** BuildContext a int i.

**Výstup:** _SupplyCard se _supplies[i] a čtyřmi closures.

**Postup:** Předá data na indexu; callbacks při vyvolání znovu čtou _supplies[i].

**Vedlejší účinky:** Pouze widget a připojení akcí.

**Chyby a meze:** Karty nejsou v tomto těle keyované stabilním id; raw map může mít chybné typy.

**Volající a návaznosti:** ListView.builder.

**Čas a souběh:** Pořadí se přebírá ze serveru; callbacks nedrží immutable kopii ID.

<a id="symbol-1d8759802e674286"></a>

## _SuppliesPageState._buildBody.@itemBuilder:1.@onConsume:1

`SYMBOL-1d8759802e674286` · callback · zdrojové řádky 263–263

```dart
()
```

Stabilní role: `supplies.ui.list.action.consume`.

**Účel:** Spustí consume akci položky na zachyceném indexu.

**Vstupy:** Zachycený i; aktuální _supplies field.

**Výstup:** Future\<void> z _consume.

**Postup:** Čte aktuální _supplies[i][id] jako int a předá do _consume.

**Vedlejší účinky:** Modal nebo HTTP podle konkrétní callee.

**Chyby a meze:** Chybný int cast/index může selhat před callee catch; není zde busy nebo immutable ID capture.

**Volající a návaznosti:** _SupplyCard onConsume.

**Čas a souběh:** Výběr se čte při kliknutí, ne ze snapshotu mapy předané při dřívějším build.

<a id="symbol-5c3abacbd06eb47f"></a>

## _SuppliesPageState._buildBody.@itemBuilder:1.@onRestock:1

`SYMBOL-5c3abacbd06eb47f` · callback · zdrojové řádky 264–264

```dart
()
```

Stabilní role: `supplies.ui.list.action.restock`.

**Účel:** Spustí restock akci položky na zachyceném indexu.

**Vstupy:** Zachycený i; aktuální _supplies field.

**Výstup:** Future\<void> z _restock.

**Postup:** Čte aktuální _supplies[i][id] jako int a předá do _restock.

**Vedlejší účinky:** Modal nebo HTTP podle konkrétní callee.

**Chyby a meze:** Chybný int cast/index může selhat před callee catch; není zde busy nebo immutable ID capture.

**Volající a návaznosti:** _SupplyCard onRestock.

**Čas a souběh:** Výběr se čte při kliknutí, ne ze snapshotu mapy předané při dřívějším build.

<a id="symbol-7cfb10f596dd4109"></a>

## _SuppliesPageState._buildBody.@itemBuilder:1.@onEdit:1

`SYMBOL-7cfb10f596dd4109` · callback · zdrojové řádky 265–265

```dart
()
```

Stabilní role: `supplies.ui.list.action.edit`.

**Účel:** Spustí edit akci položky na zachyceném indexu.

**Vstupy:** Zachycený i; aktuální _supplies field.

**Výstup:** Future\<void> z _openForm.

**Postup:** Čte aktuální _supplies[i] a předá existing mapu.

**Vedlejší účinky:** Modal nebo HTTP podle konkrétní callee.

**Chyby a meze:** Chybný index může selhat před voláním _openForm; int cast existing['id'] je až uvnitř jeho try po návratu sheetu. Tato closure nemá busy ani neměnnou kopii původního řádku.

**Volající a návaznosti:** _SupplyCard onEdit.

**Čas a souběh:** Výběr se čte při kliknutí, ne ze snapshotu mapy předané při dřívějším build.

<a id="symbol-192156b3aaacde84"></a>

## _SuppliesPageState._buildBody.@itemBuilder:1.@onDelete:1

`SYMBOL-192156b3aaacde84` · callback · zdrojové řádky 266–266

```dart
()
```

Stabilní role: `supplies.ui.list.action.delete`.

**Účel:** Spustí delete akci položky na zachyceném indexu.

**Vstupy:** Zachycený i; aktuální _supplies field.

**Výstup:** Future\<void> z _delete.

**Postup:** Čte aktuální _supplies[i][id] jako int a předá do _delete.

**Vedlejší účinky:** Modal nebo HTTP podle konkrétní callee.

**Chyby a meze:** Chybný int cast/index může selhat před callee catch; není zde busy nebo immutable ID capture.

**Volající a návaznosti:** _SupplyCard onDelete.

**Čas a souběh:** Výběr se čte při kliknutí, ne ze snapshotu mapy předané při dřívějším build.

<a id="symbol-ff23ea0b515b95db"></a>

## _SupplyCard

`SYMBOL-ff23ea0b515b95db` · class · zdrojové řádky 272–436

```dart
class _SupplyCard
```

**Účel:** Zobrazuje jednu raw serverovou zásobu a čtyři předané akce.

**Vstupy:** required data map, onConsume, onRestock, onEdit, onDelete VoidCallback.

**Výstup:** Card s label/status/low badge a tlačítky.

**Postup:** Build určí sensor větev přes kind, low zvýraznění přes is_low, label a _statusLine; čtyři tlačítka přebírají předané VoidCallback.

**Vedlejší účinky:** Render sám nemění server ani notifikace; akce deleguje ven.

**Chyby a meze:** Raw mapové casty nejsou schématicky ověřené; nullable výdrž má vlastní unknown větev, nikoli automaticky nulu.

**Volající a návaznosti:** Page._buildBody itemBuilder.

**Čas a souběh:** is_low/days_left jsou dodané computed fields, ne nový místní výpočet výdrže.

<a id="symbol-b5511c523bf2c795"></a>

## _SupplyCard.new

`SYMBOL-b5511c523bf2c795` · constructor · zdrojové řádky 274–280

```dart
const _SupplyCard({
    required this.data,
    required this.onConsume,
    required this.onRestock,
    required this.onEdit,
    required this.onDelete,
  })
```

**Účel:** Přenese jednu serverovou mapu a akce do karty zásoby.

**Vstupy:** Povinné data Map<String,dynamic> a onConsume, onRestock, onEdit, onDelete typu VoidCallback.

**Výstup:** Const _SupplyCard se stejnými referencemi mapy a callbacků.

**Postup:** Přiřadí pět povinných polí; mapu neklonuje a callbacky neobaluje.

**Vedlejší účinky:** Nevyvolá žádnou akci; ty se připojí k tlačítkům při build.

**Chyby a meze:** Required zajišťuje předání argumentů, nikoli přítomnost či typ každého mapového klíče.

**Volající a návaznosti:** _SuppliesPageState._buildBody v itemBuilder.

**Čas a souběh:** Karta drží předanou mapu; closure jejího parentu přitom při kliknutí čtou aktuální seznam podle indexu.

<a id="symbol-4062fe99192d77f1"></a>

## _SupplyCard.build

`SYMBOL-4062fe99192d77f1` · method · zdrojové řádky 288–386

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí serverovou zásobu a low status.

**Vstupy:** context, data, čtyři předané akce.

**Výstup:** Card s ikonou, label, statusLine, low badge a Wrap akcí.

**Postup:** Kind přesně sensor zvolí senzor, jinak inzulín; is_low==true zvýrazní; trim label neprázdný, jinak obecný fallback; čtyři buttony delegují callbacks.

**Vedlejší účinky:** Pouzerender a předání akcí.

**Chyby a meze:** Typové as String/as num map casty nejsou chycené; is_lownení lokálně přepočítaná lékařská klasifikace.

**Volající a návaznosti:** Page._buildBody itemBuilder.

**Čas a souběh:** Žádné vlastní freshness/updatedAt nebo permission/delivery ověření.

<a id="symbol-811bda268f03f97d"></a>

## _SupplyCard._statusLine

`SYMBOL-811bda268f03f97d` · method · zdrojové řádky 388–418

```dart
String _statusLine(AppLocalizations l10n, bool isSensor)
```

**Účel:** Formátuje computed výdrž a spotřebu podle druhu.

**Vstupy:** l10n, isSensor, data quantity/days_left/insulin_type/avg_daily_use.

**Výstup:** String části spojené ·.

**Postup:** Sensor:quantity default 0→ round count, daysLeft nenull → round approximate. Insulin:typový label pokud je známý; daysLeft null→reserveUnknown, jinak floor approximate a avg>0 přes _fmtUse.

**Vedlejší účinky:** Bez výpočtu serverové výdrže nebo použití dávkového DAO.

**Chyby a meze:** Chybějící quantity senzoru je zde 0; neznámé days inzulínu nejsou 0 a avg se potom neukáže. Raw nonfinite/špatné typy nemají guard.

**Volající a návaznosti:** Card.build.

**Čas a souběh:** Sensorround a insulin floor jsou různé prezentační kontrakty, nepřesné datum dojití zásoby.

<a id="symbol-0b1aa78ce854eb31"></a>

## _SupplyCard._insulinTypeLabel

`SYMBOL-0b1aa78ce854eb31` · method · zdrojové řádky 420–431

```dart
/// Krátký/dlouhý štítek pro inzulín. null (starý řádek bez typu) → nic
  /// (zpětná kompatibilita — položka se zobrazí jako dnes).
  static String? _insulinTypeLabel(AppLocalizations l10n, String? t)
```

**Účel:** Přeloží známý inzulínový typ.

**Vstupy:** l10n, String? t.

**Výstup:** Lokalizované rapid/long nebo null.

**Postup:** Switch přesné rapid/long; ostatní null.

**Vedlejší účinky:** Jen text.

**Chyby a meze:** Neodhaduje typ z labelu v této větvi; staréřádky mohou zobrazit jen výdrž nebo unknown.

**Volající a návaznosti:** _statusLine insulin.

**Čas a souběh:** Žádná aktuální dávka nebo klinické doporučení.

<a id="symbol-d4ec47e08309b67d"></a>

## _SupplyCard._fmtUse

`SYMBOL-d4ec47e08309b67d` · method · zdrojové řádky 433–435

```dart
/// Denní spotřeba: 1 desetinné místo pod 10 j, jinak celé číslo.
  static String _fmtUse(double v)
```

**Účel:** Formátuje denní serverovou spotřebu.

**Vstupy:** double v U/den.

**Výstup:** String bez desetin pro >=10, jinak 1.

**Postup:** toStringAsFixed podle hranice 10.

**Vedlejší účinky:** Jen text, rawdata nemění.

**Chyby a meze:** Bez locale a finite guardu; desetinná precisionje pouze zobrazení.

**Volající a návaznosti:** _statusLine jen avg nenull a >0.

**Čas a souběh:** Zaokrouhluje ažpo převzetí computed field, nikoli každý den jednotlivě.

<a id="symbol-ee1bcbc87fee2a4e"></a>

## _SupplyForm

`SYMBOL-ee1bcbc87fee2a4e` · class · zdrojové řádky 438–446

```dart
class _SupplyForm
```

**Účel:** Spodní formulář create/edit vracející mapu polí.

**Vstupy:** Optional existing Map<String, dynamic>, null pro create.

**Výstup:** _SupplyFormState; Navigator.pop(fields) po validaci.

**Postup:** Nullable existing rozlišuje create/edit; createState vytvoří controllery a výsledek Form se vrací jako mapa přes Navigator.

**Vedlejší účinky:** Samotná instance neprovádí create/update; parent použije vrácenou mapu.

**Chyby a meze:** Existující mapa se nepřekládá na ověřený serverový objekt; parent dál může použít původní ID i po změně seznamu.

**Volající a návaznosti:** Page._openForm builder.

**Čas a souběh:** Edit pozná existenci mapy, nikoli serverový stav; vlastní busy nebo request generation zde není.

<a id="symbol-19d638e249b4a747"></a>

## _SupplyForm.new

`SYMBOL-19d638e249b4a747` · constructor · zdrojové řádky 440–440

```dart
const _SupplyForm({this.existing})
```

**Účel:** Vytvoří widget nového formuláře nebo úpravy původní mapy zásoby.

**Vstupy:** Volitelná this.existing Map<String,dynamic> s default null.

**Výstup:** Const _SupplyForm.

**Postup:** Uloží nullable mapu; _isEdit v následném State používá pouze test existing!=null.

**Vedlejší účinky:** Konstruktor nečte kontext a neodesílá create/update; to nastane v initState nebo parentu po route výsledku.

**Chyby a meze:** Nevyžaduje id/kind ani správné raw typy; typové chyby existující mapy se mohou projevit při init nebo pozdějším odeslání.

**Volající a návaznosti:** _SuppliesPageState._openForm bottom-sheet builder předává zachycenou existing mapu.

**Čas a souběh:** Mapa se neklonuje; pro změnu widget.existing zde není migrace controllerů přes didUpdateWidget.

<a id="symbol-82de9c7c926c62ff"></a>

## _SupplyForm.createState

`SYMBOL-82de9c7c926c62ff` · method · zdrojové řádky 444–445

```dart
@override
  State<_SupplyForm> createState()
```

**Účel:** Vytvoří vlastní formulářový State.

**Vstupy:** existing mapa ve widgetu.

**Výstup:** Nový _SupplyFormState.

**Postup:** Přímá konstrukce formKey/controllerů, pozdější init fields.

**Vedlejší účinky:** UI objekty, nikoli HTTP create.

**Chyby a meze:** Samotná konstrukce nevaliduje existingtypy.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Kontextové předvyplnění začne initState.

<a id="symbol-8f50ef34d32ecc17"></a>

## _SupplyFormState

`SYMBOL-8f50ef34d32ecc17` · class · zdrojové řádky 448–873

```dart
class _SupplyFormState
```

**Účel:** Udržuje druh zásoby, tři číselné texty, volby labelu/typu a kontextová pera.

**Vstupy:** existing map; formKey; quantity/param/threshold controllery; sensor options; pen list.

**Výstup:** Form a mapový návrat; dva gettery isEdit/isSensor.

**Postup:** Init naplní edit nebo defaulty, _loadContext načte flags či pera, build naváže jednotlivé výběry a _submit validuje Form před pop mapy.

**Vedlejší účinky:** Init načte kontext flags/pens, dispose uvolní tři controllery.

**Chyby a meze:** Kontrola množství nepokrývá serverové meze; parametr a práh vlastní validator nemají a kontextová odpověď může přepsat mezitím zvolená pole.

**Volající a návaznosti:** _SupplyForm.createState a vlastní callbacky.

**Čas a souběh:** Pozdní předvyplnění hlídá mounted, nikoli nezměněný druh nebo ruční volbu. Není ochrana proti přepsání mezitím upraveného field.

<a id="symbol-9e4dc388398eb467"></a>

## _SupplyFormState._isEdit

`SYMBOL-9e4dc388398eb467` · getter · zdrojové řádky 471–471

```dart
bool get _isEdit
```

**Účel:** Rozliší editaci od vytvoření.

**Vstupy:** widget.existing.

**Výstup:** bool existing!=null.

**Postup:** Pouhá přítomnost mapy.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nekontroluje platnéid nebo existence na serveru.

**Volající a návaznosti:** Init, loadContext, submit a build.

**Čas a souběh:** Stabilní vůči aktuálnímu widget.existing; nemá didUpdateWidget migraci controllerů.

<a id="symbol-86f44fc3aa55c9d2"></a>

## _SupplyFormState._isSensor

`SYMBOL-86f44fc3aa55c9d2` · getter · zdrojové řádky 472–472

```dart
bool get _isSensor
```

**Účel:** Rozliší senzorovou větev od inzulínové.

**Vstupy:** String _kind.

**Výstup:** bool _kind==sensor.

**Postup:** Přesná rovnost, jiné řetězce se zpracují jako insulin.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nevaliduje kind enum; createUI nabízísensor/insulin, edit dědímapu.

**Volající a návaznosti:** Defaulty, loadContext, submit, build.

**Čas a souběh:** Čte aktuální kind při zavolání; rozběhlé loadContext po await jej nově neověří.

<a id="symbol-2a256ac38ae225aa"></a>

## _SupplyFormState.initState

`SYMBOL-2a256ac38ae225aa` · method · zdrojové řádky 474–509

```dart
@override
  void initState()
```

**Účel:** Předvyplní edit nebo vlastní create defaulty a zahájí kontext.

**Vstupy:** existing mapa, 3controllery, předdefinované label/options seznamy.

**Výstup:** void.

**Postup:** Existing kind má default sensor; quantity/threshold _fmt. Sensor param days a old label případně vložen na index 0. Insulin param units, name a typ platný nebo substring long name, else rapid. Create volá _applyKindDefaults. Nakonec _loadContext bez await.

**Vedlejší účinky:** Controller fields a kontextové secure čtení.

**Chyby a meze:** Raw typové casty mohou hodit; nepředpokládat, že edit starého labelu je zakázán. _fmt zachová necelýdouble toString.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Nezávislý kontext může později přepsat uživatelskou volbu; není původní request generation.

<a id="symbol-119696e0065adb93"></a>

## _SupplyFormState.initState.@any:1

`SYMBOL-119696e0065adb93` · callback · zdrojové řádky 499–499

```dart
(n)
```

Stabilní role: `supplies.ui.form.guess-long-name`.

**Účel:** Odhadne bazální typ staré položky podle labelu.

**Vstupy:** String n z long names; zachycený nenull label.

**Výstup:** bool label.lowercase.contains(n.lowercase).

**Postup:** Substring přes pevně seřazené známé názvy.

**Vedlejší účinky:** Bez změny dat v predicate.

**Chyby a meze:** Jde o heuristiku názvu; platný raw rapid/long typ má v parentu přednost.

**Volající a návaznosti:** Existing init looksLong any.

**Čas a souběh:** Není čtení obsahu pera nebo ověření konkrétního léčiva.

<a id="symbol-29987c3beaac1ef0"></a>

## _SupplyFormState._applyKindDefaults

`SYMBOL-29987c3beaac1ef0` · method · zdrojové řádky 511–522

```dart
void _applyKindDefaults()
```

**Účel:** Připraví vlastní výchozí parametry druhu.

**Vstupy:** Aktuální _kind, _sensorLabel, _insulinType.

**Výstup:** void; param/threshold a případné fallback fields.

**Postup:** Sensor label??Libre 2 Plus, param days z helperu, threshold 2. Insulin param 300, threshold 14, type??rapid.

**Vedlejší účinky:** Jenfields/controller, nevolá setState ani I/O.

**Chyby a meze:** Quantity neresetuje; už dříve volený sensorlabel/insulin type se přes??=zachová. Čísla jsou UI implementace, ne doporučení konkrétnímu uživateli.

**Volající a návaznosti:** Createinit a změnadruhu uvnitř setState.

**Čas a souběh:** Neobsahuje čekání; pozdější loadContext může default změnit.

<a id="symbol-49013e375d917cd9"></a>

## _SupplyFormState._loadContext

`SYMBOL-49013e375d917cd9` · method · zdrojové řádky 524–558

```dart
/// Předvyplnění z prostředí: (senzor) používaný CGM zdroj → typ senzoru;
  /// (inzulín) načtení per pro „auto z per".
  Future<void> _loadContext()
```

**Účel:** Předvyplní senzor z connection flags nebo načte pera.

**Vstupy:** Aktuální _isSensor/_isEdit; DI LibreLinkUpService a UserSettingsService.

**Výstup:** Future\<void>; sensorlabel/param nebo penlist a možný _applyPen.

**Postup:** Sensor edit return; new read Libre isLoggedIn, await Dexcom flag; Dexcom jen když dexcom&&!libre, jinak Libre; mounted commit. Insulin await pen configs, mounted commit; new + jedno pero→applyPen. Obě větve catch ignorují.

**Vedlejší účinky:** Čte secure/settings kontext, žádný NFC scan ani připojení senzoru.

**Chyby a meze:** Flags neprokazují skutečný model ani živé CGM; Libre getter testuje token!=null. Dexcom getter porovnává secure hodnotu z _safeRead s řetězcem 'true'; _safeRead při chybě vrátí null, tedy flag false. Po await se znovu neověřuje kind ani ruční volba.

**Volající a návaznosti:** initState a kindchange callback.

**Čas a souběh:** Mountedguard chránícommit, není request gen/accountgen; pozdní výsledek může přepsat ruční nastavení nebo nově volený druh.

<a id="symbol-1b27c6f4ab458f16"></a>

## _SupplyFormState._loadContext.@setState:1

`SYMBOL-1b27c6f4ab458f16` · callback · zdrojové řádky 536–539

```dart
()
```

Stabilní role: `supplies.ui.context.commit-sensor-default`.

**Účel:** Převezme default label senzoru z connection flags.

**Vstupy:** Zachycené def ze senzoru Libre/Dexcom flag větve.

**Výstup:** void; sensorLabel=def, param=daysFor(def).

**Postup:** Dvě přiřazení po mounted guardu.

**Vedlejší účinky:** UI předvyplnění controlleru.

**Chyby a meze:** Neověří, zda uživatel mezitím zvolil jiný label nebo změnil kind.

**Volající a návaznosti:** New sensor _loadContext.

**Čas a souběh:** Pozdní výsledek může přepsat ruční volbu; nejde o živý senzorový stream.

<a id="symbol-bc625726e8832b6f"></a>

## _SupplyFormState._loadContext.@setState:2

`SYMBOL-bc625726e8832b6f` · callback · zdrojové řádky 547–547

```dart
()
```

Stabilní role: `supplies.ui.context.commit-pens`.

**Účel:** Převezme seznam existujících PenConfig.

**Vstupy:** Zachycené pens z UserSettingsService.

**Výstup:** void; _pens=pens.

**Postup:** Přímé přiřazení po mounted guardu.

**Vedlejší účinky:** UI předvyplnění nabídky.

**Chyby a meze:** Neprovádí NFC nebo serverové ověření per.

**Volající a návaznosti:** Insulin _loadContext.

**Čas a souběh:** Následující parent může u jediného pera zavolat _applyPen; není zde guard nezměněného formuláře.

<a id="symbol-6c76f17e0c479af3"></a>

## _SupplyFormState._applyPen

`SYMBOL-6c76f17e0c479af3` · method · zdrojové řádky 560–584

```dart
/// „Auto z per": předvyplní typ, název inzulínu a objem náplně (IU/pero) z
  /// vybraného pera. Uživatel to pak může ručně upravit.
  void _applyPen(String? penId)
```

**Účel:** Přenese typ, název a plný objem vybraného pera do formuláře.

**Vstupy:** String? penId a aktuální _pens.

**Výstup:** void; fromPenId a případnětype/name/param.

**Postup:** Najde první penId; setState fromPenId i pokud nenalezeno. Při long použije _matchLongName, při ostatních rapid+subtype map fallback. Param jen fullU!=null && >0 přes _fmt.

**Vedlejší účinky:** JenUI prefill, nečteNFC a nemění PenConfig.

**Chyby a meze:** Nenalezené/nullpero nevymaže ostatnífields; plnýobjemje cartridgeFullU, nikoli remainingU. Bez finite guardu.

**Volající a návaznosti:** Newinsulin pen dropdown a autoload jediného pera.

**Čas a souběh:** Čte aktuální list, první duplicita vyhraje; získané fields jsou dále editovatelné.

<a id="symbol-58474a7d0793a5b0"></a>

## _SupplyFormState._applyPen.@setState:1

`SYMBOL-58474a7d0793a5b0` · callback · zdrojové řádky 572–583

```dart
()
```

Stabilní role: `supplies.ui.context.apply-pen-fields`.

**Účel:** Přenese údaje nalezeného pera do formuláře.

**Vstupy:** Zachycené penId a nullable pen.

**Výstup:** void; fromPenId a podmíněně type/name/param.

**Postup:** Nejdřív fromPenId; pen==null → return, jinak long/rapid a subtype/name mapping; fullU>0→_fmt.

**Vedlejší účinky:** Mění pouze formulářové fields, nikoli PenConfig nebo náplň.

**Chyby a meze:** Nenalezené pero nevymaže starý název, objem nebo typ; fullU není remainingU.

**Volající a návaznosti:** _applyPen po prohledání _pens.

**Čas a souběh:** Synchronní commit nad prvním nalezeným ID; ruční input může být přepsán.

<a id="symbol-d5761214bd14ae67"></a>

## _SupplyFormState._matchLongName

`SYMBOL-d5761214bd14ae67` · method · zdrojové řádky 586–593

```dart
/// Zkus namapovat název pera na známý bazální inzulín; jinak obecný.
  static String _matchLongName(String penName)
```

**Účel:** Odhadne známé bazální jméno ze jména pera.

**Vstupy:** String penName.

**Výstup:** První známé long name vsubstringu nebo Bazální inzulín.

**Postup:** Lowercase a pořadí Tresiba, Lantus, Levemir, Toujeo, Abasaglar, Bazální inzulín.

**Vedlejší účinky:** Pouze string.

**Chyby a meze:** Není identifikace léčiva/NFCobsahu; více shod vybere prvníseznamu a neznámé fallback.

**Volající a návaznosti:** _applyPen longvětev.

**Čas a souběh:** Deterministické pořadí vlastního UI seznamu.

<a id="symbol-46993aa1a1efc47d"></a>

## _SupplyFormState._insulinNameOptions

`SYMBOL-46993aa1a1efc47d` · method · zdrojové řádky 595–604

```dart
/// Položky dropdownu názvu inzulínu dle typu (+ zachovaný starý custom label).
  List<String> _insulinNameOptions()
```

**Účel:** Vytvoří seznam názvů pro aktuální typ se zachováním starého labelu.

**Vstupy:** _insulinType a nullable _insulinName.

**Výstup:** Nová List\<String> rapid nebo long names, případně old name na index 0.

**Postup:** Kopie pevného seznamu; nenull neznámý název vloží na začátek.

**Vedlejší účinky:** Nemění původní const seznamy.

**Chyby a meze:** Komentář žádný custom label má výjimku existujícího labelu; nejde o nový free-text input.

**Volající a návaznosti:** Buildinsulin dropdown.

**Čas a souběh:** Po změnětypu jinýcallback může dosavadní nepříslušný název vymazat.

<a id="symbol-d3694d40995d81a0"></a>

## _SupplyFormState._fmt

`SYMBOL-d3694d40995d81a0` · method · zdrojové řádky 606–609

```dart
static String _fmt(double? v)
```

**Účel:** Přenese číselný field do controlleru bez nadbytečné .0.

**Vstupy:** double? v.

**Výstup:** Emptypro null, jinak fixed 0 pro celočíselný nebo toString.

**Postup:** Rovnost s roundToDouble rozhodne o formátu.

**Vedlejší účinky:** Pouze string.

**Chyby a meze:** Nevynucuje jedno desetinné místo ani finite/locale pravidlo; je odlišnýod card_fmtUse.

**Volající a návaznosti:** Init existing a_applyPen.

**Čas a souběh:** Samotné formátování nic neodešle.

<a id="symbol-9a11a9d514355a56"></a>

## _SupplyFormState.dispose

`SYMBOL-9a11a9d514355a56` · method · zdrojové řádky 611–617

```dart
@override
  void dispose()
```

**Účel:** Uvolní tři číselné controllery formuláře.

**Vstupy:** quantity, param, threshold controllery.

**Výstup:** void.

**Postup:** Dispose všech tří, potom super.dispose.

**Vedlejší účinky:** UI cleanup.

**Chyby a meze:** Neruší rozběhlé secure čtení loadContext ani parentHTTPpo route výsledku.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Pozdní kontext má mounted guard, ale již zahájené čtení se nezastaví.

<a id="symbol-80a68111b73878d2"></a>

## _SupplyFormState._parse

`SYMBOL-80a68111b73878d2` · method · zdrojové řádky 619–620

```dart
double? _parse(TextEditingController c)
```

**Účel:** Převede text jednoho controlleru na double?.

**Vstupy:** TextEditingController c.

**Výstup:** double.tryParse(text.replaceAll čárka→tečka) nebo null.

**Postup:** Nahradí čárku tečkou a zavolá Dart double.tryParse. Nepoužívá společný localized positive parser ani vlastní validaci.

**Vedlejší účinky:** Bez I/O.

**Chyby a meze:** Nekontroluje finite, kladnost, strop ani nejednoznačný vstup vlastním regexem.

**Volající a návaznosti:** _submit pro quantity/param/threshold.

**Čas a souběh:** Čte aktuální text při submit, bez snapshotu z doby otevření.

<a id="symbol-fa4f806c4cd3be32"></a>

## _SupplyFormState._submit

`SYMBOL-fa4f806c4cd3be32` · method · zdrojové řádky 622–643

```dart
void _submit()
```

**Účel:** Validuje Form a vrátí create/edit field mapu.

**Vstupy:** FormState přes!; controllery, kind, label, type.

**Výstup:** Void; invalidForm zůstane, jinak Navigator.pop(fields).

**Postup:** Validate dropdowns+quantity; label a quantity=parse??0, low_threshold=parse i null; kind jen v create; param days sensor round nebo units insulin+insulin_type.

**Vedlejší účinky:** Uzavření modalu s mapou; server mutation až parent.

**Chyby a meze:** Param/threshold nemají vlastní validator; server mámeze finite/quantity 0..10000, param 1..90 dní nebo 1..10000 U, threshold 0..10000. Empty/null se přesto posílá; není to durable/ACK. Konkrétní edit caller existujícího FIND-D3-570: low_threshold:null se posílá explicitně,server PATCH jej nevynechá a sloupec má NOT NULL;starý SQL důkaz se zde neopakuje.

**Volající a návaznosti:** Saveform button.

**Čas a souběh:** Edit kind neposílá a hodnota auto_track se zde neupravuje. Sensor days round je zdrojová adaptace před serverem.

<a id="symbol-4a2aadaa18ac5274"></a>

## _SupplyFormState.build

`SYMBOL-4a2aadaa18ac5274` · method · zdrojové řádky 645–872

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Vykreslí druhově podmíněný create/edit formulář.

**Vstupy:** context, l10n, viewInsets, State fields.

**Výstup:** Form v bottom sheet, dropdowns, tři číselné TextFormFields, Cancel/Save.

**Postup:** Create kind selector; Sensor options s legacy hodnotou; Insulin new pen prefill/type/name; quantity validator >=0; param/threshold jen input formatter [digits comma dot].

**Vedlejší účinky:** Callbacky mění UI, nic přímo neodešle.

**Chyby a meze:** Žádnýbusy; výběry.first nemají empty guard. Text formatter není úplný range/finite validator. Nesprávné typy input mapy mohou selhat užinit.

**Volající a návaznosti:** Flutterbuild.

**Čas a souběh:** Async loadContext lze volat změnou kind, bez pořadové ochrany. Keys initialValue resetují dropdown podle field, nedělají perzistenci.

<a id="symbol-c253e5406c544486"></a>

## _SupplyFormState.build.@onSelectionChanged:1

`SYMBOL-c253e5406c544486` · callback · zdrojové řádky 679–683

```dart
(s)
```

Stabilní role: `supplies.ui.form.kind.choose`.

**Účel:** Předá zvolenou množinu druhu do setState.

**Vstupy:** Set\<String> s.

**Výstup:** void ze setState.

**Postup:** Vnitřní callback přečte s.first, nastaví defaulty a zahájí context load.

**Vedlejší účinky:** UI a pozdější secure čtení.

**Chyby a meze:** Nemá empty set guard, Busy nebo generační pořadí.

**Volající a návaznosti:** Create kind SegmentedButton.

**Čas a souběh:** Kind lze změnit během staršího _loadContext; Future se zde neawaituje.

<a id="symbol-3d042af15900fcf5"></a>

## _SupplyFormState.build.@onSelectionChanged:1.@setState:1

`SYMBOL-3d042af15900fcf5` · callback · zdrojové řádky 679–683

```dart
()
```

Stabilní role: `supplies.ui.form.kind.commit`.

**Účel:** Nastaví druh a jeho defaulty uvnitř UI aktualizace.

**Vstupy:** Set s.

**Výstup:** void; kind=s.first a default fields.

**Postup:** _kind=s.first; _applyKindDefaults(); _loadContext() bez await.

**Vedlejší účinky:** Mění UI a spustí kontextové čtení.

**Chyby a meze:** Nečistí quantity ani všechny předchozí name/pen hodnoty; _loadContext má jen mounted guard.

**Volající a návaznosti:** Kind choose outer callback.

**Čas a souběh:** Synchronní část změny před pozdějšími load výsledky.

<a id="symbol-6c8c28cf1275bc8c"></a>

## _SupplyFormState.build.@map:1

`SYMBOL-6c8c28cf1275bc8c` · callback · zdrojové řádky 701–704

```dart
(s)
```

Stabilní role: `supplies.ui.form.sensor-option`.

**Účel:** Sestaví položku dropdownu senzoru.

**Vstupy:** String s ze sensorOptions.

**Výstup:** DropdownMenuItem(value:s, Text s).

**Postup:** Text má ellipsis; ID i text jsou tentýž label.

**Vedlejší účinky:** Pouze widget.

**Chyby a meze:** Seznam může při editaci obsahovat zachovaný starý nepodporovaný label.

**Volající a návaznosti:** Sensor dropdown items.map.

**Čas a souběh:** Zachovává pořadí options, extra legacy bývá na začátku.

<a id="symbol-2bec3ff24c331d29"></a>

## _SupplyFormState.build.@onChanged:1

`SYMBOL-2bec3ff24c331d29` · callback · zdrojové řádky 706–709

```dart
(v)
```

Stabilní role: `supplies.ui.form.sensor.choose`.

**Účel:** Zahájí změnu sensor labelu a souvisejících dnů.

**Vstupy:** String? v.

**Výstup:** void ze setState.

**Postup:** Vnitřní callback nastaví label a při nenull daysFor(v).

**Vedlejší účinky:** UI změna, žádný zápis senzoru.

**Chyby a meze:** Nezjišťuje skutečný model; unknown label helper vrací 14.

**Volající a návaznosti:** Sensor Dropdown onChanged.

**Čas a souběh:** Pozdější context load může změnu opět přepsat.

<a id="symbol-c7e5090d36bcda31"></a>

## _SupplyFormState.build.@onChanged:1.@setState:1

`SYMBOL-c7e5090d36bcda31` · callback · zdrojové řádky 706–709

```dart
()
```

Stabilní role: `supplies.ui.form.sensor.commit`.

**Účel:** Nastaví sensor label a předvyplní days parametr.

**Vstupy:** String? v.

**Výstup:** void.

**Postup:** sensorLabel=v; v!=null → paramCtrl.text=sensorDaysFor(v).

**Vedlejší účinky:** UI a controller.

**Chyby a meze:** Null volba ponechá dosavadní parametr, ale dropdown validator ji nepustí při submit.

**Volající a návaznosti:** Sensor choose setState.

**Čas a souběh:** Přepočet defaultu okamžitý, žádná perzistence.

<a id="symbol-ddac869f2fa973a1"></a>

## _SupplyFormState.build.@validator:1

`SYMBOL-ddac869f2fa973a1` · callback · zdrojové řádky 710–711

```dart
(v)
```

Stabilní role: `supplies.ui.form.sensor.validate`.

**Účel:** Vyžaduje neprázdný label senzoru při Form.validate.

**Vstupy:** String? v.

**Výstup:** Localized selectSensor error pro null/empty, jinak null.

**Postup:** Jediný null/isEmpty test.

**Vedlejší účinky:** Jen validační výsledek.

**Chyby a meze:** Neověřuje výrobce/model serverem ani dny; membership zajišťuje nabídka, nikoli tento predicate.

**Volající a návaznosti:** Sensor FormField validator.

**Čas a souběh:** Synchronní při submit nebo frameworkové validaci.

<a id="symbol-446b6bc25c255942"></a>

## _SupplyFormState.build.@map:2

`SYMBOL-446b6bc25c255942` · callback · zdrojové řádky 731–738

```dart
(p)
```

Stabilní role: `supplies.ui.form.pen-option`.

**Účel:** Vytvoří volbu pera pro předvyplnění.

**Vstupy:** PenConfig p, l10n.

**Výstup:** DropdownMenuItem value=penId, label=name+typ.

**Postup:** Typové slovo long jen při přesném long, jinak rapid; Text ellipsis.

**Vedlejší účinky:** Pouze widget.

**Chyby a meze:** Duplicate penId nejsou zde deduplikované; není NFC nebo odběr dávek.

**Volající a návaznosti:** New insulin pen dropdown.

**Čas a souběh:** Pořadí kopíruje načtený pen list.

<a id="symbol-235fdd2b7d6912c9"></a>

## _SupplyFormState.build.@onSelectionChanged:2

`SYMBOL-235fdd2b7d6912c9` · callback · zdrojové řádky 766–775

```dart
(s)
```

Stabilní role: `supplies.ui.form.insulin-type.choose`.

**Účel:** Zahájí změnu typu inzulínové zásoby.

**Vstupy:** Set\<String> s.

**Výstup:** void ze setState.

**Postup:** Vnitřní callback typ nastaví a případně smaže nepříslušný název.

**Vedlejší účinky:** UI změna.

**Chyby a meze:** Nemá empty set guard a nepřenastaví objem plné náplně.

**Volající a návaznosti:** Rapid/long SegmentedButton.

**Čas a souběh:** Zvolený penId se tím automaticky nevymaže a nejde o změnu fyzického pera.

<a id="symbol-a48a6db3f178379d"></a>

## _SupplyFormState.build.@onSelectionChanged:2.@setState:1

`SYMBOL-a48a6db3f178379d` · callback · zdrojové řádky 766–775

```dart
()
```

Stabilní role: `supplies.ui.form.insulin-type.commit`.

**Účel:** Přenastaví typ a odstraní název mimo nový seznam.

**Vstupy:** Set s, aktuální insulinName.

**Výstup:** void.

**Postup:** type=s.first; vybere long/rapid pevný seznam; nenull název mimo něj nastaví null.

**Vedlejší účinky:** UI fields.

**Chyby a meze:** Starý custom label se při přepnutí typu může ztratit, přestože _insulinNameOptions jinak umí zachovat legacy.

**Volající a návaznosti:** Type choose outer callback.

**Čas a souběh:** Neobnovuje defaults nebo _loadContext po typu, jen změní dvě fields.

<a id="symbol-57280d06a4e29094"></a>

## _SupplyFormState.build.@map:3

`SYMBOL-57280d06a4e29094` · callback · zdrojové řádky 787–790

```dart
(n)
```

Stabilní role: `supplies.ui.form.insulin-name-option`.

**Účel:** Vykreslí volbu názvu inzulínu.

**Vstupy:** String n z _insulinNameOptions.

**Výstup:** DropdownMenuItem(value:n, Text n).

**Postup:** Přímý label s ellipsis.

**Vedlejší účinky:** Jen widget.

**Chyby a meze:** Může zahrnout zachovaný starý custom label; nedokládá dostupnost konkrétního produktu.

**Volající a návaznosti:** Insulin name dropdown items.

**Čas a souběh:** Pořadí pevný seznam s případným old label na indexu 0.

<a id="symbol-0dac97030117476a"></a>

## _SupplyFormState.build.@onChanged:2

`SYMBOL-0dac97030117476a` · callback · zdrojové řádky 792–792

```dart
(v)
```

Stabilní role: `supplies.ui.form.insulin-name.choose`.

**Účel:** Předá vybraný název do setState.

**Vstupy:** String? v.

**Výstup:** void ze setState.

**Postup:** Vnitřní callback přiřadí insulinName=v.

**Vedlejší účinky:** UI výběr.

**Chyby a meze:** Nenastaví penId, objem ani typ podle jména.

**Volající a návaznosti:** Insulin name dropdown onChanged.

**Čas a souběh:** Není serverový zápis nebo léčebné rozhodnutí.

<a id="symbol-e1a4db5d24e10e58"></a>

## _SupplyFormState.build.@onChanged:2.@setState:1

`SYMBOL-e1a4db5d24e10e58` · callback · zdrojové řádky 792–792

```dart
()
```

Stabilní role: `supplies.ui.form.insulin-name.commit`.

**Účel:** Přiřadí aktuální název inzulínové zásoby.

**Vstupy:** String? v.

**Výstup:** void; insulinName=v.

**Postup:** Přímé přiřazení.

**Vedlejší účinky:** Lokální field.

**Chyby a meze:** Null musí později řešit validator; nemá fallback jména při tomto zápisu.

**Volající a návaznosti:** Name choose setState.

**Čas a souběh:** Synchronní lokální volba.

<a id="symbol-0571aa5eaf9d655f"></a>

## _SupplyFormState.build.@validator:2

`SYMBOL-0571aa5eaf9d655f` · callback · zdrojové řádky 793–794

```dart
(v)
```

Stabilní role: `supplies.ui.form.insulin-name.validate`.

**Účel:** Vyžaduje neprázdný název inzulínové zásoby.

**Vstupy:** String? v.

**Výstup:** Localized selectInsulin error pro null/empty, jinak null.

**Postup:** Pouhý null/empty test.

**Vedlejší účinky:** Jen validační string.

**Chyby a meze:** Nekontroluje klinickou vhodnost názvu ani serverovou délku labelu 100.

**Volající a návaznosti:** Insulin name FormField.

**Čas a souběh:** Vyhodnocen při Form.validate.

<a id="symbol-1e689bb40476e6e0"></a>

## _SupplyFormState.build.@validator:3

`SYMBOL-1e689bb40476e6e0` · callback · zdrojové řádky 811–815

```dart
(v)
```

Stabilní role: `supplies.ui.form.quantity.validate`.

**Účel:** Kontroluje parsovatelnost a nezápornost množství.

**Vstupy:** String? v.

**Výstup:** Chyba doslova ≥0 pro null parse nebo n<0, jinak null.

**Postup:** Comma→dot, double.tryParse; jedno n<0 porovnání.

**Vedlejší účinky:** Bez uložení.

**Chyby a meze:** Neověřuje finite ani horní serverovou mez 10000. Param a threshold stejné validátory nemají.

**Volající a návaznosti:** Quantity TextFormField.

**Čas a souběh:** Synchronní validace; input formatter je samostatný znakový filtr.

<a id="symbol-ae027058ee422da7"></a>

## _SupplyFormState.build.@onPressed:1

`SYMBOL-ae027058ee422da7` · callback · zdrojové řádky 854–854

```dart
()
```

Stabilní role: `supplies.ui.form.cancel`.

**Účel:** Zavře create/edit formulář bez mapy.

**Vstupy:** Context sheetu.

**Výstup:** void Navigator.pop().

**Postup:** Route vrátí null.

**Vedlejší účinky:** Navigace.

**Chyby a meze:** Parent při fieldsnull nic neodešle; nejde o rollback již jiné probíhající mutation.

**Volající a návaznosti:** Cancel formuláře.

**Čas a souběh:** Synchronní navigace, rozběhlý loadContext Future se nezruší.

<a id="symbol-c54ff90310fa84a7"></a>

## _RestockDialog

`SYMBOL-c54ff90310fa84a7` · class · zdrojové řádky 875–882

```dart
class _RestockDialog
```

**Účel:** Získá množství doplněných kusů nebo per.

**Vstupy:** Bez parametrů; vlastní controller start 1.

**Výstup:** StatefulWidget vracející double? přes route.

**Postup:** CreateState založí text 1; dialog vrátí parsované double nebo null, které parent teprve filtruje před restock requestem.

**Vedlejší účinky:** Není serverový restock; jen UI pro text.

**Chyby a meze:** Nemá ID zásoby ani klíč operace; neparsovatelný vstup dialog zavře stejně jako null výsledek, bez vysvětlujícího řádku.

**Volající a návaznosti:** Page._restock builder.

**Čas a souběh:** Cancel i neparsovatelný text mohou skončit null; caller teprve kontroluje kladnost.

<a id="symbol-e4caf1f589bd3dae"></a>

## _RestockDialog.new

`SYMBOL-e4caf1f589bd3dae` · constructor · zdrojové řádky 878–878

```dart
const _RestockDialog()
```

**Účel:** Vytvoří dialog pro množství jediného doplnění.

**Vstupy:** Bez argumentů; ID zásoby zůstává v parent _restock.

**Výstup:** Const _RestockDialog.

**Postup:** Prázdný konstruktor StatefulWidget; createState následně založí controller s textem 1.

**Vedlejší účinky:** Nezaloží klíč operace ani HTTP request.

**Chyby a meze:** Bez validačních podmínek v konstruktoru; null nebo nekladný route výsledek řeší parent po zavření.

**Volající a návaznosti:** _SuppliesPageState._restock showDialog builder.

**Čas a souběh:** Synchronní vytvoření; výsledek dialogu se čeká asynchronně a až poté parent kontroluje mounted.

<a id="symbol-dde28d113bbfd2c3"></a>

## _RestockDialog.createState

`SYMBOL-dde28d113bbfd2c3` · method · zdrojové řádky 880–881

```dart
@override
  State<_RestockDialog> createState()
```

**Účel:** Vytvoří stav dialogu doplnění.

**Vstupy:** Widget instance.

**Výstup:** Nový _RestockDialogState a controller s default 1.

**Postup:** Přímá konstrukce.

**Vedlejší účinky:** Pouze UI objekty.

**Chyby a meze:** Nevytváří operation key aniHTTP.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Klíč vytvoří až parent po návratu kladného množství.

<a id="symbol-4ba010722a2dbe38"></a>

## _RestockDialogState

`SYMBOL-4ba010722a2dbe38` · class · zdrojové řádky 884–925

```dart
class _RestockDialogState
```

**Účel:** Drží text množství pro restock modal.

**Vstupy:** TextEditingController(text:1), context, l10n.

**Výstup:** AlertDialog; raw double? výsledek.

**Postup:** Build nabídne cancel nebo náhradu čárky tečkou s double.tryParse a pop; dispose uvolní jediný controller.

**Vedlejší účinky:** Dispose controlleru; Save jen parse a pop, žádný HTTP.

**Chyby a meze:** Neověřuje finite ani serverový limit; null/<=0 filtr řeší parent a zadání nezpůsobí lokální množstevní změnu.

**Volající a návaznosti:** _RestockDialog.createState.

**Čas a souběh:** Nemá vlastní chybový řádek, finite/max10000 guard nebo busy; serverovou smlouvu řeší až pozdější request.

<a id="symbol-5062b6a97d6afd93"></a>

## _RestockDialogState.dispose

`SYMBOL-5062b6a97d6afd93` · method · zdrojové řádky 887–891

```dart
@override
  void dispose()
```

**Účel:** Uvolní textový controller doplnění.

**Vstupy:** _ctrl.

**Výstup:** void.

**Postup:** Controller dispose, potom super.

**Vedlejší účinky:** UIcleanup.

**Chyby a meze:** Neruší server mutation již spuštěnou parentem.

**Volající a návaznosti:** Flutter lifecycle.

**Čas a souběh:** Navrácený double nenízávislý na controlleru.

<a id="symbol-fe46ad35a9011736"></a>

## _RestockDialogState.build

`SYMBOL-fe46ad35a9011736` · method · zdrojové řádky 893–924

```dart
@override
  Widget build(BuildContext context)
```

**Účel:** Získá raw množství doplnění bez vlastní validační chyby.

**Vstupy:** context, l10n, controller 1.

**Výstup:** AlertDialog sčíselným TextField aCancel/Confirm.

**Postup:** Digits/comma/dot filter; Cancel používá Material lokalizaci a pop null; Confirm použije double.tryParse textu a pop(v).

**Vedlejší účinky:** Pouze route výsledek, žádný server write.

**Chyby a meze:** Neplatný text vrátí null a dialog se zavře; nekladné volby odfiltruje parent, maximum 10000 není UI guard.

**Volající a návaznosti:** Flutterbuild.

**Čas a souběh:** Dialog vrací množství, parentjej+operationkey zachytí pro stejné retry.

<a id="symbol-6001a2bb87b4e83e"></a>

## _RestockDialogState.build.@onPressed:1

`SYMBOL-6001a2bb87b4e83e` · callback · zdrojové řádky 912–912

```dart
()
```

Stabilní role: `supplies.ui.restock.cancel`.

**Účel:** Zavře množstevní dialog bez doplnění.

**Vstupy:** Context.

**Výstup:** void Navigator.pop().

**Postup:** Vrátí null; parent _restock return.

**Vedlejší účinky:** Navigace.

**Chyby a meze:** Žádný serverový request touto cestou.

**Volající a návaznosti:** Cancel dialogu.

**Čas a souběh:** Synchronní.

<a id="symbol-22d6149bbc386727"></a>

## _RestockDialogState.build.@onPressed:2

`SYMBOL-22d6149bbc386727` · callback · zdrojové řádky 916–919

```dart
()
```

Stabilní role: `supplies.ui.restock.return-parsed-amount`.

**Účel:** Vrátí parsované množství i bez validační zprávy.

**Vstupy:** _ctrl.text a context.

**Výstup:** void s route double? výsledkem.

**Postup:** Comma→dot, double.tryParse, pak Navigator.pop(v).

**Vedlejší účinky:** Navigace; server bude až v parentu.

**Chyby a meze:** Null při invalid zavře dialog; <=0 odfiltruje parent; není finite/max10000 guard v této closure.

**Volající a návaznosti:** Confirm restock.

**Čas a souběh:** Nehledá nový klíč; parent jej vytvoří až po výsledku a mounted kontrole.
