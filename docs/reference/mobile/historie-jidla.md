# Historie jídla: reference mobilních pravidel

[Reference](../README.md) · [Technický kontext](../../technika/historie-jidla-a-nabidka.md) · [Uživatelský postup](../../uzivatel/historie-jidla.md)

Všechny vlastní symboly obou malých utility modulů a výslovně vybraný typ s parserem z API klienta. Zbytek velkého API klienta tato stránka nepokrývá. Původních 34 kontrol vykonalo tehdejší těla pravidel a parseru. Nových 53 kontrol nyní zahrnuje i rozšířenou historii podle názvu a vybrané texty U3; prostý nosič řádku a kontejner překladů nahradily závislost na Flutter/Drift. Telefon ani widget se nespouštěl. Platnost: [společný snímek](../../zmeny/vydani.md).

## `mobile/lib/core/utils/historie_nenabidnuti.dart` — celý modul

<a id="symbol-635706f96584a8c5"></a>

### `duvodyNenabidnutiHistorie`

Identita `SYMBOL-635706f96584a8c5`.

```dart
/// ⭐ U2-1 C (7. 10. 2026): PROČ se dávka „Z historie" nenabízí (DK11 —
/// „návrh / nevíme proč / vědomě nenabízíme proč", nikdy prázdno).
///
/// Vrací řádky textu pro kartu návrhu, nebo `null`, když se historie
/// nabízí (započteno ≥ práh) nebo když návrh skončil dřív z jiného důvodu
/// (ten vysvětluje zpráva návrhu). ⛔ Nic nepočítá — jen skládá čísla, která
/// poslal server (`historie_nabidka`); práh ani pravidla úspěchu nemění.
///
/// [mealId] = serverové id jídla, se kterým se volal `/suggest` (0 = jídlo
/// na serveru zatím není). [zapocteno] = kolik podání návrh započítal
/// (`midi_suggestion.count` / `midi_count`) — použije se jen u staršího
/// serveru bez pole. [poslano] = klíč `historie_nabidka` v odpovědi byl.
List<String>? duvodyNenabidnutiHistorie({
  required AppLocalizations l,
  required int mealId,
  required int zapocteno,
  required bool poslano,
  HistorieNabidka? h,
})
```

Vrátí českým/lokalizovaným rozhraním sestavené řádky důvodu nenabídnutí historie nebo null, když se blok nemá zobrazit.

**Účinky, chyby a čas:** Čisté, bez přepočtu dávky. Chybějící serverové ID má první prioritu. Chybějící mapa rozlišuje starší server od explicitně prázdného výsledku; při mapě respektuje serverové minimum a nullable počet.

**Návaznosti a ověření:** MealInsightCard v běžné a dvou nedostatečných větvích. Tělo vykonáno s původním parserem a českými překladovými metodami; frameworkový kontejner nahrazen.

## `mobile/lib/core/utils/vyskyty_jidla.dart` — celý modul

<a id="symbol-6ce58ed5864e5889"></a>

### `jeVyskytemJidla`

Identita `SYMBOL-6ce58ed5864e5889`.

```dart
bool jeVyskytemJidla({
  required int zaznamMealId,
  required String zaznamNazev,
  required int? localMealId,
  required int? serverMealId,
  required String nazevJidla,
})
```

Rozhodne, zda událost patří ke katalogové položce podle identity. Vstupy jsou číslo a snímek názvu události, nullable místní/serverové ID předlohy a její jméno; vrací bool. Bez kladného místního ID nebo při ID události 0 vrátí false. Záporné ID porovná s kladným serverovým ID bez jména. Kladné ID musí odpovídat místnímu nebo serverovému a zároveň se musí shodovat normalizované jméno.

**Účinky, chyby a čas:** Čistý synchronní predikát, bez zápisu a bez volání serveru. Chybějící serverové ID nebrání shodě místního ID. Stejné staré číslo i název mohou být nejednoznačné; tento helper neprovádí opravu dat.

**Návaznosti a ověření:** Volá jej striktní filtr vyskytyJidla a prioritní větev rozšířeného vyskytyJidlaVcetneNazvu. Samotný false dnes nevylučuje pozdější označenou shodu názvu. Původní pravidlo má starší kontrolu 34 scénářů; jeho použití v rozšíření je součástí nových 53 kontrol.

<a id="symbol-d739977e6c8b6812"></a>

### `_norm`

Identita `SYMBOL-d739977e6c8b6812`.

```dart
String _norm(String s)
```

Převede řetězec názvu na porovnávací podobu odstraněním okrajových mezer a převodem na malá písmena; vrací String.

**Účinky, chyby a čas:** Vnitřní mezery a diakritika zůstávají. Nemění původní řetězec, neprovádí síť ani zápis.

**Návaznosti a ověření:** Společný základ obou predikátů; hranice jsou ověřeny i příklady s diakritikou a dvojitou mezerou.

<a id="symbol-8404863c4096f6de"></a>

### `vyskytyJidla`

Identita `SYMBOL-8404863c4096f6de`.

