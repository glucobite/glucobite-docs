# Reference mobilních testů U12: služby a kontrolory

[Reference](../README.md) · [Výklad testů a mezí](../../vyvoj/testy-mobilu-u12-jadro.md)

76 významových karet čtyř celých modulů. Statický přezkum; původní Flutter sady nebyly při tvorbě dokumentace spuštěny. Rozbor kontroloru pragmy neprokazuje AOT ani skutečné vyvolání nativního callbacku.

## Modul `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart`

<a id="symbol-422f269f037d9c33"></a>
### `_bgBlok`

**ID:** `SYMBOL-422f269f037d9c33` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:7`

```dart
String _bgBlok()
```

Vybere zdrojovou oblast post-meal průchodu na pozadí.

**Vstupy, výsledek, účinky a meze:** Ověří existenci souboru relativně k mobile, načte text, najde první pending a pozdější post-meal drain error. Expect kontroluje indexy, vrací substring mezi nimi. Zahrnuje i ACK; nejde o AST analýzu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-cc4ddfb997c3b7e4"></a>
### `main`

**ID:** `SYMBOL-cc4ddfb997c3b7e4` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:28`

```dart
void main()
```

Zaregistruje čtyři scénáře opožděné a čerstvé post-meal zprávy.

**Vstupy, výsledek, účinky a meze:** Bez setup/teardown; první používá čisté funkce, další čtou zdroj. Aktuální čtvrtý test již odpovídá D1, nepožaduje starý čerstvý kanál cgm_foreground. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-825786cd19fa2aa1"></a>
### `main.@test:1`

**ID:** `SYMBOL-825786cd19fa2aa1` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:29`

```dart
()
```

Požaduje historický text pro zprávu po dvanácti hodinách.

**Vstupy, výsledek, účinky a meze:** Pevná místní večeře 24.9.19:00 a ráno 25.9.7:00; isStale true, renderer hypo 3,1mmol/L isStale true a tělo neobsahuje Snězte. Nekontroluje všechna slova ani přesnou3h15min hranici. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-6615e2e2b46d9008"></a>
### `main.@test:2`

**ID:** `SYMBOL-6615e2e2b46d9008` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:50`

```dart
()
```

Hlídá zdrojové použití společného pravidla stáří v pozadí.

**Vstupy, výsledek, účinky a meze:** V _bgBlok vyžaduje volání NotificationService.isPostMealAlertStale a raw meal_timestamp. Nevynucuje počet volání ani úplné datové propojení. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-8cb832157c8f88f4"></a>
### `main.@test:3`

**ID:** `SYMBOL-8cb832157c8f88f4` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:58`

```dart
()
```

Hlídá přítomnost tichého opožděného kanálu a rendereru.

**Vstupy, výsledek, účinky a meze:** Požaduje podřetězce post_meal_late, Importance.low, playSound false a buildPostMealAlertText. Tyto texty nejsou zkouškou skutečných vibrací, doručení nebo pořadí větví. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-f3668b0ea5cbc2fc"></a>
### `main.@test:4`

**ID:** `SYMBOL-f3668b0ea5cbc2fc` · **Umístění:** `mobile/test/core/services/bg_post_meal_stari_2026_09_25_test.dart:70`

```dart
()
```

Chrání současný výběr kanálu pro čerstvou zprávu na pozadí.

**Vstupy, výsledek, účinky a meze:** Odmítá doslovné channelId:cgm_foreground, vyžaduje kanal:postMealKanal(level) a else if(shouldShow). Změna testu je sladění s D1; neprokazuje Android chování již vytvořeného kanálu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

## Modul `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart`

<a id="symbol-07364a505e6c1f1b"></a>
### `main`

**ID:** `SYMBOL-07364a505e6c1f1b` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:27`

```dart
void main()
```

Připraví pevný čas a tři skupiny testů textů CGM.

**Vstupy, výsledek, účinky a meze:** Použije místní 17.10.2026 21:40, helper pred a skupiny nedávnosti, pruhu a notifikace. Některé případy volají čisté funkce, jiné pouze hledají text ve zdroji. Neprovádí alarmovou smyčku. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-5922f33e64f4142c"></a>
### `main.pred`

**ID:** `SYMBOL-5922f33e64f4142c` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:29`

```dart
int pred(Duration d)
```

Převede odstup od pevného času na epochové milisekundy.

**Vstupy, výsledek, účinky a meze:** Odečte Duration od zachyceného ted a vrací millisecondsSinceEpoch. Bez skutečných hodin, dat nebo preference. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-9414d5a1dbef7ae2"></a>
### `main.@group:1`

**ID:** `SYMBOL-9414d5a1dbef7ae2` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:31`

