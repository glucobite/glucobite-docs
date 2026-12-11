# Syai: podpora příjmu na zvoleném serveru

[Reference implementace](../README.md) · [Průchod a hranice odesílání](../../technika/syai-server-podpora.md) · [API glykémie](../../api/glucose.md)

Celý modul `syai_server_podpora.dart` byl ručně staticky přečten 29. října 2026. Reference obsahuje deset vlastních logických jednotek a oddělený přehled dvou konstant a tří polí. Síťové volající byly čteny pouze ve vymezených metodách; jejich úplné pokrytí z této stránky neplyne. Žádný import, AST/parser, test, aplikace, databáze, HTTP nebo zařízení nebyly spuštěny.

<a id="symbol-9c240a72a1a78960"></a>
### `SyaiServerPodpora`

**ID:** `SYMBOL-9c240a72a1a78960` · **Druh:** `class` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:35–93`

```dart
class SyaiServerPodpora
```

**Účel:** Obal jednoho uloženého výsledku, zda konkrétní server podporuje příjem Syai.

**Vstupy:** Tři final pole: String origin, bool podporuje a int overenoMs; vše nastavuje konstruktor.

**Výsledek:** Hodnota cache jednoho originu, nikoli seznam všech serverů.

**Postup:** Sdružuje data, časovou platnost, textové kódování a pomocníky předvoleb.

**Účinky:** Samotná konstrukce nečte síť ani předvolby.

**Chyby a meze:** Nemá validaci URL, času nebo klinických dat. final u polí není ověření obsahu.

**Souvislosti:** _bgSyaiServerPodporuje a _bgPushSyai při ukládání odmítnutého zdroje.

**Životní cyklus:** Objekt cache podpory serveru; sám nezapíná přijímač, nezapisuje měření ani neřídí alarmy.

<a id="symbol-552a439cbe4d871c"></a>
### `SyaiServerPodpora.new`

**ID:** `SYMBOL-552a439cbe4d871c` · **Druh:** `constructor` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:36–40`

```dart
const SyaiServerPodpora({required this.origin, required this.podporuje, required this.overenoMs})
```

**Účel:** Přiřadí explicitní výsledek podpory a čas ověření konkrétnímu originu.

**Vstupy:** Tři povinné pojmenované argumenty origin,podporuje,overenoMs, bez defaultů.

**Výsledek:** Nový nebo konstantní SyaiServerPodpora.

**Postup:** Pouze přiřazení polí konstruktoru.

**Účinky:** Bez IO a bez normalizace adresy.

**Chyby a meze:** Nevynucuje neprázdný/HTTPS origin ani kladný nebo nebudoucí čas.

**Souvislosti:** dekoduj a uloz; veřejný konstruktor dovoluje i přímé vytvoření.

**Životní cyklus:** Neměnná reference jednotlivých skalárních polí; význam časové platnosti určuje platiK.

<a id="symbol-14e241f558ec2d8f"></a>
### `SyaiServerPodpora.platiK`

**ID:** `SYMBOL-14e241f558ec2d8f` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:47–53`

```dart
bool platiK(DateTime ted)
```

**Účel:** Vyhodnotí běžnou časovou platnost záznamu podpory.

**Vstupy:** DateTime ted a vlastní podporuje/overenoMs.

**Výsledek:** true při 0≤stari<TTL; pro podporu ano TTL 6 h, pro ne 1 h.

**Postup:** Odečte overenoMs od ted.millisecondsSinceEpoch a použije odpovídající SyaiKlice Duration.

**Účinky:** Bez změny objektu nebo uložení.

**Chyby a meze:** Přesná rovnost s TTL i čas před ověřením vrací false. Neověřuje správnost systémových hodin.

**Souvislosti:** _bgSyaiServerPodporuje před pokusem o nové GET version-info.

**Životní cyklus:** TTL řídí pokus o obnovu, ne absolutní zákaz použití cache: volající vrací i prošlý výsledek téhož originu po výjimce GET, jiném HTTP stavu nebo odpovědi, z níž parser neodvodí true ani false.

<a id="symbol-981eac512a83ee2d"></a>
### `SyaiServerPodpora.zakoduj`

**ID:** `SYMBOL-981eac512a83ee2d` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:55–55`

```dart
String zakoduj()
```