```dart
List<MealEventRow> vyskytyJidla(
  Iterable<MealEventRow> zaznamy, {
  required int? localMealId,
  required int? serverMealId,
  required String nazevJidla,
})
```

Ze zadaného Iterable\<MealEventRow> vrátí nový seznam pouze identitně přiřazených událostí seřazených sestupně podle eventTime. Nullable ID a hledaný název předá jeVyskytemJidla.

**Účinky, chyby a čas:** Vstup nemění; neprovádí čtení DAO, početní limit ani doplnění podle názvu. Při stejném čase nestanovuje druhý řadicí klíč.

**Návaznosti a ověření:** Zachovaný striktní helper. Aktuální tři zobrazovací průchody používají rozšířený helper níže; dostupnost původní funkce sama nepopisuje celou dnešní historii.

<a id="symbol-5b14a237260308df"></a>

### `vyskytyJidla.@where:1`

Identita `SYMBOL-5b14a237260308df`.

```dart
(e)
```

Filtrační callback předá ID, název a okolní identifikátory jednoho řádku predikátu jeVyskytemJidla. Vrácený bool určuje zařazení.

**Účinky, chyby a čas:** Zachycuje parametry okolní funkce, bez dalších účinků.

**Návaznosti a ověření:** Vyhodnocuje se při materializaci where do seznamu; ověřen v rámci striktního a rozšířeného výběru.

<a id="symbol-812d8c411c1a4590"></a>

### `vyskytyJidla.@sort:1`

Identita `SYMBOL-812d8c411c1a4590`.

```dart
(a, b)
```

Porovná dva eventTime v obráceném pořadí, aby novější řádek byl první; vrací výsledek compareTo.

**Účinky, chyby a čas:** Mění pořadí nově vytvořeného seznamu, nikoli vstupní Iterable; neřeší shodné časy samostatným ID.

**Návaznosti a ověření:** Callback sort striktního helperu. Test zachovává pořadí původního vstupu a ověřuje pořadí výsledku.

<a id="symbol-8134b6c0a0f24ab1"></a>

### `VyskytJidla`

Identita `SYMBOL-8134b6c0a0f24ab1`.

```dart
class VyskytJidla
```

Neměnný nosič jednoho zobrazeného výskytu: zaznam je původní MealEventRow, jenPodleNazvu rozlišuje pouze slovní shodu od prioritní identity.

**Účinky, chyby a čas:** Vlastní pouze dvě final reference/hodnoty; nekopíruje ani neukládá databázový řádek a nevytváří jeho nové ID.

**Návaznosti a ověření:** Výstup rozšířeného helperu, vstup dlaždic detailu, kompaktní historie a přehledu s listováním. Příznak určuje viditelný štítek.

<a id="symbol-bf803e9cae3782a8"></a>

### `VyskytJidla.new`

Identita `SYMBOL-bf803e9cae3782a8`.

```dart
const VyskytJidla(this.zaznam, {required this.jenPodleNazvu})
```

Vytvoří nosič z předaného řádku a povinného bool jenPodleNazvu. Vrací VyskytJidla.

**Účinky, chyby a čas:** Const konstruktor, bez kontroly totožnosti, I/O či mutace řádku. Správné nastavení příznaku je odpovědností volajícího.

**Návaznosti a ověření:** Obě větve výsledného seznamu jej volají s explicitním false nebo true. Ověřena totožnost reference původního řádku.

<a id="symbol-dacca014ddc6ae04"></a>

### `jeShodaJenPodleNazvu`

Identita `SYMBOL-dacca014ddc6ae04`.

```dart
bool jeShodaJenPodleNazvu({
  required int zaznamMealId,
  required String zaznamNazev,
  required String nazevJidla,
})
```

Posoudí doplňkovou shodu názvu. ID události musí být nenulové a normalizovaný hledaný název neprázdný; pak porovná oba normalizované názvy. Vrací bool.

**Účinky, chyby a čas:** Nepožaduje místní ID ani rovnost čísel. Nenulové záporné ID může projít také. Neprokazuje totožnost potraviny ani její dávkovou použitelnost.

**Návaznosti a ověření:** Rozšířený helper jej volá až po neúspěchu identity. Ověřeno ID 0, prázdné jméno, velikost písmen, diakritika, vnitřní mezery a jiné jídlo.

<a id="symbol-8945f17dd3b7e5b8"></a>

### `vyskytyJidlaVcetneNazvu`

Identita `SYMBOL-8945f17dd3b7e5b8`.

```dart
List<VyskytJidla> vyskytyJidlaVcetneNazvu(
  Iterable<MealEventRow> zaznamy, {
  required int? localMealId,
  required int? serverMealId,
  required String nazevJidla,
  String? vynechatLocalUuid,
})
```

Vytvoří současný seznam List\<VyskytJidla>. Vstupy: události, nullable místní/serverové ID, hledaný název a nepovinné vynechatLocalUuid. Přesně odpovídající UUID vynechá; ostatní nejprve zkusí podle identity, potom podle názvu. Každou skupinu seřadí a spojí identitu před názvy.