```dart
()
```

Zaregistruje příklady nedávnosti a výběru novějšího času.

**Vstupy, výsledek, účinky a meze:** Tři testy pomocných funkcí, bez pluginu, DB nebo telefonu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-cfbb6287b275ab75"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-cfbb6287b275ab75` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:32`

```dart
()
```

Přijímá příklady CGM před pěti a29minutami.

**Vstupy, výsledek, účinky a meze:** Oba časy mají vrátit true. Nekontroluje přímo rovnost 30min ani zpoždění skutečného WorkManageru. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-3e819941ba4172ca"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-3e819941ba4172ca` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:50`

```dart
()
```

Odmítá chybějící, nulový,31min starý a hodinu budoucí čas.

**Vstupy, výsledek, účinky a meze:** Čtyři explicitní příklady maNedavnaCgmData vracejí false. Nepokrývá přesnou toleranci pěti minut do budoucnosti. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-28dc38c3ec53384e"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-28dc38c3ec53384e` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:70`

```dart
()
```

Porovnává volbu novější kladné značky.

**Vstupy, výsledek, účinky a meze:** Případy null/null,5/null,null/7,5/7 a0/−1 mají dát null,5,7,7,null. Nezkouší souběh platného času s nepřípustně budoucím maximem. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-7ba3ce619cf34a55"></a>
### `main.@group:2`

**ID:** `SYMBOL-7ba3ce619cf34a55` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:79`

```dart
()
```

Zaregistruje text a zdrojové zapojení pruhu bez senzoru.

**Vstupy, výsledek, účinky a meze:** Dva testy rendereru a jeden test textových vazeb DashboardBloc; bez vykreslení widgetu nebo oprávnění. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-af449f52160f4e2e"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-af449f52160f4e2e` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:81`

```dart
()
```

Požaduje informační text při příznaku nedávných dat.

**Vstupy, výsledek, účinky a meze:** Renderer s Libre ani Dexcom a nedavnaData true nesmí obsahovat nefungují, má obsahovat jen ze serveru, alarmy se počítají z nich a cestu Menu → Senzor (test od commitu `9b636bf08`, 13. 11. 2026; dřív Nastavení → Senzory); klasifikátor pruhu true. Tvrzení textu samo neprokazuje alarmovou cestu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-8b6677c75f407e90"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-8b6677c75f407e90` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:91`

```dart
()
```

Požaduje přesný varovný text bez nedávných dat.

**Vstupy, výsledek, účinky a meze:** S false porovná celé české znění (od commitu `9b636bf08` končí „Přihlaste se: Menu → Senzor“) a klasifikátor musí dát false. Neověřuje, zda je skutečně zdroj odpojen nebo zda jsou systémová oznámení povolena. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-fa82193c7c8f73f5"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-fa82193c7c8f73f5` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:104`

```dart
()
```

Hlídá přechod DashboardBloc na společné textové helpery.

**Vstupy, výsledek, účinky a meze:** Hledá textPruhuBezSenzoru,maNedavnaCgmData a prefLastReadingTsKey; odmítá konkrétní fragment starého literálu. Bez AST, bez pořadí permission/monitoring kontrol. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-f746b78e01fdb943"></a>
### `main.@group:3`

**ID:** `SYMBOL-f746b78e01fdb943` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:115`

```dart
()
```

Zaregistruje text oznámení odpojeného senzoru a prioritu tokenu.

**Vstupy, výsledek, účinky a meze:** Tři přímé volby textu a jedna zdrojová kontrola; ID41 není v těchto případech skutečně odesláno. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-cbbd9f79c648a7d5"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-cbbd9f79c648a7d5` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:117`

```dart
()
```

Požaduje informativní oznámení při čtyři minuty starém měření.

**Vstupy, výsledek, účinky a meze:** Reset/login/token stavy null, kontroluje konkrétní titulek, absenci nefungují a zmínku serveru. Neprovádí show nebo cooldown. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-5c8c75c5ca4085d4"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-5c8c75c5ca4085d4` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:131`

```dart
()
```

Požaduje původní varovné znění při tři hodiny starém měření.