**Účel:** Připraví textovou hodnotu uložené podpory.

**Vstupy:** Vlastní origin,podporuje,overenoMs.

**Výsledek:** Řetězec origin|1/0|epoch_ms.

**Postup:** Interpolace s doslovnými svislítky a bool→1/0.

**Účinky:** Jen nový text; sám předvolby neukládá.

**Chyby a meze:** Origin nijak neescapuje ani nenormalizuje; dekodér hledá poslední dva oddělovače.

**Souvislosti:** SyaiServerPodpora.uloz.

**Životní cyklus:** Formát lokální cache, nikoli API payload nebo klíč účtu.

<a id="symbol-b188317e56814529"></a>
### `SyaiServerPodpora.dekoduj`

**ID:** `SYMBOL-b188317e56814529` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:57–71`

```dart
static SyaiServerPodpora? dekoduj(String? s)
```

**Účel:** Načte strukturovaný obal z textu cache nebo odmítne nečitelný formát.

**Vstupy:** Nullable String s.

**Výsledek:** SyaiServerPodpora nebo null při chybějících dvou oddělovačích, prázdném prefixu, neparsovatelném int nebo flagu mimo 0/1.

**Postup:** Vyhledá poslední svislítko a předchozí svislítko, přečte ms, přesný flag a celý prefix jako origin.

**Účinky:** Bez IO; nekontroluje aktuální server.

**Chyby a meze:** Neověřuje URL, TTL ani kladnost ms; dřívější svislítka mohou zůstat v originu. Žádný obecný catch tu není.

**Souvislosti:** zPrefs.

**Životní cyklus:** Strukturální načtení; platnost pro server a čas se posuzují samostatně.

<a id="symbol-8a376244d6644b3d"></a>
### `SyaiServerPodpora.zPrefs`

**ID:** `SYMBOL-8a376244d6644b3d` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:74–77`

```dart
static SyaiServerPodpora? zPrefs(SharedPreferences prefs, String origin)
```

**Účel:** Vrátí cache pouze pro přesně shodný text serveru.

**Vstupy:** SharedPreferences prefs a String origin.

**Výsledek:** Dekódovaný záznam nebo null při jiné adrese/chybějícím formátu.

**Postup:** Čte jediný prefServerPodpora, dekóduje a porovná p.origin==origin.

**Účinky:** Čtení předvoleb bez zápisu a sítě.

**Chyby a meze:** Nevolá platiK a nenormalizuje adresu. Typovou nebo jinou chybu getString sám nezachytává.

**Souvislosti:** _bgSyaiServerPodporuje.

**Životní cyklus:** Jeden klíč je cache posledního serveru, ne mapa per server; shoda originu neprokazuje aktuálnost podpory.

<a id="symbol-4437091fcd79e27a"></a>
### `SyaiServerPodpora.uloz`

**ID:** `SYMBOL-4437091fcd79e27a` · **Druh:** `method` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:79–92`

```dart
static Future<void> uloz(SharedPreferences prefs, {required String origin, required bool podporuje, required DateTime ted})
```

**Účel:** Zapíše jeden výsledek podpory a čas do předvoleb.

**Vstupy:** prefs a povinné origin,podporuje,ted.

**Výsledek:** Future\<void> ukončení asynchronního zápisu.

**Postup:** Vytvoří obal s ted.millisecondsSinceEpoch, zakóduje jej a předá setString pod prefServerPodpora.

**Účinky:** Přepíše jedinou uloženou cache pro server.

**Chyby a meze:** Nezachytává chyby zápisu ani nekontroluje bool výsledek setString; návrat Future\<void> není zpětným ověřením perzistence.

**Souvislosti:** Úspěšně rozpoznané version-info a větev unknown_source po pushi.

**Životní cyklus:** Uložení samo nic neodesílá a neposunuje kurzor měření.

<a id="symbol-ce35b1b31d997c8d"></a>
### `syaiPodporaZVersionInfo`

**ID:** `SYMBOL-ce35b1b31d997c8d` · **Druh:** `function` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:99–112`

```dart
bool? syaiPodporaZVersionInfo(Object? telo)
```

**Účel:** Z těla odpovědi rozliší potvrzenou podporu Syai, rozpoznané version-info bez potvrzené podpory a nerozpoznanou odpověď.