**Účinky, chyby a čas:** Čistý synchronní výběr bez I/O. Vstup se nemění, každý průchod vloží řádek nejvýše do jedné skupiny, opakované řádky ve vstupu však nededuplikuje. Neprovádí limit 500/3/5; ty patří volajícím. Nezaručuje globální časové pořadí přes skupiny.

**Návaznosti a ověření:** Používají jej oba průchody MealInsightCard a detail katalogu. Nepřepisuje mealId pro /suggest. Ověřeny priority, výjimka aktuálního UUID, chybějící místní/serverové ID, limity aplikované nad výsledkem a zachování vstupu.

<a id="symbol-e057e5f5ade54986"></a>

### `vyskytyJidlaVcetneNazvu.odNejnovejsiho`

Identita `SYMBOL-e057e5f5ade54986`.

```dart
int odNejnovejsiho(MealEventRow a, MealEventRow b)
```

Lokální komparátor vrátí b.eventTime.compareTo(a.eventTime) pro dvojici řádků.

**Účinky, chyby a čas:** Řadí samostatně obě nově vytvořené skupiny. Při rovnosti času vrátí 0; sekundární klíč není.

**Návaznosti a ověření:** Sdílený komparátor volají podleId.sort a podleNazvu.sort. Pořadí mezi skupinami určuje až následné spojení, nikoli tento komparátor.

## `mobile/lib/data/remote/bolus_calculator_api_client.dart` — vybrané symboly

<a id="symbol-d598cbafd31ac152"></a>

### `HistorieNabidka`

Identita `SYMBOL-d598cbafd31ac152`.

```dart
class HistorieNabidka
```

Drží serverové počty protokolů, práh, chybějící ID a nullable údaj o započtení či jiné skupině IOB.

**Účinky, chyby a čas:** Datový typ bez I/O a vlastní klinické logiky. Neuchovává serverové nabizi_se, text se odvozuje z počtu a minima.

**Návaznosti a ověření:** BolusSuggestionResponse a BolusCalcNoData jej předávají vysvětlujícímu bloku; vybraná karta, nikoli popis celého API klienta.

<a id="symbol-fafe31f5115427c5"></a>

### `HistorieNabidka.new`

Identita `SYMBOL-fafe31f5115427c5`.

```dart
const HistorieNabidka({
    this.minPodani = 3,
    this.mealIdChybi = false,
    this.celkem = 0,
    this.cekaNaVyhodnoceni = 0,
    this.nelzePosoudit = 0,
    this.neuspech = 0,
    this.uspech = 0,
    this.sdilenyBolus = 0,
    this.bezVlastniDavky = 0,
    this.pouzitelna = 0,
    this.zapocteno,
    this.jinaSkupinaIob,
  })
```

Vytvoří datový nosič: minimum 3, běžné počty 0, chybějící ID false, započtení a jiná skupina nullable.

**Účinky, chyby a čas:** Const konstruktor nevaliduje nezápornost nebo součet kategorií.

**Návaznosti a ověření:** Ruční konstrukce, parser a původní izolované Dart kontroly.

<a id="symbol-572f2aca6dc0c86f"></a>

### `HistorieNabidka.fromJson`

Identita `SYMBOL-572f2aca6dc0c86f`.

```dart
factory HistorieNabidka.fromJson(Map<String, dynamic> json)
```

Převede serverovou mapu na nosič; běžným chybějícím počtům dává 0, neplatnému či nekladnému minimu 3 a dvěma neznámým počtům ponechá null.

**Účinky, chyby a čas:** Čisté; numerické desetinné hodnoty krátí toInt, text neparsuje, záporné běžné počty neořezává. NaN/nekonečno může při toInt selhat.

**Návaznosti a ověření:** Původní tělo vykonáno nad syntetickým serverovým výstupem i hraničními mapami. Není přísným validátorem celé odpovědi.

<a id="symbol-c32690d4fb794569"></a>

### `HistorieNabidka.fromJson.n`

Identita `SYMBOL-c32690d4fb794569`.

```dart
int n(String k)
```

Načte jeden běžný čítač převodem _celeCislo, při nečíselné či chybějící hodnotě vrátí 0.

**Účinky, chyby a čas:** Čistý lokální pomocník; záporné číslo zachová.

**Návaznosti a ověření:** Základní počty mapy; nepoužívá se pro nullable započtení a jinou skupinu.

<a id="symbol-e7532bf0b1ddea18"></a>

### `_celeCislo`

Identita `SYMBOL-e7532bf0b1ddea18`.

```dart
int? _celeCislo(dynamic v)
```

Vrátí toInt pro hodnotu typu num, pro ostatní null.

**Účinky, chyby a čas:** Čisté; boolean ani číselný text nejsou num. Nedefinuje rozsah a může propustit chybu ne-konečného toInt.

**Návaznosti a ověření:** Sdílený parser více datových typů API klienta. Zde vykonán prostřednictvím HistorieNabidka, ostatní použití se kontrolují u svých typů.