**Vstupy, výsledek, účinky a meze:** Ostatní stavy null a přesná rovnost body s českým textem: zdroje „Libre, Dexcom ani Syai“ (od `5240b2ef4`) a výzva „Přihlaste se: Menu → Senzor.“ (od commitu `9b636bf08`); titulek nebo kanál se zde neověřuje. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-cea6c3dc65332268"></a>
### `main.@group:3.@test:3`

**ID:** `SYMBOL-cea6c3dc65332268` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:149`

```dart
()
```

Dává textu chybějícího backend tokenu přednost i s nedávným bodem.

**Vstupy, výsledek, účinky a meze:** tokenUnavailableAt1 a no_backend_token při minutovém CGM; přesný titulek a body obsahuje NEFUNGUJÍ. Číslo 1 je syntetický příznak, ne skutečná časová kontrola oprávnění. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-ebcf58ad9c7c9759"></a>
### `main.@group:3.@test:4`

**ID:** `SYMBOL-ebcf58ad9c7c9759` · **Umístění:** `mobile/test/core/services/u12_b2_bez_senzoru_pravdive_2026_10_18_test.dart:164`

```dart
()
```

Hlídá textové předání času a kanálu oznámení.

**Vstupy, výsledek, účinky a meze:** Hledá přesný zápis čtení _prefKeyLastReadingTimestamp a fragment signalLostChannel/title notice. Neprokazuje nezměněnost celé alarmové logiky nebo správnost všech call sites. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

## Modul `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart`

<a id="symbol-b418a4abc5a4fa5f"></a>
### `_Server`

**ID:** `SYMBOL-b418a4abc5a4fa5f` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:30`

```dart
class _Server
```

Napodobí HTTP transport Oura klienta připraveným statusem a JSON.

**Vstupy, výsledek, účinky a meze:** HttpClientAdapter uchovává kod,telo a seznam method/path. Nejde o skutečný server, neověřuje token, síť ani zrušení požadavku. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-2c9198b0c9a914ed"></a>
### `_Server.new`

**ID:** `SYMBOL-2c9198b0c9a914ed` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:32`

```dart
_Server(this.kod, [this.telo = const <String, dynamic>{}])
```

Nastaví odpověď náhradního transportu.

**Vstupy, výsledek, účinky a meze:** Kod povinný, telo default prázdný const map; hodnoty uloží přímo, seznam cest je nově prázdný. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-8cf58e83a1e3eb3d"></a>
### `_Server.fetch`

**ID:** `SYMBOL-8cf58e83a1e3eb3d` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:37`

```dart
Future<ResponseBody> fetch(
    RequestOptions options,
    Stream<Uint8List>? requestStream,
    Future<void>? cancelFuture,
  )
```

Zaznamená metodu/cestu a vrátí JSON ResponseBody.

**Vstupy, výsledek, účinky a meze:** RequestOptions používá jen pro method/path; requestStream/cancelFuture ignoruje. jsonEncode těla, zadaný status a JSON content-type. Bez validace požadavku nebo reálného timeoutu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-4012c13f1a4d92ed"></a>
### `_Server.close`

**ID:** `SYMBOL-4012c13f1a4d92ed` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:53`

```dart
void close({bool force = false})
```

Poskytne nečinné ukončení adaptéru.

**Vstupy, výsledek, účinky a meze:** force ignoruje; nic nezavírá ani nemaže. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-290d030166033dfa"></a>
### `_klient`

**ID:** `SYMBOL-290d030166033dfa` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:57`

```dart
OuraApiClient _klient(_Server s)
```

Sestaví OuraApiClient nad Dio s dodaným adaptérem.

**Vstupy, výsledek, účinky a meze:** Nové Dio dostane httpClientAdapter=s. Nezapojí skutečný přihlašovací interceptor aplikace. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-1d328c556f8bbfe1"></a>
### `_FakeOura`

**ID:** `SYMBOL-1d328c556f8bbfe1` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:60`

```dart
class _FakeOura
```

Dodává koordinátoru posloupnost výsledků a počítá pokusy.

**Vstupy, výsledek, účinky a meze:** Implementuje jen syncIfStale, ostatní volání spadnou přes noSuchMethod. Seznam může obsahovat OuraSyncResult,null nebo Exception. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-85413608af9efa94"></a>
### `_FakeOura.new`

**ID:** `SYMBOL-85413608af9efa94` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:62`

```dart
_FakeOura(this.vysledky)
```

Uloží scénářovou posloupnost Oury.