**Vstupy:** Object? telo; přijímá přímo mapu nebo JSON text.

**Výsledek:** null pro neplatný JSON či tělo bez Map a String min_supported_version; false pro rozpoznané tělo bez mapy modules či cgm_syai!=true; true při modules.cgm_syai==true.

**Postup:** Případně jsonDecode, minimální brána tvaru version-info a čtení jednoho modulu.

**Účinky:** Bez HTTP nebo zápisu cache.

**Chyby a meze:** Z JSON parsování zachytává pouze FormatException. Neověřuje celé schéma version-info ani číslo verze; prázdný min_supported_version je stále String.

**Souvislosti:** _bgSyaiServerPodporuje jen pro HTTP 200.

**Životní cyklus:** Funkční schopnost se odvozuje z modulu, nikoli z porovnání čísla vydání.

<a id="symbol-d5a28cb133f3518f"></a>
### `syaiOdmitnutNeznamyZdroj`

**ID:** `SYMBOL-d5a28cb133f3518f` · **Druh:** `function` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:117–136`

```dart
bool syaiOdmitnutNeznamyZdroj(Object? telo)
```

**Účel:** Najde výslovné odmítnutí položky jako unknown_source.

**Vstupy:** Object? telo, typicky JSON text odpovědi na push.

**Výsledek:** true pro kladný num rejected_unknown_source_count nebo alespoň jednu mapu rejected_items s přesným code unknown_source; jinak false.

**Postup:** Případně dekóduje text, nejprve čte počítadlo, potom prochází rejected_items.

**Účinky:** Bez sítě, DB, změny kurzoru nebo cache.

**Chyby a meze:** Prázdný/chybný JSON vrací false. Počítadlo nemusí být int a nemá vlastní konečnostní kontrolu. Jiné reject kódy, accepted_count a úplnost odpovědi nehodnotí; false není potvrzení přijetí všech bodů.

**Souvislosti:** _bgPushSyai pouze po HTTP 200/201; true uloží negativní podporu a ponechá push kurzor stát.

**Životní cyklus:** Úzký detektor jednoho kódu, nikoli validátor celé push odpovědi nebo důkaz trvalého serverového uložení.

<a id="symbol-23fb1cdf5839b91d"></a>
### `syaiZapisStavPushe`

**ID:** `SYMBOL-23fb1cdf5839b91d` · **Druh:** `function` · **Umístění:** `mobile/lib/core/services/syai/syai_server_podpora.dart:139–149`

```dart
Future<void> syaiZapisStavPushe(SharedPreferences prefs, String? stav)
```

**Účel:** Udržuje stručný diagnostický důvod zastaveného odesílání.

**Vstupy:** SharedPreferences prefs a nullable text stav.

**Výsledek:** Future\<void>; null smaže existující klíč, jiný text se zapíše jen při změně.

**Postup:** Pro null containsKey/remove a návrat; jinak porovnání getString a případné setString.

**Účinky:** Mění prefStavPushe, nikoli měření nebo jejich kurzor.

**Chyby a meze:** Povoluje libovolný text, nevynucuje enum a nezachytává chyby předvoleb. Bool výsledky remove/setString nejsou ověřené.

**Souvislosti:** _bgPushSyai při neznámé/nepodporované schopnosti, unknown_source nebo úspěšném postupu kurzoru.

**Životní cyklus:** Záznam diagnózy může být starší; samotná nepřítomnost klíče není důkaz dokončeného uploadu.

## Konstanty a pole

| Vlastník | Deklarace | Význam |
|---|---|---|
| modul | `const String kSyaiKodNeznamyZdroj = 'unknown_source'` | Přesný hledaný kód odmítnutí. |
| modul | `const String kSyaiModulServeru = 'cgm_syai'` | Jméno schopnosti ve version-info. |
| `SyaiServerPodpora` | `final String origin` | Přesný text cílového serveru; bez implicitního defaultu nebo normalizace. |
| `SyaiServerPodpora` | `final bool podporuje` | Explicitní výsledek podpory. |
| `SyaiServerPodpora` | `final int overenoMs` | Epoch milisekundy předaného okamžiku; konstruktor jej nevaliduje. |

Konstanty a pole jsou deklarativní supplement. Nevydávají se za nové funkce historického raw registru.