**Vstupy, výsledek, účinky a meze:** Vysledky přejme přímo, volani 0. Neověří neprázdnost nebo typ každé položky. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-d941beb6bbf757db"></a>
### `_FakeOura.syncIfStale`

**ID:** `SYMBOL-d941beb6bbf757db` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:66`

```dart
Future<OuraSyncResult?> syncIfStale()
```

Vrátí další scénářový výsledek, poté opakuje poslední.

**Vstupy, výsledek, účinky a meze:** Index min(volani,length−1), pak volani+1. Exception vyhodí, ostatní přetypuje na nullable OuraSyncResult. Prázdný list vede k RangeError, chybný jiný typ k typové chybě; nejde o skutečný API klient. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-623e308dcf442ef7"></a>
### `_FakeOura.noSuchMethod`

**ID:** `SYMBOL-623e308dcf442ef7` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:74`

```dart
dynamic noSuchMethod(Invocation invocation)
```

Ponechá nepodporovaná API volání standardní chybě.

**Vstupy, výsledek, účinky a meze:** Deleguje Invocation na super.noSuchMethod; není univerzálním úspěšným mockem. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-19752feeed3e9411"></a>
### `main`

**ID:** `SYMBOL-19752feeed3e9411` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:78`

```dart
void main()
```

Zaregistruje testy transportu, koordinátoru a zdrojového zapojení Oury.

**Vstupy, výsledek, účinky a meze:** Tři skupiny, bez globálního setup/teardown cache v tomto souboru. Zkoušky používají náhradní transport nebo přímo připravené výsledky; poslední dvě čtou Dart zdroje. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-0934e5e382451b75"></a>
### `main.@group:1`

**ID:** `SYMBOL-0934e5e382451b75` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:79`

```dart
()
```

Zaregistruje čtyři testy klientského kontraktu syncIfStale.

**Vstupy, výsledek, účinky a meze:** Skutečný Dio používá fake transport; nevolá běžící backend. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-dfdb4caa81d0e145"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-dfdb4caa81d0e145` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:80`

```dart
()
```

Požaduje POST na správnou cestu a rozpoznání completed.

**Vstupy, výsledek, účinky a meze:** Adaptér 200 s completed/sleep1/readiness1; přesná jedna cesta POST/api/v1/oura/sync-if-stale, nenull výsledek, status completed a stahlNovaData true. Neprokazuje nové fyziologické měření. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-0bc843b46d802af4"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-0bc843b46d802af4` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:93`

```dart
()
```

Odlišuje výsledky vyžadující obnovu od ostatních stavů.

**Vstupy, výsledek, účinky a meze:** Fresh,not_connected,error/token_invalid a skipped mají stahlNovaData false; partial true. Čas fresh je součástí vstupu, test neověřuje jeho uchování v modelu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-542160417ebd272e"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-542160417ebd272e` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:109`

```dart
()
```

Požaduje tichý návrat null pro starší backend 404.

**Vstupy, výsledek, účinky a meze:** Fake 404 s detail Not Found; neřeší všechny nekompatibilní tvary odpovědi nebo proxy chyby. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-82a1cf2f1957d2fb"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-82a1cf2f1957d2fb` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:116`

```dart
()
```

Požaduje propagaci jiné HTTP chyby.

**Vstupy, výsledek, účinky a meze:** Fake 500 musí způsobit DioException do expectLater. Nekontroluje přesné tělo ani zacházení následného koordinátoru v tomto případu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-d363faf7223efa94"></a>
### `main.@group:2`

**ID:** `SYMBOL-d363faf7223efa94` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:124`

```dart
()
```

Zaregistruje časovou brzdu, invalidaci cache a změnu účtu.

**Vstupy, výsledek, účinky a meze:** Čtyři testy koordinátoru s explicitním clock/generací a připravenými výsledky. Nekryjí dokončení starého požadavku po změně generace ani souběh inflight. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-676a6344cb8a3a03"></a>
### `main.@group:2.@test:1`

**ID:** `SYMBOL-676a6344cb8a3a03` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:125`

```dart
()
```

Požaduje druhý pokus přesně po deseti minutách.

**Vstupy, výsledek, účinky a meze:** Pevné 9:00, návrat fresh; první pokus, za 9min znovu stále 1, za další 1min počet 2. Clock je injektovaný, skutečné čekání neprobíhá. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-cdd398a0507494ca"></a>
### `main.@group:2.@test:1.@hodiny:1`

**ID:** `SYMBOL-cdd398a0507494ca` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:132`

```dart
()
```

Vrátí měnitelný testový čas brzdy.

**Vstupy, výsledek, účinky a meze:** Zachycené ted se posouvá pouze v testu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-0865653fc661efe9"></a>
### `main.@group:2.@test:1.@generaceUctu:1`

**ID:** `SYMBOL-0865653fc661efe9` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:133`

```dart
()
```

Udrží stejnou generaci v časovém scénáři.

**Vstupy, výsledek, účinky a meze:** Vždy vrací 1, nečte skutečný účet. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-59db064462f54b4f"></a>
### `main.@group:2.@test:2`

**ID:** `SYMBOL-59db064462f54b4f` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:144`

```dart
()
```

Požaduje obnovu odznaku a invalidaci cache po completed.

**Vstupy, výsledek, účinky a meze:** Dvě čtení stejného klíče oura:latest při TTL90s mají dát 1, po naPopredi s completed listener 1 a nové čtení 2. Test pokrývá tento klíč, nikoli automaticky všechny tři cache a vykreslení odznaků. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-4201a99c225083c0"></a>
### `main.@group:2.@test:2.nacti`

**ID:** `SYMBOL-4201a99c225083c0` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:146`

```dart
Future<int> nacti()
```

Načte syntetické číslo přes původní TTL cache.

**Vstupy, výsledek, účinky a meze:** Klíč oura:latest,90s, producer zvýší stahovani. Vrací Future\<int>, žádná síť. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-c80c7cfd618b71e5"></a>
### `main.@group:2.@test:2.nacti.@run:1`

**ID:** `SYMBOL-c80c7cfd618b71e5` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:147`

```dart
()
```

Vytvoří další hodnotu při cache miss.

**Vstupy, výsledek, účinky a meze:** Zvýší stahovani a vrátí jej; je to měřítko počtu spuštění producenta. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-a6c316dbbee77893"></a>
### `main.@group:2.@test:2.@generaceUctu:1`

**ID:** `SYMBOL-a6c316dbbee77893` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:157`

```dart
()
```

Udrží účet při ověřování cache.

**Vstupy, výsledek, účinky a meze:** Vždy 1. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-1d1e67c91c9e1350"></a>
### `main.@group:2.@test:2.@addListener:1`

**ID:** `SYMBOL-1d1e67c91c9e1350` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:159`

```dart
()
```

Započte signalizovanou obnovu odznaku.

**Vstupy, výsledek, účinky a meze:** obnov++ v zachyceném testovém stavu, neprovádí UI reload. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-bfac87ae40b70394"></a>
### `main.@group:2.@test:3`

**ID:** `SYMBOL-bfac87ae40b70394` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:167`

```dart
()
```

Požaduje potlačení obnovy pro fresh,nepřipojení,null a výjimku.

**Vstupy, výsledek, účinky a meze:** Pro každý scénář vytvoří nový koordinátor, zavolání nesmí vyhodit a listener počet 0. Null zde zastupuje předchozí převod 404, neprobíhá nové HTTP. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-e224d395541a81b5"></a>
### `main.@group:2.@test:3.@generaceUctu:1`

**ID:** `SYMBOL-e224d395541a81b5` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:176`

```dart
()
```

Udrží účet u neúspěšných výsledků.

**Vstupy, výsledek, účinky a meze:** Vždy 1 pro každou novou instanci. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-81918190d1e1cfe4"></a>
### `main.@group:2.@test:3.@addListener:1`

**ID:** `SYMBOL-81918190d1e1cfe4` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:179`

```dart
()
```

Zachytí nežádoucí signál obnovy.

**Vstupy, výsledek, účinky a meze:** Zvýší obnov; test pak požaduje 0. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-a9ee71cb145a25eb"></a>
### `main.@group:2.@test:4`

**ID:** `SYMBOL-a9ee71cb145a25eb` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:185`

```dart
()
```

Požaduje zrušení časové brzdy po změně generace účtu.

**Vstupy, výsledek, účinky a meze:** Pevný stejný čas, gen1→2, dva po sobě dokončené pokusy mají api.volani2. Neověřuje průběžné přepnutí u nedokončeného požadavku. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-2c0860b4a1055b89"></a>
### `main.@group:2.@test:4.@hodiny:1`

**ID:** `SYMBOL-2c0860b4a1055b89` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:190`

```dart
()
```

Zafixuje stejný čas pro přepnutí generace.

**Vstupy, výsledek, účinky a meze:** Vrací místní 18.10.2026 9:00 bez běhu hodin. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-d604d0b10daf367a"></a>
### `main.@group:2.@test:4.@generaceUctu:1`

**ID:** `SYMBOL-d604d0b10daf367a` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:191`

```dart
()
```

Vrátí měnitelnou testovou generaci.

**Vstupy, výsledek, účinky a meze:** Zachycené gen se změní 1→2; žádné skutečné přihlášení. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-51e22839fae5f17b"></a>
### `main.@group:3`

**ID:** `SYMBOL-51e22839fae5f17b` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:200`

```dart
()
```

Zaregistruje textové kontroly zapojení jen do popředí.

**Vstupy, výsledek, účinky a meze:** Čtení DashboardPage a BackgroundCgmService bez spuštění jejich lifecycle. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-6c8c83dc5ef96feb"></a>
### `main.@group:3.@test:1`

**ID:** `SYMBOL-6c8c83dc5ef96feb` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:201`

```dart
()
```

Hlídá dvě volání koordinátoru a tři posluchače obnovy ve zdroji.

**Vstupy, výsledek, účinky a meze:** Počítá přesný unawaited fragment 2, volání po textu resumed a listener _load3. Není syntaktický důkaz scope, skutečného startu či odstranění posluchačů při dispose. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-12d9366cf7a93c78"></a>
### `main.@group:3.@test:2`

**ID:** `SYMBOL-12d9366cf7a93c78` · **Umístění:** `mobile/test/core/services/u12_oura_sync_pri_otevreni_2026_10_18_test.dart:227`

```dart
()
```

Hlídá absenci tří přímých odkazů na foreground Oura v pozadí.

**Vstupy, výsledek, účinky a meze:** Background zdroj nesmí obsahovat OuraForegroundSync,syncIfStale,sync-if-stale. Nezkouší každý možný tranzitivní síťový přenos. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

## Modul `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart`

<a id="symbol-3b2e181599abe64e"></a>
### `_Registrace`

**ID:** `SYMBOL-3b2e181599abe64e` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:38`

```dart
class _Registrace
```

Přenáší nalezené místo registrace nativního callbacku.

**Vstupy, výsledek, účinky a meze:** Final soubor,druh,vyraz; textový popis používá kontrolor. Neověřuje, že registrace skutečně proběhne. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-f8edad95a5379603"></a>
### `_Registrace.new`

**ID:** `SYMBOL-f8edad95a5379603` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:40`

```dart
_Registrace(this.soubor, this.druh, this.vyraz)
```

Uloží tři části nalezené registrace.

**Vstupy, výsledek, účinky a meze:** Bez normalizace nebo validace souboru/výrazu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-2b497925e453c95c"></a>
### `_Registrace.toString`

**ID:** `SYMBOL-2b497925e453c95c` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:44`

```dart
String toString()
```

Sestaví popis registrace pro testové chyby.

**Vstupy, výsledek, účinky a meze:** Vrací soubor:druh vyraz, bez I/O. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-b3b7caa01c45deb6"></a>
### `_Definice`

**ID:** `SYMBOL-b3b7caa01c45deb6` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:48`

```dart
class _Definice
```

Přenáší textově odhadnutou deklaraci callbacku.

**Vstupy, výsledek, účinky a meze:** Final soubor,nazev,staticka,maPragmu,trida,tridaMaPragmu. Není uzlem Dart AST ani výsledkem kompilátoru. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-945f8b9f7c362927"></a>
### `_Definice.new`

**ID:** `SYMBOL-945f8b9f7c362927` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:50`

```dart
_Definice({
    required this.soubor,
    required this.nazev,
    required this.staticka,
    required this.maPragmu,
    required this.trida,
    required this.tridaMaPragmu,
  })
```

Uloží metadata odhadnuté deklarace.

**Vstupy, výsledek, účinky a meze:** Všechny pojmenované parametry povinné, trida nullable. Nekontroluje konzistenci top-level/static. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-86fd53d94c548244"></a>
### `_zdroje`

**ID:** `SYMBOL-86fd53d94c548244` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:66`

```dart
Map<String, String> _zdroje()
```

Načte Dart soubory lib pro textovou kontrolu.

**Vstupy, výsledek, účinky a meze:** Rekurzivní Directory(lib).listSync, pouze File s.dart, vynechá.g.dart a cesty l10n/app_localizations. Normalizuje zpětná lomítka a čte text do mapy. Chyby IO propagují, pracovní adresář má být mobile; nezapisuje. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-afcbd33c61702f26"></a>
### `_najdiRegistrace`

**ID:** `SYMBOL-afcbd33c61702f26` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:88`

```dart
List<_Registrace> _najdiRegistrace(Map<String, String> zdroje)
```

Hledá známé zápisy nativních callbacků regulárními výrazy.

**Vstupy, výsledek, účinky a meze:** Nad celými texty vyhledá pojmenované parametry onStart/onForeground/onBackground/onIosBackground/onDidReceiveBackgroundNotificationResponse a Workmanager().initialize. Bere identifikátor nebo některé tvary lambda; filtruje jen omezené řádkové komentáře. Neřeší úplnou syntaxi Dartu, import aliasy nebo všechny dynamické registrace. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-bb87d201bb18f1ee"></a>
### `_najdiRegistrace.vKomentari`

**ID:** `SYMBOL-bb87d201bb18f1ee` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:92`

```dart
bool vKomentari(String src, int offset)
```

Rozpozná řádek začínající komentářem před nalezeným místem.

**Vstupy, výsledek, účinky a meze:** Od posledního newline k offset vezme trimLeft a startsWith//. Neparsuje blokové komentáře, řetězce ani koncové komentáře za kódem. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-a0fc4b90bee376aa"></a>
### `_najdiRegistrace.@forEach:1`

**ID:** `SYMBOL-a0fc4b90bee376aa` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:97`

```dart
(soubor, src)
```

Provede oba regexy nad jedním souborem.

**Vstupy, výsledek, účinky a meze:** Pro každý neodfiltrovaný match přidá _Registrace s trim výrazem; zachová soubor a druh parametru/Workmanager. Neprovádí deduplikaci ani vyhodnocení podmíněné větve. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-7643b90a8c1c3210"></a>
### `_maPragmuNad`

**ID:** `SYMBOL-7643b90a8c1c3210` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:112`

```dart
bool _maPragmuNad(List<String> radky, int index)
```

Hledá přesný zápis pragmy nad řádkem deklarace.

**Vstupy, výsledek, účinky a meze:** Jde vzhůru od index−1, prázdný řádek okamžitě false. Prefix přesné single-quoted pragmy true, jiné anotace a// přeskočí, ostatní kód false. Nepřijme automaticky ekvivalentní jiné uvozovky nebo anotaci oddělenou prázdným řádkem. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-c9f45b7cef3324e6"></a>
### `_najdiDefinice`

**ID:** `SYMBOL-c9f45b7cef3324e6` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:124`

```dart
List<_Definice> _najdiDefinice(Map<String, String> zdroje, String nazev)
```

Najde deklarace daného jména pomocí řádkových regexů.

**Vstupy, výsledek, účinky a meze:** Odhaduje návratový typ a optional static; odsazenou funkci přiřadí nejbližší předchozí neodsazené class hlavičce, ověří pragmy helperem. Nevyhodnocuje závorky a skutečné scope, víceřádkové signatury ani všechny typy. Hledá napříč všemi soubory pouze podle jména. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-77df7da7d0757dc7"></a>
### `_najdiDefinice.@forEach:1`

**ID:** `SYMBOL-77df7da7d0757dc7` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:134`

```dart
(soubor, src)
```

Sestaví metadata všech textových shod v jednom souboru.

**Vstupy, výsledek, účinky a meze:** Rozdělí po newline, u každé shody počítá odsazení, hledá předchozí class a přidá _Definice. Odsazení samo není důkaz metody třídy; hlavička třídy vyžaduje začátek řádku. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-a257c90ba13321a7"></a>
### `_zkontroluj`

**ID:** `SYMBOL-a257c90ba13321a7` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:166`

```dart
List<String> _zkontroluj(_Registrace r, Map<String, String> zdroje)
```

Vyhodnotí požadované pragmy u odhadnutého cíle registrace.

**Vstupy, výsledek, účinky a meze:** Výraz s(,=> nebo{ odmítne jako uzávěr. Jméno bere až za poslední tečkou; žádná shoda je chyba, potom vyhodnotí VŠECHNY nalezené definice tohoto jména. Vyžaduje pragmu funkce a u odhadnuté třídy static i pragmu třídy. Neomezuje podle předané kvalifikace nebo importu; stejná jména mohou vyvolat nadbytečné chyby. Vrací list českých chyb, bez spuštění nativního vstupu. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-672205457f4b5549"></a>
### `main`

**ID:** `SYMBOL-672205457f4b5549` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:196`

```dart
void main()
```

Načte zdroje a registrace a zaregistruje čtyři testy pragmy.

**Vstupy, výsledek, účinky a meze:** Čtení lib proběhne před group/test registrací. Nalezení pragmy je zdrojová pojistka, ne AOT sestavení, nativní callback nebo emulátorová zkouška. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-a7efbefa16006cad"></a>
### `main.@group:1`

**ID:** `SYMBOL-a7efbefa16006cad` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:200`

```dart
()
```

Spojí testy známých registrací a vlastní funkce kontroloru.

**Vstupy, výsledek, účinky a meze:** Čtyři scénáře včetně jednoho syntetického zdroje s chybějící/přidanou pragmou. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-f6e76c25c379de6c"></a>
### `main.@group:1.@test:1`

**ID:** `SYMBOL-f6e76c25c379de6c` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:201`

```dart
()
```

Brání prázdnému průchodu kontroloru bez známých registrací.

**Vstupy, výsledek, účinky a meze:** Množina výrazů musí obsahovat _onStart,cgmWorkmanagerDispatcher,onBackgroundNotificationResponse. Neověřuje úplný očekávaný počet všech registrací. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-d6d13a7f17786f8f"></a>
### `main.@group:1.@test:1.@map:1`

**ID:** `SYMBOL-d6d13a7f17786f8f` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:203`

```dart
(r)
```

Vybere výraz registrace pro pojistnou množinu.

**Vstupy, výsledek, účinky a meze:** Vrací r.vyraz, nevyhodnocuje cílovou funkci. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-44e34737d032452b"></a>
### `main.@group:1.@test:2`

**ID:** `SYMBOL-44e34737d032452b` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:215`

```dart
()
```

Požaduje prázdný seznam chyb pro všechny regexem nalezené callbacky.

**Vstupy, výsledek, účinky a meze:** Projde registrace a spojí _zkontroluj výsledky. Kompletnost závisí na omezeních regexů; nenalezená registrace se nezkontroluje. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-1143dc04acc1b958"></a>
### `main.@group:1.@test:3`

**ID:** `SYMBOL-1143dc04acc1b958` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:222`

```dart
()
```

Požaduje pragmu konkrétní třídy a metody služby CGM.

**Vstupy, výsledek, účinky a meze:** Ve vybraném zdroji najde začátek class BackgroundCgmService a pozdější přesný fragment static void _onStart(ServiceInstance service). Oběma musí předcházet pragma dle textového helperu. Neprovádí spuštění služby. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-b76678411a4cba0e"></a>
### `main.@group:1.@test:3.@indexWhere:1`

**ID:** `SYMBOL-b76678411a4cba0e` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:225`

```dart
(l)
```

Najde přesný řádek deklarace služby CGM.

**Vstupy, výsledek, účinky a meze:** String.startsWith class BackgroundCgmService s koncovou mezerou; změna formátování může shodu odstranit. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-ad24129807f18ae7"></a>
### `main.@group:1.@test:3.@indexWhere:2`

**ID:** `SYMBOL-ad24129807f18ae7` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:230`

```dart
(l)
```

Najde signaturu vstupní metody služby.

**Vstupy, výsledek, účinky a meze:** Contains přesného fragmentu static void _onStart(ServiceInstance service); není parser deklarace. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

<a id="symbol-2b47c45bc34033e0"></a>
### `main.@group:1.@test:4`

**ID:** `SYMBOL-2b47c45bc34033e0` · **Umístění:** `mobile/test/core/u12_entry_point_pragma_2026_10_18_test.dart:236`

```dart
()
```

Zkouší kontrolor na syntetické třídě bez a s pragmou.

**Vstupy, výsledek, účinky a meze:** Sluzba má označenou statickou_start, ale ne třídu: očekává právě jednu chybu obsahující název třídy. Přidání řádku pragmy nad zdroj má vrátit prázdno. Test nezkouší celé spektrum formátování, kvalifikace nebo blokových komentářů. Pouze přezkum původního testového zdroje; tato karta nepředstavuje nový vykonaný Flutter test.

**Souvislosti:** [Rozsah a meze těchto testů](../../vyvoj/testy-mobilu-u12-jadro.md), [CGM texty](../../technika/cgm-pruh-a-oznameni.md) a [Oura](../../technika/oura-synchronizace.md).

